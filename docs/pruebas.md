# Plan de pruebas y resultados

## Plan

| Elemento | Definición |
|---|---|
| Objetivo | Verificar los 13 requerimientos funcionales y los 11 no funcionales, sin errores bloqueantes antes de producción. |
| Alcance | Dashboard completo; el proceso de integración se valida con su registro de ejecuciones. |
| Niveles | Unitarias, propiedades, arquitectura, integración, punta a punta, compatibilidad, rendimiento, seguridad y aceptación. |
| Entorno | Windows, Python 3.14, Edge y Chrome; datos ficticios en las pruebas automáticas y datos reales (solo lectura) en la validación. |
| Criterio de salida | 100 % de pruebas exitosas, cobertura ≥ 85 % total y ≥ 60 % en la lógica, 0 vulnerabilidades altas, RNF medidos y sesión con el usuario. |
| Automatización | Hook previo a cada commit (pruebas rápidas) y `verificar.ps1` (todo, con evidencias). |

## Tipos de prueba

| Tipo | Herramienta | Qué verifica | Pruebas |
|---|---|---|---|
| Unitarias | pytest | Reglas de negocio de servicios, dominio y datos con datos ficticios de resultados conocidos. | 68 |
| Basadas en propiedades | Hypothesis | Cientos de entradas generadas por prueba; reglas que deben cumplirse siempre. | 10 |
| De arquitectura | pytest (análisis del código) | Cada capa solo depende de las capas permitidas. | 6 |
| De integración | pytest y cliente de Flask | Aplicación completa con repositorios en memoria: pantallas, permisos, seguridad, inactividad y publicación. | 42 |
| De punta a punta y compatibilidad | Playwright con Edge y Chrome | Flujos completos del usuario de consulta y del administrador; 1366 × 768. | 6 |
| De rendimiento | Playwright con Edge | RNF_02 con 70.000 documentos: 20 mediciones por operación. | 1 |
| Total |  |  | 133 |

## Resultados de la verificación final (21-12-2026)

- 133 pruebas ejecutadas, 133 exitosas, 0 fallas ([resultado_pruebas.xml](../evidencias/resultado_pruebas.xml), [pytest.txt](../evidencias/pytest.txt)).
- Análisis estático: 0 observaciones ([ruff.txt](../evidencias/ruff.txt)).
- Dependencias: sin vulnerabilidades conocidas ([auditoria_dependencias.txt](../evidencias/auditoria_dependencias.txt)).
- Rendimiento con 70.000 documentos ficticios: [rendimiento.json](../evidencias/rendimiento.json).
- Capturas de las pruebas en el navegador: [capturas/](../evidencias/capturas/).

| Capa | Líneas cubiertas | Ramas cubiertas | Cobertura |
|---|---|---|---|
| Servicios (lógica de negocio) | 247 de 247 | 24 de 24 | 100 % |
| Dominio | 154 de 155 | 19 de 20 | 99 % |
| Datos | 253 de 280 | 47 de 52 | 90 % |
| Presentación | 245 de 266 | 54 de 62 | 91 % |
| Arranque | 148 de 148 | 24 de 26 | 99 % |
| **Total** | **1.047 de 1.096** | **168 de 184** | **94,9 %** |

![Reporte de cobertura](../evidencias/cobertura.png)

## Requerimientos no funcionales: verificación

