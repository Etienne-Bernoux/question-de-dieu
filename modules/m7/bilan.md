---
title: "Question de Dieu : M7, bilan"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, bilan]
status: draft
updated: 2026-12-24
---

# M7, bilan, décisions et reports

## État

**Brouillon corrigé (2026-12-24).** Attaqué par les cinq membres et contrôlé par le vérificateur ([débat](debat.md)) dans sa forme antérieure aux corrections D-1 à D-30, reportées ensuite par le formalisateur et contrôlées dans la borne du [recontrôle](tour2/verificateur-recontrole.md). Le report des corrections que celui-ci demande n'est pas recontrôlé. Les décisions M7-2 à M7-12 sont arbitrées à titre provisoire ([décisions provisoires](../../methode/decisions-provisoires.md), section M7) ; M7-1 et M7-13 ne le sont pas, et (a) de M7-1 sert de lecture de travail. L'inscription au registre et au lexique est provisoire (commit `4d96817`) : aucune hypothèse n'y est admise.

## Validité

Les scripts versés du vérificateur ([résultats](resultats.md), « Contrôle mécanique ») n'ont trouvé aucun échec dans leurs bornes. Un contrôle borné n'est pas une preuve. Valide n'est pas solide : aucune prémisse propre à M7 n'a reçu d'appui.

## Ce que le module établit

Si D51 à D58 sont admises, et SOUS les lectures que le statut nomme.

| Énoncé, en bref | Résultat | Sous quelles hypothèses |
|---|---|---|
| Les mots de M7 n'ajoutent aucun énoncé ancien | L20 | lecture de travail M7-1 |
| Du même constat, un but ou aucun, chaque camp a une route ; tout tient dans le « si » | L21 | aucune |
| Les quatre lectures D, A, Fo, V, et l'obligation O, à part, sont séparées ; `G` et `¬G` laissent les trente-deux cas ouverts | T86 | aucune ; avec `G`, pour D, lecture M4-2 (a) |
| Le but de chaque chose, celui d'une seule et celui du tout sont trois énoncés | T87 (a), (b) | aucune |
| Ce qui donnerait un but au tout en est une partie | T87 (c) | Lim_F1c, Lim_F1e, Acyc |
| Aucun être nécessaire qui vise ôte un donneur ; être sans cause ôte un receveur ; ni `G` ni `¬G`, sur une chose causée, ne donne ni n'ôte un but | T88 | (b) : Lim_F1c ; (e), (f) : celles de leur ligne |
| `G`, ou `¬G`, par la présence ou l'absence d'un but | T89 | celles de chaque ligne |
| `G`, ou `¬G`, par qui donne le but, à quoi, et par le but que l'on prend (T90 (e) avec Aut_n) ; T90 (a) et (e) donnent aussi qu'un être nécessaire vise | T90 | celles de chaque ligne |
| `G`, ou `¬G`, par la fin dernière ; un but donné ne donne pas de fin dernière | T91 | celles de chaque ligne ; (c) : aucune |
| `G`, ou `¬G`, par l'obligation (T92 (a) avec Ov_e) ; Np et « une chose affirme à qui lui demande sa preuve » donnent une obligation, sans camp | T92 | celles de chaque ligne ; pour le texte de Np, un pont |
| `G`, ou `¬G`, par la parole ; un but donné par ce qui est bon n'est par cela seul ni bon, ni dû, ni pris, ni su | T93 | celles de chaque ligne ; (e) : aucune |
| Ce que devient le but pour chaque position ; `G`, H3_F et H4_V ne donnent aucun but dans `r` | T94 | celles de chaque ligne ; la table est une lecture de positions |
| La détresse et le soulagement ne sont prémisses de rien | T95 | aucune |
| Routes inscrites d'après le débat, et routes par Fo | T96 | celles de chaque ligne |

Aucune route n'a ses prémisses établies.

## Ce que le module n'établit pas

- Ni `G`, ni `¬G`.
- Que l'existence, la nôtre ou celle de tout, ait un but, en aucune lecture ; ni qu'elle n'en ait pas.
- Laquelle des lectures de « but » est la bonne. Aucune n'est élue.
- Que « sans Dieu, rien n'a de but », ni « avec Dieu, aucun but n'est à nous ». Les deux sont inscrites (Sans_L, Avec_L, et leurs formes en `_P`), avec leur refus, et aucune n'a d'appui.
- Que quelqu'un soit tenu à quoi que ce soit ; ni Np, ni son origine.
- Qu'un Dieu bon et personnel donne à lui seul un but dans `r`, ni bon, ni dû, ni su : Bf, Ob_D et une parole sont des ponts possibles, H3_F exercée dans `r` et H4_V dans `r` s'y ajoutent.
- Que vivre avec l'une des options coûte plus que vivre avec l'autre (M9).
- Qu'il n'y ait pas d'autre route.

