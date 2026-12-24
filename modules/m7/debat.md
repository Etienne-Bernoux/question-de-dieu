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

## Verdicts définitifs (2026-12-24)

Après les répliques du [théiste](tour2/theiste.md), du [naturaliste](tour2/naturaliste.md), du [nécessitariste](tour2/necessitariste.md), du [sceptique](tour2/sceptique.md) et du [moraliste](tour2/moraliste.md), et le second contrôle du [vérificateur](tour2/verificateur-controles.md). Cette section remplace les parties 1 à 10 des verdicts provisoires là où elle dit autre chose ; le reste tient. « Provisoire, partie n » renvoie à ces verdicts.

- **Numérotation.** D-1 à D-30, avec un trait, sont des corrections demandées : D-1 à D-23 gardent leur numéro, D-24 à D-30 s'ajoutent. D51 à D58, sans trait, restent les définitions. K1 à K23 sont les points contestés, dans ce module seulement. E-1 à E-20 sont les énoncés que le vérificateur a repris. « Position n » d'un membre : la partie de sa réplique.
- **Portée de mes contrôles.** « Vérificateur » : contrôlé par lui au tour 2 ; son script annonce 2674 contrôles, 0 échec, 42 mutants tués, chiffres que je rapporte. « À la main » : refait par moi sans script, ou écrit par un membre et non contrôlé. **Je n'ai exécuté aucun script de preuve.** Un script de comptage a servi au décompte ci-dessous, et à rien d'autre.
- **Le vérificateur n'a pas lu les répliques.** Il l'écrit : « Les répliques de ce tour n'ont pas été lues. » Ses modèles de cohérence partent de la partie 4 provisoire. Ce que les répliques ajoutent est donc non contrôlé ([partie 9](#9-ce-qui-nest-pas-contrôlé-et-ce-quil-faut-recontrôler)).
- **Quarante-deux attentes changées d'après le résultat.** L'[annexe](../../annexes/verifications.md) le dit : « Trente-trois d'entre elles, fausses au premier lancement, et neuf, fausses au deuxième, ont été changées d'après le résultat ». Sur ces quarante-deux points, « 0 échec » ne dit donc pas qu'une prédiction faite d'avance a tenu : il dit que le script et son texte final s'accordent. Ce qui porte est la recherche, exhaustive dans sa borne (trois choses nommables au plus, une hors domaine, trois situations au plus), et les contre-modèles écrits, que chacun peut relire. Parmi les attentes changées : R-8 donne aussi GP_F ; la conclusion d'Ne-12 ; Fdm dans ℭ ; neuf mesures de sœurs. Ce sont celles à relire d'abord. Ces 42 attentes n'ont rien à voir avec les 42 mutants.
- **Accord.** L'accord des membres est rapporté ; il n'est employé nulle part comme motif.
- **Aucune décision n'est tranchée.** M7-1 à M7-12 reviennent à l'[arbitrage provisoire](../../methode/decisions-provisoires.md) de l'orchestrateur, en attendant l'utilisateur ; M7-13 revient à l'utilisateur.
- **Décompte définitif.** 93 lignes : **80 FONDÉES, 13 FONDÉES EN PARTIE, 0 à contrôler, 0 renvoyée à une décision, 0 non fondée.**

| Membre | Lignes | Fondées | En partie |
|---|---|---|---|
| Vérificateur | 14 | 14 | 0 |
| Théiste | 13 | 10 | 3 |
| Naturaliste | 14 | 11 | 3 |
| Nécessitariste | 14 | 12 | 2 |
| Sceptique | 20 | 18 | 2 |
| Moraliste | 18 | 15 | 3 |
| **ensemble** | **93** | **80** | **13** |

« Fondée » porte sur le défaut signalé. Pour une route, elle dit : la route est valide et manquait. Elle ne dit pas que ses prémisses sont vraies. **Rien n'est admis par ces verdicts.**

### 1. Verdicts contestés

#### 1.1. Un par un

