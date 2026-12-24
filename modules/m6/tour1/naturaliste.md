---
title: "Question de Dieu : M6, premier tour, le naturaliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le naturaliste

Les preuves sont des dérivations ou des modèles écrits ici, à la main. Un script, non versé, a seulement parcouru les variantes de routes de Na-4, Na-5, Na-6 et Na-12, sur deux choses et deux situations : aucun contre-modèle. Ce n'est pas une preuve ; tout est à contrôler par le vérificateur.

Modèle 1, `{a}` ; modèle 2, `{a} / ∅` ; 𝔑, `{g, c} / {g}`, `g → c` ; `u`, hors de tout domaine. « Sert » a le sens (r). Une prémisse est dite « vide sous `¬G` » si `¬G` l'entraîne à elle seule ; « vide sous `G` », de même.

Quatre objections desservent ma position : Na-1, Na-4, Na-11 et Na-12. Cinq la servent : Na-3, Na-5, Na-7, Na-13 et Na-14 ; elles sont à lire avec cette réserve. Les six autres valent pour les deux camps.

## 1. Objections

### Na-1. Qui juge juste une infinité d'énoncés « erre », par définition (dessert ma position)

- **Cible** : [définitions](../definitions.md), D48, Fi_J et `Erre` ; [hypothèses](../hypotheses.md), Exe, Vrc, NF.
- **Type** : définition qui tranche par son sens.
- **Énoncé** : Fi_J exige des jugements « en nombre fini ». `Erre(x)` dit « raisonne et n'est pas Fi_J ». Une chose qui juge une infinité d'énoncés, tous justes, n'est donc pas fiable, et elle erre.
- **Preuve** (modèle). Modèle 1, `Connaît(a, a)`, `a` jugeant tous les énoncés fermés vrais dans `r`, qui sont en nombre infini. Aucun jugement n'est faux ; `Erre(a)` est pourtant vraie. Exe y est vraie, Vrc et NF y sont fausses. Celui qui tient l'être nécessaire pour omniscient perd Vrc et NF par un mot, et donne lui-même à T80 (d) sa prémisse Exe. Ce gain de mon camp ne vaut rien.
- **Proposition**. Fi_J : « `x` existe dans `s` et y juge au moins un énoncé ; s'il en juge un nombre fini, plus de la moitié de ses jugements y sont justes ; s'il en juge une infinité, tous le sont ». Et : « **`Erre(x)`** : `x` existe dans `s`, y juge des énoncés en nombre fini, au moins un, et la moitié au moins de ses jugements n'y sont pas justes ». Exe devient « une chose erre ». Les routes tiennent, car `Erre(x)` exclut encore `Fiable(x)`. Qui juge une infinité d'énoncés, dont un faux, n'est alors ni fiable, ni en erreur : le dire. Le refus de Exe se récrit : « rien n'erre ».
- **Camp à qui la correction profite** : `G`.

### Na-2. « Garantir » a deux sens, et les motifs passent de l'un à l'autre

