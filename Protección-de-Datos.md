## Protección de Datos Personales

El sistema CheckInOut maneja información personal de los trabajadores, usuarios administrativos y encargados de obra, como nombres, documentos de identidad, correos electrónicos y registros de jornada laboral. Por ello, se adoptan diferentes medidas para garantizar la privacidad, integridad y seguridad de los datos almacenados en el sistema.

---

## Datos que se recopilan

- Nombres y apellidos
- Número de documento de identidad
- Correos electrónicos
- Contraseñas cifradas
- Registros de asistencia (fecha y hora de ingreso y salida)
- Información relacionada con obras y asignaciones laborales

---

## Medidas de seguridad implementadas

- Las contraseñas se almacenan utilizando hash seguro mediante bcrypt y nunca en texto plano.
- El sistema implementa autenticación mediante Google OAuth 2.0 para mejorar la seguridad de acceso.
- La comunicación entre cliente y servidor se realiza mediante HTTPS.
- El acceso a la información está restringido por roles y permisos dentro del sistema.
- Los tokens de sesión cuentan con tiempo de expiración para reducir riesgos de acceso no autorizado.
- La base de datos se encuentra alojada en Railway con acceso controlado mediante variables de entorno.
- Las imágenes y documentos se gestionan mediante Cloudinary para almacenamiento seguro en la nube.
- El envío de correos electrónicos y notificaciones se realiza mediante Brevo.

---

## Principios de tratamiento de datos

- Los datos se recopilan únicamente con fines relacionados con la gestión de asistencia y administración del personal.
- La información almacenada no se comparte con terceros externos al sistema.
- Solo el personal autorizado puede consultar o modificar información sensible.
- Se busca garantizar confidencialidad, integridad y disponibilidad de la información.

---

## Base legal

El tratamiento de datos personales en el sistema se realiza conforme a la Ley 1581 de 2012 (Ley de Protección de Datos Personales de Colombia) y el Decreto 1377 de 2013, que regulan la recolección, almacenamiento y tratamiento de datos personales en Colombia.