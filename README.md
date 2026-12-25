# Monitoreo de Firmas Electrónicas DEC5

Sistema que consolida cada día el estado de firma electrónica de los contratos de rematrícula y lo presenta en
un dashboard web para el área VRET del Instituto Profesional IPLACEX. Proyecto de título de Ingeniería en
Informática (Taller de Integración Profesional, IF406IINF — Instituto Profesional San Sebastián).

> **Este repositorio contiene la documentación del proyecto, no el código fuente.** Ver
> [Confidencialidad del código](#confidencialidad-del-código).

**Documentos para revisar:** [Informe final del proyecto](entregas/Informe_Final_del_Proyecto.pdf) ·
[Manual de usuario](manuales/Manual_de_Usuario.pdf) · [Informe ejecutivo](manuales/Informe_Ejecutivo.pdf) ·
[Sesión de prueba con usuario](evidencias/sesion_prueba_usuario.pdf)

## El problema y la solución

Los contratos de rematrícula se generan en **U+** (sistema académico) y se firman en **DEC5** (plataforma de firma
electrónica de Sovos). El estado de la firma se revisaba documento por documento, sin histórico y sin contrastarlo
con U+. El sistema resuelve esto en dos partes:

1. **Proceso de integración diario** (en producción desde octubre de 2026): lee U+, consulta DEC5, concilia por
   código de documento, guarda el histórico en SQL Server y avisa en Microsoft Teams si falla.
2. **Dashboard web en Python** (este proyecto): acceso con la cuenta institucional, indicadores, gráficos, filtros,
   búsqueda, listado, exportación a Excel, conciliación U+ / DEC5, estado de las actualizaciones y registro de
   accesos.

## Funcionalidades (13 de 13 requerimientos funcionales)

| RF | Funcionalidad | Pantalla | Rol |
|---|---|---|---|
| RF_01 | Ingreso con la cuenta institucional (Microsoft Entra ID, MFA) y lista de cuentas autorizadas | Inicio de sesión | Todos |
| RF_02 | Cierre de sesión manual y por 30 minutos de inactividad | Menú | Todos |
| RF_03 | Seis indicadores y aviso de datos desactualizados | Resumen | Todos |
| RF_04 | Seis filtros de selección múltiple, persistentes entre pantallas | Resumen, Documentos | Todos |
| RF_05 | Tres gráficos interactivos | Resumen | Todos |
| RF_06 | Búsqueda por código o RUT, ficha y enlace al documento en DEC5 | Documentos | Todos |
| RF_07 | Listado de 25 documentos por página, ordenable | Documentos | Todos |
| RF_08 | Exportación a Excel del listado filtrado (queda registrada) | Documentos | Todos |
| RF_09 | Conciliación U+ / DEC5: cinco tipos de diferencia y sus documentos | Conciliación | Todos |
| RF_10 | Actualización diaria del histórico | Proceso de integración | Tarea programada |
| RF_11 | Últimas 30 actualizaciones, fallas en rojo y documentos con error | Actualizaciones | Administrador técnico |
| RF_12 | Alerta en Microsoft Teams si la actualización falla | Proceso de integración | Administrador técnico |
| RF_13 | Registro de accesos filtrable por cuenta, acción y fechas | Accesos | Administrador técnico |

![Pantalla Resumen (modo demostración, datos ficticios)](manuales/capturas/manual_02_resumen.png)

## Tecnologías

Python 3.14 · Flask · Jinja2 · pandas · Plotly · Bootstrap 5 · MSAL (Microsoft Entra ID) · Waitress · IIS ·
SQL Server · SQLite · Git. Pruebas y calidad: pytest, Hypothesis, Playwright, Ruff, pip-audit. Integración
diaria: Power Automate.

## Arquitectura

Aplicación Flask en cuatro capas (presentación, servicios, dominio y datos), documentada con el modelo C4. Una
prueba automática verifica que cada capa solo dependa de las permitidas.

![Diagrama de contenedores (C4, nivel 2)](diagramas/c4_2_contenedores.png)

Detalle en [docs/arquitectura.md](docs/arquitectura.md) y modelo de datos en
[docs/modelo-datos.md](docs/modelo-datos.md).

## Instalación

Estas instrucciones aplican al código entregado de forma privada (ver confidencialidad).

Requisitos: Windows, Python 3.14 y el driver ODBC de SQL Server (17 o 18) para los datos reales.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env      # completar: credenciales de solo lectura, clave de sesión y datos de Entra ID
.\.venv\Scripts\python.exe gestionar_cuentas.py autorizar correo@dominio "Nombre" ADMIN
```

El archivo `.env` nunca se versiona. La aplicación valida la configuración al iniciar y se detiene con un mensaje
claro si falta un dato.

## Ejecución

```powershell
.\.venv\Scripts\python.exe run.py                  # http://127.0.0.1:8050 con los datos de AUDITA
.\.venv\Scripts\python.exe run.py --demo           # datos ficticios, sin AUDITA ni .env (presentaciones)
```

- **Modo de pruebas:** mientras Soporte TI no registre la aplicación en Entra ID, el ingreso usa la cuenta
  configurada y solo funciona desde el mismo equipo. La configuración impide publicar el sitio en este modo.
- **Modo demostración:** mismo sistema con datos ficticios y un aviso en todas las pantallas.
- **Producción:** IIS con HTTPS en el dominio institucional; ver [docs/despliegue.md](docs/despliegue.md).

## Pruebas y calidad

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\verificar.ps1     # análisis estático, todas las pruebas, auditoría de dependencias y evidencias
```

Resultado de la verificación final (21-12-2026, repetida el 25-12-2026 con el mismo resultado), con sus evidencias
en [evidencias/](evidencias/):

| Verificación | Resultado |
|---|---|
| Pruebas automáticas (unitarias, propiedades, arquitectura, integración, punta a punta, rendimiento) | 133 de 133 exitosas |
| Cobertura de código (líneas y ramas) | 94,9 % total; 100 % en la lógica de negocio |
| Análisis estático (Ruff) | 0 observaciones |
| Vulnerabilidades conocidas en dependencias (pip-audit) | 0 |
| Revisión OWASP Top 10 | Sin riesgos altos ([docs/seguridad.md](docs/seguridad.md)) |
| Rendimiento con datos reales (percentil 95) | Resumen 1,04 s · filtro 0,86 s · búsqueda 0,45 s |

Plan de pruebas y casos en [docs/pruebas.md](docs/pruebas.md).

## Confidencialidad del código

El código fuente **no se publica** por **confidencialidad** exigida por la organización: contiene la lógica de
conexión a sus bases de datos internas, reglas del proceso de rematrícula y la integración con un proveedor
externo, información que la institución no autoriza a divulgar. El código completo y su historial se mantienen en
un repositorio Git privado; este repositorio incluye todo lo demás:

| Carpeta | Contenido |
|---|---|
| [docs/](docs/) | Arquitectura, modelo de datos, rutas HTTP, despliegue, seguridad, pruebas e historial de desarrollo |
| [diagramas/](diagramas/) | Diagramas C4 (contexto, contenedores, componentes), despliegue y MER |
| [evidencias/](evidencias/) | Resultado de las pruebas, cobertura, rendimiento, análisis estático, auditoría y capturas |
| [manuales/](manuales/) | Manual de usuario e informe ejecutivo |
| [entregas/](entregas/) | Informe final del proyecto, que reúne el documento de proyecto y el informe de avance |

La evolución del código es trazable en [docs/historial-desarrollo.md](docs/historial-desarrollo.md): los 65
commits del repositorio privado, con sus fechas y mensajes originales.

## Estado y dependencias de otras áreas

El software está terminado. Quedan pendientes, por depender de otras áreas:

- **Soporte TI:** registrar la aplicación en Microsoft Entra ID (ingreso con Microsoft 365) y entregar el
  servidor, el dominio y el certificado para publicarla.
- **Área VRET:** realizar la prueba de aceptación con sus usuarios. La sesión de prueba ya se aplicó con el
  administrador técnico (5 de 6 tareas sin ayuda, SUS 90); el protocolo está en el Anexo B del informe final.

## Datos

Las imágenes y evidencias de este repositorio no contienen datos personales de estudiantes: las capturas se tomaron con datos
ficticios y las cifras reales son conteos agregados.
