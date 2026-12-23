---
title: "Question de Dieu : M3, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, verification]
status: draft
updated: 2026-12-23
---

# M3, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M3 (commit af8ddc0), lu à l'aveugle des quatre autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec la prémisse ou la clause qui manque. « Mécanique » renvoie aux contrôles bornés des [annexes](../../../annexes/verifications.md), section « M3, premier tour (2026-12-23) » ; « main » veut dire refait à la main seulement.

## Synthèse

- **Un seul pas invalide** : « aucune réciproque ne vaut », dans D26 et dans T33 (a). Aucun autre résultat de M3 ne l'emploie.
- **Six réserves de fond**, outre celle de D21 (a), dont la prémisse est déclarée : D21 (b), D22 avec D8 (a), D23, L10, T35 (sa conséquence), T38 (d). La plus lourde est D23 : si `Avant` ou `Avec` entre dans une base, dater un modèle change la valeur de `G`.
- **Une prémisse superflue** : T36 (c) à (e) se démontrent sans choix successifs.
- **Aucune définition ne rend `G` ou `¬G` vrai par le vocabulaire**, sous la clause demandée pour D23.
- **Statuts** : corrects, sauf L11 (c), à qui il manque « SOUS HYPOTHÈSES Fin ».

## Définitions

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction minimale |
|---|---|---|---|
| Modèle daté | VALIDE | | |
| D21 (a) | SOUS RÉSERVE | L'extension de l'axiome du langage d'analyse aux instants et aux durées : prémisse 13, déclarée comme telle. Que `r` ait un temps, et que ce temps soit totalement ordonné, est une thèse sur `r`, non une part de la définition. | Garder la prémisse 13 dans « Repose sur » de tout résultat qui quantifie sur les instants de `r` (T36 (d), (e), T37 (d)) ; dire la seconde phrase. |
| D21 (b) | SOUS RÉSERVE | Ne dit pas si un instant est présent à lui-même. Si oui, tout instant est occupé : MC_v est toujours fausse, MC_p équivaut à MC_t ; la colonne MC_v de T31 (a) et « MC_t sans MC_p » de T33 (c) tombent. Si non, tout instant est « hors du temps » (D22), et la chose hors du temps de T37 (d) peut être un instant. De plus L10 (a) tombe : dater ajoute des objets au domaine. | Ajouter la clause, dans un sens ou dans l'autre, et remplacer « L11 (c) dit ce que (b) change » par la liste : L10 (a), T31 (a), T33 (c), T37 (d), L11 (c). |
| D21 (c) | VALIDE | La propriété de plus que donnent les instants, et la preuve, sont justes (mécanique). | |
| D21 (d) | VALIDE | L'irréflexivité équivaut à Acyc jointe à D4. | |
| D22, avec D8 (a) | SOUS RÉSERVE | Circularité : « hors du temps » suppose « existe dans `s` » (D22), et D8 (a) définit le domaine par « hors du temps ». | Énoncer D8 (a) comme une condition, non comme une définition du domaine : « tout ce qui est présent à un instant de `s` existe dans `s` ; une chose peut exister dans `s` sans être présente à aucun instant ». |
| D23 | SOUS RÉSERVE | L'exclusion d'`Avant`, d'`Avec` et de `Dur_q` des bases de D18. « Ou à l'étendre » ne suffit pas : comme `Avant(a, x)` n'est vrai que si `x` existe, {`Avant(a, x)`} est une base minimale de `E(x)` qui porte sur `a` ; `x` dépendrait alors de `a` (D19) sans cause, T12 (e) tomberait, et un nécessaire simplement précédé d'une chose cesserait de l'être, ce qui sert `¬G`. {`Avec(x, x)`} serait de même une raison de `x` tirée de `x` seul, que le paramètre ne règle pas. | Écrire dans D23 : « ces relations n'entrent dans aucune base (D18) ». Dire que le lemme de réduction et le lemme du modèle canonique ne portent pas sur les énoncés datés. |
| D24 | VALIDE | Une durée additive à valeurs réelles positives demande que l'ordre se plonge dans celui des réels : tout ordre total n'en porte pas. | Dire que MC_d, PI_d et Préc_ε n'ont de sens que là où une durée est donnée, et qu'en donner une à `r` est une thèse. |
| D25 | VALIDE | | |
| D26 | **INVALIDE** (dernière phrase) | « Aucune réciproque ne vaut » : voir T33 (a). Les trois définitions sont bien formées et distinctes. | Celle de T33 (a). |
| D27 | VALIDE | Si rien n'est dans le temps, MC_v (temps non vide) et MC_c sont vraies à vide. | Le dire. |

