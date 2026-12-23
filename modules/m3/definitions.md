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

Aucune n'est admise. Quand un terme a plusieurs définitions candidates, toutes sont écrites, avec ce qu'elles donnent, leurs coûts et le camp qu'elles servent ; aucune n'est choisie ici ([index](index.md), « Décisions à soumettre »). Les [résultats](resultats.md) disent laquelle ils emploient. Numérotation à la suite du [registre](../../socle/registre.md) (D20).

## Instrument d'analyse : le modèle daté

Un **modèle daté** est un modèle ([cadre](../../socle/cadre/1-notation.md), §1) où chaque situation `s` reçoit en plus :

- un ensemble `I(s)`, dont les éléments sont appelés **instants** de `s` ; il peut être vide ;
- un ordre strict total `<` sur `I(s)` : aucun instant n'est avant lui-même ; si `t < u` et `u < v`, alors `t < v` ; de deux instants distincts, l'un est avant l'autre ;
- une relation de **présence** `P(s)` entre des objets du domaine de `s` et des instants de `s` : un objet n'est présent qu'à des instants d'une situation où il existe ;
- là où un résultat le dit, une durée (D24).

Un **modèle daté du socle** est un modèle daté dont le modèle, sans les instants, est un modèle du socle. Rien n'est exigé entre la relation de cause et l'ordre des instants : c'est la première limite de « produire » (« il n'implique aucun ordre de temps », [cadre](../../socle/cadre/4-termes-premiers.md), §4). Rien n'est exigé non plus d'une situation à l'autre : leurs instants ne sont pas comparés.

C'est un moyen de tester un raisonnement, comme le modèle (§1) : il ne dit pas ce qu'est le temps, et n'affirme l'existence d'aucun instant. Dans un modèle, les instants sont les éléments d'un ensemble, que l'axiome du langage d'analyse couvre. **Si tu refuses cet instrument**, « commencer » et « passé infini » n'ont plus de contre-modèle écrit, et aucune inférence qui les emploie ne se teste : coût épistémique, commun aux deux camps. L'instrument **ne sert ni G ni ¬G** (L10, T31).

## D21. Temps d'une situation

Quatre candidates.

**D21 (a), des instants du langage d'analyse.** Le temps d'une situation `s` est un ensemble non vide d'instants, totalement ordonné par « avant », avec la présence de choses à ces instants. « Instant », « avant » et « présent à » sont des termes premiers ; les instants ne comptent pas parmi ce qui existe. Une situation peut n'avoir aucun temps.

- Demande une extension de l'axiome du langage d'analyse (§1), dont la liste ne comprend pas les instants : quantifier sur les instants et les durées de la situation réelle n'affirme pas qu'ils existent. C'est une prémisse nouvelle ([prémisses](premisses.md), ligne 13).
- Coût de l'acceptation : trois termes premiers et une extension d'axiome ; le langage objet ne dit rien du temps sans un prédicat de plus (D23) ; un ordre total est posé, si bien que deux instants sans ordre entre eux sont exclus par la définition.
- **Si tu la nies**, tu prends l'une des trois autres, ou tu laisses « temps » non défini, et les deux questions de M3 ne se posent plus dans le cadre. Aucune contradiction ; coût épistémique.
- Camp : aucun (T31).

**D21 (b), des instants qui existent.** Même structure, mais les instants de `s` sont des choses du domaine de `s` (D8).

- Aucune extension d'axiome. Coût de l'acceptation : les instants de la situation réelle font partie du monde (D7) ; tout instant contingent qui existe tombe sous Pr_c ; un instant qui existerait dans toute situation serait inévitable (D20), et nécessaire s'il ne dépendait de rien (D2) ; Fin borne alors le passé (L11 (c)).
- **Si tu la nies**, tu poses que rien de ce qui existe n'est un instant : la charge en revient à qui l'affirme (contrainte 7). Aucune contradiction ; coût métaphysique : un ordre du monde dont les termes n'existent pas.
- Camp : elle ouvre une route vers `G`, de même forme que Abs, sans l'entraîner (modèle 2 de T6, avec un instant contingent) ; signalé.

