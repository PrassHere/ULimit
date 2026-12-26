# ULimit

**Take Control of Your Screen Time.**

ULimit adalah aplikasi Android native yang membantu pengguna memahami, mengatur, dan mengendalikan penggunaan aplikasi di smartphone. Fokus utamanya bukan membatasi pengguna secara paksa, melainkan memberikan kendali kepada pengguna untuk menentukan sendiri berapa lama mereka ingin menggunakan suatu aplikasi.

## 1. Project Overview

| Informasi | Detail |
|---|---|
| Nama aplikasi | FocusTime |
| Platform | Android |
| Bahasa pemrograman | Kotlin |
| IDE | Android Studio |
| UI Framework | Jetpack Compose |
| Minimum SDK | Android 8.0 (API 26) |
| Arsitektur | MVVM + Repository Pattern |
| Database | Room Database |
| Tujuan | Personal Portfolio Project |
| Status | In Development |

### Konsep utama

ULimit menggabungkan tiga konsep:

1. **Screen Time Tracker** — memantau durasi penggunaan aplikasi.
2. **App Usage Control** — membantu pengguna menentukan batas waktu penggunaan aplikasi.
3. **Planned Usage Session** — memungkinkan pengguna menentukan durasi yang ingin mereka habiskan setiap kali membuka aplikasi tertentu.

Prinsip utama ULimit adalah:

> Pengguna harus memiliki kendali atas waktu yang mereka habiskan di smartphone, bukan aplikasi yang menentukan semuanya untuk mereka.

---

## 2. Problem Statement

Smartphone menyediakan berbagai aplikasi yang dapat digunakan untuk komunikasi, hiburan, pekerjaan, dan pembelajaran. Namun, pengguna sering kali tidak menyadari berapa lama waktu yang telah mereka habiskan pada aplikasi tertentu.

Beberapa permasalahan yang ingin diselesaikan ULimit:

- Pengguna sering membuka aplikasi tanpa tujuan yang jelas.
- Pengguna kesulitan memperkirakan durasi penggunaan aplikasi.
- Pengguna sering menggunakan aplikasi lebih lama daripada yang direncanakan.
- Pengguna tidak mendapatkan pengingat yang sesuai dengan tujuan penggunaan mereka.
- Pengguna membutuhkan sistem pengelolaan waktu yang fleksibel dan dapat dikendalikan sendiri.

ULimit dirancang untuk membantu pengguna membangun kebiasaan penggunaan smartphone yang lebih sadar dan terencana.

---

## 3. Product Goals

Tujuan pengembangan ULimit:

1. Menampilkan statistik penggunaan aplikasi.
2. Memungkinkan pengguna memilih aplikasi yang ingin dipantau.
3. Memungkinkan pengguna menentukan durasi penggunaan untuk setiap aplikasi.
4. Menampilkan konfirmasi durasi setiap kali pengguna membuka aplikasi yang dipilih.
5. Menghitung durasi penggunaan aktual selama aplikasi berada di foreground.
6. Memberikan peringatan ketika waktu penggunaan mendekati batas.
7. Memberikan kebebasan kepada pengguna untuk mengakhiri atau memperpanjang sesi.

### Prinsip desain

- User-controlled: keputusan tetap berada di tangan pengguna.
- Transparent: pengguna mengetahui apa yang dipantau dan mengapa.
- Flexible: durasi dapat disesuaikan kapan saja.
- Non-punitive: tidak menghukum atau mempermalukan pengguna.
- Privacy-conscious: data penggunaan disimpan secara lokal selama belum ada kebutuhan sinkronisasi.

---

## 4. Core Features

### 4.1 Dashboard

Dashboard menjadi halaman utama yang menampilkan ringkasan aktivitas penggunaan smartphone.

Informasi yang ditampilkan:

- Total screen time hari ini.
- Aplikasi yang paling sering digunakan.
- Total durasi penggunaan aplikasi terpilih.
- Ringkasan sesi penggunaan.
- Status target penggunaan harian.

### 4.2 App Usage Tracker

Fitur untuk menampilkan durasi penggunaan setiap aplikasi.

Kemampuan:

