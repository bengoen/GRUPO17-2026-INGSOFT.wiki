# 1c. Alcance actual del producto ("as-is")

## Criterio de clasificación

Este tablero refleja **lo que realmente existe en el repositorio hoy**, no lo que la documentación declara idealmente.

- **Implementado:** existe flujo visible y evidencia técnica suficiente en código.
- **Parcial:** existe prototipo, mock o cobertura incompleta del flujo.

## Tablero de alcance actual

### Entradas manuales

#### Post-it AS-IS 01. Registro de solicitante
- **Estado:** `Implementado`
- **Descripción:** El solicitante puede registrarse desde una vista web, ingresando datos personales, domicilio, actividad e ingresos, con validación básica de campos, mayoría de edad y contraseña hasheada.
- **Evidencia:** `src/views/register.ejs`, `src/routes/index.js`, `src/routes/applicants.js`.
- **Observación:** El registro ya forma parte del flujo real del producto y no solo de apoyo administrativo.

#### Post-it AS-IS 02. Inicio de sesión y zona privada básica
- **Estado:** `Parcial`
- **Descripción:** El sistema permite iniciar sesión con RUT y contraseña, mostrar un resumen de "Mi Cuenta" y persistir identidad en el navegador.
- **Evidencia:** `src/views/login.ejs`, `src/routes/index.js`, `src/routes/applicants.js`.
- **Observación:** La privacidad se resuelve con `localStorage`; no hay sesión real de servidor ni control de acceso robusto por ruta.

#### Post-it AS-IS 03. Simulación y creación de solicitud de préstamo
- **Estado:** `Implementado`
- **Descripción:** Existe un simulador con cálculo de cuota, tasa, CAE estimada, desglose de cargos y tabla de amortización, que permite confirmar y registrar la solicitud en la base de datos.
- **Evidencia:** `src/public/js/loanSimulator.js`, `src/views/home.ejs`, `src/views/simulator.ejs`, `src/routes/loanRequests.js`.
- **Observación:** Esta es una funcionalidad end-to-end claramente operativa dentro del prototipo.

#### Post-it AS-IS 04. Evaluación y cambio de estado de solicitud
- **Estado:** `Parcial`
- **Descripción:** La solicitud puede pasar por estados como `PENDING_EVAL`, `APPROVED` y `REJECTED`, pero el cambio se realiza manually mediante acciones visibles en la interfaz de solicitudes.
- **Evidencia:** `src/views/requests.ejs`, `src/routes/loanStatus.js`, `db/init/001_hu002.sql`.
- **Observación:** El repositorio no evidencia integración real con un evaluador de riesgo; hoy el flujo opera como backoffice manual.

#### Post-it AS-IS 05. Revisión de contrato y firma digital simulada
- **Estado:** `Parcial`
- **Descripción:** El cliente puede abrir un contrato generado dinámicamente, revisar sus condiciones e iniciar/confirmar una firma digital simulada con código fijo.
- **Evidencia:** `index.js`, `src/views/contract.ejs`, `src/routes/loanStatus.js`, `src/utils/installments.js`.
- **Observación:** Existe la experiencia de usuario y el cambio de estado, pero no una integración real con un proveedor de firma.

#### Post-it AS-IS 06. Pago de la próxima cuota
- **Estado:** `Parcial`
- **Descripción:** El sistema permite iniciar el pago de la siguiente cuota pendiente de un préstamo activo mediante Transbank Webpay Plus.
- **Evidencia:** `src/views/my_loans.ejs`, `src/routes/payments.js`, `src/views/payment_result.ejs`.
- **Observación:** El flujo de pago existe, pero se restringe a la próxima cuota y no incorpora reglas de mora ni ajuste visible del saldo vencido.

#### Post-it AS-IS 07. Consulta de historial de pagos
- **Estado:** `Parcial`
- **Descripción:** Desde "Mis Préstamos Activos" el usuario puede desplegar un historial por préstamo con cuota, monto, estado y fechas.
- **Evidencia:** `src/views/my_loans.ejs`, `src/routes/payments.js`.
- **Observación:** El historial existe, pero el comprobante consultable por cada pago no queda disponible como artefacto persistente desde la propia tabla.

### Entradas automáticas

#### Post-it AS-IS 08. Confirmación automática del pago por retorno de Transbank
- **Estado:** `Implementado`
- **Descripción:** La pasarela retorna un `token_ws`, el backend hace `commit` y actualiza el registro del pago con éxito o fallo.
- **Evidencia:** `src/routes/payments.js`, vista `src/views/payment_result.ejs`.
- **Observación:** Esta es la integración externa más concreta del repositorio.

### Procesos autónomos

#### Post-it AS-IS 09. Cálculo automático de cronograma y próxima cuota
- **Estado:** `Implementado`
- **Descripción:** El sistema calcula cuotas, interés, amortización, seguro, cargos, progreso y siguiente cuota pendiente reutilizando una misma lógica de negocio.
- **Evidencia:** `src/utils/installments.js`, `src/routes/loanStatus.js`, `src/public/js/loanSimulator.js`.
- **Observación:** Esta lógica compartida da coherencia entre simulador, contrato y préstamos activos.

