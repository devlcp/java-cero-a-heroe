# Día 14: Construyendo el Motor del Juego 🎮🛠️

## 🎯 Objetivo
Empezar a programar "La Mazmorra de Java". Hoy crearemos el esqueleto: el bucle principal y el manejo de los comandos del jugador.

## 📘 Teoría: El Bucle de Juego (Game Loop) 🔄

Todos los juegos, desde Pacman hasta Elden Ring, funcionan con un bucle infinito que se repite 60 veces por segundo (o más).
El nuestro será por turnos, así que esperará a que el jugador escriba.

**Estructura:**
1.  Imprimir situación actual.
2.  Leer comando.
3.  Procesar comando.
4.  ¿Ganó o Perdió? -> Salir.
5.  Si no -> Repetir.

## 💻 Manos a la Obra

Crea un archivo llamado `Juego.java`.

### Paso 1: Configuración Inicial
Define las variables globales (Static) para que todos los métodos las vean.
*   `vida`
*   `habitacionActual` (Un número para saber dónde estás. 0 = Entrada, 1 = Pasillo...).

### Paso 2: El Bucle Principal
```java
import java.util.Scanner;

public class Juego {
    static int vida = 3;
    static int habitacion = 0; // 0: Entrada
    static boolean juegoActivo = true;
    static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.println("🏰 ¡Bienvenido a la Mazmorra! 🏰");
        
        while (juegoActivo && vida > 0) {
            mostrarHabitacion(); // Método que haremos luego
            String accion = leerAccion();
            procesarAccion(accion); // Método que haremos luego
        }
        
        if (vida <= 0) {
            System.out.println("💀 HAS MUERTO. FIN.");
        } else {
            System.out.println("🏆 ¡HAS ESCAPADO!");
        }
    }
    
    // Aquí pon los métodos vacíos (stubs) para que compile, mañana los llenamos.
    public static void mostrarHabitacion() {
        System.out.println("Estás en la habitación: " + habitacion);
    }
    
    public static String leerAccion() {
        System.out.print("> ");
        return scanner.nextLine().toLowerCase();
    }
    
    public static void procesarAccion(String accion) {
        if (accion.equals("salir")) {
            juegoActivo = false;
        } else {
            System.out.println("No entiendo: " + accion);
        }
    }
}
```

¡Copia, pega y ejecútalo! Debería dejarte escribir cosas infinitamente hasta que escribas "salir".