- Menampilkan daftar aplikasi yang terpasang.
- Mengambil nama dan ikon aplikasi.
- Menghitung durasi penggunaan aplikasi.
- Menampilkan statistik harian.
- Menampilkan aplikasi dengan penggunaan tertinggi.

Teknologi utama: `UsageStatsManager`.

### 4.3 App Selection

Pengguna dapat memilih aplikasi yang ingin dikontrol.

Contoh aplikasi:

- Instagram
- TikTok
- YouTube
- Facebook
- Chrome
- Mobile Legends

Pengguna dapat menambahkan atau menghapus aplikasi dari daftar kontrol kapan saja.

Aplikasi sistem atau aplikasi yang tidak relevan sebaiknya dapat dikecualikan dari daftar.

### 4.4 Planned Usage Session (Fitur Utama)

Fitur ini merupakan pembeda utama ULimit.

Setiap kali pengguna membuka aplikasi yang sudah dipilih, ULimit akan berusaha menampilkan konfirmasi durasi penggunaan.

Contoh alur:

1. Pengguna membuka TikTok.
2. ULimit mendeteksi bahwa TikTok menjadi aplikasi foreground.
3. ULimit menampilkan konfirmasi durasi.
4. Pengguna memilih waktu penggunaan.
5. Pengguna mengonfirmasi sesi.
6. Pengguna menggunakan TikTok.
7. ULimit menghitung waktu penggunaan aktif.
8. ULimit memberikan peringatan sesuai durasi yang dipilih.

Contoh tampilan konfirmasi:

**Berapa lama kamu ingin menggunakan TikTok?**

Pilihan cepat:
- 5 menit
- 15 menit
- 30 menit
- 60 menit
- Durasi khusus

Tombol:
- Mulai Sesi
- Batal

Ketentuan:

- Konfirmasi ditampilkan ketika aplikasi target dibuka dan belum memiliki sesi aktif.
- Pengguna dapat memilih durasi berbeda setiap kali membuka aplikasi.
- Durasi sesi tidak harus sama dengan batas harian.
- Jika pengguna meninggalkan aplikasi, waktu sesi dijeda.
- Jika pengguna kembali ke aplikasi dengan sesi yang masih aktif, penghitungan dilanjutkan.
- Jika sesi berakhir, pengguna mendapat pemberitahuan.
- Pengguna dapat mengakhiri sesi lebih awal.

**Catatan:** ULimit perlu membedakan waktu sesi dengan waktu penggunaan aktual. Jika pengguna memilih 30 menit tetapi hanya menggunakan aplikasi selama 10 menit, statistik penggunaan aktual tetap mencatat 10 menit.

### 4.5 Usage Reminder

ULimit memberikan pengingat berdasarkan durasi sesi yang dipilih.

Contoh:

| Kondisi | Tindakan |
|---|---|
| 75% durasi terpakai | Peringatan pertama |
| 90% durasi terpakai | Peringatan kedua |
| 100% durasi terpakai | Pemberitahuan waktu habis |

Contoh:
Jika pengguna memilih sesi 20 menit:

- Menit ke-15: pengingat pertama.
- Menit ke-18: pengingat kedua.
- Menit ke-20: pemberitahuan sesi berakhir.

Pengguna dapat mengatur preferensi pengingat.

### 4.6 Daily Usage Limit

Selain sesi penggunaan, pengguna dapat menetapkan batas penggunaan harian untuk setiap aplikasi.

Contoh:

| Aplikasi | Batas Harian |
|---|---:|
| TikTok | 60 menit |
| Instagram | 45 menit |
| YouTube | 90 menit |
| Mobile Legends | 120 menit |

Batas harian berbeda dengan durasi sesi:

- **Durasi sesi:** waktu yang direncanakan untuk satu kali penggunaan.
- **Batas harian:** akumulasi waktu penggunaan aplikasi dalam satu hari.

Keduanya dapat digunakan secara bersamaan.

### 4.7 Usage Statistics

Menampilkan riwayat dan statistik penggunaan.

Informasi:

- Total penggunaan harian.
- Total penggunaan mingguan.
- Rata-rata penggunaan aplikasi.
- Durasi setiap sesi.
- Durasi yang direncanakan dibandingkan durasi aktual.
- Jumlah sesi yang selesai sesuai rencana.

### 4.8 Focus Mode

