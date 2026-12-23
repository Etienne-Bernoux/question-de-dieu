---
title: "Question de Dieu : M4, premier tour, le théiste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, objections, theiste]
status: draft
updated: 2026-12-23
---

# M4, premier tour à l'aveugle : le théiste

Texte visé : brouillon du commit 693514f. `r` est la situation réelle ; modèles 1 et 2, 𝔑, 𝔑 daté, 𝔑⁺, 𝔑⁻ et la chaîne sont ceux de [résultats](../resultats.md). « Prémisses de L7 » : Pr_c, Pc partout, (b), choix successifs, Pn_i ; E1 est nommée quand elle sert. Je dis à chaque objection qui sa correction sert.

Contrôle : deux scripts de travail non versés, à refaire par le vérificateur. *Énumérés* sur les modèles à trois objets et deux situations, sans contre-exemple : O1 (trois variantes, `Partie` lue dans `r`) ; O2, forme Or ; O4 (b) ; O11 (a) à (c). Pour O2 et O11, (b) y est remplacée par l'absence de cycle. *Évalués* un par un : les témoins finis d'O1, O2, O4 et O8, et le modèle d'O6. *À la main seulement* : le reste, dont toute suite infinie et les choix successifs. Un contrôle borné n'est pas une preuve.

Énoncés sans nom dans le brouillon, que je propose comme hypothèses à nommer. `Q` vaut « connaît une chose » (K), « choisit une chose » (C), « vise une chose » (F) ou « choisit une chose qu'elle connaît » (KC) ; tout est lu dans `r` :

- **Or_Q** : si une chose qui a `Q` a une cause, une suite finie de causes, d'un pas au moins, la relie à une chose qui a `Q` ;
- **Tr∃_Q** : si une chose qui a `Q` a une cause, l'une au moins de ses causes a `Q` ;
- **Chx** : une chose choisit une chose ; **Ag** : une chose choisit une chose qu'elle connaît ;
- **ChT** : un être nécessaire choisit toute chose dont il est cause ;
- **Cdep** (dans toute situation) : ce qui choisit une chose a une cause.

## 1. Objections

### O1. Reg et TP ensemble donnent Uniq : la route est écrite, et n'est pas inscrite

- **Cible** : [résultats](../resultats.md), T50 (d) et sa conséquence ; T49 ; T59, ligne Uniq ; [hypothèses](../hypotheses.md), lignes Reg (« Uniq_max, seule ») et TP (case vide).
- **Type** : asymétrie de traitement ; route omise.
- **Énoncé** : T50 (d) dit que Reg « exclut TP » s'il y a plusieurs êtres nécessaires. C'est la contraposée de « Reg et TP donnent Uniq ». Présentées comme deux idées qui se gênent, elles forment une route vers un seul, avec les deux phrases de l'utilisateur.
- **Preuve**. RC. Supposons `g ≠ h` nécessaires. Reg donne `t` nécessaire dont tout autre être nécessaire est partie ; il y en a un, `u`. TP : `u` est cause de `t`, contre D2. Donc Uniq(r), donc Uniq (L14). Modèle commun : 𝔑, sans partie. Témoins, Uniq fausse : sans Reg, `{g, h} / {g, h}` ; sans TP, `{g, m} / {g, m}`, `g` partie de `m` partout. PdT à la place de TP donne aussi Uniq (`t` serait cause de `u`), et il suffit de « d'un tout et de sa partie, l'un est cause de l'autre ».
- **Coût, contre moi** : Uniq entraîne Reg à vide. Sous TP, Reg équivaut donc à Uniq : la route ne vaut pas mieux que sa conclusion, et ce qu'elle établit est « il n'y a rien à regrouper », non « le regroupement réussit ».
- **Proposition** : T50 (d) : « Reg donne Uniq_max, et non Uniq ; **Reg et TP donnent Uniq**, de même Reg et PdT ». Conséquence : « Elles sont compatibles, et ensemble elles excluent qu'il y ait plusieurs êtres nécessaires ; il n'y a alors rien à regrouper ». Ajouter la route à T49 et T59 ; au tableau, Reg : « Uniq_max, seule ; Uniq : TP, ou PdT » ; TP : « Uniq : Reg » ; PdT : « Uniq : Mo, ou Reg ». Sert « un seul ».

### O2. Tr_K et Tr_F sont plus fortes que nécessaire, et leur coût écrit vient de cet excès

