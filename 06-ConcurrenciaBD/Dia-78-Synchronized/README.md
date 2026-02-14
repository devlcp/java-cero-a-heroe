# Día 78: El Candado (Synchronized) 🔒💪

## 🎯 Objetivo
Evitar que los hilos se peleen.
Entender que si un hilo entra al baño (zona crítica), debe cerrar la puerta para que nadie más entre hasta que termine.

## 📘 Teoría: `synchronized`
Java nos da una palabra mágica.
Si pones `synchronized` en un método:
1.  Hilo A intenta entrar.
2.  ¿Hay alguien dentro? No. Entra y cierra el candado.
3.  Hilo B intenta entrar.
4.  ¿Hay alguien dentro? Sí. Hilo B espera en la puerta (Blocked).
5.  Hilo A sale. Abre el candado.
6.  Hilo B entra.

---

## 🕵️‍♂️ Reto del Día: "El Carnicero Arreglado"

Toma el código roto de ayer (Day 77).
La IA intentó arreglarlo, pero puso el candado en el lugar incorrecto.

```java
public class AuditSync {
    static int saldo = 0;
    
    // CÓDIGO INEFICIENTE
    public static void incrementar() {
        // La IA puso synchronized AQUÍ dentro...
        synchronized (AuditSync.class) { 
            saldo++; 
        }
    }
}
```

### 🚨 Tu Misión
1.  Modifica el método `incrementar` para que sea:
    `public static synchronized void incrementar() { saldo++; }`
2.  Ejecuta con 1000 hilos.
3.  ¡Ahora sí da 1000 exactos siempre!

> *Lección de Auditor: Sin `synchronized` (o `AtomicInteger`), cualquier contador compartido está roto.*
