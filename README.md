# GymBuddy - Personal Workout App 

**GymBuddy** adalah aplikasi Android berbasis Kotlin yang dirancang untuk membantu pengguna mengelola rutinitas latihan harian, mencatat riwayat olahraga, menghitung kebutuhan kalori harian, serta menjadwalkan program kebugaran secara personal.

---

## 🚀 Fitur Utama

- **Otentikasi & Manajemen Pengguna**: Fitur Login dan Register untuk pengguna umum serta antarmuka khusus manajemen member untuk Admin.
- **Home & Dashboard**: Menampilkan ringkasan aktivitas harian, rekomendasi latihan populer (*Popular Workouts*), serta artikel berita/tips kesehatan terbaru.
- **Penjadwalan Latihan (Schedule)**: Fitur untuk membuat, melihat, dan mengatur jadwal latihan harian/mingguan.
- **Pencatatan Latihan (Workout Logging)**: Pencatatan riwayat latihan beserta statistik perkembangan aktivitas fisik.
- **Kalkulator Kalori (Calorie Calculator)**: Alat bantu untuk menghitung estimasi kebutuhan kalori harian berdasarkan data fisik pengguna.
- **Profil Pengguna**: Pengaturan akun dan ringkasan pencapaian personal.

---

## 🛠️ Teknologi & Stack Komponen

- **Bahasa Pemrograman**: Kotlin
- **Arsitektur**: MVVM (Model-View-ViewModel)
- **Komponen Android Jetpack**:
  - `ViewModel` & `LiveData` / `StateFlow`
  - `ViewBinding` / Layout XML
  - `Room Database` (Penyimpanan data lokal: *User, Workout, Schedule, Category, NewsArticle*)
- **Dependency Management**: Gradle dengan Version Catalogs (`libs.versions.toml`)

---

## 📂 Struktur Proyek

```text
com.example.gymbuddy/
├── data/
│   ├── local/          # Room Entity, DAO, & GymDatabase
│   └── repository/     # Repository layer (UserRepository, WorkoutRepository, dll)
├── ui/
│   ├── admin/          # Aktivitas manajemen admin
│   ├── calori/         # Fitur kalkulator kalori
│   ├── dashboard/      # Aktivitas dashboard utama
│   ├── login/          # Autentikasi login
│   ├── main/           # Fragment utama (Home, Activity, News, Profile, dll)
│   ├── register/       # Pendaftaran akun baru
│   ├── schedule/       # Manajemen jadwal latihan
│   ├── splash/         # Splash screen
│   ├── statistics/     # Grafik & statistik aktivitas
│   ├── utils/          # Constants, Extensions, & ViewModelFactory
│   └── workout/        # Logging & daftar latihan
