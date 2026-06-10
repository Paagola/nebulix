# Raiola Networks — Especificaciones para Nebulix

> Proveedor de hosting y dominios español. El que usamos en Nebulix para alojar webs de clientes.  
> Web: https://raiolanetworks.es | Soporte 24/7 en español por teléfono y WhatsApp

---

## 1. Por qué Raiola para Nebulix

- Soporte técnico humano 24/7 en español (teléfono y WhatsApp) — si la web de un cliente cae un domingo a las 23:00, hay alguien al otro lado
- Migraciones gratuitas: ellos mueven archivos, base de datos, emails y SSL desde cualquier proveedor en 24-48h
- Servidores en España (Madrid y Lugo) — TTFB notablemente mejor para webs dirigidas a público español
- Stack moderno: NVMe + LiteSpeed + PHP 8.3 — aguanta WooCommerce sin necesidad de configuración extra
- Backups diarios automáticos incluidos en todos los planes (JetBackup)
- Dominio gratis el primer año con cualquier plan anual

---

## 2. Tipos de hosting disponibles

### Hosting Compartido
Para webs corporativas, blogs y landings sencillas. Varios planes según número de dominios y espacio necesario.

| Plan | Dominios | Espacio | Correos | RAM | Precio aprox. |
|---|---|---|---|---|---|
| Inicio | 1-2 | 5-10 GB | 10 | básica | ~5,95-8,95 €/mes |
| Base | hasta 5 | 10-15 GB | 20 | media | ~9,95 €/mes |
| Profesional | hasta 15 | 15-20 GB | 30 | media-alta | ~19,95 €/mes |
| Pro SSD | hasta 30 | 30 GB | 50 | 1024 MB | ~29,95 €/mes |

Todos incluyen: SSL gratis, bases de datos ilimitadas, cuentas FTP ilimitadas, subdominios ilimitados, CloudLinux, cPanel.

### Hosting WordPress Optimizado
El más recomendado para webs de clientes con WordPress o WooCommerce.

- LiteSpeed con caching automático preconfigurado
- JetBackup con copias diarias
- PHP 8.3 con OPcache + JIT
- WordPress preinstalado opcional en el proceso de compra
- WordPress Multisite compatible (varios sitios en una instalación)

**Recomendación Nebulix:**
- Web corporativa o blog → Plan M
- Tienda WooCommerce → Plan L
- Varios proyectos de clientes → Reseller

### Hosting Reseller
Para gestionar webs de múltiples clientes desde un panel central. Permite crear cuentas de hosting independientes para cada cliente bajo nuestra cuenta.

- Panel WHM para gestión centralizada
- Cada cliente tiene su propio cPanel
- Facturación centralizada para Nebulix
- Precio: desde ~25-30 €/mes

**Este es el plan más adecuado cuando Nebulix tenga 3+ clientes con hosting.**

### Hosting Elástico
Recursos configurables a medida (RAM, CPU, espacio). Desde ~25 €/mes. Para proyectos que crecen y necesitan escalar sin cambiar de proveedor.

### VPS (Servidores Privados Virtuales)
Para proyectos con tráfico alto o que necesitan configuraciones específicas.

| Tipo | Descripción | Precio aprox. |
|---|---|---|
| VPS SSD/NVMe | Recursos garantizados, acceso root, Linux | desde ~9,95 €/mes |
| VPS Optimizado | Con RaiolaCP, sin gestión de Linux | desde ~25 €/mes |
| VPS WordPress | Optimizado para WP con RaiolaCP | desde ~25 €/mes |
| VPS con cPanel | Panel cPanel clásico | desde ~49 €/mes |
| VPS Gestionado | Ellos administran el servidor | desde ~49 €/mes |

Infraestructura: basada en KVM, almacenamiento NVMe SSD, transferencia sin medición, puertos 500 Mbps, protección anti-DDoS, alta disponibilidad, IPs españolas.

### Servidores Dedicados
Para cargas de trabajo muy pesadas o agencias grandes. Presupuesto bajo consulta.

### Hosting de Correo
Correo electrónico independiente del hosting web. Desde ~67 €/año para 5 cuentas y 10 GB de espacio.

---

## 3. Dominios

Registro, transferencia y gestión de dominios. Opciones principales:

| Extensión | Precio aprox./año |
|---|---|
| .es | ~7,69 € |
| .com | ~13,54 € |
| .net, .org | consultar web |
| Otros TLDs | consultar web |

**Dominio gratis el primer año** con cualquier plan de hosting anual.

**WHOIS privado gratuito** — los datos personales del registrante no quedan expuestos públicamente. Activar siempre por defecto para los clientes.