## Ce que le module suppose

- La lecture de travail M7-1 ; les décisions provisoires listées aux [prémisses](premisses.md).
- Que « viser » se dise d'une chose, non d'un état de choses (D31).
- Que l'on parle d'une situation, `r`, sans temps : un but perdu, ou acquis, n'est pas écrit.

## Ce que chaque cas donne à vivre

Contrainte 3 : ce que vivre avec une option donne ne prouve rien, d'aucun côté (T95). Aucune ligne n'est un argument. Une ligne dit ce qui change pour qui vit avec l'énoncé, selon qu'il est vrai ou faux, sans plus que l'énoncé. Chaque case peut être reçue comme une perte ou comme un soulagement ; le formalisateur ne dit pas lequel est commun.

| Énoncé | Un être nécessaire vise | Il en existe, aucun ne vise | Il n'en existe pas | `G` suspendue |
|---|---|---|---|---|
| Eb_D vrai | être là en vue de quelque chose que l'on n'a pas choisi, peut-être sans le savoir, de cet être ou d'un autre ; ce peut être un bien, ou un mal | la même chose, d'un donneur non nécessaire : parents, communauté | la même chose, d'un donneur non nécessaire : parents, communauté | être là en vue de quelque chose, sans savoir si le donneur peut être nécessaire |
| Rb_D (Eb_D faux) | n'être là en vue de rien, alors qu'un être nécessaire vise | n'être là en vue de rien | n'être là en vue de rien | n'être là en vue de rien |
| Eb_A vrai | se proposer quelque chose, en accord ou en conflit avec ce que cet être ou d'autres visent | se proposer quelque chose, en accord ou en conflit avec ce que d'autres visent ; aucun d'eux n'est nécessaire | de même | se proposer quelque chose, sans savoir si un être nécessaire vise aussi |
| Rb_A | ne rien se proposer | ne rien se proposer | ne rien se proposer | ne rien se proposer |
| Eb_Fo vrai | être utile à autre chose ; savoir par quoi l'on a été causé ne le dit pas | de même | de même | de même |
| Rb_Fo | n'être utile à rien d'autre | de même | de même | de même |
| Eb_V vrai | une chose est bonne ; il reste à savoir si c'est par cet être (M5) | une chose est bonne ; il reste à savoir par quoi, ou par rien (M5) | de même | une chose est bonne ; il reste à savoir par quoi, ou par rien |
| Rb_V | aucune chose n'est bonne, cet être compris ; aucune n'est mauvaise par cela seul | de même | aucune chose n'est bonne ; aucune n'est mauvaise par cela seul | de même |
| Eb_O vrai | être tenu, peut-être envers lui, peut-être envers d'autres, peut-être envers personne | être tenu, peut-être envers d'autres, peut-être envers personne | de même | être tenu, sans savoir envers qui |
| Rb_O | n'être tenu à rien, même envers lui | n'être tenu à rien | n'être tenu à rien | n'être tenu à rien |
| Espérer | que ce qui est visé soit un bien, et craindre qu'il ne le soit pas ; rien ne garantit qu'un but aboutisse ou dure : il y faudrait que cet être soit bon et l'ait promis | de ce que d'autres font, non d'un dessein nécessaire ; rien de nécessaire ne garantit qu'un but aboutisse, et ce que des choses non nécessaires assurent peut manquer | de même | espérer sans pouvoir dire de qui cela dépend au dernier terme |
| Le tort que nul n'a vu | peut être vu et réparé, si cet être connaît, veut et peut le faire ; la question « pourquoi l'avoir laissé ? » se pose alors (M8) | peut avoir un témoin ; aucun être nécessaire n'en vise la réparation ; réparé si quelqu'un l'apprend et le veut, ou non | sans réparation, sauf si quelqu'un l'apprend | ne pas savoir s'il a un témoin |

Qui suspend `G` ne sait pas laquelle des trois premières colonnes décrit sa situation.

## Routes par camp

Tables A à D des [hypothèses](hypotheses.md) ; routes de T89 à T96 des [résultats](resultats.md).

Le nombre des routes dépend du découpage, et celui des prémisses que la conclusion rend vraies dépend de l'écriture ; aucun n'est donné. La symétrie se juge paire par paire.

Toute route qui part d'un constat `P` est un cas de L21, sa conditionnelle étant tirée des autres prémisses. Ce que T90 à T93 ajoutent n'est pas une route de plus : c'est un motif pour le « si », que l'on peut discuter. Toute route vers `G` a une prémisse fausse dans la situation unique et vide, et toute route vers `¬G` en a une fausse dans le modèle 1, comme de toute route valide.

