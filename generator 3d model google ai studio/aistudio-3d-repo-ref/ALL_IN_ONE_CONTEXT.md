# Konteks Lengkap: Aset 3D untuk Roblox Studio & Craftland Studio
Patuhi bagian 01 sebagai aturan wajib; bagian lain adalah pola dan panduan.

# 01. Aturan Utama Aset 3D (Roblox Studio & Craftland Studio)

Kamu (AI) WAJIB mematuhi aturan ini saat membuat, merevisi, dan mengaudit model.

## Satuan dan orientasi
- `1 unit = 1 meter`; tinggi karakter acuan `1.75 m`; sumbu atas `+Y`.
- Pivot di bottom-center `(0, 0, 0)`, `min.y = 0`, transform root identitas (posisi 0, rotasi 0, skala 1).

## Anggaran
- Target maks `15.000` triangles; batas keras `20.000` triangles per aset.
- Kurangi segmen lengkung dulu sebelum membuang detail bentuk. Bagi geometri dan material untuk bagian berulang.

## Tekstur dan material
- Hanya `CanvasTexture` prosedural, ukuran power-of-two, maks `1024x1024`. Tanpa URL gambar eksternal.
- `MeshStandardMaterial`; tanpa `ShaderMaterial` pada aset yang diekspor.
- Objek solid wajib `THREE.FrontSide`. Perbaiki winding/normal; dilarang menutupinya dengan `THREE.DoubleSide`.

## Geometri
- Tanpa clipping yang tidak disengaja dan tanpa Z-fighting; bidang tempel/dekal diberi offset minimal `0.003 m`.
- Semua komponen terhubung rapat ke tanah, langsung atau lewat komponen lain. Tidak melayang.
- Tanpa segitiga degeneratif, tanpa skala negatif atau nol.

## Metadata `userData`
| Kunci | Arti |
|---|---|
| `role` | fungsi bagian (`body`, `roof`, `decal`, `collider`) |
| `allowOverlap` | tumpang tindih disengaja |
| `allowFloating` | boleh melayang (lampu gantung tanpa tali, partikel) |
| `keepDoubleSide` | bidang tipis (daun, kain) yang sah dua sisi |

## Ekspor
- Binary `.glb` standar, TANPA `EXT_meshopt_compression`. Hindari juga Draco, kuantisasi, dan KTX2.

## Catatan engine
- Roblox: Importer menerima `.fbx`, `.gltf/.glb`, `.obj`; batas sekitar 20.000 triangles per MeshPart. Cek pengaturan satuan skala saat impor karena satuan Roblox adalah stud.
- Craftland: dukungan format impor BELUM diverifikasi dari sumber mana pun dalam kurasi ini. Cek versi Craftland Studio kamu; bila `.glb` ditolak, konversi ke format yang diterima (misalnya FBX lewat Blender).

---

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

---

# 03. Auto Audit dan Auto Fix (maksimal 3 iterasi)

## Checklist
| Masalah | Deteksi | Perbaikan otomatis | Rujukan konsep |
|---|---|---|---|
| Melayang / serpihan terisolasi | graf konektivitas dari tanah | turunkan ke permukaan di bawahnya | Box3, three-mesh-bvh |
| Tenggelam | `min.y < 0` | recenter seluruh aset | Box3 |
| Celah > 3 mm | jarak antar-mesh | ikut terbaca sebagai melayang | closestPointToPoint |
| Clipping | potongan > 2 cm | laporan saja, perbaiki manual/boolean | BVH, manifold |
| Z-fighting | sisi bounding box sebidang | laporan saja, geser 0.003 m | Box3 |
| Normal terbalik | volume bertanda negatif (mesh tertutup) | balik winding | trimesh, PyMeshLab |
| DoubleSide | `material.side` | FrontSide | aturan 01 |
| Segitiga degeneratif | luas ~0 | hapus | trimesh, PyMeshLab |
| Tepi terbuka | tepi dipakai 1 segitiga | laporan saja | manifold, pymeshfix |
| UV bertumpuk | pusat segitiga pada grid | laporan saja, unwrap offline | xatlas |
| Tekstur oversize / NPOT | ukuran gambar | resize canvas | aturan 01 |
| Triangle berlebih | hitung index | laporan saja, simplify offline | meshoptimizer |
| Format GLB | glTF-Validator | setelah ekspor | glTF-Validator |

