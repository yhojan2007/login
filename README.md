# Node OTP Auth Docker

Sistema de autenticación y recuperación de contraseña mediante códigos de verificación de un solo uso (OTP de 6 dígitos) enviados por correo electrónico. Construido con **JavaScript (ES Modules)**, **Express**, **PostgreSQL** y **Nodemailer**, listo para ejecutarse con **Docker Compose**.

## Características principales

- **Inicio de sesión seguro:** Verificación de contraseñas hasheadas con `bcrypt` y mensajes neutros para evitar la enumeración de usuarios.
- **Recuperación por código de 6 dígitos:** Generación criptográfica (`crypto.randomInt`) y almacenamiento del hash (`SHA-256`) en PostgreSQL.
- **Protección contra fuerza bruta:** Expiración temporal del código, límite de intentos fallidos y marcado de uso único.
- **Envío de correos transaccionales:** Integración con `Nodemailer` compatible con bandejas de prueba (Mailtrap / Ethereal) o servidores SMTP.
- **Entorno reproducible con Docker:** Orquestación de la API y PostgreSQL con volúmenes persistentes y *healthchecks*.

## Stack tecnológico

- **Backend:** Node.js, Express
- **Base de datos:** PostgreSQL 16 (`pg`)
- **Seguridad:** `bcrypt`, `node:crypto`
- **Correo:** Nodemailer
- **Infraestructura:** Docker & Docker Compose

## Estructura del proyecto

```text
node-otp-auth-docker/
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── compose.yaml
├── package.json
├── public/
│   ├── index.html
│   ├── forgot-password.html
│   ├── reset-password.html
│   ├── css/
│   └── js/
├── sql/
│   └── schema.sql
└── src/
    ├── server.js
    ├── app.js
    ├── config/
    │   ├── env.js
    │   └── db.js
    ├── routes/
    │   └── authRoutes.js
    ├── controllers/
    │   └── authController.js
    ├── services/
    │   ├── authService.js
    │   └── mailService.js
    └── utils/
        └── tokens.js