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

Aucune n'est admise, aucune n'est proposée comme axiome (contrainte 8 du [protocole](../../methode/protocole.md)). Pour chacune : énoncé, provenance, ce qu'elle donne, paragraphe de refus, coût de l'acceptation, camp. Les hypothèses déjà au registre gardent leur paragraphe ([m0-hypotheses](../m0/hypotheses.md), [m2-hypotheses](../m2/hypotheses.md)). Provenance commune, sauf mention : formalisateur (M3), prémisses que demandent les arguments examinés. Résultats cités : [résultats](resultats.md), sauf mention. L'indice `i` vaut 1 ou 2 selon le sens de « commencer » (D25).

## Tableau des camps

| Hypothèse | Énoncé, en bref | Seule | Sert G, avec | Sert ¬G, avec |
|---|---|---|---|---|
| Com_i | tout ce qui a commencé a une cause | ne tranche rien | Deb_c,i, Pc, (b), Pn_i, E1 (T37 (b)) | Deb_i (T37 (a)) |
| Deb_c,i | tout contingent qui existe a commencé | ne tranche rien | Com_i et les mêmes (T37 (b)) | néant démontré |
| Deb_i | toute chose qui existe a commencé | ne tranche rien | néant démontré | Com_i (T37 (a)) ; Cnt_i |
| Cnt_i | tout ce qui a commencé est contingent | ne tranche rien | avec Pr_c, donne Com_i, sans route propre | Deb_i |
| MC_d | la durée du passé est bornée | ne tranche rien (T31) | Préc_ε, Pr_c, Pc, Pn_i, E1 (T36 (d)) | néant démontré |
| PI_d | la durée du passé n'est pas bornée | ne tranche rien (T31) | néant démontré | néant démontré : elle est la conséquence, non la prémisse, de U0 et de Préc_ε (T36 (e)) |
| Préc, Préc_f, Préc_ε | la cause précède l'effet ; les deux dans le temps ; d'un délai minimal | ne tranche rien | Préc_f donne Pc et Acyc ; Préc_ε avec MC_d donne (b) | néant démontré |
| Fin | le domaine d'une situation est fini | ne tranche rien | Acyc, qui donne avec elle (b) (L11) | néant démontré |
| Pc_m | la cause est là tant que l'effet y est, ou hors du temps | ne tranche rien | entraîne Pc | néant démontré |

« Ne tranche rien » : pour Com, Deb_c, Deb_1, MC_d, Fin et Pc_m, modèles 1 et 2 de T6 avec, pour toute chose, un temps qui rend l'hypothèse vraie (Com_2 avec τ1 ; Com_1 avec τ2 ; Deb_1 et Deb_c,1 avec τ1 ; Deb_2 et Deb_c,2 avec τ3) ; pour Cnt_1, τ2, et Cnt_2, τ1 ; PI_d, τ2 ; Préc et ses formes, à vide, la cause étant vide.

## Com : tout ce qui commence a une cause

Énoncé : dans toute situation `s`, toute chose qui a commencé au sens D25 (i) dans `s` a une cause dans `s`. Deux hypothèses, une par sens ; aucune n'entraîne l'autre (T33 (d)). L'expérience courante en montre des cas ; un universel tiré de cas observés est un universel (O), donc une hypothèse.

Ce qu'elle donne : T37. Elle n'est pas Pr_c : Pr_c porte sur les contingents, Com sur ce qui a commencé, et ni l'une n'entraîne l'autre (modèle 2 avec τ2 : Com vraie à vide, Pr_c fausse ; modèle 1 avec τ3 : Pr_c vraie à vide, Com fausse). Cnt_i et Pr_c entraînent Com_i ; Deb_c,i et Com_i entraînent Pr_c.

**Si tu nies Com_i**, tu poses qu'en au moins une situation une chose a commencé sans cause : un fait brut (D6), qui en outre a un premier instant, ou un instant avant lui. Aucune contradiction : modèle 2 avec τ1 pour Com_1, avec τ3 pour Com_2. Coût métaphysique : rien ne donne, dans cette situation, le pourquoi de l'existence de cette chose ; « elle vient de rien » n'en dit pas plus, « rien » n'étant pas une chose dont elle viendrait. **Accepter Com_i coûte aussi** : avec Deb_i, `□¬G` ; avec `G`, aucun être nécessaire n'a jamais commencé (T37 (e)) ; Com_1 avec Préc, Pc et un premier instant occupé, une cause hors du temps (T37 (f)). **Signalée, sert G et ¬G** selon ce qu'on y joint.

