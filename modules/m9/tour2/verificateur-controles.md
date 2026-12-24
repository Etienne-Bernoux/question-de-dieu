---
title: "Question de Dieu : M9, tour 2, contrôles du vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, couts, tableau, pesee, verification]
status: draft
updated: 2026-12-24
---

# M9, tour 2 : contrôles du vérificateur

Objet : les douze points de la [partie 6 du débat](../debat.md), puis les comptes intéressés, D-23 de M8, le modèle du nécessitariste, les écarts de codage, C9-4, C9-5, Pvr, les règles de pesée et la symétrie. Un total juste ne dit rien de la vérité d'une position ; un modèle dit qu'une position n'est pas contradictoire dans la borne, rien de plus. Aucune règle de pesée n'est retenue ici.

Verdicts : CONFIRMÉ (refait depuis les fiches et le brouillon) ; DÉMENTI ; EN PARTIE ; NON CONTRÔLÉ, avec le motif. Les répliques de ce tour n'ont pas été lues ; seuls les noms de fichiers de leur dossier ont été vus.

Scripts, sorties, codes de retour, attentes et mutants : [annexes](../../../annexes/verifications.md), section « M9, contrôles du tour 2 ». Abréviations : T théiste, N nécessitariste (tiennent `G`) ; A naturaliste (tient `¬G`) ; S sceptique, M moraliste (suspendent). « 84 (30, 54) » : 84 unités, 30 métaphysiques, 54 épistémiques. « l. x/y » : ligne x de [couts.md](../couts.md), ligne y de la fiche du membre.

Borne des modèles : 2 ou 3 choses nommables, 2 ou 3 situations, plus une chose hors de tout domaine. Hors de l'encodage : les dates (Com_i, Deb, Préc_f, HT0), la ligne 13, Rj1, Np_r, Lj_n, les mots, la forme d'évidence.

## Synthèse

| | T | N | A | S | M |
|---|---|---|---|---|---|
| Brouillon | 84 (30, 54) | 80 (23, 57) | 51 (3, 48) | 61 (0, 61) | 52 (1, 51) |
| Brouillon, D-23 lue « réponse sur `G` seule » | 83 (29, 54) | 79 (22, 57) | 50 (2, 48) | 61 | 52 |
| Brouillon, D-23 lue « ce que la position contient », refus seuls | 76 (22, 54) | 73 (16, 57) | 50 (2, 48) | 61 | 52 |
| La même, étendue aux suites tenues | 75 (21, 54) | 71 (14, 57) | 50 | 61 | 52 |
| **Décisions retenues, D-23 sur `G` seule** | **83 (29, 54)** | **73 (15, 58)** | **54 (3, 51)** | **60 (0, 60)** | **52 (1, 51)** |
| **Décisions retenues, D-23 large, refus seuls** | **76 (22, 54)** | **69 (11, 58)** | **54 (3, 51)** | **60 (0, 60)** | **52 (1, 51)** |
| Décisions retenues, D-23 large et suites tenues | 75 (21, 54) | 68 (10, 58) | 54 | 60 | 52 |

- **Les corrections intéressées.** Ne-2 est confirmée. Le doublon du sceptique aussi. Th-1 l'est comme lecture, mais son 76 et le mien n'ont pas la même liste. Th-12 ne tient que si l'on applique sa règle aux cinq, et elle allège alors les autres aussi.
- **D-23 de M8** dit « la position de qui refuse », non « la réponse sur `G` ». Le brouillon la cite plus étroite que son texte. Elle ne couvre ni les coûts épistémiques, ni les suspensions, ni toute conséquence.
- **Le modèle du nécessitariste** rend vrai ce qu'il en dit. Tel qu'écrit, il rend faux 19 des 59 énoncés ; complété sur les mêmes choses et les mêmes causes, il les rend tous vrais. Le modèle de M7 est bien un modèle de la branche B.
- **C9-4 tient** après toutes les décisions retenues : aucune domination stricte, classes réunies, dans 84 cas.
- **C9-5 : « par construction » est faux au brouillon** (huit coûts métaphysiques sur des non-réponses). La domination du sceptique sur la classe métaphysique survit au retypage. Son miroir dépend de deux corrections qui ne s'additionnent pas.
- **Le premier rang de Pes_n change.** Au brouillon, A (51) ; après les décisions retenues, M (52), qui suspend `G`.

## Les douze points de la partie 6

