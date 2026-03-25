# Tres Alphas prioritarias y medidas concretas

## 1. Requirements

**Estado actual:** `Acceptable`  
**Siguiente estado deseado:** `Addressed`

### Justificación de la prioridad

Hoy existen funcionalidades visibles y HUs recuperables en el historial del proyecto, pero la trazabilidad de requisitos no está consolidada en un solo artefacto del repositorio. Eso dificulta saber con precisión qué se heredó, qué está parcial, qué se difiere y qué falta retomar en 2026.

### Medidas concretas y operacionales

- Recuperar desde la wiki y/o tablero del semestre 2025-2 el backlog completo y dejarlo versionado dentro del repositorio en un único documento.
- Construir una matriz de trazabilidad `HU -> evidencia en código -> estado actual -> pendiente`.
- Definir criterios de aceptación mínimos para cada HU antes de continuar desarrollando nuevas funcionalidades.
- Marcar explícitamente las HUs cerradas, parciales, descartadas y pendientes para que el equipo y el tutor trabajen con el mismo marco.

## 2. Software System

**Estado actual:** `Usable`  
**Siguiente estado deseado:** `Ready`

### Justificación de la prioridad

El sistema ya demuestra flujo funcional de punta a punta, pero aún depende de simulaciones y tiene debilidades técnicas que afectarían un uso más serio: autenticación sin sesión real, dependencias de `localStorage`, rutas incompletas y falta de pruebas.

### Medidas concretas y operacionales

- Corregir navegación incompleta o inconsistente, por ejemplo la referencia a `/apply` y la ruta `/about` sin vista correspondiente.
- Reemplazar la autenticación basada solo en `localStorage` por sesiones o tokens con control de acceso real.
- Agregar pruebas smoke para los flujos críticos: simulación, registro/login, consulta de solicitudes, firma y pagos.
- Definir una checklist técnica de despliegue con variables de entorno, base de datos inicializada y verificación de `docker compose up --build`.

## 3. Way of Working

**Estado actual:** `In Use`  
**Siguiente estado deseado:** `In Place`

### Justificación de la prioridad

La continuidad del proyecto exige que el equipo de 2026 no dependa solo de lo heredado. Si la forma de trabajo no se formaliza, el repositorio seguirá creciendo sin trazabilidad suficiente entre tareas, decisiones, evidencias y entregables.

### Medidas concretas y operacionales

- Mantener un tablero activo con columnas simples: `Backlog`, `Ready`, `In Progress`, `Review`, `Done`.
- Asignar responsable, fecha objetivo y criterio de cierre a cada tarea del tablero.
- Definir una `Definition of Done` mínima: código, evidencia, revisión y actualización documental.
- Registrar semanalmente acuerdos con el tutor y decisiones técnicas relevantes en un acta breve dentro del repositorio o la wiki.

Estas tres Alphas son las más prioritarias porque permiten transformar el proyecto desde un prototipo heredado y utilizable hacia una base confiable para el resto del semestre: primero clarificar qué se debe construir, luego robustecer lo ya construido y finalmente asegurar una forma de trabajo sostenible.