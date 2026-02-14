# Día 16: Clases y Objetos 🍪

## 🎯 Objetivo
Entender el corazón de Java: la Programación Orientada a Objetos (POO). Dejar de escribir código "suelto" y empezar a modelar el mundo real.

## 📘 Teoría: El Molde y La Galleta

### 🧠 ¿Qué es una Clase?
Una **Clase** es un **MOLDE** o un PLANO.
*   El molde NO se come.
*   El molde define la forma (propiedades) y el comportamiento (qué puede hacer).
*   Solo necesitas UN molde para hacer miles de galletas.

### 🧠 ¿Qué es un Objeto?
Un **Objeto** es la **GALLETA** real que sale del molde.
*   Se puede comer (usar).
*   Cada galleta es única (una puede tener chispas de chocolate, otra de nuez), aunque hayan salido del mismo molde.

### 🛠️ En Código

**1. El Molde (Clase):**
```java
// Archivo: Perro.java
public class Perro {
    // Atributos (Lo que TIENE)
    String nombre;
    String raza;
    int edad;

    // Métodos (Lo que HACE)
    public void ladrar() {
        System.out.println(nombre + " dice: ¡Guau!");
    }
}
```

**2. Creando Objetos (Instancias):**
```java
// Archivo: Main.java
public class Main {
    public static void main(String[] args) {
        // Crear (Instanciar) un perro
        // Tipo   NombreVar = new Molde();
        Perro miPerro = new Perro();
        
        // Darle valores (Personalizar la galleta)
        miPerro.nombre = "Firulais";
        miPerro.edad = 5;
        
        // Usarlo
        miPerro.ladrar(); // Salida: Firulais dice: ¡Guau!
        
        // Otro objeto totalmente distinto
        Perro tuPerro = new Perro();
        tuPerro.nombre = "Rex";
        tuPerro.ladrar(); // Salida: Rex dice: ¡Guau!
    }
}
```

## 💻 Reto del Día
**"El Concesionario de Autos"**

1.  Crea una clase `Auto` en su propio archivo (`Auto.java`).
    *   **Atributos:** `marca`, `modelo`, `año`.
    *   **Método:** `mostrarDatos()` que imprima algo como "Toyota Corolla (2020)".
    *   **Método:** `arrancar()` que imprima "Run run...".
2.  Crea una clase `Concesionario` (con el `main`).
    *   Crea 2 objetos `Auto` distintos.
    *   Asigna valores a sus atributos.
    *   Haz que ambos arranquen y muestren sus datos.

## 📚 Recursos Extra
*   [Clases y Objetos (W3Schools)](https://www.w3schools.com/java/java_classes.asp)
