# Desarrollo Hito 4
Esta página contiene el desarrollo realizado durante el Hito 3 de **Ingeniería de Software**.

---

## Identificación de 3 concerns importantes y su respectiva explicación

**Concern 1: Seguridad, identidad y control de acceso robusto.**
El cliente necesita cerrar brechas de identidad, privacidad y control de acceso. El diseño actual registra usuarios y hashea passwords, pero la aplicación guarda applicantId/nationalId en localStorage y varios endpoints reciben applicantId desde query/body. Esto permite trazabilidad funcional mínima, pero no una identidad confiable de servidor.
* **Atributos impactados:** seguridad, privacidad, integridad, auditabilidad.
* **Cambios necesarios:** implementar sesión server-side con cookie httpOnly/Secure/SameSite o JWT firmado con cookie segura; agregar middleware requireAuth; derivar applicantId desde la sesión/token y no desde el cliente; proteger loan-requests, payments, notifications, scoring y contract; agregar autorización por propietario y roles internos; remover dependencia funcional de localStorage; agregar CSRF si se usan cookies.

**Concern 2: Fiabilidad y trazabilidad de pagos, cuotas y eventos.**
El cliente requiere trazabilidad completa de estados/eventos y capacidades post-desembolso. El sistema ya tiene loan_status, loan_request_events, loan_installment_payments y workers que generan notificaciones. Sin embargo, las cuotas se calculan dinámicamente, no hay mora persistida, y los workers hacen polling a la base de datos, lo que limita garantías de entrega, reintentos e idempotencia.
* **Atributos impactados:** confiabilidad, consistencia, observabilidad, recuperabilidad.
* **Cambios necesarios:** persistir un ledger de cuotas con vencimiento, monto, estado, mora, paid_at y eventos asociados; registrar PAYMENT_INITIATED, PAYMENT_AUTHORIZED, PAYMENT_FAILED y OVERDUE_CALCULATED; hacer commit de pagos con transacciones e idempotencia por token/buy_order; usar una cola real u outbox robusto con locking, retry y dead-letter en vez de polling simple; agregar conciliación contra Transbank.

**Concern 3: Evolución hacia integraciones reales de firma y pagos.**
El cliente necesita pasar de prototipo académico a integraciones reales. Actualmente la firma digital es simulada y Webpay opera por defecto en integración, aunque el código permite configurar producción con variables de entorno. Esto resuelve demostración, pero no certificación, evidencia legal ni operación productiva.
* **Atributos impactados:** modificabilidad, interoperabilidad, disponibilidad, seguridad, testeabilidad.
* **Cambios necesarios:** introducir adapters PaymentProvider y SignatureProvider; separar mocks de proveedores reales mediante configuración; mover credenciales a secretos y no a docker-compose; almacenar provider_transaction_id, contract_hash, signed_at, evidence_url y resultado de validación; agregar callbacks/webhooks; definir checklist de paso a producción para Transbank, firma digital, logs, monitoreo y manejo de errores.

---

## Análisis de nuestro diseño actual

El diseño actual aborda parcialmente el flujo principal: registro, simulación, creación de solicitud, cambio de estados, firma simulada, visualización de préstamos activos, pagos con Webpay y notificaciones. También hay pruebas del Hito 3 que validan reglas críticas: rechazo de menores de edad y rechazo de solicitud sin applicantId.

La brecha principal es que applicantId funciona como identificador funcional, no como autenticación robusta. Por lo tanto, la arquitectura debe mover la identidad al backend. Con Express/EJS, la opción más directa es express-session con almacenamiento en PostgreSQL; si se separa una SPA futura, JWT firmado con refresh seguro sería razonable.

Para pagos y eventos, la base ya contiene una semilla correcta de trazabilidad, pero falta convertirla en fuente de verdad financiera. El cuadro de cuotas debería persistirse al activar/desembolsar el préstamo, no recalcularse siempre desde la fecha de creación. La mora debe calcularse y registrarse como evento y como dato de cuota.

Para integraciones, conviene aislar Transbank y firma digital detrás de interfaces internas. Así las pruebas usan mocks controlados, integración usa sandbox y producción cambia solo configuración/adapters, no la lógica del dominio.

---

## 3. Trade-offs y riesgos

**Trade-off 1: EJS con React embebido vs SPA separada.**
* **Ventaja actual:** menor complejidad inicial, menos tooling y entrega rápida para el hito.
* **Riesgo:** estado duplicado en navegador, dependencia de localStorage, guards de ruta débiles y menor testeabilidad de flujos complejos.