- **Cible** : D49 ; hypothèses, Gar, Gar_n, Gar_d, Gar_0 et leurs motifs ; [résultats](../resultats.md), T79 (a), T80 (a).
- **Type** : équivoque, la même des deux côtés.
- **Énoncé** : D49 dit « tient, en tout ou en partie, à `y` ». Le motif de Gar_n, « ce qui peut manquer ou varier ne garantit rien », ne vaut que pour un sens plus fort : assurer, faire que la fiabilité ne puisse pas manquer. Le motif de Gar, « une fiabilité sans explication », ne vaut que pour le sens faible.
- **Preuve** (modèles). Soit `Assure(y, x)` le sens fort, distinct de `Garantit`.
  1. Vers `G`. Modèle 2, `Fiable(a)`, `Garantit(a, a)`, `Assure` vide. Exf est vraie ; Gar, au sens faible, est vraie ; « seul du nécessaire assure » est vraie ; `G` est fausse.
  2. Vers `¬G`. 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Assure` vide. Exf et Gar_d, au sens faible, sont vraies ; « rien de nécessaire n'assure » est vraie ; `G` est vraie.
  Les deux routes sont valides à la lettre. Elles ne le restent que si leurs deux prémisses de garantie sont tenues au même sens.
- **Proposition**. Ajouter à D49 : « `Assure(y, x)`, "`y` fait que la fiabilité de `x` ne puisse pas manquer", est un autre terme. Il n'entre dans aucune inférence. Un motif qui parle d'assurer n'appuie pas un énoncé écrit avec `Garantit`. » À Gar_n, ajouter après le motif : « Au sens de D49, elle dit plus : rien de ce qui peut manquer ne contribue, même en partie, à une fiabilité. » À Gar_0 : « Au sens de D49, elle dit plus : aucun être nécessaire n'y contribue, même en partie. »
- **Camp à qui la correction profite** : les deux. Elle pèse sur T79 (a) et sur T80 (a) de la même façon.

### Na-3. T82 (c) est fausse à la lettre de D50

- **Cible** : résultats, T82 (b), (c), « En clair » ; D50 ; D48, Fi_E.
- **Type** : statut trop fort ; notion manquante.
- **Énoncé** : D50 appelle cercle de règle une démonstration qui « emploie une règle dont elle conclut qu'elle est fiable ». T82 (c) dit que toute démonstration d'une fiabilité en est un. Or conclure « `c` est fiable », au sens Fi_J, ne conclut rien d'une règle.
- **Preuve**. T78 (c) démontre Exf de Exh et de Tri. Elle emploie une instanciation et un détachement ; sa conclusion parle d'une chose, non de ces règles. Seule la démonstration de Fi_R, la correction, est un cercle de règle. Si de plus `c` n'est pas celui qui démontre, celui-ci n'emploie même pas la raison dont il parle. Deux suites :
  1. « En clair » met à égalité « garantir par un être que la raison a découvert » et « par une histoire naturelle ». Établir Exf par T78 (a), `G` venant de T79, est un cercle de prémisse : Exf y figure deux fois. L'établir par T78 (c) n'en est pas un. Cela ne rend pas ma route bonne : ni Exh ni Tri n'est établie.
  2. Pour le côté `¬G`, T82 (b) parle d'établir Exf à partir de `¬G`. Aucune route du brouillon ne le fait.
  3. Fi_E écarte un raisonnement qui « suppose » la fiabilité, sans dire quel cercle. Lue « sans cercle de règle », avec T82 (c), elle serait vide par le mot.
- **Proposition**. D50, ajouter : « **cercle d'emploi** si celui qui démontre emploie, pour établir qu'il est lui-même fiable, le jugement dont il parle ». T82 (c) : « La démonstration de Fi_R est un cercle de règle. Toute démonstration, par quelqu'un, de sa propre fiabilité est un cercle d'emploi ; elle n'est pour autant ni un cercle de règle, ni un cercle de prémisse. » « En clair » : « Établir la raison par un être qu'on n'a établi qu'en la supposant fiable, c'est supposer ce qu'on veut prouver. L'établir soi-même, par quelque voie que ce soit, c'est encore s'en servir, dans les deux camps. » Fi_E : « établi, sans cercle de prémisse (D50) ».
- **Camp à qui la correction profite** : `¬G` pour (1) ; aucun pour le cercle d'emploi, qui reste des deux côtés.

### Na-4. Cinq routes vers `¬G` sont `¬G` récrite, et le brouillon ne le dit que de T79 (c) (dessert ma position)

- **Cible** : résultats, T79 et T80, conséquences ; hypothèses, table C ; [bilan](../bilan.md), « Routes par camp ».
- **Type** : miroir traité à une autre mesure.
- **Énoncé** : T79 dit « (c) est `G` récrite, dès qu'on accorde Exf ». T80 dit seulement que ses routes « ont une prémisse que `¬G` rend vraie ». Pour cinq d'entre elles, `¬G` rend vraies **toutes** les prémisses autres que Exf ou Exe.
- **Preuve** (dérivation). Sous `¬G`, tout énoncé en « s'il existe un être nécessaire », « tout être nécessaire » ou « aucun être nécessaire » est vrai. C'est le cas de Gar_d et Gar_0 (a) ; Min′ (c) ; Vrc et H3_K (d) ; Vrc et Ord (d′) ; Ord et non-H3_K (d″). Réciproquement, avec Exf ou Exe, chacun de ces groupes donne `¬G` (T80). Chaque groupe équivaut donc à `¬G` sous Exf, ou sous Exe. C'est le cas de T79 (c), et celui pour lequel T66 (c) n'a pas été comptée parmi les routes informatives en M5.
- **Proposition**. T80, conséquence, ajouter : « (a), (c), (d), (d′) et (d″) sont `¬G` récrite : (a) et (c) dès qu'on accorde Exf, les trois autres dès qu'on accorde Exe. (b) garde Sh, et (e) Fidep, que `¬G` n'entraîne pas. » Bilan, colonne nouvelle : « toutes les prémisses, hors Exf ou Exe, entraînées par la conclusion : vers `G`, T79 (c), et (d) pour GP_K ; vers `¬G`, T80 (a), (c), (d), (d′), (d″) ».
- **Camp à qui la correction profite** : `G`.

### Na-5. « Dix contre une » est mal compté, et l'écriture suffit à le faire varier

- **Cible** : bilan, table « Routes par camp », colonne « une prémisse que la conclusion rend vraie », « 1 : T79 (c) » ; hypothèses, C, « Cela tient à l'écriture » et table « Équivaut à `G` ».
- **Type** : compte faux ; remarque juste mais non démontrée.
- **Énoncé** : trois routes vers `G`, et non une, ont une prémisse que leur conclusion rend vraie. L'écart qui reste ne tient qu'au choix des formes les plus faibles d'un côté.
- **Preuve**.
  1. T79 (d) conclut d'abord GP_K, qui rend Min_P vraie, comme `G` rend Min vraie.
  2. T74 (b) par Vid : `G` donne un inévitable, donc aucune situation n'est vide, donc Vid (T72 (c)). Vid équivaut alors à `G` sous (c′_tot), Pn_i, Pc partout et (b_L4) ; elle manque à la table C. Cela ne vaut ni pour (c′_tot), que `G` n'entraîne pas (`{g, c} / {g, d}`), ni pour H1_p, ni pour En.
  3. En général : si `P` et `Q` donnent `C`, alors « `C` ou `P` » et « `C` ou `Q` » donnent `C`, et `C` rend vraies ces deux prémisses. Toute route se récrit donc à vide, d'un côté comme de l'autre. T79 (a), avec « s'il n'existe aucun être nécessaire, toute chose fiable a un garant » et « s'il n'existe aucun être nécessaire, rien ne garantit une fiabilité », est `G` récrite sous Exf.
  4. En sens inverse, une route vers `¬G` s'écrit sans prémisse vide : Exf ; « tout inévitable garantit toute chose fiable » ; « aucun inévitable ne garantit une fiabilité ». Il n'existe alors aucun inévitable. Au modèle `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, où `¬G` est vraie, chacune des deux peut être fausse. Je ne tiens pas cette route.
