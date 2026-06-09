# Estándares de Calidad y Seguridad

## Por qué es prioritario

Trabajamos con datos de negocios reales y, en muchos casos, con datos personales de sus clientes. Un fallo de seguridad no solo daña al negocio del cliente — puede acarrear sanciones legales, pérdida de reputación y responsabilidad civil. La calidad y seguridad no son opcionales: son parte del producto.

---

## Estándares de seguridad

### Autenticación y acceso
- Contraseñas almacenadas exclusivamente con hash seguro (bcrypt o Argon2)
- Tokens de sesión firmados y con tiempo de expiración
- Separación estricta de roles (administrador, empleado, cliente)
- Protección contra fuerza bruta (rate limiting en endpoints de login)

### Protección de datos
- Cifrado en tránsito: HTTPS obligatorio en todos los proyectos (TLS 1.2+)
- Cifrado en reposo para datos sensibles (datos de pago, documentos)
- Minimización de datos: solo se recogen los datos estrictamente necesarios
- Política de retención: los datos se eliminan cuando ya no son necesarios

### Seguridad de la aplicación
- Validación de entradas en servidor (nunca solo en cliente)
- Protección contra XSS (escape de salidas, Content Security Policy)
- Protección contra inyección SQL (queries parametrizadas, ORMs)
- Cabeceras de seguridad HTTP configuradas correctamente
- Protección CSRF en formularios y endpoints sensibles

### Infraestructura
- Dependencias actualizadas y sin vulnerabilidades conocidas (auditoría con npm audit / similar)
- Variables de entorno para credenciales (nunca en el código fuente)
- Acceso SSH a servidores con clave, no con contraseña
- Backups automáticos de base de datos con retención mínima de 30 días

---

## Estándares de calidad de código

### Legibilidad
- Nombres de variables y funciones descriptivos y en inglés
- Funciones pequeñas con una responsabilidad única
- Sin código muerto ni comentarios obsoletos

### Robustez
- Manejo explícito de errores (no ignorar excepciones)
- Validación de respuestas de APIs externas antes de usarlas
- Gestión correcta de estados de carga, error y vacío en interfaces

### Rendimiento
- Consultas a base de datos optimizadas (índices, paginación)
- Imágenes comprimidas y en formato moderno (WebP)
- Carga diferida (lazy loading) de recursos no críticos
- Sin llamadas a APIs en bucles (problema N+1)

### Mantenibilidad
- Estructura de carpetas coherente y predecible
- Sin dependencias innecesarias
- Código que un desarrollador nuevo puede entender sin documentación adicional

---

## Proceso de revisión de código

Cada bloque de código pasa por una revisión asistida por IA que verifica:

1. ¿Hace exactamente lo que se definió en la fase de diseño?
2. ¿Introduce alguna vulnerabilidad de seguridad conocida?
3. ¿Es eficiente en uso de memoria y CPU?
4. ¿Es legible y mantenible?
5. ¿Maneja correctamente los casos de error?

Solo cuando las cinco respuestas son "sí" se avanza al siguiente bloque.

---

## Auditoría final del proyecto

Al concluir el desarrollo, se realiza una auditoría dividida en agentes especializados:

| Agente | Área de revisión |
|---|---|
| Agente de seguridad | Vulnerabilidades, exposición de datos, configuración de servidor |
| Agente de rendimiento | Tiempos de carga, queries lentas, assets sin optimizar |
| Agente de código | Calidad, deuda técnica, consistencia |
| Agente de UX | Flujos rotos, errores visibles al usuario, accesibilidad básica |

Los hallazgos se documentan y se resuelven antes de la entrega al cliente.