| N° | Verdict | Ce qui est établi, et la réserve |
|---|---|---|
| 1 | EN PARTIE | Th-1, Th-12, Ne-2, Ne-5, Na-1, Na-4, Mo-1, Sc-2 refaits : section suivante. Sc-5 : ses trois citations (S l. 136, 157, 166) sont exactes. Le compte des coûts d'ensemble chez les cinq est **NON CONTRÔLÉ** : une recherche de mots en donne chez T, N, A et S, aucun chez M, et ne vaut pas lecture. |
| 2 | CONFIRMÉ, complété | Section d. |
| 3 | EN PARTIE | Section e. Les 266 cellules hors M8 : un contrôle de mots sur 343 réponses distinctes en laisse 12 sans le mot de leur code, lues à la main ; elles relèvent du vocabulaire (« nommée, non jugée », « assume »), sauf Ag chez N et H2_s chez A, déjà connues. Ce contrôle voit un code contraire à la fiche (son mutant passe de 12 à 60), non un code voisin. Une relecture entière des 266 : **NON CONTRÔLÉ**. |
| 4 | CONFIRMÉ, tableau | Total de N : V-1 seule 76 (20, 56) ; Ne-2 seule 79 (20, 59) ; V-1 et Ne-2 75 (17, 58) ; Ne-6 (Lim_BM) seule 81 ; V-1 et Lim_BM 77 ; Ne-2 et Lim_BM 80 (20, 60) ; V-1, Ne-2 et Om_U 74 (16, 58) ; plus KM 73 (15, 58) ; plus Lim_BM 74 (15, 59). |
| 5 | CONFIRMÉ | 44, 32, 30 et 60 retrouvés avec les règles du débat. Sur les 32 : 41, 40, 29, 31, 33. Si les 25 lignes sans type de M sont typées (D-8), 48 communes, totaux 60, 57, 45, 45, 49. |
| 6 | NON CONTRÔLÉ pour la cause | 147, 136, 153, 120, 48 confirmés, sur 213, 203, 209, 172, 80 lignes de table. La piste du débat (« des lignes citées hors de la colonne de renvoi ») est **démentie** : compter toute citation de la section, puis des cinq autres fichiers du module, ne rend jamais 140, 127, 153, 119, 47. |
| 7 | CONFIRMÉ, élargi | Quatorze chez S. En outre, S l. 138 porte un existentiel compté à Exm seulement, alors que la même cellule sert Fnd, H4, Lim_BM et O_T : 25 si une cellule sert toutes ses bifurcations. « Deux poids. » (M l. 334) existe, hors table. Les occurrences du mot dans des lignes non citées (six chez T, six chez N, douze chez A, cinq chez S, quatre chez M) ne sont pas lues une à une : **NON CONTRÔLÉ**. |
| 8 | Hors du langage | P15, P16, et la paire *décidable, indécidable*. Le langage objet n'a ni énoncé sur ce qui se démontre, ni date, ni examen. Aucun contrôle par modèle n'est possible sans vocabulaire nouveau. À inscrire comme tel ; ce n'est pas un défaut de ces positions. |
| 9 | CONFIRMÉ, une suite nouvelle | Section h. Pes_n et Pes_Q jointes à Pvr_R donnent `¬G` et `G` **au brouillon**. Après les décisions retenues, Pes_n avec Pvr_R ne donne plus rien sur `G`. |
| 10 | EN PARTIE | Douze positions ont un modèle ; Po18 avec toutes les réponses de T n'en a pas. Section d. |
| 11 | EN PARTIE | Voir « Mots à corriger ». |
| 12 | CONFIRMÉ | Pes_c : au brouillon, sur 9 bifurcations communes, T 12 contre A 9 et N 12 contre A 9. Pes_h : cinq nombres, S 3, A 6, M 8, N 15, T 30. Section i. |

## b. Les comptes intéressés

### Th-1, cellule par cellule (allège son auteur)

Départ 84. Retrait un à un, D-23 lue sur la position : Nec (34/70) 83 ; Kdep (60/148) 82 ; Cnst (62/149) 81 ; Has (68/207) 80 ; Ac_N (98/209) 79 ; Min′ (89/189) 78 ; Om_U (128/240) 77 ; Savc (121/236) 76. Sans Om_U : 77. Om_U seule : 83.

**CONFIRMÉ comme arithmétique, EN PARTIE comme lecture.** Deux réserves.

- Savc n'est pas un refus : T la tient. Le texte de D-23 parle de « qui refuse ». Imm (130/241), en revanche, est un refus qui dit une existence déjà tenue, et l'auteur ne la cite pas. Refus seuls, avec Imm : 76 encore. Même nombre, autre liste. Avec Savc et Imm : 75.
- Contrôle par modèle : non-Nec, non-Kdep, non-Cnst, non-Has, non-Min′, non-Imm_C et Savc suivent du reste de ses réponses ; seule non-Om_U suit de `G` seul. **Non-Ac_N ne suit pas** du reste de ses réponses telles qu'encodées : la fiche (l. 209) y met un « pont dans `r` » qui n'est pas dans l'encodage. Sans Ac_N, le total large est 77.

### Th-12 (allège son auteur)

**EN PARTIE.** L'auteur ôte 3 : KM_e (deux unités) et Np_r (une). Le motif, « si les termes sont admis », vaut pour toute cellule qui le porte. Appliqué aux cinq : KM_e seule ôte 2, 2, 0, 1, 1 (T, N, A, S, M) ; avec SG_S, 2, 2, 1, 2, 2, soit T 82, N 78, A 50, S 59, M 50. Les parties de Th-12 que le débat retient (Irr, Exa, SG) ont un effet nul sur le total.

### Ne-2 et Ne-5 (allègent leur auteur)

**CONFIRMÉ.** Ne-2 : Pc (155) et Pn_i (158) passent à l'épistémique, fiche l. 128 et 246 ; Eb_A (208) perd son métaphysique, fiche l. 187, qui l'écrit pour Eb_D seulement. 79 (20, 59). Ne-5 : KM (220) et Savc ôtées, les métaphysiques passent de 20 à 18, comme il l'écrit ; total 77. Ses surplus de cellules, 8, 9, 12, 22, 21, sont retrouvés.

### Le doublon du sceptique (allège son auteur)

**CONFIRMÉ dans les faits.** `G` (346) et Om_U (423) citent la même cellule, fiche l. 199, « celui de suspendre `G` ». 60 (0, 60). Ce n'est pas D-23 : son texte ne parle pas des suspensions. Le motif est « une cellule, une unité », et il doit alors être dit pour tous.

### Na-1 (charge son auteur) : 51 à 70, ou 53 à 71

**Une seule chaîne, deux points de départ.** 51 est la table. 53 est la table après des corrections, sans l'épistémique de `¬G`.

