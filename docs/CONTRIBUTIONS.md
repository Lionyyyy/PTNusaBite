# Kontribusi Anggota — Group 04 · 24SI2 · FastFood

## 1. Ringkasan per anggota

| Member | Nama | NIM | Peran | Modul | F dibangun | T diuji | Commit / PR kunci |
|---|---|---|---|---|---|---|---|
| M1 | _Klarence Hermanto_ | _03081240016_ | Product Owner, Project Manager & Business Analyst | Sales; CRM | _ F-02/F-04/
F-05/F-06/F-10_ | _T-03/04/07/08/09/10
/38_ | _Dokumen Tata Kelola, Kontak & Kredit, CRM, Sales Order_ |
| M2 | _Liony_ | _03081240003_ | Lead AI Developer | Purchase; Inventory | _ F-03/F-07/
F-08/F-11/F-12/F-17_ | _T-05/06/11–18_ | _Database & Model, Sequence, Master Produk, Purchase / Pengadaan, Inventory & Gudang, Saran pembelian & ERD
_ |
| M3 | _Evelyn Prakusya_ | _03081240017_ | UI/UX Lead | Employees; Sales (Quick Counter) | _ F-18/
F-19/F-20/F-21_ | _T-29–36_ | _Modul Karyawan (HR), Kasir / Counter, Penggajian (Payroll), Logika Dashboard KPI, Komponen UI Bersama & Halaman EJS, Dokumentasi Demo & Wireframe_ |
| M4 | _Brian Kenley_ | _03081230057_ | QA & Deployment Lead | Accounting; Invoicing | _F-01/F-09/
F-13–16/F-22_ | _T-01–02/T-19–28/
T-37–38_ | _Utilitas Inti, Layanan Akuntansi & Invoicing, Audit & Auth, Rute & Halaman EJS, Testing & Konfigurasi Deployment, Dokumentasi QA & Kontribusi_ |

## 2. Riwayat commit per akun (per 2026-11-10, cabang `main`)

Diambil dari `git log`; dipakai sebagai bahan mengisi tabel di atas. Pemetaan akun ke M1 … M4 harus dikonfirmasi tim — awalan `M1:` / `M2:` pada pesan commit hanyalah petunjuk.

| Akun GitHub | Jumlah commit | Commit yang pesannya menjelaskan isi |
|---|---|---|
| `Klarence20` | 4 | `eeb5823` M1: RACI, dokumen tata kelola · `82cdbe1` M1: kontak dan kredit · `79be68b` M1: CRM · `21e0cf1` M1: Sales order |
| `Lionyyyy` | 9 | `75a926d` M2: Database · `d56db38` M2: urut/sequence · `71108e6` M2: Master produk · `6d577dd` M2: pembelian · `2bee3fe` M2: stock · `9126d33` M2: aran pembelian & ERD |
| `evelyn8806` | 7 | 6 × "Add files via upload" (2026-11-02) · `807117f` merge PR [#1](https://github.com/Lionyyyy/PTNusaBite/pull/1) |
| `briankenley` | 16 | 12 × "Add files via upload" (2026-11-04) · `baababe` .gitignore · `d45ebad` .node-version · `264004c` .dockerignore · `5b43d0a` workflow tes otomatis |
| `Codex` (alat AI) | 2 | `f6d0bd4` Restore ERP runtime files · `4c6f15c` Add Master Admin and Audit roles — catat anggota yang menjalankannya di [AI_USAGE.md](AI_USAGE.md) |


Perintah untuk memperbarui tabel:

```bash
git shortlog -sn main
```
