En la actualidad Milfs no incorpora ninguna herramienta para el borrado de registros.

Para borrar los datos de un formulario se debe hacer realizando consultas en la base de datos. (MySQL)

El siguiente ejemplo borraría todos los datos del formulario ID = 6

DELETE FROM `form_datos` WHERE `form_id` = 6 

Puede intentar un solo dato especifico identificando el id único de cada dato, que en la tabla "form_datos" se llama "control" ejemplo:

DELETE FROM `form_datos` WHERE `control` = "2efafd86fd764e25b82317bbbf0ffdd9";

**Advertencia:** Un consulta de estas mal realizada puede causar daños irreparables en la base de datos. Úsese en compañía de un DBA responsable. 
                      