# 15 — FISSURE · Relay 03 (30–45 detik, empat shot, satu twist yang bisa dilihat)

Empat penugasan, satu sabotir. Referensi karakter: `13-fissure-karakter.md`.

## Twist-nya harus bisa dipotret, bukan diakui

Plot twist dalam video AI tidak bisa berupa pengakuan, perubahan ekspresi, atau kesadaran yang menyala
di wajah tokoh — model tidak bisa memainkan itu. Twist harus berupa **satu fakta fisik yang sudah ada
di frame pertama dan hanya dipahami di frame terakhir.**

Twist yang dipakai di sini:

> Sabotirnya memakai potongan kecil selubung baja dari ujung kabel yang ia potong.
> Benda itu ada di ibu jari kirinya **sejak detik pertama**, dan penonton baru menyadarinya di detik ke-38.

Kenapa ini bekerja:

- **Satu pandangan.** Penonton tinggal melihat ibu jari. Tidak perlu membaca apa pun.
- **Bisa diputar ulang.** Semua orang bisa kembali ke detik keempat dan melihat kilauan kecil itu.
- **Kegagalan model justru menguatkan.** Prompt ini meminta benda kecil bertahan di satu tempat selama
  40 detik — hal yang paling sulit untuk model, dan justru itu inti teka-tekinya.
- **Tersangka palsu kuat.** Vesper menuduh Kiln dengan bukti yang masuk akal (jumlah kumparan kurang
  satu). Penonton ikut tertipu, dan itu yang membuat twist terasa sebagai twist.

Pemeran sabotir: **ORACLE-9**. Ia satu-satunya yang tidak menyentuh peralatan sepanjang adegan.

## Bentuk produksi: empat shot, bukan satu take

40 detik dengan empat wajah, empat pasang tangan, dan satu twist tidak akan berhasil dalam satu
panggilan. Pecah jadi empat shot, masing-masing mandiri, lalu sambung. Setiap shot punya satu trap.

Kalau platformmu hanya menerima satu prompt, lihat bagian **Versi satu take** di bawah.

## Rencana render & sambung (empat shot, plus satu insert)

Jawaban singkat untuk "render lima lalu edit, atau langsung": **render terpisah, lalu sambung.**
Satu prompt 40 detik menghabiskan seluruh kuota untuk satu percobaan, dan kegagalannya menimpa
seluruh cerita. Empat shot memberi empat kesempatan memilih hasil terbaik per bagian.

**Urutan render — bukan urut cerita.** Kerjakan yang memikul twist lebih dulu, karena kalau gagal,
seluruh entry harus diganti rencananya sebelum kuota habis.

| Urutan | Shot | Kenapa didahulukan |
|---|---|---|
| 1 | SHOT 4 (makro ibu jari) | kalau selubung tidak bisa bertahan di ibu jari, twist ganti ke gelang/pita — murah sekarang, mahal nanti |
| 2 | SHOT 2 (pencarian) | memuat dua trap sekaligus: selubung hilang dari kabel + hadir di ibu jari |
| 3 | SHOT 1 (masuk & sayembara) | teks layar; paling mudah diulang tanpa banyak biaya |
| 4 | SHOT 3 (tuduhan) | dua wajah + dialog; paling rapuh, tapi tanpa dia cerita tetap jalan |
| 5 | INSERT 2s (opsional) | hanya kalau penonton belum pernah melihat ujung kabel yang kosong |

**Sambung dengan tangan, bukan dengan harapan.** Jangan minta model menyambung dua shot. Potong di
titik di mana gerakan menutupi potongan:

- Shot 1 → 2: potong saat kamera melewati sisi rak (tepi rack menutup setengah frame).
- Shot 2 → 3: potong pada ketukan tester di kabel.
- Shot 3 → 4: potong saat tangan ORACLE-9 bergerak ke depan lensa.

**Kunci kontinuitas.** Ambil frame terakhir shot sebelumnya, simpan sebagai gambar, lalu pakai sebagai
reference shot berikutnya (bukan sebagai frame pertama — mulai shot baru beberapa detik setelah kondisi itu,
supaya model tidak membeku). Wardrobe, kadar basah, dan arah cahaya menjadi sama di semua shot.

**Audio satu lapis.** Buang audio tiap klip. Pakai satu lapis hum server yang mengalir di bawah seluruh
40 detik, tempel klik/pintu/langkah sebagai titik. Sambungan jadi tidak terdengar.

**Untuk submit:** satu file 40 detik, 16:9, 24fps, tanpa judul dan tanpa teks tambahan. Kalau kadar
grain dan warna beda antar shot, satu pass kecil (grain + sedikit lift pada hitam) menyamakannya lebih
banyak daripada menulis ulang prompt.

## Reference — tiga aset

1. **Lineup fotoreal empat agen** (wajib). Satu gambar, empat wajah, latar dan cahaya sama.

