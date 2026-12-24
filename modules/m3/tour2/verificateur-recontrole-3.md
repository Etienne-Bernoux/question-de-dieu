---
title: "Question de Dieu : M3, troisième recontrôle, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, verification]
status: draft
updated: 2026-12-23
---

# M3, troisième recontrôle

Objet : la route miroir de g7 esquissée au [débat](../debat.md) (SD5, commit 4549690) ; la liste des épreuves perdues au Signalement des [décisions provisoires](../../../methode/decisions-provisoires.md) (commit a6ed14a) ; les dix corrections laissées au formalisateur. Mêmes verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec ce qui manque. « Mécanique » renvoie à la section « M3, troisième recontrôle (2026-12-23) » des [annexes](../../../annexes/verifications.md) ; « main » veut dire relu à la main seulement. Aucune note n'est corrigée ici.

Résultat :

- la route miroir est VALIDE ; il manque un paragraphe de refus à MC_p, défaut qu'elle partage avec g2, g7, g11 et n5 ;
- la liste des épreuves perdues est INVALIDE : Deb_i, qui ne sert que `¬G`, en perd une, et Préc passe du côté des deux camps ;
- deux des neuf corrections sont fausses, la 4 et la 8 ; la 3 est inexacte sur un mot ;
- la dixième est à appliquer.

## 1. La route miroir, nommée ici n12

**Énoncé.** Dans une même situation `s` : HT0, Préc, MC_p, Cnt_1 et H2 (H2_d ou H2_s) donnent `□¬G`. Mention obligatoire : H2 est entraînée par `¬G`.

**Preuve.** Par MC_p, une chose `x` est présente à un instant `t0`, et rien ne l'est avant. `x` a donc commencé au sens (1) ; par Cnt_1, `x` est contingente. Supposons `G` vraie dans `s`. H2 donne une suite finie de causes `x = z0, z1, …, zn`, `n ≥ 1`, où `zn` est nécessaire (`n = 1` sous H2_d). `z1` existe dans `s` : si `n = 1`, parce qu'il y est nécessaire (D2, D20) ; sinon, parce qu'il est l'effet de `z2` (FE). Par HT0, `z1` et `x` sont dans le temps ; par Préc, `z1` est présent avant `t0`, contre MC_p. Donc `¬G` dans `s`, et `□¬G` (T3d).

| Cible | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| Les cinq prémisses suffisent | VALIDE | ni E1, ni (b), ni les choix successifs, ni Pc : elles valent ensemble dans des modèles où Pc est fausse. L'esquisse ne dit pas d'où vient que la cause existe ; c'est de D2 et de FE | mécanique, deux et trois choses ; nombre quelconque, main |
| Clause 1, inscription avec refus | SOUS RÉSERVE | HT0, Préc, Cnt_1, H2 : oui. MC_p est inscrite, sans paragraphe de refus trouvé ; il manque de même pour MC_ci et MC_v. Le défaut touche g1, g2, g4, g7, g11, n3, n5, n6 et n8 autant que n12 : il ne départage pas les camps | main |
| Clause 2, route démontrée | VALIDE | ci-dessus | mécanique et main |
| Clause 3, un modèle les vérifie toutes | VALIDE | m2 avec τ1 | mécanique |
| Clause 4, aucune superflue | VALIDE | cinq témoins, ci-dessous | mécanique |

**Témoins.** `G` y est vraie, les quatre autres prémisses aussi, et Pc de même, sauf mention. La seconde situation a pour domaine `g` seul, `g` y gardant ses présences.

| Sans | Témoin |
|---|---|
| HT0 | un instant, `0` ; `x` contingente à `0` ; `g`, nécessaire, hors du temps, cause de `x` |
| Préc | instants `0` et `1/n`, `n ≥ 1` ; `x` contingente, à `0` seul ; `g`, nécessaire, à chaque `1/n`, cause de `x`. `g` n'a pas de premier instant, donc n'a pas commencé au sens (1) |
| MC_p | τ2 ; `g` nécessaire à tout instant, cause de `x`, contingente, à `0` |
| Cnt_1 | m1 avec τ1 |
| H2 | instants `0` et `1/n` ; `x` contingente à `0`, sans cause ; `g` nécessaire à chaque `1/n` |

Les témoins sans Préc et sans H2 demandent un temps qui n'est pas bien ordonné. Là où tout ensemble non vide d'instants a un premier terme, HT0 et Cnt_1 donnent déjà `□¬G` : un contrôle sur des temps finis ferait croire Préc, MC_p et H2 superflues.

