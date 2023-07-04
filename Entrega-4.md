# Funcionalidades existentes

* Poder seleccionar asientos de una pelicula
* Poder comprar los asientos de una pelicula
* Scanner para codigo QR
* Vista y funcionalidad para registrar la asistencia de un cliente a una funcion
* Poder visualizar el estado de una funcion
* Pagar con MercadoPago

# Modificaciones/Mejoras

* Se cambio la forma de las salas para poder crear mas dinamicamente la distribucion de los asientos
* Se pueden crear salas y funciones ahora.

# Casos de uso
![image](https://github.com/Cine-Unq/cine-unq-doc/assets/37816764/ab36998c-4632-425d-b0e4-6faee7d2b7f5)


* **Login** : El usuario se desea loguear y el sistema procede a logearlo si corresponde.
* **Visualizacion Cartelera** : Cuando el usuario esta logeado , el sistema procede a mostrarle en el home las peliculas disponibles.
* **Registrar asistencia cliente** : Si el admin desea registrar la asistencia de un cliente a una funcion , el sistema le visualiza los asientos correspondientes a ese cliente de la funcion a la que asiste para que el admin realize la tarea.
* **Crear una sala con su distribucion de asientos** : Si el admin desea crear una sala con una distribucion de asientos personalizable , el sistema en base a ciertos parametros le visualiza una posible distribucion de los asientos para que el admin pueda modificarlo.
* **Crear una funcion de una pelicula** : Si el admin desea crear una funcion de una pelicula, el sistema espera ciertos parametros del admin para crear la funcion correspondiente a una pelicula en una sala.