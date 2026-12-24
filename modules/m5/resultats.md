---
title: "Question de Dieu : M5, résultats"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, resultats]
status: draft
updated: 2026-12-24
---

# Résultats démontrés

Brouillon du formalisateur, 2026-12-24, avant premier tour. Chaque résultat repose sur D38 à D43 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L16 et de T59.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; énoncés et refus aux [hypothèses](hypotheses.md), encodage aux [prémisses](premisses.md). « Sert » a le sens (r).

**La clause M4-2 (a), étendue**, provisoire (M5-8) : aucun énoncé en `Bon`, `Mauvais`, `Tient` n'entre dans une base, ni dans une observation. Tout modèle écrit où un être dit nécessaire porte l'un de ces mots en dépend ; pour les témoins et modèles communs, la mention vaut ici une fois pour toutes. **Si ces mots entraient dans les bases, alors** `Bon(a)` pourrait rendre intelligible que `a` existe, T12 (e) serait à revoir, et avec elle l'équivalence entre « sans cause » et « ne dépend de rien ».

Conventions de M4. `{A} / {B} / {C}` : domaines de `r`, `s2`, `s3` ; `x → y` : « `x` est cause de l'existence de `y` » ; causes et mots écrits pour `r`, sauf mention ; tout ce qui n'est pas dit est vide. `u` est hors de tout domaine. Modèles qui reviennent : **modèle 1**, `{a}` ; **modèle 2**, `{a} / ∅` ; **𝔑**, `{g, c} / {g}`, `g → c`. « L7 » dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i.

## L17. Les mots de M5 n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, étendu ou non aux mots de M4, reste un modèle quand on donne à `Bon`, `Mauvais` et `Tient` des extensions quelconques ; tout énoncé sans ces trois mots garde sa valeur. (b) Un énoncé sans ces mots qui se démontre du socle, de D28 à D43 et de prémisses sans ces mots est vrai dans tout modèle où ces prémisses le sont.

Preuve. RC. (a) Aucune définition ne contraint ces extensions, ni par elles les domaines, la cause ou les mots de M4 ; la clause les tient hors des bases, donc de la dépendance (D19) et de la nécessité (D2). Chaque limite de M5 a la forme « si le mot tient, alors… », ou « jamais les deux » : l'extension vide les respecte toutes. (b) Étendre par des extensions vides ; correction étendue ; puis (a).

Repose sur L15 (même preuve), D2, D19, D38, D39. Niveau : modèle. Statut : DÉMONTRÉ, SOUS la clause M4-2 (a) étendue. Conséquence. Ni D38 à D43, ni les limites, ne donnent `G` ou `¬G`. **Coûte à** qui tirerait `G`, ou `¬G`, du seul sens de « bon », pris au sens de D38.

## L18. Deux transports

Énoncé. (a) Tout résultat de M5 reste démontré quand on échange partout `Bon` et `Mauvais`. (b) Il le reste quand on remplace `Bon`, `Mauvais` et `Tient` par d'autres prédicats de mêmes nombres de places, sur lesquels rien n'est posé de plus.

Preuve. RC. Une démonstration n'emploie de ces mots que leurs définitions, symétriques en `Bon` et `Mauvais`, et les prémisses nommées ; la substitution uniforme, faite aussi dans les prémisses, conserve chaque pas.

Niveau : RC. Conséquence. (a) « Mal objectif, donc `G` » et « mal objectif, donc `¬G` » ont les mêmes prémisses, à l'échange près, que leurs versions en « bon ». (b) Avec « `y` est dû » pour `Bon(y)` et « `x` oblige à `y` » pour `Tient(y, x)`, chaque route devient une route sur l'obligation, avec les mêmes trous. Cela ne dit pas que le bien soit l'obligation (M5-9). **Coûte à** personne.

## T60. Les lectures d'« objectif », entre elles

Énoncé. Dans chaque situation : (a) O_T équivaut à O_F et O_D ensemble. (b) Si `¬G`, O_D est vraie et O_F équivaut à O_T ; si tout ce qui existe est nécessaire, O_F est vraie et O_D équivaut à O_T. (c) O_N et Var_f donnent O_F ; O_N et Var_d donnent O_D. (d) Aucune autre des lectures O_T, O_F, O_D, O_N n'en entraîne une autre.

