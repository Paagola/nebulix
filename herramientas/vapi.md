# Vapi — Infraestructura de Voz para Desarrolladores

> Plataforma API-first para construir agentes de voz con IA. La opción más flexible y técnica del mercado: control total sobre cada componente (STT, LLM, TTS) pero requiere equipo de desarrollo.  
> Web: https://vapi.ai | HIPAA disponible (addon)

---

## 1. Qué es y por qué lo usamos

Vapi es literalmente la "fontanería" de la voz IA: no es un producto listo para usar, es una capa de infraestructura que conecta tu sistema de telefonía con tu LLM y tus voces. Todo es configurable vía API, lo que lo hace el más potente del mercado pero también el más exigente técnicamente.

**Cuándo tiene sentido para Nebulix:**
- Proyectos donde el cliente ya tiene su propio LLM o lógica de negocio compleja
- Cuando se necesita control total sobre cada proveedor (voz, STT, LLM)
- Integraciones muy customizadas que los builders visuales no permiten
- Clientes tech que quieren la solución más eficiente a escala
- Prototipado rápido con el Flow Studio para demos

**Cuándo NO usarlo:**
- Cliente sin equipo técnico → usar Synthflow
- Proyecto pequeño sin necesidad de customización → usar Retell AI
- Presupuesto ajustado → los costes reales son más altos de lo que parece

---

## 2. Cómo funciona

Vapi actúa como orquestador entre tres sistemas externos que tú eliges y configuras:

```
Usuario habla → [Telefonía] → Vapi → [STT] → texto → [LLM] → respuesta → [TTS] → voz → Usuario
```

El coste de plataforma ($0.05/min) es solo la capa de orquestación. El coste real incluye todos los proveedores conectados.

---

## 3. Arquitectura y proveedores

Vapi permite "traer tus propios proveedores" (BYOK — Bring Your Own Keys):

| Capa | Proveedores soportados |
|---|---|
| **STT** | Deepgram, AssemblyAI, Gladia, Talkscriber |
| **LLM** | OpenAI (GPT-4o, o1), Anthropic (Claude), Google (Gemini), Mistral, Llama |
| **TTS** | ElevenLabs, Azure, PlayHT, OpenAI TTS, Deepgram Aura, Cartesia |
| **Telefonía** | Twilio, Vonage, SIP propio, números nativos Vapi |

Esta arquitectura da control total pero implica gestionar y pagar varias facturas separadas.

---

## 4. Integración principal

```bash
npm install @vapi-ai/server-sdk
# o para web
npm install @vapi-ai/web
```

### Llamada de voz vía web (en-browser)
```typescript
import Vapi from "@vapi-ai/web";

const vapi = new Vapi("your-public-key");

// Iniciar llamada con un asistente
await vapi.start({
  model: {
    provider: "openai",
    model: "gpt-4o",
    messages: [{ role: "system", content: "Eres un asistente de ventas de Nebulix..." }],
  },
  voice: {
    provider: "11labs",
    voiceId: "your-voice-id",
  },
});

// Eventos de la llamada
vapi.on("call-start", () => console.log("Llamada iniciada"));
vapi.on("call-end", () => console.log("Llamada finalizada"));
vapi.on("message", (msg) => console.log("Mensaje:", msg));
```

### Llamada telefónica saliente (servidor)
```typescript
import VapiClient from "@vapi-ai/server-sdk";

const client = new VapiClient({ token: process.env.VAPI_API_KEY });

const call = await client.calls.create({
  phoneNumberId: "your-phone-number-id",
  customer: { number: "+34698765432" },
  assistantId: "your-assistant-id",
});
```

---

## 5. Herramientas (Tools) del agente

Los agentes de Vapi pueden llamar a funciones externas durante la conversación:

```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "bookAppointment",
        "description": "Reservar una cita cuando el usuario confirme",
        "parameters": {
          "type": "object",
          "properties": {
            "date": { "type": "string", "description": "Fecha de la cita" },
            "name": { "type": "string", "description": "Nombre del cliente" }
          }
        }
      },
      "server": { "url": "https://tu-api.com/book-appointment" }
    }
  ]
}
```

Cuando el agente decide llamar a `bookAppointment`, Vapi hace un POST al servidor con los argumentos y espera la respuesta antes de continuar la conversación.

