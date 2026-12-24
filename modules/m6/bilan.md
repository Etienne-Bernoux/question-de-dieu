---
title: "Question de Dieu : M6, bilan"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, bilan]
status: draft
updated: 2026-12-24
---

# M6, bilan, décisions et reports

## État

**Brouillon du formalisateur, non contrôlé (2026-12-24).** Ni attaqué, ni vérifié. Aucune décision n'est arbitrée, même à titre provisoire. Définitions proposées, hypothèses inscrites avec leur refus, rien d'admis.

## Validité

Contrôle mécanique par des scripts du formalisateur, sur des modèles finis bornés : aucun contre-modèle aux routes de T74, T75, T78, T79 et T80 ([résultats](resultats.md), « Contrôle mécanique »). Ce n'est ni une preuve, ni un contrôle indépendant. Une route valide n'accrédite aucune de ses prémisses.

## Ce que le module établit

Si D44 à D50 sont admises, et SOUS la clause M6-2 (a) là où le statut le dit.

| Énoncé, en bref | Résultat | Sous quelles hypothèses |
|---|---|---|
| Les mots de M6 n'ajoutent aucun énoncé ancien | L19 | clause |
| La logique vaut dans une situation vide, sans qu'aucune chose y existe | T72 | aucune ; N |
| Les lectures de H1 sont séparées ; aucune des trois formes écrites avec « porter » ne donne `G` seule | T73 | aucune ; clause |
| `G`, ou `□¬G`, par ce qui porte la logique | T74 | celles de chaque ligne |
| `G`, ou `□¬G`, par les abstraits, les nombres, les lois, les valeurs ; un bien n'est pas une chose de plus | T75 | celles de chaque ligne |
| Les lectures de « fiable » sont séparées | T76 | aucune ; clause |
| Chaque option est compatible avec une raison fiable et avec une raison qui erre | T77 | clause |
| Chaque option doit une prémisse de pont pour donner une raison fiable | T78 | celles de chaque ligne |
| `G` par la fiabilité | T79 | celles de chaque ligne |
| `□¬G` par la fiabilité ou par l'erreur | T80 | celles de chaque ligne |
| « Ta raison n'est pas prouvée fiable » vaut contre les deux camps, et ne réfute aucun | T81 (a) à (c) | clause |
| Les cercles se trouvent des deux côtés ; sous Rj, rien n'est établi | T82 | aucune ; (d) : Rj |
| L'examen suppose une raison qui juge bien, pour lire ses preuves et non dans ses preuves | T83 | aucune |
| La justesse remonte à une source nécessaire ; l'erreur aussi | T84 | celles de la ligne ; clause |
| Ce qui ne tient pas ensemble | T85 | aucune |

Aucune route n'a ses prémisses établies.

## Ce que le module n'établit pas

- Ni `G`, ni `¬G`. Ni H1, ni son refus.
- Qu'une chose soit fiable, au sens Fi_J ; que nous le soyons.
- Qu'un nombre, une loi, un énoncé ou une valeur soit une chose, ou n'en soit pas une.
- Que notre raison soit improbable si `¬G`, ou si `G` : **non démontré**, faute de mesure (T81 (d)).
- Que les charges des quatre options soient égales : non démontré (T78).
- Que toute vérité mathématique vaille partout (Mth).
- Qu'il n'y ait pas d'autre route.
- Un appui, pris hors de leur conclusion, pour l'une des prémisses de pont.

## Routes par camp

Tables A à D des [hypothèses](hypotheses.md) : A au commit c07c6b2, B avec les hypothèses de M6, « à part ».

| Camp | Routes | Une prémisse que la conclusion rend vraie | Une prémisse d'existence |
|---|---|---|---|
| Vers `G` | 10 : T74 (a), (b), (c) ; T75 (a), (a′) ; T79 (a) à (e) | 1 : T79 (c) | 10 |
| Vers `¬G` | 10 : T74 (d) ; T75 (b), (b′) ; T80 (a) à (d), (d′), (d″), (e) | 10 | 6 : T80 (a) à (d″) |

