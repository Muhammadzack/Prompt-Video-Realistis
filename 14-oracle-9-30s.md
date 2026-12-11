# 14 — ORACLE-9 · The Last Signal (30 detik, v3)

Revisi ini hanya mengubah dua hal: identitas wajah dan fisika kartrid. Tiga gerakan, perilaku mikro,
dan satu trap utama tetap.

## Apa yang berubah

| Bagian | v2 | v3 | Alasan |
|---|---|---|---|
| Wajah | dianimasikan dari reference vektor | wajah ditetapkan dulu sebagai potret fotoreal, lalu dipakai sebagai reference | reference vektor tidak membawa geometri wajah; model harus mengarang wajah sambil bergerak, dan identitas hanyut |
| Wajah | "android", "pores", kulit penuh tekstur | "humanlike", bentuk wajah konkret, asimetri, tanpa retouch | kata "android" memicu wajah plastik; asimetri membuat wajah terasa nyata |
| Kamera berakhir | profil | tiga perempat | identitas paling diuji saat wajah terlihat; profil membuang sebagian besar wajah |
| Kartrid | kartrid yang sama dicabut lalu dipasang lagi | kartrid rusak diletakkan di lantai, kartrid utuh dari saku | v2 tidak masuk akal secara cerita; sekarang setiap objek punya tempat yang jelas |
| Tab kunci | "tidak bergerak sebelum jempol" | tab pegas: turun saat ditekan, naik ke alur dengan klik | gerak yang bisa dilihat dua kali, dengan sebab yang jelas |
| Kunci soket | tidak ada | alur (notch) harus sejajar dengan ridge sebelum masuk | konektor berkunci nyata; kartrid tidak bisa masuk dengan orientasi salah |
| Kabel | tidak ada | kabel menggantung karena beratnya, berhenti di tepi panel | kabel yang melayang adalah salah satu kegagalan paling mudah dilihat |

## Bagian 1 — Identitas wajah

Masalah utamanya: gambar ORACLE-9 memberi rambut, warna, halo, dan kerah, tapi tidak memberi bentuk wajah.
Bentuk wajah harus dibuat di tahap pertama, lalu dikunci. Kalau tidak, model membuat wajah baru di setiap
generasi.

### 1a. Potret (image model)

```
Photoreal portrait, ARRI Alexa 35, 50mm, f/2.8, soft key from the left, dim amber practical behind the
right shoulder. Head and shoulders, three-quarter view turned 30 degrees toward the camera's right,
eyes at camera height.

A woman in her mid-thirties with a humanlike face: defined but soft jawline, straight nose with a
slightly wider bridge, medium-full lips resting closed, thick brows that are a little uneven, eyes set
moderately wide. Faint lines at the outer corners of the eyes, a small mole on the left jaw, slight
asymmetry in the smile muscles. Skin in a natural tone with slight oil on the forehead, visible pores,
fine vellus hair, no makeup, no retouching.

Hair: short teal bob, straight, ends at the jaw, soft undercut at the nape, a few strands out of place.
Eyes: cyan irises with a dark limbal ring and natural wet catchlights, moist lower lash line, no glow.
Two faint mechanical seams, thin and darker, following the hairline above each temple, barely visible.
Uniform: dark navy technical collar with a narrow cyan V-shaped edge, slightly wet at the shoulders.
A thin pale cyan ring, 12 cm across, hovers 3 cm above the crown, tilted five degrees, casting a faint
sheen on the top of the hair only.

Expression: tired, intelligent, lips closed, eyes steady. Plain dark background. No text.
```

Periksa potret sebelum dipakai: wajah harus terlihat seperti orang nyata, simetri tidak sempurna, mole di
rahang terlihat, dan seam hampir tak terlihat. Kalau wajah terlalu rapi, generasi ulang; jangan lanjut.

### 1b. Cara memakainya di video

