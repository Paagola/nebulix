# Context — Nebulix para IA

> Lee este archivo COMPLETO antes de responder cualquier cosa en este repositorio.
> Es el mapa de todo lo que existe y las reglas que debes seguir siempre.

---

## Qué es este repositorio

Documentación interna de **Nebulix**, una consultoría digital de dos personas (recién graduados en DAM) que ofrece soluciones digitales completas a pequeños negocios locales en España: webs profesionales, automatizaciones, apps móviles y sistemas de gestión.

El repositorio NO contiene código de proyectos. Contiene exclusivamente documentación de la empresa: quiénes somos, qué ofrecemos, cómo trabajamos, plantillas y herramientas internas.

---

## Regla fundamental — documentación obligatoria

**Todo lo nuevo que se cree, decida o descubra DEBE documentarse.**

Antes de crear o modificar cualquier cosa, aplica esta lógica:

1. **¿Existe ya un archivo para este tema?** → Actualízalo, no crees uno nuevo.
2. **¿Es un tema nuevo sin archivo propio?** → Crea un archivo `.md` nuevo en la carpeta más adecuada.
3. **¿Es una categoría completamente nueva?** → Crea una carpeta nueva con su propio archivo o archivos dentro.
4. **¿Afecta a la estructura general?** → Actualiza el árbol en `README.md` y la sección "Pendiente de personalizar" si aplica.

**Nunca dejes información importante solo en el chat.** Si algo se decide, se aprende o se define durante una conversación, debe quedar escrito en el archivo correspondiente antes de terminar.

Ante la duda sobre dónde colocar algo, elige la carpeta cuyo nombre más se acerque al tema. Si ninguna encaja, crea una nueva carpeta con un nombre claro en inglés o español.

---

## Mapa de archivos — cuándo leer qué

### Si la pregunta es sobre la empresa, el equipo o el posicionamiento
→ Leer primero: `empresa/quienes-somos.md`, `empresa/propuesta-de-valor.md`

### Si la pregunta es sobre proyectos realizados o portfolio
→ Leer primero: `empresa/portfolio.md`

### Si la pregunta es sobre un servicio concreto que ofrecemos
→ Leer primero: el archivo de `servicios/` correspondiente
- Webs → `servicios/desarrollo-web.md`
- Apps móviles → `servicios/aplicaciones-moviles.md`
- Gestión / e-commerce / paneles → `servicios/procesos-internos.md`
- Contenido visual con IA (imagen/vídeo para anuncios) → `servicios/contenido-visual-ia.md`

### Si la pregunta es sobre precios, cobro o condiciones económicas
→ Leer primero: `negocio/precios.md`

### Si la pregunta es sobre cómo conseguir o cerrar clientes
→ Leer primero: `negocio/proceso-comercial.md`

### Si la pregunta es sobre leads actuales o prospectos en curso
→ Leer primero: `negocio/leads-activos.md`

### Si hay que preparar una propuesta para un cliente
→ Primer contacto por WhatsApp/email: `plantillas/mensaje-outreach.md`
→ Propuesta formal en PDF: `plantillas/propuesta-cliente.md`
→ Consultar precios en: `negocio/precios.md`

### Si hay que preparar o revisar un contrato
→ Usar como base: `legal/contrato-tipo.md`

### Si se va a iniciar un proyecto nuevo de cliente
→ Leer primero: `plantillas/estructura-proyecto/00-indice.md`
→ Luego los archivos del `01` al `09` en orden
→ Consultar metodología en: `metodologia/proceso-de-proyecto.md`

### Si la pregunta es sobre cómo desarrollamos (metodología, fases, revisiones)
→ Leer primero: `metodologia/proceso-de-proyecto.md`

### Si la pregunta es sobre seguridad, calidad de código o auditorías
→ Leer primero: `metodologia/calidad-y-seguridad.md`

### Si la pregunta es sobre legislación, RGPD, cookies o aspectos legales
→ Leer primero: `metodologia/cumplimiento-legal.md`
→ Para un proyecto concreto: `plantillas/estructura-proyecto/07-legislacion.md`

