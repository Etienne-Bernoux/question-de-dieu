---
title: "Question de Dieu : M5, premier tour, le théiste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, objections, theiste]
status: draft
updated: 2026-12-24
---

# M5, premier tour à l'aveugle : le théiste

Texte visé : brouillon du commit 8494a0a. `r` est la situation réelle ; modèles 1 et 2, 𝔑 et la chaîne sont ceux de [résultats](../resultats.md) ; les numéros de ligne sont ceux des fichiers à ce commit. « L7 », dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i. Je dis à chaque objection qui sa correction sert.

Contrôle : tout est fait à la main, preuves, modèles et témoins ; aucun script n'a tourné. Tout est à refaire par le vérificateur, O1 et O5 d'abord. Tout modèle où un être nécessaire porte un mot de M5 est donné SOUS la clause M4-2 (a) étendue.

Énoncés sans nom dans le brouillon, que je propose d'inscrire avec leur refus :

- **Dép_F** (dans `r`) : s'il n'existe aucun être nécessaire, toute chose de `r` qui a une valeur la tient de l'attitude d'une chose non nécessaire qui y existe ;
- **O_Nd** : si un être nécessaire est bon dans une situation, il l'est dans toutes ; de même pour mauvais.

## 1. Objections

### O1. La sœur de T66 (a) n'est pas T65 (a) : une route vers `G` manque, et sa première prémisse est entraînée par `G`

- **Cible** : [hypothèses](../hypotheses.md), table C, l. 67 (« Entraînée par `G` : aucune trouvée »), l. 69 (« Équivaut à `G` sous `Γ` : aucune trouvée ») et l. 72 ; [résultats](../resultats.md), T65, T66 (conséquence, « (a) est la sœur de T65 (a) »), Récapitulation ; [bilan](../bilan.md), l. 61 et l. 95.
- **Type** : route omise ; asymétrie de traitement.
- **Énoncé** : Dép ne parle que du cas où il y a un être nécessaire : dans ce cas, la valeur vient de lui. Fnd parle de tous les cas. Les deux ne sont pas du même poids. L'énoncé de même forme que Dép ne parle que du cas où il n'y en a pas : dans ce cas, la valeur vient de nous, ou d'une autre chose non nécessaire. C'est Dép_F. **Exv, Dép_F et O_F dans `r` donnent `G`.**
- **Preuve**. RC. Supposer `¬G`. Soit `y` de `r` qui a une valeur (Exv). Dép_F : il la tient de l'attitude d'une chose non nécessaire de `r`. Contre O_F. Donc `G`.
  - *Modèle commun* : modèle 1, `Bon(a)`, sans `Tient` ; Fnd y est fausse.
  - *Témoins, `¬G` vraie* : sans Exv, modèle 2 ; sans Dép_F, modèle 2, `Bon(a)` ; sans O_F, modèle 2, `Bon(a)`, `Tient(a, a)`.
  - *Force* : Fnd dans `r` entraîne Dép_F ; la réciproque est fausse (modèle 1, `Bon(a)`).
  - *Variante de T65 (b)* : Exv, Dép_F, Var_f dans `r` et O_N donnent `G`, par T60 (c) ; témoins de la table de T65 (b), Dép_F à la place de Fnd.