## Batasan (baca sebelum percaya hasil)
- Heuristik: clipping, Z-fighting, dan UV bisa salah positif/negatif. UV bertumpuk normal pada `BoxGeometry` atau tekstur berulang (severity `info`).
- Tidak menangani `SkinnedMesh`, `InstancedMesh`, atau morph target. Mesh `allowFloating` tidak digeser.
- Mesh tertanam penuh di dalam mesh lain dapat terbaca melayang: beri `allowFloating`.
- Penurunan komponen memakai satu sinar dari tengah bawah; bagian samping (misalnya gagang) perlu diperbaiki manual.

## Modul `audit.js`
Butuh `three` dan `three-mesh-bvh`. Diuji di Node dengan three 0.180.0 dan three-mesh-bvh 0.9.1 pada kasus melayang, normal terbalik, DoubleSide, dan pivot salah. Bagian lain belum diuji terpisah.

```js
import * as THREE from 'three';
import { MeshBVH } from 'three-mesh-bvh';

const EPS = 0.003;          // m, batas celah / z-fighting
const MAX_PEN = 0.02;       // m, tembus yang masih dianggap sambungan
const MAPS = ['map','normalMap','roughnessMap','metalnessMap','emissiveMap','aoMap','alphaMap'];

const meshesOf = root => { const a = []; root.traverse(o => o.isMesh && a.push(o)); return a; };
const nameOf = m => m.name || m.uuid.slice(0, 8);
const isPOT = n => Number.isInteger(Math.log2(n));
function worldGeo(m) {
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', m.geometry.attributes.position.clone());
  if (m.geometry.index) g.setIndex(m.geometry.index.clone());
  return g.applyMatrix4(m.matrixWorld);
}
function triIdx(g) {
  return g.index ? Array.from(g.index.array) : [...Array(g.attributes.position.count).keys()];
}
// Analisis satu mesh: segitiga degeneratif, mesh tertutup atau tidak, volume bertanda
function analyze(g) {
  const p = g.attributes.position, idx = triIdx(g), edges = new Map(), bad = [];
  const v = [new THREE.Vector3(), new THREE.Vector3(), new THREE.Vector3()];
  const key = x => `${Math.round(x.x*1e4)},${Math.round(x.y*1e4)},${Math.round(x.z*1e4)}`;
  let vol = 0;
  for (let t = 0; t + 2 < idx.length; t += 3) {
    v.forEach((q, i) => q.fromBufferAttribute(p, idx[t+i]));
    const area = new THREE.Triangle(...v).getArea();
    if (area < 1e-10) { bad.push(t / 3); continue; }
    vol += v[0].dot(v[1].clone().cross(v[2])) / 6;
    const k = v.map(key);
    for (let i = 0; i < 3; i++) {
      const e = [k[i], k[(i+1)%3]].sort().join('|');
      edges.set(e, (edges.get(e) || 0) + 1);
    }
  }
  const open = [...edges.values()].filter(n => n === 1).length;
  return { bad, open, closed: edges.size > 0 && open === 0, vol, tris: idx.length / 3 };
}
// Jarak vertex B ke permukaan A (perkiraan jarak antar-mesh)
function gap(a, b) {
  if (a.bvh.intersectsGeometry(b.geo, new THREE.Matrix4())) return 0;
  let best = Infinity; const q = new THREE.Vector3(), hit = {};
  for (const [s, o] of [[a, b], [b, a]]) {
    const p = o.geo.attributes.position, step = Math.max(1, Math.floor(p.count / 300));
    for (let i = 0; i < p.count; i += step) {
      s.bvh.closestPointToPoint(q.fromBufferAttribute(p, i), hit);
      best = Math.min(best, hit.distance);
    }
  }
  return best;
}
// UV bertumpuk (perkiraan): rasterisasi pusat segitiga pada grid
function uvOverlap(g) {
  const uv = g.attributes.uv; if (!uv) return 0;
  const idx = triIdx(g), N = 256, seen = new Set(); let hit = 0, n = 0;
  for (let t = 0; t + 2 < idx.length; t += 3) {
    const u = (uv.getX(idx[t]) + uv.getX(idx[t+1]) + uv.getX(idx[t+2])) / 3;
    const w = (uv.getY(idx[t]) + uv.getY(idx[t+1]) + uv.getY(idx[t+2])) / 3;
    const k = `${Math.floor(u*N)},${Math.floor(w*N)}`; n++;
    seen.has(k) ? hit++ : seen.add(k);
  }
  return n ? hit / n : 0;
}

export function audit(root) {
  root.updateMatrixWorld(true);
  const issues = [], add = (type, severity, object, detail) => issues.push({ type, severity, object, detail });
  const parts = meshesOf(root).map(m => {
    const geo = worldGeo(m);
    return { m, geo, box: new THREE.Box3().setFromBufferAttribute(geo.attributes.position),
             bvh: new MeshBVH(geo.clone()), info: analyze(geo) };
  });
  let triangles = 0;
  for (const s of parts) {
    const { m, info } = s, n = nameOf(m); triangles += info.tris;
    if (info.bad.length) add('degenerate_triangle', 'error', n, `${info.bad.length} segitiga`);
    if (info.closed && info.vol < 0) add('inverted_normal', 'error', n, 'volume bertanda negatif');
    if (!info.closed) add('open_edges', 'warning', n, `${info.open} tepi terbuka`);
    for (const mat of [m.material].flat()) {
      if (mat.side === THREE.DoubleSide && !m.userData.keepDoubleSide) add('double_side', 'error', n, 'pakai FrontSide');
      for (const k of MAPS) {
        const im = mat[k]?.image; if (!im) continue;
        if (im.width > 1024 || im.height > 1024 || !isPOT(im.width) || !isPOT(im.height))
          add('texture_size', 'error', n, `${k} ${im.width}x${im.height}`);
      }
    }
    const r = uvOverlap(m.geometry);
    if (r > 0.3 && !m.userData.allowOverlap) add('uv_overlap', 'info', n, `${Math.round(r*100)}% (perkiraan)`);
  }
  // Konektivitas: mulai dari komponen yang menyentuh tanah
  const linked = new Set(parts.filter(s => s.box.min.y <= EPS));
  const queue = [...linked];
  while (queue.length) {
    const a = queue.pop();
    for (const b of parts) {
      if (linked.has(b) || !a.box.clone().expandByScalar(EPS).intersectsBox(b.box)) continue;
      if (gap(a, b) <= EPS) { linked.add(b); queue.push(b); }
    }
  }
  for (const s of parts) if (!linked.has(s) && !s.m.userData.allowFloating)
    add('floating', 'error', nameOf(s.m), `min.y=${s.box.min.y.toFixed(3)}`);
  // Clipping dan Z-fighting antar-pasangan
  for (let i = 0; i < parts.length; i++) for (let j = i + 1; j < parts.length; j++) {
    const a = parts[i], b = parts[j];
    if (a.m.userData.allowOverlap || b.m.userData.allowOverlap || !a.box.intersectsBox(b.box)) continue;
    const o = a.box.clone().intersect(b.box).getSize(new THREE.Vector3());
    const pair = `${nameOf(a.m)} + ${nameOf(b.m)}`;
    if (Math.min(o.x, o.y, o.z) > MAX_PEN && a.bvh.intersectsGeometry(b.geo, new THREE.Matrix4()))
      add('clipping', 'warning', pair, 'tumpang tindih dalam, periksa manual');
    for (const ax of ['x','y','z']) {
      const others = ['x','y','z'].filter(k => k !== ax);
      const same = ['min','max'].some(side => Math.abs(a.box[side][ax] - b.box[side][ax]) < EPS);
      if (same && others.every(k => o[k] > 0.01)) { add('z_fighting_suspect', 'warning', pair, `bidang sejajar di sumbu ${ax}`); break; }
    }
  }
  const all = new THREE.Box3().setFromObject(root, true), c = all.getCenter(new THREE.Vector3());
  if (Math.abs(all.min.y) > EPS) add('ground', 'error', 'root', `min.y=${all.min.y.toFixed(3)}`);
  if (Math.hypot(c.x, c.z) > EPS) add('pivot', 'error', 'root', 'pusat XZ tidak di (0,0)');
  if (triangles > 20000) add('budget', 'error', 'root', `${triangles} > 20000`);
  else if (triangles > 15000) add('budget', 'warning', 'root', `${triangles} > 15000`);
  return { pass: !issues.some(i => i.severity === 'error'), triangles, meshes: parts.length, issues };
}

function cleanGeometry(m) {
  const g = m.geometry, bad = new Set(analyze(g).bad), idx = triIdx(g);
  const flip = (() => { const a = analyze(worldGeo(m)); return a.closed && a.vol < 0; })();
  if (!bad.size && !flip) return false;
  const out = [];
  for (let t = 0; t + 2 < idx.length; t += 3) {
    if (bad.has(t / 3)) continue;
    out.push(idx[t], idx[t + (flip ? 2 : 1)], idx[t + (flip ? 1 : 2)]);
  }
  const n = g.clone(); n.setIndex(out); n.clearGroups(); n.computeVertexNormals(); m.geometry = n;
  return true;
}
function resizeTexture(t) {
  const im = t.image; if (!im || typeof document === 'undefined') return;
  const pot = v => Math.min(1024, 2 ** Math.round(Math.log2(v)));
  if (pot(im.width) === im.width && pot(im.height) === im.height) return;
  const c = document.createElement('canvas'); c.width = pot(im.width); c.height = pot(im.height);
  c.getContext('2d').drawImage(im, 0, 0, c.width, c.height);
  t.dispose(); t.image = c; t.needsUpdate = true;
}
// Turunkan komponen melayang sampai menyentuh permukaan di bawahnya
function dropFloating(root, names) {
  const ray = new THREE.Raycaster(), down = new THREE.Vector3(0, -1, 0);
  for (const m of meshesOf(root).filter(x => names.has(nameOf(x)))) {
    root.updateMatrixWorld(true);
    const box = new THREE.Box3().setFromObject(m, true), c = box.getCenter(new THREE.Vector3());
    ray.set(new THREE.Vector3(c.x, box.min.y + 1e-4, c.z), down);
    const hit = ray.intersectObjects(meshesOf(root).filter(x => x !== m), false)[0];
    const d = hit ? hit.distance : box.min.y;
    if (d <= 0) continue;
    const w = m.getWorldPosition(new THREE.Vector3()); w.y -= d;
    m.position.copy(m.parent.worldToLocal(w));
  }
}
export function recenter(root) {
  root.updateMatrixWorld(true);
  const box = new THREE.Box3().setFromObject(root, true), c = box.getCenter(new THREE.Vector3());
  const shift = new THREE.Vector3(-c.x, -box.min.y, -c.z);
  // Panggang transform root ke anak agar root tetap identitas
  root.children.forEach(ch => {
    ch.updateMatrix();
    ch.matrix.premultiply(root.matrix).premultiply(new THREE.Matrix4().makeTranslation(shift));
    ch.matrix.decompose(ch.position, ch.quaternion, ch.scale);
  });
  root.position.set(0, 0, 0); root.quaternion.identity(); root.scale.set(1, 1, 1);
  root.updateMatrixWorld(true);
}
export function autoFix(root, maxIter = 3) {
  const log = []; let report = audit(root);
  for (let i = 1; i <= maxIter && !report.pass; i++) {
    for (const m of meshesOf(root)) {
      cleanGeometry(m);
      for (const mat of [m.material].flat()) {
        if (!m.userData.keepDoubleSide && mat.side === THREE.DoubleSide) { mat.side = THREE.FrontSide; mat.needsUpdate = true; }
        MAPS.forEach(k => mat[k] && resizeTexture(mat[k]));
      }
    }
    dropFloating(root, new Set(report.issues.filter(x => x.type === 'floating').map(x => x.object)));
    recenter(root);
    report = audit(root);
    log.push({ iteration: i, remaining: report.issues.length, pass: report.pass });
  }
  return { ...report, iterations: log };
}
```

