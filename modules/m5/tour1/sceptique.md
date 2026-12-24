---
title: "Question de Dieu : M5, premier tour, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le sceptique

Brouillon examiné, au commit 8494a0a : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Aucune contribution d'un autre membre n'a été lue. Dérivations et contre-modèles sont à la main, sans script : à contrôler par le vérificateur. Les énoncés que je propose ici (Dép′, O_F′, Uval, Pr_cB, O_H, Red_N) servent à éprouver le brouillon. Je n'en tiens aucun, et leur camp est « à part » à la date 6de0cca.

## 1. Objections

### O1. Le déséquilibre déclaré vient de l'écriture, pas des camps

- **Cible** : hypotheses.md l. 67, l. 69, l. 72 ; bilan.md l. 61 et l. 95.
- **Type** : asymétrie.
- **Énoncé** : Dép commence par « s'il existe un être nécessaire » ; elle est donc vraie à vide sous `¬G`. Fnd et O_F sont écrites sans condition. On compare une paire conditionnelle à une paire qui ne l'est pas, puis on constate que `G` ne rend vraie aucune prémisse de sa route. Écrites de la même façon, les deux paires sont dans la même situation.
- **Preuve** : deux sœurs exactes.
  - **Dép′** : dans toute situation, s'il n'existe aucun être nécessaire, toute chose qui a une valeur la tient de l'attitude d'une chose qui y existe.
  - **O_F′** : dans toute situation, s'il n'existe aucun être nécessaire, aucune chose ne tient sa valeur de l'attitude d'une chose finie.
  - Route : Exv ; Dép′ et O_F′ dans `r` ; donc `G`. Supposer `¬G`. La chose de valeur tient à un `x` de `r` (Dép′) ; `x` est fini, faute d'être nécessaire ; contre O_F′.
  - Dép′ et O_F′ sont **entraînées par `G`**, et plus faibles que Fnd et O_F. Modèle commun : modèle 1, `Bon(a)`. Témoins, `G` fausse : sans Exv, modèle 2 ; sans Dép′, modèle 2, `Bon(a)` ; sans O_F′, modèle 2, `Bon(a)`, `Tient(a, a)`.
  - Sous Exv, Dép′ et O_F′ ensemble équivalent à `G`, comme Dép et O_D ensemble équivalent à `¬G`.
- **Correction** : inscrire Dép′ et O_F′ avec leur refus, et la route comme T65 (a′). L. 67 : « **« Entraînée par `G` »** : Dép′, O_F′. » L. 69 : « Dép′ et O_F′ ensemble, sous Exv. » L. 72, remplacer le paragraphe par : « **Aucun déséquilibre ne se lit ici.** Chaque camp a une route dont deux prémisses sont vraies à vide si sa conclusion est vraie. Dans les deux cas, la charge est la même : un appui pris ailleurs que dans la conclusion. » Bilan l. 61, retirer la dernière phrase ; l. 95, retirer le premier point ouvert (la seconde moitié tombe par O2).

### O2. L'effort n'est pas égal : trois routes d'un côté, seize de l'autre

