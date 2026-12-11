# 08 — Three Steps · anatomi dan siklus langkah hewan

**Menguji:** anatomi hewan berkaki empat di bawah gerak, dan transisi ke posisi diam.
**Kesulitan:** ★★★★☆ · **Durasi:** 8s · **Kamera:** rendah, statis

Kenapa ini jurang: hewan tidak bisa "ditipu" dengan kompromi. Empat kaki, urutan langkah yang benar
( kaki belakang kiri → depan kiri → belakang kanan → depan kanan ), dan ekor yang bergerak sebagai
satu kesatuan. Kegagalan khasnya sangat terlihat: kaki kelima yang tumbuh, kaki yang melompat posisi,
atau kucing yang "meluncur" tanpa berjalan. Transisi ke duduk menambahkan satu tes lagi — model harus
melipat kaki belakang dengan benar, bukan menenggelamkannya.

## REFERENCE

```
Photoreal still, 50mm at f/2.2, camera at knee height on a wooden floor, soft overcast daylight from
a window at frame left. A short-haired grey tabby cat stands still, facing the camera, four paws
planted, full body visible, tail relaxed and slightly curved. Visible individual hairs, wet nose
highlight, faint dust on the floorboards, one soft contact shadow under each paw.
Nothing else in frame. No text, no person, no food bowl.
```

## VIDEO PROMPT

```
Realistic footage. Shot on a Sony FX3 with a 50mm lens at f/2.2, available daylight, no colour grade.
Individual fur detail, natural eye reflection, subtle sensor noise, 24fps motion blur. No slow motion,
no anthropomorphism, no cartoon expression.

Locked shot at knee height, no camera movement, no cut, 8 seconds. Begin exactly on the reference frame.

The cat takes exactly three slow steps toward the camera — three footfalls, not two, not four — in a
correct four-legged walk: each paw lifts, swings forward, and lands flat, and no more than two paws are
off the floor at any moment. It always has four legs. Legs never appear, disappear, cross through the
body, or teleport between positions. The body advances with the paws; it never slides.

At 6s it stops, lowers its hindquarters, folds its back legs under itself, and sits, front legs
straight, tail curling around one side. The transition folds the joints; nothing sinks into the floor
and no limb is left standing.

The head turns slightly to the left at 2s and back at 4s. It blinks once at 5s. Otherwise the ears and
whiskers move only with the steps.

Floor, lighting and background do not change. Contact shadows follow each paw and stay under it.

Audio: three soft paw thumps on wood, a quiet room, one short exhale at the sit.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–3 | tiga langkah, empat kaki | lima kaki, kaki hilang, kaki melayang tanpa menyentuh lantai |
| 2–6 | badan bergerak bersama kaki | badan meluncur, kaki jalan di tempat, kucing mengambang |
| 5–7 | duduk dengan kaki belakang terlipat | kaki belakang menembus lantai, tersisa satu kaki berdiri |
| 7–8 | diam, ekor melingkar | ekor berayun terus, bulu berubah pola, wajah berubah |

## Tag kriteria

1. Anatomical correctness
2. Motion & gait realism
3. Material detail (fur, contact shadows)

## Tuning

- **Terlalu tinggi** → hapus gerakan duduk, sisakan tiga langkah saja.
- **Terlalu rendah** → tambahkan lompatan kecil ke kursi (fisika lompat + pendaratan + empat kaki
  menapak) atau ganti ke kuda yang berlari (siklus gallop jauh lebih sulit).
- **Varian realistis** — anjing menggoyangkan badan setelah basah: bulu dan air harus konsisten.
- **Varian ekstrem** — kucing berjalan di atas pagar sempit: keempat kaki harus di garis yang sama,
  tidak ada yang melewati sisi pagar.
