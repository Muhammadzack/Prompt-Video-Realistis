# 05 — Platform Pan · tipografi yang harus bertahan saat bergerak

**Menguji:** rendering teks di bawah gerak kamera, perspektif, dan pantulan sekaligus.
**Kesulitan:** ★★★☆☆ · **Durasi:** 8s · **Kamera:** pan pelan

Kenapa ini jurang: teks statis sudah bisa ditipu dengan reference. Teks yang **harus bertahan sambil
kamera bergerak** tidak bisa ditipu — setiap huruf harus diproyeksikan ulang di setiap frame, dan
pantulannya di jendela kereta harus ikut mundur dengan kecepatan yang sama, terbalik. Hitam-putih,
tanpa selera: satu model menulis GRAND CENTRAL, yang lain menulis GRND CNTRAL.

## REFERENCE

```
Photoreal still, 40mm at f/2.8, straight-on view of a tiled subway platform wall, slightly worn
white enamel letter tiles on dark cobalt blue background, real grime in the grout. Four station names
read left to right, perfectly legible, correct spelling and spacing: "GRAND CENTRAL", "MOTT HAVEN",
"BEDFORD AVE", "FULTON ST". A stainless steel strip runs beneath the tiles. At the right edge, a dark
train window at a slight angle catches a faint reflection of the wall. Fluorescent overhead light,
cool colour temperature, no people, no other text.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 40mm lens, fluorescent available light, no colour grade.
Substantial sensor noise in the shadows, 24fps motion blur. No slow motion, no stylisation.

One unbroken 8-second take: a slow, perfectly smooth lateral pan to the right along the tiled wall,
constant speed from first frame to last, no cut, no zoom, no handheld sway.

As the camera moves, the four station names slide out of frame one letter at a time. Every letter
stays sharp, correctly spelled, correctly spaced, and correctly foreshortened as it approaches the
edge of frame. No letter sprouts a duplicate, melts, blurs into a glyph, or rearranges. Tile grout
lines stay continuous and parallel. The steel strip stays continuous and reflects the pan smoothly.

In the dark train window at the right, the reflected names appear reversed and move at exactly the
same speed as the wall, staying aligned with the letter they mirror at every frame. The reflection is
dimmer, never brighter, and never drifts out of sync.

The wall does not breathe or warp. Lighting is constant. No person, no train, no door opens.

Audio: tiled-room reverb, a distant train rumble rising slightly, one rail squeal at 6s.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–2 | empat nama, ejaan benar | huruf bertambah, "BEDFROD", aksara jadi simbol acak |
| 2–5 | huruf keluar satu per satu dari tepi | teks berhenti di tempat sementara kamera jalan, atau teks ikut mengecil |
| 3–6 | pantulan di jendela bergerak sinkron, terbalik | pantulan diam, pantulan terbaca normal (tidak terbalik) |
| 6–8 | grout lurus, strip baja kontinu | dinding melengkung, ubin bergeser, muncul pintu yang tidak ada |

## Tag kriteria

1. Text rendering fidelity
2. Camera motion consistency
3. Reflection correctness

## Tuning

- **Terlalu tinggi** → kurangi jadi dua nama, hapus pantulan jendela.
- **Terlalu rendah** → tambahkan elemen yang harus **muncul** dari balik tepi dengan ejaan yang
  belum pernah terlihat, atau ganti ke teks yang bergerak sendiri (papan reklame berjalan/rol).
- **Varian** — papan harga di warung yang berputar 180°: satu sisi harga lama, sisi lain harga baru.
- **Varian realistis** — buku menu yang halaman-nya dibalik, teks harus tetap mengikuti kertas.
- **Varian ekstrem** — dua teks berlawanan arah dalam satu frame (satu di dinding, satu di kereta
  yang lewat). Hanya untuk model terkuat.
