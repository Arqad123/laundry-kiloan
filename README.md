# Laundry Bersih Kilat

Aplikasi kasir laundry. Setiap order disimpan sebagai **nota JSON** di Cloud Object Storage S3 (RustFS).
Bilah atas menampilkan nama replika (hostname container) yang melayani permintaan.

## Login
Akun awal: **admin / admin123** (bisa membuka Panel Admin) dan **user / user123**.
Data pengguna dan log aktivitas disimpan di `DATA_DIR/db.json`. Panel Admin menampilkan aktivitas secara langsung (real-time).

## Kebutuhan
- Node.js 20 atau lebih baru
- Object Storage S3 (RustFS) dengan bucket **laundry-order**

## Konfigurasi
Semua pengaturan ada di file `.env`.

## Menjalankan tanpa Docker
```
npm install
npm start
```
Aplikasi berjalan di port **3002**. Endpoint cek kesehatan: `/health`.

## Tugas
Repository ini **belum memiliki Dockerfile** dan **konfigurasinya belum benar**.
Perbaiki konfigurasi, tulis Dockerfile, lalu jalankan aplikasi sebagai container.
