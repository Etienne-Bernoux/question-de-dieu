---
title: "Question de Dieu : M3, premier tour, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, objections]
status: draft
updated: 2026-12-23
---

# Premier tour à l'aveugle : le sceptique

Brouillon examiné : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md). Aucune contribution d'un autre membre n'a été lue. Les dérivations et contre-modèles sont faits à la main ; aucun n'a été contrôlé mécaniquement.

## 1. Objections

Quinze objections, de la plus lourde à la plus légère pour O1 et O2, puis dans l'ordre des sujets.

### O1. « Prémisses sur la seule situation réelle » n'est pas défini, et T37 (b) contredit T37 (c)

- **Cible** : [résultats](../resultats.md), T37 (c), seconde partie ; T31 (c) et sa conséquence.
- **Type** : équivoque ; invalidité.
- **Énoncé** : T37 (c) dit que joindre « d'autres prémisses sur la seule situation réelle » ne donne jamais un inévitable. Le module emploie « dans `r` » pour des prémisses, Pr_c et Deb_c,i, dont la valeur passe par « contingent », donc par toutes les situations. Lue ainsi, la phrase est fausse.
- **Preuve** : dérivation. Joindre à Com_i, MC_ci, Pc, (b), Préc et E1, tous dans `r`, la prémisse Deb_c,i dans `r`. Alors Pr_c vaut dans `r` (T37 (b), première ligne), donc un inévitable existe (T37 (b), deuxième ligne ; T26 (c)). Ces prémisses sont compatibles : `r` de domaine {`g`, `c`}, `s2` de domaine {`g`}, `g` cause de l'existence de `c` dans `r`, instants `0` et `1` dans `r`, `c` présent à `1` seul, `g` hors du temps. `c` a commencé aux deux sens et a une cause ; `g`, hors du temps, n'a pas commencé : Com_1, Com_2, MC_c1, MC_c2 valent. `c` est le seul contingent : Deb_c,1 et Deb_c,2 valent. `g` existe dans `r` et ne dépend de rien : Pc, (b), E1 valent ; Préc vaut à vide. `g` est inévitable. La preuve de T31 (c) reste juste, parce qu'elle ne couvre que des énoncés dont la valeur ne change pas quand on ajoute une situation vide ; Deb_c,i n'en est pas : ajouter `s2` vide rend `g` contingent et sans commencement, et Deb_c,i fausse.
- **Correction** : définir avant T31 : « un énoncé est **interne à** `s` s'il a la même valeur dans deux modèles datés quelconques qui ont la même partie `s` : domaine, extensions, instants, ordre, présence, durée, désignations des noms ». Écrire que Pr_c, Pr_i, Deb_c, Cnt, et tout énoncé qui contient `□`, `◇`, « contingent », « inévitable », « nécessaire » ou « être », n'en sont pas en général, même lus dans `r` ; que Com, Deb, Préc, Pc, (b), U0, MC et PI, lus dans `r`, en sont. Remplacer dans T37 (c) « sur la seule situation réelle » par « internes à `r` ». Le mot « dépend », dans « dont la valeur ne dépend que de `s` », est en outre pris hors de son sens (D19) : la définition proposée l'évite.

### O2. Les choix successifs sont déclarés là où ils sont inutiles et tus là où ils servent

- **Cible** : [prémisses](../premisses.md), ligne 12 ; [résultats](../resultats.md), « Repose sur » de T36 et de T37.
- **Type** : prémisse glissée.
- **Énoncé** : la ligne 12 dit le principe employé en T36 (c) à (e). Aucune de ces trois preuves n'en a besoin. T37 (b) et (d) en dépendent, par L7 et T26 (c), et ne le disent pas ; M2 l'avait pourtant écrit de ces deux résultats ([m2-bilan](../../m2/bilan.md), « État »).
- **Preuve** : dérivations sans le principe.
  - *T36 (c).* La suite `x0, x1, …` est donnée. Fixer un instant `u1` de `x1` qui précède d'au moins `ε` tous ceux de `x0`. Pour chaque `N ≥ 2`, `N - 1` choix, en nombre fini, donnent `u2, …, uN` avec `d(uN, u1) ≥ (N - 1)ε`. Les `u` peuvent changer d'un `N` à l'autre, `u1` non : les durées avant `u1` ne sont pas bornées, PI_d. Un nombre fini de choix se fait par récurrence.
  - *T36 (e).* Soit `x0` donnée par E1. Par U0, elle a une cause ; par Préc_ε, elle est dans le temps ; fixer un instant `t` de `x0`. Par récurrence sur `N`, il existe une suite finie `x0, …, xN` de causes ; elle donne un instant `uN` avec `d(uN, t) ≥ Nε`. Donc PI_d. `□¬G` vient de T22 (d), sans suite.
  - *T36 (d), premier énoncé.* Soit `x0` donnée par E1. Si elle est sans cause dans `r`, elle est la chose cherchée. Sinon, elle est dans le temps ; fixer un instant `t` de `x0` et `B` un majorant des durées avant `t` (MC_d). Toute suite finie de causes issue de `x0` et de `N` pas vérifie `Nε ≤ B` : les longueurs sont majorées. Il en existe donc une de longueur maximale ; son dernier terme existe dans `r` et n'y a pas de cause, sinon elle se prolongerait. Par Pr_c, contraposée, il n'est pas contingent : il est inévitable.
  - *T37 (b), (d).* L7, étape 3, « prolonger la suite tant que son dernier terme dépend de quelque chose », puis « par (b), la suite s'arrête », construit une suite éventuellement infinie par un choix à chaque pas ; T26 (c) et T27 de même.
