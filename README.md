# Praktikum API Testing + Automation Test (W12S2)

- **Nama:** Rafael Nobel Hutapea
- **NIM:** 11S24040
- **Mata Kuliah:** Pengujian dan Penjaminan Mutu Perangkat Lunak
- **Institusi:** Institut Teknologi Del

## Daftar Collection
1. **Books API** (`collections/Books API.postman_collection.json`)
   - CRUD: `POST /api/books`, `GET /api/books`, `GET /api/books/:id`, `PUT /api/books/:id`, `PATCH /api/books/:id`, `DELETE /api/books/:id`
   - Dilengkapi validasi status code, pengecekan properti, dan JSON Schema validation.
2. **Movies API** (`collections/11S24040_Movies API.postman_collection.json`)
   - CRUD: `POST /api/movies`, `GET /api/movies`, `GET /api/movies/:id`, `PUT /api/movies/:id`, `PATCH /api/movies/:id`, `DELETE /api/movies/:id`
   - Dilengkapi penyimpanan variabel `movie_id` otomatis, validasi respons, dan JSON Schema validation.

## Menjalankan Pengujian Secara Lokal (Newman)
```bash
npm install -g newman
newman run "collections/Books API.postman_collection.json"
newman run "collections/11S24040_Movies API.postman_collection.json"
