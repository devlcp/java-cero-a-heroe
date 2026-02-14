# Día 29: Codificando a los Combatientes 🧙‍♂️🧟

## 🎯 Objetivo
Implementar la jerarquía de clases de nuestro RPG.

## 💻 Manos a la Obra

### Paso 1: La Clase Abstracta `Personaje`
```java
public abstract class Personaje {
    protected String nombre; // 'protected' para que los hijos lo vean
    protected int vida;
    
    public Personaje(String n, int v) {
        this.nombre = n;
        this.vida = v;
    }
    
    public boolean estaVivo() {
        return vida > 0;
    }
    
    public void recibirDano(int cantidad) {
        this.vida -= cantidad;
        if (this.vida < 0) this.vida = 0;
        System.out.println(this.nombre + " pierde " + cantidad + " PV. (Vida: " + this.vida + ")");
    }
    
    // Obligamos a los hijos a definir cómo atacan
    public abstract void atacar(Personaje enemigo);
}
```

### Paso 2: El Héroe
Crea `Heroe.java`. Extiende de `Personaje`.
*   En `atacar(Personaje enemigo)`, haz que golpee con un valor random entre 5 y 10.

### Paso 3: El Monstruo
Crea `Monstruo.java`. Extiende de `Personaje`.
*   En `atacar(Personaje enemigo)`, haz que golpee entre 3 y 8.

¡Compila para asegurarte que no haya errores de sintaxis! Mañana haremos que peleen.
