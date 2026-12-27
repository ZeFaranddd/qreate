# QReate

Your link, your style, ready to scan.

QReate adalah aplikasi web untuk membuat QR code dengan bentuk, warna, dan logo sesuai keinginan. Seluruh proses pembuatan QR berjalan di browser, tanpa akun dan tanpa server.

Situs: https://bikin-qr.vercel.app/

## Fitur

### Isi QR

- Menerima link atau teks apa saja, termasuk emoji dan aksara non-Latin.
- Selama kolom isian kosong, QR mengarah ke https://bikin-qr.vercel.app/ dan kolom ditandai "Default".
- Memakai tingkat koreksi kesalahan H (tertinggi), dengan kapasitas maksimal 1.273 byte.

### Bentuk

- Enam gaya modul: Square, Rounded, Dots, Rows, Columns, dan Liquid.
- Ukuran titik dapat diatur untuk gaya Dots, Rows, dan Columns.
- Bentuk mata: mengikuti gaya, kotak, membulat, atau bulat.
- Warna mata dapat dibedakan dari warna modul.

### Warna

- Isian solid, gradasi linear, radial, angular, diamond, atau gambar.
- Editor gradasi dengan titik warna yang dapat ditambah, digeser, dibalik, dan dihapus, serta delapan preset.
- Color picker bawaan aplikasi dengan pilihan cepat dari warna logo dan tema.
- Pengaturan opasitas dan warna latar belakang. Latar bawaan transparan.
- Pratinjau di atas permukaan putih, transparan, atau gelap.

### Logo

- Unggah, seret, atau tempel (paste) gambar untuk diletakkan di tengah QR.
- Area di sekitar logo dikosongkan mengikuti bentuk gambar atau berbentuk kotak.
- Ukuran logo dan jarak di sekitarnya dapat diatur.
- Warna dari logo: aplikasi mengambil warna dominan logo dan menawarkannya sebagai isian Solid, Linear, Radial, Angular, atau mata beraksen. Warna yang terlalu terang digelapkan agar tetap dapat dipindai.

### Bantuan pemindaian

- Status "scan-ready", "test scan first", atau "hard to scan" berdasarkan kontras warna dan luas area logo.
- Peringatan saat QR transparan berwarna gelap dipratinjau di latar gelap.

Status tersebut hanya perkiraan. Selalu pindai hasil akhir dengan ponsel sebelum dicetak atau dibagikan.

### Ekspor

- Unduh PNG berukuran 512, 1024, 2048, atau 4096 px.
- Unduh SVG.
- Salin gambar ke clipboard.
- Nama berkas mengikuti isi QR.

### Tampilan dan kemudahan pakai

- Klik langsung bagian QR (mata, tengah, atau modul) untuk membuka pengaturannya.
- Lima tema warna halaman. Logo QReate dan ikon tab ikut berubah warna.
- Tombol Shuffle untuk mencoba kombinasi gaya dan warna secara acak.
- Undo, Redo, dan Reset design.
- Desain tersimpan otomatis di browser yang sama.
- Animasi hanya pada bagian QR yang berubah, dan dimatikan bila perangkat memakai pengaturan "reduce motion".
- Menyesuaikan layar desktop dan ponsel.

## Pintasan keyboard

| Tombol                                  | Fungsi                          |
| --------------------------------------- | ------------------------------- |
| Ctrl/Cmd + Z                            | Undo                            |
| Ctrl/Cmd + Shift + Z, atau Ctrl/Cmd + Y | Redo                            |
| Esc                                     | Menutup color picker atau panel |

Pintasan Undo dan Redo tidak aktif saat kursor berada di kolom teks.

## Susunan berkas

| Berkas       | Isi                                               |
| ------------ | ------------------------------------------------- |
| `index.html` | Seluruh aplikasi: HTML, CSS, dan JavaScript       |
| `og.png`     | Gambar pratinjau saat link dibagikan (1200 x 630) |
| `README.md`  | Dokumentasi proyek                                |

## Menjalankan secara lokal

Buka `index.html` di browser. Tidak perlu instalasi atau proses build. Koneksi internet diperlukan untuk memuat library QR dan font.

## Deploy ke Vercel

1. Letakkan `index.html` dan `og.png` di folder utama proyek.
2. Deploy sebagai situs statis, tanpa build command.
3. Jika domainnya berbeda, ubah alamat `bikin-qr.vercel.app` di `index.html` (tag canonical, Open Graph, dan konstanta `DEFAULT_LINK`).

## Teknologi

- HTML, CSS, dan JavaScript tanpa framework.
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) 1.0.0 dari cdnjs untuk menyusun matriks QR.
- Font Unbounded dan Onest dari Google Fonts.
- Canvas dan SVG untuk menggambar serta mengekspor QR.

## Privasi

Isi QR dan gambar yang dipilih diproses di perangkat pengguna dan tidak diunggah oleh aplikasi. Desain disimpan di `localStorage` browser. Browser tetap mengambil library dari cdnjs dan font dari Google Fonts.

## Kompatibilitas

Memerlukan browser modern dengan JavaScript aktif. Fitur salin gambar bergantung pada dukungan clipboard di browser.
