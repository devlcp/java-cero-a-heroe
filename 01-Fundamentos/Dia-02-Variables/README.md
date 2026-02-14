# Día 2: Variables y Tipos de Datos 📦

## 🎯 Objetivo
Aprender a guardar información en la memoria de la computadora usando variables y conocer los tipos de datos básicos.

## 📘 Teoría: Las Cajas de la Memoria

### 🧠 ¿Qué es una Variable?
Imagina que la memoria de tu computadora es un **almacén gigante** lleno de estanterías vacías.
Una **Variable** es simplemente una **Caja** etiquetada que pones en ese estante para guardar algo.

Pero hay una regla estricta en este almacén: **La forma de la caja depende de lo que quieras guardar**. No puedes guardar un elefante en una caja de zapatos.

### 📦 Los Tipos de Cajas (Tipos de Datos)
En Java, debes decirle al almacén qué tipo de caja necesitas:

1.  **`int` (Enteros):** Son cajas para números sin decimales.
    *   *Ejemplo:* Edad, número de vidas, año.
2.  **`double` (Decimales):** Son cajas más grandes para números con punto decimal.
    *   *Ejemplo:* Precio, estatura, promedio.
3.  **`boolean` (Interruptores):** Cajas diminutas que solo guardan dos cosas: VERDADERO (`true`) o FALSO (`false`).
    *   *Ejemplo:* ¿Es admin?, ¿Está vivo?, ¿Tiene luz?
4.  **`char` (Caracteres):** Cajas para UN solo símbolo. Se usan comillas simples `' '`.
    *   *Ejemplo:* 'A', '@', '5'.
5.  **`String` (Texto):** ¡Ojo! Esta no es una caja simple, es una cadena de caracteres. Sirve para palabras o frases. Se usan comillas dobles `" "`.

```java
public class Variables {
    public static void main(String[] args) {
        // Declaramos las cajas (Crear la variable) y guardamos algo (Inicializar)
        int edad = 25;                  // Caja 'int' con el valor 25
        double precio = 19.99;          // Caja 'double'
        boolean esJavaDivertido = true; // Caja 'boolean'
        char inicial = 'D';             // Caja 'char'
        String nombre = "DevLCP";       // Caja 'String' (Objeto especial)
        
        // El signo '+' aquí sirve para PEGAR texto (Concatenar)
        System.out.println("Me llamo " + nombre + " y tengo " + edad + " años.");
    }
}
```

## 💻 Reto del Día
**"La Ficha de Personaje RPG"**

Crea un archivo llamado `FichaPersonaje.java`. Define variables para almacenar los datos de un héroe de videojuego y muéstralos en pantalla.

**Requisitos:**
1.  Nombre (String).
2.  Nivel (int).
3.  Experiencia (double).
4.  ¿Tiene Magia? (boolean).
5.  Clase (char) -> 'G' para Guerrero, 'M' para Mago, etc.
6.  Imprime todo con un formato claro.

**Ejemplo de Salida:**
```text
=== FICHA DE HÉROE ===
Nombre: Aragorn
Nivel: 10
Experiencia: 5400.5
Tiene Magia: false
Clase: G
```

## 📚 Recursos Extra
*   [Tipos de Datos en Java (W3Schools)](https://www.w3schools.com/java/java_data_types.asp)
