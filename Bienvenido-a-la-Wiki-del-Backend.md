¡Bienvenido al repositorio del Backend de UNIZAR-30226-2025-08! Aquí encontrarás toda la documentación necesaria para comprender la arquitectura, configuración y desarrollo de la API y servicios relacionados.

#  📌 Índice
Introducción

Arquitectura del Sistema

Tecnologías Utilizadas

Instalación y Configuración

Estructura del Proyecto

API y Endpoints

Base de Datos

Autenticación y Seguridad

Gestión de Errores y Logs

Pruebas y Deploy

Colaboración y Contribución


# 🧪 Ejecución de pruebas en testGame.js con Jest
**Requisitos Previos**

Antes de ejecutar las pruebas, asegúrate de tener instalado lo siguiente:

* Node.js (recomendado: última versión estable)
* npm (viene incluido con Node.js, es el administrador de paquetes de Node.js)

Si no tienes Node.js instalado, puedes descargarlo desde [aquí](https://nodejs.org/).

### ⚙️ Configuración inicial para Windows
Sigue los siguientes pasos:
1. En Windows, abre PowerShell (ejecutándolo como Administrador).
2. Permitir ejecución de scripts en PowerShell: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`. Si se solicita confirmación, presiona "O" (Sí a todo).
3. Instala Jest como dependencia de desarrollo: ejecuta este comando en la raíz del proyecto. `npm install --save-dev jest`

### ▶️ Ejecutar las Pruebas
Una vez que Jest está instalado y configurado, ejecuta las pruebas con: `npx jest`

Si solo quieres ejecutar un test específico, usa: `npx jest miTestEspcifico.js` donde miTestEspcifico.js es el fichero de test que deseas probar.


# 🛢️ Acceso a la base de datos compartida

Para acceder a la base de datos compartida, sigue estos pasos:

1. Crea una cuenta en [Neon](https://neon.tech/). Se recomienda registrarse con el correo de la Universidad de Zaragoza.
2. Solicita por privado a `870313@unizar.es` una invitación al proyecto de Neon donde se encuentra la base de datos.

### ⚠️ Importante  
Antes de realizar cualquier cambio en la base de datos, por favor, avisa a algún miembro del equipo de Backend.
