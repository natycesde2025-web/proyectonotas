# 📖 Explicación línea a línea: `ICalculo.java`

*Este archivo es la "regla general" o el contrato que todos los cálculos deben seguir. ¡Aquí no se hacen cálculos reales, solo promesas!*

```java
package com.example.notas;
// Esto es como la "dirección" de tu archivo. Le dice a Java en qué carpeta vive este código.

/**
 * Interfaz que define el contrato común para todos los tipos de cálculo de notas.
 * Toda subclase DEBE implementar estos métodos.
 */
// Los textos entre /** y */ son comentarios. Java no los lee, sirven para que los humanos dejen notitas explicando qué hace el código.

public interface ICalculo {
// 'public' significa que cualquier otro archivo puede ver este contrato.
// 'interface' es la palabra clave. No es una clase normal, es una "plantilla de reglas vacía". Todas las interfaces suelen empezar con la letra 'I'.

    /** Retorna el nombre del tipo de corte (ej: "Parcial", "Taller") */
    String nombre();
    // Regla 1: Quien firme este contrato está obligado a crear un código que devuelva ('String', o sea, un texto) diciendo su nombre. Fíjate que no tiene cuerpo { } porque aquí no se resuelve CÓMO hacerlo, solo QUÉ hacer.

    /** Retorna la categoría educativa del corte */
    String categoria();
    // Regla 2: Obligatorio devolver un texto diciendo en qué categoría cae (ej. Examen escrito).

    /** Realiza el cálculo de la nota ponderada dado un valor de entrada */
    double calcular(double valor);
    // Regla 3: El corazón del contrato. Obliga a que puedas recibir una nota (ejemplo 4.5, eso es el 'double valor') y el programa devuelva otra nota ya calculada ('double' al principio significa que devolverá un número con decimales).

    /** Etiqueta descriptiva para mostrar en la UI. Tiene implementación por defecto. */
    default String etiqueta() {
    // A veces quieres dar una regla, pero darle un "regalo predeterminado" a quien la firme. 'default' permite que escribamos código de verdad dentro de una interfaz.
        
        return "Nota obtenida en " + nombre() + ": ";
        // Devuelve el texto "Nota obtenida en " seguido por la Regla 1 (El nombre que el archivo le haya puesto). O sea, si se llama Parcial dirá "Nota obtenida en Parcial: ".
    }
}
// La llave que cierra y termina nuestro contrato.
```
