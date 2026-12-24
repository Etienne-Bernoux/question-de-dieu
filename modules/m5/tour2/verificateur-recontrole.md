---
title: "Question de Dieu : M5, second tour, vérificateur formel, recontrôle"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, verification]
status: draft
updated: 2026-12-24
---

# M5, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant D-1 à D-26 (commits 02f7abc et 71559f7 pour M5, 6e641c4 pour M4). Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; SOUS RÉSERVE, avec la réserve ; NON VALIDE, avec un contre-modèle. « Mécanique » renvoie à la section « M5, recontrôle (2026-12-24) » des [annexes](../../../annexes/verifications.md) : aucun contre-modèle dans des classes finies, ou modèle écrit évalué tel quel. « Main » : refait à la main seulement.

Résultat.

1. Script `check_m5_rc.py` : code 0, 1581 contrôles, 0 échec ; 17 mutants d'encodage, 17 tués ; 582 retraits de prémisses, tous « tombe ».
2. **Une ligne est NON VALIDE** : table A, Cb et Cm vers `¬G` par Nht, Préc_f et Pr_c. L'erreur vient de mon rapport du premier tour (R-1).
3. Conformité : D-1 à D-25 reportées, aucune omission. Quatre des textes à corriger étaient dans la commande même (R-1, R-2, R-4, R-8).
4. Les treize routes ajoutées sont VALIDES telles que rédigées ; aucune prémisse superflue.
5. Repli de S : l'écart signalé est exact. Il charge une route sur 24 vers `¬G`, aucune sur 8 vers `G`, et une vers GB_S.
6. Lim_Tp : le contre-modèle du sceptique est exact ; Lim_Tk entraîne Lim_Tp, non l'inverse.
7. M4 : la première voie de Has tient, sans Lim_F1c. T55 (a) avec Kdep_e demande moins que ce qui est écrit (R-8).
8. Routes par camp : 8 vers `G`, 24 vers `¬G`, colonnes inchangées, avec ou sans Lim_Tp.
9. Sous M5-4 (b), les lignes (j), (o) et (p) manquent à la liste de D42 (R-2).
10. La clause M5-8 n'est jamais de trop, mais elle manque là où un modèle commun ou un témoin donne une valeur à un être nécessaire (R-9).

Neuf corrections, R-1 à R-9, au mot près, en partie 9.

## 1. Conformité, D-1 à D-26

Lecture à la main des corrections contre les textes ; les énoncés qu'elles portent sont contrôlés dans les parties suivantes.

| Correction | Verdict | Remarque |
|---|---|---|
| D-1 | CONFORME | les sept textes du provisoire sont en place : `hypotheses.md` l. 163 et 167, `definitions.md` l. 53, T65, T68, T69, `index.md` |
| D-2 | CONFORME | mais le n° 12 et la ligne Cb ; Cm, repris de moi, sont à corriger : R-4, R-1 |
| D-3 | CONFORME | n° 5 sans objet, le texte visé ayant disparu |
| D-4 | CONFORME | treize routes, partie 2 |
| D-5, D-6, D-7 | CONFORME | listes de mentions incomplètes : R-3 |
| D-8 à D-13 | CONFORME | totaux exacts, partie 7 |
| D-14 à D-17 | CONFORME | T66 (d) sous D42 : R-2 |
| D-18 | CONFORME | portée de la clause : R-9 |
| D-19 | CONFORME | le texte demandé oubliait trois lignes : R-2 |
| D-20, D-21 | CONFORME | R-6 pour M5-6 et M5-11 |
| D-22 | CONFORME | partie 6 |
| D-23 | CONFORME | juste : rien n'est à changer en M4 ; l'effet est en T63 (e), qui exclut T55 (h) |
| D-24 | CONFORME | partie 6 |
| D-25 | CONFORME | le texte demandé dit « Pc partout » ; `r` suffit : R-8 |
| D-26 | HORS PÉRIMÈTRE | juste : les fiches ne sont pas au formalisateur ; elles ont été traitées à part (77e4ed5, 47b0cf6, 99099c2, 5248068, 5ec3794, puis les certifications). Je ne les ai pas relues ici |

