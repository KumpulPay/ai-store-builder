# Panduan Penggunaan KumpulPay Store Builder

Panduan ini menjelaskan proses membuat identitas brand, menyiapkan kebijakan, mendaftarkan toko di KumpulPay, mengisi pengaturan toko, menambahkan produk, hingga membuka toko melalui perangkat mobile.

## Gambaran proses

Proses dibagi menjadi empat tahap:

1. **Bangun brand dengan ChatGPT** — hasilkan identitas brand, data brand, palet warna, aset visual, dan Project Instructions khusus brand.
2. **Buat kebijakan toko** — hasilkan lima dokumen kebijakan sebagai draf yang dapat disesuaikan.
3. **Daftarkan dan atur toko di KumpulPay** — lengkapi profil, konfigurasi tampilan, dan publikasikan toko.
4. **Buat katalog produk dan akses toko dari mobile** — masukkan produk, periksa tampilan, lalu gunakan aplikasi yang tersedia.

> **Penting:** AI menyiapkan konsep dan konten. Pendaftaran akun, pengisian dashboard, verifikasi data, persetujuan organisasi, dan publikasi tetap dilakukan oleh pengguna melalui platform KumpulPay. Jangan menganggap toko sudah aktif sebelum status dan hasilnya diperiksa di dashboard.

## Persiapan

Sebelum memulai, siapkan:

