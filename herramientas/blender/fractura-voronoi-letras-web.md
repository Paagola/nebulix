# Letras 3D fragmentadas (Voronoi) con efecto hover en web

> Pipeline completo: texto 3D en Blender → fractura orgánica tipo Voronoi por letra → exportación GLB con jerarquía → efecto de explosión/recomposición en Three.js al pasar el ratón.
>
> Caso de origen: Flipar Beach Food House — `clientes/flipar-beach-food-house/flipar_web/index.html` + `flipar_web/assets/models/flipa-letras.glb` (2026-06-16).
> Ver también: [blender-mcp.md](../blender-mcp.md) para la conexión Claude↔Blender.

---

## 1. Qué resuelve esto

Un titular o logo cuyas letras, al pasar el ratón por encima, se **desintegran en piezas pequeñas de forma irregular** (no cubos perfectos) y **se recomponen** al quitar el ratón. El efecto vale para banners, hero de landing, hover de logo, etc.

Decisión de diseño clave: **las piezas se generan en Blender, no en JavaScript**. Una versión anterior generaba "cubitos" automáticamente en Three.js a partir de los vértices de la malla — funciona, pero el resultado es geométrico y poco orgánico. Fracturar en Blender con un patrón Voronoi da piezas de tamaño y forma aleatoria, mucho más parecido a vidrio roto o mosaico real.

---

## 2. Resumen del pipeline

```
1. Crear texto 3D en Blender (bpy.ops.object.text_add)
2. Convertir a malla, separar en islas sueltas, agrupar por letra
3. Fracturar cada letra con un Voronoi orgánico 2D (boolean intersect por celda)
4. Organizar en jerarquía: Root → Letter_X → piezas (cada pieza con origen
   centrado en su propia geometría)
5. Rotar 90° en X antes de exportar (corrige el cambio de eje Z-up → Y-up de glTF)
6. Exportar GLB con la jerarquía completa
7. En Three.js: cargar el GLB, agrupar por nombre "Letter_*", animar cada
   pieza individual entre su posición de reposo y un punto de "explosión"
   calculado radialmente desde el centro de su letra
```

---

## 3. Por qué Voronoi y no una rejilla cuadrada

Primer intento: cortar cada letra con una rejilla de cubos (booleano por celda en una cuadrícula XY regular). Resultado: **se ve a cuadros**, y en trazos diagonales (la "A") el booleano EXACT de Blender falla en algunas celdas y deforma la letra (huecos triangulares, trazos que se ven rotos).

Solución: generar las piezas con un diagrama de **Voronoi 2D** (celdas de forma orgánica, aleatoria) en vez de una rejilla. Ventajas:
- Las piezas no se alinean nunca con los trazos rectos/diagonales de la letra → no se repiten errores de booleano en el mismo punto.
- El resultado visual es mucho más natural (como vidrio roto), y al estar todas pegadas sin huecos (no hay margen entre celdas) la letra se sigue leyendo perfectamente.

### Algoritmo (sin dependencias externas, puro `bpy`/`mathutils`)

Blender no trae `scipy`, así que el diagrama de Voronoi se calcula a mano por **recorte de semiplanos** (half-plane clipping / Sutherland-Hodgman): la celda de un punto `p_i` es la intersección de los semiplanos "más cerca de `p_i` que de `p_j`" para cada otro punto `p_j`.

```python
import bpy, bmesh, random, math
from mathutils import Vector

def clip_polygon(poly, normal, point):
    """Recorta poly (lista de Vector 2D) quedándose con el lado donde
    (p - point) . normal <= 0. Sutherland-Hodgman de un solo semiplano."""
    if not poly:
        return []
    new_poly = []
    n = len(poly)
    for i in range(n):
        cur, nxt = poly[i], poly[(i + 1) % n]
        cur_val = (cur - point).dot(normal)
        nxt_val = (nxt - point).dot(normal)
        if cur_val <= 1e-9:
            new_poly.append(cur)
        if (cur_val <= 1e-9) != (nxt_val <= 1e-9):
            denom = cur_val - nxt_val
            if abs(denom) > 1e-12:
                t = cur_val / denom
                new_poly.append(cur + (nxt - cur) * t)
    return new_poly

def voronoi_cell(points, i, bbox_poly):
    """Celda de Voronoi del punto points[i], recortada contra un rectángulo
    de partida (bbox_poly) que delimita el área de trabajo."""
    poly = list(bbox_poly)
    pi = points[i]
    for j, pj in enumerate(points):
        if j == i:
            continue
        mid = (pi + pj) * 0.5
        normal = (pj - pi)
        if normal.length < 1e-9:
            continue
        normal = normal.normalized()
        poly = clip_polygon(poly, normal, mid)
        if not poly:
            break
    return poly
```

