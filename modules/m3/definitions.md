---
title: "Question de Dieu : M3, définitions proposées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, definitions]
status: draft
updated: 2026-12-23
---

# Définitions proposées en M3

Aucune n'est admise. Quand un terme a plusieurs définitions candidates, toutes sont écrites, avec ce qu'elles donnent, leurs coûts et le camp qu'elles servent. Celles que les [résultats](resultats.md) emploient sont retenues à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), décisions M3-1 à M3-4), en l'absence de l'utilisateur, à ratifier par lui :

- D21 (a), les instants du langage d'analyse, comme instrument (M3-1) ;
- D23 et D24, relations définies dans le langage d'analyse, sans statut d'observation (M3-1 bis, option (ii)) ;
- D8 (a), sous la forme écrite en D22 (M3-2) ;
- D25, les deux sens, toujours indicés (M3-3) ;
- D26 et D27, noms séparés, aucun n'étant « le » sens du mot (M3-4).

« Sert un camp » a le sens (r), défini dans [hypothèses](hypotheses.md) (M3-8). Numérotation à la suite du [registre](../../socle/registre.md) (D20).

## Instrument d'analyse : le modèle daté

Un **modèle daté** est un modèle ([cadre](../../socle/cadre/1-notation.md), §1) où chaque situation `s` reçoit en plus :

- un ensemble `I(s)`, dont les éléments sont appelés **instants** de `s` ; il peut être vide ;
- un ordre strict total `<` sur `I(s)` : aucun instant n'est avant lui-même ; si `t < u` et `u < v`, alors `t < v` ; de deux instants distincts, l'un est avant l'autre ;
- une relation de **présence** `P(s)` entre des objets du domaine de `s` et des instants de `s` : un objet n'est présent qu'à des instants d'une situation où il existe ;
- là où un résultat le dit, une durée (D24), nommée, la même dans tout l'énoncé.

Un **modèle daté du socle** est un modèle daté dont le modèle, sans les instants, est un modèle du socle. Rien n'est exigé entre la relation de cause et l'ordre des instants : c'est la première limite de « produire » (« il n'implique aucun ordre de temps », [cadre](../../socle/cadre/4-termes-premiers.md), §4). Rien n'est exigé non plus d'une situation à l'autre : leurs instants ne sont pas comparés.

C'est un moyen de tester un raisonnement, comme le modèle (§1) : il ne dit pas ce qu'est le temps, et n'affirme l'existence d'aucun instant. Dans un modèle, les instants sont les éléments d'un ensemble, que l'axiome du langage d'analyse couvre. **Si tu refuses cet instrument**, « commencer » et « passé infini » n'ont plus de contre-modèle écrit, et aucune inférence qui les emploie ne se teste : coût épistémique, commun aux deux camps. L'instrument **ne sert ni G ni ¬G** (L10, T31).

Un énoncé est **interne à** `s` s'il a la même valeur dans deux modèles datés quelconques qui ont la même partie `s` : domaine, extensions, instants, ordre, présence, durée, désignations des noms. Liste et emploi : [résultats](resultats.md), avant T31.

## D21. Temps d'une situation

Quatre candidates ; (a) est retenue à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-1), comme instrument : elle ne dit rien de la situation réelle.

**D21 (a), des instants du langage d'analyse.** Le temps d'une situation `s` est un ensemble non vide d'instants, totalement ordonné par « avant », avec la présence de choses à ces instants. « Instant », « avant » et « présent à » sont des termes premiers ; les instants ne comptent pas parmi ce qui existe. Une situation peut n'avoir aucun temps.

