# Stars Pro

**Stars Pro** adalah peluncur (launcher) Android untuk **TV dan HP**: layar utama yang rapi dengan jam, cuaca, jadwal sholat, jadwal sepakbola, dan pemutar IPTV, dengan tampilan yang dirancang nyaman dipakai memakai **remote (D-pad)** maupun layar sentuh.

![Layar utama TV](images/banner-1.png)

## Fitur

### Layar utama

- **Jam dan tanggal** besar di pojok kiri atas. Tekan jam untuk berganti format 12 / 24 jam.
- **Cuaca**: kondisi, suhu, suhu tertinggi dan terendah, kelembapan, dan kecepatan angin. Lokasi bisa dipilih lewat pencarian kota, atau memakai lokasi perangkat (izin lokasi bersifat opsional).
- **Jadwal sholat dan hitung mundur** menuju sholat berikutnya, lengkap dengan tanggal Hijriah.
- **Dock aplikasi favorit**: tahan tombol OK (atau tekan lama di layar sentuh) pada sebuah aplikasi untuk menyematkan (pin) atau melepasnya dari dock.
- **Daftar semua aplikasi** (app drawer) dengan pencarian.
- **Doa Harian dan Dzikir** dengan teks Arab dan terjemahan (di versi HP).
- **Jadwal sepakbola di layar utama TV**: pertandingan hari ini dari beberapa liga, dengan filter liga.

### Kustomisasi

Buka lewat tombol logo bulat di pojok kanan atas.

- Tampilkan atau sembunyikan widget (jam, cuaca, sholat, sepakbola di TV).
- Ganti **wallpaper** dari pilihan bawaan atau dari foto sendiri.
- Pilih bahasa aplikasi.
- Jadikan Stars Pro sebagai **layar beranda utama** perangkat.
- **Tentang aplikasi**: lihat versi terpasang dan tombol **Cek pembaruan**.

### Jadwal sholat dan adzan

- Hitung mundur dan waktu sholat berikutnya langsung di layar utama.
- Alarm adzan per waktu sholat yang bisa dinyalakan atau dimatikan di pengaturan widget sholat.
- Alarm tetap aktif setelah perangkat dinyalakan ulang.

### Pusat Sepak Bola

- **Jadwal dan saluran TV**: pertandingan akan datang, yang sedang berlangsung (LIVE), dan hasil, beserta informasi siaran.
- **Klasemen** tiap liga.
- **Tim favorit** dengan pengingat sebelum pertandingan dimulai.
- **Highlight pertandingan**: kejadian penting (gol, kartu), statistik, dan video cuplikan bila tersedia.
- Liga yang tersedia: **Liga Champions, Premier League, La Liga, Serie A, Bundesliga, Liga 1 Indonesia**, dan turnamen internasional.
- Di layar utama TV, widget sepakbola menampilkan pertandingan **hari ini** dengan urutan LIVE, akan datang, lalu hasil terbaru. Pertandingan tim favorit didahulukan, dan chip logo liga dipakai untuk memfilter.

### IPTV Studio

- Impor playlist lewat **tautan M3U**, **file M3U**, atau **akun Xtream**.
- Panduan acara (**EPG**) lewat tautan atau file.
- Daftar saluran dengan acara yang sedang tayang, **favorit**, mode **layar penuh**, dan **Picture-in-Picture**.
- Mendukung aliran **HLS** dan **DASH**.
- Fitur ini **dikunci** dan dibuka dengan kode aktivasi yang terikat pada ID perangkat. Saat pertama dibuka, aplikasi menampilkan ID perangkat; kirimkan ID itu ke pengembang untuk mendapat kode.

> Aplikasi ini hanya menyediakan pemutar. Playlist dan sumber siaran adalah tanggung jawab pengguna.

### Nyaman untuk TV

- Seluruh layar dapat dijelajahi dengan **D-pad** dan tombol OK, dengan sorotan fokus yang jelas.
- Kolom isian (tautan playlist dan sebagainya) tidak memunculkan keyboard saat hanya disorot. **Keyboard baru muncul setelah tombol OK ditekan.**
- Layout terpisah untuk TV dan HP, jadi tiap perangkat mendapat tampilan yang pas.

### Pembaruan di dalam aplikasi

- Aplikasi memeriksa versi baru secara otomatis (paling sering sekali tiap 6 jam).
- Bisa juga diperiksa manual lewat **Kustomisasi > Tentang aplikasi > Cek pembaruan**.
- Berkas pembaruan diunduh dari halaman rilis ini dan diperiksa keutuhannya sebelum dipasang.

## Persyaratan

- Android **7.0 (API 24)** atau lebih baru.
- Android TV, Google TV, TV box Android, atau HP/tablet Android.
- Koneksi internet untuk cuaca, jadwal sepakbola, IPTV, dan pembaruan.

## Pemasangan

1. Unduh `launcher.apk` dari halaman **Releases** repositori ini.
2. Izinkan pemasangan dari sumber ini ketika diminta (*Install unknown apps*).
3. Bila **Google Play Protect** menampilkan peringatan "aplikasi tidak dikenal", pilih **Detail lainnya** lalu **Tetap instal**. Peringatan ini muncul karena aplikasi dipasang dari luar Play Store.
4. Buka Stars Pro. Untuk menjadikannya layar beranda, buka **Kustomisasi** lalu pilih **Jadikan Peluncur Beranda Utama**.

Pembaruan berikutnya cukup lewat dialog **Pembaruan tersedia** di dalam aplikasi.

## Izin yang digunakan

| Izin | Kegunaan |
|---|---|
| Internet dan status jaringan | Cuaca, jadwal sepakbola, IPTV, dan pembaruan |
| Lokasi perkiraan (opsional) | Menentukan kota untuk cuaca dan waktu sholat |
| Notifikasi | Pengingat adzan dan pertandingan |
| Alarm tepat waktu | Memunculkan adzan dan pengingat pada waktunya |
| Jalankan saat perangkat menyala | Mengaktifkan kembali alarm setelah restart |
| Getar | Pengingat alarm |
| Memasang aplikasi | Memasang pembaruan dari dalam aplikasi |

![Layar utama TV](images/home-tv-1.png) ![Layar utama TV](images/home-tv-2.png)

![Layar utama HP](images/phone-home_1.png) ![Layar utama HP](images/phone-home_2.png)

## Teknologi

Kotlin, Jetpack Compose (Material 3), Room, DataStore, OkHttp dan Retrofit, Media3 (ExoPlayer, HLS, DASH), Coil, dan GitHub Actions untuk membangun serta merilis APK.

## Sumber data

- Jadwal, skor, dan klasemen sepakbola: **ESPN**, serta **I-League** untuk Liga 1 Indonesia.
- Cuaca dan waktu sholat dihitung dari data lokasi yang dipilih pengguna.

## Dukungan

Menemukan masalah atau punya saran? Buka tab **Issues** di repositori ini dan sertakan versi aplikasi (lihat di **Kustomisasi > Tentang aplikasi**), jenis perangkat, serta tangkapan layar bila ada.

## ©️ Hak cipta dan ketentuan
Hak Cipta © 2026 Riielt. Stars Pro gratis dipakai, tetapi **dilarang dijual atau diunggah ulang untuk keuntungan**, dan dilarang dibongkar, diubah, atau dibungkus ulang lalu disebarkan sebagai karya sendiri.

Unduhan resmi hanya dari halaman rilis ini.

Stars Pro tidak berafiliasi dengan penyedia siaran dan data olahraga mana pun.

[Baca ketentuan lengkap](LICENSE.md)
