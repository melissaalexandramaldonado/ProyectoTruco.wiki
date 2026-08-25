Truco Argentino en 2D
Propuesta de tema — Laboratorio y Programación 5.º año

Tema: Truco Argentino en 2D
Fecha: 29/06/2026

Integrantes del grupo de trabajo
Melissa Alexandra Maldonado
Tomás Lautaro Ortega

1. Introducción

El presente proyecto consiste en el desarrollo de una adaptación digital del clásico Truco Argentino, implementada como un videojuego 2D para PC. El juego estará orientado a una modalidad singleplayer local, donde un usuario competirá contra una inteligencia artificial.

La interacción se realizará mediante una interfaz gráfica tipo mesa, utilizando el mouse para seleccionar cartas y realizar distintas acciones del juego. Además de incorporar las reglas tradicionales del Truco, se incluirán variantes originales desarrolladas por el equipo, como el "Ultra Envido" y el "Vale 6".

Este proyecto permitirá aplicar conocimientos de Programación Orientada a Objetos, lógica algorítmica y bases de datos SQL adquiridos durante la cursada.

1.1 Objetivo

El objetivo de este proyecto es desarrollar un videojuego 2D para PC basado en el clásico Truco Argentino, con modalidad singleplayer local contra una inteligencia artificial.

El sistema incorporará dos mecánicas originales diseñadas por el equipo: el "Ultra Envido" y la apuesta "Vale 6".

El videojuego será desarrollado utilizando el lenguaje Java versión 21 junto con el framework LibGDX versión 1.14.0. Para la ejecución en escritorio se utilizará el módulo LWJGL3.

A través de este trabajo se busca aplicar de manera práctica los conocimientos de Programación Orientada a Objetos, lógica algorítmica y persistencia de datos mediante bases de datos SQL, desarrollando una estructura de software organizada, escalable y funcional.

1.2 Alcance

El alcance del proyecto involucra la creación del videojuego utilizando las tecnologías e interfaces mencionadas, teniendo en cuenta el desarrollo de la lógica de cartas y una modalidad enfocada en el Singleplayer (un jugador), que se enfrenta a la computadora.

En términos de contenido, modos y funcionalidades, el alcance se define de esta manera:

1.2.1 Alcance mínimo

El juego funcionará de manera local en una misma PC, donde el usuario jugará contra un oponente controlado por Inteligencia Artificial (IA) con lógica algorítmica básica de descarte y canto.

Esta versión contemplará el flujo completo de una partida convencional a 15 o 30 puntos, tomando en cuenta la gestión automatizada del reparto de cartas, el reconocimiento de quién es "mano" y quién es "pie", y las tres rondas clásicas de juego.

A nivel visual y de mecánicas, se implementará la interfaz gráfica en 2D mediante LibGDX, permitiendo usar el mouse para seleccionar y tirar las cartas en pantalla, un menú interactivo y un contador de puntos dinámico.

El sistema procesará matemáticamente la jerarquía estándar del Truco (desde el As de Espadas hasta el 4), el cálculo automático de los puntos del Envido tradicional y los cantos clásicos (Envido, Real Envido, Falta Envido, Truco, Retruco y Vale 4).

También integrará las dos variantes especiales desarrolladas por el equipo: el "Ultra Envido", que valdrá 7 puntos, y la apuesta del "Vale 6", que valdrá 6 puntos.

Asimismo, el alcance mínimo incluirá la implementación de una base de datos SQL local destinada al almacenamiento de estadísticas básicas (partidas jugadas, ganadas y perdidas) y un historial simple de las partidas disputadas.

Aclaración sobre la mecánica del Ultra Envido

El "Ultra Envido" funciona como un canto de retruco para los tantos y otorga un valor fijo de 7 puntos directos a la mesa.

Por lo tanto, solo podrá ser cantado si la suma de las apuestas acumuladas anteriores es estrictamente menor a 7 puntos (por ejemplo: tras un Envido, un Envido-Envido, o un Envido-Real Envido).

Si el oponente realiza una combinación que ya iguale o supere los 7 puntos, como la sucesión Envido-Envido-Real Envido que ya suma 7, el "Ultra Envido" quedará deshabilitado por lógica de juego, ya que no representaría un aumento en la apuesta actual.

1.2.2 Alcance deseable

Si el desarrollo del proyecto avanza según lo planificado, se intentarán implementar funcionalidades adicionales que enriquecerán la experiencia del usuario:

