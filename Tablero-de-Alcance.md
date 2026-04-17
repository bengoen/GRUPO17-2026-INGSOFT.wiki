# 1c. Alcance actual del producto ("as-is")

## Criterio de clasificacion

Este tablero refleja **lo que realmente existe en el repositorio hoy**, no lo que la documentacion declara idealmente.

- **Implementado:** existe flujo visible y evidencia tecnica suficiente en codigo.
- **Parcial:** existe prototipo, mock o cobertura incompleta del flujo.

## Tablero de alcance actual

### Entradas manuales

#### Post-it AS-IS 01. Registro de solicitante
- **Estado:** `Implementado`
- **Descripcion:** El solicitante puede registrarse desde una vista web, ingresando datos personales, domicilio, actividad e ingresos, con validacion basica de campos, mayoria de edad y contrasena hasheada.
- **Evidencia:** `src/views/register.ejs`, `src/routes/index.js`, `src/routes/applicants.js`.
- **Observacion:** El registro ya forma parte del flujo real del producto y no solo de apoyo administrativo.

#### Post-it AS-IS 02. Inicio de sesion y zona privada basica
- **Estado:** `Parcial`
- **Descripcion:** El sistema permite iniciar sesion con RUT y contrasena, mostrar un resumen de "Mi Cuenta" y persistir identidad en el navegador.
- **Evidencia:** `src/views/login.ejs`, `src/routes/index.js`, `src/routes/applicants.js`.
- **Observacion:** La privacidad se resuelve con `localStorage`; no hay sesion real de servidor ni control de acceso robusto por ruta.

#### Post-it AS-IS 03. Simulacion y creacion de solicitud de prestamo
- **Estado:** `Implementado`
- **Descripcion:** Existe un simulador con calculo de cuota, tasa, CAE estimada, desglose de cargos y tabla de amortizacion, que permite confirmar y registrar la solicitud en la base de datos.
- **Evidencia:** `src/public/js/loanSimulator.js`, `src/views/home.ejs`, `src/views/simulator.ejs`, `src/routes/loanRequests.js`.
- **Observacion:** Esta es una funcionalidad end-to-end claramente operativa dentro del prototipo.

#### Post-it AS-IS 04. Evaluacion y cambio de estado de solicitud
- **Estado:** `Parcial`
- **Descripcion:** La solicitud puede pasar por estados como `PENDING_EVAL`, `APPROVED` y `REJECTED`, pero el cambio se realiza manualmente mediante acciones visibles en la interfaz de solicitudes.
- **Evidencia:** `src/views/requests.ejs`, `src/routes/loanStatus.js`, `db/init/001_hu002.sql`.
- **Observacion:** El repositorio no evidencia integracion real con un evaluador de riesgo; hoy el flujo opera como backoffice manual.

#### Post-it AS-IS 05. Revision de contrato y firma digital simulada
- **Estado:** `Parcial`
- **Descripcion:** El cliente puede abrir un contrato generado dinamicamente, revisar sus condiciones e iniciar/confirmar una firma digital simulada con codigo fijo.
- **Evidencia:** `index.js`, `src/views/contract.ejs`, `src/routes/loanStatus.js`, `src/utils/installments.js`.
- **Observacion:** Existe la experiencia de usuario y el cambio de estado, pero no una integracion real con un proveedor de firma.

#### Post-it AS-IS 06. Pago de la proxima cuota
- **Estado:** `Parcial`
- **Descripcion:** El sistema permite iniciar el pago de la siguiente cuota pendiente de un prestamo activo mediante Transbank Webpay Plus.
- **Evidencia:** `src/views/my_loans.ejs`, `src/routes/payments.js`, `src/views/payment_result.ejs`.
- **Observacion:** El flujo de pago existe, pero se restringe a la proxima cuota y no incorpora reglas de mora ni ajuste visible del saldo vencido.

#### Post-it AS-IS 07. Consulta de historial de pagos
- **Estado:** `Parcial`
- **Descripcion:** Desde "Mis Prestamos Activos" el usuario puede desplegar un historial por prestamo con cuota, monto, estado y fechas.
- **Evidencia:** `src/views/my_loans.ejs`, `src/routes/payments.js`.
- **Observacion:** El historial existe, pero el comprobante consultable por cada pago no queda disponible como artefacto persistente desde la propia tabla.

### Entradas automaticas

#### Post-it AS-IS 08. Confirmacion automatica del pago por retorno de Transbank
- **Estado:** `Implementado`
- **Descripcion:** La pasarela retorna un `token_ws`, el backend hace `commit` y actualiza el registro del pago con exito o fallo.
- **Evidencia:** `src/routes/payments.js`, vista `src/views/payment_result.ejs`.
- **Observacion:** Esta es la integracion externa mas concreta del repositorio.

### Procesos autonomos

#### Post-it AS-IS 09. Calculo automatico de cronograma y proxima cuota
- **Estado:** `Implementado`
- **Descripcion:** El sistema calcula cuotas, interes, amortizacion, seguro, cargos, progreso y siguiente cuota pendiente reutilizando una misma logica de negocio.
- **Evidencia:** `src/utils/installments.js`, `src/routes/loanStatus.js`, `src/public/js/loanSimulator.js`.
- **Observacion:** Esta logica compartida da coherencia entre simulador, contrato y prestamos activos.

