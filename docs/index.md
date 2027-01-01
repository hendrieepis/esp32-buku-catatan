# Kipasku bisa cerita semalam ngapain aja

![Malam hari, peronda membawa buku catatan di pos ronda](gambar/peronda.png)

Pagi-pagi, Nenek mengeluh semalam gerah. Kipasnya ditanya, dan dia cuma tahu suhu **sekarang**. Yang semalam sudah lupa.

Di sini kipasnya kita beri **buku catatan**. Tiap 5 menit, ESP32-C6 menulis satu baris ke Google Sheets. Paginya tinggal ditanya:

> **Kalian:** semalam kamarku panas nggak?<br>
> **Bot:** Panas, paling panas 31,2°C pada Rabu jam 18.04. Rata-rata semalam 26,9°C dengan lembap 60%.

Jawaban itu contoh dari pengujian dengan **data tiruan**. Yang menghitung dan bercerita sudah program dan AI yang asli.

## Kenapa AI tidak disuruh menghitung?

Karena AI bisa mengarang angka, dan kedengarannya tetap meyakinkan. Jadi tugasnya dibagi:

| Tugas | Dikerjakan |
|---|---|
| Memahami "semalam" itu dari jam berapa sampai jam berapa | AI |
| Mencari tanggalnya, membuka buku, menghitung | program |
| Menceritakan hasilnya | AI |
| Memeriksa angka di ceritanya | program |

## Idenya: peronda dan buku catatannya

- **Peronda** menulis satu baris tiap 5 menit. Itu ESP32-C6.
- **Bukunya** Google Sheets, jadi bisa kalian buka dari HP.
- **Pak RT** membacakan isinya, tapi tidak boleh menambah angka sendiri. Itu AI.

![Blok diagram: mencatat tiap 5 menit tanpa AI, dan menjawab pertanyaan dengan AI dan program bergantian](gambar/alur.svg)

## Yang akan kalian pelajari

- mencatat data sensor ke Google Sheets,
- [memilih mean atau median](rata-rata.md), dan kenapa mean cukup mengingat dua angka,
- menahan catatan waktu internet mati, tanpa ada yang hilang atau dobel,
- memeriksa jawaban AI sebelum dipercaya.

!!! note "Kapan tidak perlu?"

    Cuma mau tahu suhu sekarang? [Episode 7](https://hendrieepis.github.io/esp32-kipas-suhu/) sudah cukup.

[Mulai dari yang disiapkan](persiapan.md){ .tombol }
