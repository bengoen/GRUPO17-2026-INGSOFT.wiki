# Implementaciones de Historias de Usuario
A continuación, presentamos todos los avances en la implementación de cada historia de usuario. Documentando qué se agregó y el uso práctico:

El siguiente link corresponde al video realizado mostrando los últimos avances de este proyecto: https://www.youtube.com/watch?v=6m2Hu3v8xDA

---

## HU001 – Simular Préstamo (React + Node + PostgreSQL)
Este hito agrega un simulador de préstamos realista, integrado a la página existente pero implementado con React en el front y Node.js + PostgreSQL en el back.

### ¿Qué se agregó?
- Componente React embebido que permite simular un préstamo directamente en la sección "Simula Tu Préstamo Ideal".
- Cálculo bancario realista:
  - Tasa anual nominal (TNA) por tramos según monto y plazo; convertida a tasa efectiva mensual.
  - Comisión de apertura financiada (1.2%), cargo fijo mensual y seguro mensual sobre saldo.
  - Cuadro de amortización mensual completo (interés, amortización, seguro, cargo, pago, saldo).
  - CAE (APR) estimada mediante IRR de los flujos.
  - Tarjetas de “opciones rápidas” para comparar distintos plazos.
- API REST para registrar la simulación como solicitud pendiente: `POST /api/loan-requests` (guarda en PostgreSQL).

#### Archivos modificados/añadidos
- `src/public/js/loanSimulator.js`: Componente React (sin JSX) con lógica de simulación, amortización y envío a la API.
- `src/public/css/styles.css`: Estilos del simulador (`.simulator-*`, `.offer-*`, tabla de amortización) respetando el look & feel existente.
- `src/views/partials/head.ejs`: Carga de React/ReactDOM desde `node_modules` vía `/vendor` y del script del simulador.
- `index.js`: `express.json()`, estático `/vendor` a `node_modules`, y nueva ruta `/api/loan-requests`.
- `src/routes/loanRequests.js`: Nueva ruta para crear solicitudes; crea tabla si no existe.
- `package.json`: Se agrega `react-dom` como dependencia.

#### Página dedicada del simulador
- Nueva ruta `GET /simulator` que muestra el simulador en una página propia además de la sección de la home.

#### Registro de solicitantes
- Nueva página: `GET /register` con formulario para registrarse como solicitante (datos personales, domicilio con comprobante, actividad/ingresos y opcional historial financiero). Valida mayoría de edad (≥18).
- API: `POST /api/applicants` para registrar vía JSON (útil para pruebas o front futuro).
- Las solicitudes de préstamo (`/api/loan-requests`) aceptan opcional `applicantId` para asociar la simulación a un solicitante.

### Cómo usar
1. Levantar con Docker (recomendado):
   - `docker compose up --build`
   - Abrir `http://localhost:3000`
2. O sin Docker (requiere PostgreSQL y variables `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`):
   - `npm install`
   - `npm run dev`
   - `http://localhost:3000`

### Flujo HU001 cubierto
- El cliente ingresa monto y plazo y ve cuota estimada, tasa mensual, desglose de seguros/cargos y totales.
- Puede comparar plazos sugeridos y ver tabla de amortización.
- Al “Confirmar simulación”, se registra una solicitud con estado `PENDING` en la base de datos.

### Notas
- Los parámetros de tasas, comisión, seguro y cargo fijo son configurables en `loanSimulator.js` para iterar rápidamente con el equipo.
- Para levantar los servicios del Docker recordar: `docker-compose up -d`
- Haciendo simplemente eso ya podemos usar la página.

---

## HU002 – Monitorear el Estado de mi Solicitud de Préstamo (Node.js + PostgreSQL + Worker)
Este hito implementa el monitoreo del estado de las solicitudes de préstamo, incluyendo la actualización de estado, la generación de eventos y el envío simulado de notificaciones a través de un *worker* interno.

### ¿Qué se agregó?
- **Endpoints REST** para consultar y actualizar el estado de las solicitudes:
  - `GET /api/loan-requests?applicantId=1` → lista solicitudes por usuario.
  - `GET /api/loan-requests/:id/status` → obtiene el estado actual y posibles próximas acciones.
  - `PATCH /api/loan-requests/:id/status` → cambia el estado y encola una notificación.
  - `GET /api/loan-requests/:id/timeline` → devuelve el historial de eventos asociados.
- **Worker de notificaciones (notificationWorker.js)**:
  - Procesa periódicamente las notificaciones encoladas.
  - Inserta en la tabla `loan_request_events` el evento `NOTIFICATION_SENT`.
  - Actualiza el estado de la notificación a `SENT`.
