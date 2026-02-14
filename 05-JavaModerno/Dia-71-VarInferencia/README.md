# Día 71: El Detector de Tipos (Inferencia con var) 🔍🏷️

## 🎯 Objetivo
Hacer que el compilador trabaje por ti adivinando los tipos.
Pero cuidado... un gran poder conlleva una gran responsabilidad.

## 📘 Teoría: ¿Qué es eso?
En Java 10+, si escribes:
`var mensaje = "Hola";`
Java dice: "Ah, es un String. Lo sé porque veo las comillas".

### ✅ Buen Uso
`var lista = new ArrayList<String>();` (Obvio que es un ArrayList).

### ❌ Mal Uso
`var x = metodoMisterioso();` (¿Qué devuelve? ¿Un int? ¿Un String? ¿Un Alien? Nadie sabe).

---

## 🕵️‍♂️ Reto del Día: "El Código Críptico"

Una IA generó este código usando `var` para todo porque "es moderno".
El resultado es ilegible.

```java
import java.util.ArrayList;

public class AuditVar {
    public static void main(String[] args) {
        
        // CÓDIGO MALO (Abuso de var)
        var a = obtenerDatos(); // ¿Qué es 'a'?
        var b = a.get(0);       // ¿Qué es 'b'?
        var c = b.length();     // Ah, 'b' parece ser String...
        
        System.out.println(c);
    }
    
    // Método simulado (oculto en otra clase)
    public static ArrayList<String> obtenerDatos() {
        var l = new ArrayList<String>();
        l.add("Dato secreto");
        return l;
    }
}
```

### 🚨 Tu Misión
1.  **Refactoriza para Claridad:**
    *   Cambia `var a` por `List<String> a`. (Ahora sabemos que es una lista).
    *   Cambia `var b` por `String b`.
2.  **Mantén el var bueno:**
    *   En `new ArrayList<String>()`, puedes usar `var` si quieres, porque se ve el constructor a la derecha.

> *Lección de Auditor: Usa `var` solo cuando la parte DERECHA de la asignación grita el tipo.*