Aut_n, Ac_D, Prov, Fdn, Ov_e, Ov_F et Par_n, vers `G`, et Ch_D et Lim_F1c, vers `¬G`, *telles qu'écrites*, disent plus que leur conclusion n'en demande. De même en T96 : vers `G`, Ac_N, Np, Cc et « ce qui a un but donné n'en prend aucun » (route R-6) ; vers `¬G`, Ac_D, le pont, Lim_F1c, Lim_C1c, Np, Cc et Lim_Dit. Toute route se récrit sans cet excès ; il est à la charge de qui garde la forme forte. D'autres prémisses, à l'inverse, sont rendues vraies par la conclusion même : qui les emploie a à leur donner un appui pris hors d'elle. L'excès charge un côté, le cercle charge l'autre ; l'écriture fait passer de l'un à l'autre, et ni l'un ni l'autre ne mesure une force.

Telle qu'écrite, T90 (b′) a des prémisses équivalentes à sa conclusion ; (a′) le devient dès qu'on y borne Aut_n à `¬G`.

| Vers `G` | Vers `¬G` | Le point qui les sépare |
|---|---|---|
| T89 (a) : il y a un but ; sans être nécessaire, il n'y en aurait pas | T89 (b) : il y a un but ; avec lui, il n'y en aurait pas | ce que son existence change au but |
| T89 (c) : il n'y a pas de but ; sans lui, il y en aurait un | T89 (d) : il n'y a pas de but ; avec lui, il y en aurait un | de même |
| T90 (a), avec Aut_n : il y a un but donné, et seul du nécessaire en donne | T90 (b) : il y a un but donné, rien de nécessaire n'en donne, or il le devrait | qui donne ? |
| T90 (a′) : sans lui, un but quand même, et seul du nécessaire en donne | T90 (b′) : avec lui, un but de lui, et il n'en donne pas | de même, sous condition |
| T90 (c) : une chose n'a pas de but donné | T90 (d) : toute chose en a un | tout a-t-il un but donné ? |
| T90 (e), avec Aut_n : qui prend un but en a reçu un, et seul du nécessaire en donne | T90 (f) : qui en a reçu un de lui n'en prend pas | le but reçu et le but pris |
| T91 (a) : une fin dernière, et elle est nécessaire | T91 (b) : une chose sans fin dernière, or avec lui tout en aurait une | où s'arrête « en vue de quoi » |
| T92 (a), avec Ov_e : on est tenu en vertu d'une chose qui existe, et seul le nécessaire oblige | T92 (b) : on est tenu, rien de nécessaire n'oblige, or il le devrait | qui oblige ? |
| T93 (a) : quelqu'un a dit un but, et seul du nécessaire le peut | T93 (b) : quelqu'un n'a rien reçu de lui, or il l'aurait dû | la parole, ou le silence |

Seules T89 (a) et (b), (c) et (d) sont des miroirs exacts ; les autres paires se répondent sans l'être. Sœurs inscrites en T96 : R-1 pour T91 (a), R-2 pour T93 (a), R-3 pour T90 (e), R-4 pour T91 (b), R-5 pour T93 (b), R-6 pour T90 (f), R-7 pour T90 (b″) ; T96 dit lesquelles sont à la même mesure. R-9 et R-10 ont chacune la leur, à la même mesure. Aut_d et Aut_0 équivalent ensemble à Avec_D, Ov_d et Ov_0 à Avec_O ; Aut_n est strictement plus forte que Sans_D, et Ov_e avec Ov_F que Sans_O.

**Où le but ne travaille pas** : T90 (c) et (d), où il ne sert qu'à dire « causé » ou « contingent », par Lim_F1c ou Prov. Les autres ont besoin du mot.

## Points à trancher

« Sert » a le sens (r) ; « à part » : par une hypothèse de M7 ; « non cherché » : la colonne n'a pas été examinée. « Rouvre » : ce que l'option toucherait au journal, au socle ou aux décisions provisoires. La dernière colonne donne l'arbitrage provisoire, qui n'admet rien.

