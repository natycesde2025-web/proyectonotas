# 📖 Explicación línea a línea: `Calculo.java`

*Esta es la receta principal para hacer matemáticas. Es abstracta, significa que no funciona sola, funciona "prestándole" su código a los demás. ¡Ahorra escribir lo mismo una y otra vez!*

```java
package com.example.notas;
// Aquí vivimos, en la carpeta de notas.

public abstract class Calculo {
// 'public' para que todos lo usen. 'abstract' es lo más importante: Significa "Yo soy una plantilla incompleta, nadie puede usarme a mí directamente, tienen que usar a mis hijos (los cálculos de verdad)".

    private String nombre;
    private double porcentaje; // valor entre 0 y 1, ej: 0.30 = 30%
    // Estas son las "características". Cada nota tendrá un nombre ("Parcial") y cuánto vale ("0.30"). Usamos 'private' para que NINGÚN archivo malintencionado pueda cambiarnos el nombre o porcentaje desde afuera. Es por pura seguridad.

    public Calculo(String nombre, double porcentaje) {
    // Esto se llama 'Constructor'. Ocurre exactamente cuando "nace" o se crea una nota en la memoria de tu compu. Pide el nombre y el porcentaje para darle vida a la clase.

        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("El nombre no puede estar vacío.");
        }
        // Validación de seguridad. Si alguien intenta crear una nota como vacía, manda el comando 'throw' que es literalmente "LANZA un error en la pantalla" y frena el programa.

        if (porcentaje <= 0 || porcentaje > 1) {
            throw new IllegalArgumentException("El porcentaje debe estar entre 0 y 1 (exclusivo).");
        }
        // La misma validación. No puedes crear un parcial que valga 200% ni -5%.

        this.nombre = nombre;
        this.porcentaje = porcentaje;
        // Si sobrevivimos a las alarmas, guarda los datos que recibió y los mete en sus variables privadas (el 'this' significa "mi nombre es igual al nombre que me acaban de mandar").
    }

    // ─── Getters ─────────────────────────
    // Como las variables eran 'private' y nadie fuera de esta casa puede tocarlas, la única forma en que otro código se entere de cómo me llamo, es que yo le responda.

    public String getNombre() {
        return nombre;
    }
    // "Hola código, si quieres mi nombre usa .getNombre() y te lo presto".

    public double getPorcentaje() {
        return porcentaje;
    }
    // "Aquí tienes mi porcentaje prestado".

    // ─── Setters con validación ──────────
    // Permiten "cambiar" los valores si nos dejan, prestandosé pero con seguridad.

    public void setNombre(String nombre) {
        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("El nombre no puede estar vacío.");
        }
        this.nombre = nombre;
    }
    // "Puedes cambiar mi nombre, pero antes paso el control de seguridad para asegurarme que no mandes texto vacío".

    public void setPorcentaje(double porcentaje) {
        if (porcentaje <= 0 || porcentaje > 1) {
            throw new IllegalArgumentException("El porcentaje debe estar entre 0 y 1.");
        }
        this.porcentaje = porcentaje;
    }

    // ─── Comportamiento común reutilizable ────

    protected double aplicarPorcentaje(double nota) {
        return nota * porcentaje;
    }
    // Ojo con 'protected': significa que solo los hijos que hereden pueden usar esto. ¿Qué hace? Magia simple: agarra la nota (digamos 4.0), la multiplica por el porcentaje que la clase tiene guardado (0.30) y pum, te escupe 1.2. Lo escriben acá para no escribir esta multiplicación 3 veces diferentes.

    protected String formatearResultado(double resultado) {
        return String.format("%.2f / %.0f%%", resultado, porcentaje * 100);
    }
    // Agarra feos números matemáticos como "1.2345" y "0.3" y devuelve un texto hermoso que los usuarios normales puedan leer como: "1.23 / 30%".
}
```
