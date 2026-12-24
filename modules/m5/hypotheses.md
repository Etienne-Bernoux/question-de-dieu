---
title: "Question de Dieu : M5, hypothèses examinées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, hypotheses]
status: draft
updated: 2026-12-24
---

# Hypothèses examinées en M5

Brouillon du formalisateur, 2026-12-24. Aucune n'est admise ni proposée comme axiome (M5-12). Provenance commune, sauf mention : formalisateur, M5 ; l'utilisateur n'en a dit aucune. Résultats cités : [résultats](resultats.md). Définitions : [définitions](definitions.md). `L` désigne une lecture de « bon » parmi V, I, P, F, S (D41).

Une hypothèse est énoncée « dans toute situation » ; sa forme « **dans `r`** », plus faible, est inscrite avec elle, et son refus vaut pour elle. Chaque route dit la forme qu'elle emploie. Celles qui passent par H4_L ou non-H4_L demandent souvent « partout », parce que la portée de « bon » peut tomber sur une autre situation que `r`.

## « Sert » et « route démontrée vers »

« `P` **sert** `X` avec `Γ` », `X` étant `G` ou `¬G`, garde le sens (r) ([m3-hypotheses](../m3/hypotheses.md)) : prémisses inscrites avec leur refus, route démontrée, modèle commun, aucune prémisse superflue. Pour les autres cibles, GB_L, GN_L, GM_V, Plur, GP_L, on écrit « **route démontrée vers** ». Mentions de M4 gardées : « entraînée par `X` », « équivaut à `X` sous `Γ` », « `X` vraie si `¬G` », « conclusion récrite ». La réserve de M4 sur les choix successifs vaut ici.

« L7 », dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i ; et E1, si rien d'autre ne donne une chose de départ.

## Table des camps

La liste `L` de (r) se lit au commit **6de0cca**, dernier état avant ce brouillon ; l'énoncé propre de chaque ligne compte comme inscrit. À cette date, aucune hypothèse de M5 ne l'était : une route qui en emploie deux est « **à part** » en A et se lit en B. « MÉC » : contrôlé par script sur des modèles finis, par le formalisateur seul ([résultats](resultats.md), « Contrôle mécanique »).

### A. Au commit 6de0cca : ce que servirait l'admission d'un énoncé de M5

| Énoncé admis | Sert | Avec | Contrôle |
|---|---|---|---|
| `¬`Bdep ; `¬`Mdep | `G` | Pr_c et Pc partout, Pn_i | T65 (c), MÉC |
| `¬`H4_L ; `¬`non-H4_L | `G` | rien : chacune affirme un être nécessaire | T62, MÉC pour V |
| H4_P ; non-H4_I | `¬G` | Nht, Préc_f partout | T66 (f), MÉC |
| H4_F | `¬G` | Has ; ou Fdep ; ou Nht et Pt ; ou Nht, Préc_f et Lim_F1c | T66 (g), MÉC |
| Exb, sous Red_D | `G` | rien : par le sens du mot | T70 (a), à la main |
| GB_V, sous Red_E ; non-H4_V, sous Red_E | `G` ; `¬G` | rien : par le sens du mot | T70 (c), à la main |
| Bdep, sous Red_E | `¬G` | rien : elle devient Pr | T70 (c), MÉC |
| Exv, Exb, Exm, Cb, Cm ; Fnd, Dép ; O_T, O_F, O_D, O_N ; Var_f, Var_d ; Bdep, Mdep, Bsc ; Or_B, Or_M ; Tdep ; H4_V, H4_I, H4_S ; non-H4_V, non-H4_P, non-H4_F, non-H4_S ; les limites | aucun trouvé | leurs routes demandent une autre hypothèse de M5, non inscrite à cette date | lecture |

### B. Avec ce brouillon : ce qui s'ajoute

Date de cette table : le commit de ce brouillon.

