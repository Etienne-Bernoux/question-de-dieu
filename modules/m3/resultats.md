---
title: "Question de Dieu : M3, résultats démontrés"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, demonstration]
status: draft
updated: 2026-12-23
---

# Résultats démontrés

Texte du formalisateur, après les corrections D-1 à D-33 du [débat](debat.md) et celles du [recontrôle du vérificateur](tour2/verificateur-recontrole.md) (2026-12-23). Chaque résultat repose sur les définitions D21 à D27 ([définitions](definitions.md)), proposées, retenues à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md)), non admises : son statut s'entend « si elles sont admises ». L10 et T31 à T45 sont établis sous D21 (a) et D8 (a). Ils portent sur des modèles datés ; aucun n'énonce rien du passé de la situation réelle. Un tel énoncé porterait « SOUS HYPOTHÈSES ligne 13 et HTr » ([prémisses](premisses.md), « Forme conditionnelle »).

Niveaux : « dérivation », « RC », « modèle », comme en M0. Sans autre mention, le statut est DÉMONTRÉ, sans observation (D15). « DÉMONTRÉ SOUS HYPOTHÈSES … » nomme toutes les hypothèses qu'une preuve emploie ; « établi avec observation » signale E1. « Fin L4 » désigne Pn_i, Pc partout et (b_L4), à partir d'un inévitable (L4) ; « fin L7 », Pn_i et Pc partout, à partir d'un inévitable sans cause dans `r` (L7, étape 5). « Sert » a le sens (r) ([hypothèses](hypotheses.md)). Les choix successifs sont la ligne 12 des prémisses.

Conventions. Valeur fixée en M1, « aucune retenue » : une chose qui existe dans `s` y a une raison d'exister si et seulement si elle y a une cause (T16). `r` est la situation réelle. `Ω` désigne, comme en M1, un ensemble d'énoncés atomiques ou de négations d'énoncés atomiques, sans universel. Sauf mention, chaque modèle écrit est un modèle daté du socle : FE (tout effet est dans le domaine), l'irréflexivité de la cause et la rigidité des noms y valent dans chaque situation, et la relation de cause y est vide là où rien n'en est dit ; Acyc y vaut aussi, sauf mention. Deux modèles reviennent :

- **modèle 1** (de T6) : une situation désignée `s1`, de domaine {`a`}, sans cause. `a` est nécessaire, `G` est vrai ;
- **modèle 2** (de T6) : `s1` désignée, de domaine {`a`}, `s2` vide, sans cause. `a` est contingent, `□¬G` est vrai.

Trois temps pour la situation `s1` de l'un ou de l'autre, la durée étant la différence des nombres :

- **τ1** : un seul instant, `0` ; `a` y est présent ;
- **τ2** : les entiers négatifs et `0`, dans leur ordre ; `a` est présent à tous ;
- **τ3** : deux instants, `0` et `1` ; `a` est présent à `1` seul.

## L10. Dater un modèle ne change aucun énoncé sans terme de temps

Énoncé. (a) Tout modèle du socle devient un modèle daté du socle quand on donne à chacune de ses situations un ensemble quelconque d'instants totalement ordonné, vide ou non, et une présence quelconque de ses objets existants à ces instants ; tout énoncé sans terme défini par D21 à D27 y garde sa valeur. (b) Si un énoncé sans terme de temps se démontre du socle, de D21 à D27 et de prémisses sans terme de temps, il est vrai dans tout modèle du socle où ces prémisses le sont.

Preuve. (a) RC. Les conditions du modèle daté ne portent que sur les instants, leur ordre et la présence ; elles ne lient ni la cause, ni les domaines, ni les noms, au-delà de « présent, donc existant », respecté par hypothèse. La valeur d'un énoncé sans terme de temps se calcule sur les domaines, les extensions et les noms (§1), qui ne changent pas. (b) RC. Soit un modèle du socle où les prémisses sont vraies ; le dater (a) ; l'énoncé démontré y est vrai (correction étendue, §1, lue sur les modèles datés : les définitions y valent), donc l'était avant (a).

Repose sur §1 (modèle du socle, correction étendue), D21 à D27, S, RC. Niveau : RC.

Statut : DÉMONTRÉ. Conséquence. Les définitions du temps n'ouvrent à elles seules aucune route vers `G`, `¬G`, `◇G` ou `◇¬G`. La prémisse de possibilité, que M2 transmet, reste où M2 l'a laissée : toute route nouvelle passe par une hypothèse sur le temps et la cause. **Coûte à** personne.

## Énoncés internes à une situation

Un énoncé est **interne à** `s` s'il a la même valeur dans deux modèles datés quelconques qui ont la même partie `s` : domaine, extensions, instants, ordre, présence, durée, désignations des noms.

- Internes, lus dans `s` : Com, Deb, Préc, Préc_f, Préc_ε (`ε` choisi par situation), Pc, Pc_m, (b), (b_fin), (b_ens), U0, MC, PI, HT0, HTr, Suiv, Rep, Us, Iso, Fin, Acyc.
- Non internes en général : Pr_c, Pr_i, Deb_c, Cnt, Ct, Nht, Réal, Réal_B, Épu, Us_c, H2_d, H2_s, Perm, et tout énoncé qui contient `□`, `◇`, « contingent », « inévitable », « nécessaire » ou « être ».

## T31. Ni un commencement ni un passé sans fin ne tranche G

Énoncé.

- (a) Chacune des thèses MC_t, MC_d, MC_v, MC_p, MC_c1, MC_c2, PI_s, PI_d, et PI_n pour le dernier instant, est vraie dans un modèle daté du socle où `∃x (x = x)` et `G` sont vrais, et dans un autre où `∃x (x = x)` et `□¬G` le sont ; de même pour sa négation.
- (b) Soit un modèle daté du socle où `Ω`, un ensemble d'énoncés datés et `∃x (x = x)` sont vrais dans la situation désignée `s`. Il en existe un où ils sont vrais, où les thèses de (a) ont dans `s` les mêmes valeurs, et où `G` est vrai ; et un autre, de même, où `□¬G` est vrai.
- (c) Soit 𝒱 un ensemble d'énoncés internes à `s`. Si 𝒱 et `∃x (x = x)` sont vrais dans `s` dans un modèle daté du socle, ils le sont dans un modèle daté du socle où aucun être n'est inévitable et où `□¬G` est vrai. Donc 𝒱 ne donne ni `G` ni l'existence d'un inévitable. Il existe en revanche de tels 𝒱 qui donnent `¬G` (T37 (a)).

Preuve. (a) Modèle. Les modèles 1 et 2 ont la même situation désignée ; les temps τ1, τ2, τ3 conviennent à l'un et à l'autre (L10). Valeurs :

| Temps | MC_t | MC_d | MC_v | MC_p | MC_c1 | MC_c2 | PI_n(dernier) | PI_s | PI_d |
|---|---|---|---|---|---|---|---|---|---|
| τ1 | vrai | vrai | faux | vrai | vrai | faux | faux | faux | faux |
| τ2 | faux | faux | faux | faux | faux | faux | vrai | vrai | vrai |
| τ3 | vrai | vrai | vrai | vrai | vrai | vrai | faux | faux | faux |

Chaque colonne contient un « vrai » et un « faux ». (b) Modèle. Vers `G` : ajouter, comme en T22 (construction α), un objet nouveau `g` au domaine de chaque situation, cause de rien, effet de rien, sans nom, hors du temps de chacune ; ou, au choix, présent dans `s` aux mêmes instants qu'une chose donnée qui est dans le temps de `s`, si `s` en a une. FE, l'irréflexivité et la rigidité valent comme avant ; `Ω` reste vrai (L8) ; les instants, leur ordre, la présence et la durée ne changent pas, les thèses de (a) et les énoncés datés gardent leur valeur : hors du temps, `g` n'y compte pas ; présent avec une chose donnée, il a les mêmes instants qu'elle. `g` est nécessaire (D2) : `G`. Vers `□¬G` : ajouter une situation vide, sans instant (construction β) ; `s` ne change pas ; `□¬G` (T10). (c) Modèle : la construction β laisse `s` entière, donc 𝒱 vrai ; aucun objet n'est dans le domaine vide, aucun n'est inévitable (D20), et `□¬G` (T10). Correction étendue (§1) pour « ne donne ni ».

Repose sur L8, L10, T6, T10, T22, §1, D1, D2, D20, D21 à D27, S, RC. Niveau : modèle.

Conséquences. Aucun énoncé interne à `r` ne donne `G` ; certains, comme U0, donnent `¬G`. Le socle, `Ω` et « le monde a commencé », en quelque sens que ce soit, ne donnent pas `G` ; ni « le passé est sans fin », `¬G`. L'écart de (c) est celui de T22 (d) : `G` porte sur toutes les situations possibles, et aucun énoncé sur la seule situation réelle n'y suffit ; `¬G` peut suivre d'un énoncé sur elle seule, parce qu'un être nécessaire y existerait sans cause. Cet écart n'est pas un argument pour `¬G` : les énoncés qui y mènent sont des hypothèses dont leurs tenants ont la charge. **Coûte à** qui tire `G` d'un commencement sans prémisse sur les autres situations ; **et à** qui tire `¬G` d'un passé sans fin.

## T32. Commencer, durer toujours et être contingent sont indépendants

Énoncé. Aucune des inférences suivantes n'est valide : (a) « `x` a commencé, donc `x` est contingent », sous D25 (1) comme (2) ; (b) « `x` est contingent, donc `x` a commencé », sous (1) comme (2) ; (c) « `x` est présent à tout instant, donc `x` est inévitable » ; (d) « `x` est inévitable, donc `x` est présent à tout instant » ; (e) « `x` est nécessaire, donc `x` est hors du temps de `s` » ; (f) « `x` est hors du temps de `s`, donc `x` est inévitable » ; (g) « `x` est hors du temps de `s`, donc `x` n'y a pas de cause » ; (h) « `x` est contingent, donc `x` est dans le temps de `s` » ; (i) « `x` est hors du temps d'une situation, donc de toute situation où il existe ».

Preuve. Modèle. (a) Modèle 1 avec τ3 : `a` a commencé au sens (1) et au sens (2), et il est nécessaire. (b), (c) Modèle 2 avec τ2 : `a` est contingent, présent à tout instant, sans commencement sous (1) ni (2). (d) Modèle 1 avec τ3 : `a` est absent à l'instant `0`. (e) Modèle 1 avec τ1. (f), (h) Modèle 2, `s1` ayant pour seul instant `0`, où rien n'est présent : `a` est contingent et hors du temps. (g) `s1` de domaine {`w`, `c`}, `w` cause de l'existence de `c`, tous deux hors du temps. (i) Deux situations de domaine {`a`}, un seul instant `0` chacune : `a` y est hors du temps dans l'une, présent à `0` dans l'autre.

Repose sur L10, T6, D2, D3, D20, D22, D25. Niveau : modèle.

