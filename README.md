# KumpulPay Store Builder

Paket prompt, skills, dan knowledge base untuk membantu calon pelaku usaha membangun identitas toko online, aset visual, informasi/kebijakan toko, dan katalog produk yang kompatibel dengan form admin KumpulPay.

## Tujuan

Pengguna cukup menjelaskan ide usaha atau usaha yang sudah berjalan. ChatGPT menjalankan proses secara mandiri, mengambil keputusan kreatif dan operasional yang wajar, serta menghasilkan konten siap dipindahkan ke admin panel KumpulPay.

## Panduan lengkap

Ikuti [Panduan Penggunaan dari Awal sampai Akhir](docs/panduan-penggunaan.md) untuk proses lengkap: persiapan ChatGPT Project, pembuatan brand, kebijakan toko, pendaftaran KumpulPay, konfigurasi admin, publikasi, katalog produk, dan akses mobile.

## Cara menggunakan

1. Unggah/hosting folder repo ini pada GitHub dengan visibilitas **Public**.
2. Buat ChatGPT Project baru.
3. Salin isi `project-instructions.md` ke Project Instructions.
4. Pastikan ChatGPT benar-benar dapat mengambil file repository melalui connector atau mekanisme file yang tersedia. Mencantumkan URL repo saja tidak otomatis mengaktifkan retrieval.
5. Gunakan prompt awal sesuai kondisi:
   - **Belum memiliki usaha/toko:** `Saya ingin membuat toko online sepatu perempuan.`
   - **Sudah memiliki usaha/toko:** `Saya memiliki toko fashion yang menjual pakaian wanita dengan desain kekinian.`
6. Untuk Step 1, output hanya Data Brand — Admin KumpulPay, Brand Color — Admin KumpulPay, dan Project Instructions. Tidak ada gambar pada tahap ini.
7. Setelah brand siap, kirim perintah sesuai kebutuhan: `Buatkan logo`, `Buatkan favicon`, `Buatkan banner 1`, `Buatkan banner N`, atau `Buatkan logo, favicon, banner`.
8. Kirim `Lanjut step 2` untuk membuat kebijakan, lalu `Generate produk 1` untuk mulai membuat produk beserta gambarnya.

> **RAG:** Project Instructions mengarahkan ChatGPT untuk mengambil hanya knowledge, skill, workflow, dan template yang relevan dengan tahap aktif. RAG membutuhkan akses retrieval yang benar-benar tersedia; instruksi tidak dengan sendirinya menghubungkan atau mengindeks repository.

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
│   ├── brand-visual-generator/SKILL.md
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
- Gunakan RAG per tahap: ambil sumber paling kecil yang cukup untuk menyelesaikan tugas aktif.
- `manifest.json` menjadi katalog file dan versi paket.

## Batasan dan asumsi

- Untuk prompt ide usaha, output hanya tiga bagian: Data Brand, Brand Color, dan Project Instructions. Tidak ada gambar atau penjelasan tambahan.
- Aset visual brand hanya dihasilkan setelah permintaan eksplisit Logo, Favicon, dan/atau Banner. Satu skill terpusat mendukung pembuatan parsial, sekaligus, dan beberapa banner.
- Gambar produk hanya dihasilkan saat pengguna meminta generate produk.
- Harga, stok, bahan, ukuran, klaim manfaat, sertifikasi, garansi, dan detail faktual yang tidak diberikan harus diperlakukan sebagai estimasi/usulan, bukan fakta.
- Kebijakan yang dihasilkan adalah draf operasional, bukan nasihat hukum.
- Jangan mengklaim gambar telah dibuat jika ImageGen tidak berhasil dijalankan.
- Output gambar: PNG. Logo 1:1; Favicon 1:1 transparan; Banner wide landscape (default 16:9); gambar produk 1:1. Aset visual yang diminta dikirim sebagai file terpisah tanpa preview atau teks pendamping.