Preuve. (a) RC. Toute chose de `s` est nécessaire ou finie (B, D39), et un être nécessaire existe dans `s` (D2, D20). (b) (a), et l'absence de l'un des deux genres. (c) RC. Soit `y` de valeur dans `s`, qui tient à l'attitude d'un `x` fini de `s`. Var_f donne `s′` où `y` existe avec une autre valeur, contre O_N. De même pour Var_d. (d) Modèles :

| Vraie | Fausse | Modèle |
|---|---|---|
| O_F, O_N | O_D, O_T | modèle 1, `Bon(a)`, `Tient(a, a)` |
| O_D, O_N | O_F, O_T | 𝔑, `Bon(c)`, `Tient(c, c)` |
| O_T, O_F, O_D | O_N | `{g, c} / {g, c}`, `g → c` dans les deux, `Bon(c)` dans `r` seul |

Niveau : RC ; modèle. Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES O_N et Var_f, O_N et Var_d, chacune dans la forme dite ; (d) DÉMONTRÉ, SOUS la clause M4-2 (a) étendue. Témoins de (c) : sans O_N, `{a} / {a} / ∅` (Var_d : `{a} / {a}`), `Bon(a)`, `Tient(a, a)` dans `r` seul ; sans Var_f, modèle 2, sans Var_d, modèle 1, `Bon(a)`, `Tient(a, a)`. **Coûte à** qui passe de « nos accords n'y changent rien » à « rien n'y change », ou de « vrai partout » à « indépendant ».

## T61. `G` ne décide pas de la valeur

Énoncé. (a) `G` et `¬G` sont chacune compatibles avec chacun des quatre cas : rien n'a de valeur ; il y a un bien et un mal, O_T et O_N vraies ; il y a un bien, il tient à un sujet fini ; le même, « mal » pour « bien ». (b) Soit `Δ` un ensemble d'énoncés sans mot de M5 qui a un modèle où une chose existe dans `r`. `Δ` ne donne ni Exb, ni sa négation ; de même pour Exm, Exv.

Preuve. (a) Modèles :

| Cas | Avec `G` | Avec `¬G` |
|---|---|---|
| rien n'a de valeur | modèle 1 | modèle 2 |
| un bien et un mal, O_T et O_N | `{g, c, d} / {g}`, `g → c`, `g → d`, `Bon(c)`, `Mauvais(d)` | `{a, b} / ∅`, `Bon(a)`, `Mauvais(b)` |
| un bien, qui tient à un sujet fini | 𝔑, `Bon(c)`, `Tient(c, c)` | modèle 2, `Bon(a)`, `Tient(a, a)` |
| un mal, de même | les précédents, par L18 (a) | |

(b) Dans ce modèle, donner à `Bon` l'extension vide, puis celle qui contient tout : `Δ` reste vrai (L17), Exb est fausse, puis vraie.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la clause M4-2 (a) étendue. Conséquence. (b) reprend la piste du moraliste, avec la condition qu'elle demandait : si `Δ` exclut que rien existe, `Δ` donne `¬`Exb, faute de chose. Un modèle a un être nécessaire et une chose mauvaise : les deux ne se contredisent pas à eux seuls. **Coûte à** qui tient que sans Dieu rien n'est mal, et **à** qui tient qu'avec du mal il n'y a pas de Dieu, sans autre prémisse.

## T62. Ce que H4 et sa contraire affirment

Énoncé. Pour chaque lecture `L` : (a) si `¬G`, H4_L et non-H4_L sont vraies ; (b) H4_L et non-H4_L ensemble équivalent à `¬G` ; (c) la négation de H4_L affirme un être nécessaire qui n'est pas Bon_L, celle de non-H4_L équivaut à GB_L ; chacune donne `G` ; (d) sous O_N, H4_V équivaut à « tout être nécessaire est bon dans toute situation ».

Preuve. RC. (a) Aucun être nécessaire : les deux universels sont vrais. (b) Un être nécessaire serait et ne serait pas Bon_L. (c) D42. (d) Un être nécessaire bon dans une situation existe dans toutes (D2) ; par O_N il est bon dans toutes ; l'autre sens est immédiat, une situation au moins étant donnée.