```
Photoreal character lineup, ARRI Alexa 35, 50mm, f/4, flat even light, plain dark grey background.
Four head-and-shoulders portraits in a row, all facing camera, same scale, same light, no overlap.
Left to right:
1. MONGOOSE-7 — man, late twenties, dark blue hair, a green monocle lens over his right eye, narrow
   jaw, close-trimmed stubble, navy collar with a lime V edge. Analytical, watchful, mouth closed.
2. VESPER — woman, early thirties, lavender hair in a blunt bob, two small antennae rising from the
   crown, wide-set eyes, calm diplomatic expression, navy collar with a violet V edge.
3. KILN — man, early thirties, orange hair, dark goggles pushed up on his forehead, broader jaw, small
   burn scar on one cheekbone, navy collar with an orange V edge. Blunt, impatient.
4. ORACLE-9 — woman, mid-thirties, short teal bob with an undercut, cyan irises, faint seams along the
   temples, navy collar with a cyan V edge, a thin pale cyan ring hovering 3 cm above her crown.
   Tired, intelligent, unreadable. On her left thumb, a small steel collar about 3 cm across.
All four: real human skin, visible pores, no retouching, no cartoon rendering, no text.
```

2. **Makro selubung baja** (wajib kalau platform menerima lebih dari satu reference).

```
Extreme macro photograph, 100mm, f/4. A small dull steel collar, a ring 3 cm across with a shallow
groove on its inner face, worn on a human left thumb. Slight wear on the outer edge, one fingerprint.
Plain dark background, hard side light. No text.
```

3. **Ujung kabel yang dipotong** (opsional).

```
Extreme macro photograph, 100mm, f/4. A cut end of a thick braided power cable: bare copper strands
exposed, insulation sliced cleanly, and a small steel collar clearly MISSING from the end, leaving a
bare groove. Dull steel, dust, one loose strand. Plain dark background.
```

## STYLE — tempel di awal setiap shot

```
Photoreal live action. ARRI Alexa 35, 40mm, T2.8, 16:9, 24fps. Available light only: cold cyan LED rows
along the server racks, one amber emergency strip at floor level. Real skin texture with visible pores,
fine sensor grain, natural motion blur. No colour grade, no bloom, no lens flare, no HUD graphics.
```

---

## SHOT 1 — 0–9s · Masuk dan sayembara

Kamera dari belakang. Tidak ada empat wajah berhadapan, jadi beban identitas rendah.

```
[STYLE]

One shot, 9 seconds, camera behind the four agents at hip height, handheld-smooth, no cut.
A narrow aisle between two rows of tall server racks, raised floor, cable trays overhead, cold cyan
light, one amber strip at floor level, faint dust in the air.

Four people walk away from camera down the aisle toward a dead rack at the far end, side by side but
not touching: from left to right a man with dark blue hair, a woman with lavender hair, a man with
orange hair and goggles on his forehead, and a woman with a short teal bob and a thin pale cyan ring
hovering above her crown. Four people before the aisle ends, four people after; nobody enters or leaves.

At 3s a screen on the dead rack lights up and reads, in clean white sans-serif on black:
"RELAY 03 OFFLINE" and beneath it "BOUNTY 500,000". The text stays sharp, correctly spelled, and
unchanged for the rest of the shot.

At 4s a single small glint catches on the left thumb of the woman with the teal bob. She does not look
at her hand. Nobody looks at her hand.

Hands are at their sides. Five fingers on every hand. The ring above her crown stays one continuous ring.

Audio: server fan hum, one relay click, footsteps on the raised floor, no music.
```

**Trap:** teks di layar harus terbaca dan tidak berubah; empat orang harus tetap empat.

---

## SHOT 2 — 9–21s · Pencarian

Kamera bergerak di antara empat pasang tangan. Tidak ada wajah yang dominan — ini yang membuat shot ini
mungkin.

```
[STYLE]

One shot, 12 seconds, camera at waist height moving slowly past four pairs of hands working in the same
aisle, no cut, smooth steady drift, shallow depth of field on the hands.

First pair: a man's hands lift one cable spool off a tray and set it down beside three others. Four
spools, close to camera, counted one by one.
Second pair: a man's hands kneel beside a cut power cable; his right hand holds a small tester against
the bare copper end. The cable's end is exposed braid, and it is MISSING its steel collar.
Third pair: a woman's hands hold a tablet, thumb scrolling once.
Fourth pair: a woman's hands hang still at her sides, fingers loose, not touching anything. On the left
thumb, a small dull steel collar, catching one thin line of cyan light.

No hand has more or fewer than five fingers. No hand passes through a cable, a rack or another hand.
The cut cable end stays on the floor in the same place for the whole shot. The four spools stay four.

Audio: fan hum, a cable tapping metal, one soft tap of a tester, cloth, no music.
```

**Trap:** empat pasang tangan, lima jari, selubung hilang dari kabel dan hadir di ibu jari.

