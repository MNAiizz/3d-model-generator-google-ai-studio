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
