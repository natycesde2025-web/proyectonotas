# 🍼 Explicación del Código (Versión muy, muy fácil)

¡Imagina que todo tu código es como construir una pizzería! Vamos a ver cada parte paso por pasito.

---

### 1. `ICalculo.java` — El Menú de Reglas (La Interfaz)
Imagina que eres el jefe de la pizzería y haces una regla de oro: *"Cualquier persona que trabaje aquí, sin importar quién sea, tiene que saber hacer 3 cosas obligatoriamente: decir su nombre, decir qué tipo de empleado es, y calcular el precio de lo que venda"*.

**En código:** Eso es una **Interfaz**. Es simplemente un papel con una lista de reglas vacías. Le decimos a todas nuestras notas (`Parcial`, `Taller`, `Proyecto`) que **están obligadas** a seguir esa lista.
* `String nombre()`: Di tu nombre.
* `double calcular()`: Haz las matemáticas.

---

### 2. `Calculo.java` — La Receta Base (Clase Abstracta)
En vez de escribir la receta de la masa para CADA sabor de pizza, escribes una sola "Receta Base" que sirve para todas, y ya luego le pones los ingredientes (sabor).

**En código:** Es una **Clase Abstracta**. "Abstracta" significa que no puedes cocinar solo una masa vacía, necesitas un sabor. Esta clase contiene las cosas que **todas** las notas comparten:
* Tienen un `nombre` ("Parcial", "Taller").
* Tienen un `porcentaje` (cuánto valen, por ejemplo 30% o 0.30).
* Tiene el método mágico `aplicarPorcentaje()` que solo hace una multiplicación básica. ¡Así no tenemos que repetir la multiplicación en cada archivo!

---

### 3. Las Pizzas Especiales (Clases Concretas)

Estas sí son reales. Usan la receta base y además cumplen las reglas del jefe.

#### `CalculoParcial.java` (El Examen)
Es como una pizza que, si el cliente es amable, le das un premio.
* Tiene algo especial solo suyo: `bonificacion` (puntos extra).
* En su método `calcular()`, hace la matemática normal, pero luego **le suma los puntos extra**. ¡Pum!

#### `CalculoTaller.java` (El Trabajo en Clase)
Es como una pizza que si te piden menos de 3 rebanadas, les cobras una multa.
* Su secreto especial es: `cantidadTalleres`.
* En su `calcular()`, si ve que hiciste menos de 3 talleres, se enoja y le resta (`-0.10`) a la nota.

#### `CalculoProyecto.java` (El Proyecto Final)
Es como una pizza que si la entregas tarde y fría, devuelves dinero.
* Su secreto especial: `entregaATiempo` (es de tipo `boolean`, o sea, Verdadero o Falso).
* En su `calcular()`, si es falso (lo entregaste tarde), te quita un 10% del puntaje total. ¡Castigado!

---

### 4. `CalculosPredefinidos.java` — El Catálogo de la Tienda
Imagina que llega un cliente y te dice: *"¿Qué pizzas venden hoy?"*. Tu no mandas al cliente a la cocina a buscar. Tienes un catálogo impreso y se lo muestras.

**En código:** Hace exactamente eso. Crea una lista súper fácil de leer con todos los tipos de notas disponibles listos para usar:
* Un Parcial normal.
* Un Parcial con 0.20 extra.
* Un proyecto puntual, etc.
Es la forma de decirle a la pantalla (la vista) qué cosas poner en el botoncito desplegable.

---

### 5. `SimuladorView.java` — El Mostrador (La parte que el usuario toca)
Aquí es donde atiende el cajero. Es la **ventana que dibuja Vaadin**.
* `H2 titulo`: El letrero grande de tu tienda.
* `ComboBox`: El menú desplegable donde el usuario elige "Mmm, quiero calcular el Parcial". *¡Magia! Ese menú se llena gracias a nuestro catálogo anterior.*
* `NumberField`: La cajita donde la persona escribe "Mi nota fue 4.5".
* `Button`: ¡El botón de "Calcular"! Que cuando lo aplastas, va al código de la nota, hace la suma de los valores y te devuelve el resultado final.
* Todo esto se agrega a la pantalla con la palabrita `add(...)` al final del archivo.

---
**¡Listo!** Así es como funcionan juntos: *"Desde el mostrador, elegimos del catálogo, el catálogo nos da una nota que sigue las reglas, aplicamos su receta especial y mostramos el resultado."*
