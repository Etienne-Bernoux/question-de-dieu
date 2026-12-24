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

**Attaqué, contrôlé en deux tours, corrigé, recontrôlé (2026-12-24).** Les corrections D-1 à D-21 des verdicts définitifs ([débat](debat.md)) sont reportées dans les fichiers de M6, de M5 et du registre ; les textes modifiés ont été recontrôlés ([recontrôle](tour2/verificateur-recontrole.md)), et ses corrections reportées, sauf R-8 (registre), qui revient à l'utilisateur. Les corrections G-1 à G-13 de la relecture du registre sont reportées ; leur effet n'est pas recontrôlé. Des options sont retenues à titre provisoire pour M6-1 et M6-3 à M6-11 ([décisions provisoires](../../methode/decisions-provisoires.md), M6) ; M6-2 n'est pas arbitrée et sert de lecture de travail. Servent aussi de lecture de travail M6-1 (a), le choix entre les l. 56 et 64 du journal revenant à l'utilisateur, et, en M6-6, la convention « erre » pour une infinité de justes et une infinité de faux, qu'aucun membre ne tient, gardée pour son seul coût. H1_F, inscrite après le recontrôle, a été contrôlée depuis ([registre](tour2/verificateur-registre.md)). Les corrections qui dépendent des options retenues sont reportées et contrôlées ; celles des autres options ne sont pas faites. Tout revient à l'utilisateur. Définitions proposées, hypothèses inscrites avec leur refus, rien d'admis.

## Validité

Contrôle mécanique par les scripts du vérificateur ([annexes](../../annexes/verifications.md)), sur des modèles finis bornés : aucun contre-modèle aux routes de T74, T75, T78, T79 et T80, lignes d'origine et lignes ajoutées ([résultats](resultats.md), « Contrôle mécanique »). Au recontrôle, sur les textes corrigés : 4334 contrôles, 0 échec, 55 mutants sur 55 ; les 42 routes sont valides, sans prémisse superflue. Ce n'est pas une preuve ; et le vérificateur est un autre rôle, tenu par le même modèle. Une route valide n'accrédite aucune de ses prémisses.

## Ce que le module établit

Si D44 à D50 sont admises, et SOUS la lecture de travail M6-2 là où le statut le dit.

| Énoncé, en bref | Résultat | Sous quelles hypothèses |
|---|---|---|
| Les mots de M6 n'ajoutent aucun énoncé ancien | L19 | lecture de travail M6-2 |
| La logique vaut dans une situation vide, s'il y en a une, sans qu'aucune chose y existe | T72 | aucune ; N ; (d) : lecture de travail M6-2 |
| Les lectures de H1 sont séparées ; aucune des quatre formes écrites avec « porter » ne donne `G` seule, ni H1_d ; H1_F le donne avec N (T74) | T73 | aucune ; lecture de travail M6-2 ; H1_F avec N, hors compte |
| `G`, ou `□¬G`, par ce qui porte la logique | T74 | celles de chaque ligne |
| `G`, ou `□¬G`, par les abstraits, les nombres, les lois, les valeurs. Dire d'une chose qu'elle est bonne n'oblige pas à compter une chose de plus, et ne l'interdit pas ; de même pour la logique | T75 | celles de chaque ligne |
| Les lectures de « fiable » sont séparées | T76 | aucune ; lecture de travail M6-2 |
| Chaque option est compatible avec une raison fiable et avec une raison qui erre | T77 | lecture de travail M6-2 |
| Pour donner une raison fiable, avec ou sans être nécessaire, il faut une prémisse de pont ; aucune ne dit qui garantit | T78 | celles de chaque ligne |
| `G` par la fiabilité | T79 | celles de chaque ligne |
| `□¬G` par la fiabilité ou par l'erreur | T80 | celles de chaque ligne |
| « Ta raison n'est pas prouvée fiable » vaut contre les deux camps, et ne réfute aucun | T81 (a) à (c) | lecture de travail M6-2 |
| Établir Exf par une conclusion qui l'emploie est un cercle, des deux côtés ; sous Rj1 et Rj2, et si les établissements ont un premier, rien n'est établi par raisonnement | T82 | aucune ; (d) : Rj1, Rj2 |
| L'examen suppose que ses pas sont suivis correctement (Suivi, D50), non qu'une chose soit fiable ; aucun résultat de M0 à M5 n'a Exf ni Exr pour prémisse | T83 | aucune ; (a) : lecture de travail M6-2 |
| La justesse remonte à une source nécessaire ; l'erreur aussi | T84 | celles de la ligne ; lecture de travail M6-2 |
| Ce qui ne tient pas ensemble | T85 | aucune |

