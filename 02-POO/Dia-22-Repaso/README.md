# Día 22: Repaso y Mini-Proyecto Semanal 🏭👨‍💼

## 🎯 Objetivo
Unir Clases, Objetos, Herencia y Polimorfismo en un sistema pequeño.

## 📘 Teoría: Repaso Rápido
1.  **Clase:** El molde.
2.  **Objeto:** La galleta.
3.  **Herencia:** "Es como X, pero con Y". (`extends`).
4.  **Polimorfismo:** Tratar a todos los hijos como si fueran el padre.

## 💻 El Reto: "Gestión de Empleados"

Vas a simular una empresa.

**Requisitos:**
1.  **Clase Padre `Empleado`:**
    *   Atributos: `nombre` (String), `salarioBase` (double).
    *   Constructor: Recibe nombre y salario.
    *   Método `calcularSueldo()`: Devuelve el salario tal cual.
2.  **Clase Hija `Gerente` (extends Empleado):**
    *   Atributo extra: `bono` (double).
    *   Constructor: Recibe nombre, salario y bono.
    *   Sobreescribe `calcularSueldo()`: Devuelve salario + bono.
3.  **Clase Hija `Desarrollador` (extends Empleado):**
    *   Sobreescribe `calcularSueldo()`: Si sabe Java (puedes inventar un boolean o random), gana más. O simplemente déjalo igual pero cambia un mensaje.
    *   (Opcional) Crea tu propia regla de sueldo.

**Main (La Empresa):**
1.  Crea un array `Empleado[] nomina = new Empleado[3];`.
2.  Llena la nómina con un Empleado normal, un Gerente y un Desarrollador.
3.  Recorre el array e imprime:
    *   `"Nombre: [Nombre] - Sueldo a Pagar: $[Monto]"`

**Pista:**
Gracias al polimorfismo, el bucle llamará automáticamente al `calcularSueldo()` correcto de cada uno (con bono para el gerente, normal para el empleado, etc.).