- **Cible** : resultats.md l. 105-113, l. 128-144, l. 231 ; hypotheses.md l. 62 et l. 142 ; bilan.md l. 59, l. 61, l. 96.
- **Type** : asymétrie de recherche.
- **Énoncé** : vers `G`, T65 compte trois routes : (a), (b), (c). Vers `¬G`, T66 en compte seize : (a), (b), (c), (c′), (d), (d′), (e), (e′), (f), (f′), quatre en (g), deux en (h). « Le nombre de lignes ne mesure rien » (l. 74) est vrai de la force des camps, non de l'effort fourni. De plus, « sœurs » a deux sens : T65 (a) et T66 (a) vont vers des camps opposés ; (d) et (d′), (e) et (e′), (f) et (f′) vont vers le même. Les compter ensemble cache le manque.
- **Preuve** : je cherche des deux côtés, et je trouve des deux côtés.
  - **Vers `¬G`, par la cause, sans H4** (la case dit « aucune trouvée »). Uval : dans toute situation, toute chose qui existe a une valeur. Uval, Bdep, Mdep partout : tout ce qui existe a une cause, donc `□¬G`. Aucune prémisse n'est vraie à vide sous `¬G`. Modèle commun : `{a} / ∅`, `u → a`, `Bon(a)` ; sous Pc, la chaîne infinie, toute bonne. Témoins, `G` vraie : sans Uval, 𝔑, `Bon(c)` ; sans Bdep, modèle 1, `Bon(a)` ; sans Mdep, modèle 1, `Mauvais(a)`. Réserve : avec E1, Pc et (b), ces prémisses n'ont plus de modèle (T19).
  - **Vers `G`, par Or_B** (la table dit « aucun camp trouvé »). Pr_cB : dans `r`, tout contingent bon a une cause. Exb, Pr_cB, Or_B, Pc partout, (b), choix successifs, Pn_i : donc GB_V, donc `G`, sans Pr_c. On remonte de bien en bien ; (b) arrête la suite sur un bien sans cause ; Pr_cB le dit inévitable ; Pc et Pn_i le disent nécessaire, comme en T65 (c). Modèle commun : 𝔑, `Bon(g)`, `Bon(c)`. Témoins, `G` fausse : Exb, modèle 2 ; Pr_cB, modèle 2, `Bon(a)` ; Or_B, `{c, d} / ∅`, `d → c`, `Bon(c)` ; Pc, `{a} / {a}`, `Bon(a)` dans `r`, `u → a` dans `s2` ; Pn_i, `{a, b} / {a, b}`, `a → b` dans `r`, `b → a` dans `s2`, `Bon(a)` dans `r` ; (b), la chaîne, toute bonne. De même avec Exm, Pr_cM, Or_M.
- **Correction** : ajouter les deux routes. L. 62 et l. 142 : « Or_B et Or_M : `G`, avec Exb (Exm), Pr_cB (Pr_cM), Pc partout, (b), Pn_i ; superflues si Pr_c est admise. » L. 231, case « par la cause » : « Uval, Bdep, Mdep ». Bilan l. 61 : « Routes vers `G` : [compte] ; vers `¬G` : [compte] ; l'écart mesure la recherche, non les camps », et réserver « sœur » aux routes de camps opposés.

### O3. « Fini » dit plus que « nous »

- **Cible** : definitions.md l. 31, l. 46-47 ; hypotheses.md l. 128 ; resultats.md l. 50, l. 124 ; bilan.md l. 75, l. 86.
- **Type** : glissement de sens (contrainte 5).
- **Énoncé** : est « fini » tout ce qui n'est pas nécessaire : un homme, mais aussi un inévitable causé, ou un contingent qui n'a rien d'humain. Le texte le glose pourtant par « l'accord des hommes », « nos accords », « d'un homme ou de plusieurs ». Un lecteur accorde O_F parce que nos accords ne font pas le bien ; il a alors accordé que rien, hormis un être nécessaire, ne peut le faire.
- **Preuve** : la « coûte à » de T65 est fausse telle qu'écrite. `{a, b} / ∅`, `b` non humain, `Bon(a)`, `Tient(a, b)` : une valeur, tirée d'une attitude, qui n'est pas la nôtre, et `¬G`. Sans contradiction. Avec Fnd, O_F dit « toute valeur vient d'un être nécessaire » : c'est cela qu'il faut appuyer.
- **Correction** : remplacer partout « fini » par « non nécessaire ». Ajouter une lecture **O_H**, « d'aucun homme », avec la mention : « demande un prédicat, `Humain` ; plus faible que O_F ; ne donne pas `G` avec Exv et Fnd ». Table l. 46 : « exclut : que l'attitude d'une chose non nécessaire, humaine ou non, fasse le bien ». Hypotheses l. 128 : « une chose a sa valeur de l'attitude d'une chose non nécessaire ». Resultats l. 124 : « **Coûte à** qui garde une valeur, la fait venir d'une attitude, nie que ce soit celle d'une chose non nécessaire, et refuse `G`. » L. 50 : « qui passe de « nos accords n'y changent rien » (O_H) à O_F, ou de O_F à O_T ». Question 2 du bilan : séparer « aucun homme n'y change rien » de « rien, sauf Dieu, n'y change rien ».

