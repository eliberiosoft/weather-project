# Sesión de QA · 15 de noviembre de 2026 · Plan y pruebas automáticas

## Objetivo
Arrancar el QA de Yaguachi Weather: definir qué se prueba, con qué datos y en qué orden, y dejar
corridas las pruebas automáticas que ya trae el proyecto como línea base.

## Alcance del QA
- **App ciudadana**: primera visita, Mi lugar y buscador, Mapa, Vecinos, Reportar (flujo completo), Avisos,
  Tormentas, Privacidad, modo sin conexión, español e inglés.
- **Panel**: ingreso, permisos por rol (superadministrador, analista, operador) y cada pestaña.
- **En cada pantalla**: captura en celular y en computadora, errores de consola, peticiones fallidas,
  desborde horizontal, botones o campos sin nombre accesible e imágenes sin texto alternativo.

## Calendario
| Sesión | Qué se prueba |
|---|---|
| 15-nov | Plan y pruebas automáticas (esta) |
| 18-nov | App: primera visita, permisos, privacidad, buscador, Mi lugar |
| 21-nov | App: Mapa, Vecinos, Avisos, Tormentas |
| 25-nov | App: Reportar de punta a punta, Privacidad, sin conexión |
| 28-nov | Panel: ingreso y lo que ve cada rol |
| 2-dic | Panel (superadmin): Mapa, Situación, Reportes, Incidentes, Avisos |
| 5-dic | Panel (superadmin): Análisis, Albergues, Dispositivos |
| 9-dic | Panel (superadmin): Reglas, Ajustes, Usuarios, Configuración y cierre |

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


## Pruebas automáticas (línea base)

| Parte | Orden | Resultado |
|---|---|---|
| App ciudadana | `npm run qa` (lint, 27 archivos de prueba, typecheck, build) | ✅ **121 / 121** pruebas |
| Panel | `npm run qa` (typecheck, lint, 13 archivos de prueba, build) | ✅ **77 / 77** pruebas |
| API | `python -m unittest discover api/tests` (PostgreSQL de pruebas aparte) | ✅ **193 / 193** pruebas |

Las tres partes compilan sin errores ni advertencias de lint.

## Datos de prueba
- Base de demostración vacía + 4 reportes de vecinos cargados por la API pública (calles inundadas con distintas
  alturas de agua y una vivienda inundada) en la cabecera cantonal.
- Tres usuarios del panel, uno por rol.

## Hallazgos
Ninguno en esta sesión.
