# Sistema de Animaciones de Scroll

> Patrón reutilizable para cualquier proyecto web (Astro, Next.js, HTML+CSS vanilla).
> Desarrollado y validado en el proyecto ALTACOPA (2025-2026).

---

## Concepto base

Todos los elementos que deben animarse al entrar en el viewport reciben la clase `.animate-on-scroll`. Un `IntersectionObserver` les añade `.appear` cuando son visibles. El CSS define el estado inicial (invisible) y el estado final (visible), y la transición hace el resto.

**Por qué este patrón:**
- Sin dependencias de librería (no Framer Motion, no GSAP)
- Funciona en cualquier framework o HTML puro
- El estado inicial y final están en CSS — fácil de personalizar
- El Observer deja de observar tras la primera aparición → sin coste continuo

---

## CSS — variables.css / base.css

```css
/* Estado inicial: invisible y desplazado */
.animate-on-scroll {
  opacity: 0;
  transform: translateY(44px);
  transition:
    opacity  1s cubic-bezier(0.16, 1, 0.3, 1),
    transform 1s cubic-bezier(0.16, 1, 0.3, 1);
}

/* Variante: entra desde la izquierda */
.animate-on-scroll.from-left  { transform: translateX(-64px); }

/* Variante: entra desde la derecha */
.animate-on-scroll.from-right { transform: translateX(64px); }

/* Variante: entra con escala (cards, imágenes prominentes) */
.animate-on-scroll.from-scale { transform: scale(0.93) translateY(20px); }

/* Estado final: visible — transform: none funciona para TODAS las variantes */
.animate-on-scroll.appear {
  opacity: 1;
  transform: none;
}

/* Stagger: retraso escalonado entre hijos directos de .stagger */
.stagger > .animate-on-scroll {
  transition-delay: calc(var(--i, 0) * 110ms);
}
```

**Nota crítica:** `.appear { transform: none }` es la solución correcta para todas las variantes. No usar `translateY(0)` porque no cancela `translateX` ni `scale`.

---

## JavaScript — IntersectionObserver

```javascript
// 1. Asignar índice --i a hijos de .stagger para delays escalonados
document.querySelectorAll('.stagger').forEach((parent) => {
  let idx = 0;
  parent.querySelectorAll(':scope > .animate-on-scroll').forEach((child) => {
    child.style.setProperty('--i', String(idx++));
  });
});

// 2. Observer principal
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('appear');
        observer.unobserve(entry.target); // no re-observar
      }
    });
  },
  {
    threshold: 0.08,               // activa con solo el 8% del elemento visible
    rootMargin: '0px 0px -48px 0px' // no disparar al borde inferior del viewport
  }
);

document.querySelectorAll('.animate-on-scroll').forEach((el) => observer.observe(el));
```

---

## HTML — cómo aplicarlo en componentes

```html
<!-- Elemento individual con dirección -->
<h2 class="animate-on-scroll from-left">Título</h2>
<img class="animate-on-scroll from-right" ... />
<div class="animate-on-scroll from-scale">Card destacada</div>

<!-- Grupo con stagger: el padre tiene .stagger, los hijos .animate-on-scroll -->
<div class="col-text stagger">
  <span class="animate-on-scroll from-left">Tag</span>
  <h2 class="animate-on-scroll from-left">Título</h2>
  <p class="animate-on-scroll from-left">Descripción</p>
  <div class="animate-on-scroll from-left">CTA</div>
</div>
```

---

## Stagger en tarjetas de carrusel (caso especial)

Cuando un carrusel horizontal tiene tarjetas que deben aparecer escalonadas, los estilos inline del stagger interferirían con los hovers CSS. Solución:

```javascript
// Pre-ocultar tarjetas con estilos inline
const evCards = Array.from(document.querySelectorAll('.ev-card'));
evCards.forEach((card) => {
  card.style.opacity = '0';
  card.style.transform = 'translateY(36px)';
});

// Observer que anima la entrada y luego LIMPIA los estilos inline
const cardObs = new IntersectionObserver((entries) => {
  if (!entries[0].isIntersecting) return;

  evCards.forEach((card, i) => {
    const delay = i * 80;
    card.style.transition =
      `opacity 0.9s cubic-bezier(0.16,1,0.3,1) ${delay}ms, ` +
      `transform 0.9s cubic-bezier(0.16,1,0.3,1) ${delay}ms`;

    requestAnimationFrame(() => requestAnimationFrame(() => {
      card.style.opacity = '1';
      card.style.transform = 'translateY(0)';

      // Limpiar estilos inline para que los :hover CSS vuelvan a funcionar
      setTimeout(() => {
        card.style.opacity   = '';
        card.style.transform = '';
        card.style.transition = '';
      }, 900 + delay + 60);
    }));
  });
  cardObs.disconnect();
}, { threshold: 0.08 });

cardObs.observe(document.querySelector('.carousel-outer'));
```

---

## Parallax con requestAnimationFrame

Para efectos parallax en imágenes o fondos, usar rAF para evitar layout thrashing:

```javascript
const element = document.getElementById('miElemento');
const section  = document.getElementById('miSeccion');
let   pending  = false;

function tick() {
  if (element && section) {
    const rect     = section.getBoundingClientRect();
    const progress = (window.innerHeight - rect.top) / (window.innerHeight + rect.height);
    const t        = Math.max(0, Math.min(1, progress)); // 0 a 1
    const shift    = (t - 0.5) * 80; // ±40px de desplazamiento
    element.style.transform = `translateY(${shift}px)`;
  }
  pending = false;
}

window.addEventListener('scroll', () => {
  if (!pending) { pending = true; requestAnimationFrame(tick); }
}, { passive: true });

tick(); // estado inicial sin scroll
```

**Parámetros de referencia:**
- Imagen superpuesta sobre sección: `shift = (t - 0.5) * 80` → ±40px
- Fondo de sección grande (Galería): `shift = (t - 0.5) * 130` → ±65px
- Fondo sobredimensionado para no mostrar bordes: `inset: -15% 0` en el elemento

---

## En proyectos Astro

El JS va en `src/pages/index.astro` dentro de `<script>`. Astro lo bundlea automáticamente.

En proyectos HTML vanilla, el mismo código va en `animations.js` e `main.js` lo importa e inicializa.

---

## Ajuste de valores por tipo de sección

| Tipo de elemento | Variante CSS | Delay stagger | Notas |
|---|---|---|---|
| Título principal de sección | `from-left` | — | Solo si el layout es texto+imagen |
| Lista de items de texto | `from-left` con `.stagger` | 110ms | El padre lleva `.stagger` |
| Imagen lateral derecha | `from-right` | — | Contrapone la dirección del texto |
| Card / bloque destacado | `from-scale` | — | Visualmente más llamativo |
| Grid de cards | `from-scale` con `.stagger` | 80–110ms | Animar el wrapper, no las cards individuales |