- **Proposition**. Colonne : « 3 : T79 (c) ; T79 (d), pour GP_K ; T74 (b), partie de Vid ». Hypothèses, C, remplacer « Cela tient à l'écriture : … serait vraie si `G` » par : « Toute route se récrit avec des prémisses que sa conclusion rend vraies : il suffit d'écrire "`C` ou `P`" pour chaque prémisse `P`. L'écart dit donc quelles formes on a choisies, non quel camp a raison. » La dernière phrase, « lui doit un appui pris ailleurs », vaut pour toute prémisse (contrainte 7) : l'écrire ainsi. Ajouter Vid à la table C, vers `G`.
- **Camp à qui la correction profite** : `¬G` pour le compte ; Na-4 reste entière.

### Na-6. T79 et T80 se répondent ; ce ne sont pas des miroirs exacts, sauf en (c)

- **Cible** : résultats, T80, « (a), (b), (c) et (e) sont les miroirs des mêmes lettres en T79 » ; T74, « (c) et (d) sont en miroir » ; bilan, seconde table.
- **Type** : miroir annoncé, non exact ; prémisses plus fortes que nécessaire.
- **Énoncé et preuve** (modèles, dérivation).
  1. Le miroir formel de T79 (a) serait : Exf ; Gar ; « seul du non-nécessaire garantit ». Il ne donne pas `¬G` : 𝔑, `Fiable(c)`, `Garantit(c, c)`. De même H1_r et Po_c : 𝔑, `Porte(c)`. Il faut Gar_d, ou Pd, qui n'ont pas de pendant dans la route vers `G`.
  2. T80 (b) part de Exfc, qui demande la contingence, qu'aucune observation ne donne (T23) ; T79 (b) part de Exf seule.
  3. T79 (e) emploie le lot ; T80 (e) emploie NF.
  4. Chaque route a une forme plus faible, deux par camp. Vers `G` : « une chose fiable a un garant qui existe » et Gar_n ; « une chose fiable a un dessein, visé par une chose qui existe » et Dn. Vers `¬G` : « une chose fiable n'est garantie par aucun être nécessaire » et Gar_d ; « une chose contingente et fiable n'a pas de dessein » et Dv. La dernière est strictement plus faible que Exfc avec Sh : `{a, b} / ∅`, `b → a`, `Fiable(a)`, `Fiable(b)`, `Vise(b, a, a)`. Il suffit donc d'un cas là où le brouillon demande un universel : Gar, Sds, Gar_0, Sh.
- **Proposition**. Remplacer « sont les miroirs de » par « répondent à ; seule (c) est un miroir exact, avec Min et Min′ ». Écrire les quatre formes faibles après leurs routes, à statut égal.
- **Camp à qui la correction profite** : les deux, deux formes chacun.

### Na-7. La lecture de « fiable » qui servirait `G` est offerte, sa sœur ne l'est pas

- **Cible** : D48, Fi_D ; bilan, M6-5 (c).
- **Type** : miroir manquant.
- **Énoncé** : Fi_D met le dessein dans une lecture de « fiable ». L'absence de dessein n'a pas la sienne.
- **Preuve**. Élire « Fi_J, et rien de ce qui existe ne le vise en le produisant » rendrait Sh vraie par le mot ; T80 (b) n'aurait plus que Exfc et Dv, et Sds équivaudrait à « rien n'est fiable ». C'est, échangé, l'effet que le bilan décrit en M6-5 (c).
- **Proposition**. Ajouter à D48 : « **Fi_S**, sans dessein : `x` est Fi_J dans `s`, et rien de ce qui existe dans `s` ne le vise en le produisant ». Ajouter à M6-5 : « (c′) Fi_S : `¬G`, par le miroir de (c) ». Je demande que ni (c) ni (c′) ne soit élue. T76 (b), ajouter : modèle 2, `Fiable(a)`, est Fi_S ; aucune chose n'est à la fois Fi_D et Fi_S.
- **Camp à qui la correction profite** : `¬G`, pour l'inscription ; aucun, si ni l'une ni l'autre n'est élue.

### Na-8. « Fiable » ne dit pas sur quoi

