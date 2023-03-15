## Título
Definición del objetivo de calidad 'Privacidad'.

## Estado
```Propuesto```

## Contexto
Ofrecer un grado de privacidad aceptable. Para ello, el uso de PODS de SOLID facilita en gran medida este aspecto. Los PODS se utilizan únicamente para almacenar información de los usuarios de la aplicación, ya que es un punto crítico y, además, así lo demandan los requisitos funcionales.

## Decisión
Uso de PODS para almacenamiento de la información de la aplicación. Cada usuario tiene su información relativa a puntos de interés, donde éste decidirá si comparte con otros usuarios o no (privado).

## Consecuencias
Implementación de PODS no es trivial. Requiere una curva de aprendizaje elevada.