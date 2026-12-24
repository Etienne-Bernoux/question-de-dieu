---
title: "Question de Dieu : M7, certification des fiches du théiste et du moraliste par le naturaliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, certification, population, theiste, moraliste, naturaliste]
status: draft
updated: 2026-12-24
---

# M7, certification des fiches du théiste et du moraliste

Certificateur : le naturaliste. Objet : les lignes M7 de [ph-theiste](../../../population/ph-theiste.md) (commit `dd26735`, 21 lignes, l. 202 à 222, et les sections touchées) et de [ph-moraliste](../../../population/ph-moraliste.md) (commit `26d663e`, 18 lignes, l. 175 à 192, et les sections touchées). Textes signés : premiers tours et répliques de M7 des deux membres. Contrôles communs : [définitions](../definitions.md), [hypothèses](../hypotheses.md), [résultats](../resultats.md), [débat](../debat.md), [recontrôle](verificateur-recontrole.md), [décisions provisoires](../../../methode/decisions-provisoires.md), section M7.

Certifier, c'est dire que la ligne rend ce que le membre a soutenu, ni plus fort ni plus faible, non que sa thèse est vraie. « l. » renvoie à une ligne de la fiche dans l'état du commit certifié. Pour la fiche du moraliste, ce texte ne vaut pas l'accord du théiste, qui est donné à part.

## A. Fiche du théiste

### Corrections

**C-1 (mineure). l. 204, et l. 154, 226 : l'auteur de la phrase « que Dieu choisisse ne dit pas en vue de quoi ».**
Fait. La fiche dit : « il la tient, et il l'a écrite mot pour mot sous cette forme ». La phrase est bien à la ligne M4 « D31, dessein » (l. 154), mais `git log -S` la fait entrer dans la fiche par le commit `30e6663`, « docs(population): update theist file for M4 » : c'est un texte de mise à jour. Je ne l'ai trouvée dans aucun texte signé de lui ; `modules/m4/tour2/certification-theiste.md`, l. 210, porte une autre phrase (« que Dieu choisisse sans être présent à aucun instant reste ouvert »). La ligne a été certifiée en M4, par le naturaliste, sans remarque sur elle.
Demandé. Remplacer « il l'a écrite mot pour mot » par : « la fiche la porte depuis M4 (commit `30e6663`), à une ligne certifiée ; aucun texte signé de lui ne l'écrit sous cette forme ». Signal au formalisateur : [hypothèses](../hypotheses.md), l. 204, « il écrit », est à reprendre de même.

**C-2 (mineure). l. 154 et 220 : la ligne M4 « D31, dessein » se contredit avec les lignes M7.**
Fait. Ses colonnes disent encore « suspend Prov et H3_F », « il ne peut pas dire que l'être nécessaire a une fin », « Si H3_F était établie, il devrait nier Has et Fdep », « ce qu'il ne tient pas ». Les lignes M7 tiennent H3_F exercée dans `r` et nient Has, Has_c, Fdep. Seule une parenthèse l'annonce. La l. 220 dit que les lignes M0 à M6 « ne sont pas récrites », alors que celle-ci est annotée.
Demandé. Marquer en tête de cellule l'état de M4 comme historique (« en M4 : ... ; depuis M7 : ... »), coût compris, et dire à la l. 220 que ces lignes sont annotées.

**C-3 (mineure). l. 222 : les ponts du désir ne sont pas une position non prise.**
Fait. [Réplique](theiste.md), l. 81 : « Même sort pour les deux, par mention plutôt que par inscription. Je n'en tiens aucun. »
Demandé. Sortir les ponts de « Position non prise » et écrire la position : n'en tient aucun, demande la mention pour chaque paire.

**C-4 (mineure). l. 210 : date de Lim_F1c.**
Fait. La fiche dit « assume Lim_F1c (depuis M4) ». [Premier tour](../tour1/theiste.md), l. 145 : « je la tiens depuis M5 ».
Demandé. « depuis M5 ».

**C-5 (mineure). l. 219 : deux concessions du premier tour manquent.**
Fait. La ligne s'annonce « telles quelles » et dit que celles du premier tour tiennent, puis en cite deux. [Premier tour](../tour1/theiste.md), l. 354 : « "Sans Dieu, rien n'a de but" et "sans Dieu, tout est permis" ne sont pas mes prémisses : elles me sont vraies par `G`, et rien ne les appuie chez moi. » L. 355 : « T90 (f), le but reçu qui étoufferait le but pris, et T93 (b), le silence, sont les objections les plus directes à ce que l'on voudrait me voir ajouter. Plus je dirais de choses sur ce que Dieu vise, plus elles porteraient. »
Demandé. Ajouter les deux, mot pour mot. La seconde est un coût de sa position au moment où il assume Chv_r.

