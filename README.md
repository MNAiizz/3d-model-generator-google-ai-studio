# aistudio-3d-repo-ref
Basis pengetahuan (aturan + referensi) agar AI bisa membuat, mengaudit, dan memperbaiki model 3D untuk **Roblox Studio** dan **Free Fire Craftland Studio**. Bukan aplikasi; tidak perlu di-build.

## Cara pakai di Google AI Studio
1. Unggah isi folder ini ke repo GitHub.
2. Paling andal: unduh `ALL_IN_ONE_CONTEXT.md` lalu lampirkan sebagai file di chat.
3. Alternatif: buka file itu di GitHub, klik **Raw**, salin link-nya, aktifkan alat **URL context**, lalu tempel. Repo harus publik.
4. Link halaman repo saja belum tentu membuat AI membaca semua file. Tes dengan: "Sebutkan batas triangle dari aturan itu" (jawaban: 15.000 ideal, 20.000 keras).

## Navigasi
| File | Isi |
|---|---|
| `ALL_IN_ONE_CONTEXT.md` | gabungan 01–05 |
| `01_ATURAN_UTAMA.md` | aturan wajib |
| `02_POLA_GENERATOR_THREEJS.md` | pola kode |
| `03_POLA_AUTO_AUDIT_DAN_FIX.md` | audit dan perbaikan |
| `04_PANDUAN_LANJUTAN_OFFLINE.md` | CLI, Python, Blender |
| `05_TEMPLATE_PROMPT_AISTUDIO.md` | prompt siap salin |
| `references/` | ringkasan per repo dan lisensi |

## Katalog 22 repo
| No | Repo | Grup | Fungsi | Ringkasan |
|---|---|---|---|---|
| 1 | [threejs-generator](https://github.com/wearywas/threejs-generator) | A | Pola factory createAsset + parameter | [generators/](references/generators/threejs-generator.md) |
| 2 | [game-dev-skills](https://github.com/Yuki001/game-dev-skills) | A | Kontrak build deterministik, validasi, preview | [generators/](references/generators/game-dev-skills.md) |
| 3 | [img2threejs](https://github.com/img2threejs/img2threejs) | A | Rekonstruksi model dari satu gambar | [generators/](references/generators/img2threejs.md) |
| 4 | [ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | A | Terrain dan diorama prosedural | [generators/](references/generators/ProceduralTerrains.md) |
| 5 | [threejs-vite-starter](https://github.com/flement/threejs-vite-starter) | A | Susunan proyek Three.js | [generators/](references/generators/threejs-vite-starter.md) |
| 6 | [awesome-threejs](https://github.com/AxiomeCG/awesome-threejs) | A | Daftar pustaka belajar | [generators/](references/generators/awesome-threejs.md) |
| 7 | [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | A | Query spasial cepat (tabrakan, jarak) | [audit-repair/](references/audit-repair/three-mesh-bvh.md) |
| 8 | [glTF-Transform](https://github.com/donmccurdy/glTF-Transform) | B | Olah dan optimasi glTF/GLB | [cli-blender/](references/cli-blender/glTF-Transform.md) |
| 9 | [sculta](https://github.com/wrong-nebula/sculta) | B | Modeling CAD lewat CLI, lint, konversi | [cli-blender/](references/cli-blender/sculta.md) |
| 10 | [three.js-to-blender3d](https://github.com/RaoG812/three.js-to-blender3d) | B | Impor scene Three.js ke Blender | [cli-blender/](references/cli-blender/three.js-to-blender3d.md) |
| 11 | [manifold](https://github.com/elalish/manifold) | B | Boolean solid yang terjamin manifold | [audit-repair/](references/audit-repair/manifold.md) |
| 12 | [v-hacd](https://github.com/kmammou/v-hacd) | B | Dekomposisi convex untuk collider | [audit-repair/](references/audit-repair/v-hacd.md) |
| 13 | [glTF-Validator](https://github.com/KhronosGroup/glTF-Validator) | B | Validasi spesifikasi glTF 2.0 | [audit-repair/](references/audit-repair/glTF-Validator.md) |
| 14 | [assimp](https://github.com/assimp/assimp) | B | Impor/konversi 40+ format | [cli-blender/](references/cli-blender/assimp.md) |
| 15 | [Open3D](https://github.com/isl-org/Open3D) | B | Pembersihan dan simplifikasi mesh (Python) | [audit-repair/](references/audit-repair/Open3D.md) |
| 16 | [trimesh](https://github.com/mikedh/trimesh) | B | Analisis dan repair ringan (Python) | [audit-repair/](references/audit-repair/trimesh.md) |
| 17 | [PyMeshLab](https://github.com/cnr-isti-vclab/PyMeshLab) | B | Filter MeshLab lewat Python | [audit-repair/](references/audit-repair/PyMeshLab.md) |
| 18 | [pymeshfix](https://github.com/pyvista/pymeshfix) | B | Menambal mesh agar watertight | [audit-repair/](references/audit-repair/pymeshfix.md) |
| 19 | [meshoptimizer](https://github.com/zeux/meshoptimizer) | B | Simplifikasi dan optimasi (gltfpack) | [cli-blender/](references/cli-blender/meshoptimizer.md) |
| 20 | [xatlas](https://github.com/jpcy/xatlas) | B | Unwrap dan packing UV otomatis | [uv-texture/](references/uv-texture/xatlas.md) |
| 21 | [TexTools-Blender](https://github.com/SavMartin/TexTools-Blender) | B | Alat UV dan bake di Blender | [uv-texture/](references/uv-texture/TexTools-Blender.md) |
| 22 | [KTX-Software](https://github.com/KhronosGroup/KTX-Software) | B | Tekstur KTX2 | [uv-texture/](references/uv-texture/KTX-Software.md) |
