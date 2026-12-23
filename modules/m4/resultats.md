---
title: "Question de Dieu : M4, résultats démontrés"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, demonstration]
status: draft
updated: 2026-12-23
---

# Résultats démontrés

Brouillon du formalisateur, non contrôlé par le vérificateur. Chaque résultat repose sur D28 à D37 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L13 et de T45.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie. « Sert » a le sens (r) ; « conduit à » est le mot proposé pour les autres cibles ([hypothèses](hypotheses.md)). « Fin L7 » : Pn_i et Pc partout, à partir d'un inévitable sans cause dans `r` (L7, étape 5). « Fin L4 » : Pn_i, Pc partout et (b_L4), à partir d'un inévitable.

Conventions. Valeur « aucune retenue » : dépendre d'une chose, l'avoir pour raison d'exister et l'avoir pour cause reviennent au même (T12 (e), T16). `r` est la situation réelle, désignée. Chaque modèle écrit est un modèle étendu du socle ; Acyc y vaut aussi ; toute relation y est vide là où rien n'en est dit. `{A} / {B}` donne les domaines de `r` et d'une seconde situation `s2` ; `x → y` se lit « `x` est cause de l'existence de `y` » ; une cause ou une partie est écrite pour `r`, sauf mention. Modèles qui reviennent :

- **modèle 1** : `{a}` seule situation, sans cause ; `G`. **Modèle 2** : `{a} / ∅`, sans cause ; `□¬G` ;
- **modèle 𝔑** : `{g, c} / {g}`, `g → c`. `g` est nécessaire, `c` contingent. E1, Pr_c, Pc partout, (b), Pn_i, H2_d, H2_u et Uniq y sont vraies ;
- **𝔑 daté** (T37 (b)) : `r` a les instants `0` et `1`, `c` est présent à `1` seul, `g` est hors du temps de chaque situation. Nht, Com_i et MC_ci y sont vraies ;
- **chaîne** : `{c1, c2, …} / ∅`, `c(n+1) → cn` pour tout `n`. Pr_c et Pc vraies, (b) fausse, `□¬G`.

## L14. L'unicité ne dépend pas de la situation

Énoncé. Les êtres nécessaires sont les mêmes dans toute situation possible. Donc Uniq(s) équivaut à Uniq, et Un(s) à Un.

Preuve. RC. Un être nécessaire est inévitable (D2), donc existe dans toute situation (D20), et sa définition ne dépend pas de la situation où on la lit (U). La collection des êtres nécessaires qui existent dans `s` est donc la même pour tout `s`.

Repose sur D2, D20, D34, U, identité entre situations (§1). Niveau : RC. Conséquence. « Deux êtres nécessaires, l'un ici, l'autre ailleurs » n'est pas un cas. L'équivalence ne vaut pas pour Fond(s). **Coûte à** personne.

## L15. Les mots nouveaux n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, daté ou non, devient un modèle étendu quand on donne à `Choisit`, `Connaît`, `Vise` et `Partie` des extensions qui respectent leurs limites, par exemple vides ; tout énoncé sans ces mots garde sa valeur. (b) Un énoncé sans ces mots qui se démontre du socle, de D28 à D37 et de prémisses sans ces mots est vrai dans tout modèle du socle où ces prémisses le sont.

Preuve. RC. (a) Chaque limite est de la forme « si la relation tient, alors… » : l'extension vide les respecte toutes. Les limites ne contraignent ni les domaines ni la cause : elles disent quand une extension est permise. (b) Étendre le modèle par des extensions vides ; l'énoncé y est vrai (correction étendue), donc l'était avant (a).

Repose sur §1, D28 à D37, L10. Niveau : RC. Conséquence. Les définitions de M4, jointes à `∃x (x = x)`, ne donnent ni `G` ni `¬G` (modèles 1 et 2) : la contrainte 9 est remplie, et la prémisse de possibilité reste où M2 l'a laissée. **Coûte à** qui croirait tirer `G` ou `¬G` du sens de « personnel ».

## L16. Monter ou s'arrêter : deux passages par la cause

`Q` est une propriété, écrite avec ou sans mots nouveaux.

Énoncé. (a) **Montée.** Si une chose qui existe dans `r` y a `Q`, si dans `r` toute cause d'une chose qui a `Q` a `Q`, alors, avec Pr_c, Pc partout, (b), les choix successifs et Pn_i, un être nécessaire a `Q` dans `r`. (b) **Arrêt.** Si, dans toute situation, ce qui a `Q` a une cause, aucun être nécessaire n'a `Q` dans aucune situation.