| N° | Objet et options | Ce que l'option sert | Rouvre | Coût en corrections | Provisoire |
|---|---|---|---|---|---|
| M7-1 | **Les mots de M7 dans une base ou une observation.** (a) exclus ; (b) admis dans les bases ; (c) admis dans les seules observations ; (c′) `Affirme` seul, voir ci-dessous | (a) aucun ; elle garde L7 à `G`, par T12 (e). (b) ôte L7 à `G` tant que T12 (e) n'est pas refait. (c) les deux, à part. (c′) non cherché | (b) : M4-2, M5-8, M6-2 ; (c) : les mêmes, pour les observations ; (c′) : M6-2, non examiné | (a) aucun. (b) : T12 (e), L20, tous les modèles où un être nécessaire porte un mot de M7. (c) : T92, Eb_A, Eb_Ac, Exa. (c′) : statut d'Exa, T92 (c), (d) | non arbitrée ; (a), lecture de travail |
| M7-2 | **« But ».** (a) quatre lectures, aucune élue ; (b) D, but donné ; (c) A, but pris ; (d) Fo, fonction ; (e) V, ce qui vaut. L'ancienne option (f) est passée en M7-6 (d) | (a) aucun. (b) à (e) aucun camp trouvé : chaque lecture garde une route de chaque côté (T89) | (c), (d), (e) : s'éloignent du journal, l. 140 | (a) aucun. (b) à (e) : T87 à T94, selon la lecture | (a) |
| M7-3 | **Un but sans auteur.** (a) la fonction, à part (D53) ; (b) un dessein peut n'être celui de personne ; (c) `Tend`, voir ci-dessous | (a) aucun. (b) les deux, à part : Prov plus facile à tenir, Has et Rb_D plus difficiles. (c) aucun camp trouvé par son auteur | (b) : D31, M4-8 | (a) aucun. (b) : D31, D51, D53, D57, T53, T55, T87, T88, T90. (c) : D53 bis, une lecture de plus en T86 et T89 | (a) |
| M7-4 | **Prendre un but.** (a) un mot, `Adopte` ; (b) deux mots, « se donner » et « faire sien » | (a) aucun. (b) les deux, à part : avec « faire sien », Ac_D devient vraie par le mot, ce qui allège T90 (e) vers `G` ; avec « se donner », Inc_N est plus facile à tenir, vers `¬G` | rien | (a) aucun. (b) : D52, Eb_A, Ac_D, Inc_N, Ob_A, T86 | (a) : un mot, `Adopte`, coïncider n'étant pas adhérer |
| M7-5 | **« Est bon ».** (a) `Bon`, de M5 ; (b) un mot propre, sans axiome ; (c) `BonPour(y, z)` | aucun camp trouvé | (c) : un mot que M5 a signalé sans l'inscrire | (a) aucun. (b), (c) : D54, Eb_V et ses sœurs | (a) ; `BonPour` en remarque |
| M7-6 | **De quoi demande-t-on le but ?** (a) portées séparées : « une chose » dans les routes qui partent d'un but, « une chose contingente » ajoutée à D55 ; (b) toute chose ; (c) le monde-chose ; (d) la question ne se pose pas du tout, voir ci-dessous | (a) aucun. (b) `¬G` : Eb_D devient Ch_D, qui le sert avec Lim_F1c ; et `G`, à part. (c) aucun trouvé ; demande Mo, hypothèse de M4 non admise. (d) non cherché | (d), première thèse : refus de Mo (M4) | (a) aucun. (b), (c) : T86, T89, T90, T91. (d) : D55, T86, et Mo pour la première thèse | (a) |
| M7-7 | **« Être tenu ».** (a) `Doit`, à deux places, terme premier, `EnVertu` à trois ; (b) `Tenu(y)`, à une place ; (c) « être tenu », c'est « ce serait bien » | (a), (b) aucun. (c) les deux, à part : Np et Exa donneraient Exb | (b), (c) : M5-9 ; (c) : D38 | (a) aucun. (b) : D56 perd l'obligation non remplie. (c) : T86, T92, T93 (c), (d) | (a) ; `Tenu` non élargi |
| M7-8 | **Une fin qui serait un état de choses.** (a) non écrite ; (b) `Vise`, ou `Doit`, prend aussi un énoncé | aucun camp trouvé | (b) : D31 | (a) aucun. (b) : D31, D51, D52, D57, Bf, Sds ; pour `Doit` seul, D-14 | (a) pour `Vise` et `Adopte` ; pour `Doit`, (a) comme lecture de travail |
| M7-9 | **Np.** (a) catégorique ; (b) sous condition, Np_c ; (c) règle, Np_r | (a), (b) les deux, à part, avec Exa ou Exa_c. (c) aucun | (b), (c) : la fiche du moraliste | (a) : inscrire Np au registre. (b) : T92 (c). (c) : T92 (c), (d) restent, et personne n'en tient toutes les prémisses | les trois inscrites, aucune élue |
| M7-10 | **Promesse, commandement.** (a) la parole seule, D58 ; (b) deux mots de plus, sans rien y mettre de dû | (a) aucun. (b) aucun trouvé | rien | (a) aucun. (b) : D58, une section d'hypothèses avec ses sœurs, T93 | (a) |
| M7-11 | **Examiner est-il affirmer, et se proposer un but ?** (a) rien n'est inscrit ; (b) inscrit, et, pour Eb_A, que l'examen compte comme une chose | (a) aucun. (b) les deux, à part | (b) : demande M7-1 (c) | (a) aucun. (b) : refus d'Eb_A, d'Eb_Ac, d'Exa ; statuts de T90 (e), T92 (c), (d) | (a) |
| M7-12 | **« Un Dieu bon et personnel ».** (a) `G` seul, H3_F et H4_V nommés là où ils travaillent ; (b) `G` avec H3_F et H4_V partout ; (c) une autre lecture de H3 ou de H4 | (a) aucun. (b) `¬G` plus facile ; à part. (c) selon la lecture | (b) : D1, M4-4, M5-4 | (a) aucun. (b) : toutes les formes « s'il existe un être nécessaire ». (c) : T94 | (a), avec trois cas |
| M7-13 | **Le cinquième philosophe**, « centré sur la morale et le sens ». (a) il reste ; (b) il reste, et prend position sur le but ; (c) il se retire | aucun camp | (c) : journal, l. 80 | (a), (b) : sa fiche. (c) : population, et Np n'a plus de tenant | non arbitrée, réservée à l'utilisateur |

