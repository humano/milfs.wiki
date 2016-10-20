## Reglas:
1. El usuario con id (1) es el desadministrador, puede crear empresas y usuarios preasignados a una empresa

2. Los demás usuarios pueden gestionar su empresa y crear usuarios solo para su empresa.


# Configuración del servidor en multidominios

## Apache

Cada virtualhost de apache debe tener las siguientes reglas de rewrite

```
   RewriteEngine On
   RewriteCond %{HTTP_HOST} ^www\.dominio\.org$
   RewriteRule ^/?$ "http\:\/\/dominio\.org\/$1" [R=301,L]
   RewriteRule   "^/$"  "/e50"  [R]
```







