# Día 62: Las 4 Fantásticas (Interfaces Funcionales) 🦸‍♀️⚡

## 🎯 Objetivo
Entender los "tipos de datos" de las funciones.
Si una variable puede guardar una función... ¿De qué tipo es esa variable?

## 📘 Teoría: El Kit de Herramientas
Java ya trae las interfaces listas en `java.util.function`. Las 4 más importantes:

1.  **Predicate<T>:** Recibe algo -> Devuelve `boolean` (Si/No).
    *   Uso: Filtros (`x -> x > 10`).
2.  **Consumer<T>:** Recibe algo -> No devuelve nada (void).
    *   Uso: Imprimir, Guardar en BD (`x -> System.out.println(x)`).
3.  **Function<T, R>:** Recibe T -> Devuelve R (Transformación).
    *   Uso: Convertir (`str -> str.length()`).
4.  **Supplier<T>:** No recibe nada -> Devuelve T.
    *   Uso: Generar valores (`() -> Math.random()`).

---

## 🕵️‍♂️ Reto del Día: "El Identificador de Funciones"

Una IA generó este código pero **confundió los tipos**.
Está tratando de guardar un filtro en una variable diseñada para transformar.

```java
import java.util.function.*;

public class AuditInterfaces {
    public static void main(String[] args) {
        
        // CÓDIGO INCORRECTO:
        // La IA dice: "Esto es una funcion que dice si es par".
        // Pero usó 'Function' en lugar de 'Predicate'.
        Function<Integer, Boolean> esPar = num -> num % 2 == 0;
        
        if (esPar.apply(4)) { // .apply() funciona, pero es conceptualmente raro para if
            System.out.println("Es par");
        }
    }
}
```

### 🚨 Tu Misión
1.  Cambia `Function<Integer, Boolean>` por `Predicate<Integer>`.
2.  Ahora `esPar.apply(4)` dará error. Los predicados usan `.test(4)`.
3.  Crea un `Consumer<String>` que imprima un mensaje en mayúsculas.
    *   `Consumer<String> gritar = s -> ???;`
    *   `gritar.accept("hola");`

> *Lección de Auditor: Usar el tipo correcto hace el código legible. Un `Predicate` grita "Soy una condición". Una `Function` grita "Soy una transformación".*
