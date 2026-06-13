# Proceso de Desarrollo de Proyectos

## Visión general

Antes de escribir una sola línea de código, cada proyecto pasa por una fase de definición exhaustiva. Este enfoque evita retrabajos costosos, garantiza que el producto final cumple las expectativas del cliente y permite que el desarrollo asistido por IA produzca código de calidad real.

---

## Fase 1 — Análisis y definición (previo al desarrollo)

**Objetivo**: entender completamente el negocio, sus necesidades y el resultado esperado.

### Actividades
- Reunión inicial con el cliente para entender el negocio y sus procesos actuales
- Identificación de los objetivos principales del proyecto (qué debe lograr, para quién)
- Análisis de la competencia y referentes visuales del sector
- Definición del público objetivo y mensajes clave

### Entregables de esta fase

**Documentación de proyecto** (carpeta `landing_context/` para webs, o carpeta `docs/` para apps):
- `01-marca-y-contenido.md` — identidad de marca, copy exacto de cada sección, activos gráficos
- `02-paginas-y-secciones.md` — estructura de páginas, orden de secciones, anclajes de nav
- `03-logica-tecnica.md` — comportamiento JS, integraciones, breakpoints, SEO
- `04-diseno-visual.md` — sistema de diseño: paleta, tipografía, componentes, animaciones
- `05-integraciones.md` — servicios externos, iframes, APIs, URLs de redirección
- `06-mejoras-pendientes.md` — pendientes técnicos y decisiones de diseño abiertas

**Archivos raíz del proyecto:**
- `context.md` — reglas de calidad, estructura de archivos y checklist adaptados al stack concreto del proyecto. Deriva de los estándares de empresa pero los aplica al lenguaje y arquitectura reales.
- `pendiente.md` — todos los datos reales que el cliente aún no ha entregado (URLs, iframes, imágenes definitivas). Permite que la IA use placeholders marcados con `[INVENTADO]` y sustituirlos cuando lleguen.
- `estilo.md` — guía visual completa: principios inamovibles, paleta, tipografía, descripción visual sección a sección, prompts de generación de imágenes con IA y prompt de vídeo para el banner.

> **Nunca se empieza a escribir código sin estos archivos completos.**
> La IA necesita toda esta información para generar código correcto de una sola pasada.

---

## Fase 2 — Diseño y arquitectura

**Objetivo**: definir cómo se va a construir antes de construirlo.

### Actividades
- Esquema de contenidos con **Relume.io**: generar sitemap y wireframes con un prompt detallado de la marca, las secciones y el tono visual. Seleccionar las secciones que encajan y complementar con referencias de otras webs.
- Wireframes o bocetos de las pantallas principales
- Definición de la arquitectura técnica (tecnologías, base de datos, APIs)
- Checklist técnico priorizado: lista ordenada de todo lo que hay que implementar

### Workflow con Relume.io (validado en proyecto ALTACOPA)

1. Pedir a Claude Code que, con todo el contexto del `landing_context/`, genere un prompt optimizado para Relume.io.
2. Crear el proyecto en Relume.io (solo existe un proyecto activo — borrar el anterior si es necesario).
3. Revisar el **sitemap** propuesto: es recomendable copiar el esquema completo y distribuirlo en los archivos `.md` del `landing_context/` antes de continuar.
4. En la vista de **secciones**: ordenar, eliminar y editar hasta que el flujo represente la marca. Mezclar con referencias externas donde ninguna variante encaja al 100%.
5. En **wireframe**: revisar el esqueleto visual y ajustar proporciones si hace falta.
6. En **style guide**: definir fuente tipográfica y paleta. Basarse en el logo y en lo que representa la marca, no en lo que propone Relume por defecto.
7. Si el primer intento no convence, **eliminar y repetir** con el prompt ajustado. Es más rápido rehacer el prompt que editar un resultado malo.
8. Documentar la estructura final en `landing_context/02-paginas-y-secciones.md` antes de exportar a código.

### Referencia visual inicial (paso previo al desarrollo)

