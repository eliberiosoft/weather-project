# Sesión de QA · 9 de diciembre de 2026 · Panel: Reglas, Ajustes, Usuarios, Configuración y cierre

## Objetivo
Terminar el recorrido del panel y cerrar el QA con el resumen de hallazgos.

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
| 1 | Reglas: lectura de un vigía (punto, regla, tendencia, hora) y pegado del formato de WhatsApp | ✅ | ✅ |
| 2 | Reglas: borde de desborde de cada punto de control | ✅ | ✅ |
| 3 | Ajustes: advertencia del INAMHI, aguaje e historial de niveles verificados | ✅ | ✅ |
| 4 | Usuarios: lista con rol, estado y acciones; formulario «Nuevo usuario» | ⚠️ QA-05 | ✅ |
| 5 | Configuración: interruptores de publicación con su explicación | ✅ | ✅ |
| 6 | Sin errores de consola ni desborde de página | ✅ | ✅ |

## Observaciones
- Los campos de fecha y hora se ven como `mm/dd/yyyy`: el formato lo pone el navegador según su idioma, no la app.

## Hallazgos
- **QA-05** ([#13](https://github.com/eliberiosoft/weather-project/issues/13)) **(baja, experiencia en celular):** en Usuarios, en el celular la tabla se corta a la derecha: la columna
  Estado y los botones **Editar / Desactivar / Restablecer clave** solo aparecen deslizando la tabla de lado, y
  nada indica que se puede deslizar. Sugerencia: en pantallas angostas mostrar cada usuario como ficha, con sus
  acciones debajo.

## Capturas

**super-09-reglas** (celular)  
<img src="capturas/2026-12-09/panel-celular-super-09-reglas.jpg" width="260" alt="super-09-reglas en celular">

**super-09-reglas** (escritorio)  
<img src="capturas/2026-12-09/panel-escritorio-super-09-reglas.jpg" width="640" alt="super-09-reglas en escritorio">

**super-10-ajustes** (celular)  
<img src="capturas/2026-12-09/panel-celular-super-10-ajustes.jpg" width="260" alt="super-10-ajustes en celular">

**super-10-ajustes** (escritorio)  
<img src="capturas/2026-12-09/panel-escritorio-super-10-ajustes.jpg" width="640" alt="super-10-ajustes en escritorio">

**super-11-usuarios** (celular)  
<img src="capturas/2026-12-09/panel-celular-super-11-usuarios.jpg" width="260" alt="super-11-usuarios en celular">

**super-11-usuarios** (escritorio)  
<img src="capturas/2026-12-09/panel-escritorio-super-11-usuarios.jpg" width="640" alt="super-11-usuarios en escritorio">

**super-12-config** (celular)  
<img src="capturas/2026-12-09/panel-celular-super-12-config.jpg" width="260" alt="super-12-config en celular">

**super-12-config** (escritorio)  
<img src="capturas/2026-12-09/panel-escritorio-super-12-config.jpg" width="640" alt="super-12-config en escritorio">