Mode fokus yang membantu pengguna mengurangi gangguan selama periode tertentu.

Fitur yang direncanakan:

- Menentukan durasi fokus.
- Menampilkan penghitung waktu.
- Menampilkan ringkasan sesi fokus.
- Memberikan notifikasi ketika sesi selesai.

---

## 5. Functional Requirements

| ID | Functional Requirement |
|---|---|
| FR-01 | Aplikasi dapat menampilkan total penggunaan smartphone. |
| FR-02 | Aplikasi dapat menampilkan daftar aplikasi yang terpasang. |
| FR-03 | Pengguna dapat memilih aplikasi yang ingin dipantau. |
| FR-04 | Aplikasi dapat mengambil statistik penggunaan aplikasi. |
| FR-05 | Pengguna dapat menentukan batas penggunaan harian. |
| FR-06 | Pengguna dapat mengubah dan menghapus batas penggunaan. |
| FR-07 | Aplikasi dapat memberikan notifikasi penggunaan. |
| FR-08 | Aplikasi dapat menampilkan statistik harian dan mingguan. |
| FR-09 | Pengguna dapat mengaktifkan atau menonaktifkan pemantauan aplikasi. |
| FR-10 | Aplikasi dapat mendeteksi aplikasi target yang sedang berada di foreground. |
| FR-11 | Aplikasi dapat menampilkan konfirmasi durasi ketika aplikasi target dibuka. |
| FR-12 | Pengguna dapat memilih durasi sesi penggunaan. |
| FR-13 | Pengguna dapat menentukan durasi khusus. |
| FR-14 | Aplikasi dapat menghitung waktu penggunaan aktual selama sesi. |
| FR-15 | Aplikasi dapat menjeda penghitungan ketika pengguna meninggalkan aplikasi target. |
| FR-16 | Aplikasi dapat melanjutkan sesi ketika pengguna kembali ke aplikasi target. |
| FR-17 | Aplikasi dapat memberikan peringatan berdasarkan persentase durasi sesi. |
| FR-18 | Pengguna dapat mengakhiri sesi sebelum waktunya. |
| FR-19 | Pengguna dapat memperpanjang durasi sesi. |
| FR-20 | Aplikasi dapat menyimpan riwayat sesi penggunaan. |
| FR-21 | Aplikasi dapat membandingkan durasi yang direncanakan dengan durasi aktual. |

---

## 6. Non-Functional Requirements

1. **Performance:** aplikasi harus tetap responsif ketika mengambil statistik penggunaan.
2. **Usability:** antarmuka harus sederhana dan mudah dipahami.
3. **Privacy:** data penggunaan tidak dikirim ke server tanpa kebutuhan dan persetujuan pengguna.
4. **Reliability:** penghitungan sesi harus menangani perpindahan aplikasi dan perubahan kondisi perangkat.
5. **Maintainability:** kode harus memiliki pemisahan tanggung jawab yang jelas.
6. **Compatibility:** aplikasi harus diuji pada beberapa versi Android yang didukung.
7. **Battery Efficiency:** pemantauan harus dirancang agar tidak menghabiskan baterai secara berlebihan.

---

## 7. Technology Stack

| Teknologi | Kegunaan |
|---|---|
| Kotlin | Bahasa pemrograman utama |
| Android Studio | IDE pengembangan |
| Jetpack Compose | Pembuatan UI |
| Material 3 | Komponen desain |
| MVVM | Arsitektur aplikasi |
| Repository Pattern | Abstraksi sumber data |
| Room Database | Penyimpanan lokal |
| DataStore | Penyimpanan preferensi |
| Coroutines | Operasi asynchronous |
| Flow | Pengamatan perubahan data |
| UsageStatsManager | Statistik penggunaan aplikasi |
| PackageManager | Informasi aplikasi terpasang |
| NotificationManager | Notifikasi |
| WorkManager | Pekerjaan terjadwal yang tidak harus real-time |
| AccessibilityService | Eksplorasi deteksi perpindahan aplikasi |
| Git & GitHub | Version control |
| Figma | Perancangan UI/UX |

---

## 8. Android Permissions & Technical Considerations

ULimit membutuhkan akses tertentu agar dapat menjalankan fungsinya.

### 8.1 Usage Access

