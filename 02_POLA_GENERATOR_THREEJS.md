# 02. Pola Generator Three.js

## Struktur modular
```js
import * as THREE from 'three';

export const DEFAULT_PARAMS = { width: 1.2, height: 0.9, depth: 0.8, color: '#8a5a32' };

export function createAsset(params = {}) {
  const p = { ...DEFAULT_PARAMS, ...params };
  const root = new THREE.Group(); root.name = 'crate';
  const mat = new THREE.MeshStandardMaterial({ map: woodTexture(p.color), side: THREE.FrontSide });

  const body = new THREE.Mesh(new THREE.BoxGeometry(p.width, p.height, p.depth), mat);
  body.name = 'body'; body.position.y = p.height / 2; body.userData.role = 'body';
  root.add(body);

  const socketTop = new THREE.Object3D();      // titik pasang
  socketTop.name = 'socket_top'; socketTop.position.y = p.height;
  root.add(socketTop);

  const collider = { type: 'box', size: [p.width, p.height, p.depth], center: [0, p.height / 2, 0] };
  return { root, collider, sockets: { top: socketTop } };
}
```

## Tekstur prosedural (ber-seed, bisa diulang)
```js
function rng(seed) { return () => (seed = (seed * 16807) % 2147483647) / 2147483647; }

function woodTexture(base, size = 512, seed = 7) {
  const c = document.createElement('canvas'); c.width = c.height = size;
  const g = c.getContext('2d'), r = rng(seed);
  g.fillStyle = base; g.fillRect(0, 0, size, size);
  for (let i = 0; i < 90; i++) {
    g.fillStyle = `rgba(40,20,5,${0.05 + r() * 0.15})`;
    g.fillRect(0, r() * size, size, 1 + r() * 4);
  }
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace;
  return t;
}
```

## Pivot
- Bagian bergerak (pintu, roda): buat `Group` di titik engsel/poros, geser mesh di dalamnya.
- Pivot root tetap di bottom-center.

## Terrain / diorama
```js
export function createIsland(size = 10, seg = 48, h = 0.8) {   // 48x48 = 4.608 tris
  const g = new THREE.PlaneGeometry(size, size, seg, seg).rotateX(-Math.PI / 2);
  const p = g.attributes.position, col = [], c = new THREE.Color();
  for (let i = 0; i < p.count; i++) {
    const x = p.getX(i), z = p.getZ(i);
    const fall = Math.max(0, 1 - Math.hypot(x, z) / (size / 2));
    const y = fall * h * (0.75 + 0.25 * Math.sin(x * 1.7) * Math.cos(z * 1.3));
    p.setY(i, y); c.set(y > h * 0.25 ? '#4f8a3c' : '#d9c58b'); col.push(c.r, c.g, c.b);
  }
  g.setAttribute('color', new THREE.Float32BufferAttribute(col, 3)); g.computeVertexNormals();
  return new THREE.Mesh(g, new THREE.MeshStandardMaterial({ vertexColors: true }));
}
```
Ini permukaan terbuka. Untuk diorama solid tambahkan dinding samping dan alas, dengan vertex tepi yang berimpit.

## Ekspor GLB
```js
import { GLTFExporter } from 'three/addons/exporters/GLTFExporter.js';

export async function exportGLB(root, filename = 'asset.glb') {
  root.updateMatrixWorld(true);
  const data = await new GLTFExporter().parseAsync(root, { binary: true, onlyVisible: true, maxTextureSize: 1024 });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([data], { type: 'model/gltf-binary' }));
  a.download = filename; a.click(); URL.revokeObjectURL(a.href);
}
```

## Preview 3 sudut
```js
export function renderViews(renderer, scene, root) {
  const box = new THREE.Box3().setFromObject(root);
  const c = box.getCenter(new THREE.Vector3()), s = box.getSize(new THREE.Vector3()).length() * 0.6 || 1;
  const out = {};
  for (const [name, dir] of Object.entries({ iso: [1, 1, 1], front: [0, 0, 1], top: [0, 1, 0] })) {
    const cam = new THREE.OrthographicCamera(-s, s, s, -s, 0.01, s * 20);
    if (name === 'top') cam.up.set(0, 0, -1);
    cam.position.copy(c).addScaledVector(new THREE.Vector3(...dir).normalize(), s * 5); cam.lookAt(c);
    renderer.setSize(512, 512); renderer.render(scene, cam);
    out[name] = renderer.domElement.toDataURL('image/png');
  }
  return out;
}
```
