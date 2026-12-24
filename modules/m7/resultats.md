---
title: "Question de Dieu : M7, résultats"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, resultats]
status: draft
updated: 2026-12-24
---

# Résultats de M7

Écrits par le formalisateur ; ni attaqués, ni contrôlés par le vérificateur à ce jour. Chaque résultat repose sur D51 à D58 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L19 et de T85.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; énoncés et refus aux [hypothèses](hypotheses.md), encodage aux [prémisses](premisses.md). « Dans `r` » : dans la situation réelle ; « partout » : dans toute situation possible.

**Lecture de travail M7-1**, non arbitrée. Les résultats sont écrits pour des bases d'intelligibilité et des observations où n'entrent pas les mots de M7 ; les lectures M4-2 (a) et M5-8 sont supposées de même pour leurs mots. Sans elle : *dans une observation*, une prémisse (« une chose affirme ») peut devenir établie, sous réserve, et aucune preuve ne change ; *dans une base*, T12 (e) est à refaire, comme en M6. Tout modèle où un être nécessaire porte un mot de M7 l'emploie : elle porte alors sur ce modèle, non sur la dérivation.

Conventions de M4 à M6. `{A} / {B}` : domaines de `r`, `s2` ; `x → y` : « `x` est cause de l'existence de `y` » ; causes et mots écrits pour `r`, sauf « dans `s2` » ou « partout » ; tout ce qui n'est pas dit est vide. `u` est hors de tout domaine. **Modèle 1**, `{a}` (`G` vrai) ; **modèle 2**, `{a} / ∅` (`¬G`) ; **𝔑**, `{g, c} / {g}`, `g → c` (`G` vrai). Notation ajoutée : **ℭ**, `{a, c} / ∅`, `a → c` (`¬G`), sœur de 𝔑 : la même chose causée `c`, une cause qui n'est pas nécessaire. Dans ℭ, `a` est un contingent sans cause, Pr_c y est fausse ; qui veut Pr_c prend « la chaîne ». « L4 », en prémisse : Pn_i, Pc partout, (b_L4). « H2 » : l'une de H2_s, H2_d, H2_u.

## L20. Les mots de M7 n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, étendu ou non aux mots de M4 à M6, reste un modèle quand on donne aux mots de M7 des extensions quelconques ; tout énoncé sans ces mots garde sa valeur. (b) Si des énoncés anciens, ou en ces mots nouveaux, ont un modèle où une chose existe, l'ajout d'un mot sans axiome n'y change rien.

En clair : parler de but, de fonction, de devoir ou de parole ne fait, à soi seul, pencher vers aucun camp.

Preuve. (a) Comme L15, L17 et L19. 1. Aucune définition de M7 ne contraint les domaines, la cause, ni un mot ancien. 2. La lecture de travail tient ces mots hors des bases (D18), donc hors de la dépendance (D19) et de la nécessité (D2). 3. Tout énoncé sans ces mots garde donc sa valeur, par récurrence sur sa forme. (b) Cas particulier de (a). D51, D54 et D57 n'emploient que `Vise` et `Bon` : L15 et L17 y suffisent.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail M7-1. Conséquence. D51 à D58 ne donnent ni `G` ni `¬G`. **Coûte à** qui tirerait `G`, ou `¬G`, du seul fait qu'on se propose des buts.

## L21. Le carré

Énoncé. Soit `P` un énoncé quelconque. (a) `P` et « si `¬G`, alors `¬P` » donnent `G`. (b) `P` et « si `G`, alors `¬P` » donnent `¬G`. (c) `¬P` et « si `¬G`, alors `P` » donnent `G`. (d) `¬P` et « si `G`, alors `P` » donnent `¬G`. (e) Dans (a), sous `P`, la conditionnelle équivaut à `G` ; de même, à leur conclusion, dans (b), (c), (d), sous leur première prémisse.

En clair : d'un même constat, « il y a un but » ou « il n'y en a pas », chaque camp a une route vers lui. Le constat ne départage pas : tout tient dans le « si ».

Preuve. Calcul propositionnel. (a) 1. `P`. 2. `¬G → ¬P`. 3. Supposons `¬G` ; par 2, `¬P`, contre 1. 4. Donc `G`. (b) De même, en échangeant `G` et `¬G`. (c), (d) : (a), (b), avec `¬P` pour `P`. (e) Dans (a), `G` rend l'antécédent faux, donc la conditionnelle vraie ; l'autre sens est (a). De même pour les autres.

Niveau : RC. Statut : DÉMONTRÉ. Conséquence. Qui plaide par « il y a un but, donc … » ou « il n'y a pas de but, donc … » doit l'appui de sa conditionnelle, et cet appui ne peut être sa conclusion. **Coûte à** qui présente le constat comme l'argument.

