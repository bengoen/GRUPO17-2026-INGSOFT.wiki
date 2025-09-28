# Wiki Grupo 12 - INF236

## Documentación del proyecto
En este proyecto se encontrarán los siguientes items:
* [Objetivos y criterios de éxito](#objetivos-y-criterios-de-éxito)
* [Actores relevantes y Diagrama de contexto](#actores-relevantes-y-diagrama-de-contexto)
* [Modelo de dominio](#modelo-de-dominio)

Donde en el item de Actores relevantes y Diagrama de contexto, se encuentran como identificamos a los actores dentro del proyecto y se da a mostrar el Diagrama de contexto.

Actualmente no se ha podido levantar el proyecto base debido a que el equipo se encuentra en la etapa inicial de análisis y diseño. La evidencia presentada corresponde al uso del material trabajado en clases y la presentación del proyecto del cliente.

* [PPTs del ramo](https://aula.usm.cl/course/view.php?id=53431&section=2)
* [Video de la presentación del proyecto](https://aula.usm.cl/mod/resource/view.php?id=6926137)

## Objetivos y criterios de éxito
Se distinguen dos tipos de objetivos: los del **Producto**, que se enfocan en el valor que la solución aportará al negocio y los del **Proyecto**, que se centran en la ejecución exitosa de la solución.

### Objetivos del Producto (Metas de Negocio)

*   **Objetivo 1: Aumentar la competitividad en el mercado de préstamos de consumo.**
    *   **Problema que soluciona:** El actual tiempo que toma aprobar o rechazar un préstamo de consumo es de 1 semana. Es muy superior a las 24 horas de la competencia.
    *   **Criterio de Éxito:** Reducir el tiempo promedio desde la solicitud hasta el desembolso a un máximo de 24 horas para el 95% de los casos, dentro de los primeros 6 meses de operación.

*   **Objetivo 2: Mejorar la eficiencia operativa y reducir costos.**
    *   **Problema que soluciona:** Rentabilidad decreciente debido al "alto costo de producción de los servicios".
    *   **Criterio de Éxito:** Disminuir el costo operativo por préstamo otorgado en un 30% durante el primer año de funcionamiento del sistema.

*   **Objetivo 3: Recuperar e incrementar la participación de mercado.**
    *   **Problema que soluciona:** La participación de mercado ha disminuido en los últimos años.
    *   **Criterio de Éxito:** Lograr un incremento del 40% en la cantidad de préstamos aprobados mensualmente a través del nuevo canal digital al cabo de 12 meses desde su lanzamiento.

*   **Objetivo 4: Elevar la satisfacción y reconocimiento de los clientes.**
    *   **Problema que soluciona:** La estrategia busca "alcanzar una alta satisfacción y reconocimiento".
    *   **Criterio de Éxito:** Alcanzar un Net Promoter Score (NPS) superior a 50 puntos entre los clientes que utilicen la plataforma digital durante los primeros 6 meses de operación.

### Objetivos del Proyecto (Metas de Implementación)

*   **Objetivo 1: Desarrollar e implementar una plataforma digital segura, escalable y funcional.**
    *   **Meta:** Entregar un software que cumpla con todos los requerimientos funcionales y no funcionales.
    *   **Criterio de Éxito:** Lanzar la primera versión productiva en el plazo estipulado, cubriendo el 100% del flujo crítico y superando las pruebas de seguridad e integración con una tasa de errores críticos minima.

*   **Objetivo 2: Garantizar una alta disponibilidad y fiabilidad del servicio.**
    *   **Meta:** Asegurar que la plataforma sea robusta y esté siempre disponible.
    *   **Criterio de Éxito:** Mantener el servicio activo y accesible el 99.8% del tiempo durante el primer año de operación.

## Actores relevantes y Diagrama de contexto
### Actores relevantes
Encontramos:
- **Producto**: Sistema de Préstamos Digitales.
- **Entidades externas/Agentes**: 
    - Sistema de firma digital.
    - Sistema evaluador de riesgo.
    - Plataforma de notificaciones.
    - Servicio de verificación de identidad.
    - Pasarela de pagos.
    - Cliente.

### Diagrama de contexto
<figure>
  <img src="https://github.com/user-attachments/assets/640f00a4-fb4b-4df2-af5d-99555e59302b" alt="Diagrama de contexto" width="500"/>
</figure>

## Modelo de dominio
<figure>
  <img width="749" height="534" alt="image" src="https://github.com/user-attachments/assets/9309a8e7-4362-4112-a0f7-b7dcfb923037" />
</figure>