### O4. Un mal constaté a la forme d'une observation ; c'est la clause qui l'écarte

- **Cible** : definitions.md l. 54 ; hypotheses.md l. 110 ; resultats.md l. 18 ; bilan.md l. 76.
- **Type** : provenance (contraintes 6 et 8).
- **Énoncé** : à la l. 74 du journal, une observation est « un énoncé atomique ou sa négation ». `Mauvais` est un prédicat d'une place : `Mauvais(a)` remplit cette lettre. La l. 104 admet dans une base « une propriété dont le modèle stipule l'extension » : `Mauvais(a)` la remplit aussi. L'option qui restreint ces deux textes admis est donc (a). Le bilan inscrit le coût en face de (b) et de (c) seulement, et (a) paraît gratuite.
- **Ce que cela n'établit pas** : que l'enregistrement soit celui d'un mal. « Observation » est un mot de réussite : le mirage est l'observation d'un miroitement, non d'une eau. Ce qui est consigné peut être un événement et la réprobation de celui qui le voit. La forme est nécessaire, non suffisante ; et AO retire les relevés contraires, s'il y en a. Tout cela vaut à l'identique pour `Bon(a)`, donc pour les deux camps.
- **Correction** : bilan M5-8, colonne « Rouvre » : « (a) : restreint les l. 74 et 104 du journal, que `Bon(a)` et `Mauvais(a)` remplissent à la lettre ; (b) : demande un critère qui sépare le constat d'une valeur du constat d'une approbation ; (c) : les deux, et D18. » Hypotheses l. 110 : « dont aucune observation admise n'est le constat, **par la seule clause M4-2 (a) étendue, provisoire** (M5-8) ».

### O5. L'effet de M5-8 (b) et (c) est mal décrit

- **Cible** : bilan.md l. 76 ; resultats.md l. 18.
- **Type** : énoncé faux.
- **Énoncé et preuve** :
  - (b) : « les routes de T65 et T66 perdraient toutes la même prémisse » est faux. T65 (c) et T66 (c), (e), (e′), (f), (f′), (g), (h) n'emploient ni Exv, ni Exb, ni Exm. (d) et (d′) demandent un mal ou un bien *contingent*, et une observation ne dit pas qu'une chose est contingente.
  - (c) : la base `{Bon(a)}` ne donne `E(a)` qu'avec Lim_Be, et ne porte que sur `a` : c'est une raison de soi, que « aucune retenue » exclut déjà. `Bon` et `Mauvais` seuls ne touchent donc pas T12 (e). C'est `Tient(y, x)` qui la touche : avec Lim_Te, `x` existerait en raison de `y` ; avec Lim_Tv et Lim_Be ou Lim_Me, `y` en raison de `x`.
- **Correction** : bilan, (b) : « Exv, Exb ou Exm pourrait être établie ; T65 (a), (b) et T66 (a), (b), (c′) perdraient cette prémisse, les autres routes ne changeraient pas ». Resultats l. 18 : « Si `Tient` entrait dans les bases, alors, avec Lim_Te, ou avec Lim_Tv et Lim_Be, un énoncé de valeur donnerait à une chose une raison d'exister en une autre, et T12 (e) serait à revoir. `Bon` et `Mauvais` seuls ne donneraient qu'une raison de soi. »

### O6. « Attitude ou fait dernier » est un faux dilemme

