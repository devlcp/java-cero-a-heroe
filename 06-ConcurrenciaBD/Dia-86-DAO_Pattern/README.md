# Día 86: El Mayordomo de Datos (DAO Pattern) 🤵🗃️

## 🎯 Objetivo
Organizar el código. No queremos SQL mezclado con la interfaz gráfica ni con la lógica de negocio.
Data Access Object (DAO): Una clase dedicada SOLO a hablar con la base de datos.

## 📘 Teoría: Separación de Responsabilidades
*   **Modelo:** `Usuario.java` (Clase POJO/Record simple).
*   **DAO:** `UsuarioDAO.java` (Tiene métodos `guardar()`, `buscar()`, `borrar()`).
*   **Main:** Llama al DAO. No sabe nada de SQL.

---

## 🕵️‍♂️ Reto del Día: "La Limpieza de la Cocina"

Una IA generó un código "espagueti" donde el botón de "Registrar" hace la conexión JDBC, valida los datos y muestra el mensaje de éxito. Todo junto.

```java
// CÓDIGO SUCIO
public void onClickRegistrar(String nombre) {
    if (nombre.isEmpty()) return;
    try {
        Connection c = Driver...
        PreparedStatement p = c.prepareStatement("INSERT...");
        p.setString(1, nombre);
        p.execute();
        System.out.println("Guardado!");
    } catch...
}
```

### 🚨 Tu Misión
Refactoriza creando un `UsuarioDAO`.

```java
public class UsuarioDAO {
    private Connection conn;
    
    public UsuarioDAO(Connection conn) { this.conn = conn; }
    
    public void guardar(Usuario u) throws SQLException {
        // ... Logica JDBC aqui ...
    }
}
```

Y en el main:
```java
UsuarioDAO dao = new UsuarioDAO(conn);
dao.guardar(new Usuario("Pepe"));
```

> *Lección de Auditor: El SQL es tóxico. Aíslalo en clases DAO.*
