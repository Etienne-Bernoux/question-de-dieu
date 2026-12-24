---
title: "Question de Dieu : M8, premier tour, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, souffrance, silence, attributs, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le sceptique

Brouillon examiné, au commit aaf0db1 : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Aucune contribution d'un autre membre n'a été lue. Les dérivations sont à la main. Deux scripts à moi, hors dépôt, ont contrôlé les modèles que j'ajoute et une partie de 𝔑★ : trente et un contrôles (vingt-cinq et six), aucun échec, code de retour 0 pour chacun. Quatre de ces contrôles portent sur un même tirage de 300 000 modèles, d'au plus trois choses et trois situations, sans contre-exemple. Un tirage n'est pas une preuve. Ce qu'ils n'ont pas contrôlé est dit en partie 7.

Je ne tiens aucune des hypothèses que je propose : elles servent à égaliser les charges.

## 1. Objections

### Sc-1. Trois lectures sur quatre de « mal » désignent la victime, non le mal

- **Cible** : definitions.md, D60, « **Lettre de schéma** `Ma(x)`, non un prédicat. Quatre lectures, aucune élue » ; D63, « `x` veut que `y` n'existe pas » ; D64 ; resultats.md, T98 (c), « De même pour chaque lecture `Ma`, constat et ponts lus avec elle. »
- **Type** : équivoque (contrainte 5) ; position mal rendue ; résultat valide qui ne dit pas ce qu'on lui fait dire.
- **Énoncé** : `Souffre(x)` se dit de celui qui souffre, `Lésé(x)` de celui à qui l'on fait tort, `Erre(x)` de celui qui se trompe. Or `Peut`, `Veut`, `Req` et `Empo` portent sur l'**existence** de ce `x`. Lu avec S, VM dit donc : un être nécessaire veut que n'existe aucune chose qui souffre. Personne ne tient cela : on demande pourquoi il laisse souffrir l'enfant, non pourquoi il laisse l'enfant exister. T98 (c) est démontré, et ce qu'il démontre sous S, T et E n'est pas l'objection.
- **Preuve** : trois effets, un par définition.
  - *Gratuit devient trop rare.* `{g, c, z} / {g, c, z} / {g}`, `g → c` et `g → z` dans `r` et `s2` ; `Souffre(c)` dans `r` seul ; `Bon(z)` ; `Empo(z, c)` dans `r`. `z` requiert que `c` existe, donc `c` n'est pas gratuit en lecture S ; or en `s2`, `z` et `c` existent et `c` ne souffre pas. Le bien demandait la personne, non sa douleur.
  - *Lib devient trop facile.* `{g, w, c} / {g}`, `g → w → c`, `Choisit(w, c)`, `Souffre(c)` : Nat lue avec S est fausse, parce que quelqu'un a choisi que `c` existe. Une maladie que nul n'a choisie passerait pour un mal choisi, dès que le malade a été voulu par ses parents.
  - *T99 (c) manque sa cible.* `{g, c} / {g, c}`, `Souffre(c)` dans `r` seul : la chose est inévitable, sa souffrance ne l'est pas ; T99 (c) ne dit rien d'elle.
- **Correction** : D60, ajouter : « Sous S, T et E, `Ma(x)` désigne ce qui subit ou se trompe. Les ponts de T98 à T100 y parlent de son existence, non de son état. » Puis inscrire les ponts sur l'état (partie 2, KM_e à Eff_e), avec lesquels la preuve de T98 est la même ; ou réserver T98 à T100 à la lecture M, `Mauvais` étant dit d'un acte ou d'un état tenu pour une chose (Act, M5). `Req` et Nat sont à réécrire de même.
- **Qui la correction sert** : `¬G`, dont elle rend l'objection dans sa forme vraie, et à qui elle ôte deux réponses trop faciles. Elle ne me sert pas : je suspends ces ponts avant comme après.

### Sc-2. Le silence : ce qui est écrit n'est pas ce qu'on objecte, et nul ne peut le dire de soi

- **Cible** : definitions.md, D65, « un contingent capable de connaître quelque chose ne connaît aucun être nécessaire, et ce n'est pas sa faute » ; resultats.md, T103 ; bilan.md, question 4, « (Ign ; tu es seul à pouvoir le dire.) », et table des renvois, ligne « Argument du silence, T93 (b), Par_s, Par_d », « traité : T103 ».
- **Type** : équivoque sur « connaître » (contrainte 5) ; position mal rendue ; renvoi donné pour traité.
- **Énoncé** : trois écarts.
  - *Connaître une chose, et la connaître pour nécessaire.* `Connaît(y, x)` veut dire « `y` connaît que `x` existe » (D30). Si la matière est nécessaire et que je sais qu'elle existe, je « connais un être nécessaire » sans le savoir, et Ign est fausse de moi. Celui qui se plaint d'un silence dit autre chose : « d'aucune chose je ne sais qu'elle est Dieu ». D30 exclut cette connaissance d'énoncé.
  - *Ignorer, et ne rien entendre.* On peut connaître et ne rien entendre ; on peut entendre et ne pas connaître. Le brouillon le reconnaît : « Les deux ne sont pas liés sans un pont entre `Dit` et `Connaît`, non inscrit. » Et `Dit` (D58) ne couvre qu'une parole sur ce en vue de quoi l'on existe. « Il ne m'a pas fait savoir qu'il est » ne s'écrit donc ni par l'un, ni par l'autre.
  - *« Tu es seul à pouvoir le dire. »* Pour affirmer Ign de soi, il faut savoir que rien de ce qu'on connaît n'est nécessaire. C'est une thèse sur les choses, non un regard sur soi. Qui tient `¬G` l'a gratuitement ; qui suspend `G` ne peut ni l'affirmer, ni la nier.
- **Preuve** : 𝔑, `Connaît(c, g)` : Ign est fausse de `c`, et rien dans le modèle ne dit que `c` tienne `g` pour nécessaire. 𝔑, `Connaît(c, c)`, `Dit(g, c, c)` : l'être nécessaire a parlé, et Ign est vraie. 𝔑, `Connaît(c, g)`, `Dit` vide : rien n'est dit, et Ign est fausse.
- **Correction** : D65, ajouter : « `Connaît(y, x)` ne dit pas que `y` sache `x` nécessaire. L'ignorance dont se plaint l'argument du silence, ne savoir d'aucune chose qu'elle est Dieu, demande une connaissance d'énoncé que D30 exclut : elle n'est pas écrite ici. » Table des renvois : « rappelé, non traité ». Question 4 : « Ton ignorance est-elle sans faute ? Tu peux dire ce que tu as cherché et n'as pas trouvé ; tu ne peux pas dire de toi seul que rien de ce que tu connais n'est nécessaire. »
- **Qui la correction sert** : des deux côtés. `¬G`, qui retrouve son objection ; et, sous `G`, celui qui tient un fondement impersonnel et connu sous un autre nom, dont elle dit l'issue. J'y ai un intérêt : je suis peut-être un cas d'Ign, et la correction dit pourquoi je ne l'affirme pas.

