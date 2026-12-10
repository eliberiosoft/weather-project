# Sesión de QA · 25 de noviembre de 2026 · App: Reportar, Privacidad y sin conexión

## Objetivo
Probar de punta a punta el envío de un reporte, la página de privacidad y el comportamiento sin internet.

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

| # | Caso | Resultado |
|---|---|---|
| 1 | Reportar, paso 1: todos los tipos de reporte se ven completos en celular y computadora | ✅ |
| 2 | Flujo completo «Agua dentro de viviendas»: tipo → **Mi ubicación** (GPS) → descripción → confirmación → **Enviar reporte** | ✅ |
| 3 | El reporte llega a la base con estado `pendiente` y la descripción escrita | ✅ |
| 4 | Pantalla final: «Ver mi reporte en Vecinos», «Ver en el mapa», «Hacer otro reporte» | ⚠️ ver QA-03 |
| 5 | Ninguna petición falla durante el envío | ✅ |
| 6 | Privacidad y cookies: carga, muestra versión de la app y fecha de actualización | ✅ |
| 7 | **Sin conexión**: aparece «Sin conexión. Ves la última información guardada» y se mantiene Mi lugar | ✅ |
| 8 | Sin conexión: la única petición fallida es la de tormentas, esperada al no haber red | ✅ |

## Hallazgos
- **QA-03** ([#9](https://github.com/eliberiosoft/weather-project/issues/9)) **(baja, texto):** la confirmación repite «Gracias» dos veces seguidas: título «¡Gracias por avisar!» y
  debajo «Gracias. Vamos a revisar tu reporte; mientras tanto solo lo ves tú.» Sugerencia: «Vamos a revisar tu
  reporte; mientras tanto solo lo ves tú.» Captura: `app-flujo-reporte-07-enviado`.

## Capturas

**07-reportar** (celular)  
<img src="capturas/2026-11-25/app-celular-07-reportar.jpg" width="260" alt="07-reportar en celular">

**07-reportar** (escritorio)  
<img src="capturas/2026-11-25/app-escritorio-07-reportar.jpg" width="640" alt="07-reportar en escritorio">

**10-privacidad** (celular)  
<img src="capturas/2026-11-25/app-celular-10-privacidad.jpg" width="260" alt="10-privacidad en celular">

**10-privacidad** (escritorio)  
<img src="capturas/2026-11-25/app-escritorio-10-privacidad.jpg" width="640" alt="10-privacidad en escritorio">

**11-sin-conexion** (celular)  
<img src="capturas/2026-11-25/app-celular-11-sin-conexion.jpg" width="260" alt="11-sin-conexion en celular">

**11-sin-conexion** (escritorio)  
<img src="capturas/2026-11-25/app-escritorio-11-sin-conexion.jpg" width="640" alt="11-sin-conexion en escritorio">


## Flujo de reporte paso a paso (celular)

**01-paso1-que-pasa** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-01-paso1-que-pasa.jpg" width="260" alt="01-paso1-que-pasa en flujo-reporte">

**02-paso-0** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-02-paso-0.jpg" width="260" alt="02-paso-0 en flujo-reporte">

**03-paso-1** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-03-paso-1.jpg" width="260" alt="03-paso-1 en flujo-reporte">

**04-paso-2** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-04-paso-2.jpg" width="260" alt="04-paso-2 en flujo-reporte">

**05-paso-3** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-05-paso-3.jpg" width="260" alt="05-paso-3 en flujo-reporte">

**06-paso-4** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-06-paso-4.jpg" width="260" alt="06-paso-4 en flujo-reporte">

**07-enviado** (flujo-reporte)  
<img src="capturas/2026-11-25/app-flujo-reporte-07-enviado.jpg" width="260" alt="07-enviado en flujo-reporte">