Preuve. RC. (a) 1. Soit `x0` qui existe et a `Q` dans `r`. Prolonger dans `r` la suite `x0, x1, …` tant que son dernier terme a une cause, par une de ses causes (choix successifs) ; chaque terme existe (Pc) et a `Q` (fermeture). 2. Par (b), la suite s'arrête sur `z`, sans cause dans `r`. 3. Si `z` était contingent, Pr_c lui donnerait une cause : `z` est inévitable. 4. Si `z` dépendait de `y` dans une situation `s′`, `y` y existerait (Pc), et `z` en dépendrait dans `r` (Pn_i), contre 2. `z` est nécessaire (D2) et a `Q` dans `r`. (b) Un être nécessaire n'a de cause dans aucune situation (D2, D19).

Repose sur L7 (même suite), T12 (e), D2, D3, D19, D20. Niveau : RC. Statut : (a) DÉMONTRÉ SOUS HYPOTHÈSES Pr_c, Pc partout, (b), choix successifs, Pn_i ; (b) DÉMONTRÉ. Conséquence. (a) et (b) sont le miroir l'un de l'autre : la même suite transmet `Q` au dernier terme, ou l'en prive, selon ce qu'on pose de `Q`. Rien, dans la suite, ne dit lequel. **Coûte à** qui tient que l'effet révèle les propriétés de sa cause sans prémisse sur `Q` ; **et à** qui tient l'inverse.

## T46. Ce que H3 et sa contraire affirment

Énoncé. Pour chaque lecture `L` :

- (a) si `¬G`, H3_L et non-H3_L sont vraies toutes deux ;
- (b) `¬`H3_L entraîne qu'un être nécessaire non Pers_L existe, donc `G` ; `¬`non-H3_L entraîne qu'un être nécessaire Pers_L existe, donc `G` ;
- (c) si `G`, un seul de ces trois cas est vrai : tous les êtres nécessaires sont Pers_L, aucun ne l'est, certains le sont et d'autres non ; sous Uniq, le troisième est exclu.

Preuve. RC. (a) Aucun être n'est nécessaire dans aucune situation (T3d) : les deux énoncés universels n'ont pas de cas. (b) La négation d'un énoncé universel donne un cas ; ce cas est un être nécessaire. (c) Bivalence, pour chacun ; avec un seul être, « certains et d'autres » n'a pas de cas.

Repose sur T3d, D1, D2, D33, D34, B, S. Niveau : RC. Conséquence. Qui nie `G` peut accorder H3_L ou non-H3_L sans coût ; qui affirme `G` doit une charge pour l'une comme pour l'autre. « H3 n'est pas démontrée, donc le fondement n'est pas personnel » n'est pas valide. Le cas mêlé n'est tenu par aucun membre ; il est cohérent (`{g, h}`, `Connaît(g, g)` seul). **Coûte aux** deux thèses, également.

## T47. Les lectures de « personnel » sont séparées

Énoncé. Pers_C entraîne Pers_V. Pers_KV entraîne Pers_K, et Pers_C ou Pers_F. Entre V, C, K et F, aucune autre lecture n'en entraîne une autre, même pour un être nécessaire.

Preuve. RC pour la première phrase et la deuxième : D29, limites 1 et 2 ; D32. Modèles pour la troisième : 𝔑 nu, `g` a V seule ; 𝔑 avec `Choisit(g, c)`, C et V seules ; modèle 1 avec `Connaît(a, a)`, K seule ; `{g, w} / {g, w}`, `g → w` dans les deux, `Vise(g, w, w)` dans `r`, F seule.

Niveau : modèle. Conséquence. Un argument qui établit une lecture n'établit pas « personnel » au sens d'une autre. **Coûte à** qui passe de « il aurait pu ne pas produire » à « il a voulu », ou de « il produit en vue de » à « il sait ».

## T48. Ce qui ne donne pas l'unicité

Énoncé. `G`, un contingent, Pr_c, Pc partout, (b), Pn_i et H2_d ensemble ne donnent ni Uniq ni sa négation ; de même si on y ajoute H2_u ; de même si on y ajoute que toutes les choses se touchent par des causes prises dans un sens ou dans l'autre.

Preuve. Modèle. 𝔑 : tout est vrai, et Uniq. `{g, h, c} / {g, h}`, `g → c` : tout, sauf H2_u, et deux êtres nécessaires. Le même avec `g → c` et `h → c` : tout, H2_u et le contact compris, et deux êtres nécessaires.

Niveau : modèle. Conséquence. De « tout contingent dépend d'un être nécessaire », on ne tire pas « il est un être nécessaire dont tout contingent dépend » ; de ceci, on ne tire pas « il n'y en a qu'un ». Deux pas distincts, sans prémisse. **Coûte au** théiste et **au** nécessitariste, s'ils écrivent « l'être nécessaire » ; à qui conclurait à plusieurs, également.

## T49. Routes vers un seul être nécessaire

Énoncé. (a) Conn donne Uniq. (b) H2_u, Uc et « un contingent existe » donnent Uniq. (c) Idn et Mn donnent Uniq. (d) Mo et PdT donnent Uniq. (e) `G`, H2_s et Uniq donnent H2_u, et un même fondement pour tous les contingents : Fond(s) pour tout `s`.

