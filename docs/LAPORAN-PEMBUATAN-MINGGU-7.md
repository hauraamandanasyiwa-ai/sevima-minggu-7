# Laporan Pembuatan Sistem — Minggu 7

## Implementasi Modul Jadwal & Ruang — Detektor Bentrok 3D (Naive vs Sort-and-Sweep)

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Penjadwalan & Ruangan — Minggu 7  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 7:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-7  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-7.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-7/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-7.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Pembangunan Modul Jadwal & Ruang yang terintegrasi dengan SEVIMA-Mini. Fokus utama pada pemodelan Ruangan, Dosen, Kelas, dan Jadwal, implementasi dua algoritma deteksi bentrok 3 dimensi (O(n^2) oracle vs O(n log n + k) Sort-and-Sweep), validasi kapasitas kelas, dan locking anti-deadlock.

## 2. Komponen & Fitur Utama yang Dibangun

- 4 model domain baru (Ruangan, Dosen, Kelas, Jadwal) dengan CheckConstraint waktu (jam_mulai < jam_selesai) serta indeks gabungan (hari, ruangan) dan (hari, dosen).
- Detektor bentrok 3 dimensi dengan interval setengah terbuka [jam_mulai, jam_selesai) sehingga jadwal bersambung tepat waktu tidak dianggap bentrok.
- Dua implementasi detektor: Naive O(n^2) sebagai oracle pengujian dan versi teroptimasi Grouping + Sort-and-Sweep O(n log n + k).
- SchedulingService dengan pessimistic locking berurutan (Ruangan -> Dosen) anti-deadlock, capacity check max(kuota, terdaftar) <= kapasitas, dan API REST /schedules.
- Differential Testing & Property-Based Testing menggunakan Hypothesis untuk menjamin keluaran algoritma teroptimasi identik 100% dengan algoritma naif.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/models/schedule.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/models/schedule.py) | Model ORM Ruangan, Dosen, Kelas, dan Jadwal |
| [`app/services/conflict_detector.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/services/conflict_detector.py) | Detektor bentrok 3D Naive O(n^2) & Sort-and-Sweep O(n log n) |
| [`app/services/scheduling_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/services/scheduling_service.py) | Service CRUD jadwal, capacity check, dan lock anti-deadlock |
| [`app/routers/schedule.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/routers/schedule.py) | Endpoint REST API /schedules dan /schedules/conflicts |
| [`docs/ADR-003-conflict-detection-algorithm.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/docs/ADR-003-conflict-detection-algorithm.md) | ADR pemilihan algoritma Sort-and-Sweep |

## 4. Pengujian, Validasi & Cara Menjalankan

Lulus pengujian unit detektor bentrok, differential testing Hypothesis antara versi naif dan sweep, capacity check, serta seed data bentrok ruang & dosen.

```bash
python -m pytest -v && python -m uvicorn app.main:app --reload --port 8003
```

## 5. Riwayat Commit GitHub (Minggu 7)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`2390dbe`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/commit/2390dbe) | 2026-11-20 | feat(schedule): implementasi modul Jadwal & Ruang Minggu 7 (model, detektor 3D naive+sweep, SchedulingService, capacity check, tests, docs) |
