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
