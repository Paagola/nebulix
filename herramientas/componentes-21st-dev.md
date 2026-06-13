# 21st.dev — Catálogo de Componentes React de la Comunidad

> Registro de componentes UI hechos por la comunidad, listos para copiar o instalar por CLI.
> Catálogo: [21st.dev/community/components](https://21st.dev/community/components)

---

## Qué es y para qué sirve

21st.dev es una plataforma comunitaria de componentes **React + Tailwind CSS** construidos al
estilo shadcn/ui: el código del componente se copia a tu proyecto (no es una dependencia de
`node_modules`), por lo que es 100% editable y sin riesgo de abandono de la librería.

**Qué ofrece el catálogo:**

| Categoría | Ejemplos |
|---|---|
| Bloques de marketing | Heros (73), features (36), textos animados (58), botones (130) |
| Componentes UI | Formularios, tablas, modales, selectores, sliders (45) |
| Filtros | Destacados, nuevos, populares, shaders, búsqueda libre |

Navegar y usar los componentes del catálogo es gratuito (el producto de pago de la plataforma
es su agente de IA "Magic", que no necesitamos — ya tenemos Claude Code).

---

## Requisitos previos

Los componentes asumen un proyecto con **React + Tailwind CSS**, idealmente inicializado con
shadcn/ui:

```bash
npx shadcn@latest init
```

La mayoría de componentes animados dependen además de `framer-motion` —
ver [framer-motion.md](framer-motion.md):

```bash
npm i framer-motion
```

En proyectos Astro: el componente se instala como isla React
(`client:visible`). Versiones confirmadas: `astro@4` + `@astrojs/react@3` + `react@18` + `tailwindcss@3`.

---

## Cómo instalar un componente

Cada componente del catálogo ofrece dos vías (visibles en su página):

**1. Por CLI (recomendada)** — cada componente publica una URL de registro compatible con el
CLI de shadcn, que copia el código y sus dependencias al proyecto:

```bash
npx shadcn@latest add "https://21st.dev/r/<autor>/<componente>"
```

**2. Copy-paste manual** — copiar el código desde la web a `components/ui/` y instalar a mano
las dependencias que indique (normalmente `framer-motion`, `clsx`, `tailwind-merge`).

---

## Checklist Nebulix antes de integrar un componente

Aplica la misma regla que con Aceternity y componentry.fun
(ver `metodologia/proceso-de-proyecto.md`, fase 3): **leer el código fuente antes de instalar**.

- [ ] ¿Ocupa todo el viewport (`position: fixed; inset: 0`)? → no es embebible como sección
- [ ] ¿Crea spacers gigantes o hace scroll hijacking? → solo sirve como página completa
- [ ] ¿Sus dependencias son compatibles con nuestro stack (React 18, Tailwind 3)?
- [ ] ¿El código copiado cumple nuestros estándares? (`estandares/mantenibilidad.md`:
      límites de líneas, sin magic numbers, sin código muerto)
- [ ] Tras instalarlo, adaptarlo a la paleta y tipografía del proyecto — nunca dejar los
      colores de demostración

Los componentes copiados se tratan como código propio: cuentan para la auditoría de calidad
y deben pasar la revisión por bloques igual que el resto.

---

## Posición frente a las otras fuentes de componentes

| Fuente | Tipo | Cuándo elegirla |
|---|---|---|
| **21st.dev** | React + Tailwind (estilo shadcn) | Primera opción: catálogo más amplio, instalación por CLI |
| ui.aceternity.com | React + Tailwind | Efectos de hover, carruseles estilo Apple |
| componentry.fun | React + Framer Motion | Tipografía de partículas, scroll velocity |
| land-book.com | Solo referencias visuales | Inspiración estética, no código |
