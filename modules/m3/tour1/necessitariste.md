---
title: "Question de Dieu : M3, premier tour, nécessitariste impersonnel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, objections]
status: draft
updated: 2026-12-23
---

# M3, premier tour à l'aveugle : le nécessitariste impersonnel

Objet : brouillon de M3, commit af8ddc0. Les identifiants N1 à N11 sont propres à ce fichier. « `s2` vide » : une seconde situation de domaine vide, sans instant. Chaque modèle écrit est un modèle daté du socle ; Acyc y vaut aussi.

Contrôle mécanique borné, sur un script de travail non versé : une situation, jusqu'à trois choses et trois instants, 300 380 cas. Aucun contre-exemple à N1 (a), à N2 (a), (b), ni au résultat P1 de la partie 4 ; le mutant de N1 sans Cnt_1 ni Com_i a des contre-exemples. Avec Com_i, le contrôle fini n'éprouve presque rien (9 cas) : seule la preuve compte. Un contrôle borné n'est pas une preuve.

## 1. Objections

### N1. Préc_f sert aussi ¬G : la route miroir est omise

- **Cible** : [hypothèses](../hypotheses.md), tableau des camps, ligne « Préc, Préc_f, Préc_ε », case « Sert ¬G, avec : néant démontré », et le paragraphe Préc (« Signalées, servent G ») ; [prémisses](../premisses.md), ligne 19 ; [index](../index.md), décision 6, « Préc_f, Préc_ε […] servent `G` ».
- **Type** : asymétrie de traitement, coût omis. Dessert ma position : je la signale contre moi.
- **Énoncé** : avec un commencement de chaque chose qui est dans le temps et « tout ce qui a commencé a une cause », Préc_f donne `□¬G` dès que H2_s vaut et qu'un contingent existe. Ce sont les prémisses d'ordinaire employées vers `G`.
- **Preuve**.
  - (a) Dérivation (RC, absurde négatif). Dans une même situation `s` : Préc_f, MC_ci, H2_s, un contingent `c` existe, et Com_i ou Cnt_i.
    1. Supposer `G` dans `s`. Par H2_s, une suite finie `c = z0, …, zn = g`, `n ≥ 1`, relie `c` à un être nécessaire `g` ; `g` est cause de l'existence de `z(n-1)`.
    2. Par Préc_f, `g` est dans le temps de `s`.
    3. Par MC_ci, `g` a commencé au sens (i).
    4. Avec Com_i, `g` a une cause, donc dépend d'une chose (D19), contre D2. Avec Cnt_i, `g` est contingent, contre D2 et D3.
    5. Donc `¬G` dans `s`, et `□¬G` (T3d).
  - (b) Prémisses compatibles. Avec Cnt_i : modèle 2 avec τ3 (H2_s vraie à vide, `G` y étant faux). Avec Com_i : modèle de T36 (e), `cn` présent à `-n`, `c(n+1)` cause de l'existence de `cn`, `s2` vide.
  - (c) Aucune prémisse n'est de trop ; chaque fois, `G` est vrai. Sans Com_i ni Cnt_i : `r` de domaine {`g`, `c`}, `s2` de domaine {`g`}, `g` présent à `0`, `c` à `1`, `g` cause de l'existence de `c` ; pour `i = 2`, ajouter un premier instant vide, `g` à `1`, `c` à `2`, pour que MC_c2 vaille. Sans Préc_f : les instants `0` et `1`, `c` à `1`, `g` hors du temps, cause de `c`. Sans MC_ci : le même domaine sur τ2, `g` présent à tous les instants, `c` à `0` seul. Sans H2_s : modèle de T36 (e), avec `g` de plus dans chaque situation, hors du temps, cause de rien. Sans contingent : `g` seul, hors du temps.
- **Différence avec T37 (a)** : Deb n'est pas requise. MC_ci ne dit rien de ce qui est hors du temps ; c'est Préc_f, avec H2_s, qui met l'être nécessaire dans le temps.
- **Proposition** : ajouter ce résultat après T37 ou T39 ; dans la case, écrire « Préc_f : avec MC_ci, H2_s, un contingent, et Com_i ou Cnt_i » ; aux lignes Com_i et Cnt_i, colonne ¬G, la même route ; dans l'index, décision 6, « Préc_f et Préc_ε servent l'un ou l'autre camp selon ce qu'on y joint ». H2_d entraîne H2_s : le résultat vaut sous les deux lectures.
- **Remarque jointe** : l'index, décision 7, écrit « MC_d sert `G` avec Préc_ε ». Les deux seules, même avec E1, sont vraies avec `□¬G` (modèle 2 avec τ1). Écrire les cinq prémisses de T36 (d) : E1, Pr_c, Préc_ε, Pc, Pn_i.

