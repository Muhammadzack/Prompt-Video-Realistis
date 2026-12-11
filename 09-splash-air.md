# 09 — One Stone · tegangan permukaan, mahkota cipratan, riak

**Menguji:** dinamika fluida yang benar-benar mengikuti fisika, bukan tekstur air yang digambar.
**Kesulitan:** ★★★★☆ · **Durasi:** 7s · **Kamera:** terkunci, sedikit di atas permukaan

Kenapa ini jurang: air adalah tempat model paling sering "berbohong". Riak muncul tanpa sumber, riak
mengalir ke dalam bukan ke luar, cipratan tidak kembali turun, permukaan air bergetar tanpa sebab, dan
pantulan di permukaan bergerak lebih lambat dari benda di atasnya. Semua itu bisa dinilai penonton
dalam satu detik karena setiap orang pernah melihat batu jatuh ke air.

## REFERENCE

```
Photoreal still, 50mm at f/4, camera 15cm above water level and slightly tilted down.
A shallow white ceramic bowl filled to two centimetres below the rim with clear still water, on a dark
stone counter. A grey pebble, dry, about 2cm wide, sits on the counter beside the bowl.
A tiny paper boat rests on the water on the far side of the bowl. The ceiling window is reflected in
the water as one soft bright rectangle. Dry water ring on the ceramic just above the current level.
No hands, no text, water surface perfectly flat.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens, available daylight from a ceiling window, no
colour grade. Fine water detail, subtle sensor noise, 24fps motion blur. No slow motion, no
stylisation, no macro-magic sparkle.

Locked shot, f/4, no camera movement, no cut, 7 seconds. Begin exactly on the reference frame.

At 1s the pebble falls into the water and disappears below the surface. Exactly one impact: one
circular crown splash rises at the entry point, throws a ring of small droplets outward, and those
same droplets fall back into the bowl — no new droplets appear afterwards. The stone does not bounce
out, does not float, does not reappear.

Concentric ripples travel outward from the impact point, away from the centre, in expanding circles
that weaken as they widen and reflect once off the inner ceramic wall. The ripples never travel
inward, never restart, and never multiply into a different pattern.

The reflection of the ceiling window on the surface breaks at the impact, then reassembles as the
surface settles; the reflection of the pebble never appears. The paper boat bobs up and down once or
twice with the passing ripples but does not drift, does not sink, and does not rotate.

Water level rises slightly from the pebble's volume and stays below the rim; nothing spills. The dry
ring on the ceramic above the level does not get wet.

Camera, focus, lighting and counter do not change. No hands enter frame.

Audio: one clear plop, then small ripple lapping against ceramic settling into silence.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–1 | batu jatuh, satu dampak | batu memantul keluar, dua cipratan, batu tenggelam tanpa riak |
| 1–3 | mahkota naik lalu jatuh kembali | cipratan melayang terus, butir bertambah, mahkota tidak turun |
| 2–6 | riak keluar, melemah, memantul sekali | riak ke dalam, riak berhenti lalu muncul lagi, pola acak |
| 4–7 | perahu bergoyang, tidak bergerak | perahu meluncur, tenggelam, atau hilang |
| 5–7 | permukaan tenang, pantulan utuh | air bergetar terus tanpa sebab, pantulan bergeser |

## Tag kriteria

1. Fluid dynamics & surface tension
2. Causality of ripple propagation
3. Reflection and material realism

## Tuning

- **Terlalu tinggi** → buang mahkota cipratan; cukup riak + perahu.
- **Terlalu rendah** → ganti dengan **tetes** air yang jatuh ke permukaan dan menghasilkan tepat satu
  riak lingkaran per tetes (tiga tetes, tiga riak — hitungan + fluida sekaligus).
- **Varian** — susu dituang ke kopi hitam: pola pencampuran harus satu arah, tidak kembali jernih.
- **Varian ekstrem** — dua batu dijatuhkan pada waktu berbeda: dua set riak bertemu dan **saling
  melewati**, bukan saling menghapus.
