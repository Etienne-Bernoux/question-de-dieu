---
title: "Question de Dieu : M3, recontrôle après corrections, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, verification]
status: draft
updated: 2026-12-23
---

# M3, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant D-1 à D-33 (commits 79f6a5a, 0dc20ff, 2754226), et l'écart levé par 94828ed. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec ce qui manque. « Mécanique » renvoie à la section « M3, recontrôle après corrections (2026-12-23) » des [annexes](../../../annexes/verifications.md) ; « main » veut dire refait à la main seulement. Aucune note n'est corrigée ici.

Résultat : aucune conclusion de route ne tombe. Trois passages sont INVALIDES : le témoin « `r` vide » de g6, la donnée de durée après T44, et une phrase de M2 sur la finitude, périmée. Les réserves portent sur la lecture des hypothèses, sur des témoins et sur des renvois.

## 1. T44, routes

| Cible | Verdict | Pas, ou prémisse manquante | Contrôle |
|---|---|---|---|
| g7, g11, g12, validité | VALIDE | | mécanique |
| g8, g9, g10, validité | VALIDE | PI_d y est construite, non accordée ; en g8, Fin est vraie d'office, le domaine ayant trois objets au plus | mécanique ; g8 pour un nombre fini quelconque, main |
| g13, validité | VALIDE | au fini, les choix n'y servent pas | mécanique au fini ; choix, main |
| n8 | VALIDE | HT0 suit bien d'Iso et de Préc_f | mécanique |
| n9, n10 | VALIDE | | mécanique |
| n11 | VALIDE | précision : un être nécessaire hors du temps reste au domaine de chaque instant, et n'a pas commencé au sens (2) ; Deb_2 l'exclut donc aussi | mécanique |
| g1 à g6, n1 à n7, témoins | VALIDE dans la lecture « dans `r` », sauf les lignes ci-dessous | | mécanique |
| g6, témoin « Présence maintenant : `r` vide » | **INVALIDE** | `r` vide rend E1 fausse, et E1 est au fond : le modèle ne vérifie pas les autres prémisses | mécanique |
| « Une chose présente maintenant » (g6, g8, g9, g10), statut | SOUS RÉSERVE de M3-1 bis (i) | sous (ii), c'est un énoncé daté, donc pas une observation ; « établi avec observation » ne s'y applique pas. Elle n'est pas inscrite au registre avec un refus : clause 1 de « sert » | main |
| « Un contingent existe » (n3, n4) | SOUS RÉSERVE | même défaut d'inscription : clause 1 | main |
| g8, g9, témoin de « une chose présente maintenant » | SOUS RÉSERVE | aucun n'est écrit | mécanique |
| g10, superfluité | SOUS RÉSERVE | la phrase est vraie, mais incomplète : E1 et Ct étant là, « une chose présente maintenant » est superflue aussi avec Réal_B, et avec Us_c jointe à Fin. Elle ne l'est pas avec Réal | mécanique |
| g10, témoin de Fin | SOUS RÉSERVE | non écrit ; T36 (e) convient | mécanique |
| Fin « Sans Pn_i » | SOUS RÉSERVE | vraie si les hypothèses sont lues dans `r` ; lues comme elles sont inscrites, « dans toute situation », `z` y manque à Pr_c (g1, g2, g7, g11), à Deb_c,2 (g5, g12, g3 pour `i = 2`) ou à Com_1 (g13, g3 et g4 pour `i = 1`) dans la seconde | mécanique |
| Pc partout, en g1 et g2 | SOUS RÉSERVE | non superflue seulement si Préc_ε, Préc_f sont lues dans `r` ; posées partout, elles la donnent (T40 le dit déjà) | mécanique |
| n8, témoins de Préc_f, MC_ci et Com_i | SOUS RÉSERVE | nombre de situations non dit ; avec une seconde situation sans lien de cause, Iso lue partout y est fausse | mécanique |
| g3, g4, g13, choix successifs | SOUS RÉSERVE | la clause 4 n'est pas établie, comme le texte le dit : si le principe est vrai, aucun modèle ne le met en défaut | main |
| g3, g4, g13 avec (b_fin) | VALIDE | témoins de chaque prémisse finie corrects ; ceux de (b) rendent (b_fin) fausse | mécanique |
| « Une donnée de durée » | **INVALIDE** | pas fautif : « l'intervalle entre `a` et maintenant ». `Dur_q(a, e)` peut porter sur un instant de `e` après maintenant. Contre-modèle : instants `0`, `1`, `2` ; `a` à `0`, `e` à `1` (maintenant) et à `2` ; `B = 1`, `q = 2` ; seconde situation vide : Réal_B et Suiv vraies, tout est contingent | mécanique |

Corrections minimales, au mot près :

