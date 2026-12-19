# Ficha de Espionaje (app para móvil y ordenador) — v0.4

Ficha del juego en el móvil: localizable, editable y permanente. **Sin dados ni cálculo de reservas** (los dados se tiran en la mesa).

## Qué hay
- `index.html` (interfaz y estilo), `app.js` (lógica), `sw.js` (funcionamiento sin conexión), `manifest.json` + `icon-192.png`/`icon-512.png` (instalable en Android e iPhone).
- 4 pestañas: FICHA (expediente, salud, paranoia/templanza, atributos), HABILIDADES (4 grupos, 11 por grupo, 5 puntos), EQUIPO (departamento y armamento), NOTAS (recursos, trasfondo, contactos, cuaderno).
- Varias fichas por móvil; menú ☰ para nueva, duplicar, exportar, importar y borrar.

## Novedades
- v0.2: iPhone (icono Apple, exportar con Compartir, avisos de instalación; los datos de Safari y del icono son distintos).
- v0.3: **candado** 🔒/🔓 en la barra superior, visible en todas las pestañas. Bloqueada, no se puede marcar ni escribir nada (ni borrar la ficha). El estado se guarda por ficha.
- v0.4: diseño adaptable: en ordenador (>=860 px) usa todo el ancho en 2-3 columnas y HABILIDADES muestra los 4 grupos a la vez; en móvil sigue igual.

## Cómo se guardan los datos
- En **IndexedDB** del navegador del propio móvil (autoguardado a los ~250 ms y al salir de la app). No hay servidor ni cuentas.
- Se pide almacenamiento persistente (`navigator.storage.persist()`).
- Copia de seguridad: ☰ → "Exportar TODAS mis fichas" (archivo `.json` en Descargas). Aviso si pasan más de 14 días sin copia.
- Importar **nunca sobrescribe**: si la ficha ya existe y es distinta, entra como "(importada)".
- Las actualizaciones de la app no tocan los datos (el código está en la caché; los datos, en IndexedDB). `migrate()` en `app.js` es el sitio para cambios de esquema futuros.

## Probar en local
`python -m http.server 8765 --bind 127.0.0.1 --directory ficha_app` y abrir http://localhost:8765 (config en `../.claude/launch.json`).

## Estado de las pruebas (navegador de escritorio con vista móvil 375x812)
- Hecho (también el candado y la vista de escritorio 1280x800): escribir, marcar casillas/puntos, autoguardado, recarga conserva todo, exportar/importar (sin duplicar iguales, copia si difieren), service worker registrado.
- **Sin probar:** en un Android real, instalación en pantalla de inicio, uso sin conexión real, y `persist()` (en localhost devolvió `false`; Chrome suele concederlo a apps instaladas).

## Publicación
- Publicada en GitHub Pages: https://alejandro-aa-dev.github.io/ficha-espionaje/ (repo público `alejandro-aa-dev/ficha-espionaje`). Un único enlace para todos; cada persona tiene sus fichas en su propio dispositivo.
- Actualizar = `git add -A && git commit && git push` desde esta carpeta (subir `CACHE` en `sw.js` y `APP_VERSION` en `app.js`).

## Pendiente
- Probar en Android e iPhone reales y ajustar el diseño.