Transferencia de dominio desde otro proveedor: gratuita, la gestiona el equipo de Raiola.

---

## 4. Stack técnico de los servidores

| Componente | Tecnología |
|---|---|
| Almacenamiento | NVMe SSD (no SSD convencional) |
| Servidor web | LiteSpeed (más rápido que Apache) |
| PHP | 8.3 con OPcache + JIT habilitado |
| Base de datos | MariaDB optimizada |
| Aislamiento | CloudLinux (cada cuenta aislada del resto) |
| Backups | JetBackup — copias diarias automáticas |
| SSL | Let's Encrypt gratis + SSL de pago disponible |
| CDN | Integrada opcional |
| Panel | cPanel |

**Datacenters:**
- Madrid — Equinix MD2 (recomendado para webs de clientes españoles)
- Lugo — sede propia
- Bucharest — para proyectos europeos

---

## 5. Seguridad y backups

- **Backups diarios automáticos** con JetBackup incluidos en todos los planes
- Restauración con un clic desde cPanel — en caso de error del cliente se restaura en 5 minutos
- **CloudLinux** — aísla cada cuenta, si otra web del servidor tiene problemas no afecta a las nuestras
- **SSL gratis** con Let's Encrypt para todos los dominios desde el primer día
- Protección anti-DDoS en servidores VPS y dedicados
- **reCAPTCHA y protección de formularios** — compatible con todas las integraciones

---

## 6. Panel de control — cPanel

Raiola usa cPanel estándar en todos los planes compartidos y algunos VPS.

Desde cPanel se puede gestionar:
- Dominios y subdominios
- Cuentas de correo electrónico
- Bases de datos MySQL/MariaDB
- Archivos (Administrador de archivos o FTP)
- Instalador de CMS (WordPress, PrestaShop, Joomla con un clic)
- Certificados SSL
- Backups y restauraciones
- Logs de acceso y errores
- Configuración de PHP (versión, extensiones)
- Redirecciones y reglas .htaccess

---

## 7. Flujo de trabajo en Nebulix

### Contratar hosting para un cliente nuevo
1. Entrar en raiolanetworks.es y seleccionar plan
2. En el proceso de compra: introducir dominio (nuevo o existente), elegir pago anual para obtener dominio gratis
3. Activar WHOIS privado (gratuito, protege los datos del cliente)
4. Marcar WordPress preinstalado si el proyecto usa WP
5. Completar pago — acceso inmediato a cPanel

### Migrar web existente de otro hosting
1. Abrir ticket en soporte de Raiola solicitando migración
2. Proporcionarles acceso al hosting anterior (credenciales cPanel o FTP)
3. Ellos mueven archivos, base de datos, emails y SSL en 24-48h
4. Una vez confirmada la migración, cambiar DNS al servidor de Raiola
5. Verificar que todo funciona antes de apuntar el dominio definitivamente

### Gestionar varios clientes (cuando tener Reseller)
1. Desde WHM crear cuenta de hosting independiente por cliente
2. Cada cliente tiene su propio cPanel con sus propios recursos
3. Nebulix paga una sola factura mensual a Raiola
4. Se puede añadir margen de reventa sobre el coste real del hosting

---

## 8. Cuándo usar Raiola vs otras opciones

| Situación | Recomendación |
|---|---|
| Web corporativa o blog WordPress | Raiola Hosting WordPress M |
| Tienda WooCommerce | Raiola Hosting WordPress L |
| Varios clientes (3+) | Raiola Reseller |
| Web estática (Astro, HTML puro) | Vercel o Netlify (más barato/gratuito) |
| App con backend complejo | VPS de Raiola o Hetzner |
| Solo dominio, sin hosting | Raiola registro de dominio solo |

---

## 9. Soporte

- **Teléfono**: 24/7, técnicos humanos en español
- **WhatsApp**: atención directa
- **Tickets/email**: respuesta rápida en horario laboral
- **Migración gratuita**: hasta 10 sitios web y 10 cuentas de email

**Garantía de devolución**: 30 días. Si no convence, devuelven el dinero sin preguntas.

---

## 10. Precios y condiciones

- Pago mensual o anual (anual incluye 1 mes gratis + 1 dominio gratis)
- Descuentos frecuentes de hasta 20-40% para nuevos clientes
- Migración gratuita desde cualquier proveedor
- Uptime garantizado del 99%

Consultar precios actualizados en: https://raiolanetworks.es

---

## Recursos

- Web principal: https://raiolanetworks.es
- Panel de cliente: https://gestiondecuenta.eu
- Soporte: https://raiolanetworks.es/soporte