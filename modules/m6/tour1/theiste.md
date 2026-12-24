---
title: "Question de Dieu : M6, premier tour, le théiste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, raison, fiabilite, logique, objections, theiste]
status: draft
updated: 2026-12-24
---

# M6, premier tour à l'aveugle : le théiste

Texte visé : brouillon du commit 64eed0c. `r` est la situation réelle ; `{A} / {B}`, modèles 1 et 2, 𝔑, « le lot » et « L7 » sont ceux de [résultats](../resultats.md) ; les numéros de ligne sont ceux des fichiers à ce commit. Je dis à chaque objection qui sa correction sert.

Contrôle. Un script écrit par moi, non versé, a parcouru neuf routes nouvelles (Pd_F, K_F, Gar_F, Gar_N, Sds_F, Ver_F, Fsc, Dv_n avec Sh_0, et la route de Th-3 (d)) sur les modèles à une ou deux situations et deux choses, `r` non vide, une cause hors domaine étant admise : aucun contre-modèle. Leurs modèles communs et leurs témoins y sont conformes. C'est un contrôle borné, fait par l'auteur des routes. Tout le reste, dont le procédé général de Th-1, est à la main et à refaire par le vérificateur. Tout modèle où un être nécessaire porte un mot de M6 est donné SOUS la clause M6-2 (a).

Énoncés sans nom dans le brouillon, que je propose d'inscrire avec leur refus. Dans `r`, sauf mention :

- **Pd_F** : s'il n'existe aucun être nécessaire, une chose qui existe porte la validité de la logique.
- **K_F** : s'il n'existe aucun être nécessaire, une chose de sorte `K` existe dans une situation possible.
- **Gar_F** : s'il n'existe aucun être nécessaire, toute chose fiable a un garant qui existe.
- **Sds_F** : s'il n'existe aucun être nécessaire, toute chose fiable a un dessein, visé par une chose qui existe.
- **Ver_F** : s'il n'existe aucun être nécessaire, tout ce qui raisonne est fiable.
- **Fsc** : ce qui existe sans cause est fiable.
- **Dv_n** : s'il existe un être nécessaire, toute chose fiable est visée par l'un d'eux, qui la produit.
- **Sh_0** : aucun être nécessaire ne vise une chose fiable en la produisant.
- **Gar_N** : toute chose fiable a, entre autres garants possibles, un garant nécessaire.

## 1. Objections

### Th-1. « 10 contre 1 » se défait par un procédé d'écriture, et le brouillon n'en inscrit qu'une moitié

- **Cible** : [index](../index.md), tableau des camps, l. 46 à 51 ; [hypothèses](../hypotheses.md), tables B et C et la phrase qui suit ; [bilan](../bilan.md), « Routes par camp » ; [résultats](../resultats.md), T80, conséquence, « Toutes ont une prémisse que `¬G` rend vraie ».
- **Type** : asymétrie de traitement.
- **Énoncé** : le brouillon écrit les ponts de `¬G` avec la condition « s'il existe un être nécessaire », et ceux de `G` sans condition. Il reconnaît que cela « tient à l'écriture » et cite la forme faible de Gar, mais il ne l'inscrit pas, et garde un tableau qui se lit comme un résultat.
- **Preuve**. RC. *Procédé.* Soit une route de `Γ` et `P` vers `X`. Remplacer `P` par « si non-`X`, alors `P` ». La route tient : si non-`X`, on a `P`, donc `X` par la route, contradiction. La prémisse nouvelle est vraie dès que `X` l'est. Le modèle commun et les témoins restent les mêmes : `X` est vraie dans le premier et fausse dans les seconds. Donc **chacune des dix routes vers `G` a une forme dont `G` rend une prémisse vraie**. Exemples, avec leurs modèles :

  | Route vers `G` | Modèle commun | Prémisse retirée : témoin |
  |---|---|---|
  | Pd_F, Po_n | modèle 1 | Pd_F : modèle 2 ; Po_n : modèle 2, `Porte(a)` |
  | K_F, K_i, K_c | modèle 1 | K_F : modèle 2 ; K_i : modèle 2, `K(a)` ; K_c : `{a, b} / {a}`, `b → a` dans `r`, `K(a)` partout |
  | Exf, Gar_F, Gar_n | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Gar_F : modèle 2, `Fiable(a)` ; Gar_n : modèle 2, `Fiable(a)`, `Garantit(a, a)` |
  | Exf, Sds_F, Dn | modèle 1, `Fiable(a)` | Exf : modèle 2 ; Sds_F : modèle 2, `Fiable(a)` ; Dn : `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)` |
  | Exe, Ver_F | modèle 1, `Erre(a)` | Exe : modèle 2 ; Ver_F : modèle 2, `Erre(a)` |

  La colonne « une prémisse d'existence » ne résiste pas mieux : Pd_F avec Po_n, et K_F avec K_i et K_c, n'affirment l'existence de rien. La dernière ligne est la sœur de T80 (d′) par échange de `G` et `¬G` (Vrc et Ord ensemble disent : « s'il existe un être nécessaire, tout ce qui raisonne est fiable ») : Exe sert donc **les deux** camps, à part, et non `¬G` seul.