Conséquence. « Peut ne pas exister » (D3) porte sur les situations possibles, « n'a pas toujours existé » sur les instants d'une seule. Passer de l'un à l'autre demande une hypothèse : Cnt pour (a), Deb_c pour (b), Ct pour (h). (f) à (i) arrêtent des inférences vers `G`, comme (e) en arrête une vers `¬G`. **Coûte à** qui tire d'un commencement qu'une chose aurait pu ne pas être, pour en demander la cause ; **et à** qui tient que rien de ce qui est dans le temps ne peut être nécessaire. Cela n'affirme pas qu'un être nécessaire ait commencé : aucun énoncé du cadre ne l'exclut, c'est tout.

## T33. Les sens de « passé sans fin » et de « commencé »

Énoncé. Pour un temps non vide de `s` :

- (a) PI_d, vraie d'un instant, l'est de tous ; PI_d entraîne PI_s ; PI_s entraîne PI_n(t) pour tout `t`. PI_s n'entraîne pas PI_d ; PI_n(t) vraie d'un `t` n'entraîne pas PI_s ; vraie de tout `t`, elle lui équivaut.
- (b) MC_t entraîne MC_d, non l'inverse. MC_t entraîne « MC_v ou MC_p ».
- (c) MC_c, sous (1) et (2) à la fois, est compatible avec PI_d et la négation de MC_t, de MC_v et de MC_p ; MC_v et MC_p sont chacune compatibles avec PI_d ; MC_t, avec la négation de MC_p ; MC_p, avec celle de MC_c1 et de MC_c2.
- (d) D25 (1) et D25 (2) sont indépendantes ; dans un temps où tout ensemble non vide d'instants a un premier terme, toute chose qui est dans le temps a commencé au sens (1).

Preuve. (a) RC. Soient `t < t′`. Pour `u < t`, `d(u, t′) = d(u, t) + d(t, t′)` : non bornées pour `t`, les durées le sont pour `t′`. Si elles sont non bornées pour `t′`, il y a des `u` tels que `d(u, t′)` dépasse `d(t, t′)` de toute quantité voulue ; un tel `u` est avant `t` (sinon `u = t` ou `t < u < t′`, et `d(u, t′) ≤ d(t, t′)`), et `d(u, t) = d(u, t′) - d(t, t′)`. PI_d entraîne PI_s : si le temps a un premier instant `t0`, `d(u, t) ≤ d(t0, t)` pour tout `u < t` (additivité, valeurs positives) ; les durées sont bornées ; contraposition. PI_s entraîne PI_n(t) : si les instants avant `t` sont en nombre fini, ou bien il n'y en a pas et `t` est le premier, ou bien l'un d'eux est le premier de tous (un ensemble fini, non vide et totalement ordonné a un premier terme). PI_n(t) vraie de tout `t` entraîne PI_s : un premier instant `t0` n'en aurait aucun avant lui, contre PI_n(t0). Le reste, modèle : instants `1/n`, `n ≥ 1`, durée la différence : aucun premier, durées bornées par 1 ; PI_s sans PI_d. Le même temps avec l'instant `0` : une infinité d'instants avant `1`, un premier instant ; PI_n(1) sans PI_s.

(b) RC. MC_t et MC_d sont les négations de PI_s et de PI_d : (a), contraposée ; l'inverse tombe par le temps des `1/n`. Soit `t0` le premier instant : si une chose y est présente, MC_p ; sinon, `t0` précède tout instant où une chose est présente, MC_v (à vide, si rien n'est dans le temps).

(c) Modèle. Temps des entiers négatifs et de `0`. *MC_c sans MC_t, MC_v ni MC_p* : `s1` désignée de domaine {`c0`, `c1`, …}, `cn` présent au seul instant `-n`, `s2` vide : chaque `cn` a un premier instant et des instants antérieurs ; à chaque instant quelque chose est présent. *MC_v et MC_p avec PI_d* : `a`, seul, présent au seul instant `0`. *MC_t sans MC_p* : instants `0` et `1/n`, `a` présent à chaque `1/n`, absent à `0`. *MC_p sans MC_c* : mêmes instants, `a` présent à `0` seul, `b` présent à chaque `1/n` : `a` n'a pas d'instant antérieur, `b` n'a pas de premier instant.

(d) τ1 : (1) sans (2). Instants `0` et `1/n`, `a` présent à chaque `1/n` : (2) sans (1). Le reste est D25 (1) appliquée à l'ensemble des instants où la chose est présente.

Repose sur D21 (a), D22, D24 (valeur finie, additivité), D25, D26, D27, L10, RC. Niveau : RC, modèle.

Conséquence. « Chaque chose a commencé, donc le monde a commencé » est un glissement de quantificateur. « Il y a eu une infinité d'instants » n'est pas « il n'y a pas eu de premier instant », qui n'est pas « le passé a duré plus que toute durée ». **Coûte à** qui passe de l'un à l'autre, dans l'un ou l'autre camp.

## T34. Un passé sans fin est concevable, un commencement aussi ; deux arguments dont une prémisse n'est pas établie

Énoncé.

- (a) PI_n, PI_s et PI_d jointes, et MC_t, MC_d et MC_p jointes, sont chacune concevables, au sens de D17 lu sur les modèles datés du socle : ni un passé sans fin ni un commencement ne contredit le socle et D21 à D27.
- (b) *Traversée.* Trav : « tout ensemble d'instants qui a un dernier terme a un premier terme ». Trav entraîne MC_t ; appliquée au seul ensemble formé d'un instant `t` et de son passé, elle équivaut à MC_t.
- (c) *Étapes.* Étp : « entre deux instants, il n'y a qu'un nombre fini d'instants, et tout ensemble d'instants qui a un dernier terme est fini ». Étp entraîne Trav, non l'inverse ; MC_t n'entraîne pas Étp.
- (d) *Miroir.* Préd : « tout instant est précédé d'un instant ». Pour un temps non vide, Préd est PI_s.

Preuve. (a) Modèle 2 avec τ2 ; modèle 2 avec τ1 (table de T31). (b) RC. Soit `t` un instant, et `U` l'ensemble formé de `t` et des instants avant lui ; son dernier terme est `t`. S'il a un premier terme `u0`, tout instant est avant `t`, égal à `t` ou après, donc `u0` est le premier instant du temps : MC_t. Réciproquement, le premier instant du temps est avant `t` ou égal à `t`, donc le premier de `U`. Trav entière est plus forte que MC_t : dans le temps des `1/n` et de `0`, MC_t est vraie, et l'ensemble des `1/n` a un dernier terme sans premier. (c) RC : un ensemble fini, non vide et totalement ordonné a un premier terme. Modèle, Trav sans Étp : instants `1 - 1/n`, `n ≥ 1`, et `1` ; tout ensemble non vide y a un premier terme, et une infinité d'instants sont entre `0` et `1`. MC_t sans Étp : instants `0` et `1/n`. (d) D26.

Repose sur D17, D21 (a), D26, D27, L10, T6, T31, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ. Camp : aucun ; l'argument et son miroir ont deux formes chacun, et le même défaut.

**L'argument de la traversée.** (1) Si le passé est sans fin, arriver à maintenant demande d'avoir parcouru le passé entier. (2) Un parcours sans fin ne s'achève pas. (3) Maintenant est arrivé. Donc le passé a un début. « S'achever », c'est avoir un dernier terme. « Parcourir » a deux lectures.

- *Un parcours a une première étape.* Alors (2) se défend, un parcours qui part d'un instant et n'a pas de fin n'ayant pas de dernier terme ; mais (1) n'est pas établie. Elle est fausse dans τ2 : chaque instant passé y est à une durée finie de `0`, chaque parcours d'un instant passé à `0` s'achève, et aucun parcours n'y part d'un instant qui précède tous les autres.
- *Un parcours est un ensemble d'instants.* Alors (1) est vraie, et (2) dit qu'un ensemble d'instants sans premier terme n'a pas de dernier terme : c'est Trav. Elle n'est pas établie ; elle est fausse dans τ2.

De « chaque instant du passé est à une distance finie » on ne tire ni « il y a une plus grande distance », ni sa négation. Lue par étapes, la prémisse est Étp, plus forte que Trav ; elle coûte plus : elle exclut aussi une infinité d'instants entre deux instants.

**L'argument miroir.** Première forme : (1′) avant tout instant, on peut demander ce qu'il y avait ; (2′) à cette question, un instant répond ; donc aucun instant n'est le premier. (2′) est Préd ; elle n'est pas établie, et elle est fausse dans τ1. Qu'on puisse poser la question n'établit pas qu'un instant y réponde. Seconde forme, tirée de D25 (2) : (1″) tout ce qui commence est précédé d'un instant ; (2″) si le temps a un premier instant, il a commencé ; donc un instant précède le premier, ce qui se contredit. (1″) est D25 (2), définie pour une chose présente à des instants ; (2″) l'applique au temps lui-même, qui n'est présent à aucun : « commencer » change de sens d'une prémisse à l'autre. Dans τ1, « rien n'était présent avant `0` » veut dire « aucun instant ne précède `0` », non « il y a eu un instant où rien n'était présent » (MC_v, fausse dans τ1).

