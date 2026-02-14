# Día 21: Polimorfismo 🎭

## 🎯 Objetivo
Hacer que una variable pueda ser muchas cosas a la vez. Es la magia suprema de la POO.

## 📘 Teoría: El Control Remoto Universal

### 🧠 ¿Qué es?
Imagina que tienes un control remoto que dice "Dispositivo".
*   Si apuntas a la TV y pulsas "Encender", la TV se enciende.
*   Si apuntas al Aire Acondicionado y pulsas "Encender", el aire se enciende.
*   ¡El botón es el mismo, pero el resultado cambia según A QUIÉN apuntes!

En Código:
Una variable de tipo `Animal` puede guardar un `Perro` o un `Gato`.
```java
Animal miMascota = new Perro(); // ¡Legal! Porque un Perro ES un Animal.
miMascota.hacerRuido(); // Hace "Guau"

miMascota = new Gato(); // ¡Ahora es un Gato!
miMascota.hacerRuido(); // Hace "Miau"
```

### ⚠️ La Regla
Solo puedes llamar a métodos que existan en la clase PADRE (`Animal`).
Si `Perro` tiene un método `perseguirCola()` y `Animal` no, ¡no podrás usarlo con la variable `miMascota` (aunque sea un perro por dentro)!
*   ¿Por qué? Porque Java solo ve la etiqueta de la caja (`Animal`), no lo que hay dentro.

## 💻 Reto del Día
**"El Zoológico Polimórfico"**

1.  Crea un array de `Animal` con 3 espacios.
2.  En la posición 0, guarda un `Perro`.
3.  En la posición 1, guarda un `Gato`.
4.  En la posición 2, guarda otro `Animal` (o Perro/Gato).
5.  Usa un bucle `for` para recorrer el array y ejecuta `hacerRuido()` de todos.

**Sorpresa:**
Verás que cada uno hace su propio ruido, ¡aunque el código sea exactamente el mismo para todos!

## 📚 Recursos Extra
*   [Polimorfismo (W3Schools)](https://www.w3schools.com/java/java_polymorphism.asp)
