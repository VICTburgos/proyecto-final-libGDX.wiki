# Proyecto Final: TRUCO ARG

### Objetivo

Desarrollar un videojuego de **Truco en red**, con posibilidad de jugar en modo **online** o **local (solitario)**, con límite de tiempo para hacerlo dinámico.  
El juego será programado en **Java** y se podrá ejecutar desde consola o usando una interfaz gráfica.

### Alcance

El proyecto incluye:

- Implementación del juego de Truco clásico (con o sin Flor).
- Juego local (solitario con límite de tiempo).
- Juego en red (1v1).
- Control de turnos, jugadas y cantos (Truco, Retruco, Vale Cuatro, Envido, Real Envido, Falta Envido).
- Sistema de puntuación y determinación del ganador.
- Interfaz.

---

## 📄 Descripción de la Propuesta

### 🔍 Apartado de Investigación y Trabajo

Se investigarán y aplicarán los siguientes temas:

- **Sistema de red:** para la creación del modo online.
- **Modelo del juego de Truco:** lógica de cartas, jerarquía, reglas de puntos y cantos.
- **Diseño de interfaz:** básica por consola e interfaz gráfica.
- **Persistencia:** uso de archivos o base de datos para guardar estadísticas o historial de partidas (si el tiempo y el conocimiento lo permiten).

### 🎨 Apartado del Diseño del Juego

#### 📋 Tipo de Juego

Juego de cartas 1v1, basado en el Truco Argentino tradicional.  
Los jugadores tendrán turnos, podrán jugar cartas y cantar jugadas como Envido, Truco o Flor.  
El objetivo es alcanzar los **15 o 30 puntos** (según el modo configurado).

**Lobby de espera:** menú inicial para elegir el modo de juego o crear la sala.
![image](https://github.com/user-attachments/assets/8423e832-b38b-40c4-8148-ae6a2d6e4d65)

#### 🧩 Modos de Juego

**Modo local: Solitario (ordenamiento por palos)**
![{65307F2C-6102-4FF4-B6FE-35EE396DF9AB}](https://github.com/user-attachments/assets/48793f9b-bc56-4591-a495-201020d25d8a)

El jugador deberá acomodar cada carta (representada en azul) en su palo correcto, usando la inicial del palo:

- BASTO = B  
- ORO = O  
- ESPADAS = E  
- COPAS = C  

Reglas adicionales:

- Si ingresa una letra incorrecta, pierde y debe comenzar de nuevo.
- Tiempo por carta: 7 segundos (puede extenderse a 10 segundos).
- Si no ordena en tiempo, pierde.
- Al final se muestran las cartas bien acomodadas.

**Modo multijugador online (1 jugador se conecta a otro)**
![{DCEC44B5-0B29-4FC1-8715-C851932076DE}](https://github.com/user-attachments/assets/06f18496-18c8-4cce-ab77-de5c8363ab0c)

##### 1. Reparto

- Cada jugador recibe 3 cartas.
- Se determina quién es mano (aleatoriamente).
- Se juega a 15 o 30 puntos.

**Botones de canto:**

- ENVIDO = 1  
- TRUCO = 2  
- FLOR = 3  
- MAZO = 4  

##### 2. Flor (opcional)

- Jugador con 3 cartas del mismo palo canta Flor.
- El otro puede responder con Contra Flor o Flor al Resto.
- Se canta antes de cualquier otro canto.

##### 3. Envido (primera ronda)

Cantos posibles:

- Envido (2 puntos)  
- Real Envido (3 puntos)  
- Falta Envido (puntos que le faltan al rival)

Respuestas:

- **Quiero** → se comparan tantos  
- **No Quiero** → el que cantó gana los puntos previos  

Se pueden encadenar cantos, por ejemplo: Envido + Real Envido = 5 puntos.

##### 4. Truco

Cantos:

- Truco (2 puntos)  
- Retruco (3 puntos)  
- Vale Cuatro (4 puntos)

Respuestas:

- Quiero o No Quiero  
- Si se acepta, se juega; si se rechaza, gana el que cantó.

##### 5. Juego de las Tres Manos

- Se juega a mejor de 3 manos.
- Gana quien gana 2 de las 3 manos.
- Desempates:

  - Empate en la primera → gana la segunda.  
  - Empate en la segunda → gana quien ganó la primera.  
  - Empate en la tercera → gana quien ganó la primera.  

- Triple empate: gana la mano igual (raro).

##### 6. Cantos adicionales

**Irse al mazo:**  
Si un jugador se retira, el otro suma 1 punto (2 si es en la primera ronda).

---

### 🃏 Mecánicas del Juego

- Reparto de 3 cartas por jugador.
- Se juega a mejor de 3 manos.
- Posibilidad de cantar Truco, Envido, Real Envido, etc.
- Sistema de respuestas (Quiero / No quiero).
- Contador de puntos y ganador de cada mano.
- Fin de partida al llegar al puntaje pactado.

---

### 🖥️ Interfaz

- **Versión inicial:** texto en consola, menús interactivos y entrada por teclado.
- **Versión final:** interfaz visual con cartas, botones de acción y mensajes.

---

### 🕹️ Jugabilidad Online

- Se elige el modo “en red” o “de a dos” desde el menú.
- Ambos ven cartas, turnos y mensajes en tiempo real.
- Comunicación en tiempo real entre jugadores, sin chat (solo botones).

---

### 💡 Modo Local

- El jugador selecciona el modo "solitario" o "ordenar cartas".
- Ordena cartas contra el tiempo, intentando lograr el mejor ranking.

---

### 📚 Referencias de Inspiración

- [Ludoteka - Truco Argentino](https://www.ludoteka.com/juegos/truco-argentino?jatorri=gp_arg32&gad_source=1&gbraid=0AAAAAD_vAjUTeAHWkxrxWzog4UofDXHWb&gclid=Cj0KCQjwtpLABhC7ARIsALBOCVrUkXy5uoo7aw0cOZ3iyIk_58M07-L_m41py0DIwyDrx0bw375DrGAaAthiEALw_wcB)

- [App en Google Play](https://play.google.com/store/apps/details?id=com.juego.trucoargentino&hl=es_AR&pli=1)

---

## ⚒️ Aportes y Diferenciación

A diferencia de juegos ya existentes, esta versión será:

- Totalmente **personalizable**
- **Adaptable** a diferentes reglas
- Jugable **online**
- Interfaz clara
- Didáctica: enseña sobre redes en Java

---