## T86. Chaque lecture, présente ou absente, avec et sans être nécessaire

Énoncé. (a) Pour chaque choix des lectures D, A, Fo, V et O qui sont présentes et des autres qui sont absentes dans `r`, soit trente-deux choix, il y a un modèle où `G` est vraie et un où `¬G` l'est. (b) Donc aucune des lectures n'en entraîne une autre, ni la négation d'une autre ; et ni `G` ni `¬G` n'en donne ou n'en exclut une.

En clair : on peut être là en vue de quelque chose sans rien se proposer, se proposer quelque chose sans être là en vue de rien, valoir sans l'un ni l'autre, être tenu sans que ce soit son but. Et cela, que Dieu existe ou non.

Preuve. (a) 1. Pour `G`, prendre 𝔑 ; pour `¬G`, prendre ℭ. 2. Ajouter l'atome de chaque lecture choisie, et rien pour les autres :

| Lecture | Dans 𝔑 (`G`) | Dans ℭ (`¬G`) |
|---|---|---|
| D | `Vise(g, c, c)` | `Vise(a, c, c)` |
| A | `Adopte(c, c)` | `Adopte(c, c)` |
| Fo | `Concourt(c, g)` | `Concourt(c, a)` |
| V | `Bon(c)` | `Bon(c)` |
| O | `Doit(c, c)` | `Doit(c, c)` |

3. Chaque atome rend vraie sa lecture et n'entre dans la définition d'aucune autre. 4. Lim_F1c, Lim_F1e, Pc, Pn_i, (b_L4) et H2_s sont vraies dans les soixante-quatre modèles : la séparation ne vient pas de leur absence. (b) Lecture de (a) : pour deux lectures, les quatre cas ont un modèle de chaque côté.

Niveau : modèle. Statut : DÉMONTRÉ, sans hypothèse ; pour Fo avec `G`, SOUS la lecture de travail M7-1, l'être nécessaire étant le second terme de `Concourt(c, g)`. Conséquence. La question « que devient le but selon chaque option ? » n'a pas de réponse tirée de la seule option : elle demande une lecture, et une prémisse de pont. **Coûte à** qui dit « sans Dieu, pas de but », ou « avec Dieu, pas de but à soi », comme si le mot le disait.

## T87. De quoi on demande le but

Énoncé. (a) « Chacune des choses `c`, `d` a un but donné » n'entraîne pas « une même fin est un but donné des deux ». (b) Que le tout, pris comme une chose, ait un but donné n'entraîne pas que telle partie en ait un ; l'inverse non plus. (c) Si le monde-chose de `r` a un but donné, sous Lim_F1c et Lim_F1e, ce qui le lui donne en est une partie. (d) (a) à (c) valent avec `G` et avec `¬G`.

En clair : que chaque vie ait un but ne donne pas *un* but de la vie ; que le monde en ait un ne donne pas le tien. Et rien ne vise le tout du dehors : ce qui le viserait existe, donc en fait partie.

Preuve. (a), (b) Modèles.

| Vrai | Faux | Avec `¬G` | Avec `G` |
|---|---|---|---|
| `c` et `d` ont chacune un but donné | une même fin l'est des deux | `{a, c, d} / ∅`, `a → c`, `a → d`, `Vise(a, c, c)`, `Vise(a, d, d)` | `{g, c, d} / {g}`, `g → c`, `g → d`, `Vise(g, c, c)`, `Vise(g, d, d)` |
| `m` a un but donné | `c` en a un | `{a, c, m} / ∅`, `a → m`, `Vise(a, m, m)` | `{g, c, m} / {g}`, `g → m`, `Vise(g, m, m)` |
| `c` a un but donné | `m` en a un | `{a, c, m} / ∅`, `a → c`, `Vise(a, c, c)` | `{g, c, m} / {g}`, `g → c`, `Vise(g, c, c)` |

Dans les deux dernières lignes, toute autre chose est partie de `m` dans `r`. (c) 1. Soit `m` le monde-chose, et `x` qui vise une fin en produisant `m` (D51). 2. `x` existe dans `r` (Lim_F1e), et est cause de `m`, directement ou par intermédiaires (Lim_F1c). 3. Si `x` n'est pas `m`, `x` est une partie de `m` (D36). 4. Si `x` est `m`, la suite de causes revient à son départ, contre Acyc ; sans Acyc, `m` se donne son but à lui-même. (d) (a), (b) par la table ; dans (c), rien n'est dit de `G`.

Niveau : modèle ; RC pour (c). Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES Lim_F1c, Lim_F1e et Acyc. Conséquence. « Dieu a donné un but au monde », lu avec le monde-chose, demande soit que Dieu en soit une partie, soit un « monde » qui le laisse dehors : le contingent pris comme une chose (D36). C'est un choix de mot, non une route. **Coûte à** qui passe du but de tout à celui d'une vie, ou d'une vie à tout, dans les deux camps.

