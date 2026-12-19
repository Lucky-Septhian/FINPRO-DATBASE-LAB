# FINPRO-DATBASE-LAB

Repositori proyek akhir praktikum Database Technology menggunakan **PostgreSQL** dan **pgAdmin**.

## Demo / Live Web
- **URL:** https://finpro-tau.vercel.app/

## Daftar Isi
- [Demo / Live Web](#demo--live-web)
- [Prasyarat](#prasyarat)
- [Struktur Proyek](#struktur-proyek)
- [Langkah Menjalankan Project](#langkah-menjalankan-project)
  - [1. Clone Repositori](#1-clone-repositori)
  - [2. Buat Database Baru](#2-buat-database-baru)
  - [3. Jalankan Skrip SQL (Schema, Migrasi, & Seed)](#3-jalankan-skrip-sql-schema-migrasi--seed)
  - [4. Verifikasi Tabel & Data](#4-verifikasi-tabel--data)
  - [5. Jalankan Query / Stored Procedure / Function](#5-jalankan-query--stored-procedure--function)
- [Menjalankan Aplikasi Web (Lokal)](#menjalankan-aplikasi-web-lokal)
- [Troubleshooting](#troubleshooting)

---

## Menjalankan Web di Lokal

1. Clone repositori:
```bash
git clone [https://github.com/Lucky-Septhian/FINPRO-DATBASE-LAB.git](https://github.com/Lucky-Septhian/FINPRO-DATBASE-LAB.git)
cd FINPRO-DATBASE-LAB
```

2. Install dependensi:
```bash
npm install
```

3. Jalankan server lokal:
```bash
npm run dev
```

Buka alamat lokal yang muncul di terminal (biasanya `http://localhost:3000` atau `http://localhost:5173`).