Digunakan untuk membaca statistik penggunaan aplikasi.

API:
- `UsageStatsManager`
- `UsageEvents`

Pengguna harus mengaktifkan Usage Access melalui pengaturan khusus Android.

### 8.2 Package Visibility

Digunakan untuk memperoleh informasi aplikasi yang terpasang.

API:
- `PackageManager`

Pengambilan daftar aplikasi harus mengikuti aturan package visibility Android.

### 8.3 Notification Permission

Digunakan untuk menampilkan pengingat penggunaan.

Pada versi Android tertentu, pengguna harus memberikan izin notifikasi secara eksplisit.

### 8.4 Accessibility Service

Fitur Planned Usage Session membutuhkan mekanisme untuk mendeteksi ketika pengguna berpindah ke aplikasi target.

`AccessibilityService` dapat dieksplorasi untuk mendeteksi perubahan jendela atau aplikasi foreground.

Namun, perlu diperhatikan:

- Layanan harus diaktifkan secara manual oleh pengguna.
- Tujuan dan data yang diakses harus dijelaskan secara transparan.
- Pengguna harus dapat menonaktifkannya.
- Penggunaannya harus sesuai dengan kebijakan Google Play dan Android.
- Jangan menggunakannya untuk mengambil data pribadi dari aplikasi lain.
- AccessibilityService bukan API umum untuk memaksa menutup aplikasi lain.

### 8.5 Overlay Permission

Jika konfirmasi durasi ingin muncul di atas aplikasi lain, salah satu pendekatan yang dapat diteliti adalah `SYSTEM_ALERT_WINDOW`.

Hal yang perlu diperhatikan:

- Izin overlay harus dijelaskan kepada pengguna.
- Pengguna harus memberikan izin melalui pengaturan Android.
- Tampilan harus sederhana dan tidak menyesatkan.
- Implementasi harus mengikuti batasan keamanan Android.

**Catatan implementasi:** `UsageStatsManager` tidak memberikan notifikasi real-time setiap kali aplikasi lain dibuka. WorkManager juga bukan solusi untuk pemantauan foreground secara presisi. Karena itu, mekanisme deteksi aplikasi, tampilan konfirmasi, dan penghitungan sesi harus diuji sebagai bagian teknis tersendiri.

Jika pendekatan overlay atau AccessibilityService tidak sesuai dengan kebijakan distribusi, ULimit harus menyediakan alternatif berupa notifikasi atau alur konfirmasi melalui aplikasi ULimit sendiri.

---

## 9. Application Architecture

ULimit menggunakan pendekatan MVVM dengan Repository Pattern.

### Presentation Layer

Bertanggung jawab atas tampilan dan interaksi pengguna.

Contoh:
- DashboardScreen
- AppUsageScreen
- AppSelectionScreen
- AppLimitScreen
- SessionConfirmationScreen
- StatisticsScreen
- FocusModeScreen

Komponen:
- Composable
- ViewModel
- UI State

### Domain Layer

Berisi aturan bisnis aplikasi.

Contoh:
- CalculateUsageDuration
- StartUsageSession
- PauseUsageSession
- ResumeUsageSession
- EndUsageSession
- CheckDailyLimit

### Data Layer

Bertanggung jawab atas penyimpanan dan pengambilan data.

Contoh:
- Room Database
- DAO
- Repository
- DataStore
- Android Usage Data Source

### Proposed Folder Structure

```text
com.ULimit
│
├── data
│   ├── local
│   │   ├── database
│   │   ├── dao
│   │   └── entity
│   │
│   ├── repository
│   └── usage
│
├── domain
│   ├── model
│   └── usecase
│
├── presentation
│   ├── dashboard
│   ├── appusage
│   ├── appselection
│   ├── applimit
│   ├── session
│   ├── statistics
│   └── focusmode
│
├── service
│   ├── usage
│   ├── accessibility
│   └── notification
│
├── navigation
│
└── MainActivity.kt
```

Struktur tersebut merupakan rancangan awal. Folder dapat disesuaikan ketika kebutuhan aplikasi semakin berkembang.

---

## 10. Database Design

ULimit menggunakan Room Database untuk menyimpan konfigurasi dan riwayat penggunaan secara lokal.

### 10.1 AppLimit