### Sc-3. « Compossibles » : un modèle commun n'est pas une possibilité

- **Cible** : index.md, question 4, « Lesquels, ajoutés, sont compossibles ? » ; bilan.md, « Que les attributs de D2 soient incompossibles : D2 seul a un modèle (modèle 1). »
- **Type** : équivoque sur « possible » ; chose admise d'office (contrainte 8).
- **Énoncé** : des attributs sont compossibles s'il se peut qu'une chose les ait ensemble. Pour ceux de D2, « il se peut » est `◇G`, et `◇G` donne `G` (T3d). Lire « a un modèle » comme « est possible », c'est donc donner `G`. Le script du module montre une absence de contradiction dans les énoncés écrits, rien de plus (T6). Le même mot, retourné, servirait l'autre camp : « `¬G` a un modèle » (modèle 2) donnerait `◇¬G`, donc `¬G`.
- **Preuve** : T3d et T7, [M0](../../m0/resultats.md) : `◇G` et `◇¬G` ne sont pas vraies ensemble. Or `G` et `¬G` ont chacune un modèle. « Avoir un modèle » ne peut donc pas vouloir dire « être possible ».
- **Correction** : index : « Lesquels, ajoutés, ont un modèle commun ? » Bilan : « Que les attributs de D2 se contredisent : D2 a un modèle (modèle 1), et sa négation aussi (modèle 2). Aucun des deux ne dit ce qui est possible. »
- **Qui la correction sert** : à la lettre, `¬G`, puisqu'elle retire un cadeau fait à `G`. C'est aussi ma thèse 3, concevoir n'est pas pouvoir être : elle m'arrange.

### Sc-4. « Sœur avec motif » : un jugement d'appui sans mesure, appliqué d'un seul côté

- **Cible** : resultats.md, Récapitulation, colonne « Sœur avec motif » ; T99, « aucun motif n'en est connu » ; T100, « **Sœur** : non trouvée avec motif. » ; T101, T104, T105, « non trouvée » ; T106, « Pas de sœur trouvée. » ; bilan.md, « Routes par camp ».
- **Type** : forme d'évidence sans cadre ; routes écrites sans leur sœur ; deux mesures (contrainte 7).
- **Énoncé** : une route est valide ou non ; ses prémisses sont établies ou non. « Avec motif » est un troisième état que rien ne définit. Il sert ici à écarter des routes vers `G`, tandis que des routes vers `¬G` passent avec des motifs que le texte déclare lui-même insuffisants : le motif de VM est « « il est bon », que ni D2 ni aucune lecture de H4 (D41) ne change en un vouloir ». Et la seule sœur dite motivée de T98, par SG, n'a dans M5 aucun motif écrit : seulement sa provenance, et « Fnd et O_F dans `r` donnent SG ». Le critère n'est donc pas appliqué. Sept résultats se lisent alors comme sans réponse. Or les sœurs existent, de la même forme et de la même faiblesse.
- **Preuve** : chaque ligne est un cas de L21 (a), sauf la dernière.

| Route vers `¬G` | Route sœur, vers `G` | Modèle commun | Prémisse retirée : témoin, `¬G` vraie |
|---|---|---|---|
| T100, par un choix | Exch, « une chose contingente choisit » ; Nch, « s'il n'existe aucun être nécessaire, aucune chose contingente ne choisit » | `{g, w, c} / {g}`, `g → w → c`, `Choisit(w, c)` | Exch : modèle 2 ; Nch : `{a, c} / ∅`, `a → c`, `Choisit(a, c)` |
| T101, par « l'emporte » | Mxr, « une chose existe sur laquelle rien de ce qui peut exister ne l'emporte » ; Nmx, « s'il n'existe aucun être nécessaire, PMM » | modèle 1 | Mxr : `{a, b} / ∅`, `Empo(a, b)`, `Empo(b, a)` ; Nmx : modèle 2 |
| T106, par le mérite | Exlo, « une chose est louable d'être bonne » ; Nlo, « s'il n'existe aucun être nécessaire, rien n'est louable d'être bon » | modèle 1, `Lou(a)` | Exlo : modèle 2 ; Nlo : modèle 2, `Lou(a)` |
| T98, en lecture S | Exs ; SG_S, « s'il n'existe aucun être nécessaire, rien ne souffre » | 𝔑, `Souffre(c)` | Exs : modèle 2 ; SG_S : modèle 2, `Souffre(a)` |
| T105, par « un contingent existe » | L7 : E1, Pr_c, Pc partout, (b), choix successifs, Pn_i donnent `G` ; « un contingent existe » n'y est pas même demandé | [M0](../../m0/resultats.md) | [M0](../../m0/resultats.md) |

  Pour T104 (a), la sœur n'est pas une route mais une définition : mettre « peut exister » dans ce que « Dieu » veut dire donne `G` dès qu'on accorde le mot (T3d), comme Om_U donne `¬G`.
- **Correction** : remplacer « Sœur avec motif » par deux colonnes, « Sœur formelle » et « Prémisse établie », la seconde portant « aucune » partout. Inscrire les routes ci-dessus. Retirer « non trouvée ».
- **Qui la correction sert** : `G`, par le nombre de routes écrites ; il ne mesure rien. Je ne connais pas de motif suffisant à Nch, Nmx, Nlo ni SG_S, et pas davantage à VM, Mc, Mm ou Mér.

### Sc-5. La forme d'évidence est écartée pour une mauvaise raison, et revient par les mots

- **Cible** : index.md, « le cadre n'a pas de mesure sur les situations » ; bilan.md, M8-6, « (b) inscrire une mesure sur les situations » ; hypotheses.md, Nat, « y compris ceux où aucun vivant ne paraît ».
- **Type** : raison fausse d'un refus juste ; option qui ne peut pas faire ce qu'on en attend ; évidence sans cadre.
- **Énoncé** : le brouillon laisse croire qu'avec une mesure sur les situations, « le mal rend `G` moins crédible » s'écrirait. Non. `G` est vraie dans toutes les situations d'un modèle, ou dans aucune ; toute mesure sur elles lui donne tout, ou rien, quel que soit le mal. M6 l'a déjà dit : « donc aucune mesure sur les situations ne la porte ». L'argument demande de peser des hypothèses l'une contre l'autre, non des situations. Il demande aussi une règle qui fasse passer d'un poids à une croyance.
  Entre-temps, l'évidence revient sans être nommée. « Y compris ceux où aucun vivant ne paraît » n'ajoute rien au coût de Lib : cela dit qu'elle est peu croyable.