## Deb_c et Deb : ce qui a commencé

Énoncés : dans toute situation, tout contingent qui existe (Deb_c,i), toute chose qui existe (Deb_i), a commencé au sens (i). Deb_i entraîne Deb_c,i.

**Si tu nies Deb_c,i**, tu poses qu'en au moins une situation un contingent existe hors du temps, ou dans le temps sans avoir commencé. Aucune contradiction : modèle 2 avec τ2. Coût métaphysique : une chose qui pourrait ne pas exister, sans que rien l'ait précédée. Accepter coûte aussi : tout ce qui existe sans avoir commencé est inévitable ; une seule chose sans commencement en donnerait un. **Signalée, sert G** : avec Com_i, elle donne Pr_c (T37 (b)).

**Si tu nies Deb_i**, tu poses qu'en au moins une situation une chose existe qui n'a pas commencé, contingente ou non. Aucune contradiction : même modèle. Coût métaphysique, moindre en contenu que le précédent, la chose pouvant être inévitable : la négation de Deb_i suit de celle de Deb_c,i, non l'inverse. Accepter coûte aussi : rien n'est hors du temps, et, sous (2), rien n'est présent au premier instant. **Signalée, sert ¬G** : avec Com_i (T37 (a)), ou avec Cnt_i (ci-dessous).

## Cnt : tout ce qui a commencé est contingent

Énoncé : dans toute situation, toute chose qui a commencé au sens (i) est contingente (D3). Ce qu'elle donne : avec Deb_i dans une situation, aucun inévitable n'existe, donc `□¬G` (RC : tout ce qui existe dans cette situation y a commencé, donc est contingent ; un inévitable y existerait) ; avec Pr_c, Com_i.

**Si tu la nies**, tu poses qu'en au moins une situation un inévitable a commencé. Aucune contradiction : modèle 1 avec τ3 (T32 (a)). Coût métaphysique : une chose qui existe dans toute situation possible, et que des instants y précèdent ou qui y a un premier instant. Accepter coûte aussi : un être nécessaire, s'il en est un, n'a jamais commencé, et une route vers `¬G` s'ouvre. **Signalée, sert ¬G** avec Deb_i ; seule, elle ne tranche rien.

## MC et PI : un commencement, un passé sans fin

Ce sont des thèses sur la situation réelle, chacune la négation d'une autre (MC_t et PI_s, MC_d et PI_d) : qui affirme l'une porte sa charge, qui ne tranche pas n'en porte aucune (contrainte 7). Aucun ensemble fini d'observations datées ne les tranche (T35).

**Si tu nies MC_d**, tu poses PI_d : pour toute durée, un instant précède maintenant de plus que cette durée. Aucune contradiction (T34). Coût métaphysique : aucun instant du passé n'est le premier, et aucune chose présente à un instant n'y a été la première de toutes si, à tout instant, quelque chose était présent. **Si tu nies PI_d**, tu poses MC_d. Aucune contradiction (T34). Coût métaphysique : une durée majore tout le passé ; si le temps a de plus un premier instant (MC_t), aucun instant ne le précède, et la question « qu'y avait-il avant ? » n'a pas d'objet. Ces deux coûts sont de même genre ; rien de démontré ne les ordonne. **MC_d, signalée, sert G** avec Préc_ε (T36 (d)) ; PI_d ne sert aucun camp de façon démontrée, mais elle est la charge de qui tient U0 et Préc_ε (T36 (e)).

## Préc, Préc_f, Préc_ε : la cause avant l'effet

Énoncés, dans toute situation `s`, pour tout couple où `y` est cause de l'existence de `x` : Préc, si `x` et `y` sont dans le temps de `s`, `y` est présent à un instant qui précède tous ceux de `x` ; Préc_f, de même, `x` et `y` étant tous deux dans le temps ; Préc_ε, Préc_f, l'instant précédant d'au moins `ε` tous ceux de `x`, le même `ε > 0` pour tous les couples. Préc_ε entraîne Préc_f, qui entraîne Préc. Ce sont des hypothèses, non une part du sens de « produire », dont la première limite les exclut.

