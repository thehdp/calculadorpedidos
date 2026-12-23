# Adaptar TODAS las páginas a la computadora (y dejarlas bien en el celular)

> **Para quién es este archivo:** se lo entrega Alberto a cualquier asistente (Claude Code u otro) cuando una web quedó con ancho de celular en la compu: contenido en una columna angosta pegada a la izquierda, bloques "tirados" sin centrar, o páginas que no aprovechan el monitor. Está completo: no hace falta leer nada más para hacer el trabajo. Todo en español rioplatense.

## Pedido

Revisá **todas las páginas, bloques y componentes** de este proyecto y hacé que se adapten a **celular y a computadora**. Hoy se ven al tamaño de un celular aunque la pantalla sea un monitor. Es un defecto, no una preferencia: se corrige en todo el sitio.

## Regla a cumplir (la medida de referencia)

1. **Un solo contenedor de página, centrado.** Ancho = **70 % de la pantalla, con piso de 720 px y tope de 1400 px**, con un margen lateral que crece con la pantalla:
   ```css
   :root { --gutter: clamp(16px, 4vw, 48px); }
   .contenedor {
     inline-size: min(100% - 2 * var(--gutter), max(70vw, 720px), 1400px);
     margin-inline: auto;
   }
   ```
   En celular ocupa todo el ancho menos el margen; en un monitor de 1440 px, ~1000 px; en uno de 1920 px, ~1340 px.
2. **Todo bloque va dentro de ese contenedor y centrado.** Los fondos y franjas de color van de borde a borde y el contenido va adentro, centrado. Prohibido: `float` para ubicar bloques, `margin-right: auto` suelto, `max-width` de celular (360, 390, 480 px) como ancho de toda la página, `text-align` o `justify-content` que tiren todo a la izquierda sin querer.
3. **Páginas de lectura** (ayuda, preguntas frecuentes, términos, privacidad, contacto): el texto no pasa de ~75 caracteres por línea (`max-inline-size: 75ch`), pero **la página no puede quedar como una sola columna en el medio de un monitor vacío**. En compu se aprovecha el ancho: índice o menú lateral fijo a la izquierda y el texto a la derecha, o tarjetas en 2 o 3 columnas. Letra algo más grande en compu: `font-size: clamp(16px, 0.9rem + 0.3vw, 19px)`.
4. **Listados y tarjetas:** `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr))` (1 columna en celular, 2 en tablet, 3 o 4 en compu, sin escribir cada caso). Tablas, paneles y dashboards pueden usar todo el tope de 1400 px. Grillas siempre con `minmax(0, 1fr)`, nunca `1fr` a secas, y `gap` explícito.
5. **De celular hacia arriba:** estilos base para celular y `@media (min-width: 768px)`, `1024px` y `1440px` para agrandar.
6. **En celular no se rompe nada:** sin scroll horizontal, nada cortado, botones tocables, letra de 16 px o más en los campos.
7. Con Tailwind: `mx-auto w-full max-w-[1400px] px-4 md:px-8 lg:w-[70vw] lg:min-w-[720px]`; si se usa `container`, configurarlo con `center: true`.

## Cómo trabajar (en este orden)

1. **Leé primero, no toques nada.** Sacá la lista de todas las rutas/páginas (menú, `sitemap`, carpeta de páginas) y de los componentes de layout (cabecera, pie, contenedor, secciones, tarjetas, formularios, tablas).
2. **Medí el problema** con el script de abajo, en las páginas de la lista, en 390, 768, 1024, 1440 y 1920 px. Guardá las capturas "antes".
3. **Arreglalo en el origen, una sola vez.** Creá o corregí el contenedor compartido en el layout (un componente o una clase global) y usalo en todas las páginas. No parchees página por página ni pongas anchos fijos en cada bloque: si hace falta tocar 30 páginas para centrar, el problema está en el layout compartido.
4. **Revisá los bloques sueltos** que no pasan por el layout (secciones propias, modales, pies, banners, tablas, formularios): que usen el contenedor, estén centrados y no tengan anchos de celular.
5. **Páginas de lectura:** aplicá la regla 3 (índice lateral o tarjetas), no solo agrandes el texto.
6. **Volvé a medir** con el mismo script y sacá las capturas "después". Todo lo que figura como problema tiene que quedar en verde, o explicado por qué no (por ejemplo, una página que es un login de una sola tarjeta).
7. **No cambies textos, datos ni funciones.** Esto es solo de diseño y ancho. Si ves otro problema, anotalo aparte.

