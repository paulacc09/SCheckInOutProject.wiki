# BD

La base de datos del sistema CheckInOut se encuentra desarrollada en MySQL y alojada en Railway para facilitar el acceso remoto y la administración en la nube.

La estructura de la base de datos está diseñada para gestionar empresas, usuarios, trabajadores, obras, asistencias, reportes y auditoría del sistema, manteniendo integridad referencial mediante claves foráneas y restricciones de validación.

Además, se implementan índices y vistas SQL para optimizar consultas relacionadas con asistencia diaria, reportes y control de ausencias.

La conexión a la base de datos se realiza mediante variables de entorno configuradas en el backend del proyecto.

Variables utilizadas:

- DB_HOST
- DB_PORT
- DB_USER
- DB_PASSWORD
- DB_NAME

```sql
-- ============================================================
-- CHECKINOUT - ESTRUCTURA PRINCIPAL DE BASE DE DATOS
-- ============================================================
```
DROP DATABASE IF EXISTS checkinout;
CREATE DATABASE checkinout CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE checkinout;

-- ============================================================
-- EMPRESAS
-- ============================================================
CREATE TABLE empresas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(200) NOT NULL,
  nit VARCHAR(30) NOT NULL UNIQUE,
  telefono VARCHAR(20),
  email VARCHAR(150),
  direccion VARCHAR(255),
  representante_legal VARCHAR(150),
  estado ENUM('activa', 'inactiva') DEFAULT 'activa',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- ============================================================
-- USUARIOS
-- ============================================================
CREATE TABLE usuarios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  empresa_id INT,
  nombre VARCHAR(150) NOT NULL,
  apellido VARCHAR(150) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  cedula VARCHAR(30) UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  rol ENUM('administrador', 'inspector_sst', 'encargado') NOT NULL,
  telefono VARCHAR(20),
  estado ENUM('activo', 'inactivo', 'bloqueado') DEFAULT 'activo',
  intentos_fallidos INT DEFAULT 0,
  ultimo_acceso DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (empresa_id) REFERENCES empresas(id) ON DELETE SET NULL
);

-- ============================================================
-- OBRAS
-- ============================================================
CREATE TABLE obras (
  id INT AUTO_INCREMENT PRIMARY KEY,
  empresa_id INT NOT NULL,
  codigo VARCHAR(30) NOT NULL,
  nombre VARCHAR(200) NOT NULL,
  ciudad VARCHAR(100),
  direccion VARCHAR(255),
  fecha_inicio DATE,
  fecha_fin DATE,
  estado ENUM('activa', 'finalizada', 'suspendida') DEFAULT 'activa',
  responsable_sst_id INT,
  id_dispositivo VARCHAR(100),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (empresa_id) REFERENCES empresas(id) ON DELETE CASCADE,
  FOREIGN KEY (responsable_sst_id) REFERENCES usuarios(id) ON DELETE SET NULL
);

-- ============================================================
-- SUBCARGOS
-- ============================================================
CREATE TABLE subcargos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  descripcion TEXT,
  estado TINYINT(1) DEFAULT 1
);

-- ============================================================
-- TRABAJADORES
-- ============================================================
CREATE TABLE trabajadores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  empresa_id INT NOT NULL,
  nombre VARCHAR(150) NOT NULL,
  apellido VARCHAR(150) NOT NULL,
  cedula VARCHAR(30) NOT NULL UNIQUE,
  telefono VARCHAR(20),
  email VARCHAR(150),
  subcargo_id INT,
  foto_url VARCHAR(255),
  estado ENUM('activo', 'inactivo') DEFAULT 'activo',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (empresa_id) REFERENCES empresas(id) ON DELETE CASCADE,
  FOREIGN KEY (subcargo_id) REFERENCES subcargos(id) ON DELETE SET NULL
);

