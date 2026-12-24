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

Écrits par le formalisateur, corrigés le 2026-12-24 après deux tours, d'après les [verdicts définitifs](debat.md) (corrections D-1 à D-26). Chaque résultat repose sur D38 à D43 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L16 et de T59.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; énoncés et refus aux [hypothèses](hypotheses.md), encodage aux [prémisses](premisses.md). « Sert » a le sens (r). « **À contrôler** » : preuve ou énoncé écrit après le second tour, non encore relu par le vérificateur.

> **Lecture de travail M5-8.** Les résultats de M5 sont écrits pour des bases et des observations où n'entrent ni `Bon`, ni `Mauvais`, ni `Tient`. Cette limite porte sur les résultats écrits, non sur ce que le journal admet : un énoncé atomique en `Bon` ou en `Mauvais`, ou sa négation, reste admissible à la lettre des l. 74 et 104. Pour `Tient`, qui est une relation, la question est celle de M4-2. À ce jour aucun tel énoncé n'est enregistré, et aucun critère d'enregistrement n'est écrit. Tout résultat qui emploie cette limite porte « SOUS la lecture de travail M5-8 » et dit ce qu'il devient si un tel énoncé entre dans une observation, puis dans une base. Elle n'est opposable à aucun membre, et cesse dès que l'utilisateur a répondu.

Ce que deviennent ces résultats, sous « **Si M5-8 change** ». *Dans une observation* : une observation n'ajoute qu'une prémisse établie, sous réserve ; aucune preuve ne change. *Dans une base* : `Bon(a)` pourrait rendre intelligible que `a` existe ; T12 (e), et avec elle l'équivalence entre « sans cause » et « ne dépend de rien », seraient à revoir. `Bon` et `Mauvais` seuls ne donneraient qu'une raison de soi. Si `Tient` entrait dans les bases, alors, avec Lim_Te, ou avec Lim_Tv et Lim_Be, un énoncé de valeur donnerait à une chose une raison d'exister en une autre. Il en va de même dès qu'une de ces limites est admise au socle.

Conventions de M4. `{A} / {B} / {C}` : domaines de `r`, `s2`, `s3` ; `x → y` : « `x` est cause de l'existence de `y` » ; causes et mots écrits pour `r`, sauf mention ; tout ce qui n'est pas dit est vide. `u` est hors de tout domaine. Modèles qui reviennent : **modèle 1**, `{a}` ; **modèle 2**, `{a} / ∅` ; **𝔑**, `{g, c} / {g}`, `g → c`. « L7 » dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i. « Le lot » : Pr_c et Pc partout, Pn_i. « La chaîne » : `{c1, c2, …} / ∅`, `c(n+1) → cn`.

## L17. Les mots de M5 n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, étendu ou non aux mots de M4, reste un modèle quand on donne à `Bon`, `Mauvais` et `Tient` des extensions quelconques ; tout énoncé sans ces trois mots garde sa valeur. (b) Un énoncé sans ces mots qui se démontre du socle, de D28 à D42 et de prémisses sans ces mots est vrai dans tout modèle où ces prémisses le sont.

Preuve. RC. (a) Aucune définition ne contraint ces extensions, ni par elles les domaines, la cause ou les mots de M4 ; la lecture de travail les tient hors des bases, donc de la dépendance (D19) et de la nécessité (D2). Chaque limite de M5 a la forme « si le mot tient, alors… », ou « jamais les deux » : l'extension vide les respecte toutes. (b) Étendre par des extensions vides ; correction étendue ; puis (a). D43 remplace `Bon` ou `Mauvais` par un mot défini, dont l'extension est fixée et peut ne pas être vide ; une définition explicite n'ajoute aucun énoncé sans ce mot.

Repose sur L15 (même preuve), D2, D19, D38, D39. Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail M5-8. Si M5-8 change : dans une observation, inchangé ; dans une base, (a) est à revoir, les extensions touchant alors la dépendance. Conséquence. Ni D38 à D43, ni les limites, ne donnent `G` ou `¬G`. **Coûte à** qui tirerait `G`, ou `¬G`, du seul sens de « bon », pris au sens de D38.

## L18. Deux transports

Énoncé. (a) Tout résultat de M5 reste démontré quand on échange partout `Bon` et `Mauvais`. (b) Il le reste quand on remplace `Bon`, `Mauvais` et `Tient` par d'autres prédicats de mêmes nombres de places, sur lesquels rien n'est posé de plus.

Preuve. RC. Une démonstration n'emploie de ces mots que leurs définitions et les prémisses nommées ; la substitution uniforme, faite aussi dans les prémisses, dans D41 et dans D43, conserve chaque pas.

Niveau : RC. Conséquence. (a) « Mal objectif, donc `G` » et « mal objectif, donc `¬G` » ont les mêmes prémisses, à l'échange près, que leurs versions en « bon ». (b) Avec « `y` est dû » pour `Bon(y)`, « `x` oblige à `y` » pour `Tient(y, x)`, et un mot pour `Mauvais(y)`, par exemple « `y` est interdit », là où une route l'emploie, chaque route devient une route de même forme sur l'obligation ; ce que valent ses prémisses, une fois traduites, est à examiner à part (M7). « `y` est dû » suppose que `y` existe. Cela ne dit pas que le bien soit l'obligation (M5-9). **Coûte à** personne.

## T60. Les lectures d'« objectif », entre elles

Énoncé. Dans chaque situation : (a) O_T équivaut à O_F et O_D ensemble. (b) Si `¬G`, O_D est vraie et O_F équivaut à O_T ; si tout ce qui existe est nécessaire, O_F est vraie et O_D équivaut à O_T. (c) O_N et Var_f donnent O_F ; O_N et Var_d donnent O_D. (d) Aucune autre des lectures O_T, O_F, O_D, O_N n'en entraîne une autre.

Preuve. (a) RC. Toute chose de `s` est nécessaire ou non nécessaire (B, D39), et un être nécessaire existe dans `s` (D2, D20). (b) (a), et l'absence de l'un des deux genres. (c) RC. Soit `y` de valeur dans `s`, qui tient à l'attitude d'un `x` non nécessaire de `s`. Var_f donne `s′` où `y` existe avec une autre valeur, contre O_N. De même pour Var_d. (d) Modèles :

| Vraie | Fausse | Modèle |
|---|---|---|
| O_F, O_N | O_D, O_T | modèle 1, `Bon(a)`, `Tient(a, a)` |
| O_D, O_N | O_F, O_T | 𝔑, `Bon(c)`, `Tient(c, c)` |
| O_T, O_F, O_D | O_N | `{g, c} / {g, c}`, `g → c` dans les deux, `Bon(c)` dans `r` seul |

