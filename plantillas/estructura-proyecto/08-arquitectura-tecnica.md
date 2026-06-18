# Arquitectura Técnica

> Completar después de los archivos de funcionalidades e integraciones, antes de desarrollar.
> Este archivo define las decisiones técnicas que guiarán todo el desarrollo.
>
> **Stack base de Nebulix:** React 19 + Vite 6 + Tailwind v4 + Motion v12 + TypeScript + Vercel.
> Solo cambiar si el proyecto lo requiere explícitamente y justificarlo abajo.

---

## Stack tecnológico elegido

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend | React 19 + TypeScript + Vite 6 | Stack estándar Nebulix — rendimiento, ecosistema, familiaridad del equipo |
| Estilos | Tailwind CSS v4 | Utilidades atómicas, sin CSS manual, coherente con el resto de proyectos |
| Animaciones | Motion v12 (`motion/react`) | Librería estándar Nebulix — **NUNCA importar desde `framer-motion`** |
| Iconos | Lucide React | Consistente con nebulix-consulting |
| Routing | React Router DOM v7 | SPA con rutas — páginas legales, paneles, etc. |
| Backend / API | Vercel Serverless Functions (`api/*.ts`) | Sin servidor que mantener, despliegue automático con el front |
| Email | Nodemailer + Gmail App Password | [COMPLETAR: o sustituir por Resend si el volumen lo requiere] |
| Base de datos | [COMPLETAR: Supabase / sin BBDD] | [COMPLETAR: justificación] |
| Autenticación | [COMPLETAR: Supabase Auth / JWT / sin auth] | [COMPLETAR: justificación] |
| Hosting | Vercel (free tier) | CD automático desde Git, serverless incluido, SSL gratuito |
| Automatizaciones | [COMPLETAR: n8n cloud / n8n self-hosted / ninguna] | [COMPLETAR] |

---

## Estructura de carpetas del proyecto

```
proyecto/
├── index.html                  # Entry point mínimo — solo metadatos + <div id="root">
├── src/
│   ├── main.tsx                # Monta la app React en #root
│   ├── App.tsx                 # Router raíz + layout global
│   ├── index.css               # Solo imports — ver src/styles/
│   ├── vite-env.d.ts
│   ├── assets/
│   │   ├── img/                # PNG, WebP, SVG estáticos
│   │   ├── gifs/               # Demos animadas de proyectos
│   │   └── video/              # Vídeos de fondo o hero
│   ├── styles/                 # CSS dividido por sección (máx. 300 líneas por archivo)
│   │   ├── variables.css       # @import "tailwindcss" + tokens :root + reset base
│   │   ├── nav.css
│   │   ├── hero.css
│   │   ├── [seccion].css       # Un archivo por sección o página
│   │   └── responsive.css      # Todos los @media queries juntos al final
│   ├── components/             # Componentes de sección y reutilizables
│   │   └── ui/                 # Componentes UI base (ScrollProgress, etc.)
│   ├── pages/                  # Páginas completas (AvisoLegal, Privacidad, etc.)
│   ├── constants/              # Datos estáticos exportados (nav, services, projects…)
│   └── hooks/                  # Custom hooks (useMouseTilt, useSectionParallax…)
├── api/
│   └── contact.ts              # Serverless function — formulario de contacto
├── .env.example                # Plantilla de variables — sin valores reales
├── .gitignore
├── package.json
├── tsconfig.json
├── vite.config.ts
└── vercel.json                 # Build command + rewrite SPA + rutas API
```

---

## Diagrama de flujo de datos

> Describir (o diagramar con ASCII) cómo fluye la información entre las partes del sistema.

```
[COMPLETAR según funcionalidades del proyecto. Ejemplo web corporativa con contacto:]

Usuario → Formulario contacto (React)
        → POST /api/contact (Vercel Serverless)
        → Nodemailer / Resend → Email al cliente
        ← JSON { ok: true } → Mensaje de confirmación en UI

[Si hay BBDD / reservas / panel:]
Usuario → Acción (React) → /api/[endpoint] → Supabase / BBDD
                                            → Email notificación
                        ← Respuesta → UI actualizada
```

