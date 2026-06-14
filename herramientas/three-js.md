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
- **Modelo:** café 3D generado con Meshy (Hyper3D), formato GLB con texturas PBR
- **Archivo:** `src/components/CafeMug3D.tsx`
- **Efecto:** entrada diagonal desde arriba, trayectoria en espiral scroll-driven, interactivo con drag

### Casos de uso para clientes
- Hero de producto con modelo 3D rotando (e-commerce, joyería, tecnología)
- Mascota o personaje de marca animado en la web
- Visualizador de producto configurador (colores, variantes)
- Fondos o decoraciones 3D en secciones hero

---

## 10. Técnicas aplicadas en CafeMug3D (nebulix-consulting)

Documentación de las decisiones técnicas tomadas al implementar el elemento 3D de la sección de contacto.

### Environment map con RoomEnvironment

Sin un environment map, los materiales PBR se ven planos aunque tengan texturas correctas. `RoomEnvironment` genera un entorno de estudio sintético que Three.js usa para calcular las reflexiones de todos los materiales de la escena:

```ts
import { RoomEnvironment } from "three/examples/jsm/environments/RoomEnvironment.js";

const pmrem      = new THREE.PMREMGenerator(renderer);
const envTexture = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
pmrem.dispose();

scene.environment = envTexture; // aplica a todos los MeshStandardMaterial automáticamente
```

**Por qué 0.04:** es el parámetro `sigma` (blur del entorno). Valores bajos (~0.02) dan reflexiones más nítidas y metálicas; valores altos (~0.1) dan un acabado más suave y difuso. Para cerámica/porcelana, 0.04 es el punto medio adecuado.

**Dispose en cleanup:** `envTexture.dispose()` en el return del useEffect para liberar memoria de GPU.

---

### Añadir geometría personalizada a un modelo cargado

El disco de café interior no existe en el GLB original — se crea en tiempo de ejecución y se añade como hijo del modelo, heredando su posición y rotación:

```ts
// Calcular dimensiones tras centrar y escalar el modelo
const scaledBox  = new THREE.Box3().setFromObject(model);
const topY       = scaledBox.max.y;

// Math.min entre X y Z evita incluir el asa del vaso en el cálculo del radio
const innerWidth = Math.min(
  scaledBox.max.x - scaledBox.min.x,
  scaledBox.max.z - scaledBox.min.z
);
const openingR = innerWidth * 0.28;

const coffeeSurface = new THREE.Mesh(
  new THREE.CircleGeometry(openingR, 48),
  new THREE.MeshStandardMaterial({
    color:             0x2a1005,        // café oscuro
    roughness:         0.08,            // superficie líquida, casi espejo
    metalness:         0.05,
    emissive:          new THREE.Color(0x5c2b0a),  // resplandor cálido
    emissiveIntensity: 0.4,
    side:              THREE.DoubleSide, // visible desde arriba y abajo
  })
);
coffeeSurface.rotation.x = -Math.PI / 2; // mirar hacia arriba
coffeeSurface.position.y = topY - 0.18;  // hundido dentro del borde
model.add(coffeeSurface); // hijo del modelo → rota con él
```

**DoubleSide:** por defecto Three.js solo renderiza la cara frontal. Con `DoubleSide` el disco es visible tanto desde arriba (normal) como desde abajo (cuando el vaso rota invertido durante la espiral).

**position.y = topY - 0.18:** restar al máximo Y del bounding box hunde el disco dentro del vaso para que el borde de la geometría no sea visible desde el exterior.

---

### Emissive pulsante (efecto de calor)

`emissive` en Three.js es un color que el material emite independientemente de la iluminación — útil para simular calor, LEDs, pantallas, etc. Pulsarlo en el loop de animación da sensación de vida:

```ts
// En el loop de animación
const mat = coffeeSurface.material as THREE.MeshStandardMaterial;
mat.emissiveIntensity = 0.3 + 0.15 * Math.sin(t * 1.8);
// t = clock.getElapsedTime() — oscila entre 0.15 y 0.45 a ~1.8 rad/s
```

**Por qué Math.sin y no un lerp:** el seno produce un movimiento suave y continuo sin condiciones ni estados. `t * 1.8` da ~0.29 Hz (una pulsación cada ~3.5 segundos), lo suficientemente lento para no distraer.

---

### Trayectoria scroll-driven con MotionValue

En lugar de animar con tiempo (`clock.getElapsedTime()`), la posición y rotación del café se leen del progreso de scroll en cada frame. Esto vincula el movimiento al usuario en lugar de al reloj:

```ts
// progress es un MotionValue<number> de motion/react (0→1)
const p = progress.get(); // leído dentro del requestAnimationFrame, sin re-render

// Posición: entrada diagonal + espiral sinusoidal
modelGroup.position.x = 1.2 * Math.exp(-p * 6)       // decae exponencialmente (diagonal)
                      + 0.7 * Math.sin(p * Math.PI * 4); // 2 oscilaciones (espiral)
modelGroup.position.y = 2.8 - 7 * p;                  // cae de arriba a abajo

// Rotación: 2 vueltas completas sincronizadas con la caída
modelGroup.rotation.y = p * Math.PI * 4;
modelGroup.rotation.z = -0.5 * Math.exp(-p * 5);      // inclinación inicial que desaparece
```

**Por qué `Math.exp(-p * 6)` y no un lerp:** la exponencial negativa da una entrada que frena suavemente de forma natural, como la inercia real. Un lerp daría velocidad constante y se vería mecánico.

**Por qué leer en el loop y no con `useMotionValueEvent`:** suscribirse con un evento de React provocaría re-renders. Leer `.get()` dentro del RAF es O(1), no produce re-render y va a 60fps junto con el motor de Three.js.

---

### Drag interactivo sobre animación scroll-driven

El drag añade un offset sobre la rotación base del scroll, en lugar de reemplazarla. Cuando el usuario suelta, la inercia decae con un factor multiplicativo:

```ts
// Drag acumula un offset adicional
dragOffsetY += dragVelX;

// Aplicar: rotación total = scroll + drag
modelGroup.rotation.y = baseRotY + dragOffsetY;

// Inercia: multiplicar por < 1 cada frame (no restar)
// Restar daría desaceleración lineal; multiplicar da desaceleración exponencial (más natural)
if (!isDragging) {
  dragVelX *= 0.88;       // 0.88^60 ≈ 0.0006 → se detiene en ~1 segundo
  dragOffsetY += dragVelX;
}
```

---

## Recursos

- Documentación: https://threejs.org/docs
- Ejemplos oficiales: https://threejs.org/examples
- React Three Fiber: https://docs.pmnd.rs/react-three-fiber
- Drei (helpers R3F): https://github.com/pmndrs/drei
- model-viewer (alternativa simple): https://modelviewer.dev
