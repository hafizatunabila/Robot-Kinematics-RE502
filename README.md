# Praktikum 2: Kolaborasi Tim dan CI Modul Kinematika dengan GitHub

Praktikum 2, mata kuliah **TRR502 Arsitektur Sistem Robot Cerdas**
Program Studi Teknologi Rekayasa Robotika, Politeknik Negeri Batam, 2026

| Nama                              | NIM        | Peran | Bagian yang dikerjakan                       |
| --------------------------------- | ---------- | ----- | -------------------------------------------- |
| Nur Hafidzatun Nabila             | 4222401012 | A     | Maintainer: repo, CI, ruleset, review, rilis |
| Rahel Evanggelisa Mahanaim Sinaga | 4222401022 | B     | Issue #2: fungsi `inverse`                   |
| Aldi Faber Sulaeman Pakpahan      | 4222401002 | C     | Issue #3: fungsi `saturate`                  |

Repositori ini berisi pustaka Python kecil bernama **`diffdrive`**, yaitu kinematika untuk robot *differential drive* (robot dengan dua roda penggerak kiri dan kanan). Pustakanya dipakai sebagai bahan latihan kerja tim lewat GitHub: pembagian tugas dengan Issue, kerja di branch masing-masing, saling *review* lewat Pull Request, dan pengecekan otomatis dengan GitHub Actions sebelum kode boleh masuk ke `main`.

Jadi fokus praktikum ini ada pada **alur kerja tim**, bukan pada seberapa rumit kodenya.

## Tujuan

1. Menghubungkan repositori lokal ke GitHub memakai SSH.
2. Mengatur pekerjaan tim lewat Issue, branch, dan Pull Request.
3. Memasang GitHub Actions untuk *lint* (`ruff`) dan *unit test* (`pytest`) otomatis, serta ruleset untuk melindungi branch `main`.
4. Melakukan *code review*, menyelesaikan konflik di Pull Request, dan menerbitkan Release.

## Isi Pustaka `diffdrive`

Semua fungsi ada di `diffdrive/kinematics.py`.

| Fungsi                                     | Fungsinya                                                                                                          | Dikerjakan |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ---------- |
| `forward(v_left, v_right, wheel_base)`     | Mengubah kecepatan roda kiri dan kanan menjadi kecepatan linier `v` (m/s) dan kecepatan sudut `w` (rad/s).        | A          |
| `integrate_pose(x, y, theta, v, w, dt)`    | Memperbarui posisi dan arah robot (pose) dengan integrasi Euler selama `dt` detik.                                | A          |
| `inverse(v, w, wheel_base)`                | Kebalikan `forward`: dari `v` dan `w` menjadi kecepatan roda kiri dan kanan. Dipakai untuk menerjemahkan `cmd_vel`. | B          |
| `saturate(v_left, v_right, v_max)`         | Membatasi kecepatan roda agar tidak melewati `v_max`, dengan rasio kiri-kanan tetap sama sehingga arah belok tidak berubah. | C          |

## Pembagian Kerja

Kami bertiga, dan masing-masing memegang satu peran sesuai modul.

**Anggota A, Nur Hafidzatun Nabila (Maintainer)**
- Menyiapkan proyek awal (`forward`, `integrate_pose`, tes, dan konfigurasi) dan workflow CI.
- Membuat repositori di GitHub dan mengunggah kode pertama.
- Mengundang B dan C sebagai kolaborator, lalu memasang ruleset `main`: wajib lewat Pull Request, wajib 1 approval, dan wajib lulus check `test (3.10)` dan `test (3.12)`.
- Membuat Issue #1 sampai #3 beserta assignee dan label.
- Me-review dan meng-approve Pull Request B dan C, lalu me-merge keduanya.
- Menerbitkan Release **v1.0.0**.

**Anggota B, Rahel Evanggelisa Mahanaim Sinaga (Developer)**
- Mengerjakan **Issue #2**: menambah fungsi `inverse` dan tes `test_inverse_kebalikan_forward`.
- Mengerjakan di branch `feature/2-inverse`, lalu membuka **Pull Request #4** dengan `Closes #2`.

**Anggota C, Aldi Faber Sulaeman Pakpahan (Developer)**
- Mengerjakan **Issue #3**: menambah fungsi `saturate` dan tes `test_saturasi_menjaga_rasio`.
- Mengerjakan di branch `feature/3-saturasi`, lalu membuka **Pull Request #5** dengan `Closes #3`.
- Sengaja memasukkan `import os` yang tidak terpakai supaya CI gagal, membaca log galatnya, lalu memperbaikinya.
- Memperbarui branch dari `main` setelah PR B ter-merge, lalu menyelesaikan konflik di `kinematics.py` dan `test_kinematics.py`.

## Alur Kerja Tim

```mermaid
flowchart LR
    A1[A: repo, CI,<br/>ruleset, Issue] --> B1[B: branch<br/>feature/2-inverse]
    A1 --> C1[C: branch<br/>feature/3-saturasi]
    B1 --> B2[PR #4<br/>CI hijau]
    B2 --> B3[A review,<br/>approve, merge]
    C1 --> C2[PR #5<br/>CI merah]
    C2 --> C3[C perbaiki lint<br/>CI hijau]
    B3 --> C4[C update branch<br/>selesaikan konflik]
    C3 --> C4
    C4 --> C5[A review,<br/>approve, merge]
    C5 --> R[A: Release v1.0.0]
```

