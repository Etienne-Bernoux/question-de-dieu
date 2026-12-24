---
title: "Question de Dieu : M4, résultats démontrés"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, demonstration]
status: draft
updated: 2026-12-24
---

# Résultats démontrés

Brouillon du formalisateur, éprouvé en deux tours, corrigé le 2026-12-23 après les verdicts définitifs ([débat](debat.md), D-1 à D-31) ; recontrôlé par le vérificateur le même jour ([recontrôle](tour2/verificateur-recontrole.md)). Chaque résultat repose sur D28 à D37 ([définitions](definitions.md)), proposées : son statut s'entend « si elles sont admises ». Numérotation à la suite de L13 et de T45.

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation. « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie, limites comprises : elles ne sont plus dans les définitions (M4-10, option (b)). Lim_K1, Lim_C1 et Lim_F1 sont scindées depuis le 2026-12-24 ([hypothèses](hypotheses.md)) : Lim_K1e, Lim_C1e, Lim_F1e, « qui connaît, choisit ou vise existe » ; Lim_K1o, « ce qui est connu existe » ; Lim_C1c, « qui choisit est cause directe » ; Lim_F1c, « qui vise est cause ». Un statut nomme la seule moitié que la preuve emploie ; le nom sans lettre abrège la conjonction des deux. « Sert » a le sens (r) ; « route démontrée vers » et ses mentions : [hypothèses](hypotheses.md). « Fin L7 » : Pn_i et Pc partout, à partir d'un inévitable sans cause dans `r` (L7, étape 5). « Fin L4 » : Pn_i, Pc partout et (b_L4), à partir d'un inévitable. « Les prémisses de L7 », ou « L7 » dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i ; E1 de plus quand rien d'autre ne donne une chose de départ.