- **Cible** : D48, Fi_J ; hypothèses, Exf ; bilan, question 11.
- **Type** : lecture manquante.
- **Énoncé** : Fi_J compte tous les jugements ensemble. On peut être fiable sur le reste, et se tromper sur ce que l'on examine.
- **Preuve** (modèle). Modèle 2 : `a` juge `∃y (y = y)`, `a = a`, et un énoncé faux qui dit l'existence d'un inévitable, `∃x □E(x)`. Deux jugements sur trois sont justes : `Fiable(a)`. Au modèle 1, le même avec `¬∃x □E(x)`. Exf ne dit donc rien de ce que vaut la raison sur la question de ce module, ni pour un camp, ni pour l'autre.
- **Proposition**. Ajouter : « **Fi_Φ**, sur un ensemble `Φ` d'énoncés : `x` juge au moins un énoncé de `Φ`, et la condition de Fi_J vaut pour ses jugements qui sont dans `Φ`. Fi_J n'entraîne pas Fi_Φ, et Fi_Φ n'entraîne pas Fi_J. » À la question 11 : « Dire oui ne dit pas que nous jugeons bien de ce qui est nécessaire. »
- **Camp à qui la correction profite** : aucun. Elle ôte aux deux le passage de « nous jugeons bien d'ordinaire » à « nous jugeons bien ici ».

### Na-9. Ce que la lecture des preuves présuppose n'est pas Exf

- **Cible** : résultats, T83 (c) et conséquence ; bilan, M6-8 (b), question 11, et la ligne T83 de « Ce que le module établit ».
- **Type** : charge mal placée ; statut trop fort.
- **Énoncé** : lire une preuve suppose que **ces pas-ci** sont bien suivis. Exf dit qu'une chose, quelle qu'elle soit, juge juste plus d'une fois sur deux. L'une n'est pas l'autre.
- **Preuve**. Exf ne suffit pas : un lecteur fiable peut se tromper au troisième pas de T79. Elle n'est pas requise : un lecteur qui erre d'ordinaire peut bien suivre cette preuve. M6-8 (b) ferait donc admettre, sous le nom de présupposé, un énoncé que l'examen ne présuppose pas, et qui est une prémisse de T79 (a) à (d) et de T80 (a) et (c). Je tiens la thèse du brouillon, « pour lire les preuves, pas dans les preuves », pour juste. Mais T83 (c) est, selon son statut, « une remarque sur l'emploi, non un théorème » : le bilan ne peut pas la ranger parmi ce qui est établi. Quant à T83 (a), elle ne suit que des mots, comme le texte le dit.
- **Proposition**. T83 (c) : « Qu'il soit établi pour nous demande que ses pas aient été bien suivis. Ce n'est ni Exf, ni entraîné par Exf ; ce n'est pas établi ici. » M6-8 (b) : retirer « présupposé commun ». Bilan, ligne T83 : « Aucun résultat de M0 à M5 n'a Exf ni Exr pour prémisse ; "aucun jugement n'est juste", s'il est jugé, est faux », et reporter la thèse sur la lecture des preuves hors du tableau, comme remarque.
- **Camp à qui la correction profite** : aucun.

### Na-10. T81 (d) doit écrire l'argument, son miroir, et la prémisse à laquelle il tient

- **Cible** : résultats, T81 (d) et conséquence ; T79 (b), « une origine sans dessein mine la raison ».
- **Type** : prémisses cachées, des deux côtés.
- **Énoncé** : « non démontré, faute de mesure » est exact, mais cache que la mesure ne suffirait pas.
- **Preuve**.
  1. L'argument passe de `¬G` à « sans dessein ». Les deux sont distincts : `{a, c} / ∅`, `a → c`, `Vise(a, c, c)`, a un dessein et `¬G` ; 𝔑 a `G` et aucun dessein.
  2. Entre « sans dessein » et « non fiable », il faut Sds, ou une forme probable de Sds. Sans elle, tout reste possible : modèle 2, `Fiable(a)`, et modèle 2, `Erre(a)`. Une origine sans dessein n'exclut une raison fiable que sous Sds, et ne la donne que sous Tri. Aucune des deux n'est établie.
  3. Pour comparer, il faut dire ce que vaudrait la fiabilité si `G`. Cela demande Vrc ou Ord, ou une forme probable de l'une.
  4. « Miner » veut dire retirer un titre. Par T81 (a) et (b), nul n'a ici ce titre ; il n'y a rien à retirer à un camp plutôt qu'à l'autre.
- **Proposition**. T81 (d) : « Pour l'écrire, il faudrait : une mesure ; "si `¬G`, une origine a peu de chances d'avoir un dessein" ; "sans dessein, une raison a peu de chances d'être fiable", forme probable de Sds ; "si `G`, elle en a davantage", forme probable de Vrc ou de Ord ; et Exf. Miroir : "si `G`, une raison qui erre est peu probable", même prémisse ; "si `¬G`, elle est plus probable" ; et Exe. **Non démontrés, l'un et l'autre.** » Le miroir passe par la même prémisse que l'argument : qui la donne pour l'un la doit à l'autre.
- **Camp à qui la correction profite** : aucun.

