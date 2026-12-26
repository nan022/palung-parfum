# Palung: landing page parfum

Landing page parfum pria yang nyaman untuk unisex, dengan foto produk realistis, tiga tahap aroma, pilihan ukuran, dan keranjang belanja.

![Halaman pembuka Palung](preview.jpg)

Lihat langsung: https://nan022.github.io/palung-parfum/

## Konsep prompt

"Foto parfum mewah" terlalu luas. Sebut istilah teknis yang spesifik, lalu beri angka:

| Tujuan | Yang ditulis di prompt |
|---|---|
| Label tajam, latar lembut | `100 mm macro, f/5.6` |
| Tepi kaca tegas | `dark-field lighting, strip softbox, black flags` |
| Botol menyatu dengan tempatnya | `caustics, mirror reflection, Fresnel falloff` |
| Tangan terlihat asli | `visible skin texture, 85 mm, f/2.8` |
| Botol konsisten di semua foto | Foto pertama dipakai sebagai gambar acuan |

## Menjalankan

Tidak perlu build. Jalankan `npx serve .` lalu buka alamat yang muncul.

Untuk mengganti foto, timpa file di folder `img/` dengan nama yang sama.

## Animasi

- Foto pembuka digerakkan shader WebGL: ombak, awan, kabut, dan pantulan. File `*-topeng.png` memisahkan botol dari laut, dan `*-latar.jpg` berisi latar tanpa botol. Kalau mengganti foto pembuka, kedua file ini harus dibuat ulang.
- Bagian aroma memakai cahaya yang berpindah mengikuti scroll.
- Semua animasi mati kalau `prefers-reduced-motion` aktif.
- Buka lewat server lokal, bukan klik dua kali `index.html`, supaya foto pembukanya bergerak.

## Catatan

- Pembayaran belum aktif. Isi keranjang hanya disimpan di browser pengunjung.
- Merek, produk, spesifikasi, dan harga di halaman ini rekaan. Foto dibuat dengan AI.
- Konsep prompt per keyword terinspirasi dari [reel @kelasngedit.ai](https://www.instagram.com/reel/DhXVjrwu5qW/).
