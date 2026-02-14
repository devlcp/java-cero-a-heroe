# Día 18: Encapsulamiento (Getters y Setters) 🛡️🔐

## 🎯 Objetivo
Proteger tus datos. Aprender por qué dejar que cualquiera toque tus variables "privadas" es una mala idea.

## 📘 Teoría: La Caja Fuerte

### 🧠 ¿Por qué ocultar cosas?
Imagina que tienes una cuenta bancaria.
*   **Mal Diseño (Public):** Cualquiera puede venir y decir `cuenta.saldo = -50000;`. ¡Te arruinaron!
*   **Buen Diseño (Private):** El saldo está en una caja fuerte. Solo el cajero (un método) puede cambiarlo, y el cajero verifica que no hagas tonterías.

### 🔑 Private, Getter y Setter

1.  **Private:** La variable solo se toca DENTRO de la clase.
2.  **Getter (Obtener):** Un método público para LEER el valor.
3.  **Setter (Establecer):** Un método público para CAMBIAR el valor (con reglas).

```java
public class CuentaBancaria {
    // 1. Ocultamos el dato
    private double saldo; 

    // 2. Método para LEER (Getter)
    public double getSaldo() {
        return saldo;
    }

    // 3. Método para MODIFICAR (Setter)
    public void setSaldo(double dinero) {
        if (dinero >= 0) { // ¡Regla de seguridad!
            saldo = dinero;
        } else {
            System.out.println("❌ No puedes tener saldo negativo.");
        }
    }
}
```

## 💻 Reto del Día
**"El Usuario Seguro"**

Crea una clase `Usuario`.
1.  Atributos PRIVADOS: `nombre`, `edad`, `password`.
2.  Genera Getters y Setters para todos.
3.  **Regla de Seguridad en `setEdad`:** Si intentan poner una edad menor a 0 o mayor a 120, imprime "Edad imposible" y no guardes el dato.
4.  **Regla en `setPassword`:** La contraseña debe tener al menos 6 caracteres. Si es muy corta, imprime "Contraseña insegura" y no la cambies.
5.  Prueba en el `main` intentar romper tus reglas.

**Ejemplo:**
```java
Usuario user = new Usuario();
user.setEdad(-5); // Debe decir "Edad imposible"
System.out.println(user.getEdad()); // Debe seguir siendo 0 (o el valor por defecto)
```

## 📚 Recursos Extra
*   [Encapsulamiento en Java](https://www.w3schools.com/java/java_encapsulation.asp)
