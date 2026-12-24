---
title: "Question de Dieu : M9, second tour, vérificateur formel, recontrôle"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, couts, tableau, verification]
status: draft
updated: 2026-12-24
---

# M9, second tour, vérificateur formel : recontrôle après corrections

Objet : le report dans le module M9 des corrections C-1 à C-39 et de l'arbitrage provisoire (commit e707089). Références : la section « M9 (2026-12-24) » des [décisions provisoires](../../../methode/decisions-provisoires.md), qui fait foi, et les verdicts définitifs du [débat](../debat.md). Scripts et sorties : [annexes](../../../annexes/verifications.md), section « M9, recontrôle après corrections ».

Je contrôle si ce qui est écrit suit de ce qui est posé, non si c'est vrai. Position : aucune. Je ne corrige rien dans le module. **Je suis le même modèle que le formalisateur que je contrôle**, et que le vérificateur du second tour, dont une erreur est relevée plus bas : un accord entre nous n'est pas une confirmation indépendante. Je n'ai pas lu les scripts du formalisateur.

Ordre partout : théiste, nécessitariste, naturaliste, sceptique, moraliste. « 84 (30, 54) » : total (métaphysiques, épistémiques).

## Résultat

1. **Les totaux des lignes 1, 7, 8 et 9 sont retrouvés** par un script à moi, membre par membre et classe par classe.
2. **Écart du nécessitariste : 84 (16, 68) et 79 (11, 68) tiennent ; 83 et 78 ne tiennent pas** (partie 3).
3. **C9-4 et C9-5 suivent de la table corrigée**, sous les lignes 1, 7, 8, 9, 10 et 11. Aucune domination stricte classes réunies ; les mêmes six inclusions sur la classe métaphysique. « Par construction » est retiré et dit faux.
4. **Coûts communs aux cinq : 11 au brouillon, 12 après corrections, 20 sans le moraliste**, retrouvés. Le nombre au sens large, 29, est faux : 27 (R-7).
5. **Vingt-deux relevés, six majeurs, seize mineurs.** Aucun ne change un total des lignes 1, 7, 8 tel que défini par la référence ; R-2 et R-3 disent que cette définition perd ou traite inégalement une unité.
6. **Protocole : rien de contraire trouvé.** Aucune conclusion sur `G` ni sur `¬G`, aucun coût existentiel compté ni donné pour argument, aucune règle de pesée ni pont dit signé.

## 1. Attentes fixées avant de lancer

Écrites dans `attentes.md` avant le premier script de compte (sha256 `8da2a81c…`), complétées avant les lancements 5 à 8 (état final `2609d464…`). **Elles ne sont pas à l'aveugle** : j'avais lu resultats.md, bilan.md et la table D.6. Beaucoup recopient ce que dit le module ; leur accord prouve que la table donne ces nombres, rien de plus.

Attentes démenties, neuf, laissées telles quelles :

| Attente | Attendu | Trouvé | Cause |
|---|---|---|---|
| E6 | liste des réponses sans type relevée sur le brouillon : 9, 8, **11**, 16 | 9, 8, **12**, 16 | H2_s du naturaliste n'est à vide que depuis C-10. Ce fait tranche l'écart (partie 3) |
| E7 | non-réponses sans unité comptée : 3, 3, **12**, 16, **0** | 3, 3, **11**, 16, **1** | le même H2_s ; Abs chez le moraliste (R-8) |
| E8 | 77 bifurcations, une réponse chacune, chez les cinq | théiste : 76, et Pt en a deux | U0 sans ligne, dit par couts.md ; Pt dédoublée par C-14 (R-15) |
| E11 | 29 coûts communs au sens large | 27 | R-7 |
| E12 | théiste : 49 réponses, 25 non-réponses | 48 et 26 si Pt est lue par sa première ligne | R-15 |
| E15 | les trois citations signalées sont dans couts.md | aucune n'y est ; cinq autres segments introuvables | R-16 |
| E18 | deux divergences au moins en P1 | une | R-6 |
| E20 | existentiels propres au sceptique : six | sept, avec Exs | mon attente oubliait qu'Exs est ôtée pour type inégal ; le module est cohérent |
| E21 | une seule inclusion sur l'existentiel | trois par bifurcation, une au sens de D73 | mon attente ne disait pas le sens ; le module dit D73, il tient |

