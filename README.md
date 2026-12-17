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

## Rúbrica de corrección

Cada fila corresponde al apartado del mismo número. Se otorgan **0,70 puntos** si el criterio se cumple por completo, **0,35 puntos** si se cumple la evidencia parcial indicada y **0 puntos** en los demás casos. El total del práctico es de **7 puntos**.

| Apartado | Evidencia para la puntuación completa | Evidencia para la puntuación parcial | IFCD0210 |
| --- | --- | --- | --- |
| 1. Hoja de estilos | El navegador carga `style.css` desde `index.html`. | El enlace a la hoja está declarado, pero un error de ruta impide cargarla. | CE1.6 |
| 2. Tipografía | Verdana es la primera familia de la tipografía aplicada al `body`. | Verdana se aplica a una parte de la página, pero falta la regla general. | CE1.4, CE1.6 |
| 3. Enlace | «este enlace» abre la página de ayuda de Google indicada en una pestaña nueva. | Hay un enlace en el primer párrafo y se cumple el destino o la apertura en una pestaña nueva. | CE1.4 |
| 4. Importancia semántica | El texto entre signos de exclamación tiene marcado semántico de importancia en las cuatro alertas. | El marcado semántico adecuado aparece en una, dos o tres alertas. | CE1.4 |
| 5. Fondos | Las cuatro cajas usan el color de fondo indicado para cada una. | Una, dos o tres cajas usan su color de fondo correcto. | CE1.4, CE1.6 |
| 6. Tamaño de letra | Las cuatro cajas aplican un tamaño de letra de `1.2rem`. | Una, dos o tres cajas aplican `1.2rem`. | CE1.4, CE1.6 |
| 7. Espacio interior | Las cuatro cajas tienen relleno que separa el contenido de los bordes. | El relleno correcto se aplica en una, dos o tres cajas. | CE1.6 |
| 8. Borde izquierdo | Las cuatro cajas tienen un borde izquierdo sólido de `8px` con su color correspondiente. | Una, dos o tres cajas cumplen el borde completo, o las cuatro tienen un borde izquierdo y comparten al menos dos de las tres características pedidas: grosor, estilo y color correspondiente. | CE1.6 |
| 9. Separación entre cajas | Los tres espacios entre cajas son visibles y uniformes. | Al menos uno de los espacios es visible, pero falta consistencia entre los tres. | CE1.6 |
| 10. Icono de peligro | `warning.svg` se carga como imagen de fondo y se ve en la esquina superior derecha de la caja amarilla. | El icono se carga como imagen de fondo de la caja amarilla, pero la posición es incorrecta. | CE1.4, CE1.6 |
| **Total** | **7,00 puntos** | | |

La corrección comprueba el resultado en el navegador y las técnicas indicadas en el enunciado en el código HTML y CSS.

Referencia curricular: [Real Decreto 1531/2011, anexo VIII, módulo MF0491_3](https://www.boe.es/buscar/doc.php?id=BOE-A-2011-19503), UF1841.
