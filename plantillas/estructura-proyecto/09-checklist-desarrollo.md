# Checklist de Desarrollo

> Lista priorizada de todas las tareas de implementación.
> Completar los bloques de "Tareas" antes de empezar a desarrollar.
> Marcar cada tarea como completada SOLO después de pasar la revisión de calidad.

---

## Criterio de "tarea completada"

Una tarea se marca como completada cuando:
- [ ] La funcionalidad hace exactamente lo que se definió en `03-funcionalidades.md`
- [ ] No introduce vulnerabilidades de seguridad
- [ ] El código es legible y mantenible
- [ ] Los casos de error están manejados correctamente
- [ ] Se ha probado manualmente el flujo completo

---

## Bloque 0 — Configuración inicial del proyecto

- [ ] Repositorio Git creado y configurado
- [ ] Variables de entorno definidas (`.env.example` documentado)
- [ ] Estructura de carpetas del proyecto creada
- [ ] Dependencias base instaladas y auditadas
- [ ] Pipeline de CI/CD configurada (si aplica)
- [ ] Entorno de desarrollo funcionando localmente

---

## Bloque 1 — [COMPLETAR: Nombre del primer módulo]

> *Ordenar los bloques de mayor a menor prioridad. Los bloques críticos van primero.*

- [ ] [COMPLETAR: tarea 1]
- [ ] [COMPLETAR: tarea 2]
- [ ] [COMPLETAR: tarea 3]

---

## Bloque 2 — [COMPLETAR]

- [ ] [COMPLETAR]
- [ ] [COMPLETAR]

---

## Bloque N — Panel de administración

- [ ] Sistema de autenticación (login, logout, recuperación de contraseña)
- [ ] [COMPLETAR: funcionalidades del panel]
- [ ] Protección de rutas privadas
- [ ] Gestión de sesión y expiración

---

## Bloque seguridad (transversal — revisar en cada bloque)

- [ ] Validación de entradas en servidor implementada
- [ ] Queries a base de datos parametrizadas
- [ ] Protección CSRF activa en formularios
- [ ] reCAPTCHA integrado en formularios públicos
- [ ] Variables de entorno usadas para todas las credenciales
- [ ] Cabeceras de seguridad HTTP configuradas

---

## Bloque final — Testing y preparación de entrega

### Testing funcional
- [ ] Probar todos los flujos definidos en `03-funcionalidades.md`
- [ ] Probar en Chrome, Firefox y Safari (escritorio)
- [ ] Probar en móvil Android e iOS
- [ ] Probar formularios con datos incorrectos (validaciones)
- [ ] Probar con conexión lenta (throttling en DevTools)
- [ ] Probar el panel de administración con usuario real

### Testing de seguridad
- [ ] Intentar acceder a rutas privadas sin autenticación
- [ ] Intentar inyección en todos los inputs de texto
- [ ] Verificar que las contraseñas están hasheadas en base de datos
- [ ] Verificar que `.env` no está en el repositorio
- [ ] Ejecutar `npm audit` (0 vulnerabilidades altas o críticas)
- [ ] Comprobar cabeceras HTTP con [securityheaders.com](https://securityheaders.com)

### Testing de rendimiento
- [ ] Lighthouse score > 80 en Performance
- [ ] Imágenes optimizadas (WebP, compresión)
- [ ] Sin errores en consola del navegador

### Checklist legal
- [ ] Aviso legal presente y correcto
- [ ] Política de privacidad presente y correcta
- [ ] Banner de cookies implementado (si aplica)
- [ ] Consentimientos RGPD implementados en formularios
- [ ] Revisado con `07-legislacion.md`

### Preparación de entrega
- [ ] Despliegue en entorno de producción
- [ ] SSL activo y funcionando
- [ ] DNS configurado correctamente
- [ ] Backup inicial de producción realizado
- [ ] Documentación de uso para el cliente preparada
- [ ] Credenciales de administración entregadas al cliente de forma segura
- [ ] Período de garantía comunicado al cliente