---

## Modelo de datos

> Describir las entidades principales del sistema y sus relaciones.
> Si el proyecto no tiene base de datos, eliminar esta sección.

### [COMPLETAR: Nombre de la entidad — Ej. "Reserva"]

| Campo | Tipo | Descripción | Obligatorio |
|---|---|---|---|
| id | UUID | Identificador único | Sí |
| created_at | timestamp | Fecha de creación | Sí |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [Sí/No] |

---

## Variables de entorno necesarias

> Solo los nombres y su propósito. Los valores reales van únicamente en Vercel Dashboard — **nunca en el código ni en el repositorio**.

```env
# Email (formulario de contacto)
SMTP_USER=          # Cuenta Gmail usada para enviar (Ej. nebulix.consulting@gmail.com)
SMTP_PASS=          # App Password de Google (16 caracteres, sin espacios)

# [COMPLETAR: añadir si el proyecto usa BBDD, auth, pagos, etc.]
# DATABASE_URL=     # URL de conexión a Supabase / PostgreSQL
# SUPABASE_KEY=     # API key de Supabase (anon o service role)
# STRIPE_SECRET=    # Secret key de Stripe para pagos
```

---

## Reglas de código obligatorias

Estas reglas aplican a todos los proyectos Nebulix con este stack:

- **Animaciones:** `import { motion, AnimatePresence } from "motion/react"` — **nunca** `framer-motion`
- **Tailwind v4:** no generar clases arbitrarias con template literals (ej. `` `text-${color}-500` `` está prohibido)
- **Tailwind v4:** usar Motion para animaciones de altura — no `max-h-*` con transición CSS
- **CSS — máx. 300 líneas por archivo:** `src/index.css` es solo el punto de entrada de `@import`s. Los estilos van en `src/styles/[seccion].css`. Un archivo por sección o página. `src/styles/responsive.css` agrupa todos los `@media` al final. Esto facilita encontrar y editar estilos sin navegar 1000+ líneas.
- **CSS — fuentes externas (`@import url(...)`) SIEMPRE en `src/index.css` como primera línea**, antes de `@import "./styles/variables.css"`. PostCSS fusiona todos los archivos en orden; si el `@import url()` queda después del output de Tailwind (~1984 líneas), el build falla con `@import must precede all other statements`.
- **Assets dentro de `src/`:** las imágenes y recursos estáticos van en `src/assets/img/` (no en una carpeta `assets/` raíz). Así Vite los trata como módulos, permite hash de cache en build y los imports TS/TSX funcionan con rutas relativas correctas.
- **Imports de assets:** usar rutas relativas desde el archivo que importa (ej. `../assets/img/banner.webp` desde `src/components/`)
- **Variables de entorno:** acceder solo desde funciones serverless (`api/`) — nunca exponerlas al bundle del cliente
- **TypeScript:** `tsc --noEmit` debe pasar sin errores antes de hacer commit

---

## Configuración de Vercel

```json
{
  "buildCommand": "vite build",
  "outputDirectory": "dist",
  "rewrites": [
    { "source": "/((?!api/).*)", "destination": "/index.html" }
  ]
}
```

El rewrite redirige todas las rutas que no empiecen por `/api/` al `index.html`, necesario para que React Router funcione en producción.

---

## Decisiones técnicas relevantes

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Motion v12 (`motion/react`) en lugar de CSS puro | CSS transitions / GSAP | API declarativa en React, consistente con nebulix-consulting |
| Tailwind v4 (plugin Vite) | Tailwind v3 (PostCSS) | v4 no requiere `tailwind.config.js`, configuración más simple |
| Serverless Functions en lugar de Express dedicado | VPS + Node.js | Sin coste de servidor, despliegue integrado con el front en Vercel |
| [COMPLETAR: decisiones específicas de este proyecto] | [COMPLETAR] | [COMPLETAR] |

---

## Limitaciones y deuda técnica conocida

- [COMPLETAR: Ej. "El panel de administración no tiene paginación en la versión inicial — a implementar en fase 2"]
- [COMPLETAR]
