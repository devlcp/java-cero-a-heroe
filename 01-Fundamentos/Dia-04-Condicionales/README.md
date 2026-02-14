# Día 4: Estructuras de Control (If, Else, Switch) 🚦

## 🎯 Objetivo
Hacer que tu programa tome decisiones. "Si pasa X, haz Y. Si no, haz Z".

## 📘 Teoría: Tomando Decisiones

### 🧠 El Cerebro del Programa
Hasta ahora, tu código era una línea recta: hacía el paso 1, luego el 2, luego el 3...
Pero la vida real tiene **caminos**. "Si llueve, llevo paraguas. Si no, llevo gafas de sol."

### 🚦 If / Else (La Bifurcación)
Es como llegar a un cruce. El programa evalúa una pregunta (Condición).
*   **IF (Sí...)**: Si la pregunta es VERDADERA, entra por este camino.
*   **ELSE IF (Si no, pero...)**: Si la primera falló, prueba esta otra pregunta.
*   **ELSE (Si no...)**: Si nada de lo anterior se cumplió, haz esto por defecto.

```java
int vida = 50;

if (vida <= 0) {
    System.out.println("Has muerto! 💀"); // Solo entra aquí si vida es 0 o menos
} else if (vida < 50) {
    System.out.println("Estás herido! 🤕"); // Entra si vida es entre 1 y 49
} else {
    System.out.println("Estás sano! 😊"); // Si es 50 o más
}
```

### 🎛️ Switch (El Menú de Opciones)
Imagina una máquina expendedora. Si pulsas '1' te da agua, si pulsas '2' te da refresco. No preguntas "¿Es mayor que...?" sino que buscas un valor exacto.

```java
int opcion = 2;
switch (opcion) {
    case 1: System.out.println("Elegiste Agua"); break; // 'break' rompe y sale
    case 2: System.out.println("Elegiste Refresco"); break;
    default: System.out.println("Opción inválida"); // Como el 'else' final
}
```

## 💻 Reto del Día
**"El Sombrero Seleccionador / Login Simulator"**

Crea un archivo llamado `Login.java`.

**Requisitos:**
1.  Define dos variables constantes: `USUARIO_CORRECTO = "admin"` y `CLAVE_CORRECTA = "1234"`.
2.  Define dos variables simulando lo que ingresa el usuario: `usuarioIngresado` y `claveIngresada`.
3.  Usa `if` y `else` para verificar:
    *   Si usuario y clave coinciden -> Imprime "Acceso Concedido ✅".
    *   Si el usuario es correcto pero la clave no -> Imprime "Clave incorrecta ❌".
    *   Si el usuario no existe -> Imprime "Usuario no encontrado 🔍".

**Pista:**
Para comparar Strings en Java NO uses `==`. Usa `.equals()`.
Ejemplo: `if (usuario.equals("admin"))`.

## 📚 Recursos Extra
*   [Condicionales en Java (W3Schools)](https://www.w3schools.com/java/java_conditions.asp)
