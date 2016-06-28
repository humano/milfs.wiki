# Ejemplos de plantillas utilizadas en algunos de los proyectos de Tupale.

## Plantillas Red de Huerteros.

### Base de datos de Huertas

#### Mapa


```html
<div class='alert alert-success'>
  <div  class= ' row'> 
    <div class='col-sm-4'>
      <img  class='img img-responsive img-rounded' src='images/secure/?file=300/$campo[220]'  /> 
      <br>
  <a class='btn btn-success' href='http://redhuerteros.org/I$control' target=_blank> Compartir </a> 
<a target ='redes' class='btn btn-success'href='http://twitter.com/share?url=$_SESSION[site]i$control&text=$campo_limpio[222] /  $campo_limpio[504]  @RedHuerteros'>
<i class='fa fa-twitter'></i></a>
<a target ='redes' class='btn btn-success' href='https://www.facebook.com/sharer/sharer.php?u=$_SESSION[site]i$control'> <i class='fa fa-facebook'></i>
</a>
     </div>  
    <div class='col-sm-8'> 
    <ul class= ' list-unstyled'>
    <li class=' fa '><h2>  $campo_limpio[222] </h2></li>
   <br>
    <li class=' fa fa-info'><strong> Categoría de la Huerta: </strong>$campo_limpio[227] / $campo_limpio[505]  </li>
   <br>
    <li class=' fa fa-info'><strong> Comuna: </strong>$campo_limpio[504] </li>
   <br>
    <li ><i class=' fa fa-info'></i> <strong>Dirección:</strong> $campo_limpio[223] </li> 
    <li class=' fa fa-info'> <strong> Persona de Contacto: </strong> $campo_limpio[225]  </li> 
   <br>
    <li class=' fa fa-info'> <strong> Correo Electrónico: </strong> $campo_limpio[226]  </li>
    <br>
    <li class=' fa fa-info'> <strong> Teléfono de contacto: </strong> $campo_limpio[224]  </li>
   <br>
   <li><img src='http://qwerty.co/qr/?d=http://redhuerteros.org/i$control' alt='$control' title='' style='width:20%' ;='' class='img img-responsive img-rounded'>  </li>
   </ul>
   </div>
</div>
</div>
``` 