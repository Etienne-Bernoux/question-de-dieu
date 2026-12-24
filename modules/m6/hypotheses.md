---
title: "Question de Dieu : M6, hypothèses examinées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, hypotheses]
status: draft
updated: 2026-12-24
---

# Hypothèses examinées en M6

Écrites par le formalisateur, non encore attaquées. Statut commun : **hypothèse inscrite, non admise**. Provenance commune, sauf mention : formalisateur, M6. Trois seulement ont leur origine chez l'utilisateur : H1, Nb, et Vid, qui est une lecture de sa remarque et non son texte. Résultats cités : [résultats](resultats.md). Définitions : [définitions](definitions.md).

Une hypothèse se lit dans la situation réelle `r`, sauf mention « partout ». « Une chose », « quelque chose » : qui existe dans la situation dite.

## « Sert » et « route démontrée vers »

« `P` **sert** `X` avec `Γ` », `X` étant `G` ou `¬G`, garde le sens (r) ([m3-hypothèses](../m3/hypotheses.md)) : prémisses inscrites avec leur refus, route démontrée, modèle commun, aucune prémisse superflue. Pour toute autre cible on écrit « route démontrée vers ». « Équivaut à `X` sous `Γ` » se prend à la lettre, comme en M5 : `Γ` et `P` donnent `X`, et `X` seul entraîne `P`.

« **Le lot** » : Pr_c dans `r`, Pc partout, Pn_i. « L7 » : Pr_c, (b), choix successifs, Pc partout, Pn_i.

## Table des camps

La liste de (r) se lit au commit **c07c6b2**, antérieur au brouillon de M6 ; l'énoncé propre de chaque ligne compte comme inscrit.

### A. À ce commit : ce que servirait l'admission d'un énoncé de M6

| Énoncé admis | Sert | Avec | Résultat |
|---|---|---|---|
| H1_u | `G` | Pn_i, Pc partout, (b_L4) | T74 (a) ; la validité n'y travaille pas, l'existence partout suffit |
| H1_p ; Vid ; En | `G` | (c′_tot), Pn_i, Pc partout, (b_L4) | T74 (b) ; elles y tiennent la place de `¬`Sv |
| Exfs (soit `¬`Fidep) | `G` | Pr_c, Pc partout, Pn_i | T79 (e) ; la fiabilité n'y travaille pas, « une chose sans cause » suffit |
| `¬`Pd ; `¬`NecK ; `¬`Gar_d ; `¬`Gar_0 ; `¬`Dv ; `¬`Min′ ; `¬`Vrc ; `¬`Ord ; `¬`NF | `G` | rien : chacune affirme un être nécessaire | sens de l'énoncé |
| `¬`K_0 ; `¬`Po_c | `G` | Pn_i, Pc partout, (b_L4) | chacune affirme un inévitable ; L4 |
| `¬`Min | `¬G` | rien : elle affirme `¬G` | sens de l'énoncé |
| NecK, pour les nombres (« tout être nécessaire est un nombre ») | `¬G` | Nb | T75 (b) ; personne ne la tient |
| tous les autres | aucun camp | leurs routes demandent une autre hypothèse de M6 | table B |

### B. Avec les hypothèses de M6, toutes « à part »

| Énoncé | Sert | Avec |
|---|---|---|
| Exf | **les deux** | `G` : Gar et Gar_n ; Sds et Dn ; Min ; Min_P. `¬G` : Gar_d et Gar_0 ; Min′ |
| H1_r | `G` | Po_n |
| Po_n | `G` | H1_r |
| K_e, K_i, K_c | `G` | l'une avec les deux autres ; K_e et K_i aussi sans K_c, avec Pn_i, Pc partout, (b_L4) |
| Gar, Gar_n ; Sds, Dn ; Min ; Min_P | `G` | Exf, et sa compagne |
| Pd, Po_c | `¬G` | l'une avec l'autre |
| NecK, K_0 | `¬G` | l'une avec l'autre |
| K_p | `¬G` | NecK et H3_L ; elle donne aussi `¬`H3_L (table D) |
| Gar_d, Gar_0 ; Min′ | `¬G` | Exf, et sa compagne |
| Exfc, Dv, Sh | `¬G` | ensemble |
| Exe, Vrc, Ord | `¬G` | Exe et Vrc avec H3_K ; les trois ensemble ; Exe et Ord avec non-H3_K |
| Exh, Tri | **les deux** | ensemble, elles donnent Exf (T78 (c)) |
| NF, Fidep | `¬G` | l'une avec l'autre |
| Mth, Exr, K_t, Or_Fi, Or_Er, Rj | aucun trouvé | |

