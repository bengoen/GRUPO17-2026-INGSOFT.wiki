# A&DSW, 2025-2
## Diagrama de Secuencia 1 – HU001: Simular y Crear Solicitud de Préstamo
**Historia de Usuario (HU001):** Como Cliente (persona natural), quiero poder simular diferentes opciones de préstamo y luego enviar una solicitud formal.  
**Escenario:** El cliente ingresa monto y plazo, simula el préstamo y confirma para crear la solicitud.

<img width="706" height="502" alt="Diagrama HU001" src="https://github.com/user-attachments/assets/99d1a4c7-3dc1-4c89-9595-eb3a5ca1f150" />

---

## Diagrama de Secuencia 2 – HU002: Monitorear el Estado de mi Solicitud de Préstamo
**Historia de Usuario (HU002):** Como Cliente (persona natural), quiero poder consultar el estado actual de mi solicitud de préstamo.  
**Escenario:** El cliente consulta el estado de su solicitud y recibe notificación al actualizarse.

<img width="719" height="405" alt="Diagrama HU002" src="https://github.com/user-attachments/assets/a3f7c986-55f7-4b5f-bac8-1ed4d3e8c3c4" />

---

## Diagrama de Secuencia 3 – HU003: Gestionar la Aprobación y Firma del Préstamo
**Historia de Usuario (HU003):** Como Cliente (persona natural), quiero poder revisar y firmar digitalmente el contrato de préstamo aprobado.  
**Escenario:** El cliente revisa el contrato, lo firma digitalmente y el préstamo pasa a estado activo con desembolso del dinero.

<img width="720" height="459" alt="Diagrama HU003" src="https://github.com/user-attachments/assets/0ad5d7ce-c09e-42ac-aa33-1ef5002b5ede" />

---

## HU004: Registro, Autenticación y Gestión de Perfil
**Historia de Usuario (HU004):** Como Solicitante, quiero crear una cuenta personal y autenticarme en la plataforma, para resguardar mi información privada y asegurar que solo yo pueda acceder a mi historial de solicitudes y préstamos.

### Criterios de Aceptación
- Dado que soy un usuario nuevo en la plataforma, cuando completo el formulario de registro con mis datos personales y defino una contraseña, entonces el sistema almacena mi contraseña de forma encriptada (hash) y me inicia la sesión automáticamente.
- Dado que ya poseo una cuenta registrada, cuando ingreso mi RUT y contraseña en el formulario de inicio de sesión, entonces el sistema valida mis credenciales y, si son correctas, me permite el acceso a mi zona privada.
- Dado que me encuentro autenticado en el sistema, cuando accedo a la sección "Mi Cuenta", entonces puedo visualizar un resumen de mis datos de perfil y tengo la opción de cerrar mi sesión de forma segura.
- Dado que he iniciado sesión con mi cuenta, cuando consulto las secciones de "Mis Solicitudes" o "Mis Préstamos Activos", entonces el sistema detecta mi identidad y filtra automáticamente los resultados para mostrar únicamente los registros que me pertenecen.

### Hito 4
<img width="2555" height="1000" alt="Evidencia Hito 4" src="https://github.com/user-attachments/assets/55f25df7-be7b-4370-9fb0-d8a345f236b9" />
Rationale:
Las pruebas del Hito 3 confirmaron que el sistema rechaza solicitantes menores de edad y que una solicitud sin applicantId es rechazada. Sin embargo, el hallazgo arquitectonico muestra que applicantId se guarda en localStorage y se envia desde el cliente. Esto cumple una precondicion funcional, pero no asegura identidad real ni control de acceso robusto.

Nueva version de la HU:
Como solicitante registrado, quiero iniciar sesion de forma segura y mantener una identidad validada por el servidor, para crear y consultar solo mis propias solicitudes, contratos, pagos y notificaciones.

Criterios de aceptacion:
1. El registro rechaza menores de 18 anos y almacena la password solo como hash.
2. El login exitoso crea una sesion server-side o token firmado en cookie httpOnly/Secure/SameSite.
3. Los endpoints protegidos no aceptan applicantId como fuente de identidad; lo derivan de la sesion/token.
4. Una solicitud, pago, contrato o notificacion de otro usuario retorna 403.
5. Un usuario no autenticado recibe 401 al crear solicitudes, ver prestamos, pagar cuotas o firmar contratos.
6. localStorage puede usarse solo como apoyo visual, no como mecanismo de autorizacion.

Artefactos afectados:
HU004, criterios de aceptacion, endpoints Express, vistas login/register, middleware de autenticacion, pruebas de acceso autorizado/no autorizado.


---

## HU005: Pago de Cuotas del Préstamo
**Historia de Usuario (HU005):** Como Cliente, quiero pagar las cuotas asociadas a mi préstamo activo, para mantenerme al día y evitar atrasos.

