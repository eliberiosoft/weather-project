# QA de Yaguachi Weather

Pruebas de la app ciudadana y del panel, del 15 de noviembre al 9 de diciembre de 2026, sobre `main` en `93d6023`.
Cada sesión tiene su informe con los casos probados, el resultado y las capturas en celular (390 px) y computadora
(1366 px). Todo se probó con una base de datos de demostración; nunca con la de producción.

## Sesiones

| Fecha | Informe | Resultado |
|---|---|---|
| 15-nov-2026 | [Plan y pruebas automáticas](2026-11-15-plan-y-pruebas-automaticas.md) | ✅ 391 pruebas automáticas en verde |
| 18-nov-2026 | [App: primera visita y Mi lugar](2026-11-18-app-primera-visita-y-mi-lugar.md) | ✅ 1 observación |
| 21-nov-2026 | [App: Mapa, Vecinos, Avisos y Tormentas](2026-11-21-app-mapa-vecinos-avisos-tormentas.md) | ✅ |
| 25-nov-2026 | [App: Reportar, Privacidad y sin conexión](2026-11-25-app-reportar-privacidad-sin-conexion.md) | ⚠️ QA-03 |
| 28-nov-2026 | [Panel: ingreso y permisos por rol](2026-11-28-panel-ingreso-y-roles.md) | ✅ |
| 2-dic-2026 | [Panel: Mapa, Situación, Reportes, Incidentes y Avisos](2026-12-02-panel-situacion-reportes-incidentes-avisos.md) | ⚠️ QA-04 |
| 5-dic-2026 | [Panel: Análisis, Albergues y Dispositivos](2026-12-05-panel-analisis-albergues-dispositivos.md) | ❌ QA-01 · ⚠️ QA-02 |
| 9-dic-2026 | [Panel: Reglas, Ajustes, Usuarios y Configuración](2026-12-09-panel-reglas-ajustes-usuarios-config.md) | ⚠️ QA-05 |

## Hallazgos

| Id | Severidad | Detectado | Qué pasa | Issue |
|---|---|---|---|---|
| QA-01 | Media | 5-dic-2026 | Análisis se sale de la pantalla en el celular (306 px de más) | [#11](https://github.com/eliberiosoft/weather-project/issues/11) |
| QA-02 | Baja | 5-dic-2026 | Excepción `getSize` de `leaflet.heat` al abrir Análisis | [#12](https://github.com/eliberiosoft/weather-project/issues/12) |
| QA-03 | Baja | 25-nov-2026 | La confirmación del reporte repite «Gracias» | [#9](https://github.com/eliberiosoft/weather-project/issues/9) |
| QA-04 | Baja | 2-dic-2026 | Casillas de verificación del panel de 20 px (WCAG 2.2 pide 24 px) | [#10](https://github.com/eliberiosoft/weather-project/issues/10) |
| QA-05 | Baja | 9-dic-2026 | Usuarios en el celular: las acciones quedan fuera de la pantalla | [#13](https://github.com/eliberiosoft/weather-project/issues/13) |

Observación sin issue: **O-1** (18-nov), en la primera visita la ventana de permisos y el aviso de privacidad
aparecen a la vez.

## Resumen

- **Pruebas automáticas:** app 121/121, panel 77/77, API 193/193.
- **Pantallas revisadas:** 85 capturas: las 12 pantallas de la app (con la primera visita también en inglés), el flujo completo de un
  reporte, el ingreso al panel y sus 12 pestañas con los tres roles.
- **Flujo crítico:** enviar un reporte funciona de punta a punta y llega a la base como `pendiente`.
- **Permisos:** cada rol ve solo sus pestañas (operador 4, analista 7, superadministrador 12).
- **Sin conexión:** la app avisa y sigue mostrando la última información guardada.
- **Pendiente de corregir:** 1 error de severidad media (QA-01) y 4 de severidad baja.

## Cómo se probó

- App y panel con los servidores de desarrollo de Vite, apuntando a una API local con PostgreSQL de demostración.
- Recorrido con Chromium (Playwright): en cada pantalla se guardó la captura y se revisaron los errores de consola,
  las peticiones fallidas, el desborde horizontal, los botones o campos sin nombre accesible, las imágenes sin texto
  alternativo y los controles de menos de 24 px.
- Lo que el recorrido marcó se revisó a mano antes de reportarlo.