**D21 (c), une relation entre choses.** Aucun instant. « Avant » est une relation du langage objet entre choses, `Avant(x, y)`, irréflexive et transitive.

- Se rapproche de ce qui s'observe : `Avant(a, b)` est un énoncé atomique. Coût de l'acceptation : le §1 est à étendre (une relation de plus dans les modèles) ; « premier instant », « durée » et l'infinité du passé se disent par les choses ou ne se disent pas : T33, T34, T36 et une part de T35 sont à reprendre ; un temps où rien n'est présent ne se dit pas.
- Elle est plus faible que ce que donnent les instants. Tirée d'instants (D23), `Avant` vérifie de plus : si `Avant(a, b)` et `Avant(c, d)`, alors `Avant(a, d)` ou `Avant(c, b)`. Preuve : sinon, un instant de `d` ne suit pas un instant de `a`, un instant de `b` ne suit pas un instant de `c` ; comme celui de `a` précède celui de `b` et celui de `c` celui de `d`, on aurait `t(a) < t(b) ≤ t(c) < t(d) ≤ t(a)`, contre l'irréflexivité. La relation posée seule ne le vérifie pas toujours : quatre choses, `Avant(a, b)`, `Avant(c, d)` et rien d'autre.
- **Si tu la nies**, voir (a) et (b). Aucune contradiction ; coût épistémique.
- Camp : aucun (la preuve de T31 vaut pour toute relation entre choses que l'on ajoute aux modèles sans contrainte).

**D21 (d), un ordre tiré de la cause.** `y` est avant `x` si `y` est cause de l'existence de `x` par une suite finie d'au moins une cause.

- Aucun terme premier nouveau. Coût de l'acceptation : la relation n'est irréflexive que sous Acyc, hypothèse signalée hors du socle ; elle n'est pas totale : deux choses sans lien de cause n'ont pas d'ordre ; elle contredit la première limite de « produire », que l'utilisateur a admise ([journal](../../methode/journal.md), « produire ») ; « le monde a commencé » et « le passé est sans fin » deviendraient, par définition, des thèses sur (b) : la question de M3 serait tranchée par le vocabulaire, et T36 montre que les deux questions sont distinctes.
- **Si tu la nies**, tu gardes la première limite de « produire ». Aucune contradiction, et aucun coût propre.
- Camp : sert `G` (elle demande Acyc, et fait de (b) la définition d'un passé qui a un début) ; signalé. M2 l'avait écrit : l'ordre de la cause par une suite « n'est pas un ordre de temps » ([m2-definitions](../m2/definitions.md)).

Dans la suite, les énoncés sont écrits avec des instants, sous (a) ; L11 (c) dit ce que (b) change.

## D22. Être présent à un instant, être dans le temps, être hors du temps

Dans `s` : `x` est **présent à** `t` si `(x, t)` est dans `P(s)`. `x` est **dans le temps** de `s` si `x` existe dans `s` et est présent à au moins un instant ; `x` est **hors du temps** de `s` si `x` existe dans `s` et n'est présent à aucun.

« Présent à `t` » n'est pas « exister » : un seul sens d'exister, D8 (contrainte 5). « Hors du temps » ne veut dire ni « avant le temps », ni « à tout instant » : une chose présente à tout instant est dans le temps. La définition n'affirme pas qu'une chose hors du temps existe.

**Si tu nies que « hors du temps » ait un sens**, tu poses que, dans toute situation, toute chose qui existe est présente à un instant ; les situations non vides ont alors toutes un temps. Aucune contradiction (modèle 2 de T6, chaque chose présente à l'unique instant de sa situation). C'est une thèse, non une règle de vocabulaire. Coût métaphysique : rien n'existe sans temps. Jointe à d'autres hypothèses elle sert `¬G` (T37 (a), (e)) ; la définition, qui laisse les deux cas ouverts, **ne sert ni G ni ¬G**.

**Complément de D8.** Le cadre l'annonce : « Quand M3 définira « temps », il ajoutera que, si la situation réelle comporte un temps, D8 compte ce qui a existé et ce qui existera » ([cadre](../../socle/cadre/4-definitions.md), D8). Deux lectures.

- **D8 (a)**, celle que le cadre annonce : le domaine de `s` comprend tout ce qui est présent à au moins un instant de `s`, quel qu'il soit, et ce qui est hors du temps de `s`. Provenance : l'utilisateur, « tout ce qui existe, a existé ou existera si on est dans le temps ; hors du temps, tout ce qui existe » ([journal](../../methode/journal.md), D7). C'est la lecture du modèle daté.
- **D8 (b)** : le domaine ne comprend que ce qui est présent à l'instant considéré, et ce qui est hors du temps. « Exister » varie alors d'un instant à l'autre d'une même situation ; il faudrait dater chaque énoncé, ou prendre chaque instant pour une situation, et « possible » se mêlerait à « à un autre instant ».

**Si tu nies D8 (a)**, une chose passée n'existe pas dans la situation où elle a eu lieu, et une cause disparue rend Pc et (b_s) fausses (T38 (d)). Aucune contradiction ; coût épistémique, D8, D7, D20 et le §3 étant à dater. **Accepter D8 (a) coûte aussi** : « `a` n'existe pas » dit désormais « à aucun instant, ni hors du temps », ce qu'aucune absence constatée à un instant ne donne. Camp : le choix **n'est pas neutre**. D8 (a) ôte à Pc, hypothèse qui sert `G`, une part de son épreuve par l'observation ; D8 (b) la rend fausse dès qu'un effet dure plus que sa cause, et ferme avec elle L7 et T27, routes vers `G`. Signalé dans les deux sens.

## D23. Avant et avec, entre choses ; observation datée

Dans `s`, pour `x` et `y` dans le temps de `s` :

- `Avant(x, y)` : chaque instant où `x` est présent est avant chaque instant où `y` l'est ;
- `Avec(x, y)` : `x` et `y` sont présents à un même instant.

Hors de ce cas (l'un des deux n'est pas dans le temps de `s`), les deux sont faux. Deux choses peuvent n'être ni avec ni avant l'une l'autre, dans aucun sens : l'une absente entre deux présences de l'autre.

Le **passé** d'un instant `t` est l'ensemble des instants avant `t`. « Maintenant », dans un énoncé, désigne un instant où un enregistrement donné est présent ; sans enregistrement donné, le mot n'a pas d'emploi.

Une **observation datée** est un énoncé `Avant(a, b)`, `Avec(a, b)` ou `Dur_q(a, b)` (D24), ou la négation de l'un d'eux. Pour qu'elle soit une observation (§4), ces relations doivent compter parmi les prédicats du langage objet : extension du §1, neutre, à admettre avec D21. Effet sur T11 et T12 : aucun, si aucun axiome ne tire `E(a)` d'une observation datée placée dans une base ; que `Avant(a, b)` ne soit vrai que de choses qui existent est une clause de D23, et la condition d'usage de T12 oblige à en exclure ces relations d'une base, ou à l'étendre ([bilan](bilan.md), « À reporter »).

**Si tu refuses ces relations**, aucune observation ne porte sur le temps, et les faits passés sont hors de portée de l'examen. Aucune contradiction ; coût épistémique, commun aux deux camps. Camp : aucun.

## D24. Durée

Une **durée** sur `I(s)` attribue à chaque couple `t < u` un nombre réel strictement positif `d(t, u)`, tel que `d(t, u) + d(u, v) = d(t, v)` si `t < u < v`. Les nombres appartiennent au langage d'analyse (F1). `Dur_q(a, b)` : `a` est présent à un instant et `b` à un instant postérieur, à la durée `q` l'un de l'autre. Une valeur mesurée relève de D14.

Deux clauses font un travail. *Valeur finie* : deux instants ne sont jamais à une durée infinie l'un de l'autre. **Si tu la nies**, un temps peut avoir un premier instant et un passé de durée non bornée, et T33 (a) tombe ; aucune contradiction ; coût épistémique, d'autres nombres étant à définir. *Additivité* : **si tu la nies**, la durée d'un tout n'est plus celle de ses étapes, et T33 et T36 (c) tombent ; coût épistémique. La définition **ne sert ni G ni ¬G** (T31).

## D25. Commencer, pour une chose

Deux candidates, pour `x` dans le temps de `s`.

- **D25 (1), premier instant** : `x` est présent à un instant avant lequel il n'est présent à aucun.
- **D25 (2), instant antérieur** : un instant de `s` précède tous ceux où `x` est présent.

Elles sont indépendantes (T33 (d)). Une chose présente dès le premier instant du temps a commencé au sens (1), non au sens (2) ; une chose présente aux instants `1/n`, pour chaque entier `n ≥ 1`, dans un temps qui comprend de plus l'instant `0`, a commencé au sens (2), non au sens (1). Une chose hors du temps n'a commencé sous aucune. Tout énoncé qui emploie « commencer » porte l'indice de son sens ; sans indice, il est équivoque (contrainte 5).

- (1) seule : « commencer » n'implique pas qu'il y ait eu un instant sans la chose. **Si tu la nies**, une chose présente dès le premier instant du temps n'a pas commencé.
- (2) seule : « commencer » implique un instant antérieur ; rien ne commence avec le temps. **Si tu la nies**, il faut dire d'une chose précédée d'un instant, mais sans premier instant, qu'elle n'a pas commencé.
- Les deux jointes : « venir après une absence, à un instant premier » ; plus étroit.

Aucune contradiction dans aucun cas ; coût épistémique. Sens non retenu : « être présent à un instant et absent à un instant antérieur », qui ferait commencer plusieurs fois une chose intermittente. Aucune candidate ne rend `G` ni `¬G` vrai par définition (T31, T32). Mais le choix déplace ce que demande « tout ce qui commence a une cause » (T37 (f)) : sous (1), l'hypothèse s'applique à ce qui est présent au premier instant, et sous (2), non. Camp : aucun à lui seul.

## D26. Passé sans fin

Trois candidates, pour un temps donné de `s`. Le mot « infini » les confond.

- **PI_n(t)**, infinité d'instants : une infinité d'instants précèdent `t`.
- **PI_s**, sans premier instant : tout instant est précédé d'un autre.
- **PI_d**, durée non bornée : pour un instant `t`, aucun nombre ne majore toutes les durées `d(u, t)`, `u < t` ; si c'est vrai d'un instant, ce l'est de tous (T33 (a)).

PI_d entraîne PI_s, qui entraîne PI_n(t) pour tout `t` ; aucune réciproque ne vaut (T33). **Si tu refuses de les distinguer**, un argument contre l'une passe pour un argument contre les autres : coût épistémique, commun aux deux camps. Camp : aucun (T31).

## D27. Le monde a commencé

Le monde est tout ce qui existe dans la situation réelle (D7) ; ce n'est pas une chose dont on ait défini les parties (« tout » et « partie » d'une chose : M4). « Le monde a commencé » ne se lit donc pas comme D25 appliquée au monde. Cinq candidates, pour une situation qui a un temps.

- **MC_t** : le temps a un premier instant (négation de PI_s).
- **MC_d** : la durée du passé est bornée (négation de PI_d).
- **MC_v** : un instant précède tout instant où une chose est présente (un temps vide précède toute chose qui est dans le temps).
- **MC_p** : à un instant, une chose est présente, et à aucun instant antérieur rien ne l'est.
- **MC_c** : toute chose qui est dans le temps a commencé (D25 (1) ou (2), avec l'indice : MC_c1, MC_c2).

MC_t entraîne MC_d ; hors de là, voir T33 (b), (c). MC_c n'est pas un commencement du monde : elle est vraie avec un passé sans premier instant et de durée non bornée. Passer de « chaque chose a commencé » à « le monde a commencé » est un glissement de quantificateur.

**Si tu n'en admets qu'une**, les quatre autres thèses gardent leur contenu sans nom : coût épistémique. Sens non retenu : « le monde, pris comme une chose, a commencé » (M4). Camp : aucune des cinq ne tranche `G` (T31).