| Étape | Total |
|---|---|
| Table | 51 (3, 48) |
| Abs (256) ôtée, K_e (298) comptée | 51 (3, 48) |
| Épistémique de `¬G`, fiche l. 192 | 52 (3, 49) |
| O_T, Or_KC, Lim_BM ajoutées, Bn (334) ôtée | 54 (3, 51) |
| Onze lignes sans type, typées épistémiques | 65 (3, 62) |
| Cinq coûts de réponses vraies à vide | 70 (3, 67) |
| Exs, métaphysique | 71 (4, 67) |

Les onze : (b) 262/112, (c′) 266/113, HT0 271/128, Nec 255/77, Pc 261/109, Pn_i 264/108, Pr 257/79, Pr_c 258/110, Pr_i 259/110, Sv 254/74, U0 260/111. H2_s (265/107), la douzième ligne sans type, est vraie à vide chez lui. Les cinq : ChV 282/156, Chv_r 312/212, Cnst 281/156, H3 277/155, VM 318/233.

Depuis les seules fiches, **54** est appuyé. Au-delà, il faut typer ce que la fiche ne type pas, ou changer la convention du vrai à vide. Réserve sur 54 : Or_KC et Lim_BM ne sont nommées ni l. 158 ni l. 173 ; elles y sont par famille (« Tr, Tr∃ et Or », « toutes les limites »), et l. 240 nomme Lim_BM. La même lecture par famille donne Lim_BM à N (fiche l. 159, « les autres limites ») : 74 au lieu de 73.

### Mo-1 (charge son auteur) : 51 ou 77

**Les deux se retrouvent, 52 n'est ni l'un ni l'autre.**

| Lecture de la fiche l. 142 | Total |
|---|---|
| Aucun élément du bloc n'a de type | 51 (1, 50) |
| Les 24 bifurcations omises, typées comme HT0 | 76 (1, 75) |
| Avec Np_r | 77 (1, 76) |
| Avec Abs, fiche l. 199 | 78 (1, 77) |

Le brouillon compte HT0, écrit dans la même phrase « Sur le reste de M0 à M4 » que les 24 qu'il omet. La cellule de coût de la l. 142 est typée « épistémique » pour toute la ligne. Il faut choisir une lecture et la tenir : 51, ou 76 et plus.

### Les quatorze existentiels du sceptique (chargent leur auteur)

**CONFIRMÉ : de 7 à 21.** Sixième colonne de sa fiche : Bn 201, Eb_A 161, Eb_D 161, Exf 148, Exr 148, Exs 189, Grt 194, Ign 198, Imm 200, Irr 197, Pem 204, Savc 198, mots 188, évidence 205. Aucun oubli de cette sorte chez M. Chez T, une cellule (fiche l. 169) porte « existentiel, non probant » pour H4_S et AG, hors table.

### Listes exactes au brouillon

Format : bifurcation, ligne de couts.md / première ligne de fiche citée. Les listes après décisions, unité ôtée par unité ôtée, sont en annexe.

