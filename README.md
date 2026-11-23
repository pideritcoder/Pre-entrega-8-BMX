
# BMX - Libertad sobre ruedas

Proyecto de Desarrollo Web dedicado al BMX, su historia, sus disciplinas y su cultura deportiva.

## Entrega 7 - Arquitectura SCSS y refactorización completa

Este proyecto continúa el desarrollo del sitio BMX realizado en la Entrega 6 de Coderhouse.

El objetivo de la Entrega 7 es migrar los estilos CSS a SCSS, utilizando variables, mixins, parciales, nesting y el operador `&`.

Se conserva el diseño responsive, las cinco páginas HTML y los componentes de Bootstrap.

## Tecnologías

- HTML5
- CSS3
- SCSS (Sass)
- Bootstrap 5.3.3
- Google Fonts (Roboto)
- Git y GitHub

## Páginas

- Inicio
- Historia
- Freestyle
- Race
- Contacto

## Características

- Diseño responsive para dispositivos móviles y computadores.
- Barra de navegación adaptable.
- Carrusel de imágenes con Bootstrap.
- Tarjetas informativas.
- Acordeones interactivos.
- Formulario de contacto con validación HTML5.

## Estructura del proyecto

- `index.html`
- `pages/`
  - `historia.html`
  - `freestyle.html`
  - `race.html`
  - `contacto.html`
- `css/`
  - `style.css`
  - `style.css.map`
- `scss/`
  - `main.scss`
  - `utilities/`
    - `_variables.scss`
    - `_mixins.scss`
  - `base/`
    - `_tipografia.scss`
    - `_base.scss`
  - `layout/`
    - `_header.scss`
    - `_footer.scss`
    - `_nav.scss`
  - `components/`
    - `_buttons.scss`
    - `_cards.scss`
    - `_accordion.scss`
    - `_carousel.scss`
    - `_formulario.scss`
- `img/`
  - Imágenes del proyecto.
- `README.md`

## Sitio web publicado

https://pideritcoder.github.io/Pre-entrega-7-BMX/

## Repositorio de GitHub

https://github.com/pideritcoder/Pre-entrega-7-BMX

## Nota

El formulario de contacto es demostrativo.
No está conectado a un servidor para enviar mensajes.

La Entrega 7 utiliza como base el proyecto de la Entrega 6, conservando su historial de commits y su estructura HTML.
