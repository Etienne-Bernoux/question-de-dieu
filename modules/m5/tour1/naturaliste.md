---
title: "Question de Dieu : M5, premier tour, le naturaliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le naturaliste

Les preuves sont des dérivations ou des modèles écrits ici, à la main. Aucun script n'a été lancé : tout est à contrôler par le vérificateur.

Modèle 1, `{a}` ; modèle 2, `{a} / ∅` ; 𝔑, `{g, c} / {g}`, `g → c` ; `u`, hors de tout domaine. « Sert » a le sens (r). Une prémisse est dite « vide sous `¬G` » si `¬G` l'entraîne à elle seule.

Cinq objections desservent ma position : 3, 9, 11, 14 et 16. Sept la servent : 1, 2, 4, 5, 8, 10 et 12 ; elles sont à lire avec cette réserve.

## 1. Objections

### Objection 1. Deux hypothèses inscrites donnent `¬G` sans prémisse vide

- **Cible** : [hypothèses](../hypotheses.md), table B, lignes « H4_V ; Bdep » et « non-H4_V ; Bsc » ; [résultats](../resultats.md), T66 et récapitulation, « Par la cause : aucune trouvée sans H4 » ; [bilan](../bilan.md), « Points ouverts », « une route vers `¬G` sans prémisse vraie à vide ».
- **Type** : route manquante, de mon côté.
- **Énoncé** : Bdep et Bsc, dans `r`, donnent `□¬G`. H4 n'y sert pas.
- **Preuve** (dérivation).
  1. Soit `g` nécessaire : il existe dans `r` et n'y a pas de cause (D2). Par Bsc, il est bon. Par Bdep, il a une cause. Contradiction ; `□¬G` par T3d.
  2. Aucune des deux n'est vide sous `¬G` : au modèle 2, `Bon(a)`, Bdep est fausse ; au modèle 2 sans valeur, Bsc est fausse.
  3. Modèle commun : modèle 2, avec `u → a`. Témoins, `G` vraie : sans Bdep, modèle 1, `Bon(a)` ; sans Bsc, modèle 1.
  4. **Ce que vaut cette route.** Bsc et Bdep ensemble donnent « ce qui est sans cause a une cause », donc « toute chose qui existe a une cause » ; et cet énoncé rend les deux vraies. Leur conjonction **équivaut** à Pr dans `r`. La route ne tire rien de la valeur : c'est Pr coupée en deux.
- **Position** : je suspends Pr ; je n'assume donc pas cette route. Je la demande parce qu'elle est démontrée et que le brouillon la dit absente.
- **Proposition** : ajouter à T66 « **(i)** Bdep et Bsc dans `r`. `g` n'a pas de cause ; il est bon (Bsc) ; il a une cause (Bdep), contre D2. Mention : les deux ensemble équivalent à « toute chose qui existe a une cause » ; la valeur n'y fait rien. » Récapitulation, case « Par la cause » : « Bdep, Bsc : c'est Pr ». Table B, lignes de Bdep et de Bsc : ajouter « ou l'une avec l'autre, dans `r` ». Bilan : « … ou une route vers `¬G` sans prémisse vraie à vide, autre que T66 (i), qui redit Pr. »

### Objection 2. Tdep a un camp, et Fnd en a deux

- **Cible** : hypothèses, table B, « Tdep […] aucun camp trouvé », et « Fnd ; O_F : `G` » ; paragraphe Tdep, « Camp : aucun » ; bilan, « `G` seulement, à ce jour : Fnd » ; T68, table.
- **Type** : camp mal attribué ; route manquante, de mon côté.
- **Énoncé** : H4_V, Fnd, O_D et Tdep, partout, donnent `□¬G`. T68 a les trois exclusions sous les yeux et ne les joint pas.
- **Preuve** (dérivation).
  1. Soit `g` nécessaire. Il est bon dans une situation `s` (H4_V).
  2. Il tient cette valeur d'un `x` qui existe dans `s` (Fnd). `x` n'est pas nécessaire (O_D), donc `x ≠ g`.
  3. `x` est cause de `g` dans `s` (Tdep), contre D2.
  4. Modèle commun : modèle 2. Témoins, `G` vraie : sans H4_V, modèle 1 ; sans Fnd, modèle 1, `Bon(a)` ; sans O_D, modèle 1, `Bon(a)`, `Tient(a, a)` ; sans Tdep, 𝔑, `Bon(g)`, `Tient(g, c)` dans `r`.
  5. Sans H4_V : sous `G`, Fnd, O_D et Tdep donnent qu'aucun être nécessaire n'a de valeur, donc GN_V.
