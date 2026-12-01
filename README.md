# XenonBytes — Backend

API REST para la tienda **XenonBytes**: catálogo de productos, carrito por usuario, autenticación con JWT y herramientas de IA (catalogador, generador de productos y asistente de chat) construidas sobre el SDK de Anthropic (Claude).

## Stack

- **Node.js + Express 5** — servidor HTTP y enrutado.
- **TypeScript** — ejecutado en runtime con [`tsx`](https://github.com/privatenumber/tsx) (sin paso de compilación en desarrollo).
- **Prisma 6** — ORM sobre **PostgreSQL**.
- **JWT** (`jsonwebtoken`) + **bcryptjs** — autenticación y hash de contraseñas.
- **@anthropic-ai/sdk** — integración con Claude para el catalogador, el generador y el chat.
- **cors** — control de orígenes permitidos.

## Estructura del proyecto

```
BACKEND/
├── prisma/
│   ├── migrations/            # Historial de migraciones SQL
│   ├── schema.prisma          # Modelo de datos (PostgreSQL)
│   └── seed.ts                # Datos iniciales
├── src/
│   ├── index.ts               # Punto de entrada: configura Express y monta los routers
│   ├── lib/
│   │   └── prisma.ts          # Cliente singleton de Prisma
│   ├── middleware/
│   │   └── protegerRuta.ts    # Verificación del JWT (rutas protegidas)
│   ├── routes/                # Endpoints por dominio
│   │   ├── auth.routes.ts
│   │   ├── productos.routes.ts
│   │   ├── carrito.routes.ts
│   │   ├── categorias.routes.ts
│   │   ├── catalogador.routes.ts
│   │   ├── generador.routes.ts
│   │   └── chat.routes.ts
│   ├── services/              # Lógica de IA (Claude)
│   │   ├── catalogador.services.ts
│   │   ├── generador.services.ts
│   │   ├── chat.services.ts
│   │   └── chatTools.ts
│   └── types/                 # Tipos compartidos
├── .env                       # Variables de entorno (NO versionar)
├── package.json
└── tsconfig.json
```

## Modelo de datos

| Modelo         | Descripción |
|----------------|-------------|
| `Categoria`    | Categorías de producto (nombre único). |
| `Producto`     | Producto con `titulo`, `sku`, `precio`, `stock`, `descripcion` y relación a `Categoria`. |
| `User`         | Usuario con `email` único y contraseña hasheada. |
| `CarritoItem`  | Ítem de carrito asociado a un `User` y un `Producto` (borrado en cascada al eliminar el usuario). |
| `Conversacion` | Hilo de chat, opcionalmente ligado a un `User`. |
| `Mensaje`      | Mensaje de una conversación (`rol` + `contenido` en JSON). |

## Requisitos previos

- **Node.js 18+**
- **PostgreSQL** en ejecución (local o remoto)
- Una **API key de Anthropic** para las funciones de IA

## Variables de entorno

Crea un archivo `.env` en la raíz de `BACKEND/` con las siguientes variables:

```env
# Base de datos PostgreSQL
DATABASE_URL="postgresql://USUARIO:CONTRASEÑA@localhost:5432/xenonbytes_db?schema=public"

# Secreto para firmar los JWT
JWT_SECRET="tu_secreto_largo_y_aleatorio"

# Clave del SDK de Anthropic (Claude)
ANTHROPIC_API_KEY="sk-ant-..."

# Orígenes permitidos por CORS (separados por coma)
CORS_ORIGINS="http://localhost:5173"

# Puerto (opcional, por defecto 3000)
PORT=3000
```

> ⚠️ **Nunca** subas el `.env` con claves reales a un repositorio. Usa `.env.example` para documentar las variables sin valores sensibles.

## Instalación y ejecución

```bash
# 1. Instalar dependencias
npm install

# 2. Generar el cliente de Prisma y aplicar migraciones
npx prisma generate
npx prisma migrate dev

# 3. (Opcional) Cargar datos de ejemplo
npx prisma db seed

# 4. Arrancar el servidor en modo desarrollo (recarga en caliente)
npm run dev
```

El servidor queda disponible en `http://localhost:3000`.

## Scripts disponibles

| Script          | Acción |
|-----------------|--------|
| `npm run dev`   | Arranca el servidor con `tsx watch` (recarga automática). |
| `npm start`     | Arranca el servidor con `tsx` (sin watch). |
| `npm run build` | Genera el cliente de Prisma y aplica las migraciones en producción (`prisma migrate deploy`). |

## Endpoints de la API

### Salud
| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET`  | `/` | Comprobación de que el backend responde. |

### Autenticación — `/auth`
| Método | Ruta | Protegido | Descripción |
|--------|------|-----------|-------------|
| `POST` | `/auth/register` | No | Registra un usuario (`email`, `password`, `nombre`). |
| `POST` | `/auth/login`    | No | Inicia sesión y devuelve un `token` JWT (expira en 1 h). |
| `GET`  | `/auth/me`       | Sí | Devuelve el usuario autenticado. |

### Productos — `/productos`
| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET`  | `/productos` | Lista paginada (12 por página). Query params: `page`, `categoria`, `busqueda`, `disponibles=true`. |

### Carrito — `/carrito` *(todas protegidas)*
| Método  | Ruta | Descripción |
|---------|------|-------------|
| `GET`   | `/carrito`     | Ítems del carrito del usuario (con el producto incluido). |
| `POST`  | `/carrito`     | Agrega un ítem (`productoId`, `cantidad`, `seleccionado`). |
| `PATCH` | `/carrito/:id` | Actualiza cantidad / selección de un ítem. |
| `DELETE`| `/carrito/:id` | Elimina un ítem. |

### Categorías — `/categorias`
| Método  | Ruta | Descripción |
|---------|------|-------------|
| `GET`   | `/categorias`     | Lista todas las categorías. |
| `POST`  | `/categorias`     | Crea una categoría (`nombre`). |
| `PATCH` | `/categorias/:id` | Renombra una categoría. |
| `DELETE`| `/categorias/:id` | Elimina una categoría. Usa `?cascade=true` para borrar también sus productos. |

### Catalogador (IA) — `/catalogador`
| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/catalogador/extraer`   | Recibe `texto` libre y Claude extrae los datos estructurados del producto. |
| `POST` | `/catalogador/registrar` | Registra un producto (`titulo`, `precio`, `categoria`, `esNueva`, `descripcion`). |

### Generador (IA) — `/generador`
| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/generador/generar` | Genera entre 1 y 20 productos de una `categoria` dada con Claude. |

### Chat / Asistente (IA) — `/chat`
| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/chat` | Envía un `mensaje` y un `conversacionId` (`null` para iniciar). Claude responde usando *tools* y la conversación se persiste. |

## Autenticación

Las rutas protegidas esperan el token en la cabecera:

```
Authorization: Bearer <token>
```

El token se obtiene en `POST /auth/login` y caduca a la hora.

## Notas

- El cliente del frontend por defecto corre en `http://localhost:5173`; añádelo a `CORS_ORIGINS` si cambias el puerto.
- Para explorar la base de datos visualmente: `npx prisma studio`.