- **Eventos automáticos registrados en base de datos:**
  - `STATE_CHANGED` → al modificar el estado.
  - `NOTIFICATION_SENT` → cuando el worker procesa la notificación.

#### Archivos modificados / añadidos
- `src/routes/loanStatus.js`  
  Define todos los endpoints HU002 y gestiona el cambio de estado con `::loan_status` y encolado de notificaciones.
- `src/workers/notificationWorker.js`  
  Worker en background que procesa la tabla `notifications`, genera eventos `NOTIFICATION_SENT` y actualiza el estado `SENT`.
- `src/views/requests.ejs`  
  Vista para listar las solicitudes y visualizar el estado actual.
- `src/views/request_detail.ejs`  
  Vista detallada que consulta dinámicamente el estado y línea de tiempo mediante `fetch`.
- `index.js`  
  Se integra el router HU002:
  ```js
  const loanStatusRouterFactory = require('./src/routes/loanStatus');
  app.use('/api', loanStatusRouterFactory(pool));

  Y se inicializa el worker:

  const startNotificationWorker = require('./src/workers/notificationWorker');
  startNotificationWorker(pool);

#### Cambios en la base de datos
- Script de inicialización `db/init/001_hu002.sql`:
  - Crea el tipo `ENUM loan_status` con valores válidos (`PENDING_EVAL`, `APPROVED`, `REJECTED`, `CONTRACT_PENDING`, `CONTRACT_SIGNED`, `ACTIVE`, `DISBURSED`).
  - Tablas adicionales:
    - `loan_request_events` → registro histórico de cambios y notificaciones.
    - `notifications` → cola de mensajes pendientes/enviados.
  - Trigger `on_lr_state_change` → registra automáticamente un evento `STATE_CHANGED` al actualizar el estado en `loan_requests`.

### Cómo usar
1. Levantar el entorno Docker
   - docker compose up -d
2. Crear una solicitud
   - Invoke-RestMethod -Uri "http://localhost:3000/api/loan-requests" `
     -Method POST -ContentType "application/json" `
     -Body '{"amount":1000000,"termMonths":12,"monthlyRate":0.02,"monthlyPayment":95000,"applicantId":1}'
3. Consultar estado
   - Invoke-RestMethod -Uri "http://localhost:3000/api/loan-requests/1/status" -Method GET
4. Cambiar estado (dispara notificación)
   - Invoke-RestMethod -Uri "http://localhost:3000/api/loan-requests/1/status" `
    -Method PATCH -ContentType "application/json" `
    -Body '{"status":"APPROVED"}'
5. Ver timeline
   - Invoke-RestMethod -Uri "http://localhost:3000/api/loan-requests/1/timeline" -Method GET
6. Ver logs
   - docker compose logs -f app
   - Debe aparecer:
   - [NOTIFY] status_changed via EMAIL for LR 1 { newStatus: 'APPROVED' }

### Flujo HU002 cubierto
  - El cliente puede consultar sus solicitudes y ver su estado actual.
  - Al cambiar de estado, se registra un evento STATE_CHANGED y se encola una notificación.
  - El worker procesa las notificaciones y genera NOTIFICATION_SENT.
  - El usuario puede revisar todo el historial en /api/loan-requests/:id/timeline o en la vista /requests/:id.

### Notas
  - El worker se ejecuta cada 5 segundos y maneja hasta 20 notificaciones pendientes por ciclo.
  - El flujo es completamente autónomo y extensible para nuevos canales (SMS, push, etc).

---

## HU003 – Gestionar la Aprobación y Firma del Préstamo (Contrato + Firma Digital + Préstamos Activos)
Esta HU implementa el flujo completo de formalización del préstamo: desde la revisión del contrato y la firma digital simulada, hasta la visualización de los préstamos activos y sus cuotas.

### ¿Qué se agregó?
- **Contrato web del préstamo**
  - Vista `GET /requests/:id/contract` donde el cliente puede revisar un contrato generado en base a la solicitud de préstamo.
  - El contrato incluye:
    - Datos del cliente (nombre, RUT/RUN, email) asociados al `applicantId` de la solicitud.
    - Monto solicitado, plazo en meses, tasa mensual estimada y cuota mensual.
    - Un cuadro referencial con las primeras cuotas, mostrando capital, interés, pago total y fecha estimada de vencimiento.
  - El cálculo del cuadro de cuotas se realiza en `src/utils/installments.js`, reutilizando la misma lógica de simulación (comisión de apertura financiada, seguro mensual y cargo fijo).
- **Proceso de firma digital (simulado)**
  - Desde el detalle de una solicitud (`GET /requests/:id`) o el listado (`GET /requests`) se habilita el botón **“Revisar y firmar contrato”** cuando el estado del préstamo es `APPROVED` o `CONTRACT_PENDING`.
  - En la vista de contrato (`/requests/:id/contract`):
    - El cliente revisa el texto legal y el resumen del préstamo.
    - Al presionar **“Estoy de acuerdo, continuar a firma digital”**, el front llama a  
      `POST /api/loan-requests/:id/contract/start-sign`, que:
      - Registra un evento `CONTRACT_SENT_TO_SIGNATURE` en la tabla de eventos.
      - Cambia el estado a `CONTRACT_PENDING` (si estaba `APPROVED`).
    - Luego se solicita un código de verificación (simulado, por ejemplo `123456`); al confirmarlo se llama a  
      `POST /api/loan-requests/:id/contract/confirm-sign`, que:
      - Registra los eventos `CONTRACT_SIGNED` y `DISBURSEMENT_STARTED`.
      - Actualiza el estado del préstamo a `ACTIVE`, lo que representa un contrato firmado y el inicio del desembolso.
- **Préstamos activos y cuotas**
  - Nueva vista `GET /my-loans` que lista los préstamos activos del cliente:
    - Se obtiene el `applicantId` del usuario actual desde `localStorage` (configurado en HU004 al registrarse/iniciar sesión).
    - Se consume `GET /api/loan-requests?applicantId=<id>` y se filtran estados `ACTIVE`, `DISBURSED` y `CONTRACT_SIGNED`.
  - Por cada préstamo activo se muestra una tarjeta (card) que incluye:
    - Título con `Préstamo #ID` y monto original solicitado.
    - Estado legible (Activo, Desembolsado, Contrato firmado) con un *badge* de color (verde para activo, azul para estados finalizados).
    - Próximo pago y progreso:
      - Se consulta `GET /api/loan-requests/:id/installments` para obtener el cuadro de cuotas.
      - Se calcula el “próximo pago” como la primera cuota estimada y se muestra como `Próximo pago: $monto el fecha`.
      - Se indica el progreso como texto del estilo `Cuota 1 de N`.
    - Botón **“Ver detalle”** que expande un acordeón con la tabla de amortización, mostrando por cada cuota:
      - Número de cuota.
      - Fecha de vencimiento estimada.
      - Capital.
      - Interés.
      - Total a pagar.
      - Saldo restante.