- **Coût, contre moi** : Dép_F est vraie à vide si `G`. Sous Exv et O_F, elle équivaut à `G`, et la nier affirme `¬G`. Qui l'emploie doit donc un appui pris ailleurs que dans `G`, comme on le demande à qui emploie Dép. Je n'en ai pas. La route ne prouve rien de plus que T65 (a) ; elle dit que les deux camps ont le même genre de prémisse. Reste une différence, à écrire : `¬G` entraîne Dép et aussi O_D ; `G` entraîne Dép_F et n'entraîne pas O_F (𝔑, `Bon(c)`, `Tient(c, c)`). Dép_F ne donne pas GB_S : T67 (c) garde Fnd. Je dis aussi en quoi elle est sœur : elle échange `G` et `¬G`. L'échange mot à mot, « s'il existe dans `r` une chose non nécessaire, toute valeur y vient d'une telle chose », donne aussi `G` avec Exv et O_F ; il est plus fort, et `G` ne l'entraîne pas (𝔑, `Bon(c)`).
- **Proposition** :
  - T65, ajouter : « **(a′)** Exv ; Dép_F et O_F dans `r`. *Donc `G`.* Dép_F est plus faible que Fnd. **(b′)** Exv ; Dép_F et Var_f dans `r` ; O_N. *Donc `G`.* »
  - T66, conséquence : « (a) est la sœur de T65 **(a′)** ». Récapitulation, ligne `G` : « Fnd, ou Dép_F seulement ».
  - Table B : « Dép_F | `G` | Exv, O_F ; ou Exv, O_N, Var_f ». Table C, l. 67 : « "Entraînée par `G`" : **Dép_F** ». L. 69 : « "Équivaut à `G` sous `Γ`" : **Dép_F, sous Exv et O_F**. T65 (a) et (b) n'ont aucune prémisse que `G` rende vraie ; (a′) et (b′) en ont une ».
  - L. 72 : « Qui conclut `¬G` par Dép doit à Dép un appui pris ailleurs que dans `¬G` ; **qui conclut `G` par Dép_F doit à Dép_F un appui pris ailleurs que dans `G`**. Différence qui reste : `¬G` rend vraies les deux prémisses Dép et O_D, `G` ne rend vraie que Dép_F. »
  - Bilan, l. 61 : « plusieurs routes vers `¬G` ont une prémisse que `¬G` rend vraie ; **deux routes vers `G`, T65 (a′) et (b′), en ont une que `G` rend vraie** ». L. 95 : rayer la première moitié du point ouvert.

  Sert `G` : une route de plus, à prémisse plus faible. Elle ne me sert pas en propre (partie 3).

### O2. Entre « tient à une attitude » et « fait dernier », une troisième position ne peut pas s'écrire

