# 📖 Explicación línea a línea: `CalculoParcial.java`

*Este es uno de los hijos, una clase real que SÍ vamos a usar para calcular.*

```java
package com.example.notas;

public class CalculoParcial extends Calculo implements ICalculo {
// 'class' significa que ahora sí es código que funciona por sí solo.
// 'extends Calculo': Hereda toda la receta padre (¡Ahora automáticamente sabe hacer aplicarPorcentaje() y guarda su nombre!).
// 'implements ICalculo': Firma el contrato. Promete seguir las reglas de devolver nombre, calcular, etc.

    private double bonificacion; // puntos adicionales al resultado ponderado
    // Este hijo tiene un "superpoder" privado que los demás no tienen. Solo los parciales dan bono.

    public CalculoParcial(double bonificacion) {
    // Al momento de "nacer" (construirse) la nota, tienen que decirle cuánto será su bono.
        
        super("Parcial", 0.30);
        // 'super' significa "Llama a mi papá". Llama al Constructor arriba (`Calculo.java`) y le dice: "Crea la receta, mi nombre es 'Parcial' por defecto y valgo 30% (0.30)".

        if (bonificacion < 0) {
            throw new IllegalArgumentException("La bonificación no puede ser negativa.");
        }
        // Validamos que el bono no sea, por ejemplo, -5. ¡Los bonos no restan!
        
        this.bonificacion = bonificacion;
    }

    public double getBonificacion() {
        return bonificacion;
    }

    public void setBonificacion(double bonificacion) {
        if (bonificacion < 0) {
            throw new IllegalArgumentException("La bonificación no puede ser negativa.");
        }
        this.bonificacion = bonificacion;
    }
    // Reglas de seguridad para leer o cambiar el súper poder. (Getters/Setters)

    @Override
    public String nombre() {
        return getNombre();
    }
    // '@Override' significa "Sobreescritura". Es un aviso a Java: "¡Mira, aquí estoy cumpliendo la Regla 1 del contrato!". Aquí devuelve el nombre pidiéndoselo a Papá (getNombre()).

    @Override
    public String categoria() {
        return "Evaluación escrita";
    }
    // "@Override" de Regla 2. Regresa la frase.

    @Override
    public double calcular(double valor) {
    // Cumpliendo la regla 3 del contrato. El momento de la verdad matemáticamente. Recibe la nota ingresada en la web ('double valor').
        
        double resultado = aplicarPorcentaje(valor) + bonificacion;
        // Llama a la herramienta del papá "aplicarPorcentaje()". Eso ya le hace el (4.0 * 0.30), que da 1.2. Luego CÓMO ES EL PARCIAL, aquí sí le suma su propio poder de bonificación.

        double tope = getPorcentaje() * 5.0;
        // Saca cuánto es lo máximo posible. (0.3 * 5.0 = 1.5).

        return Math.min(resultado, tope);
        // Math.min elige al número más chiquito entre los dos. ¿Para qué? Para garantizarte que incluso si tienes tanta bonificación que te pasas de los puntos que existen, nunca excedas el límite (tope). Si sacas el máximo y te dan bono, no puedes salvar más del 1.5. ¡Justicia!
    }

    @Override
    public String etiqueta() {
    // Sobreescribe la regla regalada del contrato porque el parcial quiere ser especial.

        if (bonificacion > 0) {
            return "Nota del parcial (con +" + bonificacion + " pts extra): ";
        }
        return "Nota del parcial (sin bonificación): ";
        // Retorna frases distintas en pantalla dependiendo de si nuestro superpoder vale algo o es cero.
    }
}
```
