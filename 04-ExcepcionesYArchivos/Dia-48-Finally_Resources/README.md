# Día 48: Cerrando la Puerta al Salir (Finally & Resources) 🚪🔒

## 🎯 Objetivo
Evitar que tu programa "gaste memoria" dejando archivos abiertos.
Auditar código de IA que olvida el `close()`.

## 📘 Teoría: El Resource Leak
Abrir un archivo, una conexión a BD o un Scanner gasta recursos del sistema operativo.
Si tu programa falla antes de cerrarlo (`close()`), ese recurso se queda "zombie".

### 🛠️ La Solución Antigua: `finally`
```java
Scanner sc = null;
try {
    sc = new Scanner(System.in);
    // ...
} catch (Exception e) {
    // ...
} finally {
    if (sc != null) sc.close(); // Siempre se ejecuta, falle o no.
}
```

### 🛠️ La Solución Moderna: `try-with-resources` (Java 7+)
```java
// Lo que pongas dentro del paréntesis se cierra SOLO al terminar.
try (Scanner sc = new Scanner(System.in)) {
    // ...
} catch (Exception e) {
    // ...
}
```

---

## 🕵️‍♂️ Reto del Día: "El Grifo Abierto"

Una IA generó este código para leer dos líneas de un archivo.
El código funciona, pero si falla al leer la primera línea... **el scanner se queda abierto para siempre.**

```java
import java.util.Scanner;
import java.io.File;

public class AuditResources {
    public static void main(String[] args) {
        // CÓDIGO CON FUGA DE MEMORIA GENERADO POR IA
        try {
            Scanner lector = new Scanner(new File("datos.txt"));
            String linea1 = lector.nextLine();
            
            // Simulemos un fallo aquí
            if (linea1.equals("ERROR")) throw new RuntimeException("¡Boom!");
            
            String linea2 = lector.nextLine();
            System.out.println(linea1 + " - " + linea2);
            
            lector.close(); // <--- Si falla antes, ESTO NUNCA SE EJECUTA.
            
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 🚨 Tu Misión
1.  **Auditoría:** Detecta que el `close()` está en el lugar equivocado (dentro del try, al final).
2.  **Refactorización:**
    *   Reescribe usando `try-with-resources`.
    *   Verás que no necesitas escribir `close()` explícitamente. Java lo hace por ti "mágicamente" incluso si explota.

> *Lección de Auditor: Si ves un `close()` explícito al final de un `try`, es un error en potencia. Exige `try-with-resources`.*
