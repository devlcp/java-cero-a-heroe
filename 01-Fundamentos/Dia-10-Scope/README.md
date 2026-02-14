# Día 10: El Alcance (Scope) 🏠 vs 🛏️

## 🎯 Objetivo
Entender dónde viven tus variables y por qué a veces Java te dice "No encuentro esa variable".

## 📘 Teoría: Las Reglas de la Casa

### 🧠 ¿Dónde vive suna Variable?
Imagina tu casa.
1.  **Variables Globales (Clase):** Son cosas que están en la sala. TODOS en la casa pueden usarlas (la TV, el sofá).
2.  **Variables Locales (Método):** Son cosas que están en TU cuarto. Solo TÚ puedes usarlas. Tu hermano no puede entrar a tu cuarto a usar tu cepillo de dientes.

### 🚫 El Error Clásico
Si declaras una variable DENTRO de un método (`main` o cualquier otro), esa variable **MUERE** cuando el método termina. Otro método NO puede verla.

```java
public class Alcance {
    // Variable de CLASE (House Rule) - Visible para todos los métodos
    // 'static' significa que pertenece a la clase, no a un objeto específico (por ahora)
    static int contadorGlobal = 0; 

    public static void main(String[] args) {
        int variableLocal = 10; // Variable de MÉTODO (Room Rule)
        
        System.out.println(contadorGlobal); // Funciona ✅
        System.out.println(variableLocal);  // Funciona ✅
        
        otroMetodo();
    }

    public static void otroMetodo() {
        System.out.println(contadorGlobal); // Funciona ✅ (Es global)
        // System.out.println(variableLocal); // ERROR ❌ (No puedo ver lo que hay en 'main')
    }
}
```

## 💻 Reto del Día
**"El Reparador de Código"**

Crea un archivo llamado `Alcance.java` y copia el siguiente código CON ERRORES. Tu misión es arreglarlo para que compile y funcione.

**Código Roto:**
```java
public class Alcance {
    public static void main(String[] args) {
        int saldo = 100;
        depositar(50);
        System.out.println("Nuevo saldo: " + saldo);
    }

    public static void depositar(int cantidad) {
        saldo = saldo + cantidad; // ¡ERROR! No veo a 'saldo'
    }
}
```

**Pista:** Tienes dos opciones:
1.  Hacer que `saldo` sea global (`static int saldo...`).
2.  (Mejor práctica por ahora) Pasar `saldo` como parámetro al método y devolver el nuevo valor. **Intenta la opción 1 primero para entender el concepto de global.**

## 📚 Recursos Extra
*   [Scope en Java (W3Schools)](https://www.w3schools.com/java/java_scope.asp)
