# **Propuesta de tema Laboratorio y Programación 5to año**

<img width="405" height="493" alt="image" src="https://github.com/user-attachments/assets/d40a73f6-8421-45b2-a5c3-4d49a815e0fd" />


**## Tema: Truco Argentino en 2D**

Integrantes del grupo de trabajo: Melissa Alexandra Maldonado y Tomás Lautaro Ortega

**### 1     Introducción**

El presente proyecto consiste en el desarrollo de una adaptación digital del clásico Truco Argentino, implementada como un videojuego 2D para PC. El juego estará orientado a una modalidad singleplayer local, donde un usuario competirá contra una inteligencia artificial. La interacción se realizará mediante una interfaz gráfica tipo mesa, utilizando el mouse para seleccionar cartas y realizar distintas acciones del juego. Además de incorporar las reglas tradicionales del Truco, se incluirán variantes originales desarrolladas por el equipo, como el "Ultra Envido" y el "Vale 6". Este proyecto permitirá aplicar conocimientos de Programación Orientada a Objetos, lógica algorítmica y bases de datos SQL adquiridos durante la cursada. 

**### 1.1    Objetivo**

El objetivo de este proyecto es desarrollar un videojuego 2D para PC basado en el clásico Truco Argentino, con modalidad singleplayer local contra una inteligencia artificial. El sistema incorporará dos mecánicas originales diseñadas por el equipo: el "Ultra Envido" y la apuesta "Vale 6". El videojuego será desarrollado utilizando el lenguaje Java (versión 21) junto con el framework LibGDX (versión 1.14.0), empleando el entorno de desarrollo IntelliJ IDEA Community Edition. 
A través de este trabajo se busca aplicar de manera práctica los conocimientos de Programación Orientada a Objetos, lógica algorítmica y persistencia de datos mediante bases de datos SQL, desarrollando una estructura de software organizada, escalable y funcional. 


**### 1.2    Alcance**

El alcance del proyecto involucra la creación del videojuego utilizando las tecnologías e interfaces mencionadas, teniendo en cuenta el desarrollo de la lógica de cartas y una modalidad enfocada en el Singleplayer (Un jugador), que se enfrenta a la computadora. En términos de contenido, modos y funcionalidades, el alcance se define de esta manera:

**### 1.2.1 Alcance Mínimo: **

El juego funcionará de manera local en una misma PC, donde el usuario jugará contra un oponente controlado por Inteligencia Artificial (IA) con lógica algorítmica básica de descarte y canto. Esta versión contemplará el flujo completo de una partida convencional a 15 o 30 puntos, tomando en cuenta la gestión automatizada del reparto de cartas, el reconocimiento de quién es "mano" y quién es "pie", y las tres rondas clásicas de juego.
A nivel visual y de mecánicas, se implementará la interfaz gráfica en 2D mediante LibGDX, permitiendo usar el mouse para seleccionar y tirar las cartas en pantalla, un menú interactivo y un contador de puntos dinámico. El sistema procesará matemáticamente la jerarquía estándar del truco (desde el As de Espadas hasta el 4), el cálculo automático de los puntos del Envido tradicional y los cantos clásicos (Envido, Real Envido, Falta Envido, Truco, Retruco, Vale 4). También integrará las dos variantes especiales del equipo: el "Ultra Envido" (que valdrá 7 puntos) y la apuesta del "Vale 6" (que valdrá 6 puntos).
Asimismo, el alcance mínimo incluirá la implementación de una base de datos SQL local destinada al almacenamiento de estadísticas básicas (partidas jugadas, ganadas y perdidas) y un historial simple de las partidas disputadas. 
Aclaración sobre la mecánica del Ultra Envido:
 El "Ultra Envido" funciona como un canto de retruco para los tantos y otorga un valor fijo de 7 puntos directos a la mesa. Por lo tanto, solo podrá ser cantado si la suma de las apuestas acumuladas anteriores es estrictamente menor a 7 puntos (por ejemplo: tras un Envido, un Envido-Envido, o un Envido-Real Envido). Si el oponente realiza una combinación que ya iguale o supere los 7 puntos (como la sucesión Envido-Envido-Real Envido que ya suma 7), el "Ultra Envido" quedará deshabilitado por lógica de juego, ya que no representaría un aumento en la apuesta actual. 

**### 1.2.2 Alcance deseable**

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
La información almacenada permitirá conservar datos aun cuando el juego sea cerrado.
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
Algunas tablas previstas para la base de datos serán:
Jugadores.
Partidas.
EstadisticasJugador.
HistorialCantos.
Configuracion.