- **Réserve** : H4_V et O_D sont vides sous `¬G`. Même charge que les autres routes de T66.
- **Proposition** : ajouter à T66 « **(j)** H4_V, Fnd, O_D, Tdep, partout », avec les témoins ci-dessus ; à T68, « Fnd, O_D et Tdep ensemble excluent les trois cas : un être nécessaire n'a alors pas de valeur » ; à la table D, « GN_V : `G`, Fnd, O_D, Tdep ». Table B : Tdep, « `¬G`, avec H4_V, Fnd, O_D » ; Fnd, « les deux ». Bilan : Fnd passe « des deux côtés », Tdep « `¬G` seulement ».

### Objection 3. T66 (c) est `¬G` récrite, non une route (dessert ma position)

- **Cible** : T66 (c) ; table B, « H4_S : `¬G`, avec O_D » ; bilan, « plusieurs routes vers `¬G` ont une prémisse que `¬G` rend vraie ».
- **Type** : pas valide mais compté à tort ; asymétrie avec M4.
- **Énoncé** : `¬G` entraîne H4_S et O_D, et les deux ensemble entraînent `¬G`. Il n'y a pas d'autre prémisse.
- **Preuve** (dérivation). Sous `¬G`, H4_S est vraie (T62 (a)), O_D aussi (T60). L'autre sens est T66 (c). M4 a traité ce cas : T55 (e), « c'est `¬G` récrite ; (e) n'est pas comptée parmi les routes ». La même règle vaut ici.
- **Suite** : toutes les routes de T66, et non « plusieurs », ont une prémisse vide sous `¬G` : Dép en (a), (b) ; H4_L ou non-H4_L partout ailleurs.
- **Proposition** : en T66 (c), ajouter « Réciproquement, `¬G` donne les deux : c'est `¬G` récrite ; (c) n'est pas comptée parmi les routes. » Table B : retirer « O_D » de la ligne H4_S. Bilan : « **toutes** les routes de T66 (a) à (h) ont une prémisse que `¬G` rend vraie ».

### Objection 4. « Équivaut à `G` sous `Γ` : aucune trouvée » est faux

- **Cible** : hypothèses, table C, quatrième point.
- **Type** : mention manquante ; asymétrie (contrainte 4). Sert ma position.
- **Énoncé** : au moins deux équivalences se tirent des énoncés inscrits.
- **Preuve** (dérivation).
  1. Sous Exv, O_F et Dép, dans `r`, Fnd équivaut à `G`. De Fnd à `G` : T65 (a). De `G` à Fnd : par Dép, toute chose de valeur la tient d'un être nécessaire, qui existe dans `r`. Modèles : modèle 1, `Bon(a)`, `Tient(a, a)`, les deux vraies ; modèle 2, `Bon(a)`, les deux fausses.
  2. Sous Bsc, Pr_c et Pc partout, Pn_i, `¬`Bdep équivaut à `G`. De `¬`Bdep à `G` : T65 (c). De `G` à `¬`Bdep : `g` est sans cause, donc bon (Bsc).
- **Ce que cela ne montre pas** : Dép et Bsc ne sont pas des prémisses des routes T65 (a) et (c). La seconde phrase du point, « T65 (a) et (b) n'ont aucune prémisse que `G` rende vraie », reste exacte, et le déséquilibre avec T66 aussi.
- **Proposition** : « **« Équivaut à `G` sous `Γ` »** : Fnd, sous Exv, O_F et Dép ; `¬`Bdep, sous Bsc, Pr_c et Pc partout, Pn_i. Dép et Bsc ne sont pas des prémisses de T65 ; T65 (a) et (b) n'ont aucune prémisse que `G` rende vraie. »

### Objection 5. Le même refus est classé de deux façons selon le camp