### Na-11. T78 fait la quatrième option gratuite, et l'origine naturelle propre à `¬G` (dessert ma position)

- **Cible** : résultats, T78, conséquence ; bilan, « chaque option doit une prémisse de pont » ; hypothèses, Exh.
- **Type** : charge mal placée.
- **Énoncé et preuve**.
  1. « La quatrième option, aucune garantie, n'en doit pas. » Elle ne donne pas Exf : modèle 2, `Erre(a)`, y est sans garantie. Qui la prend et tient une chose pour fiable pose Exf elle-même, sans appui.
  2. T78 (c) n'est pas l'option de `¬G` : 𝔑, `Fiable(c)`, `Vise` vide, satisfait Exh, Tri et `G`.
  3. Exh réunit deux énoncés qu'aucune observation ne donne : une chose est contingente (T23), rien ne la vise (clause M4-2 (a)).
  4. L'égalité des charges n'est pas démontrée, et ne peut pas l'être ici : (a) doit quatre prémisses, (c) deux, mais un nombre de prémisses n'est pas un poids. La pesée est renvoyée à M9.
- **Proposition**. « La quatrième option ne doit pas de pont, et ne donne pas Exf : qui la prend doit poser Exf sans appui. (c) est compatible avec `G` comme avec `¬G`. Le nombre des prémisses ne mesure pas une charge. »
- **Camp à qui la correction profite** : `G` pour (1) et (3).

### Na-12. Une route manque de mon côté, et elle est Pr récrite (dessert ma position)

- **Cible** : résultats, T80 et récapitulation, « dix vers `¬G` » ; bilan, « 10 sur 10 » ; L19 (c).
- **Type** : route manquante ; compte.
- **Énoncé** : Fidep et « dans `r`, ce qui existe sans cause est fiable » donnent `□¬G`.
- **Preuve** (dérivation). Un être nécessaire existe dans `r` sans cause (D2) ; il est fiable ; il a donc une cause (Fidep). Contradiction ; `□¬G` par T3d. C'est, par L19 (c), la sœur de T66 (i). Aucune des deux n'est vide sous `¬G` : au modèle 2, `Fiable(a)`, Fidep est fausse ; au modèle 2 nu, l'autre l'est. Modèle commun : modèle 2, `u → a`. Témoins, `G` vraie : sans Fidep, modèle 1, `Fiable(a)` ; sans l'autre, modèle 1. Mais ensemble elles équivalent à « toute chose qui existe dans `r` a une cause », donc à Pr dans `r` : la fiabilité n'y travaille pas. Je suspends Pr ; je ne tiens pas cette route.
- **Proposition**. Ajouter « T80 (f) : Fidep, et "ce qui existe sans cause est fiable" (NF_c) ; c'est Pr dans `r` récrite ; la fiabilité n'y travaille pas ». Bilan : « 11 vers `¬G`, dont 10 avec une prémisse vide ; ne sont pas comptées, des deux côtés, les routes que L19 (c) transporte de T65 et de T66 ».
- **Camp à qui la correction profite** : `¬G` pour le compte, sans appui de plus ; la mention « Pr récrite » profite à `G`.

### Na-13. La clause M6-2 (a) oublie `Nombre`

- **Cible** : définitions, clause M6-2 (a) et D46 ; hypothèses, K_e ; Nb.
- **Type** : traitement inégal des sortes.
- **Énoncé** : la clause exclut des observations « un mot nouveau de M6 ». `Nombre` vient de M0. `Abstrait(a)` ne s'observe donc pas, et rien ne l'interdit de `Nombre(a)`.
- **Preuve**. Une observation `Nombre(a)` donnerait `E(a)` par le complément d'« observation », donc K_e pour les nombres, et réfuterait Nb. K_e serait établie, sous réserve, pour une seule des cinq sortes, par la date d'entrée d'un mot.
- **Proposition**. « Aucun énoncé qui contient un mot nouveau de M6, ou `Nombre`, n'entre dans une base d'intelligibilité ni dans une observation. » Ou bien écrire que `Nombre` y échappe, et pourquoi.
- **Camp à qui la correction profite** : `¬G`. Elle protège Nb, que j'assume, et ferme à T75 (a) l'une de ses entrées. Elle a un prix pour moi : Nb n'est plus réfutable par une observation.

### Na-14. La question 1 ne décide pas de Vid

- **Cible** : bilan, question 1 et M6-1 (c) ; D44.
- **Type** : équivoque entre logique et mathématiques.
- **Énoncé** : Vid parle d'une vérité **logique**. La question donne pour exemple « deux et deux font quatre ».
- **Preuve**. Écrit avec `∃`, `∀` et `=`, l'exemple est une vérité logique, vraie dans le vide par N. Écrit avec des nombres pris comme des choses, il peut y être faux sans que la logique cesse d'y valoir : c'est l'affaire de Mth. L'utilisateur qui répondrait « il n'y serait plus vrai » en pensant à des nombres donnerait `¬`Mth ; le bilan en tirerait Vid, et ôterait à `¬G` la route T10.
- **Proposition**. « Dans le néant, "si rien n'existe, alors rien n'existe" serait-il encore vrai ? Un "non" donne Vid : un néant total devient impossible, sauf à refuser N. Et, à part : "deux et deux font quatre", si l'on parle de nombres pris comme des choses, y serait-il encore vrai ? Un "non" touche Mth, pas la logique. »
- **Camp à qui la correction profite** : `¬G`, à qui elle garde Sv tant que l'utilisateur ne l'a pas niée.

