# Shopify MCP — Automatización e-commerce con Claude Code

> Integración oficial de Shopify con Claude Code mediante Model Context Protocol.  
> Permite operar una tienda Shopify (productos, pedidos, clientes, inventario) directamente desde IA.

---

## 1. Qué es MCP y por qué encaja con Shopify

MCP (Model Context Protocol) es un estándar abierto para conectar modelos de IA con sistemas externos. Funciona como una interfaz común entre el cliente (Claude Code) y cualquier herramienta o API externa, sin construir integraciones ad hoc para cada caso.

En lugar de que Claude "hable de Shopify" como si fuera texto libre, MCP le permite ejecutar acciones reales sobre una tienda: consultar pedidos, actualizar productos, leer inventario, crear borradores, etc. El resultado es un asistente que puede operar la tienda, no solo describirla.

**Por qué Shopify encaja bien:**
- API administrativa rica y bien documentada (Admin API + Storefront API)
- Estructura de datos que mapea directamente a herramientas MCP: productos, variantes, pedidos, clientes, colecciones, metafields, webhooks
- Ecosistema oficial alineado con IA y automatización

---

## 2. Arquitectura

```
Claude Code (cliente MCP)
    ↓
Servidor MCP de Shopify  ← credenciales + scopes
    ↓
Shopify Admin API
    ↓
Tienda Shopify
```

Claude no habla directamente con Shopify. El servidor MCP actúa como intermediario: traduce las instrucciones del modelo a llamadas a la API de Shopify, encapsula autenticación y controla qué operaciones están disponibles.

**Tipos de servidor soportados por Claude Code:**
- Local por `stdio` (proceso en la misma máquina)
- Remoto por HTTP / SSE / WebSocket

Para desarrollo, lo habitual es un servidor local. Para producción o equipos, puede ejecutarse en infraestructura propia.

---

## 3. Instalación

### Opción A — Servidor oficial de Shopify MCP (recomendado)

```bash
npx @shopify/mcp-server-admin
```

O instalarlo globalmente:

```bash
npm install -g @shopify/mcp-server-admin
```

### Opción B — Servidor de la comunidad (Mastra u otros)

```bash
npx @mastra/shopify-mcp
```

Comparar qué herramientas expone cada servidor antes de elegir, ya que la cobertura de la API varía.

---

## 4. Configuración en Claude Code

### Registrar el servidor

```bash
claude mcp add shopify
```

O mediante archivo `.mcp.json` en la raíz del proyecto:

```json
{
  "mcpServers": {
    "shopify": {
      "command": "npx",
      "args": ["-y", "@shopify/mcp-server-admin"],
      "env": {
        "SHOPIFY_STORE_URL": "tu-tienda.myshopify.com",
        "SHOPIFY_ACCESS_TOKEN": "${SHOPIFY_ACCESS_TOKEN}"
      }
    }
  }
}
```

Después de configurar, reiniciar Claude Code para que cargue el servidor.

### Variables de entorno requeridas

| Variable | Descripción |
|---|---|
| `SHOPIFY_STORE_URL` | URL de la tienda (`*.myshopify.com`) |
| `SHOPIFY_ACCESS_TOKEN` | Token de acceso de la app de Shopify |

**Nunca commitear el token directamente.** Usar `.env` local o variables del sistema.

---

## 5. Configuración en Shopify

### Crear una app personalizada

1. Ir al Panel de Shopify → Configuración → Apps y canales de ventas
2. Desarrollar apps → Crear una app
3. Darle un nombre interno (ej: `nebulix-mcp`)
4. Ir a Permisos de API de Admin y activar los scopes necesarios
5. Instalar la app en la tienda
6. Copiar el **token de acceso** generado

### Scopes recomendados por caso de uso

| Scope | Para qué sirve |
|---|---|
| `read_products`, `write_products` | Leer y editar productos, variantes, imágenes |
| `read_orders`, `write_orders` | Consultar y gestionar pedidos |
| `read_customers`, `write_customers` | Leer y actualizar fichas de cliente |
| `read_inventory`, `write_inventory` | Consultar y actualizar stock |
| `read_fulfillments`, `write_fulfillments` | Gestionar envíos y tracking |
| `read_draft_orders`, `write_draft_orders` | Crear y gestionar borradores |
| `read_metafields`, `write_metafields` | Metadatos extendidos de producto |
| `read_content`, `write_content` | Blog, páginas, colecciones |
| `read_webhooks`, `write_webhooks` | Gestionar suscripciones a eventos |
| `read_analytics` | Datos de ventas y tráfico |

