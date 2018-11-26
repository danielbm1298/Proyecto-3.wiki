## Descripción del Problema.

El contexto del problema se encuentra en que una universidad tecnológica quiere implementar un sistema de carpooling para contribuir con la solución del problema de disponibilidad de espacios de parqueo en la sede central. Para solucionar esto se hace un proyecto para crear una aplicación mobile que da un servicio de carpooling entre estudiantes, para esto se pide la ayuda de 4 desarrolladores para la creación de dicha aplicación.
Se debe crear una aplicación para el estudiante y el chófer, además de un servidor. La aplicación del estudiante tiene una interfaz para hacer el pedido de un carpool, en esta se puede registrar el estudiante mediante su perfil de Facebook, a continuación, se debe poner la ubicación en donde está el estudiante y esto se revisa cada vez que se utiliza la aplicación, para asegurar que esta es la ubicación. Al finalizar esto se busca un conductor para el estudiante. La aplicación del chófer consiste en aceptar viajes para recoger a los estudiantes que estén de camino al destino principal que es la sede central de la universidad, el chófer decide si hacer un viaje con amigos o con cualquiera, al hacer un viaje con amigos se da la ubicación de los amigos antes agregados escaneando el código de barras del carné, si es un viaje con cualquiera se dan las ubicaciones de los estudiantes que puedan viajar. El servidor se encarga de la lógica de las aplicaciones, se encarga de gestionar los registros y los mapas de las aplicaciones así como las rutas que despliega en la interfaz de cada una de las aplicaciones. 

## Lista de features e historias de usuario identificados de la especificación.

•	Registrarse en el sistema como estudiante.

•	Leer el código de barras del carné del estudiante.

•	Indicar en el mapa donde vive el estudiante.

•	Mostrar el desplazamiento del conductor asignado.

•	Calificar a los choferes.

•	Calcular el ETA.

•	Gestionar mapa del prototipo.

•	Gestionar usuarios (registro de estudiantes y choferes).

•	Gestionar rutas (calcular ruta más corta en las dos modalidades).

•	Registrarse en el sistema como chofer.

•	Leer el código de barras del carné del chofer.

•	Indicar en el mapa donde vive el chofer.

•	Mostrar la ruta de viaje para el conductor.

•	Calificar a los estudiantes.

•	Escoger viaje sin desvíos.

•	Crear un mapa con 30 posibles destinos, uno la sede central.

•	Top 5 (5 estudiantes con vehículos con más viajes realizados).

•	Registrarse con el perfil de Facebook.

•	Agregar amigos (leer código de barras del carné).

•	Indicar la cantidad de espacios en el vehículo.

•	Mostrar el tiempo de espera restante.

•	Visualizar calificación promedio.

•	Escoger viaje de amigos.

•	Aleatoriamente determinar destinos con vías de comunicación entre sí.

•	Registrarse con el perfil de LinkedIn.

•	Habilitar opción de carpooling (pase amigo o cualquiera).

•	Mostrar en tiempo real el desplazamiento del vehículo.

•	Visualizar calificación promedio.

•	Asignar aleatoriamente distancias entre destinos, asignando valores de 1 a 10 segundos.

•	Visualizar relaciones de amistad con choferes.

•	Visualizar relaciones de amistad con estudiantes