Niveau : RC ; modèle. Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES O_N et Var_f, O_N et Var_d, chacune dans la forme dite ; (d) DÉMONTRÉ, SOUS la lecture de travail M5-8. Si M5-8 change : dans une observation, inchangé ; dans une base, seul un modèle de (d) où un être nécessaire porte ces mots est à revoir. Témoins de (c) : sans O_N, `{a} / {a} / ∅` (Var_d : `{a} / {a}`), `Bon(a)`, `Tient(a, a)` dans `r` seul ; sans Var_f, modèle 2, sans Var_d, modèle 1, `Bon(a)`, `Tient(a, a)`.

Conséquence. Sous O_N, Var_f équivaut à O_F, et Var_d à O_D, à portée égale. O_N et Var_f se contredisent sur toute valeur qui tient à un être non nécessaire : la charge de O_F est passée dans Var_f. De même pour O_D et Var_d. **Coûte à** qui passe de « nos accords n'y changent rien » (O_H) à O_F, ou de O_F à O_T, ou de « vrai partout » à « indépendant ».

## T61. `G` ne décide pas de la valeur

Énoncé. (a) `G` et `¬G` sont chacune compatibles avec chacun des quatre cas : rien n'a de valeur ; il y a un bien et un mal, O_T et O_N vraies ; il y a un bien, il tient à un sujet non nécessaire ; le même, « mal » pour « bien ». (b) Soit `Δ` un ensemble d'énoncés sans mot de M5 qui a un modèle où une chose existe dans `r`. `Δ` ne donne ni Exb, ni sa négation ; de même pour Exm, Exv.

Preuve. (a) Modèles :

| Cas | Avec `G` | Avec `¬G` |
|---|---|---|
| rien n'a de valeur | modèle 1 | modèle 2 |
| un bien et un mal, O_T et O_N | `{g, c, d} / {g}`, `g → c`, `g → d`, `Bon(c)`, `Mauvais(d)` | `{a, b} / ∅`, `Bon(a)`, `Mauvais(b)` |
| un bien, qui tient à un sujet non nécessaire | 𝔑, `Bon(c)`, `Tient(c, c)` | modèle 2, `Bon(a)`, `Tient(a, a)` |
| un mal, de même | les précédents, par L18 (a) | |

(b) Dans ce modèle, donner à `Bon` l'extension vide, puis celle qui contient tout : `Δ` reste vrai (L17), Exb est fausse, puis vraie.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail M5-8. Si M5-8 change : une observation de valeur donnerait Exb ou Exm, mais ne serait pas un énoncé de `Δ` ; dans une base, (b) est à revoir par L17. Conséquence. (b) reprend la piste du moraliste, avec la condition qu'elle demandait : si `Δ` exclut qu'une chose existe dans `r`, `Δ` donne `¬`Exb, faute de chose. Un modèle a un être nécessaire et une chose mauvaise : les deux ne se contredisent pas à eux seuls. **Coûte à** qui tient que sans Dieu rien n'est mal, et **à** qui tient qu'avec du mal il n'y a pas de Dieu, sans autre prémisse.

## T62. Ce que H4 et sa contraire affirment

Énoncé. Pour chaque lecture `L` : (a) si `¬G`, H4_L et non-H4_L sont vraies ; (b) H4_L et non-H4_L ensemble équivalent à `¬G` ; (c) la négation de H4_L affirme un être nécessaire qui n'est pas Bon_L, celle de non-H4_L équivaut à GB_L ; chacune donne `G` ; (d) sous O_Nd, H4_V équivaut à « tout être nécessaire est bon dans toute situation ».

Preuve. RC. (a) Aucun être nécessaire : les deux universels sont vrais. (b) Un être nécessaire serait et ne serait pas Bon_L. (c) D42. (d) Un être nécessaire bon dans une situation existe dans toutes (D2) ; par O_Nd il est bon dans toutes ; l'autre sens est immédiat, une situation au moins étant donnée.

Repose sur D2, D20, D42, forme de T46. Niveau : RC. Statut : (a) à (c) DÉMONTRÉ ; (d) DÉMONTRÉ SOUS HYPOTHÈSES O_Nd, plus faible que O_N (à contrôler). Témoin de (d), sans O_Nd : `{a} / {a}`, `Bon(a)` dans `r` seul. Conséquence. Tant que `G` n'est pas donné, défendre H4 n'est pas défendre Dieu ; et réfuter H4_L, c'est affirmer `G` ((c)) : qui tient `¬G` ne peut pas nier H4, il ne peut que la dire vraie à vide. De même pour non-H4_L. **Coûte à** qui compte H4, ou sa contraire, comme un pas vers son camp.

## T63. Les lectures de « bon » sont séparées, et séparées de « personnel »

Énoncé. (a) Pour chaque `L`, il y a un modèle où un être nécessaire est Bon_L et n'est bon en aucune autre lecture. (b) Dit d'un être nécessaire, Bon_F entraîne Pers_F ; d'une chose quelconque, avec Lim_F1e ; avec Lim_Tk, Bon_S entraîne Pers_K. (c) Un être nécessaire peut être à la fois Bon_V, Bon_I, Bon_P et, si Lim_Tk est refusée, Bon_S, sans connaître, choisir ni viser ; il peut connaître et viser sans être bon en aucune lecture. (d) GB_V et GP_K n'entraînent pas qu'un même être soit bon et connaisse ; avec Uniq, si. (e) Un être nécessaire Bon_C est Pers_C ; T55 (b), (c), (f), (g) et (i), contre H3_C, valent contre H4_C ; non (h).

Preuve. (a) Modèles, `g` étant l'être nécessaire :

| Lecture seule vraie de `g` | Modèle |
|---|---|
| V | 𝔑, `Bon(g)`, `Mauvais(c)` |
| I | modèle 1 (`g = a`) |
| P | `{g, c, d} / {g}`, `g → c`, `g → d`, `Bon(c)`, `Mauvais(d)` |
| F | `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Vise(g, c, d)` |
| S | `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Tient(d, g)` |
| C | `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Choisit(g, d)` ; Lim_C1c y est fausse, et avec elle C donne P (à contrôler) |

V, I, P, F et S vraies sans C : 𝔑, `Bon(g)`, `Bon(c)`, `Tient(c, g)`, `Vise(g, c, c)` (à contrôler).

