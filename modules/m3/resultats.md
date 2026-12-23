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

Brouillon du formalisateur, avant débat et avant contrôle du vérificateur. Chaque résultat repose sur les définitions D21 à D27 ([définitions](definitions.md)), proposées, non admises : son statut s'entend « si elles sont admises ». Niveaux : « dérivation », « RC », « modèle », comme en M0. Tous sont établis sans observation (D15), sauf ceux qui emploient E1. Les hypothèses ([hypothèses](hypotheses.md)) n'entrent que sous la forme « si H, alors… ».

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

Conséquence. Les définitions du temps n'ouvrent à elles seules aucune route vers `G`, `¬G`, `◇G` ou `◇¬G`. La prémisse de possibilité, que M2 transmet, reste où M2 l'a laissée : toute route nouvelle passe par une hypothèse sur le temps et la cause. **Coûte à** personne.

## T31. Ni un commencement ni un passé sans fin ne tranche G

Énoncé.

- (a) Chacune des thèses MC_t, MC_d, MC_v, MC_p, MC_c1, MC_c2, PI_s, PI_d, et PI_n pour le dernier instant, est vraie dans un modèle daté du socle où `∃x (x = x)` et `G` sont vrais, et dans un autre où `∃x (x = x)` et `□¬G` le sont ; de même pour sa négation.
- (b) Soit un modèle daté du socle où `Ω`, un ensemble d'observations datées et `∃x (x = x)` sont vrais dans la situation désignée `s`. Il en existe un où ils sont vrais, où les thèses de (a) ont dans `s` les mêmes valeurs, et où `G` est vrai ; et un autre, de même, où `□¬G` est vrai.
- (c) Soit 𝒱 un ensemble d'énoncés dont la valeur ne dépend que de `s` : son domaine, ses extensions, ses instants, leur ordre, la présence, la durée, et ce que les noms désignent. Si 𝒱 et `∃x (x = x)` sont vrais dans `s` dans un modèle daté du socle, ils le sont dans un modèle daté du socle où aucun être n'est inévitable et où `□¬G` est vrai. Donc 𝒱 ne donne ni `G` ni l'existence d'un inévitable. Il existe en revanche de tels 𝒱 qui donnent `¬G` (T37 (a)).

Preuve. (a) Modèle. Les modèles 1 et 2 ont la même situation désignée ; les temps τ1, τ2, τ3 conviennent à l'un et à l'autre (L10). Valeurs :

| Temps | MC_t | MC_d | MC_v | MC_p | MC_c1 | MC_c2 | PI_n(dernier) | PI_s | PI_d |
|---|---|---|---|---|---|---|---|---|---|
| τ1 | vrai | vrai | faux | vrai | vrai | faux | faux | faux | faux |
| τ2 | faux | faux | faux | faux | faux | faux | vrai | vrai | vrai |
| τ3 | vrai | vrai | vrai | vrai | vrai | vrai | faux | faux | faux |

Chaque colonne contient un « vrai » et un « faux ». (b) Modèle. Vers `G` : ajouter, comme en T22 (construction α), un objet nouveau `g` au domaine de chaque situation, cause de rien, effet de rien, sans nom, hors du temps de chacune. FE, l'irréflexivité et la rigidité valent comme avant ; `Ω` reste vrai (L8) ; les instants, leur ordre, la présence et la durée ne changent pas, et les thèses de (a), comme les observations datées, ne portent que sur eux et sur les choses qui sont dans le temps. `g` est nécessaire (D2) : `G`. Vers `□¬G` : ajouter une situation vide, sans instant (construction β) ; `s` ne change pas ; `□¬G` (T10). (c) Modèle : la construction β laisse `s` entière, donc 𝒱 vrai ; aucun objet n'est dans le domaine vide, aucun n'est inévitable (D20), et `□¬G` (T10). Correction étendue (§1) pour « ne donne ni ».

Repose sur L8, L10, T6, T10, T22, §1, D1, D2, D20, D21 à D27, S, RC. Niveau : modèle.

Conséquences. Le socle, les observations et « le monde a commencé », en quelque sens que ce soit, ne donnent pas `G` ; ni « le passé est sans fin », `¬G`. L'écart de (c) est celui de T22 (d) : `G` porte sur toutes les situations possibles, et aucun énoncé sur la seule situation réelle n'y suffit ; `¬G` peut suivre d'un énoncé sur elle seule, parce qu'un être nécessaire y existerait sans cause. Cet écart n'est pas un argument pour `¬G` : les énoncés qui y mènent sont des hypothèses dont leurs tenants ont la charge. **Coûte à** qui tire `G` d'un commencement sans prémisse sur les autres situations ; **et à** qui tire `¬G` d'un passé sans fin.

