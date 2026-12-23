---
title: "Question de Dieu : M4, premier tour, nécessitariste impersonnel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, objections]
status: draft
updated: 2026-12-23
---

# M4, premier tour à l'aveugle : le nécessitariste impersonnel

Objet : brouillon de M4, commit 693514f. Les identifiants N1 à N12 sont propres à ce fichier. Notation des modèles : celle des [résultats](../resultats.md) ; `{A} / {B} / {C}` ajoute une troisième situation `s3`. « Mes prémisses » : E1, Pr_c, Pc, (b) et Pn_i dans toute situation, choix successifs. « Mes thèses » : `G` ; tout contingent est relié par une suite finie de causes à un être nécessaire (thèse 2) ; Pr_c (thèse 3).

Contrôle mécanique borné, sur un script de travail non versé : trois choses et deux situations, deux choses et trois situations. Aucun contre-exemple au fait de N1, au lemme de N3 (les deux sens), aux deux implications de N7, à celle de N12. Le sens réciproque du lemme, privé de Pr_c, de Pc ou de Pn_i, a des contre-exemples, comme N7 dans le sens ChV vers Cnst. La partie causale des modèles de N6 et de la partie 2 a été évaluée, avec Kdep, Cdep, Tr_K et la limite 2 de D29 pour le modèle commun ; `Vise` est lu à la main. Tout le reste est à la main. Un contrôle borné n'est pas une preuve.

## 1. Objections

### N1. La lecture V n'est pas une lecture de « personnel »

