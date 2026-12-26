# Palung: landing page parfum, 12 keyword

Landing page parfum pria (tetap nyaman untuk unisex) dengan adegan 3D yang berubah dari mainan plastik menjadi laut badai, satu keyword teknis demi satu keyword.

![Botol parfum Palung di laut badai](preview.jpg)

Idenya: "bikin yang epik" itu harapan, bukan prompt. Sebut nama tekniknya, lalu beri angka.

## 12 keyword

| No | Keyword | Efeknya |
|---|---|---|
| 1 | Gerstner Waves | Lembaran biru jadi lautan |
| 2 | Buoyancy | Botol ikut terombang-ambing |
| 3 | Jacobian Foam | Puncak ombak berbuih |
| 4 | PBR Materials | Plastik jadi kaca basah |
| 5 | Subsurface Glow | Cairan menyala dari dalam |
| 6 | GPU Instancing | Satu karang jadi gugusan |
| 7 | Depth Absorption | Laut punya kedalaman |
| 8 | Raymarched Clouds | Badai datang |
| 9 | GPU Particles | Hujan dan percikan air |
| 10 | Fractal Lightning | Petir membelah langit |
| 11 | Voronoi Fracture | Karang pecah berkeping |
| 12 | Inverse Kinematics | Tentakel meraih botol |

Prompt lengkapnya bisa disalin dari bagian bawah halaman.

## Menjalankan

Tidak perlu build. Buka `index.html` di browser, atau:

```bash
npx serve .
```

Butuh internet untuk memuat Three.js 0.147.0 (jsDelivr) dan Google Fonts, serta browser dengan WebGL 2.

## Catatan

- Semua isi ada di satu file: `index.html`.
- Resolusi turun otomatis kalau fps rendah, dan animasi berhenti kalau `prefers-reduced-motion` aktif.
- Merek, produk, dan harga di halaman ini rekaan.
- Konsep before-after per keyword terinspirasi dari [reel @kelasngedit.ai](https://www.instagram.com/reel/DhXVjrwu5qW/).