## Format laporan JSON
```json
{
  "pass": false,
  "triangles": 36,
  "meshes": 3,
  "issues": [
    { "type": "floating", "severity": "error", "object": "atas", "detail": "min.y=1.750" }
  ],
  "iterations": [ { "iteration": 1, "remaining": 3, "pass": true } ]
}
```
`severity`: `error` (wajib beres), `warning` (periksa), `info` (catatan). `pass` = tidak ada `error`. Setelah 3 iterasi masih gagal: berhenti dan laporkan sisanya, jangan menyembunyikannya.

---

# 04. Panduan Lanjutan Offline (di luar chat AI Studio)

Selalu simpan file asli sebelum memproses.

## CLI
```bash
gltf_validator -a model.glb
npm i -g @gltf-transform/cli
gltf-transform inspect model.glb
gltf-transform optimize model.glb out.glb --compress false --texture-compress false --simplify false --texture-size 1024
gltfpack -i model.glb -o out.glb -si 0.7 -kn -km -noq      # tanpa -c / -cc
npx -y sculta-3d eval --strict --out out.glb script.sculta
ktx info tekstur.ktx2
ktx validate tekstur.ktx2
```
KTX2 hanya untuk engine yang mendukung, bukan untuk impor Roblox/Craftland.

## Repair massal Python (trimesh)
`pip install trimesh numpy`
```python
import glob, os, trimesh
os.makedirs('out', exist_ok=True)
for path in glob.glob('in/*.glb'):
    scene = trimesh.load(path, force='scene')
    for name, m in scene.geometry.items():
        m.update_faces(m.nondegenerate_faces())
        m.update_faces(m.unique_faces())
        m.remove_unreferenced_vertices()
        m.fix_normals()
        print(path, name, len(m.faces), 'watertight' if m.is_watertight else 'terbuka')
    scene.export('out/' + os.path.basename(path))
```
Cek ulang material dan UV setelah ekspor.