Preuve. RC. Soient, pour (a) à (d), `g` et `h` deux êtres nécessaires distincts ; ils existent dans `r` et n'y ont pas de cause (D2).

- (a) Par Conn, une suite d'au moins un pas part de `g` ou de `h` vers une cause : l'un a une cause.
- (b) `G` est vrai. Soit `c` contingent dans `r`. Par H2_u, `g` et `h` terminent chacun une suite de causes partie de `c`. Par Uc, chaque terme n'a qu'une cause : ces suites sont les débuts d'une seule. L'un des deux, rencontré le premier, a donc une cause, puisque la suite continue jusqu'à l'autre.
- (c) Mn leur donne la même nature, Idn l'identité.
- (d) Soit `m` le monde-chose de `r`. Toute autre chose de `r` en est partie, donc l'a pour cause (PdT). `g` et `h` n'en ont pas : `g = m = h`.
- Dans les quatre cas, contradiction ; donc Uniq(r), donc Uniq (L14).
- (e) Par H2_s, chaque contingent de `s` est relié à un être nécessaire ; par Uniq, c'est toujours le même.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme. Niveau : RC.

Modèle commun : 𝔑 pour (a), (b), (c) et (e) ; pour (d), `{m, a} / {m}`, `a` partie de `m`, `m → a`.

| Route | Prémisse retirée | Témoin : les autres vraies, Uniq fausse |
|---|---|---|
| (a) | Conn | `{g, h, c} / {g, h}`, `g → c`, `h → c` |
| (b) | un contingent | `{g, h} / {g, h}` |
| | H2_u | `{g, h, c} / {g, h}`, `g → c` |
| | Uc | le même, et `h → c` |
| (c) | Mn | `{g, h} / {g, h}`, une propriété `F` de `g` seul, partout |
| | Idn | `{g, h} / {g, h}`, sans propriété |
| (d) | Mo | `{g, h} / {g, h}` |
| | PdT | `{m, g} / {m, g}`, `g` partie de `m` |

Conséquence. Chaque route vers l'unicité pose un énoncé qui porte déjà sur le lien, la nature ou le tout. (a) et (c) sont proches de leur conclusion ; (b) paie en excluant partout le concours de deux causes. (c) dépend du langage : deux choses sans propriété nommée ont « la même nature » faute de mots pour les distinguer. **Coûte à** qui tient l'unicité pour acquise avec `G`.

## T50. Vers plusieurs, et le regroupement

Énoncé. (a) Sép, Pr_c, Pc partout, (b), choix successifs et Pn_i donnent Plur. (b) Sous TP, rien de ce qui a des parties, dans une situation quelconque, n'est nécessaire : regrouper des êtres nécessaires n'en donne pas un. (c) Sans TP, si un être nécessaire a une partie nécessaire, il y a au moins deux êtres nécessaires. (d) Reg donne Uniq_max ; elle ne donne pas Uniq, et, s'il y a plusieurs êtres nécessaires, elle exclut TP.

Preuve. RC. (a) Soient `c` et `d` donnés par Sép. Par L7, étapes 2 à 5, menées depuis chacun, `c` est relié à un être nécessaire `g`, `d` à `h`. Si `g = h`, cette chose termine les deux, contre Sép. (b) Le tout a une cause, sa partie (TP) ; contre D2. (c) Une chose n'est pas partie d'elle-même (D35). (d) Soit `t` nécessaire, dont tout autre être nécessaire est partie : seul `t` peut n'être partie d'aucun. Modèle `{g, m} / {g, m}`, `g` partie de `m`, partout : Reg vraie, Uniq fausse. S'il y a un autre être nécessaire, `t` a une partie : (b).

Statut : (a) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme ; (b) SOUS HYPOTHÈSE TP ; (c) DÉMONTRÉ ; (d) SOUS HYPOTHÈSE Reg. Niveau : RC, modèle.

Modèle commun de (a) : `{g, h, c, d} / {g, h}`, `g → c`, `h → d`. Témoins, Plur fausse. Sép : `{g, c, d} / {g}`, `g → c`, `g → d`. Pr_c : `{c, d} / ∅`. Pc : le même, `u → c`, `v → d`, `u` et `v` hors de tout domaine. Pn_i : `{z, u, c, y, v, d} / {z, u, y, v}`, `z → u → c` et `y → v → d` dans `r`, `u → z` et `v → y` dans `s2`. (b) : deux chaînes disjointes, `s2` vide. Choix successifs : aucun témoin écrit ; clause 4 établie avec (b_fin) à leur place et à celle de (b) (T43).

