# Día 58: Diseñando el Encriptador Seguro 🔐📜

## 🎯 Objetivo
Planificar una aplicación que lee un archivo de texto, lo "encripta" (con un algoritmo simple) y lo guarda en otro lado, sin romper nada si el archivo no existe.

## 📘 Teoría: Capas de Seguridad
1.  **Validación de Entrada:** Asegurar que la ruta del archivo sea segura (No Path Traversal).
2.  **Manejo de Errores:** Si el archivo está corrupto, avisar, no colgarse.
3.  **Limpieza:** Cerrar streams siempre.

---

## 🏗️ Reto del Día: "El Diagrama de Flujo"

Dibuja (o escribe) el flujo:
1.  Pedir ruta al usuario.
2.  **Validar:** ¿Existe? ¿Es un archivo normal (no directorio)? ¿Está dentro de la carpeta permitida?
3.  **Leer:** Usando `Files.readString` o `lines`.
4.  **Procesar:** Desplazar cada letra +1 (Cifrado César simple).
    *   `A` -> `B`, `H` -> `I`.
5.  **Escribir:** Guardar en `archivo_secreto.enc`.
6.  **Catch:** Capturar `IOException`, `SecurityException`, etc.

**Mañana implementaremos esto.**