**La clause M4-2 (a)**, provisoire : aucun énoncé en `Choisit`, `Connaît`, `Vise` ou `Partie` n'entre dans une base, ni dans une observation. En dépend toute preuve qui passe, dans un modèle étendu, de « sans cause » à « ne dépend de rien » (T12 (e)), et tout modèle écrit où un être dit nécessaire porte l'un de ces mots. Le statut le dit : « SOUS la clause M4-2 (a) » ; pour les témoins et modèles communs, la mention vaut ici une fois pour toutes. **Si (b), ces mots entrant dans les bases, alors**, une limite étant admise au socle ou entrant dans la base comme universel : `{Connaît(g, c)}`, sous Lim_K1o, rend intelligible que `c` existe, T12 (d), (e) tombent pour ces énoncés, et L15 (a) avec elles (`{a, b}` dans toute situation, `Connaît(a, b)`, `Connaît(b, a)` : ni `a` ni `b` n'est plus nécessaire) ; et `{Choisit(g, c)}`, sous Lim_C1e, `{Vise(g, c, c)}`, sous Lim_F1e, sont des bases de `E(g)` : qui choisit ou vise a une raison d'exister. Donc H3_C ou H3_KC avec Lim_C1e, H3_F avec Lim_F1e, H3_KV avec les deux, donneraient `□¬G` sans autre prémisse. H3_K ne le donnerait pas : un être nécessaire pourrait ne connaître que lui-même ; sous Lim_K1e, il ne pourrait connaître autre chose. Si (c), des observations en ces mots : le tableau de D32, note.

Conventions. Valeur « aucune retenue », et clause M4-2 (a) : dépendre d'une chose, l'avoir pour raison d'exister et l'avoir pour cause reviennent au même (T12 (e), T16). `r` est la situation réelle, désignée. Chaque modèle écrit est un modèle étendu du socle ; Acyc y vaut aussi ; toute relation y est vide là où rien n'en est dit. `{A} / {B}` donne les domaines de `r` et d'une seconde situation `s2` ; `x → y` se lit « `x` est cause de l'existence de `y` » ; une cause ou une partie est écrite pour `r`, sauf mention. Modèles qui reviennent :

- **modèle 1** : `{a}` seule situation, sans cause ; `G`. **Modèle 2** : `{a} / ∅`, sans cause ; `□¬G` ;
- **modèle 𝔑** : `{g, c} / {g}`, `g → c`. `g` est nécessaire, `c` contingent. E1, Pr_c, Pc partout, (b), Pn_i, H2_d, H2_u et Uniq y sont vraies ;
- **𝔑 daté** (T37 (b)) : `r` a les instants `0` et `1`, `c` est présent à `1` seul, `g` est hors du temps de chaque situation. Nht, Com_i et MC_ci y sont vraies ;
- **chaîne** : `{c1, c2, …} / ∅`, `c(n+1) → cn` pour tout `n`. Pr_c et Pc vraies, (b) fausse, `□¬G`.

## L14. Le nombre des êtres nécessaires ne dépend pas de la situation

Énoncé. Les êtres nécessaires sont les mêmes dans toute situation possible. Donc Uniq(`s`) équivaut à Uniq, et Un(`s`) à Un.

Preuve. RC. Un être nécessaire est inévitable (D2), donc existe dans toute situation (D20), et sa définition ne dépend pas de la situation où on la lit (U). La collection des êtres nécessaires qui existent dans `s` est donc la même pour tout `s`.

Repose sur D2, D20, D34, U, identité entre situations (§1). Niveau : RC. Conséquence. « Deux êtres nécessaires, l'un ici, l'autre ailleurs » n'est pas un cas. L'équivalence ne vaut ni pour Fond(`s`), ni pour Uniq_f(`s`), ni pour Uniq_max(`s`). **Coûte à** personne.

## L15. Les mots nouveaux n'ajoutent aucun énoncé ancien

Énoncé. (a) Tout modèle du socle, daté ou non, devient un modèle étendu quand on donne à `Choisit`, `Connaît`, `Vise` et `Partie` des extensions quelconques, vides ou non ; tout énoncé sans ces mots garde sa valeur. (b) Un énoncé sans ces mots qui se démontre du socle, de D28 à D37 et de prémisses sans ces mots est vrai dans tout modèle du socle où ces prémisses le sont.

Preuve. RC. (a) Aucune définition ne contraint ces extensions, ni les domaines, ni la cause ; la clause M4-2 (a) les tient hors des bases, donc de la raison (D5), de la dépendance (D19) et de la nécessité (D2). Si l'on admet de plus les limites, chacune est de la forme « si la relation tient, alors… » : l'extension vide les respecte toutes. (b) Étendre le modèle par des extensions vides ; l'énoncé y est vrai (correction étendue), donc l'était avant (a).

Repose sur §1, D28 à D37, L10. Niveau : RC. Statut : DÉMONTRÉ, SOUS la clause M4-2 (a). Conséquence. Les définitions de M4, jointes à `∃x (x = x)`, ne donnent ni `G` ni `¬G` (modèles 1 et 2) : la contrainte 9 est remplie, pour H3_L, non-H3_L, GP_L et GI_L comme pour le reste, et la prémisse de possibilité reste où M2 l'a laissée. **Coûte à** qui croirait tirer `G` ou `¬G` du sens de « personnel ».

## L16. Monter ou s'arrêter : deux passages par la cause

`Q` est une propriété, écrite avec ou sans mots nouveaux. Tr_Q, Tr∃_Q et Or_Q : [hypothèses](hypotheses.md).

Énoncé. (a) **Montée.** Si une chose qui existe dans `r` y a `Q`, et si, dans `r`, toute chose qui a `Q` et qui a une cause est reliée par une suite finie de causes, d'un pas au moins, à une chose qui a `Q` (Or_Q), alors, avec Pr_c, Pc partout, (b), les choix successifs et Pn_i, un être nécessaire a `Q` dans `r`. (b) **Arrêt.** Si, dans toute situation, ce qui a `Q` a une cause, aucun être nécessaire n'a `Q` dans aucune situation. (c) **Équivalence.** `Q` n'étant vraie, dans une situation, que de choses qui y existent : sous Pn_i, et sous Pr_c et Pc valant toutes deux dans toute situation, « dans toute situation, ce qui a `Q` a une cause » équivaut à « aucun être nécessaire n'a `Q` dans aucune situation ». Le premier entraîne le second sans prémisse.

Preuve. RC. (a) 1. Soit `x0` qui existe et a `Q` dans `r`. Tant que la dernière chose atteinte qui a `Q` a une cause, prolonger la suite, par un nombre fini de causes, jusqu'à une autre chose qui a `Q` (Or_Q, choix successifs) ; chaque terme existe (Pc). 2. Sans arrêt, on aurait une suite de causes sans fin, contre (b). La suite s'arrête donc sur `z`, qui a `Q` et n'a pas de cause dans `r`. 3. Si `z` était contingent, Pr_c lui donnerait une cause : `z` est inévitable. 4. Si `z` dépendait de `y` dans une situation `s′`, `y` y existerait (Pc), et `z` en dépendrait dans `r` (Pn_i), contre 2. `z` est nécessaire (D2) et a `Q` dans `r`. (b) Un être nécessaire n'a de cause dans aucune situation (D2, D19). (c) Premier sens : (b). Second sens, par contraposition : soit `x` qui a `Q` dans `s` et n'y a pas de cause ; `x` y existe ; par Pr_c dans `s`, il n'est pas contingent, donc est inévitable ; une cause `y` de `x` dans une autre situation y existerait (Pc), et serait cause de `x` dans `s` (Pn_i) ; `x` est donc nécessaire, et a `Q`.

**Ce qui remplace quoi.** Tr_Q entraîne Tr∃_Q, qui entraîne Or_Q ; aucune réciproque. Avec Or_Q ou Tr∃_Q, (b_fin) ne remplace pas (b) : `{p, q0, q1, …} / {p}`, `p → qn`, `q(n+1) → qn`, chaque `qn` ayant `Q`, `p` non. Il faut alors Tr_Q. (b_ens), elle, remplace (b) et les choix successifs avec Or_Q : l'ensemble des choses de `r` d'où une suite finie de causes, de zéro pas ou plus, mène à une chose qui a `Q` contiendrait, si aucune chose sans cause n'avait `Q`, une cause de chacun de ses membres.

Repose sur L7 (même suite), T12 (e), D2, D3, D19, D20. Niveau : RC. Statut : (a) DÉMONTRÉ SOUS HYPOTHÈSES Or_Q, Pr_c, Pc partout, (b), choix successifs, Pn_i, SOUS la clause M4-2 (a) ; (b) DÉMONTRÉ ; (c), premier sens, DÉMONTRÉ ; second sens, DÉMONTRÉ SOUS HYPOTHÈSES Pr_c et Pc partout, Pn_i, et la condition d'existence, SOUS la clause M4-2 (a).

Témoins de (c), second sens. Sans la condition d'existence : modèle 1, `Q` vraie d'un `u` hors de tout domaine. Avec Pr_c dans `r` seulement : `{g} / {g, c}`, sans cause, `c` ayant `Q` dans `s2`. Pour « connaît », « choisit », « vise », la condition d'existence est Lim_K1e, Lim_C1e, Lim_F1e, dans l'ordre.

Conséquence. (a) et (b) sont le miroir l'un de l'autre : la même suite transmet `Q` au dernier terme, ou l'en prive, selon ce qu'on pose de `Q`. Rien, dans la suite, ne dit lequel. (b) est plus courte que (a) parce qu'elle pose un universel sur `Q` ; le nombre de prémisses ne mesure pas la charge. **Coûte à** qui tient que l'effet révèle les propriétés de sa cause sans prémisse sur `Q` ; **et à** qui tient l'inverse.

## T46. Ce que H3 et sa contraire affirment

Énoncé. Pour chaque lecture `L` :

- (a) si `¬G`, H3_L et non-H3_L sont vraies toutes deux ;
- (b) `¬`H3_L entraîne qu'un être nécessaire non Pers_L existe, donc `G` ; `¬`non-H3_L entraîne qu'un être nécessaire Pers_L existe, donc `G` ;
- (c) si `G`, un seul de ces trois cas est vrai : tous les êtres nécessaires sont Pers_L, aucun ne l'est, certains le sont et d'autres non ; sous Uniq, le troisième est exclu.

Preuve. RC. (a) Aucun être n'est nécessaire dans aucune situation (T3d) : les deux énoncés universels n'ont pas de cas. (b) La négation d'un énoncé universel donne un cas ; ce cas est un être nécessaire. (c) Bivalence, pour chacun ; avec un seul être, « certains et d'autres » n'a pas de cas.

Repose sur T3d, D1, D2, D33, D34, B, S. Niveau : RC. Conséquence. Qui affirme `G` et l'une des deux en doit la charge ; `G` seule n'oblige à aucune. Qui nie `G` peut accorder H3_L ou non-H3_L sans autre coût que celui de `¬G`. « H3 n'est pas démontrée, donc le fondement n'est pas personnel » n'est pas valide. Le cas mêlé n'est tenu par aucun membre ; il est cohérent (`{g, h}` seule situation, `Connaît(g, g)` seul). **Coûte aux** deux thèses, également.

## T47. Les lectures de « personnel » sont séparées

Énoncé. Sous Lim_C1c et Lim_C2, Pers_C entraîne « cause variable » (D28). Sans prémisse, Pers_KC entraîne Pers_KV, qui entraîne Pers_K, et Pers_C ou Pers_F ; aucune de ces réciproques n'est valide. Entre C, K et F, aucune lecture n'en entraîne une autre, même pour un être nécessaire ; et « cause variable » n'en entraîne aucune.

Preuve. RC pour la première phrase : Lim_C1c et Lim_C2 disent les deux moitiés de D28, et Pers_C que celui qui choisit existe (D32) ; pour la deuxième : D32. Modèles : 𝔑 nu, `g` est cause variable et n'est Pers_L pour aucun `L` ; 𝔑 avec `Choisit(g, c)`, C seule ; modèle 1 avec `Connaît(a, a)`, K seule ; `{g, w} / {g, w}`, `g → w` dans les deux, `Vise(g, w, w)` dans `r`, F seule ; 𝔑 avec `Choisit(g, c)` et `Connaît(g, g)`, KV sans KC ; le même, `Connaît(g, g)` dans `s2` seul, K et C sans KV.

Niveau : RC, modèle. Statut : première phrase, DÉMONTRÉ SOUS HYPOTHÈSES Lim_C1c, Lim_C2 ; le reste, DÉMONTRÉ, les modèles SOUS la clause M4-2 (a). Témoins de la première phrase : sans Lim_C1c, modèle 1, `Choisit(a, a)` ; sans Lim_C2, `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout. Conséquence. Un argument qui établit une lecture n'établit pas « personnel » au sens d'une autre. **Coûte à** qui passe de « il aurait pu ne pas produire » à « il a voulu », ou de « il produit en vue de » à « il sait ».

## T48. Ce qui ne donne ni « au plus un », ni « plusieurs »

Énoncé. `G`, un contingent, Pr_c, Pc partout, (b), Pn_i et H2_d ensemble ne donnent ni Uniq ni sa négation ; de même si on y ajoute H2_u ; de même si on y ajoute que toutes les choses se touchent par des causes prises dans un sens ou dans l'autre.

Preuve. Modèle. 𝔑 : tout est vrai, et Uniq. `{g, h, c} / {g, h}`, `g → c` : tout, sauf H2_u, et deux êtres nécessaires. `{g, h, c} / {g, h, d}`, `g → c` et `h → c` dans `r`, `g → d` et `h → d` dans `s2` : tout, H2_u et le contact compris, dans chaque situation, et deux êtres nécessaires.

Niveau : modèle. Conséquence. De « tout contingent dépend d'un être nécessaire », on ne tire pas « il est un être nécessaire dont tout contingent dépend » ; de ceci, on ne tire pas « il n'y en a qu'un ». Deux pas distincts, sans prémisse. **Coûte au** théiste et **au** nécessitariste, s'ils écrivent « l'être nécessaire » ; à qui conclurait à plusieurs, également.

## T49. Routes vers au plus un être nécessaire

Énoncé. Conn, Uc, Mo et PdT se lisent ici dans `r`. (a) Conn donne Uniq. (b) H2_u, Uc et « un contingent existe » donnent Uniq. (c) Idn et Mn donnent Uniq. (d) Mo et PdT donnent Uniq. (e) `G`, H2_s et Uniq donnent H2_u, et un même fondement pour tous les contingents : Fond(`s`) pour tout `s`. (f) Reg et TP donnent Uniq ; Reg et PdT aussi. Sous TP, Reg équivaut à Uniq. (g) Reg_i et PdT donnent Uniq ; Reg_i et TP ne le donnent pas. (h) Vers `□¬G` : Conn, Cnst_i et un contingent ; Sép et H2_u.

Preuve. RC. Soient, pour (a) à (d) et (f), `g` et `h` deux êtres nécessaires distincts ; ils existent dans `r` et n'y ont pas de cause (D2).

- (a) Par Conn, une suite d'au moins un pas part de `g` ou de `h` vers une cause : l'un a une cause.
- (b) `G` est vrai. Soit `c` contingent dans `r`. Par H2_u, `g` et `h` terminent chacun une suite de causes partie de `c`. Par Uc, chaque terme n'a qu'une cause : ces suites sont les débuts d'une seule. L'un des deux, rencontré le premier, a donc une cause, puisque la suite continue jusqu'à l'autre.
- (c) Mn leur donne la même nature, Idn l'identité.
- (d) Soit `m` le monde-chose de `r`. Toute autre chose de `r` en est partie, donc l'a pour cause (PdT). `g` et `h` n'en ont pas : `g = m = h`.
- (f) Soit `t` le nécessaire que donne Reg. L'un au moins de `g` et `h` n'est pas `t`, donc en est partie ; par TP, `t` a une cause ; par PdT, cette partie en a une. Réciproque : sous Uniq, `t` n'a pas d'autre être nécessaire à contenir.
- (g) Soit `t` l'inévitable que donne Reg_i ; tout autre inévitable a `t` pour cause (PdT), donc n'est pas nécessaire. Avec TP : `{g, h, t}` dans toute situation, `g` et `h` parties de `t`, `g → t`, `h → t` ; `t` est inévitable et dépend, donc n'est pas nécessaire ; `g` et `h` le sont.
- En (a) à (d) et (f), contradiction ; donc Uniq(`r`), donc Uniq (L14).
- (e) Par H2_s, chaque contingent de `s` est relié à un être nécessaire ; par Uniq, c'est toujours le même.
- (h) Si `G`, soit `g` nécessaire. Avec Conn : `g` n'ayant pas de cause, le contingent `c` lui est relié ; le dernier contingent de cette suite a pour cause un inévitable, là où il existe et non partout (T51 (b)), contre Cnst_i. Avec H2_u : `g` termine les deux contingents que donne Sép. T3d.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme. Niveau : RC.

Mentions : [hypothèses](hypotheses.md), table D ; Conn dans `r` équivaut à Uniq si l'on admet aussi L7.

Modèle commun : 𝔑, sans partie, pour (a), (b), (c), (e), (f) et (g) ; pour (d), `{m, a} / {m}`, `a` partie de `m`, `m → a`.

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
| (e), vers H2_u | `G` | aucun : H2_u est alors vraie à vide ; `G` ne sert qu'à Fond : modèle 2 |
| | H2_s | `{g, v} / {g}` |
| | Uniq | `{g, h, c} / {g, h}`, `g → c` ; pour Fond, `{g, h, c, d} / {g, h}`, `g → c`, `h → d` |
| (f), (g) | Reg, Reg_i | `{g, h} / {g, h}` |
| | TP, PdT | `{g, m} / {g, m}`, `g` partie de `m` partout |

Routes de (h), modèle commun, puis témoins où `G` est vrai. Conn, Cnst_i, un contingent : modèle 2 ; sans Conn, `{g, v} / {g}` ; sans Cnst_i, 𝔑 ; sans contingent, modèle 1. Sép, H2_u : `{c, d} / ∅` ; sans Sép, 𝔑 ; sans H2_u, `{g, c, d} / {g}`, sans cause.

Conséquence. Chaque route vers « au plus un » pose un énoncé qui porte déjà sur le lien, la nature ou le tout. (a) et (c) sont proches de leur conclusion ; (b) paie en excluant partout le concours de deux causes. (c) dépend du langage, où « propriété » est un prédicat dont le modèle donne l'extension ; l'identité à une chose nommée n'en est pas une. Sinon Idn est vraie d'office et Mn équivaut à Uniq. D11 n'est pas modifiée. (f) et (g) n'attribuent rien à l'utilisateur (M4-12). **Coûte à** qui tient « au plus un » pour acquis avec `G`.

## T50. Vers plusieurs, et le regroupement

Énoncé. (a) Sép, Pr_c, Pc partout, (b), choix successifs et Pn_i donnent Plur. (b) Sous TP, rien de ce qui a des parties, dans une situation quelconque, n'est nécessaire : regrouper des êtres nécessaires n'en donne pas un. (c) Sous Lim_P2, si un être nécessaire a une partie nécessaire, il y a au moins deux êtres nécessaires. (d) Reg(`s`) donne Uniq_max(`s`), et non Uniq ; avec TP, ou avec PdT, elle donne Uniq (T49 (f)). (e) `G`, H2_s et Sép donnent Plur.

Preuve. RC. (a) Soient `c` et `d` donnés par Sép. Par L7, étapes 2 à 5, menées depuis chacun, `c` est relié à un être nécessaire `g`, `d` à `h`. Si `g = h`, cette chose termine les deux, contre Sép. (b) Le tout a une cause, sa partie (TP) ; contre D2. (c) Une chose n'est pas partie d'elle-même (Lim_P2) : le tout et sa partie sont deux. (d) Soit `t` nécessaire, dont tout autre être nécessaire est partie dans `s` : seul `t` peut n'y être partie d'aucun. Modèle `{g, m} / {g, m}`, `g` partie de `m`, partout : Reg vraie, Uniq fausse. Uniq_max dépend de la situation : `{g, h} / {g, h}`, `g` partie de `h` dans `r`, `h` de `g` dans `s2`. (e) H2_s relie `c` et `d` chacun à un être nécessaire ; le même les terminerait tous deux, contre Sép.

Statut : (a), (e) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elles nomment, (a) SOUS la clause M4-2 (a) ; (b) DÉMONTRÉ SOUS HYPOTHÈSE TP ; (c) DÉMONTRÉ SOUS HYPOTHÈSE Lim_P2 (sans elle : modèle 1, `a` partie de `a`) ; (d) DÉMONTRÉ SOUS HYPOTHÈSE Reg, et TP, ou PdT, pour Uniq (T49 (f)). Niveau : RC, modèle.

Modèle commun de (a) : `{g, h, c, d} / {g, h}`, `g → c`, `h → d`. Témoins, Plur fausse. Sép : `{g, c, d} / {g}`, `g → c`, `g → d`. Pr_c : `{c, d} / ∅`. Pc : le même, `u → c`, `v → d`, `u` et `v` hors de tout domaine. Pn_i : `{z, u, c, y, v, d} / {z, u, y, v}`, `z → u → c` et `y → v → d` dans `r`, `u → z` et `v → y` dans `s2`. (b) : deux chaînes disjointes, `s2` vide. Choix successifs : aucun témoin écrit ; clause 4 établie avec (b_fin) à leur place et à celle de (b) (T43). (e), même modèle commun ; sans `G`, `{c, d} / ∅` ; sans H2_s, `{g, c, d} / {g}`, sans cause ; sans Sép, `{g, c, d} / {g}`, `g → c`, `g → d`.

Conséquence. Reg et TP ne tiennent ensemble que s'il y a au plus un être nécessaire ; il n'y a alors rien à regrouper. L'utilisateur seul peut dire si l'une ou l'autre lit sa pensée ([hypothèses](hypotheses.md), Reg). **Coûte à** qui obtient « au plus un » par regroupement ; (a) et (e) **coûtent à** qui tient que les prémisses de L7, ou `G` et H2_s, mènent à un seul.

## T51. Un être nécessaire qui cause un contingent est cause variable

Énoncé. (a) `G`, H2_d et « un contingent existe » donnent un être nécessaire cause variable. (b) `G`, H2_s et « un contingent existe » donnent un **inévitable** cause variable, non toujours un être nécessaire ; de même, sans `G` ni H2, Pr_c et Pc dans `r`, (b), choix successifs et un contingent. (c) Cnst, H2_d et un contingent donnent `□¬G`. (d) Cnst_i, H2_s et un contingent donnent `□¬G`. (e) Cnst_i, un contingent, Pr_c et Pc dans `r`, (b) et les choix successifs sont incompatibles. (f) E1, Cnst_i, les choix successifs, et Pr_c, Pc et (b), toutes trois **dans toute situation**, donnent `G`, sans Pn_i. (g) `¬`Cnst_i, Pn_i, Pc partout et (b_L4) donnent `G`.

Preuve. RC. (a) Soit `c` contingent dans `r`, `g` nécessaire, cause de `c` (H2_d). `c` manque dans une situation `s′` (D3) ; `g` y existe et n'y est pas cause de `c` (FE). (b) Soit `c = z0, z1, …, zn` la suite donnée par H2_s, ou par L7, étapes 2 à 4 : `z0` est contingent, `zn` inévitable. Soit `zk` le dernier terme contingent : `zk+1` est inévitable, cause de `zk` dans `r`, et non là où `zk` manque (FE). « Non toujours nécessaire » : `{g, w, c} / {g, w}`, `g → w` dans les deux, `w → c` dans `r` : `w` est cause variable et dépendant, `g` est nécessaire et cause partout les mêmes choses. (c), (d) Si `G`, (a) ou (b) contredit Cnst ou Cnst_i ; T3d. (e) La seconde partie de (b) contredit Cnst_i. (f) Dans `r`, E1, Pc, (b), les choix et Pr_c donnent un inévitable `u` sans cause (L7, étapes 1 à 4). S'il avait une cause dans `s′`, la même suite, menée depuis `u` dans `s′`, finirait sur un inévitable `v` sans cause. `v` est cause du terme précédent, donc l'est dans toute situation (Cnst_i) ; ce terme existe alors partout (FE) : il est inévitable. De proche en proche, tous le sont, et le deuxième terme est cause de `u` partout, dans `r` compris : contradiction. `u` est nécessaire. (g) `¬`Cnst_i affirme un inévitable ; L4.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (f), (g), SOUS la clause M4-2 (a) de plus ; (f), établi avec observation (E1). Niveau : RC, modèle.

Modèle commun de (c) et (d) : modèle 2. Témoins, `G` vrai. Sans Cnst ou Cnst_i : 𝔑. Sans H2_d ou H2_s : `{g, v} / {g}`. Sans contingent : modèle 1. (c) avec H2_s à la place de H2_d : le modèle de (b), route invalide.

(f), modèle commun : modèle 1. Témoins, `G` faux. E1 : domaines vides. Cnst_i : `{z, u} / {z, u}`, `z → u` dans `r`, `u → z` dans `s2`. Pc : `{z} / {z}`, `y → z` dans `s2`, `y` hors de tout domaine. Pr_c : modèle 2 ; et dans `r` seulement, `{a} / {a, w}`, `w → a` dans `s2`. (b) : la chaîne ; et dans `r` seulement, `{a} / {a, v, w}`, `w → a`, `v → w`, `w → v` dans `s2`. Choix successifs : aucun écrit. (g), modèle commun : 𝔑. Témoins : `¬`Cnst_i, modèle 2 ; Pn_i, celui de Cnst_i ci-dessus ; Pc, `{z, c} / {z}`, `z → c`, `y → z` dans `s2`, `y` hors de tout domaine ; (b_L4), `{z, y, c} / {z, y}`, `z → y` et `y → z` partout, `z → c`.

Conséquence. Sous H2_d, « le fondement produit partout les mêmes choses » et « il y a du contingent » ne vont pas avec `G`. Être cause variable est alors donné ; cela ne donne pas C (T52). Par intermédiaires (H2_s), on n'en tire qu'un inévitable cause variable. Cnst_i sert les deux camps, (d) et (f). **Coûte au** nécessitariste : avec sa thèse 2 et un contingent, un inévitable au moins est cause variable, et il doit placer cette variation ; il peut la placer hors de l'être nécessaire. **Coûte au** théiste : la variation seule n'est pas un choix.

## T52. Les prémisses de L7, de T29 (b) et de T37 (d) ne mènent ni à « personnel », ni à « non personnel »

Énoncé. `L` parmi C, K, F, KV, KC. Aucune limite n'est supposée, sauf en (c).

- (a) Les prémisses de L7 et de T29 (b), même jointes à Uniq, H2_d, H2_u et « un contingent existe », ne donnent ni GP_L ni GI_L. De même des prémisses de T37 (d) : être cause hors du temps de ce qui a commencé ne donne ni Pers_L ni sa négation.
- (b) Plus généralement, soit Θ un ensemble de prémisses sans `Choisit`, `Connaît`, `Vise` ni `Partie`. S'il a un modèle du socle, Θ ne donne ni GP_L ni GI_L, pour aucun `L`.
- (c) **Jointes aux limites** Lim_C1c, Lim_C2 et Lim_F1c, de telles prémisses ne donnent toujours pas GP_L. Θ, ayant un modèle, mène alors à GI_C, ou à GI_KC, si et seulement s'il donne `G` et Cnst ; à GI_F ou GI_KV, si et seulement s'il donne `G` et « aucun être nécessaire n'est cause » ; à GI_K, jamais, même avec Lim_K1. Joindre aussi les moitiés d'existence, Lim_C1e et Lim_F1e, n'y change rien.

Preuve. Modèle. (a) Deux modèles, de même modèle du socle 𝔑 :

| | Mots nouveaux dans `r` | Vrai |
|---|---|---|
| 𝔑⁻ | extensions vides | GI_L, pour chaque `L` |
| 𝔑⁺ | `Choisit(g, c)`, `Connaît(g, g)`, `Connaît(g, c)`, `Vise(g, c, c)` | GP_L, pour chaque `L` |

Les limites, entières, y sont respectées, ce que (c) demande : `g → c` dans `r`, `g` existe et ne cause pas `c` dans `s2`. Une partie des lignes de 𝔑⁺ donne une seule des lectures (T47). Le second énoncé : 𝔑 daté, étendu des deux façons. (b) Étendre le modèle par des extensions vides : aucune chose n'est Pers_L, GP_L est fausse. S'il n'a pas d'être nécessaire, GI_L y est fausse aussi. S'il a un être nécessaire `g`, l'étendre par `Choisit(g, g)`, `Connaît(g, g)`, `Vise(g, g, g)`, qu'aucune limite n'interdit ici : GI_L est fausse. Correction étendue (L15). (c) Pour GP_L, les mêmes extensions vides. Pour GI_C : si Θ donne `G` et Cnst, T54 (c) ; sinon, un modèle de Θ où `G` est faux, donc GI_C aussi, ou bien un où un être nécessaire est cause variable d'un `y`, donc cause directe (D28), et `Choisit(g, y)`, avec `Connaît(g, y)`, y respecte les limites. Pour GI_F et GI_KV : si aucun être nécessaire n'est cause, aucun ne vise ni ne choisit (Lim_F1c, Lim_C1c) ; sinon, un modèle où `g → y`, étendu par `Vise(g, y, y)` et `Connaît(g, g)`. Pour K : `Connaît(g, g)`.

Repose sur L15, D28 à D33, T29, T37, T47, T54. Niveau : modèle ; (c), RC pour le premier sens. Statut : DÉMONTRÉ, SOUS la clause M4-2 (a) ; (c), DÉMONTRÉ SOUS HYPOTHÈSES Lim_C1c, Lim_C2, Lim_F1c, et la clause.

Conséquences. Toute route vers un être nécessaire personnel a une prémisse qui contient le mot. Toute route vers « aucun être nécessaire n'est personnel » aussi, les limites comptées parmi les prémisses : elles contiennent le mot. L'écart entre GP et GI en (c) vient de Lim_C1c et de Lim_F1c, qui demandent une cause ; il n'est pas un fait sur un être nécessaire et ne donne aucune présomption : ne rien dire d'une lecture n'est pas la nier. Ce résultat tient à ce que D29 à D31 n'ont pas de condition suffisante ; une définition qui en aurait une demanderait de le refaire. Il ne couvre pas des observations qui contiendraient ces mots (M4-2). **Coûte au** théiste, dont H3 est une thèse de plus que `G` ; **coûte au** nécessitariste impersonnel, de même : chacun doit une prémisse que M0 à M3 ne démontrent pas.

## T53. Routes vers un être nécessaire personnel

Énoncé.

- (a) `G`, « un contingent existe », et H2_d avec ChV dans `r`, ou H2_s avec ChT, donnent GP_C.
- (b) Sav, Or_K, Pr_c, Pc partout, (b), choix successifs et Pn_i donnent GP_K, donc `G`.
- (c) Prov, « un contingent existe », Or_F, Pc partout, (b), choix successifs, Pn_i et Lim_F1c donnent GP_F, donc `G`. Sous Lim_F1c, Prov entraîne Pr_c, à portée égale.
- (d) `G`, H2_d, Nht, « un contingent a commencé » (sens i) et Pht_i donnent GP_C.
- (e) Prov, E1, Pc partout, (b), choix successifs, Pn_i et Lim_F1c donnent `G`.
- (f) Avec Pr_c et Pc partout et Pn_i : `¬`Kdep et Lim_K1e donnent GP_K ; `¬`Cdep et Lim_C1e, GP_C ; `¬`Fdep et Lim_F1e, GP_F. Lim_C1c à la place de Lim_C1e, ou Lim_F1c à la place de Lim_F1e, le donne aussi : par Pc, qui cause existe.
- (g) Avec Pr_c, Pc partout, (b), choix successifs et Pn_i : Chx et Or_C donnent GP_C ; Ag et Or_KC, GP_KC ; « une chose vise dans `r` » et Or_F, GP_F.
- (h) `G`, H2_s, Tr_K et « un contingent connaît » donnent GP_K ; `G`, Conn dans `r`, Sav et Tr_K aussi ; `G`, H2_s, Tr_F et « un contingent vise » donnent GP_F.

Les quatre routes (a) à (d) donnent leur conclusion dans `r` ; (g) et (h) de même.

Preuve. RC. (a) T51 (a) donne `g` nécessaire, cause directe de `c` ici et non partout ; ChV : `g` choisit `c`. Avec H2_s : le dernier pas de la suite de `c` à `g` fait de `g` la cause directe d'une chose ; ChT : il la choisit. (b), (g) L16 (a), `Q` étant « connaît une chose », « choisit une chose », « choisit une chose qu'il connaît là », « vise une chose ». (c) Si `y` est contingent dans `s`, Prov donne un `x` qui le vise, donc en est cause directement ou par intermédiaires (Lim_F1c) : `y` a une cause dans `s`, Pr_c. Dans `r`, soit `x` qui vise en produisant le contingent donné ; L16 (a). (d) Soit `c` contingent qui a commencé dans `r` ; H2_d lui donne une cause nécessaire `g`, hors du temps (Nht), donc cause hors du temps de `c` (D37) ; Pht_i. (e) Pr_c dans `r` par (c) ; L7. (f) Contraposition de L16 (c), second sens ; Lim_K1e, Lim_C1e ou Lim_F1e donne la condition d'existence. (h) Par H2_s, ou par Conn, `g` n'ayant pas de cause, la chose qui a `Q` est reliée à un être nécessaire, ou l'est elle-même ; Tr_Q transmet `Q` pas à pas.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (b), (c), (e) à (g), SOUS la clause M4-2 (a) de plus ; (d) porterait, pour le passé réel, « ligne 13 et HTr » ; (e), établi avec observation (E1). Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin, les autres vraies, la conclusion fausse |
|---|---|---|
| (a), H2_d et ChV | 𝔑, `Choisit(g, c)` | `G` : modèle 2. H2_d : `{g, v} / {g}`. Un contingent : modèle 1. ChV : 𝔑 |
| (a), H2_s et ChT | 𝔑, `Choisit(g, c)` | `G` : modèle 2. H2_s : `{g, v} / {g}`. Un contingent : modèle 1. ChT : 𝔑. ChV à la place de ChT ne suffit pas : `{g, w, c} / {g, w}`, `g → w` partout, `w → c` |
| (b) | 𝔑, `g` et `c` se connaissant | Sav : 𝔑. Or_K : 𝔑, `Connaît(c, c)` seul. Pr_c : `{c} / ∅`, `Connaît(c, c)`. Pc : `{z} / {z}`, `Connaît(z, z)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u} / {z, u}`, `z → u` dans `r`, `u → z` dans `s2`, chacun se connaissant dans `r`. (b) : la chaîne, chacun se connaissant |
| (c) | 𝔑, `Vise(g, c, c)` | Prov : 𝔑. Un contingent : modèle 1. Or_F : `{g, w, c} / {g, w}`, `g → w` dans les deux, `w → c` et `Vise(w, c, c)` dans `r`. Pc : `{z, c} / {z}`, `z → c`, `Vise(z, c, c)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u, c} / {z, u}`, `z → u → c`, `Vise(z, c, c)`, `Vise(u, c, c)` dans `r`, `u → z` dans `s2`. (b) : la chaîne, `Vise(c(n+1), cn, cn)`. Lim_F1c : modèle 2, `Vise(a, a, a)` |
| (d) | 𝔑 daté, `Choisit(g, c)` | `G` : `{c} / ∅`, `c` présent à `1` seul, sans cause. H2_d : `{g, v} / {g}`, `g` hors du temps, `v` à `1` seul. Nht : 𝔑, `g` présent à `0` et à `1`. Le commencement : 𝔑, `c` hors du temps. Pht_i : 𝔑 daté |
| (e) | 𝔑, `Vise(g, c, c)` | Pc, Pn_i, (b), Lim_F1c : ceux de (c), où `G` est faux. Prov : modèle 2. E1 : domaines vides |
| (f), K | modèle 1, `Connaît(a, a)` | `¬`Kdep : 𝔑. Pr_c : `{c} / ∅`, `Connaît(c, c)`. Pc : `{z} / {z}`, `Connaît(z, z)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u} / {z, u}`, `z → u` dans `r`, `u → z` dans `s2`, `Connaît(z, z)` dans `r` seul. Lim_K1e : une situation vide, `Connaît(u, u)` là, `u` hors de tout domaine |
| (g), C | 𝔑, `Choisit(g, c)` | Chx : 𝔑. Or_C : `{g, w, c} / {g, w}`, `g → w` partout, `w → c`, `Choisit(w, c)` dans `r`. Pr_c : `{v, c} / {v} / ∅`, `v → c`, `Choisit(v, c)`. Pc : `{z, c} / {z}`, `z → c`, `Choisit(z, c)`, `y → z` dans `s2`, `y` hors de tout domaine. Pn_i : `{z, u, c} / {z, u}`, `z → u → c`, `Choisit(z, u)`, `Choisit(u, c)` dans `r`, `u → z` dans `s2`. (b) : `{c1, c2, …}` dans `r` et `s2`, une troisième situation vide, `c(n+1) → cn` et `Choisit(c(n+1), cn)` dans `r`, `c(n+2) → cn` dans `s2` |
| (h), H2_s et Tr_K | 𝔑, `g` et `c` se connaissant | `G` : `{c} / ∅`, `Connaît(c, c)`. H2_s : `{g, v} / {g}`, `Connaît(v, v)`. Tr_K : 𝔑, `Connaît(c, c)`. Un contingent connaît : 𝔑 |
| (h), Conn et Sav | le même | `G` : modèle 2, `Connaît(a, a)`. Conn : `{g, v} / {g}`, `Connaît(v, v)`. Sav : 𝔑. Tr_K : 𝔑, `Connaît(c, c)` |
| (h), H2_s et Tr_F | `{g, w, c} / {g}`, `g → w → c`, `Vise(w, c, c)`, `Vise(g, w, w)` | `G` : `{c, d} / ∅`, `c → d`, `Vise(c, d, d)`. H2_s : `{g, c, d} / {g}`, de même. Tr_F : le modèle commun sans `Vise(g, w, w)`. Un contingent vise : 𝔑 |

(f), pour C et F : mêmes formes. C : commun 𝔑, `Choisit(g, c)` ; témoins, ceux de (g), C ; `¬`Cdep, 𝔑 ; Lim_C1e, une situation vide et `Choisit(u, u)`, `u` hors de tout domaine. F : `Vise` à la place, chaque chose visant ce qu'elle produit ; Lim_F1e, `Vise(u, u, u)`. (g), pour KC : mêmes modèles, chaque chose connaissant de plus ce qu'elle choisit ; pour F : `Vise` à la place de `Choisit`. Sous H2_s, Or ne remplace pas Tr en (h) : la chose sans cause d'où vient `Q` n'est pas donnée. Choix successifs, là où ils servent : même réserve qu'en T50.

**De GP_L à H3_L.** Les routes (a) à (d) ne donnent que GP_L ; Uniq y suffit pour passer à H3_L. Avec H2_u directe à la place de H2_d, (a) donne H3_C, sans Uniq : chaque être nécessaire cause directement `c`, donc le choisit (ChV). Modèle commun : 𝔑, `Choisit(g, c)` ; avec deux êtres nécessaires, `{g, h, c} / {g, h}`, `g → c`, `h → c`, tous deux choisissant `c`. Sans H2_u directe, le même sans `h → c` ni `Choisit(h, c)` ; sans ChV, 𝔑 ; sans contingent, modèle 1 ; `G` n'y sert pas.

**Équivalences.** Si `Γ` et `P` donnent `X` et si `X` entraîne `P`, alors `P` équivaut à `X` sous `Γ`. La mention ne réfute rien ; elle dit que `P` demande un appui propre. Elle ne vaut que si le retour, de `X` à `P`, n'emploie pas `Γ` ; sinon on écrit « si l'on admet aussi `Γ` » (à contrôler). Conn dans `r` équivaut à Uniq si l'on admet aussi L7 ; Or_K, à « l'être nécessaire connaît une chose dans `r` », si l'on admet aussi L7, Sav et Uniq ; Or_KC, à « l'être nécessaire choisit dans `r` une chose qu'il y connaît », si l'on admet aussi L7, Ag et Uniq (R5). `¬`Kdep équivaut à GP_K sous Pr_c et Pc partout, Pn_i et Lim_K1e ; de même `¬`Cdep et GP_C sous Lim_C1e, `¬`Fdep et GP_F sous Lim_F1e. Celui qui connaît peut n'être cause de rien.

Conséquence. La prémisse qui porte la lecture est, à chaque ligne, un énoncé que rien n'appuie dans M0 à M3 : ChV, ChT, Or, Tr, Prov, Pht_i, `¬`Kdep et ses pareilles. Les autres prémisses mènent à un être nécessaire, non à ce qu'il est. Sous H2_s, ChV ne suffit pas ; ChT suffit. La route KC, (g), n'a aucun repli sur (b_fin) ; pour `G` seule, Ag et Or_KC sont superflues. GP_L et GI_L ne disent pas que l'être nécessaire fonde quoi que ce soit : modèle 1, avec ou sans `Connaît(a, a)` (R6). **Coûte à** qui refuse ces prémisses : les paragraphes de refus en [hypothèses](hypotheses.md) ; **et à** qui les prend, leur « accepter coûte aussi ».

## T54. Routes vers « aucun être nécessaire n'est personnel »

Énoncé. (a) `G` et Kdep donnent GI_K, donc GI_KV et GI_KC. (b) `G`, Nht et Pt donnent GI_L pour chaque `L`. (c) `G` et Cnst disent qu'aucun être nécessaire n'est cause variable ; avec Lim_C1c et Lim_C2, ils donnent GI_C. (d) `G` et Has donnent GI_F. (e) `G` et Cdep donnent GI_C, donc GI_KC. (f) `G` et Fdep donnent GI_F. (g) `G`, Nec, Pn_i, Lim_C1c et Lim_C2 donnent GI_C ; Nec exclut tout contingent. (h) `G`, Nht et Préc_f, ces deux dernières dans toute situation, donnent GI_C avec Lim_C1c, GI_F avec Lim_F1c, GI_KV avec les deux, GI_KC avec Lim_C1c, non GI_K ; l'être nécessaire n'y est cause de rien. (g) et, pour C, (h) sont des cas de (c). Dans chacune, `G` se remplace par les prémisses de L7, E1 comprise.

**Ici la prémisse doit valoir dans toute situation**, pour Kdep, Cdep, Fdep, Has, Pt et Préc_f comme pour Cnst : dans `{g} / {g, c}`, `g → c` dans `s2`, où `g` se connaît, choisit et vise `c`, elles valent dans `r` et la conclusion est fausse.

Preuve. RC. (a), (e), (f) L16 (b), `Q` étant « connaît », « choisit », « vise une chose ». (b) Un être nécessaire est hors du temps dans toute situation (Nht) ; par Pt, il n'y choisit, n'y connaît ni n'y vise rien. (c) Cnst dit d'un être nécessaire, qui existe partout, qu'il n'est pas cause variable ; T47. (d) Has dit que `Vise` n'est vrai de rien, dans aucune situation ; un être nécessaire ne vise donc pas. (g) Si un être nécessaire cause `y` dans une situation, `y` est inévitable (Nec), donc dépend de lui dans toute situation (Pn_i) : Cnst ; (c). (h) Une cause précède son effet (Préc_f), donc est dans le temps ; un être nécessaire ne l'est pas (Nht) : il n'est cause de rien, directement ni par intermédiaires, donc ne choisit (Lim_C1c) ni ne vise (Lim_F1c).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme, `G` compris ; SOUS la clause M4-2 (a) de plus là où `G` est remplacé par les prémisses de L7, et pour les équivalences, qui passent par L16 (c) ; établi avec observation là où E1 figure. Niveau : RC.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | 𝔑, `Connaît(c, c)` | `G` : modèle 2. Kdep : modèle 1, `Connaît(a, a)` |
| (b) | 𝔑 daté | `G` : modèle 2. Nht : 𝔑⁺, `g` présent à `0` et à `1`. Pt : 𝔑⁺ daté comme 𝔑 daté |
| (c) | modèle 1 | `G` : modèle 2. Cnst : 𝔑, `Choisit(g, c)`. Lim_C1c : modèle 1, `Choisit(a, a)`. Lim_C2 : `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout |
| (d) | 𝔑 | `G` : modèle 2. Has : 𝔑, `Vise(g, c, c)` |
| (e), (f) | 𝔑 | `G` : modèle 2. Cdep : 𝔑, `Choisit(g, c)`. Fdep : 𝔑, `Vise(g, c, c)` |
| (g) | modèle 1 | `G` : `{x0, x1, …}` dans deux situations, `x(n+1) → xn` partout. Nec : 𝔑, `Choisit(g, c)`. Pn_i : `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` dans `r` seul. Lim_C1c, Lim_C2 : ceux de (c) |
| (h) | modèle 1, `a` hors du temps | `G` : modèle 2. Nht : `{g, c} / {g}`, `g` à `0`, `c` à `1`, `g → c`, `Choisit(g, c)`, `Vise(g, c, c)`, `Connaît(g, g)`, `Connaît(g, c)`. Préc_f : 𝔑⁺ daté. Lim_C1c : le modèle commun, `Choisit(a, a)` ; Lim_F1c : `Vise(a, a, a)` ; pour KV et KC, `Connaît(a, a)` de plus. Préc_f dans `r` seul ne suffit pas : `{g} / {g, c}`, `g` hors du temps, `g → c` et `c` à `1` dans `s2`, `Choisit(g, c)`, `Vise(g, c, c)` |