**Place.** n12 est à n5 ce que g7 est à g2 : HT0 et Préc y remplacent Préc_f. Avec Pc, HT0 et Préc donnent Préc_f, et n12 suit de n5. g7 et n12 sont une paire de miroirs : Préc sert les deux camps. Aucune décision n'en dépend, la liste `L` de chacune étant antérieure aux hypothèses de M3.

**Vu au passage, hors commande.** HT0 et Nht donnent `□¬G` ; HT0, Cnt_1 et le bon ordre aussi (n7 ne nomme que Com_1) ; HT0, Préc, MC_p, Cnt_1, Pr_c et Pc se contredisent, comme MC_p, Préc_f, Pr_c et Cnt_1 en T45 (b). Mécanique au fini ; l'inscription revient au formalisateur.

## 2. Les épreuves perdues sous M3-1 bis (ii)

| Cible | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| `G` seul : Pc_m | VALIDE | elle garde une épreuve sans date : `Cause(a, b)`, `¬E(a)` | mécanique |
| `G` seul : Préc | **INVALIDE** | n12 : les deux camps. Elle n'a aucune autre épreuve | mécanique |
| Les deux : Préc_f, Préc_ε | VALIDE | elles gardent `Cause(a, b)`, `¬E(a)`, et un cycle observé | mécanique pour Préc_f ; Préc_ε, qui l'entraîne, main |
| Les deux : HT0 | VALIDE | sous la réserve déjà écrite : que `¬Avec(a, a)` s'enregistre | mécanique |
| `¬G` seul : « aucune trouvée » | **INVALIDE** | Deb_i. Une chose hors du temps n'a commencé en aucun sens (D25) : `E(a)` et `¬Avec(a, a)`, qui réfutent HT0, réfutent Deb_1 et Deb_2. Ses routes, n1, n2 et n11, vont toutes vers `¬G`. Même réserve que pour HT0 | mécanique |
| SD5 : « Deb_i, […] ne se réfutent que par un inévitable, un être nécessaire, une absence de toute cause ou des présences sans borne » | **INVALIDE** | même contre-exemple. Rien trouvé contre la phrase pour Cnt_i, Nht, Us, Perm, Iso, Cst et H2 | mécanique dans la classe datée ; U0, Pr, Pr_i, Cont, Sv, main |
| Épreuves jointes | SOUS RÉSERVE | manque Cont, vers `¬G`, jointe à Ct ou à Deb_c,i, vers `G` : `E(a)` et `¬Avec(a, a)` donnent alors un inévitable. Même réserve d'enregistrement | mécanique |
| Données perdues, du côté de `G` | SOUS RÉSERVE | la même observation manque : un inévitable, avec Ct ou avec Deb_c,i | mécanique |
| Données perdues, du côté de `¬G` | VALIDE | « un contingent existe », par Cnt_2 ou par Perm ; aucune autre des quinze hypothèses essayées ne le donne | mécanique |

**Liste corrigée.** `G` seul : Pc_m. `¬G` seul : Deb_i, sous réserve. Les deux : Préc, Préc_f, Préc_ε ; HT0, sous réserve.

**Ce que la liste ne dit pas.** Une épreuve de chaque côté n'est pas une égalité : celle de Deb_i dépend d'un point ouvert, celle de Pc_m non ; mais Pc_m en garde une autre sous (ii), Deb_i aucune.

**Camp de chaque hypothèse de M3, routes de T44 et n12.** Le tableau des camps concorde avec T44, ligne à ligne (28 lignes, mécanique) ; seul n12 le change.

| Camp | Hypothèses, et routes |
|---|---|
| `G` seul | Deb_c,i (g3, g5, g12) ; « MC_d ou MC_v » (g1) ; Ct (g4, g10, g13) ; Réal (g6, g10) ; Réal_B (g9, g10) ; Épu, Rep (g10) ; Suiv (g6, g8, g9) ; Us_c, Fin (g8, g10) ; une chose présente maintenant (g6, g8, g9, g10) ; Pc_m, par Pc ; (b_fin), (b_ens), à la place de (b) |
| `¬G` seul | Deb_i (n1, n2, n11) ; Cnt_i (n2, n3, n5, n6, et n12 pour `i = 1`) ; Nht (n4) ; H2 (n3, n4, n5, n12) ; Us, Perm (n9) ; Iso (n8) ; Cst (n10) ; un contingent existe (n3, n4) |
| Les deux | Com_i (g3, g4, g13 ; n1, n3, n6, n7, n8) ; MC_p (g2, g7, g11 ; n5, n12) ; MC_ci (g4 ; n3, n6, n8) ; PI_d (g6, g8, g9, g10 ; n9, n10) ; Préc (g7 ; n12) ; Préc_f (g2, g11, g12 ; n3, n4, n5, n8) ; Préc_ε (g1 ; n3, n4, n5, n8) ; HT0 (g7 ; n6, n7, n9, n12) |
| Aucun | HTr |