- **Cible** : hypothèses, paragraphes O_F et O_D.
- **Type** : refus et coûts mal classés, asymétrie (contrainte 4). Sert ma position.
- **Énoncé** : refuser O_F ou O_D, c'est accorder qu'une attitude fasse la valeur. D'un côté le brouillon écrit « Coût existentiel : si tous approuvaient un crime, cela pourrait en faire un bien » ; de l'autre, « Coût métaphysique : […] s'il approuvait autre chose, autre chose serait bon, à moins que son attitude ne puisse varier ». La classe, le ton et l'échappatoire diffèrent.
- **Preuve** (lecture).
  1. L'échappatoire existe des deux côtés : refuser Var_f sauve O_N d'un sujet fini, comme refuser Var_d la sauve d'un être nécessaire. Modèle : `{a} / ∅`, `Bon(a)`, `Tient(a, a)`.
  2. « Crime » est déjà un mot de valeur : l'exemple suppose le mal qu'il prétend voir disparaître.
  3. Le cas vaut pour l'être nécessaire : s'il approuvait qu'on fasse souffrir un enfant, ce serait bon.
- **Proposition** : O_F : « Coût métaphysique : ce qui est bon l'est parce qu'un sujet fini l'approuve ; s'il approuvait autre chose, qu'on fasse souffrir un enfant par exemple, autre chose serait bon, à moins que son attitude ne puisse varier (refus de Var_f). Coût existentiel, non probant : ce que nous réprouvons le plus serait un bien, s'il l'approuvait. » O_D : le même texte, « un être nécessaire » pour « un sujet fini », Var_d pour Var_f.

### Objection 6. Lim_Te : le mort n'est pas un absent

- **Cible** : hypothèses, paragraphe Lim_Te, « une valeur tient à un absent, par exemple à un mort » et « la volonté d'un mort ne donne plus de valeur à rien ».
- **Type** : coût faux.
- **Énoncé** : sous D8 (a), retenue à titre provisoire en M3, ce qui a existé compte parmi ce qui existe. Un mort existe dans `s`. Lim_Te ne l'exclut donc pas.
- **Preuve** (lecture). D8 : « si la situation réelle comporte un temps, D8 compte ce qui a existé et ce qui existera ». Le coût annoncé ne vaudrait que sous l'autre option.
- **Proposition** : « une valeur tient à l'attitude de ce qui n'existe à aucun instant, par exemple un personnage de fiction. […] **Accepter coûte aussi** : rien trouvé ; un mort, sous D8 (a), existe dans la situation et peut encore être un sujet. »

### Objection 7. O_T n'exclut pas « toute approbation »

- **Cible** : [définitions](../definitions.md), D40, ligne O_T, « Exclut : toute approbation comme source, celle de Dieu comprise » ; ligne O_F, de même.
- **Type** : la glose dit plus que l'énoncé.
- **Preuve** (modèle). `{a}`, `Bon(a)`, `Tient(a, u)`. Aucune chose de `s` n'est le sujet : O_T est vraie. La valeur tient pourtant à une attitude. Lim_Te seule l'interdit, et elle n'est pas dans la définition.
- **Proposition** : O_T, « Exclut : l'approbation, comme source, de toute chose de `s`, d'un être nécessaire compris ; celle d'un absent ne l'est qu'avec Lim_Te. » O_F : « l'accord des hommes **de `s`** ».

### Objection 8. « Attitude » n'a pas de sens suffisant, et il est voisin de H3

- **Cible** : D39, « Attitude : approuver, réprouver, aimer, vouloir, prescrire » ; T65, conséquence, « L'être obtenu est la source d'une valeur ».
- **Type** : équivoque (contrainte 5), prémisse cachée possible.
- **Énoncé** : vouloir et prescrire se disent d'une personne. Qui obtient par T65 un être nécessaire « à l'attitude de qui une valeur tient » entendra qu'il veut. Le formalisme ne le donne pas : Lim_Tk est une hypothèse, et rien ne dit ce qui suffit pour `Tient`.
- **Preuve** (modèle). Modèle 1, `Bon(a)`, `Tient(a, a)`, `Connaît`, `Choisit` et `Vise` vides : les prémisses de T65 (a) sont vraies, et `a` n'est personnel en aucune lecture. C'est déjà le témoin de T67 (c).
- **Symétrie** : la même réserve vaut pour O_D et T66 (a), que je n'emploie pas : « Dieu approuve » n'y dit pas « Dieu est une personne ».
- **Proposition** : en D39, ajouter « Ces verbes sont pris à des sujets qui connaissent et veulent ; `Tient` ne le contient pas. Aucune condition suffisante n'est donnée. » En T65, conséquence : « Rien ne dit qu'il connaisse, choisisse ou vise ; pour « connaît », il faut Lim_Tk (T67 (c)). »

### Objection 9. M5-8 (b) promet trop (dessert ma position)

