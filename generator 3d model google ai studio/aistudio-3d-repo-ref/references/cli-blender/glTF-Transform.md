# glTF-Transform

Sumber: https://github.com/donmccurdy/glTF-Transform  
Lisensi: MIT  
Peran: Olah dan optimasi glTF/GLB

Pasang: `npm install --global @gltf-transform/cli`. Perintah: `inspect`, `validate`, `dedup`, `prune`, `weld`, `join`, `flatten`, `center`, `simplify`, `resize`, `unwrap`, `optimize`.
Peringatan: `optimize` secara bawaan memakai kompresi meshopt, menyederhanakan mesh, dan mengompres tekstur. Untuk Roblox/Craftland matikan:
```bash
gltf-transform optimize in.glb out.glb --compress false --texture-compress false --simplify false --texture-size 1024
```
