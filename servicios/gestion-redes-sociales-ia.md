# Servicio: Gestión de Redes Sociales con IA

> **Tipo de servicio:** Automatización recurrente — mensualidad independiente
> **Stack:** n8n + Claude API + Flux/DALL-E 3 + htmlcsstoimage o Puppeteer + Meta Graph API
> **Se vende como servicio separado**, con su propio precio mensual. No va incluido en la web ni en la mensualidad de mantenimiento.

---

## Qué hace el sistema

El cliente saca una foto del plato con el móvil. A partir de esa foto de referencia, el sistema genera una imagen profesional del mismo plato, le superpone texto con la estética de la marca y publica automáticamente en Instagram y Facebook.

El cliente solo interviene en tres momentos:
1. Subir la foto de referencia
2. Añadir texto opcional (oferta, precio, descripción)
3. Pulsar publicar (o dejarlo programado)

---

## Flujo técnico completo

```
1. PANEL WEB (interfaz del cliente)
   └── Sube foto del plato (JPG/WEBP)
   └── Añade texto opcional: descripción, precio, oferta especial
   └── Selecciona cuándo publicar: ahora / programado
   └── Pulsa "Generar y publicar"

2. n8n recibe el webhook con la foto y los datos del formulario

3. GENERACIÓN DE IMAGEN
   └── Se envía la foto de referencia + auto-prompt de estética al modelo de imagen
       (Flux Pro via fal.ai / DALL-E 3 via OpenAI API)
   └── El auto-prompt incluye: estilo visual del local, colores de marca,
       tipo de iluminación, plano de cámara preferido
   └── El modelo devuelve una imagen profesional del mismo plato

4. OVERLAY DE TEXTO (htmlcsstoimage o Puppeteer)
   └── Se renderiza una plantilla HTML con:
       - Imagen generada como fondo
       - Logo del negocio
       - Texto del post (nombre del plato, precio, oferta)
       - Colores y tipografía de marca
   └── Se exporta como imagen final (1080x1080 para feed / 1080x1920 para stories)

5. PUBLICACIÓN (Meta Graph API)
   └── Sube la imagen a Instagram Business + Facebook Page
   └── Añade caption con copy generado por Claude (español + inglés si aplica)
   └── Publica en el horario seleccionado o inmediatamente

6. CONFIRMACIÓN
   └── El cliente recibe un WhatsApp o notificación con la imagen publicada
```

---

## Auto-prompt de estética

El sistema no usa un prompt genérico. Construye un prompt personalizado para cada negocio a partir de fotos del local que se suben durante el onboarding.

**Proceso de calibración inicial (onboarding):**
1. El cliente sube 5-10 fotos del local, los platos y el ambiente
2. Se analizan con Claude Vision para extraer: paleta de colores dominante, tipo de iluminación, estilo (informal/elegante/beach/industrial...), planos de cámara habituales
3. Se genera el `auto-prompt base` del negocio, que se guarda y se reutiliza en cada publicación
4. El auto-prompt se puede ajustar manualmente si el cliente quiere cambiar la estética de temporada

**Ejemplo de auto-prompt generado para Flipar Beach:**
```
Professional food photography, beach house restaurant aesthetic,
warm natural light, wooden table surface, casual-premium plating,
bokeh background with subtle sea/sand tones, vibrant colors,
close-up shot with slight angle. Style: coastal casual dining.
Reference colors: warm sand, ocean blue, natural wood.
```

---

## Panel de gestión (interfaz del cliente)

Interfaz web simple, sin app. Acceso por URL con contraseña.

**Funcionalidades del panel:**
- Subir foto de referencia (drag & drop o desde galería del móvil)
- Campo de texto libre: descripción, precio, oferta del día
- Selector de tipo de post: plato regular / oferta especial / evento / cierre/apertura
- Previsualización de la imagen generada antes de publicar
- Botón de publicar ahora o programar (fecha + hora)
- Histórico de publicaciones anteriores

**Lo que NO tiene el panel (por simplicidad):**
- Gestión de múltiples cuentas de RRSS desde el panel (se configura una vez en el onboarding)
- Edición de la imagen generada (si no gusta, se regenera con otro intento)
- Analíticas nativas (el cliente las ve en Instagram/Facebook directamente)

---

## Limitaciones conocidas (ser honesto con el cliente)

