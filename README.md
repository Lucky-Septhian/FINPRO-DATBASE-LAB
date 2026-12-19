FINPRO-DATBASE-LAB

Repositori proyek akhir praktikum Database Technology menggunakan PostgreSQL dan pgAdmin.

🌐 Live Demo

Aplikasi web sudah dapat diakses langsung melalui tautan berikut:

URL: https://finpro-tau.vercel.app/

📋 Daftar Isi

Live Demo

Prasyarat

Struktur Proyek

Langkah Menjalankan Project (Lokal)

1. Clone Repositori

2. Buat Database Baru

3. Jalankan Skrip SQL (Schema, Migrasi, & Seed)

4. Verifikasi Tabel & Data

5. Jalankan Aplikasi Web (Opsional)

Troubleshooting

🛠️ Prasyarat

Pastikan perangkat sudah terinstal:

PostgreSQL (disarankan versi 15/16+)

pgAdmin 4 (atau CLI psql)

Git

Node.js (jika ingin menjalankan aplikasi web secara lokal)

📂 Struktur Proyek

FINPRO-DATBASE-LAB/
├── schema.sql              # Skrip DDL (CREATE TABLE, constraint, relasi)
├── migrations/             # File migrasi berurutan (jika ada)
├── seed.sql                # Data awal (INSERT)
├── queries.sql             # Kumpulan query laporan / analisis
├── procedures.sql          # Stored procedure & function (jika terpisah)
└── README.md


Catatan: Sesuaikan nama file dan folder di atas dengan isi aktual repositori jika berbeda.

🚀 Langkah Menjalankan Project (Lokal)

1. Clone Repositori

Buka terminal / Command Prompt, lalu jalankan:

git clone https://github.com/Lucky-Septhian/FINPRO-DATBASE-LAB.git
cd FINPRO-DATBASE-LAB


2. Buat Database Baru

Opsi A — Melalui pgAdmin:

Buka pgAdmin 4 dan hubungkan ke server PostgreSQL lokal.

Klik kanan pada Databases → Create → Database...

Isi Database dengan nama database proyek (misalnya finpro_db).

Klik Save.

Opsi B — Melalui Terminal (psql):

psql -U postgres -c "CREATE DATABASE finpro_db;"


3. Jalankan Skrip SQL (Schema, Migrasi, & Seed)

Opsi A — Melalui pgAdmin Query Tool:

Pada panel kiri pgAdmin, klik database finpro_db.

Buka menu Tools → Query Tool.

Buka file SQL utama dengan ikon folder (Open File), lalu jalankan menggunakan tombol Execute / Refresh (F5).

Jika skrip dipisah menjadi beberapa file, jalankan secara berurutan:

File Schema / DDL (membuat tabel, primary key, foreign key, constraint)

File Migrasi (berurutan dari nomor terkecil ke terbesar, jika ada)

File Seed / DML (memasukkan data awal)

File Function / Stored Procedure / Trigger (jika dipisah)

Opsi B — Melalui Terminal (psql):

psql -U postgres -d finpro_db -f schema.sql
psql -U postgres -d finpro_db -f seed.sql


Jika terdapat folder migrations/:

psql -U postgres -d finpro_db -f migrations/001_init.sql


4. Verifikasi Tabel & Data

Jalankan query berikut untuk memastikan seluruh tabel sudah terbentuk di schema public:

SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;


Untuk mengecek jumlah baris data di setiap tabel:

SELECT table_name,
       (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;


5. Jalankan Aplikasi Web (Opsional)

Jika ingin menjalankan antarmuka web secara lokal:

Salin file konfigurasi environment (bila tersedia):

cp .env.example .env


Sesuaikan nilai koneksi database di .env (host, port, nama database, user, dan password).

Instal dependensi dan jalankan server lokal:

npm install
npm run dev


🔧 Troubleshooting

Error current transaction is aborted, commands ignored until end of transaction block (25P02)
Jalankan perintah berikut di Query Tool untuk mereset transaksi sebelum mengulang query:

ROLLBACK;


Error relation "..." does not exist
Pastikan skrip dijalankan pada database yang benar (finpro_db) dan file DDL/schema sudah dieksekusi lebih dulu sebelum INSERT atau query lainnya.

Error database "..." already exists
Database sudah pernah dibuat. Langsung lanjut ke langkah 3 atau buat database dengan nama berbeda.

Error psql: command not found
Tambahkan folder bin milik instalasi PostgreSQL (misalnya C:\Program Files\PostgreSQL\16\bin) ke Environment Variables PATH, atau gunakan pgAdmin Query Tool.