Aucune route n'a ses prémisses établies.

## Ce que le module n'établit pas

- Ni `G`, ni `¬G`. Ni H1, ni son refus.
- Qu'une chose soit fiable, au sens Fi_J ; que nous le soyons.
- Qu'un nombre, une loi, un énoncé ou une valeur soit une chose, ou n'en soit pas une.
- Que, d'une origine sans dessein, une raison fiable soit peu probable ; ni son miroir, qu'elle le soit d'un être nécessaire dont rien ne dit qu'il veuille que nous jugions juste : **non démontré**, faute de mesure ; que l'une le rende plus probable que l'autre : **non formulé** (T81 (d)).
- Que les charges des options soient égales, ou inégales : **non formulé**, aucune charge n'étant définie (T78).
- Que toute vérité mathématique vaille partout (Mth).
- Qu'il n'y ait pas d'autre route.
- Un appui, pris hors de leur conclusion, pour l'une des prémisses de pont.

## Routes par camp

Tables A à D des [hypothèses](hypotheses.md) : A au commit c07c6b2, B avec les hypothèses de M6, « à part ».

Trois nombres par camp : les routes ; celles dont la seule conclusion rend vraie une prémisse ; celles dont une prémisse dit qu'une chose existe.

| Découpage | Vers `G` : routes, rendue vraie, existence | Vers `¬G` : routes, rendue vraie, existence |
|---|---|---|
| lignes d'origine, T74 (b) comptée trois fois | 12, 3, 12 | 10, 10, 6 |
| routes ajoutées | 12, 6, 12 | 8, 6, 5 |
| **ensemble** | **24, 9, 24** | **18, 16, 11** |
| T74 (b) comptée une fois | 22, 8, 22 | inchangé |
| de plus, T79 (d) et (h) lues vers `G` | 22, 6, 22 | inchangé |
| T80 (d), (d′), (d″) comptées une fois | inchangé | 16, 14, 9 |
| sans T80 (f) et (g) | inchangé | 16, 16, 11 |
| toutes les routes récrites selon Th-1 | 24, 24, 24 | 18, 18, 0 |

T74 (b) part de H1_p, de Vid ou de En. « Récrites selon Th-1 » ([théiste, tour 1](tour1/theiste.md)) : à la place d'une prémisse `P`, « si la conclusion est fausse, alors `P` » ; la route reste valide, et sa conclusion rend cette prémisse vraie. Hors compte : H1_F, qui donne `G` avec N (T74) ; Exf, Gar_F et Gar_nF (T79).

**Aucun de ces nombres n'est un appui pour un camp.** Ils dépendent de l'écriture ou du découpage. Un seul fait n'en dépend pas : toute route vers `G` a une prémisse fausse dans la situation unique et vide, parce que `G` affirme une existence. Il a son miroir : toute route vers `¬G` a une prémisse fausse dans le modèle 1, où `G` est vraie. La symétrie se juge paire par paire :

| Vers `G` | Vers `¬G` | Le point qui les sépare |
|---|---|---|
| T74 (c) : seul du nécessaire porte la logique | T74 (d) : rien de nécessaire ne la porte, or il le devrait | ce qui porte est-il nécessaire ? |
| T74 (e) : s'il n'y a rien de nécessaire, quelque chose porte la logique, et seul du nécessaire porte | T74 (d) : s'il y a du nécessaire, il la porte, et rien de nécessaire ne porte | la même question, écrite des deux côtés sous condition |
| T74 (b) : aucune situation n'est vide | T10 : une situation est vide | le vide total est-il possible ? |
| T75 (a) : des abstraits existent partout | T75 (b) : il n'y aurait de nécessaire que des abstraits, et aucun ne l'est | un abstrait est-il une chose qui ne peut manquer ? |
| T79 (a) : seul du nécessaire garantit | T80 (a) : rien de nécessaire ne garantit, or il le devrait | qui garantit ? |
| T79 (b) : une raison fiable est voulue, par un être nécessaire | T80 (b) : elle ne l'est par rien, or elle le serait | un dessein est-il requis ? |
| T79 (b″) : sans être nécessaire, un dessein quand même, et seul du nécessaire vise | T80 (b′) : avec lui, un dessein de lui, et il ne vise rien de fiable | qui vise ? |
| T79 (c) : sans lui, rien de fiable | T80 (c) : avec lui, rien de fiable | ce que son existence change à la confiance |
| T79 (d) : sans être nécessaire qui connaît quelque chose, rien de fiable | T80 (d) : avec lui, rien n'errerait | la fiabilité, ou l'erreur |
| T79 (f) : sans être nécessaire, rien n'errerait ; or une chose erre | T80 (d′) : avec lui, rien n'errerait ; or une chose erre | ce que son existence change à l'erreur |
| T79 (i) : juger juste est un bien, et tout bien tient à du nécessaire | T80 (i) : juger juste est un bien, et aucun ne tient à lui, or il le devrait | la source de la valeur (M5) |
| T79 (e) : une raison fiable sans cause | T80 (e) : toute raison fiable a une cause | la fiabilité est-elle produite ? |

