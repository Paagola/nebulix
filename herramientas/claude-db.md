# Claude DB — Auditoría y reparación de bases de datos con IA

> Plugin gratuito y open-source (MIT) para Claude Code que conecta, audita, explica y repara bases de datos.  
> Repo: https://github.com/Hainrixz/claude-db

---

## 1. Qué es y qué problema resuelve

Claude DB es un plugin de Claude Code que actúa como DBA (Database Administrator) automatizado. El problema que resuelve es concreto: aplicaciones construidas rápido con IA funcionan por fuera pero tienen bases de datos con integridad referencial rota, índices faltantes y estructuras que se caen cuando escalan.

**Concepto técnico central:** integridad referencial — que los datos entre tablas estén bien relacionados via foreign keys con las restricciones correctas (`ON DELETE CASCADE`, `RESTRICT`, `SET NULL`, etc.). Es el problema más común en apps construidas con LLMs sin supervisión de base de datos.

**Motores soportados:** PostgreSQL, Supabase, MongoDB, Redis.

**Modelo de seguridad:** solo lectura por defecto. Nada se modifica sin confirmación explícita del usuario. Los cambios destructivos se marcan y nunca se aplican solos.

---

## 2. Arquitectura

```
Usuario / Claude Code (cliente)
    ↓
Plugin claude-db (skill instalada)
    ↓
DATABASE_URL  ←  conexión de solo lectura por defecto
    ↓
Base de datos real  o  archivo de esquema (.sql / .prisma / etc.)
```

Claude DB puede operar en dos modos:
- **Modo offline:** solo con un archivo de esquema (sin necesidad de conexión a BD real). Útil para analizar diseño sin exponer datos.
- **Modo conectado:** con `$DATABASE_URL` real, puede leer datos reales, ejecutar `EXPLAIN ANALYZE` y detectar problemas de performance reales.

---

## 3. Instalación

### En Claude Code (método principal)

Tres comandos en orden dentro de Claude Code:

```
/plugin marketplace add Hainrixz/claude-db
/plugin install claude-db@claude-db
/reload-plugins
```

### En otros agentes (Cursor, Codex, Gemini CLI, Windsurf)

```bash
npx skills add Hainrixz/claude-db
```

No requiere instalar dependencias adicionales. Trabaja offline con archivos. Para conectar a una BD real se pasa `$DATABASE_URL` en el momento de invocar el comando.

---

## 4. Los dos ejes de evaluación (núcleo lógico)

El diseño central del plugin es separar dos dimensiones que normalmente se confunden en una sola calificación:

| Dimensión | Qué mide | Ejemplo de problema |
|---|---|---|
| **Diseño & Integridad** | Estructura, relaciones, llaves foráneas, naming | Borrar un usuario rompe `orders` porque no hay `ON DELETE` |
| **Performance & Escala** | Velocidad bajo carga, índices, queries | Query de 50 ms → 30 s con 10 k registros |

Cada eje puntúa de **0 a 100** con letra de **A a F**. Se mantienen separadas porque es posible tener un esquema bien diseñado pero sin índices (y viceversa). Mezclarlas en un solo número oculta qué tipo de problema hay que resolver.

---

## 5. Los 10 comandos

### Comandos principales (cubren el 90% de los casos)

| Comando | Qué hace | Cuándo usarlo |
|---|---|---|
| `/claude-db:audit "$DATABASE_URL"` | Revisa la BD completa y entrega las dos calificaciones con lista de problemas de mayor a menor gravedad | Primer paso siempre. Solo lectura |
| `/claude-db:explain` | Explica en lenguaje llano qué está mal y por qué, con el nombre técnico de cada problema | Después de `audit`, para entender los resultados |
| `/claude-db:fix` | Repara los problemas pidiéndote permiso antes de cada cambio individual | Cuando ya entiendes qué hay que cambiar |

### Comandos de soporte

| Comando | Qué hace | Cuándo usarlo |
|---|---|---|
| `/claude-db:next` | Dice cuál es el arreglo de mayor impacto para hacer primero | Cuando hay muchos problemas y no sabes por dónde empezar |
| `/claude-db:score` | Recalcula las dos calificaciones después de aplicar cambios | Para verificar mejora tras un ciclo de fixes |
| `/claude-db:migrate` | Revisa o genera migraciones de forma segura y reversible | Cuando necesitas aplicar cambios de esquema con un historial limpio |
| `/claude-db:seed` | Llena la BD con datos de prueba bien construidos | Para testing y desarrollo local |
| `/claude-db:checklist` | Lista qué revisar antes de lanzar a producción | Pre-deployment en proyectos nuevos |

### Comandos de diseño (partir de cero)

| Comando | Qué hace | Cuándo usarlo |
|---|---|---|
| `/claude-db:start` | Acompaña el diseño desde cero mediante preguntas guiadas | Cuando no hay BD todavía y se está definiendo el modelo |
| `/claude-db:design` | Recibe descripción de la app y recomienda motor + primer diseño de esquema | Para validar arquitectura antes de implementar |

---

