# Día 31: ArrayLists y El Primer "Bug" de la IA 🎒🤖

## 🎯 Objetivo
Entender qué es un `ArrayList` (una mochila mágica que crece sola) y **detectar un error clásico** que las IAs suelen cometer al generar código.

## 📘 Teoría: La Mochila Infinita

### 🧠 Array vs ArrayList
*   **Array Normal (`[]`):** Como una caja de huevos. Tiene tamaño fijo. Si compraste la de 6, no le caben 7.
*   **ArrayList:** Como una mochila mágica. Empieza vacía, pero si metes 100 cosas, se estira para que quepan.

### 🛠️ Código Básico (Lo que la IA escribe bien)
```java
import java.util.ArrayList;

ArrayList<String> mochila = new ArrayList<>();
mochila.add("Poción"); // Agregar
mochila.add("Espada");
System.out.println(mochila.get(0)); // Leer (índice 0)
mochila.remove(0); // Borrar
System.out.println(mochila.size()); // Tamaño
```

---

## 🕵️‍♂️ Reto del Día: "El Crítico de Código"

Le pedí a ChatGPT que escribiera un método para **borrar todas las palabras que tengan menos de 3 letras** de una lista.
La IA generó esto:

```java
import java.util.ArrayList;

public class AuditoriaIA {
    public static void main(String[] args) {
        ArrayList<String> palabras = new ArrayList<>();
        palabras.add("Hola");
        palabras.add("Sol"); // <3 letras (Borrar)
        palabras.add("Mar"); // <3 letras (Borrar)
        palabras.add("Java");
        
        // CÓDIGO GENERADO POR IA (CON ERROR) ----------------
        for (int i = 0; i < palabras.size(); i++) {
            String p = palabras.get(i);
            if (p.length() < 4) {
                palabras.remove(i);
            }
        }
        // ----------------------------------------------------
        
        System.out.println(palabras); 
    }
}
```

### 🚨 Tu Misión
1.  Copia el código y ejecútalo.
2.  **¿Qué pasó?** Debería haber borrado "Sol" y "Mar". ¿Quedó alguna?
3.  **¿Por qué falló?** (Pista: Piensa qué pasa con los índices cuando borras algo y el bucle sigue avanzando).
4.  **Arregla el código.** (Investiga: ¿Cómo se borra seguramente mientras recorres? ¿Iterador? ¿Bucle al revés?).

> *Como "AI-Augmented Engineer", tu trabajo no es escribir el bucle, es saber que **borrar en un for normal es peligroso** y corregirlo.*
