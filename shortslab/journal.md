# Shorts Lab – journal d'analyse

Une entrée par jour : vidéos mesurées à 24 h, vidéos bloquées sous 1 000 vues, diagnostic, décisions écrites dans strategy.json.

## 2026-12-14 (passage de 17 h 23)

**Mesure.** 75 vidéos relevées via Metricool (fenêtre 04/12 → 14/12) : 70 YouTube (fruit 15, cake 15, crystal 18, forge 15, frost 7) et 5 TikTok (football 3, debate 2, tier 0).
- Premier passage : perf.json était vide, aucune vidéo n'était dans la fenêtre 22–48 h. Toutes les `views_24h` sont donc la **valeur la plus proche disponible** (relevé à 3,5–10,7 jours d'âge), donc un **majorant** des vues réelles à 24 h. Les verdicts « ok » sont à prendre avec prudence : la plupart des vidéos plafonnent entre 1 000 et 1 400 vues après plusieurs jours.
- **Données manquantes** : Metricool ne renvoie aucune vidéo YouTube publiée après le 11/12 04 h 24 (frost : rien après le 07/12 18 h 48), alors que des Shorts sont programmés chaque jour. Vidéos des 11–14/12 à mesurer aux prochains passages. TikTok tier (8447374) : aucune ligne. TikTok : taux de complétion, temps moyen et part « Pour toi » = null pour toutes les vidéos. YouTube : durée de la vidéo non disponible (pas de métrique) → rétention jugée sur la durée moyenne de visionnage en secondes.

**Verdicts.** 63 ok / 12 bloquées / 0 décollage tardif.
- Meilleures : fruit « What Happens When You Cut a Lemon 10,000 Times? » 9 166 ; fruit « Slicing a Red Apple Until Nothing's Left » 6 196 ; cake « 5,000 Cuts On a Red Velvet Cake » 3 084 ; fruit « 1 Cut vs 100,000 Cuts on a Yellow Watermelon » 2 602.
- Bloquées :
  - crystal HjfcAVjzBFM « Satisfying Rose Glass Orb Cuts: 1, 20, 50, 5,000 » — 2 vues (7 j). Cause : quasi aucune diffusion + titre en liste de nombres peu clair.
  - crystal cjls1PZYELg « 1 Cut vs 50,000 Cuts on an Aqua Glass Block » — 3 vues. Cause : **doublon** de f075qIBXph4 (même titre, publié 7 min plus tôt, 1 162 vues) ; pas de remake (ce serait une 3e copie). Correction = réglages de fond crystal ; à vérifier côté PC : double envoi le 07/12 ~15 h 50.
  - crystal q3wnXaPy_U0 « Satisfying Sapphire Glass Orb Cuts: 1, 5, 200, 5,000 » — 616 vues, durée moy. 3 s. Cause : titre en liste peu clair + final 5 000 coupes peu spectaculaire.
  - crystal VFzypmfSBJU « I Cut an Aqua Glass Orb 10,000 Times » — 889, 5 s. Cause : objet faible (orbes de verre : 3 des 4 orbes de la période sous 1 000).
  - crystal c-XwHuKsaPw « Crushing an Aqua Crystal With 10,000 Cuts » — 901, 6 s. Cause : titre « Crushing … With » peu accrocheur (le même 10 000 sur saphir titré « 10,000 Cuts Through » = 1 214).
  - crystal kcwFkEypeX8 « Satisfying Rose Crystal Cuts: 1, 10, 100, 50,000 » — 908, 5 s. Cause : titre en liste peu clair.
  - frost aH8OeUfTgIA « Violet Ice Ball Cut 5,000 Times ❄️ » — 991, 6 s. Cause : 5 000 coupes pas assez spectaculaire (les 2 vidéos frost les plus faibles sont les deux à 5 000 ; 20 000–50 000 = 1 248–1 380).
  - TikTok football « Olise or Doue? » 159, « Yamal or Doue? » 172, « Messi or Ronaldo? » 647. Cause : duels peu connus du grand public (Doue 2 fois au plus bas) ; seul Messi/Ronaldo approche le seuil. Complétion/temps moyen/part « Pour toi » non fournis.
  - TikTok debate « Is nuclear power too dangerous? » 0, « Should everyone work a 4-day week? » 0 (0 like). Cause : vidéos non distribuées (0 impression) — problème de compte plus que de sujet (compte sans nom « user9084083669611 »). **Action propriétaire : vérifier dans TikTok le statut du compte Sourced Takes (restriction, vidéos en revue, confidentialité).**
- Constat transversal : crystal a la plus faible rétention (3–8 s de durée moyenne contre 8–22 s pour cake/fruit). Le format de titre « Satisfying … Cuts: 1, a, b, N » est bloqué 3 fois sur 3.

**Remakes demandés (6, priorité aux plus bas en vues)** : debate-7717618782000188694-v2 (nuclear, 15/12 15 h 47) ; crystal-HjfcAVjzBFM-v2 (sphere:Rose, s4 50 000, « 1 Cut vs {n} Cuts on {ax} ») ; crystal-q3wnXaPy_U0-v2 (sphere:Sapphire, s4 50 000, « What Happens When You Cut {ax} {n} Times? ») ; crystal-VFzypmfSBJU-v2 (sphere:Aqua, s4 50 000, « 1 Cut vs ») ; crystal-c-XwHuKsaPw-v2 (gem:Aqua, « {n} Cuts Through {ax} ») ; crystal-kcwFkEypeX8-v2 (gem:Rose, « What Happens When You Cut… »).
- Pas de remake : 4-day week (déjà reprogrammé dans Metricool le 15/12 20 h 35 avec une nouvelle accroche), cjls1PZYELg (doublon), frost aH8O (plafond de 6 atteint → corrigé par le réglage frost), football (pas de remake par règle).

**Réglages changés** (strategy.json était vide) :
- crystal : `title_patterns` = ["What Happens When You Cut {ax} {n} Times?", "1 Cut vs {n} Cuts on {ax}", "{n} Cuts Through {ax}", "{x}: 1 Cut vs {n} Cuts"] (formats des meilleures vidéos, toutes chaînes ; supprime le format en liste) ; `prefer_objects` = box:Emerald, gem:Sapphire, sphere:Clear, box:Aqua, box:Ruby (objets crystal ok ≥ 1 100). Aucun objet bloqué 2 fois → pas d'avoid_objects.
- frost : `s4` = [10000, 20000, 50000] (retire 5 000).
- tiktok.football : `prefer_topics` = [messi, ronaldo] ; `avoid_topics` = [doue].
- tiktok.debate : inchangé (la cause est la distribution du compte, pas un réglage).

**Effet des changements précédents** : aucun changement antérieur (premier passage) — base de référence views_24h (approchée) : fruit moy. 2 301, cake 1 609, crystal 918 (1 032 hors les 2 vidéos à 2–3 vues), forge 1 273, frost 1 207 ; football 326 ; debate 0. À comparer aux vidéos publiées après le 15/12.

## 2026-12-15 (passage de 17 h 23)

**Mesure.** 91 relevés via Metricool (fenêtre 05/12 17 h 23 → 15/12 17 h 23) : 84 YouTube (fruit 20, cake 19, crystal 22, forge 18, frost 5) et 7 TikTok (football 3, debate 4, tier 0). 24 vidéos nouvelles dans perf.json.
- **Retard Metricool persistant** : dernière vidéo YouTube renvoyée = cake 14/12 03 h 57 (fruit 13/12 17 h 13, crystal 13/12 02 h 46, forge 12/12 00 h 48, frost 07/12 18 h 48), alors que le planificateur montre des Shorts forge publiés le 15/12. Seules 2 vidéos étaient dans la fenêtre 22–48 h : cake XR7o94W1qGc (37,4 h, 1 199) et TikTok nuclear 7719175777325010198 (26,3 h, 65). MK3rRWhDQ3c relevé à 48,2 h ; les autres nouvelles vidéos (51–104 h) ont `views_24h` = **valeur la plus proche disponible (majorant)**.
- TikTok 4-day week 7719244088205217046 : 21,9 h, 77 vues → jugée au prochain passage. TikTok tier (8447374) : toujours aucune ligne. Football : aucune vidéo depuis le 10/12. Complétion, temps moyen et part « Pour toi » TikTok = null. Durée des vidéos YouTube non fournie.

**Verdicts (22 nouveaux).** 20 ok / 2 bloquées / 2 décollages tardifs.
- Meilleure : cake « I Sliced a Rainbow Cake 5,000 Times » **24 997** (74 h, 15 s de durée moyenne, 76 likes). Puis cake « Slicing a Pistachio Cake Again and Again (100,000 Cuts) » 7 408, fruit « I Cut a Lime 20,000 Times ✂️ » 4 837, cake « Baguette: 1 Cut vs 20,000 Cuts » 3 782, fruit « Pear Under 10,000 Cuts » 2 738, fruit « 1 Cut vs 20,000 Cuts on a Blood Orange » 2 697.
- Ok à la limite : forge (1 037–1 175 ; jJqLuAzEYHU White-Hot Lava Ball 1 037), crystal (1 029–1 133), fruit MK3rRWhDQ3c « 20,000 Cuts On a Red Apple » 1 064 (48 h, 1 like seulement).
- **Bloquées** :
  - crystal 2FzwaSspaKo « 5,000 Cuts Through an Emerald Crystal » (gem:Emerald, sam. 12/12 06 h 53) — 952 vues à 82,5 h, durée moy. 8 s (dans la moyenne haute de crystal), 8 likes (0,84 %, bon). Cause : **final à 5 000 coupes pas assez spectaculaire**. Sur crystal, les 6 vidéos à 5 000 coupes font 769 vues en moyenne (dont 3 bloquées : 2FzwaSspaKo, q3wnXaPy_U0, HjfcAVjzBFM) contre ~1 080 pour 10 000–100 000.
  - TikTok debate 7719175777325010198 « Is nuclear power too dangerous? Pick a side before you watch 👀 » (14/12 15 h 04) — 65 vues à 26,3 h, 0 like, 0 partage. Cause : **distribution faible du compte** Sourced Takes (compte sans nom, 0 like sur 142 vues cumulées pour les 2 vidéos du 14/12) — mieux que 0 vue avant, mais toujours très loin du seuil ; le sujet n'est pas en cause (4-day week au même niveau : 77).
- **Décollages tardifs** : crystal VFzypmfSBJU « I Cut an Aqua Glass Orb 10,000 Times » 889 → 1 018 (114,6 h) ; crystal kcwFkEypeX8 « Satisfying Rose Crystal Cuts: 1, 10, 100, 50,000 » 908 → 1 107 (118,1 h). Crystal plafonne autour de 1 000 et franchit le seuil lentement : les vidéos à ~900 au jour 4 finissent souvent juste au-dessus. Leurs remakes du 14/12 restent valables (le seuil est franchi tard et de peu).
- Toujours bloquées (pas de rejugement) : c-XwHuKsaPw 918, q3wnXaPy_U0 616, HjfcAVjzBFM 2, cjls1PZYELg 3 ; football 159 / 172 / 647 (sans évolution) ; debate du 06/12 et du 10/12 à 0.