| Énoncé | Sert | Avec | Contrôle |
|---|---|---|---|
| Fnd ; O_F | `G` | l'une avec l'autre, dans `r`, et Exv | T65 (a), MÉC |
| Var_f | `G` | Exv, Fnd, O_N | T65 (b), MÉC |
| Dép ; O_D | `¬G` | l'une avec l'autre, dans `r`, et Exv | T66 (a), MÉC |
| Var_d | `¬G` | Exv, Dép, O_N | T66 (b), MÉC |
| Exv, donc Exb ou Exm à sa place | **les deux** | lignes ci-dessus | MÉC |
| O_N | **les deux** | avec Var_f et Fnd ; avec Var_d et Dép | MÉC |
| H4_S | `¬G` | O_D ; ou Lim_Tk et Kdep ; ou Lim_Tk, Nht et Pt | T66 (c), (h), MÉC |
| non-H4_S | `¬G` | Exb, Dép | T66 (c), MÉC |
| H4_I | `¬G` | H2_s, Cm | T66 (d), MÉC |
| non-H4_P | `¬G` | H2_s, Cb | T66 (d), MÉC |
| Cm ; Cb | `¬G` | dans l'ordre H4_I, non-H4_P, et H2_s | MÉC |
| H4_V ; Bdep | `¬G` | l'une avec l'autre | T66 (e), MÉC |
| non-H4_V ; Bsc | `¬G` | l'une avec l'autre | T66 (e), MÉC |
| Lim_Tk | `¬G` | H4_S et Kdep | MÉC |
| O_T | aucun trouvé | avec Exv et Fnd, elle n'a pas de modèle (T69) ; sans Fnd, aucune route | lecture |
| Tdep, Or_B, Or_M, Mdep, Lim_BM, Lim_Be, Lim_Me, Lim_Te, Lim_Tv | aucun camp trouvé | Or_B et Or_M : L7 donne déjà `G` sans elles ; Mdep : `¬`Mdep est en A, et Mdep elle-même va avec « tout être nécessaire est mauvais » | lecture |

### C. Mentions, des deux côtés

- **« Entraînée par `¬G` »** : H4_L et non-H4_L, en toute lecture ; O_D ; Dép ; Var_d.
- **« Entraînée par `G` »** : aucune trouvée.
- **« Équivaut à `¬G` sous `Γ` »** : Dép et O_D ensemble, sous Exv ; Dép et Var_d ensemble, sous Exv et O_N ; H4_S sous O_D ; non-H4_S sous Exb et Dép ; H4_I et H2_s ensemble, sous Cm ; non-H4_P et H2_s ensemble, sous Cb ; H4_V sous Bdep ; non-H4_V sous Bsc ; H4_P, non-H4_I sous Nht et Préc_f ; H4_F sous Has, sous Fdep.
- **« Équivaut à `G` sous `Γ` »** : aucune trouvée. T65 (a) et (b) n'ont aucune prémisse que `G` rende vraie.
- **La même, vers un être nécessaire bon** : `¬`Bdep équivaut à GB_V sous Pr_c et Pc partout, Pn_i. **Vers un être nécessaire non bon** : Bdep, O_D, sous `G`, entraînent GN_V, GN_S.

**Le déséquilibre se lit dans les deux sens.** Les routes vers `¬G` reposent sur des énoncés que leur conclusion rend vrais : qui conclut `¬G` doit à Dép et à O_D, ou à H4_L, un appui pris ailleurs que dans `¬G`. Les routes vers `G`, elles, reposent sur Fnd et O_F, que rien, dans M0 à M5, n'appuie et que `G` ne rend pas vraies : modèle 1 où `a` est bon et ne tient à rien, `G` vraie, Fnd fausse. Ni l'un ni l'autre n'est un argument.

**Pour les deux camps** : nier un énoncé que `¬G` rend vrai à vide, c'est affirmer `G`. Le nombre de lignes de chaque table ne mesure rien.

### D. Routes démontrées vers les autres cibles

