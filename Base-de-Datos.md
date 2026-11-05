# Base de datos del proyecto

como todo proyecto de aplicación que requiere de que se guarde / elimine / gestione cualquier tipo de información, se necesita una base de datos asociada a a la aplicación para que pueda gestionar esa información que le estamos dando o pidiendo.

## Diagramas Relacionales y Entidad-Relación de la base de datos

Adjuntamos una foto de nuestros diagramas y un link de la carpeta en la que están alojadas en el proyecto.

[Link de la carpeta de los diagramas](https://github.com/IkerUD/Reto-E-Sports/tree/main/BasesDeDatos)

![foto del diagrama Relacional y Entidad-Relacion](https://github.com/IkerUD/Reto-E-Sports/blob/main/BasesDeDatos/E-sports%20_%20Base%20de%20Datos_RETO1.png?raw=true)

## Explicación del diagrama

**Nosotros hemos sacado las entidades: **
* Jugador _(La mas importante porque es de donde hemos sacado todo)_
* Rol 
* Partida
* Equipo
* Competicion
* jornada

cada una llevan sus datos obviamente 

## Relaciones del Diagrama

**> Rol -- Jugador / 1:N**
* Hemos echo una relación 1:N porque el rol puede aplicarse a mas de un jugador, pero a un jugador no puede tener mas de un rol y a jugador se le tiene que pasar la ID del rol para que se sepa que rol desempeña.

**> Jugador -- Partida / 1:N**
* Hemos echo una relación 1:N porque puede haber mas de un jugador en una partida, pero en una partida solo puede participar ese mismo jugador, no puede estar en mas de una partida a la vez y a partida se le tiene que pasar la ID del Jugador, para que se sepa que jugador esta jugando esa partida.

**> Jugador -- Equipo / N:1**
* Hemos echo una relación N:1 porque el jugador no puede estar en mas de un equipo, pero en los equipos si que puede haber mas de un jugador y equipo tiene que pasar su ID al jugador para saber a que equipo pertenece el jugador.

**> Equipo -- Competicion / 1:N**
* Hemos echo una relación 1:N porque puede haber mas de un equipo inscrito en la competición, pero en la competición solo puede participar ese mismo equipo, no puede estar en mas de una competición la vez y a competición se le tiene que pasar la ID del equipo, para que se sepa que equipo esta inscrito en la competicion.

**> Equipo -- Partida / 1:N**
* Hemos echo una relación 1:N porque puede haber mas de un equipo en una partida, pero en una partida solo puede participar ese mismo equipo, no puede estar en mas de una partida a la vez y a partida se le tiene que pasar la ID del equipo, para que se sepa que equipo esta jugando esa partida.

**> Partida -- Jornada / N:1**
* Hemos echo una relación N:1 porque una partida solo puede estar en una jornada, pero en una jornada puede haber muchas partidas y la partida necesita saber el ID de la jornada para que la partida sepa a que jornada pertenece.

**> Jornada -- Competición / N:1**
* Hemos echo una relación N:1 porque una jornada pertenece a una competición solo, pero una competición puede tener mas de una jornada y la jornada necesita saber la ID de la competición para saber a que competición pertenece.



  


