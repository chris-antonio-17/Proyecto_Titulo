# Revisión de seguridad (OWASP Top 10, 2021)

Revisión final exigida por RNF_04 («0 vulnerabilidades de riesgo alto de la lista OWASP Top 10»). Para cada
categoría se indica el control aplicado y la evidencia que lo respalda. Fecha de la revisión: 21-12-2026.

| Categoría | Control aplicado en el dashboard | Evidencia | Resultado |
|---|---|---|---|
| A01 Control de acceso roto | Todas las pantallas exigen sesión de una cuenta autorizada; las de administración exigen el rol ADMIN (403 en otro caso); una cuenta revocada pierde la sesión en su siguiente acción. | `test_web.py`, `test_registro_accesos.py`, `test_actualizaciones.py` | Sin hallazgos |
| A02 Fallas criptográficas | En producción: HTTPS en IIS, cookie de sesión `Secure`, cabecera HSTS. Sesión firmada con una clave de 32+ caracteres que vive en `.env`. Sin datos personales en la URL. | `test_produccion.py`; búsqueda de credenciales en los 58 commits del historial: 0 coincidencias | Sin hallazgos. Observación: la conexión a SQL Server usa `TrustServerCertificate`; en producción conviene que TI instale un certificado válido en el servidor de base de datos. |
| A03 Inyección | Consultas SQL fijas o parametrizadas (ningún dato del usuario se concatena en SQL); plantillas con escape automático; el JSON de los gráficos se escapa para insertarlo en `<script>`; el HTML de los mensajes del proveedor se elimina antes de mostrarlo. | `test_seguridad.py` (inyección en un nombre de carrera), `test_actualizaciones.py` | Corregido durante la revisión (escape del JSON de los gráficos) |
| A04 Diseño inseguro | Privilegio mínimo: cuenta de base de datos de solo lectura; el modo de pruebas solo acepta conexiones del mismo equipo y la configuración impide publicarlo o usarlo detrás de un proxy. | `test_acceso_exportacion_datos.py` (configuración), `test_web.py` | Sin hallazgos |
| A05 Configuración de seguridad incorrecta | Servidor Waitress (sin modo de depuración); páginas de error en español sin detalles técnicos; cabeceras `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Cache-Control: no-store`; IIS sin `X-Powered-By`. | `test_seguridad.py`, `test_proteccion.py` (error 500 sin detalles) | Sin hallazgos |
| A06 Componentes vulnerables y desactualizados | Versiones fijas en `requirements.txt`; auditoría con `pip-audit` contra la base de vulnerabilidades de PyPI. | `pip-audit`: «No known vulnerabilities found» en dependencias de producción y de desarrollo (21-12-2026) | Sin hallazgos |
| A07 Fallas de identificación y autenticación | Ingreso con Microsoft Entra ID (cuenta institucional con MFA, sin contraseñas propias); la sesión se renueva al ingresar (contra la fijación de sesión) y se cierra tras 30 minutos sin actividad; cookie `HttpOnly` y `SameSite=Lax`. | `test_inactividad.py`, `test_seguridad.py` | Sin hallazgos. Pendiente de TI: registrar la aplicación en Entra ID para activar el ingreso con MFA. |
| A08 Fallas de integridad de software y datos | Token antifalsificación (CSRF) en todos los formularios; dependencias instaladas solo desde PyPI con versión fija; verificación automática antes de cada commit; no se deserializan datos externos. | `test_proteccion.py` | Sin hallazgos |
| A09 Fallas de registro y monitoreo | Registro de accesos (ingresos, rechazos, cierres —incluido por inactividad— y exportaciones con IP real); archivo de errores rotativo; alerta en Teams cuando falla la actualización diaria. | `test_registro_accesos.py`, `test_produccion.py` (IP real detrás del proxy) | Sin hallazgos |
| A10 Falsificación de solicitudes del lado del servidor (SSRF) | La aplicación no descarga direcciones recibidas del usuario: el enlace a DEC5 lo abre el navegador del usuario. | Revisión del código | No aplica |

**Conclusión:** no quedan vulnerabilidades de riesgo alto. Se corrigió un hallazgo (A03) y quedan dos
recomendaciones que dependen de Soporte TI: activar el registro en Entra ID y usar un certificado válido en
SQL Server.
