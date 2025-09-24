# 🛍️ Kids4Kids – API Backend (NestJS + TypeScript)

API del Grupo 4 (Loopi) desarrollada con NestJS y TypeScript.  
Incluye:
- **Middleware** de UUID → expone `X-Request-Id`
- **Interceptor** global → logs de entrada/salida con `requestId`
- **Filtro** global de excepciones → respuesta estandarizada con `requestId`
- **Swagger por módulo** (rutas `/docs/<Módulo>`)
- **DTOs** con `class-validator` y **coherencia** con Swagger

---

## 📑 Contenidos

1. [Requisitos Previos](#1-requisitos-previos)  
2. [Instalación](#2-instalación)  
3. [Configuración](#3-configuración)  
4. [Ejecución - Desarrollo](#4-ejecución---desarrollo)  
5. [Ejecución - Producción](#5-ejecución---producción)  
6. [Estructura del Proyecto](#6-estructura-del-proyecto)  
7. [Documentación de la API](#7-documentación-de-la-api)  
8. [Flujo de Trabajo](#8-flujo-de-trabajo)  
9. [Contacto](#9-contacto)  
10. [Licencia](#10-licencia)  
11. [Otros](#otros)  

---

## 1. Requisitos Previos

Antes de ejecutar el proyecto, asegúrate de tener instalados:

- **Node.js**: >= v18  
- **npm** (incluido con Node.js) o **yarn**  
- **NestJS CLI** (opcional):  
  ```bash
  npm i -g @nestjs/cli
## 2. Instalación
Clona el repositorio:

bash
Copiar código
git clone https://github.com/bootcamp-uchile-2025/grupo-4-backend.git
Entra en el directorio:

bash
Copiar código
cd grupo-4-backend
Instala dependencias:

bash
Copiar código
npm install



## 3. Configuración
El proyecto utiliza variables de entorno desde un archivo .env.
Ejemplo de configuración mínima:

env
Copiar código
PORT=3000
HOST=127.0.0.1
Usa .env.example como plantilla para configurar tu entorno.

## 4. Ejecución - Desarrollo
Ejecuta en modo desarrollo (watch):

bash
Copiar código
npm run dev


## 5. Ejecución - Producción
Compila y ejecuta desde dist/:

bash
Copiar código
npm run start:prod


## 6. Estructura del Proyecto

bash
Copiar código

src/
├── app.module.ts        # Módulo raíz
├── main.ts              # Punto de entrada
├── carts/               # Módulo Carritos
├── ecommerce/           # Módulo Ecommerce
├── equipo/              # Módulo Equipo
├── filter/              # Filtros de excepciones
├── interceptor/         # Interceptores
├── middleware/          # Middlewares
├── products/            # Módulo Productos
├── purchases/           # Módulo Compras


## 7. Documentación de la API
Swagger se genera por módulo, tomando metadatos de package.json.

Ecommerce → http://localhost:3000/docs/Ecommerce

Equipo → http://localhost:3000/docs/Equipo

Products → http://localhost:3000/docs/Products

Carts → http://localhost:3000/docs/Carts

Purchases → http://localhost:3000/docs/Purchases

Home → http://localhost:3000/docs/Home

👉 El endpoint raíz GET / lista accesos rápidos.

 ## 8. Flujo de Trabajo

Branch principal: main (contiene la versión estable).

Ramas de desarrollo: se crean desde main.

Nuevas funcionalidades: feature/nombre-funcionalidad

Correcciones: fix/nombre-del-error

Pull Requests: al terminar una rama, se hace PR a main.

Revisión: cada PR debe incluir descripción clara y pruebas.

## 9. Contacto

👥 Equipo de trabajo Backend

Gabriel Jones – 

Eduardo Orellana – 

José Pablo Lubiano – 

## 10. Licencia

Este proyecto está bajo la Licencia MIT.
Puedes usar, copiar, modificar y distribuir el código libremente, siempre que mantengas el aviso de copyright.
No se otorgan garantías de ningún tip
🔗 Otros
En esta sección se listan los Endpoints principales de la API para facilitar la consulta rápida:

🏠 Home
GET /home/ultimos-productos-agregados?quantity=5

GET /home/productos-destacados?outstanding=true|false

GET /home/productos-por-categoria?category=<enum>

GET /home/productos-por-estado?state=<enum>

GET /home/productos-por-genero?gender=<enum>

📦 Products
GET /products?category=&state=&gender=

GET /products/:id

POST /products (CreateProductDto)

PATCH /products/:id (UpdateProductDto)

PATCH /products/outstanding/:id

DELETE /products/:id

🛒 Carts
GET /carts

GET /carts/:id

POST /carts

DELETE /carts/:id

🧾 Purchases
POST /purchases/:pid/:cid → agrega producto al carrito

DELETE /purchases/:cid/:pid → elimina/rebaja producto del carrito

👥 Equipo
GET /equipo

GET /equipo/areas

GET /equipo/integrantes?liderEquipo=&liderArea=&area=

GET /equipo/integrantes/:rut