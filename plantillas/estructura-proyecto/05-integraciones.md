# Integraciones con Servicios Externos

> Documentar cada servicio externo que el proyecto va a usar.
> Para cada uno: qué hace, si el cliente ya tiene cuenta, qué coste tiene y qué necesitamos para integrarlo.

---

## Inventario de integraciones

| Servicio | Función | Cuenta existente | Coste | Estado |
|---|---|---|---|---|
| [COMPLETAR: Ej. Google Calendar] | [Ej. Sincronización de reservas] | Sí / No | Gratuito / [X] €/mes | Pendiente / Configurado |
| [COMPLETAR] | [COMPLETAR] | | | |

---

## Detalle de cada integración

### [COMPLETAR: Nombre del servicio]

- **Función en el proyecto**: [COMPLETAR]
- **Cuenta**: [COMPLETAR: el cliente ya tiene / hay que crear / Nebulix crea en nombre del cliente]
- **Coste**: [COMPLETAR: gratuito / de pago con plan X a X €/mes]
- **Quién lo paga**: [Cliente / Nebulix — indicar si este coste está incluido en el presupuesto del proyecto]
- **Credenciales necesarias**: [COMPLETAR: API key, OAuth, webhook URL...]
- **Limitaciones relevantes**: [COMPLETAR: Ej. "El plan gratuito limita a 100 reservas/mes"]
- **Riesgo**: [COMPLETAR: ¿qué pasa si este servicio falla o cambia sus condiciones?]

---

*(Duplicar el bloque para cada integración)*

---

## Servicios de pago (si aplica)

Si el proyecto procesa pagos, documentar aquí la pasarela elegida:

| Campo | Valor |
|---|---|
| Pasarela de pago | Stripe / PayPal / Redsys / Otra |
| Cuenta del comercio | [COMPLETAR: del cliente o nueva] |
| Comisión por transacción | [COMPLETAR: Ej. Stripe: 1,4% + 0,25€ para tarjetas europeas] |
| ¿Se almacenan datos de tarjeta? | Sí / No — si No, indicar que se delega completamente a la pasarela |
| Cumplimiento PCI DSS | [COMPLETAR: al delegar en Stripe/PayPal, el cumplimiento es de ellos] |

---

## Dependencias críticas

Integraciones cuyo fallo dejaría el sistema inoperativo o con funcionalidades clave rotas:

| Integración | Impacto si falla | Plan de contingencia |
|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR: Ej. "Mostrar mensaje de error claro y email alternativo de contacto"] |
