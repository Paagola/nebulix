# Cumplimiento Legal del Proyecto

> Completar este archivo en la fase de definición, antes de diseñar el sistema.
> Los requisitos legales deben implementarse desde el principio, no añadirse al final.
> En caso de duda, consultar `metodologia/cumplimiento-legal.md`.

---

## Checklist de normativas aplicables

Marcar las que aplican a este proyecto:

- [ ] **RGPD** — El proyecto recoge o trata datos personales de usuarios
- [ ] **LSSI** — El proyecto tiene actividad comercial o presta servicios en línea
- [ ] **Ley de Cookies** — El proyecto usa cookies no esenciales (analítica, publicidad)
- [ ] **Ley de Consumidores (LGDCU)** — El proyecto vende productos o servicios online
- [ ] **RGPD Art. 9 (datos especiales)** — El proyecto maneja datos de salud, origen étnico, creencias, etc.
- [ ] **Reglamento de IA (UE)** — El proyecto incorpora sistemas de IA que interactúan con usuarios

---

## Documentos legales necesarios en la web

| Documento | Obligatorio | Estado | URL |
|---|---|---|---|
| Aviso legal | Sí (LSSI) | Pendiente / Implementado | /aviso-legal |
| Política de privacidad | Sí (RGPD) | Pendiente / Implementado | /privacidad |
| Política de cookies | Si usa cookies no esenciales | Pendiente / Implementado | /cookies |
| Condiciones generales de venta | Si vende productos/servicios | Pendiente / Implementado | /condiciones |
| Política de devoluciones | Si vende productos online | Pendiente / Implementado | /devoluciones |

---

## RGPD — Si aplica

### Datos personales recogidos en este proyecto

| Dato | Finalidad | Base legal | Tiempo de retención |
|---|---|---|---|
| [COMPLETAR: Ej. Email] | [Ej. Envío de confirmación de reserva] | [Ej. Ejecución de contrato] | [Ej. 2 años tras última actividad] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

**Bases legales posibles**: consentimiento del usuario / ejecución de contrato / interés legítimo / obligación legal

### Derechos del usuario que deben poder ejercerse
- [ ] Derecho de acceso (saber qué datos se tienen)
- [ ] Derecho de rectificación
- [ ] Derecho de supresión ("derecho al olvido")
- [ ] Derecho de oposición
- [ ] Email de contacto para ejercer derechos: [COMPLETAR]

### Consentimientos a implementar en el sistema
- [ ] Checkbox de aceptación de política de privacidad en formularios (no premarcado)
- [ ] Banner de cookies con opción de aceptar / rechazar (si aplica)
- [ ] Doble opt-in para suscripciones a newsletter (si aplica)

---

## Cookies — Si aplica

| Cookie | Tipo | Finalidad | ¿Requiere consentimiento? |
|---|---|---|---|
| [COMPLETAR: Ej. _ga (Google Analytics)] | Analítica | [COMPLETAR] | Sí |
| [COMPLETAR: Ej. session_id] | Técnica / esencial | Mantener sesión | No |
| [COMPLETAR] | | | |

**Tipos**: Técnica/esencial (no requiere consentimiento) / Analítica / Publicidad / Terceros

---

## Comercio electrónico — Si aplica

- [ ] Precio con IVA visible antes de finalizar el pago
- [ ] Proceso de compra con confirmación explícita ("botón de pago obligatorio")
- [ ] Email de confirmación de pedido automático
- [ ] Política de devoluciones visible y accesible (derecho de desistimiento 14 días)
- [ ] Datos del vendedor visibles (NIF, dirección, email de contacto)

---

## Notas específicas de este proyecto

[COMPLETAR: cualquier aspecto legal particular que no esté cubierto en los apartados anteriores]
