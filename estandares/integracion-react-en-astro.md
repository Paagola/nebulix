# Integración de React en Proyectos Astro

> Guía práctica basada en el proyecto ALTACOPA (Astro 4 + React 18 + Tailwind v3).
> Incluye todos los errores encontrados y sus soluciones.

---

## Cuándo añadir React a un proyecto Astro

Astro genera HTML estático por defecto. React solo se necesita cuando hay **interactividad que requiere estado en el cliente** que no se puede resolver con CSS o JS vanilla.

| Necesidad | Solución |
|---|---|
| Animaciones de scroll, parallax | JS vanilla (no React) |
| Toggle de menú móvil | JS vanilla (no React) |
| Modal de contacto | JS vanilla (no React) |
| Componente de tarjetas con hover interactivo que depende de estado compartido | React |
| Scroll-based velocity, física de movimiento | React + Framer Motion |
| Formularios con validación dinámica compleja | React |

**Regla:** si se puede hacer con `classList.toggle`, no necesita React.

---

## Instalación paso a paso

### 1. Paquetes necesarios

```bash
# Integración oficial Astro para React
npm install @astrojs/react@3

# React 18 (Astro 4 no soporta React 19 + @astrojs/react@5)
npm install react@18 react-dom@18

# Tailwind v3 — IMPORTANTE: npm install tailwindcss instala v4, que es incompatible
npm install tailwindcss@3 --legacy-peer-deps

# Integración oficial de Astro para Tailwind
npm install @astrojs/tailwind

# Utilidades para combinar clases Tailwind con lógica condicional
npm install clsx tailwind-merge
```

**Error frecuente — Tailwind v4 vs v3:**
Si `npm install tailwindcss` instala v4, el build falla con:
```
"It looks like you're trying to use tailwindcss directly as a PostCSS plugin"
```
`@astrojs/tailwind` usa la arquitectura de PostCSS de Tailwind v3. Siempre instalar con `@3`.

---

### 2. astro.config.mjs

```javascript
import { defineConfig } from 'astro/config';
import react    from '@astrojs/react';
import tailwind from '@astrojs/tailwind';
import { fileURLToPath, URL } from 'node:url';

export default defineConfig({
  integrations: [
    react(),
    tailwind({
      applyBaseStyles: false, // evita que Tailwind reset rompa los estilos globales existentes
    }),
  ],
  vite: {
    resolve: {
      alias: {
        '@': fileURLToPath(new URL('./src', import.meta.url)),
      },
    },
  },
});
```

**Por qué `applyBaseStyles: false`:**
Sin esta opción, Tailwind inyecta su CSS base (reset completo) que sobreescribe tipografías, márgenes y otros estilos globales del proyecto. Con `false`, solo se aplican las utilidades y componentes de Tailwind, no el reset.

---

### 3. tailwind.config.mjs

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./src/**/*.{astro,html,js,jsx,ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
};
```

---

### 4. Archivo CSS de Tailwind

Crear `src/styles/tailwind.css`:

```css
/* SIN @tailwind base — ya está desactivado con applyBaseStyles: false */
@tailwind components;
@tailwind utilities;
```

Importar en el layout principal:
```astro
---
import '../styles/tailwind.css';
---
```

---

### 5. Alias de path (@/)

En `tsconfig.json`:

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "react",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

### 6. Utilidad cn()

Crear `src/lib/utils.ts`:

```typescript
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Uso en componentes React:
```tsx
import { cn } from '@/lib/utils';

<div className={cn('base-class', condition && 'conditional-class')} />
```

---

## Uso de componentes React en Astro

### Directiva client:only="react"

```astro
---
import { MiComponenteReact } from './ui/mi-componente';
---

<!-- client:only evita el SSR — necesario para componentes que usan hooks del DOM -->
<MiComponenteReact client:only="react" props={datos} />
```

**Por qué `client:only` y no `client:load`:**
`client:load` intenta pre-renderizar en servidor (SSR). Si el componente usa `window`, `document` o hooks como `useState`/`useEffect` que dependen del DOM, fallará en el servidor.
`client:only` salta completamente el SSR y solo renderiza en el navegador.

---

## Instalación manual de componentes (shadcn / Aceternity)

En Windows con certificado SSL corporativo, el CLI de shadcn falla:
```
request to https://ui.shadcn.com/r/registries.json failed, reason: unable to verify the first certificate
```