Repose sur D2, D20, D42, forme de T46. Niveau : RC. Statut : (a) à (c) DÉMONTRÉ ; (d) DÉMONTRÉ SOUS HYPOTHÈSES O_N. Témoin de (d), sans O_N : `{a} / {a}`, `Bon(a)` dans `r` seul. Conséquence. Tant que `G` n'est pas donné, défendre H4 n'est pas défendre Dieu, et réfuter H4 n'est pas le réfuter. **Coûte à** qui compte H4, ou sa contraire, comme un pas vers son camp.

## T63. Les lectures de « bon » sont séparées, et séparées de « personnel »

Énoncé. (a) Pour chaque `L`, il y a un modèle où un être nécessaire est Bon_L et n'est bon en aucune autre lecture. (b) Bon_F entraîne Pers_F ; avec Lim_Tk, Bon_S entraîne Pers_K. (c) Un être nécessaire peut être Bon_V et Bon_I sans connaître, choisir ni viser ; il peut connaître et viser sans être bon en aucune lecture. (d) GB_V et GP_K n'entraînent pas qu'un même être soit bon et connaisse ; avec Uniq, si.

Preuve. (a) Modèles, `g` étant l'être nécessaire :

| Lecture seule vraie de `g` | Modèle |
|---|---|
| V | 𝔑, `Bon(g)`, `Mauvais(c)` |
| I | modèle 1 (`g = a`) |
| P | `{g, c, d} / {g}`, `g → c`, `g → d`, `Bon(c)`, `Mauvais(d)` |
| F | `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Vise(g, c, d)` |
| S | `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Tient(d, g)` |

(b) D41 et D32 : Bon_F suppose une chose visée ; Bon_S donne `Tient(y, x)`, et Lim_Tk une chose connue de `x`. (c) Modèle 1, `Bon(a)` ; 𝔑, `Mauvais(c)`, `Connaît(g, g)`, `Vise(g, c, c)`. (d) `{g, c}`, sans cause, `Bon(g)`, `Connaît(c, c)` : deux êtres nécessaires. Avec Uniq, l'être bon et l'être qui connaît sont le même.

Niveau : modèle ; (b), dérivation. Statut : (a), (c) DÉMONTRÉ, SOUS la clause M4-2 (a) étendue ; (b) DÉMONTRÉ, et pour S DÉMONTRÉ SOUS HYPOTHÈSES Lim_Tk ; (d) DÉMONTRÉ, SOUS la clause, et pour le second sens DÉMONTRÉ SOUS HYPOTHÈSES Uniq. Conséquence. « Un Dieu bon et personnel » demande trois choses : GB_L, GP_L, et qu'il s'agisse du même. Toute route de T55 contre H3_F vaut contre H4_F ; toute route contre H3_K, contre H4_S sous Lim_Tk. **Coûte à** qui passe de « il est bon » à « il est quelqu'un », hors du sens F, et **à** qui passe de « il n'est personne » à « il n'est pas bon ».

## T64. Sans mot de M5, « un être nécessaire est bon » ne se démontre pas

Énoncé. Soit `Δ` un ensemble d'énoncés sans mot de M5, mots de M4 permis, qui a un modèle. (a) `Δ` ne donne ni GB_V, ni GB_P, ni GB_F, ni GB_S, ni GN_I. (b) `Δ` ne donne ni GN_V, ni GN_S. (c) `Δ` donne GB_I si et seulement si, dans tout modèle de `Δ`, un être nécessaire n'est cause de rien qui existe, dans aucune situation, même par intermédiaires. (d) `Δ` donne GN_P si et seulement si, dans tout modèle de `Δ`, il y a un être nécessaire et aucun n'est cause de rien ; GN_F, si et seulement s'il y en a un et qu'aucun ne vise.

