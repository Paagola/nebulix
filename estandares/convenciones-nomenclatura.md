# Convenciones de Nomenclatura

> Aplican a todos los proyectos. Consistencia en los nombres elimina fricción cognitiva
> y hace que el código sea predecible sin necesidad de leerlo.

---

## Resumen rápido

| Elemento | Convención | Ejemplo |
|---|---|---|
| Archivos de componentes (React) | PascalCase | `ProductCard.jsx` |
| Archivos de componentes (Flutter) | snake_case | `product_card.dart` |
| Archivos de lógica / utils / services | camelCase (JS) / snake_case (Dart/Python) | `useProducts.js` / `product_service.dart` |
| Archivos de estilos | mismo nombre que el componente + `.module.css` | `ProductCard.module.css` |
| Carpetas | kebab-case en español | `procesos-internos/` |
| Variables y funciones (JS/TS) | camelCase | `getUserById` |
| Variables y funciones (Dart/Python) | camelCase / snake_case | `getUserById` / `get_user_by_id` |
| Clases e interfaces | PascalCase | `UserRepository` |
| Constantes globales | SCREAMING_SNAKE_CASE | `MAX_FILE_SIZE_BYTES` |
| Tipos TypeScript | PascalCase con sufijo descriptivo | `UserDTO`, `ProductResponse` |
| Tablas de base de datos | snake_case en plural | `user_reservations` |
| Columnas de base de datos | snake_case | `created_at`, `phone_number` |
| Variables de entorno | SCREAMING_SNAKE_CASE | `DATABASE_URL`, `JWT_SECRET` |
| Ramas Git | kebab-case con prefijo | `feat/reservas-online`, `fix/login-error` |
| Commits Git | Conventional Commits (ver abajo) | `feat: add reservation form` |

---

## Nomenclatura de archivos en detalle

### Componentes (React / Next.js)
```
✅ ProductCard.jsx          — componente, PascalCase
✅ ProductCard.module.css   — estilos del componente, mismo nombre
✅ ProductCard.test.jsx     — tests del componente, mismo nombre
✅ useProducts.js           — hook, camelCase con prefijo "use"
✅ products.service.js      — servicio, camelCase con sufijo ".service"
✅ products.schema.js       — validación, camelCase con sufijo ".schema"

❌ productcard.jsx
❌ product_card.jsx
❌ ProductCardComponent.jsx  — "Component" es redundante
```

### Widgets (Flutter / Dart)
```
✅ product_card.dart         — widget, snake_case
✅ product_card_test.dart    — test, mismo nombre + "_test"
✅ product_service.dart      — servicio, snake_case con sufijo "_service"
✅ product_repository.dart   — repositorio, snake_case con sufijo "_repository"
✅ product_model.dart        — modelo, snake_case con sufijo "_model"

❌ ProductCard.dart
❌ productCard.dart
```

### Carpetas del proyecto
```
✅ components/
✅ user-profile/            — feature con varias palabras: kebab-case
✅ assets/images/

❌ Components/
❌ userProfile/
❌ user_profile/
```

---

## Nomenclatura de código en detalle

### Variables
```javascript
// ✅ Sustantivos descriptivos
const userList = []
const currentProduct = {}
const totalPrice = 0

// ✅ Booleanos con prefijo is/has/can/should
const isLoading = false
const hasError = true
const canSubmit = false
const shouldRedirect = true

// ❌ Abreviaciones y nombres vagos
const u = {}
const lst = []
const data = {}      // ¿qué datos?
const info = {}      // ¿qué información?
const temp = ''      // nunca "temp"
const aux = []       // nunca "aux"
```

### Funciones
```javascript
// ✅ Verbos descriptivos
function getUserById(id) {}
function formatCurrency(amount, currency) {}
function validateReservationForm(formData) {}
function sendConfirmationEmail(reservation) {}

// ✅ Handlers de eventos con prefijo "handle"
function handleSubmit(event) {}
function handleProductDelete(productId) {}

// ✅ Funciones que retornan booleano con prefijo "is/has/can"
function isValidEmail(email) {}
function hasRequiredFields(form) {}

// ❌ Nombres vagos
function process(data) {}
function doStuff() {}
function handle() {}
function update() {}   // ¿qué actualiza?
```

### Clases e interfaces (TypeScript)
```typescript
// ✅ Clases: PascalCase, sustantivo
class UserRepository {}
class ReservationService {}
class ProductValidator {}

// ✅ Interfaces: PascalCase, sustantivo (sin prefijo "I")
interface User {}
interface ReservationDTO {}      // DTO = Data Transfer Object (lo que viene de la API)
interface ProductFormValues {}   // lo que hay en el formulario

// ❌
interface IUser {}               // prefijo "I" innecesario en TypeScript moderno
class userRepository {}
```

---

## Conventional Commits — formato de mensajes Git

Todos los commits siguen este formato:
```
<tipo>(<área opcional>): <descripción en inglés, imperativo, minúsculas>
```

### Tipos permitidos

| Tipo | Cuándo usarlo |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `style` | Cambios de estilos / formato (sin cambio de lógica) |
| `refactor` | Reestructuración de código sin cambio de funcionalidad |
| `docs` | Cambios en documentación |
| `test` | Añadir o corregir tests |
| `chore` | Tareas de mantenimiento (actualizar dependencias, config...) |
| `perf` | Mejora de rendimiento |
| `security` | Corrección de vulnerabilidad |

### Ejemplos
```
feat(reservations): add online booking form
fix(auth): handle expired JWT token correctly
style(product-card): adjust spacing and font size
refactor(services): extract API calls to products.service.js
docs: update setup instructions in README
chore: update dependencies to latest versions
security: sanitize user inputs in contact form
```

---

## Nomenclatura de base de datos

### Tablas
```sql
✅  users
✅  reservations
✅  product_categories
✅  user_reservations      — tabla de relación N:M

❌  User
❌  tbl_users
❌  reservation
```

### Columnas
```sql
✅  id                      — clave primaria
✅  created_at              — timestamp de creación
✅  updated_at              — timestamp de última actualización
✅  deleted_at              — soft delete (null = activo)
✅  user_id                 — clave foránea: tabla_en_singular + "_id"
✅  first_name
✅  phone_number
✅  is_active               — booleanos con prefijo "is_"

❌  createdAt               — camelCase no va en SQL
❌  userId
❌  active                  — ambiguo sin prefijo "is_"
```

---

## Nomenclatura de rutas de API REST

```
✅ GET    /users                   — listar todos
✅ GET    /users/:id               — obtener uno
✅ POST   /users                   — crear
✅ PUT    /users/:id               — actualizar completo
✅ PATCH  /users/:id               — actualizar parcial
✅ DELETE /users/:id               — eliminar

✅ GET    /users/:id/reservations  — recursos anidados

❌ GET    /getUsers
❌ POST   /createUser
❌ GET    /user                    — singular (usar plural siempre)
❌ GET    /Users                   — mayúsculas
```