Incorporación de múltiples niveles de dificultad para la inteligencia artificial.
Personalización avanzada de cartas y mesas de juego.
Sistema de estadísticas detalladas.
Historial completo de partidas disputadas.
Efectos de sonido y voces durante los cantos.
Animaciones para Truco, Envido y demás apuestas.
Sistema de logros y récords personales.
Implementación de nuevas variantes opcionales de reglas.

1.3 Base de datos SQL

El proyecto utilizará una base de datos SQL local para almacenar información persistente del usuario. La comunicación entre la aplicación desarrollada en Java y la base de datos se realizará mediante JDBC (Java Database Connectivity).

Para esta etapa del proyecto se utilizará SQLite como motor de base de datos, debido a que permite trabajar con una base de datos local integrada al proyecto y resulta adecuada para una aplicación de escritorio que no requiere un servidor de base de datos externo.

La información almacenada permitirá conservar los datos aun cuando el juego sea cerrado.

Información que se persistirá

Entre los datos que se registrarán se encuentran:

Nombre del jugador.
Partidas jugadas.
Partidas ganadas.
Partidas perdidas.
Dificultad seleccionada.
Puntajes obtenidos.
Cantidad de veces que se cantó Truco.
Cantidad de veces que se cantó Envido.
Cantidad de veces que se utilizó Ultra Envido.
Cantidad de veces que se utilizó Vale 6.
Mejor racha de victorias.
Historial de partidas disputadas.
Configuración seleccionada por el jugador.

┌──────────────────────┬─────────┬───────┬──────────────────────────────────────────────┐
│ Campo                │ Tipo    │ Clave │ Descripción                                  │
├──────────────────────┼─────────┼───────┼──────────────────────────────────────────────┤
│ id_jugador           │ INTEGER │ PK    │ Identificador único del jugador             │
│ nombre               │ TEXT    │ —     │ Nombre del jugador                          │
└──────────────────────┴─────────┴───────┴──────────────────────────────────────────────┘

TABLA: Partidas

┌──────────────────────┬─────────┬───────┬──────────────────────────────────────────────┐
│ Campo                │ Tipo    │ Clave │ Descripción                                  │
├──────────────────────┼─────────┼───────┼──────────────────────────────────────────────┤
│ id_partida           │ INTEGER │ PK    │ Identificador único de la partida            │
│ id_jugador           │ INTEGER │ FK    │ Jugador que disputó la partida               │
│ fecha                │ TEXT    │ —     │ Fecha de la partida                          │
│ resultado            │ TEXT    │ —     │ Resultado de la partida                      │
│ puntaje_jugador      │ INTEGER │ —     │ Puntaje obtenido por el jugador              │
│ puntaje_ia           │ INTEGER │ —     │ Puntaje obtenido por la IA                   │
│ dificultad           │ TEXT    │ —     │ Dificultad utilizada                         │
└──────────────────────┴─────────┴───────┴──────────────────────────────────────────────┘

TABLA: EstadisticasJugador

┌──────────────────────┬─────────┬───────┬──────────────────────────────────────────────┐
│ Campo                │ Tipo    │ Clave │ Descripción                                  │
├──────────────────────┼─────────┼───────┼──────────────────────────────────────────────┤
│ id_estadistica       │ INTEGER │ PK    │ Identificador de la estadística              │
│ id_jugador           │ INTEGER │ FK    │ Jugador al que pertenecen las estadísticas  │
│ partidas_jugadas     │ INTEGER │ —     │ Cantidad de partidas jugadas                 │
│ partidas_ganadas     │ INTEGER │ —     │ Cantidad de partidas ganadas                 │
│ partidas_perdidas    │ INTEGER │ —     │ Cantidad de partidas perdidas                │
│ truco                │ INTEGER │ —     │ Cantidad de veces que cantó Truco             │
│ envido               │ INTEGER │ —     │ Cantidad de veces que cantó Envido            │
│ ultra_envido         │ INTEGER │ —     │ Cantidad de veces que utilizó Ultra Envido   │
│ vale_6               │ INTEGER │ —     │ Cantidad de veces que utilizó Vale 6         │
│ mejor_racha          │ INTEGER │ —     │ Mejor racha de victorias                     │
└──────────────────────┴─────────┴───────┴──────────────────────────────────────────────┘

TABLA: HistorialCantos

┌──────────────────────┬─────────┬───────┬──────────────────────────────────────────────┐
│ Campo                │ Tipo    │ Clave │ Descripción                                  │
├──────────────────────┼─────────┼───────┼──────────────────────────────────────────────┤
│ id_canto             │ INTEGER │ PK    │ Identificador del canto                      │
│ id_partida           │ INTEGER │ FK    │ Partida en la que se realizó                 │
│ tipo_canto           │ TEXT    │ —     │ Tipo de canto realizado                      │
│ jugador              │ TEXT    │ —     │ Jugador o IA que realizó el canto             │
└──────────────────────┴─────────┴───────┴──────────────────────────────────────────────┘