#### Archivos modificados/añadidos
- Backend
  - `src/utils/installments.js` → lógica compartida de cálculo de cuotas (usada en el contrato y en “Mis préstamos activos”).  
  - `src/routes/loanStatus.js` → endpoints `status`, `installments` y `contract/*` para HU003.  
  - `index.js` → rutas de vistas `/requests/:id/contract` y `/my-loans`.
- Frontend
  - `src/views/contract.ejs` → contrato web con resumen del préstamo y pasos de firma digital simulada.  
  - `src/views/my_loans.ejs` → tarjetas de préstamos activos del usuario actual, con resumen, próximo pago, progreso y tabla de amortización desplegable.  
  - `src/views/request_detail.ejs` → resumen de la solicitud con estado legible y navegación hacia contrato y préstamos activos.  
  - `src/views/partials/header.ejs` → enlace “Mis Préstamos Activos” en la barra de navegación.

#### Endpoints y vistas clave
- **Vistas**
  - `GET /requests/:id`  
    - Muestra un resumen de la solicitud (estado legible, fecha de última actualización, monto, plazo y cuota) y botones para:
      - “Revisar y firmar contrato” (lleva a `/requests/:id/contract`).
      - “Ver préstamos activos” (lleva a `/my-loans` usando el `applicantId` actual).
  - `GET /requests/:id/contract`  
    - Muestra el contrato legal con resumen del préstamo y guía al usuario por el proceso de firma digital simulada.
  - `GET /my-loans`  
    - Lista las tarjetas de préstamos activos para el solicitante logueado y permite ver el detalle de las cuotas.
