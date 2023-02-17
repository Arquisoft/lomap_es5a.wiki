## Título
Arquitectura a implementar en el lado del cliente.

## Estado
```Propuesto```

## Contexto

- Estructura de directorios  
- Comunicación con lado del cliente.
- logging

## Decisión
- Estructura de directorios
   * src
      * controller
      * service
      * model
      * config
      * middlewares
      * routes
      * utils
   * monitoring
      * grafana
      * prometheus
   * test
   * ficheros de configuración
   * ficheros de docker


- Comunicación con lado del cliente.

   Dentro de la carpeta /src/api contendrán los servicios que se comunicarán con la apirest del servidor.

- logging.

   Integración de graffana

## Consecuencias

La integración de graffana podría causar algun incoveniente debido a que no tenemos experiencia.