- **Correction** : ligne 12, « employé en T37 (b) et (d), par L7 et T26 (c) ; non employé en T36 » ; réécrire T36 (c) à (e) comme ci-dessus ; ajouter le principe à « Repose sur » de T37. Effet à signaler : la route T36 (d) vers un inévitable se passe d'un principe que la route de L7 emploie.

### O3. D8 (b) ne « ferme » pas T27 dès qu'un effet survit à sa cause

- **Cible** : [index](../index.md), décision 2 ; [définitions](../definitions.md), D22, « Camp » ; [résultats](../resultats.md), T38 (d).
- **Type** : camp mal décrit ; prémisse glissée.
- **Énoncé** : T27 n'emploie pas Pc mais (b_s). Un effet qui survit à une cause ne rend (b_s) fausse que si aucune autre de ses causes n'existe à cet instant. T38 (d) suppose de plus, sans le dire, que la relation de cause garde son extension à l'instant où la cause manque.
- **Preuve** : deux contre-modèles, sous D8 (b), chaque instant ayant son domaine.
  - *Une autre cause.* À l'instant `1`, `b` et `g` existent, `a`, présent à `0`, n'existe plus ; `a` et `g` sont causes de l'existence de `b` ; `g` est hors du temps et ne dépend de rien ; une seconde situation, de domaine {`g`}. À `1`, Pc est fausse (`a` manque), (b_s) est vraie (la suite `b, g` s'arrête sur `g`, `g` seul prolonge `b` parmi ce qui existe), Pr_c et E1 sont vraies, `G` est vrai. L7 est fermé, T27 ne l'est pas. C'est le modèle de T24, relu.
  - *Une extension qui varie.* `a` à `0`, `b` à `1` ; `Cause(a, b)` vrai à `0`, relation de cause vide à `1`. Sous D8 (b), le domaine varie avec l'instant ; rien ne dit que les autres extensions ne varient pas. À `1`, Pc et (b_s) sont vraies. FE écarte même `Cause(a, b)` à `0`, `b` n'y existant pas : D8 (b) oblige à dater FE, coût que la note ne dit pas.
- **Correction** : T38 (d), ajouter les deux hypothèses « `a` est la seule cause de `b` » et « `Cause(a, b)` est vrai à l'instant où `b` est présent sans `a` ». Décision 2 et D22 : « ferme L7 là où un effet survit à une de ses causes ; ferme T27 là où il survit à toutes ». Ajouter FE à la liste de ce qui serait à dater.

### O4. « Sert » a deux sens

- **Cible** : [index](../index.md), décisions 1, 2, 5, 6, 7 ; [hypothèses](../hypotheses.md), tableau des camps ; [définitions](../definitions.md), D22.
- **Type** : équivoque ; asymétrie.
- **Énoncé** : « sert `G` » veut dire tantôt « est prémisse d'une route démontrée vers `G` », tantôt « ferme une route vers l'autre conclusion » (D8 (b) « ferme L7 et T27, ce qui sert `¬G` ») ou « soustrait une hypothèse à une épreuve » (D8 (a)). Fermer une route vers `G` ne donne pas `¬G` (contrainte 7).
- **Preuve** : modèle 1 de T6 avec τ1, sous D8 (b) : `G` est vrai, `a` étant présent à l'unique instant ; D8 (b) ne donne donc pas `¬G`, que L7 soit fermé ou non. Et l'emploi n'est pas symétrique : Pc, dite servir `G`, ferme aussi avec (b) et E1 la route de Pr vers `¬G` (T19 (a)) ; Préc_f, dite servir `G`, est aussi prémisse d'une route vers `¬G` (O11). Au second sens, presque tout énoncé sert les deux camps.
- **Correction** : écrire une règle en tête du tableau : « sert `X` : figure parmi les prémisses d'une route démontrée vers `X`, nommée ». Dire le reste avec ses mots : « ferme telle route », « ôte telle épreuve ». Décision 2 : « (a) ôte une épreuve à Pc, prémisse de routes vers `G` ; (b) ferme L7 dans tel cas ; aucune des deux n'est prémisse d'une route vers `¬G` ».

