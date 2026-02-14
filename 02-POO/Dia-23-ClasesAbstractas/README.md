# Día 23: Clases Abstractas 👻

## 🎯 Objetivo
Crear moldes que son demasiado genéricos para existir por sí mismos, pero perfectos para que otros los completen.

## 📘 Teoría: El Plano a Medias

### 🧠 ¿Qué es una Clase Abstracta?
Volvamos a los Animales.
Si yo te digo: "Dibújame un Perro", tú dibujas un perro.
Si te digo: "Dibújame un Gato", dibujas un gato.
Pero si te digo: "Dibújame un **Animal**"... ¿Qué dibujas? ¿Tiene pelo? ¿Escamas? ¿Alas?

El concepto "Animal" es abstracto. No existe un ser que sea solo "Animal" y nada más. Existe para agrupar a los demás.

**En Java:**
Una clase abstracta NO se puede instanciar (`new Animal()` estaría PROHIBIDO). Solo sirve para ser PADRE de otras clases reales.

### 📝 Métodos Abstractos
Son métodos que el padre define PERO no implementa. Deja un espacio en blanco y obliga a los hijos a llenarlo.

```java
public abstract class Figura {
    String color;
    
    // Método normal (Heredado tal cual)
    public void setColor(String c) {
        this.color = c;
    }
    
    // Método Abstracto (Sin cuerpo, solo la firma)
    // "Todo hijo DEBE saber calcular su área, pero no sé cómo la calculan ellos"
    public abstract double calcularArea(); 
}

// Clase Hija (Concreta)
public class Circulo extends Figura {
    double radio;
    
    @Override // ¡OBLIGATORIO implementar esto!
    public double calcularArea() {
        return Math.PI * radio * radio;
    }
}
```

## 💻 Reto del Día
**"Figuras Geométricas"**

1.  Crea una clase abstracta `Figura` con un método abstracto `double calcularArea()`.
2.  Crea una clase `Cuadrado` que herede de `Figura`.
    *   Atributo: `lado`.
    *   Implementa `calcularArea()` (lado * lado).
3.  Crea una clase `Triangulo` que herede de `Figura`.
    *   Atributos: `base`, `altura`.
    *   Implementa `calcularArea()` (base * altura / 2).
4.  En el `main`, crea un Cuadrado y un Triángulo y muestra sus áreas.

## 📚 Recursos Extra
*   [Abstracción en Java (W3Schools)](https://www.w3schools.com/java/java_abstract.asp)