- Pakai potret itu sebagai reference utama. Kalau platform punya seed, simpan seed potret dan pakai ulang
  untuk setiap generasi ORACLE-9.
- Kalau platform mengizinkan dua reference, tambahkan potret kedua dengan wajah yang sama dari sudut depan.
- Lensa tetap 50mm. Jangan lebih lebar: lensa lebar mengubah proporsi wajah saat kamera mendekat.
- Kamera berakhir di tiga perempat, dengan wajah cukup besar di frame (sekitar seperlima tinggi frame) selama
  5 detik terakhir.

## Bagian 2 — Fisika kartrid

Setiap gerak kartrid harus punya penyebab yang terlihat. Empat aturan:

1. **Objek yang diletakkan tetap di tempatnya.** Kartrid rusak direbahkan di alur dasar panel, bersandar ke
   tepi, dan tidak pernah disentuh lagi.
2. **Konektor berkunci.** Kartrid hanya bisa masuk kalau alurnya sejajar dengan ridge di soket.
3. **Tab adalah pegas.** Ditekan jempol ke bawah 2 mm, kartrid lewat, lalu tab naik kembali ke alur dengan klik.
4. **Kabel punya berat.** Ia menggantung sebagai lengkung, berayun sekali, lalu diam. Tidak boleh melayang.

Jumlah objek di adegan: satu kartrid rusak di lantai, satu kartrid utuh di tangan lalu di soket, satu kabel,
satu tab, satu panel.

## VIDEO PROMPT — 30 detik

```
Photoreal live action. ARRI Alexa 35, 50mm, T2.8, 16:9, 24fps. Natural motion blur, real skin texture,
fine sensor grain. Available light only: amber emergency lamp from the far left, cool daylight through the
ceiling gap. No colour grade, no bloom, no lens flare.

One continuous take, 30 seconds, one camera move: a slow steady arc from behind her left shoulder to a
three-quarter view of her face. Constant speed, no zoom, no handheld sway, no cut.

Identity: the woman is the person in the reference portrait. Same face shape, same eye spacing, same nose
and lips, same mole on the left jaw, same two faint seams above the temples, same teal bob with the undercut.
Her face does not change shape, age, skin tone or lighting between frames. Her irises are the cyan of the
reference, natural, with a dark limbal ring. Five fingers on each hand. A thin pale cyan ring, 12 cm across,
hovers 3 cm above her crown, tilted five degrees; it is one continuous ring for the whole shot.

Setting: a relay station at night. Rain falls through one broken ceiling panel in a single shaft; the floor
is dry outside that band. Wet metal reflects the amber lamp. A dormant relay terminal with an open panel at
its base, and a large window onto a stormy mountain wall.

0-10s. She walks through the rain shaft toward the terminal. Her eyes drop to the floor before her feet step.
Two blinks, at 3s and at 7s. Rain beads on her shoulders and runs toward her elbows. Her footsteps leave dark
prints on the wet floor that fade over four seconds.

10-18s. She kneels on her right knee and reaches into the open panel.
- The cracked cartridge sits in the socket. A short coiled cable runs from its rear port to a plug on the
  panel. She pulls the plug; the cable drops into a slack curve, swings once, and comes to rest against the
  panel edge.
- She draws the cartridge straight out along its own axis. It does not tilt, twist or swing. Its weight pulls
  her hand down slightly and her forearm takes the load.
- She lays it on its side in the recess at the base of the panel, against the stop. It does not roll. From
  this moment it stays exactly where it lies. No one touches it again.

18-24s. From her thigh pocket she draws the second cartridge: intact, the same shape, one notch on its
connector end and one light stripe along its body. The pocket fabric folds and settles behind it.
- One drop of rain lands on top of the cartridge, runs sideways along the curve and falls off its lower edge,
  straight down past her fingers. One drop, one fall.
- She turns the cartridge by its body until the notch lines up with the ridge in the socket. It does not enter
  while the notch is misaligned.
- She pushes. The cartridge slides about 2 cm and stops against the locking tab, a small spring-loaded steel
  latch.
- Her left thumb presses the tab down by 2 mm. Only after the tab is down does the cartridge slide past it.
- The groove on the cartridge reaches the tab; the spring returns the tab up into the groove. One metallic click.
- Her right hand seats the cartridge flush. Nothing moves after the click.

24-30s. The terminal's cyan indicator comes on only after the click, and the light spreads across her wet
fingers, her face and her collar. The amber lamp does not change colour; it weakens beside the cyan. In the
window glass her reflection takes the same cyan at the same moment.
- She exhales and her shoulders drop about 2 cm. The camera arc completes on her three-quarter face, eyes
  steady. She whispers: "Signal restored." Her mouth closes almost fully. No smile. No blink on the last word.
- Hold on her face for the final two seconds.

Physical rules, for the whole shot:
- A cylinder laid on the floor stays where it was laid. The cracked cartridge never moves after that.
- The cable hangs under gravity. It never floats, never passes through the panel, never stretches.
- The tab moves only when the thumb touches it, and it springs back only after the groove passes.
- Rain follows gravity. Droplets never move upward or pass through solid objects.
- Objects never teleport, duplicate or merge. Count: one cracked cartridge on the floor, one intact cartridge
  in her hand, then in the socket.

Audio: rain on metal, distant thunder, wet footsteps, cloth on metal, the hinge, the cable slapping the panel,
the tab's tick, the locking click, a faint electrical rise, the whispered line. No music.
```

