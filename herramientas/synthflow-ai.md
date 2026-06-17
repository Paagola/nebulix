# Synthflow AI — Agentes de Voz sin Código

> Plataforma no-code para crear y desplegar agentes de voz con IA mediante un builder visual drag-and-drop. La opción más accesible del mercado para clientes sin equipo técnico.  
> Web: https://synthflow.ai | Fundada en 2023, Serie A $20M (2025) | HQ Berlín

---

## 1. Qué es y por qué lo usamos

Synthflow es el camino más rápido para tener un agente de voz con IA en producción: sin escribir código, sin configurar Twilio, sin gestionar API keys de LLMs. Todo se configura desde un builder visual y la telefonía va incluida.

**Ventajas para Nebulix:**
- Setup de un agente funcional en menos de 30 minutos sin código
- Telefonía incluida (vía Twilio gestionado por Synthflow) — sin configurar nada externo
- Voces ElevenLabs Turbo v2 por defecto — calidad premium desde el primer día
- Plan Agency con white-label completo: branding propio, subaccounts, dominio personalizado
- Ideal para vender agentes de voz a clientes que no tienen equipo técnico
- Soporte multilingüe (50+ idiomas incluidos)

**Cuándo tiene más sentido usarlo:**
- Cliente quiere IA de voz pero no tiene desarrolladores
- Proyecto de agencia donde se revende el servicio bajo marca propia
- Demos y MVPs rápidos para validar con el cliente antes de desarrollar

---

## 2. Cómo funciona

1. Se crea un agente en el dashboard con el builder visual (drag-and-drop)
2. Se define el flujo de conversación: nodos, bifurcaciones, condiciones
3. Se configura la voz, idioma y personalidad desde la interfaz
4. Se asigna un número de teléfono (incluido en el plan o SIP propio)
5. El agente ya puede recibir/realizar llamadas — sin despliegue técnico

La telefonía va gestionada por Synthflow vía Twilio. Se puede traer el Twilio propio (BYO) para ahorrar el coste de telefonía.

---

## 3. Builder visual

El punto fuerte de Synthflow es su constructor de flujos conversacionales:

| Elemento | Descripción |
|---|---|
| **Nodos de conversación** | Bloques con el mensaje del agente y condiciones de salida |
| **Bifurcaciones condicionales** | Rutas distintas según la respuesta del usuario |
| **Nodo de acción** | Llamada a API externa en mitad de la conversación |
| **Nodo de transferencia** | Transferir a humano si el caso lo requiere |
| **Nodo de fin** | Cerrar la llamada con un mensaje de despedida |

Para flujos estructurados (reservas, soporte de nivel 1, encuestas) es una herramienta muy potente. Para conversaciones muy abiertas o que se salgan del script, el agente pierde contexto más fácilmente que en plataformas como Retell.

---

## 4. Integraciones nativas

Synthflow conecta con herramientas externas sin código adicional:

| Integración | Uso |
|---|---|
| **HubSpot** | Registrar leads y llamadas automáticamente en el CRM |
| **Salesforce** | Sincronizar datos de llamadas con el pipeline de ventas |
| **Calendly / Cal.com** | Reservar citas durante la llamada |
| **Google Sheets** | Registrar resultados de llamadas en una hoja |
| **Zapier / Make** | Conectar con cualquier herramienta vía automatización |
| **GoHighLevel** | CRM y automatizaciones para agencias |
| **Stripe** | Pagos y cobros integrados en la conversación |
| **Webhooks** | Enviar datos a cualquier endpoint externo |

---

## 5. White-label (Plan Agency)

El plan Agency de Synthflow es uno de los más completos del mercado para agencias:

- **Dominio personalizado:** el cliente accede a la plataforma con tu dominio
- **Branding propio:** logo, colores, nombre de la empresa
- **Subaccounts:** gestionar múltiples clientes desde un panel central
- **Control de features:** decidir qué funciones ve cada cliente
- **Rebilling vía Stripe:** cobrar directamente a los clientes por el uso sin gestionar facturas de Synthflow
- **Feature flags:** ocultar funciones avanzadas a clientes que no las necesitan

Esto permite a Nebulix ofrecer agentes de voz como servicio propio sin que el cliente sepa que usa Synthflow.

---

## 6. Precios