- Employée comme instrument, dans un modèle, elle ne demande rien de plus. Dite de la situation réelle, elle demande une extension de l'axiome du langage d'analyse (§1), dont la liste ne comprend pas les instants : quantifier sur les instants et les durées de la situation réelle n'affirme pas qu'ils existent. C'est une hypothèse, hors du socle tant que l'utilisateur ne l'a pas admise ([prémisses](premisses.md), ligne 13) ; que la situation réelle ait un temps en est une autre (HTr, [hypothèses](hypotheses.md)).
- Coût de l'acceptation : trois termes premiers et une extension d'axiome ; le langage objet ne dit rien du temps sans un prédicat de plus (D23) ; un ordre total est posé, si bien que deux instants sans ordre entre eux sont exclus par la définition.
- **Si tu la nies**, tu prends l'une des trois autres, ou tu laisses « temps » non défini, et les deux questions de M3 ne se posent plus dans le cadre. Aucune contradiction ; coût épistémique.
- Camp : aucun (L10, T31).

**D21 (b), des instants qui existent.** Même structure, mais les instants de `s` sont des choses du domaine de `s` (D8).

- Aucune extension d'axiome. Coût de l'acceptation : les instants de la situation réelle font partie du monde (D7) ; tout instant contingent qui existe tombe sous Pr_c ; un instant qui existerait dans toute situation serait inévitable (D20), et nécessaire s'il ne dépendait de rien (D2) ; Fin borne alors le passé (L11 (c)).
- Deux variantes, selon qu'un instant est ou non présent à un instant.
  - (b1) Un instant n'est présent à aucun instant. Alors, dans toute situation qui a un temps, HT0 et Deb_i sont fausses, Ct l'est si un instant y est contingent, T37 (a) n'a plus d'application, et la chose hors du temps de T37 (d) peut être un instant.
  - (b2) Un instant est présent à lui seul. Alors MC_v est fausse, MC_p équivaut à MC_t, et Com_1 demande une cause à chaque instant.
- **Si tu la nies**, tu poses que rien de ce qui existe n'est un instant : la charge en revient à qui l'affirme (contrainte 7). Aucune contradiction ; coût métaphysique : un ordre du monde dont les termes n'existent pas.
- Camp : elle ouvre une route vers `G`, de même forme que Abs, avec la prémisse « un instant existe dans toute situation et n'y dépend de rien », sans entraîner cette prémisse (modèle 2 de T6, avec un instant contingent). À part : (b1) ferme une route vers `¬G`, celle de HT0 et de Deb_i. Signalé dans les deux sens.

**D21 (c), une relation entre choses.** Aucun instant. « Avant » est une relation du langage objet entre choses, `Avant(x, y)`, irréflexive et transitive.

