# Día 13: El Guion de tu Aventura 📜🖊️

## 🎯 Objetivo
Planificar tu primer proyecto grande antes de escribir una sola línea de código. "Pensar primero, programar después".

## 📘 Teoría: Diseño de Juegos (GDD Simplificado)

### 🧠 ¿Qué vamos a construir?
**"La Mazmorra de Java"**: Una aventura de texto donde el jugador se mueve por habitaciones, encuentra objetos y debe escapar o morir.

### 🗺️ El Mapa (Tu Tarea de Hoy)
No vamos a programar hoy. Vamos a diseñar.

Toma un papel y lápiz (o un archivo de texto) y define:

1.  **La Historia:** ¿Quién eres? ¿Dónde estás? ¿Cuál es la meta? (Ej. Eres un caballero buscando el Caliz Sagrado en un castillo).
2.  **Las Habitaciones:** Diseña al menos 3 lugares conectados.
    *   Ej. *Entrada* (vas al Norte) -> *Pasillo* (vas al Este) -> *Tesoro*.
3.  **Los Peligros:** ¿Qué pasa si te equivocas? (Ej. Un pozo sin fondo, un dragón).
4.  **La Condición de Victoria:** ¿Qué necesitas para ganar?

### 🧩 Diagrama de Flujo Lógico
Dibuja (mentalmente o en papel) cómo funcionará el bucle del juego:
1.  Mostrar descripción del lugar actual.
2.  Preguntar "¿Qué haces?".
3.  Leer opción (Norte, Sur, Mironear).
4.  Si es correcta -> Moverse a otro lugar.
5.  Si es una trampa -> Perder vida.
6.  Repetir hasta Ganar o Morir.

## 💻 Reto del Día
**"El Documento de Diseño"**

Crea un archivo `Diseño.md` en esta carpeta y escribe tu plan. Mañana lo convertiremos en código real.

**Ejemplo de Plan:**
*   **Inicio:** Sala Oscura.
*   **Opciones:**
    *   "Encender antorcha": Ves una puerta.
    *   "Correr": Te golpeas contra la pared (-1 vida).
*   **Habitación 2:** El Puente Roto.
    *   Necesitas saltar (probabilidad de caer).

¡Sé creativo! Es TU juego.