## Urutan bila masih rusak
1. PyMeshLab: hapus duplikat/null, repair non-manifold, close holes, re-orient.
2. pymeshfix: per komponen, untuk menambal (UV/material hilang).
3. Open3D: `remove_non_manifold_edges`, `simplify_quadric_decimation`.
4. assimp: konversi format.
5. xatlas (xatlas-python): unwrap ulang, lalu buat ulang tekstur.
6. Collider: V-HACD sudah diarsipkan; pertimbangkan CoACD.

## Blender 2.83 LTS / 3.6 LTS
- Jembatan: ekspor `.glb`, lalu File > Import > glTF 2.0. Add-on `three.js-to-blender3d` butuh 4.2+, tidak bisa dipakai di sini.
- Preferences > Add-ons > aktifkan **3D-Print Toolbox** (bawaan): Check All untuk non-manifold, intersect, degenerate; Make Manifold untuk perbaikan.
- Edit Mode: Mesh > Normals > Recalculate Outside; Mesh > Clean Up > Merge by Distance / Degenerate Dissolve.
- TexTools: aman di 3.6; di 2.83 coba dulu.
- Sebelum ekspor: Ctrl+A > All Transforms, origin di bottom-center, ekspor glTF Binary dengan +Y Up.

---

# 05. Template Prompt Google AI Studio
Tempel aturan (ALL_IN_ONE_CONTEXT.md) dulu, lalu salin salah satu.