Satu aturan penting dari ruleset: **tidak ada yang boleh push langsung ke `main`**, termasuk A. Semua perubahan harus lewat Pull Request yang lulus CI dan disetujui.

## Hasil

- **Repositori jalan penuh**: 3 Issue, 2 Pull Request yang ter-merge, dan 1 Release.
- **CI hijau** pada Python 3.10 dan 3.12. Tiap versi menjalankan `ruff check .` lalu `pytest -v`.
- **5 unit test lulus** setelah semua fitur digabung (3 tes dari A, 1 dari B, 1 dari C).
- **Issue tertutup otomatis** begitu PR ter-merge, berkat kata kunci `Closes #2` dan `Closes #3`.
- **CI berhasil menangkap kesalahan** di PR C. `import os` yang tidak terpakai terdeteksi `ruff` (kode `F401`), tombol merge diblokir ruleset, dan baru terbuka setelah diperbaiki.
- **Konflik merge berhasil diselesaikan** di PR C. B dan C sama-sama menambah fungsi di akhir file yang sama dan mengubah baris `import` yang sama. Kedua fungsi dipertahankan, lalu seluruh tes dijalankan ulang untuk memastikan hasil gabungannya benar.

### Bukti di GitHub

- [Tab Actions (riwayat CI)](https://github.com/hafizatunabila/Robot-Kinematics-RE502/actions)
- [Issue #2: Inverse kinematics](https://github.com/hafizatunabila/Robot-Kinematics-RE502/issues/2)
- [Issue #3: Saturasi kecepatan roda](https://github.com/hafizatunabila/Robot-Kinematics-RE502/issues/3)
- [Pull Request #4: inverse kinematics (B)](https://github.com/hafizatunabila/Robot-Kinematics-RE502/pull/4)
- [Pull Request #5: saturasi kecepatan roda (C)](https://github.com/hafizatunabila/Robot-Kinematics-RE502/pull/5)
- [Releases (v1.0.0)](https://github.com/hafizatunabila/Robot-Kinematics-RE502/releases)

## Struktur Folder

```
Robot-Kinematics-RE502/
├── .github/workflows/ci.yml       # workflow CI: ruff + pytest (Python 3.10 dan 3.12)
├── diffdrive/
│   ├── __init__.py
│   └── kinematics.py              # forward, integrate_pose, inverse, saturate
├── tests/
│   └── test_kinematics.py         # 5 unit test
├── .gitignore
├── pyproject.toml                 # konfigurasi proyek, pytest, dan ruff
├── requirements-dev.txt           # pytest dan ruff
└── README.md
```

## Cara Menjalankan

Butuh Git dan Python 3.10 ke atas. Contoh di bawah memakai Git Bash di Windows.

```bash
# 1. Clone repo
git clone https://github.com/hafizatunabila/Robot-Kinematics-RE502.git
cd Robot-Kinematics-RE502

# 2. Buat dan aktifkan virtual environment
python -m venv .venv
source .venv/Scripts/activate      # Linux/macOS: source .venv/bin/activate

# 3. Pasang dependensi
pip install -r requirements-dev.txt

# 4. Jalankan lint dan unit test
ruff check .
pytest -v
```

Hasil yang diharapkan: `All checks passed!` dan `5 passed`.

Contoh pemakaian fungsinya:

```python
from diffdrive.kinematics import forward, inverse, saturate

L = 0.30  # jarak antar-roda (m)

# Perintah cmd_vel (v = 0.4 m/s, w = 0.8 rad/s) -> kecepatan roda
v_left, v_right = inverse(0.4, 0.8, L)

# Batasi kecepatan roda maksimum 0.3 m/s, rasio kiri-kanan tetap
v_left, v_right = saturate(v_left, v_right, 0.3)

# Hitung balik ke kecepatan robot
v, w = forward(v_left, v_right, L)
```

## Kesimpulan

Dari praktikum ini kami belajar bahwa kerja tim di GitHub itu soal **disiplin alur**, bukan cuma soal kode. Dengan ruleset, tidak ada kode yang masuk ke `main` tanpa lewat Pull Request, lulus CI, dan disetujui satu orang lain. CI terbukti berguna: kesalahan kecil seperti `import` yang tidak terpakai langsung tertangkap sebelum sampai ke `main`. Pada robot sungguhan, perlindungan seperti ini membantu mencegah kode yang belum teruji ikut terpasang ke robot.

Konflik merge juga ternyata hal yang wajar kalau dua orang mengubah bagian file yang sama. Yang penting, setelah konflik diselesaikan, seluruh tes dijalankan ulang, karena konflik yang beres secara teks belum tentu benar secara logika. Terakhir, Issue yang dihubungkan ke Pull Request lewat `Closes #...` membuat jejak pekerjaan jadi rapi: dari kebutuhan, kode, review, sampai rilis semuanya tercatat dan bisa ditelusuri.

Rencana pengembangan berikutnya adalah fungsi `odometry_from_ticks` untuk menghitung odometri dari tick encoder, yang akan dikerjakan lewat alur Pull Request yang sama sampai rilis v1.1.0.
