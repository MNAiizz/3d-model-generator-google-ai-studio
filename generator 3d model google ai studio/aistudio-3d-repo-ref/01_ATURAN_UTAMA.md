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