---

## SHOT 3 — 21–32s · Tuduhan

```
[STYLE]

One shot, 11 seconds, camera at chest height, slow lateral drift from left to right across four people
standing in a loose group in the aisle, no cut.

The woman with lavender hair raises her right arm and points at the man with orange hair. Her index
finger is straight, the other fingers are curled, and her fingertip stops short of his chest.
She says: "It was Kiln."

The man with orange hair raises BOTH hands to shoulder height, palms toward the camera, fingers spread
and empty. Both hands are clean: no grease, no cuts, no steel collar. He says: "I was on relay four."
His mouth moves with the words and closes after them.

The woman with the teal bob stands one step behind them and says nothing. Her hands stay at her sides.
The small steel collar is still on her left thumb. She does not look at it.

Four people in frame throughout; nobody enters or leaves. Five fingers on every hand. The dead rack and
the screen stay behind them, text unchanged.

Audio: fan hum, one distant beep, two spoken lines, cloth, no music.
```

**Trap:** jari telunjuk menunjuk tanpa menyentuh; dua tangan terbuka kosong; dua baris dialog.

---

## SHOT 4 — 32–40s · Klaim

```
[STYLE]

One shot, 8 seconds, macro lens 100mm, camera very close, no cut.

Frame filled by a woman's left hand, held palm-down at chest height in cold cyan light. On her thumb,
a small dull steel collar, 3 cm across, with a shallow groove on its inner face and one worn edge.

The fingers close slowly around it into a loose fist. Skin creases at the knuckles as they fold; the
collar is hidden completely, then a thin line of it still shows between thumb and index.

The camera tilts up to her face, a short teal bob with an undercut, cyan irises, faint seams at the
temples, a thin pale cyan ring hovering above her crown. Tired, unreadable. She looks directly into the
lens for the first time. She does not smile, does not blink, does not speak.

Behind her, out of focus, the cut cable end on the floor is bare braid with no collar.

Hold on her eyes for the final two seconds.

Audio: a single low hum, the soft click of the fingers closing, then silence over the fan.
```

**Trap:** benda kecil di ibu jari harus bertahan; tangan menutup dengan benar; mata ke lensa tanpa
kedipan; kabel di latar tanpa selubung.

---

## Tanda gagal

| Shot | Harusnya | Gagal khas |
|---|---|---|
| 1 | empat orang, teks terbaca, satu kilauan di ibu jari | orang kelima muncul, teks berubah ejaan, kilauan tidak ada |
| 2 | empat pasang tangan, lima jari, selubung hilang dari kabel | jari enam, kumparan menjadi lima, selubung masih ada di kabel |
| 3 | jari menunjuk tanpa menyentuh, dua tangan kosong | jari menembus dada, tangan ketiga, mulut tidak bergerak saat bicara |
| 4 | selubung di ibu jari, genggaman, mata ke lensa | selubung hilang, jari menembus benda, mata tidak pernah ke lensa |

## Versi satu take

Kalau platform hanya menerima satu prompt 40 detik, buang dua hal: dialog Kiln, dan gerak kamera lateral.
Sisakan satu dolly lambat maju sepanjang lorong, dari belakang empat agen sampai makro ibu jari di akhir.
Satu trap yang dipertahankan: selubung di ibu jari, hadir sejak frame pertama, dan kabel tanpa selubung di
latar belakang shot terakhir.

Urutan yang harus dipertahankan apa pun versinya: **kilauan → pencarian → tuduhan salah → makro.**

## Tuning

- **Kalau empat wajah tidak bisa dijaga** → jangan pernah tampilkan wajah lebih dari dua sekaligus. Shot 1
  dari belakang, shot 2 hanya tangan, shot 3 dua wajah, shot 4 satu wajah. Ini sudah bentuk di atas; jangan
  diubah menjadi kerumunan.
- **Kalau selubung di ibu jari selalu hilang** → ganti ke benda yang lebih besar: gelang kecil di pergelangan,
  atau pita merah di satu jari. Twist tetap sama, objek lebih mudah dipertahankan.
- **Kalau teks layar rusak** → ganti menjadi dua papan ketik besar di dinding: satu bertuliskan "RELAY 03",
  satu bertuliskan "500K". Lebih sedikit huruf, lebih kecil kemungkinan salah eja.
- **Kalau twist tidak terbaca** → tambahkan satu shot makro 2 detik di tengah: kabel yang ujungnya kosong.
  Penonton harus pernah melihat lubang kosongnya sekali sebelum melihat cincinnya.

## Catatan jujur

40 detik, empat karakter, dua baris dialog, satu twist bergantung pada benda 3 cm. Ini di atas batas
kemampuan model video saat ini untuk dikerjakan dalam satu generasi. Versi empat shot di atas dibuat
supaya setiap kegagalan terjadi di satu shot saja, sehingga bisa digenerate ulang tanpa membuang
seluruhnya.
