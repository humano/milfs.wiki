# Campos
## Tipos de Campos 
### 1. Texto -> text
Es el equivalente a un input: `text` en HTML osea un campo de texto con pocos caracteres.
###2. Nota -> `textarea`
Equivale a un textarea en HTML
###3. Numérico -> number
Equivale a un campo `number` de html5
###4. URL -> url
El contenido del campo se mostrará dentro de una etiqueta HTML `<a></a>` lo que crea un link al contenido.
###5. Medio -> media
El contenido se muestra en un  `IFRAME`  de HTML
###6. Campo Buscador
#### Parametrización
El campo se parametriza con los valores `id_form:6 key:88 descripcion:89` donde **id_form** es el formulario donde se buscará, **key** es el campo principal que se guardará en el formulario y **descripción** es el campo que amplia la descripción del campo key y se hará una búsqueda en los dos valores.
#### Compatibilidad hacia atrás
Las bases descargadas antes de 20150727  deben ejecutar esta sentencia SQL.

`INSERT INTO `form_tipo_campo` (`id_tipo_campo`, `tipo_campo_nombre`, `tipo_campo_accion`, `activo`) VALUES
(6, 'Buscador', 'buscador', 1);`
###8. Select -> select
Equivale a un  `select` de HTML donde las opciones son los valores  separados por comas ','
###9. Combo select -> combo
Es un  `Select` dinamico, las opciones se separa por comas',' y a su vez el los select por dos puntos ':'

Ejemplo: `Amazonas:Puerto santander,Amazonas:La chorrera` dará como resultado un primer `select` con el departamento que al ser seleccionado mostrara un segundo `select` con los municipios.

###10. Relación -> relacion
Relaciona un campo de formulario en otro,  las opciones son:
`id_form:24 key:144 limit:100`
`id_form` El formulario del que se llama  el campo relacionado 
`key` el campo que se consultará de ese formulario.
`limit` el numero de registros que se mostrará
los pares de opciones van separados por espacio
###11. Fecha -> date
Equivale a un campo `date` de HTML5
###12. Email -> email
Equivale a un campo `email` de HTML5
###13. Email envío -> envio
* aun no implementado

###14. Mapa -> mapa
Se mostrará un mapa para que el usuario elija una ubicación

###15. Imagen -> imagen
Muestra una utilidad para subir imágenes, si la imagen esta georeferenciada en los metadatos exif y el formulario contiene un campo mapa el mapa se ubicará en las coordenadas de la imágen.

###16. Rango -> rango
Equivalente al campo `range` de html 5 donde las opciones son el mínimo valor y el máximo separados por comas `,`

###17. Texto limitado -> limit
Equivale a un campo `textarea` de HTML las opciones limitan la cantidad de texto permitido en el campo.

# Formularios
## Crear un Formulario
Es el botón que te dirige a una serie de campos que debes completar para crear tu formulario. Esos campos son los que se describen a continuación.
### Nombre para el formulario
Es un espacio para escribir el título del formulario que quieres crear.
### Descripción
Es un espacio para agregar una descripción breve sobre el formulario que quieres crear.
### Formulario anidado con
Es una opción para elegir donde quieres anidar tu formulario. Saber más sobre [Formularios Anidados](https://github.com/humano/milfs/wiki/Formularios-Anidados.).
### Grupo
Es un espacio para escribir una categoría que te permita darle un orden a tus formularios. Cuando tenemos muchos formularios en nuestra interfaz podemos perdernos tratando de encontrar el que necesitamos. La opción "Grupo" te permite asignarle un nombre (categoría) al formulario que lo agrupará con los demás que tengan ese mismo nombre. Así cuando vayas a buscar en **Formularios** puedes filtrar por nombre en el botón **Seleccionar Grupos**. 
### Privado - Público
Te permite elegir entre dos opciones:
* **Privado:** Esta opción te permite tener tu formulario para que solo tú puedas acceder y responder a él.
* **Público:** Esta opción te permite tener tu formulario para que todas las personas puedan acceder y responder a él.

### Grabar
Es el botón que te permite grabar la información registrada en los campos anteriores y así crear tu formulario.

# Consultas
### Desde
Seleccionas una fecha inicial para abrir tu consulta.
### Hasta
Seleccionas una fecha final para cerrar tu consulta.

* Nota: Las opciones **Desde** y **Hasta** definen un rango de fechas para realizar una consulta.

### Frase a buscar
En este espacio debes escribir entre los símbolos "%%" la frase o palabra clave con la que quieres realizar tu consulta en los formularios disponibles.

### Formulario
Te da la opción de seleccionar el formulario específico en el cual quieres consultar la frase o palabra clave que escribiste en **Frase a buscar**.

# Parametrización