- **Cible** : bilan, M5-8, « Exm serait établie, et les routes de T65 et T66 perdraient toutes la même prémisse ».
- **Type** : effet mal décrit.
- **Preuve** (lecture des prémisses).
  1. Perdent une prémisse : T65 (a), (b) ; T66 (a), (b), par Exv ; T66 (c′), par Exb seulement. T65 (c), T66 (c), (d) à (h) n'emploient ni Exv, ni Exb, ni Exm.
  2. T66 (d) demande Cm, « un **contingent** est mauvais ». Un constat « `a` est mauvais » ne dit pas que `a` aurait pu ne pas exister. La route par le mal, la plus attendue de mon côté, n'y gagne donc pas sa prémisse.
  3. « Établie » : sous réserve seulement. « Ceci est mauvais » et « ceci n'est pas mauvais », enregistrés par deux observateurs, se retirent tous deux si rien ne les départage (AO).
- **Proposition** : « Exm serait établie, sous réserve (AO) ; T65 (a), (b) et T66 (a), (b) y perdraient Exv ; T66 (c′), Exb, si le constat est d'un bien ; T66 (d) garderait Cm, dont aucune observation ne donne la contingence. Deux constats contraires que rien ne départage se retireraient tous deux. »

### Objection 10. « Le plus lourd du module » pèse au lieu de classer

- **Cible** : hypothèses, paragraphe Exv, « Coût existentiel, le plus lourd du module ».
- **Type** : comparaison de coûts, renvoyée à M9 ([index](../index.md) : « les coûts sont classés ici, non comparés »).
- **Énoncé** : le seul coût du module mis au superlatif est celui d'un refus qu'on attend de mon côté. Le coût existentiel du refus d'O_D (objection 5) n'est, lui, pas même nommé.
- **Proposition** : « Coût existentiel : aucun acte, le pire compris, ne serait mauvais au sens de D38. Il ne prouve rien (contrainte 3). »

### Objection 11. T62 dit la moitié de ce qu'il démontre (dessert ma position)

- **Cible** : T62, conséquence, « défendre H4 n'est pas défendre Dieu, et réfuter H4 n'est pas le réfuter ».
- **Type** : conséquence incomplète.
- **Énoncé** : par T62 (c), nier H4_L affirme un être nécessaire. Réfuter H4 n'est pas seulement sans effet contre `G` : c'est établir `G`. De mon côté, dire « Dieu n'est pas bon » pour dire « H4 est fausse » me coûte `¬G`.
- **Proposition** : « … et réfuter H4_L, c'est affirmer `G` ((c)) : qui tient `¬G` ne peut pas nier H4, il ne peut que la dire vraie à vide. De même pour non-H4_L. »

### Objection 12. Manque la thèse que l'on attend de mon côté, Fnd_f

- **Cible** : hypothèses, « D'où vient la valeur ».
- **Type** : hypothèse manquante, camp non dit. Sert ma position.
- **Énoncé** : Fnd dit « d'une attitude », Dép « d'un être nécessaire, s'il y en a ». La thèse « d'une attitude finie » n'apparaît que comme refus d'O_F, qui est plus faible : une chose seulement y tient sa valeur d'un sujet fini.
- **Preuve** (dérivation, modèles).
  1. **Fnd_f** : « Dans toute situation, toute chose qui a une valeur la tient de l'attitude d'une chose finie qui y existe. » Elle entraîne Fnd ; avec Exv, elle contredit O_F.
  2. Elle ne donne pas `¬G` seule : 𝔑, `Bon(c)`, `Tient(c, c)`.
  3. Avec H4_V et Tdep, elle donne `□¬G` : `g`, bon dans `s`, tient sa valeur d'un `x` fini, donc autre que lui, donc sa cause. Modèle commun, modèle 2. Témoins : H4_V, modèle 1 ; Fnd_f, modèle 1, `Bon(a)` ; Tdep, 𝔑, `Bon(g)`, `Tient(g, c)`.
- **Refus à inscrire** : « **Si tu la nies**, une valeur ne tient à aucun sujet fini. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : celui de Fnd, ou une valeur faite par un être nécessaire. **Accepter coûte aussi** : là où aucun sujet fini n'existe, rien n'est bon ni mauvais ; et si l'attitude varie (Var_f), ce qui est mauvais aurait pu ne pas l'être. Camp : `¬G`, avec H4_V et Tdep. »
- **Position** : je demande qu'elle soit écrite ; je ne l'assume pas (partie 3).

### Objection 13. Manque une lecture d'« objectif » : même cas, même valeur

