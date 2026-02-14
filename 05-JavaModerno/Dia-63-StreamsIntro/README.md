# Día 63: La Tubería de Datos (Streams) 🌊🚿

## 🎯 Objetivo
Cambiar la mentalidad de "Paso a paso" (Imperativo) a "Flujo de datos" (Declarativo).
Un Stream NO almacena datos (no es una Lista). Es una tubería por donde pasan.

## 📘 Teoría: La Tubería Mágica
Tres partes:
1.  **Fuente:** De dónde salen los datos (`lista.stream()`).
2.  **Operaciones Intermedias:** Transformaciones (`.filter()`, `.map()`, `.sorted()`). No hacen nada hasta que alguien pide el resultado (Lazy).
3.  **Operación Terminal:** El final (`.collect()`, `.forEach()`, `.count()`). Activa la tubería.

---

## 🕵️‍♂️ Reto del Día: "El Fontanero de Código"

Una IA generó este código para contar números mayores de 10.
Es código imperativo (viejo). Lo vamos a modernizar.

```java
import java.util.Arrays;
import java.util.List;

public class AuditStreams {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(5, 12, 3, 19, 8, 21);
        
        // ESTILO IMPERATIVO (VIEJO)
        int contador = 0;
        for (Integer n : numeros) {
            if (n > 10) {
                contador++;
            }
        }
        System.out.println("Mayores de 10: " + contador);
    }
}
```

### 🚨 Tu Misión
1.  Borralo todo.
2.  Escribe **UNA SOLA LÍNEA** usando Streams:
    ```java
    long cantidad = numeros.stream()
                           .filter(n -> n > 10)
                           .count();
    ```
3.  Ejecuta y verifica.

> *Lección de Auditor: Si ves un bucle `for` que solo filtra y cuenta, cámbialo por un `stream().filter().count()`. Es más legible y menos propenso a errores.*
