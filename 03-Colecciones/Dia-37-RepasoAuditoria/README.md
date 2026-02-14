# Día 37: La Gran Auditoría Semanal 📋🕵️‍♂️

## 🎯 Objetivo
Poner a prueba tus ojos de halcón. Te enfrentas a un código "Legacy" (viejo y malo) generado por una IA perezosa. Tienes que encontrar **3 errores críticos**.

## 📘 Teoría: El Checklist del Auditor
Antes de aprobar un Pull Request (PR), revisa:
1.  **Rendimiento:** ¿Estás recorriendo una LinkedList con un índice? ¿Estás anidando bucles innecesariamente?
2.  **Seguridad:** ¿Estás modificando una lista mientras la recorres? (`ConcurrentModification`).
3.  **Lógica:** ¿Usaste `==` en Strings? ¿Olvidaste `equals/hashCode` en un Set?

---

## 🕵️‍♂️ Reto del Día: "El Sistema de Votación Roto"

Una IA generó este sistema para contar votos de una elección.
**El código tiene 3 errores fatales.** Encuéntralos y arréglalos.

```java
import java.util.ArrayList;
import java.util.HashMap;

public class AuditFinal {
    public static void main(String[] args) {
        ArrayList<String> votos = new ArrayList<>();
        votos.add("Partido A"); votos.add("Partido B"); votos.add("Partido A");
        votos.add("Nulo"); votos.add("Partido C");
        
        // ERROR 1: Eliminando "Nulo" de forma insegura
        for (String v : votos) {
            if (v.equals("Nulo")) {
                votos.remove(v); // 💣 ¡CRASH!
            }
        }
        
        // Contando votos
        HashMap<String, Integer> resultados = new HashMap<>();
        for (String v : votos) {
            // ERROR 2: Lógica innecesariamente compleja y lenta
            if (resultados.containsKey(v)) {
                int actual = resultados.get(v);
                resultados.put(v, actual + 1);
            } else {
                resultados.put(v, 1);
            }
        }
        
        // ERROR 3: Ordenando el HashMap (¡Los HashMaps NO tienen orden!)
        // La IA intentó hacer un cast imposible o asumir un orden
        String ganador = resultados.keySet().iterator().next(); 
        System.out.println("Ganador (quizás): " + ganador);
        // *El primero que sale no es el que tiene más votos, es aleatorio.*
    }
}
```

### 🚨 Tu Misión
1.  Arregla el **Error 1** usando `removeIf`.
2.  Optimiza el **Error 2** usando `getOrDefault`.
3.  Soluciona el **Error 3**: Encuentra quién tiene el valor más alto realmente (necesitarás recorrer el mapa o usar `Collections.max`).

> *Si logras esto, estás listo para dejar de ser Junior y empezar a diseñar sistemas.*