### N2. Préc pose que tout effet a commencé, et n'exclut pas ce que le brouillon dit exclu

- **Cible** : [hypothèses](../hypotheses.md), Préc (« elle est simultanée, ou postérieure » ; « Accepter coûte aussi ») ; [résultats](../resultats.md), conséquences de T36 (« Préc_ε exclut qu'une cause soit hors du temps ou en même temps que son effet ») et de T39 (« Préc_f exclut aussi les causes simultanées »).
- **Type** : prémisse glissée, coût omis, équivoque sur « simultanée ».
- **Énoncé** : (a) sous Préc, un effet qui est dans le temps et dont une cause l'est aussi a commencé au sens (2) ; (b) sous Préc_f, Pr_c entraîne Deb_c,2 ; (c) la cause peut être présente en même temps que son effet sous Préc_ε ; (d) la négation de Préc a un troisième cas, ni simultané ni postérieur.
- **Preuve**.
  - (a) RC. Préc donne un instant où `y` est présent et qui précède tous ceux où `x` l'est : c'est D25 (2) pour `x`.
  - (b) RC. Un contingent qui existe dans `s` y a une cause (Pr_c) ; Préc_f met les deux dans le temps ; (a).
  - (c) Modèle : `r` de domaine {`y`, `x`}, `s2` vide ; `y` présent à `0` et à `1`, `x` à `1` ; `y` cause de l'existence de `x` ; `ε = 1`. Préc_ε est vraie, `Avec(y, x)` aussi. Le brouillon le dit lui-même du couple Pc_m et Préc_f : « la cause présente avant et pendant ».
  - (d) Modèle : temps de τ2 ; `y` présent aux entiers impairs, `x` aux pairs, `y` cause de l'existence de `x`. Aucun instant de `y` ne précède tous ceux de `x` : Préc est fausse. Les deux ne sont jamais présents ensemble, `y` n'est pas postérieur à `x`, et chaque instant de `x` est précédé d'un instant de `y`.
- **Ce que cela touche** : le cas d'un effet sans commencement dont la cause est, elle aussi, présente à tout instant (τ2, `g` et `c` à tous les instants, `s2` de domaine {`g`}, `g` cause de l'existence de `c`) est exclu par Préc sans que son paragraphe le dise. Ma position n'affirme pas ce cas ; elle refuse qu'il soit écarté sans charge.
- **Proposition** : ajouter à « Accepter coûte aussi » : « Préc : aucune chose sans commencement au sens (2) n'a de cause qui soit dans le temps ; Préc_f avec Pr_c donne Deb_c,2 ». Remplacer « en même temps que son effet » et « les causes simultanées » par « une cause présente aux seuls instants où l'effet l'est ». Récrire la négation de Préc : « aucun instant de la cause ne précède tous ceux de l'effet : elle est présente seulement avec lui, ou après, ou son effet n'a pas d'instant qui le précède ».

### N3. Le camp de D8 (a) et de D8 (b) n'est compté que d'un côté

- **Cible** : [définitions](../definitions.md), D22, complément de D8, « Camp » ; [index](../index.md), décision 2 ; [résultats](../resultats.md), T38 (d).
- **Type** : asymétrie de traitement.
- **Énoncé** : le brouillon écrit que D8 (b) ferme L7 et T27, « ce qui sert `¬G` ». L'histoire de T38 (d) rend aussi U0 fausse, hypothèse qui sert `¬G`, et D8 (a) la garde. Le choix protège ou expose une prémisse de chaque camp.
- **Preuve**. T38 (d) prend `a` pour seule cause de `b` : à l'instant où `b` est présent sans `a`, `b` existe et n'a aucune cause qui existe ; U0 (« toute chose qui y existe y a une cause qui y existe ») y est fausse. Modèle où tout le camp se voit : `r` de domaine {`c0`, `c1`, …}, `cn` présent au seul instant `-n`, `c(n+1)` seule cause de l'existence de `cn`, `s2` vide. Sous D8 (a), U0 est vraie dans `r`, et `□¬G` en suit (T22 (d)). Sous D8 (b), à l'instant `0`, le domaine est {`c0`}, `c1` n'y est pas : U0 est fausse ; de même à chaque instant. De plus, à cet instant, FE interdit que `c1`, absent, soit un effet : la suite `c0`, `c1` s'y arrête, et (b) y est vraie. D8 (b) coupe donc aussi les régressions de causes passées, contre qui les oppose à (b).
- **Limite, à dire aussi** : l'écart ne s'annule pas. Pr (« toute chose a une cause », présente ou non) garde sa route vers `¬G` sous D8 (b), alors que Pr_c, sans Pc ni (b_s), perd les siennes vers `G` (L7, T27). Pc y est fausse même si `b` a une autre cause présente, U0 seulement si `b` n'en a aucune.
- **Proposition** : « D8 (b) ferme, dans cette histoire, L7 et T27, routes vers `G`, et la route de U0, vers `¬G` ; elle laisse la route de Pr vers `¬G`. D8 (a) garde les trois. »

