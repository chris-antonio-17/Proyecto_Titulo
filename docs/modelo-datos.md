# Modelo de datos

## Modelo entidad-relación conceptual

![Modelo entidad-relación](../diagramas/modelo_entidad_relacion.png)

| Relación | Cardinalidad | Significado |
|---|---|---|
| TIPO_CARRERA clasifica CARRERA | 1 : N | Cada carrera es de un tipo (profesional o técnica). |
| CARRERA imparte DOCUMENTO_FIRMA | 1 : N | Cada documento corresponde a una carrera. |
| ESTUDIANTE firma DOCUMENTO_FIRMA | 1 : N | Un estudiante tiene un documento por período. |
| ESTADO_FIRMA clasifica DOCUMENTO_FIRMA | 1 : N | Cada documento tiene un estado de firma en DEC5. |
| EJECUCION registra ERROR_CONSULTA | 1 : N | Una actualización diaria puede registrar varios errores. |
| DOCUMENTO_FIRMA falla en ERROR_CONSULTA | 1 : N | Un documento puede fallar en varias actualizaciones. |
| ROL asigna CUENTA_AUTORIZADA | 1 : N | Cada cuenta tiene un rol: consulta o administrador técnico. |
| ACCION tipifica REGISTRO_ACCESO | 1 : N | Cada registro es un ingreso, rechazo, cierre o exportación. |

## Esquema físico

### Histórico de firmas (AUDITA, solo lectura para el dashboard)

| Columna | Tipo | Nulo | Clave | Descripción |
|---|---|---|---|---|
| CODIGODOCUMENTO | NVARCHAR(100) | No | PK | Código del documento en DEC5 y U+ (llave de conciliación) |
| ID | BIGINT | Sí | | Identificador del registro de firma en U+ |
| RUT / NOMBRE_ALUMNO | NVARCHAR(20) / (300) | Sí | | Estudiante, tal como figura en el documento |
| CODCARR / NOMBRE_CARRERA / TIPO_CARR | NVARCHAR(50) / (300) / (150) | Sí | | Carrera del documento |
| ANO / PERIODO | INT | Sí | | Año y período académico |
| FIRMADO / ESTADO | NVARCHAR(50) / (100) | Sí | | Indicador de firma y estado del registro en U+ |
| FECHA_FIRMA | DATE | Sí | | Fecha de firma del estudiante según U+ |
| DEC5_STATE | TINYINT | Sí | IX | Estado de firma informado por DEC5 |
| DEC5_DATE | DATETIME2 | Sí | | Fecha del documento en DEC5 |
| DEC5_FILE_PREVIEW | NVARCHAR(MAX) | Sí | | Enlace a la vista previa del documento |
| FECHA_PRIMERA_CARGA / FECHA_ULTIMA_ACTUALIZACION | DATETIME2 | No | | Trazabilidad de la carga (UTC) |
| FECHA_ULTIMA_CONSULTA_DEC5 / FECHA_ULTIMO_INTENTO_DEC5 | DATETIME2 | Sí | | Última consulta exitosa y último intento en DEC5 |

### Ejecuciones y errores (AUDITA)

| Tabla | Columnas | Claves |
|---|---|---|
| Ejecucion_Log | ID_EJECUCION, AMBIENTE, FECHA_INICIO, FECHA_FIN, REGISTROS_UPLUS, CONSULTAS_DEC5, OMITIDOS_FIRMADOS, ERRORES_DEC5, ESTADO, MENSAJE | PK ID_EJECUCION |
| Error | ID_ERROR, ID_EJECUCION, CODIGODOCUMENTO, RUT, MENSAJE_ERROR, FECHA_ERROR | PK ID_ERROR; FK ID_EJECUCION; referencia lógica a CODIGODOCUMENTO |

### Tablas del dashboard

| Tabla | Columnas | Claves y restricciones |
|---|---|---|
| rol | codigo, descripcion | PK codigo (CONSULTA, ADMIN) |
| accion | codigo, descripcion | PK codigo (INGRESO, INGRESO_RECHAZADO, CIERRE_SESION, EXPORTACION) |
| cuenta_autorizada | correo, nombre, codigo_rol, vigente, solicitado_por, fecha_alta | PK correo; FK codigo_rol → rol; CHECK vigente IN (0, 1) |
| registro_acceso | id_registro, fecha_hora_utc, correo, codigo_accion, detalle, filas, direccion_ip | PK id_registro; FK codigo_accion → accion; índices por fecha y correo |

El acceso se revoca marcando la cuenta como no vigente, para conservar la trazabilidad. `registro_acceso.correo`
no es clave foránea porque también registra intentos de cuentas no autorizadas.

## Normalización

- **1FN:** atributos atómicos, sin grupos repetidos, cada tabla con clave primaria.
- **2FN:** claves primarias de una sola columna: no hay dependencias parciales.
- **3FN:** sin dependencias transitivas; las descripciones de rol y acción están en sus propias tablas.
- **Desnormalización controlada en el histórico:** guarda el nombre del estudiante y de la carrera tal como estaban
  al emitir el documento (en los datos reales, 135 RUT y 4 códigos de carrera tienen más de un nombre). Tiene un
  solo proceso que escribe y el dashboard solo la lee. La tabla de errores repite el RUT por la misma razón: es un
  registro de eventos que no se actualiza.
