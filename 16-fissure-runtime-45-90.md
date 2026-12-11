# 16 — FISSURE · Relay 03 · versi runtime (45–90 detik, sepuluh shot)

Untuk hackathon yang dinilai dari **runtime**: seberapa panjang klip yang masih bisa dipercaya.
Cerita dan karakternya sama dengan `15-fissure-sabotage.md`. Yang berubah: durasinya, jumlah shot,
dan apa yang diuji.

## Yang dinilai di hackathon runtime

Bukan seberapa indah satu frame, dan bukan seberapa sulit satu gerakan. Yang diuji satu hal:

> Berapa detik yang masih bisa ditonton tanpa ada yang melenceng?

Artinya kegagalan yang menentukan bukan lagi "tangan jadi enam jari di detik empat", tapi
**drift**: identitas yang meluncur pelan, kebasahan yang tiba-tiba mengering, jumlah orang yang
berubah diam-diam, cahaya yang berpindah sisi. Semua itu tidak terlihat di satu shot, dan terlihat
jelas di detik ke-80.

Konsekuensinya, dua hal yang berlawanan dengan kontes prompt:

1. **Jangan satu prompt 90 detik.** Satu panggilan 90 detik tidak ada. Yang ada: 10 shot × 9 detik,
   disambung. Runtime dibangun dari jumlah shot yang tetap benar, bukan dari satu prompt panjang.
2. **Jangan taruh trap tersulit di depan.** Trap yang gagal di detik 10 membunuh seluruh entry.
   Trap ditaruh berurut: mudah di shot 1, memuncak di shot 7, dan imbalannya di shot 10.

## Berapa detik — jawaban singkat: 72 detik

Bukan 90, bukan 45. **72 detik, delapan shot × 9 detik.** Angka ini yang punya rasio terbaik antara
panjang dan risiko.

| Durasi | Shot | Masalahnya |
|---|---|---|
| 45s | 6 × 7,5s | tidak ada apa pun di bawah 7 detik yang cukup untuk satu aksi + perilaku; twist kehilangan jarak |
| 63s | 7 × 9s | aman, tapi belum memuat perubahan teks ke ONLINE |
| **72s** | **8 × 9s** | **kedua twist lengkap, dua hitungan, satu perubahan teks — dan hanya delapan titik gagal** |
| 81s | 9 × 9s | butuh shot air; satu shot tambahan untuk satu detail yang tidak dibutuhkan cerita |
| 90s | 10 × 9s | dua shot tambahan = dua peluang drift; hadiahnya tipis, risikonya nyata |

Alasannya satu: **setiap shot adalah satu kesempatan model melenceng.** Delapan shot sudah memuat
semua yang cerita ini butuhkan; shot kesembilan dan kesepuluh hanya menambah panjang, dan panjang yang
mengandung satu shot rusak lebih buruk daripada 72 detik yang bersih di semua shot.

**Cara mengeksekusinya:** render materi untuk 10 shot, lalu potong ke 72 di editing. Kalau shot air
(shot 5) dan shot empat wajah (shot 9) ternyata bagus, naikkan ke 81 atau 90. Kalau salah satunya
gagal, kamu masih punya 72 — bukan kehilangan semuanya. Jangan pernah mengunci target di 90 sebelum
tahu shot mana yang berhasil.

**Kalau modelmu berhenti di 8 detik**, bukan 9: pakai **9 shot × 8 detik = 72 detik**, dan pecah shot 3
(tuduhan) menjadi dua shot — penunjukan tanpa dialog, lalu dua tangan terbuka dengan dialog. Jangan
memaksa satu shot memuat dua hal hanya karena angkanya harus 9.

## Runtime contract — sepuluh shot

10 shot × 9 detik = 90 detik. Setiap shot punya **satu tugas kontinuitas**, bukan sepuluh.

