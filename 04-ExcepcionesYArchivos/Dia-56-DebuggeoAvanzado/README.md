# Día 56: El Microscopio (Debugger) 🔬🕵️‍♂️

## 🎯 Objetivo
Dejar de usar `println("llegué aquí")` para encontrar errores.
Aprender a congelar el tiempo y mirar dentro de las variables.

## 📘 Teoría: Breakpoints
Un **Breakpoint** (punto de ruptura) es una señal que le dice a Java: "Pausa aquí".
Te permite ver el estado exacto de la memoria.

### Herramientas Clave
1.  **Step Over (F8):** Avanza una línea.
2.  **Step Into (F7):** Entra dentro del método.
3.  **Evaluate Expression:** Preguntar "¿Cuánto vale `x * y` ahora mismo?".

---

## 🕵️‍♂️ Reto del Día: "El Bucle Infinito Invisible"

Una IA generó este código. Debería parar cuando `i` llegue a 10... pero nunca para.
**Sin usar println**, tienes que averiguar por qué.

```java
public class AuditDebug {
    public static void main(String[] args) {
        int i = 0;
        while (i < 10) {
            metodoMisterioso(i);
            // La IA olvidó incrementar 'i' aquí? O el método lo hace?
        }
    }
    
    public static void metodoMisterioso(int x) {
        x = x + 1; // Incrementa la COPIA local, no la original.
    }
}
```

### 🚨 Tu Misión
1.  Pon un Breakpoint en `while (i < 10)`.
2.  Ejecuta en modo **Debug** (el bichito verde).
3.  Dale a "Step Over". Mira el valor de `i`.
4.  Dale otra vez. ¿Cambia `i`?
5.  **Diagnóstico:** El método recibe `int` (primitivo) por valor. Cambiar `x` no cambia `i`.
6.  **Arreglo:** Haz que el método devuelva el valor (`i = metodoMisterioso(i)`).

> *Lección de Auditor: Los primitivos se pasan por copia. Los objetos por referencia (pero cuidado con reasignarlos).*