Sans sœur exacte inscrite : T74 (a), T75 (a′), dont le miroir est la négation d'un inévitable (Cont, au registre) ; T75 (a″), (b′), (b″), (g), (h) ; T79 (a′), (a″), (b′), (g), (h) ; T80 (b″), (d″), (f), (g), (h), (j). Plusieurs paires du tableau se répondent sans être des miroirs exacts (T80, conséquence).

**La fiabilité n'y travaille pas** : T79 (e), où « une chose sans cause » suffit. De même en T74 (a) et en T74 (b), la validité, ou la sorte `Énoncé` si l'on part de En. Critère de M5 : un mot travaille si, lu à part dans chaque prémisse, il laisse la conclusion fausse. Ce constat vaut des prémisses telles qu'elles sont inscrites.

## Points à trancher

Aucun n'est arbitré dans ce fichier. La deuxième colonne reprend l'objet et l'option retenue tels que les écrit la table des [décisions provisoires](../../methode/decisions-provisoires.md), M6, qui donne aussi les motifs et ce que coûterait un renversement (« Signalement » y renvoie) ; chacune reste à ratifier par l'utilisateur. « Sert » a le sens (r), au commit c07c6b2 ; « à part » : par une hypothèse de M6. « Rouvre » : ce que l'option toucherait au [journal](../../methode/journal.md), au socle ou aux décisions provisoires. Le module est écrit sous l'option (a) partout, et les corrections qu'elle demande sont faites ; aucune de celles que demanderait une autre option ne l'est.

