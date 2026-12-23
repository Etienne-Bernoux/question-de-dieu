---
title: "Question de Dieu : M2, résultats démontrés"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, contingent, existence, demonstration]
status: draft
updated: 2026-12-23
---

# Résultats démontrés

Tous sont établis sans observation (D15), sauf mention. Niveaux : « dérivation », « RC », « modèle », comme en M0. Les prémisses sont numérotées dans [prémisses](premisses.md) ; aucune hypothèse n'est admise, chacune n'entre que sous la forme « si H, alors… ».

Conventions. Valeur fixée en M1 : « aucune retenue ». Sous elle, une chose qui existe dans `s` y a une raison d'exister si et seulement si elle y a une cause (T16 (b), (c) de [m1-resultats](../m1/resultats.md)), un être nécessaire n'en ayant aucune (T16 (a)) ni aucune cause (D2, D19, D4) ; et `x` dépend de `y` dans `s` si et seulement si `y` est cause de l'existence de `x` dans `s` (T12 (e)). `Ω` désigne, comme en M1, un ensemble d'énoncés atomiques au sens de D18, `E(t)` compris, ou de négations d'énoncés atomiques, sans universel. Sauf mention, chaque modèle écrit ici est un modèle du socle (§1) : FE et l'irréflexivité de la cause y valent, et chaque nom y désigne le même objet dans toute situation ; ces modèles vérifient aussi Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)). Une hypothèse est prise dans toute situation, sauf mention (« dans `r` » : dans la seule situation réelle). Deux lectures de H2 sont notées :

- **H2_d** (lecture directe) : pour toute situation `s`, si `G` est vrai dans `s`, tout contingent qui existe dans `s` y a pour cause un être nécessaire ;
- **H2_s** (lecture par une suite) : pour toute situation `s`, si `G` est vrai dans `s`, tout contingent `x` qui existe dans `s` y est relié à un être nécessaire par une suite finie `x = z0, z1, …, zn`, `n ≥ 1`, où chaque `zi+1` est cause de l'existence de `zi` dans `s`.

**Pr_i** : pour toute situation `s`, tout inévitable qui existe dans `s` y a une raison d'exister (D5) ; sous « aucune retenue », une cause. Ces trois énoncés sont proposés par M2 ([hypothèses](hypotheses.md)).

## L8. Lemme de conservation

Énoncé. Soit 𝔐 un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans la situation désignée `s`. Soit 𝔐′ un modèle du socle dont `s` est encore la situation désignée et où : chaque nom désigne le même objet que dans 𝔐 ; chaque objet désigné par un nom appartient au domaine de `s` si et seulement s'il lui appartient dans 𝔐 ; dans `s`, chaque n-uplet d'objets désignés par des noms appartient à l'extension d'une propriété ou de la relation de cause si et seulement s'il y appartient dans 𝔐 ; le domaine de `s` n'est pas vide. Alors `Ω` et `∃x (x = x)` sont vrais dans `s` dans 𝔐′.

Preuve. RC, sur la forme de chaque énoncé de `Ω` (§1, sémantique des énoncés atomiques). `E(t)` est vrai dans `s` si l'objet que désigne `t` appartient au domaine de `s` (D8) : inchangé. `F(t)` et `Cause(u, t)` sont vrais si le n-uplet des objets désignés appartient à l'extension : inchangé. `t = u` est vrai si `t` et `u` désignent le même objet, quel que soit le domaine (§1) : inchangé. La négation de chacun garde donc aussi sa valeur (S). `∃x (x = x)` est vrai dans `s` dès que son domaine a un objet (A1, sens de `∃`, §1).

Usage. Chaque construction de M2 part d'un tel 𝔐 et fait seulement ceci : ajouter des objets qu'aucun nom de `Ω` ne désigne, au domaine de situations choisies ou d'aucune ; ajouter des couples de cause dont l'un des deux objets au moins est un objet ajouté ; ajouter des situations, où chaque nom désigne le même objet ; ou retirer les situations autres que `s`. Les hypothèses de L8 sont alors remplies ; il reste, pour chaque construction, à vérifier que FE, Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), l'irréflexivité et la rigidité valent, ce qui est fait à chaque fois. C'est la règle que T17 et T18 de M1 appliquent dans leur préambule, écrite une fois.

Repose sur §1 (modèle du socle, sémantique des énoncés atomiques), D8, A1, B, S, RC.

## T22. G et ¬G sous des observations

Le corollaire proposé par le naturaliste au premier tour de M1 ([m1-bilan](../m1/bilan.md), « Transmis ») : M2 l'emploie, et le démontre.

Énoncé. Soit `Ω` tel qu'il existe un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans la situation désignée `s`.

- (a) Il existe un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s`, où un être inévitable existe et où `G` est vrai.
- (b) Il existe un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s`, où une situation est vide, où aucun être n'est inévitable et où `□¬G` est vrai.
- (c) Aucun des énoncés suivants, ni sa négation, ne se démontre du socle, de E1 et de `Ω` : `G`, `◇G`, `◇¬G`, « un être inévitable existe », Sv. Par le lemme de réduction ([m1-resultats](../m1/resultats.md)), la clause (2 bis) d'AO et le lemme du modèle canonique ([cadre](../../socle/cadre/4-termes-premiers.md), §4), il en va de même à partir de tout ensemble d'observations admises ; avec un universel (O) parmi les prémisses, ce qui s'en tire est une hypothèse (contrainte 8 ; une observation est un énoncé atomique ou sa négation, §4) ; sans `□` ni `◇`, aucun universel qui a avec `Ω` et `∃x (x = x)` un modèle du socle ne donne `G`, et U0 donne `□¬G` (d).
- (d) Soit 𝒰 un ensemble d'universels clos, sans nom, sans `□` ni `◇`, dont les prédicats sont ceux des énoncés atomiques (D18). (i) S'il existe un modèle du socle où `Ω`, `∃x (x = x)` et 𝒰 sont vrais dans `s`, `G` ne se démontre pas du socle, de E1, de `Ω` et de 𝒰. (ii) U0 := `∀x ∃y Cause(y, x)` entraîne `□¬G`, et il existe, pour tout `Ω` comme ci-dessus, un modèle du socle où `Ω`, `∃x (x = x)` et U0 sont vrais dans `s`.

Preuve. Soit 𝔐 un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s`.

(a) Modèle, construction α. Ajouter un objet nouveau `g` au domaine de chaque situation, cause de rien et effet de rien, qu'aucun nom de `Ω` ne désigne.

1. Aucun couple de cause n'est ajouté : FE, Acyc et l'irréflexivité valent comme dans 𝔐 ; la rigidité aussi, les noms étant inchangés. C'est un modèle du socle (§1).
2. `Ω` et `∃x (x = x)` sont vrais dans `s` (L8).
3. `g` appartient au domaine de chaque situation : il est inévitable (D20).
4. Rien n'est cause de l'existence de `g` dans aucune situation : `g` ne dépend de rien dans aucune situation (D19, T12 (e)) ; il est nécessaire (D2, 3).
5. `G` est vrai dans chaque situation (D1, 4).

(b) Modèle, construction β. Ajouter une situation `sv`, de domaine vide, où chaque extension est vide et chaque nom désigne le même objet que dans 𝔐.

1. Dans `sv`, la relation de cause est vide : FE, Acyc et l'irréflexivité y valent ; la rigidité aussi. C'est un modèle du socle.
2. `Ω` et `∃x (x = x)` sont vrais dans `s` (L8).
3. Sv est vraie (`sv`). Par U, `sv` est possible de partout ; aucun objet n'appartient à tous les domaines : aucun n'est inévitable (D20).
4. `□¬G` (T10, 3).

(c) Modèle. Par (a) et (b), `G` et « un être inévitable existe » sont vrais dans un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s`, faux dans un autre ; Sv est fausse dans le premier (`g` est dans chaque domaine), vraie dans le second. `G`, Sv et « un être inévitable existe » portent sur un modèle entier ; par la correction étendue (§1), aucun ne se démontre, ni sa négation, du socle, de `∃x (x = x)` et de `Ω`. `◇G` et `G` s'entraînent, `◇¬G` et `¬G` aussi (T3d) : une démonstration de `◇G` ou de sa négation donnerait, par MP ou par MT, une démonstration de `G` ou de `¬G` ; il n'y en a donc pas, ni pour `◇¬G`. E1 n'entre dans la démonstration que sous la forme `∃x (x = x)` (D17 ; lemme de réduction, (5)). Ce que donnent des observations admises, dans le langage objet, est un `Ω` (lemme de réduction) ; depuis la clause (2 bis) d'AO, ce qui en reste admis ne se contredit pas, et le lemme du modèle canonique lui donne un modèle du socle avec `∃x (x = x)` : (a) à (c) s'appliquent.

