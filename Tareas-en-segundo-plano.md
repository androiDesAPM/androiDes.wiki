# Tareas en segundo plano
### - ArtistDetailsActivity:
En esta actividad vamos a tener dos corrutinas encargadas de usar la Api de conciertos con su solicitud correspondiente, una devolverá la lista con los próximos conciertos del artista y la otra los conciertos pasados. 
Las corrutinas se implementan dentro de los fragments de la actividad, en este caso: FutureConcertsFragment y PastConcertsFragment.

### - BuyTicketsActivity:
En esta actividad tenemos un fragment con una corrutina, encargada de llamar a la api y devolver una lista con las opciones disponibles para comprar las entradas correspondientes al concierto de un artista.

### - MainActivity:
En esta actividad tenemos tres corrutinas, implementadose cada una en su fragment correspondientes. Estas llamarán a la Api de conciertos para recuperar la información necesaria y correspondiente a cada fragment. Estas lista devolverán : los conciertos de nuestros artistas favoritos, conciertos con los géneros musicales que nos gustan y los conciertos más cercanos de nuestra ubicación actual.

### - MapActivity:
En esta actividad encontramos el fragment encargado de mostrar el mapa. Aquí tendremos una corrutina encargada de inicializar el mapa llamando a la api de google maps.

### - ConcertDetailsActivity: 
En esta actividad tenemos una corrutina en la que se llama a una función que se encarga de mostrar los detalles de un concierto incluyendo la imagen, el concierto llega como un intent, y se pasa tanto desde los fragments de la mainActivity (conciertos de nuestros artistas favoritos,conciertos con los géneros musicales que nos gustan y los conciertos más cercanos de nuestra ubicación actual), como desde el fragment de conciertos futuros de artistDetailsActivity