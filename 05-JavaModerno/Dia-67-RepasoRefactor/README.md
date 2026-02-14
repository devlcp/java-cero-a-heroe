# Día 67: El Gran Refactor (Repaso Semana 9) 🛠️🔄

## 🎯 Objetivo
Tomar un código "Legacy" (escrito como en 2005) y transformarlo en una obra de arte moderna (2025) usando Streams, Lambdas y Optional.

## 📘 Teoría: De Imperativo a Declarativo
*   **Imperativo:** "Crea lista vacía. Recorre. Si es par. Añade. Si no. Sigue. Ordena." (Micro-management).
*   **Declarativo:** "Dame los pares, ordenados." (Intención).

---

## 🕵️‍♂️ Reto del Día: "El Código Espagueti"

Una IA generó este reporte de ventas.
Requisitos:
1.  Filtrar ventas mayores a $100.
2.  Aplicar descuento del 10%.
3.  Obtener los correos de los clientes.
4.  Ordenarlos alfabéticamente.
5.  Imprimirlos.

**El código actual es un dolor de muelas:**

```java
import java.util.*;

class Venta {
    double monto;
    String clienteEmail;
    // Constructor...
}

public class AuditRefactor {
    public static void main(String[] args) {
        List<Venta> ventas = Arrays.asList(
            new Venta(50, "a@test.com"), 
            new Venta(150, "c@test.com"), 
            new Venta(200, "b@test.com")
        );
        
        // CÓDIGO A REFACTORIZAR --------------------------
        List<String> correos = new ArrayList<>();
        for (Venta v : ventas) {
            if (v.monto > 100) {
                double descuento = v.monto * 0.9; // (No se usa, solo lógica basura)
                correos.add(v.clienteEmail);
            }
        }
        
        Collections.sort(correos, new Comparator<String>() {
            public int compare(String s1, String s2) {
                return s1.compareTo(s2);
            }
        });
        
        for (String c : correos) {
            System.out.println("Enviar a: " + c);
        }
        // ------------------------------------------------
    }
}
```

### 🚨 Tu Misión
Conviértelo en **UNA SOLA SENTENCIA**:

```java
ventas.stream()
      .filter(...)
      .map(...)
      .sorted()
      .forEach(...);
```

> *Lección de Auditor: Si logras leer el código como si fuera una frase en inglés, has triunfado.*
