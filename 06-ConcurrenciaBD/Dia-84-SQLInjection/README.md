# Día 84: Inyección SQL (El Hackeo de Película) 💉🎬

## 🎯 Objetivo
Hacer de "Black Hat Hacker".
Entrar en un sistema sin tener la contraseña, simplemente manipulando el SQL.

## 📘 Teoría: Concatenar es Suicidio
Si tu código hace esto:
`String sql = "SELECT * FROM users WHERE pass = '" + password + "'";`

Y yo pongo de contraseña: `' OR '1'='1`

La consulta queda:
`SELECT * FROM users WHERE pass = '' OR '1'='1'`
Como `'1'='1'` es SIEMPRE VERDAD, la base de datos me deja entrar. 😱

---

## 🕵️‍♂️ Reto del Día: "El Login Roto"

Una IA generó este validador de login.

```java
public class AuditSQLInjection {
    public static boolean login(String user, String pass) {
        String sql = "SELECT * FROM users WHERE user='" + user + "' AND pass='" + pass + "'";
        // Ejecutar query...
        // Si devuelve filas -> Login OK
    }
}
```

### 🚨 Tu Misión
1.  Escribe en papel cómo sería el SQL final si:
    *   `user` = `admin`
    *   `pass` = `' OR '1'='1`
2.  **Resultado:** Acceso total como admin sin saber la contraseña.
3.  **Bonus:** ¿Qué pasa si `user` = `'; DROP TABLE users; --`?
    *   Adiós base de datos.

> *Lección de Auditor: JAMÁS concatenes Strings en una sentencia SQL. Mañana veremos la solución (`PreparedStatement`).*