## T88. Ce que `G` et `¬G` ôtent, chacune

Énoncé. (a) `¬G` donne Aut_0 : rien n'a de but donné *par un être nécessaire*. (b) `G` et Lim_F1c donnent Nd : une chose, l'être nécessaire, n'a pas de but donné. (c) `G` ne donne aucun but donné, ni par un être nécessaire, ni par un autre. (d) `¬G` n'exclut un but donné à aucune chose : ℭ, `Vise(a, c, c)`.

En clair : l'absence de Dieu retire un donneur possible ; elle ne retire pas les buts. Son existence laisse une chose sans but donné, lui ; elle n'en donne aucun aux autres.

Preuve. (a) Un donneur nécessaire existerait partout, donc `G`. (b) 1. Soit `g` nécessaire. 2. S'il avait un but donné, ce qui le vise serait cause de lui, directement ou par intermédiaires (Lim_F1c). 3. Il aurait alors une cause directe, contre D2. (c) 𝔑, `Vise` vide. (d) Modèle.

Niveau : RC ; modèle. Statut : (a), (c), (d) DÉMONTRÉ ; (b) DÉMONTRÉ SOUS HYPOTHÈSES `G`, Lim_F1c. Témoin de (b) sans Lim_F1c : modèle 1, `Vise(a, a, a)`. Conséquence. Les deux pertes ne sont ni égales, ni comparées : l'une porte sur qui donne, l'autre sur qui reçoit. **Coûte à** qui tient `G`, Lim_F1c et « tout a un but donné ».

## T89. Routes par la présence ou l'absence d'un but

Énoncé et preuve. L21, `P` étant Eb_L, pour chacune des lectures D, A, Fo, V et O.

- **(a)** Eb_L, Sans_L : `G`. **(b)** Eb_L, Avec_L : `¬G`.
- **(c)** Rb_L, Reste_L : `G`. **(d)** Rb_L, Don_L : `¬G`.

En clair : « il y a un but, et sans Dieu il n'y en aurait pas » ; « il y a un but, et avec Dieu il n'y en aurait pas » ; et de même à partir de l'absence de but.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) D | 𝔑, `Vise(g, c, c)` | Eb_D : modèle 2 ; Sans_D : ℭ, `Vise(a, c, c)` |
| (b) D | ℭ, `Vise(a, c, c)` | Eb_D : modèle 1 ; Avec_D : 𝔑, `Vise(g, c, c)` |
| (c) D | modèle 1 | Rb_D : ℭ, `Vise(a, c, c)` ; Reste_D : modèle 2 |
| (d) D | modèle 2 | Rb_D : 𝔑, `Vise(g, c, c)` ; Don_D : modèle 1 |
| (a) A | 𝔑, `Adopte(c, c)` | Eb_A : modèle 2 ; Sans_A : ℭ, `Adopte(c, c)` |
| (b) A | ℭ, `Adopte(c, c)` | Eb_A : modèle 1 ; Avec_A : 𝔑, `Adopte(c, c)` |
| (c) A | modèle 1 | Rb_A : ℭ, `Adopte(c, c)` ; Reste_A : modèle 2 |
| (d) A | modèle 2 | Rb_A : 𝔑, `Adopte(c, c)` ; Don_A : modèle 1 |
| (a) Fo | 𝔑, `Concourt(c, g)` | Eb_Fo : modèle 2 ; Sans_Fo : ℭ, `Concourt(c, a)` |
| (b) Fo | ℭ, `Concourt(c, a)` | Eb_Fo : modèle 1 ; Avec_Fo : 𝔑, `Concourt(c, g)` |
| (c) Fo | modèle 1 | Rb_Fo : ℭ, `Concourt(c, a)` ; Reste_Fo : modèle 2 |
| (d) Fo | modèle 2 | Rb_Fo : 𝔑, `Concourt(c, g)` ; Don_Fo : modèle 1 |
| (a) V | 𝔑, `Bon(c)` | Eb_V : modèle 2 ; Sans_V : ℭ, `Bon(c)` |
| (b) V | ℭ, `Bon(c)` | Eb_V : modèle 1 ; Avec_V : 𝔑, `Bon(c)` |
| (c) V | modèle 1 | Rb_V : ℭ, `Bon(c)` ; Reste_V : modèle 2 |
| (d) V | modèle 2 | Rb_V : 𝔑, `Bon(c)` ; Don_V : modèle 1 |
| (a) O | 𝔑, `Doit(c, c)` | Eb_O : modèle 2 ; Sans_O : ℭ, `Doit(c, c)` |
| (b) O | ℭ, `Doit(c, c)` | Eb_O : modèle 1 ; Avec_O : 𝔑, `Doit(c, c)` |
| (c) O | modèle 1 | Rb_O : ℭ, `Doit(c, c)` ; Reste_O : modèle 2 |
| (d) O | modèle 2 | Rb_O : 𝔑, `Doit(c, c)` ; Don_O : modèle 1 |

