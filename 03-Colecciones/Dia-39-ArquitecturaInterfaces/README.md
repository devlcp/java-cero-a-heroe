# Día 39: El Contrato Blindado (Interfaces) 📜🛡️

## 🎯 Objetivo
Diseñar una **Interfaz** tan clara que obligue a la IA a escribir el código que tú quieres, sin espacio para "creatividades" peligrosas.

## 📘 Teoría: El Prompt es Código

### 🧠 ¿Por qué usar Interfaces con la IA?
Si le dices a ChatGPT: *"Hazme un programa de venta de libros"*, te dará 5 archivos desordenados.
Si le das una **Interfaz Java**: *"Implementa esta interfaz"*, la IA tiene (literalmente) que rellenar los huecos que tú decidiste.

**Tú controlas:**
1.  Los nombres de métodos (claridad).
2.  Los tipos de retorno (qué esperas recibir).
3.  Las excepciones (qué errores deben manejarse).

```java
public interface Inventario {
    /**
     * Agrega un producto.
     * @throws IllegalArgumentException si el precio es negativo.
     */
    void agregar(Producto p);
    
    /**
     * Busca productos por nombre.
     * @return Una lista vacía si no encuentra nada (NUNCA null).
     */
    List<Producto> buscar(String nombre);
}
```
*   Ver ese comentario `@return ... NUNCA null` es una orden directa para el programador (o la IA).

---

## 🏗️ Reto del Día: "El Arquitecto de Inventarios"

Vas a diseñar el sistema para el proyecto final (Pokedex), pero hoy practicaremos con algo más simple: **Una Tienda**.

Crea un archivo `TiendaContrato.java` con una Interfaz que defina:
1.  `venderProducto(String id, int cantidad)` -> Devuelve `boolean` (éxito/fracaso).
2.  `reponerStock(String id, int cantidad)` -> No devuelve nada.
3.  `consultarStock(String id)` -> Devuelve `int`.

**Tu tarea:**
Añade **javadoc** (comentarios `/** ... */`) explicando qué debe hacer cada método en casos extremos (ej. si pido más stock del que hay).
**Mañana usarás esto para obligar a la IA a trabajar bien.**
