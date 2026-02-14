# Día 65: Adiós al Null Pointer Exception (Optional) 🚫💀

## 🎯 Objetivo
Eliminar el error más común de la historia de Java: `NullPointerException`.
Entender que `null` es un error de diseño. Si algo puede no existir, devuélvelo en una cajita `Optional`.

## 📘 Teoría: La Caja de Schrödinger
Un `Optional<String>` es una caja.
*   Puede tener un String dentro (`Optional.of("Hola")`).
*   Puede estar vacía (`Optional.empty()`).
*   **PERO NUNCA ES NULL.** La caja siempre existe.

### 🛠️ Métodos Clave
*   `.isPresent()`: ¿Hay algo?
*   `.ifPresent(x -> ...)`: Si hay algo, haz esto.
*   `.orElse("Nada")`: Si está vacía, dame esto por defecto.
*   `.orElseThrow(...)`: Si está vacía, explota con este error específico.

---

## 🕵️‍♂️ Reto del Día: "El Defensor del Null"

Una IA escribió este método para buscar usuarios (pero devuelve null si no escuentra).
El código cliente está lleno de `if (u != null)`.

```java
public class AuditOptional {
    public static String buscarUsuario(int id) {
        if (id == 1) return "Juan";
        return null; // <--- CULPABLE
    }

    public static void main(String[] args) {
        String u = buscarUsuario(99);
        
        // CÓDIGO DEFENSIVO FEO
        if (u != null) {
            System.out.println("Usuario: " + u.toUpperCase());
        } else {
            System.out.println("No encontrado");
        }
    }
}
```

### 🚨 Tu Misión
1.  **Refactoriza `buscarUsuario`:** Haz que devuelva `Optional<String>`.
    *   Usa `Optional.of("Juan")` o `Optional.empty()`.
2.  **Refactoriza el `main`:**
    *   Elimina el `if-else`.
    *   Usa una sola línea elegante:
    ```java
    buscarUsuario(99).ifPresentOrElse(
        u -> System.out.println("Usuario: " + u.toUpperCase()),
        () -> System.out.println("No encontrado")
    );
    ```

> *Lección de Auditor: Devolver `null` en una API pública es de mala educación. Devuelve `Optional`.*
