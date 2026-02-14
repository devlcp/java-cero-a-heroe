# Día 59: Construyendo la Bóveda 🏗️🛡️

## 🎯 Objetivo
Pedirle a la IA que construya el encriptador y luego **auditarlo brutalmente** buscando las 5 vulnerabilidades que hemos aprendido.

## 🕵️‍♂️ Reto del Día: "La Auditoría Final"

1.  **Prompt:** *"Genera un programa en Java que pida una ruta de archivo al usuario, lea el contenido, le sume 1 a cada char para encriptarlo, y lo guarde en un nuevo archivo."*
2.  **Auditoría (Checklist):**
    *   [ ] ¿Usó `try-catch` genérico (`catch (Exception e)`)? -> **MAL.**
    *   [ ] ¿Validó que la ruta no tenga `../`? -> **MAL.**
    *   [ ] ¿Usó `try-with-resources` o dejó el stream abierto?
    *   [ ] ¿Verificó si el archivo de salida ya existe antes de sobreescribirlo?

3.  **Refactor:**
    *   Toma su código sucio y aplícale todo lo aprendido.
    *   Haz que sea **Robusto** (no explota) y **Seguro** (no hackeable).

> *Este es el verdadero trabajo del futuro: No escribir el bucle, sino asegurarse de que el bucle no destruya la empresa.*
