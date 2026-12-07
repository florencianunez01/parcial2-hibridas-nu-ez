# Seoul Glow — Skin care coreano (MERN)

Parcial 2 de Aplicaciones Híbridas. Catálogo de productos de skin care coreano organizados por
paso de la rutina, con backend en Node + Express + MongoDB (API REST con autenticación JWT) y
frontend en React con Vite. Es la continuación del [Parcial 1](https://github.com/florencianunez01/parcial1-hibridas).

El proyecto tiene tres entidades: **usuarios**, **productos** y **marcas**.
Cada producto pertenece a una marca, y una marca puede no tener ningún producto.

## Sitio publicado

| Parte | URL |
|---|---|
| Frontend | https://parcial2-hibridas-nu-ez.vercel.app |
| Backend (API REST) | https://parcial2-hibridas-nu-ez.onrender.com/api |

Usuario de prueba:

| Email | Contraseña | Qué puede hacer |
|---|---|---|
| `demo@seoulglow.com` | `demo1234` | Crear, editar y eliminar productos y marcas, y editar su perfil |

También se puede crear una cuenta nueva desde **Crear cuenta**: cualquier usuario registrado
tiene los mismos permisos que el de prueba.

> La API corre en el plan gratuito de Render, que apaga el servicio después de un rato
> sin tráfico. Si la primera visita tarda en responder, es el servidor despertando:
> esperá unos segundos (puede llegar a un minuto) y recargá.

## Secciones

- **Parte pública:** inicio con los 5 pasos de la rutina y los últimos productos, listado de
  productos con búsqueda por nombre y filtros por categoría, marca e ingrediente, detalle de
  cada producto, listado de marcas y detalle de marca con sus productos.
- **Parte con sesión iniciada:** alta, edición y baja de productos y de marcas, y perfil del
  usuario. Las rutas están protegidas con `ProtectedRoute`, que redirige al login si no hay
  sesión y, después de ingresar, vuelve a la página que se quería abrir.

## Tecnologías

**Backend:** Express 5, Mongoose, bcryptjs, jsonwebtoken, cors, dotenv.
**Frontend:** React 19, Vite, React Router, Context API, hooks propios (`useAuth`, `useFetch`, `useForm`), CSS propio.

## Estructura

```
backend/
├── index.js             arma Express: CORS, JSON, rutas y manejo de errores
├── config/              variables de entorno y conexión a MongoDB
├── models/              esquemas de Mongoose (User, Brand, Product)
├── routes/              routers de cada recurso (URIs)
├── controllers/         reciben el pedido y arman la respuesta HTTP
├── services/            lógica y acceso a la base de datos
├── middlewares/         token JWT, validación de body e ID, manejo de errores
├── validations/         reglas de validación de cada entidad
├── seed.js              carga de datos de prueba
└── scripts/             MongoDB local para desarrollo

frontend/src/
├── api/                 toda la comunicación con la API (las vistas no usan fetch)
├── components/          reutilizables (Navbar, Layout, cards, filtros, formularios, ProtectedRoute)
├── context/             AuthContext, el estado de la sesión
├── hooks/               useAuth, useFetch y useForm
├── pages/               una página por ruta
├── validations/         validaciones del lado del cliente
└── utils/               formato de precios
```

Flujo de un pedido en el backend: `router → middlewares (token, validación) → controller → service → model`.

## Cómo levantarlo

Necesitás Node 20 o superior y una base de datos MongoDB (Atlas o local).

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env     # completar con los datos reales
npm run dev
```

Variables del `.env`:

| Variable | Para qué sirve |
|---|---|
| `MONGO_URI` | string de conexión a MongoDB, con el nombre de la base (`.../seoul_glow`) |
| `JWT_SECRET` | clave con la que se firman los tokens (obligatoria) |
| `JWT_EXPIRES_IN` | duración del token (por defecto `2h`) |
| `CORS_ORIGIN` | orígenes que pueden llamar a la API, separados por coma (por defecto `http://localhost:5175`) |
| `PORT` | puerto de la API (por defecto `3333`) |

Si no tenés MongoDB instalado, el proyecto trae un Mongo local para desarrollo. Dejalo corriendo
en otra terminal (los datos se guardan en `backend/.mongo-data`):

```bash
npm run db:local
```

Para cargar datos de prueba (5 marcas, 11 productos y un usuario):

```bash
npm run seed
```

Crea `demo@seoulglow.com` con contraseña `demo1234`. **Ojo:** borra los datos anteriores de esa base.

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

El front queda en http://localhost:5175 y pega contra `VITE_API_URL` (por defecto `http://localhost:3333/api`).

## Cómo está desplegado

| Parte | Servicio | Configuración |
|---|---|---|
| Base de datos | MongoDB Atlas (plan free) | Cluster `Cluster0`, base `seoul_glow`, usuario `seoulglow_app` con permiso de lectura y escritura. En Network Access está habilitado `0.0.0.0/0` para que Render pueda conectarse, ya que no tiene una IP fija. |
| Backend | Render (Web Service, plan free) | Root directory `backend`, build `npm install --omit=dev`, start `npm start`. Las variables del `.env` se cargan como Environment Variables; `CORS_ORIGIN` incluye la URL de Vercel. El puerto lo asigna Render y el código lo lee con `process.env.PORT`. |
| Frontend | Vercel (plan free) | Root directory `frontend`, preset Vite, build `npm run build`, salida `dist`. La variable `VITE_API_URL` apunta a la API de Render. |

El archivo `frontend/vercel.json` redirige todas las rutas a `index.html`, para que recargar una
URL interna como `/productos` la resuelva React Router en lugar de devolver un 404.

Los dos servicios están conectados al repositorio de GitHub, así que un push a `main` dispara un nuevo deploy.

## Modelado de la base de datos

**Users**
```json
{ "_id": "ObjectId", "name": "Usuario Demo", "email": "demo@seoulglow.com", "password": "<hash bcrypt>", "createdAt": "...", "updatedAt": "..." }
```

**Brands**
```json
{ "_id": "ObjectId", "name": "COSRX", "photo": "https://...", "description": "...", "created_by": "ObjectId(User)" }
```

**Products**
```json
{
  "_id": "ObjectId",
  "name": "Advanced Snail 96 Mucin Power Essence",
  "description": "Esencia liviana que hidrata y calma la piel.",
  "ingredients": ["Mucina de caracol", "Ácido hialurónico"],
  "link": "https://www.cosrx.com",
  "img": "https://...",
  "price": 21500,
  "category": "serum",
  "brand_id": "ObjectId(Brand)",
  "created_by": "ObjectId(User)"
}
```

- Cada producto referencia a su marca con `brand_id` (relación 1 a N). La marca no guarda un
  array de productos: se obtienen consultando `Products` por `brand_id`, que tiene índice.
- Al listar productos se hace `populate` del nombre y la foto de la marca.
- Una marca **no se puede eliminar si tiene productos** (la API responde `409`).
- El email del usuario es único.
- Las categorías son fijas (los pasos de la rutina): `limpiador`, `tonico`, `serum`, `hidratante`, `protector-solar`.

## Endpoints

### Usuarios

| Método | URI | Acceso |
|---|---|---|
| POST | `/api/usuarios` | público (registro, devuelve el token) |
| POST | `/api/usuarios/login` | público (devuelve el token) |
| GET | `/api/usuarios/perfil` | con token |
| PATCH | `/api/usuarios/perfil` | con token (cambia el nombre) |

### Productos

| Método | URI | Acceso |
|---|---|---|
| GET | `/api/productos` | público (filtros combinables: `category`, `brand_id`, `ingredient`, `q`) |
| GET | `/api/productos/:id` | público |
| POST | `/api/productos` | con token |
| PUT | `/api/productos/:id` | con token |
| PATCH | `/api/productos/:id` | con token |
| DELETE | `/api/productos/:id` | con token |

### Marcas

| Método | URI | Acceso |
|---|---|---|
| GET | `/api/marcas` | público (`q` busca por nombre) |
| GET | `/api/marcas/:id` | público |
| GET | `/api/marcas/:id/productos` | público |
| POST | `/api/marcas` | con token |
| PUT | `/api/marcas/:id` | con token |
| PATCH | `/api/marcas/:id` | con token |
| DELETE | `/api/marcas/:id` | con token (solo si no tiene productos) |

### Categorías

| Método | URI | Acceso |
|---|---|---|
| GET | `/api/categorias` | público |

Códigos de respuesta: `200` OK · `201` creado · `400` datos, ID o JSON inválidos · `401` sin sesión
o credenciales incorrectas · `404` no encontrado · `409` email o marca duplicados, marca con productos · `500` error del servidor.

## Autenticación

El registro y el login devuelven un JWT firmado con `JWT_SECRET`. El frontend lo guarda en
`localStorage` y lo manda en cada pedido con el header `Authorization: Bearer <token>`.

En el backend, el middleware `requireAuth` verifica el token y deja el usuario en `req.user`;
las rutas de escritura solo se pueden usar con un token válido. Si el token falta o venció,
la API responde `401` y el frontend cierra la sesión.

Las contraseñas se guardan encriptadas con bcrypt y nunca se devuelven en las respuestas.

## Validación

Los mismos campos se validan en los dos lados con las mismas reglas:

- **Backend:** el middleware `validateBody` corre antes del controlador, descarta los campos que
  no corresponden y, si algo está mal, responde `400` con el error de cada campo. Además, los
  esquemas de Mongoose vuelven a validar antes de guardar.
- **Frontend:** el hook `useForm` valida antes de mandar el formulario y muestra el error debajo
  de cada campo. Si la API devuelve errores, también los muestra en el campo que corresponde.

```json
{ "error": "Datos inválidos", "details": { "price": "El precio debe ser un número mayor o igual a 0" } }
```

## Manejo del estado

- **Sesión (global):** `AuthContext` guarda el usuario y expone `login`, `register`, `logout` y
  `updateProfile`. Al abrir la app valida el token guardado contra `/api/usuarios/perfil`.
- **Datos de la API:** cada página los pide con `useFetch`, que maneja `loading`, `error` y `data`.
- **Filtros:** se guardan en la URL (`useSearchParams`), así se pueden compartir y sobreviven al recargar.

## Páginas del frontend

| Ruta | Qué muestra | Acceso |
|---|---|---|
| `/` | los 5 pasos de la rutina y los últimos productos | público |
| `/productos` | listado con búsqueda y filtros | público |
| `/productos/:id` | detalle del producto | público |
| `/marcas` | listado de marcas | público |
| `/marcas/:id` | marca y sus productos | público |
| `/login` y `/registro` | ingreso y registro | solo sin sesión |
| `/productos/nuevo` y `/productos/:id/editar` | alta y edición de productos | con sesión |
| `/marcas/nueva` y `/marcas/:id/editar` | alta y edición de marcas | con sesión |
| `/perfil` | perfil del usuario | con sesión |

## Créditos

Las fotos de los datos de ejemplo son imágenes de cosmética de [Unsplash](https://unsplash.com)
(licencia libre), elegidas sin logos de marcas reales.