**Remakes demandés.**
- crystal-2FzwaSspaKo-v2 (gem:Emerald) : `s4` [50000], même format « {n} Cuts Through {ax} » (seul le nombre de coupes change, pour mesurer l'effet).
- debate nuclear 7719175777325010198 : **pas de nouveau remake**. C'est une republication de la même vidéo (même accroche), déjà couverte par le remake en attente debate-7717618782000188694-v2. Ce remake prévu le 15/12 à 15 h 47 n'apparaît pas dans le planificateur Metricool (créneau passé) → `publish_at_paris` reporté au **16/12 19 h 10** (créneau libre ; 11 h 27 déjà pris par « schools ban phones »). Une 3e copie du même sujet nucléaire sur un compte peu distribué serait du doublon.
- Total remakes dans strategy.json : 7 (aucun de plus de 7 jours).

**Réglages changés.**
- crystal : `s4` = [10000, 20000, 50000, 100000] (retire 5 000 : 3 vidéos bloquées avec la même cause). 1 seul réglage changé aujourd'hui sur crystal.
- Pas d'autre changement : fruit, cake et forge n'ont aucune vidéo bloquée ; frost sans nouvelle donnée ; debate : la cause (distribution du compte) ne se corrige pas par un réglage. **Action propriétaire toujours recommandée : vérifier le statut du compte TikTok Sourced Takes** (nom d'utilisateur par défaut, restriction éventuelle).

**Effet des changements précédents (14/12).** Pas encore mesurable : les changements ont été appliqués au cycle du 14/12 18 h, et Metricool ne renvoie encore aucune vidéo YouTube publiée après le 14/12 03 h 57. Base de référence (views_24h, toutes valeurs connues) : fruit 2 262 (23 vidéos), cake 3 135 (20, dont Rainbow Cake 24 997 ; 2 020 sans elle), crystal 944 (23), forge 1 237 (19), frost 1 207 (7) ; football 326 ; debate 22. Crystal avant changement de titres : à comparer dès que les vidéos du 15/12 seront remontées.
- Note : cake n'a aucune vidéo bloquée et porte la meilleure vidéo du lab — Rainbow Cake, Pistachio Cake, Red Velvet (6 683 et 3 136), Baguette sont les objets les plus forts ; à envisager en `prefer_objects` cake si une vidéo cake se bloque.

## 2026-12-16 (passage de 17 h 23)

**Mesure.** 92 relevés via Metricool (fenêtre 06/12 17 h 23 → 16/12 17 h 23) : 80 YouTube (fruit 19, cake 19, crystal 21, forge 17, frost 4) et 12 TikTok (football 6, debate 6, tier 0). 5 vidéos nouvelles dans perf.json (toutes TikTok).
- **YouTube figé côté Metricool (3e jour)** : aucune vidéo publiée après le 14/12 03 h 57 (cake), et les compteurs des vidéos déjà suivies sont identiques au relevé du 15/12 (ex. c-XwHuKsaPw 918, Rainbow Cake 24 997). Le planificateur montre pourtant des Shorts forge publiés le 16/12 (CQc_VqJWawU 12 h 32, TJXzKgd1110 16 h 17). Le connecteur « all videos » (YTVV) ne remonte rien de plus récent. → **aucun verdict YouTube possible aujourd'hui. Action propriétaire : vérifier/reconnecter YouTube dans Metricool (synchronisation des statistiques bloquée).**
- TikTok tier (8447374) : toujours aucune ligne. Complétion, temps moyen et part « Pour toi » = null pour toutes les vidéos TikTok. Durée des vidéos YouTube non fournie.
- En attente (< 22 h) : debate 7719616775121358102 « 4-day week » (15/12 19 h 35) — 67 vues à 21,8 h.

**Verdicts (5 nouveaux).** 0 ok / 5 bloquées / 0 décollage tardif.
- football 7719446093234179350 « Messi or Ronaldo? » (mar. 15/12 08 h 33) — 231 vues à 32,8 h, 3 likes (1,3 %), 0 partage.
- football 7719517994249981206 « Mbappe or Haaland? » (15/12 13 h 12) — 226 à 28,2 h, 6 likes (2,7 %), 1 partage.
- football 7719597449467235606 « Yamal or Doue? » (15/12 18 h 20) — 217 à 23,0 h, 5 likes (2,3 %), 1 partage.
  - Cause principale (commune) : **duels recyclés**. Messi/Ronaldo et Yamal/Doue sont des republications à l'identique (même description, mêmes sources) des vidéos du 06/12 et du 10/12 ; Messi/Ronaldo tombe de 652 à 231 (-65 %) en republication. Le seul duel neuf (Mbappe/Haaland) fait 226 : le compte plafonne autour de 220 vues par vidéo, sans sujet qui se détache. Yamal/Doue a été publié malgré `avoid_topics: doue` (réglage du 14/12, vidéo probablement rendue avant).
- debate 7719244088205217046 « Should everyone work a 4-day week? » (lun. 14/12 19 h 29) — 77 vues à 45,9 h, 0 like. Cause : **sujet usé + distribution faible du compte** — 3e publication du même sujet (06/12 : 0 vue ; 14/12 : 77 ; 15/12 : 67 à 21,8 h), 0 like sur les trois.
- debate 7719471868431977750 « Should schools ban phones? » (15/12 10 h 13) — 71 vues à 31,2 h, 4 likes (5,6 %, meilleur ratio du compte). Cause : **distribution faible du compte** Sourced Takes (toutes les vidéos debate entre 65 et 77 vues, quel que soit le sujet) ; le sujet engage mieux que les autres.
- Toujours bloquées (pas de rejugement, compteurs YouTube figés) : crystal c-XwHuKsaPw 918, q3wnXaPy_U0 616, HjfcAVjzBFM 2, cjls1PZYELg 3, 2FzwaSspaKo 952 ; frost aH8OeUfTgIA 991 ; football 159 / 172 / 652 ; debate 0 / 0 / 65.

**Remakes demandés.**
- frost-aH8OeUfTgIA-v2 (sphere:Violet) : `s4` [50000], « {n} Cuts Through {ax} ». Correction en attente depuis le 14/12 (plafond de 6 atteint ce jour-là).
- Pas de remake pour les 5 vidéos TikTok du jour : football = pas de remake par règle ; « 4-day week » serait une 4e copie (déjà republiée le 15/12 19 h 35) ; « schools ban phones » est déjà republiée à l'identique le 16/12 11 h 27 (7719846574070942979). Leur correction passe par les réglages ci-dessous.
- debate-7717618782000188694-v2 (nuclear) : absent du planificateur à 17 h 23 → `publish_at_paris` reporté du 16/12 19 h 10 au **17/12 19 h 10** (créneau libre ; seul post Forge du 17/12 = YouTube 07 h 30).
- Total remakes dans strategy.json : 8 (aucun de plus de 7 jours).

**Réglages changés.**
- tiktok.football : `prefer_topics` = [] (était messi, ronaldo : a provoqué la republication du même duel, -65 %) ; `avoid_topics` = [doue, messi, ronaldo] (duels déjà publiés 2 fois). 2 réglages.
- tiktok.debate : `avoid_topics` = [four_day_week] (3 publications, 0 like). 1 réglage.
- YouTube : aucun changement (pas de donnée nouvelle).
- **Actions propriétaire** : (1) reconnecter / vérifier les statistiques YouTube dans Metricool ; (2) compte TikTok Sourced Takes toujours à vérifier (nom par défaut user9084083669611, ~70 vues par vidéo) ; (3) le PC republie des vidéos TikTok identiques (Messi/Ronaldo, Yamal/Doue, 4-day week, schools ban phones) : vérifier qu'il génère un nouveau rendu par publication.

**Effet des changements précédents.**
- tiktok.football (14/12 : prefer messi/ronaldo, avoid doue) : views_24h moyenne avant = 326 (3 vidéos, 06–10/12) ; après = 225 (3 vidéos, 15/12) → **-31 %**. Changement inefficace : remplacé aujourd'hui.
- crystal (14/12 titres + prefer_objects ; 15/12 s4 sans 5 000) et frost (14/12 s4 sans 5 000) : **non mesurable**, aucune vidéo YouTube postérieure au 14/12 03 h 57 dans Metricool. Base de référence inchangée : crystal 944 (23 vidéos), frost 1 207 (7).
- debate : aucun réglage changé auparavant ; moyenne views_24h 22 (3) → 74 sur les 2 jugées aujourd'hui (accroche « Pick a side before you watch » depuis le 14/12), toujours très loin du seuil.

## 2026-12-19 (passage de 17 h 23)

*Pas d'entrée les 17 et 18/12 : la tâche n'a rien poussé ces jours-là.*

**Mesure.** 93 relevés via Metricool (fenêtre 09/12 17 h 23 → 19/12 17 h 23) : 80 YouTube enregistrés (fruit 22, cake 20, crystal 21, forge 12, frost 5 ; 2 lignes fruit publiées avant le début de la fenêtre ignorées, vues partielles) et 13 TikTok (football 7, debate 6, tier 0). 35 vidéos nouvelles dans perf.json.
- **Les statistiques YouTube sont débloquées** (figées du 14 au 16/12), mais la dernière vidéo renvoyée date du 17/12 04 h 12 (Pear 100,000). Aucune vidéo n'était dans la fenêtre 22–48 h : toutes les nouvelles vidéos (61–124 h) ont `views_24h` = **valeur la plus proche disponible (majorant)**.
- L'heure de publication renvoyée par Metricool (YTVP02/TKPO02) est en **UTC** : le planificateur montre Pear 100,000 à 04 h 12 (Paris) pour 03 h 12 dans les statistiques. Les âges du jour sont calculés en UTC. Les entrées précédentes avaient traité cette heure comme l'heure de Paris (écart d'1 h).
- **Planificateur Metricool (lecture seule)** : aucun post programmé ou publié après le 17/12 sur les 5 marques (YouTube comme TikTok). Les posts du 17/12 avaient été créés le 14/12 vers 15 h. **3 Shorts du 17/12 ont échoué** avec l'erreur YouTube « Quota exceeded … Video Uploads per day » : forge « 1 Cut vs 10,000 Cuts on an Ember Lava Ball » (07 h 30), fruit « Green Apple: 1 Cut vs 50,000 Cuts », cake « I Sliced a Strawberry Cake 5,000 Times » (08 h 35). Aucun TikTok depuis le 16/12 13 h 07. Tier (8447374) : toujours aucune ligne.
- Complétion, temps moyen et part « Pour toi » TikTok = null. Durée des vidéos YouTube non fournie : la rétention est lue en durée moyenne absolue (s).

**Verdicts (36 nouveaux).** 24 ok / 12 bloquées / 0 décollage tardif.
- Meilleures : cake « Slicing a Rainbow Cake Again and Again (20,000 Cuts) » **7 395** (120 h, 12 s, 25 likes) ; fruit « 1 Cut vs 50,000 Cuts on a Watermelon » 2 998 ; frost « Glacier Blue Ice Ball Cut 5,000 Times ❄️ » 2 276 ; fruit « Lemon Under 10,000 Cuts » 1 801. Fruit : 10/10 ok (1 099–2 998). Frost : 5/5 ok (1 219–2 276).
- Crystal ok de justesse (1 001–1 227 à 94–116 h) : JsI9f9WNr8c, I7qm4wsxD7g, JOqjOXq4z2Q, jKV99gbe9Mo, ovBC1qUDgMM, BuuxCTM-JdU.
- **Bloquées** :
  - forge CQc_VqJWawU « Magma Rock Cut 20,000 Times 🔥 » (box:Magma, mer. 16/12 12 h 32 Paris) — **1 vue** à 77 h, 0 like. Cause : **vidéo non distribuée**.
  - forge q3eTgqWyfu0 « Magma Lava Log: 1 Cut vs 50,000 Cuts » (cylinder:Magma, 15/12 22 h 43) — **1 vue** à 91 h, 1 s de visionnage. Cause : **vidéo non distribuée**.
  - forge g02l0q0V97s « Cutting a Molten Magma Rock Until It's Dust (5,000 Cuts) » (box:Molten, 15/12 02 h 19) — **4 vues** à 111 h. Cause : **vidéo non distribuée**. Ce sont les 3 derniers Shorts forge, et les 12 précédents faisaient tous plus de 1 000 vues avec les mêmes objets : le problème n'est pas le contenu, la chaîne a cessé d'être diffusée à partir du 15/12.
  - cake EqCRoXl1O9Y « Strawberry Cake: 1 Cut vs 10,000 Cuts » (strawberry_cake, 16/12 15 h 04) — **6 vues** à 74 h, 0 like. Cause : **vidéo non distribuée**.
  - cake I8lggg_NcaY « Caramel Cake Cut 5,000 Times 🍰 » (caramel_cake, 15/12 18 h 14) — **6 vues** à 95 h, 2 s de visionnage. Cause : **vidéo non distribuée** (les 2 derniers Shorts cake, alors que les autres cake sont tous au-dessus de 1 000).
  - cake ofhUUTio7eE « 1 Cut vs 50,000 Cuts on a Red Velvet Cake » (red_velvet, mar. 15/12 12 h 07) — 974 à 101 h, 11 s, 1 like (0,1 %). Cause : **titre « 1 Cut vs … on a » moins accrocheur** : le même gâteau a fait 6 664 en « I Sliced a Red Velvet Cake 20,000 Times » et 3 142 en « 5,000 Cuts On a Red Velvet Cake ».
  - crystal iQHlUd3ul1U « Satisfying Sapphire Crystal Cuts: 1, 10, 50, 100,000 » (gem:Sapphire, 15/12 07 h 26) — 948 à 106 h, 7 s. Cause : **titre en liste de nombres peu clair**.
  - crystal PFkN7Fv8SkA « Satisfying Sapphire Glass Orb Cuts: 1, 5, 100, 50,000 » (sphere:Sapphire, 15/12 04 h 31) — 996 à 109 h, 6 s, 3 likes. Cause : **objet peu attirant**, l'orbe saphir étant bloqué pour la 2e fois (q3wnXaPy_U0 : 616). Le titre est aussi en liste.
  - TikTok football 7719887864070212887 « Messi or Ronaldo? » (16/12 14 h 07) — 231 à 75 h, 3 likes ; football 7719820808138296598 « Pedri or Bellingham? » (16/12 09 h 47) — 220 à 80 h, 9 likes (4,1 %, meilleur ratio du compte), 1 partage. Cause : **compte plafonné autour de 225 vues**. Ni le duel (neuf ou republié) ni l'heure n'y changent rien. Messi/Ronaldo a été publié une 3e fois malgré `avoid_topics: messi` (vidéo programmée avant le 16/12).
  - TikTok debate 7719846574070942979 « Should schools ban phones? » (16/12 11 h 27) — 72 à 78 h, 1 like ; debate 7719616775121358102 « Should everyone work a 4-day week? » (15/12 20 h 35) — 67 au relevé de 21,8 h (le plus proche de 24 h). Cause : **sujet republié à l'identique sur un compte peu distribué** (2e copie de schools, 3e copie de 4-day week ; toutes les vidéos debate restent entre 65 et 77 vues).
- Toujours bloquées (pas de rejugement) : crystal 2FzwaSspaKo 953, c-XwHuKsaPw 921.

**Remakes demandés (6, plafond atteint, priorité aux vues les plus basses).**
- forge-CQc_VqJWawU-v2 (box:Magma) : titre « 1 Cut vs {n} Cuts on {ax} ».
- forge-q3eTgqWyfu0-v2 (cylinder:Magma) : `s4` [20000], « I Cut {ax} {n} Times ».
- forge-g02l0q0V97s-v2 (box:Molten) : `s4` [50000], « {n} Cuts Through {ax} ».
- cake-EqCRoXl1O9Y-v2 (strawberry_cake) : `s4` [20000], « I Sliced {ax} {n} Times ».
- cake-I8lggg_NcaY-v2 (caramel_cake) : `s4` [50000], « 1 Cut vs {n} Cuts on {ax} » (même gâteau : 1 246).
- crystal-iQHlUd3ul1U-v2 (gem:Sapphire) : « {n} Cuts Through {ax} ».
- Sans remake (plafond ou doublon), corrigées par les réglages : cake ofhUUTio7eE (titres cake), crystal PFkN7Fv8SkA (orbe saphir déjà en remake via crystal-q3wnXaPy_U0-v2 → `avoid_objects`), football ×2 (pas de remake par règle), debate ×2 (une nouvelle copie serait la 3e ou la 4e du même sujet → `avoid_topics`).
- debate-7717618782000188694-v2 (nuclear) : ni publié ni programmé (planificateur vide) → `publish_at_paris` reporté au **20/12 19 h 10**.
- Total remakes dans strategy.json : 14 (aucun de plus de 7 jours, les plus anciens datent du 14/12).

**Réglages changés.**
- cake : `prefer_objects` = [rainbow_cake, red_velvet, pistachio_cake, baguette] ; `title_patterns` = [« I Sliced {ax} {n} Times », « Slicing {ax} Again and Again ({n} Cuts) », « {x}: 1 Cut vs {n} Cuts »] (titres des vidéos à 3 958–25 118).
- forge : `prefer_objects` = [cylinder:Ember, cylinder:Golden, sphere:Ember, sphere:Molten] ; `title_patterns` = [« 1 Cut vs {n} Cuts on {ax} », « I Cut {ax} {n} Times », « {n} Cuts Through {ax} »] (titres des forge à 1 185–1 428).
- crystal : `avoid_objects` = [sphere:Sapphire] (bloqué 2 fois) ; `prefer_objects` sans gem:Sapphire (948 aujourd'hui), avec box:Rose (1 180).
- tiktok.football : `avoid_topics` + mbappe, haaland, pedri, bellingham, olise (tous les duels déjà publiés plafonnent à 160–232) pour forcer des duels inédits.
- tiktok.debate : `avoid_topics` = [four_day_week, schools_phones].
- **Actions propriétaire** : (1) **la chaîne de production semble à l'arrêt** : rien n'est programmé ni publié après le 17/12 sur les 5 marques. Vérifier le PC (cycle de 18 h) et la tâche « Shorts Lab - programmation Metricool ». (2) Quota d'envoi YouTube dépassé le 17/12 (3 Shorts en erreur) : réduire `shorts_per_day` ou étaler les envois si l'erreur revient. (3) Forge et cake : 3 et 2 Shorts consécutifs à ≈0 vue. Vérifier dans YouTube Studio leur statut (restriction, « contenu réutilisé », visibilité). (4) Comptes TikTok Sourced Takes (~70 vues) et Rage FC (~225) : distribution plafonnée.

**Effet des changements précédents.** Moyenne des `views_24h` (avant = publiées avant le 14/12 18 h ; après = publiées ensuite, valeurs majorantes à 61–124 h) :
- crystal (14/12 titres et prefer_objects ; 15/12 s4 sans 5 000) : 944 (23) → 1 055 (8), **+12 %**. Mais aucun titre « après » ne suit les nouveaux modèles, et jKV99gbe9Mo est encore à 5 000 coupes : ces vidéos étaient très probablement rendues et programmées avant les changements (les posts du 17/12 ont été créés dans Metricool le 14/12 vers 15 h). **Effet non attribuable.**
- frost (14/12 s4 sans 5 000) : 1 207 (7) → 1 461 (5), +21 %. Même réserve : la meilleure frost après le changement est justement à 5 000 coupes (TrR6iSfHx5E, 2 276). Le retrait de 5 000 n'est pas confirmé par les données.
- football (14/12 puis 16/12) : 326 (3) → 225 (5), -31 %. Changements du 16/12 non mesurables (aucun TikTok depuis).
- debate : 22 (3) → 72 (4). Pas de réglage changé avant le 16/12.
- Pour comparaison (aucun réglage changé) : fruit 2 172 → 1 515 ; cake 3 337 → 621 et forge 1 237 → 2, tirés vers le bas par les vidéos non distribuées.

## 2026-12-20 (passage de 17 h 23)

**Mesure.** 90 relevés via Metricool (fenêtre 10/12 17 h 23 → 20/12 17 h 23) : 77 YouTube (fruit 21, cake 19, crystal 20, forge 12, frost 5) et 13 TikTok (football 7, debate 6, tier 0). **5 vidéos nouvelles** dans perf.json, absentes des statistiques lors des passages précédents : fruit t_y3WvX0DMY (17/12 11 h 16 UTC), cake VTWRXsetzPE (17/12 14 h 23), cake p0qXURWpjyQ (15/12 16 h 18), crystal fx_rt_dHF00 (17/12 08 h 31), forge TJXzKgd1110 (16/12 15 h 17). Toutes ont 74–120 h : `views_24h` = **valeur la plus proche disponible (majorant)**.
- **Toujours aucune vidéo publiée après le 17/12** (dernière : cake Blueberry, 17/12 15 h 23 Paris). Planificateur Metricool (lecture seule) : aucun post programmé du 18 au 23/12 sur les 5 marques. Les posts du 17/12 (créés le 14/12) sont soit publiés soit en erreur « Quota exceeded … Video Uploads per day » (forge Ember Lava Ball, fruit Green Apple, cake Strawberry 5,000). TikTok : rien depuis le 16/12 ; tier (8447374) toujours sans ligne.
- **Baisse de vues sur 3 vidéos anciennes** (YouTube a retiré des vues) : cake wOnusq0JM4s « Bread Loaf: 1 Cut vs 50,000 Cuts » 1 584 → 244 ; crystal gaapZi0D29A « 5,000 Cuts Through a Clear Crystal » 1 022 → 39 ; forge bRWn--SShb0 « Molten Magma Rock: 1 Cut vs 5,000 Cuts » 1 023 → 39. Verdicts « ok » conservés (pas de rejugement), mais ces vues étaient probablement jugées non valides par YouTube.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie (rétention lue en durée moyenne absolue).

**Verdicts (5 nouveaux).** 1 ok / 4 bloquées / 0 décollage tardif.
- ok : fruit t_y3WvX0DMY « What Happens When You Cut a Lime 20,000 Times? » **2 544** à 77 h (10 s, 8 likes) — meilleure vidéo du jour.
- **Bloquées** (toutes ≈0 vue, cause commune : **vidéo non distribuée**, pas le contenu) :
  - crystal fx_rt_dHF00 « I Cut a Topaz Crystal 100,000 Times » (gem:Topaz, jeu. 17/12 09 h 31 Paris) — **1 vue** à 80 h, 3 s, 0 like. 1er Short crystal à ≈0 vue (les 8 précédents : 946–1 222).
  - forge TJXzKgd1110 « I Cut a Molten Lava Log 100,000 Times » (cylinder:Molten, mer. 16/12 16 h 17) — **1 vue** à 97 h, 2 s. 4e Short forge consécutif à ≈0 vue.
  - cake p0qXURWpjyQ « I Sliced a Yule Log 100,000 Times » (yule_log, mar. 15/12 17 h 18) — **2 vues** à 120 h, 2 s.
  - cake VTWRXsetzPE « Slicing a Blueberry Cake Again and Again (50,000 Cuts) » (blueberry_cake, jeu. 17/12 15 h 23) — **3 vues** à 74 h, 1 s. Cake : 4 Shorts consécutifs à ≈0 vue depuis le 15/12 17 h, alors que le même format a fait 7 577 (Rainbow) le 14/12.
- Fruit et frost restent distribués (fruit 9/9 ok après le 14/12, frost 5/5 ok).
- Vidéos déjà jugées : aucune bloquée n'a franchi 1 000 vues aujourd'hui (football 220–232, debate 71–72, crystal iQHlUd3ul1U 946, PFkN7Fv8SkA 998, ofhUUTio7eE 963).

**Remakes demandés (4).** forge-TJXzKgd1110-v2 (cylinder:Molten, `s4` [20000], « 1 Cut vs {n} Cuts on {ax} ») ; crystal-fx_rt_dHF00-v2 (gem:Topaz, `s4` [50000], « 1 Cut vs {n} Cuts on {ax} ») ; cake-p0qXURWpjyQ-v2 (yule_log, `s4` [20000], « Slicing {ax} Again and Again ({n} Cuts) ») ; cake-VTWRXsetzPE-v2 (blueberry_cake, `s4` [20000], « I Sliced {ax} {n} Times »).
- debate-7717618782000188694-v2 (nuclear) : toujours ni publié ni programmé → reporté au **21/12 19 h 10**.
- Aucun des 14 remakes précédents n'a été rendu ni programmé (aucune vidéo après le 17/12). Total dans strategy.json : 18 (aucun de plus de 7 jours).

**Réglages changés (1 par chaîne).** `shorts_per_day` : fruit 2, frost 1, cake 1, forge 1, crystal 1 (6 envois/jour au total). Raison : la cause « non distribuée » revient sur 4 vidéos cake, 4 forge et 1 crystal, et les envois du 17/12 ont dépassé le quota d'envoi YouTube de l'API (projet commun aux 5 chaînes). On limite le volume et on garde 2 Shorts/jour pour la chaîne qui marche le mieux (fruit). TikTok : aucun changement (aucune donnée nouvelle).

**Actions propriétaire.** (1) **La production est à l'arrêt depuis le 17/12** : rien n'est programmé ni publié. Vérifier le PC (cycle de 18 h) et la tâche « Shorts Lab - programmation Metricool ». (2) Dans YouTube Studio, vérifier le statut des chaînes cake, forge et désormais crystal (restriction, « contenu réutilisé », avertissement) : les nouvelles vidéos y font 1 à 8 vues. (3) YouTube a retiré des vues sur 3 anciennes vidéos (1 000–1 600 → 39–244) : vérifier les sources de trafic.

**Effet des changements précédents.** Moyenne des `views_24h` (avant = publiées avant le 14/12 17 h ; après = publiées ensuite, majorants à 61–124 h) :
- crystal (14/12 et 15/12) : 944 (23) → 938 (9), médiane 1 017. Effet nul ; non attribuable (vidéos créées dans Metricool le 14/12 vers 15 h, avant les changements).
- frost (14/12 s4 sans 5 000) : 1 207 (7) → 1 461 (5). Non attribuable (la meilleure est à 5 000 coupes).
- cake et forge (19/12 titres et prefer_objects) : **non mesurables**, aucune vidéo publiée depuis. Pour mémoire : cake 3 337 → 444 (médiane 6), forge 1 237 → 2, tirés par la non-distribution.
- football (14/12 et 16/12) : 326 (3) → 225 (5) ; debate (16/12 et 19/12) : 22 (3) → 72 (4). Changements du 19/12 non mesurables (aucun TikTok depuis le 16/12).
- Sans changement : fruit 2 172 (25) → 1 629 (9).

## 2026-12-21 (passage de 17 h 23)

**Mesure.** 72 relevés via Metricool (fenêtre 11/12 17 h 23 → 21/12 17 h 23) : 62 YouTube (fruit 20, cake 15, crystal 14, forge 8, frost 5) et 10 TikTok (football 5, debate 5, tier 0). Toutes ces vidéos étaient déjà dans perf.json : **aucune vidéo nouvelle**, donc aucun nouveau `views_24h`.
- **Production à l'arrêt depuis 4 jours** : dernière vidéo publiée le 17/12 (cake Blueberry, 15 h 23 Paris) ; TikTok rien depuis le 16/12 ; tier (8447374) toujours sans ligne. Planificateur Metricool (lecture seule) : **aucun post programmé du 18 au 23/12 sur les 5 marques**.
- **Nouvelles baisses de vues sur des vidéos anciennes** (YouTube retire des vues) : fruit 8chEBV9Pz-c « Kiwi: 1 Cut vs 50,000 Cuts » 1 350 → 237 ; cake xblWfPQ9tqM « Slicing a Strawberry Roll Again and Again (20,000 Cuts) » 1 326 → 318 ; cake kgkbaLbbxuQ « I Sliced a Red Velvet Cake 20,000 Times » 6 664 → 4 947. Verdicts « ok » conservés (pas de rejugement). Avec les 3 baisses d'hier, 6 vidéos ont perdu des vues en 2 jours.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.

**Verdicts.** 0 nouveau (aucune vidéo n'a atteint 22 h sans `views_24h`). Décollage tardif : aucun (bloquées toujours sous 1 000 : crystal PFkN7Fv8SkA 998, ofhUUTio7eE cake 963, iQHlUd3ul1U 946, 2FzwaSspaKo 953 ; cake/forge/crystal non distribuées 1–8 ; football 220–233 ; debate 65–77).

**Remakes demandés.** Aucun nouveau (aucune nouvelle vidéo bloquée).
- debate-7717618782000188694-v2 (nuclear) : toujours ni publié ni programmé → `publish_at_paris` reporté au **22/12 19 h 10**.
- 18 remakes en attente, aucun rendu ni programmé. Les 6 entrées ajoutées le 14/12 (debate nuclear, crystal HjfcAVjzBFM, q3wnXaPy_U0, VFzypmfSBJU, c-XwHuKsaPw, kcwFkEypeX8) ont 7 jours aujourd'hui : elles seront retirées au passage du 22/12 si elles n'ont pas été produites.

**Réglages changés.** Aucun : pas de donnée nouvelle depuis les changements des 19 et 20/12, qui restent à mesurer dès que la production reprend.

**Actions propriétaire.** (1) **Relancer la production** : vérifier le PC (cycle de 18 h), le téléchargement de strategy.json et la tâche « Shorts Lab - programmation Metricool » ; rien n'est publié ni programmé depuis le 17/12. (2) Dans YouTube Studio, vérifier les sources de trafic et le statut des chaînes : YouTube retire des vues sur des vidéos anciennes (6 vidéos en 2 jours) et les nouvelles vidéos cake, forge et crystal font 1 à 8 vues.

**Effet des changements précédents.** Aucune vidéo publiée depuis le 17/12 : les moyennes de `views_24h` sont identiques à celles du 20/12 (crystal 944 → 938, frost 1 207 → 1 461, non attribuables ; changements cake, forge, football, debate et `shorts_per_day` des 19 et 20/12 **non mesurables**).

## 2026-12-22 (passage de 17 h 23)

**Mesure.** 67 relevés via Metricool (fenêtre 12/12 17 h 23 → 22/12 17 h 23) : 52 YouTube (fruit 15, cake 13, crystal 14, forge 5, frost 5) et 10 TikTok (football 5, debate 5, tier 0). **1 vidéo nouvelle** : crystal xcUSIGzH4hQ « Emerald Crystal: 1 Cut vs 20,000 Cuts » (mer. 16/12 23 h 41 Paris), absente des statistiques lors des passages précédents ; 137,7 h → `views_24h` = valeur la plus proche disponible (majorant).
- **La production a repris** : le PC a créé le 22/12 vers 02 h 42 une série de posts dans Metricool (lecture seule) pour le 22 au 24/12 : fruit 4, cake 6, crystal 5, forge 4, frost 5 et TikTok (football 2, debate 3). La plupart des **remakes** demandés sont rendus et programmés : cake Strawberry (23/12 09 h 28), Caramel (24/12 12 h 49), Yule Log (24/12 23 h 46), Blueberry (publié 22/12 15 h 46, titre « How Many Pieces From a Blueberry Cake? 20,000 Cuts ») ; forge Magma Rock (22/12 17 h 34), Magma Lava Log (23/12 02 h 00), Molten Magma Rock (23/12 12 h 45), Molten Lava Log (23/12 21 h 44) ; crystal Sapphire Crystal (23/12 16 h 16), Topaz Crystal (24/12 07 h 05) ; debate nuclear (22/12 20 h 40).
- **Quota d'envoi YouTube encore dépassé** ce matin : frost « 50,000 Cuts Through a Violet Ice Ball » (07 h 12) et crystal « 50,000 Cuts Through an Emerald Crystal » (08 h 51) en erreur « Quota exceeded … Video Uploads per day » — ce sont les remakes frost-aH8OeUfTgIA-v2 et crystal-2FzwaSspaKo-v2, **non publiés**. 10 envois YouTube sont programmés entre le 22/12 09 h et le 23/12 09 h Paris : risque de nouvelles erreurs.
- **Nouvelles baisses de vues** (YouTube retire des vues) : forge 8o9weA-FCbg « Red Glow, 50,000 Cuts: Ember Lava Ball » 1 163 → 267 ; crystal 2FzwaSspaKo 953 → 734. Verdicts conservés.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.

**Verdicts (1 nouveau).** 0 ok / 1 bloquée / 0 décollage tardif.
- **Bloquée** : crystal xcUSIGzH4hQ « Emerald Crystal: 1 Cut vs 20,000 Cuts » (gem:Emerald, 20 000 coupes, mer. 23 h 41) — **1 vue** à 138 h, 1 s de visionnage, 0 like. Cause : **vidéo non distribuée** (comme fx_rt_dHF00 publiée 10 h plus tard ; les 9 crystal précédentes ont fait 946–1 222). Le contenu n'est pas en cause : l'objet (émeraude) et 20 000 coupes ont déjà dépassé 1 000 sur la chaîne.
- Décollage tardif : aucun (bloquées encore sous 1 000 : PFkN7Fv8SkA 998, ofhUUTio7eE 963, iQHlUd3ul1U 946 ; non distribuées cake/forge/crystal 1–8 ; football 220–234 ; debate 65–77).

**Remakes demandés (1).** crystal-xcUSIGzH4hQ-v2 (gem:Emerald, `s4` [50000], « {n} Cuts Through {ax} », recette de « 50,000 Cuts Through an Emerald Glass Orb », 1 068).
- **Retirés (plus de 7 jours, ajoutés le 14/12)** : debate-7717618782000188694-v2 (programmé ce soir 20 h 40, donc produit), crystal-HjfcAVjzBFM-v2, q3wnXaPy_U0-v2, VFzypmfSBJU-v2, c-XwHuKsaPw-v2, kcwFkEypeX8-v2 (ces 5 crystal n'apparaissent pas dans le planificateur : jamais produits). Restent 13 entrées.

**Réglages changés (1).** crystal `title_patterns` : retrait de « {x}: 1 Cut vs {n} Cuts » (restent « What Happens When You Cut {ax} {n} Times? », « 1 Cut vs {n} Cuts on {ax} », « {n} Cuts Through {ax} »). La cause « non distribuée » touche désormais 2 crystal ; c'est surtout un problème de diffusion, mais ce format « Objet: 1 Cut vs » est aussi celui de 3 Shorts non distribués sur 3 chaînes (crystal Emerald, forge Magma Lava Log, cake Strawberry) alors que « 1 Cut vs {n} Cuts on {ax} » reste à 1 222 sur crystal. Correction à faible confiance, à mesurer.

**Actions propriétaire.** (1) **Quota d'envoi YouTube** : 2 remakes en erreur ce matin et 10 envois prévus sur les prochaines 24 h ; étaler ou réduire (remakes + `shorts_per_day` ≈ 6 envois/jour maximum d'après les erreurs). (2) **avoid_topics TikTok non appliqués** : les posts créés le 22/12 reprennent olise/doue, pedri/bellingham (football) et schools_phones, four_day_week (debate), tous en `avoid_topics`. Vérifier la correspondance entre identifiants de sujets (« pedri-bellingham ») et la liste dans lab/strategy.py. (3) YouTube Studio : vérifier le statut des chaînes cake, forge et crystal (Shorts à 1–8 vues) et les sources de trafic (vues retirées sur 8 vidéos en 3 jours).

**Effet des changements précédents.** Moyenne des `views_24h` (avant = publiées avant le 14/12 17 h ; après = publiées ensuite, majorants) :
- crystal (14/12, 15/12, 20/12) : 944 (23) → 844 (10), médiane 1 009 ; la baisse vient des 2 vidéos non distribuées. Non attribuable (vidéos créées avant les changements).
- frost : 1 207 (7) → 1 461 (5), inchangé. Cake, forge, football, debate et `shorts_per_day` (19–20/12) : **toujours non mesurables** ; premières vidéos produites après ces changements publiées aujourd'hui, mesurables à partir du 23–24/12.
- Sans changement : fruit 2 172 (25) → 1 629 (9).

## 2026-12-23 (passage de 17 h 24)

**Mesure.** 59 relevés via Metricool (fenêtre 13/12 17 h 24 → 23/12 17 h 24) : 44 YouTube (fruit 13, cake 10, crystal 12, forge 4, frost 5) et 15 TikTok (football 7, debate 8, tier 0). **5 TikTok nouveaux** (publiés le 22/12). **Aucune donnée YouTube après le 17/12** : les 12 Shorts publiés les 22 et 23/12 (statut PUBLISHED dans le planificateur, lecture seule) sont absents des statistiques Metricool, y compris sur la fenêtre 21–23/12 et via le connecteur « all videos » (YTVV, retard de données). Ils sont ajoutés à perf.json sans relevé (« vues non disponibles ») : fruit 2TqTPiX8ZzM Cucumber ; cake 7MtI9txZUBE Blueberry (remake), 9I822CoypTA Bread Loaf, 2hYAdLLuDH8 Pistachio, jTZgQkw9oP8 Strawberry (remake) ; crystal aPpFORJjNRQ Clear Glass Orb, R5ECuPRl3c0 Sapphire (remake) ; forge xLWeMwLCf9s Magma Rock (remake), V5L6bLminQA Molten Magma Rock (remake) ; frost EtrIz0RU8Oc, lU4lN2e_lj4, cfd5fh0SE-g. 4 d'entre eux ont déjà 22–27 h : leur `views_24h` sera la valeur la plus proche disponible dès que Metricool les renverra.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Nouvelles baisses de vues** (YouTube retire des vues) : crystal QDGXUlySDIQ « 50,000 Cuts Through an Emerald Glass Orb » 1 068 → 139 ; crystal i_I9hcC-61s « Aqua Glass Orb Under 10,000 Cuts » 1 160 → 270. Verdicts « ok » conservés. 10 vidéos ont perdu l'essentiel de leurs vues en 4 jours.
- **Quota d'envoi YouTube** : sur la journée de quota 22/12 09 h → 23/12 09 h Paris, 10 envois programmés, 2 en erreur « Video Uploads per day » (forge « I Cut a Magma Lava Log 20,000 Times » 02 h 00 = remake forge-q3eTgqWyfu0-v2 ; crystal « Ruby Glass Block: 1 Cut vs 100,000 Cuts » 07 h 36), en plus des 2 erreurs du 22/12 matin (frost Violet, crystal Emerald). 4 vidéos rendues non publiées.

**Verdicts (4 nouveaux, tous TikTok).** 0 ok / 4 bloquées / 0 décollage tardif.
- football 7722113400230251798 « Pedri or Bellingham? » (22/12 14 h 03 Paris) — **236** à 27,3 h, 8 likes (3,4 %), 0 partage, 22 s.
- football 7722042393784110358 « Olise or Doue? » (22/12 09 h 28) — **223** à 31,9 h, 10 likes (4,5 %), 0 partage, 22 s.
- debate 7722142193296870679 « Should everyone work a 4-day week? » (22/12 15 h 55) — **71** à 25,5 h, 2 likes, 0 partage, 25 s.
- debate 7722068181380009238 « Should schools ban phones? » (22/12 11 h 08) — **71** à 30,3 h, 3 likes, 0 partage, 25 s.
- Pas encore jugée : debate 7722215631956872470 nuclear (remake, 22/12 20 h 40) — 73 vues à 20,7 h.
- Décollage tardif : aucun (bloquées toujours sous 1 000 : PFkN7Fv8SkA 998, ofhUUTio7eE 963, iQHlUd3ul1U 946 ; cake/forge/crystal non distribuées 1–8 ; football 220–236 ; debate 65–77).

**Causes.**
- football ×2 : **duels déjà publiés** (Pedri/Bellingham 3e fois, Olise/Doue 2e fois) → audience déjà servie ; le compte plafonne à 220–236 sur 7 vidéos. Les `avoid_topics` (noms seuls : pedri, olise…) n'ont pas été appliqués : le PC identifie les duels par « pedri-bellingham ».
- debate ×2 : **compte plafonné à ≈70 vues quel que soit le sujet** (11 vidéos d'affilée entre 65 et 77, nucléaire compris) et sujets recyclés (4-day week 5e publication, schools phones 4e). Likes faibles (0–4), 0 partage : sujet peu clivant pour ce public ou compte non poussé (pseudo par défaut « user9084083669611 »).

**Remakes demandés (2).** debate-7722068181380009238-v2 (schools_phones, 24/12 11 h 10) ; debate-7722142193296870679-v2 (four_day_week, 24/12 19 h 10, test d'un créneau du soir). `changes` vide. Football : pas de remake (règle).
- **Retiré (plus de 7 jours)** : crystal-2FzwaSspaKo-v2 (ajouté le 15/12 ; rendu mais en erreur de quota le 22/12, jamais publié). frost-aH8OeUfTgIA-v2 (16/12, aussi en erreur de quota) sera retiré demain. Total : 14 entrées.

**Réglages changés (2).**
- tiktok.football `avoid_topics` : ajout des identifiants de duel déjà publiés (messi-ronaldo, pedri-bellingham, olise-doue, mbappe-haaland, yamal-doue, doue-yamal, yamal) en plus des noms seuls.
- tiktok.debate `per_day` = 1 (3 par jour jusqu'ici, tous à ≈70 vues, avec recyclage des 3 mêmes sujets).

**Actions propriétaire.** (1) **Quota YouTube** : 4 envois en erreur en 2 jours ; les remakes s'ajoutent aux 6 Shorts/jour. Étaler les envois ou demander une hausse de quota sur le projet Google Cloud. (2) TikTok debate : changer le pseudo par défaut, compléter le profil et ajouter des sujets inédits (seuls nuclear, four_day_week, schools_phones existent). (3) YouTube Studio : vérifier les sources de trafic (vues retirées sur 10 vidéos) et le statut de cake, forge, crystal.

**Effet des changements précédents.** Moyenne des `views_24h` :
- football (19/12, `avoid_topics` noms seuls) : 225 (5, 15–16/12) → 230 (2, 22/12). **Non appliqué** (les 2 vidéos du 22/12 portent des duels évités) → inefficace, remplacé aujourd'hui.
- debate (19/12, `avoid_topics` four_day_week, schools_phones) : 72 (4) → 71 (2). **Non appliqué** (les deux sujets ont été republiés).
- cake, forge, crystal (19–22/12) et `shorts_per_day` (20/12) : **non mesurables**, les Shorts publiés depuis le 22/12 n'ont pas encore de statistiques dans Metricool.
- Sans changement : fruit 2 172 (25) → 1 629 (9) ; frost 1 207 (7) → 1 461 (5).

## 2026-12-24 (passage de 17 h 25)

**Mesure.** 54 relevés via Metricool (fenêtre 14/12 17 h 24 → 24/12 17 h 24) : 39 YouTube (fruit 11, cake 9, crystal 10, forge 4, frost 5) et 15 TikTok (football 7, debate 8, tier 0). **Aucune donnée YouTube après le 17/12, pour le 3e jour** : fenêtre 21–24/12 vide aussi (vérifiée sur cake et frost). Les Shorts publiés depuis le 22/12 restent sans statistiques ; 5 nouveaux ajoutés à perf.json sans relevé (planificateur, statut PUBLISHED) : fruit YmTlIlroWps « 1 Cut vs 100,000 Cuts on a Dragon Fruit » (23/12 17 h 41), hP7RNhZhd0o « Slicing a Cucumber Until Nothing's Left » (23/12 19 h 28) ; forge M7I0NQ0z-XY « 1 Cut vs 20,000 Cuts on a Molten Lava Log » (remake forge-TJXzKgd1110-v2, 23/12 21 h 44) ; frost QkAaad2XPhQ « I Cut a Glacier Blue Ice Crystal 20,000 Times » (24/12 11 h 57) ; cake xtREqppuzak « 1 Cut vs 50,000 Cuts on a Caramel Cake » (remake cake-I8lggg_NcaY-v2, 24/12 12 h 49). Les 12 Shorts du 22–23/12 ont désormais plus de 24 h (dont 8 plus de 48 h) sans aucune donnée : leur `views_24h` sera la valeur la plus proche disponible.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Nouvelle baisse de vues** : cake XR7o94W1qGc « 1 Cut vs 50,000 Cuts on a Caramel Cake » 1 249 → 55 (verdict « ok » conservé). 11 vidéos ont perdu l'essentiel de leurs vues depuis le 19/12.
- **Quota YouTube** : crystal « 1 Cut vs 50,000 Cuts on a Topaz Crystal » (24/12 07 h 05 = remake crystal-fx_rt_dHF00-v2) en erreur « Video Uploads per day ».
- **Production à l'arrêt** : aucun post créé dans Metricool depuis le lot du 22/12 02 h 42. Après le 25/12 09 h 58, rien n'est programmé sur aucune chaîne (restent : fruit Grapefruit 24/12 23 h 10 et Blood Orange 25/12 01 h 40, cake Yule Log 24/12 23 h 46 et Blueberry 25/12 09 h 58). Les 2 remakes debate du 24/12 (11 h 10 et 19 h 10) n'ont pas été programmés ; aucun TikTok publié depuis le 22/12.

**Verdicts (1 nouveau).** 0 ok / 1 bloquée / 0 décollage tardif.
- **Bloquée** : debate 7722215631956872470 « Is nuclear power too dangerous? » (remake, 22/12 20 h 40 Paris) — **73** à 44,7 h, 0 like, 0 partage, 25 s. Cause : **compte debate plafonné à ≈70 vues quel que soit le sujet ou l'heure** (12 vidéos d'affilée entre 65 et 77 ; le créneau du soir n'a rien changé : 73 contre 71–72 le matin). Le sujet n'est pas la cause première.
- Décollage tardif : aucun (bloquées encore sous 1 000 : PFkN7Fv8SkA 998, ofhUUTio7eE 963, iQHlUd3ul1U 946 ; cake/forge/crystal non distribuées 1–8 ; football 220–237 ; debate 65–77).

**Remakes demandés (1).** debate-7722215631956872470-v2 (nuclear, 25/12 11 h 10, `changes` vide).
- debate-7722068181380009238-v2 (schools_phones) **reprogrammé au 26/12 11 h 10** (créneau du 24/12 11 h 10 passé sans publication). debate-7722142193296870679-v2 garde le 24/12 19 h 10 (encore possible si le PC le rend ce soir).
- **Retiré (plus de 7 jours)** : frost-aH8OeUfTgIA-v2 (ajouté le 16/12, rendu mais en erreur de quota le 22/12, jamais publié). Total : 14 entrées.

**Réglages changés (0).** La cause « compte plafonné » revient sur 3 debate, mais `tiktok.debate.per_day` = 1 depuis hier et n'a pas encore pu être mesuré (aucun TikTok publié depuis) ; retirer nuclear laisserait le compte sans sujet (seuls 3 existent). Aucun nouveau changement YouTube : aucune donnée depuis le 17/12 pour mesurer les précédents.

**Actions propriétaire.** (1) **Le PC ne produit plus** depuis le 22/12 (ou la tâche « programmation Metricool » ne programme plus) : vérifier le cycle de 18 h ; rien n'est prévu après le 25/12 au matin. (2) **Statistiques YouTube bloquées au 17/12** dans Metricool : reconnecter les chaînes YouTube dans Metricool. (3) Quota d'envoi YouTube (encore 1 erreur ce matin). (4) TikTok debate : pseudo par défaut et sujets à renouveler.

**Effet des changements précédents.** Aucun mesurable : aucune vidéo YouTube avec statistiques depuis le 17/12 (changements cake, forge, crystal des 19–22/12 et `shorts_per_day` du 20/12) ; aucun TikTok publié depuis les changements football `avoid_topics` et debate `per_day` du 23/12. Moyennes de `views_24h` inchangées : fruit 2 172 (25) → 1 629 (9) ; frost 1 207 (7) → 1 461 (5) ; football 225 → 230 ; debate 72 → 72 (3).

## 2026-12-25 (passage de 17 h 23)

**Mesure.** 50 relevés via Metricool (fenêtre 15/12 17 h 23 → 25/12 17 h 23) : 29 YouTube (fruit 6, cake 6, crystal 9, forge 4, frost 4) et 13 TikTok (football 7, debate 6, tier 0). **Aucune donnée YouTube après le 17/12, pour le 4e jour.** **Aucun TikTok publié depuis le 22/12.** 4 nouveaux Shorts ajoutés à perf.json sans relevé (planificateur, statut PUBLISHED) : fruit FVcoi_4VQO4 « Slicing a Grapefruit Until Nothing's Left » (24/12 23 h 10), l-WFUlARQVk « What Happens When You Cut a Blood Orange 100,000 Times? » (25/12 01 h 40) ; cake HOy8b2RgDkA « Slicing a Yule Log Again and Again (20,000 Cuts) » (remake cake-p0qXURWpjyQ-v2, 24/12 23 h 46), e9Zduu70TXA « I Sliced a Blueberry Cake 20,000 Times » (remake cake-VTWRXsetzPE-v2, 25/12 09 h 58). Au total 21 Shorts publiés depuis le 22/12 sont sans statistiques, dont 13 de plus de 48 h : aucune valeur, même approchée, n'existe pour leur `views_24h` (noté dans perf.json).
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Nouvelles baisses de vues** (YouTube retire des vues) : cake mLA-W9Mqszo « Satisfying Chocolate Cake Slicing (100,000 Cuts) » 1 020 → 52 ; crystal ovBC1qUDgMM « Satisfying Amethyst Glass Orb Cuts » 1 017 → 112 ; crystal PFkN7Fv8SkA « Satisfying Sapphire Glass Orb Cuts » 998 → 90 ; frost vabFBjbiKFk « Glacier Blue Ice Block Under 100,000 Cuts » 1 277 → 340 ; crystal iQHlUd3ul1U 946 → 593. Verdicts conservés. 15 vidéos ont perdu l'essentiel de leurs vues depuis le 19/12.
- **Production toujours à l'arrêt** : aucun post créé dans Metricool depuis le lot du 22/12 02 h 42 ; plus rien de programmé sur aucune marque après le 25/12 09 h 58 (vérifié jusqu'au 28/12).

**Verdicts (0 nouveau).** Aucune vidéo avec statistiques n'a atteint 24 h depuis le dernier passage. Décollage tardif : aucun (bloquées encore sous 1 000 : ofhUUTio7eE 963, iQHlUd3ul1U 593, PFkN7Fv8SkA 90 ; cake/forge/crystal non distribuées 1–8 ; football 220–239 ; debate 71–73).
- Meilleure vidéo mesurée de la fenêtre : fruit t_y3WvX0DMY « What Happens When You Cut a Lime 20,000 Times? » 2 533 vues (publiée le 17/12).

**Causes / remakes demandés (0).** Aucune nouvelle vidéo bloquée.
- debate-7722215631956872470-v2 (nuclear) **reprogrammé au 27/12 11 h 10** (créneau du 25/12 11 h 10 passé sans publication) ; debate-7722142193296870679-v2 (four_day_week) **reprogrammé au 28/12 11 h 10** (créneau du 24/12 19 h 10 passé) ; debate-7722068181380009238-v2 garde le 26/12 11 h 10.
- Remakes déjà publiés : cake-p0qXURWpjyQ-v2 (HOy8b2RgDkA) et cake-VTWRXsetzPE-v2 (e9Zduu70TXA), avec cake-I8lggg_NcaY-v2 (xtREqppuzak, 24/12) : statistiques non disponibles.
- Retrait > 7 jours : aucun aujourd'hui (les 6 entrées du 19/12 seront retirées le 27/12). Total : 14 entrées.

**Réglages changés (0).** Aucune donnée nouvelle pour justifier ou mesurer un changement.

**Actions propriétaire.** (1) **Le PC ne produit plus depuis le 22/12** (ou la tâche « programmation Metricool » ne programme plus) : vérifier le cycle de 18 h ; aucune publication prévue après ce matin. (2) **Statistiques YouTube bloquées au 17/12** dans Metricool : reconnecter les chaînes YouTube. (3) YouTube Studio : vues retirées sur 15 vidéos. (4) TikTok debate : pseudo par défaut et sujets à renouveler.

**Effet des changements précédents.** Aucun mesurable (aucun nouveau `views_24h`) : changements cake, forge, crystal (19–22/12), `shorts_per_day` (20/12), football `avoid_topics` et debate `per_day` (23/12) toujours non mesurés. Moyennes inchangées : fruit 2 172 (25) → 1 629 (9) ; frost 1 207 (7) → 1 461 (5) ; football 225 → 230 ; debate 72 → 72 (3).

## 2026-12-26 (passage de 17 h 23)

**Mesure.** 33 relevés via Metricool (fenêtre 16/12 17 h 23 → 26/12 17 h 23) : 25 YouTube (fruit 6, cake 5, crystal 4, forge 4, frost 6) et 8 TikTok (football 4, debate 4, tier 0). **Les statistiques YouTube sont revenues** pour 13 Shorts publiés du 22 au 24/12. 8 Shorts publiés restent sans statistiques (cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA, e9Zduu70TXA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4, l-WFUlARQVk) : `views_24h` non disponible.
- Ces 13 Shorts avaient tous plus de 48 h au premier relevé (53 à 99 h) : `views_24h` = valeur la plus proche disponible, **majorant** des vues à 24 h (noté dans perf.json).
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie (rétention lue en secondes de visionnage moyen).
- **Production toujours à l'arrêt** : aucun post programmé sur les 5 marques du 25/12 10 h au 29/12 ; aucun TikTok publié depuis le 22/12. Le remake debate du 26/12 11 h 10 n'a pas été publié.
- Nouvelles baisses de vues sur des anciennes vidéos : fruit Icgqcp2lagU 1 166 → 105 ; frost TrR6iSfHx5E 2 276 → 550 (verdicts conservés).

**Verdicts (13 nouveaux).** 3 ok / 10 bloquées / 0 décollage tardif.
- **ok** (frost) : lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » **1 282** (85 h) ; QkAaad2XPhQ « I Cut a Glacier Blue Ice Crystal 20,000 Times » **1 181** (53 h) ; EtrIz0RU8Oc « I Cut a Clear Ice Ball 10,000 Times » **1 155** (89 h). Majorants : le verdict à 24 h exactes n'est pas vérifiable.
- **Bloquées** :
  - fruit 2TqTPiX8ZzM « 10,000 Cuts On a Cucumber » — 2 (99 h), 0 s, 0 like. Cause : **vidéo non distribuée** ; titre au format « {n} Cuts On », le plus faible de fruit (1 064–1 130).
  - fruit YmTlIlroWps « 1 Cut vs 100,000 Cuts on a Dragon Fruit » — 5 (72 h), 10 s, 0 like. Cause : **vidéo non distribuée** (fruit faisait 1 000–2 500 jusqu'au 17/12 : 1re rupture sur fruit).
  - cake 9I822CoypTA « Bread Loaf Cut 100,000 Times 🍰 » — 24 (95 h), 4 s. Cause : **non distribuée** (série cake à ≈0 depuis le 15/12), titre « Cut … Times 🍰 ».
  - cake xtREqppuzak « 1 Cut vs 50,000 Cuts on a Caramel Cake » (remake cake-I8lggg_NcaY-v2) — 19 (53 h), 6 s. Cause : **chaîne cake non distribuée** : le titre exact qui avait fait 1 199 le 14/12 fait 19.
  - cake jTZgQkw9oP8 « I Sliced a Strawberry Cake 20,000 Times » (remake cake-EqCRoXl1O9Y-v2) — 2 (80 h), 14 s. Cause : **chaîne cake non distribuée** ; Strawberry Cake bloqué 2 fois.
  - crystal R5ECuPRl3c0 « 100,000 Cuts Through a Sapphire Crystal » (remake crystal-iQHlUd3ul1U-v2) — 1 (73 h), 0 s. Cause : **chaîne crystal non distribuée** ; gem:Sapphire bloqué 2 fois.
  - crystal aPpFORJjNRQ « 50,000 Cuts Through a Clear Glass Orb » — 3 (92 h), 1 s. Cause : **non distribuée** (5e crystal d'affilée à ≈0).
  - forge M7I0NQ0z-XY « 1 Cut vs 20,000 Cuts on a Molten Lava Log » (remake forge-TJXzKgd1110-v2) — 1 (68 h), 0 s. Cause : **chaîne forge non distribuée** ; cylinder:Molten bloqué 2 fois.
  - forge xLWeMwLCf9s « 1 Cut vs 10,000 Cuts on a Magma Rock » (remake forge-CQc_VqJWawU-v2) — 6 (96 h), 6 s. Cause : **chaîne forge non distribuée** ; box:Magma bloqué 2 fois.
  - frost cfd5fh0SE-g « 1 Cut vs 20,000 Cuts on a Pink Ice Crystal » — 801 (74 h), 8 s (9 s pour les frost ok), 2 likes (0,25 % contre 0,35–0,7 %). Cause : **titre / accroche plus faible** que « I Cut … Times » (3 frost ok sur 4 récentes).
- Décollage tardif : aucun.
- **Constat principal** : les 5 remakes YouTube publiés (cake ×2, crystal, forge ×2) font 1 à 19 vues, quel que soit le titre ou l'objet. Cake, crystal et forge (et désormais fruit) ne sont plus distribués : la cause est au niveau des chaînes (restriction, « contenu réutilisé », ou effet des envois en double/quota), pas des vidéos. Seule frost reste distribuée.

**Remakes demandés (5).** fruit-2TqTPiX8ZzM-v2 (« 1 Cut vs », s4 10 000) ; crystal-aPpFORJjNRQ-v2 (« 1 Cut vs », s4 50 000) ; fruit-YmTlIlroWps-v2 (« What Happens… », s4 20 000) ; cake-9I822CoypTA-v2 (« {x}: 1 Cut vs », s4 50 000) ; frost-cfd5fh0SE-g-v2 (« I Cut … Times »).
- **Pas de remake** pour les 5 vidéos bloquées qui sont elles-mêmes des remakes (xtREqppuzak, jTZgQkw9oP8, R5ECuPRl3c0, M7I0NQ0z-XY, xLWeMwLCf9s) : ce serait refaire une 3e fois la même vidéo. Leur correction est le passage de leur objet en `avoid_objects` (ci-dessous).
- debate-7722068181380009238-v2 (schools_phones) **reprogrammé au 29/12 11 h 10** (créneau du 26/12 passé sans publication). nuclear garde le 27/12, four_day_week le 28/12.
- Retrait > 7 jours : aucun (les 6 entrées ajoutées le 19/12 auront plus de 7 jours demain). Total : 19 entrées.

**Réglages changés (4, 1 par chaîne).**
- forge `avoid_objects` = [box:Magma, cylinder:Molten] (chacun bloqué 2 fois : 1/6 et 1/1).
- cake `avoid_objects` = [strawberry_cake, caramel_cake] (strawberry 6 et 2 ; caramel 6 et 19).
- crystal `avoid_objects` + gem:Sapphire (948, 1), gem:Emerald (952, 1).
- fruit `title_patterns` = [« What Happens When You Cut {ax} {n} Times? » (moyenne 3 315, 5 vidéos), « 1 Cut vs {n} Cuts on {ax} » (2 124, 6), « I Cut {ax} {n} Times » (2 048, 5)] ; les formats « {n} Cuts On » (1 097) et « {x}: 1 Cut vs » (1 275) sont abandonnés.

**Actions propriétaire.** (1) **Relancer la production** : rien n'est programmé depuis le 25/12 matin ; vérifier le cycle de 18 h du PC et la tâche « Shorts Lab - programmation Metricool ». (2) **YouTube Studio** : vérifier le statut de cake, crystal, forge et désormais fruit (Shorts et remakes à 0–24 vues, 0–14 s de visionnage, vues retirées sur les anciennes vidéos) ; tant que ce n'est pas réglé, les remakes sur ces chaînes ont peu de chances de fonctionner. (3) TikTok debate : pseudo par défaut, sujets à renouveler.

**Effet des changements précédents.** Moyenne des `views_24h` (avant = publiées avant le 19/12 ; après = publiées à partir du 22/12, majorants à 53–99 h) :
- cake (19/12 `prefer_objects`, `title_patterns`) : 2 614 (28) → 15 (3). Effondrement **non attribuable** au changement : la chaîne était déjà à ≈0 depuis le 15/12 (5 vidéos à 2–6).
- forge (19/12 `prefer_objects`, `title_patterns`) : 1 022 (23) → 4 (2). Même constat (≈0 depuis le 15/12).
- crystal (14–20/12 `avoid_objects`, `prefer_objects`, `title_patterns`) : 914 (33) → 2 (2). Même constat (≈0 depuis le 16/12).
- fruit (20/12 `shorts_per_day` = 2) : 2 028 (34) → 4 (2). Rupture nouvelle, peut-être liée au volume d'envois (quota) ; 3 autres fruit encore sans statistiques.
- frost (14/12 `s4` sans 5 000) : 1 313 (12) → 1 105 (4) ; 3 ok sur 4.
- football 225 → 230, debate 72 → 72 : aucun TikTok publié depuis les changements du 23/12, non mesurable.

## 2026-12-27 (passage de 17 h 23)

**Mesure.** 22 relevés via Metricool (fenêtre 17/12 17 h 23 → 27/12 17 h 23) : 17 YouTube (fruit 4, cake 4, crystal 3, forge 2, frost 4) et 5 TikTok (football 2, debate 3, tier 0). **Aucune vidéo nouvelle dans les statistiques** : toutes ont déjà leur `views_24h`. Les 8 Shorts publiés sans statistiques restent absents (cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA, e9Zduu70TXA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4, l-WFUlARQVk) : `views_24h` non disponible (noté dans perf.json).
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Production toujours à l'arrêt** : planificateur Metricool vide du 25/12 au 30/12 pour forge et frost ; pour fruit, seul l-WFUlARQVk (25/12 01 h 40, publié). Aucun TikTok publié depuis le 22/12 ; le remake debate nuclear du 27/12 11 h 10 n'a pas été publié.
- Chiffres stables depuis hier (seul changement : football Pedri/Bellingham 236 → 239, debate schools_phones 71 → 72, fruit t_y3WvX0DMY 2 533 → 2 522).

**Verdicts (0 nouveau).** Décollage tardif : aucun (aucune vidéo bloquée n'a atteint 1 000 ; la plus proche, frost cfd5fh0SE-g, reste à 801).
- Meilleure vidéo mesurée de la fenêtre : fruit t_y3WvX0DMY « What Happens When You Cut a Lime 20,000 Times? » 2 522 vues (publiée le 17/12) ; parmi les plus récentes, frost lU4lN2e_lj4 1 282.

**Causes / remakes demandés (0).** Aucune nouvelle vidéo bloquée.
- debate-7722215631956872470-v2 (nuclear) **reprogrammé au 30/12 11 h 10** (créneau du 27/12 passé sans publication ; 28/12 four_day_week, 29/12 schools_phones).
- **Retirés (plus de 7 jours, ajoutés le 19/12)** : forge-CQc_VqJWawU-v2 (publié : xLWeMwLCf9s, 6), forge-q3eTgqWyfu0-v2 (non retrouvé publié), forge-g02l0q0V97s-v2 (V5L6bLminQA, sans statistiques), cake-EqCRoXl1O9Y-v2 (jTZgQkw9oP8, 2), cake-I8lggg_NcaY-v2 (xtREqppuzak, 19), crystal-iQHlUd3ul1U-v2 (R5ECuPRl3c0, 1). Total : 13 entrées.

**Réglages changés (0).** Aucune donnée nouvelle pour justifier ou mesurer un changement ; les 4 changements d'hier (avoid_objects forge/cake/crystal, title_patterns fruit) ne sont pas encore mesurables.

**Actions propriétaire.** (1) **Relancer la production** : rien de programmé depuis le 25/12 ; vérifier le cycle de 18 h du PC et la tâche « Shorts Lab - programmation Metricool ». (2) **YouTube Studio** : statut de cake, crystal, forge et fruit (Shorts à 1–24 vues). (3) Statistiques Metricool absentes pour 8 Shorts publiés du 22 au 25/12. (4) TikTok debate : pseudo par défaut, sujets à renouveler.

**Effet des changements précédents.** Aucun nouveau `views_24h` : moyennes inchangées depuis hier — cake 2 614 (28) → 15 (3) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (2) ; frost 1 313 (12) → 1 105 (4) ; football 225 → 230 ; debate 72 → 72. Effondrements cake/forge/crystal/fruit antérieurs aux changements, non attribuables.

## 2026-12-28 (passage de 17 h 23)

**Mesure.** 18 relevés via Metricool (fenêtre 18/12 17 h 23 → 28/12 17 h 23) : 13 YouTube (fruit 2, cake 3, crystal 2, forge 2, frost 4) et 5 TikTok (football 2, debate 3, tier 0). **Aucune vidéo nouvelle dans les statistiques** : toutes ont déjà leur `views_24h`. Les 8 Shorts publiés sans statistiques restent absents (cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA, e9Zduu70TXA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4, l-WFUlARQVk) : `views_24h` non disponible (noté dans perf.json).
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Production toujours à l'arrêt** : planificateur Metricool vide du 25/12 au 31/12 sur les 5 marques (seuls l-WFUlARQVk fruit et e9Zduu70TXA cake, publiés le 25/12). Aucun TikTok publié depuis le 22/12 ; le remake debate four_day_week du 28/12 11 h 10 n'a pas été publié. Les 5 remakes YouTube demandés le 26/12 n'ont pas été rendus/programmés.
- Chiffres identiques à hier sur les 18 vidéos.

**Verdicts (0 nouveau).** Décollage tardif : aucun (la plus proche, frost cfd5fh0SE-g, reste à 801).
- Meilleure vidéo de la fenêtre : frost lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » 1 282 vues.

**Causes / remakes demandés (0).** Aucune nouvelle vidéo bloquée.
- debate-7722142193296870679-v2 (four_day_week) **reprogrammé au 31/12 11 h 10** (29/12 schools_phones, 30/12 nuclear).
- **Retirés (plus de 7 jours, ajoutés le 20/12)** : forge-TJXzKgd1110-v2 (publié : M7I0NQ0z-XY, 1), crystal-fx_rt_dHF00-v2 (non retrouvé publié), cake-p0qXURWpjyQ-v2 (HOy8b2RgDkA, sans statistiques), cake-VTWRXsetzPE-v2 (7MtI9txZUBE et e9Zduu70TXA, sans statistiques). Total : 9 entrées.

**Réglages changés (0).** Aucune donnée nouvelle ; les changements du 26/12 (avoid_objects forge/cake/crystal, title_patterns fruit) restent non mesurables tant que rien n'est publié.

**Actions propriétaire.** (1) **Relancer la production** : rien de programmé depuis le 25/12 ; vérifier le cycle de 18 h du PC et la tâche « Shorts Lab - programmation Metricool ». (2) **YouTube Studio** : statut de cake, crystal, forge et fruit (Shorts à 1–24 vues). (3) Statistiques Metricool absentes pour 8 Shorts publiés du 22 au 25/12. (4) TikTok debate : pseudo par défaut, sujets à renouveler.

**Effet des changements précédents.** Aucun nouveau `views_24h` : moyennes inchangées — cake 2 614 (28) → 15 (3) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (2) ; frost 1 313 (12) → 1 105 (4) ; football 225 → 230 ; debate 72 → 72. Effondrements antérieurs aux changements, non attribuables.

## 2026-12-29 (passage de 17 h 23)

**Mesure.** 20 relevés via Metricool (fenêtre 19/12 17 h 23 → 29/12 17 h 23) : 15 YouTube (fruit 3, cake 4, crystal 2, forge 2, frost 4) et 5 TikTok (football 2, debate 3, tier 0). **2 vidéos nouvelles dans les statistiques**, absentes depuis leur publication le 25/12 : fruit l-WFUlARQVk (111,7 h) et cake e9Zduu70TXA (103,4 h) → `views_24h` = valeur la plus proche disponible (majorant).
- Restent sans statistiques (`views_24h` non disponible) : cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Production toujours à l'arrêt** : aucun nouveau Short ni TikTok depuis le 25/12 ; planificateur Metricool vide (fruit, forge/debate) du 26/12 au 01/01. Le remake debate schools_phones du 29/12 11 h 10 n'a pas été publié.
- Chiffres quasi identiques à hier (cake xtREqppuzak 19 → 25, 9I822CoypTA 24 → 25 ; frost QkAaad2XPhQ 1 261, lU4lN2e_lj4 1 279).

**Verdicts (2 nouveaux, 0 ok).**
- **Bloquée** : fruit l-WFUlARQVk « What Happens When You Cut a Blood Orange 100,000 Times? » (blood_orange, 100 000 coupes, ven. 25/12 01 h 40 Paris) — **5 vues** à 112 h, 1 s de visionnage, 0 like, 0 partage. Cause : **vidéo non distribuée** (3e Short fruit d'affilée à ≈0 vue, après 2TqTPiX8ZzM 2 et YmTlIlroWps 5 ; la même orange sanguine a fait 2 697 en « 1 Cut vs 20,000 Cuts »). Facteur aggravant : 100 000 coupes est le palier le plus faible de fruit (moyenne 1 222, 2 des 5 vidéos à ≈0).
- **Bloquée** : cake e9Zduu70TXA « I Sliced a Blueberry Cake 20,000 Times » (blueberry_cake, 20 000, ven. 25/12 09 h 58, remake de VTWRXsetzPE) — **3 vues** à 103 h, 8 s, 0 like. Cause : **vidéo non distribuée** (cake à ≈0 depuis le 15/12, 9 Shorts d'affilée) ; objet blueberry_cake bloqué 2 fois (3 et 3).
- Décollage tardif : aucun (frost cfd5fh0SE-g 798, la plus proche).
- Meilleure vidéo de la fenêtre : frost lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » 1 279 vues.

**Remakes demandés (1).** fruit-l-WFUlARQVk-v2 (blood_orange, `s4` [20000], « 1 Cut vs {n} Cuts on {ax} »).
- **Pas de remake** pour cake e9Zduu70TXA : c'est déjà le remake de VTWRXsetzPE (ce serait une 3e version) ; sa correction est blueberry_cake en `avoid_objects`.
- debate-7722068181380009238-v2 (schools_phones) **reprogrammé au 01/01 11 h 10** (30/12 nuclear, 31/12 four_day_week).
- Retrait > 7 jours : aucun (crystal-xcUSIGzH4hQ-v2, ajouté le 22/12, sera retiré demain). Total : 10 entrées.

**Réglages changés (3).**
- fruit `s4` = [10000, 20000, 50000] (100 000 : 2 vidéos à 5 vues, moyenne 1 222 contre 1 697–2 165 pour les autres paliers).
- fruit `shorts_per_day` 2 → 1 : la chute à ≈0 de fruit a commencé juste après le passage à 2/jour le 20/12 (hypothèse quota/spam YouTube à tester).
- cake `avoid_objects` + blueberry_cake (VTWRXsetzPE 3, e9Zduu70TXA 3).

**Actions propriétaire.** (1) **Relancer la production** : rien de publié ni programmé depuis le 25/12 ; vérifier le cycle de 18 h du PC et la tâche « Shorts Lab - programmation Metricool ». (2) **YouTube Studio** : statut de cake, crystal, forge et fruit (Shorts à 1–25 vues, 0–14 s). (3) TikTok debate : pseudo par défaut, sujets à renouveler.

**Effet des changements précédents.** Moyenne des `views_24h` (avant = publiées avant le 19/12 ; après = à partir du 22/12, majorants) : cake 2 614 (28) → 12 (4) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (3) ; frost 1 313 (12) → 1 105 (4) ; football 225 → 230 ; debate 72 → 72. Aucune vidéo publiée après les changements des 23/12 et 26/12 : non mesurables. Effondrements cake/forge/crystal/fruit antérieurs aux changements, non attribuables.

## 2026-12-30 (passage de 09 h 12)

**Mesure.** 20 relevés via Metricool (fenêtre 20/12 09 h 12 → 30/12 09 h 12) : 15 YouTube (fruit 3, cake 4, crystal 2, forge 2, frost 4) et 5 TikTok (football 2, debate 3, tier 0). **Aucune vidéo nouvelle** : toutes ont déjà leur `views_24h`. Restent sans statistiques (`views_24h` non disponible) : cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4.
- Outil : toutes les vidéos mesurées sont d'avant le 30/12 → cleaver (+ orbit, decor) ; champ `tool` ajouté dans perf.json.
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Production toujours à l'arrêt** : dernier Short publié le 25/12 08 h 58 UTC (cake e9Zduu70TXA), dernier TikTok le 22/12. Planificateur Metricool vide du 28/12 au 01/01 (fruit, forge/debate, frost/tier). Le cycle de 18 h du 29/12 n'a rien programmé : le moteur de variation (look) n'a encore produit aucune vidéo.
- Chiffres quasi identiques à hier (fruit YmTlIlroWps 5 → 6, forge M7I0NQ0z-XY 1 → 2, football 240 → 241 et 227).

**Verdicts (0 nouveau).** Décollage tardif : aucun (frost cfd5fh0SE-g 798, la plus proche). Meilleure vidéo de la fenêtre : frost lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » 1 279 vues (cleaver).

**Causes / remakes demandés (0).** Aucune nouvelle vidéo bloquée.
- debate-7722215631956872470-v2 (nuclear) **reprogrammé au 02/01 11 h 10** (créneau du 30/12 11 h 10 non programmé ; 31/12 four_day_week, 01/01 schools_phones).
- **Retiré (plus de 7 jours, ajouté le 22/12)** : crystal-xcUSIGzH4hQ-v2 (non retrouvé publié). Total : 9 entrées. Les deux remakes debate ajoutés le 23/12 seront retirés demain.

**Réglages changés (3, variation).** Séries de vidéos non distribuées (< 100 vues) d'affilée : cake 8 (depuis p0qXURWpjyQ), forge 6 (depuis g02l0q0V97s), crystal 4 (depuis xcUSIGzH4hQ), fruit 3 (depuis 2TqTPiX8ZzM).
- cake, forge, crystal `min_look_diff` 5 → **6** (4 non distribuées d'affilée ou plus).
- fruit : `min_look_diff` reste 5 (3 d'affilée).
- `look_avoid` inchangé pour les 4 chaînes (tool cleaver, cam orbit, stage decor, ajoutés le 29/12) : 3 valeurs permises ou plus par dimension. `shorts_per_day` = 1 déjà en place.
- `look_prefer` : aucun (aucune variation d'outil/caméra/plateau encore publiée, comparaison impossible). frost : aucun réglage de variation (chaîne distribuée).

**Actions propriétaire.** (1) **Relancer la production** : rien de publié depuis le 25/12 ; vérifier le PC (cycle de 18 h) et la tâche « Shorts Lab - programmation Metricool ». (2) **YouTube Studio** : statut de cake, crystal, forge et fruit. (3) TikTok debate : pseudo par défaut, sujets à renouveler.

**Effet des changements précédents.** Aucun nouveau `views_24h` : moyennes inchangées — cake 2 614 (28) → 12 (4) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (3) ; frost 1 313 (12) → 1 105 (4) ; football 225 → 230 ; debate 72 → 72. Par outil depuis le 30/12 : aucune vidéo publiée (laser, saw, wire : 0 mesure). Changements des 23/12, 26/12, 29/12 (dont look_avoid / min_look_diff) non mesurables.

## 2026-12-31 (passage de 09 h 11)

**Mesure.** 21 relevés via Metricool (fenêtre 21/12 09 h 11 → 31/12 09 h 11) : 15 YouTube (fruit 3, cake 4, crystal 2, forge 2, frost 4) et 6 TikTok (football 3, debate 3, tier 0). **1 vidéo nouvelle** : football 7725163423763533058 « Yamal or Doue? » (publiée 30/12 19 h 19 Paris, 25 s) — **247 vues à 13,9 h**, 16 likes, 0 partage : trop jeune pour `views_24h` (verdict demain). Restent sans statistiques : cake 7MtI9txZUBE, 2hYAdLLuDH8, HOy8b2RgDkA ; forge V5L6bLminQA ; fruit hP7RNhZhd0o, FVcoi_4VQO4.
- Outil : toutes les vidéos YouTube mesurées sont d'avant le 30/12 → cleaver (+ orbit, decor).
- Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- Chiffres quasi identiques à hier (cake xtREqppuzak 28, frost QkAaad2XPhQ 1 262, lU4lN2e_lj4 1 280, EtrIz0RU8Oc 1 160, cfd5fh0SE-g 798 ; debate 71–73).

**Production relancée.** Le cycle PC du 30/12 17 h 15 a programmé 3 TikTok football + 1 debate (schools_phones, 01/01 11 h 24) ; celui du 31/12 02 h 29 a programmé les **premiers Shorts du moteur de variation** (11 YouTube + 2 TikTok) :
- 31/12 : frost « Golden Ice Crystal: 1 Cut vs 20,000 Cuts » 13 h 39 (cleaver, « same knife ») ; cake « Circular Saw vs a Rainbow Cake (5,000 Cuts) » 14 h 24 (saw) ; fruit « Wire Cutter vs a Pear: 20,000 Cuts » 17 h 32 (wire) ; crystal « Emerald Glass Block vs Steel Wire: 100,000 Cuts » 19 h 10 (wire) ; forge « 100,000 Cuts Through an Ember Lava Ball » 20 h 05 (wire d'après la description, titre sans outil) ; frost « I Cut a Pink Ice Block 10,000 Times » 21 h 29 (wire d'après la description, titre sans outil) ; TikTok debate four_day_week 11 h 31, football olise-doue 14 h 02.
- 01/01 : fruit « I Cut a Red Apple 10,000 Times With a Saw » 18 h 05 ; cake « Laser vs a Pistachio Cake: 10,000 Cuts » 14 h 31 ; crystal « I Cut a Rose Glass Block 20,000 Times With a Saw » 19 h 05 ; forge « I Cut a Golden Lava Log 50,000 Times With a Saw » 20 h 10 ; frost « Golden Ice Crystal: 1 Cut vs 10,000 Cuts » 15 h 30 (laser) ; football messi-ronaldo 09 h 44, mbappe-haaland 14 h 21.
- **Anomalies à vérifier côté PC** : (1) frost a 2 Shorts le 31/12 (shorts_per_day = 1 dans strategy.json ; frost n'en avait pas, défaut appliqué ?) et le **même objet Golden Ice Crystal deux fois en 26 h avec le même format de titre** ; (2) les 4 TikTok football programmés (yamal-doue, olise-doue, messi-ronaldo, mbappe-haaland) sont tous dans `avoid_topics` : la liste couvre tous les sujets connus, le PC l'ignore donc ; (3) 2 vidéos wire (forge, frost) ont un titre sans l'outil, contrairement au README.

**Verdicts (0 nouveau).** Aucune vidéo âgée de 22 à 48 h. Décollage tardif : aucun (frost cfd5fh0SE-g 798, la plus proche). Meilleure vidéo de la fenêtre : frost lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » 1 280 vues (cleaver) ; meilleure récente : football Yamal or Doue 247 à 13,9 h (record du compte en < 24 h).

**Causes / remakes demandés (0).** Aucune nouvelle vidéo bloquée.
- **Retirés (plus de 7 jours, ajoutés le 23/12)** : debate-7722068181380009238-v2 (schools_phones, désormais programmé au 01/01 11 h 24) et debate-7722142193296870679-v2 (four_day_week, programmé au 31/12 11 h 31). Total : 7 entrées. debate-7722215631956872470-v2 (nuclear, ajouté le 24/12) sera retiré demain.

**Réglages changés (0).** Séries non distribuées inchangées (cake 8, forge 6, crystal 4, fruit 3) : min_look_diff 6/6/6/5 et look_avoid (tool cleaver, cam orbit, stage decor, ajoutés le 29/12) maintenus, ≥ 3 valeurs permises par dimension. Pas de look_prefer : aucune vidéo variée encore mesurée. frost : aucun réglage de variation (chaîne distribuée).

**Actions propriétaire.** (1) Vérifier sur le PC : 2 frost le même jour et Golden Ice Crystal répété ; titres wire sans outil (forge, frost). (2) YouTube Studio : statut de cake, crystal, forge et fruit. (3) TikTok debate : pseudo par défaut ; football : renouveler les sujets (tous déjà en avoid_topics).

**Effet des changements précédents.** Aucun nouveau `views_24h` : moyennes inchangées — cake 2 614 (28) → 12 (4) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (3) ; frost 1 313 (12) → 1 105 (4) ; football 225 → 230 ; debate 72 → 72. Par outil depuis le 30/12 : aucune vidéo encore publiée (première : frost cleaver 31/12 13 h 39 ; wire, saw, laser à partir de 14 h 24) — mesure des looks à partir du passage du 01/01 (âge < 22 h) et surtout du 02/01.

## 2027-01-01 (passage de 09 h 11)

**Mesure.** 23 relevés via Metricool (fenêtre 22/12 09 h 11 → 01/01 09 h 11) : 15 YouTube (fruit 3, cake 4, crystal 2, forge 2, frost 4) et 8 TikTok (football 4, debate 4, tier 0). **Nouveaux TikTok** : football 7725454189563841794 « Olise or Doue? » (31/12 14 h 02, 245 vues à 19,1 h, 3 likes) et debate 7725413908122504470 « 4-day week » (31/12 11 h 31, 73 vues à 21,7 h, 0 like) : moins de 22 h, verdict demain.
- **6 premiers Shorts du moteur de variation publiés le 31/12** (planificateur Metricool, statut PUBLISHED) mais **absents des statistiques Metricool** (retard habituel, déjà vu du 22 au 26/12) ; ajoutés à perf.json sans relevé, tous de moins de 22 h : frost k1g5rUzQdao « Golden Ice Crystal: 1 Cut vs 20,000 Cuts » 13 h 39 (**cleaver**) ; cake oS3ZP_JZN0Q « Circular Saw vs a Rainbow Cake (5,000 Cuts) » 14 h 24 (**saw**) ; fruit ggDVWPD2jjY « Wire Cutter vs a Pear: 20,000 Cuts » 17 h 32 (**wire**) ; crystal zc609dtSdUo « Emerald Glass Block vs Steel Wire: 100,000 Cuts » 19 h 10 (**wire**) ; forge tFvVVzGkR4I « 100,000 Cuts Through an Ember Lava Ball » 20 h 05 (**wire** d'après la description ; titre sans outil) ; frost Ey2VDa-x8tg « I Cut a Pink Ice Block 10,000 Times » 21 h 29 (**wire** d'après la description).
- Anciennes vidéos quasi inchangées (cake xtREqppuzak 29, 9I822CoypTA 26 ; frost lU4lN2e_lj4 1 282, QkAaad2XPhQ 1 262). Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- Programmés (lecture seule) : 01/01 cake laser 14 h 31, frost laser 15 h 30 (Golden Ice Crystal, **2e fois en 26 h**), fruit saw 18 h 05, crystal saw 19 h 05, forge saw 20 h 10, debate schools_phones 11 h 24, football messi-ronaldo 09 h 44 et mbappe-haaland 14 h 21 ; 02/01 frost « Top View: a Mint Ice Ball » 13 h 40, cake Baguette 14 h 18, fruit Lime 17 h 41. Production active (dernier Short il y a 11,7 h).

**Verdicts (1 nouveau, 0 ok).**
- **Bloquée** : football 7725163423763533058 « Yamal or Doue? » (30/12 19 h 19, mer.) — **252 vues** à 37,9 h (247 à 13,9 h), 16 likes (6,3 %, meilleur ratio du compte), 0 partage. Cause : **plafond du compte Rage FC** — 8 vidéos d'affilée entre 217 et 252 à 24 h depuis le 15/12, quels que soient le duel ou l'heure ; seul messi-ronaldo (06/12) a dépassé (647). Sujet yamal-doue déjà bloqué 2 fois (172, 217).
- Décollage tardif : aucun (frost cfd5fh0SE-g 798, la plus proche). Meilleure vidéo de la fenêtre : frost lU4lN2e_lj4 « Glacier Blue Ice Block: 1 Cut vs 50,000 Cuts » 1 282 vues (cleaver).

**Remakes demandés (0).** Football : pas de remake (règle), correction des réglages à la place.
- **Retiré (plus de 7 jours, ajouté le 24/12)** : debate-7722215631956872470-v2 (nuclear), jamais produit. Total : 6 entrées (les 5 du 26/12 seront retirées demain).

**Réglages changés (2).**
- football `avoid_topics` : 15 sujets → **olise-doue, pedri-bellingham, yamal-doue** (la liste couvrait tous les sujets connus, le PC l'ignorait : 4 duels « interdits » programmés le 30–31/12).
- football `prefer_topics` = **messi-ronaldo** (647, 231, 231 : moyenne 370, la plus haute du compte).
- Variation : inchangée faute de mesure des nouveaux looks — séries non distribuées cake 8, forge 6, crystal 4, fruit 3 → min_look_diff 6/6/6/5, look_avoid tool cleaver / cam orbit / stage decor (ajoutés le 29/12) ; ≥ 3 valeurs permises par dimension. Pas de look_prefer (0 vidéo variée mesurée). frost : aucun réglage (chaîne distribuée).

**Actions propriétaire.** (1) PC : frost répète Golden Ice Crystal (31/12 et 01/01, même format « 1 Cut vs ») et a publié 2 Shorts le 31/12 ; titres wire sans outil (forge, frost). (2) TikTok debate : pseudo par défaut, sujets à renouveler (four_day_week republié malgré avoid_topics). (3) YouTube Studio : statut de cake, crystal, forge et fruit.

**Effet des changements précédents.** Aucun nouveau `views_24h` YouTube : cake 2 614 (28) → 12 (4) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (3) ; frost 1 313 (12) → 1 105 (4). Football : 256 (10, avant le 30/12) → 252 (1). Debate 72 → 72. Par outil depuis le 30/12 : cleaver 0, wire 0, saw 0, laser 0 mesure (6 Shorts publiés, stats Metricool pas encore disponibles) — première comparaison possible au passage du 02/01.

## 2027-01-02 (passage de 09 h 11)

**Mesure.** 17 relevés via Metricool (fenêtre 23/12 09 h 11 → 02/01 09 h 11) : 11 YouTube (fruit 2, cake 3, crystal 1, forge 1, frost 4) et 6 TikTok (football 4, debate 2, tier 0). Complétion, temps moyen et part « Pour toi » TikTok = null ; durée des vidéos YouTube non fournie.
- **Aucun Short du moteur de variation n'apparaît dans les statistiques YouTube de Metricool** : les 6 du 31/12 (35 à 44 h) et les 5 du 01/01 (13 à 19 h), tous PUBLISHED dans le planificateur. La statistique YouTube la plus récente date du 25/12. `views_24h` non disponible pour les 11 (le créneau 22–48 h est dépassé ou sur le point de l'être pour ceux du 31/12 : la valeur la plus proche sera prise à leur apparition, âge précisé).
- Ajoutés à perf.json sans relevé (01/01, heure Paris) : cake anuFREsHgQ0 « Laser vs a Pistachio Cake: 10,000 Cuts » 14 h 31 (**laser**) ; frost iycY_hH2Usc « Golden Ice Crystal: 1 Cut vs 10,000 Cuts » 15 h 30 (titre sans outil → cleaver selon la règle ; description : **laser**) ; fruit 5UTxRrYf8wM « I Cut a Red Apple 10,000 Times With a Saw » 18 h 05 (**saw**) ; crystal zkAM4S-UVpI « I Cut a Rose Glass Block 20,000 Times With a Saw » 19 h 05 (**saw**) ; forge KT1IS8O31J0 « I Cut a Golden Lava Log 50,000 Times With a Saw » 20 h 10 (**saw**). Nouveaux TikTok : football mbappe-haaland (01/01 14 h 21, 243 vues à 19,8 h), debate schools_phones (01/01 11 h 24, 61 vues à 21,8 h) : verdict demain.
- Anciennes vidéos inchangées (cake xtREqppuzak 29 ; frost QkAaad2XPhQ 1 262, cfd5fh0SE-g 798 ; Rage FC yamal-doue 255).
- Programmés (lecture seule) : 02/01 frost « Top View: a Mint Ice Ball Cut 20,000 Times » 13 h 40, cake « Baguette: 1 Cut vs 10,000 Cuts » 14 h 18 (wire), fruit « 1 Cut vs 20,000 Cuts on a Lime » 17 h 41 (laser, titre sans outil) ; 03/01 cake Red Velvet saw 14 h 40, frost « Pink Ice Block vs Laser Beam » 15 h 30, fruit « Wire Cutter vs an Orange » 18 h 12. Production active (dernier Short le 01/01 20 h 10, il y a 13 h).

**Verdicts (3 nouveaux, 0 ok).**
- **Bloquée** : football 7725757259258629398 « Messi or Ronaldo? » (jeu. 01/01 09 h 44) — **232 vues** à 23,4 h, 1 like (0,4 %), 0 partage. Cause : **plafond du compte Rage FC** — même le sujet préféré plafonne ; duel usé (4e publication : 647, 231, 231, 232).
- **Bloquée** : football 7725454189563841794 « Olise or Doue? » (mer. 31/12 14 h 07) — **245 vues** à 43,1 h (245 déjà à 19,1 h), 3 likes (1,2 %), 0 partage. Cause : **plafond du compte Rage FC** (11 vidéos d'affilée entre 217 et 255 depuis le 15/12) ; olise-doue déjà bloqué 2 fois.
- **Bloquée** : debate 7725413908122504470 « Should everyone work a 4-day week? » (mer. 31/12 11 h 31) — **73 vues** à 45,7 h (73 à 21,7 h), 0 like, 0 partage. Cause : **plafond du compte debate** (pseudo par défaut ; 61–77 vues sur toutes les vidéos depuis le 14/12, quel que soit le sujet) ; four_day_week bloqué 4 fois.
- Décollage tardif : aucun. Meilleure vidéo mesurée : frost QkAaad2XPhQ « I Cut a Glacier Blue Ice Crystal 20,000 Times » 1 262 vues (cleaver, 24/12).

**Remakes demandés (0).** Football : pas de remake (règle). Debate 7725413908122504470 : c'est déjà le remake debate-7722142193296870679-v2 (une 3e version du même sujet, qui a fait 71 puis 73, n'apporterait rien). Cause commune = compte, pas vidéo.
- **Retirés (plus de 7 jours, ajoutés le 26/12)** : fruit-2TqTPiX8ZzM-v2, crystal-aPpFORJjNRQ-v2, fruit-YmTlIlroWps-v2, cake-9I822CoypTA-v2, frost-cfd5fh0SE-g-v2. Reste 1 entrée (fruit-l-WFUlARQVk-v2, ajoutée le 29/12).

**Réglages changés (1).**
- frost `avoid_objects` = **gem:Golden, box:Pink** (variation) : Golden Ice Crystal publié 2 fois en 26 h (31/12 et 01/01, même format « Golden Ice Crystal: 1 Cut vs {n} Cuts ») et Pink Ice Block repris le 03/01 après le 31/12.
- Football et debate : aucun réglage (topics) ne change le plafond — heures (08 h 30, 13 h, 18 h 20 UTC) et sujets donnent tous 217–255 (football) et 61–77 (debate). avoid/prefer_topics maintenus.
- Variation YouTube inchangée faute de mesure des nouveaux looks : séries non distribuées cake 8, forge 6, crystal 4, fruit 3 → min_look_diff 6/6/6/5, look_avoid tool cleaver / cam orbit / stage decor (ajoutés le 29/12), ≥ 3 valeurs permises par dimension ; pas de look_prefer ; frost sans réglage de look.

**Actions propriétaire.** (1) **Metricool → YouTube** : les Shorts publiés depuis le 25/12 n'arrivent plus dans les statistiques (reconnecter les 5 chaînes YouTube dans Metricool, ou vérifier dans YouTube Studio que les Shorts du 31/12 et du 01/01 sont publics) ; sans ces chiffres, le moteur de variation ne peut pas être évalué. (2) TikTok : les deux comptes plafonnent (Rage FC ≈ 240, debate ≈ 70) ; le pseudo par défaut du compte debate reste à changer. (3) PC : frost répète ses objets ; titres sans outil (frost Golden laser, fruit Lime laser).

**Effet des changements précédents.** YouTube : aucun nouveau `views_24h` — cake 2 614 (28) → 12 (4) ; forge 1 022 (23) → 4 (2) ; crystal 914 (33) → 2 (2) ; fruit 2 028 (34) → 4 (3) ; frost 1 313 (12) → 1 105 (4). Football : 256 (10, avant le 30/12) → 243 (3 : 252, 245, 232) ; prefer_topics messi-ronaldo (01/01) → 232, sans effet. Debate : 72 → 73 (1). Par outil depuis le 30/12 : cleaver 0, laser 0, wire 0, saw 0 vidéo mesurée (11 Shorts publiés : cleaver 1, laser 2, wire 4, saw 4 — aucune statistique Metricool).
