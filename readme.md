# KabarKini — Portal Berita

**KabarKini** adalah antarmuka web portal berita berbasis HTML5 dan CSS3 murni yang dirancang untuk menyajikan informasi secara terstruktur, bersih, dan responsif di berbagai ukuran layar (desktop maupun perangkat mobile)

## Fitur & Anotasi Area Wireframe

Tata letak halaman dibagi menjadi 10 komponen utama yang memiliki fungsi spesifik:

1. **Header / Logo**: Menampilkan identitas portal (`KabarKini.`) beserta informasi tanggal dan slogan di bilah atas (*topline*), sekaligus berfungsi sebagai tombol kembali ke halaman utama.
2. **Navigasi Kategori**: Menu navigasi utama untuk berpindah antar kanal berita (**Beranda**, **Nasional**, **Internasional**, **Teknologi**, **Olahraga**, dan **Hiburan**).
3. **Pencarian**: Tombol pencarian cepat di bagian header untuk membantu pengguna mencari artikel berdasarkan kata kunci.
4. **Bar Berita Terkini (*Breaking News*)**: Pita pengumuman khusus di bagian atas konten untuk menyoroti informasi terbaru hari ini.
5. **Berita Utama (*Lead Story*)**: Area utama berukuran besar yang menonjolkan satu artikel unggulan lengkap dengan gambar, label kategori, judul utama, ringkasan (*excerpt*), serta tanggal dan estimasi waktu baca.
6. **Berita Pilihan**: Kolom samping di bagian atas yang menampilkan daftar artikel rekomendasi lengkap dengan gambar *thumbnail*, kategori, judul singkat, dan waktu terbit.
7. **Berita Terbaru**: Daftar artikel yang disusun secara kronologis berdasarkan waktu publikasi, dilengkapi tautan *Lihat semua*
8. **Terpopuler**: Daftar peringkat artikel yang paling banyak diminati pembaca (01, 02, 03).
9. **Berlangganan (*Newsletter*)**: Formulir pendaftaran alamat email pada bilah samping agar pembaca dapat menerima pembaruan berita secara berkala.
10. **Footer**: Bagian penutup halaman yang memuat identitas singkat portal dan keterangan hak cipta (`© 2026 KabarKini`).

## Perilaku Tata Letak Responsif

Desain menggunakan pendekatan *responsive layout* dengan *breakpoint* pada lebar layar `800px`[cite: 3, 4]:

* **Tampilan Desktop (`> 800px`)**: Menggunakan tata letak grid dua kolom (rasio `1.8fr : 1fr`) untuk memisahkan area konten utama di sisi kiri dan bilah samping (*Berita Pilihan*, *Terpopuler*, dan *Berlangganan*) di sisi kanan agar ruang layar termanfaatkan secara optimal.
* **Tampilan Mobile (`≤ 800px`)**: Susunan grid berubah menjadi satu kolom penuh agar mudah dibaca pada layar kecil. Navigasi kategori dapat digeser secara horizontal (*horizontal scroll*), label teks tombol pencarian disembunyikan menyisakan ikon, serta ringkasan pada kartu berita terbaru diringkas agar tampilan tetap ringkas.


## ANOTASI AREA WIREFRAME

1. Header / Logo: identitas portal dan tombol kembali ke halaman utama.
2. Navigasi kategori: berpindah ke kanal Beranda, Nasional, Internasional, Teknologi, Olahraga, dan Hiburan.
3. Pencarian: membantu pengguna mencari berita berdasarkan kata kunci.
4. Bar berita terkini: menampilkan informasi atau pengumuman paling baru.
5. Berita utama: menonjolkan satu artikel utama beserta gambar, judul, ringkasan, kategori, dan waktu terbit.
6. Berita pilihan: menampilkan beberapa artikel rekomendasi.
7. Berita terbaru: daftar artikel yang diurutkan berdasarkan waktu publikasi.
8. Terpopuler: daftar artikel yang paling banyak diminati pembaca.
9. Berlangganan: area pendaftaran email untuk menerima informasi terbaru.
10. Footer: informasi singkat dan hak cipta portal.


## Dokumentasi Wireframe

### Tampilan Desktop
![Wireframe Desktop](Dokumentasi/wireframe_desktop.png)

### Tampilan Mobile
![Wireframe Mobile](Dokumentasi/wireframe_mobile.png)


## Struktur Proyek

```text
kabarkini/
├── index.html          # Struktur semantik utama halaman portal berita
├── css/
│   └── style.css       # Pengaturan gaya visual, variabel warna, grid, dan media query
└── README.md           # Dokumentasi proyek


