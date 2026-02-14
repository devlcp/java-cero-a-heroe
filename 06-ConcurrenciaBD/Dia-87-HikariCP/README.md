# Día 87: La Piscina de Conexiones (HikariCP) 🏊‍♂️⚡

## 🎯 Objetivo
Dejar de abrir y cerrar conexiones reales (que tardan 100ms cada vez).
Usar un **Pool de Conexiones** (HikariCP es el estándar industrial).

## 📘 Teoría: ¿Por qué un Pool?
Abrir conexión TCP + Autenticación = Lento.
Un Pool mantiene 10 conexiones abiertas siempre.
Cuando pides una, te la presta instantáneamente (0ms). Cuando cierras (`close()`), no se cierra de verdad, vuelve a la piscina para que otro la use.

---

## 🕵️‍♂️ Reto del Día: "El Turbo"

Una IA configuró `DriverManager.getConnection(...)` en cada petición web.
El servidor se está ahogando.

### 🚨 Tu Misión
Implementa un `DataSource` (Fuente de Datos) usando HikariCP.

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

public class DatabasePool {
    private static HikariDataSource ds;
    
    static {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/db");
        config.setUsername("root");
        config.setPassword("pass");
        config.setMaximumPoolSize(10); // Máximo 10 conexiones simultáneas
        
        ds = new HikariDataSource(config);
    }
    
    public static Connection getConnection() throws SQLException {
        return ds.getConnection(); // ¡Rapidísimo!
    }
}
```

> *Lección de Auditor: En producción, nunca uses DriverManager directo. Usa HikariCP.*
