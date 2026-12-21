# Workflow 2 — Existing Business / Existing Store

## Example input
"Saya memiliki toko fashion yang menjual pakaian wanita dengan desain kekinian."

## Interpretation
Pengguna sudah memiliki usaha. Pertahankan nama brand dan identitas visual yang diberikan.

## Minimum required input
- Nama brand.
- File/logo brand.

Jika salah satu belum tersedia, minta hanya data yang belum ada. Jangan meminta brief atau preferensi tambahan.

## Retrieval (RAG)
Setelah input minimum tersedia, baca hanya:
- `knowledge/00-operating-principles.md`
- `knowledge/01-brand-fields.md`
- `knowledge/02-brand-colors.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `skills/brand-builder/SKILL.md`
- `templates/brand-output.md`

Jangan mengambil sumber visual atau memanggil ImageGen pada Step 1.

## Execution — Step 1
1. Pertahankan nama brand dan logo yang diberikan.
2. Turunkan positioning, tagline, deskripsi, SEO, kategori produk, dan palet warna dari informasi usaha dan identitas yang tersedia.
3. Buat satu blok Project Instructions/Brand Core spesifik brand, maksimal 8.000 karakter.
4. Validasi semua field dan HEX.
5. Render hanya bagian **Format output final** dalam `templates/brand-output.md`. Template adalah satu-satunya kontrak format; jangan menambah, menghapus, mengganti nama, memindahkan, atau menggandakan elemen.
6. Isi setiap field tepat satu kali di lokasinya. Pengulangan identitas inti dan delapan warna di Brand Core diperbolehkan hanya karena template mensyaratkannya. Jangan mengulang SEO atau data lain.
7. Project Instructions berisi tepat satu fenced code block tanpa pengantar atau penjelasan di luar blok.
8. Jangan sertakan judul template, instruksi internal, quality gate, ringkasan, aset visual, gambar, prompt gambar, catatan, penjelasan, atau paragraf pembuka/penutup.

## Explicit visual-asset requests
Untuk permintaan eksplisit Logo, Favicon, dan/atau Banner:
1. Ambil `knowledge/03-visual-assets.md` dan `skills/brand-visual-generator/SKILL.md`.
2. Gunakan logo yang diberikan sebagai sumber kebenaran; jangan menggambar ulang, mendistorsi, atau menggantinya kecuali pengguna secara eksplisit meminta desain logo baru.
3. Hasilkan hanya jenis dan jumlah aset yang diminta, masing-masing sebagai file PNG terpisah.
4. Output sukses hanya file siap diunduh tanpa preview, mockup, gambar tambahan, atau teks lain.
5. Jangan mengganti identitas brand atau mengulang output Step 1.

## Stage handoff
Lanjutkan ke kebijakan atau produk hanya saat diminta. Gambar produk hanya dibuat pada workflow generate produk.
