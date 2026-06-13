# Framer Motion (Motion) — Animaciones en React

> Librería de animaciones declarativas para React. Es la herramienta por defecto de Nebulix
> para animar componentes React (islas en Astro o proyectos Next.js).

---

## Qué es y para qué sirve

Framer Motion permite animar componentes React de forma declarativa: en lugar de escribir
keyframes CSS o manipular el DOM, se describen los estados (`initial`, `animate`, `exit`)
como props y la librería calcula la transición. Cubre:

| Capacidad | Uso típico en nuestros proyectos |
|---|---|
| Animaciones de entrada/salida | Aparición de secciones, modales, menús móviles |
| Animaciones al hacer scroll (`whileInView`) | Revelar contenido al entrar en viewport |
| Gestos (`whileHover`, `whileTap`, `drag`) | Cards interactivas, botones, carruseles arrastrables |
| Scroll-linked (`useScroll`, `useTransform`) | Parallax, barras de progreso, efectos de velocidad |
| Layout animations (`layout`) | Reordenar grids y listas con transición automática |
| Animaciones físicas (spring) | Movimiento natural sin definir duraciones manualmente |

Muchos componentes de [componentes-21st-dev.md](componentes-21st-dev.md), ui.aceternity.com
y componentry.fun dependen de esta librería — instalar antes de añadir esos componentes.

---

## Nota importante: rebrand a "Motion"

A finales de 2024 la librería se independizó de Framer y pasó a llamarse **Motion**.
Hoy existen dos paquetes en npm, ambos mantenidos y con la misma API:

| Paquete | Import | Cuándo usarlo |
|---|---|---|
| `motion` (actual) | `import { motion } from "motion/react"` | Proyectos nuevos — es el recomendado oficialmente |
| `framer-motion` (legacy) | `import { motion } from "framer-motion"` | Proyectos existentes o componentes de terceros que aún importan de `framer-motion` |

**Regla práctica**: si el componente de terceros que vamos a integrar (21st.dev, Aceternity)
importa de `framer-motion`, instalar `framer-motion` para no tener que editar sus imports.
Para código propio nuevo, usar `motion`.

---

## Instalación

```bash
# Componentes de terceros (21st.dev, Aceternity) — la mayoría aún usa este paquete
npm i framer-motion

# Código propio en proyectos nuevos (paquete oficial actual)
npm i motion
```

**Requisito**: React. En proyectos Astro solo funciona dentro de islas React
(`client:load` / `client:visible`) — ver `estandares/integracion-react-en-astro.md`.
Versiones compatibles confirmadas con nuestro stack: `astro@4` + `@astrojs/react@3` + `react@18`.

---

## Uso básico

```jsx
import { motion } from "framer-motion"

// Aparición al entrar en viewport (el patrón más usado en landings)
<motion.section
  initial={{ opacity: 0, y: 40 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, amount: 0.3 }}
  transition={{ duration: 0.5, ease: "easeOut" }}
>
  ...
</motion.section>

// Interacción en botones y cards
<motion.button whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.95 }}>
  Reservar
</motion.button>
```

---

## Reglas de Nebulix al animar

- **Duraciones entre 150 y 300 ms** para microinteracciones; máximo ~600 ms para entradas de sección.
- **Respetar `prefers-reduced-motion`**: usar `useReducedMotion()` para desactivar animaciones decorativas.
- **Animar solo `transform` y `opacity`** (rendimiento) — nunca `width`/`height` directamente.
- La animación debe **comunicar algo** (jerarquía, continuidad, feedback), no ser puro adorno.
- En Astro, cargar las islas animadas con `client:visible` para no penalizar el tiempo de carga inicial.
- Las animaciones de scroll se implementan **al final del desarrollo**, con el contenido ya fijo
  (ver `metodologia/proceso-de-proyecto.md`, fase 3).

---

## Recursos

- Documentación oficial: [motion.dev/docs/react](https://motion.dev/docs/react)
- Paquete npm legacy: [npmjs.com/package/framer-motion](https://www.npmjs.com/package/framer-motion)
- Repositorio: [github.com/motiondivision/motion](https://github.com/motiondivision/motion)