- **Cible** : D40 ; O_N, « accepter coûte aussi : aucune chose ne peut devenir […] meilleure ou pire ».
- **Type** : lecture manquante, équivoque.
- **Énoncé** : O_N interdit à une chose de changer de valeur même quand tout le reste change en elle. Peu de gens entendent cela par « objectif ». Ils veulent dire que deux cas en tout semblables ne peuvent pas différer par la seule valeur.
- **Preuve** (modèles). **O_U** : « si une chose de `s` et une chose de `s′`, la même ou une autre, ne diffèrent en rien que `Bon`, `Mauvais` ou `Tient` n'aient à dire, elles ont la même valeur. » O_N et O_U sont indépendantes. `{a, b} / {a, b}`, sans cause, `Bon(a)` partout : O_N vraie, O_U fausse. `{a} / {a, b}`, `b → a` dans `s2`, `Bon(a)` dans `r` seul : O_U vraie, O_N fausse.
- **Camp** : aucun trouvé. Sans aucune valeur, O_U est vraie aux modèles 1 et 2.
- **Proposition** : l'inscrire à D40, au moins parmi les lectures « non formalisées », avec la phrase ci-dessus : elle porte sur toutes les propriétés, ce que la signature ne quantifie pas.

### Objection 14. Bon_I compte les effets d'effets (dessert ma position)

- **Cible** : D41, lecture I, « directe ou par intermédiaires » ; T66 (d) ; T66, conséquence.
- **Type** : équivoque.
- **Énoncé** : au sens I, un ancêtre lointain n'est pas innocent d'un meurtre. « Dieu ne fait pas de mal », au sens courant, laisse place à un mal fait par un autre. T66 (d) frappe la lecture I ; elle ne frappe pas ce que beaucoup diraient.
- **Preuve** (modèle). `{g, c, d} / {g}`, `g → c → d`, `Mauvais(d)`. H2_s et Cm sont vraies, `G` aussi. `g` n'est pas Bon_I. Il n'est cause directe d'aucune chose mauvaise.
- **Suite** : avec l'innocence directe, la route demande H2_d : le contingent mauvais a alors un être nécessaire pour cause directe. Prémisse plus forte, donc route plus chère pour mon côté.
- **Proposition** : ajouter à D41 « **I_d**, innocent directement : `x` n'est, dans aucune situation, cause d'une chose mauvaise qui y existe ». T66 (d) : « avec H4_{I_d}, il faut H2_d dans `r` ; H2_s n'y suffit pas : `{g, c, d} / {g}`, `g → c → d`, `Mauvais(d)`. » Pour P, la même distinction.

### Objection 15. Qu'un acte soit une chose n'est pas donné

- **Cible** : D38, « Porteurs : des choses. Un acte en est une s'il existe (Ac le dit des enregistrements) » ; paragraphe Exv, « aucun acte […] ne serait mauvais ».
- **Type** : prémisse cachée.
- **Énoncé** : Ac ne parle que des actes d'enregistrer. Le coût d'Exm, et toute lecture de T66 (d) sur un meurtre, supposent que cet acte est une chose qui existe, porteuse d'une valeur.
- **Preuve** (lecture). Le complément d'« observation » donne l'existence, sous réserve, à ce qu'une observation positive enregistre. C'est cas par cas ; ce n'est pas l'universel « tout acte est une chose ».
- **Proposition** : « Un acte en est une s'il existe : établi pour les enregistrements (Ac), et, sous réserve, pour un acte observé ; pour tous les actes, c'est une hypothèse, **Act**, inscrite avec son refus : qui la nie dit bons ou mauvais ceux qui agissent, non ce qu'ils font. »

### Objection 16. M1 n'admet pas de « fait de valeur » sans raison (dessert ma position)

- **Cible** : hypothèses, paragraphe Fnd, « un fait de valeur que rien n'explique ; mais M1 admet déjà des faits sans raison ».
- **Type** : renvoi qui ne porte pas.
- **Énoncé** : ce que M1 règle est l'existence sans cause (D6, valeur « aucune retenue »). Qu'une chose **soit bonne** relève du « comment » (D5), non de la raison d'exister. Laisser Fnd de côté, comme je le fais, ne peut pas s'appuyer sur M1.
- **Proposition** : « Coût métaphysique : un fait de valeur que rien n'explique. M1 laisse ouverte l'existence sans raison ; elle ne dit rien d'une valeur sans explication. »

### Ce que j'accorde, et verdict de fidélité

