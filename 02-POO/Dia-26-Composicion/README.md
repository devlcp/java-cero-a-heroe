# Día 26: Composición (HAS-A) 🧩

## 🎯 Objetivo
Aprender a constuir objetos complejos usando otros objetos como piezas de Lego.

## 📘 Teoría: El Lego Mental

### 🧠 Herencia vs Composición
*   **Herencia (IS-A):** Un "Perro" ES UN "Animal".
*   **Composición (HAS-A):** Un "Auto" TIENE UN "Motor".

Un Auto NO ES un Motor. Un Auto USA un Motor.

```java
public class Motor {
    String tipo; // Diesel, Gasolina, Eléctrico
    
    public void encender() {
        System.out.println("Brrum brrum...");
    }
}

public class Auto {
    String marca;
    Motor miMotor; // <--- ¡Composición! El Auto TIENE UN objeto Motor dentro.
    
    public Auto(String m, String tipoMotor) {
        this.marca = m;
        this.miMotor = new Motor(); // Creamos el motor al crear el auto
        this.miMotor.tipo = tipoMotor;
    }
    
    public void arrancar() {
        System.out.println("Girando llave...");
        miMotor.encender(); // Usamos el objeto interno
    }
}
```

## 💻 Reto del Día
**"La Computadora Gamer"**

1.  Crea una clase `Procesador` (atributo: modelo).
2.  Crea una clase `TarjetaGrafica` (atributo: modelo, memoria).
3.  Crea una clase `Computadora` que TENGA (`HAS-A`):
    *   Un `Procesador`.
    *   Una `TarjetaGrafica`.
4.  En el constructor de `Computadora`, recibe los modelos y crea los componentes internos.
5.  Crea un método `mostrarSpecs()` en `Computadora` que imprima qué componentes tiene dentro.

**Ejemplo de Salida:**
```text
PC Gamer armada con:
- CPU: Intel i9
- GPU: RTX 4090 (24GB)
```

## 📚 Recursos Extra
*   [Composition vs Inheritance](https://www.w3schools.com/java/java_inner_classes.asp) (Las Inner Classes son otra forma, pero conceptualmente es similar).
