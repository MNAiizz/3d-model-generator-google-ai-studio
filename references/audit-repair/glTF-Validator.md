# glTF-Validator

Sumber: https://github.com/KhronosGroup/glTF-Validator  
Lisensi: Apache-2.0  
Peran: Validasi spesifikasi glTF 2.0

Tersedia versi web (di browser): https://github.khronos.org/glTF-Validator
```bash
gltf_validator -o model.glb        # laporan JSON ke stdout
gltf_validator -a model.glb        # cetak semua pesan
```
Exit code bukan nol bila ada error. Validator mengecek format, bukan estetika, clipping, atau bagian melayang.