### Criterios de Aceptación
- Dado que tengo un préstamo activo, cuando accedo a la sección "Mis Préstamos Activos" y selecciono un préstamo, entonces puedo visualizar sus cuotas pendientes, incluyendo número de cuota, monto y fecha de vencimiento.
- Dado que selecciono una cuota pendiente, cuando confirmo el pago indicando la fecha y el medio de pago, entonces el sistema registra esa cuota como “Pagada”.
- Dado que una cuota es pagada después de su fecha de vencimiento, cuando registro ese pago, entonces el sistema calcula automáticamente un recargo por mora según una regla simple definida por el negocio (por ejemplo, un 2% del monto de la cuota).
- Dado que he registrado el pago de una cuota, cuando vuelvo a revisar el estado del préstamo, entonces el sistema muestra esa cuota como “Pagada” y el saldo pendiente se actualiza correctamente.

---

## HU006: Consultar historial de pagos de mis cuotas (Historial + Comprobante simple)
**Historia de Usuario (HU006):** Como solicitante con préstamos activos, quiero poder ver un historial claro de los pagos que he realizado sobre las cuotas de cada préstamo para validar que mis pagos se han aplicado correctamente y contar con un comprobante simple dentro del mismo portal.

### Criterios de Aceptación
- Dado que tengo uno o más préstamos activos, cuando accedo a la sección "Mis Préstamos" y selecciono un préstamo, entonces el sistema me muestra un historial de pagos asociados a sus cuotas, incluyendo número de cuota, monto pagado, fecha de pago y estado de la cuota.
- Dado que estoy visualizando el historial de pagos de un préstamo, cuando selecciono un pago específico, entonces el sistema muestra un comprobante simple del pago, incluyendo número de cuota, fecha de pago y monto pagado.
- Dado que un préstamo aún no posee pagos registrados, cuando accedo a su historial de pagos, entonces el sistema muestra un mensaje informativo indicando que todavía no existen pagos asociados a ese préstamo.
- Dado que poseo múltiples préstamos en la plataforma, cuando cambio entre distintos préstamos dentro de la sección "Mis Préstamos", entonces el historial de pagos se actualiza mostrando únicamente los pagos correspondientes al préstamo seleccionado.

---

# Ingeniería de Software, 2026-1

## HU007: Carga de Documentos y Captura Digital Automática
**Historia de Usuario (HU007):** Como Cliente (persona natural), quiero subir mis documentos, para que el sistema escanee y capture la información requerida para la evaluación del préstamo de forma automática.

### Criterios de Aceptación:
- Dado que me encuentro en la nueva modalidad del proceso de solicitud, cuando subo mis documentos, entonces el sistema escanea, digitaliza y captura la información contenida en ellos.
- Dado que el sistema ha escaneado mis archivos, cuando finaliza la extracción de datos, entonces la captura valida la integridad y consistencia de los documentos.
- Dado que el escaneo automático no logró capturar todo, cuando reviso el formulario, entonces completo manualmente lo faltante.

---

## HU008: Recepción y Aceptación de Préstamo Pre-aprobado (Campaña)
**Historia de Usuario (HU008):** Como Cliente potencial, quiero ser notificado si poseo una oferta de crédito pre-aprobada mediante una campaña, para evaluar si acepto la oferta y el monto sugerido.

### Criterios de Aceptación:
- Dado que la institución realiza una evaluación masiva, cuando cumplo con el Modelo de Scoring en base a mis antecedentes financieros personales, entonces recibo un aviso a través de una campaña de Marketing utilizando los canales digitales disponibles.
- Dado que he recibido la notificación, cuando reviso la oferta pre-aprobada, entonces el sistema me permite decidir aceptar el Monto pre-aprobado o uno menor.
- Dado que he confirmado el monto, cuando acepto la oferta, entonces se inicia el proceso de otorgamiento.

---

## HU009: Notificaciones Proactivas de Vencimiento y Cobranza
**Historia de Usuario (HU008):** Como Cliente con un préstamo activo, quiero recibir notificaciones sobre mi préstamo, para estar informado del vencimiento futuro o atrasado de las cuotas que debo pagar.

### Criterios de Aceptación:
- Dado que tengo una o más cuotas próximas a vencer o atrasadas, cuando se ejecuta el proceso de cobranza, entonces el sistema me envía un aviso a través de cualquier canal digital disponible (como web, app, whatsapp, mail, etc.).
- Dado que he recibido una notificación de cobranza, cuando leo el aviso, entonces este me orienta para que pueda pagar a través de todas las opciones disponibles.

---

## HU010: Visualización del Scoring de Riesgo al Solicitar Préstamo
**Historia de Usuario (HU008):** Como Cliente (persona natural), quiero conocer mi puntaje (Scoring) de riesgo al momento de solicitar un préstamo, para evaluar qué tan seguro y recomendable es para mí asumir dicho compromiso financiero.

### Criterios de Aceptación:
- Dado que me encuentro completando una solicitud de préstamo y el sistema ha evaluado mis antecedentes financieros, cuando reviso la vista de resumen de mi solicitud, entonces el sistema me muestra un valor alto en mi puntaje de Scoring, indicándome de forma clara que es seguro y favorable tomar el préstamo.
- Dado que me encuentro completando una solicitud de préstamo y el sistema ha evaluado mis antecedentes financieros, cuando reviso la vista de resumen de mi solicitud, entonces el sistema me muestra un valor bajo en mi puntaje de Scoring, emitiendo una advertencia visual de que no es seguro ni recomendable para mí adquirir esa deuda.

---