# Geminis Gifts

Sitio web desarrollado como proyecto del curso de Desarrollo Web.

## Descripción del proyecto

Geminis Gifts es un sitio web de un emprendimiento de regalos originales, que ofrece tazas, medias, pijamas y ropa interior con diseños de diferentes personajes.

El objetivo del proyecto es desarrollar un sitio web responsive, con una navegación sencilla y una identidad visual propia.

## Tecnologías utilizadas

- HTML5.
- CSS3.
- Sass (SCSS).
- Flexbox.
- CSS Grid.
- Bootstrap 5.
- Bootstrap Icons.
- Google Fonts.
- Animate.css.
- Git y GitHub.

## Secciones del sitio

- **Inicio:** presentación de productos, categorías y beneficios de compra.
- **Productos:** catálogo de productos destacados.
- **Contacto:** formulario de consultas y atención al cliente.
- **Preguntas frecuentes:** preguntas y respuestas mediante un acordeón.
- **Referencias:** historia y características del emprendimiento.

## Características

- Diseño responsive con enfoque mobile first.
- Adaptación a dispositivos móviles, tablets y computadoras.
- Navegación mediante rutas relativas.
- Uso de etiquetas semánticas.
- Componentes de Bootstrap personalizados mediante SCSS.
- Identidad visual basada en una paleta de colores lilas y blancos.
- Uso de variables, mixins, nesting, operadores y extend.
- Organización de estilos mediante partials.
- Animaciones y transiciones CSS.
- Animación de entrada mediante Animate.css.
- Mascota flotante de atención al cliente.
- Control de versiones mediante Git y GitHub.

## Animaciones

Las imágenes de las categorías realizan un pequeño salto al pasar el mouse sobre ellas.

En la página de inicio se incorporó una mascota animada que permanece en la esquina inferior derecha al desplazarse por el sitio. Su animación de entrada se realiza mediante Animate.css y su movimiento continuo mediante keyframes.

El enlace de consulta por WhatsApp se encuentra pendiente de configurar con el número definitivo.

## Organización de SCSS

Los estilos se encuentran organizados dentro de la carpeta `scss`:

- `utilities/`: variables y mixins.
- `base/`: estilos generales y tipografía.
- `layout/`: estructura y distribución de las páginas.
- `components/`: estilos de los componentes.
- `main.scss`: archivo principal que conecta los partials mediante `@use`.

El archivo `styles/styles.css` se genera mediante la compilación de SCSS.

## Compilación de estilos

Para instalar Sass:

`npm install -g sass`

Para compilar los estilos:

`sass --no-source-map scss/main.scss styles/styles.css`

## Estado del proyecto

Preentrega 8 - Animaciones y full-responsive.

## Sitio web

Proyecto publicado mediante GitHub Pages.

https://jenniferpari.github.io/mi-regaleria-DesarrolloWeb/

## Autora

Jennifer Pari.