TABLA: Configuracion

┌──────────────────────┬─────────┬───────┬──────────────────────────────────────────────┐
│ Campo                │ Tipo    │ Clave │ Descripción                                  │
├──────────────────────┼─────────┼───────┼──────────────────────────────────────────────┤
│ id_configuracion     │ INTEGER │ PK    │ Identificador de configuración               │
│ id_jugador           │ INTEGER │ FK    │ Jugador asociado                             │
│ dificultad           │ TEXT    │ —     │ Dificultad seleccionada                      │
│ tema_mesa            │ TEXT    │ —     │ Diseño de mesa seleccionado                  │
│ mazo                 │ TEXT    │ —     │ Diseño de cartas seleccionado                │
└──────────────────────┴─────────┴───────┴──────────────────────────────────────────────┘

Relaciones

Las relaciones principales serán:

Un jugador puede disputar muchas partidas: Jugadores 1:N Partidas.
Un jugador posee sus estadísticas: Jugadores 1:1 EstadisticasJugador.
Una partida puede contener muchos cantos: Partidas 1:N HistorialCantos.
Un jugador puede tener una configuración guardada: Jugadores 1:1 Configuracion.

Las claves foráneas permitirán relacionar los registros de las distintas tablas y mantener la integridad de los datos.

Consultas SQL previstas

Se utilizarán consultas SQL para insertar, consultar, modificar y eliminar información.

INSERT

Se utilizará para registrar un nuevo jugador o una nueva partida.

INSERT INTO Jugadores (nombre)
VALUES ('Jugador');
SELECT

Se utilizará para recuperar estadísticas e historial.

SELECT *
FROM Partidas
WHERE id_jugador = 1;
UPDATE

Se utilizará para actualizar las estadísticas del jugador.

UPDATE EstadisticasJugador
SET partidas_ganadas = partidas_ganadas + 1
WHERE id_jugador = 1;
DELETE

Se utilizará para eliminar información cuando sea necesario, por ejemplo, un registro de historial.

DELETE FROM HistorialCantos
WHERE id_canto = 1;

La conexión entre Java y SQLite se realizará mediante JDBC, permitiendo que el videojuego guarde y recupere la información de manera persistente.

1.4 Temas a investigar
Eje de Interfaz y Motor Gráfico
Framework LibGDX y ciclo de vida

Estudio de la arquitectura del framework, centrándose en la clase ApplicationListener y la implementación de Screen para lograr transiciones limpias entre el menú principal y el tablero de juego.

Renderizado eficiente

Investigación sobre el funcionamiento de SpriteBatch y el sistema de coordenadas bidimensionales para dibujar y mover las cartas en la pantalla de forma fluida.

Eje de Lógica y Algoritmos del Rival
Algoritmo probabilístico de decisiones

Desarrollo de un sistema basado en la clase Random de Java. Se investigará cómo estructurar condicionales para que la computadora analice el valor de sus cartas y, mediante un porcentaje de probabilidad al azar, determine si debe cantar, aceptar una apuesta o irse al mazo.

Entornos de información oculta

Estudio sobre cómo programar la toma de decisiones de la computadora en un entorno donde no puede conocer las cartas del usuario, simulando una conducta de juego real y evitando que la máquina haga "trampa" conociendo los datos del jugador.

Eje de Mecánicas y Estructura de Datos
Jerarquías del juego

Uso de arreglos y colecciones en Java para almacenar las 40 cartas del mazo. Se programará la lógica que determine automáticamente qué carta gana en la mesa según las reglas del Truco.

Cálculos automatizados

Desarrollo del sistema matemático para contar los puntos del Envido tradicional por palos y la asignación automatizada de los roles de "mano" y "pie" en cada ronda.

Eje Multimedia y Optimización
Gestión de Sprites

Aprendizaje sobre el manejo de texturas para optimizar el rendimiento de las imágenes de las cartas diseñadas bajo la estética Pixel Art.

Ambiente sonoro interactivo

Uso de la clase Sound de LibGDX para la reproducción fluida de archivos de audio cortos destinados a los efectos de sonido estilo arcade durante los cantos y jugadas.

Eje de Desarrollo Colaborativo
Control de versiones mediante Git