Réponse à la seconde question du module. « Un passé infini est-il cohérent ? » : oui, si « cohérent » veut dire « sans contradiction avec le socle et les définitions du temps ». Cela n'établit pas qu'il soit possible (T6 : tout concevable n'est pas possible), ni qu'il ait eu lieu. Un commencement a exactement le même statut. **Coûte à** qui tient l'une des deux thèses pour contradictoire ; charge égale des deux côtés.

## L13. Modèle canonique daté, au fini

**Si M3-1 bis passe à (i), alors** : un ensemble fini Θ d'énoncés atomiques, datés ou non, et de négations de tels énoncés, a un modèle daté du socle, sauf dans les cas suivants.

- (1) à (4) Les quatre cas du lemme de M1 ([cadre](../../socle/cadre/4-termes-premiers.md)), les classes étant celles que font les identités affirmées.
- (5) Avec Acyc seulement : un cycle de cause.
- (6) `¬E` d'un nom d'une classe qui figure dans un énoncé daté positif.
- (7) Des contraintes d'ordre ou de durée sans solution : un cycle qui contient un « avant », ou dont la somme des durées se contredit.
- (8) `¬Avec(a, b)` ou `¬Dur_q(a, b)`, alors que les autres énoncés imposent un instant commun, ou l'écart `q` ; dont `¬Avec(a, a)` si `a` figure dans un énoncé daté positif.

Preuve. RC, modèle. Sans énoncé daté, c'est le lemme de M1 ; sa construction donne les domaines, les extensions et la cause. Dire **datée** une classe qui figure dans un énoncé daté positif de Θ ; les autres sont mises hors du temps, et les énoncés datés négatifs où elles figurent sont vrais (D23, D24). Hors des cas (1) à (6), chaque classe datée peut exister dans la situation désignée.

*Contraintes.* Donner à chaque classe datée une variable réelle ; à chaque `Avec(a, b)`, une variable commune à `a` et à `b` ; à chaque `Dur_q(a, b)`, une variable de `a` et une de `b`, la seconde dépassant la première de `q` ; à chaque `¬Avant(a, b)` entre classes datées, une variable `t` de `a` et une variable `u` de `b`, `t ≥ u`. Pour chaque `Avant(a, b)`, toutes les variables de `a` sont strictement inférieures à toutes celles de `b`. Ces contraintes, en nombre fini, sont linéaires ; l'ensemble `K` de leurs solutions est convexe.

*Si `K` est vide*, Θ n'a pas de modèle, cas (7) : dans un modèle, les instants témoins, repérés par leur durée signée à l'un d'eux, ou, si Θ ne contient aucun `Dur_q`, par leur rang, seraient une solution.

*Sinon*, chaque `¬Avec(a, b)` entre classes datées exclut les hyperplans où une variable de `a` égale une variable de `b`, ou l'espace entier, si les deux variables sont la même ; `Θ` est alors dans le cas (8) ; chaque `¬Dur_q(a, b)`, ceux où une variable de `b` dépasse de `q` une variable de `a`. Ces hyperplans sont en nombre fini. Un convexe non vide que recouvre un nombre fini d'hyperplans est contenu dans l'un d'eux. Si `K` est ainsi recouvert, un seul de ces énoncés est contredit par toutes les solutions : cas (8), et Θ n'a pas de modèle, ses instants témoins étant une solution. Sinon, prendre une solution hors de tous ces hyperplans : les instants sont ses valeurs, dans l'ordre des nombres, la durée est leur différence, chaque classe datée est présente aux seules valeurs de ses variables. Chaque énoncé de Θ y est vrai.

Pour un ensemble infini, le passage des parties finies au tout est faux : second exemple de T35.

Repose sur le lemme du modèle canonique (M1), D22, D23, D24, L10, §1, S, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ ; avec le cinquième cas, DÉMONTRÉ SOUS HYPOTHÈSE Acyc. Dépend de M3-1 bis (i), qui n'est pas retenue. Camp : aucun.

## T35. Aucun ensemble fini d'observations datées ne tranche le commencement

**Si M3-1 bis passe à (i), alors** ce résultat vaut comme énoncé sur les observations. Sous l'option (ii), retenue à titre provisoire, aucun énoncé daté n'est une observation, et il ne dit rien de l'expérience.

Énoncé. Soit un ensemble **fini** Θ d'observations datées qui a un modèle daté du socle : `Θ`, `Ω` et `∃x (x = x)` y sont vrais dans `s`, qui a un temps non vide muni d'une durée, et où une chose au moins est dans le temps. Pour chacune des thèses MC_t, MC_d, MC_v, MC_p, MC_c1, MC_c2, PI_s et PI_d, il existe un modèle daté du socle où Θ, `Ω` et `∃x (x = x)` sont vrais dans `s` et la thèse vraie, et un autre où elle est fausse. « Fini » est nécessaire.

Preuve. Modèle ; raccourcir, puis allonger.

*Raccourcir.* Choisir un ensemble fini `F` d'instants de `s` où une chose est présente : pour chaque chose nommée dans Θ et dans le temps, un instant où elle l'est ; pour chaque énoncé vrai de la forme `Avec`, `Dur_q` ou `¬Avant` entre choses du temps, les instants qui en témoignent (un, ou deux) ; si rien n'est encore choisi, un instant où une chose est présente. Restreindre à `F` les instants, l'ordre, la présence et la durée. Les énoncés `Avec`, `Dur_q` et `¬Avant` gardent leurs témoins ; `Avant`, `¬Avec` et `¬Dur_q` disent quelque chose de toutes les présences, et le gardent quand on en retire ; une chose nommée hors du temps le reste, une chose nommée dans le temps y reste. `Ω` ne change pas (L10). Le temps est fini, et quelque chose est présent à chaque instant : MC_t, MC_d, MC_p, MC_c1 vraies ; MC_v, PI_s, PI_d fausses ; MC_c2 fausse (ce qui est présent au premier instant n'a pas d'instant antérieur). Ajouter avant `F` un instant où rien n'est présent, à la durée 1 du premier : MC_v et MC_c2 vraies.

*Allonger.* Si PI_d n'est pas déjà vraie dans `s`, soit `t*` un instant et `B` un majorant des `d(u, t*)`, `u < t*`. Ajouter avant tous les autres des instants `u(n)`, `n ≥ 1`, `u(n+1)` avant `u(n)`, avec `d(u(n), u(m)) = n - m` pour `m < n`, et `d(u(n), t) = n + B + e(t)`, où `e(t)` vaut `d(t*, t)` après `t*`, `0` en `t*`, `-d(t, t*)` avant. Ces durées sont positives (`B ≥ d(t, t*)`, `n ≥ 1`) et additives. Rien de ce qui est nommé n'y est présent : Θ ne change pas. PI_d et PI_s vraies, MC_t et MC_d fausses. Ajouter au seul domaine de `s` un objet nouveau sans nom, cause et effet de rien, présent à tout instant : `Ω` reste vrai (L8), FE, l'irréflexivité et la rigidité valent ; MC_p, MC_v, MC_c1 et MC_c2 sont fausses. (Si PI_d est déjà vraie, ajouter ce seul objet.)

*« Fini » est nécessaire.* L'ensemble infini formé de `Avant(b, c)` et des `Dur_n(a(n), b)`, `n ≥ 1`, donne PI_d : soit `t` un instant de `c` ; pour chaque `n`, un instant de `a(n)` précède de `n` un instant de `b`, qui précède `t` ; la durée jusqu'à `t` dépasse `n`. Il est vrai dans un modèle : entiers jusqu'à `1`, `a(n)` à `-n`, `b` à `0`, `c` à `1`. (Sans `Avant(b, c)`, les présences de `b` pourraient s'étendre sans borne vers l'avenir.) Second exemple, qui ne porte pas sur T35, l'ensemble n'ayant aucun modèle ; il montre que « fini » est nécessaire à L13 : `Dur_1(c(n), c(n+1))`, `Avant(c(n), b)` et `¬Dur_q(c(n), c(n))`, pour tout `n ≥ 1` et tout `q > 0`. Chaque `c(n)` est présent à un seul instant, `c(n)` est à la durée `n - 1` après `c1`, et `b` est après `c1` d'une durée plus grande que tout nombre, contre la valeur finie (D24) : le tout n'a pas de modèle. Chaque partie finie en a un : `c(n)` à `n` jusqu'au plus grand indice `N` qui y figure, `b` à `N + 1`.

Repose sur L8, L10, D22 à D27, §1, RC. Niveau : modèle. Statut : DÉMONTRÉ, conditionnel à M3-1 bis (i) dans sa lecture sur les observations. Camp : aucun.

Conséquences, sous la même condition. Aucun ensemble fini d'observations datées n'établit qu'une chose nommée a commencé au sens (1) (allonger, en la rendant présente aux instants ajoutés) ; `Avant(a, b)`, admise, établit que `b` a commencé au sens (2). Avec Cnt_2, `b` est alors contingent et Nec est fausse : DÉMONTRÉ SOUS HYPOTHÈSE Cnt_2, établi avec observation. À part, pour l'égalité de traitement : au sens (1), MC_p, Préc_f, Cnt_1 et H2 donnent `□¬G` (T40 (c)) ; au sens (2), non (modèle 1 avec τ1). Une observation datée peut établir, sous réserve (AO), que le passé a duré au moins `q` ; aucune n'établit qu'il n'a pas duré davantage. « Le monde a tel âge » demande, en plus des observations, un universel (O) qui prolonge ce qui est observé à ce qui ne l'est pas : c'est une hypothèse (contrainte 8), et sa source est à donner (contrainte 1) ; le dépôt n'en contient aucune, et M3 n'en emploie aucune. **Coûte à** qui tient le commencement, ou le passé sans fin, pour un fait d'observation.

## L11. La finitude donne (b), sous Acyc, et ne borne pas le passé

Fin : le domaine d'une situation est fini ([hypothèses](hypotheses.md)). Énoncé.

- (a) Fin dans `s` et Acyc entraînent (b) dans `s`. Sans Acyc, non : aucune suite infinie n'est requise, un cycle suffit.
- (b) Sous D21 (a), Fin dans toute situation est compatible avec PI_d.
- (c) Sous D21 (b), où les instants de `s` existent dans `s`, Fin dans `s` exclut PI_n(t) pour tout `t`, donc PI_s et PI_d.

Preuve. (a) RC. Une suite infinie `x0, x1, …` où chaque terme dépend du suivant dans `s` : chaque `x(n+1)` est cause de l'existence de `xn` (T12 (e)), donc chaque `xn` existe dans `s` (FE). Le domaine étant fini, un même objet revient, `xi = xj`, `i < j` ; si `j = i + 1`, une chose est cause d'elle-même, contre D4 ; sinon, un cycle, contre Acyc. La preuve n'emploie pas les choix successifs. Aucune suite n'est infinie ; une suite qu'on ne peut plus prolonger a donc un dernier terme, qui ne dépend de rien dans `s`. Sans Acyc, modèle : `s1` de domaine {`a`, `b`}, chacun cause de l'existence de l'autre. (b) Modèle 2 avec τ2. (c) RC : les instants avant `t` sont en nombre fini ; T33 (a), contraposée.

Repose sur Fin, Acyc (prémisse de (a)), FE, D4, D19, T12 (e), D21, D26, T33, RC. Niveau : RC, modèle. Statut : (a) DÉMONTRÉ SOUS HYPOTHÈSES Fin, Acyc ; (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSE Fin, sous D21 (b).

Conséquence. « Rien n'est infini » ne décide du passé que si les instants comptent parmi ce qui existe : le choix entre D21 (a) et (b) déplace ici un résultat. M2 l'avait noté pour les causes ([m2-bilan](../m2/bilan.md), décision 8). Par (a), Fin et Acyc servent `G`, avec Pr_c, Pc partout et Pn_i, sur E1 (L7) ; miroir : aucune route trouvée où Fin ou Acyc serve `¬G`. Sous U0 et Acyc, Fin est fausse dans toute situation non vide. **Coûte à** qui tient U0 : Acyc lui impose une infinité de choses.

## L12. « La durée du passé est bornée, ou un temps vide précède toute chose »

Énoncé, pour un temps non vide de `s` et une durée donnée. (i) MC_t entraîne MC_d. (ii) MC_p entraîne « MC_d ou MC_v ». (iii) « MC_d ou MC_v » équivaut à : les instants occupés avant un instant occupé quelconque sont à une durée bornée de lui.

Preuve. RC. (i) T33 (a), contraposée. (ii) Soit `t0` l'instant de MC_p. Si MC_d est fausse, le temps n'a pas de premier instant (i), donc un instant `u` précède `t0` ; rien n'est présent à `u` ni avant, donc `u` précède tout instant occupé : MC_v. (iii) Sous MC_d, toutes les durées avant un instant sont bornées ; sous MC_v, soit `v` un instant qui précède tout instant occupé : si `w` et `t` sont occupés, `w < t`, alors `d(w, t) < d(v, t)`. Réciproquement, soit `t` occupé et `B` une borne des `d(w, t)`, `w` occupé avant `t`. Si MC_d est fausse, un instant `u` est à plus de `B` avant `t` ; aucun instant occupé n'est `u` ni avant `u`, donc `u` précède tout instant occupé : MC_v. Si rien n'est occupé, MC_v est vraie à vide.

Repose sur D22, D24, D26, D27, T33 (a), RC. Niveau : RC. Statut : DÉMONTRÉ. Camp : aucun.

## T36. Régression des causes et passé

Énoncé.

- (a) (b) et le commencement sont indépendants : MC_t, MC_d, MC_p et MC_c1 sont compatibles avec la négation de (b) ; (b) l'est avec PI_d.
- (b) Même si chaque cause est présente avant son effet, un commencement n'exclut pas une régression infinie : Préc_f, MC_t, MC_d, Pr_c, Pc et E1 sont compatibles avec la négation de (b) et `□¬G`.
- (c) Préc_ε et « MC_d ou MC_v » dans `s` entraînent (b) dans `s`.
- (d) E1, et dans `r` Pr_c, Préc_ε et « MC_d ou MC_v », entraînent qu'un inévitable existe dans `r` sans y avoir de cause ; avec, de plus, la fin L7, `G`.
- (e) E1, et dans `r` U0 et Préc_ε, entraînent dans `r` PI_d et la négation de MC_v, donc celles de MC_t et de MC_p, et `□¬G`.

Préc, Préc_f, Préc_ε : [hypothèses](hypotheses.md). `ε` est commun aux causes d'une même situation.

Preuve. (a) Modèle. `s1` désignée de domaine {`c1`, `c2`, …}, `c(n+1)` cause de l'existence de `cn` ; `s2` vide. FE vaut, l'irréflexivité aussi, Acyc aussi (les indices croissent) ; (b) est fausse. Un seul instant, où tous sont présents : MC_t, MC_d, MC_p, MC_c1. Second cas : modèle 2 avec τ2, sans cause.

(b) Modèle. Même modèle ; instants `0` et `1/n`, durée la différence ; `cn` présent au seul instant `1/n`. `1/(n+1)` est avant `1/n` : Préc_f. Le premier instant est `0`, les durées sont bornées : MC_t, MC_d. Chaque `cn` a une cause, qui existe dans `s1` : Pr_c, Pc. `s2` est vide : `□¬G` (T10). Seul le délai minimal manque.

(c) RC. Soit une suite `x0, x1, …, xN`, chaque `x(n+1)` cause de l'existence de `xn` dans `s`, `N ≥ 1`. Fixer une fois un instant `u1` où `x1` est présent. Par récurrence sur `n` : `xn`, `1 ≤ n ≤ N`, est présent à un instant qui est `u1`, ou qui précède `u1` d'au moins `(n - 1)ε`. Vrai pour `n = 1`. Si `xn` est présent à un tel instant `u`, Préc_ε donne un instant de `x(n+1)` qui précède d'au moins `ε` tous ceux de `xn`, dont `u` ; l'additivité conclut. Or les instants occupés avant `u1` sont à une durée bornée de lui (L12) : il existe un nombre, dépendant de `u1`, que la longueur d'une suite qui commence par `x0, x1` ne dépasse pas. Aucune suite n'est donc infinie, ni ne suit un cycle, qui en donnerait une infinie ; toute suite qu'on ne peut plus prolonger s'arrête sur une chose qui ne dépend de rien dans `s` (T12 (e)).

(d) RC. Par E1, une chose `x0` existe dans `r`. Si elle n'y a pas de cause, soit `z = x0`. Sinon, soit `x1` une de ses causes ; les suites de causes qui commencent par `x0, x1` ont une longueur bornée (c) ; en prendre une de longueur maximale ; son dernier terme `z` n'a pas de cause dans `r`, sinon elle se prolongerait. `z` existe dans `r`, étant `x0` ou présent à un instant de `r` (Préc_ε, D22). Pr_c interdit que `z` soit contingent : il est inévitable. Pour `G`, L7, étape 5. Si `r` n'a pas de temps, Préc_ε y exclut toute cause, et `z = x0`.

(e) RC. Par E1, une chose `x0` existe dans `r` ; par U0, elle a une cause `x1`, qui y existe. Fixer `x1` et un instant `u1` de `x1`. Pour chaque `n`, U0, appliquée un nombre fini de fois, donne une suite de causes de longueur `n` qui commence par `x0, x1`. Par le calcul de (c), des instants occupés précèdent `u1` d'une durée aussi grande qu'on veut : « MC_d ou MC_v » est fausse (L12), d'où PI_d, la négation de MC_v, et celles de MC_t et de MC_p. U0 donne `□¬G` (T22 (d)). Les prémisses sont compatibles : `s1` de domaine {`c0`, `c1`, …}, `cn` présent à l'instant `-n`, `c(n+1)` cause de l'existence de `cn`, `s2` vide, `ε = 1`.

Repose sur L7, L12, T10, T12 (e), T22 (d), FE, D4, D19, D22, D24, D26, D27, L10, RC, et sur les hypothèses de chaque ligne. Aucune ligne n'emploie les choix successifs. Niveau : RC, modèle. Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES Préc_ε, « MC_d ou MC_v » ; (d) DÉMONTRÉ SOUS HYPOTHÈSES Pr_c, Préc_ε, « MC_d ou MC_v » (et Pn_i, Pc partout pour `G`), établi avec observation ; (e) DÉMONTRÉ SOUS HYPOTHÈSES U0, Préc_ε, établi avec observation. Camp : (d) sert `G` ; (e) est une charge de qui tient U0.

Conséquences. Une régression infinie de causes n'est pas un passé infini : elle peut tenir en un instant ou en une durée bornée. Le passage demande un délai minimal, commun aux causes de la situation. Avec lui, un commencement donne ce que (b) donne : dans `r`, une chose existe sans cause ; il ne dit pas de quelle classe elle est. Pr_c en fait un inévitable, Pr_i un contingent (T26 (c)). L7 atteint un inévitable par (b) et les choix successifs ; (d), sans ce principe. Contraposée de (d) : `¬G`, E1, Pr_c et Préc_ε dans `r`, et la fin L7, entraînent PI_d et la négation de MC_v (DÉMONTRÉ SOUS HYPOTHÈSES celles-ci, établi avec observation). **Coûte à** qui tient U0 et Préc_ε : un passé de durée non bornée lui est imposé ; **à** qui tient `¬G`, Pr_c, Préc_ε et la fin L7 : le même ; **à** qui tient `G` par (d) : Préc_ε exclut une cause hors du temps, ou présente aux seuls instants où l'effet l'est, donc qu'un être nécessaire soit cause sans être dans le temps.

## T40. Une première présence, sans délai

Énoncé, dans `r`.

- (a) MC_p et Préc_f entraînent qu'une chose existe sans cause et a commencé au sens (1).
- (b) Avec, de plus, Pr_c, elle est inévitable ; avec, de plus, la fin L7, `G`.
- (c) *Miroir.* MC_p, Préc_f, Cnt_1 et H2 entraînent `□¬G`.

Preuve. RC. (a) Soit `t0` l'instant de MC_p et `x` présent à `t0` ; rien n'est présent avant : `x` a commencé au sens (1). Une cause de `x` serait, par Préc_f, présente avant `t0`. (b) Pr_c donnerait une cause à `x` s'il était contingent ; L7, étape 5. (c) Si `G` était vrai dans `r`, H2 donnerait Pr_c dans `r` (T29 (a)), et `x` serait inévitable (b) ; Cnt_1 le veut contingent. Donc `¬G` dans `r`, et `□¬G` (T3d).

Prémisses compatibles : (b), modèle 1 avec τ1 ; (c), modèle 2 avec τ1. Préc ne suffit pas à la place de Préc_f : `r` a un seul instant, `0` ; `a` y est présent ; `w1`, `w2`, … sont hors du temps ; `w(n+1)` est cause de l'existence de `wn`, `w1` de celle de `a` ; seconde situation vide. Acyc, Pr_c, Pc et MC_p y valent, aucun inévitable n'y existe. Sous Pc et HT0, Préc suffit (T44, g7).

Repose sur T3d, T29 (a), L7 (étape 5), D3, D20, D22, D25, D27, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de chaque ligne. Ni (b), ni délai, ni Com, ni choix successifs. Camp : (b) sert `G` ; (c) sert `¬G`, H2 étant entraînée par `¬G`. À part, hors miroir : avec Pr_i dans `r`, la chose de (a) est contingente, donc un fait brut (D6) ; Pr_i donne `□¬G` sans MC_p (T25). Pc est superflue partout où Préc_f ou Préc_ε est posée dans toute situation : une cause présente à un instant existe (D22).

**Coûte à** qui tient `¬G`, MC_p, Préc_f et la fin L7 : Pr_c est fausse dans `r`, un contingent y est sans cause. **Coûte à** qui tient `G`, MC_p, Préc_f et H2 : une chose qui a un premier instant y est inévitable.

## T37. « Tout ce qui commence a une cause »

Com_i : dans toute situation, toute chose qui a commencé au sens D25 (i) a une cause dans cette situation. Deb_i : toute chose qui existe a commencé au sens (i). Deb_c,i : tout contingent qui existe a commencé au sens (i). Énoncé, `i` valant 1 ou 2, le même dans chaque ligne :

- (a) Com_i et Deb_i dans une même situation entraînent `□¬G`.
- (b) Partie 1 : Com_i et Deb_c,i dans `s` entraînent Pr_c dans `s`. Partie 2 : avec E1, et dans `r` Pc, (b) et les choix successifs, un inévitable existe sans cause dans `r`. Partie 3 : avec, de plus, la fin L7, `G`.
- (c) Dans `r`, Com_i, MC_ci, Pc, (b), Préc et E1 n'entraînent pas qu'un inévitable existe ; y joindre d'autres prémisses internes à `r`, vraies avec elles dans un modèle daté du socle, n'y change rien.
- (d) Partie 1 : E1, et dans `r` Com_i, MC_ci, Pc, (b) et les choix successifs, entraînent qu'une chose existe sans cause et hors du temps de `r`. Partie 2, sans E1 : dans `r`, Com_i, MC_ci, Pc, (b) et les choix successifs entraînent que, si une chose est dans le temps de `r`, une chose sans cause et hors du temps de `r` en est cause, directement ou par intermédiaires.
- (e) `G` et Com_i entraînent que, dans aucune situation, aucun être nécessaire n'a commencé au sens (i) : il y est hors du temps, ou dans le temps sans avoir commencé ; hors du temps si `i = 1` et si tout ensemble non vide d'instants y a un premier terme.
- (f) Com_1, Préc, Pc et MC_p entraînent que toute chose présente au premier instant où une chose l'est a une cause hors du temps ; Com_1, Préc_f et MC_p se contredisent, sans Pc. Com_2, elle, est compatible avec Préc, MC_p et une relation de cause vide.

Preuve. (a) RC. Si `G` était vrai dans cette situation `s`, un être nécessaire y existerait (D1) ; il y aurait commencé (Deb_i), donc y aurait une cause (Com_i), dont il dépendrait (D19), contre D2. Donc `¬G` dans `s`, et `□¬G` (T3d). Prémisses compatibles : le modèle de T36 (e), où chaque `cn` a commencé aux deux sens et a une cause.

(b) RC. Un contingent qui existe dans `s` a commencé (Deb_c,i), donc a une cause (Com_i) : Pr_c dans `s`. Le reste est L7 et T26 (c). Prémisses compatibles avec `G` : `r` de domaine {`g`, `c`}, `s2` de domaine {`g`}, `g` cause de l'existence de `c` dans `r` ; `r` a les instants `0` et `1`, `c` est présent à `1`, `g` est hors du temps.

(c) Modèle. `r` de domaine {`w`, `c`}, `s2` vide ; `w` cause de l'existence de `c` ; instants `0` et `1`, `c` présent à `1`, `w` hors du temps. Com_1, Com_2, MC_c1, MC_c2, Pc, (b), Préc et E1 sont vrais ; aucun inévitable. La seconde partie est T31 (c). Contraste : dans le modèle de (b), `r` de domaine {`g`, `c`}, seconde situation {`g`}, Com_i, MC_ci et `G` sont vrais ; ces prémisses internes à `r` ne donnent pas `G`, et ne l'excluent pas.

(d) RC. Par E1, Pc et (b), une chose `z` existe dans `r` sans y avoir de cause (T26 (c), étapes 1 à 3). Par Com_i, contraposée, `z` n'a pas commencé ; par MC_ci, `z` n'est pas dans le temps : il est hors du temps de `r` (D22). Partie 2 : soit `x` dans le temps de `r` ; prolonger la suite de ses causes à partir de `x` comme en T26 (c) ; elle s'arrête, par (b), sur un `z` sans cause, hors du temps comme ci-dessus, donc distinct de `x`, et relié à lui par une suite finie de causes.

(e) RC. Un être nécessaire n'a de cause dans aucune situation (D2, D19) ; Com_i, contraposée. Si tout ensemble non vide d'instants a un premier terme, toute chose du temps a commencé au sens (1) (T33 (d)).

(f) RC. Soit `t0` l'instant de MC_p et `x` présent à `t0` ; `x` n'est présent à aucun instant antérieur : il a commencé au sens (1). Com_1 lui donne une cause `y`. Si `y` est dans le temps, Préc le veut présent avant `t0`, contre MC_p ; `y` n'est donc pas dans le temps, et, existant dans la situation (Pc), il est hors du temps. Sous Préc_f, `y` est dans le temps : contradiction. Com_2 : modèle 2 avec τ1.

Repose sur L7, T3d, T26 (c), T31 (c), T33 (d), D2, D3, D4, D19, D20, D22, D25, D27, RC ; D1 ; (b), parties 2 et 3, et (d), partie 1, sur E1 ; les choix successifs pour (b), parties 2 et 3, et pour (d) ; (f), première partie, sur Pc. Niveau : RC, modèle. Statut : (c) DÉMONTRÉ ; les autres DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme, choix successifs compris ; (b), parties 2 et 3, et (d), partie 1, établis avec observation. (a), (b) partie 1, (c), (e) et (f) n'emploient pas les choix successifs. Avec (b_fin) ou (b_ens) à la place de (b), les autres s'en passent (T43).

Conséquences.

- L'argument « tout ce qui commence a une cause ; le monde a commencé ; donc le monde a une cause » prend le monde pour une chose (M4). Lu chose par chose, il donne (d) : une chose sans cause et hors du temps de `r`, dont rien ne dit qu'elle soit inévitable (c). Avec Com_i, E1, Pc, (b) et les choix successifs, un inévitable suit de Deb_c,i, ou de Ct jointe à MC_ci. Avec Com_i ou Cnt_i, `□¬G` suit de Deb_i, ou de HT0 jointe à MC_ci (T42).
- La route miroir, « tout ce qui commence a une cause ; toute chose a commencé ; donc rien n'est sans cause », atteint `□¬G` en deux prémisses (a). Sa prémisse forte est Deb, qui exclut par elle-même toute chose hors du temps et toute chose sans commencement.
- Deb_c et Deb se séparent comme Pr_c et Pr (T25) : la première porte sur les contingents et sert `G` avec les prémisses de (b) ; la seconde ajoute les inévitables, et cette part sert `¬G` avec Com_i ou Cnt_i.
- Le modèle de (b) montre qu'une cause hors du temps d'un effet qui a commencé n'a pas pour autant une propriété relevant de H3 ; il n'établit pas non plus qu'une telle cause soit privée d'une propriété relevant de H3 ; qui affirme l'un ou l'autre en porte la charge. Transmis à M4.
- **Coûte à** qui tient `G` et Com_i : son être nécessaire n'a jamais commencé ; il est hors du temps, ou présent sans commencement. **Coûte à** qui tient Com_1, Préc, Pc et MC_p, qu'il tienne `G` ou `¬G` : une cause hors du temps de `r`. L'un et l'autre peuvent nier Com ; le coût de sa négation est dans [hypothèses](hypotheses.md).

## T41. La dépendance envers un être nécessaire, relue dans le temps

Énoncé, dans une même situation `s`, sous H2_d comme sous H2_s.

- (a) Préc_f, MC_ci, H2, l'existence d'un contingent, et Com_i ou Cnt_i, entraînent `□¬G`.
- (b) Préc_f, Nht, H2 et l'existence d'un contingent entraînent `□¬G`.

Preuve. RC. Supposons `G` vrai dans `s`, et soit `c` un contingent qui y existe. H2 donne une suite finie `c = z0, z1, …, zn = g`, chaque terme étant cause de l'existence du précédent dans `s`, `g` nécessaire ; `n ≥ 1`, `c` étant contingent. Par Préc_f, `g`, cause de `z(n-1)`, est dans le temps de `s`. (a) Par MC_ci, `g` a commencé au sens (i) ; Com_i lui donne une cause, contre D2 ; Cnt_i le dit contingent, contre D2. (b) Contre Nht. Donc `¬G` dans `s`, et `□¬G` (T3d).

Prémisses compatibles : (a) avec Com_i, modèle de T36 (e) ; avec Cnt_i, modèle 2 avec τ3 ; (b) modèle 2 avec τ1. H2 ne se réduit pas ici à Pr_c, que T29 (a) en tire : `cn` présent à `-n`, `c(n+1)` cause de `cn`, `g` nécessaire hors du temps et sans effet, seconde situation {`g`} : Pr_c, Préc_f, MC_ci, Com_i et `G` y sont vrais, H2 fausse.

Repose sur T3d, D2, D3, D19, D22, D25, D27, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de chaque ligne. Camp : sert `¬G` ; H2 et Nht sont entraînées par `¬G`. Miroirs : T36 (d) et T40 (b). **Coûte à** qui tient `G` et H2, un contingent existant : l'être nécessaire dont dépend ce contingent est dans le temps, et sans commencement si Com_i vaut, ou bien Préc_f est fausse.

## T42. Le contingent dans le temps, ou toute chose dans le temps

Énoncé.

- (a) Dans `r`, Ct, MC_ci et Com_i entraînent Pr_c ; avec E1, et dans `r` Pc, (b) et les choix successifs, un inévitable existe sans cause et hors du temps de `r` ; avec, de plus, la fin L7, `G`.
- (b) *Miroir.* Dans une même situation, HT0, MC_ci, et Com_i ou Cnt_i, entraînent `□¬G`.
- (c) HT0, Com_1 et « tout ensemble non vide d'instants a un premier terme » entraînent `□¬G`.
- (d) Dans une même situation, HT0, MC_ci, Com_i, E1 et Pc rendent (b_fin) fausse, et (b) avec les choix successifs.

Preuve. RC. (a) Un contingent qui existe dans `r` est dans le temps (Ct), y a commencé (MC_ci), a une cause (Com_i) : Pr_c. T26 (c) donne un inévitable `z` sans cause ; s'il était dans le temps, il aurait commencé, donc aurait une cause. L7, étape 5. (b) HT0 et MC_ci donnent Deb_i ; avec Com_i, T37 (a) ; avec Cnt_i, tout ce qui existe est contingent, donc `¬G` et `□¬G` (T3d). (c) T33 (d) donne Deb_1 ; T37 (a). (d) Toute chose qui existe a commencé, donc a une cause, qui existe (Pc) ; par E1, une chose existe : aucune suite finie de causes ne la relie à une chose qui ne dépend de rien. Avec les choix, une suite infinie : (b) est fausse.

Prémisses compatibles : (a) modèle de T37 (b) ; (b) avec Com_i, modèle de T36 (e) ; avec Cnt_i, modèle 2 avec τ3 ; (c) modèle de T36 (a), à un seul instant.

Repose sur T3d, T26 (c), T33 (d), T37 (a), L7, D3, D19, D22, D25, D27, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de chaque ligne, choix successifs compris en (a) et dans la seconde partie de (d) ; (a), à partir de l'inévitable, et (d), établis avec observation. Au fini, les choix n'y sont pas éprouvés. Camp : (a) sert `G`, (b) et (c) servent `¬G`. Le pendant de (c) vers `G` est la route g13 (T44). **Coûte à** qui tient HT0, MC_ci, Com_i et Pc : une dépendance sans dernier terme ; **à** qui tient Ct, MC_ci, Com_i, Pc, (b) et les choix : un inévitable.

## T43. Trois formes de (b)

(b_fin) et (b_ens) : [hypothèses](hypotheses.md). Énoncé, dans toute situation.

- (a) (b_ens) entraîne (b) et (b_fin), sans les choix successifs.
- (b) (b) et les choix successifs entraînent (b_ens), donc (b_fin). (b_fin) n'entraîne pas (b).
- (c) Avec (b_fin) ou (b_ens) à la place de (b), L7, T37 (b) et (d), et T42 (a), se passent des choix successifs.
- (d) (b_fin) n'est réfutée par aucun ensemble fini d'observations qui a un modèle du socle ; (b) et (b_ens) le sont, sous réserve, par un cycle observé.

Preuve. (a) RC. L'ensemble des termes d'une suite infinie dont chacun dépend du suivant n'a aucun membre sans cause dans l'ensemble (T12 (e)) : (b_ens) l'exclut, d'où (b). Soit `x` une chose qui existe dans `s`, et `D` l'ensemble formé de `x` et de toute chose à laquelle une suite finie de causes le relie ; un membre de `D` sans cause dans `D` n'a aucune cause, sa cause étant dans `D` : (b_fin). (b) RC. Si un ensemble non vide n'a aucun membre sans cause dans l'ensemble, les choix successifs donnent une suite infinie, contre (b). Modèle, (b_fin) sans (b) : `g`, `c1`, `c2`, …, `c(n+1)` et `g` causes de l'existence de `cn`. (c) RC. (b_fin) donne directement, à partir d'une chose qui existe, une chose `z` sans cause, reliée à elle par une suite finie de causes ; Pc la fait exister dans `r` ; le reste ne change pas. (d) Modèle : dans chaque situation d'un modèle du socle où les observations sont vraies, ajouter un même objet sans nom et sans cause, cause de l'existence de toute chose qui y est un effet ; FE et l'irréflexivité valent, aucun énoncé sur les choses nommées ne change, et (b_fin) est vraie. Un cycle nommé donne un ensemble sans membre qui y soit sans cause, et une suite qui ne s'arrête pas.

Repose sur T12 (e), L8, FE, D4, D19, RC. Niveau : RC, modèle. Statut : DÉMONTRÉ ; (b), première phrase : DÉMONTRÉ SOUS HYPOTHÈSES (b), choix successifs ; (c) : sous les hypothèses de chaque route, (b_fin) à la place de (b) et des choix. Camp : les trois formes servent `G` ; miroir : aucune ne sert `¬G` par une route trouvée ; U0, avec E1 et Pc, rend fausses (b_fin) et (b_ens), et (b) avec les choix. **Coûte à** qui préfère (b_fin) pour éviter les choix : elle ne craint aucune épreuve par observation.

## T38. Une cause passée ne réfute pas Pc

Énoncé. Sous D8 (a) :

- (a) `Cause(a, b)`, `Avant(a, b)` et Pc sont compatibles : une cause qui a cessé d'être présente existe dans la situation. `Cause(a, b)` et `Avant(a, b)` donnent `E(a)` : c'est un cas de Pc, non Pc.
- (b) T24 (a) reste vrai : `Cause(a, b)` et `¬E(a)` rendent Pc fausse. Mais `¬E(a)` dit « `a` n'est présent à aucun instant et n'est pas hors du temps de `r` » ; aucun ensemble, fini ou non, d'énoncés d'absence `¬Avec(a, e)`, joint à `Cause(a, b)`, ne rend Pc fausse, `a` n'étant relié à aucun des `e` ni à `b` par une identité. Jointe à HT0, Pc reste exposée à `Cause(a, b)` et `¬Avec(a, a)`.
- (c) Pc_m est fausse là où `Cause(a, b)` et `Avant(a, b)` sont vrais ; et, sans `Avant`, là où `Cause(a, b)`, `Avec(a, c)`, `Avec(b, e)` et `¬Avec(a, e)` le sont.
- (d) Sous D8 (b), soit `a` présent puis absent et `b` présent après lui. Si `a` est la seule cause de `b`, si `Cause(a, b)` est vrai à l'instant où `b` est présent sans `a`, si (b_s) est lue selon R1, et si l'extension de la cause ne change pas d'un instant à l'autre, alors Pc et (b_s) sont fausses à cet instant.
- (e) Sous Pc_m dans `s`, si `x` est présent à `t` et relié à `z` par une suite finie de causes, `z` est présent à `t`, ou un terme de la suite après `x` est hors du temps de `s`.

Preuve. (a) Modèle : `r` de domaine {`a`, `b`}, `s2` vide, `a` cause de l'existence de `b` ; instants `0` et `1`, `a` présent à `0`, `b` à `1`. (b) T24 (a) ne contient aucun terme de temps (L10). Pour les énoncés d'absence, modèle : le précédent, avec des objets `e1`, `e2`, … de plus, en nombre quelconque, cause et effet de rien, présents à `1`. Sous HT0, RC : `¬Avec(a, a)` veut `a` présent à aucun instant (D23), donc absent de la situation ; `Cause(a, b)` rend alors Pc fausse. (c) RC : `Avant(a, b)` place `a` dans le temps et absent à tout instant de `b`, qui en a au moins un (D23). Sans `Avant` : `Avec(a, c)` place `a` dans le temps ; `Avec(b, e)` donne un instant commun à `b` et à `e`, où `¬Avec(a, e)` veut `a` absent. (d) RC : à cet instant, sous D8 (b), `b` existe, `a` n'existe pas et en est la seule cause : Pc est fausse ; `b` y dépend d'une chose et d'aucune qui existe, contre le lemme de T27, donc (b_s) est fausse. (e) RC, récurrence finie sur la suite `x = z0, z1, …, zn = z` : si `zi` est présent à `t`, `z(i+1)`, sa cause, l'est aussi ou est hors du temps de `s` (Pc_m) ; tant qu'aucun terme n'est hors du temps, le suivant est présent à `t`.

Repose sur T24, T27 (lemme), L10, D8 (deux lectures du complément), D22, D23, RC. Niveau : RC, modèle. Statut : (a) à (d) DÉMONTRÉ, la dernière phrase de (b) DÉMONTRÉ SOUS HYPOTHÈSE HT0 ; (e) DÉMONTRÉ SOUS HYPOTHÈSE Pc_m.

Portée. (b) et (c) sont ici des énoncés sur des relations définies (M3-1 bis, option (ii)). Si M3-1 bis passe à (i), alors ils disent quelles observations datées réfutent Pc ou Pc_m sous réserve (AO).

Conséquence. La question que M2 transmet a sa réponse : sous D8 (a), une cause passée rend `¬E(a)` faux, et une cause disparue n'atteint plus Pc. Signalé, à part des deux côtés : cela ôte une épreuve à Pc, prémisse de routes vers `G` ; et cela laisse ouverte la route de U0 vers `¬G`, U0 demandant une cause qui existe. En contrepartie, Pc dit moins : elle ne dit plus que la cause est là quand l'effet y est. Qui veut dire cela tient Pc_m, et l'expose. Effets de D8 (b) : [définitions](definitions.md), D22. **Coûte à** qui emploie Pc pour conclure que ce dont dépend une chose l'accompagne maintenant : de L7, on ne tire pas que l'inévitable est présent aujourd'hui ; un inévitable existe dans `r`, à quelque instant ou hors du temps (T32 (d)). Sous Pc_m, (e) le donne, présent ou relié par un terme hors du temps.

## T39. L'ordre du temps et l'ordre de la cause

Énoncé.

- (a) Sous Préc, aucun cycle de cause ne se forme entre des choses qui sont dans le temps ; sous Préc_f (Préc, cause et effet étant dans le temps), Acyc et Pc valent.
- (b) La réciproque est fausse ; et « aucune cause n'est postérieure à son effet » (Ant : jamais `Cause(y, x)` et `Avant(x, y)`) n'exclut pas un cycle.
- (c) Ni `Avant(y, x)` n'entraîne `Cause(y, x)`, ni `Cause(y, x)` n'entraîne la négation de `Avant(x, y)`.

Preuve. (a) RC. Soit un cycle `z0, z1, …, zn = z0`, `n ≥ 2`, chaque `z(i+1)` cause de l'existence de `zi`, tous dans le temps. Préc donne `u1`, instant de `z1`, avant tous ceux de `z0` ; puis `u2`, instant de `z2`, avant tous ceux de `z1`, donc avant `u1` ; et ainsi jusqu'à `un`, instant de `zn = z0`, avant `u1` ou égal à lui, donc avant tous les instants de `z0`, dont lui-même : contre l'irréflexivité de l'ordre. Sous Préc_f, tout couple est dans le temps, et une cause présente à un instant existe (D22) : Pc. (b) Modèle : `a` cause de l'existence de `b`, tous deux à l'unique instant `0` : Acyc vraie, Préc fausse ; `a` et `b` chacun cause de l'existence de l'autre, à l'unique instant `0` : Ant vraie, Acyc fausse. (c) Modèle : `a` à `0`, `b` à `1`, sans cause ; le même, avec `b` cause de l'existence de `a`.

Repose sur D4, D21 (a), D22, D23, FE, RC. Niveau : RC, modèle. Statut de (a) : DÉMONTRÉ SOUS HYPOTHÈSE Préc (Préc_f pour Acyc et Pc) ; (b), (c) DÉMONTRÉ.

Conséquences. Des causes qui se maintiennent l'une l'autre au même instant ne sont exclues ni par le socle, ni par l'ordre du temps, tant que Préc n'est pas posée. Acyc peut se tirer d'une hypothèse sur le temps, au prix d'une hypothèse plus forte qu'elle : Préc_f exclut aussi une cause présente aux seuls instants où l'effet l'est, et une cause hors du temps. L'utilisateur voulait Acyc sans le temps ; ce résultat ne change ni son statut ni sa provenance. La succession n'est pas une dépendance (c) : un passé sans fin n'est pas une suite de causes qui se prolonge ; Cst, qui passe de l'un à l'autre, est une hypothèse. **Coûte à** qui tire du temps l'ordre des causes, ou l'inverse.

## T44. Routes par le temps

Deux listes, au même format. Prémisses dans `r`, sauf mention « partout ». Statut de chaque route : DÉMONTRÉ SOUS HYPOTHÈSES toutes celles de sa ligne, fin comprise ; établi avec observation là où E1 figure. « Une chose présente maintenant » est une hypothèse de sa ligne ; si M3-1 bis passe à (i), alors elle est une observation. Sans enregistrement donné, « maintenant » n'a pas d'emploi (D23) : y lire « un instant donné ». « Une chose présente maintenant » et « un contingent existe » (n3, n4) sont des hypothèses, inscrites avec leur refus ([hypothèses](hypotheses.md)). La colonne « Contrôle » dit ce que le [recontrôle](tour2/verificateur-recontrole.md) a contrôlé ; pour n12, le [troisième recontrôle](tour2/verificateur-recontrole-3.md).

Vers `G` :

| Route | Prémisses | Conclusion | Mention | Contrôle |
|---|---|---|---|---|
| g1 | E1, Pr_c, Préc_ε, « MC_d ou MC_v » | un inévitable sans cause ; puis Pn_i et Pc partout, `G` | | contrôlée, à la main |
| g2 | MC_p, Préc_f, Pr_c | un inévitable sans cause ; puis Pn_i et Pc partout, `G` | | contrôlée |
| g3 | Com_i, Deb_c,i, E1, Pc, (b), choix successifs | un inévitable sans cause ; puis Pn_i et Pc partout, `G` | | contrôlée au fini |
| g4 | Ct, MC_ci, Com_i, E1, Pc, (b), choix successifs | un inévitable sans cause, hors du temps ; puis Pn_i et Pc partout, `G` | | contrôlée au fini |
| g5 | Deb_c,2, premier instant du temps occupé | un inévitable ; puis Pn_i, Pc partout et (b_L4), `G` | | contrôlée |
| g6 | PI_d, Réal, Suiv, une chose présente maintenant | un inévitable ; puis Pn_i, Pc partout et (b_L4), `G` | Réal entraînée par `G`, a PI_d pour condition | contrôlée |
| g7 | HT0, Préc, MC_p, Pr_c, Pc partout, Pn_i | `G` | | recontrôlée, mécanique |
| g8 | PI_d, Us_c, Fin, Suiv, une chose présente maintenant | un inévitable ; puis Pn_i, Pc partout et (b_L4), `G` | | recontrôlée : mécanique ; nombre fini quelconque, à la main |
| g9 | PI_d, Réal_B, Suiv, une chose présente maintenant | un inévitable ; puis Pn_i, Pc partout et (b_L4), `G` | Réal_B entraînée par `G` | recontrôlée, mécanique |
| g10 | PI_d, Rep, Ct, une chose présente maintenant, et l'une de : Épu ; Réal ; Réal_B ; Us_c avec Fin | un inévitable ; puis Pn_i, Pc partout et (b_L4), `G`. Sans Ct : « un inévitable, ou un contingent hors du temps » | celles d'Épu, Réal, Réal_B | recontrôlée, mécanique |
| g11 | Préc_f partout, MC_p, Pr_c, Pn_i | `G` | | recontrôlée, mécanique |
| g12 | Préc_f partout, Deb_c,2, premier instant du temps occupé, Pn_i | `G` | | recontrôlée, mécanique |
| g13 | Ct, Com_1, « tout ensemble non vide d'instants a un premier terme », E1, Pc, (b), choix successifs | un inévitable sans cause ; puis Pn_i et Pc partout, `G` | | recontrôlée au fini ; choix, à la main |

Vers `¬G`, la conclusion étant chaque fois `□¬G`, les prémisses étant prises dans une même situation :

| Route | Prémisses | Mention | Contrôle |
|---|---|---|---|
| n1 | Deb_i, Com_i | | contrôlée |
| n2 | Deb_i, Cnt_i | | contrôlée |
| n3 | Préc_f, MC_ci, H2, un contingent, et Com_i ou Cnt_i | H2 entraînée par `¬G` | contrôlée |
| n4 | Préc_f, Nht, H2, un contingent | H2, Nht entraînées par `¬G` | contrôlée |
| n5 | MC_p, Préc_f, Cnt_1, H2 | H2 entraînée par `¬G` | contrôlée |
| n6 | HT0, MC_ci, et Com_i ou Cnt_i | | contrôlée |
| n7 | HT0, Com_1, « tout ensemble non vide d'instants a un premier terme » | | contrôlée |
| n8 | Iso, Préc_f, MC_ci, Com_i | | recontrôlée, mécanique |
| n9 | PI_d, Us, Perm, HT0 | | recontrôlée, mécanique |
| n10 | PI_d, Cst | Cst a PI_d pour condition | recontrôlée, mécanique |
| n11 | D8 (b) où chaque instant est une situation possible, Deb_2 | | recontrôlée, mécanique |
| n12 | HT0, Préc, MC_p, Cnt_1, H2 | H2 entraînée par `¬G` | contrôlée, mécanique ; nombre quelconque de choses, à la main |

Preuves vers `G`. RC. g1 : T36 (d). g2 : T40 (b). g3 : T37 (b). g4 : T42 (a). g5 : la chose présente au premier instant n'a aucun instant avant elle ; elle n'a pas commencé au sens (2), donc n'est pas contingente (Deb_c,2) ; L4. g6 : si toute chose de `r` était contingente, Réal et PI_d donneraient un instant passé vide, et Suiv rien de présent ensuite, contre la chose présente maintenant ; `r` contient donc un inévitable ; L4. g7 : `x`, présent à l'instant de MC_p ; une cause de `x` existerait (Pc), serait dans le temps (HT0), présente avant cet instant (Préc) ; `x` est donc sans cause, inévitable par Pr_c ; L7, étape 5. g8 : si toute chose était contingente, chacune serait à une distance bornée de maintenant dans le passé (Us_c) ; elles sont en nombre fini (Fin), une borne vaut pour toutes ; PI_d donne un instant plus éloigné, vide ; Suiv, comme en g6. g9 : PI_d donne un intervalle passé plus long que `B`, donc un instant vide ; de même. g10 : si toute chose était contingente, aucune ne serait hors du temps (Ct) ; l'hypothèse choisie donne un instant vide avant un instant occupé, comme en g6, g8 ou g9, ou directement (Épu) ; Rep l'exclut. g11 : g2, Pc partout venant de Préc_f partout (T39 (a)). g12 : la chose du premier instant est inévitable (g5), et sans cause, Préc_f voulant sa cause présente avant ; Pc partout, comme en g11 ; L7, étape 5. g13 : un contingent de `r` est dans le temps (Ct), y a commencé au sens (1) (T33 (d)) : Deb_c,1 dans `r` ; T37 (b).

Preuves vers `¬G`. RC. n1 : T37 (a). n2 : tout ce qui existe est contingent, donc `¬G` ; T3d. n3, n4 : T41. n5 : T40 (c). n6, n7 : T42 (b), (c). n8 : si `G`, un être nécessaire `g` existe ; il n'est pas un effet (D2), donc est cause (Iso), donc dans le temps (Préc_f), a commencé (MC_ci), a une cause (Com_i), contre D2 ; T3d. n9 : si `G`, `g` est dans le temps (HT0), présent à tout instant (Perm), donc aussi loin qu'on veut (PI_d), contre Us ; T3d. n10 : toute chose de `r` a une cause ; aucune n'est nécessaire (D2) ; T3d. n11 : un être nécessaire existerait à chaque instant, pris pour une situation ; aucun instant où il manque ne le précéderait ; hors du temps, il n'aurait pas commencé non plus ; contre Deb_2 ; T3d. n12 : par MC_p, une chose `x` est présente à un instant `t0`, et rien ne l'est avant ; `x` a commencé au sens (1), donc est contingente (Cnt_1). Supposons `G` vraie dans `s`. H2 (H2_d ou H2_s) donne une suite finie de causes `x = z0, z1, …, zn`, `n ≥ 1`, où `zn` est nécessaire (`n = 1` sous H2_d). `z1` existe dans `s` : si `n = 1`, parce qu'il y est nécessaire (D2, D20) ; sinon, parce qu'il est l'effet de `z2` (FE). Par HT0, `z1` et `x` sont dans le temps ; par Préc, `z1` est présent avant `t0`, contre MC_p. Donc `¬G` dans `s`, et `□¬G` (T3d). Ni E1, ni (b), ni choix successifs, ni Pc : les cinq prémisses valent ensemble dans des modèles où Pc est fausse.

**Témoins, un par prémisse retirée.** Ceux de n8, n9, n10, g7 (HT0), g8 et g9 viennent du débat ; les autres sont écrits ici, à la main, sauf ceux de n12, donnés et contrôlés au [troisième recontrôle](tour2/verificateur-recontrole-3.md). Le recontrôle les tient pour valides, les hypothèses étant lues dans `r`, avec les corrections ci-après. « m1 » et « m2 » : modèles 1 et 2 de T6. « Cp » : modèle où toutes les prémisses de la ligne sont vraies.

| Route | Cp | Sans chaque prémisse |
|---|---|---|
| g1 | m1, τ1 | Pr_c : m2, τ1. Préc_ε : T36 (b). « MC_d ou MC_v » : T36 (e) |
| g2, g11 | m1, τ1 | MC_p : T36 (e). Préc_f : témoin de T40. Pr_c : m2, τ1 |
| g3 | T37 (b) | Com_i : m2, τ1 (`i = 1`) ou τ3. Deb_c,i : m2, τ2. (b) : T36 (e). Pc : `r` de domaine {`x`}, `x` à `1` de τ3, un objet hors de tout domaine cause de `x` ; seconde situation vide |
| g4 | T37 (b) | Ct : T37 (c). MC_ci : m2, τ2. Com_i : m2, τ1 ou τ3. (b), Pc : comme g3 |
| g5 | m1, τ1 | Deb_c,2 : m2, τ1. Premier instant occupé : m2, τ3 |
| g6 | m1, τ2 | PI_d : m2, τ1. Réal : m2, τ2. Suiv : `a` contingent, présent au seul instant `0` de τ2. Présence maintenant : `a` contingent, hors du temps, instants de τ2 vides |
| g7 | m1, τ1 | HT0 : témoin de T40. Préc : T36 (a), un seul instant. MC_p : T36 (e). Pr_c : m2, τ1. Pc : `x` à `0`, cause hors de tout domaine, seconde situation vide |
| g8 | m1, τ2 | PI_d : m2, τ1. Us_c : m2, τ2. Fin : T36 (e). Suiv : comme g6. Présence maintenant : `a` contingent, hors du temps, instants de τ2 vides |
| g9 | m1, τ2 | PI_d : m2, τ1. Réal_B : m2, τ2. Suiv : comme g6. Présence maintenant : `a` contingent, hors du temps, instants de τ2 vides |
| g10 | m1, τ2 | PI_d : m2, τ1. Rep : `a` contingent, au seul instant `0` de τ2. Ct : le même, plus un contingent hors du temps. L'hypothèse choisie : m2, τ2. Avec Épu, « une chose présente maintenant » est superflue, Épu donnant un instant occupé. Fin : T36 (e). E1 et Ct étant données, « une chose présente maintenant » est aussi superflue avec Réal_B, et avec Us_c jointe à Fin. Avec Réal elle ne l'est pas : `a` contingent, présent à chaque instant de τ2 jusqu'à `-5`, absent ensuite |
| g12 | m1, τ1 | Deb_c,2 : m2, τ1. Premier instant occupé : m2, τ3. Préc_f partout : modèle sans Pc partout, ci-dessous |
| g13 | T37 (b) | Ct : comme g4. Com_1 : m2, τ1. Bon ordre : m2, τ2. (b) : T36 (a), un seul instant. Pc : comme g3 |
| n1 | T36 (e) | Deb_i : m1, τ2. Com_i : m1, τ3 |
| n2 | m2, τ3 | Deb_i : m1, τ2. Cnt_i : m1, τ3 |
| n3 | T36 (e), m2 avec τ3 | Préc_f : T37 (b). MC_ci : τ2, `w` nécessaire à tout instant, cause de `c` à `0`. H2 : modèle de T41. Contingent : m1, `a` hors du temps. Com_i ou Cnt_i : `w` nécessaire à `0`, cause de `c` à `1`, avec un instant vide avant `0` si `i = 2` |
| n4 | m2, τ1 | Préc_f : T37 (b). Nht : `w` nécessaire à `0`, cause de `c` à `1`. H2 : `g` nécessaire hors du temps, `v` contingent, sans cause. Contingent : m1, `a` hors du temps |
| n5 | m2, τ1 | MC_p : τ2, `w` nécessaire partout, cause de `c` à `0`. Préc_f : T37 (b). Cnt_1 : m1, τ1. H2 : `g` nécessaire hors du temps, `v` à `0`, seconde situation {`g`} |
| n6 | T36 (e), m2 avec τ3 | HT0 : T37 (b). MC_ci : m1, τ2. Com_i ou Cnt_i : m1, τ3 |
| n7 | T36 (a), un seul instant | HT0 : T37 (b). Com_1 : m1, τ1. Bon ordre : m1, τ2 |
| n8 | T36 (e) | Iso : le même, plus `g` nécessaire, hors du temps, sans lien de cause. Préc_f : `w` nécessaire, hors du temps, cause de `c` ; instants `0` et `1`, `c` à `1`. MC_ci : τ2, `w` nécessaire à tout instant, cause de `c` à `0`. Com_i : `w` nécessaire à `0`, cause de `c` à `1`, avec un instant vide avant `0` si `i = 2`. HT0 suit d'Iso et de Préc_f. Témoins à une seule situation |
| n9 | T36 (e) | PI_d : m1, τ1. Us : m1, τ2. Perm : `a` nécessaire, au seul instant `0` de τ2. HT0 : `a` nécessaire, hors du temps, instants de τ2 vides |
| n10 | T36 (e) | PI_d : m1, τ1. Cst : m1, τ2 |
| n12 | m2, τ1 | HT0 : `x` contingente à `0`, `g` nécessaire, hors du temps, cause de `x`. Préc : instants `0` et `1/n`, `n ≥ 1` ; `x` contingente, à `0` seul ; `g` nécessaire, à chaque `1/n`, cause de `x`. MC_p : τ2, `g` nécessaire à tout instant, cause de `x`, contingente, à `0`. Cnt_1 : m1, τ1. H2 : instants `0` et `1/n` ; `x` contingente à `0`, sans cause, `g` nécessaire à chaque `1/n` |

Témoins de n12 : `G` y est vraie, les quatre autres prémisses aussi, et Pc de même ; la seconde situation a pour domaine `g` seul, `g` y gardant ses présences. Les témoins sans Préc et sans H2 demandent un temps qui n'est pas bien ordonné : là où tout ensemble non vide d'instants a un premier terme, HT0 et Cnt_1 donnent déjà `□¬G`.

Fins. Sans Pn_i : deux situations de domaine {`z`, `u`}, `z` cause de `u` dans l'une, `u` cause de `z` dans l'autre. Cause à `0`, effet à `1` (g1, g2, g5, g7, g11, g12) ; cause hors du temps, effet à `1`, instants `0` et `1` (g3, g4, g13) ; tous deux à chaque instant de τ2 (g6, g8, g9, g10). Ce témoin vaut dans les deux lectures, les hypothèses dans `r` ou dans toute situation. Sans Pc partout : `r` et `s′` de domaine {`z`}, un objet hors de tout domaine cause de `z` en `s′` (L7). Sans (b_L4) : deux situations de domaine {`z`, `y`}, `y` et `z` causes l'un de l'autre dans chacune ; Pn_i et Pc y valent, Acyc non. Dans ces deux derniers témoins, le temps de `r` est, selon la route, celui de τ1 ou de τ2, tout étant présent à chaque instant ; en g3, g4 et g13, `z` est hors du temps de `r`. Pour les choix successifs, aucun témoin n'est écrit, et, si le principe est vrai, aucun modèle ne le met en défaut : la clause 4 de « sert » n'est pas établie pour eux en g3, g4 et g13. Elle est établie avec (b_fin) à la place de (b) et des choix (T43), le témoin de (b) y rendant aussi (b_fin) fausse. n11 change la définition D8 : ses témoins demandent la seconde forme de D8 (b), et ne sont pas écrits.

**Miroirs.** Paires : g3 et n1 ; g4 et n6 ; g2 et n5 ; g13 et n7 ; g8 et n9 ; g6 et n10 ; g7 et n12, chacune avec sa mention. Sans miroir trouvé, sans dire qu'il n'y en a pas : g1, g5, g9 à g12, n2 à n4, n8, n11.

**Une donnée de durée.** Si M3-1 bis passe à (i), et si une source est fournie, alors une donnée `Dur_q(a, e)`, `q > B`, `e` étant présent maintenant, l'instant de `e` à la durée `q` de `a` étant maintenant, donne, avec Réal_B et Suiv, un inévitable : l'intervalle entre `a` et maintenant contiendrait, si tout était contingent, un instant vide, et rien ensuite. Statut : DÉMONTRÉ SOUS HYPOTHÈSES Réal_B, Suiv, établi avec observation. Miroir : avec Us, Perm et HT0, une telle donnée ne suffit pas, Us ne nommant aucune borne.

**Coûte à** chaque camp de la même manière : qui affirme toutes les prémisses d'une ligne en tient la conclusion ; qui refuse la conclusion doit dire laquelle il retire, et payer son refus ([hypothèses](hypotheses.md)). Le nombre de lignes de chaque liste ne mesure rien.

### Ajouts de M4 (2026-12-23)

Résultats proposés au premier tour de M4 et contrôlés par son [vérificateur](../m4/tour2/verificateur.md), second tour. Aucun ne sert `G`.

- **n13.** HT0 et Nht, dans une même situation, donnent `□¬G`. Preuve : RC ; un être nécessaire y existerait (D20), dans le temps et hors du temps ; T3d. Nht est entraînée par `¬G`. Modèle commun : modèle 2, τ1. Témoins, `G` vrai : sans HT0, modèle 1, `a` hors du temps ; sans Nht, modèle 1, τ1.
- **n14.** HT0, Cnt_1 et « tout ensemble non vide d'instants a un premier terme » donnent `□¬G`. Preuve : RC ; un être nécessaire serait dans le temps (HT0), aurait donc commencé au sens (1) (T33 (d)), et serait contingent (Cnt_1), contre D2. C'est n7 avec Cnt_1 à la place de Com_1. Modèle commun : modèle 2, τ1. Témoins, `G` vrai : sans HT0, modèle 1, `a` hors du temps ; sans Cnt_1, modèle 1, τ1 ; sans bon ordre, `a` nécessaire, présent à chaque instant `1/n`.
- **Remarque sur n12.** HT0, Préc et Pc, dans une même situation, donnent Préc_f ; sous Pc, n12 est donc un cas de n5.

Statut de n13, de n14 et de la remarque : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Camp : n13 et n14 servent `¬G`.

## T45. Conjonctions incompatibles

Énoncé. Aucun modèle daté du socle ne rend vraies ensemble, dans une même situation, les prémisses de chacune de ces lignes. Le texte ne dit pas laquelle retirer.

- (a) Com_i, Deb_i, `G` ; Cnt_i, Deb_i, `G`.
- (b) Com_1, Préc_f, MC_p ; MC_p, Préc_f, Pr_c, Cnt_1.
- (c) Préc_f, MC_ci, H2, un contingent, Com_i ou Cnt_i, `G` ; Préc_f, Nht, H2, un contingent, `G` ; MC_p, Préc_f, Cnt_1, H2, `G` ; HT0, Préc, MC_p, Cnt_1, H2, `G`.
- (d) HT0, MC_ci, Com_i ou Cnt_i, `G` ; HT0, MC_ci, Com_i, E1, Pc, et (b_fin), ou (b) avec les choix successifs.
- (e) Iso, Préc_f, MC_ci, Com_i, `G` ; PI_d, Us, Perm, HT0, `G`.
- (f) HT0, Préc, MC_p, Cnt_1, Pr_c et Pc (ajout de M4, 2026-12-23).

Preuve. RC. (a) n1, n2. (b) T37 (f) ; T40 (b), l'inévitable ayant commencé au sens (1), contre Cnt_1. (c) T41 ; T40 (c) ; T44, n12. (d) T42 (b), (d). (e) n8, n9. (f) Une chose `x`, présente au premier instant occupé (MC_p), a commencé au sens (1), est contingente (Cnt_1) et a une cause `y` (Pr_c), qui existe (Pc), est dans le temps (HT0) et est présente avant tout instant de `x` (Préc), contre MC_p.

Témoins de (f), les cinq autres vraies. HT0 : `{g, c} / {g}`, `g → c`, `c` au seul instant, `g` hors du temps. Préc : le même, `c` à `0`, `g` à chaque `1/n`. MC_p : le même, instants `1/n` puis `2`, `g` toujours présent, `c` à `2` seul. Cnt_1 : modèle 1, τ1. Pr_c : modèle 2, τ1. Pc : `{x} / ∅`, `x` au seul instant, sa cause hors de tout domaine. Contrôle de (f) : [vérificateur](../m4/tour2/verificateur.md) de M4, second tour.

Repose sur les résultats cités, RC. Niveau : RC. Statut : DÉMONTRÉ, chaque ligne énonçant une contradiction dont toutes les prémisses sont dites ; celle de (d) nomme les choix successifs. Camp : aucun. **Coûte à** qui tient toutes les prémisses d'une ligne sauf une : il est engagé à la négation de cette dernière.

## Contrôle mécanique

Les scripts, leurs nombres de modèles et leurs bornes sont aux sections M3 des [vérifications](../../annexes/verifications.md). Un contrôle borné n'est pas une preuve. Ce que le formalisateur a ajouté en appliquant les corrections D-1 à D-33 a été recontrôlé le 2026-12-23 par le [vérificateur](tour2/verificateur-recontrole.md) (`check_m3_recheck.py`, `check_m3_witnesses.py`, `check_m3_other.py`), dans les bornes qu'il déclare ; ce qu'il n'a pas contrôlé est au [bilan](bilan.md). Les corrections issues de ce recontrôle ont été recontrôlées le 2026-12-23 ([second recontrôle](tour2/verificateur-recontrole-2.md)) : huit corrections en sont sorties, appliquées, puis relues par le formalisateur seul. La route n12 et ses témoins ont été contrôlés le 2026-12-23 ([troisième recontrôle](tour2/verificateur-recontrole-3.md), `check_m3_recheck3.py`) ; leur inscription n'a été relue que par le formalisateur.

**Contrôlable par énumération de modèles datés finis** : L10 (valeurs avant et après datation) ; T31 (table, constructions α et β, sur des temps finis) ; T32 (a), (d) à (i), (b) au sens (2), et (c) avec τ1 ; T33 (d), sens (1) sans (2), et seconde partie de (b) ; L11 (a) ; L12 (ii) sur des temps finis, où MC_d vaut d'office ; L13, sur de petits Θ ; T36 (c), sous la seule forme « aucun cycle » ; T37 (a) à (f) ; T38 ; T39 ; T40 ; T41 ; T42, sans éprouver les choix ; T45 (a) à (d) ; le raccourcissement de T35 ; les routes g2 à g5, g7, g11 à g13, n1 à n8 et n12.

**Échappe au fini** : tout temps sans premier instant (τ2, T32 (b) au sens (1), T33, T34 (a), l'allongement de T35) ; les temps `1/n` (T33, T34 (b), (c), T36 (b)) ; les régressions infinies de causes (T36 (a), (b), (e), témoins de T37 (a), T40, T41 et T43 (b)) ; PI_d, l'argument d'additivité de T36 (c), L12 (iii), et les routes g1, g6, g8 à g10, n9 et n10 ; les témoins de n12 sans Préc et sans H2 ; les choix successifs ; la généralité en `Ω`, en 𝒱 et en Θ. Un temps fini rend MC_t, MC_d et MC_c1 vraies d'office : tout contrôle fini d'une implication dont elles sont prémisses ne les éprouve pas.