Menyimpan pengaturan batas penggunaan harian.

| Field | Tipe | Keterangan |
|---|---|---|
| id | Long | Primary Key |
| packageName | String | Package aplikasi |
| appName | String | Nama aplikasi |
| dailyLimitMinutes | Int | Batas harian |
| isEnabled | Boolean | Status pengaturan |

### 10.2 UsageSession

Menyimpan riwayat sesi penggunaan.

| Field | Tipe | Keterangan |
|---|---|---|
| id | Long | Primary Key |
| packageName | String | Package aplikasi |
| appName | String | Nama aplikasi |
| plannedDurationMinutes | Int | Durasi yang direncanakan |
| actualDurationSeconds | Long | Durasi aktual |
| startTime | Long | Waktu mulai |
| endTime | Long? | Waktu selesai |
| status | String | Status sesi |

Contoh status:
- ACTIVE
- PAUSED
- COMPLETED
- CANCELLED
- EXPIRED

### 10.3 AppSelection

Menyimpan aplikasi yang dipilih pengguna untuk dipantau.

| Field | Tipe | Keterangan |
|---|---|---|
| id | Long | Primary Key |
| packageName | String | Package aplikasi |
| appName | String | Nama aplikasi |
| isSelected | Boolean | Status pilihan |

### 10.4 UserPreferences

Menyimpan preferensi pengguna.

Contoh:
- Pengaturan notifikasi.
- Preferensi durasi default.
- Persentase pengingat.
- Preferensi tampilan.

Catatan: `packageName` harus menjadi identitas aplikasi yang stabil. Nama aplikasi tidak cukup untuk mengidentifikasi aplikasi karena dapat berubah atau memiliki nama yang sama.

---

## 11. User Interface Plan

### 11.1 Dashboard

Menampilkan:
- Total screen time.
- Aplikasi paling sering digunakan.
- Ringkasan sesi hari ini.
- Tombol menuju statistik.

### 11.2 App Usage

Menampilkan:
- Daftar aplikasi.
- Ikon dan nama aplikasi.
- Durasi penggunaan.
- Persentase penggunaan.

### 11.3 App Selection

Menampilkan daftar aplikasi terpasang dengan pilihan untuk menambahkan atau menghapus aplikasi dari pemantauan.

### 11.4 App Limits

Menampilkan:
- Aplikasi terpilih.
- Batas penggunaan harian.
- Status batas.
- Tombol edit dan hapus.

### 11.5 Session Confirmation

Contoh rancangan interaksi:

```text
+--------------------------------+
|         ULimit              |
|                                |
|  Kamu membuka TikTok           |
|                                |
|  Mau menggunakan aplikasi      |
|  ini selama berapa lama?       |
|                                |
|  [ 5 menit ] [ 15 menit ]      |
|                                |
|  [ 30 menit ] [ 60 menit ]     |
|                                |
|  [ Durasi khusus ]             |
|                                |
|  [ Mulai Sesi ]                |
|  [ Batal ]                     |
+--------------------------------+
```

Tampilan tersebut merupakan gambaran konsep, bukan desain final.

### 11.6 Active Session

Menampilkan:
- Nama aplikasi.
- Durasi yang direncanakan.
- Waktu yang sudah digunakan.
- Sisa waktu.
- Status sesi.

### 11.7 Statistics

Menampilkan grafik penggunaan harian dan mingguan, serta perbandingan durasi yang direncanakan dan aktual.

---

## 12. Development Roadmap

Pengembangan dilakukan secara bertahap agar setiap bagian dapat dipahami dan diuji.

### Sprint 0 — Environment Setup
- [ ] Install Android Studio.
- [ ] Install Git.
- [ ] Buat project Android.
- [ ] Hubungkan perangkat Android.
- [ ] Jalankan aplikasi pertama.

### Sprint 1 — Kotlin Fundamentals
- [ ] Variabel dan tipe data.
- [ ] Function.
- [ ] Class dan Object.
- [ ] Inheritance dan Interface.
- [ ] Null Safety.
- [ ] Collection.
- [ ] Coroutine dasar.

### Sprint 2 — Jetpack Compose
- [ ] Memahami Composable.
- [ ] Membuat layout.
- [ ] Menggunakan state.
- [ ] Membuat komponen reusable.
- [ ] Menggunakan Material 3.
- [ ] Membuat dashboard awal.