### C. Mentions, des deux côtés

- **Équivaut à `G`** : Min, sous Exf.
- **Équivaut à `¬G`** : Min′, sous Exf ; Gar_d, sous Exf et Gar_0 ; Gar_0, sous Exf et Gar_d ; Dv, sous Exfc et Sh ; Pd, sous Po_c ; NecK, sous K_0 ; NF, sous Fidep ; Vrc, sous Exe et H3_K, ou sous Exe et Ord ; Ord, sous Exe et Vrc, ou sous Exe et non-H3_K.
- **Équivaut à « il existe un être nécessaire Pers_K »** : Min_P, sous Exf.

La liste est plus longue du côté de `¬G`, parce que tout énoncé qui commence par « s'il existe un être nécessaire » ou « tout être nécessaire » est vrai quand il n'y en a pas. Cela tient à l'écriture : « s'il n'existe aucun être nécessaire, toute fiabilité a un garant », plus faible que Gar, suffirait à T79 (a) et serait vraie si `G`. Qui conclut par une telle prémisse lui doit un appui pris ailleurs que dans sa conclusion.

### D. Routes démontrées vers les autres cibles

| Cible | Prémisses | Résultat |
|---|---|---|
| aucune situation n'est vide (`¬`Sv) | H1_p ; ou Vid ; ou En | T72, T73 |
| un inévitable existe | H1_u | T73 |
| il existe un être nécessaire non personnel (`¬`H3_L) | K_e, K_i, K_c, K_p | T75 (c) |
| dans toute situation, une chose en connaît une autre | K_e, K_i, K_t | T75 (d) |
| Exf | `G`, H3_K, Vrc, Exr ; ou `G`, non-H3_K, Ord, Exr ; ou Exh, Tri | T78 |
| un être nécessaire est fiable ; un être nécessaire erre | Exf, Or_Fi, L7 ; Exe, Or_Er, L7 | T84 |

## Logique et mathématiques

**H1_r.** Une chose porte la validité de la logique. **Si tu la nies**, la logique vaut sans tenir à rien de ce qui existe. Aucune contradiction : modèle 1, `Porte` vide. Coût épistémique : sa validité est un fait dernier. **Accepter coûte aussi** : il faut dire ce que « tenir à » veut dire, puisque aucun sens du cadre ne convient (D45). Camp : `G`, avec Po_n, à part.

**H1_p** (partout). Dans toute situation, une chose qui y existe porte la validité de la logique. **Si tu la nies**, dans une situation au moins la logique vaut sans porteur. Aucune contradiction : modèle 2. Coût épistémique, le même. **Accepter coûte aussi** : aucune situation n'est vide (T73), ce qui est une thèse métaphysique. Camp : `G`, table A.

**H1_u.** Une même chose existe et porte la validité de la logique dans toute situation. **Si tu la nies**, ou bien elle ne tient à rien quelque part, ou bien elle tient à des choses différentes. Aucune contradiction : modèle 2. Coût épistémique. **Accepter coûte aussi** : on affirme un inévitable, ce que rien n'établit. Camp : `G`, table A.