Preuve. RC, à partir d'un modèle de `Δ` et de L17. (a) Extensions vides : rien n'est bon, donc rien n'est Bon_V, Bon_P, Bon_F ni Bon_S ; rien n'est mauvais, donc tout est Bon_I. (b) `Bon` vraie de tout, `Tient(y, y)` pour tout `y` : tout être nécessaire est Bon_V et Bon_S ; s'il n'y en a pas, GN_V et GN_S sont fausses aussi. (c) Si la condition vaut, cet être est Bon_I quelles que soient les extensions. Sinon, prendre un modèle où tout être nécessaire cause une chose qui existe, et `Mauvais` vraie de tout : aucun n'est Bon_I. (d) De même, avec `Bon` vraie de tout : est Bon_P qui cause une chose, est Bon_F qui vise.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la clause M4-2 (a) étendue. Conséquence. `G`, L7 et H2 ne donnent ni « bon » ni « pas bon », aux sens V et S. Au sens I, un être nécessaire sans effet est innocent faute d'effet : c'est peu, et ce n'est pas être bon au sens V. **Coûte à** tout passage de « il existe par soi » à « il est bon », et de « rien, dans l'idée de nécessaire, ne dit bon » à « il n'est pas bon ».

## T65. De la valeur vers `G`

Énoncé et preuve. RC pour chaque ligne.

**(a)** Exv ; Fnd et O_F dans `r`. *Donc `G`.* 1. Soit `y` de `r` qui a une valeur (Exv). 2. Il la tient de l'attitude d'un `x` qui existe dans `r` (Fnd). 3. `x` n'est pas fini (O_F). 4. `x` est nécessaire (D39, B). `G`. Exb, ou Exm, peut remplacer Exv.

**(b)** Exv ; Fnd et Var_f dans `r` ; O_N. *Donc `G`.* O_F dans `r` par T60 (c), puis (a).

