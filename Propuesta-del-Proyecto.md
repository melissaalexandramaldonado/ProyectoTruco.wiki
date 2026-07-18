# Propuesta de Proyecto: Videojuego de Truco Argentino en 2D

## 1. Objetivos del Proyecto
* **Objetivo General:** Desarrollar un videojuego de Truco Argentino en dos dimensiones (2D) multiplataforma, aplicando conceptos avanzados de programación orientada a objetos, lógica matemática y estructuras de datos dinámicas para la gestión de las cartas y las reglas del juego.
* **Objetivos Específicos:**
  * Implementar el motor gráfico LibGDX para el renderizado eficiente de la interfaz visual y la manipulación de texturas (cartas, mesa de juego, botones).
  * Desarrollar una arquitectura de software modular separando la lógica de negocio (reglas del truco, cálculo de envido, puntajes) de la capa de presentación visual.
  * Diseñar una interfaz de usuario interactiva y fluida que respete los estándares estéticos actuales de un entorno 2D.

## 2. Alcance del Proyecto (Scope)
El proyecto abarcará el desarrollo integral de las mecánicas básicas y fundamentales del Truco Argentino en modalidad "1 vs 1" contra la Inteligencia Artificial (computadora):
* **Fase de Reparto y Mezclado:** Gestión de un mazo virtual de 40 cartas españolas mediante algoritmos de ordenamiento aleatorio, asegurando que no se repitan cartas en una misma mano.
* **Sistema de Puntuación:** Implementación del sistema tradicional de puntos ("malas" y "buenas") hasta alcanzar el límite reglamentario de 30 puntos.
* **Mecánicas de Canto:** Programación de la lógica para el cálculo automático de los puntos de Envido (y sus variantes) y la jerarquía de las fases del Truco (Truco, Retruco, Vale Cuatro).
* **Inteligencia Artificial Básica:** Desarrollo de una lógica de toma de decisiones para el oponente virtual basada en probabilidades y estados de la partida.

## 3. Público Objetivo y Justificación
El videojuego está dirigido a usuarios de todas las edades interesados en los juegos de cartas tradicionales y la cultura argentina. Tecnológicamente, se justifica el uso de Java y LibGDX debido a su robustez, su portabilidad en entornos de escritorio y móviles, y la optimización del ciclo de vida de la aplicación.
