---
title: "Question de Dieu : M7, débat"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, but, debat]
status: draft
updated: 2026-12-24
---

# M7, débat

Premier tour sur le [brouillon](index.md) : [théiste](tour1/theiste.md), [naturaliste](tour1/naturaliste.md), [nécessitariste](tour1/necessitariste.md), [sceptique](tour1/sceptique.md), [moraliste](tour1/moraliste.md), [vérificateur](tour1/verificateur.md). Suivent les verdicts provisoires du synthétiseur.

## Verdicts provisoires (2026-12-24)

Objet : les 79 objections des cinq membres au premier tour sur le brouillon de M7, les quatorze corrections du vérificateur, et les positions des membres sur les décisions M7-1 à M7-13.

- **Provisoire.** Tout verdict peut être contesté en réplique. Aucune décision n'est tranchée ici : un sens de mot, une clause du journal, la place d'un membre reviennent à l'utilisateur ou, en attendant, à l'[arbitrage provisoire](../../methode/decisions-provisoires.md).
- **Numérotation.** V-1 à V-14, Th-1 à Th-13, Na-1 à Na-14, Ne-1 à Ne-14, Sc-1 à Sc-20 et Mo-1 à Mo-18 sont les numéros des fichiers du premier tour. D-1 à D-23 sont les corrections demandées au formalisateur ([partie 7](#7-corrections-demandées-au-formalisateur)) ; à ne pas confondre avec les définitions D51 à D58, sans tiret. E-1 à E-20 sont les énoncés à contrôler ([partie 9](#9-ce-que-le-vérificateur-doit-recontrôler)). Les lignes citées sont celles du brouillon, commit 387dc3b.
- **Méthode.** Chaque objection a été lue contre le texte qu'elle vise, puis contre les contrôles du vérificateur (`check_m7.py`, 1819 contrôles, 0 échec, 40 mutants tués, d'après l'[annexe](../../annexes/verifications.md)). **Mes preuves et mes modèles sont faits à la main ; je n'ai exécuté aucun script de preuve.** « Refaite » veut dire : j'ai refait la dérivation à la main ; elle reste à encoder. Un accord entre membres n'est pas compté comme preuve.
- **Modèles cités.** Modèle 1 : `{a}`, `G` vraie. Modèle 2 : `{a} / ∅`, `¬G`. 𝔑 : `{g, c} / {g}`, `g → c`, `G` vraie. ℭ : `{a, c} / ∅`, `a → c`, `¬G`. `u` est hors de tout domaine.
- **Classes.** FONDÉE : le défaut signalé est établi sur pièces. FONDÉE EN PARTIE : une part l'est, une autre ne l'est pas, ou le remède demandé ne suit pas. À CONTRÔLER : l'objection tient tout entière à une route nouvelle, que j'ai refaite à la main et qu'aucun script versé ne couvre. RELÈVE DE M7-n : le verdict dépend d'une option non tranchée. NON FONDÉE : rien n'en tient.
- **Décompte.** Compté par script sur la table 1.2 : 79 FONDÉES, 8 FONDÉES EN PARTIE, 5 À CONTRÔLER, 1 RELÈVE DE M7-9, 0 NON FONDÉE, sur 93 lignes, une par objection ou correction.

| Membre | Lignes | Fondées | En partie | À contrôler | Relève d'une décision | Non fondées |
|---|---|---|---|---|---|---|
| Vérificateur | 14 | 14 | 0 | 0 | 0 | 0 |
| Théiste | 13 | 10 | 2 | 1 | 0 | 0 |
| Naturaliste | 14 | 11 | 2 | 1 | 0 | 0 |
| Nécessitariste | 14 | 13 | 1 | 0 | 0 | 0 |
| Sceptique | 20 | 18 | 1 | 1 | 0 | 0 |
| Moraliste | 18 | 13 | 2 | 2 | 1 | 0 |
| **ensemble** | **93** | **79** | **8** | **5** | **1** | **0** |

- **Réserve sur ce décompte.** Aucun rejet en entier, pour le troisième module de suite. « Fondée » porte sur le défaut, non sur chaque remède : des remèdes et des parts d'objection sont écartés ([liste](#ce-qui-est-rejeté)). Beaucoup de lignes visent le même défaut : la clause d'arrêt de D57 en fait trois, T95 en fait cinq, le modèle `Concourt(c, g)` quatre.

### 1. Verdicts

#### 1.1. Les convergences, d'abord

**(i) `Concourt(c, g)` heurte D2 par le sens.** Th-4, Na-8, Ne-6, Sc-8. Établi : D53 lit `Concourt(y, w)` « ce que fait `y` contribue à ce que `w` existe ou dure » ; dans 𝔑, le contingent contribuerait à ce que l'être nécessaire existe, alors qu'il ne dépend de rien (D2). Le modèle est permis par la lettre, `Concourt` étant sans axiome ; ce qu'il montre n'est le Dieu de personne.
  - Accord sur le modèle de remplacement : `{g, c, d} / {g}`, `g → c`, `g → d`, `Concourt(c, d)`. Refait : Lim_F1c, Lim_F1e, Pc, Pn_i, (b_L4) et H2_s y sont vraies. **La réserve M7-1 de T86 et de T89 pour Fo tombe alors.** Celle de D reste due, et le brouillon l'omet : `Vise(g, c, c)` demande la lecture M4-2 (a) (V-10).
  - Second défaut, distinct : à la lettre de la glose, toute cause concourt à son effet. Avec cette lecture, « D sans Fo » n'a plus de modèle : 24 choix sur 32, dans chaque camp. T86 (b) tient à ce que la glose ne soit pas prise au mot, et ne le dit pas.
  - Désaccord sur le remède : exclure la production du sens du mot (Th-4, premier choix) ; inscrire une hypothèse à part, Cc (Sc-8, et Th-4 à défaut) ou Lim_Fo (Ne-6) ; renommer « Concours » (Na-8). Cc et Lim_Fo n'ont pas le même texte (« cause directe » pour l'une, « cause » pour l'autre), et les prémisses qui les accompagnent diffèrent (Lim_F1e d'un côté, Pc et Acyc de l'autre). **Un seul nom, un seul énoncé, à fixer.**

**(ii) Ce qui est voulu pour soi-même n'est jamais une fin dernière.** Th-5, Na-3, Sc-7. Établi : D57 demande que `z` n'ait « pas lui-même de but donné dans `s` » ; avec `Vise(g, c, c)`, `c` en a un, lui-même, donc rien n'est dernier, alors que la question s'arrête bien là. Texte commun aux trois : « autre que lui-même ».
  - Refait : T91 (a) et (b), leurs modèles communs et leurs témoins gardent leur valeur. T91 (c), première moitié, le refus de D57 et le refus de Fde changent de modèle.
  - **Qui y gagne ?** Le théiste dit que cela coûte à `G`, le naturaliste que cela profite à `G`, le sceptique ni l'un ni l'autre. Le sceptique a raison : Fde et Fdt deviennent plus faciles, Fdn et Fdm plus difficiles, une de chaque sorte par camp. Les deux autres ne voient qu'une moitié.

**(iii) T95 dit plus que ce qu'elle prouve.** V-7, Na-12, Ne-11, Sc-16, Mo-18, et Th-13, troisième point. Établi, quatre défauts : le statut « DÉMONTRÉ » passe par L20 (b), qui est « SOUS la lecture de travail M7-1 » ; la phrase « dès que deux personnes la reçoivent à l'inverse » est fausse (que `P` accable l'un et console l'autre ne rend `¬P` insupportable à personne : la règle ne donne alors que `¬P`) ; (b) ne touche pas une règle bornée à « insupportable à tous » ; T95 montre qu'il faut un pont, non qu'il n'y en a pas.
  - Accord sur le fond : ni la détresse ni la consolation n'est, à elle seule, une preuve, d'aucun côté.
  - Désaccord sur la forme : le théiste demande une mention des deux ponts du désir, « Aucun n'est inscrit » ; le sceptique, qu'ils soient inscrits « par qui le soutient ». Et leurs ponts ne sont pas les mêmes : vers `¬G`, « ce qui est ainsi désiré est inventé » (Th) vise l'énoncé, « cette croyance n'a pas d'autre appui » (Sc) ne vise que l'appui.

**(iv) T88 et T90 comparent des choses inégales.** V-4, Na-2, Na-6, Th-2, Ne-12, Sc-3. Trois défauts, à ne pas mêler.
  - *T90, « (a′) et (b′) sont, elles, à la même mesure ».* Faux (V-4, Na-2) : `¬G` rend vraies les deux prémisses de (b′), qui lui équivalent ensemble ; `G` ne rend pas vraie Aut_n, prémisse de (a′).
  - *T88 (b) n'est pas la perte de `G`.* Qui a E1, Pc, (b), les choix successifs et Lim_F1c a Nd, avec ou sans être nécessaire (Th-2, refaite ; ℭ en est un modèle). Le brouillon met au compte de `G` seule ce qui vient de l'arrêt des causes.
  - *T88 (a) compare `¬G` à `G` nu.* Ce que `¬G` ôte, `G` ne le donne pas : il y faut un être nécessaire *qui vise* (Ne-12, Na-6). T94 (b) est à mettre à côté.
  - Le théiste et le nécessitariste appellent tous deux « T88 (e) » deux ajouts différents. Deux lettres.

**(v) Np : l'énoncé, son encodage et son aveu.** V-1, Mo-1, Mo-2, Mo-3, Sc-11, Sc-12, Mo-13, Mo-14, Na-13. Établi :
  - T92 (c) et (d) valent pour « qui affirme est tenu de quelque chose », non pour Np (V-1, Mo-1). « En clair : « tu dois prouver ce que tu affirmes » » ne suit donc pas. Le modèle commun, `Affirme(a)`, `Doit(a, a)`, le montre.
  - « ou de dire qu'il n'en a pas » a disparu de l'index (deux fois), de T92 et de la question 9 (Mo-3, vérifié). C'est la moitié de la thèse.
  - Np_r, telle qu'écrite, donne à l'aveu un pouvoir qu'il n'a pas : « Qui affirme sans preuve ni aveu n'a rien établi » laisse entendre que l'aveu établirait. Correction identique chez deux membres : l'aveu n'établit rien (Sc-12, Mo-13).
  - « renoncer à dire « tu ne devrais pas » » n'est demandé qu'à qui ne tient que Np_r ; Np ne donne pas davantage tous les « tu ne devrais pas » (Na-13, Mo-14).
  - Désaccord : le vérificateur garde l'encodage et écrit un pont ; le moraliste nomme l'encodage à part, Np_f, élargit `Tenu` et écrit `Affirme(x, φ)`. Le second remède touche M7-7 et M7-8.

**(vi) `EnVertu` ne dit pas de quelle obligation.** Sc-9, Mo-4. Établi : `EnVertu(x, w)` a deux places ; qui doit `y` en vertu de `g` et `z` en vertu de rien n'est pas descriptible, et Ov_e s'y lit de deux façons. Remède commun : trois places, `EnVertu(x, y, w)`. Personne ne s'y oppose. T92 (a), (b), (e) sont à refaire avec.

**(vii) `Examine(x)` emprunte les mots de D52.** V-13, Na-9, Sc-20, Mo-6. D56 l'écrit « `x` prend pour but d'examiner », alors qu'aucun énoncé ne relie `Examine` à `Adopte` (M7-11). Écrire « `x` examine ».

**(viii) D58, « fait savoir ».** Th-12, Sc-13, Mo-17. La glose dit « `x` fait savoir à `y` que… » et ajoute que cela n'exclut pas « une parole fausse » : on ne fait pas savoir le faux. Écrire « dit ». T93 dit alors « dit », non « su ».

**(ix) Où sont les fins sans auteur ?** Na-7, Sc-5, Th-6, Ne-5. D51 renvoie « un but que rien n'a visé » à D53. Établi : D53 n'en écrit qu'un, contribuer à autre chose, et exclut la contribution d'une chose à sa seule durée (Ne-5). D51 est aussi une convention, à dire (Sc-5) ; la fin qu'elle donne est celle de qui vise, non de la chose (Na-7) ; et « but donné » y couvre trois cas : voulue pour elle-même, voulue pour autre chose, assignée sans produire (Th-6), dont le dernier n'est pas écrit.

**(x) La table A est incomplète ; des sœurs manquent.** V-2, V-3, V-5, V-12, Na-4, Na-5, Sc-14, Mo-7, Mo-8, Ne-2, Th-3. Établi par le script du vérificateur : sept lignes manquent, et **« aucun énoncé n'y est des deux côtés » est faux** (cinq y passent : Ch_D, Rb_D, Aut_n, `¬`Bf, Rb_V) ; sept sœurs valides ne sont pas écrites, trois vers `¬G`, quatre vers `G`. Les membres en ajoutent d'autres, à la main. Table, sans rien admettre :

| N° | Prémisses | Conclusion | Source |
|---|---|---|---|
| R-1 | Fde ; si `G`, ce qui a une fin dernière en a une nécessaire ; aucune fin dernière n'est nécessaire | `¬G` | V-5, script |
| R-1 bis | Fde ; si `G`, toute fin dernière est nécessaire ; aucune ne l'est | `¬G` | Na-5, refaite ; deuxième prémisse plus forte |
| R-2 | Par_e ; si `G`, qui a reçu une parole en a reçu une d'un être nécessaire ; aucun être nécessaire n'en dit | `¬G` | V-5, script ; Na-5 en a une forme plus forte |
| R-3 | Eb_A, Ac_D, Aut_d, Aut_0 | `¬G` | V-5, script |
| R-4 | Fdm ; si `¬G`, toute chose contingente a une fin dernière | `G` | V-5, script |
| R-5 | une chose contingente qui se propose un but n'a reçu aucune parole ; si `¬G`, toutes en ont reçu une | `G` | V-5, script |
| R-6 | Eb_Ac ; ce qui a un but donné n'en prend aucun ; si `¬G`, tout contingent a un but donné | `G` | V-5, script |
| R-7 | une chose contingente n'a pas de but donné ; si `¬G`, tout contingent en a un | `G` | V-5, script |
| R-8 | Eb_A, Ac_N (« ne prend un but que ce qui en a un donné *par un être nécessaire* ») | `G` | Sc-14, refaite |
| R-9 | Ac_D, « qui vise une fin la prend pour but », Lim_F1c, « H3_F exercée partout » | `¬G` | Na-4, refaite |
| R-10 | tout être nécessaire choisit une chose dans `r`, Chv_r, Lim_C1c, Aut_0 | `¬G` | Th-3, refaite |
| R-11 | `¬`Ov_e, Ov_d | `¬G` | Mo-7 (h), refaite |
| R-12 | `¬`Ov_e ; si `¬G`, toute obligation l'est en vertu d'une chose qui existe | `G` | Mo-7 (i), refaite |
| R-13 | Np ; si `G`, un être nécessaire affirme, et on l'interroge ; aucun n'est tenu à rien | `¬G` | Mo-8 (j), refaite |
| R-14 | Np ; si `¬G`, une chose affirme, et on l'interroge ; Sans_O | `G` | Mo-8 (k), refaite |
| R-15 | Eb_L, Sans_LP ; ou Rb_L, Reste_LP | un être nécessaire vise, donc `G` | Ne-2, refaite |
| R-16 | Eb_L, Avec_LP ; ou Rb_L, Don_LP | non-H3_F | Ne-2, refaite ; aucun camp |
| R-17 | un être nécessaire choisit dans `r`, Chv_r, Lim_C1c | `¬`Aut_0 | Th-3, refaite |
| R-18 | Par_e, Par_n, Lim_Dit | un être nécessaire connaît, choisit ou vise | Ne-8, refaite |

Presque toutes ont la forme de L21 : un constat, et un « si ». Aucune n'a reçu d'appui, pris hors de sa conclusion, pour ce « si ». La longueur de la table ne dit rien.

**(xi) Trois cas, non deux.** Ne-1, Ne-2, Ne-3, Ne-12, Na-6, Sc-17. Établi : la question du module oppose « un Dieu bon et personnel à son absence » ; cette absence couvre `¬G`, et aussi le cas où un être nécessaire existe sans qu'aucun ne vise. Donc `G` et `¬G` ne sont pas les deux réponses à la question. Deux conséquences refaites : T90 (a) et (e) donnent plus que `G`, un être nécessaire *qui vise* ; T90 (a′), T91 (a), T92 (a) et T93 (a) ne le donnent pas (Ne-3). Et `G`, H3_F à la portée « au moins une fois » et H4_V, même avec Lim_F1c, ne donnent aucun but donné dans `r` (Sc-17 ; `{g} / {g, c}`, `g → c` et `Vise(g, c, c)` dans `s2`, `Bon(g)` partout). **C'est le résultat que la question demande, et il manque.**

**(xii) « Ouvert », « possible », « tout le reste ».** Ne-4, Sc-4, Na-13, Mo-12, Th-9. « tout le reste leur demeure ouvert » est faux : avec `G`, non-H3_F et Eb_D, sont fausses Aut_n, Aut_d, Avec_D et Don_N (Ne-4). Et un modèle montre qu'un énoncé n'est pas contradictoire, non qu'il est possible (T6 ; Sc-4). Les cinq lignes de T94 sont à refaire d'après les fiches et les positions prises à ce tour.

**(xiii) « Le cas ordinaire » est opposé à un camp plus qu'à l'autre.** Sc-6, Mo-10, contre Na-11. Établi : cité comme un fait contre Aut_n, Ov_F et Par_n, prémisses de routes vers `G` ; pour Nob, prémisse d'une route vers `¬G`, « aucune observation ne l'établit, sous la clause M4-2 (a) ». Même mesure : sous M4-2 (a) et M7-1 (a), aucun cas ordinaire n'est une observation admise. Il reste à expliquer, des deux côtés. Le naturaliste veut garder « C'est le cas ordinaire » à Aut_n : cela ne va qu'avec la phrase de tête du moraliste.

**(xiv) Le type des coûts.** Th-7, Na-11, Ne-10, Mo-16. Un critère unique est écrit (hypothèses, l. 18) ; il n'est pas appliqué de même à Fdn, Aut_n, Ov_e, Ov_F, Par_n. Le moraliste montre pourquoi : « une existence » ne dit pas laquelle, et E1 en donne déjà une. À préciser d'abord, à réappliquer ensuite, ligne par ligne.

**(xv) La table du coût existentiel.** Th-8, Na-14, Ne-1, Ne-13, Sc-2, Mo-15. Établi : « un donneur qui aurait pu ne pas être » est faux (n'être pas nécessaire n'est pas être contingent : `{a, b, c} / {a, d}`, `b → a`, `a → c`, `d → a` dans `s2`, `Vise(a, c, c)`) ; « malgré lui », « nul n'a manqué à le dire », « sans instance plus haute » disent plus que l'énoncé de leur ligne ; « des vies valent » n'est pas « une chose est bonne ». La colonne de gauche parle tantôt d'un être nécessaire, tantôt de quelqu'un.
  - Deux remèdes différents, compatibles : trois colonnes selon l'être nécessaire (Ne-1) ; une colonne « Pour qui suspend » (Sc-2). Les deux auteurs disent que la leur leur coûte.

**(xvi) Les comptes de routes.** V-6, Th-10, Na-1, Sc-18, Mo-6. Le vérificateur corrige les nombres, le naturaliste ajoute une colonne, le moraliste scinde des lignes, le théiste et le sceptique retirent le tableau. Partie 2.

#### 1.2. Table des 93 verdicts

Effet de la correction, une fois faite : `G`, elle ajoute une route ou un appui vers `G`, ou retire ou charge une route vers `¬G`, ou ôte à `G` une charge indue ; `¬G`, l'inverse ; 2, les deux ; N, neutre. **c.** : l'auteur la dit contre lui, ou elle l'est. « Mi » : point (i) de la liste ci-dessus, et ainsi de suite.

| N° | Cible | Verdict | Motif | Effet | Correction |
|---|---|---|---|---|---|
| V-1 | prémisses, l. 76 ; T92 (c), (d) ; hypothèses, l. 198 | FONDÉE | l'encodage de Np ne demande ni preuve ni aveu ; aucun pont n'est écrit | N | (v) ; D-14 |
| V-2 | table A, l. 64, 68 | FONDÉE | sept lignes manquent ; cinq énoncés passent des deux côtés | 2 | (x) ; D-16 |
| V-3 | table A, l. 59 ; T94 (a) | FONDÉE | « un être nécessaire bon rendrait Exb vraie » : il faut qu'il soit bon dans `r` | N | D-16 |
| V-4 | T90, conséquence, l. 150 | FONDÉE | `¬G` rend vraies les deux prémisses de (b′) ; `G` ne rend pas vraie Aut_n | `G` | (iv) ; D-13 |
| V-5 | bilan, l. 89 | FONDÉE | seules T89 (a)/(b) et (c)/(d) sont des miroirs exacts ; sept sœurs manquent | 2 | (x), R-1 à R-7 ; D-15, D-21 |
| V-6 | bilan, l. 66 à 75 | FONDÉE | les colonnes d'existence sont fausses au critère de M6. Sans objet si le tableau est retiré | 2 | (xvi) ; D-21 |
| V-7 | T95, l. 233 | FONDÉE | la contradiction demande `P` et `¬P`, non deux « contraires » | N | (iii) ; D-20 |
| V-8 | D55, l. 84 | FONDÉE | contrôlée par le vérificateur, relue | N | D-6 |
| V-9 | T93, conséquence, l. 202 | FONDÉE | `G`, H3_F et H4_V ne donnent pas même un but donné dans `r` ({g} / {g, c}, Sc-17) | N | D-9 |
| V-10 | statuts de T86, T89, l. 60, 122 | FONDÉE | `Vise(g, c, c)` emploie M4-2 (a), que le statut tait | N | (i) ; D-11 |
| V-11 | prémisses, après l. 52 | FONDÉE | `Partie`, `HorsTemps` sont employés sans être à la signature | N | D-4 |
| V-12 | tables B et C | FONDÉE | lignes manquantes, relues contre les routes | 2 | D-16 |
| V-13 | T91, l. 163 ; D56, l. 104 | FONDÉE | « (b) » désigne deux choses ; `Examine` parle d'un but pris | N | (vii) ; D-3 |
| V-14 | T90 (d), l. 148 | FONDÉE | un modèle commun sans cycle existe : `{a} / ∅`, `u → a`, `Vise(u, a, a)` | N | D-13 |
| Th-1 | D57, Fdn, Fdt, T91 | FONDÉE EN PARTIE | à la lettre de D31, une fin nécessaire se lit « en vue de ce qu'un être nécessaire existe » : établi. « Que personne ne tient » n'est pas montré ; et l'autre lecture attend M7-8 (b) | `G` | D-8, sans cette phrase |
| Th-2 | T88 (b) | FONDÉE | refaite : E1, Pc, (b), les choix successifs et Lim_F1c donnent Nd, avec ou sans `G` | `G` | (iv) ; D-12 |
| Th-3 | T94 (b), (e) ; table D | À CONTRÔLER | R-10 et R-17, refaites, valides ; le brouillon n'écrit que la portée « partout » et GP_F | 2 | D-15 |
| Th-4 | D53 ; T86 ; T89 | FONDÉE | glose vraie de toute cause ; modèle contre le sens de D2 | `G` | (i) ; D-4 |
| Th-5 | D57 | FONDÉE | `Vise(g, c, c)` ne donne aucune fin dernière, alors que la question s'arrête | 2, c. | (ii) ; D-8 |
| Th-6 | D51, « but donné » | FONDÉE | trois cas sous un mot ; l'assignation sans production n'est pas écrite | 2 | (ix) ; D-2 |
| Th-7 | coûts de Fdn, Avec_L, Don_L | FONDÉE | même forme, types différents ; « ne vise, ne fonde ou n'appelle rien » est faux pour A et Fo | 2 | (xiv) ; D-17 |
| Th-8 | table existentielle ; D55 | FONDÉE | quatre cases disent plus que leur ligne | 2 | (xv) ; D-18 |
| Th-9 | T94 (a) et ligne du théiste | FONDÉE | le modèle de (a) ne vérifie pas Exm, Cb, Cm, Pd, Exr, Exf, que sa fiche tient | N | (xii) ; D-19 |
| Th-10 | bilan, trois nombres | FONDÉE | refait : Aut_n donne Sans_D, Aut_d et Aut_0 donnent Avec_D, Ov_e et Ov_F donnent Sans_O, Ov_d et Ov_0 donnent Avec_O | N | (xvi) ; D-21 |
| Th-11 | D54, « but bon » | FONDÉE | la définition exige que la fin existe ; une fin absente, visée et bonne, n'est pas un but bon. D38 admet « une chose absente et bonne » | N | D-5 |
| Th-12 | D58, `Doit`, M7-4, question 6 | FONDÉE | « fait savoir » exclut le faux ; `Doit` ne dit pas « s'abstenir » ; « faire sien » s'écrit `Vise(x, y, z)` et `Adopte(y, z)`, sans mot de plus | N | D-7, D-9, D-22 |
| Th-13 | T93 ; Bf ; T95 | FONDÉE EN PARTIE | « qu'avec Bf » dit nécessaire ce qui est suffisant : établi ; point 2 refait. Mais « Bf, Ob_D, une parole y suffiraient » est faux : il faut aussi H3_F exercée dans `r` et H4_V dans `r` (V-9) | `¬G`, c. | D-9, texte de V-9 ; D-20 |
| Na-1 | bilan, trois nombres | FONDÉE EN PARTIE | le fait est exact (refait à la main) : sept routes sur huit vers `¬G`, aucune des sept vers `G`. « L'écart n'est pas que d'écriture » n'est pas établi : T90 (a), récrite avec « Aut_n si `¬G` », qui équivaut à Sans_D (vérificateur), entre dans la même classe | `G`, c. | (xvi) ; une phrase, sans colonne ; D-21 |
| Na-2 | T90, conséquence | FONDÉE | comme V-4 | `G`, c. | D-13 |
| Na-3 | D57 ; T91 (c) | FONDÉE | comme Th-5. L'effet n'est pas au seul profit de `G` | 2, c. | (ii) ; D-8 |
| Na-4 | Ac_D ; T90 (e) | À CONTRÔLER | R-9, refaite, valide ; Ac_D passerait alors « les deux » | `¬G` | D-15 |
| Na-5 | bilan ; table B | FONDÉE | les deux sœurs manquent, V-5 l'établit sous une forme plus faible ; une forme à choisir | `¬G` | (x) ; D-15 |
| Na-6 | T88, conséquence | FONDÉE | `¬G` est comparée à `G` sans rien d'autre | `G`, c. | (iv) ; D-12 |
| Na-7 | D51 | FONDÉE | la fin est celle de qui vise ; la glose la met à la chose | `¬G` | (ix) ; D-2 |
| Na-8 | D53 ; modèles de Fo | FONDÉE | « fonction » dit plus que `Concourt` ; même modèle que Th-4 | N | (i) ; D-4 |
| Na-9 | D56, D52 | FONDÉE | `a` « prend pour but » et ne prend rien pour but : modèle 2, `Examine(a)`, `Adopte` vide | N | (vii) ; D-3 |
| Na-10 | Aut_n | FONDÉE | deux énoncés autour d'un « : » ; modèle refait, le but `b` de `c` n'est donné que par `b` | N | D-13 |
| Na-11 | coût d'Aut_n, d'Ov_F, de Par_n | FONDÉE EN PARTIE | le type est faux au critère écrit (modèle 1, `Vise(u, a, a)`), et le coût ne se compte qu'une fois. Mais « C'est le cas ordinaire », qu'il garde, tombe sous (xiii) | `¬G` | (xiv) ; D-17 |
| Na-12 | T95 | FONDÉE | statut et phrase, voir (iii) | N | D-20 |
| Na-13 | T92, conséquence ; T94, sa ligne | FONDÉE | la forme conditionnelle reste à Np_r ; la charge vaut pour quiconque ; sa fiche suspend, « ouvert » est inexact | `¬G` | (v), (xii) ; D-14, D-19 |
| Na-14 | table existentielle | FONDÉE | consolation donnée à une seule colonne ; « non nécessaire » pris pour « contingent » ; l'espérance manque, que la contrainte 3 nomme | `G`, c. | (xv) ; D-18 |
| Ne-1 | « Dieu » ; table existentielle ; index, question 2 | FONDÉE | l'absence d'un Dieu personnel n'est pas `¬G` : modèle 1, `Vise` vide | N | (xi) ; D-10, D-18 |
| Ne-2 | motifs d'Avec_L, Don_L, Tb_N, Fdt, Ov_d | FONDÉE | les motifs supposent quelqu'un ; les énoncés, non. R-15, R-16 à encoder. Réserve : Fdt l'avoue déjà à demi | 2 | (xi) ; D-10, D-15 |
| Ne-3 | T90 (a), (e) | FONDÉE | refaite : Eb_D et Aut_n donnent qu'un être nécessaire vise ; (a′), T91 (a), T92 (a), T93 (a), non | `G`, c. | (xi) ; D-13 |
| Ne-4 | T94, sa ligne, « En clair » ; index | FONDÉE | « tout le reste » est faux : avec ses thèses, cinq énoncés du module tombent | N | (xii) ; D-11, D-19 |
| Ne-5 | D51, D53, M7-3 | FONDÉE EN PARTIE | le renvoi est faux : établi. `Tend` ajoute un terme premier : c'est une option de M7-3, non une correction | N | (ix) ; D-2 ; option à écrire |
| Ne-6 | D53 ; T86 ; T89 | FONDÉE | comme Th-4 et Sc-8 ; Lim_Fo refaite | N | (i) ; D-4 |
| Ne-7 | Fdt, D57 | FONDÉE | être visé n'est pas viser : `{g, b, c} / {g}`, `g → b`, `b → c`, `Vise(b, c, g)`. Remède à ajuster : l'énoncé de Fdt ne dit ni par qui ni vers qui | 2 | D-8 |
| Ne-8 | D52, D58 | FONDÉE | modèle 1, `Adopte(a, a)`, `Dit(a, a, a)`, sans `Vise`, `Choisit` ni `Connaît` ; M5 et M6 ont leur limite (Lim_Tp, Lim_J), M7 non. R-18 à encoder | `G`, c. | D-15 |
| Ne-9 | hypothèses, « Ces quatre formes sont Fnd, O_F, Dép et O_D » | FONDÉE | vérifié en M5 : Fnd et Dép disent « l'attitude » ; `EnVertu` n'en demande aucune | N | D-7 |
| Ne-10 | coûts de Fdn, Don_L, Tb_N | FONDÉE | comme Th-7 ; « voulue » pour « visée » à Tb_N | N | (xiv) ; D-17 |
| Ne-11 | L20, « Coûte à » ; T95 | FONDÉE | L20 ne coûte rien à qui ajoute une prémisse | N | (iii) ; D-20 |
| Ne-12 | T88 | FONDÉE | c'est l'absence d'un être nécessaire *qui vise* qui ôte le donneur. Son ajout, refait, est valide ; ses prémisses donnent déjà `G` : le dire | `G`, c. | (iv) ; D-12 |
| Ne-13 | « vaut », Eb_V | FONDÉE | « des vies valent » n'est pas « une chose est bonne » (D38 : « Dit de quelqu'un, il ne dit pas qu'il agit bien ») ; suite à M7-5 | N | (xv) ; D-5, D-18 |
| Ne-14 | Aut_0 ; « raisons opposées » | FONDÉE | motif prêté à qui pose non-H3_F sans route ; les deux tiennent le même énoncé | N | D-19 |
| Sc-1 | D55, Rb_L, M7-2 | FONDÉE | une négation n'est pas un manque ; le passage est une prémisse. L'option (f) s'ajoute à M7-2, elle ne la tranche pas | N | D-6, D-22 |
| Sc-2 | coût existentiel | FONDÉE | « perd » suppose que ce qui change vaille ; modèle refait contre « aurait pu ne pas être » ; rien pour qui suspend | N, c. | (xv) ; D-18 |
| Sc-3 | T88, textes | FONDÉE | « une chose », « rien », « aucune » n'y sont pas pris à la même portée | `G` | (iv) ; D-12 |
| Sc-4 | T86, « En clair » ; index | FONDÉE | du concevable au possible, pas de passage (T6) | N | (xii) ; D-11 |
| Sc-5 | D51 | FONDÉE | que donner demande de produire est une convention, à dire | N | (ix) ; D-2 |
| Sc-6 | « le cas ordinaire », cinq lignes | FONDÉE | (xiii) | 2 | D-17 |
| Sc-7 | D57 | FONDÉE | comme Th-5, avec le compte juste des effets | 2 | (ii) ; D-8 |
| Sc-8 | D53 ; T86 | FONDÉE | Cc est fausse dans les 64 modèles, et T86 ne le dit pas | N | (i) ; D-4 |
| Sc-9 | D56, `EnVertu` | FONDÉE | deux places ne disent pas de quelle obligation | N | (vi) ; D-7 |
| Sc-10 | index, l. 42 ; bilan, l. 86 | FONDÉE | T92 (a) résumée sans Ov_e ; à étendre à T90 (e), résumée sans Aut_n | `¬G` | D-21 |
| Sc-11 | hypothèses, l. 24 ; L21 | FONDÉE | la prose dit « doit » d'un membre pendant qu'Eb_O est en question | N, c. | (v) ; D-14 |
| Sc-12 | Np_r | FONDÉE | l'aveu n'établit rien (D15, D16) | N | (v) ; D-14 |
| Sc-13 | D58 | FONDÉE | (viii) | N | D-9 |
| Sc-14 | T90 (e), (f) | À CONTRÔLER | R-8, refaite, valide ; la sœur exacte d'Inc_N est Ac_N. V-5 donne à (f) une autre sœur, R-6 : les deux sont justes, l'une garde le donneur, l'autre le retourne | `G` | D-15 |
| Sc-15 | Aut_n, motif | FONDÉE | ℭ, `Vise(a, c, c)` : `a` donne un but, n'en a reçu aucun, n'est pas nécessaire | `¬G` | D-13 |
| Sc-16 | T95 | FONDÉE | (iii) | 2 | D-20 |
| Sc-17 | T94 ; sa ligne | FONDÉE | (xi) ; modèle refait | N | D-19 |
| Sc-18 | bilan, l. 66 à 75 ; hypothèses, l. 68 | FONDÉE EN PARTIE | le reproche porte : un nombre qui ne mesure rien n'a pas à être mis en gras. Mais la phrase qu'il garde, « aucun énoncé n'y est des deux côtés », est fausse (V-2) | N | (xvi) ; D-21 |
| Sc-19 | bilan, questions 3 à 6 | FONDÉE | l'effet annoncé d'un « oui » ou d'un « non » n'est pas celui qui suit | N | D-22 |
| Sc-20 | T87 (c) ; M7-9 (c) ; M7-11 (b) ; D56 | FONDÉE | Acyc manque à l'énoncé ; T92 (c), (d) sont des conditionnels et ne tombent pas | N | D-3, D-11, D-22 |
| Mo-1 | encodage de Np | FONDÉE EN PARTIE | cinq pertes, établies. Les remèdes (iii) et (iv) élargissent `Tenu` et donnent à `Affirme` un énoncé pour terme : ils relèvent de M7-7 et de M7-8 | N | (v) ; D-14 |
| Mo-2 | Np, texte signé | RELÈVE DE M7-9 | l'auteur d'un énoncé peut le réviser, en le déclarant ; la forme à inscrire (Np, Np_c, Np_r) est ce que M7-9 décide | N | texte reproduit en D-14 |
| Mo-3 | index, T92, question 9 | FONDÉE | l'aveu y a disparu quatre fois ; vérifié | N | (v) ; D-14, D-22 |
| Mo-4 | D56, `EnVertu` | FONDÉE | (vi) | N | D-7 |
| Mo-5 | Sans_O, motif | FONDÉE | « tout est permis » parle d'interdit ; `Doit` n'en dit rien sans un pont | 2 | D-7 |
| Mo-6 | D56 ; prémisses, l. 14 ; T86, T89 | FONDÉE | « cinq lectures » de « but » et « O n'est pas une lecture de « but » » dans le même brouillon | N | (vii) ; D-3, D-21 |
| Mo-7 | table A ; T92 | À CONTRÔLER | R-11 et R-12, refaites, valides | 2 | D-15 |
| Mo-8 | Np, Exa | À CONTRÔLER | R-13 et R-14, refaites, valides ; que Np lie un être nécessaire suit de son « qui » | 2 | D-15 |
| Mo-9 | Ov_F ; M7-10 ; D58 | FONDÉE EN PARTIE | « c'est le cas ordinaire de la promesse » suppose qu'une promesse oblige : établi. `Promet` et `Commande` relèvent de M7-10 | N | D-17 ; option à écrire |
| Mo-10 | hypothèses, cas ordinaires | FONDÉE | (xiii) ; « suffit » dit trop | `G` | D-17 |
| Mo-11 | « vaut la peine » | FONDÉE | trois sens sous un mot ; le choix est M7-5, l'équivoque se dit sans attendre | N | D-5 |
| Mo-12 | hypothèses, l. 14 ; T94 ; Ob_D | FONDÉE | vérifié : sa fiche (M5) « écarte » Exb et sa négation ; Np_c et Np_r ne sont pas de lui | N | D-23 |
| Mo-13 | Np_r | FONDÉE | comme Sc-12 | N | (v) ; D-14 |
| Mo-14 | T92, conséquence | FONDÉE | comme Na-13, premier point | N | (v) ; D-14 |
| Mo-15 | table existentielle, Eb_O, Eb_A | FONDÉE | possibilités à gauche, privation à droite | `¬G` | (xv) ; D-18 |
| Mo-16 | hypothèses, l. 18 ; Ov_e | FONDÉE | vérifié en M5 : le refus de Fnd laisse une valeur qui « peut tenir à autre chose qu'une attitude, ou à rien » ; la seconde moitié a disparu du transport | N | (xiv) ; D-17 |
| Mo-17 | D58 ; T93 | FONDÉE | (viii) | N | D-9 |
| Mo-18 | T95 (b) | FONDÉE | (iii) | N | D-20 |

#### Ce qui est rejeté

- **Th-1**, « sous une forme que personne ne tient » : rien ne le montre.
- **Th-5** et **Na-3**, l'effet d'un seul côté ; ils se contredisent, et chacun ne dit qu'une moitié.
- **Th-13**, « Bf, Ob_D, une parole y suffiraient ».
- **Na-1**, « l'écart n'est pas que d'écriture », et la quatrième colonne.
- **Na-11**, « C'est le cas ordinaire », gardé sans la phrase de tête.
- **Ne-2**, « avoue deux fois » : Fdt aussi l'avoue, à demi. **Ne-7**, son texte pour Fdt.
- **Sc-18**, la phrase à garder à la l. 68.
- Tout ce qui trancherait ici M7-3 (Ne-5, `Tend`), M7-7 et M7-8 (Mo-1), M7-9 (Mo-2), M7-10 (Mo-9).

#### Où les membres se contredisent

| Point | D'un côté | De l'autre | État |
|---|---|---|---|
| D57, à qui profite-t-elle ? | Th : coûte à `G` | Na : profite à `G` ; Sc : à personne nettement | Sc a raison, (ii) |
| Tableau des nombres | V-6 le corrige ; Na-1 lui ajoute une colonne ; Mo-6 le scinde | Th-10, Sc-18 le retirent | ouvert ; partie 2 |
| `Concourt` et la cause | Th-4 : la production hors du sens | Sc-8, Ne-6 : une hypothèse à part ; Na-8 : changer le nom | ouvert ; à la réplique |
| Coût existentiel | Ne-1 : trois colonnes, un être nécessaire qui vise, un qui ne vise pas, aucun | Sc-2 : une colonne pour qui suspend, et « qu'est-ce qui change » au lieu de « que perd » | compatibles ; à écrire ensemble |
| Cas ordinaire | Na-11 le garde à Aut_n | Sc-6 le retire ligne par ligne ; Mo-10 le garde avec une phrase de tête | la phrase de tête suffit aux trois, à confirmer |
| Type du coût d'Aut_n | Na-11 : épistémique, métaphysique avec Lim_F1e | Th-7, Ne-10 : la même mesure que Fdn | un critère (Mo-16) d'abord |
| Np encodée | V-1 : garder l'encodage, écrire le pont | Mo-1 : la nommer Np_f, élargir `Tenu` | ouvert ; M7-7, M7-8 |
| Np_r et l'aveu | brouillon : « sans preuve ni aveu » | Sc-12, Mo-13 : l'aveu n'établit rien | tranché par D15, D16 |
| Sœur de T90 (e), (f) | V-5 : R-3 et R-6 | Sc-14 : R-8 | toutes valides, à inscrire sous leurs noms |
| Sœurs de T91 (a), T93 (a) | V-5 : deuxième prémisse faible | Na-5 : deuxième prémisse forte | la faible suffit |
| Ponts du désir (T95) | Th : les mentionner, « Aucun n'est inscrit » | Sc : à inscrire par qui les soutient | ouvert |
| La fin sans auteur | Ne-5 : un mot de plus, `Tend` | Na : garder (a), signaler la fonction d'origine | M7-3 |
| Une fin peut-elle être un état de choses ? | Th : (b), intérêt déclaré ; Mo : « (b) est requis » pour l'obligation | Na, Ne, Sc : (a) | M7-8 |
| Promettre, commander | Mo : (b), deux mots | les quatre autres : (a) | M7-10 |

Un membre contre le vérificateur : Th-13 contre V-9 (V-9 retenue) ; Mo-1 contre V-1 sur le remède (ouvert) ; Sc-14 à côté de V-5 (aucune des deux n'a tort).

### 2. L'asymétrie

**Ce que chacun dit.** Le formalisateur : dix-sept routes vers `G`, dix-huit vers `¬G`, et « **Aucun de ces nombres n'est un appui pour un camp.** » Le vérificateur : les routes sont exactes, la colonne des existences ne l'est pas. Le naturaliste : ajouter une colonne. Le moraliste : scinder les lignes selon les lectures de « but ». Le théiste et le sceptique : retirer les nombres.

| Mesure | Brouillon, `G` / `¬G` | Vérificateur, `G` / `¬G` | Ce qui la fait varier |
|---|---|---|---|
| Routes écrites | 17 / 18 | 17 / 18, toutes valides, aucune prémisse superflue | le découpage ; les ajouts R-1 à R-14 |
| Une prémisse que la conclusion rend vraie | 11 / 17 | 11 / 17 | l'écriture |
| Une prémisse d'existence | 11 / 11 | 17 / 11, au critère de M6 | la forme de `G` |
| Table A : refus qui servent un camp | 31 / 33 | 34 / 37 ; 33 / 36 si Rb_V reste à M5 | les omissions |
| Énoncés des deux côtés en table A | 0 | 5 ; 4 si Rb_V reste à M5 | les omissions |

**Établi.**

1. **La colonne des existences mesure la forme de `G`.** Texte du vérificateur, à la place du compte : « toute route vers `G` a une prémisse fausse dans la situation unique et vide, et toute route vers `¬G` en a une fausse dans le modèle 1. » La seconde moitié est le pendant exact de la première : une route ne conclut à `X` que si ses prémisses sont fausses là où `X` l'est.
2. **La colonne « rendue vraie » mesure l'écriture**, comme en M5 et en M6 : toute route se récrit avec une prémisse que sa conclusion rend vraie, des deux côtés.
3. **Le fait du naturaliste est exact, et il est de forme.** Hors T89, sept routes sur huit vers `¬G` (toutes sauf T90 (d)) n'ont, à part leur constat, que des prémisses que `¬G` rend vraies ; aucune des sept routes vers `G` n'est dans ce cas. Compte refait à la main. Mais T90 (a) y entre dès qu'on écrit « Aut_n si `¬G` » au lieu d'Aut_n. Ce qui reste, et qui se dit sans nombre : Aut_n, Ov_e, Ov_F et Par_n, *telles qu'écrites*, disent plus que leur conclusion n'en demande, et cet excès est à appuyer.
4. **Beaucoup de routes de T90 à T92 sont des lignes de T89 dont le « si » est tiré d'autres prémisses** (Th-10). Aut_n donne Sans_D ; Aut_d et Aut_0 donnent Avec_D ; Ov_e et Ov_F donnent Sans_O ; Ov_d et Ov_0 donnent Avec_O. Les compter à côté de T89 compte deux fois le même point.
5. **T90 (b′) est la seule des trente-cinq dont les prémisses, prises ensemble, équivalent à la conclusion** (vérificateur). C'est la seule marque qui distingue une route, et elle est contre elle.

**Non établi.**

- Que les charges soient égales, ou inégales. Aucun de ces nombres ne mesure une force.
- Qu'un camp soit mieux appuyé. Aucun membre ne donne, pris hors de sa conclusion, un appui aux « si » de ces routes : ni à Sans_L, Reste_L, Aut_n, Ov_e, Ov_F, Par_n, ni à Avec_L, Don_L, Aut_d, Ov_d, Par_d.
- Que la liste soit complète. Le premier tour l'a allongée ; un autre lecteur l'allongerait encore.

**Texte demandé.** Au bilan, à la place des trois nombres (Sc-18) : « Le nombre des routes dépend du découpage, et celui des prémisses que la conclusion rend vraies dépend de l'écriture ; aucun n'est donné. La symétrie se juge paire par paire. » Puis la phrase du théiste : « Toute route qui part d'un constat `P` est un cas de L21, sa conditionnelle étant tirée des autres prémisses. Ce que T90 à T93 ajoutent n'est pas une route de plus : c'est un motif pour le « si », que l'on peut discuter. » Puis le point 1 ci-dessus. Le tableau paire par paire reste, corrigé par V-5. Si le formalisateur garde les nombres, ce sont ceux du vérificateur.

**À éprouver.** Le point 3 et sa récriture (E-19) ; le point 4 sur chaque ligne (E-19).

### 3. Les treize décisions, positions des cinq membres

Rien n'est tranché ici. **L'accord des cinq n'est pas un argument** : il dit que nul ne s'y oppose, non que l'option est juste. « Sert » a le sens (r) de M3-8, au commit 4d956b5 ; « à part » : par une hypothèse inscrite après.

| N° | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| M7-1 | (a), **intérêt** : « (b) toucherait T12 (e), donc L7, ma seule route » | (a) ; « Elle me coûte » | (a) ; « elle garde L7 à `G`, donc me sert » | (a) ; « **Elle m'arrange** […] À faire défendre par un autre que moi » | (a) ; retire « pris pour observé » |
| M7-2 | (a) ; (b) le servirait par le mot | (a) ; élire A l'arrangerait | (a), avec la tendance ; (c) l'arrangerait | (a), V à part, option (f) ajoutée | (a) |
| M7-3 | (a) ; (b) rendrait Prov plus facile | (a), signaler la fonction d'origine | (a), avec (c), la tendance, à part ; « **(b) me servirait** » | (a) | (a) |
| M7-4 | (a), « faire sien » dérivé | (a) | (a) | (a), limite dite | (a), les deux sens signalés |
| M7-5 | (a), avec Th-11 | (a), et `BonPour` inscrit à côté, intérêt déclaré | (a), avec Ne-13 | (a), `BonPour` signalé | (a) amendée : « est bonne » |
| M7-6 | (a), avec « une chose contingente » | (a) | (a) | (a) | (a) |
| M7-7 | (a) | (a) | (a) | (a), `EnVertu` à trois places | (a) amendée ; refuse (c) |
| M7-8 | **(b)**, à défaut (a) ; **intérêt déclaré** | (a), limite écrite aussi en D52 | (a) | (a) ; « **Elle m'arrange aussi**, à moitié » | (a) pour `Vise` et `Adopte` ; pour l'obligation, « (b) est requis » |
| M7-9 | (a) pour l'inscription, les trois formes séparées ; ne tient que Np_r | (c) pour ce qu'il tient ; Np et Np_c restent inscrites | (c) pour l'examen ; (a), (b) restent inscrites | (c) pour lui ; les trois inscrites | (a), texte de Mo-2 |
| M7-10 | (a) | (a) | (a) | (a), texte de Sc-13 | **(b)**, sans rien y mettre de dû |
| M7-11 | (a) | (a), ponts nommés comme hypothèses | (a) | (a), sa réponse écrite au module | (a), `Examine` corrigé |
| M7-12 | (a) | (a), T94 (b) à côté de T88 | (a), trois cas écrits | (a), avec T94 (a′) | (a) |
| M7-13 | (b), choix à l'utilisateur | (b), choix à l'utilisateur | (b), décision à l'utilisateur | **position non prise** ; « je suis partie » | (b), « avis intéressé » |

**Intérêts déclarés, à lire avec les votes.** M7-1 (a) : le théiste et le nécessitariste y gardent L7, le sceptique y garde sa réserve ; seul le naturaliste la dit coûteuse pour lui, et le moraliste y perd un appui de Np. M7-8 : le sceptique gagne à (a), le théiste à (b). M7-13 : le moraliste est l'objet de la décision, le sceptique s'en dit partie.

**Ce que chaque option sert, et coûte.** L'option de base (a) est sans correction propre partout, sauf M7-9 et M7-13 ; les corrections de la [partie 7](#7-corrections-demandées-au-formalisateur) lui sont dues de toute façon.

- **M7-1.** (a), exclure : aucun camp, « elle garde L7 à `G`, par T12 (e) » ; rien au journal. (b), admettre dans les bases : « ôte L7 à `G` tant que T12 (e) n'est pas refait » ; rouvre M4-2, M5-8, M6-2 ; coûte T12 (e), L20, et tous les modèles où un être nécessaire porte un mot de M7. (c), admettre dans les seules observations : les deux camps, à part ; rouvre les mêmes ; coûte les statuts de T92, et du même coup ceux d'Eb_A, d'Exa et d'Eb_Ac. *Fait nouveau* : la réserve doit être écrite aussi pour D (V-10), et n'a plus à l'être pour Fo (D-4). *Sœurs* : M5-8 et M6-2 sont « Non arbitrée. (a) sert de lecture de travail » ; M4-2, de même, sert de lecture de travail.
- **M7-2.** (a), quatre lectures : aucun. (b), D ; (c), A ; (d), Fo ; (e), V : aucun camp trouvé, chacune gardant dans T89 une route de chaque côté. (c) à (e) s'éloignent du journal, l. 140. (b) restreint T89, T90 (e), (f), T93 (d) ; (c) à (e) font récrire T87, T88, T90, T91, T94. *Fait nouveau* : une option (f), « la question ne s'applique pas à l'existence prise en entier » (Sc-1) ; ce qu'elle sert n'a pas été cherché.
- **M7-3.** (a), la fonction à part : aucun. (b), un dessein de personne : les deux, à part (Prov plus facile, Has et Rb_D plus difficiles) ; rouvre D31 et M4-8 ; coûte D51, D53, D57, T53, T55, T87, T88, T90. *Fait nouveau* : une option (c), la tendance, `Tend(y, z)` (Ne-5), mot sans axiome ; aucun camp trouvé par son auteur ; une lecture de plus, donc T86 et T89 à étendre.
- **M7-4.** (a), un mot : aucun. (b), deux mots : les deux, à part (Ac_D vraie par le mot, vers `G` ; Inc_N plus facile, vers `¬G`) ; rien au journal ; coûte D52, Eb_A, Ac_D, Inc_N, Ob_A, T86. *Fait nouveau* : « faire sien » le but reçu s'écrit sans mot de plus, `Vise(x, y, z)` et `Adopte(y, z)` (Th-12) ; le motif de (b) s'en trouve réduit.
- **M7-5.** (a), `Bon` ; (b), un mot propre ; (c), `BonPour` : aucun camp trouvé pour aucune. (b) et (c) coûtent D54, Eb_V et ses sœurs, et leurs lignes de la table A. *Fait nouveau* : trois sens de « vaut la peine » (Mo-11), dont aucun des trois mots n'écrit le dernier, la comparaison.
- **M7-6.** (a), portées séparées : aucun. (b), toute chose : **`¬G`** (Eb_D devient Ch_D, qui le sert avec Lim_F1c). (c), le monde-chose : aucun trouvé ; rouvre M4-6. (b) et (c) coûtent T86, T89, T90, T91. *Fait nouveau* : Ch_D sert aussi `G`, avec Lim_F1e et Exf, ou avec Aut_n et E1 (V-2, V-12) ; la ligne du bilan est à compléter : `¬G`, et `G` à part (texte du synthétiseur).
- **M7-7.** (a), `Doit` : aucun. (b), `Tenu(y)` : aucun ; rouvre M5-9 ; D56 y perd l'obligation non remplie. (c), « ce serait bien » : les deux, à part ; rouvre M5-9 et D38 ; coûte T86, T92, T93 (c), (d). *Fait nouveau* : dans (a) même, trois demandes, `EnVertu` à trois places (sans opposant), un état de choses pour objet (M7-8), un pont vers « interdit » (Mo-5).
- **M7-8.** (a), non écrite ; (b), `Vise` prend un énoncé : aucun camp trouvé. (b) rouvre D31 ; coûte D31, D51, D52, D57, Bf, et Sds de M6. *Fait nouveau* : la question se pose aussi pour `Doit` (Mo-1), et une réponse différente pour viser et pour devoir est possible ; son auteur en dit le coût, « une dissymétrie d'écriture entre viser et devoir ».
- **M7-9.** (a), catégorique, et (b), sous condition : les deux, à part, avec Exa ou Exa_c. (c), règle : aucun. Rien au journal ; (b) et (c) touchent la fiche du moraliste. *Fait nouveau* : aucun membre ne demande d'en retirer une ; (c) ne fait pas « tomber » T92 (c) et (d), qui sont des conditionnels (Sc-20). Le tenant de Np en donne un texte révisé (Mo-2).
- **M7-10.** (a), la parole seule : aucun. (b), deux mots : aucun camp trouvé ; rien au journal ; coûte D58, des hypothèses et leurs sœurs, T93. Seul le moraliste la demande.
- **M7-11.** (a), rien d'inscrit : aucun. (b), inscrit : les deux, à part ; demande M7-1 (c). *Fait nouveau* : pour Eb_A, (b) demande aussi « que l'examen compte comme une chose » (Sc-20).
- **M7-12.** (a), `G` seul : aucun. (b), `G` avec H3_F et H4_V partout : **`¬G`** plus facile, à part ; rouvre D1, le journal, M4-4, M5-4. (c) : selon la lecture. *Fait nouveau* : même avec (a), le module doit écrire trois cas, non deux (Ne-1), et T94 (a′) (Sc-17).
- **M7-13.** (a), il reste ; (b), il reste et prend position ; (c), il se retire : aucun camp. (c) rouvre le journal, l. 80, et laisse Np sans tenant. *Fait nouveau* : il a pris position à ce tour ; (a) et (b) ne diffèrent plus que par ce que sa fiche en retient.

**Décisions où toutes les options servent un camp : aucune**, d'après la colonne du bilan, que le script ne contrôle pas. M7-1 en est la plus proche : (a) ne sert personne au sens (r), mais garde à `G` une route que (b) lui ôte. Le théiste, le naturaliste, le nécessitariste et le sceptique le relèvent. C'est à l'orchestrateur de dire si la règle appliquée à M5-8 et à M6-2 vaut encore.

### 4. Positions et coûts

Chaque ligne rapporte ce que le membre écrit à ce tour. « Assume » : pose sans appui ; « suspend » : ne tient ni l'énoncé ni sa négation.

| Membre | Pose ou tient | Nie | Suspend, ou non pris | Ce que cela lui coûte |
|---|---|---|---|---|
| Théiste | assume Chv_r, Eb_A, Eb_Ac, Exa ; tient Eb_D (par sa route), Eb_V, Nd, Np_r | Ch_D, Rb_D, Rb_A, Rb_V, Aut_0, Avec_D, Avec_A, Avec_V, Has, Has_c, Fdep | suspend Tb_N, Nob, Fde, Fdm, Fdt, l'obligation, Ov_F, Ov_0, Bf ; position non prise : Fo, Cc | ne peut pas dire que ce que Dieu vise est bon ; Chv_r est sans appui |
| Naturaliste | assume `¬G` et, pour la première fois, Eb_A ; tient Np_r | Rb_A, Sans_A | suspend D, Fo, V, O, Exa | aucun reproche catégorique ; aucune réponse à « en vue de quoi tout existe » |
| Nécessitariste | tient Eb_D, Eb_A, Eb_Ac, Eb_Fo, Exa, Exa_c, Np_r, Nob, Par_s ; assume Lim_A, Lim_Dit | Aut_n, Aut_d, Don_N, Tb_N, Par_d, Avec_D, Avec_A, Avec_Fo | suspend V, O, Ac_D, les fins dernières, Np | non-H3_F est posée sans route ; ne peut pas dire « tu ne devrais pas » |
| Sceptique | tient Np_r seule | rien | suspend le reste ; position non prise : M7-13 | affirme en examinant et ne peut l'écrire, sous M7-1 (a) ; avec M7-1 (c), tiendrait Exa et Exa_c |
| Moraliste | assume Np (révisée), Exa, Exa_c, Eb_A, Rép ; tient Eb_O, Don_O, Reste_O, Don_A, Reste_A, Np_c, Np_r | Rb_O, Rb_A | écarte le reste avec sa négation | une obligation « sans appui et sans origine connue » |

Quatre faits, sans trancher.

- **Je n'ai trouvé aucun membre qui revendique une route de ce module comme un appui à sa thèse sur `G`.** Le théiste : « Vers `G`, je n'en revendique aucune. » Le naturaliste : « Rien dans M7 n'appuie `¬G`. » Le sceptique suspend `G`. Une prémisse que la thèse d'un membre rend vraie est vraie chez lui par conséquence (Sans_V chez le théiste, il le dit) ; l'employer serait tirer `G` de `G`, ou `¬G` de `¬G`. Eb_O, que le moraliste tient, donne pour lui `G` si l'on ajoute Sans_O, et `¬G` si l'on ajoute Avec_O ; il ne tient ni l'une ni l'autre.
- Le théiste et le nécessitariste tiennent tous deux Eb_D ; le premier la tire de ce qu'un être nécessaire choisit, le second la tient tout en niant qu'un être nécessaire vise. **Eb_D ne les sépare donc pas ; H3_F les sépare.**
- Trois membres assument Eb_A sans appui (théiste, naturaliste, moraliste). Le nécessitariste la tient, et renonce à dire que la nier se contredit. Le sceptique la suspend.
- Np_r est tenue par les cinq, sous sa forme corrigée. **Cela ne l'établit pas** ; elle suit de D15 et de D16 pour « établi », et c'est là son seul appui.

### 5. La question laissée par M5 : Np fait-elle une différence ?

Le [débat de M5](../m5/debat.md) concluait que, par la position, le moraliste « fait presque double emploi en M5 », Np étant la seule thèse qui le sépare du sceptique, et renvoyait à M7. T92 répond : « Np fait ici une différence de thèse : qui tient Np et Exa affirme qu'une chose est tenue ; qui ne tient que Np_r ne l'affirme pas. »

1. **La réponse tient, une fois le pont écrit.** Np, à la lettre, ne donne pas Eb_O : il faut qu'on le lui demande, et que ce dont il est tenu s'écrive (V-1, Mo-1). Avec Np_f et Exa, Eb_O suit ; avec Np révisée, il faut Exa et une demande.
2. **Les positions la confirment.** Le moraliste assume Np et tient Eb_O. Le sceptique ne tient que Np_r et suspend Eb_O. Le moraliste assume aussi Eb_A, que le sceptique suspend.
3. **Hors de l'obligation et d'Eb_A, l'écart est nul**, et le moraliste le dit lui-même. Aucune ligne de sa position ne sert `G` ni `¬G`.
4. **La différence a un prix, qu'il déclare.** Np est sans appui ; Rép, « Une demande n'oblige que celui qui était déjà tenu d'y répondre. », l'est aussi. Il dit qu'il passerait à M7-13 (c) si le sceptique tenait Np pour un devoir, ou s'il la retirait lui-même.

Verdict provisoire : il ne double pas le sceptique *dans ce module*. Ce que cela vaut pour son maintien est M7-13, et n'est pas dit ici.

### 6. Effet sur M0 à M6

- **Aucun statut de M0 à M6 ne change** (vérificateur). Aucune objection retenue ne demande d'en changer un.
- **M4.** La lecture de travail M4-2 (a) porte T86 et T89 pour D (V-10). Chv_r, si elle est inscrite, est une hypothèse de M7 : elle ne modifie ni Lim_C1c ni les énoncés sur le choix.
- **M5.** Fnd, Dép, O_F et O_D disent « l'attitude » ; la phrase de M7 qui les identifie à des formes sans attitude est à corriger en M7, non en M5 (Ne-9). `¬`Ov_e et `¬`Ov_d sont à rapprocher de Dép_F, O_F′, Dép°, IF et ID (Mo-7) : renvois, sans rien rouvrir. Le constat du débat de M5 sur le moraliste et le sceptique peut recevoir un renvoi vers T92.
- **M6.** Sds dépend de la réponse à M7-8. L'écart entre `Affirme` et ce que l'on affirme, que Mo-1 voudrait écrire, y touche aussi.
- **Fiches.** Le moraliste révise Np et retire « pris pour observé » (M7-1) ; le théiste refuse désormais non-H3_F contre T80 (b″) de M6, et Has, Fdep et Préc_f contre les routes de T55 ; le naturaliste signe des lignes de M6 restées en suspens. Ces révisions se déclarent aux fiches, à leur date (D-23).

### 7. Corrections demandées au formalisateur

J'énonce le contenu ; le formalisateur écrit les preuves. **Dépend** : la décision qui conditionne la correction ; « d'aucune » veut dire applicable tout de suite, sous les lectures (a) du brouillon. Les textes entre guillemets sont ceux des membres ou du vérificateur, sauf mention.

- **D-1.** Textes du vérificateur (V-1 à V-14). **Dépend** d'aucune. Appliquer sa table des corrections, ligne par ligne. Trois réserves : V-6 est sans objet si D-21 retire les nombres ; V-13, pour `Examine`, est remplacée par D-3 ; V-1 se lit avec D-14.
- **D-2.** D51 (Na-7, Sc-5, Th-6, Ne-5). **Dépend** d'aucune. Dire : que la fin est celle de qui vise, non de la chose ; que « donner » demande ici de produire, et que c'est une convention ; les trois cas, voulue pour elle-même, voulue pour autre chose, assignée sans produire, le dernier non écrit. Corriger le renvoi à D53, qui n'écrit qu'une sorte de fin sans auteur.
- **D-3.** D52 et `Examine` (Na-9, V-13, Sc-20, Mo-6, Th-12). **Dépend** d'aucune. `Examine(x)` : « `x` examine ». D52 : « Ne couvre pas : se proposer un état de choses ou un acte (« être juste », « examiner »), sauf à prendre l'acte pour une chose (Act, M5) ». Noter que « faire sien » le but reçu s'écrit `Vise(x, y, z)` et `Adopte(y, z)`.
- **D-4.** D53, `Concourt` (Th-4, Na-8, Ne-6, Sc-8, V-10, V-11). **Dépend** d'aucune ; le remède est à choisir après la réplique. Remplacer `Concourt(c, g)` dans 𝔑 par `{g, c, d} / {g}`, `g → c`, `g → d`, `Concourt(c, d)`, partout où il sert ; retirer alors la réserve M7-1 de T86 et T89 pour Fo ; ajouter celle de M4-2 (a) pour D. Écrire que T86 (b) tient à ce que la glose ne soit pas prise au mot. Un seul énoncé pour Cc ou Lim_Fo, avec sa sœur de refus. Ne plus appeler « fonction » ce que `Concourt` écrit, ou dire ce qu'il y manque. `Partie` et `HorsTemps` à la signature.
- **D-5.** D54 et « but bon » (Th-11, Ne-13, Mo-11). **Dépend** d'aucune ; M7-5 peut la compléter. Une fin absente, visée et bonne, n'est pas un but bon au sens écrit : le dire, ou séparer « but bon » de « but atteint : fin qui existe ». « Une chose a un but au sens V » veut dire qu'une chose est bonne ; ce n'est ni « bon pour quelqu'un », ni valoir « ce que cela coûte ».
- **D-6.** D55, les portées (V-8, Sc-1, Th-8). **Dépend** d'aucune. Les implications selon V-8 ; la portée « une chose contingente », qu'emploient des routes ; et la différence entre une négation (« n'a pas de but ») et un manque (il lui en faudrait un), dont le passage est une prémisse.
- **D-7.** D56 (Sc-9, Mo-4, Mo-5, Ne-9, Th-12). **Dépend** d'aucune. `EnVertu(x, y, w)` ; refaire T92 (a), (b), (e) et les hypothèses Ov. Dire que `Doit` n'écrit ni l'interdit ni l'abstention, et que « tout est permis » n'est Sans_O qu'avec un pont. À « Ces quatre formes sont Fnd, O_F, Dép et O_D », remplacer « sont » par « viennent de », et ajouter : « M5 dit « l'attitude de » ; ici, « en vertu de » ne demande aucune attitude. Tenir O_D n'engage pas à Ov_0. »
- **D-8.** D57 et T91 (Th-1, Th-5, Na-3, Sc-7, Ne-7). **Dépend** d'aucune ; la lecture « ordonné à Dieu » attend M7-8. Clause d'arrêt : « autre que lui-même ». Refaire T91 (c), et les refus de D57 et de Fde. Dire ce que veut dire, à la lettre de D31, une fin nécessaire : « en vue de ce qu'un être nécessaire existe », et que l'autre lecture n'est pas écrite, sans dire que personne ne tient la première. Fdt : être visé n'est pas viser ; le dire, sans prêter à l'énoncé un auteur qu'il ne nomme pas.
- **D-9.** D58 et T93 (Th-12, Th-13, Sc-13, Mo-17, V-9). **Dépend** d'aucune. « dit », et non « fait savoir » ni « su ». T93, conséquence : le texte de V-9, qui remplace « qu'avec Bf ». Le point 2 de Th-13 (ce qu'un donneur bon, avec Lim_BM, ne veut pas pour soi) se note à M8.
- **D-10.** « Dieu », trois cas (Ne-1, Ne-2). **Dépend** d'aucune sous M7-12 (a). Définitions, l. 18 ; index, question 2 : `G` et un être nécessaire vise (GP_F) ; `G` et aucun ne vise (GI_F) ; `¬G`. Écrire Sans_LP, Reste_LP, Avec_LP et Don_LP à côté des formes en L, et dire de chaque motif de laquelle il parle.
- **D-11.** T86 et T87, ce que montre un modèle (Sc-4, Ne-4, Sc-20, V-10). **Dépend** d'aucune. Au lieu de « ouvert » et de « possible » : les mots et le socle « n'excluent la présence ni l'absence d'aucune » lecture. Une thèse de plus peut exclure. Acyc dans l'énoncé de T87 (c).
- **D-12.** T88 (Th-2, Na-6, Ne-12, Sc-3). **Dépend** d'aucune. Récrire (b), (c), (d) selon Sc-3 : ce qui ôte le donneur est d'être sans cause, non d'être nécessaire ; ni `G` ni `¬G` ne donne un but, ni n'en exclut un d'une chose causée. Ajouter la route de Th-2 vers Nd et celle de Ne-12, sous deux lettres, en disant pour la seconde que ses prémisses donnent déjà `G`. Mettre T94 (b) à côté de (a).
- **D-13.** T90 et T91 (V-4, V-14, Na-2, Na-10, Ne-3, Sc-15). **Dépend** d'aucune. (a′) et (b′) ne sont pas à la même mesure. T90 (a) et (e) donnent aussi GP_F ; le dire là, et dire que les autres ne le donnent pas. Aut_n : « Toute chose qui a un but donné en a un d'un être nécessaire. », sans le reste. Son motif donne un donneur sans but donné, non un donneur nécessaire (ℭ).
- **D-14.** Np (V-1, Mo-1, Mo-2, Mo-3, Mo-13, Mo-14, Sc-11, Sc-12, Na-13). **Dépend** en partie de M7-7, M7-8 et M7-9.
  - Tout de suite : nommer Np_f ce que l'encodage écrit, « qui affirme est tenu de quelque chose », et n'en tirer que cela, ou écrire le pont de V-1 ; rétablir l'aveu à l'index (deux fois), en T92 et à la question 9 ; « Qui affirme sans preuve n'a rien établi, qu'il l'avoue ou non. » ; borner « tu ne devrais pas » au reproche fait *à ce titre* ; retirer « doit » de la prose là où il ne dit pas une norme inscrite (Sc-11).
  - Np, texte de son auteur (Mo-2) : « Qui affirme un énoncé à quelqu'un est tenu, si celui-ci le lui demande, d'en donner une preuve ou de dire qu'il n'en a pas. Il l'est quel que soit le but qu'il poursuit, et que la règle soit convenue ou non. » La clause de demande passe à Exa, Exa_c et Np_c.
  - Élargir `Tenu`, écrire `Affirme(x, φ)` : seulement si M7-7 et M7-8 le permettent.
- **D-15.** Routes et hypothèses à inscrire (V-5, Th-3, Na-4, Na-5, Sc-14, Mo-7, Mo-8, Ne-2, Ne-8). **Dépend** d'aucune ; les routes attendent leur contrôle (partie 9). R-1 à R-18, chacune avec sa sœur ou la mention qu'elle n'en a pas ; R-1 bis en remarque, sa deuxième prémisse étant plus forte que celle de R-1. Hypothèses nouvelles, chacune avec provenance, refus et coût du refus : Chv_r, Ac_N, le pont de R-9, Lim_A, Lim_Dit, `¬`Ov_e, les « si » de R-1 à R-7 et de R-12 à R-14. Et Rép, que le moraliste pose, avec ses deux routes, l'une vers `¬G`, l'autre vers `G`, inscrites ensemble ou pas du tout.
- **D-16.** Tables A à D (V-2, V-3, V-12, Mo-7, Na-4). **Dépend** d'aucune. Ajouter les lignes ; retirer « aucun énoncé n'y est des deux côtés » ; reprendre la portée de « aucun camp trouvé » dans les mots de V-2 ; régénérer après D-15.
- **D-17.** Coûts et cas ordinaires (Mo-16, Th-7, Na-11, Ne-10, Sc-6, Mo-10, Mo-9). **Dépend** d'aucune. Le critère d'abord : « une existence qu'E1 ne donne pas ». Puis les types d'Aut_n, Ov_e, Ov_F, Par_n, Fdn, Avec_L, Don_L et Tb_N, au même critère, un coût compté une fois. En tête : « Un cas ordinaire (un outil, une promesse, un enfant) dit ce que son refus aurait à expliquer. Sous M7-1, il n'établit rien, d'aucun côté. » ; « suffit » devient « est allégué » ; « si une promesse oblige, c'en est un cas ».
- **D-18.** Table du coût existentiel (Th-8, Na-14, Ne-1, Ne-13, Sc-2, Mo-15). **Dépend** d'aucune. Trois colonnes selon D-10, et une pour qui suspend. Pour chaque ligne, ce qui change si l'énoncé est vrai, ce qui change s'il est faux, sans plus que l'énoncé ; la consolation et l'espérance dans toutes les colonnes ou dans aucune ; « non nécessaire » et non « qui aurait pu ne pas être ». En tête, le rappel de la contrainte 3 : ce coût ne prouve rien, d'aucun côté.
- **D-19.** T94 (Th-3, Th-9, Na-13, Ne-4, Ne-14, Sc-17, Mo-12). **Dépend** d'aucune. (a) avec le modèle complet du théiste ; (a′) : `G`, un être nécessaire qui vise et qui est bon ne donnent pas un but dans `r`. Les cinq lignes récrites d'après la partie 4, dans les mots des membres. Aut_0 : le nécessitariste « la tient par non-H3_F, posée sans route et sans ce motif » ; pas de « raisons opposées ».
- **D-20.** T95 et L20 (V-7, Na-12, Ne-11, Sc-16, Mo-18, Th-13). **Dépend** d'aucune. Statut sans la lecture de travail, ou avec, mais dit ; retirer « dès que deux personnes la reçoivent à l'inverse » ; (b) ne touche pas « insupportable à tous » ; dire qu'il faut un pont, non qu'il n'y en a pas. L20 ne coûte qu'à « qui tirerait `G`, ou `¬G`, des seuls mots de M7, sans autre prémisse ». Les deux ponts du désir : ensemble, en mention ou inscrits, jamais l'un sans l'autre.
- **D-21.** Comptes, paires, résumés (Th-10, Na-1, Sc-10, Sc-18, Mo-6, V-5, V-6). **Dépend** d'aucune. Texte de la partie 2. Index, l. 42, et bilan, l. 86 : T92 (a) résumée *avec* Ov_e, T90 (e) *avec* Aut_n. « les quatre lectures D, A, Fo, V, et l'obligation O, à part ».
- **D-22.** Questions et table des décisions (Sc-1, Sc-19, Sc-20, Th-12, Mo-3, Mo-9, Mo-11, Ne-5). **Dépend** d'aucune. Questions 3 à 6 dans les textes de Sc-19 ; 9 avec l'aveu ; 1 avec Mo-11. Décisions : M7-2 (f), M7-3 (c) ; M7-6 (b), effet complété ; M7-9 (c), « T92 (c), (d) restent » ; M7-11 (b), « et, pour Eb_A, que l'examen compte comme une chose » ; M7-10 (b), sans rien y mettre de dû.
- **D-23.** Fiches et attributions (Mo-12). **Dépend** d'aucune. Positions de la partie 4 et révisions déclarées, datées. « Une seule vient d'un membre, Np ; Np_c et Np_r sont du formalisateur, la seconde d'après le sceptique. » Ligne V du moraliste : écarté, avec sa négation (M5).

| Si l'on retient | Alors corriger |
|---|---|
| M7-1 (b) | T12 (e), L20 ; tout modèle où un être nécessaire porte un mot de M7 |
| M7-1 (c) | T92, Eb_A, Eb_Ac, Exa ; la ligne du sceptique, qui dit qu'il tiendrait alors Exa et Exa_c |
| M7-2 (b) à (f) | T86 à T91, T94, selon la lecture |
| M7-3 (b) | D31, D51, D53, D57 ; T53, T55 ; T87, T88, T90 |
| M7-3 (c) | D53 bis, une lecture de plus en T86 et T89 |
| M7-4 (b) | D52, T86 ; Ac_D et Inc_N |
| M7-5 (b), (c) | D54, Eb_V et ses sœurs |
| M7-7 (b), (c) | D56, T86, T92, T93 (c), (d) |
| M7-8 (b) | D31, D51, D52, D57, Bf, Sds ; D-8 ; pour `Doit`, D-14, dernier point |
| M7-9 (b) ou (c) | T92 (c) ; la fiche du moraliste |
| M7-10 (b) | D58, T93, une section d'hypothèses avec ses sœurs |
| M7-12 (b) | toutes les formes « s'il existe un être nécessaire » |
| M7-13 (c) | `population.md` ; Np reste inscrite, sans tenant |

### 8. Les questions de la réplique

À tous : contestez ici tout verdict qui vous paraît faux, avec sa preuve. Dites si la partie 4 rend votre position dans vos mots. Une position non prise reste une réponse.

**Au théiste**
1. Chv_r fait le travail de votre route vers Eb_D : « dans `r`, ce qu'un être nécessaire choisit, il le vise ». Quel appui, pris hors de sa conclusion ? À défaut, que perdez-vous à la dire seulement assumée ?
2. Sans Chv_r, que tenez-vous de plus que le nécessitariste sur le but ?
3. Tenez-vous Sans_DP, qui parle d'un être qui vise, ou Sans_D, qui parle d'un être nécessaire ? (question du nécessitariste)
4. Tenez-vous Ac_D ? Avez-vous un appui à Aut_n qui ne passe pas par `G` ? (questions du naturaliste)
5. Votre position sur Fo et sur Cc n'est pas prise. Pour D53, préférez-vous toujours exclure la production du sens du mot, plutôt qu'une hypothèse à part ?
6. M7-8 (b) est l'option où vous déclarez le plus gagner. Que devient votre thèse sous (a), avec les seules mentions de D-8 ?

**Au naturaliste**
1. « L'écart n'est pas que d'écriture » : T90 (a), récrite avec « Aut_n si `¬G` », entre dans la classe de vos sept routes. Que reste-t-il de l'écart, sans nombre ?
2. Acceptez-vous « C'est le cas ordinaire » avec la phrase de tête de D-17, ou le retirez-vous ?
3. Vous assumez Eb_A. Les buts que vous gardez sont-ils établis, constatés, ou posés ? (question du sceptique)
4. Tenez-vous la clause (b) dans `r` ? Refusez-vous Lim_F1c ? (questions du théiste)
5. Que change l'absence d'un être nécessaire, que l'absence d'un être nécessaire *qui vise* ne change pas ? (question du nécessitariste)
6. R-9 demande « qui vise une fin la prend pour but ». Le tenez-vous, et qu'en faites-vous de `Vise(g, c, c)` ?

**Au nécessitariste**
1. Quel appui à non-H3_F, que vous posez sans route ? (question du théiste et du sceptique)
2. Votre texte pour Fdt nomme un auteur que l'énoncé ne nomme pas. Une autre forme ?
3. La tendance : `Tend(y, z)` s'ajoute-t-elle à `Concourt`, ou le remplace-t-elle ? Aucune route ne l'emploie : que perd-on à la seulement signaler ?
4. Ce qui serait sa propre fin, avec D57 corrigée : position ?
5. Que coûte un être nécessaire sans dessein, comparé à aucun être nécessaire ? (question du naturaliste)
6. Cc ou Lim_Fo : acceptez-vous un seul énoncé, et lequel ?

**Au sceptique**
1. M7-1 (a) vous arrange, vous le dites. Donnez le meilleur argument contre elle.
2. L'option (f) à M7-2 : est-ce une lecture de « but », ou une thèse sur l'existence prise en entier ? À qui est la charge ?
3. Le retrait des nombres suffit-il, si le point 3 de la partie 2 est dit en phrase ?
4. Chv_r : prix honnête, ou conclusion déguisée ? (question du théiste)
5. T95 écarte-t-elle la détresse comme indice, ou seulement comme preuve ? (question du nécessitariste)
6. M7-13 : position non prise. Le restez-vous, une fois lue la partie 5 ?

**Au moraliste**
1. Ce que doit qui affirme, le doit-il en vertu de quelque chose, ou de rien ? (question du naturaliste et du sceptique) Sous Ov_e, Ov_F, Ov_d et Ov_0, Np n'a pas les mêmes suites.
2. Une obligation en vertu de ce qui n'est personne en est-elle une ? (question du nécessitariste)
3. Np, sous votre texte, attend une demande. Eb_O demande donc que quelqu'un ait demandé. Assumez-vous aussi cela ?
4. Rép est nouvelle et sans appui. La retirez-vous si elle ne sert à aucune route que vous teniez ? D'où sait-on que la demande n'oblige pas d'elle-même ?
5. Le pont de V-1 suffit-il, sans élargir `Tenu` ?
6. Un but donné par ce qui est bon, dont on ignore s'il est bon : donne-t-il une raison de l'examiner ? (question du théiste)

**À tous, sur les points ouverts**
1. D53 : quel remède, et un seul énoncé.
2. Table existentielle : trois colonnes et « pour qui suspend ». Qui s'y oppose ?
3. Ponts du désir : mention ou inscription, à condition que les deux aient le même sort.

### 9. Ce que le vérificateur doit recontrôler

Rien de ce qui suit n'est couvert par un script versé. « Refaite » : par moi, à la main.

- **E-1.** Le modèle `{g, c, d} / {g}`, `g → c`, `g → d`, `Concourt(c, d)`, dans les soixante-quatre cas de T86, et dans T89 pour Fo. Cc, puis Lim_Fo, prises comme axiomes : combien de choix perdent leur modèle (24 sur 32 par camp, dit le premier tour) ; laquelle entraîne l'autre, et avec quoi.
- **E-2.** Les deux ajouts à T88, Th-2 et Ne-12 : validité, prémisses superflues, modèle commun ; que les prémisses de Ne-12 donnent déjà `G`.
- **E-3.** Chv_r, R-10, R-17 ; la clause « contingente » par Lim_C2 et Pn_i ; que Chv_r ne suit ni de H1_F, ni de H3_F.
- **E-4.** R-9, et ce que devient Ac_D aux tables.
- **E-5.** R-1 bis et la sœur de parole de Na-5 contre R-1 et R-2 : laquelle entraîne l'autre.
- **E-6.** R-8 (Ac_N) contre R-6 ; que l'une soit la sœur exacte d'Inc_N.
- **E-7.** R-11 et R-12 ; le lien de `¬`Ov_e avec Dép_F, O_F′, Dép°, IF et ID.
- **E-8.** R-13 et R-14, avec Np_f puis avec la clause de demande.
- **E-9.** Les deux routes de Rép.
- **E-10.** R-15 et R-16 ; GP_F tiré de T90 (a) et (e), et non de (a′), T91 (a), T92 (a), T93 (a).
- **E-11.** R-18 et sa sœur ; que Lim_A et Lim_Dit sont indépendantes du reste.
- **E-12.** D57 corrigée : T91 en entier, les refus, et le modèle de Ne-7.
- **E-13.** `EnVertu` à trois places : T92 (a), (b), (e) ; le pont vers « interdit », et Sans_O.
- **E-14.** Np, Np_f, le pont de V-1 et, si M7-7 et M7-8 le permettent, `Tenu` élargi : T92 (c), (d), (f).
- **E-15.** T94 (a) avec le modèle complet du théiste, et (a′), avec Lim_F1c.
- **E-16.** T95 (a) sans L20, et (b) récrite.
- **E-17.** Un modèle de cohérence pour chacune des cinq positions de la partie 4. Le théiste et le nécessitariste en donnent un ; je n'en ai pas trouvé chez les trois autres, et il est à construire. Puis : quelles routes ont toutes leurs prémisses dans une position, et si c'est toujours parce que la thèse de ce membre sur `G` les rend vraies.
- **E-18.** Aut_n simplifiée (Na-10) et le contre-modèle de Sc-15 ; le point 2 de Th-13.
- **E-19.** Tables A, B et C régénérées au commit 4d956b5, après ajouts ; le compte de Na-1, et sa récriture sur chacune des sept routes vers `G` ; le point 4 de la partie 2.
- **E-20.** Les contrôles faits par des scripts non versés : ceux du formalisateur (457 contrôles, d'après son texte) et ceux que des membres citent. À refaire dans un script versé, ou à ne pas invoquer.

### 10. Constats du tour, contrôle de symétrie, et ce qui reste non contrôlé

**Constats, à la même mesure.**

1. Aucune route de M7 ne donne `G` ni `¬G` sans une prémisse que rien n'appuie. Vrai des dix-sept, des dix-huit, et des ajouts.
2. `G` seule ne donne aucun but, dans aucune des lectures ; `¬G` n'en exclut aucun et n'en donne aucun. Dire que sans Dieu rien n'a de but, ou qu'avec lui tout en a un, demande chaque fois une prémisse de plus, et c'est elle qui est en débat.
3. Ce que l'on ajoute souvent à `G` sans le dire est un être nécessaire *qui vise*, et *dans `r`*. Ce que l'on ajoute souvent à `¬G` sans le dire est qu'un but devrait venir d'un être nécessaire.
4. Ni la détresse ni la consolation n'est à elle seule une preuve, d'aucun côté.
5. Le coût existentiel est réel et ne prouve rien (contrainte 3). La table qui l'écrivait consolait un camp et non l'autre, et prêtait aux deux des mots que l'énoncé n'a pas.

**Contrôle de symétrie de ce travail.**

| Effet de la correction | Nombre | Dont dites contre leur auteur |
|---|---|---|
| sert `G` | 14 | 7 |
| sert `¬G` | 9 | 1 |
| les deux | 18 | 2 |
| neutre | 52 | 2 |
| **ensemble** | **93** | **12** |

- **Même mesure.** Une route ajoutée est « à contrôler » quand l'objection ne tient qu'à elle, quel que soit le camp : R-8 vers `G`, R-9 et R-10 vers `¬G`, R-11 à R-14 des deux côtés. Le même défaut signalé par deux camps reçoit le même verdict : Th-5 et Na-3, V-4 et Na-2, Th-7 et Ne-10. Là où deux membres se disputent un profit (D57), les deux prétentions sont écartées.
- **Où elle a pu manquer.** Quatorze corrections servent `G` seule, neuf `¬G` seule. L'effet est ma lecture ; je ne peux pas exclure qu'il dise aussi une pente du brouillon, ou la mienne. Sept des quatorze sont dites contre leur auteur, naturaliste (quatre) ou nécessitariste (trois) ; une seule des neuf l'est. Le remède de Na-1 est écarté et son fait gardé ; j'ai pu être plus exigeant pour lui que pour Th-10, qui demandait un retrait ; à contester.
- **Mes apports.** Le constat que deux routes sont la « sœur » d'une même route sans se contredire (R-6, R-8) ; le compte juste de D57 est au sceptique, non à moi ; la remarque sur Fdt (Ne-7) ; la table R-n est une mise en ordre. Aucune hypothèse n'est de moi.

**Ce que je n'ai pas fait.** Exécuter un script de preuve. Contrôler les citations hors du dépôt. Chercher ce que sert M7-2 (f). Construire un modèle de cohérence pour le naturaliste, le sceptique et le moraliste.

**Ce qui reste non contrôlé**, dans les mots de l'annexe : « L20, T95 (a) dans sa généralité, D55, Np_r, les chaînes infinies, la table des positions de T94, les provenances et les coûts ; les camps à quatre unités ou plus. » S'y ajoutent la colonne « ce que l'option sert » du bilan, et E-1 à E-20.