## 2. Lancements

Le numéro 4 des attentes est devenu le lancement 8.

Chaque code 1 est laissé : il signale un écart réel ou une attente démentie. Je n'ai récrit aucune attente pour obtenir 0.

| N° | Script | Code | Résultat |
|---|---|---|---|
| 1 | `count_r.py`, lignes 1, 7 à 11 | 1 | tous les totaux conformes ; trois démentis, E6 à E8 |
| 2 | `results_r.py`, C9-1, C9-2, C9-4 à C9-7, symétrie | 1 | E9, E10, E13, E14 conformes ; E11 et E12 démenties |
| 3 | `cites_r.py`, 459 citations de couts.md à leur ligne de fiche | 1 | 454 trouvées à la ligne dite ; 5 introuvables (R-16) |
| 5 | `quotes_r.py`, 187 segments cités dans le reste du module | 1 | 7 introuvables, 3 neufs (R-16) |
| 6 | `pos_r.py`, listes de positions, liens, tirets | 1 | 11 divergences (R-6) ; aucun lien mort ; aucun tiret cadratin |
| 7 | `extra_r.py`, C9-3, conventions, sans conjonctions | 1 | tout conforme, sauf E20 et E21 |
| 8 | `mut_r.py`, quinze mutants | 1 puis 0 | 14 tués sur 15, puis 15 sur 15 |
| 9 | `ranks_r.py`, rangs des règles sur la table corrigée | 0 | sans attente écrite : constat seul |
| 10 | `common_r.py`, bifurcations communes | 0 | sans attente écrite : 44 au brouillon, 45 après ; cause du 29 de R-7 |

Mutants : types changés, coûts ôtés, ligne dupliquée, marque D-23 ôtée, réponse changée, citation tronquée, renvoi décalé. Un mutant est dit tué s'il ajoute un écart au témoin, qui rend déjà 1. **Au premier passage un mutant survivait** (« déjà compté » ôté chez le théiste, VM) : il modifiait la citation et non la remarque. Je l'ai corrigé et relancé ; le défaut était dans le mutant, non dans le contrôle.

**Une exécution a été refusée** : un garde-fou du poste a bloqué une commande dont une expression régulière contenait un signe dollar suivi d'un guillemet. Son message demandait de l'écrire en mots simples ; je l'ai fait, sans ce motif et sans autre changement de but.

## 3. L'écart du nécessitariste

**Le fait.** Sous M9-5 (c), un coût épistémique est ajouté à toute réponse, hors vrai à vide, dont la fiche n'écrit aucune classe sans condition. Sur le brouillon, cela fait huit réponses chez le nécessitariste : Sv, Pr, Pr_i, U0, Acyc, H2_s, (c′), HT0. C-11 rend Or_KC « sous condition » : son métaphysique n'est plus compté, et elle n'a aucune autre classe. Elle est alors dans le même cas que HT0, et devient la neuvième.

**84 et 79 tiennent, pour trois raisons.**

1. *La même règle chez les cinq.* 75 + 9 = 84 ; 70 + 9 = 79. Le +8 est la liste relevée sur le brouillon. Si on la gèle chez lui, il faut la geler chez tous : le naturaliste en a alors 12, non 11, et passe à 67. La section M9 prend 11 chez le naturaliste (après C-10) et 8 chez le nécessitariste (avant C-11). **83 et 78 mêlent deux états de la table.**
2. *La fiche.* L. 141 : « coût métaphysique, sous condition : le même que pour Or_K, au sens du choix. Coût épistémique : il ne dit pas si quoi que ce soit choisit ». Elle écrit elle-même un épistémique sur cette ligne.
3. *L'autre lecture donne le même total.* Si l'on compte le métaphysique d'Or_K et Or_F, niées sans condition l. 140 (R-3), alors 76 + 8 = 84 et 71 + 8 = 79. Seules les classes changent : (17, 67) et (12, 67).

La section M9 prévient que « les lignes 10 et 11 ne sont pas refaites après révisions ». **L'erreur d'origine est la mienne** : mon script du second tour relevait les réponses à typer sur le brouillon, d'où le 81 de la ligne 10 de D.6.

