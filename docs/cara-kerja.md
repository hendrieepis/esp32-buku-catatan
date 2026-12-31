# Cara kerjanya

Ada dua pekerjaan yang terpisah: **mencatat** dan **bercerita**. Mencatat jalan terus tanpa AI. Bercerita cuma waktu kalian bertanya.

## Satu baris isinya apa?

Ini baris sungguhan dari buku kami, 31 Desember 2026:

| Waktu | Suhu | Lembap | Kipas nyala (menit) | Mulai nyala (kali) |
|---|---|---|---|---|
| 08:00 | 30,2 | 78 | 5 | 1 |
| 08:05 | 30,2 | 77 | 5 | 0 |
| 08:10 | 30,2 | 77 | 5 | 0 |

- **Suhu dan lembap** itu rata-rata selama 5 menit, bukan angka terakhir. [Alasannya di sini](rata-rata.md).
- **Kipas nyala 5** berarti menyala terus selama 5 menit itu.
- **Mulai nyala 0** berarti kipasnya sudah menyala dari baris sebelumnya.

## Perjalanan satu baris

1. Sensor dibaca tiap 2,5 detik.
2. Lima menit sekali, alat menutup satu baris dan menaruhnya di antrean.
3. Alat memang rutin menghubungi server untuk menanyakan pesan Telegram. Catatannya **menumpang** di situ, jadi tidak perlu jalan baru.
4. Server menulis barisnya ke Google Sheets, lalu menjawab sudah berapa yang aman.
5. Baru setelah itu alat melupakannya.

## Kalau internetnya mati

| Yang terjadi | Akibatnya |
|---|---|
| Internet mati | catatan ditahan di alat, paling banyak 288 baris, yaitu sehari |
| Internet nyala lagi | disetor bertahap, 24 baris sekali kirim |
| Mati lebih dari sehari | baris yang paling lama dibuang |
| Jawaban server hilang di jalan | alat mengirim ulang, server melewati yang sudah ada |
| **Listrik alatnya mati** | catatan yang belum disetor **hilang** |

Baris keempat gampang terlupa. Bayangkan servernya sudah menulis, tapi jawabannya tidak sampai. Alatnya mengira gagal, lalu mengirim lagi. Tanpa penjagaan, barisnya jadi dobel. Karena itu server mengingat waktu catatan terakhir.

## Dari pertanyaan jadi cerita

Misalnya ditanya "semalam kamarku panas nggak?"

1. **AI memahami waktunya:** dari kemarin jam 18.00 sampai hari ini jam 06.00.
2. **Program mencari tanggalnya**, membaca baris di rentang itu, lalu menghitung paling panas, paling dingin, rata-rata, dan lama kipas menyala.
3. **AI menceritakan** hasil hitungan itu, paling banyak tiga kalimat.
4. **Program memeriksa**: semua angka di ceritanya harus ada di hitungan.

Ada satu angka saja yang tidak dikenal? Ceritanya dibuang, dan kalian menerima ringkasan buatan program:

```
Rabu jam 18.00 sampai Kamis jam 06.00:
- Paling panas 31,2°C, Rabu jam 21.40
- Paling dingin 26,1°C, Kamis jam 05.10
- Rata-rata 29,5°C, lembap 60%
- Kipas mulai menyala 1 kali, total 13 menit
```

Kurang manis, tapi angkanya dari buku.

!!! warning "Pemeriksanya tidak sempurna"

    Yang diperiksa cuma **ada atau tidaknya** angka itu. Kalau AI menyebut suhu paling panas sebagai rata-rata, angkanya memang ada, jadi lolos. Angka yang ditulis dengan huruf juga tidak tertangkap. Kalau ragu, buka bukunya.

## Mana yang memakai token?

| Kejadian | Memakai token AI? |
|---|---|
| Mencatat tiap 5 menit, seharian | tidak |
| Kipas menyala atau mati sendiri | tidak |
| Kabar otomatis | tidak |
| Bertanya "suhu kamarku berapa?" | ya, sekali |
| Bertanya tentang waktu yang lewat | **ya, dua kali**: memahami, lalu bercerita |
| Bertanya lewat voice note | **ya, tiga kali**: ditambah mendengarkan |

Membuka bukunya langsung di Google Sheets tidak memakai token sama sekali.

[Mean atau median?](rata-rata.md){ .tombol }
