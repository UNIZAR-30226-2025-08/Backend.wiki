¡Bienvenido al repositorio del backend de UNIZAR-30226-2025-08! Aquí encontrarás toda la documentación necesaria para comprender la arquitectura, configuración y desarrollo de la API y servicios relacionados.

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


# 🧪 Ejecución de Pruebas en testGame.js con Jest
**Requisitos Previos**

Antes de ejecutar las pruebas, asegúrate de tener instalado lo siguiente:

* Node.js (recomendado: última versión estable)
* npm (viene incluido con Node.js, es el administrador de paquetes de Node.js)

Si no tienes Node.js instalado, puedes descargarlo desde [aquí](https://nodejs.org/).

### ⚙️ Configuración inicial para Windows
Sigue los siguientes pasos:
1. En Windows, abre PowerShell (ejecutándolo como Administrador).
2. Permitir ejecución de scripts en PowerShell: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`. Si se solicita confirmación, presiona "A" (Yes to All).
3. Instala Jest como dependencia de desarrollo: ejecuta este comando en la raíz del proyecto. `npm install --save-dev jest`

### ▶️ Ejecutar las Pruebas
Una vez que Jest está instalado y configurado, ejecuta las pruebas con: `npx jest`

Si solo quieres ejecutar un test específico, usa: `npx jest miTestEspcifico.js` donde miTestEspcifico.js es el fichero de test que deseas probar.
