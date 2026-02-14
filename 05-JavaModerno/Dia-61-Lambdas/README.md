# Día 61: Funciones Anónimas (Lambdas) 🎭✨

## 🎯 Objetivo
Dejar de escribir "clases anónimas" gigantes y empezar a escribir código que parece magia.
Entender que **una función ahora puede ser una variable**.

## 📘 Teoría: Menos es Más

### 👴 La Forma Antigua (Java 7)
Si querías pasar una acción como parámetro (ej. "Qué hacer al hacer clic"), tenías que crear un objeto entero.

```java
boton.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Click!");
    }
});
```

### 🚀 La Forma Moderna (Java 8+)
Si la interfaz solo tiene UN método (Functional Interface), Java infiere todo lo demás.
```java
boton.addActionListener(e -> System.out.println("Click!"));
```
*   `e`: El parámetro (Java sabe que es un ActionEvent).
*   `->`: "Haz esto".
*   `...`: El código a ejecutar.

---

## 🕵️‍♂️ Reto del Día: "El Refactorizador"

Una IA generó este código usando el estilo de 2005.
Tu trabajo es modernizarlo.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

public class AuditLambdas {
    public static void main(String[] args) {
        ArrayList<String> nombres = new ArrayList<>();
        nombres.add("Ana");
        nombres.add("Carlos");
        nombres.add("Beto");

        // CÓDIGO ANTIGUO (VERBOSO)
        Collections.sort(nombres, new Comparator<String>() {
            @Override
            public int compare(String s1, String s2) {
                return s1.compareTo(s2);
            }
        });
        
        System.out.println(nombres);
    }
}
```

### 🚨 Tu Misión
1.  Borra toda esa monstruosidad de `new Comparator...`.
2.  Reemplázalo por una **Lambda**.
    ```java
    Collections.sort(nombres, (s1, s2) -> s1.compareTo(s2));
    ```
3.  **Nivel Dios:** Usa una **Referencia a Método** (lo veremos a fondo el Día 66, pero inténtalo).
    ```java
    nombres.sort(String::compareTo);
    ```

> *Lección de Auditor: Si ves `new Interface() { ... }` para una interfaz de un solo método, es código que DEBE ser refactorizado.*
