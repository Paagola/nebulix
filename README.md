# Nebulix — Consultoría Digital para Pequeños Negocios

> Transformamos negocios locales en presencias digitales sólidas, funcionales y rentables.

> **IA**: antes de responder cualquier cosa en este repositorio, lee [`context.md`](context.md) completo.

---

## ¿Qué es Nebulix?

Nebulix es una consultoría digital especializada en pequeños negocios y locales. No nos limitamos a "hacer una web": analizamos las necesidades reales del cliente y ofrecemos soluciones completas que automatizan procesos, mejoran la presencia digital y ahorran tiempo al negocio.

---

## Estructura de este repositorio

```
nebulix/
├── empresa/
│   ├── quienes-somos.md               — Perfil del equipo y diferenciadores
│   ├── propuesta-de-valor.md          — Problema que resolvemos, para quién y por qué
│   └── portfolio.md                   — Proyectos reales entregados (Altacopa, Glitch Night)
│
├── servicios/
│   ├── desarrollo-web.md              — Webs profesionales con automatizaciones
│   ├── aplicaciones-moviles.md        — Apps Flutter iOS/Android
│   ├── procesos-internos.md          — E-commerce, gestión de stock, paneles de admin
│   └── contenido-visual-ia.md         — Imagen y vídeo IA para anuncios: alcance, tarifas y estimación de ingresos
│
├── negocio/
│   ├── precios.md                     — Modelo de precios y estructura de cobro
│   ├── proceso-comercial.md           — De lead a cliente firmado, paso a paso
│   └── leads-activos.md               — Prospectos en curso: ficha, propuesta y estado por negocio
│
├── herramientas/
│   ├── stack-tecnologico.md           — Herramientas y tecnologías que usamos
│   ├── framer-motion.md               — Librería de animaciones React (instalación y reglas de uso)
│   ├── skill-ui-ux-pro-max.md         — Skill de Claude Code con inteligencia de diseño UI/UX
│   ├── componentes-21st-dev.md        — Catálogo de componentes React de la comunidad (21st.dev)
│   ├── shopify-mcp.md                 — Integración Shopify + MCP: instalación, scopes, casos de uso y seguridad
│   ├── blender-mcp.md                 — Blender + Claude Code vía MCP: instalación, efectos 3D, render para RRSS
│   ├── higgsfield-spec.md             — Plataforma Higgsfield: modelos de imagen/vídeo, planes y precios
│   ├── directoria-cloud.md            — DirectorIA Cloud: paquete de prompts para dirección de arte IA hiperrealista (ver directoria-cloud/)
│   └── directoria-cloud-flujo-practico.md — Flujo práctico de creación de vídeo cinematográfico con IA (curso): Pinterest → decodificación → generación → producto real → animación
│
├── estandares/
│   ├── README.md                      — Principios generales y qué archivo aplica a qué
│   ├── mantenibilidad.md              — Límites de tamaño, separación lógica/UI, magic numbers, errores
│   ├── convenciones-nomenclatura.md   — Nombres de archivos, variables, funciones, commits, BD, rutas API
│   ├── estructura-web.md              — Carpetas para proyectos web (React, Next.js, Astro)
│   ├── estructura-flutter.md          — Carpetas para apps Flutter (Clean Architecture)
│   └── estructura-backend.md          — Carpetas para APIs REST (Node.js / Python)
│
├── metodologia/
│   ├── proceso-de-proyecto.md         — Las 5 fases del ciclo de vida de un proyecto
│   ├── calidad-y-seguridad.md         — Estándares de código, seguridad y auditoría
│   └── cumplimiento-legal.md          — Normativas aplicables por tipo de proyecto
│
├── legal/
│   └── contrato-tipo.md               — Plantilla de contrato de servicios
│
├── plantillas/
│   ├── mensaje-outreach.md            — Informe previo + templates WhatsApp/email para primer contacto
│   ├── propuesta-cliente.md           — Plantilla de propuesta comercial para clientes (PDF)
│   └── estructura-proyecto/           — Plantilla de documentación por proyecto
        ├── 00-indice.md               — Índice y checklists del proyecto
        ├── 01-objetivo.md             — Objetivo, métricas de éxito y alcance
        ├── 02-publico-objetivo.md     — Perfil del usuario final y del administrador
        ├── 03-funcionalidades.md      — Listado completo de funcionalidades (MVP + futuro)
        ├── 04-contenido.md            — Inventario de textos, imágenes y recursos
        ├── 05-integraciones.md        — Servicios externos, APIs y costes
        ├── 06-seguridad.md            — Requisitos de seguridad y datos sensibles
        ├── 07-legislacion.md          — Normativas aplicables al proyecto concreto
│       ├── 08-arquitectura-tecnica.md — Stack, estructura y decisiones técnicas
│       └── 09-checklist-desarrollo.md — Lista de tareas priorizada + checklist de entrega
│
└── nebulix-consulting/                — Web corporativa de Nebulix (ver su context.md antes de editar)
```

---

## Servicios principales

| Servicio | Descripción breve |
|---|---|
| Webs profesionales | Landing pages, webs corporativas, e-commerce con panel de gestión |
| Automatizaciones | Reservas, chatbots IA, integraciones con Google Calendar y más |
| Apps móviles | Aplicaciones Flutter multiplataforma (Android + iOS) |
| Gestión interna | Paneles de administración, control de stock, catálogos digitales |

---

## Tareas pendientes

Ver [`pendiente.md`](pendiente.md) para el listado completo de decisiones y archivos que faltan por completar antes de operar.

---

## Cómo usar las plantillas de proyecto

Para cada nuevo proyecto de cliente:

1. Copiar la carpeta `plantillas/estructura-proyecto/` a la raíz del repositorio del proyecto
2. Renombrarla: `docs/` o `definicion/`
3. Rellenar los archivos **en orden**, del `00` al `09`
4. No empezar a desarrollar hasta tener del `01` al `08` completados y revisados
5. Usar `09-checklist-desarrollo.md` como guía durante todo el desarrollo

Para cada nueva propuesta comercial:

1. Duplicar `plantillas/propuesta-cliente.md`
2. Renombrar: `propuesta-[cliente]-[YYYYMM].md`
3. Rellenar todos los campos `[COMPLETAR]`
4. Exportar a PDF antes de enviar al cliente
