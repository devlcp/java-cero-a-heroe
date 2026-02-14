# Día 7: Repaso y Mini-Proyecto Semanal 🏆

## 🎯 Objetivo
¡Felicidades por completar la primera semana! Hoy vamos a unir todo lo aprendido y desbloquear un superpoder: **Leer el teclado**.

## 📘 Teoría: El Superpoder de Escuchar

### 🧠 Rompiendo el Silencio
Hasta ayer, tus programas eran monólogos: la computadora hablaba y tú leías.
Hoy vamos a tener un **diálogo**.

Para que Java te "escuche" teclear, necesitamos una herramienta especial llamada `Scanner`.
Piensa en el `Scanner` como los **oídos del programa**.

### 🛠️ Los 3 Pasos del Scanner

```java
import java.util.Scanner; // 1. IMPORTAR: "Trae la herramienta Scanner del taller de Java"

public class InputEjemplo {
    public static void main(String[] args) {
        // 2. CREAR: "Enciende los oídos conectados al teclado (System.in)"
        Scanner misOidos = new Scanner(System.in); 
        
        System.out.println("¿Cómo te llamas?");
        
        // 3. USAR: "Espera a que escriban algo y dale ENTER"
        String nombre = misOidos.nextLine(); 
        
        System.out.println("Mucho gusto, " + nombre + "!");
    }
}
```

### ⚠️ Ojo al Dato
*   `.nextLine()`: Lee todo el texto hasta que das Enter. (Ideal para nombres, frases).
*   `.nextInt()`: Lee solo un número entero. (Ideal para edades, opciones).

## 💻 El Reto de la Semana: "Adivina el Número" 🔮

Vas a crear un juego interactivo. La computadora pensará un número y tú tendrás que adivinarlo.

**Requisitos:**
1.  Genera un número secreto entre 1 y 100.
    *   Truco: `int secreto = (int)(Math.random() * 100) + 1;`
2.  Usa un bucle `while` para pedir intentos al usuario hasta que adivine.
3.  Usa `Scanner` para leer el número del usuario.
4.  Usa `if/else` para dar pistas:
    *   Si el número ingresado es menor al secreto -> "Es mayor! ⬆️"
    *   Si es mayor -> "Es menor! ⬇️"
    *   Si es igual -> "¡Ganaste! 🎉" (y rompe el bucle).
5.  Cuenta cuántos intentos le tomó al usuario.

**Ejemplo de Partida:**
```text
¡Bienvenido a Adivina el Número!
Estoy pensando en un número del 1 al 100...
> 50
Es mayor! ⬆️
> 75
Es menor! ⬇️
> 60
¡Ganaste! Lo lograste en 3 intentos.
```

## 📚 Recursos Extra
*   [Clase Scanner (W3Schools)](https://www.w3schools.com/java/java_user_input.asp)
*   [Math.random()](https://www.w3schools.com/java/java_math.asp)
