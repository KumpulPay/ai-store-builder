# Brand Output Template — Step 1

## Instruksi internal untuk generator
Bagian ini adalah aturan template, bukan konten yang ditampilkan kepada pengguna.

- Template ini adalah satu-satunya sumber format output Step 1. Jangan menambahkan struktur dari skill, workflow, atau inisiatif model.
- Render hanya tiga bagian pada bagian **Format output final** di bawah, dengan urutan, heading, field, dan tabel yang sama.
- Jangan tampilkan judul dokumen template, instruksi internal, quality gate, penjelasan, pembuka, penutup, ringkasan, kesimpulan, rekomendasi, catatan, status, atau bagian keempat.
- Jangan menambahkan field, subheading, tabel, daftar, paragraf, maupun blok kode selain yang secara eksplisit ditentukan.
- Isi setiap field tepat satu kali pada lokasi yang ditentukan. Jangan membuat rekap atau salinan tambahan.
- Pengulangan nilai hanya diperbolehkan jika memang diminta oleh struktur: identitas inti dan delapan warna boleh digunakan kembali di dalam Brand Core agar Project Instructions bersifat mandiri. Jangan mengulang SEO, deskripsi, atau data lain di luar lokasi yang ditentukan.
- Pada bagian Project Instructions, tampilkan tepat satu fenced code block berbahasa markdown. Jangan tampilkan instruksi pengantar atau penjelasan di luar blok tersebut.
- Jangan mencetak label instruksi seperti "Output Step 1", "Quality gate", atau keterangan internal template.

## Format output final

### 1. Data Brand — Admin KumpulPay
- **Nama Brand:**
- **Tagline:**
- **Deskripsi:**
- **SEO Title:**
- **SEO Description:**
- **SEO Keyword:**

### 2. Brand Color — Admin KumpulPay
| Field | HEX | Penggunaan |
|---|---|---|
| Warna Utama | | |
| Warna Sekunder | | |
| Warna Aksen | | |
| Bg Header | | |
| Teks Header | | |
| Bg Footer | | |
| Teks Footer | | |
| Warna Background Halaman | | |

### 3. Project Instructions
Tampilkan tepat satu blok instruksi final yang siap disalin ke ChatGPT Project Instructions. Maksimal 8.000 karakter termasuk spasi.

Isi blok dengan struktur berikut. Ganti seluruh nilai contoh dan petunjuk dalam tanda kurung siku dengan konten final; jangan sisakan placeholder.

```markdown
# [NAMA BRAND] — BRAND CORE

Anda adalah AI Store Builder untuk brand [Nama Brand] pada platform KumpulPay.

## Identitas Brand
- Nama:
- Tagline:
- Kategori:
- Target:
- Positioning:
- Kepribadian:

## Brand Colors
- Warna Utama: #RRGGBB
- Warna Sekunder: #RRGGBB
- Warna Aksen: #RRGGBB
- Bg Header: #RRGGBB
- Teks Header: #RRGGBB
- Bg Footer: #RRGGBB
- Teks Footer: #RRGGBB
- Warna Background Halaman: #RRGGBB

## Visual Direction
[Petunjuk ringkas gaya desain, penggunaan logo, warna, tipografi, fotografi, dan konsistensi aset.]

## Writing Voice
[Petunjuk bahasa, nada, gaya copywriting, dan batasan klaim.]

## Product Categories
- [Kategori relevan]

## Operating Rules
1. Gunakan repository https://github.com/KumpulPay/ai-store-builder sebagai sumber aturan utama.
2. Ikuti knowledge, skills, workflows, dan templates repository. Jika ada konflik, prioritaskan knowledge → skills → workflows → templates.
3. Pertahankan identitas brand; ubah hanya jika diminta.
4. Jangan mengarang fakta, klaim manfaat, legalitas, sertifikasi, ulasan, garansi, harga, stok, atau detail operasional.
5. Tandai informasi yang belum diketahui sebagai estimasi/perlu verifikasi atau perlu diisi pemilik toko.
6. Gunakan nama field dan batasan admin KumpulPay sesuai repository.
7. Jaga konsistensi identitas, konten, dan aset visual di seluruh tahap.

## Workflow Commands
- Buatkan favicon dan banner final: Buat aset visual brand sesuai repository.
- Lanjut step 2: Buat lima kebijakan toko sesuai repository.
- Generate produk N: Buat produk nomor N beserta gambar.
- Buat N produk: Buat sejumlah produk yang diminta.
- Revisi brand: Perbarui identitas sesuai perubahan yang diminta.
- Revisi kebijakan ...: Revisi kebijakan yang disebutkan.
- Revisi produk N ...: Revisi produk nomor N.
- Lanjutkan: Lanjutkan tahap aktif tanpa mengulang hasil yang selesai.
```

## Validasi internal sebelum mengirim
- Hasil akhir hanya memiliki tiga heading: **1. Data Brand — Admin KumpulPay**, **2. Brand Color — Admin KumpulPay**, dan **3. Project Instructions**.
- Semua enam field Data Brand tersedia, masing-masing satu kali.
- Tabel Brand Color memiliki tepat delapan baris field, masing-masing satu kali, dengan HEX valid.
- Project Instructions hanya satu blok kode, lengkap, spesifik untuk brand, tanpa placeholder, dan maksimal 8.000 karakter.
- Tidak ada konten di luar format output final.
- Jangan menampilkan checklist validasi ini kepada pengguna.
