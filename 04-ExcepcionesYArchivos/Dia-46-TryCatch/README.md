# Día 46: Atrapando el Caos (Try-Catch) 🎣💥

## 🎯 Objetivo
Entender que los programas de verdad FALLAN (red caída, disco lleno, usuario torpe).
Tu misión es auditar código de IA que "esconde la basura debajo de la alfombra".

## 📘 Teoría: El Paracaídas
Cuando Java encuentra un error grave (`Exception`), detiene todo y explota.
*   **try:** "Intenta hacer esto peligroso..."
*   **catch:** "Si explota con ESTE error específico, haz esto para salvarnos."

### ☠️ El Pecado Capital: `catch (Exception e) {}`
Nunca, JAMÁS hagas esto.
Si atrapas `Exception` (la madre de todas), atrapas errores de memoria, de lógica, de todo... y si el bloque está vacío `{ }`, el programa falla en silencio y nadie sabe por qué. Ocultar el error es peor que el error.

---

## 🕵️‍♂️ Reto del Día: "El Silenciador"

Una IA generó una calculadora divididora.
El usuario se queja de que "a veces no hace nada", pero no sale ningún error.

```java
import java.util.Scanner;

public class AuditTryCatch {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Dame dos números para dividir:");
        
        // CÓDIGO CRIMINAL GENERADO POR IA ----------------
        try {
            String input1 = scanner.next();
            String input2 = scanner.next();
            
            int num1 = Integer.parseInt(input1);
            int num2 = Integer.parseInt(input2);
            
            System.out.println("Resultado: " + (num1 / num2));
            
        } catch (Exception e) {
            // "Así no falla nunca", pensó la IA.
        }
        // ------------------------------------------------
        
        System.out.println("Fin del programa.");
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta y mete letras en vez de números. ¿Qué pasa? (Nada).
2.  Ejecuta y divide por cero. ¿Qué pasa? (Nada).
3.  **Arrédlalo (Auditor Senior):**
    *   Elimina el `catch (Exception e)`.
    *   Pon un `catch (NumberFormatException e)` que diga "¡Eso no es un número!".
    *   Pon un `catch (ArithmeticException e)` que diga "¡No puedes dividir por cero!".
    *   Deja que exploten otros errores si los hay.

> *Lección de Auditor: Un try-catch vacío es motivo de despedida (o de reprobar el PR).*
