---
title: "Question de Dieu : M4, définitions proposées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, definitions]
status: draft
updated: 2026-12-24
---

# Définitions proposées

Proposées par le formalisateur, débattues en deux tours, corrigées après les verdicts définitifs du 2026-12-23 ([débat](debat.md)) sous les [décisions provisoires](../../methode/decisions-provisoires.md) M4-1 à M4-13. Aucune n'est admise : l'utilisateur seul le peut. Chacune vient avec ce qu'elle exclut, son paragraphe de refus et l'épreuve de symétrie (contrainte 9 du [protocole](../../methode/protocole.md)) : jointe au socle et à `∃x (x = x)`, elle ne donne ni `G` ni `¬G` (L15 (b) de [résultats](resultats.md)). Numérotation à la suite de D27.

**Mots nouveaux du langage.** `Choisit`, `Connaît`, `Vise` et `Partie` sont des termes premiers, comme « produire » : un modèle en stipule l'extension dans chaque situation. On appelle **modèle étendu** un modèle du socle, daté ou non, muni de ces extensions. Ces termes n'ont que des conditions nécessaires, et aucune n'est dans la définition : rien ici ne dit ce qui suffit à choisir, connaître ou viser.

**Limites sorties des définitions** (M4-10, option (b), provisoire). Le brouillon écrivait, sous chaque terme, des limites : qui choisit est cause, qui connaît existe, et d'autres. Chacune peut être fausse. Elles sont donc inscrites comme hypothèses à part, avec leur refus et leurs camps : Lim_C1, Lim_C2, Lim_K1, Lim_F1, Lim_P1, Lim_P2, Lim_P3 ([hypothèses](hypotheses.md)). Depuis le 2026-12-24, Lim_K1, Lim_C1 et Lim_F1 n'abrègent plus que la conjonction de deux hypothèses inscrites à part : Lim_K1e et Lim_K1o, Lim_C1e et Lim_C1c, Lim_F1e et Lim_F1c. Un résultat qui en emploie une la nomme à son statut. La phrase entre guillemets qui accompagne chaque terme dit comment le lire ; elle n'est la prémisse de rien.

**Clause M4-2 (a)** (provisoire, lecture de travail) : aucun énoncé en `Choisit`, `Connaît`, `Vise` ou `Partie` n'entre dans une base d'intelligibilité (D18), ni dans une observation. Elle n'est pas écrite à D18 ni au §1, textes admis que seul l'utilisateur change. Un résultat qui en dépend le dit : « SOUS la clause M4-2 (a) ». Ce qui change sans elle est écrit en tête des [résultats](resultats.md).

Rappel : « produire » (D4) n'implique aucune propriété relevant de H3. Aucune définition ci-dessous ne modifie D1, D2 ni D4.

## D28. Cause variable

**Définition.** `x` est **cause variable** si, dans une situation possible `s`, `x` existe et est cause de l'existence d'un `y`, et si, dans une autre situation possible où `x` existe, `x` n'est pas cause de l'existence de `y`.

« Cause » est ici la cause directe (D4) : une variation introduite par un intermédiaire n'est pas celle du premier terme. Elle n'emploie que les mots du cadre, et ne dépend pas de la situation où on la lit (U). Avec Lim_C1 et Lim_C2, ou, pour un être nécessaire, avec Lim_C1c et Lim_C2 seules, c'est une condition de `Choisit` (D29), non une lecture de « personnel » : varier n'est pas choisir (M4-1, option (a′), provisoire).

- Exclut : une chose sans effet ; une chose dont les effets sont les mêmes partout où elle existe.
- N'exclut pas : une pierre qui en déplace une autre ici et non ailleurs. « N'est pas cause de `y` partout » n'est pas « choisit `y` » : la notion reçoit son nom propre, et non le mot « choix ».

**Si tu la nies**, tu refuses un nom, non un fait : « cause ici et non là » s'écrit alors en toutes lettres. **Si tu en fais une lecture de « personnel »**, toute cause d'un effet qui aurait pu manquer là où elle existe est personnelle.

## D29. Choisir (lecture C)

**Terme premier** `Choisit(x, y)`, lu dans `s` : « `x` produit `y` par choix ». Il n'implique ni ordre de temps, ni connaissance, ni fin visée.

Hypothèses à part, sorties de la définition :

- **Lim_C1e** : si `Choisit(x, y)` dans `s`, `x` existe dans `s` ;
- **Lim_C1c** : si `Choisit(x, y)` dans `s`, `x` est dans `s` cause directe (D4) de l'existence de `y` ; **Lim_C1** abrège Lim_C1e et Lim_C1c ;
- **Lim_C2** : si `Choisit(x, y)` dans `s`, il existe une situation possible où `x` existe et n'est pas cause de l'existence de `y`.

