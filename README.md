# Gaiden Template Coffee Shop

Lima template website coffee shop dalam HTML statis dan Tailwind CSS.
Satu berkas per template, tanpa proses build. Salin folder template yang
dipilih, ganti isinya, lalu unggah ke hosting statis mana pun.

Semua nama kedai, menu, harga, alamat, dan foto di repo ini contoh fiktif.
Wajib diganti dengan data usaha Anda yang benar sebelum dipakai publik.
Jangan menerbitkan harga, alamat, atau klaim contoh apa adanya.

## Isi repo

| Folder | Gaya | Cocok untuk |
| --- | --- | --- |
| `template-01` | Roastery krem, indigo, rust | Kedai yang menyangrai biji sendiri dan menjual kantong biji |
| `template-02` | Kedai pagi kuning mentega | Kedai kopi dan sarapan buka pagi |
| `template-03` | Slow bar gelap arang | Bar seduh manual specialty |
| `template-04` | Kopi kebun hijau daun | Kedai yang menonjolkan asal biji dan petani |
| `template-05` | Kedai retro merah krem | Kedai nongkrong dengan acara mingguan |

Berkas `index.html` di root adalah galeri untuk memilih template.
Galeri tidak perlu ikut diunggah bila Anda hanya memakai satu template.

## Cara kerja bisnisnya

Template ini alat pemasaran dan informasi, bukan kasir dan bukan toko
online. Tugasnya menjawab pertanyaan calon pelanggan sebelum mereka datang:
menu apa saja, harga berapa, buka jam berapa, di mana lokasinya, dan apa
bedanya kedai ini dari kedai sebelah. Pemesanan dan pembayaran tetap
terjadi di kedai, lewat WhatsApp, atau lewat platform pesan antar yang
Anda pakai. Bila nanti butuh jualan biji secara online, hubungkan tombol
beli ke toko atau formulir pemesanan Anda, jangan menulis ulang template
ini menjadi aplikasi toko.

## Cara kerja websitenya

- Tiap template satu berkas `index.html`. Gaya memakai Tailwind CSS dari
  CDN (`cdn.tailwindcss.com`) dengan konfigurasi warna dan huruf di bagian
  `<head>` berkas yang sama.
- Tidak ada database, tidak ada server, tidak ada langkah build.
- Animasi muncul saat section masuk layar memakai IntersectionObserver.
  Tanpa JavaScript, seluruh isi tetap terbaca. Pengaturan
  `prefers-reduced-motion` dihormati.
- Formulir kunjungan adalah contoh dan tidak mengirim apa pun. Saat
  dikirim, halaman menampilkan pesan bahwa formulir belum terhubung.
- Foto contoh dari picsum.photos. Ganti dengan foto kedai Anda sendiri,
  idealnya berkas lokal di folder yang sama agar tidak bergantung layanan
  foto pihak ketiga.

## Menjalankan di komputer sendiri

Cara paling cepat: buka `index.html` langsung di browser.

Cara yang lebih mirip hosting, dari folder repo:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`. Untuk satu template saja, buka
`http://localhost:8000/template-01/`.

## Mengganti isi

1. Salin folder template pilihan Anda ke tempat kerja baru.
2. Ganti judul halaman dan meta description di `<head>`.
3. Ganti nama kedai di navigasi, hero, dan footer.
4. Ganti menu dan harga. Harga contoh ditandai kata contoh di beberapa
   tempat, periksa satu per satu sampai tidak ada yang tertinggal.
5. Ganti alamat, jam buka, dan nomor telepon di bagian kunjungan, lalu
   tambahkan tautan peta yang benar.
6. Ganti semua foto contoh dan teks `alt` fotonya.
7. Hapus pita pemberitahuan template contoh di bawah navigasi hanya
   setelah semua data fiktif terganti.
8. Warna utama diatur di `tailwind.config` pada `<head>`: `ink` untuk teks,
   `paper` untuk latar, `accent` untuk warna penekanan, `muted` untuk teks
   sekunder. Periksa kontras teks di atas warna baru, target minimal 4,5
   banding 1 untuk teks biasa.

## Menghubungkan formulir

Formulir memakai atribut `data-contoh` dan dicegat JavaScript di bawah
berkas. Untuk menghubungkannya, pilih salah satu:

- Formspree atau layanan formulir sejenis: buat formulir di layanan itu,
  lalu ubah tag form menjadi
  `<form action="https://formspree.io/f/XXXX" method="post">` dan hapus
  atribut `data-contoh`.
- Netlify Forms: tambahkan atribut `data-netlify="true"` dan `name` pada
  form, hapus `data-contoh`, lalu deploy ke Netlify.
- API sendiri: ganti isi penangan submit di JavaScript bawah berkas dengan
  `fetch` ke endpoint Anda. Jangan menaruh kunci API rahasia di berkas ini,
  semua yang tertulis di HTML bisa dibaca pengunjung.

## Menghubungkan ke website lain

- Tombol pesan antar: arahkan tautan ke halaman kedai Anda di platform
  pesan antar.
- WhatsApp: tautan `https://wa.me/62xxxxxxxxxx` dengan nomor Anda.
  Jangan memakai nomor contoh dari template.
- Instagram dan peta: tautan biasa di footer atau bagian kunjungan.
- Bila kedai punya sistem kasir atau ERP, website ini tidak terhubung ke
  sana secara bawaan. Menu dan harga di sini ditulis tangan, jadi
  perbarui dua tempat setiap harga berubah, atau minta dibuatkan halaman
  menu yang membaca API sistem Anda.

## Tailwind untuk produksi

CDN Tailwind cocok untuk mencoba dan untuk situs kecil, tetapi Tailwind
sendiri menyatakan CDN bukan untuk produksi karena berkasnya besar dan
bergantung jaringan pengunjung. Untuk produksi, bangun CSS sendiri:

```bash
npm install -D tailwindcss@3
npx tailwindcss -i input.css -o output.css --content "./index.html"
```

Lalu ganti script CDN dengan `<link rel="stylesheet" href="output.css">`
dan pindahkan warna serta huruf dari `tailwind.config` di HTML ke berkas
konfigurasi Tailwind. Kelas yang dipakai template ini kelas utilitas
standar, jadi hasil bangunannya kecil.

## Dependensi dan versi

- Tailwind CSS lewat CDN `cdn.tailwindcss.com`, jalur versi 3.
- Tidak ada dependensi JavaScript lain.
- Foto contoh: picsum.photos, hanya untuk pratinjau.
- Browser modern dengan dukungan IntersectionObserver untuk animasi.
  Tanpa itu halaman tetap berfungsi.

## Referensi dan kredit

Template-01 mengikuti arah desain dan struktur
[8bsite/coffee-roaster-website-template](https://github.com/8bsite/coffee-roaster-website-template)
yang berlisensi MIT, dibangun ulang dari nol sebagai HTML dan Tailwind
dengan teks Bahasa Indonesia. Nama, menu, harga, dan fakta demo referensi
tidak dipakai. Empat template lain variasi struktur yang sama untuk jenis
kedai berbeda.

## Lisensi

MIT, lihat berkas `LICENSE`. Boleh dipakai untuk usaha sendiri maupun
klien, termasuk komersial, dengan menyertakan pemberitahuan lisensi.
