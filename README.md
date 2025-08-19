# 🚀 Proyecto Backend con Node.js, Express y MongoDB

Este proyecto corresponde a la **segunda entrega del diplomado** en desarrollo web full stack.  
El objetivo es configurar la base técnica y estructural del backend de una aplicación, siguiendo buenas prácticas de organización, conexión con bases de datos y control de versiones en GitHub.

---

## 📌 Objetivo General
Configurar la estructura inicial de un proyecto **full stack** utilizando **Node.js**, **Express.js** y **MongoDB**, sentando las bases para el desarrollo de una aplicación web completa.

---

## 🎯 Objetivos Específicos
- ✅ Comprender y aplicar buenas prácticas en la inicialización y organización de un proyecto MEAN.  
- ✅ Configurar y documentar un servidor backend con Express.js.  
- ✅ Establecer la conexión con MongoDB y definir modelos de datos iniciales.  

---

## 📂 Estructura del Proyecto
nombre-proyecto-backend-300h/
├── models/ # Modelos de datos con Mongoose
│ └── Usuario.js
├── routes/ # Definición de rutas
│ └── usuarioRoutes.js
├── .env # Variables de entorno (ignorado en GitHub)
├── .gitignore # Exclusiones para GitHub
├── app.js # Configuración principal del servidor
├── package.json # Configuración del proyecto y scripts
└── README.md # Documentación


---

## ⚙️ Tecnologías Utilizadas
- [Node.js](https://nodejs.org/)  
- [Express.js](https://expressjs.com/)  
- [MongoDB](https://www.mongodb.com/)  
- [Mongoose](https://mongoosejs.com/)  
- [Dotenv](https://www.npmjs.com/package/dotenv)  
- [CORS](https://www.npmjs.com/package/cors)  
- [Nodemon](https://www.npmjs.com/package/nodemon) (solo en desarrollo)  

---

## 🚀 Instrucciones para ejecutar

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/mchl27/nombre-proyecto-backend-300h.git
cd nombre-proyecto-backend-300h


2️⃣ Instalar dependencias
npm install


3️⃣ Configurar variables de entorno

Crear un archivo .env en la raíz del proyecto con el siguiente contenido:

MONGO_URI=mongodb://127.0.0.1:27017/mi_proyecto
PORT=5000


4️⃣ Ejecutar el servidor

Modo desarrollo (reinicia con cada cambio):

npm run dev


npm start

El servidor estará disponible en:
👉 http://localhost:5000/



📌 Endpoints disponibles
Servidor

GET / → Verificar que el servidor está en funcionamiento.

Usuarios

POST /api/usuarios → Crear un nuevo usuario.
Body (JSON):

{
  "nombre": "Juan Pérez",
  "correo": "juan@example.com",
  "contraseña": "123456",
  "rol": "usuario"
}


👤 Modelo Usuario

El modelo base obligatorio incluye:

Nombre: String, requerido

Correo electrónico: String, requerido y único

Contraseña: String, requerido

Rol: Enum [admin, usuario], por defecto "usuario"


🔀 Control de Versiones

Rama principal: desarrollo

Trabajo individual o por ramas secundarias en caso de equipo.

Se implementa .gitignore para evitar subir node_modules y .env.


✅ Estado de la entrega

Este proyecto cumple con:

Configuración del servidor en Express.js

Conexión a MongoDB con Mongoose

Creación del modelo Usuario

Organización de rutas y controladores básicos

Documentación en README.md


✍️ Autor: Michael Andres Lopez Cardenas
📅 Diplomado Desarrollo Web - Segunda Entrega