-- ============================================================
-- ASIGNACIONES
-- ============================================================
CREATE TABLE asignaciones (
  id INT AUTO_INCREMENT PRIMARY KEY,
  trabajador_id INT NOT NULL,
  obra_id INT NOT NULL,
  fecha_asignacion DATE NOT NULL,
  fecha_retiro DATE,
  estado ENUM('activo', 'retirado') DEFAULT 'activo',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (trabajador_id) REFERENCES trabajadores(id) ON DELETE CASCADE,
  FOREIGN KEY (obra_id) REFERENCES obras(id) ON DELETE CASCADE,
  UNIQUE KEY unique_asignacion (trabajador_id, obra_id, estado)
);

-- ============================================================
-- JORNADAS
-- ============================================================
CREATE TABLE jornadas_asistencia (
  id INT AUTO_INCREMENT PRIMARY KEY,
  obra_id INT NOT NULL,
  inspector_id INT NOT NULL,
  hora_apertura DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  hora_cierre DATETIME,
  estado ENUM('abierta', 'cerrada') DEFAULT 'abierta',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (obra_id) REFERENCES obras(id) ON DELETE CASCADE,
  FOREIGN KEY (inspector_id) REFERENCES usuarios(id) ON DELETE CASCADE
);

-- ============================================================
-- REGISTROS DE ASISTENCIA
-- ============================================================
CREATE TABLE registros_asistencia (
  id INT AUTO_INCREMENT PRIMARY KEY,
  jornada_id INT NOT NULL,
  trabajador_id INT NOT NULL,
  obra_id INT NOT NULL,
  tipo ENUM('ingreso', 'salida') NOT NULL,
  timestamp DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  -- 🔥 columna auxiliar para poder usar UNIQUE correctamente
  fecha DATE GENERATED ALWAYS AS (DATE(timestamp)) STORED,

  metodo ENUM('cedula', 'biometria') DEFAULT 'cedula',
  dispositivo VARCHAR(100),
  estado ENUM('valido', 'duplicado', 'error') DEFAULT 'valido',
  registrado_por INT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (jornada_id) REFERENCES jornadas_asistencia(id) ON DELETE CASCADE,
  FOREIGN KEY (trabajador_id) REFERENCES trabajadores(id) ON DELETE CASCADE,
  FOREIGN KEY (obra_id) REFERENCES obras(id) ON DELETE CASCADE,
  FOREIGN KEY (registrado_por) REFERENCES usuarios(id) ON DELETE SET NULL,

  -- ahora sí funciona correctamente
  UNIQUE KEY unique_registro (trabajador_id, tipo, fecha)
);


-- ============================================================
-- REPORTES
-- ============================================================
CREATE TABLE reportes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  empresa_id INT NOT NULL,
  generado_por INT NOT NULL,
  tipo ENUM('asistencia', 'ausencias', 'horas_trabajadas', 'administrativo') NOT NULL,
  fecha_inicio DATE NOT NULL,
  fecha_fin DATE NOT NULL,
  formato ENUM('PDF', 'CSV') DEFAULT 'PDF',
  ruta_archivo VARCHAR(255),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (empresa_id) REFERENCES empresas(id) ON DELETE CASCADE,
  FOREIGN KEY (generado_por) REFERENCES usuarios(id) ON DELETE CASCADE
);


-- ============================================================
-- AUDITORIA
-- ============================================================
CREATE TABLE log_auditoria (
  id INT AUTO_INCREMENT PRIMARY KEY,
  usuario_id INT,
  entidad VARCHAR(60),
  accion VARCHAR(60),
  descripcion TEXT,
  ip VARCHAR(45),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE SET NULL
);

-- ============================================================
-- ÍNDICES (RENDIMIENTO)
-- ============================================================
CREATE INDEX idx_trabajadores_empresa ON trabajadores(empresa_id);
CREATE INDEX idx_obras_empresa ON obras(empresa_id);
CREATE INDEX idx_registros_trabajador ON registros_asistencia(trabajador_id);
CREATE INDEX idx_registros_obra ON registros_asistencia(obra_id);
CREATE INDEX idx_registros_timestamp ON registros_asistencia(timestamp);
CREATE INDEX idx_trabajador_cedula ON trabajadores(cedula);
CREATE INDEX idx_usuario_email ON usuarios(email);

