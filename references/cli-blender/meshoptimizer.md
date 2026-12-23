# meshoptimizer

Sumber: https://github.com/zeux/meshoptimizer  
Lisensi: MIT  
Peran: Simplifikasi dan optimasi (gltfpack)

`-si R` rasio segitiga (0–1), `-kn` pertahankan node bernama, `-km` pertahankan material bernama, `-noq` tanpa kuantisasi.
`-c`/`-cc` butuh `EXT_meshopt_compression`: JANGAN dipakai untuk Roblox/Craftland. Kuantisasi (`KHR_mesh_quantization`) aktif secara bawaan, maka pakai `-noq`.
```bash
gltfpack -i in.glb -o out.glb -si 0.7 -kn -km -noq
```