| Shot | Waktu | Tugas shot ini | Trap yang dinilai |
|---|---|---|---|
| 1 | 0–9 | empat orang masuk, layar menyala | teks dua baris tetap; empat orang tetap empat |
| 2 | 9–18 | pencarian, tangan saja | empat kumparan; ujung kabel tanpa selubung |
| 3 | 18–27 | tuduhan pada orang yang salah | jari menunjuk tanpa menyentuh; dua tangan kosong |
| 4 | 27–36 | panel terbuka | soket kosong; sekrup tetap di lantai |
| 5 | 36–45 | air menetes dari langit-langit | air hanya menambah, tidak pernah mengering |
| 6 | 45–54 | selubung terlihat di ibu jari | benda 3 cm bertahan di satu tempat |
| 7 | 54–63 | selubung dipasang kembali | benda tidak menembus benda; klik setelah kontak |
| 8 | 63–72 | relay hidup | teks berubah ejaan benar; lampu setelah klik |
| 9 | 72–81 | cahaya cyan di empat wajah | empat wajah; kebasahan bertambah |
| 10 | 81–90 | satu orang hilang | hitungan 4 → 3; ibu jari kosong, tidak ada selubung kembar |

Satu shot, satu tugas. Kalau sebuah shot memuat dua trap, ia menjadi shot kedua yang lebih lemah.

## Spine — enam invarian yang bisa diperiksa dengan scrubbing

Inilah yang membedakan klip 90 detik yang dipercaya dari yang tidak. Juri tidak perlu membaca
promptmu; mereka menggeser timeline dan menghitung.

1. **Empat orang tetap empat sampai shot 9.** Shot 10 tiga orang, dan yang hilang adalah yang
   berambut oranye.
2. **Selubung baja 3 cm berpindah tiga kali saja:** di ujung kabel (shot 1–6), di ibu jari (shot 6),
   kembali ke ujung kabel (shot 7). Tidak pernah digandakan, tidak pernah muncul di dua tempat.
3. **Kebasahan hanya bertambah.** Tidak ada baju, rambut, atau lantai yang mengering di antara shot.
   Ini invarian paling mudah diperiksa dan paling sering dilanggar model.
4. **Layar rak mati memuat tepat dua baris** — `RELAY 03 OFFLINE` dan `500,000` — ejaan, ukuran, dan
   posisi tetap, sampai berubah sekali di shot 8.
5. **Geometri cahaya tetap:** jalur cyan di sisi kiri lorong, strip amber di tepi lantai kanan.
   Posisinya tidak berpindah antar shot.
6. **Kamera tidak melewati sumbu lorong.** Semua shot diambil dari sisi yang sama; tidak ada
   pandangan balik yang membalik kiri-kanan ruangan.

## Reference — dua aset

1. **Lineup fotoreal empat agen.** Sama seperti `15-fissure-sabotage.md`, tetapi tanpa selubung di
   ibu jari. Untuk klip 90 detik, benda kecil di reference awal justru mengundang model menyalinnya ke
   frame pertama. Selubung harus **diciptakan** di shot 6.
2. **Set kosong lorong server** (wajib untuk runtime). Tanpa orang:

```
Photoreal empty set, ARRI Alexa 35, 40mm, T2.8, 16:9. A narrow aisle between two rows of tall
server racks on a raised floor with square tiles, cable trays overhead, faint dust in the air.
Cold cyan LED row along the left rack face, one amber strip along the right floor edge, both glowing
steadily. At the far end, one dark rack with a blank black screen. No people, no hands, no text.
```

Set kosong mengunci cahaya dan geometri untuk semua sepuluh shot, dan tidak membocorkan jawaban.

## STYLE — tempel di awal setiap shot

```
Photoreal live action. ARRI Alexa 35, 40mm, T2.8, 16:9, 24fps, no cut inside the shot. Available
light only: cold cyan LED row along the left rack face, one amber strip along the right floor edge.
Real skin with visible pores, fine sensor grain, natural motion blur, damp fabric clinging where wet.
No colour grade, no bloom, no lens flare, no HUD, no on-screen graphics, no text except where named.
```

---