(b) D41 et D32 : Bon_F suppose une chose visée ; Bon_S donne `Tient(y, x)`, et Lim_Tk une chose connue de `x`. (c) 𝔑, `Bon(g)`, `Bon(c)`, `Tient(c, g)` ; 𝔑, `Mauvais(c)`, `Connaît(g, g)`, `Vise(g, c, c)`. (d) `{g, c}`, sans cause, `Bon(g)`, `Connaît(c, c)` : deux êtres nécessaires. Avec Uniq, l'être bon et l'être qui connaît sont le même. (e) D41 et D32 : Bon_C suppose une chose choisie par `x`, qui existe partout (D2). H4_C donne donc H3_C, et les routes contre H3_C passent, sauf (h), qui demande un choix dans toute situation : 𝔑, `Bon(c)`, `Choisit(g, c)` dans `r`. À contrôler.

Niveau : modèle ; (b), (e), dérivation. Statut : (a), (c) DÉMONTRÉ, SOUS la lecture de travail M5-8 ; (b) DÉMONTRÉ, et pour F, dit d'une chose quelconque, DÉMONTRÉ SOUS HYPOTHÈSES Lim_F1e, et pour S DÉMONTRÉ SOUS HYPOTHÈSES Lim_Tk ; (d) DÉMONTRÉ, SOUS la lecture de travail M5-8, et pour le second sens DÉMONTRÉ SOUS HYPOTHÈSES Uniq ; (e) à contrôler, chaque route gardant ses hypothèses de T55. Si M5-8 change : dans une observation, inchangé ; dans une base, les modèles de (a), (c), (d) où un être nécessaire porte ces mots sont à revoir.

Conséquence. « Un Dieu bon et personnel » demande trois choses : GB_L, GP_L, et qu'il s'agisse du même. Toute route de T55 contre H3_F vaut contre H4_F ; toute route contre H3_K, contre H4_S sous Lim_Tk. H4, hors des sens F et C, n'entraîne donc H3 qu'avec une prémisse de plus. **Coûte à** qui passe de « il est bon » à « il est quelqu'un », hors des sens F et C, et **à** qui passe de « il n'est personne » à « il n'est pas bon ».

## T64. Sans mot de M5, « un être nécessaire est bon » ne se démontre pas

Énoncé. Soit `Δ` un ensemble d'énoncés sans mot de M5, mots de M4 permis, qui a un modèle. (a) `Δ` ne donne ni GB_V, ni GB_P, ni GB_F, ni GB_S, ni GB_C, ni GN_I. (b) `Δ` ne donne ni GN_V, ni GN_S. (c) `Δ` donne GB_I si et seulement si, dans tout modèle de `Δ`, un être nécessaire n'est cause de rien qui existe, dans aucune situation, même par intermédiaires. (d) `Δ` donne GN_P si et seulement si, dans tout modèle de `Δ`, il y a un être nécessaire et aucun n'est cause de rien ; GN_F, si et seulement s'il y en a un et qu'aucun ne vise.

Preuve. RC, à partir d'un modèle de `Δ` et de L17. (a) Extensions vides : rien n'est bon, donc rien n'est Bon_V, Bon_P, Bon_F, Bon_S ni Bon_C ; rien n'est mauvais, donc tout est Bon_I. (b) `Bon` vraie de tout, `Mauvais` de rien, `Tient(y, y)` pour tout `y` : tout être nécessaire est Bon_V et Bon_S ; s'il n'y en a pas, GN_V et GN_S sont fausses aussi. (c) Si la condition vaut, cet être est Bon_I quelles que soient les extensions. Sinon, prendre un modèle où tout être nécessaire cause une chose qui existe, et `Mauvais` vraie de tout : aucun n'est Bon_I. (d) De même, avec `Bon` vraie de tout, choses absentes comprises : est Bon_P qui cause une chose, est Bon_F qui vise.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail M5-8 ; GB_C, et « `Mauvais` de rien » en (b), à contrôler. Si M5-8 change : dans une observation, un énoncé de valeur n'est pas dans `Δ`, inchangé ; dans une base, à revoir par L17. Conséquence. `G`, L7 et H2 ne donnent ni « bon » ni « pas bon », aux sens V et S. Au sens I, un être nécessaire sans effet n'a pas d'effet mauvais, faute d'effet : c'est peu, et ce n'est pas être bon au sens V. **Coûte à** tout passage de « il existe par soi » à « il est bon », et de « rien, dans l'idée de nécessaire, ne dit bon » à « il n'est pas bon ».

## T65. De la valeur vers `G`

Énoncé et preuve. RC pour chaque ligne. Les routes (a′), (b′), (d), (e) et (f) ont été ajoutées après le premier tour ; leurs auteurs sont nommés.

**(a)** Exv ; Fnd et O_F dans `r`. *Donc `G`.* 1. Soit `y` de `r` qui a une valeur (Exv). 2. Il la tient de l'attitude d'un `x` qui existe dans `r` (Fnd). 3. `x` n'est pas non nécessaire (O_F). 4. `x` est nécessaire (D39, B). `G`. Exb, ou Exm, peut remplacer Exv.

**(a′)** Exv ; Dép_F et O_F dans `r`. *Donc `G`.* Supposer `¬G`. Soit `y` de valeur (Exv) ; il la tient de l'attitude d'une chose non nécessaire qui existe (Dép_F), contre O_F. Dép_F est entraînée par `G`. Fnd dans `r` entraîne Dép_F, non l'inverse. Théiste, sceptique.

**(b)** Exv ; Fnd et Var_f dans `r` ; O_N. *Donc `G`.* O_F dans `r` par T60 (c), puis (a). **(b′)** Exv ; Dép_F et Var_f dans `r` ; O_N. De même, puis (a′). Théiste, sceptique.

**(c)** `¬`Bdep, Pr_c et Pc partout, Pn_i. *Donc GB_V, donc `G`.* 1. Soit `s` et `y` bon, qui existe et n'a pas de cause dans `s`. 2. `y` n'est pas contingent (Pr_c) : il est inévitable. 3. Si `y` avait une cause `z` dans une situation `t`, `z` existerait dans `t` (Pc), et `y` en dépendrait aussi dans `s` (Pn_i), contre 1. 4. `y` est donc nécessaire (D2, D19, T12 (e)), et bon dans `s`. Avec `¬`Mdep : GM_V, et `G` aussi.

**(d)** Exm, SG. *Donc `G`.* Une chose existe et est mauvaise ; SG, contraposée, donne un être nécessaire. SG est entraînée par `G`. Moraliste.

**(e)** Exb, Pr_cB, Or_B, Pc partout, (b), choix successifs, Pn_i. *Donc GB_V, donc `G`*, sans Pr_c. Partir d'un bien (Exb) ; tant qu'il a une cause, remonter à un bien (Or_B, choix successifs) ; (b) arrête la suite sur un bien sans cause ; Pr_cB le dit inévitable ; Pc et Pn_i, nécessaire, comme en (c). Pc dans `r` ne suffit pas. **En mal** : Exm, Pr_cM, Or_M, et les autres ; donc GM_V. Sceptique.