- **Cible** : hypotheses.md l. 116 ; resultats.md l. 124, l. 216.
- **Type** : pas invalide, dans les conséquences.
- **Énoncé** : nier Fnd, ou tenir O_T avec une valeur, dit que cette valeur ne tient à aucune attitude. Cela ne dit pas que rien ne l'explique : la nature de la chose, sa cause, ses effets restent possibles. « Fait dernier » et « que rien n'explique » ajoutent une prémisse : « seule une attitude explique une valeur ». Elle charge qui refuse Fnd, donc l'adversaire de T65 (a). De même, « M1 admet déjà des faits sans raison » : M1 n'établit pas qu'il y en ait un, et D6 parle d'exister, non de valoir.
- **Correction** : l. 116 : « une chose est bonne ou mauvaise sans que cela tienne à l'attitude de quoi que ce soit qui existe. Coût épistémique : dire à quoi sa valeur tient, ou qu'elle ne tient à rien. » Retirer « mais M1 admet déjà des faits sans raison ». L. 124 : « Qui tient que la valeur ne vient d'aucune attitude refuse Fnd ». L. 216 : « Un bien indépendant de *toute* attitude ne tient, par définition, à personne : on ne peut pas l'affirmer et demander à qui il tient. »

### O7. Red_D a une sœur, et ce n'est pas O_E

- **Cible** : definitions.md l. 103 ; bilan.md l. 69, l. 99.
- **Type** : asymétrie (contrainte 9).
- **Énoncé** : O_E n'est pas la sœur de Red_D. Elle porte sur « objectif », dépend d'une clause révisable et ne donne pas `¬G`. La vraie sœur existe.
- **Preuve** : **Red_N** : « `y` est mauvais ≝ `y` existe, une chose non nécessaire le réprouve, et, s'il existait un être nécessaire, `y` n'existerait pas ». C'est « le mal, ce qu'un Dieu n'aurait pas laissé être ». Lue matériellement, elle contient `¬G`, et Exm donne `¬G` par le seul mot. La lettre de la contrainte 9 ne l'écarte pas : dans le modèle 1, rien n'est mauvais et `G` est vraie. L'argument « il y a du mal, donc `¬G` » a alors sa conclusion dans sa prémisse, comme « il y a du bien, donc `G` » sous Red_D.
- **Correction** : ajouter Red_N à D43 et à T70, avec Exm, sous Red_N, en table A (`¬G`, par le sens du mot). L. 103 : « Sa sœur est Red_N. » Bilan M5-2 : ajouter l'option, et retirer le dernier point ouvert.

### O8. `Tient` ne dit pas quelle valeur

- **Cible** : definitions.md l. 31, l. 69.
- **Type** : équivoque.
- **Énoncé** : D38 permet à une chose d'être bonne et mauvaise. `Tient(y, x)` ne dit pas laquelle des deux valeurs vient de `x`. Avec `Bon(d)`, `Mauvais(d)`, `Tient(d, g)`, `g` peut n'être source que du mal, et il est Bon_S. En outre « ce que `y` a de valeur » se lit « tout », alors que l. 34 admet plusieurs sujets, que T68 (iii) dit « seulement », et que hypotheses l. 128 dit « même en partie ».
- **Correction** : écrire deux termes, `Tient_B(y, x)` et `Tient_M(y, x)`, « `y` est bon (mauvais), en tout ou en partie, du fait de l'attitude de `x` ». À défaut, S devient : « une chose bonne, **et non mauvaise**, tient à l'attitude de `x` ».

### O9. « Innocent » est un mot chargé, et n'est pas un sens de « bon »

- **Cible** : definitions.md l. 66 ; resultats.md l. 101, l. 176 ; hypotheses.md l. 88, l. 92.
- **Type** : mot qui porte une conclusion.
- **Énoncé** : I dit seulement « n'est cause d'aucune chose mauvaise ». C'est la seule lecture dont on tire GB sans aucune prémisse de valeur : `G`, Nht, Préc_f (T67 (e)) ; et ces mêmes prémisses donnent GN_P. « Un être nécessaire est bon, au sens I » s'obtient donc de ce qu'il ne fait rien. En sens inverse, « n'est pas innocent » s'entend « coupable », alors qu'il est dit « cause, même lointaine ». Le mot favorise un camp dans chaque sens. M4-1 (a′) a mis « cause variable » hors des lectures de « personnel » pour la même raison.
- **Correction** : sortir I de la liste, sous le nom « **sans effet mauvais** », noté SM. Écrire « SM n'est pas une lecture de « bon » ; elle sert d'épreuve ». Même traitement pour « sans effet bon ».

