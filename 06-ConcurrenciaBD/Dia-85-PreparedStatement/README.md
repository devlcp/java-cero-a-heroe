# Día 85: La Vacuna (PreparedStatement) 💉🛡️

## 🎯 Objetivo
Hacer que la inyección SQL sea imposible.
Separar el "Código SQL" de los "Datos del Usuario".

## 📘 Teoría: Precompilación
En lugar de pegar strings (`"WHERE name='" + user + "'"`), usamos marcadores (`?`).
`SELECT * FROM users WHERE name = ?`

La base de datos recibe la plantilla primero, y luego los datos.
Si el dato es `' OR '1'='1`, la DB lo trata como **un literal de texto**, no como código ejecutable. ¡Jaque mate hackers!

---

## 🕵️‍♂️ Reto del Día: "El Login Blindado"

Toma el código roto de ayer (Día 84).
La IA lo intentó arreglar pero sigue concatenando strings.

```java
import java.sql.*;

public class AuditPrepared {
    public static boolean login(Connection conn, String user, String pass) {
        // CÓDIGO INSEGURO AÚN
        // String sql = "SELECT * FROM users WHERE user='" + user + "' AND pass='" + pass + "'";
        // Statement stmt = conn.createStatement();
        
        // REFACTORIZA A ESTO:
        String sql = "SELECT * FROM users WHERE user = ? AND pass = ?";
        try (PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            // Rellena los huecos (?) de forma segura
            pstmt.setString(1, user);
            pstmt.setString(2, pass);
            
            ResultSet rs = pstmt.executeQuery();
            return rs.next(); // Si hay fila, login exitoso
        } catch (SQLException e) {
            e.printStackTrace();
            return false;
        }
    }
}
```

### 🚨 Tu Misión
1.  Observa cómo `setString` se encarga de escapar las comillas peligrosas automáticamente.
2.  Si el usuario pone `' OR '1'='1`, el sistema busca un usuario que literalmente se llame así. (Y no existe).

> *Lección de Auditor: Si ves `Statement` y concatenación (+), bloquea el despliegue. Exige `PreparedStatement`.*