(d) (i) Modèle. Soit 𝔐 un modèle du socle où `Ω`, `∃x (x = x)` et 𝒰 sont vrais dans `s`, et 𝔐′ le modèle qu'en tire la construction β de (b). β ne change ni le domaine de `s`, ni ses extensions, ni ce que désignent les noms : un énoncé sans `□` ni `◇` se calcule dans `s` sur ce domaine et ces extensions (§1 : `∃` et `∀` portent sur le domaine de `s` ; S), et garde sa valeur dans `s`. 𝒰 reste vrai dans `s`, comme `Ω` et `∃x (x = x)` (L8) ; `□¬G` y est vrai (T10, (b), 3), donc `G` faux dans `s` (T). Par la correction étendue (§1), `G` ne se démontre pas du socle, de `∃x (x = x)`, de `Ω` et de 𝒰 ; E1 n'y entre que sous la forme `∃x (x = x)` (D17).

(ii) RC, puis modèle.

1. Supposons U0 et `G` vrais dans `s`. Un être nécessaire `x` existe dans `s` (D1). U0 lui donne un `y` du domaine de `s`, cause de son existence dans `s`, distinct de lui (D4) ; `x` dépend de `y` dans `s` (D19), contre D2. `G` est donc faux dans `s` (absurde négatif) : `¬G` (D1).
2. `◇G` entraîne `G` (T3d) : par contraposition, `¬G` dans `s` donne `□¬G` dans `s` (sens de `◇` et de `□`, §1).
3. Modèle, construction (iv) de T17 de M1, sans cycle (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)) : ajouter des objets nouveaux `w1`, `w2`, …, un pour chaque entier, au domaine de chaque situation de 𝔐 ; dans chacune, `w(n+1)` est cause de l'existence de `wn`, et `w1` de celle de chaque objet de 𝔐 qui appartient au domaine. FE vaut (chaque effet est dans le domaine), l'irréflexivité aussi, Acyc aussi (aucun objet de 𝔐 n'est cause d'un `wn`, et une suite de causes partie d'un objet de 𝔐 reste dans 𝔐, sans cycle, ou passe à `w1` puis à des indices croissants), la rigidité aussi, les noms étant inchangés : c'est un modèle du socle. Chaque couple ajouté contient un objet ajouté : `Ω` et `∃x (x = x)` restent vrais dans `s` (L8). Chaque objet du domaine de `s` y a une cause qui y existe (`w(n+1)` pour `wn`, `w1` pour tout objet de 𝔐) : U0 est vrai dans `s`, quel que soit `Ω`.

Repose sur L8, §1 (modèle du socle, correction étendue), U, T, T3d, T10, P1, D1, D2, D4, D8, D17, D19, D20, T12 (e), FE, Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), construction (iv) de T17 de M1, lemme de réduction, clause (2 bis) d'AO, lemme du modèle canonique, B, S, R, RC.

Portée. Le résultat vaut pour le socle actuel : un axiome nouveau de la forme `◇G` établirait `G` sans observation (T3b), et le même avec `◇¬G` établirait `¬G` (T3a) ([m1-debat](../m1/debat.md), ligne « Critère positif du naturaliste »).

Conséquence. U0 n'est pas un universel (R) : le modèle 2 de T6 le rend faux. Tiré de l'observation, c'est un universel (O), donc une hypothèse ; comme prémisse, il n'a pas besoin de Loi_n. Dans `r`, Pr et Pc l'entraînent, sans réciproque (modèle, sans cycle sous Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)) : `r` de domaine {`c1`, `c2`, …}, `c(n+1)` cause de l'existence de `cn`, et `a`, hors de tout domaine, cause de celle de `c1` : U0 vrai dans `r`, Pc fausse), et il entraîne Pr_i, par où passe sa route vers `¬G`. Une route de l'observation vers `G` demande un universel avec `□` ou `◇`, de la forme de Nec, qu'aucune observation n'établit (§4) ; une route vers `¬G` n'en demande pas.

## T23. Les autres hypothèses de M2 ne se tranchent par aucune observation