Niveau : RC. Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; les modèles de Fo avec `G` valent SOUS la lecture de travail M7-1 (T86), les autres sans elle. Conséquence. Pour O, (a) est l'argument « sans Dieu tout est permis, or tout n'est pas permis » ; (b), « si Dieu commande tout, rien n'est dû pour soi-même, or quelque chose l'est ». **Coûte à** qui garde le constat et refuse la conclusion : il doit refuser la conditionnelle, dans les deux camps.

## T90. Routes par celui qui donne

Énoncé et preuve. RC.

- **(a)** Eb_D, Aut_n : `G`. 1. Une chose a un but donné (Eb_D). 2. Elle en a un d'un être nécessaire (Aut_n). **(a′)** Reste_D, Aut_n : `G`. 1. Supposons `¬G`. 2. Une chose a un but donné (Reste_D). 3. Il vient, pour une part, d'un être nécessaire (Aut_n), contre 1.
- **(b)** Eb_D, Aut_d, Aut_0 : `¬G`. 1. Supposons `G`. 2. La chose d'Eb_D a un but donné par un être nécessaire (Aut_d), contre Aut_0. **(b′)** Don_N, Aut_0 : `¬G`. Supposer `G` : Don_N contredit Aut_0. **(b″)** Tb_N, Nob : `¬G`. Supposer `G` : la chose de Nob a un but donné par un être nécessaire (Tb_N), ce que Nob nie.
- **(c)** Nd, Prov, Pn_i, Pc partout, (b_L4) : `G`. 1. Soit `y` de `r` sans but donné (Nd). 2. Contingent, il aurait un dessein (Prov). 3. Il est donc inévitable. 4. L4.
- **(d)** Ch_D, Lim_F1c : `¬G`. T88 (b) : `G` et Lim_F1c donnent Nd, contre Ch_D.
- **(e)** Eb_A, Ac_D, Aut_n : `G`. 1. Une chose prend un but (Eb_A). 2. Elle en a un donné (Ac_D). 3. (a). **(f)** Eb_Ac, Inc_N, Tb_N : `¬G`. 1. Supposons `G`. 2. La chose contingente d'Eb_Ac a un but donné par un être nécessaire (Tb_N). 3. Elle n'en prend donc aucun (Inc_N), contre Eb_Ac.