- Avec Lim_C1c, exclut : choisir de s'abstenir, qui ne produit rien ; choisir par intermédiaires. Avec Lim_C2, exclut : choisir ce qu'on ne pouvait pas ne pas produire.
- Avec Lim_C1 et Lim_C2, qui choisit est cause variable ; la réciproque n'est pas posée (T47).

**Si tu refuses le terme**, la question « l'être nécessaire choisit-il ? » ne s'écrit plus ici : coût d'expression.

## D30. Connaître (lecture K)

**Terme premier** `Connaît(x, y)`, lu dans `s` : « `x` connaît que `y` existe ». `y` peut être `x`. Il n'implique ni cause, ni choix, ni fin visée.

Hypothèses à part, sorties de la définition, que **Lim_K1** abrège ensemble :

- **Lim_K1e** : si `Connaît(x, y)` dans `s`, `x` existe dans `s` ;
- **Lim_K1o** : si `Connaît(x, y)` dans `s`, `y` existe dans `s` ; on ne connaît pas ce qui n'est pas.

Portée :

- N'est pas impliqué par : porter un enregistrement ; être cause.
- Ne couvre pas : connaître un possible, une absence, un énoncé. Une relation à un énoncé demanderait de quantifier sur les énoncés, donc le langage d'analyse. C'est une limite de la lecture, à corriger si un membre en a besoin.

**Si tu la refuses**, tu demandes une connaissance d'énoncés, plus riche, ou une clause qui exige de connaître autre chose que soi. Aucune contradiction. Avec cette dernière clause, les modèles de T52 changent d'extension, non de conclusion.

## D31. Viser, dessein, providence, hasard (lecture F)

**Terme premier** `Vise(x, y, z)`, lu dans `s` : « `x` produit `y` en vue de ce que `z` existe ». `z` peut être `y`, `x`, une autre chose, ou une chose qui n'existe pas dans `s` : une fin peut n'être pas atteinte, et on peut viser une fin éloignée. Il n'implique ni connaissance, ni choix, ni ordre de temps.

Hypothèses à part, sorties de la définition (M4-8, option (a″), provisoire), que **Lim_F1** abrège ensemble :

- **Lim_F1e** : si `Vise(x, y, z)` dans `s`, `x` existe dans `s` ;
- **Lim_F1c** : si `Vise(x, y, z)` dans `s`, `x` est dans `s` cause de l'existence de `y`, directement ou par intermédiaires.

**Dessein** de `y` dans `s` : tout `z` tel qu'un `x` vise `z` en produisant `y` dans `s`. C'est « ce en vue de quoi » que D5 distingue de la raison. « `y` a un dessein » est un énoncé sur une visée ; « `y` a une raison » reste, sous « aucune retenue », un énoncé sur une cause. Au journal (l. 140), l'utilisateur dit : « le pourquoi c'est le dessein, pas la raison » ; hors guillemets : « providence ou hasard (sans intention, ce qui ne veut pas dire sans cause) ».

- **Par providence** : `y`, contingent, existe dans `s` et y a un dessein.
- **Par hasard** : `y`, contingent, existe dans `s` et n'y a aucun dessein, ce qui ne dit pas qu'il est sans cause.

Un inévitable qui dépend d'une autre chose n'est ni par providence ni par hasard : les deux mots ne parlent que des contingents (M4-11, option (a), provisoire) ; on en dit « avec dessein » ou « sans dessein ». Sous Lim_F1c, un être nécessaire est sans dessein, ce qui n'est pas une thèse sur lui ; Prov entraîne Pr_c, à portée égale ; et tout contingent sans cause est sans dessein.

- Exclut : un dessein que personne ne vise (« cette chose est faite pour… » sans rien qui la vise). Les deux mots suivent la formule transmise par M1 ([m1-bilan](../m1/bilan.md)) : par une intention, sans intention.
- Ne couvre pas : une fin qui serait un état de choses et non l'existence d'une chose.

**Si tu la refuses**, tu admets un dessein sans rien qui vise. Aucune contradiction ; « en vue de » demande alors un autre sens, et la paire providence, hasard n'épuise plus les cas.

## D32. Personnel, lectures séparées

Le mot nu « personnel » n'entre dans aucune inférence. Chaque lecture a son nom, et **Pers_L dans `s`** dit que `x` existe dans `s` et y remplit la condition :

| Nom | `x` est personnel en ce sens dans `s` si… | Laisse dehors |
|---|---|---|
| **Pers_C** | il y choisit une chose (D29) | qui connaît ou vise sans choisir |
| **Pers_K** | il y connaît une chose, lui-même compris (D30) | qui produit et vise sans connaître |
| **Pers_F** | il y vise une fin (D31) | qui connaît ou choisit sans viser |
| **Pers_KV** | dans une même situation, il connaît, et il choisit ou vise | qui n'a que l'intelligence, ou que la volonté |
| **Pers_KC** | il y choisit une chose qu'il y connaît | qui choisit sans connaître ce qu'il choisit |

