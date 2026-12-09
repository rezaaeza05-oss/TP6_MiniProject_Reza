# TP6_MiniProject_Reza

Mini project Kotlin Console: **Agenda Tugas Siswa** (JS-006-MOPROG-TP6).

## Latar Belakang dan Masalah
Siswa sering lupa tugas dan tenggat karena catatan tersebar di banyak
tempat. Program ini menyimpan agenda tugas dalam satu aplikasi console.

## Pengguna dan Tujuan
Pengguna: siswa SMK. Tujuan: mencatat, mencari, dan menandai tugas,
serta menyimpannya ke berkas agar tidak hilang saat program ditutup.

## Fitur Utama
- Tambah tugas (ID unik, judul tidak kosong)
- Tampilkan, cari, dan ubah status tugas (Belum / Selesai)
- Simpan dan muat data dari agenda_tugas_tp6.txt
- Hapus tugas (fitur tambahan)

## Teknologi dan Struktur Berkas
Kotlin/JVM Console, IntelliJ IDEA, Git, GitHub.
src/Model.kt, TugasService.kt, Penyimpanan.kt, InfoProyek.kt, Main.kt

## Cara Menjalankan
1. Buka proyek di IntelliJ IDEA.
2. Jalankan fungsi main() pada src/Main.kt.
3. Pilih menu dengan mengetik angka lalu Enter.

## Contoh Penggunaan atau Output
=== AGENDA TUGAS ===
1. Tambah tugas  2. Tampilkan tugas  3. Cari tugas
4. Ubah status   5. Simpan data      6. Hapus tugas   0. Keluar

## Hasil Pengujian
12 skenario diuji (data valid, ID ganda, judul kosong, menu salah,
berkas rusak, hapus tugas, dan nilai batas). Semua berhasil.

## Pembagian Tugas dan Branch
Dikerjakan perorangan oleh Reza.
Branch: fitur-menu, fitur-penyimpanan, fitur-hapus (digabung ke main).

## Riwayat Pengembangan Ringkas
10 commit: struktur awal, README, info proyek, menu, penyimpanan,
hapus tugas, dua perbaikan bug, dan dokumentasi akhir.

## Keterbatasan dan Rencana Pengembangan
Belum ada tenggat dan filter status. Rencana: filter status,
statistik tugas selesai, dan pengurutan berdasarkan tenggat.
