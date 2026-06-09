# Proceso de Desarrollo de Proyectos

## Visión general

Antes de escribir una sola línea de código, cada proyecto pasa por una fase de definición exhaustiva. Este enfoque evita retrabajos costosos, garantiza que el producto final cumple las expectativas del cliente y permite que el desarrollo asistido por IA produzca código de calidad real.

---

## Fase 1 — Análisis y definición (previo al desarrollo)

**Objetivo**: entender completamente el negocio, sus necesidades y el resultado esperado.

### Actividades
- Reunión inicial con el cliente para entender el negocio y sus procesos actuales
- Identificación de los objetivos principales del proyecto (qué debe lograr, para quién)
- Análisis de la competencia y referentes visuales del sector
- Definición del público objetivo y mensajes clave

### Entregables de esta fase
Estructura de archivos `.md` que documenta:
- `objetivo.md` — qué debe lograr el proyecto y métricas de éxito
- `publico-objetivo.md` — perfil del usuario final
- `funcionalidades.md` — listado completo de funcionalidades requeridas
- `contenido.md` — textos, imágenes, vídeos y recursos necesarios
- `integraciones.md` — servicios externos a conectar
- `seguridad.md` — requisitos de seguridad y datos sensibles a proteger
- `legislacion.md` — normativas aplicables (RGPD, cookies, comercio electrónico...)

---

## Fase 2 — Diseño y arquitectura

**Objetivo**: definir cómo se va a construir antes de construirlo.

### Actividades
- Esquema de contenidos con Relume.io (estructura de secciones y páginas)
- Wireframes o bocetos de las pantallas principales
- Definición de la arquitectura técnica (tecnologías, base de datos, APIs)
- Checklist técnico priorizado: lista ordenada de todo lo que hay que implementar

---

## Fase 3 — Desarrollo iterativo

**Objetivo**: construir el proyecto objetivo por objetivo, con revisión continua.

### Principios
- Se trabaja un objetivo a la vez según el checklist priorizado
- Cada bloque de código generado es revisado en profundidad por la IA antes de continuar
- La revisión valida: funcionalidad, seguridad, rendimiento y legibilidad
- No se avanza al siguiente objetivo hasta que el anterior está completamente verificado

### Criterios de calidad por bloque
- El código hace exactamente lo que debe (sin comportamientos colaterales)
- No introduce vulnerabilidades de seguridad
- El consumo de recursos es razonable (sin fugas de memoria ni consultas ineficientes)
- El código es legible y mantenible por un tercero

---

## Fase 4 — Testing y auditoría final

**Objetivo**: garantizar que el producto es sólido antes de la entrega.

### Testing funcional
- Prueba de todos los flujos definidos en la fase 1
- Prueba de casos límite y escenarios poco probables
- Prueba en distintos dispositivos y navegadores (si aplica)
- Prueba de carga básica para detectar cuellos de botella

### Auditoría multi-agente
Se despliegan agentes especializados que revisan en paralelo:
- **Seguridad**: vulnerabilidades, exposición de datos, autenticación
- **Rendimiento**: tiempos de carga, optimización de assets, consultas a base de datos
- **Accesibilidad**: cumplimiento básico de WCAG
- **Código**: calidad, deuda técnica, cobertura de errores

---

## Fase 5 — Entrega y soporte

- Despliegue en el entorno de producción del cliente
- Formación básica al cliente sobre el uso del sistema
- Entrega de documentación técnica y de uso
- Período de soporte post-lanzamiento definido en contrato

---

## Principios transversales

- **Documentación primero**: nada se desarrolla sin estar documentado.
- **Seguridad por diseño**: los requisitos de seguridad se definen en fase 1, no se añaden al final.
- **Código mantenible**: cualquier desarrollador debería poder retomar el proyecto sin necesitar al equipo original.
- **Sin deuda técnica consciente**: no se toman atajos que comprometan la calidad a largo plazo.
