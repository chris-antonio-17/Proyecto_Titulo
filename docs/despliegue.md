# Guía de despliegue en producción

Esta guía es para Soporte TI. Describe cómo publicar el dashboard en un servidor interno, con un dominio y
HTTPS, y qué debe entregar cada área. El sistema ya está preparado para producción; lo que falta depende de
permisos y recursos de la organización.

## 1. Lo que se necesita de Soporte TI

| # | Recurso | Para qué | Estado |
|---|---|---|---|
| 1 | Servidor Windows interno con acceso de red a AUDITA | Ejecutar la aplicación | Pendiente |
| 2 | Nombre de dominio interno (registro DNS), por ejemplo `firmas.<dominio-institucional>` | Dirección con la que entran los usuarios | Pendiente |
| 3 | Certificado TLS para ese dominio | HTTPS | Pendiente |
| 4 | Registro de la aplicación en Microsoft Entra ID, con la dirección de retorno `https://<dominio>/auth/callback` | Ingreso con la cuenta de Microsoft 365 y MFA | Pendiente |
| 5 | Cuenta de servicio con permiso de **solo lectura** sobre las tablas del histórico en AUDITA | Lectura de los datos | Existe la del ambiente de pruebas |
| 6 | Permiso para crear las tablas del dashboard en SQL Server (o una base propia) | Cuentas autorizadas y registro de accesos | Pendiente; mientras, se usa SQLite local |

## 2. Arquitectura de la publicación

```
Usuario (navegador) ──HTTPS──▶ IIS (dominio + certificado) ──HTTP local──▶ Waitress 127.0.0.1:8050 ──▶ AUDITA (solo lectura)
```

- IIS termina HTTPS y reenvía cada solicitud a Waitress, que solo escucha en el propio servidor.
- La aplicación confía en las cabeceras `X-Forwarded-*` de IIS para conocer el esquema, el dominio y la IP
  real del usuario (que queda en el registro de accesos).
- La sesión solo viaja por HTTPS (cookie segura) y el sitio envía la cabecera HSTS.

## 3. Instalación

1. Instalar Python 3.14 y el driver ODBC 18 de SQL Server.
2. Copiar la aplicación en la carpeta definitiva (por ejemplo `D:\Aplicaciones\dashboard`).
3. Crear el entorno e instalar las dependencias de producción:
   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
4. Crear el archivo `.env` a partir de `.env.example` con los valores de producción:
   - `AUTH_MODO=entra` y los tres valores de Entra ID que entrega TI.
   - `URL_PUBLICA=https://<dominio>` y `DETRAS_DE_PROXY=si`.
   - Las credenciales de la cuenta de servicio de solo lectura.
   La aplicación valida estos valores al iniciar y se detiene con un mensaje claro si falta alguno. Un sitio
   publicado **no puede** usar el modo de pruebas: la configuración lo rechaza.
5. Autorizar las cuentas del área VRET y del Administrador técnico:
   ```powershell
   .\.venv\Scripts\python.exe gestionar_cuentas.py autorizar correo@dominio "Nombre" CONSULTA
   .\.venv\Scripts\python.exe gestionar_cuentas.py autorizar correo@dominio "Nombre" ADMIN
   ```
6. Registrar el servicio (tarea programada que inicia con el servidor y se reinicia si falla):
   ```powershell
   .\despliegue\registrar_servicio.ps1 -Carpeta "D:\Aplicaciones\dashboard" -CuentaServicio "DOMINIO\svc_dashboard"
   ```
7. En IIS: crear el sitio con el dominio y el certificado, instalar URL Rewrite y ARR (con el proxy habilitado y
   `preserveHostHeader` activo), permitir la variable `HTTP_X_FORWARDED_PROTO` y copiar `despliegue/web.config`
   en la carpeta del sitio.
8. (Cuando TI autorice) ejecutar `despliegue/tablas_dashboard_sqlserver.sql` para crear las tablas del
   dashboard en SQL Server.

## 4. Verificación después del despliegue

| Verificación | Resultado esperado |
|---|---|
| `https://<dominio>/salud` | `{"estado": "ok"}` |
| `http://<dominio>` | Redirige a HTTPS |
| Ingresar con una cuenta autorizada | Pide la cuenta de Microsoft 365 con MFA y muestra el Resumen |
| Ingresar con una cuenta no autorizada | «Acceso no autorizado» y queda en el registro |
| Pantalla Actualizaciones (Administrador) | Muestra la actualización diaria de hoy |
| Registro de accesos | Muestra la IP real del usuario, no la del servidor |

## 5. Operación

- **Registro de errores:** `logs\dashboard.log` (rotativo, 5 archivos de 2 MB).
- **Reinicio:** `Restart-ScheduledTask "Dashboard Monitoreo de Firmas DEC5"`.
- **Actualizar la versión:** detener la tarea, reemplazar los archivos (sin tocar `.env` ni `instance\`),
  reinstalar dependencias si cambió `requirements.txt` e iniciar la tarea.
- **Dar de baja un acceso:** `gestionar_cuentas.py revocar correo@dominio` (la sesión abierta se cierra en la
  siguiente acción del usuario).
