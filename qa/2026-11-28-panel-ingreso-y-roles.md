# Sesión de QA · 28 de noviembre de 2026 · Panel: ingreso y permisos por rol

## Objetivo
Comprobar el ingreso al panel y que cada rol vea solo lo que le corresponde.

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
| 1 | Pantalla de ingreso con usuario, clave y captcha (Turnstile de prueba) | ✅ |
| 2 | Clave equivocada: la API responde 401 y la pantalla avisa sin entrar | ✅ |
| 3 | Sin sesión, `/api/auth/me` responde 401 (esperado) y se queda en el ingreso | ✅ |
| 4 | **Operador** ve solo: Situación, Reportes, Incidentes, Avisos | ✅ |
| 5 | **Analista** ve: Situación, Reportes, Incidentes, Albergues, Avisos, Reglas, Ajustes | ✅ |
| 6 | **Superadministrador** ve además: Mapa, Análisis, Dispositivos, Usuarios, Configuración (12 pestañas) | ✅ |
| 7 | Operador y analista: cada pestaña abre sin errores de consola ni desborde | ✅ |
| 8 | En celular la barra inferior muestra hasta 4 pestañas; las demás quedan en «Más» | ✅ |

## Hallazgos
Ninguno nuevo. La casilla de selección de Reportes se anota en la sesión del 2 de diciembre (QA-04).

## Capturas

**00-ingreso** (celular)  
<img src="capturas/2026-11-28/panel-celular-00-ingreso.jpg" width="260" alt="00-ingreso en celular">

**00-ingreso-clave-mala** (celular)  
<img src="capturas/2026-11-28/panel-celular-00-ingreso-clave-mala.jpg" width="260" alt="00-ingreso-clave-mala en celular">

**analista-01-situacion** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-01-situacion.jpg" width="260" alt="analista-01-situacion en celular">

**analista-02-reportes** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-02-reportes.jpg" width="260" alt="analista-02-reportes en celular">

**analista-03-incidentes** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-03-incidentes.jpg" width="260" alt="analista-03-incidentes en celular">

**analista-04-avisos** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-04-avisos.jpg" width="260" alt="analista-04-avisos en celular">

**analista-05-albergues** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-05-albergues.jpg" width="260" alt="analista-05-albergues en celular">

**analista-06-reglas** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-06-reglas.jpg" width="260" alt="analista-06-reglas en celular">

**analista-07-ajustes** (celular)  
<img src="capturas/2026-11-28/panel-celular-analista-07-ajustes.jpg" width="260" alt="analista-07-ajustes en celular">

**operador-01-situacion** (celular)  
<img src="capturas/2026-11-28/panel-celular-operador-01-situacion.jpg" width="260" alt="operador-01-situacion en celular">

**operador-02-reportes** (celular)  
<img src="capturas/2026-11-28/panel-celular-operador-02-reportes.jpg" width="260" alt="operador-02-reportes en celular">

**operador-03-incidentes** (celular)  
<img src="capturas/2026-11-28/panel-celular-operador-03-incidentes.jpg" width="260" alt="operador-03-incidentes en celular">

**operador-04-avisos** (celular)  
<img src="capturas/2026-11-28/panel-celular-operador-04-avisos.jpg" width="260" alt="operador-04-avisos en celular">

**00-ingreso** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-00-ingreso.jpg" width="640" alt="00-ingreso en escritorio">

**00-ingreso-clave-mala** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-00-ingreso-clave-mala.jpg" width="640" alt="00-ingreso-clave-mala en escritorio">

**analista-01-situacion** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-01-situacion.jpg" width="640" alt="analista-01-situacion en escritorio">

**analista-02-reportes** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-02-reportes.jpg" width="640" alt="analista-02-reportes en escritorio">

**analista-03-incidentes** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-03-incidentes.jpg" width="640" alt="analista-03-incidentes en escritorio">

**analista-04-avisos** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-04-avisos.jpg" width="640" alt="analista-04-avisos en escritorio">

**analista-05-albergues** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-05-albergues.jpg" width="640" alt="analista-05-albergues en escritorio">

**analista-06-reglas** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-06-reglas.jpg" width="640" alt="analista-06-reglas en escritorio">

**analista-07-ajustes** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-analista-07-ajustes.jpg" width="640" alt="analista-07-ajustes en escritorio">

**operador-01-situacion** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-operador-01-situacion.jpg" width="640" alt="operador-01-situacion en escritorio">

**operador-02-reportes** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-operador-02-reportes.jpg" width="640" alt="operador-02-reportes en escritorio">

**operador-03-incidentes** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-operador-03-incidentes.jpg" width="640" alt="operador-03-incidentes en escritorio">

**operador-04-avisos** (escritorio)  
<img src="capturas/2026-11-28/panel-escritorio-operador-04-avisos.jpg" width="640" alt="operador-04-avisos en escritorio">
