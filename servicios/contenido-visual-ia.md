# Contenido Visual con IA (imagen y vídeo para anuncios)

> Servicio nuevo, derivado del flujo documentado en `herramientas/directoria-cloud.md` y `herramientas/directoria-cloud-flujo-practico.md`.
> 🔧 Pricing orientativo — pendiente de validar con el primer cliente real.

## Descripción del servicio

Generamos imágenes y vídeos de nivel publicitario (producto, marca, lifestyle) usando IA, sin necesidad de sesión de fotos, modelos ni localización. El objetivo no es "vídeos con IA": es dar al negocio el volumen de creativos que necesita para anunciarse en redes (Instagram, TikTok, Meta Ads) a una fracción del coste y el tiempo de una producción tradicional.

Encaja como:
- **Add-on de un proyecto web**: hero image, fotos de producto, banners — ya se contempla en parte en el tier Estándar/Premium de `desarrollo-web.md` ("imágenes IA").
- **Servicio recurrente independiente**: paquete mensual de contenido para redes, con o sin web de por medio.

## Qué incluye

### Imagen
- Decodificación de estilo a partir de una referencia (Pinterest, marca de la competencia, o imaginación) con PromptDirector.
- Generación con el modelo adecuado a cada caso: Soul 2.0 (personas), GPT Image 2.0 (texto en escena), Nano Banana Pro (multi-referencia, inserción de producto real).
- Inserción de producto real del cliente en la escena generada (no genérico de stock).
- Entrega en formatos por plataforma (9:16, 1:1, 4:5, 16:9).

### Vídeo
- Animación de la imagen base con Seedance 2.0 / Kling 3.0, con dirección de movimiento (no "magia" gratuita).
- Voz/audio nativo del modelo cuando se necesita consistencia de personaje a lo largo de varias piezas.
- Pipeline talking-head + lipsync cuando aplica (ver `herramientas/directoria-cloud/knowledge/08-recetas-pipeline.md`).

### Proceso
1. Sesión corta de briefing: qué se vende, a quién, en qué plataforma, qué estilo/referencias le gustan.
2. Propuesta de 2-3 estilos (mood) antes de generar en volumen.
3. Generación en lotes (Higgsfield, vía Claude Code + MCP o manual).
4. Entrega de los formatos finales, con 1 ronda de ajustes incluida.

## Qué NO incluye (se presupuesta aparte)

- Fotografía real del producto si el cliente no tiene fotos utilizables como referencia.
- Copywriting/textos del anuncio.
- Gestión y pauja publicitaria (Meta Ads, TikTok Ads) — esto es solo el creativo.
- Más de 1 ronda de revisiones por pieza.
- Casos que exijan fidelidad exacta de marca/packaging/medidas legales (etiquetado, nutricional) — requieren revisión manual extra y se cobra como complejidad alta.

## Para quién funciona bien / mal

| Funciona bien | Funciona peor |
|---|---|
| Moda, alimentación, lifestyle, belleza, hostelería | Productos con normativa de etiquetado estricta |
| Negocios que necesitan MUCHAS variantes para testear anuncios | Clientes que exigen 100% fidelidad fotográfica del producto exacto |
| Marca personal / founders que quieren presencia visual constante | Maquinaria industrial, B2B muy técnico (poco recorrido en redes) |

## Tarifas orientativas 🔧

| Paquete | Incluye | Precio orientativo |
|---|---|---|
| **Pack imagen** | 5 imágenes (1 concepto, 5 variantes/formatos) | 80 – 150 € |
| **Pack imagen + producto real** | 5 imágenes con inserción de producto del cliente | 120 – 200 € |
| **Pack vídeo corto** | 1 imagen animada (5-10s, sin lipsync) | 60 – 120 € / vídeo |
| **Pack vídeo + voz/lipsync** | Talking head con diálogo sincronizado | 100 – 180 € / vídeo |
| **Suscripción mensual de contenido** | 10 imágenes + 4 vídeos cortos al mes | 300 – 500 €/mes |

> Referencia de coste interno: créditos de Higgsfield (plan Plus ~39 $/mes) + tiempo de generación/curación. Con eso, el margen está más en el tiempo de dirección de arte (elegir estilo, iterar, curar) que en coste de herramienta.

## Cuánto se podría generar con esto (estimación)

Estimación con supuestos explícitos — para validar con datos reales tras los primeros clientes:

| Escenario | Clientes activos | Ingreso mensual estimado | Supuesto |
|---|---|---|---|
| **Arranque** | 2-3 clientes en suscripción mensual (300-500 €/mes) | ~700 – 1.200 €/mes | Captados como add-on de proyectos web ya cerrados |
| **Tracción** | 6-8 clientes en suscripción + 2-3 packs sueltos/mes | ~2.500 – 4.500 €/mes | Servicio ya con casos de éxito mostrables, venta directa sin necesitar web nueva |
| **Consolidado** | 12-15 clientes en suscripción + packs puntuales | ~5.000 – 8.000 €/mes | Requiere proceso de producción semi-estandarizado (plantillas, perfiles de cliente reutilizables) para no escalar el tiempo 1:1 |

**Lectura honesta:**
- El techo de este servicio para un equipo de 2 personas no es generación ilimitada, sino **tiempo de dirección de arte y curación** por cliente — generar es rápido, pero elegir bien y ajustar al gusto del cliente no se automatiza del todo.
- El valor más alto no está en el pack puntual (margen bajo, mucho ida-y-vuelta), sino en la **suscripción mensual**: ingreso recurrente, relación continuada, y el cliente deja de comparar precio porque ya confía en el resultado.
- Es un servicio con **coste marginal bajo** (no hay producción física), por lo que escala mejor en margen que en horas — pero solo si se estandariza el flujo (perfiles de cliente en `PERFIL_USUARIO.md`, plantillas reutilizables) para no reinventar cada brief desde cero.
- Las cifras de la tabla son una hipótesis de partida, no una previsión fiable: no hay todavía ningún cliente de este servicio. Hay que validar el primer paquete real y ajustar precio/tiempo con datos reales antes de prometer estas cifras a nadie.

## Entregables
- Piezas finales en los formatos acordados (imagen y/o vídeo)
- 1 ronda de ajustes incluida
- Sin watermark, listas para publicar

---

**Referencias internas:**
- `herramientas/directoria-cloud.md` — el agente que ejecuta el flujo
- `herramientas/directoria-cloud-flujo-practico.md` — flujo paso a paso
- `herramientas/higgsfield-spec.md` — plataforma y modelos
- `negocio/precios.md` — principios de pricing de Nebulix