**Vid** (partout ; lecture (ii) de la remarque de l'utilisateur). Dans une situation vide, une vérité logique au moins ne serait pas vraie. **Si tu la nies**, la logique vaut dans une situation vide. Aucune contradiction : modèle 2. Coût métaphysique : du vrai là où il n'y a rien. **Accepter coûte aussi** : avec N, elle revient à dire qu'aucune situation n'est vide ; et, si l'on refuse N, « cette situation est vide » n'y serait peut-être pas vrai non plus. Camp : `G`, table A.

**En** (partout). Là où un énoncé est vrai, une chose de sorte `Énoncé` existe. **Si tu la nies**, un énoncé est vrai quelque part sans qu'aucun énoncé y soit une chose : c'est ce que dit D44. Aucune contradiction : modèle 2. Coût métaphysique : une vérité sans rien qui soit vrai. **Accepter coûte aussi** : toute situation contient alors un énoncé, qui s'ajoute aux choses. Camp : `G`, table A.

**Mth.** Toute vérité mathématique, même si elle n'est pas une vérité logique, est vraie dans toute situation. **Si tu la nies**, une vérité mathématique aurait pu être fausse. Aucune contradiction connue dans le cadre ; coût épistémique. **Accepter coûte aussi** : N ne la donne pas, c'est une prémisse de plus. Camp : aucun trouvé.

**Po_n.** Ce qui porte la validité de la logique est nécessaire. Motif allégué : ce qui vaut partout ne peut tenir à ce qui peut manquer. **Si tu la nies**, une chose non nécessaire la porte ici. Aucune contradiction : modèle 2, `Porte(a)`. Coût métaphysique : une validité sans exception tient à ce qui peut manquer, et tient ailleurs à autre chose, ou à rien. **Accepter coûte aussi** : le motif passe de « partout, quelque chose » à « quelque chose, partout ». Camp : `G`, avec H1_r, à part.

**Po_c** (miroir). Ce qui porte la validité de la logique est contingent. Vraie aussi si rien ne la porte. **Si tu la nies**, un inévitable la porte. Aucune contradiction : modèle 1, `Porte(a)`. Coût métaphysique : quelque chose existe dans toute situation. **Accepter coûte aussi** : la logique vaudrait encore si rien de ce qui la porte n'existait ; dire alors ce que « porter » ajoute. Camp : `¬G`, avec Pd, à part.

**Pd** (miroir). S'il existe un être nécessaire, un être nécessaire porte la validité de la logique. **Si tu la nies**, un être nécessaire existe et la logique ne tient pas à lui. Aucune contradiction : modèle 1, `Porte` vide. Coût épistémique : deux termes derniers, lui et la logique, sans lien. **Accepter coûte aussi** : D2 n'en dit rien, c'est une thèse de plus sur un être nécessaire. Vraie si `¬G`. Camp : `¬G`, avec Po_c, à part.

**H1′** ([registre](../../socle/registre.md)) reste ce qu'il est : « tout être nécessaire est nécessaire au sens logique » sert `¬G` par T9, dont la condition tient encore (T75 (f)).

## Sortes de choses

`K` : abstrait, énoncé, loi, valeur, nombre, ou une autre sorte. Chaque hypothèse s'inscrit pour chaque `K` à part.

**K_e.** Dans une situation possible, une chose de sorte `K` existe. **Si tu la nies**, il n'y en a nulle part ; pour les nombres, c'est Nb. Aucune contradiction : modèle 1, `K` vide. Coût épistémique : redire sans ces choses ce que « il existe un nombre premier pair » a l'air d'affirmer ; pour les nombres, F1 le fait déjà. **Accepter coûte aussi** : des choses que rien ne montre. Camp : `G`, avec K_i et K_c, à part.

**K_i** (partout). Une chose de sorte `K` qui existe quelque part existe dans toute situation. **Si tu la nies**, un abstrait peut manquer. Aucune contradiction : modèle 2, `K(a)`. Coût métaphysique : dire ce qui fait qu'il est là ou non. **Accepter coûte aussi** : aucune situation n'est vide dès que K_e. Camp : `G`, avec K_e et K_c, à part.

**K_c** (partout). Une chose de sorte `K` n'a de cause dans aucune situation. **Si tu la nies**, un abstrait est produit, par exemple un énoncé par qui le pense. Aucune contradiction : `{a, b} / {a}`, `b → a` dans `r`, `K(a)`. Coût épistémique : dire comment on produit un abstrait. **Accepter coûte aussi** : son existence n'a aucune raison (T12), donc c'est un fait brut (D6) ou un être nécessaire. Camp : `G`, avec K_e et K_i, à part.

**Abs**, au registre, dit qu'un abstrait existe partout et n'y dépend de rien. Avec D46, elle revient à « un abstrait est nécessaire » : c'est ce que K_e, K_i et K_c donnent, en trois prémisses qu'on peut refuser séparément.

**NecK** (miroir). Tout être nécessaire est de sorte `K`. Pour « abstrait » : il n'y a de nécessaire que des abstraits. **Si tu la nies**, un être nécessaire n'est pas un abstrait. Aucune contradiction : modèle 1, `K` vide. Coût métaphysique : du concret qui ne peut pas manquer. **Accepter coûte aussi** : D2 ne dit rien de la sorte d'un être nécessaire. Vraie si `¬G`. Camp : `¬G`, avec K_0, à part.

**K_0** (miroir, partout). Aucune chose de sorte `K` n'est inévitable. Vraie s'il n'y en a pas, ou si toutes peuvent manquer. **Si tu la nies**, un abstrait existe partout. Aucune contradiction : modèle 1, `K(a)`. Coût métaphysique : une chose que rien n'aurait pu empêcher. **Accepter coûte aussi** : si l'on admet des nombres comme choses, il faut dire quand ils manqueraient. Camp : `¬G`, avec NecK, à part.

**K_p.** Aucune chose de sorte `K` n'est personnelle, au sens dit (Pers_L). **Si tu la nies**, un énoncé, un nombre connaît ou choisit. Aucune contradiction : modèle 1, `K(a)`, `Connaît(a, a)`. Coût épistémique : le mot « abstrait » ne sépare plus ce qu'on voulait séparer. **Accepter coûte aussi** : rien dans D46 ne le donne. Camp : `¬G`, avec NecK et H3_L, à part ; route vers `¬`H3_L.

**K_t** (partout). Là où une chose de sorte `K` existe, une chose qui existe la connaît. **Si tu la nies**, un énoncé existe sans être pensé. Aucune contradiction : modèle 1, `K(a)`. Coût métaphysique. **Accepter coûte aussi** : partout où il y a un énoncé, il faut alors une pensée. Camp : aucun ; elle ne donne pas *une même* pensée (T75 (d)).

## Ce qui raisonne

**Exr.** Une chose raisonne. **Si tu la nies**, personne ne juge, toi compris. Pas de contradiction dans un modèle (modèle 1). Mais l'affirmer est un jugement : contradiction logique, performative. Camp : aucun trouvé.

**Exf.** Une chose est fiable, au sens Fi_J. **Si tu la nies**, plus aucun jugement d'ensemble ne mérite confiance, le tien compris. Aucune contradiction : modèle 2, `Erre(a)`, et T83 (d) dit exactement ce qui se contredit. Coût épistémique, le plus lourd du module. **Accepter coûte aussi** : on ne l'établit pas sans s'en servir (T82). Camp : **les deux**.

**Exfc.** Une chose contingente est fiable. Entraîne Exf. **Si tu la nies**, seul un inévitable est fiable. Aucune contradiction : modèle 1, `Fiable(a)`. Coût épistémique : nous ne le serions que si nous ne pouvions pas manquer. **Accepter coûte aussi** : aucune observation ne donne la contingence (T23). Camp : `¬G`, avec Dv et Sh, à part.

**Exfs.** Une chose fiable n'a pas de cause. **Si tu la nies**, tout ce qui est fiable a une cause : c'est Fidep. Aucune contradiction : modèle 2. Coût épistémique : aucune fiabilité n'est première. **Accepter coûte aussi** : on n'en connaît aucune. Camp : `G`, table A.

**Exe.** Une chose raisonne et n'est pas fiable. **Si tu la nies**, tout ce qui juge juge bien le plus souvent. Aucune contradiction : modèle 1. Coût épistémique. **Accepter coûte aussi** : se tromper souvent n'y suffit pas, il faut se tromper au moins une fois sur deux. Camp : `¬G`, avec Vrc et H3_K, à part.

**Exh.** Une chose contingente raisonne, et rien de ce qui existe ne la vise en la produisant. **Si tu la nies**, tout contingent qui raisonne a un dessein. Aucune contradiction : 𝔑, `Vise(g, c, c)`, `Fiable(c)`. Coût métaphysique : un dessein derrière chaque raison. **Accepter coûte aussi** : l'absence de dessein ne s'observe pas (M4-2 (a), provisoire). Camp : les deux, avec Tri, par Exf, à part.

## Ce qui garantit

**Gar.** Toute chose fiable a un garant qui existe. **Si tu la nies**, une chose est fiable sans que cela tienne à rien. Aucune contradiction : modèle 2, `Fiable(a)`. Coût épistémique : une fiabilité sans explication. **Accepter coûte aussi** : le garant peut être la chose elle-même, et l'explication ne vaut alors pas mieux. Camp : `G`, avec Exf et Gar_n, à part.

**Gar_n.** Seul un être nécessaire garantit une fiabilité. Motif allégué : ce qui peut manquer ou varier ne garantit rien. **Si tu la nies**, une chose non nécessaire suffit, par exemple une longue suite de corrections. Aucune contradiction : modèle 2, `Fiable(a)`, `Garantit(a, a)`. Coût épistémique : la garantie peut manquer. **Accepter coûte aussi** : une garantie qui peut manquer n'est pas une absence de garantie ; le motif demande plus que Fi_J. Camp : `G`, avec Exf et Gar, à part.

**Gar_d** (miroir). S'il existe un être nécessaire, toute chose fiable est garantie par l'un d'eux. **Si tu la nies**, un être nécessaire existe et une chose est fiable sans tenir à lui. Aucune contradiction : modèle 1, `Fiable(a)`. Coût métaphysique, pour qui fait tout tenir à lui. **Accepter coûte aussi** : D2 n'en dit rien. Vraie si `¬G`. Camp : `¬G`, avec Exf et Gar_0, à part.

**Gar_0** (miroir). Aucun être nécessaire ne garantit une fiabilité. Motif allégué : nos fiabilités vont et viennent, et s'expliquent par leur histoire. **Si tu la nies**, un être nécessaire en garantit une. Aucune contradiction : modèle 1, `Fiable(a)`, `Garantit(a, a)`. Coût métaphysique : on affirme cet être. **Accepter coûte aussi** : une explication par l'histoire n'exclut pas une garantie plus lointaine ; il faut l'exclure, non l'ignorer. Vraie si `¬G`. Camp : `¬G`, avec Exf et Gar_d, à part.

## Dessein et origine

**Sds.** Ce qui est fiable a un dessein, visé par une chose qui existe. En clair : une origine sans dessein ne donne pas une raison fiable. **Si tu la nies**, une chose est fiable sans avoir été faite pour quoi que ce soit. Aucune contradiction : modèle 2, `Fiable(a)`. Coût épistémique : dire d'où vient alors l'accord entre ses jugements et ce qui est. **Accepter coûte aussi** : la même question se pose pour ce qui vise. Camp : `G`, avec Exf et Dn, à part.

**Dn.** Ce qui vise une chose fiable en la produisant est nécessaire. **Si tu la nies**, un être non nécessaire fait à dessein un être fiable, comme on règle un instrument. Aucune contradiction : `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)`. Coût métaphysique léger : c'est le cas ordinaire. **Accepter coûte aussi** : ce cas ordinaire est exclu. Camp : `G`, avec Exf et Sds, à part.

**Dv** (miroir). S'il existe un être nécessaire, toute chose contingente et fiable a un dessein. **Si tu la nies**, un être nécessaire existe, et une raison contingente n'a été voulue par rien. Aucune contradiction : 𝔑, `Fiable(c)`. Coût métaphysique pour qui tient cet être pour personnel. **Accepter coûte aussi** : un être nécessaire peut ne rien viser (T47). Vraie si `¬G`. Camp : `¬G`, avec Exfc et Sh, à part.

**Sh** (miroir). Aucune chose fiable n'a de dessein. Motif allégué : ce qui juge mal ne dure pas, et cela suffit. **Si tu la nies**, une chose fiable a un dessein. Aucune contradiction : 𝔑, `Fiable(c)`, `Vise(g, c, c)`. Coût métaphysique. **Accepter coûte aussi** : montrer qu'un dessein n'est pas requis n'est pas montrer qu'il n'y en a pas. Camp : `¬G`, avec Exfc et Dv, à part.

**Min.** S'il n'existe aucun être nécessaire, rien n'est fiable. **Si tu la nies**, une chose est fiable et il n'existe aucun être nécessaire : tu affirmes `¬G`. Aucune contradiction : modèle 2, `Fiable(a)`. Coût épistémique : rendre compte autrement de cette fiabilité. **Accepter coûte aussi** : sous Exf, elle équivaut à `G` ; elle demande donc un appui pris ailleurs. Camp : `G`, avec Exf, à part.

**Min_P.** S'il n'existe aucun être nécessaire personnel, rien n'est fiable. Plus forte que Min. **Si tu la nies**, une chose est fiable sans un tel être ; tu n'affirmes pas `¬G`. Aucune contradiction : modèle 1, `Fiable(a)`. Coût épistémique. **Accepter coûte aussi** : sous Exf, elle équivaut à l'existence de cet être. Camp : `G`, avec Exf, à part.

**Min′** (miroir de Min). S'il existe un être nécessaire, rien n'est fiable. Motif allégué : il pourrait nous tromper, et rien ne nous en avertirait. **Si tu la nies**, un être nécessaire existe et une chose est fiable. Aucune contradiction : modèle 1, `Fiable(a)`. Coût épistémique : dire pourquoi il ne trompe pas. **Accepter coûte aussi** : le motif montre qu'on ne saurait pas, non qu'on se trompe ; et sous Exf elle équivaut à `¬G`. Camp : `¬G`, avec Exf, à part.

**Vrc** (véracité). S'il existe un être nécessaire personnel, tout ce qui raisonne est fiable. **Si tu la nies**, il existe et laisse une chose se tromper d'ordinaire. Aucune contradiction : modèle 1, `Connaît(a, a)`, `Erre(a)`. Coût existentiel et épistémique : il n'est plus un garant sans exception. **Accepter coûte aussi** : une seule raison défaillante la contredit, dès qu'un tel être existe. Vraie si `¬G`. Camp : `¬G`, avec Exe et H3_K, ou Exe et Ord, à part ; route vers Exf aussi.

**Ord.** S'il existe un être nécessaire et qu'aucun n'est personnel, tout ce qui raisonne est fiable. En clair : l'ordre du monde suffit. **Si tu la nies**, un ordre impersonnel laisse une chose errer. Aucune contradiction : modèle 1, `Erre(a)`. Coût épistémique. **Accepter coûte aussi** : rien ne relie un être sans connaissance à la justesse d'un jugement. Vraie si `¬G`. Camp : `¬G`, avec Exe et Vrc, ou Exe et non-H3_K, à part ; route vers Exf aussi.

**Tri.** Ce qui raisonne, est contingent et n'a pas de dessein est fiable. En clair : ce qui jugeait mal a disparu. **Si tu la nies**, une chose issue d'une origine sans dessein erre. Aucune contradiction : modèle 2, `Erre(a)`. Coût épistémique. **Accepter coûte aussi** : durer n'est pas juger juste ; un jugement utile peut être faux. Camp : les deux, avec Exh, par Exf, à part.

## Fiabilité et cause

**NF.** Tout être nécessaire est fiable. **Si tu la nies**, un être nécessaire ne raisonne pas, ou erre. Aucune contradiction : modèle 1. Coût métaphysique, pour qui le tient pour une intelligence. **Accepter coûte aussi** : un être nécessaire impersonnel est exclu. Vraie si `¬G`. Camp : `¬G`, avec Fidep, à part.

**Fidep.** Ce qui est fiable a une cause. Motif allégué : toute raison que nous connaissons a été produite. **Si tu la nies**, une raison fiable est sans cause : c'est Exfs. Aucune contradiction : modèle 1, `Fiable(a)`. Coût métaphysique. **Accepter coûte aussi** : c'est généraliser de quelques cas à tous. Camp : `¬G`, avec NF, à part.

**Or_Fi ; Or_Er.** Si une chose fiable a une cause, une chose fiable est parmi ses causes, directes ou non ; de même pour ce qui erre. **Si tu les nies**, une raison fiable est venue de ce qui ne raisonne pas. Aucune contradiction : 𝔑, `Fiable(c)`. Coût épistémique : décrire ce passage. **Accepter coûte aussi** : qui prend la première doit dire pourquoi il refuse la seconde (T84). Camp : aucun.

## La règle de justification

**Rj.** Rien n'est établi par un raisonnement dont la fiabilité n'est pas déjà établie, et une fiabilité ne s'établit que par un raisonnement. **Si tu la nies**, tu fais confiance à la raison avant de l'avoir éprouvée. Aucune contradiction ; coût épistémique : une confiance de départ, que rien n'établit. **Accepter coûte aussi** : plus rien n'est établi par raisonnement, ni `G`, ni `¬G`, ni Rj (T82 (d)). Camp : aucun ; elle arrête les deux.
