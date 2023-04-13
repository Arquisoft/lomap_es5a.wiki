## Título
Librería para la realización de pruebas en el lado del cliente.

## Estado
```Aceptado```

## Contexto
Realización y ejecución de pruebas en la librería [Jest](https://jestjs.io/).

## Decisión

Ventajas de utilizar Jest:

- Buena documentación y recursos.
- Fácil configuración e inicialización del entorno de pruebas.
- Paralelización de tests.
- Pruebas rápidas.
- Cobertura de pruebas integrada.

## Consecuencias
Ninguno de los miembros del equipo tiene conocimiento acerca de la librería de Jest. Tiene una curva de aprendizaje pronunciada para los desarrolladores que no están familiarizados con el marco o con la prueba unitaria en general. Aunque es fácil de configurar en general, algunas de sus funcionalidades más avanzadas, como la simulación de eventos o la integración con ciertas bibliotecas, pueden requerir configuraciones más complejas y detalladas. Como cualquier marco de pruebas, Jest puede tener errores de prueba falsos positivos, que informan de un error cuando en realidad no existe, lo que puede ser frustrante para los desarrolladores.