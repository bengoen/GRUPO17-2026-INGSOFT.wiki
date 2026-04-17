# Objetivos y Criterios de Éxito
**NOTA**: Esta página se divide en dos secciones: 
- [Objetivo actualizado del producto](Objetivos-y-Criterios-de-Éxito#objetivo-actualizado-del-producto)
- [Definición Original del Objetivo](Objetivos-y-Criterios-de-Éxito#definición-original---inf236-semestre-anterior)

El [Análisis del Cumplimiento de los Objetivos del Proyecto](Análisis-del-Cumplimiento-de-los-Objetivos-del-Proyecto) está realizado en base a la definición original del objetivo, es decir, aquella que se hizo en **Análisis y Diseño de Software**.

## Objetivo actualizado del producto

Consolidar **Tu Prestamo Digital** como una plataforma web de punta a punta para la gestión de prestamos de consumo, capaz de soportar el ciclo principal del solicitante desde el **registro**, la **simulación** y la **creación de solicitudes**, hasta el **seguimiento del estado**, la **formalizacion del contrato**, la **gestión de prestamos activos**, el **pago de cuotas** y la **consulta del historial de pagos**, incorporando en la nueva etapa del proyecto las integraciones externas y controles pendientes necesarios para evolucionar desde un prototipo funcional hacia un producto operable y trazable.

## Objetivos especificos derivados del estado actual y de los nuevos requerimientos

1. **Digitalizar el flujo completo del cliente solicitante** en un único canal web, reduciendo la dependencia de procesos presenciales o fragmentados.
2. **Asegurar trazabilidad del ciclo del préstamo** mediante estados, eventos y notificaciones, de forma que el solicitante pueda entender el avance de su solicitud y de su crédito activo.
3. **Extender el valor del producto mas allá de la aprobación**, incorporando capacidades de post-desembolso como pago de cuotas, consulta de cuotas futuras e historial de pagos.
4. **Cerrar las brechas entre prototipo e integración real**, especialmente en verificacion de identidad, evaluación de riesgo, firma digital, notificaciones y control de acceso.
5. **Mejorar la seguridad y confiabilidad del servicio**, de modo que la información privada del solicitante y las operaciones sensibles no dependan de mecanismos de sesión simulados o de integraciones incompletas.

## Justificación de la actualización

- El objetivo heredado del proyecto estaba centrado en agilizar la aprobación y digitalizar la solicitud de prestamos; sin embargo, el código actual evidencia que el producto ya cubre también las partes de **contrato**, **préstamos activos**, **pagos** e **historial de pagos**.
- La Wiki 2026 y los Issues muestran que el cliente introdujo o reforzó requerimientos asociados a **pago de cuotas**, **historial/comprobante**, **notificaciones**, **firma digital** y **privacidad del solicitante**, por lo que el objetivo ya no puede describirse solo como un simulador o un registrador de solicitudes.
- El análisis del repositorio muestra una brecha importante entre lo documentado y lo realmente integrado: varias capacidades existen como **mock** o implementación parcial. Por ello, el objetivo actualizado incorpora explícitamente la evolución desde un flujo funcional de demostración hacia un flujo robusto, integrado y controlado.

---
## Definición Original - INF236 (Semestre Anterior)

## Objetivos y Criterios de Éxito
Se distinguen dos tipos de objetivos: los del **Producto**, que se enfocan en el valor que la solución aportará al negocio y los del **Proyecto**, que se centran en la ejecución exitosa de la solución.

## Objetivos del Producto (Metas de Negocio)

*   **Objetivo 1: Aumentar la competitividad en el mercado de préstamos de consumo.**
    *   **Problema que soluciona:** El actual tiempo que toma aprobar o rechazar un préstamo de consumo es de 1 semana. Es muy superior a las 24 horas de la competencia.
    *   **Criterio de Éxito:** Reducir el tiempo promedio desde la solicitud hasta el desembolso a un máximo de 24 horas para el 95% de los casos, dentro de los primeros 6 meses de operación.

*   **Objetivo 2: Mejorar la eficiencia operativa y reducir costos.**
    *   **Problema que soluciona:** Rentabilidad decreciente debido al "alto costo de producción de los servicios".
    *   **Criterio de Éxito:** Disminuir el costo operativo por préstamo otorgado en un 30% durante el primer año de funcionamiento del sistema.

*   **Objetivo 3: Recuperar e incrementar la participación de mercado.**
    *   **Problema que soluciona:** La participación de mercado ha disminuido en los últimos años.
    *   **Criterio de Éxito:** Lograr un incremento del 40% en la cantidad de préstamos aprobados mensualmente a través del nuevo canal digital al cabo de 12 meses desde su lanzamiento.

*   **Objetivo 4: Elevar la satisfacción y reconocimiento de los clientes.**
    *   **Problema que soluciona:** La estrategia busca "alcanzar una alta satisfacción y reconocimiento".
    *   **Criterio de Éxito:** Alcanzar un Net Promoter Score (NPS) superior a 50 puntos entre los clientes que utilicen la plataforma digital durante los primeros 6 meses de operación.


## Objetivos del Proyecto (Metas de Implementación)

*   **Objetivo 1: Desarrollar e implementar una plataforma digital segura, escalable y funcional.**
    *   **Meta:** Entregar un software que cumpla con todos los requerimientos funcionales y no funcionales.
    *   **Criterio de Éxito:** Lanzar la primera versión productiva en el plazo estipulado, cubriendo el 100% del flujo crítico y superando las pruebas de seguridad e integración con una tasa de errores críticos minima.

*   **Objetivo 2: Garantizar una alta disponibilidad y fiabilidad del servicio.**
    *   **Meta:** Asegurar que la plataforma sea robusta y esté siempre disponible.
    *   **Criterio de Éxito:** Mantener el servicio activo y accesible el 99.8% del tiempo durante el primer año de operación.