## Cómo se comprueba

Para **cada página**, en **1024, 1440 y 1920 px** (y 2560 en paneles), tiene que pasar:
- El contenido ocupa **al menos 60 %** del ancho de la ventana.
- Los márgenes izquierdo y derecho son **iguales** (± 24 px): está centrado.
- **No hay scroll horizontal** en ningún ancho, incluidos 390 y 768 px.

Además mirá las capturas vos mismo (no alcanza con que el script diga "ok").

### Script de medición (`revisar-ancho.mjs`)

Necesita Playwright (si ya está instalado el navegador, no instales otro). Uso: `node revisar-ancho.mjs http://localhost:3000 / /contacto /ayuda /terminos`. Las capturas quedan en `capturas-ancho/`.

```js
import { chromium } from "playwright";
import { mkdirSync } from "node:fs";

const [base, ...rutas] = process.argv.slice(2);
if (!base || !rutas.length) {
  console.error("Uso: node revisar-ancho.mjs <url-base> <ruta> [<ruta> ...]");
  process.exit(2);
}
const ANCHOS = [390, 768, 1024, 1440, 1920];
mkdirSync("capturas-ancho", { recursive: true });
const b = await chromium.launch();
const p = await b.newPage();
let problemas = 0;

for (const ruta of rutas) {
  for (const w of ANCHOS) {
    await p.setViewportSize({ width: w, height: 900 });
    await p.goto(new URL(ruta, base).href, { waitUntil: "networkidle" });
    const m = await p.evaluate(() => {
      const W = document.documentElement.clientWidth;
      const hscroll = document.documentElement.scrollWidth > W + 1;
      // Caja que envuelve el contenido real: textos, imágenes, botones, campos y tablas visibles
      // (se ignoran los elementos fijos o pegajosos, como el botón de WhatsApp y las barras).
      const fijo = (e) => {
        for (let n = e; n && n !== document.body; n = n.parentElement) {
          const pos = getComputedStyle(n).position;
          if (pos === "fixed" || pos === "sticky") return true;
        }
        return false;
      };
      let izq = Infinity, der = -Infinity;
      for (const e of document.querySelectorAll("main p, main h1, main h2, main h3, main li, main td, main img, main button, main input, main a, p, h1, h2, h3, li")) {
        const r = e.getBoundingClientRect();
        const cs = getComputedStyle(e);
        if (r.width < 8 || r.height < 8 || cs.visibility === "hidden" || cs.display === "none" || fijo(e)) continue;
        izq = Math.min(izq, r.left);
        der = Math.max(der, r.right);
      }
      return { W, hscroll, izq: Math.round(izq), der: Math.round(W - der), uso: Math.round(((W - izq - (W - der)) / W) * 100) };
    });
    const falla = [];
    if (m.hscroll) falla.push("scroll horizontal");
    if (w >= 1024) {
      if (m.uso < 60) falla.push(`angosta (usa ${m.uso}% del ancho)`);
      if (Math.abs(m.izq - m.der) > 24) falla.push(`descentrada (izq ${m.izq}px / der ${m.der}px)`);
    }
    if (falla.length) problemas++;
    console.log(`${falla.length ? "✗" : "✓"} ${ruta} @${w}px  contenido ${m.uso}%  márgenes ${m.izq}/${m.der}px ${falla.join(" · ")}`);
    await p.screenshot({ path: `capturas-ancho/${ruta.replace(/\W+/g, "_") || "inicio"}-${w}.png`, fullPage: false });
  }
}
await b.close();
console.log(problemas ? `\n${problemas} combinación(es) con problemas` : "\nTodo en orden");
process.exit(problemas ? 1 : 0);
```

El script es una ayuda: si marca una página de lectura como "angosta", la solución no es estirar el texto, sino sumar índice lateral o tarjetas (regla 3).

## Qué entregar al terminar

- Qué páginas y bloques se corrigieron y **dónde quedó el contenedor compartido** (archivo y nombre).
- Resultado "antes" y "después" del script (cuántos ✗ había y cuántos quedan).
- Las capturas "después" en 390 y en 1440 px de las páginas principales.
- Qué NO se pudo probar y qué quedó pendiente.
