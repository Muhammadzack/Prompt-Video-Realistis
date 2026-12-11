# 13 — Relay Kepler-4 · empat karakter, empat aksesori, satu teks

**Menguji:** apakah model mempertahankan identitas empat karakter dari reference, lengkap dengan aksesori
yang menjadi ciri masing-masing, dan teks di dinding tetap terbaca.
**Kesulitan:** ★★★☆☆ · **Durasi:** 7s · **Kamera:** terkunci, medium wide

Kenapa ini jurang: reference ini berisi empat wajah berbeda dengan aksesori yang mudah hilang: monokel
hijau Mongoose-7, antena Vesper, kacamata di dahi Kiln, dan halo Oracle-9. Model yang lemah akan
menggabungkan wajah, memindahkan kacamata ke mata, menurunkan halo ke kepala, atau menambah antena.
Teks "RELAY 03 OFFLINE" di latar juga mudah rusak. Semuanya terlihat dalam satu frame.

## REFERENCE

Gunakan gambar FISSURE (empat karakter di depan lingkaran hijau) sebagai reference utama.
Gambar ini sudah lengkap, jadi uji ini tidak mengandalkan reference kosong seperti file lain.
Tambahkan juga satu reference kedua jika platform mengizinkan: lingkaran dan latar hijau saja, tanpa karakter.

Catatan: kontes mensyaratkan minimal satu reference. Gambar ini memenuhinya.

## VIDEO PROMPT

```
Stylised animation, locked shot, flat vector illustration style matching the reference exactly: same
line weight, same flat shading, same glow. No photorealism, no 3D rendering, no painterly texture.
Locked medium wide shot, no camera movement, no cut, 7 seconds. Begin exactly on the reference frame.

Four characters stand in a row in front of the green circular relay emblem, left to right: MONGOOSE-7
(blue hair, green monocle over the eye on the viewer's left, which is the character's right eye), VESPER (lavender hair, two antennae), KILN (orange hair,
goggles pushed up on the forehead), ORACLE-9 (teal hair, a single glowing halo above the head).

At 1s MONGOOSE-7 raises a hand slightly, then lowers it. At 3s VESPER tilts her head once to the right
and back. At 5s KILN pulls the goggles down over his eyes, then pushes them back up onto his forehead
by 6.5s. ORACLE-9 does not move; her halo stays one ring, floating above her head, the whole shot.

The monocle stays on MONGOOSE-7's right eye (viewer's left) and its green lens reflects the relay lights, unchanged. The
antennae stay two. The goggles stay on the forehead except during 5–6.5s, and at 6.5s they return to the
forehead, not the eyes. Each character keeps its own hair colour, outfit colour and collar V.

The back wall text stays legible and unchanged for the whole shot: "KEPLER-4 // RELAY STATION",
"DEWAN AGEN · SIKLUS 07", "RELAY 03 OFFLINE", and the clock "22:41:07". The three relay switches on the
left keep their state: RELAY 01 and RELAY 02 lit, RELAY 03 dark. No switch changes state.

Background circle and lines stay still. No particle appears or disappears except the faint dust that
drifts at constant speed.

Audio: a soft electronic hum, one low relay click at 3s, a faint chime at 6s.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–1 | empat karakter, masing-masing dengan aksesorinya | karakter kelima, dua karakter menyatu, monokel berpindah mata |
| 1–3 | gerak kecil, aksesori tetap di tempat | antena jadi tiga/satu, halo jatuh ke kepala |
| 4–6.5 | kacamata turun ke mata lalu naik ke dahi | kacamata menempel di mata permanen, atau hilang |
| 5–7 | teks dan saklar tidak berubah | teks berubah ejaan, RELAY 03 menyala, angka jam bergerak tidak wajar |
| 0–7 | gaya vektor sama dengan reference | gaya berubah jadi realistis atau 3D |

## Tag kriteria

1. Character identity & accessory consistency
2. Object and count permanence
3. Text rendering fidelity

## Tuning

- **Terlalu tinggi** (dua-duanya merusak wajah) → hapus gerakan kacamata dan antena; sisakan halo dan
  monokel, yang diam.
- **Terlalu rendah** (dua-duanya bagus) → minta KILN menutup kacamata dengan kedua tangan lalu membukanya
  dengan kacamata di tempat yang sama, dan minta teks RELAY 03 berubah dengan tepat satu huruf.
- **Varian** — hanya ORACLE-9 dan halonya dalam close-up, lalu kamera mendekat ke halo: cincin harus
  tetap utuh, tidak pecah jadi dua lingkaran.
- Catatan gaya: reference ini bergaya vektor. Blok `REALISM LOCK` di `00-prinsip.md` tidak cocok dengan
  reference ini. Jangan dipakai di uji ini.
