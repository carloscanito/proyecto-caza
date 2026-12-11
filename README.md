# Armería El Monte - Proyecto Web HTML5 y CSS3

Página web informativa sobre equipamiento de caza mayor y menor, desarrollada exclusivamente con HTML5 y CSS3 sin uso de librerías ni frameworks externos.

## Estructura del proyecto
- `index.html`: Página principal (Landing page) con presentación, categorías y vídeo.
- `productos.html`: Catálogo completo con 20 productos en formato tarjeta (`display: flex`), 2 de ellos destacados, y una tabla comparativa de calibres.
- `detalle-rifle.html` y `detalle-visor.html`: Páginas de detalle de los 2 productos destacados con especificaciones, vídeo y enlaces oficiales externos.
- `contacto.html`: Formulario de contacto con validación mediante expresiones regulares (`pattern`) e indicadores visuales de estado en CSS (`:valid` / `:invalid`).
- `css/estilos.css`: Hoja de estilos única compartida por todas las páginas.
- `img/`: Carpeta destinada a las imágenes del sitio.

## Elementos originales incluidos
- Paleta de colores personalizada inspirada en el entorno cinegético (verde bosque, marrón cuero y tonos tierra).
- Validación dinámica en tiempo real tanto por campo individual como en el contenedor completo del formulario (`form:valid` / `form:invalid`).
- Botones interactivos de retorno superior con transición vertical (`translateY`).