Réserve : Bn chez lui n'a qu'un existentiel. La règle ci-dessus ne l'ajoute pas, puisqu'un type est écrit. Sous M9-3 (b), « toujours épistémique », Bn en reçoit un, et il est l'un des trois de son +3. La phrase « cette part est comprise dans M9-5 (c) » est donc fausse pour lui d'une unité : les deux branches prises ensemble donneraient 85 et 80.

## 4. Relevés

### Majeurs

**R-1. *Un mal issu de l'être nécessaire* : « sans ligne trouvée » est faux pour deux membres.** couts.md l. 565 et suivantes. Théiste, fiche l. 169 : « H4_I, AG : métaphysique, l'être nécessaire est cause, au moins de loin, d'une chose mauvaise » ; la même phrase est citée dans couts.md l. 76, à la ligne H4, comme existentiel. Voir aussi sa l. 176. Nécessitariste, fiche l. 215 : « on peut m'opposer que je garde ainsi H4_I hors d'atteinte », et l. 155. Correction : citer ces lignes ; reprendre la recherche chez les trois autres par H4_I et AG, non par les mots du titre. Profite à : `G`, dont deux tenants paraissent n'avoir rien écrit.

**R-2. C-13 : VM n'est pas traitée de même chez les deux.** couts.md l. 112 et 224. C-13 demande « VM traitée de même chez T et chez N ». Le métaphysique de VM est « déjà compté » chez le théiste, compté chez le nécessitariste sous la lecture étroite. bilan.md l. 93 le dit, et inscrit pourtant « reportée sous les deux branches ». D.6 porte le même écart : la référence se contredit. Correction : « reportée en partie » ; à l'arbitrage, compter les deux (théiste 84) ou aucune (nécessitariste 74). Profite à : `G`, par le théiste ; charge l'autre tenant de `G`.

**R-3. Un coût métaphysique du nécessitariste sort de tous les totaux.** couts.md l. 175 et 177. C-14 ôte le métaphysique d'Ag et le dit « porté à Or_K et Or_F niées ». Ces deux énoncés sont dans le groupe Or_KC (premisses.md l. 59), et la fiche l. 140 les nie sans condition, au prix d'un « coût métaphysique » écrit sans condition. Or la ligne Or_KC cite cette l. 140 sous le type « sous condition », qui est celui de la l. 141. Le coût est ôté d'un côté au titre qu'il est compté de l'autre, où il ne l'est pas. Cela suit de C-11 et de C-14 prises ensemble : le report est fidèle, la référence est en défaut. Correction : citer la l. 141 pour Or_KC, et donner sa ligne à Or_K et Or_F niées ; compté, cela fait 76 et 71 sur les lignes 7 et 8. Profite à : `G`.

**R-4. Des résultats écrits sous une seule branche.** resultats.md, C9-3 (l. 121), C9-5 (l. 141), C9-6 (l. 151). La section M9 demande : « C9-5 et C9-6 s'écrivent sous (a) et sous (b) » de M9-3. Seule (a) l'est. Et C9-1, C9-3, C9-6 et C9-7 ne sont écrits que sous D-23 étroite, dite « colonne de base » (l. 21) : c'est une branche de travail que l'arbitrage n'accorde pas. L'écart n'est pas nul : sous la lecture large, le théiste perd quatre coûts propres (Ac_N, Has, Imm, Kdep) et en gagne deux (KM, KM_e) ; le nécessitariste perd VM et gagne Cnst. Sous M9-3 (b), typage compris, les épistémiques sur des non-réponses sont 26, 36, 52, 73, 67, et aucun métaphysique ne reste sur une non-réponse simple ; C9-5 tient encore. Profite à : aucun camp trouvé pour C9-3 ; (a) seule charge `G` de trois.

**R-5. Les rangs des règles de pesée sont ceux du brouillon.** hypotheses.md l. 34, 43, 52, 68, 77, 86. La section M9 (M9-6) écrit qu'ils « sont à refaire par script sur les corrections définitives avant d'être écrits ». Seule la l. 34 porte « (brouillon) » ; l'avertissement général est l. 140, en fin de fichier. Refaits ici :

