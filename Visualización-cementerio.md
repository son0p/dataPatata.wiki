
## PROCEDIMIENTO:

* Haremos un estado del arte de proyectos realizados con el cementerio: investigaciones, relatos. Posibles fuentes: bbdd universidad de antioquia y la nacional. Estaremos buscando datos que puedan ser sistematizables, puntos de vista, hallazgos investigativos. Para este rastreo tendremos una guía sencilla de sistematización. @brolin la estaba adelantando
* Con los datos disponibles jugaremos nuevamente a planear el relato de la visualización. No solo dependeremos de los datos. También podríamos trabajar nosotros mismos en el levantamiento y transcripción de la información (de los epitafios o los textos póstumos que escriban familiares, amigos y conocidos)
*Estos son un par de pasos del proceso, pero no lo tenemos totalmente dibujado. Continuaremos con esta tarea.

## ¿Cómo digitalizar la información y obtener texto plano para analizar?

Una de las ideas de reunirnos es construir herramientas que fortalezcan y faciliten los procesos. Se propone crear una herramienta/procedimiento para a partir de fotografías poder obtener el texto plano para analizar la información sobre el museo cementerio y los epitafios.

Hoy (2015-11-04) con esteban estuvimos experimentando un procedimiento usando Mathematica y herramientas de consola en linux, que se puede resumir así:

1.  Obtener fotografía/imagen de buena calidad, sin mucho distorsión geométrica. _Sirven fotografías, scanneos, pdfs_
2.  Convertir a blanco y negro. _Usando imagemagick en linux se escribe en la consola **convert -type Grayscale input_image output_image**_ http://www.imagemagick.org/discourse-server/viewtopic.php?f=1&t=11400
3.  Aplicar un sharp a la imagen _**convert -unsharp 1.2x1.2x5+0 input_image output_image**_ http://redskiesatnight.com/2005/04/06/sharpening-using-image-magick/
4.  Aplicar text extraction. _curl -T imagen_a_convertir http://beta.offenedaten.de:9998/tika_ http://givemetext.okfnlabs.org/
5.  El texto a veces es extraído con imprecisiones. Se puede usar un algoritmo como este http://norvig.com/spell-correct.html para corregir las palabras

En Mathematica hay funciones análogos que cada uno de estos pasos.


DATOS CEMENTERIO SAN PEDRO:

Hoy 18 de noviembre, hablé con Patricia García, una de las directoras del cementerio, y nos citamos para vernos allá el próximo jueves a las 10 am. Si alguno se anima vamos. Tenemos un dato numérico: son cerca de 40 mil tumbas. No tienen la base de datos de nombres y fechas, ni de epitafios.


