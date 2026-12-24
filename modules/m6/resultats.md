---
title: "Question de Dieu : M6, résultats"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, resultats]
status: draft
updated: 2026-12-24
---

# Résultats du brouillon

Écrits par le formalisateur, **non contrôlés** par le vérificateur. Chaque résultat repose sur D44 à D50 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L18 et de T71.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; énoncés et refus aux [hypothèses](hypotheses.md), encodage aux [prémisses](premisses.md). « Dans `r` » : dans la situation réelle ; « partout » : dans toute situation possible.

**Clause M6-2 (a).** Les mots de M6 n'entrent ni dans une base d'intelligibilité, ni dans une observation ; les clauses M4-2 (a) et M5-8 sont supposées de même pour leurs mots. Ce que deviennent les résultats sans elle : *dans une observation*, une prémisse peut devenir établie, sous réserve, et aucune preuve ne change ; *dans une base*, T12 (e) est à refaire, et avec elle « sans cause, donc ne dépend de rien ». Tout modèle où un être nécessaire porte un mot de M6 emploie aussi cette clause ; ce n'est pas répété.

Conventions de M4 et M5. `{A} / {B}` : domaines de `r`, `s2` ; `x → y` : « `x` est cause de l'existence de `y` » ; causes et mots écrits pour `r`, sauf mention ; tout ce qui n'est pas dit est vide. `u` est hors de tout domaine. **Modèle 1**, `{a}` (`G` vrai) ; **modèle 2**, `{a} / ∅` (`¬G`) ; **𝔑**, `{g, c} / {g}`, `g → c` (`G` vrai). « La chaîne » : `{c1, c2, …} / ∅`, `c(n+1) → cn`. « Le lot » : Pr_c dans `r`, Pc partout, Pn_i. « L7 », en prémisse : Pr_c, (b), les choix successifs, Pc partout, Pn_i. `Fiable`, `Erre` : D48 ; écrire `Fiable(a)` dans un modèle, c'est employer L19 (b).

## L19. Les mots de M6 n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, étendu ou non aux mots de M4 et M5, reste un modèle quand on donne aux mots de M6 des extensions quelconques ; tout énoncé sans ces mots garde sa valeur. (b) On peut faire de n'importe quelles choses, dans chaque situation, des choses fiables, et de n'importe quelles autres, des choses qui errent. (c) Tout résultat de M5 reste vrai quand on y lit `Fiable` pour `Bon`, `Garantit(x, y)` pour `Tient(y, x)`, et un mot toujours faux pour `Mauvais`.

En clair : parler de raison, de garantie ou d'abstraits ne fait, à soi seul, pencher vers aucun camp.

Preuve. (a) Modèle, comme L15 et L17 : aucune définition de M6 ne contraint les domaines, la cause, ni un mot ancien ; la clause tient ces mots hors des bases, donc de la dépendance (D19) et de la nécessité (D2). (b) Soit `x` qui existe dans `s`. Pour le rendre fiable, qu'il n'y juge que `∃y (y = y)`, vrai puisque `x` existe ; pour qu'il erre, que la négation de cet énoncé. (c) L18 (b) : substitution uniforme, la seconde relation étant lue à l'envers ; « toujours faux » s'écrit `y ≠ y`, qui ne pose rien.

Niveau : modèle ; RC pour (c). Statut : (a) DÉMONTRÉ, SOUS la clause M6-2 (a) ; (b) DÉMONTRÉ ; (c) DÉMONTRÉ, avec les clauses des résultats transportés. Conséquence. D44 à D50 ne donnent ni `G` ni `¬G`. Les routes de M5 par la source de la valeur ont chacune une sœur sur la fiabilité ; T79 (a) et T80 (a) en sont deux, écrites pour elles-mêmes. **Coûte à** qui tirerait `G`, ou `¬G`, du seul fait qu'on raisonne.

## T72. Que la logique vaille n'est pas qu'une chose existe

Énoncé. (a) La logique vaut dans une situation vide. (b) Que la logique vaille dans une situation n'entraîne pas qu'un énoncé y existe comme chose. (c) Vid équivaut à « aucune situation possible n'est vide » (`¬`Sv) ; En entraîne `¬`Sv. (d) « La logique vaut » n'a qu'une base minimale d'intelligibilité, la base vide.

