# ISO2-2022-BC04-Testing-P1

## Análisis código en Software Eclipse
Durante las pruebas unitarias realizadas se ha obtenido una cobertura de un 93.5% en la clase `Fecha.java` para ello se han codificado pruebas sobre los métodos usando AssertTrue, AssertFail y AssertEquals.

<p align="center">
 <img src="https://i.imgur.com/DvoBG12.png" width="357" height="361">
</p>

<br>
<p align="center">
 <img src="https://i.imgur.com/4UXyGP4.png" width="902" height="617">
</p>

<br>

***
## Surefire Report 
Se han realizado un total de 11 test obteniendo un Success Rate de un 100%, a continuación se muestran los diferentes métodos que se han usado para alcanzar dicha cobertura.

<p align="center">
 <img src="https://i.imgur.com/vQtTiT6.png" width="1696" height="618">
</p>

<br>
<p align="center">
 <img src="https://i.imgur.com/XV3VWf7.png" width="1704" height="736">
</p>

***
## JaCoCo
Tras los test de coberturas realizados se alcanza una cobertura de un 73% en Missed Instructions y un 66% Missed Branches, prácticamente todos los métodos de test alcanzan el 100%, en este proceso se ha empleado un tiempo de 0.013.

<br>
<p align="center">
 <img src="https://i.imgur.com/NgykliD.png" width="968" height="168">
</p>

<br>
<p align="center">
 <img src="https://i.imgur.com/nOd464g.png" width="912" height="177">
</p>

![image](https://user-images.githubusercontent.com/47080025/209020720-3138466f-75bf-4c82-96b5-9f13504996cc.png)

***

# Mantenimiento
Tras realizar las correspondientes modificaciones al archivo `pom.xml` se han generado los siguientes reportes:<br><br>

En el reporte denominado `PMD Results` nos indica que en la línea 43 del archivo `Fecha.java` existe el siguiente problema -> UselessParentheses: salta debido al uso excesivo de paréntesis en el método esBisiesto(Fecha date). <br>

![image](https://user-images.githubusercontent.com/47080025/209018324-0c88c038-3cd2-4b67-90dc-b4c9c4120df7.png)


## Plan de mantenimiento

Analizando lo mostrado en `FindBugs Bug Detector Report` observamos que no existe ningún bug en nuestro código desarrollado. <br>

![image](https://user-images.githubusercontent.com/47080025/209019575-3376d514-fe17-4b2a-b9e0-8201adc734de.png)

A continuación procederemos a eliminar los paréntesis excesivos en el método esBisiesto(Fecha date) para que así no exista ningún reporte de error, además se añadirá la documentación en los distintos métodos como se nos recomienda en `Checkstyle Results`.

## Resultados

Procederemos a crear una rama de mantenimiento donde se hará commit con las modificaciones recomendadas por los distintos reportes. Una vez comprobado que se han solucionado los fallos, haremos un pull request desde la rama `mantenimiento` hacía la rama `main`