| N° | Retenue à titre provisoire | Objet et options | Ce que l'option fait à chaque camp | Rouvre | Coût en corrections |
|---|---|---|---|---|---|
| M6-1 | **La logique dans le vide.** (a), comme lecture de travail : N et Sv sont gardées ensemble, le texte du brouillon reste | valoir et exister (D44) : (a) deux notions ; (b) En, être vrai demande un énoncé qui existe ; (c) Vid, la logique ne vaut pas dans le vide | (a) aucun. (b), (c) `G`, avec (c′_tot), Pn_i, Pc partout, (b_L4) ; toutes deux ôtent T10 à `¬G` | (b), (c) : journal, l. 56 ; (b), aussi la l. 64 ; (c), si elle s'entend contre N, les l. 29 et 66 ; Sv, hypothèse qui vient de l'utilisateur, devient fausse | (a) aucun. (b), (c) : T72, tous les modèles à situation vide de M0 à M6, dont le modèle 2 ; si (c) s'entend contre N, le socle |
| M6-2 | **Les mots de M6 dans une base ou une observation.** Non arbitrée. (a) sert de lecture de travail, comme M4-2 (a) et M5-8 : les résultats de M6 sont écrits pour des bases et des observations où n'entrent pas les mots de M6 ; tout résultat qui l'emploie le porte dans son statut. L'extension à `Nombre` (objection Na-13) n'est pas faite : réservée à l'utilisateur (question 5) | mots de M6 dans les bases et les observations : (a) exclus, lecture de travail, `Nombre` (Nb, au registre) lui échappant ; (b) admis dans les observations ; (c) admis aussi dans les bases | (a) aucun. (b) « une chose raisonne » pourrait être établie : Exr, non Exf ; aucun camp n'y gagne une route. (c) aucun trouvé | (b), (c) : M4-2 (a), par symétrie ; (a), en vigueur, et (b) : journal, l. 104 | (b) statut de Exr, T78. (c) T12 (e), donc T74 (a), (b), T75 (a), (a′), (a″), (c), (g), (h), T79 (e), T84 |
| M6-3 | **Les lectures de H1.** (a) : les lectures sont inscrites, aucune n'est élue ; H1_c (« ce qui vaut tient à lui, s'il existe », inscrite par le théiste) et H1_d (inscrite par le nécessitariste) sont ajoutées, sans le mot « littérale » ; les mathématiques à part. À inscrire en plus à D45, sous un nom, avec son refus et son camp, `G` : « s'il n'existait aucun être nécessaire, la logique ne vaudrait pas », lecture la plus proche des mots de l'utilisateur. Fait : H1_F | sens de H1 (D45) : (a) lectures séparées, aucune élue ; (b) H1_u ; (c) H1_p ; (d) la lecture par D18 | (a) aucun. (b) `G`, avec Pn_i, Pc partout, (b_L4). (c) `G`, avec les mêmes et (c′_tot). (d) aucun : H1 est fausse par le mot, que `G` soit vrai ou non. À part : H1_c sert `¬G`, avec Po_c ; H1_d sert les deux ; H1_F donne `G` avec N | (b), (c) : l'entrée H1 du registre. (d) fait perdre à l'utilisateur sa thèse par un choix de mot | (a) aucun. Autres : D45, T73, T74 |
| M6-4 | **Les abstraits.** (a) : le texte du brouillon | sens d'« abstrait » (D46) : (a) prédicat sans axiome ; (b) « existe partout et ne dépend de rien » ; (c) hors du temps ; (d) sans cause ni effet | (a) aucun. (b) « il existe un abstrait » devient `G`. (c) aucun trouvé. (d) K_c vraie par le mot : une prémisse de moins à T75 (a), vers `G` | (b) : contrainte 5, un second nom de « nécessaire ». (c) : D22 et ses décisions provisoires | (a) aucun. (b) à (d) : T75, Abs |
| M6-5 | **Les lectures de « fiable ».** (a) : les cinq lectures de D48, avec Fi_H, sœur de Fi_D, et Fi_Φ (« fiable sur un ensemble `Φ` d'énoncés »), aucune élue ; Fi_N (« on est fondé à s'y fier ») est signalée en remarque, hors de toute route | sens de « fiable » (D48) : (a) lectures séparées, Fi_J dans les routes ; (b) Fi_P ; (c) Fi_D ; (d) Fi_E | (a) aucun. (b) aucun : Exf et Exe changent de poids des deux côtés. (c) `G` : Sds vraie par le mot, T79 (b) n'a plus qu'Exf et Dn ; et Sh équivaut à « rien n'est fiable », T80 (b) tombe ; élire Fi_H, son image, servirait `¬G` : Sh vraie par le mot, et Sds équivaut à « rien n'est fiable ». (d) aucun : Exf devient une thèse sur nos preuves | (c) : l'esprit de la contrainte 9 | (a) aucun. (b) T76 à T81. (c) T79, T80. (d) tout le module après D48 |
| M6-6 | **Le seuil de « fiable ».** (a) : « plus de la moitié », le même seuil dans toutes les prémisses ; la moitié est dite convention. `Erre` suit le texte V-3 bis (correction D-2) : une infinité de justes sauf un nombre fini est fiable, une infinité de faux sauf un nombre fini erre. Le cas d'une infinité de justes et d'une infinité de faux y est classé « erre » par convention, parce qu'il ne fait récrire aucun refus (règle 2) ; les autres textes sont contrôlés aussi, et les routes y sont valides. Lecture de travail, comme M6-2 : aucun membre ne tient cette convention, l'auteur du texte (le théiste) l'a retirée, trois membres veulent le cas non classé et deux non classé pour ce cas seul ; elle n'est gardée que pour son coût, et la règle 2 ne donne pas le sens du mot (question 7). (c), préférée par le sceptique et le moraliste, est écrite à côté : (a) en est le cas `k` = 1/2 | seuil de Fi_J : (a) plus de la moitié ; (b) tous les jugements ; (c) un seuil `k` non fixé, le même partout | aucun trouvé, si le seuil est le même dans toutes les prémisses d'une route ; T80 (d) demande que celui d'Exe ne dépasse pas celui de Vrc, T79 (c), que celui d'Exf ne soit pas au-dessous de celui de Min (D48). Avec un seuil commun, rien ne tombe ; avec des seuils différents d'une prémisse à l'autre, 26 des 27 routes de T79 et T80 tombent, des deux côtés, et seule T79 (e) tient. Que ce soit la moitié est une convention ; qu'une infinité de jugements justes et une infinité de faux comptent comme errer, aussi. Sous (b), Exe s'allège et Vrc s'alourdit : l'effet sur T80 (d) n'est pas tranché ; Exf devient presque intenable, des deux côtés | aucune | (a) aucun. (b) relire Exf, Exe, Vrc ; les preuves tiennent. (c) `Fiable_k` et `Erre_k` dans chaque prémisse, un seul `k` par route |
| M6-7 | **« Garantir ».** (a) : contribuer « en tout ou en partie », coûts écrits (« en partie » rend Gar et Gar_d plus faciles, Gar_n et Gar_0 plus difficiles : une de chaque dans T79 (a) et dans T80 (a)) ; `Assure` est nommé à part et n'entre dans aucune inférence ; quatre sens séparés (contribuer, assurer, établir, autoriser) | sens de « garantir » (D49) : (a) terme premier ; (b) être cause ; (c) viser ; (d) servir de prémisse à une preuve | (a) aucun. (b) Gar devient, avec Pc, Fidep : elle sert les deux, vers `¬G` avec NF. (c) Gar devient Sds, Gar_n devient Dn : (a) et (b) de T79 se confondent, Gar_0 est entraînée par Sh. (d) garantir devient établir, et *établir* une garantie peut être un cercle (T82), des deux côtés | aucune | (b) à (d) : D49, T77, T79 (a), T80 (a), T85 |
| M6-8 | **Admettre ou non une raison fiable.** (a) : rien n'est admis ; Exf et Exe sont traitées ensemble ; l'examen suppose Suivi (ses pas ont été bien suivis), nommé à part, et non Exf | Exf : (a) hypothèse, non admise ; (b) admise | (a) aucun. (b) les deux : retire une prémisse à T79 (a), (a′), (a″), (b), (b″), (c), (d), (h), (i) et à T80 (a), (b′), (c), (i), non aux autres | (b) : la contrainte 8, qui demande que ce soit l'utilisateur | (b) : statuts de T79, T80, T84, T85 |
| M6-9 | **Le doute sur la raison.** (a) : Rj est scindée en Rj1 et Rj2, inscrites avec leur refus, aucune admise. Ne pas admettre Rj1 n'est pas neutre pour l'examen : il suppose son refus (Signalement, point 4 ; question 14) | Rj1 et Rj2 : (a) inscrites, non admises ; (b) admises | (a) aucun. (b) aucun : si les établissements ont un premier, plus rien n'est établi par raisonnement | (b) : tout résultat établi depuis M0 | (b) : l'examen entier |
| M6-10 | **« Personnel » dans D49.** (a) : « qui connaît quelque chose », « qui ne connaît rien », en toutes lettres dans Vrc, Ord, Min_P et leurs sœurs, avec la mention que ces routes valent pour chacune des trois lectures de « personnel » si c'est la même partout | « personnel » dans Min_P, Min_I, Min′_P, Min′_I, Vrc, Ord : (a) la lecture K, en exemple ; (b) écrire chaque lecture | aucun ; les preuves valent pour toute lecture | élire K rouvrirait M4-1 (a′) | (a) quelques mots. (b) un tableau de plus en T78 à T80 |
| M6-11 | **Les mathématiques.** (a) : Mth (toute vérité mathématique vaut dans toute situation) est inscrite avec son refus, non admise ; N reste ce qu'il est, un axiome sur les vérités logiques | mathématiques : (a) Mth inscrite, non admise ; (b) N étendue aux vérités mathématiques | aucun trouvé | (b) : N, axiome du socle | (b) : le socle, T9 et T72 à relire |

