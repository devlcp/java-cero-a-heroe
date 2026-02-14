# Día 57: Adiós a los Secretos en Código (Properties) ⚙️🔑

## 🎯 Objetivo
Auditar el pecado mortal de dejar contraseñas "harcodeadas" en el código fuente.
Aprender a usar archivos `.properties`.

## 📘 Teoría: Externalización
Si pones `String password = "1234"` en tu Java, y subes el código a GitHub, **has sido hackeado**.
La configuración debe vivir FUERA del código compilado.

### La clase `Properties`
Lee archivos clave=valor fácilmente.
```
# config.properties
db.user=admin
db.password=secreto123
```

---

## 🕵️‍♂️ Reto del Día: "El Leak de Credenciales"

Una IA generó una conexión a Base de Datos.
Todo funciona, pero la contraseña está ahí, a la vista de todos.

```java
public class AuditConfig {
    public static void conectar() {
        // CÓDIGO PELIGROSO
        String url = "jdbc:mysql://localhost:3306/tienda";
        String user = "root";
        String pass = "admin123"; // 🛑 ¡ALERTA DE SEGURIDAD!
        
        System.out.println("Conectando a " + url + " como " + user);
    }
}
```

### 🚨 Tu Misión
1.  Crea un archivo `app.properties` (y añádelo al `.gitignore` mentalmente).
2.  Mueve las credenciales ahí.
3.  Crea una clase `ConfigLoader` que use `Properties` para leerlas.

```java
Properties prop = new Properties();
try (InputStream input = new FileInputStream("app.properties")) {
    prop.load(input);
    String user = prop.getProperty("db.user");
    // ...
}
```

> *Lección de Auditor: Si ves una contraseña entre comillas en un archivo .java, rechaza el PR inmediatamente.*
