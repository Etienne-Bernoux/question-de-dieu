---
title: "Question de Dieu : M4, définitions proposées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, definitions]
status: draft
updated: 2026-12-23
---

# Définitions proposées

Brouillon du formalisateur, avant tout débat. Aucune n'est admise. Chacune vient avec ce qu'elle exclut, son paragraphe de refus et l'épreuve de symétrie (contrainte 9 du [protocole](../../methode/protocole.md)) : jointe au socle et à `∃x (x = x)`, elle ne donne ni `G` ni `¬G` (L15 de [résultats](resultats.md)). Numérotation à la suite de D27.

Mots nouveaux du langage. `Choisit`, `Connaît`, `Vise` et `Partie` sont des termes premiers, comme « produire » : un modèle en stipule l'extension dans chaque situation, sous les limites écrites ici, et rien d'autre ne les fixe. On appelle **modèle étendu** un modèle du socle, daté ou non, muni de ces extensions. Comme `Avant` (D23), ils n'entrent pas dans une base d'intelligibilité (D18, énoncé atomique) et ne sont pas des prédicats d'observation, tant que l'utilisateur n'en décide pas autrement ([bilan](bilan.md), M4-2).

Rappel : « produire » (D4) n'implique aucune propriété relevant de H3. Aucune définition ci-dessous ne modifie D1, D2 ni D4.

## D28. Cause variable (lecture V)

**Définition.** `x` est **cause variable** si, dans une situation possible `s`, `x` existe et est cause de l'existence d'un `y`, et si, dans une autre situation possible où `x` existe, `x` n'est pas cause de l'existence de `y`.

C'est la lecture la plus pauvre du « choix entre possibles » : elle n'emploie que les mots du cadre. Elle ne dépend pas de la situation où on la lit (U).

- Exclut : une chose sans effet ; une chose dont les effets sont les mêmes partout où elle existe.
- N'exclut pas : une pierre qui en déplace une autre ici et non ailleurs. « N'est pas cause de `y` partout » n'est pas « choisit `y` » : c'est pourquoi la lecture reçoit son nom propre, et non le mot « choix ».

**Si tu la nies** comme lecture de « personnel », tu ne nies aucun fait : tu dis que varier n'est pas choisir. Coût : il faut un terme premier de plus (D29). **Si tu la retiens**, toute cause d'un effet qui aurait pu manquer là où elle existe est personnelle : le mot perd ce que l'usage y met.

## D29. Choisir (lecture C)

**Terme premier** `Choisit(x, y)`, lu dans `s` : « `x` produit `y` par choix ». Limites :

1. si `Choisit(x, y)` dans `s`, `x` existe dans `s` et y est cause de l'existence de `y` ;
2. il existe alors une situation possible où `x` existe et n'est pas cause de l'existence de `y` ;
3. il n'implique ni ordre de temps, ni connaissance, ni fin visée.

- Exclut : choisir ce qu'on ne pouvait pas ne pas produire (limite 2) ; choisir de s'abstenir, qui ne produit rien ; choisir sans produire.
- Par 1 et 2, qui choisit est cause variable ; la réciproque n'est pas posée (T47).

**Si tu nies la limite 2**, tu admets un choix sans autre issue possible : un être qui produit `y` dans toute situation où il existe pourrait le choisir. Aucune contradiction ; « choix entre possibles » ne se lit plus alors dans les situations. **Si tu refuses le terme**, il reste la lecture V, ou l'abandon de cette voie : coût d'expression.

## D30. Connaître (lecture K)

**Terme premier** `Connaît(x, y)`, lu dans `s` : « `x` connaît que `y` existe ». Limites :

1. si `Connaît(x, y)` dans `s`, `x` et `y` existent dans `s` : on ne connaît pas ce qui n'est pas ;
2. `y` peut être `x` ;
3. il n'implique ni cause, ni choix, ni fin visée.

- Exclut : porter un enregistrement n'est pas connaître ; être cause d'une chose n'est pas la connaître.
- Ne couvre pas : connaître un possible, une absence, un énoncé. Une relation à un énoncé demanderait de quantifier sur les énoncés, donc le langage d'analyse. C'est une limite de la lecture, à corriger si un membre en a besoin.

**Si tu la nies**, tu demandes une connaissance d'énoncés, plus riche, ou une clause qui exige de connaître autre chose que soi. Aucune contradiction. Avec cette dernière clause, les modèles de T52 changent d'extension, non de conclusion.