- **Dans l'autre sens**, à la même mesure : Fsc et Fidep donnent `¬G`, puis `□¬G`. Un être nécessaire est sans cause (D2), donc fiable (Fsc), donc causé (Fidep). Modèle commun : `{a, b} / ∅`, `a → b` et `b → a` dans `r`. Témoins : Fsc, modèle 1 ; Fidep, modèle 1, `Fiable(a)`. `¬G` ne rend vraie aucune des deux : modèle 2 ; modèle 2, `Fiable(a)`. « Toutes » tient donc aussi à l'écriture.
- **Encore une mesure à égaliser** : T79 (d) conclut GP_K, et GP_K rend Min_P vraie. Compté comme le sont les autres, sur la conclusion propre de la route, le « 1 » du brouillon est déjà 2.
- **Coût, contre moi** : les formes en « _F » ne sont vraies chez moi que par `G`. Aucune ne m'apporte un appui. Personne, à ma connaissance, ne tient Ver_F, et je ne la tiens pas. Je ne tire du procédé aucun poids pour mon camp ; je demande qu'on n'en tire aucun contre lui.
- **Proposition** :
  - Hypothèses, après la table C, remplacer « La liste est plus longue […] ailleurs que dans sa conclusion » par : « Toute route de `Γ` et `P` vers `X` reste valide quand on y remplace `P` par "si non-`X`, `P`", que `X` rend vraie. Le compte des prémisses entraînées par la conclusion ne mesure donc que l'écriture, des deux côtés. Formes inscrites vers `G` : Pd_F, K_F, Gar_F, Sds_F, Ver_F. Forme sans condition vers `¬G` : Fsc. Qui conclut par une prémisse que sa conclusion rend vraie lui doit un appui pris ailleurs. »
  - Index et bilan : retirer les colonnes « Une prémisse que la conclusion rend vraie » et « Une prémisse d'existence », ou les remplacer par cette phrase.
  - T80, conséquence : « Toutes, **telles qu'écrites ici**, ont une prémisse que `¬G` rend vraie ; Fsc et Fidep n'en ont pas. »
  - Table B : « Exe | **les deux** | `G` : Ver_F. `¬G` : Vrc et H3_K ; Vrc et Ord ; Ord et non-H3_K ».

  Sert `G`, en retirant un déséquilibre apparent. Fsc sert `¬G`.

### Th-2. Un esprit qui jugerait juste d'une infinité d'énoncés « erre » par le mot

- **Cible** : [définitions](../definitions.md), D48, Fi_J et `Erre`.
- **Type** : définition qui tranche par son sens.
- **Énoncé** : Fi_J demande des jugements « en nombre fini » ; `Erre` dit « raisonne et n'est pas Fi_J ». Qui juge une infinité d'énoncés, tous justes, n'est pas Fi_J : il erre.
- **Preuve** : modèle 1, `a` jugeant tous les énoncés vrais du langage objet. `Erre(a)` est vraie, sans un seul jugement faux. Exe y est vraie par lui ; NF y est fausse par lui ; Vrc y est fausse s'il est Pers_K. Un être nécessaire qui saurait tout serait donc, par définition, le contre-exemple à la véracité, et l'« argument de l'erreur » (T80 (d)) partirait de lui. Le brouillon exclut ailleurs ce genre d'effet (D46, « Sens écartés »).
- **Proposition**, D48 : « **Fi_J** : `x` existe dans `s` et y juge au moins un énoncé ; si ses jugements y sont en nombre fini, plus de la moitié sont justes ; sinon, tous le sont sauf un nombre fini. » `Erre` ne change pas. Les preuves n'emploient que `Fiable ⊆ Raisonne` et la définition de `Erre` : aucune ne bouge, et L19 (b), qui fait juger un seul énoncé, non plus. Qui jugerait juste une infinité de fois, et faux une infinité de fois, erre alors : c'est un choix, à déclarer.
- **Reste, à signaler** : le compte dépend de la redite. Qui juge `φ`, puis « `φ` et `φ` », fait deux jugements justes d'une seule vérité : on devient fiable en se répétant. Je n'ai pas de correction ; l'écrire à M6-6 suffit, puisque aucune preuve n'emploie le seuil.

  Sert `G`, et d'abord qui tient un être nécessaire omniscient. La remarque sur la redite ne sert personne.

### Th-3. T79 et T80 ne sont pas des miroirs exacts

- **Cible** : T80, conséquence, « (a), (b), (c) et (e) sont les miroirs des mêmes lettres en T79 » ; T74, conséquence ; bilan, tableau des paires.
- **Type** : miroir traité à une autre mesure.
- **Énoncé et preuve**, paire par paire :
  - **(a)** Gar parle de tous les cas, Gar_d du seul cas où il existe un être nécessaire. La sœur de T80 (a) est la forme avec Gar_F (Th-1).
  - **(b)** T79 (b) part d'Exf, T80 (b) d'Exfc. Et Sh nie *tout* dessein, là où Dn ne parle que de *qui* vise. Le miroir exact est : **Exf, Dv_n, Sh_0 donnent `¬G`**. S'il existait un être nécessaire, l'un d'eux viserait la chose fiable, ce que Sh_0 exclut. Modèle commun : modèle 2, `Fiable(a)`. Témoins : Exf, modèle 1 ; Dv_n, 𝔑, `Fiable(c)` ; Sh_0, 𝔑, `Fiable(c)`, `Vise(g, c, c)`. Cette route coûte moins au naturaliste : Sh_0 ne lui fait pas nier qu'un homme fasse à dessein un être fiable. Dans T80 (b) même, Sh est plus forte qu'il ne faut : « aucune chose contingente et fiable n'a de dessein » suffit.
  - **(c)** Miroir exact. Je n'ai rien à y reprendre.
  - **(d)** T79 (d) conclut un être nécessaire personnel. Sa sœur conclut qu'il n'y en a pas, sans H3_K : **Exe et Vrc donnent « aucun être nécessaire n'est Pers_K »**. Modèle commun : modèle 2, `Erre(a)`. Témoins : Exe, modèle 1, `Connaît(a, a)` ; Vrc, modèle 1, `Connaît(a, a)`, `Erre(a)`. Le brouillon le dit en passant (« Sans H3_K ni Ord ») et ne l'inscrit pas à la table D. C'est la forme qui m'atteint le plus directement.
  - **(e)** T79 (e) part d'une existence et du lot ; T80 (e), de deux énoncés généraux, sans le lot. Ce ne sont pas des miroirs ; elles portent sur la même question.
  - **T74 (c) et (d)** : « de H1_r, l'un tire `G` […] ; l'autre tire `¬G` » est inexact. H1_r n'est pas une prémisse de (d) : modèle 2, `Porte` vide, vérifie Pd et Po_c, et H1_r y est fausse. La sœur de (d) est Pd_F avec Po_n.
