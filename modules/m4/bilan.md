---
title: "Question de Dieu : M4, bilan, décisions et reports"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, bilan, decisions]
status: draft
updated: 2026-12-23
---

# M4, bilan, décisions et reports

## État

Deux tours faits, verdicts définitifs rendus, corrections D-1 à D-31 appliquées par le formalisateur (2026-12-23). **Le recontrôle du vérificateur vient ensuite : le module n'est pas clos.** Aucune définition, aucune hypothèse, aucun axiome n'est admis par l'utilisateur.

## Validité

- Contrôlé par le vérificateur, au second tour, sur le texte d'avant les corrections : [contrôle](tour2/verificateur.md), [débat](debat.md). Les limites étaient alors dans les définitions.
- Contrôle borné du formalisateur après correction, et ce qui n'est qu'à la main : [résultats](resultats.md), « Contrôle mécanique ». Il ne vaut pas recontrôle.
- Liste du recontrôle : [débat](debat.md#corrections-d-1-à-d-31-appliquées-2026-12-23).

## Ce que le module établit

Si D28 à D37 sont admises. « Clause » : SOUS la clause M4-2 (a). Les énoncés exacts et les statuts complets sont aux [résultats](resultats.md).

| Énoncé, en bref | Résultat | Sous quelles hypothèses |
|---|---|---|
| Le nombre des êtres nécessaires ne dépend pas de la situation | L14 | aucune |
| Les mots nouveaux n'ajoutent aucun énoncé ancien, donc ni `G` ni `¬G` | L15 | clause |
| H3_L et non-H3_L, toutes deux vraies si `¬G` | T46 | aucune |
| Les lectures C, K, F, KV, KC sont séparées | T47 | aucune ; « qui choisit est cause variable » : Lim_C1, Lim_C2 |
| `G`, L7 et H2 ne donnent ni « au plus un » ni « plusieurs » | T48 | aucune |
| Au plus un être nécessaire | T49 | Conn ; H2_u, Uc, un contingent ; Idn, Mn ; Mo, PdT ; Reg, TP ; Reg, PdT ; Reg_i, PdT |
| Plusieurs êtres nécessaires | T50 | Sép avec L7 (clause), ou avec `G` et H2_s |
| Un contingent causé par un être nécessaire en fait une cause variable | T51 | `G`, H2_d, un contingent |
| Sans mot nouveau, ni GP_L ni GI_L | T52 (a), (b) | clause |
| Un être nécessaire est personnel, au sens `L` | T53 | à chaque route, une prémisse qui contient le mot : table D des [hypothèses](hypotheses.md) |
| Aucun être nécessaire ne l'est | T54 | `G`, et Kdep, Cdep, Fdep, Pt avec Nht, Has, ou Cnst, Nec, Préc_f avec les limites |
| `□¬G` par la personne | T55 | H3_L et l'une de ces prémisses |
| Le choix exercé partout exclut une situation sans contingent | T56 | `G`, H3_C exercée partout, Pn_i, Lim_C1, Lim_C2 |
| Le monde-chose est nécessaire | T57 (d) | Mo, Ptc dans `r`, Pr_c, Pc partout, Pn_i ; clause |
| `□¬G` par le monde-chose | T57 (e) | Mo, et l'un des cinq groupes nommés |
| Perm ne suit de rien de tout cela, sa négation non plus | T58 | aucune ; modèles à mots nouveaux, clause |

Aucune route n'a ses prémisses établies.

## Ce que le module n'établit pas

- Ni `G`, ni `¬G` ; ni Uniq, ni Plur ; ni H3, ni sa contraire, en aucune lecture ; ni aucune hypothèse examinée.
- Que « personnel » ait l'un des sens de D32.
- Qu'il n'y ait pas d'autre route : « aucune trouvée » dit seulement que le débat n'en a pas donné.
- Qu'un être nécessaire personnel, ou non personnel, soit un fondement.

## Routes par camp

Tables A à D des [hypothèses](hypotheses.md) : A au commit a737f43, B au commit 693514f, C les mentions, D les autres cibles. En bref, sans que le nombre mesure rien :

- **Des deux côtés** : Cnst_i ; Mo, Ptc, PdT ; Lim_C1 et Lim_F1, selon ce qu'on leur joint.
- **`G` seulement, à ce jour** : Prov ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; `¬`Cnst_i, `¬`Perm ; l'existence de `k` ; Lim_K1, Lim_P2.
- **`¬G` seulement, à ce jour** : Cnst, Conn, Sép, Perm, TP, Mct, Lim_C2 ; Has, Pt, Kdep, Cdep, Fdep et H3_L, prises ensemble selon les lignes.
- **Des deux côtés aussi** : nier un énoncé que `¬G` rend vrai à vide, c'est affirmer `G`.
- **Déséquilibres qui restent**, relevés au [débat](debat.md) : une prémisse vers GP peut ne valoir que dans `r`, une prémisse vers GI doit valoir partout ; vers « non personnel », des prémisses sans mot nouveau suffisent une fois les limites admises, vers « personnel » jamais ; plus de routes vers `¬G` que vers `G` reposent sur une prémisse que leur conclusion rend vraie.

## Décisions provisoires

Prises le 2026-12-23 en l'absence de l'utilisateur, **à ratifier**. Motifs, règle suivie et ce que changerait une autre option : [décisions provisoires](../../methode/decisions-provisoires.md), section M4.

| N° | Objet | Option retenue à titre provisoire |
|---|---|---|
| M4-1 | lecture de « personnel » (D32) | (a′) lectures séparées C, K, F, KV, KC, aucune élue ; « cause variable » hors des lectures |
| M4-2 | mots nouveaux dans les bases et les observations | (a), lecture de travail : ni dans les unes ni dans les autres ; portée au statut, non écrite à D18 ni au §1 |
| M4-3 | portée | (a) au moins une fois |
| M4-4 | ce que H3 affirme (D33) | (a) tout être nécessaire l'est |
| M4-5 | « unique » (D34) | (c) formes séparées et nommées ; le mot nu, hors de toute inférence |
| M4-6 | tout, partie, monde-chose | (a) la définition ne pose et n'exclut aucune cause ; une chose seule est un monde-chose, à vide |
| M4-7 | « conduit à » | (c) « route démontrée vers », avec mentions |
| M4-8 | dessein (D31) | (a″) quelqu'un qui vise et qui est cause : hypothèse à part |
| M4-9 | statut des hypothèses de M4 | (a) aucune n'est admise |
| M4-10 | limites de D29 à D31 et D35 | (b) sorties des définitions, inscrites comme hypothèses |
| M4-11 | « providence », « hasard » | (a) pour les seuls contingents |
| M4-12 | « on peut les regrouper en un seul être appelé Dieu » | non tranchée : Reg et Reg_i inscrites, suite écrite sous (a), (b), (c) |
| M4-13 | classer une option de définition | (a) oui, tant qu'elle est à décider |

## Ce qui revient à l'utilisateur seul

1. Le sens de « personnel » : une lecture, plusieurs, ou une autre ; et sa portée.
2. « Choisir » et « viser » contiennent-ils, pour lui, « produire » ? Si oui, Lim_C1 et Lim_F1 reviennent aux définitions, et leurs routes perdent une hypothèse.
3. La clause M4-2 (a) s'écrit-elle à D18 et au §1, textes admis ? Sinon, la suite sous (b) est en tête des [résultats](resultats.md).
4. Que veut dire « regrouper » dans « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu » ([journal](../../methode/journal.md), l. 53) : un tout de nécessaires (Reg), un tout d'inévitables (Reg_i), une façon de parler, ou autre chose ? Tient-il encore cette phrase ?
5. Son propre acte d'examiner est-il un cas de `Connaît` ? S'il l'est, Sav est pour lui un constat, non une hypothèse, et la clause M4-2 (a) est à revoir.
6. L'admission de D28 à D37, et de toute hypothèse qu'il voudrait porter en axiome.

## Points ouverts

- Un sens de « personnel » dont M0 à M3 donneraient une part.
- Une route vers « au plus un » dont aucune prémisse ne porte déjà sur le lien, la nature ou le tout.
- Miroirs non trouvés : T49 (b) à (d), (f), (g) ; T49 (h) et T51 (c) ; T57 (f), (g).
- Une route où H3_K servirait un camp au commit a737f43.

## Reste à contrôler

- **R1 à R12** du [débat](debat.md), chacun marqué au statut des résultats qu'il touche : T54 (g), (h), T55 (f), (g) (R1) ; T55 (i) (R2) ; T52 (c) (R3) ; (b_ens) avec Or_Q (R4) ; L16 (c) et les équivalences (R5) ; T53, T54, « fondement » (R6) ; les mentions (R7) ; T57 (g) (R8) ; le rôle de chaque limite et la suite sous M4-2 (b) (R9) ; D32 devant l'observation (R10) ; Ag et Pn_i, T57 (e), positions (R11) ; les textes (R12).
- **T51 (f)**, écrite autrement que dans la table du débat.
- Les choix successifs et les modèles infinis ne sont contrôlés qu'à la main.

## Transmis à la suite

Provisoire : [index](index.md), « Renvoyé à plus tard ».

## Reports

À faire à la clôture, rien n'est fait : registre (D28 à D37, hypothèses et limites, L14 à L16, T46 à T59 ; et, de M3, n13, n14, T45 (f)), lexique, sommaire, journal, vérifications. Fiches des membres : n12 et « aucun coût propre » restent à relire chez le théiste, le nécessitariste, le naturaliste et le sceptique ; seule la l. 83 du nécessitariste a été corrigée (D-29).
