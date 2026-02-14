# Día 32: LinkedList y La Trampa de la Velocidad 🔗🐢

## 🎯 Objetivo
Entender la diferencia entre `ArrayList` y `LinkedList`, y detectar cuándo una IA elige la estructura incorrecta, matando el rendimiento de tu app.

## 📘 Teoría: El Tren de Vagones

### 🧠 ArrayList (Acceso Rápido)
*   **Memoria:** Todos pegados.
*   **Ventaja:** `get(500)` es instantáneo (salta directo al sitio).
*   **Desventaja:** Insertar en el medio es lento (tiene que mover a todos los demás).

### 🧠 LinkedList (Inserción Rápida)
*   **Memoria:** Vagones dispersos conectados por cadenas.
*   **Ventaja:** Insertar en el medio es rápido (solo rompes una cadena y metes el vagón).
*   **Desventaja:** `get(500)` es LENTÍSIMO. Tiene que ir vagón por vagón desde el principio (0 -> 1 -> 2...).

---

## 🕵️‍♂️ Reto del Día: "El Auditor de Performance"

Una IA generó este código para procesar una lista de **100,000 usuarios**. El código funciona, pero el servidor se congela.

```java
import java.util.LinkedList;

public class PerformanceAudit {
    public static void main(String[] args) {
        // La IA eligió LinkedList "porque le gustan las cadenas"
        LinkedList<Integer> numeros = new LinkedList<>();
        
        // Llenamos con muchos datos
        for (int i = 0; i < 100000; i++) {
            numeros.add(i);
        }
        
        System.out.println("Iniciando lectura...");
        long inicio = System.currentTimeMillis();
        
        // CÓDIGO SOSPECHOSO --------------------------------
        // Recorremos usando un bucle for clásico y .get(i)
        for (int i = 0; i < numeros.size(); i++) {
            int n = numeros.get(i); // <--- ¡AQUÍ ESTÁ EL CULPABLE!
            if (n % 1000 == 0) System.out.print(".");
        }
        // --------------------------------------------------
        
        long fin = System.currentTimeMillis();
        System.out.println("\nTiempo total: " + (fin - inicio) + " ms");
    }
}
```

### 🚨 Tu Misión
1.  Ejecútalo tal cual. Observa cúanto tarda (probablemente segundos o minutos).
2.  **Corrige el problema:**
    *   **Opción A (Fácil):** Cambia `LinkedList` por `ArrayList` y mira la diferencia brutal de tiempo.
    *   **Opción B (Maestra):** Mantén `LinkedList`, pero cambia el bucle `for(int i...)` por un `for-each` (`for (int n : numeros)`).
3.  Escribe en un comentario: ¿Por qué el `for-each` arregla el problema de la LinkedList? (Pista: Iteradores).