**Équivalences.** Kdep équivaut à non-H3_K si l'on admet aussi Pr_c et Pc dans toute situation, Pn_i et Lim_K1e, dont seul le retour, de non-H3_K à Kdep, a besoin ; à GI_K si l'on ajoute de quoi avoir `G`, par exemple E1, (b) et les choix successifs. De même Cdep et Fdep, sous Lim_C1e et Lim_F1e.

Conséquence. Kdep, Cdep, Fdep, Pt, Cnst et Has sont, comme les prémisses de T53, des énoncés que rien n'appuie dans M0 à M3. Avec H2_d, (c) exclut tout contingent (T51 (c)). Miroirs : (a) de T53 (b) ; (e), Cdep donnant GI_C, de T53 (a) ; (b) de T53 (d), Pt y tenant la place de Pht_i ; (d) et (f) de T53 (c). Has est plus forte que Fdep ; Has_c, plus faible, ne donne pas GI_F : `{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)`. (g) et (h) excluent que l'être nécessaire soit un fondement ; (c) non : `{g, w, c} / {g, w}`, `g → w` partout, `w → c` (R6). **Coûte au** nécessitariste, qui doit l'une de ces prémisses, ou une autre, pour passer de « non démontré personnel » à « non personnel ».

## T55. Conjonctions incompatibles, et routes vers ¬G par la personne