- **Preuve** : T7 et T81 (d), [M6](../../m6/resultats.md).
- **Correction** : partout où la raison est donnée, écrire : « Une mesure sur les situations n'y suffirait pas : `G` y a partout la même valeur (T7). Il faudrait un poids sur les hypothèses, et une règle de croyance ; ni l'un ni l'autre n'est au socle. Même mesure pour « le bien rend `G` plus crédible ». » M8-6 (b) : « inscrire un poids sur les hypothèses, avec sa règle ». Retirer la clause de Nat.
- **Qui la correction sert** : `¬G` d'abord, dont elle décrit exactement ce qui manque à sa forme la plus courante, et `G` à égalité pour la forme inverse. Le retrait de la clause de Nat sert `G`. Que rien ne soit formulé me sert, moi : je le déclare en M8-6.

### Sc-6. Lj confond un état du dossier et une thèse sur nos limites

- **Cible** : hypotheses.md, Lj, « Ce n'est pas un énoncé du langage objet : c'est un refus d'établir Grt », et « pris étroitement (sur la seule compensation), il ne retire que Grt, et de même il défend d'affirmer Bpg ».
- **Type** : équivoque ; coût tu ; position mal rendue, la mienne et celle du théiste.
- **Énoncé** : deux choses portent ce nom.
  - **Lj_n**, un état du dossier : « Grt n'est pas établie ; ne pas voir de bien n'est pas voir qu'il n'y en a pas. » C'est la contrainte 7, et c'est ma position. Elle vaut de tout énoncé, des deux camps, à une date. Elle ne dit rien de ce que nous pourrions établir demain.
  - **Lj_t**, une thèse : « nous ne pouvons pas juger des raisons qu'aurait un être nécessaire. » Le théiste qui répond à l'objection dit cela. C'est une thèse sur nous et sur lui, donc une charge. Je ne la tiens pas : je ne sais pas ce que nous pouvons.

  Le brouillon ne décrit que deux portées de la seconde, l'une sur tout le bien et le mal, l'autre sur la seule compensation. Il manque la portée du milieu, celle de la phrase telle qu'on la dit : *les raisons d'un tel être*.
- **Preuve** : ce que Lj_t retire, à sa portée propre.
  - *À l'objection.* VM, Vg, Vl, Mc, Rpr et Mm disent ce qu'un tel être voudrait, ferait connaître, réparerait ou choisirait. Qui ne peut pas juger de ses raisons n'a plus d'appui pour aucun. **Elle se retourne donc contre l'objection elle-même**, et plus largement que par Grt : l'objecteur aussi prétendait savoir ce que voudrait un tel être.
  - *À qui l'emploie pour défendre `G`.* Bpg, « il y a une raison » ; H4_F et H4_C, « tout ce qu'il vise, ou choisit, est bon » ; l'attente d'une réparation ; la confiance dans une parole, puisqu'il pourrait avoir une raison inconnue de la laisser fausse. Celui qui dit « nous ne pouvons pas juger » puis « il ne nous abandonne pas » a repris d'une main ce qu'il donnait de l'autre.
  - *À qui l'emploie dans l'autre sens*, « nul ne peut dire qu'un tel être soit bon, mais il aurait dû empêcher ceci » : le même coût ; VM tombe avec H4_F.
  - *À elle-même.* Pas de contradiction : elle parle de nous. Mais elle suppose que ses raisons, s'il existait, nous dépasseraient ; c'est déjà juger un peu de lui.
  - *Ce qu'elle ne retire pas.* SG et Nk, qui parlent du cas où il n'existe pas ; Kall, Om_E, Cnst, qui ne parlent pas de raisons ; T105.
- **Correction** : scinder Lj en Lj_n et Lj_t ; écrire la portée du milieu et ses deux listes ; ajouter Lj_t à la table des camps, « aucune route ; retire un appui à VM, Vg, Vl, Mc, Rpr, Mm d'un côté, à Bpg, H4_F, H4_C de l'autre » ; l'ajouter au renvoi à M9, d'où elle est absente.
- **Qui la correction sert** : `G` un peu plus, puisque six ponts vers `¬G` perdent leur motif ; elle fait payer le même prix à qui s'en sert. Mon intérêt : ma position cesse d'être prise pour la réponse d'un camp.

### Sc-7. PMM : une affirmation fausse sur l'infini, et un argument qu'on fait se retourner tout seul

- **Cible** : hypotheses.md, PMM, « avec trois choses finies, l'emporter doit tourner en rond, ou il en faut une infinité (M8-5) » ; bilan.md, M8-5, « sous (b), les témoins en cycle de T101 tombent ; il en faut d'infinis » ; resultats.md, titre de T101, « « Il n'y a pas de meilleur » se retourne ».
- **Type** : énoncé faux (M8-5) ; position mal rendue ; coût compté deux fois.
- **Énoncé** : `Empo` est « lu dans `s` » (D64), tandis que PMM et Mm comparent des choses de situations différentes. Un ordre strict *dans chaque situation* n'empêche donc pas de tourner d'une situation à l'autre : sous (b), telle qu'écrite, deux choses suffisent, et il n'en faut pas d'infinis. Le texte de PMM, « doit tourner en rond », reste juste si l'on y compte ces tours-là ; il ne le dit pas.
  Quant au retournement : celui qui répond « il n'y a pas de meilleur » refuse par là qu'on puisse exiger le meilleur, donc Mm. H3_C, Lim_C1c, `G` et PMM entraînent la négation de Mm : ce n'est pas un coût de plus, c'est sa réponse. Il ne garde jamais les deux.
- **Preuve** : `{a, b} / {a, b} / ∅`, `Empo(a, b)` dans `r`, `Empo(b, a)` dans `s2` : ordre strict dans chaque situation, PMM vraie, `¬G`. Avec `G` : `{g, c} / {g, c} / {g}`, `g → c` dans `r` et `s2`, `Empo(g, c)` dans `r`, `Empo(c, g)` dans `s2`. Ni infini, ni cycle dans une situation.
- **Correction** : D64 et M8-5 : dire si l'on compare dans une situation, ou d'une situation à l'autre, et prévoir pour (b) un ordre strict qui ne dépende pas de la situation ; alors seulement il faut une infinité de choses. Titre de T101 : « « Il n'y a pas de meilleur » ne va pas avec « il choisit le meilleur » ». Retirer de PMM « la réponse, jointe au pont qu'elle voulait désarmer, se retourne ».
- **Qui la correction sert** : `G`, pour le titre et PMM. La précision sur l'ordre ne sert aucun camp que je voie : elle charge la prémisse d'une route vers `¬G`, et la réponse du théiste avec elle.