### Na-15. Trois coûts mal typés, et une glose trop large

- **Cible** : hypothèses, refus de Exf, Dn, Vrc et Exr ; résultats, T80, dernière phrase.
- **Type** : coût mal typé ; fidélité.
- **Énoncé, preuve et proposition**.
  1. « Le plus lourd du module » (Exf) et « léger : c'est le cas ordinaire » (Dn) pèsent au lieu de classer ; la pesée est renvoyée à M9. Écrire « Coût épistémique » et « Coût métaphysique ».
  2. Refus de Exr, « contradiction logique, performative ». Le type est permis (contrainte 3), mais la contradiction demande une prémisse qui n'est pas écrite : « affirmer un énoncé, c'est le juger ». Et « rien ne raisonne » contient un mot de M6 : il n'est pas un `φ` que D47 laisse juger. Écrire : « Contradiction performative, dans le langage d'analyse et si affirmer, c'est juger, comme en T83 (d). Dans le langage de D47, aucune ; coût épistémique. Qui s'abstient, sans affirmer que rien ne raisonne, ne se contredit pas. »
  3. Refus de Vrc : « il n'est plus un garant sans exception ». Vrc parle de fiabilité, non de garantie (D49). Écrire : « il existe, et une chose raisonne sans être fiable ».
  4. T80 rend Sh par « l'histoire de nos facultés suffit à les expliquer ». Sh dit plus : aucune chose fiable n'a de dessein. Une histoire peut suffire et un dessein exister. Écrire : « Coûte à qui passe de "leur histoire suffit à les expliquer" à Sh, puis de Sh à `¬G` sans dire Dv. »
- **Camp à qui la correction profite** : aucun pour (1) et (2) ; `G` pour (3) et (4).

### Ce que j'accorde, et verdict de fidélité

- D44 est ce que je tiens : la logique vaut partout (N), et cela n'ajoute aucune chose. T72 (a) et (b) suivent.
- T75 (a) vaut contre moi : qui admet un abstrait partout et sans cause doit renoncer à `¬G`.
- T77, T81 (a) à (c) et T85 (f) sont exacts. T85 (f) me demande de dire lequel de Exf, Gar et Gar_n je n'accorde pas : partie 3.
- Fidélité : rien n'est attribué au naturaliste par son nom. Gar_0, Sh et Tri passeraient aisément pour mes thèses ; je n'en tiens aucune.

## 2. Les décisions

| N° | Option | Raison | Ce que ça me coûte, et camp |
|---|---|---|---|
| M6-1 | (a) | être vrai n'est pas exister ; (b) et (c) nient Sv, qui est de l'utilisateur, par un sens donné à un mot | je tiens du vrai là où il n'y a rien ; garde T10 à `¬G`, je le déclare |
| M6-2 | (a), étendue à `Nombre` (Na-13) | même règle qu'en M4 et M5 | « une chose raisonne » n'est pas une observation, alors que ma méthode en vivrait ; sert `¬G` par Nb |
| M6-3 | (a) | (d) rendrait H1 fausse par le mot, contre celui qui la pose | je renonce à une réfutation facile de H1 ; aucun camp |
| M6-4 | (a) | (b) définit `G` ; (d) donne K_c par le mot | aucun sens positif d'« abstrait » ; aucun camp |
| M6-5 | (a), avec Fi_S (Na-7) et Fi_Φ (Na-8) | (c) donne Sds par le mot, et sa sœur Sh | je refuse aussi la sœur, qui me servirait ; aucun camp |
| M6-6 | (a), avec `Erre` corrigé (Na-1) | le seuil n'entre dans aucune preuve ; le nombre fini, lui, entrait dans Exe | ôte à `¬G` une prémisse gratuite ; profite à `G` |
| M6-7 | (a), avec `Assure` nommé (Na-2) | (b) à (d) remplacent la question par une autre | je dois dire dans quel sens je refuse Gar ou Gar_n ; les deux camps |
| M6-8 | (a) | Exf n'est pas ce que la lecture des preuves présuppose (Na-9) | je ne peux pas dire établie la fiabilité de ma raison ; aucun camp |
| M6-9 | (a) | (b) retire tout résultat établi par raisonnement (T82 (d)) | une confiance de départ sans preuve ; aucun camp |
| M6-10 | (a) | les preuves valent pour chaque lecture | néant ; aucun camp |
| M6-11 | (a) | étendre N rouvrirait la liste fermée des prémisses sans observation de ma thèse 3 | qu'une mesure obéisse partout au calcul n'est pas donné ; aucun camp |

Bilan. Je ne m'écarte de (a) sur aucun point ; j'amende M6-2, M6-5, M6-6 et M6-7. Options qui serviraient `¬G` et que je refuse : Fi_S élue, `Erre` tel qu'écrit. Options qui servent `¬G` et que je prends : M6-1 (a), qui garde Sv ouverte, et l'extension de M6-2 à `Nombre`.

