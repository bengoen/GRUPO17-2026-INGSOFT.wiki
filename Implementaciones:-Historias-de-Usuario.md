# Implementaciones de Historias de Usuario
A continuación, presentamos todos los avances en la implementación de cada historia de usuario. Documentando qué se agregó y el uso práctico:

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