-- ============================================================
-- VISTA: ASISTENCIA DIARIA
-- ============================================================
CREATE VIEW vista_asistencia_diaria AS
SELECT 
  t.id AS trabajador_id,
  CONCAT(t.nombre, ' ', t.apellido) AS trabajador,
  t.cedula,
  DATE(ri.timestamp) AS fecha,
  MIN(CASE WHEN ri.tipo = 'ingreso' THEN ri.timestamp END) AS hora_ingreso,
  MAX(CASE WHEN ri.tipo = 'salida' THEN ri.timestamp END) AS hora_salida,
  TIMESTAMPDIFF(
    MINUTE,
    MIN(CASE WHEN ri.tipo = 'ingreso' THEN ri.timestamp END),
    MAX(CASE WHEN ri.tipo = 'salida' THEN ri.timestamp END)
  ) / 60 AS horas_trabajadas
FROM registros_asistencia ri
JOIN trabajadores t ON t.id = ri.trabajador_id
WHERE ri.estado = 'valido'
GROUP BY t.id, DATE(ri.timestamp);

-- ============================================================
-- VISTA: AUSENCIAS
-- ============================================================
CREATE VIEW vista_ausencias AS
SELECT 
  t.id,
  CONCAT(t.nombre, ' ', t.apellido) AS trabajador,
  t.cedula
FROM trabajadores t
WHERE t.estado = 'activo'
AND t.id NOT IN (
  SELECT trabajador_id 
  FROM registros_asistencia
  WHERE DATE(timestamp) = CURDATE()
);

-- ============================================================
-- DATOS BASE
-- ============================================================
INSERT INTO subcargos (nombre, descripcion) VALUES
('Oficial de construcción', 'Albañilería'),
('Ayudante de obra', 'Apoyo general');

INSERT INTO empresas (nombre, nit) VALUES
('Empresa Demo', '123456');

INSERT INTO usuarios (empresa_id, nombre, apellido, email, password_hash, rol)
VALUES (1, 'Admin', 'Principal', 'admin@test.com', '123456', 'administrador');

INSERT INTO obras (empresa_id, codigo, nombre)
VALUES (1, 'OB001', 'Obra Principal');




INSERT INTO usuarios (empresa_id, nombre, apellido, email, password_hash, rol)
VALUES
(1, 'Admin', 'Principal', 'admin@test.com', '$2a$10$7sGqV0l3pFhM6G0d7ZcK8u1w8ZsP4W3v1qF9zH6x8lqYk3pR8Tg7W', 'administrador'),
(1, 'Inspector', 'SST', 'sst@test.com', '$2a$10$7sGqV0l3pFhM6G0d7ZcK8u1w8ZsP4W3v1qF9zH6x8lqYk3pR8Tg7W', 'inspector_sst'),
(1, 'Encargado', 'Obra', 'encargado@test.com', '$2a$10$7sGqV0l3pFhM6G0d7ZcK8u1w8ZsP4W3v1qF9zH6x8lqYk3pR8Tg7W', 'encargado');
UPDATE usuarios

SET password_hash = '$2b$10$gmwyhgJ4xq6W2KCwiDtCEeVVb.DvXh4TeU6uHlqstDsTu6K7q4DR6'
WHERE email IN (
  'admin@test.com',
  'sst@test.com',
  'encargado@test.com'
);




USE checkinout;

-- ------------------------------------------------------------
-- 1. SUBCARGOS (agregamos algunos mas)
-- ------------------------------------------------------------
INSERT IGNORE INTO subcargos (id, nombre, descripcion) VALUES
(1, 'Oficial de construcción', 'Albañilería'),
(2, 'Ayudante de obra',        'Apoyo general'),
(3, 'Maestro de obra',         'Supervisor de cuadrilla'),
(4, 'Electricista',            'Instalaciones eléctricas'),
(5, 'Plomero',                 'Instalaciones hidráulicas'),
(6, 'Soldador',                'Estructuras metálicas');