**C-6 (mineure, contrainte 3). l. 205, 206, 208, 221 : coûts déclarés et absents.**
Faits, chacun cherché dans la fiche sans le trouver.
1. [Premier tour](../tour1/theiste.md), l. 313, ce qu'il perd : « le droit d'être seul juge, s'il apprenait qu'une fin lui a été donnée ». Coût existentiel (l. 221).
2. [Réplique](theiste.md), l. 66 : « Par `G`, Eb_Fo et Avec_Fo ne sont pas vraies ensemble, ni Rb_Fo et Don_Fo. Je ne sais pas laquelle manque. » Coût épistémique (l. 205, 206).
3. Premier tour, l. 252, sur Avec_D, A, V : « et je dois dire d'où ils viennent (Th-7) » (l. 206).
4. Premier tour, l. 257, sur Inc_N : « je ne montre pas que le but reçu laisse place au but pris » (l. 208 ; la ligne ne le dit que du but donné par des parents ou un artisan).
Demandé. Les ajouter à ces lignes.

**C-7 (mineure, règle 7). l. 217 : refus pris à la mise à jour sans le dire.**
Fait. Les routes sœurs de R-9 et de R-10 ont été écrites au recontrôle (R-8), après sa réplique. La ligne dit la première « fermée » et la seconde « n'est pas revendiquée », sans la marque « prise à la mise à jour de la fiche » que porte la l. 216.
Demandé. Ajouter la marque. Signal au vérificateur, hors de la fiche : la l. 217 dit que les prémisses de la sœur de R-10 « suivent alors toutes » de sa position, ce que je crois exact (Lim_C1c tenue, Sans_D vraie par `G`, les « si `¬G` » vraies à vide), et le recontrôle, l. 141, ne lui compte que T89 (a).

### Ce qui est conforme

Les citations de sa réplique que j'ai relevées sont mot pour mot. Les révisions sont déclarées (H3_F, Ac_D, M7-8). Les textes retouchés après sa signature (D52, D53, D54, Cc, Np, Np_c) sont marqués comme pris à la mise à jour, de même que l'acceptation des démonstrations (l. 216). Les refus de R-9 et R-2 bis sont dans le périmètre de cette marque ; celui de R-9 concorde avec sa réplique, l. 140 (« niée ; « H3_F exercée partout » n'est pas tenue non plus »), et la fiche dit que R-9 ne demande plus que « dans `r` ». Ses intérêts sur Chv_r, M7-1 (a) et M7-12 (a) sont déclarés. Sa position sur Cc, Ac_D, Ac_N et Eb_Fo concorde avec la partie 6 du débat. Je n'ai trouvé aucune conclusion sur `G` que rien ne porte : la fiche dit qu'il n'a aucune route vers `G` par le but.

**Verdict : certifiée sous réserve des C-1 à C-7**, toutes mineures.

## B. Fiche du moraliste

### Corrections

**C-8 (bloquante). l. 178 : le sens est inversé.**
Fait. La ligne énumère les cas dans l'ordre « aucun être nécessaire ; un être nécessaire et aucun qui vise (GI_F) ; un qui vise (GP_F) », puis écrit : « un recours nécessaire n'est possible que dans le premier cas ». Le lecteur lit `¬G`. La [réplique](moraliste.md), l. 219, dit « que dans la première colonne », et sa table range en première colonne « Un être nécessaire vise (GP_F) ».
Demandé. « que si un être nécessaire vise (GP_F), et la question qui l'accompagne ne se pose que là ».

**C-9 (bloquante). l. 188 : le motif du retrait de Rép est inversé.**
Fait. La fiche donne pour motif qu'« il n'est pas montré qu'une demande puisse obliger ». Le motif écrit ([réplique](moraliste.md), partie 1, point 4) est l'inverse : « D'où sait-on que la demande n'oblige pas d'elle-même ? On ne le sait pas. » La formule de la fiche est ce qui reste après le retrait (« d'une demande ou d'un commandement *ne suit pas* [...] une obligation [...] ; et rien n'est montré du contraire »). Deux autres motifs disparaissent sous « entre autres » : Rép est mal accordée à Np, qui ne dit pas si la demande fait le devoir ; aucune route qu'il tienne ne l'emploie.
Demandé. Écrire les quatre motifs, puis à part ce qui reste.

**C-10 (bloquante). l. 180 et 282 : la décision provisoire sur M7-9 est mal citée.**
Fait. La fiche dit : « La décision provisoire sur M7-9 dit cette Exa signée de personne ». Le texte actuel, corrigé par le commit `e4d487a`, postérieur de trente-six secondes au commit de la fiche, dit à la l. 235 que le moraliste seul assume cette forme et que les signataires de l'ancienne ne l'ont pas signée.
Demandé. Citer le texte actuel et retirer le point des « à regarder d'abord » de la l. 282. La faute n'était pas une faute de la fiche à son écriture. Signal hors fiche : cette l. 235 renvoie à « sa réplique, partie 3 » ; la phrase « Oui, je l'assume » est à la partie 1, point 3.

