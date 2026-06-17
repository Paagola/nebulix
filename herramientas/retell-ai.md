# Retell AI — Agentes de Voz con IA

> Plataforma de infraestructura para construir, desplegar y escalar agentes de voz con IA. Permite crear llamadas telefónicas entrantes y salientes totalmente automatizadas con conversación natural en tiempo real.  
> Web: https://www.retellai.com | SOC 2, HIPAA y GDPR compliant

---

## 1. Qué es y por qué lo usamos

Retell AI es la capa de orquestación que une STT (speech-to-text), LLM y TTS (text-to-speech) en una sola plataforma para gestionar llamadas telefónicas con IA. El agente atiende o realiza llamadas de forma autónoma, con interrupciones naturales, latencia ~800ms y soporte para más de 30 idiomas.

**Ventajas para Nebulix:**
- Modelo pay-as-you-go sin plataforma base — se paga solo lo que se usa
- Setup de agentes en minutos desde el dashboard o vía API
- Integración nativa con calendarios (Cal.com), CRMs y webhooks
- Cumplimiento SOC 2 Type 1&2, HIPAA y GDPR desde el primer día
- Constructor de flujos drag-and-drop + control total por API para proyectos avanzados
- Ideal para clientes que quieren automatizar atención al cliente, captación de leads o citas

---

## 2. Cómo funciona

1. Se crea un agente en el dashboard de Retell (o vía API) definiendo personalidad, instrucciones y flujos de conversación
2. Se conecta un número de teléfono (propio o adquirido en la plataforma)
3. El agente puede recibir llamadas entrantes o lanzar campañas de llamadas salientes
4. Durante la llamada, Retell orquesta STT → LLM → TTS con interrupciones en tiempo real
5. Cada llamada queda grabada, transcrita y disponible en el dashboard con analíticas

El proceso completo (habla del usuario → respuesta del agente) ocurre en ~800ms.

---

## 3. Arquitectura modular

Retell permite elegir los proveedores de cada capa o usar los incluidos por defecto:

| Capa | Opciones disponibles |
|---|---|
| **STT** (voz → texto) | Deepgram, OpenAI Whisper |
| **LLM** (cerebro del agente) | GPT-4o, GPT-4o mini, Claude, Gemini |
| **TTS** (texto → voz) | ElevenLabs, OpenAI, PlayHT, Deepgram |
| **Telefonía** | Números propios de Retell, Twilio, SIP propio |

Esta modularidad permite ajustar calidad vs. coste según el caso de uso.

---

## 4. Tipos de agentes

### Agente de respuesta simple (LLM Agent)
El agente más común. Se le da un system prompt con instrucciones y el LLM gestiona toda la conversación de forma libre.

```json
{
  "agent_name": "Recepcionista Nebulix",
  "response_engine": {
    "type": "retell-llm",
    "llm_id": "your_llm_id"
  },
  "voice_id": "11labs-Adrian",
  "language": "es-ES"
}
```

### Agente con flujos (Graph Flow)
Para conversaciones estructuradas con bifurcaciones, validaciones y acciones condicionales. Se construye visualmente en el dashboard.

### Agente personalizado (Custom LLM)
Para integrar el LLM propio del cliente. Retell actúa solo como capa de telefonía y latencia, el LLM es externo.

```python
# Webhook que recibe Retell y devuelve la respuesta del LLM propio
@app.post("/retell-webhook")
async def retell_webhook(request: Request):
    data = await request.json()
    # Procesar con tu LLM
    response = my_llm.process(data["transcript"])
    return {"response": response}
```

---

## 5. Integración vía API

```bash
npm install retell-sdk
```

```typescript
import Retell from "retell-sdk";

const client = new Retell({ apiKey: process.env.RETELL_API_KEY });

// Crear llamada saliente
const call = await client.call.createPhoneCall({
  from_number: "+34612345678",
  to_number: "+34698765432",
  override_agent_id: "your_agent_id",
});

// Escuchar eventos en tiempo real (WebSocket)
client.on("call_started", (data) => console.log("Llamada iniciada:", data));
client.on("call_ended", (data) => console.log("Llamada finalizada:", data));
```