Conséquence. Les deux idées du [journal](../../methode/journal.md), « on peut les regrouper en un seul être » et « un tout dépend de ses parties », lues Reg et TP, ne tiennent ensemble que s'il n'y a au plus qu'un être nécessaire, donc rien à regrouper. L'utilisateur seul peut dire si TP lit bien sa phrase. **Coûte à** qui obtient l'unicité par regroupement ; (a) **coûte à** qui tient que les prémisses de L7 mènent à un seul.

## T51. Un être nécessaire qui cause un contingent est cause variable

Énoncé. (a) `G`, H2_d et « un contingent existe » donnent un être nécessaire cause variable : GP_V. (b) `G`, H2_s et « un contingent existe » donnent un **inévitable** cause variable, non toujours un être nécessaire ; de même, sans `G` ni H2, Pr_c et Pc dans `r`, (b), choix successifs et un contingent. (c) Cnst, H2_d et un contingent donnent `□¬G`. (d) Cnst_i, H2_s et un contingent donnent `□¬G`.

Preuve. RC. (a) Soit `c` contingent dans `r`, `g` nécessaire, cause de `c` (H2_d). `c` manque dans une situation `s′` (D3) ; `g` y existe et n'y est pas cause de `c` (FE). (b) Soit `c = z0, z1, …, zn` la suite donnée par H2_s, ou par L7, étapes 2 à 4 : `z0` est contingent, `zn` inévitable. Soit `zk` le dernier terme contingent : `zk+1` est inévitable, cause de `zk` dans `r`, et non là où `zk` manque (FE). « Non toujours nécessaire » : `{g, w, c} / {g, w}`, `g → w` dans les deux, `w → c` dans `r` : `w` est cause variable et dépendant, `g` est nécessaire et cause partout les mêmes choses. (c), (d) Si `G`, (a) ou (b) contredit Cnst ou Cnst_i ; T3d.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme. Niveau : RC, modèle.

Modèle commun de (c) et (d) : modèle 2. Témoins, `G` vrai. Sans Cnst ou Cnst_i : 𝔑. Sans H2_d ou H2_s : `{g, v} / {g}`. Sans contingent : modèle 1. (c) avec H2_s à la place de H2_d : le modèle de (b), route invalide.

Conséquence. Sous H2_d, « le fondement produit partout les mêmes choses » et « il y a du contingent » ne vont pas avec `G`. Pers_V, au sens pauvre, est alors donnée ; elle ne donne pas C (T52). **Coûte au** nécessitariste : avec sa thèse 2 et un contingent, un inévitable au moins est cause variable, et il doit placer cette variation ; il peut la placer hors de l'être nécessaire. **Coûte au** théiste : la variation seule n'est pas un choix.

## T52. Aucun résultat antérieur ne mène à « personnel », ni à « non personnel »

Énoncé.

- (a) Les prémisses de L7 et de T29 (b), même jointes à Uniq, H2_d, H2_u et « un contingent existe », ne donnent ni GP_L ni GI_L, pour `L` parmi C, K, F, KV.
- (b) Plus généralement, soit Θ un ensemble de prémisses sans `Choisit`, `Connaît`, `Vise` ni `Partie`. Θ ne donne GP_L pour aucun de ces `L`, dès qu'il a un modèle du socle. Il ne donne pas GI_K s'il a un modèle où `G` est vrai ; ni GI_F, ni GI_KV, s'il en a un où un être nécessaire cause une chose ; ni GI_C, s'il en a un où un être nécessaire est cause variable.
- (c) De même des prémisses de T37 (d) : être cause hors du temps de ce qui a commencé ne donne ni Pers_L ni sa négation.
- (d) Pour V : les prémisses de L7 et de T29 (b), avec un contingent, ne donnent ni GP_V ni GI_V ; avec H2_d de plus, elles donnent GP_V (T51 (a)).

Preuve. Modèle. (a) Deux modèles, de même modèle du socle 𝔑 :

| | Mots nouveaux dans `r` | Vrai |
|---|---|---|
| 𝔑⁻ | extensions vides | GI_C, GI_K, GI_F, GI_KV |
| 𝔑⁺ | `Choisit(g, c)`, `Connaît(g, g)`, `Vise(g, c, c)` | GP_C, GP_K, GP_F, GP_KV |

Les limites sont respectées : `g → c` dans `r`, `g` existe et ne cause pas `c` dans `s2`. Une seule des trois lignes de 𝔑⁺ donne une seule des lectures (T47). (b) L15 (a) : étendre par des extensions vides, aucune chose n'est Pers_L ; ou étendre le modèle nommé par `Connaît(g, g)`, `Vise(g, y, y)` ou `Choisit(g, y)`, permis par la condition écrite ; correction étendue. (c) 𝔑 daté, étendu des deux façons. (d) 𝔑 ; et le modèle de T51 (b), où `g`, seul être nécessaire, n'est pas cause variable.

Repose sur L15, T29, T37, T47, T51. Niveau : modèle.

