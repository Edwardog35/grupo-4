# 📦 API con NestJS

API desarrollada con NestJS que incluye módulos de Productos, Home, Ecommerce, Carrito , Purchases y Equipo. Documentación disponible con Swagger.


# 🚀 Instalación y ejecución:

## Instalar dependencias

npm install --save @nestjs/swagger  , (instalacion de swagger)
npm install class-validator class-transformer (instalacion de class- validator)
npm install


## Desarrollo

npm run start




## Producción

npm run start:prod

Servidor por defecto: http://localhost:3000

Swagger Docs: http://localhost:3000/docs 
Swagger Docs (Ecommers): http://localhost:3000/docs/ecommerce
Swagger Docs (Products): http://localhost:3000/docs/products
Swagger Docs (Equipo): http://localhost:3000/docs/equipo
Swagger Docs (Carts): http://localhost:3000/docs/carts
Swagger Docs (Purchases): http://localhost:3000/docs/purchases
Swagger Docs (Home): http://localhost:3000/docs/home


# 📡 Endpoints principales:

## Home
GET/home → ultimos productos agregados
GET/home → productos destacados
GET/home → productos por categoria
GET/home → productos por estado
GET/home → productos por genero


## Ecommerce

GET/ecommerce → Muestra toda la informacion de la ecommerce


## 🛒 Carrito

GET /carts → Todos los productos del carrito.

## Purchases
   
POST/purchases → Agrega un producto especifico por el id,  a un carrito especifico por el id
DELETE/purchases → Borrar un producto especifico por el id,  a un carrito especifico por el id

## 📦 Productos

GET /products → Todos los productos.

GET /products?filter=xxx → Productos filtrados.

GET /products/:id → Producto por ID.

POST /products/:id → Agregar producto al carrito.

## 👥 Equipo

GET /equipo → Datos del equipo completo.

GET /equipo/areas → Integrantes agrupados por área.

GET /equipo/integrantes?area=Backend → Integrantes por área.

GET /equipo/integrantes/:rut → Integrante por RUT.

# 🛡️ Errores

404 → Área o integrante no encontrado.

500 → Error interno del servidor.

# 📘 DTOs & Enum principales

IntegranteDTO → nombre, rut, área, liderArea, liderEquipo

EquipoDTO → nombreEquipo, áreas, integrantes

AreaDTO → integrantes agrupados por área

Enum Area → UxUi | Frontend | Backend