### Sc-8. « Aucun trouvé » n'est pas « neutre »

- **Cible** : hypotheses.md, « « Aucun camp trouvé » : non cherché au-delà des modèles de [resultats.md](resultats.md) et d'une recherche aléatoire » ; bilan.md, colonne « Ce que l'option sert », M8-1, M8-2, M8-5, M8-8.
- **Type** : asymétrie tue ; aveu mis au mauvais endroit.
- **Énoncé** : « aucun trouvé » dit qu'on n'a pas cherché loin. Dans un tableau de décision, on le lira « sans effet ». Quatre effets se voient sans chercher loin.
  - **M8-1 (a)** retire tout appui possible aux constats d'où partent T98 à T103. E1, d'où part L7 vers `G`, reste établi. L'option allège donc `G` : une route vers `G` part d'un fait établi, aucune route de M8 vers `¬G` ne le peut.
  - **M8-1 (c′)** n'est pas « pour les deux camps » à égalité : Exs établie, `¬G` a ses ponts inscrits ; `G` n'a pas SG_S, que le module n'écrit pas.
  - **M8-2 (c)**, élire `Souffre`, retire à `G` la route T65 (a) : modèle 2, `Souffre(a)`, rien de bon ni de mauvais ; Fnd et O_F y sont vraies à vide, et `¬G` l'est. Il faut leur joindre Sm. La même élection laisse T98 entière. Elle sert `¬G`.
  - **M8-8 (b)**, « sait que `y` est mauvais », alourdit KM et ouvre une issue à `G` : il connaît la chose sans la savoir mauvaise.
- **Preuve** : modèle dit ; lecture des prémisses de L7 et de T98 à T103.
- **Correction** : écrire dans la colonne l'effet ci-dessus ; ailleurs, remplacer « aucun trouvé » par « non cherché ». Exs : « Camp : **les deux** » devient « `¬G` par les ponts inscrits ; `G` par SG_S, ou par Sm, Fnd et O_F ».
- **Qui la correction sert** : M8-1, `¬G`, car elle dit ce que (a) lui coûte ; M8-2 et Exs, `G` ; M8-8, `¬G`. Je soutiens M8-1 (a) : l'objection porte contre moi, et je la reprends en partie 5.

### Sc-9. Les coûts sont écrits d'un seul côté

- **Cible** : resultats.md, T98, « **Coûte à** qui tient `G` et Exm : nier KM, PM, VM ou Eff, chacun avec son coût. » ; T102, « Le même tort sert les deux » ; T103, « va vers `G` sous un pont sans appui » ; hypotheses.md, Nk, « Coût métaphysique sous `¬G` : nul » ; bilan.md, « elles ne peuvent l'employer que comme concession du théiste ».
- **Type** : deux mesures (contraintes 3 et 7).
- **Énoncé** :
  - T98 dit ce que paie `G` avec un mal, non ce que paie `¬G` avec le même mal : nier SG, donc nier Fnd ou O_F.
  - « Nier KM, PM, VM ou Eff » se lit comme quatre coûts. Il suffit d'en nier une, et l'on peut dire « l'une au moins » sans savoir laquelle.
  - Nk est dite « sans appui » ; Mc, juste à côté, ne l'est pas. Aucun pont n'en a : l'index l'écrit.
  - Le coût de nier Nk est dit « nul » sous `¬G`. Mais nier Nk, *c'est* affirmer `¬G` et Savc. Il faut l'écrire, comme on écrit « un être nécessaire existe et » pour chaque pont adverse.
  - T102 : ce n'est pas le même tort. (a) part d'un tort que rien ne répare, (b) de ce que tout tort est réparé. Ces deux prémisses s'excluent. Le carré d'un même constat est : Exl, et « s'il n'existe aucun être nécessaire, aucun tort n'est subi ».
  - « Concession du théiste » : une route « si, alors » n'emprunte rien. Et sous M5-8 (a) personne n'a d'appui pour Exm, le théiste non plus.
- **Preuve** : lecture ; pour T102, Irr est la négation de Rpa.
- **Correction** : ajouter à T98, T102 et T103 la ligne « Coûte à qui tient `¬G` » ; écrire « l'une au moins » ; donner la mention « sans appui » à tous les ponts, ou à aucun ; Nk : « Si tu la nies, il n'existe aucun être nécessaire et un contingent connaît. » Bilan : « personne n'a d'appui établi pour Exm ; chacun peut l'employer sous un « si » ».
- **Qui la correction sert** : T98, T103 et Nk, `G` ; la dernière, `¬G`.

### Sc-10. « Immuable » sans le temps

- **Cible** : definitions.md, titre de D67, « Immuabilité et simplicité », et « Ne couvre pas : la variation dans le temps. » ; resultats.md, T105, « Une science de tout et une science qui ne varie pas ne vont pas ensemble avec un contingent » ; bilan.md, question 5.
- **Type** : équivoque (contrainte 5) ; renvoi à M8 non traité.
- **Énoncé** : « immuable » se dit de ce qui ne change pas avec le temps. D67 l'emploie pour ce qui serait le même dans toute situation possible. Un être qui ne change jamais, et qui aurait pu connaître autre chose, est immuable au sens courant, et T105 ne le touche pas. Le lecteur conclura qu'un Dieu immuable et omniscient exclut le contingent ; rien ne le montre. La réserve est écrite, mais sous un titre qui dit le contraire.
  Le temps manque aussi ailleurs. « Un tort que rien ne répare » : jamais, ou pas encore ? « Il veut, il peut, et la chose existe » (Eff) : et s'il la fait cesser demain ? Le bilan écrit « reste », qui est un mot de durée.
