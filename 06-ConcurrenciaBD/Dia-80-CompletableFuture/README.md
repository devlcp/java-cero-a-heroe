# Día 80: El Futuro Prometido (CompletableFuture) 🔮🔄

## 🎯 Objetivo
Hacer tareas asíncronas sin bloquear el hilo principal y **encadenar resultados** (cuando termines A, haz B).
Adiós al "Callback Hell".

## 📘 Teoría: Promesas
Un `CompletableFuture<String>` es una caja vacía que se llenará en el futuro con un resultado... o un error.

*   `supplyAsync(() -> ...)`: Haz esto en otro hilo.
*   `.thenApply(s -> ...)`: Cuando termines, transforma el resultado (Map).
*   `.thenAccept(s -> ...)`: Cuando termines, imprime o guarda (Consumer).
*   `.exceptionally(e -> ...)`: Si falla, haz esto.

---

## 🕵️‍♂️ Reto del Día: "El Pedido de Pizza"

Una IA generó este proceso de pedir pizza.
Lo hizo **secuencial** (bloqueante). Tarda 3 segundos en total.
Queremos hacerlo asíncrono para que el usuario pueda seguir navegando mientras se cocina.

```java
public class AuditAsync {
    public static void main(String[] args) {
        // CÓDIGO BLOQUEANTE
        String pizza = prepararMasa(); // 1s
        String horneada = hornear(pizza); // 1s
        String entregada = repartir(horneada); // 1s
        
        System.out.println("Disfruta: " + entregada);
    }
    
    // Métodos simulados con Thread.sleep(1000)...
}
```

### 🚨 Tu Misión
Refactoriza usando `CompletableFuture`:

```java
CompletableFuture.supplyAsync(() -> prepararMasa())
                 .thenApply(masa -> hornear(masa))
                 .thenApply(pizza -> repartir(pizza))
                 .thenAccept(fin -> System.out.println("Disfruta: " + fin));

System.out.println("Mientras tanto, veo TikTok...");
// Nota: Necesitarás un sleep en el main para que no se cierre el programa antes de terminar.
```

> *Lección de Auditor: Bloquear el hilo principal esperando respuestas de red es pecado mortal. Usa Asincronía.*
