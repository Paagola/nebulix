# Stack Tecnológico y Herramientas

## Stack web

| Tecnología | Uso | Cuándo |
|---|---|---|
| **Astro** | Generador de sitios estáticos | Webs corporativas, landings, webs con pocas páginas. Output HTML estático, sin JS en cliente salvo interacciones explícitas. |
| **Next.js** | Framework React con SSR/SSG | Webs con autenticación, paneles de admin, contenido dinámico o rutas protegidas |
| **React** | Librería de componentes | Dentro de proyectos Next.js o cuando se necesita estado complejo en cliente |

**Por qué Astro para landings:**
Astro genera HTML 100% estático en build time. El navegador recibe HTML completo — sin esperar JS para ver contenido. Cada sección es un componente `.astro` con sus estilos scoped. Despliega en cualquier hosting estático (Netlify, Vercel, IONOS). Es la elección por defecto para cualquier web informativa o landing page.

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
| **n8n** | Motor de automatizaciones: conecta servicios, dispara flujos y procesa datos sin código |
| **Flutter** | Desarrollo de aplicaciones móviles multiplataforma (Android + iOS) |
| **Git** | Control de versiones en todos los proyectos |

## Integraciones habituales

- **Google Calendar API** — reservas y gestión de citas
- **WhatsApp Business API** — notificaciones y atención automatizada
- **Stripe / PayPal** — pasarela de pagos en e-commerce
- **Google Maps API** — localización de negocios y rutas
- **SMTP / Resend** — envío de emails transaccionales
- **reCAPTCHA** — protección de formularios contra bots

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