**Si tu nies Préc**, tu poses qu'une cause, dans le temps comme son effet, n'est présente à aucun instant avant lui : elle est simultanée, ou postérieure. Aucune contradiction : T39 (b), (c). Coût métaphysique, faible si l'on n'admet que la simultanéité, plus lourd si l'on admet la postériorité ; le protocole ne gradue pas, et l'ordre de ces deux cas n'est pas démontré. **Si tu nies Préc_f** en gardant Préc, tu admets une cause ou un effet hors du temps. Aucune contradiction (modèle de T37 (b)). Coût métaphysique : une production où l'un des deux termes n'est à aucun instant. **Si tu nies Préc_ε** en gardant Préc_f, tu admets des délais aussi courts qu'on veut, ou nuls à la limite. Aucune contradiction (T36 (b)). Coût épistémique : aucune mesure ne donne une borne inférieure commune à toutes les causes, et l'affirmer est la charge de qui pose Préc_ε.

Accepter coûte aussi. Préc_f : aucune cause hors du temps, donc un être nécessaire qui serait cause serait dans le temps ; sous H2_d ou H2_s, `G` et un contingent dans `s`, l'être nécessaire qui en est cause est dans le temps de `s`. Préc_ε, avec E1 et U0 : un passé de durée non bornée. **Signalées, servent G** : Préc_f entraîne Pc (une chose présente existe, D22) et Acyc (T39 (a)) ; Préc_ε donne (b) avec MC_d (T36 (c)). Elles coûtent en même temps à qui tient un être nécessaire hors du temps.

## Fin

Énoncé : le domaine de toute situation est fini (« dans `r` » : celui de la situation réelle). Provenance : M2, qui la nomme sans l'inscrire ([m2-bilan](../m2/bilan.md), décision 8). Aucun ensemble fini d'observations ne l'établit : ajouter une infinité d'objets sans nom, sans cause ni effet, garde toute observation (L8).

**Si tu la nies**, tu poses qu'en au moins une situation une infinité de choses existent. Aucune contradiction : modèle de T36 (a). Coût métaphysique : un nombre de choses que rien ne majore ; nombre et ensemble restent au langage d'analyse (F1, §1), et les nombres eux-mêmes n'y comptent que s'ils existent (Nb, M6). Accepter coûte aussi : avec Acyc, aucune régression infinie de causes, et U0 fausse dans toute situation non vide ; sous D21 (b), aucun passé d'une infinité d'instants (L11). **Signalée, sert G** avec Acyc.

## Pc dans le temps ; Pc_m

Pc garde son énoncé ; le complément D8 (a) en change la portée (T38). **Pc_m** : dans toute situation `s`, si `y` est cause de l'existence de `x`, `y` existe dans `s` et, si `x` est dans le temps de `s`, `y` est présent à chaque instant où `x` l'est, ou est hors du temps. Pc_m entraîne Pc.

**Si tu nies Pc_m** en gardant Pc, tu admets qu'un effet dure après sa cause, ou qu'il commence sans elle. Aucune contradiction (T38 (a)). Coût : aucun de démontré ; `Cause(a, b)` et `Avant(a, b)` observés ensemble établiraient cette négation sous réserve (T38 (c)). Accepter coûte aussi : elle est exposée à cette observation ; jointe à Préc_f, elle veut la cause présente avant et pendant. **Signalée, sert G** : elle entraîne Pc.

## Hypothèses de M2, relues dans le temps

- **(b)** : une régression infinie de causes n'est ni entraînée ni exclue par un passé sans fin (T36 (a)) ; le passage demande un délai minimal (T36 (c)).
- **Pr_c, Pr_i** : MC_d et Préc_ε donnent, avec E1, une chose sans cause dans `r`, dont Pr_c et Pr_i décident la classe, comme Pc et (b) le font dans T26 (c). Le temps ne déplace pas la charge : poser Pr_i engage toujours à `□¬G`, poser Pr_c ne donne `G` qu'avec Pn_i et Pc partout. La comparaison d'ensemble est à M9.
- **Acyc** : T39 ; son statut ne change pas.
- **U0** : avec E1, elle veut, sous Acyc, une infinité de choses (M2), sous Préc_ε, un passé de durée non bornée (T36 (e)).
- **La prémisse de possibilité** : aucune route nouvelle sans hypothèse (L10). Vers `◇G`, T36 (d) et T37 (b), par L7 ; vers `◇¬G`, T37 (a), et Cnt_i avec Deb_i.
