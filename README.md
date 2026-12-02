# Aplikasi Rekomendasi Laptop untuk Belajar

Aplikasi berbasis **Python + Tkinter** yang membantu siswa memilih laptop sesuai **budget** dan **kebutuhan** (belajar biasa, coding/TKJ, desain grafis, editing video). Program menyaring data laptop yang tersedia, lalu menampilkan rekomendasi yang sudah diurutkan dari harga terendah. Pengguna juga bisa membandingkan spesifikasi dua laptop secara berdampingan.

Projek ini dibuat untuk mata pelajaran pilihan **Pemrograman Python** di SMKN 1 Kediri (Tahun Pelajaran 2026/2027).

> **Catatan sebelum mengumpulkan:** isi sendiri bagian bertanda `[ ... ]` yang tersisa, yaitu tautan video setelah unggah, dan lengkapi `AI_LOG.md` bagian B sesuai pengalaman AI-mu.

## Fitur Utama

1. **Rekomendasi laptop** berdasarkan rentang budget dan kategori kebutuhan.
2. **Perbandingan dua laptop** — harga, processor, RAM, storage, GPU, selisih harga, dan perbandingan RAM.
3. **Tab panduan** berisi cara pakai aplikasi dan tips memilih laptop.
4. **Validasi input** — peringatan saat budget/kebutuhan belum dipilih atau dua laptop yang dibandingkan sama.
5. **Tampilan GUI** dengan tiga tab menggunakan Tkinter (`ttk.Notebook`).

## Struktur Repository

```
projek-aplikasi/
├── main.py                  # source code program (GUI Tkinter)
├── README.md                # deskripsi, fitur, cara menjalankan, pembuat
├── AI_LOG.md                # catatan penggunaan AI
├── .gitignore               # mengabaikan file build/cache
└── docs/
    ├── flowchart.md         # flowchart + pseudocode alur program
    ├── collaborator-invite.md  # panduan undang guru sebagai collaborator
    └── screenshots/         # tangkapan layar tampilan program
        ├── 01-tampilan-awal.png
        ├── 02-hasil-rekomendasi.png
        ├── 03-tab-perbandingan.png
        ├── 04-hasil-perbandingan.png
        └── 05-tab-panduan.png
```

## Cara Menjalankan

1. Pastikan **Python 3** terpasang (`python --version`).
2. Tkinter sudah termasuk dalam instalasi Python standar (tidak perlu `pip install`).
3. Jalankan dari folder projek:

   ```bash
   python main.py
   ```

4. Jendela aplikasi akan muncul. Pilih tab **Rekomendasi**, **Perbandingan**, atau **Panduan**.

Opsional — membuat file `.exe` (file hasil build **tidak** disimpan di repository):

```bash
pip install pyinstaller
pyinstaller --onefile --noconsole main.py
```

## Konsep Python yang Digunakan

| Konsep | Contoh di `main.py` |
|---|---|
| Variabel & tipe data | `daftar_laptop`, `pilihan_budget`, `pilihan_kebutuhan` |
| List berisi dictionary | `daftar_laptop` (12 data laptop) |
| Percabangan `if / elif / else` | validasi input, pengecekan hasil, perbandingan harga & RAM |
| Perulangan `for` | menyaring laptop, menampilkan daftar hasil |
| Fungsi | `format_rupiah()`, `cari_laptop()`, `rekomendasikan_laptop()`, `bandingkan_laptop()`, `tampilkan_panduan()` |
| Pengurutan dengan `lambda` | `hasil.sort(key=lambda x: x["harga"])` |
| Input/output GUI | `ttk.Combobox`, `tk.Text`, `messagebox` |
| Library | `tkinter`, `ttk`, `messagebox` |

## Pembuat

- **Nama lengkap:** M. Azka Itmanuniam Al Chaesaro
- **Kelas:** XI TKJ 1
- **Nomor absen:** 19
- **Akun GitHub:** [azkatkjsmeksa25](https://github.com/azkatkjsmeksa25)
- **Repository:** [projek-aplikasi](https://github.com/azkatkjsmeksa25/projek-aplikasi)

## Tautan Video Presentasi

`[TAUTAN VIDEO YOUTUBE / GOOGLE DRIVE — isi setelah unggah]`

Judul video: `PROJEK PYTHON - M. Azka Itmanuniam Al Chaesaro - XI TKJ 1 - Aplikasi Rekomendasi Laptop untuk Belajar`

## Catatan

- Penggunaan AI selama pengerjaan dicatat jujur di [`AI_LOG.md`](AI_LOG.md).
- Guru (`diyah.smkn1kediri@gmail.com`) wajib diundang sebagai collaborator. Caranya ada di [`docs/collaborator-invite.md`](docs/collaborator-invite.md), dan screenshot buktinya disimpan di folder `docs/`.
- Harga dan spesifikasi laptop dalam program adalah **data contoh**.
