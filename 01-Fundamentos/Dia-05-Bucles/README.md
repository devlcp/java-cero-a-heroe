# Día 5: Bucles (For, While) 🔁

## 🎯 Objetivo
Repetir acciones sin copiar y pegar código mil veces.

## 📘 Teoría: El Arte de Repetir

### 🧠 ¿Por qué repetir?
Imagina que tienes que lavar 100 platos.
*   **Opción A (Sin Bucles):** Escribes la instrucción "Lavar plato" 100 veces en tu código. (¡Aburrido y largo!).
*   **Opción B (Con Bucles):** Le dices al robot: "Mientras haya platos sucios, lava uno". ¡Una sola instrucción repetida!

### 🔄 El Bucle FOR (El Contador)
Úsalo cuando sepas **EXACTAMENTE cuántas veces** quieres repetir algo. Es como decir: "Haz 10 flexiones".

```java
// Estructura: (Inicio; Condición para seguir; Qué hacer al final de cada vuelta)
for (int i = 0; i < 5; i++) {
    System.out.println("Esta es la vuelta número: " + i);
}
// 1. i empieza en 0.
// 2. ¿Es i menor que 5? Sí. -> Ejecuta el código.
// 3. i++ (i ahora vale 1).
// ... Repite hasta que i llega a 5 (y la condición falla).
```

### 🔁 El Bucle WHILE (El Observador)
Úsalo cuando **NO sepas cuándo terminará**. Es como decir: "Corre MIENTRAS tengas energía". Puede ser 1 minuto o 1 hora.

```java
int energia = 10;
while (energia > 0) { // Verifica PRIMERO
    System.out.println("Corriendo... Energía: " + energia);
    energia--; // ¡IMPORTANTE! Si no cambias la condición, el bucle será INFINITO.
}
```

## 💻 Reto del Día
**"La Tabla de Multiplicar Infinita"**

Crea un archivo llamado `Tablas.java`.

**Requisitos:**
1.  Elige un número base (ej. `int numero = 7;`).
2.  Usa un bucle `for` para imprimir la tabla de multiplicar de ese número del 1 al 10.
3.  **Bonus:** Usa un bucle anidado (un for dentro de otro for) para imprimir las tablas del 1 al 5 completas.

**Salida Esperada (Parte 1):**
```text
Tabla del 7:
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

## 📚 Recursos Extra
*   [Bucles en Java (W3Schools)](https://www.w3schools.com/java/java_for_loop.asp)
