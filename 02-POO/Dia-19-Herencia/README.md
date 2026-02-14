# Día 19: Herencia 👨‍👦

## 🎯 Objetivo
Evitar repetir código cuando tienes objetos que SON muy parecidos. Aprender a decir: "Esto es COMO aquello, pero con un extra".

## 📘 Teoría: El Árbol Genealógico

### 🧠 ¿Qué es la Herencia?
Imagina que eres Dios creando animales.
*   Creas un `Animal` genérico: Come, duerme y se mueve.
*   Luego quieres un `Perro`. Un Perro **ES UN** (IS-A) Animal.
    *   No creas al Perro desde cero. Le dices: "Toma todo lo que tiene el Animal, y además aprende a Ladrar".
*   Luego quieres un `Gato`. Un Gato **ES UN** Animal.
    *   Toma todo del Animal, y aprende a Maullar.

### 🧬 La palabra mágica: `extends`

```java
// Clase Padre (Superclase)
public class Animal {
    String nombre;
    
    public void comer() {
        System.out.println("Ñam ñam...");
    }
}

// Clase Hija (Subclase)
// "Perro EXTIENDE (amplía) lo que es un Animal"
public class Perro extends Animal {
    // Ya tiene 'nombre' y 'comer()' GRATIS.
    
    public void ladrar() {
        System.out.println("¡Guau!");
    }
}
```

## 💻 Reto del Día
**"El Reino Animal"**
Crea 3 clases en archivos separados (o en uno solo si sabes cómo, pero mejor separados):

1.  `Animal`: con atributo `nombre` y método `hacerRuido()` que imprima "Ruido genérico...".
2.  `Perro` (Hija de Animal): Su `hacerRuido` debe imprimir "Guau". (Esto se llama Sobreescribir, lo veremos a fondo mañana, pero inténtalo).
3.  `Gato` (Hija de Animal): Su `hacerRuido` debe imprimir "Miau".
4.  En el `main`, crea un Perro y un Gato. Ponles nombre y haz que hagan ruido.

**Salida:**
```text
Firulais hace: Guau
Michi hace: Miau
```

## 📚 Recursos Extra
*   [Herencia en Java (W3Schools)](https://www.w3schools.com/java/java_inheritance.asp)
