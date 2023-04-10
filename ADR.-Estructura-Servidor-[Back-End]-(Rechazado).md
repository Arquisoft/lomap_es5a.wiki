## Título
Arquitectura a implementar en el lado del cliente.

## Estado
```Rechazado```

## Contexto

- Estructura de directorios  
- Comunicación con lado del cliente.
- Logging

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

   Ofrecer una apirest que sirva cono endpoint unico de cara al lado cliente.

- logging.

   Integración de graffana

## Consecuencias

La integración de graffana podría causar algun incoveniente debido a que no tenemos experiencia.