KC entraîne KV ainsi écrite, qui entraîne « Pers_K, et Pers_C ou Pers_F », dite éclatée ; les réciproques sont fausses. KV éclatée sans KV : `{g, c} / {g}`, `g → c`, `Choisit(g, c)` dans `r`, `Connaît(g, g)` dans la seconde situation seulement.

**D'où viennent ces lectures.** Le registre écrit de H3 « Dieu est personnel (intelligence, volonté) ». Au journal, hors guillemets, « produire » est borné par « aucune propriété relevant de H3 (intention, volonté, connaissance) » (l. 65). Les lire F, C et K est du formalisateur ; l'utilisateur ne l'a pas posé. Il dit de D1 : « Personnel et bon se démontrent plus tard, avec d'autres axiomes ; on se concentre sur nécessaire, dont la caractéristique intrinsèque est d'être, d'être sa propre causalité » (l. 27).

**Portée** (M4-3, option (a), provisoire). **Pers_L**, sans plus, a la portée « **au moins une fois** » : dans au moins une situation possible où `x` existe. « **Exercée partout** » demande la même chose dans toute situation possible où `x` existe. Pour ce qui existe dans une situation au moins, la seconde entraîne la première. « Au moins une fois » allège GP_L et charge GI_L ; « exercée partout » fait l'inverse. Aucune des deux ne dépend de la situation où on les lit. Pour C, « exercée partout » a un prix propre (T56).

**Aucune lecture n'est élue** (M4-1, option (a′), lecture de travail). C, K et F sont logiquement séparées : aucune n'entraîne une autre (T47).

**Devant l'observation**, sous la clause M4-2 (a). Aucune lecture, C, K, F, KV ou KC, n'est établie ni réfutée par des observations, pour une chose qui existe : l'extension vide et l'extension pleine, au besoin avec un effet ou une situation de plus, gardent toute observation. Il en va de même de H3_L, non-H3_L, GP_L et GI_L. La charge est égale.

Note : si la clause tombait, et qu'on admît des observations en ces mots (option (c) de M4-2), l'état serait celui-ci. C : ni établie ni réfutée ; Lim_C2 parle d'une autre situation, ce qu'aucun enregistrement de `r` ne contient ; `Choisit` n'est donc pas pris pour un prédicat d'observation. S'il l'était, un cas observé établirait Pers_C, et ρ (T23) serait à remplacer. K et F : établies, sous réserve, par un cas observé ; non réfutées. KV : par K et F observées dans `r`.

Sens non retenus, à examiner ailleurs : interlocuteur, source de prescription ou de promesse (M5, M7) ; forme ou corps humains.

**Si tu refuses la séparation**, un argument peut établir une lecture et en conclure une autre : c'est l'équivoque que la contrainte 5 exclut.

## D33. Ce que H3 demande

Le registre écrit « Dieu est personnel ». D1 fait de « Dieu » un prédicat : tout être nécessaire l'est. Pour chaque lecture `L` parmi C, K, F, KV, KC :

- **H3_L** : tout être nécessaire est Pers_L ;
- **non-H3_L** : aucun être nécessaire n'est Pers_L ;
- **GP_L** : il existe un être nécessaire, et l'un au moins est Pers_L ;
- **GI_L** : il existe un être nécessaire, et aucun n'est Pers_L.

H3_L et non-H3_L ne sont pas la négation l'une de l'autre : sans être nécessaire, elles sont vraies toutes deux, à vide (T46). La thèse du théiste est `G` et H3_L, qui donne GP_L ; celle du nécessitariste impersonnel, `G` et non-H3_L, qui est GI_L. Aucune des quatre ne dit que l'être nécessaire fonde quoi que ce soit (T53, T54). Chacune affirme `G`, avec sa charge.

**Si tu lis H3 comme GP_L**, H3 affirme `G`, et « si Dieu existe, il est personnel » n'est plus H3. Aucune contradiction ; mais la règle de lecture du cadre (D1 ne contient pas H3) devient plus difficile à tenir.

## D34. Unique

Le mot nu « unique » n'entre dans aucune inférence (M4-5, option (c), provisoire). On écrit « il y a au plus un », « exactement un » avec l'identité (§1). Noms séparés :