| Cible | Prémisses | Résultat | Mention |
|---|---|---|---|
| un être nécessaire est bon dans `r` (GB_V) | Exb, Or_B, L7 | T67 (a) | |
| un être nécessaire est mauvais dans `r` (GM_V) | Exm, Or_M, L7 | T67 (a) | |
| Plur | les deux lignes précédentes, Lim_BM dans `r` | T67 (b) | |
| GB_V ; GM_V | `¬`Bdep ; `¬`Mdep ; avec Pr_c et Pc partout, Pn_i | T65 (c) | équivaut à la conclusion |
| GB_V | `G`, Bsc | T67 (g) | |
| GB_S | Exb, Fnd, O_F | T67 (c) | |
| GP_K | Exv, Fnd, O_F, Lim_Tk | T67 (c) | |
| GB_P | `G`, H2_s, Cb | T67 (f) | |
| GB_I | `G`, Nht, Préc_f | T67 (e) | |
| GN_V ; GN_S | `G`, et Bdep ; `G`, et O_D | T67 (d) | |
| GN_P | `G`, Nht, Préc_f | T67 (e) | |
| GN_I | `G`, H2_u, Cm | T67 (f) | |
| un être nécessaire n'est pas innocent | `G`, H2_s, Cm | T67 (f) | |

## Les limites sorties des définitions

Comme en M4-10 (b). Refuser une limite, ici, n'est contredit par rien : pour chacune, le modèle écrit en est témoin.

**Lim_BM.** Dans toute situation, rien n'est à la fois bon et mauvais. **Si tu la nies**, une même chose est les deux. Aucune contradiction : modèle 1, `Bon(a)`, `Mauvais(a)`. Coût épistémique : dire en quoi une chose est bonne et en quoi elle est mauvaise, ce que D38 ne permet pas. **Accepter coûte aussi** : une chose bonne sous un rapport et mauvaise sous un autre n'est pas décrite. Camp : aucun ; employée par la seule route vers Plur.

**Lim_Be, Lim_Me.** Ce qui est bon (mauvais) dans une situation y existe. **Si tu les nies**, une chose absente est bonne, comme on le dit d'un bien à venir. Aucune contradiction : `{a} / ∅`, `Bon(a)` dans `s2`. Coût métaphysique : une valeur sans rien qui la porte. **Accepter coûte aussi** : « ce qui manque ici est un bien » ne s'écrit plus avec `Bon`. Camp : aucun ; aucune preuve ne les emploie, parce que chaque hypothèse parle déjà des choses qui existent.

**Lim_Te.** Dans toute situation, celui à l'attitude de qui une valeur tient y existe. **Si tu la nies**, une valeur tient à un absent, par exemple à un mort. Aucune contradiction : modèle 1, `Tient(a, u)`, `u` hors de tout domaine. Coût métaphysique : l'attitude de personne. **Accepter coûte aussi** : la volonté d'un mort ne donne plus de valeur à rien. Camp : aucun ; Fnd et Dép disent déjà que le sujet existe, et sans cette clause c'est elle qu'il faudrait joindre à T65 (a).

**Lim_Tv.** `Tient(y, x)` suppose que `y` a une valeur. **Si tu la nies**, le mot s'applique sans objet. Aucune contradiction : modèle 1, `Tient(a, a)`. Coût épistémique : le mot perd son sens d'usage. **Accepter coûte aussi** : rien trouvé. Camp : aucun.

**Lim_Tk.** Celui à l'attitude de qui une valeur tient connaît quelque chose, dans cette situation. **Si tu la nies**, une valeur tient à une attitude aveugle. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`, sans connaissance. Coût épistémique : dire ce qu'est approuver sans rien connaître. **Accepter coûte aussi** : une tendance sans connaissance ne peut plus fonder de valeur ; et elle lie « bon », au sens S, à « personnel », au sens K. Camp : `¬G`, avec H4_S et Kdep ; route vers GP_K.

## Qu'il y ait une valeur

**Exv, Exb, Exm.** Dans `r`, une chose a une valeur ; est bonne ; est mauvaise. Exb entraîne Exv ; Exm aussi. **Si tu les nies**, rien n'est bon, rien n'est mauvais. Aucune contradiction : modèles 1 et 2, sans valeur. Contradiction performative : non démontrée. Nier, c'est affirmer, et l'on peut dire qu'affirmer vise le vrai ; mais que viser le vrai soit tenir le vrai pour *bon* au sens de D38 est une prémisse de plus. Coût existentiel, le plus lourd du module : aucun acte, le pire compris, ne serait mauvais. Il ne prouve rien (contrainte 3). Coût épistémique : dire ce que font les jugements de valeur s'ils ne décrivent rien. **Accepter coûte aussi** : un fait de plus, que le socle ne contient pas et dont aucune observation admise n'est le constat, sous la clause M4-2 (a) étendue (M5-8). Camp : les deux, à égalité.