### O5. L10 et le mot « neutre » supposent D21 (a) et D8 (a)

- **Cible** : [résultats](../resultats.md), L10 (a), T31 ; [index](../index.md), « Neutre : ne sert aucun camp, selon L10 et T31 ».
- **Type** : prémisse glissée.
- **Énoncé** : L10 parle « des » définitions du temps ; sa preuve n'est vraie que si les instants ne sont pas dans les domaines et si le domaine ne varie pas avec l'instant.
- **Preuve** : contre-modèles. *Sous D21 (b)* : modèle 2 de T6, donner à `s2`, vide, un temps d'un instant. L'instant est une chose du domaine de `s2`, qui n'est plus vide : « une situation possible est vide » (Sv) passe de vrai à faux, alors qu'il ne contient aucun terme de temps. *Sous D8 (b)* : modèle 1 avec τ3, `E(a)` est faux à `0` et vrai à `1` : l'énoncé n'a plus une valeur par situation, et « y garde sa valeur » n'a pas de sens.
- **Correction** : énoncé de L10 : « sous D21 (a) et D8 (a), … ». Le reporter à « Repose sur » de T31 à T39, et aux statuts. Dans l'index : « neutre, sous D21 (a) et D8 (a), la seconde n'étant pas un choix sans effet (décision 2) ».

### O6. L'extension de l'axiome aux instants n'apparaît pas là où elle sert, et sa neutralité n'est pas démontrée

- **Cible** : [prémisses](../premisses.md), ligne 13 et son paragraphe ; « Repose sur » de T35 (conséquences), T36 (d), (e), T37 (b), (c), (d).
- **Type** : prémisse glissée.
- **Énoncé** : l'extension n'est pas cachée : la ligne 13 la déclare et D21 (a) la nomme. Mais aucun résultat ne la cite, alors que ceux qui quantifient sur les instants de `r` l'emploient. Et « elle ne sert ni `G` ni `¬G` (L10) » ne suit pas de L10.
- **Preuve** : (i) T36 (d) pose « MC_d dans `r` » : elle quantifie sur les instants et les durées de la situation réelle. La liste de l'axiome au §1 comprend situations, modèles, objets, ensembles, suites, nombres, non les instants de `r`. La ligne 2 couvre un modèle, non `r`. (ii) L10 porte sur des modèles datés ; l'axiome dit ce qu'affirme un énoncé d'analyse et ne s'évalue dans aucun modèle. Sa négation, « parler d'un instant de `r` affirme qu'il existe », met des instants dans le domaine de `r`, cas D21 (b), dont le brouillon signale qu'il ouvre une route vers `G`. Le refus de l'axiome n'est donc pas neutre, et l'admettre écarte cette route.
- **Correction** : l'ajouter à « Repose sur » des résultats nommés. Statuts sous lesquels elle peut entrer : axiome, s'il est admis par l'utilisateur avec son paragraphe de refus et son effet signalé ; à défaut, hypothèse, et les résultats sur `r` se lisent « si elle vaut, alors… ». Dans aucun cas elle n'entre comme suite de la ligne 2. Sans elle, l'instrument et tous les contre-modèles restent ; seuls tombent les énoncés sur les instants de `r`. Remplacer « (L10) » par la phrase de (ii).

### O7. D21 (a) et D24 contiennent des thèses ; « `r` a un temps » n'est écrit nulle part comme prémisse

