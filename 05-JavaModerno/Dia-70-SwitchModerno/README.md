# Día 70: El Interruptor Inteligente (Switch Expressions) 🔀💡

## 🎯 Objetivo
Usar el `switch` moderno que devuelve valores y no necesita `break;`.
Auditar bugs causados por olvidar el `break` en switches antiguos.

## 📘 Teoría: Flechas vs Dos Puntos

### 👴 Switch Viejo (Statement)
*   Usa `:`.
*   Necesita `break;` (si lo olvidas, ejecuta el siguiente caso también -> Fall-through).
*   No devuelve nada.

### 🧒 Switch Nuevo (Expression)
*   Usa `->`.
*   NO necesita `break;`.
*   Devuelve un valor (`String resultado = switch(...)`).

---

## 🕵️‍♂️ Reto del Día: "El Bug del Viernes"

Una IA generó este código para decirte qué tipo de día es hoy.
**Pero olvidó un `break`** y el resultado es desastroso.

```java
public class AuditSwitch {
    public static void main(String[] args) {
        int dia = 5; // Viernes
        String tipo = "";
        
        // CÓDIGO PELIGROSO
        switch (dia) {
            case 1:
            case 2:
            case 3:
            case 4:
            case 5:
                tipo = "Laboral";
                // ¡FALTA BREAK AQUÍ! La IA se distrajo.
            case 6:
            case 7:
                tipo = "Fin de Semana";
                break;
        }
        
        System.out.println("El día 5 es: " + tipo); 
        // ¡Dice "Fin de Semana"! Error lógico grave.
    }
}
```

### 🚨 Tu Misión
Refactoriza usando **Switch Expression**:

```java
String tipo = switch (dia) {
    case 1, 2, 3, 4, 5 -> "Laboral";
    case 6, 7 -> "Fin de Semana";
    default -> throw new IllegalArgumentException("Día inválido: " + dia);
};
```

> *Lección de Auditor: El `switch` antiguo es una trampa. El moderno es seguro y conciso.*
