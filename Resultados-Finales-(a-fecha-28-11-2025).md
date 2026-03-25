# Resultados Finales (a fecha 28/11/2025, al terminar A&DSW)

## 1. ¿Qué logramos implementar? (visión general)

A nivel funcional, el sistema hoy cubre **casi todo el ciclo de vida de un préstamo de consumo digital**:

* Desde **simular y solicitar** un préstamo (HU001),
* pasando por **registro y autenticación de solicitantes** (HU004),
* **monitoreo del estado** de las solicitudes y notificaciones automáticas (HU002),
* **revisión y firma del contrato**, activación del préstamo y visualización de **préstamos activos + cuotas** (HU003),
* hasta el **pago de cuotas con Transbank Webpay Plus** (HU005),
* y la **consulta del historial de pagos con comprobante simple dentro del portal** (HU006).

Todo esto montado sobre:

* **Node.js + Express**
* **PostgreSQL**
* **Docker Compose**
* Front con vistas EJS + un módulo React para el simulador.

La implementación es coherente con las HU definidas: cada funcionalidad que existe en la app se puede trazar hacia una o más historias de usuario.

---

## 2. Matriz de trazabilidad: funcionalidades ↔ Historias de Usuario

Estas con las **principales funcionalidades** del sistema.

### 2.1 Matriz Funcionalidades – Historias de Usuario

| #  | Funcionalidad principal                                                                                                            | HU relacionadas                                              | Estado de implementación                                                                                                                                          |
| -- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | **Simulador de Préstamos (React) + creación de solicitudes**                                                                       | **HU001 – Simular y Solicitar un Préstamo Digital**          | **Completa**. Simulación con lógica bancaria (tasa, comisión, seguro, cuadro de amortización, CAE) y creación de solicitud en estado `PENDING_EVAL`.              |
| 2  | **Registro de solicitantes y autenticación (login / mi cuenta)**                                                                   | **HU004 – Registro, Autenticación y Gestión de Perfil**      | **Completa**. Registro con RUT+contraseña (hash con bcrypt), login, “Mi Cuenta” y uso de `applicantId` para filtrar solicitudes y préstamos.                      |
| 3  | **Gestión de solicitudes y monitoreo de estado**                                                                                   | **HU002 – Monitorear el Estado de mi Solicitud de Préstamo** | **Completa**. Endpoints para consultar y cambiar estado, vista “Mis Solicitudes”, timeline de eventos, estados (`PENDING_EVAL`, `APPROVED`, `REJECTED`, etc.).    |
| 4  | **Worker de notificaciones y registro de eventos**                                                                                 | **HU002** (notificaciones de cambios de estado)              | **Completa**. Worker que procesa cola de notificaciones, genera `NOTIFICATION_SENT`, registra `STATE_CHANGED` por trigger, y se ve en `/timeline`.                |
| 5  | **Contrato web del préstamo + firma digital simulada**                                                                             | **HU003 – Gestionar la Aprobación y Firma del Préstamo**     | **Completa**. Vista de contrato, eventos `CONTRACT_REVIEWED`, `CONTRACT_SIGNED`, `DISBURSEMENT_STARTED`, cambio a estado `ACTIVE`.                                |
| 6  | **Visualización de Préstamos Activos y detalle de cuotas**                                                                         | **HU003**                                   | **Completa**. Vista `/my-loans` con tarjetas de préstamos activos, próximo pago, progreso y tabla de amortización usando lógica compartida de cuotas.             |
| 7  | **Pago de la próxima cuota con Transbank Webpay Plus (ambiente integración)**                                                      | **HU005 – Pago de Cuotas del Préstamo**                      | **Completa**. Integración con `transbank-sdk`, creación de transacción, commit, tabla `loan_installment_payments`, botón “Pagar próxima cuota” desde `/my-loans`. |
| 8  | **Recalculo de cuotas con marca de pagadas y próxima cuota pendiente**                                                             | **HU003**, **HU005**                                         | **Completa**. `GET /api/loan-requests/:id/installments` ahora marca `paid`, `paidInstallments` y `nextInstallment` según los pagos registrados.                   |
| 9  | **Historial de pagos por préstamo + comprobante simple en la web**                                                                 | **HU006 – Consultar historial de pagos de mis cuotas**       | **Completa**. `GET /api/payments/loans/:id` lista pagos desde `loan_installment_payments`, `/my-loans` muestra tabla de historial y detalle simple por cuota.     |
| 10 | **Navegación integrada por rol de solicitante (home → simulador → solicitudes → contrato → préstamos activos → pago → historial)** | HU001, HU002, HU003, HU004, HU005, HU006                     | **Completa** a nivel de flujo principal. Un solicitante puede hacer casi todo el ciclo dentro del portal.                                                         |


---

## 3. Aspectos trabajados vs. objetivos del proyecto

Tomando los objetivos que teníamos:

### 3.1 Objetivos de Producto (Negocio)

1. **Reducir el tiempo de aprobación/desembolso a ≤ 24 horas**

   * En el prototipo no medimos horas reales ni SLA, pero:

     * El flujo **de evaluación y cambio de estado** está automatizado vía API y puede cambiar de `PENDING_EVAL` a `APPROVED` en segundos.
     * El **desembolso simulado** ocurre inmediatamente al firmar (`ACTIVE`/`DISBURSED`).
       ➜ **Cumplido a nivel de diseño y prototipo**: el sistema está preparado para lograr tiempos muy inferiores a 24 horas si se conecta a sistemas reales de evaluación.

