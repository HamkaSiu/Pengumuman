# Website Pengumuman Hasil Wawancara HAMKA

Aplikasi web statis (*Static Web Application*) untuk mengecek status kelulusan wawancara calon anggota baru **HAMKA (Himpunan Mahasiswa Komputer dan Akuntansi)** berdasarkan **Nomor Induk Mahasiswa (NIM)**.

## Struktur Proyek

```text
/
├── index.html          # Halaman utama aplikasi (UI Tailwind CSS & Logika ES6+)
├── data/
│   └── peserta.json    # Data hasil wawancara peserta
├── assets/
│   └── logo-hamka.svg  # Logo vektor HAMKA & favicon
└── README.md           # Dokumentasi penggunaan & deployment
```

## Fitur Utama

- **Pencarian & Validasi NIM Real-time:** Auto-trimming spasi, validasi input wajib angka, tombol bersihkan cepat (*Clear*), dan tombol **Cek Hasil** dengan *loading indicator*.
- **3 Kondisi Card Hasil Seleksi:**
  - `LOLOS`: Status kelulusan, divisi penerima, pesan selamat, tombol gabung grup WhatsApp, dan tombol salin tautan dengan notifikasi *toast*.
  - `BELUM_LOLOS`: Pesan apresiasi dan penyemangat dari HAMKA.
  - `TIDAK_DITEMUKAN`: Pesan informatif jika NIM tidak terdaftar.
- **Keamanan:** Proteksi XSS menggunakan *HTML escaping* dan sanitasi tautan sebelum render ke DOM.

## Format Data (`data/peserta.json`)

```json
[
  {
    "nim": "202311009",
    "nama": "Siti Rahmawati",
    "status": "LOLOS",
    "divisi": "Divisi Humas & Multimedia",
    "pesan": "Selamat! Anda dinyatakan Lolos wawancara penerimaan anggota HAMKA.",
    "waGroupLink": "https://chat.whatsapp.com/ExampleGroupHAMKA1"
  }
]
```

Nilai `status` yang didukung: `"LOLOS"` dan `"BELUM_LOLOS"`.

## Menjalankan Secara Lokal

Karena aplikasi membaca `data/peserta.json` melalui `fetch()`, jalankan menggunakan web server lokal (bukan membuka file `file://` secara langsung):

- **VS Code Live Server:** Klik kanan `index.html` -> **Open with Live Server**.
- **Python:**
  ```bash
  python -m http.server 8000
  ```
  Lalu buka `http://localhost:8000` di browser.

## Deployment

- **GitHub Pages:** Push seluruh file ke repository GitHub, buka **Settings -> Pages**, lalu pilih branch `main` (root `/`).
- **Vercel / Netlify:** Hubungkan repository GitHub secara langsung sebagai proyek statis tanpa build command tambahan.
