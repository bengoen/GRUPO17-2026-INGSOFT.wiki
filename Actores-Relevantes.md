# 1b. Actores relevantes

## Criterio de identificacion

Para este artefacto se consideran como actores relevantes:

- **Actores humanos** que usan u operan el sistema;
- **Sistemas externos** que intercambian informacion con la plataforma;
- **Roles inferidos por la implementacion actual** cuando el codigo evidencia una responsabilidad operativa aunque no exista una interfaz separada formalmente.

No se considera al producto mismo como actor; el producto es el sistema analizado.

## Actores actualizados

| Actor | Tipo | Rol en el sistema | Estado segun evidencia |
| --- | --- | --- | --- |
| **Solicitante / Cliente** | Humano primario | Se registra, inicia sesion, simula prestamos, crea solicitudes, revisa contrato, consulta sus prestamos, paga cuotas y revisa historial. | **Activo en el codigo** |
| **Analista o ejecutivo de evaluacion crediticia** | Humano interno | Cambia manualmente el estado de las solicitudes, aprueba o rechaza y habilita la continuidad del flujo. Este actor se infiere porque la vista `/requests` expone acciones manuales de aprobacion/rechazo. | **Activo de forma implicita** |
| **Sistema evaluador de riesgo** | Sistema externo | Debe recibir o gatillar la evaluacion crediticia de la solicitud una vez verificada la identidad del cliente. | **Documentado, no integrado** |
| **Servicio de verificacion de identidad** | Sistema externo | Debe validar la identidad del solicitante como parte del flujo de solicitud. | **Documentado, no integrado** |
| **Servicio de firma digital** | Sistema externo | Debe recibir el contrato aprobado y devolver el resultado de la firma para formalizar el credito. | **Representado mediante simulacion** |
| **Plataforma de notificaciones** | Sistema externo | Debe enviar comunicaciones al cliente ante cambios de estado u otros hitos del prestamo. | **Representada mediante worker/outbox mock** |
| **Pasarela de pagos Transbank Webpay Plus** | Sistema externo | Procesa el pago de cuotas del prestamo y retorna el resultado de la transaccion al sistema. | **Integracion implementada en ambiente de integracion** |

## Justificacion de la actualizacion

- Se **mantiene** al solicitante como actor principal, porque todo el flujo visible del producto esta orientado a su experiencia.
- Se **agrega explicitamente** el rol de analista o ejecutivo interno, ya que el estado de la solicitud no se resuelve automaticamente: hoy existe una intervencion manual en la vista de solicitudes.
- Se **mantienen** los sistemas externos definidos por la documentacion 2026 porque siguen siendo parte del alcance esperado, aunque varios de ellos solo aparezcan como simulacion o aun no tengan integracion real.
- Se **incorpora Transbank** como actor relevante obligatorio, ya que el codigo actual si evidencia una integracion concreta con Webpay Plus para el pago de cuotas.

## Formula breve para el tablero

- **Actor principal:** Solicitante / Cliente.
- **Actor interno relevante:** Analista o ejecutivo de evaluacion crediticia.
- **Actores externos relevantes:** verificacion de identidad, evaluador de riesgo, firma digital, plataforma de notificaciones y Transbank Webpay Plus.
