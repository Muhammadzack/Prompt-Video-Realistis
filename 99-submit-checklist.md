# Checklist Submit — Higgsfield Arena Prompt Battle

Aturan diambil dari halaman kontes `https://higgsfield.ai/contests/arena`. Baca ulang halaman itu
sebelum submit; penyelenggara bisa mengubah detail.

## Aturan yang harus dipenuhi

- Prompt **tulisanmu sendiri**, dari nol atau dari salah satu generasi milikmu.
- **Minimal satu reference** terpasang di entry.
- Satu entry = satu prompt. Dua video dibuat buta dari prompt itu oleh dua model berbeda.
- **Video submission di-post di X**, caption harus memuat keempat kata: **Higgsfield**, **Arena**,
  **Prompt**, **Battle** — tanpa hashtag. Lalu link post di-paste ke entry.
- **Selesaikan satu sesi voting 20 pasang** sebelum entry-mu terbit. Entry berikutnya baru bisa
  dibuka setelah entry sebelumnya selesai.
- Tidak ada batas jumlah entry. **Hanya prompt terbaikmu** yang dihitung untuk peringkat.
- Model penantang **tidak diungkap**. Nama model tidak bisa kamu ketahui, dan itu tidak penting —
  yang penting kamu menemukan trap yang memisahkan mereka.

## Urutan kerja

1. **Pilih satu file uji** dari perpustakaan ini. Jangan gabung dua.
2. **Buat reference** dari blok `REFERENCE`. Periksa hasilnya sebelum lanjut — komposisi salah,
   label tidak terbaca, atau jumlah objek salah = ulangi image-nya.
3. **Setting durasi** sesuai file (7–8 detik untuk sebagian besar). Lebih pendek lebih aman untuk
   video kontes, karena trap terjadi lebih cepat dan voter tidak sempat bosan.
4. **Generate** dua video pertama (gratis). Jangan langsung submit.
5. **Putar kedua video berulang**, matikan suara, tanya satu hal: *apakah pemenangnya jelas dalam
   2 detik pertama, dan apakah alasannya bisa kusebut dalam satu kalimat?*
6. **Kalau ya** → isi tag tiga kriteria, post ke X dengan caption benar, paste link, selesaikan
   voting 20 pasang.
7. **Kalau tidak** → kembali ke file uji, lihat bagian **Tuning**, kurangi atau naikkan satu tingkat.
   Generator pertama gratis; jangan habiskan empat generasi untuk ide yang sama tanpa perubahan.

## Caption X — contoh

```
Closing Time · 8s · a pour, a mirror that has to be right, and five bottle caps that become four.
Higgsfield Arena Prompt Battle
```

Empat kata wajib sudah ada, tanpa hashtag.

## Sebelum menekan submit

- [ ] Reference memuat set yang benar dan **tidak** memuat jawaban.
- [ ] Prompt menyebut durasi, kamera terkunci, dan "no camera movement, no cut".
- [ ] Ada minimal tiga klausa larangan (tidak ada gerakan lain, tidak ada duplikat, tidak ada yang berubah).
- [ ] Ada satu trap yang bisa dinilai penonton **tanpa** membaca prompt.
- [ ] Ada satu momen di 2 detik pertama yang menentukan.
- [ ] Kedua video sudah ditonton dua kali: versi bersuara dan versi tanpa suara.

## Catatan strategi

- **Isi lebih dari satu entry**, masing-masing mengisolasi satu kelas kegagalan (`02` topologi,
  `04` kausalitas, `05` teks, `09` fluida). Yang menang biasanya satu yang trap-nya paling bersih,
  bukan yang adegannya paling rumit.
- **Jangan berburu keindahan.** Prompt yang indah cenderung memaksa dua model tampil sama baiknya.
- **Satu trap, satu kalimat.** Kalau kamu tidak bisa menjelaskan trap-mu dalam satu kalimat, voter
  juga tidak bisa melihatnya.
