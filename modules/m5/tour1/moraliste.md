---
title: "Question de Dieu : M5, premier tour, le moraliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le moraliste

Brouillon examiné, au commit 8494a0a : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Je n'ai lu aucune contribution d'un autre membre, ni sa fiche. Dérivations et contre-modèles sont faits à la main, sans script : ils sont à contrôler par le vérificateur.

Notations du brouillon : `{A} / {B}`, `x → y`, modèles 1, 2 et 𝔑, `u` hors de tout domaine. « La chaîne » : `{c1, c2, …} / ∅`, `c(n+1) → cn`.

## 1. Objections

Vingt et une objections. O1 à O8 sont les plus lourdes.

### O1. « Une attitude, ou un fait dernier » : le choix n'est pas complet

- **Cible** : [hypothèses](../hypotheses.md), Fnd, « la valeur est un fait dernier » ; [résultats](../resultats.md), conséquences de T65 et de T69 (« Un bien indépendant de *toute* attitude est un fait dernier ») ; [définitions](../definitions.md), D39.
- **Type** : faux dilemme.
- **Énoncé** : `Tient` ne dit qu'une source, l'attitude. Nier Fnd, c'est dire qu'une valeur ne tient à l'attitude de rien qui existe ; ce n'est pas dire qu'elle ne tient à rien. Quatre réponses sont effacées : elle tient à ce qu'est la chose ; à ses effets, par exemple une souffrance évitée ; à ce qu'est un autre être, et non à ce qu'il approuve ; à ce qu'approuverait un être qui n'existe pas.
- **Preuve** : aucune définition de M5 ne porte « ne tient à aucune attitude, donc ne tient à rien ». La troisième réponse est celle de qui dit que le bien est la nature d'un être nécessaire. T68 la range dans le cas (ii) en lui faisant dire « il l'approuve par sa nature », ce qui remet une attitude là où elle n'en met pas. L'effet touche les deux camps : T66 (a) n'atteint pas qui dit « la valeur vient de Dieu, non de son attitude » ; T65 (a) n'atteint pas qui dit « la souffrance suffit à rendre un acte mauvais ».
- **Correction** : D39, ajouter : « `Tient` ne parle que d'attitude. **`TientN(y, x)`**, terme premier : ce que `y` a de valeur, il l'a du fait de ce qu'est `x`, `x` pouvant être `y`. » Fnd, remplacer « la valeur est un fait dernier » par « cette valeur ne tient à l'attitude de rien qui existe ; elle peut tenir à autre chose, ou à rien ». T69 : « Un bien indépendant de toute attitude n'est pas pour autant un fait dernier. On ne peut pas l'affirmer et demander de quelle attitude il vient. » T65 et T66, ajouter : « Par L18 (b), (a) reste démontrée avec `TientN`, ou avec « tient à l'attitude de `x` ou à ce qu'est `x` », à la place de `Tient` partout. » T68, ajouter un cas : « elle tient à ce qu'il est, et à aucune attitude ».

### O2. La forme la plus courante de l'argument manque, des deux côtés, et deux « aucune trouvée » sont faux

- **Cible** : [hypothèses](../hypotheses.md), table C, « Entraînée par `G` : aucune trouvée », « Équivaut à `G` sous `Γ` : aucune trouvée », « Le déséquilibre » ; [bilan](../bilan.md), même phrase, et premier point ouvert.
- **Type** : asymétrie de traitement (contrainte 4).
- **Énoncé et preuve** : deux énoncés, lus dans `r` :
  - **SG** : si aucun être nécessaire n'existe, rien de ce qui existe n'est mauvais.
  - **AG** : si un être nécessaire existe, rien de ce qui existe n'est mauvais.

  Exm et SG donnent `G`. Exm et AG donnent `¬G`. Même prémisse morale, même forme, un seul mot changé. SG est entraînée par `G`, AG par `¬G` ; sous Exm, chacune équivaut à sa conclusion.

  | Route | Modèle commun | Témoins |
  |---|---|---|
  | Exm, SG, vers `G` | 𝔑, `Mauvais(c)` | Exm : modèle 2 ; SG : modèle 2, `Mauvais(a)` |
  | Exm, AG, vers `¬G` | modèle 2, `Mauvais(a)` | Exm : modèle 1 ; AG : 𝔑, `Mauvais(c)` |

  T65 (a) passe par SG : Fnd et O_F dans `r` la donnent. T66 (a) passe par AG : Dép et O_D dans `r` la donnent ; H4_I et H2_s aussi, pour les contingents. Mêmes routes en « bon », ou en « a une valeur » (L18 (a)).
- **Correction** : inscrire SG et AG, avec ces refus. SG : « Si tu la nies, aucun être nécessaire n'existe et une chose est mauvaise : tu affirmes `¬G` et Exm. » AG : « Si tu la nies, un être nécessaire existe et une chose est mauvaise : tu affirmes `G` et Exm. » Ajouter T65 (d) et T66 (i). Table C : « Entraînée par `G` : SG. Équivaut à `G` sous Exm : SG. » Bilan : « Des deux côtés, une route a une prémisse que sa conclusion rend vraie ; il y en a plus vers `¬G`. » Et dire de l'une comme de l'autre : « toute la charge est dans le « si » ».

### O3. Dans T65 (c) et T66 (f), (g), (h), le mot « bon » ne travaille pas

