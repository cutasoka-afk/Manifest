# Manifestasiku (Android, Play Store)

Aplikasi manifestasi: pilih manifestasi, dapat pengingat afirmasi beberapa jam sekali, check-in harian dengan streak.

## Fitur versi 1.0
- 8 manifestasi siap pakai (Kelimpahan, Cinta, Kesehatan, Karier, Ketenangan, Percaya Diri, Syukur, Keluarga), masing-masing 4 afirmasi
- Tambah manifestasi sendiri (bisa dihapus)
- Pengingat tiap 1/2/3/4/6/8/12 jam (WorkManager, tetap jalan setelah restart HP)
- Jam tenang 22.00-06.00
- Tombol kirim pengingat tes
- Tab "Hari Ini": afirmasi acak, check-in harian, streak

## Cara menjalankan
1. Buka folder ini di Android Studio (Koala atau lebih baru), lalu tunggu Gradle sync.
2. Jalankan di emulator atau HP (minSdk 26 / Android 8.0).
3. Android 13+ akan meminta izin notifikasi saat pengingat diaktifkan.

Catatan: kode ini belum dikompilasi di lingkungan pembuatnya (tidak ada akses internet/SDK). Jika Gradle sync memunculkan error versi, perbarui versi di `build.gradle.kts` sesuai saran Android Studio.

## Rilis ke Play Store
1. Ganti `applicationId` di `app/build.gradle.kts` (`com.manifestasiku.app`) dengan ID unikmu. ID tidak bisa diubah setelah rilis.
2. Buat keystore: Build > Generate Signed Bundle / APK > Android App Bundle (.aab). Simpan keystore dan passwordnya dengan aman. Jika hilang, kamu tidak bisa update aplikasi.
3. Daftar Google Play Console (biaya satu kali US$25).
4. Buat aplikasi baru, unggah file .aab, lalu isi:
   - Deskripsi, screenshot (minimal 2), ikon 512x512, feature graphic 1024x500
   - Kebijakan privasi (wajib; aplikasi ini hanya menyimpan data di perangkat, tanpa akun dan tanpa pengumpulan data)
   - Formulir Data Safety: tidak mengumpulkan data
   - Content rating dan target audiens
5. Akun pribadi baru wajib uji tertutup: minimal 12 penguji selama 14 hari berturut-turut sebelum bisa rilis ke produksi. Cek syarat terbaru di Play Console.
6. Pastikan `targetSdk` memenuhi syarat Play Store terbaru saat kamu rilis.

## Ide penyempurnaan berikutnya
- Widget layar utama dengan afirmasi hari ini
- Pilih jam pengingat sendiri (bukan hanya interval) dan jam tenang yang bisa diatur
- Jurnal syukur harian dan catatan "manifestasi yang terwujud"
- Afirmasi buatan sendiri lebih dari satu per manifestasi
- Tema gelap, pilihan suara/getar
- Berbagi afirmasi sebagai gambar
- Backup/restore dan sinkronisasi antar perangkat
