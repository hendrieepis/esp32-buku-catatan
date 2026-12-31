# Bedah kode server

Semuanya ada di satu file, `server/Kode.gs`. Halaman ini membahas yang **baru**: buku catatan dan ceritanya.

Bagian lama sudah dibedah sebelumnya: [aturan suhu](https://hendrieepis.github.io/esp32-kipas-suhu/kode-server/), [jadwal](https://hendrieepis.github.io/esp32-jadwal-kalimat/kode-server/), dan [voice note](https://hendrieepis.github.io/esp32-voice-note/kode-server/).

## 1. Menulis baris, tanpa dobel

Ini isi `catat`, dipotong supaya kelihatan intinya:

```js
const simpan = PropertiesService.getScriptProperties(), terakhir = Number(simpan.getProperty("TERCATAT") || 0);
const baru = daftar.filter((c) => c[0] > terakhir && c[0] * 1000 < Date.now() + SEHARI);
```

- `TERCATAT` itu waktu catatan terakhir yang sudah masuk buku.
- `c[0]` waktu catatan yang datang. Kalau tidak lebih baru dari `TERCATAT`, berarti kiriman ulang, jadi dilewati.
- Syarat kedua menolak catatan yang jamnya lebih dari sehari di depan. Itu berarti jam alatnya ngawur.

Setelah ditulis, yang dijawab `daftar.length`, yaitu **semua** yang dikirim, termasuk yang dilewati. Yang dilewati kan juga sudah aman di buku.

Gagal menulis? Jawabannya 0, dan alat menyimpan catatannya. Kipasnya tetap bisa disuruh walaupun bukunya bermasalah.

## 2. AI cuma menyebut waktunya

Di dalam `ATURAN` ada bentuk baru:

```js
{"kipas":"cerita","rentang":[{"dari":[-1,"18:00"],"sampai":[0,"06:00"]}]}
```

Angka di depan jam itu harinya: 0 hari ini, -1 kemarin. Boleh juga nama hari, misalnya `["Senin","00:00"]`.

**Kenapa tidak minta tanggalnya langsung?** Pernah kami coba, dan AI beberapa kali salah menghitung hari. Jadi AI cukup menyalin "kemarin" atau "Senin", dan tanggalnya dicari `cariWaktu`.

## 3. Program yang menghitung

```js
panas: terbaca.reduce((a, b) => (b.suhu > a.suhu ? b : a)),
rata: Math.round(jumlah(terbaca, (b) => b.suhu) / terbaca.length * 10) / 10,
```

`reduce` membandingkan baris satu per satu dan menyimpan pemenangnya. Yang disimpan barisnya, bukan cuma angkanya, jadi jam kejadiannya ikut terbawa.

`Math.round(x * 10) / 10` membulatkan ke satu angka di belakang koma.

Hasilnya dirangkai jadi teks oleh `fakta`. Teks itu dipakai dua kali: sebagai bahan cerita untuk AI, dan sebagai jawaban cadangan.

## 4. Pesan untuk si pencerita

```js
- Jawab dulu yang ditanya. Angka dan jam disalin persis dari FAKTA, ditulis dengan angka.
- Jangan menghitung, membulatkan, atau menebak sebabnya.
- Kalau jawabannya tidak ada di FAKTA, bilang tidak ada di catatan. Jangan menyebut kata FAKTA.
```

"Ditulis dengan angka" itu penting. Kalau AI menulis "tiga puluh satu", penjaga di bawah ini tidak bisa memeriksanya.

## 5. Penjaga angka

```js
function angkanyaBenar(teks, bahan) {
  const angka = (s) => s.match(/\d+(?:[.,]\d+)?/g) || [];
  const boleh = new Set(angka(bahan));
  return angka(teks).every((a) => boleh.has(a));
}
```

1. `angka` memungut semua angka dari sebuah tulisan. Pola di antara tanda `/` artinya: deretan angka, boleh diikuti titik atau koma dan angka lagi. Jadi `31,2` dan `18.04` terpungut utuh.
2. `boleh` berisi semua angka dari hitungan kita.
3. `every` artinya **setiap**: tiap angka di jawaban AI harus ada di `boleh`.

Pemakaiannya satu baris:

```js
return bilang(teks && angkanyaBenar(teks, bahan) ? teks.slice(0, 600) : pendek.slice(0, 1000));
```

Tanda `?` dan `:` dibaca "kalau benar ini, kalau tidak itu". Lolos? Kirim ceritanya. Tidak lolos, atau AI-nya tidak menjawab? Kirim ringkasan program.

## 6. Membuat bukunya

```js
const buku = SpreadsheetApp.create("Buku catatan kipas"), lembar = buku.getSheets()[0];
...
simpan.setProperty("BUKU", buku.getId());
```

`buatBuku` cukup dijalankan sekali. Nomor bukunya disimpan di Script Properties, jadi server tahu buku mana yang harus dibuka. Dijalankan lagi? Dia cuma menampilkan link yang sudah ada.

## Mengubah server

Setelah mengubah `Kode.gs`: **Deploy**, **Manage deployments**, ikon pensil, **New version**, lalu **Deploy**.

Sebelum itu, uji dulu di laptop. Perlu Node.js, tapi tidak perlu internet atau kunci:

```bash
node uji/uji_server.mjs
```

[Lanjut ke kode alatnya](kode-alat.md){ .tombol }
