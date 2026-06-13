# Three.js — Objetos 3D en web para proyectos Nebulix

> Librería JavaScript para renderizar gráficos 3D en el navegador usando WebGL.  
> Web: https://threejs.org | Licencia MIT, gratuita

---

## 1. Qué es y cuándo usarlo

Three.js permite renderizar modelos 3D, animaciones, partículas y efectos visuales directamente en un `<canvas>` del navegador. Es la opción estándar cuando se quiere integrar un objeto 3D interactivo en una web sin depender de iframes ni servicios externos.

**Cuándo usar Three.js:**
- Mostrar un modelo 3D de producto, personaje o elemento decorativo en una web
- Crear fondos o heroes animados con geometría 3D
- Visualizaciones de datos en 3D
- Efectos de partículas o shaders personalizados

**Cuándo usar alternativas más simples:**
- `<model-viewer>` (web component de Google) — si solo necesitas mostrar un `.glb` con rotación básica, sin tocar código Three.js
- Spline — herramienta no-code para crear escenas 3D y exportarlas como iframe o componente React

---

## 2. Instalación en proyectos React + Vite (stack Nebulix)

```bash
npm install three @types/three
```

No requiere configuración adicional en Vite. Los assets (`.obj`, `.glb`, texturas) se colocan en `src/assets/` y se importan directamente.

---

## 3. Formatos de modelo soportados

| Formato | Loader | Ventajas |
|---|---|---|
| `.glb` / `.gltf` | `GLTFLoader` | Estándar actual. Incluye texturas, animaciones y esqueleto en un solo archivo |
| `.obj` | `OBJLoader` | Simple, ampliamente compatible. Solo geometría estática |
| `.fbx` | `FBXLoader` | Soporta animaciones. Común en pipelines de juegos |
| `.stl` | `STLLoader` | Solo geometría, sin texturas. Útil para impresión 3D |

**Recomendación:** usar `.glb` siempre que sea posible. Es binario (pesa menos que `.gltf`), incluye todo en un archivo y es el formato más compatible con Three.js y el ecosistema web.

---

## 4. Carga de un modelo OBJ con texturas PBR

```tsx
import * as THREE from "three";
import { OBJLoader } from "three/examples/jsm/loaders/OBJLoader.js";

// Texturas PBR
const texLoader = new THREE.TextureLoader();
const material = new THREE.MeshStandardMaterial({
  map: texLoader.load("/textures/diffuse.png"),       // color base
  normalMap: texLoader.load("/textures/normal.png"),  // relieve
  roughnessMap: texLoader.load("/textures/roughness.png"),
  metalnessMap: texLoader.load("/textures/metallic.png"),
});

const loader = new OBJLoader();
loader.load("/modelo.obj", (obj) => {
  obj.traverse((child) => {
    if (child instanceof THREE.Mesh) child.material = material;
  });
  scene.add(obj);
});
```

---

## 5. Limitaciones del formato OBJ

Un `.obj` es geometría estática. No tiene:
- Esqueleto ni huesos (no se puede animar por partes)
- Animaciones incorporadas
- Jerarquía de objetos (si se exporta como un solo mesh, no hay forma de aislar el brazo, la cabeza, etc.)

**Para animación por partes se necesita `.glb` con rigging** — exportado desde Blender con un Armature asociado.

---

## 6. Iluminación recomendada para objetos con texturas PBR

```ts
// Luz ambiental suave
const ambient = new THREE.AmbientLight(0xffffff, 0.6);

// Luz principal (key light)
const key = new THREE.DirectionalLight(0xfffaf0, 2.5);
key.position.set(3, 5, 4);

// Luz de relleno (fill light)
const fill = new THREE.DirectionalLight(0xe8f0ff, 0.8);
fill.position.set(-3, 2, -2);

// Contraluz (rim light) para dar volumen
const rim = new THREE.DirectionalLight(0xfff0d0, 1.0);
rim.position.set(0, -3, -4);
```

Con tone mapping `ACESFilmicToneMapping` y exposure `~1.4` los colores PBR quedan equilibrados.

---

## 7. Animación procedural (sin rigging)

Cuando el modelo es un único mesh y no hay partes separadas, se pueden aplicar animaciones al grupo completo:

```ts
const clock = new THREE.Clock();
const animate = () => {
  const t = clock.getElapsedTime();
  modelGroup.rotation.y = t * 0.4;           // rotación continua
  modelGroup.position.y = Math.sin(t * 0.8) * 0.06;  // flotación
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
};
```

---

## 8. React Three Fiber — alternativa declarativa

Para proyectos React con escenas complejas, React Three Fiber (R3F) permite escribir Three.js con JSX:

```bash
npm install three @react-three/fiber @react-three/drei
```

```tsx
import { Canvas } from "@react-three/fiber";
import { OrbitControls, useGLTF } from "@react-three/drei";

function Modelo() {
  const { scene } = useGLTF("/modelo.glb");
  return <primitive object={scene} />;
}

export function Visor3D() {
  return (
    <Canvas>
      <ambientLight intensity={0.6} />
      <directionalLight position={[3, 5, 4]} intensity={2.5} />
      <Modelo />
      <OrbitControls />
    </Canvas>
  );
}
```

Ventaja principal: integración natural con el estado de React, animaciones con `useFrame`, y la librería Drei que aporta controles, sombras, efectos postproceso, etc.

---

## 9. Aplicación práctica en Nebulix

### Implementación actual
- **Proyecto:** nebulix-consulting
- **Sección:** "Tomemos un café" (ContactSection)
- **Modelo:** figurine chibi generado con Meshy (Hyper3D), formato OBJ + texturas PBR
- **Archivo:** `src/components/Model3D.tsx`
- **Efecto:** rotación automática + flotación, aparece con scroll reveal sincronizado con la sección

### Casos de uso para clientes
- Hero de producto con modelo 3D rotando (e-commerce, joyería, tecnología)
- Mascota o personaje de marca animado en la web
- Visualizador de producto configurador (colores, variantes)
- Fondos o decoraciones 3D en secciones hero

---

## Recursos

- Documentación: https://threejs.org/docs
- Ejemplos oficiales: https://threejs.org/examples
- React Three Fiber: https://docs.pmnd.rs/react-three-fiber
- Drei (helpers R3F): https://github.com/pmndrs/drei
- model-viewer (alternativa simple): https://modelviewer.dev
