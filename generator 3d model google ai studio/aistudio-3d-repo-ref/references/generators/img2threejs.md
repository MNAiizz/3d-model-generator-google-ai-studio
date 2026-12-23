# img2threejs

Sumber: https://github.com/img2threejs/img2threejs  
Lisensi: Apache-2.0  
Peran: Rekonstruksi model dari satu gambar

- Amati gambar dulu, lalu tentukan cara konstruksi, titik kontak, dan material tiap bagian sebelum menulis kode.
- Spesifikasi memuat hierarki, material, pencahayaan, pivot, socket, dan titik aksi.
- Gunakan geometri kontinu per wilayah; jangan tempel primitif melayang di tempat yang butuh volume menyatu.
- Ukuran dipanggang ke vertex, terpisah dari transform pivot. Celah antar koordinat bagian membuat tampilan melayang.
- Bandingkan dari sudut kamera yang sama, revisi fitur yang masih salah, dan sebutkan bagian yang tidak diketahui.
- Nilai metalness/roughness per material hanyalah titik awal, bukan angka pasti.
- Jalur bertekstur di sumber memakai layanan berbayar eksternal; itu tidak dipakai di sini.
