# Día 9: Parámetros y Retornos 🍞➡️🥪

## 🎯 Objetivo
Hacer que nuestros métodos sean flexibles (que acepten ingredientes) y que nos den respuestas (resultados).

## 📘 Teoría: La Máquina Tostadora

### 🧠 Inputs y Outputs
Ayer vimos métodos que solo "hacían cosas" (`void`). Pero la mayoría de las veces, queremos que procesen información.

Imagina una **Tostadora**:
1.  **Input (Parámetros):** Le metes pan. (Datos que entran).
2.  **Proceso:** Calienta el pan.
3.  **Output (Return):** Te entrega una tostada. (Datos que salen).

Si le metes un Bagel (Input diferente), te saca un Bagel tostado (Output diferente). ¡La máquina es la misma, el resultado cambia según lo que le des!

### 🛠️ Escribiendo la Máquina

```java
public class Tostadora {
    public static void main(String[] args) {
        // Llamamos al método y le damos "Pan Blanco"
        // Guardamos lo que nos devuelve en una variable
        String resultado = tostar("Pan Blanco"); 
        
        System.out.println(resultado); // Imprime: Tostada de Pan Blanco
        
        // Otro ejemplo con números (Suma)
        int total = sumar(5, 10);
        System.out.println("La suma es: " + total);
    }

    // Método con Parámetro y Return
    // 'String' antes del nombre indica qué TIPO de dato va a devolver
    public static String tostar(String tipoDePan) {
        return "Tostada de " + tipoDePan;
    }
    
    // Método con dos parámetros
    public static int sumar(int a, int b) {
        return a + b; // Devuelve la suma
    }
}
```

### ⚠️ Regla de Oro
Si un método dice que devuelve un `int` (ej. `public static int`), **ESTÁS OBLIGADO** a usar la palabra `return` seguida de un número entero. Si no, Java te dará error.

## 💻 Reto del Día
**"El Conversor de Divisas"**

Crea un archivo llamado `Conversor.java`.

**Requisitos:**
1.  Crea un método `dolaresAPesos(double dolares)` que reciba una cantidad de dólares y devuelva el equivalente en tu moneda local (inventa el tipo de cambio, ej. 1 USD = 20 MXN).
2.  Crea un método `pesosADolares(double pesos)` que haga lo contrario.
3.  En el `main`, prueba convertir $50 dólares a pesos y $1000 pesos a dólares e imprime los resultados.

**Ejemplo de código en main:**
```java
double misPesos = dolaresAPesos(50.0);
System.out.println("50 USD son " + misPesos + " Pesos");
```

## 📚 Recursos Extra
*   [Parámetros y Argumentos](https://www.w3schools.com/java/java_methods_param.asp)
