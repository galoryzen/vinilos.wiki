# Acuerdos
1. Todos los integrantes del equipo se compromente a mantener una comunicacion constante por el medio de comunicacion escogido, donde deben ser contestados las dudas en plazos de 2h.
2. Todos los integrantes se comprometen a ser puntuales con las ceremonias acordadas, en caso de no poder asistir, la persona debe comunicar con al menos 1h o 30min de atencion el motivo de su inasistencia, y a ponerse al dia de manera asincronica.
3. Todos los integrantes deben cumplir con los requisitos de calidad de las entregas, en caso de no poder realizarlo, deben comunicarlo con el grupo con un tiempo de 2 dias de antelacion con respecto al limite de la entrega.
4. Todos los integrantes se compromente a estar disponibles a colaborar en sesiones de pair programming. 
5. Todos los integrantes se compromente a realizra la comunicacion unicamente por el medio establecido.

# Metodologias
El equipo de desarrollo manejara los siguientes encuentros:
- Reuniones los dias _lunes_ de una duracion de *1 hora* a las *8:00PM* (hora colombiana) con el fin de planear el trabajo de la semana.
- Reuniones los dias _jueves_ de una duracion de *15 minutos* a las *8:00 PM* (hora colombiana) con el fin de reportar avances de la semana.
- Reuniones los dias _domingo_ de una duracion de *1 hora* a las *4:00PM* con el fin de organizar la entrega y retrospectiva.

## Medios de Comunicacion
Se trabajaran dos maneras de comuniacion:
- De manera asincronica: Mensajes por el canal de Slack y los comentarios de los PR por la plataforma de GitHub
- De manera sincronica: Reuniones virtuales por Zoom.

## Toma de decisiones
Se usaran los siguientes metodos de toma de decisiones en caso de que se presente alguna decision en la que todo el equipo no este de acuerdo:
- Argumentacion de las perspectivas
- Votacion
- Se escoge la idea con mas cantidad de votos

## Flujo de trabajo
Se trabajara con el sistema de ramificacion GitFlow con las siguientes ramas:
- main: Rama principal
- relase: Rama que tendra el lanzamiento del sprint
- development: Rama que tendra todo el trabajo desarrollado durante el sprint.
- feature: Rama de cada desarrollador donde se manejaran sus funcionalidades nuevas.

Donde el flujo es el siguiente:
1. El desarrollador crea una rama de *feature/[ID-ISSUE]* con su trabajo.
2. El desarrollador cuando termina crear su PR apuntado a *development*.
3. Una vez, su trabajo es revisado, probado y aprobado por al menos un integrante del equipo, mergea a *development*.
4. Cuando el sprint termine, se mergea la rama de development a *release*.
5. Se hace el lanzaminto del sprint y se mergea la rama de *release* a *main*.

> [!NOTE]
> Todo los PR deben contar con al menos pruebas unitarias.

## Roles
El equipo de trabajo decidio un SCRUM Master rotativo por sprint, el resto son desarrolladores.

## Division del trabajo
Se realizara una sesion de planeacion, donde cada integrante selecciona la tarea la cual el considere que es mas apto y se mantenga un balance entre los integrantes, posterior a eso cada uno crea sus subtareas dentro de la historia y las va desarrollando.

Se usara un tablero KanBan donde cada uno va actualizando las subtareas.