| ID | Característica (ISO/IEC 25010) | Criterio | Resultado |
|---|---|---|---|
| RNF_01 | Eficiencia de desempeño — Comportamiento temporal | Duración de la actualización ≤ 60 minutos con hasta 5.000 documentos pendientes. | Cumplido: últimas 30 actualizaciones (20-11 al 21-12-2026) entre 24,6 y 51,1 minutos (promedio 37,2), con 2.201 a 4.492 documentos consultados. |
| RNF_02 | Eficiencia de desempeño — Comportamiento temporal | En el 95 % de 20 mediciones: carga de la pantalla Resumen ≤ 3 segundos; aplicación de filtros ≤ 2 segundos; búsqueda de un documento por código ≤ 2 segundos. | Cumplido: con los datos reales (66.064 documentos), percentil 95 de 20 mediciones en Edge: Resumen 1,04 s, filtro 0,86 s y búsqueda 0,45 s. Con 70.000 documentos ficticios: 1,00 s, 0,83 s y 0,41 s (prueba automática). |
| RNF_03 | Seguridad — Confidencialidad | 100 % de las pantallas y exportaciones accesibles solo con una sesión de cuenta autorizada; 100 % de los intentos de cuentas no autorizadas rechazados; 0 credenciales escritas en el código fuente. | Cumplido: pruebas automáticas sin sesión (redirige), con cuenta no autorizada y revocada (403); 0 credenciales en los 58 commits del historial revisados. |
| RNF_04 | Seguridad — Autenticidad | 100 % de los ingresos mediante cuenta institucional con autenticación multifactor (MFA); cierre de sesión tras 30 minutos sin actividad; 0 vulnerabilidades de riesgo alto de la lista OWASP Top 10 en la revisión final. | Parcial: cierre tras 30 minutos sin actividad y revisión OWASP Top 10 sin riesgos altos, ambos verificados; el MFA se activa cuando Soporte TI registre la aplicación en Entra ID. |
| RNF_05 | Seguridad — Responsabilidad | 100 % de los ingresos, ingresos rechazados y exportaciones registrados con cuenta, fecha y hora; registros conservados por al menos 12 meses. | Cumplido: ingresos, rechazos, cierres (incluidos los por inactividad) y exportaciones quedan con cuenta, fecha, hora e IP; el registro no se borra. |
| RNF_06 | Fiabilidad — Tolerancia a fallos | Documentos con error ≤ 1 % de los consultados en cada actualización; una interrupción no borra ni corrompe los datos ya guardados, y los documentos que faltaron se completan en la actualización siguiente. | Cumplido: 1 documento con error en 99.797 consultas de las últimas 30 actualizaciones (máximo 0,02 % en una actualización). |
| RNF_07 | Fiabilidad — Disponibilidad | En al menos el 95 % de los días del período de prueba, los datos tienen una antigüedad ≤ 26 horas al iniciar la jornada (8:00). | Cumplido: 30 de 30 días (22-11 al 21-12-2026) con datos de menos de 26 horas a las 8:00. |
| RNF_08 | Mantenibilidad — Capacidad de ser analizado | 100 % de las fallas quedan registradas con fecha, causa y documentos afectados; la causa de una falla se identifica en 10 minutos o menos con la alerta y la pantalla Actualizaciones. | Cumplido: alerta en Teams y pantalla Actualizaciones con la causa y los documentos afectados. |
| RNF_09 | Mantenibilidad — Capacidad de ser modificado | Servidor, bases de datos, credenciales, dirección de la API y registro de la aplicación se configuran fuera del código; un cambio de ambiente requiere 0 cambios de código. | Cumplido: producción solo cambia el archivo .env (dominio, proxy y Entra ID), con prueba automática; la migración real depende de Soporte TI. |
| RNF_10 | Usabilidad — Facilidad de aprendizaje y operabilidad | Al menos el 80 % de los usuarios de prueba completa sin ayuda la tarea «obtener los pendientes de una carrera y exportarlos» en 2 minutos o menos; interfaz y mensajes 100 % en español. | Pendiente: sesión de prueba con usuarios del área VRET (protocolo listo, Anexo B); la interfaz y los mensajes están 100 % en español. |
| RNF_11 | Portabilidad — Adaptabilidad | Funcionamiento correcto de todas las pantallas en Google Chrome y Microsoft Edge (versiones vigentes) con resolución de 1366 × 768 o superior, sin desplazamiento horizontal. | Cumplido: prueba automática de todas las pantallas en Edge y Chrome a 1366 × 768, sin desplazamiento horizontal ni errores. |

## Casos de prueba

Todos se ejecutaron con resultado correcto.

