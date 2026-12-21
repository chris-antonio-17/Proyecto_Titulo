# Historial de desarrollo

El código fuente está en un repositorio Git **privado** (ver el README: confidencialidad). Este documento
exporta su historial completo para que la evolución del proyecto sea trazable: cada commit con su código, fecha
y mensaje, tal como quedaron registrados (las fechas no se modificaron).

- **65 commits** en la rama principal, en 6 días.
- **14 uniones de ramas**: cada historia de usuario o mejora se desarrolló en su propia rama y se unió al
  terminarla.
- Mensajes en español que describen qué cambia y por qué.
- Antes de cada commit, un hook de Git ejecuta el análisis estático y las pruebas; si algo falla, el commit no
  se registra.

## Commits por día

| Fecha | Commits |
|---|---|
| 20-11-2026 | 15 |
| 24-11-2026 | 4 |
| 25-11-2026 | 1 |
| 27-11-2026 | 10 |
| 29-11-2026 | 4 |
| 21-12-2026 | 31 |

## Ramas por historia o mejora

| Rama | Historia o mejora |
|---|---|
| `hu-12-proteccion-formularios` | HU_12 — Token antifalsificación y páginas de error |
| `mejora-pruebas` | Pruebas basadas en propiedades, de arquitectura y de punta a punta; integración continua local |
| `modo-demostracion` | Modo demostración con datos ficticios |
| `hu-11-registro-accesos` | HU_11 — Pantalla Registro de accesos (RF_13) |
| `hu-15-actualizaciones` | HU_15 — Pantalla Actualizaciones (RF_11) |
| `hu-14-conciliacion` | HU_14 — Pantalla Conciliación U+ / DEC5 (RF_09) |
| `ajustes-pantallas` | Ajustes encontrados al revisar con datos reales |
| `hu-18-produccion` | HU_18 — Preparación para producción (dominio, HTTPS, despliegue) |
| `hu-17-pruebas-funcionales-rendimiento` | HU_16 y HU_17 — Pruebas funcionales, de rendimiento y compatibilidad |
| `documentacion-tecnica` | README y documentación de rutas |
| `rnf-sesion-y-pantallas` | RNF_04 (inactividad) y RNF_11 (compatibilidad) |
| `seguridad-owasp` | Revisión OWASP Top 10 y auditoría de dependencias |
| `documentacion-final`, `ajuste-verificacion` | Documentación final y evidencias |

## Grafo de la rama principal