En clair : dans le vide, rien n'existe, et il y reste vrai que rien n'existe. Qui refuse cela doit dire que le vide total n'est pas possible.

Preuve. (a) N. (b) Modèle 1, `Énoncé` vide. (c) RC. Vid dit : si `s` est vide, une vérité logique n'est pas vraie dans `s`. Par N, elle l'est toujours ; donc Vid vaut si et seulement si aucune `s` n'est vide. En : une vérité logique est vraie dans chaque situation (N), donc un énoncé y existe. (d) Une vérité logique se démontre des seuls axiomes logiques ; la base vide suffit, et toute base non vide n'est plus minimale (D18 ; [bilan de M0](../m0/bilan.md)).

Niveau : dérivation ; RC ; modèle. Statut : DÉMONTRÉ. Témoin que `¬`Sv ne donne pas En : modèle 1, `Énoncé` vide. Conséquence. La lecture de H1 par l'intelligibilité est fausse, pour quelque être que ce soit, `G` ou non. La remarque de l'utilisateur, à la lecture (ii), est une thèse sur les situations possibles, celle qui nie Sv ; elle retire à `¬G` la route T10 et ne donne pas `G` (T74 (b)). **Coûte à** qui tire de « la logique vaut » l'existence d'un être ; et **à** qui voit dans une situation vide une situation sans logique.

## T73. Les lectures de H1

Énoncé. (a) H1_u entraîne H1_p, qui entraîne H1_r. (b) Aucune réciproque. (c) H1_p entraîne `¬`Sv ; H1_u entraîne qu'un inévitable existe. (d) H1_r, H1_p, H1_u sont chacune compatibles avec `G` et avec `¬G`. (e) `¬`H1_r aussi.

En clair : « la logique dépend d'un être » peut être vrai sans que cet être soit Dieu, et faux sans que Dieu n'existe pas.

Preuve. (a), (c) RC, par les énoncés. (b), (d), (e) Modèles :

| Vraie | Fausse | Modèle | `G` |
|---|---|---|---|
| H1_r | H1_p | modèle 2, `Porte(a)` | faux |
| H1_p | H1_u | `{a} / {b}`, `Porte(a)` dans `r`, `Porte(b)` dans `s2` | faux |
| H1_u | | `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Porte(a)` partout | faux : `a` est inévitable, mais dépend |
| H1_u | | modèle 1, `Porte(a)` | vrai |
| | H1_r | modèle 1 ; modèle 2 | vrai ; faux |

Niveau : RC ; modèle. Statut : DÉMONTRÉ, les modèles SOUS la clause M6-2 (a). Conséquence. H1 ne sert `G` qu'avec d'autres prémisses, et T74 les nomme. **Coûte à** qui va de « partout, quelque chose porte la logique » à « quelque chose la porte partout ».

## T74. Routes par la validité de la logique

Énoncé et preuve. RC.

