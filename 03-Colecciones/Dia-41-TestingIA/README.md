# Día 41: El Inspector de Calidad (QA) 👮‍♂️🛑

## 🎯 Objetivo
Aprender a escribir pruebas automáticas (básicas) para romper el código que generó la IA.

## 📘 Teoría: Rompiendo Juguetes

### 🧠 El trabajo no termina cuando "funciona"
La IA dice "Aquí está tu código". Tú dices "¿Ah sí? A ver si resiste esto...".
Escribir Tests es la única forma de dormir tranquilo.

### 🛠️ Tu Primer Test (Sin JUnit todavía)
Vamos a crear una clase `TestTienda.java` que use nuestra implementación de ayer.

```java
public class TestTienda {
    public static void main(String[] args) {
        TiendaContrato tienda = new TiendaImpl(); // Usamos la implementación de la IA
        
        // Test 1: Agregar producto
        tienda.agregarProducto("Manzana", 10);
        if (tienda.consultarStock("Manzana") == 10) {
            System.out.println("✅ Test 1 (Stock Inicial): PASÓ");
        } else {
            System.out.println("❌ Test 1 (Stock Inicial): FALLÓ");
        }
        
        // Test 2: Vender más de lo que hay (Caso Borde)
        boolean ventaExitosa = tienda.vender("Manzana", 20); // Pido 20, hay 10
        if (!ventaExitosa && tienda.consultarStock("Manzana") == 10) {
            System.out.println("✅ Test 2 (Stock Insuficiente): PASÓ");
        } else {
            System.out.println("❌ Test 2 (Stock Insuficiente): FALLÓ - ¡Vendió aire!");
        }
    }
}
```

---

## 🏗️ Reto del Día: "El Test del Caos"

Escribe 3 pruebas más para tu Tienda:
1.  **Stock Negativo:** Intenta agregar -5 productos. ¿La IA lo permite? (Debería fallar o lanzar excepción).
2.  **Producto Fantasma:** Intenta consultar el stock de un producto que no existe. ¿Devuelve 0 o explota con NullPointerException?
3.  **Venta Exacta:** Vende exactamente todo el stock (10 de 10). ¿Queda en 0?

> *Si la IA pasa todas tus pruebas a la primera, felicítala. Si no, **arréglalo tú**.*
