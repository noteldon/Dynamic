# Actividad — OOP + Estructuras de Datos · C#

| Campo | Dato |
|---|---|
| Nombre | Eldon Uziel Bañuelos García |
| Grupo | 3°C |
| Materia | Programación Orientada a Objetos |
| Fecha | 2026-05-28 |

## Puntaje opción múltiple
**12 / 12** (100%)

## Etapa 01 — Calentamiento

**1. Después de ejecutar las líneas A, B, C y D ¿cuántos elementos tiene la pila?**
Respuesta: 4 — ✔ Correcto

**2. ¿Qué imprime la línea E? (historial.Peek())**
Respuesta: Jugo naranja — ✔ Correcto

**3. ¿Cuántos elementos quedan en la pila después de la línea F? (historial.Pop())**
Respuesta: 3 — ✔ Correcto

**4. ¿Qué imprime la línea G? (historial.Count)**
Respuesta: 3 — ✔ Correcto

**5. ¿Qué imprime la línea H? (historial.Peek() después del Pop)**
Respuesta: Torta de jamón — ✔ Correcto

**6. Si declaras Stack<string> y llamas Push(42), ¿qué ocurre?**
Respuesta: Error de compilación — Stack<string> solo acepta textos — ✔ Correcto

## Etapa 02 — Stack en vivo

**1. Tienes una pila con: Torta (tope) → Agua → Tacos (fondo). Llamas Pop() dos veces. ¿Qué queda en la pila?**
Respuesta: Solo Tacos — ✔ Correcto

**2. ¿En qué orden imprime el foreach una pila con: A (tope) → B → C (fondo)?**
Respuesta: A, B, C — ✔ Correcto

**3. ¿Cuál es la DIFERENCIA real entre Peek() y Pop()?**
Respuesta: Peek() mira el tope sin quitarlo; Pop() lo quita y lo devuelve — ✔ Correcto

**4. ¿Qué error lanza C# si llamas Pop() en una pila vacía?**
Respuesta: InvalidOperationException — ✔ Correcto

**5. ¿Por qué Stack<T> es la estructura ideal para implementar Ctrl+Z?**
Respuesta: Porque siempre expone el último elemento agregado — LIFO coincide con 'deshacer lo más reciente' — ✔ Correcto

**6. ¿Cuál de estas declaraciones es correcta para una pila de números enteros?**
Respuesta: Stack<int> pila = new Stack<int>(); — ✔ Correcto

## Etapa 03 — Bugs

**Bug #1:**
Esta usando Pop cuando debería usar peek

**Bug #2:**
Está usando string en lugar de int por los números

**Bug #3:**
La pila está vacía

## Etapa 04 — Diseño

**Reto elegido:** 🎟️ Sistema de turnos de la cafetería — FIFO

**Solución:**
using System ;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Stack<string> pedidos = new Stack<string>();

        pedidos.Push("Tacos");
        pedidos.Push("Torta");
        pedidos.Push("Agua");
        pedidos.Push("Cafe");
        pedidos.Push("Sandwich");

        string actual = pedidos.Peek();
        Console.WriteLine($"Tope actual: {actual}");
        Console.WriteLine(pedidos.Count);

        string retirado = pedidos.Pop();
        Console.WriteLine($"Se retiro: {retirado}");
        Console.WriteLine(pedidos.Count);

        Console.WriteLine(pedidos.Peek());
        // los cambios para guardar
    }
}

**Reflexión:**
Porque tenia el codigo de la clase pasada en forma de lista, ya nada más lo terminé, tenia la misma estructura que me pide y era más facil terminarlo