**Regla de seguridad:** activar solo los scopes que se vayan a usar. No añadir `write_*` si la integración es solo de lectura.

---

## 6. Capacidades disponibles

### 6.1. Productos

- Listar, buscar, crear y actualizar productos
- Gestionar variantes (talla, color, precio, SKU)
- Añadir imágenes desde URL
- Actualizar metafields con atributos extendidos
- Publicar / archivar productos
- Gestionar tags y colecciones de pertenencia

```
# Ejemplos de instrucciones útiles en Claude
"Lista los últimos 10 productos creados"
"Actualiza la descripción del producto con ID 12345"
"Crea un borrador de producto con título X y precio Y"
"Lista todos los productos sin imagen"
```

### 6.2. Inventario

- Consultar stock por producto y por ubicación
- Detectar productos con stock bajo o agotado
- Actualizar cantidades en ubicaciones específicas
- Resumen de inventario total

```
"¿Qué productos tienen menos de 5 unidades en stock?"
"Lista los productos agotados"
"Actualiza el inventario del producto X a 20 unidades"
```

### 6.3. Pedidos

- Listar pedidos con filtros (fecha, estado, cliente)
- Ver detalle de un pedido concreto
- Filtrar por estado de pago o fulfillment
- Resumen de ingresos por periodo
- Detectar pedidos anómalos o pendientes

```
"Dame los pedidos de esta semana pendientes de envío"
"¿Cuál es el ticket medio de los últimos 30 días?"
"Lista los pedidos con pago pendiente"
```

### 6.4. Clientes

- Listar y buscar clientes
- Ver historial de compras de un cliente
- Segmentar por comportamiento o localización
- Identificar clientes inactivos o de alto valor

```
"Lista los clientes que no han comprado en los últimos 6 meses"
"¿Cuáles son los 10 clientes con mayor gasto total?"
```

### 6.5. Colecciones y contenido

- Crear y actualizar colecciones
- Añadir o quitar productos de una colección
- Redactar páginas informativas
- Crear borradores de artículos de blog

```
"Crea una colección llamada 'Novedades Verano'"
"Lista los productos que no están en ninguna colección"
"Redacta una página de FAQ para la tienda"
```

### 6.6. Metafields y metaobjects

Los metafields permiten guardar datos estructurados que no caben en los campos estándar de Shopify. Son clave para fichas de producto complejas, comparativas, atributos técnicos y datos específicos del sector.

```
"Añade un metafield 'composición' con valor '100% algodón' al producto X"
"Lista todos los productos con el metafield 'certificación' vacío"
```

### 6.7. Webhooks

- Listar suscripciones activas
- Crear suscripciones a eventos (pedido nuevo, producto actualizado, etc.)
- Eliminar suscripciones

Útil para conectar Shopify con n8n u otros sistemas de automatización en tiempo real.

### 6.8. Fulfillment y logística

- Listar pedidos pendientes de fulfillment
- Actualizar números de tracking
- Crear o cancelar fulfillments

---

## 7. Analítica y reporting

Claude puede actuar como analista de tienda: en lugar de exportar CSVs y construir tablas manualmente, se pueden pedir resúmenes en lenguaje natural.

| Consulta tipo | Valor |
|---|---|
| Top productos por ingresos | Identificar bestsellers |
| Ventas por periodo | Comparar semanas, meses o temporadas |
| Ticket medio y evolución | Medir salud del negocio |
| Clientes nuevos vs recurrentes | Medir fidelización |
| Productos con más rotación | Planificar reposición |
| Bajadas de ventas | Detectar problemas antes |

Para un negocio pequeño, esto elimina horas de trabajo analítico repetitivo.

---

## 8. Parte estética de la tienda

Esta distinción es importante: Claude puede trabajar con el contenido y apoyar el código, pero el diseño visual final depende del sistema de temas de Shopify.

### Lo que Claude puede mejorar

- Títulos y descripciones de producto (copy, SEO, coherencia de tono)
- Textos de colecciones, banners y páginas
- Estructura de metafields para enriquecer fichas
- Revisión y generación de código Liquid, CSS y JS si se le da acceso al tema
- Propuestas de mejora visual para desarrollar en el tema

