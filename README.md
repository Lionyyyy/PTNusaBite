# NusaBite ERP — PT NusaBite Cepat Saji

| | |
|---|---|
| Repositori | <https://github.com/Lionyyyy/PTNusaBite> |
| URL publik | <https://nusabite-erp.onrender.com> |
| Teknologi | Node.js 22 · Express 5 · EJS · MySQL 8 |
| Hosting | Aplikasi di [Render](https://render.com), database di [Aiven for MySQL](https://aiven.io/mysql) |
| Modul | Sales, CRM, Purchase, Inventory, Accounting, Invoicing, Employees (+ simulasi payroll dan Quick Counter) |

## Akun uji

Semua akun di bawah memakai kata sandi `demo1234` (dapat diganti lewat variabel `DEMO_PASSWORD`).

| Username | Peran | Aplikasi utama |
|---|---|---|
| `sales.demo` | Sales | Sales, CRM, Quick Counter |
| `warehouse.demo` | Warehouse | Inventory, Purchase |
| `finance.demo` | Finance | Accounting, Invoicing, Dashboard, Audit |
| `hr.demo` | HR | Employees, Payroll |
| `cashier.demo` | Cashier | Quick Counter |
| `owner.demo` | Owner | Semua modul, persetujuan diskon dan revisi |
| `audit.demo` | Audit | Audit Review, laporan audit, Audit Log; semua modul hanya-baca |
| `master.admin` | Master Admin | Master Admin; melihat riwayat login dan aktivitas semua user |


Dua peran tambahan di luar enam peran wajib handout, masing-masing dengan login terpisah:

- **Audit** (`audit.demo`, kata sandi sama dengan akun uji lain): Transaction Review, Stock Audit, Activity Monitoring, Change History, Financial Audit, Payroll Audit, Report Audit, Discrepancy Detection. Hanya-baca; tidak dapat membuka Master Admin.
- **Master Admin** (`master.admin`): User, Role & Permission Management, System Configuration, Master Data, Audit Log seluruh pengguna, Account Security, System Monitoring. Tidak ikut baseline seed dan tidak tampil di halaman login; kata sandinya diatur lewat `MASTER_ADMIN_INITIAL_PASSWORD` (lihat [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md#master-admin-dan-audit)).

## Alur yang didukung

| Flow | Rangkaian dokumen |
|---|---|
| 1 — Order to Cash | Lead → Opportunity → Quotation → Sales Order → Delivery Order → Customer Invoice → Payment |
| 2 — Procure to Pay | RFQ → Purchase Order → Receipt (Accepted) → Vendor Bill → Payment |
| 3 — Quick Counter | Counter Order → Stock validation → Done Delivery → Customer Receipt → Cash / Ledger |
| 4 — Employees dan gaji | Employee → Attendance days → Payslip → Salary Journal → Bank Payment |
| 5 — Retur | Return Inspection → Return Stock Move → Credit Note → AR adjustment |

## Menjalankan di komputer sendiri

### Cara A — Docker (paling mudah)

Butuh [Docker Desktop](https://docs.docker.com/get-started/get-docker/).

```bash
docker compose up --build
```

Buka <http://localhost:3000>, lalu login `owner.demo` / `demo1234`. Tabel dan baseline seed dibuat otomatis saat pertama kali jalan.

Untuk berhenti dan menghapus data lokal:

```bash
docker compose down -v
```

### Cara B — Node.js + MySQL terpasang sendiri

Butuh [Node.js 22](https://nodejs.org/en/download) dan [MySQL 8](https://dev.mysql.com/downloads/mysql/).

1. Buat database dan pengguna (jalankan di klien MySQL sebagai root):

   ```sql
   CREATE DATABASE nusabite CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE DATABASE nusabite_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'nusabite'@'localhost' IDENTIFIED BY 'nusabite';
   GRANT ALL ON nusabite.* TO 'nusabite'@'localhost';
   GRANT ALL ON nusabite_test.* TO 'nusabite'@'localhost';
   ```

2. Salin contoh konfigurasi, lalu sesuaikan bila perlu:

   ```bash
   cp .env.example .env
   ```

3. Pasang dependensi:

   ```bash
   npm ci
   ```

4. Isi baseline seed:

   ```bash
   npm run db:reset
   ```

5. Jalankan aplikasi:

   ```bash
   npm start
   ```

6. Buka <http://localhost:3000>.

## Perintah

| Perintah | Fungsi |
|---|---|
| `npm start` | Menjalankan server (port 3000) |
| `npm run dev` | Server dengan muat ulang otomatis saat file berubah |
| `npm run db:reset` | Membuat ulang tabel dan memulihkan baseline seed. **Menghapus semua data di database yang dituju.** |
| `npm test` | Tes lapisan layanan + constraint database (memakai database terpisah `nusabite_test`) |
| `npm run evidence` | Menjalankan T-01 … T-38 lewat UI (Playwright), menulis ulang screenshot dan `docs/TEST_RESULTS.md`. Server harus sedang berjalan. **Me-reset database aplikasi ke baseline berkali-kali — jangan diarahkan ke database produksi.** |
| `npm run lint` | Pemeriksaan gaya kode (ESLint) |

## Dokumen penyerahan

| Item (Bagian 10 handout) | Berkas |
| :--- | :--- |
| Cara menjalankan | README ini |
| Diagram arsitektur dan data | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Decision Log seluruh konflik | [docs/DECISION_LOG.md](docs/DECISION_LOG.md) |
| Hasil semua T (expected, actual, pass/fail, evidence) | [docs/TEST_RESULTS.md](docs/TEST_RESULTS.md), [docs/evidence/](docs/evidence/) |
| Matriks SR → F → S → T | [docs/TRACEABILITY.md](docs/TRACEABILITY.md) |
| AI-tool usage note | [docs/AI_USAGE.md](docs/AI_USAGE.md) |
| Role Assignment Sheet | [docs/ROLE_ASSIGNMENT.md](docs/ROLE_ASSIGNMENT.md) |
| Team Agreement | [docs/TEAM_AGREEMENT.md](docs/TEAM_AGREEMENT.md) |
| Kontribusi tiap anggota | [docs/CONTRIBUTIONS.md](docs/CONTRIBUTIONS.md) |
| Paket kerja per anggota | [docs/team/](docs/team/) |
| Defect log | [docs/DEFECT_LOG.md](docs/DEFECT_LOG.md) |
| Ai Usage | [docs/AI_USAGE.md](docs/AI_USAGE.md)|

## Struktur folder

```
src/        app.js, server.js, config.js, db.js, seed.js, schema.sql, policies.js
  lib/      hak akses, transaksi + audit, perhitungan PBJT, penomoran
  services/ aturan bisnis per modul (satu transaksi database per aksi)
  routes/   halaman per modul
views/      templat EJS (partials + pages)
public/     CSS dan JavaScript tampilan
test/       tes layanan dan ketahanan (race, regresi)
e2e/        skenario UI T-01 … T-38 + pengambil screenshot
docs/       dokumen penyerahan
```
