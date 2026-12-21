# Rutas HTTP de la aplicación

El dashboard es una aplicación web con pantallas generadas en el servidor (Flask + Jinja2). **No expone una
API de datos para otros sistemas**: todas las rutas devuelven pantallas HTML o archivos, salvo `/salud`, que
devuelve JSON para el monitoreo. Esta tabla documenta cada ruta, quién puede usarla y qué parámetros acepta.

## Convenciones

- **Sesión:** todas las rutas, salvo las de inicio de sesión, `/salud` y los archivos estáticos, exigen una
  sesión iniciada con una cuenta autorizada. Sin sesión, redirigen a `/auth/inicio`. Si la cuenta fue
  revocada, responden 403.
- **Rol:** las rutas de `/administracion` exigen el rol *Administrador técnico* (ADMIN); a una cuenta de
  consulta le responden 403.
- **Formularios:** toda solicitud POST debe incluir el campo `_csrf` con el token de la sesión; si falta o no
  coincide, la respuesta es 400 (protección contra falsificación de solicitudes).
- **Errores:** 400, 403, 404, 405 y 500 muestran una página en español sin detalles técnicos.
- **Cabeceras de seguridad:** todas las respuestas llevan `Cache-Control: no-store`, `X-Content-Type-Options`,
  `X-Frame-Options: DENY` y `Referrer-Policy`; en producción con HTTPS, además, `Strict-Transport-Security`.

## Rutas

| Método | Ruta | Acceso | Parámetros | Respuesta | RF |
|---|---|---|---|---|---|
| GET | `/auth/inicio` | Público | `siguiente`: ruta a la que volver después de ingresar | Pantalla de inicio de sesión | RF_01 |
| POST | `/auth/ingresar` | Público | `_csrf` | Redirige a Microsoft Entra ID (o, en el modo de pruebas del equipo local, inicia la sesión) | RF_01 |
| GET | `/auth/callback` | Público | Los que envía Entra ID (`code`, `state`) | Inicia la sesión si la cuenta está autorizada; si no, 403 | RF_01 |
| POST | `/auth/salir` | Sesión | `_csrf` | Cierra la sesión, la registra y vuelve al inicio | RF_02 |
| GET | `/` | Sesión | `aplicar=1` + filtros, o `limpiar=1` | Pantalla Resumen: indicadores y gráficos | RF_03, RF_04, RF_05 |
| GET | `/documentos` | Sesión | `buscar`, `orden`, `dir` (`asc`/`desc`), `pagina`, `aplicar`/`limpiar` + filtros | Pantalla Documentos: búsqueda, ficha y listado | RF_04, RF_06, RF_07 |
| GET | `/documentos/exportar` | Sesión | Usa los filtros guardados en la sesión | Archivo Excel `Documentos_AAAA-MM-DD.xlsx`; la exportación queda registrada | RF_08 |
| GET | `/conciliacion` | Sesión | `tipo` (`a` a `e`), `orden`, `dir`, `pagina` | Pantalla Conciliación U+ / DEC5 | RF_09 |
| GET | `/administracion/actualizaciones` | ADMIN | `id`: actualización cuyo detalle se muestra | Pantalla Actualizaciones | RF_11 |
| GET | `/administracion/registro-accesos` | ADMIN | `correo`, `accion`, `desde`, `hasta` (AAAA-MM-DD) | Pantalla Registro de accesos | RF_13 |
| GET | `/salud` | Público | — | `{"estado": "ok"}` (no consulta la base) | — |
| GET | `/static/...` | Público | — | Estilos, scripts, fuentes e íconos servidos localmente | — |

## Filtros (pantallas Resumen y Documentos)

Cada filtro admite varios valores (`?anos=2025&anos=2026`). Los valores inválidos se ignoran.

| Parámetro | Ejemplo | Significado |
|---|---|---|
| `anos` | `2026` | Año académico |
| `periodos` | `2` | Período académico |
| `carreras` | `Contador Auditor` | Nombre de la carrera |
| `tipos_carrera` | `PROFESIONAL` | Tipo de carrera |
| `estados_firma` | `0`, `1`, `2` | Sin firmas, firma parcial, firma completa (u otro código que informe DEC5) |
| `estados_uplus` | `ANULADO` | Estado del registro en U+ |

## Tipos de diferencia (pantalla Conciliación)

| `tipo` | Diferencia |
|---|---|
| `a` | U+ indica firmado y DEC5 no informa firma completa |
| `b` | DEC5 informa firma completa y U+ no lo indica firmado |
| `c` | Pendiente en DEC5 con matrícula anulada en U+ |
| `d` | Sin respuesta de DEC5 en la última consulta |
| `e` | Datos académicos faltantes en U+ |
