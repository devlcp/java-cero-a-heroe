# Día 36: Ordenamiento y El Caos Organizado 📊🌪️

## 🎯 Objetivo
Aprender a ordenar listas de objetos complejos y auditar por qué a veces `Collections.sort()` se niega a funcionar.

## 📘 Teoría: ¿Quién va primero?

### 🧠 El problema del criterio
Java sabe ordenar números (1, 2, 3) y Strings (A, B, C).
Pero si tienes una lista de `Usuario`... ¿Quién va primero? ¿El más viejo? ¿El que se llama "Ana"? ¿El que tiene más dinero?
Java NO adivina. Tienes que decírselo.

### 🛠️ Dos caminos: Comparable vs Comparator
1.  **Comparable (DNI):** La clase misma sabe ordenarse. ("Yo soy mayor que tú").
2.  **Comparator (Juez Externo):** Un tercero decide. ("A ver, pónganse en fila por estatura... ahora por edad").

---

## 🕵️‍♂️ Reto del Día: "El Auditor de Raking"

Una IA generó este sistema de Ranking para un juego.
Quiere ordenar a los jugadores por puntaje (del más alto al más bajo).
**El código NO COMPILA.** Dicen que `sort` no funciona.

```java
import java.util.ArrayList;
import java.util.Collections;

class Jugador {
    String nombre;
    int puntaje;
    
    public Jugador(String n, int p) {
        this.nombre = n;
        this.puntaje = p;
    }
    
    @Override
    public String toString() {
        return nombre + ": " + puntaje;
    }
}

public class AuditSort {
    public static void main(String[] args) {
        ArrayList<Jugador> ranking = new ArrayList<>();
        ranking.add(new Jugador("NoobMaster", 100));
        ranking.add(new Jugador("ProGamer", 5000));
        ranking.add(new Jugador("Hacker", 9999));
        
        // CÓDIGO FALLIDO -----------------------------------
        Collections.sort(ranking); // <--- ERROR: Java dice "¿Cómo ordeno esto?"
        // --------------------------------------------------
        
        System.out.println(ranking);
    }
}
```

### 🚨 Tu Misión
1.  Lee el error de compilación. Te dirá que `Jugador` no es `Comparable`.
2.  **Arréglalo de forma moderna:**
    *   No toques la clase `Jugador` (imagina que es de una librería externa y no puedes editarla).
    *   Usa un `Comparator` en el método `sort`.
    *   **Reto Extra:** Queremos orden **DESCENDENTE** (Mayor a menor).

    ```java
    // Pista:
    Collections.sort(ranking, (j1, j2) -> j2.puntaje - j1.puntaje);
    // O más moderno aún:
    ranking.sort(Comparator.comparingInt(j -> j.puntaje).reversed()); // ¡Investiga esto!
    ```

> *Lección de Auditor: La IA a veces usa métodos de ordenamiento antiguos o complejos. Busca siempre la sintaxis de Lambda más limpia.*
