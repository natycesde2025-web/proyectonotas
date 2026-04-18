# 📁 Guía de Carpetas y Archivos del Proyecto

Como combinamos tu código de la universidad con el código base de la plataforma **Vaadin + Spring Boot**, ahora tienes varias carpetas nuevas que antes no veías. 

Aquí tienes una guía súper sencilla para entender **qué es tuyo y qué es de Vaadin**. 

Todo tu proyecto vive ahora dentro de la ruta `notas/app/app/`. Esto es lo que encontrarás allá adentro:

---

## 1. El corazón del proyecto y tu código: `src/`
Esta es la carpeta principal de todo programador Java (significa *Source* o código fuente). Se divide en dos:

### 🔹 `src/main/java/com/example/`
Aquí están las instrucciones de código reales:
*   **`Application.java`** *(Creado por Vaadin)*: Es el botón de encendido del programa. Tiene el `public static void main` que arranca todo tu sitio web. No necesitas modificarlo.
*   **`/base/ui/MainLayout.java`** *(Creado por Vaadin)*: Es el código que dibuja el "Esqueleto" de tu página web (el panel izquierdo azul, el menú superior, etc). Aquí modificamos para agregar el botón de tu simulador.
*   **`/notas/`** *(🔥 ¡TU CÓDIGO!)*: Es donde está el 100% del código de la universidad que revisamos. Los objetos matemáticos (`Calculo.java`, `CalculoParcial.java`, etc.) y la vista que el usuario toca (`SimuladorView.java`).

### 🔹 `src/main/resources/`
Aquí no va código matemático de Java, sino la parte "estética" o la configuración del servidor:
*   **`application.properties`** *(Vaadin/Spring)*: Permite configurar opciones del servidor, por ejemplo, cambiar el puerto 8080 a otro número si quieres.
*   **`/META-INF/resources/`** *(Vaadin)*: ¡Aquí viven los iconos pequeños en `.svg` y los archivos de diseño visual (`styles.css`) por si alguna vez quieres cambiar colores globales de tu web!

---

## 2. Los archivos de Construcción (Maven)

El código Java no se puede subir a internet tal cual, primero tiene que ser "construido" y las librerías necesitan descargarse. De eso se encargan estos archivos:

*   **`pom.xml`** *(Súper importante)*: Es la "lista de compras". Aquí están escritas todas las librerías que internet debe descargar y enchufar en tu proyecto (como Vaadin Core, Spring Boot, etc.). 
*   **`mvnw` y `mvnw.cmd`**: Son archivos ejecutables de Maven. Es lo que usamos cuando escribimos en la terminal `.\mvnw spring-boot:run`. Se encargan de empaquetar y poner a correr tu web sin que tú tengas que instalar nada manualmente.
*   **`.mvn/`**: Carpeta oculta con ajustes de ayuda para los scripts de arriba. ¡No la toques!

---

## 3. Preparación de servidores

Archivos extra generados por si la universidad o tu jefe te pide subir el proyecto a un servidor real (Amazon, Google Cloud, etc.).

*   **`Dockerfile`**: Es un manual de instrucciones para programas como Docker. Construye una "Caja virtual" para que tu proyecto funcione en cualquier computador del mundo exactamente igual que en el tuyo.
*   **`.gitignore`**: Cuando subes tu proyecto a GitHub, este archivo le dice a Git: *"Oye, por favor no subas los archivos basura de mi computador, sube solo el código fuente"*.

---

### Resumen Rápido:
*   Si el profesor pregunta por la lógica: Vas a `src/main/java/.../notas/`
*   Si quieres cambiar una librería o configuración técnica: Tocas el `pom.xml`.
*   Si quieres cambiar los bordes o la barra lateral estándar: Vas a `/base/ui/MainLayout.java`.
*   El resto de los archivos, Vaadin los hace por ti para que no tengas que ser un experto administrando servidores web.
