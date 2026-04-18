# 📖 Explicación línea a línea: `SimuladorView.java`

*Y finalmente la magia de **Vaadin**. Esto no es matemáticas rudas, es la interfaz. Es donde se construyen los bloquecitos blancos, botones celestes, el cuadro gris lateral que ves en el navegador.*

```java
package com.example.notas;

// ... muchos 'import'. Esto le dice a Java: "Necesito alquilar todas estas herramientas y botones hermosos de Vaadin". (Y aquí importamos también List).

@PageTitle("Simulador de Notas")
// Le dice al navegador de internet: Oye, en la extra-pestaña de arriba del navegador quiero que se lea "Simulador de Notas".
@Route("notas")
// Esencia de la web: Si el usuario escribe 'http://localhost:8080/notas', el servidor leerá esto y sabrá redirigirlo directo hacia esta pantalla.

public class SimuladorView extends VerticalLayout {
// 'class' y 'extends VerticalLayout'. Vertical Layout de Vaadin significa: "Voy a meter piezas en mi tela y quiero que automáticamente se posicionen como panqueques una verticalmente sobre la otra en fila hacia abajo".

    public SimuladorView() {
    // Al 'armarse' mágicamente nuestra interfaz de usuario por primera vez se llamarán estos detalles. Este es al Constructor:

        // Trae los cálculos del menú que explicamos antes... ¡Llama a The Estantería!
        List<ICalculo> calculos = CalculosPredefinidos.obtener();

        // ── Creando fichas LEGO a la mesa para armar ──
        
        H2 titulo = new H2("🎓 Simulador de Notas");
        // Título Cabezón Negro de Letra Grande ('Heading 2' Html)
        
        ComboBox<ICalculo> comboBox = new ComboBox<>("Selecciona el tipo de corte");
        comboBox.setItems(calculos); 
        // ¡Magia loca! La caja desplegable de Vaadin de por sí no sabe de matemáticas y listas. Solo decimos ".setItems" y le aventamos el Catálogo entero del ICalculo y ella solita dibuja todas las opciones.
        
        comboBox.setItemLabelGenerator(c -> c.nombre() + " – " + c.etiqueta().replace(": ", ""));
        // ¿Cómo sabe qué escribir si cada papel listado no es puro texto? Usamos una 'función flecha (Lambda)'. Básicamente dice: "Pasa por cada Item (c) de la lista, y de su texto muestra el nombre(), luego un guión medio ' – ', luego muestra la etiqueta() pero quítale los dos puntos finales que tiene en el archivo!". Esto es lo que produce lo que lee el usuario.

        comboBox.setWidth("380px");
        comboBox.setPlaceholder("Elige un corte..."); // Texto fantasma decorativo.

        // Crea texto de ayuda.
        Span etiquetaHelper = new Span("← Selecciona un corte para ver el detalle.");
        etiquetaHelper.getStyle().set("color", "var(--lumo-secondary-text-color)"); // Pinta de gris de Vaadin
        etiquetaHelper.getStyle().set("font-style", "italic"); // Cursiva.

        // Cajita para meter tu propio número
        NumberField campoNota = new NumberField("Ingresa tu nota (0.0 – 5.0)");
        campoNota.setMin(0); // Máximo y mínimos protegidos
        campoNota.setMax(5);
        campoNota.setStep(0.1); // Solo de decimal a decimal. 0.1
        campoNota.setWidth("300px");
        campoNota.setPlaceholder("Ej: 4.5");

        // El texto que luego mostrará si fuiste un desastre y no te alcanzó
        Paragraph resultado = new Paragraph();
        resultado.getStyle().set("font-weight", "bold"); // Tipo texto oscuro negrita
        resultado.getStyle().set("color", "var(--lumo-primary-text-color)");

        // ¡El Botón Celeste!
        Button btnCalcular = new Button("Calcular", e -> {
        // En "e -> {" Vaadin le dice: "Y cuando ocurra el clíck del ratón ('e' = evento), ejecuta obligatoriamente esto hacia dentro":

            ICalculo seleccionado = comboBox.getValue(); // Agarra lo seleccionado arriba
            Double nota = campoNota.getValue();          // Agarra la nota escrita

            // --- Reglas de "Mala Praxis" ---
            if (seleccionado == null) {
                mostrarError("⚠️ Debes seleccionar un tipo de corte primero.");
                return; // el return te 'saca' de la validación cortándola, para que no haga matemáticas rotas y pete el navegador de un error en rojo feísimo en la pantalla del fondo.
            }
            if (nota == null) {
                mostrarError("⚠️ Ingresa una nota antes de calcular.");
                return;
            }
            if (nota < 0 || nota > 5) {
                mostrarError("⚠️ La nota debe estar entre 0.0 y 5.0.");
                return;
            }

            // Matemática pura. Ya agarramos a Papá / Hijo.
            double notaFinal = seleccionado.calcular(nota);
            // El 'Seleccionado' no se sabe si es un taller o parcial o proyecto, no importa y no le interesa (Polimorfismos). ¡Esa es la belleza!. Solo sabe que sigue Regla 3 ICalculo (calcular).

            // Pinta la información que sale del `calcular()` en el Párrafo 'resultado'.
            resultado.setText(
                seleccionado.etiqueta() 
                + String.format("%.2f pts", notaFinal) 
                + "   |   Categoría: " + seleccionado.categoria()
            );
        });
        btnCalcular.addThemeVariants(ButtonVariant.LUMO_PRIMARY); // Le pone el colorcito base celeste

        // ¿Qué le pasa a la etiqueta helper si tú escoges un elemento nuevo desplegable?
        comboBox.addValueChangeListener(e -> {
            ICalculo seleccionado = e.getValue();
            if (seleccionado != null) {
                etiquetaHelper.setText("📌 " + seleccionado.etiqueta() + "..."); // Se actualiza viva y limpia rastros anteriores si cambia.
                resultado.setText(""); // Borra resultados viejos.
            }
        });

        // "La orden final": Todo lo construido atrás está en el aire... con '.add()' lo enchufo en la página para que de verdad el monitor lo pinte al humano.
        add(titulo, comboBox, etiquetaHelper, campoNota, btnCalcular, resultado);
        
        // Unos retoques de espacio de diseñador para que no luzca gordo y feo.
        setSpacing(true);
        setPadding(true);
        setMaxWidth("600px");
    }

    /** Muestra una notificación de error tipo WARNING en la UI */
    private void mostrarError(String mensaje) {
        Notification notif = Notification.show(mensaje, 3000, Notification.Position.MIDDLE);
        // Despliega ventanita 'Toast' con texto de error en el medio que desaparece a los 3000 milisegundos (3 segundos).
        notif.addThemeVariants(NotificationVariant.LUMO_WARNING); // La pinta amarillo warning de Vaadin.
    }
}
```
