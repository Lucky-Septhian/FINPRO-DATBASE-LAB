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


## Langkah Menjalankan Project

### 1. Clone Repositori
Buka terminal / Command Prompt, lalu jalankan:
```bash
git clone [https://github.com/Lucky-Septhian/FINPRO-DATBASE-LAB.git](https://github.com/Lucky-Septhian/FINPRO-DATBASE-LAB.git)
cd FINPRO-DATBASE-LAB
```

### 2. Buat Database Baru

**Opsi A — Melalui pgAdmin:**
1. Buka **pgAdmin 4** dan hubungkan ke server PostgreSQL lokal.
2. Klik kanan pada **Databases** → **Create** → **Database...**
3. Isi **Database** dengan nama database proyek (misalnya `finpro_db`).
4. Klik **Save**.

**Opsi B — Melalui Terminal (`psql`):**
```bash
psql -U postgres -c "CREATE DATABASE finpro_db;"
```

### 3. Jalankan Skrip SQL (Schema, Migrasi, & Seed)

**Melalui Terminal (`psql`):**
```bash
psql -U postgres -d finpro_db -f schema.sql
psql -U postgres -d finpro_db -f seed.sql
```

### 4. Verifikasi Tabel & Data
Jalankan query berikut untuk memastikan seluruh tabel sudah terbentuk di schema `public`:
```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

Untuk mengecek jumlah baris data di tabel utama:
```sql
SELECT table_name,
       (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

### 5. Jalankan Query / Stored Procedure / Function
Setelah seluruh tabel dan data berhasil dimuat, buka file query/laporan (misalnya `queries.sql`) di **Query Tool** pgAdmin atau `psql`, lalu jalankan blok query yang ingin diuji.

---

## Menjalankan Aplikasi Web (Lokal)
Jika ingin menjalankan antarmuka web secara lokal (selain versi live di https://finpro-tau.vercel.app/):
1. Salin file konfigurasi environment (bila tersedia):
   ```bash
   cp .env.example .env
   ```
2. Sesuaikan nilai koneksi database di `.env` (host, port, nama database, user, dan password).
3. Instal dependensi dan jalankan server lokal:
   ```bash
   npm install
   npm run dev
   ```

---

## Troubleshooting

- **Error `current transaction is aborted, commands ignored until end of transaction block` (`25P02`)**
  Jalankan perintah berikut di Query Tool untuk mereset transaksi sebelum mengulang query:
  ```sql
  ROLLBACK;
  ```
- **Error `relation "..." does not exist`**
  Pastikan skrip dijalankan pada database yang benar (`finpro_db`) dan file DDL/schema sudah dieksekusi lebih dulu sebelum `INSERT` atau query lainnya.
- **Error `database "..." already exists`**
  Database sudah pernah dibuat. Langsung lanjut ke langkah 3 atau buat database dengan nama berbeda.
- **Error `psql: command not found`**
  Tambahkan folder `bin` milik instalasi PostgreSQL (misalnya `C:\Program Files\PostgreSQL\16\bin`) ke Environment Variables `PATH`, atau gunakan pgAdmin Query Tool.