## 3. Ce que j'assume en M6

`¬G` reste une hypothèse, sans appui de plus. Le brouillon ne lui en donne aucun.

### Titre de chaque énoncé

| Énoncé | Titre |
|---|---|
| N : la logique vaut dans toute situation, la vide comprise | acceptée, axiome du socle |
| Nb, donc K_0 pour les nombres | hypothèse assumée |
| K_e pour les nombres | niée, par Nb |
| Rj | niée : j'accepte des résultats établis par raisonnement, qu'elle retire tous (T82 (d)) |
| Pd, NecK, Gar_d, Gar_0, Dv, Min′, Vrc, Ord, NF, H1′, H3_L et non-H3_L | vraies à vide sous `¬G` ; non comptées, aucun appui |
| Exr, Exf, Exfc, Exfs, Exe, Exh | suspendues : elles affirment qu'une chose existe, qui raisonne ainsi ; sous M6-2 (a), aucun constat ne les donne |
| Vid | suspendue, comme Sv dont elle est la négation |
| H1_r, H1_p, H1_u, En, Po_n, Po_c, Mth | écartées sans être niées |
| K_e pour les autres sortes ; K_i, K_c, K_p, K_t ; K_0 hors nombres | écartées sans être niées |
| Gar, Gar_n, Sds, Dn, Sh, Tri, Min, Min_P, Fidep, Or_Fi, Or_Er | écartées sans être niées |

**Mon critère, appliqué aux nombres et aux lois logiques.** J'admets l'existence d'une chose si elle est démontrée du socle et des observations admises. Aucun nombre, aucune loi, aucun énoncé ne l'est : aucune observation ne le donne sous M6-2 (a) étendue, et le socle seul a un modèle dont l'unique situation est vide. Je n'en admets donc aucun. Je ne conclus pas qu'il n'y en a pas : mon critère dit quand j'admets, non quand je nie. Pour les nombres seuls, je vais plus loin, par Nb, qui est une hypothèse et non un résultat. Tout cela dépend de l'axiome qui dit que parler d'énoncés et de modèles, dans le langage d'analyse, n'affirme aucune chose. Il me protège, je le déclare. Si l'utilisateur le retire, mes preuves elles-mêmes supposent des choses que je n'admets pas.

**Sur H1.** Je tiens que la logique vaut partout. Je n'affirme pas qu'elle ne tient à rien : H1_r est écartée, non niée.

### Coût de chaque refus

- **Contradiction logique** : aucune. Avec `¬G`, Nb, N et le refus de Rj, le modèle 2 sans nombre reste un modèle.
- **Énoncés niés**. K_e pour les nombres : coût **épistémique**, redire sans nombres pris comme des choses ce que dit l'arithmétique, et laisser inexpliqué que le calcul s'applique aux mesures. Rj : coût **épistémique**, une confiance de départ que rien n'établit, commune à quiconque accepte un seul résultat.
- **Énoncés écartés ou suspendus** : coût **épistémique**, chaque fois. Je ne peux employer ni l'énoncé, ni sa négation. Je ne dis donc pas ce qui rend compte de la validité de la logique (H1), ni d'une raison qui jugerait bien (Gar, Sds, Tri), ni si le vide total est possible (Vid).
- **Ce que `¬G` m'oblige à refuser ensemble**, entre autres, et sans que je dise toujours lequel : Exf, Gar et Gar_n ; Exf, Sds et Dn ; Exf avec Min ou avec Min_P ; K_e, K_i et K_c ; H1_r et Po_n ; Exfs et le lot.

**Si Exf était établie**, je nierais Min : coût **épistémique**, rendre compte autrement de cette fiabilité. Entre Gar et Gar_n, au sens de D49, je nierais Gar_n : ce qui peut manquer peut contribuer, en partie, à une fiabilité. Coût **épistémique** : la garantie peut manquer. Au sens fort, `Assure`, je nierais que toute fiabilité soit assurée : coût **épistémique**, une fiabilité que rien n'assure. Entre Sds et Dn : **position non prise**.

### Routes

- **Vers `¬G`, que je tiens : aucune.** T80 (a), (c), (d), (d′) et (d″) sont `¬G` récrite (Na-4). T80 (b) demande Sh, et (e) Fidep, que j'écarte. T80 (f) récrit Pr, que je suspends (Na-12). T74 (d) demande Po_c. T75 (b), pour les nombres, a Nb pour K_0 ; il lui faudrait « tout être nécessaire est un nombre », qui, sous Nb, équivaut à `¬G` : je n'en tire rien.
- **L'argument de l'erreur**, T80 (d), passe pour celui de mon camp. Je ne le soutiens pas : il ne vaut que contre qui tient Vrc et H3_K, ou Vrc et Ord, et il lui faut Exe, que je suspends.
- **Vers `G`** : aucune n'est concédée.

### Concessions à l'adversaire