Puntos de partida: una rejilla con jitter aleatorio (no puntos puramente aleatorios, para evitar celdas gigantes o minúsculas):

```python
def jittered_points(minx, maxx, miny, maxy, spacing, jitter_frac=0.4, seed=0):
    rnd = random.Random(seed)
    pts = []
    x = minx - spacing * 0.5
    while x <= maxx + spacing * 0.5:
        y = miny - spacing * 0.5
        while y <= maxy + spacing * 0.5:
            jx = x + rnd.uniform(-1, 1) * spacing * jitter_frac
            jy = y + rnd.uniform(-1, 1) * spacing * jitter_frac
            pts.append(Vector((jx, jy)))
            y += spacing
        x += spacing
    return pts
```

Cada celda 2D se extruye a un prisma 3D (cubre todo el grosor de la letra) y se usa como **cortador booleano** (`INTERSECT`, solver `EXACT`) contra una copia de la letra. Si el resultado tiene geometría, es una pieza válida:

```python
def make_prism_cutter(poly2d, z0, z1):
    bm = bmesh.new()
    bottom = [bm.verts.new((p.x, p.y, z0)) for p in poly2d]
    top    = [bm.verts.new((p.x, p.y, z1)) for p in poly2d]
    bm.faces.new(list(reversed(bottom)))
    bm.faces.new(top)
    for k in range(len(poly2d)):
        bm.faces.new([bottom[k], bottom[(k+1) % len(poly2d)],
                       top[(k+1) % len(poly2d)], top[k]])
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    mesh = bpy.data.meshes.new("cutter_mesh")
    bm.to_mesh(mesh); bm.free()
    obj = bpy.data.objects.new("cutter_obj", mesh)
    bpy.context.collection.objects.link(obj)
    return obj
```

Boolean por pieza usando `evaluated_depsgraph_get()` + `meshes.new_from_object()` (más rápido y limpio que `bpy.ops.object.modifier_apply`):

```python
mod = dup.modifiers.new("Bool", "BOOLEAN")
mod.operation = 'INTERSECT'
mod.object = cutter
mod.solver = 'EXACT'
deg = bpy.context.evaluated_depsgraph_get()
me = bpy.data.meshes.new_from_object(dup.evaluated_get(deg))
if len(me.vertices) > 0 and len(me.polygons) > 0:
    # pieza válida
    ...
```

**Densidad recomendada:** `spacing=0.13` sobre texto de `size=2.0` (Blender) dio ~50-70 piezas por letra (256 piezas para "FLIPA" completo) — suficiente granularidad sin disparar el tiempo de cómputo. Por debajo de `spacing≈0.08` el número de operaciones booleanas crece muy rápido (es O(n²) por el recorte de semiplanos más el booleano por celda) y puede tardar varios minutos o colgar Blender — **probarlo siempre primero con una sola letra antes de lanzarlo sobre todas**.

---

## 4. Agrupar islas sueltas por letra

Al convertir el texto a malla y separar por `LOOSE` (`bpy.ops.mesh.separate(type='LOOSE')`), una sola letra puede partirse en **varias islas** (huecos de la "A"/"P", tapas del bevel, etc. — en este caso 17 islas para 5 letras). Para volver a agruparlas por letra sin asumir cuántas islas tiene cada una, se agrupa por **solapamiento de rango en X** (las letras no se solapan entre sí en horizontal, pero un hueco interior sí se solapa con su letra contenedora):

```python
data = [(o.name, min(v.co.x for v in o.data.vertices),
                 max(v.co.x for v in o.data.vertices)) for o in islands]
data.sort(key=lambda t: t[1])  # por minx

groups, current = [], None
for name, mn, mx in data:
    if current is None:
        current = {"names": [name], "min": mn, "max": mx}
    elif mn <= current["max"]:          # se solapa o toca -> misma letra
        current["names"].append(name)
        current["max"] = max(current["max"], mx)
    else:                               # hueco real -> letra nueva
        groups.append(current)
        current = {"names": [name], "min": mn, "max": mx}
groups.append(current)
```

Clave: usar `<=` (solapa o toca) como criterio de fusión. El hueco entre letras reales fue de solo `0.007` unidades en este caso (muy pequeño) — comprobar siempre cuántos grupos salen y que coincide con el número de letras esperado antes de seguir.

---

## 5. Jerarquía y orígenes para animar en Three.js

Para que cada pieza se pueda animar de forma independiente en la web (posición de reposo + explosión, rotando sobre su propio centro), hace falta:

