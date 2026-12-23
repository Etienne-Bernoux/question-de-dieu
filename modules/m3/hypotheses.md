---
title: "Question de Dieu : M3, hypothèses examinées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, hypotheses, demonstration]
status: draft
updated: 2026-12-23
---

# Hypothèses examinées en M3

Aucune n'est admise, aucune n'est proposée comme axiome (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-6, option (a) ; contrainte 8 du [protocole](../../methode/protocole.md)). Pour chacune : énoncé, provenance, ce qu'elle donne, paragraphe de refus, coût de l'acceptation, camp. Les hypothèses déjà au registre gardent leur paragraphe ([m0-hypotheses](../m0/hypotheses.md), [m2-hypotheses](../m2/hypotheses.md)). Provenance commune, sauf mention : formalisateur (M3), prémisses que demandent les arguments examinés ; pour celles du débat, le membre cité. Résultats cités : [résultats](resultats.md), sauf mention. L'indice `i` vaut 1 ou 2 selon le sens de « commencer » (D25). « H2 », sans indice, vaut pour H2_d comme pour H2_s ; H2_d entraîne H2_s (T29). PI_d, MC_d et Préc_ε s'entendent pour une durée donnée, la même dans tout énoncé qui les joint (D24).

## « Sert un camp »

Sens (r), retenu à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-8). `P` **sert** `X` (`X` étant `G`, ou `¬G`) **avec** `Γ`, relativement à la liste `L`, si :

1. `P` et chaque prémisse de `Γ` figurent dans `L`, chacune avec son paragraphe de refus ;
2. une route démontrée va de `P` et de `Γ` à `X` ;
3. un modèle les vérifie toutes ensemble ;
4. aucune n'est superflue : pour chacune, un modèle vérifie les autres et non `X`.

`L` est l'ensemble des hypothèses, des axiomes proposés et des valeurs de paramètre inscrits, chacun avec son refus, au registre ou dans les hypothèses d'un module, à un commit cité. Pour juger une option, ce commit est antérieur à l'ouverture de la décision, et l'énoncé propre de l'option compte comme inscrit ; une hypothèse inscrite après ne compte pas, et le camp qu'elle donnerait se dit à part, avec le nom de qui l'a proposée. Le tableau ci-dessous se lit au commit a9f3de9, hypothèses de M3 comprises, avec en plus les refus de MC_p, MC_ci et MC_v et la route n12, ajoutés ensuite ([troisième recontrôle](tour2/verificateur-recontrole-3.md)) ; il ne juge aucune décision déjà ouverte. Le socle, la logique, les définitions admises et E1 forment le fond : ils ne se classent pas. « Sert `X` » ne s'écrit pas sans `Γ`.

Une hypothèse énoncée « dans toute situation » y est inscrite aussi dans sa forme restreinte à une situation, que T44 emploie ; son refus vaut pour elle. Pc partout n'est non superflue en g1 et g2 que si Préc_ε et Préc_f sont lues dans `r`.

Deux mentions sont obligatoires : « entraînée par `X` », si `X` donne la prémisse à elle seule ; « a `P` pour condition », si la prémisse n'est qu'un énoncé de la forme « si `P`, … ». En M3 : Réal, Réal_B et Épu sont entraînées par `G` ; H2_d, H2_s et Nht, par `¬G` ; Réal, Épu et Cst ont PI_d pour condition ; Us_c et Fin ne portent aucune mention. « Ferme une route » et « ôte une épreuve » s'écrivent à part, des deux côtés.

« Sert `G` » vaut pour toute position qui affirme un être nécessaire, avec ou sans propriété relevant de H3 ; aucune de ces routes ne sert H3, ni sa négation ; celles vers `¬G` atteignent les deux positions également. Un camp est relatif à la liste `L` : une hypothèse inscrite plus tard, fût-ce le même jour, peut en donner un à un énoncé qui n'en avait pas. Une route démontrée plus tard le peut aussi, `L` restant la même.

## Tableau des camps

Refait à partir des routes de T44 : g1 à g13 vers `G`, n1 à n12 vers `¬G`. Chaque case cite la route et toutes les prémisses jointes. « Fin L4 » : Pn_i, Pc partout et (b_L4) ; « fin L7 » : Pn_i et Pc partout. « Aucune route trouvée » ne dit pas qu'il n'y en a pas. Réserve : pour g3, g4 et g13, la clause 4 n'est établie qu'avec (b_fin) à la place de (b) et des choix successifs, aucun témoin n'étant écrit où les choix manquent (T44, « Fins »). En g10, « une chose présente maintenant » n'entre dans `Γ` qu'avec Réal : avec Épu, Réal_B, ou Us_c et Fin, elle est superflue (T44). Ce tableau compte plus de routes vers `G` que vers `¬G` ; ce nombre ne mesure rien : une hypothèse se découpe en autant de formes qu'on veut.

