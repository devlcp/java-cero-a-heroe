# Día 54: Manipulando el Mundo (NIO Avanzado) 🌍🛠️

## 🎯 Objetivo
Hacer cosas que la clase `File` antigua sueña con hacer: Mover archivos atómicamente, recorrer carpetas recursivamente y leer archivos Gigantes sin explotar la RAM.

## 📘 Teoría: Streams de Archivos
Si lees un archivo de 10GB con `readAllLines()`, tu programa explota (Java intenta meter 10GB en memoria).
La solución: **Streams** (`Files.lines()`). Lee línea por línea, procesa y descarta.

---

## 🕵️‍♂️ Reto del Día: "El Devorador de RAM"

Una IA hizo esto para buscar la palabra "ERROR" en un log de 5GB.
**El servidor se cae por `OutOfMemoryError`.**

```java
import java.nio.file.*;
import java.util.List;

public class AuditNIO {
    public static void main(String[] args) {
        try {
            Path ruta = Path.of("server.log");
            
            // CÓDIGO SUICIDA: Carga TODO a RAM
            List<String> todasLasLineas = Files.readAllLines(ruta); 
            
            for (String linea : todasLasLineas) {
                if (linea.contains("ERROR")) {
                    System.out.println(linea);
                }
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### 🚨 Tu Misión
1.  **Refactoriza:** Usa `Files.lines(ruta)`. Esto devuelve un `Stream<String>`.
2.  Usa `.filter(...)` y `.forEach(...)`.
3.  ¡No olvides el `try-with-resources`! Los Streams de archivos también hay que cerrarlos.

```java
try (Stream<String> stream = Files.lines(ruta)) {
    stream.filter(l -> l.contains("ERROR"))
          .forEach(System.out::println);
}
```

> *Lección de Auditor: `readAllLines` está prohibido para archivos que no controlas (podrían ser enormes).*
