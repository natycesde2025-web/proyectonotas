# 📖 Explicación línea a línea: `CalculosPredefinidos.java`

*Este no es ningún Padre, Hijo ni contrato. Es la estantería o lista de menú donde creamos las configuraciones y las dejamos listas para que la página web no tenga que hacer el trabajo manual.*

```java
package com.example.notas;

import java.util.List;
// Llama a una herramienta especial de Java que sabe crear "Listas", parecido a una hoja de supermercado.

/**
 * Clase "repositorio" o catálogo que provee los cálculos disponibles en la aplicación.
 * - Devuelve una lista inmutable (List.of) para proteger los datos internos.
 * - La UI trabaja contra la interfaz ICalculo, no contra las clases concretas.
 * - Aquí se instancian todas las variantes de cada tipo de corte.
 */
public class CalculosPredefinidos {

    private CalculosPredefinidos() {
        // Clase utilitaria, no se debe instanciar
    }
    // "Nadie puede decirle a este archivo 'crea un nuevo catálogo en memoria'". Bloqueado con 'private'. Es una simple estantería a la que hay que pedirle lo que contiene.

    /**
     * Retorna la lista inmutable de todos los cálculos disponibles en el sistema.
     */
    public static List<ICalculo> obtener() {
    // La herramienta mágica. 'public' para usarla donde sea. 'static' es su verdadera magia: significa "Puedes llamar esto sin tener que crear o usar 'new', simplemente arráncalo de la nada llamando el archivo".
    // ¿Y qué devuelve este bloque lógico? Retorna a quien lo haya invocado una Lista (List) que contiene por dentro exclusivamente las cosas de papel 'ICalculo'.

        return List.of(
        // 'List.of()' dice "Construye una cajita de lista que jamás en la vida se reescribirá, es inamovible de los tiempos". Si alguien en el futuro quisiera inventar un "Calculo Falso de hackeo" este 'List.of' se lo impide. Todo para seguridad de que los porcentajes no cambian.
            
            // ── Parciales ────
            new CalculoParcial(0.0),   
            // Creamos ('new') y agregamos a la estantería el primer Hijo Parcial, pasando '0.0' al bono (Parcial estándar sin bonificación)
            new CalculoParcial(0.20),  
            // Se le suma al menú otro Parcial, este le pasamos 0.20, creando el "Parcial con bonificación de 0.20 pts"

            // ── Talleres ─────
            new CalculoTaller(3),      
            // Instancia el Hijo Taller. Le decimos "3", es decir, 3 talleres entregados (sin penalización)
            new CalculoTaller(2),      
            // Instancia del Taller. Este le decimos "2", lo cual internamente disparará el (con penalización).

            // ── Proyectos ────
            new CalculoProyecto(true), 
            // Hijo final instanciado. Pasa palanca "true" = Proyecto entregado a tiempo. Sin penalización.
            new CalculoProyecto(false) 
            // Mismo hijo instanciado. Pero pasamos la palanca "false" = Proyecto entregado con retraso (-10%).
        );
        // Todo eso empaquetado y mandadito de vuelta hacia donde se usó.
    }
}
```
