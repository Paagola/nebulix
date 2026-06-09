# Estructura de Proyectos Web

> Aplica a proyectos con React, Next.js, Astro o JavaScript Vanilla con cierta complejidad.
> Para landing pages simples (< 5 páginas, sin lógica de estado), ver la sección "Proyectos simples" al final.

---

## Estructura estándar (React / Next.js)

```
proyecto-cliente/
├── public/                        # Archivos estáticos servidos directamente
│   ├── favicon.ico
│   ├── robots.txt
│   └── sitemap.xml
│
├── src/
│   ├── assets/                    # Recursos visuales importados en el código
│   │   ├── images/                # Imágenes (WebP preferido)
│   │   ├── icons/                 # SVG de iconos
│   │   └── fonts/                 # Fuentes locales (si no se usan de CDN)
│   │
│   ├── components/                # Componentes reutilizables
│   │   ├── ui/                    # Componentes genéricos sin lógica de negocio
│   │   │   ├── Button/
│   │   │   │   ├── Button.jsx
│   │   │   │   └── Button.module.css
│   │   │   ├── Input/
│   │   │   ├── Modal/
│   │   │   └── index.js           # Barrel export
│   │   └── [feature]/             # Componentes específicos de una feature
│   │       ├── ReservationForm/
│   │       │   ├── ReservationForm.jsx
│   │       │   └── ReservationForm.module.css
│   │       └── ProductCard/
│   │
│   ├── pages/                     # Componentes de página (o /app en Next.js 13+)
│   │   ├── Home/
│   │   │   ├── Home.jsx           # Solo compone sub-componentes, sin lógica
│   │   │   └── Home.module.css
│   │   ├── Contact/
│   │   └── Admin/                 # Páginas del panel de administración
│   │
│   ├── hooks/                     # Custom hooks (lógica y estado, sin JSX)
│   │   ├── useReservations.js
│   │   ├── useProducts.js
│   │   └── useAuth.js
│   │
│   ├── services/                  # Llamadas a APIs externas
│   │   ├── api.js                 # Cliente HTTP base (axios/fetch configurado)
│   │   ├── reservations.service.js
│   │   ├── products.service.js
│   │   └── auth.service.js
│   │
│   ├── utils/                     # Funciones puras de utilidad (sin side effects)
│   │   ├── formatters.js          # formatDate, formatCurrency, formatPhone
│   │   ├── validators.js          # isValidEmail, isValidPhone
│   │   └── helpers.js             # resto de utilidades
│   │
│   ├── constants/                 # Valores constantes de la aplicación
│   │   ├── routes.js              # Rutas de la app: export const ROUTES = {...}
│   │   ├── api.js                 # Endpoints: export const API_ENDPOINTS = {...}
│   │   └── config.js              # Configuración general
│   │
│   ├── types/                     # Tipos TypeScript (si se usa TS)
│   │   ├── user.types.ts
│   │   ├── reservation.types.ts
│   │   └── api.types.ts
│   │
│   ├── styles/                    # Estilos globales
│   │   ├── globals.css            # Reset, variables CSS, estilos base
│   │   ├── variables.css          # Variables de color, tipografía, espaciado
│   │   └── animations.css         # Keyframes y clases de animación globales
│   │
│   └── context/                   # React Context (solo si no se usa un gestor de estado)
│       └── AuthContext.jsx
│
├── .env.example                   # Plantilla de variables de entorno (sin valores reales)
├── .env.local                     # Variables locales (en .gitignore)
├── .gitignore
├── package.json
└── README.md                      # Instrucciones de instalación y uso del proyecto
```

---

## Reglas de la estructura web

### Carpeta `components/`
- Cada componente vive en **su propia carpeta** con el mismo nombre
- La carpeta contiene: el componente (`.jsx`), sus estilos (`.module.css`) y, si aplica, sus tests (`.test.jsx`)
- Los componentes de `ui/` no conocen el dominio del negocio (no saben qué es una "reserva" ni un "producto")
- Los componentes de `[feature]/` sí conocen el dominio, pero no hacen llamadas a API directamente

### Carpeta `pages/`
- Las páginas **no contienen lógica**: usan hooks para el estado y componen componentes para la UI
- Una página nunca hace un `fetch` directamente
- El nombre de la página coincide con la ruta (Home → `/`, Contact → `/contacto`)

### Carpeta `hooks/`
- Solo contienen lógica y estado, **sin JSX**
- Cada hook gestiona un dominio específico (`useReservations`, `useAuth`)
- Si un hook supera 80 líneas, evaluar si hace demasiadas cosas

### Carpeta `services/`
- Toda comunicación con APIs externas pasa por aquí
- Devuelven datos normalizados, nunca la respuesta cruda de la API
- Gestionan los errores HTTP y los convierten a errores de la aplicación

### Carpeta `styles/`
- **Sin estilos inline** en los componentes (`style={{ color: 'red' }}` está prohibido)
- Los colores, fuentes y espaciados del diseño se definen como variables CSS en `variables.css`
- Los estilos específicos de un componente van en su propio `.module.css` junto al componente

---

## Estructura para landing pages simples

Para proyectos sin gestión de estado ni lógica compleja (landing page, web corporativa):

```
proyecto-cliente/
├── public/
│   └── assets/
│       ├── images/
│       └── icons/
├── src/
│   ├── components/        # Secciones de la página
│   │   ├── Header/
│   │   ├── Hero/
│   │   ├── Services/
│   │   ├── Contact/
│   │   └── Footer/
│   ├── styles/
│   │   ├── globals.css
│   │   └── variables.css
│   └── utils/
│       └── validators.js  # Validación del formulario de contacto
├── index.html
└── .env.example
```

---

## Estructura del panel de administración

El panel de admin siempre está separado de la web pública, incluso si comparten repositorio:

```
src/
├── pages/
│   ├── public/            # Páginas accesibles sin login
│   └── admin/             # Páginas del panel (protegidas)
│       ├── Dashboard/
│       ├── Products/
│       ├── Reservations/
│       └── Settings/
```

Las rutas del admin siempre bajo `/admin/*` y protegidas con middleware de autenticación.