Aucun ÉCART entre une correction demandée et son report.

## 2. Les treize routes ajoutées

Pour chacune : aucun contre-modèle ; chaque prémisse retirée, avec et sans E1 tenue vraie, laisse un contre-modèle ; témoins et modèles communs du texte évalués tels quels.

| Route | Verdict | Remarque | Contrôle |
|---|---|---|---|
| T65 (a′), avec O_F, et avec O_F′ | VALIDE | O_F′ plus faible suffit | mécanique |
| T65 (b′) | VALIDE | | mécanique |
| T65 (d) | VALIDE | | mécanique |
| T65 (e) | VALIDE | (b) lue « aucun cycle » ; témoin de (b) infini | mécanique ; choix et chaîne, main |
| T65 (f) | VALIDE | | mécanique |
| T66 (c′) | VALIDE | Lim_BM dans `r` nécessaire, partie 3 | mécanique |
| T66 (j), (k) | VALIDE | | mécanique |
| T66 (l) | VALIDE | | mécanique ; modèle sous Pc et E1, main |
| T66 (m) | VALIDE | | mécanique |
| T66 (n) | VALIDE | avec Lim_Tk ; partie 4 pour Lim_Tp | mécanique |
| T66 (o), (p) | VALIDE | | mécanique |

Statut de chacune, « DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne » : exact. Pour la clause, partie 8.

## 3. Le repli de S

S se lit « une chose bonne, et non mauvaise, tient à l'attitude de `x` ».

| Question | Verdict | Contrôle |
|---|---|---|
| T66 (c′) sans Lim_BM tombe ; témoin modèle 1, `Bon(a)`, `Mauvais(a)`, `Tient(a, a)` | VALIDE, témoin exact | mécanique |
| T67 (c) vers GB_S sans Lim_BM tombe ; même témoin | VALIDE | mécanique |
| Les deux tiennent avec Lim_BM dans `r` | VALIDE ; rien n'est superflu, et « partout » n'est pas requis | mécanique |
| Sous la scission en deux termes, Lim_BM est inutile | VALIDE : T65 (a), T66 (a), (c), (c′) et T67 (c) y passent sans elle | mécanique |
| Autres routes chargées ou allégées | AUCUNE, sur les 32 | mécanique |

Compte par camp : vers `G`, 0 route chargée sur 8, 0 allégée ; vers `¬G`, 1 chargée sur 24, T66 (c′), 0 allégée ; hors des deux camps, 1 chargée, T67 (c) vers GB_S.

Pourquoi elles seules : H4_S repliée entraîne l'ancienne, donc les routes qui en partent, T66 (c) et (h), restent valides. Sa contraire, non-H4_S, devient plus faible, et GB_S plus forte : une route qui part de l'une, ou qui arrive à l'autre, peut être chargée. T66 (c′) est la seule des 32 à partir de non-H4_S. T67 (d), (i) et GP_K aussi.

Une prémisse plus faible que Lim_BM suffit : « une chose de `r` est bonne et non mauvaise », à la place d'Exb. Facultatif ; aucune correction demandée.

## 4. Lim_Tp à côté de Lim_Tk

| Question | Verdict | Contrôle |
|---|---|---|
| Lim_Tk entraîne Lim_Tp ; non l'inverse | VALIDE | mécanique |
| Contre-modèle du sceptique (SD5-14) contre T66 (h) par Kdep, Lim_Tp seule | VALIDE : (h) tombe, avec Kdep comme avec Kdep_e | mécanique |
| Le même contre T66 (n), Lim_Tp seule | VALIDE : (n) tombe | mécanique |
| Les trois thèses non-H3 et Lim_Tp donnent O_D et non-H4_S | VALIDE ; chacune des quatre prémisses est nécessaire ; Lim_Tp dans `r` suffit pour O_D dans `r` | mécanique |
| T66 (h) par Nht et Pt, avec Lim_Tp | VALIDE, si Pt couvre aussi « choisit » et « vise ». Pt de M4 le fait ; sans « choisit », un contre-modèle | mécanique |
| T66 (h) par Kdep, Cdep et Fdep ensemble, avec Lim_Tp | VALIDE ; non écrit au module | mécanique |
| T66 (n) avec non-H3_C et non-H3_F jointes | VALIDE | mécanique |
| T67 (i) avec Lim_Tp et les trois thèses | VALIDE | mécanique |