J'accorde T61, T64, T68 et T69 ; en particulier, le dilemme de T68 n'atteint pas `G`, et je ne l'emploierai pas comme réfutation. J'accorde « contradiction performative : non démontrée ». J'accorde que T65 (a) est valide.

Aucune thèse fausse ne m'est prêtée. Une omission, T65, conséquence : « Qui tient la valeur pour un fait dernier refuse Fnd ; qui la tient pour humaine refuse O_F. » Il y manque ma position. Ajouter : « qui suspend Exv n'accorde pas la première, et ne doit dire ni laquelle est fausse, ni qu'une l'est, tant que `¬G` n'est pas posée. »

## 2. Position sur les treize décisions

| N° | Option | Raison | Ce que je concède, et camp |
|---|---|---|---|
| M5-1 | (a), avec O_U (objection 13) | quatre thèses différentes ; en élire une ferait passer une hypothèse par un mot | (e), O_E, suivrait ma méthode : rien ne serait objectif, par le mot. Je la refuse pour la raison qui écarte Red_D. (a) ne sert pas mon camp |
| M5-2 | (a) | (b), (c), (d) décident par le mot | (c), Red_H, servirait ma méthode : une approbation finie pourrait s'observer. Elle remplace la question par une autre |
| M5-3 | (a), avec I_d (objection 14) | T63 sépare les lectures | I_d rend T66 (d) plus chère : contre mon camp |
| M5-4 | (a) | même forme que H3 (M4-4) | **sert mon camp** : H4 y est vraie à vide si `¬G`, et T66 (d) à (h) concluent `¬G`. Sous (b), les mêmes prémisses réfuteraient H4, non `G`. J'accepterais (b) sans changer de thèse, si M4-4 est rouverte de même |
| M5-5 | (a), en nommant la forme « dans `r` » quand une route l'emploie | comme M4-3 | sous (b), H4_V est plus forte et Bdep dans `r` suffit en T66 (e) : (b) allégerait une prémisse de mon côté |
| M5-6 | (a) | Priv rend Exv vraie par le mot, et ferait de tout ce qui n'est pas bon un mal | Priv sert les deux camps ; elle me coûterait la suspension d'Exv |
| M5-7 | (a) | avec (b), l'inévitable causé ne serait ni fini ni nécessaire, et O_F ne dirait rien de lui | **(b) servirait mon camp** : T65 (a) demanderait en plus Pn_i, Pc partout et (b_L4). Je ne la demande pas |
| M5-8 | (a) | aucun critère ne dit quand « ceci est mauvais » est bien enregistré. C'est la raison pour laquelle j'ai retiré M4-2 (c) ; elle vaut ici | je concède que (a) ferme aussi la voie d'un mal constaté. Contre (c). (b) redevient discutable si un critère est écrit |
| M5-9 | (a), la forme ; le sens en M7 | L18 (b) suffit à ne rien perdre | ne sert rien, à ma connaissance |
| M5-10 | (a), avec Act (objection 15) | (b) demande M6 | ne sert rien |
| M5-11 | (a) | comme M4-10 (b) | sous (b), Lim_Tk entrerait dans le mot : T66 (h) vers `¬G` et GP_K y gagneraient ensemble |
| M5-12 | (a) | aucune prémisse n'a d'appui ici | (b) revient à l'utilisateur seul ; si Exv devient axiome, voir partie 3 |
| M5-13 | (a) | (b) ne distingue plus une valeur sans source d'une valeur à source invariable | **(b) servirait mon camp** : T65 (a), (b) et T66 (a), (b) disparaîtraient ; il resterait `¬`Bdep vers `G`, et T66 (d) à (g) vers `¬G`. Je ne la demande pas |

**Bilan** : une option retenue sert mon camp, M5-4 (a). Cinq options qui serviraient mon camp ou ma méthode sont refusées : M5-1 (e), M5-2 (c), M5-5 (b), M5-7 (b), M5-13 (b).

## 3. Ce que j'assume en M5

### Titre de chaque énoncé