**(f)** IF ; Fnd dans `r`. *Donc `G`.* La valeur que donne IF tient à une chose qui existe (Fnd), qui n'est pas non nécessaire (IF). Moraliste.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (c), (e), SOUS la lecture de travail M5-8. Si M5-8 change : dans une observation, Exv, Exb ou Exm pourrait être établie, sans changer une preuve ; dans une base, (c) et (e) sont à revoir, par T12 (e). Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Bon(a)`, `Tient(a, a)` | Exv : modèle 2 ; Fnd : modèle 2, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (a), en mal | 𝔑, `Mauvais(c)`, `Tient(c, g)` | les mêmes, `Mauvais` pour `Bon` |
| (a′) | modèle 1, `Bon(a)`, `Tient` vide | Exv : modèle 2 ; Dép_F : modèle 2, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (b) | modèle 1, `Bon(a)`, `Tient(a, a)` | Exv : modèle 2 ; Fnd : modèle 2, `Bon(a)` ; O_N : `{a} / {a} / ∅`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_f : modèle 2, `Bon(a)`, `Tient(a, a)` |
| (b′) | modèle 1, `Bon(a)` | ceux de (b), Dép_F à la place de Fnd |
| (c) | modèle 1, `Bon(a)` | `¬`Bdep : une seule situation, vide (avec E1 en plus, la chaîne, sans valeur) ; Pr_c : modèle 2, `Bon(a)` ; Pc : `{a} / {a}`, `Bon(a)` dans `r`, `u → a` dans `s2` ; Pn_i : `{a, b} / {a, b}`, `Bon(a)` dans `r`, `b → a` dans `s2` (seul GB_V y tombe) |
| (d) | 𝔑, `Mauvais(c)` | Exm : modèle 2 ; SG : modèle 2, `Mauvais(a)` |
| (e) | 𝔑, `Bon(g)`, `Bon(c)` | Exb : modèle 2 ; Pr_cB : modèle 2, `Bon(a)` ; Or_B : `{c, d} / ∅`, `d → c`, `Bon(c)` ; Pc : `{a} / {a}`, `Bon(a)` dans `r`, `u → a` dans `s2` ; Pn_i : `{a, b} / {a, b}`, `a → b` dans `r`, `b → a` dans `s2`, `Bon(a)` dans `r` ; (b) : la chaîne, toute bonne ; choix : aucun modèle écrit |
| (f) | modèle 1, `Bon(a)`, `Tient(a, a)` | IF : modèle 2, `Bon(a)`, `Tient(a, a)` ; Fnd : modèle 2, `Bon(a)` |

Pour (c), sans Pn_i, le témoin de `¬G` : `{a, b} / {a, b}`, `b → a` dans `s2`, `a → b` dans `r`, `Bon(a)` dans `r`.

**La paire Dép_F et Dép.** Trois remarques (à contrôler).

- **O_F′** : s'il n'existe aucun être nécessaire, aucune chose de `r` ne tient sa valeur de l'attitude d'une chose non nécessaire. Obtenue d'O_F en ajoutant une condition ; vraie si `G` ; elle suffit à (a′).
- **Dép°** : dans toute situation, s'il existe un être nécessaire, toute chose qui a une valeur la tient de l'attitude d'une chose qui y existe. Plus faible que Dép : 𝔑, `Bon(c)`, `Tient(c, c)`. Alors Exv, O_T et Dép_F donnent `G` ; Exv, O_T et Dép° donnent `¬G`. Témoins, vers `G`, modèle commun modèle 1, `Bon(a)` : Exv, modèle 2 ; O_T, modèle 2, `Bon(a)`, `Tient(a, a)` ; Dép_F, modèle 2, `Bon(a)`. Vers `¬G`, modèle commun modèle 2, `Bon(a)` : Exv, modèle 1 ; O_T, modèle 1, `Bon(a)`, `Tient(a, a)` ; Dép°, modèle 1, `Bon(a)`. Dans chacune des deux, une prémisse et une seule est vraie si la conclusion l'est.
- **Prix** : O_F suffit avec Dép_F, O_D ne suffit pas avec Dép° : 𝔑, `Bon(c)`, `Tient(c, c)`. Le signe de l'écart change avec l'écriture : c'est ce qui interdit d'en tirer un poids.

**Sous M5-7 (b).** Si O_F se lit « d'aucune chose contingente », Exv et Fnd ne donnent qu'un inévitable ; puis `G`, avec Pn_i, Pc partout et (b_L4), par L4.

**Le mot moral, effacé.** La mention vaut des prémisses telles qu'inscrites. En (c), pour `G`, le mot moral ne sert ici qu'à passer à un énoncé sur la cause ; pour GB_V, il travaille.

Conséquence. (a) demande ensemble que la valeur vienne d'une attitude et qu'aucune attitude d'une chose non nécessaire n'y suffise. Qui tient que la valeur ne vient d'aucune attitude refuse Fnd ; qui la tient pour humaine refuse O_F. L'être obtenu est la source d'une valeur : bonne ou mauvaise, la route ne le dit pas. Rien ne dit qu'il connaisse, choisisse ou vise ; pour « connaît », il faut Lim_Tk (T67 (c)). Exv, Exb ou Exm pourrait être établie sous M5-8 (b) ; (a) et (b) perdraient cette prémisse. **Coûte à** qui garde une valeur, la fait venir d'une attitude, nie que ce soit celle d'une chose non nécessaire, et refuse `G`.

## T66. De la valeur vers `□¬G`

Énoncé et preuve. RC pour chaque ligne. Dans chacune, supposer `G`, soit `g` nécessaire ; on obtient une contradiction, donc `¬G`, et `□¬G` par T3d. Les routes (i) à (p) ont été ajoutées après le premier tour ; leurs auteurs sont nommés.

**(a)** Exv ; Dép et O_D dans `r`. Soit `y` de valeur (Exv) ; il la tient d'un être nécessaire (Dép), contre O_D.

**(b)** Exv ; Dép et Var_d dans `r` ; O_N. O_D dans `r` par T60 (c), puis (a).

**(c)** H4_S et O_D partout. `g` est Bon_S : dans une situation, une chose bonne tient à lui, contre O_D. Réciproquement, `¬G` donne les deux : c'est `¬G` récrite ; (c) n'est pas comptée parmi les routes informatives. **(c′)** non-H4_S, Exb, Dép et Lim_BM dans `r`. Une chose est bonne (Exb), et non mauvaise (Lim_BM) ; elle tient à un être nécessaire (Dép), qui est donc Bon_S. Lim_BM est demandée par la lecture S, « bonne, et non mauvaise » (D41) : à contrôler.