- **Cible** : [définitions](../definitions.md), D21 (a), D24, D27 ; [hypothèses](../hypotheses.md), « MC et PI » ; [index](../index.md), décision 7.
- **Type** : prémisse glissée ; charge de la preuve.
- **Énoncé** : ordre total, durée finie, additivité peuvent être faux de la situation réelle. Comme conditions d'un mot, elles sont permises ; dire ensuite que `r` a un temps, c'est les affirmer. La règle appliquée à Acyc (une clause qui peut être fausse se range parmi les axiomes ou les hypothèses) vaut ici. La disjonction « MC_d ou PI_d » n'est donc pas acquise.
- **Preuve** : (i) D27 dit « pour une situation qui a un temps ». Modèle 2 de T6 sans instant : ni MC_d ni PI_d n'a d'objet pour `s1`. Le paragraphe « Si tu nies MC_d, tu poses PI_d » y est un faux dilemme, comme pour une situation dont les instants ne sont pas tous ordonnés entre eux, ou dont deux instants sont à une durée infinie. (ii) T36 (d) le sait : elle traite à part « si `r` n'a pas de temps », cas où « MC_d dans `r` » n'est ni vraie ni fausse selon D27.
- **Correction** : ajouter une ligne aux prémisses : « HTr : la situation réelle a un temps au sens D21, avec une durée au sens D24 ; HYPOTHÈSE, non tranchée, aucun camp démontré », avec son refus. Écrire « sous HTr, nier MC_d, c'est poser PI_d ». En T36 (d), poser HTr ou dire par convention que MC_d est vraie d'une situation sans temps.

### O8. T34 déclare deux pétitions de principe sans avoir de critère, et ne les traite pas à égalité

- **Cible** : [résultats](../resultats.md), T34, titre, (b), (c), et les deux paragraphes sur les arguments.
- **Type** : charge de la preuve ; asymétrie.
- **Énoncé** : aucun critère de cercle n'est adopté (M1) : qui accuse un argument de supposer sa conclusion porte la charge, cas par cas. T34 démontre deux équivalences ; elle affirme, sans le démontrer, que Trav et Préd sont les prémisses requises.
- **Preuve** :
  - *Traversée.* Trav entière n'est pas la conclusion : le brouillon montre qu'elle est strictement plus forte que MC_t. Seule son application au passé d'un instant lui équivaut ; mais tout universel appliqué au cas en cause donne la conclusion, et cela ne le rend pas circulaire. Le brouillon n'a ni défini « parcours » ni « s'achever ». Deux lectures donnent deux défauts différents. Si un parcours a par définition une première étape, « un parcours sans fin ne s'achève pas » est vrai, mais « si le passé est sans fin, il y a eu un parcours du passé entier » est faux dans τ2, où aucun instant n'est le premier : prémisse fausse dans un modèle, non pétition. Si un parcours est un ensemble d'instants à dernier terme, la prémisse « aucun ne s'achève s'il n'a pas de premier terme » est Trav : prémisse non démontrée, fausse dans τ2.
  - *Miroir.* Préd est PI_s mot pour mot (D26) : l'identité y est totale, alors qu'elle n'est que d'application pour la traversée. Mais la version examinée est la plus faible. Une autre se tire du module : « tout ce qui commence est précédé d'un instant (D25 (2)) ; si le temps a commencé, un instant précède le premier ; contradiction ». Elle ne suppose pas Préd. Son défaut est autre : elle applique au temps D25 (2), définie pour une chose présente à des instants, ce que n'est pas un ensemble d'instants sous D21 (a). L'équivoque est sur « commencer ».
- **Correction** : titre : « deux arguments dont une prémisse n'est pas établie ». Écrire pour chacun ses prémisses numérotées, les définitions de « parcours » et « s'achever », et dire de chaque prémisse si elle est fausse dans un modèle, laquelle équivaut à la conclusion, et à quoi. Examiner la seconde version du miroir. Dire que l'égalité établie est celle des charges, non celle des formes.

### O9. « L'expérience courante en montre des cas » : sans source, et faux d'un commencement au sens (1)

