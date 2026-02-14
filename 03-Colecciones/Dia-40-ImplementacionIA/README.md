# Día 40: El Capataz y la IA Albañil 👷‍♂️🤖

## 🎯 Objetivo
Usar la interfaz que diseñamos ayer para generar la implementación con IA, y luego **auditar** línea por línea si obedeció nuestras reglas.

## 📘 Teoría: Prompt Engineering para Java

### 🧠 El Prompt Perfecto
No digas: *"Hazme el código"*.
Di: *"Actúa como un Senior Java Developer. Implementa la siguiente interfaz `TiendaContrato` usando un `HashMap` para almacenar el inventario. Asegúrate de manejar casos de stock negativo lanzando excepciones."*
[Pega tu código de ayer aquí]

---

## 🏗️ Reto del Día: "La Auditoría de la Tienda"

1.  Dale tu interfaz a tu IA favorita (ChatGPT, Gemini, Claude).
2.  Copia el código que te genere en `TiendaImpl.java`.
3.  **AUDITORÍA (Puntos Críticos):**
    *   **¿Usó HashMap?** (Bien).
    *   **¿Qué pasa si buscas un ID que no existe?** ¿Devuelve `null`, `0` o lanza error? ¿Coincide con lo que tú querías?
    *   **¿Permite stock negativo?** (Si vendes 5 y tienes 3... ¿te deja el stock en -2? Si es así, **la IA falló**).

### 🛠️ Corrección
Si encuentras errores (y los encontrarás):
1.  No le pidas a la IA que lo arregle.
2.  **Arréglalo tú a mano.** Esa es la verdadera práctica. Entender el código ajeno y mejorarlo.