- **Cible** : T65 (c), T66 (f), (f′), (g), (h) ; [bilan](../bilan.md), « Sans sœur trouvée ».
- **Type** : prémisse glissée (thèse 2 de ma fiche) ; asymétrie.
- **Énoncé** : une route est morale si elle tombe quand on efface le mot moral. Celles-ci tiennent encore.
- **Preuve** : `¬`Bdep donne « une chose existe, dans une situation, sans cause ». Avec Pr_c, cette chose est inévitable, contre Pr_i ; avec Pc et Pn_i, c'est `G` (T26 (a)). « Bon » ne sert qu'à passer de `G` à GB_V. De même, H4_P donne « tout être nécessaire est cause », qui suffit avec Nht et Préc_f ; H4_F donne H3_F, H4_S avec Lim_Tk donne H3_K, et le reste est T55. Les sœurs existent donc, et elles ont le même défaut (partie 2).
- **Correction** : T65 et T66, ajouter une colonne « le mot moral travaille » : oui pour T65 (a), (b), T66 (a) à (e′) ; non, vers le seul camp, pour T65 (c), T66 (f) à (h). Table A : à `¬`Bdep, `¬`Mdep, H4_P, non-H4_I, H4_F, ajouter « par ce qu'elle dit de la cause ou de la visée, non de la valeur ». Bilan : retirer « Sans sœur trouvée : T65 (c), T66 (g), T66 (h) ».
- **Une route manque, du même défaut** : la récapitulation écrit, vers `¬G` par la cause, « aucune trouvée sans H4 ». Bdep et Bsc, dans `r`, donnent `¬G` : un être nécessaire serait sans cause (D2), donc bon (Bsc), donc causé (Bdep). Modèle commun : `{a} / ∅`, `u → a` dans `r`. Témoins : Bdep, modèle 1, `Bon(a)` ; Bsc, modèle 1. Ensemble, elles disent « tout ce qui existe dans `r` a une cause », et le mot « bon » disparaît. C'est le pendant exact de T65 (c), qui dit « une chose existe sans cause ». **Correction** : l'ajouter à T66, à la récapitulation, et en table B, « Bdep ; Bsc : `¬G`, l'une avec l'autre ».

### O4. L18 (b) ne donne pas la forme de l'obligation

- **Cible** : [résultats](../resultats.md), L18, conséquence (b) ; [bilan](../bilan.md), « et pour l'obligation, si elle a la même forme » ; M5-9 (a) ; [index](../index.md), « la forme des routes se transporte ».
- **Type** : équivoque ; prémisse glissée.
- **Énoncé** : la substitution est licite, la lecture « `y` est dû » ne l'est pas. Exv, Exb, Cb disent « une chose *qui existe* ». Transportées, elles disent « une chose qui existe est due ». Or ce qu'on doit et qu'on ne fait pas n'existe pas. La forme ne garde que les obligations déjà remplies, et ne dit pas qui est tenu.
- **Preuve** : modèle 1, avec « `a` doit secourir » et aucun secours : aucun `y` du domaine n'est dû, Exb transportée est fausse, et l'obligation est là.
- **Correction** : remplacer la phrase « Avec « `y` est dû »… avec les mêmes trous » par : « Avec **`Tenu(y)`**, « `y` est tenu d'agir », pour `Bon(y)`, et « `y` l'est du fait de l'attitude de `x` » pour `Tient(y, x)`, les routes T65 (a) et T66 (a) deviennent des routes sur l'obligation : le porteur est celui qui est tenu, et il existe. » Puis : « Rien ne mène de `Bon` ou de `Mauvais` à `Tenu` : `Tenu` vide laisse vrai tout énoncé en `Bon`. **VO**, « si une chose est bonne ou mauvaise, quelque chose est tenu d'agir », est une prémisse de plus, à nommer par qui passe de l'un à l'autre, quel que soit son camp. »

### O5. « Rien n'est objectif » au sens O_E ne suit pas du sens des mots

- **Cible** : [définitions](../definitions.md), D40, O_E, « sous la clause M4-2 (a) étendue, rien n'est objectif en ce sens, par le seul sens des mots » ; D43, « Sa sœur la plus proche est O_E » ; [bilan](../bilan.md), M5-1 (e).
- **Type** : invalidité.
- **Énoncé** : D16 dit « démontré *avec* au moins une observation parmi ses prémisses ». La clause exclut `Mauvais(a)` du contenu d'une observation ; elle n'exclut pas de le démontrer d'une observation et d'un axiome.
- **Preuve** : soit un axiome admis `∀y (F(y) → Mauvais(y))`, `F` observable, et l'observation `F(a)` : `Mauvais(a)` est établi avec observation, sous la clause. Aucun axiome de cette forme n'est admis ; c'est un état de l'examen, non un sens des mots. De plus, O_E n'est pas la sœur de Red_D : Red_D fait donner `G` à Exb ; O_E ne fait rien donner sur `G` ni sur `¬G`.
- **Correction** : D40 : « O_E : « établi, ou qui peut l'être, avec observation » (D16). Sous la clause, elle demande un axiome qui relie un mot observable à `Bon` ou à `Mauvais` ; aucun n'est admis, donc rien n'est aujourd'hui établi objectif en ce sens, ni établi non objectif. » D43 : « Red_D n'a pas de sœur exacte trouvée. Raison : `G` affirme qu'une chose existe, et une définition peut contenir cette affirmation ; `¬G` nie d'un genre entier, et un sens de « bon » ne la donnerait qu'en l'écrivant dans la définition. La plus proche demande une prémisse de plus : `y` est bon ≝ `y` existe et un contingent qu'aucune suite de causes ne relie à un être nécessaire l'approuve ; avec H2_s dans `r`, Exb donne `¬G`. »

### O6. I et S ne sont pas des sens de « bon »

- **Cible** : D41, lignes I et S, et « Mauvais, dit d'un être : les mêmes lectures, « bon » et « mauvais » échangés » ; T64 (c), (d) ; [index](../index.md), « un être nécessaire qui ne cause rien est innocent ».
- **Type** : équivoque.
- **Énoncé et preuve** :
  - *I*. Dans le modèle 1 sans aucune valeur, `a` est Bon_I ; tout ce qui n'a pas d'effet l'est. T64 (c) tire GB_I de prémisses sans mot moral : ma thèse 2 dit qu'il y a alors une prémisse glissée, et c'est la définition I. L'autre côté a le même défaut : T64 (d) tire GN_P et GN_F, « aucun n'est bon », de la seule absence d'effet ou de visée. « Innocent » ajoute une faute là où D41 ne parle que de cause : 𝔑 avec `g → c → d`, `Mauvais(d)` : `g` n'est pas « innocent », et rien ne dit qu'il ait fait, voulu ou su le mal.
  - *S*. Faire que le bien soit bien n'est pas être bon. L'échange le montre : un être qui réprouve un crime, et dont la réprobation fait que ce crime est mauvais, est « mauvais au sens S ».