**Cb, Cm.** Dans `r`, un contingent est bon ; est mauvais. **Si tu les nies**, seules des choses inévitables ont une valeur, ou aucune. Aucune contradiction : modèle 1, `Bon(a)`. Coût existentiel : celui d'Exb, d'Exm. **Accepter coûte aussi** : comme Exv, et un contingent en plus. Camp : `¬G`, avec H2_s, et non-H4_P ou H4_I.

## D'où vient la valeur

**Fnd.** Dans toute situation, toute chose qui a une valeur la tient de l'attitude d'une chose qui y existe. **Si tu la nies**, une chose est bonne ou mauvaise sans que personne ne l'approuve ni ne la réprouve : la valeur est un fait dernier. Aucune contradiction : modèle 1, `Bon(a)`, sans `Tient`. Coût métaphysique : un fait de valeur que rien n'explique ; mais M1 admet déjà des faits sans raison. **Accepter coûte aussi** : la valeur n'est jamais indépendante de toute attitude, O_T est exclue dès qu'il y a une valeur (T69) ; et ce qui fait la valeur de l'attitude elle-même reste à dire. Camp : `G`, avec O_F et Exv.

**Dép.** Dans toute situation, s'il existe un être nécessaire, toute chose qui a une valeur la tient de l'attitude d'un être nécessaire. **Si tu la nies**, un être nécessaire existe et une valeur ne tient pas à lui. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : quelque chose, la valeur, n'est pas de lui ; H2 n'en est pas touchée, elle parle de ce qui existe. **Accepter coûte aussi** : si `G`, rien n'est indépendant de lui en valeur, O_D est fausse dès qu'il y a une valeur. Camp : `¬G`, avec O_D et Exv. Entraînée par `¬G`.

**Fnd et Dép ne sont pas la même thèse.** Sous `¬G`, Dép est vraie à vide et Fnd peut être fausse. Sous `G`, Dép entraîne Fnd, et Fnd n'entraîne pas Dép : 𝔑, `Bon(c)`, `Tient(c, c)`.

**Tdep.** Dans toute situation, si la valeur de `y` tient à l'attitude d'une autre chose `x`, `x` est cause de `y`. **Si tu la nies**, on peut donner de la valeur à ce qu'on n'a pas produit. Aucune contradiction : `{a, b}`, sans cause, `Bon(a)`, `Tient(a, b)`. Coût : aucun trouvé. **Accepter coûte aussi** : la valeur d'un être nécessaire ne tient alors qu'à lui, ou à rien (T68) ; et un contingent ne donne de valeur qu'à ses effets. Camp : aucun.

## Lectures d'« objectif », prises comme thèses

**O_T.** D40. **Si tu la nies**, une valeur au moins tient à une attitude. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`. Coût existentiel : une valeur que quelqu'un fait. **Accepter coûte aussi** : le refus de Fnd dès qu'il y a une valeur. Camp : aucun.

**O_F.** D40. **Si tu la nies**, une chose a sa valeur d'un sujet fini, d'un homme ou de plusieurs. Aucune contradiction : `{a} / ∅`, `Bon(a)`, `Tient(a, a)`. Coût existentiel : si tous approuvaient un crime, cela pourrait en faire un bien. Il ne prouve rien. **Accepter coûte aussi** : nos accords, nos goûts et nos promesses ne donnent de valeur à rien, même en partie. Camp : `G`, avec Fnd et Exv.

**O_D.** D40. **Si tu la nies**, un être nécessaire existe et une valeur tient à son attitude. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`. Coût métaphysique : ce qui est bon l'est parce qu'il l'approuve ; s'il approuvait autre chose, autre chose serait bon, à moins que son attitude ne puisse varier (refus de Var_d). **Accepter coûte aussi** : si `G`, il approuve le bien sans le faire. Camp : `¬G`, avec Dép et Exv. Entraînée par `¬G`.

