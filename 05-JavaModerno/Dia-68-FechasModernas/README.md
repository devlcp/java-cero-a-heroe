# Día 68: Viajando en el Tiempo (Fechas Modernas) 📅⏳

## 🎯 Objetivo
Entender por qué `java.util.Date` es el enemigo público número 1 y auditar código que lo usa.
Bienvenido a `java.time` (`LocalDate`, `LocalDateTime`).

## 📘 Teoría: El Horror de `Date`
1.  **Es Mutable:** Si cambias la fecha en un objeto, cambia en todos lados. ¡Peligro!
2.  **Los Meses:** Enero es el mes 0. Diciembre es el 11. ¿Por qué? Nadie sabe.
3.  **Los Años:** Empiezan en 1900. (Año 124 = 2024).

### 🚀 La Salvación: `java.time` (Inmutable)
*   `LocalDate.now()`: Solo fecha (2025-10-20).
*   `plusDays(5)`: Devuelve UNA COPIA nueva.
*   `Month.JANUARY`: Enero es Enero.

---

## 🕵️‍♂️ Reto del Día: "El Error del Milenio"

Una IA generó este sistema de vencimientos usando la API antigua.
El usuario dice que las fechas "salen raras".

```java
import java.util.Date;

public class AuditDates {
    public static void main(String[] args) {
        
        // CÓDIGO OBSOLETO Y PELIGROSO
        Date hoy = new Date(); // Fecha y hora actual
        System.out.println("Original: " + hoy);
        
        // Sumar 1 día (Manualmente con milisegundos... ¡Qué horror!)
        long unDia = 24 * 60 * 60 * 1000;
        hoy.setTime(hoy.getTime() + unDia); // Estamos MODIFICANDO el objeto original
        
        System.out.println("Mañana: " + hoy);
        // "Año nuevo":
        Date e = new Date(124, 0, 1); // Año 124?? Mes 0??
        // Resultado: Fri Jan 01 00:00:00 CET 2024
    }
}
```

### 🚨 Tu Misión
1.  Ejecuta y llora al ver el código.
2.  **Refactoriza a `LocalDate`:**
    ```java
    LocalDate hoy = LocalDate.now();
    LocalDate manana = hoy.plusDays(1); // Inmutable
    LocalDate anioNuevo = LocalDate.of(2024, Month.JANUARY, 1);
    ```

> *Lección de Auditor: Si ves `import java.util.Date;` en un proyecto nuevo, bloquéalo. Usa `java.time`.*
