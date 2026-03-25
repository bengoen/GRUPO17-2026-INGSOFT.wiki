# Revisión del estado de los requisitos del proyecto base

## Criterio utilizado

La revisión se basa en los requisitos trazables desde:
1. El repositorio actual (`GRUPO12-2025-PROYINF/mi-proyecto-node-docker`).
2. La [Wiki](https://github.com/bengoen/GRUPO17-2026-INGSOFT/wiki) del proyecto (página "[Implementaciones de Historias de Usuario](https://github.com/bengoen/GRUPO17-2026-INGSOFT/wiki/Implementaciones-de-Historias-de-Usuario)").
3. README históricos y documentación acumulada.

Se clasifica cada HU como: `Implementado`, `Parcialmente implementado` o `No implementado`.

| ID | Requisito (HU) | Estado actual | Evidencia | Comentario |
| --- | --- | --- | --- | --- |
| HU001 | Simular un préstamo y registrar la solicitud | `Implementado` | `src/public/js/loanSimulator.js`, `src/routes/loanRequests.js`, `src/views/simulator.ejs`, `db/init/` | Componente React embebido con cálculo bancario realista (TNA, comisión, seguro, CAE). API REST POST /api/loan-requests registra en PostgreSQL. Flujo end-to-end funcional. |
| HU002 | Monitorear el estado de una solicitud de préstamo | `Implementado` | `db/init/001_hu002.sql`, `src/routes/loanStatus.js`, `src/workers/notificationWorker.js`, `src/views/requests.ejs`, `src/views/request_detail.ejs` | Endpoints GET/PATCH para estado y timeline. Worker autónomo procesa notificaciones encoladas. Estados ENUM y tabla de eventos persistida. Flujo HU002 completamente cubierto. |
| HU003 | Gestionar aprobación, contrato, firma digital y préstamos activos | `Implementado` | `src/views/contract.ejs`, `src/views/my_loans.ejs`, `src/routes/loanStatus.js`, `src/utils/installments.js`, endpoints `/requests/:id/contract` y `/my-loans` | Contrato web generado dinámicamente con datos del cliente y resumen del préstamo. Firma digital simulada con código de verificación. Cambio de estado a ACTIVE/DISBURSED. Vista de préstamos activos con tabla de amortización, próximo pago y progreso de cuotas. |
| HU004 | Registro e inicio de sesión del solicitante | `Implementado` | `src/routes/applicants.js`, `src/routes/index.js`, `src/views/register.ejs`, `src/views/login.ejs`, endpoints `/register` y `/login` | Registro con validación de mayoría de edad (≥18), hash bcryptjs de contraseña. Login por RUT/contraseña validado contra hash. Almacenamiento en localStorage para auto-login. Integración automática con solicitudes y préstamos por applicantId. |
| HU005 | Pago de cuotas con Transbank (Webpay Plus) | `Implementado` | `src/routes/payments.js`, `src/views/my_loans.ejs`, `src/views/payment_result.ejs`, tabla `loan_installment_payments`, SDK `transbank-sdk` v6.1.0 | POST /api/payments/loans/:id/installments/next inicia transacción Webpay Plus. GET/POST /api/payments/commit confirma pago y actualiza estado. Botón "Pagar próxima cuota" en tarjeta de préstamo. Ambiente de integración de Transbank funcional. |
| HU006 | Consultar historial de pagos de mis cuotas (Historial + Comprobante simple) | `Implementado` | `src/routes/payments.js` (GET /api/payments/loans/:id), `src/views/my_loans.ejs` (tabla desplegable), tabla `loan_installment_payments` | Endpoint REST devuelve lista completa de pagos por préstamo con cuota, monto, estado y fechas. Vista integrada en /my-loans moestra tabla desplegable/contraible con: Cuota, Monto, Estado, Creado, Pagado. Mensaje "sin pagos" cuando no hay registros. Comprobante simple en payment_result.ejs. |

## Síntesis de la revisión

### Requisitos completamente implementados
- **HU001**  Simulación funcional, registro en BD, cálculos bancarios realistas
- **HU002**  Monitoreo con worker, eventos persistidos, timeline completa
- **HU003**  Contrato, firma digital simulada, préstamos activos con amortización
- **HU004**  Autenticación con hash, auto-login, integración por applicantId
- **HU005**  Integración Transbank Webpay Plus, flujo de pago end-to-end
- **HU006**  Historial de pagos, tabla desplegable, comprobante web

### Estado general del proyecto base
- **Cobertura funcional:** 6/6 historias de usuario implementadas
- **Flujo end-to-end:** Funcional desde simulación hasta pago de cuotas e historial
- **Ambiente técnico:** Node.js + Express + PostgreSQL + React + Docker + Transbank SDK

### Limitaciones técnicas
- Autenticación sin sesión robusta en servidor 
- Firma digital simulada (no integración real con tercero)
- Transbank en ambiente de integración solamente (no producción)
- Cálculo de mora por atrasos no implementado en HU005
- Falta de pruebas automatizadas end-to-end