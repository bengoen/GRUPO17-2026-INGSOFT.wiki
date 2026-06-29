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