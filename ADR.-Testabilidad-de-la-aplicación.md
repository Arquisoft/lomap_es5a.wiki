## Título
Definición del objetivo de calidad 'Testabilidad'.

## Estado
```Aceptado```

## Contexto
Una aplicación o sistema que es fácil de probar puede ahorrar tiempo y recursos valiosos, ya que los desarrolladores pueden encontrar y solucionar errores antes de que se conviertan en problemas más graves. Además, un sistema fácilmente testable puede ser actualizado y modificado con mayor facilidad, ya que las pruebas pueden ayudar a identificar posibles problemas con las nuevas funcionalidades antes de su implementación.

Por lo tanto, la testabilidad es un atributo importante de calidad para cualquier sistema o software y debe considerarse durante todo el proceso de desarrollo para asegurar que el software sea fácil de probar y mantener.

## Decisión
Hemos implementado los siguientes tipos de tests en la aplicación:

- [ ] Tests unitarios (para los componentes):
Esta técnica es importante porque ayuda a detectar problemas temprano en el ciclo de vida del desarrollo, lo que reduce el tiempo y los costos de corrección de errores. Además, las pruebas de componentes en Jest unitarios permiten a los desarrolladores mejorar la calidad y la confiabilidad del software, lo que a su vez aumenta la satisfacción del usuario.

- [ ] Tests e2e (funcionalidad de la aplicación):
El test E2E es importante porque garantiza que todas las partes de la aplicación o sistema funcionen correctamente y ofrezcan la experiencia del usuario prevista. Además, esta técnica puede ayudar a identificar problemas en componentes individuales del sistema que pueden afectar el rendimiento general, lo que permite a los desarrolladores corregirlos antes de que se conviertan en problemas más graves.

- [ ] Tests de carga (evaluar el comportamiento de una aplicación cuando se somete a una carga de trabajo significativa):
El test de carga es especialmente importante para las aplicaciones críticas, como las aplicaciones de comercio electrónico y banca en línea, donde un tiempo de respuesta lento o un fallo del sistema pueden tener un impacto significativo en la experiencia del usuario y la reputación de la empresa. Por lo tanto, es importante realizar pruebas de carga para garantizar que la aplicación o sistema pueda manejar una carga de trabajo realista y mantener un rendimiento óptimo.

## Consecuencias
La implementación de los test de Jest supuso una carga de trabajo muy grande en el desarrollo del trabajo debido a la gran cantidad de componentes que teníamos, donde teníamos que testear cada una de las líneas (llegando incluso a tener problemas a la hora de mockear ciertas funciones). Sin embargo, tener una alta testabilidad en un proyecto de software puede mejorar significativamente la calidad, la eficiencia y la fiabilidad del software, lo que a su vez puede ahorrar tiempo y dinero a largo plazo y mejorar la satisfacción del usuario.