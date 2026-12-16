# Video lung cu handpan: titlu, descriere, comentariu fixat

Ce îți trebuie: 20–40 de minute de înregistrări proprii cu handpan (audio curat, fără vorbe), plus imagini filmate de tine sau poze. Videoul se face cu `video-3h/build_3h.sh` (un folder cu melodii, un folder cu clipuri sau imagini). Dacă folosești doar imagini AI, scrie asta în descriere și bifează „Altered content”.

## Titlu
**EN (alege unul):**
1. Handpan Music for Sleep & Relaxation | 3 Hours
2. Relaxing Handpan Music | 3 Hours of Calm
3. Handpan at Sunset | 3 Hours of Soft Music

**RO:** Muzică de handpan pentru somn și relaxare | 3 ore

Recomandarea mea: numărul 1, pentru că „sleep” și „relaxation” sunt căutările cu cerere mare.

## Descriere (EN)
🎶 Gentle handpan music, recorded by hand. 3 hours to slow down, breathe and unwind. <loc/lumină> ✨

✨ Perfect for: sleep, study, work, meditation, yoga, reading or a quiet evening.

⏱️ Chapters
0:00 Soft start
(adaugă minutajul real după montaj)

🎧 Tip: headphones or a quiet room, volume low. Let it play and let go.

🔔 Subscribe for new handpan music every week: https://www.youtube.com/@SoundsAndDreamscapes?sub_confirmation=1
💬 Tell us where you are listening from.
👍 If it helped you relax, like and share it with someone who needs a moment of calm.

🎵 Music: handpan recorded by <numele tău>.
🎬 Visuals: <filmate de mine / create cu AI>.
© Sounds and Dreamscapes

#handpan #relaxingmusic #sleepmusic #calmmusic #meditationmusic

## Descriere (RO)
🎶 Muzică blândă de handpan, înregistrată manual. 3 ore ca să încetinești, să respiri și să te destinzi. <loc/lumină> ✨

✨ Potrivit pentru: somn, studiu, muncă, meditație, yoga, citit sau o seară liniștită.

🎧 Sfat: căști sau o cameră liniștită, volum mic. Lasă muzica să meargă.

🔔 Abonează-te pentru muzică nouă de handpan în fiecare săptămână: https://www.youtube.com/@SoundsAndDreamscapes?sub_confirmation=1
👍 Dacă te-a ajutat să te relaxezi, dă like și trimite-l mai departe.

🎵 Muzică: handpan înregistrat de <numele tău>.
🎬 Imagini: <filmate de mine / create cu AI>.

## Comentariu fixat
EN: `Which handpan moment helped you relax the most? Tell me in the comments and where you are listening from. 🙏`
RO: `Ce moment de handpan te-a relaxat cel mai mult? Scrie-mi și de unde asculți. 🙏`

## Miniatură
Un cadru real și luminos, cu handpan în prim-plan. Text mare: „3 HOURS”, mai mic: „HANDPAN”. Evită imaginile întunecate.

## Cum faci fișierul
1. Pune înregistrările (`.wav` sau `.mp3`) în `muzica/` și clipurile sau pozele în `clipuri/`.
2. Rulează: `SLOW=2 ./build_3h.sh clipuri/ muzica/ handpan-3h.mp4`
3. Fă fișierul mic: `ffmpeg -i handpan-3h.mp4 -vf fps=15 -c:v libx264 -crf 28 -preset slow -tune stillimage -c:a copy handpan-3h-mic.mp4`
4. Încarcă 1080p, nu 4K: se încarcă și se procesează mai repede.

## Drepturi
Nu folosi decât înregistrări pe care le deții sau pentru care ai permisiune. Videoul lung monetizat cu muzică străină poate primi revendicări sau pierde monetizarea.
