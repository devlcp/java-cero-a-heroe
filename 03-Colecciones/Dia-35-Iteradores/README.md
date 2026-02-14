# Día 35: Iteradores y El Error Fantasma 👻🛑

## 🎯 Objetivo
Entender qué pasa "por debajo" cuando recorres una lista y por qué intentar borrar cosas mientras las miras puede hacer explotar tu programa.

## 📘 Teoría: El Cursor Seguro

### 🧠 El problema del `for-each`
El bucle `for (String s : lista)` es muy bonito, pero es **de solo lectura**. Si intentas borrar algo (`lista.remove(s)`) mientras estás dentro del bucle, Java lanza un error llamado `ConcurrentModificationException`.

*   **Analogía:** Imagina que estás contando personas en una fila. Mientras cuentas al número 5, alguien saca al número 6 de la fila. ¡Te pierdes! Tu cuenta ya no vale.

### 🛠️ La Solución: Iterator
Es un objeto "apuntador" que tiene permiso para borrar legalmente.
```java
Iterator<String> it = lista.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("Borrar")) {
        it.remove(); // ¡Seguro! El iterador sabe reajustarse.
    }
}
```

---

## 🕵️‍♂️ Reto del Día: "El Auditor de Accidentes"

La IA generó este código para limpiar una lista de tareas completadas.
El código compila perfectamente. Pero al ejecutarlo... **¡CRASH!**

```java
import java.util.ArrayList;

public class AuditIterator {
    public static void main(String[] args) {
        ArrayList<String> tareas = new ArrayList<>();
        tareas.add("Comprar pan");
        tareas.add("Lavar coche");
        tareas.add("Estudiar Java");
        
        // Simulo que "Lavar coche" está completada y quiero borrarla.
        
        // CÓDIGO PELIGROSO GENERADO POR IA ----------------
        try {
            for (String t : tareas) {
                if (t.equals("Lavar coche")) {
                    tareas.remove(t); // <--- ERROR DE NOVATO
                }
            }
        } catch (Exception e) {
            System.out.println("¡Boom! " + e);
        }
        // --------------------------------------------------
        
        System.out.println("Tareas restantes: " + tareas);
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta y ve el error. (Si tienes suerte y borras el penúltimo elemento a veces no falla, prueba borrando el primero o todos).
2.  **Arregla el código:**
    *   **Opción A (Clásica):** Usa un `Iterator` explícito.
    *   **Opción B (Moderna/Java 8):** Investiga el método presencial `.removeIf()`.
    
    ```java
    // Pista moderna:
    tareas.removeIf(t -> t.equals("Lavar coche")); // Una sola línea, super segura.
    ```

> *Lección de Auditor: Si ves un `remove()` dentro de un `for` de colección, levanta una bandera roja de inmediato. Es un bug esperando ocurrir.*