En clair : vers `G`, « il y a un but reçu, et Dieu seul en donne », ou « nous nous proposons des fins, et il faut pour cela en avoir reçu une » ; vers `¬G`, « Dieu en donnerait, et rien n'en reçoit de lui », ou « nous nous proposons des fins, et il les aurait fixées à notre place ».

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Vise(g, c, c)` | Eb_D : modèle 2 ; Aut_n : ℭ, `Vise(a, c, c)` |
| (a′) | modèle 1 | Reste_D : modèle 2 ; Aut_n : ℭ, `Vise(a, c, c)` |
| (b) | ℭ, `Vise(a, c, c)` | Eb_D : modèle 1 ; Aut_d : `{g, b, c} / {g}`, `b → c`, `Vise(b, c, c)` ; Aut_0 : 𝔑, `Vise(g, c, c)` |
| (b′) | modèle 2 | Don_N : modèle 1 ; Aut_0 : 𝔑, `Vise(g, c, c)` |
| (b″) | modèle 2 | Tb_N : 𝔑 ; Nob : 𝔑, `Vise(g, c, c)` |
| (c) | modèle 1 | Nd : `{a, c} / ∅`, `a → c`, `c → a`, `Vise(a, c, c)`, `Vise(c, a, a)` ; Prov : modèle 2 ; Pn_i : `{a, b} / {a, d}`, `b → a`, `d → a` dans `s2`, `Vise(a, b, b)`, `Vise(a, d, d)` dans `s2` ; Pc partout : `{a} / {a}`, `u → a` partout ; (b_L4) : `{a, b} / {a, b}`, `a → b` partout, `b → a` partout |
| (d) | `{a, c} / ∅`, `a → c`, `c → a`, `Vise(a, c, c)`, `Vise(c, a, a)` | Ch_D : modèle 1 ; Lim_F1c : modèle 1, `Vise(a, a, a)` |
| (e) | 𝔑, `Vise(g, c, c)`, `Adopte(c, c)` | Eb_A : modèle 2 ; Ac_D : modèle 2, `Adopte(a, a)` ; Aut_n : ℭ, `Vise(a, c, c)`, `Adopte(c, c)` |
| (f) | modèle 2, `Adopte(a, a)` | Eb_Ac : modèle 1 ; Inc_N : 𝔑, `Vise(g, c, c)`, `Adopte(c, c)` ; Tb_N : 𝔑, `Adopte(c, c)` |

Dans (d), le modèle commun a un cycle de causes ; qui tient Acyc prend la chaîne, `Vise(c(n+1), cn, cn)`, à la main.

Niveau : RC. Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Conséquence. (c) et (d) partent d'un énoncé et de sa négation : « tout a-t-il un but donné ? » reçoit une route de chaque côté, avec des prémisses de M2 et M4. (a) est à deux prémisses et (b) à trois : Aut_n affirme d'un coup ce que Aut_d et Aut_0 disent à deux ; (a′) et (b′) sont, elles, à la même mesure. **Coûte à** qui tient Eb_D et Aut_n et refuse `G` ; à qui tient `G`, Tb_N, et trouve un seul contingent sans but voulu par lui.

## T91. La fin dernière

Énoncé et preuve. RC. **(a)** Fde, Fdn : `G`. Une chose a une fin dernière (Fde) ; elle est nécessaire (Fdn). **(b)** Fdm, Fdt : `¬G`. Supposer `G` : la chose contingente de Fdm a une fin dernière (Fdt), ce que Fdm nie. **(c)** Eb_D ne donne pas Fde ; et Fde ne donne pas `G`. Modèles : 𝔑, `Vise(g, c, c)`, et ℭ, `Vise(a, c, c)`, où `c` est visé en vue de lui-même ; ℭ, `Vise(a, c, a)`, où `a`, contingent, est la fin dernière.

En clair : « en vue de quoi ? » peut s'arrêter à quelque chose qui aurait pu ne pas être, ou ne pas s'arrêter.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Vise(g, c, g)` | Fde : modèle 2 ; Fdn : ℭ, `Vise(a, c, a)` |
| (b) | modèle 2 | Fdm : 𝔑, `Vise(g, c, g)` ; Fdt : 𝔑 |

Niveau : RC ; modèle. Statut : (a), (b) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (c) DÉMONTRÉ. Conséquence. La route (a) est celle de la première cause, écrite pour les fins : l'arrêt et la nécessité du dernier terme y sont deux hypothèses. (b) (M1, M2) ne donne pas l'arrêt des fins : elle parle de causes. **Coûte à** qui passe de « il faut un dernier *en vue de quoi* » à « il est nécessaire ».

## T92. Être tenu

Énoncé et preuve. RC.

- **(a)** Eb_O, Ov_e, Ov_F : `G`. 1. Une chose est tenue (Eb_O). 2. Elle l'est en vertu d'un `w` qui existe (Ov_e). 3. `w` n'est pas non nécessaire (Ov_F). C'est T65 (a), transportée par L18 (b).
- **(b)** Eb_O, Ov_d, Ov_0 : `¬G`. 1. Supposons `G`. 2. La chose d'Eb_O est tenue en vertu d'un être nécessaire (Ov_d), contre Ov_0. C'est T66 (a), de même.
- **(c)** Np, Exa : Eb_O. **(d)** Np_c, Exa_c : Eb_O. Par application directe.
- **(e)** Np entraîne Np_c ; Np_c n'entraîne pas Np : modèle 2, `Affirme(a)`. Les deux diffèrent exactement sur qui affirme sans examiner.
- **(f)** Np et Exa sont compatibles avec `G` et avec `¬G` : modèle 1 et modèle 2, `Affirme(a)`, `Doit(a, a)`. Np_r, qui suit de D15, n'entraîne pas Eb_O : dans le modèle 1 et le modèle 2, `Affirme(a)`, `Examine(a)`, `Doit` vide.

En clair : « tu dois prouver ce que tu affirmes » donne, si quelqu'un affirme, qu'il y a au moins un devoir. Ce devoir ne dit pas d'où il vient ; chaque camp a une route pour le dire, et chacune demande deux prémisses de plus.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Doit(c, c)`, `EnVertu(c, g)` | Eb_O : modèle 2 ; Ov_e : modèle 2, `Doit(a, a)` ; Ov_F : modèle 2, `Doit(a, a)`, `EnVertu(a, a)` |
| (b) | modèle 2, `Doit(a, a)` | Eb_O : modèle 1 ; Ov_d : 𝔑, `Doit(c, c)` ; Ov_0 : 𝔑, `Doit(c, c)`, `EnVertu(c, g)` |
| (c) | modèle 2, `Affirme(a)`, `Doit(a, a)` | Np : modèle 2, `Affirme(a)` ; Exa : modèle 2 |
| (d) | modèle 2, `Affirme(a)`, `Examine(a)`, `Doit(a, a)` | Np_c : modèle 2, `Affirme(a)`, `Examine(a)` ; Exa_c : modèle 2 |
| (e) | modèle 2 | Np : modèle 2, `Affirme(a)`, `Examine(a)` |