## Questions pour l'utilisateur

Aucune réponse n'admet rien d'office. À la fin de chacune, ce qu'elle décide.

1. Dans le néant, « si rien n'existe, alors rien n'existe » serait-il encore vrai ? (M6-1.) Un « oui » garde N et Sv ensemble. Un « non » refuse l'axiome N ; ou, si N est gardé, il dit qu'un néant total est impossible, contre l'hypothèse Sv tirée de ta remarque. Tu as dit « si vide, alors rien n'existe, même pas la logique ni les mathématiques » (journal, l. 56), et « il faut différencier l'existence des substances et des éléments de la logique » (l. 64) : le choix entre ces deux phrases te revient. Pour « deux et deux font quatre », la question se pose à part (question 18).
2. Tu as dit que, sans l'être nécessaire, « la logique ou les maths n'existent pas ». Voulais-tu dire que nos raisonnements seraient faux s'il n'existait pas ; que quelque chose doit porter leur validité, toujours la même chose ou non ; seulement que, s'il existe, ce qui vaut tient à lui ; ou que la logique est elle-même une chose, qui dépend d'une autre ? (M6-3.) La première lecture, H1_F, la plus proche de tes mots, donne `G` d'emblée, jointe à N : l'admettre, c'est affirmer `G`. La deuxième, H1_r, H1_p ou H1_u, est une prémisse de routes vers `G`, qui en demandent d'autres. La troisième, H1_c, ne mène pas à `G` ; avec Po_c, elle mène à `¬G`. La quatrième, H1_d, est une prémisse de routes vers les deux camps, qui en demandent d'autres.
3. Une loi de la nature, une phrase vraie, un bien : sont-ce des choses, ou des façons de parler des choses ? (M6-4, K_e, En, En_V.) « Des choses » ouvre des routes vers `G`, qui demandent d'autres prémisses ; « des façons de parler » les ferme et ne donne à elle seule aucun camp.
4. Si des nombres existaient dans toute situation, sans dépendre de rien, dirais-tu « alors Dieu existe » ? (T75, D1.) D1 le dit. Un « non » demande de changer D1, ou d'y ajouter une condition.
5. Un constat peut-il montrer qu'un nombre existe ? Et qu'une chose raisonne ? (M6-2, Na-13.) Un « non » met la prémisse correspondante hors d'atteinte de l'observation : K_e pour les nombres, qui sert `G`, et Nb, sa contraire ; Exr, qui ne sert aucun camp seule.
6. Quand tu fais confiance à ta raison, veux-tu dire qu'elle tombe juste le plus souvent, qu'elle le ferait en toute situation, qu'elle a été faite pour cela, que c'est prouvé, ou que tu as le droit de t'y fier ? (M6-5.) La réponse fixe le sens de « fiable » dans tout le module.
7. Si l'on dit « le plus souvent », est-ce plus de la moitié, ou une autre part ? Et si une raison jugeait juste une infinité de fois et faux une infinité de fois, dirais-tu qu'elle se trompe, qu'elle est fiable, ou ni l'un ni l'autre ? (M6-6 ; [débat](debat.md), verdicts définitifs, partie 3.) Aucun camp n'y gagne, si la part est la même partout.
8. Une raison qui tombe juste a-t-elle besoin de quelque chose qui y contribue ? Et de quelque chose qui l'empêche de se tromper ? (Gar, `Assure`.) Ce sont deux demandes : seule la première est dans les routes écrites.
9. Une chose qui aurait pu ne pas exister peut-elle être ce garant ? (Gar_n.) Un « non » donne : seul un inévitable garantit. Avec un « oui » à la première demande de la question 8 et à la première de la question 13, il mène à un inévitable, et à `G` avec Pn_i, Pc partout et (b_L4). Un « oui » ferme cette route et ne donne à lui seul aucun camp.
10. Une origine sans dessein peut-elle donner une raison qui tombe juste ? (Sds.) Un « non » donne Sds, qui ne mène à `G` qu'avec Exf et Dn. Un « oui » n'exclut pas un dessein.
11. Si Dieu existe, une raison peut-elle se tromper au moins une fois sur deux ? (Vrc, Ord.) Un « non », joint à une seule raison de cette sorte, mène à `¬G` (T80 (d), (d′)). Un « oui » ferme cette route ; il ne dit pas que Dieu existe.
12. Si Dieu existe, *toute* raison qui tombe juste tient-elle à lui, ou a-t-elle été voulue ? (Gar_d, Dv.) Un « oui » est une prémisse de routes vers `¬G`, qui demandent aussi une raison fiable, et Gar_0 ou Sh. Un « non » les ferme ; il ne dit pas que Dieu existe.
13. Admets-tu qu'une chose au moins juge juste plus d'une fois sur deux ? Et qu'une chose au moins se trompe au moins une fois sur deux ? (Exf, Exe ; M6-8.) Chacune est une prémisse de routes vers les deux camps. L'examen n'a besoin ni de l'une ni de l'autre pour que ses preuves tiennent.
14. Un énoncé démontré par une raison dont on n'a pas prouvé la fiabilité est-il établi ? (Rj1 ; M6-9.) Un « non » donne Rj1 ; il n'arrête tout, dans les deux camps, qu'avec Rj2 et si les établissements ont un premier.
15. Quand tu demandes une garantie, demandes-tu qu'elle *existe*, ou que nous puissions *l'établir* ? (D49, D50.) T82 vise la seconde demande, non la première.
16. Un contrôle fait par un autre agent du même modèle suffit-il pour écrire DÉMONTRÉ au registre ? ([Débat](debat.md), verdicts définitifs, partie 3, D-21.) Un « non » demande un lecteur extérieur, ou un autre statut ; il touche tous les modules. Le vérificateur propose un autre texte pour le registre (R-8, non reporté) : le contrôle par un autre y est dit à part, et son absence ne retire pas le statut.
17. Admets-tu les définitions D44 à D50, une fois corrigées ? Un refus fait tomber les résultats qui emploient la définition refusée, dans les deux camps.
18. Une vérité mathématique, comme « deux et deux font quatre », vaut-elle dans toute situation possible ? (Mth ; M6-11.) Un « oui » donne Mth ; un « non », qu'une vérité mathématique au moins aurait pu être fausse. Aucun camp trouvé, d'aucun côté. N, qui ne parle que des vérités logiques, ne bouge pas.

