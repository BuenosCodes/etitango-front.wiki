## Convenciones
Siempre partimos de la rama `main` para trabajar con cada feature. Luego creamos la rama en donde trabajaremos que tendrá el siguiente formato:

`{ft/fix}/{número de issue en GitHub}/{corta descripción del issue}`

Tratamos de que los commits involucren la menor cantidad de cambios posible para que a la hora de hacer el review sea más ordenado y fácil de entender.

Algún commit (en general el último) debe tener en el mensaje un texto como _"closing/closes/close #{numero de issue en GitHub}"_ para enlazar el issue con el código y posterior Pull Request. Se pueden ver más keywords en [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)

## Workflow

Una vez que terminamos el issue que teníamos asignado, creamos un Pull Request y solicitamos review de algún integrante del equipo. Por ahora sólo pueden mergear a main @thehighestprimenumber y @amartinezsaucedo. 

Podemos tomar más issues con los que nos sintamos cómodos para realizar a medida que avancemos, siempre priorizando aquellos con labels `priority:high` o `priority:medium`

## Estilo de código
Usamos `prettier`, por lo que debemos configurarlo en nuestra IDE que usa cada uno, generalmente descargando un plugin que levanta la configuración de `.prettierrc`.
Están disponibles los siguientes scripts:
* `npm run lint` nos muestra errores que deberíamos corregir
* `npm run lint:fix` arregla automágicamente errores
* `npm run format` formatea código, este tal vez será el que usemos más si no pudimos/queremos configurar prettier en la ide de cada uno

Es recomendable asegurarnos que antes de abrir el Pull Request el formato y estilo del código que hayamos desarrollado sea el mismo al establecido para el proyecto, así nos evitamos en el changelog diferencias de formato.