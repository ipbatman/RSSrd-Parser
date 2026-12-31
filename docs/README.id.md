# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · **Bahasa Indonesia** · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Ikon RSSrd Parser Studio](../icons/icon-128.png)

**Editor visual templat ekstraksi artikel untuk [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio membantu mengatur pemrosesan halaman web dari masing-masing sumber tanpa memeriksa HTML secara manual. Pengguna memilih kontainer artikel, menandai blok yang tidak diperlukan, memeriksa hasilnya, dan mengekspor aturan ke JSON. RSSrd menggunakan templat ini saat memuat teks lengkap artikel dari situs yang bersangkutan.

Ekstensi ini berfungsi di Google Chrome dan Microsoft Edge berbasis Manifest V3. Tidak diperlukan server terpisah.

## Fitur

- Pemilihan visual isi artikel dan elemen yang akan dikecualikan.
- Navigasi antara elemen HTML induk dan anak.
- Pembuatan selektor CSS secara otomatis dengan mempertimbangkan konteks elemen induk.
- Penyuntingan selektor secara manual.
- Diagnostik jumlah kecocokan dan pratinjau isi kontainer yang ditemukan.
- Penyempurnaan selektor yang terlalu luas.
- Deteksi konflik antara kontainer yang dipilih dan elemen leluhur yang dikecualikan.
- Pratinjau teks berdasarkan DOM saat ini dan secara terpisah berdasarkan HTML sumber.
- Penyimpanan draf secara lokal untuk setiap domain.
- Impor dan ekspor templat dalam format JSON v1.

## Instalasi

**Versi saat ini: 0.2.0.**

1. Ekstrak arsip `RSSrd-Parser-Studio-v0.2.0.zip` ke folder terpisah. Arsip hanya berisi ekstensi browser, tanpa aplikasi Android RSSrd.
2. Buka halaman pengelolaan ekstensi:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Aktifkan **Mode developer**.
4. Klik **Muat yang belum dipaketkan**.
5. Pilih folder `parser-studio` yang berisi berkas `manifest.json`.
6. Jika perlu, sematkan ikon RSSrd Parser Studio ke bilah alat browser.

Untuk memperbarui, ganti berkas ekstensi yang terpasang dengan versi baru, klik tombol muat ulang ekstensi, dan segarkan halaman web yang terbuka.

Rilis di toko ekstensi resmi belum tersedia.

## Membuat templat

### 1. Buka artikel

Buka halaman publikasi sumber yang diinginkan dan klik ikon Parser Studio. Editor akan muncul di atas halaman yang terbuka. Mengklik ikon sekali lagi atau tombol tutup akan menonaktifkan editor.

### 2. Atur cakupan penerapan

Tentukan nama templat, domain, dan pola jalur URL.

| Bidang | Contoh | Tujuan |
| --- | --- | --- |
| Nama | Smart-Lab | Nama templat |
| Domain | `smart-lab.ru` | Nama host yang persis |
| Pola alamat | `/blog/news/*` | Bagian situs tempat aturan berlaku |

Pola `/*` mencakup semua jalur situs. Jika sumber menggunakan tata letak berbeda untuk berita dan ulasan, buat berkas templat terpisah untuk bagian-bagian tersebut.

### 3. Pilih isi artikel

1. Klik **+ Isi artikel**.
2. Arahkan kursor ke teks utama dan klik elemen yang diinginkan.
3. Jika perlu, gunakan tombol **↑ Induk** dan **↓ Anak** untuk memperjelas batas blok.
4. Klik **Tambahkan**.

Ekstensi akan membuat selektor CSS dan memasukkannya ke bidang “Isi artikel”. Beberapa kontainer dapat dipilih; kecocokan yang bertumpuk tidak boleh menggandakan teks.

### 4. Kecualikan blok yang tidak diperlukan

Klik **− Pengecualian**, pilih blok iklan, rekomendasi, formulir masuk, atau elemen lain yang tidak diperlukan, lalu klik **Tambahkan**.

Ulangi tindakan untuk blok lainnya. Anda juga dapat memasukkan selektor CSS secara manual, satu per baris.

| Selektor | Yang dipilih |
| --- | --- |
| `.advertisement` | Elemen dengan kelas advertisement |
| `#login-form` | Elemen dengan ID login-form |
| `form[action="/login/"]` | Formulir dengan atribut action yang ditentukan |
| `div.topic > div.content` | Kontainer content langsung di dalam topic |

Pengecualian berlaku dalam konten yang dipilih. Jika elemen yang dikecualikan merupakan leluhur kontainer yang dipilih, editor akan menyarankan penyempurnaan pilihan agar kompatibel dengan RSSrd.

### 5. Periksa selektor

Di bagian **Pemeriksaan selektor**, editor menampilkan:

- jumlah kecocokan setiap selektor;
- kontainer yang ditemukan dan cuplikan teksnya;
- kontainer yang disertakan dan dikecualikan;
- pengecualian yang beririsan dengan isi artikel;
- konflik kompatibilitas.

Jika satu selektor menemukan beberapa blok, gunakan tombol **Pertahankan hanya blok ini** di sebelah kontainer yang diinginkan. Editor akan mencoba menemukan selektor yang lebih tepat.

Jika ada konflik pengecualian leluhur, perjelas selektor isi artikel atau klik **Kecualikan kontainer secara langsung**. Ekspor diblokir selama konflik belum diselesaikan.

### 6. Periksa hasil

Klik **Pratinjau** untuk melihat teks yang diekstrak dari DOM halaman saat ini.

Kemudian klik **HTML sumber**. Ekstensi akan mencoba memuat ulang halaman tanpa mengirim kredensial dan memeriksa selektor terhadap HTML yang diperoleh tanpa menjalankan JavaScript.

Hal ini sangat penting untuk situs dengan tata letak dinamis: beberapa elemen ada di browser tetapi tidak terdapat dalam HTML yang diterima RSSrd.

Periksa templat pada beberapa publikasi sumber. Draf disimpan secara lokal untuk domain saat ini.

### 7. Ekspor JSON

Klik **Ekspor JSON**. Browser akan mengunduh berkas seperti `smart-lab.ru.rssrd.json`.

Editor memblokir ekspor jika mendeteksi konflik pengecualian leluhur, hasil kosong pada halaman saat ini, atau tidak adanya teks dalam HTML sumber yang telah diperiksa. Jika terdapat beberapa kontainer hasil, ekstensi akan meminta konfirmasi ekspor.

Untuk mengubah templat yang telah dibuat, klik **Impor JSON** dan pilih berkas dengan satu aturan dalam format v1.

## Menerapkan templat di RSSrd

Pada versi RSSrd yang mendukung templat khusus:

1. Pindahkan berkas JSON ke perangkat Android.
2. Buka **Pengaturan → Templat parsing**.
3. Pilih **Impor JSON**.
4. Tentukan berkas dan muat ulang teks lengkap artikel jika fitur tersebut tersedia dalam versi aplikasi Anda.

RSSrd mencocokkan domain dan jalur artikel dengan aturan templat, mengekstrak kontainer yang dipilih, dan menghapus elemen yang dikecualikan. Jika tidak ada aturan yang sesuai atau hasil yang dapat digunakan, aplikasi dapat menggunakan parser otomatis bawaan.

> Parser Studio tidak menggantikan RSSrd dan tidak mengubah umpan RSS itu sendiri. Untuk menggunakan JSON diperlukan versi RSSrd yang mendukung format templat v1. Ketersediaan fitur parsing ulang, pencadangan, dan pengelolaan templat bergantung pada versi aplikasi Android.

## Format JSON v1

Contoh templat untuk Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Bidang | Tipe | Tujuan |
| --- | --- | --- |
| `version` | Angka | Versi format, saat ini 1 |
| `name` | String | Nama templat |
| `hosts` | Array string | Nama host yang diizinkan |
| `rules` | Array objek | Aturan untuk bagian situs |
| `rules[].path` | String | Pola jalur URL |
| `rules[].body` | Array string | Selektor CSS untuk konten |
| `rules[].exclude` | Array string | Selektor CSS untuk pengecualian, dapat kosong |

Domain harus cocok persis. Karakter `*` dalam pola jalur sesuai dengan rangkaian karakter apa pun. Parameter kueri dan fragmen URL tidak termasuk dalam pola.

Di editor saat ini, satu aturan dapat diimpor dan diekspor pada satu waktu. JSON v1 mengizinkan beberapa aturan, tetapi editor tidak menimpa berkas dengan beberapa aturan: impor tersebut ditolak tanpa kehilangan data.

Contoh:

- [Contoh umum](example.rssrd.json)
- [Templat Smart-Lab](smart-lab.example.rssrd.json)

## Mengatasi masalah umum

### Formulir masuk muncul dalam artikel

Di Smart-Lab, selektor umum `div.content` cocok dengan isi artikel dan blok masuk.

Gunakan selektor yang lebih tepat:

```css
div.topic > div.content
```

Di bagian diagnostik Anda dapat melihat kedua kecocokan dan mempertahankan kontainer yang diinginkan. Pengecualian tambahan `#login-form` hanya bermanfaat jika blok terkait benar-benar beririsan dengan isi artikel yang dipilih.

### Teks ada di browser, tetapi RSSrd tidak menerimanya

Periksa HTML sumber. Jika publikasi dimuat melalui JavaScript atau memerlukan autentikasi, struktur HTML yang tersedia untuk RSSrd dapat berbeda dari DOM browser. Templat tidak menjalankan JavaScript dan tidak memberikan akses ke konten terbatas.

## Verifikasi di VirusTotal

Per 31 Desember 2026, tidak satu pun dari 65 mesin pemindai menandai berkas sebagai berbahaya (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 bita
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`