## Résultats

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction minimale | Contrôle |
|---|---|---|---|---|
| L10 (a) | SOUS RÉSERVE | Vaut sous D21 (a), non sous D21 (b) ; et seulement si les relations datées n'entrent dans aucune base, sinon « dépendre » et `G`, énoncés sans terme de temps, changent de valeur. | Ajouter « sous D21 (a) » et la clause de D23. | mécanique, les deux mutants le montrent |
| L10 (b) | SOUS RÉSERVE | Mêmes conditions ; la correction étendue aux modèles datés est employée, non écrite. | Une phrase : elle vaut parce qu'un modèle daté est un modèle pour le langage augmenté des relations de D23. | main |
| T31 (a) | VALIDE | | | mécanique ; τ2 par troncature |
| T31 (b) | VALIDE | | | mécanique, temps finis |
| T31 (c) | VALIDE | « Dont la valeur ne dépend que de `s` » est à préciser : sans cela, « `a` est contingent » pourrait passer pour un énoncé sur `s`. | « Qui a la même valeur dans deux modèles datés dont la situation désignée a même structure, quelles que soient les autres situations ». | main ; construction β mécanique |
| T32 (a) à (e) | VALIDE | | | mécanique ; τ2 par troncature |
| T33 (a), implications | VALIDE | | | troncature |
| T33 (a), « aucune réciproque ne vaut » | **INVALIDE** | Vraie de tout `t`, PI_n(t) entraîne PI_s : un premier instant n'aurait aucun instant avant lui. Le contre-modèle écrit (les `1/n` et `0`) rend PI_n(1) vraie et PI_n(0) fausse : il ne réfute que « PI_n d'un `t` donné entraîne PI_s ». | « PI_s n'entraîne pas PI_d ; PI_n(t) vraie d'un `t` n'entraîne pas PI_s ; vraie de tout `t` d'un temps non vide, elle lui équivaut. » | troncature |
| T33 (b) | VALIDE | La condition « si quelque chose est dans le temps » est superflue : si rien n'y est, MC_v est vraie à vide. | La retirer, ou la garder en le disant. | mécanique et troncature |
| T33 (c) | VALIDE | | | troncature |
| T33 (d) | VALIDE | | | mécanique et troncature |
| T34 (a) | VALIDE | D17 y est lue sur les modèles datés : extension dite, à inscrire avec D17. | Dans l'argument miroir, « rien n'existait avant `0` » : dire « rien n'était présent », exister n'étant pas daté (D8 (a)). | troncature |
| T34 (b), (c) | VALIDE | | | troncature pour (b) ; (c) par définition |
| T35, construction | VALIDE | L'énoncé suppose un temps muni d'une durée. Durées ajoutées positives et additives, Θ conservé, valeurs des huit thèses, nécessité de « fini » : refaits. | Dire « muni d'une durée ». Raccourcir d'abord, puis allonger : le temps est alors fini, `B` existe, et le cas « si PI_d est déjà vraie » disparaît. | mécanique (raccourcir) ; troncature (allonger) |
| T35, conséquence sur les observations | SOUS RÉSERVE | L'énoncé part d'un modèle où Θ est vrai. Pour conclure sur tout ensemble d'observations admises, il faut qu'il ait un modèle daté : un lemme du modèle canonique daté, absent. | Écrire ce lemme, ou restreindre : « aucun ensemble fini d'observations datées qui a un modèle daté du socle ». | main |
| L11 (a) | VALIDE | Statut « SOUS HYPOTHÈSES Fin, Acyc » correct et nécessaire. | | mécanique |
| L11 (b) | VALIDE | | | troncature (τ2) |
| L11 (c) | VALIDE | Statut manquant. | « DÉMONTRÉ SOUS HYPOTHÈSES Fin », sous D21 (b). La conséquence sur U0 est à marquer « sous U0 et Acyc ». | main |
| T36 (a) | VALIDE | | | troncature ; `¬`(b) à la main |
| T36 (b) | VALIDE | Le modèle vérifie même Préc_f. | Le dire : le délai minimal seul fait la différence. | troncature |
| T36 (c) | VALIDE | Choix successifs superflus. Fixer `u1`, instant de `x1`, et montrer par récurrence : « `xn` est présent à un instant qui précède `u1` d'au moins `(n - 1)ε`, ou à `u1` si `n = 1` ». Si `xn` l'est à `u`, Préc_ε donne un instant de `x(n+1)` à `ε` au moins avant tous ceux de `xn`, donc avant `u`. | Retirer les choix successifs de « Repose sur ». | mécanique sur chaînes finies |
| T36 (d) | VALIDE | Même remarque. Supposer que toute chose de `r` a une cause ; fixer une chose de `r` (E1), une cause d'elle et un instant `u1` de cette cause ; montrer par récurrence : « une chose de `r` est présente à un instant qui précède `u1` d'au moins `(n - 1)ε` ». PI_d, contre MC_d. Donc une chose de `r` est sans cause ; Pr_c en fait un inévitable ; L7, étape 5. Ni (b) ni L7, étape 3, n'y servent. | Remplacer la preuve, retirer les choix. | mécanique sous Préc_f, temps finis |
| T36 (e) | VALIDE | Même récurrence, U0 à la place de la supposition. | Retirer les choix. | témoin par troncature |
| T37 (a) | VALIDE | | | mécanique ; témoin infini par troncature |
| T37 (b) | VALIDE | | | mécanique |
| T37 (c) | VALIDE | | | mécanique ; seconde partie par T31 (c) |
| T37 (d) | VALIDE | Contrôlé ici avec (b) calculée sur les suites, non avec Acyc. | | mécanique |
| T37 (e) | VALIDE | | | mécanique |
| T37 (f) | VALIDE | Pc ne sert pas à la contradiction sous Préc_f. | Le dire. | mécanique |
| T38 (a) | VALIDE | | | mécanique |
| T38 (b) | VALIDE | « `a` n'étant relié à aucun des `e` ni à `b` » : condition suffisante, non nécessaire ; avec `a` hors du temps, tous les `¬Avec(a, e)` sont vrais, même si `e` est `a`. « Fini » est superflu pour la même raison. | Facultative. | mécanique |
| T38 (c) | VALIDE | | | mécanique |
| T38 (d) | SOUS RÉSERVE | La part sur (b_s) dépend de la lecture R1 (« prolonger » par un être qui existe). De plus, sous D8 (b), FE n'admet `Cause(a, b)` qu'à un instant où `b` existe : l'énoncé de cause est vrai alors que `a` n'existe plus. | Nommer R1 dans l'énoncé ; dire que `Cause(a, b)` est pris vrai à l'instant de `b`. | mécanique, sous R1 |
| T39 (a) | VALIDE | Statut correct. Préc_f donne aussi Pc, sans autre prémisse. | | mécanique |
| T39 (b), (c) | VALIDE | | | mécanique |