## 6. Flujo de trabajo recomendado

### Caso A — BD existente que hay que revisar

```
audit → explain → next → fix (con permiso) → score → repetir si hay más problemas
```

1. `/claude-db:audit "$DATABASE_URL"` — obtener las dos calificaciones y lista de problemas
2. `/claude-db:explain` — entender qué significa cada problema antes de tocar nada
3. `/claude-db:next` — identificar qué arreglar primero por impacto
4. `/claude-db:fix` — aplicar el arreglo con confirmación por paso
5. `/claude-db:score` — verificar que las calificaciones mejoraron
6. Repetir desde 3 hasta que las calificaciones sean aceptables

### Caso B — Proyecto nuevo sin BD

```
start → design → audit (sobre el esquema generado) → fix si hay issues → seed → checklist
```

1. `/claude-db:start` — responder preguntas sobre la app para que el plugin entienda el dominio
2. `/claude-db:design` — obtener recomendación de motor y primer esquema
3. `/claude-db:audit` — validar el esquema propuesto antes de implementarlo
4. `/claude-db:fix` — corregir cualquier problema de diseño antes de crear la BD real
5. `/claude-db:seed` — generar datos de prueba para desarrollo
6. `/claude-db:checklist` — validar antes del primer despliegue

### Caso C — Pre-producción de un proyecto existente

```
audit → explain → checklist → fix solo lo crítico → score
```

Enfocarse en problemas con calificación F o E. No hace falta perfección; hace falta que no se caiga.

---

## 7. Reglas de seguridad del plugin

- **Solo lectura por defecto:** `audit`, `explain`, `score`, `next`, `checklist` no modifican nada.
- **Permiso explícito por cambio:** `fix` y `migrate` muestran exactamente qué van a ejecutar antes de hacerlo. El usuario dice sí o no a cada operación.
- **Cambios destructivos marcados:** cualquier operación que pueda borrar datos (`DROP`, `DELETE`, `ALTER ... DROP COLUMN`) se muestra con advertencia explícita y nunca se aplica automáticamente.
- **Nunca ejecutar `fix` o `migrate` en producción sin haber corrido `audit` primero** en un entorno de staging o sobre una copia del esquema.

---

## 8. Cómo hablarle a Claude si no se quieren usar comandos

El plugin también responde a lenguaje natural. Prompts útiles para casos comunes:

**Para revisar:**
```
Revísame mi base de datos con Claude DB. Conéctate a $DATABASE_URL y dame las dos 
calificaciones: qué tan bien está armada y si va a aguantar cuando tenga muchos usuarios. 
Lístame los problemas del más grave al más leve.
```

**Para entender un problema específico:**
```
Explícame en español simple, sin tecnicismos, qué está mal en mi base de datos y por qué. 
Si borro un usuario, ¿qué se rompería, cómo se llama ese problema y cómo lo evito?
```

**Para arreglar con control:**
```
Arréglame los problemas que encontraste, pero pídeme permiso antes de cada cambio y 
explícame en una línea qué vas a hacer y por qué. No borres nada sin confirmarme primero.
```

**Para diseñar desde cero:**
```
Voy a hacer una app de [descripción]. Ayúdame a armar la base de datos desde cero: 
hazme las preguntas que necesites, recomiéndame qué motor usar y propón el diseño 
para que no se me caiga cuando crezca.
```

---

## 9. Limitaciones conocidas

| Limitación | Detalle |
|---|---|
| Cobertura de análisis de performance | No está completamente documentado si corre `EXPLAIN ANALYZE` real o solo análisis estático del esquema. Verificar en la documentación del repo |
| Seguridad de la conexión | No está documentado si el `DATABASE_URL` pasa directamente a Claude o si hay un proxy local. Revisar antes de usar con BDs de producción con datos sensibles |
| Disponibilidad del marketplace | Depende de que el repo `Hainrixz/claude-db` esté activo y el marketplace de Claude Code soporte el plugin |
| Versión de Claude Code | Requiere una versión de Claude Code que soporte `/plugin marketplace add`. Si falla, intentar con `npx skills add` |

---

## 10. Casos de uso en proyectos Nebulix

| Situación del cliente | Qué hacer con Claude DB |
|---|---|
| App nueva con Supabase recién creada | `start` + `design` para validar el modelo antes de que haya datos reales |
| App funcional con bugs inexplicables de datos | `audit` para detectar integridad referencial rota |
| App que escala y empieza a ir lenta | `audit` con foco en Performance & Scale para detectar índices faltantes |
| Cliente que hereda código de otra agencia | `audit` + `explain` para documentar el estado real de la BD |
| Pre-lanzamiento de cualquier proyecto | `checklist` + `audit` como parte del proceso de QA |

---

## 11. Recursos

- Repositorio oficial: https://github.com/Hainrixz/claude-db
- Documentación en español: dentro del repo en `/docs/es`
- Documentación en inglés: dentro del repo en `/docs/en`
- Guía relacionada — preparar una app para escalar (indexing, caching, etc.): ver bóveda de tododeia