**### 1.4 Temas a investigar**

Eje de Interfaz y Motor Gráfico

Framework LibGDX y Ciclo de vida: Estudio de la arquitectura del framework, centrándose en la clase ApplicationListener y la implementación de Screen para lograr transiciones limpias entre el menú principal y el tablero de juego.
Renderizado Eficiente: Investigación sobre el funcionamiento de SpriteBatch y el sistema de coordenadas bidimensionales para dibujar y mover las cartas en la pantalla de forma fluida.

Eje de Lógica y Algoritmos del Rival

Algoritmo Probabilístico de Decisiones: Desarrollo de un sistema basado en la clase Random de Java. Se investigará cómo estructurar condicionales para que la computadora analice el valor de sus cartas y, mediante un porcentaje de probabilidad al azar, determine si debe cantar, aceptar una apuesta o irse al mazo.
Entornos de Información Oculta: Estudio sobre cómo programar la toma de decisiones de la computadora en un entorno donde no puede conocer las cartas del usuario, simulando una conducta de juego real (evitando que la máquina haga "trampa" conociendo los datos del jugador).

Eje de Mecánicas y Estructura de Datos

Jerarquías del Juego: Uso de arreglos (arrays) y colecciones en Java para almacenar las 40 cartas del mazo. Se programará la lógica que determine automáticamente qué carta gana en la mesa según las reglas del Truco.
Cálculos Automatizados: Desarrollo del sistema matemático para contar los puntos del Envido tradicional por palos y la asignación automatizada de los roles de "mano" y "pie" en cada ronda.

Eje Multimedia y Optimización

Gestión de Sprites: Aprendizaje sobre el manejo de texturas para optimizar el rendimiento de las imágenes de las cartas diseñadas bajo la estética Pixel Art.
Ambiente Sonoro Interactivo: Uso de la clase Sound de LibGDX para la reproducción fluida de archivos de audio cortos destinados a los efectos de sonido estilo arcade durante los cantos y jugadas.

Eje de Desarrollo Colaborativo

Control de versiones mediante Git: Estudio y aplicación de comandos básicos en Git y el uso de repositorios en la nube (como GitHub). Esto permitirá fusionar el código fuente desarrollado por los integrantes del equipo de forma organizada, asegurando el control de cambios y evitando la pérdida de archivos compartidos.

Eje de Base de Datos

○ Estudio del lenguaje SQL.
○ Uso del motor SQL.
○ Conexión entre Java y SQL mediante JDBC.
○ Diseño y normalización de tablas.
○ Consultas SQL (INSERT, SELECT, UPDATE y DELETE).
○ Persistencia de estadísticas y configuraciones.
○ Guardado y recuperación del historial de partidas. 

**### 2    Descripción de la propuesta**

### **2.1 Concepto y Estructura del Juego**

 El proyecto consiste en el desarrollo de un videojuego interactivo de cartas basado en el Truco Argentino, diseñado exclusivamente para un solo jugador en entorno de escritorio (PC). La experiencia de juego se dividirá en dos pantallas principales controladas mediante el sistema de pantallas (Screens) del motor gráfico:

### **2.2 Pantallas principales**

### ** 2.2.1 Menú Principal**
Una pantalla inicial interactiva donde el usuario podrá iniciar una nueva partida. Además, si el tiempo de desarrollo lo permite, se incorporarán opciones adicionales de personalización visual y selección del nivel de dificultad de la inteligencia artificial. 

**### 2.2.2 Tablero de Juego (Mesa)**

 El entorno principal donde se desarrollará la partida. En esta pantalla se mostrarán de forma dinámica el puntaje actual de la IA y del jugador, el mazo de descarte en el centro y las cartas activas en la mano del usuario ubicadas en la parte inferior.

<img width="229" height="512" alt="imageen 2" src="https://github.com/user-attachments/assets/b19d324a-3d4f-47a4-b7e2-35f8841262be" />


Referencia visual de la estructura general del tablero de juego.
La imagen se utiliza únicamente como inspiración para la distribución de los elementos de la interfaz.
Fuente: Captura obtenida de la aplicación Truco Blyts. 