| Limitación | Impacto real | Mitigación |
|---|---|---|
| La IA puede no reproducir exactamente el plato real | Riesgo de expectativas incorrectas si el cliente tiene platos muy específicos | Usar siempre foto de referencia + revisar previsualización antes de publicar |
| Meta Graph API requiere cuenta Business + aprobación | El cliente necesita tener Facebook Business configurado | Se gestiona durante el onboarding (normalmente 1-2 días) |
| La consistencia visual depende del auto-prompt | Si el local cambia su estética, hay que recalibrar | El auto-prompt se puede actualizar en cualquier momento |
| No genera contenido de vídeo (solo imagen estática) | No cubre Reels ni Stories de vídeo | Fuera de scope en v1 — posible extensión futura |

---

## Stack técnico y costes de infraestructura

| Componente | Herramienta | Coste estimado |
|---|---|---|
| Orquestación del flujo | n8n (self-hosted en servidor del cliente o Nebulix) | 0 € (self-hosted) |
| Generación de imagen | Flux Pro via fal.ai o DALL-E 3 via OpenAI | ~0,05–0,08 € por imagen |
| Overlay de texto | htmlcsstoimage API o Puppeteer self-hosted | 0 € (Puppeteer) / ~0,01 € (htmlcsstoimage) |
| Publicación RRSS | Meta Graph API | Gratuito |
| Almacenamiento temporal de imágenes | Cloudinary free tier / Supabase Storage | 0 € (dentro del free tier) |
| Notificación al cliente | WhatsApp Business API o email | 0–mínimo |

**Coste operativo estimado por publicación: ~0,06–0,10 €**
Con 20 posts/mes: ~1,20–2,00 € de coste real de infraestructura por cliente.

---

## Onboarding del servicio

**Duración estimada: 3-5 días tras recibir accesos**

1. **Día 1** — El cliente nos da: fotos del local (5-10), logo en PNG, colores de marca si los tiene, acceso a Facebook Business
2. **Día 2** — Configuración de Meta Graph API + tokens de acceso
3. **Día 3** — Generación del auto-prompt de estética + ajuste con el cliente
4. **Día 4** — Montaje del flujo n8n + plantilla HTML del overlay
5. **Día 5** — Prueba completa con 2-3 posts de prueba + entrega del panel al cliente

---

## Tiempo de desarrollo total (primera implementación)

| Tarea | Tiempo estimado |
|---|---|
| Flujo n8n (webhook → imagen → overlay → publicación) | 4-6 horas |
| Plantilla HTML del overlay (diseño + responsive) | 3-4 horas |
| Panel web del cliente (formulario + previsualización) | 6-8 horas |
| Integración Meta Graph API + autenticación | 2-3 horas |
| Auto-prompt de estética + calibración inicial | 1-2 horas |
| Pruebas + ajustes | 2-3 horas |
| **Total** | **18-26 horas** |

---

## Posición en el catálogo de servicios

Este servicio se vende con **mensualidad propia**, separada del precio de la web y de la mensualidad de mantenimiento. El cliente puede contratarlo o no de forma independiente.

Se recomienda ofrecerlo siempre junto a la web — la web es el activo permanente del cliente; las redes son el tráfico que lo alimenta — pero la decisión y el precio son independientes.

```
Web (setup único)
  + Mantenimiento web (mensualidad)
  + Gestión de RRSS con IA (mensualidad separada)   ← este servicio
```

**Sistema de límite y ajuste:**
- La mensualidad base incluye un número fijo de imágenes generadas al mes
- Si el cliente no llega al límite: no pasa nada, no hay penalización
- Si supera el límite: el sistema le avisa antes de generar la imagen de más; la mensualidad se ajusta automáticamente ese mes
- El cliente siempre sabe cuántas imágenes lleva usadas desde el panel

**Precio de referencia:**
- Mensualidad base: [COMPLETAR] €/mes (incluye X imágenes/mes)
- Cada imagen adicional fuera del límite: [COMPLETAR] €/imagen

---

## Roadmap v2 (no comprometer en v1)

- Generación de Reels cortos a partir de vídeo del plato (cuando los modelos de vídeo IA sean suficientemente buenos)
- Análisis automático de rendimiento de posts + sugerencias de mejora
- Multi-canal: TikTok, Google Business (fotos)
- Calendario editorial: el sistema sugiere qué publicar según temporada, festivos, eventos locales