1. **Un Empty por letra** (`Letter_F`, `Letter_L`...) en la posición del centro de esa letra.
2. **Origen de cada pieza en el centro de su propia geometría** (`bpy.ops.object.origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')`) — si no, todas las piezas tienen origen en `(0,0,0)` (el origen del texto completo) y rotan "en órbita" en vez de sobre sí mismas.
3. **Parentar la pieza al Empty de su letra preservando la transformada mundial** (`matrix_parent_inverse`), para que `mesh.position` en Three.js sea directamente la posición de reposo *relativa al centro de la letra* — exactamente lo que se necesita para calcular la dirección de explosión (`dir = mesh.position.normalize()`).

```python
for p in pieces:
    bpy.context.view_layer.objects.active = p
    bpy.ops.object.origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')
    p.parent = letter_empty
    p.matrix_parent_inverse = letter_empty.matrix_world.inverted()
```

**No fusionar las piezas en una sola malla** si luego se va a animar cada una por separado en la web — el primer intento las fusionaba (`bpy.ops.object.join` + `remove_doubles` + `shade_smooth_by_angle`) para que se vieran "unidas" como letra sólida, lo cual está bien si el objetivo es solo visual/estático, pero **destruye la posibilidad de separarlas individualmente después**. Si se necesitan ambos (letra sólida en reposo Y piezas separables en hover), exportar dos versiones, o animar simplemente la posición/rotación de piezas ya pegadas sin fusionar — visualmente idénticas en reposo, separables en hover.

---

## 6. La trampa del eje: Blender es Z-up, glTF/Three.js es Y-up

**Síntoma:** todo se ve perfecto dentro de Blender, pero al cargar el GLB en Three.js las letras aparecen **mirando hacia arriba** (tumbadas) en vez de hacia la cámara.

**Causa:** el exportador glTF de Blender convierte automáticamente el "arriba" del mundo: el eje Z de Blender pasa a ser el eje Y en glTF (`gltf_y = blender_z`, `gltf_z = -blender_y`). El texto, creado con `text_add`, queda por defecto con su cara (normal) mirando al eje Z de Blender — que es exactamente el eje que la conversión convierte en "arriba" en vez de "hacia la cámara".

**Fix:** rotar el objeto raíz **+90° en X** antes de exportar (`root.rotation_euler.x = math.radians(90)`). Esto hace que la normal de las letras, que apuntaba a Blender-Z, pase a apuntar a Blender-(-Y) — que la conversión convierte en `+Z` de glTF, justo el eje hacia el que mira la cámara en Three.js (`camera.position.set(0, 1.5, 14)`).

```python
import math
root.rotation_euler.x = math.radians(90)
# ...y volver a exportar el GLB (el cambio no se aplica solo en memoria,
#    hay que reexportar el archivo para que el bug se corrija en la web)
```

**Cómo verificarlo sin adivinar:** si algo "se ve mal" tras exportar a una herramienta con otra convención de ejes, no razonar en abstracto sobre qué eje es cuál — **medir**. Crear un objeto de prueba y mirar directamente sus `min/max` por eje (`v.co.x/y/z`) resuelve la duda en segundos y evita dar vueltas.

```python
xs = [v.co.x for v in obj.data.vertices]; ys = [...]; zs = [...]
print(max(xs)-min(xs), max(ys)-min(ys), max(zs)-min(zs))
# el eje con el span más pequeño es el grosor (extrude); los otros dos
# son ancho/alto del texto.
```

---

## 7. Exportar el GLB con la jerarquía completa

```python
def select_hierarchy(obj):
    obj.select_set(True)
    for child in obj.children:
        select_hierarchy(child)

bpy.ops.object.select_all(action='DESELECT')
select_hierarchy(root)

bpy.ops.export_scene.gltf(
    filepath=r"ruta\al\proyecto\nombre.glb",
    use_selection=True,
    export_format='GLB',
    export_apply=True,
    export_yup=True,        # conversión a Y-up (estándar de Three.js)
    export_materials='EXPORT',
)
```

`use_selection=True` es importante para no arrastrar la cámara/luz de la escena de Blender al GLB — Three.js usa su propia cámara y luces.

---

## 8. Lado Three.js: usar las piezas reales, no generarlas en JS

En vez de fragmentar la malla en JavaScript (como hacía la primera versión, con un grid-snap de vértices a cubos), se recorre la jerarquía del GLB y se usa cada mesh-hijo **tal cual viene de Blender** como un fragmento:

