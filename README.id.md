# Deretan

![Deretan: semua jendela Mac Anda, dalam satu strip mendatar](docs/gambar/social-preview-id.png)

[English](README.md)

Deretan menjajarkan semua jendela Mac Anda dalam satu strip mendatar. Tekan satu shortcut untuk pindah ke jendela sebelahnya, dan strip bergeser mengikuti Anda. Gratis.

## Yang bisa dilakukan

- **Strip:** atur lebar tiap kolom, tumpuk sampai tiga jendela, atau jadikan tab.
- **Tiga mode:** bebas, fokus (jendela aktif selalu di tengah), dan per layar.
- **Cari jendela:** ketik nama aplikasi atau judul jendela. Bisa menggantikan ⌘Tab.
- **Susunan:** simpan tata letak, lalu buka lagi dengan satu klik.
- **Monitor dan desktop:** tiap monitor dan tiap desktop punya strip sendiri.
- **Tampilan:** bingkai jendela aktif, redupkan atau buramkan jendela lain, dan latar polos untuk berbagi layar.
- **Otomasi:** tautan `deretan://`, perintah Terminal, dan skrip Raycast.

## Yang dibutuhkan

macOS 14 atau lebih baru, Apple Silicon atau Intel.

## Pasang

1. Unduh DMG dari [Releases](https://github.com/ahmadrio/deretan/releases/latest), buka, lalu tarik Deretan ke folder Applications.
2. Buka Deretan. macOS akan menolak, karena aplikasi ini belum dinotarisasi Apple. Tutup pesannya.
3. Buka System Settings, Privacy & Security. Gulir ke bagian Security, lalu klik **Open Anyway** di samping Deretan.
4. Klik **Open Anyway** sekali lagi, lalu masukkan kata sandi Mac kalau diminta.
5. Ikuti petunjuk Deretan untuk memberi izin mengatur jendela. Tanpa izin ini, Deretan tidak bisa memindahkan jendela.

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
| ⌃⌥P | Jeda, dan kembalikan semua jendela ke posisi semula |

Semua shortcut bisa diubah di Pengaturan.

**Kalau jendela terasa hilang,** tekan ⌃⌥P. Kalau Deretan pernah berhenti paksa, buka lagi Deretan. Posisi asli jendela dipulihkan sebelum strip ditata lagi.

## Tautan, Terminal, dan Raycast

Tautan `deretan://` hanya bisa menata jendela. Tautan tidak bisa menutup jendela atau aplikasi, dan membuka susunan selalu meminta persetujuan Anda.

```text
deretan://berikutnya
deretan://lebar/50
deretan://mode/fokus
```

Untuk Terminal, buka Pengaturan, Umum, lalu salin perintah pemasangannya. Setelah itu:

```sh
deretan bantuan
deretan lebar 50
deretan susunan "Kerja"
deretan raycast ~/raycast-deretan
```

Perintah terakhir membuat skrip untuk Raycast. Tambahkan foldernya di Raycast, Settings, Extensions, Script Commands.

## Privasi

- Deretan tidak mengirim data pemakaian, nama aplikasi, atau judul jendela.
- Satu-satunya koneksi internet adalah cek update ke GitHub, sekali sehari. Bisa dimatikan di Pengaturan, Umum.
- Statistik hanya berupa hitungan per minggu di Mac Anda. Bisa dimatikan dan dihapus.
- Pratinjau jendela hanya disimpan di memori, dan baru aktif setelah Anda mengizinkan Perekaman Layar.

## Copot

1. Pilih Keluar dari Deretan di menu bar, supaya jendela kembali ke posisi semula.
2. Hapus Deretan dari folder Applications.
3. Kalau perintah Terminal pernah dipasang, hapus dengan `sudo rm /usr/local/bin/deretan`.
4. Untuk menghapus setelannya, hapus folder `~/Library/Application Support/Deretan`.

## Lisensi

Deretan gratis dipakai dan dibagikan, untuk pribadi maupun pekerjaan. Lihat [LICENSE](LICENSE).

Deretan memakai [Sparkle](https://sparkle-project.org) untuk update.
