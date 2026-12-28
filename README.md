# AI Affiliate Catalog

Katalog online publik untuk aplikasi **AI Affiliate Studio**.

Aplikasi mengambil data dari:

```text
https://raw.githubusercontent.com/ady1988/ai-affiliate-catalog/main/catalog.json
```

## Isi katalog

`catalog.json` memakai skema berversi:

- `schemaVersion`: versi format katalog
- `updatedAt`: waktu katalog terakhir diperbarui
- `source`: sumber riset produk
- `disclaimer`: batasan dan catatan keakuratan data
- `products`: daftar produk hasil riset

Setiap produk mencatat nama, kategori, platform, kisaran harga, jumlah terjual, rating, jumlah penilaian/ulasan, URL produk publik, catatan, dan tanggal terakhir dicek (`checkedAt`).

## Catatan penting

- Data ini hasil riset manual, **bukan data live Shopee**.
- Harga, voucher, stok, rating, dan jumlah terjual dapat berubah. Verifikasi ulang sebelum membuat konten atau mempromosikan produk.
- Komisi affiliate dan link affiliate pribadi sengaja dikosongkan sampai terverifikasi dari sumber resmi.
- Repo ini hanya berisi data produk publik. Jangan masukkan data pribadi, password, token, atau link affiliate pribadi.
