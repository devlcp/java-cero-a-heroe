# Día 17: Constructores 🏗️

## 🎯 Objetivo
Aprender a inicializar objetos correctamente desde el momento en que nacen, ahorrando líneas de código y evitando objetos "vacíos".

## 📘 Teoría: El Formulario de Nacimiento

### 🧠 ¿El problema de ayer?
Ayer tuviste que hacer esto:
```java
Auto a = new Auto();
a.marca = "Ford"; // Qué pereza escribir esto línea por línea...
a.modelo = "Fiesta";
```
¿Y si se te olvida poner la marca? ¿Un auto sin marca? ¡Imposible!

### 🛠️ La Solución: El Constructor
Es un método especial que **se ejecuta AUTOMÁTICAMENTE** cuando haces `new`.
Sirve para obligar a dar datos iniciales.

**Reglas del Constructor:**
1.  Se llama **IGUAL** que la clase.
2.  **NO** tiene tipo de retorno (ni `void`, ni `int`, nada).

```java
public class Auto {
    String marca;
    int anio;

    // ESTE es el Constructor
    public Auto(String marcaRecibida, int anioRecibido) {
        marca = marcaRecibida;
        anio = anioRecibido;
    }
    
    // Constructor Vacío (Opcional, pero útil)
    public Auto() {
        marca = "Desconocida";
        anio = 2024;
    }
}
```

### 🏃 Usándolo
```java
// Ahora podemos crear el auto en UNA sola línea
Auto miAuto = new Auto("Toyota", 2022); 

// O usar el vacío
Auto autoGenerico = new Auto(); // Marca será "Desconocida"
```

## 💻 Reto del Día
**"El Creador de Personajes RPG"**

Crea una clase `Personaje`.
1.  Debe tener atributos: `nombre`, `nivel` (int) y `clase` (String).
2.  Crea un Constructor que obligue a pasar el `nombre` y la `clase`. El `nivel` debe inicializarse siempre en 1 automáticamente.
3.  En el `main`, crea dos personajes: "Gandalf" (Mago) y "Aragorn" (Guerrero).
4.  Imprime sus datos para verificar que el nivel es 1.

**Salida:**
```text
Personaje creado: Gandalf (Mago) - Nivel 1
Personaje creado: Aragorn (Guerrero) - Nivel 1
```

## 📚 Recursos Extra
*   [Constructores en Java](https://www.w3schools.com/java/java_constructors.asp)