**Trade-off 2: Worker interno con polling a PostgreSQL vs cola/servicio independiente.**
* **Ventaja actual:** simple de desplegar con Docker Compose y suficiente para demostración.
* **Riesgo:** latencia fija, duplicación si hay múltiples instancias, reintentos poco controlados y falta de dead-letter ante errores repetidos.

**Trade-off 3: Cálculo dinámico de cuotas vs ledger persistido.**
* **Ventaja actual:** menos tablas y cálculo flexible.
* **Riesgo:** no conserva historia financiera inmutable, dificulta mora, conciliación, auditoría y cambios de tasa/condiciones.

**Trade-off 4: Integraciones mock/sandbox vs proveedores reales.**
* **Ventaja actual:** reduce dependencia externa y permite avanzar en pruebas académicas.
* **Riesgo:** criterios de aceptación pueden parecer cumplidos aunque falten certificación, seguridad operacional y evidencia legal.

---

## Revisión de Historias de Usuario
En particular, se trabajó con las historias de usuario `HU003` y `HU004` y `HU005`. Se detalla el trabajo realizado en estas historias de usuario a continuación:

### `HU003 - Gestionar la Aprobación y Firma del Préstamo`
Se hicieron dos modificaciones relevantes en esta historia de usuario que van en pos de reforzar la integridad, la seguridad y el correcto funcionamiento del sitio. Los cambios se describen a continuación:
- **Se reforzó la seguridad en el proceso de firma**: Al momento de confirmar la firma digital, la plataforma solicita un código de verificación de 6 dígitos que debería llegar al correo electrónico del usuario. Anteriormente, se podía ingresar cualquier código y el sistema iba a proceder igualmente, sin la verificación correspondiente... Esto fue modificado con el fin de reforzar la seguridad en el proceso de firma, dejando como únicos códigos válidos el código por defecto `123456`, o bien, el código recibido por el usuario en su correo electrónico.
- **Se estableció un límite de solicitudes simultáneas**: Anteriormente, el sistema permitía crear dos solicitudes simultáneamente, sin esperar a que la primera se termine antes de solicitar una nueva... Esto podía implicar problemas tanto para el usuario como para el correcto funcionamiento de la página: Por un lado, si al usuario se le permite iniciar solicitudes de manera descontrolada, al final es probable que termine con un listado interminable de solicitudes, por lo que encontrar la solicitud definitiva iba a resultar poco eficiente y placentero; por otro lado, para el sitio, tener que almacenar la información de múltiples solicitudes sin terminar iba a ser, aparte de muy costoso, innecesario de implementar (debido a lo recién explicado desde el punto de vista del usuario)... Por lo que esta característica fue modificada y ahora los usuarios solo pueden tener una solicitud abierta, la cual debe cerrarse antes de realizar una nueva.

*NOTA: El desarrollo de la `HU003` demoró 5 horas.*

### `HU004 - Registro, autenticación y gestión de perfil`
A grandes rasgos, la diferencia principal en el sistema es que se cambió la forma en que éste reconoce y recuerda quién está navegando. Antes, la aplicación confiaba ciegamente en un número guardado en el navegador (el localStorage), lo que significaba que cualquier persona podía cambiar ese número fácilmente y ver los préstamos o contratos de otro usuario. Se realizó este cambio y se implementaron sesiones seguras en el servidor (cookies JWT), pues representaba una vulnerabilidad de seguridad crítica; ahora, el sistema es el que controla el acceso de forma segura y criptográfica, garantizando que sea imposible suplantar la identidad de otra persona o acceder a rutas privadas sin haber iniciado sesión correctamente con correo y contraseña.

*NOTA: El desarrollo de la `HU004` demoró 2.5 horas.*

### `HU005 - Pago de cuotas del préstamo`
De manera resumida, el cambio consistió en dejar de calcular matemáticamente las cuotas "al vuelo", pasando a guardarlas permanentemente en una tabla oficial de la base de datos (un Ledger) justo en el instante en que se firma el contrato. Se realizó este cambio por qué un sistema financiero real no puede depender de cálculos momentáneos en memoria; necesita un historial inmutable y trazable de cada cuota para saber exactamente cuál está pagada, cuál está pendiente y poder sumarle recargos por atraso (mora del 5%), además de permitir que pasarelas como Webpay confirmen y marquen como saldadas cuotas específicas sin margen de error.

*NOTA: El desarrollo de la `HU005` demoró 1.5 horas.*

---