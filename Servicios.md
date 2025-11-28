# Servicios – Documentación de APIs del prototipo

Esta sección describe cómo se utilizan las APIs REST del prototipo de **Tu Préstamo Digital**, organizadas por contexto de uso (simulación, solicitudes, contrato/firma, préstamos activos y pagos de cuotas con Transbank).

---

## 1. Contexto general y autenticación

- Todas las APIs son **REST JSON** sobre HTTP.
- Base URL típica en el prototipo local/docker: `http://localhost:3000`.
- No se usa autenticación con tokens; la identidad del solicitante se maneja a nivel de:
  - registro/login web (`/register`, `/login`), y
  - almacenamiento de `applicantId` en `localStorage` del navegador.

En producción se podrían agregar capas de autenticación adicionales (JWT, sesiones, etc.), pero no forman parte del alcance del prototipo.

---

## 2. Servicios de solicitantes (Applicants)

### 2.1. Crear solicitante (registro vía API)

- **Endpoint**: `POST /api/applicants`
- **Uso en el escenario**: se utiliza principalmente desde el formulario de registro (`/register`) y como punto de integración futuro con otros canales.
- **Request (JSON)**:

```jsonc
{
  "national_id": "11111111-1",
  "first_name": "Ana",
  "last_name": "Pérez",
  "email": "ana@example.com",
  "phone": "+56912345678",
  "date_of_birth": "1995-01-01",
  "nationality": "Chilena",
  "address": "Calle Falsa 123",
  "address_proof_type": "BOLETA_SERVICIO",
  "address_proof_ref": "FOTO-123",
  "income_source": "TRABAJO_DEPENDIENTE",
  "monthly_income": 900000,
  "income_proof_type": "LIQUIDACION",
  "income_proof_ref": "PDF-987",
  "financial_history_note": "Cliente sin morosidad histórica",
  "password": "secreta123"
}
```

- **Response (201)**: objeto `applicant` creado (sin exponer `password_hash`).

### 2.2. Listar solicitantes

- **Endpoint**: `GET /api/applicants`
- **Uso**: apoyo administrativo y pruebas; no se usa directamente en la UI del cliente final.

### 2.3. Obtener detalle de solicitante

- **Endpoint**: `GET /api/applicants/:id`
- **Uso en el escenario**: la vista “Mi Cuenta” (`/login`) puede consultar los datos del solicitante actual para mostrarlos en pantalla y personalizar la experiencia.

---

## 3. Servicios de solicitudes de préstamo (HU001 + HU002)

### 3.1. Crear solicitud de préstamo desde una simulación

- **Endpoint**: `POST /api/loan-requests`
- **Uso en el escenario**:
  - Invocado por el simulador React (HU001) al hacer “Confirmar simulación”.
  - Registra una solicitud en estado inicial (ej. `PENDING_EVAL` / `PENDING` según la migración).

- **Request (JSON)**:

```jsonc
{
  "amount": 2000000,
  "termMonths": 36,
  "monthlyRate": 0.0135,
  "monthlyPayment": 85000,
  "applicantId": 1
}
```

- **Response (201)**: objeto `loan_request` con `id`, `status`, `created_at` y otros campos calculados.

### 3.2. Listar solicitudes por solicitante

- **Endpoint**: `GET /api/loan-requests?applicantId=:id`
- **Uso en el escenario**:
  - Vista “Mis solicitudes” (`/requests`) usa este servicio para mostrar todas las solicitudes del cliente logueado.
  - Vista “Mis préstamos activos” (`/my-loans`) también lo usa para filtrar solo aquellas en estado `ACTIVE`, `DISBURSED` o `CONTRACT_SIGNED`.

### 3.3. Cambiar estado de una solicitud (workflow HU002)

- **Endpoint**: `PATCH /api/loan-requests/:id/status`
- **Uso en el escenario**:
  - Permite simular el flujo de negocio interno: evaluación, aprobación, rechazo, etc.
  - Usado desde `requests.ejs` para probar estados como `APPROVED`, `REJECTED`, `CONTRACT_PENDING`, `ACTIVE`, etc.

- **Request (JSON)**:

```jsonc
{ "status": "APPROVED" }
```

- **Efectos**:
  - Actualiza columna `status` de `loan_requests` (tipo ENUM `loan_status`).
  - Inserta un evento en `loan_request_events` (`STATE_CHANGED`).
  - Encola una notificación en `notifications` (`status_changed`), que luego procesa el worker de notificaciones.

