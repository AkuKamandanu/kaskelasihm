# 📒 Buku Kas Kelas

Aplikasi web pencatatan kas kelas berbasis browser — bisa jalan offline maupun online, data disimpan di **localStorage** (lokal) atau disinkronkan via **Firebase / Google Drive**.

---

## ✨ Fitur

- 📊 Dashboard saldo per kategori (Kas, Komite, Tabungan, Dana Sosial)
- ➕ Input pemasukan & pengeluaran dengan kategori dan nama siswa
- 👤 Laporan per siswa — setoran dan saldo tabungan
- 📅 Rekap bulanan & tahunan
- 📁 **Ekspor & Impor database** via file Excel (`.xlsx`) — untuk backup, transfer data offline, atau berbagi antar pengguna
- 🔄 **Sinkronisasi online** via Firebase Realtime Database (real-time) atau Google Drive (polling)
- 🔒 Mode Admin / Viewer dengan kata sandi
- 📄 Ekspor laporan ke Excel & PDF

---

## 🚀 Deploy ke GitHub Pages (Gratis)

### Langkah 1 — Fork atau Upload Repositori

**Opsi A — Upload langsung:**
1. Buka [github.com/new](https://github.com/new), buat repositori baru (misal: `buku-kas-kelas`)
2. Upload semua file dari folder ini ke repositori tersebut

**Opsi B — Fork:**
Fork repositori ini, lalu aktifkan GitHub Pages di Settings.

### Langkah 2 — Aktifkan GitHub Pages

1. Buka repositori di GitHub
2. Klik **Settings** → **Pages** (menu kiri)
3. Pada **Source**, pilih **Deploy from a branch**
4. Branch: `main` (atau `master`), folder: `/ (root)`
5. Klik **Save**
6. Tunggu 1–2 menit, lalu akses URL: `https://<username>.github.io/<repo-name>/`

---

## 💾 Cara Kerja Database

### Mode Offline (Default — Tanpa Konfigurasi)

Data tersimpan otomatis di **localStorage** browser. Tidak perlu server, tidak perlu internet setelah halaman dimuat.

- ✅ Langsung jalan tanpa konfigurasi apapun
- ✅ Data tetap ada saat halaman ditutup dan dibuka kembali
- ⚠️ Data hanya ada di browser tersebut — tidak otomatis tersebar ke perangkat lain

**Transfer data antar perangkat (offline):**
1. Di perangkat A: **Pengaturan Akses → Ekspor Database (.xlsx)**
2. Kirim file ke perangkat B (WhatsApp, email, USB, dll.)
3. Di perangkat B: **Pengaturan Akses → Impor Database (.xlsx)**

### Mode Online (Opsional)

#### Opsi A — Firebase Realtime Database (Real-time, Direkomendasikan)

Data tersinkron instan ke semua pengguna yang membuka aplikasi.

1. Buka [console.firebase.google.com](https://console.firebase.google.com)
2. Buat proyek baru → **Build → Realtime Database → Create Database** (pilih "Test mode")
3. **Project Settings → General → Your apps →** klik ikon web `</>` → daftarkan aplikasi
4. Salin `firebaseConfig` yang muncul
5. Buka `index.html`, cari `const FIREBASE_CONFIG = {` dan isi nilainya:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "namaproyek.firebaseapp.com",
  databaseURL: "https://namaproyek-default-rtdb.firebaseio.com",
  projectId: "namaproyek",
  storageBucket: "namaproyek.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc"
};
```

6. Upload ulang `index.html` ke GitHub → data langsung tersinkron online

#### Opsi B — Google Drive via Apps Script (Polling ±8 detik)

Lihat komentar di dalam `index.html` dekat `GDRIVE_CONFIG` untuk instruksi lengkap.

---

## 📋 Format Database Excel

File ekspor/impor berisi **4 sheet**:

| Sheet | Kolom | Keterangan |
|-------|-------|------------|
| `Pemasukan` | `id, date, category, studentId, amount` | Data pemasukan |
| `Pengeluaran` | `id, date, category, studentId, amount, note` | Data pengeluaran |
| `Daftar Siswa` | `id, name` | Daftar nama siswa |
| `Rekap Saldo` | (baca saja) | Ringkasan — tidak dibaca saat impor |

> **Penting:** Jangan ubah nama sheet atau nama kolom baris pertama saat mengedit manual. Kolom `id` harus unik per baris.

---

## 🔧 Kustomisasi

- **Nama kelas / sekolah:** Edit teks di `index.html` bagian `<h1>` pada `.brand`
- **Kategori kas:** Edit array `CATEGORIES` di `index.html`
- **Kata sandi admin default:** Edit `DEFAULT_ADMIN_PASSCODE` di `index.html` (atau ubah via UI saat aplikasi berjalan)

---

## 📦 Struktur File

```
buku-kas-kelas/
├── index.html          ← Seluruh aplikasi (satu file)
├── README.md           ← Panduan ini
└── _config.yml         ← Konfigurasi GitHub Pages
```

---

## ❓ FAQ

**Q: Apakah data hilang jika browser di-clear?**  
A: Ya, jika "Clear site data" atau "Hapus cookie & data situs" dilakukan. Selalu ekspor backup secara rutin.

**Q: Bisakah dipakai oleh banyak orang sekaligus?**  
A: Dengan localStorage, tidak (data hanya lokal). Dengan Firebase, ya — real-time multi-pengguna.

**Q: Apakah bisa dipakai offline sepenuhnya?**  
A: Ya. Setelah halaman dimuat pertama kali, seluruh aplikasi bisa dipakai tanpa internet (localStorage mode).

**Q: Apakah aman data yang disimpan?**  
A: Data disimpan di browser lokal (tidak terenkripsi). Untuk data sensitif, gunakan Firebase dengan aturan keamanan yang diatur.
