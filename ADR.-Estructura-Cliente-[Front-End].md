## Título
Arquitectura a implementar en el lado del cliente.

## Estado
```Propuesto```

## Contexto

- Estructura de directorios  
- Selección proveedor/es SOLID.
- Integración de SOLID con el lado cliente.
- Comunicación con lado del servidor.
- logging

## Decisión
- Estructura de directorios

   * src
      * api
      * components
      * shared
      * pages
      * tests
      * config
      * hooks
      * helpers
   * public
      * images
      * ficheros
   * test
   * ficheros de configuración
   * ficheros de docker

- Selección proveedor/es SOLID.

   El proovedor que hemos decidido utilizar es INRUPT.

- Integración de SOLID con el lado cliente.

   Agrupar todas las funciones relativas a autenticación y gestión de usuarios dentro de una clase en el lado cliente.

- Comunicación con lado del servidor.

   Dentro de la carpeta /src/api contendrán los servicios que se comunicarán con la apirest del servidor.

- logging.

   Integración de graffana

## Consecuencias

La integración de graffana podría causar algun incoveniente debido a que no tenemos experiencia.