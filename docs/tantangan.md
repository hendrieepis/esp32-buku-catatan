# Tantangan

Dari yang paling mudah.

## 1. Mencatat tiap 10 menit

Ubah supaya satu baris mewakili 10 menit.

Petunjuk: [angkanya ada di dua tempat](kode-alat.md#mengubah-jarak-mencatat). Kalau cuma satu yang diganti, bagian mana yang jadi salah?

**Coba buktikan:** jarak dua baris yang baru harus 10 menit. Sekarang antreannya cukup untuk berapa lama kalau internet mati?

## 2. Ganti mean jadi median

Median [lebih kebal terhadap angka yang ngawur](rata-rata.md#pilihan-3-median-atau-angka-yang-di-tengah). Yang perlu diubah cuma `include/catatan.h`.

Petunjuk: sekarang semua angkanya harus disimpan. Di mana, dan berapa banyak?

<details markdown="1">
<summary>Lihat jawabannya</summary>

Tambahkan di bagian atas:

```cpp
#include <algorithm>
```

Ganti isi `bacaan`, supaya angkanya disimpan:

```cpp
  void bacaan(float suhu, float lembap) {
    if (banyak == PALING_BANYAK) return;
    semuaSuhu[banyak] = suhu;
    semuaLembap[banyak] = lembap;
    banyak++;
  }
```

Di `tutup`, ganti pembagiannya:

```cpp
    if (banyak) {
      c.suhu = tengah(semuaSuhu, banyak);
      c.lembap = tengah(semuaLembap, banyak);
    }
```

Di bagian `private`, ganti baris `float jumlahSuhu = 0, jumlahLembap = 0;` dengan ini:

```cpp
  static const int PALING_BANYAK = 150;  // 5 menit butuh sekitar 120
  float semuaSuhu[PALING_BANYAK], semuaLembap[PALING_BANYAK];

  static float tengah(float *angka, int banyak) {
    std::sort(angka, angka + banyak);
    if (banyak % 2) return angka[banyak / 2];
    return (angka[banyak / 2 - 1] + angka[banyak / 2]) / 2;
  }
```

`std::sort` mengurutkan dari yang terkecil. Kalau banyaknya ganjil, yang di tengah cuma satu. Kalau genap, ada dua, jadi diambil tengah-tengahnya.

`PALING_BANYAK` menjaga supaya tidak menulis di luar tempatnya. Sudah mengerjakan tantangan 1? Bacaannya jadi sekitar 240, jadi naikkan ke 300.

</details>

**Coba buktikan:** tiup sensornya sebentar di tengah 5 menit. Suhu di barisnya hampir tidak berubah.

## 3. Kipas yang tidak gampang kaget

Aturan suhu masih memakai satu bacaan. Sensornya tertiup napas sekali, kipasnya bisa langsung menyala. Pakailah median dari 5 bacaan terakhir, dengan [jendela geser](rata-rata.md#harus-menunggu-120-angka-terus).

<details markdown="1">
<summary>Lihat jawabannya</summary>

Buat file `include/geser.h`:

```cpp
#pragma once
#include <algorithm>
class Penyaring {
 public:
  float saring(float baru) {
    angka[berikutnya] = baru;                 // yang paling lama tertimpa
    berikutnya = (berikutnya + 1) % LEBAR;
    if (banyak < LEBAR) banyak++;
    float urut[LEBAR];
    std::copy(angka, angka + banyak, urut);   // yang asli jangan diurutkan
    std::sort(urut, urut + banyak);
    return urut[banyak / 2];
  }

 private:
  static const int LEBAR = 5;
  float angka[LEBAR];
  int banyak = 0, berikutnya = 0;
};
```

`% LEBAR` membuat hitungannya berputar: 0, 1, 2, 3, 4, lalu 0 lagi. Jadi angka baru selalu menimpa yang paling lama.

Di `src/main.cpp`, tambahkan `#include "geser.h"` di atas, lalu satu baris di bawah `Pencatat buku;`:

```cpp
Penyaring saringSuhu;
```

Terakhir, di `ikutiSuhu`, saring dulu sebelum dibandingkan:

```cpp
  buku.bacaan(suhu, lembap);
  float halus = saringSuhu.saring(suhu);
```

```cpp
  panas = sedangPanas(aturan, halus, tadi);
```

</details>

Hasilnya waktu diuji di laptop, dengan aturan nyala 30:

| Bacaan | 28 | 28 | **35** | 28 | 28 | 31 | 31 | 31 |
|---|---|---|---|---|---|---|---|---|
| Setelah disaring | 28 | 28 | **28** | 28 | 28 | 28 | 31 | 31 |

Satu lonjakan 35 diabaikan. Tapi waktu suhunya sungguhan naik ke 31, kipasnya telat beberapa detik. Lebih tenang berarti lebih lambat, dan itu selalu tukar-menukar.

**Yang perlu diingat:** suhu di kabar dan jawaban bot masih memakai bacaan mentah, jadi angkanya bisa sedikit berbeda dengan yang dipakai kipas.
