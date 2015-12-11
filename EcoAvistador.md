# ECOAVISTADOR
[Home de la Aplicación](http://datos.labmde.org/a74) Version Alpha

![Logo](https://pbs.twimg.com/profile_images/673608771785072641/4t7ul6l5.jpg)


Aplicación desarrollada por el equipo #BrigadaDigital en el marco del #EcoHackaton  Jardín Botánico de Bogotá en Diciembre de 2015
[Ecohackaton 2015](http://jbb.gov.co/jardin/eco-hackathon-2015)

Para llamar la aplicación escanee este código

![QR](https://pbs.twimg.com/media/CVuOE9WWoAUyHZh.png)



## DESCRIPCION

Ecoavistador es una aplicativo web diseñado para uso en dispositivos móviles, que permite a través de una serie de formularios estructurados recolectar información de multiples usuarios e interactuar entre usuarios y redes sociales mediante preguntas y respuestas.

## ARQUITECTURA

La aplicación web es desarrollada en [MILFS](https://github.com/humano/milfs)  un motor de bases de datos que sirve salidas de visualización en código HTML permitiendo el despliegue rápido de aplicaciones web.

## MANUAL DE USUARIO

Para interactuar con Ecoavistador solo es necesario ir a la URL http://datos.labmde.org/a74 desde cualquier navegador y ya estas en en Home de la aplicación. No se necesita descargar nada en el distpositivo solo empezar a llenar los campos de los formularios. Si se graba el acceso directo como pagina de inicio se crea un icono en el escritorio y asi acceder mas facilmente a la app.

![Icono inicio](https://pbs.twimg.com/media/CVtvhSDVAAA5caY.jpg:large)

### Usuario Registro/pregunta

Par registrar información se necesita llena el primer campo imagen,puede ser una imagen guardada o se toma con el telefono. Luego se puede dar grabar y ya con eso se captura el dato. Pero...

![Formulario de captura](https://pbs.twimg.com/media/CVtqawLWcAAVi9S.jpg:large)

Si el usuario quiere dar semántica a la imagen se llenan los siguientes campos, DATOS DE LA IMAGEN y/o anexar la información de localización. 

Para geolocalizar la imagen nos dirigimos al campo mapa y en donde dice _Ejemplo:El libano, tolima, colombia_ escribimos en texto la toponimia del lugar donde registramos la foto por _Ejemplo : Jardin Botanico, bogota , colombia_ y damos click en el icono de lupa, esto nos trae el mapa del entorno donde ha sido tomada la foto y arrastrando el mapa y moviendo el pin damos precisión al registro. Luego damos GRABAR y el registro es completado.Nota. Podemos hacer los gestos de Zoom in o Zoom out en el mapa con los dos dedos como se hace cuando vemos fotos.

![Geolocalizacion](https://pbs.twimg.com/media/CVtql42UsAIgpoo.jpg:large)


### Usuario Respuesta

Si un usuario ha hecho una pregunta en un registro entonces otro usuario puede dar respuesta a esa pregunta en el boton verde RESPUESTA eso despliega un formulario anidado en el formulario registro y se puede como en el anterior caso llenar los campos, esta vez con la respuesta, en ambos casos pregunta o respuesta cualquier usuario sin logearse en la plataforma puede preguntar o responder. En el formulario respuesta hay un campo adicional que es Wikipedia/Wikispecies en donde la persona que respunde puede ampliar su respuesta anexando una URL, en este caso se sugiere Wikipedia pero el usuario puede usar cualaquier URL ( en este caso podría sugerirse el inventario de especies vivas del Jardin )

![Respuesta](https://pbs.twimg.com/media/CVtvhSDVAAA5caY.jpg:large)


VISUALIZACION DE INFORMACION

La información se visualiza como unas tarjetas que contienen los datos del registro los cuales son servidos en HTML, todos los datos registrados en la base de datos que contienen información geográfica se muestran en un mapa que autimáticamente el sistema va generando.

![Mapa ](https://pbs.twimg.com/media/CVtr8ZvUYAA179F.jpg:large)


## Componentes sociales

En todos los registros se puede compartir por redes sociales, en este caso twitter y facebook las preguntas y las respuestas de tal manera que Ecoavistador puede indagar en esas redes sobre información adicional o simplemente compartir de èsta forma de una manera mas social se propone u flujo de información que propenda por la educación ambiental y/o la generación de conocimiento mediante la metodología de ciencia ciudadana.

## REGISTRO DE INFORMACION

Toda pregunta o respuesta es alojado en un una base de datos como un registro único de tal manera que se puede generar una linea de tiempo de multiples registros y de ella poder hacer analisis de datos, tanto semanticos como geoespaciales.

## Usuario Administrador

Para ser usuario administrador se debe tener aquí si un usuario y una clave con el fin de mantener la seguridad de la información, a los usuarios de les puede asignar diferentes permisos, solo consultar, etc. Aunque en este momento todos los usuarios administrador tienen los mismos privilegios.

![milf](https://pbs.twimg.com/media/CVt3z97WsAAyjAF.jpg:large)

La información registrada en la base de datos puede ser editados y exportada en formatos reutilizables CSV para poderlos procesar en otras plataformas. Los registros se pueden depurar desde el usuario administrados para asi hacer mantenimiento a la base de datos 

![Edicion Milf](https://pbs.twimg.com/media/CVt4mR1WsAAZYcs.jpg)

Todos los datos capturados por Ecoavistador están diponibles en un json por medio de la api en especial para las preguntas http://datos.labmde.org/milfs/api.php?simple&id=74  y http://datos.labmde.org/milfs/api.php?simple&id=76 para las respuesta, segun el protocolo de la api de milfs https://github.com/humano/milfs/wiki/API

![json](https://pbs.twimg.com/media/CVtzz_QWoAAf7Li.jpg)

## LICENCIA

Licencia y Codigo

La licencia con que se presenta la aplicación Ecoadministrador es en licencia GPLv3  [Licencia](http://www.fsf.org/news/gplv3_launched) como es el espiritu en el cual ha sido la convocatoria de la Hackaton.












