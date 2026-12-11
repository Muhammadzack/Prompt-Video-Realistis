# Prinsip — cara menulis prompt yang mengukur, bukan prompt yang cantik

## 1. Apa yang sebenarnya dinilai

Dalam sebuah adu buta, penonton tidak membaca promptmu. Mereka hanya melihat dua video dan memilih
yang lebih baik. Artinya prompt yang menang bukan prompt yang indah — melainkan prompt yang membuat
**satu model kelihatan jelas lebih kompeten** dan alasannya bisa disebut dalam satu kalimat.

Prompt "sinematik indah" gagal karena dua model sama-sama keluar bagus: vote 50/50, tidak ada
peringkat. Prompt gila dengan sepuluh trap gagal karena dua-duanya hancur: voter menebak.

Yang dicari ada di antaranya — **tepi jurang**. Model kuat lewat, model lemah jatuh, dan jatuhnya
terlihat tanpa penjelasan.

## 2. Lima hukum

**Hukum 1 — Cliff, bukan puncak.** Naikkan kesulitan sampai tepat sebelum dua-duanya gagal.

**Hukum 2 — Bisa dinilai tanpa membaca prompt.** Setiap trap harus punya tanda gagal yang kentara:
tangan jadi enam jari, cermin menampilkan dua gelas, cairan menembus kaca, lima benda jadi tujuh,
benang masuk ke jarum yang lubangnya tidak ada.

**Hukum 3 — Reference jangan membocorkan jawaban.** Reference terbaik adalah **set kosong yang sudah
benar**: ruangan, cahaya, objek statis — tanpa subjek, tanpa aksi. Dua video dibuka dari frame yang
identik (perbandingan adil, voter langsung melihat siapa yang melenceng), tetapi semua bagian sulit
harus diciptakan model.

**Hukum 4 — Kamera terkunci, satu shot.** Cut dan gerak kamera menambah variabel acak: satu model
bisa menang karena kebetulan dapat komposisi bagus. Kamera statis membuat divergensi murni soal
kompetensi. (Pengecualian: uji yang trap-nya memang gerak kamera — lihat `03-orbit-cermin.md`,
`05-teks-bergerak.md`.)

**Hukum 5 — Trap harus berurut.** Kalau trap A lebih sulit dari trap B untuk semua model, hasilnya
terurut rapi: model kuat gagal di C, model lemah sudah gagal di A → vote konsisten. Kalau trap-nya
acak, dua model gagal di tempat berbeda dan vote jadi noise.

## 3. REALISM LOCK — blok wajib

Semua uji di perpustakaan ini menempelkan blok berikut di awal prompt. Tujuannya: memaksa footage
realistis dan menutup jalan keluar artistik yang dipakai model untuk menyembunyikan kesalahan —
blur, grain berlebih, gaya sinematik, kulit plastik.

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens, available light only, no colour grade, no
filters. Natural skin texture with visible pores and fine vellus hair. Slight imperfect focus,
subtle sensor noise, 24fps motion blur. No slow motion, no stylisation, no beauty retouching, no
plastic or waxy skin, no over-saturated colour, no lens flare, no vignette, no film-look grade.
```

Kalau kamu mengganti model, blok ini biasanya yang pertama perlu disesuaikan. Beberapa model
menafsirkan "no colour grade" sebagai gambar datar dan pucat; jika itu terjadi, ganti menjadi
`neutral colour, accurate white balance`.

## 4. Struktur prompt yang dipakai di sini

```
[REALISM LOCK]  — jenis footage & kamera
[SETUP]         — satu shot, kamera terkunci, mulai dari reference
[AKSI]          — urutan beat dengan penanda waktu kasar
[TRAP]          — klausa "harus" dan "tidak boleh" yang eksplisit
[STATIS]        — apa yang TIDAK berubah
[AUDIO]         — satu baris, hanya kalau model mendukung audio
```

Klausa larangan bekerja lebih keras daripada kata sifat. "Level naik dan berhenti satu jari di bawah
bibir" mengikat model; "tuangan yang indah" tidak mengikat apa pun.

## 5. Cara memilih trap

Trap yang baik punya tiga sifat: **biner** (lulus atau gagal, bukan "kurang enak"), **kentara**
(kelihatan pada ukuran layar ponsel), dan **berurut** (ada model yang jelas lebih jago).

Yang paling berurut di hampir semua model video, dari paling mudah ke paling sulit:

1. gerak kamera & framing
2. tekstur material & kulit
3. fisika benda kaku (jatuh, menggelinding, memantul)
4. cairan & asap
5. anatomi tangan
6. hitungan banyak objek
7. topologi (simpul, potongan, lipatan)
8. refleksi yang bergantung sudut pandang
9. teks yang bergerak
10. dua gerak simultan dengan laju berbeda

Setiap uji di perpustakaan ini mengambil satu, paling banyak dua, dari daftar itu.

## 6. Tabel diagnosis

| Gejala | Artinya | Ubah apa |
|---|---|---|
| Dua video sama-sama hancur | trap terlalu tinggi | turun satu tingkat di daftar bagian 5 |
| Dua video sama-sama bagus | trap terlalu rendah | naik satu tingkat, atau pindahkan trap ke cermin/teks |
| Vote pecah 50/50 | trap tidak berurut, voter menebak | sisakan SATU trap, kunci kamera lebih keras |
| Satu menang tapi alasannya kabur | trap tidak kentara | percepat trap ke 2 detik pertama, perbesar skalanya |
| Menang tipis | ada trap kedua menutupi yang pertama | hapus trap yang tidak kamu jadikan patokan |

## 7. Kesalahan yang paling sering terjadi

- **Menulis naskah, bukan instruksi.** "Ia merenung tentang hidupnya" tidak bisa dinilai. "Matanya
  bergerak tiga kali ke kiri tanpa mengubah posisi kepala" bisa.
- **Menumpuk kata sifat.** Setiap kata sifat menambah ruang tafsir, dan tafsir adalah musuh adu buta.
- **Lupa melarang.** Model mengisi kekosongan dengan gerakan. Kalau tidak kamu larang, latar belakang
  akan bergerak sendiri dan videomu kalah karena itu, bukan karena trap-nya.
- **Reference terlalu lengkap.** Kalau frame pembuka sudah memuat jawaban, model hanya menggerakkan
  gambar dan tidak ada yang diuji.
