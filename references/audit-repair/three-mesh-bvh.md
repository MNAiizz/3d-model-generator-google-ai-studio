# three-mesh-bvh

Sumber: https://github.com/gkjohnson/three-mesh-bvh  
Lisensi: MIT  
Peran: Query spasial cepat (tabrakan, jarak)

- `new MeshBVH(geometry)` membangun pohon spasial (dapat menyusun ulang index, jadi klon dulu).
- `intersectsGeometry(otherGeometry, geometryToBvh)` mengembalikan `true` bila berpotongan.
- `closestPointToPoint(point, target)` mencari titik permukaan terdekat: dasar pengukuran celah.
- `shapecast` / `bvhcast` untuk query kustom. Mesh yang sepenuhnya di dalam mesh lain tidak dianggap berpotongan.
