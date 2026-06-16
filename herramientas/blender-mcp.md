# Blender + Claude Code vía MCP

> Conectar Blender a Claude Code mediante un servidor MCP para automatizar tareas 3D con IA.  
> Blender: https://www.blender.org (gratuito) | MCP addon: https://github.com/ahujasid/blender-mcp

---

## 1. Qué es y cómo funciona

El addon `blender-mcp` instala un servidor socket dentro de Blender que expone su API de Python (`bpy`) a Claude Code. Esto permite a Claude escribir y ejecutar scripts de Blender directamente sobre la escena abierta, sin necesidad de que el usuario sepa Python ni conozca la API de Blender.

**Flujo de trabajo:**
1. Blender está abierto con la escena
2. El addon MCP está activo y escuchando en `localhost:9876`
3. Claude Code está conectado al servidor MCP (bridge via `uvx blender-mcp`)
4. El usuario describe en lenguaje natural lo que quiere ("crea una copa de cristal con material de vidrio")
5. Claude genera y ejecuta el script `bpy` correspondiente en tiempo real dentro de Blender
6. El resultado es visible inmediatamente en el viewport de Blender

**Arquitectura:**
```
Claude Code (cliente MCP)
    ↓
uvx blender-mcp  ← bridge MCP-to-socket
    ↓
localhost:9876   ← socket abierto por el addon dentro de Blender
    ↓
bpy (Python API de Blender)
    ↓
Escena de Blender
```

---

## 2. Instalación — estado actual (verificado 2026-06-16)

### Entorno
- Blender 4.4.3 instalado en `C:\Program Files\Blender Foundation\Blender 4.4\`
- `uv` / `uvx` instalados en `C:\Users\victo\.local\bin` (instalado via https://astral.sh/uv)
- Proyecto MCP configurado en `.claude/settings.json` del repositorio nebulix

### Paso 1 — Addon en Blender (YA COMPLETADO)

El archivo `addon.py` del repo `ahujasid/blender-mcp` fue descargado y colocado en:
```
C:\Users\victo\AppData\Roaming\Blender Foundation\Blender\4.4\scripts\addons\blender_mcp.py
```

**Para activarlo en Blender** (hacer una sola vez):
1. Abrir Blender
2. `Edit → Preferences → Add-ons`
3. Buscar "Blender MCP" en el buscador
4. Activar la casilla — el panel aparecerá en `View3D > N-panel > BlenderMCP`

Si no aparece en el buscador, instalarlo manualmente:
- `Edit → Preferences → Add-ons → Install...`
- Navegar a `C:\Users\victo\AppData\Roaming\Blender Foundation\Blender\4.4\scripts\addons\blender_mcp.py`
- Seleccionar el archivo y activar

### Paso 2 — Servidor MCP en Claude Code (YA COMPLETADO)

Configurado a nivel **user** (afecta a todos los proyectos) con:

```bash
claude mcp add --scope user blender "C:\Users\victo\.local\bin\uvx.exe" -- --system-certs blender-mcp
```

El flag `--system-certs` es necesario porque la red local intercepta HTTPS con un certificado propio (antivirus/proxy). Sin él, `uvx` no puede descargar `blender-mcp` de PyPI y falla con `UnknownIssuer`.

El `.claude/settings.json` del proyecto también lo refleja como respaldo:

```json
{
  "mcpServers": {
    "blender": {
      "command": "C:\\Users\\victo\\.local\\bin\\uvx.exe",
      "args": ["--system-certs", "blender-mcp"]
    }
  }
}
```

### Paso 3 — Conectar (hacer cada sesión)

1. Abrir Blender con la escena que se quiere trabajar
2. Pulsar `N` para abrir el panel lateral
3. Ir a la pestaña **BlenderMCP**
4. Pulsar **"Connect to Claude"** (o "Start Server")
5. El addon empieza a escuchar en `localhost:9876`
6. Abrir (o reiniciar) Claude Code en el repositorio nebulix — el servidor `blender` estará disponible

**Verificación de conexión (test mínimo):**

```python
# Este código ejecutado desde Claude crea una esfera roja — confirma que todo funciona
import bpy
bpy.ops.mesh.primitive_uv_sphere_add(radius=1, location=(0, 0, 0))
sphere = bpy.context.active_object
mat = bpy.data.materials.new(name="Rojo")
mat.use_nodes = True
mat.node_tree.nodes["Principled BSDF"].inputs["Base Color"].default_value = (1.0, 0.0, 0.0, 1.0)
sphere.data.materials.append(mat)
```

Conexión confirmada el **2026-06-16** con Blender 4.4.3 en Windows 11.

---

## 3. Qué puede hacer Claude en Blender

### Materiales y shaders

Claude puede crear materiales complejos usando el sistema de nodos de Blender:
- Materiales PBR (Principled BSDF): roughness, metallic, specular
- Vidrio y transparencias: IOR, transmission, alpha
- Emisivos, SSS (subsurface scattering para piel/cera)
- Animación de parámetros de material (color que cambia en el tiempo)

### Rigging (esqueletos y huesos)

**Flujo completo que Claude puede ejecutar:**

```
1. Importar modelo (.obj, .glb, .fbx)
2. Crear Armature (esqueleto)
3. Añadir y posicionar huesos (Root → Spine → extremidades)
4. Asignar pesos automáticos (Armature Deform with Automatic Weights)
5. Verificar deformaciones rotando huesos
6. Exportar como .glb con animación
```

La clave es `bpy.ops.object.parent_set(type='ARMATURE_AUTO')` — asigna vértices a huesos por proximidad geométrica.

### Animaciones por keyframes

Claude puede crear animaciones describiendo los movimientos:
- "El líquido sube y flota en espiral durante 120 frames"
- "La cámara hace un orbit lento alrededor del objeto"
- "El tapón se levanta solo entre los frames 24 y 48"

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
| Renderizar | Configurar Cycles o EEVEE y lanzar render |
| Crear geometría desde cero | Primitivas, curvas, superficies |
| Simulaciones | Mantaflow (fluidos), partículas, cloth |
| Batch operations | Aplicar el mismo proceso a múltiples objetos |

---

## 4. Limitaciones reales

### Claude no ve el viewport
MCP da acceso a la API de Blender, no a una captura del viewport. Claude puede leer datos (posiciones de vértices, valores de nodos, nombres de objetos) pero no evaluar estéticamente el resultado visual.

**Workaround:** el usuario revisa en Blender y describe a Claude qué corregir ("el reflejo del vidrio parece demasiado opaco"), y Claude ajusta los parámetros en consecuencia.

### Simulaciones de fluidos son lentas para preview
Mantaflow (simulación real de fluidos) puede tardar minutos en bake incluso en preview. Para contenido de RRSS donde se necesita iterar rápido, la alternativa es geometría esculpida con shader animado que imite el movimiento del fluido.

### Pesos automáticos no siempre son suficientes
En modelos complejos o con geometría sucia, los pesos automáticos producen deformaciones extrañas. Requieren revisión visual humana en Weight Paint Mode.

### Animaciones complejas con física requieren guía
Para IK, pelo, ropa o expresiones faciales, Claude puede configurar los sistemas pero el ajuste fino necesita iteración.

---

## 5. Flujo de trabajo — efectos visuales para RRSS

Para contenido visual de alto impacto para redes sociales (caso Flipar Beach Food House):

```
1. Diseñar el efecto en Blender via Claude Code (MCP activo)
        ↓