## Hypothèses, prémisses, index

1. **[hypothèses](../hypotheses.md), négation de Deb_c,i** : « sans que rien l'ait précédée » est faux au sens (1). Une chose présente aux `1/n`, dans un temps qui comprend `0`, n'a pas commencé au sens (1), et l'instant `0` la précède. Correction : réserver la phrase au sens (2).
2. **Camp de Préc** : « Signalées, servent G » et la ligne 19 des [prémisses](../premisses.md) visent les trois formes ; rien n'est démontré que pour Préc_f (Pc, Acyc) et Préc_ε ((b), avec MC_d). La décision 6 de l'[index](../index.md) ne nomme que ces deux-là. Correction : Préc, « aucun camp de façon démontrée ».
3. **[index](../index.md), puce sur T37** : « jointe au seul commencement, elle ne donne ni l'un ni l'autre ». T37 (c) n'écrit que le témoin sans inévitable. Il faut aussi un modèle où Com, MC_c et `G` sont vrais : celui de (b) convient. Correction : le citer.
4. Le tableau des camps (« ne tranche rien »), l'indépendance de Com et de Pr_c, celle de Com_1 et de Com_2, et les conséquences de Cnt : VALIDES (mécanique pour les témoins finis).
5. **Prémisse des choix successifs** : à retirer de M3, si les preuves de T36 (c) à (e) sont remplacées.

## Restes de M2

**(i) T18 (c) et (e)** ([m1-resultats](../../m1/resultats.md)).

