# 12 — Two Pendulums · dua gerak independen dengan laju berbeda

**Menguji:** apakah model bisa menjalankan dua ritme sekaligus, masing-masing dengan laju yang benar.
**Kesulitan:** ★★★★☆ · **Durasi:** 8s · **Kamera:** terkunci, simetris

Kenapa ini jurang: model video cenderung menyamakan semua gerakan dalam satu frame menjadi satu tempo.
Dua bandul dengan panjang berbeda **wajib** punya periode berbeda — bandul pendek berayun lebih cepat,
dan perbandingannya harus tetap. Kalau model menyamakan keduanya, itu langsung terlihat sebagai
"animasi", bukan fisika. Hitungannya bisa diperiksa: dalam 8 detik, bandul pendek harus menyelesaikan
tepat dua kali jumlah ayunan bandul panjang (perbandingan panjang 1:4).

## REFERENCE

```
Photoreal still, 50mm at f/4, camera dead-on, symmetric framing, soft daylight from a window at the left.
A simple dark steel lab stand on a bare concrete table holds two pendulums side by side. The left
pendulum is short: a small steel ball on a thin cord, 25cm from pivot to centre. The right pendulum is
long: the same steel ball on the same cord, 100cm from pivot to centre.
Both are currently held still, hanging straight down, cords perfectly vertical.
Backdrop is a plain pale grey wall, slightly out of focus. Visible cord fibres, faint scratches on the
concrete, one soft shadow behind each ball. No hands, no text, no other objects.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens, available daylight, no colour grade.
Fine cord and steel detail, subtle sensor noise, 24fps motion blur. No slow motion, no stylisation,
no motion graphics, no diagram lines.

Locked shot, f/4, no camera movement, no cut, 8 seconds. Begin exactly on the reference frame.

Both pendulums are released at the same instant and swing in the same plane, side by side. The short
pendulum on the left must swing twice as often as the long one on the right: for every single full
swing of the long pendulum, the short one completes exactly two full swings. Their rhythms stay
independent and constant — the two balls are almost never level with each other, and they never lock
into the same rhythm.

Each swing is a smooth, symmetric arc of constant amplitude that does not decay visibly within the
shot. The cords stay taut and straight, never bend, never slacken, never stretch, never twist. The
pivot points do not move. The balls do not pass through the stand, the table, or each other, and they
do not touch.

The two shadows on the concrete swing with their balls, always opposite the light, never in sync with
the wrong ball.

Concrete, backdrop, focus and lighting do not change. No hand enters frame. Nothing else moves.

Audio: a soft rhythmic whoosh from each ball at its own rate, one slightly higher in pitch than the
other, room tone underneath.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–2 | dua bandul lepas bersamaan, arah benar | satu bandul sudah bergerak, arah ayun berbeda bidang |
| 1–6 | rasio 2:1 bertahan | dua bandul bergerak dengan tempo sama, atau rasio berubah di tengah |
| 2–8 | amplitudo tetap | ayunan makin pelan lalu berhenti, atau makin besar sampai menyentuh stand |
| 3–8 | tali kencang lurus | tali melengkung, memanjang, atau bandul mengambang |
| 6–8 | bayangan ikut masing-masing | bayangan tertinggal, atau bayangan satu bandul di tempat salah |

## Tag kriteria

1. Physical simulation accuracy
2. Multi-motion independence
3. Object & material consistency

## Tuning

- **Terlalu tinggi** → turunkan rasio ke 1:2 (panjang 1:4 sudah ekstrem karena kuadrat periode);
  ganti satu bandul dengan objek diam sebagai jangkar visual.
- **Terlalu rendah** → tambahkan tiga bandul dengan panjang 1:2:3 (tiga tempo sekaligus), atau
  bandul yang mengayun **tegak lurus** terhadap yang lain (dua bidang, dua arah).
- **Varian realistis** — metronom di atas piano yang harus berdetak tepat 8 kali dalam 8 detik,
  sementara tangan pemain membalik satu halaman pada detak keempat. Hitungan + kejadian yang terikat.
- **Varian ekstrem** — bandul yang mengayun sementara seseorang berjalan melewatinya: okulasi,
  ritme, dan identitas sekaligus.
