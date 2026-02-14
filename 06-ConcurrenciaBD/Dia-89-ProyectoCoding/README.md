# Día 89: Construcción y Estrés 🚧🔥

## 🎯 Objetivo
Pedirle a la IA que implemente el sistema y luego **intentar romperlo** con concurrencia masiva.

## 🕵️‍♂️ Reto del Día: "La Prueba de Carga"

1.  **Prompt:** *"Implementa `TareaDAO` usando JDBC puro. Implementa `Database` usando HikariCP. Implementa `SimuladorEstres` que inserte 1000 tareas concurrentes."*

2.  **Auditoría (Checklist):**
    *   [ ] **Seguridad:** ¿Usó `PreparedStatement` en el DAO? (Si no -> Inyección SQL).
    *   [ ] **Rendimiento:** ¿Está cerrando las conexiones en un `try-with-resources`? (Si no -> Fuga de conexiones).
    *   [ ] **Thread-Safety:** ¿El `DataSource` es estático/único? ¿O crea uno nuevo por cada llamada? (Debe ser único).

3.  **El Ataque:**
    *   Ejecuta el `SimuladorEstres`.
    *   Si el programa explota (`ConnectionTimeout`), es que no está cerrando las conexiones rápido. ¡Arréglalo!

> *Lección de Auditor: El código que funciona para 1 usuario (tú) a menudo explota con 1000 usuarios (producción). La concurrencia no perdona.*
