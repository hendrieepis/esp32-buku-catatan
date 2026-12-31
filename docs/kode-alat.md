# Bedah kode alat

| File | Isinya |
|---|---|
| `include/catatan.h` | **baru**: meringkas 5 menit jadi satu baris |
| `include/dht11.h` | membaca sensornya |
| `include/suhu.h` | aturan suhu, dari [episode 6](https://hendrieepis.github.io/esp32-kipas-suhu/kode-alat/) |
| `include/jadwal.h` | jadwal, dari [episode 4](https://hendrieepis.github.io/esp32-jadwal-kalimat/kode-alat/) |
| `src/main.cpp` | Wi-Fi, sensor, relay, dan pengiriman catatan |

## 1. Menambah, lalu melupakan

```cpp
  void bacaan(float suhu, float lembap) {
    jumlahSuhu += suhu;
    jumlahLembap += lembap;
    banyak++;
  }
```

Dipanggil tiap kali sensor terbaca. `+=` artinya "tambahkan ke yang sudah ada", dan `banyak++` artinya "naikkan satu".

Suhunya sendiri tidak disimpan. [Kenapa cukup begitu](rata-rata.md#harus-menyimpan-120-angka-dulu)?

## 2. Menutup satu baris

```cpp
    if (banyak) {
      c.suhu = jumlahSuhu / banyak;
      c.lembap = jumlahLembap / banyak;
    }
```

`if (banyak)` menjaga supaya tidak membagi dengan nol. Sensornya mati 5 menit penuh? Suhunya dibiarkan `NAN`, artinya "bukan angka", dan di buku jadi kotak kosong. Kosong lebih jujur daripada 0 derajat.

Baris terakhirnya:

```cpp
    *this = Pencatat();
```

Artinya "ganti diriku dengan yang baru". Semua hitungan kembali nol, siap untuk 5 menit berikutnya.

## 3. Antrean sehari

```cpp
void catat() {
  Catatan c = buku.tutup(umurAlat()), buang;
  if (!uxQueueSpacesAvailable(kotakCatatan)) xQueueReceive(kotakCatatan, &buang, 0);
  xQueueSend(kotakCatatan, &c, 0);
}
```

`kotakCatatan` muat 288 catatan: 12 per jam, dikali 24 jam. Penuh? Yang paling lama dikeluarkan dulu, baru yang baru masuk.

Yang dicatat `umurAlat()`, yaitu detik sejak alat menyala, **bukan jam**. Kalau internet mati waktu alat baru menyala, jamnya memang belum diketahui. Jamnya dihitung belakangan, waktu mau dikirim:

```cpp
    waktuKiriman[jumlahKiriman] = kini - (umurAlat() - kiriman[jumlahKiriman].detik);
```

Dibaca: sekarang, dikurangi berapa detik yang lalu catatan itu dibuat.

## 4. Baru dilupakan setelah aman

```cpp
    int aman = j["dicatat"] | 0;
    if (jumlahKiriman && aman >= jumlahKiriman) {
      Serial.printf("%d catatan tersimpan.\n", jumlahKiriman);
      jumlahKiriman = 0;
    }
```

`| 0` di sini berarti "kalau tidak ada, anggap 0". Server lama yang belum diterbitkan ulang tidak mengirim `dicatat`, jadi catatannya tetap ditahan, bukan hilang.

Ini pola yang sama dengan resi paket: jangan membuang salinannya sebelum yang di sana bilang sudah terima.

## 5. Membaca sensor, dan kenapa tanpa library

Waktu episode ini dibuat, bukunya sudah jadi tapi **barisnya tidak masuk-masuk**. Ternyata alatnya restart sendiri, dan catatan 5 menitnya ikut hilang.

Penyebabnya library sensor yang kami pakai. DHT11 mengirim pulsa yang sangat pendek, jadi selama membaca, interupsinya dimatikan. Kalau satu pulsa terlewat, library itu terus menunggu. ESP32-C6 cuma memberi waktu 0,3 detik. Lewat dari itu, programnya dianggap macet, lalu alatnya restart.

Di `include/dht11.h`, menunggunya kita batasi:

```cpp
  while (digitalRead(pin) == keadaan)
    if (micros() - mulai > 200) return -1;
```

Pulsa DHT11 paling lama sekitar 90 mikrodetik. Sudah 200 dan belum berubah? Berhenti, lalu coba lagi 2,5 detik kemudian.

**Pelajarannya:** data yang bolong sering bukan salah yang mencatat. Buka Monitor, dan cari tulisan `rst:` atau `Interrupt wdt timeout`.

## Mengubah jarak mencatat

Angkanya ada di **dua tempat**, dan harus cocok:

| File | Baris |
|---|---|
| `src/main.cpp` | `const uint32_t JARAK_CATAT = 300;`, dalam detik |
| `server/Kode.gs` | `const JARAK_CATAT = 5;`, dalam menit |

[Tes kabel jumper](kabel.md){ .tombol }
