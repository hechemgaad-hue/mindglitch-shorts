# Qualité vidéo MindGlitch : critères, backlog et journal

Objectif du propriétaire : s'améliorer en continu, vidéo après vidéo, pour atteindre la meilleure qualité possible.
Contraintes techniques : pas d'accès aux banques d'images ou de vidéos (réseau limité), pas de GPU ; tout est généré par make_short.py (PIL, numpy, ffmpeg, voix Kokoro locale, musique et sons synthétisés).

## Grille de contrôle (note chaque critère de 1 à 5 sur chaque vidéo regardée image par image)
1. Lisibilité : sous-titres entiers, centrés, contrastés, aucun mot coupé ni astérisque
2. Illustration : chaque phrase a une scène précise et pertinente, variée d'une phrase à l'autre
3. Rythme : un changement visuel ou sonore au moins toutes les 2 à 3 s, accroche dans la 1re seconde
4. Son : voix claire, musique discrète, effets cohérents, volume global homogène
5. Cohérence avec le fond : l'image illustre vraiment le fait, pas un emoji décoratif
6. Différence avec les vidéos précédentes (format, palette, voix, visuels)
7. Exactitude des faits et des chiffres affichés

## Procédure d'amélioration (un seul changement par jour)
1. Relire les 3 dernières vidéos (extraire des images avec ffmpeg et les regarder), noter la grille, croiser avec notes/performance.json.
2. Choisir l'élément le plus faible OU l'idée du backlog avec le meilleur rapport impact/effort.
3. Développer dans make_short_next.py (copie de make_short.py), jamais directement dans make_short.py.
4. Tester : rendre une vidéo de test non publiée (scripts existants), contrôler ffprobe (1080x1920, audio, 15-59 s) et regarder au moins 6 images réparties.
5. Promouvoir seulement si la vidéo est meilleure ET sans régression : copier make_short.py vers make_short_stable.py (sauvegarde), puis make_short_next.py vers make_short.py. Sinon, noter l'échec dans le journal et ne rien promouvoir.
6. Commit, push, noter dans le journal ci-dessous.
Ne jamais modifier ni supprimer une publication Metricool existante.

