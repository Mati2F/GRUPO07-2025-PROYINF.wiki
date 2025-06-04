## Evaluación del código desarrollado

El código actual cumple con las funcionalidades definidas en las historias de usuario **HU010** y **HU011**.

- En la **HU010**, se permite exportar boletines como archivos PDF mediante un botón en la interfaz y compartir enlaces de boletines en redes sociales a través de redirecciones funcionales desde el frontend.

- En la **HU011**, se ha implementado la creación, consulta y visualización de borradores históricos una vista centralizada y otra individual por cada borrador en el frontend.

---

## Modificaciones realizadas

- Se agregó un **endpoint en el backend** para generar y retornar archivos PDF, conectado mediante una solicitud HTTP desde React.
- Se habilitó la funcionalidad de **compartir boletines por redes sociales** mediante URLs generadas desde el frontend.
- Se implementó la **gestión de borradores** con:
  - Métodos `POST` para crear nuevos borradores.
  - Métodos `GET` para consultar borradores individuales y listarlos en la vista principal del frontend.

---

## Rationale de las decisiones

- Se adoptó una **arquitectura cliente-servidor desacoplada** para mejorar la mantenibilidad y escalabilidad del sistema.
- El uso de **URLs compartibles** permite integrar redes sociales sin sobrecargar el backend, facilitando su difusión.
- La **centralización de los borradores** en una base de datos permite su reutilización futura, asegurando accesibilidad y eficiencia sin afectar el rendimiento.
