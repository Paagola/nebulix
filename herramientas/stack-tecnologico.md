# Stack Tecnológico y Herramientas

## Stack web

| Tecnología | Uso | Cuándo |
|---|---|---|
| **Astro** | Generador de sitios estáticos | Webs corporativas, landings, webs con pocas páginas. Output HTML estático, sin JS en cliente salvo interacciones explícitas. |
| **Next.js** | Framework React con SSR/SSG | Webs con autenticación, paneles de admin, contenido dinámico o rutas protegidas |
| **React** | Librería de componentes | Dentro de proyectos Next.js o cuando se necesita estado complejo en cliente |
| **Framer Motion / Motion** | Animaciones declarativas en React | Islas React animadas en Astro, microinteracciones, scroll effects. Ver [`framer-motion.md`](framer-motion.md) |
| **21st.dev** | Catálogo de componentes React + Tailwind | Heros, formularios, textos animados listos para instalar por CLI. Ver [`componentes-21st-dev.md`](componentes-21st-dev.md) |

**Por qué Astro para landings:**
Astro genera HTML 100% estático en build time. El navegador recibe HTML completo — sin esperar JS para ver contenido. Cada sección es un componente `.astro` con sus estilos scoped. Despliega en cualquier hosting estático (Netlify, Vercel, IONOS). Es la elección por defecto para cualquier web informativa o landing page.

**Astro + React (para landings con interactividad avanzada):**
Cuando una landing necesita componentes con estado compartido en cliente (grids interactivos, animaciones físicas), se añade React como isla dentro del proyecto Astro. El resto de la página sigue siendo HTML estático. Ver `estandares/integracion-react-en-astro.md` para la guía completa de instalación.

Versiones compatibles confirmadas (proyecto ALTACOPA, 2026):
- `astro@4` + `@astrojs/react@3` + `react@18` ← esta combinación funciona
- `@astrojs/react@5` requiere Astro 5 — no mezclar
- `tailwindcss@3` + `@astrojs/tailwind` ← Tailwind v4 rompe el PostCSS plugin

---

## Herramientas de diseño y contenido visual

| Herramienta | Uso | Observaciones |
|---|---|---|
| **Relume.io** | Esquema de contenidos y estructura visual de la web | Punto de partida del diseño: define secciones, jerarquía y copy |
| **ChatGPT (DALL·E)** | Generación de imágenes de alta calidad | Imágenes personalizadas para cada proyecto sin costes de stock |
| **Creatify** | Creación de vídeos e imágenes para la web | Herramienta de pago; se usa cuando el cliente requiere material audiovisual |
| **Flow** | Vídeos para banners y transiciones parallax | Versión gratuita con calidad limitada; se evalúa caso a caso |
| **ezgif.com** | Conversión de vídeo a frames para efectos parallax | Utilidad de postprocesado de assets visuales |

## Herramientas de desarrollo

| Herramienta | Uso |
|---|---|
| **Claude Code** | Asistente de programación principal; revisión de código, generación, refactoring y auditoría |
| **Skill UI/UX Pro Max** | Inteligencia de diseño para Claude Code: estilos, paletas, tipografía y directrices UX. Instalado a nivel usuario. Ver [`skill-ui-ux-pro-max.md`](skill-ui-ux-pro-max.md) |
| **n8n** | Motor de automatizaciones: conecta servicios, dispara flujos y procesa datos sin código |
| **Flutter** | Desarrollo de aplicaciones móviles multiplataforma (Android + iOS) |
| **Git** | Control de versiones en todos los proyectos |

## Integraciones habituales

- **Google Calendar API** — reservas y gestión de citas
- **WhatsApp Business API** — notificaciones y atención automatizada
- **Stripe / PayPal** — pasarela de pagos en e-commerce
- **Google Maps API** — localización de negocios y rutas
- **SMTP / Resend** — envío de emails transaccionales (Resend es gratuito hasta 3.000/mes)
- **reCAPTCHA** — protección de formularios contra bots
- **Formspree** — formularios de contacto sin backend propio, gratuito hasta 50 envíos/mes
- **Vercel** — hosting estático gratuito para proyectos Astro/Next.js; detecta el framework automáticamente

## Flujo de trabajo con IA

El uso de IA no es un atajo: es parte de nuestra metodología de calidad. Claude Code revisa cada bloque de código generado para garantizar que sea:

- **Funcional**: probado y sin comportamientos inesperados
- **Seguro**: sin vulnerabilidades conocidas (XSS, inyección SQL, etc.)
- **Eficiente**: sin consumos innecesarios de memoria o CPU
- **Mantenible**: código limpio, legible y bien estructurado

El uso de n8n con MCP (Model Context Protocol) nos permite crear automatizaciones complejas de forma fiable y auditable.

## Criterios de selección tecnológica

Para cada proyecto, la elección de tecnologías sigue estos criterios:

1. **Adecuación al caso de uso**: no usamos tecnología compleja donde no es necesaria
2. **Mantenibilidad a largo plazo**: el cliente debe poder recibir soporte fácilmente
3. **Seguridad**: priorizamos tecnologías con buen historial de seguridad y soporte activo
4. **Coste de infraestructura**: minimizamos los costes recurrentes para el cliente
