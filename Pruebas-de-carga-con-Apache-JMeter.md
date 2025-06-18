Para acceder al gráfico del response time y las 3 imágenes que muestran las pruebas acceda al [siguiente enlace](https://github.com/Mati2F/GRUPO07-2025-PROYINF/tree/main/loadtests)

## Ingreso de múltiples usuarios por login:
### Caso 1
Bajo una gran cantidad de personas haciendo login en la pagina, esta no debería tener problemas en los tiempos de respuestas. Para ello se puede ver qué pasa si muchos usuarios ingresan al mismo tiempo en un periodo de 1 segundo. La cantidad de usuarios serían de aproximadamente 200, ya que es la cantidad que normalmente entraría a la pagina.

## Múltiple solicitud de edición en los usuarios:
### Caso 2
En base a la misma situación anterior, si muchos usuarios quieren editar algo en su perfil, las solicitudes no deberían colapsar, para ello se usarían 100 personas que intenten cambiar su nombre en un periodo de 1 segundo para probar que los tiempos de respuesta deberían ser menores a 1 minuto para todas las solicitudes.

## Caso de obtener boletines:
### Caso 3
Si 100 personas ingresan a la sección de boletines en un lapso de 1 segundo, la pagina no debería tener problemas para mostrar los boletines a todos los usuarios que están en ese momento revisando la pagina. Para ello se hará el caso en el que 100 personas en un lapso de 1 segundo pidan la solicitud "GET" a través del endpoint "/bol" y se espera que siempre responda de manera correcta en menos de 1 segundo en todos los pedidos. Y esto se hará en 10 ejecuciones de tal manera que se vea el comportamiento en 10 situaciones distintas bajo las mismas condiciones.

## Caso de prueba utilizado: 

Se ha ejecutado el caso 3 para esta sección.
Según los datos obtenidos, se puede apreciar que hubieron fallos en la obtención de los boletines, habiendo fallos a la hora de entregar los datos por lo que no cumple con los resultados esperados, estas situaciones se pueden ver en la carpeta "loadtests/".

La razón de los problemas detectados puede deberse a una sobre carga de request a la base de datos, en donde nuestro código pide una respuesta inmediata para entregar los boletines y al recibir solicitudes de manera constante en periodo de tiempo corto no logra atender todas las solicitudes que se piden. Por lo que es un punto a arreglar para el funcionamiento correcto del programa.
