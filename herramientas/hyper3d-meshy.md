# Hyper3D / Meshy — Generación de modelos 3D con IA

> Plataforma de generación de modelos 3D a partir de texto o imágenes con IA.  
> Web: https://www.meshy.ai | Empresa: Hyper3D | Planes desde gratis hasta $99/mes

---

## 1. Qué es

Meshy es el producto principal de Hyper3D. Genera modelos 3D listos para usar en web, videojuegos o impresión 3D a partir de:
- **Un prompt de texto** — describe el objeto y lo genera desde cero
- **Una imagen de referencia** — convierte una foto o ilustración en un modelo 3D con geometría y texturas

El resultado incluye el mesh 3D y texturas PBR (Physically Based Rendering) completas: diffuse, normal, roughness, metallic.

---

## 2. Modos de generación

### Image to 3D
Sube una imagen y Meshy genera el modelo 3D correspondiente. Es el modo más útil cuando ya tienes un diseño o referencia visual.

**Flujo:**
1. Subir imagen (PNG, JPG)
2. Elegir calidad de geometría (Simple / Complex / Game-ready / Character)
3. Elegir modo de simetría si el objeto es simétrico
4. Esperar generación (~1-3 min según calidad)
5. Descargar en el formato deseado

### Text to 3D
Describe el objeto con un prompt en inglés y Meshy lo interpreta y genera.

---

## 3. Configuración de generación

| Parámetro | Opciones | Notas |
|---|---|---|
| **Geometry quality** | Gen-2.5 Extreme-High, High, Medium | Extreme-High para personajes con detalle |
| **Symmetry** | Symmetric, None | Symmetric mejora resultado en personajes |
| **Topology** | Simple, Complex, Game-ready, Character | "Character" optimiza para humanoides |
| **Material** | Native, High | High genera texturas PBR de mayor resolución |
| **PBR Temperature** | 1–10 | Controla calidez del color de las texturas |

---

## 4. Formatos de exportación

| Formato | Uso recomendado |
|---|---|
| `.glb` | **Web (Three.js, model-viewer, React Three Fiber).** Recomendado: todo en un archivo |
| `.obj` | Compatible universal. Requiere archivos de textura separados |
| `.fbx` | Pipelines de juegos (Unity, Unreal) |
| `.usdz` | AR en iOS / Safari |
| `.stl` | Impresión 3D |

**Para web, descargar siempre `.glb`.** Incluye geometría y texturas en un único archivo binario y es directamente cargable con `GLTFLoader` de Three.js.

---

## 5. Archivos que genera (pack completo)

Al descargar con texturas, Meshy entrega:

```
base.obj (o base.glb)
texture_diffuse.png    → color base del material
texture_normal.png     → simula relieve sin aumentar polígonos
texture_roughness.png  → qué tan mate o brillante es la superficie
texture_metallic.png   → qué partes son metálicas
texture_pbr.png        → mapa PBR combinado (según exportación)
shaded.png             → preview renderizado (no se usa en web)
```

---

## 6. Limitaciones importantes

### Mesh único (sin jerarquía)
Los modelos generados por Meshy son un único mesh fusionado (`o model` en el OBJ). No tienen partes separadas por nombre (brazo, cabeza, cuerpo...), por lo que **no se puede animar una parte específica** directamente desde el archivo descargado.

Para animar por partes se necesita post-procesado en Blender:
1. Importar el modelo
2. Separar partes en Edit Mode (`P → Selection`)
3. Añadir esqueleto (Armature) y hacer rigging
4. Exportar como `.glb` con animación

### Sin animaciones incorporadas
Meshy genera modelos estáticos. Las animaciones hay que crearlas después en Blender o con animación procedural en Three.js (rotación, flotación, escala pulsante...).

### Calidad variable en extremidades
En personajes con brazos, dedos o elementos muy finos, la geometría puede ser irregular. Con calidad "Extreme-High" y topología "Character" mejora, pero puede requerir limpieza en Blender.

---

## 7. Flujo recomendado para web

```
Imagen de referencia
       ↓
   Meshy (Image to 3D)
   Calidad: Extreme-High
   Topología: Character
   Formato descarga: .glb
       ↓
  [Opcional] Blender
   Limpiar geometría
   Añadir rigging si se quieren animaciones
   Re-exportar como .glb
       ↓
  Proyecto web (React + Three.js / R3F)
   GLTFLoader o <model-viewer>
   Texturas PBR aplicadas automáticamente
```

---

## 8. Precios (junio 2026)

| Plan | Precio | Créditos/mes | Uso |
|---|---|---|---|
| Free | 0€ | 200 | Pruebas, calidad limitada |
| Pro | ~$20/mes | 2.000 | Uso profesional regular |
| Max | ~$99/mes | 10.000 | Producción en volumen |

Cada generación consume entre 30 y 100 créditos según calidad. Con Pro se pueden generar ~20-60 modelos al mes.

---

## 9. Aplicación práctica en Nebulix

### Uso actual
- Generación de la figurine chibi para la sección de contacto de nebulix-consulting
- Prompt usado: "Chibi Chinese opera-style figurine"
- Configuración: Gen-2.5 Extreme-High, Symmetric, Character, Material High

### Posibles usos para clientes
- Mascota o personaje de marca en 3D para hero de web
- Modelos de producto (joyería, mobiliario, tecnología) para visualizador web
- Assets decorativos 3D para secciones especiales
- Prototipos visuales de producto antes de fabricación

---

## Recursos

- Web: https://www.meshy.ai
- Documentación API: https://docs.meshy.ai
- Discord comunidad: https://discord.gg/meshy
