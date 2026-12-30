# PACE Bajejer

![PACE Bajejer: semua jendela Mac Anda, dalam satu strip mendatar](docs/gambar/social-preview-id.png)

[English](README.md)

PACE Bajejer menjajarkan semua jendela Mac Anda dalam satu strip mendatar. Tekan satu shortcut untuk pindah ke jendela sebelahnya, dan strip bergeser mengikuti Anda. Gratis.

## Yang bisa dilakukan

- **Strip:** atur lebar tiap kolom, tumpuk sampai tiga jendela, atau jadikan tab.
- **Tiga mode:** bebas, fokus (jendela aktif selalu di tengah, dengan lebar pilihan Anda), dan per layar.
- **Cari jendela:** ketik nama aplikasi atau judul jendela. Bisa menggantikan ⌘Tab.
- **Susunan:** simpan tata letak, lalu buka lagi dengan satu klik.
- **Monitor dan desktop:** tiap monitor dan tiap desktop punya strip sendiri.
- **Tampilan:** bingkai jendela aktif, redupkan atau buramkan jendela lain, dan latar polos untuk berbagi layar.
- **Otomasi:** tautan `bajejer://`, perintah Terminal, dan skrip Raycast.

## Yang dibutuhkan

macOS 26 atau lebih baru, Apple Silicon atau Intel.

## Pasang

1. Unduh DMG dari [Releases](https://github.com/ahmadrio/pace-bajejer-release/releases/latest), buka, lalu tarik PACE Bajejer ke folder Applications.
2. Buka PACE Bajejer. macOS akan menolak, karena aplikasi ini belum dinotarisasi Apple. Tutup pesannya.
3. Buka System Settings, Privacy & Security. Gulir ke bagian Security, lalu klik **Open Anyway** di samping PACE Bajejer. Di macOS berbahasa Indonesia, namanya Pengaturan Sistem, Privasi & Keamanan, dan **Tetap Buka**.
4. Klik **Open Anyway** sekali lagi, lalu masukkan kata sandi Mac kalau diminta.
5. Ikuti petunjuk PACE Bajejer untuk memberi izin mengatur jendela. Tanpa izin ini, PACE Bajejer tidak bisa memindahkan jendela.

Langkah 2 sampai 4 hanya sekali. Panduan dengan gambar: [www.ahmadrio.my.id/install-mac](https://www.ahmadrio.my.id/install-mac).

## Shortcut utama

| Shortcut | Fungsi |
|---|---|
| ⌃⌥← dan ⌃⌥→ | Pindah ke jendela kiri atau kanan |
| ⌃⌥1 sampai ⌃⌥9 | Lompat ke jendela |
| ⌃⌥⇧← dan ⌃⌥⇧→ | Pindahkan kolom |
| ⌃⌥R | Ganti lebar |
| ⌃⌥F | Lebar penuh |
| ⌃⌥] dan ⌃⌥[ | Tumpuk ke kolom kiri atau kanan |
| ⌃⌥T | Melayang atau kembali ke strip |
| ⌃⌥M | Ganti mode: bebas, fokus, per layar |
| ⌃⌥P | Jeda, dan kembalikan semua jendela ke posisi semula |

Semua shortcut bisa diubah di Pengaturan.

**Trackpad:** geser strip dengan lima jari, atau tahan ⌃⌥ lalu geser dengan dua jari. Selama strip aktif, gestur lima jari tidak diteruskan ke macOS. Bisa dimatikan di Pengaturan, Navigasi.

**Ikon di menu bar** bisa disembunyikan di Pengaturan, Umum. Strip dan shortcut tetap jalan. Untuk kembali ke Pengaturan, buka lagi PACE Bajejer dari Spotlight atau Finder.

**Kalau jendela terasa hilang,** tekan ⌃⌥P. Kalau PACE Bajejer pernah berhenti paksa, buka lagi PACE Bajejer. Posisi asli jendela dipulihkan sebelum strip ditata lagi.

## Tautan, Terminal, dan Raycast

Tautan `bajejer://` hanya bisa menata jendela. Tautan tidak bisa menutup jendela atau aplikasi, dan membuka susunan selalu meminta persetujuan Anda.

```text
bajejer://berikutnya
bajejer://lebar/50
bajejer://mode/fokus
```

Untuk Terminal, buka Pengaturan, Umum, lalu salin perintah pemasangannya. Setelah itu:

```sh
bajejer bantuan
bajejer lebar 50
bajejer susunan "Kerja"
bajejer raycast ~/raycast-bajejer
```

Perintah terakhir membuat skrip untuk Raycast. Tambahkan foldernya di Raycast, Settings, Extensions, Script Commands.

## Privasi

- PACE Bajejer tidak mengirim data pemakaian, nama aplikasi, atau judul jendela.
- Satu-satunya koneksi internet adalah cek update ke GitHub, sekali sehari. Bisa dimatikan di Pengaturan, Umum.
- Statistik hanya berupa hitungan per minggu di Mac Anda. Bisa dimatikan dan dihapus.
- Pratinjau jendela dan gambar untuk Gerakan halus hanya disimpan di memori, dan baru aktif setelah Anda mengizinkan Perekaman Layar.

## Copot

1. Klik ikon PACE Bajejer di menu bar, lalu pilih Keluar, supaya jendela kembali ke posisi semula. Kalau ikonnya disembunyikan, buka lagi PACE Bajejer, lalu pilih Keluar dari PACE Bajejer di halaman Umum.
2. Hapus PACE Bajejer dari folder Applications.
3. Kalau perintah Terminal pernah dipasang, hapus dengan `sudo rm /usr/local/bin/bajejer`.
4. Untuk menghapus setelannya, hapus folder `~/Library/Application Support/Deretan`.

## Dukungan

PACE Bajejer gratis. Kalau aplikasi ini membantu Anda, Anda bisa mendukung pengembangannya lewat [Saweria](https://saweria.co/pacedev) (Indonesia) atau [Ko-fi](https://ko-fi.com/pacedev) (luar negeri). Donasi bersifat sukarela dan tidak membuka fitur tambahan.

## Lisensi

PACE Bajejer gratis dipakai dan dibagikan, untuk pribadi maupun pekerjaan. Lihat [LICENSE](LICENSE).

PACE Bajejer memakai [Sparkle](https://sparkle-project.org) untuk update.
