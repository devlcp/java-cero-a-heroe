# Día 15: Proyecto Final - La Mazmorra 🏰🔑

## 🎯 Objetivo
¡Terminar la Aventura de Texto! Implementaremos la lógica para moverse entre habitaciones y encontrar el tesoro.

## 📘 Teoría: Máquina de Estados

La "habitación" es el ESTADO de tu juego. Dependiendo de dónde estés, los comandos hacen cosas diferentes.
*   Si estás en la **Entrada (0)** e ir al **Norte**, vas al **Pasillo (1)**.
*   Si estás en el **Pasillo (1)** e ir al **Sur**, vuelves a la **Entrada (0)**.

Usa un `switch(habitacion)` dentro de tu método `mostrarHabitacion` y `procesarAccion`.

## 💻 El Código Final

Completa tu archivo `Juego.java`. Aquí tienes una guía de lógica para el método `procesarAccion`.

```java
    public static void procesarAccion(String accion) {
        // Lógica para la Entrada (Habitación 0)
        if (habitacion == 0) {
            if (accion.equals("norte")) {
                habitacion = 1; // Mover al Pasillo
                System.out.println("Avanzas hacia el pasillo oscuro...");
            } else if (accion.equals("buscar")) {
                System.out.println("Solo ves polvo y telarañas.");
            } else {
                System.out.println("No puedes hacer eso aquí.");
            }
        } 
        
        // Lógica para el Pasillo (Habitación 1)
        else if (habitacion == 1) {
            if (accion.equals("sur")) {
                habitacion = 0; // Volver a Entrada
                System.out.println("Vuelves a la entrada.");
            } else if (accion.equals("abrir puerta")) {
                System.out.println("¡Es una trampa! Una flecha te golpea.");
                vida--;
                System.out.println("Vida restante: " + vida);
            } else if (accion.equals("este")) {
                habitacion = 2; // Tesoro
                System.out.println("¡Ves un brillo dorado!");
            }
        }
        
        // Lógica para el Tesoro (Habitación 2)
        else if (habitacion == 2) {
            if (accion.equals("tocar copa")) {
                System.out.println("¡Has encontrado el Santo Grial!");
                juegoActivo = false; // ¡GANASTE! Rompe el bucle porque tienes vida > 0
            }
        }
    }
```

## 🏆 Entrega del Proyecto
1.  Juega tu propia aventura. Intenta ganar y perder.
2.  Agrega más habitaciones si te animas (cocina, mazmorra, torre).
3.  Agrega un objeto nuevo (ej. llave) unsando un `boolean tengoLlave = false`.

¡Felicidades! Has completado el **Módulo 1: Fundamentos**. Has pasado de no saber imprimir texto a crear un mundo virtual. 🎓