#### Post-it AS-IS 10. Trazabilidad de eventos por cambios de estado
- **Estado:** `Implementado`
- **Descripcion:** Cada cambio de estado genera eventos persistidos en la base de datos mediante trigger y almacenamiento historico.
- **Evidencia:** `db/init/001_hu002.sql`, `src/routes/loanStatus.js`.
- **Observacion:** La capacidad existe a nivel de datos, aunque no toda esa trazabilidad se expone todavia en la interfaz web.

#### Post-it AS-IS 11. Worker de notificaciones
- **Estado:** `Parcial`
- **Descripcion:** Existe un worker que lee notificaciones encoladas, registra el evento `NOTIFICATION_SENT` y marca la notificacion como enviada.
- **Evidencia:** `src/workers/notificationWorker.js`, `db/init/001_hu002.sql`, `index.js`.
- **Observacion:** El comportamiento actual es mock; no hay envio real por correo o SMS.

### Salidas manuales y notificaciones

#### Post-it AS-IS 12. Consulta de solicitudes y detalle resumido
- **Estado:** `Parcial`
- **Descripcion:** El usuario puede listar solicitudes y consultar un detalle con estado, monto, plazo y accesos al contrato o a prestamos activos.
- **Evidencia:** `src/views/requests.ejs`, `src/views/request_detail.ejs`, `src/routes/loanStatus.js`.
- **Observacion:** Aunque existe endpoint de timeline, la vista no muestra aun la linea de tiempo completa de eventos al usuario final.

#### Post-it AS-IS 13. Contrato web y resumen del prestamo
- **Estado:** `Implementado`
- **Descripcion:** El sistema renderiza un contrato con datos del solicitante, monto, plazo, tasa, cuotas referenciales y resumen financiero del prestamo.
- **Evidencia:** `index.js`, `src/views/contract.ejs`, `src/utils/installments.js`.
- **Observacion:** Esta salida ya es consistente con la formalizacion del flujo actual del prototipo.

#### Post-it AS-IS 14. Vista de prestamos activos, cuotas y resultado de pago
- **Estado:** `Parcial`
- **Descripcion:** El usuario visualiza sus prestamos activos, el proximo pago, el detalle de cuotas y el resultado inmediato del pago realizado.
- **Evidencia:** `src/views/my_loans.ejs`, `src/views/payment_result.ejs`, `src/routes/payments.js`, `src/routes/loanStatus.js`.
- **Observacion:** La vista resuelve bien el flujo principal, pero aun no expone de forma completa estados como cuota vencida, mora o comprobante reconsultable.

#### Post-it AS-IS 15. Notificacion de cambio de estado
- **Estado:** `Parcial`
- **Descripcion:** El sistema genera una notificacion interna al cambiar el estado de una solicitud y deja trazabilidad del envio.
- **Evidencia:** `src/routes/loanStatus.js`, `src/workers/notificationWorker.js`, `db/init/001_hu002.sql`.
- **Observacion:** La salida existe en outbox, logs y eventos; no existe evidencia de entrega real al cliente por un canal externo.

## Sintesis del as-is

El producto actual ya cubre el **flujo principal del prestamo digital** desde la simulacion hasta el pago de cuotas, pero varias capacidades clave siguen siendo **parciales** por depender de simulaciones, trabajo manual o ausencia de integraciones externas reales. En consecuencia, el "as-is" no es un sistema vacio ni solo un diseno: es un **prototipo funcional avanzado**, con fortalezas claras en trazabilidad y pagos, pero aun con brechas relevantes para cerrar el alcance esperado del negocio.


# 1d. Definicion del nuevo alcance del producto ("to-be")

## Criterio de definicion

Los siguientes post-its representan el **alcance nuevo o pendiente** que se propone desarrollar en la siguiente etapa del producto. Todos deben considerarse con estado:

- **Estado:** `Por hacer`

La seleccion se justifica en dos fuentes:

1. **brechas detectadas** entre los criterios de aceptacion documentados y la evidencia real en codigo;
2. **integraciones de negocio** que hoy aparecen solo como simulacion, intervencion manual o capacidad no expuesta al usuario final.

## Tablero de alcance nuevo

### Entradas manuales

#### Post-it TO-BE 01. Verificacion de identidad integrada durante la solicitud
- **Estado:** `Por hacer`
- **Descripcion:** El solicitante debe poder completar la verificacion de identidad con un servicio externo como parte del flujo de solicitud, sin depender solo del registro local.
- **Justificacion:** La HU001 documenta esta validacion como paso explicito del negocio y el repositorio actual no muestra evidencia de integracion real.

#### Post-it TO-BE 02. Sesion segura y acceso privado controlado por servidor
- **Estado:** `Por hacer`
- **Descripcion:** La autenticacion debe evolucionar hacia sesiones o tokens con control de acceso real, de forma que "Mi Cuenta", "Mis Solicitudes" y "Mis Prestamos" no dependan solo de `localStorage`.
- **Justificacion:** El login actual autentica credenciales, pero la privacidad posterior queda resuelta solo en cliente, lo que deja incompleta la zona privada definida por la HU004.

