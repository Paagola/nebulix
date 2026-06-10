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

### Workflow con Relume.io (aprendido en proyecto ALTACOPA)

1. Preparar un prompt que incluya: nombre y descripción del negocio, tono visual, lista de secciones requeridas con su contenido, paleta y tipografía. Ver plantilla en `plantillas/propuesta-cliente.md`.
2. Generar el proyecto en Relume.io y revisar el sitemap propuesto.
3. Seleccionar las secciones que mejor representen la marca — mezclar con referencias externas si ninguna variante encaja al 100%.
4. Si el primer intento no convence, **eliminar y repetir** con el prompt ajustado. Es más rápido rehacer el prompt que editar un resultado malo.
5. Una vez elegidas las secciones, documentar la estructura en `landing_context/02-paginas-y-secciones.md` antes de exportar a código.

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

- Despliegue en el entorno de producción del cliente
- Formación básica al cliente sobre el uso del sistema
- Entrega de documentación técnica y de uso
- Período de soporte post-lanzamiento definido en contrato

---

## Principios transversales

- **Documentación primero**: nada se desarrolla sin estar documentado.
- **Seguridad por diseño**: los requisitos de seguridad se definen en fase 1, no se añaden al final.
- **Código mantenible**: cualquier desarrollador debería poder retomar el proyecto sin necesitar al equipo original.
- **Sin deuda técnica consciente**: no se toman atajos que comprometan la calidad a largo plazo.