| Règle | Écrit | Ligne 7 | Ligne 8 |
|---|---|---|---|
| Pes_n | 84, 80, 51, 61, 52 ; tête : naturaliste | 83, 75, 55, 61, 52 ; **tête : moraliste** | 76, 70, 55, 61, 52 ; moraliste |
| Pes_M | 30, 23, 3, 0, 1 | 29, 16, 3, 0, 1 | 22, 11, 3, 0, 1 |
| Pes_E | 54, 57, 48, 61, 51 ; tête : naturaliste | 54, 59, 52, 61, 51 ; **tête : moraliste** | la même |
| Pes_X | 90, 87, 57, 68, 60 ; tête : naturaliste | 90, 82, 61, 82, 60 ; **tête : moraliste** | 83, 77, 61, 82, 60 |
| Pes_A | 58, 45, 13, 4, 10 | 57, 39, 14, 4, 10 | 50, 34, 14, 4, 10 |
| Pes_Q | 25, 34, 50, 73, 43 | 25, 36, 52, 73, 43 | la même |

Trois têtes changent. Aucune de ces règles n'est retenue, et ces rangs ne disent rien de `G`. Profite à : `¬G`, dont le tenant garde trois têtes qu'il n'a plus sur la ligne 7.

**R-6. Les listes de positions ne suivent pas C-10 et C-11.** premisses.md l. 156, 157, 158, 160 : onze divergences avec couts.md et avec les codes du même fichier. P1 nie encore Irr (suspendue). P3 garde O_T à vide (écartée) et H2_s suspendue (à vide), et ne nomme ni Or_KC ni Lim_BM. P2-A garde O_T tenue, Irr et Imm niées, Exa suspendue, sans Lim_BM ni Cnst ; P2-A est sans tenant, mais P2 s'écrit « comme P2-A » et ne reprend de C-11 qu'Exa et Irr : le nécessitariste y tient encore O_T, qu'il écarte. Une note voisine ne suffit pas : un contrôle de cohérence se fera sur ces listes. bilan.md l. 90 et 91 dit C-10 et C-11 « reportée ». Profite à : aucun camp trouvé.

### Mineurs

**R-7. Coûts communs au sens large : 27, non 29.** resultats.md l. 115. D73 définit la variante large par « même bifurcation, même classe ». K_e et O_T n'y satisfont pas : le théiste n'y a qu'un métaphysique, le sceptique et le moraliste qu'un épistémique. 29 est le nombre des bifurcations où les cinq ont un coût compté, de quelque classe que ce soit. Et « sous M9-5 (c), 23 avec lui » (l. 117) n'est obtenu que si la réponse du moraliste à Np_r est lue comme une réponse ; sa ligne étant dite « position non prise », c'est 22. 25 sans lui est retrouvé. Profite à : aucun.

**R-8. M9-3 (b) : +12 chez le naturaliste est périmé, +11.** resultats.md l. 59, bilan.md l. 34 et, à la source, la section M9. H2_s est à vide depuis C-10. Par camp : +6, +11, +17 avec le +3 du théiste. Profite à : `G`, d'une unité.

**R-9. C-17 : trois séparations non faites.** couts.md l. 535, 545, 575. VM_e et KM_e partagent une table, Mc et Ign une autre ; les conjonctions niées sont un paragraphe, non une ligne chacune. Chez le nécessitariste, *Exj ; Njo* cite l. 214 un coût qui vise « celui qui souffre », donc Exs. Correction : « reportée en partie ». Profite à : aucun.

**R-10. Des mentions restées à l'ancien état.** premisses.md l. 173 dit P9 pourvue d'un « modèle fini `{a, b} / ∅` » et, dans la même ligne, d'un modèle « infini donc hors de la borne » ; bilan.md l. 51 garde le second. index.md l. 16 dit encore le module « ni débattu, ni contrôlé ». couts.md l. 617 compte « trois et quatre charges » et « cinq, cinq, trois, trois, quatre » : avec « Deux poids. » (C-21), le moraliste en a cinq. Profite à : aucun ; le dernier point à qui suspend.

**R-11. D-23 (p) : les listes déclarées manquent.** resultats.md l. 55 dit qu'aucune liste commune n'existe. La section M9 ajoute que celles des membres « sont montrées comme déclarées, avec leur auteur » et que la liste commune est à écrire par un seul lecteur. Profite à : aucun trouvé.

**R-12. M9-2 : l'écart du théiste au naturaliste, 33, 27, 37, n'est écrit nulle part.** Profite à : `G`, dont l'écart est tu ; il passe à 28, 23 et 36 sur la ligne 7.

