---
name: repa-web-panel
description: "Panel de administración y seguridad web de Alberto: dirección rotativa del panel (entra solo el admin, desde el login normal), login con 2FA y passkeys, sesiones, CSRF, cabeceras y CSP, permisos, indexación, pagos seguros. Usar al crear o tocar el panel, el login, cabeceras o configuración de seguridad."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-panel). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Panel y seguridad web

## Panel de administración
- **Dirección rotativa y automática (regla de Alberto, 10/12/2026).** El panel NO tiene una ruta fija ni una que yo elija o cargue: vive en `/p/<código>` y el código **cambia solo cada hora**. Se calcula, no se guarda. Vale para todos mis proyectos web **menos serverlicencias (licencias) y MasterRepos**: esos dos son aparte y no se tocan con esta regla (MasterRepos mantiene su dirección secreta fija y su login propio).
  - **Cómo entro:** con el login NORMAL de la web, el mismo de cualquier usuario. Después de loguear, la pantalla le pregunta al servidor "¿a dónde voy?" (`GET /api/panel`, exige sesión). Si soy admin o personal con permisos, el servidor devuelve `/p/<código-de-ahora>` y me manda ahí. Si soy un usuario común, sigo a mi pantalla de siempre y el panel ni se menciona: sin links ni botones que lo muestren.
  - **Cualquier otra dirección** (`/admin`, `/backend`, `/p/cualquier-cosa`) responde 404, como si no existiera.
  - **El código:** HMAC-SHA256 de la clave del panel con el número de ventana (hora actual ÷ 1 hora), en base64url, primeros 32 caracteres. Se aceptan el de esta hora y el de la anterior. Si alguien que SÍ es personal abre un código viejo, se lo redirige al vigente; si no es personal, 404.
  - **La clave del panel** (`PANEL_SECRET`, 16+ caracteres): variable de entorno compartida por todas las instancias. Si falta, se genera UNA vez al azar y se guarda en la tabla `settings` de la base (nunca en la memoria de un solo proceso, porque cada instancia tendría un código distinto).
  - **El código solo esconde la dirección. No reemplaza el login ni los permisos:** cada ruta y cada acción del panel valida el rol en el servidor. Sin eso, la dirección secreta no protege nada.
  - Comparar el código con `timingSafeEqual` **después de verificar que el largo coincide** (si no, tira error y se ve un 500 en vez de un 404).
  - Pruebas obligatorias (cada falla se vuelve un test): código de esta hora y de la anterior válidos; de hace 2 horas inválido; usuario común recibe 403 en `/api/panel`; sin sesión, 401; `/admin` y `/p/xxx` dan 404; el login manda al panel solo si soy personal.
  - Si algo "no pasa nada" al copiar esto, revisar en orden: (1) el login redirige siempre al mismo lugar sin preguntar el rol; (2) la clave es distinta entre instancias; (3) `/api/panel` no exige sesión o no filtra por rol; (4) se confundió "código válido" con "sesión de panel"; (5) relojes desfasados entre servidores.
- Todo el contenido visible del sitio se edita desde el panel, con "Restaurar original" por campo.
- **Pantalla «Versiones» con el historial completo, en todo sistema con panel** (ver su sección, abajo).
- Versión, fecha del último deploy y último acceso (quién, IP y cuándo), visibles en el panel.
- Cada área nueva, su propia pestaña.
- Avisos discretos de qué variable opcional falta para una función.

## Pantalla «Versiones» (regla de Alberto, 23/12/2026)
Todo sistema con panel muestra adentro su propio historial de modificaciones, sin tener que ir a GitHub ni a Vercel. Modelo: ExpoRepara (`src/version.js`, `tools/release.js`, `data/changelog.json`).
- **En producción ahora:** versión en grande, título del último cambio y fecha y hora en que se publicó. Debajo: entorno, commit (con link a GitHub), rama, despliegue, región e inicio de la instancia, tomados de las variables `VERCEL_*`. Lo que no se sabe se muestra con «—», nunca inventado.
- **Historial de modificaciones:** todas las versiones, de la más nueva a la más vieja: versión (la que corre lleva la etiqueta «actual»), fecha y hora argentina, título y lista de cambios en palabras simples. En celular, tarjetas.
- **Una sola fuente.** Si el proyecto ya tiene un historial (`CHANGELOG.md`, novedades del manual, un JSON), la pantalla sale de ahí; no se arma un segundo que haya que mantener aparte. Al empezar se cargan las versiones viejas que figuren en ese historial o en los commits. La hora que no se conoce queda vacía.
- **Se carga sola con cada entrega:** subir la versión y escribir la entrada van en el mismo commit que el cambio. Un test falla si la versión de `package.json` (o equivalente) no coincide con la primera entrada del historial.
- **Solo administradores**, validado en el servidor: el historial puede contar arreglos de seguridad y nunca viaja en el código público de la web. `/version.json`, que sí es público, dice solo versión, commit y fecha.
- Ninguna entrada lleva claves, direcciones secretas ni datos personales. Todo el texto se escapa al mostrarlo.

## Seguridad web
- Toda web lleva toda la seguridad posible, por más simple que sea: son proyectos con información profesional y un error puede costar plata. "Es una web chiquita" no es excusa para saltear nada de esta lista.
- Cabeceras desde el primer deploy: `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`, HSTS y CSP estricta (sin scripts ni estilos en línea; nonce cuando haga falta). `Cache-Control: no-store` en la API y en las páginas privadas. Sin `X-Powered-By`.
- Sin CDNs en tiempo de ejecución: fuentes, íconos y librerías autoalojados. Si uno es inevitable, con versión exacta y carga a demanda.
- Login del panel:
  - contraseña con scrypt;
  - 2FA con TOTP y/o passkeys;
  - sesión en cookie `HttpOnly`, `Secure`, `SameSite=Strict`, con vencimiento y cierre por inactividad;
  - CSRF (`Origin` o `Sec-Fetch-Site` + token);
  - límite de intentos guardado en la base;
  - contraseña inicial con cambio obligatorio, y cambiar la clave pide la actual;
  - mensaje de login genérico y mismo tiempo de respuesta exista o no el usuario;
  - tokens de activación guardados solo como hash;
  - llaves de acceso (passkeys) promovidas para entrar rápido;
  - auditoría de accesos y acciones (sin valores).
- Configuración inválida o débil → el sitio queda cerrado (404), nunca funciona a medias.
- Filtro de ratas en todas las webs (ver su sección).
- Indexación: por defecto toda web es indexable por Google y por las IAs (ver SEO). Nunca se indexan el panel, la API, las páginas privadas o de "gracias" ni las vistas previas: esas llevan `noindex` y quedan fuera del sitemap.
- Solo si pido que una web NO se indexe: bloqueo en 3 capas (`<meta robots>` + `X-Robots-Tag` + `robots.txt` con `Disallow: /`), verificando que siga así cada vez que se toca `vercel.json`.
- Permisos por rol y por acción, validados en el servidor en cada ruta.
- Pedidos salientes: solo https, host validado y timeout (anti-SSRF).
- Endpoints públicos con límite de pedidos y caché corta.
- Pagos: el servidor calcula el monto, el webhook se verifica con firma, el cobro es idempotente y, si no hay medio de pago configurado, falla cerrado.
