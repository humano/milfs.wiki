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

#### Landingpage
```html
<div >
  <div  class= 'row'> 
    <div class='col-sm-4'>
      <img  class='img img-responsive img-rounded' src='/milfs/images/secure/?file=300/$campo[220]'  /> 
      <br>
  <a class='btn btn-primary' href='http://redhuerteros.org/I$control' target=_blank> Compartir </a> 
<a target ='redes' class='btn btn-primary'href='http://twitter.com/share?url=https://redhuerteros.org/i$control&text=Conoce la huerta: $campo_limpio[222] / $campo_limpio[504]  @RedHuerteros'>
<i class='fa fa-twitter'></i>Twitter</a>
<a target ='redes' class='btn btn-primary' href='https://www.facebook.com/sharer/sharer.php?u=https://redhuerteros.org/i$control'>Facebook <i class='fa fa-facebook'></i>
</a>
     </div>  
    <div class='col-sm-8'> 
    <h2>  $campo_limpio[222] </h2>
    <ul class= ' list-group'>
    <li class='text-success'><strong> Categoría de la Huerta: </strong>$campo_limpio[227] / $campo_limpio[505]  </li>
    <li class='text-success'><strong> Comuna: </strong>$campo_limpio[504] </li>
    <li class='text-success'> <strong>Dirección:</strong> $campo_limpio[223] </li> 
    <li class='text-success'> <strong> Persona de Contacto: </strong> $campo_limpio[225]  </li> 
    <li class='text-success'> <strong> Correo Electrónico: </strong> $campo_limpio[226]  </li>
    <li class='text-success'> <strong> Teléfono de contacto: </strong> $campo_limpio[224]  </li>
    </ul>
    <img src='https://qwerty.co/qr/?d=http://redhuerteros.org/i$control' alt='$control' title='' style='width:20%' ;='' class='img img-responsive img-rounded'>
   </div>
</div>
</div>
```

#### Campo Relación 

```html

<div class='col-md-12 well well-sm'>
 <h2>$campo_limpio[222]</h2>
<a href='/milfs/images/secure/?file=600/$campo[220]' data-type='image' data-toggle='lightbox' data-title='' data-footer='$campo_limpio[222] '><img style='margin: 10px; float: left; max-width:50%' class='img img-responsive img-rounded' src='/milfs/images/secure/?file=150/$campo[220]'> </a>
<strong>Tipo de Huerta:</strong> $campo_limpio[227]   <br>
<strong>Comuna:</strong> $campo_limpio[504]   <br>
<strong>Barrio:</strong>$campo_limpio[505]  
</div>
```