| Énoncé | Titre | Coût, classé |
|---|---|---|
| `¬G`, `□¬G` | tenue comme hypothèse, inchangée | épistémique : ni route assumée, ni source |
| O_D, Dép, Var_d, H4_L, non-H4_L | vraies à vide par `¬G` ; ni posées, ni comptées comme appui | épistémique : si `¬G` tombe, je n'ai plus rien à en dire |
| « Exv, Fnd et O_F ne sont pas vraies toutes les trois dans `r` » | tenue, par `¬G` (T69 (c)) | métaphysique : l'une est fausse, et je ne sais pas laquelle |
| Exv, Exb, Exm, Cb, Cm | suspendues | existentiel et épistémique, ci-dessous |
| Fnd, Fnd_f, O_T, O_F, O_N, O_U, Var_f, Tdep, Bdep, Mdep, Bsc, Or_B, Or_M, Act | écartées sans être niées | ci-dessous |
| Lim_BM, Lim_Be, Lim_Me, Lim_Te, Lim_Tv, Lim_Tk | écartées comme hypothèses, sans être niées | épistémique : je n'exclus ni un bien absent, ni un bien qui est aussi un mal |

**Règle suivie, la même qu'en partie 4.** Je *suspends* un énoncé d'existence, « il y a un… », qu'un constat suffirait à donner si la clause M5-8 (a) tombait. J'*écarte sans nier* un universel, ou une existence qui demande un universel : aucun constat fini ne le donnerait.

Cm et Cb sont suspendues sous une réserve : le constat donnerait « mauvais », pas « contingent » (objection 9). Leur seconde moitié est « un contingent existe », que je suspends déjà.

### Coût de chaque refus d'assumer

- **Exv, Exb, Exm.** Existentiel, non probant : je ne peux pas affirmer, au sens de D38, qu'un acte soit mauvais, le pire compris. Je peux dire que je le réprouve ; ce n'est pas le même énoncé. Épistémique : je dois dire ce que fait alors un jugement de valeur, et je ne l'ai pas fait.
- **Fnd.** Métaphysique : je laisse possible une valeur que rien n'explique.
- **O_F.** Existentiel, non probant : je n'exclus pas que notre accord fasse le bien. Métaphysique : que le bien aurait pu être autre.
- **O_N, O_U.** Épistémique : je n'ai pas de règle qui m'oblige à juger pareil deux cas pareils. Je m'y tiens par méthode, non parce que je la dis vraie.
- **Tdep, Bdep, Bsc, Or_B, Or_M.** Épistémique : je ne sais pas si une valeur a à voir avec une cause. Écarter Or_B sans écarter Or_M serait partial : j'écarte les deux.

**Si Exv était établie**, par un critère d'enregistrement ou par un axiome de l'utilisateur, je devrais refuser Fnd ou O_F. Si Fnd l'était aussi, je refuserais O_F, et j'en paierais le coût ci-dessus. Je le dis d'avance. L'autre issue serait de lâcher `¬G`.

### Routes vers `¬G`

Je n'en assume **aucune**.

- **Abandonnées comme arguments** : T66 (a), (b), (c), (c′). (c) redit `¬G`. (a) et (b) demandent Dép et O_D, ou Dép et Var_d, que je n'ai que par `¬G`. (c′) demande Dép et non-H4_S, de même.
- **Non assumées, gardées comme incompatibilités** : T66 (d) à (h). Leur prémisse H4_L ou non-H4_L est vide sous `¬G` ; H2_s et Nht le sont aussi ; les autres, Cm, Cb, Bdep, Bsc, Has, Fdep, Kdep, Pt, Préc_f, Lim_F1c, Lim_Tk, je les suspends ou les écarte. Elles peuvent être opposées à qui en tient les prémisses pour ses propres raisons. Le théiste a le même droit avec T65.
- **Routes que je propose** : (i), Bdep et Bsc, redit Pr, que je suspends ; (j), par Tdep, a deux prémisses vides. Je n'assume ni l'une ni l'autre.
- **Aucune route à prémisse vide n'est assumée malgré cela.** Celle que je surveille est (d) : Cm n'est pas vide, et c'est en M8 qu'un appui pourrait se chercher. Même alors, H4_I et H2_s seraient dues par ailleurs ; elle vaudrait contre qui les tient, non contre `G`.

### Coût le plus lourd

**Épistémique.** Mes jugements de valeur n'ont aucun titre sous mon propre critère. « Ceci est mal » n'est ni un constat admis, ni un énoncé démontré ; je l'emploie pourtant tous les jours. Ma méthode, qui me sert contre `G`, me retire ici ce que presque tout le monde tient pour le plus sûr. S'y joint un coût existentiel, non probant : je n'ai rien à dire, au sens de D38, à qui demande si le pire était un mal. Et `¬G` sort de M5 comme elle y est entrée, sans route assumée ni source.

## 4. Réponses aux questions du synthétiseur