### Si la pregunta es sobre herramientas, tecnologías o el stack
→ Leer primero: `herramientas/stack-tecnologico.md`
- Animaciones en React → `herramientas/framer-motion.md`
- Diseño UI/UX asistido por IA (skill de Claude Code) → `herramientas/skill-ui-ux-pro-max.md`
- Componentes React de terceros → `herramientas/componentes-21st-dev.md`
- Integración Shopify con Claude Code → `herramientas/shopify-mcp.md`
- Plataforma Higgsfield (modelos, planes) → `herramientas/higgsfield-spec.md`
- Generación de imagen/vídeo IA hiperrealista (dirección de arte, prompts) → `herramientas/directoria-cloud.md` y el paquete completo en `herramientas/directoria-cloud/`
- Flujo práctico de producción (Pinterest → decodificación → generación → producto real → animación) → `herramientas/directoria-cloud-flujo-practico.md`

### Si la pregunta es sobre cómo estructurar carpetas o archivos de código
→ Leer primero: `estandares/README.md`
→ Web (React/Next.js/Astro): `estandares/estructura-web.md`
→ App móvil (Flutter): `estandares/estructura-flutter.md`
→ API / backend (Node.js/Python): `estandares/estructura-backend.md`

### Si la pregunta es sobre nombres de archivos, variables, funciones, commits o rutas de API
→ Leer primero: `estandares/convenciones-nomenclatura.md`

### Si la pregunta es sobre límites de tamaño de archivos, separación lógica/UI, magic numbers, errores o cualquier regla de calidad de código
→ Leer primero: `estandares/mantenibilidad.md`

### Si hay que editar la web corporativa de Nebulix
→ Leer primero: `nebulix-consulting/context.md` (identidad, arquitectura y reglas propias de la web)

### Si no sabes dónde buscar
→ Leer `README.md` para orientarse y luego el archivo más relevante

---

## Estructura completa del repositorio

```
nebulix/
├── README.md                          — Índice general del repositorio
├── context.md                         — Este archivo
├── pendiente.md                       — Tareas y decisiones pendientes por el equipo
│
├── empresa/
│   ├── quienes-somos.md               — Perfil del equipo, filosofía y diferenciadores
│   ├── propuesta-de-valor.md          — Problema que resolvemos, clientes objetivo
│   └── portfolio.md                   — Proyectos reales entregados (Altacopa, Glitch Night)
│
├── servicios/
│   ├── desarrollo-web.md              — Webs, automatizaciones, parallax, chatbots
│   ├── aplicaciones-moviles.md        — Apps Flutter Android + iOS
│   ├── procesos-internos.md          — E-commerce, paneles de admin, gestión de stock
│   └── contenido-visual-ia.md         — Imagen y vídeo IA para anuncios: alcance, tarifas y estimación de ingresos
│
├── negocio/
│   ├── precios.md                     — Tiers, tarifas, estructura de pagos
│   └── proceso-comercial.md           — Embudo comercial completo de lead a kickoff
│
├── herramientas/
│   ├── stack-tecnologico.md           — Todas las herramientas con criterios de elección
│   ├── framer-motion.md               — Animaciones React: instalación, rebrand a Motion, reglas de uso
│   ├── skill-ui-ux-pro-max.md         — Skill de Claude Code para diseño UI/UX (instalado a nivel usuario)
│   ├── componentes-21st-dev.md        — Componentes React de 21st.dev: instalación por CLI y checklist
│   ├── shopify-mcp.md                 — Integración Shopify + MCP: instalación, scopes, casos de uso y seguridad
│   ├── higgsfield-spec.md             — Plataforma Higgsfield: modelos de imagen/vídeo, planes y precios
│   ├── directoria-cloud.md            — DirectorIA Cloud: paquete de prompts para dirección de arte IA hiperrealista
│   ├── directoria-cloud-flujo-practico.md — Flujo práctico de producción de vídeo cinematográfico con IA (curso)
│   └── directoria-cloud/              — Paquete completo: SYSTEM_PROMPT, ONBOARDING, knowledge/, templates/, examples/
│
├── estandares/
│   ├── README.md                      — Principios generales y qué archivo aplica a qué
│   ├── mantenibilidad.md              — Límites de tamaño, separación lógica/UI, errores, magic numbers
│   ├── convenciones-nomenclatura.md   — Nombres de archivos, variables, funciones, commits, BD, rutas API
│   ├── estructura-web.md              — Estructura de carpetas para proyectos web (React, Next.js, Astro)
│   ├── estructura-flutter.md          — Estructura de carpetas para apps Flutter (Clean Architecture)
│   └── estructura-backend.md          — Estructura de carpetas para APIs (Node.js / Python)
│
├── metodologia/
│   ├── proceso-de-proyecto.md         — 5 fases: definición, diseño, desarrollo, testing, entrega
│   ├── calidad-y-seguridad.md         — Estándares de código, seguridad y auditoría multi-agente
│   └── cumplimiento-legal.md          — RGPD, LSSI, cookies, e-commerce, apps móviles
│
├── legal/
│   └── contrato-tipo.md               — Plantilla de contrato con todas las cláusulas
│
├── plantillas/
│   ├── mensaje-outreach.md            — Informe previo + templates WhatsApp/email para primer contacto
│   ├── propuesta-cliente.md           — Propuesta comercial para exportar a PDF
│   └── estructura-proyecto/           — Documentación base para cada proyecto de cliente
        ├── 00-indice.md               — Estado del proyecto y checklists
        ├── 01-objetivo.md             — Objetivo, métricas de éxito, fuera de alcance
        ├── 02-publico-objetivo.md     — Perfil del usuario final y administrador
        ├── 03-funcionalidades.md      — MVP completo y mejoras futuras
        ├── 04-contenido.md            — Inventario de textos, imágenes y accesos
        ├── 05-integraciones.md        — APIs externas, costes y dependencias críticas
        ├── 06-seguridad.md            — Datos sensibles, autenticación, cifrado
        ├── 07-legislacion.md          — Normativas aplicables al proyecto concreto
│       ├── 08-arquitectura-tecnica.md — Stack, modelo de datos, variables de entorno
│       └── 09-checklist-desarrollo.md — Tareas priorizadas y checklist de entrega
│
└── nebulix-consulting/                — Web corporativa de Nebulix (React 19 + Vite + Tailwind 4 + Motion 12)
    └── context.md                     — Reglas, identidad y arquitectura de la web — leer antes de editarla
```

