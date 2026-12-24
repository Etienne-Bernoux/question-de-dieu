---
title: "Question de Dieu : M6, second tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, verification]
status: draft
updated: 2026-12-24
---

# M6, second tour : verdicts du vérificateur formel

Objet : les énoncés E-1 à E-20 du [débat](../debat.md), les vingt routes ajoutées, `Erre` corrigée, la table A, et les verdicts rendus contre moi. Aucune réplique du second tour n'a été lue. Je juge si une conclusion suit, jamais si une prémisse est vraie.

Verdicts : VALIDE ; NON VALIDE, avec un contre-modèle ; NON TRANCHÉ. « Mécanique » : aucun contre-modèle dans les classes finies du premier tour (2 choses et 2 situations, 3 et 2, 2 et 3, 3 et 3, une chose de plus hors de tout domaine). « Main » : preuve écrite ici, sans script. Script, commandes et codes : [annexes](../../../annexes/verifications.md), section « M6, réplique (2026-12-24) ».

Notation des [résultats](../resultats.md). Modèle 1, `{a}` ; modèle 2, `{a} / ∅` ; 𝔑, `{g, c} / {g}`, `g → c`. « Le lot » : Pr_c dans `r`, Pc partout, Pn_i. « H2 » : l'une de H2_s, H2_d, H2_u.

## Synthèse

- **Les vingt routes ajoutées sont valides**, sans prémisse superflue, avec un modèle commun. Une réserve : T75 (b″) tombe si K_a se lit « ici » et non « dans aucune situation ».
- **NON VALIDES** : T83 (d), première moitié ; D49 corrigée par Né-3 seul ; T75 (b″) avec K_a lue sur place ; T80 (h) avec Sds_c au lieu de Sds.
- **`Erre`** : des quatre définitions proposées ou en place, une seule passe les quatre épreuves, celle du théiste. Aucune ne change une route, d'aucun camp.
- **Comptes** : 24 lignes vers `G`, 18 vers `¬G`. Prémisse rendue vraie par la conclusion : 9 et 16. Prémisse d'existence : 24 et 11. Selon le découpage : 22 à 24 routes et 6 à 9 vides vers `G` ; 16 à 18 routes et 14 à 16 vides vers `¬G`.
- **Le procédé de Th-1 vaut dans les deux sens.** Il porte la colonne « vide » à toutes les routes, des deux côtés. Elle ne mesure donc aucun camp ; la colonne « existence » vers `¬G` non plus.
- **Table A** : 25 énoncés vers `G`, 30 vers `¬G`, au lieu de 17 et 16.
- **Je concède** V-3, T83 (d), la preuve de T83 (a), et la moitié de T81 (d). **Je maintiens** T82 (b), « 1 à 3 », et L19 (b) et (c), T72 (d), T75 (d), T81 (a) et (b).

## 1. E-1 à E-20