- **Correction** : nommer I « **sans effet mauvais** » et S « **source d'un bien** ». Écrire sous la table : « I et S sont examinées parce que « Dieu est bon » se dit parfois ainsi ; elles ne donnent pas « bon » au sens V, P ou F, et l'on ne lit jamais GB_I comme « un être nécessaire est bon », ni GN_P ou GN_F comme « aucun n'est bon ». » Échange : « sauf S : être source d'un mal, par réprobation, n'est pas être mauvais ». Index : remplacer « est innocent » par « n'a pas d'effet mauvais, faute d'effet ».

### O7. V dit la valeur d'une chose, non la bonté de qui agit ; la lecture par le choix manque

- **Cible** : D38, « Porteurs » ; D41, V et liste ; Or_B, Or_M, Bdep, Bsc.
- **Type** : équivoque (contrainte 5) ; lecture manquante.
- **Énoncé** : `Bon` se dit d'un remède, d'un acte et de quelqu'un. Un homme peut avoir de la valeur et être méchant : avec un seul mot, il est bon et mauvais, et Lim_BM l'interdit alors que rien ne se contredit. Les prémisses qui parlent à la fois de choses produites et d'un être nécessaire glissent d'un sens à l'autre : Or_B fait remonter la valeur d'une récolte jusqu'à la bonté de Dieu. T66 (a), (c), (d) ne sont pas touchées : leur mot moral ne se dit que des choses.
- **Preuve** : 𝔑, `Bon(c)`, `Bon(g)` : T67 (a) conclut « un être nécessaire est bon », et le modèle ne dit pas si `g` vaut, ou agit bien. La valeur d'un agent par ses choix ne figure pas à D41, alors que `Choisit` (D29) est disponible : **C** : `x` choisit une chose dans une situation au moins, et tout ce qu'il choisit, où que ce soit, y est bon. Elle est séparée : `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Choisit(g, d)` : C seule est vraie de `g`. Avec Lim_C1c, elle entraîne P. Bon_C entraîne Pers_C.
- **Correction** : D38 : « `Bon(y)` dit que `y` a de la valeur, quel que soit `y`. Dit de quelqu'un, il ne dit pas qu'il agit bien. » D41, V : « `x` a de la valeur ; ne dit rien de ce qu'il fait ni de ce qu'il veut ». Ajouter C, avec sa ligne en T63 (a) et : « T55 contre H3_C vaut contre H4_C ». Or_B, Or_M, Bdep, Bsc : « prend `Bon` au même sens pour une chose et pour un être nécessaire ; qui les emploie le dit ».

### O8. « Fini » ne veut pas dire « nous », et la question 2 le fait croire

- **Cible** : D40, O_F, « que l'accord des hommes fasse le bien » ; T60, « nos accords n'y changent rien » ; T65, conséquence (« qui la tient pour humaine ») ; [bilan](../bilan.md), question 2 à l'utilisateur.
- **Type** : glissement de quantificateur.
- **Énoncé** : O_F exclut tout ce qui n'est pas nécessaire : nous, mais aussi un être contingent très puissant, ou un inévitable qui a une cause. « Nos accords n'y changent rien » est bien plus faible, et ne mène pas à `G`.
- **Preuve** : modèle 2, `Bon(a)`, `Tient(a, a)`, `a` n'étant aucun de nous : Exv, Fnd et « rien ne tient à nos attitudes » sont vrais, `G` est fausse. À la question 2, qui répondrait « nos accords n'y changent rien » serait compté parmi ceux qui tiennent O_F, prémisse d'une route vers `G`, sans l'avoir dit.
- **Correction** : partout, « **non nécessaire** » à la place de « fini ». O_F : « que l'accord de quoi que ce soit de non nécessaire fasse le bien, le nôtre compris ». Question 2 : « « Objectif » : (i) que nos accords n'y changent rien ; (ii) que l'attitude d'aucun être non nécessaire n'y suffise ; (iii) que l'attitude de Dieu n'y suffise pas ; (iv) que l'attitude de personne n'y suffise, Dieu compris ; (v) que la valeur d'une chose soit la même partout où elle existe ? (i) ne dit pas (ii). »

### O9. `Tient` ne dit pas si c'est le bien ou le mal qui tient

- **Cible** : D39 ; D41, S ; D42, GB_S.
- **Type** : équivoque.
- **Preuve** : 𝔑, `Bon(c)`, `Mauvais(c)`, `Tient(c, g)`, où l'on veut dire que `g` réprouve `c` et que `c` est mauvais de ce fait, bon pour une autre raison. Par D41, `g` est « source d'un bien ». Les preuves restent valides ; leur lecture est fausse, tant que Lim_BM n'est pas posée. T67 (c), T66 (c), (c′) et (h) sont touchées.
- **Correction** : deux termes, `TientB(y, x)` et `TientM(y, x)` ; à défaut, à D41, S : « lu avec Lim_BM ; sans elle, S dit seulement qu'une chose bonne a une valeur, bonne ou mauvaise, qui tient à `x` ».

### O10. Le motif qui écarte O_R contredit le refus d'Exv

- **Cible** : D40, O_R, « « devrait » est déjà une norme, le mot se définirait par lui-même ».
- **Type** : invalidité.
- **Preuve** : la norme est ici de raisonnement. O_R ne serait circulaire que si cette norme était un bien au sens de D38. Au refus d'Exv, le brouillon écrit que ce passage « est une prémisse de plus ». Il ne peut pas s'en servir ici.
- **Correction** : « O_R : « devrait » y est une norme de raisonnement, que M5 ne définit pas. Elle n'est circulaire que si cette norme est elle-même un bien, ce qui n'est pas démontré. Non formalisée, faute d'un terme pour cette norme ; elle ne sert aucun camp trouvé. » Je ne demande pas de la formaliser : il faudrait un terme premier que rien d'autre n'emploie. O_E n'a pas besoin de formule, D16 en tient lieu ; il lui faut la correction d'O5 et une ligne en T70, à côté de Red_D.

