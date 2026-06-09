# Reglas de Mantenibilidad

> Aplican a todos los proyectos, independientemente del lenguaje o framework.
> Estas reglas no son sugerencias: son el estándar mínimo de calidad de Nebulix.

---

## 1. Límites de tamaño

### Por archivo
| Tipo de archivo | Máximo recomendado | Máximo absoluto |
|---|---|---|
| Componente UI (React, Flutter widget) | 150 líneas | 200 líneas |
| Archivo de lógica / servicio | 200 líneas | 300 líneas |
| Archivo de rutas / configuración | 100 líneas | 150 líneas |
| Archivo de estilos (CSS, SCSS) | 150 líneas | 250 líneas |
| Modelo / tipo de datos | 80 líneas | 120 líneas |

> Si un archivo supera el máximo absoluto, **es obligatorio dividirlo** antes de continuar.
> No es una deuda técnica que "se resolverá después": se resuelve en el momento.

### Por función o método
| Medida | Límite |
|---|---|
| Líneas por función | Máximo 40 líneas |
| Parámetros por función | Máximo 4 (si necesita más, usar un objeto de configuración) |
| Niveles de indentación / anidamiento | Máximo 3 niveles |
| Complejidad ciclomática | Máximo 10 (no más de 10 caminos posibles en una función) |

### Por componente UI
- Un componente hace una sola cosa visible para el usuario
- Si un componente necesita más de 3 props para funcionar, evaluar si debe dividirse
- Los componentes de página (`Page`, `Screen`) no contienen lógica de negocio: solo componen sub-componentes

---

## 2. Separación de responsabilidades

### Regla de oro: lógica ≠ interfaz ≠ datos

```
❌ MAL: todo junto en un componente
─────────────────────────────────────
function ProductCard() {
  const [products, setProducts] = useState([])

  useEffect(() => {
    fetch('/api/products')           // lógica de datos
      .then(r => r.json())
      .then(setProducts)
  }, [])

  const discountedPrice = (p) =>     // lógica de negocio
    p.price * (1 - p.discount)

  return (                           // interfaz
    <div style={{ color: 'red' }}>   // estilos inline
      {products.map(p => ...)}
    </div>
  )
}

✅ BIEN: cada cosa en su lugar
─────────────────────────────────────
// services/products.service.js  → llamada a la API
// hooks/useProducts.js           → lógica y estado
// utils/pricing.js               → cálculo del precio
// components/ProductCard.jsx     → solo renderiza
// styles/ProductCard.module.css  → solo estilos
```

### Qué va dónde

| Tipo de código | Dónde va |
|---|---|
| Llamadas a API / base de datos | `services/` o `repositories/` |
| Estado y efectos secundarios | `hooks/` (web) o `providers/` (Flutter) |
| Cálculos y transformaciones de datos | `utils/` |
| Validación de formularios | `validators/` o `schemas/` |
| Constantes y valores fijos | `constants/` |
| Tipos e interfaces | `types/` o `models/` |
| Renderizado / UI pura | `components/` o `widgets/` |
| Estilos | archivos `.css`, `.scss` o `theme.dart` separados |

---

## 3. Sin magia — todo tiene nombre

### Números y strings mágicos
```javascript
❌ MAL
if (user.role === 3) { ... }
setTimeout(fn, 86400000)
const MAX = 1048576

✅ BIEN
const ROLE_ADMIN = 3                    // o mejor: enum/constante tipada
const ONE_DAY_MS = 24 * 60 * 60 * 1000
const MAX_FILE_SIZE_BYTES = 1024 * 1024 // 1 MB — explicado
```

Todos los valores literales que no sean `0`, `1`, `true`, `false` o strings de UI visibles deben vivir en `constants/`.

### Nombres de variables y funciones
- Mínimo 3 caracteres (excepto índices `i`, `j` en bucles simples)
- Verbos para funciones: `getUserById`, `formatDate`, `validateEmail`
- Sustantivos para datos: `userList`, `productPrice`, `errorMessage`
- Booleanos con prefijo: `isLoading`, `hasError`, `canSubmit`
- Sin abreviaciones: `usr` → `user`, `btn` → `button`, `cfg` → `config`

---

## 4. Gestión de errores

- **Todo `async/await` tiene `try/catch`** — sin excepciones
- Los errores se manejan en la capa que los puede resolver, no se propagan silenciosamente
- Nunca `catch(e) {}` vacío — mínimo un `console.error` en desarrollo, un log real en producción
- Los errores de API se normalizan antes de llegar a la UI (el componente no sabe si fue un 404 o un timeout)
- Los mensajes de error que ve el usuario están en español y son comprensibles (no mensajes técnicos)

```javascript
❌ MAL
try {
  await createReservation(data)
} catch(e) {}

✅ BIEN
try {
  await createReservation(data)
} catch (error) {
  logger.error('createReservation failed', { error, data })
  throw new AppError('No se pudo crear la reserva. Inténtalo de nuevo.', error)
}
```

---

## 5. Código muerto y comentarios

### Código comentado
**Prohibido** dejar código comentado en el repositorio. Si se necesita recuperar algo, está en el historial de Git.

```javascript
❌ MAL
// const oldFunction = () => { ... }
// TODO: arreglar esto algún día
function doSomething() { ... }

✅ BIEN
function doSomething() { ... }
// El historial de Git guarda lo que se eliminó
```

### Cuándo SÍ comentar
Solo cuando el **por qué** no es evidente. Nunca el **qué** (eso lo dice el código).

```javascript
❌ Explica el qué (innecesario)
// Multiplica precio por descuento
const final = price * (1 - discount)

✅ Explica el por qué (valioso)
// Stripe requiere el importe en céntimos (entero), no en euros
const amountInCents = Math.round(price * 100)
```

---

## 6. Dependencias externas

- Cada dependencia nueva debe estar justificada: ¿no se puede hacer con lo que ya hay?
- Revisar que la librería tenga mantenimiento activo (último commit < 12 meses)
- No instalar una librería de 50 KB para resolver algo que se hace en 5 líneas
- Las dependencias de desarrollo (`devDependencies`) nunca en `dependencies`
- Ejecutar `npm audit` (o equivalente) antes de cada entrega al cliente

---

## 7. Variables de entorno y configuración

- **Nunca hardcodear** URLs de API, claves, tokens o cualquier valor que cambia entre entornos
- Todo en variables de entorno: `.env.local` (desarrollo), `.env.production` (producción)
- Siempre tener un `.env.example` en el repositorio con las claves necesarias pero sin valores reales
- `.env` y `.env.local` siempre en `.gitignore`

```
❌ MAL
const API_URL = 'https://api.miservicio.com/v1'
const SECRET = 'abc123supersecret'

✅ BIEN
const API_URL = process.env.NEXT_PUBLIC_API_URL
const SECRET = process.env.JWT_SECRET
```

---

## 8. Checklist de mantenibilidad por archivo

Antes de marcar cualquier tarea de desarrollo como completada, verificar:

- [ ] El archivo no supera el límite de líneas correspondiente a su tipo
- [ ] Ninguna función supera 40 líneas ni 4 parámetros
- [ ] La lógica está separada de la interfaz
- [ ] No hay números o strings mágicos
- [ ] No hay código comentado
- [ ] Los errores están manejados explícitamente
- [ ] No hay variables de entorno hardcodeadas
- [ ] Los nombres de variables y funciones son descriptivos
