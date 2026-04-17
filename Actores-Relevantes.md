# Actores Relevantes (A&DSW, 2025-1)

## Criterio de identificación

Para este artefacto se consideran como actores relevantes:

- **Actores humanos** que usan u operan el sistema;
- **Sistemas externos** que intercambian información con la plataforma;
- **Roles inferidos por la implementación actual** cuando el código evidencia una responsabilidad operativa aunque no exista una interfaz separada formalmente.

No se considera al producto mismo como actor; el producto es el sistema analizado.

# Actores Relevantes (Ingeniería de Software, 2026-1)

| Actor | Tipo | Rol en el sistema | Estado segun evidencia |
| --- | --- | --- | --- |
| **Solicitante / Cliente** | Humano primario | Se registra, inicia sesión, simula préstamos, crea solicitudes, revisa contrato, consulta sus préstamos, paga cuotas y revisa historial. | **Activo en el código** |
| **Administrador de notificaciones de evaluación crediticia** | Humano interno | Cambia manualmente el estado de las solicitudes, en base a la resolución tomada por la institución bancaria (aprobación/rechazo de la solicitud enviada por el Cliente). Notifica la resolución al cliente y habilita la continuidad del flujo. Este actor se infiere porque la vista `/requests` expone acciones manuales de aprobación/rechazo. | **Activo de forma implícita** |
| **Sistema evaluador de riesgo** | Sistema externo | Debe recibir o gatillar la evaluación crediticia de la solicitud una vez verificada la identidad del cliente. | **Documentado, no integrado** |
| **Servicio de verificación de identidad** | Sistema externo | Debe validar la identidad del solicitante como parte del flujo de solicitud. | **Documentado, no integrado** |
| **Servicio de firma digital** | Sistema externo | Debe recibir el contrato aprobado y devolver el resultado de la firma para formalizar el crédito. | **Representado mediante simulación** |
| **Plataforma de notificaciones** | Sistema externo | Debe enviar comunicaciones al cliente ante cambios de estado u otros hitos del préstamo. | **Representada mediante worker/outbox mock** |
| **Pasarela de pagos Transbank Webpay Plus** | Sistema externo | Procesa el pago de cuotas del préstamo y retorna el resultado de la transacción al sistema. | **Integración implementada en ambiente de integración** |

## Justificación de la actualización

- Se **mantiene** al solicitante como actor principal, porque todo el flujo visible del producto esta orientado a su experiencia.
- Se **agrega explícitamente** el rol de administrador de notificaciones de evaluación crediticia interno, ya que el estado de la solicitud no se resuelve automáticamente: hoy existe una intervención manual en la vista de solicitudes.
- Se **mantienen** los sistemas externos definidos por la documentación 2026 porque siguen siendo parte del alcance esperado, aunque varios de ellos solo aparezcan como simulación o aun no tengan integración real.
- Se **incorpora Transbank** como actor relevante obligatorio, ya que el código actual si evidencia una integración concreta con Webpay Plus para el pago de cuotas.