### Sprint 3 — Navigation & MVVM
- [ ] Membuat navigasi.
- [ ] Memahami ViewModel.
- [ ] Memahami Repository Pattern.
- [ ] Memisahkan UI dan business logic.
- [ ] Membuat UI State.

### Sprint 4 — Android System API
- [ ] Memahami PackageManager.
- [ ] Memahami Package Visibility.
- [ ] Meminta Usage Access.
- [ ] Mengambil Usage Statistics.
- [ ] Menampilkan daftar aplikasi.
- [ ] Menguji data penggunaan pada perangkat fisik.

### Sprint 5 — Database
- [ ] Memahami Room.
- [ ] Membuat Entity.
- [ ] Membuat DAO.
- [ ] Membuat Database.
- [ ] Membuat Repository.
- [ ] Menyimpan pilihan aplikasi.
- [ ] Menyimpan konfigurasi batas penggunaan.

### Sprint 6 — Planned Usage Session
- [ ] Merancang model UsageSession.
- [ ] Membuat pilihan durasi sesi.
- [ ] Membuat fungsi mulai sesi.
- [ ] Membuat fungsi jeda sesi.
- [ ] Membuat fungsi melanjutkan sesi.
- [ ] Menghitung durasi aktual.
- [ ] Menyimpan riwayat sesi.
- [ ] Membuat mekanisme deteksi aplikasi target.
- [ ] Menguji pendekatan konfirmasi saat aplikasi dibuka.

### Sprint 7 — Reminder & Daily Limit
- [ ] Membuat Notification Channel.
- [ ] Meminta izin notifikasi.
- [ ] Membuat pengingat 75%.
- [ ] Membuat pengingat 90%.
- [ ] Membuat pengingat 100%.
- [ ] Membuat batas penggunaan harian.
- [ ] Membuat mekanisme reset harian.
- [ ] Menguji perilaku ketika aplikasi ditutup atau perangkat restart.

### Sprint 8 — Statistics & Focus Mode
- [ ] Membuat statistik harian.
- [ ] Membuat statistik mingguan.
- [ ] Membuat perbandingan durasi rencana dan aktual.
- [ ] Membuat Focus Mode.
- [ ] Memperbaiki UI/UX.

### Sprint 9 — Testing & Portfolio
- [ ] Pengujian fungsional.
- [ ] Pengujian izin Android.
- [ ] Pengujian konsumsi baterai.
- [ ] Memperbaiki bug.
- [ ] Membuat dokumentasi.
- [ ] Membuat screenshot.
- [ ] Membuat README final.
- [ ] Mengunggah project ke GitHub.

---

## 13. MVP (Minimum Viable Product)

Versi pertama ULimit tidak perlu langsung memiliki seluruh fitur.

Prioritas MVP:

1. Menampilkan daftar aplikasi terpasang.
2. Pengguna dapat memilih aplikasi.
3. Meminta Usage Access.
4. Menampilkan durasi penggunaan aplikasi.
5. Pengguna dapat memilih durasi sesi.
6. Menghitung durasi aktual sesi.
7. Memberikan notifikasi ketika waktu hampir habis.
8. Menyimpan riwayat sesi.

Fitur konfirmasi otomatis saat aplikasi target dibuka menjadi bagian pengembangan lanjutan setelah mekanisme pemantauan aplikasi berhasil diuji.

---

## 14. Testing Strategy

Pengujian dilakukan langsung pada perangkat Android fisik.

Skenario pengujian:

| No. | Skenario | Hasil yang Diharapkan |
|---|---|---|
| 1 | Pengguna memilih TikTok | TikTok masuk daftar pemantauan |
| 2 | Pengguna mengatur durasi 15 menit | Konfigurasi tersimpan |
| 3 | Pengguna membuka TikTok | Mekanisme konfirmasi sesi berjalan |
| 4 | Pengguna memilih 15 menit | Sesi dimulai |
| 5 | Pengguna berpindah ke aplikasi lain | Waktu sesi dijeda |
| 6 | Pengguna kembali ke TikTok | Sesi dilanjutkan |
| 7 | Durasi mendekati batas | Notifikasi muncul |
| 8 | Durasi habis | Pemberitahuan sesi berakhir |
| 9 | Pengguna menambah waktu | Durasi sesi diperbarui |
| 10 | Pengguna membuka kembali aplikasi | Sesi baru dapat dibuat sesuai status sesi sebelumnya |

