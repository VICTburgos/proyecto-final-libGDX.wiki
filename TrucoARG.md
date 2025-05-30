# Proyecto: Truco Argentino Multijugador en Red y solitario

## Introducción
El siguiente trabajo tiene como objetivo principal el desarrollo de un videojuego del tradicional Truco Argentino, implementado en Java, utilizando programación en red para permitir el juego multijugador. Este proyecto busca simular digitalmente este popular juego de cartas, manteniendo las reglas clásicas y permitiendo una experiencia fluida y entretenida para dos jugadores.

### Objetivo
Desarrollar un videojuego de Truco en red, con posibilidad de jugar online (en red), o modo solitario (ordenando cartas por palos), con límite de tiempo para hacerlo dinámico. El juego estará programado en Java y podrá ejecutarse desde consola o con interfaz gráfica.

---

## Descripción

### Tipo de Juego
Juego de cartas 1v1, basado en el Truco Argentino tradicional. Los jugadores tendrán turnos, jugarán cartas y podrán cantar jugadas como Envido, Truco o Flor. El objetivo es alcanzar 15 o 30 puntos, según el modo configurado.

**Lobby de espera:** menú inicial para elegir modo de juego o crear sala.

---

## Modos de Juego

### Modo Local: Solitario (Ordenamiento por palos)
El jugador deberá acomodar cada carta (representada en azul) en su palo correcto, utilizando la letra inicial del palo:

- BASTO = B  
- ORO = O  
- ESPADAS = E  
- COPAS = C  

Si el jugador ingresa una letra incorrecta o inválida, pierde la partida y debe empezar desde el principio. El tiempo para cada carta es de 7 a 10 segundos. Si no ordena a tiempo, pierde y comienza de nuevo.

El juego continúa hasta que el jugador pierda, mostrando al final las cartas que logró acomodar.

### Modo Multijugador Online
Un jugador se conecta con otro para jugar en red.

---

## Reparto y Mecánicas Generales

- Cada jugador recibe 3 cartas.
- Se determina aleatoriamente quién es mano.
- Se juega a 15 o 30 puntos, según configuración.
- Cantos posibles (botones en pantalla o por orden):  
  - ENVIDO = 1  
  - TRUCO = 2  
  - FLOR = 3  
  - MAZO = 4

---

## Flor (Opcional)
- Jugador con 3 cartas del mismo palo canta Flor.
- El otro puede cantar Contra Flor o Flor al Resto si tiene Flor.
- Se define antes de cualquier otro canto (primera ronda).

---

## Envido (Primera Ronda)

**Cantos posibles (acumulables y en orden creciente):**  
- Envido (2 puntos)  
- Real Envido (3 puntos)  
- Falta Envido (puntos que le faltan al rival para ganar o “las buenas”)

**Respuestas posibles:**  
- Quiero → se juega y se comparan tantos.  
- No Quiero → el que cantó gana los puntos previos.

Se pueden encadenar cantos (Ejemplo: Envido + Real Envido = 5 puntos). El ganador del canto se lleva los puntos.

---

## Truco (Puede cantarse en cualquier momento)

**Escalada de cantos:**  
- Truco (2 puntos)  
- Retruco (3 puntos)  
- Vale Cuatro (4 puntos)

Después de cada canto:  
- El otro dice Quiero o No Quiero.  
- Si rechaza, el que cantó gana los puntos en juego.  
- Si acepta, continúa la ronda con esos puntos en disputa; gana quien tenga la carta más alta.

---

## Juego de las Tres Manos

- Se juega a mejor de tres manos (una carta por mano).
- Gana quien gane 2 de las 3 manos.
- En caso de empate en alguna mano:  
  - Empate en la primera mano → gana la segunda.  
  - Empate en la segunda mano → gana quien ganó la primera.  
  - Empate en la tercera mano → gana quien ganó la primera.  
  - Triple empate (raro) → gana la mano.

---

## Cantos Adicionales

- **Irse al mazo:** Un jugador se retira si cree que no puede ganar. El otro suma 1 punto (o 2 si es en la primera ronda).

---

## Mecánicas del Juego

- Reparto de 3 cartas por jugador.
- Juego a mejor de 3 manos.
- Posibilidad de cantar Truco, Envido, Real Envido, Flor, etc.
- Sistema de respuestas (Quiero / No quiero).
- Contador de puntos y ganador de cada mano.
- Fin de partida cuando un jugador alcanza el puntaje pactado.

---

## Interfaz

- **Versión inicial:** texto en consola con menús interactivos y entradas por teclado.  
- **Versión final:** interfaz visual con cartas, botones y mensajes en pantalla.

---

## Jugabilidad Online

- El jugador elige modo “en red” o “de a dos” desde el menú.
- Ambos ven cartas, turnos y mensajes en tiempo real.
- Comunicación vía botones, no chat.

---

## Modo Local

- El jugador elige modo “solitario” u “ordenar cartas”.
- Debe apilar cartas con límite de tiempo y competir por el mejor ranking de tiempo.

---

