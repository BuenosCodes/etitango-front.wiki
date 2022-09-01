# Correr proyecto
## Prerequisitos
Verificar que tengamos instalados:
* [Java](https://www.java.com/es/download/) 
* [Node.js + NPM](https://nodejs.org/es/download/)
* [Git](https://git-scm.com/downloads)
* [Firebase CLI](https://firebase.google.com/docs/cli#setup_update_cli)

## Configurar proyecto
1. Clonar repositorio `git clone git@github.com:BuenosCodes/etitango-front.git`
2. Navegar hasta la carpeta del proyecto clonado `cd etitango-front`
3. Instalar las dependencias `npm install`
4. Navegar hasta la carpeta de Functions `cd functions`
5. Instalar las dependencias del proyecto functions `npm install`
6. Hacer un build del proyecto functions `npm run build`
7. En el directorio raíz del proyecto y dentro de la carpeta `/functions`, crear un archivo `.env` con las variables compartidas por Telegram (pedirlas en caso de no tener acceso)
8. Loguearse a Firebase siguiendo los pasos de [Sign In Test CLI](https://firebase.google.com/docs/cli#sign-in-test-cli) (pedir acceso al proyecto indicando mail)

## Correr proyecto
1. Levantar el ambiente local de Firebase navegando a la carpeta de Functions `cd functions` y corriendo `firebase emulators:start`. Los datos que se generan en el ambiente local se eliminan al terminar el proceso, por lo que si queremos mantenerlos podemos correr `firebase emulators:start --export-on-exit=<PATH_TO_DIRECTORY>> --import <PATH_TO_DIRECTORY>`
2. Levantar la app desde el directorio raíz corriendo `npm start`