---

## 6. Flow Studio (builder visual)

Vapi tiene un constructor visual para flujos conversacionales simples:

- Crear nodos de conversación con bifurcaciones condicionales
- Útil para demos y prototipos rápidos
- Limitado para lógica compleja (sin manejo avanzado de variables, sin validaciones)
- Para flujos complejos, se trabaja directamente con la API

---

## 7. Webhooks y eventos

```typescript
// Configurar webhook para recibir eventos de Vapi
app.post("/vapi-webhook", async (req, res) => {
  const { type, call, message } = req.body;

  switch (type) {
    case "call-started":
      console.log("Llamada iniciada:", call.id);
      break;
    case "call-ended":
      // Guardar transcripción, duración, resultado
      await saveCallToDb(call);
      break;
    case "tool-calls":
      // Ejecutar función solicitada por el agente
      const result = await executeFunction(message.toolCalls[0]);
      res.json({ results: [{ toolCallId: message.toolCalls[0].id, result }] });
      return;
  }

  res.sendStatus(200);
});
```

---

## 8. Precios (ojo con los costes reales)

Vapi tiene uno de los precios más engañosos del sector. El $0.05/min es solo la capa de orquestación:

| Componente | Coste estimado |
|---|---|
| **Plataforma Vapi** | $0.05/min |
| **STT** (Deepgram Nova) | ~$0.01/min |
| **LLM** (GPT-4o mini) | ~$0.02/min |
| **TTS** (PlayHT) | ~$0.05/min |
| **Telefonía** (Twilio) | ~$0.01/min |
| **Total básico estimado** | **~$0.14–$0.15/min** |
| **Total con ElevenLabs + Claude** | **~$0.25–$0.33/min** |

Costes adicionales a tener en cuenta:
- HIPAA compliance: **$1.000/mes adicional**
- Líneas concurrentes extra: **por encima de las incluidas, coste adicional**
- Plan Enterprise: **$40.000–$70.000/año**

**Para presupuestar proyectos:** usar siempre **$0.20/min como estimación conservadora** hasta conocer el stack exacto del cliente.

---

## 9. Cuándo usar Vapi vs alternativas

| Situación | Recomendación |
|---|---|
| Cliente con LLM propio o lógica muy custom | **Vapi** |
| Máximo control técnico, equipo dev disponible | **Vapi** |
| Cliente sin equipo técnico | **Synthflow** |
| Balance control/facilidad, precio competitivo | **Retell AI** |
| Solo prototipo o demo rápida | **Vapi Free Tier** |
| Alto volumen con costes predecibles | **Retell Enterprise** |

---

## 10. Flujo de trabajo en Nebulix

### Setup de proyecto con Vapi
1. Crear cuenta en vapi.ai → obtener API key pública y privada
2. Crear asistente en el dashboard o vía API con model, voice y system prompt
3. Adquirir número de teléfono en Vapi o conectar Twilio del cliente
4. Desarrollar backend para gestionar webhooks (tool calls, eventos)
5. Implementar el cliente web si se necesita llamada desde el navegador
6. Configurar logging y monitorización (Vapi tiene analíticas básicas)
7. Probar con el simulador del dashboard antes de poner en producción

### Integrar en proyecto Astro/Next.js
```typescript
// components/VoiceButton.tsx
"use client";
import Vapi from "@vapi-ai/web";
import { useState } from "react";

const vapi = new Vapi(process.env.NEXT_PUBLIC_VAPI_KEY!);

export default function VoiceButton() {
  const [active, setActive] = useState(false);

  const toggle = async () => {
    if (active) {
      vapi.stop();
    } else {
      await vapi.start(process.env.NEXT_PUBLIC_VAPI_ASSISTANT_ID!);
    }
    setActive(!active);
  };

  return (
    <button onClick={toggle}>
      {active ? "Terminar llamada" : "Hablar con el asistente"}
    </button>
  );
}
```

---

## Recursos

- Web: https://vapi.ai
- Documentación: https://docs.vapi.ai
- SDK Web: https://github.com/VapiAI/vapi-web
- SDK Server: https://github.com/VapiAI/server-sdk-typescript
- Dashboard: https://dashboard.vapi.ai
