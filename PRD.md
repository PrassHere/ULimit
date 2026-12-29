# PRD: ULimit

| Atribut | Detail |
|---|---|
| Versi | 2.1 (Draft) |
| Tanggal | 27 Desember 2026 |
| Platform | Android native (Kotlin, Jetpack Compose, Material 3), min. API 26 |
| Jenis | Personal portfolio project |

## 1. Ringkasan
ULimit membantu pengguna membatasi pemakaian aplikasi pilihannya per sesi. Saat aplikasi yang dipantau dibuka, ULimit menanyakan berapa menit akan dipakai. Saat waktu habis, ULimit memberi tahu lama pemakaian lalu mengembalikan pengguna ke layar utama (Home).

## 2. Masalah
Pengguna sering membuka aplikasi tanpa rencana durasi dan memakainya lebih lama dari yang diniatkan. Pengingat saja mudah diabaikan.

## 3. Tujuan & Metrik Keberhasilan
**Tujuan:** pengguna menetapkan durasi sebelum memakai aplikasi, dan durasi itu benar-benar ditegakkan.

| Metrik | Usulan target (diuji di perangkat sendiri) |
|---|---|
| Pop-up muncul saat aplikasi dipantau dibuka | ≥ 95% percobaan |
| Waktu dari aplikasi dibuka sampai pop-up | ≤ 1 detik |
| Selisih waktu keluar dari durasi pilihan (di luar hitung mundur) | ≤ 2 detik |
| Pengguna menyelesaikan setup awal tanpa bantuan | Ya |

## 4. Target Pengguna
Pengguna Android (misalnya pelajar dan mahasiswa) yang ingin mengurangi pemakaian berlebih pada media sosial, video, atau game.

## 5. Scope
**Masuk (MVP)**
- Setup awal (sekali).
- Pop-up pilih durasi.
- Timer sesi, pemberitahuan waktu habis, keluar otomatis.
- Satu layar utama berisi grafik pemakaian harian, riwayat minggu-minggu sebelumnya, dan detail per aplikasi.

**Tidak masuk**
- Halaman Statistik dan Penggunaan, serta bottom navigation.
- Mode Fokus.
- Batas harian dan target screen time harian.
- Pengingat 75% dan 90%.
- Perpanjangan sesi.
- Akun, server, dan sinkronisasi cloud.

## 6. User Flow

### 6.1 Pertama kali
Buka ULimit → penjelasan singkat → beri izin → pilih aplikasi dipantau → pilih durasi default → layar utama.

### 6.2 Sesi pemakaian
1. Pengguna membuka aplikasi yang dipantau.
2. Pop-up ULimit: **"Mau pakai TikTok berapa menit?"**
3. Pengguna memilih durasi lalu `Mulai`, atau `Batal` (kembali ke Home).
4. Timer berjalan selama aplikasi berada di foreground.
5. Waktu habis → pemberitahuan **"Kamu sudah memakai TikTok selama 15 menit"** dengan hitung mundur 5 detik.
6. Pengguna dikembalikan ke Home.
7. Jika aplikasi dibuka lagi, pop-up durasi muncul kembali.

### 6.3 Melihat riwayat
1. Layar utama menampilkan donut chart hari ini dan grafik batang 7 hari (Senin–Minggu).
2. Tombol `‹` `›` berpindah antar minggu.
3. Mengetuk satu batang mengganti donut chart ke hari tersebut.
4. Mengetuk segmen donut atau legendanya langsung membuka bottom sheet detail aplikasi: ikon, nama, durasi hari ini, kemarin, dan hari-hari sebelumnya (bisa berpindah minggu).

## 7. Functional Requirements

| ID | Requirement | Prioritas | Acceptance criteria |
|---|---|---|---|
| FR-01 | Setup awal | Must | Tampil hanya sampai berhasil diselesaikan. |
| FR-02 | Permintaan izin | Must | Tiap izin diberi penjelasan; jika izin wajib ditolak, pemantauan tidak aktif dan alasannya ditampilkan. |
| FR-03 | Pilih aplikasi dipantau | Must | Minimal satu aplikasi; ULimit dan aplikasi sistem penting tidak bisa dipilih. |
| FR-04 | Durasi default | Must | Terpilih otomatis di pop-up dan bisa diganti. |
| FR-05 | Deteksi aplikasi dibuka | Must | Hanya aplikasi terpilih yang memicu pop-up. |
| FR-06 | Pop-up durasi | Must | Pilihan 5, 15, 30, 60 menit, dan durasi khusus; aplikasi di belakangnya tidak bisa dipakai. |
| FR-07 | Timer sesi | Must | Dijeda saat pengguna pindah aplikasi atau layar mati; lanjut saat kembali. |
| FR-08 | Pemberitahuan waktu habis | Must | Menampilkan nama aplikasi dan lama pemakaian aktual selama 5 detik. |
| FR-09 | Keluar otomatis | Must | Setelah hitung mundur, layar kembali ke Home. |
| FR-10 | Grafik harian | Must | Donut chart durasi per aplikasi dipantau beserta totalnya; ada tampilan kosong jika belum ada data. |
| FR-11 | Ubah pengaturan | Should | Tombol pengaturan di layar utama membuka bottom sheet untuk aplikasi dipantau dan durasi default. |
| FR-12 | Status pemantauan | Should | Layar utama memberi peringatan jika ada izin yang mati. |
| FR-13 | Grafik mingguan | Must | 7 batang berisi total per hari; hari ini ditandai; hari tanpa data bernilai 0. |
| FR-14 | Navigasi minggu | Must | Bisa mundur sampai minggu pertama yang punya data; tidak bisa maju melewati minggu ini. |
| FR-15 | Pilih hari | Must | Total dan donut chart mengikuti hari yang dipilih, dengan label tanggalnya. |
| FR-16 | Detail aplikasi | Must | Ketuk segmen atau legenda membuka bottom sheet berisi durasi hari ini dan riwayat per hari aplikasi itu. |