### O10. Des coûts dépassent la négation, ou sont mal classés

- **Cible** : hypotheses.md l. 110, l. 128, l. 130, l. 134, l. 146, l. 148.
- **Type** : refus mal écrits (contrainte 3).
- **Énoncé et correction**, ligne par ligne :
  - **Exv** : « le plus lourd du module » est une comparaison, que rien n'appuie ici ; « le pire compris » suppose une échelle de valeur au moment où l'on nie toute valeur. Écrire : « Coût existentiel : d'aucun acte, quel qu'il soit, on ne pourrait dire qu'il est mauvais. » « Camp : les deux, à égalité » est faux d'Exb, qui a de plus T66 (c′). Écrire : « Camp : les deux ; Exb a de plus T66 (c′) et, avec O2, une route vers `G`. »
  - **O_F** : la négation dit qu'*une* valeur vient d'une chose non nécessaire, non que tout accord fasse le bien. « Crime » est déjà un mot de valeur. Écrire : « Coût existentiel : une valeur au moins est faite par une chose non nécessaire, un homme peut-être. »
  - **O_D** : même excès, pour l'autre camp. « S'il approuvait autre chose, autre chose serait bon » ne suit pas d'une négation existentielle. Écrire : « une valeur au moins vient de son attitude ».
  - **Var_f, Var_d** : nier ne dit pas que l'attitude « ne pouvait pas être autre ». `{a} / {a}`, `Bon(a)` dans les deux, `Tient(a, a)` dans `r` seul : l'attitude manque en `s2`, la valeur reste, Var_f est fausse. Et dans le témoin donné, `{a} / ∅`, Var_f échoue parce que `a` n'existe nulle part ailleurs. Écrire : « une valeur tient à une attitude et ne varie pas là où la chose existe ». Ajouter : « Sous O_N, Var_f équivaut à O_F, et Var_d à O_D : T65 (b) et T66 (b) sont (a) récrites. »
  - **H4_L** : « indifférent ou mauvais » ne vaut que pour V. Pour les autres lectures, le coût est à dire lecture par lecture.
  - **non-H4_L** : « l'être dont tout dépend » suppose H2. Écrire : « un être nécessaire serait bon, ce qui demande un appui ».

### O11. Trois manques

- **Porteurs** (definitions.md l. 24 ; bilan M5-10). Seules des choses portent une valeur. Hors des enregistrements (Ac), qu'un acte ait lieu ne donne pas qu'il soit une chose qui existe. « Cet acte est mal », une omission, un état de choses ne s'écrivent donc pas en Exm sans une prémisse de plus. Ajouter à D38 : « Coût : le cas le plus ordinaire, un acte, demande la prémisse que les actes sont des choses. » Il pèse sur Exb et sur Exm.
- **Deux thèses sans nom** (hypotheses.md l. 62 ; definitions.md l. 87). non-H4_V couvre « mauvais » et « sans valeur ». Inscrire **HM_V**, « tout être nécessaire est mauvais », et **HN_V**, « aucun n'a de valeur », avec leur refus ; toutes deux sont vraies à vide sous `¬G`. Mdep et HM_V donnent `¬G`, comme Bdep et H4_V : Mdep a donc un camp, `¬G`, et sa mention « aucun camp trouvé » tombe.
- **Bon_F et Lim_Be** (definitions.md l. 68 ; hypotheses.md l. 100). F demande que ce qui est visé soit bon là où il est visé. Sous Lim_Be, il y existe donc déjà : qui vise un bien à venir n'est pas Bon_F. Ajouter à Lim_Be, sous « Accepter coûte aussi » : « et nul n'est Bon_F s'il vise un bien absent ». La symétrie vaut pour « mauvais ».