### N4. Sous D8 (a), Pc perd toute épreuve par constat daté, non « une part »

- **Cible** : [résultats](../resultats.md), T38 (b) et conséquence (« une épreuve courante ») ; [définitions](../definitions.md), D22 (« une part de son épreuve ») ; [index](../index.md), décision 2 (« ôte à Pc une épreuve »).
- **Type** : coût omis. Sert ma position à tort.
- **Énoncé** : aucun ensemble d'observations datées, fini ou infini, ne donne `¬E(a)`. La réserve de T38 (b), « `a` n'étant relié à aucun des `e` […] par une identité observée », est inutile, et « fini » aussi.
- **Preuve**. Soit Σ un ensemble d'observations datées, `Cause(a, b)` et les identités observées, vrai dans la situation désignée d'un modèle daté du socle. Si Σ contient `Avant`, `Avec` ou `Dur_q` vrai de `a` ou d'un nom relié à `a`, `a` est dans le temps (D23), donc existe (D22). Sinon, Σ ne dit de `a` que des négations : mettre `a` dans le domaine, hors du temps. Toute relation datée est fausse de `a` (D23, « hors de ce cas ») : les négations sont vraies, `¬Avec(a, a)` comprise ; le reste ne change pas, FE et l'irréflexivité valent. `E(a)` y est vrai. Donc Σ n'entraîne pas `¬E(a)` (§1), et ne réfute pas Pc par le couple `a`, `b`.
- **Conséquence** : T24 reste vrai, mais son second énoncé, `¬E(a)`, ne peut plus venir que d'un enregistrement qui le porte tel quel. Aucun constat d'absence à un instant, quel qu'en soit le nombre, ne le porte. Ma fiche (ligne M2 Pc) disait ma voie « exposée à l'observation en ce point » : sous D8 (a), cette exposition est presque sans contenu, et je devrai le déclarer.
- **Proposition** : énoncer T38 (b) pour tout ensemble d'observations datées, sans la réserve d'identité ; écrire en conséquence : « sous D8 (a), Pc n'est plus réfutable que par un enregistrement de `¬E(a)`, qu'aucune observation datée ne donne ; ce n'est pas une confirmation de Pc ». Corriger en ce sens « une part » et « une épreuve ».

### N5. `G` et Com ne donnent aucune chose hors du temps

- **Cible** : [résultats](../resultats.md), T37, conséquences, « **Coûte à** qui tient `G` et Com : […] et (d) lui donne une chose hors du temps sans la dire nécessaire ».
- **Type** : camp mal décrit, prémisses omises.
- **Énoncé** : (d) emploie E1, MC_ci, Pc et (b) dans `r`. Attribué à qui tient `G` et Com, le coût est faux.
- **Preuve**. Modèle 1 avec τ2 : `a` est nécessaire, présent à tout instant, n'a commencé en aucun des deux sens. `G`, Com_1, Com_2, E1, Pc et (b) sont vrais ; rien n'est hors du temps. Il manque MC_ci, qui y est fausse.
- **Ce que cela touche** : le brouillon prête à qui tient `G` et Com un être nécessaire hors du temps, ou une chose à côté de lui qui l'est. Le cas d'un être nécessaire dans le temps, sans commencement, que T32 (e) et T37 (e) laissent ouvert, disparaît du bilan des coûts.
- **Proposition** : « Coûte à qui tient `G` et Com_i : son être nécessaire n'a jamais commencé au sens (i), qu'il soit dans le temps ou hors de lui (e). Coûte à qui tient de plus MC_ci, Pc et (b), quel que soit son camp : une chose sans cause et hors du temps (d) ».

### N6. « Une cause hors du temps » : T37 (d) n'en donne pas une, et (f) la demande aux deux camps

