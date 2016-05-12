Tecnologías a utilizar:

* Django 1.9 con python3
* Twitter Bootstrap 3.3.6

Funcionalidades:

* Subida de ficheros sgf y gestión de ficheros. El modelo File de django puede manejar esto perfectamente.
* Gestión de usuarios. Un mismo usuario será revisor y podrá enviar partidas para revisar. User de django.
* Formulario sign in: correo, password, usuario, nivel KGS (o equivalente, [Tabla de equivalencia](http://www.google.com/url?q=http%3A%2F%2Fsenseis.xmp.net%2F%3FRankWorldwideComparison&sa=D&sntz=1&usg=AFQjCNHzwoZaAEEwXAfYealalvjUz4wz2A)), dispuesto a revisar (x por semana).
* Login por correo y password.
* Formulario para subir partida para revisar: user blanco, nivel blanco, user negro, nivel blanco, tag (opcional), fichero .sgf
* Lista de partidas por revisar para asignarse (restricción de 3 niveles?)
* Formulario para subir partida revisada: seleccionar partida asignada y subir fichero.
* Lista/tabla de partidas revisadas: 
  * posibilidad de ordenar por nivel jugador, nivel revisor, fecha.
  * posibilidad de buscar por tags
* Buscar la forma de enviar correos, aceptar partidas y recibir correos con las partidas.
* Notificaciones a los usuarios que suben las partidas con los cambios de estado de su partida.