- **Proposition** : T80, conséquence : « (c) est le miroir exact de T79 (c). (a) est celui de T79 (a) avec Gar_F. Celui de T79 (b) est (b′) : Exf, Dv_n, Sh_0. (d) sans H3_K, vers "aucun être nécessaire n'est Pers_K", est celui de T79 (d). (e) et T79 (e) ne sont pas en miroir. » T74 : « (c) avec Pd_F et (d) sont en miroir ». Table D, ajouter : « aucun être nécessaire n'est Pers_K | Exe, Vrc | T80 (d) ».

  Sert `¬G` pour (b′), par une route moins chère, et sert contre H3_K pour (d) ; sert `G` pour (a) et T74. J'inscris les quatre.

### Th-4. Contre mon camp : le motif de Gar_n et de Po_n donne un inévitable, non un être nécessaire

- **Cible** : hypothèses, Po_n, « ce qui vaut partout ne peut tenir à ce qui peut manquer », et Gar_n, « ce qui peut manquer ou varier ne garantit rien » ; bilan, question 7, « Un "non" donne Gar_n ».
- **Type** : prémisse cachée.
- **Énoncé** : ce qui ne peut pas manquer est *inévitable* (D20). Il peut encore dépendre d'autre chose ; alors il n'est pas nécessaire (D2). Le motif s'arrête un pas trop tôt.
- **Preuve** : `{a, b} / {a}`, `b → a` dans `r`, `Fiable(a)`, `Garantit(a, a)`. Le seul garant existe partout, la réponse à la question 7 est respectée, Gar_n est fausse, et `G` est fausse. Avec `Porte(a)` partout à la place, même effet sur Po_n.
- **Proposition** :
  - Gar_n et Po_n, à la fin du motif : « **Ce motif ne donne qu'un garant (un porteur) inévitable ; pour aller à "nécessaire", il faut encore Pn_i, Pc partout et (b_L4), par L4.** »
  - Question 7 : « Un "non" donne un garant **inévitable** ; il mène à `G` avec les réponses "oui" à la question 6 et "une chose raisonne bien", **et avec Pn_i, Pc partout et (b_L4)**. »
  - Même correction, du côté de `¬G`, à Po_c : « contingent » en dit plus qu'il ne faut. « Rien de nécessaire ne porte la validité » suffit à T74 (d), et laisse un inévitable causé la porter.

  La première moitié sert `¬G` : elle alourdit T79 (a) et T74 (c). La seconde aussi : elle allège T74 (d).

### Th-5. « En tout ou en partie » fait dire à Gar_n plus que son motif, et à Gar_0 de même