Antes de que la IA genere el código, es muy útil tener una imagen de referencia estética. El flujo recomendado:

1. Buscar en **[land-book.com](https://land-book.com)** una plantilla cuya estética se acerque a lo que se quiere.
2. Pedir a Claude Code / ChatGPT que genere una imagen de la web del cliente **con la información real del negocio y la estética de esa plantilla como referencia visual**.
3. Usar esa imagen como referencia para todo el desarrollo — se la pasas a la IA para que el código imite ese estilo.

Esto evita el problema habitual de que la IA genere una "base web genérica" que luego hay que retocar sección por sección.

---

## Fase 3 — Desarrollo iterativo

**Objetivo**: construir el proyecto objetivo por objetivo, con revisión continua.

### Principios
- Se trabaja un objetivo a la vez según el checklist priorizado
- Cada bloque de código generado es revisado en profundidad por la IA antes de continuar
- La revisión valida: funcionalidad, seguridad, rendimiento y legibilidad
- No se avanza al siguiente objetivo hasta que el anterior está completamente verificado

### Criterios de calidad por bloque
- El código hace exactamente lo que debe (sin comportamientos colaterales)
- No introduce vulnerabilidades de seguridad
- El consumo de recursos es razonable (sin fugas de memoria ni consultas ineficientes)
- El código es legible y mantenible por un tercero

### Orden de desarrollo recomendado para una landing (validado en ALTACOPA)

1. **Base del proyecto** — estructura de carpetas, variables CSS, layout, tipografías, reset
2. **Nav + Hero** — es lo primero que se ve; valida que la estética y el stack funcionan
3. **Secciones de contenido** — de arriba a abajo según el orden final
4. **Componentes interactivos** (modales, carruseles, componentes React) — al final, cuando el layout ya está estable
5. **Animaciones de scroll** — siempre como último paso, una vez que el contenido está fijo
6. **Responsive** — revisar en móvil cada sección al terminarla, no al final de todo

### Recursos de componentes externos de referencia

Antes de implementar un componente de terceros, leer su código fuente para entender si:
- Ocupa todo el viewport (`position: fixed; inset: 0`) → no embebible como sección
- Crea un spacer gigante (`height: 50000px`) → solo funciona como wrapper de página
- Tiene dependencias de librería incompatibles con el stack actual

**Fuentes de componentes de calidad:**
| Fuente | Tipo | Notas |
|---|---|---|
| [21st.dev](https://21st.dev/community/components) | React + Tailwind (estilo shadcn) | Primera opción: catálogo amplio, instalación por CLI — ver `herramientas/componentes-21st-dev.md` |
| [ui.aceternity.com](https://ui.aceternity.com) | React + Tailwind | FocusCards, carruseles estilo Apple, efectos de hover |
| [componentry.fun](https://www.componentry.fun) | React + Framer Motion | Scroll-based velocity, tipografía de partículas, geometric hero |
| [land-book.com](https://land-book.com) | Referencias visuales | Plantillas reales para extraer referencias de estética |

**Nota sobre componentry.fun (aprendido en ALTACOPA):**
- `scroll-based-velocity` → scroll horizontal reactivo, instalable como sección ✅
- `cursor-driven-particle-typography` → texto con partículas interactivas ✅
- `hero-geometric` → fondo animado geométrico, usable como sección ✅
- `collection-surfer` → scroll hijacking de página completa, NO embebible ❌

### Producción de assets visuales por sección

Cada sección que necesita imagen o vídeo propio debe tenerlo definido antes de desarrollarla. No desarrollar con placeholders grises — usar el prompt de IA para tener algo visual desde el primer momento.

**Tipo de imagen según sección y técnica:**

| Uso | Formato | Técnica | Notas |
|---|---|---|---|
| Hero de fondo (vídeo) | MP4 | Flow, Creatify | Que el vídeo acabe en un frame estático coherente con el diseño |
| Imagen superpuesta sobre otra sección | PNG sin fondo | Midjourney / DALL·E + remove.bg | Sujeto sin fondo para que flote sobre la sección |
| Imagen de sección en contenedor | JPG / WebP | DALL·E | Prompt en inglés, estilo editorial, fondo acorde a la paleta |
| PNG sobre fondo blanco (forma libre) | PNG (fondo blanco, no alpha) | DALL·E | Usar `mix-blend-mode: multiply` en CSS — el blanco desaparece |
| Fondo de sección con parallax | JPG ancho (≥1920px) | DALL·E | Sobredimensionar con `inset: -15% 0` para que el parallax no muestre bordes |
| Cards de artistas / personas | JPG 3:4 | DALL·E | Fondo oscuro dramático, iluminación de estudio, sin fondo neutro liso |

**Para imágenes de forma orgánica (sin fondo rectangular):**
1. Generar imagen sobre fondo blanco puro con DALL·E
2. El sujeto debe ser un objeto con silueta interesante (no personas, no paisajes)
3. En CSS: `mix-blend-mode: multiply` + eliminar el contenedor (`border-radius`, `aspect-ratio`, `overflow: hidden`)
4. El blanco del fondo se funde con el fondo blanco de la sección → la forma orgánica flota libremente

**Para vídeo hero:**
- Usar **Flow** para generar el vídeo base
- Configurar que arranque en un punto avanzado del vídeo (`video.currentTime = video.duration * 0.20`)
- Reproducir a doble velocidad para mayor impacto (`video.playbackRate = 2`)
- El último frame del vídeo debe ser visualmente coherente con el Hero estático

---

## Fase 4 — Testing y auditoría final

**Objetivo**: garantizar que el producto es sólido antes de la entrega.

### Testing funcional
- Prueba de todos los flujos definidos en la fase 1
- Prueba de casos límite y escenarios poco probables
- Prueba en distintos dispositivos y navegadores (si aplica)
- Prueba de carga básica para detectar cuellos de botella

### Auditoría multi-agente
Se despliegan agentes especializados que revisan en paralelo:
- **Seguridad**: vulnerabilidades, exposición de datos, autenticación
- **Rendimiento**: tiempos de carga, optimización de assets, consultas a base de datos
- **Accesibilidad**: cumplimiento básico de WCAG
- **Código**: calidad, deuda técnica, cobertura de errores

---

## Fase 5 — Entrega y soporte

### Deploy en Vercel (proyectos Astro / Next.js)

Vercel es el hosting estático por defecto para proyectos Astro. Proceso:

1. Subir la carpeta del proyecto Astro (la que contiene `package.json` y `astro.config.mjs`) como repositorio a GitHub
2. El `.gitignore` debe excluir `node_modules/` y `dist/` — verificarlo antes de hacer push
3. Conectar el repositorio en vercel.com → **Add New Project** → importar desde GitHub
4. Vercel detecta Astro automáticamente: Build Command `npm run build`, Output Directory `dist`
5. Asegurarse de que `public/img/` está en el repositorio con todas las imágenes del proyecto
6. Configurar el dominio personalizado en Vercel una vez desplegado
7. Añadir cabeceras de seguridad HTTP en `vercel.json` (ver `context.md` del proyecto)

**No se necesita `index.html`** — Vercel ejecuta el build de Astro y sirve la carpeta `dist/` generada.  
**Coste del hosting:** plan gratuito de Vercel es suficiente para la mayoría de proyectos de clientes (0 €/mes).

### Entregables al cliente

- URL del sitio desplegado y funcionando
- Acceso al repositorio de GitHub (si procede)
- `pendiente.md` actualizado con los datos aún por confirmar
- Documento `RETROSPECTIVA.md` interno (no para el cliente)
- Formación básica: cómo actualizar imágenes y textos simples
- Período de soporte post-lanzamiento definido en contrato

---

## Principios transversales

- **Documentación primero**: nada se desarrolla sin estar documentado.
- **Seguridad por diseño**: los requisitos de seguridad se definen en fase 1, no se añaden al final.
- **Código mantenible**: cualquier desarrollador debería poder retomar el proyecto sin necesitar al equipo original.
- **Sin deuda técnica consciente**: no se toman atajos que comprometan la calidad a largo plazo.