Conséquences. Toute route vers un fondement personnel, au sens C, K, F ou KV, a une prémisse qui contient le mot. Toute route vers un fondement non personnel aussi, sauf si ses prémisses excluent déjà ce que la lecture demande : un effet pour F et KV, un effet qui varie pour C (T54 (c)). L'écart entre les deux moitiés de (b) vient des limites de D29 et D31, qui demandent une cause ; il ne donne aucune présomption : ne rien dire d'une lecture n'est pas la nier. **Coûte au** théiste, dont H3 est une thèse de plus que `G` ; **coûte au** nécessitariste impersonnel, exactement autant : non-H3 en est une aussi.

## T53. Routes vers un fondement personnel

Énoncé.

- (a) `G`, H2_d, « un contingent existe » et ChV donnent GP_C.
- (b) Sav, Tr_K, Pr_c, Pc partout, (b), choix successifs et Pn_i donnent GP_K, donc `G`.
- (c) Prov, « un contingent existe », Tr_F, Pc partout, (b), choix successifs et Pn_i donnent GP_F, donc `G`. Prov entraîne Pr_c.
- (d) `G`, H2_d, Nht, « un contingent a commencé » (sens i) et Pht_i donnent GP_C.

Preuve. RC. (a) T51 (a) donne `g` nécessaire, cause de `c` ici et non partout ; ChV : `g` choisit `c`. (b) L16 (a), `Q` étant « connaît une chose » : Sav donne `x0`, Tr_K la fermeture. (c) Si `y` est contingent dans `s`, Prov donne un `x` qui le vise, donc en est cause directement ou par intermédiaires (D31, 1) : `y` a une cause dans `s`, Pr_c. Dans `r`, soit `x` qui vise en produisant le contingent donné ; L16 (a), `Q` étant « vise une chose ». (d) Soit `c` contingent qui a commencé dans `r` ; H2_d lui donne une cause nécessaire `g`, hors du temps (Nht), donc cause hors du temps de `c` (D37) ; Pht_i.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (d) porterait, pour le passé réel, « ligne 13 et HTr ». Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin, les autres vraies, la conclusion fausse |
|---|---|---|
| (a) | 𝔑, `Choisit(g, c)` | `G` : modèle 2. H2_d : `{g, v} / {g}`. Un contingent : modèle 1. ChV : 𝔑 |
| (b) | 𝔑, `g` et `c` se connaissant | Sav : 𝔑. Tr_K : 𝔑, `Connaît(c, c)` seul. Pr_c : `{c} / ∅`, `Connaît(c, c)`. Pc : `{z} / {z}`, `Connaît(z, z)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u} / {z, u}`, `z → u` dans `r`, `u → z` dans `s2`, chacun se connaissant. (b) : la chaîne, chacun se connaissant |
| (c) | 𝔑, `Vise(g, c, c)` | Prov : 𝔑. Un contingent : modèle 1. Tr_F : `{g, w, c} / {g, w}`, `g → w` dans les deux, `w → c` et `Vise(w, c, c)` dans `r`. Pc : `{z, c} / {z}`, `z → c`, `Vise(z, c, c)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u, c} / {z, u}`, `z → u → c`, `Vise(z, c, c)`, `Vise(u, c, c)` dans `r`, `u → z` dans `s2`. (b) : la chaîne, `Vise(c(n+1), cn, cn)` |
| (d) | 𝔑 daté, `Choisit(g, c)` | `G` : `{c} / ∅`, `c` présent à `1` seul, sans cause. H2_d : `{g, v} / {g}`, `g` hors du temps, `v` à `1` seul. Nht : 𝔑, `g` présent à `0` et à `1`. Le commencement : 𝔑, `c` hors du temps. Pht_i : 𝔑 daté |

Choix successifs, en (b) et (c) : même réserve qu'en T50.

Conséquence. La prémisse qui porte la lecture est, à chaque ligne, un énoncé que rien n'appuie dans M0 à M3 : ChV, Tr_K, Tr_F et Prov, Pht_i. Les trois autres éléments conduisent au fondement, non à ce qu'il est. (a) et (d) demandent H2_d ; sous H2_s, le modèle de T51 (b) laisse `g` sans choix. Aucune route ne donne H3_L, « tous » ; il y faut Uniq. **Coûte à** qui les refuse : les paragraphes de refus en [hypothèses](hypotheses.md).

## T54. Routes vers un fondement non personnel

Énoncé. (a) `G` et Kdep donnent GI_K, donc GI_KV. (b) `G`, Nht et Pt donnent GI_C, GI_K, GI_F et GI_KV. (c) `G` et Cnst donnent GI_V et GI_C. (d) `G` et Has donnent GI_F. Dans chacune, `G` se remplace par les prémisses de L7.