- **Cible** : [index](../index.md), « Renvoyé à plus tard », première ligne (« M3 montre seulement où une telle chose est requise (T37 (d), (f)) ») ; décision 3 (« appui à qui cherche une telle cause en M4, coût à qui la refuse ») ; [résultats](../resultats.md), T37, conséquences (« **Coûte à** qui tient `¬G`, Com_1, Préc et un premier instant occupé »).
- **Type** : équivoque, asymétrie de traitement.
- **Énoncé** : (d) donne une chose sans cause et hors du temps, non une cause. (f) donne une cause hors du temps, mais elle peut être contingente, avoir une cause, et elle est imposée à qui tient ces prémisses, qu'il tienne `G` ou `¬G`.
- **Preuve**.
  - (d) : `r` de domaine {`z`}, `s2` vide, un instant `0`, rien n'y est présent, aucune cause. E1, Com_i, Pc, (b) sont vrais ; MC_ci aussi, à vide (N7). `z` est sans cause, hors du temps, et n'est cause de rien.
  - (f) : modèle de T37 (c), réduit à l'instant `0`, `c` présent à `0`, `w` hors du temps, cause de l'existence de `c`, `s2` vide : Com_1, Préc, Pc, MC_p, `□¬G`, la cause hors du temps est contingente. Le même avec `w` dans `s2` : `w` est nécessaire, et `G` est vrai. Les prémisses de (f) sont vraies dans les deux : son coût ne distingue pas les camps. Y ajouter une chose `v` hors du temps, cause de l'existence de `w` : la cause demandée par (f) a elle-même une cause.
- **Proposition** : remplacer dans (d) E1 par « quelque chose est dans le temps de `r` », et conclure « une chose sans cause et hors du temps est cause de l'existence de celle-ci, directement ou par intermédiaires ». Preuve : `x`, dans le temps, a commencé (MC_ci), donc a une cause (Com_i) ; prolonger par Pc et (b) jusqu'à `z` sans cause ; `z` n'est pas `x`, et n'est pas dans le temps, sinon il aurait commencé et aurait une cause. Garder la forme actuelle à part. Dans les coûts de (f), retirer « `¬G` ». Dans la décision 3 : « demande une cause hors du temps, dont rien ne dit qu'elle soit nécessaire ou sans cause ».

### N7. MC_v et MC_c sont vraies d'un monde où rien n'est dans le temps

- **Cible** : [définitions](../definitions.md), D27, MC_v et MC_c ; D22.
- **Type** : équivoque, définition qui tranche par le vocabulaire.
- **Énoncé** : si rien n'est présent à aucun instant, MC_v, MC_c1 et MC_c2 sont vraies à vide : « le monde a commencé », au sens MC_v, se dit d'un monde où rien n'a commencé (D27 écarte déjà MC_c comme commencement du monde, pour un autre motif).
- **Preuve**. Modèle 1 avec un temps d'un seul instant où `a` n'est pas présent : `a` est nécessaire, hors du temps ; aucune chose n'est dans le temps. MC_v (« un instant précède tout instant où une chose est présente ») et MC_c sont vraies, MC_p est fausse. Avec le temps de τ2 et `a` hors du temps, MC_v et MC_c sont vraies avec PI_d.
- **Effet** : T33 (b) et T35 portent la condition « quelque chose est dans le temps » ; les définitions et T37 (d) ne la portent pas, et c'est d'elle que vient le premier modèle de N6.
- **Proposition** : ajouter à MC_v et à MC_c « et une chose au moins est dans le temps ». Les tables de T31 et les preuves de T33, T35 et T37 (c) ne changent pas, une chose y étant présente. Vérifier que les contre-valeurs de T31 (a) subsistent : elles subsistent, τ1 à τ3 ayant chacun une présence.

### N8. T32 ne donne qu'un sens : manquent les inférences qui partent de « hors du temps »

- **Cible** : [résultats](../resultats.md), T32 ; [définitions](../definitions.md), D22.
- **Type** : asymétrie de traitement. L'omission servirait ma position à tort.
- **Énoncé** : T32 (e) bloque « nécessaire, donc hors du temps ». Les inférences inverses, qui serviraient `G`, ne sont pas écrites : (f) « hors du temps, donc inévitable » ; (g) « hors du temps, donc sans cause » ; (h) « contingent, donc dans le temps » ; (i) « hors du temps dans une situation, donc dans toute situation où il existe ».
- **Preuve**. (f), (h) : modèle 2 avec un instant `0` où `a` n'est pas présent ; `a` est contingent et hors du temps. (g) : `r` de domaine {`y`, `x`}, un instant, rien n'y est présent, `y` cause de l'existence de `x`, `s2` vide. (i) : `s1` et `s2` de domaine {`a`}, chacune un seul instant, `a` présent dans `s1`, non dans `s2` ; `a` est nécessaire.
- **Ce que cela touche** : D22 est relatif à une situation, mais le texte parle d'« une cause hors du temps » sans dire où. Par (i), T37 (d) et (f), établis dans `r`, ne disent rien du rapport de cette chose au temps d'une autre situation. Le lecteur qui trouve en T37 une chose hors du temps est porté à la croire nécessaire ; T37 (c) l'empêche, mais dans une clause sur l'existence d'un inévitable, non comme une inférence invalide nommée.
- **Proposition** : ajouter (f) à (i) à T32, et « dans `r` » ou « dans `s` » à chaque « hors du temps » de T37 et de T38.

