# Sesión de QA · 2 de diciembre de 2026 · Panel: Mapa, Situación, Reportes, Incidentes y Avisos

## Objetivo
Revisar con el superadministrador las pestañas de trabajo diario.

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
| 1 | Mapa: eventos activos (4 por revisar), agrupación de reportes y leyenda | ✅ | ✅ |
| 2 | Situación: nivel estimado y verificado del cantón y de cada río; botón «Fijar» con motivo obligatorio | ✅ | ✅ |
| 3 | Reportes: filtros (estado, origen, tipo, se ve), buscador y selección por página | ⚠️ QA-04 | ⚠️ QA-04 |
| 4 | Reportes: cada reporte muestra tipo, estado, fecha, recinto, coordenadas y acciones | ✅ | ✅ |
| 5 | Incidentes: asistente de 5 pasos con los tipos de incidente | ✅ | ✅ |
| 6 | Avisos: formulario con ámbito, nivel, título (máx. 90), texto (máx. 600) e imagen opcional | ✅ | ✅ |
| 7 | Sin errores de consola ni desborde | ✅ | ✅ |

## Observaciones
- Situación muestra «La lluvia de Open-Meteo no se pudo actualizar; se usa la última guardada». Es propio del
  entorno de prueba (API recién levantada). No es un error.

## Hallazgos
- **QA-04** ([#10](https://github.com/eliberiosoft/weather-project/issues/10)) **(baja, accesibilidad):** las casillas de verificación del panel miden **20 × 20 px** (`size-5`), por debajo
  del mínimo de 24 × 24 px de WCAG 2.2 (criterio 2.5.8). Se ven en Reportes («Seleccionar: …» de cada reporte y
  «Seleccionar los N de esta página»), Dispositivos, Reglas, Ajustes y Usuarios. En el celular cuesta acertarles
  con el dedo. Sugerencia: subirlas a `size-6` o agrandar el área que se puede tocar.

## Capturas

**super-01-mapa** (celular)  
<img src="capturas/2026-12-02/panel-celular-super-01-mapa.jpg" width="260" alt="super-01-mapa en celular">

**super-01-mapa** (escritorio)  
<img src="capturas/2026-12-02/panel-escritorio-super-01-mapa.jpg" width="640" alt="super-01-mapa en escritorio">

**super-02-situacion** (celular)  
<img src="capturas/2026-12-02/panel-celular-super-02-situacion.jpg" width="260" alt="super-02-situacion en celular">

**super-02-situacion** (escritorio)  
<img src="capturas/2026-12-02/panel-escritorio-super-02-situacion.jpg" width="640" alt="super-02-situacion en escritorio">

**super-03-reportes** (celular)  
<img src="capturas/2026-12-02/panel-celular-super-03-reportes.jpg" width="260" alt="super-03-reportes en celular">

**super-03-reportes** (escritorio)  
<img src="capturas/2026-12-02/panel-escritorio-super-03-reportes.jpg" width="640" alt="super-03-reportes en escritorio">

**super-04-incidentes** (celular)  
<img src="capturas/2026-12-02/panel-celular-super-04-incidentes.jpg" width="260" alt="super-04-incidentes en celular">

**super-04-incidentes** (escritorio)  
<img src="capturas/2026-12-02/panel-escritorio-super-04-incidentes.jpg" width="640" alt="super-04-incidentes en escritorio">

**super-05-avisos** (celular)  
<img src="capturas/2026-12-02/panel-celular-super-05-avisos.jpg" width="260" alt="super-05-avisos en celular">

**super-05-avisos** (escritorio)  
<img src="capturas/2026-12-02/panel-escritorio-super-05-avisos.jpg" width="640" alt="super-05-avisos en escritorio">
