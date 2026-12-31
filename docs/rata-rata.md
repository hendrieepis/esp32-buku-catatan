# Mean atau median?

Sensor dibaca tiap 2,5 detik. Dalam 5 menit ada sekitar **120 angka**, padahal yang ditulis cuma **satu**. Yang mana?

## Pilihan 1: angka terakhir

Paling gampang, tapi itu cuma potret sesaat. Kalau pas waktu itu sensornya tertiup napas, satu baris jadi menipu, padahal 119 bacaan lainnya baik-baik saja.

## Pilihan 2: mean, atau rata-rata

Semua angka ikut dihitung, jadi satu baris mewakili 5 menit penuh. **Ini yang dipakai program ini.**

### Harus menyimpan 120 angka dulu?

Tidak. Cukup mengingat **dua**: jumlahnya dan banyaknya.

| Bacaan baru | Jumlah | Banyaknya |
|---|---|---|
| 30 | 30 | 1 |
| 31 | 61 | 2 |
| 29 | 90 | 3 |

Angka 31 sudah masuk ke jumlah, jadi boleh dilupakan. Di akhir tinggal dibagi: 90 : 3 = **30**.

Mau 120 angka atau sejuta angka, yang diingat tetap dua.

## Pilihan 3: median, atau angka yang di tengah

Semua angka diurutkan, lalu diambil yang di tengah. Sekarang bandingkan kalau ada satu yang ngawur:

| | Bacaan: 30, 30, 30, 30, 80 |
|---|---|
| Mean | (30 + 30 + 30 + 30 + 80) : 5 = **40** |
| Median | yang di tengah = **30** |

Mean terseret oleh satu angka. Median tidak, selama yang ngawur kurang dari separuhnya.

Harganya: median tidak bisa cuma mengingat dua angka. Semuanya harus **disimpan**, lalu diurutkan.

### Harus menunggu 120 angka terus?

Tidak juga, kalau memakai **jendela geser**. Tiap ada angka baru, angka yang paling lama dibuang, lalu mediannya dihitung lagi:

```
30 [31 30 29 30 30] 31      yang di dalam kurung dihitung
30  31 [30 29 30 30 31]     angka baru masuk, yang paling lama keluar
```

Jadi menunggunya cuma di awal. Tapi 120 angkanya tetap harus disimpan terus.

Untuk buku catatan, jendela geser tidak perlu, karena yang ditulis memang cuma satu baris tiap 5 menit. Gunanya terasa kalau hasilnya dipakai **setiap saat**, misalnya untuk [menggerakkan kipas](tantangan.md#3-kipas-yang-tidak-gampang-kaget).

## Jadi pilih yang mana?

| | Mean | Median |
|---|---|---|
| Yang diingat | 2 angka | semua angka |
| Hitungannya | tambah, lalu bagi | urutkan dulu |
| Satu angka ngawur | ikut terseret | tidak terpengaruh |

Kami memilih mean karena **paling sederhana**, dan satu tiupan napas di antara 120 bacaan cuma menggesernya sedikit. Kalau satu bacaan meleset 5 derajat, rata-ratanya bergeser sekitar 0,04 derajat.

!!! note "Bukannya sensor punya angka pemeriksa?"

    Benar, dan bacaan yang **rusak di jalan** biasanya sudah dibuang karena itu. Tapi sensor yang tertiup napas mengirim angka yang sah: suhunya memang naik di situ. Angka pemeriksa tidak bisa menangkapnya, median bisa.

Kalau tempat kalian banyak gangguan, median memang lebih kebal. Memorinya bukan masalah: 120 suhu dan 120 lembap cuma sekitar 1 KB. Kodenya ada di [tantangan 2](tantangan.md#2-ganti-mean-jadi-median).

[Bedah kode servernya](kode-server.md){ .tombol }