1. Statut de T44. Remplacer « établi avec observation là où E1 ou « une chose présente maintenant » figure » par : « établi avec observation là où E1 figure. « Une chose présente maintenant » est une hypothèse de sa ligne ; si M3-1 bis passe à (i), alors elle est une observation. » Inscrire « Une chose présente maintenant » et « Un contingent existe » au registre et dans les hypothèses. Refus de la première : « rien n'est présent à l'instant donné ; aucune contradiction : `a` contingent, hors du temps, instants de τ2 vides ». Refus de la seconde : « tout ce qui existe est inévitable ; aucune contradiction : modèle 1 ». Sans enregistrement donné, « maintenant » n'a pas d'emploi (D23) : y lire « un instant donné ».
2. g6, g8, g9, témoin. Remplacer « `r` vide, instants de τ2 » par : « `a` contingent, hors du temps, instants de τ2 vides », et l'écrire aussi en g8 et g9.
3. g10. Ajouter : « Fin : T36 (e). E1 et Ct étant données, « une chose présente maintenant » est aussi superflue avec Réal_B, et avec Us_c jointe à Fin. Avec Réal elle ne l'est pas : `a` contingent, présent à chaque instant de τ2 jusqu'à `-5`, absent ensuite. »
4. Fin « Sans Pn_i ». Remplacer par : « deux situations de domaine {`z`, `u`}, `z` cause de `u` dans l'une, `u` cause de `z` dans l'autre. Cause à `0`, effet à `1` (g1, g2, g5, g7, g11, g12) ; cause hors du temps, effet à `1`, instants `0` et `1` (g3, g4, g13) ; tous deux à chaque instant de τ2 (g6, g8, g9, g10). » Ce témoin vaut dans les deux lectures.
5. Sens (r), après la définition de `L` : « Une hypothèse énoncée « dans toute situation » y est inscrite aussi dans sa forme restreinte à une situation, que T44 emploie ; son refus vaut pour elle. » Sans cette phrase, Pc partout est superflue en g1 et en g2.
6. n8. Écrire : « témoins à une seule situation ».
7. n11. Après « aucun instant où il manque ne le précéderait », ajouter : « ; hors du temps, il n'aurait pas commencé non plus ».
8. Donnée de durée. Après « `q > B`, `e` étant présent maintenant », ajouter : « l'instant de `e` à la durée `q` de `a` étant maintenant ». Cette version est VALIDE (mécanique). La clause « `e` n'est présent à aucun instant après maintenant » suffit aussi.

## 2. Résultats modifiés

