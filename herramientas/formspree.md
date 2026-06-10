# Formspree — Especificaciones para Nebulix

> Backend de formularios sin servidor. Permite recibir envíos de formularios web directamente al email del cliente sin escribir código de servidor.  
> Web: https://formspree.io | Más de 500.000 usuarios

---

## 1. Qué es y por qué lo usamos

Formspree recibe los datos de cualquier formulario HTML o React y los envía al email que indiques, sin necesidad de backend propio. Ideal para webs estáticas o WordPress donde no queremos montar un servidor solo para gestionar un formulario de contacto.

**Ventajas para Nebulix:**
- Integración en 2 líneas de HTML — sin backend, sin servidor, sin configuración compleja
- Filtro de spam automático con machine learning (Formshield)
- Los envíos quedan archivados en el dashboard de Formspree
- Funciona con HTML puro, React, Next.js, Astro y cualquier framework
- El plan gratuito cubre perfectamente webs de clientes con poco tráfico

---

## 2. Cómo funciona

1. Se crea un formulario en el dashboard de Formspree → se obtiene un endpoint único (URL)
2. En el HTML de la web se apunta el `action` del formulario a ese endpoint
3. Cuando un usuario envía el formulario, Formspree lo recibe, filtra spam y reenvía el email al destinatario configurado
4. El envío queda guardado en el archivo del dashboard

Todo ocurre en el cliente — no se necesita ningún código de servidor.

---

## 3. Métodos de integración

### HTML puro (el más simple)
```html
<form action="https://formspree.io/f/XXXXXXXX" method="POST">
  <input type="text" name="nombre" placeholder="Tu nombre">
  <input type="email" name="email" placeholder="Tu email">
  <textarea name="mensaje" placeholder="Mensaje"></textarea>
  <button type="submit">Enviar</button>
</form>
```
Solo con esto ya funciona. Formspree redirige al usuario a una página de agradecimiento por defecto tras el envío.

### HTML con redirección personalizada
```html
<form action="https://formspree.io/f/XXXXXXXX" method="POST">
  <input type="hidden" name="_next" value="https://tudominio.com/gracias">
  <!-- campos del formulario -->
</form>
```

### JavaScript / AJAX (sin recarga de página)
```javascript
const response = await fetch("https://formspree.io/f/XXXXXXXX", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    nombre: "Juan",
    email: "juan@ejemplo.com",
    mensaje: "Hola"
  })
});
```

### React con @formspree/react
```bash
npm install @formspree/react
```

```jsx
import { useForm, ValidationError } from '@formspree/react';

function ContactForm() {
  const [state, handleSubmit] = useForm("XXXXXXXX");

  if (state.succeeded) {
    return <p>¡Gracias por tu mensaje!</p>;
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" name="email" placeholder="Tu email" />
      <ValidationError field="email" prefix="Email" errors={state.errors} />
      <textarea name="mensaje" placeholder="Mensaje" />
      <button type="submit" disabled={state.submitting}>Enviar</button>
    </form>
  );
}
```
El hook `useForm` gestiona el estado del formulario (enviando, enviado, error) sin código adicional.

### CLI para proyectos React avanzados
```bash
npm install -g @formspree/cli
formspree init
formspree deploy
```
Útil para gestionar múltiples formularios en proyectos grandes con CI/CD (GitHub Actions, Vercel, Netlify).

---

## 4. Campos especiales (parámetros ocultos)

Se añaden como inputs hidden para modificar el comportamiento:

| Campo | Valor | Efecto |
|---|---|---|
| `_next` | URL | Redirige a esa URL tras el envío |
| `_subject` | Texto | Asunto del email de notificación |
| `_replyto` | Campo email | El email del usuario queda como Reply-To |
| `_cc` | Email | Copia del envío a otro email |
| `_template` | `table` o `box` | Cambia el formato del email recibido |
| `_autoresponse` | Texto | Respuesta automática al usuario que envió |
| `_gotcha` | (vacío, honeypot) | Campo trampa anti-bots, debe quedar vacío |

Ejemplo con varios campos especiales:
```html
<form action="https://formspree.io/f/XXXXXXXX" method="POST">
  <input type="hidden" name="_subject" value="Nuevo contacto desde la web">
  <input type="hidden" name="_next" value="https://tudominio.com/gracias">
  <input type="text" name="_gotcha" style="display:none">
  <input type="text" name="nombre">
  <input type="email" name="_replyto">
  <button type="submit">Enviar</button>
</form>
```

