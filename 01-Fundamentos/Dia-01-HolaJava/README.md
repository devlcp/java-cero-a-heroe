# Día 1: ¡Hola Java! 👋

## 🎯 Objetivo
Escribir tu primer programa en Java, entender la estructura básica de una clase y cómo mostrar texto en la consola.

## 📘 Teoría: Tu Primer Pasos

### 🧠 ¿Cómo funciona Java?
Imagina que Java es una **fábrica de robots**.
1.  **El Código (.java):** Son las instrucciones que tú escribes en un papel.
2.  **El Compilador:** Es el traductor que lee tu papel y lo convierte en "idioma robot" (bytecodes).
3.  **La JVM (Máquina Virtual):** Es el robot que ejecuta esas instrucciones en tu pantalla.

### 🏗️ La Estructura de un Programa
En Java, todo vive dentro de algo llamado **Clase**.
*   Piensa en una **Clase** como si fuera el **Plano de una Casa**.
*   Piensa en el método **main** como la **Puerta de Entrada**. Si no hay puerta, ¡no puedes entrar a la casa!

```java
public class HolaMundo { // <--- El Plano de la Casa (El nombre debe coincidir con el archivo)
    
    // Esta es la Puerta Principal. Java SIEMPRE busca esto para empezar.
    public static void main(String[] args) {
        // Aquí adentro van las órdenes que le das al robot.
    }
}
```

### 🗣️ Hablando con la Máquina
Para que el programa nos muestre algo, usamos `System.out.println`.
*   `System`: El sistema de tu compu.
*   `out`: Salida (hacia afuera).
*   `println`: "Print Line" (Imprimir línea).

```java
System.out.println("¡Hola Mundo!"); // Escribe y salta al renglón de abajo
System.out.print("Hola ");         // Escribe y se queda ahí mismo
System.out.print("Mundo");
```

## 💻 Reto del Día
**"La Carta de Presentación"**

Crea un archivo llamado `Presentacion.java`. El programa debe imprimir en la consola tu información básica con un formato bonito (usando caracteres como `*` o `-` para decorar).

**Requisitos:**
1.  Debe mostrar tu **Nombre**.
2.  Debe mostrar tu **País**.
3.  Debe mostrar una **Meta** para estos 90 días.
4.  Usa tanto `System.out.println` como `System.out.print`.

**Ejemplo de Salida Esperada:**
```text
*************************
*   NOMBRE: DevLCP      *
*   PAIS: México        *
*************************
META: Dominar Java en 90 días!
```

## 📚 Recursos Extra
*   [Descargar JDK (Java Development Kit)](https://adoptium.net/) - Si aún no lo tienes.
*   [Hola Mundo en Java (W3Schools)](https://www.w3schools.com/java/java_getstarted.asp)
