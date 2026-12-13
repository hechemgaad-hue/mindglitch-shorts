# shortslab/

Pilotage automatique des chaînes Shorts Lab (YouTube Shorts + TikTok).

- `perf.json` : vues à 24 h et suivi de chaque vidéo (rempli par la tâche Claude quotidienne via Metricool).
- `strategy.json` : décisions appliquées par le PC au cycle de 18 h (`lab/strategy.py`).
- `journal.md` : diagnostics et changements, jour par jour.

Schéma de strategy.json :
- `channels.<fruit|cake|crystal|forge|frost>` : `avoid_objects`, `prefer_objects`, `s4` (nombres de coupes finaux autorisés, parmi 5000-100000), `title_patterns` (avec `{x}` objet et `{n}` coupes), `publish_slots`, `shorts_per_day`.
- `tiktok.<football|debate|tier>` : `slots`, `per_day`, `avoid_topics`, `prefer_topics`.
- `remakes` : `[{key, network, channel, title, object, changes, kind, topic, blog_id, publish_at_paris, reason}]`.
