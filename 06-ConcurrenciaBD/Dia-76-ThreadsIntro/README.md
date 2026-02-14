# Día 76: Multiplicando Manos (Threads) 🐙🧵

## 🎯 Objetivo
Entender que tu programa puede hacer varias cosas A LA VEZ.
Dejar de pensar en "línea 1, luego línea 2". Ahora es "Hilo A en línea 1, Hilo B en línea 50".

## 📘 Teoría: El Chef y sus Ayudantes
*   **Main Thread:** El Chef principal (tu `public static void main`).
*   **Worker Threads:** Ayudantes que cortan cebolla mientras el chef cocina la carne.

### ¿Cómo crear un Hilo?
```java
// Forma moderna (Lambda + Runnable)
Thread hilo = new Thread(() -> {
    System.out.println("Soy un ayudante trabajando en segundo plano");
});
hilo.start(); // ¡IMPORTANTE! start(), no run()
```

---

## 🕵️‍♂️ Reto del Día: "El Programa Congelado"

Una IA generó una aplicación con interfaz gráfica (simulada) que descarga un archivo grande.
El problema: Cuando descarga, **la aplicación se congela y no responde**.

```java
public class AuditThreads {
    public static void main(String[] args) {
        System.out.println("APP INICIADA");
        
        // CÓDIGO BLOQUEANTE
        descargarArchivoGrande(); // Tarda 5 segundos
        
        System.out.println("APP LISTA PARA USAR"); // Esto no sale hasta que termina la descarga
    }
    
    public static void descargarArchivoGrande() {
        try {
            System.out.println("Descargando...");
            Thread.sleep(5000); // Simula trabajo pesado
            System.out.println("¡Descarga terminada!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta y nota cómo "APP LISTA PARA USAR" tarda 5 segundos en salir.
2.  **Refactoriza:**
    *   Envuelve la llamada a `descargarArchivoGrande()` en un nuevo `Thread`.
    *   Usa `.start()`.
3.  Verifica que "APP LISTA PARA USAR" sale **inmediatamente**, mientras la descarga sigue en el fondo.

> *Lección de Auditor: Si una tarea tarda más de 100ms, NO debe estar en el Hilo Principal (UI Thread).*