- **API (implementadas en `src/routes/loanStatus.js`)**
  - `GET /api/loan-requests/:id/status`  
    - Devuelve `status`, `updated_at` y un arreglo `next_actions` con acciones siguientes sugeridas (por ejemplo `REVIEW_CONTRACT`, `VIEW_INSTALLMENTS`).
  - `GET /api/loan-requests/:id/installments`  
    - Calcula el cuadro de cuotas (capital, interés, seguro, cargo, pago total, saldo restante) a partir de los datos del préstamo y devuelve también un resumen de totales.
  - `POST /api/loan-requests/:id/contract/review`  
    - Registra un evento `CONTRACT_REVIEWED` para auditar que el cliente revisó el contrato.
  - `POST /api/loan-requests/:id/contract/start-sign`  
    - Simula el envío del contrato al proveedor de firma digital y cambia el estado a `CONTRACT_PENDING` cuando corresponde.
  - `POST /api/loan-requests/:id/contract/confirm-sign`  
    - Simula la confirmación de firma digital, registra los eventos de firma y desembolso, y actualiza el estado a `ACTIVE`.

### Cómo usar HU003 desde la página
1. Simular y crear una solicitud (HU001) desde `/simulator` o la sección “Simula tu préstamo ideal” en la home.  
2. Registrar o iniciar sesión (HU004) para asociar la simulación a un solicitante (`applicantId`).  
3. Aprobar la solicitud (HU002) cambiando su estado a `APPROVED` (vía API o botones internos).  
4. Entrar a **“Mis Solicitudes”** (`/requests`), abrir la solicitud (`/requests/:id`) y usar el botón **“Revisar y firmar contrato”** para ir a `/requests/:id/contract`.  
5. Revisar el contrato, continuar a firma digital y confirmar con el código simulado para que el préstamo pase a estado `ACTIVE`.  
6. Ir a **“Mis Préstamos Activos”** (`/my-loans`) para ver las tarjetas de los préstamos activos y, si se desea, desplegar el detalle de cuotas mediante el botón **“Ver detalle”**.

---

## HU004 – Registro e Inicio de Sesión (Register/Login + Mi Cuenta)
Esta HU agrega un flujo de autenticación básico para solicitantes, con registro usando RUT y contraseña, una sección **“Mi Cuenta”** y la integración de identidad.

### ¿Qué se agregó?
- **Contraseñas seguras:**  
  - Se usa `bcryptjs` para hashear contraseñas en la tabla `applicants`.
- **Registro (`/register`):**
  - Formulario con contraseña y validación.
  - Guarda `applicantId` y `nationalId` en `localStorage` para auto-login.
- **Inicio de sesión y Mi Cuenta (`/login`):**
  - **Login:** Valida RUT y contraseña contra el hash.
  - **Mi Cuenta:** Si ya hay sesión (`localStorage`), muestra el perfil del usuario y botón de "Cerrar sesión".
- **Integración con Solicitudes y Préstamos:**
  - Las vistas `requests.ejs` y `my_loans.ejs` ahora detectan automáticamente el usuario logueado (desde `localStorage`) para filtrar la información y mostrar solo lo que corresponde a ese usuario.

### Flujo HU004 cubierto
1. El usuario se registra en `/register` → queda logueado.
2. Entra a **“Mi Cuenta”** (`/login`) → ve sus datos.
3. En **“Mis Solicitudes”** y **“Mis Préstamos”** ve solo su información privada.

---

## HU005 – Pago de Cuotas con Transbank (Webpay Plus + Node.js + PostgreSQL)
Esta HU agrega el flujo de **pago de la cuota más próxima** de cada préstamo activo utilizando **Transbank Webpay Plus** en ambiente de integración, integrado con la página existente de **“Mis Préstamos Activos”**.

### ¿Qué se agregó?
- **Integración con Transbank Webpay Plus (SDK oficial):**
  - Se incorpora la dependencia `transbank-sdk` (versión `^6.1.0`) al proyecto Node.js.
  - Se configura una transacción Webpay Plus en ambiente de **integración** usando los códigos de comercio y API keys de integración (`IntegrationCommerceCodes.WEBPAY_PLUS`, `IntegrationApiKeys.WEBPAY`), con posibilidad de override vía variables de entorno:
    - `TB_ENV` (`INTEGRATION`/`PROD`),
    - `TB_COMMERCE_CODE`,
    - `TB_API_KEY`.

