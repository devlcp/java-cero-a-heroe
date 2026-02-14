# Día 44: La Pokedex en Manos de la IA 🤖🏗️

## 🎯 Objetivo
Hacer que la IA implemente tu diseño y luego **destrozar su código** con una auditoría implacable.

## 📘 Teoría: Code Review
Cuando revisas código de otros (o de IA), busca "Olores de Código" (Code Smells):
*   ¿Bucles innecesarios?
*   ¿Variables con nombres raros?
*   ¿Falta de validaciones (null, vacíos)?

---

## 🕵️‍♂️ Reto del Día: "La Inspección"

1.  Dale tu interfaz a la IA: *"Implementa esta interfaz `PokedexInterface` de la forma más eficiente posible."*
2.  **Analiza la Implementación:**
    *   **¿Usó un `HashMap` para `buscarPorNombre`?**
        *   ✅ SÍ: ¡Bien! O(1).
        *   ❌ NO (Usó una Lista y un bucle): ¡MAL! O(n). **Ordénale que lo cambie.**
    
    *   **¿Usó un `Set` para evitar duplicados?**
        *   ✅ SÍ: Bien.
        *   ❌ NO: Pregúntale *"¿Qué pasa si agrego a Pikachu dos veces?"*.

3.  **El Bug del Tipo:**
    *   Mira cómo implementó `listarPorTipo`. Probablemente recorre toda la estructura cada vez (O(n)).
    *   **Reto Senior:** ¿Podrías tener un SEGUNDO mapa `HashMap<String, List<Pokemon>>` donde la clave sea el TIPO?
        *   Así, `listarPorTipo("Fuego")` sería instantáneo. ¡Pídeselo!

> *Tu trabajo es empujar a la IA a la excelencia.*