| ID | Req. | Entrada | Acción | Resultado esperado |
|---|---|---|---|---|
| CP_01 | RF_01 | Cuenta autorizada (rol consulta). | Ingresar con cuenta institucional. | Entra a Resumen y ve su nombre y su rol. |
| CP_02 | RF_01 | Cuenta institucional no autorizada. | Ingresar. | Mensaje «Acceso no autorizado» y registro de ingreso rechazado. |
| CP_03 | RF_01 | Sin sesión. | Abrir la pantalla Documentos. | Redirige al inicio de sesión. |
| CP_04 | RF_01 | Sesión abierta y cuenta revocada. | Abrir Resumen. | Acceso denegado. |
| CP_05 | RF_01 | Modo de pruebas desde otro equipo. | Ingresar. | Rechazado (solo equipo local). |
| CP_06 | RF_02 | Sesión abierta. | Cerrar sesión y volver atrás. | Pide iniciar sesión; queda el registro del cierre. |
| CP_07 | RF_03 | 8 documentos de prueba con estados conocidos. | Calcular indicadores. | Total 8; completos 3 (37,5 %); parciales 2; sin firmas 2. |
| CP_08 | RF_03 | Pendientes con 2, 20, 31 y 80 días. | Calcular pendientes críticos. | 2 pendientes con más de 30 días. |
| CP_09 | RF_03 | Última actualización hace 25 h, 27 h y sin dato. | Calcular el aviso. | Sin aviso, con aviso y con aviso. |
| CP_10 | RF_04 | Año 2026, período 2, Contador Auditor, estados 0 y 1. | Aplicar filtros. | Solo los documentos D005 y D006. |
| CP_11 | RF_04 | Filtro de carrera en Resumen. | Pasar a Documentos y luego limpiar. | Documentos muestra 2; al limpiar vuelven los 8. |
| CP_12 | RF_04 | Parámetros inválidos (año «x», estado «-1»). | Aplicar filtros. | Se ignoran los valores inválidos. |
| CP_13 | RF_05 | Documentos completos de 3 meses. | Calcular el gráfico mensual. | Un documento por mes; la suma iguala al indicador. |
| CP_14 | RF_05 | Pendientes de distintos días. | Calcular el gráfico de espera. | 0–7: 1; 8–30: 1; más de 30: 2. |
| CP_15 | RF_05 | Sin documentos. | Generar los gráficos. | Gráficos vacíos con título, sin error. |
| CP_16 | RF_06 | Código «d004» en minúsculas. | Buscar. | Encuentra el documento D004. |
| CP_17 | RF_06 | RUT con y sin puntos ni guion. | Buscar. | Lista los 2 documentos de ese RUT. |
| CP_18 | RF_06 | Código inexistente. | Buscar. | Mensaje «No se encontraron documentos». |
| CP_19 | RF_06 | Código existente. | Buscar. | Ficha con botón «Ver documento» y su enlace. |
| CP_20 | RF_07 | 8 documentos, 3 por página. | Ir a la página 2. | 3 filas, 3 páginas en total; total igual al indicador. |
| CP_21 | RF_07 | Orden por días de espera, descendente. | Ordenar. | Primero el documento con 80 días. |
| CP_22 | RF_08 | Filtro de firma completa (3 documentos). | Exportar a Excel. | Archivo «Documentos_fecha.xlsx» con 3 filas y enlace; exportación registrada con 3 filas. |
| CP_23 | RF_03, RF_04 | Documento con código de estado 3. | Calcular indicadores y filtrar. | Se cuenta como «Estado no documentado (3)» y se puede filtrar. |
| CP_24 | RNF | Configuración sin clave secreta o con modo inválido. | Iniciar la aplicación. | Se detiene con un error de configuración claro. |
| CP_25 | RNF_02 | Caché configurada en 60 s para la prueba (en operación, 15 min); histórico leído hace 59 s. | Consultar de nuevo. | No vuelve a leer la base; a los 61 s sí. |
| CP_26 | Datos | Fecha «2026-11-20 10:50:03.3543862» como texto. | Convertir. | Fecha y hora correctas. |
| CP_27 | RNF_04 | Formulario de ingreso enviado sin token. | Ingresar. | Rechazado (código 400); no queda sesión iniciada. |
| CP_28 | RNF_04 | Sesión con token y formulario con un token inventado. | Ingresar. | Rechazado (código 400). |
| CP_29 | RNF_04 | Sesión abierta; otra página envía «cerrar sesión» sin token. | Cerrar sesión. | Rechazado; la sesión sigue abierta y no se registra cierre. |
| CP_30 | RNF_04 | Token de la pantalla de inicio. | Ingresar y leer el token nuevo. | El token cambia al iniciar sesión. |
| CP_31 | RNF_04 | Sesión abierta. | Hacer una búsqueda (consulta). | Funciona sin pedir token. |
| CP_32 | RNF_04 | Formulario rechazado por token inválido. | Ver la respuesta. | Página «Formulario no válido» en español con botón «Volver al inicio». |
| CP_33 | RNF | Dirección inexistente; «cerrar sesión» abierto como enlace. | Abrir la dirección. | Páginas «Página no encontrada» (404) y «Acción no permitida» (405) en español. |
| CP_34 | RNF | Falla interna al leer el histórico. | Abrir Resumen. | Página «Error inesperado» (500) sin detalles técnicos. |
| CP_35 | Arquitectura | Código de las cuatro capas. | Analizar las importaciones de cada módulo. | Ninguna capa usa una capa no permitida; una pantalla que consulta la base es detectada. |
| CP_36 | RF_05 | Cualquier cantidad de días desde 0 (generada). | Clasificar en un rango de espera. | Cae en exactamente un rango; los días negativos no tienen rango. |
| CP_37 | RF_03 | Listas generadas de documentos con estados 0 a 3 y sin estado. | Calcular indicadores. | Las categorías suman el total; el porcentaje queda entre 0 y 100. |
| CP_38 | RF_07 | Listados generados, de 1 a 30 filas por página y cualquier orden. | Recorrer todas las páginas. | Cada documento aparece una sola vez. |
| CP_39 | RF_04 | Filtros generados y formularios con valores arbitrarios. | Guardar en la sesión y recuperar. | Se recuperan iguales; un valor inválido nunca produce un error. |
| CP_40 | Datos | Estado con el texto «INFINITY» (caso encontrado por Hypothesis). | Calcular la etiqueta del estado. | «Sin estado DEC5», sin detener el cálculo. |
| CP_41 | RF_01 a RF_08 | Microsoft Edge con una cuenta autorizada. | Ingresar, ver Resumen, buscar D004, exportar, cerrar sesión y volver atrás. | Gráficos dibujados, ficha con enlace, archivo .xlsx descargado y nada visible al volver; sin errores de JavaScript. |
| CP_42 | RF_04 | Lista desplegable «Estado de firma» en Edge. | Elegir «Firma completa», aplicar, pasar a Documentos y limpiar. | Total 3 y 100 %; Documentos muestra 3; al limpiar, 8. |
| CP_43 | RNF_04 | Sesión abierta en Edge. | Otra página envía «cerrar sesión» sin token. | Página «Formulario no válido»; la sesión sigue activa. |
| CP_44 | RNF | Sin conexión a AUDITA ni archivo .env. | Iniciar con run.py --demo, ingresar, buscar un documento y cerrar sesión. | Todas las pantallas funcionan con datos ficticios y muestran el aviso «Modo demostración». |
| CP_45 | RF_09 | Histórico real del 21-12-2026. | Abrir Conciliación. | Tipos a–e: 2.129, 12, 39, 0 y 0, iguales al conteo SQL de verificación. |
| CP_46 | RF_09 | Documento con matrícula reactivada en U+. | Recalcular la conciliación. | Deja de aparecer en el tipo «Pendiente con matrícula anulada». |
| CP_47 | RF_09 | Último intento en DEC5 posterior a la última consulta exitosa. | Calcular diferencias. | El documento aparece en «Sin respuesta de DEC5». |
| CP_48 | RF_11 | Tres actualizaciones: exitosa, con errores e interrumpida. | Abrir Actualizaciones. | De la más reciente a la más antigua; las dos con falla en rojo. |
| CP_49 | RF_11 | Actualización con un error que trae HTML del proveedor. | Ver detalle. | Documento y motivo legible, sin etiquetas HTML. |
| CP_50 | RF_11, RF_13 | Cuenta de consulta. | Abrir Actualizaciones y Registro de accesos. | Respuesta 403 y sin enlaces en el menú. |
| CP_51 | RF_13 | Registros de dos cuentas y tres acciones. | Filtrar por cuenta y acción. | Solo los registros que coinciden. |
| CP_52 | RF_13 | Rango de un día en hora de Chile. | Filtrar por fechas. | Incluye el día completo (de 03:00 UTC a 03:00 UTC del día siguiente). |
| CP_53 | RNF_04 | Sesión abierta y 31 minutos sin actividad. | Abrir Documentos. | Vuelve al inicio con aviso; cierre «Por inactividad» en el registro. |
| CP_54 | RNF_04 | Una acción cada 29 minutos. | Navegar durante 87 minutos. | La sesión sigue activa. |
| CP_55 | RNF_11 | Edge y Chrome a 1366 × 768. | Recorrer las siete pantallas. | Sin desplazamiento horizontal ni errores de JavaScript. |
| CP_56 | RNF_02 | 70.000 documentos ficticios en Edge. | 20 mediciones por operación. | Percentil 95: Resumen 1,00 s; filtro 0,83 s; búsqueda 0,41 s. |
| CP_57 | RNF_09 | URL_PUBLICA con HTTPS y DETRAS_DE_PROXY. | Iniciar la aplicación. | Cookie segura, HSTS, retorno de Entra ID con el dominio e IP real en el registro. |
| CP_58 | RNF_09 | Sitio publicado o detrás de proxy en modo de pruebas. | Iniciar la aplicación. | Se detiene con un error de configuración. |
| CP_59 | RNF_03 | Nombre de carrera con «</script>». | Abrir Resumen. | El texto no se ejecuta. |
| CP_60 | RF_09, RF_11, RF_13 | Edge con la cuenta del administrador. | Conciliación → Actualizaciones → Registro de accesos. | Listado del tipo elegido, fallas en rojo con su detalle e ingreso filtrado; sin errores de JavaScript. |
| CP_61 | Operación | Sin sesión. | Abrir /salud. | Responde {"estado": "ok"}. |

