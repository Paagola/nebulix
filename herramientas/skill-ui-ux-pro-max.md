# Skill UI/UX Pro Max — Inteligencia de Diseño para Claude Code

> Conjunto de skills de Claude Code que aporta criterio profesional de diseño UI/UX.
> **Estado: instalado a nivel de usuario** (`~/.claude/skills/`) — disponible en todos los proyectos.

---

## Qué es y para qué sirve

[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (NextLevelBuilder, MIT,
v2.5.0) es una base de conocimiento de diseño que Claude Code consulta automáticamente al
trabajar en interfaces. Resuelve el problema habitual de que la IA genere webs "genéricas":
en lugar de improvisar, elige estilo, paleta y tipografía según el tipo de producto.

**Incluye:**

| Contenido | Cantidad |
|---|---|
| Estilos UI (glassmorphism, minimalism, brutalism, bento grid, dark mode...) | 50+ |
| Paletas de color alineadas a categorías de producto | 161 |
| Combinaciones tipográficas de Google Fonts | 57 |
| Reglas de razonamiento por tipo de producto/industria | 161 |
| Directrices UX (accesibilidad, touch, rendimiento, animación) | 99 |
| Tipos de gráficos para dashboards | 25 |
| Stacks soportados (React, Next.js, Vue, Flutter, Tailwind, shadcn/ui, HTML/CSS...) | 10+ |

**El repositorio instala 7 skills:**

| Skill | Para qué |
|---|---|
| `ui-ux-pro-max` | El principal: decisiones de diseño, estilos, paletas, revisión de calidad UI |
| `design` | Identidad de marca completa: logos, iconos, mockups, imágenes para redes |
| `design-system` | Tokens de diseño (primitivo → semántico → componente), variables CSS, escalas |
| `ui-styling` | Implementación con shadcn/ui + Tailwind, temas, dark mode, accesibilidad |
| `brand` | Voz de marca, mensajes, consistencia de marca en contenidos |
| `banner-design` | Banners para redes sociales, anuncios y heros de web |
| `slides` | Presentaciones HTML con gráficos (útil para propuestas comerciales) |

---

## Instalación

**Opción A — copia manual a nivel de usuario (la que usamos, ya hecha):**

```powershell
git clone --depth 1 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill $env:TEMP\uupm
Copy-Item "$env:TEMP\uupm\.claude\skills\*" "$env:USERPROFILE\.claude\skills\" -Recurse
```

Disponible en todos los proyectos del equipo sin tocar cada repositorio. Para actualizar,
repetir el proceso (sobrescribe).

**Opción B — plugin marketplace de Claude Code:**

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

**Opción C — CLI oficial, por proyecto** (también sirve para Cursor, Copilot, etc.):

```bash
npx uipro-cli init --ai claude
```

---

## Cómo se usa

No hay que invocarlo manualmente: se activa solo cuando la tarea toca **estructura UI, diseño
visual, interacción o experiencia de usuario**. Basta pedir el trabajo en lenguaje natural:

- "Crea la landing para esta clínica dental"
- "Revisa la accesibilidad de este formulario"
- "Este dashboard no se ve profesional, mejóralo"

Genera un sistema de diseño completo (colores, fuentes, espaciado, componentes) y valida el
código contra anti-patrones: contraste < 4.5:1, áreas táctiles < 44px, animaciones sin
`prefers-reduced-motion`, emojis usados como iconos, scroll horizontal, etc.

**No aplica** a trabajo de backend puro, APIs, base de datos o DevOps.

---

## Encaje en la metodología Nebulix

- **Fase 2 (diseño)**: complementa a Relume.io — Relume da estructura y secciones; este skill
  da el criterio de estilo, paleta y tipografía para el tipo de negocio del cliente.
- **Fase 3 (desarrollo)**: revisa cada bloque de UI contra sus 99 directrices UX, alineado con
  nuestra revisión por bloques de `metodologia/calidad-y-seguridad.md`.
- **Fase 4 (auditoría)**: refuerza al agente de UX en la auditoría multi-agente (accesibilidad WCAG).
- El skill `slides` puede usarse para presentar propuestas comerciales con más impacto que un PDF plano.