-- ------------------------------------------------------------
-- 2. OBRAS
--    responsable_sst_id = id del usuario inspector SST (sst@test.com)
-- ------------------------------------------------------------
SET @sst_id := (SELECT id FROM usuarios WHERE email = 'sst@test.com' LIMIT 1);

INSERT INTO obras (empresa_id, codigo, nombre, ciudad, direccion, fecha_inicio, fecha_fin, estado, responsable_sst_id, id_dispositivo)
VALUES
(1, 'OB001', 'Edificio Torre Central',     'Bogotá',     'Cra 7 # 45-23',     '2025-01-15', '2026-06-30', 'activa',     @sst_id, 'DISP-001'),
(1, 'OB002', 'Conjunto Residencial Norte', 'Medellín',   'Cl 80 # 12-40',     '2025-03-01', '2026-12-15', 'activa',     @sst_id, 'DISP-002'),
(1, 'OB003', 'Centro Comercial Plaza',     'Cali',       'Av 6N # 28-10',     '2024-09-10', '2025-11-30', 'activa',     @sst_id, 'DISP-003'),
(1, 'OB004', 'Bodega Industrial Sur',      'Bogotá',     'Autopista Sur Km 8','2024-05-01', '2025-02-28', 'finalizada', @sst_id, 'DISP-004'),
(1, 'OB005', 'Hospital Regional',          'Bucaramanga','Cl 45 # 30-12',     '2025-04-20', '2027-01-15', 'suspendida', @sst_id, 'DISP-005');

-- ------------------------------------------------------------
-- 3. TRABAJADORES
-- ------------------------------------------------------------
INSERT INTO trabajadores (empresa_id, nombre, apellido, cedula, telefono, email, subcargo_id, estado) VALUES
(1, 'Carlos',    'Gómez',     '1010101010', '3101111111', 'carlos.gomez@demo.com',    1, 'activo'),
(1, 'Andrés',    'Martínez',  '1010101011', '3102222222', 'andres.martinez@demo.com', 2, 'activo'),
(1, 'Luis',      'Rodríguez', '1010101012', '3103333333', 'luis.rodriguez@demo.com',  3, 'activo'),
(1, 'Mateo',     'Pérez',     '1010101013', '3104444444', 'mateo.perez@demo.com',     4, 'activo'),
(1, 'Sebastián', 'López',     '1010101014', '3105555555', 'sebastian.lopez@demo.com', 5, 'activo'),
(1, 'Daniel',    'Hernández', '1010101015', '3106666666', 'daniel.hernandez@demo.com',6, 'activo'),
(1, 'Juan',      'García',    '1010101016', '3107777777', 'juan.garcia@demo.com',     1, 'activo'),
(1, 'Felipe',    'Ramírez',   '1010101017', '3108888888', 'felipe.ramirez@demo.com',  2, 'activo'),
(1, 'Diego',     'Torres',    '1010101018', '3109999999', 'diego.torres@demo.com',    3, 'activo'),
(1, 'Santiago',  'Vargas',    '1010101019', '3110000000', 'santiago.vargas@demo.com', 4, 'activo'),
(1, 'Camilo',    'Jiménez',   '1010101020', '3111111111', 'camilo.jimenez@demo.com',  1, 'activo'),
(1, 'Nicolás',   'Mora',      '1010101021', '3112222222', 'nicolas.mora@demo.com',    2, 'inactivo');