- **Cible** : [hypothèses](../hypotheses.md), Com ; à reporter à T35 et à la décision 3.
- **Type** : source manquante, rangée ici sous « charge de la preuve » ; asymétrie, Com étant la seule hypothèse à recevoir un appui.
- **Énoncé** : la phrase n'a pas de source (contraintes 1 et 6). Pour Com_1, aucun ensemble fini d'observations datées ne montre un seul cas : aucun n'établit qu'une chose nommée a un premier instant.
- **Preuve** : modèle. Soit Θ fini, vrai dans `s`, `b` nommée dans Θ et dans le temps. Prendre le temps fini `F` du raccourcissement de T35 ; soit `t` le premier instant de `b` dans `F` et `p` l'instant qui le précède, s'il y en a un. Choisir `δ > 0` plus petit que `d(p, t)`. Insérer les instants `v(n) = t - δ + δ/n`, `n ≥ 2`, où seule `b` est présente ; durée : la différence. Tous sont entre `p` et `t`, `v(n+1)` avant `v(n)`, aucun n'est le premier : `b` n'a plus de premier instant. Θ reste vrai : `Avec`, `Dur_q`, `¬Avant` gardent leurs témoins ; `Avant(a, b)` garde sa valeur, chaque instant de `a` étant avant `t` donc au plus `p` ; `Avant(b, c)` aussi ; `¬Avec(b, c)`, `b` étant seule aux instants ajoutés ; pour `¬Dur_q`, les durées ajoutées sont, entre deux `v`, plus petites que `δ`, et entre un `v(n)` et un instant `f` de `F`, strictement comprises entre `d(f, t) - δ` et `d(f, t)` si `f` est avant `t`, entre `d(t, f)` et `d(t, f) + δ` si `f` est `t` ou après ; les `q` et les `f` étant en nombre fini, un `δ` assez petit évite toutes les valeurs `q`. À l'inverse, dans `F`, `b` a un premier instant. Donc Θ n'établit ni ne réfute « `b` a commencé au sens (1) ». Le sens (2) s'établit, lui, sous réserve : `Avant(a, b)` donne un instant qui précède tous ceux de `b`.
- **Correction** : retirer la phrase, ou la restreindre à Com_2 avec une source. Ajouter le résultat à T35 et à la décision 3 : le choix de (1) ou de (2) décide si un commencement peut s'observer.

### O10. Des observations admises à l'existence d'un modèle daté, il manque un pas

