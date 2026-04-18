# 📖 Explicación línea a línea: `CalculoTaller.java`

*Este es otro "hijo". La regla especial del taller es penalizar por pereza (si no se han entregado varios talleres).*

```java
package com.example.notas;

public class CalculoTaller extends Calculo implements ICalculo {
// De nuevo: Hereda las funciones del padre "Calculo" y firma el contrato "ICalculo", prometiendo cumplir las reglas.

    private int cantidadTalleres;
    // Su poder/característica especial. En vez de bono, guarda un número entero ('int') que representa cuántos papelitos de taller le diste al profesor.

    public CalculoTaller(int cantidadTalleres) {
    // Cuando el Taller nace, obligatoriamente le deben decir cuántos talleres entregó el estudiante.
        
        super("Taller", 0.30);
        // ¡Hola papá Computadora! Créame esta clase. Mi nombre será "Taller" por defecto y mi porcentaje es 0.30 (valgo el 30% del semestre igualmente).

        if (cantidadTalleres <= 0) {
            throw new IllegalArgumentException("Debe haber al menos 1 taller.");
        }
        // Seguridad: Si intentan crearme diciendo que entregó -4 talleres o cero, saco error.
        
        this.cantidadTalleres = cantidadTalleres;
    }

    public int getCantidadTalleres() {
        return cantidadTalleres;
    }

    public void setCantidadTalleres(int cantidadTalleres) {
        if (cantidadTalleres <= 0) {
            throw new IllegalArgumentException("Debe haber al menos 1 taller.");
        }
        this.cantidadTalleres = cantidadTalleres;
    }
    // Getters y Setters normales de seguridad que ya conocemos.

    @Override
    public String nombre() {
        return getNombre();
    }
    // Regla 1 cumplida. (Papá, dime mi nombre).

    @Override
    public String categoria() {
        return "Trabajo en clase";
    }
    // Regla 2 cumplida.

    @Override
    public double calcular(double valor) {
    // Regla 3: El momento de la calculadora (donde ocurre la acción cuando das click en la web). "valor" es la nota entre 0 y 5.
        
        double resultado = aplicarPorcentaje(valor);
        // Primer paso: ¡Papá! Hazme la primera matemática. Si me mandaron un 5.0, conviértelo a 1.5. Esa es mi nota "limpia".

        if (cantidadTalleres < 3) {
            resultado -= 0.10; // penalización por pocos talleres
            // La trampa del Taller. Si en sus características guardó que apenas entregaste 1 o 2 talleres... ¡te quita 0.10 a tu nota limpia!
        }
        
        return Math.max(resultado, 0); 
        // ¿Qué pasa si te quitaron puntos y la resta dio en números negativos (ejemplo -0.05)? Math.max asegura escoger el número más grande entre tu nota afectada y 0. Nadie puede tener menos de CERO puntos. ¡No le debes puntos al profesor!
    }

    @Override
    public String etiqueta() {
    // La regla regalada, re-hecha a nuestro modo.
        
        String aviso = cantidadTalleres < 3 ? " ⚠ penalización aplicada" : "";
        // Truco en una línea (Operador Ternario). Significa: "Si se entregaron menos de 3 talleres, escribe el aviso de Advertencia. Si no, déjalo en blanco".
        
        return "Promedio de " + cantidadTalleres + " taller(es)" + aviso + ": ";
        // Arma la frase final como "Promedio de 2 taller(es) ⚠ penalización aplicada: " que es lo que lees en la pantalla de la web de color negro al final.
    }
}
```