| Hypothèse | Énoncé, en bref | Sert `G`, avec | Sert `¬G`, avec |
|---|---|---|---|
| Com_i | tout ce qui a commencé a une cause | g3 : Deb_c,i, Pc, (b), choix successifs, fin L7 ; g4 : Ct, MC_ci, Pc, (b), choix successifs, fin L7 ; g13, `i = 1` : Ct, bon ordre, Pc, (b), choix successifs, fin L7 | n1 : Deb_i ; n3 : Préc_f, MC_ci, H2, un contingent ; n6 : HT0, MC_ci ; n7, `i = 1` : HT0, bon ordre ; n8 : Iso, Préc_f, MC_ci |
| Deb_c,i | tout contingent qui existe a commencé | g3 : Com_i, Pc, (b), choix successifs, fin L7 ; g5, `i = 2` : premier instant occupé, fin L4 ; g12, `i = 2` : Préc_f partout, premier instant occupé, Pn_i | aucune route trouvée |
| Deb_i | toute chose qui existe a commencé | aucune route trouvée | n1 : Com_i ; n2 : Cnt_i ; n11, `i = 2` : D8 (b) où chaque instant est une situation possible |
| Cnt_i | tout ce qui a commencé est contingent | aucune route trouvée (avec Pr_c, elle donne Com_i) | n2 : Deb_i ; n3 : Préc_f, MC_ci, H2, un contingent ; n5, `i = 1` : MC_p, Préc_f, H2 ; n6 : HT0, MC_ci ; n12, `i = 1` : HT0, Préc, MC_p, H2 |
| « MC_d ou MC_v » | la durée du passé est bornée, ou un temps vide précède toute chose | g1 : Pr_c, Préc_ε, fin L7 | aucune route trouvée |
| MC_v | un temps vide précède toute chose | g1, dans « MC_d ou MC_v » ; g4, à la place de MC_c2 : Ct, Com_2, Pc, (b), choix successifs, fin L7 | à la place de MC_c2 : n3 : Préc_f, H2, un contingent, Com_2 ou Cnt_2 ; n6 : HT0, Com_2 ou Cnt_2 ; n8 : Iso, Préc_f, Com_2 |
| MC_p | une chose est présente à un instant, et rien avant | g2 : Préc_f, Pr_c, fin L7 ; g7 : HT0, Préc, Pr_c, Pc partout, Pn_i ; g11 : Préc_f partout, Pr_c, Pn_i | n5 : Préc_f, Cnt_1, H2 ; n12 : HT0, Préc, Cnt_1, H2 |
| MC_ci | toute chose qui est dans le temps a commencé | g4 : Ct, Com_i, Pc, (b), choix successifs, fin L7 | n3 : Préc_f, H2, un contingent, Com_i ou Cnt_i ; n6 : HT0, Com_i ou Cnt_i ; n8 : Iso, Préc_f, Com_i |
| PI_d | la durée du passé n'est pas bornée | g6 : Réal, Suiv, une chose présente maintenant, fin L4 ; g8 : Us_c, Fin, Suiv, une chose présente maintenant, fin L4 ; g9 : Réal_B, Suiv, une chose présente maintenant, fin L4 ; g10 : Rep, Ct, et l'une de Épu, Réal, Réal_B, ou Us_c avec Fin, fin L4 | n9 : Us, Perm, HT0 ; n10 : Cst |
| Préc | une cause dans le temps précède son effet dans le temps | seule, aucune route trouvée ; g7 : HT0, MC_p, Pr_c, Pc partout, Pn_i | n12 : HT0, MC_p, Cnt_1, H2 |
| Préc_f | Préc, cause et effet étant dans le temps | g2 : MC_p, Pr_c, fin L7 ; g11 ; g12 | n3 : MC_ci, H2, un contingent, Com_i ou Cnt_i ; n4 : Nht, H2, un contingent ; n5 : MC_p, Cnt_1, H2 ; n8 : Iso, MC_ci, Com_i |
| Préc_ε | Préc_f, d'un délai minimal | g1 : « MC_d ou MC_v », Pr_c, fin L7 | à la place de Préc_f, qu'elle entraîne, en n3, n4, n5 et n8 |
| Ct | tout contingent est dans le temps | g4, g10, g13 | aucune route trouvée |
| HT0 | toute chose est dans le temps | g7 : Préc, MC_p, Pr_c, Pc partout, Pn_i | n6 : MC_ci, Com_i ou Cnt_i ; n7 : Com_1, bon ordre ; n9 : PI_d, Us, Perm ; n12 : Préc, MC_p, Cnt_1, H2 |
| Nht | tout être nécessaire est hors du temps | aucune route trouvée | n4 : Préc_f, H2, un contingent ; entraînée par `¬G` |
| H2 (M0, M2) | relue dans le temps | (T29) | n3, n4, n5, n12 ; entraînée par `¬G` |
| Réal | si tout est contingent et si PI_d vaut, rien n'est présent à un instant passé | g6, g10 ; entraînée par `G`, a PI_d pour condition | aucune route trouvée |
| Réal_B | de même, une borne `B` étant commune aux intervalles | g9, g10 ; entraînée par `G` | aucune route trouvée |
| Épu | si PI_d vaut et si tout est contingent, un instant vide précède un instant occupé | g10 ; entraînée par `G`, a PI_d pour condition | aucune route trouvée |
| Suiv | après un instant vide, rien | g6, g8, g9 | aucune route trouvée |
| Rep | de même, si rien n'est hors du temps | g10 | aucune route trouvée |
| Us | aucune chose n'est présente aussi loin qu'on veut dans le passé | aucune route trouvée | n9 : PI_d, Perm, HT0 |
| Us_c | Us, pour les seuls contingents | g8, g10, avec Fin | aucune route trouvée |
| Perm | tout inévitable est présent à tout instant, ou hors du temps | aucune route trouvée | n9 : PI_d, Us, HT0 |
| Iso | toute chose est cause ou effet | aucune route trouvée | n8 : Préc_f, MC_ci, Com_i |
| Cst | si PI_d vaut, toute chose a une cause qui existe | aucune route trouvée | n10 : PI_d ; a PI_d pour condition |
| Fin | le domaine d'une situation est fini | Acyc, E1, Pr_c, Pc, fin L7 (L11, L7) ; g8, g10, avec Us_c | aucune route trouvée |
| Pc_m | la cause est là tant que l'effet y est, ou hors du temps | par Pc, qu'elle entraîne | aucune route trouvée |
| (b_fin), (b_ens) | variantes de (b) | à la place de (b), sans les choix successifs (T43) | aucune route trouvée |
| Choix successifs | une suite infinie se construit pas à pas | g3, g4, g13, et L7, T26 (c), (d), T27, par (b) | aucune route trouvée |
| HTr, ligne 13 | la situation réelle a un temps, dont on parle sans compter les instants parmi les choses | aucune route trouvée | aucune route trouvée |
| Une chose présente maintenant | à un instant donné, une chose est présente dans `r` | g6 : PI_d, Réal, Suiv, fin L4 ; g8 : PI_d, Us_c, Fin, Suiv, fin L4 ; g9 : PI_d, Réal_B, Suiv, fin L4 ; g10 : PI_d, Rep, Ct, Réal, fin L4 | aucune route trouvée |
| Un contingent existe | dans la situation considérée | aucune route trouvée | n3 : Préc_f, MC_ci, H2, Com_i ou Cnt_i ; n4 : Préc_f, Nht, H2 |

