# TP_ITBA_Sprint7y8_Grupo16
# Mueblería Hermanos Jota

## Integrantes

-	Casaz Candela
-	Farfán Evelyn Florencia

---

## Descripción

Mueblería Hermanos Jota es una aplicación web con React en el frontend y Node.js + Express + MongoDB en el backend.

Permite registrarse e iniciar sesión, ver el catálogo y el detalle de cada producto, agregarlos a un carrito, finalizar la compra, consultar los pedidos propios y completar un formulario de contacto. Los administradores además pueden crear, editar y eliminar productos.

El proyecto tiene dos partes independientes que se comunican mediante una API REST:

- `client/` → Frontend (React + Vite).
- `server/` → Backend (Node.js, Express, Mongoose, MongoDB Atlas).

## Despliegues  

- **Frontend:** https://tp-itba-sprint3y4-grupo16.vercel.app/
- **Backend (API):** https://tp-itba-sprint3y4-grupo16.onrender.com/ 
- **Endpoint de productos:** https://tp-itba-sprint3y4-grupo16.onrender.com/api/productos


---

## Frontend 

Desarrollado con React, Vite y React Router DOM. Consume la API REST del backend para listar, ver, crear, editar y eliminar productos.

### Funcionalidades

- **Catálogo conectado a la API:** `App.jsx` consulta `GET /api/productos` con `fetch` al montarse y pasa productos, estado de carga y error a `Home` y `Catalogo`. `ProductList` los muestra en tarjetas y permite filtrarlos con un buscador.
- **Detalle de producto:** `DetalleProducto` obtiene el `id` con `useParams` y consulta `GET /api/productos/:id`. `ProductDetail` muestra los datos del producto y permite agregarlo al carrito.
- **Alta de productos: (admin)** `ProductoForm` es un formulario controlado con `useState` que envía un `POST`. Nombre y precio son obligatorios.
- **Edición: (admin)** el mismo formulario, en la ruta con `:id`, carga el producto desde la API, precarga los campos y envía un `PUT`. Se accede con el botón "Editar producto" del detalle.
- **Eliminación: (admin)** el botón "Eliminar producto" del detalle pide confirmación en pantalla ("Sí, eliminar" / "Cancelar") antes de enviar el `DELETE`.
- **Autenticación:** registro en `/registro` e inicio de sesión en `/login`. La sesión se guarda en `localStorage` y se mantiene al recargar.
- **Estado global:** Context API para la sesión (`AuthContext`) y el carrito (`CartContext`).
- **Rutas protegidas:** `<ProtectedRoute>` protege `/perfil`, `/mis-pedidos` y las rutas de administración. El menú cambia según el usuario y su rol.
- **Pedidos:** "Finalizar Compra" requiere sesión y vacía el carrito si el pedido se crea correctamente.


---

## Backend

Desarrollado con Node.js, Express y Mongoose. Los datos se guardan en **MongoDB Atlas** (base `muebleriaJotaDB`, colección `products`).

### Modelo Product

| Campo | Tipo | Notas |
|---|---|---|
| `nombre` | String | Obligatorio |
| `precio` | Number | Obligatorio, no puede ser negativo |
| `destacado` | Boolean | Por defecto `false` |
| `imagenUrl`, `medidas`, `materiales`, `acabado`, `descripcion`, `info` | String | Opcionales |
| `stock` | Number | Opcional, no puede ser negativo |
| `createdAt`, `updatedAt` | Date | Automáticos (`timestamps`) |

### Otros modelos

- **Usuario:** `nombre`, `email` (único), `password` (hash) y `rol`.
- **Pedido:** `usuario`, `items` y `total` (calculado en el backend).
- **Categoria:** `nombre` (único).

### Endpoints

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| GET | `/api/productos` | Devuelve todos los productos | Público |
| GET | `/api/productos/:id` | Devuelve un producto por `_id` | Público |
| POST | `/api/productos` | Crea un producto | Admin |
| PUT | `/api/productos/:id` | Actualiza un producto | Admin |
| DELETE | `/api/productos/:id` | Elimina un producto | Admin |
| GET, POST | `/api/categorias` | Lista y crea categorías | Público |
| POST | `/api/usuarios/registro` | Registra un usuario | Público |
| POST | `/api/usuarios/login` | Inicia sesión | Público |
| GET | `/api/usuarios/perfil` | Devuelve el usuario logueado | Con token |
| GET | `/api/pedidos` | Lista los pedidos propios | Con token |
| POST | `/api/pedidos` | Crea un pedido | Con token |


### Variables de entorno del backend

Crear `server/.env` con:

| Variable | Descripción |
|---|---|
| `MONGO_URI` | String de conexión de MongoDB Atlas, con el nombre de la base antes del `?` |
| `PORT` | Opcional. En local usa 3000; Render lo asigna solo. |


`MONGO_URI=mongodb+srv://<usuario>:<contraseña>@<cluster>.mongodb.net/muebleriaJotaDB?retryWrites=true&w=majority`


---

## Instalación y ejecución en local

Requisitos: Node.js 20.6 o superior y npm.

### Backend

```bash
cd server
npm install
# crear server/.env 
npm run seed
npm run dev   # http://localhost:3000
```

### Frontend

```bash
cd client
npm install
npm run dev   # http://localhost:5173 (o el puerto que indique Vite)
```

Ambos deben estar corriendo a la vez: el proxy de Vite envía las llamadas `/api` al backend en el puerto 3000.

## Tecnologías utilizadas 

**Frontend:** React, Vite, React Router DOM, JavaScript, HTML, CSS.

**Backend:** Node.js, Express, Mongoose, MongoDB Atlas, CORS, Nodemon, bycrypt, JSON Web Token.

**Despliegue:** Render (backend) y Vercel (frontend).
