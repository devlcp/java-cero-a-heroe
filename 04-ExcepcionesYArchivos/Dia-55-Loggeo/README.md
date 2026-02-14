# Día 55: Diario de un Capitán (Logging) 📓🚢

## 🎯 Objetivo
Entender por qué `System.out.println` es de aficionados y aprender a auditar IAs que no usan Loggers de verdad.

## 📘 Teoría: ¿Por qué no Println?
1.  **Rendimiento:** Escribir en consola es lento.
2.  **Persistencia:** Lo que sale en consola se pierde si se cierra la ventana.
3.  **Niveles:** No puedes apagar los mensajes de "Debug" y dejar solo los de "Error" fácilmente.

### La Herramienta: `java.util.logging` (O Log4j/SLF4J)
Niveles: `INFO`, `WARNING`, `SEVERE` (Error).

---

## 🕵️‍♂️ Reto del Día: "El Grito en el vacío"

Una IA generó este sistema de pagos. Usa `println` para los errores críticos.
El problema: Cuando el servidor corre en la nube, nadie está mirando la consola.

```java
public class AuditLogging {
    private static final Logger logger = Logger.getLogger("Banco");

    public static void transferir(int cantidad) {
        try {
            if (cantidad > 1000) throw new Exception("Fondos insuficientes");
            // ...
        } catch (Exception e) {
            // CÓDIGO AMATEUR
            System.out.println("Oye, algo salió mal: " + e.getMessage());
            e.printStackTrace(); // Ensucia la consola
        }
    }
}
```

### 🚨 Tu Misión
1.  Importa `java.util.logging.Logger`.
2.  Reemplaza los `System.out` con:
    *   `logger.severe("Error crítico en transferencia: " + e.getMessage());`
    *   `logger.info("Iniciando transferencia...");`
3.  Configura (investiga cómo) para que los logs se guarden en un archivo `.xml` o `.txt` automáticamente.

> *Lección de Auditor: En Producción, nadie te oye gritar (en System.out).*