**### 2.3 Aspecto gráfico **

 El juego se presentará utilizando una perspectiva cenital (top-down view), similar a la disposición clásica de los juegos de cartas digitales, permitiendo al usuario observar todo el tablero desde arriba. Los gráficos se diseñarán bajo una estética Pixel Art en 2D en alta definición, buscando un aspecto visual limpio pero con estilo retro (estilo arcade). Las cartas contarán con ilustraciones detalladas para distinguir fácilmente los palos (Espada, Basto, Oro y Copa) y se aplicarán texturas optimizadas para que el renderizado de la mesa sea fluido.

<img width="166" height="296" alt="imag 1" src="https://github.com/user-attachments/assets/ee7e5a29-6295-4999-8869-b53772595232" />


Referencia visual del diseño de cartas y tablero de juego.
 La imagen se utiliza únicamente como inspiración para la estética visual del proyecto.
 Fuente: Captura obtenida de la aplicación Truco Blyts.
 
https://www.youtube.com/shorts/25BilyYZurI


**### 2.4 Controles e interacción**

Toda la interacción del usuario se realizará mediante el uso del mouse. El jugador podrá seleccionar sus cartas en mano pasando el cursor por encima y hacer clic para tirarlas al centro de la mesa.
La interfaz gráfica contará con botones interactivos en pantalla para realizar los cantos tradicionales y las variantes exclusivas creadas por el equipo (Ultra Envido y Vale 6).
La interfaz dispondrá además de botones específicos para:
Cantar Truco, Retruco y Vale 4.
Cantar Envido, Real Envido, Falta Envido y Ultra Envido.
Aceptar o rechazar apuestas.
Irse al mazo.
Iniciar una nueva mano.
Volver al menú principal.
El sistema gestionará de manera automática los turnos, bloqueando las acciones del usuario cuando sea el momento de jugar de la computadora y liberándolas cuando el jugador deba tomar una decisión, garantizando un flujo de juego ordenado y ágil.

### **2.5 Inteligencia artificial rival **

La inteligencia artificial (IA) será la encargada de controlar al oponente del jugador durante toda la partida. Su comportamiento estará basado en algoritmos probabilísticos y en la evaluación del valor de las cartas disponibles en su mano.
Para la toma de decisiones se utilizará la clase Random de Java, permitiendo que la computadora analice diferentes situaciones de juego y determine, según probabilidades previamente definidas, si debe aceptar o rechazar apuestas, cantar Truco o Envido, jugar una carta específica o irse al mazo.
Además, la IA respetará las condiciones propias de un entorno de información oculta, evitando acceder a las cartas del jugador y simulando un comportamiento similar al de un jugador humano real.

**### 2.6 Reglas especiales**

Además de las reglas tradicionales del Truco Argentino, el proyecto incorporará dos mecánicas originales desarrolladas por el equipo: el "Ultra Envido" y el "Vale 6".
El "Ultra Envido" funcionará como una ampliación del sistema clásico de apuestas del Envido, otorgando un valor fijo de siete puntos. Este canto solo podrá realizarse cuando la suma de las apuestas previas sea inferior a siete puntos.
Por otro lado, el "Vale 6" actuará como una extensión del sistema de apuestas del Truco, permitiendo elevar aún más el valor de la mano cuando ambos jugadores decidan continuar la apuesta.
Estas variantes buscarán aportar una mayor profundidad estratégica y diferenciar el proyecto de otras adaptaciones digitales existentes del Truco Argentino.

**### 2.7 Base de datos**

El sistema incorporará una base de datos SQL local con el objetivo de almacenar información persistente del usuario. La comunicación entre el videojuego y la base de datos se realizará mediante JDBC (Java Database Connectivity).
La base de datos permitirá guardar información relevante, como el nombre del jugador, las partidas jugadas, las victorias y derrotas obtenidas, el nivel de dificultad seleccionado, la cantidad de veces que se realizaron determinados cantos y otras estadísticas relacionadas con el desempeño del usuario.
Asimismo, el sistema almacenará configuraciones visuales seleccionadas por el jugador y el historial de partidas disputadas, permitiendo mantener la información incluso después de cerrar el juego.

Motor de base de datos
Se utilizará SQLite como motor de base de datos y JDBC para conectar la aplicación desarrollada en Java con SQLite.
SQLite permite almacenar la información del juego sin necesidad de utilizar un servidor externo.

Información que se almacenará
La base de datos permitirá almacenar:

Nombre del jugador.
Partidas realizadas.
Partidas ganadas y perdidas.
Dificultad seleccionada.
Resultado de cada partida.
Puntajes del jugador y de la IA.

Historial de cantos realizados.