- Se rapproche de ce qui s'observe : `Avant(a, b)` est un énoncé atomique. Coût de l'acceptation : le §1 est à étendre (une relation de plus dans les modèles) ; « premier instant », « durée » et l'infinité du passé se disent par les choses ou ne se disent pas : T33, T34, T36 et une part de T35 sont à reprendre ; un temps où rien n'est présent ne se dit pas.
- Elle est plus faible que ce que donnent les instants. Tirée d'instants (D23), `Avant` vérifie de plus : si `Avant(a, b)` et `Avant(c, d)`, alors `Avant(a, d)` ou `Avant(c, b)`. Preuve : sinon, un instant de `d` ne suit pas un instant de `a`, un instant de `b` ne suit pas un instant de `c` ; comme celui de `a` précède celui de `b` et celui de `c` celui de `d`, on aurait `t(a) < t(b) ≤ t(c) < t(d) ≤ t(a)`, contre l'irréflexivité. La relation posée seule ne le vérifie pas toujours : quatre choses, `Avant(a, b)`, `Avant(c, d)` et rien d'autre.
- **Si tu la nies**, voir (a) et (b). Aucune contradiction ; coût épistémique.
- Camp : aucun (la preuve de T31 vaut pour toute relation entre choses que l'on ajoute aux modèles sans contrainte).

**D21 (d), un ordre tiré de la cause.** `y` est avant `x` si `y` est cause de l'existence de `x` par une suite finie d'au moins une cause.

- Aucun terme premier nouveau. Coût de l'acceptation : la relation n'est irréflexive que sous Acyc, hypothèse signalée hors du socle ; elle n'est pas totale : deux choses sans lien de cause n'ont pas d'ordre ; elle contredit la première limite de « produire », que l'utilisateur a admise ([journal](../../methode/journal.md), « produire ») ; « le monde a commencé » et « le passé est sans fin » deviendraient, par définition, des thèses sur (b) : la question de M3 serait tranchée par le vocabulaire, et T36 montre que les deux questions sont distinctes.
- **Si tu la nies**, tu gardes la première limite de « produire ». Aucune contradiction, et aucun coût propre.
- Camp : signalé, du côté de `G` : elle demande Acyc, qui sert `G` avec Fin et les prémisses de L7, et elle fait de (b) la définition d'un passé qui a un début. M2 l'avait écrit : l'ordre de la cause par une suite « n'est pas un ordre de temps » ([m2-definitions](../m2/definitions.md)).

Dans la suite, les énoncés sont écrits avec des instants, sous D21 (a) et D8 (a). Ne sont pas établis sous D21 (b) : L10, T31, T35, et les témoins de T33 (c), de T36, de T37 et de T40 à T44, le domaine y recevant des choses de plus. T33 (a), T34 (b) et T36 (c) à (e), comme implications, y valent ; le témoin de T36 (e) tombe sous (b1). L11 (c) y vaut.

## D22. Être présent à un instant, être dans le temps, être hors du temps

Dans `s` : `x` est **présent à** `t` si `(x, t)` est dans `P(s)`. `x` est **dans le temps** de `s` si `x` existe dans `s` et est présent à au moins un instant ; `x` est **hors du temps** de `s` si `x` existe dans `s` et n'est présent à aucun.

« Présent à `t` » n'est pas « exister » : un seul sens d'exister, D8 (contrainte 5). « Hors du temps » ne veut dire ni « avant le temps », ni « à tout instant » : une chose présente à tout instant est dans le temps. La définition n'affirme pas qu'une chose hors du temps existe.

« Hors du temps », sans situation nommée, est incomplet : une chose peut être hors du temps d'une situation et dans le temps d'une autre (T32 (i)). La définition laisse ouverts les deux cas et **ne sert ni G ni ¬G**. « Rien n'existe hors du temps » n'est pas une règle de vocabulaire mais une hypothèse, HT0, avec son paragraphe de refus ([hypothèses](hypotheses.md)).

**Complément de D8.** Le cadre l'annonce : « Quand M3 définira « temps », il ajoutera que, si la situation réelle comporte un temps, D8 compte ce qui a existé et ce qui existera » ([cadre](../../socle/cadre/4-definitions.md), D8). Deux lectures ; (a) est retenue à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-2).

- **D8 (a)** : dans une situation `s` qui a un temps, tout ce qui est présent à un instant de `s`, quel qu'il soit, existe dans `s` ; une chose peut exister dans `s` sans être présente à aucun instant. Provenance : pour le passé et le futur, l'utilisateur, « tout ce qui existe, a existé ou existera si on est dans le temps ; hors du temps, tout ce qui existe » ([journal](../../methode/journal.md), D7) ; pour le sens unique, le formalisateur : ces mots se lisent aussi de la situation, ce qui donnerait HT0 dans toute situation qui a un temps. Question portée à l'utilisateur (M3-2). C'est la lecture du modèle daté.
- **D8 (b)** : le domaine ne comprend que ce qui est présent à l'instant considéré, et ce qui est hors du temps. « Exister » varie alors d'un instant à l'autre d'une même situation. Seraient à dater : D7, D8, D20, FE, Ac, E1.

D8 (a) ne va que dans un sens, de la présence à l'existence. « Une chose existe hors du temps » et « rien n'existe hors du temps » sont deux thèses ; chacune est à la charge de qui l'affirme (contrainte 7).

**Si tu nies D8 (a)**, une chose passée n'existe pas dans la situation où elle a eu lieu, et une cause disparue rend Pc et (b_s) fausses (T38 (d)). Aucune contradiction ; coût épistémique, les définitions et axiomes ci-dessus étant à dater. **Accepter D8 (a) coûte aussi** :

- « `a` n'existe pas » dit désormais « à aucun instant, ni hors du temps », ce qu'aucun ensemble d'absences datées ne donne (T38 (b)) ;
- un être nécessaire peut n'être plus présent alors que `G` est vrai ;
- une cause postérieure à son effet ne réfute pas Pc ;
- un changement de propriété ne s'observe pas (coût déclaré, retenu à titre provisoire : M3-1 ter, option (i)). `F(a)` et `¬F(a)`, reproduits, se retirent l'un l'autre (AO, clause (2)), parce que le §1 fixe une extension par situation ; ce coût n'est pas propre à (a). Deux propriétés différentes, ou deux valeurs mesurées, se gardent ensemble ; la loi qui les exclut se retire, et leur ordre n'est pas dit. Un changement de présence ne donne aucun couple d'énoncés contraires ; si M3-1 bis passe à (i), alors il reste observable.

Effets de D8 (b) : elle ferme L7 là où un effet survit à une de ses causes ; elle ferme T27, vers `G`, et la route de U0, vers `¬G`, là où un effet survit à toutes ses causes ; elle laisse la route de Pr. Elle a deux formes, à séparer. Si l'on date chaque énoncé, aucune route nouvelle n'est trouvée. Si chaque instant est pris pour une situation possible, Cnt_2 et Perm deviennent vraies par définition, et Deb_2 donne `□¬G` (T44, route n11).

Camp. D8 (a) : aucun au sens (r). À part, des deux côtés : elle ôte une épreuve à Pc, prémisse de routes vers `G` ; elle laisse ouverte la route de U0 vers `¬G`. D8 (b), première forme : aucun ; seconde forme : sert `¬G` avec Deb_2.

## D23. Avant et avec, entre choses

Dans `s`, pour `x` et `y` dans le temps de `s` :

- `Avant(x, y)` : chaque instant où `x` est présent est avant chaque instant où `y` l'est ;
- `Avec(x, y)` : `x` et `y` sont présents à un même instant.

Hors de ce cas (l'un des deux n'est pas dans le temps de `s`), les deux sont faux. Deux choses peuvent n'être ni avec ni avant l'une l'autre, dans aucun sens : l'une absente entre deux présences de l'autre.

Le **passé** d'un instant `t` est l'ensemble des instants avant `t`. Un instant est **occupé** si une chose y est présente. « Maintenant », dans un énoncé, désigne un instant où un enregistrement donné est présent ; sans enregistrement donné, le mot n'a pas d'emploi.

Un **énoncé daté** est un énoncé `Avant(a, b)`, `Avec(a, b)` ou `Dur_q(a, b)` (D24), ou la négation de l'un d'eux. **Statut**, retenu à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-1 bis, option (ii)) : ces relations sont définies dans le langage d'analyse à partir de la présence ; elles n'entrent pas au langage objet. Un énoncé daté n'est donc ni un énoncé atomique, ni une observation, ni une partie d'une base ; le §1 et D18 ne changent pas. Coût, déclaré : aucun fait daté n'entre comme observation. Pc_m, vers `G`, Deb_i, vers `¬G`, et Préc, Préc_f, Préc_ε et HT0, qui servent les deux camps, perdent une épreuve, celles de Deb_i et de HT0 sous réserve que `¬Avec(a, a)` s'enregistre ; « une chose présente maintenant » et `Dur_q`, vers `G`, « un contingent existe », vers `¬G`, perdent une donnée ([débat](debat.md), SD5).

