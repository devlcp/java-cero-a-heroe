# Día 34: Mapas y El Tesoro Escondido 🗺️🔑

## 🎯 Objetivo
Entender los `Mapas` (Diccionarios Clave-Valor) y auditar cómo iterar sobre ellos eficientemente.

## 📘 Teoría: El Casillero

### 🧠 ¿Qué es un Map?
No es una colección de elementos sueltos (como List o Set). Es una colección de **PAREJAS**.
*   **Clave (Key):** Única (como tu DNI o número de casillero).
*   **Valor (Value):** Lo que hay dentro (puede repetirse).

Ejemplo: Agenda Telefónica.
*   Clave: "Mamá" (Solo hay una).
*   Valor: "555-1234".

### 🛠️ Código Básico
```java
HashMap<String, Integer> edades = new HashMap<>();
edades.put("Ana", 25);
edades.put("Beto", 30);
edades.put("Ana", 26); // ¡Sobreescribe el 25!

System.out.println(edades.get("Ana")); // 26
```

---

## 🕵️‍♂️ Reto del Día: "El Auditor de Búsqueda"

Una IA generó este código para contar cuántas veces aparece cada palabra en una lista.
El código funciona, pero... es horrible y lento.

```java
import java.util.ArrayList;
import java.util.HashMap;

public class AuditMap {
    public static void main(String[] args) {
        ArrayList<String> palabras = new ArrayList<>();
        palabras.add("Java"); palabras.add("Python"); palabras.add("Java");
        
        // Objetivo: Mapa {Java=2, Python=1}
        HashMap<String, Integer> conteo = new HashMap<>();
        
        // CÓDIGO GENERADO POR IA (VERSIÓN JUNIOR) ----------------
        for (String palabra : palabras) {
            // "Si no está, ponlo en 0. Luego súmale 1".
            if (conteo.containsKey(palabra) == false) {
                conteo.put(palabra, 0);
            }
            
            Integer valorActual = conteo.get(palabra); // Va a buscar la caja
            conteo.put(palabra, valorActual + 1);      // Vuelve a buscar para guardar
        }
        // --------------------------------------------------------
        
        System.out.println(conteo);
    }
}
```

### 🚨 Tu Misión
1.  **Analiza la ineficiencia:** En cada vuelta del bucle, la IA hace hasta 3 operaciones de búsqueda (`containsKey`, `get`, `put`). ¡Demasiado trabajo!
2.  **Optimiza (Nivel Senior):**
    *   Investiga el método `.getOrDefault(clave, valorPorDefecto)`.
    *   Reescribe el bucle para hacerlo en **UNA SOLA LÍNEA** dentro del for.
    
    ```java
    // Pista:
    conteo.put(palabra, conteo.getOrDefault(palabra, 0) + 1);
    ```
    *   *Bonus:* Si usas Java 8+, investiga `.merge()`.

> *Lección de Auditor: Las IAs a veces escriben código muy "verboso" (con muchos pasos innecesarios). Aprende los métodos modernos del API para simplificar.*
