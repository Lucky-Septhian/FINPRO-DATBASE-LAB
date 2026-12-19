# FINPRO-DATBASE-LAB

Repositori proyek akhir praktikum Database Technology menggunakan **PostgreSQL** dan **pgAdmin**.

## Daftar Isi
- [Prasyarat](#prasyarat)
- [Struktur Proyek](#struktur-proyek)
- [Langkah Menjalankan Project](#langkah-menjalankan-project)
  - [1. Clone Repositori](#1-clone-repositori)
  - [2. Buat Database Baru](#2-buat-database-baru)
  - [3. Jalankan Skrip SQL (Schema, Migrasi, & Seed)](#3-jalankan-skrip-sql-schema-migrasi--seed)
  - [4. Verifikasi Tabel & Data](#4-verifikasi-tabel--data)
  - [5. Jalankan Query / Stored Procedure / Function](#5-jalankan-query--stored-procedure--function)
- [Menjalankan Aplikasi Web (Opsional)](#menjalankan-aplikasi-web-opsional)
- [Troubleshooting](#troubleshooting)

---

## Prasyarat
Pastikan perangkat sudah terinstal:
- **PostgreSQL** (disarankan versi 15/16+)
- **pgAdmin 4** (atau CLI `psql`)
- **Git**

*(Jika repositori ini juga berisi aplikasi web, siapkan juga Node.js / sesuai runtime yang digunakan).*

---

## Struktur Proyek
```text
FINPRO-DATBASE-LAB/
├── schema.sql              # Skrip DDL (CREATE TABLE, constraint, relasi)
├── migrations/             # File migrasi berurutan (jika ada, mis. 001_*.sql)
├── seed.sql                # Data awal (INSERT)
├── queries.sql             # Kumpulan query laporan / analisis
├── procedures.sql          # Stored procedure & function (jika terpisah)
└── README.md
