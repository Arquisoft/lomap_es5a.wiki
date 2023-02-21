## Título
Cambio de base de datos de la aplicación

## Estado

```Aceptado```

## Contexto

Se ha propuesto cambiar la base de datos utilizada a MongoDB

## Decisión

Se mantiene la decisión de utilizar Firebase Cloud Storage para el almacenamiento de archivos multimedia, ya que el problema de tamaño que suponen este tipo de archivos se mantiene. 
Por otra parte, se cambia la base de datos. Pasamos de utilizar PostGree a MongoDB.

## Consecuencias

A pesar de que habíamos decidido utilizar PosstGree por su integración con Azure; al final hemos decidido que MongoDB, debido a su integración dentro del stack MERN, su capacidad de almacenamiento y su facilidad para el despliegue de la base de datos, supone una mejor opción.