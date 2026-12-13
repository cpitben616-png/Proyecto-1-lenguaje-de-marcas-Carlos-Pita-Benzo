# Dragon Ball Secrets

## Descripción

Web temática de Dragon Ball donde se muestran personajes usando datos obtenidos de una API.

## API utilizada

API utilizada: Dragon Ball API  
https://dragonball-api.com/

Los datos obtenidos son: nombre, raza, género, Ki, Ki máximo, descripción, imagen y afiliación.

## Campos utilizados

| Campo | Tipo |
|---|---|
| name | Texto |
| ki | Texto |
| maxKi | Texto |
| race | Texto |
| gender | Texto |
| description | Texto largo |
| image | URL |
| affiliation | Texto |

## Páginas

- **index.html:** Página principal con información de la temática y contenido multimedia.
- **catalogo.html:** Lista de personajes.
- **fichas/:** Fichas con información completa de los personajes.
- **comparativa.html:** Comparación entre personajes.
- **sobre-los-datos.html:** Explicación de la API y ejemplo de JSON.
- **propuesta.html:** Formulario para añadir nuevos personajes.

## Decisiones de marcado

- Se han usado etiquetas semánticas como `<header>`, `<nav class="menu">`, `<main>` y `<footer class="footer">` para organizar la página.
- En las fichas se han usado campos separados para mostrar correctamente los datos de la API.
- El formulario usa diferentes controles según el tipo de información.

## Multimedia

Se incluye un sonido de carga de Ki de Dragon Ball dentro de `assets/media`.

## Validación

Las páginas han sido revisadas con el validador HTML del W3C y se han corregido los errores encontrados.
## Diseño CSS

El diseño se encuentra en un único fichero CSS externo (`style.css`) enlazado desde todas las páginas.

Se han utilizado variables CSS para definir una sola vez los colores, la tipografía y los espaciados principales.

La paleta de colores utilizada es:

- Naranja: color principal relacionado con Dragon Ball.
- Azul: utilizado en la cabecera y elementos destacados.
- Amarillo: utilizado para títulos y elementos importantes.
- Fondos oscuros para mejorar la visualización.

La tipografía utilizada es:

- Arial, Helvetica, sans-serif.

## Diseño adaptable

El diseño se ha realizado pensando primero en dispositivos móviles y después se ha adaptado a tablet y escritorio.

Se han utilizado puntos de ruptura para cambiar la distribución del contenido según el tamaño de pantalla.

La tabla comparativa se adapta a móviles mediante un contenedor con `overflow-x:auto`, permitiendo verla correctamente sin romper el diseño.

Las imágenes se adaptan al tamaño del contenedor mediante `max-width:100%` y `height:auto`.

## Modo oscuro

El sitio incluye un modo oscuro automático mediante la preferencia del sistema (`prefers-color-scheme`).

Los colores del texto y fondo se ajustan para mantener una buena legibilidad.

## Accesibilidad

Se han realizado mejoras de accesibilidad:

- Todas las imágenes tienen texto alternativo.
- Los elementos interactivos tienen un foco visible.
- Se han revisado los contrastes entre texto y fondo.
- El formulario incluye estados visuales para campos válidos e inválidos.
## Separación entre contenido y presentación

Separar el contenido HTML del diseño CSS ha permitido modificar el aspecto de toda la web desde un único archivo. Por ejemplo, al cambiar una variable de color principal en `style.css`, el cambio se aplica automáticamente en todas las páginas sin tener que modificar cada HTML.