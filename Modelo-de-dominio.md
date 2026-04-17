# Modelo de dominio (A&DSW, 2025-2)
Con correcciones aplicadas que se especificaron por el ayudante. 
<figure>
  <img width="1178" height="650" alt="Screenshot 2025-09-28 182403" src="https://github.com/user-attachments/assets/1f167020-52d1-48ea-a832-8f53fd066e39"/>
</figure>

# Modelo de dominio (Ingeniería de Software, 2026-1)
<figure>
  <img width="762" height="485" alt="image" src="https://github.com/user-attachments/assets/2216cf6a-8046-4a90-974f-d4f466549926" />
</figure>

## ¿Qué se cambió?
1. Mejoras en el lenguaje de negocios utilizado.
2. `Historial Laboral` pasa a ser parte de `Cliente`
3. Adición del campo **contrato** a `Préstamo`
4. Adición del campo **solicitante** a `Simulación`
5. Cambios en `Solicitud`: Eliminación del campo **tipo** y adición de los campos **solicitante** y **simulación-asociada**
6. `Préstamo` ahora se relaciona con `Pago` y no con `Cuotas`.

## ¿Por qué se hicieron estos cambios?
1. Si bien son cambios sutiles, el nuevo lenguaje utilizado explica de mucho mejor forma el funcionamiento del sistema tal como está actualmente.
2. Porque, por sí solo, el `Historial Laboral` no aporta nada, requiere de la existencia de un `Cliente` para tener sentido... Por esta razón, resultaba más conveniente incorporar la categoría entera dentro de `Cliente`.
3. Porque dentro de los [Actores Relevantes](Actores-Relevantes) incorporamos a servicios externos como **Servicio de firma digital** y **Servicio de verificación de identidad**. En base a lo anterior, justificamos la decisión no solo porque la adición un campo **contrato**, que dicte toda la normativa legal para poder optar definitivamente al `Préstamo` resulta coherente; sino porque además de esta manera el modelo de dominio puede integrar de mejor manera a los [Actores Relevantes](Actores-Relevantes).
4. Porque en la lógica del negocio es importante mantener identificada a la persona responsable de crear la `Simulación`, de este modo, en caso de cualquier percance, siempre se podrán realizar auditorías internas.
5. Vamos por partes:
- Eliminación del campo **tipo**: Porque la plataforma está hecha para hacer un solo **tipo** de solicitud: La relativa a la obtención de un préstamo. En base a esto, no tiene sentido la categoría **tipo**.
- Adición del campo **solicitante**: Misma razón que la adición de **solicitante** en `Simulación`: Motivos de seguridad en el proceso.
- Adición del campo **simulación-asociada**: Nuestro producto está hacho con el objetivo de que la `Solicitud` se haga en base a la `Simulación` previamente realizada, por ende, resulta clave que esta categoría tenga un campo que reciba los datos de la `Simulación`.
6. Se decidió cambiar la flecha de `Préstamo` hacia `Pago` y no más hacia `Cuotas` debido a que la obligación del cliente es realizar un `Pago` a través de un **Portal de Pago** (valga la redundancia acá, notar que el **Portal de Pago** es un [Actor Relevante](Actores-Relevantes)), esta nueva relación entre entidades refleja de mejor manera el funcionamiento del producto e integra de mejor manera a los [Actores Relevantes](Actores-Relevantes) dentro del modelo de dominio.
