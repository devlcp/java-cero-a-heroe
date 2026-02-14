# Día 73: Diseñando el Analizador de Datos 📊🎬

## 🎯 Objetivo
Planificar una aplicación que lea un archivo CSV de películas (Título, Año, Género, Rating) y responda preguntas complejas usando Streams.

## 📘 Teoría: El Poder de `groupingBy`
Con Streams, puedes hacer "tablas dinámicas" en una línea.
*   **Agrupar por género:** `Map<Genero, List<Pelicula>>`
*   **Promedio de rating por año:** `Map<Year, Double>`

---

## 🏗️ Reto del Día: "El Prompt del Científico de Datos"

Define la estructura de datos moderna:

1.  **Clase de Datos:**
    *   No uses una `class` normal. Usa un **`record Pelicula(...)`**.
    *   Campos: `titulo` (String), `anio` (int), `genero` (String), `rating` (double).

2.  **Interfaz de Análisis:**
    *   `List<Pelicula> cargarDatos(Path ruta);`
    *   `Map<String, Long> contarPorGenero(List<Pelicula> lista);`
    *   `Optional<Pelicula> mejorPelicula(List<Pelicula> lista);`

**Tu Tarea:** Escribe el archivo `AnalizadorInterface.java` y `Pelicula.java` (record).
Mañana usaremos esto.