### O12. L18 (b) transporte une forme, non un appui

- **Cible** : resultats.md l. 36 ; bilan.md l. 77.
- **Type** : conclusion trop forte.
- **Énoncé** : la dérivation passe du bien à l'obligation. Les appuis, non. Pour « dû », « ce qui est dû l'est envers quelqu'un, ou par la volonté de quelqu'un » peut relever du sens du mot, et Fnd y serait moins chère ; O_F y serait peut-être plus chère. « Avec les mêmes trous » l'ignore.
- **Correction** : « chaque route devient une route de même forme sur l'obligation ; ce que valent ses prémisses, une fois traduites, est à examiner à part (M7) ».

**Examinés sans objection** : la date de la liste `L` (6de0cca est bien le parent du brouillon) ; D42 ; L17 ; T61 ; T62 ; T64 ; T68, sur le dilemme ; les rares renvois à ce que l'utilisateur a écrit.

### Les pas fragiles

| N° | Mon avis, à la main |
|---|---|
| 1 | Juste. C'est là qu'agit O3 : le pas est valide parce que « fini » a été défini comme le contraire de « nécessaire ». |
| 2 | Les deux témoins tiennent : dans le premier, `b` est nécessaire et non bon ; dans le second, rien n'est nécessaire. |
| 3 | Valide ; la charge est là. Elle a sa pareille en face (O1). |
| 4 | Les deux sens tiennent ; la clause « il y a un être nécessaire » doit se lire dans la condition de (c) comme dans celle de (d). L'écrire. |
| 5 | Voir O11, troisième manque. |
| 6 | Exhaustif, si (i) garde « de rien qui existe ». Sans Lim_Te, une valeur peut tenir à un absent et tomber en (i) : (i) ne dit pas « ne tient à rien ». |
| 7 | Voir O12. |
| 8 | La chaîne tient : chaque bien est relié au bien suivant, à deux pas ; chaque mal de même ; rien n'est inévitable, donc Pn_i ne joue pas. |

## 2. Les treize décisions

« Sert » se lit au commit 6de0cca. À cette date, une option de définition ne sert un camp que si le mot, seul ou avec des énoncés déjà inscrits, y conduit.

| N° | Option | Raison | Ce que sert chaque option, et correction du bilan |
|---|---|---|---|
| M5-1 | (a), « fini » renommé, O_H ajoutée | élire un sens déciderait qui a droit au mot | (a) à (e) : rien à cette date. (c) : `G`, à part. (d) : les deux, à part. (b) charge, sans le servir, qui tient que Dieu fait le bien. |
| M5-2 | (a) | un mot réduit met la conclusion dans la prémisse | (a), (c) : rien. (b) : `G`. (d) : **les deux** ; le bilan omet que Bdep y sert aussi `¬G` (T70 (c)). Red_N, à ajouter : `¬G`, à part. |
| M5-3 | (a), I sortie des lectures | O9 | (b), si P ou F est élue : H4 sert `¬G` ; si I : sa contraire sert `¬G`. Bilan juste. |
| M5-4 | (a) | H3 et H4 restent comparables | (a) : la négation de H4, comme celle de sa contraire, donne `G`. (b), (c) : H4 donne `G` par sa forme ; à écrire « sert `G` », et non seulement « contient ». |
| M5-5 | (a) | même portée que M4-3 | rien. À ajouter : pour V, P et S, (a) allège GB et H4 et charge GN et non-H4 ; pour I, qui dit « toutes », c'est l'inverse ; F est mixte. |
| M5-6 | (a), Lim_BM à part | (b) supprime « neutre » : un caillou non bon serait mauvais | rien. (b) ôte Exv aux deux camps également : bilan juste. |
| M5-7 | (a), sous le nom « non nécessaire » | O3 | rien. À ajouter : (b) charge la seule route vers `G`, et T60 (a), (b) y tombent. |
| M5-8 | (a), **comme lecture de travail seulement** | O4 : (a) restreint un texte admis ; je ne peux pas l'imposer | (a) : rien. (b) : aucun camp seul, Exv et Exb étant des deux côtés ; effet à corriger (O5). (c) : aucun trouvé ; touche T12 (e) par `Tient`. Écrire les résultats sous (a) **et** dire ce qui change sous (b). |
| M5-9 | (c), L18 (b) gardée comme remarque de forme | O12 | rien, pour les trois. |
| M5-10 | (a), son coût écrit | O11 ; (b) touche D8 | rien. |
| M5-11 | (a) | une limite peut être fausse : elle n'est pas un sens | (a) : rien. (b) : allège des routes vers `¬G` (T66 (h)) et vers GP_K sans le montrer. |
| M5-12 | (a) | aucun membre ne peut poser Exv à la place de l'utilisateur | (a) : rien. (b) : les deux, à part. Exb ou Exm, posées à sa place, ne pèsent pas également : à dire. |
| M5-13 | (a) | sans `Tient`, O_T et O_F ne se distinguent plus | (a), (b) : rien. (b) ôte T65 (a) et T66 (a) ensemble : effet égal. |

