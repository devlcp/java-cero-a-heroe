# Día 20: Sobrecarga vs Sobreescritura 👯‍♂️🧬

## 🎯 Objetivo
Entender dos conceptos que suenan igual pero son MUY distintos. Polymorphism starts here.

## 📘 Teoría: Los Gemelos Malvados

### 1. Sobrecarga (Overloading) - "El Mismo Nombre, Distintos Ingredientes"
Pasa en la **MISMA CLASE**.
Es tener dos métodos que se llaman IGUAL pero reciben COSAS DISTINTAS.

*   `sumar(5, 5)` -> Suma enteros.
*   `sumar(5.5, 2.3)` -> Suma decimales.
*   `sumar("Hola ", "Mundo")` -> Pega texto.

La Java Virtual Machine sabe cuál usar viendo los ingredientes (parámetros).

```java
public void atacar() {
    System.out.println("Golpe normal");
}
public void atacar(String arma) {
    System.out.println("Golpe con " + arma);
}
```

### 2. Sobreescritura (Overriding) - "El Remix del Hijo"
Pasa en la **HERENCIA** (Padre e Hijo).
El hijo tiene el MISMO método que el padre, pero decide cambiar cómo funciona.
Se usa la etiqueta `@Override` para avisar que estás cambiando el comportamiento original.

```java
class Padre {
    void cocinar() {
        System.out.println("Cocino carne");
    }
}

class Hijo extends Padre {
    @Override // <--- ¡Importante!
    void cocinar() {
        System.out.println("Soy vegano, cocino tofu");
    }
}
```

## 💻 Reto del Día
**"La Calculadora Científica"**

1.  Crea una clase `Calculadora`.
2.  **Sobra Carga:** Crea 3 métodos `sumar`:
    *   `sumar(int a, int b)`
    *   `sumar(double a, double b)`
    *   `sumar(int a, int b, int c)`
3.  **Sobreescritura:**
    *   Crea una clase `CalculadoraCientifica` que extienda de `Calculadora`.
    *   Sobreescribe `sumar(int a, int b)` para que, además de sumar, imprima "Sumando con ciencia...".

**Prueba todo en el main.**

## 📚 Recursos Extra
*   [Polimorfismo (W3Schools)](https://www.w3schools.com/java/java_polymorphism.asp)
