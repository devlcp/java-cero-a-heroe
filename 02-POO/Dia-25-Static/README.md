# Día 25: Static vs Instancia 📢 vs 📒

## 🎯 Objetivo
Entender qué variables pertenecen a cada objeto individual y qué variables son COMPARTIDAS por todos.

## 📘 Teoría: El Pizarrón Compartido

### 🧠 Instancia (Personal)
Es como tu cuaderno. Si tú escribes algo, solo tú lo ves.
*   `String nombre;`
*   Cada objeto tiene SU propio ejemplar.
*   Si `Juan` cambia su nombre, `Pedro` no se entera.

### 🧠 Static (Global de Clase)
Es el pizarrón de la clase. Hay UNO solo para todo el salón.
*   `static int contador;`
*   Si alguien escribe en el pizarrón, TODOS ven el cambio.
*   No necesitas crear un objeto (`new`) para usarlo. Pertenecen a la Clase (`Molde`).

```java
public class Robot {
    String nombre; // Instancia (Cada robot tiene uno)
    static int totalRobots = 0; // Static (Compartido por TODOS los robots)

    public Robot(String n) {
        this.nombre = n;
        totalRobots++; // Aumentamos la cuenta global
    }
}

// En el main:
Robot r1 = new Robot("R2D2");
Robot r2 = new Robot("C3PO");

System.out.println(r1.nombre); // R2D2
System.out.println(Robot.totalRobots); // 2 (¡Se accede con el nombre de la CLASE!)
```

## 💻 Reto del Día
**"El Contador de Visitas"**

1.  Crea una clase `PaginaWeb`.
2.  Atributo `static int visitasTotales = 0`.
3.  Atributo `String url`.
4.  Crea un constructor que reciba la URL y sume 1 a `visitasTotales`.
5.  Crea un método `static void mostrarContador()` que imprima las visitas.
6.  En el `main`, crea 3 objetos `PaginaWeb` distintos.
7.  Llama a `PaginaWeb.mostrarContador()` y verifica que diga 3.

## 📚 Recursos Extra
*   [Static en Java (W3Schools)](https://www.w3schools.com/java/java_modifiers.asp)
