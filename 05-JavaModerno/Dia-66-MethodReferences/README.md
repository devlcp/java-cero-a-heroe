# Día 66: El Arte de la Brevedad (Method References ::) 🤏✨

## 🎯 Objetivo
Escribir código tan limpio que parezca inglés.
Reemplazar Lambdas repetitivas `x -> metodo(x)` por Referencias `Clase::metodo`.

## 📘 Teoría: El Operador `::`
Si tu Lambda **solo hace una cosa** y esa cosa es llamar a un método existente con el mismo argumento... ¡No escribas los argumentos!

*   `s -> System.out.println(s)`  ==>  `System.out::println`
*   `s -> s.toUpperCase()`        ==>  `String::toUpperCase`
*   `() -> new Usuario()`         ==>  `Usuario::new`

---

## 🕵️‍♂️ Reto del Día: "El Limpiador Compulsivo"

Una IA generó este pipeline de Streams. Funciona, pero es VERBOSO.
Usa lambdas explícitas donde podría usar referencias.

```java
import java.util.Arrays;
import java.util.List;

public class AuditMethodRef {
    public static void main(String[] args) {
        List<String> frutas = Arrays.asList("manzana", "pera", "uva");
        
        frutas.stream()
              .map(f -> f.toUpperCase()) // <--- Límpiame
              .sorted((a, b) -> a.compareTo(b)) // <--- Límpiame
              .forEach(f -> System.out.println(f)); // <--- Límpiame
    }
}
```

### 🚨 Tu Misión
1.  Reemplaza `.map` con `String::toUpperCase`.
2.  Reemplaza `.sorted` con `String::compareTo`.
3.  Reemplaza `.forEach` con `System.out::println`.

El resultado debe ser poesía visual.

> *Lección de Auditor: Menos ruido visual = Menos bugs escondidos.*