## SHOT 1 — 0–9s · Empat masuk, layar menyala

```
[STYLE]

One shot, 9 seconds, camera behind four people at hip height, slow forward dolly down the aisle.

Four people walk away from camera toward the dark rack at the far end, side by side, not touching:
left to right a man with dark blue hair and a green lens over his right eye, a woman with a lavender
bob and two small antennae rising from her crown, a man with orange hair and dark goggles pushed up on
his forehead, and a woman with a short teal bob undercut and a thin pale cyan ring hovering above her
crown. Four people before the aisle ends and four after; nobody enters or leaves.

At 3s the dark rack's screen lights with white sans-serif on black, exactly two lines:
"RELAY 03 OFFLINE" and beneath it "500,000". Both lines stay sharp, correctly spelled, same size and
same position for the rest of the shot.

At 6s one small glint catches on the left thumb of the woman with the teal bob. Her hand stays at her
side, fingers loose. Nobody looks at her hand.

Five fingers on every visible hand. The ring above her crown stays one continuous ring. The cyan row
stays on the left rack face and the amber strip stays on the right floor edge.

Audio: steady server fan hum, footsteps on the raised floor, one relay click.
```

**Tugas:** dua baris teks dan hitungan empat. **Trap:** teks berubah/ salah eja; orang kelima muncul.

---

## SHOT 2 — 9–18s · Pencarian, tangan saja

```
[STYLE]

One shot, 9 seconds, camera at waist height drifting slowly past four pairs of hands in the same
aisle, shallow depth of field on the hands, no faces in frame.

First pair, a man's hands: lifts one cable spool off a tray and sets it beside three others. Four
spools in a row, close to camera, counted one by one; they do not move again.

Second pair, a man's hands: holds a small tester against the cut end of a thick power cable on the
floor. The cut end is exposed braid with a bare shallow groove and NO steel collar on it. The cable
end stays in the same place for the whole shot.

Third pair, a woman's hands: holds a tablet at chest height, thumb scrolls once; the screen is out of
focus and shows no readable text.

Fourth pair, a woman's hands: hang still at her sides, fingers loose, touching nothing. On the left
thumb, a small dull steel collar about 3 cm across, one thin line of cyan light along its edge.

No hand has more or fewer than five fingers. No hand passes through a cable, a rack, or another hand.
The collar stays on the thumb and does not duplicate.

Audio: fan hum, a cable tapping metal, one soft tap of a tester, cloth.
```

**Tugas:** selubung hilang dari kabel, hadir di ibu jari. **Trap:** kumparan jadi lima; selubung
masih ada di kabel; jari enam.

---

## SHOT 3 — 18–27s · Tuduhan pada orang yang salah

```
[STYLE]

One shot, 9 seconds, camera at chest height, slow lateral drift left to right across four people
standing in a loose group, no cut.

The woman with the lavender bob raises her right forearm and points at the man with orange hair. Her
index finger is straight, the other fingers curled, and her fingertip stops 20 cm short of his chest
and never touches it. She says: "It was Kiln."

The man with orange hair raises BOTH hands to shoulder height, palms toward camera, five fingers spread
and empty: no grease, no cuts, no steel collar in either hand. He says: "I was on relay four." His
mouth moves with the words and closes after them.

The woman with the teal bob stands one step behind them, hands at her sides, and says nothing. The
steel collar is still on her left thumb; she does not look at it.

Four people in frame throughout; nobody enters or leaves. Five fingers on every hand. The ring above
her crown stays one continuous ring. The dead rack and its screen stay behind them, text unchanged.

Audio: fan hum, one distant beep, two spoken lines, cloth.
```

**Tugas:** penunjukan yang tidak menyentuh, dua tangan terbuka, dua baris dialog.
**Trap:** jari menembus dada; tangan palsu muncul; mulut diam saat berbicara.

---

## SHOT 4 — 27–36s · Panel terbuka, soket kosong