- **T, métaphysiques, réponses (26)** : G 31/214 ; Nec 34/70 ; Pr_c 37/147 ; (b) 40/147 ; H3 57/141 ; Or_KC 59/145 ; Kdep 60/148 ; Conn 61/143 ; Cnst 62/149 ; Has 68/207 ; Lim 71/135 ; H4 73/166 ; Exm 75/167 ; O_T 77/164 ; Fnd 78/169 ; K_e 83/188 ; Min′ 89/189 ; Ac_N 98/209 ; Chv_r 100/204 ; Exs 105/226 ; KM 107/227 ; KM_e 113/231 ; Ign 118/236 ; Savc 121/236 ; Om_U 128/240 ; Imm 130/241.
- **T, métaphysiques, non-réponses (4)** : Com_i 46/109 ; Deb 48/110 ; Préc_f 50/113 ; Pt 66/153.
- **T, épistémiques, réponses (32)** : G 32/214 ; Pc 39/147 ; Pn_i 42/147 ; choix 45/123 ; Ag 58/144 ; Cnst 63/149 ; Lim 72/138 ; H4 74/166 ; Exm 76/167 ; Fnd 79/169 ; Lim_BM 81/168 ; H1 82/185 ; Exf 85/186 ; Rj1 88/190 ; Min′ 90/189 ; Eb_A 95/205 ; Ac_N 99/209 ; Chv_r 101/204 ; Np_r 103/213 ; Exa 104/213 ; Exs 106/226 ; KM 108/227 ; VM 109/228 ; KM_e 114/231 ; Ign 119/236 ; Savc 122/236 ; Irr 124/238 ; Om_U 129/240 ; Imm 131/241 ; Bn 132/242 ; Lj_n 134/235 ; mots 137/178.
- **T, épistémiques, non-réponses (22)** : Abs 35/192 ; Com_i 47/109 ; Deb 49/110 ; Préc_f 51/113 ; passé 53/108 ; Perm 56/118 ; ChV 64/152 ; Pt 65/153 ; Prov 67/154 ; Mo 69/155 ; Gar 86/193 ; Sds 87/194 ; Vrc 91/191 ; Eb_O 96/205 ; Aut_n 97/208 ; Np 102/213 ; Grt 115/232 ; Lib 116/233 ; PMM 117/234 ; Pem 126/239 ; Lj_t 135/235 ; évidence 136/247.
- **N, métaphysiques, réponses (19)** : G 145/203 ; Nec 148/234 ; Pr_c 152/128 ; Pc 155/128 ; (b) 156/128 ; Pn_i 158/128 ; H3 170/191 ; Or_KC 175/140 ; O_T 189/156 ; K_e 195/74 ; Min′ 203/173 ; Eb_D 206/187 ; Eb_A 208/187 ; Exs 218/214 ; KM 220/216 ; VM 222/218 ; KM_e 225/220 ; Savc 232/233 ; Om_U 238/235.
- **N, métaphysiques, non-réponses (4)** : Ag 173/139 ; Cnst 178/143 ; Gar 198/171 ; Sds 201/172.
- **N, épistémiques, réponses (26)** : G 146/203 ; Nec 149/234 ; choix 161/123 ; H3 171/135 ; Kdep 176/136 ; Has 183/144 ; O_T 190/156 ; Exr 196/169 ; Exf 197/170 ; Rj1 202/175 ; Min′ 204/173 ; Eb_D 207/187 ; Eb_A 209/187 ; Aut_n 212/192 ; Ac_N 213/193 ; Np_r 216/198 ; Exs 219/214 ; KM 221/216 ; VM 223/218 ; KM_e 226/220 ; Savc 233/233 ; Irr 234/230 ; Om_U 239/235 ; Imm 240/237 ; Lj_n 242/223 ; mots 245/204.
- **N, épistémiques, non-réponses (31)** : Abs 150/73 ; Com_i 162/109 ; Deb 163/110 ; Préc_f 164/112 ; passé 166/113 ; ligne 13 167/103 ; Perm 169/117 ; Ag 174/139 ; Conn 177/148 ; Cnst 179/143 ; ChV 180/142 ; Pt 181/145 ; Prov 182/144 ; Mo 184/150 ; Lim 185/137 ; H4 186/154 ; Exm 187/157 ; Fnd 191/158 ; H1 194/166 ; Gar 199/171 ; Sds 200/172 ; Eb_O 210/188 ; Np 215/198 ; Exa 217/198 ; Grt 227/222 ; Lib 228/224 ; PMM 229/225 ; Ign 230/231 ; Pem 236/241 ; Lj_t 243/223 ; évidence 244/242.
- **A, métaphysiques, réponses (3)** : G 253/216 ; Abs 256/78 ; ligne 13 274/118.
- **A, épistémiques, réponses (10)** : ligne 13 275/118 ; K_e 299/81 ; Rj1 304/192 ; Eb_A 308/207 ; Ac_N 311/211 ; Np_r 314/213 ; Exs 316/230 ; SG_S 320/230 ; Lj_n 335/234 ; mots 338/197.
- **A, épistémiques, non-réponses (38)** : Acyc 263/101 ; choix 267/135 ; Com_i 268/125 ; Deb 269/126 ; Préc_f 270/127 ; passé 272/123 ; Perm 276/131 ; Ag 278/158 ; Kdep 279/157 ; Conn 280/159 ; Pt 283/157 ; Prov 284/151 ; Has 286/151 ; Mo 288/154 ; Lim 289/150 ; Exm 291/171 ; Fnd 295/173 ; SG 296/231 ; H1 297/191 ; Exr 300/189 ; Exf 301/189 ; Gar 302/191 ; Sds 303/191 ; Eb_D 307/208 ; Eb_O 309/208 ; Aut_n 310/210 ; Np 313/213 ; Exa 315/214 ; Grt 322/234 ; Lib 323/235 ; PMM 324/239 ; Ign 325/238 ; Savc 327/238 ; Irr 329/237 ; Pem 331/236 ; Bn 334/239 ; Lj_t 336/234 ; évidence 337/242.
- **S, épistémiques, réponses (4)** : Rj1 397/149 ; Np_r 409/163 ; Lj_n 426/202 ; mots 429/188.
- **S, épistémiques, non-réponses (57)** : G 346/199 ; Abs 349/74 ; choix 360/114 ; passé 365/109 ; ligne 13 366/102 ; Perm 367/130 ; H3 368/126 ; Ag 370/127 ; Or_KC 372/128 ; Kdep 373/128 ; Conn 374/131 ; Cnst 375/130 ; ChV 376/130 ; Pt 377/130 ; Prov 378/129 ; Has 380/129 ; Mo 382/132 ; Lim 383/125 ; H4 384/138 ; Exm 385/138 ; O_T 387/138 ; Fnd 388/138 ; SG 389/192 ; Lim_BM 390/138 ; H1 391/150 ; K_e 392/150 ; Exr 393/148 ; Exf 394/148 ; Gar 395/150 ; Sds 396/150 ; Min′ 398/150 ; Vrc 399/150 ; Eb_D 400/161 ; Eb_A 401/161 ; Eb_O 402/162 ; Aut_n 404/165 ; Ac_N 405/165 ; Chv_r 406/167 ; Np 407/162 ; Exa 410/164 ; Exs 411/189 ; KM 412/190 ; VM 413/190 ; SG_S 414/192 ; KM_e 415/191 ; Grt 416/194 ; Lib 417/195 ; PMM 418/196 ; Ign 419/198 ; Savc 420/198 ; Irr 421/197 ; Pem 422/204 ; Om_U 423/199 ; Imm 424/200 ; Bn 425/201 ; Lj_t 427/203 ; évidence 428/205.
- **M, métaphysiques, réponses (1)** : Exs 476/202.
- **M, épistémiques, réponses (9)** : Exr 456/161 ; Rj1 461/162 ; Eb_A 466/190 ; Eb_O 468/188 ; Np 472/186 ; Exa 475/187 ; Exs 477/202 ; Lj_n 495/210 ; mots 498/184.
- **M, épistémiques, non-réponses (42)** : G 437/185 ; Pr_c 439/142 ; Pc 440/142 ; Pn_i 441/142 ; H2_s 442/142 ; Préc_f 443/142 ; HT0 444/142 ; H3 445/142 ; Cnst 446/215 ; H4 447/149 ; Exm 448/146 ; O_T 450/147 ; Fnd 451/147 ; SG 452/205 ; Lim_BM 453/150 ; H1 454/167 ; K_e 455/170 ; Exf 457/164 ; Gar 459/165 ; Sds 460/165 ; Min′ 462/167 ; Vrc 463/167 ; Eb_D 464/190 ; Aut_n 469/191 ; Ac_N 470/191 ; Chv_r 471/192 ; KM 478/204 ; VM 479/204 ; SG_S 480/205 ; KM_e 481/205 ; Grt 482/209 ; Lib 483/211 ; PMM 484/211 ; Ign 485/212 ; Savc 487/212 ; Irr 489/213 ; Pem 490/208 ; Om_U 492/215 ; Imm 493/215 ; Bn 494/215 ; Lj_t 496/210 ; évidence 497/218.

