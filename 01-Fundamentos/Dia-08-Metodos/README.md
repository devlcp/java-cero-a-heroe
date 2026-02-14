# Día 8: Métodos (Funciones) 🔮

## 🎯 Objetivo
Dejar de copiar y pegar código. Aprender a crear "hechizos" (bloques de código) que puedes invocar cuando quieras.

## 📘 Teoría: El Libro de Hechizos

### 🧠 ¿Qué es un Método?
Imagina que eres un mago.
*   Escribir código repetido es como recitar un conjuro largo cada vez que quieres encender una vela.
*   **Crear un Método** es anotar ese conjuro en tu libro y ponerle un nombre corto: `encenderVela()`.
*   Ahora, cada vez que digas `encenderVela()`, ¡la magia ocurre sola!

También puedes verlo como una **Receta de Cocina**: Tienes la receta de "Hacer Panqueques". No explicas cómo batir los huevos cada vez que alguien te pide panqueques; solo sigues la instrucción "Hacer Panqueques".

### 🛠️ Tu Primer Método (Void)
`void` significa "Vacío". Son métodos que **HACEN** algo, pero no te devuelven ningún dato (no te dan una respuesta numérica, solo actúan).

```java
public class Mago {
    public static void main(String[] args) {
        // Invocando el hechizo
        lanzarFuego();
        lanzarFuego(); // ¡Puedo usarlo cuantas veces quiera!
    }

    // Aquí definimos el hechizo (fuera del main, pero dentro de la clase)
    public static void lanzarFuego() {
        System.out.println("🔥 ¡Bola de Fuego! 🔥");
        System.out.println("El enemigo se quema.");
    }
}
```

## 💻 Reto del Día
**"El Asistente Personal"**

Crea un archivo llamado `Asistente.java`.
Vas a crear 3 métodos diferentes para organizar tu día.

**Requisitos:**
1.  Método `saludar()`: Imprime "Hola, soy tu asistente virtual JARVIS-2".
2.  Método `listarTareas()`: Imprime una lista de 3 cosas que debes hacer hoy.
3.  Método `despedirse()`: Imprime "Apagando sistema... ¡Buen día!".
4.  En el `main`, llama a los métodos en orden lógico.

**Salida Esperada:**
```text
Hola, soy tu asistente virtual JARVIS-2
---------------------------------------
Tus tareas de hoy:
1. Aprender Java
2. Hacer ejercicio
3. Beber agua
---------------------------------------
Apagando sistema... ¡Buen día!
```

## 📚 Recursos Extra
*   [Métodos en Java (W3Schools)](https://www.w3schools.com/java/java_methods.asp)
