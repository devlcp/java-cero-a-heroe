# Día 60: Proyecto Final - Encriptador Blindado 🛡️🏆

## 🎯 Objetivo
Terminar el Módulo 4. Entregar una herramienta de cifrado digna de confianza.

## 💻 El Código Final (Referencia Segura)

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.Scanner;

public class EncriptadorSeguro {

    public static void main(String[] args) {
        try (Scanner sc = new Scanner(System.in)) {
            System.out.println("Ruta del archivo a encriptar:");
            String inputPath = sc.nextLine();
            
            // 1. Validación de Seguridad (Path Traversal)
            Path ruta = Paths.get(inputPath).toAbsolutePath().normalize();
            if (!ruta.startsWith(Paths.get(System.getProperty("user.dir")))) {
                throw new SecurityException("¡Intento de acceso fuera del directorio permitido!");
            }
            
            if (!Files.exists(ruta)) {
                System.out.println("El archivo no existe.");
                return;
            }

            // 2. Lectura Segura
            String contenido = Files.readString(ruta);
            
            // 3. Procesamiento (Cifrado César +1)
            char[] chars = contenido.toCharArray();
            for (int i = 0; i < chars.length; i++) {
                chars[i] = (char) (chars[i] + 1);
            }
            String encriptado = new String(chars);
            
            // 4. Escritura Segura
            Path salida = Paths.get(inputPath + ".enc");
            if (Files.exists(salida)) {
                System.out.println("Error: El archivo de salida ya existe. No sobreescribiré.");
                return;
            }
            
            Files.writeString(salida, encriptado);
            System.out.println("✅ Encriptado exitoso en: " + salida.getFileName());

        } catch (SecurityException e) {
            System.err.println("🚨 ALERTA DE SEGURIDAD: " + e.getMessage());
        } catch (IOException e) {
            System.err.println("❌ Error de disco: " + e.getMessage());
        } catch (Exception e) {
            System.err.println("❌ Error inesperado: " + e.getMessage());
        }
    }
}
```

## 🎓 Graduación del Módulo 4
¡Felicidades! Has sobrevivido al Caos.
Sabes manejar excepciones, leer archivos sin romper la memoria y proteger tu código de hackers básicos.

**¿Qué sigue?**
En el **Módulo 5**, entraremos en el siglo 21. **Java Moderno (Functional Programming)**.
Adiós a los bucles `for`. Hola a `Streams`, `Lambdas` y código que parece poesía. La IA es MUY buena generando esto, pero a veces escribe código imposible de leer. Tu trabajo será **simplificarlo**.