| Énoncé | Ce que j'encode, et la source | Verdict | Réserve, ou ce que le contrôle ajoute |
|---|---|---|---|
| E-1 | les trois traitements de l'infini mêlé (Th-2, Mo-1, Na-1, Né-4, Sc-6), la lettre, et une variante | VALIDE pour toutes les routes, sous chaque traitement | [Partie 2](#2-erre-et-linfini) |
| E-2 | `Γ`, `P` ⊢ `X` donne `Γ`, « si non-`X`, `P` » ⊢ `X` (Th-1) | VALIDE | Les 42 lignes, une prémisse à la fois puis toutes ensemble ; mêmes modèles, mêmes témoins. [Partie 3](#3-à-la-main) |
| E-3 | T74 (e), T75 (g), T79 (a′), (b″), (f) ; T80 (b′) | VALIDE | `G` rend vraie Pd_F, K_F, Gar_F, Sds_F, Tri_0 ; `¬G` rend vraies Dv_n et Sh_0 ensemble |
| E-4 | T79 (a″) ; Gar et Gar_n donnent Gar_N, non l'inverse | VALIDE | 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)` : Gar et Gar_N vraies, Gar_n fausse |
| E-5 | les deux modèles de Na-2, avec `Assure` | VALIDE | Modèle 2, `Fiable(a)`, `Garantit(a, a)` ; 𝔑, `Fiable(c)`, `Garantit(g, c)` ; `Assure` vide dans les deux |
| E-6 | les équivalences de Na-4, sous Exf ou Exe ; T79 (c), (f) | VALIDE | Valent aussi pour T80 (b′), (j), et pour T79 (d) et (h) lues vers leur conclusion propre |
| E-7 | la route de Na-5, point 4 ; les quatre formes faibles de Na-6 | VALIDE | Chacune des deux prémisses de Na-5 est rendue vraie par « aucun inévitable », non par `¬G`. Les formes faibles sont strictement plus faibles |
| E-8 | T80 (f), (g), (h) ; Fidep et Fsc ⇔ Pr dans `r` | VALIDE | Uf et Fidep donnent Pr, non l'inverse. T80 (h) tombe avec Sds_c : modèle 1, `Fiable(a)` |
| E-9 | T79 (h) ; Exf avec Min′_P, avec Min′_I ; les deux lignes de Né-2 | VALIDE | T79 (h) conclut plus que `G` : un être nécessaire non Pers_K |
| E-10 | T80 (b″) ; Exf, Sds, Dn, non-H3_F sans modèle ; T79 (b) vers GP_F ; D49 | VALIDE, sauf D49 | D49 par Né-3 seul : NON VALIDE, plus bas. V-4 et Né-3 ensemble : VALIDE, tout est couvert, sans recouvrement |
| E-11, (a″) | K_e, Pr_c dans `r` ; K_c | VALIDE | même si `K` varie d'une situation à l'autre |
| E-11, (b″) | NecK, K_a, H2_s, « un contingent existe » | VALIDE si K_a dit « dans aucune situation » ; NON VALIDE sinon | Contre-modèle plus bas. K_s répare aussi |
| E-12 | Lim_J, non-H3_K, non-H3_C, non-H3_F : NF ⇔ `¬G` | VALIDE | Chacune des quatre est nécessaire |
| E-13 | T79 (g) ; Tri_0 et Ver_F | VALIDE | Équivalentes si tout ce qui raisonne est fiable ou erre. Sinon Ver_F entraîne Tri_0, non l'inverse |
| E-14 | T79 (i), T80 (i) ; T75 (h) ; T80 (j) | VALIDE | |
| E-15 | les deux critères de Mo-12 | tranché | Critère de M5 : le mot ne travaille pas en T74 (a), T74 (b), T79 (e), et travaille dans toutes les autres lignes, T75 (a′), T80 (e) et (f) comprises. Autre critère, un mot neuf partout : toutes les routes tiennent, il ne sépare rien |
| E-16 | situation unique et vide | VALIDE | Les 24 lignes vers `G` y ont une prémisse fausse, formes en « _F » comprises |
| E-17 | T83 (d), par le compte des jugements justes et faux | NON VALIDE pour le texte ; VALIDE corrigé | [Partie 3](#3-à-la-main) |
| E-18 | aucun modèle où `G` varie d'une situation à l'autre (T7) | VALIDE | |
| E-19 | un modèle pour chacune des trois positions | VALIDE | Les conjonctions que chacun nie n'ont pas de modèle, et en ont un dès qu'on en ôte un membre |
| E-20 | Exf, Gar, « aucun contingent ne garantit » | VALIDE | Donnent un inévitable, non `G`. Avec Pn_i, Pc partout et (b_L4), elles donnent `G` |

**Contre-modèles.**

- **E-10, D49 selon Né-3 seul** : 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)`, `Vise(c, c, c)`. `c` est contingent et Pers_F ; il ferme le cas 2, où aucun garant ne doit être Pers_F, sans ouvrir le cas 1, qui demande un garant nécessaire. Aucun des quatre cas ne vaut.
- **E-11, K_a lue sur place** : 𝔑, `K(g)` dans `s2` seulement. NecK s'y lit « de sorte `K` dans une situation » ; là où `g` est de sorte `K`, il ne cause rien ; dans `r`, il cause `c`. NecK, H2_s et « un contingent existe » sont vraies, `G` aussi.
- **E-20** : `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Fiable(a)`, `Garantit(a, a)`.
- **E-7**, l'une sans l'autre : le même modèle, `Fiable(a)`, avec ou sans `Garantit(a, a)`. Formes faibles : `{a, b} / ∅`, `b → a`, `Fiable(a)`, `Fiable(b)`, `Vise(b, a, a)`, où la forme faible de Sh est vraie et Sh fausse.

**Non encodés, ou en partie.** Dans E-1 et E-17, `Juge` n'est vu que par le nombre de jugements justes et faux. Restent à la main : Rj, Mth, T82, et l'infini.

## 2. `Erre` et l'infini

Quatre épreuves. **P1** : qui juge juste une infinité de fois, et jamais faux, est fiable. **P2** : qui erre a au moins autant de jugements faux que de justes. **P3** : tout ce qui raisonne est fiable ou erre. **P4** : qui juge faux une infinité de fois, et jamais juste, erre.

| Définition | justes ∞, faux 0 | ∞, 1 | ∞, ∞ | 1, ∞ | 0, ∞ | Épreuves manquées |
|---|---|---|---|---|---|---|
| le texte, et V-3 | erre | erre | erre | erre | erre | P1, P2 |
| théiste | fiable | fiable | erre | erre | erre | **aucune** |
| moraliste | fiable | erre | erre | erre | erre | P2 |
| naturaliste, nécessitariste, sceptique | fiable | ni l'un ni l'autre | ni l'un ni l'autre | ni l'un ni l'autre | ni l'un ni l'autre | P3, P4 |
| théiste, sauf (∞, ∞) non classé | fiable | fiable | ni l'un ni l'autre | erre | erre | P3 |

Les cas finis sont les mêmes dans les cinq lignes.

- **Toutes les propositions des membres lèvent le défaut** : qui ne se trompe jamais n'erre plus. V-3 ne le levait pas.
- **La variante retenable est celle du théiste.** À la main : les énoncés se rangent en une liste, donc deux infinités de jugements ont la même taille. « Tous justes sauf un nombre fini » dit alors, comme « plus de la moitié » au fini, que les justes sont strictement plus nombreux que les faux. C'est une seule règle pour les deux cas. Il reste une convention : une infinité de justes et une infinité de faux comptent comme errer, alors que leur fréquence dépend de l'ordre où on les range. La phrase doit le dire. Le seuil lui-même reste la décision M6-6.
- **Exe, Vrc, NF**, sur le modèle 1 avec `Connaît(a, a)` : qui est fiable rend Vrc et NF vraies et Exe fausse ; qui erre fait l'inverse ; qui n'est ni l'un ni l'autre les rend **toutes les trois fausses**. L'être infaillible passe donc de « erre » à « fiable », et T80 (d) ne conclut plus de lui `¬G`.
- **Les routes** : les vingt d'origine, les vingt ajoutées, les camps et la table A restent valides, qu'il y ait deux classes ou trois. Mécanique.
- **Ce que trois classes font perdre** : `¬`Exe ne dit plus « tout ce qui juge est fiable » ; `¬`Vrc, `¬`Ord, `¬`Tri, `¬`NF ne donnent plus « une chose erre » ; Tri_0 ne donne plus Ver_F ; Exr et `¬`Exf ne donnent plus Exe. Cinq refus des hypothèses, Exe, NF, Vrc, Ord et Tri, seraient à récrire. Sous deux classes, aucun.
- **Aveu.** Mon second encodage du premier tour lisait déjà « tout ce qui raisonne est fiable » comme « rien n'erre ». Les deux s'y valaient. Le contrôle à trois classes l'a montré ; c'est corrigé.

## 3. À la main

| Énoncé | Verdict | Preuve, ou contre-modèle |
|---|---|---|
| Th-1, vers `G` : toute route se récrit avec une prémisse que `G` rend vraie | VALIDE, comme schéma | Soit `Γ`, `P` ⊢ `X`. Supposons `Γ`, « si non-`X`, `P` », et non-`X`. Alors `P`, donc `X` : contradiction. Et `X` rend vraie « si non-`X`, `P` » |
| le même, vers `¬G` | VALIDE | La preuve ne dit rien de `X` |
| le même garde le modèle commun, et la nécessité de chaque prémisse | VALIDE | Dans un modèle commun, `X` est vraie. Dans un témoin, `X` est fausse : la forme récrite y a la valeur de `P` |
| « la route récrite vaut l'ancienne » | NON VALIDE | La prémisse récrite est plus faible, non équivalente : modèle 1, `Fiable(a)`, où Gar_F est vraie et Gar fausse |
| le compte des existences suit le même procédé | VALIDE vers `¬G` | Récrites, les 18 lignes vers `¬G` n'ont plus aucune prémisse fausse dans le vide. En y joignant « une chose existe », elles en ont toutes une. Vers `G`, il y en a toujours une, puisque `G` y est fausse |
| T83 (d), « « Aucun jugement n'est juste », s'il est jugé, est faux » | NON VALIDE | Une seule chose juge, et ne juge que cela. S'il est vrai, ce jugement est juste, donc il est faux. S'il est faux, un jugement est juste, et c'est le seul, donc il est vrai. Aucune valeur |
| « s'il est jugé et s'il a une valeur, il est faux, et un autre jugement est juste » | VALIDE | Vrai, il se contredit. Faux, un jugement est juste, qui n'est pas lui |
| « s'il est jugé, ce jugement n'est pas juste » | VALIDE | Il est faux, ou sans valeur |
| T83 (d), « la plupart » | VALIDE | À côté de deux jugements faux, il est vrai et juste. Il n'a pas toujours une valeur : seul, il n'en a pas |
| « aucun jugement n'est juste », pris des seuls énoncés du langage objet | a une valeur | Modèle 1, `a` ne jugeant que `¬∃y (y = y)` : vrai. C'est D47 qui exclut le paradoxe |
| T83 (a), l'énoncé | VALIDE, sous la clause M6-2 (a) | Par L19 (a) : soit un modèle des prémisses d'un résultat de M0 à M5. Que `Juge` y soit vide : les prémisses y restent vraies, Exr et Exf y sont fausses. Aucune ne les suppose donc, même en silence. Les prémisses doivent avoir un modèle et aucun mot de M6 |
| T83 (a), la preuve écrite | NON VALIDE | L'absence d'un mot ne montre pas l'absence d'une conséquence. Le sceptique et le théiste ont raison |
| T81 (d), « plus probable si `G` que si `¬G` » | non formulé | Par T7, `G` a la même valeur dans toutes les situations d'un modèle : aucune mesure sur les situations ne compare les deux |
| T81 (d), « si `¬G`, peu probable » seul | non démontré | Une mesure sur les situations lui donne un sens. Aucune prémisse n'en fixe une |
| T82 (b) | VALIDE, si une chaîne de démonstrations se lit comme une seule | D50 ne le dit pas : V-10 l'ajoute |
| les routes, dans les modèles infinis | VALIDE | Chaque route a une preuve de quelques pas qui n'emploie pas la finitude. T84 emploie les choix successifs |
| le retrait de (b_L4) | VALIDE, la route tombe | `{g, c1, c2, …}` en une situation, `c(n+1) → cn`, `g` hors du temps, `cn` à l'instant `−n`. Un cycle fini en tient lieu dans le script |

## 4. Les routes et les comptes

(i) : prémisse que la conclusion rend vraie. (ii) : prémisse fausse dès que rien n'existe nulle part. Les lignes d'origine sont au [premier tour](../tour1/verificateur.md).

| Vers `G`, ajoutées | Prémisses | (i) | (ii) |
|---|---|---|---|
| T74 (e) | Pd_F, Po_n | Pd_F | Pd_F |
| T75 (a″) | K_e et Pr_c dans `r`, K_c | aucune | K_e |
| T75 (g) | K_F, K_i, K_c | K_F | K_F |
| T75 (h) | Exv, En_V, K_i, K_c | aucune | Exv |
| T79 (a′) | Exf, Gar_F, Gar_n | Gar_F | Exf |
| T79 (a″) | Exf, Gar_N | aucune | Exf |
| T79 (b′), vers GP_F | Exfc, Sds_c, Dn | aucune | Exfc |
| T79 (b″) | Exf, Sds_F, Dn | Sds_F | Exf |
| T79 (f) | Exe, Tri_0 | Tri_0 | Exe |
| T79 (g) | Exec, Tri, Dn_r | aucune | Exec |
| T79 (h), vers GI | Exf, Min_I | Min_I | Exf |
| T79 (i) | Exf, V_R, Fnd, O_F | aucune | Exf |

| Vers `¬G`, ajoutées | Prémisses | (i) | (ii) |
|---|---|---|---|
| T75 (b″) | NecK, K_a, H2_s, un contingent existe | NecK, H2_s | le contingent |
| T80 (b′) | Exf, Dv_n, Sh_0 | Dv_n, Sh_0 | Exf |
| T80 (b″) | Exfc, Dv, Dn, non-H3_F | Dv, non-H3_F | Exfc |
| T80 (f) | Fidep, Fsc | aucune | aucune |
| T80 (g) | Uf, Fidep | aucune | aucune |
| T80 (h) | NF, Sds, Lim_F1c | NF | aucune |
| T80 (i) | Exf, V_R, Dép, O_D | Dép, O_D | Exf |
| T80 (j) | Exe, Vrc_B, H4_V | Vrc_B, H4_V | Exe |

| Découpage | `G` : routes, (i), (ii) | `¬G` : routes, (i), (ii) |
|---|---|---|
| lignes d'origine, T74 (b) comptée trois fois | 12, 3, 12 | 10, 10, 6 |
| lignes ajoutées | 12, 6, 12 | 8, 6, 5 |
| **ensemble** | **24, 9, 24** | **18, 16, 11** |
| T74 (b) comptée une fois | 22, 8, 22 | inchangé |
| de plus, T79 (d) et (h) lues vers `G` seulement | 22, 6, 22 | inchangé |
| T80 (d), (d′), (d″) en une seule | inchangé | 16, 14, 9 |
| sans T80 (f) et (g), qui redisent Pr dans `r` ou l'entraînent | inchangé | 16, 16, 11 |
| chaque prémisse récrite selon Th-1 | 24, 24, 24 | 18, 18, 0 |

Les 42 lignes sont informatives : aucune n'a toutes ses prémisses rendues vraies par sa conclusion.

**Récrites dès qu'on accorde la prémisse d'existence.** Vers `¬G`, sept et non cinq : T80 (a), (c), (d), (d′), (d″), (b′), (j). Vers `G`, quatre : T79 (c), (f), et, lues vers leur conclusion propre, (d) et (h).

**Ce que ces nombres ne disent pas.** La dernière ligne du tableau vient du procédé de Th-1 : rien de ce qui est affirmé n'y gagne un appui, et tous les nombres changent. Seule la présence d'une existence vers `G` ne dépend pas de l'écriture, parce que `G` en affirme une.

## 5. La table A complétée

Les lignes du premier tour restent. J'y ajoute les énoncés que les routes nouvelles introduisent, avec les seules hypothèses du registre au commit c07c6b2, M5 comprise. Contrôlées avec deux classes et avec trois.

| Énoncé admis | Sert | Avec | Preuve |
|---|---|---|---|
| `¬`Dv_n ; `¬`Sh_0 ; `¬`Min′_P ; `¬`Min′_I ; `¬`Vrc_B | `G` | rien | chacune affirme un être nécessaire |
| `¬`Fsc | `G` | le lot | une chose sans cause existe |
| K_F, pour les nombres | `G` | Nb | elle demande un nombre s'il n'y a pas d'être nécessaire |
| `¬`En_V | **les deux** | `G` : Fnd, O_F partout. `¬G` : Dép, O_D partout | une chose a une valeur quelque part ; T65 (a), T66 (a) lues là |
| `¬`Pd_F ; `¬`K_F ; `¬`Gar_F ; `¬`Sds_F ; `¬`Tri_0 ; `¬`Ver_F | `¬G` | rien | chacune affirme qu'il n'existe aucun être nécessaire |
| `¬`Min_I | `¬G` | non-H3_K, ou Kdep | aucun être nécessaire n'est impersonnel ; reste qu'il soit Pers_K |
| Exec ; `¬`Sds_c | `¬G` | Cnst et H2_d ; ou Cnst_i et H2 ; ou Nht, Préc_f et H2 | chacune affirme un contingent, comme Exfc |
| `¬`Dn_r ; `¬`K_a ; `¬`Cg ; `¬`« toute chose fiable qui a un garant en a un nécessaire » | `¬G` | Nht, Préc_f, H2, Pn_i, Pc partout, (b_L4) | chacune affirme un contingent, ou une chose causée ; preuve du premier tour |

Huit de plus vers `G`, quatorze vers `¬G`, `¬`En_V comptée des deux côtés : **25 et 30**. Tri_0 et Ver_F comptent pour deux ; si elles ne font qu'une, 29. L'écart tient à la forme : nier « si `¬G`, … » affirme `¬G`, nier « si `G`, … » affirme `G`. Le nombre suit le nombre de telles formes que l'on a écrites.

Les hypothèses de M5 ne donnent aucun camp nouveau aux énoncés du premier tour. Elles donnent d'autres accompagnements à trois d'entre eux, déjà rangés vers `¬G` : Exfc, Exh, `¬`Tri.

**Table A de M5.** Ligne à ajouter, dans `modules/m5/hypotheses.md`, après la l. 40 :

> | `¬`Or_B ; `¬`Or_M | `¬G` | Nht, Préc_f, l'une de H2_s, H2_d, H2_u, et Pn_i, Pc partout, (b_L4) | la valeur n'y travaille pas : l'énoncé nié affirme une chose qui a une cause (L4 ; T41) |

Route. `¬`Or_B affirme dans `r` une chose bonne qui a une cause. Supposons `G`. Si cette chose est contingente, H2 lui donne une cause nécessaire. Si elle est inévitable, sa suite de causes a une tête (b_L4), qui existe partout où il faut (Pc) et qui est nécessaire (Pn_i) : elle est cause. Un être nécessaire est donc cause, et dans le temps (Préc_f), contre Nht. Donc `¬G`. Aucune prémisse superflue ; sans (b_L4), la chaîne de la partie 3, `Bon(c1)`. `¬`Or_M : de même, avec `Mauvais`.

## 6. Réponse aux verdicts contre moi

| Point | Réponse | Le fait |
|---|---|---|
| Infini et `Erre`, V-3 | **je concède** | V-3 gardait un être infaillible qui erre (P1, P2). Le dire ne corrige pas Exe, Vrc ni NF. V-3 est remplacée |
| T83 (d) | **je concède** | J'avais jugé VALIDE. Le cas d'un seul énoncé jugé n'a pas de valeur ; ma lecture supposait qu'il en ait une |
| T83 (a) | **je concède la preuve**, non l'énoncé | L19 (a) le démontre |
| T81 (d) | **je concède pour la moitié** | La comparaison est non formulée ; l'autre moitié reste non démontrée. Mon « NON TRANCHÉ » mêlait les deux |
| T82 (b) | **je maintiens** | La chaîne « Exf, donc `G`, donc Exf » a Exf pour prémisse et pour conclusion. D50 doit dire qu'une chaîne se lit comme une seule démonstration ; je l'ajoute |
| Prémisses vides vers `G`, « 1 à 3 » | **je maintiens** | pour les lignes du brouillon. Avec les routes ajoutées : 6 à 9 |
| L19 (b), (c), T72 (d), T75 (d), T81 (a), (b) | **je maintiens** | modèles du premier tour, repassés |
| « Cinq routes vers `¬G` récrites » (débat) | à compléter | sept, avec T80 (b′) et (j) |

## 7. Corrections V-n à jour, au mot près

Lignes inchangées depuis le commit 64eed0c. **Gardées telles quelles**, texte au [premier tour](../tour1/verificateur.md) : V-1, V-2, V-5, V-6, V-7, V-8, V-9, V-11, V-15. **Retirée** : V-3, ses deux lignes ; la seconde, `hypotheses.md` l. 131, n'a plus d'objet. **Modifiées ou ajoutées** :

| N° | Fichier, ligne | Ancien texte | Nouveau texte |
|---|---|---|---|
| V-3 bis | `definitions.md`, l. 85 | « `x` existe dans `s`, y juge des énoncés en nombre fini, au moins un, et plus de la moitié de ses jugements y sont justes » | « `x` existe dans `s` et y juge au moins un énoncé ; si ses jugements y sont en nombre fini, plus de la moitié sont justes ; sinon, tous le sont sauf un nombre fini » |
| V-3 bis | `definitions.md`, l. 90 | « `x` raisonne et n'est pas Fi_J. » | « `x` raisonne et n'est pas Fi_J. Une infinité de jugements justes et une infinité de faux comptent ainsi comme errer : c'est une convention, aucune fréquence n'y est définie. » |
| V-4, avec Né-3 | `definitions.md`, l. 100 | « un être nécessaire qui est Pers_K (D32) le garantit » | « un être nécessaire qui est Pers_K, Pers_C ou Pers_F (D32) le garantit » |
| V-4, avec Né-3 | `definitions.md`, l. 101 | « et aucun de ceux qui le garantissent n'est Pers_K » | « et aucun être nécessaire qui le garantit n'est Pers_K, Pers_C ou Pers_F » |
| V-10 | `definitions.md`, D50 | « **cercle de règle** si la démonstration emploie une règle dont elle conclut qu'elle est fiable. » | « **cercle de règle** si la démonstration emploie une règle dont elle conclut qu'elle est fiable ; **cercle d'emploi** si celui qui démontre y exerce la capacité dont il conclut qu'elle est fiable. Une chaîne de démonstrations se lit comme une seule : ses prémisses sont celles qu'aucune étape ne démontre. » |
| V-10 | `resultats.md`, l. 203 | (b) et (c), comme au premier tour | (b), comme au premier tour ; « (c) La démonstration de Fi_R, la correction, est un cercle de règle. Celui qui démontre que sa propre raison est fiable fait un cercle d'emploi. Une démonstration d'Exf n'est ni l'un ni l'autre par sa seule forme : elle conclut sur une chose, sans dire laquelle. » |
| V-10 | `resultats.md`, l. 209 | « et le cercle de règle demeure » | « et la remarque de T83 (c) demeure » |
| V-12 | `hypotheses.md`, avant l. 39 | (rien) | les sept lignes du premier tour, et les huit de la [partie 5](#5-la-table-a-complétée) si les routes ajoutées sont inscrites |
| V-12 | `hypotheses.md`, l. 39 | « tous les autres » | « tous les autres, et les refus non cités » |
| V-13 | `hypotheses.md`, l. 62 | « **Équivaut à `G`** : Min, sous Exf. » | « **Équivaut à `G`** : Min, sous Exf ; Vid, sous (c′_tot), Pn_i, Pc partout et (b_L4) ; Pd_F, sous Po_n ; K_F, sous K_i et K_c ; Gar_F, sous Exf et Gar_n ; Sds_F, sous Exf et Dn ; Tri_0, sous Exe. » |
| V-13 | `hypotheses.md`, l. 63 | « NecK, sous K_0 ; » | « NecK, sous K_0, sous K_p et H3_L, sous K_a, H2_s et « un contingent existe », ou, pour les nombres, sous Nb ; H3_L, sous NecK et K_p ; H3_K, sous Exe et Vrc ; non-H3_K, sous Exe et Ord ; Dv_n, sous Exf et Sh_0 ; Sh_0, sous Exf et Dv_n ; Dv, sous Exfc, Dn et non-H3_F ; non-H3_F, sous Exfc, Dv et Dn ; NF, sous Sds et Lim_F1c ; Vrc_B, sous Exe et H4_V ; H4_V, sous Exe et Vrc_B ; » |
| V-13 | `hypotheses.md`, après l. 64 | (rien) | « - **Équivaut à « il existe un être nécessaire non Pers_K »** : Min_I, sous Exf. » |
| V-14 | `bilan.md`, l. 63 | « 1 : T79 (c) » | « 1 à 3 : T79 (c) ; T74 (b) partant de Vid, si on la compte à part ; T79 (d), si elle conclut GP_K » |
| V-14 | `index.md`, l. 46 à 51 | le tableau et la phrase qui le suit | le texte demandé au [débat](../debat.md), partie 2 ; ses trois premières affirmations sont contrôlées (E-2, E-16, partie 4), la dernière n'est pas de mon rôle |
| V-16 | `resultats.md`, l. 213 | « (d) « Aucun jugement n'est juste », s'il est jugé, est faux ; « la plupart des jugements ne sont pas justes » peut être jugé sans contradiction. » | « (d) Qui juge « aucun jugement n'est juste », ce jugement compris, ne juge pas juste : l'énoncé est faux si un autre jugement est juste, et n'a pas de valeur sinon. « La plupart des jugements ne sont pas justes » peut être jugé, et juste. » |
| V-16 | `resultats.md`, l. 217 | « Donc `ψ` est faux. » | « Si `ψ` est faux, un jugement est juste, et ce n'est pas celui-là : il en faut un autre. S'il n'y en a pas, `ψ` n'est ni vrai ni faux. » |
| V-16 | `resultats.md`, l. 219 | « (a), (b), (d), (e) DÉMONTRÉ ; » | « (a) DÉMONTRÉ, SOUS la clause M6-2 (a) ; (b), (e) DÉMONTRÉ ; (d) DÉMONTRÉ dans le langage d'analyse, où un énoncé peut n'avoir pas de valeur ; » |
| V-16 | `resultats.md`, l. 219 | « Douter de tout ne se soutient pas en acte ; douter de presque tout, si. » | « Juger que rien n'est jugé juste ne peut pas être juste ; juger que la plupart ne l'est pas, si. » |
| V-16 | `hypotheses.md`, l. 125 | « et T83 (d) dit exactement ce qui se contredit » | « et T83 (d) porte sur un énoncé plus fort, « aucun jugement n'est juste » » |
| V-17 | `resultats.md`, l. 217 | « (a) Ces mots n'y figurent pas ; ils sont nouveaux (D47, D48). » | « (a) Ces mots n'y figurent pas (D47, D48), et rien ne les suppose en silence : si les prémisses d'un résultat ont un modèle, elles en ont un où rien ne juge (L19 (a)) ; Exr et Exf y sont fausses. » |
| V-18 | `resultats.md`, l. 193 | « **non démontré**, ni son miroir. » | « **non démontré**, ni son miroir. Que nous ayons plus de chances d'être fiables si `G` que si `¬G`, ou l'inverse : **non formulé** ici. » |
| V-18 | `resultats.md`, preuve de T81 (d) | « et rien ne la fixe ; il faudrait aussi celle de la fiabilité si `G`, qui dépend de ce que serait l'être nécessaire. » | « et rien ne la fixe. La comparaison demande davantage : `G` a la même valeur dans toutes les situations d'un modèle (T7), donc aucune mesure sur les situations ne la porte. » |
| V-18 | `bilan.md`, l. 51 | « **non démontré**, faute de mesure (T81 (d)). » | « **non démontré**, faute de mesure ; que l'une le rende plus probable que l'autre : **non formulé** (T81 (d)). » |
| V-19 | `bilan.md`, l. 81 | « De même en T74 (a), la validité, et en T75 (a′), la sorte. » | « De même en T74 (a) et en T74 (b), la validité, ou la sorte `Énoncé` si l'on part de En. Critère de M5 : un mot travaille si, lu à part dans chaque prémisse, il laisse la conclusion fausse. » |
| V-20 | `modules/m5/hypotheses.md`, après l. 40 | (rien) | la ligne de la [partie 5](#5-la-table-a-complétée) |
| V-21 | texte de K_a, s'il est inscrit (Né-11) | « une chose de sorte `K` n'est cause d'aucune existence » | « une chose de sorte `K` dans une situation n'est cause d'aucune existence, dans aucune situation » |
| V-22 | `resultats.md`, l. 189, avant « **Coûte à** » | (rien) | « Sous Exf, ou sous Exe, les autres prémisses de (a), (c), (d), (d′) et (d″) équivalent ensemble à `¬G`, comme Min à `G` en T79 (c) : ces routes sont leur conclusion récrite, et restent informatives par Exf ou Exe. » |

« Cercle d'emploi » est un choix de nom ; « cercle d'usage » convient aussi, s'il est seul. Aucune correction ne change le statut d'une route.

## Ce qui n'est pas contrôlé

- **Au-delà des classes finies** : l'absence de contre-modèle n'y est pas une preuve. Les routes ont aussi une preuve à la main.
- **`Juge`** : remplacé par `Fiable`, `Raisonne`, et des nombres de jugements en E-1 et E-17.
- **Choix successifs** : aucun modèle sans eux. **Préc_f** : par sa conséquence sur le temps. **(b)** : « aucun cycle ».
- **Table A** : recherche sur 29 hypothèses du registre, au plus 12 accompagnements par énoncé, deux ou trois choses. Un énoncé resté sans camp l'est dans ces bornes.
- **Les motifs** (garantir, assurer, établir), les coûts et les noms : hors de mon rôle.