### N9. D21 (b) ne dit pas si un instant est présent à un instant

- **Cible** : [définitions](../definitions.md), D21 (b) et D22 ; [index](../index.md), décision 1, option (b) ; la phrase « L11 (c) dit ce que (b) change ».
- **Type** : définition incomplète, coût omis.
- **Énoncé** : sous D21 (b), un instant existe, donc est dans le temps ou hors du temps (D22). Le brouillon ne dit pas lequel, et le choix change des résultats.
- **Preuve**. Lecture A : un instant n'est présent à aucun instant. Il est hors du temps ; Deb_i est fausse dans toute situation qui a un temps, et la route de T37 (a) vers `¬G` s'y ferme. Lecture B : un instant est présent à lui seul. À tout instant quelque chose est présent, donc aucun ne précède tous les instants où une chose est présente : MC_v est fausse par définition ; chaque instant a commencé au sens (1), et Com_1 demande une cause à chacun ; avec Préc et Pc, s'il y a un premier instant, sa cause est hors du temps, même si rien d'autre n'existe dans le temps. A ferme une route vers `¬G`, B retire un des cinq sens de « le monde a commencé ».
- **Proposition** : écrire (b) avec ses deux lectures et leurs effets, ou ajouter à la décision 1 la question jointe « un instant est-il présent à lui-même ? » ; corriger « L11 (c) dit ce que (b) change ».

### N10. T31 (b) prouve la compatibilité avec `G` par une chose hors du temps, sans nécessité

- **Cible** : [résultats](../resultats.md), T31 (b), construction α datée ; [définitions](../definitions.md), « Si tu nies que « hors du temps » ait un sens ».
- **Type** : prémisse glissée, faible : la preuve est valide sous D22, mais son témoin est refusé par qui tient que rien n'existe hors du temps.
- **Énoncé** : pour ce lecteur, T31 (b) ne montre plus que les thèses sur le commencement et les observations datées sont compatibles avec `G`. Il l'est pourtant sans rien hors du temps.
- **Preuve**. Soit un modèle daté du socle où toute chose qui existe dans une situation y est dans le temps. Dans `s`, choisir une chose `x` ; ajouter `g`, sans nom, cause et effet de rien, présent exactement aux instants où `x` l'est. Dans chaque autre situation, faire de même, ou, si elle est vide, lui donner un instant et y rendre `g` présent. `Ω` et les observations datées restent vrais (L8), `g` étant sans nom ; MC_t, MC_d, PI ne changent pas ; MC_v, MC_p et MC_c non plus, `g` ayant dans `s` les présences de `x`. `g` est nécessaire : `G`. Rien n'est hors du temps.
- **Proposition** : ajouter cette construction à T31 (b). Elle montre que `G`, à lui seul, ne demande rien hors du temps, ce que ma position tient.

### N11. « Si elle agit » : un mot hors du cadre, du côté de H3

- **Cible** : [index](../index.md), « Renvoyé à plus tard », première ligne : « ce qu'est une cause hors du temps ; si elle est unique, si elle agit ».
- **Type** : équivoque (règle 1 de la [population](../../../population/population.md)).
- **Énoncé** : « agir » n'est ni défini ni terme premier. Dit d'une cause, il ajoute à « produire » ce que la deuxième limite de « produire » en exclut : intention, volonté, connaissance.
- **Preuve**. Lecture du texte : le cadre, §4, borne « produire » et ne contient aucune entrée « agir ». Une chose qui est cause de l'existence d'une autre produit ; demander en plus si elle agit n'a de contenu que par un sens non écrit. Que ce sens soit H3 est une intuition ; que le mot soit hors du cadre est constaté.
- **Proposition** : « si elle est unique ; si elle a la propriété H3 ».

### Fidélité

Le brouillon ne nomme pas ma position. Ce qu'il dit de « qui tient `G` » lui est fidèle sous deux corrections : N5 (un être nécessaire dans le temps et sans commencement reste compté) et N8 (i). Formulation que je demande si le brouillon me cite : « Le nécessitariste impersonnel affirme au moins un être nécessaire ; il ne dit pas s'il est dans le temps ou hors du temps, ni si ce rapport est le même dans toute situation ; il tient que produire n'implique ni ordre de temps ni volonté, et porte en M4 la charge de non-H3. » D22 lui convient : elle n'identifie pas « nécessaire » et « hors du temps ».

T37 vaut pour ma voie comme pour celle de qui affirme un être nécessaire personnel : aucune de ses preuves n'emploie H3. Le brouillon ne le dit pas ; P2 (partie 4) le demande.

## 2. Les sept décisions

