# Día 12: Cazando Errores (Debugging) 🐛🕵️‍♂️

## 🎯 Objetivo
Aprender a leer los mensajes de error de Java y encontrar dónde falló nuestro código sin entrar en pánico.

## 📘 Teoría: Modo Detective

### 🧠 ¿Por qué falla?
Incluso los mejores programadores cometen errores TODO el tiempo. La habilidad no es no cometerlos, es encontrarlos rápido.

### 🔍 Tipos de Errores Comunes
1.  **Error de Compilación (El Gramático):** Java no entiende lo que escribiste. Falta un punto y coma, escribiste mal `System`, etc. El código NO arranca.
2.  **Error de Ejecución (El Accidente):** El código arranca, pero algo explota mientras corre.
    *   Ejemplo clásico: Dividir por cero.
3.  **Error de Lógica (El Fantasma):** El código corre perfecto, no da errores... ¡pero hace lo que quiere!
    *   Querías sumar 2+2 y te dio 5.

### 📜 Leyendo la Escena del Crimen (Stack Trace)
Cuando Java explota, te escupe un texto rojo gigante. ¡No lo ignores! Lee la primera línea y busca "at".
`Exception in thread "main" java.lang.ArithmeticException: / by zero at Main.java:5`

*   **¿Qué pasó?** `ArithmeticException: / by zero` (División por cero).
*   **¿Dónde?** `Main.java:5` (En el archivo Main.java, línea 5).

### 🛠️ La Herramienta más simple: El Print Chismoso
Si no sabes por qué tu lógica falla, pon `System.out.println("Llegué aquí");` o `System.out.println("Variable X vale: " + x);` en varios puntos para ver qué está pasando por dentro.

## 💻 Reto del Día
**"El Código Maldito"**

Crea un archivo `Debug.java` con este código roto. Tu misión es arreglarlo. Hay errores de compilación y de lógica.

```java
public class Debug {
    public static void main(String[] args) {
        int vidas = 3;
        
        // Error 1: Bucle infinito (nunca termina)
        while (vidas > 0) {
            System.out.println("Aún vivo! Vidas: " + vidas);
            // Pista: Falta algo aquí para que vidas baje...
        }
        
        System.out.println("Game Over");
        
        // Error 2: Tipos incompatibles
        String puntaje = 100; // ¿Se puede guardar un número en un String así nomas?
        System.out.println("Puntaje: " + puntaje) // Error 3: Falta algo al final de la linea
    }
}
```

**Salida Esperada (Una vez arreglado):**
```text
Aún vivo! Vidas: 3
Aún vivo! Vidas: 2
Aún vivo! Vidas: 1
Game Over
Puntaje: 100
```

## 📚 Recursos Extra
*   [Errores comunes en Java](https://www.w3schools.com/java/java_try_catch.asp)
