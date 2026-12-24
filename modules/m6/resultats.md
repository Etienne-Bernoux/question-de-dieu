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

# Résultats de M6

Écrits par le formalisateur, contrôlés par le vérificateur en deux tours, corrigés d'après les verdicts définitifs du [débat](debat.md). Les textes modifiés depuis ont été recontrôlés ([recontrôle](tour2/verificateur-recontrole.md)). Chaque résultat repose sur D44 à D50 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L18 et de T71.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; énoncés et refus aux [hypothèses](hypotheses.md), encodage aux [prémisses](premisses.md). « Dans `r` » : dans la situation réelle ; « partout » : dans toute situation possible.

**Lecture de travail M6-2**, non arbitrée. Les résultats sont écrits pour des bases d'intelligibilité et des observations où n'entrent pas les mots de M6 ; les lectures M4-2 (a) et M5-8 sont supposées de même pour leurs mots. `Nombre`, venu de M0, n'y est pas compris ; l'y étendre revient à l'utilisateur ([bilan](bilan.md), question 5). Ce que deviennent les résultats sans elle : *dans une observation*, une prémisse peut devenir établie, sous réserve, et aucune preuve ne change ; *dans une base*, T12 (e) est à refaire, et avec elle « sans cause, donc ne dépend de rien ». Tout modèle où un être nécessaire porte un mot de M6 l'emploie aussi : elle porte alors sur ce modèle, non sur la dérivation, et le statut le dit.

Conventions de M4 et M5. `{A} / {B}` : domaines de `r`, `s2` ; `x → y` : « `x` est cause de l'existence de `y` » ; causes et mots écrits pour `r`, sauf mention ; tout ce qui n'est pas dit est vide. `u` est hors de tout domaine. **Modèle 1**, `{a}` (`G` vrai) ; **modèle 2**, `{a} / ∅` (`¬G`) ; **𝔑**, `{g, c} / {g}`, `g → c` (`G` vrai). « La chaîne » : `{c1, c2, …} / ∅`, `c(n+1) → cn`. « Le lot » : Pr_c dans `r`, Pc partout, Pn_i. « L7 », en prémisse : Pr_c, (b), les choix successifs, Pc partout, Pn_i. `Fiable`, `Erre` : D48 ; écrire `Fiable(a)` dans un modèle, c'est employer L19 (b).

## L19. Les mots de M6 n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, étendu ou non aux mots de M4 et M5, reste un modèle quand on donne aux mots de M6 des extensions quelconques ; tout énoncé sans ces mots garde sa valeur. (b) Dans chaque situation, on peut faire de n'importe quelles choses qui y existent des choses fiables, et de n'importe quelles autres qui y existent, des choses qui errent. (c) Toute route de M5 reste valide quand on lit, dans ses prémisses et sa conclusion, `Fiable` pour `Bon`, `Garantit(x, y)` pour `Tient(y, x)`, et un mot toujours faux pour `Mauvais`.

En clair : parler de raison, de garantie ou d'abstraits ne fait, à soi seul, pencher vers aucun camp.

Preuve. (a) Modèle, comme L15 et L17 : aucune définition de M6 ne contraint les domaines, la cause, ni un mot ancien ; la lecture de travail tient ces mots hors des bases, donc de la dépendance (D19) et de la nécessité (D2). (b) Soit `x` qui existe dans `s`. Pour le rendre fiable, qu'il n'y juge que `∃y (y = y)`, vrai puisque `x` existe ; pour qu'il erre, que la négation de cet énoncé. (c) L18 (b) : substitution uniforme, la seconde relation étant lue à l'envers ; « toujours faux » s'écrit `y ≠ y`, qui ne pose rien.

Niveau : modèle ; RC pour (c). Statut : (a) DÉMONTRÉ, SOUS la lecture de travail M6-2 ; (b) DÉMONTRÉ ; (c) DÉMONTRÉ, avec les clauses des routes transportées ; les résultats de M5 qui affirment un modèle ou une indépendance ne le sont pas, `Fiable(x)` entraînant `E(x)`. Conséquence. D44 à D50 ne donnent ni `G` ni `¬G`. Les routes de M5 par la source de la valeur ont chacune une sœur sur la fiabilité ; T79 (a) et T80 (a) en sont deux, écrites pour elles-mêmes. **Coûte à** qui tirerait `G`, ou `¬G`, du seul fait qu'on raisonne.

## T72. Que la logique vaille n'est pas qu'une chose existe

Énoncé. (a) La logique vaut dans une situation vide, s'il y en a une. (b) Que la logique vaille dans une situation n'entraîne pas qu'un énoncé y existe comme chose. (c) Vid équivaut à « aucune situation possible n'est vide » (`¬`Sv) ; En entraîne `¬`Sv. (d) « La logique vaut » a au plus une base minimale d'intelligibilité, la base vide.

En clair : dans le vide, s'il est possible, rien n'existe, et il y reste vrai que rien n'existe. Dire que la logique n'y vaudrait pas, c'est refuser N ; ou, si l'on garde N, dire que le vide total est impossible.

Preuve. (a) N. (b) Modèle 1, `Énoncé` vide. (c) RC. Vid dit : si `s` est vide, une vérité logique n'est pas vraie dans `s`. Par N, elle l'est toujours ; donc Vid vaut si et seulement si aucune `s` n'est vide. En : une vérité logique est vraie dans chaque situation (N), donc un énoncé y existe. (d) Une vérité logique se démontre des seuls axiomes logiques ; la base vide suffit, donc aucune base non vide n'est minimale ; et si la vérité suit de la seule identité, comme `a = a`, D18 écarte aussi la base vide (D18 ; [bilan de M0](../m0/bilan.md)).

Niveau : dérivation ; RC ; modèle. Statut : DÉMONTRÉ ; (d), qui parle de bases, SOUS la lecture de travail M6-2. Témoin que `¬`Sv ne donne pas En : modèle 1, `Énoncé` vide. Conséquence. La lecture de H1 par l'intelligibilité est fausse, pour quelque être que ce soit, `G` ou non. La remarque de l'utilisateur, à la lecture (ii), est une thèse sur les situations possibles, celle qui nie Sv ; elle retire à `¬G` la route T10 et ne donne pas `G` (T74 (b)). **Coûte à** qui tire de « la logique vaut » l'existence d'un être ; et **à** qui voit dans une situation vide une situation sans logique.

