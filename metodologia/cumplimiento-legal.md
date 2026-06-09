# Cumplimiento Legal

## Por qué documentamos la legislación

Cada proyecto puede implicar obligaciones legales distintas según el tipo de datos que maneja, las funcionalidades que ofrece y el sector del cliente. Identificar estas obligaciones en la fase de definición permite incorporar los requisitos legales al diseño, no añadirlos como parche al final.

---

## Normativa general aplicable en España / UE

### RGPD — Reglamento General de Protección de Datos (UE 2016/679)
Aplica a cualquier proyecto que recoja o trate datos personales de usuarios (nombre, email, teléfono, etc.).

**Obligaciones habituales:**
- Aviso legal visible en la web
- Política de privacidad detallada (quién recoge los datos, para qué, cuánto tiempo, con quién se comparten)
- Consentimiento explícito antes de recoger datos (formularios con checkbox no premarcado)
- Derecho del usuario a acceder, rectificar y eliminar sus datos
- Registro de actividades de tratamiento (si aplica)
- Notificación de brechas de seguridad en menos de 72h a la AEPD

### LSSI — Ley de Servicios de la Sociedad de la Información
Aplica a cualquier web con actividad comercial o que preste servicios en línea.

**Obligaciones:**
- Aviso legal con datos identificativos del titular (nombre/razón social, NIF, domicilio, email de contacto)
- Información sobre el proceso de contratación (si hay comercio electrónico)
- Condiciones generales de venta accesibles antes de la compra

### Ley de Cookies (directiva ePrivacy + RGPD)
Aplica a cualquier web que use cookies de análisis, publicidad o terceros.

**Obligaciones:**
- Banner de cookies visible en el primer acceso
- El usuario debe poder aceptar o rechazar cookies no esenciales
- Acceso a la política de cookies con información detallada
- No instalar cookies no esenciales antes del consentimiento

---

## Normativa específica por tipo de proyecto

### E-commerce (tiendas online)
- **LSSI Art. 27**: información precontractual obligatoria antes de la compra
- **RDL 1/2007 (LGDCU)**: derecho de desistimiento de 14 días para compras online
- **Directiva 2019/771**: garantías en la venta de productos digitales
- Obligación de mostrar precio total (con IVA) antes de finalizar el pedido
- Política de devoluciones visible y accesible

### Sistemas de reservas y citas
- Los datos de citas pueden incluir información de salud (en clínicas): sujeto a tratamiento especial bajo RGPD Art. 9
- Consentimiento explícito para el tratamiento de datos de salud
- Política de cancelación claramente documentada

### Chatbots y automatizaciones con IA
- El usuario debe saber que está interactuando con una IA (no puede hacerse pasar por humano sin avisar)
- Si el chatbot recoge datos personales, aplica RGPD completo
- Transparencia sobre qué datos se procesan y cómo

### Aplicaciones móviles
- Política de privacidad obligatoria para publicación en Google Play y App Store
- Notificaciones push: requieren consentimiento explícito del usuario
- Si se geolocaliza al usuario: consentimiento explícito y justificación de uso

---

## Checklist legal por proyecto

Al inicio de cada proyecto se rellena un checklist que determina qué normativas aplican:

- [ ] ¿Recoge datos personales? → RGPD
- [ ] ¿Tiene actividad comercial en línea? → LSSI
- [ ] ¿Usa cookies de análisis o terceros? → Ley de Cookies
- [ ] ¿Vende productos o servicios online? → Ley de Consumidores
- [ ] ¿Maneja datos de salud? → RGPD Art. 9 (categoría especial)
- [ ] ¿Tiene chatbot o IA conversacional? → Transparencia IA
- [ ] ¿Tiene app móvil? → Políticas de tiendas + RGPD

---

## Recursos de referencia

- [AEPD — Agencia Española de Protección de Datos](https://www.aepd.es)
- [BOE — LSSI](https://www.boe.es/buscar/act.php?id=BOE-A-2002-13758)
- [Texto RGPD en español](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A32016R0679)

---

*Este documento es orientativo. Para proyectos con requisitos legales complejos se recomienda consultar con un asesor jurídico especializado.*