**Solución: instalación manual**
1. Copiar el código fuente del componente desde la web del registry
2. Crear el archivo en `src/components/ui/nombre-componente.tsx`
3. Instalar sus dependencias de npm manualmente
4. Ajustar los imports para que usen el alias `@/`

**Antes de instalar cualquier componente de terceros:**
Leer el código fuente para entender si:
- Ocupa todo el viewport (`position: fixed; inset: 0`)
- Crea un spacer gigante (`height: 50000px`)
- Requiere estar en el root del documento

Componentes de tipo "full-page scroll hijack" (CollectionSurfer, etc.) **no son embebibles como sección** dentro de una landing.

---

## Estructura de archivos con React

```
src/
├── components/
│   ├── ui/                     # Componentes React genéricos
│   │   ├── focus-cards.tsx     # Con tipos Card, estado hovered, render
│   │   └── ...
│   ├── Hero.astro              # Componentes Astro normales
│   ├── Artistas.astro          # Importa y usa componentes React
│   └── ...
├── lib/
│   └── utils.ts                # cn() utility
├── styles/
│   ├── base.css                # Estilos globales del proyecto
│   └── tailwind.css            # Solo @tailwind components + utilities
└── ...
```

---

## Patrón FocusCards (referencia)

Componente React reutilizable para grids de tarjetas con hover interactivo (blur en no-hover).

```tsx
"use client";
import React, { useState } from "react";
import { cn } from "@/lib/utils";

type Card = {
  title: string;
  src: string;
  subtitle?: string; // campo opcional extendido
};

export function FocusCards({ cards }: { cards: Card[] }) {
  const [hovered, setHovered] = useState<number | null>(null);

  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-10 max-w-5xl mx-auto w-full">
      {cards.map((card, index) => (
        <div
          key={card.title}
          onMouseEnter={() => setHovered(index)}
          onMouseLeave={() => setHovered(null)}
          className="flex flex-col"
        >
          {/* Imagen con blur condicional */}
          <div className={cn(
            "rounded-lg relative bg-neutral-900 overflow-hidden h-60 md:h-96 w-full transition-all duration-300",
            hovered !== null && hovered !== index && "blur-sm scale-[0.98]"
          )}>
            <img src={card.src} alt={card.title} className="object-cover absolute inset-0 w-full h-full" />
            <div className={cn(
              "absolute inset-0 bg-black/45 transition-opacity duration-300",
              hovered === index ? "opacity-100" : "opacity-0"
            )} />
          </div>

          {/* Información persistente */}
          <div className={cn(
            "mt-4 transition-opacity duration-300",
            hovered !== null && hovered !== index && "opacity-35"
          )}>
            <p style={{ fontFamily: "var(--serif)", fontWeight: 600, letterSpacing: "0.06em", textTransform: "uppercase" }}>
              {card.title}
            </p>
            {card.subtitle && (
              <>
                <span style={{ display: "block", width: "28px", height: "1px", background: "#C9A84C", margin: "9px 0" }} />
                <p style={{ fontSize: "0.67rem", letterSpacing: "0.2em", textTransform: "uppercase", color: "#888" }}>
                  {card.subtitle}
                </p>
              </>
            )}
          </div>
        </div>
      ))}
    </div>
  );
}
```

Uso en Astro:
```astro
---
import { FocusCards } from './ui/focus-cards';
const cards = [
  { title: 'DJ SAENZ', src: '/img/artista_1.jpg', subtitle: 'Tech House · Melodic' },
];
---
<FocusCards client:only="react" cards={cards} />
```

---

## Compatibilidad de versiones confirmada

| Paquete | Versión | Notas |
|---|---|---|
| astro | 4.x | Base del proyecto |
| @astrojs/react | 3.x | v5 requiere Astro 5 — no usar |
| react / react-dom | 18.x | v19 no soportado con esta config |
| tailwindcss | 3.x | v4 rompe el PostCSS plugin de @astrojs/tailwind |
| @astrojs/tailwind | última | Solo compatible con Tailwind v3 |
| framer-motion | 12.x | Para animaciones físicas (ScrollBasedVelocity) |
| clsx | última | |
| tailwind-merge | última | |

---

## CSS global en variables de Astro

Para que los componentes React accedan a las variables CSS del proyecto (`--gold`, `--serif`, etc.), estas variables deben estar en el layout HTML raíz (no scoped):

```astro
<!-- Layout.astro -->
---
import '../styles/variables.css'; // importado como global
import '../styles/tailwind.css';
---
```

Los componentes React pueden entonces usar `style={{ fontFamily: "var(--serif)" }}` directamente.
