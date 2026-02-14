# Día 38: El Arquitecto de Software 🏗️📐

## 🎯 Objetivo
Dejar de pensar en "Cómo escribo este bucle" y empezar a pensar en "**Cómo diseño este sistema para que la IA lo implemente bien**".

## 📘 Teoría: Diseño por Contrato

### 🧠 El Arquitecto vs El Albañil
*   **El Albañil (IA):** Pone ladrillos muy rápido. Si le dices "haz una pared aquí", la hace. Si le dices "haz una pared sin puerta", la hace (y te quedas encerrado).
*   **El Arquitecto (Tú):** Decide DÓNDE van las paredes y CÓMO se conectan las habitaciones.

### 📝 Interfaces como Planos
Si quieres que la IA haga un trabajo excelente, no le pidas "haz un programa de tienda".
Pídele: "Implementa ESTA interfaz".

```java
// Tú diseñas esto (El Contrato):
public interface Tienda {
    void agregarProducto(Producto p);
    boolean comprar(String nombreProducto, Usuario u);
    List<Producto> buscar(String criterio);
}
```
Si le das esto a la IA, ella está **obligada** a llenar los huecos. Tú controlas la estructura, ella el relleno.

---

## 🏗️ Reto del Día: "El Diseño de la Biblioteca"

No escribas implementación hoy. Solo diseño.
Vas a diseñar una **Biblioteca Digital**.

**Requisitos:**
1.  Define una clase `Libro` (solo atributos: titulo, autor, isbn, isPrestado).
2.  Define una **Interfaz** `GestionBiblioteca`.
    *   Método para registrar libro.
    *   Método para prestar libro a un usuario (devuelve boolean si tuvo éxito).
    *   Método para devolver libro.
    *   Método para buscar libros por autor.
3.  Crea un archivo `Estructura.java` con estas definiciones vacías.

**Prompt para mañana:**
Mañana le daremos este archivo a la IA y le diremos: *"Implementa esta interfaz usando un HashMap para búsquedas rápidas por ISBN"*. Veremos si obedece.
