# Día 30: Proyecto Final - La Arena de Batalla 🏟️💀

## 🎯 Objetivo
¡Terminar el Módulo 2! Crear el bucle de batalla donde el Héroe y el Monstruo se turnan para golpearse hasta que uno caiga.

## 📘 Teoría: El Árbitro

Necesitamos una clase `Arena` (o Main) que controle el flujo:
1.  Crear Héroe y Monstruo.
2.  Mientras (Héroe VIVO y Monstruo VIVO):
    *   Héroe ataca a Monstruo.
    *   Si Monstruo sigue vivo -> Monstruo ataca a Héroe.
    *   Imprimir separador ("--- Turno Terminado ---").
3.  Anunciar ganador.

## 💻 El Código Final

En tu archivo principal (`Arena.java`):

```java
public class Arena {
    public static void main(String[] args) {
        // 1. Invocación (Polimorfismo en acción: ambos son Personajes)
        Personaje heroe = new Heroe("Caballero", 100);
        Personaje monstruo = new Monstruo("Orco", 80);
        
        System.out.println("🔥 ¡COMIENZA LA BATALLA! 🔥");
        
        // 2. Bucle de Batalla
        int turno = 1;
        while (heroe.estaVivo() && monstruo.estaVivo()) {
            System.out.println("\n--- Turno " + turno + " ---");
            
            // Turno del Héroe
            heroe.atacar(monstruo);
            
            // Turno del Monstruo (Solo si no murió por el golpe del héroe)
            if (monstruo.estaVivo()) {
                monstruo.atacar(heroe);
            }
            
            turno++;
        }
        
        // 3. Resultado Final
        System.out.println("\n🏁 ¡FIN DEL COMBATE! 🏁");
        if (heroe.estaVivo()) {
            System.out.println("🏆 ¡El Héroe ha vencido!");
        } else {
            System.out.println("💀 ¡El Monstruo ha ganado!");
        }
    }
}
```

## 🎓 Graduación del Módulo 2
¡Felicidades! Has dominado la POO. Tienes un sistema modular, escalable (puedes añadir Magos, Dragones, Goblins sin romper el código base) y limpio.

**¿Qué sigue?**
En el **Módulo 3**, aprenderemos a manejar Colecciones (`Listas`, `Mapas`) para no estar limitados por Arrays fijos, y descubriremos algoritmos para ordenar y buscar datos. ¡El nivel sube!
