# Sesión de QA · 18 de noviembre de 2026 · App: primera visita y Mi lugar

## Objetivo
Revisar lo que ve un vecino la primera vez que abre la app y la búsqueda de su lugar.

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
| 1 | La app abre sin errores de consola ni peticiones fallidas | ✅ | ✅ |
| 2 | Primera visita en **inglés** (navegador en inglés): todo el texto sale en inglés | ✅ | ✅ |
| 3 | Ventana «Activa tu ubicación y los avisos»: «Ahora no» la cierra | ✅ | ✅ |
| 4 | Aviso de privacidad y cookies: «Entendido» lo cierra | ✅ | ✅ |
| 5 | El buscador trae escrito **San Jacinto de Yaguachi**; al tocarlo queda seleccionado y muestra sugerencias | ✅ | ✅ |
| 6 | Enter en el buscador elige la cabecera y muestra su nivel (NORMAL) | ✅ | ✅ |
| 7 | Mi lugar: nivel, «Qué hacer ahora», Tormentas cerca, lluvia y río | ✅ | ✅ |
| 8 | Sin desborde horizontal; botones con nombre accesible | ✅ | ✅ |

## Observaciones
- **O-1 (baja, experiencia):** en la primera visita se ven **dos capas a la vez**: la ventana de permisos encima y
  el aviso de privacidad asomando debajo (capturas `01-primera-visita`). No impide usar la app, pero recarga la
  pantalla. Sugerencia: mostrar el aviso de privacidad cuando se cierre la ventana de permisos.
- El enlace «Privacidad y cookies» mide menos de 24 px de alto; al ser un enlace dentro del texto entra en la
  excepción de WCAG 2.5.8, no se reporta.

## Capturas

**01-primera-visita** (celular)  
<img src="capturas/2026-11-18/app-celular-01-primera-visita.jpg" width="260" alt="01-primera-visita en celular">

**01-primera-visita** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-01-primera-visita.jpg" width="640" alt="01-primera-visita en escritorio">

**01-primera-visita-en** (celular)  
<img src="capturas/2026-11-18/app-celular-01-primera-visita-en.jpg" width="260" alt="01-primera-visita-en en celular">

**01-primera-visita-en** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-01-primera-visita-en.jpg" width="640" alt="01-primera-visita-en en escritorio">

**02a-permisos-ahora-no** (celular)  
<img src="capturas/2026-11-18/app-celular-02a-permisos-ahora-no.jpg" width="260" alt="02a-permisos-ahora-no en celular">

**02a-permisos-ahora-no** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-02a-permisos-ahora-no.jpg" width="640" alt="02a-permisos-ahora-no en escritorio">

**02b-aviso-privacidad-entendido** (celular)  
<img src="capturas/2026-11-18/app-celular-02b-aviso-privacidad-entendido.jpg" width="260" alt="02b-aviso-privacidad-entendido en celular">

**02b-aviso-privacidad-entendido** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-02b-aviso-privacidad-entendido.jpg" width="640" alt="02b-aviso-privacidad-entendido en escritorio">

**02-buscador-abierto** (celular)  
<img src="capturas/2026-11-18/app-celular-02-buscador-abierto.jpg" width="260" alt="02-buscador-abierto en celular">

**02-buscador-abierto** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-02-buscador-abierto.jpg" width="640" alt="02-buscador-abierto en escritorio">

**03-inicio-con-lugar** (celular)  
<img src="capturas/2026-11-18/app-celular-03-inicio-con-lugar.jpg" width="260" alt="03-inicio-con-lugar en celular">

**03-inicio-con-lugar** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-03-inicio-con-lugar.jpg" width="640" alt="03-inicio-con-lugar en escritorio">

**04-inicio** (celular)  
<img src="capturas/2026-11-18/app-celular-04-inicio.jpg" width="260" alt="04-inicio en celular">

**04-inicio** (escritorio)  
<img src="capturas/2026-11-18/app-escritorio-04-inicio.jpg" width="640" alt="04-inicio en escritorio">
