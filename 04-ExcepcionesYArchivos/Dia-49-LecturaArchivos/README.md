# Día 49: Leyendo el Mundo (File I/O) 📂📖

## 🎯 Objetivo
Aprender a leer archivos de texto.
Comparar la forma "vieja" (Scanner/FileReader) con la forma "moderna" (Files.readAllLines) y auditar cuándo usar cada una.

## 📘 Teoría: Viejo vs Nuevo

### 👴 Estilo Viejo (Java 1.0 - 6)
Usa `File`, `FileReader`, `BufferedReader`. Es verboso, requiere muchos objetos anidados y es propenso a errores.

### 🧒 Estilo Nuevo (NIO - Java 7+)
Usa `Path` y `Files`.
*   `Path ruta = Paths.get("archivo.txt");`
*   `List<String> lineas = Files.readAllLines(ruta);` -> ¡Una sola línea de código!

---

## 🕵️‍♂️ Reto del Día: "El Lector Verboso"

Una IA entrenada con código de 2010 generó esto para leer un archivo pequeño.
**Es doloroso de leer y tiene riesgo de bugs.**

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class AuditFileRead {
    public static void main(String[] args) {
        BufferedReader br = null;
        try {
            br = new BufferedReader(new FileReader("config.txt"));
            StringBuilder sb = new StringBuilder();
            String line = br.readLine();

            while (line != null) {
                sb.append(line);
                sb.append(System.lineSeparator());
                line = br.readLine();
            }
            System.out.println(sb.toString());
            
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (br != null) {
                try {
                    br.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}
```

### 🚨 Tu Misión
Este código de 25 líneas hace algo que **se puede hacer en 3 líneas** hoy en día.
1.  Crea un archivo `config.txt` con cualquier texto.
2.  **Refactoriza (Modernizador):**
    *   Elimina TODA esa basura del `BufferedReader` y el `finally` anidado.
    *   Usa `Files.readString(Path.of("config.txt"))` (Java 11+).
    *   O `Files.readAllLines(...)` si estás en Java 8.

> *Lección de Auditor: Si la IA te da 30 líneas para leer un archivo, te está dando código obsoleto. Pídele "usando java.nio.file".*
