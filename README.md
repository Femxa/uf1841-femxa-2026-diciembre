# Examen práctico UF1841 · diciembre 2026

Maqueta la página web de alertas siguiendo el diseño esperado. Los archivos de partida son `index.html`, `style.css` y `warning.svg`.

## Criterios de evaluación

Cada criterio vale **0,7 puntos**. La parte práctica suma **7 puntos**.

1. Enlaza `style.css` desde `index.html`.
2. Cambia a Verdana el tipo de letra de todo el `body`.
3. En el primer párrafo, convierte «este enlace» en un enlace que abra la página de ayuda de Google en una nueva pestaña. [Página de ayuda de Google](https://support.google.com/faqs/answer/2952493?hl=es)
4. Usa una etiqueta semántica adecuada para dar importancia al texto entre signos de exclamación en cada alerta. Ejemplo de estructura `<etiqueta>¡Cuidado!</etiqueta>`.
5. Aplica a cada caja el color de fondo indicado en la tabla.
6. Cambia el tamaño de letra de cada caja a `1.2rem`.
7. Usa una propiedad CSS adecuada para separar el contenido del borde de cada caja. Evita usar `height` para crear esa separación.
8. Aplica a cada caja un borde izquierdo sólido de `8px` con el color indicado.
9. Deja una separación visual uniforme entre las cajas.
10. Usa `background-image` con el icono de peligro `warning.svg` y sitúalo en la esquina superior derecha de la caja amarilla.

## Colores

| Caja | Fondo | Borde izquierdo |
| --- | --- | --- |
| Roja | `#ffdddd` | `#f44336` |
| Verde | `#ddffdd` | `#04AA6D` |
| Azul | `#e7f3fe` | `#2196F3` |
| Amarilla | `#ffffcc` | `#ffeb3b` |

## Diseño esperado

![Cuatro cajas de alerta con un icono de peligro en la esquina superior derecha de la caja amarilla.](dise%C3%B1oEsperado.png)