Estudio y aplicación de comandos básicos en Git y el uso de repositorios en la nube como GitHub. Esto permitirá fusionar el código fuente desarrollado por los integrantes del equipo de forma organizada, asegurando el control de cambios y evitando la pérdida de archivos compartidos.

Eje de Base de Datos
Estudio del lenguaje SQL.
Uso del motor SQLite.
Conexión entre Java y SQLite mediante JDBC.
Diseño y normalización de tablas.
Definición de claves primarias y foráneas.
Definición de relaciones entre tablas.
Consultas INSERT, SELECT, UPDATE y DELETE.
Persistencia de estadísticas y configuraciones.
Guardado y recuperación del historial de partidas.

2. Descripción de la propuesta
2.1 Concepto y estructura del juego

El proyecto consiste en el desarrollo de un videojuego interactivo de cartas basado en el Truco Argentino, diseñado exclusivamente para un solo jugador en entorno de escritorio (PC).

La experiencia de juego se dividirá en dos pantallas principales controladas mediante el sistema de pantallas (Screens) del motor gráfico.

2.2 Pantallas principales
2.2.1 Menú principal

Una pantalla inicial interactiva donde el usuario podrá iniciar una nueva partida.

Además, si el tiempo de desarrollo lo permite, se incorporarán opciones adicionales de personalización visual y selección del nivel de dificultad de la inteligencia artificial.

2.2.2 Tablero de juego (mesa)

El entorno principal donde se desarrollará la partida.

En esta pantalla se mostrarán de forma dinámica:

El puntaje actual de la IA.
El puntaje actual del jugador.
El mazo de descarte en el centro.
Las cartas activas en la mano del usuario ubicadas en la parte inferior.
Referencia visual del tablero

Insertar aquí la imagen/boceto original del tablero incluido en la propuesta aprobada.

La imagen se utiliza como referencia para la distribución general de los elementos de la interfaz.

Fuente: Captura obtenida de la aplicación Truco Blyts.

2.3 Aspecto gráfico

El juego se presentará utilizando una perspectiva cenital (top-down view), similar a la disposición clásica de los juegos de cartas digitales, permitiendo al usuario observar todo el tablero desde arriba.

Los gráficos se diseñarán bajo una estética Pixel Art en 2D en alta definición, buscando un aspecto visual limpio pero con estilo retro (estilo arcade).

Las cartas contarán con ilustraciones detalladas para distinguir fácilmente los palos (Espada, Basto, Oro y Copa) y se aplicarán texturas optimizadas para que el renderizado de la mesa sea fluido.

Referencia visual del diseño

Insertar aquí la imagen/boceto original del diseño de cartas y tablero incluido en la propuesta aprobada.

La imagen se utiliza como referencia para la estética visual del proyecto.

Fuente: Captura obtenida de la aplicación Truco Blyts.

2.4 Controles e interacción

Toda la interacción del usuario se realizará mediante el uso del mouse.

El jugador podrá seleccionar sus cartas en mano pasando el cursor por encima y hacer clic para tirarlas al centro de la mesa.

La interfaz gráfica contará con botones interactivos en pantalla para realizar los cantos tradicionales y las variantes exclusivas creadas por el equipo (Ultra Envido y Vale 6).

La interfaz dispondrá además de botones específicos para:

Cantar Truco, Retruco y Vale 4.
Cantar Envido, Real Envido, Falta Envido y Ultra Envido.
Aceptar o rechazar apuestas.
Irse al mazo.
Iniciar una nueva mano.
Volver al menú principal.

El sistema gestionará de manera automática los turnos, bloqueando las acciones del usuario cuando sea el momento de jugar de la computadora y liberándolas cuando el jugador deba tomar una decisión, garantizando un flujo de juego ordenado y ágil.

2.5 Inteligencia artificial rival

La inteligencia artificial (IA) será la encargada de controlar al oponente del jugador durante toda la partida.

Su comportamiento estará basado en algoritmos probabilísticos y en la evaluación del valor de las cartas disponibles en su mano.

Para la toma de decisiones se utilizará la clase Random de Java, permitiendo que la computadora analice diferentes situaciones de juego y determine, según probabilidades previamente definidas, si debe aceptar o rechazar apuestas, cantar Truco o Envido, jugar una carta específica o irse al mazo.

Además, la IA respetará las condiciones propias de un entorno de información oculta, evitando acceder a las cartas del jugador y simulando un comportamiento similar al de un jugador humano real.

2.6 Reglas especiales

Además de las reglas tradicionales del Truco Argentino, el proyecto incorporará dos mecánicas originales desarrolladas por el equipo: el "Ultra Envido" y el "Vale 6".

