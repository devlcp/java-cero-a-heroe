# Día 64: La Trinidad (Filter, Map, Reduce) 🔻🗺️📦

## 🎯 Objetivo
Dominar las 3 operaciones que mueven el mundo moderno del Big Data.
*   **Filter:** Quedarse con algunos.
*   **Map:** Transformarlos a otra cosa.
*   **Reduce:** Juntarlos todos en uno solo.

## 📘 Teoría: El Ejemplo del Sandwich
Tienes una lista de [Pan, Lechuga, Tomate, Jamón, Pan].

1.  **Filter (Vegetariano):** [Pan, Lechuga, Tomate, Pan]. (Sacamos el Jamón).
2.  **Map (Cocinar):** [Tostada, Lechuga Tostada, Tomate Asado, Tostada]. (Transformamos cada uno).
3.  **Reduce (Armar):** "Un Sandwich Vegetariano Tostado". (Juntamos todo).

---

## 🕵️‍♂️ Reto del Día: "El Procesador de Nombres"

Una IA generó este código para:
1.  Tomar una lista de nombres.
2.  Quedarse con los que empiezan por "A".
3.  Convertirlos a MAYÚSCULAS.
4.  Imprimirlos.

```java
import java.util.Arrays;
import java.util.List;
import java.util.ArrayList;

public class AuditMapFilter {
    public static void main(String[] args) {
        List<String> nombres = Arrays.asList("Ana", "Beto", "Alicia", "Zac");
        
        // CÓDIGO VERBOSO GENERADO POR IA
        List<String> resultado = new ArrayList<>();
        for (String s : nombres) {
            if (s.startsWith("A")) {
                String mayus = s.toUpperCase();
                resultado.add(mayus);
            }
        }
        
        for (String s : resultado) {
            System.out.println(s);
        }
    }
}
```

### 🚨 Tu Misión
1.  Refactorízalo a **UNA sola sentencia** (pipeline):
    *   `.stream()`
    *   `.filter(...)`
    *   `.map(...)` --> Aquí usas `String::toUpperCase`.
    *   `.forEach(...)` --> Aquí usas `System.out::println`.

> *Lección de Auditor: Separar la lógica en pasos pequeños (filter, luego map) hace que el código cuente una historia. El bucle `for` mezclaba todo.*