### 3.4. Timeline de eventos

- **Endpoint**: `GET /api/loan-requests/:id/timeline`
- **Uso en el escenario**:
  - Vista de detalle de solicitud (`/requests/:id`) muestra la línea de tiempo de eventos (cambios de estado, notificaciones, etc.) para que el cliente entienda qué ha ocurrido con su solicitud.

---

## 4. Servicios de estado y cuotas de préstamos (HU003)

### 4.1. Estado resumido de una solicitud

- **Endpoint**: `GET /api/loan-requests/:id/status`
- **Uso**:
  - La UI de detalle (`/requests/:id`) muestra estado legible y “próximas acciones” (ej. `REVIEW_CONTRACT`, `VIEW_INSTALLMENTS`).  

### 4.2. Cuadro de cuotas de un préstamo

- **Endpoint**: `GET /api/loan-requests/:id/installments`
- **Uso en el escenario**:
  - Usado desde:
    - `contract.ejs` para mostrar un resumen de cuotas en el contrato.
    - `my_loans.ejs` (Mis Préstamos Activos) para:
      - calcular el próximo pago,
      - mostrar tabla detallada de amortización,
      - marcar qué cuotas ya se han pagado vía Transbank.

- **Respuesta (simplificada)**:

```jsonc
{
  "loan": { "id": 1, "amount": 2000000, "term_months": 36, "monthly_rate": 0.0135, ... },
  "schedule": [
    {
      "installment": 1,
      "dueDate": "2025-02-01T00:00:00.000Z",
      "interest": 15000,
      "amortization": 70000,
      "insurance": 800,
      "fee": 1500,
      "totalPayment": 87300,
      "remainingBalance": 1930000,
      "paid": false
    }
    // ...
  ],
  "summary": {
    "totalPaid": 3130000,
    "totalInterest": 300000,
    "totalInsurance": 28800,
    "totalFees": 54000
  },
  "paidInstallments": [1, 2],
  "nextInstallment": 3
}
```

### 4.3. Contrato y firma digital (evento de revisión)

- **Endpoint**: `POST /api/loan-requests/:id/contract/review`
- **Uso en el escenario**:
  - `contract.ejs` lo invoca automáticamente al cargar para registrar que el cliente revisó el contrato antes de firmar.
  - Inserta un evento `CONTRACT_REVIEWED` en `loan_request_events` con metadatos como `userAgent`.

---

## 5. Servicios de contrato y firma digital (HU003)

### 5.1. Iniciar firma digital de contrato

- **Endpoint**: `POST /api/loan-requests/:id/contract/start-sign`
- **Uso en el escenario**:
  - Desde la pantalla de contrato (`/requests/:id/contract`), botón “Estoy de acuerdo, continuar a firma digital”.
  - Simula el envío del contrato al proveedor de firma digital y el envío de un correo con código de verificación (simulado en UI).

- **Flujo de negocio**:
  - Valida estados permitidos para iniciar firma: `APPROVED`, `CONTRACT_PENDING`, `ACTIVE`.
  - Registra evento `CONTRACT_SENT_TO_SIGNATURE`.
  - Cambia el estado a `CONTRACT_PENDING` cuando corresponde.

### 5.2. Confirmar firma digital

- **Endpoint**: `POST /api/loan-requests/:id/contract/confirm-sign`
- **Uso en el escenario**:
  - Desde la misma pantalla de contrato, el usuario ingresa el código (simulado `123456`) y confirma firma.
  - Si el código es válido y el estado es correcto (`APPROVED` o `CONTRACT_PENDING`):
    - Registra `CONTRACT_SIGNED` y `DISBURSEMENT_STARTED` en `loan_request_events`.
    - Cambia el estado del préstamo a `ACTIVE`.

---

## 6. Servicios de pagos de cuotas con Transbank (HU NEW)

### 6.1. Iniciar pago de la cuota más próxima de un préstamo activo

- **Endpoint**: `POST /api/payments/loans/:id/installments/next`
- **Uso en el escenario**:
  - Desde “Mis Préstamos Activos” (`/my-loans`), botón “Pagar próxima cuota” en cada card de préstamo activo.
  - El frontend:
    - identifica el `loanId`,
    - hace `fetch` al endpoint,
    - si responde OK, redirige al formulario de Webpay con el `token_ws` devuelto.