#### Post-it AS-IS 10. Trazabilidad de eventos por cambios de estado
- **Estado:** `Implementado`
- **Descripción:** Cada cambio de estado genera eventos persistidos en la base de datos mediante trigger y almacenamiento histórico.
- **Evidencia:** `db/init/001_hu002.sql`, `src/routes/loanStatus.js`.
- **Observación:** La capacidad existe a nivel de datos, aunque no toda esa trazabilidad se expone todavía en la interfaz web.

#### Post-it AS-IS 11. Worker de notificaciones
- **Estado:** `Parcial`
- **Descripción:** Existe un worker que lee notificaciones encoladas, registra el evento `NOTIFICATION_SENT` y marca la notificación como enviada.
- **Evidencia:** `src/workers/notificationWorker.js`, `db/init/001_hu002.sql`, `index.js`.
- **Observación:** El comportamiento actual es mock; no hay envío real por correo o SMS.

### Salidas manuales y notificaciones

#### Post-it AS-IS 12. Consulta de solicitudes y detalle resumido
- **Estado:** `Parcial`
- **Descripción:** El usuario puede listar solicitudes y consultar un detalle con estado, monto, plazo y accesos al contrato o a préstamos activos.
- **Evidencia:** `src/views/requests.ejs`, `src/views/request_detail.ejs`, `src/routes/loanStatus.js`.
- **Observación:** Aunque existe endpoint de timeline, la vista no muestra aún la línea de tiempo completa de eventos al usuario final.

#### Post-it AS-IS 13. Contrato web y resumen del préstamo
- **Estado:** `Implementado`
- **Descripción:** El sistema renderiza un contrato con datos del solicitante, monto, plazo, tasa, cuotas referenciales y resumen financiero del préstamo.
- **Evidencia:** `index.js`, `src/views/contract.ejs`, `src/utils/installments.js`.
- **Observación:** Esta salida ya es consistente con la formalización del flujo actual del prototipo.

#### Post-it AS-IS 14. Vista de préstamos activos, cuotas y resultado de pago
- **Estado:** `Parcial`
- **Descripción:** El usuario visualiza sus préstamos activos, el próximo pago, el detalle de cuotas y el resultado inmediato del pago realizado.
- **Evidencia:** `src/views/my_loans.ejs`, `src/views/payment_result.ejs`, `src/routes/payments.js`, `src/routes/loanStatus.js`.
- **Observación:** La vista resuelve bien el flujo principal, pero aún no expone de forma completa estados como cuota vencida, mora o comprobante reconsultable.

#### Post-it AS-IS 15. Notificación de cambio de estado
- **Estado:** `Parcial`
- **Descripción:** El sistema genera una notificación interna al cambiar el estado de una solicitud y deja trazabilidad del envío.
- **Evidencia:** `src/routes/loanStatus.js`, `src/workers/notificationWorker.js`, `db/init/001_hu002.sql`.
- **Observación:** La salida existe en outbox, logs y eventos; no existe evidencia de entrega real al cliente por un canal externo.

## Síntesis del as-is

El producto actual ya cubre el **flujo principal del préstamo digital** desde la simulación hasta el pago de cuotas, pero varias capacidades clave siguen siendo **parciales** por depender de simulaciones, trabajo manual o ausencia de integraciones externas reales. En consecuencia, el "as-is" no es un sistema vacío ni solo un diseño: es un **prototipo funcional avanzado**, con fortalezas claras en trazabilidad y pagos, pero aún con brechas relevantes para cerrar el alcance esperado del negocio.


# 1d. Definición del nuevo alcance del producto ("to-be")

## Criterio de definición

Los siguientes post-its representan el **alcance nuevo o pendiente** que se propone desarrollar en la siguiente etapa del producto. Todos deben considerarse con estado:

- **Estado:** `Por hacer`

La selección se justifica en dos fuentes:

1. **brechas detectadas** entre los criterios de aceptación documentados y la evidencia real en código;
2. **integraciones de negocio** que hoy aparecen solo como simulación, intervención manual o capacidad no expuesta al usuario final.

## Tablero de alcance nuevo

### Entradas manuales

#### Post-it TO-BE 01. Verificación de identidad integrada durante la solicitud
- **Estado:** `Por hacer`
- **Descripción:** El solicitante debe poder completar la verificación de identidad con un servicio externo como parte del flujo de solicitud, sin depender solo del registro local.
- **Justificación:** La HU001 documenta esta validación como paso explícito del negocio y el repositorio actual no muestra evidencia de integración real.

#### Post-it TO-BE 02. Sesión segura y acceso privado controlado por servidor
- **Estado:** `Por hacer`
- **Descripción:** La autenticación debe evolucionar hacia sesiones o tokens con control de acceso real, de forma que "Mi Cuenta", "Mis Solicitudes" y "Mis Préstamos" no dependan solo de `localStorage`.
- **Justificación:** El login actual autentica credenciales, pero la privacidad posterior queda resuelta solo en cliente, lo que deja incompleta la zona privada definida por la HU004.

