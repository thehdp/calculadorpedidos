---
name: repa-web-celular
description: "Reglas de celular primero para las webs de Alberto: anchos a probar, tablas a tarjetas, grillas, botones en celular, navegación, iOS. Usar al crear o cambiar cualquier pantalla web."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-celular). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Celular primero, y en la compu a todo el ancho

**Toda página nueva se ve bien en celular Y en compu desde el primer día.** El error de siempre: se arma a medida de celular y en un monitor queda una columna angosta pegada a la izquierda, o los bloques "tirados" sin centrar. Eso es un defecto, no un detalle. Las reglas de abajo son obligatorias para toda página, bloque o componente nuevo.

## Ancho en compu (obligatorio)

- **Un solo contenedor de página, centrado, en el layout compartido** (nunca copiado página por página). Medida de referencia: **70 % del ancho de la pantalla, con piso de 720 px y tope de 1400 px**, y un margen lateral que crece con la pantalla:
  ```css
  :root { --gutter: clamp(16px, 4vw, 48px); }
  .contenedor {
    inline-size: min(100% - 2 * var(--gutter), max(70vw, 720px), 1400px);
    margin-inline: auto;            /* centrado, nunca pegado a la izquierda */
  }
  ```
  En un celular ocupa todo el ancho menos el margen; en un monitor de 1440 px, ~1000 px; en uno de 1920 px, ~1340 px.
- **Todo bloque va dentro del contenedor y centrado** (`margin-inline: auto`). Los fondos y franjas de color van de borde a borde de la pantalla, y el contenido va adentro, centrado. Prohibido alinear bloques con `float`, `margin-right: auto` suelto o un `max-width` de celular (360, 390, 480 px) como ancho de toda la página.
- **Páginas de lectura** (ayuda, preguntas frecuentes, términos, privacidad, contacto): el texto no pasa de ~75 caracteres por línea (`max-inline-size: 75ch`) pero **la página no queda como una columna sola en el medio de un monitor vacío**. En compu se usa el ancho: índice o menú lateral fijo a la izquierda y texto a la derecha, o tarjetas en 2 o 3 columnas. Letra más grande en compu (`font-size: clamp(16px, 0.9rem + 0.3vw, 19px)`).
- **Listados, tarjetas y paneles**: grilla que se acomoda sola, `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr))`, para que sean 1 columna en celular, 2 en tablet y 3 o 4 en compu sin escribir cada caso. Tablas anchas, paneles y dashboards pueden usar hasta el tope de 1400 px.
- **Se diseña de celular hacia arriba** (estilos base para celular y `@media (min-width: 768px)`, `1024px`, `1440px` para agrandar) y se prueba en los dos extremos.
- Con Tailwind: contenedor `mx-auto w-full max-w-[1400px] px-4 md:px-8 lg:w-[70vw] lg:min-w-[720px]`; si se usa `container`, tiene que estar configurado con `center: true`.

## Cómo se comprueba (antes de dar algo por listo)

Capturas reales (no "debería") de **cada página nueva o cambiada** en **390, 768, 1024, 1440 y 1920 px** (más 2560 si es un panel). Pasa si, en 1024 px o más:
1. El contenido principal ocupa **al menos 60 %** del ancho de la ventana (salvo el texto de lectura, que va en su columna dentro de una página que usa el ancho con índice o tarjetas).
2. El margen izquierdo y el derecho del contenedor son **iguales** (± 2 px): está centrado.
3. No hay scroll horizontal ni nada cortado, en ningún ancho.

Para revisar una web ya hecha y adaptarla entera, usá `ADAPTAR-A-COMPUTADORA.md` (está en esta misma carpeta).

## Reglas de celular

- Lo uso sobre todo desde el celular. Probá en 320, 390 y 430 px, con el celular acostado, en tablet (768) y en compu (1024 y 1440 px). En ninguno puede haber scroll horizontal (`scrollWidth ≤ clientWidth`) ni nada cortado. Lo que se arregla en una vista se prueba en la otra.
- Probá con datos largos (nombres, emails, varios ítems) y con la pantalla vacía.
- Tablas: en celular pasan a tarjetas; las anchas van dentro de un contenedor con scroll propio. Las etiquetas largas parten en varias líneas.
- Estilos por vista con `@media`; nunca `style=` en línea sobre celdas o botones.
- Grillas con `repeat(N, minmax(0, 1fr))` (nunca `1fr` a secas) y `min-inline-size: 0` en los hijos. Textos largos con `overflow-wrap`, sin cortar palabras. Elementos lado a lado con `gap` explícito; si no entran, se apilan.
- En celular, navegación en barra inferior (respetando `safe-area-inset`); en compu, barra lateral. Formularios largos por pasos o secciones plegables, con el botón principal siempre visible.
- Grupos de botones en celular: grilla de 2 columnas, la acción principal arriba a todo el ancho, el resto de a dos con el mismo tamaño, separación de 10 px. Si queda uno solo, ocupa todo el ancho. La acción principal al alcance del pulgar. Una barra fija nunca tapa el pie.
- Campos con letra de 16 px o más (evita el zoom de iOS). En iOS, `select` en lugar de `datalist`.
- Claro y oscuro según el sistema, salvo que la marca diga otra cosa.
