# Laundry Bersih Kilat

Aplikasi kasir laundry. Setiap order disimpan sebagai **nota JSON** di Cloud Object Storage S3 (RustFS).
Bilah atas menampilkan nama replika (hostname container) yang melayani permintaan.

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