---

## 5. Protección anti-spam

- **Formshield** — clasificador de spam propio con machine learning, activo en todos los planes
- **Akismet** — integración disponible en planes de pago
- **reCAPTCHA** — compatible, se puede añadir al formulario manualmente
- **Honeypot** (`_gotcha`) — campo oculto trampa, los bots lo rellenan y el envío se descarta

**Importante:** el plan gratuito tiene solo 50 envíos/mes. Sin filtro agresivo, el spam puede consumir la cuota rápidamente. Activar siempre el honeypot en webs públicas.

---

## 6. Integraciones disponibles

Formspree puede conectarse directamente con otros servicios sin Zapier:

| Integración | Para qué sirve |
|---|---|
| **Google Sheets** | Cada envío añade una fila a una hoja de cálculo |
| **Mailchimp** | Añade el email del usuario a una lista de marketing |
| **Airtable** | Guarda envíos como registros en una base de datos |
| **Slack** | Notificación en un canal cuando llega un envío |
| **Asana** | Crea una tarea por cada envío |
| **ConvertKit** | Añade contactos a secuencias de email |
| **Stripe** | Cobros y donaciones a través del formulario |
| **Zapier** | Conexión con cualquier otra app vía Zapier |

Las integraciones con Google Sheets y Mailchimp son las más útiles para clientes de Nebulix.

---

## 7. Dashboard

Desde el dashboard de Formspree se gestiona todo:

- Ver todos los envíos archivados
- Configurar el email de destino
- Activar/desactivar integraciones
- Ver el endpoint de cada formulario
- Configurar respuestas automáticas
- Ver métricas de spam bloqueado
- Exportar envíos a CSV

---

## 8. Planes y precios

| Plan | Precio | Envíos/mes | Archivo | File uploads | Notas |
|---|---|---|---|---|---|
| **Free** | 0 € | 50 | 30 días | No | Suficiente para webs con poco tráfico |
| **Personal** | ~15 $/mes | 200 | Ilimitado | 1 GB | Para webs de clientes activos |
| **Professional** | ~30 $/mes | 2.000 | Ilimitado | 10 GB | API access, autorespuestas |
| **Business** | ~90 $/mes | 20.000 | Ilimitado | 100 GB | Equipos, múltiples usuarios |

**Para Nebulix:** el plan Free cubre la mayoría de webs de clientes pequeños (talleres, restaurantes, comercios locales). Subir a Personal si el cliente tiene formularios con mucho tráfico.

---

## 9. Cuándo usar Formspree vs alternativas

| Situación | Recomendación |
|---|---|
| Web estática o WordPress, formulario de contacto simple | **Formspree Free** |
| Web React/Next.js con formulario | **Formspree + @formspree/react** |
| Cliente quiere guardar contactos en Google Sheets | **Formspree + integración Sheets** |
| Muchos envíos o formularios complejos | Valorar **EmailJS** o backend propio |
| Web con WordPress y WooCommerce | **WPForms** o **Contact Form 7** (plugins nativos) |

---

## 10. Flujo de trabajo en Nebulix

### Añadir formulario a una web nueva
1. Crear cuenta en formspree.io (o usar la cuenta de Nebulix)
2. Crear nuevo formulario en el dashboard → copiar el endpoint
3. En el HTML de la web: `action="https://formspree.io/f/ENDPOINT"`
4. Añadir `_next` con la URL de la página de gracias del cliente
5. Añadir `_subject` con un asunto descriptivo
6. Añadir honeypot `_gotcha` oculto
7. Probar el envío y verificar que llega al email configurado

### Configurar Google Sheets para un cliente
1. En el dashboard de Formspree → Integrations → Google Sheets
2. Conectar con la cuenta de Google del cliente (o una de Nebulix)
3. Seleccionar hoja de destino
4. Desde ese momento cada envío se registra automáticamente

---

## Recursos

- Web: https://formspree.io
- Documentación: https://help.formspree.io
- Librería React: https://github.com/formspree/formspree-js
- Dashboard: https://formspree.io/login