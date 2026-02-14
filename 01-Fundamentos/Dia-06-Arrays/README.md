# Día 6: Arrays (Arreglos) 📦📦📦

## 🎯 Objetivo
Guardar muchas cosas del mismo tipo en una sola variable.

## 📘 Teoría: Coleccionando Cosas

### 🧠 ¿Qué es un Array?
Imagina una **Huevera** o un **Pastillero de Lunes a Domingo**.
*   Es UN solo objeto (la huevera).
*   Pero tiene MUCHOS espacios adentro (para cada huevo).
*   Cada espacio tiene un número (índice) para saber cuál es cuál.

**Regla de Oro:** En programación, ¡siempre empezamos a contar desde CERO!
El primer huevo está en la posición 0, no en la 1.

### 📦 Creando Arrays
Tienes dos formas de llenar la huevera:

1.  **Duro y directo (Valores listos):**
    ```java
    String[] frutas = {"Manzana", "Banana", "Naranja"};
    // Posición 0: Manzana
    // Posición 1: Banana...
    ```
2.  **Reservando espacio (Para llenar luego):**
    ```java
    int[] calificaciones = new int[5]; // Quiero espacio para 5 notas.
    calificaciones[0] = 10; // Guardo un 10 en la primera posición.
    ```

### 🏃 Recorriendo la colección
¿Para qué escribimos variables una por una si podemos usar un bucle?
```java
// frutas.length nos dice cuántos espacios tiene el array (3)
for (int i = 0; i < frutas.length; i++) {
    System.out.println("Fruta #" + i + ": " + frutas[i]);
}
```

## 💻 Reto del Día
**"El Noticiero"**

Crea un archivo llamado `Noticias.java`.

**Requisitos:**
1.  Crea un Array de String con 5 titulares de noticias inventadas.
2.  Usa un bucle para imprimirlas como si fuera la portada de un diario.
3.  **Bonus:**: Al final, imprime cuántas noticias hay en total usando `.length`.

**Salida Esperada:**
```text
=== BREAKING NEWS ===
1. Descubren agua en Marte pero está tibia.
2. Gato se convierte en CEO de empresa tech.
...
Total de noticias hoy: 5
```

## 📚 Recursos Extra
*   [Arrays en Java (W3Schools)](https://www.w3schools.com/java/java_arrays.asp)