**(c)** `¬`Bdep, Pr_c et Pc partout, Pn_i. *Donc GB_V, donc `G`.* 1. Soit `s` et `y` bon, qui existe et n'a pas de cause dans `s`. 2. `y` n'est pas contingent (Pr_c) : il est inévitable. 3. Si `y` avait une cause `z` dans une situation `t`, `z` existerait dans `t` (Pc), et `y` en dépendrait aussi dans `s` (Pn_i), contre 1. 4. `y` est donc nécessaire (D2, D19, T12 (e)), et bon dans `s`. Avec `¬`Mdep : GM_V, et `G` aussi.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (c), SOUS la clause M4-2 (a) étendue. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Bon(a)`, `Tient(a, a)` | Exv : modèle 2 ; Fnd : modèle 2, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (a), en mal | 𝔑, `Mauvais(c)`, `Tient(c, g)` | les mêmes, `Mauvais` pour `Bon` |
| (b) | modèle 1, `Bon(a)`, `Tient(a, a)` | Exv : modèle 2 ; Fnd : modèle 2, `Bon(a)` ; O_N : `{a} / {a} / ∅`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_f : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (c) | modèle 1, `Bon(a)` | `¬`Bdep : une seule situation, vide (avec E1 en plus, la chaîne `{c1, c2, …} / ∅`, sans valeur) ; Pr_c : modèle 2, `Bon(a)` ; Pc : `{a} / {a}`, `Bon(a)` dans `r`, `u → a` dans `s2` ; Pn_i : `{a, b} / {a, b}`, `Bon(a)` dans `r`, `b → a` dans `s2` (seul GB_V y tombe) |

Pour (c), sans Pn_i, le témoin de `¬G` : `{a, b} / {a, b}`, `b → a` dans `s2`, `a → b` dans `r`, `Bon(a)` dans `r`.

Conséquence. (a) demande ensemble que la valeur vienne d'une attitude et qu'aucune attitude finie n'y suffise. Qui tient la valeur pour un fait dernier refuse Fnd ; qui la tient pour humaine refuse O_F. L'être obtenu est la source d'une valeur : bonne ou mauvaise, la route ne le dit pas. **Coûte à** qui garde une valeur, la fait venir d'une attitude, nie que ce soit la nôtre, et refuse `G`.

## T66. De la valeur vers `□¬G`

Énoncé et preuve. RC pour chaque ligne. Dans chacune, supposer `G`, soit `g` nécessaire ; on obtient une contradiction, donc `¬G`, et `□¬G` par T3d.

**(a)** Exv ; Dép et O_D dans `r`. Soit `y` de valeur (Exv) ; il la tient d'un être nécessaire (Dép), contre O_D.

**(b)** Exv ; Dép et Var_d dans `r` ; O_N. O_D dans `r` par T60 (c), puis (a).

**(c)** H4_S et O_D partout. `g` est Bon_S : dans une situation, une chose bonne tient à lui, contre O_D. **(c′)** non-H4_S, Exb, Dép dans `r`. La chose bonne tient à un être nécessaire, qui est donc Bon_S.

**(d)** H4_I, H2_s dans `r`, Cm. Le contingent mauvais est relié à un être nécessaire par une suite de causes (H2_s) : celui-ci n'est pas Bon_I. **(d′)** non-H4_P, H2_s dans `r`, Cb. De même, il est Bon_P.

**(e)** H4_V, Bdep partout. `g` est bon dans une situation, où il existe ; il y a une cause (Bdep), contre D2. **(e′)** non-H4_V, Bsc dans `r`. `g` n'a pas de cause ; il est bon (Bsc).

**(f)** H4_P, Nht, Préc_f partout. `g` commence une suite de causes ; son premier effet et lui sont dans le temps (Préc_f), contre Nht. **(f′)** non-H4_I, Nht, Préc_f partout. `g` commence une suite vers une chose mauvaise : même fin.

**(g)** H4_F, et l'une de : Has ; Fdep ; Nht et Pt ; Nht, Préc_f et Lim_F1c. `g` vise dans une situation (T63 (b)) : contre Has ; ou il y a une cause (Fdep), contre D2 ; ou il est dans le temps, par Pt, ou parce qu'il y est cause (Lim_F1c, Préc_f), contre Nht.

**(h)** H4_S, Lim_Tk, et l'une de : Kdep ; Nht et Pt. `g` connaît (T63 (b)), et la suite est celle de (g).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin (`G` y est vraie) |
|---|---|---|
| (a) | modèle 2, `Bon(a)` | Exv : modèle 1 ; Dép : modèle 1, `Bon(a)` ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (b) | modèle 2, `Bon(a)` | Exv, Dép : comme (a) ; O_N : `{a} / {a}`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_d : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (c) | modèle 2 | H4_S : modèle 1 ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (c′) | modèle 2, `Bon(a)` | non-H4_S : modèle 1, `Bon(a)`, `Tient(a, a)` ; Exb : modèle 1 ; Dép : modèle 1, `Bon(a)` |
| (d) | modèle 2, `Mauvais(a)` | H4_I : 𝔑, `Mauvais(c)` ; H2_s : `{g, c} / {g}`, sans cause, `Mauvais(c)` ; Cm : modèle 1 |
| (d′) | modèle 2, `Bon(a)` | les mêmes, `Bon` pour `Mauvais` |
| (e) | modèle 2 | H4_V : modèle 1 ; Bdep : modèle 1, `Bon(a)` |
| (e′) | modèle 2, `Bon(a)` | non-H4_V : modèle 1, `Bon(a)` ; Bsc : modèle 1 |
| (f) | modèle 2 | H4_P : modèle 1, `a` hors du temps ; Nht : 𝔑, `Bon(c)`, tout dans le temps, `g` avant `c` ; Préc_f : 𝔑, `Bon(c)`, `g` hors du temps |
| (f′) | modèle 2 | les mêmes, `Mauvais(c)` |
| (g), Has ; Fdep | modèle 2 | H4_F : modèle 1 ; Has, ou Fdep : 𝔑, `Bon(c)`, `Vise(g, c, c)` |
| (g), Nht, Pt | modèle 2 | H4_F : modèle 1, `a` hors du temps ; Nht : 𝔑, `Bon(c)`, `Vise(g, c, c)`, tout dans le temps ; Pt : le même, `g` hors du temps |
| (g), Nht, Préc_f, Lim_F1c | modèle 2 | H4_F, Nht, Préc_f : comme la ligne précédente ; Lim_F1c : modèle 1, `a` hors du temps, `Bon(a)`, `Vise(a, a, a)` |
| (h), Kdep | modèle 2 | H4_S : modèle 1 ; Lim_Tk : modèle 1, `Bon(a)`, `Tient(a, a)` ; Kdep : le même, `Connaît(a, a)` |
| (h), Nht, Pt | modèle 2 | H4_S, Lim_Tk : les mêmes, `a` hors du temps ; Nht : `Bon(a)`, `Tient(a, a)`, `Connaît(a, a)`, `a` dans le temps ; Pt : le même, `a` hors du temps |

Conséquence. (a) est la sœur de T65 (a) : là, la valeur vient d'une attitude et aucune finie n'y suffit ; ici, elle viendrait de Dieu et ne peut pas en venir. (d) est la forme des routes qui partent d'un mal ; (d′), la même, part d'un bien : H4_I tombe sur un mal, non-H4_P sur un bien. (d) ne dit rien d'un être nécessaire mauvais ou neutre. **Coûte à** qui tient `G`, une valeur, qu'elle dépende de Dieu et qu'elle soit indépendante de lui ; **à** qui tient un être nécessaire innocent, cause de tout contingent, et un contingent mauvais.

## T67. Routes vers un être nécessaire bon, ou non bon

Énoncé et preuve. RC pour chaque ligne.

- **(a)** Exb, Or_B, L7 : un être nécessaire est bon dans `r`. L16 (a), `Q` étant `Bon`. Exm, Or_M, L7 : un être nécessaire est mauvais dans `r`.
- **(b)** Exb, Exm, Or_B, Or_M, L7, et Lim_BM dans `r` : Plur. Les deux êtres de (a) sont distincts, rien n'étant bon et mauvais.
- **(c)** Exb ; Fnd et O_F dans `r` : GB_S ; la chose bonne tient à un être nécessaire (T65 (a)). Exv, Fnd, O_F et Lim_Tk dans `r` : GP_K.
- **(d)** `G`, Bdep partout : GN_V. `G`, O_D partout : GN_S. Par T66 (e), (c).
- **(e)** `G`, Nht, Préc_f partout : aucun être nécessaire n'est cause de rien ; donc GN_P et GB_I, et même H4_I.
- **(f)** `G`, H2_s dans `r`, Cm : un être nécessaire n'est pas Bon_I. Avec H2_u : GN_I. `G`, H2_s dans `r`, Cb : GB_P.
- **(g)** `G`, Bsc dans `r` : GB_V, et H4_V. Pour H4_V seule, `G` est superflue.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, `G` comprise là où elle est nommée ; (a), (b), SOUS la clause M4-2 (a) étendue. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Bon(g)`, `Bon(c)` | Exb : modèle 1 ; Or_B : 𝔑, `Bon(c)` ; Pr_c : modèle 2, `Bon(a)` ; Pc : `{a} / {a}`, `Bon(a)`, `u → a` dans `s2` ; (b) : chaîne `{c1, c2, …} / ∅`, `c(n+1) → cn`, tout bon ; Pn_i : `{a, b} / {a, b}`, `Bon(a)`, `b → a` dans `s2` ; choix : aucun modèle écrit |
| (b) | `{g, c}`, sans cause, `Bon(g)`, `Mauvais(c)` | Exb : modèle 1, `Mauvais(a)` ; Exm : modèle 1, `Bon(a)` ; Or_B : 𝔑, `Bon(c)`, `Mauvais(g)` ; Or_M : 𝔑, `Mauvais(c)`, `Bon(g)` ; Lim_BM : modèle 1, `Bon(a)`, `Mauvais(a)` ; Pr_c : `{g, c} / ∅` ; Pc : `{g, c} / {g, c}`, `u → g` dans `s2` ; Pn_i : le même, `c → g` dans `s2` ; (b) : la chaîne, tantôt bonne, tantôt mauvaise ; choix : aucun modèle écrit |
| (c), GB_S | modèle 1, `Bon(a)`, `Tient(a, a)` | Exb : modèle 1 ; Fnd : modèle 1, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (c), GP_K | le même, `Connaît(a, a)` | les mêmes ; Lim_Tk : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (d) | 𝔑, `Bon(c)` ; modèle 1, `Bon(a)` | `G` : modèle 2 ; Bdep : modèle 1, `Bon(a)` ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (e) | modèle 1, `a` hors du temps | `G` : modèle 2 ; Nht, Préc_f : témoins de T66 (f), (f′) |
| (f) | 𝔑, `Mauvais(c)` ; `Bon(c)` pour GB_P | `G` : modèle 2, `Mauvais(a)` ou `Bon(a)` ; H2_s, H2_u : `{g, c} / {g}`, sans cause ; Cm, Cb : modèle 1 |
| (g) | modèle 1, `Bon(a)` | `G` : modèle 2, `Bon(a)` ; Bsc : modèle 1 |