## D31. Viser, dessein, providence, hasard (lecture F)

**Terme premier** `Vise(x, y, z)`, lu dans `s` : « `x` produit `y` en vue de ce que `z` existe ». Limites :

1. si `Vise(x, y, z)` dans `s`, `x` existe dans `s` et y est cause de l'existence de `y`, directement ou par intermédiaires ;
2. `z` peut être `y`, `x`, une autre chose, ou une chose qui n'existe pas dans `s` : une fin peut n'être pas atteinte ;
3. il n'implique ni connaissance, ni choix, ni ordre de temps.

**Dessein** de `y` dans `s` : tout `z` tel qu'un `x` vise `z` en produisant `y` dans `s`. C'est « ce en vue de quoi » que D5 distingue de la raison. « `y` a un dessein » est un énoncé sur une visée ; « `y` a une raison » reste, sous « aucune retenue », un énoncé sur une cause.

- **Par providence** : `y` existe dans `s` et y a un dessein.
- **Par hasard** : `y` existe dans `s` et n'y a aucun dessein, ce qui ne dit pas qu'il est sans cause.

- Exclut : un dessein que personne ne vise (« cette chose est faite pour… » sans rien qui la produise en vue de cela). Les deux mots suivent la formule transmise par M1 ([m1-bilan](../m1/bilan.md)) : par une intention, sans intention.
- Ne couvre pas : une fin qui serait un état de choses et non l'existence d'une chose.

**Si tu la nies**, tu admets un dessein sans rien qui vise. Aucune contradiction ; « en vue de » demande alors un autre sens, et la paire providence, hasard n'épuise plus les cas.

## D32. Personnel, lectures séparées

Le mot nu « personnel » n'entre dans aucune inférence. Chaque lecture a son nom :

| Nom | `x` est personnel en ce sens si, dans au moins une situation possible où il existe… | Laisse dehors |
|---|---|---|
| **Pers_V** | il est cause variable (D28) | ce qui ne varie pas |
| **Pers_C** | il choisit une chose (D29) | qui connaît ou vise sans choisir |
| **Pers_K** | il connaît une chose, lui-même compris (D30) | qui produit et vise sans connaître |
| **Pers_F** | il vise une fin (D31) | qui connaît sans rien produire |
| **Pers_KV** | Pers_K, et Pers_C ou Pers_F | qui n'a que l'intelligence, ou que la volonté |

Pers_KV suit la parenthèse du registre, « intelligence, volonté » : l'intelligence y est lue K, la volonté C ou F. Cette correspondance est du formalisateur ; l'utilisateur ne l'a pas posée.

**Portée.** Le tableau donne la portée « au moins une fois ». La portée « **par nature** » (D11), notée Pers_L^n, demande la même chose dans toute situation possible où `x` existe. Pour un inévitable, elle entraîne la première. Les deux sont indépendantes de la situation où on les lit. Pour C, la portée « par nature » a un prix propre (T56).

Aucune lecture n'est élue. Elles sont logiquement séparées, sauf que C entraîne V (T47).

Sens non retenus, à examiner ailleurs : interlocuteur, source de prescription ou de promesse (M5, M7) ; forme ou corps humains.

**Si tu refuses la séparation**, un argument peut établir une lecture et en conclure une autre : c'est l'équivoque que la contrainte 5 exclut.

## D33. Ce que H3 demande

Le registre écrit « Dieu est personnel ». D1 fait de « Dieu » un prédicat : tout être nécessaire l'est. Pour chaque lecture `L` parmi V, C, K, F, KV :

- **H3_L** : tout être nécessaire est Pers_L ;
- **non-H3_L** : aucun être nécessaire n'est Pers_L ;
- **GP_L** : il existe un être nécessaire, et l'un au moins est Pers_L ;
- **GI_L** : il existe un être nécessaire, et aucun n'est Pers_L.

H3_L et non-H3_L ne sont pas la négation l'une de l'autre : sans être nécessaire, elles sont vraies toutes deux, à vide (T46). La thèse du théiste est `G` et H3_L, qui donne GP_L ; celle du nécessitariste impersonnel est GI_L, `G` et non-H3_L. Chacune affirme `G`, avec sa charge.

**Si tu lis H3 comme GP_L**, H3 affirme `G`, et « si Dieu existe, il est personnel » n'est plus H3. Aucune contradiction ; mais la règle de lecture du cadre (D1 ne contient pas H3) devient plus difficile à tenir.