| N° | Auteur | Ce qui est contesté | Verdict | Raison | Contrôle |
|---|---|---|---|---|---|
| K1 | Sceptique, contre la partie 2, point 5 | T90 (b′) : « C'est la seule marque qui distingue une route, et elle est contre elle. » | **RENVERSÉ** : phrase retirée. V-4 et Na-2 restent fondées | Deux faits, qui ne se contredisent pas. *Des textes tels qu'écrits*, (a′) et (b′) ne sont pas à la même mesure : `¬G` rend vraies les deux prémisses de (b′), `G` ne rend pas vraie Aut_n. *Une fois Aut_n bornée à `¬G`*, elle devient Sans_D, et Reste_D avec Sans_D équivaut à `G`. La marque est donc d'écriture. Détail en partie 2 | premier fait : vérificateur, E-19. Sept routes récrites, dont (a′), valides et dans la même classe : vérificateur, E-19. « Équivaut à `G` » : à la main, non nommé par lui |
| K2 | Naturaliste, sceptique | Partie 2, point 3 : la liste « Aut_n, Ov_e, Ov_F et Par_n » est trop courte | **ACCEPTÉ** : Ac_D, Prov et Fdn s'y ajoutent ; et, de l'autre côté, Ch_D et Lim_F1c, prémisses de T90 (d) | Témoins où `G` est vraie et la prémisse fausse : Fdn, `{g, b, c} / {g}`, `b → c`, `Vise(b, c, b)` ; Ac_D, 𝔑, `Adopte(c, c)`, `Vise` vide ; Prov, 𝔑, `Vise` vide. Pour T90 (d), `¬G` vraie : Ch_D est fausse dans le modèle 2 ; Lim_F1c l'est avec `Vise(a, u, u)`. Sans la seconde moitié, la liste chargerait un seul camp | relus à la main ; à encoder |
| K3 | Les cinq, chacun sur des marques différentes | La colonne « Effet » et ses totaux, « 14 » et « 9 » | **ACCEPTÉ** : aucun compte unique n'est défendable, les totaux sont retirés | Partie 3 | pièces ; à la main |
| K4 | Naturaliste | M7-1 : « seul le naturaliste la dit coûteuse pour lui » | **COMPLÉTÉ** | Son texte : « le naturaliste la dit coûteuse pour Eb_A, et protectrice pour ce qu'il suspend ». Il ajoute que (b) le servirait | lecture |
| K5 | Sceptique | Na-13, fondée ; troisième point | **RENVERSÉ : EN PARTIE** | La légende de T94 définit le mot : « « Ouvert » : ni donné, ni exclu par ses thèses. » Qui suspend un énoncé le laisse ouvert en ce sens. Imprécis, non faux. Les deux premiers points tiennent : la charge du « tu ne devrais pas » vaut pour quiconque | lecture, résultats, T94 |
| K6 | Sceptique | Ne-14, fondée ; première moitié | **RENVERSÉ : EN PARTIE** | Les hypothèses disent qu'un motif allégué est « un argument courant, écrit par le formalisateur, sans attribution à un auteur » : rien n'était prêté au nécessitariste. « pour deux raisons opposées », dans T94, reste à retirer : l'un tient Aut_0 par non-H3_F, l'autre à vide, par `¬G` | lecture |
| K7 | Sceptique | Th-12, fondée ; « faire sien » | **RENVERSÉ : EN PARTIE** | `Vise(x, y, z)` et `Adopte(y, z)` disent que le but pris est le but donné, non qu'il est pris *parce qu'*il l'est. ℭ, `Vise(a, c, c)`, `Adopte(c, c)`, `Dit` vide. Le théiste l'avait écrit (« Cela ne dit pas qu'on le prenne *parce qu'*il est donné ») ; l'énoncé garde pourtant le mot qui le dit. Écrire « coïncide avec ». Les deux autres points tiennent | modèle relu à la main |
| K8 | Sceptique | Ne-4, fondée ; « cinq énoncés » | **MAINTENUE FONDÉE, COMPTE CORRIGÉ** | « tout le reste leur demeure ouvert » est faux dans les deux cas. Sans Eb_D, que la fiche ne porte pas (vérifié : le mot n'y figure pas), Don_N tombe déjà, par `G` et non-H3_F. Avec Eb_D, posée à ce tour, tombent aussi Aut_n, Aut_d et Avec_D : quatre énoncés nommés, non cinq | à la main ; à encoder |
| K9 | Sceptique | Th-11, fondée ; le remède « but atteint : fin qui existe » | **MAINTENUE FONDÉE, REMÈDE CHANGÉ** | Une fin peut exister avant d'être visée, ou par un autre chemin. Écrire « fin présente » (D-5) | lecture |
| K10 | Sceptique, sur lui-même | Sc-17, fondée | **RENVERSÉ : EN PARTIE** | Que T94 (a′) manque est établi, et (a′) est valide. Mais « C'est le résultat que la question demande » est de trop, chez lui et chez moi : la question porte aussi sur `¬G`, dont (a′) ne dit rien. Texte : « C'est un des résultats que la question demande, et il manque. » | (a′) : vérificateur, E-15 ; le reste, lecture |
| K11 | Sceptique | Sc-3, le motif | **FONDÉE, MOTIF CHANGÉ** | Son reproche est que T88 « compte les pertes à deux mesures » : (a) est vraie par les mots, (b) n'est pas propre à `G`, et deux cases manquent. Je lui prêtais une remarque sur la portée de « une chose » et de « rien » | lecture du tour 1 |
| K12 | Sceptique | Sc-5, le motif et l'effet | **FONDÉE, MOTIF CHANGÉ** | Son point est que D51 appelle but *de `y`* la visée *de `x`*. « Donner demande de produire » est le point de Th-6. Sc-5 et Na-7 signalent donc le même défaut, et recevaient deux effets : c'est une des raisons de K3 | lecture du tour 1 |
| K13 | Moraliste | Mo-2, « relève de M7-9 » | **ACCEPTÉ EN PARTIE** : FONDÉE EN PARTIE | Deux choses étaient mêlées. Le texte signé et son attribution ne dépendent d'aucune option : une hypothèse dite « du moraliste » se cite dans ses mots. La forme que l'examen retient, Np, Np_c ou Np_r, reste à M7-9 | lecture |
| K14 | Vérificateur | Th-3, à contrôler | **LEVÉ : FONDÉE** | R-10 et R-17 valides, sans prémisse superflue. À dire : la première prémisse de R-17 contient déjà `G` ; et Chv_r ne suit ni de `G`, ni de H1_F, ni de H3_F. Le théiste : « Aucun appui hors de sa conclusion. » | vérificateur, E-3 |
| K15 | Vérificateur | Na-4, à contrôler | **LEVÉ : FONDÉE, PORTÉE PRÉCISÉE** | R-9 valide. La mention « Camp : les deux, à part » vaut à la ligne d'Ac_D et aux tables qui croisent les hypothèses de M7 (table B, V-12). **Pas en table A**, au sens (r) : le pont de R-9 est une hypothèse nouvelle. Naturaliste compris, personne n'y revendique une route | vérificateur, E-4 |
| K16 | Vérificateur | Sc-14, à contrôler | **LEVÉ : FONDÉE** | R-8 valide. Elle conclut plus que `G` : GP_F, un être nécessaire vise | vérificateur, E-6 |
| K17 | Vérificateur | Mo-7 et Mo-8, à contrôler | **LEVÉS : FONDÉES** | R-11 à R-14 valides, à la même mesure deux à deux ; R-13 et R-14 le sont avec Np_f, avec la demande, et avec le texte de Np et `Tenu` élargi | vérificateur, E-7, E-8 |
| K18 | Moraliste | D-15 : Rép et ses deux routes, « inscrites ensemble ou pas du tout » | **PAS DU TOUT** | Il retire Rép, et nul autre ne la tient. Les deux routes sont valides (E-9) ; une hypothèse sans tenant et sans autre emploi n'a pas à entrer | validité : vérificateur, E-9 |
| K19 | Vérificateur | (i) : « 24 choix sur 32 » perdus | **RENVERSÉ** : 24 restent, **8 tombent**, par camp | Ce sont les huit choix où D est présente et Fo absente. Seize tombent si l'on ajoute une chose causée dans `r`, avec Pc | vérificateur, E-1 |
| K20 | Sceptique | Partie 2, point 1 | **COMPLÉTÉ** | Qu'une route ait une prémisse fausse là où sa conclusion l'est est vrai de *toute* route valide. « La phrase est juste ; elle n'apprend rien des routes de M7. » À dire à côté | à la main |
| K21 | Théiste, nécessitariste, sceptique, moraliste | Leur ligne de la partie 4 ; « écarte le reste avec sa négation » | **ACCEPTÉ** : la partie 6 remplace la partie 4 | Écarter sans nier et écarter avec sa négation sont deux positions ; nier Avec_L, par exemple, affirmerait `G` | lecture |
| K22 | Moraliste | Partie 5, points 2 à 4 | **ACCEPTÉ** | Partie 7 | lecture |
| K23 | Nécessitariste, sur lui-même | Son texte pour Fdt ; Lim_Fo ; D53 bis | **RETIRÉS PAR LEUR AUTEUR** | Fdt : texte nouveau en D-8. Lim_Fo : Cc suffit. `Tend` : une mention, aucune route ne l'emploie | Lim_Fo entraîne Cc, non l'inverse : vérificateur, E-1 |

**Les quatre extensions NON VALIDES, à n'écrire nulle part.** Le débat ne les contient pas ; une correction hâtive les produirait.

| Extension | Pourquoi elle échoue (vérificateur) | Où le risque existe |
|---|---|---|
| Ne-12 avec « contingente » pour « causée » | `{a, b, c} / {b, c}`, partout `b → c`, `c → a`, `Vise(c, a, a)` : la seule chose contingente a un but donné | D-12 |
| R-9 avec H3_F simple | `{g} / {g}`, dans `s2` seulement `Vise(g, g, g)` : il faut que l'être nécessaire vise *dans `r`* | D-15 |
| Sous D57 corrigée, Fdm fausse aussi dans ℭ | avec `Vise(a, c, c)`, Fdm y reste vraie, `a` n'ayant pas de fin. Elle devient fausse dans 𝔑, avec `Vise(g, c, c)` | D-8 |
| « rien n'est dû, donc rien n'est interdit », avec un pont en « si » seul | `{a} / ∅`, `Interdit(a, a)`. Il faut « si et seulement si », et que tout état ait un contraire | D-7 |

#### 1.2. Table des verdicts qui changent

| N° | Provisoire | Définitif | Ce qui change |
|---|---|---|---|
| Th-3 | À CONTRÔLER | **FONDÉE** | R-10, R-17 (D-15) |
| Na-4 | À CONTRÔLER | **FONDÉE** | R-9 ; Ac_D des deux côtés, hors table A (D-15, D-16) |
| Sc-14 | À CONTRÔLER | **FONDÉE** | R-8, qui donne GP_F (D-13, D-15) |
| Mo-7 | À CONTRÔLER | **FONDÉE** | R-11, R-12 (D-15) |
| Mo-8 | À CONTRÔLER | **FONDÉE** | R-13, R-14 (D-15) |
| Mo-2 | RELÈVE DE M7-9 | **EN PARTIE** | texte et attribution tout de suite ; forme retenue à M7-9 (D-14) |
| Th-12 | FONDÉE | **EN PARTIE** | « faire sien » devient « coïncide avec » (D-3) |
| Na-13 | FONDÉE | **EN PARTIE** | troisième point écarté |
| Ne-14 | FONDÉE | **EN PARTIE** | première moitié écartée (D-19) |
| Sc-17 | FONDÉE | **EN PARTIE** | « un des résultats » (D-19) |
| Ne-4 | FONDÉE | FONDÉE, compte corrigé | un énoncé sans Eb_D, quatre nommés avec (D-19) |
| Th-11 | FONDÉE | FONDÉE, remède changé | « fin présente » (D-5) |
| Sc-3, Sc-5 | FONDÉE | FONDÉE, motif changé | D-12 ; D-2 |

**Maintenus, sans changement de classe**, une ligne par auteur :

- Vérificateur, V-1 à V-14 : maintenus, FONDÉES. V-6 est sans objet, les nombres étant retirés.
- Théiste, Th-1 et Th-13 : maintenus EN PARTIE ; Th-2, Th-4 à Th-10 : maintenus, FONDÉES. Il retire « Que personne ne tient » et « y suffiraient ».
- Naturaliste, Na-1 et Na-11 : maintenus EN PARTIE ; Na-2, Na-3, Na-5 à Na-10, Na-12, Na-14 : maintenus, FONDÉES. Il retire « l'écart n'est pas que d'écriture », sa quatrième colonne et « C'est le cas ordinaire ».
- Nécessitariste, Ne-5 : maintenu EN PARTIE ; Ne-1 à Ne-3, Ne-6 à Ne-13 : maintenus, FONDÉES.
- Sceptique, Sc-18 : maintenu EN PARTIE ; Sc-1, Sc-2, Sc-4, Sc-6 à Sc-13, Sc-15, Sc-16, Sc-19, Sc-20 : maintenus, FONDÉES.
- Moraliste, Mo-1 et Mo-9 : maintenus EN PARTIE ; Mo-3 à Mo-6, Mo-10 à Mo-18 : maintenus, FONDÉES.

#### 1.3. Mes verdicts étaient-ils trop généreux ?

**Oui, quatre fois** : Th-12, Na-13, Ne-14, Sc-17. Le défaut est celui que M6 avait déjà nommé (K20 de M6) : je jugeais la correction demandée, non les phrases de l'objection. Une objection qui affirme quelque chose de faux est fondée en partie, même quand ses corrections tiennent.

**Trop sévère une fois**, hors des verdicts : la phrase sur T90 (b′), qui chargeait `¬G` d'une marque que l'écriture met ou ôte (K1).

**D'où vient le contrôle.** Les six reproches de trop de générosité viennent d'un seul membre, le sceptique, et je les retiens tous les six, chacun sur la pièce citée. Un des six vise sa propre objection, un le théiste sur son texte, deux le nécessitariste, un le naturaliste, un le théiste sur un remède. Aucune objection n'est rejetée en entier, pour le troisième module de suite. Seul un lecteur extérieur peut dire si c'est ma lecture.

### 2. L'asymétrie, état définitif

**T90 (a′) et (b′) : ce qui est contrôlé, et ce qui reste ouvert.**

| Énoncé | État |
|---|---|
| Don_N et Aut_0, ensemble, équivalent à `¬G` | vérificateur |
| `G` rend vraie Reste_D, non Aut_n | vérificateur |
| Donc, *tels qu'écrits*, (a′) et (b′) ne sont pas à la même mesure | suit des deux lignes précédentes |
| Chacune des sept routes vers `G` hors T89, (a′) comprise, reste valide et minimale une fois ses autres prémisses écrites sous « si `¬G` », et entre dans la même classe que les routes vers `¬G` | vérificateur |
| « Aut_n si `¬G` » équivaut à Sans_D ; Reste_D et Sans_D équivalent ensemble à `G` | la première moitié : vérificateur ; la seconde : à la main, par le sceptique puis par moi. Sous `¬G`, l'une donne un but et l'autre l'exclut ; sous `G`, les deux sont vraies |
| Laquelle des deux écritures d'Aut_n est la bonne à comparer | **ouvert**. C'est un choix de texte, non un fait. Aucune pièce ne le tranche |

Il n'y a donc pas de contradiction entre le vérificateur et le sceptique : l'un mesure les textes écrits, l'autre montre que la mesure change avec le texte. Texte retenu, du sceptique : « Telle qu'écrite, T90 (b′) a des prémisses équivalentes à sa conclusion ; (a′) le devient dès qu'on y borne Aut_n à `¬G`. »

**L'excès et le cercle.** Texte demandé à la place du point 3 et du point 5, d'après le naturaliste et le sceptique :

> Aut_n, Ac_D, Prov, Fdn, Ov_e, Ov_F et Par_n, vers `G`, et Ch_D et Lim_F1c, vers `¬G`, *telles qu'écrites*, disent plus que leur conclusion n'en demande. Toute route se récrit sans cet excès ; il est à la charge de qui garde la forme forte. D'autres prémisses, à l'inverse, sont rendues vraies par la conclusion même : qui les emploie leur doit un appui pris hors d'elle. L'excès charge un côté, le cercle charge l'autre ; l'écriture fait passer de l'un à l'autre, et ni l'un ni l'autre ne mesure une force.

Les deux premières phrases sont du naturaliste, avec l'ajout du sceptique ; « L'excès charge un côté, le cercle charge l'autre » est du sceptique ; le reste est de moi. La liste peut être incomplète. Le naturaliste dit préférer un texte sans liste : il se contenterait des deux dernières phrases.

**Les autres points.**

- **Point 1** : garder, avec « comme de toute route valide » (K20).
- **Point 2** : inchangé.
- **Point 4** : confirmé, à préciser. Aut_d et Aut_0 *équivalent* ensemble à Avec_D, Ov_d et Ov_0 à Avec_O. Aut_n est *strictement plus forte* que Sans_D, et Ov_e avec Ov_F que Sans_O (vérificateur). T90 (b) et T92 (b) sont donc T89 (b) à la lettre ; T90 (a) et T92 (a) demandent plus que T89 (a).
- **Le compte de Na-1**, zéro sur sept et sept sur huit, est exact et confirmé par script, avec cette réserve du vérificateur : « La liste des constats est de moi ». Il ne s'inscrit pas : il mesure l'écriture.
- **Table A et énoncés nouveaux.** Trente-quatre et trente-sept lignes ; puis vingt et une et quatorze pour les énoncés nouveaux, dont vingt-deux refus. Le vérificateur : « ne mesure rien ». Aucun de ces nombres ne va au bilan.

**Établi** : l'écart entre les deux listes de routes est d'écriture. **Non établi** : que les charges soient égales, ou inégales ; que la liste des routes soit complète.

### 3. L'effet des corrections : le compte est retiré

**« Quatorze » et « neuf » ne sont plus une mesure.** Cinq raisons, sur pièces.

1. **La même correction recevait des effets différents selon le numéro qui la portait.** D-4 : `G` par Th-4, neutre par Na-8, Ne-6 et Sc-8. D-17 : `G` par Mo-10, les deux par Sc-6. D-2 : `¬G` par Na-7, neutre par Sc-5, qui signale le même défaut. J'avais marqué l'objection d'après ce que son auteur en attendait, non d'après ce que la correction change.
2. **Au même critère, six lecteurs donnent six comptes.**

| Lecteur | `G` | `¬G` | les deux | neutre | ensemble |
|---|---|---|---|---|---|
| Synthétiseur, provisoire | 14 | 9 | 18 | 52 | 93 |
| Théiste | 12 | 9 | 18 | 54 | 93 |
| Naturaliste | 12 | 8 | 19 | 54 | 93 |
| Nécessitariste | 11 | 9 | 18 | 55 | 93 |
| Sceptique | 9 | 8 | 19 | 57 | 93 |
| Moraliste | 13 | 10 | 23 | 47 | 93 |

3. **La colonne ignore le troisième cas**, que (xi) établit. Une correction peut servir « un être nécessaire vise » contre « il en existe, et aucun ne vise », sans rien faire à `G`.
4. **Le nombre suit le découpage des objections.** La clause d'arrêt de D57 y compte trois fois, T95 cinq.
5. **Les marques non contestées n'ont pas été refaites.** Le théiste, le nécessitariste et le moraliste ne se prononcent que sur quelques-unes.

Je n'en choisis donc aucun, le mien pas plus qu'un autre, et je n'en fais pas la moyenne. Les cinq recomptes baissent « `G` » : je le rapporte, je n'en tire rien. Le tableau « Contrôle de symétrie » de la partie 10 provisoire reste comme trace ; il n'est pas à citer.

**Ce qui reste, par correction.** « Établi » : un fait sur le texte, une route ajoutée ou une charge déplacée, que nul ne conteste. « Contesté » : la marque provisoire, et qui la refuse. Les corrections absentes de la table n'ont pas d'effet relevé sur un camp.

| Correction | Effet établi | Effet contesté, et par qui |
|---|---|---|
| D-2 | aucun | Na-7, `¬G` : neutre selon le naturaliste, qui révise contre lui, et le sceptique |
| D-3, D-9 | Bf n'est plus dite nécessaire (Th-13) : une charge de moins à qui refuse Bf, contre l'auteur | « dit » pour « fait savoir » : neutre, ou les deux selon le moraliste (Mo-17, Sc-13, Th-12), Par_e et Par_d devenant plus faciles, Par_n et Par_s plus difficiles |
| D-4 | aucun camp par Cc ni Lim_Fo, même avec Eb_Fo (vérificateur) | Th-4, `G` : neutre selon le naturaliste, le sceptique et le moraliste |
| D-7 | aucun | Mo-5, les deux : `¬G` selon le moraliste, **contre ce qu'il avait écrit** (seul le motif de Sans_O a besoin du pont). Mo-4, Sc-9, neutre : les deux, selon lui |
| D-8 | les deux : Fde et Fdt plus faibles, Fdn et Fdm plus fortes (vérificateur) | aucun ; Th-1 reste marquée `G`, non refaite par les autres |
| D-10 | sépare GP_F de `G` ; aucun camp | aucun |
| D-12 | la perte du donneur n'est plus mise au compte de `¬G` seule (Na-6), ni celle de Nd au compte de `G` seule (Th-2) | Ne-12, `G` : neutre selon le nécessitariste et le sceptique ; le théiste s'abstient |
| D-13 | le motif d'Aut_n est affaibli (Sc-15), contre `G` ; la phrase d'égalité entre (a′) et (b′) tombe | V-4, Na-2, `G` : le sceptique leur oppose la récriture (K1). Ne-3, `G` : neutre pour `G`, et servant GP_F, selon le théiste, le nécessitariste et le sceptique |
| D-14 | la charge du « tu ne devrais pas » vaut pour quiconque (Na-13) | aucun |
| D-15 | routes ajoutées vers chaque camp ([4.2](#42-routes-à-inscrire)) | Ne-8, `G` : neutre selon le théiste, le nécessitariste et le sceptique |
| D-16 | cinq énoncés passent des deux côtés en table A ; Ac_D aussi, hors table A | aucun |
| D-17 | un même critère pour Fdn, Aut_n, Avec_L et Don_L | Mo-10, `G` : les deux selon le naturaliste, le sceptique et le moraliste. Mo-16, neutre : `G` selon le moraliste |
| D-18 | consolation et espérance dans toutes les colonnes (Na-14, Mo-15) | aucun |
| D-20, D-21 | aucune route touchée ; les nombres partent des deux côtés | aucun |

**Intérêts déclarés.** Le théiste : « Le compte de mon camp baisse. Mais la distinction me sert ». Le nécessitariste : « À moi, un peu », et au naturaliste, « trois gains de moins au compte de `G` ». Le naturaliste : « aucun camp ; les nombres perdent leur poids des deux côtés ». Le sceptique : « Je n'en tire rien sur la pente du brouillon ». Le moraliste n'en déclare pas. Que trois membres contestent la même marque ne la rend pas fausse ; pour Ne-3 et Ne-8, ce qui convainc est que les prémisses donnaient déjà `G`.

### 4. Corrections demandées au formalisateur

J'énonce le contenu ; le formalisateur écrit les preuves. D-1 à D-23 gardent le texte de la partie 7 provisoire, sauf ce qui suit. **Dépend** : la correction, ou la part nommée, attend l'arbitrage de la décision citée.

#### 4.1. Liste définitive

**Applicables sans attendre.**

- **D-1. Textes du vérificateur.** `definitions.md`, `hypotheses.md`, `resultats.md`, `bilan.md`. V-1 à V-14. *Retouchée* : V-6 est sans objet, D-21 retirant les nombres ; V-4 se fait avec le texte de D-13 ; V-1 avec D-14 ; V-13, pour `Examine`, avec D-3.
- **D-2. D51.** `definitions.md`. Na-7, Sc-5, Th-6, Ne-5. *Motif de Sc-5 récrit* (K12). Texte de Sc-5 à employer : « Convention : ce que `x` vise en produisant `y` est appelé ici but de `y`. Que ce soit le but de `y` en un sens de plus (le sien, celui qu'il devrait suivre) n'est pas dit ; voir T93. Quand la fin est `y` lui-même, l'énoncé dit seulement que `y` a été voulu. »
- **D-3. D52, `Examine`.** `definitions.md`. Na-9, V-13, Sc-20, Mo-6, Th-12. *Retouchée* : `Vise(x, y, z)` et `Adopte(y, z)` se lit « le but que `y` se propose coïncide avec celui qu'il a reçu », non « `y` le fait sien ». Ajouter : « Coïncider n'est pas adhérer. », avec ℭ, `Vise(a, c, c)`, `Adopte(c, c)`, `Dit` vide.
- **D-4. D53, `Concourt`.** `definitions.md`, `hypotheses.md`, `resultats.md`. Th-4, Na-8, Ne-6, Sc-8, V-10, V-11. *Retouchée* : un seul énoncé, **Cc**, Lim_Fo disparaît ; dire que Lim_Fo entraînait Cc et non l'inverse. Textes : « `Concourt(y, w)` : ce que fait `y` contribue à ce que `w`, qui existe, dure ou agisse. Que causer l'existence de `w` soit déjà y concourir n'est pas dit ici : c'est Cc. » ; « Dans `r`, ce qui est cause directe de l'existence d'une autre chose y concourt. » Refus : « 𝔑, `Concourt` vide. Coût épistémique : dire ce que « contribuer » veut alors dire. » Écrire « 24 choix restent, 8 tombent » par camp (K19). Modèles de remplacement du vérificateur, `{g, c, d} / {g}` et `{a, c, d} / ∅`, dans T86, T89 et T94 (f).
- **D-5. D54.** `definitions.md`. Th-11, Ne-13, Mo-11. *Retouchée* : « **But bon** : fin, donnée ou prise, qui est bonne. **Fin présente** : fin qui existe. » « But atteint » n'est pas écrit.
- **D-6. D55, le tout.** V-8, Sc-1, Th-8. Inchangée. **Dépend** de M7-6 pour l'option (d) (D-28).
- **D-7. D56.** `definitions.md`, `resultats.md` (T92), `hypotheses.md`. Sc-9, Mo-4, Mo-5, Ne-9, Th-12. *Retouchée* : `EnVertu(x, y, w)` à trois places, T92 (a) et (b) restent valides (vérificateur, E-13). Le pont entre dû et interdit s'écrit « **si et seulement si** » et suppose que tout état ait un contraire ; c'est une **hypothèse** à part, jamais une définition. Avec « si » seul, « rien n'est dû, donc rien n'est interdit » est faux.
- **D-8. D57, T91.** `definitions.md`, `resultats.md`. Th-1, Th-5, Na-3, Sc-7, Ne-7. *Retouchée* : « autre que lui-même » maintenu ; Fde et Fdt en deviennent plus faibles, Fdn et Fdm plus fortes, à dire. **Ne pas écrire** que Fdm devient fausse dans ℭ ; elle l'est dans 𝔑, avec `Vise(g, c, c)`. T91 (c) : modèle `{g, c, d} / {g}`, `Vise(g, c, d)`, `Vise(g, d, c)`, et son pareil sans être nécessaire. Fdt : « toute chose contingente a une fin dernière, quels qu'en soient le donneur et le terme » ; ne plus dire qu'elle affirme que tout est ordonné à Dieu.
- **D-9. D58, T93.** Th-12, Th-13, Sc-13, Mo-17, V-9. Inchangée ; Bf, Ob_D ou une parole « y suffiraient » disparaît, retiré par son auteur.
- **D-10. « Dieu », trois cas.** `definitions.md`, `index.md`, `hypotheses.md`. Ne-1, Ne-2. *Retouchée* : pour chaque forme `_LP`, dire la portée, « au moins une fois, dans une situation », ou « dans `r` ». Sans_LP et Reste_LP sont strictement plus fortes que Sans_L et Reste_L, Avec_LP et Don_LP strictement plus faibles (vérificateur, E-10).
- **D-11. T86, T87.** Sc-4, Ne-4, Sc-20, V-10. Inchangée.
- **D-12. T88.** Th-2, Na-6, Ne-12, Sc-3. *Retouchée* : l'énoncé d'Ne-12 dit « **causée** », jamais « contingente ». Motif de Sc-3 : deux mesures, deux cases manquantes (K11). Le choix successif de Th-2 reste hors contrôle.
- **D-13. T90, T91.** `resultats.md`. V-4, V-14, Na-2, Na-10, Ne-3, Sc-15. *Retouchée* : GP_F suit de T90 (a) et (e), T91 (a), T92 (a), T93 (a), **et de R-8** ; ni de T90 (a′) ni de T90 (c). À la place de « (a′) et (b′) sont, elles, à la même mesure » : « (a′) et (b′) ont chacune deux prémisses, mais `¬G` rend vraies les deux de (b′), alors que `G` ne rend vraie que Reste_D dans (a′). Telle qu'écrite, T90 (b′) a des prémisses équivalentes à sa conclusion ; (a′) le devient dès qu'on y borne Aut_n à `¬G`. »
- **D-14. Np, Exa.** `hypotheses.md`, `definitions.md`, `resultats.md` (T92). V-1, Mo-1, Mo-2, Mo-3, Mo-13, Mo-14, Sc-11, Sc-12, Na-13. *Retouchée*, sans attendre : le texte de Np dans les mots de son auteur ; l'Exa **avec demande** sous un nom distinct, « une chose affirme un énoncé à une autre, qui lui en demande la preuve », car deux membres ont signé l'ancienne et n'ont pas signé celle-ci ; dire que Np et l'ancienne Exa ne suffisent plus dès que Np porte sa demande (vérificateur, E-14) ; refus complété : « Si tu la nies, quelqu'un affirme, on lui en demande la preuve, et il n'est tenu ni de la donner, ni de dire qu'il n'en a pas. » **Dépend** : `Tenu` élargi et `Affirme(x, φ)`, de M7-7 et M7-8 ; la forme que l'examen retient, de M7-9.
- **D-15. Routes et hypothèses.** `hypotheses.md`, `resultats.md`. V-5, Th-3, Na-4, Na-5, Sc-14, Mo-7, Mo-8, Ne-2, Ne-8. *Retouchée* : routes de 4.2 et leurs sœurs. **Rép et ses deux routes tombent** (K18). R-9 avec « H3_F exercée dans `r` » ; jamais avec H3_F seule.
- **D-16. Tables A à D.** `hypotheses.md`. V-2, V-3, V-12, Mo-7, Na-4. *Retouchée* : Ac_D n'entre pas en table A ; elle est des deux côtés à sa ligne et en table B. Ajouter en table B : Ch_D, Aut_n et E1 donnent `G`, à encoder.
- **D-17. Coûts et cas ordinaires.** `hypotheses.md`. Mo-16, Th-7, Na-11, Ne-10, Sc-6, Mo-10, Mo-9. *Retouchée* : la phrase de tête passe avant les lignes ; à Ov_0, « si un commandement oblige, c'en est un cas ».
- **D-18. Table existentielle.** `bilan.md`. Th-8, Na-14, Ne-1, Ne-13, Sc-2, Mo-15. *Retouchée* : quatre colonnes (un être nécessaire vise ; il en existe, aucun ne vise ; il n'en existe pas ; `G` suspendue), avec la ligne d'espérance dans chacune et « le tort que nul n'a vu ». Sous la quatrième : « Qui suspend `G` ne sait pas laquelle des trois premières colonnes décrit sa situation. » Aucune ligne ne vaut preuve.
- **D-19. T94.** `resultats.md`. Th-3, Th-9, Na-13, Ne-4, Ne-14, Sc-17, Mo-12. *Retouchée* : bases reprises de la partie 6, non de la partie 4 provisoire ; pour le nécessitariste, sans Eb_D tombe Don_N, avec Eb_D tombent aussi Aut_n, Aut_d et Avec_D ; « pour deux raisons opposées » disparaît ; (a′) : « `G`, H3_F et H4_V, même avec Lim_F1c, ne donnent aucun but donné dans `r`. », présenté comme « un des résultats que la question demande ».
- **D-20. T95, L20.** `resultats.md`. V-7, Na-12, Ne-11, Sc-16, Mo-18, Th-13. *Retouchée* : les ponts du désir s'écrivent **en mention**, par paires, sans tenant : « ce qui est ainsi désiré existe » et « ce qui est ainsi désiré est inventé » ; « cru parce que cela console, donc sans autre appui » et « nié parce que cela pèse, donc sans autre appui ».
- **D-21. Comptes et résumés.** `index.md`, `bilan.md`. Th-10, Na-1, Sc-10, Sc-18, Mo-6, V-5, V-6. *Retouchée* : texte de la partie 2 sur l'excès et le cercle. Aucun nombre de routes, de prémisses vraies ni de lignes de table n'est donné comme mesure.
- **D-22. Questions et décisions.** `index.md`, `bilan.md`. Sc-1, Sc-19, Sc-20, Th-12, Mo-3, Mo-9, Mo-11, Ne-5. *Retouchée* : (f) quitte M7-2 pour M7-6 (d) ; M7-1 (c′) et M7-3 (c) sont écrites comme options (D-27, D-28).
- **D-23. Fiches et attributions.** `hypotheses.md`, `resultats.md`. Mo-12. *Retouchée* : positions de la partie 6, avec les conjonctions niées. Rép n'est attribuée à personne.
- **D-24. Récriture des routes.** *Nouvelle.* `resultats.md`, en remarque sous T90. K1, K2. Chacune des sept routes vers `G` hors T89, ses autres prémisses écrites sous « si `¬G` », et T90 (d) sous « si `G` », reste valide, minimale, et entre dans la même classe (vérificateur, E-19). La généralisation à toute route est à la main : la dire telle.
- **D-25. Lim_Af.** *Nouvelle.* `hypotheses.md`. « Dans toute situation, ce qui y affirme ou y examine y connaît, y choisit ou y vise. » Assumée par le nécessitariste seul ; aucun appui écrit. **Après contrôle** de son effet sur R-13.
- **D-26. Ponts de l'agir.** *Nouvelle.* `hypotheses.md`. Le pont « qui vise une fin la prend pour but », sous deux portées à ne pas confondre : dans toute situation, et dans `r` seulement ; R-9 n'a besoin que de `r` (vérificateur, E-4). Refus, du naturaliste : « une chose vise une fin en produisant quelque chose, sans se la proposer », ℭ, `Vise(a, c, c)`, `Adopte` vide. Chv_r, avec la mention de son auteur : « Aucun appui hors de sa conclusion. », et sa forme affaiblie : « Un être nécessaire qui choisit dans `r` vise une des choses qu'il y choisit ».
- **D-27. M7-1 (c′).** *Nouvelle.* `bilan.md`. Écrire l'option, son critère et l'argument contre (a) : qui écrit « rien n'affirme » l'affirme. Colonne « sert » : « non cherché ». Effet sur M6-2 : « non examiné ». L'écrire ne l'adopte pas ; **l'adoption dépend de M7-1**.
- **D-28. M7-6 (d).** *Nouvelle.* `bilan.md`. Deux thèses à séparer : « le tout n'est pas une chose » (M4-6) et « un but ne lui manque pas » (Sc-1). Colonne « sert » : « non cherché », et non « aucun camp ». **L'adoption dépend de M7-6.**
- **D-29. Énoncés à ne pas écrire.** *Nouvelle.* `resultats.md`. Les quatre extensions non valides de 1.1, avec leur contre-modèle, là où le lecteur serait tenté de les tirer.
- **D-30. Contrôles non versés.** *Nouvelle.* `resultats.md`, l. 261. Les 457 contrôles du formalisateur ne sont pas versés au dépôt : ne pas les invoquer (vérificateur, E-20) ; renvoyer au script versé.

**Bilan de la liste** (compté à la main) : trente corrections. Aucune ne tombe en entier. Une part tombe : Rép et ses routes, Lim_Fo, « but atteint », « faire sien », les totaux de V-6. **Aucune n'attend en entier un arbitrage** ; attendent en partie D-6 (M7-6), D-14 (M7-7, M7-8, M7-9), D-27 (M7-1) et D-28 (M7-6). D-25, et la ligne « Ch_D, Aut_n et E1 » de D-16, attendent un contrôle.

#### 4.2. Routes à inscrire

Validité, minimalité et mesure : vérificateur. « Vraies d'office » : prémisses que la conclusion rend vraies, sur le total. « Même mesure » : la route et sa sœur ont autant de prémisses que leur conclusion *ne* rend *pas* vraies. **C'est une mesure d'écriture, non de force** (partie 2).

| Route | Conclut exactement | Vraies d'office | Sœur | Même mesure |
|---|---|---|---|---|
| R-1, et R-1 bis plus forte | `¬G` | 2 sur 3 | T91 (a) | non |
| R-2, et R-2 bis plus forte | `¬G` | 2 sur 3 | T93 (a) | non |
| R-3 | `¬G` | 2 sur 4 | T90 (e) | non |
| R-4 | `G` | 1 sur 2 | T91 (b) | oui |
| R-5 | `G` | 1 sur 2 | T93 (b) | oui |
| R-6 | `G` | 1 sur 3 | T90 (f) | non |
| R-7 | `G` | 1 sur 2 | T90 (b″) | oui |
| R-8 | **GP_F**, donc `G` | 0 sur 2 | Eb_A ; si `G`, Ac_N ; Aut_0 : `¬G` | non |
| R-9 | `¬G` | 1 sur 4 | **aucune écrite, non cherchée** | sans objet |
| R-10 | `¬G` | 3 sur 4 | **aucune écrite** ; R-17 est le même raisonnement, tourné contre Aut_0 | sans objet |
| R-11 | `¬G` | 1 sur 2 | R-12 | oui |
| R-12 | `G` | 1 sur 2 | R-11 | oui |
| R-13 | `¬G` | 2 sur 3 | R-14 | oui |
| R-14 | `G` | 2 sur 3 | R-13 | oui |
| R-15 | **GP_F**, donc `G` | 1 sur 2 | R-16 | non |
| R-16 | non-H3_F : **aucun camp** sur `G` | non donné ici | R-15 | non |
| R-17 | non-Aut_0, et GP_F, que sa première prémisse contient déjà avec Chv_r | sans objet | voir R-10 | sans objet |
| R-18 | un être nécessaire connaît, choisit ou vise ; donc `G` | sans objet | deux : l'une vers non-Par_n, l'autre vers `¬G` | non donné ici |
| Fo, avec Cc, une chose causée et Pc | `G` par Sans_Fo ou Avec_Fo ; `¬G` par les deux autres | 1 sur 4 | l'une pour l'autre | oui |
| Rép, deux routes | `¬G` et `G` | | l'une pour l'autre | **retirées** (K18) |

Trois avertissements à inscrire avec la table. **R-9 et R-10 vont vers `¬G` sans sœur** : à l'inscription, le dire, et chercher ; l'absence d'une sœur écrite n'est pas un fait sur `G`. **R-8 et R-15 disent plus que `G`** : ne pas les ranger comme de simples routes vers `G`. **Une route inscrite n'est appuyée par personne** du seul fait qu'elle l'est : les seules que les positions déclarées rendent complètes sont en partie 6, et toutes passent par une thèse tenue sur `G`.

#### 4.3. Si l'on retient une autre option

Aucune de ces corrections n'est à faire avant l'arbitrage. La table de la partie 7 provisoire reste, avec ces ajouts.

| Si l'on retient | Alors corriger |
|---|---|
| M7-1 (c′) | statut d'Exa, « établie sous réserve » ; T92 (c), (d) ; contrôler que T12 (e) et L7 tiennent ; reprendre M6-2, que personne n'a examinée sous ce critère |
| M7-6 (d) | D55, T86, et M4-6 pour la première des deux thèses |
| M7-9 (b) ou (c) | T92 (c), (d), et la fiche du moraliste ; le texte de Np reste cité comme le sien |
| M7-13 (c) | `population.md` ; Np et Np_c restent, sans tenant |

### 5. Les treize décisions, positions finales et faits

**Je n'en tranche aucune.** « Me sert » ou « m'arrange » : intérêt que le membre a déclaré.

#### 5.1. Positions

| Décision | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| **M7-1** observations | (a), « elle me sert » | (a) ; coûte pour Eb_A, protège ce qu'il suspend | (a), me sert | **(c′)**, révisée ; « (a) m'arrange, je la quitte » ; à défaut (a), l'argument écrit à côté | (a) ; (c) le servirait |
| **M7-2** sens de « but » | (a) ; (b) par le mot, et (f), le serviraient | (a) ; (c) et (f) le serviraient | (a) ; (c) et (f) l'arrangeraient | (a) ; (f) va en M7-6 (d) et l'arrangerait | (a) ; (f) l'arrangerait un peu |
| **M7-3** choses, faits | (a) ; (b) le servirait | (a) ; (c) pourrait le servir | (a) ; (b) le servirait | (a) ; (c) écrite comme option | (a) |
| **M7-4** viser, prendre | (a) ; (b) allégerait T90 (e), qu'il s'est fermée | (a) | (a) | (a) ; « Coïncider n'est pas adhérer » | (a) |
| **M7-5** « bon » | (a) | (a), révisée ; `BonPour` le servirait | (a) | (a) | (a) |
| **M7-6** qui a un but | (a) | (a) | (a) | (a) ; **(d)** écrite, l'arrangerait | (a) |
| **M7-7** « doit » | (a), à trois places ; refuse (c) | (a) ; refuse `Tenu` élargi | (a) | (a) | (a) ; `Tenu` élargi le sert ; refuse (c) |
| **M7-8** états de choses | (a), révisée ; pour `Doit`, position non prise, sans opposition | (a) partout ; (b) le servirait | (a) ; pour `Doit`, sans opposition à (b) | (a) ; pour `Doit`, sans opposition à (b) | (a) ; pour `Doit`, (b), qui le sert, à défaut (a) |
| **M7-9** Np | (a) pour l'inscription ; ne tient que Np_r | (c) pour lui, m'arrange | (c) pour lui, m'arrange | (c) pour lui, m'arrange | (a), sa thèse |
| **M7-10** promesse | (a) | (a) | (a), me sert | (a) | (a), révisée |
| **M7-11** observation de M3 | (a) | (a) ; (b) le servirait | (a) ; (b) le servirait | (a), m'arrange | (a) ; (b) le servirait |
| **M7-12** « Dieu » | (a), trois cas | (a) ; (b) le servirait | (a), « me sert : j'y apparais » | (a) | (a) |
| **M7-13** moraliste | (b) | (b) ; « son départ m'arrangerait » | (b) | position non prise, partie en cause | (b), « avis intéressé, à ne pas compter » |

Les trois formes de M7-9 seraient inscrites dans tous les cas, chacune avec son tenant : les cinq l'acceptent. Leur désaccord porte sur ce que chacun tient, non sur ce qui s'écrit. **Que onze décisions sur treize (compté à la main) réunissent quatre ou cinq voix sur la même option n'est pas un motif de la retenir.**

#### 5.2. Ce que chaque option sert, ce qu'elle rouvre, ce qu'elle coûte

« Sert », au sens (r) de M3-8. **Cette colonne vient du bilan et des membres ; aucun script ne la contrôle.** « À part » : l'option rend une prémisse plus facile ou plus difficile, sans donner ni ôter de route au sens (r).

| N° | Option | Sert | Rouvre | Coût en corrections |
|---|---|---|---|---|
| M7-1 | (a) rien de M7 | aucun ; garde L7 à `G`, par T12 (e) | rien | aucun |
| | (b) pour les bases aussi | ôte L7 à `G` tant que T12 (e) n'est pas refait | M4-2, M5-8, M6-2 | T12 (e), L20, tout modèle où un être nécessaire porte un mot de M7 |
| | (c) dans les observations | les deux, à part | les mêmes, pour les observations | T92, Eb_A, Eb_Ac, Exa |
| | (c′) `Affirme` seul, dans les observations | **non cherché** ; le motif donné à (c), Exa établie, vaudrait aussi pour elle, à contrôler | M6-2, **non examiné** | statut d'Exa, T92 (c), (d) |
| M7-2 | (a) lectures côte à côte | aucun | rien | aucun |
| | (b) à (e) une seule lecture | aucun trouvé (T89) | le journal, pour (c) à (e) | T87 à T94, selon la lecture |
| | (f) | retirée ici, voir M7-6 (d) ; **non cherché** | | |
| M7-3 | (a) des choses | aucun | rien | aucun |
| | (b) des faits aussi | les deux, à part | D31, M4-8 | D31, D51, D53, D57, T53, T55, T87, T88, T90 |
| | (c) `Tend`, sans visée | aucun trouvé par son auteur | rien de signalé | D53 bis, une lecture de plus en T86 et T89 |
| M7-4 | (a) deux mots | aucun | rien | aucun |
| | (b) un mot composé | les deux, à part | rien de signalé | D52, Eb_A, Ac_D, Inc_N, Ob_A, T86 |
| M7-5 | (a), (b), (c) | aucun trouvé | (c) : un mot que M5 a signalé sans l'inscrire | (b), (c) : D54, Eb_V et ses sœurs |
| M7-6 | (a) une chose contingente | aucun | rien | aucun |
| | (b) toute chose | `¬G` ; et `G`, à part | rien de signalé | T86, T89, T90, T91 |
| | (c) le tout aussi | aucun trouvé | M4-6 | T86, T89, T90, T91 |
| | (d) la question ne se pose pas du tout | **non cherché** | M4-6, pour la première des deux thèses | D55, T86 |
| M7-7 | (a), (b) | aucun | (b) : M5-9 | (b) : D56 perd l'obligation non remplie |
| | (c) | les deux, à part | M5-9, D38 | T86, T92, T93 (c), (d) |
| M7-8 | (a) | aucun | rien | aucun |
| | (b) | aucun trouvé | D31 | D31, D51, D52, D57, Bf, Sds ; pour `Doit` seul, D-14 |
| M7-9 | (a), (b) | les deux, à part, avec Exa ou Exa_c | (b) : la fiche du moraliste | (a) : inscrire Np au registre ; (b) : T92 (c) |
| | (c) | aucun | la fiche du moraliste | T92 (c), (d) : le bilan dit qu'ils « tombent » ; ils restent vrais comme conditionnels |
| M7-10 | (a) | aucun | rien | aucun |
| | (b) | aucun trouvé | rien de signalé | D58, T93, une section d'hypothèses |
| M7-11 | (a) | aucun | rien | aucun |
| | (b) | les deux, à part | demande M7-1 (c) | la liste des observations |
| M7-12 | (a) | aucun | rien | aucun |
| | (b) | `¬G`, à part | D1, M4-4, M5-4 | toutes les formes « s'il existe un être nécessaire » |
| | (c) | selon la lecture | D1 | T94 |
| M7-13 | (a), (b), (c) | aucun camp | (c) : le journal | (c) : `population.md` |

**Décisions où toutes les options servent un camp : aucune**, au sens (r), d'après cette colonne. **M7-1 en est la plus proche** : (a) et (c′) gardent L7 à `G`, (b) la lui ôte. Trois cases disent « non cherché » ; la réponse vaut sous cette réserve.

#### 5.3. Faits utiles à l'arbitrage

- **M7-1.** L'argument du sceptique ne porte que sur `Affirme`. Son critère : « est admis comme observation, sous réserve, ce dont la négation est démentie par l'acte de l'affirmer. » Il ne fait entrer ni Exa_c, ni Eb_O, ni Eb_A. Il « atteint peut-être « juger », donc M6-2 » : trancher (c′) sans regarder M6-2 traiterait deux mots de même espèce à deux mesures. C'est le seul point neuf contre (a), et il vient d'un membre que (a) arrange.
- **M7-2.** Les cinq jugent que (f) est une thèse, non une lecture. Elle arrangerait les cinq : c'est une raison de l'écrire en M7-6 (d), non de la taire.
- **M7-7.** Trois places suffisent aux deux routes de T92, sans pont vers « interdit ».
- **M7-9.** Np_r corrigée est tenue par les cinq. Np n'a qu'un tenant, et aucun camp trouvé jusqu'à trois énoncés (vérificateur). Np_r reste non contrôlée.
- **M7-10.** Aucune route de M7 n'emploie `Promet` ni `Commande`.
- **M7-13.** Partie 7.

### 6. Positions finales et coûts

Elle remplace la partie 4 provisoire. « Nie » : tient la négation. « Écarte » : ne l'emploie pas, sans la nier. « Écarte, et sa négation » : n'emploie ni l'une ni l'autre. « Vide » : vraie à vide par sa thèse, non revendiquée. « Non prise » : la pièce ne dit rien. En **gras**, ce que le tour 2 a changé.

| Énoncé | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| `G` | tient | assume `¬G` | tient | suspend | suspend |
| un être nécessaire vise | oui, par Chv_r | non, à vide | assume que non | suspend | écarte, et sa négation |
| Chv_r | assume, **« Aucun appui hors de sa conclusion »** | vide | vide | suspend | écarte |
| pont, viser est prendre pour but | **assume, dans `r`** | écarte | écarte | non prise | écarte, et sa négation |
| Eb_D | tient, par sa route | **suspend** | tient | suspend | écarte, et sa négation |
| Eb_A | assume | **assume, sans appui** | tient | suspend | assume |
| Eb_Ac | assume | suspend | tient | suspend | écarte, et sa négation |
| Eb_Fo | **suspend** | suspend | tient | suspend | écarte |
| Eb_V | tient | suspend | suspend | suspend | écarte |
| Eb_O | suspend | suspend | suspend | suspend | tient, dans son texte |
| Exa, ancienne | assume | suspend | tient | écarte comme prémisse ; la tiendrait sous (c′) | voir la ligne suivante |
| Exa avec demande | non prise | non prise | non prise | non prise | **assume** |
| Exa_c | suspend | suspend | tient | écarte comme prémisse | assume, avec demande |
| Np | écarte | écarte | suspend | suspend | assume |
| Np_c | suspend | écarte | suspend | suspend | tient |
| Np_r corrigée | tient | tient | tient | tient | tient |
| Rép | écarte | écarte | écarte | suspend | **retirée** |
| Ac_D | **nie** | écarte | suspend | suspend | écarte, et sa négation |
| Ac_N | **nie** | **nie** | **nie** | suspend | écarte, et sa négation |
| Aut_n | écarte | écarte | nie | suspend | écarte, et sa négation |
| Aut_d | écarte | vide | nie | suspend | écarte |
| Aut_0 | nie | vide | tient, par non-H3_F | suspend | écarte |
| Don_N | vraie, jamais employée | vide | nie | suspend | écarte |
| Ch_D | nie | écarte | écarte | suspend | écarte |
| Cc | écarte, **sous sa forme directe** | écarte | **écarte ; Lim_Fo retirée** | suspend | écarte, et sa négation |
| Lim_F1c | assume | **écarte** | non prise ; nie la conjonction avec Ch_D | non prise | non prise |
| Lim_Af | non prise | non prise | **assume** | non prise | non prise |
| Nd | tient | suspend | écarte | suspend | écarte |
| Nob | suspend | suspend | tient | suspend | écarte |
| Fde, Fdm | suspend | suspend | suspend | suspend | écarte |
| Fdn | écarte | écarte | suspend | suspend | écarte |
| Fdt | suspend | vide | suspend | suspend | écarte |
| Ov_e | écarte | écarte, et sa négation | suspend | suspend | écarte, et sa négation |
| Ov_F | suspend | écarte | suspend | suspend | écarte |
| Ov_d | écarte | vide | suspend | suspend | écarte |
| Ov_0 | suspend | vide | suspend | suspend | écarte |
| Par_e | suspend | suspend | suspend | suspend | écarte |
| Par_n | écarte | écarte | suspend | suspend | écarte |
| Par_s | suspend | suspend | tient | suspend | écarte |
| Bf | suspend | écarte | suspend | suspend | écarte |
| Ob_D, Ob_A | écarte | écarte | suspend | suspend | écarte |
| Prov | suspend | écarte | non prise | non prise | non prise |
| Lim_A, Lim_Dit | écarte | écarte | assume | suspend | écarte, et sa négation |
| ponts du désir | aucun | aucun | aucun | aucun | aucun |

**Révisions déclarées au tour 2.** *Théiste* : Ac_D et Ac_N niées, ce qui lui ferme T90 (e) et R-8 ; Eb_Fo suspendue ; M7-8 de (b) à (a). *Naturaliste* : Eb_A posée, Eb_D et Lim_F1c abandonnées comme prémisses ; Ac_N niée ; M7-5 de `BonPour` à (a). *Nécessitariste* : Lim_Af assumée ; Lim_Fo et D53 bis retirées ; Ac_N niée. *Sceptique* : M7-1 de (a) à (c′) ; (f) vers M7-6 (d) ; il ne tient toujours que Np_r. *Moraliste* : Rép retirée ; M7-10 de (b) à (a) ; Exa avec demande.

**Conjonctions niées**, chaque membre sans dire laquelle des parties est fausse.

- *Naturaliste* : Eb_D et Aut_n ; Ch_D et Aut_n ; Ac_D et Aut_n ; Fde et Fdn ; Eb_O, Ov_e et Ov_F ; Par_e et Par_n ; Eb_L et Sans_L ; Rb_L et Reste_L ; les constats de R-4, R-5, R-6, R-7, R-12 et R-14 avec leur « si ».
- *Nécessitariste* : Ch_D et Lim_F1c ; Fdm et Fdt ; Eb_O, Ov_d et Ov_0 ; Par_e et Par_n ; Eb_V et Avec_V ; Rb_V et Don_V, et de même pour O ; les prémisses de R-1 ; celles de R-2 ; non-Ov_e et Ov_d.
- *Moraliste* : Ov_e, Ov_F, Ov_d et Ov_0 ensemble ; Sans_O et Avec_O ; Sans_A et Avec_A.
- *Théiste*, par `G` : Tb_N et Nob ; Fdm et Fdt ; Par_s et Par_d.
- *Sceptique* : il ne nie rien.

**Routes que ces positions rendent complètes** (vérificateur, E-17, **sur les bases provisoires**, à refaire) : pour le théiste, T89 (a) en D, A et V ; pour le nécessitariste, T89 (a) en D, A et Fo ; pour le naturaliste, T89 (b) en A, T90 (b′) et la sœur de R-8 ; pour le sceptique et le moraliste, aucune. **Toutes passent par la thèse du membre sur `G`** : aucune ne l'appuie. Le naturaliste, dans sa réplique, n'en nomme que deux : écart à régler au recontrôle.

**Coût que chacun dit le plus lourd.**

- *Théiste* : « Je dis que Dieu a voulu une chose au moins en vue de quelque chose, et je ne peux dire ni laquelle, ni pourquoi, ni si c'est bien, ni s'il l'a fait savoir. » Et : « Dieu n'est là en vue de rien. »
- *Naturaliste* : « Eb_A n'a pas d'appui, et je ne sais pas dire d'où vient ce qu'elle affirme. » Et : « Rien dans M7 n'appuie `¬G`. »
- *Nécessitariste* : non-H3_F, sans appui.
- *Sceptique* : aucun désigné comme le plus lourd ; il écrit de ses coûts que « leur somme n'est pas petite », et : « Ma position n'est neutre que dans la preuve. »
- *Moraliste* : « Ma prémisse la plus faible reste Np. » Il en est le seul tenant.

### 7. Le moraliste : constat

*Je ne tranche pas M7-13. Voici les faits, dans les deux sens.*

- **Il ne double pas le sceptique dans ce module.** Il tient Np et Np_c, assume Eb_A, tient Eb_O dans son texte ; le sceptique ne tient que Np_r. Celui-ci l'écrit aussi.
- **Mais une seule position l'isole des quatre autres** : Np tenue pour un devoir, avec Eb_O qui en dépend. Eb_A est portée par trois autres membres et ne le distingue que du sceptique.
- **L'écart a diminué depuis le premier tour.** Il le dit : « Le retrait de Rép réduit donc l'écart depuis le premier tour, et il faut le compter contre mon maintien. » Si M7-1 (c′) était retenue, Exa ne les séparerait plus.
- **Eb_O n'est pas à un camp** : elle est prémisse d'une route de chaque côté.
- **Son apport au texte** : Np, et la clause de demande ; Mo-5, qu'il a maintenue contre lui ; le retrait de Rép.
- **Les avis** : trois membres pour (b), dont un que son départ arrangerait ; le sceptique ne se prononce pas ; le sien est intéressé. Ces avis ne décident rien.

### 8. Questions pour l'utilisateur seul

Aucune réponse n'admet rien d'office. Les questions du [bilan](bilan.md) restent, corrigées par D-22. Le tour en ajoute quatre.

1. **M7-13. Le cinquième membre reste-t-il ?** *Si oui* : Np garde un tenant, et l'examen une voix qui tient un devoir sans se prononcer sur `G`. *Si non* : Np reste écrite, sans tenant ; aucun camp n'y gagne de route.
2. **« Rien n'affirme » : peux-tu l'écrire sans l'affirmer ?** *Si tu juges que non* : M7-1 (c′) a son appui, et une chose au moins affirme, sous réserve. Demande-toi alors si « rien ne juge » est dans le même cas. *Si tu juges que oui*, ou que cela ne prouve rien : (a) tient, et Exa reste une hypothèse.
3. **Le but du tout : la question a-t-elle un sens ?** *Si oui* : tu comptes le tout parmi ce qui peut avoir un but, et M7-6 reste ouverte. *Si non* : dis laquelle des deux raisons est la tienne. « Le tout n'est pas une chose » engage M4-6 ; « il n'a pas de but, et cela ne lui manque pas » n'engage rien sur `G`.
4. **Peut-on te devoir un état de choses, et non une chose ?** *Si oui* : `Doit` prend M7-8 (b), et « tu devrais prouver ce que tu dis » s'écrit sans détour. *Si non* : l'obligation porte sur ce que quelqu'un doit à quelqu'un, et Np demande un pont.

### 9. Ce qui n'est pas contrôlé, et ce qu'il faut recontrôler

**Les répliques n'ont pas été lues par le vérificateur.** Leurs listes : [théiste](tour2/theiste.md), partie 6, n° 1 à 6 ; [naturaliste](tour2/naturaliste.md), partie 7, n° 1 à 11 ; [nécessitariste](tour2/necessitariste.md), partie 6, n° 1 à 8 ; [sceptique](tour2/sceptique.md), partie 7, n° 1 à 9 ; [moraliste](tour2/moraliste.md), partie 8, n° 1 à 7.

**À la main, à encoder d'abord**, parce qu'un verdict ou une correction en dépend.

1. Reste_D et Sans_D équivalent ensemble à `G` ; et la récriture générale, « toute route Γ vers `X` se récrit « si `¬X`, Γ » » (K1, D-24).
2. Les témoins de l'excès : Fdn, Ac_D, Prov ; et Ch_D, Lim_F1c du côté de `¬G` (K2).
3. La négation d'Ac_D et d'Ac_N par le théiste : choix dans `r`, Chv_r, pont dans `r`, Lim_F1c. Sa forme affaiblie de Chv_r suffit-elle ?
4. Eb_A et Ac_N : le motif pour lequel le naturaliste et le nécessitariste nient Ac_N.
5. Lim_Af : cohérence avec les thèses du nécessitariste ; **effet sur R-13**, avec les limites de l'agir (D-25).
6. Cc, forme directe, sans « Acyc », avec Pc ou avec Lim_F1e (D-4).
7. Les formes `_LP` sous leurs deux portées (D-10).
8. Ne-4 : ce qui tombe sans Eb_D, puis avec (K8, D-19). ℭ de Th-12 (K7).
9. Ch_D, Aut_n et E1 donnent `G` (D-16).
10. M7-1 (c′) : T12 (e), L7 et T92 sous `Affirme` seul dans les observations ; effet sur M6-2.
11. `Tenu(x)` à une place, et « `Doit(x, y)` entraîne `Tenu(x)` » (D-14).
12. Les conjonctions niées de la partie 6 : chacune contredit-elle bien la thèse de qui la nie ?
13. Une sœur pour R-9 et pour R-10 : la chercher, dans les deux sens.

**Modèles de cohérence à refaire, tous les cinq.** Ceux du vérificateur partent de la partie 4 provisoire ; or les cinq positions ont changé. Les modèles proposés par les membres dans leurs répliques sont à la main. L'annexe dit aussi que trois attentes sur ces positions ont été changées d'après le résultat : les fixer cette fois *avant* de lancer.

**Hors de portée du script, et qui le reste.** Les chaînes infinies et les choix successifs. L20, qui est écrite sans être encodée. D55 et le tout. Np_r, que les cinq tiennent pourtant. Les conjonctions de quatre énoncés ou plus dans la recherche de camps : « aucun camp trouvé » veut dire jusqu'à trois. Lim_A et Lim_Dit avec plusieurs énoncés à la fois. Cm, Pd, L7, Ag et Or_KC du théiste. Les énoncés selon M7-3 (c), M7-8 (b) et M7-10 (b). Les provenances, les coûts, la table existentielle, la colonne « sert ».

**Mes apports propres, à contester comme ceux d'un membre** : le partage de Mo-2 en deux (K13) ; la portée donnée à Na-4 (K15) ; les deux dernières phrases du texte sur l'excès et le cercle ; la table « établi » et « contesté » ; la remarque sur (c′) en 5.2 et le rapprochement avec M6-2 en 5.3 ; la rédaction des quatre questions de la partie 8.

**Non modifiés** : les autres fichiers du module, le registre, le journal, le sommaire, les modules M0 à M6.

### 10. Constats du module

*À la même mesure pour `G` et `¬G`.*

**Ce que M7 établit**, dans la borne du script et sous ses définitions.

| Vers `G` | Vers `¬G` |
|---|---|
| `G` seule ne donne aucun but à quoi que ce soit | `¬G` seule n'exclut aucun but, et n'en donne aucun |
| avec H3_F et H4_V, elle n'en donne toujours aucun dans `r` (T94 (a′)) | avec elle, une chose contingente peut se proposer un but, et en donner un (ℭ) |
| des routes valides vont d'un but à `G` ; chacune a au moins une prémisse que rien n'appuie | des routes valides vont d'un but, ou de son absence, à `¬G` ; chacune a au moins une prémisse que rien n'appuie |
| une route telle qu'écrite peut dire plus que sa conclusion n'en demande | une route telle qu'écrite peut supposer déjà sa conclusion ; la récriture fait passer d'un défaut à l'autre |

Il établit aussi que « un être nécessaire existe » et « un être nécessaire vise » sont deux questions. Le nécessitariste tient la première et refuse la seconde, sans contradiction trouvée. Qui cherche un but reçu d'un être nécessaire a besoin de la seconde.

**Ce que M7 n'établit pas.**

- Que `G` soit vraie, ni que `¬G` le soit, ni que l'une soit plus probable.
- Qu'une vie ait un but, ni qu'elle n'en ait pas. Eb_D, Eb_A et leurs contraires restent des hypothèses.
- Qu'un but donné soit bon, dû ou connu ; qu'un but qu'on se donne vaille moins, ou plus, qu'un but reçu.
- Que les charges des deux camps soient égales, ou inégales. Aucun compte de M7 ne le mesure.
- Quoi que ce soit à partir de la détresse ou de la consolation : le coût existentiel est réel dans les quatre colonnes, et il ne prouve rien dans aucune.

**Ce que l'examen suppose.** Les définitions D51 à D58, que l'on peut refuser. La réserve de M7-1 (a) : rien de M7 n'est observé, pas même que quelqu'un affirme ou examine ; c'est l'option la plus discutée du tour. La borne du script, et quarante-deux attentes ajustées après coup. Mes lectures.

**À la question « la vie a-t-elle un but ? », M7 répond donc par des conditions.** Si tu dis oui, il te demande lequel des sens tu emploies, d'où vient ce but, et ce qui l'appuie. Si tu dis non, il te demande les mêmes trois choses. Il ne répond pas à ta place.