Énoncé. Soit `Ω` comme en T22. Pour chacune des hypothèses suivantes, il existe un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s` et l'hypothèse vraie, et un autre où ils sont vrais et l'hypothèse fausse : Cont, Nec, Pn, Pn_i, (b_L4), (c′_tot), (c′) sous chacune des lectures de T28, Pr_i, H2_d, H2_s. Aucune, ni sa négation, ne se démontre donc du socle, de E1 et d'un ensemble d'observations admises (correction étendue, lemme de réduction, clause (2 bis) d'AO, lemme du modèle canonique, comme en T22 (c)).

Preuve. Modèle. Soit 𝔐 comme en T22. Les constructions α et β sont celles de T22. Les autres :

- **ρ** : retirer de 𝔐 toutes les situations autres que `s`. FE, l'irréflexivité et la rigidité valent dans `s` comme avant ; L8. Il n'y a qu'une situation : tout objet du domaine de `s` est inévitable, aucun objet n'est contingent au sens de (c′), et la dépendance ne peut varier d'une situation à une autre. Acyc vaut (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).
- **γ** : ajouter deux situations `s1+` et `s2+` et deux objets nouveaux `p` et `q`, cause de rien et effet de rien ; `p` appartient au domaine de chaque situation de 𝔐 et de `s1+`, `q` à celui de `s` et de `s2+`, et à aucun autre. Aucun couple de cause n'est ajouté : modèle du socle ; L8. `p` manque dans `s2+`, `q` dans `s1+` : tous deux sont contingents (D3), et chaque situation contient `p` ou `q`. Acyc vaut (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).
- **δ** : ajouter un objet nouveau `g` au domaine de chaque situation, et, si 𝔐 n'a qu'une situation, une situation de domaine {`g`} ; ajouter un objet nouveau `h` au seul domaine de `s` ; dans `s`, `h` est cause de l'existence de `g`. FE (`g` est dans le domaine de `s`), l'irréflexivité (`h` et `g` sont distincts) et la rigidité valent ; L8. `g` est inévitable ; il dépend de `h` dans `s` (D19) et n'en dépend pas dans une autre situation, où rien n'est cause de `g` ; `h` existe dans `s`. Acyc vaut (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).
- **φ′** (remplace φ ; vaut avec et sans Acyc) : ajouter des objets nouveaux `g0`, `g1`, …, un pour chaque entier, au domaine de chaque situation ; dans `s`, `g(n+1)` est cause de l'existence de `gn`. FE, Acyc, l'irréflexivité et la rigidité valent ; L8. `g0` est inévitable et dépend de `g1` dans `s` ; dans `s`, chaque `gn` ne dépend que de `g(n+1)` : toute suite de dépendance partie de `g0` parcourt les indices croissants, et aucune suite finie ne relie `g0` à une chose qui ne dépend de rien dans `s`.
- **η** : ajouter un objet nouveau `g` au domaine de chaque situation, cause de rien et effet de rien, et, si 𝔐 n'a qu'une situation, une situation de domaine {`g`} ; ajouter un objet nouveau `v` au seul domaine de `s`, cause de rien et effet de rien. Modèle du socle ; L8. `g` est nécessaire (comme en T22 (a)) : `G` est vrai ; `v` est contingent (D3), existe dans `s` et n'y a pas de cause : il n'a pour cause aucun être nécessaire, et aucune suite de causes ne part de lui. Acyc vaut (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).

Verdicts :

| Hypothèse | Vraie dans | Fausse dans |
|---|---|---|
| Cont | β (aucun inévitable) | α (`g`) |
| Nec | ρ (une seule situation) | β (le domaine de `s` n'est pas vide, celui de `sv` l'est) |
| Pn_i | ρ | δ |
| Pn | ρ (la dépendance ne peut varier) | δ (Pn entraîne Pn_i) |
| (b_L4) | β (aucun inévitable : vraie à vide) | φ′ |
| (c′_tot) | β (`sv` ne contient aucun contingent) | γ |
| (c′), chacune des lectures de T28 | β (`sv` évite tout ensemble de contingents) | γ (l'ensemble fini {`p`, `q`}, et les contingents de `s`, qui le contiennent, rencontrent chaque situation) |
| Pr_i | β (vraie à vide) | α (`g` est inévitable, existe dans `s` et n'y a pas de cause) |
| H2_d, H2_s | β (`G` est faux : l'antécédent est faux, S) | η |

Chaque hypothèse du tableau porte sur un modèle entier ; la correction étendue (§1) conclut comme en T22 (c).

Repose sur L8, T22, T10, §1 (modèle du socle, correction étendue), D1, D2, D3, D19, D20, T12 (e), FE, Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), D4 (irréflexivité), lemme de réduction, clause (2 bis) d'AO, lemme du modèle canonique, B, S, RC.

## T24. Pc se réfute par deux observations et ne s'établit par aucune

Énoncé. Soit `Ω` comme en T22.

- (a) Si `Ω` contient `Cause(a, b)` et `¬E(a′)`, où `a′` est `a` ou lui est relié par une chaîne d'identités de `Ω`, Pc est fausse dans `s` dans tout modèle du socle où `Ω` est vrai dans `s`.
- (b) Il existe un modèle du socle où `Ω` et `∃x (x = x)` sont vrais dans `s` et Pc fausse dans `s`.
- (c) Si `Ω`, joint au socle, ne se contredit pas et ne contient aucun couple comme en (a), il existe un modèle du socle où `Ω`, `∃x (x = x)` et Pc, dans toute situation, sont vrais.

Preuve. (a) RC. `a` et `a′` désignent le même objet (§1, sens de `=`) ; dans `s`, cet objet est cause de l'existence de celui de `b` (`Cause(a, b)` vrai) et n'appartient pas au domaine de `s` (`¬E(a′)` vrai, D8). Pc, qui veut qu'il existe dans `s`, y est fausse.

(b) Modèle, construction ε. Ajouter un objet nouveau `v` au domaine de `s` et un objet nouveau `w` à aucun domaine ; dans `s`, `w` est cause de l'existence de `v`. FE (`v` est dans le domaine de `s`), l'irréflexivité (`w` et `v` sont distincts) et la rigidité valent ; L8. `w` est cause de l'existence de `v` dans `s` et n'y existe pas : Pc est fausse dans `s`. Acyc vaut, `w` n'étant l'effet de rien (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).

(c) Modèle. Le modèle canonique du lemme ([cadre](../../socle/cadre/4-termes-premiers.md), §4), où le domaine de `s` contient de plus la classe de chaque cause d'un énoncé positif de cause de `Ω`.

1. Le lemme ne fait échouer le modèle que dans quatre cas, cinq si Acyc est admis au socle (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), dont chacun donne une contradiction de `Ω` et du socle ; aucun ne porte sur la cause d'un énoncé de cause, et le cinquième, s'il y a lieu, ne porte que sur les couples, que l'ajout ne change pas (DÉMONTRÉ ; le cinquième cas : DÉMONTRÉ SOUS HYPOTHÈSES Acyc). L'ajout crée un seul cas de plus : `¬E(t′)` dans `Ω`, avec `t′` dans une classe ajoutée, c'est-à-dire relié à la cause `a` d'un énoncé `Cause(a, b)` de `Ω` ; ce cas est exclu par hypothèse.
2. Les énoncés positifs de `Ω` sont vrais par construction ; ses négations aussi : une classe qui n'est ni celle d'un `t` dont `E(t)` est dans `Ω`, ni celle d'un effet, ni celle d'une cause, reste hors du domaine, et les autres négations se règlent comme dans le lemme (A1, A2, FE, irréflexivité de D4).
3. Dans `s`, chaque couple de la relation de cause vient d'un énoncé positif de `Ω`, et la classe de sa cause est dans le domaine : Pc vaut dans `s`. Dans `s0`, la relation de cause est vide : Pc y vaut à vide.

Repose sur §1 (sens de `=`, modèle du socle, sémantique des énoncés atomiques), D8, FE, Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), D4 (irréflexivité), T12 (e), A1, A2, L8, lemme du modèle canonique, B, S, RC.

Statut : DÉMONTRÉ ; dans les conséquences, la phrase « elle est la seule dans ce cas » : DÉMONTRÉ SOUS HYPOTHÈSES Acyc.

Conséquences. Admises sous réserve (AO), deux observations, `Cause(a, b)` et `¬E(a)`, rendent Pc fausse dans la situation réelle, sous la même réserve ; aucun ensemble d'observations admises n'établit Pc. Pc est, comme Acyc, (b), (b_∃) et (b_s) (T18 de M1), réfutable par l'observation, jamais établie par elle ; si Acyc est admis au socle, elle est la seule dans ce cas parmi les hypothèses de M2 (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)). Une observation `Cause(a, b)` ne donne pas `E(a)` (complément d'« observation », §4) : elle n'est pas une instance observée de Pc, lecture que le cadre écarte. Le cas d'une cause qui a cessé d'exister relève de M3 ([m0-hypotheses](../m0/hypotheses.md), Pc), « temps » n'étant pas défini. La réfutation de Pc ne touche pas la route de T27 : `Cause(a, b)` et `¬E(a)` sont vrais avec (b_s), Pr_c, Pn_i, E1 et `G` (modèle : `r` désignée de domaine {`b`, `g`}, `s2` de domaine {`g`}, `a` hors de tout domaine ; dans `r`, `a` et `g` sont causes de l'existence de `b`) .

## T25. Pr se décompose, et sa part qui sert ¬G porte sur les inévitables

Énoncé. Sous « aucune retenue » :

- (a) Pr équivaut à la conjonction de Pr_c et de Pr_i ;
- (b) Pr_i entraîne `□¬G` ;
- (c) Cont entraîne Pr_i ; la réciproque est fausse ;
- (d) Pr_c, même avec E1, ne tranche pas `G` ;
- (e) « Pr entraîne ¬G » ([m0-hypotheses](../m0/hypotheses.md)) passe par Pr_i seule.

Preuve. (a) RC. Une chose qui existe dans `s` est inévitable ou ne l'est pas, et dans ce cas elle est contingente (B, D3, D20). Sous « aucune retenue », chacune a une raison d'exister dans `s` si et seulement si elle y a une cause (conventions). Pr dans `s` dit donc que tout contingent et tout inévitable qui existent dans `s` y ont une cause : c'est Pr_c dans `s` jointe à Pr_i dans `s` (S, sens de `∀`, §1).

(b) RC. Supposons Pr_i et `G` vrai dans une situation `s′`. Un être nécessaire `x` existe dans `s′` (D1) ; il est inévitable (D2) ; Pr_i lui donne une cause dans `s′`, dont il dépend (D19), contre D2. `G` est donc faux dans chaque situation (absurde négatif) : `□¬G` (§1).

(c) RC. Sous Cont, aucun inévitable n'existe : Pr_i est vraie à vide (S). Réciproque, modèle : une seule situation, de domaine {`a`} ; `w`, hors de tout domaine, est cause de l'existence de `a`. `a` est inévitable et a une cause : Pr_i est vraie, Cont fausse (modèle sans cycle, Acyc ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).

(d) Modèle ([m0-hypotheses](../m0/hypotheses.md), Pr_c). Dans le modèle 1 de T6, Pr_c est vraie à vide, E1 et `G` aussi ; dans le modèle `s1` désignée de domaine {`x`}, `s2` vide, où `w`, hors de tout domaine, est cause de l'existence de `x` dans `s1`, Pr_c et E1 sont vrais, `G` faux (modèle sans cycle, Acyc ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).

(e) Par (a), Pr entraîne Pr_i (élimination de la conjonction) ; par (b), `□¬G`, donc `¬G` (T).

Repose sur T16, D1, D2, D3, D4, D19, D20, §1, Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), T, modèles 1 et 2 de T6, B, S, R, RC.

## L9. Portée de Pn_i sous Pc

Énoncé. Sous Pc, Pn_i et sa variante sur tous les objets du modèle s'équivalent. Sans Pc, la variante est plus forte.

Preuve. RC. La variante entraîne Pn_i : ses instances comprennent celles de Pn_i. Réciproquement, sous Pc : soient `x` inévitable et `y` un objet quelconque, `x` dépendant de `y` dans `s` ; `y` est cause de l'existence de `x` dans `s` (T12 (e)), donc existe dans `s` (Pc) ; `y` existe dans au moins une situation, et Pn_i s'applique. Sans Pc, modèle : deux situations de domaine {`x`} chacune ; un objet `y` qui n'appartient à aucun domaine est cause de l'existence de `x` dans la première seulement. Pn_i est vraie (`y` n'existe nulle part), la variante fausse.

Repose sur Pc, T12 (e), D19, D20, §1, B, S, Acyc (contre-modèles ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), RC. Lue sur le seul domaine de la situation d'évaluation, Pn_i ne donne pas L4 ([m0-resultats](../m0/resultats.md), L4) ; sous Pc, les deux lectures qui restent portent sur les mêmes cas, comme les trois lectures de (b) (T19 de M1, remarque).

## T26. Sous Pc et Pn_i, G équivaut à la négation de Pr_i

Énoncé. Sous « aucune retenue » :

- (a) sous Pc et Pn_i, `G` équivaut à la négation de Pr_i : Dieu existe si et seulement si un inévitable existe sans cause dans au moins une situation ;
- (b) sous Pc, Pn_i et (b_L4), Pr_i, `¬G` et Cont s'équivalent, et « un être inévitable existe » équivaut à `G` ;
- (c) sans Pn_i : Pc dans `r`, (b) dans `r`, E1 et Pr_c dans `r` entraînent la négation de Pr_i ; d'où, par T25 (a), l'incompatibilité de Pr, Pc, (b) et E1 (T19 (a) de M1), qui passe par Pr_c et Pr_i ;
- (d) sous H2, l'une ou l'autre lecture, Pc, (b) dans `r`, Pn_i et E1, `G`, Pr_c et la négation de Pr_i s'équivalent, et exactement l'une de Pr_c et Pr_i est vraie ; sans H2, `G` n'entraîne pas Pr_c.

Preuve. (a) Sens direct, RC, sans hypothèse : si `G` est vrai dans `s`, un être nécessaire `x` y existe (D1) ; il est inévitable (D2) et n'a de cause dans aucune situation (D2, D19 ; D4 pour lui-même) : Pr_i est fausse dans `s`.

Sens réciproque, RC.

1. Pr_i est fausse : il existe une situation `s` et un inévitable `z` qui existe dans `s` sans y avoir de cause ; `z` ne dépend de rien dans `s` (D19, T12 (e)).
2. Soient une situation `s′` et un objet `y` tels que `z` dépende de `y` dans `s′`. `y` est cause de l'existence de `z` dans `s′` (T12 (e)) ; par Pc, `y` existe dans `s′`, donc dans au moins une situation.
3. Par Pn_i, `z` dépend de `y` dans toute situation, donc dans `s`, contre 1 (A2).
4. `z` ne dépend de rien dans aucune situation (absurde négatif, 2, 3) ; il est inévitable : il est nécessaire (D2), et `G` est vrai (D1).

Sans Pc, modèle : deux situations `s1` et `s2`, de domaine {`z`} chacune ; un objet `y` qui n'appartient à aucun domaine est cause de l'existence de `z` dans `s2`. Pn_i est vraie (`y` n'existe nulle part), Pc fausse dans `s2`, Pr_i fausse (`z` n'a pas de cause dans `s1`), `G` faux (`z` dépend de `y` dans `s2`). Sans Pn_i, modèle : `s1` de domaine {`z`}, `s2` de domaine {`z`, `y`}, `y` cause de l'existence de `z` dans `s2`. Pc est vraie, Pn_i fausse, Pr_i fausse, `G` faux. Avec la variante de Pn_i sur tous les objets, l'étape 2 n'a pas besoin de Pc (L9).

(b) RC. Pr_i entraîne `¬G` (T25 (b)). `¬G` entraîne Cont : si un inévitable existait, L4 (Pn_i, Pc, (b_L4)) donnerait `G` (contraposition, MP). Cont entraîne Pr_i (T25 (c)). Les trois s'entraînent en cercle (enchaînement) : ils s'équivalent. « Un être inévitable existe » entraîne `G` (L4) ; `G` entraîne qu'un être nécessaire existe, donc un inévitable (D1, D2).

(c) RC.

1. Par E1, une chose `x0` existe dans `r`.
2. Prolonger dans `r` la suite `x0, u1, u2, …` tant que son dernier terme dépend de quelque chose dans `r`, en prenant pour terme suivant un être dont il dépend, donc une de ses causes (T12 (e)) ; chaque terme ajouté existe dans `r` (Pc dans `r`).
3. Par (b) dans `r`, la suite s'arrête : sinon, infinie, elle ne se prolongerait plus et n'aurait pas de dernier terme. Son dernier terme `z` existe dans `r` (1, 2) et n'y dépend de rien, donc n'y a pas de cause.
4. Si `z` était contingent, Pr_c lui donnerait une cause dans `r` (T16 (b)), contre 3 : `z` est inévitable (D3, D20, B).
5. `z` est un inévitable qui existe dans `r` sans y avoir de cause : Pr_i est fausse (D20). Jointe à Pr_i, la conjonction se contredit (A2) ; par T25 (a), Pr, Pc, (b) et E1 ne sont pas vrais ensemble.

C'est le pas de L7 ([m0-resultats](../m0/resultats.md)), mené à partir de `x0` sans distinguer s'il est contingent.

(d) RC, assemblage. Sous H2, l'une ou l'autre lecture, Pc, (b) dans `r`, Pn_i et E1 :

1. Pr_c entraîne `G` : L7 (E1, Pr_c, Pc dans `r` et dans toute situation, (b) dans `r`, Pn_i).
2. `G` entraîne Pr_c : T29 (a), avec H2.
3. `G` équivaut à la négation de Pr_i : (a), avec Pc et Pn_i.
4. Par 1 à 3, `G`, Pr_c et la négation de Pr_i s'équivalent (enchaînement) ; par B, exactement l'une de Pr_c et Pr_i est vraie.

Pc est requise dans toute situation, à l'étape 5 de L7 et à l'étape 2 de (a) : avec Pc dans `r` seulement, `G` peut différer de la négation de Pr_i (contre-modèle de L7 de M0 avec Pc dans la seule situation réelle : `z` inévitable, sans cause dans `r`, dépend en `s′` d'un objet hors de tout domaine ; H2 y est vraie à vide, Pr_c et la négation de Pr_i vraies, `G` faux). Sans H2, modèle : `r` désignée de domaine {`g`, `v`}, `s2` de domaine {`g`}, relation de cause vide ; `g` est inévitable et ne dépend de rien, `G` est vrai ; Pc, (b) et Pn_i sont vraies à vide, E1 aussi ; `v`, contingent, existe dans `r` sans cause : Pr_c est fausse.

Repose sur Pc, Pn_i, (b_L4), (b), E1, H2, L4, L7, T29 (a), T12 (e), T16, T25, D1, D2, D3, D4, D19, D20, §1, A2, A3, B, S, Acyc (contre-modèles ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), RC.

Statut : DÉMONTRÉ ; (c) : DÉMONTRÉ SOUS HYPOTHÈSES Pc, (b), Pr_c, [choix successifs](../m3/hypotheses.md), établi avec observation (E1) ; (d) : DÉMONTRÉ SOUS HYPOTHÈSES H2, Pc, (b), Pn_i, choix successifs, établi avec observation (E1).

Conséquence. Sous Pc, Pn_i et E1, la question « faut-il un être nécessaire ? » est celle de Pr_i : un inévitable existe-t-il sans cause dans au moins une situation ? Avec (b), Pr_c répond non à Pr_i, donc oui à `G` (L7) ; Pr_i, elle, donne `¬G`. Pr_c et Pr_i sont deux thèses sur la cause, de même forme, l'une sur les contingents, l'autre sur les inévitables ; sous Pc, (b) et E1, elles s'excluent. Pour qui tient H2, la prémisse de possibilité est aussi une thèse sur la cause d'un contingent : sous Pc, (b), Pn_i et E1, `◇G` équivaut à Pr_c (T3d, (d)). Sous ces mêmes hypothèses sans H2, Pr_c est strictement plus forte que `G` (même modèle).

## T27. Une route de E1 vers un être nécessaire sans Pc

Énoncé. Sous « aucune retenue » : (a) E1, Pr_c dans `r` et (b_s) dans `r` donnent un inévitable qui existe dans `r` sans y avoir de cause ; Pr_i est donc fausse. (b) Avec, de plus, (b_s) dans toute situation et Pn_i, `G`. Pc n'est pas employée.

Preuve. Lemme, RC : sous (b_s) dans `s`, toute chose qui existe dans `s` et y dépend d'une chose y dépend d'un être qui existe dans `s`. Sinon, une chose `v` existe dans `s`, y dépend d'une chose et d'aucun être qui existe dans `s` ; la suite réduite à `v` a ses termes dans le domaine de `s` et ne peut être prolongée par aucun être qui existe dans `s` ; par (b_s), son dernier terme `v` ne dépend de rien dans `s`, contre l'hypothèse (A2). Lecture de (b_s) employée : une suite dont les termes existent dans `s` est « qu'on ne peut plus prolonger » si aucun être qui existe dans `s` ne la prolonge. C'est la seule lecture compatible avec le registre : lue sur tous les objets, (b_s) équivaut à (b) sous FE, qui met dans `s` tous les termes d'une suite infinie ; le témoin de T19 (b) de M1 (`x` causé par `a`, absent) rendrait alors vraies Pr, E1 et (b_s) sans Pc, contre la ligne (b_s) du registre ; et T27 (a) serait faux, son contre-modèle en témoignant.

(a) RC.

1. Par E1, une chose `x0` existe dans `r`.
2. Prolonger dans `r` la suite `x0, u1, …` tant que son dernier terme dépend de quelque chose dans `r`, en prenant pour terme suivant un être qui existe dans `r` et dont il dépend (lemme).
3. Par (b_s) dans `r`, la suite s'arrête sur un terme `z` qui existe dans `r` et n'y dépend de rien : sinon, infinie, elle ne se prolongerait plus et n'aurait pas de dernier terme. `z` n'a pas de cause dans `r` (D19, T12 (e)).
4. Si `z` était contingent, Pr_c lui donnerait une cause dans `r` (T16 (b)) : `z` est inévitable (D3, D20, B), et Pr_i est fausse.

(b) RC. Soient `s′` et `y` tels que `z` dépende de `y` dans `s′`. `z` existe dans `s′` (D20) ; par le lemme ((b_s) dans `s′`), `z` dépend dans `s′` d'un être `y′` qui existe dans `s′` ; par Pn_i, `z` dépend de `y′` dans toute situation, donc dans `r`, contre 3 (A2). `z` ne dépend de rien dans aucune situation (absurde négatif) : il est nécessaire (D2) ; `G` (D1).

Contre-modèle, (b) au lieu de (b_s) : `r` désignée de domaine {`x`}, `s2` vide ; un objet `a` qui n'appartient à aucun domaine est cause de l'existence de `x` dans `r`. Pr_c est vraie dans `r` (`x` a une cause), (b) aussi (la suite `x, a` s'arrête sur `a`, qui ne dépend de rien), E1 aussi ; aucun objet n'est inévitable (`s2` est vide). (b_s) est fausse dans `r` : `x` ne dépend que de `a`, qui n'existe pas dans `r`.

Repose sur E1, (b_s), lecture R1 de (b_s), Pr_c, Pn_i, T12 (e), T16, D1, D2, D3, D19, D20, §1, A2, A3, B, S, Acyc (contre-modèles ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), RC.

Statut : DÉMONTRÉ SOUS HYPOTHÈSES Pr_c, (b_s), [choix successifs](../m3/hypotheses.md) ; pour `G`, de plus Pn_i ; établi avec observation (E1).

Conséquence. (b_s) fait dans L7 le travail de Pc et de (b) ensemble. M1 notait qu'elle ferme sans Pc la route de Pr vers `¬G` ; T27 montre qu'elle ouvre sans Pc la route de E1 vers `G`, avec Pr_c et Pn_i.

## T28. Portée de (c′)

Lectures (provenance : [m0-resultats](../m0/resultats.md), L6 ; « contingent » au sens de D3 ; un objet qui n'existe dans aucune situation n'existe dans aucune `s*`, si bien que l'inclure ne change aucune des trois lectures) :

- **(c′)** sur tout ensemble, lecture de M0 : pour tout ensemble d'objets contingents, il existe une situation possible où aucun n'existe ;
- **(c′_fin)** : de même pour tout ensemble fini ;
- **(c′_s)** : pour toute situation `s`, il existe une situation possible où n'existe aucun des contingents qui existent dans `s`.

Énoncé. (a) (c′) sur tout ensemble équivaut à (c′_tot). (b) Sous (c′_tot), de Sv et de « un être inévitable existe », un seul est vrai ; donc Cont équivaut à Sv, et ¬Sv à « un être inévitable existe ». (c) (c′_tot) entraîne (c′_fin) et (c′_s) ; ni (c′_fin) ni (c′_s), même avec ¬Sv, ne donne d'inévitable. (d) Aucune lecture ne se tranche par l'observation (T23).

Preuve. (a) RC. Sens direct : l'ensemble de tous les objets contingents est un ensemble d'objets contingents (quantification du langage d'analyse, §1) ; (c′) donne une situation `s*` où aucun n'existe : aucun contingent n'existe dans `s*`, c'est (c′_tot). Sens réciproque : (c′_tot) donne `s*` où aucun contingent n'existe ; pour tout ensemble de contingents, aucun de ses membres n'existe dans `s*`.

(b) RC. Soit `s*` donnée par (c′_tot). Si Sv, une situation est vide ; par U, elle est possible de partout, et aucun objet n'est inévitable (D20). Si ¬Sv, `s*` n'est pas vide ; une chose y existe, qui n'est pas contingente, donc inévitable (D3, D20, B) : c'est L6. Les deux cas s'excluent et s'épuisent (B) : un seul est vrai. Cont, « aucun être inévitable », équivaut donc à Sv, et sa négation à ¬Sv (contraposition).

(c) RC pour l'entraînement : `s*` évite tout ensemble de contingents. Modèle pour le reste ([m0-resultats](../m0/resultats.md), L6) : des situations `s_n`, `n` entier, de domaine {`c_k` : `k ≥ n`}, sans cause, rendent vraies (c′_fin) et ¬Sv, sans inévitable ; `s0` désignée de domaine {`a`} et `s1` de domaine {`b`}, sans cause, rendent vraies (c′_s) et ¬Sv, sans inévitable.

Repose sur §1 (langage d'analyse), U, D3, D20, L6, T23, B, S, RC.

Conséquence. Sous (c′_tot), « faut-il un être inévitable ? » se ramène exactement à ¬Sv : avec ¬Sv, un inévitable existe, et `G` suit sous Pn_i, Pc et (b_L4) (L4) ; avec Sv, `□¬G` (T10), que Sv donne déjà seule. (c′_tot) ne sert donc `G` qu'avec ¬Sv.

## T29. H2 et la raison du contingent

Énoncé. Sous « aucune retenue » :

- (a) `G` et H2_d, ou `G` et H2_s, entraînent Pr_c ; donc H2, sous l'une ou l'autre lecture, jointe à la négation de Pr_c, entraîne `¬G` ;
- (b) Pr_c, Pc et (b), avec Pn_i, entraînent que, dans toute situation `s`, tout contingent qui existe dans `s` y est relié à un être nécessaire par une suite finie de causes : le conséquent de H2_s, sans `G` pour antécédent ; d'où H2_s ;
- (c) H2_d entraîne H2_s ; la réciproque est fausse, même avec Pr_c, Pc, (b), Pn_i et `G` ;
- (d) ni H2_d ni H2_s ne se tranche par l'observation (T23).

Preuve. (a) RC. Si `G` est vrai dans une situation, il l'est dans toutes (P1, sens de `□`, U). Dans chaque situation `s`, le conséquent de H2_d ou de H2_s donne à tout contingent qui existe dans `s` une cause dans `s` : directement, ou `z1`, cause de l'existence de `z0 = x`. Il y a donc une raison d'exister (T16 (b)) : Pr_c vaut dans `s`. Par contraposition, la négation de Pr_c et H2 donnent `¬G` (contraposition, MP).

(b) RC. Soient `s` et un contingent `x` qui existe dans `s`.

1. Par Pr_c, `x` a une cause dans `s` (T16 (b)). Prolonger dans `s` la suite `x = z0, z1, …` tant que son dernier terme a une cause dans `s`, en prenant pour terme suivant une de ses causes ; chaque terme existe dans `s` (Pc ; `z0` par hypothèse).
2. Par (b) dans `s`, la suite s'arrête : sinon, infinie, elle ne se prolongerait plus et n'aurait pas de dernier terme. Son dernier terme `zn` n'a pas de cause dans `s`, donc n'y dépend de rien (D19, T12 (e)) ; `n ≥ 1` par 1.
3. Si `zn` était contingent, Pr_c lui donnerait une cause dans `s` : `zn` est inévitable (D3, D20, B).
4. Si `zn` dépendait de `y` dans une situation `s′`, `y` y existerait (Pc) et `zn` dépendrait de `y` dans `s` (Pn_i), contre 2 : `zn` ne dépend de rien dans aucune situation, il est nécessaire (D2).
5. Chaque `zi+1` est cause de l'existence de `zi` dans `s` (1) : `x` est relié à l'être nécessaire `zn` par une suite finie de causes. Le conséquent de H2_s est vrai dans `s`, donc H2_s (S).

(c) H2_d est le cas `n = 1` de H2_s (RC). Réciproque, modèle ([m0-bilan](../m0/bilan.md), « Transmis », H2) : `s1` désignée de domaine {`g`, `w`, `c`}, `s2` de domaine {`g`} ; dans `s1`, `g` est cause de l'existence de `w`, `w` de celle de `c`. `g` est inévitable, sans cause : nécessaire ; `w` et `c` sont contingents. Pr_c est vraie (`w` et `c` ont une cause dans `s1` ; `s2` n'a pas de contingent), Pc aussi (`g` et `w` existent dans `s1`), (b) aussi (les suites `c, w, g` et `w, g` s'arrêtent sur `g`), Pn_i aussi (`g` ne dépend de rien), `G` aussi. H2_s est vraie ; H2_d est fausse : la seule cause de `c` est `w`, qui n'est pas nécessaire.

Repose sur Pr_c, Pc, (b), Pn_i, P1, U, T, T12 (e), T16, T23, D1, D2, D3, D19, D20, §1, B, S, Acyc (contre-modèles ; provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)), RC.

Statut : DÉMONTRÉ ; (b) : DÉMONTRÉ SOUS HYPOTHÈSES Pr_c, Pc, (b), Pn_i, [choix successifs](../m3/hypotheses.md).

Conséquence. Qui tient `G` et H2 tient Pr_c : tout contingent qui existe a une cause. Un seul contingent sans cause, s'il existait, ferait tomber `G` ou H2. Réciproquement, Pr_c, avec Pc, (b) et Pn_i, donne la lecture par une suite sans rien supposer de `G`, et non la lecture directe.

## T30. La cause d'un contingent ne l'est pas là où il manque

M0 laisse une esquisse, « une raison nécessaire ne rend raison d'aucun contingent », et une question : qu'est-ce qui distingue une situation où un contingent existe d'une où il n'existe pas ? ([m0-bilan](../m0/bilan.md), « Transmis », H2).

Énoncé. Soit `c` un contingent (D3).

- (a) Soit P un énoncé faux dans au moins une situation possible. Aucune base d'intelligibilité dont chaque partie est vraie dans toute situation possible ne donne P. En particulier, aucune ne donne `E(c)`, ni `Cause(y, c)`.
- (b) Sous « aucune retenue », toute base minimale qui donne dans `s` une raison d'exister à `c` est de la forme `{Cause(u, t)} ∪ C` (T12, T16) ; ses identités sont vraies dans toute situation, et `Cause(u, t)` est faux dans toute situation où `c` manque (FE), et il en existe une (D3, D20) : la cause de `c` dans `s` ne l'est dans aucune situation où `c` manque, même si c'est un être nécessaire ; qu'elle le soit dans toute situation où `c` existe n'est ni établi ni exclu (vrai sous Pn et Pc, [hypothèses](hypotheses.md), Pn ; sous Pn seule si c'est un être nécessaire).
- (c1) Toute base qui donne dans `s` le pourquoi de `E(c)`, ou le comment de `Cause(y, c)`, contient `E(t)` ou `Cause(u, t)`, `t` relié à `c` par une chaîne d'identités de la base : un énoncé atomique vrai dans `s` et faux dans toute situation possible où `c` manque. Loi_n n'est pas employée ; pour `E(c)`, c'est T12.
- (c2) Sous Loi_n, toute base qui donne dans `s` le comment d'un énoncé faux dans une situation possible contient un énoncé atomique, ou la négation d'un énoncé atomique, vrai dans `s` et faux dans une autre situation possible. Sans Loi_n, (c2) ne vaut pas.

Preuve. (a) RC, sur les situations possibles.

1. Soit M une base dont chaque partie est vraie dans toute situation possible, et dont P se démontre avec le socle (D18). La démonstration n'emploie pas le complément, AO ni Ac (D18, énoncé atomique et son « Effet ») ; elle n'emploie qu'un nombre fini de parties de M, dont la conjonction est notée Q.
2. Supposer Q et en tirer P démontre `Q → P` à partir du seul socle (RC).
3. `Q → P` est vrai dans toute situation possible (correction étendue, lue sur les situations possibles, §1).
4. Q est vrai dans toute situation possible (hypothèse, S) : P l'est aussi (MP dans chaque situation), contre l'hypothèse sur P.
5. `E(c)` est faux dans une situation, `c` étant contingent (D3, D20). `Cause(y, c)` l'est aussi : dans une situation où `c` n'existe pas, FE le rend faux (contraposition).

(b) RC. Sous « aucune retenue », une raison d'exister est donnée par une base par une cause (T16 (b)), et une base minimale de cette sorte est `{Cause(u, t)} ∪ C` (T12). Une identité `t = u′` vraie dans `s` l'est dans toute situation : les deux noms y désignent le même objet (identité entre situations, sens de `=`, §1). Dans toute situation, `t` désigne donc `c` ; dans une situation où `c` manque, `Cause(u, t)` est faux (FE, contraposée), et une telle situation existe, `c` n'étant pas inévitable (D3, D20). Ce pas n'emploie pas (a).

(c1) RC, sans Loi_n. Soit une base qui donne dans `s` le pourquoi de `E(c)`, ou le comment de `Cause(y, c)`. Si elle donne `Cause(y, c)`, elle donne `E(c)` (FE, MP). Par T11, sens « seulement si », dont l'étape 4 (a) couvre les bases qui contiennent des universels, elle contient `E(t)` ou `Cause(u, t)`, `t` relié à `c` par une chaîne d'identités de la base. Cet énoncé est vrai dans `s`, la base y étant vraie (D18). Les identités de la chaîne sont vraies dans toute situation (identité entre situations, sens de `=`, §1) : `t` désigne `c` partout. Dans une situation où `c` manque, `E(t)` est faux (D8) et `Cause(u, t)` aussi (FE, contraposée) ; une telle situation existe (D3, D20). Pour `E(c)`, D18 donne un pourquoi, et (c1) n'est que T12.

(c2) RC, sous Loi_n. Les parties d'une base sont des axiomes ou des définitions, des énoncés atomiques ou leurs négations, des universels (D18). Les axiomes du socle écrits dans le langage objet et les définitions valent dans toute situation possible (correction étendue, §1). Un universel (R) est vrai dans toute situation possible (correction étendue) ; un universel qui ne l'est pas ne compte pas comme loi et ne donne aucun comment (Loi_n). Si chaque énoncé atomique, et chaque négation, de la base était vrai dans toute situation, chaque partie le serait, et (a) exclurait que la base donne l'énoncé visé. L'un d'eux est donc faux dans une situation possible ; il est vrai dans `s`, la base y étant vraie (D18).

Sans Loi_n, modèle : deux situations `s` et `s′`, un objet `a` dans les deux domaines, `H(a)` vrai dans les deux, `F(a)` vrai dans `s` seulement, aucune cause ; c'est un modèle du socle. La base `{∀x (H(x) → F(x)), H(a), E(a)}` est vraie dans `s` ; son universel est faux dans `s′`, et ne compterait pas sous Loi_n. Avec le socle, elle donne `F(a)` dans `s` ; aucune partie stricte ne suffit (sans `E(a)`, un modèle met `a` hors du domaine avec `¬F(a)` ; sans `H(a)` ou sans l'universel, rien ne relie `a` à `F`) ; la clause d'asymétrie est remplie (un seul nom, `a`), Pert est sans objet (une seule condition). `F(a)` est faux dans `s′`, et ses énoncés atomiques, `H(a)` et `E(a)`, sont vrais dans `s` et dans `s′` : aucun ne varie.

Repose sur la correction étendue (§1), N (restriction), D18 (base, Loi_n, « Effet »), T12, T16, FE, D3, D12, D20, identité entre situations, §1, S, R, RC ; (c1) sur T11, FE, D3, D8, D20 et l'identité entre situations, sans Loi_n ; (c2) sur la correction étendue (§1), D18 (base, Loi_n) et (a).

Conséquences.

- « Varie » : stipulation de vocabulaire ([lexique](../../lexique.md), provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)). Si `c` a une cause dans `s`, ce qui distingue une situation où `c` existe d'une où il n'existe pas tient, dans le cadre, à au moins un énoncé atomique qui varie : d'abord `Cause(u, t)`, que sa cause le cause ; puis, dans tout comment de cet énoncé, un énoncé qui varie et porte sur `c`, son existence ou une cause de son existence (c1). Sans cause dans `s`, `c` y est un fait brut quant à son existence (D6), et rien de tel n'est démontré. Aucune base faite de parties vraies dans toute situation ne donne `E(c)` ni `Cause(u, c)` (a).
- Si la cause est un être nécessaire `g` et qu'un comment de `Cause(g, c)` contient `F(g)`, `F` une propriété, qui varie, `F` est un accident de `g` (D12, D20) ; D2 ne l'exclut pas. Ce comment contient en outre un énoncé qui varie et porte sur `c` (c1).
- Pour `Cause(g, c)`, l'énoncé qui varie peut être `E(c)` seul : dans le modèle `s1` désignée de domaine {`g`, `c`}, `s2` de domaine {`g`}, `F` d'extension {`g`} partout, `g` cause de l'existence de `c` dans `s1`, la base `{U, F(g), ¬F(c), E(g), E(c)}`, où `U = ∀x ∀y ((F(y) ∧ ¬F(x)) → Cause(y, x))` est vrai dans toute situation, donne le comment de `Cause(g, c)` dans `s1` ; ce comment et le pourquoi de `E(c)` se donnent alors l'un l'autre. Cela suit la lecture littérale de la clause d'asymétrie, qui ne s'applique pas à un énoncé à deux noms (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)).
- En remontant les comment : sur `E(t)`, une base donne le pourquoi, non le comment (D18), et la remontée se poursuit par le pourquoi, une cause, s'il en a une (T16) ; sur tout autre énoncé qui varie, chaque comment passe par un autre énoncé atomique, ou une négation, qui varie (c2) : régression sans fin, cycle, ou énoncé qui varie sans comment. Aucun des trois n'est démontré ; c'est la structure de T21 de M1 pour les lois.
- Le résultat vaut pour toute cause d'un contingent, nécessaire ou non : il ne sert ni `G` ni `¬G`. Pour un inévitable dépendant, `E(x)` est vrai dans toute situation, et une base de parties vraies partout peut le donner (`Cause(g, x)` vrai dans toute situation) : l'esquisse de M0 ne s'étend pas à lui.

## Ce que la valeur fixée change pour la prémisse de possibilité

M1 transmet : T20 donne, selon la valeur, une route de chaque côté ([m1-bilan](../m1/bilan.md), « Transmis »). Sous « aucune retenue », valeur fixée :

- aucune observation ne tranche `◇G` ni `◇¬G` (T22) ;
- vers `◇G` (donc `G`, T3d), quatre routes signalées : E1, Pr_c, Pc, (b) et Pn_i (L7) ; E1, Pr_c, (b_s) et Pn_i, sans Pc (T27) ; (c′_tot), ¬Sv, Pn_i, Pc et (b_L4) (L6, L4) ; Nec, E1, Pn_i, Pc et (b_L4) (M0, L4) ;
- vers `◇¬G` (donc `¬G`), la route de Pr passe par Pr_i seule (T25), qui, à la différence de Pr, est compatible avec Pc, (b), Pn_i et E1 : le modèle 2 de T6 les rend tous vrais, Pr_i à vide ; H2, sous l'une ou l'autre lecture, avec la négation de Pr_c (T29 (a)) ; U0, universel sans `□` ni `◇`, qui passe par Pr_i dans `r` (T22 (d)) ; Cont et Sv donnent `□¬G` (M0) ;
- sous Pc et Pn_i, `◇G`, `G` et la négation de Pr_i s'équivalent (T3d, T26 (a)) : la prémisse de possibilité devient une thèse sur la cause d'un inévitable ; sous H2, Pc, (b), Pn_i et E1, elle équivaut aussi à Pr_c, thèse sur la cause d'un contingent (T26 (d)) ;
- sous Pc et (b) dans `r`, et E1, une chose existe dans `r` sans cause ni raison (T26 (c), étapes 1 à 3 ; T19 (a) de M1) : un inévitable sous Pr_c, un contingent sous Pr_i, qui s'excluent (T26 (c)) ; sous Pc, (b), Pn_i et E1, Pr_c est strictement plus forte que `G` : elle l'entraîne (L7), la réciproque est fausse (modèle : `r` désignée de domaine {`g`, `v`}, `s2` de domaine {`g`}, relation de cause vide ; `G`, Pc, (b), Pn_i et E1 vrais, Pr_c fausse).

Sous les valeurs non retenues, Pr_i ne serait pas une thèse sur la cause : sous « toutes retenues » et « retenues pour les seuls inévitables », elle serait vraie par définition (T16 (a), (c)) ; ces valeurs ne sont pas examinées plus avant.

## Vérification mécanique

Le script `check_m2.py` du 2026-11-09, ses mutants, `check_cycles.py` et `check_etre.py` n'avaient pas été versés et sont perdus. Ceux de [verifications](../../annexes/verifications.md), section M2, sont récrits sous les mêmes noms par le vérificateur et exécutés le 2026-12-23 avec `python3 -I` sur le socle amendé par Acyc (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md)) : leurs effectifs ne se comparent pas à ceux que les notes rapportaient. Les scripts propres du vérificateur, du nécessitariste et du sceptique n'ont pas été récrits. Aucun contre-exemple à un résultat de M2. `check_m2.py` porte :

- sur 3 181 932 modèles du socle amendé, toutes les tailles de (1, 1) à (3, 3), (4, 1) et (4, 2), en une minute environ ;
- pour les constructions, sur 5 993 modèles de départ, tailles (1, 1) à (3, 2), (1, 3) et (2, 3) : α, β, ρ, γ, δ, ε, η (Pn dans ρ et δ compris) ;
- pour T24, sur les `Ω` satisfiables de trois noms, négations et identités comprises : 24 960 avec un couple `Cause(a, b)`, `¬E(a′)` et 76 800 sans ;
- sur T25 (a), (b), (c) et (e), L9, T26 (a) à (d), T27 (a) et (b), T28 (a) à (c), T29 (a) à (c), les parties (a) et (b) de T30 et deux bases de T30, T24 (a) et (c), les contre-modèles et les modèles écrits.

Code de sortie 0, 64 contrôles ; 73 mutants, tous en 1, le contrôle visé échouant seul, `--all-mutants` en 0. Chaque contrôle conditionnel échoue sur un effectif nul. Sur un socle altéré (`--socle`, jusqu'à trois objets et deux situations), le script sort en 1 sans Acyc, sans FE ou sans l'irréflexivité ; sans Acyc, T26 (b), (c), (d) et T29 (b) échouent.

Le contrôle de T24 (a) est vrai par construction, `Ω` étant tiré du modèle qu'il porte : T24 (a) est établi par RC.

Après le changement de statut d'Acyc ([verifications](../../annexes/verifications.md), section [« Après le changement de statut d'Acyc (2026-12-23) »](../../annexes/verifications.md#après-le-changement-de-statut-dacyc-2026-12-23)), les sorties ci-dessus se lisent « si Acyc est admis au socle ». Sans Acyc et antécédents inchangés, `check_m2.py --socle noacyc` sort en 1, quatre contrôles en échec sur 40 (T26 (b), (c), (d) et T29 (b)) ; dans les quatre, l'énoncé des notes porte la condition, (b_L4) ou (b), que le script omettait. `check_m2_hyp.py` la remet : 1 976 269 modèles, code de sortie 0, 73 contrôles, 89 mutants, tous en 1. `check_canonical.py` contrôle T18 et le lemme du modèle canonique dans les deux états : code de sortie 0, 9 contrôles, 17 mutants, tous en 1.

Non contrôlé mécaniquement, selon l'annexe : les régressions infinies, un modèle fini n'exhibant la négation de (b) ou de (b_L4) que par un cycle (T18 (b), φ′ de T23 et T22 (d)(ii) restent contrôlés par les seules troncatures) ; les propriétés des témoins infinis (Pr avec Pc, U0, la négation de (b), celle de (b_L4), (c′_fin) avec ¬Sv sans inévitable, T28), dont les troncatures ne contrôlent que le socle, `Ω`, et que la propriété ne manque qu'au dernier terme ; le contre-modèle infini de (c′_fin), qui n'est pas contrôlé du tout ; T22 (d)(ii), étape 1 (U0 entraîne `¬G`) ; la généralité en `Ω` (L8 ; pour `check_canonical.py`, plus de trois noms, plus d'une propriété, propriété et trois noms à la fois, le lemme de réduction et la clause (2 bis) d'AO) ; la taille (4, 2) sans Acyc ; dans T18 (d), les situations autres que la désignée ; les démonstrations par correction étendue (T22 (c), T23, T30 (a), (c1), (c2) sous Loi_n) ; les universels de T22 (d)(i) ; les phrases des notes sur ce qu'Acyc ferait s'il était admis. Le lemme de T27 est dans l'encodage de (b_s) et se contrôle à part (`check_etre.py`, B10). Un contrôle borné n'est pas une preuve : il cherche un contre-exemple et n'en trouve aucun.
