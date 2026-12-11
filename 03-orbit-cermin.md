# 03 — The Reverse View · refleksi saat kamera mengorbit

**Menguji:** apakah model bisa menyimpan bagian dunia yang **tidak pernah terlihat langsung** oleh kamera.
**Kesulitan:** ★★★★☆ · **Durasi:** 10s · **Kamera:** orbit 90°, satu take

Kenapa ini jurang: cermin memaksa model membangun ruangan utuh dari dua arah sekaligus. Ketika kamera
berputar, cermin harus memperlihatkan **sisi belakang kamera** — ruang yang tidak pernah masuk frame
langsung. Model yang lemah akan mengisi area itu dengan sesuatu yang tidak konsisten, membekukan
refleksi, atau membuat ruangan di cermin berubah bentuk. Semua itu kelihatan sepanjang 10 detik.

## REFERENCE

```
Photoreal still, 35mm lens at f/2.8, eye level, warm late-afternoon window light from the left.
A woman in her thirties in a plain grey wool sweater stands three feet from a floor-to-ceiling mirror
wall on the right of frame, three-quarter view, holding a white ceramic cup at chest height, not yet
drinking. The mirror correctly reflects her back, her raised arm, the cup, and the far wall behind her.
Behind the camera, opposite the mirror, is an empty room: a bare wooden chair, a tall window with
white curtain, a radiator. Natural skin texture, visible pores, no makeup gloss.
No text, no logos, no second person.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 35mm lens, available light only, no colour grade, no
filters. Natural skin texture, subtle sensor noise, 24fps motion blur. No slow motion.

One unbroken take, 10 seconds: a slow, steady 90-degree orbital arc around the woman, starting from
the reference framing and ending on her left profile, camera at chest height, no cut, no zoom, smooth
gimbal move.

She raises the cup and takes one slow sip, then lowers it. That is her only action; her feet do not
move, her body does not turn to follow the camera.

Through the entire arc the mirror must stay geometrically correct. The reflected cup stays on the
opposite side of her face at every degree of the orbit. The reflected arm is the opposite arm. As the
camera swings, the mirror reveals the part of the room that stands BEHIND the camera — the bare wooden
chair, the tall window with the white curtain, the radiator — and that reflected room must remain the
same chair, window and radiator, in the same place, at the correct angle, for the whole shot. No
second reflection, no reflection that stops moving, no mirrored duplicate of her standing separately,
no reflection whose furniture changes or drifts.

Her reflection and her body stay in exact sync: same speed, same sip, same blink. She blinks twice
during the shot, at natural intervals.

Only her arm, the cup, and her eyes move. The curtain does not billow. Lighting and focus do not
change.

Audio: a small sip, wool shifting, room tone of an empty apartment.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–3 | refleksi identik dengan aslinya | refleksi dobel, refleksi adalah orang kedua |
| 3–6 | kamera mulai melihat sudut lain, refleksi ikut berubah | refleksi beku seperti poster, atau bergerak lebih lambat |
| 5–8 | cermin menampilkan kursi + jendela di belakang kamera | kursi hilang, jendela berubah, ruangan di cermin jadi lorong/koridor |
| 8–10 | profil bersih, cangkir di sisi yang benar | cangkir pindah tangan, wajah berubah orang, enam jari |

## Tag kriteria

1. Object permanence & spatial consistency
2. Reflection / optical correctness
3. Anatomical and identity stability

## Tuning

- **Terlalu tinggi** → hapus sip; cukup berdiri dan berkedip. Trap refleksi tetap utuh.
- **Terlalu rendah** → tambahkan objek kedua bergerak berlawanan arah (kucing berjalan di belakang
  kamera), sehingga refleksinya harus muncul lebih dulu daripada aslinya.
- **Varian** — dua cermin bersudut 90° (cermin sudut toko). Refleksi ganda: satu langsung, satu
  memantul dua kali. Ini level berikutnya, hanya untuk model terkuat.
- **Varian realistis** — kamera selfie: orang merekam dirinya di depan cermin dengan ponsel. Layar
  ponsel harus menampilkan apa yang dilihat kamera ponsel, bukan apa yang dilihat kamera kita.