## c. La portée de D-23 de M8

Texte ([décisions provisoires](../../../methode/decisions-provisoires.md), l. 305) : « **Le critère de M7**, le même pour tous : une existence, un `G` ou un `¬G` que la position de qui refuse contient déjà est compté une fois ». Colonne du risque : « tout refus logé dans la thèse de qui refuse devient gratuit ».

- **Elle couvre** : le coût d'un refus, quand ce coût est une existence, `G` ou `¬G`, et que la position le contient.
- **Elle ne couvre pas** : un coût épistémique ; une suspension ; une conséquence qui n'est ni une existence, ni `G`, ni `¬G` ; une thèse tenue, sauf extension.
- **« La réponse sur `G` »** est la paraphrase du brouillon. Elle est plus étroite que le texte. Le texte ne dit pas non plus si « contient » veut dire *écrit* ou *entraîne* : c'est ce qui reste à arbitrer.

| Membre | Lecture « `G` seule » : ôté | Lecture large : ôté en plus | Suites tenues : ôté en plus |
|---|---|---|---|
| T | Om_U 128 | Nec 34, Kdep 60, Cnst 62, Has 68, Min′ 89, Ac_N 98, Imm 130 | Savc 121 |
| N | Om_U 238 | Nec 148, Or_KC 175, Min′ 203, KM 220, VM 222, KM_e 225 | O_T 189, Eb_D 206 |
| A | Abs 256 | rien | rien |
| S, M | rien | rien | rien |

Or_KC chez N est ôtée ici par le texte de son coût. Par script, sa négation ne suit pas du reste de sa position, Ag étant suspendue : sans elle, la ligne large du brouillon donne 74. Après les décisions retenues, la question ne se pose plus, l'écart f l'ayant mise sous condition.

Totaux : lignes 2 à 4 de la synthèse. Non couverts sous aucune lecture : K_e niée chez T, N et A (aucune chose d'une certaine sorte n'est ni une existence, ni `G`, ni `¬G`) ; les trois non-H3 de N, qui disent plus que `G`. Contrôle par modèle : non-K_e ne suit ni de `¬G`, ni du reste de la position de A. C'est ce qui sépare, chez A, Abs (déjà comptée) de K_e (à compter), et confirme D-3.

**Om_U chez N, affirmation du synthétiseur : CONFIRMÉE.** Fiche l. 235, « à elle seule exclut `G` » ; T104 (a) ; et par script, non-Om_U suit de `G` seul chez T comme chez N. Le retrait doit se faire chez les deux ou chez aucun. Réserve : la négation de la conjonction des ponts sur l'état avec Exs suit aussi de `G` seul ; mais le coût écrit de KM_e (« existe et ignore toute souffrance », 225) dit plus que `G`. Je ne l'ôte pas sous la lecture étroite.

La lecture large allège surtout qui tient `G`, parce que ce sont eux qui refusent des énoncés par une existence. A n'y gagne rien, S et M non plus.

## d. Le modèle du nécessitariste, et les positions nouvelles

`{g, w, c} / {g, w}`, `g → w` dans les deux situations, `w → c` dans `r`, `Connaît(c, c)` et `Souffre(c)` dans `r`.

- **Ce qu'il en dit : CONFIRMÉ.** `G`, Pr_c, Pc, Pn_i, (b), les trois non-H3, Savc, Exs, Cnst vraies ; Nec, Cnst_i, H2_d, Or_K fausses.
- **Contre toutes ses réponses de M0 à M8** (58 énoncés encodables, et Cnst) : tel qu'écrit, 19 sont fausses, dont 8 de la table : non-Has, Exr, Exf, non-Min′, Eb_D, Eb_A, non-Aut_n, non-Ac_N. Il ne donne ni but, ni raisonnement, ni adoption. **Mêmes choses, mêmes causes, autres prédicats complétés : les 59 sont vrais.** Son idée tient ; son texte est incomplet.
- **Le modèle de M7**, `{g, c, d} / {g, c} / {g}`, `g → c` dans `r` et la deuxième situation, `c → d` dans `r` (fiche l. 246) : Cnst y est fausse. Complété, il rend vraies les 58 réponses avec non-Cnst, et ne peut pas l'être avec Cnst. **C'est un modèle de la branche B.** Le crédit donné à P2-A est mal placé ; P2-B a donc un modèle, dans la borne, jusqu'à M8 comprise pour ce qui est encodé.
- **Conséquences de Nec niée.** Avec L7 et non-Nec : Cnst donne non-H2_d, et H2_d donne non-Cnst ; H2_s donne non-Cnst_i. Sans non-Nec, la première ne suit pas. Savc donne non-Nec ; non-Nec ne donne pas Savc. Les deux fourches, « Cnst ou H2_d » et « Savc ou Sav », sont donc distinctes : (b) de Ne-1 est exact.

