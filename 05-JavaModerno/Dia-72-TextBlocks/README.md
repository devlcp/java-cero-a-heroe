# Día 72: Bloques de Texto (Text Blocks) 🧱📜

## 🎯 Objetivo
Escribir SQL, JSON o HTML dentro de Java sin querer arrancarse los ojos.
Adiós a `\n` y `+`.

## 📘 Teoría: Las Tres Comillas
Antes (Java 14-):
```java
String html = "<html>\n" +
              "  <body>\n" +
              "    <p>Hola</p>\n" +
              "  </body>\n" +
              "</html>";
```

Ahora (Java 15+):
```java
String html = """
              <html>
                <body>
                  <p>Hola</p>
                </body>
              </html>
              """;
```

---

## 🕵️‍♂️ Reto del Día: "El Infierno de las Comillas"

Una IA generó una consulta SQL compleja.
Usó concatenación de Strings. Es horrible y difícil de editar.

```java
public class AuditTextBlocks {
    public static void main(String[] args) {
        String usuario = "admin";
        
        // CÓDIGO ILEGIBLE
        String sql = "SELECT id, nombre, email " +
                     "FROM usuarios " +
                     "WHERE tipo = 'CLIENTE' " +
                     "AND activo = 1 " +
                     "ORDER BY nombre DESC";
                     
        System.out.println(sql);
    }
}
```

### 🚨 Tu Misión
1.  Bórralo.
2.  Reescríbelo usando un **Text Block** (`"""`).
3.  Asegúrate de que la indentación quede bonita.

> *Lección de Auditor: Si ves JSON o SQL concatenado con `+`, rechaza el PR. Exige Text Blocks.*
