# Estándares de Código — Nebulix

> Estas reglas son **obligatorias** en todos los proyectos de Nebulix, sin excepción.
> Su objetivo es garantizar que cualquier proyecto sea mantenible, escalable y comprensible
> por cualquier miembro del equipo (o un nuevo desarrollador) sin necesidad de explicaciones.

---

## Archivos de esta sección

| Archivo | Aplica a |
|---|---|
| [`mantenibilidad.md`](mantenibilidad.md) | Todos los proyectos, cualquier lenguaje |
| [`convenciones-nomenclatura.md`](convenciones-nomenclatura.md) | Todos los proyectos, cualquier lenguaje |
| [`estructura-web.md`](estructura-web.md) | Proyectos web (HTML/CSS/JS, React, Astro...) |
| [`estructura-flutter.md`](estructura-flutter.md) | Aplicaciones Flutter (Android + iOS) |
| [`estructura-backend.md`](estructura-backend.md) | APIs y backends (Node.js, Python) |

---

## Principios que rigen todos los estándares

1. **Un archivo, una responsabilidad** — cada archivo hace una sola cosa. Si un archivo necesita un nombre compuesto con "and", es señal de que debe dividirse.
2. **La lógica nunca vive con la interfaz** — el código que decide qué pasa nunca está en el mismo archivo que el código que decide cómo se ve.
3. **Nombrar con precisión** — un nombre descriptivo elimina la necesidad de un comentario. Si hay que comentar qué hace una función, el nombre es malo.
4. **Sin sorpresas** — un desarrollador nuevo debe poder predecir dónde está cualquier archivo antes de buscarlo.
5. **El código se escribe una vez y se lee cien** — optimizar para quien lo lee, no para quien lo escribe.

---

## Cómo aplicar estos estándares en cada proyecto

Al iniciar un proyecto, incluir en `08-arquitectura-tecnica.md` de la documentación del proyecto:
- Cuál de estas estructuras se usa como base
- Cualquier adaptación justificada para ese proyecto concreto
- Las convenciones de nomenclatura elegidas para ese dominio específico