**(d)** H4_I, H2_s dans `r`, Cm. Le contingent mauvais est relié à un être nécessaire par une suite de causes (H2_s) : celui-ci a un effet mauvais, il n'est pas Bon_I. **(d′)** non-H4_P, H2_s dans `r`, Cb. De même, il est Bon_P. Avec H4 lue au sens I_d, il faut H2_d dans `r` ; H2_s n'y suffit pas : `{g, c, d} / {g}`, `g → c → d`, `Mauvais(d)`.

**(e)** H4_V, Bdep partout. `g` est bon dans une situation, où il existe ; il y a une cause (Bdep), contre D2. **(e′)** non-H4_V, Bsc dans `r`. `g` n'a pas de cause ; il est bon (Bsc).

**(f)** H4_P, Nht, Préc_f partout. `g` commence une suite de causes ; son premier effet et lui sont dans le temps (Préc_f), contre Nht. **(f′)** non-H4_I, Nht, Préc_f partout. `g` commence une suite vers une chose mauvaise : même fin.

**(g)** H4_F, et l'une de : Has ; Fdep ; Nht et Pt ; Nht, Préc_f et Lim_F1c. `g` vise dans une situation (T63 (b)) : contre Has, lue « `Vise` n'est vrai de rien, dans aucune situation » ; lue des seules choses qui existent, il faut lui joindre Lim_F1c ; ou il y a une cause (Fdep), contre D2 ; ou il est dans le temps, par Pt, ou parce qu'il y est cause (Lim_F1c, Préc_f), contre Nht.

**(h)** H4_S, Lim_Tk, et l'une de : Kdep ; Nht et Pt. `g` connaît (T63 (b)), et la suite est celle de (g). Avec Lim_Tp seule, (h) par Kdep tombe : modèle 1, `Bon(a)`, `Tient(a, a)`, `Vise(a, a, a)`, sans connaissance ; (h) par Nht et Pt tient, Pt couvrant « connaît », « choisit » et « vise » (à la main, à contrôler).

**(i)** Bdep et Bsc dans `r`. `g` n'a pas de cause (D2) ; il est bon (Bsc) ; il a donc une cause (Bdep). Les deux ensemble équivalent à « toute chose qui existe a une cause » ; la valeur n'y fait rien. Naturaliste.

**(j)** H4_V ; Fnd, O_D et Tdep partout. `g` est bon dans `s` ; il tient sa valeur d'un `x` qui existe (Fnd), non nécessaire (O_D), donc autre que `g` ; `x` est cause de `g` (Tdep), contre D2. Naturaliste.

**(k)** Exm, AG. Une chose existe et est mauvaise ; AG, contraposée, exclut un être nécessaire. AG est entraînée par `¬G`. Moraliste.

**(l)** Uval, Bdep et Mdep dans `r`. `g` a une valeur (Uval), donc une cause (Bdep ou Mdep), contre D2. Les trois donnent Pr dans `r`. Sceptique.

**(m)** ID ; Dép dans `r`. La valeur que donne ID tient à un être nécessaire (Dép), contre ID. Moraliste.

**(n)** Exv ; non-H3_K ; Dép et Lim_Tk dans `r`. non-H3_K et Lim_Tk donnent O_D dans `r`, puis (a). Dép et non-H3_K sont entraînées par `¬G`. Avec Lim_Tp à la place de Lim_Tk, (n) tombe, même modèle qu'en (h) ; elle tient si l'on y joint non-H3_C et non-H3_F (à la main, à contrôler). Nécessitariste.

**(o)** H4_V ; Fnd_f et Tdep partout. `g` est bon dans `s` ; il tient sa valeur d'un `x` non nécessaire (Fnd_f), donc autre que `g`, donc cause de `g` (Tdep), contre D2. Naturaliste.

