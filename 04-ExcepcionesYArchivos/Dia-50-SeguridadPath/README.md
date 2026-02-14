# Día 50: El Tesoro Prohibido (Seguridad Path Traversal) 🛑🗝️

## 🎯 Objetivo
Hacer de "Hacker Ético".
Entender cómo un usuario malicioso puede robar tus contraseñas si no validas lo que escribe en "nombre del archivo".

## 📘 Teoría: Path Traversal Attack
Si tu programa pregunta: *"¿Qué archivo quieres leer?"*
Y el usuario responde: `../../../../etc/passwd`
Tu programa podría salirte de tu carpeta segura y leer archivos del sistema operativo. ¡Gravísimo!

### ☠️ El Código Inseguro
```java
String nombre = scanner.nextLine(); // Usuario pone "../secreto.txt"
File f = new File("mis_archivos/" + nombre);
Files.readString(f.toPath()); // Lee el secreto fuera de la carpeta
```

---

## 🕵️‍♂️ Reto del Día: "El Hacker Prisionero"

Una IA creó este lector de notas. Solo debería dejarte leer notas en la carpeta `notas/`.
**Pero tiene una vulnerabilidad crítica.**

1.  Crea una carpeta `notas/` y pon un archivo `hola.txt`.
2.  Crea un archivo `SECRETO.TXT` **fuera** de esa carpeta (en la raíz del proyecto).

```java
import java.io.File;
import java.util.Scanner;
import java.nio.file.Files;

public class AuditSecurity {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("¿Qué nota quieres leer? (ej: hola.txt):");
        String input = sc.nextLine();
        
        // CÓDIGO INSEGURO
        File archivo = new File("notas/" + input);
        
        try {
            if (archivo.exists()) {
                System.out.println("Contenido:");
                System.out.println(Files.readString(archivo.toPath()));
            } else {
                System.out.println("No existe.");
            }
        } catch (Exception e) {
            System.out.println("Error: " + e);
        }
    }
}
```

### 🚨 Tu Misión
1.  **Ejecuta el ataque:** Cuando te pida el nombre, escribe `../SECRETO.TXT`.
    *   Si imprime el secreto, **has hackeado el sistema**.
2.  **Arregla el código (Hacker Ético):**
    *   Investiga cómo usar `archivo.getCanonicalPath()` para ver la ruta real sin `..`.
    *   Verifica que la ruta canónica **empiece con** la carpeta `notas/`.
    *   Si no empieza con ella, lanza una `SecurityException`.

> *Lección de Auditor: Nunca confíes en un `String` que venga del usuario si vas a tocar el sistema de archivos.*
