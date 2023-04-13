## Título
Librería para la realización de pruebas en el lado del servidor.

## Estado
```Aceptado```

## Contexto
[Cucumber](https://cucumber.io/) es un software de testing BDD (Behavior Driven Development) que nos permitirá elaborar pruebas unitarias a partir de criterios de aceptación, fácilmente entendibles por todos los intervinientes del proceso. A través de Cucumber, el analista podrá definir un conjunto de casos de uso que permitan validar el desarrollo realizado. Estos casos de uso tendrán su correlación con scenarios de Cucumber, los cuales estarán implementados posteriormente en un lenguaje de programación dominado por el ingeniero de calidad o testing.

Además no debemos olvidar que BDD emerge de TDD ( test-driven development). Por lo que con este enfoque podemos paralelizar, al menos en parte, el desarrollo de la integración con el de las pruebas. Otro punto fuerte a tener en cuenta.

- Ejemplo de definición de caso de uso:
![image](https://user-images.githubusercontent.com/113930788/231721205-f99d39d2-8555-4d5d-9659-beedebd4a218.png)

- Código:
![image](https://user-images.githubusercontent.com/113930788/231721372-7b35c550-cc76-4969-97eb-a7f33c27cc51.png)

## Decisión

Ventajas de utilizar Cucumber:

- Lenguaje natural: Cucumber utiliza un lenguaje natural y fácil de entender, lo que lo hace accesible para personas no técnicas y permite una mejor colaboración entre los equipos de desarrollo y de pruebas.

- Reutilización de código: Cucumber permite la reutilización de código, lo que reduce el tiempo y el costo de desarrollo y prueba de software.

- Integración: Cucumber se integra fácilmente con otros frameworks de automatización de pruebas y herramientas de gestión de pruebas, lo que facilita la implementación de pruebas automatizadas en un proyecto.

- Mayor cobertura de pruebas: Cucumber permite una mayor cobertura de pruebas, ya que puede probar casos de uso complejos y escenarios de prueba que serían difíciles de probar manualmente.

- Documentación: Cucumber genera automáticamente documentación de prueba, lo que facilita el seguimiento del progreso de las pruebas y la identificación de problemas.

## Consecuencias
Ninguno de los miembros del equipo tiene conocimiento acerca de cucumber. Puede ser difícil de aprender para los usuarios nuevos en la herramienta, ya que requiere conocimientos previos de programación y una comprensión detallada de los conceptos de las pruebas de software. La implementación de pruebas automatizadas en Cucumber puede requerir un esfuerzo significativo de programación y mantenimiento, especialmente para proyectos grandes y complejos, lo que puede aumentar la carga de trabajo del equipo de desarrollo.