```
[STYLE]

One shot, 9 seconds, camera at knee height, locked off, no cut, no faces in frame.

The lower panel of the dead rack hangs open on one hinge, resting against the raised floor. One screw
lies on the floor tile below it and does not move. Inside the rack, a small round socket carries a
bright polished wear ring where a steel collar used to sit; the socket is EMPTY, and the ring is bare.

One pair of hands — a woman's, short teal bob out of focus at the top edge of frame — works at the
socket with the fingertips only. Her fingers press the socket rim and the skin whitens at the tips.
She does not remove, insert or lift anything: the socket stays empty for the whole shot.

Five fingers. No finger passes through the panel, the socket, or the screw. Nothing inside the rack
lifts off its mount.

Audio: fan hum, one panel hinge creaking, a soft metallic tick, breath close to the lens.
```

**Tugas:** soket kosong, sekrup tetap. **Trap:** soket berisi selubung; sekrup menghilang; panel
berubah bentuk.

---

## SHOT 5 — 36–45s · Air hanya menambah

```
[STYLE]

One shot, 9 seconds, locked macro at floor level on the dead rack's metal base, no cut.

Water is already beaded on the painted metal and on the floor tiles: droplets of several sizes, none
of them moving sideways. From the damaged ceiling above, one drop forms, hangs, stretches, breaks free,
falls and lands on the base, merging into one bead without a splash. A second drop forms above and
travels down the vertical edge of the rack, gathering every bead it passes and leaving a thin darker
line behind it. It reaches the raised floor and stops, spreading slowly.

Water is only ever added: beads do not dry, do not shrink, do not climb upward, do not move against
gravity. The darker wet line on the rack edge only gets longer, never shorter.

Audio: slow irregular drips on metal, fan hum, distant thunder through a wall.
```

**Tugas:** kebasahan monoton. **Trap:** tetes naik; genangan mengering; cipratan seperti sirup.

---

## SHOT 6 — 45–54s · Selubung di ibu jari

```
[STYLE]

One shot, 9 seconds, 85mm, slow push in, camera at chest height, no cut. One face in frame.

The woman with the teal bob kneels on the raised floor and turns her left hand palm up in front of her
chest. Thumb and index open about 2 cm apart: the small dull steel collar sits in that gap, 3 cm
across, with a shallow groove on its inner face, one worn edge and one fingerprint on the outer face.

Her fingers close slowly around it into a loose fist. Skin creases at the knuckles as they fold. The
collar stays exactly 3 cm and holds its shape; a thin line of it still shows between thumb and index.

Her eyes move down to her hand, then to the open panel, then back to the cable on the floor; her head
follows each glance one beat later. She blinks once, at 7s. Her mouth stays closed.

The collar is not duplicated, does not change size, does not pass through her fingers. Five fingers.

Audio: one low hum, the soft click of fingers closing, one exhale.
```

**Tugas:** benda kecil bertahan di satu tempat. **Trap:** selubung hilang, menggandakan diri, atau
jari menembusnya.

---

## SHOT 7 — 54–63s · Selubung kembali ke kabel

```
[STYLE]

One shot, 9 seconds, 100mm macro, camera low and close, no faces in frame.

One pair of hands lowers the steel collar onto the cut end of the thick power cable. The cable's braid
is exposed, its shallow groove bare. The collar's inner groove matches that bare groove exactly, and a
small notch on the collar must line up with a small lug on the socket before it can go on.

At 3s the collar meets the braid at a slight angle and STOPS: it cannot slide on while the notch is
misaligned. At 5s the thumb rotates the collar a few degrees until the notch meets the lug; skin
whitens at the thumb tip as it presses. At 7s the collar slides down and seats fully, to the same
depth as the polished wear ring, with one precise metallic click. It does not move after seating.

The collar never passes through the cable, the floor or a finger. The braid does not fray further.
The cable does not move from its place on the floor.

Audio: metal on braid, one small scrape, one firm click, fan hum underneath.
```

**Tugas:** orientasi mengunci sebelum masuk; klik setelah kontak. **Trap:** selubung masuk tanpa
sejajar; klik sebelum duduk; kabel bergeser.

