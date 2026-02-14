# Día 43: Planificando la Pokedex Auditada 🐉📱

## 🎯 Objetivo
Diseñar la estructura de datos perfecta para una Pokedex antes de que la IA escriba una sola línea de código.

## 📘 Teoría: Eligiendo la Herramienta Correcta

Tienes 3 herramientas principales. ¿Cuál usas para qué?
1.  **List (ArrayList):** Cuando el orden importa (ej. "Los últimos 10 capturados").
2.  **Set (HashSet):** Cuando NO quieres duplicados (ej. "Lista de especies vistas").
3.  **Map (HashMap):** Cuando quieres BUSCAR rápido por nombre (ej. "¿Oye Pokedex, datos de Pikachu?").

---

## 🏗️ Reto del Día: "La Interfaz Maestra"

Diseña la interfaz `PokedexInteface.java`.
Debe tener métodos para:
1.  `registrarPokemon(String nombre, String tipo, int nivel)` -> No debe permitir duplicados (Set logic).
2.  `buscarPorNombre(String nombre)` -> Debe ser INSTANTÁNEO (Map logic).
3.  `listarPorTipo(String tipo)` -> Debe devolver una Lista.

**Tu Trabajo:**
Escribe solo la Interfaz y la clase `Pokemon` (simple POJO con atributos).
Mañana la IA hará el trabajo sucio.