```js
const letterGroups = [];
gltf.scene.traverse(obj => {
  if (obj.name && obj.name.startsWith('Letter_')) letterGroups.push(obj);
});

letterGroups.forEach(group => {
  const fragments = group.children
    .filter(m => m.isMesh)
    .map(mesh => {
      const restPos = mesh.position.clone();       // ya viene centrada en Blender
      const dir = restPos.clone().normalize();       // dirección radial desde el centro de la letra
      dir.x += (Math.random() - 0.5);
      dir.y += (Math.random() - 0.5);
      dir.z += Math.random() * 1.2 + 0.4;             // sesgo hacia la cámara
      dir.normalize();
      const dist = 1.4 + Math.random() * 1.8;
      return {
        mesh, restPos,
        explodeTarget: restPos.clone().addScaledVector(dir, dist),
        vel: new THREE.Vector3(),
        angVel: new THREE.Vector3(
          (Math.random()-0.5)*6, (Math.random()-0.5)*6, (Math.random()-0.5)*6),
        delay: Math.random() * 0.15,
        timer: 0,
      };
    });
  // hitbox de raycasting = bounding box del grupo completo (Box3().setFromObject(group))
});
```

El resto (raycasting por hitbox invisible, spring hacia `explodeTarget`/`restPos`, rotación durante la explosión que se amortigua al volver) es física simple de muelle/amortiguador, igual que en cualquier hover de partículas — ver el código completo en `clientes/flipar-beach-food-house/flipar_web/index.html`.

---

## 9. Checklist para repetir esto en otro proyecto

1. [ ] Crear el texto/objeto en Blender con la fuente, tamaño y bisel deseados.
2. [ ] Convertir a malla, separar por islas, agrupar por letra/elemento (cuidado con huecos internos de letras como A/P/O).
3. [ ] Probar la fractura Voronoi en **una sola letra primero** (la más compleja, ej. con diagonales) antes de lanzarla sobre todo el set.
4. [ ] Verificar visualmente cada letra fracturada antes de unir todo (capturar con `get_viewport_screenshot`).
5. [ ] Construir la jerarquía Root → Letter_X → piezas, con origen de cada pieza en su propio centro.
6. [ ] Poner el material final (color, roughness/metalness) antes de exportar.
7. [ ] Rotar +90° en X el root (si el efecto se ve "mirando hacia arriba" tras cargar en Three.js, esa es la causa).
8. [ ] Exportar GLB con `use_selection=True` para no arrastrar cámara/luces de Blender.
9. [ ] Probar la página servida con un servidor estático (`python -m http.server`, nunca con `file://`, falla el `fetch` del GLTFLoader) y verificar con capturas reales (Playwright/chromium-cli) el estado de reposo, el hover y el retorno — no fiarse solo de "no hay errores de consola".

---

## 10. Troubleshooting

| Síntoma | Causa | Solución |
|---|---|---|
| Las letras se ven "a cuadros" o con huecos triangulares en trazos diagonales | Fractura por rejilla cuadrada, el booleano EXACT falla en celdas alineadas con diagonales | Cambiar a fractura Voronoi orgánica (sección 3) |
| Una letra se ve correcta en Blender pero deforme tras unir+soldar piezas | `remove_doubles` con umbral demasiado alto fusiona vértices que no deberían fusionarse | Usar umbral muy pequeño (`0.0001`) o no fusionar si luego hay que separar las piezas para animarlas |
| El export de Cell Fracture falla (`No module named 'object_fracture_cell'`) | El addon Cell Fracture no viene en Blender 4.x | Usar el método manual de Voronoi por booleanos (este documento), no depende de addons |
| Las piezas explotan rotando alrededor de un punto lejano, no de sí mismas | Origen de la pieza sigue en `(0,0,0)` del texto completo | `origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')` antes de exportar |
| En la web las letras se ven tumbadas/mirando hacia arriba | Conversión Z-up (Blender) → Y-up (glTF) gira la cara de las letras | Rotar +90° en X el objeto raíz antes de exportar (sección 6) |
| El GLTFLoader no carga nada y la consola da error de red/CORS | Se abrió el HTML con `file://` en vez de servirlo | Servir con `python -m http.server` (o cualquier servidor estático) desde la carpeta del proyecto |
| Cientos de operaciones booleanas tardan minutos o cuelgan Blender | `spacing` demasiado pequeño → crecimiento O(n²) de celdas | Probar primero con `spacing` moderado (~0.13 sobre `size=2.0`) y bajar gradualmente, midiendo tiempo en una sola letra |

---

## Recursos

- Documentación general de Blender MCP: [blender-mcp.md](../blender-mcp.md)
- Caso completo: `clientes/flipar-beach-food-house/flipar_web/index.html` + `flipar_web/assets/models/flipa-letras.glb`
- API de exportación glTF de Blender: https://docs.blender.org/api/current/bpy.ops.export_scene.html
- Conversión de ejes Blender↔glTF: https://docs.blender.org/manual/en/latest/addons/import_export/scene_gltf2.html
