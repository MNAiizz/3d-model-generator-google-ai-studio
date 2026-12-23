# game-dev-skills

Sumber: https://github.com/Yuki001/game-dev-skills  
Lisensi: Tidak ditemukan file LICENSE  
Peran: Kontrak build deterministik, validasi, preview

Folder `skills/3d-model-generator-by-threejs`.
- Satu modul `buildModel(ctx)` deterministik: pakai RNG ber-seed, bukan `Math.random()`; tanpa import, jaringan, atau `eval`.
- Y ke atas, satuan meter, bidang kontak terbawah di Y=0, beri nama tiap grup/mesh, bagi geometri/material untuk bagian berulang.
- Urutan kerja: build, validasi angka (transform, vertex, normal, bounds, jumlah), ekspor, lalu preview PNG `iso,front,top` dari file HASIL EKSPOR.
- Tinjau siluet, proporsi, grounding, tembus, material, kepadatan wireframe; iterasi hanya pada modul build.
- Hindari `ShaderMaterial` untuk GLB. Hindari skala negatif pada geometri akhir.