**Si M3-1 bis passe à (i), alors** un énoncé daté peut être une observation (« observation datée »), sous deux clauses distinctes, à porter au §1 et à D18 :

1. `Avant`, `Avec` et `Dur_q` sont des relations du langage objet dont le modèle daté stipule l'extension ; leurs énoncés sont atomiques. Les clauses de D23 et de D24 deviennent les conditions qui lient ces extensions à la présence. *Si tu nies ces conditions*, tu poses qu'au moins une observation datée vaut sans présence qui y réponde, ou l'inverse : aucune contradiction ; coût épistémique, une observation datée ne dit plus rien des instants.
2. Aucun énoncé qui contient `Avant`, `Avec` ou `Dur_q` n'entre dans une base. Motif : {`Avant(a, x)`} serait une base de `E(x)` portant sur `a` ; `x` dépendrait de `a` sans cause, et T12 (e) tomberait. Coût : aucun fait daté ne donne le comment d'un autre.

Avec les deux clauses, L10 et T12 (e) sont gardés, et aucun camp n'est servi ; sans la seconde, les deux camps le sont (option (iii)).

**Si tu refuses ces relations**, même définies, l'ordre des choses dans le temps ne se dit que par leurs instants. Aucune contradiction ; coût épistémique, commun aux deux camps. Camp : aucun.

