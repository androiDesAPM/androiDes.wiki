Para cada actividad: descripción teórica de sus estados con las tareas
generales que tiene que hacer en cada caso.
oç e.g., actividad de login: objetivo facilitar el registro del usuario.
Implementación si hay que redefinir algún método concreto que se
considera crítico

### # Componentes:
* Artist details: este componente lanza al componente Artist concert, a través de los botones "Ver más" que se encuentran a lado de cada concierto de dicho artista, se relaciona con los componentes Artist concert y Search view
* Artist concert: este componente lanza al componente Buy tickets a través del botón "comprar entradas" y se relaciona con los componentes Artist details, Buy tickets y Home page
* Buy tickets: este componente no lanza a ningún otro componente de nuestra aplicación, sino que llama a terceros. Se relaciona unicamente con el componente Artist concert
### # Actividades:
* ArtistDetailsActivity: el objetivo de esta actividad es proporcionar información sobre un artista y permitir al usuario añadirlo a sus favoritos o interactuar con sus conciertos. (posible fragment en Ver fotos de un concierto). Estados: **onCreate()** en este estado convierte en el contenido de la vista el layout artist_details y crea los Intents para llamar a las actividades disponibles en esta. 
* ConcertDetailsActivity: el objetivo de esta actividad es mostrar la información del concierto en concreto y permitir al usuario localizar en el mapa el lugar del concierto (posible fragment). Estados: **onCreate()**, **onPause()** si abres el mapa o el mapa es un fragment
* BuyTicketsActivity: el objetivo de esta actividad es permitir al usuario comprar entradas para un concierto, en nuestro caso la compra en sí se realiza fuera de nuestra aplicación (ticketmaster, etc). Estados: **onCreate()** guarda el estado de la instancia actual y muestra en el content view el layout buy:ticket
### # Fragments:
* Fragment al moverse entre las pestañas Proximos y Pasados (conciertos) en la vista artist_details