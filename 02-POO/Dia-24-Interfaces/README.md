# Día 24: Interfaces 🔌🤝

## 🎯 Objetivo
Definir "superpoderes" o habilidades que cualquier clase puede tener, sin importar de qué familia venga.

## 📘 Teoría: El Contrato Universal

### 🧠 ¿Cuál es la diferencia con una Clase Abstracta?
*   **Herencia (Clase Abstracta):** ERES UN (Un Perro ES UN Animal). Solo puedes tener UN padre.
*   **Interfaz:** TIENES LA HABILIDAD DE. Puedes tener MUCHAS interfaces.

Imagina un videojuego.
*   `Pajaro` extiende de `Animal`.
*   `Avion` extiende de `Vehiculo`.
*   ¡Pero AMBOS pueden `Volar`!
*   `Superman` extiende de `Alien`. ¡Y también puede `Volar`!

Como no pueden heredar de la misma clase (son familias distintas), usamos una **Interfaz** llamada `Volador`.

### 🛠️ Escribiendo el Contrato

```java
// Interfaz: Solo define QUÉ se puede hacer, no CÓMO.
public interface Volador {
    void volar();
    void aterrizar();
}

// Implementación
public class Pajaro extends Animal implements Volador {
    public void volar() {
        System.out.println("Aleteando...");
    }
    public void aterrizar() {
        System.out.println("Posándose en una rama.");
    }
}

public class Avion extends Vehiculo implements Volador {
    public void volar() {
        System.out.println("Encendiendo turbinas...");
    }
    // ...
}
```

## 💻 Reto del Día
**"El Reproductor Multimedia"**

1.  Crea una interfaz `Reproducible` con los métodos `play()`, `pause()` y `stop()`.
2.  Crea una clase `Cancion` (atributos: título, artista) que implemente `Reproducible`.
3.  Crea una clase `Video` (atributos: titulo, duración) que implemente `Reproducible`.
4.  En el `main`, crea una lista (o array) de cosas `Reproducible` y haz que todas se reproduzcan (`play()`).
    *   Nota: ¡Puedes mezclar Canciones y Videos en la misma lista porque ambos son Reproducibles!

## 📚 Recursos Extra
*   [Interfaces en Java](https://www.w3schools.com/java/java_interface.asp)
