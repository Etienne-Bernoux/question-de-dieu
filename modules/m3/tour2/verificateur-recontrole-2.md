---
title: "Question de Dieu : M3, second recontrôle, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, verification]
status: draft
updated: 2026-12-23
---

# M3, second recontrôle

Objet : le commit c29133d, qui applique les quatorze corrections du [recontrôle](verificateur-recontrole.md), et le commit 6c0208b, qui clôt M3 à titre provisoire. Mêmes verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec ce qui manque. « Mécanique » renvoie à la section « M3, second recontrôle (2026-12-23) » des [annexes](../../../annexes/verifications.md) ; « main » veut dire relu à la main seulement. Aucune note n'est corrigée ici.

Résultat : aucune conclusion de route ne tombe. Treize corrections sont conformes, une est mal placée (10). Deux passages sont INVALIDES : la mention « entraînée par `¬G`, sur E1 », et la donnée de durée telle que l'index la résume encore. Une réserve porte sur ma propre correction 8 : elle suppose une lecture d'« intervalle passé » que les notes n'écrivent pas, et que mon script précédent avait prise sans le dire.

## 1. Les quatorze corrections

| N° | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| 1, statut de T44 et deux inscriptions | VALIDE | registre, hypothèses, prémisses (ligne 27) et lexique concordent, chacune avec son refus ; la mention ajoutée est jugée au §2 | main |
| 2, témoin de g6, g8, g9 | VALIDE | prémisses vraies sauf « une chose présente maintenant », E1 vraie, aucun inévitable | mécanique |
| 3, g10 | VALIDE | superfluité avec Épu, Réal_B, Us_c jointe à Fin ; non avec Réal | mécanique ; T36 (e), à la main ici |
| 4, « Sans Pn_i » | VALIDE | le texte est conforme ; une phrase gardée après lui est SOUS RÉSERVE : « Le temps de `r` y est […] tout étant présent à chaque instant » contredit « Cause à `0`, effet à `1` » si « y » vise les trois témoins | mécanique au recontrôle ; phrase, main |
| 5, sens (r) | VALIDE | la phrase sur Pc partout en g1 et g2, ajoutée, est exacte | main |
| 6, n8 ; 7, n11 | VALIDE | | main |
| 8, donnée de durée | SOUS RÉSERVE | appliquée à la lettre dans T44. Prémisse manquante, de mon fait : l'intervalle passé de Réal_B peut finir à maintenant, compris. D22 définit le passé d'un instant par les instants qui sont **avant** lui. Lu ainsi, contre-modèle : instants `0`, `1`, `2` ; `a` à `0`, une chose à `1`, `e` à `2` (maintenant), toutes contingentes ; `B = 1`, `q = 2` : le seul intervalle passé dure `1`, Réal_B et Suiv sont vraies. g9 et g10 n'en dépendent pas, PI_d y donnant un intervalle aussi long qu'on veut | mécanique, deux lectures |
| 9, preuve de L13 | VALIDE | | main |
| 10, T35 et L13 | SOUS RÉSERVE | la phrase « Cet exemple ne porte pas sur T35, l'ensemble n'ayant aucun modèle » est placée **avant** « Second exemple » et suit le premier. Elle se lit donc du premier, qui a un modèle, écrit deux phrases plus haut | main |
| 11, D21 (b) ; 13, prémisses, ligne 12 ; 14, M2 et Fin | VALIDE | | main |
| 12, T38 (b) | VALIDE | voir le §2 | mécanique au fini |

## 2. Ajouts du formalisateur

| Cible | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| « Un contingent existe », « entraînée par `¬G`, sur E1 » | **INVALIDE** | pas fautif : de « aucun être nécessaire » à « un contingent ». D20 laisse un troisième cas, l'inévitable qui dépend. Contre-modèle : deux situations de domaine {`z`, `u`}, `z` cause de `u` dans l'une, `u` cause de `z` dans l'autre ; E1 et `¬G` vraies, rien n'est contingent. C'est le témoin même de « Sans Pn_i ». Il faut de plus Pn_i, Pc partout et (b_L4), par L4 ; or le sens (r) réserve la mention à ce que `X` donne « à elle seule ». E1, enfin, ne parle que de `r`, et l'énoncé, de « la situation considérée » | mécanique : 30 contre-modèles sur 58 cas ; aucun avec les trois prémisses |
| T38 (b), « fini ou non » | VALIDE | objets en nombre quelconque, présents à `1`, sans lien de cause ; Pc y est vraie, HT0 aussi | mécanique, un à huit objets ; ensemble infini, main |
| T38 (b), cas sous HT0, et son statut | VALIDE | HT0 et `¬Avec(a, a)` donnent `¬E(a)` ; T24 (a) | mécanique |
| Retrait des mentions « à recontrôler » | VALIDE | seulement sur des pas jugés VALIDES, ou SOUS RÉSERVE puis corrigés (preuve de L13, D21 (b)). Celles qui restent au débat de M3 sont datées d'avant, et il le dit. Au registre, la légende « « À recontrôler » : le pas attend le vérificateur » n'a plus d'emploi | main |
| T45, onze conjonctions en cinq groupes | VALIDE | (a) 2, (b) 2, (c) 3, (d) 2, (e) 2, les alternatives « ou » et l'indice `i` n'étant pas dépliés | mécanique, sur le texte |