La question sur le maintien du cinquième philosophe, posée en M5 (n° 10), reste ouverte ; la partie 7 des verdicts définitifs du [débat](debat.md) y ajoute le constat de M6.

## Points ouverts

- Un sens de « porter » et de « garantir » qui dise plus que « tenir à », sans trancher.
- Une mesure qui permettrait d'écrire l'argument par les probabilités, et son miroir, sans choisir la mesure d'après la conclusion.
- Un appui pour Exf, que les deux camps emploient, et pour les prémisses qui servent les deux dans des routes différentes : Exe, Exfc, Sds, Dn, Tri, Exh, V_R, H1_d. Pour Gar, Gar_n, Gar_F, Gar_nF, Gar_N, Sds_c, Sds_F, Min, Min_P, Min_I, Tri_0, Exec, Dn_r, Exfs, H1_r, H1_p, H1_u, H1_F, Vid, En, Po_n, Pd_F, K_e, K_i, K_c, K_F, En_V d'un côté ; pour Gar_d, Gar_0, Dv, Dv_n, Sh, Sh_0, Min′, Min′_P, Min′_I, Cg, Lim_J, Vrc, Vrc_B, Ord, NF, Fidep, Fsc, Uf, Pd, Po_c, NecK, K_0, K_p, K_a de l'autre. La longueur des listes ne mesure rien.
- Un dessein dont la fin soit de juger juste, et non seulement qu'une chose existe : D31 ne l'écrit pas.
- Déduire, et pas seulement juger : non formalisé. Connaître des énoncés ou des possibles, transmis par M4 : `Juge` n'en donne que la moitié, tenir pour vrai.
- Les énoncés dont la vérité varie (T30 (c2)) et le statut des instants (M3) : seul le schéma T75 leur est appliqué.

## Reste à contrôler

- Fait à la main seulement, sans script : la liste est aux [résultats](resultats.md), « Contrôle mécanique ».
- Le mot « chose étrange », dans le critère des coûts, n'est pas défini : que K_p soit métaphysique et Lim_J épistémique n'est pas tranché.
- La lecture au sens (r) de la table A, faite à la main contre le registre au commit c07c6b2.
- Les noms Gar_d, Gar_0, K_0, choisis libres au registre, à relire avec les notations existantes.

## Transmis à la suite

[Index](index.md), « Renvoyé à plus tard ».

## Reports

Faits par le formalisateur : deux refus ajoutés à la table A de [M5](../m5/hypotheses.md) (D-20) ; ce que DÉMONTRÉ suppose, au [registre](../../socle/registre.md), et la phrase périmée du [bilan de M0](../m0/bilan.md) (D-21). Les énoncés de M6 sont au registre et au lexique à titre provisoire (c48025c), relus par le vérificateur ([registre](tour2/verificateur-registre.md)) et corrigés. Hors de ses fichiers : le sommaire, le journal, les fiches de la population (D-22).
