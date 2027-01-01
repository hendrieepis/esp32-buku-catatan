# Kipas yang punya buku catatan: ESP32-C6 + Google Sheets + Telegram + AI

![Peronda membawa buku catatan](docs/gambar/peronda.png)

Tiap 5 menit, ESP32-C6 mencatat suhu, kelembapan, dan lama kipas menyala ke Google Sheets. Lalu tanya di Telegram, "semalam kamarku panas nggak?" Program yang menghitung, AI yang bercerita, dan angkanya diperiksa dulu.

**Tutorial lengkap: https://hendrieepis.github.io/esp32-buku-catatan/**

![Blok diagram cara kerja](docs/gambar/alur.svg)

## Cara singkat

1. **Sudah punya [episode 7](https://github.com/hendrieepis/esp32-kipas-suhu)?** Kabelnya tetap. Salin `include/secrets.h` yang lama, upload program ini, ganti isi `Code.gs` dengan `server/Kode.gs`, jalankan `buatBuku` sekali, lalu terbitkan **New version**. [Rinciannya](https://hendrieepis.github.io/esp32-buku-catatan/langkah/#jalan-pintas-dari-episode-7).
2. **Baru mulai di sini?** Ikuti [langkah demi langkah](https://hendrieepis.github.io/esp32-buku-catatan/langkah/).

Internet mati? Catatannya ditahan di alat sampai sehari. Mencatat tidak memakai token AI, yang memakai adalah pertanyaan kalian.

**Jangan dipakai untuk kompor atau pemanas.**

## Uji di laptop

```bash
node uji/uji_server.mjs                              # tanpa internet, tanpa kunci
DEEPSEEK_API_KEY=... node uji/uji_kalimat.mjs        # tiap kalimat 5 kali
DEEPSEEK_API_KEY=... node uji/uji_cerita.mjs         # cerita dari data tiruan
```

Video: [episode 8 seri ESP32 + AI](https://youtu.be/tdePcNadTqI). Lanjutan dari [esp32-kipas-suhu](https://github.com/hendrieepis/esp32-kipas-suhu). Lisensi: [MIT](LICENSE).
