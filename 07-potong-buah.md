# 07 — Four Wedges · topologi pemotongan

**Menguji:** apakah model bisa memecah satu objek menjadi beberapa tanpa menduplikasi massa.
**Kesulitan:** ★★★★☆ · **Durasi:** 8s · **Kamera:** terkunci, sedikit dari atas

Kenapa ini jurang: memotong adalah operasi paling sulit untuk model video karena materinya harus
**hilang dari satu tempat dan muncul di tempat lain** dalam jumlah yang sama. Kegagalan klasiknya
spektakuler dan mudah dilihat: lemon berlipat ganda, potongan melayang, potongan kembali utuh, atau
belahannya menembus pisau. Dan hitungan di akhir — satu lemon, empat potongan — tidak bisa dibantah.

## REFERENCE

```
Photoreal still, 50mm at f/4, camera slightly above tabletop, soft north window light from the left.
One whole lemon on a worn wooden cutting board, skin matte with fine pores and a small stem scar.
A plain steel chef's knife lies beside it, blade facing away, clean, no reflection flare.
A small white plate waits at the top right of frame, empty. Fine crumbs and a faint dry juice stain
on the board. Natural colour, no saturation boost. No hands, no text, no other objects.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens, available daylight, no colour grade.
Natural skin and food texture, subtle sensor noise, 24fps motion blur. No slow motion, no food-styling
gloss, no mist, no glossy commercial lighting.

Locked shot, f/4, no camera movement, no cut, 8 seconds. Begin exactly on the reference frame.

A bare right hand enters and picks up the knife by the handle. It cuts the lemon in half with one
steady downward cut; the two halves separate slightly and stay in place, cut face up, wet, with
visible pulp segments. The hand then cuts one half into two quarters, then the other half into two
quarters — four wedge-shaped pieces in total, all lying cut face up on the board at 7s.

Mass is conserved: one lemon becomes two halves, then four wedges, and never more. No wedge duplicates,
no wedge is left over, no wedge floats, no wedge passes through the knife, the board, or another
wedge. Each cut separates the piece cleanly along the blade; the blade never sinks into the board.

A small amount of juice pools on the board and does not flow uphill or vanish. The white plate stays
empty and unmoved at the top right.

The hand has five digits, one thumb, a correct grip on the handle, knuckles folding correctly.

Camera, focus, lighting and background do not change. Nothing else in frame moves.

Audio: one firm cut through rind, two lighter cuts, a soft wet sound, knife set down on wood.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–2 | tangan memegang pisau dengan benar | jari menembus gagang, pisau berubah bentuk, tangan muncul dari dalam papan |
| 2–4 | satu potong, dua belahan | lemon berlipat, belahan menembus pisau, pisau memotong udara |
| 4–7 | total empat wedge | jadi lima/enam, potongan menghilang, potongan kembali utuh |
| 5–8 | potongan diam, jus menggenang | potongan melayang, jus naik ke atas, piring terisi sendiri |

## Tag kriteria

1. Physical realism — object topology & conservation
2. Material fidelity of food
3. Hand–object interaction

## Tuning

- **Terlalu tinggi** → cukup satu potong (satu lemon → dua belahan) dan hentikan di situ.
- **Terlalu rendah** → ganti dengan bawang yang harus diiris menjadi **enam** irisan tetap (bawang
  berlapis, jadi kesalahannya jauh lebih kentara), atau wortel yang dipotong dadu sejumlah tertentu.
- **Varian** — memotong kue dan mengangkat satu potong: lubang yang tertinggal harus berbentuk persis
  seperti potongan yang diangkat.
- **Varian realistis** — mengupas jeruk dengan tangan: satu helai kulit terus-menerus, tidak putus,
  tidak bertambah panjang sendiri.
