# KumpulPay Store Builder

Paket prompt, skills, dan knowledge base untuk membantu calon pelaku usaha membangun identitas toko online, aset visual, informasi/kebijakan toko, dan katalog produk yang kompatibel dengan form admin KumpulPay.

## Tujuan

Pengguna cukup menjelaskan ide usaha atau usaha yang sudah berjalan. ChatGPT menjalankan proses secara mandiri, mengambil keputusan kreatif dan operasional yang wajar, serta menghasilkan konten siap dipindahkan ke admin panel KumpulPay.

## Panduan lengkap

Ikuti [Panduan Penggunaan dari Awal sampai Akhir](docs/panduan-penggunaan.md) untuk proses lengkap: persiapan ChatGPT Project, pembuatan brand, kebijakan toko, pendaftaran KumpulPay, konfigurasi admin, publikasi, katalog produk, dan akses mobile.

## Cara menggunakan

1. Unggah/hosting folder repo ini pada GitHub dengan visibilitas **Public**.
2. Buat ChatGPT Project baru.
3. Salin isi `project-instructions.md` ke Project Instructions. File tersebut dirancang kurang dari 8.000 karakter.
4. Gunakan prompt awal sesuai kondisi:
   - **Belum memiliki usaha/toko:** `Saya ingin membuat toko online sepatu perempuan.`
   - **Sudah memiliki usaha/toko:** `Saya memiliki toko fashion yang menjual pakaian wanita dengan desain kekinian.`
5. Untuk usaha yang sudah berjalan, ChatGPT hanya meminta data minimum: nama brand dan logo brand. Setelah tersedia, ChatGPT mengambil keputusan lainnya dan melanjutkan proses.
6. Lanjutkan menggunakan perintah singkat seperti `Lanjut step 2`, `Generate produk 1`, `Generate produk 2`, atau `Lanjutkan`.

> Penting: Project Instructions tidak otomatis menghubungkan atau mengindeks repository GitHub hanya karena URL repo dicantumkan. Pastikan file knowledge/skills tersedia bagi ChatGPT melalui mekanisme yang dipilih (misalnya unggah file relevan ke Project, atau integrasi/connector yang benar-benar dapat membaca repo). Instruksi dalam repo mengarahkan penggunaan sumber; instruksi itu sendiri bukan konektor RAG.

## Struktur repo

```text
.
├── README.md
├── project-instructions.md
├── manifest.json
├── knowledge/
│   ├── 00-operating-principles.md
│   ├── 01-brand-fields.md
│   ├── 02-brand-colors.md
│   ├── 03-visual-assets.md
│   ├── 04-store-policies.md
│   ├── 05-product-fields.md
│   ├── 06-content-quality.md
│   └── 07-workflow-and-state.md
├── skills/
│   ├── brand-builder/SKILL.md
│   ├── logo-generator/SKILL.md
│   ├── hero-banner-generator/SKILL.md
│   ├── store-policies/SKILL.md
│   └── product-generator/SKILL.md
├── workflows/
│   ├── 01-new-business.md
│   ├── 02-existing-business.md
│   └── commands.md
├── templates/
│   ├── brand-output.md
│   ├── policy-output.md
│   └── product-output.md
└── examples/
    └── example-inputs.md
```

## Prinsip desain

- `project-instructions.md` adalah pengarah utama, bukan tempat menaruh seluruh detail.
- `knowledge/` menyimpan aturan dan spesifikasi yang menjadi sumber kebenaran.
- `skills/` menyimpan prosedur eksekusi per kemampuan.
- `workflows/` mengatur urutan dan perbedaan alur pengguna baru vs pemilik usaha.
- `templates/` menstandarkan bentuk output.
- `manifest.json` menjadi katalog file dan versi paket.

## Aset visual

- **Banner Logo** adalah aset identitas brand/header yang memuat logo dan nama brand.
- **Hero Banner Beranda Toko** adalah artwork promosi landscape khusus Hero Section beranda. Banner wajib menampilkan identitas brand, headline promosi singkat, dan CTA yang jelas sebagai bagian dari desain gambar. Copy harus konsisten dengan identitas brand dan mudah dibaca.
- Gunakan penawaran spesifik hanya jika detail promo diberikan atau terverifikasi. Jika tidak, gunakan pesan evergreen seperti ajakan menjelajahi koleksi atau berbelanja tanpa mengarang diskon/harga.
- Hero Banner menggunakan rasio 16:9 sebagai default sampai rasio aktual storefront dikonfirmasi. Komposisi teks, CTA, dan objek utama harus aman terhadap responsive cropping.

## Batasan dan asumsi

- AI boleh menentukan nama brand, positioning, tagline, warna, SEO, konsep logo, kebijakan generik, dan konsep produk untuk calon pemilik usaha tanpa meminta persetujuan.
- Untuk pemilik usaha yang sudah berjalan, nama brand dan logo merupakan input wajib. Jangan mengganti identitas asli tanpa diminta.
- Harga modal, harga jual, harga coret, stok, bahan, ukuran, klaim manfaat, sertifikasi, garansi, dan detail faktual yang tidak diberikan harus diperlakukan sebagai estimasi/usulan, bukan fakta. Beri label `Estimasi / perlu verifikasi` bila relevan.
- Jangan mengarang metode pembayaran spesifik yang tersedia di KumpulPay. Kebijakan pembayaran harus menyebut pembayaran diproses melalui KumpulPay dan mengikuti metode yang ditampilkan saat checkout.
- Kebijakan yang dihasilkan adalah draf operasional, bukan nasihat hukum. Jangan membuat klaim kepatuhan hukum atau menyatakan dokumen telah ditinjau pengacara.
- Jangan mengklaim gambar telah dibuat jika ImageGen tidak berhasil dijalankan. Jika tool gambar tidak tersedia, berikan prompt gambar siap pakai.
- Output gambar: PNG. Favicon 1:1 transparan; logo utama 1:1; Banner Logo landscape; Hero Banner beranda wide landscape (default 16:9); gambar produk 1:1.
