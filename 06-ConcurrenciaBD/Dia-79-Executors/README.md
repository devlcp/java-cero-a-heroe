# Día 79: El Jefe de Obra (Executors) 👷‍♂️🏗️

## 🎯 Objetivo
Dejar de crear hilos manualmente (`new Thread()`). Es caro y peligroso (puedes crear 1 millón y tumbar el servidor).
Usar un **Thread Pool** que recicle hilos.

## 📘 Teoría: ExecutorService
En lugar de "Tengo un trabajo -> Contrato un obrero nuevo -> Lo despido al terminar".
Hacemos: "Tengo una cuadrilla de 5 obreros fijos. Les voy pasando tareas".

*   `Executors.newFixedThreadPool(10)`: Máximo 10 hilos a la vez.
*   `.submit()`: Dale trabajo.
*   `.shutdown()`: Cierra el chiringuito cuando termines.

---

## 🕵️‍♂️ Reto del Día: "La Explosión de Hilos"

Una IA creó un servidor web simulado.
Por cada petición, crea un hilo nuevo.
Si llegan 10,000 peticiones de golpe... **¡Boom! OutOfMemoryError.**

```java
public class AuditExecutors {
    public static void main(String[] args) {
        // SIMULACIÓN DE ATAQUE DDOS
        for (int i = 0; i < 10000; i++) {
            
            // CÓDIGO SUICIDA
            new Thread(() -> {
                System.out.println("Atendiendo petición...");
            }).start();
        }
    }
}
```

### 🚨 Tu Misión
1.  Refactoriza usando un `ExecutorService` con solo 10 hilos.
2.  Observa cómo procesa las 10,000 tareas ordenadamente, sin explotar la memoria, reusando los mismos 10 hilos.

```java
ExecutorService executor = Executors.newFixedThreadPool(10);
for (int i=0; i<10000; i++) {
    executor.submit(() -> System.out.println("Atendiendo... " + Thread.currentThread()));
}
executor.shutdown();
```

> *Lección de Auditor: `new Thread()` en un bucle es un bug de rendimiento crítico. Usa Thread Pools.*
