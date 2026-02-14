# Día 81: Operaciones Atómicas (AtomicInteger) ⚛️⚡

## 🎯 Objetivo
Sumar números en hilos SIN usar `synchronized`.
Es mucho más rápido porque no bloquea a nadie. Usa instrucciones de CPU de bajo nivel (CAS: Compare-And-Swap).

## 📘 Teoría: ¿Por qué synchronized es lento?
Poner un candado implica que el sistema operativo detenga hilos, los despierte, etc. (Context Switch).
Las variables atómicas (`AtomicInteger`, `AtomicBoolean`) dicen: *"Intenta sumar 1. Si nadie cambió el valor mientras miraba, guárdalo. Si alguien lo cambió, reintenta rápido."*

---

## 🕵️‍♂️ Reto del Día: "El Log de Visitas"

Retomamos el reto del Día 77 (Race Condition).
La solución con `synchronized` (Día 78) es correcta, pero si tienes 1 millón de visitas por segundo, es lenta.

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AuditAtomic {
    // CAMBIO CLAVE: No es int, es AtomicInteger
    static AtomicInteger visitas = new AtomicInteger(0);
    
    public static void main(String[] args) throws InterruptedException {
        // ... crear hilos ...
        // EN LUGAR DE: visitas++
        // USAR:
        visitas.incrementAndGet(); // Esto es Thread-Safe y rapidísimo
        
        // ... join ...
        System.out.println("Visitas: " + visitas.get());
    }
}
```

### 🚨 Tu Misión
1.  Implementa el contador con `AtomicInteger`.
2.  Compara la velocidad (mentalmente) contra `synchronized`.
3.  Úsalo para contadores, flags o acumuladores simples.

> *Lección de Auditor: Para contadores simples, `Atomic` > `Synchronized`.*