2. **Mejorar eficiencia operativa y reducir costo por préstamo**

   * Procesos que antes serían manuales ahora son:

     * **Simulación automática** (sin interacción de ejecutivo).
     * **Solicitud y registro de solicitantes** vía web.
     * **Cambio de estado + notificaciones** automatizadas con worker.
     * **Pago de cuotas digital** con Transbank.
       ➜ **Cumplido a nivel conceptual y de automatización**: se demuestra cómo se reducirían horas-hombre y tareas repetitivas.

3. **Recuperar participación de mercado (+40% en canal digital)**

   * No se puede medir participación real en un prototipo, pero:

     * Se implementó una **experiencia end-to-end 100% digital**, competitiva con la banca online.
       ➜ **Parcial**: no se mide el 40%, pero se entrega la base tecnológica para un canal digital escalable.

4. **Elevar satisfacción del cliente (NPS > 50)**

   * No se aplicó encuesta NPS en la app, pero:

     * Se agregan funcionalidades de alto impacto en UX: simulador visual, “Mis préstamos”, pago online, historial y comprobantes simples.
       ➜ **Parcial / conceptual**: no se midió NPS, pero se diseñó con foco en experiencia del usuario.

---

### 3.2 Objetivos del Proyecto (Implementación)

1. **Desarrollar una plataforma digital segura, escalable y funcional**

   * **Funcional**: flujo crítico completo de préstamo digital implementado (HU001–HU006).
   * **Seguridad**:

     * Contraseñas hasheadas con bcrypt.
     * Sesiones simuladas con applicantId, sin exponer datos de otros usuarios.
   * **Escalable**:

     * Arquitectura separada por rutas, workers, tablas específicas para eventos y pagos.
     * Integración con un proveedor externo (Transbank) desacoplada vía router de pagos.
       ➜ **Mayormente cumplido** para el alcance del ramo.

2. **Alta disponibilidad y fiabilidad (99.8%)**

   * No se midió disponibilidad real, pero se usó:

     * **Docker Compose** para que app + DB levanten de forma reproducible.
     * Manejo de errores en worker y APIs.
       ➜ **Parcial**: no hay monitoreo ni métricas, pero sí una base técnica estable y reproducible.

---

## 4. ¿Fue un éxito el proyecto?

### Respuesta corta:

**Sí, fue un éxito desde el punto de vista del ramo y de las limitaciones.** 

### ¿Por qué?

* Se implementó un **flujo casi completo de préstamos de consumo digital**:

  * Simulación → Solicitud → Evaluación → Contrato → Activación → Cuotas → Pago → Historial.
* Todas las historias de usuario priorizadas (HU001–HU006) tienen:

  * Implementación concreta,
  * Documentación clara,
  * Forma de ser probadas (endpoints y vistas específicas).
* Se integró al sistema un **servicio externo real** (Transbank Webpay Plus en ambiente de integración), lo que sube muchísimo el nivel del proyecto respecto a simples mocks.
* El diseño se mantuvo **coherente con el modelo de dominio** y los objetivos del negocio:

  * Applicant, LoanRequest, LoanStatus, Events, Notifications, Payments, Installments.

---

## 5. Factores que influyeron en el resultado

### Factores que ayudaron al éxito

* **Diseño incremental por HU**:
  Cada hito fue agregando una capa sobre el anterior: primero simulador, luego estados y notificaciones, luego contrato y cuotas, luego pago, luego historial. Eso hizo más fácil mantener coherencia.

* **Reutilización de lógica común**:

  * La lógica de cálculo de cuotas (`installments`) se reutiliza en simulador, contrato y “Mis Préstamos Activos”.
  * Esto evita incoherencias y errores de cálculo entre distintas partes del sistema.

* **Uso de base de datos real y triggers**:

  * Postgres + tablas bien separadas (`loan_requests`, `loan_request_events`, `notifications`, `loan_installment_payments`, etc.).
  * Trigger para `STATE_CHANGED` automatiza auditoría del sistema.

* **Integración con un servicio externo real (Transbank)**:

  * Obliga a respetar flujos serios: tokens, returnUrl, commit, manejo de estados de pago.
  * Demuestra que el sistema está preparado para operar en un entorno real.

* **Enfoque en la perspectiva del usuario**:

  * Vistas como `/simulator`, `/requests`, `/requests/:id/contract`, `/my-loans` están pensadas desde lo que el cliente hace y ve, no solo desde lo técnico.

### Factores que limitaron (o que dejarían trabajo futuro)

* **Medición de objetivos de negocio reales**:

  * No se midió tiempo real de aprobación (SLA), NPS, ni participación de mercado. Eso requeriría producción real y datos de clientes.
* **Seguridad avanzada y cumplimiento normativo**:

  * Aunque se encriptan contraseñas, no hay todavía:

    * 2FA,
    * manejo de sesiones con JWT/refresh tokens,
    * políticas de bloqueo de cuentas,
    * cumplimiento formal de normativas financieras/BCCh/CMF.