- **Cible** : [index](../index.md), « Ce que M3 établit », premier et quatrième points ; [résultats](../resultats.md), T35, conséquences.
- **Type** : prémisse glissée.
- **Énoncé** : T31 (b) et T35 partent d'un modèle daté où les observations sont vraies. L'index parle d'observations « admises ». Le passage demande, pour les observations datées, ce que le lemme de réduction et le lemme du modèle canonique donnent pour `Ω`. Ce n'est pas fait, et pour un ensemble infini c'est faux.
- **Preuve** : contre-exemple infini. Noms `c1, c2, …` et `b` ; énoncés, pour tout `n ≥ 1` : `¬Dur_q(cn, cn)` pour tout réel `q > 0` (`cn` présent à un seul instant), `Dur_1(cn, c(n+1))`, `Avant(cn, b)`. Toute partie finie a un modèle daté : `cn` à `n`, `b` au-delà du plus grand indice nommé. L'ensemble n'en a aucun : `cn` serait à la durée `n - 1` après `c1`, `b` après tous, donc à une durée de `c1` plus grande que tout nombre, contre la valeur finie de D24. Aucune paire d'enregistrements, ni aucune partie finie, ne se contredisant, la clause (2 bis) d'AO n'a rien à retirer.
- **Correction** : démontrer le cas fini (un ensemble fini d'observations datées admises a un modèle daté du socle), avec ce que « se contredire » veut dire pour elles ; ou écrire « tout ensemble fini d'observations datées qui a un modèle daté du socle ».

### O11. Tableau des camps : « néant démontré », et deux lignes incomplètes

- **Cible** : [hypothèses](../hypotheses.md), tableau, lignes Préc et PI_d ; [index](../index.md), décisions 6 et 7.
- **Type** : camp mal décrit ; appel à l'ignorance, rangé sous « charge de la preuve ».
- **Énoncé** : « néant démontré » se lit « il est démontré qu'il n'y en a pas » ; le brouillon a seulement cherché et rien trouvé. Le tableau démontre ce qu'il affirme dans les colonnes « avec » remplies et « seule » ; il n'établit rien dans les autres. Deux de ces cases ont une route.
- **Preuve** :
  - *Préc_f sert `¬G`.* Soit HT : « dans aucune situation, un être nécessaire n'est dans le temps ». Supposons H2_d ou H2_s, Préc_f, HT, et un contingent `x` dans `s`. Si `G` était vrai dans `s`, `x` aurait pour cause un être nécessaire (H2_d), ou lui serait relié par une suite finie de causes dont le dernier maillon a pour cause directe un être nécessaire (H2_s). Par Préc_f, cette cause directe est dans le temps, contre HT. Donc `¬G` dans `s`, et `□¬G` (T3d). Prémisses compatibles : modèle 2 avec τ1.
  - *PI_d sert `G`.* Soit Réal : « si toute chose de `r` est contingente et si PI_d vaut dans `r`, à un instant passé rien n'est présent » ; Suiv : « après un instant où rien n'est présent, rien ne l'est ». Avec PI_d dans `r` et une chose présente maintenant : si tout était contingent, un instant passé serait vide (Réal), et rien ne serait présent maintenant (Suiv) ; donc une chose de `r` n'est pas contingente, elle est inévitable (D3, D20). Avec Pn_i, Pc et (b_L4), `G` (L4). Prémisses compatibles : modèle 1 avec τ2.
- **Correction** : « aucune route trouvée » au lieu de « néant démontré ». Ajouter les deux routes, HT, Réal et Suiv comme hypothèses, sans les défendre. Réal a une faiblesse à examiner : de « chaque contingent peut manquer dans une situation » on ne tire ni « chacun manque à un instant » (T32 (c)), ni « tous manquent au même instant ».

### O12. D21 (b) ne dit pas si un instant est présent à un instant

- **Cible** : [définitions](../definitions.md), D21 (b) ; [index](../index.md), décision 1 (b).
- **Type** : coût omis ; camp mal décrit.
- **Énoncé** : sous (b), un instant est une chose ; D22 veut qu'elle soit dans le temps ou hors du temps. Le brouillon ne tranche pas, et chaque réponse a un effet sur les camps.
- **Preuve** : dérivation. *S'il n'est présent à aucun instant* : il est hors du temps et n'a pas commencé. Deb_i dans une situation non vide veut toute chose dans le temps, donc un instant, qui est une chose du domaine et n'a pas commencé : contradiction. Deb_i est fausse dans toute situation non vide, et la route T37 (a) vers `¬G` y est fermée par la définition. *S'il est présent à lui seul* : il a un premier instant, donc il a commencé au sens (1), et Com_1 demande une cause pour chaque instant, premier compris ; Deb_2 est fausse dès qu'il y a un premier instant.
- **Correction** : écrire les deux variantes et leurs effets ; camp de (b) : « ouvre une route vers `G` ; dans la première variante, ferme T37 (a) ».

### O13. Préc_ε compare des durées de situations différentes

- **Cible** : [hypothèses](../hypotheses.md), « le même `ε > 0` pour tous les couples » ; [résultats](../resultats.md), T36.
- **Type** : équivoque.
- **Énoncé** : l'énoncé porte sur toute situation ; un `ε` commun à toutes suppose une même unité de durée d'une situation à l'autre, que la définition du modèle daté exclut (« leurs instants ne sont pas comparés »).
- **Preuve** : modèle à une infinité de situations `sn`, `n ≥ 1`, chacune avec `a` à `0`, `b` à `1`, `a` cause de l'existence de `b`, durée la différence : Préc_ε vraie avec `ε = 1`. Multiplier la durée de `sn` par `1/n`, ce qui ne change rien à aucune situation prise seule que l'échelle : aucun `ε` commun ne reste, Préc_ε est fausse.
- **Correction** : « dans toute situation `s`, il existe `ε > 0` tel que, pour tout couple de `s`… ». T36 (c) à (e) n'emploient que cette forme.

### O14. Le chiffre du contrôle mécanique n'a pas de source

- **Cible** : [résultats](../resultats.md), « Contrôle mécanique ».
- **Type** : source manquante, rangée sous « charge de la preuve ».
- **Énoncé** : « 327 956 modèles », sur un script non versé, ne peut être refait.
- **Preuve** : la contrainte 6 admet une vérification mécanique quand elle a été exécutée ; le dépôt ne contient ni le script ni sa sortie. Le brouillon dit lui-même que le contrôle est à refaire.
- **Correction** : retirer le chiffre et le mot « aucun contre-exemple » jusqu'au script du vérificateur, ou verser le script.

### O15. Sous D8 (a), un être nécessaire peut ne plus être présent

- **Cible** : [index](../index.md), décision 2 (a).
- **Type** : coût omis.
- **Énoncé** : l'option (a) dit seulement qu'elle ôte une épreuve à Pc. Elle change aussi ce que `G` veut dire d'une chose qui est dans le temps.
- **Preuve** : modèle 1, instants `0` et `1`, `a` présent à `0` seul. `a` existe dans la seule situation, sans cause : il est nécessaire (D2), `G` est vrai, et `a` n'est pas présent à `1`. T32 (d) en donne la forme miroir, une chose nécessaire qui n'est pas encore là.
- **Correction** : ajouter au coût de (a) : « `G` peut être vrai d'une chose qui n'est plus présente ».

### Réponses aux questions de provenance et de statut

- **Lignes 1 à 11 et 14** : provenance exacte à la lecture ; D8 (a) a une source, les mots de l'utilisateur au journal et l'annonce du cadre.
- **Lignes 13, 15 à 21, « Formalisateur (M3) »** : le modèle n'est jamais une source (contrainte 6). Cette provenance est recevable seulement comme origine d'une stipulation soumise à l'utilisateur ou d'une hypothèse. La colonne devrait l'écrire : « proposée par le formalisateur, à admettre ».
- **« DÉMONTRÉ » et hypothèses tues** : choix successifs, O2 ; D21 (a) et D8 (a), O5 ; extension d'axiome, O6 ; « `r` a un temps », O7 ; modèle daté des observations, O10. Acyc et Pc sont nommés là où ils servent. Finitude et additivité des durées sont nommées en T33 ; T36 cite D24 sans dire laquelle des deux clauses, l'additivité, est employée.
- **Vérifié à la lecture, sans objection** : table de T31 ; T32 ; T33 ; L11 ; T36 (a), (b) ; T37 (a), (e), (f) ; T38 (a) à (c) ; T39 ; raccourcissement et allongement de T35 ; preuve d'intervalle de D21 (c).

## 2. Les sept décisions

| Décision | Options exhaustives ? | Camp et coût exacts ? | Ma position | Option manquante |
|---|---|---|---|---|
| 1. Temps | non | (b) incomplet (O12) ; « neutre » sous condition (O5) ; (d) exact | accepte (a) comme instrument ; suspends l'extension d'axiome et (b) ; tiens (c) pour recevable ; refuse (d), qui répond à la question par le vocabulaire | « ne pas définir », dite dans les définitions et non dans l'index ; (a′) l'instant comme valeur mesurée (D14, F1), sans extension d'axiome, au prix de ne parler que de ce qui se mesure |
| 2. D8 | non | non (O3, O4, O15) | accepte (a), sous réserve de ratification | (a) avec un nom à part, « présent maintenant », pour ce que (b) voulait dire |
| 3. Commencer | non | incomplet : (2) peut s'observer, (1) non (O9) | garder les deux indices | « (1) ou (2) » ; le sens intermittent, écarté dans les définitions seulement |
| 4. Monde commencé, passé infini | non : MC_v, MC_c, PI_n ne sont pas offerts comme sens par défaut | oui, sous « `r` a un temps » (O7) | (a) | « aucun sens par défaut, et le mot nu interdit » |
| 5. Pc | non | (b) : Pc_m sert `G` par Pc seulement, à dire ; sinon exact | suspends Pc et Pc_m ; demande (c), qui garde deux thèses sous deux noms | remplacer Pc par Préc_f, qui l'entraîne aussi |
| 6. Hypothèses | oui | incomplet : camp de Préc simple non dit ; Cnt avec Deb donne `□¬G`, à écrire à côté de Com avec Deb ; Préc_f avec HT et H2 (O11) | (a) pour toutes ; contre (b) : aucune n'a d'autre titre que d'être demandée par un argument | HT, Réal, Suiv, « `r` a un temps » à la liste |
| 7. Passé réel | non | non : « MC_d sert `G` avec Préc_ε » tait Pr_c, Pc partout, Pn_i et E1 ; « (c), aucun camp » : aucune route trouvée, puis O11 | (a) | « `r` n'a pas de temps au sens D21 », et la question préalable de HTr (O7) |

## 3. Mes choix et ce qu'ils m'obligent à tenir

### Hypothèses nouvelles

Je les suspends toutes. Suspendre n'est ni nier, ni dire possible.

| Hypothèse | Choix | Ce que la suspension m'oblige à tenir |
|---|---|---|
| Com_1, Com_2 | suspends | je n'appuie rien sur « tout ce qui commence a une cause », ni dans un sens ni dans l'autre ; je ne dis pas qu'une chose a commencé sans cause |
| Deb_c, Deb | suspends | je ne sais pas si tout contingent a commencé, ni si une chose existe hors du temps |
| Cnt | suspends | « a commencé » ne me donne pas « aurait pu ne pas être » (T32 (a)) |
| Préc, Préc_f, Préc_ε | suspends | je ne tire aucun ordre du temps d'une cause, ni l'inverse (T39 (c)) ; tenir Préc_f m'obligerait à tenir Pc et Acyc, que je suspends |
| Fin | suspends | déjà dit en M2, ligne (b), (b_s) ; tenir Fin avec Acyc me donnerait (b) |
| Pc_m | suspends | la tenir m'obligerait à tenir Pc |
| MC_d, PI_d | suspends | je suspends aussi « `r` a un temps » ; sans cela, suspendre les deux serait encore poser que l'une est vraie |

Exclusions que j'assume, puisque des résultats les démontrent. Ne sont pas vraies ensemble :

- Com_i, Deb_i et `G` (T37 (a)) ; Cnt_i, Deb_i et `G` ;
- Com_1, Préc_f et MC_p (T37 (f)) ;
- avec E1 et dans `r` : U0, Préc_ε et MC_d (T36 (e)) ; Pr, Préc_ε et MC_d (T36 (c), puis T19 (a), Préc_ε donnant Pc) ;
- avec E1 : Fin, Acyc et U0 (L11).

Si je venais à tenir `G` et Com_i, je devrais tenir qu'aucun être nécessaire n'a commencé au sens (i). Ces exclusions portent sur des conjonctions : ma suspension d'ensemble reste sans contradiction, avec E1 comme avec mes lignes M0 à M2.

### Définitions candidates

| Définition | Choix | Suite |
|---|---|---|
| Modèle daté | accepte comme instrument | je tiens T31 à T34 et les contre-modèles, sous O1, O5, O8 |
| D21 | (a) comme sens du mot, sous réserve d'admission ; extension d'axiome suspendue jusque-là ; (b) suspendue ; (c) recevable ; (d) refusée | tout énoncé sur les instants de `r` reste pour moi conditionnel |
| D22 | accepte ; D8 (a) sous réserve de ratification | une chose passée existe dans la situation ; « n'est plus là » ne vaut pas `¬E` |
| D23, D24 | accepte comme sens de mots | je n'en tire pas que la durée réelle est finie entre deux instants, ni additive (O7) |
| D25 | (1) et (2), avec indices | je n'emploie jamais « commencer » sans indice |
| D26, D27 | les trois et les cinq, sans sens par défaut | je ne passe pas de MC_c à MC_t ni de PI_n à PI_d (T33) |

### Lignes de fiche à revoir après les verdicts

- **M2, Pc.** Je disais que `Cause(a, b)` et `¬E(a)`, admises, me la feraient tenir pour fausse. Cela reste vrai ; mais sous D8 (a) une cause passée ne donne plus `¬E(a)` (T38), et aucune absence constatée à un instant ne le donne. Ma suspension devient en pratique plus difficile à lever ; la conduite notée, « examine les deux enregistrements », est à dater.
- **M2, (b), (b_s).** Ajouter T36 (c) : Préc_ε et MC_d y mènent ; je les suspends aussi.
- **Conduite.** D'aucun âge mesuré je ne tire un commencement, ni un passé sans fin (T35).

Fidélité : aucune phrase du brouillon ne prête au sceptique une thèse qu'il ne tient pas.

## 4. Oublis et routes miroirs

1. **HT, « aucun être nécessaire n'est dans le temps »**, n'est pas nommée. T32 (e) montre qu'elle ne suit pas des définitions ; avec Préc_f et H2, elle donne `□¬G` (O11). C'est la route miroir de T36 (d), que le brouillon mentionne comme un coût (« Elles coûtent en même temps à qui tient un être nécessaire hors du temps ») sans l'écrire comme route. C'est l'oubli principal.
2. **Une route de PI_d vers `G`** (O11, Réal et Suiv). Sans elle, le passé sans fin paraît ne servir personne, alors que MC_d a sa route : l'asymétrie du tableau vient d'un examen incomplet.
3. **« `r` a un temps »** comme prémisse, avec son refus (O7).
4. **Le commencement d'une chose nommée devant l'observation** (O9), distinct de celui du monde, seul examiné par T35.
5. **La seconde version du miroir de T34**, tirée de D25 (2) (O8).
6. **La présence des instants à eux-mêmes** sous D21 (b) (O12).
7. **Un ordre partiel des instants.** D21 (a) l'exclut par définition et en note le coût, mais aucun résultat ne dit ce qui en resterait. *Intuition*, non démontrée : T36 (c) à (e) n'emploient que la transitivité et l'additivité le long d'une suite ordonnée, et survivraient ; T33 (a) à (b) et T34 (b), qui emploient la comparaison de deux instants quelconques, seraient à reprendre.