## D24. Durée

Une **durée** sur `I(s)` attribue à chaque couple `t < u` un nombre réel strictement positif `d(t, u)`, tel que `d(t, u) + d(u, v) = d(t, v)` si `t < u < v`. Les nombres appartiennent au langage d'analyse (F1). `Dur_q(a, b)` : `a` est présent à un instant et `b` à un instant postérieur, à la durée `q` l'un de l'autre. `Dur_q(a, b)` et `Dur_q′(a, b)`, `q ≠ q′`, peuvent être vraies ensemble dès qu'une des deux choses est présente à plusieurs instants ; si M3-1 bis passe à (i), alors, qu'elle ne le soit qu'à un seul, aucun ensemble fini d'observations datées ne l'établit. Une valeur mesurée relève de D14.

Une durée se nomme. PI_d, MC_d (D26, D27) et Préc_ε s'écrivent pour une durée `d` donnée, la même dans tout énoncé qui les joint. Exemple, sur les instants de τ2 : `d(-m, -n) = m - n` donne PI_d ; la différence des nombres `-n/(n + 1)` donne MC_d. Sans durée nommée, PI_d ne dit rien de plus que PI_s, et MC_d est vraie de tout temps qui porte une durée ; dites de `r`, elles nomment la procédure de mesure. Un ordre total peut ne porter aucune durée : les couples (réel, `0` ou `1`), rangés par le réel, puis `0` avant `1`. Attribuer une durée à `r` est une thèse.

Deux clauses font un travail. *Valeur finie* : deux instants ne sont jamais à une durée infinie l'un de l'autre. **Si tu la nies**, un temps peut avoir un premier instant et un passé de durée non bornée, et T33 (a) tombe ; aucune contradiction ; coût épistémique, d'autres nombres étant à définir. *Additivité* : **si tu la nies**, la durée d'un tout n'est plus celle de ses étapes, et T33, L12 et T36 (c) tombent ; aucune contradiction ; coût épistémique. La définition **ne sert ni G ni ¬G** (T31).

## D25. Commencer, pour une chose

Deux sens, gardés tous deux et toujours indicés (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-3), pour `x` dans le temps de `s`.

- **D25 (1), premier instant** : `x` est présent à un instant avant lequel il n'est présent à aucun.
- **D25 (2), instant antérieur** : un instant de `s` précède tous ceux où `x` est présent.

Elles sont indépendantes (T33 (d)). Une chose présente dès le premier instant du temps a commencé au sens (1), non au sens (2) ; une chose présente aux instants `1/n`, pour chaque entier `n ≥ 1`, dans un temps qui comprend de plus l'instant `0`, a commencé au sens (2), non au sens (1). Une chose hors du temps n'a commencé sous aucune. Tout énoncé qui emploie « commencer » porte l'indice de son sens ; sans indice, il est équivoque (contrainte 5).