Configuración de sonido y volumen.

Tablas

Jugadores
Campo           Tipo        Clave
id_jugador      INTEGER     PK
nombre          TEXT

Partidas
Campo           Tipo        Clave
id_partida      INTEGER     PK
id_jugador      INTEGER     FK
fecha           TEXT
dificultad      TEXT
resultado       TEXT
puntos_jugador  INTEGER
puntos_ia       INTEGER

Nota: id_jugador referencia a Jugadores(id_jugador).

EstadisticasJugador
Campo             Tipo        Clave
id_estadistica    INTEGER     PK
id_jugador        INTEGER     FK
partidas_jugadas  INTEGER
partidas_ganadas  INTEGER
partidas_perdidas INTEGER

Nota: id_jugador referencia a Jugadores(id_jugador).

HistorialCantos
Campo           Tipo        Clave
id_canto        INTEGER     PK
id_partida      INTEGER     FK
jugador         TEXT
canto           TEXT
respuesta       TEXT

Nota: id_partida referencia a Partidas(id_partida).

Configuracion
Campo             Tipo        Clave
id_configuracion  INTEGER     PK
volumen           INTEGER
sonido_activado   INTEGER

Relaciones

Jugadores tiene una relación 1 a N con Partidas.
Jugadores tiene una relación 1:1 con EstadisticasJugador.
Partidas tiene una relación 1 a N con HistorialCantos.

**### 2.8 Tácticas de trabajo**
Durante el desarrollo del proyecto se planificará una separación clara entre la lógica del juego y la interfaz gráfica. Una parte del código se encargará exclusivamente de los gráficos y la visualización, mientras que otra gestionará la lógica matemática de las cartas, los puntos y las reglas del Truco. Esta organización permitirá realizar modificaciones visuales sin afectar el funcionamiento interno del juego.
Asimismo, se buscará mantener un ritmo de juego dinámico, automatizando el cálculo de puntos y optimizando los tiempos de respuesta de la inteligencia artificial para que las partidas resulten ágiles y cómodas para el usuario.
El proyecto será desarrollado de forma colaborativa utilizando Git y GitHub para el control de versiones, permitiendo organizar el trabajo y mantener un registro de los cambios realizados por cada integrante.
La planificación por etapas:
Creación del proyecto base.
Desarrollo de la clase Carta.
Implementación del mazo.
Programación de la jerarquía.
Programación de Envido.
Programación de Truco.
Desarrollo de la IA.
Implementación de la interfaz.
Integración de la base de datos.
Pruebas y corrección de errores.

Melissa Maldonado se encargará principalmente del diseño de la interfaz gráfica, recursos multimedia y personalización visual.
Tomás Ortega se encargará principalmente de la lógica del juego, la inteligencia artificial y la implementación de la base de datos.
Ambos integrantes participarán conjuntamente en las pruebas, documentación y corrección de errores.


**### 3 Aportes**

En esta sección se enumeran las mejoras y las ideas innovadoras que aporta el proyecto en comparación con los juegos de Truco convencionales existentes:
1. Variantes originales en las apuestas: El principal aporte innovador del juego es la inclusión del "Ultra Envido" y el "Vale 6". Estas mecánicas, desarrolladas por el equipo, introducen nuevas posibilidades estratégicas dentro del juego tradicional. El Ultra Envido obliga al jugador a considerar el valor acumulado de las apuestas previas antes de utilizarlo, mientras que el Vale 6 permite aumentar aún más el valor de una mano.
2. Desafío progresivo contra la máquina: Como funcionalidad deseable, el proyecto podría incorporar un sistema de cuatro niveles de dificultad (Fácil, Normal, Difícil e Imposible). Esto permitirá que los jugadores principiantes puedan aprender progresivamente las reglas del juego, mientras que los jugadores experimentados encontrarán un desafío mayor frente a una inteligencia artificial capaz de tomar decisiones más complejas.
3. Modernización visual de un clásico: El Truco Argentino será adaptado a una estética Pixel Art de estilo arcade, ofreciendo una experiencia visual moderna y atractiva. Además, el usuario podrá personalizar distintos aspectos visuales, como los diseños de los mazos y los colores de la mesa.
4. Registro de estadísticas mediante base de datos: El uso de una base de datos SQL permitirá almacenar el historial de partidas, estadísticas de juego y configuraciones del usuario, brindando una experiencia más personalizada y permitiendo realizar un seguimiento del progreso del jugador a lo largo del tiempo.
