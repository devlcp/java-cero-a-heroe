# Día 82: Repaso de Concurrencia (Auditoría de Hilos) 🕵️‍♂️🧵

## 🎯 Objetivo
Entrenar el ojo para detectar problemas de concurrencia en código, sin ejecutarlo.
Race Conditions, Deadlocks y bloqueos innecesarios.

## 📘 Teoría: Los Pecados Capitales
1.  **Variable compartida sin `synchronized` ni `Atomic`:** Race Condition seguro.
2.  **`new Thread()` en bucle:** OutOfMemory o latencia alta.
3.  **IO Bloqueante en Main:** UI congelada.
4.  **`Thread.sleep()` "para que funcione":** Código frágil. Si la red va lenta, fallará.

---

## 🕵️‍♂️ Reto del Día: "El Código Frankestein"

Una IA generó este "gestor de descargas". Tiene TODOS los errores.

```java
import java.util.ArrayList;
import java.util.List;

public class AuditReviewConcurrency {
    static List<String> descargas = new ArrayList<>(); // ¡ArrayList NO es Thread-Safe!
    
    public static void main(String[] args) {
        
        // ERROR 1: Bucle creando hilos a lo loco
        for (int i = 0; i < 1000; i++) {
            new Thread(() -> {
                simularDescarga();
                // ERROR 2: Race Condition (ArrayList explota con hilos concurrentes)
                descargas.add("Archivo " + System.currentTimeMillis()); 
            }).start();
        }
        
        // ERROR 3: Sleep mágico "esperando que terminen"
        try { Thread.sleep(2000); } catch (Exception e) {}
        
        System.out.println("Total descargado: " + descargas.size());
    }
    
    public static void simularDescarga() {
        // ...
    }
}
```

### 🚨 Tu Misión
1.  **Refactor (Arquitectura):** Usa `ExecutorService`.
2.  **Refactor (Thread-Safety):** Usa `CopyOnWriteArrayList` (Thread-Safe List) o `Collections.synchronizedList`.
3.  **Refactor (Sincronización):** Usa `.awaitTermination()` del Executor en vez de `Thread.sleep()`.

> *Lección de Auditor: Si ves `ArrayList` siendo modificado por varios hilos... corre.*
