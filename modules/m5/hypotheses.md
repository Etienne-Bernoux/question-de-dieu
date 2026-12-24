---
title: "Question de Dieu : M5, hypothèses examinées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, hypotheses]
status: draft
updated: 2026-12-24
---

# Hypothèses examinées en M5

Écrites par le formalisateur, corrigées le 2026-12-24 d'après les [verdicts définitifs](debat.md) (corrections D-1 à D-26). Aucune n'est admise ni proposée comme axiome (M5-12, provisoire). Provenance commune, sauf mention : formalisateur, M5 ; l'utilisateur n'en a dit aucune. Résultats cités : [résultats](resultats.md). Définitions : [définitions](definitions.md). `L` désigne une lecture de « bon » parmi V, I, P, F, S, C (D41). « À contrôler » : écrit après le second tour, non encore relu par le vérificateur.

Une hypothèse est énoncée « dans toute situation » ; sa forme « **dans `r`** », plus faible, est inscrite avec elle, et son refus vaut pour elle. Chaque route dit la forme qu'elle emploie. Celles qui passent par H4_L ou non-H4_L demandent souvent « partout », parce que la portée de « bon » peut tomber sur une autre situation que `r`.

## « Sert » et « route démontrée vers »

« `P` **sert** `X` avec `Γ` », `X` étant `G` ou `¬G`, garde le sens (r) ([m3-hypotheses](../m3/hypotheses.md)) : prémisses inscrites avec leur refus, route démontrée, modèle commun, aucune prémisse superflue. Pour les autres cibles, GB_L, GN_L, GM_V, Plur, GP_L, on écrit « **route démontrée vers** ». Mentions de M4 gardées : « entraînée par `X` », « équivaut à `X` sous `Γ` », « `X` vraie si `¬G` », « conclusion récrite ». La réserve de M4 sur les choix successifs vaut ici.

« Équivaut à `X` sous `Γ` » se prend à la lettre : `Γ` et `P` donnent `X`, et `X` **seul** entraîne `P`. Quand le retour emploie lui aussi des prémisses, on n'écrit pas la mention : on écrit le résultat, avec les prémisses de chaque sens (T71).

« L7 », dans une liste : Pr_c, (b), choix successifs, Pc partout, Pn_i ; et E1, si rien d'autre ne donne une chose de départ. « **Le lot** » : Pr_c et Pc partout, Pn_i.

## Table des camps

La liste `L` de (r) se lit au commit **6de0cca**, dernier état avant le premier brouillon de M5 ; l'énoncé propre de chaque ligne compte comme inscrit. À cette date, aucune hypothèse de M5 ne l'était : une route qui en emploie deux est « **à part** » en A et se lit en B. Tables refaites d'après le vérificateur, tours [1](tour1/verificateur.md) et [2](tour2/verificateur.md).

### A. Au commit 6de0cca : ce que servirait l'admission d'un énoncé de M5

| Énoncé admis | Sert | Avec | Mention, résultat |
|---|---|---|---|
| `¬`Bdep ; `¬`Mdep | `G` | Pr_c et Pc partout, Pn_i | T65 (c) |
| `¬`Bsc | `G` | Pr_c et Pc partout, Pn_i | comme `¬`Bdep |
| `¬`H4_L ; `¬`non-H4_L | `G` | rien : chacune affirme un être nécessaire | T62 |
| `¬`Dép ; `¬`O_D ; `¬`Var_d | `G` | rien : chacune affirme un être nécessaire | comme `¬`H4_L |
| H4_P ; non-H4_I | `¬G` | Nht, Préc_f partout | T66 (f) |
| H4_F | `¬G` | Has, lue « `Vise` n'est vrai de rien, dans aucune situation » ; ou Fdep ; ou Nht et Pt ; ou Nht, Préc_f et Lim_F1c | T66 (g) |
| Cb ; Cm | `¬G` | Cnst et H2_d ; ou Cnst_i et l'une de H2_s, H2_d, H2_u ; ou Nht, Préc_f et l'une de H2_s, H2_d, H2_u | la valeur n'y travaille pas : Cb et Cm y tiennent la place de « un contingent existe » (T51 (c), (d) ; T41) |
| `¬`Or_B ; `¬`Or_M | `¬G` | Nht, Préc_f, l'une de H2_s, H2_d, H2_u, et Pn_i, Pc partout, (b_L4) | la valeur n'y travaille pas : l'énoncé nié affirme une chose qui a une cause (L4 ; T41) |
| Exv, Exb, Exm ; Fnd, Dép ; O_T, O_F, O_D, O_N ; Var_f, Var_d ; Bdep, Mdep, Bsc ; Or_B, Or_M ; Tdep ; H4_V, H4_I, H4_S ; non-H4_V, non-H4_P, non-H4_F, non-H4_S ; les limites | aucun camp | leurs routes demandent une autre hypothèse de M5, non inscrite à cette date | table B |

**Ce que ferait un mot réduit** (D43), par le seul sens du mot :

| Énoncé, sous le mot | Donne | Résultat |
|---|---|---|
| Exb, sous Red_D | `G` | T70 (a) |
| Exm, sous Red_N | `¬G` | T70 (f) ; à part, Red_N étant proposée dans le débat |
| GB_V, sous Red_E | `G` | T70 (c) |
| non-H4_V ; Bdep, sous Red_E | `¬G` | T70 (c) ; Bdep y devient Pr |

