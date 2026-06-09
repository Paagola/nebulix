# Estructura de Proyectos Backend

> Aplica a APIs REST desarrolladas con Node.js (Express / Fastify) o Python (FastAPI).
> La estructura separa estrictamente el enrutamiento, la lógica de negocio y el acceso a datos.

---

## Estructura estándar (Node.js / Express)

```
api-proyecto-cliente/
├── src/
│   ├── config/                     # Configuración del entorno y servicios externos
│   │   ├── database.js             # Conexión a base de datos
│   │   ├── env.js                  # Carga y valida variables de entorno
│   │   └── logger.js               # Configuración del sistema de logs
│   │
│   ├── routes/                     # Definición de rutas (sin lógica)
│   │   ├── index.js                # Agrega todas las rutas con su prefijo
│   │   ├── reservations.routes.js
│   │   ├── products.routes.js
│   │   └── auth.routes.js
│   │
│   ├── controllers/                # Maneja request/response (sin lógica de negocio)
│   │   ├── reservations.controller.js
│   │   ├── products.controller.js
│   │   └── auth.controller.js
│   │
│   ├── services/                   # Lógica de negocio (sin conocer HTTP)
│   │   ├── reservations.service.js
│   │   ├── products.service.js
│   │   ├── auth.service.js
│   │   └── email.service.js        # Servicio de emails transaccionales
│   │
│   ├── repositories/               # Acceso a base de datos (queries)
│   │   ├── reservations.repository.js
│   │   ├── products.repository.js
│   │   └── users.repository.js
│   │
│   ├── models/                     # Esquemas / modelos de base de datos
│   │   ├── reservation.model.js
│   │   ├── product.model.js
│   │   └── user.model.js
│   │
│   ├── middleware/                 # Funciones que procesan requests antes del controller
│   │   ├── auth.middleware.js      # Verificación de JWT / sesión
│   │   ├── validate.middleware.js  # Validación de body con schema
│   │   ├── rateLimiter.middleware.js
│   │   └── errorHandler.middleware.js  # Manejador global de errores
│   │
│   ├── validators/                 # Schemas de validación de entrada (Zod, Joi, Yup)
│   │   ├── reservation.schema.js
│   │   ├── product.schema.js
│   │   └── auth.schema.js
│   │
│   ├── utils/                      # Funciones de utilidad puras
│   │   ├── errors.js               # Clases de errores personalizados
│   │   ├── formatters.js           # Transformaciones de datos
│   │   └── crypto.js               # Hashing, tokens
│   │
│   └── app.js                      # Configuración de Express: middlewares y rutas
│
├── migrations/                     # Migraciones de base de datos (en orden numérico)
│   ├── 001_create_users.sql
│   ├── 002_create_products.sql
│   └── 003_create_reservations.sql
│
├── test/
│   ├── unit/                       # Tests de services y utils
│   └── integration/                # Tests de endpoints completos
│
├── .env.example
├── .gitignore
├── package.json
└── README.md                       # Instrucciones de instalación, variables necesarias y endpoints
```

---

## Reglas de flujo de datos

El flujo de una request sigue **siempre** este camino, sin saltarse capas:

```
Request HTTP
    ↓
Middleware (auth, validación, rate limit)
    ↓
Route (define la URL y llama al controller)
    ↓
Controller (extrae datos del request, llama al service, devuelve response)
    ↓
Service (lógica de negocio, orquesta repositorios)
    ↓
Repository (queries a la base de datos)
    ↓
Base de datos
```

### Responsabilidades por capa

| Capa | Sí hace | No hace |
|---|---|---|
| **Route** | Define URL, método HTTP, middlewares y controller | Lógica, acceso a datos |
| **Controller** | Lee `req`, llama al service, escribe `res` | Lógica de negocio, queries SQL |
| **Service** | Reglas de negocio, orquesta repositorios | Conocer `req`/`res`, queries SQL directas |
| **Repository** | Queries a la base de datos | Lógica de negocio, conocer HTTP |
| **Middleware** | Interceptar y transformar requests transversalmente | Lógica de negocio específica |

### Ejemplo de controller correcto

```javascript
// ✅ Controller delgado: solo coordina
async function createReservation(req, res, next) {
  try {
    const { date, time, guests, customerName } = req.body  // ya validado por middleware
    const reservation = await reservationsService.create({ date, time, guests, customerName })
    res.status(201).json({ success: true, data: reservation })
  } catch (error) {
    next(error)  // el error handler global lo procesa
  }
}

// ❌ Controller gordo: hace demasiado
async function createReservation(req, res) {
  const { date, time, guests } = req.body
  if (!date || !time) return res.status(400).json({ error: 'Faltan datos' })  // validación aquí = mal
  const existing = await db.query('SELECT * FROM reservations WHERE date = $1', [date])  // query directa = mal
  if (existing.rows.length > 10) return res.status(409).json({ error: 'Completo' })  // negocio aquí = mal
  // ...
}
```

---

## Gestión de errores en el backend

### Clases de error personalizadas (`utils/errors.js`)

```javascript
class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message)
    this.statusCode = statusCode
    this.code = code
    this.isOperational = true  // distingue errores esperados de bugs
  }
}

class NotFoundError extends AppError {
  constructor(resource) {
    super(`${resource} no encontrado`, 404, 'NOT_FOUND')
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 400, 'VALIDATION_ERROR')
  }
}

class UnauthorizedError extends AppError {
  constructor() {
    super('No autorizado', 401, 'UNAUTHORIZED')
  }
}
```

### Error handler global (`middleware/errorHandler.middleware.js`)
- Único lugar donde se formatean y devuelven todos los errores
- Los errores operacionales se devuelven al cliente con su mensaje
- Los errores inesperados (bugs) devuelven un mensaje genérico y se loguean completos

---

## Validación de entradas

- **Toda** entrada del cliente se valida con un schema antes de llegar al controller
- Usar Zod (TypeScript) o Joi (JavaScript) para definir schemas en `validators/`
- La validación se aplica como middleware, no dentro del controller ni del service

```javascript
// validators/reservation.schema.js
const createReservationSchema = z.object({
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/),
  time: z.string().regex(/^\d{2}:\d{2}$/),
  guests: z.number().int().min(1).max(20),
  customerName: z.string().min(2).max(100),
  customerEmail: z.string().email(),
  customerPhone: z.string().regex(/^\+?[0-9]{9,15}$/)
})
```

---

## Variables de entorno obligatorias

Todo proyecto backend debe tener estas variables documentadas en `.env.example`:

```bash
# Servidor
NODE_ENV=development
PORT=3000

# Base de datos
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Autenticación
JWT_SECRET=cambiar_por_secreto_seguro_minimo_32_chars
JWT_EXPIRES_IN=7d

# Email (si aplica)
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=

# Servicios externos (según proyecto)
GOOGLE_CALENDAR_API_KEY=
STRIPE_SECRET_KEY=
```
