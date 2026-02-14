# Día 75: Proyecto Final - Analizador Moderno 🏆🎨

## 🎯 Objetivo
Terminar el Módulo 5. Tu código debe ser tan limpio y moderno que un programador de Java 1.4 pensaría que es otro lenguaje.

## 💻 El Código Final (Referencia Moderna)

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.*;
import java.util.stream.Collectors;
import java.util.stream.Stream;

// 1. Record (Adiós POJO verboso)
record Pelicula(String titulo, int anio, String genero, double rating) {}

public class AnalizadorModerno {

    public static void main(String[] args) throws IOException {
        Path ruta = Path.of("peliculas.csv");
        
        // 2. Try-with-resources + Files.lines (NIO Safe)
        try (Stream<String> lineas = Files.lines(ruta)) {
            
            List<Pelicula> peliculas = lineas
                .skip(1) // Saltar cabecera CSV
                .map(AnalizadorModerno::parsear) // 3. Method Reference
                .toList(); // Java 16+ (Adiós Collectors.toList())

            // 4. GroupingBy (SQL Style)
            var porGenero = peliculas.stream() // 5. Var
                .collect(Collectors.groupingBy(Pelicula::genero, Collectors.counting()));
            
            System.out.println("Peliculas por género: " + porGenero);

            // 6. Max + Optional
            peliculas.stream()
                .max(Comparator.comparingDouble(Pelicula::rating))
                .ifPresent(p -> System.out.println("Mejor peli: " + p));
                
        }
    }

    private static Pelicula parsear(String linea) {
        var partes = linea.split(",");
        return new Pelicula(partes[0], Integer.parseInt(partes[1]), partes[2], Double.parseDouble(partes[3]));
    }
}
```

## 🎓 Graduación del Módulo 5
¡Felicidades! Has entrado en la era moderna.
Sabes leer y escribir código conciso, seguro y declarativo.

**¿Qué sigue?**
En el **Módulo 6 (El Final)**, conectaremos todo esto al mundo real: **Bases de Datos (SQL)** y **Concurrencia (Threads)**.
La IA suele generar consultas SQL inseguras (Inyección SQL). Tu trabajo será detenerla antes de que borre la base de datos de producción.