## 5. Les autres points signalés

| Cible | Verdict | Remarque | Contrôle |
|---|---|---|---|
| O_F′ et Dép° | VALIDE | Dép° strictement plus faible que Dép | mécanique |
| Paire : Exv, O_T, Dép_F vers `G` ; Exv, O_T, Dép° vers `¬G` | VALIDE | dans chacune, une prémisse et une seule est rendue vraie par la conclusion ; la portée `r` suffit ; O_D ne suffit pas avec Dép°, contre-modèle exact | mécanique |
| Forme sans attitude, vers `G` et vers `¬G` | VALIDE | que la cause existe ou qu'une cause absente soit admise. Rendues vraies : aucune vers `G` ; Dép_c et O_Dc vers `¬G`. Hors compte, juste | mécanique |
| T61, `Δ` fini essayé ; T64, « `Mauvais` de rien » en (b) | VALIDE | la clause est nécessaire en (b) | mécanique ; `Δ` quelconque, main |
| T63 (a), C sans P quand Lim_C1c est fausse ; avec elle, C donne P | VALIDE | V, I, P, F, S sans C : modèle exact | mécanique |
| T63 (e), routes de T55 contre H4_C, sauf (h) | VALIDE | chaque route garde ses hypothèses | mécanique |
| T62 (d), sous O_Nd | VALIDE | O_Nd plus faible que O_N ; témoin exact | mécanique |
| T66 (e), H4_V et Bdep dans `r`, sous M5-5 (b) | VALIDE | | mécanique |
| T66 (d), H4 lue au sens I_d | VALIDE | H2_d nécessaire ; le contre-modèle du texte est exact | mécanique |
| T67 (h), (i) | VALIDE | | mécanique |
| T69 (a), (b), (e) | VALIDE | | mécanique |
| T70 (e), (f), Red_N | VALIDE | l'encodage est juste : comme `y` existe, « s'il existait un être nécessaire, `y` n'existerait pas » veut dire que `y` réprouve et que `N = ∅` | mécanique ; sens du mot, main |
| T71 (a) à (g), chaque sens | VALIDE | prémisses de chaque sens exactes | mécanique ; choix, main |
| T71, phrase d'en-tête | SOUS RÉSERVE | « ne porte la mention » est exact pour l'énoncé 1, non pour l'énoncé 2 en (a), (b), (c) : R-5 | mécanique |
| Réserve de D42, T66 (d) sous M5-4 (b) | VALIDE | le modèle `{g, h, c} / {g, h}`, `h → c`, `Mauvais(c)` vérifie H4_I ainsi lue, H2_s, Cm et `G` : (d) garde un modèle commun, et ne donne plus `¬G`. Avec H2_u à la place de H2_s, ou avec Uniq, plus de modèle commun | mécanique |
| Lignes visées en D42 | SOUS RÉSERVE | (j), (o), et (p) si HM_V est lue de même, perdent aussi leur modèle commun : R-2 | mécanique |

## 6. M4