### B. Avec les hypothèses de M5

Toutes ces lignes sont « **à part** » : leurs routes emploient une hypothèse de M5, non inscrite à 6de0cca. Dép_F (théiste ; le sceptique l'a écrite aussi), SG, AG, IF et ID (moraliste), Fnd_f (naturaliste), Uval, Pr_cB, Pr_cM et Red_N (sceptique), Lim_Tp (nécessitariste) ont été proposées dans le débat ; la lecture C, par le moraliste.

| Énoncé | Sert | Avec |
|---|---|---|
| Exv, donc Exb ou Exm à sa place | **les deux** | T65 (a), (a′), (b), (b′) ; T66 (a), (b), (n) |
| Exb | **les deux** | de plus, `G` : T65 (e) ; `¬G` : T66 (c′) |
| Exm | **les deux** | de plus, `G` : SG ; T65 (e) en mal. `¬G` : AG |
| O_N | **les deux** | `G` : Var_f, et Fnd ou Dép_F, et Exv. `¬G` : Var_d, Dép, Exv |
| Fnd | **les deux** | `G` : O_F, Exv ; Var_f, O_N, Exv ; IF. `¬G` : H4_V, O_D, Tdep |
| O_F | **les deux** | `G` : Fnd ou Dép_F, et Exv. `¬G` : Fnd, H4_V et O_D |
| O_T | **les deux** | `G` : Exv, Dép_F. `¬G` : Exv et Dép ; ou H4_S ; ou H4_V et Fnd |
| Cb, Cm | **les deux** | `G` : Fnd et O_F : elles entraînent Exv ; Cb et Cm n'y remplacent que « un contingent existe ». `¬G` : T66 (d′), (d) |
| Dép_F ; SG ; IF ; Var_f | `G` | T65 (a′), (b′) ; (d) ; (f) ; (b), (b′) |
| Or_B, Pr_cB ; Or_M, Pr_cM | `G` | T65 (e) et sa jumelle en mal |
| `¬`O_T | `G` | O_F, dans `r` ; ou O_N et Var_f |
| Dép ; O_D ; Var_d ; AG ; ID | `¬G` | T66 (a), (b), (c′), (m), (n) ; (a), (c), (j) ; (b) ; (k) ; (m) |
| `¬`Fnd | `¬G` | Dép |
| `¬`Exb | `¬G` | Bsc, dans `r` |
| Bdep, Bsc, Mdep, Uval | `¬G` | T66 (e), (i), (l) ; (e′), (i) ; (l), (p) ; (l) |
| H4_V | `¬G` | Bdep ; Fnd, O_D, Tdep ; Fnd_f, Tdep |
| non-H4_V | `¬G` | Bsc |
| HM_V, tout être nécessaire est mauvais | `¬G` | Mdep |
| H4_I ; non-H4_P | `¬G` | H2_s et Cm ; H2_s et Cb |
| H4_S | `¬G` | O_D ; ou Lim_Tk et Kdep ; ou Nht, Pt et l'une de Lim_Tk, Lim_Tp |
| non-H4_S | `¬G` | Exb, Dép et Lim_BM, dans `r` |
| H4_C | `¬G` | les prémisses de T55 (b), (c), (f), (g), (i), contre H3_C ; non (h) (T63 (e)) |
| H4_L ; non-H4_L | `¬G` | l'une avec l'autre : c'est `¬G` récrite (T62 (b)) |
| Fnd_f ; Tdep | `¬G` | T66 (o) ; (j), (o) |
| Lim_Tk ; Lim_Tp | `¬G` | T66 (h), (n) ; (h) par Nht et Pt seulement, et (n) si l'on y joint non-H3_C et non-H3_F |
| Lim_BM | `¬G` | Dép, Var_d, Bsc ; et T66 (c′) |
| Lim_Be | `¬G` | Dép, O_D, H4_F |
| Lim_Me, Lim_Te, Lim_Tv ; O_Nd ; Act | aucun camp trouvé | lecture |

Lim_BM à T66 (c′) vient de la lecture S telle qu'écrite en D41 (texte du formalisateur). Contrôlé, ainsi que les effets de Lim_Tp.

### C. Mentions, des deux côtés

- **« Entraînée par `¬G` »** : H4_L et non-H4_L, en toute lecture ; HM_V ; O_D ; Dép ; Var_d ; AG ; O_Nd ; « tout être nécessaire est mauvais », dans une situation ou partout.
- **« Entraînée par `G` »** : Dép_F, SG.
- **« Équivaut à `¬G` sous `Γ` »** : Dép et O_D ensemble, sous Exv ; Dép et Var_d ensemble, sous Exv et O_N ; H4_S sous O_D ; non-H4_S sous Exb, Dép et Lim_BM ; H4_I et H2_s ensemble, sous Cm ; non-H4_P et H2_s ensemble, sous Cb ; H4_V sous Bdep ; non-H4_V sous Bsc ; H4_P, non-H4_I sous Nht et Préc_f ; H4_F sous Has, sous Fdep ; AG, sous Exm. H4_S et O_D ensemble équivalent à `¬G`, sans autre prémisse : T66 (c) est `¬G` récrite. De même : H4_V sous Fnd, O_D et Tdep, ou sous Fnd_f et Tdep ; H4_S sous Lim_Tk et Kdep, ou sous Lim_Tk (ou Lim_Tp), Nht et Pt ; H4_F sous Nht et Pt, ou sous Nht, Préc_f et Lim_F1c ; HM_V sous Mdep ; O_D sous H4_V, Fnd et Tdep ; Nht sous H4_P et Préc_f ; Dép dans `r` sous ID ; Dép et non-H3_K ensemble, sous Exv et Lim_Tk. Liste des routes de T66, non close.
- **« Équivaut à `G` sous `Γ` »** : Dép_F, sous Exv et O_F ; SG, sous Exm. Dép_F, sous Exv, O_N et Var_f ; O_F′, sous Exv et Dép_F.
- **« Équivaut à Pr dans `r` »**, sans rien admettre de plus : Bdep et Bsc, ensemble, dans `r`.
- **La même, vers un être nécessaire bon** : `¬`Bdep équivaut à GB_V sous le lot. **Vers un être nécessaire non bon** : Bdep, O_D, sous `G`, entraînent GN_V, GN_S.
- **Redites, si l'on admet aussi d'autres prémisses** : Bdep, Bsc, Or_B, Or_M, Fnd, `¬`Bdep. Ce ne sont pas des équivalences à la lettre ; T71 donne les prémisses de chaque sens. Elles frappent les camps qui les emploient, des deux côtés.

Les routes de T66 (a) à (h) ont chacune une prémisse au moins que leur conclusion rend vraie ; (i) et (l) n'en ont aucune ; (j), (k), (m) à (p) en ont une au moins.

**Ce que valent ces prémisses.** Texte des verdicts définitifs, partie 2 :

> Chaque camp a des routes dont une prémisse est vraie si leur conclusion l'est : d'un côté Dép, O_D, Var_d, AG, et tout énoncé qui commence par « tout être nécessaire » ou « aucun être nécessaire », ou par « s'il existe un être nécessaire », comme H4_L, non-H4_L, Nht, non-H3_K, H2_s ; de l'autre Dép_F, SG. Ce n'est pas une faute : toute route peut s'écrire ainsi. C'est une charge : qui conclut par une telle prémisse lui doit un appui pris ailleurs que dans sa conclusion. Hors T66 (i) et (l), qui donnent Pr, toutes les routes trouvées en M5 vers `¬G` ont une telle prémisse.
>
> `¬G` rend vraies Dép et O_D ensemble ; `G`, Dép_F et O_F′ ensemble. Avec O_F à la place d'O_F′, `G` ne rend vraie que la première : la différence vient de la condition, que O_F′ porte et que O_F ne porte pas. O_F′, plus faible, suffit à la même route.
>
> Toute route vers `G` a une prémisse fausse dans la situation unique et vide, parce que `G` affirme une existence. Toute route vers `¬G` a une prémisse fausse dans le modèle 1, parce que `¬G` y est fausse. L'existence demandée vers `G` peut n'être que E1, déjà établie. Rien de cela ne donne un appui à un camp, ni ne montre que les charges sont égales.

**Pour les deux camps** : nier un énoncé que `¬G` rend vrai à vide, c'est affirmer `G` ; nier un énoncé que `G` rend vrai, c'est affirmer `¬G`. Le nombre de lignes de chaque table ne mesure rien.

### D. Routes démontrées vers les autres cibles

| Cible | Prémisses | Résultat | Mention |
|---|---|---|---|
| un être nécessaire est bon dans `r` (GB_V) | Exb, Or_B, L7 | T67 (a) | Or_B : T71 (d) |
| un être nécessaire est mauvais dans `r` (GM_V) | Exm, Or_M, L7 | T67 (a) | Or_M : T71 (d) |
| GB_V ; GM_V | Exb, Pr_cB, Or_B, Pc partout, (b), choix successifs, Pn_i ; en mal, Exm, Pr_cM, Or_M | T65 (e) | sans Pr_c |
| Plur | les deux premières lignes, Lim_BM dans `r` | T67 (b) | |
| GB_V ; GM_V | `¬`Bdep ; `¬`Mdep ; avec le lot | T65 (c) | équivaut à la conclusion sous le lot |
| GB_V | `G`, Bsc | T67 (g) | |
| GB_S | Exb, Fnd, O_F, Lim_BM dans `r` | T67 (c) | |
| GP_K | Exv, Fnd, O_F, Lim_Tk | T67 (c) | |
| GB_P | `G`, H2_s, Cb | T67 (f) | |
| GB_I | `G`, Nht, Préc_f | T67 (e) | |
| GN_V ; GN_S | `G`, et Bdep ; `G`, et O_D | T67 (d) | O_D vraie si `¬G` |
| GN_V | `G`, Fnd, O_D, Tdep | T66 (j), T68 | |
| GN_P | `G`, Nht, Préc_f | T67 (e) | |
| GN_I | `G`, H2_u, Cm | T67 (f) | |
| un être nécessaire a un effet mauvais | `G`, H2_s, Cm | T67 (f) | |
| GN_F | `G`, non-H3_F | T67 (h) | non-H3_F vraie si `¬G` |
| GN_S | `G`, non-H3_K, Lim_Tk | T67 (i) | non-H3_K vraie si `¬G` |

## Les limites sorties des définitions

Comme en M4-10 (b). Refuser une limite, ici, n'est contredit par rien : pour chacune, le modèle écrit en est témoin.

**Lim_BM.** Dans toute situation, rien n'est à la fois bon et mauvais. **Si tu la nies**, une même chose est les deux. Aucune contradiction : modèle 1, `Bon(a)`, `Mauvais(a)`. Coût épistémique : dire en quoi une chose est bonne et en quoi elle est mauvaise, ce que D38 ne permet pas. **Accepter coûte aussi** : une chose bonne sous un rapport et mauvaise sous un autre n'est pas décrite. Camp : `¬G`, avec Dép, Var_d et Bsc, et à T66 (c′) ; employée aussi par les routes vers Plur et GB_S.

**Lim_Be, Lim_Me.** Ce qui est bon (mauvais) dans une situation y existe. **Si tu les nies**, une chose absente est bonne, comme on le dit d'un bien à venir. Aucune contradiction : `{a} / ∅`, `Bon(a)` dans `s2`. Coût métaphysique : une valeur sans rien qui la porte. **Accepter coûte aussi** : « ce qui manque ici est un bien » ne s'écrit plus avec `Bon` ; et, avec Lim_Be, viser un bien et le manquer n'est pas être bon au sens F. Camp : Lim_Be, `¬G`, avec Dép, O_D et H4_F ; Lim_Me, aucun trouvé.

**Lim_Te.** Dans toute situation, celui à l'attitude de qui une valeur tient y existe. **Si tu la nies**, une valeur tient à l'attitude de ce qui n'existe à aucun instant, par exemple un personnage de fiction. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, u)`, `u` hors de tout domaine. Coût métaphysique : l'attitude de personne. **Accepter coûte aussi** : rien trouvé ; un mort, sous D8 (a), existe dans la situation et peut encore être un sujet (à relire si D8 passe à (b)). Camp : aucun ; Fnd et Dép disent déjà que le sujet existe, et sans cette clause c'est elle qu'il faudrait joindre à T65 (a).

**Lim_Tv.** `Tient(y, x)` suppose que `y` a une valeur. **Si tu la nies**, le mot s'applique sans objet. Aucune contradiction : modèle 1, `Tient(a, a)`. Coût épistémique : le mot perd son sens d'usage. **Accepter coûte aussi** : rien trouvé. Camp : aucun.

**Lim_Tk.** Celui à l'attitude de qui une valeur tient connaît quelque chose, dans cette situation. **Si tu la nies**, une valeur tient à une attitude aveugle. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`, sans connaissance. Coût épistémique : dire ce qu'est approuver sans rien connaître. **Accepter coûte aussi** : une tendance sans connaissance ne peut plus fonder de valeur ; et elle lie « bon », au sens S, à « personnel », au sens K. Camp : `¬G`, avec H4_S et Kdep, avec H4_S, Nht et Pt, ou avec Exv, Dép et non-H3_K ; route vers GP_K.

**Lim_Tp.** Celui à l'attitude de qui une valeur tient connaît, choisit ou vise, dans cette situation. Provenance : nécessitariste, débat de M5 ; il l'assume seule, sans Lim_Tk. Entraînée par Lim_Tk ; plus faible qu'elle, elle ne la remplace pas (M5-11, provisoire). Elle suffit à tirer O_D et non-H4_S des trois thèses non-H3_K, non-H3_C et non-H3_F prises ensemble. **Avec Lim_Tp seule**, T66 (h) par Kdep et T66 (n) tombent : contre-modèle du sceptique, modèle 1, `Bon(a)`, `Tient(a, a)`, `Vise(a, a, a)`, sans connaissance. **Refus** : comme Lim_Tk ; une valeur tient à une attitude qui ne s'accompagne de rien de tel. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`. Coût épistémique : dire ce qu'est approuver sans rien connaître, ni choisir, ni viser. **Accepter coûte aussi** : une tendance sans connaissance, ni choix, ni fin ne peut plus fonder de valeur ; et elle lie « bon », au sens S, à « personnel », en l'un des sens K, C ou F. Camp : `¬G`, avec H4_S, Nht et Pt ; ou avec Exv, Dép et les trois thèses non-H3.

## Qu'il y ait une valeur

**Exv, Exb, Exm.** Dans `r`, une chose a une valeur ; est bonne ; est mauvaise. Exb entraîne Exv ; Exm aussi. **Si tu les nies**, rien n'est bon, rien n'est mauvais. Aucune contradiction : modèles 1 et 2, sans valeur. Contradiction performative : non démontrée. Nier, c'est affirmer, et l'on peut dire qu'affirmer vise le vrai ; mais que viser le vrai soit tenir le vrai pour *bon* au sens de D38 est une prémisse de plus. Coût existentiel : d'aucun acte, quel qu'il soit, on ne pourrait dire qu'il est mauvais. Il ne prouve rien (contrainte 3). Coût épistémique : dire ce que font les jugements de valeur s'ils ne décrivent rien. **Accepter coûte aussi** : un fait de plus, que le socle ne contient pas et dont aucune observation enregistrée n'est le constat (lecture de travail M5-8). Camp : les deux ; Exb a de plus T66 (c′) et T65 (e), une route vers `G`.

**Cb, Cm.** Dans `r`, un contingent est bon ; est mauvais. **Si tu les nies**, seules des choses inévitables ont une valeur, ou aucune. Aucune contradiction : modèle 1, `Bon(a)`. Coût existentiel : celui d'Exb, d'Exm. **Accepter coûte aussi** : comme Exv, et un contingent en plus. Camp : les deux (table B) ; `¬G` aussi en A, où la valeur ne travaille pas.

**Uval.** Dans toute situation, toute chose qui existe a une valeur. Provenance : sceptique. **Si tu la nies**, une chose existe et n'est ni bonne ni mauvaise. Aucune contradiction : modèle 1. Coût : aucun trouvé. **Accepter coûte aussi** : rien n'est neutre, et Exv devient E1. Camp : `¬G`, avec Bdep et Mdep.

**Act.** Tout acte est une chose (D8) : il existe là où il a lieu, et `Bon` ou `Mauvais` peut se dire de lui. Provenance : naturaliste. Établie pour les enregistrements (Ac), et, sous réserve, pour un acte observé. **Si tu la nies**, tu dis bons ou mauvais ceux qui agissent, non ce qu'ils font. Coût épistémique : « cet acte est mauvais » ne s'écrit plus avec D38. **Accepter coûte aussi** : le cas le plus ordinaire, un acte, demande la prémisse que les actes sont des choses. Camp : aucun trouvé. Ce n'est pas une route.

**Priv_d.** D43 : est mauvais ce qui manque d'un bien qui lui est dû. Provenance : moraliste. « Dû » est un terme de plus, non défini. **Si tu la refuses**, « mauvais » reste premier (D38), ou se dit de tout manque (Priv). Non encodée ; aucun résultat ne l'emploie. Camp : non cherché.

## D'où vient la valeur

**Fnd.** Dans toute situation, toute chose qui a une valeur la tient de l'attitude d'une chose qui y existe. **Si tu la nies**, il y a une situation où une chose est bonne ou mauvaise sans que cela tienne à l'attitude de quoi que ce soit qui y existe. On peut l'approuver ; ce n'est pas ce qui la rend bonne. Sa valeur peut tenir à autre chose qu'une attitude, ou à rien. Aucune contradiction : modèle 1, `Bon(a)`, sans `Tient`. Coût épistémique : dire à quoi. Coût métaphysique dans le second cas seulement : un fait de valeur que rien n'explique. M1 laisse ouverte l'existence sans raison ; elle ne dit rien d'une valeur sans explication. **Accepter coûte aussi** : la valeur n'est jamais indépendante de toute attitude, O_T est exclue dès qu'il y a une valeur (T69) ; et ce qui fait la valeur de l'attitude elle-même reste à dire. Camp : les deux (table B).

**Fnd_f.** Dans toute situation, toute chose qui a une valeur la tient de l'attitude d'une chose non nécessaire qui y existe. Provenance : naturaliste. Entraîne Fnd ; avec Exv, contredit O_F ; ne donne pas `¬G` seule : 𝔑, `Bon(c)`, `Tient(c, c)`. **Si tu la nies**, une valeur ne tient à aucun sujet non nécessaire. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : celui de Fnd, ou une valeur faite par un être nécessaire. **Accepter coûte aussi** : là où aucun sujet non nécessaire n'existe, rien n'est bon ni mauvais ; et si l'attitude varie (Var_f), ce qui est mauvais aurait pu ne pas l'être. Camp : `¬G`, avec H4_V et Tdep.

**Dép.** Dans toute situation, s'il existe un être nécessaire, toute chose qui a une valeur la tient de l'attitude d'un être nécessaire. **Si tu la nies**, un être nécessaire existe et une valeur ne tient pas à son attitude. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : une valeur ne tient pas à l'attitude d'un être nécessaire ; elle peut venir de lui autrement, ou ne pas venir de lui. H2 n'en est pas touchée, elle parle de ce qui existe. **Accepter coûte aussi** : si `G`, rien n'est indépendant de lui en valeur, O_D est fausse dès qu'il y a une valeur. Camp : `¬G`, avec O_D et Exv. Entraînée par `¬G`.

**Dép_F.** Dans `r`, s'il n'existe aucun être nécessaire, toute chose qui a une valeur la tient de l'attitude d'une chose non nécessaire qui y existe. Provenance : théiste et sceptique. **Si tu la nies**, tu affirmes `¬G`, et une valeur qui ne tient à l'attitude de rien qui existe. Aucune contradiction : modèle 2, `Bon(a)`. Coût : celui du refus de Fnd. **Accepter coûte aussi** : une raison est due pour laquelle la valeur demanderait une attitude *seulement s'il n'existe pas* d'être nécessaire ; personne n'en a proposé, ni pour la condition contraire dans Dép. Entraînée par Fnd dans `r`, non l'inverse : modèle 1, `Bon(a)`. Camp : `G`, avec O_F, ou O_T, et Exv. Entraînée par `G`.

**Dép°.** Dans toute situation, s'il existe un être nécessaire, toute chose qui a une valeur la tient de l'attitude d'une chose qui y existe. C'est Fnd sous condition : le refus est celui de Fnd, et ce qui change est que le nier affirme de plus `G`. Plus faible que Dép. **Si tu la nies**, un être nécessaire existe et, dans une situation, une chose a une valeur qui ne tient à l'attitude de rien qui y existe. Aucune contradiction : modèle 1, `Bon(a)`, `Tient` vide. Coût : celui du refus de Fnd, épistémique, et métaphysique si cette valeur ne tient à rien. **Accepter coûte aussi** : si `G`, le coût d'accepter Fnd ; une raison est due pour laquelle la valeur demanderait une attitude *seulement s'il existe* un être nécessaire. Camp : `¬G`, avec Exv et O_T ; hors compte. Entraînée par `¬G`.

**Fnd et Dép ne sont pas la même thèse.** Sous `¬G`, Dép est vraie à vide et Fnd peut être fausse. Sous `G`, Dép entraîne Fnd, et Fnd n'entraîne pas Dép : 𝔑, `Bon(c)`, `Tient(c, c)`.

**Tdep.** Dans toute situation, si la valeur de `y` tient à l'attitude d'une autre chose `x`, `x` est cause de `y`. **Si tu la nies**, on peut donner de la valeur à ce qu'on n'a pas produit. Aucune contradiction : `{a, b}`, sans cause, `Bon(a)`, `Tient(a, b)`. Coût : aucun trouvé. **Accepter coûte aussi** : la valeur d'un être nécessaire ne tient alors qu'à sa propre attitude, ou à aucune (T68) ; et un contingent ne donne de valeur qu'à ses effets, ou à lui-même. Camp : `¬G`, avec H4_V, Fnd et O_D ; ou avec H4_V et Fnd_f.

## Lectures d'« objectif », prises comme thèses

**O_T.** D40. **Si tu la nies**, une valeur au moins tient à une attitude. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`. Coût existentiel : une valeur que quelqu'un fait. **Accepter coûte aussi** : le refus de Fnd dès qu'il y a une valeur. Camp : les deux (table B).

**O_F.** D40. **Si tu la nies**, une chose a sa valeur de l'attitude d'une chose non nécessaire : une valeur au moins tient à l'attitude d'un être non nécessaire. Aucune contradiction : `{a} / ∅`, `Bon(a)`, `Tient(a, a)`. Coût métaphysique : si cette attitude avait été autre, cette chose pouvait ne pas être bonne, à moins que cette attitude ne puisse varier (refus de Var_f). Qui l'étend à *toute* valeur ajoute un coût existentiel : le pire, approuvé, serait bon. Il ne prouve rien. **Accepter coûte aussi** : nos accords, nos goûts et nos promesses ne donnent de valeur à rien, même en partie ; et de « nos accords n'y changent rien » à O_F, il y a une prémisse. Camp : les deux (table B).

**O_F′.** S'il n'existe aucun être nécessaire, aucune chose de `r` ne tient sa valeur de l'attitude d'une chose non nécessaire. C'est O_F sous condition, dans `r` : le refus est celui de O_F, et ce qui change est que le nier affirme de plus `¬G`. **Si tu la nies**, aucun être nécessaire n'existe et une valeur tient à l'attitude d'une chose de `r`. Aucune contradiction : modèle 2, `Bon(a)`, `Tient(a, a)`. Coût : celui du refus de O_F, métaphysique, et existentiel pour qui l'étend à toute valeur. **Accepter coûte aussi** : si `¬G`, le coût d'accepter O_F, dans `r` ; une raison est due pour laquelle une attitude non nécessaire ne donnerait rien *seulement s'il n'existe pas* d'être nécessaire. Camp : `G`, avec Exv et Dép_F ; hors compte. Entraînée par `G`.

**O_D.** D40. **Si tu la nies**, un être nécessaire existe et une valeur au moins tient à son attitude. Aucune contradiction : modèle 1, `Bon(a)`, `Tient(a, a)`. Coût métaphysique : si cette attitude avait été autre, cette chose pouvait ne pas être bonne, à moins que cette attitude ne puisse varier (refus de Var_d). Qui l'étend à *toute* valeur ajoute un coût existentiel : le pire, approuvé, serait bon. **Accepter coûte aussi** : si `G`, aucune valeur ne tient à l'attitude d'un être nécessaire, soit qu'il approuve le bien sans le faire, soit qu'il n'ait aucune attitude. Camp : `¬G`, avec Dép et Exv. Entraînée par `¬G`.

**IF ; ID.** Dans `r`, une chose a une valeur qui ne tient à l'attitude d'aucune chose non nécessaire qui existe (ID : d'aucun être nécessaire). Provenance : moraliste. Chacune entraîne Exv ; Exv et O_F donnent IF, Exv et O_D donnent ID. **Si tu les nies**, dans `r`, toute valeur, s'il y en a, tient à l'attitude d'une chose non nécessaire (ID : d'un être nécessaire). Aucune contradiction : modèle 2, sans valeur ; modèle 1 pour ID. Coût existentiel, s'il y a une valeur : le pire, approuvé, serait bon. **Accepter coûte aussi** : le fait qu'il y a une valeur, et la charge de dire à quoi celle-là tient, si ce n'est à une telle attitude. Camp : IF, `G`, avec Fnd ; ID, `¬G`, avec Dép.

**O_N.** D40. **Si tu la nies**, une même chose est bonne dans une situation et non dans une autre où elle existe. Aucune contradiction : `{a} / {a}`, `Bon(a)` dans `r` seul. Coût épistémique : dire ce qui fait la différence ; nul, si une autre différence entre les situations l'accompagne. **Accepter coûte aussi** : aucune chose ne peut devenir, d'une situation à l'autre, meilleure ou pire ; un même homme aurait la même valeur dans toutes ses vies possibles. Camp : les deux, selon ce qu'on y joint.

**O_Nd.** Si un être nécessaire est bon dans une situation, il l'est dans toutes ; de même pour mauvais. Provenance : théiste. Entraînée par O_N et par `¬G` ; la réciproque est fausse : `{g, c} / {g, c}`, `g → c` dans les deux, `Bon(g)` partout, `Bon(c)` dans `r` seul. **Si tu la nies**, tu affirmes un être nécessaire dont la valeur varie. Aucune contradiction : `{a} / {a}`, `Bon(a)` dans `r` seul. Coût épistémique : celui du refus de O_N, pour lui seul. **Accepter coûte aussi** : la valeur d'un être nécessaire serait de sa nature, ce que D2 ne dit pas. Camp : aucun trouvé ; elle suffit à T62 (d).

**Var_f ; Var_d.** Dans toute situation, si la valeur de `y` tient à l'attitude d'une chose non nécessaire (Var_d : d'un être nécessaire), il y a une situation où `y` existe et n'a pas la même valeur. **Si tu les nies**, une valeur tient à une attitude, et la chose a la même valeur partout où elle existe, peut-être parce qu'elle n'existe qu'ici. Aucune contradiction : `{a} / ∅` (Var_d : modèle 1), `Bon(a)`, `Tient(a, a)`. Coût métaphysique : une attitude qui ne pouvait pas varier ; pour un être nécessaire, c'est ce que soutient qui dit sa bonté de sa nature. **Accepter coûte aussi** : toute valeur qui tient à une attitude aurait pu être autre, y compris le pire. Sous O_N, Var_f équivaut à O_F, et Var_d à O_D, à portée égale : dans `r`, ou dans toute situation (T60 (c)). Camp : Var_f, `G` ; Var_d, `¬G`. Var_d est entraînée par `¬G`.

## La valeur et la cause

**Bdep ; Mdep.** Dans toute situation, ce qui y existe et y est bon (mauvais) a une cause. **Si tu les nies**, une chose bonne (mauvaise) est sans cause. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : une valeur que rien n'a produite avec la chose. **Accepter coûte aussi** : aucun être nécessaire n'est bon (T67 (d)), sans qu'on ait dit pourquoi la valeur demanderait une cause. Camp : `¬G`, Bdep avec H4_V, ou avec Bsc ; Mdep avec HM_V ; les deux avec Uval. `¬`Bdep et `¬`Mdep, `G`.

**Bsc.** Dans toute situation, ce qui y existe sans cause y est bon. Miroir de Bdep : l'une dit bon ce qui est causé seulement, l'autre dit bon tout ce qui ne l'est pas. Prend `Bon` au même sens pour une chose et pour un être nécessaire, comme Bdep, Or_B et Or_M ; qui les emploie le dit. **Si tu la nies**, une chose sans cause est neutre ou mauvaise. Aucune contradiction : modèle 1. Coût : aucun trouvé. **Accepter coûte aussi** : la valeur est donnée avec l'absence de cause, sans raison dite ; un fait brut contingent serait bon par cela seul. C'est la prémisse que glisse tout passage de « il existe par soi » à « il est bon ». Camp : `¬G`, avec non-H4_V, ou avec Bdep ; route vers GB_V, avec `G`.

**Or_B ; Or_M.** Dans `r`, toute chose bonne (mauvaise) qui a une cause est reliée, par une suite finie de causes, d'un pas au moins, à une chose bonne (mauvaise). **Si tu les nies**, un bien est né de ce qui n'est pas bon. Aucune contradiction : `{a, b}`, `b → a`, `Bon(a)`. Coût épistémique : dire d'où vient alors la valeur. **Accepter coûte aussi** : la même règle vaut pour le mal, et un être nécessaire serait mauvais dès qu'une chose l'est, si L7 (T67 (a)) ; qui prend Or_B et refuse Or_M doit une différence entre les deux. Camp : `G`, avec les prémisses de T65 (e).

**Pr_cB ; Pr_cM.** Dans `r`, tout contingent bon (mauvais) a une cause. Provenance : sceptique. Entraînées par Pr_c ; Pr_cB l'est aussi par Bdep dans `r`. **Si tu les nies**, un contingent bon (mauvais) existe sans cause. Aucune contradiction : modèle 2, `Bon(a)`. Coût métaphysique : celui du refus de Pr_c, pour une chose qui a une valeur. **Accepter coûte aussi** : dire pourquoi un bien demanderait une cause, si une chose neutre n'en demande pas ; sinon, c'est Pr_c. Camp : `G`, avec Exb (Exm), Or_B (Or_M), Pc partout, (b), choix successifs, Pn_i.

**Fnd_c ; O_Fc ; Dép_c ; O_Dc.** Les formes sans attitude de Fnd, O_F, Dép et O_D, dans `r` : « a pour cause, directe ou non » à la place de « tient à l'attitude de ». Ce ne sont pas des variantes d'écriture : ce que dit l'énoncé change, et le refus aussi. Hors compte.

**Fnd_c.** Dans `r`, toute chose qui a une valeur a une cause, directe ou non, qui existe. **Si tu la nies**, une chose bonne ou mauvaise n'a, dans `r`, aucune cause qui existe. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique : une valeur portée par une chose que rien d'existant n'a produite. **Accepter coûte aussi** : un être nécessaire, sans cause, n'est alors ni bon ni mauvais dans `r` ; et il faut dire pourquoi la valeur demanderait une cause. Camp : `G`, avec Exv et O_Fc.

**O_Fc.** Dans `r`, aucune chose qui a une valeur n'a pour cause, directe ou non, une chose non nécessaire. **Si tu la nies**, une chose bonne ou mauvaise a parmi ses causes une chose non nécessaire. Aucune contradiction : `{a, b} / ∅`, `b → a`, `Bon(a)`. Coût : aucun trouvé. **Accepter coûte aussi** : rien de ce qu'une chose non nécessaire a produit, même de loin, n'est bon ni mauvais dans `r` (coût métaphysique). Camp : `G`, avec Exv et Fnd_c.

**Dép_c.** Dans `r`, s'il existe un être nécessaire, toute chose qui a une valeur en a un pour cause, directe ou non. **Si tu la nies**, un être nécessaire existe et une chose bonne ou mauvaise n'en a aucun parmi ses causes : tu affirmes `G`. Aucune contradiction : modèle 1, `Bon(a)`. Coût métaphysique, si la chose n'est pas elle-même nécessaire : un bien ou un mal qui ne descend d'aucun être nécessaire, alors qu'il en existe un. **Accepter coûte aussi** : si `G`, un être nécessaire, sans cause, n'est ni bon ni mauvais dans `r`, et tout mal a un être nécessaire parmi ses causes (coût métaphysique). Camp : `¬G`, avec Exv et O_Dc. Entraînée par `¬G`.

**O_Dc.** Dans `r`, aucune chose qui a une valeur n'a pour cause, directe ou non, un être nécessaire. **Si tu la nies**, une chose bonne ou mauvaise a un être nécessaire parmi ses causes : tu affirmes `G`. Aucune contradiction : 𝔑, `Bon(c)`. Coût : aucun trouvé. **Accepter coûte aussi** : si `G`, rien de ce qu'un être nécessaire a produit, même de loin, n'est bon ni mauvais dans `r` (coût métaphysique). Camp : `¬G`, avec Exv et Dép_c. Entraînée par `¬G`.

## Le mal et l'être nécessaire

**SG.** Dans `r`, si aucun être nécessaire n'existe, rien de ce qui existe n'est mauvais. **AG.** Dans `r`, si un être nécessaire existe, rien de ce qui existe n'est mauvais. Provenance : moraliste. Toute la charge est dans le « si ».

- **Si tu nies SG**, aucun être nécessaire n'existe et une chose est mauvaise : tu affirmes `¬G` et Exm. Aucune contradiction : modèle 2, `Mauvais(a)`.
- **Si tu nies AG**, un être nécessaire existe et une chose est mauvaise : tu affirmes `G` et Exm. Aucune contradiction : 𝔑, `Mauvais(c)`.
- Coût : dans les deux cas, un mal dont on ne dit pas d'où il vient, ou pourquoi il est laissé ; « je ne vois pas » n'est pas un appui (contrainte 7).
- **Accepter coûte aussi** : dire ce qui, dans l'absence ou la présence d'un être nécessaire, exclut le mal. Fnd et O_F dans `r` donnent SG ; Dép et O_D donnent AG ; aucune réciproque.
- Camp : SG, `G`, avec Exm ; AG, `¬G`, avec Exm. SG est entraînée par `G`, AG par `¬G`.

## H4 et sa contraire

**H4_L.** Tout être nécessaire est Bon_L. **Si tu la nies**, un être nécessaire existe et n'est pas Bon_L : tu affirmes `G`. Aucune contradiction : modèle 1, pour V, P, F, S, C ; 𝔑, `Mauvais(c)`, pour I. Coût métaphysique : un être nécessaire, l'un au moins, ne le serait pas ; le nier demande un appui. Coût existentiel, selon la lecture : V, un être nécessaire neutre ou mauvais ; I, un être nécessaire cause d'un mal ; P, un être nécessaire dont aucun bien ne descend ; F, un être nécessaire qui ne vise rien, ou vise autre chose qu'un bien ; S, un être nécessaire dont l'attitude ne rend rien bon ; C, un être nécessaire qui ne choisit rien, ou choisit autre chose qu'un bien. **Accepter coûte aussi** : pour V, d'où le sait-on, le bien n'étant pas dans D2 ; pour I, si `G`, le refus de H2_s dès qu'un contingent est mauvais ; pour P, F et C, qu'il agisse ; pour S, si `G`, le refus de O_D. Camp : `¬G`, selon la lecture (tables A et B). Entraînée par `¬G`.

**non-H4_L.** Aucun être nécessaire n'est Bon_L. **Si tu la nies**, un être nécessaire bon existe : tu affirmes `G`. Aucune contradiction : modèle 1, `Bon(a)`, pour V. Coût métaphysique : un être nécessaire, l'un au moins, serait bon ; le nier demande un appui. **Accepter coûte aussi** : dire laquelle des thèses on soutient, « mauvais » ou « sans valeur », ou dire qu'on ne le dit pas (D42) ; « H4 n'est pas démontrée » ne donne pas non-H4. Camp : `¬G`, selon la lecture. Entraînée par `¬G`.

**HM_V.** Tout être nécessaire est mauvais, dans une situation au moins. C'est H4_V, « mauvais » pour « bon ». Provenance : sceptique. **Si tu la nies**, un être nécessaire existe et n'est mauvais dans aucune situation : tu affirmes `G`. Aucune contradiction : modèle 1. Coût métaphysique : un être nécessaire bon ou neutre, ce qui demande un appui. **Accepter coûte aussi** : dire d'où on le sait, comme pour H4_V. Camp : `¬G`, avec Mdep. Entraînée par `¬G`.
