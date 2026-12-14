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