## T73. Les lectures de H1

Énoncé. (a) H1_u entraîne H1_p, qui entraîne H1_r. (b) Aucune réciproque. (c) H1_p entraîne `¬`Sv ; H1_u entraîne qu'un inévitable existe. (d) H1_r, H1_p, H1_u sont chacune compatibles avec `G` et avec `¬G`. (e) `¬`H1_r aussi. (f) `G` et H1_c, dans `r`, entraînent H1_r ; H1_c est compatible avec `G` et avec `¬G`, et n'est équivalente à aucune des trois précédentes. (g) H1_d est compatible avec `G` et avec `¬G`. La neuvième lecture, H1_F, est en T74, hors compte.

En clair : « la logique dépend d'un être » peut être vrai sans que cet être soit Dieu, et faux sans que Dieu n'existe pas.

Preuve. (a), (c) RC, par les énoncés. (b), (d), (e) Modèles :

| Vraie | Fausse | Modèle | `G` |
|---|---|---|---|
| H1_r | H1_p | modèle 2, `Porte(a)` | faux |
| H1_p | H1_u | `{a} / {b}`, `Porte(a)` dans `r`, `Porte(b)` dans `s2` | faux |
| H1_u | | `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Porte(a)` partout | faux : `a` est inévitable, mais dépend |
| H1_u | | modèle 1, `Porte(a)` | vrai |
| | H1_r | modèle 1 ; modèle 2 | vrai ; faux |
| H1_c | H1_r | modèle 2 | faux |
| H1_c | | modèle 1, `Porte(a)` | vrai |
| H1_r | H1_c | 𝔑, `Porte(c)` | vrai |
| H1_p, H1_u | H1_c | `{a, g} / {a, g}`, `g → a` partout, `Porte(a)` partout | vrai |
| H1_d | | 𝔑, `c` étant la logique | vrai |
| H1_d | | `{a, l} / {b, l}`, `a → l` dans `r`, `b → l` dans `s2`, `l` étant la logique | faux |

(f) S'il existe un être nécessaire, H1_c en donne un qui porte la validité ; il existe dans `r`. Nier H1_c, c'est affirmer `G`.

Niveau : RC ; modèle. Statut : DÉMONTRÉ, les modèles SOUS la lecture de travail M6-2. Conséquence. Lue de l'une de ces façons, H1 ne sert `G` qu'avec d'autres prémisses, et T74 les nomme ; lue H1_F, elle le donne avec N seul. **Coûte à** qui va de « partout, quelque chose porte la logique » à « quelque chose la porte partout ».

## T74. Routes par la validité de la logique

Énoncé et preuve. RC.