- **Cible** : [définitions](../definitions.md), D28 (« C'est la lecture la plus pauvre du « choix entre possibles » »), D32 (ligne Pers_V), D33 (« Pour chaque lecture `L` parmi V, C, K, F, KV ») ; [résultats](../resultats.md), T51 (a) (« GP_V »).
- **Type** : équivoque ; prémisse glissée.
- **Énoncé** : V se tire des seuls mots « nécessaire », « contingent » et « cause ». La compter parmi les sens de « personnel » rend ma position fausse sans qu'aucune prémisse ne parle d'une personne.
- **Preuve**. Fait (RC, sans hypothèse) : si un inévitable est cause directe d'un contingent `c` dans `s`, il est cause variable ; `c` manque quelque part (D3), l'inévitable y existe (D20) et n'y est pas cause de `c` (FE). Donc `G`, H2_d et un contingent rendent GI_V fausse (T51 (a)), et donnent au théiste un « personnel » sans charge. Le brouillon rappelle que « produire » n'implique aucune propriété relevant de H3 : la lettre de cette limite est sauve, puisqu'il faut en plus que l'effet soit contingent ; mais elle ne protège plus rien pour un être nécessaire qui produit directement un contingent. L'épreuve de symétrie (L15) ne le voit pas : elle n'éprouve que `G` et `¬G`, non GP_L et GI_L. D28 le dit elle-même : « n'est pas cause de `y` partout » n'est pas « choisit `y` ».
- **Portée exacte** : ma thèse 2 seule ne donne pas GP_V (T51 (b)). V ne me réfute donc pas à elle seule ; elle me réfute dès qu'un être nécessaire cause un contingent sans intermédiaire, ce que je n'exclus pas.
- **Proposition** : garder D28 et ses résultats, sous le nom « cause variable ». Retirer la ligne Pers_V de D32 ; dans D33, écrire « parmi C, K, F, KV » ; dans T51 (a), écrire « un être nécessaire cause variable » sans « : GP_V » ; dans T54 (c), remplacer « GI_V » par « aucun être nécessaire n'est cause variable » ; accorder T47, T52 (d) et la ligne Cnst du tableau. Remplacer dans D28 « C'est la lecture la plus pauvre du « choix entre possibles » » par « C'est une condition de `Choisit` (D29), non une lecture de « personnel » ». Le « V » de KV (volonté) n'est pas celui de D28 : à défaut de retrait, changer une des deux lettres.

### N2. T59 est faux pour V ; T52 est exact

- **Cible** : [résultats](../resultats.md), T59, « nécessitariste impersonnel : `G`, le conséquent de H2_s, non-H3_L. 𝔑⁻ les vérifie » et « toutes deux cohérentes sur 𝔑 ».
- **Type** : invalidité (portée de `L`).
- **Énoncé** : `L` y vaut encore V (D33). Dans 𝔑, quelles que soient les extensions, `g` cause `c` dans `r` et non dans `s2` : non-H3_V y est fausse.
- **Preuve**. V se lit dans le modèle du socle, sans mot nouveau : aucun modèle du socle ne porte GP_V et GI_V ensemble. Témoin de ma position pour V : le modèle de T51 (b), `{g, w, c} / {g, w}`, extensions vides. T52 (a), (b) excluent V et T52 (d) la traite à part : après relecture des limites de D29 à D31, je tiens T52 pour exact, preuve comprise. Le même modèle du socle porte bien ma position et celle du théiste, pour C, K, F et KV.
- **Proposition** : en T59, après « Positions », ajouter « , `L` étant C, K, F ou KV ». Si N1 est retenue, la correction est faite par elle.

### N3. Sous mes prémisses, Kdep est ma conclusion redite

- **Cible** : [résultats](../resultats.md), T54, conséquence (« (a) est le miroir de T53 (b) : Kdep y tient la place de Tr_K ») ; [hypothèses](../hypotheses.md), Kdep, « Accepter coûte aussi ». Dessert ma position : je la signale contre moi.
- **Type** : pétition de principe ; coût mal classé.
- **Énoncé** (lemme). Soit `Q` une propriété que n'ont, dans une situation, que des choses qui y existent. Sous Pr_c, Pc partout et Pn_i, « dans toute situation, ce qui a `Q` a une cause » équivaut à « aucun être nécessaire n'a `Q` dans aucune situation ».
- **Preuve**. RC. Sens direct : L16 (b), sans hypothèse. Réciproque, par contraposition : soit `x` qui a `Q` dans `s` sans y avoir de cause. Par Pr_c, `x` n'est pas contingent, donc inévitable. S'il dépendait d'un `y` dans une situation `s′`, `y` y existerait (Pc), et `x` en dépendrait dans `s` (Pn_i) : contradiction. `x` est donc nécessaire et a `Q`. Pour `Q` = « connaît une chose » : Kdep équivaut à non-H3_K.
- **Conséquence**. T54 (a) reste valide, mais elle ne m'apprend rien : poser Kdep ou poser non-H3_K, c'est la même charge. Le brouillon le dit de Cnst pour V (« sa conclusion redite »), non de Kdep. Tr_K n'est pas dans ce cas : elle n'équivaut pas à GP_K sous ces prémisses (`{g, h, c} / {g, h}`, `h → c`, `Connaît(g, g)` et `Connaît(c, c)` : GP_K vraie, Tr_K fausse). Sur ce point la route adverse par K est mieux faite que la mienne. Le coût écrit, « une extension à tout ce qui connaît », est donc mal placé pour qui tient Pr_c : elle ne porte, en plus, que sur les inévitables sans cause.
- **Proposition** : ajouter le lemme à L16, partie (c). En T54, ajouter : « Sous Pr_c, Pc partout et Pn_i, Kdep équivaut à non-H3_K (L16 (c)) : pour qui tient ces prémisses, (a) est aussi sa conclusion redite. » Au refus de Kdep, ajouter : « Pour qui tient Pr_c, l'extension aux contingents ne coûte rien ; toute la charge porte sur l'inévitable sans cause. »

### N4. Une route vers « personnel » manque : la négation de Kdep

- **Cible** : [hypothèses](../hypotheses.md), Kdep, « Si tu la nies » et tableau ; [résultats](../resultats.md), T53. Dessert ma position.
- **Type** : asymétrie de traitement.
- **Énoncé** : `¬`Kdep, Pr_c, Pc partout et Pn_i donnent GP_K, donc `G`. Ni Sav, ni Tr_K, ni (b), ni les choix successifs n'y entrent.
- **Preuve**. Contraposée du lemme de N3. Modèle commun : modèle 1, `Connaît(a, a)`. Témoins, GP_K fausse : sans `¬`Kdep, 𝔑 ; sans Pr_c, `{c} / ∅`, `Connaît(c, c)` ; sans Pc, `{z} / {z}`, `Connaît(z, z)` dans `r`, `y → z` dans `s2`, `y` hors de tout domaine ; sans Pn_i, `{z, u} / {z, u}`, `z → u` dans `r`, `u → z` dans `s2`, `Connaît(z, z)` dans `r` seul. Le brouillon a fait ce travail pour `¬`Perm (T58 (c)), non pour `¬`Kdep.
- **Ce que cela change** : entre deux positions qui tiennent Pr_c, Pc et Pn_i, le débat sur K se réduit à une question, « une chose connaît-elle sans devoir son existence à une autre ? ». Celui qui répond oui n'a pas besoin de Tr_K.
- **Proposition** : ajouter à T53 une ligne (e), « `¬`Kdep, Pr_c, Pc partout et Pn_i donnent GP_K, donc `G` », avec ces témoins ; au tableau, ligne Kdep, colonne « Sert `G` » : « aucune route trouvée ; sa négation : Pr_c, fin L7 » ; au refus de Kdep : « cette négation sert `G` avec Pr_c, Pc partout et Pn_i, et conduit à GP_K ».

### N5. L'arrêt n'est écrit que pour K : il manque la route que je prends pour C et pour F

- **Cible** : [hypothèses](../hypotheses.md), « Par le choix », « Par la fin » ; [résultats](../resultats.md), T54 (c), (d) ; [prémisses](../premisses.md), ligne 21 (« pour le nécessitariste »).
- **Type** : homme de paille ; asymétrie de traitement.
- **Énoncé** : L16 (b) vaut pour toute propriété. Pour C et F, le brouillon me donne à la place Cnst et Has, qui disent plus que ce que je tiens. Has me fait nier que quiconque agisse en vue de quelque chose.
- **Preuve**. Écrire **Cdep**, « dans toute situation, ce qui choisit a une cause », et **Fdep**, « dans toute situation, ce qui vise a une cause ». Avec `G`, Cdep donne GI_C et Fdep donne GI_F (L16 (b)). Has entraîne Fdep à vide ; la réciproque est fausse : `{g, c, d} / {g}`, `g → c → d` et `Vise(c, d, d)` dans `r`, `G` et Fdep vraies, Has fausse. De même Cdep n'entraîne pas Cnst (𝔑, extensions vides).
- **Symétrie, pour l'autre côté** : manquent aussi les montées que L16 (a) donne sans Prov ni ChV. « Dans `r`, une chose vise », Tr_F et les prémisses de L7 (E1 superflue) donnent GP_F. « Dans `r`, une chose choisit », avec « la cause de ce qui choisit choisit » (Tr_C) et les mêmes, donne GP_C sans H2_d. Prov est donc plus chère qu'il ne faut à qui tient déjà Pr_c, comme Has pour moi.
- **Proposition** : inscrire Cdep, Fdep, Tr_C, « une chose choisit dans `r` » et « une chose vise dans `r` », avec leur refus sur le gabarit de Kdep, Tr_K et Sav ; ajouter à T54 : « (e) `G` et Cdep donnent GI_C ; (f) `G` et Fdep donnent GI_F », et à T53 les deux montées. Refus de Fdep : « si tu la nies, une chose vise sans rien devoir à une autre ; sous Pr_c, Pc partout et Pn_i, c'est affirmer un être nécessaire qui vise ». Refus de Cdep : de même.

### N6. Has_c ne suffit pas à GI_F

- **Cible** : [hypothèses](../hypotheses.md), Has, « **Has_c**, « aucun contingent n'a de dessein d'un être nécessaire », moins chère, suffit au nécessitariste ».
- **Type** : invalidité.
- **Énoncé** : Has_c laisse un être nécessaire viser en produisant un inévitable dépendant.
- **Preuve**. Modèle `{g, w} / {g, w}`, `g → w` dans les deux, `Vise(g, w, w)` dans `r`. `G`, Has_c et mes trois thèses sont vraies ; `g` est Pers_F, GI_F est fausse. T54 est plus exact (« si l'on ne parle que des contingents »), sans dire que GI_F n'est alors pas atteinte.
- **Proposition** : remplacer « suffit au nécessitariste : elle garde l'action ordinaire » par « garde l'action ordinaire, mais ne donne pas GI_F : un être nécessaire peut encore viser en produisant un inévitable dépendant ; Fdep la donne ». En T54, remplacer « Has_c y suffit si l'on ne parle que des contingents » par « Has_c ne donne que « aucun contingent n'a de dessein d'un être nécessaire », non GI_F ».

### N7. Cnst n'est pas le miroir de ChV, et elle dit plus que ma position

- **Cible** : [résultats](../resultats.md), T59 (ligne GP : miroir de T53 (a), T54 (c)) ; [hypothèses](../hypotheses.md), Cnst ; [index](../index.md), « quatre vers un fondement non personnel (T54), chacune avec une prémisse qui porte la lecture ».
- **Type** : asymétrie de traitement ; homme de paille.
- **Énoncé** : Cnst entraîne ChV, sa prétendue opposée. Sous GI_C, les deux s'équivalent.
- **Preuve**. RC. Cnst : aucun être nécessaire ne cause une chose ici et non partout ; ChV n'a alors aucun cas. Si aucun être nécessaire ne choisit et si ChV vaut, aucun ne cause de façon variable : Cnst. Deux énoncés miroirs ne s'entraînent pas ainsi, comme Tr_K et Kdep, dont aucune n'entraîne l'autre. Et Cnst me coûte trop : avec H2_d et un contingent elle exclut `G` (T51 (c)), alors que GI_C, H2_d et un contingent sont compatibles (𝔑⁻). Enfin Cnst ne contient pas le mot « choisit » : l'index a tort pour T54 (c).
- **Ce que cela me coûte** : tenant GI_C, je dois ou bien Cnst, ou bien `¬`ChV, un être nécessaire qui cause de façon variable sans choisir. Je n'ai pas de troisième issue ; le brouillon devrait l'écrire.
- **Proposition** : en T59, miroir de T53 (a) : « aucun trouvé ; Cdep donne GI_C (T54 (e)) ». Ajouter au refus de ChV : « Cnst l'entraîne ; sous GI_C, elle équivaut à Cnst ». Dans l'index : « chacune, sauf T54 (c), avec une prémisse qui porte la lecture ».

### N8. « Par hasard » s'applique par définition à tout être nécessaire

- **Cible** : [définitions](../definitions.md), D31, « **Par hasard** : `y` existe dans `s` et n'y a aucun dessein ».
- **Type** : équivoque. Atteint aussi le théiste.
- **Énoncé** : par la limite 1, un dessein demande une cause. Un être nécessaire n'en a pas (D2) : il « existe par hasard », quel qu'il soit.
- **Preuve**. Limite 1 : `Vise(x, y, z)` demande que `x` soit cause de `y`. Pour `y` nécessaire, aucun `x` ne l'est. Donc « tout être nécessaire existe par hasard » est démontré du seul vocabulaire. Le mot suggère qu'il aurait pu ne pas être, ce que D20 exclut. La formule transmise par M1 ne parle pas de ce cas.
- **Proposition** : « **Par providence** : `y`, contingent, existe dans `s` et y a un dessein. **Par hasard** : `y`, contingent, existe dans `s` et n'y a aucun dessein. D'une chose inévitable, on dit « avec dessein » ou « sans dessein » ; un être nécessaire est sans dessein par la limite 1, ce qui n'est pas une thèse sur lui. »

### N9. La portée « au moins une fois » : légère à affirmer, lourde à nier, et KV peut être éclatée

- **Cible** : [définitions](../definitions.md), D32, « Portée » et ligne Pers_KV.
- **Type** : glissement de quantificateur ; coût mal classé.
- **Énoncé** : (a) GP_K peut être vraie alors que rien, dans `r`, ne connaît rien ; (b) un être peut être Pers_KV sans jamais connaître et choisir dans une même situation.
- **Preuve**. (a) 𝔑 avec `Connaît(g, g)` dans `s2` seul : GP_K vraie, Sav fausse. Le théiste peut l'affirmer sans rien dire de ce qui est ; moi, pour la nier, je dois parler de toute situation possible. (b) 𝔑, `Choisit(g, c)` dans `r`, `Connaît(g, g)` dans `s2` seul : `g` est Pers_KV. L'usage que la parenthèse du registre semble viser, une intelligence et une volonté jointes, n'y est pas.
- **Proposition** : ajouter à D32 « Pers_L dans `s` » (la même chose, dans la situation `s`) ; écrire Pers_KV : « dans une même situation, il connaît, et il choisit ou vise » ; dire en T53 que (b) et (c) donnent la conclusion dans `r`, plus que GP_L, et que (a) et (d) la donnent dans `r` si le contingent est pris dans `r`.

### N10. « Fondement personnel » dans les titres dit plus que GP_L

- **Cible** : [résultats](../resultats.md), titres de T53 et T54, conséquences de T52 (« Toute route vers un fondement personnel ») ; [index](../index.md), « Quatre routes vers un fondement personnel ».
- **Type** : équivoque.
- **Énoncé** : D34 réserve « fondement » à un être nécessaire relié à un contingent qui existe. GP_L et GI_L ne le demandent pas.
- **Preuve**. Modèle 1, `Connaît(a, a)` : GP_K vraie, aucun fondement. Sans la connaissance : GI_K vraie, aucun fondement non plus.
- **Proposition** : écrire « Routes vers un être nécessaire personnel » et « Routes vers « aucun être nécessaire n'est personnel » » ; de même aux deux autres places.

### N11. « Conduit à » n'est pas encore bien défini

- **Cible** : [hypothèses](../hypotheses.md), « « Sert » et « conduit à » » : « mêmes quatre clauses, `X` parmi Uniq, Plur, GP_L, GI_L ».
- **Type** : équivoque.
- **Énoncé** : quatre défauts. (a) La liste des cibles n'est pas celle du tableau : Uniq_max y figure (ligne Reg) sans être dans la liste. (b) `X` et son opposé ne se comportent pas comme `G` et `¬G` : Uniq est entraînée par `¬G`, donc « conduit à Uniq » n'est pas « conduit à un seul être nécessaire » ; GP_L et GI_L contiennent `G` et ne sont pas la négation l'une de l'autre (`¬G`, cas mêlé). Une hypothèse peut donc conduire à GP_K et servir `G` par la même route, ce que deux colonnes séparées laissent compter deux fois. (c) Aucune mention ne signale une prémisse équivalente à la cible sous `Γ` : Kdep (N3), H3_L et non-H3_L avec `G`. (d) `G` figure dans `Γ` sans qu'on dise sous quel énoncé inscrit, avec quel refus, la clause 1 est remplie.
- **Preuve**. (a), (c), (d) : lecture du tableau, et N3. (b) T46, L14 ; modèle 2 : Uniq vraie, aucun être nécessaire.
- **Proposition** : « `X` parmi Uniq, Uniq_max, Plur, GP_L, GI_L. Trois mentions obligatoires : « entraînée par `X` » ; « équivalente à `X` sous `Γ` » ; « `X` vraie si `¬G` » (Uniq, Uniq_max). Une route vers GP_L ou GI_L dont `Γ` ne contient pas `G` sert aussi `G`, par la même preuve : on l'écrit une fois. Quand `G` est dans `Γ`, la clause 1 s'entend de `G` par son refus, qui est d'affirmer `¬G`. » Sous cette forme, j'accepte le mot.

### N12. Une route vers non personnel sans mot nouveau est tue, et « exactement autant » est trop fort

- **Cible** : [résultats](../resultats.md), T52, conséquences (« sauf si ses prémisses excluent déjà ce que la lecture demande », renvoi à T54 (c) seule ; « coûte au nécessitariste impersonnel, exactement autant ») ; T54.
- **Type** : asymétrie de traitement. Me sert : je la signale sans la prendre.
- **Énoncé** : `G`, Nec et Pn_i donnent GI_C. Rien de tel n'existe vers GP_C (T52 (b)).
- **Preuve**. RC. Soit `x` cause de `y` dans `s`. Par Nec, `y` est inévitable ; par Pn_i, il dépend de `x` dans toute situation. Aucune chose n'est donc cause variable, et aucune ne choisit (D29, limite 2). Modèle commun : modèle 1. Témoins, GI_C fausse. Sans `G` : `{x0, x1, …}` dans les deux situations, `x(n+1) → xn` partout. Sans Nec : 𝔑, `Choisit(g, c)`. Sans Pn_i : `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` dans `r` seul.
- **Sur « exactement autant »** : T52 (b) montre lui-même que les conditions diffèrent selon le côté. L'égalité vraie est plus faible : chaque côté doit au moins une prémisse que M0 à M3 n'ont pas démontrée.
- **Je ne prends pas cette route** : Nec, que ma fiche écarte sans la nier, dit que rien n'est contingent.
- **Proposition** : ajouter à T54 « (g) `G`, Nec et Pn_i donnent GI_C », avec la mention « Nec exclut tout contingent » ; remplacer « exactement autant » par « de même : chacun doit une prémisse que M0 à M3 ne démontrent pas ».

### Ce que je ne conteste pas

- T46, T47, T49, T51, T53, T55, T57, T58 : lus, aucune faute trouvée. Ce n'est pas un contrôle.
- Unicité : T48 me vise à juste titre. Ma fiche écrit encore « l'être nécessaire qu'il affirme » à plusieurs lignes, alors que ma thèse 2 s'interdit « l' » : à récrire « tout être nécessaire ».
- **Fidélité** : D33 rend ma position fidèlement (GI_L), V mis à part (N1). T59 aussi, avec N2. Les hypothèses écrites « pour le nécessitariste » ne me sont fidèles que pour Kdep ; Cnst, Has et Pt ne le sont pas.

## 2. Ma position

### Ce que « non personnel » veut dire

Aucun être nécessaire, dans aucune situation possible, ne choisit, ne connaît ni ne vise : `G`, non-H3_C, non-H3_K et non-H3_F ; non-H3_KV en suit. Cela ne dit pas qu'il produit partout les mêmes choses, ni qu'il est hors du temps, ni qu'il est seul, ni que rien ne connaît ou n'agit en vue de quelque chose.

### Ma route, et son coût

| Prémisse | Rôle | Coût assumé |
|---|---|---|
| E1 | point de départ dans `r` | aucun : démontrée, avec observation |
| Pr_c | L7, thèse 3 | métaphysique : universelle, sans motif démontré ; elle fait de ce qui n'a pas de cause un inévitable |
| Pc partout | L7 | épistémique : presque sans épreuve sous D8 (a) |
| (b) | L7 | métaphysique : ni régression ni cycle de causes |
| choix successifs | L7 | épistémique : une suite que rien ne permet d'écrire |
| Pn_i | L7, fin | épistémique : aucune observation ne la tranche |
| Kdep | GI_K | épistémique, **le plus lourd de tous** : sous Pr_c, Pc et Pn_i, elle équivaut à ce que j'en tire (N3). Son seul appui est une généralisation, « ce que nous voyons connaître a une cause », et une généralisation reste une hypothèse (contrainte 8) |
| Cdep | GI_C | épistémique, de même |
| Fdep | GI_F | épistémique, de même |

Je le dis sans détour : je n'ai pas de démonstration que ce qui est nécessaire est impersonnel. J'ai une route valide dont les trois dernières prémisses redisent chacune sa conclusion, une fois les autres admises. Qui refuse non-H3 refuse Kdep au même prix, et inversement.

**Un modèle porte tout** : `{g, c, d} / {g, c} / {g}`, `g → c` dans `r` et `s2`, `c → d` dans `r` ; dans `r`, `Connaît(c, c)`, `Choisit(c, d)`, `Vise(c, d, d)`. Mes trois thèses, mes prémisses, Kdep, Cdep, Fdep et Sav y sont vraies ; Cnst, ChV, Tr_K, Tr_F et Has y sont fausses. Ma position n'est donc pas contradictoire ; ce n'est pas un appui pour elle.

### Ce que je réponds aux routes vers « personnel »

| Route | Prémisse refusée | Coût |
|---|---|---|
| T53 (a), ChV | la conjonction de ChV, H2_d et d'un contingent. Je ne pose ni H2_d ni un contingent | N7 m'enferme : ou bien Cnst, et tout contingent ne tient à un être nécessaire que par un inévitable dépendant dont la causalité varie ; ou bien `¬`ChV, et un être nécessaire cause ici et non là sans que rien le distingue (T30). Je ne dis pas lequel. Coût épistémique : cette variation reste sans comment |
| T53 (b), Tr_K | Tr_K. J'accepte Sav comme hypothèse : examiner en soutenant que rien ne connaît rien me coûterait davantage | métaphysique, le plus lourd de cette espèce : dans la suite de causes qui part de ce qui connaît, une chose qui connaît est produite par une chose qui ne connaît rien. La cause donne ce qu'elle n'a pas. Tenir Sav et Kdep m'y oblige (T55 (a)) |
| T53 (c), Prov et Tr_F | Tr_F, pour la même raison : j'accepte qu'une chose vise, dans `r`, à titre d'hypothèse. Prov seule ne me contredit pas : `{g, w, c} / {g, w}`, `g → w → c`, `Vise(w, c, c)` dans `r` ; je l'écarte sans la nier | métaphysique, le même. Une fin naît de ce qui n'en a pas |
| T53 (d), Pht_i | la conjonction de Pht_i, H2_d, Nht et « un contingent a commencé ». Je ne pose aucune des trois dernières | épistémique : si une cause hors du temps produit ce qui commence, je n'ai pas de réponse à « pourquoi alors ? ». Pht_i non plus : elle met le mot « choisit » où manque l'explication (D29, limite 3) |
| N4, `¬`Kdep | `¬`Kdep : c'est le cœur du désaccord | celui de Kdep |

Laquelle de ces prémisses pose la conclusion ? ChV, à elle seule, passe de « varie » à « choisit », et Pht_i d'« a commencé » à « est choisi » : toute la lecture y est. Tr_K et Tr_F ne posent pas la conclusion, elles la transportent ; il leur faut un point de départ. C'est pourquoi je tiens la route par K pour la plus forte contre moi.

Hypothèses du brouillon écrites de mon côté : Cnst, écartée sans la nier (elle exclurait, avec H2_d, tout contingent) ; Pt, écartée, car sa route demande Nht, que j'écarte aussi ; Has, niée, car qui examine agit en vue de quelque chose ; Has_c, tenue par conséquence de Fdep, insuffisante (N6). Perm reste suspendue : aucune lecture de « personnel » ne la réclame (T58 (b)).

### Unicité, tout et partie

Ma position demande « au moins un », rien de plus, et ne prend aucune route de T49 ni de T50 (a). Coût épistémique : je ne sais pas si tous les contingents tiennent au même être. Conn, Uc, Idn, Mn, Sép et Reg : écartées sans être niées. T57 (d) me donnerait `G` sans (b) ni choix successifs ; je ne la prends pas : Mo et Ptc n'ont pas de motif démontré, et elle ne donne pas ma thèse 2. « Le monde est l'être nécessaire » n'est donc pas ma position ; je ne l'exclus pas non plus.

### Ce que ma position exclut, des deux côtés

- Du côté de qui affirme un être nécessaire personnel : H3_C, H3_K, H3_F, H3_KV, et le cas mêlé, où un être nécessaire connaît et un autre non. Aussi : GP_L pour ces lectures, Tr_K si une chose connaît, Tr_F si une chose vise.
- Du côté de qui nie `G` : `¬G`, un contingent sans cause, une régression ou un cycle de causes, « toute chose a une cause ».
- De mon propre côté : Has, et l'emploi de « non démontré personnel » comme « non personnel » (T46).
- **Vision du monde** : la connaissance et les fins, que j'accepte par hypothèse, et le choix, s'il y en a, sont le fait de choses qui dépendent. Rien de nécessaire ne les connaît, ne les a choisies ni visées.
- **Mode de vie** : je n'attends de rien de nécessaire qu'il me connaisse ou me destine à quelque chose. Les fins que je suis sont celles d'êtres qui dépendent, les miennes comprises. Ces conséquences n'appuient pas la thèse et ne la réfutent pas. Obligation et promesse : M5 et M7.

**Ce qui me ferait réviser** : une démonstration de Tr_K, ou de `¬`Kdep, sans prémisse qui contienne déjà sa conclusion.

## 3. Restes de M3

### La route n12

J'accepte sa validité : HT0, Préc, MC_p, Cnt_1 et H2 donnent `□¬G`. Tenant `G` et H2_s, je nie que HT0, Préc, MC_p et Cnt_1 soient vraies ensemble, sans dire laquelle est fausse ; je n'en pose aucune.

Appui sans `G`, H2 ni Pn_i : Pr_c et Pc suffisent. Preuve, dans `r`, RC : par MC_p, `x` est présente à un instant et rien avant ; `x` a commencé au sens (1), donc est contingente (Cnt_1) ; elle a une cause (Pr_c), qui existe (Pc), est dans le temps (HT0) et présente avant `x` (Préc) ; contre MC_p.

Si les quatre étaient établies, ma thèse 2 tomberait dans `r`, et Pr_c ou Pc avec elle. `G` perdrait sa démonstration, non sa vérité : le témoin de n12 sans H2 la garde. Coût épistémique : la charge de cette négation, sans savoir quelle prémisse est fausse. À ajouter à la ligne « Routes n1 à n11 » de ma fiche, qui devient « n1 à n12 ».

### T19 (a) sans les choix successifs (fiche, l. 83)

**Je tiens l'extension**, avec cette preuve. Soit `A` un ensemble non vide où toute chose est en relation `R` avec une chose de `A`. Modèle à une seule situation, dont le domaine est l'ensemble des couples `(x, n)`, `x` dans `A`, `n` entier ; `(y, n+1)` est cause de `(x, n)` si et seulement si `R(x, y)`.

1. C'est un modèle du socle : aucune chose n'est sa propre cause, tout effet existe ; aucun cycle, `n` croissant à chaque pas.
2. E1 y est vraie ; Pc aussi, toute cause étant dans le domaine ; Pr aussi, sous « aucune retenue », toute chose y ayant une cause.
3. Si T19 (a) valait sans le principe, (b) y serait fausse : il y aurait une suite de causes qu'on ne peut plus prolonger, sans dernier terme qui ne dépende de rien. Finie, elle se prolongerait, son dernier terme ayant une cause. Elle est donc infinie, et ses premières composantes forment une suite infinie de `A` suivant `R` : c'est le principe.

Donc T19 (a) sans ce principe le démontre : il y est requis. Si le principe est vrai, aucun modèle ne met T19 (a) en défaut sans lui. Avec (b_fin) à la place de (b), T19 (a) s'en passe : une suite finie mènerait à une chose sans cause, contre Pr. Contrôle : à la main, par moi, après le certificateur ; le vérificateur ne l'a pas fait.

Texte demandé à la l. 83 : « Pour les choix successifs, aucun modèle n'est écrit, et, si le principe est vrai, aucun ne le met en défaut ; T19 (a) sans lui le démontrerait (M4, premier tour) ».

### « Aucun coût propre » (l. 101 et 128)

**Dans les deux cas, il y a un coût** ; la mention serait fausse, et le report a bien fait de ne pas l'écrire.

- L. 101 (D21) : « coût épistémique : » devant « une exception de plus à « un seul sens d'exister » ». Les coûts de D21 (b) sont à écrire « coût métaphysique, sous condition : » devant « sa thèse 3 donne alors une cause à tout instant contingent » : je ne les dois que si (b) est retenue.
- L. 128 (routes vers `¬G`) : « coût épistémique : » devant « charge de ces négations » : je nie des conjonctions sans pouvoir dire où est la fausseté. Cette charge n'ajoute aucune prémisse ; elle suit de `G`, de H2_s ou de Pr_c, ce qui ne la supprime pas.

## 4. Les neuf décisions

| N° | Option demandée | Ce qu'elle sert, franchement |
|---|---|---|
| M4-1 | (a), sans V (N1) ; Pers_KV gardée sous son nom, comme lecture de la parenthèse du registre, écrite dans une même situation (N9) | me sert : retirer V ôte au théiste un « personnel » obtenu par la seule contingence de l'effet. Mon motif ne dépend pas de ce gain : V ne contient rien d'une personne. (b) seule me servirait davantage, KV étant la plus facile à nier ; je ne la demande pas |
| M4-2 | (a) | aucun camp gagné : Sav, Kdep, Tr_K restent sans épreuve. Me protège pourtant : sous (b), une observation de `Connaît` établirait Sav, et la route par K perdrait une hypothèse. Je l'accorderais |
| M4-3 | (a), avec « dans `s` » écrit (N9) | me dessert : j'ai à nier pour toute situation. (b) rendrait non-H3 bien moins lourde, un être qui connaît parfois n'étant plus « personnel » ; ce serait gagner par le mot |
| M4-4 | (a) | me sert : nier H3_L y affirme `G`, et le partage reste clair entre `G` et ce qu'on en dit. Sous (b), je pourrais nier H3 et la phrase vaudrait aussi pour qui nie `G` : ma thèse y perdrait son nom |
| M4-5 | (c), les deux nommées, « unique » se lisant Uniq | aucun effet sur moi. Uniq_max seule ferait dire « unique » là où il y a plusieurs êtres nécessaires |
| M4-6 | (a). Situation à une seule chose : non, un monde-chose a au moins une partie | (a) me sert peu : TP par définition ne me toucherait que si un être nécessaire a des parties. Au « non », le modèle 1 cesse d'être témoin en T57 : le remplacer, en (d), par `{m, a} / {m, a}`, `a` partie de `m`, sans cause ; en (e), sans Mct, par `{m, a} / {m}`, `a` partie de `m`, `m → a` |
| M4-7 | (a), avec le texte de N11 | me dessert : la mention « équivalente sous `Γ` » marque Kdep, Cdep et Fdep, mes trois prémisses |
| M4-8 | (a), hasard et providence réservés aux contingents (N8) | sert ma lecture : un dessein sans rien qui vise ne donnerait pas GI_F par Fdep. Mais (b) laisserait des fins sans personne, que je n'aurais aucun motif d'exclure : elle ne me nuit pas |
| M4-9 | (a), en inscrivant Cdep, Fdep, Tr_C, « une chose choisit », « une chose vise » et la route de `¬`Kdep (N4, N5) | aucun camp. Je refuse que Kdep devienne un axiome, bien qu'elle me donne GI_K : ce serait admettre ma conclusion |

## Engagements, à reporter dans ma fiche après le verdict

- J'assume : Kdep, Cdep, Fdep ; Sav et « une chose vise dans `r` », comme hypothèses ; la négation de Tr_K et de Tr_F qui en suit.
- J'écarte sans nier : Cnst, Cnst_i, Pt, Prov, Conn, Uc, Idn, Mn, Sép, Reg, TP, PdT, Mo, Ptc, Mct, Nec. Je nie Has. Je suspends Perm.
- Je nie, comme conjonctions : ChV, H2_d et un contingent ; Pht_i, H2_d, Nht et « un contingent a commencé » ; HT0, Préc, MC_p et Cnt_1.
- Je récris « l'être nécessaire » en « tout être nécessaire » partout où ma fiche dit « l' ».
