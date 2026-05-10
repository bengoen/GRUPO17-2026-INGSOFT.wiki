# Desarrollo Hito 3
Esta página contiene el desarrollo realizado durante el Hito 3 de **Ingeniería de Software**.

## Historia de Usuario Priorizada

Se priorizó `HU010: Scoring de Riesgo` para su futura implementación por su impacto directo en el flujo de solicitud y baja dependencia de integraciones externas (para más información de la HU, véase [Historias de Usuario](Diagramas-de-Secuencia-e-Historias-de-Usuario))

### Subtareas realizadas durante el desarrollo de HU010

Con el fin de agilizar el desarrollo de esta historia de usuario, el desarrollo de la misma se dividió en las siguientes subtareas:
1. [Subtarea 1]: [Descripción]
2. [Subtarea 2]: [Descripción]
3. [Subtarea 3]: [Descripción]

## Pruebas unitarias
Se diseñaron e implementaron 4 casos de pruebas unitarias en Python usando el framework `unittest`. El desarrollo del código se puede encontrar en la carpeta [tests/](https://github.com/bengoen/GRUPO17-2026-INGSOFT/tree/main/tests) que está en la raíz del repositorio.

### Endpoints cubiertos
Los casos de prueba cubren los endpoints `POST /api/applicants` y `POST /api/loan-requests`, ambos funcionalmente operativos. Las pruebas incluyen clases de equivalencia válidas, valores frontera y errores esperados.

### Relaciones entre Casos de prueba e Historias de Usuario
- `test_create_adult_applicant_at_majority_boundary()` -> `HU004: Registro, Autenticación y Gestión de Perfil`
- `test_reject_underage_applicant_below_majority_boundary()` -> `HU004: Registro, Autenticación y Gestión de Perfil`
- `test_create_loan_request_with_minimum_term_boundary()` -> `HU001: Simular y Crear Solicitud de Préstamo`
- `test_reject_loan_request_without_registered_applicant()` -> `HU001: Simular y Crear Solicitud de Préstamo + HU004: Registro, Autenticación y Gestión de Perfil`

### Tabla de inputs, salida esperada y contexto de ejecución
Se adjunta a continuación la tabla solicitada en el enunciado del Hito, junto con especificaciones de las configuraciones globales y algunas notas de implementación a la hora de ejecutar las pruebas.

**Configuraciones Globales:**
- **URL Base:** `http://localhost:3000` (Variable: `API_BASE_URL`)
- **Timeout:** 10.0s (Variable: `API_TEST_TIMEOUT`)
- **Formato:** JSON

**Notas de Implementación:**
1. **Aislamiento:** Debido a que la API no expone un método `DELETE`, se utilizan IDs nacionales únicos en cada ejecución para evitar conflictos de unicidad en la base de datos.
2. **Seguridad:** Se valida explícitamente que el campo `password_hash` devuelto por la API sea diferente a la contraseña enviada en el payload original.

| Caso de Prueba | Endpoint | Método | Input (Payload Ejemplo) | Salida Esperada (Status / Data) | Contexto de Ejecución |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Registro Adulto en Límite** | `/api/applicants` | `POST` | `{ "national_id": "ID_UNICO", "dob": "hace 18 años", "password": "abc" }` | **201 Created**<br>`{ "id": int, "password_hash": "hash_distinto", ... }` | **HU004:** Valida frontera de mayoría de edad (>= 18). Verifica que la contraseña no se guarde en texto plano. |
| **Rechazo Solicitante Menor** | `/api/applicants` | `POST` | `{ "national_id": "ID_UNICO", "dob": "hace < 18 años", "password": "abc" }` | **400 Bad Request**<br>`{ "error": "debe ser mayor de 18" }` | **HU004:** Valida la restricción de edad. El sistema debe impedir el registro si no cumple el límite legal. |
| **Solicitud Crédito Plazo Mínimo** | `/api/loan-requests` | `POST` | `{ "term_months": 1, "applicant_id": ID_EXISTENTE, "amount": 1000 }` | **201 Created**<br>`{ "id": int, "status": "PENDING", "term_months": 1 }` | **HU001:** Valida frontera mínima de plazo (1 mes). Requiere un `applicant_id` creado previamente. |
| **Rechazo Crédito sin Registro** | `/api/loan-requests` | `POST` | `{ "term_months": 12, "amount": 5000 }` (Sin applicant_id) | **401 Unauthorized**<br>`{ "error": "debe registrarse" }` | **HU001:** Prueba de seguridad. No se permiten solicitudes de crédito anónimas o sin ID de solicitante. |

### Captura de pantalla tras realizar las pruebas
<img width="1934" height="286" alt="image" src="https://github.com/user-attachments/assets/c1ae636b-acdf-438e-8527-c32df3150f96" />
