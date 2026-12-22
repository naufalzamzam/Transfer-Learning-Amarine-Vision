Baik, karena ini **untuk diri sendiri saja** (bukan kerja tim), saya akan revisi perintah synchronize tanpa membuat branch baru.

Berikut adalah **perintah synchronize ke repository sendiri (tanpa branch baru)** dengan format yang sama seperti file `git_github.md` Anda.

---

# 4. Sinkronisasi Repository Sendiri (Tanpa Branch Baru)

> **Catatan:** Bagian ini digunakan jika Anda bekerja di **repository milik sendiri** dan **hanya sendiri** (bukan tim). Karena tidak perlu memisahkan pekerjaan, Anda bisa langsung bekerja di branch `main`.

---

## 4.1 Apa Itu Origin?

**Origin** adalah nama default untuk remote repository yang berada di GitHub (milik Anda sendiri).

**Fungsi:**
- Menghubungkan repository lokal di komputer dengan repository di GitHub
- Digunakan untuk pull (mengambil) dan push (mengirim) perubahan

---

## 4.2 Cek Remote Repository

```bash
git remote -v
```

**Penjelasan:**
- Melihat daftar remote yang terhubung ke repository lokal
- Output akan menampilkan:
  ```
  origin  https://github.com/username/nama-repo.git (fetch)
  origin  https://github.com/username/nama-repo.git (push)
  ```

**Alasan:**
- Memastikan remote `origin` sudah terhubung dengan benar

---

## 4.3 Tambahkan Remote Origin (Jika Belum Ada)

```bash
git remote add origin https://github.com/username/nama-repo.git
```

**Penjelasan:**
- Perintah ini hanya dilakukan **sekali saja** saat pertama kali setup
- Ganti `username/nama-repo.git` dengan repository milik Anda

---

## 4.4 UPDATE REPOSITORY (WAJIB sebelum mulai kerja)

```bash
git status
git pull origin main
```

**Penjelasan:**
- `git status` → memastikan tidak ada perubahan yang belum di-commit
- `git pull origin main` → ambil update terbaru dari GitHub

**Alasan:**
- Memastikan repository lokal dalam kondisi bersih sebelum bekerja
- Mengambil perubahan terbaru (misal dari komputer lain atau edit langsung di GitHub)

---

## 4.5 Kerjakan Perubahan

Lakukan perubahan pada file yang ingin diedit.

**Catatan:** Karena sendiri, Anda langsung bekerja di branch `main`. Tidak perlu membuat branch baru.

---

## 4.6 Simpan Perubahan (Commit)

```bash
git add .
git commit -m "deskripsi perubahan yang dilakukan"
```

**Penjelasan:**
- `git add .` → menambahkan semua file yang berubah
- `git commit -m "pesan"` → menyimpan perubahan secara permanen

**Alasan:**
- Menyimpan perubahan di repository lokal
- Mencatat riwayat kerja

---

## 4.7 Kirim ke GitHub (Push)

```bash
git push origin main
```

**Penjelasan:**
- Mengirim commit lokal ke GitHub

**Alasan:**
- Agar perubahan tersimpan di cloud
- Bisa diakses dari komputer lain

---

## 4.8 FULL SYNCHRONIZE (Jika Ingin Satu Perintah Lengkap)

```bash
git status && git pull origin main && git add . && git commit -m "update" && git push origin main
```

**Penjelasan:**
- Rangkaian perintah lengkap dari cek status → pull → add → commit → push dalam satu baris

**Alasan:**
- Efisien untuk workflow cepat
- Pastikan Anda yakin dengan perubahan sebelum menjalankan

---

## 4.9 Cara Mengatasi Konflik (Jika Terjadi)

Konflik jarang terjadi jika hanya sendiri, tapi bisa terjadi jika:
- Anda edit file langsung di GitHub, lalu edit juga di lokal
- Ada perubahan dari komputer lain yang bentrok

```bash
git pull origin main
# VS Code akan menandai file yang konflik
# Edit file, selesaikan konflik manual
git add .
git commit -m "resolve conflict"
git push origin main
```

---

## 4.10 RINGKASAN PERINTAH (Yang Sering Dipakai Sehari-hari)

| Langkah | Perintah | Fungsi |
|---------|----------|--------|
| Cek status | `git status` | Lihat file yang berubah |
| Ambil update | `git pull origin main` | Download dari GitHub |
| Stage semua | `git add .` | Siapkan semua file |
| Commit | `git commit -m "pesan"` | Simpan di lokal |
| Upload | `git push origin main` | Kirim ke GitHub |

---

## 4.11 Contoh Workflow Sehari-hari (Copy-Paste Langsung)

```bash
# 1. Pagi hari - ambil update terbaru
git pull origin main

# 2. Kerjakan tugas... (edit file)

# 3. Selesai - simpan dan upload
git add .
git commit -m "update tugas"
git push origin main
```

**Cukup 3 langkah:** `pull` → kerja → `add` + `commit` + `push`

---

## 4.12 Perbedaan dengan Workflow Fork (Kerja Tim)

| Aspek | Repository Sendiri (Anda sendiri) | Fork (Kerja Tim) |
|-------|-----------------------------------|------------------|
| Branch yang digunakan | Langsung `main` | Buat branch baru setiap kerja |
| Perintah pull | `git pull origin main` | `git pull upstream main` |
| Perintah push | `git push origin main` | `git push origin nama-branch` |
| Perlu Pull Request? | ❌ Tidak | ✅ Ya |
| Perlu branch baru? | ❌ Tidak | ✅ Ya, setiap pekerjaan |

---

**Catatan Penting:**
- Karena hanya sendiri, **tidak perlu repot dengan branch baru atau Pull Request**
- Cukup commit langsung ke `main`, lalu `push`
- Jika suatu saat mulai kerja tim, baru gunakan alur branch dan Pull Request seperti di file `git_github.md` bagian 3

---