## 3. Les dix corrections laissées au formalisateur

| N° | Verdict | Pas, ou ce qui manque | Contrôle |
|---|---|---|---|
| 1, liste `L` | SOUS RÉSERVE | « chacun avec son refus » n'est pas rempli par MC_p, MC_ci ni MC_v : appliquée seule, la correction ôte leur camp aux routes du §1, ligne « Clause 1 » | main |
| 2, camp relatif à `L` | VALIDE | incomplète : une route démontrée plus tard change aussi un camp, `L` restant la même ; n12 en est un cas | main |
| 3, provenance du sens unique | **INVALIDE** | pas fautif : « ce qui donnerait HT0 ». HT0 porte sur toute situation ; la lecture ne la donne que là où il y a un temps, comme l'écrit la ligne M3-2 | main |
| 4, D23 | **INVALIDE** | range Préc avec Pc_m, vers `G` ; omet Deb_i | mécanique |
| 5, ligne 14 | VALIDE | | main |
| 6, ligne 23 | VALIDE | ajouter n12 à HT0 | mécanique |
| 7, bilan | VALIDE | | main |
| 8, index, M3-1 bis | **INVALIDE** | « surtout pour des prémisses de routes vers `G` » ne tient plus | mécanique |
| 9, index, M3-12 | VALIDE | | main |
| 10, suspendue | à appliquer | la route est confirmée, témoins compris ; texte au §4 | mécanique et main |

## 4. Corrections minimales, au mot près

**Sur les neuf.**

1. Correction 1. L'appliquer avec un refus pour chaque énoncé de MC employé par une route. Pour MC_p : « **Si tu nies MC_p** d'une situation, tu poses que rien n'y est dans le temps, ou que toute présence y est précédée d'une autre. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : aucune présence n'y est la première. » Ceux de MC_ci et de MC_v restent à écrire.
2. Correction 2. Ajouter à la fin : « Une route démontrée plus tard le peut aussi, `L` restant la même. »
3. Correction 3. Remplacer « ce qui donnerait HT0 » par « ce qui donnerait HT0 dans toute situation qui a un temps ».
4. Correction 4. Remplacer « Pc_m et Préc, dont les routes inscrites vont vers `G`, et Préc_f, Préc_ε et HT0, qui servent les deux camps, perdent une épreuve ; » par « Pc_m, vers `G`, Deb_i, vers `¬G`, et Préc, Préc_f, Préc_ε et HT0, qui servent les deux camps, perdent une épreuve, celles de Deb_i et de HT0 sous réserve que `¬Avec(a, a)` s'enregistre ; ».
5. Correction 6. Remplacer « (g7 ; n6, n7, n9) » par « (g7 ; n6, n7, n9, n12) ».
6. Correction 8. Remplacer « des épreuves perdues, surtout pour des prémisses de routes vers `G`, et des données perdues des deux côtés » par « des épreuves et des données perdues des deux côtés ».

**La dixième.**