| Cible | Verdict | Remarque | Contrôle |
|---|---|---|---|
| T54 (d), T55 (d), Has dite de toute chose, même absente | VALIDE | sans Lim_F1c. Has « dans `r` » ne suffit pas : il la faut partout | mécanique |
| « Has est plus forte que Fdep » | VALIDE | Fdep et Fdep_e ; réciproque fausse | mécanique |
| T66 (g) de M5 par Has | VALIDE | sans Lim_F1c | mécanique |
| Kdep, Cdep, Fdep et non-H3_L | VALIDE | aller : rien ; retour : Pr_c et Pc partout, Pn_i, et la limite d'existence | mécanique |
| Les mêmes et GI_L | VALIDE | aller : `G` ; retour : comme ci-dessus. Le contre-modèle `{g, c} / {g}`, sans cause, `Connaît(c, c)`, est exact | mécanique |
| Conn dans `r` et Uniq | VALIDE | aller : rien ; retour : L7 | mécanique ; choix, main |
| Or_K | VALIDE | aller : Sav et L7 ; retour : L7 et Uniq | mécanique ; choix, main |
| Or_KC | VALIDE | de même, Ag pour Sav | mécanique ; choix, main |
| Kdep_e, Cdep_e, Fdep_e : T54 (a), (e), (f), T55 (b) | VALIDE | | mécanique |
| Les mêmes et non-H3_L | VALIDE | retour : Pr_c et Pc partout, Pn_i, **sans** la limite ; non écrit en M4 : R-8 | mécanique |
| T55 (a) avec Kdep_e, « demande Pc partout, d'après le vérificateur » | SOUS RÉSERVE | valide, mais trop chargé : Pc dans `r` suffit, et aucune Pc si la source que donne Or_K existe. Sans Pc, source absente admise : `{a} / {a}`, `u → a`, `Connaît(a, a)`, `Connaît(u, a)`. L'énoncé vient du nécessitariste et du débat (D-25), non de mes rapports : R-8 | mécanique |

## 7. Tables et compte

Tables A, B, C et D de `hypotheses.md`, refaites ligne à ligne. Une seule ligne tombe.

**NON VALIDE : table A, « Cb ; Cm », par Nht, Préc_f et Pr_c.** Contre-modèle : `{g, w, e, c} / {g, w, e}`, `Bon(c)` (`Mauvais(c)` pour Cm) ; `g` hors du temps dans les deux situations ; dans `r`, `w → e`, `w → c`, `w` avant `e` et avant `c` ; dans `s2`, `e → w`, `e` avant `w`. `w` et `e` y sont inévitables et causés, `c` est contingente, `g` est nécessaire. Cb (Cm), Nht, Préc_f, Pr_c, Pc, (b) et `G` sont vraies ; Pn_i et H2_s sont fausses. Avec L7 entière, il n'y a plus de modèle du tout : toute suite de causes partant de `c` finirait à un être nécessaire, qui serait cause, donc dans le temps, contre Nht. Ces prémisses se contredisent alors ; ce n'est pas une route. J'avais écrit cette ligne au premier tour ([rapport](../tour1/verificateur.md), l. 147) : l'erreur est de moi, le formalisateur l'a reportée fidèlement. Les autres variantes de la ligne, par H2_s, H2_d ou H2_u, et par Cnst ou Cnst_i, sont VALIDES.

Mentions de la table C : exactes, mais plusieurs énoncés du module portent la mention sans y être (R-3) ; « en ont une » se lit « en ont une au moins » (R-4).

| Camp | Routes | Une prémisse que la conclusion rend vraie | Une existence affirmée | Informatives | Récrites |
|---|---|---|---|---|---|
| Vers `G` (T65) | 8 | 3 : (a′), (b′), (d) | 8 | 8 | 0 |
| Vers `¬G` (T66) | 24 | 22 : toutes sauf (i) et (l) | 8 | 23 | 1 : (c) |

Tableau du bilan : VALIDE. Ni le repli, ni Lim_Tp ne change un nombre : Lim_BM n'est rendue vraie ni par `G` ni par `¬G`, et les variantes par Lim_Tp ont les mêmes marques. Effacement : 1 route sur 8 et 8 sur 24 si `Tient` n'est pas un mot moral ; 1 sur 8 et 6 sur 24 s'il l'est : VALIDE. M5-13 (b), sans `Tient` : tombent 5 sur 8 et 10 sur 24 : VALIDE, compté cette fois par script. Ces nombres dépendent de l'écriture, comme le bilan le dit.

## 8. La clause « SOUS la lecture de travail M5-8 »

Contrôle à la main. Critère pris du texte lui-même (T60 (d), T68 (b), T70) : la clause est due quand une preuve passe par T12 (e), L15 ou L17, ou quand un modèle donne une valeur ou une attitude à un être nécessaire, car une base qui contiendrait ce mot pourrait lui donner une raison.