- **(a)** H1_u, Pn_i, Pc partout, (b_L4) : `G`. H1_u donne un inévitable (T73) ; L4.
- **(b)** H1_p, (c′_tot), Pn_i, Pc partout, (b_L4) : `G`. Aucune situation n'est vide (T73) ; avec (c′_tot), un inévitable (L6) ; L4. De même avec Vid, ou En, à la place de H1_p (T72 (c)).
- **(c)** H1_r, Po_n : `G`. Ce qui la porte dans `r` existe, et est nécessaire.
- **(d)** Pd, Po_c : `□¬G`. S'il existait un être nécessaire, l'un d'eux la porterait (Pd), et serait contingent (Po_c), contre D2. Donc `¬G`, et `□¬G` par T3d.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Porte(a)` | H1_u : modèle 2 ; Pn_i : `{a, b} / {a, c}` de T73 ; Pc : `{a}`, `u → a`, `Porte(a)` ; (b_L4) : la chaîne, sans la situation vide, toute porteuse |
| (b) | modèle 1, `Porte(a)` | H1_p : modèle 2 ; (c′_tot) : `{a} / {b}` de T73 ; Pn_i : `{a, b} / {a}`, `b → a` dans `r`, `Porte(a)` partout ; Pc, (b_L4) : comme en (a) |
| (c) | modèle 1, `Porte(a)` | H1_r : modèle 2 ; Po_n : modèle 2, `Porte(a)` |
| (d) | modèle 2, `Porte(a)` | Pd : modèle 1 ; Po_c : modèle 1, `Porte(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (a), (b), SOUS la clause M6-2 (a), par L4. Conséquence. (c) et (d) sont en miroir : de H1_r, l'un tire `G` en disant que seul du nécessaire porte ; l'autre tire `¬G` en disant que rien de nécessaire ne porte, alors qu'il le devrait. Le miroir de (b) est déjà au registre : une situation vide donne `□¬G` (T10). **Coûte à** qui tient H1 pour un argument vers `G` sans dire Po_n, ou les prémisses de L4.

## T75. Nombres, lois, énoncés, valeurs : des êtres nécessaires ?

Énoncé et preuve. RC, pour chaque sorte `K`.

- **(a)** K_e, K_i, K_c : `G`. Une chose de sorte `K` existe quelque part (K_e), donc dans toute situation (K_i), sans cause dans aucune (K_c) ; elle ne dépend alors de rien (T12 (e)) : elle est nécessaire (D2).
- **(a′)** K_e, K_i, Pn_i, Pc partout, (b_L4) : `G`. Les deux premières donnent un inévitable ; L4. K_c n'est plus nécessaire, mais l'être trouvé peut ne pas être l'abstrait dont on part.
- **(b)** NecK, K_0 : `□¬G`. Un être nécessaire serait de sorte `K` dans une situation (NecK) et inévitable (D2), contre K_0. T3d.
- **(b′)** NecK, K_p, H3_L : `□¬G`. Un être nécessaire serait de sorte `K`, donc non personnel (K_p), et personnel (H3_L). En clair : s'il n'y a de nécessaire que des abstraits, et que tout être nécessaire devrait être une personne, il n'y en a pas.
- **(c)** K_e, K_i, K_c, K_p : il existe un être nécessaire non personnel, donc `¬`H3_L. Par (a) et K_p.
- **(d)** K_e, K_i, K_t : dans toute situation, une chose en connaît une autre ou elle-même. Mais ni `G`, ni une même chose qui connaît partout, n'en suivent.
- **(e)** « `a` est bon » n'entraîne l'existence d'aucune seconde chose ; de même « ceci est vrai », « cette loi vaut ».
- **(f)** T9 tient encore : joindre à la base de concevabilité des énoncés sans nom, comme toutes les hypothèses de M6, n'entraîne `E(a)` pour aucun nom `a`.

Preuve de (d), seconde phrase : `{k, a} / {k, b}`, `a → k` dans `r`, `b → k` dans `s2`, `K(k)` partout, `Connaît(a, k)` dans `r`, `Connaît(b, k)` dans `s2`. Rien n'y est nécessaire. (e) Modèle 1, `Bon(a)`, `Valeur` vide : une seule chose. (f) Soit un modèle de la base ainsi étendue. Donner au nom `a` un objet hors de tout domaine (§1) : aucun énoncé sans ce nom ne change de valeur, et `E(a)` est faux.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `K(a)` | K_e : modèle 2 ; K_i : modèle 2, `K(a)` ; K_c : `{a, b} / {a}`, `b → a` dans `r`, `K(a)` partout |
| (a′) | modèle 1, `K(a)` | K_e : modèle 2 ; K_i : modèle 2, `K(a)` ; Pn_i : `{a, b} / {a, c}` de T73, `K(a)` partout ; Pc : `{a}`, `u → a`, `K(a)` ; (b_L4) : la chaîne, sans la situation vide, toute `K` |
| (b) | modèle 2, `K(a)` | NecK : modèle 1 ; K_0 : modèle 1, `K(a)` |
| (b′), lecture K | modèle 2, `K(a)` | NecK : modèle 1, `Connaît(a, a)` ; K_p : modèle 1, `K(a)`, `Connaît(a, a)` ; H3_K : modèle 1, `K(a)` |
| (c) | modèle 1, `K(a)` | K_e, K_i, K_c : ceux de (a) ; K_p : modèle 1, `K(a)`, `Connaît(a, a)` |

Niveau : RC ; modèle. Statut : (a), (a′), (c) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, SOUS la clause M6-2 (a) ; (b), (b′) et la première phrase de (d) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; le reste DÉMONTRÉ, les modèles SOUS la clause.

Conséquence. Si des nombres existent partout et sans cause, alors `G` est vrai au sens de D1, et cet être nécessaire n'est personne, si K_p (c) : D1 ne demande rien de plus. L'instant (M3), la loi (M1) et la valeur (M5) suivent le même schéma ; prendre une loi pour une chose rouvre donc la question « pourquoi existe-t-elle ? ». Nb ferme (a) pour les nombres et, seule, ne donne pas `¬G`. **Coûte à** qui conclut des nombres à un Dieu personnel ; et **à** qui admet des abstraits partout et sans cause tout en tenant `¬G`.

## T76. Les lectures de « fiable » sont séparées

Énoncé. (a) Fi_P entraîne Fi_J ; Fi_D entraîne Fi_J. (b) Fi_J n'entraîne ni Fi_P, ni Fi_D ; aucune des deux n'entraîne l'autre. (c) Fi_R est vraie dans tout modèle, et n'entraîne pas qu'une chose soit fiable. (d) Aucun ensemble `Δ` d'énoncés sans mot de M6, qui a un modèle où une chose existe dans `r`, ne donne Exf ni sa négation.

En clair : que les règles soient bonnes ne dit pas que nous les suivions ; que nous jugions bien ne dit ni pourquoi, ni que ce soit prouvé.

Preuve. (a) Par définition. (b) Fi_J sans Fi_P : `{a} / {a}`, `Fiable(a)` dans `r`, `Erre(a)` dans `s2`. Fi_D sans Fi_P : `{a, g} / {a, g}`, `g → a` partout, `Vise(g, a, a)` et `Fiable(a)` dans `r`, `Erre(a)` dans `s2`. Fi_P sans Fi_D : modèle 1, `Fiable(a)`. (c) Correction (§1) ; modèle 1, `Erre(a)`. (d) Dans ce modèle, L19 : rien n'y juge, puis tout y est fiable ; `Δ` reste vrai.

Niveau : RC ; modèle. Statut : DÉMONTRÉ, les modèles SOUS la clause M6-2 (a). Conséquence. Fi_E n'est pas atteinte par des énoncés sans mot de M6 : établir une fiabilité demande une prémisse qui en parle. **Coûte à** qui passe de « la logique est sûre » à « nous raisonnons sûrement ».

## T77. Ce que chaque option laisse possible

Énoncé. Chacun des quatre cas de D49 est possible avec une raison fiable ; et une raison qui erre est possible, qu'il existe un être nécessaire personnel, un être nécessaire impersonnel, ou aucun.

| Option | Une chose est fiable | Une chose erre |
|---|---|---|
| garant nécessaire personnel | 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Connaît(g, c)` | il existe, et n'empêche rien : 𝔑, `Erre(c)`, `Connaît(g, c)` |
| garant nécessaire impersonnel | 𝔑, `Fiable(c)`, `Garantit(g, c)` | 𝔑, `Erre(c)` |
| garant non nécessaire, avec `G` | 𝔑, `Fiable(c)`, `Garantit(c, c)` | 𝔑, `Erre(c)` |
| garant non nécessaire, avec `¬G` | `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Garantit(a, c)` | le même, `Erre(c)` |
| aucune garantie, avec `G` ; avec `¬G` | 𝔑, `Fiable(c)` ; modèle 2, `Fiable(a)` | 𝔑, `Erre(c)` ; modèle 2, `Erre(a)` |

