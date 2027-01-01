# Catatan

## Yang masih harus dijaga

- **Listrik alat mati, catatan yang belum disetor hilang.** Internet mati saja tidak masalah, sampai sehari.
- **AI tetap bisa keliru.** Angka yang benar tapi salah tempat masih bisa lolos. Kalau ragu, buka bukunya.
- **DHT11 bisa meleset sekitar 2 derajat.** Bukunya rapi, tapi ketelitiannya tetap segitu.
- **Yang dibaca server cuma 8 hari terakhir.** Yang lebih lama tetap ada di buku.
- **Izinnya luas.** Google meminta izin untuk semua Google Sheets kalian. [Penjelasannya](langkah.md#izin-google-sheets).
- **Jangan untuk kompor atau pemanas.**
- **Proyek Apps Script dan bukunya jangan dibagikan.** Yang bisa mengedit proyeknya bisa membaca kunci dan tokennya.

## Sudah dicoba?

| Yang dicoba | Hasilnya |
|---|---|
| `buatBuku`, izin Google Sheets, dan New version di Google asli | berhasil |
| Baris masuk sendiri ke Google Sheets asli | masuk tiap 5 menit, jam 08.00 sampai 08.40, tidak ada yang bolong |
| Server diputus 50 detik dan satu jawaban dihilangkan, di papan dengan server tiruan | 19 baris, tidak ada yang hilang atau dobel |
| 70 kalimat ke AI asli, masing-masing 5 kali | benar semua di pengujian terakhir. AI tetap bisa salah |
| Cerita dari AI asli dengan data tiruan 8 hari | jalan, dan angkanya lolos pemeriksa |
| Bertanya "semalam" dengan catatan asli semalaman | belum dicatat |
| Internet mati berjam-jam di alat asli | belum dicatat |
| Tantangan 2 dan 3 | lolos kompilasi dan hitungannya diuji di laptop. Belum dicoba di papan |
| Dipakai berhari-hari | belum |

## Rujukan

- [SpreadsheetApp](https://developers.google.com/apps-script/reference/spreadsheet/spreadsheet-app)
- [RelayAman](https://github.com/hendrieepis/RelayAman)
- [UrlFetchApp](https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app)
- [Dokumentasi DeepSeek](https://api-docs.deepseek.com/)

Videonya: [episode 8 seri ESP32 + AI](https://youtu.be/tdePcNadTqI). Ini lanjutan dari [episode 7, kipas yang merasakan suhu](https://hendrieepis.github.io/esp32-kipas-suhu/).
