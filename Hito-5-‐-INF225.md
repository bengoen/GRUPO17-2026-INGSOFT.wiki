# Hito 5 - INF225

Se detallan a continuación las modificaciones realizadas en el repositorio para mejorar la resiliencia del sistema, eliminar *code smells* y asegurar un correcto manejo de excepciones en los componentes críticos de autenticación, scoring e integración.

## 1. Módulo de Autenticación (`src/middleware/auth.js`)

### Cambios realizados:
- **Refactorización DRY:** Se extrajo la lógica común de validación de tokens y consulta de base de datos a una función privada interna llamada `verifyAndFetchApplicant`.
- **Manejo de Errores Específicos:** Se implementó una distinción entre errores de firma de token (`JsonWebTokenError`), tokens expirados (`TokenExpiredError`) y fallos de conectividad de base de datos.
- **Limpieza de Sesión Activa:** En el middleware de páginas (`requireAuthPage`), se añadió `res.clearCookie` para eliminar tokens inválidos y evitar bucles de redirección infinitos.

### Justificación:
La duplicación de código entre el middleware de API y el de vistas aumentaba el riesgo de inconsistencias. Al centralizar la lógica, cualquier cambio en la estructura del usuario o del JWT se realiza en un solo punto, mejorando la mantenibilidad.

---

## 2. Servicio de Scoring e Integración (`src/routes/scoring.js`)

### Cambios realizados:
- **Centralización de Persistencia:** Se creó la función `updateApplicantScoringInDB` para manejar todas las actualizaciones de estado del crédito (aprobaciones, rechazos por filtros y rechazos por modelo).
- **Programación Defensiva en Integración:** Se añadió un `timeout` de 15 segundos y manejo de excepciones robusto en la llamada al microservicio de IA (Python). 
- **Mapeo de Estados HTTP Correctos:** Se sustituyeron los errores genéricos `500` por estados más precisos como `502 (Bad Gateway)` cuando el servicio de IA falla o `503` si hay indisponibilidad.
- **Protección de Datos:** Se implementó una validación previa de los datos de entrada para evitar que el proceso de scoring falle por valores nulos o tipos de datos incorrectos.

### Justificación:
El proceso de scoring es el corazón del negocio. El código original era frágil ante caídas del microservicio de Python. Con estos cambios, el sistema es capaz de informar al usuario el motivo exacto del fallo sin comprometer la estabilidad del servidor principal.

---

## 3. Worker de Cobranza en Segundo Plano (`src/workers/cobranzaWorker.js`)

### Cambios realizados:
- **Eliminación de "Silent Catches":** Se eliminó el bloque `catch (_)` vacío que ignoraba fallos en la consulta de pagos, lo cual era un riesgo crítico de negocio (podía enviar notificaciones de deuda a usuarios al día).
- **Modularización del Procesamiento:** Se aisló la lógica de procesamiento por crédito en la función `processLoan`.
- **Implementación de Resiliencia:** Se configuró el ciclo para que un error en el procesamiento de un préstamo individual no detenga el procesamiento de los préstamos restantes en la cola.
- **Trazabilidad y Logs:** Se añadieron registros (logs) de inicio, fin y errores específicos por ID de crédito para facilitar el monitoreo en entornos de producción.

### Justificación:
Los procesos que corren en *background* son difíciles de debugear. Al añadir trazabilidad y evitar que un solo error detenga todo el worker, garantizamos que el sistema de notificaciones de cobranza sea confiable y escalable.

---

## 4. Estandarización de Tipos (`parseInt` → `Number.parseInt`)

### Cambios realizados:
- En los archivos `routes/loanStatus.js` y `routes/payments.js`, se reemplazaron todas las llamadas a la función global `parseInt()` por el método estático `Number.parseInt()`.

### Justificación:
- **Modularización:** Se adoptó el estándar ES6 para reducir la polución del espacio de nombres global, agrupando las funciones de conversión bajo el objeto `Number`.
- **Mantenibilidad:** El uso de namespaces mejora la claridad semántica del código y asegura la consistencia con otros métodos de validación numérica ya presentes en el proyecto (como `Number.isFinite`).

---

## Resumen de Impacto en la Calidad del Software

| Code Smell Eliminado | Técnica Aplicada | Beneficio |
| :--- | :--- | :--- |
| **Duplicate Code** | Refactorización de funciones comunes | Menor esfuerzo de mantenimiento. |
| **Empty Catch Block** | Manejo de excepciones con logging | Prevención de pérdida de datos y errores silenciosos. |
| **Long Method** | Extracción de funciones pequeñas | Mejora la legibilidad y facilita las pruebas unitarias. |
| **Tight Coupling** | Aislamiento de llamadas externas | El sistema es más robusto ante fallas de terceros. |