Énoncé.

- (a) Sav, Or_K, Kdep, (b) et les choix successifs sont incompatibles ; de même Sav, Tr_K, Kdep et (b_fin) ; de même Sav, Or_K, Kdep et (b_ens).
- (b) H3_K et Kdep donnent `□¬G` ; H3_C et Cdep aussi ; H3_F et Fdep aussi.
- (c) H3_L, Nht et Pt donnent `□¬G`, pour chaque `L`.
- (d) H3_F et Has donnent `□¬G`.
- (e) H3_L et non-H3_L donnent `□¬G`, et réciproquement (T46 (a)) : c'est `¬G` récrite ; (e) n'est pas comptée parmi les routes.
- (f) Nht et Préc_f, dans toute situation, donnent `□¬G` avec H3_C ou H3_KC et Lim_C1c ; avec H3_F et Lim_F1c ; avec H3_KV et les deux limites.
- (g) H3_C ou H3_KC, Nec, Pn_i, Lim_C1c et Lim_C2 donnent `□¬G`.
- (h) H3_C exercée partout, Pn_i, (c′_tot), Lim_C1c et Lim_C2 donnent `□¬G`.
- (i) H3_C ou H3_KC, Cnst, Lim_C1c et Lim_C2 donnent `□¬G`.

Preuve. RC. (a) Partir de la chose que donne Sav ; Kdep lui donne une cause, Or_K une chose qui connaît, plus haut dans la suite, et ainsi sans fin : une suite que rien ne prolonge et sans dernier terme, contre (b). Avec (b_fin), sans choix : une suite finie mène à une chose sans cause, qui connaît (Tr_K), contre Kdep. Avec (b_ens) : L16. (b) à (i) Si `G`, T54, non-H3_L ou, pour (h), T56, donne qu'aucun être nécessaire n'est Pers_L, ou que toute situation a un contingent ; H3_L ou (c′_tot) dit le contraire ; et un être nécessaire existe. T3d.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme. Niveau : RC.