## 3. Clôture provisoire

| Cible | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| Statut de T44, registre, hypothèses, prémisses, lexique | VALIDE | cohérents, hors la mention du §2, qui manque d'ailleurs à T44, aux prémisses et au lexique | main |
| Chiffres du bilan et du débat | VALIDE | les huit nombres sont ceux de mes sorties ; les trois scripts, extraits des annexes et relancés, redonnent les mêmes sorties, code 0. L'index n'en cite aucun, il renvoie au bilan | mécanique ; l'attribution de chaque nombre à son script, main |
| Débat, « Aucun écart sur les quatorze corrections » | **INVALIDE** | un écart, de placement, sur la correction 10 | main |
| Index, « Renvoyé à plus tard », donnée mesurée | **INVALIDE** | « avec Réal_B et Suiv, `Dur_q(a, e)`, `q > B`, mènerait à un inévitable » : c'est la version sans la clause sur maintenant, celle que le contre-modèle du recontrôle réfute. Suite de la correction 8 non reportée | mécanique (mutant `clause_removed`) |
| [Lexique](../../../lexique.md), « Modules et questions », ligne M2 | **INVALIDE** | « recontrôle à faire » est périmé : l'[index de M2](../../m2/index.md) dit M2 recontrôlé et clos à titre provisoire le 2026-12-23 | main |

## 4. Corrections minimales, au mot près

1. « Un contingent existe ». Supprimer « ; entraînée par `¬G`, sur E1 » dans les [hypothèses](../hypotheses.md) (tableau des camps, et dernière section) et au [registre](../../../socle/registre.md). Au [débat](../debat.md), point 1 de « Corrections appliquées », ajouter : « Mention retirée au second recontrôle : `¬G` et E1 laissent le cas où tout ce qui existe est inévitable et dépend. »
2. Réal_B, dans les hypothèses. Remplacer « tout intervalle passé plus long que `B` » par : « tout intervalle passé plus long que `B`, maintenant pouvant en être la fin, compris, ». Au registre, après « dans tout intervalle passé plus long qu'une même durée B », ajouter : « , maintenant pouvant en être la fin ».
3. Index, donnée mesurée. Remplacer « `Dur_q(a, e)`, `q > B`, mènerait à un inévitable (T44) » par : « `Dur_q(a, e)`, `q > B`, l'instant de `e` à la durée `q` de `a` étant maintenant, mènerait à un inévitable (T44) ».
4. T35. Supprimer « Cet exemple ne porte pas sur T35, l'ensemble n'ayant aucun modèle ; il montre que « fini » est nécessaire à L13. Second exemple : » et écrire : « Second exemple, qui ne porte pas sur T35, l'ensemble n'ayant aucun modèle ; il montre que « fini » est nécessaire à L13 : ».
5. T44, « Fins ». Remplacer « Le temps de `r` y est, selon la route, » par : « Dans ces deux derniers témoins, le temps de `r` est, selon la route, ».
6. Lexique, ligne M2. Remplacer « décisions prises en provisoire, recontrôle à faire » par : « clos à titre provisoire (2026-12-23), à ratifier ».
7. Débat. Remplacer « Aucun écart sur les quatorze corrections. » par : « Un écart, relevé au second recontrôle : la phrase de la correction 10 était placée avant l'exemple qu'elle vise. »
8. Index, bilan, débat, et « Contrôle mécanique » des résultats. La phrase qui dit que ces corrections « n'ont pas été recontrôlées à leur tour » est à remplacer par un renvoi à la présente note.

## 5. Ce qui n'est pas contrôlé

- Les renvois, les statuts, les refus, les inscriptions au registre et au lexique, les corrections 5 à 7, 9 à 11, 13 et 14 : lus à la main.
- Les routes au-delà de deux objets, de deux situations et de trois instants, précédés ou non d'un passé sans borne où chaque chose est toujours présente ou jamais. Fin y est vraie d'office.
- Un ensemble infini d'énoncés d'absence en T38 (b), et le témoin infini T36 (e) : main.
- La donnée de durée, hors de deux grilles de six instants.
- Les corrections proposées ici : la 1, la 2 et la 3 suivent un contrôle mécanique ; les autres sont de rédaction.