- **Preuve** : aucun énoncé de M8 ne porte de date (index : « M8 n'emploie aucun mot du temps »). La variation dans le temps m'était transmise, et à M8, par M3 et M4 ; le bilan la dit « non traité ».
- **Correction** : D67, « Invariance d'une situation à l'autre » ; conséquence de T105 : « Ceci ne dit rien d'un être qui ne change pas dans le temps. » Question 5 : « Tiens-tu que Dieu ne change pas dans le temps, ou qu'il n'aurait pu en rien être autre ? » Eff, Irr, Rpr : ajouter « sans date : « pas encore » ne s'écrit pas ».
- **Qui la correction sert** : `G`, et aussi celui qui tient un fondement impersonnel et sans changement.

### Sc-11. « Gratuit » n'est ni « pour rien », ni « qu'on pouvait éviter »

- **Cible** : definitions.md, D64, « En clair : « pour rien ». » ; bilan.md, M8-4, « non cherché pour (b) » ; resultats.md, T99 (c).
- **Type** : glose fausse ; option non examinée.
- **Énoncé** : T107 (d) montre une chose gratuite qui a un but donné : elle n'est donc pas « pour rien ». À l'inverse, « non gratuit » est dit d'un mal qu'un bien requiert, même si un bien égal pouvait exister sans lui ; et un mal inévitable est requis par tout, sans rien expliquer.
  Sous M8-4 (b), T99 (c) change. Un bien causé par un mal n'est pas nécessaire, puisqu'il a une cause (D2), que le mal soit contingent ou non. Mais il peut être inévitable, ce que (c) exclut sous (a).
- **Preuve** : `{y, z} / {z}`, `y → z` dans `r`, `Mauvais(y)`, `Bon(z)`, `Empo(z, y)` : `y` est contingent, `z` inévitable, et `z` a `y` pour cause.
- **Correction** : remplacer la glose par « En clair : aucun bien plus grand ne l'exigeait. » Ajouter : « Un mal non gratuit peut avoir été évitable au prix d'un autre bien. » M8-4 : « sous (b), T99 (c) devient : `z` n'est pas nécessaire ; il peut être inévitable ».
- **Qui la correction sert** : la glose, `G` ; « évitable au prix d'un autre bien », `¬G` ; M8-4, aucun que je voie.

### Sc-12. « Permettre » n'est nulle part

- **Cible** : definitions.md, table des croisements, et D62, D63 ; resultats.md, « Ce qui ne se tire pas ».
- **Type** : mot attendu et non écrit (contrainte 5).
- **Énoncé** : toute la dispute est dans la différence entre faire, vouloir et laisser. Le brouillon a `Cause`, `Veut` et `Peut`, sans dire ce que « laisser » en fait. Or cela s'écrit sans terme premier de plus, et donne un résultat que les deux camps doivent regarder.
- **Preuve** : soit `Laisse(x, y) := E(y) ∧ Connaît(x, y) ∧ Peut(x, y) ∧ ¬Veut(x, y)`. `G`, Exm, KM, PM et Eff entraînent que tout être nécessaire laisse toute chose mauvaise de `r`. 1. KM et PM donnent les deux premières conditions. 2. Eff exclut alors `Veut`. VM n'y est pas employée. Script : 4 427 modèles tirés où les prémisses tiennent, aucun contre-exemple.
- **Correction** : inscrire `Laisse` et ce résultat ; dire que « laisser » n'est ni causer, ni vouloir que cela soit, et que passer de « il laisse » à « il est mauvais » est un pont non inscrit.
- **Qui la correction sert** : des deux côtés. Elle ôte à `G` « il ne le veut pas, donc il n'y est pour rien » ; à `¬G`, « il le laisse, donc il n'est pas bon ».

### Sc-13. T104 (a) : une puissance que personne ne revendique

- **Cible** : resultats.md, T104, « La puissance sans restriction, mise dans la définition de Dieu, rendrait `¬G` vrai par définition » ; bilan.md, « La puissance sans restriction équivaut à `¬G` » ; definitions.md, D66.
- **Type** : position mal rendue ; deux sens de « pouvoir ».
- **Énoncé** : Om_U demande de pouvoir causer toute chose, soi compris ; D4 l'exclut de quiconque. Qui dit « tout-puissant » ne revendique pas de se causer. Et Om_U, Om_A, Om_C parlent de causer (`◇Cause`), Om_E d'empêcher (`Peut`) : aucune n'entraîne l'autre, et le titre commun « Puissance » le cache.
- **Preuve** : 𝔑, `Peut` vide : Om_C vraie, Om_E fausse. `{g, c} / {g}` sans cause, `Peut(g, c)` : Om_E vraie, Om_C fausse.
- **Correction** : bilan : « La puissance de causer toute chose, soi compris, équivaut à `¬G` ; Om_A, sans « soi », ne l'est pas. » D66 : séparer « pouvoir causer » et « pouvoir empêcher ».
- **Qui la correction sert** : `G`.

### Sc-14. La liberté : choisir le mal, ou choisir ce dont il suit

- **Cible** : hypotheses.md, Lib, « tout mal vient d'un choix d'un contingent » ; premisses.md, encodage de Nat, « `∃y (Ma y ∧ ¬∃w (cont w ∧ Choisit(w,y)))` ».
- **Type** : position mal rendue ; texte et encodage qui diffèrent.
- **Énoncé** : « vient d'un choix » n'est pas « est choisi ». Celui qui répond par la liberté parle le plus souvent de suites : un choix, et un mal que personne n'a voulu. L'encodage exige que le mal lui-même soit choisi : il rend la réponse plus forte, donc plus coûteuse, que ce qu'elle dit.
- **Preuve** : `{g, w, d, c} / {g}`, `g → w → d → c`, `Choisit(w, d)`, `Mauvais(c)` : le mal vient d'un choix ; Nat, encodée, y est vraie, donc Lib fausse.
- **Correction** : deux formes, « choisi » et « issu, directement ou non, de ce qui est choisi » ; Vl et Nat relues avec chacune.
- **Qui la correction sert** : `G`.

### Sc-15. T97 (b) : une liste fausse, une « absence de contradiction » trop vite dite

- **Cible** : resultats.md, T97, « Seuls sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr. » et « aucune contradiction ».
- **Type** : énoncé faux ; portée à dire.
- **Énoncé** : dans 𝔑★ sont fausses aussi, parmi ce que hypotheses.md range sous « Ponts » : PMM et Rpa (sous « Ponts des autres formes »), Om_U, Imm_K, Imm_C, Cnst et Pier (sous « Ponts des attributs »), et Prn. Par ailleurs, le mal y est gratuit pour une seule raison : `d` est bon et requiert `c`, mais `Empo` est vide. Enfin, « aucune contradiction » vaut d'énoncés dont les mots n'ont aucun axiome (L22). Cela montre que rien n'est dit sur eux, non qu'un tel être soit pensable jusqu'au bout.
- **Preuve** : évaluation par script. `g → d` dans `r` seul : Cnst est fausse.
- **Correction** : la liste complète ; « aucune contradiction dans ce qui est écrit : les mots de M8 n'ont pas d'axiome (L22) ».
- **Qui la correction sert** : `¬G` un peu, dont l'objection n'est plus dite « sans contradiction » sans réserve. Même réserve pour les modèles de `¬G`.

### Sc-16. Le bilan ne dit pas ce que paie celui qui suspend, et penche dans une case

- **Cible** : bilan.md, « Les trois objections à la même mesure », deux colonnes ; « Ce que chaque cas donne à vivre », « reste, avec un fondement indifférent », « ne pas savoir à qui la dire » ; index.md, « Trois conjonctions sur les attributs excluent `G` ou un contingent (T104, T105, T106) ».
- **Type** : position absente, la mienne ; mot qui penche.
- **Énoncé** : le premier tableau oublie qui suspend `G`. Il paie pourtant : il ne peut employer aucune des trois objections, ni en être délivré. « Indifférent » dit plus que « ne le veut pas » : une pierre n'est pas indifférente. La première colonne suppose un être qui veut empêcher et un mal qui existe : c'est nier KM, PM ou Eff, et la colonne ne le dit pas. « Ne pas savoir à qui la dire » est trop peu : on peut la dire à ceux qui sont là ; ce qu'on ne sait pas, c'est s'il y a quelqu'un d'autre. Enfin T104 (a) n'est pas une conjonction, c'est un seul attribut.
- **Preuve** : lecture. Pour la première colonne, contraposée de T98 (b).
- **Correction** : une troisième colonne, « Qui suspend `G` » : « Souffrance : aucun appui pour dire qu'elle est un mal, ni qu'elle sert, ni qu'elle ne sert à rien. Silence : ne peut pas dire qu'il y en a un. Attributs : aucune conjonction exclue ne le touche ; il ne sait pas non plus si l'une est vraie. » « Indifférent » devient « qui ne le veut pas réparé ». « Ne pas savoir à qui la dire » devient « ne pas savoir s'il y a, au-delà de ceux qui la voient, quelqu'un à qui la dire ». Index : « Des attributs, seuls ou joints, ».
- **Qui la correction sert** : aucun camp pour la colonne ; elle me charge. « Indifférent » : `G` impersonnelle.

**Relus sans objection sur leur validité** : L22 ; T98 (a), (b) ; T99 (a), (b), et (c) sous M8-4 (a) ; T100 ; T101 ; T102 ; T103 ; T104 ; T105 ; T106 ; T107. À la main. Mes objections visent ce qu'on leur fait dire.

## 2. Mes hypothèses

### Celles du brouillon

Je n'en nie aucune. Nier un pont « si `N`, ... », c'est affirmer `G` ; nier Nk ou SG, c'est affirmer `¬G`. Je n'ai de titre pour ni l'un, ni l'autre.

| Énoncés | Position | Coût de ne pas trancher |
|---|---|---|
| Exm, Exs, Exl, Irr, Grt, Nat, Cm | suspend | épistémique, lourd : je ne peux dire d'aucune douleur qu'elle est un mal, ni même, sous M8-1 (a), écrire qu'elle est là. Existentiel : partie 4 |
| Ign, Savc | suspend. Savc entraîne Sav, que je suspends depuis M4 ; Ign contient Savc | épistémique : je suis peut-être l'un des cas et ne peux pas le dire (Sc-2) |
| Sm | suspend | épistémique : je ne dis pas ce que « mauvais » ajoute à « souffrir » |
| KM, PM, VM, Vg, Vl, Eff, Mm, Rpr, Mc, Kall, Imm_K, Imm_C, Cnst, Bn, Lo | suspend | épistémique : je ne dis pas ce que ferait un être nécessaire |
| Nk, Rpn, Rpa, Bpg, Lib, PMM, Prn, Mér | suspend | épistémique : de même du côté opposé |
| Om_U | suspend ; équivaut à `¬G` (T104 (a)) | celui de suspendre `G` |
| Om_A, Om_C, Om_E, Pier | suspend ; Pier contient `G` | de même |
| Lj | assume Lj_n ; suspend Lj_t | Lj_n est la contrainte 7 : si elle tombe, tout ce que je suspends serait à trancher |

Provenance : ces suspensions suivent mes thèses 1 à 3, telles que ma [fiche](../../../population/ph-sceptique.md) les porte. Lj_n vient de la contrainte 7 du [protocole](../../../methode/protocole.md).

### Celles qui manquent, à inscrire sans les admettre

`N` se lit comme au brouillon. « de `y` » : d'une chose `y` de `r` qui est `Ma`.

| Nom | Texte | Si tu la nies | Accepter coûte aussi | Provenance |
|---|---|---|---|---|
| **KM_e, PM_e, VM_e** | Si `N`, tout être nécessaire connaît que `y` est `Ma` ; peut empêcher que `y` soit `Ma` ; veut que `y` ne soit pas `Ma` | un être nécessaire existe et ignore cet état, n'y peut rien, ou ne veut pas qu'il cesse. Métaphysique | trois termes premiers de plus, sur un état ; les motifs de KM, PM, VM, ni plus ni moins forts | Sc-1 |
| **Eff_e** | Aucun être nécessaire n'a les trois à la fois, quand `y` est `Ma` | un être sait, peut, veut, et l'état demeure. Épistémique | aucune volonté contraire | Sc-1 |
| **SG_S** (et SG lue avec T ou E) | S'il n'existe aucun être nécessaire, rien ne souffre (n'est lésé ; n'erre) | `¬G`, et une chose souffre. Aucune contradiction : modèle 2, `Souffre(a)` | dire ce qui, sans être nécessaire, empêcherait de souffrir ; je ne le vois pas | SG (M5), lue avec D60 |
| **Exch ; Nch** | textes en Sc-4 | aucun contingent ne choisit ; `¬G`, et un contingent choisit | M4-2 (a) : aucun choix n'est observé ; un motif pour Nch | T100, L21 |
| **Exlo ; Nlo** | textes en Sc-4 | rien n'est louable ; `¬G`, et une chose l'est | dire ce qui rend louable | T106, L21 |
| **Mxr ; Nmx** | textes en Sc-4 | tout est dépassé ; `¬G`, et une chose ne l'est pas | un maximum, et le sens de « l'emporte » | T101, L21 |
| **Exj ; Njo** | Une chose jouit ; s'il n'existe aucun être nécessaire, rien ne jouit. Ensemble : `G` | rien n'éprouve de joie ; `¬G`, et une chose en éprouve | dire ce que la joie doit à un être nécessaire | D59, « ce qui peut se tirer d'une souffrance peut se tenter d'une joie » : aucune route du brouillon n'emploie `Jouit` |
| **Lj_n, Lj_t** | textes en Sc-6 | (n) le défaut d'appui tranche ; (t) nous pouvons juger de ses raisons | (n) ne conclure sur rien ; (t) les deux listes de Sc-6 | Lj, contrainte 7 |

Et une abréviation, `Laisse` (Sc-12).

## 3. Mes routes

Mon « camp » n'est pas une conclusion sur `G`. Ce que M8 lui donne se dit en trois lignes.

1. Les constats seuls n'excluent ni `G`, ni `¬G` (T97 (a)). Démontré ; je le tiens, si les définitions sont admises.
2. Chaque route de T98 à T106 a une prémisse au moins qui n'est pas établie. Le bilan l'écrit ; je le tiens, à cette date.
3. Donc aucune de ces routes n'établit `G`, ni `¬G`, à cette date.

**Ce que M8 ne me donne pas.** Que la question soit indécidable. Qu'il faille suspendre : (3) dit ce qui n'est pas établi, non ce qu'on doit croire. Que les charges soient égales : je ne les ai pas pesées, et personne ici ne le peut (Sc-5).

**Les routes sœurs, contre moi.** Elles partent d'une règle de croyance, d'une force égale à celle que je suis.

- *Vers `¬G`.* (i) Aucune existence sans appui n'est à tenir. (ii) `G` affirme une existence, sans appui établi. Donc `G` est à écarter. Je ne tiens pas (i) si « écarter » veut dire « nier » : ce serait passer de « non établi » à « faux » (T81, conséquence).
- *Vers `G`.* (i′) Ce qui paraît tel à quelqu'un est à tenir jusqu'à preuve contraire. (ii′) À beaucoup, il paraît qu'un tort sera réparé, ou qu'on leur a parlé. Je ne tiens pas (i′) : elle donnerait aussi bien Grt à qui il paraît que sa peine n'a servi à rien.
- *Et ma règle ?* « Sans démonstration à partir de ce qui est admis, suspends » n'est pas démontrée non plus. C'est une norme de pensée ; aucune n'est inscrite. Je l'emploie, je ne l'établis pas. Mon coût, épistémique, est le même que le leur.

**Du même constat, dans la lecture que je demande**, les deux routes : Exs et SG_S donnent `G` ; Exs, KM_e, PM_e, VM_e, Eff_e, lues avec S, donnent `□¬G`. Preuve de la seconde : soit `g` nécessaire et `y` qui souffre ; les trois premiers ponts donnent à `g` ce qu'Eff_e exclut ; T3d. Modèle commun : modèle 2, `Souffre(a)`. Témoins, `G` vraie : modèle 1 sans Exs ; sans l'un des ponts, 𝔑, `Souffre(c)`, les deux autres remplis par `g` ; sans Eff_e, les trois remplis. Je n'en tiens aucune prémisse.

## 4. Les trois objections

### La souffrance

**Position.** Elle ne tranche pas. L'objection est valide dès qu'on lui donne ses ponts ; je n'ai d'appui ni pour eux, ni pour leur refus. Je ne dis pas qu'elle échoue : je dis que rien n'y est établi, d'aucun côté.

**Coûts.**

- *Contradiction logique* : aucune que je voie. Performative : je dis « je ne peux pas l'écrire » d'une chose que j'éprouve peut-être en l'écrivant. Ce n'est pas une contradiction, car je ne nie pas l'éprouver ; c'en serait une si je disais que rien ne souffre.
- *Épistémique*, le plus lourd de tout M8 : ce qui est le plus sûr pour celui qui le vit n'entre pas dans ce que je tiens pour établi. Et je ne peux dire d'aucune peine ni qu'elle a servi, ni qu'elle n'a servi à rien.
- *Existentiel, à part, qui ne prouve rien* : à celui qui souffre, je n'ai pas de réponse. Je ne peux pas lui dire que quelqu'un le voit, ni que personne ne le voit ; ni qu'il sera consolé, ni qu'il n'a rien à attendre. Ceux qui tranchent peuvent au moins lui dire où il en est. Moi, je le laisse dans la question. Je peux l'aider sans l'avoir tranchée, mais ce geste n'est pas fondé dans ce que j'établis, et je ne prétends pas qu'il le soit.

**Même mesure.** J'exige du théiste qu'il dise quel pont il refuse, ou « l'un au moins » ; du naturaliste, qu'il dise ce qu'il refuse de SG, Fnd ou O_F s'il tient qu'il y a un mal. De moi : que je ne me serve pas de la souffrance contre l'un après avoir dit que je ne peux pas l'écrire.

### Le silence

**Position.** Je ne peux pas dire qu'il y a un silence. Un silence est de quelqu'un ; ne rien entendre n'en est pas un tant qu'on ne sait pas s'il y a quelqu'un. Sous `¬G`, « Ign » ne dit d'ailleurs que Savc (T103 (c)). Mc et Nk sont suspendues ensemble.

**Coûts.** *Contradiction logique* : aucune. *Épistémique* : je suis peut-être le cas dont parle l'objection, et je ne peux pas témoigner pour elle (Sc-2). *Existentiel, à part* : ne pas même savoir s'il y a un silence. L'un peut se plaindre d'être laissé sans réponse, l'autre peut cesser d'attendre ; suspendre n'autorise ni la plainte, ni le repos.

**Même mesure.** Que je n'aie rien entendu n'est pas un appui pour `¬G` ; que d'autres disent avoir entendu n'en est pas un pour `G`. Et je ne dis pas que mon ignorance est sans faute : je n'ai pas de quoi l'établir.

### La cohérence des attributs

**Position.** Ce qui est démontré, je l'accepte comme conditionnel : qui joint Kall, Imm_K, Lim_K1o et un contingent n'a plus de modèle avec `G`. Je ne tiens aucun de ces attributs, ni leur refus. Un modèle ne me donne pas une possibilité (Sc-3), et une conjonction exclue ne me donne pas `¬G` : elle dit ce qu'on ne peut pas tenir ensemble.

**Coûts.** *Contradiction logique* : aucune. *Épistémique* : je ne peux pas dire à celui qui prie un Dieu immuable et omniscient si ce qu'il pense tient ; seulement que, dans un sens précis de ces mots, cela ne va pas avec un contingent. *Métaphysique* : aucun, je n'affirme rien. C'est aussi un avantage, et je le dis : je ne paie ici aucun prix de cette sorte parce que je ne propose rien. *Existentiel* : faible.

**Même mesure.** La cohérence de mes propres suspensions n'est pas examinée ici. Suspendre `G`, Savc et Exm à la fois, tout en raisonnant sur elles, demande que raisonner ne soit pas déjà connaître ; je ne l'établis pas (M6, ligne Sav de ma fiche).

## 5. Points à trancher

| N° | Je soutiens | Pourquoi | Ce que cela sert | Coût | Je redouterais |
|---|---|---|---|---|---|
| M8-1 | (a), comme lecture de travail | aucun critère écrit ne dit quel enregistrement retirerait « `a` souffre » | **m'arrange** : aucun constat à recevoir. Allège `G` (Sc-8) | l'objection perd le seul de ses points de départ que chacun croit avoir ; je ne peux écrire ma propre douleur | (b) : un mot de M8 dans une base touche la nécessité elle-même |
| M8-2 | (a), avec Sc-1 | aucune lecture n'entraîne une autre | aucun camp si SG_S est inscrite ; sinon `¬G` par la lecture S | chaque route est à relire quatre fois | (c) : retire T65 (a) à `G` sans le dire |
| M8-3 | (a) | (b) et (c) changent ce que « Dieu » veut dire ; D1 est à l'utilisateur | aucun que je voie | « tout-puissant » n'a pas un sens unique | (c) : tranche `¬G` par un mot |
| M8-4 | (a) | c'est le sens de « exigé » | T99 (c) dans sa forme forte, donc `¬G` un peu | « requis » ne dit pas « servi par » | (b), si T99 (c) était gardé tel quel (Sc-11) |
| M8-5 | (a), en disant si l'on compare d'une situation à l'autre | (b) telle qu'écrite ne fait pas ce qu'on en dit (Sc-7) | rend PMM peu coûteuse : une réponse à `G`, une prémisse à T101 | « l'emporte » peut tourner en rond, ce qu'un bien plus grand n'admet guère | (b) sans correction |
| M8-6 | (a), pour la raison de Sc-5 | ni poids sur les hypothèses, ni règle de croyance | **m'arrange** : retire à `¬G` sa forme la plus courante, à `G` la forme inverse ; ce qui reste mène à suspendre | l'argument que la plupart des gens ont en tête n'est pas examiné ; il faut le leur dire | (b) telle qu'écrite : elle semblerait mesurer, et ne mesurerait rien |
| M8-7 | (a) | `Doit` porte sur une action ; ignorer n'en est pas une | aucun que je voie | « faute » n'est expliqué par rien | (b), sans le pont entre ignorer et manquer à un devoir |
| M8-8 | (a), en l'écrivant dans KM : « sait que la chose existe, non qu'elle est un mal » | c'est D30 ; KM_e porte l'autre sens à découvert | allège KM, donc `¬G` | la route paraît plus forte qu'elle n'est si on ne lit pas la réserve | (b) glissée dans D30 : le mot changerait depuis M4 |

**Ce qui me ferait passer de M8-1 (a) à (c′).** Un énoncé atomique, « `a` souffre », avec `a` nommé, qui dise ce qu'est un enregistrement contraire et ce qu'il retire. Si l'utilisateur dit que sa douleur est pour lui un cas observé, je demanderai la même chose de « `a` connaît », et j'accepterai les deux ou aucune. Exs serait alors établie, sous réserve. Je ne pourrais plus la suspendre ; les ponts, si.

## 6. Ce que je concède d'entrée

1. T98 (b) est valide, et l'objection ne se réfute pas en disant « nous ne savons pas ». On lui retire un appui, non une conclusion.
2. Suspendre n'est pas gratuit, ni neutre pour qui le vit. Mon attitude devant un malheur est la moins secourable des quatre : elle ne donne ni recours, ni repos.
3. M8-1 (a) et M8-6 (a) m'arrangent. Avec elles, presque tout M8 finit chez moi. Ce n'est pas un argument pour moi : c'est l'effet de deux conventions que je soutiens.
4. Je ne tiens pas Lj_t. Le théiste qui s'en sert ne peut pas m'appeler comme témoin, et je ne peux pas la lui reprocher comme fausse.
5. L'erreur qui nuit, que M6 laissait à M8 : je n'ai rien de plus à en dire. Lue avec E, elle tombe sous Sc-1 : `Erre` désigne celui qui se trompe, non le tort qui suit.
6. Le malheur sans fruit, que ma fiche gardait ouvert : je suspends Grt et Bpg, à la même mesure, pour la raison Lj_n.
7. Comptées par effet, Sc-7, Sc-10, Sc-13 et Sc-14 servent surtout `G` ; Sc-1, Sc-3 et Sc-15, `¬G` ; les autres se partagent. Je ne les ai pas choisies pour qu'elles s'équilibrent, et leur nombre ne mesure rien.

## 7. Non contrôlé

- Les scripts ont évalué : une partie de 𝔑★ (G, Exm, KM, PM, Eff, Grt, Ign ; fausses, VM, PMM, Rpa, Om_U, Imm_K, Imm_C, Cnst, Pier, Prn) ; les modèles de Sc-1, Sc-2, Sc-7, Sc-8, Sc-11, Sc-13 et Sc-14 ; les modèles communs et témoins de Sc-4, moins la ligne L7 ; ceux de Exj et Njo ; ceux des ponts sur l'état ; quatre dérivations par tirage (Sc-12 ; Exs, Sm, Fnd, O_F ; la négation de Mm en Sc-7 ; le bien causé en Sc-11).
- Aucune route de M8 (T98 à T107) n'a été rejouée par mes scripts ; je les ai relues à la main. La route par les ponts sur l'état n'a pas été tirée au hasard, seulement prouvée à la main.
- Je n'ai pas relu en entier M4 à M7, seulement ce que je cite.
- Positions non prises : les textes corrigés de M5, toujours dus ; H1_F et H1′ ; M7-13 ; la pesée des coûts (M9). Le temps d'un être nécessaire (point 12 de ma fiche) : non traité par le brouillon, donc non pris.

## Une question à chacun

- **Théiste** : quel pont refuses-tu, KM, PM, VM ou Eff ? Et si tu réponds que nous ne pouvons pas juger, que gardes-tu de « tout ce qu'il vise est bon » ?
- **Nécessitariste** : si ton fondement est une chose que je connais sous un autre nom, suis-je dans l'ignorance ?
- **Naturaliste** : une chose est-elle mauvaise ? Si oui, que refuses-tu, Fnd ou O_F ?
- **Moraliste** : quand quelqu'un souffre, qu'est-ce qui est mauvais : lui, son état, ou ce qui le cause ?

Signé : le sceptique, 2026-12-24.