## T32. Commencer, durer toujours et être contingent sont indépendants

Énoncé. Aucune des inférences suivantes n'est valide : (a) « `x` a commencé, donc `x` est contingent », sous D25 (1) comme (2) ; (b) « `x` est contingent, donc `x` a commencé », sous (1) comme (2) ; (c) « `x` est présent à tout instant, donc `x` est inévitable » ; (d) « `x` est inévitable, donc `x` est présent à tout instant » ; (e) « `x` est nécessaire, donc `x` est hors du temps ».

Preuve. Modèle. (a) Modèle 1 avec τ3 : `a` a commencé au sens (1) et au sens (2), et il est nécessaire. (b), (c) Modèle 2 avec τ2 : `a` est contingent, présent à tout instant, sans commencement sous (1) ni (2). (d) Modèle 1 avec τ3 : `a` est absent à l'instant `0`. (e) Modèle 1 avec τ1.

Repose sur L10, T6, D2, D3, D20, D22, D25. Niveau : modèle.

Conséquence. « Peut ne pas exister » (D3) porte sur les situations possibles, « n'a pas toujours existé » sur les instants d'une seule. Passer de l'un à l'autre demande une hypothèse : Cnt pour (a), Deb_c pour (b). **Coûte à** qui tire d'un commencement qu'une chose aurait pu ne pas être, pour en demander la cause ; **et à** qui tient que rien de ce qui est dans le temps ne peut être nécessaire. Cela n'affirme pas qu'un être nécessaire ait commencé : aucun énoncé du cadre ne l'exclut, c'est tout.

## T33. Les sens de « passé sans fin » et de « commencé »

Énoncé. Pour un temps non vide de `s` :

- (a) PI_d, vraie d'un instant, l'est de tous ; PI_d entraîne PI_s ; PI_s entraîne PI_n(t) pour tout `t` ; aucune réciproque ne vaut.
- (b) MC_t entraîne MC_d, non l'inverse. Si quelque chose est dans le temps, MC_t entraîne « MC_v ou MC_p ».
- (c) MC_c, sous (1) et (2) à la fois, est compatible avec PI_d et la négation de MC_t, de MC_v et de MC_p ; MC_v et MC_p sont chacune compatibles avec PI_d ; MC_t, avec la négation de MC_p ; MC_p, avec celle de MC_c1 et de MC_c2.
- (d) D25 (1) et D25 (2) sont indépendantes ; dans un temps où tout ensemble non vide d'instants a un premier terme, toute chose qui est dans le temps a commencé au sens (1).

Preuve. (a) RC. Soient `t < t′`. Pour `u < t`, `d(u, t′) = d(u, t) + d(t, t′)` : non bornées pour `t`, les durées le sont pour `t′`. Si elles sont non bornées pour `t′`, il y a des `u` tels que `d(u, t′)` dépasse `d(t, t′)` de toute quantité voulue ; un tel `u` est avant `t` (sinon `u = t` ou `t < u < t′`, et `d(u, t′) ≤ d(t, t′)`), et `d(u, t) = d(u, t′) - d(t, t′)`. PI_d entraîne PI_s : si le temps a un premier instant `t0`, `d(u, t) ≤ d(t0, t)` pour tout `u < t` (additivité, valeurs positives) ; les durées sont bornées ; contraposition. PI_s entraîne PI_n(t) : si les instants avant `t` sont en nombre fini, ou bien il n'y en a pas et `t` est le premier, ou bien l'un d'eux est le premier de tous (un ensemble fini, non vide et totalement ordonné a un premier terme). Réciproques, modèle : instants `1/n`, `n ≥ 1`, durée la différence : aucun premier, durées bornées par 1 ; PI_s sans PI_d. Le même temps avec l'instant `0` : une infinité d'instants avant `1`, un premier instant ; PI_n(1) sans PI_s.

(b) RC. MC_t et MC_d sont les négations de PI_s et de PI_d : (a), contraposée ; l'inverse tombe par le temps des `1/n`. Soit `t0` le premier instant : si une chose y est présente, MC_p ; sinon, `t0` précède tout instant où une chose est présente, MC_v.

(c) Modèle. Temps des entiers négatifs et de `0`. *MC_c sans MC_t, MC_v ni MC_p* : `s1` désignée de domaine {`c0`, `c1`, …}, `cn` présent au seul instant `-n`, `s2` vide : chaque `cn` a un premier instant et des instants antérieurs ; à chaque instant quelque chose est présent. *MC_v et MC_p avec PI_d* : `a`, seul, présent au seul instant `0`. *MC_t sans MC_p* : instants `0` et `1/n`, `a` présent à chaque `1/n`, absent à `0`. *MC_p sans MC_c* : mêmes instants, `a` présent à `0` seul, `b` présent à chaque `1/n` : `a` n'a pas d'instant antérieur, `b` n'a pas de premier instant.