**M7-1 (c′), option écrite, non adoptée.** Critère : « est admis comme observation, sous réserve, ce dont la négation est démentie par l'acte de l'affirmer. » Argument contre (a) : qui écrit « rien n'affirme » l'affirme. Il ne porte que sur `Affirme`, ni sur Exa_c, ni sur Eb_O, ni sur Eb_A ; il atteint peut-être « juger », donc M6-2. Limite : le critère donne « une chose affirme », énoncé existentiel, alors qu'une observation est un énoncé atomique ou sa négation (journal, l. 74) ; il y faudrait une chose nommée, que le critère ne donne pas. « Juger », mot de même espèce, n'est pas examiné. Colonne « sert » : « non cherché ». Effet sur M6-2 : « non examiné ». Si une observation `Affirme(a)` était admise : Exa serait établie sous réserve, et T92 (c) sous Np_f seule ; Exa_d et Exa_cd ne le seraient pas ; T12 (e) et L7 ne seraient pas touchés, par lecture de leurs dépendances, non contrôlée par script ; M6-2 serait à refaire.

**M7-3 (c), `Tend(y, z)`, option écrite, non inscrite.** « Ce que fait `y`, par ce qu'il est, va vers ce que `z` existe ou dure, que quelque chose l'ait visé ou non ; `z` peut être `y`. » Proposée par le nécessitariste, puis retirée par lui. Aucun axiome ; aucun camp trouvé par son auteur. C'est une lecture de plus, donc T86 et T89 à étendre. Son refus ne fait aucune contradiction ; coût épistémique : dire ce que fait un vivant qui se maintient.

**M7-6 (d), deux thèses à séparer, non adoptées.** « Le tout n'est pas une chose » : c'est le refus de Mo, hypothèse de M4. « Un but ne lui manque pas » : « n'a pas de but » est une négation, non un manque. Colonne « sert » : « non cherché ».

## Questions pour l'utilisateur

Aucune réponse n'admet rien d'office. À la fin de chacune, ce qu'elle décide, d'un côté et de l'autre.

