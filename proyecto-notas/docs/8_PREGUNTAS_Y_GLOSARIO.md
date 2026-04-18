# 💡 Preguntas Frecuentes, Defensa del Código y Glosario "Para Dummies"

Este documento es tu "Escudo de Defensa" para presentar el proyecto. Si un profesor o compañero te hace una pregunta difícil sobre por qué el código está escrito de cierta manera, aquí encontrarás la explicación simple y con analogías.

---

## 🙋‍♂️ Sección 1: Preguntas / Defensa del Código

**1. ¿Por qué usas `throw new IllegalArgumentException(...)` en tus clases?**
**Respuesta "Dummie":** Es un sistema de seguridad tipo "Fallar Rápido" (Fail-fast). Evita que se creen notas "rotas" (ej: un parcial con nombre vacío o que valga un 200%). El `throw` detiene el programa en seco al instante y lanza esa alarma en texto antes de que la mala información rompa la base de datos más adelante. Es protección y encapsulamiento puro.

**2. ¿Para qué pusiste el modificador `protected` en el método `aplicarPorcentaje()` de la clase Calculo?**
**Respuesta "Dummie":** Piensa en el código como un restaurante. `Public` es el salón y todo el mundo entra. `Private` es la caja fuerte del dueño. `Protected` es **La Cocina**. Ese método matemático es exclusivo para que mis clases "Hijas" (Taller, Parcial) lo usen internamente, pero protege a la matemática para que nadie externo (como la pantalla web) pueda invocarlo e inyectar datos sucios. 

**3. Cuando un hijo (como CalculoParcial) usa la palabra `super("Parcial", 0.30)`, ¿qué está pasando?**
**Respuesta "Dummie":** `super()` significa "Llama al Padre". Como la clase padre (`Calculo.java`) obliga a que le den un nombre y un peso para poder existir, el hijo invoca a su papá (`super`) y le sube el texto "Parcial" y "0.30". De esta forma el padre guarda los datos y el hijo se ahorra tener que escribir la lógica de guardado y seguridad otra vez.

**4. ¿Por qué le pusieron una 'I' mayúscula al archivo `ICalculo`?**
**Respuesta "Dummie":** Es una convención internacional de programación. La 'I' significa Interface (Interfaz). Al ver la letra, cualquier programador sabe al instante que el archivo es solo un "Contrato de reglas vacío" y no código matemático real. Además, libera la palabra bonita `Calculo` para usarla en la clase padre principal sin que choquen los nombres.

**5. Todos esos `import com.vaadin...` arriba de SimuladorView, ¿de dónde salen?**
**Respuesta "Dummie":** Son referencias a una bodega inmensa en internet. Como yo no programé desde cero cómo se dibuja un botón en la pantalla pixel por pixel, estas líneas le dicen a mi programa: *"Ve a la tienda de Maven, busca en las librerías prefabricadas de Vaadin y saca el código para usar el Lego llamado Button"*.

**6. ¿Qué es exactamente el `ComboBox<ICalculo>`?**
**Respuesta "Dummie":** Es el menú desplegable de la web. Y ese `<ICalculo>` a su lado es un guardián de seguridad (Genéricos). Le dice a la caja que tiene estrictamente prohibido aceptar texto normal o números. Solo puede meter adentro de su lista a objetos de Java que hayan firmado el contrato `ICalculo`.

**7. ¿Qué hace ese `@Override` que aparece encima de calcular() o nombre()?**
**Respuesta "Dummie":** Significa "Sobreescritura". Es como decirle a Java: *"Sé que mi papá (o mi contrato) ya tenía una instrucción para esto, pero ignórala. Voy a sobreescribir las reglas aquí mismo y hacerlo a mi propio estilo"*. Permite que el cálculo del Taller se comporte distinto al del Proyecto aunque se llamen igual.

**8. ¿Por qué usamos tantos `getters` y `setters` en vez de simplemente dejar sacar la variable?**
**Respuesta "Dummie":** Mantienen el "Encapsulamiento". Si las variables son la casa principal, los *getters* o *setters* son la puerta con el guarda de seguridad. El guardia interroga: "¿La nota no es negativa? Ok, pásala". Si no existieran, cualquiera metería valores que romperían el sistema.

---

## 📚 Sección 2: Glosario de POO para "Dummies"

Si vas a explicar POO (Programación Orientada a Objetos), usa estos conceptos masticados:

*   **Clase:** Es un **Molde de galletas** o un plano arquitectónico. No se puede comer ni vivir en él, solo sirve como plantilla para crear cosas a futuro. *(Ej: CalculoParcial.java)*.
*   **Objeto / Instancia:** Es la **galleta ya horneada** o la casa ya construida. Entra a la existencia cuando usas la palabra `new` y ocupa espacio real en la computadora. *(Ej: `new CalculoParcial(0.20)`).*
*   **Herencia (`extends`):** Como la genética en la vida real. Un hijo copia y hereda todas las funciones, dinero y apellidos de su padre sin tener que trabajar por ellas. Le ahorra código al programador.
*   **Clase Abstracta / Padre (`abstract`):** Es un molde que a propósito fue dejado "incompleto". Una clase abstracta JAMÁS puede convertirse en un objeto (jamás se le puede hacer `new`). Es un Padre fantasma que solo existe para heredarle sus herramientas a sus hijos. *(Ej: Calculo.java).*
*   **Subclase / Hijo:** Es la clase concreta y trabajadora que hereda de una clase abstracta, y finaliza el trabajo que su padre dejó a medias. *(Ej: CalculoTaller.java).*
*   **Constructor:** El "Acta de Nacimiento" o el hospital de un objeto. Es aquel bloque de código inicial que determina qué valores obligatorios necesita la clase para poder arrancar su existencia sin explotar.
*   **Interfaz (`interface`):** Un contrato legal en blanco. No tiene nada de código que funcione, solo tiene "obligaciones" listadas (Regla 1, Regla 2). Si decides firmar con `implements`, estás obligado jurídicamente por Java a programar adentro de tu clase todas las reglas que dictaba la interfaz.
*   **Polimorfismo:** Del griego "Múltiples formas". Es la magia definitiva. Permite tratar a objetos diferentes echándolos a todos en el mismo saco. Tu botón `Calcular()` no sabe si está operando un Taller, un Proyecto madrugador o un Parcial bonificado. Trata a todos bajo el mismo título global (`ICalculo`) y sabe que si le oprime el botón rojo (el método `calcular()`), cada objeto hará lo suyo individualmente sin fallar. ¡Un mismo enchufe para distintos electrodomésticos!
*   **Encapsulamiento:** Ocultar las tripas del sistema. Poner las variables internas como `private` (privadas) y usar validaciones para que la gente del exterior (la UI) solo vea botones amigables y no estropee los engranajes.
