# Mesin Bensin 4-Tak — 3D Explainer

Web animasi 3D interaktif cara kerja mesin bensin 4-tak, gaya explainer cerah:
blok kuning cutaway tepian merah, latar biru muda studio, narasi karaoke bahasa Indonesia.

## Fitur

- Model 3D mesin 1 silinder: blok cutaway, piston + ring, stang piston, poros engkol,
  flywheel, katup hisap/buang + pegas, busi, saluran hisap & knalpot.
- Kinematika slider-crank akurat, siklus penuh 720° (2 putaran kruk).
- 5 babak auto-play: Intro → 1. Hisap (0–180°) → 2. Kompresi (180–360°) →
  3. Usaha (360–540°) → 4. Buang (540–720°), narasi karaoke kata demi kata.
- Partikel gas berubah warna per langkah: biru (hisap), jingga (kompresi),
  kilatan ledakan + api busi (usaha), abu (buang).
- HUD: judul, derajat putaran kruk, bar tekanan (TEK) & suhu, scrubber 0–720°.
- Kontrol: tombol babak, Pause/Play, kecepatan 0.5×/1×/2×, mode Cutaway/Terbuka/Tembus,
  Label nama bagian, SFX sintetis (Web Audio), Auto Cam, orbit drag + pinch zoom.
- Responsif portrait untuk HP, UI bahasa Indonesia.

## Cara pakai

Buka `index.html` di browser (butuh internet untuk CDN Three.js), atau host sebagai
GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Teknologi

Satu file HTML, [Three.js](https://threejs.org/) via CDN (importmap jsdelivr),
tanpa build step, tanpa watermark.