**R-13. M9-8 (b) : effets non écrits.** bilan.md l. 39. Np et Eb_O perdraient leur seul tenant, et seize charges resteraient sans répondant. Profite à : aucun.

**R-14. M9-9 : deux pertes.** bilan.md l. 40 garde pour (b) l'intitulé « un coût pour `G` », que la section M9 (Signalement, point 9) dit ne charger qu'un camp ; la dernière colonne le corrige. premisses.md l. 110 ne parle que du nombre des maux, alors que la lecture de travail met « souffrance et joie ensemble » sur la même ligne. Profite à : `¬G`.

**R-15. Deux lignes comptées contre leur propre remarque.** Pt chez le théiste a deux réponses, écartée et conjonction niée : les 49 réponses de C9-6 la rangent parmi les réponses, son épistémique parmi les non-réponses (48 et 26 autrement). Irr, douzième coût commun, porte un coût dont couts.md l. 126 et 236 dit qu'il tient à une conjonction niée ; sans elles, les communs reviennent à 11. À écrire à côté du nombre. Profite à : aucun.

**R-16. Des avis présentés comme des citations.** couts.md l. 82, 114, 195, 216, 337 : « aucun coût propre à cet énoncé dans la cellule […] » est entre guillemets dans la colonne « Coût, cité » et n'est dans aucune fiche ; la phrase était au brouillon. Hors de là, sept segments sur 187 sont introuvables ; les trois neufs sont deux libellés du module cités par lui-même (bilan.md l. 94, couts.md l. 577) et une citation coupée sans marque (resultats.md l. 47). Les trois citations que le formalisateur dit non retrouvées ne sont nommées ni dans le module ni dans le message du commit : je ne sais pas si ce sont celles-là. Profite à : aucun.

**R-17. C-10, Bn chez le naturaliste.** premisses.md l. 107 garde le code « position non prise », qui est la réponse sur Mér ; au premier énoncé du groupe, Bn est à vide. La remarque de couts.md l. 338 le dit, la ligne n'est pas scindée. Effet : 55 ou 54, donné en M9-10. Profite à : `G`, d'une unité.

**R-18. C-35.** premisses.md l. 223 écrit qu'aucun compte n'est tiré de la liste incomplète ; l. 227, index.md l. 38 et bilan.md l. 18 en tirent « 13 conjonctions incohérentes ». Profite à : aucun.

**R-19. D71 tranche ce qu'elle dit ouvert.** definitions.md l. 46 : la structure est « contrôlée sous la borne écrite avec elle, ou donnée par un résultat inscrit », ce qui admet un modèle infini démontré ; deux phrases plus loin la question est dite non tranchée. Profite à : aucun trouvé.

**R-20. « Premier » a deux sens.** resultats.md l. 41 à 44 : le plus de coûts ; hypotheses.md et le débat : le moins. Profite à : aucun.

**R-21. Lignes de fiche laissées de côté.** premisses.md l. 29 garde 140, 127, 153, 119, 47 ; mon contrôle du second tour donne 147, 136, 153, 120, 48 et ne retrouve pas les premiers. L'écart n'est pas signalé. Profite à : aucun.

**R-22. Ign, existentiel « commun aux cinq ».** resultats.md l. 115. Vrai par bifurcation ; faux au sens de D73, que la phrase précédente emploie, le théiste l'admettant quand les autres ne répondent pas. Même défaut dans le texte de C-23, que je n'avais pas relevé. Profite à : aucun.

## 5. Ce qui est conforme