-- ------------------------------------------------------------
-- 4. ASIGNACIONES (trabajador <-> obra)
-- ------------------------------------------------------------
-- Obra 1 (Torre Central): trabajadores 1-5
-- Obra 2 (Conjunto Norte): trabajadores 6-9
-- Obra 3 (Centro Comercial): trabajadores 10-11
INSERT INTO asignaciones (trabajador_id, obra_id, fecha_asignacion, estado) VALUES
(1, 1, '2025-02-01', 'activo'),
(2, 1, '2025-02-01', 'activo'),
(3, 1, '2025-02-15', 'activo'),
(4, 1, '2025-03-01', 'activo'),
(5, 1, '2025-03-01', 'activo'),
(6, 2, '2025-03-10', 'activo'),
(7, 2, '2025-03-10', 'activo'),
(8, 2, '2025-04-01', 'activo'),
(9, 2, '2025-04-01', 'activo'),
(10, 3, '2024-10-01', 'activo'),
(11, 3, '2024-10-01', 'activo');

-- ------------------------------------------------------------
-- 5. JORNADAS DE ASISTENCIA
--    Una jornada por obra activa, abierta hoy
-- ------------------------------------------------------------
SET @sst_id := (SELECT id FROM usuarios WHERE email = 'sst@test.com' LIMIT 1);

