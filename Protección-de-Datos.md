## Protección de Datos Personales

El sistema CheckInOut maneja información personal de los trabajadores como nombres, documentos de identidad, correos electrónicos y registros de jornada laboral. Por ello, se adoptan las siguientes medidas para garantizar la privacidad y seguridad de dichos datos.

---

### Datos que se recopilan

- Nombres completos
- Número de documento de identidad
- Correo electrónico
- Contraseña (almacenada cifrada)
- Registros de entrada y salida con fecha y hora

---

### Medidas de seguridad implementadas

- Las contraseñas se almacenan con hash (bcrypt) y nunca en texto plano.
- La comunicación entre cliente y servidor se realiza mediante HTTPS.
- El acceso a la información está restringido por roles: los trabajadores solo ven su propio historial; los administradores gestionan el personal.
- Los tokens de sesión tienen tiempo de expiración.

---

### Principios de tratamiento

- Los datos se recopilan únicamente con el fin de gestionar la asistencia laboral.
- No se comparten con terceros.
- Solo el personal autorizado (administrador) puede acceder a los registros de otros trabajadores.

---

### Base legal

El tratamiento de datos personales en este sistema se realiza en el marco de la **Ley 1581 de 2012** (Ley de Protección de Datos Personales de Colombia) y su decreto reglamentario **1377 de 2013**, que regulan el manejo de información personal en el país.