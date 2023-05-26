# Base de datos Firebase
Base de datos en la nube que usaremos principalmente para guardar la información de nuestros usuarios. Las cuentas registradas, sus datos personales necesarios, géneros y artistas favoritos, la ubicación por defecto, tickets comprados y la cantidad de sus monedas virtuales. Vamos a utilizar el Storage de Firebase para guardar las imágenes que suban los usuarios de los conciertos, estas imágenes se verán todas juntas en la galería del artista.


# Caché
Contaremos con una caché al iniciar la página de la home, la cual se encargará de almacenar el resulta de tres llamadas a la Api al iniciar la aplicación.
Estas son las encargadas de recuperar los conciertos de tus artistas favoritos, géneros favoritos y conciertos cerca de ti. Información que podremos usar más adelante por ejemplo al marcar los conciertos en el mapa por primera vez. Además, el usuario podrá refrescar la página al arrastrar/deslizar, en ese caso se harán las llamadas pertinentes a la api aunque ya hubiese datos en la memoria caché