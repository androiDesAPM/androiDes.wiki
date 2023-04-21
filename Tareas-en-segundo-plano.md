# Tareas en segundo plano
### - ArtistDetailsActivity:
En esta actividad vamos a tener dos corrutinas que llamarán a la api, una devolverá la lista con los próximos conciertos del artista y la otra los conciertos pasados. Las corrutinas se implementan dentro de los fragments de la actividad, en este caso: FutureConcertsFragment y PastConcertsFragment.

### - BuyTicketsActivity:
En esta actividad tenemos una corrutina, que se encargará de llamar a la api, y devolver una lista con las opciones disponibles para comprar las entradas a un concierto de un artista. En este caso la lista se muestra en un fragment por lo tanto la corrutina se utilizará en el fragment.

### - MainActivity:
En esta actividad tenemos tres corrutinas, que devolverán una lista con: los conciertos de nuestros artistas favoritos, conciertos con los géneros musicales que nos gustan y los conciertos más cercanos de nuestra ubicación actual. Esas listas son un fragment cada una por lo tanto la corrutina se utilizará dentro del fragment que le corresponda.

### - MapActivity:
En esta actividad habra una corrutina que se encargará de cargar el mapa, que a su vez es un fragment