#### Post-it TO-BE 03. Pago de cuotas vencidas con regla de mora visible
- **Estado:** `Por hacer`
- **Descripción:** El sistema debe soportar el cálculo y cobro de recargo por mora cuando una cuota sea pagada después de su vencimiento, mostrando el monto recalculado al usuario.
- **Justificación:** El criterio de aceptación de HU005 exige una regla simple de mora y el código actual no la implementa.

#### Post-it TO-BE 04. Consulta de comprobante simple desde el historial
- **Estado:** `Por hacer`
- **Descripción:** Desde el historial de pagos, el usuario debe poder abrir o consultar un comprobante simple asociado a un pago específico, con número de cuota, fecha y monto.
- **Justificación:** Hoy el comprobante solo aparece inmediatamente después del `commit` del pago; HU006 pide poder consultarlo desde el historial.

### Entradas automáticas

#### Post-it TO-BE 05. Inicio automático de evaluación crediticia con motor de riesgo
- **Estado:** `Por hacer`
- **Descripción:** Una vez creada y validada la solicitud, el sistema debe interactuar con un evaluador de riesgo para iniciar la evaluación del historial crediticio del solicitante.
- **Justificación:** En el estado actual, la aprobación/rechazo es manual; sin esta integración el flujo crediticio sigue dependiendo de operación humana no modelada formalmente.

#### Post-it TO-BE 06. Notificaciones reales por correo y/o SMS
- **Estado:** `Por hacer`
- **Descripción:** La plataforma debe enviar notificaciones reales ante cambios de estado, hitos de firma y eventos de pago, utilizando canales externos verificables.
- **Justificación:** HU002 exige notificación al cliente y hoy solo existe cola interna con procesamiento mock.

#### Post-it TO-BE 07. Integración efectiva con proveedor de firma digital
- **Estado:** `Por hacer`
- **Descripción:** El contrato debe enviarse a un proveedor de firma digital real y el sistema debe recibir la confirmación externa de firma para formalizar el préstamo.
- **Justificación:** El flujo actual de firma es una simulación con código fijo y no cierra la integración externa declarada por el negocio.

#### Post-it TO-BE 08. Confirmación de desembolso real del crédito
- **Estado:** `Por hacer`
- **Descripción:** Luego de la firma exitosa, el sistema debe registrar y comunicar el desembolso efectivo del dinero a la cuenta del solicitante, no solo el cambio de estado a `ACTIVE`.
- **Justificación:** La HU003 asocia firma exitosa con formalización y desembolso; hoy solo se registra el evento `DISBURSEMENT_STARTED`.

### Procesos autónomos

#### Post-it TO-BE 09. Actualización automática del saldo pendiente y estado de cuotas
- **Estado:** `Por hacer`
- **Descripción:** El sistema debe recalcular y exponer de forma visible el saldo pendiente real del préstamo, marcando cuotas como pagadas, vencidas o con mora.
- **Justificación:** Actualmente se identifica la próxima cuota y las pagadas, pero la tabla no refleja completamente el estado operativo esperado por HU005.

#### Post-it TO-BE 10. Exposición de timeline de eventos al solicitante
- **Estado:** `Por hacer`
- **Descripción:** La línea de tiempo de eventos persistidos debe mostrarse en la interfaz de detalle de solicitud para que el usuario vea cambios de estado, revisiones y notificaciones.
- **Justificación:** El backend ya registra eventos y dispone de endpoint de timeline, pero la salida no está integrada en la vista del solicitante.

### Salidas manuales y notificaciones

#### Post-it TO-BE 11. Historial multi-préstamo con comprobantes consultables
- **Estado:** `Por hacer`
- **Descripción:** La sección de historial debe permitir navegar entre distintos préstamos activos manteniendo claridad por préstamo y acceso a cada comprobante asociado.
- **Justificación:** HU006 lo exige como comportamiento observable y hoy el historial se limita a una tabla desplegable por card sin artefacto de comprobante persistente.

#### Post-it TO-BE 12. Confirmación de inicio de evaluación para el solicitante
- **Estado:** `Por hacer`
- **Descripción:** Al completar identidad y enviar la solicitud, el cliente debe recibir una salida clara de que la evaluación de riesgo ha comenzado.
- **Justificación:** Este hito aparece en HU001 y actualmente no existe una salida automática que cierre ese paso del flujo.

## Síntesis del to-be

El nuevo alcance propuesto no parte desde cero: se apoya en un producto ya funcional. Sin embargo, para que el tablero represente la siguiente etapa de desarrollo, los post-its "Por hacer" deben enfocarse en **cerrar brechas de integración**, **formalizar automatizaciones clave del negocio** y **completar la experiencia privada del solicitante** donde hoy el sistema solo dispone de simulaciones, intervención manual o salidas incompletas.