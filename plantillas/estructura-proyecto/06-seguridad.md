# Requisitos de Seguridad

> Completar este archivo ANTES de diseñar la arquitectura técnica.
> Los requisitos de seguridad deben influir en las decisiones de diseño, no añadirse al final.

---

## Clasificación de datos del proyecto

### Datos personales que se manejarán
*(Marcar los que apliquen y especificar para qué se usan)*

- [ ] Nombre y apellidos — uso: [COMPLETAR]
- [ ] Email — uso: [COMPLETAR]
- [ ] Teléfono — uso: [COMPLETAR]
- [ ] Dirección postal — uso: [COMPLETAR]
- [ ] Datos de pago (tarjeta, cuenta bancaria) — uso: [COMPLETAR]
- [ ] Datos de salud — uso: [COMPLETAR] *(categoría especial RGPD)*
- [ ] Imágenes o fotos de personas — uso: [COMPLETAR]
- [ ] Historial de compras / comportamiento — uso: [COMPLETAR]
- [ ] Otros: [COMPLETAR]

### Datos sensibles del negocio
- [ ] Credenciales de acceso al panel de administración
- [ ] Datos financieros del negocio
- [ ] Información de proveedores
- [ ] Otros: [COMPLETAR]

---

## Requisitos de autenticación

| Área protegida | Tipo de usuario | Método de acceso | Requisitos de contraseña |
|---|---|---|---|
| Panel de administración | Administrador | [Email + contraseña / Google OAuth] | Mínimo [X] caracteres, mayúsculas, números |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

- [ ] ¿Se necesita doble factor de autenticación (2FA)? [Sí / No — justificar]
- [ ] ¿Bloqueo tras intentos fallidos? [X] intentos → bloqueo de [X] minutos
- [ ] ¿Expiración de sesión? Sesión expira tras [X] minutos de inactividad

---

## Requisitos de cifrado y transporte

- [ ] HTTPS obligatorio en todas las páginas (certificado SSL/TLS)
- [ ] Versión mínima de TLS: 1.2
- [ ] Contraseñas almacenadas con hash seguro (bcrypt / Argon2) — **nunca en texto plano**
- [ ] Tokens de sesión firmados (JWT con secret seguro o sesiones en servidor)
- [ ] Datos de pago: [COMPLETAR — ¿se almacenan? Si no, indicar que se delegan a Stripe/PayPal]

---

## Protección de formularios y entradas

- [ ] Validación de entradas en servidor (no solo en cliente)
- [ ] Sanitización de inputs para prevenir XSS
- [ ] Queries a base de datos parametrizadas (prevención de SQL injection)
- [ ] Protección CSRF en formularios de mutación (POST, PUT, DELETE)
- [ ] reCAPTCHA v3 en: [COMPLETAR: formularios de contacto, registro, login]
- [ ] Rate limiting en endpoints sensibles: login ([X] req/min), formularios ([X] req/min)

---

## Cabeceras de seguridad HTTP

Configurar en el servidor:
- [ ] `Content-Security-Policy` (CSP)
- [ ] `X-Frame-Options: DENY`
- [ ] `X-Content-Type-Options: nosniff`
- [ ] `Referrer-Policy: strict-origin-when-cross-origin`
- [ ] `Permissions-Policy` (desactivar APIs no usadas)

---

## Gestión de credenciales y secretos

- [ ] Variables de entorno para todas las claves API y credenciales (nunca en el código)
- [ ] Archivo `.env` en `.gitignore` — nunca subir al repositorio
- [ ] Las claves de producción solo las conoce el equipo de Nebulix + el cliente
- [ ] Documentar qué credenciales existen y cómo se gestionan en `06-credenciales-registro.md` *(documento privado, no en el repo)*

---

## Backups y recuperación

- [ ] Frecuencia de backup de base de datos: [diario / semanal]
- [ ] Retención de backups: [X] días
- [ ] Dónde se almacenan los backups: [COMPLETAR]
- [ ] ¿Se ha probado la restauración? [Sí / No — obligatorio probarlo antes de la entrega]

---

## Dependencias y actualizaciones

- [ ] Auditoría de vulnerabilidades en dependencias antes de la entrega (`npm audit` / equivalente)
- [ ] Sin dependencias con vulnerabilidades conocidas de severidad alta o crítica
- [ ] Documentar la estrategia de actualización de dependencias para el mantenimiento posterior

---

## Notas específicas de este proyecto

[COMPLETAR: cualquier requisito de seguridad particular de este cliente o proyecto que no esté cubierto arriba]