- **De trop** : nulle part.
- **Présente et juste** : L17, T60 (d), T61, T63 (a), (c), (d), T64, T65 (c), (e), T67 (a), (b), T68 (b), T69 (e), T70, T71.
- **Manque, dérivation** : le paragraphe « Sous M5-7 (b) » de T65 emploie L4, donc T12 (e). T71 : le texte vise « les lignes qui emploient le lot ou L7 », et (c) n'emploie que Pr_c dans `r`.
- **Manque, modèles seulement** : T65 (a), (a′), (b), (f), T66, T67 (c) à (i), T60 (c), T62 (d), T69 (a), (b). Leurs dérivations n'en dépendent pas ; leurs modèles communs ou témoins, comme `{a}`, `Bon(a)`, en dépendent. Verdict : SOUS RÉSERVE. Une phrase générale suffit (R-9).

## 9. Corrections demandées, au mot près

Les numéros de ligne sont ceux de 24376b3. Un lien à écrire est donné entre accents graves, à ôter au report.

**R-1.** `modules/m5/hypotheses.md`, table A, ligne « Cb ; Cm » (l. 40). Remplacer « ou Nht, Préc_f et l'une de Pr_c, H2_s, H2_d, H2_u » par « ou Nht, Préc_f et l'une de H2_s, H2_d, H2_u ».

**R-2.** `modules/m5/definitions.md`, D42, « Si tu la refuses » (l. 111). Remplacer « les prémisses des lignes de T66 (c) à (h) qui ont H4_L parmi elles n'ont plus de modèle commun » par « les prémisses des lignes de T66 qui ont H4_L parmi elles, sauf (d), n'ont plus de modèle commun ». Remplacer « Lignes visées : (c), (e), (f), (g), (h). Pour (d), réserve du formalisateur, à contrôler : si « un être nécessaire est sans effet mauvais » suffit à H4_I, le modèle `{g, h, c} / {g, h}`, `h → c`, `Mauvais(c)` vérifie H4_I, H2_s et Cm. » par « Lignes visées : (c), (e), (f), (g), (h), (j), (o) ; et (p), si HM_V se lit de même. Pour (d), si « un être nécessaire est sans effet mauvais » suffit à H4_I, le modèle `{g, h, c} / {g, h}`, `h → c`, `Mauvais(c)` vérifie H4_I, H2_s et Cm, et `G` y est vraie : (d) ne donne plus `¬G`. Avec H2_u à la place de H2_s, ou avec Uniq en plus, il n'y a plus de modèle commun. »

**R-3.** `modules/m5/hypotheses.md`, partie C. À la fin de la ligne « Équivaut à `¬G` sous `Γ` » (l. 93), ajouter : « De même : H4_V sous Fnd, O_D et Tdep, ou sous Fnd_f et Tdep ; H4_S sous Lim_Tk et Kdep, ou sous Lim_Tk (ou Lim_Tp), Nht et Pt ; H4_F sous Nht et Pt, ou sous Nht, Préc_f et Lim_F1c ; HM_V sous Mdep ; O_D sous H4_V, Fnd et Tdep ; Nht sous H4_P et Préc_f ; Dép dans `r` sous ID ; Dép et non-H3_K ensemble, sous Exv et Lim_Tk. Liste des routes de T66, non close. » À la fin de la ligne « Équivaut à `G` sous `Γ` » (l. 94), ajouter : « Dép_F, sous Exv, O_N et Var_f ; O_F′, sous Exv et Dép_F. »

**R-4.** `modules/m5/hypotheses.md`, dernière ligne de la partie C (l. 99). Remplacer « (j), (k), (m) à (p) en ont une » par « (j), (k), (m) à (p) en ont une au moins ». (j) en a deux, H4_V et O_D ; (n) aussi, Dép et non-H3_K. Le texte venait de ma liste (D-2, n° 12).

**R-5.** `modules/m5/resultats.md`, T71. En tête (l. 299), remplacer « Aucune ligne, sauf (g), ne porte la mention « équivaut à … sous … » : le retour n'y va pas seul. » par « L'énoncé 1 ne porte la mention « équivaut à … sous … » qu'en (g) : ailleurs, le retour vers lui n'y va pas seul. L'énoncé 2, en (a), (b) et (c), équivaut à l'énoncé 1 sous les prémisses du sens « de 2 à 1 ». » Au statut (l. 316), remplacer « les lignes qui emploient le lot ou L7, SOUS » par « (a) à (d′) et (f), SOUS », et ôter « Rédaction à contrôler. »

