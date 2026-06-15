# GSAP (GreenSock Animation Platform) — Animaciones de scroll y movimiento

> Librería de animaciones de alto rendimiento para JavaScript. Es la herramienta por defecto
> de Nebulix para animaciones complejas controladas por scroll y movimiento de elementos
> en proyectos Astro con JS vanilla o React.

---

## Qué es y para qué sirve

GSAP permite animar cualquier propiedad CSS o atributo del DOM con control total sobre la
temporización y el easing. A diferencia de Framer Motion (solo React), GSAP funciona en
cualquier contexto — JS vanilla, Astro, React, Vue — lo que lo hace ideal para animaciones
fuera de islas React.

| Capacidad | Uso típico en nuestros proyectos |
|---|---|
| Animaciones de entrada (`gsap.from`, `gsap.to`) | Aparición de elementos al cargar la página |
| Scroll-linked (`ScrollTrigger`) | Parallax, animaciones del coche en Historia, revelar secciones |
| Timelines (`gsap.timeline`) | Secuencias de animación encadenadas (hero de entrada) |
| Scroll suave (`ScrollSmoother`) | Scroll con inercia en toda la página |
| Animaciones de texto (`SplitText`) | Revelar palabras o letras una a una |
| Arrastrar (`Draggable`) | Carruseles y sliders arrastrables |

**Regla práctica**: usar GSAP para animaciones controladas por scroll en JS vanilla o Astro puro.
Usar Framer Motion cuando el componente vive dentro de una isla React.

---

## Instalación

```bash
npm install gsap
```

No requiere React ni ningún framework adicional. Funciona directamente en bloques `<script>`
de componentes `.astro`.

---

## Import en Astro (JS vanilla)

```javascript
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);
```

## Import en React (isla Astro)

```javascript
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { useEffect, useRef } from 'react';

gsap.registerPlugin(ScrollTrigger);
```

---

## Uso básico

```javascript
// Animar un elemento al cargar
gsap.from('.hero-title', {
  opacity: 0,
  y: 40,
  duration: 0.8,
  ease: 'power2.out'
});

// Secuencia encadenada (timeline)
const tl = gsap.timeline();
tl.from('.kicker', { opacity: 0, y: 20, duration: 0.5 })
  .from('.hero-title', { opacity: 0, y: 30, duration: 0.7 }, '-=0.2')
  .from('.hero-desc', { opacity: 0, y: 20, duration: 0.5 }, '-=0.2');
```

---

## ScrollTrigger — Animaciones controladas por scroll

```javascript
// Elemento que entra al hacer scroll
gsap.from('.seccion', {
  opacity: 0,
  y: 60,
  duration: 0.9,
  ease: 'power2.out',
  scrollTrigger: {
    trigger: '.seccion',
    start: 'top 80%',
    once: true
  }
});

// Animación ligada al scroll (scrub)
// Ejemplo: coche que se mueve al hacer scroll
gsap.to('.coche', {
  x: 0,
  scrollTrigger: {
    trigger: '.historia',
    start: 'top center',
    end: 'bottom center',
    scrub: 1          // 1 = suavizado de 1 segundo
  }
});
```

---

## Plugins disponibles

| Plugin | Import | Licencia | Uso |
|---|---|---|---|
| `ScrollTrigger` | `gsap/ScrollTrigger` | Gratuito | Animaciones al scroll |
| `ScrollSmoother` | `gsap/ScrollSmoother` | Club (de pago) | Scroll con inercia |
| `SplitText` | `gsap/SplitText` | Club (de pago) | Animar texto letra a letra |
| `Draggable` | `gsap/Draggable` | Gratuito | Elementos arrastrables |
| `Flip` | `gsap/Flip` | Gratuito | Animaciones de cambio de layout |

Los plugins marcados como **Club** requieren licencia de pago. No usar en proyectos de clientes
sin confirmar la licencia — usar alternativas gratuitas en su lugar.

---

## Reglas de Nebulix al animar con GSAP

- **Registrar siempre el plugin** antes de usarlo: `gsap.registerPlugin(ScrollTrigger)`.
- **Animar solo `transform` y `opacity`** para no forzar reflows del navegador.
- **Usar `once: true`** en ScrollTrigger para animaciones de entrada — no repetir al volver a subir.
- **Usar `scrub: 1`** (con suavizado) en lugar de `scrub: true` para movimientos más naturales.
- **Respetar `prefers-reduced-motion`**: comprobar antes de inicializar animaciones decorativas.
- **Limpiar los ScrollTriggers** al desmontar componentes React: `ScrollTrigger.getAll().forEach(t => t.kill())`.
- Inicializar siempre dentro de `document.addEventListener('DOMContentLoaded', ...)` en Astro vanilla.

---

## Recursos

- Documentación oficial: [gsap.com/docs](https://gsap.com/docs/v3/)
- ScrollTrigger docs: [gsap.com/docs/v3/Plugins/ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- Paquete npm: [npmjs.com/package/gsap](https://www.npmjs.com/package/gsap)
- Ejemplos y demos: [gsap.com/demos](https://gsap.com/demos)