T74 (b) compte pour une route, qu'on parte de H1_p, de Vid ou de En. **Ces nombres dépendent de l'écriture** et ne mesurent rien : on peut récrire T79 (a) avec une prémisse que `G` rend vraie. Que les totaux soient égaux est un hasard de découpage, non une preuve de symétrie. La symétrie se juge paire par paire :

| Vers `G` | Vers `¬G` | Le point qui les sépare |
|---|---|---|
| T74 (c) : seul du nécessaire porte la logique | T74 (d) : rien de nécessaire ne la porte, or il le devrait | ce qui porte est-il nécessaire ? |
| T74 (b) : aucune situation n'est vide | T10 : une situation est vide | le vide total est-il possible ? |
| T75 (a) : des abstraits existent partout | T75 (b) : il n'y aurait de nécessaire que des abstraits, et aucun ne l'est | un abstrait est-il une chose qui ne peut manquer ? |
| T79 (a) : seul du nécessaire garantit | T80 (a) : rien de nécessaire ne garantit, or il le devrait | qui garantit ? |
| T79 (b) : une raison fiable est voulue, par un être nécessaire | T80 (b) : elle ne l'est par rien, or elle le serait | un dessein est-il requis ? |
| T79 (c) : sans lui, rien de fiable | T80 (c) : avec lui, rien de fiable | ce que son existence change à la confiance |
| T79 (d) : sans être nécessaire personnel, rien de fiable | T80 (d) : avec lui, rien n'errerait | la fiabilité, ou l'erreur |
| T79 (e) : une raison fiable sans cause | T80 (e) : toute raison fiable a une cause | la fiabilité est-elle produite ? |

Sans sœur exacte : T74 (a), T75 (a′), dont le miroir est la négation d'un inévitable (Cont, au registre) ; T75 (b′), T80 (d′), (d″).

**La fiabilité n'y travaille pas** : T79 (e), où « une chose sans cause » suffit. De même en T74 (a), la validité, et en T75 (a′), la sorte.

## Points à trancher

Aucun n'est arbitré. « Sert » a le sens (r), au commit c07c6b2 ; « à part » : par une hypothèse de M6. « Rouvre » : ce que l'option toucherait au [journal](../../methode/journal.md), au socle ou aux [décisions provisoires](../../methode/decisions-provisoires.md). Le brouillon est écrit sous l'option (a) partout.

