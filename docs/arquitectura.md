# Arquitectura

La arquitectura se documenta con el modelo C4 (Brown, 2018): contexto, contenedores, componentes y despliegue.
Los diagramas corresponden al sistema entregado.

## Nivel 1: contexto

![Diagrama de contexto](../diagramas/c4_1_contexto.png)

| Elemento | Tipo | Relación con el sistema |
|---|---|---|
| Usuarios del área VRET | Persona | Consultan el avance, los documentos y la conciliación, y exportan datos. |
| Administrador técnico | Persona | Supervisa las actualizaciones y el registro de accesos; mantiene las cuentas autorizadas. |
| U+ (Umasnet) | Sistema externo | Origen de los documentos y datos académicos (lectura SQL). |
| DEC5 (Sovos) | Sistema externo | Origen del estado de firma (API REST, HTTPS). |
| Microsoft Entra ID | Sistema externo | Autentica con la cuenta institucional de Microsoft 365 y MFA. |
| Microsoft Teams | Sistema externo | Recibe las alertas cuando la actualización diaria falla. |

## Nivel 2: contenedores

![Diagrama de contenedores](../diagramas/c4_2_contenedores.png)

| Contenedor | Tecnología | Responsabilidad |
|---|---|---|
| Aplicación web (dashboard) | Python 3.14, Flask, Jinja2, Plotly, MSAL; Waitress | Pantallas, autenticación, indicadores, conciliación, exportación, actualizaciones y registro de accesos. |
| Base de datos AUDITA | SQL Server | Histórico conciliado, ejecuciones y errores. El dashboard solo la lee. |
| Base del dashboard | SQLite (script listo para SQL Server) | Cuentas autorizadas, roles, acciones y registro de accesos. |
| Proceso de integración | Python, pandas, requests, pyodbc | Lee U+, consulta DEC5, concilia y actualiza el histórico por lotes. |
| Orquestador | Power Automate | Ejecuta el proceso una vez al día y alerta en Teams si falla. |

## Nivel 3: componentes de la aplicación web

![Diagrama de componentes](../diagramas/c4_3_componentes.png)

| Capa | Componentes | Puede depender de |
|---|---|---|
| Presentación (`app/web`) | Autenticación, protección de formularios, pantallas, administración, errores, plantillas | Servicios y dominio |
| Servicios (`app/servicios`) | Documentos, indicadores, gráficos, exportación, conciliación, actualizaciones, acceso | Dominio y repositorios (interfaces) |
| Dominio (`app/dominio`) | Estados de firma, filtros, roles y acciones, tipos de diferencia, actualizaciones | Solo la biblioteca estándar de Python |
| Datos (`app/datos`) | Repositorios del histórico (con caché), actualizaciones, seguridad y demostración | Dominio |
| Arranque (`app/__init__.py`, `config.py`) | Fábrica de la aplicación y configuración validada | Todas |

La regla de dependencias la verifica automáticamente una prueba de arquitectura en cada commit.

## Despliegue en producción

![Diagrama de despliegue](../diagramas/despliegue.png)

IIS termina HTTPS con el certificado del dominio institucional y reenvía las solicitudes al dashboard (Waitress),
que solo escucha en el propio servidor. El paso a producción solo cambia el archivo de configuración. Pasos en
[despliegue.md](despliegue.md).

## Principios de diseño y patrones

| Principio o patrón | Dónde se aplica | Por qué |
|---|---|---|
| Responsabilidad única | Un módulo por responsabilidad; las pantallas no calculan | Cada cambio de negocio toca un solo módulo |
| Abierto/cerrado · **Decorador** | `HistoricoEnCache` envuelve a cualquier repositorio | La caché se agregó sin modificar la lectura de SQL Server |
| Sustitución de Liskov | Repositorios de SQL Server, caché, demostración y pruebas | Son intercambiables: demo y pruebas usan el mismo código |
| Segregación de interfaces · **Repositorio** | `RepositorioHistorico`, `RepositorioActualizaciones`, `RepositorioSeguridad` | Cada servicio depende solo de lo que usa |
| Inversión de dependencias · **Fábrica** | `crear_app()` y `crear_app_demo()` | Las conexiones se crean en un solo lugar y se inyectan |
| Decorador de funciones | `requiere_sesion(admin)` | La regla de acceso se aplica igual en todas las pantallas |
| Plantilla compartida | `_tabla_documentos.html`, `_filtros.html` | Documentos y Conciliación reutilizan la tabla sin duplicar código |

## Decisiones técnicas

| Decisión | Alternativa descartada | Justificación |
|---|---|---|
| Flask con Jinja2 | Streamlit, Django | Control del inicio de sesión y la seguridad con un marco liviano |
| pandas sobre el histórico en memoria | Una consulta SQL por clic | Los datos cambian una vez al día; respuesta ~1 s y reglas probadas sin base |
| Plotly | Chart.js, Matplotlib | Gráficos interactivos desde Python |
| MSAL para Entra ID | OpenID Connect a mano | Biblioteca oficial; menos errores de seguridad |
| Waitress detrás de IIS | Servidor de desarrollo de Flask | Estable en Windows; IIS aporta HTTPS y dominio |
| SQLite en el ambiente de pruebas | Tablas nuevas en AUDITA | No hay base de pruebas y AUDITA no se modifica sin aprobación |
| Bibliotecas de interfaz locales | CDN | El servidor puede no tener salida a internet |
| pytest, Hypothesis, Playwright, Ruff, pip-audit | unittest y revisión manual | Pruebas automáticas en todos los niveles y revisión continua |
| Modo demostración | Presentar solo con datos reales | Presentar y documentar sin AUDITA ni datos personales |
