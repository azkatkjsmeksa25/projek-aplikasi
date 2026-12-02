# Catatan Penggunaan AI

Dokumen ini mencatat penggunaan AI secara jujur sesuai juknis (Bagian 7 video presentasi dan butir 3 ketentuan repository).

> **Penting:** bagian B wajib diisi sendiri dengan pengalaman AI-mu. Jangan mengarang prompt atau hasil. Di video nanti kamu harus bisa menjelaskan apa yang sebenarnya terjadi.

---

## A. AI yang dipakai saat merapikan repository (catatan sesi ini)

- **Tool AI:** OpenCode (model `Hy4 flash Free`), 3 Desember 2026.
- **Keperluan:** merapikan struktur repository agar sesuai juknis — membuat `README.md`, `AI_LOG.md`, `.gitignore`, flowchart (`docs/flowchart.md`), panduan collaborator, dan mengambil screenshot nyata dari aplikasi yang sedang berjalan.

**Contoh prompt yang benar-benar diketik:**

> https://github.com/azkatkjsmeksa25/projek-aplikasi.git
> https://docs.google.com/document/d/1H6RbBiZNv_yPDixfkTkqFf0VMio0buSQdQTDwL2O-64/edit?usp=sharing
> lengkapi repo github ku sesuai juknis diatas

**Bagian yang dibantu AI:** dokumentasi repository (README, AI_LOG, flowchart), struktur folder, `.gitignore`, dan otomatisasi pengambilan screenshot.

**Bagian yang dikerjakan sendiri:** seluruh source code `main.py` sudah dibuat sebelumnya oleh pembuat dan **tidak diubah** oleh AI. Logika rekomendasi, perbandingan, dan validasi tetap sesuai kode asli agar penjelasan di video cocok dengan kode.

**Verifikasi:** AI menjalankan `python main.py`, menekan tombol di aplikasi, lalu memeriksa hasil tangkapan layar satu per satu. Flowchart dibuat dengan mengikuti alur kode yang ada, bukan dari perkiraan.

**Yang diubah / ditolak dari saran AI:**

- Saran untuk menyimpan `main.exe` dibatalkan: file build berukuran sekitar 10 MB tidak perlu masuk repository, oleh karena itu ditambahkan ke `.gitignore`.
- AI tidak mengganti logika program atau menambah fitur baru secara diam-diam.
- AI tidak bisa mengganti nama repository dan mengundang guru karena dua tindakan itu memerlukan akun GitHub pemilik lewat browser — dilakukan manual oleh pembuat (lihat `docs/collaborator-invite.md`).

**Yang dipelajari:** cara menyusun README yang informatif, menggambar alur program dari kode, dan membedakan file sumber dengan file hasil build.

---

## B. Penggunaan AI oleh pembuat (ISI SENDIRI SECARA JUJUR)

Salin dan lengkapi bagian ini berdasarkan pengalamanmu sendiri. Contoh isian ditulis dalam kurung siku — hapus dan ganti dengan kenyataan.

### 1. Tool dan tujuan

- AI yang dipakai: `[ChatGPT / Gemini / Claude / Copilot / lainnya / tidak ada]`
- Dipakai untuk: `[cari ide / jelaskan konsep tkinter / cari penyebab error / minta contoh kode / lainnya]`

### 2. Contoh prompt asli

```
[Tulis prompt yang benar-benar kamu ketik, tampilkan juga di video]
```

### 3. Bagian yang dibantu AI vs. bagian sendiri

- Dibantu AI: `[sebutkan bagian tertentu, misalnya: menjelaskan perbedaan list dan dictionary]`
- Dikerjakan sendiri: `[misalnya: seluruh logika rekomendasi dan perbandingan]`

### 4. Verifikasi dan perubahan

- Cara memastikan jawaban AI benar: `[misalnya: dijalankan di Thonny, dibandingkan dengan docs.python.org, ditambah print() untuk mengecek nilai]`
- Yang diubah / diperbaiki / ditolak: `[tulis secara konkret]`

### 5. Yang dipelajari

`[Tulis dengan bahasamu sendiri]`