- **Nueva tabla de pagos de cuotas: `loan_installment_payments`**
  - Registra los intentos de pago por Transbank a nivel de **cuota de préstamo**:
    - `id` (PK, `SERIAL`)
    - `loan_request_id` (`INTEGER` FK → `loan_requests.id`)
    - `installment` (`INTEGER`) – número de cuota.
    - `amount` (`NUMERIC(12,2)`) – monto cobrado en CLP.
    - `currency` (`TEXT`, default `CLP`).
    - `status` (`TEXT`) – `INITIATED`, `AUTHORIZED`, `FAILED`, etc.
    - `transbank_token`, `transbank_buy_order`, `transbank_session_id`.
    - `response` (`JSONB`) – respuesta cruda de Transbank (create/commit).
    - `created_at`, `updated_at`, `paid_at`.
  - Índices adicionales:
    - `idx_installments_loan` en `loan_request_id`.
    - `idx_installments_token` en `transbank_token`.
  - La tabla se crea desde el backend mediante `CREATE TABLE IF NOT EXISTS` cuando se invoca la API de pagos por primera vez.

- **Nueva API REST de pagos de cuotas (Transbank):**
  - `POST /api/payments/loans/:id/installments/next`  
    - Determina la **cuota pendiente más próxima** del préstamo `:id` y crea una transacción Webpay Plus.
    - Valida que el préstamo esté en estado **activo**:
      - Acepta estados `ACTIVE`, `DISBURSED`, `CONTRACT_SIGNED`.
    - Construye el cuadro de cuotas usando la misma lógica que HU003 (`buildInstallmentSchedule`).
    - Consulta `loan_installment_payments` para detectar cuotas ya pagadas (`status IN ('AUTHORIZED','PAID')`).
    - Selecciona la cuota pendiente con vencimiento más cercano (posterior o igual a la fecha actual; si todas son pasadas, toma la primera pendiente).
    - Llama a `WebpayPlus.Transaction.create(buyOrder, sessionId, amount, returnUrl)` con:
      - `buyOrder = "LR<loanId>-I<installment>-<timestamp>"`
      - `sessionId = "LR<loanId>-I<installment>"`
      - `amount` = monto redondeado de la cuota (`totalPayment`) en CLP.
      - `returnUrl = <host>/api/payments/commit`.
    - Persiste un registro en `loan_installment_payments` con estado `INITIATED`.
    - Devuelve JSON:
      ```jsonc
      {
        "ok": true,
        "loanId": 1,
        "installment": 3,
        "amount": 123456,
        "token": "token_ws",
        "url": "https://webpay3gint.transbank.cl/webpayserver/initTransaction"
      }
      ```

  - `GET /api/payments/commit`  
  - `POST /api/payments/commit`  
    - Endpoint de **retorno** configurado como `returnUrl` en Webpay (soporta GET y POST).
    - Recibe `token_ws` (o `TBK_TOKEN`) desde Transbank.
    - Busca el registro correspondiente en `loan_installment_payments` usando `transbank_token`.
    - Invoca `WebpayPlus.Transaction.commit(token)` y:
      - Si `response_code === 0` → marca el pago como `AUTHORIZED`, setea `paid_at = NOW()` y guarda la respuesta completa en `response`.
      - En otro caso o si hay excepción → marca el pago como `FAILED`.
    - Renderiza la vista `payment_result.ejs` con un resumen legible del estado del pago y el enlace para volver a **Mis Préstamos Activos**.

- **Extensión de la API de cuotas existente:**
  - `GET /api/loan-requests/:id/installments` (HU003) ahora incorpora información de pagos:
    - Sigue utilizando `buildInstallmentSchedule` para calcular la tabla de cuotas.
    - Intenta leer `loan_installment_payments` para obtener cuotas pagadas; si la tabla aún no existe, continúa sin fallar.
    - Marca cada fila del schedule con `paid: boolean` si la cuota ya está pagada.
    - Calcula `nextInstallment` como la próxima cuota **no pagada** con vencimiento más cercano.
    - Respuesta ahora incluye:
      ```jsonc
      {
        "loan": { ... },
        "schedule": [
          {
            "installment": 1,
            "dueDate": "...",
            "interest": 1234,
            "amortization": 5678,
            "insurance": 90,
            "fee": 1500,
            "totalPayment": 9999,
            "remainingBalance": 123456,
            "paid": false    // nuevo
          }
          // ...
        ],
        "summary": { "totalPaid": ..., "totalInterest": ..., ... },
        "paidInstallments": [1, 2],      // nuevo
        "nextInstallment": 3             // nuevo
      }
      ```