(a), témoins de l'incompatibilité, chaque énoncé retiré laissant un modèle aux autres : Sav, 𝔑 ; Or_K et Tr_K, 𝔑, `Connaît(c, c)` ; Kdep, modèle 1, `Connaît(a, a)` ; (b), la chaîne, chacun se connaissant ; choix successifs : aucun modèle écrit.

| Route | Modèle commun | Prémisse retirée : témoin, `G` vrai |
|---|---|---|
| (b) | modèle 2 | H3_K, H3_C, H3_F : 𝔑. Kdep : modèle 1, `Connaît(a, a)`. Cdep : 𝔑, `Choisit(g, c)`. Fdep : 𝔑, `Vise(g, c, c)` |
| (c) | modèle 2 | H3_L : 𝔑 daté. Nht, Pt : ceux de T54 (b) |
| (d) | modèle 2 | H3_F : 𝔑. Has : 𝔑, `Vise(g, c, c)` |
| (e) | modèle 2 | 𝔑⁻ et 𝔑⁺, pour chaque `L` |
| (f) | modèle 2 | H3 : modèle 1, `a` hors du temps. Nht, Préc_f, les limites : ceux de T54 (h) |
| (g) | `{x0, x1, …}` dans deux situations, `x(n+1) → xn` partout ; au modèle 2, Nec est fausse | H3_C : modèle 1. Nec : 𝔑, `Choisit(g, c)` et `Connaît(g, c)`. Pn_i : `{g, w} / {g, w}`, `g → w`, `Choisit(g, w)` et `Connaît(g, w)` dans `r` seul. Les limites : ceux de T54 (g), `Connaît` de même |
| (h) | modèle 2 | H3_C exercée partout : 𝔑, `Choisit(g, c)`. Pn_i, (c′_tot) : le témoin sans Pn_i, et le modèle commun, de T56. Lim_C1c : modèle 1, `Choisit(a, a)`. Lim_C2 : `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout |
| (i) | modèle 2 | H3_C : modèle 1. Cnst : 𝔑, `Choisit(g, c)` et `Connaît(g, c)`. Les limites : ceux de (h), `Connaît` de même |

Conséquence. Ce sont des routes vers `¬G` ouvertes à qui accorde que Dieu, s'il existe, est personnel. Elles frappent `G` et H3_L ensemble : le nécessitariste y échappe en refusant H3_L, le théiste en refusant une autre prémisse. Elles ne disent pas qu'un être nécessaire serait impersonnel. Mention : H3_L et Nht sont entraînées par `¬G` ; sous Kdep, H3_K équivaut à `¬G`, et de même des autres couples de (b). (a) **coûte à** qui voudrait que la connaissance remonte et qu'elle ait toujours une origine.

## T56. Le prix du choix exercé partout

Énoncé. `G`, H3_C de portée « exercée partout », Pn_i, Lim_C1c et Lim_C2 entraînent que toute situation possible contient un contingent ; donc (c′_tot) est fausse.

Preuve. RC. Soit `s` une situation, `g` nécessaire. Par H3_C exercée partout, `g` choisit un `y` dans `s` : `g → y` dans `s` (Lim_C1c), et une situation existe où `g` n'est pas cause de `y` (Lim_C2). Si `y` était inévitable, il dépendrait de `g` dans toute situation (Pn_i) : contradiction. `y` existe dans `s` (FE) : il est contingent (D3).

Statut : DÉMONTRÉ SOUS HYPOTHÈSES `G`, H3_C exercée partout, Pn_i, Lim_C1c, Lim_C2. Niveau : RC. Modèle commun : `{g, c} / {g, d}`, `g → c` et `Choisit(g, c)` dans `r`, `g → d` et `Choisit(g, d)` dans `s2`. Témoins, une situation sans contingent. `G` : modèle 2. H3_C exercée partout : 𝔑, `Choisit(g, c)` dans `r` seul. Pn_i : `{g, w, u} / {g, w, u}`, `g → w` et `Choisit(g, w)` dans `r`, `g → u` et `Choisit(g, u)` dans `s2` ; tout y est inévitable. Lim_C1c, Lim_C2 : ceux de T55 (h).

Conséquence. Sous cette portée, l'être nécessaire choisit un effet au moins dans chaque situation, et ne peut pas ne rien produire. Un effet non choisi reste possible : `{g, c, e} / {g, d}`, `g → c`, `g → e`, `Choisit(g, c)` seul dans `r`, `g → d` et `Choisit(g, d)` dans `s2`. Avec la portée « au moins une fois », rien de tel (𝔑, `Choisit(g, c)`). Même argument : Ag, ou Chx, et Pn_i, avec Lim_C1c et Lim_C2, donnent un contingent dans `r` (R11). **Coûte au** théiste qui tient à la fois que le fondement choisit dans toute situation et qu'il aurait pu être seul ; non à qui tient que pouvoir choisir est de sa nature.

## T57. Le monde pris comme une chose

Une chose seule est un monde-chose, à vide (M4-6 (a)) ; les modèles à parties sont préférés quand il y en a.

Énoncé.

- (a) Sous Lim_P2 et Lim_P3, une situation a au plus un monde-chose.
- (b) Sous Pc, toute cause du monde-chose d'une situation est l'une de ses parties.
- (c) Aucune de ces inférences n'est valide : « chaque partie est contingente, donc le tout l'est » ; « chaque partie a une cause, donc le tout en a une » ; « aucune partie n'est contingente, donc le tout ne l'est pas » ; « aucune partie n'a de cause, donc le tout n'en a pas ».
- (d) Mo, Ptc dans `r`, Pr_c, Pc partout et Pn_i donnent `G` : le monde-chose de `r` est nécessaire. Corollaire : Mo, PdT dans `r`, Acyc, Pr_c, Pc partout et Pn_i donnent `G`, parce que PdT et Acyc entraînent Ptc dans `r`. Ce n'est pas une route de plus.
- (e) Vers `□¬G`, chaque fois avec Mo, les autres dans `r` : PdT et Mct ; H2_s, Ptc et Mct ; Cnst, TP et Mct ; Cnst, PdT et un contingent ; PdT, TP et deux choses au moins, cette dernière incompatible avec Acyc, donc avec (b) (R11).
- (f) « Une chose de `r` a pour parties *tous* les contingents de `r`, et eux seuls », Pn_i, Pc partout, (b_L4) et Lim_P2 donnent `G`.
- (g) L'existence dans `r` du contingent pris comme une chose (D36, `k`, tout des *autres* contingents), Ptc et Pr_c dans `r`, Pc partout, Pn_i et (b_L4) donnent `G`. Personne ne la prend.
- (h) « `k` est un contingent de `r`, tout des autres contingents de `r`, dont un au moins existe », PdT, Uc et H2_d, les trois dans `r`, donnent `□¬G`. Miroir de (g). TP à la place de PdT le donne aussi ([contrôle du report](tour2/verificateur-recontrole-2.md), partie 2). Personne ne la prend.

Preuve. (a) RC. Deux monde-choses seraient parties l'un de l'autre, donc chacun de soi (Lim_P3), contre Lim_P2. (b) RC. La cause existe dans la situation (Pc) et diffère de son effet (D4) : c'est une partie (D36). (c) Modèles : `{m, c} / {m}`, `c` partie de `m`, `m → c`, pour les deux premières ; `{g, m} / {g}`, `g` partie de `m`, `g → m`, pour les deux autres. (d) RC. Soit `m` le monde-chose de `r`. S'il avait une cause dans `r`, elle en serait une partie (b), contre Ptc. Il n'en a donc pas ; par Pr_c, il n'est pas contingent ; inévitable et sans cause dans `r`, il est nécessaire (fin L7). Corollaire : une partie de `m` cause de `m` ferait un cycle avec PdT. (e) RC. Soit, si `G`, `g` nécessaire, et `m` le monde-chose. Avec Mct, `g ≠ m` et `g` est partie de `m`. PdT : `m → g`, contre D2. H2_s : `m`, contingent, est relié à un être nécessaire ; sa cause directe dans cette suite est cet être, qui existe partout, ou une chose qui a elle-même une cause, donc existe dans `r` (FE) ; elle diffère de `m` (D4) : c'est une partie de `m`, contre Ptc. TP : `g → m` dans `r`, donc partout (Cnst), donc `m` existe partout (FE), contre Mct. Cnst, PdT, un contingent `c` : si `g ≠ m`, `m → g`, contre D2 ; si `g = m`, `m → c` dans `r`, donc partout, et `c` existerait partout. PdT, TP, deux choses : une partie `y` existe, `y → m` et `m → y`, donc `m` n'est pas nécessaire, ni aucune de ses parties, et tout ce qui existe dans `r` est `m` ou l'une d'elles. T3d. (f) RC. Une telle chose n'est pas contingente : elle serait partie de soi (Lim_P2) ; elle est inévitable ; L4. (g) RC. Si `k` n'est pas contingent, il est inévitable ; L4. S'il l'est, il a une cause `u` (Pr_c), qui existe (Pc), diffère de lui (D4) et n'en est pas partie (Ptc) : `u` n'est donc pas contingent, il est inévitable ; L4. (h) RC. Un autre contingent `c` est partie de `k`, donc `k → c` (PdT). Si `G`, H2_d donne à `c` une cause nécessaire ; par Uc, c'est `k`, qui est contingent. T3d.

Statut : (a) DÉMONTRÉ SOUS HYPOTHÈSES Lim_P2, Lim_P3 ; (b) SOUS HYPOTHÈSE Pc ; (c) DÉMONTRÉ ; (d) à (h) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elles nomment, (d), (f), (g) SOUS la clause M4-2 (a) de plus. Témoins de (a) : sans Lim_P2, `{m, n}`, tout étant partie de tout, soi compris ; sans Lim_P3, `m` et `n` parties l'un de l'autre. Niveau : RC, modèle.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (d) | `{m, a} / {m}`, `a` partie de `m`, `m → a` | Mo : la chaîne, sans partie. Ptc : la chaîne et `m`, dont chaque `cn` est partie, `c1 → m`, `s2` vide. Pr_c : `{m, a} / ∅`, `a` partie de `m`, `m → a`. Pc : le même, et `u → m`, `u` hors de tout domaine. Pn_i : `{z, u} / {z, u}`, `z → u`, `u` partie de `z` dans `r` ; `u → z`, `z` partie de `u` dans `s2` |
| (d), corollaire | le même | Mo, Pr_c, Pc, Pn_i : les mêmes. PdT : celui de Ptc. Acyc : `{m, a} / ∅`, `m → a`, `a → m` |
| (e), PdT, Mct | `{m, a} / ∅`, `a` partie de `m`, `m → a` | Mo : `{g, v} / {g}`. PdT : `{g, m} / {g}`, `g` partie de `m`. Mct : `{m, a} / {m}`, `a` partie de `m`, `m → a` |
| (e), H2_s, Ptc, Mct | modèle 2 | Mo : 𝔑. H2_s : `{g, m} / {g}`, `g` partie de `m`. Ptc : le même, `g → m`. Mct : modèle 1 |
| (e), Cnst, TP, Mct | modèle 2 | Mo : `{g, v} / {g}`. Cnst : `{g, m} / {g}`, `g` partie de `m`, `g → m`. TP : le même, sans cause. Mct : modèle 1 |
| (e), Cnst, PdT, un contingent | modèle 2 | Mo : `{g, v} / {g}`. Cnst : `{m, a} / {m}`, `a` partie de `m`, `m → a`. PdT : le même, sans cause. Un contingent : modèle 1 |
| (e), PdT, TP, deux choses | `{m, a} / ∅`, `a` partie de `m`, `m → a`, `a → m` | Mo : `{g, v} / {g}`. PdT : `{m, g} / {g}`, `g` partie de `m`, `g → m`. TP : `{m, a} / {m}`, `a` partie de `m`, `m → a`. Deux choses : modèle 1 |
| (f) | `{k, c} / {k}`, `c` partie de `k`, `k → c` | L'existence : modèle 2. Pn_i : `{z, u, c} / {z, u}`, `c` partie de `z`, `z → u` dans `r`, `u → z` dans `s2`. Pc : `{k, c} / {k}`, `c` partie de `k`, `y → k` dans `s2`, `y` hors de tout domaine. (b_L4) : `{z, y, c} / {z, y}`, `c` partie de `z`, `z → y` et `y → z` partout. Lim_P2 : `{a} / ∅`, `a` partie de `a` |
| (g) | `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c` | L'existence : la chaîne. Ptc : `{k, c1, c2, …} / ∅`, chaque `cn` partie de `k`, `c(n+1) → cn`, `c1 → k`. Pr_c : `{k, c} / ∅`. Pc : le même, `u → k`, `u → c`, `u` hors de tout domaine. Pn_i : `{z, u, k, c} / {z, u}`, `z → u`, `u → k`, `u → c` dans `r`, `u → z` dans `s2`. (b_L4) : `{z0, z1, …, k, c} / {z0, z1, …}`, `z(n+1) → zn` partout, `z0 → k`, `z0 → c` |
| (h) | `{k, c} / ∅`, `c` partie de `k`, `k → c` | L'énoncé sur `k` : 𝔑. PdT : `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c`. Uc : le même, et `k → c`. H2_d : `{g, k, c} / {g}`, `c` partie de `k`, `g → k → c` |

Conséquences. « Le monde a une cause » n'a pas, sous Pc, le sens d'une cause hors du monde : pris comme une chose, il contient tout. Qui veut une cause extérieure doit parler d'un tout plus petit, le contingent pris comme une chose, (g), et non du monde. (d) se passe de E1, de (b) et des choix ; elle y substitue Mo et Ptc, et son être nécessaire est le monde lui-même, dont rien n'est dit de plus (T52). (d) **coûte au** naturaliste qui accorderait Mo, Ptc dans `r`, Pr_c, Pc partout et Pn_i ; il n'en accorde aucune ; **et au** théiste, à qui elle donne un être nécessaire dont tout le reste est partie. (e) **coûte à** qui tient que le tout produit ses parties ; sous Pc et Acyc, les prémisses de sa première ligne affirment un contingent sans cause. Mo et PdT entrent dans des routes des deux camps.

## T58. Perm

Énoncé. (a) Perm équivaut à : « dans toute situation, ce qui est présent à un instant et absent à un autre est contingent ». (b) Perm ne suit ni de `G`, ni de Uniq, ni d'aucune lecture H3_L, et sa négation non plus. (c) `¬`Perm, Pn_i, Pc partout et (b_L4) donnent `G`. (d) Perm, PI_d, Us et HT0 donnent `□¬G` (T44, n9).

Preuve. (a) RC. Contraposition, pour une chose qui existe : non contingente, elle est inévitable (D3, D20) ; « ni hors du temps, ni toujours présente », c'est être présente ici et absente là (D22). (b) Modèle. Modèle 1, `G` et Uniq vraies, avec τ1 (Perm vraie), avec τ3 (Perm fausse) ; pour les lectures, 𝔑⁺ et 𝔑⁻, `g` daté des deux façons. (c) RC. `¬`Perm affirme un inévitable ; L4. (d) T44.

Statut : (a), (b) DÉMONTRÉ, les modèles à mots nouveaux SOUS la clause M4-2 (a) ; (c) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme, SOUS la clause M4-2 (a) ; (d) comme en M3. Témoins de (c), `G` faux. Modèle commun : modèle 1, τ3. Sans `¬`Perm : modèle 2. Sans Pn_i : `{x, a} / {x, b}`, `a → x` dans `r`, `b → x` dans `s2`, `x` à `1` seul de `0`, `1`. Sans Pc : `{z} / {z}`, `y → z` dans `s2`, `y` hors de tout domaine, `z` de même. Sans (b_L4) : `{z0, z1, …}` dans les deux, `z(n+1) → zn` partout, `z0` de même.

Conséquence. « Cela a commencé, donc cela peut ne pas être » au sens (2) est Perm, non un fait de vocabulaire. **Coûte aux** deux camps : le refus de Perm affirme un inévitable, son admission ferme au fondement une existence intermittente. Aucune lecture de « personnel » ne la réclame.

## T59. Récapitulation

Les routes, leurs dates et leurs mentions sont aux tables A à D des [hypothèses](hypotheses.md) ; leur nombre ne mesure rien. Miroirs trouvés, sans prétendre à d'autres :

| Vers | Routes | Miroir |
|---|---|---|
| `G` | T51 (f), (g) ; T53 (b), (c), (e), (f), (g) ; T57 (d), (f), (g) ; T58 (c) | T51 (d) ; T55 (b), (d) ; T57 (e) ; T58 (d) ; T57 (h) pour T57 (g) ; pour T57 (f), aucun trouvé |
| `¬G` | T49 (h) ; T51 (c), (d) ; T55 (b) à (d), (f) à (i) ; T57 (e), (h) ; T58 (d) | ceux de la ligne précédente ; pour T51 (c) et T49 (h), aucun trouvé |
| Uniq | T49 (a) à (d), (f), (g) | T50 (a), (e) pour T49 (a), (b) ; aucun trouvé pour les autres |
| Plur | T50 (a), (e) | T49 (a), (b) |
| GP | T53 (a) à (d), (f) à (h) | T54 (a) à (f) |
| GI | T54 (a) à (h) | T53 (a) à (d), (f) ; pour (g) et (h), aucun trouvé sans mot nouveau hors des limites |

Positions, dans les termes demandés par chaque tenant :

- **théiste** : `G`, Uniq, H2_s, H3_KC ; il doit les prémisses de L7, (b) et choix successifs compris, sans repli sur (b_fin) pour H3_KC, Conn dans `r`, Ag et Or_KC ; Or_KC équivaut à sa conclusion, et Conn à Uniq, si l'on admet aussi les autres. 𝔑⁺ vérifie le tout ;
- **nécessitariste** : `G` ; tout contingent est relié à un être nécessaire ; non-H3_C, non-H3_K, non-H3_F, **posées**. Il doit les prémisses de L7 et ces trois thèses ; Kdep, Cdep, Fdep en sont une autre écriture sous Pr_c et Pc partout et Pn_i. 𝔑⁻ vérifie le tout ;
- **naturaliste** : tient `¬G` comme hypothèse, non comme un résultat. Par elle, H3_L et non-H3_L sont vraies à vide, GP_L et GI_L fausses. Sans elle, il ne pose ni l'une ni l'autre ;
- **sceptique** : peut suspendre les deux.

L'« autre écriture » du nécessitariste demande aussi les limites d'existence, Lim_K1e, Lim_C1e et Lim_F1e (T54, équivalences). 𝔑⁺ et 𝔑⁻ ont le même modèle du socle : une fois `G` accordé, aucun énoncé sans mot nouveau, évalué dans 𝔑, ne les sépare.

## Pas fragiles, à contrôler d'abord

1. L16 (a) : Or_Q au lieu de Tr_Q, un pas au moins par reprise ; choix successifs ; Pc partout au seul pas 4 ; (b_ens) (R4).
2. L16 (c) : la condition d'existence de `Q` ; Pr_c et Pc partout.
3. T51 (b) : le dernier contingent de la suite ; l'inévitable qui le cause n'est pas toujours nécessaire. Tout argument qui dit « le fondement » y glisse.
4. T51 (f) : Pr_c et (b) **dans toute situation** ; la table du débat ne les demandait que là où L7 les emploie, et deux contre-modèles l'interdisent.
5. T52 (c) : les conditions exactes, dans les deux sens (R3) ; (b), dont les extensions violent les limites et ne valent donc que sans elles.
6. T53 (c), (e) : Pr_c superflue à cause de Lim_F1c ; si on l'ôte, la route tombe.
7. T54 (g), (h), T55 (f), (g), (i) : routes nouvelles, et leurs limites.
8. T56 : passage de « `y` aurait pu ne pas être causé » à « `y` est contingent », par Pn_i.
9. T57 (e), ligne H2_s : la cause directe de `m` existe dans `r` sans Pc ; (g) : ses trois témoins infinis (R8).
10. T46 (a) : vérité à vide de H3_L sous `¬G`, et son effet sur T55.
11. T49 (c) et D11 : une nature faite de propriétés seules, relative au langage.
12. T50 (d) et D34 : `Partie` dépend de la situation.
13. La clause M4-2 (a), et la suite écrite sous (b), en tête (R9).

## Contrôle mécanique

Un contrôle borné n'est pas une preuve. Trois passages sont à distinguer.

- **Scripts du vérificateur**, au second tour ([contrôle](tour2/verificateur.md)) : faits quand les limites étaient dans les définitions. Ils ne disent pas quelle limite sert où.
- **Scripts du formalisateur sur le brouillon** : trois objets et deux situations, deux objets et trois situations.
- **Scripts du formalisateur après correction** (2026-12-23), non versés aux [vérifications](../../annexes/verifications.md), refaits par le vérificateur ([recontrôle](tour2/verificateur-recontrole.md)), les limites ôtées des définitions et employées comme prémisses :
  - tirage au hasard de modèles d'au plus trois objets, quatre pour T50 (a), (e), et d'une à trois situations. Aucun contre-modèle pour : L16 (c) pour K, C, F ; T47 ; T49 (d), (f), (g), (h) ; T50 (c), (e) ; T51 (e), (f), (g) ; T53 (a) à (c), (e) à (h), et H3_C par H2_u directe ; T54 (c), (e), (g), (h) ; T55 (b), (f), (h), (i) ; T56 et « Ag et Pn_i » ; T57 (a), (b), (d) à (g). Peu de modèles des prémisses pour T53 (c) (cinq), T56 (deux), T50 (e) (un) ; aucun pour T51 (e), ce qui est son énoncé ;
  - chaque limite nommée, une fois ôtée, laisse un contre-modèle ;
  - modèles communs et témoins finis non datés des tables de T49 (e) à (h), T50 (e), T51 (f), (g), T53 à T57 : évalués, un énoncé retiré à la fois, 355 contrôles, aucun écart.
- **Moitiés de Lim_K1, Lim_C1 et Lim_F1** (2026-12-24) : les scripts ci-dessus employaient les limites entières. Que la moitié nommée à chaque statut suffise est lu dans les preuves. Script du formalisateur, non versé aux vérifications, tous les modèles non datés de deux choses et deux situations : aucun contre-modèle, et un contre-modèle sans la moitié nommée, pour T53 (c) (Prov et Lim_F1c donnent Pr_c), T53 (f) avec Lim_K1e, Lim_C1e ou Lim_F1e, puis avec Lim_C1c ou Lim_F1c, T54 (c), (g), T55 (g), (i) ; T56 n'y a aucun modèle. Aucun contre-modèle non plus à trois choses et deux situations, `Choisit` restreint à des causes directes, pour T53 (f) avec Lim_C1c, T54 (c), (g), T55 (g), (i) et T56. Non éprouvés avec les moitiés : T47, T52 (c), T53 (c) et (e) en entier, T54 (h), T55 (f), (h). Tous éprouvés depuis, retrait compris ([troisième recontrôle](tour2/verificateur-recontrole-3.md), partie 1).
- **Non éprouvé par script** : (b_ens) à l'infini ; les choix successifs ; les suites infinies au-delà de leurs troncatures.
