Para cada actividad: descripción teórica de sus estados con las tareas
generales que tiene que hacer en cada caso.
e.g., actividad de login: objetivo facilitar el registro del usuario.
Implementación si hay que redefinir algún método concreto que se
considera crítico

### # Componentes:
* **Login Page**: componente que permite al usuario iniciar sesión o registrarse en la aplicación, en este último caso lanzaría el componete "Register Page". En caso de iniciar sesión correctamente se lanzaría la "Home Page".
* **Register Page**: componente que permite crear un nuevo usuario. Lanza el componente "Register Preferences".
* **Register Preferences**: permite al usuario escoger géneros musicales de su preferencia y lanza la "Home page" una vez seleccionados.
* **Navigation Bar**: este componente está presente en todas las pantallas de la aplicación y dispone de tres botones que lanzan su correspondiente componente: "Home page", "Map" y "User profile".
* **Home page**: este componente lanza otros dos componentes: "Artist concert" cuando el usuario pulse sobre un concierto y "Search Artist" si el usuario utiliza el buscador.
* **Map**: lanza el componente "Artist concert" cuando un usuario selecciona un concierto visible en el mapa.
* **Search artist**: lanza "Artist details" cuando el usuario seleccione alguno de los cantantes que se visualizan en pantalla.
* **Artist details**: este componente lanza al componente "Artist concert", a través de los botones "Ver más" que se encuentran a lado de cada concierto de dicho artista, se relaciona con los componentes "Artist concert", "Search view" y "Artists Photos". También se podrá acceder al componente de un chat correspondiente a uno de sus conciertos.
* **Artist concert**: este componente lanza al componente "Buy tickets" a través del botón "Comprar entradas" y se relaciona con los componentes "Artist details", "Buy tickets" y "Home page". En este componente podremos seleccionar el mapa para que nos lleve al componente "Map" y tener una vista más detallada de la ubicación del concierto. 
* **Buy tickets**: este componente no lanza a ningún otro componente de nuestra aplicación, sino que llama a terceros. Se relaciona únicamente con el componente "Artist concert".
* **User profile**: lanza los componentes "My coins" y "My tickets", cada uno tiene su correspondiente botón.
* **My coins**: no lanza ningún otro componente.
* **My tickets**: lanzaría un componente que permita visualizar el contenido de una entrada cuando el usuario pulse en ella. 
* **Artist Photos**: componente que muestra las fotos de los conciertos de un artista. Permite al usuario subir fotos desde su dispositivo

En el diagrama siguiente se ilustran estos componentes y los componentes a los que lanzan:

![DiagramaFinal](https://github.com/androiDesAPM/androiDes/assets/114180519/5ed2b639-6fcf-46f7-8f73-53eed5f793a1)

### # Actividades:
* **AuthActivity**: esta actividad muestra una pantalla en la que el usuario puede iniciar sesión o registrarse.
   - **onCreate()**: se construye la página de login con los elementos necesarios para introducir email y contraseña y los botones "Iniciar sesión" y "Resgitrarse".
* **RegisterActivity**: esta actividad muestra un formulario en el que se deben introducir una serie de datos personales para crear un nuevo usuario en la aplicación.
   - **onCreate()**: se construye el formulario de resgistro.
* **RegisterPreferencesActivity**: esta actividad permite al usuario seleccionar tres géneros musicales de su preferencia para recomendar conciertos en base a ellos.
   - **onCreate()**: se muestra una lista de géneros donde el usuario podrá escoger tres de ellos.
* **MainActivity**: nuestra actividad principal y Home de nuestra aplicación. En ella veremos de manera rápida los conciertos de nuestros artistas favoritos, conciertos con los géneros musicales que nos gustan y los conciertos más cercanos de nuestra ubicación actual en el caso de permitirnos acceder a ella. En caso contrario de una ubicación por defecto seleccionada por el usuario. Estados: 
   - **onCreate()**: en este estado se realizarán las llamadas a las Apis necesarias para recuperar los conciertos y mostrarlos por pantalla.
   - **onPause()**: se conservará la posición de los conciertos listados una vez se acceda a un concierto concreto.
   - **onResume()**: se reanuda la actividad conservando cambios desde su pausa.
* **MapActivity**: en esta actividad se mostrará en un mapa de google una ubicación con los conciertos que se organizarán en ella. Esta ubicación será la nuestra o la que seleccionemos por defecto en caso de no proporcionar la ubicación en tiempo real. También podremos usar una barra de busqueda para mostrar en el mapa los conciertos de la ubicación deseada. Estados: 
   - **onCreate()**: se llamará a una API para recuperar la información de los conciertos en una ubicación. Luego se marcará en el mapa tu ubicación y la posición de esos conciertos. 
   - **onPause()**: se guardará la información y lo que esté mostrando el mapa para cuando volvamos a esta pantalla.
   - **onResume()**: se reanuda la actividad conservando cambios desde su pausa.
* **ArtistDetailsActivity**: el objetivo de esta actividad es proporcionar información sobre un artista y permitir al usuario añadirlo a sus favoritos o interactuar con sus conciertos. (posible fragment en Ver fotos de un concierto). Estados: 
   - **onCreate()**: se llamará a la API para obtener los conciertos del artista en concreto, tantos los próximos como los pasados.
* **ConcertDetailsActivity**: el objetivo de esta actividad es mostrar la información del concierto en concreto y permitir al usuario localizar en el mapa el lugar del concierto (posible fragment). Estados: 
   - **onCreate()**: se llamará a una API para recuperar la información del concierto en concreto. 
   - **onPause()**: cambia a este estado al clickar en "Ver en el mapa" que lleva al mapa de la aplicación.
   - **onResume()**: se reanuda la actividad conservando cambios desde su pausa.
* **BuyTicketsActivity**: el objetivo de esta actividad es permitir al usuario comprar entradas para un concierto, en nuestro caso la compra en sí se realiza fuera de nuestra aplicación (ticketmaster, etc). Estados: 
   - **onCreate()**: la aplicación cargará las distintas opciones de compra para las entradas de ese concierto. (mockeado)
   - **onPause()**: cambia a este estado al clickar en alguna de las opciones de compra de entradas que redireccionan a páginas fuera de nuestra aplicación.
   - **onResume()**: se reanuda la actividad conservando cambios desde su pausa.
* **MyProfileActivity**: esta actividad tiene como objetivo mostrar al usuario su información personal y poder editarla. Además, contiene los botones para que el usuario pueda consultar sus monedas y sus entradas. Estados: 
   - **onCreate()**: se hará una consulta a base de datos para obtener la información del usuario y mostrarla por pantalla.
* **MyCoinsActivity**: el objetivo de esta actividad es mostrar las monedas de las que dispone un usuario y permitirle realizar donaciones a artistas usando estas monedas. Estados: 
   - **onCreate()**: se consultan en base de datos las monedas del usuario y se muestran por pantalla.
* **MyTicketsActivity**: esta actividad permite al usuario ver una lista con todas sus entradas, cada entrada puede abrirse para ver su contenido. Estados: 
   - **onCreate()**: se consultan en base de datos las entradas asociadas al usuario y se muestran por pantalla.
* **ArtistPhotosActivity**: esta actividad muestra la lista de fotos de un artista concreto subidas por los usuarios.
   - **onCreate()**: se consultan en base de datos las fotos asociadas a ese artista y se muestran por pantalla.