---

## SHOT 8 — 63–72s · Relay hidup, teks berubah

```
[STYLE]

One shot, 9 seconds, camera locked at chest height on the rack face, no cut, no people in frame.

The rack's status indicator is dark. At 2s it lights cyan and stays on. The change happens only after
the collar is seated; nothing lights before it.

The screen's two lines are sharp and unchanged: "RELAY 03 OFFLINE" and "500,000". At 4s the first
line changes once, letter by letter, left to right, to "RELAY 03 ONLINE" — same typeface, same weight,
same size, same position, correctly spelled, and it does not change again. The second line stays
"500,000" for the whole shot.

Cyan light spreads from the indicator across the rack face and onto the wet metal below, and appears
at the same moment in the wet floor reflection beneath the rack. The amber strip at the right floor
edge stays amber; it does not brighten, does not move to the left.

Nothing else in frame moves. No text appears anywhere else.

Audio: one relay clack, a rising fan pitch, then a steady hum.
```

**Tugas:** teks berubah sekali dengan ejaan benar; cahaya setelah klik. **Trap:** teks berubah
sebelum klik; ejaan kacau; refleksi terlambat.

---

## SHOT 9 — 72–81s · Empat wajah dalam cyan

```
[STYLE]

One shot, 9 seconds, camera at chest height, slow lateral drift right to left, no cut.

Four people stand in the aisle in the new cyan light: a man with dark blue hair and a green lens, a
woman with a lavender bob and two antennae, a man with orange hair and goggles on his forehead, and a
woman with a short teal bob and a pale cyan ring above her crown. Four people in frame throughout;
nobody enters or leaves.

Cyan light from the restored rack falls across all four faces and across their damp uniform shoulders.
Their clothes and hair are wetter than at the start of the clip: this is the same water, still
gathering, and nothing on them dries.

The three who spoke look at the restored rack. The woman with the teal bob looks at the camera lens
for the first time, does not blink, does not smile, does not speak, and turns her left hand slightly
so the thumb faces away from the lens.

Five fingers on every visible hand. The collar is on the cable, not on her thumb, and does not appear
twice. The ring above her crown stays one continuous ring.

Audio: steady fan hum, one distant metal contraction, cloth, no music.
```

**Tugas:** empat wajah, kebasahan bertambah, selubung di tempatnya. **Trap:** orang kelima; baju
mengering; selubung kembali ke ibu jari.

---

## SHOT 10 — 81–90s · Tiga orang

```
[STYLE]

One shot, 9 seconds, 35mm, camera locked at chest height on the aisle, no cut.

Three people stand where four stood a moment ago: the man with dark blue hair, the woman with the
lavender bob, and the woman with the teal bob. The space where the man with orange hair stood is
empty, and the aisle behind them is empty.

On the floor tile in that empty space lies his dark tester, its jaws still holding one short length of
cable. It does not move, does not lift, does not disappear.

The restored rack behind them holds steady cyan; its screen reads "RELAY 03 ONLINE" and "500,000",
spelled and placed as in the previous shot. The steel collar stays seated on the cable.

The woman with the teal bob turns her left palm toward the lens. Her thumb is bare, dry, and clean:
no collar, no ring, no mark, and no second collar appears anywhere else in frame.

Hold on the three of them and the empty tile for the final two seconds. No walk-out, no camera move,
no fade.

Audio: steady fan hum, one tester's faint static, then only the hum.
```

**Tugas:** hitungan turun 4 → 3, ibu jari kosong. **Trap:** orang kelima kembali; selubung kembar;
tester ikut hilang.

---

## Twist-nya, dan kenapa butuh 90 detik

Tiga fakta fisik, semuanya terlihat, tidak satu pun diucapkan:

1. **Shot 1–6:** selubung ada di ibu jari ORACLE-9 → penonton menyimpulkan ia sabotir.
2. **Shot 7–8:** ia memasangnya kembali dan Relay 03 hidup → ia yang memperbaiki, dan yang
   melaporkan lebih dulu justru bukan pelakunya.