#### Archivos modificados/agregados
- **Backend**
  - `package.json`  
    - Se agrega dependencia: `"transbank-sdk": "^6.1.0"`.
  - `src/routes/payments.js` **(nuevo)**  
    - Router Express de pagos:
      - `POST /api/payments/loans/:id/installments/next`
      - `GET/POST /api/payments/commit`
    - Crea tabla `loan_installment_payments` si no existe.
    - Integra Transbank Webpay Plus (create/commit).
  - `src/routes/loanStatus.js`  
    - Extiende `GET /api/loan-requests/:id/installments` para:
      - Leer pagos desde `loan_installment_payments`.
      - Añadir `paid`, `paidInstallments` y `nextInstallment` al payload.
  - `index.js`  
    - Monta el nuevo router de pagos:
      ```js
      app.use('/api/payments', require('./src/routes/payments'));
      ```
- **Frontend / Vistas**
  - `src/views/my_loans.ejs`  
    - Cards de préstamos activos con:
      - Próximo pago calculado desde backend.
      - Botón “Pagar próxima cuota” que llama a la API nueva.
      - Deshabilitado automático cuando no hay cuotas pendientes.
  - `src/views/payment_result.ejs` **(nuevo)**  
    - Pantalla de confirmación de pago de cuota vía Transbank.

#### Endpoints y Vistas Clave
La vista `src/views/my_loans.ejs` se amplía para ofrecer el flujo de pago de la cuota más próxima desde la sección de **préstamos activos**.

- **Botón “Pagar próxima cuota” en cada préstamo activo**
  - Dentro de cada card de préstamo activo se agrega:
    ```html
    <button class="btn btn-sm btn-primary mb-2 btn-pay-next"
            data-loan-id="${r.id}"
            onclick="payNextInstallment(${r.id}, this)">
      Pagar pr&oacute;xima cuota
    </button>
    ```
  - Solo se muestra para estados activos (`ACTIVE`, `DISBURSED`, `CONTRACT_SIGNED`).

- **Resumen de la próxima cuota usando la nueva API**
  - La función `loadInstallmentsSummary(id)` ahora:
    - Consume `GET /api/loan-requests/:id/installments`.
    - Usa `nextInstallment` y `paidInstallments` del backend para determinar:
      - Fecha y monto del **siguiente pago pendiente**.
      - Progreso: `Cuota X de N (pagadas: Y)`.
    - Si `nextInstallment` es `null` (todas las cuotas pagadas):
      - Muestra “Próximo pago: (sin cuotas pendientes)”.
      - Deshabilita el botón **Pagar próxima cuota** y cambia su texto a “Préstamo sin cuotas pendientes”.

- **Función de inicio de pago en el navegador**
  - Nueva función global en `my_loans.ejs`:
    ```js
    window.payNextInstallment = async function (id, btn) {
      try {
        if (btn) {
          btn.disabled = true;
          btn.textContent = 'Redirigiendo a pago...';
        }
        const res = await fetch(`/api/payments/loans/${id}/installments/next`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' }
        });
        const data = await res.json().catch(() => ({}));
        if (!res.ok || !data || !data.ok || !data.url || !data.token) {
          const msg = (data && data.error) || ('HTTP ' + res.status);
          alert('No se pudo iniciar el pago: ' + msg);
          if (btn) {
            btn.disabled = false;
            btn.textContent = 'Pagar pr&oacute;xima cuota';
          }
          return;
        }

        const redirectUrl = data.url + '?token_ws=' + encodeURIComponent(data.token);
        window.location.href = redirectUrl;
      } catch (err) {
        console.error(err);
        alert('Error de red al iniciar el pago.');
        if (btn) {
          btn.disabled = false;
          btn.textContent = 'Pagar pr&oacute;xima cuota';
        }
      }
    };
    ```
  - Esta función se encarga de:
    - Llamar al backend para iniciar el pago de la siguiente cuota.
    - Manejar errores de red o de backend de forma amigable.
    - Redirigir al usuario a la página de pago de Webpay usando el `token_ws` retornado.

- **Vista de resultado de pago**
  - Nueva vista `src/views/payment_result.ejs`:
    - Muestra un mensaje de **pago exitoso** o **no completado** con:
      - Número de préstamo (`loanId`),
      - Número de cuota (`installment`),
      - Monto pagado (`amount`).
    - Incluye un enlace claro para volver a `/my-loans`.
    - Presenta un bloque colapsable con el JSON completo de la respuesta de Transbank para depuración.

### Cómo usar la HU desde la página
1. **Levantar la aplicación** (igual que en HU anteriores)
   - Con Docker (recomendado):
     ```bash
     docker compose up --build
     ```
   - O localmente (requiere PostgreSQL y variables `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`):
     ```bash
     npm install
     npm run dev
     ```