- **Reglas principales**:
  - El préstamo debe estar en estado `ACTIVE`, `DISBURSED` o `CONTRACT_SIGNED`.
  - Se calcula el cuadro de cuotas y se consultan pagos previos en la tabla `loan_installment_payments`.
  - Se selecciona la **primera cuota pendiente** cuya fecha de vencimiento sea la más próxima (o la primera pendiente si todas están vencidas).
  - Se crea una transacción Webpay Plus usando el SDK oficial de Transbank en ambiente de integración.
  - Se registra el intento en `loan_installment_payments` con estado `INITIATED`.

- **Respuesta (ejemplo)**:

```jsonc
{
  "ok": true,
  "loanId": 1,
  "installment": 3,
  "amount": 87300,
  "token": "abc123token_ws",
  "url": "https://webpay3gint.transbank.cl/webpayserver/initTransaction"
}
```

En el navegador se construye la URL final de redirección como:
`<url>?token_ws=<token>`.

### 6.2. Confirmar pago en el retorno de Webpay

- **Endpoints**:
  - `POST /api/payments/commit`
  - `GET /api/payments/commit`
- **Uso en el escenario**:
  - Actúa como `returnUrl` configurado en la creación de la transacción Webpay Plus.
  - Transbank redirige al usuario a este endpoint con `token_ws` (o `TBK_TOKEN` en ciertos flujos).
  - El backend:
    - busca el registro en `loan_installment_payments` por token,
    - llama a `WebpayPlus.Transaction.commit(token)`,
    - si `response_code === 0`: marca la cuota como `AUTHORIZED` y asigna `paid_at`,
    - almacena la respuesta completa en `response` (JSONB),
    - renderiza la vista `payment_result.ejs` con el resultado (éxito o fallo) y link de retorno a `/my-loans`.

---

## 7. Servicios internos de notificaciones (worker)

- **Worker**: `src/workers/notificationWorker.js`
- **Uso en el escenario**:
  - No se expone como API externa; corre en segundo plano (setInterval).
  - Cada cierto intervalo:
    - lee la tabla `notifications` con estado `QUEUED`,
    - simula enviar una notificación (ej. correo/SMS),
    - registra en `loan_request_events` el evento `NOTIFICATION_SENT`,
    - actualiza el registro a estado `SENT`.

Esto permite mostrar, en la línea de tiempo (`/api/loan-requests/:id/timeline`), los envíos de notificaciones asociados a cambios de estado importantes.

---

## 8. Resumen de uso de APIs en el escenario principal

1. **Simulación y creación de solicitud (HU001)**  
   - Frontend (simulador React) llama a `POST /api/loan-requests` para registrar la simulación como solicitud.

2. **Registro y login (HU004)**  
   - Formulario `POST /register` crea/actualiza solicitante vía DB.  
   - `POST /login` valida credenciales y deja `applicantId` y `nationalId` en `localStorage`.

3. **Monitoreo y decisión sobre la solicitud (HU002)**  
   - `GET /api/loan-requests?applicantId=:id` para listar solicitudes del cliente.
   - `PATCH /api/loan-requests/:id/status` para simular evaluación/aprobación.
   - `GET /api/loan-requests/:id/timeline` para mostrar la historia completa.

4. **Contrato y firma digital (HU003)**  
   - `GET /requests/:id/contract` carga la vista de contrato.
   - Se invoca `POST /api/loan-requests/:id/contract/review` para registrar la revisión.
   - Botón “continuar a firma digital” usa `POST /api/loan-requests/:id/contract/start-sign`.
   - El usuario ingresa código (simulado) y llama `POST /api/loan-requests/:id/contract/confirm-sign`, que pasa el préstamo a `ACTIVE`.

5. **Préstamos activos y pago de cuotas (HU003 + HU NEW)**  
   - `GET /api/loan-requests?applicantId=:id` para listar préstamos activos del usuario en `/my-loans`.
   - Para cada préstamo:
     - `GET /api/loan-requests/:id/installments` para mostrar cuotas, marcar pagadas y obtener el siguiente vencimiento.
     - Botón “Pagar próxima cuota” llama `POST /api/payments/loans/:id/installments/next` para abrir Webpay.
     - Webpay redirige a `GET/POST /api/payments/commit`, que confirma el pago y actualiza `loan_installment_payments`.

Con este conjunto de servicios, el prototipo cubre de extremo a extremo el flujo de simulación, solicitud, aprobación, firma digital simulada y pago de las cuotas más próximas mediante Transbank Webpay Plus.