2. Preview en Cycles (256 samples mínimo para evaluar materiales)
        ↓
3. Revisar visualmente en Blender, pedir ajustes a Claude
        ↓
4. Render final: 1080x1080 (feed) o 1080x1920 (Stories)
        ↓
5. Exportar PNG con canal alpha
        ↓
6. Componer overlay de texto con el sistema de RRSS
```

Ver efectos específicos para Flipar en: `clientes/flipar-beach-food-house/04-tecnico/blender-efectos.md`

**Efecto completo documentado paso a paso** (texto 3D → fractura Voronoi por letra → export GLB → hover de explosión/recomposición en Three.js): [blender/fractura-voronoi-letras-web.md](blender/fractura-voronoi-letras-web.md)

---

## 6. Flujo de trabajo — de imagen a modelo animado en web

```
1. Imagen de referencia del personaje
        ↓
2. Meshy (Image to 3D) → .obj + texturas PBR
        ↓
3. Blender + Claude Code (vía MCP)
   → Importar .obj
   → Claude crea el esqueleto y hace rigging automático
   → Claude crea animaciones por keyframes
   → Exportar como .glb con animación embebida
        ↓
4. Proyecto web React + Three.js
   → GLTFLoader carga el .glb
   → AnimationMixer reproduce la animación
```

---

## 7. Aplicación práctica en Nebulix

### Para proyectos propios
- Tomar modelos generados con Meshy y añadirles animaciones para webs de Nebulix
- Automatizar la preparación de assets 3D sin aprender Blender en profundidad

### Para clientes
- Contenido visual para RRSS: animaciones de producto con efectos imposibles (líquidos flotando, refracciones, etc.)
- Clientes con mascota de marca: generar el modelo con Meshy, riggear con Blender MCP, animar y embeber en su web con Three.js
- Producto 3D interactivo: el usuario puede rotar y explorar el producto en la web

### Diferenciador comercial
Combinar Blender MCP + Three.js permite ofrecer webs y contenido con elementos 3D de alta calidad en un tiempo que antes requería un equipo de artistas 3D.

---

## 8. Troubleshooting

| Error | Causa probable | Solución |
|---|---|---|
| Claude no ve el servidor `blender` | Addon no activo o servidor no iniciado | Verificar que el addon está activado y que se pulsó "Connect to Claude" en el N-panel |
| `Connection refused` en puerto 9876 | Blender cerrado o addon sin iniciar | Abrir Blender, activar addon, pulsar Start Server |
| `uvx not found` | `uv` no está en el PATH | Usar ruta absoluta `C:\Users\victo\.local\bin\uvx.exe` en el config |
| `Failed to fetch: UnknownIssuer` al arrancar | Proxy/antivirus intercepta HTTPS con certificado propio | Añadir `--system-certs` a los args de uvx en la config MCP |
| `Add-on not loaded: No module named 'blender_mcp'` | Error interno al cargar el addon en GUI mode | Reiniciar Blender — el addon se carga bien en el segundo arranque |
| `WinError 3: extensions\user_default not found` | Carpetas de extensiones de Blender 4.4 no creadas | Crear `%APPDATA%\Blender Foundation\Blender\4.4\extensions\user_default` y `\blender_org` |
| El servidor MCP no carga al abrir Claude Code | Dos entradas duplicadas en `.claude.json` con distinta capitalización | Usar `claude mcp add --scope user` para registrarlo a nivel usuario |
| Render muy lento | Samples demasiado altos o GPU no usada | Usar GPU en Preferences → System → Cycles Render Devices |

---

## Recursos

- Blender (gratuito): https://www.blender.org
- Addon blender-mcp: https://github.com/ahujasid/blender-mcp
- API Python de Blender (bpy): https://docs.blender.org/api/current
- Documentación MCP de Anthropic: https://modelcontextprotocol.io
- uv (gestor de paquetes Python): https://astral.sh/uv