---

## Cómo están escritos los archivos

- Los archivos de la carpeta `plantillas/` son **plantillas**: contienen campos `[COMPLETAR]` y marcas `🔧` que indican decisiones pendientes del equipo. No son documentos finales.
- Los archivos de `empresa/`, `servicios/`, `metodologia/` y `herramientas/` son **documentos de referencia**: contienen información real de Nebulix, aunque algunos detalles (precios, datos legales) estén pendientes de completar.
- Los archivos de `negocio/` y `legal/` son una mezcla: la estructura es definitiva, los valores concretos (`🔧`) están pendientes de decisión.

---

## Reglas de comportamiento al trabajar en este repositorio

### Documentación
- Cualquier decisión tomada en la conversación debe quedar reflejada en el archivo correspondiente antes de terminar.
- Si se crea contenido nuevo (un servicio nuevo, una política nueva, una herramienta nueva), hay que crear su propio archivo o actualizar el existente Y actualizar el árbol en `README.md`.
- Los archivos `.md` siguen siempre esta convención de nombres: `kebab-case` en español.

### Modificaciones
- Antes de modificar un archivo, leerlo completo para no perder contexto ni duplicar información.
- Si un archivo crece demasiado (más de ~150 líneas), evaluar si tiene sentido dividirlo en subapartados o en archivos separados.
- No borrar información existente sin confirmación explícita del equipo.

### Plantillas de proyecto
- La carpeta `plantillas/estructura-proyecto/` es la plantilla master. **Nunca modificar esta plantilla directamente para un proyecto concreto**: siempre copiarla a una nueva ubicación.
- Los proyectos reales de clientes viven en sus propios repositorios, no dentro de este repositorio de empresa.

### Calidad de los documentos
- El tono de todos los documentos es profesional y directo. Sin relleno ni frases genéricas.
- Las tablas son preferibles a las listas cuando hay más de dos columnas de información relacionada.
- Los campos `[COMPLETAR]` son marcas de trabajo pendiente, no errores. Mantenerlos hasta que el equipo decida el valor real.

---

## Información de contexto del equipo

- **Perfil**: dos desarrolladores con formación en DAM (Desarrollo de Aplicaciones Multiplataforma), primer año terminado.
- **Herramienta principal de desarrollo**: Claude Code con skills activos (n8n MCP, code-review, etc.).
- **Automatizaciones**: n8n con integración MCP, que permite crear y gestionar flujos de trabajo complejos.
- **Stack preferido**: Flutter para móvil, tecnologías web estándar para webs, n8n para automatizaciones.
- **Estado actual**: sin clientes. En fase de preparación comercial y construcción de metodología.
- **Objetivo inmediato**: conseguir el primer cliente y ejecutar el primer proyecto con la metodología documentada.