Niveau : RC ; modèle. Statut : (a) à (d) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; le modèle commun de (a) et le témoin de (b) sans Ov_0, SOUS la lecture de travail M7-1 ; (e) DÉMONTRÉ ; (f) DÉMONTRÉ, son modèle 1 SOUS la même lecture. Conséquence. Np fait ici une différence de thèse : qui tient Np et Exa affirme qu'une chose est tenue ; qui ne tient que Np_r ne l'affirme pas. C'est la réponse à la question laissée par le [débat de M5](../m5/debat.md) : elle en fait une, mais elle ne penche vers aucun camp. **Coûte à** qui tient Np : dire si ce devoir tient à quelque chose, et à quoi ; à qui ne tient que Np_r : renoncer à dire « tu ne devrais pas ».

## T93. Du but au bien, au devoir, au savoir

Énoncé. (a) Par_e, Par_n : `G`. (b) Par_s, Par_d : `¬G`. (c) Eb_D, Ob_D : Eb_O. (d) Eb_A, Ob_A : Eb_O. (e) Qu'une chose ait un but donné par ce qui est bon n'entraîne ni que cette fin soit bonne, ni que la chose y soit tenue, ni qu'elle la prenne pour but, ni qu'on la lui ait dite ; que le donneur soit nécessaire ou non.

En clair : avoir été voulu pour quelque chose, même par un Dieu bon, ne dit pas encore que ce soit bien, qu'on le doive, qu'on le veuille, ni qu'on le sache. Avoir été voulu par ses parents non plus.