Preuve. RC. (a) L16 (b), `Q` étant « connaît une chose ». (b) Un être nécessaire est hors du temps dans toute situation (Nht) ; par Pt, il n'y choisit, n'y connaît ni n'y vise rien. (c) Cnst dit d'un être nécessaire, qui existe partout, qu'il n'est pas cause variable ; T47. (d) Qui vise en produisant `y` donne à `y` un dessein (D31).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme, `G` compris. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Connaît(c, c)` | `G` : modèle 2. Kdep : modèle 1, `Connaît(a, a)` |
| (b) | 𝔑 daté | `G` : modèle 2. Nht : 𝔑⁺, `g` présent à `0` et à `1`. Pt : 𝔑⁺ daté comme 𝔑 daté |
| (c) | modèle 1 | `G` : modèle 2. Cnst : 𝔑, `Choisit(g, c)` |
| (d) | 𝔑 | `G` : modèle 2. Has : 𝔑, `Vise(g, c, c)` |

Conséquence. (c), pour V, est sa conclusion redite ; et, avec H2_d, elle exclut tout contingent (T51 (c)). (a) est le miroir de T53 (b) : Kdep y tient la place de Tr_K. (b) est le miroir de T53 (d) : Pt y tient celle de Pht_i. (d) est celui de T53 (c), Has tenant la place de Prov ; Has_c y suffit si l'on ne parle que des contingents. **Coûte au** nécessitariste, qui doit l'une de ces prémisses, ou une autre, pour passer de « non démontré personnel » à « non personnel ».

## T55. Conjonctions incompatibles, et routes vers ¬G par la personne

Énoncé. (a) Sav, Tr_K, Kdep, (b) et les choix successifs sont incompatibles. (b) H3_K et Kdep donnent `□¬G`. (c) H3_L, Nht et Pt donnent `□¬G`, `L` parmi C, K, F, KV. (d) H3_F et Has donnent `□¬G`. (e) H3_L et non-H3_L donnent `□¬G`.

Preuve. RC. (a) Partir de la chose que donne Sav ; Kdep lui donne une cause, Tr_K la connaissance à cette cause, et ainsi sans fin : une suite que rien ne prolonge et sans dernier terme, contre (b). Avec (b_fin), sans choix : une suite finie mène à une chose sans cause, qui connaît (Tr_K), contre Kdep. (b) à (e) Si `G`, T54, ou non-H3_L, donne qu'aucun être nécessaire n'est Pers_L ; H3_L que tous le sont ; et il en existe un. T3d.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme. Niveau : RC. Modèle commun de (b) à (e) : modèle 2. Témoins, `G` vrai. (b) Sans H3_K : 𝔑. Sans Kdep : modèle 1, `Connaît(a, a)`. (c) Sans H3_L : 𝔑 daté. Sans Nht, sans Pt : ceux de T54 (b). (d) Sans H3_F : 𝔑. Sans Has : 𝔑, `Vise(g, c, c)`. (e) 𝔑⁻ et 𝔑⁺, pour chaque `L`.

Conséquence. Ce sont des routes vers `¬G` ouvertes à qui accorde que Dieu, s'il existe, est personnel. Elles frappent `G` et H3_L ensemble : le nécessitariste y échappe en refusant H3_L, le théiste en refusant l'autre prémisse. (a) **coûte à** qui voudrait que la connaissance remonte et qu'elle ait toujours une origine.

## T56. Le prix du choix « par nature »

Énoncé. `G`, H3_C de portée « par nature » et Pn_i entraînent que toute situation possible contient un contingent ; donc (c′_tot) est fausse.

Preuve. RC. Soit `s` une situation, `g` nécessaire. Par H3_C « par nature », `g` choisit un `y` dans `s` : `g → y` dans `s`, et une situation existe où `g` n'est pas cause de `y` (D29). Si `y` était inévitable, il dépendrait de `g` dans toute situation (Pn_i) : contradiction. `y` existe dans `s` (FE) : il est contingent (D3).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES `G`, H3_C « par nature », Pn_i. Niveau : RC. Modèle commun : `{g, c} / {g, d}`, `g → c` et `Choisit(g, c)` dans `r`, `g → d` et `Choisit(g, d)` dans `s2`. Témoins, une situation sans contingent. `G` : modèle 2. H3_C « par nature » : 𝔑, `Choisit(g, c)` dans `r` seul. Pn_i : `{g, w, u} / {g, w, u}`, `g → w` et `Choisit(g, w)` dans `r`, `g → u` et `Choisit(g, u)` dans `s2` ; tout y est inévitable.

Conséquence. Sous cette portée, le fondement choisit chaque effet, mais ne peut pas ne rien produire. Avec la portée « au moins une fois », rien de tel (𝔑, `Choisit(g, c)`). **Coûte au** théiste qui tient à la fois que choisir appartient à la nature du fondement et qu'il aurait pu être seul.

## T57. Le monde pris comme une chose

Énoncé.

- (a) Une situation a au plus un monde-chose.
- (b) Sous Pc, toute cause du monde-chose d'une situation est l'une de ses parties.
- (c) Aucune de ces inférences n'est valide : « chaque partie est contingente, donc le tout l'est » ; « chaque partie a une cause, donc le tout en a une » ; « aucune partie n'est contingente, donc le tout ne l'est pas » ; « aucune partie n'a de cause, donc le tout n'en a pas ».
- (d) Mo, Ptc, Pr_c, Pc partout et Pn_i donnent `G` : le monde-chose de `r` est nécessaire.
- (e) Mo, PdT et Mct donnent `□¬G`.

Preuve. (a) RC. Deux monde-choses seraient parties l'un de l'autre, donc chacun de soi (D35, 2). (b) RC. La cause existe dans la situation (Pc) et diffère de son effet (D4) : c'est une partie (D36). (c) Modèles : `{m, c} / {m}`, `c` partie de `m`, `m → c`, pour les deux premières ; `{g, m} / {g}`, `g` partie de `m`, `g → m`, pour les deux autres. (d) RC. Soit `m` le monde-chose de `r`. S'il avait une cause dans `r`, elle en serait une partie (b), contre Ptc. Il n'en a donc pas ; par Pr_c, il n'est pas contingent ; inévitable et sans cause dans `r`, il est nécessaire (fin L7). (e) RC. Si `G`, un être nécessaire `g` existe dans `r` ; `m` est contingent (Mct), donc `g ≠ m`, `g` est partie de `m` et l'a pour cause (PdT), contre D2. T3d.

Statut : (a) DÉMONTRÉ ; (b) SOUS HYPOTHÈSE Pc ; (c) DÉMONTRÉ ; (d), (e) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elles nomment. Niveau : RC, modèle.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (d) | modèle 1 | Mo : la chaîne, sans partie. Ptc : la chaîne et `m`, dont chaque `cn` est partie, `c1 → m`, `s2` vide. Pr_c : modèle 2. Pc : `{x} / ∅`, `u → x`, `u` hors de tout domaine. Pn_i : `{z, u} / {z, u}`, `z → u`, `u` partie de `z` dans `r` ; `u → z`, `z` partie de `u` dans `s2` |
| (e) | `{m, a} / ∅`, `a` partie de `m`, `m → a` | Mo : `{g, v} / {g}`. PdT : `{g, m} / {g}`, `g` partie de `m`. Mct : modèle 1 |

Conséquences. « Le monde a une cause » n'a pas, sous Pc, le sens d'une cause hors du monde : prise comme une chose, tout le contient. Qui veut une cause extérieure doit parler d'un tout plus petit, « le contingent pris comme une chose », et non du monde. (d) se passe de E1, de (b) et des choix ; elle y substitue Mo et Ptc, et son être nécessaire est le monde lui-même, dont rien n'est dit de plus (T52). **(d) coûte au** naturaliste qui accorde Pr_c et prend le monde pour une chose ; **et au** théiste, à qui elle donne un être nécessaire dont tout le reste est partie. **(e) coûte à** qui tient que le tout produit ses parties.

## T58. Perm

Énoncé. (a) Perm équivaut à : « dans toute situation, ce qui est présent à un instant et absent à un autre est contingent ». (b) Perm ne suit ni de `G`, ni de Uniq, ni d'aucune lecture H3_L, et sa négation non plus. (c) `¬`Perm, Pn_i, Pc partout et (b_L4) donnent `G`. (d) Perm, PI_d, Us et HT0 donnent `□¬G` (T44, n9).

Preuve. (a) RC. Contraposition, pour une chose qui existe : non contingente, elle est inévitable (D3, D20) ; « ni hors du temps, ni toujours présente », c'est être présente ici et absente là (D22). (b) Modèle. Modèle 1, `G` et Uniq vraies, avec τ1 (Perm vraie), avec τ3 (Perm fausse) ; pour K, avec ou sans `Connaît(a, a)` ; pour C et F, 𝔑 et `g` daté des deux façons. (c) RC. `¬`Perm affirme un inévitable ; L4. (d) T44.

Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme ; (d) comme en M3. Témoins de (c), `G` faux. Modèle commun : modèle 1, τ3. Sans `¬`Perm : modèle 2. Sans Pn_i : `{x, a} / {x, b}`, `a → x` dans `r`, `b → x` dans `s2`, `x` à `1` seul de `0`, `1`. Sans Pc : `{z} / {z}`, `y → z` dans `s2`, `y` hors de tout domaine, `z` de même. Sans (b_L4) : `{z0, z1, …}` dans les deux, `z(n+1) → zn` partout, `z0` de même.

Conséquence. « Cela a commencé, donc cela peut ne pas être » au sens (2) est Perm, non un fait de vocabulaire. **Coûte aux** deux camps : le refus de Perm affirme un inévitable, son admission ferme au fondement une existence intermittente. Aucune lecture de « personnel » ne la réclame.

## T59. Récapitulation

Routes, avec leur miroir quand il est trouvé ; leur nombre ne mesure rien.

| Vers | Routes | Miroir |
|---|---|---|
| `G` | T53 (b), T53 (c), T57 (d), T58 (c) | T55 (b), T55 (d), T57 (e), T58 (d) |
| `¬G` | T51 (c), (d) ; T55 (b) à (e) ; T57 (e) ; T58 (d) | ceux de la ligne précédente ; pour T51 (c), (d), aucun trouvé |
| Uniq | T49 (a) à (d) | T50 (a) pour (a) ; aucun trouvé pour (b) à (d) |
| Plur | T50 (a) | T49 (a) |
| GP | T53 (a) à (d) | T54 (c), (a), (d), (b) |
| GI | T54 (a) à (d) | T53 (b), (d), (a), (c) |

Positions, écrites avec la même rigueur, toutes deux cohérentes sur 𝔑 :

- **théiste** : `G`, Uniq, H2_d ou H2_s, H3_L. 𝔑⁺ les vérifie. Il doit `G`, une prémisse de T49 pour « un seul », une de T53 pour « personnel » ;
- **nécessitariste impersonnel** : `G`, le conséquent de H2_s, non-H3_L. 𝔑⁻ les vérifie. Il doit `G`, une prémisse de T54 pour « non personnel » ; rien pour « un seul », sur quoi il ne se prononce pas.

𝔑⁺ et 𝔑⁻ ont le même modèle du socle : ce qui sépare les deux positions, une fois `G` accordé, ne se lit dans aucun énoncé de M0 à M3 (T52 (b)). Le naturaliste, qui nie `G`, n'a rien à dire de H3 (T46 (a)) ; le sceptique peut suspendre les deux.

## Pas fragiles, à contrôler d'abord

1. L16 (a) : emploi des choix successifs, Pc partout au seul pas 4, fermeture de `Q` demandée dans `r` seul alors que Tr_K et Tr_F la donnent partout.
2. T51 (b) : le dernier contingent de la suite ; l'inévitable qui le cause n'est pas toujours nécessaire. Tout argument qui dit « le fondement » y glisse.
3. T52 (b) : les conditions sur les modèles, différentes selon `L` ; l'écart entre GP et GI vient des limites des définitions.
4. T53 (c) : Pr_c superflue à cause de la limite 1 de D31 ; si on l'ôte, la route change.
5. T56 : passage de « `y` aurait pu ne pas être causé » à « `y` est contingent », par Pn_i.
6. T57 (d) : une chose seule est monde-chose à vide ; témoins à parties variables d'une situation à l'autre ; Ptc employée dans `r` seul.
7. T46 (a) : vérité à vide de H3_L sous `¬G`, et son effet sur T55.
8. T49 (c) et D11 : une nature faite de propriétés seules, relative au langage.
9. D30 : connaître une chose, non un énoncé ; se connaître suffit à Pers_K.
10. T50 (d) et D34 : `Partie` dépend de la situation ; Uniq_max est à lire dans une situation fixée, `r` ici.
11. Clause 1 de (r) : les hypothèses de M4 ne sont dans aucune liste figée avant ce brouillon.

## Contrôle mécanique

Deux scripts de travail du formalisateur, non versés aux [vérifications](../../annexes/verifications.md) : le vérificateur a à refaire ce contrôle. Énumération des modèles du socle à trois objets et deux situations, et à deux objets et trois situations, Acyc non supposée ; `Partie`, `Connaît` et `Choisit` compris ; `Vise` à deux objets seulement. Aucun contre-modèle trouvé aux implications ; les témoins finis non datés de ces lignes ont été évalués et tiennent. Un contrôle borné n'est pas une preuve.

- **Implications énumérées** : T47 (première phrase) ; T49 (a), (b), (d), (e) ; T50 (b) ; T51 ; T53 (a), (b), (c) ; T54 (a), (c), (d) ; T55 (b), (d), (e) ; T56 ; T57 (b), (d), (e) ; L16, pour une propriété quelconque. (c) de T53 et T56 n'ont que peu de modèles de leurs prémisses dans ces bornes (8 et 24).
- **Contrôlés sur les seuls modèles écrits** : T48 ; T50 (a), qui demande quatre objets ; T52 (a), (d). T55 (a) : aucun modèle de ses prémisses dans les bornes, ce qui est son énoncé.
- **À la main seulement** : L14, L15, T46, T49 (c), T50 (c), (d), T52 (b), T57 (a), (c), T58 ; tout ce qui est daté (T52 (c), T53 (d), T54 (b), T55 (c)) ; toute suite infinie ; les choix successifs.
