## Requisitos funcionales y no funcionales

Para conocer exactamente lo que el cliente nos pedía, lo que la aplicación iba a permitir y saber pasos a seguir hemos registrado desde el inicio unos requisitos funcionales y no funcionales.

Entre los funcionales se encuentran por ejemplo permitir registrar/modificar/eliminar jugadores y equipos, asignar jugadores a sus respectivos equipos y consultar los equipos/jugadores inscritos.
También hay un par de verificaciones obligatorias que entran dentro de los requisitos funcionales. Estos son que el numero de equipos participantes sea par obligatoriamente y que un equipo no pueda tener más de 6 jugadores inscritos, pensado para que hayan 5 jugando y un suplente por si acaso, ya que las partidas son de 5 personas por equipo.

Entre los no funcionales tenemos funcionalidades como la disponibilidad del programa las 24 horas del día, la diferencia entre roles (Usuario y administrador) y la compatibilidad de la aplicación con diferentes sistemas operativos.

Consulta el documento pdf adjuntado abajo para ver la lista completa.

[Requisitos funcionales/no funcionales pdf](https://github.com/IkerUD/Reto-E-Sports/blob/7af5f6faa725ab3b025f74b7034614ef99d0ad00/EntornosDeDesarrollo/ENTORNO%20DE%20DESARROLLOS.pdf)

## Casos de uso

En el diagrama de casos de uso se observan correctamente que acciones será capaz de hacer el usuario y el sistema.

Por parte del usuario tenemos acciones como poder registrar jugadores y equipos y ver el calendario.

Por otro lado, el sistema guarda y verifica toda la información almacenada para que los calendarios se generen correctamente y se pueda generar el torneo junto a sus jornadas. Es el sistema el que se encarga de abrir y cerrar la inscripción al torneo, en el que entrará obligatoriamente un numero par de equipos, mientras que el usuario normal se limita a subir datos y jugar la partida en el caso de ser parte de algún equipo.

![Imagen del diagrama de casos de uso](https://github.com/IkerUD/Reto-E-Sports/blob/7af5f6faa725ab3b025f74b7034614ef99d0ad00/EntornosDeDesarrollo/Diagrama%20de%20casos%20de%20uso.jpg)