- (1) seule : « commencer » n'implique pas qu'il y ait eu un instant sans la chose. **Si tu la nies**, une chose présente dès le premier instant du temps n'a pas commencé.
- (2) seule : « commencer » implique un instant antérieur ; rien ne commence avec le temps. **Si tu la nies**, il faut dire d'une chose précédée d'un instant, mais sans premier instant, qu'elle n'a pas commencé.
- Les deux jointes : « venir après une absence, à un instant premier » ; plus étroit.

Aucune contradiction dans aucun cas ; coût épistémique. Sens non retenu : « être présent à un instant et absent à un instant antérieur », qui ferait commencer plusieurs fois une chose intermittente. Aucune candidate ne rend `G` ni `¬G` vrai par définition (T31, T32). Mais le choix déplace ce que demande « tout ce qui commence a une cause » (T37 (f)) : sous (1), l'hypothèse s'applique à ce qui est présent au premier instant, et sous (2), non. Camp : aucun à lui seul.

## D26. Passé sans fin

Trois candidates, pour un temps donné de `s`. Le mot « infini » les confond ; chacun garde son nom (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-4).

- **PI_n(t)**, infinité d'instants : une infinité d'instants précèdent `t`.
- **PI_s**, sans premier instant : tout instant est précédé d'un autre.
- **PI_d**, durée non bornée, pour une durée `d` donnée : pour un instant `t`, aucun nombre ne majore toutes les durées `d(u, t)`, `u < t` ; si c'est vrai d'un instant, ce l'est de tous (T33 (a)).

PI_d entraîne PI_s, qui entraîne PI_n(t) pour tout `t`. PI_s n'entraîne pas PI_d ; PI_n(t) vraie d'un `t` n'entraîne pas PI_s ; vraie de tout `t` d'un temps non vide, elle lui équivaut (T33). **Si tu refuses de les distinguer**, un argument contre l'une passe pour un argument contre les autres : coût épistémique, commun aux deux camps. Camp : aucun (T31).

## D27. Le monde a commencé

Le monde est tout ce qui existe dans la situation réelle (D7) ; ce n'est pas une chose dont on ait défini les parties (« tout » et « partie » d'une chose : M4). « Le monde a commencé » ne se lit donc pas comme D25 appliquée au monde. Cinq thèses, aux noms séparés (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-4), pour une situation qui a un temps ; aucune ne porte à elle seule le nom « le monde a commencé ».

- **MC_t** : le temps a un premier instant (négation de PI_s).
- **MC_d** : la durée du passé est bornée, pour la durée `d` donnée (négation de PI_d).
- **MC_v** : un instant précède tout instant où une chose est présente (un temps vide précède toute chose qui est dans le temps).
- **MC_p** : à un instant, une chose est présente, et à aucun instant antérieur rien ne l'est.
- **MC_c** : toute chose qui est dans le temps a commencé (D25 (1) ou (2), avec l'indice : MC_c1, MC_c2).

MC_v et MC_c sont vraies à vide si rien n'est dans le temps de `s` ; qui affirme de `r` que le monde a commencé, en l'un de ces sens, affirme de plus qu'une chose y est dans le temps. MC_t entraîne MC_d ; MC_p entraîne « MC_d ou MC_v » (L12) ; hors de là, voir T33 (b), (c). MC_c n'est pas un commencement du monde : elle est vraie avec un passé sans premier instant et de durée non bornée. Passer de « chaque chose a commencé » à « le monde a commencé » est un glissement de quantificateur.

**Si tu n'en nommes qu'une**, les quatre autres thèses gardent leur contenu sans nom : aucune contradiction ; coût épistémique. Sens non retenu : « le monde, pris comme une chose, a commencé » (M4). Camp : aucune des cinq ne tranche `G` (T31).
