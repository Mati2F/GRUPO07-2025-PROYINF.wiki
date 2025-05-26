# HU010: Exportación y Difusión
[Puede revisarse aquí](https://github.com/Mati2F/GRUPO07-2025-PROYINF/issues/10)
### "Como usuario, quiero tener la posibilidad de exportar y compartir en redes sociales el boletín de mi interés para darle más difusión sobre la información a mi círculo social"

### Criterio de aceptación 1: Exportar boletín en formato PDF
* <mark>Evaluación funcional</mark>: Se puede tener un caso de prueba en donde se verifique la correcta descarga del pdf del boletín al apretar el botón asociado, lo cual realiza el código actual.
* <mark>Evaluación técnica</mark>: La arquitectura cliente-servidor permite que la solicitud sea enviada desde React al backend mediante un endpoint específico, donde se generaría el pdf y se retornaría como archivo. La independencia de este tipo de arquitectura permite una mejor mantenibilidad.

### Criterio de aceptación 2: Compartir boletín en redes sociales
* <mark>Evaluación funcional</mark>: Se puede tener un caso de prueba en donde se comparta el enlace a través de alguna de las redes sociales permitidas en la API, lo cual realiza el código al redirigir a las plataformas correspondientes.
* <mark>Evaluación técnica</mark>: El enlace generado es una URL que asegura que el recurso pueda compartirse, y gracias a la arquitectura cliente-servidor se facilita compartir el contenido directamente desde el frontend sin cargas adicionales en el backend.

# HU011: Publicación e Historial
[Puede revisarse aquí](https://github.com/Mati2F/GRUPO07-2025-PROYINF/issues/11)
### "Como bibliotecóloga quiero que haya una sección donde pueda ver los borradores históricos para tener una mejor consulta y reutilización de temas"

### Criterio de aceptación 1: Sección web generada para cada borrador
* <mark>Evaluación funcional</mark>: De los casos de prueba documentados en el hito 3, se tiene un método GET hacia los borradores, lo que permite corroborar la creación de los mismos y en el código actual se confirma tanto la creación como la visualización de ellos en el frontend para cada vista individual.
* <mark>Evaluación técnica</mark>: La arquitectura permite solicitudes POST de creación y GET de consulta de borradores; el backend asegura que los borradores se almacenen de forma centralizada, facilitando su acceso desde la vista principal. 

### Criterio de aceptación 2: Registros anteriores de borradores
* <mark>Evaluación funcional</mark>: Con el caso de prueba del hito 3 para borradores, se permite consultar a otros que hayan sido creados anteriormente con el método GET, los cuales son mostrados en la pagina principal de borradores del frontend.
* <mark>Evaluación técnica</mark>: La arquitectura permite que el cliente React pueda cargar los borradores anterores en la pagina principal a través de una solicitud al backend, entregando los datos almacenados. Aunque la base de datos centraliza la lógica, no afecta a la eficiencia gracias al desacomplamiento del cliente.