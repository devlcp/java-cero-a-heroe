# Día 28: Diseño del RPG - Batalla ⚔️🛡️

## 🎯 Objetivo
Planificar nuestro segundo gran proyecto: Un simulador de batallas por turnos usando todo lo aprendido de POO (Herencia, Polimorfismo, Abstractas).

## 📘 Teoría: El Casting de Personajes

### 🧠 ¿Qué necesitamos?
En un RPG, hay "cosas que pelean". Héroes y Monstruos. Ambos tienen vida, nombre y pueden atacar.
¿Te suena? ¡Es **Herencia**!

### 📝 El Plan del Arquitecto

1.  **Clase Base (Abstracta): `Personaje`**
    *   **Atributos:** `nombre`, `vida`, `dañoBase`.
    *   **Métodos Concretos:** `estaVivo()`, `recibirDaño(int cantidad)`.
    *   **Método Abstracto:** `atacar(Personaje enemigo)`. (Cada uno ataca diferente).

2.  **Clase Hija: `Heroe` (extends Personaje)**
    *   **Atributos Extra:** `poción` (para curarse).
    *   **Método `atacar`:** Hace daño normal, pero a veces crítico (x2).
    *   **Método Extra:** `curarse()`.

3.  **Clase Hija: `Monstruo` (extends Personaje)**
    *   **Método `atacar`:** Hace daño normal, pero a veces falla (daño 0).

## 💻 Reto del Día
**"El Diagrama de Clases"**

Dibuja en papel (o crea un archivo de texto) qué atributos y métodos tendrá cada clase.
Esta vez NO vamos a programar la lógica todavía. Vamos a definir la estructura.

Crea un archivo `Diseño.md` y escribe:
*   ¿Qué atributos `protected` usaremos en la clase padre?
*   ¿Cómo calcularemos el daño aleatorio? (Pista: `Math.random()`).
