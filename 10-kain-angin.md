# 10 — Clothesline · simulasi kain di bawah angin konstan

**Menguji:** apakah model mensimulasikan kain atau hanya menganimasikan tekstur yang bergelombang.
**Kesulitan:** ★★★☆☆ · **Durasi:** 8s · **Kamera:** terkunci

Kenapa ini jurang: kain adalah objek yang seluruh permukaannya bergerak, sehingga tidak ada bagian
yang bisa dijadikan jangkar untuk menutupi kesalahan. Kegagalan khasnya: kain "mendidih" tanpa arah
angin, lipatan lahir dan mati di tempat, lengan baju menyatu dengan badan, penjepit tidak memegang
apa pun, dan ujung kain melewati dirinya sendiri. Mata manusia sangat peka terhadap ini karena setiap
hari melihat jemuran.

## REFERENCE

```
Photoreal still, 50mm at f/4, camera at chest height, overcast daylight, no direct sun.
A plain white linen shirt hangs on a taut steel clothesline across a bare courtyard, two wooden pegs
on the shoulders, sleeves hanging down, hem loose, faint creases and a small worn patch at the elbow.
One dark laundry basket sits on the ground below, out of focus. A low brick wall behind, dry grass.
Wind is blowing from the left: the hem already lifts slightly to the right.
Real linen weave visible, no bleach-white glow, neutral colour. No person, no text.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens, overcast available light, no colour grade.
Visible linen weave, subtle sensor noise, 24fps motion blur. No slow motion, no fabric-ad gloss.

Locked shot, f/4, no camera movement, no cut, 8 seconds. Begin exactly on the reference frame.

Wind blows steadily from the left for the whole shot, at one constant strength. The shirt moves only
because of it: the hem lifts and falls in waves that travel from the left sleeve toward the right,
folds form where the fabric is compressed and flatten out as the gust passes, and the sleeves swing
outward to the right. The fabric is continuous — one piece, no holes opening, no cloth passing through
itself, no sleeve fusing into the body, no extra fold that appears and disappears without travelling.

The two wooden pegs hold the shoulders. The clothesline stays perfectly taut and does not sag, bounce,
or move. The shirt never slides along the line, never lifts off the pegs, and never leaves the frame.

The collar and the shoulder seams stay where they are; the motion is strongest at the hem and lowest at
the pegs. Edges of the fabric are thin and correct, with no black outline and no cut-out look.

Background, focus, exposure and the laundry basket do not change. No leaves blow through frame.

Audio: steady light wind, fabric flapping in irregular gusts, faint outdoor ambience.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–2 | kain bergerak searah angin dari kiri | kain bergerak acak, atau bergerak ke kiri melawan angin |
| 2–5 | lipatan merambat, lalu hilang | lipatan lahir/mati di tempat, kain "mendidih" |
| 3–6 | lengan menjauh dari badan | lengan menyatu dengan badan, lengan ketiga muncul |
| 5–8 | dua penjepit memegang bahu, tali kencang | penjepit melayang, tali melengkung, baju bergeser di tali |
| 8 | kain utuh | kain berlubang, tepi kain jadi siluet hitam |

## Tag kriteria

1. Cloth simulation realism
2. Directional causality of wind
3. Material & edge detail

## Tuning

- **Terlalu tinggi** → ganti dengan handuk kecil di satu penjepit (satu titik jangkar, lebih mudah).
- **Terlalu rendah** → tambahkan orang yang berjalan di belakang kain (oklusi + kain sekaligus), atau
  dua helai kain berbeda berat di tali yang sama: tali harus melengkung di antara keduanya.
- **Varian realistis** — seprai besar di jendela terbuka: seluruh bidang bergerak, satu sudut terlepas
  dan harus tetap terikat di tiga sudut lain.
- **Varian ekstrem** — kain yang sedang dijemur lalu penjepitnya lepas: kain jatuh dan mendarat di
  tanah dengan lipatan yang benar.