- **(a)** H1_u, Pn_i, Pc partout, (b_L4) : `G`. H1_u donne un inévitable (T73) ; L4.
- **(b)** H1_p, (c′_tot), Pn_i, Pc partout, (b_L4) : `G`. Aucune situation n'est vide (T73) ; avec (c′_tot), un inévitable (L6) ; L4. De même avec Vid, ou En, à la place de H1_p (T72 (c)).
- **(c)** H1_r, Po_n : `G`. Ce qui la porte dans `r` existe, et est nécessaire.
- **(d)** Pd, Po_c : `□¬G`. S'il existait un être nécessaire, l'un d'eux la porterait (Pd), et serait contingent (Po_c), contre D2. Donc `¬G`, et `□¬G` par T3d.
- **(e)** Pd_F, Po_n : `G`. S'il n'existait aucun être nécessaire, une chose la porterait (Pd_F), et serait nécessaire (Po_n).

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Porte(a)` | H1_u : modèle 2 ; Pn_i : `{a, b} / {a, c}` de T73 ; Pc : `{a}`, `u → a`, `Porte(a)` ; (b_L4) : la chaîne, sans la situation vide, toute porteuse |
| (b) | modèle 1, `Porte(a)` | H1_p : modèle 2 ; (c′_tot) : `{a} / {b}` de T73 ; Pn_i : `{a, b} / {a}`, `b → a` dans `r`, `Porte(a)` partout ; Pc, (b_L4) : comme en (a) |
| (c) | modèle 1, `Porte(a)` | H1_r : modèle 2 ; Po_n : modèle 2, `Porte(a)` |
| (d) | modèle 2, `Porte(a)` | Pd : modèle 1 ; Po_c : modèle 1, `Porte(a)` |
| (e) | modèle 1 | Pd_F : modèle 2 ; Po_n : modèle 2, `Porte(a)` |

**À contrôler par le vérificateur**, non comptée comme route : H1_F donne `G` avec N. S'il n'existait aucun être nécessaire, la logique ne vaudrait pas dans `r` (H1_F) ; or elle y vaut (N) ; donc `G`. Modèle 1 ; sans H1_F, modèle 2. `G` rend H1_F vraie : sous N, elle équivaut à `G`. Le recontrôle a dit valide, à la main, le passage de cette lecture et de N à `G` ; la rédaction, les deux modèles et l'équivalence restent à contrôler.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (a), (b), SOUS la lecture de travail M6-2, par L4 ; les modèles et témoins où un être nécessaire porte un mot de M6, SOUS la lecture de travail M6-2. Conséquence. (d) et (e) se répondent : (e) dit que seul du nécessaire porte, et que quelque chose porterait s'il n'y avait rien de nécessaire ; (d), que rien de nécessaire ne porte, et qu'un être nécessaire, s'il existait, le devrait. (d) n'emploie pas H1_r ; (c) l'emploie. `G` rend Pd_F vraie, comme `¬G` rend Pd vraie. Le miroir de (b) est déjà au registre : une situation vide donne `□¬G` (T10). **Coûte à** qui tient H1 pour un argument vers `G` sans dire Po_n, ou les prémisses de L4, ou qu'il prend H1_F, qui revient à affirmer `G`.

## T75. Nombres, lois, énoncés, valeurs : des êtres nécessaires ?

Énoncé et preuve. RC, pour chaque sorte `K`.

- **(a)** K_e, K_i, K_c : `G`. Une chose de sorte `K` existe quelque part (K_e), donc dans toute situation (K_i), sans cause dans aucune (K_c) ; elle ne dépend alors de rien (T12 (e)) : elle est nécessaire (D2).
- **(a′)** K_e, K_i, Pn_i, Pc partout, (b_L4) : `G`. Les deux premières donnent un inévitable ; L4. K_c n'est plus nécessaire, mais l'être trouvé peut ne pas être l'abstrait dont on part.
- **(a″)** K_e et Pr_c lues dans `r`, K_c : `G`. La chose de sorte `K` n'a pas de cause (K_c), donc n'est pas contingente (Pr_c) ; sans cause dans aucune situation, elle ne dépend de rien (T12 (e)) : elle est nécessaire. K_i n'y entre pas.
- **(g)** K_F, K_i, K_c : `G`. S'il n'existait aucun être nécessaire, une chose de sorte `K` existerait (K_F), et (a) donnerait `G`.
- **(h)** Exv, En_V, et K_i, K_c pour `Valeur` : `G`. Une chose a une valeur (Exv), donc une chose de sorte `Valeur` existe (En_V) ; puis (a).
- **(b)** NecK, K_0 : `□¬G`. Un être nécessaire serait de sorte `K` dans une situation (NecK) et inévitable (D2), contre K_0. T3d.
- **(b′)** NecK, K_p, H3_L : `□¬G`. Un être nécessaire serait de sorte `K`, donc non personnel (K_p), et personnel (H3_L). En clair : s'il n'y a de nécessaire que des abstraits, et que tout être nécessaire devrait être une personne, il n'y en a pas.
- **(b″)** NecK, K_a, H2_s, « un contingent existe dans `r` » : `¬G`, donc `□¬G` (T3d). S'il existait un être nécessaire, le contingent serait relié à l'un d'eux par des causes (H2_s) ; or cet être est de sorte `K` dans une situation (NecK), donc n'est cause de rien, nulle part (K_a).
- **(c)** K_e, K_i, K_c, K_p : il existe un être nécessaire non personnel, donc `¬`H3_L. Par (a) et K_p.
- **(d)** K_e, K_i, K_t, K_s : dans toute situation, une chose en connaît une autre ou elle-même. Mais ni `G`, ni une même chose qui connaît partout, n'en suivent.
- **(e)** « `a` est bon » n'entraîne l'existence d'aucune seconde chose ; de même « ceci est vrai », « cette loi vaut ».
- **(f)** T9 tient encore : joindre à la base de concevabilité des énoncés sans nom, comme le sont les hypothèses de M6 (H1_d aussi, si la logique n'y reçoit pas de nom), n'entraîne, si la base garde un modèle, `E(a)` pour aucun nom `a`.

Preuve de (d), seconde phrase : `{k, a} / {k, b}`, `a → k` dans `r`, `b → k` dans `s2`, `K(k)` partout, `Connaît(a, k)` dans `r`, `Connaît(b, k)` dans `s2`. Rien n'y est nécessaire. (e) Modèle 1, `Bon(a)`, `Valeur` vide : une seule chose. (f) Soit un modèle de la base ainsi étendue. Que chaque chose fiable n'y juge que `∃y (y = y)`, et chaque autre chose qui raisonne, que sa négation (L19 (b)) : aucune hypothèse de M6 ne change de valeur, et aucun jugement ne contient de nom. Donner alors au nom `a` un objet hors de tout domaine (§1), qui n'entre dans aucune extension : aucun énoncé sans ce nom ne change de valeur, et `E(a)` est faux.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `K(a)` | K_e : modèle 2 ; K_i : modèle 2, `K(a)` ; K_c : `{a, b} / {a}`, `b → a` dans `r`, `K(a)` partout |
| (a′) | modèle 1, `K(a)` | K_e : modèle 2 ; K_i : modèle 2, `K(a)` ; Pn_i : `{a, b} / {a, c}` de T73, `K(a)` partout ; Pc : `{a}`, `u → a`, `K(a)` ; (b_L4) : la chaîne, sans la situation vide, toute `K` |
| (a″) | modèle 1, `K(a)` | K_e : `{a, b} / ∅`, `a → b`, `b → a`, `K` vide ; K_c : le même, `K(a)` ; Pr_c : modèle 2, `K(a)` |
| (g) | modèle 1 | K_F : modèle 2 ; K_i, K_c : ceux de (a) |
| (h) | modèle 1, `Bon(a)`, `Valeur(a)` | Exv : modèle 2 ; En_V : modèle 2, `Bon(a)` ; K_i : modèle 2, `Bon(a)`, `Valeur(a)` ; K_c : `{a, b} / {a}`, `b → a` dans `r`, `Valeur(a)` partout, `Bon(a)` dans `r` |
| (b) | modèle 2, `K(a)` | NecK : modèle 1 ; K_0 : modèle 1, `K(a)` |
| (b′), lecture K | modèle 2, `K(a)` | NecK : modèle 1, `Connaît(a, a)` ; K_p : modèle 1, `K(a)`, `Connaît(a, a)` ; H3_K : modèle 1, `K(a)` |
| (b″) | modèle 2, `K` vide | NecK : 𝔑, `K` vide ; K_a : 𝔑, `K(g)` ; H2_s : `{a, b} / {a}`, sans cause, `K(a)` ; le contingent : modèle 1, `K(a)` |
| (c) | modèle 1, `K(a)` | K_e, K_i, K_c : ceux de (a) ; K_p : modèle 1, `K(a)`, `Connaît(a, a)` |

Niveau : RC ; modèle. Statut : (a), (a′), (a″), (c), (g), (h) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, SOUS la lecture de travail M6-2 ; (b), (b′), (b″) et la première phrase de (d) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; le reste DÉMONTRÉ ; les modèles et témoins où un être nécessaire porte un mot de M6, SOUS la lecture de travail M6-2. (f) porte sur la base de concevabilité (D17), que cette lecture ne touche pas.

Conséquence. Si des nombres existent partout et sans cause, alors `G` est vrai au sens de D1, par un être nécessaire qui n'est pas personnel, si K_p (c) ; qu'un autre le soit n'est pas exclu. D1 ne demande rien de plus. L'instant (M3), la loi (M1) et la valeur (M5) suivent le même schéma ; prendre une loi pour une chose rouvre donc la question « pourquoi existe-t-elle ? ». Nb ferme (a) pour les nombres et, seule, ne donne pas `¬G`. (b″) ne tient que si K_a est lue à travers les situations : si elle ne valait que dans la situation où la chose est de sorte `K`, la route tomberait (𝔑, `K(g)` dans `s2` seulement). `G` rend K_F vraie ; `¬G` rend vraies NecK et H2_s. (e) ne contredit pas (h) : En_V est une hypothèse, que le mot « bon » ne donne pas. **Coûte à** qui conclut des nombres à un Dieu personnel ; et **à** qui admet des abstraits partout et sans cause tout en tenant `¬G`.

## T76. Les lectures de « fiable » sont séparées

Énoncé. (a) Fi_P entraîne Fi_J ; Fi_D entraîne Fi_J. (b) Fi_J n'entraîne ni Fi_P, ni Fi_D ; aucune des deux n'entraîne l'autre. (c) Fi_R est vraie dans tout modèle, et n'entraîne pas qu'une chose soit fiable. (d) Aucun ensemble `Δ` d'énoncés sans mot de M6, qui a un modèle où une chose existe dans `r`, ne donne Exf ni sa négation. (e) Fi_H entraîne Fi_J ; une chose Fi_J est Fi_D ou Fi_H, jamais les deux ; ni Fi_H ni Fi_P n'entraîne l'autre. (f) Ni Fi_J ni Fi_Φ n'entraîne l'autre.

En clair : que les règles soient bonnes ne dit pas que nous les suivions ; que nous jugions bien ne dit ni pourquoi, ni que ce soit prouvé.

Preuve. (a) Par définition. (b) Fi_J sans Fi_P : `{a} / {a}`, `Fiable(a)` dans `r`, `Erre(a)` dans `s2`. Fi_D sans Fi_P : `{a, g} / {a, g}`, `g → a` partout, `Vise(g, a, a)` et `Fiable(a)` dans `r`, `Erre(a)` dans `s2`. Fi_P sans Fi_D : modèle 1, `Fiable(a)`. (c) Correction (§1) ; modèle 1, `Erre(a)`. (d) Dans ce modèle, L19 : rien n'y juge, puis tout y est fiable ; `Δ` reste vrai. (e) Par définition : la condition ajoutée par Fi_H est la négation de celle qu'ajoute Fi_D. Fi_J sans Fi_H : 𝔑, `Fiable(c)`, `Vise(g, c, c)`, qui est aussi Fi_P sans Fi_H. Fi_H sans Fi_D : modèle 1, `Fiable(a)`. Fi_H sans Fi_P : `{a} / {a}`, `Fiable(a)` dans `r`, `Erre(a)` dans `s2`. (f) Fi_J sans Fi_Φ : modèle 2, `a` juge `∃y (y = y)`, `∀y (y = y)` et `∃x □E(x)`, qui est faux ; `Φ` ne contient que le dernier. Fi_Φ sans Fi_J : modèle 2, `a` juge `∃y (y = y)` et les négations des deux premiers ; `Φ` ne contient que `∃y (y = y)`.

Niveau : RC ; modèle. Statut : DÉMONTRÉ, les modèles SOUS la lecture de travail M6-2. Conséquence. Fi_D et Fi_H se partagent les choses fiables : élire l'une donnerait Sds par le mot, élire l'autre, Sh. Fi_E n'est pas atteinte par des énoncés sans mot de M6 : établir une fiabilité demande une prémisse qui en parle. **Coûte à** qui passe de « la logique est sûre » à « nous raisonnons sûrement ».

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

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail M6-2. Conséquence. Aucune option ne donne la fiabilité par elle-même, et aucune ne l'ôte. Il faut chaque fois une prémisse qui fasse le pont (T78). **Coûte à** qui dit « sans Dieu, pas de raison fiable », ou « avec Dieu, la raison est assurée », comme si cela suivait des mots.

## T78. Ce qui donnerait une raison fiable, selon qu'il existe un être nécessaire

Énoncé et preuve. RC, par application directe.

- **(a)** `G`, H3_K, Vrc, Exr : Exf. Un être nécessaire existe et connaît quelque chose ; ce qui raisonne est fiable.
- **(b)** `G`, non-H3_K, Ord, Exr : Exf. De même, avec un être nécessaire qui ne connaît rien.
- **(c)** Exh, Tri : Exf. Une chose contingente raisonne sans dessein ; ce qui jugeait mal a disparu.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Connaît(g, g)`, `Fiable(c)` | `G` : modèle 2, `Erre(a)` ; H3_K : modèle 1, `Erre(a)` ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Exr : modèle 1, `Connaît(a, a)` |
| (b) | 𝔑, `Fiable(c)` | `G` : modèle 2, `Erre(a)` ; non-H3_K : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Ord : modèle 1, `Erre(a)` ; Exr : modèle 1 |
| (c) | modèle 2, `Fiable(a)` | Exh : modèle 2 ; Tri : modèle 2, `Erre(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, `G` comprise en (a), (b) ; les modèles et témoins où un être nécessaire porte un mot de M6, SOUS la lecture de travail M6-2. (a) et (b) valent pour chacune des trois lectures de « personnel » (D32), si c'est la même partout (M6-10). Conséquence. Chaque ligne doit une prémisse de pont : la véracité, l'ordre, ou le tri. Aucune n'est établie. Aucune ne dit qui garantit : leurs modèles communs sont au cas 4 de D49. Avec Gar_d, (a) donne le cas 1 pour une chose fiable ; (b) donne le cas 2 si l'on y met partout « Pers_K, Pers_C ou Pers_F » à la place de Pers_K, et sinon le cas 1 ou 2, car qui ne connaît rien peut choisir ou viser. Qui affirme « aucune garantie » doit Exf et la négation de Gar ; qui ne fait qu'écarter Gar ne doit rien, et n'a pas d'option. (a) et (b) ont `G` parmi leurs prémisses ; Exf obtenue par elles ne peut pas entrer en T79 sans cercle de prémisse (T82 (b)). (c) n'a ni `G` ni `¬G` : Exf obtenue par elle peut entrer en T79 comme en T80. La comparaison de ces charges n'est pas formulée : aucune charge n'est définie (M9). **Coûte à** qui demande à l'autre camp son pont sans montrer le sien.

## T79. De la fiabilité vers `G`

Énoncé et preuve. RC. Tout se lit dans `r`, sauf Pc et Pn_i.

- **(a)** Exf, Gar, Gar_n : `G`. La chose fiable a un garant qui existe, et il est nécessaire.
- **(a′)** Exf, Gar_F, Gar_n : `G`. S'il n'existait aucun être nécessaire, elle aurait un garant (Gar_F), qui serait nécessaire (Gar_n).
- **(a″)** Exf, Gar_N : `G`. Un de ses garants est nécessaire.
- **(b)** Exf, Sds, Dn : il existe un être nécessaire Pers_F (GP_F), donc `G`. Elle a un dessein : une chose qui existe la vise en la produisant, sans qu'il soit dit à quelle fin ; celle-ci est nécessaire. C'est l'argument « une origine sans dessein mine la raison ; or nous raisonnons bien ».
- **(b′)** Exfc, Sds_c, Dn : GP_F, donc `G`. Comme (b), pour ce qui est contingent.
- **(b″)** Exf, Sds_F, Dn : `G`. S'il n'existait aucun être nécessaire, elle aurait un dessein (Sds_F), donc serait visée par un être nécessaire (Dn).
- **(c)** Exf, Min : `G`.
- **(d)** Exf, Min_P : il existe un être nécessaire qui connaît quelque chose (GP_K), donc `G`.
- **(e)** Exfs, le lot : `G`. La chose fiable sans cause n'est pas contingente (Pr_c), donc inévitable ; si elle dépendait ailleurs de quelque chose, elle en dépendrait dans `r` (Pc, Pn_i), où elle n'a pas de cause ; T12 (e). Comme T65 (c).
- **(f)** Exe, Tri_0 : `G`. S'il n'existait aucun être nécessaire, rien n'errerait.
- **(g)** Exec, Tri, Dn_r : `G`. Ce qui erre n'est pas sorti du tri, donc a un dessein (Tri) ; un être nécessaire le vise (Dn_r).
- **(h)** Exf, Min_I : il existe un être nécessaire qui ne connaît rien (non Pers_K), donc `G`.
- **(i)** Exf, V_R, Fnd, O_F : `G`. La chose fiable est bonne (V_R), donc une chose a une valeur (Exv) ; T65 (a).

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 1, `Fiable(a)`, `Garantit(a, a)` | Exf : modèle 2 ; Gar : modèle 2, `Fiable(a)` ; Gar_n : modèle 2, `Fiable(a)`, `Garantit(a, a)` |
| (a′) | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Gar_F : modèle 2, `Fiable(a)` ; Gar_n : modèle 2, `Fiable(a)`, `Garantit(a, a)` |
| (a″) | 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)` | Exf : modèle 2 ; Gar_N : modèle 2, `Fiable(a)` |
| (b) | 𝔑, `Fiable(c)`, `Vise(g, c, c)` | Exf : modèle 2 ; Sds : modèle 2, `Fiable(a)` ; Dn : `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)` |
| (b′) | 𝔑, `Fiable(c)`, `Vise(g, c, c)` | Exfc : modèle 2 ; Sds_c : modèle 2, `Fiable(a)` ; Dn : comme en (b) |
| (b″) | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Sds_F : modèle 2, `Fiable(a)` ; Dn : comme en (b) |
| (c) | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Min : modèle 2, `Fiable(a)` |
| (d) | modèle 1, `Fiable(a)`, `Connaît(a, a)` | les mêmes |
| (e) | modèle 1, `Fiable(a)` | Exfs : la chaîne ; Pr_c : modèle 2, `Fiable(a)` ; Pc : `{a} / {a}`, `Fiable(a)`, `u → a` dans `s2` ; Pn_i : `{a} / {a, b}`, `Fiable(a)`, `b → a` dans `s2` |
| (f) | modèle 1, `Erre(a)` | Exe : modèle 2 ; Tri_0 : modèle 2, `Erre(a)` |
| (g) | 𝔑, `Erre(c)`, `Vise(g, c, c)` | Exec : modèle 2 ; Tri : modèle 2, `Erre(a)` ; Dn_r : `{a, c} / ∅`, `a → c`, `Erre(c)`, `Vise(a, c, c)` |
| (h) | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Min_I : modèle 2, `Fiable(a)` |
| (i) | modèle 1, `Fiable(a)`, `Bon(a)`, `Tient(a, a)` | Exf : modèle 2 ; V_R : modèle 2, `Fiable(a)` ; Fnd : modèle 2, `Fiable(a)`, `Bon(a)` ; O_F : le même, `Tient(a, a)` |