2. **Crear un préstamo activo** (reutilizando HU001–HU004)
   - Simular y registrar una solicitud desde `/simulator` (HU001).
   - Registrarse / iniciar sesión en `/register` y `/login` (HU004) para obtener un `applicantId` y asociar la solicitud.
   - Aprobar la solicitud cambiando su estado a `APPROVED` (HU002).
   - Firmar el contrato y activar el préstamo (`/requests/:id/contract` → flujo HU003) hasta llegar a estado `ACTIVE`.
3. **Ir a “Mis Préstamos Activos”**
   - Navegar a `/my-loans` (enlace en el header).
   - Verás las tarjetas para cada préstamo activo del solicitante logueado, con:
     - Monto original,
     - Estado,
     - Próximo pago (monto + fecha),
     - Progreso de cuotas.
4. **Pagar la cuota más próxima con Transbank**
   - En la tarjeta del préstamo, hacer clic en **“Pagar próxima cuota”**.
   - El frontend invoca `POST /api/payments/loans/:id/installments/next`.
   - Si todo es correcto, el navegador redirige automáticamente a la página de Webpay (ambiente de integración) usando `token_ws`.
   - Completar el flujo de pago simulado en Transbank.
5. **Volver y ver el resultado del pago**
   - Al finalizar, Transbank redirige al endpoint `/api/payments/commit`.
   - La aplicación:
     - Ejecuta `commit` contra Webpay,
     - Actualiza `loan_installment_payments`,
     - Muestra la pantalla `payment_result.ejs` con el resultado.
   - Desde esa pantalla, se puede regresar a `/my-loans` para ver el estado actualizado de las cuotas (la cuota pagada ya no se ofrecerá como “próxima cuota”).

### Notas
- La integración está preparada para **ambiente de integración de Transbank** por defecto, lo que permite probar el flujo con los datos de prueba oficiales.
- Si se configuran valores productivos (`TB_ENV=PROD`, `TB_COMMERCE_CODE`, `TB_API_KEY`), el mismo código puede utilizarse para ambiente productivo (previa configuración y validación con Transbank).
- El diseño del flujo garantiza que **siempre se paga la cuota más próxima pendiente** de un préstamo activo, incluso si el usuario intenta pagar varias veces:
  - La API consulta la tabla de pagos para saber qué cuotas ya están autorizadas/pagadas.
  - El botón en `/my-loans` se desactiva automáticamente cuando no hay cuotas pendientes.

---

## HU006 – Consultar historial de pagos de mis cuotas (Historial + Comprobante simple)
Esta HU se apoya en la integración con Transbank implementada en la HU de pagos de cuotas.

### ¿Qué se agregó?
- Un **servicio REST de backend** para consultar el historial de pagos por préstamo (`GET /api/payments/loans/:id`).
- Una sección adicional en **“Mis Préstamos Activos”** (`/my-loans`) que, para cada préstamo:
  - Permite expandir/contraer el “Historial de pagos” de cuotas.
  - Muestra una tabla con:
    - número de cuota pagada,
    - monto,
    - estado (Pagado / FAILED / INITIATED, etc.),
    - fecha de creación del intento de pago,
    - fecha/hora de pago efectivo (cuando esté autorizado).

No se generan PDFs ni documentos descargables; el objetivo es un comprobante web simple dentro del prototipo.

- **Dado** que estoy autenticado en el sitio y tengo al menos un préstamo en estado `ACTIVE` con una o más cuotas pagadas vía Transbank  
- **Y** me encuentro en la pantalla **“Mis Préstamos Activos”** (`/my-loans`)  
- **Cuando** hago clic en el enlace **“Ver historial de pagos”** de un préstamo  
- **Entonces** se despliega una tabla bajo la tarjeta del préstamo que muestra, para cada cuota pagada:
  - número de cuota,
  - monto pagado,
  - estado del pago (por ejemplo, `Pagado` para `AUTHORIZED`),
  - fecha/hora de creación del pago,
  - fecha/hora en que fue marcado como pagado (`paid_at`).  
- **Y** puedo contraer nuevamente el historial haciendo clic otra vez en “Ver historial de pagos”.

- **Dado** que estoy autenticado y tengo un préstamo activo sin pagos realizados aún  
- **Cuando** ingreso a `/my-loans` y hago clic en **“Ver historial de pagos”** para ese préstamo  
- **Entonces** se muestra un mensaje indicador como:
  - “(Aún no se registran pagos para este préstamo.)”  
- **Y** no se muestra ninguna tabla hasta que exista al menos un pago registrado.