**O_N.** D40. **Si tu la nies**, une même chose est bonne dans une situation et non dans une autre où elle existe. Aucune contradiction : `{a} / {a}`, `Bon(a)` dans `r` seul. Coût épistémique : dire ce qui fait la différence. **Accepter coûte aussi** : aucune chose ne peut devenir, d'une situation à l'autre, meilleure ou pire ; un même homme aurait la même valeur dans toutes ses vies possibles. Camp : les deux, selon ce qu'on y joint.

**Var_f ; Var_d.** Dans toute situation, si la valeur de `y` tient à l'attitude d'une chose finie (Var_d : d'un être nécessaire), il y a une situation où `y` existe et n'a pas la même valeur. **Si tu les nies**, une attitude fixe la valeur et ne pouvait pas être autre. Aucune contradiction : `{a} / ∅` (Var_d : modèle 1), `Bon(a)`, `Tient(a, a)`. Coût métaphysique : une attitude qui ne pouvait pas varier ; pour un être nécessaire, c'est ce que soutient qui dit sa bonté de sa nature. **Accepter coûte aussi** : toute valeur qui tient à une attitude aurait pu être autre, y compris le pire. Camp : Var_f, `G` ; Var_d, `¬G`. Var_d est entraînée par `¬G`.

## La valeur et la cause

**Bdep ; Mdep.** Dans toute situation, ce qui y existe et y est bon (mauvais) a une cause. **Si tu les nies**, une chose bonne (mauvaise) est sans cause. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : une valeur que rien n'a produite avec la chose. **Accepter coûte aussi** : aucun être nécessaire n'est bon (T67 (d)), sans qu'on ait dit pourquoi la valeur demanderait une cause. Camp : Bdep, `¬G`, avec H4_V ; `¬`Bdep et `¬`Mdep, `G`.

**Bsc.** Dans toute situation, ce qui y existe sans cause y est bon. Miroir de Bdep : l'une dit bon ce qui est causé seulement, l'autre dit bon tout ce qui ne l'est pas. **Si tu la nies**, une chose sans cause est neutre ou mauvaise. Aucune contradiction : modèle 1. Coût : aucun trouvé. **Accepter coûte aussi** : la valeur est donnée avec l'absence de cause, sans raison dite ; un fait brut contingent serait bon par cela seul. C'est la prémisse que glisse tout passage de « il existe par soi » à « il est bon ». Camp : `¬G`, avec non-H4_V ; route vers GB_V, avec `G`.

**Or_B ; Or_M.** Dans `r`, toute chose bonne (mauvaise) qui a une cause est reliée, par une suite finie de causes, d'un pas au moins, à une chose bonne (mauvaise). **Si tu les nies**, un bien est né de ce qui n'est pas bon. Aucune contradiction : `{a, b}`, `b → a`, `Bon(a)`. Coût épistémique : dire d'où vient alors la valeur. **Accepter coûte aussi** : la même règle vaut pour le mal, et un être nécessaire serait mauvais dès qu'une chose l'est (T67 (a)) ; qui prend Or_B et refuse Or_M doit une différence entre les deux. Camp : aucun, L7 donnant `G` sans elles.

## H4 et sa contraire

**H4_L.** Tout être nécessaire est Bon_L. **Si tu la nies**, un être nécessaire existe et n'est pas Bon_L : tu affirmes `G`. Aucune contradiction : modèle 1, pour V, P, F, S ; 𝔑, `Mauvais(c)`, pour I. Coût existentiel : un être nécessaire indifférent ou mauvais. **Accepter coûte aussi** : pour V, d'où le sait-on, le bien n'étant pas dans D2 ; pour I, si `G`, le refus de H2_s dès qu'un contingent est mauvais ; pour P et F, qu'il agisse ; pour S, le refus de O_D. Camp : `¬G`, selon la lecture (tables A et B). Entraînée par `¬G`.

**non-H4_L.** Aucun être nécessaire n'est Bon_L. **Si tu la nies**, un être nécessaire bon existe : tu affirmes `G`. Aucune contradiction : modèle 1, `Bon(a)`, pour V. Coût métaphysique : l'être dont tout dépend serait bon, ce qui demande un appui. **Accepter coûte aussi** : dire laquelle des thèses on soutient, « mauvais » ou « sans valeur » (D42) ; « H4 n'est pas démontrée » ne donne pas non-H4. Camp : `¬G`, selon la lecture. Entraînée par `¬G`.