## 8. Aturan Bisnis & Edge Case

| Kondisi | Perilaku |
|---|---|
| Pindah aplikasi sebentar lalu kembali | Sesi lama dilanjutkan tanpa pop-up baru. |
| Sesi dijeda lebih dari 5 menit | Sesi berakhir; pop-up muncul lagi saat dibuka. |
| Membuka aplikasi dipantau lain | Sesi terpisah; sesi sebelumnya dijeda. |
| Ganti hari (00.00) | Tampilan hari ini mulai dari nol; data lama tetap tersimpan. |
| Sesi melewati 00.00 | Durasi dibagi ke masing-masing tanggal. |
| Aplikasi dihapus dari pantauan atau di-uninstall | Riwayatnya tetap tampil. |
| Perangkat restart atau service dimatikan sistem | Sesi aktif ditutup dengan durasi terakhir yang tersimpan. |

## 9. Kebutuhan UI

| Komponen | Isi |
|---|---|
| Setup awal | Izin, pilih aplikasi, durasi default |
| Layar utama | Total, donut chart, legenda, grafik batang mingguan, navigasi minggu, tombol pengaturan |
| Sheet detail aplikasi | Ikon, nama, durasi hari ini, riwayat per hari |
| Pop-up durasi | Nama aplikasi, pilihan menit, `Mulai`, `Batal` |
| Pop-up waktu habis | Lama pemakaian dan hitung mundur |

**Palet:** Deep Teal `#0B6B65`, Soft Teal `#4DA19B`, Muted Teal `#9AC7C3`, Neutral Gray `#E5E7EB`. Card membulat 20–24 dp, tombol bentuk pill.

## 10. Kebutuhan Teknis

| Kebutuhan | Pendekatan |
|---|---|
| Deteksi aplikasi & kembali ke Home | `AccessibilityService` dan `performGlobalAction(GLOBAL_ACTION_HOME)` |
| Pop-up di atas aplikasi lain | Overlay (`SYSTEM_ALERT_WINDOW`), **wajib** |
| Daftar aplikasi | `PackageManager` |
| Penyimpanan sesi | Room |
| Pengaturan | DataStore |
| Arsitektur | MVVM + Repository Pattern |

**Data `UsageSession`:** id, packageName, plannedDurationMinutes, actualDurationSeconds, startTime, endTime, status (`ACTIVE`, `PAUSED`, `COMPLETED`, `CANCELLED`).

**Data `DailyUsage`:** date, packageName, appName, durationSeconds. Dipakai untuk grafik dan riwayat, disimpan lokal tanpa batas waktu di MVP.

Grafik dihitung dari sesi yang dicatat ULimit, sehingga hanya mencakup aplikasi dipantau sejak pemantauan aktif.

**Batasan:** ULimit tidak menutup paksa aplikasi lain. Aplikasi hanya ditinggalkan ke Home dan prosesnya bisa tetap berjalan di background.

## 11. Non-Functional Requirements
- **Privasi:** data hanya di perangkat; isi layar aplikasi lain tidak dibaca atau disimpan.
- **Kendali:** pengguna bisa mematikan pemantauan kapan saja.
- **Baterai:** berbasis event, tanpa polling terus-menerus.
- **Keandalan:** diuji di beberapa versi Android dan merek perangkat.

## 12. Risiko

| Risiko | Mitigasi |
|---|---|
| Google Play mewajibkan deklarasi dan persetujuan untuk `AccessibilityService`, serta membatasi otomasi | Tampilkan disclosure dan consent terpisah; cek kebijakan sebelum rilis. Untuk portfolio, distribusi APK lewat GitHub. |
| Service dimatikan penghemat baterai | Tampilkan status dan panduan pengaturan. |
| Pengguna mematikan izin | Peringatan di layar utama. |

## 13. Milestone
1. Uji teknis: deteksi aplikasi, overlay, kembali ke Home.
2. Setup awal dan penyimpanan.
3. Pop-up durasi dan timer.
4. Pemberitahuan dan keluar otomatis.
5. Layar utama, grafik harian dan mingguan, detail aplikasi.
6. Pengujian, perbaikan, dan dokumentasi.