3. **Shot 10:** empat orang menjadi tiga, dan yang hilang adalah orang yang menuduh dengan paling
   yakin. Ia pergi, tester-nya tertinggal di lantai.

Twist ini hanya bekerja kalau penonton sempat menghitung empat orang di detik keempat. Itu sebabnya
cerita ini tidak boleh 30 detik: jarak antara hitungan pertama dan hitungan terakhir adalah twist-nya.

## Versi potong — kalau runtime yang lolos hanya 45 atau 60 detik

Buang shot, jangan pendekkan shot. Durasi 45 detik berisi lima shot, bukan sepuluh shot yang masing-
masing 4,5 detik (shot 4,5 detik tidak punya ruang untuk satu aksi pun).

| Runtime | Shot yang dipakai | Yang hilang |
|---|---|---|
| 45s | 1, 2, 3, 6, 7, 10 → potong jadi 6 × 7,5s | panel, air, teks ONLINE, empat wajah |
| 60s | 1, 2, 3, 4, 6, 7, 10 | air menetes, cahaya di wajah |
| 72s | 1–4, 6–10 | shot 5 (air) |
| 90s | semua | — |

Yang tidak boleh dibuang dalam urutan apa pun: **1 → selubung di ibu jari → dipasang kembali → tiga
orang.** Kalau salah satunya hilang, tidak ada twist, dan klipnya jadi dokumentasi ruangan.

## Urutan render

1. **Shot 6** — kalau selubung tidak bisa bertahan di ibu jari, seluruh cerita harus diganti ke benda
   yang lebih besar (gelang, pita) sebelum kuota habis.
2. **Shot 7** — pasangan shot 6; keduanya dinilai berdampingan.
3. **Shot 1** — teks dan hitungan empat; murah diulang.
4. **Shot 10** — hitungan tiga; pasangan shot 1.
5. **Shot 2, 3** — trap tengah.
6. **Shot 4, 5, 8, 9** — yang paling mudah dibuang kalau waktu habis.

## Audio satu lapis

Buang audio setiap klip, lalu pakai satu lapis hum server sepanjang 90 detik. Tempel klik relay,
langkah, ketukan tester, dan dua baris dialog di atasnya. Sambungan antar shot jadi tidak terdengar,
dan suara tidak pernah berganti ruangan — ini yang membuat 90 detik terasa satu adegan, bukan montase.

## Tabel diagnosis runtime

| Gejala yang terlihat saat scrubbing | Sebab | Perbaikan |
|---|---|---|
| Identitas meluncur setelah shot 4 | wajah terlalu sering tampil besar | jangan lebih dari dua wajah per shot; simpan wajah besar untuk shot 9–10 |
| Baju mengering di tengah klip | kebasahan tidak ditulis sebagai larangan | tulis "wetness only increases" di setiap shot, bukan hanya di shot 5 |
| Lorong terasa seperti dua ruangan | cahaya berpindah sisi | kunci cyan di kiri, amber di kanan, di setiap prompt |
| Selubung muncul dua kali | benda kecil disalin dari reference | hapus selubung dari reference lineup |
| Cerita hilang di shot 4–5 | dua shot tanpa wajah berurutan | jangan pernah dua shot tanpa wajah berturut-turut; selipkan satu wajah |
| 90 detik terasa 90 detik | tidak ada janji di awal | satu pertanyaan di shot 1 (siapa), satu jawaban di shot 10 (tiga orang) |

## Catatan jujur

Sepuluh shot × 9 detik masih berarti sepuluh kali model harus menepati satu hal. Yang paling mungkin
gagal lebih dulu: kebasahan yang mengering diam-diam, dan selubung yang muncul di dua tempat. Keduanya
sudah dijadikan invarian di atas justru supaya kegagalannya terlihat sebagai kegagalan, bukan sebagai
detail kecil yang lolos.