```
*   09844ee 21-12-2026 Une el ajuste de las evidencias de la auditoría de dependencias
|\  
| * b81897d 21-12-2026 Guarda la salida de pip-audit como texto limpio en las evidencias (PowerShell 5.1 la envolvía como error)
|/  
*   e90bc2e 21-12-2026 Une la documentación final del README
|\  
| * 37f4899 21-12-2026 Actualiza el README con las pruebas de inactividad, compatibilidad y seguridad, y el resultado de la verificación final
|/  
*   8557c7e 21-12-2026 Une la revisión de seguridad OWASP Top 10 y la auditoría de dependencias
|\  
| * dbeb774 21-12-2026 Documenta la revisión OWASP Top 10 y agrega la auditoría de dependencias con pip-audit a la verificación
| * bb8cdaf 21-12-2026 Escapa el JSON de los gráficos al insertarlo en la página y agrega pruebas de seguridad (OWASP A03, A05, A07)
|/  
*   ecd89cb 21-12-2026 Une el cierre de sesión por inactividad (RNF_04) y la prueba de compatibilidad de navegadores (RNF_11)
|\  
| * 52abe86 21-12-2026 Muestra las filas exportadas con separador de miles en el registro de accesos
| * 9388832 21-12-2026 RNF_11: agrega la prueba de compatibilidad de todas las pantallas en Edge y Chrome a 1366 × 768
| * 7114a7d 21-12-2026 RNF_04: cierra la sesión tras 30 minutos sin actividad y lo deja en el registro de accesos
|/  
*   bd82c6d 21-12-2026 Une la documentación técnica del dashboard
|\  
| * f94d66d 21-12-2026 Completa el README (13 RF, arquitectura, patrones, instalación, ejecución, pruebas) y documenta las rutas HTTP de la aplicación
|/  
*   ebca0eb 21-12-2026 Une HU_17 (pruebas funcionales de punta a punta y de rendimiento)
|\  
| * bbe5e43 21-12-2026 HU_17: agrega la prueba de rendimiento de RNF_02 en Edge con 70.000 documentos ficticios
| * a5252e0 21-12-2026 HU_17: agrega la prueba de punta a punta del Administrador técnico (conciliación, actualizaciones y registro de accesos)
|/  
*   99d09bc 21-12-2026 Une HU_18 (preparación para producción con dominio y HTTPS)
|\  
| * fa8bca8 21-12-2026 HU_18: agrega la guía de despliegue para Soporte TI, la plantilla de IIS, el registro del servicio y el script de tablas en SQL Server
| * 6358ac5 21-12-2026 HU_18: prepara la publicación con dominio y HTTPS detrás de IIS
|/  
*   22e406d 21-12-2026 Une los ajustes de las pantallas de administración
|\  
| * 1c40bad 21-12-2026 Limpia el HTML del mensaje de cada actualización y compacta el menú para que las cinco pantallas quepan en una línea
|/  
*   0b7515e 21-12-2026 Une HU_14 (conciliación U+ / DEC5, RF_09)
|\  
| * fdaeb40 21-12-2026 HU_14: agrega la pantalla Conciliación U+ / DEC5 con el conteo de cada tipo y el listado de sus documentos
| * 5dac897 21-12-2026 Extrae la tabla de documentos paginada a una plantilla compartida para reutilizarla en la conciliación sin duplicar código
| * 6f1a5da 21-12-2026 HU_14: agrega los cinco tipos de diferencia entre U+ y DEC5 y su cálculo sobre el histórico
|/  
*   e111faf 21-12-2026 Une HU_15 (estado de las actualizaciones, RF_11)
|\  
| * 79e9419 21-12-2026 HU_15: agrega la pantalla Actualizaciones con las últimas 30 ejecuciones, fallas en rojo y detalle de documentos con error
| * 0c7d570 21-12-2026 HU_15: agrega la lectura de las actualizaciones diarias y sus documentos con error (solo lectura en AUDITA)
|/  
*   63351b4 21-12-2026 Une HU_11 (registro de accesos): pantalla del Administrador técnico con filtros por cuenta, acción y fechas
|\  
| * 15aa487 21-12-2026 HU_11: agrega la pantalla Registro de accesos, visible solo para el Administrador técnico
| * b7a3798 21-12-2026 HU_11: agrega filtros del registro de accesos por cuenta, acción y rango de fechas
|/  
* 445e67b 29-11-2026 Cierra la base en memoria de la prueba del modo demostración y evita que una advertencia de Python detenga verificar.ps1; el resultado se decide por el código de salida
*   8023ce0 29-11-2026 Une el modo demostración: el prototipo puede presentarse sin conexión a AUDITA, con datos ficticios marcados
|\  
| * 15ae09f 29-11-2026 Agrega run.py --demo para presentar el prototipo sin conexión a AUDITA, con un aviso de datos ficticios en todas las pantallas
| * 401273b 29-11-2026 Agrega el histórico de demostración con datos ficticios (semilla fija, marcados como ficticios) y la fábrica crear_app_demo, que no necesita AUDITA ni el archivo .env
|/  
*   687319c 27-11-2026 Une la modernización de pruebas y calidad: propiedades (Hypothesis), arquitectura, punta a punta (Playwright), análisis estático (Ruff), umbral de cobertura e integración continua local
|\  
| * f362f4d 27-11-2026 Documenta en el README los cinco tipos de pruebas, la instalación de herramientas de desarrollo y la verificación con evidencias
| * 492743e 27-11-2026 Agrega integración continua local: el hook pre-commit ejecuta Ruff y las pruebas con umbral de cobertura antes de cada commit, y verificar.ps1 genera las evidencias (JUnit, cobertura HTML/JSON, análisis estático y capturas E2E)
| * 0952f2b 27-11-2026 Trunca a microsegundos las fechas DATETIME2 de 7 decimales en forma explícita, en vez de que pandas lo haga con una advertencia
| * 3824efc 27-11-2026 Agrega pruebas de punta a punta con Playwright en Microsoft Edge: ingreso, resumen con gráficos, búsqueda, descarga del Excel, filtros con la lista desplegable, cierre de sesión y formulario falsificado; sin errores de JavaScript
| * b01a4b2 27-11-2026 Agrega el ícono del panel: el navegador pedía /favicon.ico y registraba un error 404 en cada pantalla (hallado por las pruebas de punta a punta)
| * f5f74d1 27-11-2026 Agrega pruebas basadas en propiedades con Hypothesis (rangos de espera, etiquetas de estado, filtros, RUT, indicadores, paginación) y corrige el caso borde que encontraron: un estado con texto «INFINITY» detenía el cálculo de la etiqueta
| * 1885e3d 27-11-2026 Agrega pruebas de arquitectura: verifican en cada ejecución que dominio, servicios, datos y presentación solo dependen de las capas permitidas por el diagrama de componentes
| * ef9c644 27-11-2026 Aplica el análisis estático (Ruff) sin observaciones: importaciones ordenadas, sintaxis actual de Python 3.14, zip estricto en pruebas y líneas de largo máximo 120
| * 892f958 27-11-2026 Centraliza la configuración de calidad en pyproject.toml: cobertura de ramas con umbral mínimo de 85 %, marcas de pruebas y reglas de análisis estático (Ruff); separa las dependencias de desarrollo
|/  
*   fa9f344 25-11-2026 Une HU_12 (protección de formularios): token antifalsificación, páginas de error en español y 10 pruebas nuevas
|\  
| * 0262aee 24-11-2026 HU_12: páginas de error en español con el estilo del panel
| * e4aac03 24-11-2026 HU_12: agrega pruebas de la protección de formularios (sin token, token falso, cierre de sesión desde otra página, cambio de token al ingresar)
| * f586300 24-11-2026 Mueve la configuración, los fixtures y las ayudas de la aplicación web a conftest para compartirlos entre archivos de pruebas
| * 3dc16e7 24-11-2026 HU_12: agrega token antifalsificación (CSRF) a los formularios de ingreso y cierre de sesión; toda solicitud que no sea de lectura sin token válido se rechaza
|/  
* aefead2 20-11-2026 Muestra el código 3 que informa DEC5 como «Estado no documentado»: lo entrega el proveedor (verificado en su API) y no estaba en la definición de estados del EA1
* 589edd7 20-11-2026 Deja solo los estados de firma 0, 1 y 2: se quita el tratamiento de un estado 3, que no existe en el proceso
* 3aebe18 20-11-2026 Mejora la legibilidad: menú activo visible, paginación con el color institucional y meses del gráfico en formato numérico
* 2eee4cf 20-11-2026 Convierte a fecha las columnas DATETIME2 que el driver ODBC antiguo entrega como texto (hallazgo con datos reales)
* aa803bf 20-11-2026 Muestra y cuenta los códigos de estado que DEC5 informa fuera de 0/1/2 en vez de ocultarlos (hallazgo con datos reales)
* b3f4578 20-11-2026 Documenta la arquitectura en capas, principios SOLID aplicados, requerimientos implementados e instalación
* bdf8fcd 20-11-2026 Ajusta la barra de filtros para que los botones no se corten en pantallas anchas
* b72b64f 20-11-2026 Agrega servidor Waitress, comando de administración de cuentas y pruebas de integración de pantallas
* aa821ba 20-11-2026 Agrega pantallas Resumen y Documentos: indicadores, filtros persistentes, gráficos, buscador, tabla paginada y exportación a Excel
* 9931403 20-11-2026 Agrega fábrica de la aplicación e inicio de sesión con Entra ID (MSAL), modo de pruebas local y control de cuentas autorizadas
* aae6cff 20-11-2026 Agrega pruebas unitarias de servicios, dominio y datos (43 casos, cobertura 94 %)
* 4beaad7 20-11-2026 Agrega servicios de negocio: filtros, búsqueda, paginación, indicadores, gráficos, exportación a Excel y control de acceso
* 925a7bc 20-11-2026 Agrega capa de datos: histórico de AUDITA en solo lectura con caché y base local de cuentas y accesos
* 18845b4 20-11-2026 Agrega dominio (estados de firma, filtros) y configuración validada desde .env
* c03625a 20-11-2026 Inicializa el proyecto del dashboard: dependencias, plantilla de configuración y exclusiones de git
```

