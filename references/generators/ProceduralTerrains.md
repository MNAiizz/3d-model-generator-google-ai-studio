# ProceduralTerrains

Sumber: https://github.com/ZyFou/ProceduralTerrains  
Lisensi: MIT  
Peran: Terrain dan diorama prosedural

- Tinggi, normal, dan warna biome dihitung di GPU dari tumpukan noise berlapis (noise stack) yang dikompilasi ke GLSL.
- Mode Mini Terrain menyusun diorama persegi/bundar dengan alas potong (cutaway), air terbatas, dan vegetasi.
- Untuk Roblox/Craftland: shader GPU tidak ikut ke GLB, jadi panggang tinggi ke vertex dan warna ke vertex color atau CanvasTexture.