Aucune route trouvée où l'une de ces hypothèses, seule, tranche `G`. Témoins, pour chacun des deux camps. Pour Com, Deb_c, Deb_1, MC_d, Fin et Pc_m, modèles 1 et 2 de T6 avec, pour toute chose, un temps qui rend l'hypothèse vraie (Com_2 avec τ1 ; Com_1 avec τ2 ; Deb_1 et Deb_c,1 avec τ1 ; Deb_2 et Deb_c,2 avec τ3) ; pour Cnt_1, τ2, et Cnt_2, τ1 ; PI_d, τ2 ; Préc et ses formes, à vide, la cause étant vide. Pour les hypothèses du débat, T44 ne donne que les témoins de ses routes.

## Com : tout ce qui commence a une cause

Énoncé : dans toute situation `s`, toute chose qui a commencé au sens D25 (i) dans `s` a une cause dans `s`. Deux hypothèses, une par sens ; aucune n'entraîne l'autre (T33 (d)). C'est un universel (O), donc une hypothèse ; aucun ensemble fini d'observations ne l'établit. Si M3-1 bis passe à (i), alors aucun ensemble fini d'observations datées n'établit même qu'une chose nommée ait commencé au sens (1) (T35).

Ce qu'elle donne : T37, T40 à T42. Elle n'est pas Pr_c : Pr_c porte sur les contingents, Com sur ce qui a commencé, et ni l'une n'entraîne l'autre (modèle 2 avec τ2 : Com vraie à vide, Pr_c fausse ; modèle 1 avec τ3 : Pr_c vraie à vide, Com fausse). Cnt_i et Pr_c entraînent Com_i ; Deb_c,i et Com_i entraînent Pr_c.

**Si tu nies Com_i**, tu poses qu'en au moins une situation une chose a commencé sans cause : un fait brut (D6), qui en outre a un premier instant, ou un instant avant lui. Aucune contradiction : modèle 2 avec τ1 pour Com_1, avec τ3 pour Com_2. Coût métaphysique : rien ne donne, dans cette situation, le pourquoi de l'existence de cette chose ; « elle vient de rien » n'en dit pas plus, « rien » n'étant pas une chose dont elle viendrait. **Accepter Com_i coûte aussi** : avec Deb_i, `□¬G` ; avec `G`, aucun être nécessaire n'a jamais commencé (T37 (e)) ; Com_1 avec Préc, Pc et MC_p, une cause hors du temps de `r` (T37 (f)). **Signalée, sert `G` et `¬G`** selon ce qu'on y joint (tableau).

## Deb_c et Deb : ce qui a commencé

Énoncés : dans toute situation, tout contingent qui existe (Deb_c,i), toute chose qui existe (Deb_i), a commencé au sens (i). Deb_i entraîne Deb_c,i.