- **C-1 à C-9, C-12, C-15, C-16, C-18 à C-20, C-22, C-24 à C-34, C-36 à C-38** : trouvées là où la table D les désigne, dans leur sens, sous les réserves de R-4, R-5, R-10 et R-19. Contrôle par lecture, une fois ; par script pour ce qui se compte.
- **En partie.** C-1 : le bilan le dit exactement. C-10 : Bn par remarque (R-17), listes non suivies (R-6). C-11 : codes et table faits, listes non (R-6). C-13 : R-2. C-14 : la conjonction de Pt et Nht est sur sa propre ligne, toujours comptée, ôtée du compte « sans conjonctions » ; A.2 la voulait hors du total tant que sa bifurcation n'existe pas, mais D.6 la compte aux lignes 7 et 8, et les nombres suivent D.6. C-17 : R-9. C-21 : « Deux poids. » jointe, les autres répliques non, dit par le bilan. C-23 : R-7 et R-22. C-35 : R-18.
- **C-39 n'est pas reportée, à raison.** Elle demande d'écrire dans les cinq fiches de population/, comme positions datées du tour 2, les réponses changées au débat, et de lever d'abord trois contradictions : nécessitariste l. 71 et 234 sur Nec, moraliste l. 172 et 199 sur Abs, moraliste l. 208 sur Pem. Elle revient à chaque philosophe pour sa fiche, ni au formalisateur ni à moi. Tant qu'elle n'est pas faite, aucune de ces réponses n'entre dans couts.md.
- **Points non tranchés** : branches en « si, alors » pour D-23, M9-2, M9-3, M9-5, M9-6, M9-9 et M9-10, aucune choisie en toutes lettres, sous R-4, R-8 et R-11 à R-14. « De travail » n'est écrit que là où la section M9 l'accorde.
- **Les autres nombres de C9-3, C9-6 et C9-7** que j'ai refaits : propres par classe ; 57, 39, 14, 4, 10 coûts sur des réponses ; à vide compris 83, 77, 60, 61, 52 et 85, 78, 62, 61, 52 ; chaque ligne de fiche une fois 75, 68, 39, 39, 31 ; sans conjonctions 81, 68, 55, 61, 52 et 74, 66, 55, 61, 52 ; existentiels 7, 7, 6, 21, 8 ; sur les 45 communes 57, 50, 36, 44, 45.
- **C9-9** : sans *règle de tenue*, les réponses du sceptique sont dans celles du théiste, du nécessitariste et du naturaliste.

## 6. Symétrie

Variation depuis la ligne 1, refaite sur les tables :

| Ligne | Théiste | Nécessitariste | Naturaliste | Sceptique | Moraliste | tient `G` | tient `¬G` | suspend |
|---|---|---|---|---|---|---|---|---|
| 7, étroite | -1 | -5 | +4 | 0 | 0 | -6 | +4 | 0 |
| 8, large | -8 | -10 | +4 | 0 | 0 | -18 | +4 | 0 |
| 10, étroite, types ajoutés | +8 | +4 | +15 | +16 | +25 | +12 | +15 | +41 |
| 11, large, types ajoutés | +1 | -1 | +15 | +16 | +25 | 0 | +15 | +41 |

Les nombres du synthétiseur, -6, +4, 0 et -18, +4, 0, sont **retrouvés**. Par membre et non par camp : -3, +4, 0 et -9, +4, 0. Le report allège donc qui tient `G` et charge qui tient `¬G`, sous les deux lectures ; il laisse qui suspend sans changement, sauf si l'on ajoute les types. Le module l'écrit (resultats.md, C-38). Ce n'est pas une preuve de partialité : chaque correction a son motif dans une fiche. Ce n'est pas neutre non plus.

Mes relevés, par qui profite de l'état actuel : `G` pour R-1, R-2, R-3, R-8, R-12 et R-17 ; `¬G` pour R-5 et R-14 ; qui suspend pour une part de R-10 ; aucun camp trouvé pour les autres. Suivre R-2 et R-3 rendrait au plus deux unités à qui tient `G`. Six relevés contre deux dans le même sens que les corrections : je le signale, sans en tirer de cause.

## 7. NON CONTRÔLÉ

- L'exactitude des types : je compte ce que couts.md écrit. Je n'ai pas relu les 213, 203, 209, 172 et 80 lignes de table des fiches ; un coût oublié au brouillon m'échappe.
- Les modèles de P2, P9, P2-A, P2-B et ceux des positions sans tenant (C-33, C-34) : textes comparés, aucun modèle relancé ici.
- Le sens des citations : le script contrôle qu'elles sont à la ligne dite, non qu'elles servent au propos. Les lignes nouvelles de C-17 ne sont contrôlées que par présence dans le dépôt.
- Les conjonctions niées du naturaliste (37 selon le débat) et celles du moraliste.
- L'effet de M9-3 (c) sur C9-6 ; les listes (p) de D-23 ; les branches de M9-10 par groupes entiers.
- La recherche complète des coûts d'ensemble (C-19) et des répliques aux charges (C-21).
- Les scripts du formalisateur, non lus : je dis que ses nombres se retrouvent, non que ses scripts sont bons.
- Un contrôle par un autre modèle que celui du formalisateur.
