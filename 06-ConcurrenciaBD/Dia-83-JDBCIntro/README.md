# Día 83: Hablando con la Base de Datos (JDBC) 🗣️🗄️

## 🎯 Objetivo
Entender cómo Java se conecta a MySQL/PostgreSQL "a mano" (sin Hibernate/JPA).
Auditar el error más común: Dejar la conexión abierta.

## 📘 Teoría: Los 3 Pasos
1.  **DriverManager.getConnection():** Abre el túnel.
2.  **Statement:** El coche que lleva la consulta SQL.
3.  **ResultSet:** La respuesta de la DB.

¡TODOS deben cerrarse! (Connection, Statement, ResultSet).

---

## 🕵️‍♂️ Reto del Día: "La Fuga de Conexiones"

Una IA generó este código para consultar usuarios.
Funciona 10 veces. A la vez 100, la base de datos rechaza nuevas conexiones ("Too many connections").

```java
import java.sql.*;

public class AuditJDBC {
    public static void main(String[] args) {
        // CÓDIGO CON FUGA DE RECURSOS
        try {
            Connection conn = DriverManager.getConnection("jdbc:mysql://lcp:3306/db", "root", "pass");
            Statement stmt = conn.createStatement();
            ResultSet rs = stmt.executeQuery("SELECT * FROM usuarios");
            
            while (rs.next()) {
                System.out.println(rs.getString("nombre"));
            }
            // ¡NO HAY CLOSE! La conexión se queda abierta hasta que el servidor la mata (timeout).
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

### 🚨 Tu Misión
1.  Identifica la falta de `close()`.
2.  **Solución:** Usa `try-with-resources` (Como vimos en el Día 48).
    *   `Connection, Statement y ResultSet` implementan AutoCloseable.

```java
try (Connection conn = ...;
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery(...)) {
    // ...
} // Se cierran solos aquí
```

> *Lección de Auditor: Una conexión no cerrada es veneno para el servidor de base de datos.*