## Distribución de historias de usuario por criticalidad.
[Diagrama de secuencia de uso](https://www.dropbox.com/s/420f6r1tt82yik6/Diagrama%20de%20secuencia%20de%20uso%20%283%29.png?dl=0)

## Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental.

Minimal System Span (Span 1):

•	Registrarse en el sistema como estudiante.

•	Leer el código de barras del carné del estudiante.

•	Indicar en el mapa donde vive el estudiante.

•	Mostrar el desplazamiento del conductor asignado.

•	Calificar a los choferes.

•	Calcular el ETA.

•	Gestionar mapa del prototipo.

•	Gestionar usuarios (registro de estudiantes y choferes).

•	Gestionar rutas (calcular ruta más corta en las dos modalidades).

Span 2:

•	Registrarse en el sistema como chofer.

•	Leer el código de barras del carné del chofer.

•	Indicar en el mapa donde vive el chofer.

•	Mostrar la ruta de viaje para el conductor.

•	Calificar a los estudiantes.

•	Escoger viaje sin desvíos.

•	Crear un mapa con 30 posibles destinos, uno la sede central.

•	Top 5 (5 estudiantes con vehículos con más viajes realizados).

Span 3:

•	Registrarse con el perfil de Facebook.

•	Agregar amigos (leer código de barras del carné).

•	Indicar la cantidad de espacios en el vehículo.

•	Mostrar el tiempo de espera restante.

•	Visualizar calificación promedio.

•	Escoger viaje de amigos.

•	Aleatoriamente determinar destinos con vías de comunicación entre sí.

Span 4:

•	Registrarse con el perfil de LinkedIn.

•	Habilitar opción de carpooling (pase amigo o cualquiera).

•	Mostrar en tiempo real el desplazamiento del vehículo.

•	Visualizar calificación promedio.

•	Asignar aleatoriamente distancias entre destinos, asignando valores de 1 a 10 segundos.

Span 5:

•	Visualizar relaciones de amistad con choferes.

Span 6:

•	Visualizar relaciones de amistad con estudiantes.

## Descomposición de user stories en tareas.

•	Registrarse en el sistema como estudiante: Hacer un método en la aplicación para registrar al estudiante, la información va de la aplicación al servidor que gestiona los registros.

•	Leer el código de barras del carné del estudiante: Construir un método en la aplicación donde se utilice la cámara para escanear el código de barras del carné del estudiante.

•	Indicar en el mapa donde vive el estudiante: En la aplicación mostrar un mapa para que el estudiante indique la ubicación, la cual debe ser guardada como coordenadas en el servidor.

•	Mostrar el desplazamiento del conductor asignado: En la aplicación del estudiante crear una animación en tiempo real con el mapa, donde se vea el desplazamiento del conductor en el momento que se acepta el viaje.

•	Calificar a los choferes: Al finalizar el viaje se muestra una pantalla para calificar al conductor, esta información va al servidor y se guarda para crear una calificación promedio.

•	Calcular el ETA: Se calcula dependiendo de la distancia del viaje y se despliega en pantalla el tiempo estimado de llegada.

•	Gestionar mapa del prototipo: El servidor debe de crear el mapa que se muestra en las aplicaciones tanto del estudiante y del chofer.

•	Gestionar usuarios (registro de estudiantes y choferes): El servidor debe hacer el trabajo de registrar y guardar la información de los estudiantes y los choferes y mandan esta información cuando se pida. 

•	Gestionar rutas (calcular ruta más corta en las dos modalidades): Se usa un algoritmo para encontrar el camino más corto entre los puntos y de esta manera enviar las rutas a las aplicaciones.

•	Registrarse en el sistema como chofer: En la aplicación del chofer se debe crear un método para poder registrar la información del chofer al servidor.

•	Leer el código de barras del carné del chofer: Construir un método en la aplicación donde se utilice la cámara para escanear el código de barras del carné del chofer.

•	Indicar en el mapa donde vive el chofer: En la aplicación mostrar un mapa para que el chofer indique la ubicación, la cual debe ser guardada como coordenadas en el servidor, esto para buscar los viajes cerca.

•	Mostrar la ruta de viaje para el conductor: Mostrar en el mapa la ruta que debe hacer el conductor y en qué puntos debe recoger a los estudiantes.

•	Calificar a los estudiantes: Se debe mostrar una pantalla donde se pueda calificar al estudiante para recopilar esta información para hacer una calificación promedio.

•	Escoger viaje sin desvíos: Se debe crear una opción para hacer un viaje sin desvíos, donde se recogen estudiantes que estén cerca o de camino a la sede central y cerca o de camino de la casa del chofer.

•	Crear un mapa con 30 posibles destinos, uno la sede central: En el servidor se deben crear 30 puntos en el mapa que sean destinos para el chofer, uno de estos debe ser la sede central el cual es el destino principal.

•	Top 5 (5 estudiantes con vehículos con más viajes realizados): Se deben utilizar los registros del servidor para tener los 5 choferes que más viajes han realizado y mostrarlos en pantalla.

•	Registrarse con el perfil de Facebook: Se debe crear un método con la opción de registrarse con el perfil de Facebook, en la aplicación.

•	Agregar amigos (leer código de barras del carné): Usando la cámara se escanea el carné del estudiante y de esta manera se agregan amigos al perfil del chofer. 

•	Indicar la cantidad de espacios en el vehículo: Se debe preguntar en la aplicación del chofer, con cuantos espacios cuenta para que de esta manera se pueda habilitar el servicio a los estudiantes que lo ocupen.

•	Mostrar el tiempo de espera restante: En la aplicación se debe desplegar el tiempo estimado de espera, este se calcula en el servidor dependiendo de la distancia.

•	Visualizar calificación promedio de estudiantes: Se debe desplegar el promedio de calificaciones de los estudiantes que utilizan el servicio y desplegarlo en pantalla.

•	Escoger viaje de amigos: Se da la opción en pantalla de hacer un viaje con amigos, esto da la ubicación de los amigos antes agregados para pasar por ellos al destino asignado.

•	Aleatoriamente determinar destinos con vías de comunicación entre sí: En el servidor se debe buscar vías de comunicación entre los destinos escogidos aleatoriamente y conectarlas, deben desplegarse en pantalla los destinos con sus respectivas vías de comunicación.

•	Registrarse con el perfil de LinkedIn: Crear una opción en la aplicación del chofer donde se pueda registrar su perfil con su perfil de LinkedIn.

•	Habilitar opción de carpooling (pase amigo o cualquiera): Se deben crear las opciones de que pase un amigo o cualquier otro chofer para recibir el servicio de carpooling en la aplicación del estudiante.

•	Mostrar en tiempo real el desplazamiento del vehículo: Se debe mostrar un mapa con el desplazamiento del vehículo en tiempo real. 

•	Visualizar calificación promedio de choferes: Se debe desplegar la calificación promedio del chofer en pantalla, esta se recopila del servidor donde están todas las calificaciones y se hace un promedio.

•	Asignar aleatoriamente distancias entre destinos, asignando valores de 1 a 10 segundos: De los 30 destinos que se encuentran en el grafo se debe dar una distancia aleatoria de 1 a 10 segundos entre sí, para estimar el ETA.

•	Visualizar relaciones de amistad con choferes: Se debe desplegar en pantalla las relaciones de amistad con los choferes.

•	Visualizar relaciones de amistad con estudiantes: Se debe desplegar en pantalla las relaciones de amistad con los estudiantes.

## Asignación de tareas a cada miembro del equipo.

Daniel Brenes Martínez:

•	Registrarse en el sistema como estudiante: Hacer un método en la aplicación para registrar al estudiante, la información va de la aplicación al servidor que gestiona los registros.

•	Calcular el ETA: Se calcula dependiendo de la distancia del viaje y se despliega en pantalla el tiempo estimado de llegada.

•	Registrarse en el sistema como chofer: En la aplicación del chofer se debe crear un método para poder registrar la información del chofer al servidor.

•	Indicar en el mapa donde vive el chofer: En la aplicación mostrar un mapa para que el chofer indique la ubicación, la cual debe ser guardada como coordenadas en el servidor, esto para buscar los viajes cerca.

•	Agregar amigos (leer código de barras del carné): Usando la cámara se escanea el carné del estudiante y de esta manera se agregan amigos al perfil del chofer. 

•	Visualizar calificación promedio de estudiantes: Se debe desplegar el promedio de calificaciones de los estudiantes que utilizan el servicio y desplegarlo en pantalla.

•	Habilitar opción de carpooling (pase amigo o cualquiera): Se deben crear las opciones de que pase un amigo o cualquier otro chofer para recibir el servicio de carpooling en la aplicación del estudiante.

Aaron Retana Salazar:

•	Leer el código de barras del carné del estudiante: Construir un método en la aplicación donde se utilice la cámara para escanear el código de barras del carné del estudiante.

•	Leer el código de barras del carné del chofer: Construir un método en la aplicación donde se utilice la cámara para escanear el código de barras del carné del chofer.

•	Mostrar la ruta de viaje para el conductor: Mostrar en el mapa la ruta que debe hacer el conductor y en qué puntos debe recoger a los estudiantes.

•	Escoger viaje sin desvíos: Se debe crear una opción para hacer un viaje sin desvíos, donde se recogen estudiantes que estén cerca o de camino a la sede central y cerca o de camino de la casa del chofer.

•	Crear un mapa con 30 posibles destinos, uno la sede central: En el servidor se deben crear 30 puntos en el mapa que sean destinos para el chofer, uno de estos debe ser la sede central el cual es el destino principal.

•	Registrarse con el perfil de LinkedIn: Crear una opción en la aplicación del chofer donde se pueda registrar su perfil con su perfil de LinkedIn.

•	Mostrar en tiempo real el desplazamiento del vehículo: Se debe mostrar un mapa con el desplazamiento del vehículo en tiempo real. 

Gerom Watson Araya:

•	Gestionar mapa del prototipo: El servidor debe de crear el mapa que se muestra en las aplicaciones tanto del estudiante y del chofer.

•	Gestionar usuarios (registro de estudiantes y choferes): El servidor debe hacer el trabajo de registrar y guardar la información de los estudiantes y los choferes y mandan esta información cuando se pida. 

•	Gestionar rutas (calcular ruta más corta en las dos modalidades): Se usa un algoritmo para encontrar el camino más corto entre los puntos y de esta manera enviar las rutas a las aplicaciones.

•	Top 5 (5 estudiantes con vehículos con más viajes realizados): Se deben utilizar los registros del servidor para tener los 5 choferes que más viajes han realizado y mostrarlos en pantalla.

•	Mostrar el tiempo de espera restante: En la aplicación se debe desplegar el tiempo estimado de espera, este se calcula en el servidor dependiendo de la distancia.

•	Aleatoriamente determinar destinos con vías de comunicación entre sí: En el servidor se debe buscar vías de comunicación entre los destinos escogidos aleatoriamente y conectarlas, deben desplegarse en pantalla los destinos con sus respectivas vías de comunicación.

•	Visualizar calificación promedio de choferes: Se debe desplegar la calificación promedio del chofer en pantalla, esta se recopila del servidor donde están todas las calificaciones y se hace un promedio.

•	Asignar aleatoriamente distancias entre destinos, asignando valores de 1 a 10 segundos: De los 30 destinos que se encuentran en el grafo se debe dar una distancia aleatoria de 1 a 10 segundos entre sí, para estimar el ETA.

Yenson Umaña Solano:

•	Indicar en el mapa donde vive el estudiante: En la aplicación mostrar un mapa para que el estudiante indique la ubicación, la cual debe ser guardada como coordenadas en el servidor.

•	Mostrar el desplazamiento del conductor asignado: En la aplicación del estudiante crear una animación en tiempo real con el mapa, donde se vea el desplazamiento del conductor en el momento que se acepta el viaje.

•	Calificar a los estudiantes: Se debe mostrar una pantalla donde se pueda calificar al estudiante para recopilar esta información para hacer una calificación promedio.

•	Registrarse con el perfil de Facebook: Se debe crear un método con la opción de registrarse con el perfil de Facebook, en la aplicación.

•	Indicar la cantidad de espacios en el vehículo: Se debe preguntar en la aplicación del chofer, con cuantos espacios cuenta para que de esta manera se pueda habilitar el servicio a los estudiantes que lo ocupen.

•	Escoger viaje de amigos: Se da la opción en pantalla de hacer un viaje con amigos, esto da la ubicación de los amigos antes agregados para pasar por ellos al destino asignado.

•	Visualizar relaciones de amistad con choferes: Se debe desplegar en pantalla las relaciones de amistad con los choferes.

•	Visualizar relaciones de amistad con estudiantes: Se debe desplegar en pantalla las relaciones de amistad con los estudiantes.

## Diagrama de Clases.

[Diagrama de Clases](https://www.dropbox.com/s/sprua6t361jtq6n/Diagrama%20de%20clases%20proyecto%203.png?dl=0)

## Diagrama de Componentes.

[Diagrama de componentes](https://www.dropbox.com/s/54illqmocherlmg/Diagrama%20de%20Componentes.png?dl=0)

## Diagrama de Secuencia.

[Diagrama de secuencia](https://www.dropbox.com/s/zusm5r7dp5idenh/Diagrama%20de%20secuencia.png?dl=0)

## Diagrama de Arquitectura.

[Diagrama de arquitectura](https://www.dropbox.com/s/ieu7t8dmc6wyk0k/Diagrama%20de%20Arquitectura.png?dl=0)

## Descripción de las estructuras de datos desarrolladas.

Grafos:Para este proyecto se utilizaron grafos para el funcionamiento principal de la aplicación. Primero se crean los verices de los grafos que en este caso seria cada punto que esta en el mapa.Cada uno de estos puntos es creado con su propio nombre para poder ubicarlo facilmente. Una vez creadas los vertices se crean las aristas que se conectan con cada uno de los vertices.El peso de cada una de las aristas es asignada aleatoriamente con un numero del 1 al 10

Listas:Las listas se utilizan para distintas aplicaciones en el proyecto.Cuando se aplica el algoritmo de Dijkstra el recorrido de los vertices se guarda en una lista para luego mostrarla o enviarla.Tambien se utilizan listas para el manejo de amigos en cada conductor y estudiante.

## Descripción detallada de los algoritmos desarrollados.

Que pase un amigo:Para este algoritmo se utiliza principalmente el algoritmo de Dijkstra.A la función se le ingresa el coductor que se le va a aplicar el algoritmo y tambien un objeto tipo Dijkstra que anteriormente se crea para el funcionamiento general de la logica de la aplicación. Con el conductor ingresado el algoritmo tomara la lista de amigos del este y buscara un estudiante para poder pasar por el.Una vez selecccionado el estudiante se le aplicara el algoritmo de Dijkstra desde el punto donde esta el conductor hasta donde esta el estudiante seleccionado. Luego se aplica otra vez el algoritmo de Dijkstra para determinar el camino mas corto desde donde esta el estudiante hasta la sede central del Tecnologico. Una vez que se tengan los dos caminos se uniran en una sola lista para determinar el camino completo a seguir para el conductor. 

Que pase cualquiera: Algoritmo que elige a un chofer al azar y que este cerca del estudiante para que pase por el para llegar al destino.

Viaje sin desvíos: Algoritmo que elige a estudiantes al azar cerca del chofer y de camino al destino, se utiliza Dijkstra para elegir cual es el camino mas corto y los estudiantes mas cerca al chofer y al final muestra el estudiante con el que el chofer realizó el viaje.

Viaje con amigos: Algoritmo que elige a los amigos antes agregados y da las ubicaciones de los mismo, se utiliza Dijkstra para saber cual es el camino mas corto para llegar a los diferentes destinos de los amigos agregados y luego al destino ultimo el cual es la sede central.Los dos caminos se juntan y se envian como solo uno, cuando se llega a la primera parada se informa en la lista.

Reverse:Algoritmo que le da vuelta a una Linked List

Dijkstra: Algoritmo que elige el camino mas corto de un punto a otro revisando todos los caminos y eligiendo el que sume menos peso entre todos sus aristas.

Selectionsort:Este algoritmo es uttilizado para que se ordene la lista de conductores respecto a la cantidad de viajes que ha realizado cada uno para luego mostrar el top 5 de estos
