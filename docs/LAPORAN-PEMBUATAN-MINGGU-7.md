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

## 6. Lampiran Cuplikan Kode Utama (Minggu 7)

### `app/models/schedule.py` ([Lihat kode lengkap di GitHub (127 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/models/schedule.py))

````python
from datetime import time

from sqlalchemy import (
    CheckConstraint,
    ForeignKey,
    Index,
    Integer,
    String,
    Time,
    UniqueConstraint,
)
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base


class Ruangan(Base):
    """Tabel ruangan kuliah (kode sebagai primary key alami, mis. 'A101', 'LAB1')."""

    __tablename__ = "ruangan"
    __table_args__ = (
        CheckConstraint("kapasitas >= 1", name="ck_ruangan_kapasitas_pos"),
    )

    kode: Mapped[str] = mapped_column(String(16), primary_key=True)
    nama: Mapped[str] = mapped_column(String(100), nullable=False)
    kapasitas: Mapped[int] = mapped_column(Integer, nullable=False)

    def __repr__(self) -> str:
        return f"<Ruangan {self.kode} ({self.nama}, cap={self.kapasitas})>"


class Dosen(Base):
    """Tabel dosen pengampu mata kuliah dengan NIDN unik."""

    __tablename__ = "dosen"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    nidn: Mapped[str] = mapped_column(String(20), unique=True, nullable=False)
    nama: Mapped[str] = mapped_column(String(120), nullable=False)

    def __repr__(self) -> str:
        return f"<Dosen id={self.id} nidn={self.nidn} nama={self.nama}>"


class Kelas(Base):
    """Kelas paralel dari sebuah mata kuliah (mis. Basis Data Kelas A & Kelas B)."""

    __tablename__ = "kelas"
    __table_args__ = (
        UniqueConstraint("kode_mk", "nama_kelas", "semester", name="uq_kelas_mk_nama_sem"),
        CheckConstraint("kuota >= 1", name="ck_kelas_kuota_pos"),
        CheckConstraint("LENGTH(semester) = 5", name="ck_kelas_semester_len"),
    )

# ... (dipotong untuk ringkasan laporan; total 127 baris — lihat lengkap di GitHub)
````
### `app/services/conflict_detector.py` ([Lihat kode lengkap di GitHub (125 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/services/conflict_detector.py))

````python
from collections import defaultdict
from collections.abc import Callable, Sequence
from dataclasses import dataclass
from datetime import time
from itertools import combinations
from typing import Literal, Protocol

ConflictType = Literal["room_conflict", "lecturer_conflict"]


class ScheduleLike(Protocol):
    """Protocol yang dipenuhi baik oleh `JadwalSlot` (ringan, tanpa DB) maupun
    model ORM `Jadwal` (SQLAlchemy).
    """

    id: int
    hari: int
    jam_mulai: time
    jam_selesai: time
    ruangan_kode: str
    dosen_id: int


@dataclass(frozen=True)
class JadwalSlot:
    """Representasi ringan satu slot jadwal tanpa ketergantungan database."""

    id: int
    hari: int
    jam_mulai: time
    jam_selesai: time
    ruangan_kode: str
    dosen_id: int


@dataclass(frozen=True)
class Conflict:
    """Hasil deteksi konflik yang immutable (frozen) agar bisa dimasukkan ke `set`
    dan dihitung dengan `collections.Counter`.

    Hanya ada dua tipe konflik sah: `room_conflict` dan `lecturer_conflict`.
    Irisan waktu saja tanpa ruang atau dosen yang sama BUKAN konflik.
    """

    type: ConflictType
    affected: tuple[int, int]


def pasangan(id1: int, id2: int) -> tuple[int, int]:
    """Mengurutkan pasangan ID jadwal sehingga (A, B) dan (B, A) menghasilkan
    objek `Conflict` yang identik.
    """
    return (id1, id2) if id1 <= id2 else (id2, id1)


def is_time_overlap(a: ScheduleLike, b: ScheduleLike) -> bool:
    """Aturan interval setengah terbuka [jam_mulai, jam_selesai):
    Bertumpuk jika hari sama DAN a.jam_mulai < b.jam_selesai DAN b.jam_mulai < a.jam_selesai.

    Kuliah bersambung (mis. 08:00-09:40 dan 09:40-11:20) TIDAK dianggap bertumpuk
# ... (dipotong untuk ringkasan laporan; total 125 baris — lihat lengkap di GitHub)
````
### `app/services/scheduling_service.py` ([Lihat kode lengkap di GitHub (222 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-7/blob/main/app/services/scheduling_service.py))

````python
from dataclasses import dataclass
from datetime import time
from typing import Any, Optional

from sqlalchemy import and_, func, or_, select
from sqlalchemy.orm import Session

from app.exceptions import (
    CapacityExceededError,
    ScheduleConflictError,
    ScheduleNotFoundError,
)
from app.models.krs import KRSDetail
from app.models.schedule import Dosen, Jadwal, Kelas, Ruangan
from app.services.conflict_detector import Conflict, detect_schedule_conflicts


@dataclass(frozen=True)
class ScheduleData:
    """Data tervalidasi untuk membuat atau memperbarui satu pertemuan jadwal."""

    kelas_id: int
    ruangan_kode: str
    dosen_id: int
    hari: int
    jam_mulai: time
    jam_selesai: time


class SchedulingService:
    """Service layer pintu tunggal untuk manajemen Jadwal & Ruang (Minggu 7).

    Prinsip desain:
    - Single Responsibility: bebas detail HTTP, menerima `Session`.
    - `create_jadwal` dan `update_jadwal` berbagi satu method `_simpan()`.
    - Pessimistic locking dengan urutan tetap (`Ruangan` dulu, lalu `Dosen`)
      untuk mencegah race condition sekaligus mencegah deadlock.
    - Objek jadwal baru ditambahkan ke session PALING AKHIR setelah semua
      pemeriksaan lulus agar autoflush SQLAlchemy tidak membuat jadwal baru
      terdeteksi bentrok dengan dirinya sendiri.
    """

    def __init__(self, session: Session) -> None:
        self._session = session

    def _kunci_ruangan_dan_dosen(
        self,
        ruangan_kode: str,
        dosen_id: int,
    ) -> tuple[Ruangan, Dosen]:
        """Mengunci baris Ruangan lebih dulu lalu baris Dosen dengan `FOR UPDATE`.

        Urutan tetap (Ruangan -> Dosen) menjamin dua transaksi paralel tidak
        saling menunggu selamanya (deadlock-free).
        """
# ... (dipotong untuk ringkasan laporan; total 222 baris — lihat lengkap di GitHub)
````