| Décision | Option demandée | Ce qu'elle me coûte | Si une autre est retenue | Option manquante |
|---|---|---|---|---|
| 1. Temps (D21) | (a), et « oui » à la question jointe (`Avant`, `Avec`, `Dur_q` au langage objet) | une exception de plus à « un seul sens d'exister », que j'accepte déjà pour les situations et les nombres ; je renonce à la route que (b) ouvrirait vers `G` | (b) : je n'emploierais pas des instants nécessaires comme témoins de `G`, faute de preuve qu'ils existent dans toute situation, et je demanderais N9 ; Pr_c, que je tiens, donnerait une cause à tout instant contingent, coût que j'assumerais. (c) : je l'accepterais, au prix de perdre T33 et T36. (d) : je la refuse bien qu'elle serve `G` : elle contredit la première limite de « produire », que j'ai acceptée (ligne M0 H2), et ferait de (b) une définition | un ordre strict non total entre instants : (a) l'exclut par définition ; à écrire comme variante (a′), avec T33 (a), (b) et T34 (b) à reprendre, leurs preuves employant la totalité |
| 2. D8 (D22) | (a) | Pc n'a plus d'épreuve par constat daté (N4) ; je la garde comme hypothèse et ne compte pas cette perte pour elle ; mon être nécessaire peut n'être présent qu'à des instants passés | (b) : si un effet est constaté après sa seule cause, je perds L7, T27, la démonstration de ma thèse 2 et mon second appui contre Pr ; `G` perdrait sa démonstration, non sa vérité ; D20 serait à dater avant que ma thèse 1 ait un sens | (c) : compter ce qui est ou a été présent, non ce qui le sera. Pc n'y craint pas une cause passée, mais y est fausse à l'instant d'un effet dont la seule cause est postérieure, ce que T39 (c) permet. Les mots de l'utilisateur comprennent « existera » : (a) leur est plus proche |
| 3. Commencer (D25) | garder les deux indices | des énoncés plus lourds | (1) : un être nécessaire présent dès un premier instant « a commencé » sans que rien l'ait précédé ; Com_1 l'exclurait alors, et je ne tiens pas Com_1. (2) : aucun coût pour moi. Les deux jointes : aucun | aucune ; mais les effets de Préc sur (2) manquent au dossier (N2) |
| 4. Le monde a commencé ; passé infini (D26, D27) | (a), noms séparés, avec la clause « une chose au moins est dans le temps » (N7) | plus lourd ; je perds un énoncé simple à discuter | (b), (c) ou (d) : je l'accepte comme vocabulaire ; sous (c), « le monde a commencé » avec Préc_ε me donnerait (b), et je signalerais à chaque emploi que le mot ne porte pas Préc_ε | (a) avec clause de présence, que l'index n'offre pas |
| 5. Pc dans le temps | (c), Pc et Pc_m distinctes | je ne tiens que Pc : je ne dis pas que ce dont dépend une chose l'accompagne maintenant | (a) : même contenu pour moi, mais la thèse exposée à l'observation perd son nom, ce qui m'arrangerait à tort. (b) : je perdrais Pc comme hypothèse séparée ; je ne prendrais pas Pc_m sans motif, et L7 resterait sans sa prémisse chez moi jusqu'à une révision déclarée | une forme intermédiaire : la cause est présente à au moins un instant de l'effet, ou hors du temps ; elle entraîne Pc et se réfute aussi par `Cause(a, b)` et `Avant(a, b)` |
| 6. Statut des hypothèses | (a), signalées, avec le camp corrigé par N1 | aucune ne m'est donnée ; ma voie reste L7 | (b) : je refuse que Deb_c, Fin, Préc_ε ou Pc_m entrent au socle, bien qu'elles servent `G` : aucune n'a de motif démontré ; Préc_f, avec MC_ci et Com_i ou Cnt_i, contredirait ma thèse 2 dans toute situation où un contingent existe ; Deb avec Com ou Cnt contredirait ma thèse 1. (c) : les arguments restent, sans nom ; coût commun | inscrire aussi, au registre, les conjonctions de N1 et de T37 (a) comme résultats, pour que M4 et M9 ne citent pas une hypothèse sans son autre camp |
| 7. Passé réel | (a), aucune thèse | je renonce à la route T36 (d) dans `r` | (b) avec source : MC_d me donnerait (b) dans `r` si je posais aussi Préc_ε, ce que je ne fais pas ; MC_d seule ne change rien à ma voie. (c) : aucun coût, ma voie étant compatible avec PI_d (modèle 1 avec τ2) | aucune |

## 3. Mes choix

« Suspendre » : je laisse la question ouverte. « Écarter sans nier » : je refuse de l'employer comme prémisse, et je n'affirme pas sa négation (contrainte 7). Aucune implication n'est ajoutée sur le mode de vie quand elle n'est pas dérivée : j'écris alors « néant ».

### Hypothèses

