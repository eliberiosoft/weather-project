# Sesión de QA · 5 de diciembre de 2026 · Panel: Análisis, Albergues y Dispositivos

## Objetivo
Revisar las pestañas de análisis y administración del superadministrador.

## Entorno

| | |
|---|---|
| Versión probada | `main` en `93d6023` (app 2.0.0) |
| App ciudadana | servidor de desarrollo de Vite (`cliente/`) |
| Panel | servidor de desarrollo de Vite (`admin/`) |
| API y base de datos | API local con una base PostgreSQL **de demostración**, desechable; nunca la de producción |
| Navegador | Chromium 159 (Playwright), sin service worker |
| Celular | 390 × 844 (táctil) · Computadora: 1366 × 820 |
| Usuarios de prueba | `qa_super` (superadministrador), `qa_analista`, `qa_operador`, creados solo en la base de demostración |


## Casos probados
Resultado: ✅ pasa · ⚠️ pasa con observación · ❌ falla

| # | Caso | Celular | Computadora |
|---|---|---|---|
| 1 | Análisis: período 7 / 30 / 90 días / 1 año y «Exportar a Excel» | ❌ QA-01 | ✅ |
| 2 | Análisis: fichas (reportes, sin atender, hora pico, tiempo hasta revisar) | ❌ QA-01 | ✅ |
| 3 | Análisis: mapa de calor y «Zonas con más reportes» | ⚠️ QA-02 | ⚠️ QA-02 |
| 4 | Análisis: barras por hora y grilla día × hora | ❌ QA-01 | ✅ |
| 5 | Albergues: formulario «Nuevo albergue» con mapa para ubicar la entrada | ✅ | ✅ |
| 6 | Dispositivos: totales (activos hoy, 7 y 30 días, con notificaciones, instalada como app) y tabla | ✅ | ✅ |

## Hallazgos
- **QA-01** ([#11](https://github.com/eliberiosoft/weather-project/issues/11)) **(media, diseño en celular):** en celular, **Análisis se sale de la pantalla**: la página queda
  **306 px más ancha** que el teléfono (390 px). El selector de período, la segunda columna de fichas y el mapa
  de calor quedan cortados a la derecha y hay que mover la página de lado.
  - **Cómo reproducir:** entrar al panel como superadministrador en un celular (390 px), ir a otra pestaña
    (p. ej. Situación) y luego a **Análisis**.
  - **Causa probable:** la tabla «Día × hora» tiene ancho mínimo de 40rem (`min-w-[40rem]`). En la prueba,
    al quitarle ese ancho mínimo el desborde baja a 0. La grilla que la contiene crece con ella en vez de
    dejar que la tabla se desplace dentro de su ficha.
  - Captura: `panel-celular-super-06-analisis`.
- **QA-02** ([#12](https://github.com/eliberiosoft/weather-project/issues/12)) **(baja, error de consola):** al abrir Análisis aparece la excepción
  `Cannot read properties of null (reading 'getSize')`, en celular y computadora.
  - **Causa probable:** `leaflet.heat` deja un redibujo pendiente (`requestAnimationFrame`) y, si el mapa de calor
    se desmonta en ese momento, el redibujo corre con el mapa ya quitado. En desarrollo pasa siempre por el doble
    montaje de React (StrictMode); en producción pasaría al salir de la pestaña justo cuando llegan los datos.
  - El mapa se ve bien; es un error de consola, no visible para el usuario.

## Capturas

**super-06-analisis** (celular)  
<img src="capturas/2026-12-05/panel-celular-super-06-analisis.jpg" width="260" alt="super-06-analisis en celular">

**super-06-analisis** (escritorio)  
<img src="capturas/2026-12-05/panel-escritorio-super-06-analisis.jpg" width="640" alt="super-06-analisis en escritorio">

**super-07-albergues** (celular)  
<img src="capturas/2026-12-05/panel-celular-super-07-albergues.jpg" width="260" alt="super-07-albergues en celular">

**super-07-albergues** (escritorio)  
<img src="capturas/2026-12-05/panel-escritorio-super-07-albergues.jpg" width="640" alt="super-07-albergues en escritorio">

**super-08-dispositivos** (celular)  
<img src="capturas/2026-12-05/panel-celular-super-08-dispositivos.jpg" width="260" alt="super-08-dispositivos en celular">

**super-08-dispositivos** (escritorio)  
<img src="capturas/2026-12-05/panel-escritorio-super-08-dispositivos.jpg" width="640" alt="super-08-dispositivos en escritorio">