---

---

# Re-estimación de Historias de Usuario

## 1. Escala de Story Points Revisada

Para esta nueva estimación, hemos decidido **modificar la escala original lineal (1 al 5)** utilizada en el Hito 2, para adoptar una **escala de Fibonacci adaptada (1, 2, 3, 5, 8, 13)**.

**Justificación de la nueva escala:**
Durante los hitos anteriores, la experiencia acumulada nos demostró que la complejidad del proyecto no radica en el desarrollo de CRUDs básicos o vistas frontend, sino en la incertidumbre de las **integraciones con servicios externos** (como Transbank para la HU005/006 o la pasarela de notificaciones mockeada). La escala anterior (1 al 5) limitaba nuestra capacidad de reflejar adecuadamente el riesgo y el esfuerzo de investigar y manejar fallos externos. Ahora, los puntajes altos (8 o 13) están reservados exclusivamente para HUs que requieran integraciones asíncronas de terceros, mientras que los puntajes bajos (1 al 5) se mantienen para lógica interna predecible.

## 2. Re-estimación de HUs No Implementadas (Planning Poker)

De las 5 HUs planteadas en el Hito 2, las siguientes aún no se encuentran finalizadas en código (estado actual: En proceso / En desarrollo). Se realizó una nueva sesión de Planning Poker utilizando nuestra escala revisada:

* **HU007: Carga de Documentos y Captura Digital Automática (OCR)**
    * *Estimación Original (Hito 2):* 4 SP
    * *Nueva Estimación (Hito 5):* **13 SP**

* **HU008: Recepción y Aceptación de Préstamo Pre-aprobado (Campaña)**
    * *Estimación Original (Hito 2):* 3 SP
    * *Nueva Estimación (Hito 5):* **8 SP**

### Análisis de cambios respecto a la estimación del Hito 2
Las estimaciones para ambas HUs **difieren (aumentan)** significativamente respecto al Hito 2. 
* **Para la HU007 (Captura Automática):** Al revisar el "Tablero de Alcance TO-BE", se evidenció que la validación de identidad e integridad documental no se puede simular si buscamos un producto operable. Implementar un OCR o un motor de lectura documental real requiere muchísimo más esfuerzo de configuración y manejo de errores del que se previó al inicio.
* **Para la HU008 (Campaña Pre-aprobada):** Originalmente se subestimó el esfuerzo de orquestar un evento masivo. Requiere integrarse con un motor de riesgo real y generar notificaciones verídicas (Post-it TO-BE 05 y 06), lo cual eleva drásticamente su complejidad.

## 3. Análisis de Precisión de la Estimación Original (Hito 2)

Utilizando como referencia el trabajo y esfuerzo registrado en nuestro repositorio durante los hitos 3 y 4, analizamos la precisión de nuestra estimación original:

### A. HUs Implementadas (HU006, HU009, HU010)
* **HU006 (Consultar historial de pagos - LISTO):**
    * *Estimación Hito 2:* 3 SP.
    * *Análisis:* La estimación original **sí fue correcta**. El esfuerzo registrado se ajustó a lo esperado, ya que la lógica compartida de cálculo de cuotas (`installments.js`) que ya teníamos facilitó el despliegue del historial en el frontend sin tener que reinventar la lógica financiera.

* **HU009 (Notificaciones Proactivas - LISTO):**
    * *Estimación Hito 2:* 2 SP.
    * *Análisis:* La estimación **no fue precisa (subestimada)**. Tal como se evidencia en el "Tablero AS-IS", la implementación actual es parcial (Worker de notificaciones mockeado). El esfuerzo registrado en las issues refleja la creación de la cola interna (outbox), pero no el envío real por SMS o Mail. Si hubiésemos abarcado la integración real como exigía el negocio, el tiempo empleado habría superado ampliamente lo estimado.

* **HU010 (Visualización del Scoring de Riesgo - LISTO):**
    * *Estimación Hito 2:* 4 SP.
    * *Análisis:* La estimación **no fue precisa (sobreestimada)**. Mostrar el dato en el frontend y validar el color de riesgo tomó mucho menos tiempo del estimado, debido a que el backend ya tenía la estructura de evaluación resuelta y los endpoints listos desde la HU002.

### B. HUs No Implementadas (HU007 y HU008)
* **Análisis:** Como se evidenció en la sesión de Planning Poker, las estimaciones **no se mantienen** con el valor original.
* **Justificación:** La experiencia nos enseñó que nuestra velocidad de desarrollo es estable dentro de la base de datos local, pero disminuye al depender de servicios externos. La estimación del Hito 2 fue demasiado optimista al asumir que la captura automática (HU007) y el envío de campañas (HU008) se resolverían con la misma facilidad que un CRUD interno.
---