| N° | Objet et options | Ce que l'option fait à chaque camp | Rouvre | Coût en corrections |
|---|---|---|---|---|
| M6-1 | valoir et exister (D44) : (a) deux notions ; (b) En, être vrai demande un énoncé qui existe ; (c) Vid, la logique ne vaut pas dans le vide | (a) aucun. (b), (c) `G`, avec (c′_tot), Pn_i, Pc partout, (b_L4) ; toutes deux ôtent T10 à `¬G` | (b), (c) : journal, l. 64 ; Sv, qui est de l'utilisateur, devient fausse | (a) aucun. (b), (c) : T72, tous les modèles à situation vide de M0 à M6, dont le modèle 2 ; si (c) s'entend contre N, le socle |
| M6-2 | mots de M6 dans les bases et les observations : (a) exclus ; (b) admis dans les observations ; (c) admis aussi dans les bases | (a) aucun. (b) « une chose raisonne » pourrait être établie : Exr, non Exf ; aucun camp n'y gagne une route. (c) aucun trouvé | (b), (c) : M4-2 (a), par symétrie ; (c) : journal, l. 104 | (b) statut de Exr, T78. (c) T12 (e), donc T74 (a), (b), T75 (a), (a′), T79 (e), T84 |
| M6-3 | sens de H1 (D45) : (a) lectures séparées, aucune élue ; (b) H1_u ; (c) H1_p ; (d) la lecture par D18 | (a) aucun. (b) `G`, avec Pn_i, Pc partout, (b_L4). (c) `G`, avec les mêmes et (c′_tot). (d) aucun : H1 est fausse, que `G` soit vrai ou non | (b), (c) : l'entrée H1 du registre. (d) fait perdre à l'utilisateur sa thèse par un choix de mot | (a) aucun. Autres : D45, T73, T74 |
| M6-4 | sens d'« abstrait » (D46) : (a) prédicat sans axiome ; (b) « existe partout et ne dépend de rien » ; (c) hors du temps ; (d) sans cause ni effet | (a) aucun. (b) « il existe un abstrait » devient `G`. (c) aucun trouvé. (d) K_c vraie par le mot : une prémisse de moins à T75 (a), vers `G` | (b) : contrainte 9. (c) : D22 et ses décisions provisoires | (a) aucun. (b) à (d) : T75, Abs |
| M6-5 | sens de « fiable » (D48) : (a) lectures séparées, Fi_J dans les routes ; (b) Fi_P ; (c) Fi_D ; (d) Fi_E | (a) aucun. (b) aucun : Exf et Exe changent de poids des deux côtés. (c) `G` : Sds vraie par le mot, T79 (b) n'a plus qu'Exf et Dn ; et Sh équivaut à « rien n'est fiable », T80 (b) tombe. (d) aucun : Exf devient une thèse sur nos preuves | (c) : l'esprit de la contrainte 9 | (a) aucun. (b) T76 à T81. (c) T79, T80. (d) tout le module après D48 |
| M6-6 | seuil de Fi_J : (a) plus de la moitié ; (b) tous les jugements ; (c) non fixé | aucun trouvé. Sous (b), Exe s'allège et Vrc s'alourdit : l'effet sur T80 (d) n'est pas tranché ; Exf devient presque intenable, des deux côtés | aucune | (a), (c) aucun. (b) relire Exf, Exe, Vrc ; les preuves tiennent |
| M6-7 | sens de « garantir » (D49) : (a) terme premier ; (b) être cause ; (c) viser ; (d) servir de prémisse à une preuve | (a) aucun. (b) Gar devient Fidep : elle sert les deux, vers `¬G` avec NF. (c) Gar devient Sds, Gar_n devient Dn : (a) et (b) de T79 se confondent, Gar_0 est entraînée par Sh. (d) la garantie d'une raison par une preuve est un cercle (T82), des deux côtés | aucune | (b) à (d) : D49, T77, T79 (a), T80 (a), T85 |
| M6-8 | Exf : (a) hypothèse, non admise ; (b) admise comme présupposé commun | (a) aucun. (b) les deux : ôte une prémisse à refuser à T79 (a) à (d), T80 (a) et (c) | (b) : la contrainte 8, qui demande que ce soit l'utilisateur | (b) : statuts de T79, T80, T85 |
| M6-9 | Rj : (a) inscrite, non admise ; (b) admise | (a) aucun. (b) aucun : plus rien n'est établi par raisonnement | (b) : tout résultat établi depuis M0 | (b) : l'examen entier |
| M6-10 | « personnel » dans Min_P, Vrc, Ord : (a) la lecture K, en exemple ; (b) écrire chaque lecture | aucun ; les preuves valent pour toute lecture | élire K rouvrirait M4-1 (a′) | (a) aucun. (b) un tableau de plus en T78 à T80 |
| M6-11 | mathématiques : (a) Mth inscrite, non admise ; (b) N étendue aux vérités mathématiques | aucun trouvé | (b) : N, axiome du socle | (b) : le socle, T9 et T72 à relire |

## Questions pour l'utilisateur

Aucune réponse n'admet rien d'office. À la fin de chacune, ce qu'elle décide.