**(p)** HM_V ; Mdep partout. Sœur de (e). HM_V est entraînée par `¬G`. Sceptique.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin (`G` y est vraie) |
|---|---|---|
| (a) | modèle 2, `Bon(a)` | Exv : modèle 1 ; Dép : modèle 1, `Bon(a)` ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (b) | modèle 2, `Bon(a)` | Exv, Dép : comme (a) ; O_N : `{a} / {a}`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_d : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (c) | modèle 2 | H4_S : modèle 1 ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (c′) | modèle 2, `Bon(a)` | non-H4_S : modèle 1, `Bon(a)`, `Tient(a, a)` ; Exb : modèle 1 ; Dép : modèle 1, `Bon(a)` ; Lim_BM : modèle 1, `Bon(a)`, `Mauvais(a)`, `Tient(a, a)` (à contrôler) |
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
| (i) | modèle 2, `u → a` | Bdep : modèle 1, `Bon(a)` ; Bsc : modèle 1 |
| (j) | modèle 2 | H4_V : modèle 1 ; Fnd : modèle 1, `Bon(a)` ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` ; Tdep : 𝔑, `Bon(g)`, `Tient(g, c)` |
| (k) | modèle 2, `Mauvais(a)` | Exm : modèle 1 ; AG : 𝔑, `Mauvais(c)` |
| (l) | `{a} / ∅`, `u → a`, `Bon(a)` ; sous Pc, une chaîne infinie toute bonne ; aucun avec E1, Pc et (b) (T19) | Uval : 𝔑, `Bon(c)` ; Bdep : modèle 1, `Bon(a)` ; Mdep : modèle 1, `Mauvais(a)` |
| (m) | modèle 2, `Bon(a)` | ID : modèle 1, `Bon(a)`, `Tient(a, a)` ; Dép : modèle 1, `Bon(a)` |
| (n) | modèle 2, `Bon(a)` | Exv : modèle 1 ; Dép : modèle 1, `Bon(a)` ; non-H3_K : modèle 1, `Bon(a)`, `Tient(a, a)`, `Connaît(a, a)` ; Lim_Tk : le même sans `Connaît` |
| (o) | modèle 2 | H4_V : modèle 1 ; Fnd_f : modèle 1, `Bon(a)` ; Tdep : 𝔑, `Bon(g)`, `Tient(g, c)` |
| (p) | modèle 2 | HM_V : modèle 1 ; Mdep : modèle 1, `Mauvais(a)` |

**Le mot moral, effacé.** La mention vaut des prémisses telles qu'inscrites. En (f), (f′) et (g), le mot moral ne sert ici qu'à passer à un énoncé sur la cause ou la visée. (h) tient si `Tient` est gardé, tombe si on l'efface aussi. « `Tient` est-il un mot moral ? » n'est pas tranchée ; les deux comptes : si oui, 1 route sur 8 vers `G` et 6 sur 24 vers `¬G` se passent du mot moral ; si non, 1 sur 8 et 8 sur 24.

**Forme sans attitude.** La validité de T65 (a) et de T66 (a) n'emploie rien de ce que `Tient` dit de l'attitude (L18 (b)). Exemple sans mot nouveau : « a pour cause, directe ou non » à la place de « tient à l'attitude de ». Les prémisses changent alors de sens et d'appui. Quatre énoncés, dans `r` :

- **Fnd_c** : toute chose qui a une valeur a une cause, directe ou non, qui existe ; **O_Fc** : aucune chose qui a une valeur n'a pour cause, directe ou non, une chose non nécessaire.
- **Dép_c** : s'il existe un être nécessaire, toute chose qui a une valeur en a un pour cause, directe ou non ; **O_Dc** : aucune chose qui a une valeur n'a pour cause, directe ou non, un être nécessaire.
- Exv, Fnd_c, O_Fc donnent `G`. Modèle commun : 𝔑, `Bon(c)`. Témoins : Exv, modèle 2 ; Fnd_c, modèle 2, `Bon(a)` ; O_Fc, `{a, b} / ∅`, `b → a`, `Bon(a)`.
- Exv, Dép_c, O_Dc donnent `□¬G`. Modèle commun : modèle 2, `Bon(a)`. Témoins : Exv, modèle 1 ; Dép_c, modèle 1, `Bon(a)` ; O_Dc, 𝔑, `Bon(c)`.

DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; à contrôler ; hors compte. Fnd_c parle de la cause de la chose, non de la source de sa valeur. **Coûte à** qui passe de « le bien a une source nécessaire » à « quelqu'un le veut ».

Conséquence. (a) demande à la valeur de tenir à un être nécessaire, et l'exclut ; T65 (a) lui demande de tenir à quelque chose, et exclut toute chose non nécessaire. Dans l'une comme dans l'autre, c'est l'ensemble qui conclut. (d) est la forme des routes qui partent d'un mal ; (d′), la même, part d'un bien : H4_I tombe sur un mal, non-H4_P sur un bien. (d) ne dit rien d'un être nécessaire mauvais ou neutre. **Si H4 affirmait `G`** (M5-4 (b)), voir D42. **Coûte à** qui tient `G`, une valeur, qu'elle dépende de l'attitude de Dieu et qu'elle en soit indépendante ; **à** qui tient un être nécessaire sans effet mauvais, cause de tout contingent, et un contingent mauvais.

## T67. Routes vers un être nécessaire bon, ou non bon

Énoncé et preuve. RC pour chaque ligne.

- **(a)** Exb, Or_B, L7 : un être nécessaire est bon dans `r`. L16 (a), `Q` étant `Bon`. Exm, Or_M, L7 : un être nécessaire est mauvais dans `r`.
- **(b)** Exb, Exm, Or_B, Or_M, L7, et Lim_BM dans `r` : Plur. Les deux êtres de (a) sont distincts, rien n'étant bon et mauvais.
- **(c)** Exb ; Fnd, O_F et Lim_BM dans `r` : GB_S ; la chose bonne, et non mauvaise (Lim_BM), tient à un être nécessaire (T65 (a)). Exv, Fnd, O_F et Lim_Tk dans `r` : GP_K.
- **(d)** `G`, Bdep partout : GN_V. `G`, O_D partout : GN_S. Par T66 (e), (c).
- **(e)** `G`, Nht, Préc_f partout : aucun être nécessaire n'est cause de rien ; donc GN_P et GB_I, et même H4_I.
- **(f)** `G`, H2_s dans `r`, Cm : un être nécessaire a un effet mauvais, il n'est pas Bon_I. Avec H2_u dans `r`, à la place de H2_s : GN_I. `G`, H2_s dans `r`, Cb : GB_P.
- **(g)** `G`, Bsc dans `r` : GB_V, et H4_V. Pour H4_V seule, `G` est superflue.
- **(h)** `G`, non-H3_F : GN_F. Bon_F entraîne Pers_F (T63 (b)).
- **(i)** `G`, non-H3_K, Lim_Tk : GN_S. Bon_S entraîne Pers_K avec Lim_Tk (T63 (b)). Sans `G`, non-H3_K et Lim_Tk donnent O_D.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, `G` comprise là où elle est nommée ; (a), (b), SOUS la lecture de travail M5-8 ; (c), pour Lim_BM, (h) et (i) à contrôler. Si M5-8 change : dans une observation, Exb ou Exm pourrait être établie ; dans une base, (a) et (b) sont à revoir, par T12 (e). Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Bon(g)`, `Bon(c)` | Exb : modèle 1 ; Or_B : 𝔑, `Bon(c)` ; Pr_c : modèle 2, `Bon(a)` ; Pc : `{a} / {a}`, `Bon(a)`, `u → a` dans `s2` ; (b) : la chaîne, toute bonne ; Pn_i : `{a, b} / {a, b}`, `Bon(a)`, `b → a` dans `s2` ; choix : aucun modèle écrit |
| (b) | `{g, c}`, sans cause, `Bon(g)`, `Mauvais(c)` | Exb : modèle 1, `Mauvais(a)` ; Exm : modèle 1, `Bon(a)` ; Or_B : 𝔑, `Bon(c)`, `Mauvais(g)` ; Or_M : 𝔑, `Mauvais(c)`, `Bon(g)` ; Lim_BM : modèle 1, `Bon(a)`, `Mauvais(a)` ; Pr_c : `{g, c} / ∅` ; Pc : `{g, c} / {g, c}`, `u → g` dans `s2` ; Pn_i : le même, `c → g` dans `s2` ; (b) : la chaîne, tantôt bonne, tantôt mauvaise ; choix : aucun modèle écrit |
| (c), GB_S | modèle 1, `Bon(a)`, `Tient(a, a)` | Exb : modèle 1 ; Fnd : modèle 1, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` ; Lim_BM : modèle 1, `Bon(a)`, `Mauvais(a)`, `Tient(a, a)` |
| (c), GP_K | le même, `Connaît(a, a)` | Exv : modèle 1 ; Fnd : modèle 1, `Bon(a)` ; O_F : modèle 2, `Bon(a)`, `Tient(a, a)` ; Lim_Tk : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (d) | 𝔑, `Bon(c)` ; modèle 1, `Bon(a)` | `G` : modèle 2 ; Bdep : modèle 1, `Bon(a)` ; O_D : modèle 1, `Bon(a)`, `Tient(a, a)` |
| (e) | modèle 1, `a` hors du temps | `G` : modèle 2 ; Nht, Préc_f : témoins de T66 (f), (f′) |
| (f) | 𝔑, `Mauvais(c)` ; `Bon(c)` pour GB_P | `G` : modèle 2, `Mauvais(a)` ou `Bon(a)` ; H2_s, H2_u : `{g, c} / {g}`, sans cause ; Cm, Cb : modèle 1 |
| (g) | modèle 1, `Bon(a)` | `G` : modèle 2, `Bon(a)` ; Bsc : modèle 1 |
| (h) | modèle 1 | `G` : modèle 2 ; non-H3_F : modèle 1, `Bon(a)`, `Vise(a, a, a)` |
| (i) | modèle 1 | `G` : modèle 2 ; non-H3_K : modèle 1, `Bon(a)`, `Tient(a, a)`, `Connaît(a, a)` ; Lim_Tk : le même sans `Connaît` |

Conséquence. (a) va dans les deux sens : la règle qui fait remonter le bien à sa source y fait remonter le mal ; avec les deux, il y a deux êtres nécessaires, ou un seul, bon et mauvais. **Coûte à** qui prend Or_B sans dire pourquoi il refuse Or_M, ou l'inverse.

## T68. La valeur d'un être nécessaire tient-elle à lui ?

Énoncé. Soit `g` nécessaire, qui a une valeur dans `r`. (a) Un seul des trois cas vaut, dans `r` : (i) elle ne tient à l'attitude de rien qui existe ; (ii) elle tient à la sienne, et peut-être à d'autres ; (iii) elle tient à celle d'autres seulement. (b) Aucun ne contredit `G` ni D2. (c) Chacun contredit une hypothèse nommée :

| Cas | Exclu par | Modèle |
|---|---|---|
| (i), avec Lim_Te : à aucune attitude | Fnd ; Dép | modèle 1, `Bon(a)` |
| (ii) | O_D, O_T ; O_N et Var_d ensemble | modèle 1, `Bon(a)`, `Tient(a, a)` |
| (iii), par un être nécessaire | Tdep ; O_D, O_T ; O_N et Var_d ensemble | `{g, c}`, sans cause, `Bon(g)`, `Tient(g, c)` |
| (iii), par un être non nécessaire seulement | Tdep ; O_F, O_T ; Dép ; O_N et Var_f ensemble | 𝔑, `Bon(g)`, `Tient(g, c)` |

Preuve. (a) Cas exhaustifs et exclusifs. (b) Les modèles de la table ; la dépendance que D2 exclut est pour exister (D19), `Tient` ne parle que de la valeur (D39). (c) (i) : sens de Fnd ; de Dép, `G` étant vraie. (ii) : `g` est nécessaire ; et T60 (c). (iii) : par Tdep, `x` serait cause de `g`, contre D2 ; le reste par définition et T60 (c).

Niveau : RC ; modèle. Statut : (a), (c) DÉMONTRÉ ; (b) DÉMONTRÉ, SOUS la lecture de travail M5-8. Si M5-8 change : dans une observation, inchangé ; dans une base, les trois modèles de (b) sont à revoir. Conséquence. Fnd, O_D et Tdep ensemble excluent les trois cas : un être nécessaire n'a alors pas de valeur (T66 (j)). Le dilemme « le bien est bien parce que Dieu l'approuve, ou Dieu l'approuve parce que c'est bien » n'atteint pas `G` : la première branche nie O_D, la seconde nie Dép. Une troisième branche, que `Tient` n'écrit pas : le bien vient de ce qu'est un être nécessaire, sans attitude. O_D y est vraie et Dép fausse, si une chose a une valeur et si `G`. Le dilemme ne donne `¬G` qu'à qui tient les deux (T66 (a)). « Il l'approuve par sa nature » refuse Var_d et reste dans le cas (ii) : cela garde O_N, non O_D. **Coûte à** qui, tenant `G` et une valeur, affirme à la fois Dép et O_D ; et **à** qui voit dans le dilemme une réfutation de `G`.

## T69. Ce qui ne tient pas ensemble, que `G` soit vraie ou non

Énoncé. N'ont aucun modèle : (a) Exv, Fnd et O_T dans `r` ; (b) Exv, Fnd, Var_f et Var_d dans `r`, et O_N. (c) Sous `¬G` : Exv, Fnd et O_F dans `r`. (d) Sous `G` : Exv, Dép et O_D dans `r`. (e) H4_I, Cm et L7 ; non-H4_P, Cb et L7.

Preuve. RC. (a) La chose de valeur tient à l'attitude d'une chose qui existe, contre O_T. (b) Par T60 (c), (a), O_T vaut dans `r`. (c), (d) T65 (a), T66 (a), contraposés. (e) L7 relie le contingent mauvais (bon) à un être nécessaire, par une suite finie de causes : celui-ci a un effet mauvais (bon), contre H4_I (non-H4_P).

Témoins de (a), chaque prémisse retirée : modèle 1 ; modèle 1, `Bon(a)` ; modèle 1, `Bon(a)`, `Tient(a, a)`. Témoins de (b) : Exv, modèle 1 ; Fnd, modèle 1, `Bon(a)` ; O_N, `{a} / {a}`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_f, modèle 2, `Bon(a)`, `Tient(a, a)` ; Var_d, modèle 1, `Bon(a)`, `Tient(a, a)`. Niveau : RC. Statut : (a) à (d) DÉMONTRÉ ; (e) DÉMONTRÉ, SOUS la lecture de travail M5-8, à contrôler (dans une base, à revoir par T12 (e)). Conséquence. Un bien indépendant de *toute* attitude n'est l'œuvre d'aucune attitude ; qu'il soit un fait dernier, ou qu'il vienne d'une chose autrement, T69 ne le dit pas. (c) et (d) disent chacune trois énoncés dont un camp doit refuser un. **Coûte à** qui oppose à l'autre camp un bien « sans source » tout en tenant Fnd.

## T70. Ce que rendent vrai les mots réduits

Énoncé. (a) Sous Red_D, Exb donne `G` ; H4_V n'est pas vraie par définition. (b) Sous Red_H, Exb donne une chose non nécessaire, et ne donne ni `G` ni `¬G`. (c) Sous Red_E : Exb équivaut à E1 ; H4_V est vraie ; GB_V équivaut à `G` ; non-H4_V, à `¬G` ; Bdep équivaut à « tout ce qui existe a une cause », et donne `¬G` ; Bsc est vraie. (d) Sous Priv, Exv équivaut à E1, et Lim_BM vaut entre choses qui existent ; donc Fnd et O_F dans `r`, avec E1, donnent `G`, et Dép et O_D dans `r` donnent `¬G`, sans E1. (e) Aucun de ces mots, avec le socle et E1, ne donne `G` ni `¬G`. (f) Sous Red_N, AG est vraie, et Exm donne `¬G`.

Preuve. (a) Une chose bonne est approuvée d'un être nécessaire, qui existe donc. Modèle 1, `Approuve` vide : `G`, et `a` n'est pas bon. (b) Même définition ; 𝔑 avec `Approuve(c, c)`, modèle 2 avec `Approuve(a, a)`. (c) Un être nécessaire existe partout (D2), donc est bon ; s'il n'y en a pas, H4_V est vraie à vide. Bdep : un être nécessaire existerait sans cause. (d) Une chose qui existe est bonne ou ne l'est pas (B) ; puis T65 (a), T66 (a) ; pour `¬G`, un être nécessaire existerait, donc aurait une valeur. (e) Modèles 1 et 2, `Approuve` et `Réprouve` vides. (f) Une chose mauvaise existe et n'existerait pas s'il existait un être nécessaire : il n'y en a pas.

Niveau : RC ; modèle. Statut : DÉMONTRÉ ; (f) à contrôler ; les modèles, SOUS la lecture de travail M5-8, étendue à `Approuve` et `Réprouve`. Si M5-8 change : dans une observation, inchangé ; dans une base, les modèles sont à revoir. Conséquence. Sous Red_D, « il y a du bien, donc Dieu existe » est valide, et sa prémisse dit déjà sa conclusion ; sous Red_N, de même, « il y a du mal, donc Dieu n'existe pas ». Sous Red_E, « Dieu est bon » ne dit rien de plus que « Dieu ». **Coûte à** qui passe d'un sens de « bon » à l'autre entre la prémisse et la conclusion (contrainte 5).

## T71. Équivalences, si l'on admet aussi d'autres prémisses

Énoncé. Chaque sens a ses prémisses. Aucune ligne, sauf (g), ne porte la mention « équivaut à … sous … » : le retour n'y va pas seul.

| | Énoncé 1 | Énoncé 2 | De 1 à 2 | De 2 à 1 |
|---|---|---|---|---|
| (a) | Bdep | non-H4_V | rien | le lot |
| (b) | Bsc | tout être nécessaire est bon dans toute situation | rien | le lot |
| (c) | Bsc dans `r` | tout être nécessaire est bon dans `r` | rien | Pr_c dans `r`, Pc partout, Pn_i |
| (d) | Or_B | un être nécessaire est bon dans `r` | Exb et L7 | L7 et Uniq |
| (d′) | Or_B | tout être nécessaire est bon dans `r` | Exb, L7 et Uniq | L7 |
| (e) | Fnd | `G` | Exv et O_F | Dép |
| (f) | `¬`Bdep | `G` | le lot | Bsc, dans `r` |
| (g) | Bdep et Bsc, ensemble, dans `r` | tout ce qui existe dans `r` a une cause | rien | rien |

Or_M : de même que (d) et (d′), « mauvais » pour « bon », et Exm pour Exb.

Preuve. RC. (a) Un être nécessaire bon serait causé (Bdep), contre D2 ; retour, une chose bonne sans cause serait un être nécessaire bon (T65 (c)). (b), (c) Un être nécessaire n'a pas de cause (D2) ; retour, une chose sans cause est un être nécessaire, comme en T65 (c). (d), (d′) T67 (a), et Uniq pour « tout » ; retour, L7 relie une chose bonne causée à un être nécessaire, qui est bon par l'énoncé 2, Uniq servant quand celui-ci ne parle que d'un seul. (e) T65 (a) ; retour, Dép et `G`. (f) T65 (c) ; retour, un être nécessaire est sans cause et bon. (g) Une chose sans cause serait bonne, donc causée ; retour, rien n'est sans cause.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles du sens, d'après le [vérificateur](tour2/verificateur.md) ; les lignes qui emploient le lot ou L7, SOUS la lecture de travail M5-8 (dans une observation, inchangé ; dans une base, à revoir par T12 (e)). Rédaction à contrôler. Conséquence. **Coûte à** qui donne Bdep, Bsc, Or_B ou Fnd pour un appui indépendant de sa conclusion, sans dire les prémisses du retour.

## Récapitulation

| Vers | Par une source de la valeur | Par la valeur invariable | Par la cause | Par le mal, ou une valeur sans telle source | Par H4 ou sa contraire |
|---|---|---|---|---|---|
| `G` | (a), (a′) | (b), (b′) | (c), (e) | (d), (f) | leur négation, qui l'affirme |
| `¬G` | (a), (n) | (b) | (i), (l) | (k), (m) | (c) à (h), (j), (o), (p) |

Lettres de T65 pour `G`, de T66 pour `¬G`. Ce que chacun doit : vers `G`, un appui à Fnd, ou à Dép_F, et à O_F ; vers `¬G`, un appui à Dép et à O_D qui ne soit pas `¬G` ; les deux, un appui à Exv. Compte des routes : [bilan](bilan.md).

## Pas fragiles, à contrôler d'abord

1. T66 (c′) et T67 (c), Lim_BM : ajoutée parce que S demande une chose bonne et non mauvaise.
2. Lim_Tp : ce qu'elle donne avec les trois thèses non-H3, et avec H4_S, Nht et Pt ; le contre-modèle qui la sépare de Lim_Tk.
3. La paire Dép_F et Dép°, sous T65 ; la forme sans attitude, sous T66.
4. T63 (e) et la lecture C ; T62 (d) sous O_Nd ; T67 (h), (i) ; T69 (e) ; T70 (f) ; T71.
5. T65 (a), pas 3 et 4 : ce qui n'est pas non nécessaire est nécessaire, par définition ; sous M5-7 (b), on n'a qu'un inévitable.
6. L18 (b) : ce que l'obligation demanderait de plus que cette forme.

## Contrôle mécanique

Un contrôle borné n'est pas une preuve. Le brouillon avait été contrôlé par un script du formalisateur ; le vérificateur a refait et étendu ce contrôle aux deux tours, treize routes ajoutées comprises. Classes, commandes et codes : [vérifications](../../annexes/verifications.md), et ses rapports ([premier](tour1/verificateur.md), [second](tour2/verificateur.md)). Ne passent pas en script : les choix successifs, les chaînes infinies, L18 (b), les ensembles quelconques de T61 et T64. Rien de ce qui est marqué « à contrôler » n'a été contrôlé.