| Cible | Verdict | Pas, ou prémisse manquante | Contrôle |
|---|---|---|---|
| T43 (a), (b), (c) | VALIDE | (b), première phrase, avec les choix | mécanique au fini ; choix et infini, main |
| T43 (d), témoin | VALIDE | la cause ajoutée peut n'exister dans aucune situation ou dans toutes : FE, les énoncés nommés et (b_fin) tiennent dans les deux cas. Le témoin est plus général que demandé, sans défaut | mécanique, trois objets |
| L12 | VALIDE | (iii) emploie la borne ; aucune prémisse cachée | mécanique par troncature, au second tour ; (iii), main |
| L13, énoncé | VALIDE | | mécanique au second tour |
| L13, preuve | SOUS RÉSERVE | « chaque `¬Avec(a, b)` exclut les hyperplans » : si les deux variables sont la même (`¬Avec(a, a)`, ou `a` et `b` d'une même classe), l'ensemble exclu est l'espace entier, non un hyperplan. Le cas tombe bien en (8) | main |
| T36 (c), (d), (e) | VALIDE | (c) sans choix : récurrence et borne ; (e) n'a pas de modèle à domaine fini, et son témoin infini convient | mécanique au fini et par troncature ; longueur quelconque, main |
| T37 (d), partie 2 | VALIDE | n'emploie pas E1, `x` étant donné | mécanique au fini ; choix, main |
| T42 (d) | VALIDE | | mécanique au fini ; choix, main |
| T45 (e) | VALIDE | par n8 et n9 | mécanique |
| T35, second exemple, et écart sur D-15 | VALIDE | l'écart est justifié. Écrit `Dur_1(c(n), c(n+1))`, l'ensemble n'a pas de modèle : `b` serait à plus de toute durée de `c1`. À la lettre de D-15, `Dur_1(c(n+1), c(n))`, il en a un : `c(n)` à `-n`, `b` à `1`. Sans les `¬Dur_q` aussi : tous les `c(n)` à `0` et `1`, `b` à `2` | mécanique jusqu'à six termes et sur une grille ; le tout infini, main |
| T35, « fini est nécessaire » | SOUS RÉSERVE | ce second exemple n'a aucun modèle : il ne montre rien sur T35, dont l'hypothèse est d'en avoir un ; il montre que L13 est faux à l'infini. Le premier exemple suffit à T35 | main |
| D21 (b), variantes (b1), (b2) | VALIDE | | mécanique, deux objets et trois instants |
| D21, phrase « à recontrôler » | SOUS RÉSERVE | ce qu'elle affirme est exact, dont « le témoin de T36 (e) tombe sous (b1) » : les instants y sont des choses sans cause, contre U0. La liste des témoins non établis est incomplète | mécanique, main |
| D8 (a), à sens unique | VALIDE | cohérente avec D22, T38 et les routes qui posent HT0. Lue comme une équivalence, elle donnerait HT0. L'écart avec le fichier des décisions est levé par 94828ed | main |
| T38 (b) | SOUS RÉSERVE | la phrase sur HT0 et « fini ou non », demandées par D-8, manquent, sans écart déclaré ; [hypothèses](../hypotheses.md) (Pc_m) emploie pourtant la première. L'ajout de D-10 sur T38 manque aussi | main |

Corrections minimales, au mot près :

9. L13, preuve. Après « où une variable de `a` égale une variable de `b` », ajouter : « , ou l'espace entier, si les deux variables sont la même ; `Θ` est alors dans le cas (8) ».
10. T35. Déplacer le second exemple en L13, ou le faire précéder de : « Cet exemple ne porte pas sur T35, l'ensemble n'ayant aucun modèle ; il montre que « fini » est nécessaire à L13. »
11. D21. Remplacer « et les témoins de T33 (c), de T36 et de T37 » par : « et les témoins de T33 (c), de T36, de T37 et de T40 à T44 ».
12. T38 (b). Écrire « aucun ensemble, fini ou non, d'énoncés d'absence », et ajouter : « Jointe à HT0, Pc reste exposée à `Cause(a, b)` et `¬Avec(a, a)`. » (DÉMONTRÉ SOUS HYPOTHÈSE HT0). En (a), ajouter : « `Cause(a, b)` et `Avant(a, b)` donnent `E(a)` : c'est un cas de Pc, non Pc. »

## 3. Conditionnels et statuts

| Cible | Verdict | Pas, ou prémisse manquante |
|---|---|---|
| « Si M3-1 bis passe à (i), alors » en L13, T35, T38 (portée), Com, Pc_m, D23, D24, donnée de durée | VALIDE | chacun le porte |
| Emploi en silence d'une observation datée | SOUS RÉSERVE | un seul trouvé : « une chose présente maintenant » en T44 (correction 1) |
| L7, T19 (a), T20, T26 (c) et (d), T27, T29 (b) | VALIDE | choix successifs inscrits ; aucune hypothèse de trop trouvée |
| Cinquième cas du lemme du modèle canonique ; T24, « la seule dans ce cas » | VALIDE | SOUS HYPOTHÈSE Acyc, pour ces parties seules |
| Résultats de M3, hors T44 | VALIDE | hypothèses complètes, aucune de trop trouvée |
| Registre et lexique, D21 à D27 | VALIDE | « proposée, retenue à titre provisoire » ; aucune « admise » |
| Ligne 12 des [prémisses](../premisses.md) | SOUS RÉSERVE | T42 y est dit « vers `G` » : la seconde partie de (d) manque |
| [Définitions de M2](../../m2/definitions.md), paragraphe d'Acyc | **INVALIDE** | « La finitude n'est au registre sous aucun nom » : Fin y est depuis M3 |

13. Prémisses, ligne 12. Remplacer « en T42 vers `G` » par : « en T42 (a) et (d) ».
14. M2. Remplacer « La finitude n'est au registre sous aucun nom et ne s'établit » par : « La finitude est au registre sous le nom Fin (M3) ; elle ne s'établit ».

## Contrôles mécaniques

| Script | Contrôles | Mutants | Codes |
|---|---|---|---|
| `check_m3_recheck.py` | 32, 0 échec ; 109 489 024 couples de situations | 167, tous en 1, cible seule | 0 ; série 0 |
| `check_m3_witnesses.py` | 240 modèles, 1 630 clauses, 0 échec | 240, tous en 1, cible seule | 0 ; série 0 |
| `check_m3_other.py` | 22, 0 échec | 49, tous en 1, cible seule | 0 ; série 0 |

Effectifs d'antécédent, vers `G` : g7 36 714 ; g8 577 179 ; g9 1 375 515 ; g10 1 421 475 (Épu, Réal, Réal_B), 623 427 (Us_c et Fin) ; g11 32 076 ; g12 33 183 ; g13 27 816, 34 908 avec (b_fin). Vers `¬G` : n8 1 464 pour chaque sens ; n9 15 520 ; n10 37 282 120 ; n11 73.

## Ce qui n'est pas contrôlé

- Les choix successifs : aucun modèle fini ne les met en défaut. Leur emploi et leur absence sont relus à la main.
- Les routes au-delà de trois objets et de deux situations ; un passé non borné n'y a que quatre formes par chose (jamais, toujours, instants pairs, instants impairs), suivies de deux instants quelconques.
- La seconde situation ne porte que son domaine, sa cause et la possibilité de Préc_f ; les hypothèses datées y sont lues dans les seuls témoins.
- Les témoins infinis (T36 (b) et (e), T40, T41, T43) : lus à deux profondeurs, 6 et 12, puis à la main pour le tout. Une troncature n'est pas une preuve.
- L12 (iii), la convexité dans L13 et l'allongement de T35 : main.
- Les statuts, les renvois, le registre et le lexique : lecture seule.
- La vérité des prémisses, et le choix des options par l'utilisateur.