1. Quand tu demandes « quel est le but de l'existence ? », demandes-tu ce pour quoi nous avons été faits, ce que nous nous proposons, à quoi nous sommes utiles, ou si une chose est bonne ? (M7-2.) Aucun camp n'y gagne.
2. Le but de *quoi* : le tien, celui de chacun, celui de l'espèce, celui de tout ce qui existe ? Et la question s'applique-t-elle à chacun ? (M7-6.) Un but de tout n'en donne pas un à chacun, et l'inverse non plus. Aucune réponse ne donne `G` ni `¬G`.
3. Des parents qui veulent un enfant en vue de quelque chose lui donnent-ils un but ? (Aut_n.) Un « non » a deux raisons possibles : seul un être nécessaire en donne (Aut_n), ou « donné » n'est pas le bon mot (D51 refusée) ; dis laquelle. La première, avec un seul but donné, mène à `G` ; la seconde ne donne aucun camp. Un « oui » n'exclut pas un second donneur : Aut_n perd son motif, elle n'est pas réfutée, et aucun camp n'en sort.
4. Pourrait-on se proposer quoi que ce soit, si personne ne nous avait faits en vue de quelque chose ? (Ac_D.) Un « non » est une prémisse d'une route vers `G`. Un « oui » ferme cette route, ne donne aucun camp et n'exclut pas un but reçu.
5. Si Dieu t'avait fait en vue de quelque chose, pourrais-tu encore te proposer quoi que ce soit, même cela ? (Inc_N.) Un « non » est une prémisse d'une route vers `¬G`. Un « oui » ferme cette route et ne donne aucun camp.
6. Si Dieu existe, chaque chose a-t-elle été voulue par lui en vue de quelque chose ? (Tb_N, Don_N.) Un « oui », avec une seule chose sans but venu de lui, mène à `¬G`. Un « non » écarte la route par Tb_N, non celle par Don_N ; il s'entend « je n'admets pas ce « si » », sans quoi il affirmerait `G`.
7. Si l'on t'a fait en vue de quelque chose, le dois-tu ? Et si cette chose est mauvaise ? (Ob_D, Bf.) Un « oui » est un pont du but au devoir, sans camp ; un « non » le refuse, sans camp non plus.
8. « Être tenu de faire quelque chose » est-il autre chose, pour toi, que « c'est bien » ? (M7-7 ; déjà posée en M5.) Un « oui » garde les deux mots ; un « non » ramène l'obligation à M5, où elle devient une prémisse sur le bien, qui travaille dans les deux camps.
9. Celui qui affirme et, interrogé, ne donne ni preuve ni aveu qu'il n'en a pas, manque-t-il à un devoir, ou n'a-t-il seulement rien établi ? (M7-9.) La première réponse donne, avec un pont, une obligation dont il faudra dire d'où elle vient ; la seconde garde Np_r seule. Aucun camp ne l'a d'avance.
10. Un dessein peut-il n'être celui de personne ? (M7-3 ; déjà posée en M4.) Un « oui » change Prov dans un sens et Has dans l'autre ; un « non » garde D31. Aucun camp n'en sort seul.
11. Admets-tu les définitions D51 à D58 ? Un refus fait tomber les résultats qui emploient la définition refusée, dans les deux camps.
12. **M7-13.** Le cinquième membre reste-t-il ? Si oui : Np garde un tenant, et l'examen une voix qui tient un devoir sans se prononcer sur `G`. Si non : Np reste écrite, sans tenant ; aucun camp n'y gagne de route.
13. « Rien n'affirme » : peux-tu l'écrire sans l'affirmer ? Si tu juges que non : M7-1 (c′) a son appui, et une chose au moins affirme, sous réserve ; demande-toi alors si « rien ne juge » est dans le même cas. Si tu juges que oui, ou que cela ne prouve rien : (a) tient, et Exa reste une hypothèse.
14. Le but du tout : la question a-t-elle un sens ? Si oui : tu comptes le tout parmi ce qui peut avoir un but, et M7-6 reste ouverte. Si non : dis laquelle des deux raisons est la tienne. « Le tout n'est pas une chose » engage le refus de Mo (M4) ; « il n'a pas de but, et cela ne lui manque pas » n'engage rien sur `G`.
15. Peut-on te devoir un état de choses, et non une chose ? Si oui : `Doit` prend M7-8 (b), et « tu devrais prouver ce que tu dis » s'écrit sans détour. Si non : l'obligation porte sur ce que quelqu'un doit à quelqu'un, et Np demande un pont.
16. Quand tu demandes si la vie a un but selon que Dieu existe ou non, veux-tu dire un être nécessaire, ou un être nécessaire qui veut quelque chose ? (M7-12.) Les deux se séparent : le premier peut exister sans rien viser. Aucun camp n'y gagne sur `G` ; la réponse dit laquelle des deux questions est posée.

## Points ouverts

- Un appui, pris hors de leur conclusion, pour Aut_n, Par_n d'un côté, Aut_d, Tb_N, Fdt, Ov_d, Par_d, Inc_N de l'autre ; pour les prémisses que les deux camps emploient, Eb_L, Rb_L, Np, Ob_D, Ob_A, Nob, Ac_N, Fdn, Fdm, Ov_e, Ov_F, Lim_Dit, Lim_Af.
- L'origine de Np : le moraliste dit ne pas la savoir.
- Qu'un but dure, ou cesse avec celui qui l'a : aucun temps n'est écrit.
- Un degré : un but plus important qu'un autre, une vie plus réussie.
- Une chose qui serait sa propre fin (`Vise(x, y, y)`) : permise par D31, sans traitement propre.
- Lire le salut, ou le bonheur, dans l'une des lectures, ou comme un mot de plus.
- D-13 : le texte du débat fait suivre GP_F de T91 (a), T92 (a), T93 (a) ; le vérificateur (E-10) dit le contraire. Le texte du vérificateur est reporté.
- D-18 : la table existentielle était dans les hypothèses ; elle est ici, et les hypothèses y renvoient.
- D-29 : les quatre extensions non valides ne sont écrites que comme NON VALIDES, avec leur contre-modèle.
- D-19 : routes complètes du naturaliste, trois suivent de ses thèses (contrôlé dans la borne du recontrôle), sa réplique en nommait deux.

