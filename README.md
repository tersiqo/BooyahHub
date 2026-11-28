<div align="center">

<img src="LandingPage/favicon.svg" alt="BooyahHub Logo" width="88" height="88" />

# BooyahHub

**Platform All-in-One Komunitas Gamer, Scrim Harian & Turnamen Esports Mobile**

[![Live Landing Page](https://img.shields.io/badge/Landing_Page-Live_on_Cloudflare-F38020?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://booyahhub.pages.dev)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.11+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_&_Realtime-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Firebase](https://img.shields.io/badge/Firebase-FCM_Push-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)

<p align="center">
  <a href="https://booyahhub.pages.dev"><strong>🌐 Kunjungi Website Live</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#-fitur-utama">Fitur Utama</a>
  &nbsp;&bull;&nbsp;
  <a href="#-tech-stack">Tech Stack</a>
  &nbsp;&bull;&nbsp;
  <a href="#-struktur-proyek">Struktur Proyek</a>
  &nbsp;&bull;&nbsp;
  <a href="#-cara-menjalankan">Cara Menjalankan</a>
  &nbsp;&bull;&nbsp;
  <a href="#-tim-pengembang">Tim Pengembang</a>
</p>

</div>

---

## 📖 Tentang Proyek

**BooyahHub** adalah aplikasi mobile berbasis **Flutter** yang dirancang khusus untuk menghubungkan komunitas gamer mobile (terutama skena kompetitif Free Fire) dengan penyelenggara scrim dan turnamen.

Aplikasi ini mendigitalisasi seluruh alur turnamen — mulai dari pencarian jadwal scrim, pemesanan slot & verifikasi pembayaran, pemantauan klasemen (*leaderboard*) secara *real-time*, hingga manajemen klaim & pencairan hadiah juara dalam satu ekosistem terintegrasi.

> 🌐 **Landing Page Showcase:** [https://booyahhub.pages.dev](https://booyahhub.pages.dev) *(Di-deploy di Cloudflare Pages)*

---

## ✨ Fitur Utama

BooyahHub dibangun dengan arsitektur **Multi-Role Access Control** yang memisahkan hak akses dan alur kerja menjadi 3 peran utama:

### 🎮 1. User / Tim Esports
- **Eksplorasi & Filter Scrim:** Cari jadwal scrim berdasarkan mode permainan (*Solo, Duo, Squad*), status slot, dan urutan (*Terpopuler, Terkini, Terlama*).
- **Booking Slot & Upload Bukti Bayar:** Pendaftaran tim cepat disertai unggah bukti transfer langsung dari galeri perangkat.
- **Leaderboard & Riwayat Pertandingan:** Pantau peringkat tim, perolehan poin, dan riwayat match secara transparan.
- **Klaim Hadiah Juara:** Ajukan pencairan hadiah bagi tim pemenang lengkap dengan pelacakan status pembayaran dan bukti transfer dari admin.
- **Notifikasi Real-Time:** Pembaruan status verifikasi, jadwal match, dan hadiah melalui *Firebase Cloud Messaging (FCM)* serta *in-app notification*.

### 🛡️ 2. Admin / Penyelenggara Turnamen
- **Manajemen Scrim & Poster:** Buat event scrim baru, atur jumlah slot, *prize pool*, jadwal, dan unggah poster turnamen.
- **Verifikasi Peserta & Pembayaran:** Validasi bukti transfer pendaftar secara cepat dengan sistem persetujuan/penolakan.
- **Kelola Klasemen & Pencairan Hadiah:** Input hasil pertandingan dan unggah bukti transfer pencairan hadiah ke tim pemenang.
- **Manajemen Tagihan & Akun Premium:** Sistem pembayaran tagihan penyelenggara dan paket berlangganan premium.

### 👑 3. Owner / Super Admin Platform
- **Dashboard Keuangan Platform:** Pantau arus kas, rekap transaksi, tagihan admin, dan pendapatan platform (`keuangan_service`).
- **Verifikasi Admin Baru:** Tinjau pengajuan pendaftaran penyelenggara resmi beserta verifikasi dokumen & logo.
- **Manajemen Banner Promosi:** Kelola slider banner utama yang tampil di beranda aplikasi pengguna.

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
| :--- | :--- |
| **Mobile Framework** | Flutter & Dart (`^3.11.0`) |
| **Navigasi & Routing** | `go_router` (`^14.2.1`) |
| **Backend & Database** | Supabase (`supabase_flutter`), PostgreSQL, Realtime Publications |
| **Serverless Functions** | Supabase Edge Functions (`send-push-notification`) |
| **Push Notification** | Firebase Core & Firebase Cloud Messaging (`firebase_messaging`) |
| **UI & Utilitas** | Material 3 Dark Gold Theme, `google_fonts`, `image_picker`, `intl`, `shared_preferences` |
| **Landing Page & Hosting** | HTML5, CSS3, Vanilla JS — Deployed on **Cloudflare Pages** |

---

## 📂 Struktur Proyek

```text
BooyahHub/
├── booyahhub/                        # Aplikasi Mobile Flutter
│   ├── lib/
│   │   ├── config/                   # Tema Dark-Gold, warna, konstanta, sesi & Supabase client
│   │   ├── data/models/services/     # Service layer (Auth, User, Admin, Owner, Keuangan, FCM, Notif)
│   │   ├── presentation/             # UI Layer berdasarkan role
│   │   │   ├── auth/                 # Splash screen, login, registrasi multi-role
│   │   │   ├── user/                 # Beranda, detail scrim, leaderboard, profil, klaim hadiah
│   │   │   ├── admin/                # Dashboard admin, kelola scrim, tagihan & pembayaran premium
│   │   │   └── owner/                # Dashboard owner, verifikasi admin & monitoring keuangan
│   │   ├── router/                   # Konfigurasi routing aplikasi (go_router)
│   │   └── main.dart                 # Entry point aplikasi
│   └── pubspec.yaml                  # Daftar dependensi Flutter
├── LandingPage/                      # Website Landing Page Statis (Cloudflare Pages)
│   ├── index.html                    # Halaman utama + mockup UI Flutter & modal interaktif
│   ├── style.css                     # Styling tema Dark-Gold Esports & responsif
│   ├── animations.js                 # Scroll reveal, partikel canvas, card tilt & modal logic
│   └── favicon.svg / favicon.png     # Ikon resmi Gamepad Emas BooyahHub
├── supabase/
│   └── functions/
│       └── send-push-notification/   # Edge Function untuk pengiriman FCM Push Notification
├── supabase_functions.sql            # Stored procedures & trigger database PostgreSQL
└── supabase_realtime_publication.sql # Konfigurasi publikasi Supabase Realtime
```

---

## 🚀 Cara Menjalankan

### 1. Menjalankan Landing Page (Lokal)
Landing page bersifat 100% statis (tanpa *build step*):
```bash
git clone https://github.com/tersiqo/BooyahHub.git
cd BooyahHub/LandingPage
```
Buka langsung file `index.html` di browser, atau jalankan *local server* sederhana:
```bash
python3 -m http.server 8000
# Akses di http://localhost:8000
```

### 2. Menjalankan Aplikasi Mobile (Flutter)
Pastikan **Flutter SDK** (`>= 3.11.0`) dan **Android SDK** sudah terpasang di perangkat Anda.

```bash
cd BooyahHub/booyahhub
flutter pub get
```

#### Konfigurasi Backend & Database
1. Siapkan instance **Supabase** (Cloud atau Self-Hosted PostgreSQL/Supabase).
2. Jalankan file SQL berikut di SQL Editor database Anda:
   - `supabase_functions.sql`
   - `supabase_realtime_publication.sql`
3. Perbarui kredensial URL & `anonKey` pada [`booyahhub/lib/main.dart`](booyahhub/lib/main.dart).
4. *(Opsional — untuk Push Notification)* Letakkan file `google-services.json` dari Firebase Console ke direktori `booyahhub/android/app/`.

#### Jalankan / Build APK
```bash
# Jalankan di emulator atau perangkat terhubung
flutter run

# Build APK rilis Android
flutter build apk --release
```

---

## 👥 Tim Pengembang

Proyek ini dikembangkan secara kolaboratif dalam mata kuliah **Project-Based Learning (PBL)**:

| Avatar | Nama | Peran | GitHub |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/tersiqo.png" width="44" style="border-radius:50%" /> | **Tersiqo Alfarezel** | Full-Stack Mobile Engineer | [@tersiqo](https://github.com/tersiqo) |
| <img src="https://github.com/azariaamanda.png" width="44" style="border-radius:50%" /> | **Azaria Amanda** | Project Lead & Mobile Engineer | [@azariaamanda](https://github.com/azariaamanda) |
| <img src="https://github.com/clovr1.png" width="44" style="border-radius:50%" /> | **Keenan Aryasatya** | UI/UX & Frontend Specialist | [@clovr1](https://github.com/clovr1) |
| <img src="https://github.com/RafifFarrelsyahFawwazka.png" width="44" style="border-radius:50%" /> | **Rafif Farrelsyah** | Backend & Mobile Engineer | [@RafifFarrelsyahFawwazka](https://github.com/RafifFarrelsyahFawwazka) |

---

<div align="center">
  <sub>Dibuat dengan ❤️ untuk komunitas gamer &amp; esports Indonesia &bull; <strong>BooyahHub</strong></sub>
</div>