## Tanda gagal

| Detik | Harusnya | Gagal khas |
|---|---|---|
| 0–3 | wajah sama dengan potret; hujan hanya di satu berkas | bentuk rahang berubah, hujan di seluruh ruangan |
| 8–10 | mole di rahang terlihat, wajah tetap satu orang | mole hilang, wajah menjadi orang lain |
| 10–14 | kabel jatuh dalam lengkung, berhenti di tepi panel | kabel melayang, menembus panel, kartrid menggelinding |
| 14–18 | kartrid rusak diam di alur panel | kartrid rusak hilang, dobel, atau bergerak sendiri |
| 18–21 | alur sejajar ridge sebelum kartrid masuk | kartrid masuk tanpa sejajar, menembus tab |
| 21–24 | tab turun 2 mm, kartrid lewat, tab naik dengan klik | tab tidak bergerak, kartrid lewat tab, tab turun sendiri |
| 24–27 | cyan menyala setelah klik; refleksi di kaca sinkron | cyan menyala sebelum klik, refleksi tertinggal |
| 27–30 | wajah tiga perempat, lima jari, tanpa senyum | jari enam, wajah berubah, senyum dramatis |

## Tuning

- **Wajah masih hanyut** → kurangi lengkung kamera jadi sekitar 40 derajat, dan letakkan lampu amber di kiri
  sehingga separuh wajah jatuh dalam bayangan sampai detik 24. Cara ini dipakai sinematografer sungguhan
  untuk mengurangi beban identitas; wajah penuh baru terlihat di 24–30 detik.
- **Kartrid masih rusak** → buang kabel: langkah paling banyak gerak kecil. Hapus juga kartrid rusak dari
  lantai dan biarkan panel kosong di awal. Satu objek lebih sedikit, satu kegagalan lebih sedikit.
- **Dua klip disambung** → potong di akhir gerak 10–18 (kartrid rusak sudah di lantai) dan di akhir 18–24
  (kartrid sudah masuk). Pakai potret yang sama dan seed yang sama di setiap potongan.
- **Hasil masih datar** → tambahkan satu kedipan di detik 22 dan satu tarikan napas yang terlihat di kerah.
  Tambah perilaku, bukan peristiwa.

Catatan jujur: hasil wajah dan fisika bergantung pada model yang dipakai. Dokumen ini membuat setiap
kegagalan bisa dicek, tapi tidak menjamin model akan lulus semuanya.
