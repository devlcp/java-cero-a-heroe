# Día 3: Operadores Básicos ➕➖

## 🎯 Objetivo
Manipular los datos que guardamos en variables: sumar, restar, multiplicar y comparar.

## 📘 Teoría: Las Matemáticas del Código

### 🧠 Manipulando los Datos
Ya tenemos cajas (variables), ahora necesitamos **herramientas** para jugar con lo que hay dentro. Esas herramientas son los **Operadores**.

### 🔢 Operadores Aritméticos (La Calculadora)
Sirven para hacer matemáticas básicas.
*   `+` (Suma): `5 + 3` -> 8
*   `-` (Resta): `10 - 4` -> 6
*   `*` (Multiplicación): `3 * 3` -> 9
*   `/` (División): `10 / 2` -> 5. **¡OJO!** Si divides dos enteros (`5 / 2`), el resultado es `2`, no `2.5`. Java corta los decimales.
*   `%` (Módulo): Es el "lo que sobra" de una división. `10 % 3` -> 1 (Porque 10 dividido 3 da 3 y sobra 1).

### ⚡ Atajos (Para escribir menos)
Los programadores somos perezosos (eficientes).
*   `x++`: "Súmale 1 a x". (Es igual a `x = x + 1`)
*   `x--`: "Réstale 1 a x".
*   `x += 5`: "Súmale 5 a lo que ya tenga x".

### ⚖️ Operadores de Comparación (Los Jueces)
Estos no dan números, responden preguntas con **Verdadero** o **Falso**.
*   `==` ¿Son iguales? (Cuidado, se usan DOS iguales).
*   `!=` ¿Son diferentes?
*   `>` ¿Es mayor que...?
*   `<` ¿Es menor que...?

```java
int a = 10;
int b = 3;
int suma = a + b; // 13
boolean esMayor = a > b; // true (verdadero, porque 10 es mayor que 3)
```

## 💻 Reto del Día
**"La Calculadora de Propinas"**

Crea un archivo llamado `CalculadoraPropinas.java`.

**Requisitos:**
1.  Define una variable para el costo de una cena (double).
2.  Define una variable para el porcentaje de propina que quieres dejar (int, ej. 15).
3.  Calcula el monto de la propina.
4.  Calcula el total a pagar (cena + propina).
5.  Imprime el desglose.

**Pista:**
Recuerda que para el porcentaje debes dividir por 100.0 (con decimal) para que la división sea exacta si usas doubles.

**Ejemplo de Salida:**
```text
Costo de la cena: $50.0
Porcentaje de propina: 15%
Monto de propina: $7.5
TOTAL A PAGAR: $57.5
```

## 📚 Recursos Extra
*   [Operadores en Java](https://www.w3schools.com/java/java_operators.asp)
