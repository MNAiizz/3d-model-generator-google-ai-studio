# threejs-generator

Sumber: https://github.com/wearywas/threejs-generator  
Lisensi: MIT  
Peran: Pola factory createAsset + parameter

- Aset dikembalikan oleh factory `createAsset(THREE, seed, textures, params, addons)` yang menghasilkan `{ root, update?, dispose? }`; `root` wajib.
- Seed, parameter, dan tekstur disimpan agar hasil bisa dibuat ulang dan diedit tanpa generate ulang.
- Kode hasil AI dijalankan terisolasi di Worker browser. Kritik geometri bersifat saran, bukan penolak otomatis.
- Ekspor GLB memakai salinan geometri; callback animasi JavaScript tidak ikut menjadi track animasi.
- GLB yang header-nya valid belum membuktikan impor berhasil di engine lain: uji di engine tujuan.