- **Cible** : [résultats](../resultats.md), L16 (a), T53 (b), (c), T55 (a) ; [hypothèses](../hypotheses.md), Tr_K (« toute cause d'un être qui connaît connaît, la plus ordinaire comprise ») et Tr_F.
- **Type** : prémisse plus forte que nécessaire ; coût mal classé.
- **Énoncé** : la montée ne demande pas que toute cause ait `Q`, ni même qu'une cause directe l'ait. Or_Q suffit.
- **Preuve**. RC. Soit `x0` qui a `Q` dans `r`. Tant que la chose atteinte a une cause, Or_Q donne une suite finie vers une chose qui a `Q` ; mettre ces suites bout à bout (choix successifs). Par (b), on s'arrête sur `z`, qui a `Q` et n'a pas de cause dans `r`. L16 (a), pas 3 et 4 : `z` est nécessaire. *Force décroissante* : Tr_Q entraîne Tr∃_Q, qui entraîne Or_Q. *Strictement* : `{g, p, c} / {g}`, `g` et `c` se connaissant, `p` ne connaissant rien. Avec `g → p`, `g → c`, `p → c` : Tr∃_K vraie, Tr_K fausse. Avec `g → p → c` : Or_K vraie, Tr∃_K fausse. T55 (a) tient avec Or_K : Kdep donne une cause à chaque chose atteinte, et la suite ne finit pas, contre (b).
- **Portée** : l'objection « un être qui connaît a parmi ses causes des choses qui ne connaissent rien » atteint Tr_K et n'atteint pas Or_K. Le refus de Or_K coûte : une chose qui connaît a des causes, et aucune, à aucune distance, ne connaît. Ce qui reste à ma charge est en O11 (c).
- **Proposition** : L16 (a), remplacer « si dans `r` toute cause d'une chose qui a `Q` a `Q` » par « si, dans `r`, toute chose qui a `Q` et qui a une cause est reliée par une suite finie de causes, d'un pas au moins, à une chose qui a `Q` ». Employer Or_K et Or_F en T53 (b), (c) et T55 (a) ; garder Tr_K et Tr_F comme formes fortes, avec leur coût. Sert « personnel ».

### O3. Des prémisses posées « dans toute situation » là où `r` suffit

- **Cible** : [hypothèses](../hypotheses.md), Conn, Uc, PdT, ChV, Tr_K, Tr_F, Prov ; [résultats](../resultats.md), T49, T53, T57 (e).
- **Type** : prémisse plus forte que nécessaire.
- **Énoncé** : pour Uniq, `r` suffit, par L14. Pour GP, un cas suffit, et il est pris dans `r`. Pour GI, au contraire, « aucun » porte sur toutes les situations : Kdep, Pt et Has doivent y valoir partout. Le brouillon donne la même portée aux deux, et surcharge les routes vers « un seul » et vers « personnel ».
- **Preuve**. Relecture des preuves : T49 (a), (b), (d) et T57 (e) ne raisonnent que dans `r` ; T53 (a) emploie ChV pour la seule cause de `c` dans `r` ; L16 (a) n'emploie la fermeture et Pr_c que dans `r` (Pc et Pn_i restent partout, pas 4). *La forme dans `r` est plus faible* : `{g, c} / {g, d, e}`, `g → c`, `d` et `e` sans cause : Conn vraie dans `r`, fausse dans `s2`. *Pour GI, `r` ne suffit pas* : 𝔑, `Connaît(g, g)` dans `s2` seul : dans `r`, rien ne connaît, donc Kdep y vaut ; GI_K est fausse.
- **Proposition** : écrire « dans `r` » en tête de Conn, Uc, PdT, ChV, Tr_K, Tr_F, et Prov pour T53 (c) ; ajouter à T54 : « ici la prémisse doit valoir dans toute situation ». Sert « un seul » et « personnel » ; sert aussi `¬G` en T57 (e), PdT y étant moins chère.

### O4. Deux routes vers le choix manquent, dont une sous H2_s

- **Cible** : [résultats](../resultats.md), T53, sa conséquence (« (a) et (d) demandent H2_d ; sous H2_s, le modèle de T51 (b) laisse `g` sans choix ») ; T54, T55, T59 ; [hypothèses](../hypotheses.md), « Les deux lectures de H2 ».
- **Type** : route omise ; miroir omis.
- **Énoncé** : (a) Chx, Or_C et les prémisses de L7 donnent GP_C, donc `G`, sans H2. Miroir : `G` et Cdep donnent GI_C ; H3_C et Cdep donnent `□¬G`. (b) `G`, H2_s, « un contingent existe » et ChT donnent GP_C.
- **Preuve**. RC. (a) O2, `Q` étant « choisit une chose » ; miroir : L16 (b), puis T55 (b), en mettant « choisit » pour « connaît ». (b) Soit `c` contingent dans `r`. Par H2_s, une suite finie de causes, d'un pas au moins, va de `c` à `g` nécessaire ; son dernier pas donne une chose dont `g` est cause directe ; ChT : `g` la choisit.

  Témoins de (a), modèle commun 𝔑, `Choisit(g, c)`, la conclusion fausse à chaque ligne :

  | Prémisse retirée | Témoin |
  |---|---|
  | Chx | 𝔑 |
  | Or_C | `{g, w, c} / {g, w}`, `g → w` dans les deux, `w → c` et `Choisit(w, c)` dans `r` |
  | Pr_c | `{v, c} / {v} / ∅`, `v → c`, `Choisit(v, c)` |
  | Pc | `{z, c} / {z}`, `z → c`, `Choisit(z, c)` dans `r` ; `y → z` dans `s2`, `y` hors de tout domaine |
  | Pn_i | `{z, u, c} / {z, u}`, `z → u → c`, `Choisit(z, u)`, `Choisit(u, c)` dans `r` ; `u → z` dans `s2` |
  | (b) | `{c1, c2, …}` dans `r` et `s2`, troisième situation vide ; `c(n+1) → cn` et `Choisit(c(n+1), cn)` dans `r`, `c(n+2) → cn` dans `s2` |
  | choix successifs | aucun écrit, réserve de T50 |

  Miroir : `G` et Cdep, modèle commun 𝔑 ; sans `G`, modèle 2 ; sans Cdep, 𝔑 avec `Choisit(g, c)`. H3_C et Cdep : modèle 2 ; sans H3_C, 𝔑 ; sans Cdep, 𝔑 avec `Choisit(g, c)`.

  Témoins de (b), modèle commun 𝔑, `Choisit(g, c)` : sans `G`, modèle 2 ; sans H2_s, `{g, v} / {g}` ; sans contingent, modèle 1 ; sans ChT, 𝔑.
- **Coût** : de Or_C et Chx, celui d'O2 pour le choix. De ChT, à écrire : **si tu la nies**, un être nécessaire cause une chose sans la choisir, ce qui affirme `G` ; **accepter coûte aussi** : avec les prémisses de L7, tout inévitable est nécessaire. En effet un inévitable qui aurait une cause serait relié à un être nécessaire par des choses toutes inévitables (Pn_i, Pc), dont la dernière dépendrait de lui partout (Pn_i), contre la limite 2 de D29.
- **Proposition** : ajouter (a) et (b) à T53, les miroirs à T54 et T55, Chx, Or_C, ChT et Cdep au tableau, et remplacer la phrase citée par : « sous H2_s, ChV ne suffit pas ; ChT suffit ». Sert « personnel » pour (a) et (b), « non personnel » et `¬G` pour les miroirs.

### O5. « Directement ou par intermédiaires » vaut pour viser, et non pour varier ni choisir

- **Cible** : [définitions](../definitions.md), D28 et D29, limites 1 et 2, comparées à D31, limite 1 ; [résultats](../resultats.md), T51 (b) et sa conséquence.
- **Type** : asymétrie de traitement entre lectures ; équivoque sur « cause ».
- **Énoncé** : D31 laisse viser ce qu'on produit par intermédiaires ; D28 et D29 ne comptent que la cause directe, sans le dire. L'écart entre H2_d et H2_s en T51 tient à ce choix.
- **Preuve**. RC. Lire « cause, directement ou par intermédiaires » en D28. `G`, H2_s et un contingent `c` : une suite relie `c` à `g` nécessaire dans `r` ; là où `c` manque, rien n'est cause de `c` (FE), donc `g` ne l'est pas, même par intermédiaires, et `g` y existe. GP_V suit sous H2_s. Dans le modèle de T51 (b), `g` devient cause variable. Cnst, relue de même, donne alors `□¬G` sous H2_s seule.
- **Coût, contre moi** : dans ce modèle, `g` cause partout la même chose, `w` ; la lecture large lui prête une variation qui est celle de `w`. Je ne demande donc pas de l'adopter.
- **Proposition** : D28 et D29, écrire « cause **directe** ». Ajouter à D29 : « Avec les intermédiaires, comme en D31, T51 (a) et T53 (a) vaudraient sous H2_s ; la forme directe est gardée parce qu'une variation introduite par un intermédiaire n'est pas celle du premier terme ». Ajouter à D31 le motif inverse : on peut viser une fin éloignée. La lecture large servirait « personnel » ; la lecture directe me coûte H2_d ou ChT.

### O6. Pers_KV me fait dire moins que ce que je tiens

- **Cible** : [définitions](../definitions.md), D32, Pers_KV.
- **Type** : équivoque.
- **Énoncé** : Pers_KV joint deux conditions qui peuvent être remplies dans deux situations différentes, à propos de deux choses différentes. « Intelligence et volonté » veut dire davantage : ce qui choisit connaît ce qu'il choisit.
- **Preuve**. Modèle 𝔑, `Choisit(g, c)` dans `r`, `Connaît(g, g)` dans `s2` seul : Pers_KV vraie de `g` ; dans aucune situation `g` ne choisit et ne connaît à la fois.
- **Proposition** : ajouter à D32 « **Pers_KC** : dans au moins une situation possible où il existe, il choisit une chose qu'il y connaît ». Elle entraîne Pers_K, Pers_C, Pers_V et Pers_KV, et aucune ne l'entraîne : elle **augmente** ma charge. T52 (a) et (b) valent pour elle, avec la condition écrite pour C (𝔑, `Choisit(g, c)` et `Connaît(g, c)`, ou rien).
- **Limite que je déclare** : D30 ne parle que de ce qui existe. Pers_KC dit que le fondement connaît l'effet qu'il choisit, non qu'il connaissait les possibles entre lesquels il choisit, ni que cette connaissance règle le choix. Je n'étends pas D30 ; je ne prétendrai donc pas l'avoir dit.

### O7. « Par nature » nomme autre chose que la nature

- **Cible** : [définitions](../definitions.md), D32, « Portée » ; [résultats](../resultats.md), T56, titre et dernière phrase de la conséquence.
- **Type** : équivoque (contrainte 5).
- **Énoncé** : la nature (D11) est faite des propriétés qu'une chose a dans toutes les situations où elle existe. Pers_L, « au moins une fois », ne dépend pas de la situation (D32 le dit) : qui l'a, l'a partout. Elle est donc déjà dans sa nature. Pers_L^n demande autre chose : l'**exercer** dans chaque situation.
- **Preuve**. 𝔑, `Choisit(g, c)` dans `r` seul : `g` est Pers_C dans `r` et dans `s2`, au sens où D32 lit cette propriété ; `g` est seul dans `s2`. « Choisir appartient à la nature du fondement » et « il aurait pu être seul » sont donc vraies ensemble, contre la dernière phrase de T56. Ce que T56 exclut est un choix exercé partout, parce que D29 ne compte pas l'abstention pour un choix.
- **Proposition** : renommer la portée « **exercée partout** » et ôter le renvoi à D11 ; titre de T56 : « Le prix du choix exercé partout » ; dernière phrase : « **Coûte au** théiste qui tient à la fois que le fondement choisit dans toute situation et qu'il aurait pu être seul ; non à qui tient que pouvoir choisir est de sa nature ». Le théorème reste. Sert « personnel ».

### O8. T56 contient une route vers `¬G` que le brouillon n'inscrit pas, à mon avantage

- **Cible** : [résultats](../resultats.md), T56, T55, T59 ; [hypothèses](../hypotheses.md), ligne H3_L.
- **Type** : asymétrie de traitement ; route omise.
- **Énoncé** : H3_C exercée partout, Pn_i et (c′_tot) donnent `□¬G`.
- **Preuve**. RC. Si `G`, T56 donne la négation de (c′_tot) ; T3d. Modèle commun : modèle 2. Témoins, `G` vraie : sans H3_C exercée partout, 𝔑 et `Choisit(g, c)` dans `r` seul ; sans Pn_i, `{g, w, u} / {g, w, u}` de T56 ; sans (c′_tot), `{g, c} / {g, d}` de T56.
- **Proposition** : l'ajouter à T55, à la ligne `¬G` de T59, et au tableau. Dessert `G` ; je n'y perds que la portée « exercée partout », que je ne tiens pas. À signaler : Pn_i, prémisse de ma route, y sert `¬G`.

### O9. V n'est pas une lecture de « personnel »

- **Cible** : [définitions](../definitions.md), D32, ligne Pers_V ; D33.
- **Type** : équivoque, à mon avantage.
- **Énoncé** : avec `G`, H2_d et un contingent, GP_V est démontrée (T51 (a)). Compter V parmi les lectures me donnerait « le fondement est personnel » par le vocabulaire, alors que D28 l'accorde à une pierre. V ne donne pas `G` à elle seule (L15) : la contrainte 9 est tenue ; c'est l'équivoque visée par la contrainte 5 que le nom « Pers_V » invite à commettre.
- **Preuve**. 𝔑 nu : `g` est Pers_V et rien n'y choisit, n'y connaît ni n'y vise (T47).
- **Proposition** : garder D28 sous son nom ; retirer Pers_V de D32 et V de la liste de D33 ; ajouter : « cause variable est une condition de C, non un sens de personnel ». T51 et T54 (c) gardent leur contenu, écrit « cause variable ». Dessert « personnel ».

### O10. T52 tient, mais sa conclusion et l'écriture de T53 et T54 ne traitent pas les deux côtés de même

- **Cible** : [résultats](../resultats.md), T52, conséquences (« exactement autant ») ; T53, conséquence (« un énoncé que rien n'appuie dans M0 à M3 ») ; T54, conséquence.
- **Type** : asymétrie de traitement (contrainte 4).
- **Énoncé** : T52 (a) à (d) tient ; je n'y ai pas trouvé de faille. Deux phrases sont à corriger.
  1. « Exactement autant » contredit la phrase qui le précède. Sans mot nouveau, aucune prémisse ne donne GP_C, GP_F ni GP_KV ; certaines donnent GI_C (`G` et Cnst), et GI_F avec GI_KV (`G` et « aucun être nécessaire n'est cause »). L'égalité vaut pour K sans condition ; pour F et KV, si un être nécessaire cause une chose ; pour C, s'il est cause variable.
  2. Le défaut d'appui est dit des prémisses de T53 et tu de celles de T54.
- **Preuve**. (1) T52 (b) lui-même, et T54 (c) ; « aucun effet » exclut la limite 1 de D31 et celle de D29. (2) T52 (b), appliqué à 𝔑 : Kdep et Has manquent dans 𝔑⁺, Pt dans 𝔑⁺ daté, Cnst dans 𝔑 ; aucune ne suit des énoncés de M0 à M3 qui y sont vrais.
- **Proposition** : (1) « non-H3 en est une aussi, de même charge dès qu'un être nécessaire cause une chose, pour K, F et KV, et dès qu'il est cause variable, pour C ». (2) Ajouter à T54 : « Kdep, Pt, Cnst et Has sont, comme les prémisses de T53, des énoncés que rien n'appuie dans M0 à M3 ». Le premier point me dessert, le second me sert.

### O11. Une fois les prémisses de L7 posées, les prémisses propres à M4 valent leur conclusion, des deux côtés

- **Cible** : [résultats](../resultats.md), T49, conséquence (« (a) et (c) sont proches de leur conclusion ») ; T53 et T54, conséquences ; [hypothèses](../hypotheses.md), Conn, Uc, Tr_K, Kdep.
- **Type** : coût mal classé, contre moi autant que contre l'autre camp.
- **Énoncé**. Sous les prémisses de L7 : (a) Conn, dans `r`, équivaut à Uniq. (b) Kdep, dans `r`, équivaut à « aucun être nécessaire ne connaît rien dans `r` ». (c) Avec Sav et Uniq, Or_K équivaut à « l'être nécessaire connaît une chose dans `r` ».
- **Preuve**. RC. *(a)* T49 (a) pour un sens. Pour l'autre : L7, étapes 2 à 5, relie toute chose de `r` à un être nécessaire, ou elle en est un ; s'il n'y en a qu'un, deux choses distinctes ont une origine commune, ou l'une est reliée à l'autre. *(b)* Un être nécessaire n'a pas de cause ; et une chose sans cause dans `r` y est nécessaire (L16 (a), pas 3 et 4). *(c)* O2 pour un sens. Pour l'autre : une chose qui connaît et a une cause est reliée au seul être nécessaire, qui connaît.
- **Portée** : aucune des trois n'est un cercle, l'équivalence demandant les prémisses de L7 ; mais aucune n'est un appui indépendant pour qui les tient. Pour Uc, de même : avec H2_u, il suffit qu'un contingent de `r` n'ait qu'un être nécessaire au terme de ses suites de causes, et cela, sous H2_u, est Uniq.
- **Proposition** : ajouter (a), (b), (c) après T54, et à la conséquence de T49 : « sous les prémisses de L7, Conn n'est pas seulement proche de Uniq, elle lui équivaut ».

### O12. Prov : une ligne incomplète, et une phrase fausse sur E1

- **Cible** : [hypothèses](../hypotheses.md), tableau, Prov, case « Sert `G` » ; [prémisses](../premisses.md), « E1 n'est employée par aucune route de M4, sauf quand `G` est remplacé par les prémisses de L7 ».
- **Type** : statut incomplet.
- **Énoncé** : Prov ne sert `G` avec Pc partout, (b), choix successifs et Pn_i que si une chose existe dans `r`.
- **Preuve**. Situation unique au domaine vide : les cinq prémisses y valent à vide, et `¬G` est vraie. Avec E1 : si la chose est contingente, Prov lui donne une cause (T53 (c)) et L7 s'applique ; si elle est inévitable, Pn_i, Pc et (b) concluent (fin L4).
- **Proposition** : case : « E1, Pc partout, … » ; [prémisses](../premisses.md) : « E1 est employée par la route de Prov vers `G`, et là où `G` est remplacé par les prémisses de L7 » ; statut de cette route : « établi avec observation ». Dessert `G`, peu.

### O13. Ce que le brouillon me prête

- **Cible** : [résultats](../resultats.md), T59, position du théiste ; [prémisses](../premisses.md), ligne 20 (« pour le théiste »).
- **Type** : fidélité.
- **Énoncé** : je tiens H2_s, par T29 (b), et suspends H2_d ([fiche](../../../population/ph-theiste.md)). Je ne prends ni ChV, ni Pht_i, ni Tr_K, ni Tr_F.
- **Preuve** : la fiche, pour H2 ; la section 2, pour le reste.
- **Proposition** : T59 : « **théiste** : `G`, Uniq, H2_s, H3_KC ; il doit les prémisses de L7, Conn dans `r`, Ag et Or_KC ». Ligne 20 : ajouter « il ne les a pas prises à son compte ; il prend Or_KC ».

## 2. Ma position sur M4

### Ce que je tiens

`G`, Uniq, H2_s, H3_KC : il y a un seul être nécessaire, tout contingent y est relié, et il choisit une chose qu'il connaît. Portée « au moins une fois ». Je suspends F et Prov : que tout contingent soit là en vue de quelque chose reste ouvert. Je refuse V comme lecture (O9).

Révision déclarée (règle 7) : l'unicité, que ma fiche laissait « hypothèse, pour M4 », devient une hypothèse que j'assume ; H3_KC aussi. Aucune n'est établie.

### Ma route

1. Ag, Or_KC et les prémisses de L7 donnent un être nécessaire qui choisit dans `r` une chose qu'il connaît : GP_KC, donc `G` (O2, `Q` = KC). E1 n'y sert pas : Ag donne la chose de départ. Modèle commun : 𝔑, `Choisit(g, c)`, `Connaît(g, c)`. Témoins : ceux d'O4 (a), chaque chose y connaissant aussi ce qu'elle choisit.
2. Conn dans `r` donne Uniq (T49 (a), O3).
3. 1 et 2 donnent H3_KC, donc H3_K, H3_C et H3_KV. H2_s vient de T29 (b) ; avec Uniq, un même fondement pour tous les contingents (T49 (e)).

| Prémisse | Coût | Ce que j'assume |
|---|---|---|
| Pr_c | métaphysique, le plus lourd pour `G` | tout contingent a une cause ; aucune observation ne tranche (T17) |
| (b) | métaphysique | aucune suite de causes sans fin, même si chaque terme a la sienne |
| Pc partout, Pn_i, choix successifs | épistémique | trois énoncés sur toutes les situations, ou sur une suite que rien n'écrit ; aucun ne se constate |
| Ag | épistémique | une chose choisit ce qu'elle connaît. L'acte d'examiner montre que quelque chose existe, non un cas de `Choisit` (il faudrait qu'elle ait pu ne pas produire l'effet, D29) ; l'utilisateur seul peut dire si c'est pour lui un constat |
| **Or_KC** | **métaphysique, le plus lourd de tous** | ce qui choisit en connaissant, s'il a une cause, a quelque part une origine qui fait de même. Aucune épreuve ; pour qui tient les prémisses de L7, Ag et Uniq, elle vaut la conclusion (O11 (c)) |
| Conn dans `r` | métaphysique | tout ce qui existe a deux à deux une origine commune ; vaut Uniq sous mes autres prémisses (O11 (a)) |

Implications que j'assume encore :

- le fondement est un fait brut quant à son existence, et rien ne dit pourquoi il choisit ceci et non cela (T30) : épistémique ;
- T52 : rien de M0 à M3 ne me rapproche de « personnel ». Je renonce à dire « la cause de tout doit être quelqu'un » ; H3_KC est une thèse de plus que `G`, et qui m'accorde `G` ne m'a rien accordé de H3 ;
- ma route va d'un trait à `G` et à « personnel ». Qui refuse Or_KC ne touche pas à `G`, qui garde L7 et E1.

### Ce que je réponds aux autres routes

| Route | Ce que je refuse | Coût |
|---|---|---|
| T54 (a), T55 (b) ; Cdep (O4) | je nie Kdep et Cdep | métaphysique : une connaissance et un choix que rien ne produit |
| T54 (b), T55 (c) | je nie la conjonction de Nht et Pt ; j'écarte Pt, je suspends Nht | épistémique : si le fondement est hors du temps, il choisit hors du temps, sans exemple connu |
| T54 (c), T51 (c), (d) | je nie Cnst, donc Cnst_i | métaphysique : un être nécessaire dont la causalité varie ; épistémique : sans comment |
| T54 (d), T55 (d) | j'écarte Has, sans la nier : H3_KC lui est compatible | épistémique : je ne peux pas dire que le fondement a une fin |
| T55 (e) | je nie non-H3_KC, donc non-H3_K, non-H3_C et non-H3_KV | celui de Or_KC |
| O8, T56 | je ne tiens pas « exercée partout » ; je suspends (c′_tot) | épistémique : je ne dis pas que le fondement choisit dans toute situation |
| T50 (a), vers plusieurs | je nie Sép | métaphysique : l'unité d'origine de tous les contingents de `r`, sans épreuve |
| T57 (d), vers le monde | je retire Mo. Je tiens Pr_c, Pc et Pn_i : accorder Mo et Ptc ferait du monde-chose un être nécessaire et, par Uniq, le seul ; tout le reste en serait partie. Si Mo était établie, je retirerais Ptc | épistémique : je ne peux pas parler de « la cause du monde » pris comme une chose. Si je retire Ptc, métaphysique : une partie du monde le produit |
| T57 (e), vers `¬G` | Mo de même ; si elle était établie, PdT | aucun propre à Mo ; PdT est contraire au cas ordinaire |
| O1, Reg et TP | rien : Reg suit de Uniq, je suspends TP | si TP est vraie, le fondement n'a aucune partie (T50 (b)) |

## 3. Restes de M3

**n12** (HT0, Préc, MC_p, Cnt_1, H2 vers `□¬G`). Valide. Je retire **HT0**, comme en n6, n7 et n9. Coût métaphysique : une chose existe sans être présente à aucun instant. Je ne retire pas H2 : H2_s suit de mes prémisses. Mon refus ne repose pas sur `G` seule. RC, dans `r` : par MC_p, une chose `x` est présente à un instant avant lequel rien ne l'est ; elle a commencé au sens (1), donc est contingente (Cnt_1) ; elle a une cause (Pr_c), qui existe (Pc), est dans le temps (HT0), et présente avant elle (Préc), contre MC_p. Pr_c et Pc suffisent donc à exclure la conjonction de HT0, Préc, MC_p et Cnt_1. Si l'on établit HT0, Préc et MC_p, je suis engagé à nier Cnt_1 : coût métaphysique, un inévitable a commencé au sens (1). C'est ce que dit g7, dont n12 est le miroir : entre les deux, le désaccord porte sur Pr_c et Cnt_1.

**Écarts de la fiche** (l. 115 et 124, [certifications](../../m3/tour2/certifications.md), « Écarts reportés »). Dans les deux cas, c'est un coût ; « aucun coût propre » y serait faux. Le laisser de côté était juste. Texte à porter :

- l. 115, HT0 : « les conjonctions de n6, n7, n9 et n12 où elle entre » ; et, au lieu de « au prix d'une chose qui existe sans être présente à aucun instant » : « coût métaphysique, conditionnel à l'admission des autres prémisses de l'une de ces routes : une chose existe sans être présente à aucun instant ». Tant que je suspends HT0, je ne paie rien ; dès qu'on m'oppose une de ces routes, je paie ;
- l. 124, (b_fin), (b_ens) : au lieu de « c'est le prix de l'énoncé consigné » : « coût épistémique : il porte un engagement au moins aussi fort que (b_ens), et les choix successifs en plus, là où (b_ens) seule suffirait à L7 » ;
- l. 112, Cnt_i, par cohérence : ajouter n12 à « n2, n3, n5 et n6 ».

## 4. Les neuf décisions

| N° | Option demandée | Ce qu'elle sert, et ce qu'elle me coûte |
|---|---|---|
| M4-1 | (a), avec Pers_KC ajoutée (O6) et V retirée (O9) | Aucun camp par le vocabulaire. Élire V me donnerait « personnel » sans charge ; je le refuse. (b) me conviendrait presque, et me ferait dire moins que je ne tiens |
| M4-2 | (a) | Elle me coûte : Ag reste une hypothèse. Faire de `Choisit` et `Connaît` des observations me servirait (Ag deviendrait un constat possible), et exposerait Or_KC à une épreuve. Les mettre dans les bases défait T12 (e) : `{Connaît(g, c)}` entraîne que `c` existe, sans cause. L'option (c), observation sans base, est la seule autre que je tiendrais pour cohérente ; je la signale parce qu'elle me sert |
| M4-3 | (a), l'autre portée renommée « exercée partout » (O7) | Elle me sert : elle m'épargne T56 et la route d'O8. Motif indépendant : (b) ferait d'un être qui pouvait choisir et n'a rien produit un être non personnel |
| M4-4 | (a) | Elle me coûte la phrase simple : H3 est vraie à vide si `¬G`, et ne m'appuie en rien. (b) mettrait `G` dans H3 |
| M4-5 | (c), à la condition que « unique » nu dise Uniq, et jamais Uniq_max | Contre moi : Uniq_max se tire de Reg seule. À défaut de cette condition, (a) |
| M4-6 | (a) ; et oui, à vide, pour une situation à une seule chose | (a) ne sert personne. TP par définition donnerait la moitié de la route d'O1, qui me sert. Le « à vide » me dessert un peu : il laisse à T57 (d) son modèle le plus simple ; exiger une partie ne la supprimerait pas (`{m, a} / {m}`, `m → a`, `a` partie de `m`) |
| M4-7 | (a) | Neutre. Elle évite que « sert un camp » soit lu de Uniq ou de H3, dont le nécessitariste et moi partageons une part |
| M4-8 | (a) | Elle sert `G` : Prov y entraîne Pr_c (T53 (c)). Sous (b), un contingent aurait un dessein sans cause. Je la demande parce que « en vue de » sans rien qui vise n'a pas de contenu écrit ; à l'utilisateur de dire si c'est son sens |
| M4-9 | (a), avec Or_Q, Tr∃_Q, Chx, Ag, ChT et Cdep inscrites | Aucune de mes prémisses ne m'est acquise, Conn et Or_KC en tête. Sous les prémisses de L7, admettre Conn me donnerait Uniq, et Or_KC, avec Ag, « personnel » (O11) |

## 5. Ce qui me ferait changer

- Kdep ou Cdep établie : je perds H3_KC, et je garde `G`.
- Deux êtres nécessaires, ou Sép établie : je perds Uniq et Conn ; H3_KC demanderait alors une prémisse pour chacun.
- Pn_i ou Pc réfutée : je perds la route entière, vers `G` et vers « personnel ».
- Une chose qui choisit ce qu'elle connaît, et dont toutes les origines sont connues sans connaissance ni choix : Or_KC est fausse. Aucune observation du cadre ne l'enregistre sous M4-2 (a) ; je ne compte pas cette absence d'épreuve comme un appui.