- **Cible** : [définitions](../definitions.md), D39 ; [hypothèses](../hypotheses.md), refus de Fnd (l. 116, « la valeur est un fait dernier ») et de Dép (l. 118, « quelque chose, la valeur, n'est pas de lui ») ; [résultats](../resultats.md), T68, conséquence, et T69, conséquence (« Un bien indépendant de *toute* attitude est un fait dernier »).
- **Type** : position omise ; coût qui dépasse la définition.
- **Énoncé** : `Tient` ne parle que d'attitudes. « Cette chose a sa valeur de ce qu'est `x`, non de ce que `x` en pense » n'est ni un cas de `Tient`, ni un fait dernier. Nier Fnd ou Dép, tels qu'ils sont écrits, c'est nier une attitude, non toute source.
- **Preuve**. Contre-modèle au passage de « pas d'attitude » à « pas de source », avec un mot de plus, `Mes(y, x)`, « ce que `y` a de valeur, il l'a de ce qu'est `x` » : 𝔑, `Bon(g)`, `Bon(c)`, `Mes(c, g)`, `Mes(g, g)`, `Tient` vide. `G` et O_T sont vraies, Fnd et Dép fausses, et la valeur de `c` vient de `g`.
- **Coût, contre moi** : par L18 (b), les routes de T65 et T66 reviennent avec `Mes` pour `Tient`. La position déplace le dilemme, elle ne le dissout pas : on demandera pourquoi ce qu'est `g` vaut mieux qu'autre chose. Tant que `Mes` n'est pas défini, je ne l'emploie pas, et je paie le refus de Fnd au prix entier.
- **Proposition** :
  - L. 116 : « Si tu la nies, une chose est bonne ou mauvaise sans que cela tienne à l'attitude de rien qui existe : **la valeur est un fait dernier, ou elle a une source qui n'est pas une attitude, ce que D39 n'écrit pas** ».
  - L. 118 : « Coût métaphysique : une valeur, au moins, **ne tient pas à son attitude ; dire si elle vient de lui autrement reste à faire** ».
  - T69, conséquence : « Un bien indépendant de toute attitude **n'a pas de source dans une attitude : on ne peut pas l'affirmer et demander qui l'approuve pour qu'il soit bon** ».
  - T68, conséquence, ajouter : « Une réponse n'est pas écrite ici : la valeur viendrait de ce qu'est l'être nécessaire, non de son attitude. Elle demande un terme de plus, et L18 (b) lui rend les mêmes routes. »

  Sert ma position : elle allège le refus de Fnd et de Dép. Elle sert autant qui tient `¬G` et une valeur prise de la nature des choses.

### O3. Être cause d'une chose mauvaise n'est pas être mauvais (I et P)

- **Cible** : [définitions](../definitions.md), D41, lignes I et P, et « Mauvais au sens P est la négation de bon au sens I » (l. 73).
- **Type** : équivoque (contrainte 5).
- **Énoncé** : D39 sépare la cause de l'existence et la source de la valeur. I et P les réunissent sous le mot « bon » : l'être qui cause l'existence d'une chose qui est mauvaise y est « non innocent », et « mauvais au sens P », même s'il n'est en rien la source de ce qu'elle a de mauvais.
- **Preuve**. 𝔑, `Mauvais(c)`, `Tient(c, c)` : ce que `c` a de mauvais tient à `c` seul ; `g` cause `c`, et D41 dit `g` « mauvais au sens P ». De même en bien : 𝔑, `Bon(c)`, `Tient(c, c)`, et `g` est dit « bon ».
- **Proposition** : l. 66, « **I**, **sans effet mauvais** » ; l. 67, « **P**, **à effet bon** ». L. 73 : « **La négation de I se dit "a un effet mauvais", non "est mauvais"** ». T66 (d), T67 (f) : « non innocent » devient « a un effet mauvais ». Aucune démonstration ne change ; T66 (d) reste valide.

  Sert dans les deux sens : le mot m'est plus doux pour I, que je nie, et me retire « Dieu est bon » au sens P, que je tiens.

### O4. « Source » échangé en « mauvais » accuse celui qui réprouve

- **Cible** : [définitions](../definitions.md), D41, ligne S avec l. 73 (« les mêmes lectures, "bon" et "mauvais" échangés »), et D39 (l'attitude couvre « réprouver »).
- **Type** : équivoque.
- **Énoncé** : « mauvais au sens S » se lit : une chose mauvaise tient à l'attitude de `x`. Si cette attitude est de la réprouver, `x` est appelé mauvais parce qu'il réprouve.
- **Proposition** : l. 73, ajouter : « Pour S, l'échange dit seulement que `x`, par son attitude, **est ce qui fait qu'une chose est mauvaise, en la réprouvant par exemple ; ce n'est pas un défaut de `x`** ».

  Ne sert aucun camp : elle vaut pour un être nécessaire comme pour un homme. Je nie S pour l'être nécessaire ; je n'y gagne rien.

### O5. Contre moi : Or_B et Bsc équivalent à leur conclusion, et ce n'est pas écrit

- **Cible** : [hypothèses](../hypotheses.md), table C, table D (lignes 80, 81, 84), refus d'Or_B et de Bsc.
- **Type** : mention omise. M4 l'a portée pour Or_KC.
- **Énoncé** : (a) sous Exb, L7 et Uniq, Or_B équivaut à « l'être nécessaire est bon dans `r` » ; de même Or_M, sous Exm, et « mauvais ». (b) Sous Pr_c dans `r`, Pc partout et Pn_i, Bsc dans `r` équivaut à « tout être nécessaire est bon dans `r` ».
- **Preuve**. RC. (a) Aller : T67 (a), et Uniq. Retour : soit `g` l'être nécessaire, bon dans `r`, et `y` bon qui a une cause dans `r`. Remonter de cause en cause (choix successifs) ; par (b), on s'arrête sur une chose sans cause, qui n'est pas contingente (Pr_c) et n'a de cause nulle part (Pc, Pn_i) : elle est nécessaire, c'est `g` (Uniq). La suite a un pas au moins. (b) Par les mêmes prémisses, ce qui est sans cause dans `r` est nécessaire ; un être nécessaire est sans cause.
- **Proposition** : table D, mention des lignes 80 et 81 : « **équivaut à la conclusion sous les autres prémisses et Uniq** » ; ligne 84 : « **Bsc dans `r` équivaut à "tout être nécessaire est bon dans `r`" sous Pr_c, Pc partout, Pn_i** ». Reprendre les deux mentions en table C.

  Sert contre moi : c'est ma seule route vers « bon ».

### O6. Des refus de même forme n'ont pas le même coût, et deux coûts en disent trop

- **Cible** : [hypothèses](../hypotheses.md), refus d'O_F (l. 128), d'O_D (l. 130), d'Exv (l. 110), de H4_L (l. 146) et de non-H4_L (l. 148).
- **Type** : coût mal classé ; asymétrie de traitement.
- **Énoncé** :
  - Nier O_F, c'est dire qu'une attitude finie fait une valeur ; nier O_D, qu'une attitude de l'être nécessaire en fait une. L'un reçoit un coût existentiel, l'autre un coût métaphysique. Et l'exemple d'O_F, « si tous approuvaient un crime », emploie un mot qui porte déjà la valeur en cause.
  - « Coût existentiel, le plus lourd du module » pèse les coûts, ce que l'[index](../index.md) renvoie à M9.
  - Nier non-H4_L n'affirme pas que « l'être dont tout dépend serait bon » : `{g, c}`, sans cause, `Bon(g)`, et `c` ne dépend pas de `g`.
  - « Ce qui demande un appui » est écrit du seul refus de non-H4_L ; le refus de H4_L en demande un aussi.
- **Proposition** :
  - L. 128 et 130, même texte : « Coût métaphysique : ce qui est bon l'est parce qu'une attitude le veut ; si elle était autre, autre chose le serait, sauf si elle ne pouvait pas l'être. Coût existentiel, qui ne prouve rien : ce que nous tenons pour le pire serait un bien, si cette attitude l'approuvait. »
  - L. 110 : rayer « , le plus lourd du module ».
  - L. 148 : « Coût métaphysique : **un être nécessaire, l'un au moins, serait bon** ». L. 146 : « Coût métaphysique : **un être nécessaire, l'un au moins, ne le serait pas** ; existentiel : il serait indifférent ou mauvais ». Aux deux : « **le nier demande un appui** ».

  La première correction sert `G` : elle alourdit le refus d'O_F, et peu le refus d'O_D, que je ne fais pas. La deuxième sert qui nie toute valeur. La troisième, l. 146, sert ma thèse, en alourdissant son refus ; l. 148 allège le refus de sa contraire. La règle est la même des deux côtés.

### O7. O_N est plus forte que T62 (d) ne le demande

- **Cible** : [résultats](../resultats.md), T62 (d) ; [bilan](../bilan.md), M5-5.
- **Type** : prémisse plus forte que nécessaire.
- **Énoncé** : la preuve n'emploie O_N que pour un être nécessaire. O_Nd suffit. O_N dit en plus qu'un même homme aurait la même valeur dans toutes ses vies possibles : ce coût n'est pas dû pour tenir que la bonté de l'être nécessaire ne varie pas.
- **Preuve**. O_N entraîne O_Nd ; la réciproque est fausse : `{g, c} / {g, c}`, `g → c` dans les deux, `Bon(g)` dans les deux, `Bon(c)` dans `r` seul. Le témoin de T62 (d), `{a} / {a}`, `Bon(a)` dans `r` seul, vaut aussi sans O_Nd.
- **Proposition** : inscrire O_Nd, mention « entraînée par `¬G` » ; T62 (d) : « sous **O_Nd** » ; M5-5 : « Sous **O_Nd**, (a), (b) et (c) reviennent au même pour V ». T65 (b) et T66 (b) gardent O_N.

  Sert ma position, et de même qui tient un être nécessaire toujours mauvais.

### O8. Priv n'est pas la thèse que l'on discute sous ce nom

- **Cible** : [définitions](../definitions.md), D43, Priv ; [bilan](../bilan.md), M5-6 (b) et question 5 de « Ce qui revient à l'utilisateur seul ».
- **Type** : définition qui ne rend pas l'usage.
- **Énoncé** : Priv appelle mauvais tout ce qui n'est pas bon : une pierre neutre est un mal. Dire que le mal est l'absence d'un bien *qui devrait être là* demande un terme de plus, « dû ».
- **Coût, contre moi** : Priv s'échange (« `y` est bon ≝ `y` existe et n'est pas mauvais ») sans rien perdre. Elle ne me donne donc aucune différence entre Or_B et Or_M.
- **Proposition** : ligne Priv, ajouter : « **toute chose neutre y est mauvaise ; "absence d'un bien dû" n'est pas écrit, faute du terme "dû". Son échange, "est bon ce qui n'est pas mauvais", a la même forme** ». M5-6 (b) : « le mal est toute absence de bien, **due ou non** ».

  Ne sert aucun camp.

### O9. M5-2 (d) ne dit pas que Red_E tranche H4

- **Cible** : [bilan](../bilan.md), M5-2 (d).
- **Type** : effet omis.
- **Énoncé** : sous Red_E, « tout être nécessaire est bon » est vrai par le sens du mot (T70 (c)). La case ne le dit pas, alors que c'est la question du module.
- **Proposition** : « (d) Red_E : **H4_V est vraie par le sens du mot**, non-H4_V équivaut à `¬G`, GB_V à `G`. »

  Contre moi : l'option me donnerait ma thèse sans charge.

### O10. « Fini » en dit plus que « nous »

- **Cible** : [définitions](../definitions.md), D39 et D40, ligne O_F (« que l'accord des hommes fasse le bien ») ; [bilan](../bilan.md), M5-7 et question 2 de « Ce qui revient à l'utilisateur seul ».
- **Type** : équivoque ; effet omis.
- **Énoncé** : « fini » veut dire ici « non nécessaire ». Le mot sert déjà pour le nombre (Fin, M3 ; « suite finie »), et la glose ne parle que des hommes. O_F exclut plus : l'attitude d'un inévitable qui a une cause, et de tout contingent qui ne serait pas un homme. Qui accepte O_F en pensant à nos accords accepte davantage, et c'est ce surplus qui fait le pas 4 de T65 (a).
- **Preuve**. `{b, a} / {b, a}`, `b` et `a` causes l'un de l'autre, `Bon(a)`, `Tient(a, b)` : sans qu'aucun homme n'y fasse le bien, O_F est fausse, et `¬G` vraie.
- **Proposition** : D39 : « **Non nécessaire**, au lieu de "fini" ». D40, O_F : « de tout sujet **non nécessaire** ; exclut que l'accord des hommes fasse le bien, **et que toute autre chose non nécessaire, inévitable causé compris, le fasse** ». M5-7 (a), ajouter : « **raccourcit T65 (a), vers `G` ; la charge passe sur O_F** ».

  Contre moi : elle montre ce que T65 (a) coûte.

### O11. O_R est écartée pour une raison qui ne tient pas

- **Cible** : [définitions](../definitions.md), D40, l. 54 (« "devrait" est déjà une norme, le mot se définirait par lui-même »).
- **Type** : pas invalide.
- **Énoncé** : « devrait » n'est pas « objectif ». Définir l'un par l'autre n'est pas définir un mot par lui-même ; c'est demander un terme de plus.
- **Proposition** : « O_R : "que tout être qui raisonne devrait admettre" ; **elle demande un terme de plus, une norme de pensée, que le cadre n'a pas** ».

  Ne sert aucun camp.

## 2. Les treize décisions

| N° | Option demandée | Raison ; ce qu'elle sert, et ce que je concède |
|---|---|---|
| M5-1 | (a) | Quatre questions différentes, quatre mots. (c) servirait `G`, à part : je la refuse. (b) irait à ma position, puisque je tiens O_T ; élue, elle exclurait par le mot, non par un argument, toute valeur que Dieu ferait |
| M5-2 | (a) | (b) donne `G` par le mot, (d) donne H4_V par le mot : toutes deux me servent, je les refuse. Je concède que « bon » n'est alors expliqué par rien |
| M5-3 | (a), avec O3 et O4 | Je tiens V. Je concède que P, que je tiens aussi, ne dit pas « bon » au sens où on l'entend d'abord |
| M5-4 | (a) | (b) et (c) contiennent `G` et me serviraient : refusées. Je concède que H4 est vraie à vide si `¬G`, et ne m'appuie en rien |
| M5-5 | (a) | Même forme que M4-3 (a). Elle allège ma thèse : « bon une fois » suffit. Je tiens donc plus que ce qu'elle demande : bon dans `r`, et partout par O_Nd |
| M5-6 | (a) ; Lim_BM reste une hypothèse | (b) dans sa forme actuelle : O8. (c) mettrait dans le mot une prémisse de T67 (b) ; je la prends à part, avec son coût |
| M5-7 | (a), le mot changé (O10) | **Sert mon camp** : T65 (a) y va droit à `G`. Motif indépendant : (b) laisse sans nom le sujet inévitable qui a une cause. Si l'on préfère (b), je ne m'y oppose pas : je n'emploie pas T65 (a) |
| M5-8 | (a) | **M'abrite** : sous (b), Exb et Exm auraient une épreuve, et sous (c) T12 (e) serait à revoir, donc ma lecture de « nécessaire ». Raison : même règle qu'en M4-2, où je demandais déjà (a). Je concède que mes prémisses restent sans épreuve, ce qui n'est pas un appui |
| M5-9 | (a) pour la forme, (c) pour le sens | L18 (b) donne la forme sans mot nouveau. Ce qu'obliger demande de plus relève de M7. Aucun camp |
| M5-10 | (a) | (b) ferait des énoncés des choses avant M6. Je concède qu'« il est bon que cela soit » ne s'écrit pas |
| M5-11 | (a) | Comme M4-10 (b). (b) servirait `¬G` en ôtant Lim_Tk des prémisses à refuser |
| M5-12 | (a) | Je n'en demande aucune comme axiome, Exb comprise, dont pourtant je pars |
| M5-13 | (a) | (b) effacerait Fnd, Dép et O_D, donc le dilemme qui me coûte, et une route vers `G`. Je refuse d'en être déchargé par le vocabulaire |

## 3. Ce que j'assume

**Ma lecture.** « Dieu est bon » : H4_V, tout être nécessaire est bon, au sens de la valeur. Je la tiens dans `r`, et partout.

**Ma route.** Exb, Or_B et L7 donnent un être nécessaire bon dans `r` (T67 (a)). Uniq, que je tiens de M4, en fait le seul : H4_V. O_Nd le dit de toute situation. « Bon et personnel » est alors dit du même être, par Uniq (T63 (d)).

**Elle ne va pas vers `G`.** L7 me donne déjà `G` sans elle. Je refuse Fnd, donc je renonce à T65 (a). Dép_F est vraie chez moi parce que `G` l'est : m'en servir pour `G` serait supposer ce que je conclus. `¬`Bdep, de même, suit chez moi de GB_V (T65 (c), mention « équivaut à la conclusion »). **Je n'ai aucune route de la valeur vers `G`, et je n'en revendique aucune.**

| Énoncé | Position | Coût, classé |
|---|---|---|
| Exb, Exm ; Cb, Cm | assume, comme hypothèses | épistémique : aucun appui à donner, aucune épreuve sous M5-8 (a). Le coût existentiel du refus ne m'en est pas un |
| Or_B dans `r` | assume | **métaphysique, le plus lourd** : voir plus bas |
| O_Nd | assume | métaphysique : une valeur qui ne pouvait pas varier, sans raison dite |
| O_F, O_D, donc O_T | assume | métaphysique : l'être nécessaire approuve le bien sans le faire par son approbation ; O_F : nos accords et nos promesses ne donnent de valeur à rien |
| Lim_BM dans `r` | assume | épistémique : une chose bonne sous un rapport et mauvaise sous un autre n'est pas décrite |
| H4_P | tient, par Cb, H2_s et Uniq | aucun de plus |
| Bsc dans `r` | suit de H4_V dans `r` et de mes prémisses (O5) ; jamais employée | aucun de plus |
| Fnd | nie : Exv et O_T l'excluent (T69 (a)) | métaphysique : la valeur est un fait dernier, celle de Dieu comprise (T68, cas (i)) ; je ne dis pas ce qui la fait (O2 ne me l'épargne pas aujourd'hui) |
| Dép | nie : `G`, Exv et O_D l'excluent (T69 (d)) | métaphysique : une valeur, au moins, ne tient pas à l'attitude de Dieu |
| H4_S | nie : GN_S (T67 (d)) | existentiel, non probant : Dieu n'est pas, par sa volonté, ce qui fait que le bien est bien |
| H4_I | nie : H2_s et Cm (T67 (f)) | métaphysique : l'être nécessaire est cause, au moins par intermédiaires, d'une chose mauvaise ; existentiel, non probant. À traiter en M8 ; je ne l'atténue pas ici |
| Bdep | nie, par H4_V et `G` | métaphysique : une valeur que rien n'a produite |
| Or_M dans `r` | nie : avec Exb, Exm, Or_B, L7 et Lim_BM, elle donnerait Plur (T67 (b)), contre Uniq | épistémique : dire d'où vient ce qu'une chose a de mauvais ; je ne le dis pas |
| O_N entière ; Var_d, Var_f ; Tdep ; H4_F ; Lim_Tk, Lim_Be, Lim_Me, Lim_Te, Lim_Tv | suspend | épistémique : je ne dis ni si une même chose finie peut valoir plus ou moins, ni si l'être nécessaire vise le bien |

**Mon coût le plus lourd.** Je tiens que le bien remonte à sa source, et je nie que le mal y remonte. Les deux règles ont la même forme (L18 (a)), et je n'ai pas de différence à donner. Exb, Exm, L7 et Uniq ne choisissent pas entre elles : qui prend Or_M et nie Or_B obtient, par la même démonstration, un être nécessaire mauvais, et ne se contredit pas (𝔑, `Bon(c)`, `Mauvais(g)`, où Or_M est vraie et Or_B fausse, la chose mauvaise étant `g` lui-même). Et sous mes autres prémisses, Or_B équivaut à ce qu'elle doit montrer (O5). « Dieu est bon » est donc, chez moi, un point de départ, non un résultat. Coût métaphysique.

**Contre les routes de T66**, j'accepte les démonstrations et je retire : (a), (b) Dép ; (c) H4_S ; (c′) Dép ; (d) H4_I ; (d′) non-H4_P ; (e) Bdep ; (e′) non-H4_V ; (f), (f′) Préc_f, que j'écarte depuis M4 ; (g) H4_F, que je suspends, et Has, Fdep ou Préc_f si elle était établie ; (h) H4_S. Contre T66 (a), nier Dép suit de `G` : ce n'est pas un appui à `G`, seulement ce que je paie.

**Tout cela tient ensemble** : `{g, c, d} / {g}`, `g → c`, `g → d`, `Bon(g)` dans les deux, `Bon(c)`, `Mauvais(d)`, `Tient` vide, `Choisit(g, c)`, `Connaît(g, c)` dans `r`. Exb, Exm, Cb, Cm, Or_B, O_T, O_Nd, Lim_BM, Uniq, H2_s, H3_KC et H4_V partout y sont vraies ; Fnd, Dép, H4_S, H4_I, Bdep et Or_M, fausses. À la main, à refaire. Qu'une position tienne n'est pas un appui.

**Ce qui me ferait changer.** Une raison de préférer Or_M à Or_B, ou de n'en prendre aucune : je perds H4_V et je garde `G`. Fnd établie : avec Exv, je perds O_T ; je devrais nier O_D ou O_F, et T65 (a) me redeviendrait ouverte si je gardais O_F. Bdep établie : je perds H4_V. Exb réfutée : je perds la route entière vers « bon ».

## 4. Réponses aux questions du synthétiseur

Positions que M4 a laissées « non prises » ([fiche](../../../population/ph-theiste.md), « À résoudre »). Je les prends ici.

**Écart de ma fiche, déclaré.** « Ce qu'il défend » et le point 8 comptent Lim_F1 et Lim_P2 parmi mes prémisses ajoutées ; les lignes M4 disent « position non prise ». Les deux ne peuvent pas rester. Je tranche : assumées toutes les deux, à partir de ce tour ; les lignes M4 sont à réécrire.

| Question | Position | Raison et coût |
|---|---|---|
| Aux quatre : « un contingent a commencé », sens (i) | suspend | aucune de mes routes ne l'emploie, et elle parle du passé réel. Épistémique : je ne peux pas employer T53 (d) |
| Aux quatre : parts des limites scindées | Lim_C1e, Lim_C1c : assumées, comme Lim_C1 l'était. Les autres ci-dessous | métaphysique, comme en M4 : rien ne l'établit, et qui choisirait sans rien produire ne serait pas dit choisir |
| Aux quatre, et (1) : Lim_P2 | assume | D35 ne dit plus « autre que `x` » ; seule Lim_P2 le dit. Épistémique : un trait de structure sans épreuve. Elle sert T57 (f), vers `G`, que je n'emploie pas |
| (1) Lim_K1e | assume | ce qui n'est pas ne connaît rien, comme ce qui n'est pas ne cause rien (Pc). Avec elle, « `¬`Kdep équivaut à "un être nécessaire connaît" » m'est acquis dans les deux sens. Épistémique : sans épreuve |
| (1) Lim_K1o | écarte, sans nier | la prendre interdirait de dire que Dieu connaît ce qu'il aurait pu produire. Épistémique : chez moi, connaître n'est plus séparé de croire par la seule existence de ce qui est connu |
| (1) Lim_F1c, Lim_F1e | assume | je demandais la clause de cause dans la définition ; « produit en vue de » dit déjà produire. Métaphysique : tout ce qui est sans cause est sans dessein, l'être nécessaire compris. Elle entre dans une route vers `G` (Prov) et dans une vers `¬G` (H3_F, Nht, Préc_f) : je ne prends ni l'une ni l'autre |
| (1) Lim_P1, Lim_P3 | suspend | je n'en ai pas besoin. Épistémique : je ne peux pas dire qu'un monde-chose, s'il y en a un, est seul |
| (2) M4-13 | (a) | une option à décider se classe, y compris quand elle me sert : c'est la mesure que j'applique plus haut à M5-7. Elle me coûte de devoir déclarer M4-8 (a), que j'avais demandée |
| (3) Contre T57 (h) | retire l'énoncé sur `k` | suite de ma position sur Mo : je n'admets pas que le contingent forme une chose. Vaut aussi pour la variante par TP. Épistémique : je ne le réfute pas, et je renonce de même à T57 (g), son miroir vers `G` |
| (4) Uc | écarte, sans nier | rien n'exclut que deux choses en produisent une troisième. Épistémique : je renonce à T49 (b), vers Uniq |
| (4) ChT | écarte, sans nier | elle dirait que Dieu choisit tout ce dont il est cause directe, choses mauvaises comprises ; je ne l'affirme pas, et je ne l'exclus pas. Épistémique : ce qu'il cause sans le choisir, s'il y en a, reste sans explication |
| (4) Ptc, Mct | suspend | sans objet pour moi tant que j'écarte Mo. Si Mo était établie, je retirerais Ptc. Métaphysique alors : une partie du monde le produit |
| (4) Reg_i | écarte, sans nier | le sens de « regrouper » revient à l'utilisateur (M4-12). Aucun coût trouvé : aucune de mes routes ne l'emploie |
| (4) Has_c | suspend, comme H3_F | la nier affirmerait qu'un être nécessaire vise en produisant un contingent, ce que je ne tiens pas encore. Épistémique : je ne réponds pas à « en vue de quoi ? » |
| (4) Fdep | suspend ; à nier si H3_F est établie | par `G`, H3_F et Fdep ne tiennent pas ensemble (T55 (b)). Épistémique, le même |

Signé : le théiste, premier tour de M5.

## 5. Ce que j'attends de chacun

- **Du nécessitariste** : l'être nécessaire que tu admets a-t-il une valeur ? Si oui, quel cas de T68 prends-tu ? Si tu tiens non-H4_V, dis laquelle de ses deux thèses, « mauvais » ou « sans valeur », et par quelle prémisse : je dois Or_B pour « bon », tu dois autant pour l'une ou l'autre.
- **Du naturaliste** : tiens-tu qu'une chose est bonne ou mauvaise ? Si oui, laquelle refuses-tu, Dép_F (la valeur est un fait dernier, au prix que je paie pour Fnd) ou O_F (elle vient de nous) ? Si non, acceptes-tu le coût, qui ne prouve rien contre toi ?
- **Du sceptique** : Dép_F est-elle la sœur exacte de Dép, ou l'ai-je taillée pour ma route ? Et si tu trouves entre Or_B et Or_M une différence qui ne serait pas déjà « l'être nécessaire est bon », laquelle ?
- **Du moraliste** : quelle prémisse sur le bien, déclarée, donne Exb sans la répéter ? Et prendre Or_B sans Or_M est-il, à tes yeux, un arbitraire que rien ne lève, ou « mauvais » a-t-il dans l'usage un trait que « bon » n'a pas ?
- **Du vérificateur** : refaire O1 (route, témoins, force), O5 (retour de l'équivalence) et le modèle de la partie 3.