Non comptée comme route : Exf, Gar_F et Gar_nF donnent aussi `G`, et `G` rend vraies Gar_F et Gar_nF ensemble, comme `¬G` rend vraies Gar_d et Gar_0 en T80 (a).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (e), SOUS la lecture de travail M6-2 ; les modèles et témoins où un être nécessaire porte un mot de M6, SOUS la lecture de travail M6-2. (d) et (h) valent pour chacune des trois lectures de « personnel », si c'est la même partout (M6-10). Conséquence. En (b), Sds ne donne qu'un être qui vise, non un être nécessaire : il faut Dn. Sous Exf, ou sous Exe, les autres prémisses de (c), (f), et de (d), (h) lues vers leur conclusion propre, équivalent à cette conclusion : ces routes sont leur conclusion récrite, et restent informatives par Exf ou Exe. `G` rend vraies aussi Gar_F en (a′) et Sds_F en (b″). En (e), la fiabilité ne travaille pas. **Coûte à** qui présente Sds seule comme un argument vers `G`.

## T80. De la fiabilité, ou de l'erreur, vers `¬G`

Énoncé et preuve. RC. Dans `r`. Chaque ligne donne `¬G`, puis `□¬G` par T3d.

- **(a)** Exf, Gar_d, Gar_0. S'il existait un être nécessaire, l'un d'eux garantirait la chose fiable, ce que Gar_0 exclut.
- **(b)** Exfc, Dv, Sh. S'il en existait un, la chose contingente et fiable aurait un dessein, ce que Sh exclut.
- **(b′)** Exf, Dv_n, Sh_0. S'il en existait un, l'un d'eux viserait la chose fiable en la produisant (Dv_n), ce que Sh_0 exclut.
- **(b″)** Exfc, Dv, Dn, non-H3_F. S'il en existait un, la chose contingente et fiable aurait un dessein (Dv), visé par un être nécessaire (Dn), qui serait Pers_F, contre non-H3_F.
- **(c)** Exf, Min′. S'il en existait un, rien ne serait fiable.
- **(d)** Exe, Vrc, H3_K. S'il en existait un, il connaîtrait quelque chose (H3_K), et ce qui raisonne serait fiable (Vrc) ; or une chose erre. C'est l'argument de l'erreur.
- **(d′)** Exe, Vrc, Ord. De même, sans H3_K : qu'il connaisse quelque chose ou non, il rendrait fiable tout ce qui raisonne.
- **(d″)** Exe, Ord, non-H3_K. De même, pour qui tient qu'il ne connaît rien.
- **(e)** NF, Fidep. S'il en existait un, il serait fiable, donc aurait une cause, contre D2.
- **(f)** Fidep, Fsc. S'il en existait un, il serait sans cause (D2), donc fiable (Fsc), donc causé (Fidep). Ensemble, ces deux prémisses équivalent à Pr dans `r`.
- **(g)** Uf, Fidep. Tout ce qui existe est fiable, donc causé : Pr dans `r`, et un être nécessaire n'a pas de cause (D2). La réciproque ne vaut pas.
- **(h)** NF, Sds, Lim_F1c. S'il en existait un, il serait fiable (NF), donc aurait un dessein (Sds), donc une cause (Lim_F1c), contre D2. Avec Sds_c à la place de Sds, elle tombe : modèle 1, `Fiable(a)`.
- **(i)** Exf, V_R, Dép, O_D. La chose fiable est bonne (V_R) ; T66 (a).
- **(j)** Exe, Vrc_B, H4_V. S'il en existait un, il serait bon (H4_V), et ce qui raisonne serait fiable (Vrc_B) ; or une chose erre.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 2, `Fiable(a)` | Exf : modèle 1 ; Gar_d : modèle 1, `Fiable(a)` ; Gar_0 : modèle 1, `Fiable(a)`, `Garantit(a, a)` |
| (b) | modèle 2, `Fiable(a)` | Exfc : modèle 1 ; Dv : 𝔑, `Fiable(c)` ; Sh : 𝔑, `Fiable(c)`, `Vise(g, c, c)` |
| (b′) | modèle 2, `Fiable(a)` | Exf : modèle 1 ; Dv_n : 𝔑, `Fiable(c)` ; Sh_0 : 𝔑, `Fiable(c)`, `Vise(g, c, c)` |
| (b″) | modèle 2, `Fiable(a)` | Exfc : modèle 1 ; Dv : 𝔑, `Fiable(c)` ; Dn : `{g, c, d} / {g}`, `g → c`, `c → d`, `Fiable(d)`, `Vise(c, d, d)` ; non-H3_F : 𝔑, `Fiable(c)`, `Vise(g, c, c)` |
| (c) | modèle 2, `Fiable(a)` | Exf : modèle 1 ; Min′ : modèle 1, `Fiable(a)` |
| (d) | modèle 2, `Erre(a)` | Exe : modèle 1, `Connaît(a, a)` ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; H3_K : modèle 1, `Erre(a)` |
| (d′) | modèle 2, `Erre(a)` | Exe : modèle 1 ; Vrc : modèle 1, `Connaît(a, a)`, `Erre(a)` ; Ord : modèle 1, `Erre(a)` |
| (d″) | modèle 2, `Erre(a)` | Exe : modèle 1 ; Ord : modèle 1, `Erre(a)` ; non-H3_K : modèle 1, `Connaît(a, a)`, `Erre(a)` |
| (e) | modèle 2 | NF : modèle 1 ; Fidep : modèle 1, `Fiable(a)` |
| (f) | `{a, b} / ∅`, `a → b` et `b → a` dans `r` | Fsc : modèle 1 ; Fidep : modèle 1, `Fiable(a)` |
| (g) | `{a} / ∅`, `u → a`, `Fiable(a)` | Uf : modèle 1 ; Fidep : modèle 1, `Fiable(a)` |
| (h) | modèle 2 | NF : modèle 1 ; Sds : modèle 1, `Fiable(a)` ; Lim_F1c : le même, `Vise(a, a, a)` |
| (i) | modèle 2, `Fiable(a)`, `Bon(a)` | Exf : modèle 1 ; V_R : modèle 1, `Fiable(a)` ; Dép : modèle 1, `Fiable(a)`, `Bon(a)` ; O_D : le même, `Tient(a, a)` |
| (j) | modèle 2, `Erre(a)` | Exe : modèle 1, `Bon(a)` ; Vrc_B : modèle 1, `Bon(a)`, `Erre(a)` ; H4_V : modèle 1, `Erre(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; les modèles et témoins où un être nécessaire porte un mot de M6, SOUS la lecture de travail M6-2. (d), (d′) et (d″) valent pour chacune des trois lectures de « personnel », si c'est la même partout (M6-10). Conséquence. (c) est le miroir exact de T79 (c) ; (a), (b) et (e) répondent aux mêmes lettres sans en être les miroirs exacts : Gar_d et Dv portent la condition « s'il existe un être nécessaire », que Gar et Sds n'ont pas, Sh exclut tout dessein, et (e) n'emploie pas le lot ; (d) répond à T79 (d), qui part, elle, d'une raison fiable. Sans H3_K ni Ord, (d) donne seulement qu'aucun être nécessaire n'est Pers_K : l'erreur ne touche pas un être nécessaire qui ne connaît rien. Toutes, sauf (f) et (g), ont une prémisse que `¬G` rend vraie ([hypothèses](hypotheses.md), C) ; cela tient à l'écriture. Sous Exf, ou sous Exe, les autres prémisses de (a), (b′), (c), (d), (d′), (d″) et (j) équivalent ensemble à `¬G`, comme Min à `G` en T79 (c) : ces routes sont leur conclusion récrite, et restent informatives par Exf ou Exe. **Coûte à** qui tient « l'histoire de nos facultés suffit à les expliquer » (Sh) pour un argument vers `¬G` sans dire Dv.

## T81. Une fiabilité non établie ne donne aucun camp

Énoncé. (a) Celui qui tient `¬G`, et rien qui contienne un mot de M6, ne peut pas en démontrer que sa raison est fiable. (b) Celui qui tient `G`, de même. (c) Ni l'un ni l'autre ne se contredit en tenant sa raison pour fiable. (d) « D'une origine sans dessein, une raison fiable est peu probable » : **non démontré**, ni son miroir, « d'un être nécessaire dont rien ne dit qu'il veuille que nous jugions juste, une raison fiable est peu probable ». Que nous ayons plus de chances d'être fiables si `G` que si `¬G`, ou l'inverse : **non formulé** ici.

En clair : « tu ne peux pas prouver que ta raison est bonne » vaut contre les deux camps ; et cela ne montre pas qu'elle est mauvaise.

Preuve. (a), (b) T76 (d), `Δ` étant `{¬G, E1}`, puis `{G, E1}` : modèles 2 et 1. (c) Modèle 2, `Fiable(a)` ; modèle 1, `Fiable(a)`. (d) Le cadre n'a pas de mesure sur les situations, et rien ne la fixe. Chaque moitié n'a donc de sens qu'une fois une mesure posée. La comparaison demande davantage : `G` a la même valeur dans toutes les situations d'un modèle (T7), donc aucune mesure sur les situations ne la porte.

Niveau : modèle. Statut : (a) à (c) DÉMONTRÉ, SOUS la lecture de travail M6-2 ; (d) **non démontré** pour chaque moitié, **non formulé** pour la comparaison. Conséquence. L'argument qui « mine » une position retire, au mieux, un appui à qui la tient ; il ne la rend pas fausse. Il demande de plus une règle qui dise quand une croyance perd son appui : elle n'est pas inscrite ici. Pour en tirer `G`, il faut Min, qui est une autre thèse. De même pour `G` et Min′. **Coûte à** qui passe de « non établi » à « faux ».

## T82. Les cercles, des deux côtés

Énoncé. (a) Exf, ou une hypothèse qui l'entraîne, est une prémisse de T79 (a) à (e), (h), (i), et de T80 (a) à (c), (i), lignes accentuées comprises ; non de T79 (f), (g), ni de T80 (d) à (f), (h), (j) ; en T80 (g), Uf la donne avec E1. (b) Établir Exf à partir de `G` obtenu par T79 (a), (a′), (a″), (b), (b″), (c), (d), (h) ou (i) est donc un cercle de prémisse ; à partir de `¬G` obtenu par T80 (a), (b′), (c) ou (i) aussi. Par T79 (b′), (e) ou T80 (b), (b″), la prémisse, Exfs ou Exfc, donnait déjà Exf : l'établir ainsi n'apprend rien. (c) La démonstration de Fi_R, la correction, est un cercle de règle. Celui qui démontre que sa propre raison est fiable fait un cercle d'emploi. Une démonstration d'Exf n'est ni l'un ni l'autre par sa seule forme : elle conclut sur une chose, sans dire laquelle. (d) Sous Rj1 et Rj2, et si les établissements ont un premier, rien n'est établi par un raisonnement.

En clair : *établir* que la raison est fiable par un être que cette fiabilité a servi à établir, c'est tourner en rond ; par une histoire naturelle établie de même, aussi. Cela ne dit rien de la garantie elle-même, qui peut exister sans être établie. Et si l'on exige que la raison soit prouvée fiable avant de s'en servir, et que seul un raisonnement le prouve, plus personne n'établit rien par raisonnement.

Preuve. (a) Lecture des tables ; Exfc et Exfs entraînent Exf ; modèles communs de T79 (f), (g) et de T80 (d) à (f), (h), (j), où rien n'est fiable. (b) D50 : une chaîne de démonstrations se lit comme une seule. (c) D50 ; la correction se démontre en RC, dont elle conclut que les règles sont fiables ; Exf dit « une chose ». (d) Numérotons les établissements dans leur ordre. Si l'un est fait par un raisonnement, soit `n` le premier de cette sorte. Par Rj1, la fiabilité de ce raisonnement est établie avant `n` ; par Rj2, elle l'est par un raisonnement : `n` n'est pas le premier. Contradiction.

Niveau : RC, dans le langage d'analyse. Statut : (a) à (c) DÉMONTRÉ, les modèles de (a) où un être nécessaire porte un mot de M6 SOUS la lecture de travail M6-2 ; (d) DÉMONTRÉ SOUS HYPOTHÈSES Rj1, Rj2, et « les établissements ont un premier ». Conséquence. Un cercle n'est pas une réfutation : la conclusion peut être vraie. T78 (a) garde un sens pour qui tient `G` par une route où Exf n'entre pas ; mais toute route s'établit en raisonnant, et la remarque de T83 (c) demeure. **Coûte à** qui oppose le cercle à l'autre camp seulement.

## T83. Cet examen présuppose-t-il ce qu'il examine ?

Énoncé. (a) Aucun résultat de M0 à M5 n'a Exf, ni Exr, pour prémisse. (b) Un résultat démontré est vrai dans tout modèle de ses prémisses, y compris là où rien ne raisonne. (d) Qui juge « aucun jugement n'est juste », ce jugement compris, ne juge pas juste : l'énoncé est faux si un autre jugement est juste, et n'a pas de valeur sinon. « La plupart des jugements ne sont pas justes » peut être jugé, et juste. (e) Exf est compatible avec `G` et avec `¬G`.

Remarque (c), non démontrée. Qu'un résultat soit *établi pour nous* demande que ses pas aient été suivis correctement. Cela porte sur ces pas, non sur qui les suit : ce n'est pas Fi_J, et ce n'est pas établi ici. C'est **Suivi**, nommé à part ([définitions](definitions.md), D50) : ni une prémisse d'un résultat, ni Exf, ni une conséquence d'Exf.

En clair : l'examen suppose que ses pas sont suivis correctement, non que nous raisonnons bien d'ordinaire. Il le suppose pour lire les preuves, pas dans les preuves. Et il le suppose pour tous.

Preuve. (a) Ces mots n'y figurent pas (D47, D48), et rien ne les suppose en silence : si les prémisses d'un résultat ont un modèle, elles en ont un où rien ne juge (L19 (a)) ; Exr et Exf y sont fausses. (b) Correction étendue (§1) ; modèle 1 et modèle 2, où rien ne juge. (c) Distinction de D50 : la règle est employée, non affirmée. (d) Dans le langage d'analyse, D47 ne permettant pas de l'écrire. Supposons que l'on juge `ψ`, « aucun jugement n'est juste ». Si `ψ` était vrai, ce jugement serait juste, contre `ψ`. Si `ψ` est faux, un jugement est juste, et ce n'est pas celui-là : il en faut un autre. S'il n'y en a pas, `ψ` n'est ni vrai ni faux. Pour « la plupart » : trois jugements, dont celui-là, deux faux ; il est vrai, et juste. (e) Modèles 1 et 2, `Fiable(a)`.

Niveau : RC ; modèle. Statut : (a) DÉMONTRÉ, SOUS la lecture de travail M6-2 ; (b) DÉMONTRÉ ; (e) DÉMONTRÉ, son modèle 1 sous la même lecture ; (d) DÉMONTRÉ dans le langage d'analyse, où un énoncé peut n'avoir pas de valeur ; (c) est une remarque sur l'emploi, sans statut. Conséquence. Juger que rien n'est jugé juste ne peut pas être juste ; juger que la plupart ne l'est pas, si. Admettre Exf retirerait une prémisse à refuser à T79 (a), (a′), (a″), (b), (b″), (c), (d), (h), (i) et à T80 (a), (b′), (c), (i), et ne trancherait rien. (a) parle des prémisses, non de qui les lit : elle ne dit pas que l'examen soit exempt de la question. **Coûte à** qui ferait de « tu raisonnes, donc… » un argument pour son camp.

## T84. La raison remonte-t-elle à sa source ?

Énoncé. (a) Exf, Or_Fi, L7 : un être nécessaire est fiable, donc raisonne. (b) Exe, Or_Er, L7 : un être nécessaire erre. (c) Exf, Or_Fi, Fidep, (b) et les choix successifs n'ont aucun modèle.

Preuve. RC. (a), (b) L16 (a), `Q` étant `Fiable`, puis `Erre`. (c) Une chose fiable a une cause (Fidep), donc une cause plus haute fiable (Or_Fi), et ainsi de suite : une suite de dépendances sans dernier terme, contre (b).

Modèles communs : (a) 𝔑, `Fiable(g)`, `Fiable(c)` ; (b) 𝔑, `Erre(g)`, `Erre(c)`. Témoins : pour (a), ceux de T67 (a), `Fiable` pour `Bon`, par L19 (b) ; pour (b), les mêmes, `Erre` pour `Fiable`. Sans Or_Fi : 𝔑, `Fiable(c)`. Pour les choix successifs, aucun modèle écrit, comme en M5.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne, SOUS la lecture de travail M6-2. Conséquence. La règle « le plus ne vient pas du moins » fait remonter la justesse à un premier terme, et l'erreur aussi. Ce n'est pas une route de plus vers `G` : L7 la donne déjà avec E1. **Coûte à** qui prend Or_Fi sans dire pourquoi il refuse Or_Er.

## T85. Ce qui ne tient pas ensemble

Énoncé. N'ont aucun modèle : (a) Exf, Min et Min′ ; (b) Exf, Gar, Gar_n et Gar_0 ; (c) H1_r, Po_n et Po_c ; (d) Sv, avec H1_p, Vid ou En ; (e) H1_r, Po_n et H1′ ; (f) sous `¬G` : Exf, Gar et Gar_n ; (g) sous `G` : Exf, Gar_d et Gar_0.

Preuve. RC. (a) T79 (c), T80 (c). (b) Le garant est nécessaire, et ne l'est pas. (c) Ce qui porte est nécessaire et contingent. (d) T72 (c), T73 (c). (e) T74 (c) donne `G` ; H1′ avec T9 donne `¬G`, et la condition de T9 tient (T75 (f)). (f), (g) T79 (a), T80 (a).

Statut : DÉMONTRÉ. Conséquence. (f) et (g) disent chacune trois énoncés dont un camp doit refuser un : le partisan de `¬G`, que toute fiabilité a un garant, ou que seul du nécessaire garantit ; le partisan de `G`, que tout tient à l'être nécessaire, ou que rien n'y tient ; ou l'un et l'autre, Exf.

## Récapitulation

| Vers | Par la logique | Par les abstraits | Par une garantie | Par l'origine | Par une conséquence directe | Par la cause | Par la valeur |
|---|---|---|---|---|---|---|---|
| `G` | T74 (a), (b), (c), (e) | T75 (a), (a′), (a″), (g), (h) | T79 (a), (a′), (a″) | T79 (b), (b′), (b″), (g) | T79 (c), (d), (f), (h) | T79 (e) | T79 (i) |
| `¬G` | T74 (d) | T75 (b), (b′), (b″) | T80 (a) | T80 (b), (b′), (b″), (h) | T80 (c), (d), (d′), (d″), (j) | T80 (e), (f), (g) | T80 (i) |

Aucune route n'a ses prémisses établies. Leur nombre dépend du découpage. Hors compte : H1_F avec N (T74) ; Exf, Gar_F et Gar_nF (T79). Compte et réserve : [bilan](bilan.md).

## Pas fragiles

1. T72 (c) et T73 (c) reposent sur N, lue dans la situation vide. Qui refuse N refuse T72 en entier.
2. T82 (d) : la numérotation des établissements ; une suite sans premier terme y échapperait.
3. T83 (d) est écrit hors du langage de D47, là où un énoncé peut n'avoir pas de valeur ; « juger que… » y porte sur des jugements.
4. T84, par L16 : les choix successifs n'ont pas de témoin.
5. `Porte` et `Garantit` ont peu de contenu : une route valide n'y dit pas ce que l'on affirme.

## Contrôle mécanique

Un contrôle borné n'est pas une preuve. Les lignes d'origine de T74, T75, T78, T79 et T80, et les vingt routes ajoutées au débat, ont été contrôlées par les scripts du vérificateur ([annexes](../../annexes/verifications.md), « M6, réplique (2026-12-24) » et « M6, recontrôle (2026-12-24) ») : ni contre-modèle, ni prémisse inutile. Les scripts du formalisateur et des autres membres ne sont pas versés au dépôt : rien ne s'appuie sur eux. À la main seulement : les choix successifs ; les chaînes infinies (témoins de (b_L4) et de Exfs) ; `Juge` lui-même, vu par des nombres de jugements ; L19 (b), (c) ; T72 ; T75 (f) ; T81 ; T82 (c), (d) ; T83 ; T12 (e) et M5-8, relus pour les mots de M6 ; Mth, Rj1 et Rj2 ; que H1_F et N donnent `G` (T74).