**R-6.** Bilan et décisions.

- `modules/m5/bilan.md`, M5-5 (l. 93) : « Bdep dans `r` (à la main) » devient « Bdep dans `r` (contrôlé par script) ». Même changement dans `methode/decisions-provisoires.md`, M5-5 (l. 144).
- `modules/m5/bilan.md`, M5-6 (l. 94) : « Lim_BM : `¬G`, avec Dép, Var_d et Bsc. » devient « Lim_BM : `¬G`, avec Dép, Var_d et Bsc, et en T66 (c′). » `methode/decisions-provisoires.md`, M5-6 (l. 145) : « Lim_BM sert `¬G` à part, avec Dép, Var_d et Bsc : » devient « Lim_BM sert `¬G` à part, avec Dép, Var_d et Bsc, et en T66 (c′) : » ; « une route vers `¬G`, avec Dép, Var_d et Bsc, a une prémisse établie » devient « deux routes vers `¬G`, celle de Dép, Var_d et Bsc, et T66 (c′), ont une prémisse établie ».
- `modules/m5/bilan.md`, M5-11 (l. 99) : « T66 (h) et (n) perdent une prémisse à nommer » devient « T66 (c′), (h) et (n) perdent une prémisse à nommer ». `methode/decisions-provisoires.md`, M5-11 (l. 150) : « T66 (h) et (n) y perdant » devient « T66 (c′), (h) et (n) y perdant » ; « (contre-modèle à la main, à contrôler) » devient « (contre-modèle contrôlé par script) ».
- `modules/m5/bilan.md`, M5-13 (l. 101), et `methode/decisions-provisoires.md`, M5-13 (l. 139) : « (compte à la main) » devient « (compte par script) ». Dans la seconde, « Coût relevé par le formalisateur au report, à contrôler : » devient « Coût relevé par le formalisateur au report, contrôlé : ».
- `modules/m5/bilan.md`, l. 103 : ôter « (à contrôler) ».
- `modules/m5/bilan.md`, l. 16 : « Les corrections n'ont pas encore été recontrôlées : ce qui est écrit de neuf porte « à contrôler ». » devient « Les corrections ont été recontrôlées (`[recontrôle](tour2/verificateur-recontrole.md)`). »
- `modules/m5/bilan.md`, « Reste à contrôler » (l. 135) : remplacer le premier point par « Les choix successifs, les chaînes infinies, L18 (b), les ensembles quelconques de T61 et T64, le sens de `Vient`, la portée de la clause M5-8. »
- `methode/decisions-provisoires.md`, l. 133 : « les corrections D-1 à D-26 ne sont pas encore recontrôlées, et une ligne qui en dépend se rouvre si un contrôle les réfute » devient « les corrections D-1 à D-26 sont recontrôlées (`[recontrôle](../modules/m5/tour2/verificateur-recontrole.md)`) ; aucune des quatorze lignes ne tombe ». L. 160 : ôter « , le contre-modèle de M5-11 ».

**R-7.** « À contrôler », à lever là où le contrôle est passé.