Conséquence. (a) va dans les deux sens : la règle qui fait remonter le bien à sa source y fait remonter le mal ; avec les deux, il y a deux êtres nécessaires, ou un seul, bon et mauvais. **Coûte à** qui prend Or_B sans dire pourquoi il refuse Or_M, ou l'inverse.

## T68. La valeur d'un être nécessaire tient-elle à lui ?

Énoncé. Soit `g` nécessaire, qui a une valeur dans `r`. (a) Un seul des trois cas vaut, dans `r` : (i) elle ne tient à l'attitude de rien qui existe ; (ii) elle tient à la sienne, et peut-être à d'autres ; (iii) elle tient à celle d'autres seulement. (b) Aucun ne contredit `G` ni D2. (c) Chacun contredit une hypothèse nommée :

| Cas | Exclu par | Modèle |
|---|---|---|
| (i) | Fnd ; Dép | modèle 1, `Bon(a)` |
| (ii) | O_D, O_T ; O_N et Var_d ensemble | modèle 1, `Bon(a)`, `Tient(a, a)` |
| (iii), par un être nécessaire | Tdep ; O_D, O_T | `{g, c}`, sans cause, `Bon(g)`, `Tient(g, c)` |
| (iii), par un être fini seulement | Tdep ; O_F, O_T ; Dép | 𝔑, `Bon(g)`, `Tient(g, c)` |