- Akun ChatGPT yang dapat menggunakan fitur Projects.
- Akses ke repository [KumpulPay/ai-store-builder](https://github.com/KumpulPay/ai-store-builder).
- Koneksi GitHub atau cara lain yang benar-benar memungkinkan ChatGPT membaca file repository. Jika menggunakan unggahan file, sertakan file instruksi dan sumber knowledge/skills yang relevan.
- Informasi usaha yang sudah diketahui, jika bisnis telah berjalan.
- Logo brand yang sudah digunakan, jika bisnis telah memiliki identitas.

**Perlu diketahui:** menuliskan URL repository di prompt atau Project Instructions tidak otomatis memberikan ChatGPT akses untuk membaca isinya. Pastikan repository benar-benar dapat diakses melalui GitHub connector atau file yang disediakan di Project.

---

## Tahap 1 — Membangun brand dengan ChatGPT

### 1. Siapkan ChatGPT Project

1. Masuk ke ChatGPT.
2. Buat Project baru.
3. Beri nama Project, misalnya **Bisnis Saya**.
4. Pastikan repository KumpulPay Store Builder tersedia untuk dibaca oleh ChatGPT melalui koneksi atau file yang didukung.

Project berfungsi sebagai ruang kerja agar instruksi dan hasil pembuatan brand dapat digunakan kembali pada tahap berikutnya.

### 2. Mulai dengan prompt sederhana

Jelaskan jenis toko atau usaha yang ingin dibuat. Tidak perlu menulis brief panjang. AI akan mengembangkan konsep brand dan mengambil keputusan kreatif yang wajar berdasarkan kategori usaha.

Contoh prompt:

- "Saya ingin membuat toko online fashion wanita."
- "Saya ingin membuat toko online sepatu wanita."
- "Saya ingin membuat toko online sepatu laki-laki."
- "Saya ingin membuat toko online perlengkapan bayi."
- "Saya ingin membuat toko online skincare dan kosmetik."
- "Saya ingin membuat toko online makanan ringan."
- "Saya ingin membuat toko online perlengkapan olahraga."
- "Saya ingin membuat toko online aksesoris gadget."
- "Saya ingin membuat toko online produk kerajinan lokal."
- "Saya ingin membuat toko online perlengkapan rumah."

Gunakan prompt lengkap berikut agar AI diarahkan menggunakan repository sebagai sumber pengetahuan dan prosedur:

> Saya ingin membuat toko online [jenis produk] [target pelanggan].  
> Jadikan repository KumpulPay/ai-store-builder sebagai core knowledge dan skills.

Contoh:

> Saya ingin membuat toko online sepatu laki-laki.  
> Jadikan repository KumpulPay/ai-store-builder sebagai core knowledge dan skills.

Untuk bisnis yang sudah berjalan, jelaskan kondisi usaha yang sebenarnya. AI akan meminta nama brand dan logo sebagai data minimum, lalu mempertahankan identitas tersebut.

### 3. Periksa hasil Step 1

AI akan menyusun identitas dan kebutuhan awal brand. Pastikan hasil yang diberikan mencakup:

- **Identitas Brand:** kategori usaha, target pelanggan, positioning, kepribadian, dan gaya komunikasi.
- **Data Brand:** nama brand, tagline, deskripsi, SEO title, SEO description, dan SEO keyword.
- **Brand Color:** delapan field warna dengan kode HEX.
- **Aset Visual:** favicon, logo brand, Banner Logo, dan Hero Banner beranda.
- **Project Instructions:** Brand Core khusus brand yang siap disalin ke Project Instructions.

Periksa nama brand dan penulisan konten. Untuk informasi bisnis yang belum diketahui, pastikan AI menandainya sebagai usulan atau hal yang perlu diverifikasi.

### 4. Pasang Project Instructions khusus brand

1. Temukan bagian **Project Instructions — Brand Core** pada hasil Step 1.
2. Salin seluruh isi blok Brand Core, mulai dari judul nama brand sampai aturan workflow.
3. Buka pengaturan Project **Bisnis Saya**.
4. Tempelkan isi tersebut pada kolom **Project Instructions**.
5. Simpan perubahan.

Gunakan satu blok Brand Core secara utuh. Jangan menyalin catatan estimasi atau penjelasan di luar blok ke dalam Project Instructions.

Project Instructions khusus brand membantu menjaga konsistensi nama, positioning, warna, gaya komunikasi, dan aturan pembuatan konten pada percakapan berikutnya.

### 5. Finalisasi aset visual

Setelah identitas brand ditetapkan, kirim prompt:

> Buatkan favicon dan banner final.

AI akan menindaklanjuti aset visual sesuai spesifikasi repository. Periksa setiap aset dan pastikan penggunaannya tepat:

- **Favicon:** ikon kecil untuk identitas tab/browser.
- **Logo Brand:** logo utama.
- **Banner Logo:** identitas brand untuk area header.
- **Hero Banner Beranda:** banner promosi untuk bagian utama halaman beranda, dengan identitas brand, headline, dan CTA di dalam desain.

Jika aset sudah dihasilkan pada Step 1, perintah ini digunakan untuk menyelesaikan atau memfinalisasi aset yang belum selesai, bukan membuat identitas brand baru. Simpan file hasil generasi agar mudah diunggah ke dashboard.

### 6. Buat kebijakan toko — Step 2

Kirim prompt:

> Lanjutkan ke STEP 2.

AI akan membuat lima dokumen:

1. Syarat dan Ketentuan.
2. Kebijakan Privasi.
3. Kebijakan Pengiriman.
4. Pengembalian dan Refund.
5. Kebijakan Pembayaran.

Salin dan simpan seluruh dokumen tersebut. Sebelum dipublikasikan, periksa placeholder dan usulan yang membutuhkan data nyata, seperti alamat, kontak, waktu pengiriman, batas pengajuan pengembalian, proses refund, dan praktik pengelolaan data.

Dokumen yang dihasilkan merupakan draf awal. Pemilik toko bertanggung jawab memeriksa kesesuaiannya dengan operasional usaha dan meminta tinjauan hukum jika diperlukan.

---

## Tahap 2 — Mendaftarkan brand ke KumpulPay

### 7. Daftarkan akun Toko Online Mandiri

1. Buka halaman pendaftaran: https://app-commerce.kumpulpay.com/auth/register
2. Ikuti formulir pendaftaran pada platform.
3. Pilih atau pastikan segmen pendaftaran **Toko Online Mandiri** jika pilihan segmen ditampilkan.
4. Lengkapi data akun dan organisasi sesuai kondisi sebenarnya.
5. Selesaikan proses pendaftaran dan masuk ke admin panel toko.

Gunakan informasi yang valid dan dapat diverifikasi. Jangan mengisi data legal atau kontak dengan informasi rekaan.

---

## Tahap 3 — Mengatur toko di admin panel

Setelah berhasil masuk, lengkapi profil dan konfigurasi toko secara berurutan.

### 8. Lengkapi Profile Saya

Buka menu **Pengaturan → Profile Saya**.

Isi data profil pengguna sesuai informasi sebenarnya, periksa kembali setiap kolom, lalu simpan.

### 9. Lengkapi Profile Organisasi

Buka menu **Pengaturan → Profile Organisasi**.

Isi informasi organisasi atau usaha secara lengkap dan akurat, kemudian simpan. Pastikan informasi kontak dan data pendukung yang diperlukan sudah benar.

### 10. Tunggu approval organisasi/toko

Setelah data organisasi lengkap, admin KumpulPay akan melakukan proses pemeriksaan dan approval.

Pantau status pengajuan melalui dashboard atau kanal komunikasi resmi KumpulPay. Lanjutkan konfigurasi yang membutuhkan persetujuan setelah statusnya memenuhi ketentuan platform.

### 11. Isi Store Profile

Buka menu **Kelola Toko → Store Profile**.

Pindahkan data dari hasil AI, terutama:

- Nama brand.
- Tagline.
- Deskripsi toko.
- Informasi identitas lain yang tersedia pada form.

Unggah logo atau aset identitas yang sesuai dengan field yang tersedia. Sesuaikan dengan label dan ketentuan aktual pada dashboard.

### 12. Atur Beranda Toko

Buka menu **Kelola Toko → Beranda Toko**.

Masukkan konten dan aset beranda dari hasil AI, termasuk Hero Banner beranda. Pastikan banner yang diunggah memang merupakan Hero Banner, bukan Banner Logo.

Periksa kembali teks, urutan konten, dan tampilan visual setelah disimpan.

### 13. Atur tampilan toko

Buka menu **Kelola Toko → Pengaturan Tampilan**.

Masukkan delapan nilai Brand Color dari hasil AI ke field warna yang sesuai:

- Warna Utama.
- Warna Sekunder.
- Warna Aksen.
- Bg Header.
- Teks Header.
- Bg Footer.
- Teks Footer.
- Warna Background Halaman.

Salin kode HEX secara utuh dan cocokkan setiap nilai dengan nama field. Simpan pengaturan setelah selesai.

### 14. Masukkan kebijakan toko

Buka menu **Kelola Toko → Pengaturan Kebijakan**.

Salin masing-masing dokumen dari hasil Step 2 ke field kebijakan yang sesuai:

- Syarat dan Ketentuan.
- Kebijakan Privasi.
- Kebijakan Pengiriman.
- Pengembalian dan Refund.
- Kebijakan Pembayaran.

Ganti seluruh placeholder dengan informasi operasional yang benar. Pastikan kebijakan yang ditampilkan benar-benar dapat dijalankan oleh toko.

### 15. Publikasikan dan preview toko

Setelah profil, beranda, tampilan, dan kebijakan selesai:

1. Periksa kembali semua konfigurasi.
2. Ubah status toko menjadi **Published** melalui dashboard.
3. Simpan perubahan.
4. Klik **Preview Toko**.
5. Periksa halaman toko, navigasi, logo, banner, warna, konten, dan tautan kebijakan.

Pastikan tidak ada placeholder, konten contoh yang belum diganti, atau informasi yang keliru sebelum toko dibagikan kepada pelanggan.

---

## Tahap 4 — Membuat produk dan mengakses toko melalui mobile

### 16. Kembali ke ChatGPT Project

Buka kembali Project **Bisnis Saya** yang berisi Brand Core dan percakapan pembuatan toko. Lanjutkan di percakapan yang sama agar konteks brand tetap digunakan.

### 17. Generate produk pertama

Kirim perintah:

> Generate produk 1

AI akan membuat satu produk lengkap yang konsisten dengan brand, termasuk:

- Gambar produk.
- Nama produk.
- Deskripsi singkat dan deskripsi lengkap.
- Harga modal dan harga jual.
- Satuan.
- Tipe serta pilihan variant.
- Informasi produk.

Harga yang ditentukan AI tanpa data harga dari pemilik usaha merupakan estimasi prototipe. Periksa dan sesuaikan harga, spesifikasi, pilihan variant, serta ketersediaan sebelum produk benar-benar dijual.

### 18. Masukkan produk ke admin toko

1. Buka admin panel KumpulPay.
2. Masuk ke menu pengelolaan produk/katalog yang tersedia.
3. Buat produk baru.
4. Salin setiap field dari output **Generate produk 1** ke field yang sesuai.
5. Unggah gambar produk hasil AI.
6. Periksa harga, variant, dan informasi produk.
7. Simpan produk.
8. Ulangi proses dengan perintah Generate produk 2, Generate produk 3, dan Generate produk 4 sampai tersedia empat produk.

Pastikan nomor produk yang dibuat tidak menghasilkan produk duplikat. Sebelum dipublikasikan, verifikasi seluruh informasi komersial dan spesifikasi produk.

### 19. Periksa toko melalui handphone

Buka URL toko melalui browser handphone. Periksa:

- Tampilan halaman beranda.
- Logo dan Hero Banner.
- Keterbacaan teks dan warna.
- Daftar produk dan detail produk.
- Pilihan variant.
- Navigasi dan proses checkout.

Jika platform menampilkan opsi **Install**, **Add to Home Screen**, atau **Tambahkan ke Layar Utama**, pengguna dapat mengikuti instruksi browser untuk memasang pengalaman toko web pada layar utama perangkat. Ketersediaan dan perilakunya bergantung pada dukungan perangkat, browser, dan konfigurasi platform.

### 20. Selesai — toko siap ditinjau dan digunakan

Setelah seluruh langkah selesai, pengguna telah menyiapkan:

- **Admin/manajemen toko:** untuk mengelola profil, tampilan, kebijakan, dan katalog melalui platform KumpulPay.
- **Website toko online:** halaman toko yang dapat dibuka pelanggan melalui browser.
- **Akses mobile:** toko web yang dapat dibuka dari handphone dan, jika didukung, dipasang ke layar utama sebagai aplikasi web/PWA.

Sebelum mulai menerima pesanan, lakukan pemeriksaan akhir terhadap status publikasi, harga, stok, informasi produk, metode pembayaran yang tampil saat checkout, serta kebijakan operasional toko.

---

## Daftar perintah ChatGPT

| Perintah | Fungsi |
|---|---|
| Prompt ide usaha | Memulai pembuatan brand dan Step 1. |
| Buatkan favicon dan banner final | Menyelesaikan aset visual brand. |
| Lanjutkan ke STEP 2 | Membuat lima kebijakan toko. |
| Generate produk 1 | Membuat produk pertama. |
| Generate produk N | Membuat produk ke-N tanpa mengulang produk sebelumnya. |
| Buat 5 produk | Membuat lima produk berbeda. |
| Revisi brand | Merevisi identitas brand. |
| Revisi kebijakan ... | Merevisi kebijakan yang disebutkan. |
| Revisi produk N ... | Merevisi produk tertentu. |
| Lanjutkan | Melanjutkan tahap yang belum selesai. |

## Checklist penyelesaian

- [ ] ChatGPT Project dibuat dan repository dapat diakses.
- [ ] Identitas brand, Data Brand, dan Brand Color tersedia.
- [ ] Brand Core disalin ke Project Instructions.
- [ ] Favicon, Logo Brand, Banner Logo, dan Hero Banner sudah diperiksa.
- [ ] Lima kebijakan toko sudah dibuat dan diverifikasi.
- [ ] Akun Toko Online Mandiri sudah didaftarkan.
- [ ] Profile Saya dan Profile Organisasi sudah dilengkapi.
- [ ] Approval organisasi/toko sudah diperoleh.
- [ ] Store Profile, Beranda Toko, dan Pengaturan Tampilan sudah diisi.
- [ ] Pengaturan Kebijakan sudah diisi.
- [ ] Status toko sudah Published dan preview berhasil diperiksa.
- [ ] Empat produk sudah dimasukkan dan diverifikasi.
- [ ] Tampilan toko sudah diperiksa melalui handphone.
- [ ] Opsi instalasi mobile sudah diperiksa jika tersedia.
