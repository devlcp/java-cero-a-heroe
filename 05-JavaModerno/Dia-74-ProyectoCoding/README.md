# Día 74: Tuberías de Datos en Acción 🌊🎬

## 🎯 Objetivo
Hacer que la IA implemente tu interfaz usando **SOLO Streams**. Prohibido usar bucles `for`.

## 🕵️‍♂️ Reto del Día: "La Auditoría de Streams"

1.  **Prompt:** *"Implementa `AnalizadorInterface`. Usa Java Streams para todo. Prohibido usar bucles `for` o `while` explícitos. Usa NIO para leer el archivo."*
2.  **Auditoría (Checklist):**
    *   [ ] **Lectura:** ¿Usó `Files.lines()`? (Bien) ¿O `Scanner`? (Mal).
    *   [ ] **Parsing:** ¿Usó `map(linea -> new Pelicula(...))`?
    *   [ ] **Conteo:** ¿Usó `Collectors.groupingBy(Pelicula::genero, Collectors.counting())`?
        *   Si la IA escribió un `forEach` para meter cosas en un Mapa manualmente... **¡Rechaza el código!**
    *   [ ] **Max:** ¿Usó `.max(Comparator.comparingDouble(Pelicula::rating))`?

3.  **Refactor:**
    *   Si ves un bucle, destrúyelo y reemplázalo por un Stream.
    *   Si ves una clase anónima, cámbiala por una Lambda o Referencia.

> *Lección de Auditor: El código con Streams bien hecho se lee como una sentencia SQL: "Select genero, count(*) from peliculas group by genero".*
