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

## Estructura para landing pages estáticas (HTML + CSS + JS vanilla)

Para landing pages sin framework, sin bundler y sin gestión de estado. Ideal cuando la prioridad es velocidad de despliegue, sin dependencias de build y con el cliente en un hosting estático sencillo.

```
proyecto-cliente/
├── context.md             — Reglas del proyecto adaptadas al stack
├── pendiente.md           — Datos reales pendientes del cliente
├── estilo.md              — Guía visual: paleta, tipografía, secciones, prompts IA
├── landing_context/       — Documentación de diseño (no se toca durante el desarrollo)
│   ├── 01-marca-y-contenido.md
│   ├── 02-paginas-y-secciones.md
│   ├── 03-logica-tecnica.md
│   ├── 04-diseno-visual.md
│   ├── 05-integraciones.md
│   └── 06-mejoras-pendientes.md
├── index.html
├── gracias.html           — Solo si hay pasarela de pago / compra
├── cancelado.html         — Solo si hay pasarela de pago / compra
└── assets/
    ├── css/
    │   ├── variables.css  — Solo variables CSS (:root). Ningún color fuera de aquí.
    │   ├── base.css       — Reset, body, tipografía global, clases utilitarias
    │   ├── nav.css        — Navegación fija + menú móvil overlay
    │   ├── hero.css       — Hero section + animaciones de entrada
    │   ├── [seccion].css  — Un archivo por sección del diseño (máx. 150 líneas c/u)
    │   ├── footer.css     — Footer
    │   ├── modal.css      — Modales (contacto u otros)
    │   ├── status.css     — Páginas de estado (gracias, cancelado) si existen
    │   └── responsive.css — Todos los media queries agrupados (máx. 200 líneas)
    ├── js/
    │   ├── constants.js   — Magic numbers y selectores reutilizables
    │   ├── nav.js         — Lógica de nav scroll + menú móvil
    │   ├── [modulo].js    — Un archivo por responsabilidad funcional
    │   └── main.js        — Solo importa e inicializa los módulos. Sin lógica propia.
    └── img/
        └── [assets del proyecto]
```

### Reglas específicas de este stack

- **Sin estilos `style=""` inline** en el HTML. Todo va al CSS correspondiente con clase descriptiva.
- **Sin IDs para estilos**: los IDs son exclusivos para selectores JS.
- **CSS por sección**: cada sección del diseño tiene su propio archivo `.css`. Un archivo `.css` monolítico está prohibido.
- **JS por responsabilidad**: cada comportamiento (nav, modal, formulario, animaciones) tiene su propio módulo. `main.js` solo orquesta.
- **Todos los valores mágicos** (umbrales de scroll, delays, breakpoints) van en `constants.js`.
- Los datos inventados o pendientes del cliente se marcan con `// [INVENTADO]` (JS) o `<!-- [INVENTADO] -->` (HTML) y se registran en `pendiente.md`.

---

## Estructura para landing pages Astro + React

Para landings que necesitan componentes con estado interactivo en cliente (grids con hover, animaciones físicas) sin abandonar el HTML estático de Astro.

```
proyecto-cliente/src/
├── public/
│   └── img/                   — Imágenes estáticas (PNG, JPG, WebP)
├── src/
│   ├── components/
│   │   ├── ui/                — Componentes React genéricos sin lógica de negocio
│   │   │   ├── focus-cards.tsx
│   │   │   └── ...
│   │   ├── Nav.astro          — Componentes Astro normales
│   │   ├── Hero.astro
│   │   └── [Seccion].astro
│   ├── data/
│   │   └── *.json             — Datos dinámicos (eventos, stats, cards)
│   ├── layouts/
│   │   └── Layout.astro       — Layout base: importa CSS global + Tailwind
│   ├── lib/
│   │   └── utils.ts           — cn() utility (clsx + tailwind-merge)
│   ├── pages/
│   │   └── index.astro        — Compone las secciones; contiene el JS de scroll
│   └── styles/
│       ├── variables.css      — Variables CSS: paleta, tipografía, sombras
│       ├── base.css           — Reset, body, animate-on-scroll, utilities
│       └── tailwind.css       — Solo @tailwind components + utilities (sin @base)
├── astro.config.mjs           — integrations: [react(), tailwind({ applyBaseStyles: false })]
├── tailwind.config.mjs        — content: ['./src/**/*.{astro,html,js,jsx,ts,tsx}']
└── tsconfig.json              — paths: { "@/*": ["./src/*"] }
```

**Reglas específicas:**
- Componentes React en `components/ui/` — solo se usan si requieren estado en cliente
- Usar `client:only="react"` para componentes con hooks del DOM (no `client:load`)
- CSS del proyecto en `variables.css` / `base.css` — los componentes React acceden a las variables via `style={{ color: "var(--gold)" }}`
- Tailwind solo para las clases de los componentes React — el CSS global del proyecto sigue en archivos `.css`
- Ver `estandares/integracion-react-en-astro.md` para instalación y gotchas de versiones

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
