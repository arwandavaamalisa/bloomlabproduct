# BloomLab Internal Product Catalog & Sales Assistant

Website statis internal berbasis HTML, CSS, dan JavaScript murni. Tidak ada backend dan tidak menggunakan framework.

## Struktur file versi simple

Semua file dibuat sejajar dalam satu folder supaya mudah di-upload dan tidak perlu mengatur folder images.

- `index.html` — struktur utama website
- `style.css` — tema visual modern, premium, responsif
- `script.js` — logic interaktif, routing, search, compare, copy, download image
- `products.json` — semua data produk, kandungan, keluhan, dan FAQ
- `gutreset.png`, `metabloom.png`, dst. — foto produk BloomLab

## Cara menjalankan lokal

Karena browser biasanya memblokir `fetch('products.json')` jika dibuka langsung via `file://`, jalankan static server lokal:

```bash
cd bloomlab_internal_site_flat
python -m http.server 8000
```

Jika `python` tidak jalan di Windows, gunakan:

```bash
py -m http.server 8000
```

Lalu buka:

```text
http://localhost:8000
```

## Cara tambah foto produk

1. Taruh file foto langsung di folder yang sama dengan `index.html`.
2. Buka `products.json`.
3. Isi field `image` dengan nama file saja.

Contoh:

```json
"image": "gutreset.png"
```

Jangan pakai `images/gutreset.png` di versi ini.

## Cara edit data

Edit `products.json`. Semua field yang belum pasti sudah ditandai dengan:

```text
Perlu dilengkapi oleh tim BloomLab.
```

## Catatan compliance

Produk adalah suplemen/rutinitas nutrisi, bukan obat. Hindari klaim menyembuhkan, mencegah, atau mengobati penyakit. Validasi ulang harga, SKU, nomor legal, status halal, dan gambar sebelum digunakan oleh tim sales.