- **Cible** : D49, « tient, en tout ou en partie » ; Gar_n ; Gar_0.
- **Type** : coût non écrit ; prémisse plus forte que nécessaire.
- **Énoncé** : si « garantir » couvre une contribution partielle, « seul un être nécessaire garantit » nie qu'un maître, un corps en bon état ou une longue histoire y soient pour quoi que ce soit. Personne ne défend cela en disant « ce qui peut manquer ne garantit rien ». En sens inverse, Gar_0 nie qu'un être nécessaire y soit, même de loin, pour une part.
- **Preuve** : Gar_N suffit. **Exf et Gar_N donnent `G`** : la chose fiable a un garant nécessaire, donc il en existe un. Modèle commun : 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)`, où Gar_n est fausse. Témoins : Exf, modèle 2 ; Gar_N, modèle 2, `Fiable(a)`. Gar et Gar_n entraînent Gar_N ; ce modèle montre que la réciproque est fausse.
- **Coût, contre moi** : Gar_N affirme presque la conclusion. Sous Exf, elle entraîne `G` à elle seule, et sous `G` elle équivaut à Gar_d. Elle demande un appui que je n'ai pas.
- **Proposition** : Gar_n, « Accepter coûte aussi », ajouter : « **"en partie" compris, on nie toute contribution d'une chose non nécessaire : un maître, un instrument, une histoire** ». Gar_0, de même : « **on nie toute contribution, même lointaine et partielle, d'un être nécessaire** ». Inscrire Gar_N, avec : « Si tu la nies, une chose est fiable sans rien devoir à un être nécessaire. Aucune contradiction : modèle 2, `Fiable(a)`. Coût épistémique. »

  Sert `G`, par une prémisse plus faible ; la seconde phrase alourdit Gar_0. La première alourdit Gar_n.

### Th-6. La lecture de H1 que je tiens manque, et la moitié de H1 n'est pas écrite

- **Cible** : D45, tableau des lectures ; Pd ; Mth ; index, « a six lectures » ; bilan, question 1.
- **Type** : lectures incomplètes.
- **Énoncé et preuve** :
  1. « S'il existe un être nécessaire, c'est à lui que tient la validité de la logique » est une lecture de H1, et c'est la mienne : elle dit ce que Dieu serait pour la logique, sans affirmer qu'il existe. Elle est écrite, sous le nom de Pd, mais seulement comme « miroir », c'est-à-dire comme pièce d'une route vers `¬G`. Elle n'est aucune des six : modèle 2, `Porte` vide, la rend vraie et rend H1_r fausse. Avec `G`, elle donne H1_r ; prise partout, H1_p.
  2. H1 dit « de la logique **et des mathématiques** ». `Porte` ne parle que de la logique, et Mth ne dit que « vrai partout », non « tient à ». Aucune des lectures ne porte sur la seconde moitié.
  3. La question 1 donne pour exemple « deux et deux font quatre », puis conclut qu'un néant total devient impossible. Cette conclusion passe par N, qui ne parle que des vérités logiques. Si l'exemple est pris comme une vérité mathématique qui n'en est pas une, un « oui » nie Mth, et laisse le néant possible.
- **Proposition** :
  - D45, une ligne : « **H1_c** (= Pd) | s'il existe un être nécessaire, un être nécessaire porte la validité | hypothèse ; n'affirme aucune existence ». Index : « a **sept** lectures ». T73, ajouter : « `G` et H1_c dans `r` entraînent H1_r ».
  - D45, dernier alinéa : « **`Porte` ne parle que de la logique. Que la validité des mathématiques tienne à un être n'est pas écrit ici ; il y faudrait un second terme et les mêmes lectures.** »
  - Question 1 : remplacer l'exemple par une vérité logique (« ce qui est, est »), ou ajouter : « si tu ne parles que des mathématiques, c'est Mth que tu nies ».

  Aucun camp : H1_c est déjà inscrite et sert `¬G` avec Po_c. La première correction rend seulement la thèse à qui la tient.

### Th-7. Fi_E est vide, ou ne l'est pas, selon ce que « supposer » veut dire

- **Cible** : D48, Fi_E, « sans que rien de ce qui l'établit ne le suppose (D50) » ; T76 ; index, « "Fiable" a cinq lectures séparées ».
- **Type** : équivoque.
- **Énoncé** : D50 distingue deux cercles, et Fi_E ne dit pas lequel elle exclut. Si elle exclut aussi le cercle de règle, T82 (c) dit que toute démonstration d'une fiabilité en contient un : personne n'est jamais Fi_E par un raisonnement, et « notre raison n'est pas établie fiable » devient vrai par le mot. Si elle n'exclut que le cercle de prémisse, c'est une vraie question.
- **Preuve** : T82 (c), lue avec la première lecture. De plus, T76 (b) sépare Fi_J, Fi_P et Fi_D, et (c) Fi_R ; aucun modèle ne porte sur Fi_E. « Cinq lectures séparées » n'est démontré que pour quatre.
- **Proposition** : Fi_E : « "`x` est fiable" est établi, **sans cercle de prémisse (D50)** ; le cercle de règle demeure (T82 (c)) ». Index : « a cinq lectures ; **quatre sont séparées par des modèles, la cinquième parle de nos preuves** ».

  Aucun camp.

### Th-8. Les cinq lectures ne couvrent ni la fiabilité dont l'examen se sert, ni les sujets dont il traite

- **Cible** : D47, D48 ; T83 (c) ; M6-8 ; bilan, question 11.
- **Type** : équivoque ; lectures incomplètes.
- **Énoncé et preuve** :
  1. T83 (c) dit : « que ses pas aient été bien suivis : c'est une fiabilité ». Laquelle ? Ni Fi_R, qui ne parle que des règles, ni Fi_J, qui ne parle que de juger : D47 écrit « tirer une conclusion d'une autre n'est pas décrit ». C'est un sixième sens. Admettre Exf (M6-8 (b)) « comme présupposé commun » n'admettrait donc pas ce que l'examen présuppose.
  2. Fi_J ne dit pas *sur quoi*. Qui ne juge que `∃y (y = y)` est fiable (L19 (b)). Exf peut être vraie sans que personne juge bien de `G`. Une raison qui réussit sur les choses proches et échoue sur l'être nécessaire est Fi_J.
  3. `φ` est un énoncé du langage objet, et F1 en exclut les numéraux. Aucun jugement d'arithmétique ne compte dans Fi_J, dans un module qui demande si les mathématiques tiennent à un être.
- **Proposition** :
  - D48, ajouter deux lignes. « **Fi_S**, par sujet : pour un ensemble `Σ` d'énoncés fixé d'avance, `x` est Fi_J quand on ne compte que ses jugements sur `Σ`. » « **Fi_I**, d'inférence : quand `x` tire une conclusion par une règle, il applique cette règle. Signalée, non formalisée : D47 ne décrit pas l'acte de tirer. »
  - T83 (c) : « c'est une fiabilité, **au sens Fi_I**, qu'Exf ne donne pas ».
  - M6-8 et question 11 : « admettre Exf n'admet pas que nous suivions bien les preuves de cet examen, ni que nous jugions bien de `G` ».

  Aucun camp : le point 2 retire à mes routes ce qu'il retire à celles d'en face.

### Th-9. T83 : la thèse est juste, sa preuve est trop courte, et (e) en dit trop

- **Cible** : T83 (a), (e) ; T82 (d).
- **Type** : statut trop fort.
- **Énoncé et preuve** :
  1. (a) est prouvé par « ces mots n'y figurent pas ». Cela montre qu'aucune prémisse ne *contient* Exf, non qu'aucune ne *repose* sur l'acte de raisonner. Or E1, seule prémisse établie de L7, l'est par le constat, « fait par celui qui raisonne, que son propre acte a lieu » (cadre, « Observation »). Ce constat demande qu'un acte ait lieu, non que ses jugements soient justes le plus souvent : E1 est proche d'Exr, non d'Exf. La thèse tient ; il faut l'écrire, car c'est l'endroit où un lecteur la croira fausse. J'y ai intérêt : L7 est ma seule route.
  2. (e), « Exf ne sert pas un camp plutôt que l'autre » : ce que la preuve montre est qu'Exf entre dans une route vers chacun, et qu'elle est compatible avec chacun. « Plutôt que » compare, et rien n'a été comparé.
  3. L'examen suppose aussi la même chose de *tous* ses lecteurs, donc ne distingue personne : je l'accorde, et je ne ferai pas de « tu raisonnes, donc… » un argument.
- **Proposition** :
  - (a), ajouter : « **E1 est établie par le constat d'un acte de qui examine (Ac, AO). C'est un acte fait, non un jugement juste : E1 ne suppose pas Exf. Elle est voisine d'Exr, sans l'avoir pour prémisse.** »
  - (e) : « **Exf entre dans une route vers chaque camp, et elle est compatible avec chacun.** »

  Aucun camp.

### Th-10. T78 se contredit sur les charges

- **Cible** : T78, conséquence ; index, « chacune doit une prémisse de pont » ; bilan, « Chaque option doit une prémisse de pont ».
- **Type** : énoncé faux ; charge de la preuve.
- **Énoncé** : « Chaque option doit une prémisse de pont », puis « La quatrième option, aucune garantie, n'en doit pas ». Les deux ne vont pas ensemble. Le reste de la phrase l'accorde à peu de frais : cette option n'explique rien, donc ne doit rien.
- **Preuve** : le texte. Et la quatrième option n'est pas celle d'un camp : 𝔑, `Fiable(c)`, `Garantit` vide. Un théiste peut la tenir.
- **Proposition** : « **Les trois premières options doivent chacune une prémisse de pont, si elles prétendent donner une raison fiable. La quatrième n'en doit pas, parce qu'elle ne prétend rien donner ; elle est ouverte à qui tient `G` comme à qui tient `¬G`. Elle doit seulement dire qu'une fiabilité peut être sans explication.** » Garder « Que ces charges soient égales n'est pas démontré » : je n'ai pas de quoi le démontrer. (a) et (b) doivent `G` en plus de leur pont, ce que (c) ne doit pas : la charge de mon option est ici plus longue, et je l'écris contre moi.

  Aucun camp ; retire au quatrième cas l'apparence d'être celui du naturaliste.

### Th-11. T81 (d) mêle deux arguments, dont un seul demande une mesure

- **Cible** : T81 (d) et sa conséquence.
- **Type** : route omise, des deux côtés.
- **Énoncé** : (i) *La comparaison* : « nous serions fiables plus probablement si `G` que si `¬G` ». Il y faut deux mesures. (ii) *La sape* : « qui tient `¬G` et une origine sans dessein, et qui n'a aucune raison de croire qu'une telle origine donne une raison juste, perd l'appui de sa confiance en sa raison, donc en `¬G` ». Il n'y faut pas de mesure de la situation `G` ; il y faut une règle : *un appui se retire quand sa source n'est plus appuyée*. La réponse du brouillon, « le cadre n'a pas de mesure », vaut contre (i), non contre (ii).
- **Miroir, à la même mesure** : « qui tient `G`, et n'a aucune raison de croire que l'être nécessaire veut que nous jugions juste, perd l'appui de sa confiance en sa raison, donc en `G` ». C'est exactement mon cas : je suspends en quoi Dieu garantit notre raison (partie 3). Et si la règle s'étend à toute source non appuyée, elle devient Rj, et arrête tout le monde.
- **Proposition** : T81 (d), en deux : « **(d1)** la comparaison : non démontrée, faute de mesure, ni son miroir. **(d2)** la sape : elle demande une règle de retrait d'appui, non inscrite ; elle ne conclurait ni `G` ni `¬G`, seulement qu'une position manque d'appui ; son miroir vise qui tient `G` sans dire ce que l'être nécessaire veut. Étendue à toute source, cette règle est Rj. »

  Aucun camp. Je concède que ni l'une ni l'autre ne donne `G`, et je n'en défends aucune.

### Th-12. « `G`, mais sans personne » en dit trop

- **Cible** : index, « `G`, mais sans personne, si aucun abstrait n'est personnel (T75) » ; T75, conséquence.
- **Type** : statut trop fort.
- **Énoncé** : T75 (c) donne *un* être nécessaire non personnel. Il ne dit pas qu'il n'y en a pas un autre, qui le soit.
- **Preuve** : `{a, b}`, une seule situation, sans cause, `K(a)`, `Connaît(b, b)`. K_e, K_i, K_c et K_p y sont vraies, et `b` est un être nécessaire personnel. Seule H3_K tombe, parce qu'elle parle de *tout* être nécessaire (D33).
- **Coût, contre moi** : avec Uniq, que je tiens, l'être trouvé serait le seul, et il ne serait pas une personne. Ces prémisses renverseraient donc ma position tout en donnant `G`. Je nie K_e pour les nombres et pour les lois, par Nb et T21, et non à cause de cette conséquence ; pour l'abstrait, je ne la réfute pas (partie 3).
- **Proposition**, index : « `G`, **par un être nécessaire qui n'est pas personnel**, si aucun abstrait ne l'est ; **qu'un autre le soit n'est pas exclu, sauf par Uniq** (T75) ».

  Sert `G` avec H3, contre la seule lecture « donc Dieu n'est pas une personne ».

### Th-13. Des coûts de même forme ne sont pas dits à la même mesure

- **Cible** : hypothèses, Dn, Sh, Exf, Exr, Min, Vrc.
- **Type** : coût mal typé ; asymétrie.
- **Énoncé et preuve** :
  1. **Dn et Sh.** Dn paie « ce cas ordinaire est exclu » : un être non nécessaire règle un instrument fiable. Sh l'exclut aussi, puisqu'elle nie tout dessein, et ne le paie pas : le modèle `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)` les falsifie toutes deux.
  2. **« Le plus lourd du module »** (Exf), « **léger** » (Dn) : ce sont des pesées. L'index les renvoie à M9.
  3. **Exr.** « Contradiction logique, performative » : l'affirmation « personne ne juge » contient `Juge`, que D47 exclut des énoncés jugés. La contradiction n'existe qu'au sens élargi de T83 (d), et Exr ne le dit pas.
  4. **Min** n'a pas de motif allégué, Min′ en a un (« il pourrait nous tromper »).
  5. **Vrc**, coût « existentiel et épistémique ». Le coût existentiel ne prouve rien (protocole) ; l'écrire.
  6. **Question 9** : « se tromper presque toujours » n'est pas `Erre`, qui commence à une fois sur deux. Un « non » à la question ne donne ni Vrc ni Ord.
- **Proposition** :
  - Sh, « Accepter coûte aussi », ajouter : « **le cas ordinaire de l'instrument réglé est exclu, comme par Dn ; Sh_0 ne l'exclut pas** ».
  - Exf : « Coût épistémique. » Dn : « Coût métaphysique : c'est le cas ordinaire. »
  - Exr : « contradiction logique, performative, **au sens élargi de T83 (d)** ».
  - Min : « Motif allégué : sans lui, rien ne relierait nos jugements à ce qui est. **Accepter coûte aussi** : le motif montre qu'on ne saurait pas pourquoi, non qu'on se trompe. »
  - Vrc : « Coût épistémique ; existentiel de plus, sans valeur de preuve. »
  - Question 9 : « une raison peut-elle se tromper **au moins une fois sur deux** ? »

  Le point 1 sert `G`. Les points 4 et 6 n'aident aucun camp ; le motif de Min reçoit la même réponse que celui de Min′.

### Th-14. Contre mon camp : la glose de T79 (b) promet plus que Sds

- **Cible** : T79 (b), « C'est l'argument "une origine sans dessein mine la raison ; or nous raisonnons bien" » ; Sds, « Si tu la nies, une chose est fiable sans avoir été faite pour quoi que ce soit ».
- **Type** : équivoque.
- **Énoncé** : l'argument courant veut que la raison ait été faite *pour juger juste*. Un dessein, au sens de D31, vise l'existence d'une chose, n'importe laquelle. Une raison produite en vue d'un caillou satisfait Sds.
- **Preuve** : `{g, c, d} / {g}`, `g → c`, `g → d`, `Fiable(c)`, `Vise(g, c, d)`. Sds et Dn y sont vraies, et rien n'y vise la justesse. Le bilan le note en point ouvert ; T79 (b) ne le dit pas.
- **Proposition**, T79 (b) : « C'est **la forme** de l'argument […] ; **le dessein de D31 n'a pas pour fin que la chose juge juste, et l'argument courant le demande.** »

  Sert `¬G`.

## 2. Les décisions

| N° | Option prise | Raison ; ce qu'elle me coûte |
|---|---|---|
| M6-1 | (a) | (b) et (c) me serviraient, avec (c′_tot) et L4, et ôteraient T10 à l'adversaire : je les refuse comme choix de mots. (b) contredit ma ligne Nb. Coût épistémique : je n'ai rien à tirer de « la logique vaut partout » |
| M6-2 | (a), lecture de travail | (c) toucherait T12 (e), donc L7, ma seule route : j'ai intérêt à (a), et je le déclare. Coût épistémique : « je raisonne » n'établit pas même Exr |
| M6-3 | (a), avec H1_c et la réserve sur les mathématiques (Th-6) | (b) et (c) me serviraient. Coût épistémique : H1 n'est pour moi qu'une thèse, sans appui |
| M6-4 | (a) | (b) ferait de « il existe un abstrait » la thèse `G`, et me donnerait un Dieu que je ne reconnais pas. (d) ôterait une prémisse à T75 (a). Aucun coût trouvé |
| M6-5 | (a), avec Fi_E corrigée, Fi_S et Fi_I (Th-7, Th-8) | (c) me servirait par le mot : Sds deviendrait vraie, Sh deviendrait « rien n'est fiable ». Je la refuse. Coût épistémique : T79 (b) garde ses trois prémisses |
| M6-6 | (a), corrigée pour l'infini (Th-2) | la correction me sert et je le dis ; l'autre issue ferait errer un esprit sans erreur. Coût épistémique : « sauf un nombre fini » est un choix, comme « plus de la moitié » |
| M6-7 | (a), avec les coûts de « en partie » (Th-5) | (b) confondrait ma ligne H2_s, qui parle de cause, avec une garantie que je n'ai pas. Coût épistémique : « garantir » dit peu |
| M6-8 | (a) | j'assume Exf, mais seul l'utilisateur admet, et Exf n'est pas ce que l'examen présuppose (Th-8). Coût épistémique : une hypothèse de plus à mon compte |
| M6-9 | (a) | (b) arrêterait aussi L7. Je nie Rj ; je ne demande pas qu'on l'écarte par décision |
| M6-10 | (a) | ma lecture est KC, qui entraîne K ; ce qui est dit de K m'atteint. Aucun coût trouvé |
| M6-11 | (a) | étendre N changerait le socle pour une thèse que je ne sais pas appuyer. Coût épistémique : ma ligne « les vérités mathématiques valent » reste sans énoncé dans le cadre |

Aucune option ne s'écarte de (a). Quatre sont prises avec une correction : M6-3, M6-5, M6-6, M6-7.

## 3. Ce que j'assume

**Ma route.** L7, avec E1. Aucune route de M6 n'est revendiquée. Exf n'y entre pas : je ne garantis pas la raison par un être que j'aurais tiré de sa fiabilité (T82 (b)). Le cercle de règle demeure, pour moi comme pour tous.

**Ma lecture de H1.** H1_c, c'est-à-dire Pd, dans toute situation : s'il existe un être nécessaire, la validité de la logique tient à lui. Avec `G` et Uniq en suivent H1_r, H1_p et H1_u. Cela ne fait pas de T74 (a) un argument pour moi : H1_u me vient *de* `G`. Je n'ai aucun appui pour Pd, et `Porte` dit peu : l'être nécessaire ne pouvant manquer, aucune situation ne montre ce que la logique serait sans lui. H1 cesse donc d'être, chez moi, une raison de croire `G` ; c'est une thèse sur ce que Dieu serait.

| Énoncé | Position | Coût, ou raison |
|---|---|---|
| Exr | assume | je juge en l'écrivant ; la nier serait une contradiction performative, au sens de T83 (d) |
| Exf | assume, comme hypothèse | épistémique : je ne l'établis pas. Elle ne dit rien de notre fiabilité sur `G` (Th-8) |
| Pd (H1_c), partout | assume | épistémique : une thèse de plus sur l'être nécessaire, sans appui |
| H1_r, H1_p, H1_u | suivent de `G`, Pd et Uniq | non employées |
| Vid | vraie chez moi par `G` (`¬`Sv) ; non employée | avec N, elle ne dit que `¬`Sv. Je ne dis pas que la logique cesserait dans le vide ; je dis que le vide total n'est pas possible |
| Min ; Min_P ; les formes en « _F » | vraies chez moi par `G`, et par H3_K pour Min_P ; jamais employées | aucun appui pris ailleurs |
| Po_c | nie | par `G` et Pd. Métaphysique : une chose que rien n'aurait pu empêcher |
| Min′ | nie | par `G` et Exf. Épistémique : je dois dire pourquoi l'être nécessaire ne trompe pas, et je ne le sais pas |
| H1′ | nie | par `G` et T9. Aucun coût trouvé : aucune de mes thèses ne s'appuie sur le sens logique de « nécessaire » |
| En | nie | par ma ligne Nb : un énoncé vrai n'est pas une chose de plus. Métaphysique : une vérité sans rien qui soit vrai |
| K_e, pour les nombres et pour les lois | nie | par Nb, et par ma ligne T21 (« une loi est un énoncé, non une chose »). Épistémique : redire sans ces choses ce que l'on dit d'elles. Je renonce par là à T75 (a) pour ces sortes |
| NecK, pour les nombres et pour les lois | nie | par `G` et la ligne précédente. Métaphysique : du nécessaire qui n'est ni nombre ni loi |
| Rj | nie | épistémique : une confiance de départ que rien n'établit |
| Abs ; K_e pour les autres sortes ; NecK pour l'abstrait | écarte, sans nier | Abs : comme en M0 ; vraie, elle donnerait `G` sans H3. Épistémique : je ne réfute pas un abstrait nécessaire |
| Vrc | écarte, sans nier | par `G` et H3_K, je ne peux tenir Exe et Vrc ensemble. Si Exe est établie, je nie Vrc. Épistémique : l'être nécessaire n'est plus un garant sans exception ; existentiel aussi, ce qui ne prouve rien |
| Dv ; Dn ; Tri | écarte, sans nier | Dv : un être nécessaire peut ne rien viser (T47), et je suspends Prov et H3_F. Dn : le cas ordinaire de l'instrument. Tri : durer n'est pas juger juste. Épistémique : je ne dis pas d'où vient une raison juste |
| Gar ; Gar_n ; Gar_N ; Gar_d ; Gar_0 | suspend | H2_s fait de l'être nécessaire une cause ; D49 interdit d'en tirer une garantie. Épistémique, et lourd pour moi : **je ne peux pas dire que Dieu garantit notre raison**. Par T85 (g), je ne peux tenir Gar_d et Gar_0 ensemble : l'une est fausse chez moi, je ne sais pas laquelle |
| Sds ; Sh ; Sh_0 ; Dv_n | suspend | position sur H3_F non prise |
| Exe ; Exfc ; Exfs ; Exh | suspend | aucune raison propre ; pour Exe, il faudrait montrer une chose qui se trompe au moins une fois sur deux, et je ne l'ai pas |
| Ord | vraie chez moi, à vide, par `G` et H3_K ; jamais employée | sans emploi ; elle n'engage que qui tient l'être nécessaire pour impersonnel |
| NF ; Fidep ; Fsc | suspend | par `G`, NF et Fidep ne tiennent pas ensemble. Si NF est établie, je nie Fidep. H3_K ne donne pas NF : connaître n'est pas juger (D47) |
| Po_n ; Mth ; K_i ; K_c ; K_0 ; K_p ; K_t | position non prise | aucune raison propre |
| Or_Fi ; Or_Er | ni l'une ni l'autre | je n'ai aucune raison de prendre la première sans la seconde. J'ai déjà concédé la même chose d'Or_B et d'Or_M en M5. Épistémique : le passage de ce qui ne raisonne pas à ce qui raisonne reste sans description |

**Routes de mon camp que je ne défends pas.** T74 (a) à (c) ; T75 (a), (a′), qui trouveraient un être que je ne reconnaîtrais pas ; T79 (a) à (e) ; les formes de Th-1 ; T81 (d), dans ses deux versions.

**Ce que je retire à chaque route vers `¬G`.**

| Route | Prémisse que je refuse | À quel titre |
|---|---|---|
| T74 (d) | Po_c | niée |
| T75 (b) | NecK, pour les nombres et les lois | niée ; pour l'abstrait, écartée |
| T75 (b′) | NecK | de même |
| T80 (a) | Gar_d ou Gar_0 | l'une des deux, sans dire laquelle |
| T80 (b) | Dv | écartée |
| Th-3 (b′) | Dv_n ou Sh_0 | l'une des deux, sans dire laquelle |
| T80 (c) | Min′ | niée |
| T80 (d), (d′), et Th-3 (d) | Vrc, si Exe est établie | écartée |
| T80 (d″) | non-H3_K | par `G` et H3_K |
| T80 (e) | NF ou Fidep | l'une des deux, sans dire laquelle |
| Th-1, Fsc et Fidep | Fsc ou Fidep | l'une des deux, sans dire laquelle |

Refuser une prémisse parce que `G` la rend fausse n'est pas la réfuter. C'est le cas de Po_c, Min′ et non-H3_K : ces refus ne valent que pour qui tient déjà L7.

**Ce que je concède à l'adversaire.**

- Aucune prémisse de pont vers `G` n'a d'appui chez moi.
- La réponse « Dieu garantit la raison » ne m'est pas ouverte aujourd'hui, et T80 (d) sans H3_K est l'objection la plus directe à ma lecture de l'être nécessaire.
- Le motif de Gar_n et de Po_n s'arrête à « inévitable » (Th-4), et T79 (b) n'est pas l'argument qu'on croit (Th-14).
- T81 (a) à (c), T82 et T83 valent contre moi autant que contre lui.

**Cohérence.** Modèle, à la main : 𝔑, `Choisit(g, c)` et `Connaît(g, c)` dans `r`, `Porte(g)` partout, `Fiable(c)` dans `r`, toutes les sortes `K` et `Garantit` vides. `G`, H3_KC, Pd partout, Exr et Exf y sont vraies ; En, Po_c, Min′ et NecK y sont fausses, comme je le soutiens. Le modèle montre que ces positions tiennent ensemble, non qu'elles soient vraies. Rj et H1′ n'y sont pas évaluées : l'une parle de démonstrations, l'autre passe par T9.

## 4. Réponses aux questions

Les treize questions du bilan s'adressent à l'utilisateur ; aucune ne s'adresse aux membres, et je n'y réponds pas à sa place. Sur les « Points ouverts » du bilan :

- **Un sens de « porter » et de « garantir » plus riche que « tenir à »** : je n'en ai pas. « Porter » lu par D18 rend H1 fausse (T72 (d)) ; lu par D19, il ne parle que d'existence. C'est la première dette de ma thèse.
- **Une mesure pour l'argument par les probabilités** : je n'en ai pas. Une mesure choisie parce qu'elle donne ma conclusion ne compterait pas.
- **Un appui pour Gar_n, Sds, Dn, Min** : je n'en ai pas, et j'ai dit ce qui manque au motif allégué de Gar_n (Th-4), et à celui que je propose d'écrire pour Min (Th-13).
- **Un dessein dont la fin soit de juger juste** : il demande une visée dont la fin est un état de choses, que D31 ne couvre pas. J'en demande l'inscription comme point ouvert de D31, non comme définition nouvelle dans M6.
- **Déduire** : voir Fi_I (Th-8).
- **Le statut des instants (M3)** : position non prise.

Questions laissées par M5 dans ma fiche : Has relue (M4-14), Red_D, Red_N, un appui pour O_T, une raison de préférer Or_B à Or_M. M6 n'y apporte rien ; position non prise sur chacune.

## 5. Ce que j'attends de chacun

- **Du naturaliste** : tiens-tu Sh, qui nie qu'un homme fasse à dessein un instrument fiable, ou seulement Sh_0 ? Et si tu emploies T80 (a) ou (b), quel appui donnes-tu à Gar_d ou à Dv, qui ne soit pas « il n'existe aucun être nécessaire » ? Je dois le même à Gar_F et à Sds_F, et je ne l'ai pas.
- **Du nécessitariste impersonnel** : qu'est-ce qui, dans un être qui ne connaît rien, relierait un jugement à ce qui est ? Si tu réponds « l'ordre du monde », c'est Ord : tiens-tu alors qu'aucune raison n'erre, ou renonces-tu à Ord ? Et l'être nécessaire que tu admets est-il de sorte abstraite ?
- **Du sceptique** : le procédé de Th-1 est-il exact pour les dix routes, et suffit-il, selon toi, à retirer tout sens au tableau « 10 contre 1 » ? Tiens-tu Rj ? Si oui, comment l'établis-tu ; si non, à quoi t'arrêtes-tu avant elle, et par quelle règle de retrait d'appui (Th-11) ?
- **Du moraliste** : Vrc dit qu'un être nécessaire personnel ne laisserait aucune raison errer. Est-ce une prémisse sur ce qu'il *peut* ou *connaît*, ou une prémisse morale non déclarée sur ce qu'il *devrait* faire ? Dans le second cas, laquelle de M5 la porte ?

Du vérificateur, j'attends d'abord Th-1 (le procédé et le tableau), Th-2 (que les preuves ne changent pas), Th-3 (b′), Th-4 (contre-modèle) et le modèle de cohérence.

Signé : le théiste, 2026-12-24