- `modules/m5/definitions.md`, l. 91 : ôter « (à contrôler) ».
- `modules/m5/hypotheses.md`, l. 87 : « (texte du formalisateur, à contrôler). Les effets de Lim_Tp sont à contrôler. » devient « (texte du formalisateur). Contrôlé, ainsi que les effets de Lim_Tp. » L. 121 : vider la case « Lim_BM : à contrôler ». L. 147 : « prises ensemble : à contrôler. » devient « prises ensemble. » ; « contre-modèle à la main du sceptique » devient « contre-modèle du sceptique » ; « sans connaissance ; à contrôler. » devient « sans connaissance. » ; « les trois thèses non-H3 (à contrôler). » devient « les trois thèses non-H3. »
- `modules/m5/premisses.md`, l. 88 : ôter « (à contrôler) ».
- `modules/m5/index.md`, l. 16 : « non encore recontrôlées » devient « recontrôlées ».
- `modules/m5/resultats.md` : ôter « (à contrôler) » aux l. 79, 94, 96, 146, 201 ; ôter « : à contrôler » l. 166 ; « (à la main, à contrôler) » l. 176 et 188 ; « à contrôler ; » l. 231. L. 100 : « (e) à contrôler, chaque route gardant ses hypothèses de T55 » devient « (e) DÉMONTRÉ SOUS HYPOTHÈSES celles de la route de T55 employée ». L. 110 : ôter « ; GB_C, et « `Mauvais` de rien » en (b), à contrôler ». L. 249 : ôter « ; (c), pour Lim_BM, (h) et (i) à contrôler ». L. 287 : ôter « , à contrôler ». L. 295 : ôter « (f) à contrôler ; ».
- `modules/m5/resultats.md`, l. 327 à 334 : le titre devient « ## Pas fragiles » ; ôter les points 1 à 4, contrôlés ; garder 5 et 6. L. 338 : « Rien de ce qui est marqué « à contrôler » n'a été contrôlé. » devient « Les corrections ont été recontrôlées (`[recontrôle](tour2/verificateur-recontrole.md)`). »
- `modules/m4/hypotheses.md`, l. 25 : « (à contrôler, relecture du 2026-12-24) » devient « (relecture du 2026-12-24) » ; l. 96 : ôter « (à contrôler) » ; l. 212 : ôter « À contrôler. ». `modules/m4/resultats.md`, l. 213 : ôter « (à contrôler) ».

**R-8.** `modules/m4/hypotheses.md`, l. 212. Remplacer « T55 (a) demande alors Pc partout, d'après le vérificateur. » par « T55 (a) demande alors Pc dans `r`, sauf si l'on écrit que la source que donne Or_K existe. Kdep_e équivaut à non-H3_K si l'on admet aussi Pr_c et Pc partout et Pn_i, sans la limite d'existence ; de même Cdep_e et non-H3_C, Fdep_e et non-H3_F. »

**R-9.** `modules/m5/resultats.md`, clause M5-8.

- Après la citation « Lecture de travail M5-8 » et le paragraphe « Ce que deviennent ces résultats » (l. 20), ajouter : « Un modèle commun ou un témoin où un être nécessaire porte `Bon`, `Mauvais` ou `Tient` emploie aussi cette lecture. La clause porte alors sur ce modèle, non sur la dérivation ; elle vaut pour T60 (c), T62 (d), T65, T66, T67 et T69 (a), (b), et n'y est pas répétée. »
- « Sous M5-7 (b) » (l. 152) : « par L4. » devient « par L4, SOUS la lecture de travail M5-8 (dans une base, à revoir par T12 (e)). »
- `modules/m5/bilan.md`, « Ce que le module établit » : à T67, « table D des `[hypothèses](hypotheses.md)` » devient « table D des `[hypothèses](hypotheses.md)` ; (a), (b) : lecture de travail » ; à T70, « D43 » devient « D43 ; lecture de travail » ; à T71, « celles du sens » devient « celles du sens ; (a) à (d′), (f) : lecture de travail ».

Aucune de ces corrections ne fait tomber une route de T65, T66 ou T67.

## 10. Ce qui n'est pas contrôlé par script

- **À la main seulement** : les choix successifs, partout où L7 les nomme ; les chaînes infinies (témoins de (b) en T65 (e) et T67 (a), (b), modèle de T66 (l) sous Pc et E1) ; (b_fin) et (b_ens) en T55 (a) ; L18 (b) ; les ensembles `Δ` quelconques de T61 et T64 ; la conformité (partie 1) ; la portée de la clause M5-8 (partie 8) ; l'attribution d'un texte à son auteur.
- **Ni par script, ni à la main** : le sens de `Vient` ; ce qui compte comme une attitude ; la clause 1 des camps, au-delà des routes citées ; la certification des fiches.
- **Bornes** : 3 choses et 3 situations au plus, et une chose hors de tout domaine ; 4 choses et 1 situation pour les équivalences. Le contre-modèle de la partie 7 a 4 choses : il est écrit, non trouvé, et les classes ne l'auraient pas montré. « Aucun contre-modèle » n'est donc pas une preuve ; la preuve est au texte.
