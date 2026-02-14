# Día 47: Diseñando tus Propios Desastres (Excepciones Propias) 🎨🔥

## 🎯 Objetivo
Aprender a lanzar errores semánticos ("SaldoInsuficienteException") en lugar de errores técnicos ("IllegalArgumentException").

## 📘 Teoría: No uses errores genéricos
Si alguien intenta sacar dinero y no tiene saldo:
*   ❌ Mal: `throw new RuntimeException("Error");` (Muy vago).
*   ✅ Bien: `throw new SaldoInsuficienteException("Faltan 50 pesos");` (Claro y específico).

Para crear tu error:
```java
public class MiError extends Exception { // O RuntimeException
    public MiError(String mensaje) {
        super(mensaje);
    }
}
```

---

## 🕵️‍♂️ Reto del Día: "El Cajero Mentiroso"

La IA implementó el retiro de dinero. Pero usó `return false` cuando falla.
El problema es que el frontend no sabe POR QUÉ falló (¿Sin saldo? ¿Límite diario excedido? ¿Cuenta bloqueada?).

```java
public class AuditCustomException {
    
    // CÓDIGO MEDIOCRE DE IA
    public static boolean retirar(double saldo, double cantidad) {
        if (cantidad > saldo) {
            return false; // ¿Por qué falló? Quién sabe.
        }
        if (cantidad > 5000) {
            return false; // ¿Por qué falló? Misterio.
        }
        // ... Logica de retiro
        return true;
    }
    
    public static void main(String[] args) {
        if (!retirar(100, 200)) {
            System.out.println("Error al retirar."); // Mensaje inútil para el usuario
        }
    }
}
```

### 🚨 Tu Misión
1.  Crea dos clases de excepción: `SaldoInsuficienteException` y `LimiteExcedidoException`.
2.  Refactoriza el método `retirar` para que sea `void` y lance esas excepciones.
3.  En el `main`, usa un `try-catch` para atrapar cada una e imprimir mensajes distintos:
    *   "No tienes plata, trabaja más."
    *   "No puedes sacar tanto de golpe, ladrón."

> *Lección de Auditor: Los booleanos (true/false) esconden información. Las Excepciones la gritan.*