Positions nouvelles (partie 3.4) :

| Position | Résultat dans la borne |
|---|---|
| Po18, `G` et un être nécessaire mauvais, sans autre réponse | modèle |
| Po18 avec toutes les autres réponses de T | **aucun modèle** : Bn, Lim_BM et HM_V se contredisent |
| Po18, réponses de T sans H4_V **ni Bn** | modèle, même si tout être nécessaire est mauvais |
| `¬G`, Exm, réponses de A | modèle ; aucun si SG est ajoutée |
| `G` par Abs ; `¬G` par Sv | modèle, et la conclusion suit |
| `G` par (c′_tot), non-Sv, Pn_i, Pc, (b_L4) ; `¬G` par Pr_i ; par U0 | modèle, et la conclusion suit |
| `G` par Exs et SG_S ; `¬G` par Exs et les quatre ponts d'état | modèle, et la conclusion suit |
| Aucune valeur, avec `G` ; avec `¬G` | modèle pour chacune |

Une route correcte n'accrédite aucune de ses prémisses. Ces positions sont contrôlées réduites à leurs prémisses ; jointes à un ensemble complet de réponses, seules Po18 et la quatrième ligne l'ont été.

## e. Les écarts de codage du premier tour

| Écart (tour 1) | Membre | Verdict |
|---|---|---|
| a. Bn chez A, vraie à vide | Na-4 confirme | CONFIRMÉ : suit de `¬G` |
| b. O_T chez A, écartée | Na-4 confirme, ajoute Or_KC, Lim_BM, H2_s | CONFIRMÉ : ne suit pas de `¬G`, H2_s oui ; Or_KC et Lim_BM par famille seulement |
| c. O_T chez N, écartée | Ne-3 confirme | CONFIRMÉ : O_D ne la donne pas |
| d. Imm chez N | Ne-3 | CORRIGÉ : ma ligne visait Imm ; seule Kall_P est niée (l. 237), Imm_K, Imm_C, Imm_F sont vraies à vide |
| e. Irr chez T et N, suspendue | Th-12 en substance ; Mo-9 code à l'inverse | EN DÉSACCORD sur la règle : nier une conjonction ne nie aucun terme (contre-modèle) |
| f. Or_KC chez N, sous condition | Ne-3 confirme | CONFIRMÉ : la nier oblige à Ag, que N suspend |
| g. Ag chez N, épistémique seul | Ne-3 confirme | CONFIRMÉ : ne suit pas de ses 58 réponses |
| h. HT0 chez M, sans type | Mo-1 conteste | EN DÉSACCORD : la cellule de la l. 142 est typée pour toute la ligne ; je retire mon « sans type » comme évidence, les deux lectures restent |

**Exa chez N** : la fiche l. 198 écrit « Exa et Exa_c : **tient**, comme description de l'acte ». La table la donne suspendue : à corriger, sans effet sur le total. **Règle unique proposée par le débat** (la ligne d'un énoncé porte la réponse à cet énoncé, la conjonction a la sienne) : la forme l'appuie, puisque non-(p et q) n'entraîne ni non-p ni non-q. Appliquée aux cinq, elle ôte aussi le code « conjonction niée » de KM_e et SG_S chez M, que Mo-9 demande : on ne peut pas donner raison à Th-12 et à Mo-9 à la fois.

## f. C9-5 et son miroir

**Huit coûts métaphysiques portés par des non-réponses**, tous chez qui tient `G` (couts.md/fiche) : T Com_i 46/109, Deb 48/110, Préc_f 50/113, Pt 66/153 ; N Ag 173/139, Cnst 178/143, Gar 198/171, Sds 201/172. « Par construction » est donc faux au brouillon.

Retypage : Ag passe à l'épistémique par la fiche (écart g). Pour Gar et Sds, le coût cité est celui d'un énoncé nié ailleurs : à déplacer. Pour Pt, celui d'une conjonction niée : à déplacer sur sa ligne. Pour Com_i, Deb, Préc_f et Cnst, le texte parle de l'existence en jeu, non du silence : à l'arbitrage (D-1). Les huit ôtées, à partir des décisions retenues : T 79 (25, 54), N 70 (12, 58) ; sous D-23 large, 72 et 66.

- **La domination du sceptique** (sa liste métaphysique est vide, donc strictement contenue dans celle de chacun des quatre autres) **tient dans les 28 cas** essayés, avant et après retypage, sous les deux lectures de D-23, avec ou sans types ajoutés. Elle tomberait face à M seulement si l'unique métaphysique de M (Exs) changeait de type. Elle ne mesure rien d'autre que l'absence de réponse métaphysique : qui répond le moins paie le moins dans cette classe.
- **Le miroir** (Sc-2), classe épistémique : au brouillon, aucun. Avec les seize lignes du sceptique typées, sa liste (77) contient strictement celles des quatre autres, au sens large : **CONFIRMÉ**. Les douze sans type du tour 1 n'y suffisent pas. Au sens étroit de D73 (même sorte de réponse), aucun miroir.
- **Le miroir et le doublon ne s'additionnent pas.** Si l'on ôte Om_U chez S (D-2), la liste du sceptique ne contient plus que celle de A. Si on la garde, elle contient les quatre. Écrire les deux corrections ensemble serait faux.