7. [Résultats](../resultats.md), T44. Ajouter la ligne « | n12 | HT0, Préc, MC_p, Cnt_1, H2 | H2 entraînée par `¬G` | contrôlée, mécanique ; nombre quelconque de choses, à la main | », la preuve et les cinq témoins du §1. Dans « Miroirs », ajouter « g7 et n12 » aux paires et retirer g7 de « Sans miroir trouvé ».
8. T45 (c). Ajouter « ; HT0, Préc, MC_p, Cnt_1, H2, `G` ». Remplacer « onze conjonctions » par « douze conjonctions » dans l'[index](../index.md) et le [bilan](../bilan.md).
9. [Hypothèses](../hypotheses.md), tableau des camps. Préc, colonne `¬G` : « n12 : HT0, MC_p, Cnt_1, H2 ». HT0 : ajouter « ; n12 : Préc, MC_p, Cnt_1, H2 ». MC_p : « ; n12 : HT0, Préc, Cnt_1, H2 ». Cnt_i : « ; n12, `i = 1` : HT0, Préc, MC_p, H2 ». H2 : « n3, n4, n5, n12 ». Sous HT0, remplacer « avec les prémisses de n6 ou de n7 » par « avec celles de n6, n7, n9 ou n12 ». « n1 à n11 » devient « n1 à n12 », deux fois.
10. [Registre](../../../socle/registre.md) et [prémisses](../premisses.md), ligne 19. Remplacer « Préc seule : aucune route trouvée ; Préc_f, Préc_ε : l'un ou l'autre camp, selon ce qu'on y joint » par « seule, aucune ne tranche `G` ; chacune sert l'un ou l'autre camp, selon ce qu'on y joint ». Registre, HT0 : « vers G, g7 » devient « ; de même par n7, n9 et n12 ; vers G, g7 ». Registre, Cnt_i : « n3, n5 ou n6 » devient « n3, n5, n6 ou n12 ». Registre, T44 : « n1 à n11 » devient « n1 à n12 ». Prémisses, « T44 (n3 à n5) » devient « T44 (n3 à n5, n12) ».
11. Index et bilan. « onze vers `¬G` » devient « douze vers `¬G` ». Bilan : mettre g7 et n12 au tableau des miroirs, et ôter g7 de « Sans miroir trouvé ».

**Hors liste : [décisions provisoires](../../../methode/decisions-provisoires.md).**

12. Signalement, point 2. Remplacer les trois premiers tirets par :
    - « Épreuve perdue, du côté de `G` seul : Pc_m, par `Cause(a, b)` et `Avant(a, b)` ; elle garde `Cause(a, b)` et `¬E(a)`. »
    - « Épreuve perdue, du côté de `¬G` seul : Deb_i, par `E(a)` et `¬Avec(a, a)`, si cette absence s'enregistre, ce qui reste ouvert ; elle n'en garde aucune. »
    - « Épreuves perdues, des deux côtés : Préc (g7 ; n12), Préc_f et Préc_ε, par `Cause(a, b)` et `Avant(b, a)` ; HT0, et Pc jointe à HT0, à la même réserve que Deb_i. S'y ajoutent deux épreuves jointes : Nec, vers `G`, avec Cnt_2 ou Perm, vers `¬G` ; Cont, vers `¬G`, avec Ct ou Deb_c,i, vers `G`, à la même réserve. »
13. Même point, données perdues du côté de `G`. Ajouter : « ; un inévitable, que `E(a)` et `¬Avec(a, a)` donneraient avec Ct ou avec Deb_c,i, à la même réserve ».
14. M3-1, « g7 vers `G`, n1, n2, n6, n7 et n9 vers `¬G` » : ajouter n12. M3-2, « n6, n7, n9 et g7 à récrire » : ajouter n12. M3-3, « n5, n7 et celles de » devient « n5, n7, n12 et celles de ». Question sur D8 : « quatre routes, n6, n7 et n9 vers `¬G`, g7 vers `G` » devient « cinq routes, n6, n7, n9 et n12 vers `¬G`, g7 vers `G` ».
15. Débat : porter en correction datée que la phrase de SD5 sur `¬G` seul tombe pour Deb_i, et que la route miroir est confirmée.

Les fiches de population qui citent « n1 à n11 » (naturaliste, nécessitariste, théiste) n'ont pas pris position sur n12 : c'est à chacune de le faire.

## 5. Ce qui n'est pas contrôlé

- **Clause 1**, renvois, statuts, provenances, corrections 1, 2, 3, 5, 7 et 9 : lus à la main.
- **n12** au-delà de trois choses, et sur des temps qui ne sont pas une suite de un à trois blocs (un instant ; une suite `1/n` ; un passé sans borne) : main, par la preuve du §1.
- **Épreuves** : cherchées avec deux noms, `a` et `b`, sans `Dur_q`, sans maintenant et sans propriété, les hypothèses étant lues dans `r`. « Aucune trouvée » vaut dans ces bornes ; ailleurs, main. Ce n'est pas une démonstration qu'il n'y en a pas.
- Préc_ε, Fin, HTr sur les observations, U0, Pr, Pr_i, Cont et Sv prises seules, (b_fin), les choix successifs, n11 : main.
- Que `¬Avec(a, a)` puisse s'enregistrer : point ouvert du bilan, non tranché ici.
- Les corrections proposées ici n'ont pas été recontrôlées une fois appliquées.