- **Dado** que estoy en `/my-loans` y existe un problema temporal al acceder al backend (por ejemplo, la base de datos no responde)  
- **Cuando** hago clic en **“Ver historial de pagos”**  
- **Entonces** aparece un mensaje de error en la sección del historial:
  - “No se pudo cargar el historial de pagos.”  
- **Y** el resto de la información de cuotas y del préstamo se mantiene visible.

#### Endpoints y vistas clave
- **Ruta**: `GET /api/payments/loans/:id`  
- **Descripción**: devuelve todos los registros de la tabla `loan_installment_payments` asociados a un préstamo (`loan_request_id = :id`).
- **Respuesta (ejemplo)**:

```jsonc
[
  {
    "id": 10,
    "loan_request_id": 1,
    "installment": 3,
    "amount": 87300,
    "currency": "CLP",
    "status": "AUTHORIZED",
    "transbank_token": "abc123token_ws",
    "transbank_buy_order": "LR1-I3-1732812345000",
    "created_at": "2025-11-28T15:10:00.000Z",
    "updated_at": "2025-11-28T15:10:15.000Z",
    "paid_at": "2025-11-28T15:10:15.000Z"
  }
]
```

Para que exista historial, esta HU depende de los siguientes servicios previamente implementados:
- `POST /api/payments/loans/:id/installments/next` – inicia el pago de la cuota más próxima (Webpay Plus).
- `GET/POST /api/payments/commit` – confirma el pago retornado por Transbank y marca el registro como `AUTHORIZED`/`PAID`.

#### Cambios en backend
- Se añadió el siguiente handler al router de pagos:
  - `GET /api/payments/loans/:id`
    - Valida el `loanId`.
    - Invoca `ensureInstallmentPaymentsTable()` para asegurar que la tabla `loan_installment_payments` exista.
    - Consulta todos los registros para ese `loan_request_id`, ordenados por fecha de creación descendente y número de cuota.
    - Devuelve el arreglo de pagos en formato JSON.

La tabla `loan_installment_payments` es la misma que se utiliza en la HU de pagos con Transbank (no se modificó su estructura).

#### Cambios en frontend
- Para cada tarjeta de préstamo activo ahora se muestra:
  - Botón existente **“Pagar próxima cuota”** (ya implementado en la HU de pagos).  
  - Botón nuevo **“Ver historial de pagos”**, que al hacer clic:
    - alterna la visibilidad del contenedor `#payments-{loanId}`,
    - dispara la función `loadPaymentsHistory(loanId)` la primera vez que se muestra.
- Se agregaron:
  - Contenedor HTML para el historial:
  ```html
  <div id="payments-${r.id}" class="payments-box mt-2" style="display:none;"></div>
  <button class="btn btn-link p-0 mt-1" onclick="togglePayments(${r.id})">
    Ver historial de pagos
  </button>
  ```
  - Funciones JS:
    - `async function loadPaymentsHistory(id)`:
      - Hace `fetch('/api/payments/loans/{id}')`.
      - Muestra mensajes según haya datos, no haya pagos o exista error.
      - Renderiza una tabla con columnas: **Cuota, Monto, Estado, Creado, Pagado**.
    - `window.togglePayments = function (id) { ... }`:
      - Controla el despliegue/ocultamiento de la sección de historial y llama a `loadPaymentsHistory(id)`.

### Cómo usar HU006 desde la página
1. **Levantar la aplicación**  
   - Con Docker desde la carpeta `mi-proyecto-node-docker`:
     ```bash
     docker compose up --build
     ```
   - O localmente con Node.js y PostgreSQL configurado.
2. **Crear un préstamo activo con al menos una cuota pagada**  
   - Usar el flujo ya implementado:
     - Simular préstamo y crear solicitud (HU001).
     - Registrarse / loguearse (HU004).
     - Aprobar solicitud (HU002) y firmar contrato (HU003) para pasar a estado `ACTIVE`.
   - Desde `/my-loans`, usar “Pagar próxima cuota” para registrar al menos un pago exitoso vía Transbank (ambiente de integración).
3. **Ver el historial de pagos**  
   - Ir a `/my-loans` y localizar el préstamo activo.
   - Hacer clic en **“Ver historial de pagos”**.
   - Verificar que la tabla muestre las cuotas pagadas con su estado y fechas correspondientes.
4. **Casos límite**  
   - Probar con un préstamo sin pagos: se debería mostrar el mensaje “(Aún no se registran pagos para este préstamo.)”.
   - Simular fallos desconectando la base de datos o alterando temporalmente la ruta para verificar la visualización de errores.

---