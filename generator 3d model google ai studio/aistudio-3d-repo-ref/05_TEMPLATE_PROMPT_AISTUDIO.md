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