L'être nécessaire peut lui-même errer : modèle 1, `Connaît(a, a)`, `Erre(a)`. D2 ne l'exclut pas.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la clause M6-2 (a). Conséquence. Aucune option ne donne la fiabilité par elle-même, et aucune ne l'ôte. Il faut chaque fois une prémisse qui fasse le pont (T78). **Coûte à** qui dit « sans Dieu, pas de raison fiable », ou « avec Dieu, la raison est assurée », comme si cela suivait des mots.

## T78. Ce qui donnerait une raison fiable, option par option

Énoncé et preuve. RC, par application directe.

- **(a)** `G`, H3_K, Vrc, Exr : Exf. Un être nécessaire personnel existe ; ce qui raisonne est fiable.
- **(b)** `G`, non-H3_K, Ord, Exr : Exf. De même, l'ordre impersonnel suffisant.
- **(c)** Exh, Tri : Exf. Une chose contingente raisonne sans dessein ; ce qui jugeait mal a disparu.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Connaît(g, g)`, `Fiable(c)` | `G` : modèle 2, `Erre(a)` ; H3_K : modèle 1, `Erre(a)` ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Exr : modèle 1, `Connaît(a, a)` |
| (b) | 𝔑, `Fiable(c)` | `G` : modèle 2, `Erre(a)` ; non-H3_K : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Ord : modèle 1, `Erre(a)` ; Exr : modèle 1 |
| (c) | modèle 2, `Fiable(a)` | Exh : modèle 2 ; Tri : modèle 2, `Erre(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, `G` comprise en (a), (b). Conséquence. Chaque option doit une prémisse de pont : la véracité, l'ordre, ou le tri. Aucune n'est établie. La quatrième option, aucune garantie, n'en doit pas, et n'explique rien. (a) et (b) doivent aussi `G`. Que ces charges soient égales n'est pas démontré. **Coûte à** qui demande à l'autre camp son pont sans montrer le sien.

## T79. De la fiabilité vers `G`

Énoncé et preuve. RC. Tout se lit dans `r`, sauf Pc et Pn_i.

- **(a)** Exf, Gar, Gar_n : `G`. La chose fiable a un garant qui existe, et il est nécessaire.
- **(b)** Exf, Sds, Dn : `G`. Elle a un dessein, visé par une chose qui existe, et celle-ci est nécessaire. C'est l'argument « une origine sans dessein mine la raison ; or nous raisonnons bien ».
- **(c)** Exf, Min : `G`.
- **(d)** Exf, Min_P : il existe un être nécessaire personnel (GP_K), donc `G`.
- **(e)** Exfs, le lot : `G`. La chose fiable sans cause n'est pas contingente (Pr_c), donc inévitable ; si elle dépendait ailleurs de quelque chose, elle en dépendrait dans `r` (Pc, Pn_i), où elle n'a pas de cause ; T12 (e). Comme T65 (c).

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Fiable(a)`, `Garantit(a, a)` | Exf : modèle 2 ; Gar : modèle 2, `Fiable(a)` ; Gar_n : modèle 2, `Fiable(a)`, `Garantit(a, a)` |
| (b) | 𝔑, `Fiable(c)`, `Vise(g, c, c)` | Exf : modèle 2 ; Sds : modèle 2, `Fiable(a)` ; Dn : `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)` |
| (c) | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Min : modèle 2, `Fiable(a)` |
| (d) | modèle 1, `Fiable(a)`, `Connaît(a, a)` | les mêmes |
| (e) | modèle 1, `Fiable(a)` | Exfs : la chaîne ; Pr_c : modèle 2, `Fiable(a)` ; Pc : `{a} / {a}`, `Fiable(a)`, `u → a` dans `s2` ; Pn_i : `{a} / {a, b}`, `Fiable(a)`, `b → a` dans `s2` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (e), SOUS la clause M6-2 (a). Conséquence. Le poids de (b) est sur Dn autant que sur Sds : Sds ne donne qu'un être qui vise, non un être nécessaire. (c) est `G` récrite, dès qu'on accorde Exf. En (e), la fiabilité ne travaille pas. **Coûte à** qui présente Sds seule comme un argument vers `G`.

## T80. De la fiabilité, ou de l'erreur, vers `¬G`

Énoncé et preuve. RC. Dans `r`. Chaque ligne donne `¬G`, puis `□¬G` par T3d.

- **(a)** Exf, Gar_d, Gar_0. S'il existait un être nécessaire, l'un d'eux garantirait la chose fiable, ce que Gar_0 exclut.
- **(b)** Exfc, Dv, Sh. S'il en existait un, la chose contingente et fiable aurait un dessein, ce que Sh exclut.
- **(c)** Exf, Min′. S'il en existait un, rien ne serait fiable.
- **(d)** Exe, Vrc, H3_K. S'il en existait un, il serait personnel (H3_K), et ce qui raisonne serait fiable (Vrc) ; or une chose erre. C'est l'argument de l'erreur.
- **(d′)** Exe, Vrc, Ord. De même, sans H3_K : personnel ou non, il rendrait fiable tout ce qui raisonne.
- **(d″)** Exe, Ord, non-H3_K. De même, pour qui le tient pour impersonnel.
- **(e)** NF, Fidep. S'il en existait un, il serait fiable, donc aurait une cause, contre D2.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 2, `Fiable(a)` | Exf : modèle 1 ; Gar_d : modèle 1, `Fiable(a)` ; Gar_0 : modèle 1, `Fiable(a)`, `Garantit(a, a)` |
| (b) | modèle 2, `Fiable(a)` | Exfc : modèle 1 ; Dv : 𝔑, `Fiable(c)` ; Sh : 𝔑, `Fiable(c)`, `Vise(g, c, c)` |
| (c) | modèle 2, `Fiable(a)` | Exf : modèle 1 ; Min′ : modèle 1, `Fiable(a)` |
| (d) | modèle 2, `Erre(a)` | Exe : modèle 1, `Connaît(a, a)` ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; H3_K : modèle 1, `Erre(a)` |
| (d′) | modèle 2, `Erre(a)` | Exe : modèle 1 ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Ord : modèle 1, `Erre(a)` |
| (d″) | modèle 2, `Erre(a)` | Exe : modèle 1 ; Ord : modèle 1, `Erre(a)` ; non-H3_K : modèle 1, `Connaît(a, a)`, `Erre(a)` |
| (e) | modèle 2 | NF : modèle 1 ; Fidep : modèle 1, `Fiable(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Conséquence. (a), (b), (c) et (e) sont les miroirs des mêmes lettres en T79 ; (d) répond à T79 (d), qui part, elle, d'une raison fiable. Sans H3_K ni Ord, (d) donne seulement qu'aucun être nécessaire n'est Pers_K : l'erreur ne touche pas un être nécessaire impersonnel. Toutes ont une prémisse que `¬G` rend vraie ([hypothèses](hypotheses.md), C). **Coûte à** qui tient « l'histoire de nos facultés suffit à les expliquer » (Sh) pour un argument vers `¬G` sans dire Dv.

## T81. Une fiabilité non établie ne donne aucun camp

Énoncé. (a) Celui qui tient `¬G`, et rien qui parle de fiabilité, ne peut pas en démontrer que sa raison est fiable. (b) Celui qui tient `G`, de même. (c) Ni l'un ni l'autre ne se contredit en tenant sa raison pour fiable. (d) « Si `¬G`, et si notre origine est sans dessein, il est peu probable que nous soyons fiables » : **non démontré**, ni son miroir.

En clair : « tu ne peux pas prouver que ta raison est bonne » vaut contre les deux camps ; et cela ne montre pas qu'elle est mauvaise.

Preuve. (a), (b) T76 (d), `Δ` étant `{¬G, E1}`, puis `{G, E1}` : modèles 2 et 1. (c) Modèle 2, `Fiable(a)` ; modèle 1, `Fiable(a)`. (d) Le cadre n'a pas de mesure sur les situations, et rien ne la fixe ; il faudrait aussi celle de la fiabilité si `G`, qui dépend de ce que serait l'être nécessaire.

Niveau : modèle. Statut : (a) à (c) DÉMONTRÉ, SOUS la clause M6-2 (a) ; (d) **non démontré**. Conséquence. L'argument qui « mine » `¬G` retire, au mieux, un appui à qui la tient ; il ne la rend pas fausse. Pour en tirer `G`, il faut Min, qui est une autre thèse. De même pour `G` et Min′. **Coûte à** qui passe de « non établi » à « faux ».

## T82. Les cercles, des deux côtés

Énoncé. (a) Exf, ou une hypothèse qui l'entraîne, est une prémisse de T79 (a) à (e) et de T80 (a) à (c). (b) Établir Exf à partir de `G` obtenu par T79 est donc un cercle de prémisse ; l'établir à partir de `¬G` obtenu par T80 (a) à (c) aussi. (c) Toute démonstration d'une fiabilité est au moins un cercle de règle : elle emploie la raison dont elle parle. La démonstration de Fi_R, la correction, en est un. (d) Sous Rj, rien n'est établi par un raisonnement.

En clair : garantir la raison par un être que la raison a découvert, c'est tourner en rond ; la garantir par une histoire naturelle que la raison a découverte aussi. Et si l'on exige qu'elle soit garantie avant de s'en servir, plus personne n'établit rien.

Preuve. (a) Lecture des tables ; Exfc et Exfs entraînent Exf. (b) D50. (c) Une démonstration est faite de règles ; celle de la correction se fait en RC. (d) Les établissements se font l'un après l'autre ; numérotons-les. Si l'un est fait par un raisonnement, soit `n` le premier. Par Rj, la fiabilité de ce raisonnement est établie avant `n`, et par un raisonnement : `n` n'est pas le premier. Contradiction.

Niveau : RC, dans le langage d'analyse. Statut : (a) à (c) DÉMONTRÉ ; (d) DÉMONTRÉ SOUS HYPOTHÈSE Rj, si les établissements peuvent se numéroter à partir d'un premier. Conséquence. Un cercle n'est pas une réfutation : la conclusion peut être vraie. T78 (a) garde un sens pour qui tient `G` par une route où Exf n'entre pas ; mais toute route s'établit en raisonnant, et le cercle de règle demeure. **Coûte à** qui oppose le cercle à l'autre camp seulement.

## T83. Cet examen présuppose-t-il ce qu'il examine ?

Énoncé. (a) Aucun résultat de M0 à M5 n'a Exf, ni Exr, pour prémisse. (b) Un résultat démontré est vrai dans tout modèle de ses prémisses, y compris là où rien ne raisonne. (c) Qu'il soit *établi pour nous* demande que ses pas aient été bien suivis : c'est une fiabilité, celle de qui examine, et elle n'est pas établie ici. (d) « Aucun jugement n'est juste », s'il est jugé, est faux ; « la plupart des jugements ne sont pas justes » peut être jugé sans contradiction. (e) Exf ne sert pas un camp plutôt que l'autre.

En clair : oui, l'examen suppose que nous raisonnons assez bien. Il le suppose pour lire les preuves, pas dans les preuves. Et il le suppose pour tous.

Preuve. (a) Ces mots n'y figurent pas ; ils sont nouveaux (D47, D48). (b) Correction étendue (§1) ; modèle 1 et modèle 2, où rien ne juge. (c) Distinction de D50 : la règle est employée, non affirmée. (d) Dans le langage d'analyse, D47 ne permettant pas de l'écrire. Supposons que l'on juge `ψ`, « aucun jugement n'est juste ». Si `ψ` était vrai, ce jugement serait juste, contre `ψ`. Donc `ψ` est faux. Pour « la plupart » : trois jugements, dont celui-là, deux faux ; il est vrai, et juste. (e) Exf avec Min donne `G`, avec Min′ `¬G` (T79 (c), T80 (c)) ; et modèles 1 et 2, `Fiable(a)`.

Niveau : RC ; modèle. Statut : (a), (b), (d), (e) DÉMONTRÉ ; (c) est une remarque sur l'emploi, non un théorème. Conséquence. Douter de tout ne se soutient pas en acte ; douter de presque tout, si. Admettre Exf comme présupposé commun retirerait une prémisse à refuser à T79 (a) à (d) et à T80 (a) et (c), et ne trancherait rien. (a) ne suit que des mots : elle ne dit pas que l'examen soit exempt de la question. **Coûte à** qui ferait de « tu raisonnes, donc… » un argument pour son camp.

## T84. La raison remonte-t-elle à sa source ?

Énoncé. (a) Exf, Or_Fi, L7 : un être nécessaire est fiable, donc raisonne. (b) Exe, Or_Er, L7 : un être nécessaire erre. (c) Exf, Or_Fi, Fidep, (b) et les choix successifs n'ont aucun modèle.

Preuve. RC. (a), (b) L16 (a), `Q` étant `Fiable`, puis `Erre`. (c) Une chose fiable a une cause (Fidep), donc une cause plus haute fiable (Or_Fi), et ainsi de suite : une suite de dépendances sans dernier terme, contre (b).

Modèles communs : (a) 𝔑, `Fiable(g)`, `Fiable(c)` ; (b) 𝔑, `Erre(g)`, `Erre(c)`. Témoins : pour (a), ceux de T67 (a), par L19 (c) ; pour (b), les mêmes, `Erre` pour `Fiable`. Sans Or_Fi : 𝔑, `Fiable(c)`. Pour les choix successifs, aucun modèle écrit, comme en M5.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, SOUS la clause M6-2 (a). Conséquence. La règle « le plus ne vient pas du moins » fait remonter la justesse à un premier terme, et l'erreur aussi. Ce n'est pas une route de plus vers `G` : L7 la donne déjà avec E1. **Coûte à** qui prend Or_Fi sans dire pourquoi il refuse Or_Er.

## T85. Ce qui ne tient pas ensemble

Énoncé. N'ont aucun modèle : (a) Exf, Min et Min′ ; (b) Exf, Gar, Gar_n et Gar_0 ; (c) H1_r, Po_n et Po_c ; (d) Sv, avec H1_p, Vid ou En ; (e) H1_r, Po_n et H1′ ; (f) sous `¬G` : Exf, Gar et Gar_n ; (g) sous `G` : Exf, Gar_d et Gar_0.

Preuve. RC. (a) T79 (c), T80 (c). (b) Le garant est nécessaire, et ne l'est pas. (c) Ce qui porte est nécessaire et contingent. (d) T72 (c), T73 (c). (e) T74 (c) donne `G` ; H1′ avec T9 donne `¬G`, et la condition de T9 tient (T75 (f)). (f), (g) T79 (a), T80 (a).

Statut : DÉMONTRÉ. Conséquence. (f) et (g) disent chacune trois énoncés dont un camp doit refuser un : le partisan de `¬G`, que toute fiabilité a un garant, ou que seul du nécessaire garantit ; le partisan de `G`, que tout tient à l'être nécessaire, ou que rien n'y tient ; ou l'un et l'autre, Exf.

## Récapitulation

| Vers | Par la logique | Par les abstraits | Par une garantie | Par l'origine | Par une conséquence directe | Par la cause |
|---|---|---|---|---|---|---|
| `G` | T74 (a), (b), (c) | T75 (a), (a′) | T79 (a) | T79 (b) | T79 (c), (d) | T79 (e) |
| `¬G` | T74 (d) | T75 (b), (b′) | T80 (a) | T80 (b) | T80 (c), (d), (d′), (d″) | T80 (e) |

Dix routes vers `G`, dix vers `¬G` ; aucune n'a ses prémisses établies. Compte et réserve : [bilan](bilan.md).

## Pas fragiles

1. T72 (c) et T73 (c) reposent sur N, lue dans la situation vide. Qui refuse N refuse T72 en entier.
2. T82 (d) : la numérotation des établissements ; une suite sans premier terme y échapperait.
3. T83 (d) est écrit hors du langage de D47 ; « juger que… » y porte sur des jugements.
4. T84, par L16 : les choix successifs n'ont pas de témoin.
5. `Porte` et `Garantit` ont peu de contenu : une route valide n'y dit pas ce que l'on affirme.

## Contrôle mécanique

Un contrôle borné n'est pas une preuve. Deux scripts du formalisateur, non versés au dépôt, ont parcouru les vingt routes de T74, T75, T79 et T80, et celles de T75 (c) et T78, sur tous les modèles à une ou deux situations et deux choses, et à trois situations et une chose ; une cause hors domaine y est admise ; `Garantit`, `Vise` et `Raisonne` y sont stipulés dans `r` seul : aucun contre-modèle. Les modèles communs de ces routes sont conformes, et chaque témoin fini falsifie la seule prémisse retirée. Écrits par l'auteur des preuves, ils n'en sont pas un contrôle indépendant. À la main seulement : les chaînes infinies (témoins de (b_L4) et de Exfs), la route T74 (b) par Vid, L19, T72, T73, T75 (d) à (f), T76, T77, T81 à T85.
