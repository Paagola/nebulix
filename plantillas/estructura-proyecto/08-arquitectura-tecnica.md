# Arquitectura Técnica

> Completar después de los archivos de funcionalidades e integraciones, antes de desarrollar.
> Este archivo define las decisiones técnicas que guiarán todo el desarrollo.

---

## Stack tecnológico elegido

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend | [COMPLETAR: Ej. HTML/CSS/JS vanilla, React, Next.js] | [COMPLETAR: por qué esta elección para este proyecto] |
| Backend | [COMPLETAR: Ej. Node.js + Express, Python + FastAPI, sin backend] | [COMPLETAR] |
| Base de datos | [COMPLETAR: Ej. PostgreSQL, MySQL, sin base de datos] | [COMPLETAR] |
| Autenticación | [COMPLETAR: Ej. JWT, sesiones, Supabase Auth] | [COMPLETAR] |
| Hosting | [COMPLETAR: Ej. VPS en Hetzner, Vercel, Netlify] | [COMPLETAR] |
| Automatizaciones | [COMPLETAR: Ej. n8n self-hosted, n8n cloud] | [COMPLETAR] |
| Email transaccional | [COMPLETAR: Ej. Resend, SendGrid] | [COMPLETAR] |

---

## Estructura de carpetas del proyecto

```
[COMPLETAR: representar aquí la estructura de carpetas del proyecto real]

proyecto/
├── ...
```

---

## Diagrama de flujo de datos

> Describir (o diagramar con ASCII) cómo fluye la información entre las partes del sistema.

```
[COMPLETAR: Ej.
Usuario → Formulario web → Backend API → Base de datos
                                       → Email (Resend)
                                       → n8n (automatización)
                       ← Respuesta confirmación
]
```

---

## Modelo de datos

> Describir las entidades principales del sistema y sus relaciones.

### [COMPLETAR: Nombre de la entidad — Ej. "Reserva"]

| Campo | Tipo | Descripción | Obligatorio |
|---|---|---|---|
| id | UUID | Identificador único | Sí |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [Sí/No] |

---

## Variables de entorno necesarias

> Listar todas las variables de entorno que el proyecto necesita. No poner los valores aquí — solo los nombres y para qué sirven.

```env
# Base de datos
DATABASE_URL=            # URL de conexión a la base de datos

# Autenticación
JWT_SECRET=              # Secret para firmar tokens JWT

# Email
RESEND_API_KEY=          # API key de Resend para emails transaccionales

# [COMPLETAR: otras variables]
```

---

## Decisiones técnicas relevantes

> Documentar aquí cualquier decisión de arquitectura no obvia y su justificación.
> Esto ayuda a entender por qué el sistema está construido de una manera y no de otra.

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| [COMPLETAR: Ej. Usar JWT en lugar de sesiones] | [Ej. Sesiones en servidor] | [Ej. El cliente requiere despliegue sin estado] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

---

## Limitaciones y deuda técnica conocida

> Si hay alguna decisión técnica tomada por restricciones de tiempo o presupuesto que no es ideal, documentarla aquí.

- [COMPLETAR: Ej. "El panel de administración no tiene paginación en la versión inicial — a implementar en fase 2"]
- [COMPLETAR]
