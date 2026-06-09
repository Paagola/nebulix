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
│   └── propuesta-de-valor.md          — Problema que resolvemos, para quién y por qué
│
├── servicios/
│   ├── desarrollo-web.md              — Webs profesionales con automatizaciones
│   ├── aplicaciones-moviles.md        — Apps Flutter iOS/Android
│   └── procesos-internos.md          — E-commerce, gestión de stock, paneles de admin
│
├── negocio/
│   ├── precios.md                     — Modelo de precios y estructura de cobro
│   └── proceso-comercial.md           — De lead a cliente firmado, paso a paso
│
├── herramientas/
│   └── stack-tecnologico.md           — Herramientas y tecnologías que usamos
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
└── plantillas/
    ├── propuesta-cliente.md           — Plantilla de propuesta comercial para clientes
    └── estructura-proyecto/           — Plantilla de documentación por proyecto
        ├── 00-indice.md               — Índice y checklists del proyecto
        ├── 01-objetivo.md             — Objetivo, métricas de éxito y alcance
        ├── 02-publico-objetivo.md     — Perfil del usuario final y del administrador
        ├── 03-funcionalidades.md      — Listado completo de funcionalidades (MVP + futuro)
        ├── 04-contenido.md            — Inventario de textos, imágenes y recursos
        ├── 05-integraciones.md        — Servicios externos, APIs y costes
        ├── 06-seguridad.md            — Requisitos de seguridad y datos sensibles
        ├── 07-legislacion.md          — Normativas aplicables al proyecto concreto
        ├── 08-arquitectura-tecnica.md — Stack, estructura y decisiones técnicas
        └── 09-checklist-desarrollo.md — Lista de tareas priorizada + checklist de entrega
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

## Pendiente de personalizar

> Estos archivos son plantillas funcionales pero contienen decisiones que el equipo debe tomar.
> Busca los campos marcados con `[COMPLETAR]` o `🔧` en cada archivo.

### Prioridad alta — antes de hablar con el primer cliente

| Archivo | Qué falta por decidir |
|---|---|
| [negocio/precios.md](negocio/precios.md) | Rangos de precio por tier, estructura de pagos (%), forma de pago aceptada, días de garantía |
| [negocio/proceso-comercial.md](negocio/proceso-comercial.md) | Canales de captación activos, plazo de entrega de propuestas, cadencia de actualizaciones al cliente |
| [legal/contrato-tipo.md](legal/contrato-tipo.md) | Datos legales del equipo (nombre, NIF, domicilio), plazos de pago, número de revisiones incluidas, ciudad de jurisdicción |

### Prioridad media — antes del primer proyecto

| Archivo | Qué falta por decidir |
|---|---|
| [plantillas/propuesta-cliente.md](plantillas/propuesta-cliente.md) | Datos de contacto de Nebulix, web corporativa (si la hay) |
| [empresa/quienes-somos.md](empresa/quienes-somos.md) | Nombre del segundo integrante, datos de contacto completos |
| [negocio/proceso-comercial.md](negocio/proceso-comercial.md) | Objeciones frecuentes y respuestas (se irán descubriendo con los primeros clientes) |
| [estandares/mantenibilidad.md](estandares/mantenibilidad.md) | Ajustar los límites de líneas si el equipo decide valores distintos |
| [estandares/estructura-web.md](estandares/estructura-web.md) | Confirmar el framework web principal (React, Next.js, Astro...) |

### Crecimiento continuo — completar con la experiencia

| Archivo | Cuándo completarlo |
|---|---|
| [negocio/proceso-comercial.md](negocio/proceso-comercial.md) — métricas | Cuando tengáis datos reales de conversión |
| [negocio/precios.md](negocio/precios.md) — tarifa de mantenimiento | Cuando tengáis el primer cliente post-entrega |
| [negocio/proceso-comercial.md](negocio/proceso-comercial.md) — objeciones | Después de cada reunión de ventas fallida |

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