Preuve. (a) Cas exhaustifs et exclusifs. (b) Les modèles de la table ; la dépendance que D2 exclut est pour exister (D19), `Tient` ne parle que de la valeur (D39). (c) (i) : sens de Fnd ; de Dép, `G` étant vraie. (ii) : `g ∈ N` ; et T60 (c). (iii) : par Tdep, `x` serait cause de `g`, contre D2 ; le reste par définition.

Niveau : RC ; modèle. Statut : (a), (c) DÉMONTRÉ ; (b) DÉMONTRÉ, SOUS la clause M4-2 (a) étendue. Conséquence. Le dilemme « le bien est bien parce que Dieu l'approuve, ou Dieu l'approuve parce que c'est bien » n'atteint pas `G` : la première branche nie O_D, la seconde nie Dép. Il ne donne `¬G` qu'à qui tient les deux (T66 (a)). « Il l'approuve par sa nature » refuse Var_d et reste dans le cas (ii) : cela garde O_N, non O_D. **Coûte à** qui, tenant `G` et une valeur, affirme à la fois Dép et O_D ; et **à** qui voit dans le dilemme une réfutation de `G`.

## T69. Ce qui ne tient pas ensemble, que `G` soit vraie ou non

Énoncé. N'ont aucun modèle : (a) Exv, Fnd et O_T dans `r` ; (b) Exv, Fnd, Var_f et Var_d dans `r`, et O_N. (c) Sous `¬G` : Exv, Fnd et O_F dans `r`. (d) Sous `G` : Exv, Dép et O_D dans `r`.

Preuve. RC. (a) La chose de valeur tient à l'attitude d'une chose qui existe, contre O_T. (b) Par T60 (c), (a), O_T vaut dans `r`. (c), (d) T65 (a), T66 (a), contraposés.

Témoins de (a), chaque prémisse retirée : modèle 1 ; modèle 1, `Bon(a)` ; modèle 1, `Bon(a)`, `Tient(a, a)`. Niveau : RC. Conséquence. Un bien indépendant de *toute* attitude est un fait dernier : on ne peut pas l'affirmer et demander à qui il tient. (c) et (d) sont sœurs : chaque camp a trois énoncés dont il doit refuser un. **Coûte à** qui oppose à l'autre camp un bien « sans source » tout en tenant Fnd.

## T70. Ce que rendent vrai les mots réduits

Énoncé. (a) Sous Red_D, Exb donne `G` ; H4_V n'est pas vraie par définition. (b) Sous Red_H, Exb donne une chose finie, et ne donne ni `G` ni `¬G`. (c) Sous Red_E : Exb équivaut à E1 ; H4_V est vraie ; GB_V équivaut à `G` ; non-H4_V, à `¬G` ; Bdep équivaut à « tout ce qui existe a une cause », et donne `¬G` ; Bsc est vraie. (d) Sous Priv, Exv équivaut à E1, et Lim_BM vaut entre choses qui existent ; donc Fnd et O_F dans `r`, avec E1, donnent `G`, et Dép et O_D dans `r`, avec E1, donnent `¬G`. (e) Aucun de ces mots, avec le socle et E1, ne donne `G` ni `¬G`.

