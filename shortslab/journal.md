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
