## Título
Selección de la base de datos para nuestra aplicación

## Estado

```Rechazado```

## Contexto

Tenemos que eleigr un Sistema de gestion de base de datos, donde guardemos todo lo relacionado.

## Decisión

Utilizaremos un servicio de Firebase Cloud Storage para el contenido multimedia.

Documentación Firebase: https://firebase.google.com/docs/storage/web/start?hl=es-419.

Utilizaremos PostgreSQL para lo demás.

Documentación PostgreSQL: https://azure.microsoft.com/es-es/products/postgresql/#layout-container-uid8a52
 
## Consecuencias

Hemos decido Postgre porque tiene integracion con azure, que es donde desplegeramos la maquina virtual.

Además es un modelo de datos relacional, el cual estamos más acostumbrados a usar.