Preuve. (a) Une chose bonne est approuvée d'un être nécessaire, qui existe donc. Modèle 1, `Approuve` vide : `G`, et `a` n'est pas bon. (b) Même définition ; 𝔑 avec `Approuve(c, c)`, modèle 2 avec `Approuve(a, a)`. (c) Un être nécessaire existe partout (D2), donc est bon ; s'il n'y en a pas, H4_V est vraie à vide. Bdep : un être nécessaire existerait sans cause. (d) Une chose qui existe est bonne ou ne l'est pas (B) ; puis T65 (a), T66 (a). (e) Modèles 1 et 2, `Approuve` vide.

Niveau : RC ; modèle. Statut : DÉMONTRÉ ; les modèles, SOUS la clause M4-2 (a) étendue à `Approuve`. Conséquence. Sous Red_D, « il y a du bien, donc Dieu existe » est valide, et sa prémisse dit déjà sa conclusion. Sous Red_E, « Dieu est bon » ne dit rien de plus que « Dieu ». **Coûte à** qui passe d'un sens de « bon » à l'autre entre la prémisse et la conclusion (contrainte 5).

## Récapitulation

| Vers | Par une source de la valeur | Par la valeur invariable | Par la cause | Par H4 ou sa contraire |
|---|---|---|---|---|
| `G` | Exv, Fnd, O_F | Exv, Fnd, O_N, Var_f | `¬`Bdep, Pr_c, Pc, Pn_i | leur négation, qui l'affirme |
| `¬G` | Exv, Dép, O_D | Exv, Dép, O_N, Var_d | aucune trouvée sans H4 | T66 (c) à (h) |

Ce que chacun doit : vers `G`, un appui à Fnd et à O_F ; vers `¬G`, un appui à Dép et à O_D qui ne soit pas `¬G` ; les deux, un appui à Exv.

## Pas fragiles, à contrôler d'abord

1. T65 (a), pas 3 et 4 : « non fini » est « nécessaire » par définition ; sous M5-7 (b), on n'a qu'un inévitable.
2. T65 (c), pas 3 : Pc et Pn_i ; et les deux témoins sans Pn_i, le premier contre GB_V, le second contre `G`.
3. T66 (a) : Dép et O_D, vraies à vide sous `¬G`. La route est valide ; sa charge est là.
4. T64 (c), (d) : les deux sens ; un modèle de `Δ` sans être nécessaire rend GB_I fausse.
5. Bon_F : tout ce qui est visé doit être bon dans la situation où il est visé, même si la fin n'y existe pas.
6. T68 : exhaustivité du cas (iii), et ce que « seulement » y veut dire.
7. L18 (b) : ce que l'obligation demanderait de plus que cette forme.
8. T67 (b), sans (b) : la chaîne alternée, à la main.

## Contrôle mécanique

Un contrôle borné n'est pas une preuve. Script du formalisateur (2026-12-24), non versé aux [vérifications](../../annexes/verifications.md), à refaire par le vérificateur.

- **Classes** : toutes les structures d'un ou deux objets et d'une ou deux situations ; puis un tirage au hasard, à trois objets et deux ou trois situations, de 3 000 000 de structures par route, 1 500 000 pour les routes ajoutées ensuite (T66 (g) par Nht, T65 (c) en mal, T67 (e) et (f) en partie). Acyc non imposée ; (b) lue « aucun cycle ».
- **Non exhaustif** à deux objets et deux situations, faute de place : T66 (g), T66 (h) par Nht et Pt, T67 (c) vers GP_K, T63 (b) pour F. Le tirage les couvre en partie.
- **Résultat** : aucun contre-modèle, pour T60 (c), T62 (b) et (d) en V, T63 (b), T65, T66, T67, T68 sous Tdep, T69 (a), (b).
- **Tables** : modèles communs et témoins finis de T65, T66 et T67 évalués un à un ; les modèles de T60 (d), T61 (a), T63 (a), (c), (d) et T68 aussi.
- **À la main seulement** : L17, L18, T64, T70 sauf Bdep sous Red_E ; les choix successifs ; les chaînes infinies.
