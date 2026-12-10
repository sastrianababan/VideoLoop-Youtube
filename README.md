# Video Loop

Aplikasi Windows 10/11 untuk membuat video loop panjang (sampai 12 jam) dari video, video + audio, atau foto + audio.

## Cara Mengunduh

1. Buka halaman [Releases](https://github.com/sastrianababan/VideoLoop-Youtube/releases/latest).
2. Di bagian **Assets**, klik file `VideoLoop-v1.2.1.zip` (nomor versinya bisa lebih baru).

## Cara Memasang

1. Klik kanan file zip → **Extract All...**, lalu ekstrak **seluruh isi zip** ke satu folder, misalnya `D:\Aplikasi`.
   Zip sudah berisi folder `VideoLoop`, jadi hasilnya `D:\Aplikasi\VideoLoop\VideoLoop.exe`.
   - Jangan membuka aplikasi langsung dari dalam zip.
   - Jangan di `C:\Program Files`: pengaturan aplikasi disimpan di folder aplikasi.
2. Buka folder `D:\Aplikasi\VideoLoop`, lalu jalankan **VideoLoop.exe**.

## Tips Mode Video + Audio

Kalau video dan audio dibuat berpasangan (misalnya video dengan ajakan subscribe di awal), samakan durasinya
saat ekspor. Video Loop akan otomatis menyinkronkan loop gambar dan suara.

## Peringatan Windows SmartScreen

Aplikasi ini tidak bertanda tangan digital, jadi saat pertama dibuka Windows mungkin menampilkan
"Windows protected your PC". Klik **More info**, lalu **Run anyway**.

## Versi Baru

Aplikasi memberi tahu kalau ada versi baru (tombol **Periksa Pembaruan** di kanan atas).
Unduh zip baru dari halaman Releases, lalu ekstrak ke folder baru. Folder output dan encoder perlu dipilih ulang.

## Lisensi

Aplikasi menyertakan FFmpeg (GNU GPL v3). Keterangan lisensi dan alamat kode sumbernya ada di
`bin\LICENSE-ffmpeg.txt` di dalam zip.
