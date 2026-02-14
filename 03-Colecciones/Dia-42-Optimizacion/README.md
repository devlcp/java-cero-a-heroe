# Día 42: La Carrera de Velocidad (Optimización) 🏎️⏱️

## 🎯 Objetivo
Detectar cuando la IA escribe código LENTO (O(n^2)) y optimizarlo usando las estructuras de datos correctas.

## 📘 Teoría: Big O para Principiantes

### 🧠 ¿Cuánto tarda?
*   **O(1) - Instantáneo:** `HashMap.get()` o `ArrayList.get()`. No importa si hay 1 o 1 millón de datos.
*   **O(n) - Lineal:** Recorrer una lista con un `for`. Si hay 1 millón, haces 1 millón de pasos.
*   **O(n^2) - Cuadrático (LENTO):** Un `for` dentro de otro `for`. Si hay 1 millón, haces 1 billón de pasos. **¡EVITAR!**

---

## 🕵️‍♂️ Reto del Día: "El Optimizador de Búsquedas"

La IA generó este código para encontrar si dos listas tienen elementos en común (Intersección).
Funciona, pero para listas grandes es eterno.

```java
import java.util.ArrayList;
import java.util.List;

public class AuditOptimization {
    public static void main(String[] args) {
        List<String> listaA = new ArrayList<>(); // Imagina que tiene 10,000 datos
        List<String> listaB = new ArrayList<>(); // Imagina que tiene 10,000 datos
        // ... (código para llenar listas) ...

        // CÓDIGO LENTO DE LA IA (O(n^2)) ----------------
        int comunes = 0;
        for (String a : listaA) {
            if (listaB.contains(a)) { // .contains() en lista recorre toda la listaB
                comunes++;
            }
        }
        // -----------------------------------------------
        System.out.println("En común: " + comunes);
    }
}
```

### 🚨 Tu Misión
El método `.contains()` en una `List` es lento (tiene que mirar uno por uno).
Si lo haces dentro de un bucle, es **lentísimo**.

**Optimízalo usando un `HashSet`:**
1.  Convierte `listaB` en un `HashSet`.
2.  Ahora `.contains()` es instantáneo (O(1)).
3.  Tu bucle ahora será rapidísimo.

> *Lección de Auditor: Siempre que veas un `.contains()` dentro de un bucle grande, pregúntate: ¿Podría usar un Set aquí?*