**Si tu nies Deb_c,i**, tu poses qu'en au moins une situation existe un contingent hors du temps, ou dans le temps sans premier instant (sens 1), ou sans instant qui le précède (sens 2) ; dans chaque cas, il peut avoir une cause. Aucune contradiction : modèle 2 avec τ2 ; avec une cause, au sens (1) : `b` présent à `0`, `a` présent à chaque `1/n`, `b` cause de l'existence de `a`, seconde situation vide. Coût métaphysique : une chose qui peut ne pas exister et qui, là où elle existe, n'a pas de commencement en ce sens. Accepter coûte aussi : tout ce qui existe sans avoir commencé est inévitable ; une seule chose sans commencement en donnerait un. **Signalée, sert `G`** avec les prémisses de g3 et de g5.

**Si tu nies Deb_i**, tu poses qu'en au moins une situation une chose existe qui n'a pas commencé, contingente ou non. Aucune contradiction : même modèle. Coût métaphysique, moindre en contenu que le précédent, la chose pouvant être inévitable : la négation de Deb_i suit de celle de Deb_c,i, non l'inverse. Accepter coûte aussi : rien n'est hors du temps, et, sous (2), rien n'est présent au premier instant. **Signalée, sert `¬G`** avec Com_i (T37 (a)), ou avec Cnt_i.

## Cnt : tout ce qui a commencé est contingent

Énoncé : dans toute situation, toute chose qui a commencé au sens (i) est contingente (D3). Ce qu'elle donne : avec Deb_i dans une situation, aucun inévitable n'existe, donc `□¬G` (RC : tout ce qui existe dans cette situation y a commencé, donc est contingent ; un inévitable y existerait) ; avec Pr_c, Com_i.

**Si tu la nies**, tu poses qu'en au moins une situation un inévitable a commencé. Aucune contradiction : modèle 1 avec τ3 (T32 (a)). Coût métaphysique : une chose qui existe dans toute situation possible, et que des instants y précèdent ou qui y a un premier instant. Accepter coûte aussi : un être nécessaire, s'il en est un, n'a jamais commencé, et des routes vers `¬G` s'ouvrent. **Signalée, sert `¬G`** avec Deb_i, ou avec les prémisses de n3, n5, n6 ou n12 ; seule, elle ne tranche rien.

## HTr : la situation réelle a un temps

Énoncé : `r` a un temps, au sens de D21 (a). Provenance : sceptique, naturaliste. Hypothèse inscrite, retenue à titre provisoire (2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-9, option (i)). Elle se cite là où MC ou PI est affirmée de `r`, avec la ligne 13 des [prémisses](premisses.md) ; T36 (d) n'en a pas besoin, Préc_ε excluant toute cause dans un `r` sans instant.

**Si tu nies HTr**, tu poses que la situation réelle n'a aucun instant, ou que « avant » n'y ordonne pas tous les instants entre eux. Si tu nies qu'elle ait une durée, tu poses que cet ordre n'en porte aucune. Aucune contradiction. Coût métaphysique : rien, dans la situation réelle, n'est avant autre chose, ou l'ordre y est partiel. Accepter coûte aussi : un ordre total est affirmé de la situation réelle, que rien de démontré n'établit. Camp : aucun ; aucune route trouvée dans un sens ni dans l'autre.

## MC et PI : un commencement, un passé sans fin

Ce sont, sur un modèle daté, des énoncés dont chacun est la négation d'un autre (MC_t et PI_s, MC_d et PI_d). Dits de la situation réelle, ce sont des thèses, SOUS HYPOTHÈSES ligne 13 et HTr, une durée étant nommée pour MC_d et PI_d : qui affirme l'une porte sa charge, qui ne tranche pas n'en porte aucune (contrainte 7). M3 n'en pose aucune (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-7, option (a)).

**Si tu nies MC_d**, tu poses PI_d, sous HTr et une durée : pour toute durée, un instant précède maintenant de plus que cette durée. Aucune contradiction (T34). Coût métaphysique : aucun instant du passé n'est le premier, et aucune chose présente à un instant n'y a été la première de toutes si, à tout instant, quelque chose était présent. **Si tu nies PI_d**, tu poses MC_d. Aucune contradiction (T34). Coût métaphysique : une durée majore tout le passé ; si le temps a de plus un premier instant (MC_t), aucun instant ne le précède, et la question « qu'y avait-il avant ? » n'a pas d'objet. Ces deux coûts sont de même genre ; rien de démontré ne les ordonne.

**Si tu nies MC_p** d'une situation, tu poses que rien n'y est dans le temps, ou que toute présence y est précédée d'une autre. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : aucune présence n'y est la première. **Accepter MC_p coûte aussi** : une chose y a été présente sans que rien l'ait été avant ; avec Préc_f, elle n'a aucune cause (T40 (a)). **Signalée, sert `G`** avec les prémisses de g2, g7 ou g11, **et `¬G`** avec celles de n5 ou n12.

