# Dribbel-Matte

Dribbling app for a 6-point football mat (points 1–6). One `index.html`, installable web app, works offline.

Two modes per player, switched in the parents' area:

- **Kids** (about 1st grade): very short words, everything read aloud, stars, stickers, levels Rasen → Stadion → Champions.
  - Zahlen-Spiel: the app calls a neighbouring number, the child dribbles there along the line.
  - Wege: shapes on the mat with a foot task, timer, then "how many times?" for a record.
- **Pro** (about 4th grade, some football experience): sporty dark look, XP and ranks (Rookie → Legende).
  - Reaktion: any number, shortest way along the lines; Kombi adds foot commands ("Links – Fünf!"); up to Blitz tempo.
  - Drills: technique drills (Pull-Push, La Croqueta, V-Move, Cruyff, Elastico …) as reps in 45/60/90 s or as a time trial with best times.
  - Stats: sessions, minutes, ranks, best values.

Several players on one device, each with own progress. Parents' area (behind a sum): players and modes, sound, voice, diagonal 1–5 on/off, history, backup file, update check. Data stays on the device only (no account).

When releasing: raise `APPV` in index.html and `CACHE` in sw.js.
