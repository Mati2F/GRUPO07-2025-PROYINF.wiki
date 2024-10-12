![modelo de dominio](https://github.com/Mati2F/GRUPO02-2024-PROYINF/blob/main/docs/modeloDominio.png)

## Clases presentes:
* Ministerio()
* Requerimiento(Fecha, Caracteristicas, Estado)
* Administrador(Nombre)
* Fuente(Url, Nombre, Categorias)
* Borrador(Nombre, Categoria, FechaCreacion, FechaUltimaCorreccion)
* SuperUsuario(RolAdministrador)
* Bibliotecologas(Nombre)
* Usuario()
* Boletines(Nombre, Categoria, FechaPublicacion)

## Asociaciones:
* El ministerio de agricultura crea uno o muchos requerimientos.
* Uno o muchos requerimientos son recibidos por el administrador.
* El administrador comienza el proceso de creación de uno o muchos borradores.
* El administrador crea uno o muchos SuperUsuarios.
* Una o muchas fuentes le entregan información a uno o muchos borradores.
* Uno o muchos borradores son corregidos por uno o muchos SuperUsuarios.
* El SuperUsuario es accedido por la bibliotecóloga.
* Uno o muchos usuarios leen o descargan uno o muchos boletines.

## Consideraciones:
* El administrador crea a los SuperUsuarios (usuarios con rol de administrador) para ser accedidos por las bibliotecólogas y que puedan modificar los boletines desde la página.