## (a) Model baru
```text
Patuhi aturan terlampir. Buat model 3D [NAMA] untuk [Roblox/Craftland], ukuran [P x T x L] meter, gaya [GAYA].
Tulis createAsset(params) + DEFAULT_PARAMS dengan preview Three.js, tombol Audit dan Ekspor GLB.
Sebutkan asumsi dan perkiraan jumlah triangle.
```
## (b) Revisi non-destruktif
```text
Ubah HANYA bagian [NAMA BAGIAN]: [PERUBAHAN].
Jangan ubah nama, ukuran, material, pivot, atau bagian lain. Tambahkan parameter baru dengan default yang menjaga tampilan lama.
Tunjukkan potongan kode yang berubah saja.
```
## (c) Loop audit dan auto-fix
```text
Jalankan audit sesuai file 03 (maks 3 iterasi). Sambungkan autoFix(root) ke tombol di preview dan tampilkan laporan JSON.
Kalau kamu tidak bisa menjalankan kode, katakan begitu; jangan mengarang hasil audit. Perbaiki berdasarkan laporan yang saya tempel.
```
## (d) Siap ekspor
```text
Siapkan ekspor .glb binary untuk [Roblox/Craftland]: transform root identitas, min.y = 0, tekstur <=1024 power-of-two,
FrontSide, triangle <=20000, tanpa EXT_meshopt_compression, Draco, atau KTX2. Jalankan audit dulu dan tolak ekspor jika masih ada error.
```
