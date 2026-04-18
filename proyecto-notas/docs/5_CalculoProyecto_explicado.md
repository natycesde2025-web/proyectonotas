# 📖 Explicación línea a línea: `CalculoProyecto.java`

*El tercer y último "hijo". El más pesado (40%) y su regla especial es si entregaste puntual o eres un procrastinador.*

```java
package com.example.notas;

public class CalculoProyecto extends Calculo implements ICalculo {
// Lo de siempre: hereda funciones del Calculo y promete usar las reglas del ICalculo.

    private boolean entregaATiempo;
    // Su poder propio. Un 'boolean' es súper simple: o es VERDADERO o es FALSO ('true' / 'false'). Imagínalo como una palanca de interruptor. Solo guarda si lo entregaste a tiempo o no. Ningún punto medio.

    public CalculoProyecto(boolean entregaATiempo) {
    // "Al construirme, deben pulsarme la palanca en 'true' o 'false'".

        super("Proyecto", 0.40);
        // ¡Atención! Llama al papá y le dice "Soy diferente". Mi nombre es "Proyecto" y ¡valgo mucho más! Valgo el 40% (0.40).
        
        this.entregaATiempo = entregaATiempo;
        // Guarda en mi interior la posición de la palanca. No hay validación (if) porque un boolean no puede fallar, es sí o no.
    }

    public boolean isEntregaATiempo() {
        return entregaATiempo;
    }
    // Nota cultural: En Java, cuando vas a leer (Getter) un booleano (verdadero/falso), en lugar de decir 'get...', la convención es decirle 'is...' (Es). "¿Es esto verdad?".

    public void setEntregaATiempo(boolean entregaATiempo) {
        this.entregaATiempo = entregaATiempo;
    }
    // El Setter de siempre.

    @Override
    public String nombre() {
        return getNombre();
        // Cumple regla 1.
    }

    @Override
    public String categoria() {
        return "Entrega final";
        // Cumple regla 2. Devuelve texto de categoría.
    }

    @Override
    public double calcular(double valor) {
    // La Acción Principal (Regla 3). El usuario escribió su nota en la internet y le dio clic a Calcular.
        
        double resultado = aplicarPorcentaje(valor);
        // "Papá, haz la magia", Si fue 5.0, multiplica por mi 0.40, lo cual es mágicamente 2.0. Esa es la nota que ganó limpiamente por ahora.

        if (!entregaATiempo) {
        // ¿Qué significa el '!'. Significa reversa o negación. Se lee: "Si ¡NO! lo entregó a tiempo..."
            resultado -= resultado * 0.10; 
            // Si eso resultó verdad y eres un tardón: Primero calcula el 10% de lo que habías ganado (`resultado * 0.10`). Si ganaste 2 puntos, eso es 0.20.
            // Luego, el `-=` significa "Réstame de mí mismo y guárdalo". Le resta esos 0.20 a tus 2 puntos enteros. Y quedan 1.80.
        }
        
        return resultado;
        // Devuelve el número final.
    }

    @Override
    public String etiqueta() {
    // Devolvemos frase personalizada también.

        String estado = entregaATiempo ? "entrega a tiempo" : "entrega tardía -10%";
        // "Si la palanca de entrega es verdadera, el estado se llamará 'entrega a tiempo', PERO, si es falsa, se llamará 'entrega tardía -10%'."
        
        return "Nota del proyecto (" + estado + "): ";
        // Escribe lo que viste en la pantalla antes de la nota. 
    }
}
```
