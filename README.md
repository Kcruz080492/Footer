¡Recordatorio breve antes de pasar a código!
En Figma ya plasmamos el footer de la home: 4 columnas consistentes, una variante con redes sociales, espaciados regulares y una paleta tipográfica/color coherente. Ese trabajo visual no es “decoración”; es la especificación que guiará la maquetación en HTML y CSS.

Por qué importa diseñar bien antes de codificar

Tipografía: define jerarquía (título/enlace), legibilidad y ritmo de lectura. Un set tipográfico claro reduce reglas CSS y evita inconsistencias.

Color: actúa como “tokens” (primario, texto, fondo, hover). A nivel código se vuelven variables CSS para mantener coherencia y facilitar cambios globales.

Maquetación (espaciados, alineaciones, grid): lo que ajustaste con Auto Layout (dirección, gap, padding) se traducirá 1:1 a Flexbox (ejes, gap) y CSS Grid (columnas/filas).

Componentización: el bloque de columna y la variante social son componentes reutilizables; en código serán clases reutilizables y/o componentes (si usamos un framework después).

Accesibilidad y contraste: las decisiones de color/tamaño deben pasar a código con estados de foco/hover y contrastes válidos.

Cómo se traduce a código (mapa mental rápido)

Frame/Auto Layout → <footer>+contenedores (display:flex o grid, gap, padding).

Estilos del sistema → variables CSS (--color-…, --espacio-…).

Íconos → SVG (por archivo o inline para controlar color con currentColor).

Guías de espaciado → valores consistentes (p. ej., escala de 8px) replicados en CSS.

Lo que empezamos a ver ahora (repaso + siguiente nivel)

Flexbox para ordenar en una dimensión: distribuir columnas, alinear y espaciar elementos del footer.

CSS Grid para diseñar dos dimensiones: 4 columnas fijas que responden a 2 y 1 columna según breakpoints (desktop → tablet → móvil).

Mobile-first: empezamos simples y escalamos con media queries.

Variables CSS: tipografía, color y espaciados del diseño como fuente única de verdad.

Con esto, el salto de Figma a HTML/CSS será directo: lo que ves en el prototipo es exactamente lo que declaras en la maquetación con Flexbox/Grid, manteniendo tipografías, colores y espaciados tal como los definiste.
