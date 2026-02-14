# Día 11: Manipulando Texto (Strings) ✍️

## 🎯 Objetivo
Aprender a modificar, analizar y comparar texto. Los Strings en Java tienen "superpoderes" (métodos) incorporados.

## 📘 Teoría: Tu Navaja Suiza de Texto

### 🧠 ¿Qué puede hacer un String?
Imagina que cada texto en Java viene con un pequeño editor de texto pegado. Puedes preguntarle cosas o pedirle que se cambie.

Si tienes `String mensaje = "Hola Luna";`

1.  **¿Cuánto mides?** `.length()`
    *   `mensaje.length()` -> 9 (Cuenta los espacios!).
2.  **Gritar / Susurrar:** `.toUpperCase()` y `.toLowerCase()`
    *   `mensaje.toUpperCase()` -> "HOLA LUNA"
3.  **¿Contiene esto?** `.contains("texto")`
    *   `mensaje.contains("Luna")` -> `true`
4.  **Cortar texto:** `.substring(inicio, fin)`
    *   `mensaje.substring(0, 4)` -> "Hola" (Desde el índice 0 hasta antes del 4).
5.  **¿Es igual a...?** `.equals("texto")`
    *   RECUERDA: NUNCA uses `==` para comparar Strings. Siempre `.equals()`.

```java
String password = "Secreto";
if (password.equals("secreto")) { // Falso (la 's' minúscula importa)
    System.out.println("Entraste");
} else {
    System.out.println("Password incorrecto");
}
```

## 💻 Reto del Día
**"El Analizador de Tweets"**

Crea un archivo llamado `Analizador.java`.
Usa `Scanner` para pedir al usuario que escriba un "tweet" (una frase).

**Requisitos:**
1.  Imprime la longitud del tweet. (Si es mayor a 280, di "¡Muy largo!").
2.  Imprime el tweet en MAYÚSCULAS (como si estuviera gritando).
3.  Detecta si menciona la palabra "Java". Si sí, imprime "¡Hablas de cosas interesantes!".
4.  Reemplaza todas las letras 'a' por '@'. (Investiga el método `.replace()`).

**Ejemplo de Salida:**
```text
Escribe tu tweet:
> Me encanta aprender Java hoy
Longitud: 26 caracteres.
Gritando: ME ENCANTA APRENDER JAVA HOY
Mención de Java detectada ✅
Hacktivist: Me enc@nt@ @prender J@v@ hoy
```

## 📚 Recursos Extra
*   [Métodos de String (W3Schools)](https://www.w3schools.com/java/java_ref_string.asp)