#### Post-it TO-BE 03. Pago de cuotas vencidas con regla de mora visible
- **Estado:** `Por hacer`
- **Descripcion:** El sistema debe soportar el calculo y cobro de recargo por mora cuando una cuota sea pagada despues de su vencimiento, mostrando el monto recalculado al usuario.
- **Justificacion:** El criterio de aceptacion de HU005 exige una regla simple de mora y el codigo actual no la implementa.

#### Post-it TO-BE 04. Consulta de comprobante simple desde el historial
- **Estado:** `Por hacer`
- **Descripcion:** Desde el historial de pagos, el usuario debe poder abrir o consultar un comprobante simple asociado a un pago especifico, con numero de cuota, fecha y monto.
- **Justificacion:** Hoy el comprobante solo aparece inmediatamente despues del `commit` del pago; HU006 pide poder consultarlo desde el historial.

### Entradas automaticas

#### Post-it TO-BE 05. Inicio automatico de evaluacion crediticia con motor de riesgo
- **Estado:** `Por hacer`
- **Descripcion:** Una vez creada y validada la solicitud, el sistema debe interactuar con un evaluador de riesgo para iniciar la evaluacion del historial crediticio del solicitante.
- **Justificacion:** En el estado actual, la aprobacion/rechazo es manual; sin esta integracion el flujo crediticio sigue dependiendo de operacion humana no modelada formalmente.

#### Post-it TO-BE 06. Notificaciones reales por correo y/o SMS
- **Estado:** `Por hacer`
- **Descripcion:** La plataforma debe enviar notificaciones reales ante cambios de estado, hitos de firma y eventos de pago, utilizando canales externos verificables.
- **Justificacion:** HU002 exige notificacion al cliente y hoy solo existe cola interna con procesamiento mock.

#### Post-it TO-BE 07. Integracion efectiva con proveedor de firma digital
- **Estado:** `Por hacer`
- **Descripcion:** El contrato debe enviarse a un proveedor de firma digital real y el sistema debe recibir la confirmacion externa de firma para formalizar el prestamo.
- **Justificacion:** El flujo actual de firma es una simulacion con codigo fijo y no cierra la integracion externa declarada por el negocio.

#### Post-it TO-BE 08. Confirmacion de desembolso real del credito
- **Estado:** `Por hacer`
- **Descripcion:** Luego de la firma exitosa, el sistema debe registrar y comunicar el desembolso efectivo del dinero a la cuenta del solicitante, no solo el cambio de estado a `ACTIVE`.
- **Justificacion:** La HU003 asocia firma exitosa con formalizacion y desembolso; hoy solo se registra el evento `DISBURSEMENT_STARTED`.

### Procesos autonomos

#### Post-it TO-BE 09. Actualizacion automatica del saldo pendiente y estado de cuotas
- **Estado:** `Por hacer`
- **Descripcion:** El sistema debe recalcular y exponer de forma visible el saldo pendiente real del prestamo, marcando cuotas como pagadas, vencidas o con mora.
- **Justificacion:** Actualmente se identifica la proxima cuota y las pagadas, pero la tabla no refleja completamente el estado operativo esperado por HU005.

#### Post-it TO-BE 10. Exposicion de timeline de eventos al solicitante
- **Estado:** `Por hacer`
- **Descripcion:** La linea de tiempo de eventos persistidos debe mostrarse en la interfaz de detalle de solicitud para que el usuario vea cambios de estado, revisiones y notificaciones.
- **Justificacion:** El backend ya registra eventos y dispone de endpoint de timeline, pero la salida no esta integrada en la vista del solicitante.

### Salidas manuales y notificaciones

#### Post-it TO-BE 11. Historial multi-prestamo con comprobantes consultables
- **Estado:** `Por hacer`
- **Descripcion:** La seccion de historial debe permitir navegar entre distintos prestamos activos manteniendo claridad por prestamo y acceso a cada comprobante asociado.
- **Justificacion:** HU006 lo exige como comportamiento observable y hoy el historial se limita a una tabla desplegable por card sin artefacto de comprobante persistente.

#### Post-it TO-BE 12. Confirmacion de inicio de evaluacion para el solicitante
- **Estado:** `Por hacer`
- **Descripcion:** Al completar identidad y enviar la solicitud, el cliente debe recibir una salida clara de que la evaluacion de riesgo ha comenzado.
- **Justificacion:** Este hito aparece en HU001 y actualmente no existe una salida automatica que cierre ese paso del flujo.

## Sintesis del to-be

El nuevo alcance propuesto no parte desde cero: se apoya en un producto ya funcional. Sin embargo, para que el tablero represente la siguiente etapa de desarrollo, los post-its "Por hacer" deben enfocarse en **cerrar brechas de integracion**, **formalizar automatizaciones clave del negocio** y **completar la experiencia privada del solicitante** donde hoy el sistema solo dispone de simulaciones, intervencion manual o salidas incompletas.