## Reste à contrôler

- Le report des corrections demandées par le [recontrôle](tour2/verificateur-recontrole.md) : les textes demandés sont contrôlés dans leur forme encodée, leur report ne l'est pas.
- NON CONTRÔLÉ au recontrôle : les chaînes infinies, les choix successifs, L20, D55 et la lecture du tout hors des modèles de T87, T12 (e), L7 et M6-2 sous M7-1 (c′), les camps au-delà de trois énoncés inscrits en plus de l'énoncé cherché, les coûts et leur type.
- La table des positions de T94, par chacun des cinq membres.
- Les provenances : Np est au registre depuis `4d96817`, sans être élue ; la formule « sans Dieu, tout est permis » est sans source vérifiée.
- Les noms Don_L, Don_N, Exa, Par_n, choisis libres au registre, à relire avec les notations existantes.

## Transmis à la suite

- **M8** : l'argument du silence (T93 (b), Par_s, Par_d) ; un but donné qui serait un mal (T93 (e)) ; Tb_N devant une chose nuisible ; Nob et le malheur sans fruit ; ce qu'un donneur bon, avec Lim_BM, ne veut pas pour soi (Th-13, point 2) ; « “vaut la peine” compare ce qu'une chose vaut et ce qu'elle coûte », que rien ici n'écrit.
- **M9** : les coûts des refus de M7, classés et non comparés ; la table « Ce que chaque cas donne à vivre », qui n'est prémisse de rien (T95).

## Reports

Aucun fait hors de ce dossier : registre, lexique, sommaire, journal et fiches sont inchangés. À faire si le module est retenu : inscrire D51 à D58, L20, L21, T86 à T96, les hypothèses de M7, et Np.

## Corrections reportées (2026-12-24)

