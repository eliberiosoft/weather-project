# Sesión de QA · 21 de noviembre de 2026 · App: Mapa, Vecinos, Avisos y Tormentas

## Objetivo
Revisar las pantallas de consulta de la app ciudadana.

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
| 1 | Mapa: carga teselas, recintos, puntos de control y los reportes de vecinos | ✅ | ✅ |
| 2 | Mapa: botones del mapa (capas, zoom, ubicación) visibles y con nombre | ✅ | ✅ |
| 3 | Mapa: atajos «Calle inundada» y «Otro reporte» | ✅ | ✅ |
| 4 | Vecinos: lista los 3 reportes públicos con distancia, altura del agua y acciones | ✅ | ✅ |
| 5 | Vecinos: pestañas «Cerca de ti / Míos / Todos» y buscador | ✅ | ✅ |
| 6 | Avisos: sin avisos vigentes muestra el mensaje vacío y el botón de notificaciones | ✅ | ✅ |
| 7 | Tormentas: mapa del satélite con los anillos de 40 y 150 km | ✅ | ✅ |
| 8 | Sin errores de consola, sin peticiones fallidas, sin desborde | ✅ | ✅ |

## Observaciones
- Tormentas dice «Sin datos del satélite por ahora» y «Buscando…»: es lo esperado en el entorno de prueba, que
  no tiene la caché de Redis con datos del satélite. No es un error de la app.

## Hallazgos
Ninguno.

## Capturas

**05-mapa** (celular)  
<img src="capturas/2026-11-21/app-celular-05-mapa.jpg" width="260" alt="05-mapa en celular">

**05-mapa** (escritorio)  
<img src="capturas/2026-11-21/app-escritorio-05-mapa.jpg" width="640" alt="05-mapa en escritorio">

**06-muro** (celular)  
<img src="capturas/2026-11-21/app-celular-06-muro.jpg" width="260" alt="06-muro en celular">

**06-muro** (escritorio)  
<img src="capturas/2026-11-21/app-escritorio-06-muro.jpg" width="640" alt="06-muro en escritorio">

**08-avisos** (celular)  
<img src="capturas/2026-11-21/app-celular-08-avisos.jpg" width="260" alt="08-avisos en celular">

**08-avisos** (escritorio)  
<img src="capturas/2026-11-21/app-escritorio-08-avisos.jpg" width="640" alt="08-avisos en escritorio">

**09-tormentas** (celular)  
<img src="capturas/2026-11-21/app-celular-09-tormentas.jpg" width="260" alt="09-tormentas en celular">

**09-tormentas** (escritorio)  
<img src="capturas/2026-11-21/app-escritorio-09-tormentas.jpg" width="640" alt="09-tormentas en escritorio">
