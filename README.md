# Prompt Video Realistis

Perpustakaan prompt untuk video AI **realistis** — footage yang seharusnya tidak bisa dibedakan
dari rekaman kamera asli. Setiap file adalah satu uji: satu jenis kegagalan yang paling sering
diperlihatkan model video.

Semua prompt bekerja di model apa pun (Sora, Veo, Kling, Seedance, Wan, Hailuo, HappyHorse, Runway).
Dibuat untuk kontes seperti Higgsfield Arena Prompt Battle — di mana prompt dinilai dari seberapa
jelas satu model mengalahkan model lain — tetapi berguna juga untuk produksi biasa: prompt ini
adalah cara tercepat melihat batas nyata sebuah model sebelum kamu memakainya untuk kerja serius.

## Cara pakai

1. Baca `00-prinsip.md` dulu. Lima menit. Semua yang lain bergantung pada itu.
2. Pilih satu file uji.
3. Buat reference dari blok `REFERENCE` (image model), lalu tempel blok `VIDEO PROMPT` (video model).
4. Bandingkan hasil dua model memakai tabel **Tanda gagal** di file itu.
5. Kalau tidak ada jurang di antara keduanya, pakai bagian **Tuning** di bawah file.

## Isi

| File | Edge case yang diuji | Kesulitan |
|---|---|---|
| `01-cairan-cermin.md` | cairan + refleksi cermin + hitungan + tangan, sekaligus | ★★★★★ |
| `02-simpul.md` | topologi simpul tali — over-under yang benar | ★★★★★ |
| `03-orbit-cermin.md` | refleksi yang berubah benar saat kamera mengorbit | ★★★★☆ |
| `04-rantai-domino.md` | hitungan + kontak satu-lawan-satu + sebab-akibat | ★★★☆☆ |
| `05-teks-bergerak.md` | tipografi bertahan saat kamera pan + terpantul | ★★★☆☆ |
| `06-jahit-benang.md` | motorik halus — benang masuk lubang jarum | ★★★★★ |
| `07-potong-buah.md` | topologi potong — satu objek jadi N, tidak terduplikasi | ★★★★☆ |
| `08-gaits-hewan.md` | anatomi & siklus langkah hewan berkaki empat | ★★★★☆ |
| `09-splash-air.md` | tegangan permukaan, mahkota cipratan, riak | ★★★★☆ |
| `10-kain-angin.md` | simulasi kain & lipatan di bawah angin konstan | ★★★☆☆ |
| `11-oklusi-pilar.md` | object permanence saat objek tertutup | ★★★☆☆ |
| `12-dua-gerak.md` | dua gerak independen dengan laju berbeda | ★★★★☆ |
| `13-fissure-karakter.md` | empat karakter dari reference FISSURE: identitas, aksesori, teks | ★★★☆☆ |
| `14-oracle-9-30s.md` | ORACLE-9, 30 detik: satu trap, penuh perilaku mikro | ★★★★☆ |
| `15-fissure-sabotage.md` | empat agen, sabotage Relay 03, empat shot + twist benda | ★★★★★ |
| `16-fissure-runtime-45-90.md` | versi runtime 45–90 detik: sepuluh shot, enam invarian, twist yang butuh hitungan | ★★★★★ |
| `hidup-30-detik.md` | teknik membuat klip panjang terasa hidup, bukan sekadar benar | — |
| `90-ide-bank.md` | 40 edge case lain, satu baris masing-masing | — |
| `99-submit-checklist.md` | aturan submit kontes, langkah demi langkah | — |

## Tiga aturan yang tidak boleh dilanggar

1. **Satu entry, satu uji.** Dua ide yang tidak saling mengunci membuat voter menebak → vote pecah.
2. **Wajib ada reference.** Reference menentukan set dan cahaya; ia tidak boleh membocorkan jawaban.
3. **Kalau keunggulannya tidak kelihatan dalam 2 detik pertama, prompt itu belum selesai.**