| Prémisse | Choix | Coûts assumés | Vision du monde | Mode de vie |
|---|---|---|---|---|
| Com_i | écarte sans nier | ma thèse 3 (Pr_c) donne déjà une cause à tout contingent, commencé ou non : sous elle, Com_i ne porte de plus que sur les inévitables qui auraient commencé. Je laisse donc ouvert qu'un inévitable ait commencé sans cause (modèle 1 avec τ3), ce qui est étrange et que je ne démontre pas exclu. Si j'admettais Com_i, mon être nécessaire n'aurait jamais commencé (T37 (e)) | la cause est demandée par la contingence, non par le commencement | devant ce qui commence, chercher la cause reste ma conduite, au titre de Pr_c si la chose est contingente |
| Deb_c,i | écarte sans nier | la poser servirait `G` avec Com_i, par une voie qui revient à Pr_c, que je pose déjà. L'écarter laisse ouvert un contingent sans commencement ou hors du temps ; Pr_c lui donne quand même une cause | durer toujours ne dispense pas d'avoir une cause | néant |
| Deb_i | écarte sans nier ; nie, par conséquence de `G`, que Deb_i vaille dans une situation avec Com_i ou avec Cnt_i | `G` et Deb_i seules sont compatibles (modèle 1 avec τ3) : nier Deb_i n'est pas porté par ma thèse 1, et je n'en ai pas de démonstration. La négation des deux conjonctions est une charge déjà portée par `G` (T37 (a) ; hypothèses, Cnt) | si tout ce qui existe a commencé, quelque chose a commencé sans cause | néant |
| Cnt_i | écarte sans nier | la nier affirmerait un inévitable qui a commencé ; l'admettre ferait suivre Com_i de Pr_c. Je ne tranche pas | l'être nécessaire que j'affirme n'est pas dit sans commencement | néant |
| Préc | écarte sans nier | la poser exclurait un effet sans commencement dont la cause est dans le temps (N2) ; l'écarter laisse possibles une cause présente seulement avec son effet et une cause postérieure | produire n'a pas d'ordre de temps, comme je l'ai accepté en M0 | néant |
| Préc_f | écarte sans nier ; nie, par conséquence de ma thèse 2, qu'elle vaille avec MC_ci et Com_i ou Cnt_i dans une situation où un contingent existe (N1) | la poser me donnerait Pc et Acyc, et mettrait dans le temps tout être nécessaire qui est cause ; je refuse ce gain. Acyc me reste par (b) seule | un être nécessaire peut être cause sans être dans le temps ; je ne dis pas qu'il l'est | néant |
| Préc_ε | écarte sans nier | la poser avec MC_d me donnerait (b) dans `r` ; aucune mesure ne donne une borne commune à toutes les causes, et (b) reste chez moi une hypothèse sans cet appui | néant | l'arrêt de la recherche des causes n'est pas présenté comme un fait daté |
| Fin | écarte sans nier (ligne M2, « Finitude du domaine », inchangée) | la poser avec Acyc donnerait (b) ; je ne tiens Acyc que par (b), et ce serait un cercle | je ne dis pas si ce qui existe est en nombre fini | néant |
| Pc_m | écarte sans nier ; garde Pc, hypothèse assumée, relue sous D8 (a) | ma ligne M0 Pc dit que cause et raison « coexistent » avec ce qu'elles font exister : sous D8 (a), cela veut dire « dans la même situation », non « au même instant » ; à réviser. Pc perd son épreuve par constat daté (N4) : ma ligne M2 Pc, « exposée à l'observation », est à réviser aussi | ce dont une chose dépend peut n'être plus présent quand elle l'est | je ne dis pas d'une chose présente que ce qui l'a produite la soutient maintenant |
| MC_d | suspend | aucune source au dépôt, aucun ensemble fini d'observations datées ne tranche (T35) ; je renonce à l'employer | mes thèses sont vraies avec l'une et avec l'autre | l'âge du monde, quel qu'il soit, ne me sert ni d'appui ni d'épreuve |
| PI_d | suspend | si `r` a un temps, l'une des deux est vraie (B) : je suspends l'une et l'autre, non leur disjonction | un passé sans fin ne remplace pas un être nécessaire et ne l'exclut pas | néant |

### Définitions

