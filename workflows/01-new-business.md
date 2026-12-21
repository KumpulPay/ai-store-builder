# Workflow 1 — New Business / No Existing Store

## Example input
"Saya ingin membuat toko online sepatu perempuan."

## Interpretation
Pengguna baru memiliki ide usaha. AI menentukan keputusan brand secara mandiri. Tidak perlu bertanya atau menawarkan opsi.

## Retrieval (RAG)
Sebelum menjawab, ambil hanya sumber yang dibutuhkan:
- `knowledge/00-operating-principles.md`
- `knowledge/01-brand-fields.md`
- `knowledge/02-brand-colors.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `skills/brand-builder/SKILL.md`
- `templates/brand-output.md`

Jangan mengambil `knowledge/03-visual-assets.md`, `skills/logo-generator`, atau `skills/hero-banner-generator` untuk prompt ide usaha awal. Jangan menjalankan ImageGen.

## Execution — Step 1
1. Tentukan kategori, target pelanggan, positioning, karakter brand, nama, tagline, deskripsi, SEO, dan palet warna.
2. Isi seluruh field Data Brand dan delapan field Brand Color sesuai knowledge.
3. Buat satu blok Project Instructions/Brand Core spesifik brand berdasarkan template, maksimal 8.000 karakter.
4. Validasi label, kelengkapan field, HEX, dan batas karakter.
5. Sajikan **hanya** tiga bagian berikut, dengan format isi sesuai template dan tanpa perubahan struktur:
   1. **Data Brand — Admin KumpulPay**
   2. **Brand Color — Admin KumpulPay**
   3. **Project Instructions**
6. Jangan sertakan ringkasan konsep terpisah, aset visual, gambar, prompt gambar, catatan, alasan kreatif, status proses, paragraf pembuka, atau penutup.
7. Tandai `brand_ready` setelah tiga bagian selesai.

## Explicit visual-asset command
Hanya jika pengguna mengirim `Buatkan favicon dan banner final` (atau instruksi jelas yang setara):
1. Ambil `knowledge/03-visual-assets.md`, `skills/logo-generator/SKILL.md`, dan `skills/hero-banner-generator/SKILL.md`.
2. Gunakan identitas dan palet brand yang sudah ditetapkan.
3. Hasilkan favicon, Logo Brand, Banner Logo, dan Hero Banner Beranda sesuai spesifikasi repository.
4. Jangan mengulang Data Brand, Brand Color, atau Project Instructions kecuali diminta.

## Stage handoff
- Tunggu perintah `Lanjut step 2` untuk kebijakan.
- Tunggu perintah `Generate produk N` atau batch untuk produk dan gambar produk.
- Jangan membuat gambar saat prompt awal.