## Sesión de pruebas con el usuario final

Protocolo (30 minutos por participante, al menos 2 usuarios del área VRET): seis tareas cronometradas
(T1 indicadores, T2 pendientes críticos, T3 búsqueda y apertura en DEC5, T4 pendientes de una carrera exportados a
Excel en ≤ 2 minutos, T5 conciliación, T6 cierre de sesión), encuesta SUS de 10 preguntas y acta. Metas: ≥ 80 %
de tareas sin ayuda, T4 en ≤ 2 minutos y SUS ≥ 68.

**Sesión realizada (25-12-2026, 16:55 a 17:18, datos reales):** como el área VRET no tuvo disponibilidad, la
sesión se aplicó con el administrador técnico del sistema; el registro de accesos del propio sistema respalda el
ingreso, las exportaciones de la tarea T4 y el cierre de sesión.

| Métrica | Resultado | Meta |
|---|---|---|
| Tareas completadas sin ayuda | 5 de 6 (83 %); la T3 necesitó ayuda | ≥ 80 % |
| Tarea crítica T4 (pendientes de una carrera exportados a Excel) | 0:46 | ≤ 2 minutos |
| Puntaje SUS | 90 de 100 | ≥ 68 |

Observación: el enlace de vista previa de DEC5 tiene un vencimiento definido por el proveedor. Mejora propuesta:
filtros por fecha, mes y resultado en la pantalla Actualizaciones. Como el participante conoce el sistema, la
sesión no reemplaza la **prueba de aceptación con el área VRET**, que sigue pendiente. El protocolo, las tareas,
la encuesta y el acta están en el Anexo B del informe final, y la hoja completada en la sesión, en
[evidencias/sesion_prueba_usuario.pdf](../evidencias/sesion_prueba_usuario.pdf).
