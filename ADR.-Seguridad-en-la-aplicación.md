## Título
Definición del objetivo de calidad 'Seguridad'.

## Estado
```Aceptado```

## Contexto
La seguridad de la aplicación es un atributo de calidad esencial. Al hacer uso de los PODs de SOLID, que son distribuidos, se garantiza una mayor seguridad en el sistema. También son importantes las validaciones en utils/validator.ts, consiguiendo una mayor separación de responsabilidades en el código. Estos mensajes de error se almacenan en un objeto, de manera que conseguimos no mostrar los errores en la interfaz de usuario (sirven como soporte al programador).

## Decisión
Utilizaremos PODS para almacenar los datos de la aplicación de manera descentralizada. Cada usuario tendrá acceso a su información, también decidirá si comparte los puntos con otros usuarios (donde se le asignarán permisos de lectura al amigo en concreto) y con qué amigos tiene grupos en común (donde se podrán publicar puntos que solo los integrantes podrán acceder a ellos).

## Consecuencias
Vamos a implementar PODS en la parte de la API, cuyo aprendizaje no es ni mucho menos sencillo. Almacenaremos los datos de los marcadores del usuario, los marcadores guardados, los puntos compartidos a los amigos y los grupos de amigos (que a su vez contienen más puntos).

