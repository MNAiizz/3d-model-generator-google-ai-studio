# sculta

Sumber: https://github.com/wrong-nebula/sculta  
Lisensi: GPL-3.0  
Peran: Modeling CAD lewat CLI, lint, konversi

- Kernel mesh Rust watertight, assert posisi/kinematik, lint geometri, render PNG `quad|front|back|right|left|top|iso`.
- npm: `sculta-3d`.
```bash
sculta eval --strict --critique --out out.glb script.sculta
sculta lint --json script.sculta
sculta inspect part.usdz
sculta convert in.fbx -o out.glb
```