**Ce qui revient à l'utilisateur seul** : le sens de « bon » et celui d'« objectif » ; dire si « ceci est mal » est un constat, une hypothèse ou une attitude ; la clause M5-8, puisqu'elle restreint les l. 74 et 104 du journal ; l'admission de D38 à D43 ; tout axiome, Exv comprise. Aux sept questions du bilan, j'en ajoute une : si tu tiens un mal pour constaté, qu'est-ce qui distingue ce constat du constat que tu le réprouves, et le même critère vaut-il pour un bien ?

## 3. Ce que je suspends, ce que je tiens

**Je suspends** toutes les hypothèses de M5 : Exv, Exb, Exm, Cb, Cm ; Fnd, Dép, Tdep ; O_T, O_F, O_D, O_N ; Var_f, Var_d ; Bdep, Mdep, Bsc ; Or_B, Or_M ; H4_L et non-H4_L ; toutes les limites ; et celles que je propose. Je n'en nie aucune. Nier Dép, O_D, Var_d, H4_L ou non-H4_L, c'est affirmer `G`. Nier Dép′ ou O_F′, c'est affirmer `¬G`. Nier Fnd, O_T, O_F, O_N, Var_f, Bdep ou Mdep, c'est affirmer qu'une chose, quelque part, a une valeur. Nier Exv, c'est affirmer que rien, dans `r`, n'est bon ni mauvais. Chaque négation a sa charge (contrainte 7), et je ne la paie pas.

**Coûts, classés (contrainte 3).**

- **Existentiel, non probant ; c'est le plus lourd.** D'aucun acte, quel qu'il soit, je ne peux dire dans cet examen qu'il est mauvais, au sens de D38 ; ni qu'il ne l'est pas. Je peux le réprouver ; je ne peux pas donner ma réprobation pour un constat. Ce coût est réel, et il ne prouve ni Exv, ni que j'aie tort de suspendre.
- **Épistémique.** Je dis souvent « il faut un appui ». Au sens de D38, je ne peux pas dire que suspendre soit *mieux* qu'affirmer sans appui. Mes exigences sont des règles admises pour l'examen, de la forme « si l'on veut établir, alors » ; elles ne sont pas des valeurs, et qui ne veut pas établir n'y est pas tenu.
- **Épistémique.** Je ne peux pas expliquer ce que font les jugements de valeur, que j'emploie aussi. Je le laisse sans réponse.
- **Contradiction** : aucune trouvée. Que suspendre soit déjà tenir le vrai pour bon n'est pas démontré ; je garde la question ouverte.

