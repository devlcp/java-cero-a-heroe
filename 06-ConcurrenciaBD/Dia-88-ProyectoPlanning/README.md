# Día 88: Arquitecto de Sistemas (Planning Final) 🏗️🌆

## 🎯 Objetivo
Planificar el proyecto final de los 90 días: **Gestor de Tareas Full-Stack**.
Debe usar Concurrencia (para simulaciones) y Base de Datos (para persistencia), con una arquitectura limpia.

## 📘 Teoría: Capas de la Aplicación
1.  **Capa de Datos (DAO):** `TareaDAO`. Habla SQL. Usa HikariCP.
2.  **Capa de Modelo:** `Record Tarea(int id, String desc, boolean terminada)`.
3.  **Capa de Negocio (Service):** `TareaService`. Gestiona la lógica (ej. "No permitir tareas vacías").
4.  **Capa de Presentación (Main):** Interfaz de consola.

---

## 🏗️ Reto del Día: "El Diagrama de Clases"

Define las interfaces:

1.  **Database.java:** Singleton con el HikariDataSource.
2.  **TareaDAO.java:**
    *   `void guardar(Tarea t)`
    *   `List<Tarea> listar()`
    *   `void completar(int id)`
3.  **SimuladorEstres.java:**
    *   Una clase que usa un `ExecutorService` para insertar 1000 tareas de prueba a la vez (para probar si tu DB aguanta).

**Tu Tarea:** Crea los archivos `.java` vacíos con la estructura. Mañana la IA los llenará.
