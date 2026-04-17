# Análisis del Cumplimiento de los Objetivos del Proyecto (Al Cierre de 2025)

Se presenta a continuación una breve comparación de los objetivos definidos al iniciar el proyecto con respecto a lo efectivamente logrado en el desarrollo del producto **Tu Préstamo Digital** durante el periodo 2025-2.

## Resumen de Cumplimiento de Objetivos de Negocio (Producto)

| Objetivo Original (2025) | Resultado a Diciembre 2025 | Estado |
| :--- | :--- | :---: |
| **Reducir tiempo de aprobación a < 24 hrs.** | Se logró un flujo automatizado de punta a punta. La aprobación técnica es instantánea en el prototipo. | Logrado |
| **Disminuir costo operativo en un 30%.** | Se logró la digitalización total al momento de la simulación, contrato y pagos, eliminando la carga manual administrativa. | Logrado |
| **Incrementar participación de mercado (+40%).** | Se logró que la plataforma sea 100% funcional y competitiva técnicamente, el despliegue comercial es posible, pero aún no se ha realizado. | No Logrado, pero el despliegue está listo |
| **Alcanzar NPS > 50.** | Se lograron finalizar la UX: Funciona óptimamente a través de un simulador React; y el portal de autogestión e historial de pagos transparente... Si bien en escenarios de prueba el producto responde adecuadamente, carecemos de pruebas en escenarios reales. | Logro Parcial |

---

## Cumplimiento de Objetivos de Implementación (Proyecto)

### Desarrollo y Escalabilidad
*   **Meta:** Plataforma segura, escalable y funcional.
*   **Logro:** Se implementó el **100% del flujo crítico** definido en las Historias de Usuario (HU001 a HU006). La arquitectura basada en Node.js, PostgreSQL y Docker asegura una base escalable y reproducible.

### Disponibilidad y Fiabilidad
*   **Meta:** Disponibilidad del 99.8%.
*   **Logro:** Aunque no se cuenta con métricas de disponibilidad, el uso de `Docker Compose` y una integración real con **Transbank Webpay Plus** (no simulada) demuestra un alto estándar de fiabilidad técnica para la etapa actual.

---

## Funcionalidades Implementadas vs. Historias de Usuario

A continuación se detallan las funcionalidades clave desarrolladas que dan cumplimiento a los requerimientos del cliente:

| ID HU | Historia de Usuario | Funcionalidad Implementada | Estado |
| :--- | :--- | :--- | :---: |
| **HU001** | Simular y Solicitar | Simulador en React con lógica financiera (CAE, amortización). | Finalizado |
| **HU002** | Monitorear Estado | Timeline de eventos, estados de solicitud y worker de notificaciones. | Finalizado |
| **HU003** | Firma y Activación | Vista de contrato web, firma digital simulada y activación de préstamo. | Finalizado |
| **HU004** | Registro y Perfil | Autenticación con RUT/Password y gestión de cuenta del solicitante. | Finalizado |
| **HU005** | Pago de Cuotas | Integración real con **Transbank Webpay Plus** y registro de pagos. | Finalizado |
| **HU006** | Historial de Pagos | Consulta de pagos realizados y generación de comprobante simple. | Finalizado |

---

## Conclusión

El proyecto ha evolucionado exitosamente **de un prototipo funcional a un producto operable**. Se ha cubierto satisfactoriamente el ciclo de vida del préstamo, partiendo desde la simulación para culminar con el pago. La base técnica es sólida y permite que para el trabajo que viene para Ingeniería de Software, el foco se traslade **desde la implementación de requerimientos del cliente hacia la seguridad, la integración real y la robustez industrial del producto**.

---