**Je tiens pour établi**, si D38 à D43 sont admises, sous la clause là où elle est dite, et sous les corrections ci-dessus : L17, L18 comme transport de forme, T60 à T64, T69, T70 ; T65 à T68 comme conditionnels. J'en tire ces exclusions, que j'assume sans choisir : Exv, Fnd et O_T ne vont pas ensemble ; Exv, Fnd et O_F ne vont pas avec `¬G` ; Exv, Dép et O_D ne vont pas avec `G` ; Exv, Fnd, Var_f, Var_d et O_N ne vont pas ensemble ; un être nécessaire sans effet mauvais, H2_s et un contingent mauvais ne vont pas ensemble.

**Ce que je conclus** : à ce jour, ni le bien ni le mal ne décide entre `G` et `¬G`, et `G` ne décide pas s'il y a un bien ou un mal. Je ne dis pas qu'aucune route ne le pourra.

## 4. Réponses au synthétiseur

- **« Un contingent a commencé », au sens (i).** Je le suspends. Je suspends déjà « un contingent existe », et l'un entraîne l'autre. Je ne le nie pas : ce serait affirmer que tout contingent de `r` est hors du temps ou sans commencement. Coût épistémique : je vois des choses apparaître sans pouvoir dire qu'elles sont contingentes, et la route T53 (d) m'est fermée. *Signé : le sceptique.*
- **Les moitiés des limites, après la scission.** Je suspends les six : Lim_K1e, Lim_K1o, Lim_C1e, Lim_C1c, Lim_F1e, Lim_F1c. Dans une route, je nomme la moitié qu'elle emploie, jamais l'ancien nom. *Signé : le sceptique.*
- **(1) Lim_P2.** Je l'exceptais de ma suspension tant que « autre que `x` » figurait dans D35. Ces mots n'y sont plus : la condition de mon exception est tombée. Je suspends Lim_P2 comme les autres. T57 (f) a donc pour moi une prémisse suspendue de plus. Mes lignes de M4 sur les limites sont à réviser en ce sens. *Signé : le sceptique.*
- **(2) « Deux choses dans `r` » et « H3_C exercée partout ».** Je suspends les deux. E1 donne une chose, non deux ; deux enregistrements admis et distincts en donneraient deux par Ac, mais aucun n'est consigné. Nier la seconde affirmerait `G`. Je garde ce que T55 (h) exclut, comme conditionnel. *Signé : le sceptique.*
- **(3) Le tout de *tous* les contingents.** Il entre dans ma suspension, avec `k` dans ses deux sens. Coût épistémique : je ne dis rien du « tout », sinon chose par chose, et T57 (f) à (h) restent pour moi sans départ. *Signé : le sceptique.*

## 5. Questions aux autres membres

- **Au théiste** : tiens-tu Fnd, ou seulement Dép ? Et quel appui donnes-tu à O_F, telle qu'elle est écrite (rien de non nécessaire, et non « pas nous »), qui ne soit pas déjà `G` ?
- **Au naturaliste** : si tu gardes une valeur, laquelle refuses-tu, de Fnd ou de O_F ? Et si tu n'en gardes aucune, quel appui donnes-tu à « rien n'est mauvais », qui est une thèse et non une abstention ?
- **Au nécessitariste** : quand tu dis que l'être nécessaire n'est pas bon, dis-tu qu'il est mauvais, ou qu'il est sans valeur ? Et refuses-tu Lim_Tk, c'est-à-dire une valeur peut-elle tenir à ce qui ne connaît rien ?
- **Au moraliste** : quel critère sépare le constat d'un mal du constat d'une réprobation, et le même critère, appliqué sans changement, admet-il le constat d'un bien ?
- **Au formalisateur** : acceptes-tu Dép′ et O_F′ comme sœurs exactes de Dép et O_D, et, sinon, quelle différence de forme leur opposes-tu ?
- **Au vérificateur** : la route par Or_B sans Pr_c et la route par Uval (O2) ont-elles un contre-modèle, et mes témoins montrent-ils bien qu'aucune prémisse n'y est superflue ?
- **Au synthétiseur** : si l'utilisateur ne tranche pas M5-8, écriras-tu la suite sous (a) seule, ou sous (a) et (b) ?
