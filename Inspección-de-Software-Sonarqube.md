La inspección de código hecha por primera vez por Sonarqube se encuentra en el [siguiente enlace](https://github.com/Mati2F/GRUPO07-2025-PROYINF/blob/main/inspections/sonarqube%20v1.png). \
Cabe mencionar que el atributo de calidad "Seguridad" tuvo 0 issues, por lo que los atributos de calidad a trabajar fueron Reliability (Confiabilidad) y Maintainability (Mantenibilidad).

## Recomendaciones para la mejora del código:
Sonarqube nos mostró que no habian issues muy severos, teniendo severidades entre "Medium" y "Low", las cuales iban entre espacios ambiguos en el código, utilización de la palabra "class" cuando debía ocuparse "Classname", variables que no eran utilizadas, líneas comentadas, entre otros.
![imagen](https://github.com/user-attachments/assets/17006166-40fd-45db-9c40-e476dd981238)

## Corrección de código:
Dados los issues anteriores, las soluciones para ellos eran bastante sencillas, arreglando los espacios no uniformes entre bloques de código, cambiando las palabras class a Classname y eliminando las variables no utilizadas y líneas comentadas.

## Resultados Re-inspeccionamiento:
La inspección de código hecha por Sonarqube luego de haber realizado los cambios se encuentra en el [siguiente enlace](https://github.com/Mati2F/GRUPO07-2025-PROYINF/blob/main/inspections/sonarqube%20v2.png). \
Se puede observar que se redujeron a 0 los issues de Reliability y a 1 los de Maintainability.