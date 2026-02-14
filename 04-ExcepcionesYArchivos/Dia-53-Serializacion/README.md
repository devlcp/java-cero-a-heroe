# Día 53: Congelando Objetos (Serialización) 🧊📦

## 🎯 Objetivo
Entender cómo guardar un objeto entero en un archivo (`.ser`) y auditar el error clásico de "versión incompatible".

## 📘 Teoría: Teletransportación de Objetos
Serializar es convertir un objeto en memoria (RAM) a una secuencia de bytes (Disco/Red).
Deserializar es lo contrario.

Requisitos:
1.  Implementar `Serializable`.
2.  Tener un `serialVersionUID` (El DNI de la clase).

### ☠️ El Problema del `serialVersionUID`
Si guardas un objeto `Persona` hoy, y mañana añades un campo `edad` a la clase...
Al intentar leer el archivo viejo, Java dirá: **"¡Error! La clase ha cambiado"**.
A menos que fijes el `serialVersionUID` manualmente.

---

## 🕵️‍♂️ Reto del Día: "El Viajero del Tiempo"

1.  Crea una clase `PartidaGuardada` (`implements Serializable`) con:
    *   `String jugador;`
    *   `int nivel;`
    *   **NO pongas `serialVersionUID` todavía.**
2.  Guarda un objeto en `partida.ser` (busca cómo usar `ObjectOutputStream`).
3.  **El Sabotaje:** Ahora añade un campo `double dinero;` a la clase.
4.  Intenta leer el archivo (`ObjectInputStream`). **¡CRASH!** `InvalidClassException`.

### 🚨 La Solución del Auditor
Añade esto a tu clase SIEMPRE que sea Serializable:
```java
private static final long serialVersionUID = 1L;
```
Esto le dice a Java: "Tranquilo, aunque cambie cosas, confía en mí, es la versión 1".

> *Lección: Si ves una clase Serializable sin serialVersionUID generado, es una bomba de tiempo para futuras actualizaciones.*