(d) τ1 : (1) sans (2). Instants `0` et `1/n`, `a` présent à chaque `1/n` : (2) sans (1). Le reste est D25 (1) appliquée à l'ensemble des instants où la chose est présente.

Repose sur D21 (a), D22, D24 (valeur finie, additivité), D25, D26, D27, L10, RC. Niveau : RC, modèle.

Conséquence. « Chaque chose a commencé, donc le monde a commencé » est un glissement de quantificateur. « Il y a eu une infinité d'instants » n'est pas « il n'y a pas eu de premier instant », qui n'est pas « le passé a duré plus que toute durée ». **Coûte à** qui passe de l'un à l'autre, dans l'un ou l'autre camp.

## T34. Un passé sans fin est concevable, un commencement aussi ; deux arguments qui supposent ce qu'ils concluent

Énoncé.

- (a) PI_n, PI_s et PI_d jointes, et MC_t, MC_d et MC_p jointes, sont chacune concevables, au sens de D17 lu sur les modèles datés du socle : ni un passé sans fin ni un commencement ne contredit le socle et D21 à D27.
- (b) *Traversée.* Trav : « tout ensemble d'instants qui a un dernier terme a un premier terme ». Trav entraîne MC_t ; appliquée au seul ensemble formé d'un instant `t` et de son passé, elle équivaut à MC_t.
- (c) *Miroir.* Préd : « tout instant est précédé d'un instant ». Pour un temps non vide, Préd est PI_s.

Preuve. (a) Modèle 2 avec τ2 ; modèle 2 avec τ1 (table de T31). (b) RC. Soit `t` un instant, et `U` l'ensemble formé de `t` et des instants avant lui ; son dernier terme est `t`. S'il a un premier terme `u0`, tout instant est avant `t`, égal à `t` ou après, donc `u0` est le premier instant du temps : MC_t. Réciproquement, le premier instant du temps est avant `t` ou égal à `t`, donc le premier de `U`. Trav entière est plus forte que MC_t : dans le temps des `1/n` et de `0`, MC_t est vraie, et l'ensemble des `1/n` a un dernier terme sans premier. (c) D26.

Repose sur D17, D21 (a), D26, D27, L10, T6, T31, RC. Niveau : RC, modèle.

L'argument de la traversée : « si le passé était sans fin, il aurait fallu le parcourir en entier pour arriver à maintenant ; un parcours sans fin ne s'achève pas ; donc le passé a un début ». Dans τ2, chaque instant passé est à une durée finie de `0`, et chaque parcours d'un instant passé à `0` s'achève ; aucun instant n'est à une distance infinie. « Le parcours entier » suppose un point d'où il part ; exiger ce point, c'est Trav appliquée au passé, c'est-à-dire la conclusion. De « chaque étape du passé est à une distance finie » on ne tire ni « il y a une plus grande distance », ni sa négation. L'argument est valide si Trav est posée ; il n'établit rien de plus que Trav.

L'argument miroir : « avant tout instant, on peut demander ce qu'il y avait ; donc il n'y a pas de premier instant ». Qu'on puisse poser la question n'établit pas qu'un instant y réponde ; Préd, la prémisse requise, est la conclusion. Dans τ1, « rien n'existait avant `0` » veut dire « aucun instant ne précède `0` », non « il y a eu un instant où rien n'existait » (MC_v, fausse dans τ1).