**Si tu nies MC_ci** (MC_c de D27, au sens (i)) d'une situation, tu poses qu'une chose y est dans le temps sans y avoir commencé au sens (i). Aucune contradiction : modèle 2 avec τ2, pour les deux sens. Coût métaphysique : une chose présente à des instants, sans commencement en ce sens. **Accepter MC_ci coûte aussi** : aucune chose du temps n'y échappe au commencement en ce sens ; avec Ct, tout contingent qui existe a commencé ; avec HT0, toute chose. **Signalée, sert `G`** avec les prémisses de g4, **et `¬G`** avec celles de n3, n6 ou n8.

**Si tu nies MC_v** d'une situation qui a un temps, tu poses qu'à tout instant une chose est présente, à cet instant ou avant. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : aucun instant n'y précède toute présence. **Accepter MC_v coûte aussi** : un instant est posé avant toute chose du temps, où rien n'est présent ; toute chose qui est dans le temps a donc commencé au sens (2). **Signalée, sert `G`** par « MC_d ou MC_v » (g1) et, à la place de MC_c2, avec les prémisses de g4 ; **et `¬G`**, de même, avec celles de n3, n6 ou n8, au sens (2). Vraie à vide si un temps existe et que rien n'y est présent.

**MC_d, signalée, sert `G`** avec Préc_ε, Pr_c, Pc partout et Pn_i, sur E1 (T36 (d)). **PI_d, signalée** : route vers `G`, g6 ; routes dans les deux sens aussi, g8 à g10, n9 et n10. Deux charges, de même forme. *Du côté de `¬G`* : `¬G`, E1, Pr_c dans `r`, Pc partout, Pn_i et Préc_ε dans `r` entraînent PI_d et la négation de MC_v, donc celles de MC_t et de MC_p (contraposée de T36 (d) ; DÉMONTRÉ SOUS HYPOTHÈSES celles-ci, établi avec observation). *De qui tient U0* : E1, U0 et Préc_ε dans `r` entraînent les mêmes (T36 (e)).

## Préc, Préc_f, Préc_ε : la cause avant l'effet

Énoncés, dans toute situation `s`, pour tout couple où `y` est cause de l'existence de `x`. Préc : si `x` et `y` sont dans le temps de `s`, `y` est présent à un instant qui précède tous ceux de `x`. Préc_f : de même, `x` et `y` étant tous deux dans le temps. Préc_ε : dans toute situation `s`, il existe `ε > 0` tel que, pour tout couple de `s`, `x` et `y` sont dans le temps et `y` est présent à un instant qui précède d'au moins `ε` tous ceux de `x`. Préc_ε entraîne Préc_f, qui entraîne Préc. Ce sont des hypothèses, non une part du sens de « produire », dont la première limite les exclut. `Cause(y, x)` n'est pas daté : Préc ordonne des présences, non un instant où `y` produirait.

**Si tu nies Préc** d'un couple, tu poses qu'à tout instant où la cause est présente, l'effet l'est aussi ou l'a déjà été : présente seulement avec lui, seulement après, ou entre ses présences. Aucune contradiction : T39 (b), (c). Coût métaphysique ; le protocole ne gradue pas, et l'ordre de ces cas n'est pas démontré. **Si tu nies Préc_f** en gardant Préc, tu admets une cause ou un effet hors du temps. Aucune contradiction (modèle de T37 (b)). Coût métaphysique : une production où l'un des deux termes n'est à aucun instant. **Si tu nies Préc_ε** en gardant Préc_f, tu admets des délais aussi courts qu'on veut. Aucune contradiction (T36 (b)). Coût épistémique : aucune mesure ne donne une borne inférieure commune à toutes les causes, et l'affirmer est la charge de qui pose Préc_ε.

Accepter coûte aussi. Préc : un effet dans le temps dont une cause l'est aussi a commencé au sens (2) ; Préc_f et Pr_c donnent Deb_c,2 (DÉMONTRÉ SOUS HYPOTHÈSES Préc_f, Pr_c). Préc_f : aucune cause hors du temps, donc un être nécessaire qui serait cause serait dans le temps ; sous H2, avec `G` et un contingent dans `s`, l'être nécessaire qui en est cause est dans le temps de `s` (T41). Préc_ε, avec E1 et U0 : un passé de durée non bornée. **Camp** : seule, aucune des trois ne tranche `G` ; chacune sert l'un ou l'autre camp, selon ce qu'on y joint (tableau ; pour Préc, g7 et n12). À part : Préc_f entraîne Pc (une chose présente existe, D22) et Acyc (T39 (a)) ; Préc_ε donne (b) avec « MC_d ou MC_v » (T36 (c)).

## Ct, HT0, Nht : ce qui est dans le temps

**Ct** : dans toute situation, tout contingent qui existe est dans le temps. Provenance : théiste. **Si tu la nies**, tu poses qu'en au moins une situation un contingent existe hors du temps. Aucune contradiction : modèle de T37 (c). Coût métaphysique : une chose qui peut ne pas exister et qui n'est présente à aucun instant là où elle existe. Accepter coûte aussi : toute chose hors du temps est inévitable, si bien qu'une seule en donnerait un. **Signalée, sert `G`** avec les prémisses de g4.

