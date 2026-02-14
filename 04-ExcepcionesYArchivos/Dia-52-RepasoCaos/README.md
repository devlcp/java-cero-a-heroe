# Día 52: Repaso de Caos (Chaos Engineering) 🌪️🧪

## 🎯 Objetivo
Auditar un sistema pequeño que tiene **todos** los fallos que hemos visto esta semana.
Tu trabajo es estabilizarlo para que no explote.

## 📘 Teoría: Robustez
Un software robusto no es el que nunca falla. Es el que **cuando falla, se recupera con elegancia**.
*   Si falla la lectura -> Avisa al usuario, no explota.
*   Si el usuario hackea -> Lo bloquea, no le da acceso.
*   Si se pierde la conexión -> Reintenta, no se cuelga.

---

## 🕵️‍♂️ Reto del Día: "El Sistema de Configuración Frágil"

Una IA generó este código para leer una configuración de `config.txt`.
**Tiene 3 vulnerabilidades mortales.**

```java
import java.io.File;
import java.util.Scanner;

public class AuditChaos {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Nombre del archivo de config:");
        String nombre = sc.nextLine();
        
        // VULNERABILIDAD 1: Path Traversal
        File archivo = new File("configs/" + nombre);
        
        // VULNERABILIDAD 2: Resource Leak (Scanner nunca se cierra si falla)
        try {
            Scanner lector = new Scanner(archivo);
            
            while (lector.hasNextLine()) {
                String linea = lector.nextLine();
                // VULNERABILIDAD 3: Catch Genérico Silencioso
                try {
                    int valor = Integer.parseInt(linea.split("=")[1]);
                    System.out.println("Valor configurado: " + valor);
                } catch (Exception e) {
                    // "Si la linea está mal, la ignoro". 
                    // Pero si la linea es "password=123", esto falla y nadie se entera.
                }
            }
            // Falta lector.close() aquí también...
            
        } catch (Exception e) {
            System.out.println("Error al abrir archivo");
        }
    }
}
```

### 🚨 Tu Misión
1.  **Arregla Vuln 1:** Usa `getCanonicalPath()` y verifica que empiece por la carpeta permitida.
2.  **Arregla Vuln 2:** Usa `try-with-resources`. `try (Scanner lector = ...)`
3.  **Arregla Vuln 3:** Usa un catch específico (`NumberFormatException`) e imprime un Warning: "Línea corrupta ignorada: [contenido]".

> *Si logras que este código sea seguro, habrás salvado al servidor de un ataque real.*