1. Je n'ai aucun appui pour Tri. Durer n'est pas juger juste ; l'histoire de nos facultés, si je l'invoque, ne me donne pas Exf.
2. Ne donner aucun garant n'est pas une réponse gratuite : je devrais alors Exf sans appui (Na-11).
3. Que ma raison ne soit pas prouvée fiable vaut contre moi autant que contre le théiste (T81 (a)).
4. Si des nombres, des lois ou des énoncés existaient partout et sans cause, `G` serait vraie au sens de D1, et `¬G` fausse. Je ne me réfugie pas dans « ce ne serait pas Dieu ».
5. L'application de l'arithmétique aux mesures reste sans explication dans ma position.

### Coût le plus lourd

Je demande qu'on lise mes preuves, et je ne peux pas dire établi que la raison qui les a écrites est fiable, au sens Fi_J. Coût **épistémique**. Je l'accepte sans en faire un argument : le refus de Rj le rend tenable, il ne le supprime pas.

### La question transmise par M5 : la valeur est-elle une chose de plus ?

Ma fiche ne prenait pas position. Mon critère décide de la moitié. Je n'**admets** aucune valeur comme chose : aucune observation ne la donne, le socle ne la démontre pas, et « `a` est bon » ne l'entraîne pas (T75 (e) ; modèle 1, `Bon(a)`, `Valeur` vide). J'écarte K_e pour les valeurs sans la nier. Coût **épistémique** : je ne dis pas ce à quoi répond « `a` est bon », si ce n'est pas à une chose de plus.

**Position non prise** sur l'autre moitié : qu'il n'y ait pas de valeurs parmi les choses. T75 (e) montre une non-implication, non une inexistence, et je n'en tire pas davantage. Si une valeur existait partout et sans cause, la concession 4 vaudrait pour elle.

## 4. Réponses aux questions

Les treize questions du bilan s'adressent à l'utilisateur ; aucune ne vise les membres. Je réponds là où ma position décide, sans parler pour lui.

| Question | Réponse |
|---|---|
| 1. Le néant et la logique | aucune chose n'y serait la logique ; il y resterait vrai que rien n'existe (N). À reposer selon Na-14 |
| 2. Porter la validité | je n'emploie ni H1, ni sa négation |
| 3. Lois, phrases, bien | je n'en admets aucun comme chose ; je ne dis pas qu'il n'y en a pas |
| 4. Des nombres partout et sans cause | oui, `G` serait vraie au sens de D1 |
| 5. Le sens de « je fais confiance à ma raison » | Fi_J, sur les énoncés dont je parle (Na-8) ; ni Fi_D, ni Fi_S, ni Fi_E |
| 6. Faut-il un garant ? | je n'emploie pas Gar |
| 7. Un garant qui aurait pu manquer ? | oui au sens de D49, « en partie » ; la question est à poser dans les deux sens (Na-2) |
| 8. Une origine sans dessein ? | c'est possible : modèle 2, `Fiable(a)`. Que ce soit le cas, je ne le tiens pas |
| 9. et 10. Si Dieu existe | sans position : sous `¬G`, Vrc, Gar_d et Dv sont vraies à vide |
| 11. Admettre Exf | non, ni comme présupposé ni comme prémisse (Na-9) |
| 12. Prouver avant de se servir | non |
| 13. D44 à D50 | D44 à D47 telles quelles ; D48 avec Na-1, Na-7 et Na-8 ; D49 avec Na-2 ; D50 avec Na-3 |

## 5. Ce que j'attends de chacun

- **Du théiste.** Dans quel sens tiens-tu que la raison doit être garantie : `y` y contribue, ou `y` fait qu'elle ne puisse pas manquer ? Tiens-tu Gar **et** Gar_n dans ce même sens, et quel appui donnes-tu à Gar_n qui ne soit ni son motif, ni `G` ? Tiens-tu Vrc ? Si oui, que réponds-tu à une seule raison qui erre ; si non, qu'est-ce que ton être nécessaire garantit ?
- **Du nécessitariste impersonnel.** Tiens-tu Ord ? Si oui, qu'est-ce qui relie un être qui ne connaît rien à la justesse d'un jugement, et que réponds-tu à T80 (d″) ? Sinon, en quoi `G` change-t-elle quelque chose à la fiabilité de la raison ? Et si des nombres existaient partout et sans cause, serait-ce, pour toi, l'être nécessaire dont tu parles ?
- **Du sceptique.** Nies-tu Rj ? Si tu la tiens, aucun de tes résultats n'est établi (T82 (d)). Si tu la nies, quelle différence fais-tu entre ta confiance de départ et l'admission de Exf, que Na-9 refuse ?
- **Du moraliste.** Un jugement comme « `a` est bon » entre-t-il dans le compte de Fi_J ? D47 le permet, puisque `Bon` n'est pas un mot de M6 ; Exf dépendrait alors de ce qui est bon. Et la valeur est-elle pour toi une chose de plus : si oui, laquelle de K_i et de K_c refuses-tu, faute de quoi T75 (a) te donne `G` ?

Au vérificateur, d'abord : Na-1 (le jugement infini), Na-3 (la lettre de D50), Na-4 (les cinq équivalences), Na-12 (la route et son modèle commun).

Signé : le naturaliste, 2026-12-24.