**HT0** : dans toute situation, toute chose qui existe est dans le temps. Provenance : théiste ; le brouillon la donnait comme un refus de vocabulaire. HT0 entraîne Ct ; les situations non vides ont alors toutes un temps. **Si tu la nies**, tu poses qu'en au moins une situation une chose existe hors du temps. Aucune contradiction : modèle de T37 (b). Coût métaphysique : une chose existe sans être présente à aucun instant. Accepter coûte aussi : rien n'existe sans temps, et, sous Pc, une cause d'une chose présente au premier instant occupé n'est jamais avant elle ; avec MC_ci, Com_i, E1 et Pc, (b_fin) est fausse, et (b) avec les choix successifs (T42). **Signalée, sert `¬G`** avec celles de n6, n7, n9 ou n12. Sert aussi `G` avec les prémisses de g7.

**Nht** : dans toute situation, tout être nécessaire qui existe est hors du temps. Provenance : théiste, sceptique (le « HT » du sceptique ; un seul nom gardé). **Si tu la nies**, tu poses qu'un être nécessaire existe et est présent à un instant : la négation affirme `G`, et en porte la charge. Aucune contradiction : modèle 1 avec τ1 (T32 (e)). Coût métaphysique : celui de `G`, avec un être nécessaire présent à des instants. Accepter coûte aussi : avec Préc_f, aucun être nécessaire n'est cause. **Signalée, sert `¬G`** avec Préc_f, H2 et l'existence d'un contingent (T41) ; entraînée par `¬G`.

## Réal, Réal_B, Épu : un passé sans fin épuiserait le contingent

- **Réal** (sceptique) : si toute chose de `r` est contingente et si PI_d vaut dans `r`, à un instant passé rien n'est présent.
- **Réal_B** (naturaliste) : il existe une durée `B` telle que, si toute chose de `r` est contingente, tout intervalle passé plus long que `B`, maintenant pouvant en être la fin, compris, contient un instant où rien n'est présent.
- **Épu** (théiste) : dans `r`, si PI_d est vraie et si toute chose est contingente, il y a, avant un instant occupé, un instant où rien n'est présent.

Faiblesse commune : de « chaque contingent peut manquer dans une situation » on ne tire ni « chacun manque à un instant » (T32 (c)), ni « tous manquent au même ».

**Si tu nies l'une d'elles**, tu poses que toute chose de `r` est contingente, donc `Cont` restreinte à `r`, et que quelque chose est présent là où elle voulait un instant vide : pour Réal, à tout instant d'un passé sans fin ; pour Réal_B, sur des intervalles passés aussi longs qu'on veut ; pour Épu, avant tout instant occupé. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : des choses dont chacune peut ne pas exister occupent sans interruption un passé aussi long qu'on veut. Accepter coûte aussi : une régularité sur tout le passé, tirée de ce que chaque chose peut ne pas exister, que rien de démontré n'appuie. **Signalées, servent `G`** : Réal avec les prémisses de g6 ; Réal_B en g9 et g10, Épu en g10. Entraînées par `G`, qui rend leur antécédent faux. Réal et Épu ont PI_d pour condition.

## Suiv, Rep : après un instant vide

- **Suiv** (sceptique) : dans `r`, après un instant où rien n'est présent, rien ne l'est.
- **Rep** (théiste ; le « Suiv′ » du sceptique, mot pour mot) : dans `r`, si rien n'est présent à un instant et si rien n'est hors du temps, rien n'est présent ensuite.

Suiv entraîne Rep. **Si tu nies Suiv**, tu poses que, dans `r`, une chose est présente après un instant vide. Aucune contradiction : modèle 2 avec τ3. Coût métaphysique : une présence que nulle présence ne précède. **Si tu nies Rep**, tu poses de plus que rien n'est hors du temps : même modèle, coût plus lourd, la chose ne pouvant avoir de cause hors du temps qui existe dans `r`. Accepter coûte aussi : Suiv exclut une chose hors du temps qui serait cause d'une chose commençant après un instant vide ; Rep réserve ce cas, et sa conclusion est plus faible. **Signalée, Suiv sert `G`** avec les prémisses de g6 ; Rep, avec les prémisses de g10.

## Us, Us_c : l'éloignement borné

- **Us** (théiste) : dans `r`, aucune chose n'est présente à des instants aussi éloignés qu'on veut dans le passé.
- **Us_c** (théiste) : Us, pour les seuls contingents. Us entraîne Us_c.

**Si tu nies Us**, tu poses qu'une chose de `r` est présente à des instants passés aussi éloignés qu'on veut ; **Us_c**, qu'un contingent l'est. Aucune contradiction : modèle 1 avec τ2 pour Us, modèle 2 avec τ2 pour Us_c. Coût métaphysique : une chose, contingente dans le second cas, sans commencement assignable à une durée finie. Accepter coûte aussi : une borne pour chaque chose, qu'aucun ensemble fini d'observations n'établit. Signalées : Us_c sert `G` (g8, g10), Us sert `¬G` (n9). Aucune mention.

## Perm, Iso, Cst