Preuve. RC. (a) 1. Une chose qui existe dit à une chose ce en vue de quoi elle existe (Par_e). 2. Elle est nécessaire (Par_n). (b) 1. Supposons `G`. 2. La chose de Par_s a reçu d'un être nécessaire une telle parole (Par_d), ce que Par_s nie. (c), (d) Application directe. (e) Modèles : 𝔑, `Vise(g, c, c)`, `Bon(g)` ; ℭ, `Vise(a, c, c)`, `Bon(a)`. Dans les deux, `c` n'est pas bon, et `Doit`, `Adopte`, `Dit` sont vides.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Dit(g, c, c)` | Par_e : modèle 2 ; Par_n : ℭ, `Dit(a, c, c)` |
| (b) | modèle 2, `Adopte(a, a)` | Par_s : modèle 1 ; Par_d : 𝔑, `Adopte(c, c)` |
| (c) | ℭ, `Vise(a, c, c)`, `Doit(c, c)` | Eb_D : modèle 2 ; Ob_D : ℭ, `Vise(a, c, c)` |
| (d) | ℭ, `Adopte(c, c)`, `Doit(c, c)` | Eb_A : modèle 2 ; Ob_A : ℭ, `Adopte(c, c)` |

Niveau : RC ; modèle. Statut : (a) à (d) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; le modèle commun de (a), où un être nécessaire parle, SOUS la lecture de travail M7-1 ; (e) DÉMONTRÉ. Conséquence. Un Dieu bon et personnel (`G`, H3_F, H4_V) ne donne un but bon qu'avec Bf, un but dû qu'avec Ob_D, un but su qu'avec une parole. Les mêmes ponts sont dus par qui remplace Dieu par une communauté, ou par soi. **Coûte à** qui passe de « voulu » à « bon » ou à « dû », des deux côtés.

## T94. Ce que devient le but pour chaque position

Énoncé. (a) Les thèses du théiste ont un modèle où rien n'a de but donné. (b) `G`, « H3_F exercée partout » et Lim_F1c donnent qu'une chose de `r` a un but donné par un être nécessaire (`¬`Aut_0) ; elles ne donnent ni « toute chose contingente », ni que cette fin soit bonne, ni qu'une chose y soit tenue, même avec H4_V. (c) non-H3_F donne Aut_0. (d) `¬G` donne Aut_0. (e) `G`, H3_C et Chv donnent qu'un être nécessaire vise (GP_F). (f) non-H3_F, avec `G`, est compatible avec chacun des trente-deux choix de T86, et `¬G` aussi.

En clair : le nécessitariste impersonnel et le naturaliste disent la même chose du but, « rien n'en reçoit de Dieu », pour deux raisons opposées ; et tout le reste leur demeure ouvert. Le théiste ne gagne un but donné par Dieu que s'il ajoute que Dieu vise.

Preuve. (a) 𝔑, `Choisit(g, c)`, `Connaît(g, c)`, `Connaît(g, g)` partout, `Bon(g)` partout : `G`, H3_C, H3_K, H4_V, H2_s et L4 y sont vraies, `Vise` est vide ; seule la lecture V y est présente, par `Bon(g)`. (b) 1. Soit `g` nécessaire ; il existe dans `r`. 2. Il y vise une fin en produisant un `y` (« H3_F exercée partout »). 3. Il est cause de `y`, directement ou par intermédiaires (Lim_F1c), donc `y` existe dans `r` (FE). 4. `y` a un but donné par `g`. Non-conséquences : `{g, c, d} / {g, e}`, `g → c`, `g → d`, `g → e` dans `s2`, `Vise(g, c, c)`, `Vise(g, e, e)` dans `s2`, `Bon(g)` partout ; `d` n'est pas visé, `c` n'est pas bon, `Doit` est vide. (c) Un donneur nécessaire serait Pers_F. (d) T88 (a). (e) 1. `g` choisit une chose dans une situation (H3_C). 2. Il l'y vise (Chv). (f) `{g, b, c} / {g}`, `g → b`, `b → c`, et les atomes de T86, `Vise(b, c, c)` à la place de `Vise(g, c, c)` ; pour `¬G`, ℭ.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (b) | `{g, c} / {g, d}`, `g → c`, `g → d` dans `s2`, `Vise(g, c, c)`, `Vise(g, d, d)` dans `s2` | `G` : modèle 2 ; « H3_F exercée partout » : 𝔑 ; Lim_F1c : modèle 1, `Vise(a, u, u)` |
| (c) | modèle 1 | non-H3_F : 𝔑, `Vise(g, c, c)` |
| (d) | modèle 2 | `¬G` : 𝔑, `Vise(g, c, c)` |
| (e) | 𝔑, `Choisit(g, c)`, `Vise(g, c, c)` | `G` : modèle 2 ; H3_C : modèle 1 ; Chv : 𝔑, `Choisit(g, c)` |

Niveau : RC ; modèle. Statut : (b) à (e) DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne ; (a), (f) DÉMONTRÉ.

| Position | But donné (D) | But pris (A) | Fonction (Fo) | Ce qui vaut (V) | Être tenu (O) | Ce qu'elle aurait à ajouter, et sa charge |
|---|---|---|---|---|---|---|
| [Théiste](../../population/ph-theiste.md) | ouvert : il suspend Prov et H3_F ; s'il tient Lim_F1c, Dieu n'en a pas (T88 (b)) | ouvert | ouvert | l'être nécessaire est bon (H4_V), donc Exb | ouvert ; il ne tire ni prescription ni promesse | H3_F exercée partout, ou Chv ; puis Bf, Ob_D, une parole |
| [Nécessitariste](../../population/ph-necessitariste.md) | aucun par un être nécessaire (non-H3_F) ; par un autre : ouvert | ouvert | ouvert | ouvert | ouvert ; il ne tire ni sens ni fin de sa thèse | l'appui de non-H3_F, qu'il pose sans route |
| [Naturaliste](../../population/ph-naturaliste.md) | aucun par un être nécessaire (`¬G`) ; par un autre : ouvert | ouvert | ouvert | ouvert | ouvert ; il a retiré « les normes de raisonnement obligent partout » | l'appui de `¬G` ; Np, ou une autre norme, s'il dit « tu ne devrais pas » |
| [Sceptique](../../population/ph-sceptique.md) | suspendu | suspendu | suspendu | suspendu | suspendu ; il garde Np_r, une règle | rien ; il ne sait pas s'il est là en vue de quelque chose |
| [Moraliste](../../population/ph-moraliste.md) | non pris | non pris | non pris | non pris | présent, par Np, si quelqu'un affirme (T92 (c)) | l'origine de ce devoir, qu'il dit ne pas savoir |

La table lit les fiches telles qu'elles sont à ce jour ; aucune n'a encore pris position sur M7. « Ouvert » : ni donné, ni exclu par ses thèses. **Coûte à** qui prête au théiste un but donné, ou au naturaliste l'absence de tout but : ni l'un ni l'autre ne suit.

## T95. Le coût existentiel n'est pas une prémisse

Énoncé. Soit `P` l'un des énoncés Eb_L ou Rb_L. (a) Que `P` soit insupportable, ou consolant, pour quelqu'un, n'entraîne ni `P`, ni `¬P`, ni `G`, ni `¬G`. (b) Une règle « ce qui est insupportable est faux » donne, de deux énoncés contraires tous deux insupportables à quelqu'un, une contradiction ; « ce qui console est faux » aussi, de deux énoncés contraires tous deux consolants.

En clair : que l'absence de but accable ne montre pas qu'il y en a un ; qu'un but console ne montre pas qu'on l'a inventé. Les deux arguments ont la même forme, et tombent ensemble.

Preuve. (a) 1. Ajouter un mot `Pèse(x)`, ou `Console(x)`, sans axiome, qui dit ce que quelqu'un éprouve à l'idée de `P`. 2. L20 (b) : il ne change la valeur d'aucun autre énoncé. 3. Par T86, `P` et `¬P` ont chacun un modèle avec `G` et un avec `¬G` ; dans les quatre, donner au mot l'extension que l'on veut. (b) 1. La règle, appliquée à `P`, donne `¬P`. 2. Appliquée à `¬P`, elle donne `P`. Les deux cas existent pour chaque ligne de la table du coût existentiel dès que deux personnes la reçoivent à l'inverse.

Niveau : modèle ; RC. Statut : DÉMONTRÉ. Témoins : modèle 1 et modèle 2, `Pèse(a)`, `P` étant Rb_D ; 𝔑, `Vise(g, c, c)`, et ℭ, `Vise(a, c, c)`, `Pèse(c)`, `P` étant Eb_D. Conséquence. Le coût existentiel reste dû dans l'exposé d'une position (contrainte 3) ; il ne passe pas dans une route. **Coûte à** qui conclut de la détresse à `G`, et à qui conclut du soulagement à `¬G`.

## Récapitulation

| Vers | Par la présence ou l'absence | Par le donneur | Par le but pris | Par la fin dernière | Par l'obligation | Par la parole |
|---|---|---|---|---|---|---|
| `G` | T89 (a), (c) | T90 (a), (a′), (c) | T90 (e) | T91 (a) | T92 (a) | T93 (a) |
| `¬G` | T89 (b), (d) | T90 (b), (b′), (b″), (d) | T90 (f) | T91 (b) | T92 (b) | T93 (b) |

Aucune route n'a ses prémisses établies. Leur nombre dépend du découpage : T89 compte pour deux routes par camp et par lecture. Compte et réserve : [bilan](bilan.md).

## Pas fragiles

1. T87 (c) et T88 (b) reposent sur Lim_F1c, une hypothèse : qui tient qu'on peut viser une chose sans en être cause les refuse.
2. ℭ a un contingent sans cause. Avec Pr_c, il faut « la chaîne », contrôlée à la main seulement.
3. `Adopte`, `Concourt`, `Doit` et `EnVertu` ont peu de contenu : une route valide n'y dit pas ce que l'on affirme.
4. Np est encodée « qui affirme est tenu de quelque chose » : ce à quoi il est tenu, une preuve ou un aveu, n'est pas écrit dans la signature.
5. T95 (a) traite « insupportable » comme un mot sans axiome ; qui lui donne un lien au vrai ajoute une prémisse, à inscrire.
6. La table de T94 lit des fiches ; c'est une lecture, non un résultat.

## Contrôle mécanique

Un contrôle borné n'est pas une preuve, et celui-ci est fait par l'auteur du texte : il ne remplace pas celui du vérificateur. Un script du formalisateur, non versé au dépôt, a contrôlé : le modèle commun et chaque témoin des tables de T89 à T94 (457 contrôles, 0 échec) ; les soixante-quatre modèles de T86, les trente-deux de T94 (f), les modèles de T87, T88, T91 (c), T92 (f), T93 (e), T94 (a), (b), ceux de la table A et des lignes ajoutées après elle (1570 contrôles, 0 échec) ; les réfutations de refus écrites aux [hypothèses](hypotheses.md), hors des six formes du carré (43 contrôles, 0 échec) ; et, sur un million de modèles tirés au hasard, d'au plus trois choses et deux situations, l'absence de contre-modèle à chaque route et à chaque ligne de la table A écrite sans Cnst, H2_s y étant prise pour H2, et Nht et Préc_f remplacées par ce qu'elles donnent ensemble, « aucun être nécessaire n'est cause ». Pour les six premières lignes « ci-dessous », la nécessité de Pn_i n'est sortie d'aucun tirage, ni celle de H2 et de Pc pour `¬`Bf : elle vient du témoin écrit. La table A a été cherchée en croisant chaque énoncé de M7 et sa négation avec quinze hypothèses antérieures, par quatre au plus, sur 150 000 modèles ; les pistes sorties de ce tirage ont été lues à la main, et celles qui avaient un contre-modèle, un cycle de causes le plus souvent, écartées. D'autres hypothèses du registre n'y étaient pas.

À la main seulement : L20, L21 (calcul propositionnel), T87 (c), T95, les chaînes infinies, les lignes avec Cnst, celles avec H2_d ou H2_u, et la table des positions.
