# shortslab/

Pilotage automatique des chaînes Shorts Lab (YouTube Shorts + TikTok).

- `perf.json` : vues à 24 h et suivi de chaque vidéo (rempli par la tâche Claude quotidienne via Metricool).
- `strategy.json` : décisions appliquées par le PC au cycle de 18 h (`lab/strategy.py`).
- `journal.md` : diagnostics et changements, jour par jour.

Schéma de strategy.json :
- `channels.<fruit|cake|crystal|forge|frost>` : `avoid_objects`, `prefer_objects`, `s4` (nombres de coupes finaux autorisés, parmi 5000-100000), `title_patterns` (avec `{x}` objet et `{n}` coupes), `publish_slots`, `shorts_per_day`.
- `tiktok.<football|debate|tier>` : `slots`, `per_day`, `avoid_topics`, `prefer_topics`.
- `remakes` : `[{key, network, channel, title, object, changes, kind, topic, blog_id, publish_at_paris, reason}]`.

## Variation anti-répétition (depuis le 29/12)
Chaque Short reçoit un « look » choisi pour différer au maximum des 6 derniers de la chaîne (`lab/variety.py`), puis la vidéo finie est comparée visuellement (empreinte dHash de 4 images) aux 25 précédentes : distance < 12 = refusée et refaite (même plan + autre objet ≈ 7 ; looks différents = 15–33).
Dimensions du look : `tool` (cleaver, laser, wire, saw), `cam` (orbit, top, low, side, spin, dolly), `mood` (studio, golden, neon, noir, pastel, cold), `stage` (decor, alt, studio, spot), `board` (default, none, round), `tilt` (diag, straight, steep, mirror), `hud` (top-gold, top-cyan, top-pink, center-white, center-lime, top-white).
Clés par chaîne dans strategy.json :
- `look_avoid` : `{"tool": ["cleaver"], "stage": ["decor"]}` valeurs interdites ;
- `look_prefer` : valeurs favorisées (tirées 60 % du temps) ;
- `min_look_diff` : nombre minimal de dimensions différentes de chacun des 6 derniers looks (défaut 4, max 7).
Les titres reflètent l'outil visible (« Laser vs … », « Circular Saw vs … », « Wire Cutter vs … »).