Synthflow tiene planes mensuales con minutos incluidos, más costes adicionales de BYOK:

### Planes base (incluyen telefonía gestionada)

| Plan | Precio/mes | Minutos incluidos | Coste aprox/min |
|---|---|---|---|
| **Starter** | $29 | 50 min | ~$0.58/min |
| **Pro** | $99 | 200 min | ~$0.50/min |
| **Growth** | $449 | 1.000 min | ~$0.45/min |
| **Agency** | $899 | 2.000 min | ~$0.45/min |
| **Enterprise** | Contactar | Personalizado | Negociable |

### Costes adicionales (BYOK)

Los planes base no incluyen los proveedores de IA. Se suma:

| Componente | Coste estimado |
|---|---|
| **Telefonía (Twilio gestionado)** | $0.02/min |
| **Telefonía (BYO Twilio)** | $0.00/min |
| **LLM** (GPT-4o mini) | ~$0.02–$0.04/min |
| **TTS** (ElevenLabs Turbo, incluido en algunos planes) | ~$0.03–$0.08/min |
| **Extra real total estimado** | +$0.07–$0.16/min sobre el plan |

**Nota importante:** El plan Agency con BYOK puede costar $1.600–$2.000/mes en operación real. Es la opción más cara por minuto del mercado, pero la más fácil de escalar sin equipo técnico.

---

## 7. Comparativa de costes reales vs. competidores

| Plataforma | Coste real estimado/min | Perfil |
|---|---|---|
| **Retell AI** | $0.07–$0.15 | Balance técnico/accesible |
| **Vapi** | $0.14–$0.33 | Máxima customización |
| **Synthflow** | $0.45–$0.65 | Más caro pero sin código |

Synthflow es 3-6x más caro por minuto que Retell, pero requiere cero desarrollo. La decisión es coste de plataforma vs. coste de desarrollo.

---

## 8. Limitaciones a tener en cuenta

- **Solo voz:** no tiene chat web ni WhatsApp nativos — para otros canales se necesita otra herramienta
- **Conversaciones fuera de script:** si el usuario se desvía mucho, el agente pierde el hilo con más facilidad que en Retell
- **Latencia:** ~500–800ms (ligeramente mayor que Vapi, que va a 300–500ms)
- **Soporte:** algunos usuarios reportan tiempos de respuesta lentos en soporte técnico
- **BYOK obligatorio** para producción real — los planes base solos no cubren el LLM ni la voz

---

## 9. Cuándo usar Synthflow vs alternativas

| Situación | Recomendación |
|---|---|
| Cliente sin equipo técnico, setup inmediato | **Synthflow** |
| Nebulix quiere revender agentes de voz con marca propia | **Synthflow Agency** |
| Cliente con dev team, necesita control del LLM | **Retell AI o Vapi** |
| Presupuesto ajustado, volumen alto de llamadas | **Retell AI** |
| Máxima customización técnica | **Vapi** |

---

## 10. Flujo de trabajo en Nebulix

### Desplegar agente para cliente sin equipo técnico
1. Crear cuenta en synthflow.ai (o usar subaccount de Nebulix Agency)
2. Dashboard → Create Agent → elegir tipo (Inbound / Outbound)
3. Configurar el flujo en el builder visual: nodos de conversación, bifurcaciones
4. Seleccionar voz (ElevenLabs Turbo v2 recomendado), idioma (es-ES)
5. Conectar integraciones: CRM del cliente, calendario, webhook
6. Asignar número de teléfono (adquirir en Synthflow o portabilidad)
7. Probar en el panel de testing antes de publicar
8. Entregar acceso al cliente con manual de uso básico

### White-label para proyecto de agencia
1. Activar plan Agency en Synthflow
2. Configurar dominio personalizado (ej: `voz.nebulix.es`)
3. Subir logo y colores de Nebulix
4. Crear subaccount por cada cliente
5. Configurar rebilling vía Stripe para cobrar márgenes automáticamente
6. Cada cliente gestiona su agente desde el panel sin saber que usa Synthflow

---

## Recursos

- Web: https://synthflow.ai
- Documentación: https://docs.synthflow.ai
- Precios actualizados: https://synthflow.ai/pricing
- Dashboard: https://app.synthflow.ai
- Blog comparativas: https://synthflow.ai/blog
