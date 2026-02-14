# Día 51: Escribiendo la Historia (File Writing) 🖊️💾

## 🎯 Objetivo
Aprender a escribir archivos de forma segura y auditar código que borra datos accidentalmente.

## 📘 Teoría: Escribir vs Sobreescribir

### 🧠 ¿Qué pasa si el archivo ya existe?
Por defecto, la mayoría de los métodos de escritura **borran lo que había** y escriben lo nuevo encima.
Si querías *añadir* al final (append), tienes que pedirlo explícitamente.

*   `Files.writeString(path, texto)` -> **Sobreescribe**.
*   `Files.writeString(path, texto, StandardOpenOption.APPEND)` -> **Añade al final**.

---

## 🕵️‍♂️ Reto del Día: "El Borrador Accidental"

Una IA generó este "Log de Errores". Cada vez que falla algo, debería guardarlo en `log.txt`.
**Pero el usuario se queja de que solo ve el ÚLTIMO error, los viejos desaparecen.**

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class AuditWrite {
    public static void loggearError(String error) {
        try {
            Path archivo = Path.of("log.txt");
            
            // CÓDIGO DESTRUCTOR DE DATOS
            Files.writeString(archivo, error + "\n"); // <--- ¡AQUÍ ESTÁ EL FALLO!
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        loggearError("Fallo 1: Red caída");
        loggearError("Fallo 2: Base de datos llena");
        
        // Abre log.txt... ¿está el Fallo 1? ¿O solo el 2?
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta y verifica que el "Fallo 1" se perdió para siempre.
2.  **Soluciona el Bug:**
    *   Añade `StandardOpenOption.CREATE` y `StandardOpenOption.APPEND` al método `writeString`.
    *   (Necesitarás importar `java.nio.file.StandardOpenOption`).

> *Lección de Auditor: Escribir archivos es peligroso. Siempre verifica si la intención era CREAR (nuevo) o AÑADIR (histórico).*
