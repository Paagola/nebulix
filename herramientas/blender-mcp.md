# Blender + Claude Code vía MCP

> Conectar Blender a Claude Code mediante un servidor MCP para automatizar tareas 3D con IA.  
> Blender: https://www.blender.org (gratuito) | MCP addon: https://github.com/ahujasid/blender-mcp

---

## 1. Qué es y cómo funciona

El addon `blender-mcp` instala un servidor MCP dentro de Blender que expone su API de Python (`bpy`) a Claude Code. Esto permite a Claude escribir y ejecutar scripts de Blender directamente sobre la escena abierta, sin necesidad de que el usuario sepa Python ni conozca la API de Blender.

**Flujo de trabajo:**
1. Blender está abierto con la escena
2. El addon MCP está activo y escuchando
3. Claude Code está conectado al servidor MCP
4. El usuario describe en lenguaje natural lo que quiere ("ponle un esqueleto al personaje y anima el brazo derecho")
5. Claude genera y ejecuta el script `bpy` correspondiente en tiempo real dentro de Blender
6. El resultado es visible inmediatamente en el viewport de Blender

---

## 2. Instalación

### Paso 1 — Instalar el addon en Blender
1. Descargar el addon desde https://github.com/ahujasid/blender-mcp
2. En Blender: `Edit → Preferences → Add-ons → Install`
3. Seleccionar el archivo `.zip` descargado
4. Activar el addon. Aparecerá un panel en la N-panel (tecla `N`) con el botón para iniciar el servidor MCP

### Paso 2 — Añadir el servidor a Claude Code
Añadir en `.claude/settings.json` o en la configuración global de Claude Code:

```json
{
  "mcpServers": {
    "blender": {
      "command": "npx",
      "args": ["-y", "blender-mcp"]
    }
  }
}
```

O si el addon usa socket local (configuración alternativa):
```json
{
  "mcpServers": {
    "blender": {
      "command": "python",
      "args": ["-m", "blender_mcp.client"],
      "env": {
        "BLENDER_PORT": "8400"
      }
    }
  }
}
```

### Paso 3 — Conectar
1. En Blender, abrir el panel N → pestaña MCP → pulsar "Start Server"
2. En Claude Code, el servidor `blender` aparecerá disponible
3. Ya se puede operar Blender desde Claude

---

## 3. Qué puede hacer Claude en Blender

### Rigging (esqueletos y huesos)

**Flujo completo que Claude puede ejecutar:**

```
1. Importar modelo (.obj, .glb, .fbx)
2. Crear Armature (esqueleto)
3. Añadir y posicionar huesos:
   - Root (base, cadera)
   - Spine (columna)
   - Shoulder.L / Shoulder.R
   - UpperArm.L / UpperArm.R
   - ForeArm.L / ForeArm.R
   - Hand.L / Hand.R
   - Head / Neck
   - Thigh.L / Thigh.R
   - Shin.L / Shin.R
   - Foot.L / Foot.R
4. Asignar pesos automáticos (Armature Deform with Automatic Weights)
5. Verificar deformaciones rotando huesos
6. Exportar como .glb con animación
```

La clave es `bpy.ops.object.parent_set(type='ARMATURE_AUTO')` — el algoritmo de pesos automáticos de Blender asigna vértices a huesos por proximidad geométrica. En modelos con extremidades bien definidas (como los de Meshy) funciona razonablemente bien sin ajuste manual.

### Animaciones por keyframes

Claude puede crear animaciones describiendo los movimientos:
- "El brazo derecho sube 45 grados en el frame 1 y vuelve al inicio en el frame 30"
- "La cabeza gira levemente de izquierda a derecha en un ciclo de 60 frames"
- "El personaje hace un salto entre el frame 1 y el 50"

```python
# Ejemplo de lo que Claude generaría
bpy.context.scene.frame_set(1)
bone = armature.pose.bones["UpperArm.R"]
bone.rotation_euler = (0, 0, 0)
bone.keyframe_insert("rotation_euler")

bpy.context.scene.frame_set(30)
bone.rotation_euler = (0, 0, math.radians(45))
bone.keyframe_insert("rotation_euler")
```

### Otras tareas que Claude puede automatizar en Blender