Réponse à la seconde question du module. « Un passé infini est-il cohérent ? » : oui, si « cohérent » veut dire « sans contradiction avec le socle et les définitions du temps ». Cela n'établit pas qu'il soit possible (T6 : tout concevable n'est pas possible), ni qu'il ait eu lieu. Un commencement a exactement le même statut. **Coûte à** qui tient l'une des deux thèses pour contradictoire ; charge égale des deux côtés.

## T35. Aucun ensemble fini d'observations datées ne tranche le commencement

Énoncé. Soit un modèle daté du socle où un ensemble **fini** Θ d'observations datées, `Ω` et `∃x (x = x)` sont vrais dans `s`, dont le temps n'est pas vide et où une chose au moins est dans le temps. Pour chacune des thèses MC_t, MC_d, MC_v, MC_p, MC_c1, MC_c2, PI_s et PI_d, il existe un modèle daté du socle où Θ, `Ω` et `∃x (x = x)` sont vrais dans `s` et la thèse vraie, et un autre où elle est fausse. « Fini » est nécessaire.

Preuve. Modèle.

*Raccourcir.* Choisir un ensemble fini `F` d'instants de `s` où une chose est présente : pour chaque chose nommée dans Θ et dans le temps, un instant où elle l'est ; pour chaque énoncé vrai de la forme `Avec`, `Dur_q` ou `¬Avant` entre choses du temps, les instants qui en témoignent (un, ou deux) ; si rien n'est encore choisi, un instant où une chose est présente. Restreindre à `F` les instants, l'ordre, la présence et la durée. Les énoncés `Avec`, `Dur_q` et `¬Avant` gardent leurs témoins ; `Avant`, `¬Avec` et `¬Dur_q` disent quelque chose de toutes les présences, et le gardent quand on en retire ; une chose nommée hors du temps le reste, une chose nommée dans le temps y reste. `Ω` ne change pas (L10). Le temps est fini, et quelque chose est présent à chaque instant : MC_t, MC_d, MC_p, MC_c1 vraies ; MC_v, PI_s, PI_d fausses ; MC_c2 fausse (ce qui est présent au premier instant n'a pas d'instant antérieur). Ajouter avant `F` un instant où rien n'est présent, à la durée 1 du premier : MC_v et MC_c2 vraies.

*Allonger.* Si PI_d n'est pas déjà vraie dans `s`, soit `t*` un instant et `B` un majorant des `d(u, t*)`, `u < t*`. Ajouter avant tous les autres des instants `u(n)`, `n ≥ 1`, `u(n+1)` avant `u(n)`, avec `d(u(n), u(m)) = n - m` pour `m < n`, et `d(u(n), t) = n + B + e(t)`, où `e(t)` vaut `d(t*, t)` après `t*`, `0` en `t*`, `-d(t, t*)` avant. Ces durées sont positives (`B ≥ d(t, t*)`, `n ≥ 1`) et additives. Rien de ce qui est nommé n'y est présent : Θ ne change pas. PI_d et PI_s vraies, MC_t et MC_d fausses. Ajouter au seul domaine de `s` un objet nouveau sans nom, cause et effet de rien, présent à tout instant : `Ω` reste vrai (L8), FE, l'irréflexivité et la rigidité valent ; MC_p, MC_v, MC_c1 et MC_c2 sont fausses. (Si PI_d est déjà vraie, ajouter ce seul objet.)

*« Fini » est nécessaire.* L'ensemble infini formé de `Avant(b, c)` et des `Dur_n(a(n), b)`, `n ≥ 1`, donne PI_d : soit `t` un instant de `c` ; pour chaque `n`, un instant de `a(n)` précède de `n` un instant de `b`, qui précède `t` ; la durée jusqu'à `t` dépasse `n`. Il est vrai dans un modèle : entiers jusqu'à `1`, `a(n)` à `-n`, `b` à `0`, `c` à `1`. (Sans `Avant(b, c)`, les présences de `b` pourraient s'étendre sans borne vers l'avenir.)

Repose sur L8, L10, D22 à D27, §1, RC. Niveau : modèle.

Conséquences. Une observation datée peut établir, sous réserve (AO), que le passé a duré au moins `q` ; aucune n'établit qu'il n'a pas duré davantage. « Le monde a tel âge » demande, en plus des observations, un universel (O) qui prolonge ce qui est observé à ce qui ne l'est pas : c'est une hypothèse (contrainte 8), et sa source est à donner (contrainte 1) ; le dépôt n'en contient aucune, et M3 n'en emploie aucune. **Coûte à** qui tient le commencement, ou le passé sans fin, pour un fait d'observation.

## L11. La finitude donne (b), sous Acyc, et ne borne pas le passé

Fin : le domaine d'une situation est fini ([hypothèses](hypotheses.md)). Énoncé.

- (a) Fin dans `s` et Acyc entraînent (b) dans `s`. Sans Acyc, non.
- (b) Sous D21 (a), Fin dans toute situation est compatible avec PI_d.
- (c) Sous D21 (b), où les instants de `s` existent dans `s`, Fin dans `s` exclut PI_n(t) pour tout `t`, donc PI_s et PI_d.

Preuve. (a) RC. Une suite infinie `x0, x1, …` où chaque terme dépend du suivant dans `s` : chaque `x(n+1)` est cause de l'existence de `xn` (T12 (e)), donc chaque `xn` existe dans `s` (FE). Le domaine étant fini, un même objet revient, `xi = xj`, `i < j` ; si `j = i + 1`, une chose est cause d'elle-même, contre D4 ; sinon, un cycle, contre Acyc. Aucune suite n'est infinie ; une suite qu'on ne peut plus prolonger a donc un dernier terme, qui ne dépend de rien dans `s`. Sans Acyc, modèle : `s1` de domaine {`a`, `b`}, chacun cause de l'existence de l'autre. (b) Modèle 2 avec τ2. (c) RC : les instants avant `t` sont en nombre fini ; T33 (a), contraposée.

Repose sur Fin, Acyc (prémisse de (a)), FE, D4, D19, T12 (e), D21, D26, T33, RC. Niveau : RC, modèle. Statut de (a) : DÉMONTRÉ SOUS HYPOTHÈSES Fin, Acyc.

Conséquence. « Rien n'est infini » ne décide du passé que si les instants comptent parmi ce qui existe : le choix entre D21 (a) et (b) déplace ici un résultat. M2 l'avait noté pour les causes ([m2-bilan](../m2/bilan.md), décision 8). (a) sert `G` par (b) ; en sens contraire, dans une situation non vide, U0 et Acyc rendent Fin fausse (une suite de causes présentes s'y prolonge toujours). **Coûte à** qui tient U0 : Acyc lui impose une infinité de choses.

## T36. Régression des causes et passé

Énoncé.

- (a) (b) et le commencement sont indépendants : MC_t, MC_d, MC_p et MC_c1 sont compatibles avec la négation de (b) ; (b) l'est avec PI_d.
- (b) Même si chaque cause est présente avant son effet, un commencement n'exclut pas une régression infinie : Préc, MC_t, MC_d, Pr_c, Pc et E1 sont compatibles avec la négation de (b) et `□¬G`.
- (c) Préc_ε et MC_d dans `s` entraînent (b) dans `s`.
- (d) E1, et dans `r` Pr_c, Préc_ε et MC_d, entraînent qu'un inévitable existe dans `r` sans y avoir de cause ; avec, de plus, Pc dans toute situation et Pn_i, `G`.
- (e) E1, et dans `r` U0 et Préc_ε, entraînent PI_d dans `r`, et `□¬G`.

Préc : une cause, si elle et son effet sont dans le temps, est présente à un instant qui précède tous ceux de l'effet. Préc_ε : cause et effet sont dans le temps, et la cause est présente à un instant qui précède tous ceux de l'effet d'une durée d'au moins `ε`, `ε` étant un même nombre positif pour toutes les causes ([hypothèses](hypotheses.md)).

Preuve. (a) Modèle. `s1` désignée de domaine {`c1`, `c2`, …}, `c(n+1)` cause de l'existence de `cn` ; `s2` vide. FE vaut, l'irréflexivité aussi, Acyc aussi (les indices croissent) ; (b) est fausse. Un seul instant, où tous sont présents : MC_t, MC_d, MC_p, MC_c1. Second cas : modèle 2 avec τ2, sans cause.

(b) Modèle. Même modèle ; instants `0` et `1/n`, durée la différence ; `cn` présent au seul instant `1/n`. `1/(n+1)` est avant `1/n` : Préc. Le premier instant est `0`, les durées sont bornées : MC_t, MC_d. Chaque `cn` a une cause, qui existe dans `s1` : Pr_c, Pc. `s2` est vide : `□¬G` (T10).

(c) RC. Supposons une suite infinie `x0, x1, …`, chaque `x(n+1)` cause de l'existence de `xn` dans `s`. Pour chaque `n ≥ 1`, Préc_ε donne un instant `un` où `xn` est présent et qui précède d'au moins `ε` tous ceux de `x(n-1)`. Pour `n ≥ 2`, `x(n-1)` est présent à `u(n-1)`, donc `d(un, u(n-1)) ≥ ε`. Par additivité, `d(un, u1) ≥ (n - 1)ε` : les durées avant `u1` ne sont pas bornées, PI_d, contre MC_d. Aucune suite n'est donc infinie, ni ne suit un cycle, qui en donnerait une ; toute suite qu'on ne peut plus prolonger s'arrête sur une chose qui ne dépend de rien dans `s`.

(d) RC. (b) dans `r` par (c) ; Pc dans `r`, une cause présente à un instant de `r` existant dans `r` (D22) ; E1 et Pr_c : L7 et T26 (c). Pour `G`, L7, étape 5. Si `r` n'a pas de temps, Préc_ε y exclut toute cause : la chose que donne E1 y existe sans cause, et Pr_c en fait un inévitable.

(e) RC. Par E1, une chose existe dans `r` ; par U0, elle a dans `r` une cause qui y existe, et de même sans fin : une suite infinie. Le calcul de (c) donne PI_d. U0 donne `□¬G` (T22 (d)). Les prémisses sont compatibles : `s1` de domaine {`c0`, `c1`, …}, `cn` présent à l'instant `-n`, `c(n+1)` cause de l'existence de `cn`, `s2` vide, `ε = 1`.

Repose sur le principe de choix successifs que M2 laisse ouvert ([m2-bilan](../m2/bilan.md), « État ») pour (c) à (e) (un instant choisi à chaque terme ; en (e), une cause de plus), L7, T10, T12 (e), T22 (d), T26 (c), FE, D4, D19, D22, D24, D26, D27, L10, RC ; (c) à (e) sur leurs hypothèses et, pour (d) et (e), E1. Niveau : RC, modèle. Statut : (a), (b) DÉMONTRÉ ; (c) DÉMONTRÉ SOUS HYPOTHÈSES Préc_ε, MC_d ; (d) DÉMONTRÉ SOUS HYPOTHÈSES Pr_c, Préc_ε, MC_d (et Pn_i, Pc pour `G`), établi avec observation ; (e) DÉMONTRÉ SOUS HYPOTHÈSES U0, Préc_ε, établi avec observation.

Conséquences. Une régression infinie de causes n'est pas un passé infini : elle peut tenir en un instant ou en une durée bornée. Le passage demande un délai minimal, commun à toutes les causes. Avec lui, un commencement (MC_d) donne ce que (b) donne : dans `r`, une chose existe sans cause ; il ne dit pas de quelle classe elle est. Pr_c en fait un inévitable, Pr_i un contingent (T26 (c)). **Coûte à** qui tient U0 et Préc_ε : un passé de durée non bornée lui est imposé ; **à** qui tient `G` par (d) : Préc_ε exclut qu'une cause soit hors du temps ou en même temps que son effet, donc qu'un être nécessaire soit cause sans être dans le temps.

## T37. « Tout ce qui commence a une cause »

Com_i : dans toute situation, toute chose qui a commencé au sens D25 (i) a une cause dans cette situation. Deb_i : toute chose qui existe a commencé au sens (i). Deb_c,i : tout contingent qui existe a commencé au sens (i). Énoncé, `i` valant 1 ou 2, le même dans chaque ligne :

- (a) Com_i et Deb_i dans une même situation entraînent `□¬G`.
- (b) Com_i et Deb_c,i dans `s` entraînent Pr_c dans `s` ; avec E1, et Pc et (b) dans `r`, un inévitable existe sans cause dans `r` ; avec, de plus, Pc partout et Pn_i, `G`.
- (c) Dans `r`, Com_i, MC_ci, Pc, (b), Préc et E1 n'entraînent pas qu'un inévitable existe ; y joindre d'autres prémisses sur la seule situation réelle, compatibles avec elles, n'y change rien.
- (d) Dans `r`, E1, Com_i, MC_ci, Pc et (b) entraînent qu'une chose existe sans cause et hors du temps.
- (e) `G` et Com_i entraînent que, dans aucune situation, aucun être nécessaire n'a commencé au sens (i) : il y est hors du temps, ou dans le temps sans avoir commencé ; hors du temps si `i = 1` et si tout ensemble non vide d'instants y a un premier terme.
- (f) Com_1, Préc, Pc et MC_p entraînent que toute chose présente au premier instant où une chose l'est a une cause hors du temps ; Com_1, Préc_f et MC_p se contredisent. Com_2, elle, est compatible avec Préc, MC_p et une relation de cause vide.

Preuve. (a) RC. Si `G` était vrai dans cette situation `s`, un être nécessaire y existerait (D1) ; il y aurait commencé (Deb_i), donc y aurait une cause (Com_i), dont il dépendrait (D19), contre D2. Donc `¬G` dans `s`, et `□¬G` (T3d). Prémisses compatibles : le modèle de T36 (e), où chaque `cn` a commencé aux deux sens et a une cause.

(b) RC. Un contingent qui existe dans `s` a commencé (Deb_c,i), donc a une cause (Com_i) : Pr_c dans `s`. Le reste est L7 et T26 (c). Prémisses compatibles avec `G` : `r` de domaine {`g`, `c`}, `s2` de domaine {`g`}, `g` cause de l'existence de `c` dans `r` ; `r` a les instants `0` et `1`, `c` est présent à `1`, `g` est hors du temps.

(c) Modèle. `r` de domaine {`w`, `c`}, `s2` vide ; `w` cause de l'existence de `c` ; instants `0` et `1`, `c` présent à `1`, `w` hors du temps. Com_1, Com_2, MC_c1, MC_c2, Pc, (b), Préc et E1 sont vrais ; aucun inévitable. La seconde partie est T31 (c).

(d) RC. Par E1, Pc et (b), une chose `z` existe dans `r` sans y avoir de cause (T26 (c), étapes 1 à 3). Par Com_i, contraposée, `z` n'a pas commencé ; par MC_ci, `z` n'est pas dans le temps : il est hors du temps (D22).

(e) RC. Un être nécessaire n'a de cause dans aucune situation (D2, D19) ; Com_i, contraposée. Si tout ensemble non vide d'instants a un premier terme, toute chose du temps a commencé au sens (1) (T33 (d)).

(f) RC. Soit `t0` l'instant de MC_p et `x` présent à `t0` ; `x` n'est présent à aucun instant antérieur : il a commencé au sens (1). Com_1 lui donne une cause `y`. Si `y` est dans le temps, Préc le veut présent avant `t0`, contre MC_p ; `y` n'est donc pas dans le temps, et, existant dans la situation (Pc), il est hors du temps. Sous Préc_f, `y` est dans le temps : contradiction. Com_2 : modèle 2 avec τ1.

Repose sur L7, T3d, T26 (c), T31 (c), T33 (d), D2, D3, D4, D19, D20, D22, D25, D27, RC ; D1 ; (b) et (d) sur E1, Pc et (b) ; (f) sur Pc. Niveau : RC, modèle. Statut : (c) DÉMONTRÉ ; les autres DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (b), pour l'inévitable, et (d), établis avec observation.

Conséquences.

- L'argument « tout ce qui commence a une cause ; le monde a commencé ; donc le monde a une cause » prend le monde pour une chose (M4). Lu chose par chose, il donne (d) : une chose sans cause et hors du temps, dont rien ne dit qu'elle soit inévitable (c). Pour atteindre un inévitable, il faut Deb_c, qui avec Com donne Pr_c : la route est alors celle de L7, et le commencement du monde n'y sert plus.
- La route miroir, « tout ce qui commence a une cause ; toute chose a commencé ; donc rien n'est sans cause », atteint `□¬G` en deux prémisses (a). Sa prémisse forte est Deb, qui exclut par elle-même toute chose hors du temps et toute chose sans commencement.
- Deb_c et Deb se séparent comme Pr_c et Pr (T25) : la première porte sur les contingents et sert `G` ; la seconde ajoute les inévitables, et cette part seule sert `¬G`.
- **Coûte à** qui tient `G` et Com : son être nécessaire n'a jamais commencé, et (d) lui donne une chose hors du temps sans la dire nécessaire. **Coûte à** qui tient `¬G`, Com_1, Préc et un premier instant occupé : une cause hors du temps. L'un et l'autre peuvent nier Com ; le coût de sa négation est dans [hypothèses](hypotheses.md).

## T38. Une cause passée ne réfute pas Pc

Énoncé. Sous D8 (a) :

- (a) `Cause(a, b)`, `Avant(a, b)` et Pc sont compatibles : une cause qui a cessé d'être présente existe dans la situation.
- (b) T24 (a) reste vrai : `Cause(a, b)` et `¬E(a)` rendent Pc fausse. Mais `¬E(a)` dit « `a` n'est présent à aucun instant et n'est pas hors du temps » ; aucun ensemble fini de constats d'absence `¬Avec(a, e)`, joint à `Cause(a, b)`, ne rend Pc fausse, `a` n'étant relié à aucun des `e` ni à `b` par une identité observée.
- (c) Pc_m, « une cause est présente à chaque instant où l'est son effet, ou hors du temps », se réfute par `Cause(a, b)` et `Avant(a, b)`.
- (d) Sous D8 (b), la même histoire, `a` présent puis absent et `b` présent après lui, rend fausses, à l'instant où `b` est présent sans `a`, Pc et (b_s).

Preuve. (a) Modèle : `r` de domaine {`a`, `b`}, `s2` vide, `a` cause de l'existence de `b` ; instants `0` et `1`, `a` présent à `0`, `b` à `1`. (b) T24 (a) ne contient aucun terme de temps (L10). Pour les constats d'absence, modèle : le précédent, avec des objets `e1`, …, `en` de plus, cause et effet de rien, présents à `1`. (c) RC : `Avant(a, b)` place `a` dans le temps et absent à tout instant de `b`, qui en a au moins un (D23). (d) RC : à cet instant, sous D8 (b), `b` existe, `a` n'existe pas et en est la seule cause : Pc est fausse ; `b` y dépend d'une chose et d'aucune qui existe, contre le lemme de T27, donc (b_s) est fausse.

Repose sur T24, T27 (lemme), L10, D8 (deux lectures du complément), D22, D23, RC. Niveau : RC, modèle.

Conséquence. La question que M2 transmet a sa réponse : « temps » défini selon D8 (a), une cause passée rend `¬E(a)` faux, et l'observation d'une cause disparue n'atteint plus Pc. Signalé : cela **sert `G`**, en soustrayant à une épreuve courante une hypothèse dont dépendent L7 et L4 ; en contrepartie, Pc dit moins : elle ne dit plus que la cause est là quand l'effet y est. Qui voulait dire cela tient Pc_m, et l'expose. **Coûte à** qui emploie Pc pour conclure que ce dont dépend une chose l'accompagne maintenant : de L7, on ne tire pas que l'inévitable est présent aujourd'hui ; un inévitable existe dans `r`, à quelque instant ou hors du temps (T32 (d)).

## T39. L'ordre du temps et l'ordre de la cause

Énoncé.

- (a) Sous Préc, aucun cycle de cause ne se forme entre des choses qui sont dans le temps ; sous Préc_f (Préc, cause et effet étant dans le temps), Acyc vaut.
- (b) La réciproque est fausse ; et « aucune cause n'est postérieure à son effet » (Ant : jamais `Cause(y, x)` et `Avant(x, y)`) n'exclut pas un cycle.
- (c) Ni `Avant(y, x)` n'entraîne `Cause(y, x)`, ni `Cause(y, x)` n'entraîne la négation de `Avant(x, y)`.

Preuve. (a) RC. Soit un cycle `z0, z1, …, zn = z0`, `n ≥ 2`, chaque `z(i+1)` cause de l'existence de `zi`, tous dans le temps. Préc donne `u1`, instant de `z1`, avant tous ceux de `z0` ; puis `u2`, instant de `z2`, avant tous ceux de `z1`, donc avant `u1` ; et ainsi jusqu'à `un`, instant de `zn = z0`, avant `u1` ou égal à lui, donc avant tous les instants de `z0`, dont lui-même : contre l'irréflexivité de l'ordre. (b) Modèle : `a` cause de l'existence de `b`, tous deux à l'unique instant `0` : Acyc vraie, Préc fausse ; `a` et `b` chacun cause de l'existence de l'autre, à l'unique instant `0` : Ant vraie, Acyc fausse. (c) Modèle : `a` à `0`, `b` à `1`, sans cause ; le même, avec `b` cause de l'existence de `a`.

Repose sur D4, D21 (a), D22, D23, FE, RC. Niveau : RC, modèle. Statut de (a) : DÉMONTRÉ SOUS HYPOTHÈSE Préc (Préc_f pour Acyc).

Conséquences. Des causes qui se maintiennent l'une l'autre au même instant ne sont exclues ni par le socle, ni par l'ordre du temps, tant que Préc n'est pas posée. Acyc peut se tirer d'une hypothèse sur le temps, au prix d'une hypothèse plus forte qu'elle : Préc_f exclut aussi les causes simultanées et les causes hors du temps. L'utilisateur voulait Acyc sans le temps ; ce résultat ne change ni son statut ni sa provenance. La succession n'est pas une dépendance (c) : un passé sans fin n'est pas une suite de causes qui se prolonge. **Coûte à** qui tire du temps l'ordre des causes, ou l'inverse.

## Contrôle mécanique

Contrôle du formalisateur, borné, sur un script de travail non versé, à refaire par le vérificateur : modèles à deux situations, jusqu'à trois objets et trois instants (deux objets pour ce qui emploie `G`), 327 956 modèles, (b) y étant remplacée par l'absence de cycle. Aucun contre-exemple à T37 (a), (b), (d), (e), à T37 (f) sous ses deux formes, à T39 (a), aux conséquences de Cnt ([hypothèses](hypotheses.md)). Deux mutants de T37 (f), sans Pc et sans Préc, ont chacun des contre-exemples ; les autres lignes n'ont pas de mutant. L11, T35, T36 et T38 n'ont pas été contrôlés. Un contrôle borné n'est pas une preuve. Sur ces modèles, un cas de (a) demande un cycle ou une cause absente du domaine ; son témoin sans l'un ni l'autre est infini.

**Contrôlable par énumération de modèles datés finis** : L10 (valeurs avant et après datation) ; T31 (table, constructions α et β, sur des temps finis) ; T32 (a), (d), (e), (b) au sens (2), et (c) avec τ1 ; T33 (d), sens (1) sans (2), et seconde partie de (b) ; L11 (a) ; T36 (c), sous la seule forme « aucun cycle » ; T37 (a) à (f) ; T38 ; T39 ; le raccourcissement de T35.

**Échappe au fini** : tout temps sans premier instant (τ2, T32 (b) au sens (1), T33, T34 (a), l'allongement de T35) ; les temps `1/n` (T33, T34 (b), T36 (b)) ; les régressions infinies de causes (T36 (a), (b), (e), témoin de T37 (a) sans cycle) ; PI_d et l'argument d'additivité de T36 (c) ; la généralité en `Ω`, en 𝒱 et en Θ. Un temps fini rend MC_t, MC_d et MC_c1 vraies d'office : tout contrôle fini d'une implication dont elles sont prémisses ne les éprouve pas.
