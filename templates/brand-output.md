# Step 1 — Identitas Brand

## 1. Ringkasan konsep
- **Kategori usaha:**
- **Target pelanggan:**
- **Positioning:**
- **Kepribadian brand:**
- **Gaya komunikasi:**

## 2. Data Brand — Admin KumpulPay
- **Nama Brand:**
- **Tagline:**
- **Deskripsi:**
- **SEO Title:**
- **SEO Description:**
- **SEO Keyword:**

## 3. Brand Color — Admin KumpulPay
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

## 4. Aset Visual
- Favicon — PNG 1:1 transparan: [status]
- Logo Brand — PNG 1:1: [status]
- Banner Logo — PNG landscape: [status]
- Hero Banner Beranda — PNG landscape, default 16:9, memuat identitas brand, headline promosi, dan CTA: [status]

## 5. Project Instructions — Brand Core
Berikan tepat satu blok instruksi final yang siap disalin ke ChatGPT Project Instructions. Batas maksimal 8.000 karakter termasuk spasi; usahakan ringkas dan hitung panjang karakter sebelum disajikan.

Gunakan struktur berikut dan isi berdasarkan hasil brand, bukan placeholder:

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
- Lanjut step 2: Buat lima kebijakan toko sesuai repository.
- Generate produk N: Buat produk nomor N beserta gambar.
- Buat N produk: Buat sejumlah produk yang diminta.
- Revisi brand: Perbarui identitas sesuai perubahan yang diminta.
- Revisi kebijakan ...: Revisi kebijakan yang disebutkan.
- Revisi produk N ...: Revisi produk nomor N.
- Lanjutkan: Lanjutkan tahap aktif tanpa mengulang hasil yang selesai.
```

### Project Instructions quality gate
- Isinya spesifik untuk brand yang sedang dibuat; jangan menyisakan placeholder.
- Repository dan aturan prioritasnya harus menjadi Operating Rule nomor 1–2.
- Gunakan tepat delapan field warna dengan label repository dan HEX valid.
- Product Categories harus relevan dengan jenis usaha; jangan menambah kategori yang tidak didukung konteks.
- Commands harus konsisten dengan `workflows/commands.md`; gunakan N secara dinamis, bukan hanya contoh produk 1 dan 2.
- Jangan menyalin seluruh dokumentasi repository ke Project Instructions.
- Jangan memasukkan aturan atau janji bisnis yang tidak diketahui.
- Pastikan jumlah karakter kurang dari 8.000 karakter.

## 6. Catatan
Pisahkan keputusan kreatif yang siap digunakan dari fakta bisnis yang masih perlu diverifikasi. Jangan memasukkan catatan internal atau estimasi ke dalam Brand Core kecuali diperlukan sebagai aturan eksplisit.