## g. C9-4 après les décisions

Sept jeux d'options (aucune ; D-1 ; A typé ; S typé ; M typé ; les trois ; tous types), quatre états (brouillon ; retenues avec D-23 sur `G`, large, large et suites), trois conventions (brouillon ; vrai à vide compté ; existentiel compté) : **84 cas, aucune domination stricte, classes réunies**, au sens étroit de D73. Au sens large et sur les seules bifurcations communes, aucune non plus dans les cas imprimés. L'énoncé C9-4 tient. Il ne dit pas que les positions se valent : il dit que l'inclusion ne les range pas.

## h. Pvr et les ponts

Cas d'égalité écrit : P6 (`G`, le reste suspendu) et P7 (`¬G`, le reste suspendu), que [m0/bilan](../../m0/bilan.md) (l. 26 et 27) dit de « Même charge ».

| Pont | Forme | À égalité entre P6 et P7 |
|---|---|---|
| Pvr sans clause d'unicité | du coût à la vérité | donne `G` et `¬G` : contradiction |
| Pvr_R | si une seule est la moins coûteuse, ce qu'elle tient est vrai, ce qu'elle nie est faux | rien ; rien non plus sur ce que la première suspend |
| Nm | on doit tenir la moins coûteuse | deux devoirs incompatibles ; il lui faut aussi une clause d'unicité, ou « l'une des » |
| Pvr_f, Pvr_p | crédit, raison de préférer | rien sur `G` ; « plus crédible » n'a pas de mesure dans le cadre |

Pvr_R jointe à une règle : Pes_n au brouillon donne `¬G` (A premier) ; après les décisions retenues, rien sur `G` (M premier) ; Pes_r donne rien (S premier) ou, sous D-23 large, `G` (N premier) ; Pes_Q donne `G`, premier rang repris du débat et non recalculé. Pes_n au brouillon et Pes_Q ensemble, chacune par Pvr_R : contradiction. Pvr_R tient donc pour une règle et une convention, jamais pour deux à la fois. La vérité de `G` y suivrait d'un choix de compte : c'est une remarque de forme sur le pont.

## i. Les règles de pesée proposées

Aucune n'est retenue. « Camp » : ce que tient la première position.

| Règle | Brouillon | Retenues, D-23 sur `G` | Retenues, D-23 large | Camp mis en tête |
|---|---|---|---|---|
| Pes_n (rappel) | A 51, M 52, S 61, N 80, T 84 | M 52, A 54, S 60, N 73, T 83 | M 52, A 54, S 60, N 69, T 76 | `¬G`, puis suspend |
| Pes_r, par réponse | S 1,00 ; A 1,08 ; M 1,11 ; T et N 1,18 | S 1,00 ; N 1,09 ; M 1,11 ; T et A 1,17 | N 0,97 ; S 1,00 ; T 1,02 ; M 1,11 ; A 1,17 | suspend, suspend, `G` |
| Pes_rt, total par réponse | T 1,71 ; N 2,10 ; A 4,25 ; M 5,78 ; S 15,25 | T 1,73 ; N 2,15 ; A 4,50 ; M 5,78 ; S 15,00 | T 1,58 ; N 2,03 ; A 4,50 ; M 5,78 ; S 15,00 | `G` |
| Pes_h, énoncés admis sans appui | S 3, A 6, M 8, N 15, T 30 | même ordre | même ordre | suspend ; entre `G` et `¬G`, `¬G` |
| Pes_I, inclusion des réponses | S dans T, N et A | la même | la même | suspend ; rien entre `G` et `¬G` |
| Pes_c, T contre A ; N contre A | 12 contre 9 ; 12 contre 9 | 12 contre 11 ; 11 contre 11 | 11 contre 11 ; 11 contre 11 | `¬G`, puis `¬G` ou égalité, puis égalité |
| Pes_s, route assumée | T et N avant A | la même | la même | `G` ; ne range ni S ni M |
| Pes_u, coût qui suit | se confond, pour le métaphysique, avec D-23 large et suites : T 75, N 68, A 54, S 60, M 52 | | | suspend ; la part épistémique est **NON CONTRÔLÉE** |
| Pes_S, Pes_P | ne rangent pas : elles disent quoi faire sans rang | | | suspend ; permet |

Typer les lignes sans type (A onze, S seize, M vingt-cinq) remet A en tête de Pes_n. D-23 sur `G`, avec en outre les neuf lignes de T et les huit de N : A 65, S 76, M 77, N 81, T 92. D-23 large, sans ces dix-sept : A 65, N 69, T et S 76, M 77 ; avec elles, A 65, S 76, M et N 77, T 85. **Pes_n, Pes_r et Pes_c changent de tête ou de verdict avec la convention, Pes_rt, Pes_h, Pes_I et Pes_s non.** Pes_r et Pes_rt rangent presque à l'inverse l'une de l'autre au brouillon : l'une compte ce que coûte de répondre, l'autre ce que coûte aussi de se taire.

## j. Symétrie

Variation du total, puis (métaphysique, épistémique).