### O11. Ressentir n'est pas approuver

- **Cible** : D39, liste des attitudes.
- **Type** : équivoque.
- **Énoncé** : la liste ne dit pas si souffrir est une attitude. Si oui, dès qu'une douleur est mauvaise parce qu'elle est ressentie, O_F est fausse et T65 (a) tombe, sans qu'aucun accord ait rien décidé. Si non, cette douleur est mauvaise sans tenir à aucune attitude, et c'est Fnd qui tombe. T65 (a) perd une prémisse des deux façons ; T66 (a) perd Dép si `G`, et n'est pas touchée sinon. Juger manque aussi : croire qu'une chose est bonne n'est ni l'aimer ni la vouloir.
- **Correction** : « Ressentir, souffrir compris, et juger ne sont pas des attitudes au sens de D39. Une valeur qui tient à ce qu'un être ressent se dit avec `TientN` (O1). Prescrire est un acte : il ne compte ici que comme volonté, sans supposer qu'il oblige. »

### O12. Nier une thèse sur toute valeur, c'est la nier d'une seule chose

- **Cible** : refus d'O_F (« si tous approuvaient un crime, cela pourrait en faire un bien ») et d'O_D (« ce qui est bon l'est parce qu'il l'approuve »).
- **Type** : homme de paille ; coût mal classé.
- **Preuve** : la négation dit qu'*une* chose, un souvenir par exemple, a sa valeur de qui y tient. Le crime approuvé demande que *toute* valeur soit de ce genre. Et la même conséquence, « approuvée, une autre chose serait bonne », est classée existentielle quand le sujet est l'homme, métaphysique quand c'est Dieu.
- **Correction** : les deux refus sur un seul modèle : « une valeur au moins tient à l'attitude d'un être non nécessaire (nécessaire). Coût métaphysique : si cette attitude avait été autre, cette chose pouvait ne pas être bonne. Qui l'étend à *toute* valeur ajoute un coût existentiel : le pire, approuvé, serait bon. »
- **Même glissement dans l'affirmation** : qui dit « le bien est objectif » affirme d'ordinaire qu'*une* valeur au moins ne dépend pas de nous, non que toutes sont dans ce cas. Ajouter les formes existentielles, lues dans `r` : **IF**, une chose a une valeur qui ne tient à l'attitude d'aucune chose non nécessaire qui existe ; **ID**, une chose a une valeur qui ne tient à l'attitude d'aucun être nécessaire. IF et Fnd donnent `G` ; ID et Dép donnent `¬G`. Plus faibles que Exv avec O_F, ou avec O_D, elles laissent nos promesses donner de la valeur à certaines choses. Modèles communs : modèle 1, `Bon(a)`, `Tient(a, a)` ; modèle 2, `Bon(a)`. Témoins : Fnd, modèle 2, `Bon(a)` ; IF, modèle 2, `Bon(a)`, `Tient(a, a)` ; Dép, modèle 1, `Bon(a)` ; ID, modèle 1, `Bon(a)`, `Tient(a, a)`.

### O13. Nier Var_f ou Var_d ne dit pas que l'attitude est fixe

- **Cible** : refus de Var_f et Var_d, « une attitude fixe la valeur et ne pouvait pas être autre ».
- **Type** : invalidité du commentaire.
- **Preuve** : le témoin même du brouillon, `{a} / ∅`, `Bon(a)`, `Tient(a, a)`. Var_f y est fausse parce que `a` n'existe nulle part ailleurs ; rien ne dit son attitude fixe.
- **Correction** : « **Si tu les nies**, une valeur tient à une attitude, et la chose a la même valeur partout où elle existe, peut-être parce qu'elle n'existe qu'ici. » Ajouter à T60 (c) : « O_N et Var_f se contredisent sur toute valeur qui tient à un être non nécessaire : la charge de O_F est passée dans Var_f. » De même pour Var_d et O_D.

### O14. O_N confond « objectif » et « sans égard aux circonstances »

- **Cible** : D40, O_N ; son refus, « Coût épistémique : dire ce qui fait la différence ».
- **Type** : coût mal classé ; lecture manquante.
- **Preuve** : `{a, b} / {a, b}`, `b → a` dans `r` seul, `Bon(a)` dans `r` seul. O_N est fausse, et ce qui fait la différence est dit : dans un cas, `a` vient de `b`. Une incision soigne ici et blesse là ; personne n'en conclut que sa valeur dépend de nos avis.
- **Correction** : nommer O_N « **de nature** » (D11) et ajouter au refus : « nul, si une autre différence entre les situations l'accompagne ». Signaler, sans l'élire : « **O_S** : deux situations qui ne diffèrent en rien d'autre ne diffèrent pas en valeur ». `Bon` et `Mauvais` vides, ou vraies de tout, la respectent : L17 (b) et T61 (b) restent.

### O15. Priv est une version faible de ce qu'elle dit réduire

- **Cible** : D43, Priv ; T70 (d) ; M5-6 (b).
- **Type** : homme de paille.
- **Preuve** : par Priv, une pierre sans valeur est mauvaise. Qui dit que le mal est un manque dit d'ordinaire : manque d'un bien que la chose *devrait* avoir. Exv n'équivaut alors plus à E1, et « effet égal des deux côtés » n'est plus démontré.
- **Correction** : la nommer « Priv, tout manque » ; ajouter « **Priv_d** : `y` est mauvais ≝ `y` existe et manque d'un bien qui lui est dû ; « dû » est un terme de plus. T70 (d) ne vaut pas pour elle. »

### O16. O_T n'exclut pas toute attitude

- **Cible** : D40, O_T, « de toute attitude ».
- **Preuve** : modèle 1, `Bon(a)`, `Tient(a, u)` : O_T est vraie, et la valeur tient à l'attitude d'un absent.
- **Correction** : « de toute attitude de ce qui existe » ; « avec Lim_Te, de toute attitude ». Même mention à T68 (i).

### O17. Le tableau des décisions oublie une option et exagère un effet

- **Cible** : [bilan](../bilan.md), M5-1 et M5-8 (b).
- **Type** : asymétrie de traitement ; invalidité.
- **Preuve** : M5-1 offre « O_F seule », qui mène à `G`, non « O_D seule », sa sœur, qui mène à `¬G` avec Dép et Exv. M5-8 (b) dit que, le mot admis dans une observation, « Exm serait établie, et les routes de T65 et T66 perdraient toutes la même prémisse » : admettre le mot n'admet aucune observation, faute d'un critère d'enregistrement, et T65 (c), T66 (c), (e), (e′), (f), (f′), (g), (h) n'emploient ni Exv, ni Exb, ni Exm.
- **Correction** : M5-1, ajouter « (c′) O_D seule : `¬G`, à part, avec Dép et Exv ». M5-8 (b) : « deux observateurs pourraient enregistrer `Mauvais(a)` et sa négation, à juger selon AO ; si `Mauvais(a)` était admise, Exm serait établie, et les seules routes qui partent d'Exv ou d'Exm perdraient cette prémisse, des deux côtés ».

### O18. « Bon quelque part » laisse Dieu bon et mauvais

- **Cible** : D41, portée de V ; M5-5 (a).
- **Type** : glissement de quantificateur.
- **Preuve** : `{a} / {a}`, `Bon(a)` dans `r`, `Mauvais(a)` dans `s2` : « tout être nécessaire est bon » et « tout être nécessaire est mauvais » sont vrais ensemble, avec `G` et Lim_BM. La portée allège H4_V et charge non-H4_V.
- **Correction** : pour V, écrire les trois portées, V^s (une situation au moins), V^r, V^p (partout), et la phrase ci-dessus ; « Dieu est bon » sans portée n'entre dans aucune inférence.

### O19. F et Lim_Be ensemble : seul réussir rend bon

- **Cible** : D41, F ; Lim_Be, « Accepter coûte aussi ».
- **Preuve** : F veut que la fin `z` soit bonne là où elle est visée. D31 admet une fin non atteinte. Sous Lim_Be, ce qui n'existe pas n'est pas bon : qui vise un bien et échoue n'est pas Bon_F.
- **Correction** : à Lim_Be : « et, avec elle, viser un bien et le manquer n'est pas être bon au sens F ».

### O20. « Bon pour quelqu'un » n'est nulle part

- **Cible** : D38, « Exclut » ; D43.
- **Type** : lecture manquante.
- **Énoncé** : D38 exclut « utile » et « approuvé », et se tait sur « bon pour `z` ». Le même repas est bon pour l'un, mauvais pour l'autre : sans ce mot, c'est un cas de Lim_BM niée ; avec lui, rien d'étrange. M8 en aura besoin.
- **Correction** : D43, sous la table : « **`BonPour(y, z)`**, à deux places, est une autre lecture, non formalisée ; passer de « bon pour `z` » à « bon » est une prémisse. »

### O21. « C'est mal » pourrait n'être ni vrai ni faux

- **Cible** : D38 ; refus d'Exv.
- **Type** : lecture manquante ; prémisse glissée.
- **Énoncé** : `Bon(y)` est un prédicat ordinaire : par B, il est vrai ou faux de chaque chose. Qui tient que « c'est mal » exprime une attitude, sans rien décrire, n'a pas de place : on lui fait nier Exv, c'est-à-dire affirmer que rien n'a de valeur, ce qu'il ne dit pas. C'est aussi un sens d'« objectif » que D40 ne nomme pas : « qui peut être vrai ou faux ».
- **Correction** : D38, ajouter : « Exclut aussi que « c'est bien » ne soit ni vrai ni faux. Qui le tient refuse le terme, et n'a pas à nier Exv ; aucune route de M5 ne part alors de ce qu'il dit. » D40, signaler ce sens, déjà acquis dès que `Bon` est accepté. Effet égal : T65 et T66 perdent les mêmes prémisses.

### Réponses aux questions posées

- **Quatre lectures d'« objectif »** : distinctes, T60 (d) le montre ; incomplètes (O1, O14, O16, O21) ; équivoques sur « fini » (O8). O_E : à corriger et à porter en T70. O_R : à garder hors formule, avec un autre motif (O10).
- **Cinq lectures de « bon » dit d'un être** : distinctes, T63 (a) le montre ; incomplètes (C) ; deux n'en sont pas (O6), une est mal nommée (O7).
- **Bon d'un être, d'un acte, d'un état de choses** : les deux premiers sont confondus dans V et dans Or_B, Or_M, Bdep, Bsc (O7). Le troisième est mis dehors (M5-10) : c'est honnête et cela coûte, « qu'un enfant souffre est un mal » ne s'écrivant pas. Les deux camps y perdent leur meilleur exemple.
- **De la valeur à l'obligation** : aucun passage ; VO à nommer (O4).
- **Le mal comme le bien** : légitime comme forme, L18 (a) étant correcte ; non comme thèse. Les prémisses échangées sont d'autres prémisses, chacune à porter pour elle-même. L'échange trompe en un point, S (O6), et ne vaut pas pour qui tient Priv_d (O15).
- **Ma thèse 2** : T61 (b) la démontre, avec la condition « une chose existe dans `r` ». Je l'écrirai « démontrée, SOUS la clause M4-2 (a) étendue », si le vérificateur confirme. Le brouillon la respecte partout sauf dans la lecture de GB_I, de GN_P et de GN_F (O6). Où entre le mot moral :

| Route | Il entre par | Il travaille |
|---|---|---|
| T65 (a), (b) ; T66 (a), (b) | Exv ; puis `Tient`, qui parle de valeur | oui |
| T65 (c) | `¬`Bdep | non vers `G`, oui vers GB_V |
| T66 (c), (c′) | H4_S ou non-H4_S, O_D ou Dép | oui |
| T66 (d), (d′) | H4_I et Cm ; non-H4_P et Cb | oui |
| T66 (e), (e′) | H4_V et Bdep ; non-H4_V et Bsc | oui |
| T66 (f), (f′), (g), (h) | H4_P, non-H4_I, H4_F, H4_S | non |

## 2. Objections appariées

### Pourquoi le compte penche vers `¬G`, et ce qu'il vaut

Un modèle à une seule situation, vide, rend vrais H4_L, non-H4_L, Fnd, Dép, O_T, O_F, O_D, O_N, Bdep, Bsc, Pr_c, Pc, Pn_i, Nht, Préc_f ; `G` y est fausse. **Toute route vers `G` a donc au moins une prémisse qui affirme qu'une chose existe quelque part.** Une route vers `¬G` peut s'en passer : T66 (c), (e), (f), (g), (h) n'en ont pas. Celles-là n'ont pas de sœur de *même forme*, et n'en auront pas : c'est la forme de `G`, non la morale, qui en décide. Elles en ont une où une existence est affirmée.

### Les sœurs trouvées

« nn » : non nécessaire. Deux procédés : échanger « nécessaire » et « non nécessaire » ; ou nier la prémisse sur la cause et lui joindre Pr_c, Pc partout et Pn_i (preuve de T65 (c), pas 2 à 4). **Sc_L** : dans une situation, une chose Bon_L existe sans y avoir de cause. Les lignes par Sc_L sont SOUS la clause, comme T65 (c).

| Route vers `¬G` | Sœur vers `G` | Modèle commun de la sœur | Témoins, prémisse retirée |
|---|---|---|---|
| T66 (a), (b) | T65 (a), (b) | au brouillon | au brouillon |
| Exm, AG | Exm, SG | O2 | O2 |
| ID, Dép | IF, Fnd | O12 | O12 |
| T66 (c) | T67 (c) : Exb, Fnd, O_F, vers GB_S | au brouillon | au brouillon |
| T66 (c′) | Exb, Fnd dans `r`, « aucun être nn n'est Bon_S » | modèle 1, `Bon(a)`, `Tient(a, a)` | modèle 2 ; le même, `Bon(a)` ; le même, `Bon(a)`, `Tient(a, a)` |
| T66 (d) | Cm, Pr_c et Pc dans `r`, « rien de nn n'est cause d'une chose mauvaise » | 𝔑, `Mauvais(c)` | Cm : la chaîne ; Pr_c : modèle 2, `Mauvais(a)` ; Pc : le même, `u → a`, « rien de nn » lu de ce qui existe ; la dernière : la chaîne, `Mauvais(c1)` |
| T66 (d′) | la même, « bon » pour « mauvais » | 𝔑, `Bon(c)` | les mêmes |
| T66 (e) | T65 (c), soit Sc_V : même Bdep, affirmée ici, niée là | au brouillon | au brouillon |
| Bdep, Bsc (O3) | T65 (c), le mot « bon » effacé : une chose sans cause | modèle 1 | ci-dessous, sans les mots |
| T66 (e′) | Exb, « rien de nn n'est bon » | modèle 1, `Bon(a)` | modèle 2 ; modèle 2, `Bon(a)` |
| T66 (f) | Sc_P | 𝔑, `Bon(c)` | ci-dessous |
| T66 (f′) | « une cause d'un mal existe quelque part sans cause » | 𝔑, `Mauvais(c)` | ci-dessous |
| T66 (g) | Sc_F | modèle 1, `Bon(a)`, `Vise(a, a, a)` | ci-dessous |
| T66 (h) | Sc_S | modèle 1, `Bon(a)`, `Tient(a, a)` | ci-dessous |

Témoins des lignes par Sc : Sc, une seule situation, vide ; Pr_c, modèle 2 avec les mots du modèle commun (pour P et sa jumelle, `{a, c} / ∅`, `a → c`) ; Pc, `{a} / {a}`, les mots dans `r`, `u → a` dans `s2` (pour P, `{a, c} / {a}`, `a → c` dans `r`) ; Pn_i, `{a, b} / {a, b}`, `a → b` dans `r`, `b → a` dans `s2`, les mots de `a` dans `r` (pour P, `Bon(b)`).

**non-H4_F**, que le brouillon laisse sans route, en a une de chaque côté. **VB** : dans toute situation, tout ce qui est visé est bon. H3_F, VB et non-H4_F donnent `¬G` : un être nécessaire viserait, et tout ce qu'il vise serait bon. Modèle commun : modèle 2 ; témoins : H3_F, modèle 1 ; VB, modèle 1, `Vise(a, a, a)` ; non-H4_F, le même, `Bon(a)`. Sœur : « une chose qui existe dans `r` vise », VB et « aucun être nn n'est Bon_F » donnent `G`. Modèle commun : modèle 1, `Bon(a)`, `Vise(a, a, a)` ; témoins : modèle 2 ; modèle 2, `Vise(a, a, a)` ; modèle 2, `Bon(a)`, `Vise(a, a, a)`.

**Même nombre, non même force.** La sœur de T66 (d) demande que rien de non nécessaire ne cause de mal : un seul tort causé par l'un de nous la ruine. Celle de (e′) demande que rien de non nécessaire ne soit bon. La contrainte 4 égalise le traitement, non le résultat ; je ne présente pas ces sœurs comme aussi croyables que leurs jumelles.

### La charge que je demande, paire par paire

Même question à gauche et à droite. Aucune n'est une réfutation.

| Paire | Prémisse morale | À qui prend la route vers `G` | À qui prend la route vers `¬G` |
|---|---|---|---|
| T65 (a), T66 (a) | Exv, et d'où vient la valeur | Montre qu'une chose a une valeur ; que toute valeur vient d'une attitude, et non de ce qu'est la chose ou de ce qu'on y souffre ; qu'aucun être non nécessaire n'y suffit, ce qui est plus que « pas nous » | Montre qu'une chose a une valeur ; que, si `G`, toute valeur vient de l'attitude d'un être nécessaire, et non de ce qu'il est ; qu'aucune n'en vient ; et par un appui qui ne soit pas `¬G` |
| T65 (b), T66 (b) | valeur de nature ; attitude qui varie | Montre qu'une même chose vaut autant partout, et que toute valeur donnée par un être non nécessaire varie quelque part | Montre la même chose, et que toute valeur donnée par un être nécessaire varie quelque part, alors qu'on peut le dire constant |
| SG, AG | Exm | Montre que, sans être nécessaire, rien ne serait mauvais ; « je ne vois pas d'où le mal viendrait » ne suffit pas (contrainte 7) | Montre que, avec un être nécessaire, rien ne serait mauvais ; « je ne vois pas pourquoi il le laisserait » ne suffit pas (contrainte 7) |
| T67 (c) et la sœur de (c′), T66 (c), (c′) | qui est source d'un bien | Montre qu'aucun être non nécessaire n'est source d'un bien, pas même par une promesse | Montre que tout être nécessaire est source d'un bien et qu'aucun bien ne tient à lui ; ou qu'aucun ne l'est, et que tout bien, si `G`, vient de l'un d'eux |
| sœurs de (d), (d′), T66 (d), (d′) | Cm ou Cb, et qui cause le mal ou le bien | Montre qu'une chose est mauvaise, et que rien de non nécessaire ne cause de mal ; de même en bien | Montre qu'une chose est mauvaise, et que, si `G`, causer par intermédiaires tout ce qui arrive et ne causer aucun mal vont l'un et l'autre avec l'être nécessaire ; de même en bien |
| IF, ID | une valeur au moins, et d'où elle vient | Montre une chose dont la valeur ne vient d'aucun être non nécessaire, et que toute valeur vient d'une attitude | Montre une chose dont la valeur ne vient d'aucun être nécessaire, et que, si `G`, toute valeur vient de l'un d'eux |
| T65 (c), T66 (e), Bdep avec Bsc | Bdep, niée ou affirmée | Montre une chose bonne sans cause ; dis ce que « bonne » y ajoute à « sans cause » | Montre que tout bien a une cause ; dis pourquoi la valeur en demanderait une |
| sœur de (e′), T66 (e′) | qui est bon | Montre une chose bonne, et que rien de non nécessaire ne l'est | Montre que tout ce qui est sans cause est bon, et qu'aucun être nécessaire ne l'est |
| Sc_P et sa jumelle, T66 (f), (f′) | aucune qui travaille | Retire le mot « bon » : ta route est celle de la chose sans cause | Retire le mot « bon » : ta route est celle du temps |
| Sc_F, Sc_S, T66 (g), (h) | aucune qui travaille | Retire le mot « bon » : ta route est celle de qui vise ou connaît sans cause | Retire le mot « bon » : ta route est T55 |
| non-H4_F, ses deux routes | VB | Montre qu'on ne vise jamais que du bien, et qu'aucun être non nécessaire n'est bon en visant ainsi | Montre qu'on ne vise jamais que du bien, que tout être nécessaire vise, et qu'il n'est pas bon |

## 3. Les treize décisions

« Sert » : sens (r), au commit 6de0cca ; « à part » pour ce qui passe par une hypothèse de M5.

| N° | Mon option | Raison | Ce que chaque option sert |
|---|---|---|---|
| M5-1 | (a), corrigée par O1, O5, O8, O14, O16 | en élire une tranche une question que personne n'a prouvée | (a) rien. (b) aucun camp trouvé, mais exclut par le mot la réponse « Dieu fait le bien ». (c) `G`, à part. (c′) O_D, oubliée : `¬G`, à part. (d) les deux, à part. (e) aucun camp ; ferme « objectif » tant qu'aucun axiome ne relie un mot observable à `Bon` |
| M5-2 | (a), avec Red_D, Red_H, Red_E, Priv gardées comme examen | un mot premier n'explique rien, mais ne glisse rien | (a) rien. (b) `G`, par le mot. (c) aucun camp ; exclut O_F dès qu'il y a un bien. (d) GB_V devient `G`, non-H4_V devient `¬G` : les deux. (e) aucun camp trouvé |
| M5-3 | (a), modifiée : V, P, F, C lectures de « bon » ; I et S nommées à part (O6, O7) | deux ne disent pas « bon », une manque | (a) rien. (b) H4_P et H4_F : `¬G`, par la cause ou la visée ; non-H4_I : `¬G`, de même ; V, S : aucun trouvé à cette date. C : `¬G`, à part, avec Nht, Préc_f et Lim_C1c |
| M5-4 | (a) | même forme que H3 ; ne contient pas `G` | (a) aucun camp ; vraie à vide si `¬G`. (b), (c) contiennent `G` et le servent par leur énoncé |
| M5-5 | (a), à condition que les trois portées soient nommées pour V (O18) | aucune n'est neutre quant à la charge | (a) allège H4 et charge sa contraire ; (c) l'inverse ; (b) entre les deux. Aucun camp trouvé. Pour T66 (e), (b) demande Bdep dans `r` seul |
| M5-6 | (a), sans Lim_BM | (c) interdit qu'une même chose soit bonne et mauvaise, faute de « sous quel rapport » ; (b) rend la pierre mauvaise | (a) rien. (b) les deux, à égalité, dans la seule forme écrite (O15). (c) aucun camp ; sert Plur |
| M5-7 | (a), sous le nom « non nécessaire » | le contenu est bon, le mot trompe (O8) | (a) aucun camp seule ; à part, la route la plus courte vers `G`. (b) la charge de trois prémisses de plus ; T66 n'en est pas touchée |
| M5-8 | (a), comme lecture de travail | personne n'a de critère pour enregistrer « c'est mal » | (a) rien ; ôte la même épreuve aux deux camps. (b) aucun camp seule ; ouvre Exm, que les deux emploient (O17). (c) touche T12 (e), donc les routes par la cause |
| M5-9 | (a), avec `Tenu` au lieu de « dû » (O4), et le sens du mot renvoyé à M7 | la forme écrite ne garde que l'obligation remplie | (a), (b), (c) : aucun camp ; chaque route se transporte des deux côtés |
| M5-10 | (a), avec le coût écrit | (b) préjuge M6 | (a) ôte aux deux camps « qu'un enfant souffre est un mal ». (b) aucun camp trouvé |
| M5-11 | (a) | même règle qu'en M4-10 ; une limite qui peut être fausse est un axiome | (a) rien. (b) raccourcit T66 (h), vers `¬G`, et la route vers GP_K |
| M5-12 | (a) | contrainte 8 ; et un axiome « il y a du mal » ne trancherait rien seul | (a) rien. (b) les deux camps, à part, par la même prémisse |
| M5-13 | (a), avec `TientN` à côté (O1) et `TientB`, `TientM` (O9) | varier n'est pas dépendre | (a) rien seule ; ouvre T65 (a) et T66 (a) ensemble. (b) ferme ces deux routes ensemble, garde (b) sous une autre forme et les routes de cause |

## 4. Ce que je tiens, ce que je ne tiens pas

À reporter dans ma fiche après verdict. « J'écarte » : je n'admets pas, sans affirmer la négation (contrainte 7).

| Énoncé | Choix | Coût, classé |
|---|---|---|
| D38 à D43 | acceptées comme sens de mots, avec les corrections demandées | épistémique : « bon » n'est expliqué par rien |
| L17, T61, T62, T69 | tenus, si le vérificateur les confirme ; T69 sans sa conséquence (O1) | aucun trouvé |
| Toute conclusion en « bon », « mauvais », « tenu » demande une prémisse qui le contient | tenu, par T61 (b), étendu à `Tenu` par L18 (b) | épistémique : aucun passage de ce qui est à ce qui vaut |
| De « bon » ou « mauvais » ne suit pas « tenu d'agir » (VO écartée) | tenu, comme non-conséquence | existentiel, non probant : reconnaître un mal ne dit pas encore ce qu'il faut faire |
| Exv, Exb, Exm, Cb, Cm | écartés | ci-dessous |
| Leur négation | écartée aussi | épistémique : je ne peux pas non plus dire que nos jugements ne décrivent rien |
| Fnd, Dép, Tdep, Var_f, Var_d, O_T, O_F, O_D, O_N prises comme thèses | écartées | épistémique : je ne dis pas d'où vient la valeur, s'il y en a une |
| Bdep, Mdep, Bsc, Or_B, Or_M, VB | écartées ; chaque paire, ensemble ou pas du tout | métaphysique : je laisse sans réponse ce que la cause transmet |
| H4_L, non-H4_L, SG, AG | écartées ; je n'affirme aucune négation, qui affirmerait `G` ou `¬G` | épistémique : aucune ligne en M9 sur « Dieu est bon » |
| Lim_BM | écartée ; Lim_Te, Lim_Tv acceptées comme sens d'usage, inscrites à part | épistémique : dire sous quel rapport reste à faire |
| Pr_c, Pc, Pn_i, H2_s, Nht, Préc_f, Lim_C1c, Lim_Tk, H3_F, et les prémisses de M4 citées | écartées ; employées ici dans des « si, alors » seulement (engagement 2 de ma fiche) | épistémique : aucune des sœurs que j'écris n'est une route pour moi |

**Ma position a changé sur un point** : jusqu'ici, je n'avais pas pris position sur Exm ; je l'écarte. Ce n'est pas nier qu'il y ait du mal. Ce n'est pas non plus recommander qu'on suspende : je dis qu'aucune preuve recevable ici ne m'en a été donnée.

**Ce que j'en assume.** Devant le pire des actes, je ne dis pas « il est établi que c'est un mal ». Coût existentiel, le plus lourd à vivre ; il ne prouve rien (contrainte 3), et je n'en tire rien pour Exm. Le coût d'en face existe aussi : qui admet Exm sans preuve admet un fait que rien n'enregistre, et devra le rendre à l'adversaire, qui s'en sert à égalité.

**Mon coût le plus lourd est épistémique.** Ma méthode dit « qui affirme *doit* une preuve ». Je demande à chacun d'où vient ce qui oblige, et je ne sais pas dire d'où vient ce « doit »-là. Si cette norme est un bien, je tiens déjà une valeur, et mon écart d'Exb se contredit en acte. Le brouillon dit que ce passage n'est pas démontré ; je n'ai pas mieux. Tous les membres raisonnent sous cette norme ; elle me coûte plus qu'à eux, parce que l'interroger est mon travail. Symétrie : qui en ferait une preuve d'Exb devrait montrer que tenir pour vrai, c'est tenir pour bon.

**Fidélité.** D40 et D43 attribuent justement à ma fiche O_E, O_R, Red_D, Red_H et les deux dernières lectures. Je demande une rectification : ma fiche écrit « établi, ou qui peut l'être, *par* une observation », et je reprends à mon compte l'erreur d'O5 : elle en concluait que rien ne serait objectivement bon « par le sens du mot ». C'est vrai de « par », faux de D16, qui dit « avec ». Ma fiche est à corriger aussi, ainsi que sa phrase qui fait de cette lecture le miroir de Red_D.

## 5. Une question à chacun

1. **Au théiste.** Si une chose est bonne, est-ce du fait de ce qu'un être nécessaire *approuve*, ou du fait de ce qu'il *est* ? Dans le premier cas, tu nies O_D ; dans le second, tu nies Fnd telle qu'écrite et tu perds T65 (a), sauf à la récrire avec `TientN`. Laquelle des deux charges prends-tu ?
2. **Au nécessitariste.** Ta contraire de H4, laquelle est-ce : l'être nécessaire est mauvais, il n'a pas de valeur, ou le mot ne s'applique pas à lui ? Et dans quelle lecture : si c'est P, tu dois dire comment il serait cause de tout contingent sans l'être d'aucun bien, ou qu'aucun contingent n'est bon.
3. **Au naturaliste.** Une douleur est-elle mauvaise du fait que quelqu'un la réprouve, ou du fait qu'elle est ressentie ? Le premier cas demande si l'on peut se tromper en réprouvant. Le second demande l'axiome qui relie « ressentie comme douleur », que tu peux observer, à « mauvaise », que tu ne peux pas : l'admets-tu, et par quel appui ?
4. **Au sceptique.** « Il faut une démonstration avant d'admettre » : est-ce une norme qui t'oblige, une habitude que tu décris, ou une règle du jeu acceptée pour cet examen ? Dans le premier cas, dis ce qui te retient d'admettre Exb ; dans les deux autres, dis ce que tu réponds à qui n'a ni cette habitude, ni cette règle.
