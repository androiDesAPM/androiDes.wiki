Para cada actividad: descripción teórica de sus estados con las tareas
generales que tiene que hacer en cada caso.
oç e.g., actividad de login: objetivo facilitar el registro del usuario.
Implementación si hay que redefinir algún método concreto que se
considera crítico

### # Componentes:
* Artist details: este componente lanza al componente Artist concert, a través de los botones "Ver más" que se encuentran a lado de cada concierto de dicho artista
* Artist concert: este componente lanza al componente Buy tickets a través del botón "comprar entradas"

### # Actividades:
* ArtistDetailsActivity: el objetivo de esta actividad es proporcionar información sobre un artista y permitir al usuario añadirlo a sus favoritos o interactuar con sus conciertos. (posible fragment en Ver fotos de un concierto). Estados: **onCreate()** en este estado convierte en el contenido de la vista el layout artist_details y crea los Intents para llamar a las actividades disponibles en esta. 
* ConcertDetailsActivity: el objetivo de esta actividad es mostrar la información del concierto en concreto y permitir al usuario localizar en el mapa el lugar del concierto (posible fragment). Estados: **onCreate()**
### # Fragments:
* Fragment al moverse entre las pestañas Proximos y Pasados (conciertos) en la vista artist_details