# División en fragments

1. En la pantalla de la home habrá un fragment para cada sección de conciertos. (Uno para artistas favoritos, otro para conciertos con tus generos favoritos y otro para conciertos cerca de ti).

<img src="https://user-images.githubusercontent.com/74609158/228367475-6d3413d6-cdb5-40ff-8a80-7fa09bf46062.png" width="250" height="450">

> Implementación: En este caso se crearon tres fragmentos. Uno para los conciertos de tus artistas favoritos, otro para los conciertos de tus géneros musicales preferidos y un tercero para los conciertos cerca de ti.
Se crearon tres clases nuevas que extienden de Fragment(), dejando en ellas la lógica que antes estaba en el MainActivity. De esta forma son los fragments los encargados en un futuro de buscar los conciertos con una llamada a la API correspondiente y dando paso a la actividad de "detalles del concierto" cuando se seleccione uno de ellos.

2. En la pantalla del mapa un fragment será el propio mapa.

<img src="https://user-images.githubusercontent.com/47562043/228900481-5355cecd-2a6e-4951-ad56-6bd1c92ff04f.png" width="250" height="450">

> Implementación: se creó un único fragmento que contiene el mapa de esta vista utilizando dos clases: MapFragment (que extiende de Fragment()) y fragment_map.xml. Posteriormente se modificó la vista del mapa (map.xml) para reemplazar el mapa antiguo por el fragment.

3. En la pantalla de busqueda de un artista habrá un frament para el resultado de la busqueda de los artistas

<img src="https://user-images.githubusercontent.com/47562043/228898335-b851ca10-e2b4-4204-b1a7-1e1ba4667eff.png" width="250" height="450">

> Implementación: Se ha eliminado la actividad de búsqueda de artista y se ha sustituido con un fragmento que aparece al hacer click en la barra de búsqueda de la MainActivity. Este fragmento se desvanece si no hay ningún texto en el buscador o se hace click en el boton "x" de la barra de búsqueda, dejando a la vista la actividad principal.


4. En la pantalla de la compra de entradas habrá un fragment para las diferentes opciones de compra

<img src="https://user-images.githubusercontent.com/47562043/228899722-27d60a71-c233-4e0a-ad1f-51e780430546.png" width="250" height="450">

> Implementación: Se ha creado un fragment que representa la lista de opciones de compra de entradas de un concierto. Para esto se usó RecyclerView, se creó una clase TicketAdapter, una data class que representa una opción de la lista y la clase BuyTicketsFragment que contiene la lógica que antes se encontraba en BuyTicketsActivity. 

5. En la pantalla de detalles de un artista habrá un fragment que consistirá en una lista con los conciertos de ese artista, habrá un fragment para los próximos conciertos y otro para los pasados

<img src="https://user-images.githubusercontent.com/74609158/228366963-e741bf95-42a2-4cc7-ae79-bdb02d442f7f.png" width="250" height="450">

> Implementación: Se han creado dos fragments, uno para la lista de conciertos futuros y otro para la de conciertos que ya han pasado. Se implementaron también sus respectivas clases que extienden de Fragment(), donde se encuentra la lógica que anteriormente estaba en ArtistDetailsActivity. Así los fragments se encargarán de buscar los conciertos del artista con una llamada a la API. A partir del fragment de conciertos futuros se puede llegar a la vista de Detalles de un concierto.

# Toolbar

Dado a que en el diseño inicial de la aplicación no existía ninguna funcionalidad relacionada con un toolbar y que ya disponemos de un bottom navigation bar y de dos search views, se ha decidido carecer de este en la implementación. 
