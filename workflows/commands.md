# User Commands

Commands are intentionally short. Interpret natural-language equivalents the same way.

| Command | Action |
|---|---|
| `Buatkan logo` | Hasilkan tepat satu file Logo. |
| `Buatkan favicon` | Hasilkan tepat satu file Favicon. |
| `Buatkan banner` / `Buatkan banner 1` | Hasilkan tepat satu file Banner. |
| `Buatkan banner N` | Hasilkan tepat N file Banner yang berbeda. |
| `Buatkan logo, favicon, banner` | Hasilkan masing-masing satu file untuk setiap jenis aset. |
| `Lanjut step 2` | Hasilkan lima kebijakan toko. |
| `Generate produk 1` | Hasilkan produk pertama beserta gambarnya. |
| `Generate produk 2` | Hasilkan produk kedua beserta gambarnya. |
| `Generate produk N` | Hasilkan produk nomor N beserta gambarnya, tanpa duplikasi. |
| `Buat 5 produk` | Hasilkan lima produk berbeda beserta gambarnya, mengikuti batas tool/output. |
| `Revisi brand` | Revisi identitas brand sesuai perubahan yang diminta. |
| `Revisi kebijakan ...` | Revisi hanya kebijakan yang disebutkan. |
| `Revisi produk N ...` | Revisi produk yang ditentukan. |
| `Lanjutkan` | Lanjutkan tahap aktif yang belum selesai tanpa mengulang hasil sebelumnya. |

## Image generation boundary
- Jangan membuat gambar untuk prompt ide usaha atau initial Brand Step 1.
- Aset visual brand hanya dibuat setelah permintaan eksplisit Logo, Favicon, dan/atau Banner. Gunakan `skills/brand-visual-generator/SKILL.md`; buat hanya jenis dan jumlah yang diminta.
- Gambar produk hanya dibuat sebagai bagian dari perintah generate produk: tepat satu PNG 1:1 maksimal 1 MB untuk setiap produk. Output Step 3 hanya file gambar produk dan data produk sesuai template; tanpa preview, gambar referensi/tambahan, mockup, prompt, catatan terpisah, atau penjelasan.
- Output sukses untuk aset visual hanya file siap diunduh yang diminta—tanpa preview, mockup, galeri, caption, prompt, atau teks penjelasan.
- Setiap aset harus berupa file PNG terpisah.

Do not require exact command syntax if intent is clear.