## Lista completa de commits

| # | Commit | Fecha | Tipo | Mensaje |
|---|---|---|---|---|
| 1 | `c03625a` | 20-11-2026 17:41 | Cambio | Inicializa el proyecto del dashboard: dependencias, plantilla de configuración y exclusiones de git |
| 2 | `18845b4` | 20-11-2026 17:43 | Cambio | Agrega dominio (estados de firma, filtros) y configuración validada desde .env |
| 3 | `925a7bc` | 20-11-2026 17:43 | Cambio | Agrega capa de datos: histórico de AUDITA en solo lectura con caché y base local de cuentas y accesos |
| 4 | `4beaad7` | 20-11-2026 17:45 | Cambio | Agrega servicios de negocio: filtros, búsqueda, paginación, indicadores, gráficos, exportación a Excel y control de acceso |
| 5 | `aae6cff` | 20-11-2026 17:45 | Cambio | Agrega pruebas unitarias de servicios, dominio y datos (43 casos, cobertura 94 %) |
| 6 | `9931403` | 20-11-2026 17:49 | Cambio | Agrega fábrica de la aplicación e inicio de sesión con Entra ID (MSAL), modo de pruebas local y control de cuentas autorizadas |
| 7 | `aa821ba` | 20-11-2026 17:49 | Cambio | Agrega pantallas Resumen y Documentos: indicadores, filtros persistentes, gráficos, buscador, tabla paginada y exportación a Excel |
| 8 | `b72b64f` | 20-11-2026 17:49 | Cambio | Agrega servidor Waitress, comando de administración de cuentas y pruebas de integración de pantallas |
| 9 | `bdf8fcd` | 20-11-2026 17:50 | Cambio | Ajusta la barra de filtros para que los botones no se corten en pantallas anchas |
| 10 | `b3f4578` | 20-11-2026 17:50 | Cambio | Documenta la arquitectura en capas, principios SOLID aplicados, requerimientos implementados e instalación |
| 11 | `aa803bf` | 20-11-2026 18:11 | Cambio | Muestra y cuenta los códigos de estado que DEC5 informa fuera de 0/1/2 en vez de ocultarlos (hallazgo con datos reales) |
| 12 | `2eee4cf` | 20-11-2026 18:12 | Cambio | Convierte a fecha las columnas DATETIME2 que el driver ODBC antiguo entrega como texto (hallazgo con datos reales) |
| 13 | `3aebe18` | 20-11-2026 18:41 | Cambio | Mejora la legibilidad: menú activo visible, paginación con el color institucional y meses del gráfico en formato numérico |
| 14 | `589edd7` | 20-11-2026 21:05 | Cambio | Deja solo los estados de firma 0, 1 y 2: se quita el tratamiento de un estado 3, que no existe en el proceso |
| 15 | `aefead2` | 20-11-2026 21:52 | Cambio | Muestra el código 3 que informa DEC5 como «Estado no documentado»: lo entrega el proveedor (verificado en su API) y no estaba en la definición de estados del EA1 |
| 16 | `3dc16e7` | 24-11-2026 10:05 | Cambio | HU_12: agrega token antifalsificación (CSRF) a los formularios de ingreso y cierre de sesión; toda solicitud que no sea de lectura sin token válido se rechaza |
| 17 | `f586300` | 24-11-2026 10:06 | Cambio | Mueve la configuración, los fixtures y las ayudas de la aplicación web a conftest para compartirlos entre archivos de pruebas |
| 18 | `e4aac03` | 24-11-2026 10:06 | Cambio | HU_12: agrega pruebas de la protección de formularios (sin token, token falso, cierre de sesión desde otra página, cambio de token al ingresar) |
| 19 | `0262aee` | 24-11-2026 11:12 | Cambio | HU_12: páginas de error en español con el estilo del panel |
| 20 | `fa9f344` | 25-11-2026 10:45 | Unión de rama | Une HU_12 (protección de formularios): token antifalsificación, páginas de error en español y 10 pruebas nuevas |
| 21 | `892f958` | 27-11-2026 21:47 | Cambio | Centraliza la configuración de calidad en pyproject.toml: cobertura de ramas con umbral mínimo de 85 %, marcas de pruebas y reglas de análisis estático (Ruff); separa las dependencias de desarrollo |
| 22 | `ef9c644` | 27-11-2026 21:48 | Cambio | Aplica el análisis estático (Ruff) sin observaciones: importaciones ordenadas, sintaxis actual de Python 3.14, zip estricto en pruebas y líneas de largo máximo 120 |
| 23 | `1885e3d` | 27-11-2026 21:48 | Cambio | Agrega pruebas de arquitectura: verifican en cada ejecución que dominio, servicios, datos y presentación solo dependen de las capas permitidas por el diagrama de componentes |
| 24 | `f5f74d1` | 27-11-2026 21:49 | Cambio | Agrega pruebas basadas en propiedades con Hypothesis (rangos de espera, etiquetas de estado, filtros, RUT, indicadores, paginación) y corrige el caso borde que encontraron: un estado con texto «INFINITY» detenía el cálculo de la etiqueta |
| 25 | `b01a4b2` | 27-11-2026 21:55 | Cambio | Agrega el ícono del panel: el navegador pedía /favicon.ico y registraba un error 404 en cada pantalla (hallado por las pruebas de punta a punta) |
| 26 | `3824efc` | 27-11-2026 21:55 | Cambio | Agrega pruebas de punta a punta con Playwright en Microsoft Edge: ingreso, resumen con gráficos, búsqueda, descarga del Excel, filtros con la lista desplegable, cierre de sesión y formulario falsificado; sin errores de JavaScript |
| 27 | `0952f2b` | 27-11-2026 21:56 | Cambio | Trunca a microsegundos las fechas DATETIME2 de 7 decimales en forma explícita, en vez de que pandas lo haga con una advertencia |
| 28 | `492743e` | 27-11-2026 21:57 | Cambio | Agrega integración continua local: el hook pre-commit ejecuta Ruff y las pruebas con umbral de cobertura antes de cada commit, y verificar.ps1 genera las evidencias (JUnit, cobertura HTML/JSON, análisis estático y capturas E2E) |
| 29 | `f362f4d` | 27-11-2026 21:57 | Cambio | Documenta en el README los cinco tipos de pruebas, la instalación de herramientas de desarrollo y la verificación con evidencias |
| 30 | `687319c` | 27-11-2026 21:57 | Unión de rama | Une la modernización de pruebas y calidad: propiedades (Hypothesis), arquitectura, punta a punta (Playwright), análisis estático (Ruff), umbral de cobertura e integración continua local |
| 31 | `401273b` | 29-11-2026 13:41 | Cambio | Agrega el histórico de demostración con datos ficticios (semilla fija, marcados como ficticios) y la fábrica crear_app_demo, que no necesita AUDITA ni el archivo .env |
| 32 | `15ae09f` | 29-11-2026 13:41 | Cambio | Agrega run.py --demo para presentar el prototipo sin conexión a AUDITA, con un aviso de datos ficticios en todas las pantallas |
| 33 | `8023ce0` | 29-11-2026 13:41 | Unión de rama | Une el modo demostración: el prototipo puede presentarse sin conexión a AUDITA, con datos ficticios marcados |
| 34 | `445e67b` | 29-11-2026 13:42 | Cambio | Cierra la base en memoria de la prueba del modo demostración y evita que una advertencia de Python detenga verificar.ps1; el resultado se decide por el código de salida |
| 35 | `b7a3798` | 21-12-2026 11:14 | Cambio | HU_11: agrega filtros del registro de accesos por cuenta, acción y rango de fechas |
| 36 | `15aa487` | 21-12-2026 11:14 | Cambio | HU_11: agrega la pantalla Registro de accesos, visible solo para el Administrador técnico |
| 37 | `63351b4` | 21-12-2026 11:14 | Unión de rama | Une HU_11 (registro de accesos): pantalla del Administrador técnico con filtros por cuenta, acción y fechas |
| 38 | `0c7d570` | 21-12-2026 11:17 | Cambio | HU_15: agrega la lectura de las actualizaciones diarias y sus documentos con error (solo lectura en AUDITA) |
| 39 | `79e9419` | 21-12-2026 11:17 | Cambio | HU_15: agrega la pantalla Actualizaciones con las últimas 30 ejecuciones, fallas en rojo y detalle de documentos con error |
| 40 | `e111faf` | 21-12-2026 11:18 | Unión de rama | Une HU_15 (estado de las actualizaciones, RF_11) |
| 41 | `6f1a5da` | 21-12-2026 11:20 | Cambio | HU_14: agrega los cinco tipos de diferencia entre U+ y DEC5 y su cálculo sobre el histórico |
| 42 | `5dac897` | 21-12-2026 11:20 | Cambio | Extrae la tabla de documentos paginada a una plantilla compartida para reutilizarla en la conciliación sin duplicar código |
| 43 | `fdaeb40` | 21-12-2026 11:21 | Cambio | HU_14: agrega la pantalla Conciliación U+ / DEC5 con el conteo de cada tipo y el listado de sus documentos |
| 44 | `0b7515e` | 21-12-2026 11:21 | Unión de rama | Une HU_14 (conciliación U+ / DEC5, RF_09) |
| 45 | `1c40bad` | 21-12-2026 11:22 | Cambio | Limpia el HTML del mensaje de cada actualización y compacta el menú para que las cinco pantallas quepan en una línea |
| 46 | `22e406d` | 21-12-2026 11:22 | Unión de rama | Une los ajustes de las pantallas de administración |
| 47 | `6358ac5` | 21-12-2026 11:25 | Cambio | HU_18: prepara la publicación con dominio y HTTPS detrás de IIS |
| 48 | `fa8bca8` | 21-12-2026 11:25 | Cambio | HU_18: agrega la guía de despliegue para Soporte TI, la plantilla de IIS, el registro del servicio y el script de tablas en SQL Server |
| 49 | `99d09bc` | 21-12-2026 11:26 | Unión de rama | Une HU_18 (preparación para producción con dominio y HTTPS) |
| 50 | `a5252e0` | 21-12-2026 11:29 | Cambio | HU_17: agrega la prueba de punta a punta del Administrador técnico (conciliación, actualizaciones y registro de accesos) |
| 51 | `bbe5e43` | 21-12-2026 11:29 | Cambio | HU_17: agrega la prueba de rendimiento de RNF_02 en Edge con 70.000 documentos ficticios |
| 52 | `ebca0eb` | 21-12-2026 11:30 | Unión de rama | Une HU_17 (pruebas funcionales de punta a punta y de rendimiento) |
| 53 | `f94d66d` | 21-12-2026 11:30 | Cambio | Completa el README (13 RF, arquitectura, patrones, instalación, ejecución, pruebas) y documenta las rutas HTTP de la aplicación |
| 54 | `bd82c6d` | 21-12-2026 11:31 | Unión de rama | Une la documentación técnica del dashboard |
| 55 | `7114a7d` | 21-12-2026 11:37 | Cambio | RNF_04: cierra la sesión tras 30 minutos sin actividad y lo deja en el registro de accesos |
| 56 | `9388832` | 21-12-2026 11:37 | Cambio | RNF_11: agrega la prueba de compatibilidad de todas las pantallas en Edge y Chrome a 1366 × 768 |
| 57 | `52abe86` | 21-12-2026 11:37 | Cambio | Muestra las filas exportadas con separador de miles en el registro de accesos |
| 58 | `ecd89cb` | 21-12-2026 11:38 | Unión de rama | Une el cierre de sesión por inactividad (RNF_04) y la prueba de compatibilidad de navegadores (RNF_11) |
| 59 | `bb8cdaf` | 21-12-2026 11:43 | Cambio | Escapa el JSON de los gráficos al insertarlo en la página y agrega pruebas de seguridad (OWASP A03, A05, A07) |
| 60 | `dbeb774` | 21-12-2026 11:43 | Cambio | Documenta la revisión OWASP Top 10 y agrega la auditoría de dependencias con pip-audit a la verificación |
| 61 | `8557c7e` | 21-12-2026 11:44 | Unión de rama | Une la revisión de seguridad OWASP Top 10 y la auditoría de dependencias |
| 62 | `37f4899` | 21-12-2026 12:00 | Cambio | Actualiza el README con las pruebas de inactividad, compatibilidad y seguridad, y el resultado de la verificación final |
| 63 | `e90bc2e` | 21-12-2026 12:00 | Unión de rama | Une la documentación final del README |
| 64 | `b81897d` | 21-12-2026 12:03 | Cambio | Guarda la salida de pip-audit como texto limpio en las evidencias (PowerShell 5.1 la envolvía como error) |
| 65 | `09844ee` | 21-12-2026 12:03 | Unión de rama | Une el ajuste de las evidencias de la auditoría de dependencias |
