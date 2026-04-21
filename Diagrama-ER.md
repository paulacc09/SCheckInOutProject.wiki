# Diagrama Entidad-Relación — CheckInOut

## Descripción

El modelo ER representa la estructura de la base de datos del sistema CheckInOut, 
derivado del diagrama de clases. Incluye todas las entidades, atributos, 
tipos de datos, restricciones y relaciones entre tablas.

---

## Diagrama

<img width="3750" height="2813" alt="Blank diagram (3)_page-0001" src="https://github.com/user-attachments/assets/0c59bea3-a924-4923-891f-c9803c33ec20" />


---

## Decisiones de diseño

| Elemento | Decisión |
|---|---|

| Tipos enumerados (`EstadoX`, `TipoX`) | Se mapean como `ENUM` o `VARCHAR(30)` |
| `Boolean` | `BOOLEAN` (PostgreSQL) |
| `DateTime` | `TIMESTAMP` |
| `Blob` (plantilla biométrica) | `BLOB` — datos binarios encriptados |
| `List<MetodoMarcaje>` | Tabla intermedia separada |
| `Map<String>` (filtros) | `JSON` |
| `referenciaId` en Notificacion | UUID genérico sin FK formal (polimórfico) |
| `entidadId` en LogAuditoria | UUID genérico sin FK formal |

---

## Tablas del sistema

| Tabla | Descripción |
|---|---|
| `Empresa` | Tenant principal del sistema |
| `Usuario` | Usuarios con credenciales (Admin, SST, Encargado) |
| `Trabajador` | Personal operativo registrado |
| `Obra` | Proyectos de construcción |
| `Asignacion` | Vinculo trabajador-obra |
| `Dispositivo` | Tablets/celulares de marcaje |
| `JornadaAsistencia` | Jornada diaria de una obra |
| `RegistroAsistencia` | Marcaje de ingreso/salida |
| `Novedad` | Incapacidades, permisos, licencias |
| `EvidenciaNovedad` | Archivos adjuntos de novedades |
| `DocumentoVencimiento` | Control de cursos y exámenes médicos |
| `Biometrico` | Plantillas biométricas de trabajadores |
| `SubCargo` | Catálogo de subcargos operativos |
| `Actividad` | Catálogo de actividades de obra |
| `HistorialTrabajador` | Registro de movimientos del trabajador |
| `Notificacion` | Alertas automáticas del sistema |
| `Reporte` | Reportes generados |
| `HistorialExportacion` | Trazabilidad de descargas |
| `LogAuditoria` | Registro de todas las acciones del sistema |

---

## Archivos

📄 [Descargar diagrama ER en PDF](https://github.com/paulacc09/SCheckInOutProject/wiki/url)