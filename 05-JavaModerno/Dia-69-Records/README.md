# Día 69: El Fin del Boilerplate (Records) 💿📋

## 🎯 Objetivo
Eliminar el 90% del código "basura" (Getters, Setters, Equals, HashCode, ToString) que escribimos para clases que solo guardan datos.
Bienvenido a `record`.

## 📘 Teoría: Clases de Datos Inmutables
Antes (Java 14-):
```java
class Persona {
    private final String nombre;
    public Persona(String n) { this.nombre = n; }
    public String getNombre() { return nombre; }
    // + equals() + hashCode() + toString()... ¡100 líneas!
}
```

Ahora (Java 16+):
```java
record Persona(String nombre, int edad) {}
```
¡Eso es TODO! Java genera todo lo demás por ti.

---

## 🕵️‍♂️ Reto del Día: "El Carnicero de Código"

Una IA generó esta clase `Producto` al estilo antiguo.
Es gigante, fea y difícil de leer.

```java
import java.util.Objects;

public class AuditRecords {
    // CÓDIGO OBESO
    static class Producto {
        private final String nombre;
        private final double precio;

        public Producto(String nombre, double precio) {
            this.nombre = nombre;
            this.precio = precio;
        }

        public String getNombre() { return nombre; }
        public double getPrecio() { return precio; }

        @Override
        public String toString() {
            return "Producto{nombre='" + nombre + "', precio=" + precio + "}";
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Producto producto = (Producto) o;
            return Double.compare(producto.precio, precio) == 0 && Objects.equals(nombre, producto.nombre);
        }

        @Override
        public int hashCode() {
            return Objects.hash(nombre, precio);
        }
    }

    public static void main(String[] args) {
        Producto p = new Producto("Laptop", 1000);
        System.out.println(p);
    }
}
```

### 🚨 Tu Misión
1.  Bórralo todo (menos el main).
2.  Escribe:
    ```java
    record Producto(String nombre, double precio) {}
    ```
3.  Ejecuta. Verás que `toString`, `equals` y todo sigue funcionando.
    *   Ojo: En records no hay `getNombre()`, se usa `nombre()` directamente.

> *Lección de Auditor: Menos código = Menos bugs. Usa Records para DTOs (Data Transfer Objects).*