Signé : le naturaliste, 2026-12-24.

1. **« Un contingent a commencé », au sens (i).** *Suspendu.* Il entraîne « un contingent existe », que je suspends. Coût épistémique : je ne peux pas dire, sans hypothèse, d'une chose que je vois apparaître, qu'elle aurait pu ne pas être.
2. **Les parts des limites après scission** (Lim_K1e, K1o, C1e, C1c, C2, F1e, F1c, P1, P2, P3). *Écartées sans être niées*, toutes : ce sont des universels. Le traitement est le même, que la limite serve `G` (K1e, C1e, F1e) ou des routes vers `¬G` (C1c, C2, F1c). Coût métaphysique, pour les parts d'existence : je laisse possible un absent qui connaît, choisit ou vise. Coût épistémique, pour les autres. Si l'utilisateur dit que l'une fait partie du sens du mot, je l'admets comme définition.
3. **Lim_P2**, la glose de D35 ayant perdu « autre que `x` ». *Écartée sans être niée.* Coût épistémique : je n'exclus plus qu'une chose soit partie d'elle-même. Cela sert mon camp, et je le déclare : Lim_P2 est une prémisse de T57 (f), route vers `G`. Je ne l'écarte pas pour cela : je traite de même C1c, C2 et F1c, que des routes vers `¬G` emploient.
4. **M4-13.** *(a)* : une option de définition se classe tant qu'elle est à décider. Je l'ai fait en partie 2. Coût épistémique : une définition admise ne se classe plus, et ce qu'elle aurait favorisé cesse d'être affiché ; le journal doit le garder.
5. **Chx, Ag, « une chose vise dans `r` », « un contingent connaît », « un contingent vise ».** *Suspendues*, les cinq, comme Sav. Ce sont des énoncés d'existence, qu'un constat pourrait donner si M4-2 (a) tombait et si un critère d'enregistrement était écrit. Tr et Or sont des universels : ils restent écartés. Coût épistémique : je ne peux pas dire, au sens de D29 à D31, que je choisis, connais ou vise, alors que j'écris ceci.
6. **« Deux choses dans `r` ».** *Suspendu.* Deux actes d'enregistrer existent par Ac ; que l'un ne soit pas l'autre demande une observation `¬(a = b)`, qui n'est pas consignée. Je l'admettrai dès qu'elle le sera, au titre d'E1. Coût épistémique, léger : une prudence de registre, non un doute.
7. **L'existence de `k`, celle du tout de tous les contingents.** *Écartées sans être niées*, comme Mo. Chacune demande « **tous** les contingents », qu'aucun constat fini ne donne. Coût métaphysique : je laisse sans réponse « d'où vient l'ensemble ? », la question n'ayant pas d'objet établi. Je perds aussi tout emploi de `k` contre `G`.
8. **Reg_i.** *Écartée sans être niée* : c'est un universel. Je ne la nie pas, parce que sa négation affirme des inévitables, dont je n'ai aucun. Coût épistémique : aucune réponse à « y en aurait-il un seul ? ».

## 5. Ce que j'attends des autres

- **Théiste** : O_F et Fnd portent T65 (a), et rien ne les appuie dans M0 à M5. Quel appui leur donnes-tu qui ne soit pas « sinon, le pire ne serait pas un mal », coût existentiel ? Et d'Exv, Dép et O_D, laquelle abandonnes-tu ?
- **Nécessitariste** : ton être nécessaire a-t-il une valeur ? Si non, dis que tu tiens GN_V et par quelles prémisses ; si oui, lequel des trois cas de T68 vaut pour lui ?
- **Sceptique** : tu suspends Exv et tu agis. Y a-t-il, dans ton refus d'un acte, une prémisse en `Mauvais` ? Si non, quelle différence reste-t-il entre ta suspension et la mienne ?
- **Moraliste** : quel critère dirait qu'un enregistrement de « ceci est mauvais » est bien fait, et lequel de deux constats contraires retirer ? Sans lui, M5-8 (b) ne peut pas être retenue ; avec lui, je dois rouvrir ma suspension d'Exm. Dis aussi si O_U est ce que tu entends par « objectif ».
- **Vérificateur** : trois contrôles d'abord. Bdep et Bsc équivalent à Pr dans `r` (objection 1) ; H4_V, Fnd, O_D, Tdep donnent `□¬G` (objection 2) ; Fnd équivaut à `G` sous Exv, O_F, Dép (objection 4).
