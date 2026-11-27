<h1 align="center">🛍️ Katalog Produk Digital</h1>
<p align="center">
  Katalog online toko komputer dengan <b>perbandingan spesifikasi</b> antar produk<br>
  dan <b>video pendek (shorts)</b> produk, lengkap dengan panel pengelola.<br>
  <i>Tugas Kuliah · Universitas Dipa Makassar</i>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/Blade-F05340?style=flat-square&logo=laravel&logoColor=white" alt="Blade">
  <img src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black" alt="Alpine.js">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare R2">
</p>

> 🔒 Source code bersifat **private**. Repo ini adalah etalase project: deskripsi, fitur, dan tangkapan layar.

![Katalog](screenshots/katalog.png)

## Latar Belakang

Pembeli komputer sering bingung membandingkan spesifikasi antar laptop, dan toko kewalahan menjawab pertanyaan yang sama berulang kali. Katalog ini menampilkan produk dengan spesifikasi terstruktur supaya pembeli bisa menelusuri dan membandingkan sendiri.

## Fitur Utama

- **Katalog publik**: pencarian, filter kategori, dan pengurutan produk.
- **Spesifikasi terstruktur per kategori**: atribut seperti prosesor, RAM, dan storage diatur pengelola.
- **Bandingkan produk**: dua produk berdampingan, atribut demi atribut.
- **Shorts**: video pendek produk ala media sosial, plus galeri foto dengan zoom.
- **Panel pengelola**: import master produk dari Excel (dengan pratinjau), kelola publikasi, foto, video, spesifikasi, dan pengguna.
- **Bagikan katalog**: QR code dan halaman cetak.
- **Penyimpanan media** lokal atau Cloudflare R2.

## Tangkapan Layar

### Katalog Publik

| Detail & Spesifikasi | Bandingkan Produk |
|---|---|
| ![Detail](screenshots/detail.png) | ![Bandingkan](screenshots/compare.png) |

| Shorts (Video Produk) | Tampilan HP |
|---|---|
| ![Shorts](screenshots/shorts.png) | <img src="screenshots/mobile.png" width="260" alt="Tampilan HP"> |

### Panel Pengelola

![Dashboard pengelola](screenshots/admin-dashboard.png)

| Import Master Produk (Excel) | Publikasi Produk |
|---|---|
| ![Import master](screenshots/admin-master.png) | ![Publikasi](screenshots/admin-publikasi.png) |

| Definisi Spesifikasi per Kategori |
|---|
| ![Definisi spesifikasi](screenshots/admin-spesifikasi.png) |

<sub>Data produk pada tangkapan layar adalah data uji coba; sebagian produk belum memiliki foto.</sub>

## Teknologi

| Bagian | Teknologi |
|---|---|
| Framework | Laravel 13 (Blade) |
| Antarmuka | Tailwind CSS 4, Alpine.js |
| Database | MySQL |
| Media | Penyimpanan lokal privat / Cloudflare R2 |

---

<p align="center">Dibuat oleh <a href="https://github.com/kmpery-id">Km Pery Permana</a> · Makassar</p>