**Perm** (nommée au débat, C23) : tout inévitable est présent à tout instant, ou hors du temps. **Si tu la nies**, tu admets un inévitable présent à certains instants seulement. Aucune contradiction (T32 (d)). Coût métaphysique : une chose qui ne manque dans aucune situation possible manque à un instant. Accepter coûte aussi : un inévitable du temps n'a commencé au sens (2) dans aucune situation. Signalée : sert `¬G` (n9). Transmise à M4.

**Iso** (sceptique) : toute chose qui existe dans `s` y est cause de l'existence d'une chose, ou effet. **Si tu la nies**, tu poses qu'en au moins une situation une chose existe sans être cause ni effet. Aucune contradiction : modèles 1 et 2 de T6. Coût métaphysique : une chose sans lien de production avec aucune autre. Accepter coûte aussi : aucune situation ne contient une chose seule ; un être nécessaire serait toujours cause. Signalée : sert `¬G` (n8), sans la mention « entraînée par `¬G` ».

**Cst** (nécessitariste) : si PI_d vaut dans `r`, toute chose de `r` y a une cause qui y existe. **Si tu la nies**, tu poses PI_d, et une chose de `r` sans cause qui y existe. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : un passé sans fin n'y donne pas à chaque chose sa cause. Accepter coûte aussi : elle passe de la durée du passé à l'ordre des causes, ce que T39 (c) n'autorise pas. Signalée : sert `¬G` avec PI_d (n10) ; a PI_d pour condition.

## Bon ordre ; premier instant occupé

**Bon ordre** : dans la situation considérée, tout ensemble non vide d'instants a un premier terme. **Si tu le nies**, tu poses un ensemble d'instants sans premier terme. Aucune contradiction : τ2, ou les instants `1/n` et `0`. Coût métaphysique : des instants dont aucun n'est le premier. Accepter coûte aussi : MC_t, et l'exclusion de toute descente infinie d'instants, même bornée. Il sert `¬G` avec HT0 et Com_1 (n7) ; `G` avec Ct et Com_1 (g13). **Premier instant occupé** : le temps de `r` a un premier instant, et une chose y est présente. **Si tu le nies**, tu poses que le temps de `r` n'a pas de premier instant, ou que rien n'y est présent. Aucune contradiction : τ2, τ3. Coût métaphysique : celui de PI_s, ou un temps vide. Il entraîne MC_t et MC_p ; il sert `G` avec Deb_c,2, Pn_i, Pc partout et (b_L4) (g5).

## Fin

Énoncé : le domaine de toute situation est fini (« dans `r` » : celui de la situation réelle). Provenance : M2, qui la nomme sans l'inscrire ([m2-bilan](../m2/bilan.md), décision 8). Aucun ensemble fini d'observations ne l'établit : ajouter une infinité d'objets sans nom, sans cause ni effet, garde toute observation (L8).

**Si tu la nies**, tu poses qu'en au moins une situation une infinité de choses existent. Aucune contradiction : modèle de T36 (a). Coût métaphysique : un nombre de choses que rien ne majore ; nombre et ensemble restent au langage d'analyse (F1, §1), et les nombres eux-mêmes n'y comptent que s'ils existent (Nb, M6). Accepter coûte aussi : avec Acyc, aucune régression infinie de causes, et U0 fausse dans toute situation non vide ; sous D21 (b), aucun passé d'une infinité d'instants (L11). **Signalée, sert `G`** avec Acyc, Pr_c, Pc partout et Pn_i, sur E1, sans les choix successifs. Miroir : aucune route trouvée où Fin serve `¬G`.

## Pc dans le temps ; Pc_m

Pc garde son énoncé ; le complément D8 (a) en change la portée (T38). Pc et Pc_m sont inscrites toutes deux, distinctes (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-5, option (c)). **Pc_m** : dans toute situation `s`, si `y` est cause de l'existence de `x`, `y` existe dans `s` et, si `x` est dans le temps de `s`, `y` est présent à chaque instant où `x` l'est, ou est hors du temps de `s`. Pc_m entraîne Pc.

**Si tu nies Pc_m** en gardant Pc, tu admets qu'un effet dure après sa cause, ou qu'il commence sans elle. Aucune contradiction (T38 (a)). Coût : aucun de démontré ; si M3-1 bis passe à (i), alors `Cause(a, b)` et `Avant(a, b)` observés ensemble établiraient cette négation sous réserve (T38 (c)). Accepter coûte aussi : ce dont dépend une chose présente l'accompagne à chaque instant, de proche en proche, jusqu'à un terme hors du temps (T38 (e)) ; jointe à Préc_f, elle veut la cause présente avant et pendant. **Signalée, sert `G`** par Pc, qu'elle entraîne, avec les prémisses de L7. À part : elle est exposée à une épreuve que Pc, sous D8 (a), ne craint que jointe à HT0.

## (b), (b_fin), (b_ens) ; les choix successifs

(b) est gardée telle quelle ; deux variantes sont inscrites (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-11, option (i)). « Chose » s'y lit comme dans (b), sans condition d'existence.

