## Resumen Decisiones Arquitectónicas
- Documentación en espñaol. Acordado en la [reunión](https://github.com/Arquisoft/dede_es2c/wiki/Acta-Reuni%C3%B3n-Online-13-02-2022)
- Base de datos: MongoDB. Acordado en la [reunión](https://github.com/Arquisoft/dede_es2c/wiki/Acta-Reuni%C3%B3n-Online-Clase-16-02-2022), correspondiente al [issue](https://github.com/Arquisoft/dede_es2c/issues/7)
- Despliegue de la aplicación en [Heroku](https://github.com/Arquisoft/dede_es2c/wiki/07:-Reuni%C3%B3n-Clase-28-02-2022)
- Uso de [Bootswatch](https://github.com/Arquisoft/dede_es2c/wiki/09:-Reuni%C3%B3n-Clase-07-03-2022) para el estilo de la página web
- Dependecia [Axios](https://github.com/Arquisoft/dede_es2c/wiki/09:-Reuni%C3%B3n-Clase-07-03-2022) para juntar el front-end y back-end
- [PostImages](https://postimages.org/) como sitio web donde se guardan las imágenes para su futura visualizacion en la aplicación, se ha comentado en este [issue](https://github.com/Arquisoft/dede_es2c/issues/97)

## Decisión Arquitectónica 1
 - **Título**: elección Base de Datos
 - **Estado**: Aceptada
 - **Contexto**: Se necesita una base de datos para almacenar los diferentes datos que la aplicación vaya necesitando. El equipo de desarrollo había planteado la utilización de SQLite o MongoDB
 - **Decisión**: Se ha escogido MongoDB junto con MongoAtlas como SGDB ya que este deja parcial libertad a la hora de añadir/actualizar/eliminar aquello que se necesite
 - **Consecuencias**: Familiarizarse con el nueva base de datos. Al principio puede suponer varios errores en con las conexiones.

## Decisión Arquitectonica 2
 - **Título**: Utilización de una nueva dependecia
 - **Estado**: Aprobada
 - **Contexto**: Se necesita juntar el front-end con el back-end de la aplicación de una forma sencilla para los desarrolladores
 - **Decisión**: Se ha escogido utilizar [Axios](https://www.npmjs.com/package/axios) ya que simplifica mucho a la hora de pedir las diferentes solicitudes a la base de datos
 - **Consecuencias**: Instalación de esta nueva dependecia y aprender a usarla

## Decisión Arquitectonica 3
 - **Título**: Dependecia para Componentes en el Front-End
 - **Estado**: Aprobada
 - **Contexto**: Se quiere utilizar una nueva dependecia para poder obtener de forma mas sencilla los compoenentes que pueda necesitar la aplicación
 - **Decisión**: Se ha decidido utilizar [MUI](https://mui.com/) para utilizar los diferentes componentes que existen ya que es una libreria de libre acceso que ademas permite que se diseñe como el desarrollador y el cliente hayan acordado
 - **Consecuencias**: Instalación de la dependecia

## Decisión Arquitectonica 4
 - **Título**: Despliegue de la aplicación
 - **Estado**: -
 - **Contexto**: Se necesita desplegar la aplicación en algun servidor para que esta pueda ser accesible desde cualquier punto.  
 - **Decisión**: Se ha pensado en utilizar Heroku, ya que de forma gratuita para lo que se necesita es suficiente.
 - **Consecuencias**:

## Decisión Arquitectonica 5
 - **Título**: Imagenes en el front-end
 - **Estado**: Aprobada
 - **Contexto**: Se necesita tener las imagenes de los productos en la nube, ya que sino no se puede realizar la colocación de estos en la ventana de productos. Se ha pensado en utilizar Cloudinary o PostImages
 - **Decisión**: Se ha decidido utilizar [PostImages](https://postimages.org/) como lugar de almacenamiento de las imagenes, se guardara en la base de datos las diferentes URLs de estas imagenes para que puedan ser actualizadas o aquello que necesite el administrador de la aplicación.
 - **Consecuencias**: Añadir un producto puede complicarse

## Decisión Arquitectonica 6
 - **Título**: Dependencia Mensajes modales
 - **Estado**: Aprobada
 - **Contexto**: Para que la aplicación sea más usable para el usuario se necesita añadir unos mensajes modales que en función del resultado que se haya obtenido, salgan por pantalla
 - **Decisión**: Se ha decidido utilizar [SweetAlert2](https://sweetalert2.github.io/) ya que este permite una gran variedad de las cosas que se necesita. Como otra opción se encontraría Alert, viene por defecto con React.
 - **Consecuencias**: Cambio del código que se obtiene, además de añadir una nueva dependencia al sistema

## Decisión Arquitectonica 7
 - **Título**: Generación de códigos random
 - **Estado**: Aprobada
 - **Contexto**: Se necesita que se generen código aleatorios para los productos ya que asi es casi imposible que estos coincidan 
 - **Decisión**: Se ha decidido utilizar [UUID](https://www.npmjs.com/package/uuid) para la generación de estos códigos.
 - **Consecuencias**: Los códigos pueden llegar a ser muy largos

## Decisión Arquitectonica 8
 - **Título**: conexión base datos
 - **Estado**: Aprobada
 - **Contexto**: Se necesita crear una conexión con la base de datos
 - **Decisión**: Se ha decidido utilizar [Mongoose](https://mongoosejs.com/).
 - **Consecuencias**: Instalación de una nueva dependencia

## Decisión Arquitectonica 9
 - **Título**: Diseño base de datos en backend
 - **Estado**: Aprobada
 - **Contexto**: Se necesita diseñar la base de datos según se encuentra en la base de datos
 - **Decisión**: Se ha decidido utilizar [Express](https://expressjs.com/es/).
 - **Consecuencias**: Nunca se ha trabajado con ello

## Decisión Arquitectonica 10
 - **Título**: Peticiones a la base de datos
 - **Estado**: Aprobada
 - **Contexto**: Se necesita pedir peticiones a la base de datos
 - **Decisión**: Se ha decidido utilizar [Node](https://nodejs.org/es/).
 - **Consecuencias**: Nunca se ha trabajado con ello