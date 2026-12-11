# Ide Bank — 40 edge case, satu baris masing-masing

Setiap baris adalah kandidat uji. Formatnya: **adegan** → **yang diperiksa**. Ambil satu, lalu bangun
prompt lengkapnya dengan template di `00-prinsip.md`.

## Fisika benda kaku
1. Kaleng jatuh dari meja dan menggelinding → jumlah putaran sebelum berhenti, arah putaran sesuai arah lemparan.
2. Tinju membuka bungkus plastik → bungkus melar, tidak menembus jari.
3. Batu bata disusun lima tingkat → kerataan, tidak ada bata melayang.
4. Kunci dimasukkan ke lubang dan diputar → kunci masuk sepenuhnya sebelum berputar.
5. Gelas ditumpuk → tumpukan bertambah satu, tidak pernah jadi dua tumpukan.
6. Kelereng di lintasan berbelok → bola tidak keluar jalur di tikungan.

## Fluida
7. Susu dituang ke kopi → pola pencampuran satu arah, tidak kembali jernih.
8. Madu dituang → benang madu terus-menerus, tidak putus, tidak menetes terpisah.
9. Cangkir dimiringkan sampai tumpah → tepat satu aliran, tidak meluap dari dua sisi.
10. Uap di atas gelas panas → asap naik satu arah dan hilang di ketinggian yang sama.
11. Air di gelas diputar lalu berhenti → pusaran melambat ke satu arah, tidak berbalik.
12. Hujan menetes ke talang → tetes jatuh tepat di talang, tidak ke lantai.

## Topologi
13. Tali sepatu diikat → dua kuping simpul, tidak lebih.
14. Kain dilipat dua kali → jumlah lapisan empat, lipatan lurus.
15. Kertas disobek jadi dua → tepi sobek tidak menyatu kembali.
16. Buku dibuka tiga halaman → jumlah halaman yang dibalik tepat tiga.
17. Sarung tangan dikenakan → lima jari, arah benar.
18. Kaus kaki dilipat → dua ujung bertemu, kaus kaki tidak mengecil.

## Manusia & tubuh
19. Orang memutar kepala 90° tanpa memutar badan → leher, tidak ada wajah kedua.
20. Orang berjalan menaiki tangga → jumlah langkah empat, kaki bergantian.
21. Tangan memutar kenop pintu → kenop dan pintu bergerak bersama.
22. Orang mengedip tiga kali → hitungan kelopak mata.
23. Orang meniup lilin → api mati, asap satu, lilin tidak bergeser.
24. Dua tangan bertepuk tiga kali → hitungan tepukan, tidak ada tangan kelima.

## Hewan
25. Kucing melompat ke kursi → empat kaki mendarat, kursi tidak bergeser.
26. Burung hinggap di ranting → ranting melengkung sekali, burung tidak bergeser.
27. Anjing menggoyang ekor → ekor bergerak, badan diam.
28. Ikan berenang berbalik arah → satu tubuh, ekor mengikuti, tidak ada ikan ganda.

## Cahaya & optik
29. Bayangan tangan mengikuti tangan persis → arah dan jumlah jari.
30. Cahaya lilin menerangi wajah yang mendekat → intensitas naik, tidak melebar berlebihan.
31. Sendok di dalam gelas air pembiasan → garis lurus tersambung, tidak patah dua kali absurd.
32. Kacamata tentang orang → refleksi di lensa harus benda yang ada di belakang, bukan layar.

## Teks & grafis
33. Papan nama toko dibaca dari samping → huruf tetap terbaca, perspektif benar.
34. Buku menu dibalik halaman → teks ikut kertas.
35. Kalender dengan tanggal yang dilingkari → angka tetap.
36. Nomor rumah saat kamera mendekat → angka tidak berubah.

## Material
37. Kayu dibasahi air → warna gelap menyebar dari titik basah.
38. Kertas dilipat dan disobek → serat di tepi sobekan.
39. Roti dipotong → remah jatuh satu arah.
40. Cermin berembun disentuh jari → jejak jari mengikuti bentuk jari, tidak hilang.

## Uji besok, bukan hari ini

Beberapa ide di atas terlalu gampang untuk model kelas atas. Cara menaikkannya selalu sama:

- tambah **hitungan** (bukan "sebuah", tapi "tepat empat, lalu tinggal tiga"),
- tambah **rujukan kedua** (cermin, bayangan, pantulan, jendela),
- tambah **kekekalan sedetik setelah aksi** (berhenti di akhir, kamera tidak bergerak, tidak ada yang
  menyusul gerakan),
- tambah satu **larangan** ("tidak ada gerakan lain"), karena model akan selalu mengisinya.