- **Uniq(`s`)** : au plus un être nécessaire existe dans `s` ; **Uniq** : de même dans toute situation ;
- **Un(`s`)**, **Un** : exactement un, dans `s`, dans toute situation ;
- **Plur** : au moins deux êtres nécessaires existent ;
- **Fond(`s`)** : un même être nécessaire est, pour chaque contingent qui existe dans `s`, le dernier terme d'une suite finie de causes partie de ce contingent ;
- **Uniq_f(`s`)** : au plus un fondement dans `s`. Uniq l'entraîne ; la réciproque est fausse (`{g, h, c} / {g, h}`, `g → c`) ; Uniq_f dépend de `s` ;
- **Uniq_max(`s`)** : au plus un être nécessaire n'est partie (D35), dans `s`, d'aucun autre être nécessaire ; **Uniq_max**, sans plus : dans `r`.

Trois cas, exclusifs : aucun être nécessaire (`¬G`), un (Un), plusieurs (Plur). Uniq réunit les deux premiers.

Pour les êtres nécessaires, « dans une situation » et « dans toutes » reviennent au même (L14). Fond(`s`), lui, dépend de `s`, et n'est pas Uniq : deux êtres nécessaires peuvent être chacun au terme de toutes les suites. « **Fondement** » dans `s`, dans ce module : être nécessaire relié à au moins un contingent qui existe dans `s`, par une suite finie de causes ; un être nécessaire sans effet n'est le fondement de rien.

« L'être nécessaire » ne s'écrit que sous Un. **Si tu refuses la séparation**, « chaque contingent dépend d'un être nécessaire » se lit « tous dépendent du même » : glissement de quantificateur.

## D35. Tout et partie

**Terme premier** `Partie(y, x)`, lu dans `s` : « `y` est une partie de `x` ». Le mot n'exclut pas qu'une chose soit partie d'elle-même : c'est Lim_P2 qui l'exclut. Il n'implique aucune cause, dans aucun sens : ni que la partie produise le tout, ni l'inverse.

Hypothèses à part, sorties de la définition :

- **Lim_P1** : si `Partie(y, x)` dans `s`, `x` et `y` existent dans `s` ;
- **Lim_P2** : aucune chose n'est partie d'elle-même ;
- **Lim_P3** : une partie d'une partie de `x` est partie de `x`.

Un **tout** est une chose qui a au moins une partie. « Tout » (chaque chose) et « un tout » (une chose qui a des parties) sont deux mots. Plusieurs choses ne forment pas un tout du seul fait qu'on les nomme ensemble : un ensemble appartient au langage d'analyse, et n'est pas une chose (journal, M0, Q9).

**Si tu refuses qu'il n'implique aucune cause**, tu poses TP ou PdT ([hypothèses](hypotheses.md)) par définition. TP ferait que rien de composé n'est nécessaire ; PdT, que rien de ce qui est partie n'est nécessaire : une définition trancherait ce qui peut être faux.

## D36. Le monde pris comme une chose

**Définition.** `m` est un **monde-chose** de `s` si `m` existe dans `s` et si toute autre chose qui existe dans `s` en est une partie. Sous Lim_P2 et Lim_P3, s'il y en a un, il est seul (T57 (a)). Dans une situation à une seule chose, cette chose l'est, à vide (M4-6, option (a), provisoire).

Distinct de **monde** (D7), « tout ce qui existe dans la situation réelle », qui n'affirme aucune chose de plus. Qu'il existe un monde-chose est une hypothèse, Mo.

- N'est pas : « le monde a commencé » (D27), qui parle des instants et des présences ; ni « le contingent » (D9), lu chose par chose. **Le contingent pris comme une chose** serait un tout dont les parties sont tous les autres contingents. Qu'il existe est une hypothèse, distincte de Mo ; qu'il soit contingent ou non ne se tire pas de sa définition.
- `m` peut exister dans une autre situation sans y être le monde-chose.

**Si tu la refuses**, « le monde a une cause » n'a de sens que chose par chose : c'est la lecture de M3 (T37), et le coût est d'expression.

## D37. Cause hors du temps

**Définition.** `y` est **cause hors du temps** de `x` dans `s` si `y` existe dans `s`, y est hors du temps (D22), et y est cause de l'existence de `x`.

Produire ne demande aucun ordre de temps (D4) : la définition ne joint que deux notions déjà écrites. Elle est relative à `s`. Elle n'est pas « avant le temps », qui supposerait un instant avant les instants. Elle ne dit pas « sans volonté » ni « doué de volonté » : les deux ajouts sont possibles (T52 (a)).

**Si tu nies qu'il y en ait**, tu poses qu'une cause est dans le temps : c'est la part de Préc_f qui porte sur la cause ([m3-hypotheses](../m3/hypotheses.md)). Le reproche « produire sans être présent n'a pas de contenu décrit » vaut contre « produire » lui-même, laissé sans définition positive ; il reste ouvert.

## Ce que ces définitions ne traitent pas

Le changement d'une propriété dans le temps, transmis par M3 : D28 parle de situations, non d'instants. Une propriété datée demanderait un terme que M3-1 ter laisse hors d'observation. Reporté à M8 ([index](index.md)).