## Backlog d'idées (par priorité)
- [x] Normalisation du volume (cible environ -14 LUFS) et léger ducking de la musique sous la voix (fait 2026-11-18)
- [x] Emojis qui apparaissent minuscules au début d'une scène : pop démarrant à 60 % de taille (fait 2026-11-21)
- [x] Libellés de barres sans chevauchement (fait 2026-11-27)
- [ ] Fond animé qui occupe le bas (vagues/particules plus denses) pour renforcer le rythme visuel
- [x] Transitions variées entre scènes (glissement, zoom traversant, glitch) au lieu d'un seul flash (fait 2026-11-24)
- [ ] Nouveaux types de visuels : comparaison "vs" à deux colonnes, liste qui se coche, carte-citation, chronologie, jauge
- [x] Occuper le tiers inférieur vide : recentrer verticalement emoji + sous-titres (fait 2026-11-20 ; reste ~20 % vide en bas, volontaire pour la zone d'interface Shorts)
- [ ] Scènes composées (plusieurs emojis dessinant une situation) au lieu de paires génériques
- [ ] Particules d'emojis (pluie, explosion) au moment de la révélation
- [x] Sous-titres : éviter les coupes de phrase en fragments orphelins en regroupant par unités de sens (fait 2026-11-22)
- [ ] Scènes à pair d'emojis générique (ex. 🔁❓ pour "switch", 🏫🌍 pour "schools") : dictionnaire de scènes plus précises (prototype dans make_short_next.py depuis 2026-11-30, NON promu : affiner les concepts abstraits)
- [x] Pauses dramatiques avant la révélation (fait 2026-11-26) ; reste : vitesse de voix légèrement variable
- [ ] Musique différente selon la palette (tonalité, tempo, instrumentation)
- [ ] Mise en avant visuelle de la révélation (zoom plus fort, mot en grand plein écran)
- [ ] Scènes à un seul emoji (ex. "2006.") : ajouter une carte date/année plein écran ou un second visuel pertinent
- [ ] Styles de sous-titres différents selon le format (quiz, top 3, mythe)
- [x] Bas d'écran (~30 % vide) : égaliseur animé réactif à la voix (fait 2026-11-25) ; reste possible : mot-clé géant / compteur
- [x] Scènes à emojis statiques : micro-mouvement continu (respiration, dérive, rotation) pendant toute la phrase (fait 2026-11-23)
- [ ] Image de couverture (miniature) soignée si la chaîne l'autorise (videoThumbnailUrl dans Metricool, nécessite une chaîne vérifiée)
- [ ] Synchronisation mot à mot plus précise (alignement réel de la voix si un outil local est disponible)

- [ ] Sous-titres : espacement irrégulier sur les pages à mot trait d'union ("THE   PROMISED-REWARD") et visuel 'number' en count-up vu mi-animation (13 days pour 66) : accélérer le count-up
- [x] Années ("1935", "1960", "2006") illustrées par l'emoji calendrier "July 17" : carte année plein écran (fait 2026-11-29)
- [ ] Glissement de transition : liseré/emoji de l'autre bord visible (28_3, dernière image) : remplissage du fond
- [ ] Playbook/scripts : liste de paires d'emojis précises par concept (winners, save, Africa...) à intégrer dans la consigne d'écriture des scripts

- [ ] Libellés de sous-titres à police réduite sur les pages longues ("CREATES EMOTIONAL DISTANCE.", "PSYCHOLOGIST OSKAR PFUNGST", vu 29_3/29_4/29_5) : équilibrer les tailles entre pages
- [ ] Haut d'écran (entre le titre et la scène, ~25 %) peu exploité : rapprocher/agrandir la scène ou y ajouter un mot-clé

## Journal des améliorations
### 2026-11-18 - Normalisation du volume + ducking de la musique
- Constaté (8 vidéos du 17 et 18/11, 6 images chacune, volumedetect) : 1080x1920 + audio OK, 19 à 25 s. Volume moyen de -18,5 à -21 dB (écart 2,5 dB entre vidéos), trop bas pour des Shorts. Aucune statistique dans performance.json (0 vue renseignée), croisement impossible.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 (paires d'emojis génériques, jauges/grilles bien) ; rythme 4 ; son 3 (bas et inégal) ; cohérence fond 3 ; différence 3,5 (mise en page identique, tiers inférieur de l'écran vide) ; faits non revérifiés ici.
- Changé : make_short.py -> ducking de la musique (-65 % sous la voix, enveloppe lissée) + loudnorm 2 passes (cible -14 LUFS, crête -1,5 dBTP) avant encodage. Repli sans normalisation si ffmpeg échoue.
- Test (scripts/2026-11-18_2 et _3, rendus dans /tmp) : 1080x1920, audio, 24,8 s / 22 s. Intégré -21,3 LUFS -> -15,0 LUFS (_2) et -14,3 LUFS (_3), crête -1,3 dBFS. Images identiques côté visuel/sous-titres, aucune régression. Promu (make_short_stable.py = ancienne version).
- Note son avant/après : 3 -> 4.

### 2026-11-19 - Grand nombre auto-ajusté (plus de coupure)
- Constaté (10 vidéos du 18 et 19/11, 6 images chacune, volumedetect) : tout en 1080x1920 + audio, 17 à 25 s. Volume moyen du 19/11 : -13,7 à -14,5 dB (homogène, normalisation OK) contre -18,5 à -21 dB le 18/11. performance.json : toujours aucune statistique, croisement impossible.
- Défaut grave : dans 2026-11-19_4 (type "number"), "15 min" à 330 px dépasse la largeur et s'affiche "L5 mir" (coupé des deux côtés). Autres défauts : tiers inférieur vide, paires d'emojis génériques (microscope + diagramme répétés), scène "2006." avec un seul emoji.
- Notes moyennes (estimées) : lisibilité 4 (3 sur la vidéo au nombre coupé) ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5.
- Changé : make_short.py -> taille de police du visuel "number" calculée pour que la valeur finale tienne dans la largeur (marge 90 px, plancher 120 px).
- Test (scripts/2026-11-19_4 rendu dans /tmp, ancien vs nouveau) : 1080x1920, audio, 21,8 s, volume identique (-14,5 dB) ; 8 images comparées : "15 min" entièrement visible, sous-titres et rythme inchangés. Promu (make_short_stable.py = version précédente).
- Note lisibilité avant/après sur ce cas : 3 -> 5.


### 2026-11-20 - Recentrage vertical (scène + sous-titres)
- Constaté (10 vidéos des 19 et 20/11, 6 images pour 6 d'entre elles, volumedetect) : toutes 1080x1920 + audio, 16,9 à 24,2 s, volume moyen -13,5 à -15,2 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : ~40 % de l'écran vide en bas (scène à y=640, sous-titres à 66 %), emojis de taille modeste, paires d'emojis génériques (école + globe, microscope + document), emojis minuscules au début du pop. Sous-titres entiers, "15 min" OK.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5.
- Changé : make_short.py -> centre de scène 640 -> 780, emojis +15 %, barres liées au centre, grille décalée, sous-titres 66 % -> 72,5 % de la hauteur.
- Test (scripts 2026-11-20_3, 2026-11-20_1, 2026-11-19_4, rendus /tmp, ancien vs nouveau) : 1080x1920, audio, durées identiques, volume identique (-13,5/-15,2/-14,5 dB). 6 images par vidéo : sous-titres entiers, barres, nombre "15 min" et emojis bien placés, rythme inchangé. Promu (make_short_stable.py = version précédente).
- Note mise en page avant/après : 3 -> 4.

### 2026-11-21 - Pop des emojis démarrant à 60 %
- Constaté (10 vidéos des 20 et 21/11, 6 images chacune, volumedetect) : toutes 1080x1920 + audio, 18,2 à 24,2 s, volume moyen -13,5 à -15,2 dB, crête -1,1 à -1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : emojis minuscules ou réduits à un point au début de chaque scène (ex. 2026-11-20_2, microscope + document), paires d'emojis génériques (🔁❓, 🏫🌍), sous-titres découpés en fragments orphelins ("A", "I?\"", "IN A"), scènes à un seul emoji, bas d'écran encore vide (volontaire).
- Notes moyennes (estimées) : lisibilité 4 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> taille du pop = 60 % + 40 % de la courbe d'ease, décalage entre emojis 0,10 -> 0,05, durée 0,38 -> 0,25 de scène.
- Test (scripts/2026-11-20_1 rendu dans /tmp, ancien vs nouveau) : 1080x1920, audio, 21,2 s, volume identique (-15,2 dB). Images de début de scène : plus d'emoji minuscule, les 3 emojis visibles dès 0,4 s ; sous-titres et rythme inchangés. Promu (make_short_stable.py = version précédente).
- Note rythme/illustration au début de scène avant/après : 3 -> 4.

### 2026-11-22 - Sous-titres regroupés par unités de sens
- Constaté (vidéos des 21 et 22/11, 6 images chacune pour 5 d'entre elles, volumedetect) : toutes 1080x1920 + audio, 20,6 à 23,3 s, volume moyen -13,5 à -14,1 dB, crête -1,4/-1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : sous-titres finissant sur un mot-outil ("DOMINANT LEFT OR", "THEY FOUND NO", "THE BRAINS OF"), paires d'emojis génériques (🧠🔁 répété en 22_4, 🥶🤷), emojis statiques pendant la phrase, bas d'écran vide (~30 %). Nombres, jauges, barres OK.
- Notes moyennes (estimées) : lisibilité 4 ; illustration 3 ; rythme 3,5 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> pages() : coupe après ponctuation puis découpage optimal (programmation dynamique) en pages de 1 à 3 mots, pénalisant les fins sur mot-outil, les pages d'un mot et les tailles déséquilibrées.
- Test (scripts/2026-11-22_1, ancien vs nouveau, 8 images) : 1080x1920, audio aac, 20,65 s, -13,5 dB identiques ; fins sur mot-outil 4/8 -> 0/8, sous-titres entiers, rythme inchangé. Un 2e rendu (2026-11-22_2) a dépassé le délai de la session et n'a pas été comparé. Promu (make_short_stable.py = version précédente).
- Limite : quelques pages commencent par un mot-outil ("OF 1,011 PEOPLE", "FOR A") ; acceptable. Note lisibilité avant/après : 4 -> 4,5.

### 2026-11-23 - Micro-mouvement continu des emojis
- Constaté (vidéos des 22 et 23/11, 6 images pour 5 d'entre elles, volumedetect) : toutes 1080x1920 + audio, 19,5 à 31,9 s, volume moyen -13,5 à -15,4 dB, crête -1,3 à -1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : emojis quasi immobiles après le pop (bob de 18 px, 6°), paires génériques choisies dans les scripts (✈️🔍 pour "the winners", 🖼️🧮 pour "save 200", 🌍🏛️ pour "African countries", 🆕✨ pour "the fresh"), bas d'écran vide (~25 %). Sous-titres entiers, barres OK.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 3,5 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> emojis : bob 34 px, dérive horizontale, respiration +-5 % avec zoom progressif +6 %, rotation +-10 deg.
- Test (scripts/2026-11-23_3, ancien vs nouveau, 6 images) : 1080x1920, audio, 21,1 s, -13,6 dB identiques ; emojis plus grands/inclinés, sous-titres et barres entiers, aucune coupure. Mesure de mouvement automatique non aboutie : jugement visuel uniquement. Promu (make_short_stable.py = version précédente).
- Note rythme visuel avant/après : 3,5 -> 4 (estimé).
- Nouvelles idées : guide de choix d'emojis précis pour les rédacteurs de scripts (éviter les paires génériques) ; visuel secondaire dans le bas d'écran.

### 2026-11-24 - Transitions variées entre scènes
- Constaté (10 vidéos des 23 et 24/11, 6 images chacune, volumedetect) : toutes 1080x1920 + audio, 18,6 à 31,9 s, volume moyen -13,5 à -14,6 dB, crête -1,2 à -1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : un seul type de transition (flash blanc), paires d'emojis génériques (🎢🏁, ✈️🔍, 🖼️🧮, 🗣️🔁), sous-titres entiers, bas d'écran vide (~25 %).
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 3,5 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> transition() : selon l'indice de scène, flash, glissement horizontal, zoom traversant ou glitch RGB (0,22 s) appliqués au visuel, avant les sous-titres (qui restent intacts).
- Test (scripts/2026-11-24_1, ancien vs nouveau, 12 images aux débuts de scène + rendu complet) : 1080x1920, audio, 22,85 s, -13,5 dB identiques ; sous-titres entiers, rythme visuel plus varié. Défaut mineur : le glissement laisse voir ~1 image d'un liseré de l'autre bord (roll). Promu (make_short_stable.py = version précédente).
- Note rythme avant/après : 3,5 -> 4 (estimé).
- Nouvelles idées : glissement sans liseré (remplissage du fond) ; compteur/jauge visuelle secondaire dans le bas d'écran.

### 2026-11-25 - Égaliseur réactif à la voix dans le bas d'écran
- Constaté (10 vidéos des 24 et 25/11, 6 images chacune en planche, volumedetect pour toutes) : toutes 1080x1920 + audio, 18,6 à 28,1 s, volume moyen -13,5 à -15,2 dB, crête -1,2 à -1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : bas d'écran vide (~30 %) sous les sous-titres, paires d'emojis génériques (🧠🏷️ répété, 🪙🤷, 🚪🔁), fond peu dynamique en bas. Sous-titres entiers, barres/jauges OK, transitions variées OK.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> 31 barres arrondies (couleur d'accent) à y=1595, hauteur pilotée par le niveau RMS de la voix (réactif, avec ondulation par barre).
- Test (scripts/2026-11-25_1, ancien vs nouveau, 8 images + ffprobe) : 1080x1920, audio, 22,12 s, -14,5 dB identiques ; égaliseur visible et animé (plat entre les phrases, large quand la voix parle), sous-titres et emojis inchangés, aucune régression. Promu (make_short_stable.py = version précédente).
- Réserve : l'égaliseur (83 % de la hauteur) peut être légèrement recouvert par l'interface Shorts (titre/boutons) ; à surveiller, remonter à ~80 % si gênant.
- Note rythme/dynamisme du bas avant/après : 3 -> 4 (estimé).
- Nouvelles idées : dictionnaire d'emojis précis par concept (🧠🏷️ générique) ; mot-clé géant en filigrane derrière la révélation.

### 2026-11-26 - Pauses dramatiques (accroche, révélation, chute)
- Constaté (10 vidéos des 25 et 26/11, planches de 6 images, ffprobe, volumedetect) : toutes 1080x1920 + audio, 18,6 à 26,5 s, volume moyen -13,5 à -15,2 dB, crête -1,3 à -1,5 dB (homogène). performance.json : toujours aucune statistique, croisement impossible.
- Défauts : pause uniforme de 0,18 s entre toutes les phrases (révélation non soulignée), paires d'emojis génériques (🧠🏷️ répété, 🎙️😬, 🧍💡➕), scènes à un seul emoji (🪙, 👀), barres à 0 % au début de scène. Sous-titres entiers, égaliseur et transitions OK.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> pauses après l'accroche 0,34 s, avant le dernier fait (révélation) 0,40 s, avant la chute 0,30 s (au lieu de 0,18 s).
- Test (scripts/2026-11-26_3, ancien vs nouveau, 8 images) : 1080x1920, audio, 21,35 s -> 21,85 s, -14,4 -> -14,3 dB, crête -1,5 -> -1,3 dB ; sous-titres entiers, visuels et rythme inchangés. Promu (make_short_stable.py = version précédente). Le gain est auditif : jugé par la durée et le découpage, pas écouté.
- Note rythme de voix avant/après : 3,5 -> 4 (estimé).
- Nouvelles idées : dictionnaire d'emojis précis par concept ; carte année/mot-clé plein écran pour les scènes à un seul emoji.

### 2026-11-27 - Libellés de barres sur deux lignes sans chevauchement
- Constaté (10 vidéos des 26 et 27/11, planches de 6 images, ffprobe, volumedetect) : toutes 1080x1920 + audio, 18,6 à 26,5 s, volume moyen -13,5 à -15,2 dB, crête -1,3 à -1,5 dB. performance.json : toujours aucune statistique, croisement impossible.
- Défauts : libellés de barres qui se chevauchent ("PROMISED REWARD" / "NO REWARD" en 27_4, illisible), paires d'emojis génériques (📖👀, 🧠⚡), count-up du nombre capturé en cours d'animation, espacement irrégulier sur "THE PROMISED-REWARD". Sous-titres entiers, égaliseur, transitions OK.
- Notes moyennes (estimées) : lisibilité 4 (3 sur 27_4) ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> visuel "bars" : libellé coupé en 2 lignes max et police réduite (50 -> 28 px) pour tenir dans la largeur disponible.
- Test (scripts/2026-11-27_4, ancien vs nouveau, 6 images + gros plan) : 1080x1920, audio, 20,06 s, -14,6 dB identiques ; libellés lisibles et séparés, sous-titres et reste inchangés. Promu (make_short_stable.py = version précédente).
- Note lisibilité sur ce cas avant/après : 3 -> 5.

### 2026-11-28 - Limiteur de crête final (écrêtage)
- Constaté (10 vidéos des 27 et 28/11, planches de 6 images, ffprobe, volumedetect) : toutes 1080x1920 + audio, 17,8 à 28,8 s, volume moyen -13,6 à -15,2 dB. Crête -1,3 à -1,5 dB sauf 28_1 : 0,0 dB (true peak +1,2 dBTP, écrêtage). performance.json : toujours aucune statistique par vidéo, croisement impossible.
- Défauts : écrêtage audio 28_1 ; calendrier "July 17" utilisé pour des années (1935, 1960) ; liseré de glissement visible (28_3) ; paires d'emojis génériques (🔁👥) ; libellés de barres encore superposés dans 27_4 (rendue avant le correctif du 27/11).
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 4 ; son 4 (3 sur 28_1) ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> alimiter (limit 0,82, sur-échantillonné) après loudnorm.
- Test (scripts/2026-11-28_1, ancien vs nouveau, 6 images + ffprobe) : 1080x1920, audio, 28,83 s identique ; crête vraie -0,0 -> -1,6 dBTP, max -0,0 -> -1,7 dB, moyen -14,5 dB identique ; visuels/sous-titres identiques. Promu (make_short_stable.py = version précédente).
- Note son sur ce cas avant/après : 3 -> 4,5.

### 2026-11-29 - Carte année plein écran
- Constaté (10 vidéos des 28 et 29/11, planches de 6 images, ffprobe, volumedetect) : toutes 1080x1920 + audio, 16,6 à 28,8 s, volume moyen -13,7 à -14,7 dB, crête -1,4 à -1,7 dB sauf 28_1 (0,0 dB, rendue avant le limiteur du 28/11). performance.json : toujours aucune statistique par vidéo, croisement impossible.
- Défauts : années (1957, 1962) illustrées par clap/journal génériques ou calendrier "July 17" (28_2), paires d'emojis génériques (🧠📚 Moses, 🐴 sans lien, 📖👀), tailles de sous-titres très inégales d'une page à l'autre, haut d'écran un peu vide. Sous-titres entiers, égaliseur, transitions OK.
- Notes moyennes (estimées) : lisibilité 4 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Changé : make_short.py -> nouveau visuel "year" : si la phrase contient une année (1000-2049) et que le visuel prévu est une paire d'emojis, grande année animée (300 px, pop) + filet + 2 petits emojis dessous.
- Test (scripts/2026-11-28_3, ancien vs nouveau, 8 images + ffprobe) : 1080x1920, aac, 22,58 s identique, -14,4 -> -14,3 dB, crête -1,6 -> -0,9 dB (pas d'écrêtage) ; années 1957 et 1962 plein écran lisibles, sous-titres et autres scènes inchangés. Promu (make_short_stable.py = version précédente).
- Note cohérence avec le fond sur les phrases à année avant/après : 2,5 -> 4 (estimé).

### 2026-11-30 - Dictionnaire de concepts pour emojis génériques (NON promu)
- Constaté (10 vidéos des 28 et 29/11, planches de 6 images pour 4 d'entre elles, ffprobe, volumedetect sur les 10) : toutes 1080x1920 + audio, 16,6 à 28,8 s, volume moyen -13,7 à -14,7 dB, crête -1,4 à -1,7 dB (28_1 : 0,0 dB, rendue avant le limiteur). performance.json : toujours aucune statistique par vidéo, croisement impossible.
- Défauts : paires génériques dominantes (🧠 42 occurrences dans scripts/, 🦁🐘 pour "animals", 🔬📈 pour "researchers found", 🏷️🧠, 🥶 vs ❄️), calendrier "July 17" pour "hindsight" (28_2), tailles de sous-titres inégales, haut d'écran vide. Sous-titres entiers, égaliseur, transitions, cartes année OK.
- Notes moyennes (estimées) : lisibilité 4,5 ; illustration 3 ; rythme 4 ; son 4 ; cohérence fond 3 ; différence 3,5 ; faits non revérifiés.
- Essayé : make_short_next.py -> CONCEPTS (~40 motifs mots-clés -> emojis) + concept_emojis() : remplace seulement les emojis génériques d'une scène selon les mots de la phrase.
- Test (scripts/2026-11-29_3, ancien vs nouveau, 8 images + ffprobe) : 1080x1920, aac, 18,25 s, -13,7 dB/-1,6 dB identiques, sous-titres et rythme inchangés. Un 1er essai donnait des scènes à un seul emoji (corrigé). Résultat visuel MITIGÉ : "spoken words" -> 🗣️ plus précis, mais "memory" -> 🗂️💾 pas meilleur que 🧠💡 (concepts abstraits mal servis). Non promu (pas de gain net démontré).
- Suite : retirer/affiner les concepts abstraits (memory, time, look, see, best, test), ne garder que les concrets (objets, animaux, lieux, actions), puis re-tester sur 2-3 scripts.
- Nouvelles idées : mot-clé géant en filigrane pour les concepts abstraits (au lieu d'un emoji faible) ; remplacer le calendrier "July 17" par 🔮/⏪ quand la phrase n'a pas de date.