El "Ultra Envido" funcionará como una ampliación del sistema clásico de apuestas del Envido, otorgando un valor fijo de siete puntos. Este canto solo podrá realizarse cuando la suma de las apuestas previas sea inferior a siete puntos.

Por otro lado, el "Vale 6" actuará como una extensión del sistema de apuestas del Truco, permitiendo elevar aún más el valor de la mano cuando ambos jugadores decidan continuar la apuesta.

Estas variantes buscarán aportar una mayor profundidad estratégica y diferenciar el proyecto de otras adaptaciones digitales existentes del Truco Argentino.

2.7 Base de datos

El sistema incorporará una base de datos SQLite local con el objetivo de almacenar información persistente del usuario.

La comunicación entre el videojuego y la base de datos se realizará mediante JDBC (Java Database Connectivity).

La base de datos permitirá guardar información relevante, como:

El nombre del jugador.
Las partidas jugadas.
Las victorias y derrotas obtenidas.
El nivel de dificultad seleccionado.
La cantidad de veces que se realizaron determinados cantos.
Las estadísticas relacionadas con el desempeño del usuario.
Las configuraciones visuales seleccionadas.
El historial de partidas disputadas.

La información se conservará incluso después de cerrar el juego.

La estructura de tablas, campos, claves, relaciones y consultas se encuentra detallada en la sección 1.3 Base de datos SQL.

2.8 Tácticas de trabajo

Durante el desarrollo del proyecto se planificará una separación clara entre la lógica del juego y la interfaz gráfica.

Una parte del código se encargará exclusivamente de los gráficos y la visualización, mientras que otra gestionará la lógica matemática de las cartas, los puntos y las reglas del Truco.

Esta organización permitirá realizar modificaciones visuales sin afectar el funcionamiento interno del juego.

Asimismo, se buscará mantener un ritmo de juego dinámico, automatizando el cálculo de puntos y optimizando los tiempos de respuesta de la inteligencia artificial para que las partidas resulten ágiles y cómodas para el usuario.

El proyecto será desarrollado de forma colaborativa utilizando Git y GitHub para el control de versiones, permitiendo organizar el trabajo y mantener un registro de los cambios realizados por cada integrante.

Planificación por etapas
Creación del proyecto base.
Desarrollo de la clase Carta.
Implementación del mazo.
Programación de la jerarquía.
Programación de Envido.
Programación de Truco.
Desarrollo de la IA.
Implementación de la interfaz.
Implementación de la base de datos.
Integración de la base de datos con el videojuego.
Pruebas y corrección de errores.
Distribución del trabajo
Melissa Maldonado: diseño de la interfaz gráfica, recursos multimedia y personalización visual.
Tomás Ortega: lógica del juego, inteligencia artificial e implementación de la base de datos.
Ambos integrantes: pruebas, documentación e integración/corrección de errores.

3. Aportes

En esta sección se enumeran las mejoras y las ideas innovadoras que aporta el proyecto en comparación con los juegos de Truco convencionales existentes.

1. Variantes originales en las apuestas

El principal aporte innovador del juego es la inclusión del "Ultra Envido" y el "Vale 6".

Estas mecánicas, desarrolladas por el equipo, introducen nuevas posibilidades estratégicas dentro del juego tradicional.

El Ultra Envido obliga al jugador a considerar el valor acumulado de las apuestas previas antes de utilizarlo, mientras que el Vale 6 permite aumentar aún más el valor de una mano.

2. Desafío progresivo contra la máquina

Como funcionalidad deseable, el proyecto podría incorporar un sistema de cuatro niveles de dificultad: Fácil, Normal, Difícil e Imposible.

Esto permitirá que los jugadores principiantes puedan aprender progresivamente las reglas del juego, mientras que los jugadores experimentados encontrarán un desafío mayor frente a una inteligencia artificial capaz de tomar decisiones más complejas.

3. Modernización visual de un clásico

El Truco Argentino será adaptado a una estética Pixel Art de estilo arcade, ofreciendo una experiencia visual moderna y atractiva.

Además, el usuario podrá personalizar distintos aspectos visuales, como los diseños de los mazos y los colores de la mesa.

4. Registro de estadísticas mediante base de datos

El uso de una base de datos SQL permitirá almacenar el historial de partidas, estadísticas de juego y configuraciones del usuario, brindando una experiencia más personalizada y permitiendo realizar un seguimiento del progreso del jugador a lo largo del tiempo.

4. Aprobación

Esto deja constancia de la aceptación del tema propuesto.

Firma:

Aclaración:

Fecha: