---
name: kinetic-code-typography
description: Gunakan saat membuat atau merencanakan video vertikal bergaya kinetic typography "ketikan di code editor" (lirik, puisi, ucapan, narasi) dengan kamera 2.5D yang mengikuti kursor. Preset playful, intens, atau melankolis.
---

# Kinetic Code Typography

Teks diketik huruf demi huruf di dalam mockup code editor, sementara kamera virtual mengikuti kursor. Skill ini mengatur gaya editing saja. Isi dan tema berasal dari pengguna.

## Yang perlu diketahui dulu
1. Teksnya (milik pengguna atau yang boleh dipakai). Jangan menuliskan ulang lirik berhak cipta yang tidak diberikan pengguna.
2. Audio dan timing per baris atau per kata. Tanpa audio, perkirakan dari panjang teks dan beri tahu pengguna.
3. Preset: `playful`, `intens`, atau `melankolis` (lihat `references/preset.md`). Jika tidak disebut, pilih yang paling cocok dengan suasana teks dan sebutkan pilihannya.

## Aturan gaya (berlaku untuk semua preset)
- Format 9:16, 30 fps, sekitar 30-60 detik.
- Satu take: tanpa cut dan tanpa transisi. Pergantian bagian dilakukan oleh kamera.
- Satu kanvas editor yang panjang: tab file, nomor baris, sorotan baris aktif, kursor.
- Teks muncul per huruf. Kursor adalah titik fokus.
- Kamera 2.5D: bidang editor miring; pan, roll, dan zoom mengikuti kursor dengan easing halus.
- Baris aktif paling jelas. Baris lama mengecil, meredup, atau blur.
- Penekanan datang dari pewarnaan sintaks, bukan animasi teks tambahan.
- Penutup: zoom out memperlihatkan seluruh susunan baris, lalu fade.

## Alur kerja
1. Pecah teks menjadi baris kode pendek (satu frasa per baris).
2. Buat tabel timing: waktu mulai, selesai diketik, dan jeda tiap baris.
3. Bangun kanvas editor sesuai preset.
4. Animasikan ketikan menurut tabel timing.
5. Ikat kamera ke posisi kursor, lalu tambahkan rotasi dan zoom.
6. Tambahkan efek khas preset.
7. Render. Pilih alat yang tersedia, misalnya HTML/canvas yang direkam per frame lalu digabung dengan ffmpeg, Remotion, atau After Effects.

## Cek sebelum diserahkan
- Ambil frame tiap 0,5 detik: baris aktif terbaca dan tidak keluar layar.
- Tidak ada lompatan posisi kamera antar-frame.
- Ketikan selaras dengan audio.
- Audio sekitar -14 LUFS, true peak di bawah -1 dBFS.