| N° | Fichiers | Fait | Reste |
|---|---|---|---|
| D-1 | définitions, hypothèses, prémisses, résultats, bilan | textes V-1 à V-5, V-7 à V-14 ; V-6 sans objet | contrôlé dans la borne du recontrôle |
| D-2 | définitions | D51 : convention, fin de qui vise, trois cas | rien |
| D-3 | définitions, bilan | D52 : coïncider n'est pas adhérer ; « faire sien » non écrit | rien |
| D-4 | définitions, hypothèses, résultats, prémisses | D53, Cc, modèles de remplacement pour Fo | contrôlé dans la borne du recontrôle |
| D-5 | définitions, bilan | but bon, fin présente, « est bonne » | comparaison renvoyée à M8 |
| D-6 | définitions | D55 : quatre exceptions, négation et manque, portée « contingente » | M7-6 (d) non adoptée |
| D-7 | définitions | D56 : `EnVertu` à trois places, pont dû et interdit | rien |
| D-8 | définitions, hypothèses, résultats | D57 : clause « autre que lui-même », refus et témoins refaits | contrôlé dans la borne du recontrôle |
| D-9 | définitions, résultats | « dit », texte de V-9 | Th-13, point 2, transmis à M8 |
| D-10 | définitions, hypothèses, résultats, index | trois cas, GP_F, formes en `_P` | lecture « exercée dans `r` » non écrite ; reste contrôlé dans la borne du recontrôle |
| D-11 | résultats | « n'excluent la présence ni l'absence » ; Acyc en T87 (c) | rien |
| D-12 | résultats, index | T88 récrit, (e) et (f) | forme générale de (b) contrôlée dans la borne du recontrôle |
| D-13 | résultats, bilan | (a′) et (b′), GP_F (texte d'E-10), Aut_n simplifiée | voir Points ouverts |
| D-14 | hypothèses, prémisses, résultats, index, bilan | Np dans le texte de son auteur, Np_f, Np_fd, pont | `Tenu` non élargi, `Affirme(x, φ)` non écrit |
| D-15 | hypothèses, résultats | R-1 à R-18, hypothèses avec refus et coûts ; Rép non écrite | contrôlé dans la borne du recontrôle |
| D-16 | hypothèses | tables A à D complétées | ligne « Ch_D, Aut_n et E1 » contrôlée dans la borne du recontrôle |
| D-17 | hypothèses | critère d'existence, types, cas ordinaires | rien |
| D-18 | bilan, hypothèses | table à quatre colonnes | à relire par les membres |
| D-19 | résultats | T94 (a), (a′), positions de la partie 6 | bases refaites au recontrôle |
| D-20 | résultats | T95 par prédicat, ponts en mention, L20 borné | rien |
| D-21 | résultats, bilan, index | nombres retirés, excès et cercle, paires | rien |
| D-22 | bilan, index | questions et table des décisions | rien |
| D-23 | hypothèses, résultats | provenances et positions ; Rép à personne | rien |
| D-24 | résultats | remarque sous T90 | généralisation à la main |
| D-25 | hypothèses, prémisses | Lim_Af inscrite | effet sur R-13 contrôlé dans la borne du recontrôle |
| D-26 | hypothèses, prémisses | pont de l'agir, deux portées ; Chv_r et sa forme affaiblie | rien |
| D-27 | bilan | M7-1 (c′) écrite, non adoptée | effet sur M6-2 non examiné |
| D-28 | bilan | M7-6 (d), deux thèses, « non cherché » | non adoptée |
| D-29 | résultats | quatre extensions en NON VALIDE | rien |
| D-30 | résultats, bilan | renvoi aux scripts versés seuls | rien |

## Corrections du recontrôle reportées (2026-12-24)

Ici, « R-n » en première colonne désigne un point du [recontrôle](tour2/verificateur-recontrole.md) ; les routes de T96 sont écrites « route R-n ». Le report n'est pas recontrôlé.

| N° | Fichiers | Fait | Reste |
|---|---|---|---|
| R-1 | prémisses | `Fin` accordé à D57 | rien |
| R-2 | résultats | quatre témoins en `{a} / ∅` | rien |
| R-3 | hypothèses | Lim_Dit des deux camps ; ligne Par_e et entrée reprises | rien |
| R-4 | hypothèses, bilan | Lim_Af des deux camps ; effet sur la route R-13 écrit | rien |
| R-5 | hypothèses, bilan | Nob, Ac_N, Fdn, Fdm, Ov_e, Ov_F des deux camps, tables et entrées ; Points ouverts reclassés | rien |
| R-6 | hypothèses | prémisse de la route R-5 récrite comme en T96 | rien |
| R-7 | résultats, hypothèses | Lim_F1e ajoutée | rien |
| R-8 | résultats, hypothèses | sœurs des routes R-9 et R-10, statut ; pont et Ac_D reclassés ; trois « si » avec leur refus | report non recontrôlé |
| R-9 | hypothèses | trois phrases de refus corrigées | rien |
| R-10 | bilan | limite de M7-1 (c′), « juger » non examiné ; effet d'une adoption repris | `Juge` et M6-2 non examinés |
| R-11 | hypothèses | sœur « Ch_D, Aut_d, Aut_0 » ; mentions à contrôler levées | rien |
| R-12 | résultats | rôle de Lim_C1c dans la route R-17 | rien |
| R-13 | hypothèses | table D et formes en `_P` complétées | rien |
| R-14 | bilan | excès de T96 | rien |
| R-15 | hypothèses | deux phrases sur le théiste | rien |
| R-16 | résultats | T94 : Ac_N niée, conjonctions, bases | routes des positions vers GP_F, dites au recontrôle, non écrites au module |
| R-17 | résultats | `b` absent : lire `u` | rien |
| R-18 | résultats | témoin de T88 (f) sans Pr_c | rien |
| R-19 | résultats, prémisses, bilan, index | mentions levées | report du recontrôle non recontrôlé |
| R-20 | bilan | seizième question | réponse de l'utilisateur |
| D-8 | prémisses | écart levé par R-1 | rien |
| D-10 | hypothèses | écart levé par R-9 | rien |
| D-15 | résultats, hypothèses | écart levé par R-2 et R-6 | rien |
| D-16 | hypothèses | écart levé par R-3, R-4 et R-5 | recherche des camps bornée à trois énoncés |
| D-19 | résultats | écart levé par R-16 | rien |
| D-23 | hypothèses | écart levé par R-15 | rien |

## Corrections de la relecture du registre reportées (2026-12-24)

Relecture : [vérificateur, registre](tour2/verificateur-registre.md). Ici, « G-n » désigne un de ses points.

- Reportées : G-1 à G-25, soit les 56 remplacements. Refusées : aucune.
- Ajouts : le « si » de G-9, inscrit avec son refus, non admis ([hypothèses](hypotheses.md)) et sa provenance au registre ; au registre, les rattachements de Lim_A, Lim_Dit et Lim_Af à une décision sont dits du formalisateur.
- NON CONTRÔLÉ, d'après la partie 8 de la relecture : L20 et L21 par script ; D55 et la lecture du tout ; la dérivation de Np_r depuis D15 et D16 ; le texte de Np et de Np_c, et le pont qui les mène à leur forme encodée ; les chaînes infinies, les choix successifs, tout modèle au-delà de la borne ; les camps qui demandent plus de trois énoncés en plus (« aucun camp trouvé » ne vaut que dans cette borne) ; la table des positions et la colonne « sert » des décisions ; les coûts écrits aux refus et les provenances au-delà des renvois lus.
- L'effet de ces corrections, ajouts compris, n'est pas recontrôlé.
