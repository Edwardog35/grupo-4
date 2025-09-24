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

## 🛒 Carrito

GET /carts → Todos los productos del carrito.


## Ecommerce

GET/ecommerce → retorna la informacion del ecommerce


## Purchases

POST/purchases/:pid/:cid → retorna una operacion agregar un producto al  carrito

DELETE/purchases/:cid/:pid → borra una operacion agregar un producto al carrito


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

Enum Area 