### Lo que NO hace por sí solo

- No "diseña" el layout visual de la tienda sin tema y editor
- No modifica colores, tipografías o espaciados sin tocar el tema o el CSS
- No publica cambios de diseño directamente en el tema

### Forma correcta de entenderlo

| Nivel | Quién lo hace |
|---|---|
| Contenido y copy | Claude puede generarlo directamente |
| Código de tema (Liquid/CSS/JS) | Claude escribe, tú aplicas y validas |
| Layout y diseño visual | Depende del tema de Shopify |

---

## 9. Seguridad

### Riesgos principales

- Escrituras accidentales masivas sobre productos o clientes
- Exposición del token de acceso
- Operaciones sin validación previa en producción
- Exceso de permisos (`write_*` innecesarios)

### Medidas obligatorias antes de usar en producción

- [ ] Probar siempre en una tienda de desarrollo antes de conectar producción
- [ ] Guardar el token en variables de entorno, nunca en texto plano
- [ ] Nunca commitear `.env` con credenciales
- [ ] Activar solo los scopes estrictamente necesarios
- [ ] Separar scopes de lectura y escritura: empezar solo con `read_*`
- [ ] Revisar manualmente cualquier operación que afecte a datos en masa
- [ ] Tener logs o historial de cambios activo en Shopify

---

## 10. Fases de implementación recomendadas

Para un proyecto real, implementar en orden para minimizar riesgo:

### Fase 1 — Lectura y análisis
Activar solo scopes `read_*`. Probar consultas de productos, pedidos, clientes e inventario. Verificar que el servidor MCP responde correctamente y que Claude interpreta bien los datos.

### Fase 2 — Contenido y SEO
Activar `write_products` y `write_content`. Automatizar descripciones, metafields, colecciones y páginas. Validar cada cambio antes de publicar.

### Fase 3 — Escritura controlada
Activar `write_orders`, `write_inventory`, `write_fulfillments` según necesidad. Definir qué operaciones requieren confirmación explícita y cuáles pueden ser automáticas.

---

## 11. Limitaciones reales

| Limitación | Detalle |
|---|---|
| Requiere credenciales correctas | Sin token y scopes adecuados no hay acceso |
| Diseño visual no incluido | El tema de Shopify no lo gestiona Claude directamente |
| Operaciones críticas requieren supervisión | Borrados, cambios masivos, fulfillments |
| La cobertura depende del servidor MCP | No todos los servidores exponen las mismas herramientas |
| Rate limits de Shopify API | Shopify limita llamadas por segundo; operaciones masivas pueden fallar |

---

## 12. Troubleshooting

| Error | Causa probable | Solución |
|---|---|---|
| `Authentication failed` | Token incorrecto o expirado | Regenerar token en el panel de Shopify |
| `Access denied` | Scope no activado en la app | Añadir el scope en la app y reinstalar |
| `Server not found` | Servidor MCP no registrado o no iniciado | Ejecutar `claude mcp list` y verificar configuración |
| `Rate limit exceeded` | Demasiadas llamadas seguidas | Reducir frecuencia o añadir pausas entre operaciones |
| Claude no ve las herramientas | Servidor no reiniciado | Reiniciar Claude Code tras cambios en `.mcp.json` |

---

## 13. Casos de uso Nebulix

Esta integración encaja con clientes que tengan tienda Shopify y necesiten automatizar operaciones:

- **Tiendas pequeñas con catálogo grande:** automatizar fichas de producto, descripciones y metafields
- **Negocios con stock variable:** monitorizar inventario y generar alertas sin acceder al panel
- **E-commerce en crecimiento:** reporting de ventas, análisis de clientes, detección de tendencias
- **Proyectos de migración:** leer y transformar datos de la tienda antes de migrar a otro sistema
- **Mantenimiento de contenido:** actualizar precios, textos, colecciones estacionales sin intervención manual

---

## Recursos

- Documentación MCP de Claude: https://docs.anthropic.com/es/docs/claude-code/mcp
- Shopify Admin API: https://shopify.dev/docs/api/admin
- Shopify Partner Dashboard (crear apps): https://partners.shopify.com
- Shopify MCP (repositorio oficial): https://github.com/Shopify/shopify-mcp-server