---

## 6. Funciones built-in del agente

Los agentes de Retell pueden ejecutar acciones durante la llamada:

| Función | Descripción |
|---|---|
| **Booking (Cal.com)** | Consultar disponibilidad y crear citas en tiempo real |
| **Transfer call** | Transferir la llamada a un humano si el agente no puede resolver |
| **End call** | Terminar la llamada cuando se complete el objetivo |
| **Custom function** | Llamar a cualquier endpoint externo (API del cliente, CRM, etc.) |
| **Check availability** | Consultar horarios antes de proponer cita |
| **Send SMS** | Enviar SMS de confirmación tras la llamada |

---

## 7. Integraciones principales

| Integración | Uso |
|---|---|
| **Cal.com** | Booking de citas nativo durante la llamada |
| **Zapier / Make** | Conectar con cualquier CRM o herramienta externa |
| **Twilio** | Usar números y telefonía propios del cliente |
| **HubSpot / Salesforce** | Registrar llamadas y datos del lead automáticamente |
| **Webhooks** | Eventos en tiempo real (inicio, fin, transcripción) |

---

## 8. Precios

Retell usa modelo **pay-as-you-go sin cuota mensual fija**:

| Componente | Coste |
|---|---|
| **Agente de voz IA** | desde $0.07/min |
| **Agente de chat** | desde $0.002/mensaje |
| **Créditos iniciales gratis** | $10 (~60 min de llamadas) |
| **Llamadas concurrentes** | 20 gratuitas incluidas |
| **Knowledge Bases** | 10 gratuitas incluidas |
| **Números de teléfono** | $2/mes por número |
| **Voces ElevenLabs** | incluidas en el per-min |
| **Plan Enterprise** | desde $3.000/mes, precio/min desde $0.05 |

**Importante:** El coste final real oscila entre $0.07 y $0.15/min dependiendo del LLM y voz elegidos. Es uno de los precios más competitivos del mercado.

---

## 9. Dashboard y analíticas

Desde el dashboard de Retell se gestiona todo:

- Crear y configurar agentes (visual + JSON)
- Ver historial de llamadas con grabación y transcripción completa
- Analíticas de duración, resultado, sentiment del usuario
- Configurar números de teléfono y campañas salientes
- Simulation testing para probar el agente antes de publicar
- Logs en tiempo real de cada llamada

---

## 10. Cuándo usar Retell vs alternativas

| Situación | Recomendación |
|---|---|
| Cliente necesita agente de voz con control técnico | **Retell AI** |
| Equipo no técnico, setup rápido sin código | **Synthflow** |
| Máxima customización del LLM, equipo dev experimentado | **Vapi** |
| Volumen alto con precio mínimo por minuto | **Retell Enterprise** |
| Solo un formulario de contacto web | **Formspree** (no voice) |

---

## 11. Flujo de trabajo en Nebulix

### Desplegar un agente de atención al cliente
1. Crear cuenta en retellai.com y obtener API key
2. En el dashboard → Agents → Create Agent → elegir tipo LLM Agent
3. Configurar system prompt con el rol, tono y límites del agente
4. Añadir funciones: transfer_call (número del cliente real), end_call
5. Asignar número de teléfono (comprar en Retell o importar Twilio)
6. Activar simulation testing y hacer 5-10 llamadas de prueba
7. Conectar webhook al CRM del cliente para registrar leads
8. Publicar y monitorizar desde el dashboard

### Campaña de llamadas salientes
1. Preparar lista de teléfonos en CSV
2. En dashboard → Batches → importar lista
3. Configurar el agente con el script de captación
4. Programar la campaña (horario, reintentos)
5. Exportar resultados con transcripciones a Google Sheets

---

## Recursos

- Web: https://www.retellai.com
- Documentación: https://docs.retellai.com
- SDK Node.js: https://github.com/RetellAI/retell-typescript-sdk
- SDK Python: https://github.com/RetellAI/retell-python-sdk
- Dashboard: https://beta.retellai.com