- **(b_fin)** (nécessitariste) : dans toute situation `s`, toute chose qui existe dans `s` ne dépend de rien dans `s`, ou y est reliée, par une suite finie de choses dont chacune dépend de la suivante dans `s`, à une chose qui n'y dépend de rien.
- **(b_ens)** (vérificateur) : dans toute situation `s`, tout ensemble non vide de choses en contient une qui n'a, dans `s`, aucune cause dans cet ensemble.

Rapports entre les trois, preuves et épreuves : T43.

**Si tu nies (b_fin)**, tu poses qu'en au moins une situation une chose dépend d'une autre sans qu'aucune suite finie la relie à une chose qui ne dépend de rien. **Si tu nies (b_ens)**, tu poses un ensemble non vide dont chaque membre a une cause dans l'ensemble. Aucune contradiction : modèle de T36 (a), pour l'une et l'autre. Coût métaphysique : une dépendance dont aucun terme n'est le dernier. Accepter coûte aussi : avec E1 et Pc, l'une et l'autre rendent U0 fausse. **Signalées, servent `G`** à la place de (b), avec les autres prémisses de L7, sans les choix successifs. Miroir : aucune route trouvée où l'une serve `¬G`.

**Choix successifs** : si toute chose d'un ensemble non vide est en relation avec une chose de cet ensemble, il existe une suite infinie de choses de l'ensemble dont chacune est en relation avec la suivante. Provenance : laissé ouvert par M2. HYPOTHÈSE, à admettre ou non par l'utilisateur ; portée au statut de chaque résultat qui l'emploie (retenu à titre provisoire, 2026-12-23 : [décisions provisoires](../../methode/decisions-provisoires.md), M3-12, option (i)).

**Si tu la nies**, tu poses qu'il existe un ensemble non vide où toute chose est en relation avec une autre, sans suite infinie qui les parcoure. Aucune contradiction avec le socle. Coût épistémique : les preuves qui prolongent une suite pas à pas sont à refaire avec (b_fin) ou (b_ens). Accepter coûte aussi : on affirme une suite que rien ne permet d'écrire. **Signalée, du côté de `G`**, avec (b) et les autres prémisses de L7 ; la clause 4 de « sert » n'y est pas établie (T44). Miroir : aucune route vers `¬G` trouvée qui l'emploie. T36 (d) atteint un inévitable sans ce principe ; L7, avec (b), non.

## Une chose présente maintenant ; un contingent existe

Deux prémisses de T44, inscrites après le [recontrôle](tour2/verificateur-recontrole.md), avec les mêmes réserves que les autres : ni admises, ni proposées comme axiomes.

**Une chose présente maintenant** : à un instant donné de `r`, une chose est présente. Provenance : sceptique. Sans enregistrement donné, « maintenant » n'a pas d'emploi (D23) : y lire « un instant donné ». Sous M3-1 bis (ii), ce n'est pas une observation ; si M3-1 bis passe à (i), alors elle en est une. **Si tu la nies**, tu poses que rien n'est présent à l'instant donné. Aucune contradiction : `a` contingent, hors du temps, instants de τ2 vides. Coût métaphysique : à cet instant, rien de ce qui existe n'est là. Accepter coûte aussi : un instant est affirmé de la situation réelle, donc la ligne 13 et un temps non vide. **Signalée, sert `G`** avec les prémisses de g6, g8, g9, et de g10 avec Réal.

**Un contingent existe**, dans la situation considérée (n3, n4). Provenance : nécessitariste. **Si tu la nies**, tu poses que tout ce qui existe est inévitable. Aucune contradiction : modèle 1. Coût métaphysique : rien de ce qui existe n'aurait pu manquer. Accepter coûte aussi : on affirme d'une chose qu'elle aurait pu manquer. **Signalée, sert `¬G`** avec les prémisses de n3 ou de n4.

## Hypothèses de M2, relues dans le temps

- **(b)** : une régression infinie de causes n'est ni entraînée ni exclue par un passé sans fin (T36 (a)) ; le passage demande un délai minimal (T36 (c)).
- **Pr_c, Pr_i** : « MC_d ou MC_v » et Préc_ε donnent, avec E1, une chose sans cause dans `r`, dont Pr_c et Pr_i décident la classe, comme Pc et (b) le font dans T26 (c) ; MC_p et Préc_f la donnent sans délai (T40). Le temps ne déplace pas la charge : poser Pr_i engage toujours à `□¬G`, poser Pr_c ne donne `G` qu'avec Pn_i et Pc partout. La comparaison d'ensemble est à M9.
- **H2** : jointe à Préc_f, elle met dans le temps l'être nécessaire dont elle fait une cause (T41).
- **Acyc** : T39 ; son statut ne change pas. Elle sert `G` avec Fin (L11), puis les prémisses de L7.
- **U0** : avec E1, elle veut, sous Acyc, une infinité de choses (M2), sous Préc_ε, un passé de durée non bornée (T36 (e)).
- **La prémisse de possibilité** : aucune route nouvelle sans hypothèse (L10). Vers `◇G`, les routes g1 à g13 ; vers `◇¬G`, les routes n1 à n12 (T44).
