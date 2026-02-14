# Día 77: La Carrera del Desastre (Race Conditions) 🏎️💥

## 🎯 Objetivo
Descubrir el bug más difícil de rastrear en la programación: **La Condición de Carrera**.
Ocurre cuando dos hilos intentan modificar la misma variable al mismo tiempo y se "pisan" el trabajo.

## 📘 Teoría: El Problema del Contador
Imagina `contador = contador + 1`.
En realidad son 3 pasos:
1.  Leer valor (ej. 10).
2.  Sumar 1 (11).
3.  Guardar valor (11).

Si el Hilo A y el Hilo B leen "10" al mismo tiempo...
*   Hilo A suma 1 -> Guarda 11.
*   Hilo B suma 1 -> Guarda 11.
*   Result: 11. (Debería ser 12). ¡Se perdió una suma!

---

## 🕵️‍♂️ Reto del Día: "El Banco Corrupto"

Una IA generó este sistema bancario. Parece funcionar bien... casi siempre.

```java
public class AuditRaceCondition {
    static int saldo = 0;

    public static void main(String[] args) throws InterruptedException {
        // 1000 Hilos sumando 1 peso cada uno
        Thread[] hilos = new Thread[1000];
        
        for (int i = 0; i < 1000; i++) {
            hilos[i] = new Thread(() -> {
                saldo++; // PARECE simple, pero no es atómico.
            });
            hilos[i].start();
        }
        
        // Esperar a que terminen (Join)
        for (Thread t : hilos) t.join();
        
        System.out.println("Saldo Final: " + saldo);
        // ¿Es 1000? ¡Ejecútalo varias veces! Verás 998, 995...
    }
}
```

### 🚨 Tu Misión
1.  Ejecútalo 5 veces. Observa que NUNCA da 1000 exactos (o casi nunca).
2.  Esto es una **Race Condition**.
3.  **Refactor (Mañana veremos la solución real):**
    *   Por hoy, intenta entender POR QUÉ falla mirando el código.

> *Lección de Auditor: Si ves variables estáticas modificadas por múltiples hilos sin protección, es un bug crítico.*