## D34. Unique

Lire « il y a au plus un », « exactement un » avec l'identité (§1). Noms séparés :

- **Uniq(s)** : au plus un être nécessaire existe dans `s` ; **Uniq** : de même dans toute situation ;
- **Un(s)**, **Un** : exactement un, dans `s`, dans toute situation ;
- **Plur** : au moins deux êtres nécessaires existent ;
- **Fond(s)** : un même être nécessaire est, pour chaque contingent qui existe dans `s`, le dernier terme d'une suite finie de causes partie de ce contingent ;
- **Uniq_max** : au plus un être nécessaire n'est partie (D35) d'aucun autre être nécessaire.

Pour les êtres nécessaires, « dans une situation » et « dans toutes » reviennent au même (L14). Fond(s), lui, dépend de `s`, et n'est pas l'unicité : deux êtres nécessaires peuvent être chacun au terme de toutes les suites. « **Fondement** », dans ce module : être nécessaire relié à au moins un contingent qui existe, par une suite finie de causes ; un être nécessaire sans effet n'est le fondement de rien.

« L'être nécessaire » ne s'écrit que sous Un. **Si tu refuses la séparation**, « chaque contingent dépend d'un être nécessaire » se lit « tous dépendent du même » : glissement de quantificateur.

## D35. Tout et partie

**Terme premier** `Partie(y, x)`, lu dans `s` : « `y` est une partie de `x`, autre que `x` ». Limites :

1. si `Partie(y, x)` dans `s`, `x` et `y` existent dans `s` ;
2. aucune chose n'est partie d'elle-même ; une partie d'une partie de `x` est partie de `x` ;
3. il n'implique aucune cause, dans aucun sens : ni que la partie produise le tout, ni l'inverse.

Un **tout** est une chose qui a au moins une partie. « Tout » (chaque chose) et « un tout » (une chose qui a des parties) sont deux mots. Plusieurs choses ne forment pas un tout du seul fait qu'on les nomme ensemble : un ensemble appartient au langage d'analyse, et n'est pas une chose (journal, M0, Q9).

**Si tu nies la limite 3**, tu poses TP ou PdT ([hypothèses](hypotheses.md)) par définition. TP ferait que rien de composé n'est nécessaire ; PdT, que rien de ce qui est partie n'est nécessaire : une définition trancherait ce qui peut être faux.

## D36. Le monde pris comme une chose

**Définition.** `m` est un **monde-chose** de `s` si `m` existe dans `s` et si toute autre chose qui existe dans `s` en est une partie. S'il y en a un, il est seul (T57 (a)). Dans une situation à une seule chose, cette chose l'est, à vide.

Distinct de **monde** (D7), « tout ce qui existe dans la situation réelle », qui n'affirme aucune chose de plus. Qu'il existe un monde-chose est une hypothèse, Mo.

- N'est pas : « le monde a commencé » (D27), qui parle des instants et des présences ; ni « le contingent » (D9), lu chose par chose. **Le contingent pris comme une chose** serait un tout dont les parties sont les contingents : autre objet, qu'aucune route de ce module n'emploie.
- `m` peut exister dans une autre situation sans y être le monde-chose.

**Si tu la nies**, « le monde a une cause » n'a de sens que chose par chose. Aucun coût propre : c'est la lecture de M3 (T37).

## D37. Cause hors du temps

**Définition.** `y` est **cause hors du temps** de `x` dans `s` si `y` existe dans `s`, y est hors du temps (D22), et y est cause de l'existence de `x`.

Produire ne demande aucun ordre de temps (D4) : la définition ne joint que deux notions déjà écrites. Elle est relative à `s`. Elle n'est pas « avant le temps », qui supposerait un instant avant les instants. Elle ne dit pas « sans volonté » ni « doué de volonté » : les deux ajouts sont possibles (T52 (c)).

**Si tu la nies**, tu poses qu'une cause est dans le temps : c'est la part de Préc_f qui porte sur la cause ([m3-hypotheses](../m3/hypotheses.md)). Le reproche « produire sans être présent n'a pas de contenu décrit » vaut contre « produire » lui-même, laissé sans définition positive ; il reste ouvert.

## Ce que ces définitions ne traitent pas

Le changement d'une propriété dans le temps, transmis par M3 : D28 parle de situations, non d'instants. Une propriété datée demanderait un terme que M3-1 ter laisse hors d'observation. Reporté à M8 ([index](index.md)).