1. Tu as dit : « si vide, alors rien n'existe, même pas la logique ni les mathématiques, c'est juste néant ». Voulais-tu dire que dans le néant il n'y a aucune chose, donc aucune chose qui serait la logique ? Ou que dans le néant « deux et deux font quatre » ne serait plus vrai ? (M6-1.) Dans le second cas, un néant total devient impossible, sauf à refuser N.
2. Et tu as dit que, sans l'existence de l'être nécessaire, « la logique ou les maths n'existent pas ». Voulais-tu dire que nos raisonnements seraient faux s'il n'existait pas ? Ou que quelque chose doit porter leur validité ? Si oui, toujours la même chose, dans toute situation ? (M6-3.)
3. Un nombre n'est pas un être, disais-tu. Et une loi de la nature, une phrase vraie, le bien ? Sont-ils des choses, ou des façons de parler des choses ? (M6-4, K_e.)
4. Si des nombres existaient partout, sans cause, dirais-tu « alors Dieu existe » ? D1 le dirait. (T75.)
5. Quand tu fais confiance à ta raison, veux-tu dire qu'elle tombe juste le plus souvent, qu'elle le ferait en toute situation, qu'elle a été faite pour cela, ou que c'est prouvé ? (M6-5, M6-6.)
6. Une raison qui tombe juste a-t-elle besoin de quelque chose qui la garantisse ? (Gar.)
7. Une chose qui aurait pu ne pas exister peut-elle être ce garant ? Un « non » donne Gar_n, qui mène à `G` avec les réponses « oui » à la question 6 et « une chose raisonne bien ».
8. Une origine sans dessein peut-elle donner une raison qui tombe juste ? Un « non » donne Sds. Un « oui » n'exclut pas un dessein.
9. Si Dieu existe, une raison peut-elle se tromper presque toujours ? Un « non », joint à une seule raison de cette sorte, mène à `¬G` (T80 (d), (d′)).
10. Si Dieu existe, notre raison tient-elle forcément à lui, ou a-t-elle forcément été voulue ? Un « oui » donne Gar_d, ou Dv, dont les routes mènent à `¬G` avec Gar_0, ou Sh.
11. Admets-tu, pour toi et pour cet examen, qu'une chose au moins raisonne bien ? (M6-8.) Cela n'avantage aucun camp plus que l'autre.
12. Faut-il avoir prouvé que la raison est fiable avant de s'en servir ? (M6-9.) Un « oui » arrête tout, dans les deux camps.
13. Admets-tu les définitions D44 à D50 ?

## Points ouverts

- Un sens de « porter » et de « garantir » qui dise plus que « tenir à », sans trancher.
- Une mesure qui permettrait d'écrire l'argument par les probabilités, et son miroir, sans choisir la mesure d'après la conclusion.
- Un appui pour Gar_n, Sds, Dn, Min d'un côté ; pour Gar_d, Gar_0, Dv, Sh, Min′, Vrc, Ord de l'autre.
- Un dessein dont la fin soit de juger juste, et non seulement qu'une chose existe : D31 ne l'écrit pas.
- Déduire, et pas seulement juger : non formalisé. Connaître des énoncés ou des possibles, transmis par M4 : `Juge` n'en donne que la moitié, tenir pour vrai.
- Les énoncés dont la vérité varie (T30 (c2)) et le statut des instants (M3) : seul le schéma T75 leur est appliqué.

## Reste à contrôler

- Tout, par le vérificateur. D'abord L19 (b), que les modèles de T76 à T81 emploient ; T82 (d) ; T72 (c), qui lit N dans le vide ; T75 (f).
- La lecture au sens (r) de la table A, faite à la main contre le registre au commit c07c6b2.
- Les noms Gar_d, Gar_0, K_0, choisis libres au registre, à relire avec les notations existantes.

## Transmis à la suite

[Index](index.md), « Renvoyé à plus tard ».

## Reports

Aucun fait par le formalisateur : registre, lexique, sommaire, journal et décisions provisoires sont hors de ses fichiers.