INSERT INTO jornadas_asistencia (obra_id, inspector_id, hora_apertura, hora_cierre, estado) VALUES
-- Jornada AYER cerrada (obra 1)
(1, @sst_id, TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:00:00'),
             TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:00:00'), 'cerrada'),
-- Jornada AYER cerrada (obra 2)
(2, @sst_id, TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:00:00'),
             TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:00:00'), 'cerrada'),
-- Jornada HOY abierta (obra 1)
(1, @sst_id, TIMESTAMP(CURDATE(), '07:00:00'), NULL, 'abierta'),
-- Jornada HOY abierta (obra 2)
(2, @sst_id, TIMESTAMP(CURDATE(), '07:00:00'), NULL, 'abierta'),
-- Jornada HOY abierta (obra 3)
(3, @sst_id, TIMESTAMP(CURDATE(), '07:30:00'), NULL, 'abierta');

-- IDs de jornadas recién insertadas
SET @j_ayer1 := (SELECT id FROM jornadas_asistencia WHERE obra_id=1 AND estado='cerrada' ORDER BY id DESC LIMIT 1);
SET @j_ayer2 := (SELECT id FROM jornadas_asistencia WHERE obra_id=2 AND estado='cerrada' ORDER BY id DESC LIMIT 1);
SET @j_hoy1  := (SELECT id FROM jornadas_asistencia WHERE obra_id=1 AND estado='abierta' ORDER BY id DESC LIMIT 1);
SET @j_hoy2  := (SELECT id FROM jornadas_asistencia WHERE obra_id=2 AND estado='abierta' ORDER BY id DESC LIMIT 1);
SET @j_hoy3  := (SELECT id FROM jornadas_asistencia WHERE obra_id=3 AND estado='abierta' ORDER BY id DESC LIMIT 1);

-- ------------------------------------------------------------
-- 6. REGISTROS DE ASISTENCIA
--    AYER: ingresos + salidas completos
--    HOY:  ingresos (algunos sin salida aún)
-- ------------------------------------------------------------

-- ----- AYER (obra 1): trabajadores 1,2,3,4 ingreso y salida -----
INSERT INTO registros_asistencia (jornada_id, trabajador_id, obra_id, tipo, timestamp, metodo, dispositivo, estado, registrado_por) VALUES
(@j_ayer1, 1, 1, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:05:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 2, 1, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:08:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 3, 1, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:12:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 4, 1, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:20:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 1, 1, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '16:55:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 2, 1, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:00:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 3, 1, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:02:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_ayer1, 4, 1, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:10:00'), 'cedula', 'DISP-001', 'valido', @sst_id);

-- ----- AYER (obra 2): trabajadores 6,7,8 -----
INSERT INTO registros_asistencia (jornada_id, trabajador_id, obra_id, tipo, timestamp, metodo, dispositivo, estado, registrado_por) VALUES
(@j_ayer2, 6, 2, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:00:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_ayer2, 7, 2, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:03:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_ayer2, 8, 2, 'ingreso', TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '07:15:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_ayer2, 6, 2, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '16:50:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_ayer2, 7, 2, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:00:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_ayer2, 8, 2, 'salida',  TIMESTAMP(DATE_SUB(CURDATE(), INTERVAL 1 DAY), '17:05:00'), 'cedula', 'DISP-002', 'valido', @sst_id);

-- ----- HOY (obra 1): ingresos para 1,2,3,5  (trabajador 4 ausente, 5 sin salida) -----
INSERT INTO registros_asistencia (jornada_id, trabajador_id, obra_id, tipo, timestamp, metodo, dispositivo, estado, registrado_por) VALUES
(@j_hoy1, 1, 1, 'ingreso', TIMESTAMP(CURDATE(), '07:02:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_hoy1, 2, 1, 'ingreso', TIMESTAMP(CURDATE(), '07:06:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_hoy1, 3, 1, 'ingreso', TIMESTAMP(CURDATE(), '07:11:00'), 'cedula', 'DISP-001', 'valido', @sst_id),
(@j_hoy1, 5, 1, 'ingreso', TIMESTAMP(CURDATE(), '07:25:00'), 'cedula', 'DISP-001', 'valido', @sst_id);

-- ----- HOY (obra 2): ingresos para 6,7,9 -----
INSERT INTO registros_asistencia (jornada_id, trabajador_id, obra_id, tipo, timestamp, metodo, dispositivo, estado, registrado_por) VALUES
(@j_hoy2, 6, 2, 'ingreso', TIMESTAMP(CURDATE(), '07:00:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_hoy2, 7, 2, 'ingreso', TIMESTAMP(CURDATE(), '07:04:00'), 'cedula', 'DISP-002', 'valido', @sst_id),
(@j_hoy2, 9, 2, 'ingreso', TIMESTAMP(CURDATE(), '07:18:00'), 'cedula', 'DISP-002', 'valido', @sst_id);

-- ----- HOY (obra 3): ingresos para 10,11 -----
INSERT INTO registros_asistencia (jornada_id, trabajador_id, obra_id, tipo, timestamp, metodo, dispositivo, estado, registrado_por) VALUES
(@j_hoy3, 10, 3, 'ingreso', TIMESTAMP(CURDATE(), '07:35:00'), 'cedula', 'DISP-003', 'valido', @sst_id),
(@j_hoy3, 11, 3, 'ingreso', TIMESTAMP(CURDATE(), '07:40:00'), 'cedula', 'DISP-003', 'valido', @sst_id);

-- ------------------------------------------------------------
-- 7. REPORTES (historial de ejemplo en la pestaña Reportes)
-- ------------------------------------------------------------
SET @admin_id := (SELECT id FROM usuarios WHERE email='admin@test.com' LIMIT 1);

INSERT INTO reportes (empresa_id, generado_por, tipo, fecha_inicio, fecha_fin, formato) VALUES
(1, @admin_id, 'asistencia',       DATE_SUB(CURDATE(), INTERVAL 7 DAY),  CURDATE(), 'PDF'),
(1, @admin_id, 'ausencias',        DATE_SUB(CURDATE(), INTERVAL 30 DAY), CURDATE(), 'CSV'),
(1, @admin_id, 'horas_trabajadas', DATE_SUB(CURDATE(), INTERVAL 15 DAY), CURDATE(), 'PDF');

-- ============================================================
-- VERIFICACION
-- ============================================================
SELECT 'OBRAS'          AS tabla, COUNT(*) AS total FROM obras
UNION ALL SELECT 'TRABAJADORES',  COUNT(*) FROM trabajadores
UNION ALL SELECT 'ASIGNACIONES',  COUNT(*) FROM asignaciones
UNION ALL SELECT 'JORNADAS',      COUNT(*) FROM jornadas_asistencia
UNION ALL SELECT 'REGISTROS',     COUNT(*) FROM registros_asistencia
UNION ALL SELECT 'REPORTES',      COUNT(*) FROM reportes;
 `