Pengujian perlu memperhatikan pembatasan background execution, penghematan baterai, dan perbedaan perilaku antarversi Android.

---

## 15. Portfolio Goals

ULimit diharapkan menjadi proyek portofolio yang menunjukkan pemahaman tentang:

- Kotlin dan Object-Oriented Programming.
- Android Native Development.
- Jetpack Compose.
- MVVM Architecture.
- Repository Pattern.
- Local Database dengan Room.
- Android System APIs.
- Runtime Permissions.
- Background Processing.
- Notification System.
- Pengujian aplikasi Android.
- Git dan GitHub.

Hasil akhir yang diharapkan adalah aplikasi Android yang dapat dijalankan pada perangkat fisik, memiliki dokumentasi yang baik, serta menunjukkan proses pengembangan yang terstruktur.

---

## 16. AI Development Mentor Instructions

Gunakan informasi README ini sebagai konteks utama ketika membantu mengembangkan ULimit.

Peran AI adalah menjadi mentor Android Developer senior yang membimbing proses pengembangan dari dasar sampai aplikasi selesai.

Aturan pendampingan:

1. Jangan langsung memberikan seluruh kode aplikasi.
2. Jelaskan tujuan setiap tahap sebelum memberikan implementasi.
3. Berikan kode secara bertahap dan sesuai struktur project.
4. Jelaskan fungsi setiap class, function, dan komponen penting.
5. Gunakan praktik pengembangan Android yang baik.
6. Jangan menempatkan seluruh business logic di Activity atau Composable.
7. Gunakan MVVM dan Repository Pattern secara konsisten.
8. Jelaskan alasan pemilihan teknologi.
9. Berikan arahan debugging ketika terjadi error.
10. Prioritaskan pemahaman pengguna daripada sekadar menyelesaikan kode.
11. Jangan menganggap fitur Android tertentu bisa berjalan tanpa izin atau batasan sistem.
12. Untuk fitur yang berhubungan dengan AccessibilityService, overlay, dan pemantauan aplikasi lain, jelaskan batasan teknis, keamanan, privasi, dan kebijakan distribusi Android.

Setiap sesi pengembangan sebaiknya memiliki:

- Tujuan pembelajaran.
- Penjelasan konsep.
- Langkah implementasi.
- Kode yang diperlukan.
- Penjelasan kode.
- Cara menjalankan dan menguji.
- Indikator bahwa tahap berhasil.
- Tugas kecil untuk memastikan pemahaman.

---

## 17. Current Project Status

Perbarui checklist ini seiring perkembangan project.

- [ ] Project Android berhasil dibuat.
- [ ] Aplikasi berhasil dijalankan di perangkat fisik.
- [ ] Struktur folder awal dibuat.
- [ ] Dashboard awal selesai.
- [ ] Navigasi selesai.
- [ ] Daftar aplikasi terpasang berhasil ditampilkan.
- [ ] Usage Access berhasil diterapkan.
- [ ] Statistik penggunaan berhasil ditampilkan.
- [ ] App Selection selesai.
- [ ] Room Database selesai.
- [ ] Planned Usage Session selesai.
- [ ] Deteksi aplikasi target berhasil diuji.
- [ ] Reminder selesai.
- [ ] Daily Usage Limit selesai.
- [ ] Statistics selesai.
- [ ] Pengujian akhir selesai.
- [ ] Dokumentasi GitHub selesai.

**Status saat ini:** Perencanaan konsep dan kebutuhan fitur. Implementasi dilakukan secara bertahap.

---

## 18. Long-Term Vision

ULimit tidak hanya menjadi aplikasi pembatas waktu, tetapi menjadi asisten produktivitas pribadi yang membantu pengguna memahami kebiasaan digitalnya.

Pengguna tidak harus berhenti menggunakan aplikasi hiburan. Mereka hanya perlu lebih sadar tentang tujuan dan waktu yang mereka habiskan.

**ULimit — Your Time, Your Decision.**