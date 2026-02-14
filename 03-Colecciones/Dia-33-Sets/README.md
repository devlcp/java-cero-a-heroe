# Día 33: Sets y El Misterio de los Gemelos 👯‍♂️🔍

## 🎯 Objetivo
Entender que los `Sets` no permiten duplicados, y descubrir por qué la IA (y muchos juniors) fallan al usarlos con objetos propios.

## 📘 Teoría: El Club Exclusivo

### 🧠 List vs Set
*   **List (Lista):** Admite repetidos. Puedes tener ["Ana", "Ana", "Beto"].
*   **Set (Conjunto):** NO admite repetidos. Si intentas meter a "Ana" dos veces, la segunda vez te ignora. ["Ana", "Beto"].

### 🛠️ Código Básico
```java
HashSet<String> invitados = new HashSet<>();
invitados.add("Batman");
invitados.add("Superman");
invitados.add("Batman"); // ¡Rebotado! Ya estaba dentro.

System.out.println(invitados.size()); // 2
```

---

## 🕵️‍♂️ Reto del Día: "El Auditor de Identidad"

Una IA generó este código para filtrar productos repetidos en un carrito de compras.
Pero el usuario se queja de que **sigue habiendo productos repetidos**.

```java
import java.util.HashSet;

class Producto {
    String nombre;
    int precio;
    
    public Producto(String n, int p) {
        this.nombre = n;
        this.precio = p;
    }
}

public class AuditSet {
    public static void main(String[] args) {
        HashSet<Producto> carrito = new HashSet<>();
        
        // Creamos dos manzanas IDÉNTICAS
        Producto p1 = new Producto("Manzana", 10);
        Producto p2 = new Producto("Manzana", 10);
        
        carrito.add(p1);
        carrito.add(p2); // Debería ignorarlo, ¿verdad?
        
        // CÓDIGO SOSPECHOSO: La IA dice que el tamaño será 1.
        System.out.println("Tamaño del carrito: " + carrito.size());
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta el código. ¿El tamaño es 1 o 2? (Spoiler: Es 2. ¡Falló!).
2.  **¿Por qué falló?**
    *   Para Java, `p1` y `p2` son dos objetos distintos en memoria (tienen distinta dirección RAM), aunque tengan los mismos datos.
    *   El `HashSet` usa el método `hashCode()` y `equals()` para saber si son iguales. Si no los defines, usa la dirección de memoria por defecto.
3.  **Arregla el código.**
    *   Ve a la clase `Producto` y añade (o genera con tu IDE/IA) los métodos `equals()` y `hashCode()`.
    *   Vuelve a ejecutar. Ahora sí el tamaño debe ser 1.

> *Lección de Auditor: Si usas Sets o Maps con tus propias clases, SIEMPRE debes implementar `equals` y `hashCode`. La IA suele olvidarlo.*