| Ensemble de corrections | T | N | A | S | M | tient `G` | tient `¬G` | suspend |
|---|---|---|---|---|---|---|---|---|
| Retenues, D-23 sur `G` | −1 (−1, 0) | −7 (−8, +1) | +3 (0, +3) | −1 (0, −1) | 0 | −8 (−9, +1) | +3 (0, +3) | −1 (0, −1) |
| Retenues, D-23 large | −8 | −11 | +3 | −1 | 0 | −19 | +3 | −1 |
| Large, et suites tenues | −9 | −12 | +3 | −1 | 0 | −21 | +3 | −1 |
| D-23 sur `G`, et D-1 (huit) | −5 | −10 | +3 | −1 | 0 | −15 | +3 | −1 |
| D-23 sur `G`, et tous types ajoutés | +8 | +1 | +14 | +15 | +25 | +9 | +14 | +40 |
| D-23 large, D-1, tous types ajoutés | | | | | | −9 | +14 | +40 |

**L'ensemble retenu n'est pas neutre** : il allège qui tient `G` et charge un peu qui tient `¬G`. Le camp `G` compte deux membres, l'autre un seul : par membre, −4, +3 et −0,5. Chaque retrait a une pièce dans une fiche ; l'effet d'ensemble doit être écrit à côté du tableau. Les corrections à charge (types manquants) sont celles qui restent à l'arbitrage, et elles pèsent surtout sur qui suspend. Décider les unes sans les autres déplace la comparaison.

## Mots à corriger

- **C9-2.** « aucun coût existentiel n'est commun aux cinq » devient faux avec les quatorze du sceptique : Ign est commune (T 120, N 231, A 326, M 486, S fiche l. 198). « aucune des cinq n'a d'avantage » : une unité commune dit une même classe sur une même bifurcation, non un même poids.
- **C9-3.** « quelle que soit la réponse des autres » n'est pas D73, qui définit « propre » par la même sorte de réponse et la même classe. Dire le sens large, ou refaire la table. **CONFIRMÉ (lecture).** Abs cesse d'être propre à A sous D-3.
- **C9-4.** Ajouter « au sens de D73, sous les conventions essayées ».
- **C9-5.** Ôter « par construction » ; écrire : « au brouillon, le sceptique n'a aucun coût métaphysique ».
- **C9-7.** Le constat tient, et s'élargit : non seulement le total, mais le premier rang dépend de la convention.
- **P2-A, P2-B.** Déplacer le modèle de M7 vers P2-B ; citer pour P2-A le modèle de Ne-1, complété.
- **D-23 dans D74 et dans couts.md.** Remplacer « contenu dans la réponse sur `G` » par le texte de la décision, ou dire que l'on en prend une lecture plus étroite.

## Attentes démenties

Attentes écrites avant lancement ; empreintes en annexe. Exceptions, à dire telles : `lists_m9.py`, `ne5_m9.py` et `codes_m9.py` ont été lancés sans attente écrite ; `ne5_m9.py` compare aux chiffres de l'auteur de Ne-5, et `codes_m9.py` a un seuil de 25 choisi par moi.

1. Onze lignes sans type chez A : il y en a douze. H2_s est écartée avec un motif, et le code 0 du compte a été obtenu après avoir inscrit ce douzième cas.
2. Une citation prise « partout dans la section » devait rendre 140, 127, 153, 119, 47 : non.
3. Le miroir de Sc-2 devait survivre aux décisions retenues : il ne reste que face à A.
4. A devait rester premier par Pes_n : après les décisions retenues, c'est M.
5. Les fiches de A devaient nommer Or_KC (l. 158) et Lim_BM (l. 173) : elles n'y sont que par famille. Attente corrigée, puis code 0.
6. Po18 avec les réponses de T devait avoir un modèle : aucun. Le code 0 final a été obtenu en inscrivant ce constat comme attendu.
7. Non-Ac_N devait suivre du reste de la position de T : non, faute du « pont dans `r` » dans l'encodage.
8. Aucun existentiel oublié n'était attendu hors de S : T en a un, fiche l. 169 ; et S en a quatre de plus si l'on compte par cellule (l. 138).
9. Une domination au sens large était tenue pour possible après corrections : aucune.

## Mutants

| Script | Mutants | Tués |
|---|---|---|
| `count2_m9.py` | 4 | 4 |
| `count3_m9.py` | 8 | 6 |
| `lists_m9.py`, `ne5_m9.py`, `codes_m9.py` | 1 chacun | 3 |
| `models2_m9.py` | 7 | 7 |
| `pvr2_m9.py` | 2 | 2 |

Les deux survivants de `count3_m9.py` : l'un remplace l'inclusion stricte par l'inclusion large, or deux listes ne sont jamais égales ici ; l'autre ôte Sv au sceptique, et personne d'autre ne paie l'épistémique sur Sv. Ils ne changent aucun résultat ; le contrôle ne prouve donc pas que l'inclusion est stricte, ni qu'il faut seize lignes et non quinze. Un premier passage des mutants de `count3_m9.py`, et un de `models2_m9.py` (`sans_nec`), étaient inertes par ma faute ; refaits. `p6.py` n'a pas de mutant : il ne prouve qu'un échec de recherche.

## Non contrôlé

- La cause de 140, 127, 153, 119, 47.
- Une relecture à la main des 266 cellules hors M8 ; des lignes au mot « existentiel » non citées ; des coûts d'ensemble chez les cinq.
- La part épistémique de Pes_u ; le premier rang de Pes_Q ; les groupes « suite de » de Mo-12.
- Tout ce que l'encodage laisse dehors : dates, ligne 13, Rj1, Np_r, Lj_n, mots, évidence, P15, P16. Aucun solveur extérieur n'a servi : les modèles viennent du chercheur des modules précédents, repris par copie et vérifié par empreinte.
- Un « aucun modèle » vaut dans la borne. Pour Bn, Lim_BM et HM_V, la contradiction se voit aussi à la main : l'être nécessaire serait bon et mauvais dans `r`.