- T18 (c) : VALIDE, lettre et preuve. Les noms d'une même classe désignent un même objet ; deux classes voisines du cycle désignent deux objets distincts (irréflexivité de D4) ; FE les met dans le domaine ; la suite qui tourne ne s'arrête pas. Deux classes non voisines peuvent désigner le même objet, sans effet. Si un couple relie une classe à elle-même, `Ω` n'a pas de modèle et l'énoncé vaut à vide.
- T18 (e) : VALIDE. « DÉMONTRÉ SOUS HYPOTHÈSES Acyc » est le statut exact.

**(ii) Le cinquième cas.** Oui, pour ce cas seul. Le lemme du modèle canonique et T24 sont DÉMONTRÉS sans Acyc, avec quatre cas. La clause « cinq si Acyc est admis » tire une contradiction d'une instance d'Acyc : elle emploie Acyc comme prémisse, et relève de la règle qui a donné son statut à T18 (e). Lignes à marquer « DÉMONTRÉ SOUS HYPOTHÈSES Acyc », pour ce cas :

- `socle/cadre/4-termes-premiers.md`, ligne 36, et `socle/registre.md`, ligne 160 (lemme) ;
- `modules/m2/resultats.md`, ligne 121 (T24 (c), étape 1), et ligne 127 (« si Acyc est admis au socle, elle est la seule dans ce cas ») ; `socle/registre.md`, ligne 173 (T24).

Les autres mentions « Acyc vaut » de T22 à T24 vérifient un modèle ; elles n'emploient pas Acyc comme prémisse, et leur statut ne change pas.

**(iii) « Hors du socle jusqu'à ratification ».** À remplacer par « hors du socle tant que l'utilisateur ne l'a pas admise », déjà employée dans `socle/cadre/1-notation.md`, ligne 61 :

- état courant : `socle/registre.md:51` ; `modules/m2/premisses.md:28` ; `modules/m2/index.md:52` ;
- fiches : `population/ph-naturaliste.md:20` et `:99` ; `population/ph-necessitariste.md:61`, `:86` et `:101` ;
- texte daté, à laisser ou à corriger selon l'usage : `modules/m2/debat.md:225` et `:257` ; `annexes/verifications.md:270` et `:3598`.

## Contrôles mécaniques

| Script | Contrôles | Code | Mutants | Code de la série |
|---|---|---|---|---|
| `check_m3.py`, modèles datés finis | 39, aucun en échec | 0 | 66, chacun en 1, cible seule en échec | 0 |
| `check_m3_infinite.py`, temps infinis tronqués | 17, aucun en échec | 0 | 20, chacun en 1, cible seule en échec | 0 |
| `check_canonical.py` (M2, relancé sans changement) | 9, sur deux familles | 0 | 17, chacun en 1, cible seule en échec | 0 |

Aucun effectif d'antécédent n'est nul. Bornes, effectifs et scripts : [annexes](../../../annexes/verifications.md).

Trois effectifs à lire avec prudence :

- T37 (a) : 1 475 838 cas au sens (1), dont 504 seulement sans cycle et avec Pc, tous à domaine vide. Le cas non vide sans cycle est infini : seul le témoin de T36 (e) l'éprouve.
- MC_t, MC_d et MC_c1 sont vraies dans tout temps fini non vide : aucun contrôle fini n'éprouve une implication dont elles sont prémisses. T37 (d) n'est éprouvé pour MC_c qu'au sens (2).
- Dater avec `Avant` admis dans les bases change la valeur de `G` dans 94 couples de situations sur 3 910 ; avec `Avec`, dans 495.

## Ce qui n'est pas contrôlé

- **Par troncature seulement**, ce qui n'est pas une preuve : τ2, les temps des `1/n`, T33 (a) et (c), T34, l'allongement de T35, les modèles de T36 (a), (b) et (e). « Sans premier instant » y est lu sur des échantillons emboîtés, « durée non bornée » jusqu'à une borne finie.
- **À la main seulement** : la généralité en `Ω` (L10, T31, T35), en 𝒱 (T31 (c)) et en Θ au-delà de deux noms ; les récurrences de T36 (c) à (e) pour toute longueur ; la négation de (b) dans les modèles infinis de T36 ; L10 (b) ; L11 (c).
- **Hors de portée** : les ordres sans durée réelle ; D21 (b) et D21 (d) comme cadres de rechange, où aucun résultat n'a été refait ; la fidélité des définitions à l'usage du mot « commencer », qui n'est pas une question de forme.