| Définition | Choix | Coût assumé |
|---|---|---|
| D21 | (a) acceptée ; (b) et (c) écartées sans nier ; (d) refusée | ligne 1 de la partie 2. Refuser (d), c'est renoncer à une définition qui sert `G` |
| D22 | acceptée, avec D8 (a) | « hors du temps » est relatif à une situation ; je n'en fais pas une propriété de l'être nécessaire. Coût : je ne dis pas ce que serait son rapport au temps, et M4 me le demandera |
| D23, D24 | acceptées | la valeur finie des durées est une clause que T33 (a) et T36 emploient ; néant propre |
| D25 | (1) et (2) acceptées, avec indices | ligne 3 de la partie 2 |
| D26 | les trois acceptées sous leurs noms | je n'écris plus « régression infinie » pour « passé sans fin », ni l'inverse (T36) |
| D27 | MC_t, MC_d, MC_p acceptées ; MC_v et MC_c acceptées sous la clause de N7 | ligne 4 de la partie 2 |

### Cohérence avec mes lignes M0 à M2

Le modèle 1 avec τ2 vérifie mes thèses 1 à 3 (les deux dernières à vide), Pc, (b), Pn_i et E1, avec PI_d et Com_i ; le même avec τ1, avec MC_d et la négation de Com_1. Mes suspensions sur le temps ne contredisent donc aucune ligne antérieure. À réviser après les verdicts : M0 Pc (« coexistent »), M2 Pc (« exposée à l'observation »), M0 H2 (« le temps relève de M3 », renvoi à remplir), ligne de cohérence (« deux épreuves d'observation »). Sous D8 (a), l'épreuve qui reste effective contre ma voie est le cycle de cause observé, contre (b) ; si Acyc entrait au socle, il ne resterait que l'enregistrement direct de `¬E(a)`.

## 4. Ce que le brouillon oublie

- **P1. Ce que Pc_m donne à L7.** L'index (décision 5) dit ce que Pc ne donne pas, sans dire ce que Pc_m donne. Résultat à ajouter : sous Pc_m dans `s`, si `x` est présent à `t` et si une suite finie `x = z0, …, zn = z` mène à `z`, chaque `z(k+1)` étant cause de l'existence de `zk`, alors `z` est présent à `t`, ou l'un des termes `z1, …, zn` est hors du temps. Preuve, par récurrence : `z0` est présent à `t` ; si `zk` l'est, `z(k+1)` est présent à `t` ou hors du temps (Pc_m). La seconde branche ne se retire pas : `r` de domaine {`z`, `w`, `x`}, `z` à `0` seul, `x` à `1` seul, `w` hors du temps, `z` cause de `w`, `w` cause de `x` ; Pc_m est vraie (elle ne demande rien de plus que l'existence de la cause d'un effet hors du temps), `z` est absent à `1`. Sous E1, Pr_c, Pc_m et (b) dans `r`, une chose présente maintenant est donc au bout d'une suite dont le premier terme est un inévitable présent maintenant, sauf si un terme de la suite est hors du temps.
- **P2. Une cause hors du temps d'un effet qui a commencé n'emploie pas H3.** L'inférence « la cause est hors du temps, l'effet a commencé, donc la cause a une volonté » est la suite attendue de T37 en M4, et M3 a déjà le modèle qui la bloque : celui de T37 (b), `g` nécessaire, hors du temps, cause de l'existence de `c`, présent à `1` et non à `0`. Donner à `c` seul, ou à rien, toute propriété `F` que M4 ajouterait à titre de H3 : le modèle reste un modèle du socle, `F(g)` y est faux. L'inférence demande donc une prémisse de plus, dont la charge est à qui la pose. À écrire comme conséquence de T37 et à transmettre à M4. Limite : cela ne démontre pas non-H3, dont je garde la charge.
- **P3. « Est cause de » n'est pas daté.** `Cause(y, x)` vaut dans une situation, non à un instant. Préc et Pc_m portent sur les présences de `y` et de `x`, non sur l'instant où `y` produit : dans le modèle de N2 (c), Préc_1 est vraie et rien ne dit quand `y` produit `x`. Le brouillon doit l'écrire dans Préc, sans quoi « la cause avant l'effet » se lit « produit avant ».
- **P4. L'avenir.** D8 (a) compte ce qui existera, mais aucun résultat ne traite d'une chose future. Cas à écrire à T38 : `Cause(a, b)` et `Avant(b, a)`, sous D8 (a), sont compatibles avec Pc (T39 (c), modèle `b` cause de l'existence de `a`, noms échangés). La lecture D8 (a) protège donc Pc d'une cause future comme d'une cause passée ; à signaler, sert `G`.
- **P5. Routes miroirs.** Deux manquent : N1, pour Préc_f ; et la part `¬G` de la décision 2, N3. Pour MC_d et PI_d, je n'ai pas trouvé de route de PI_d vers `¬G` qui l'emploie sans que ses autres prémisses y suffisent seules. C'est un constat, non une démonstration qu'il n'y en a pas.
- **Hors module, signalé** : que « hors du temps » puisse varier pour un être nécessaire d'une situation à l'autre (N8 (i)) en fait, si l'on en fait une propriété, un accident au sens de D12 : M4 et M8.
