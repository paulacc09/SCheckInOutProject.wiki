# Guía de instalación y configuración del proyecto

## Requisitos previos

Antes de ejecutar el proyecto es necesario tener instalado:

- Node.js
- npm
- Git

Además, se requiere acceso a las credenciales de conexión de la base de datos configurada en Railway.

---

## Clonar el repositorio

Ejecutar el siguiente comando en la terminal:

```bash
git clone https://github.com/paulacc09/SCheckInOutProject.git
```

Ingresar a la carpeta del proyecto:

```bash
cd SCheckInOutProject
```

---

## Instalación del backend

Ingresar a la carpeta del backend:

```bash
cd checkinout-backend
```

Instalar las dependencias:

```bash
npm install
```

Este comando instalará automáticamente todas las dependencias necesarias del proyecto.

Crear un archivo `.env` con las siguientes variables:

```env
PORT=3000

DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_NAME=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=
```

Ejecutar el servidor backend:

```bash
npm run dev
```

El backend se ejecutará localmente en:

```txt
http://localhost:3000
```

---

## Instalación del frontend

Abrir una nueva terminal desde la raíz del proyecto e ingresar a la carpeta frontend:

```bash
cd checkinout-frontend
```

Instalar las dependencias:

```bash
npm install
```

Este comando instalará automáticamente todas las dependencias necesarias del frontend.

Ejecutar el proyecto frontend:

```bash
npm run dev
```

El frontend se ejecutará localmente en:

```txt
http://localhost:5173
```

---

## Despliegue del sistema

El frontend del proyecto se encuentra desplegado mediante Vercel y la base de datos se encuentra alojada en Railway.

El despliegue se actualiza automáticamente mediante los cambios enviados al repositorio de GitHub.

---

## Tecnologías utilizadas

### Frontend
- React
- Vite
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express.js
- Passport.js
- Google OAuth 2.0
- MySQL

### Servicios externos
- Railway
- Vercel
