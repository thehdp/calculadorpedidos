---
name: repa-web-datos
description: "Base de datos y archivos en las webs de Alberto: base propia por proyecto, Neon, migraciones, SQL, transacciones, R2, imágenes a WebP, retención y costos de Vercel y Neon. Usar al crear tablas, consultas, subir archivos o imágenes."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-datos). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Base de datos, archivos y costos

## Base de datos y archivos
- **Cada proyecto tiene su propia base de datos y no la comparte con ningún otro** (regla de Alberto, 23/12/2026: compartirla trae problemas). Vale para todos, chicos o de prueba también:
  - Compartir es usar la misma base aunque las tablas tengan otro nombre, otro prefijo u otro schema: eso NO cuenta como base propia.
  - Dos bases distintas dentro del mismo proyecto de Neon se aceptan (así lo eligió Alberto para ExpoRepara), sabiendo que comparten servidor, consumo y, si no se separa, la clave. Un proyecto nuevo arranca con su proyecto de Neon propio.
  - Si un sistema necesita un dato de otro, lo pide por una API con su clave; nunca entra a la base ajena.
  - Al empezar a trabajar, si el proyecto comparte base, avisar a Alberto y proponer la mudanza. Nunca mudar por cuenta propia.
  - **Mudanza, en este orden:** respaldo de la base vieja, copiar a la nueva, comparar cantidad de filas tabla por tabla, frenar las escrituras mientras se hace la última copia, cambiar la conexión, verificar en producción, y **cambiar también el secret `DB_…` del backup en MasterRepos** (si no, se sigue copiando la base vieja sin que nadie se entere). Lo viejo se borra después, solo con permiso de Alberto.
- La conexión va en una variable de nombre propio (`<PROYECTO>_DATABASE_URL`). Nunca `DATABASE_URL` genérica ni respaldo a ella (con un test que lo verifica). Conexión por el pooler.
- En Vercel el disco es efímero: nada de SQLite ni de archivos en disco. Postgres (Neon) para datos y Cloudflare R2 para archivos.
- Migraciones idempotentes que corren solas (`IF NOT EXISTS` + una huella para no repetir el DDL en cada arranque). Se corren dos veces en las pruebas: la segunda no debe hacer nada. Un cambio de esquema se prueba en una rama descartable de Neon antes de producción.
- SQL: con `join`, columnas siempre calificadas (`o.estado`). Cada consulta nueva se prueba abriendo la pantalla contra una base local con datos, no solo con el chequeo de tipos. Índice en lo que se filtra u ordena (trigram para `like '%…%'`), `limit` y paginación en toda lista.
- Movimientos que tocan varias filas (stock, plata): transacción con `select … for update` y validación (el stock nunca queda negativo).
- Conexiones solo desde el módulo de base, con un pool chico.
- Operaciones de varios pasos, en una transacción.
- Lo guardado en la base gana sobre el valor por defecto del código: si cambia un default, hace falta una migración de datos de una sola vez.
- Archivos pesados en R2 privado, con claves por taller; en la base, solo la referencia y su SHA-256. Las fotos privadas se sirven solo con sesión y chequeo de dueño. Si R2 falla, la operación no se pierde. Caché inmutable con nombre único por versión.
- Toda imagen que se carga (desde la web o el panel) se comprime a WebP (máx. ~1600 px, calidad ~80) y se sube a R2. Nunca a la base de datos ni al repo: en la base queda solo la clave. Única excepción: íconos y vista previa al compartir, que piden PNG o JPG.
- Pantalla de diagnóstico: a qué base está conectado, peso por tabla y último error, sin mostrar nunca la cadena de conexión.
- Supabase: RLS activado en todas las tablas.
- Retención de datos definida y escrita. Borrado con confirmación y exportación previa.
- Un backup se restaura en una base aparte, nunca encima de la de producción.
- Las tablas que crecen solas (intentos, logs, tokens vencidos) se limpian solas. El backup cubre toda carpeta de archivos nueva.

## Costos (Vercel y Neon cobran por uso)
- Funciones en la misma región que la base; `maxDuration` explícito en rutas pesadas.
- Nada de `force-dynamic` si la página puede ser estática o cacheada.
- Después de cambiar datos, se invalida solo lo que corresponde (por etiqueta o ruta), nunca todo el sitio.
- Sin consultas de más en el layout; lo que se pueda, en una sola consulta.
- Endpoints públicos con caché corta. Cron nuevo: barato, idempotente y protegido con un secreto.
