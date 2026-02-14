# Día 27: La Palabra Final 🔒🛑

## 🎯 Objetivo
Aprender a crear cosas inmutables (que no cambian). "Lo escrito, escrito está".

## 📘 Teoría: Grabado en Piedra

### 🧠 ¿Qué significa `final`?
Depende de dónde lo pongas:

1.  **En una Variable:** Se convierte en una **CONSTANTE**.
    *   Una vez que le das valor, JAMÁS puede cambiar.
    *   `final double PI = 3.1416;`
    *   `PI = 4;` // ¡ERROR! ❌
    *   Pista: Por convención, las constantes se escriben en MAYÚSCULAS.

2.  **En un Método:** Nadie puede sobreescribirlo (`@Override`).
    *   "Esta es la forma definitiva de hacer esto, hijos míos, no lo toquen".

3.  **En una Clase:** Nadie puede heredar de ella (`extends`).
    *   Es estéril. No puede tener hijos. (Como la clase `String` de Java, nadie puede extenderla).

```java
public class Circulo {
    final double PI = 3.14159;
    double radio;
    
    public double getArea() {
        // PI = 3; // Esto daría error de compilación
        return PI * radio * radio;
    }
}
```

## 💻 Reto del Día
**"El Contrato Inmutable"**

1.  Crea una clase `Contrato`.
2.  Debe tener una constante `final String EMPRESA = "DevLCP Inc."`.
3.  Debe tener un atributo normal `String nombreCliente`.
4.  Intenta (a propósito) cambiar el valor de `EMPRESA` en el constructor o en el `main` y observa el error que te da Java.
5.  Comenta la línea del error para que funcione y muestra los datos.

## 📚 Recursos Extra
*   [Final Keyword (W3Schools)](https://www.w3schools.com/java/java_modifiers.asp)