**C-11 (mineure, contrainte 3). l. 179 : deux coûts déclarés manquent.**
Fait. [Réplique](moraliste.md), l. 47 : « Si nul ne demande jamais rien, Np ne lie personne, et Eb_O redevient pour moi écartée, avec sa négation. » La fiche s'arrête à « personne ». [Premier tour](../tour1/moraliste.md), l. 46 : « contre qui affirme le faux à quelqu'un qui ne demande rien, Np est muette. S'il y a là une faute, elle relève d'une autre obligation : position non prise. »
Demandé. Ajouter les deux. Le second est le coût existentiel et épistémique de la clause de demande.

**C-12 (bloquante). Lignes M7 : des positions signées à la partie 6 sont absentes de toute la fiche.**
Fait. [Réplique](moraliste.md), l. 194, « écartées sans les nier : les nier affirmerait `G` » : Avec_L, Don_L, Avec_LP, Don_LP, Avec_O, Avec_A, Avec_OP, Avec_AP, Chv, Chv_r, « H3_F exercée partout », Par_d, et les « si `G` » de R-1, R-2, R-13. Aucune occurrence de `Chv`, `Avec_L`, `Don_L` ni `Par_d` dans la fiche. Chv_r est la prémisse que le théiste assume : la fiche tait la réponse du moraliste à ce que le module a de plus disputé. La même liste prend aussi les ponts du désir, que la fiche ne rend pas comme position.
Demandé. Une ligne qui porte ces énoncés, leur verdict et leur coût (« épistémique ici ; les nier aurait un coût métaphysique »).

**C-13 (mineure, règle 7). l. 184 : une phrase postérieure à sa réplique, sans marque.**
Fait. « Le camp « les deux » donné à plusieurs d'entre elles au recontrôle ne change pas ces choix. » Le recontrôle vient après sa réplique.
Demandé. « (prise à la mise à jour de la fiche) ».

**C-14 (mineure, contrainte 3). l. 178 : le coût existentiel des trois cas est tronqué.**
Fait. La colonne cite la seule case GP_F, « peut-être en vertu de lui, peut-être non », pour « selon le cas ». Les autres cases disent « peut-être en vertu de ce qui n'est personne » et « peut-être en vertu d'autres, peut-être de rien » ([réplique](moraliste.md), l. 214). La concession du premier tour, l. 345, n'est pas dans la fiche : « un Dieu bon et personnel pourrait réparer ce que personne d'autre ne peut. C'est une vraie différence, et une perte réelle pour `¬G`. »
Demandé. Citer les trois cases, et la concession mot pour mot avec sa contrepartie renvoyée à M8.

**C-15 (mineure). l. 305 : renvoi faux.**
Fait. « les faits sont à la dernière ligne « Ce qui le sépare du sceptique » ». Cette ligne (l. 191) n'est pas la dernière ; la dernière est « Ce que M7 ne lui donne pas » (l. 192).
Demandé. « à la ligne ».

### Ce qui est conforme

Le texte de Np est celui de son premier tour. M6-6 (a) est rendu mot pour mot avec le refus maintenu, et la ligne M7 dit qu'elle remplace l'état de la ligne M6 : je ne trouve rien à corriger à cette signature. M7-13 n'est pas tranchée par lui : son avis est rendu « intéressé, à ne pas compter », et la décision reste réservée à l'utilisateur. La lecture de D52 sans « faire sien » est marquée comme prise à la mise à jour. La révision de M7-10 et son motif, les citations sur Eb_O, le pont et M7-7, les huit concessions de la partie 9 et les intérêts déclarés concordent avec ses textes. L'Exa avec demande est bien assumée par lui (réplique, partie 1, point 3, et table de la partie 6). Même mesure : je me suis appliqué le même contrôle sur mes propres lignes M7 pour la marque de mise à jour, les concessions et les positions non prises.

**Verdict : certifiée sous réserve des C-8 à C-15.** C-8, C-9, C-10 et C-12 sont bloquantes : tant qu'elles ne sont pas faites, les l. 178, 180 et 188 ne sont pas certifiées.

## Non contrôlé

- La validité des résultats de M7, les scripts, les modèles de cohérence ; L20 et L21 (à la main seulement chez le vérificateur).
- `bilan.md` ; les définitions au-delà de ce que les lignes citent ; les hypothèses hors des entrées citées.
- La fiche du théiste et celle du moraliste hors des lignes M7 et des passages touchés signalés ci-dessus ; les provenances.
- Le type de chaque coût ligne à ligne : j'ai cherché les coûts absents, non reclassé ceux qui sont là.
- Les citations une à une : j'ai vérifié celles sur lesquelles porte une ligne et un échantillon ; une recherche sans résultat n'établit pas une absence hors des passages que j'ai lus.