| Tarea | Descripción |
|---|---|
| Importar/exportar modelos | OBJ, FBX, GLB, GLTF, STL |
| Aplicar materiales y texturas | Nodos de material, asignación de UV maps |
| Modificar geometría | Subdivisión, suavizado, extrudir caras |
| Configurar iluminación | HDRI, luces de área, sol |
| Configurar cámara | Posición, focal, profundidad de campo |
| Renderizar | Configurar Cycles o EEVEE y ejecutar render |
| Crear geometría desde cero | Primitivas, curvas, superficies |
| Batch operations | Aplicar el mismo proceso a múltiples objetos |

---

## 4. Limitaciones reales

### Pesos automáticos no siempre son suficientes
En modelos complejos o con geometría sucia (vértices solapados, normales invertidas), los pesos automáticos producen deformaciones extrañas. El ajuste fino de weight painting es difícil de automatizar — requiere revisión visual humana.

**Señal de problema:** al rotar un hueso del brazo, también se deforma el torso o la pierna. Indica que los pesos automáticos asignaron vértices incorrectamente.

**Solución:** Claude puede hacer un segundo paso con `vertex_group_clean` o ajustar manualmente los grupos de vértices, pero para personajes complejos es más rápido que un humano lo revise en Weight Paint Mode.

### Claude no ve el viewport
MCP da acceso a la API de Blender, no a una imagen del viewport. Claude no puede "ver" cómo quedó el resultado visualmente. Puede leer datos (posiciones de vértices, nombres de objetos, valores de pesos) pero no evaluar estéticamente si la deformación es natural.

**Workaround:** el usuario revisa en Blender y describe a Claude qué corregir ("el hombro se deforma raro cuando subo el brazo"), y Claude ajusta los parámetros en consecuencia.

### Animaciones complejas requieren guía
Para animaciones con física (pelo, ropa), IK (cinemática inversa para pies y manos), o expresiones faciales, Claude puede configurar los sistemas pero el ajuste de parámetros suele necesitar iteración con el usuario.

---

## 5. Flujo recomendado: de imagen a modelo animado en web

```
1. Imagen de referencia del personaje
        ↓
2. Meshy (Image to 3D)
   → Descargar .obj + texturas PBR
        ↓
3. Blender + Claude Code (vía MCP)
   → Importar .obj
   → Claude crea el esqueleto y hace rigging automático
   → Claude crea animaciones por keyframes (ej: saludo, respiración)
   → Exportar como .glb con animación embebida
        ↓
4. Proyecto web React + Three.js
   → GLTFLoader carga el .glb
   → AnimationMixer reproduce la animación
   → El personaje se mueve en la web
```

---

## 6. Ejemplo de conversación con Claude en Blender MCP

```
Usuario: Tengo el personaje importado en Blender. 
         Ponle un esqueleto para un personaje humanoide 
         y haz que el brazo derecho salude.

Claude: [ejecuta en Blender]
  1. Crea Armature con jerarquía Root → Spine → Shoulder.R → UpperArm.R → ForeArm.R → Hand.R
  2. Posiciona los huesos alineados con la geometría
  3. Aplica pesos automáticos
  4. Crea animación de saludo: frames 0-60, brazo sube y baja 3 veces
  5. Exporta como personaje_saludo.glb

Usuario: El hombro se deforma un poco en el torso al subir el brazo.
         Ajusta los pesos del hombro para que no afecte al torso.

Claude: [ajusta vertex groups de Shoulder.R y UpperArm.R, reduce influencia en vértices del torso]
```

---

## 7. Aplicación práctica en Nebulix

### Para proyectos propios
- Tomar modelos generados con Meshy y añadirles animaciones para webs de Nebulix
- Automatizar la preparación de assets 3D sin aprender Blender en profundidad

### Para clientes
- Clientes con mascota de marca: generar el modelo con Meshy, riggear con Blender MCP, animar y embeber en su web con Three.js
- Producto 3D interactivo: el usuario puede rotar y explorar el producto en la web
- Visualizadores arquitectónicos simples

### Diferenciador comercial
Combinar Meshy + Blender MCP + Three.js permite ofrecer webs con elementos 3D animados de alta calidad en un tiempo que antes requería un equipo de artistas 3D. Es un valor diferencial claro frente a otras agencias web.

---

## Recursos

- Blender (gratuito): https://www.blender.org
- Addon blender-mcp: https://github.com/ahujasid/blender-mcp
- API Python de Blender (bpy): https://docs.blender.org/api/current
- Documentación MCP de Anthropic: https://modelcontextprotocol.io
