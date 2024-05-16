# ¿Cómo ejecutar el Front?

Para ejecutar el ejemplo, debe clonar el repositorio en su computador. Para esto abra la ventana de comandos o el terminal y diríjase al directorio donde desea clonar la aplicación.

Una vez allí, ejecute el siguiente comando:

`git clone git@github.com:Uniandes-isis2603/bookstore-front.git`

Instale dependencias. Para esto desde la terminal ejecute:

`npm install`

Esto instalará todos los paquetes necesarios para el proyecto en la carpeta `node_modules`. 

Para ejecutar las aplicaciones es necesario ejecutar el comando `ng serve` en la consola. 

La aplicación será desplegada en [`localhost:4200`](http://localhost:4200/). Acceda desde su navegador a esa dirección y verá el la aplicación.

**Nota:** El front ya se encuentra vinculado con un back que se encuentra desplegado en Heroku ((https://misw4104-api.herokuapp.com/api/)). El back se encuentra desplegado haciendo uso de la capa gratuita, por tanto, si existe una demora al momento de cargar la galería de libros, la lista de autores o de editoriales es totalmente normal. Adicionalmente, tenga presente que al momento de la creación de una de cualquiera de las entidades puede que reciba un error del tipo: *500 internal server error*, esto se debe a que el servidor se inactiva cuando no está en uso por tanto deberá hacer unas peticiones post (creación de cualquier entidad: libro, autor o editorial) antes de que empiece a funcionar de manera correcta.
Se recomienda que desplieguen el [back](https://github.com/Uniandes-isis2603/bookstore-back) de manera local para no tener estos inconvenientes.