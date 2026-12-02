# Alur Program — Aplikasi Rekomendasi Laptop

Flowchart ini dibuat berdasarkan kode yang sebenarnya ada di `main.py`. File Markdown ini otomatis tampil sebagai diagram di GitHub (Mermaid). Untuk versi gambar, buka halaman ini di GitHub atau unduh/download file ini lalu render dengan editor Mermaid.

```mermaid
flowchart TD
    A([Mulai]) --> B["Buat jendela Tkinter<br/>definisikan 3 tab"]
    B --> C["Tampilkan tab Panduan<br/>tampilkan_panduan()"]
    C --> D{"Pengguna memilih tab"}

    D -->|Rekomendasi| E["Pilih budget & kebutuhan<br/>combo_budget, combo_kebutuhan"]
    E --> F["Klik tombol Cari Rekomendasi<br/>rekomendasikan_laptop()"]
    F --> G{"Budget atau kebutuhan kosong?"}
    G -->|Ya| H["messagebox.showwarning<br/>kembali ke input"]
    H --> D
    G -->|Tidak| I["Ambil batas harga & kategori<br/>dari dictionary"]
    I --> J["Perulangan: for setiap laptop<br/>di daftar_laptop"]
    J --> K{"Harga dalam rentang<br/>DAN kategori sesuai?"}
    K -->|Ya| L["Tambahkan laptop ke daftar hasil"]
    K -->|Tidak| M["Lewati laptop ini"]
    L --> J
    M --> J
    J -->|semua laptop selesai| N{"Daftar hasil kosong?"}
    N -->|Ya| O["Tampilkan pesan<br/>belum ditemukan"]
    N -->|Tidak| P["Urutkan hasil berdasarkan harga"]
    P --> Q["Tampilkan daftar rekomendasi<br/>tampilkan_text()"]
    O --> D
    Q --> D

    D -->|Perbandingan| R["Pilih Laptop Pertama & Kedua"]
    R --> S{"Kedua pilihan kosong<br/>atau laptop sama?"}
    S -->|Ya| T["messagebox.showwarning<br/>kembali ke input"]
    T --> D
    S -->|Tidak| U["cari_laptop() untuk kedua nama"]
    U --> V["Hitung selisih harga<br/>bandingkan nilai RAM"]
    V --> W["Tampilkan hasil perbandingan"]
    W --> D

    D -->|Panduan| X["Tampilkan teks panduan<br/>dan tips memilih laptop"]
    X --> D

    D -->|Tutup jendela| Z([Selesai<br/>root.mainloop berhenti])
```

## Pseudocode

```
MULAI
    buat jendela utama
    buat tiga tab: Rekomendasi, Perbandingan, Panduan
    tampilkan panduan

    SELAMA jendela terbuka:
        JIKA pengguna di tab Rekomendasi:
            baca budget dan kebutuhan dari combobox
            JIKA budget atau kebutuhan kosong:
                tampilkan peringatan
            SELSE:
                tentukan batas harga dan kategori
                hasil = daftar kosong
                UNTUK SETIAP laptop DALAM daftar_laptop:
                    JIKA harga di dalam rentang DAN kategori sesuai:
                        tambahkan laptop ke hasil
                JIKA hasil kosong:
                    tampilkan pesan "belum ditemukan"
                SELSE:
                    urutkan hasil dari harga terendah
                    tampilkan daftar rekomendasi

        JIKA pengguna di tab Perbandingan:
            baca nama laptop pertama dan kedua
            JIKA kosong atau sama:
                tampilkan peringatan
            SELSE:
                cari data kedua laptop
                hitung selisih harga
                bandingkan RAM
                tampilkan hasil perbandingan

        JIKA pengguna di tab Panduan:
            tampilkan teks panduan dan tips

    SELESAI
```

## Hubungan Flowchart dengan Kode

| Bagian flowchart | Fungsi / baris di `main.py` |
|---|---|
| Buat jendela dan tab | `root = tk.Tk()`, `ttk.Notebook()`, bagian "MEMBUAT WINDOW" |
| Validasi budget & kebutuhan | `rekomendasikan_laptop()` — `if not budget or not kebutuhan` |
| Perulangan menyaring laptop | `for laptop in daftar_laptop:` dengan `if batas_min <= harga <= batas_max` |
| Pengurutan hasil | `hasil.sort(key=lambda x: x["harga"])` |
| Validasi dua laptop sama | `bandingkan_laptop()` — `if nama1 == nama2` |
| Perhitungan selisih & RAM | `selisih = abs(...)` dan perbandingan `int(ram.split()[0])` |
| Menampilkan teks | `tampilkan_text(widget, isi)` |
| Berakhir | `root.mainloop()` — berhenti saat jendela ditutup |

## Penjelasan Singkat

- **Dimulai dari mana:** saat `python main.py` dijalankan, seluruh widget dibuat, lalu `root.mainloop()` memulai event loop.
- **Percabangan (`if/else`):** ada pada validasi input, pengecekan hasil kosong, dan penentuan laptop yang lebih murah / RAM lebih besar.
- **Perulangan (`for`):** dipakai saat menyaring `daftar_laptop` dan saat menulis setiap hasil ke area teks.
- **Berakhir kapan:** ketika pengguna menutup jendela aplikasi; `mainloop()` selesai dan program berhenti.
