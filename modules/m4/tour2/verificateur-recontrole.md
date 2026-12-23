---
title: "Question de Dieu : M4, recontrôle après corrections, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, verification]
status: draft
updated: 2026-12-23
---

# M4, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant D-1 à D-31 (commits 61c9d12 et 9287c47), et, hors de M4, les commits 6fd53c9 (M3) et f577aaf (M1). Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; INVALIDE, avec un contre-modèle ou le renvoi fautif ; SOUS RÉSERVE, avec ce qui manque. « Mécanique » renvoie à la section « M4, recontrôle après corrections (2026-12-23) » des [annexes](../../../annexes/verifications.md) ; « main » veut dire refait à la main seulement. Le nombre entre parenthèses est l'effectif : les modèles où l'antécédent est vrai ou, pour une incompatibilité, les modèles parcourus.

Résultat.

- **Aucune route écrite dans les notes ne tombe.** Les 32 pas et routes de la liste du formalisateur sont VALIDES dans les classes essayées.
- **L'erreur qu'il dit avoir trouvée en est une.** L'ancienne ligne « Cnst_i sert `G` » est INVALIDE ; la nouvelle, T51 (f), est VALIDE.
- **Chaque limite nommée par un statut y est nécessaire, et aucune ne manque ailleurs.**
- **Six lignes de la table A ne tiennent pas à leur date** sous M4-10 (b) : elles emploient une limite qui n'était pas inscrite au commit a737f43. Six lignes de la table B ont, en tout ou en partie, un défaut de même nature au commit 693514f.
- **Un miroir est trouvé pour T57 (g)**, là où les notes disent « aucun ».
- Restent des défauts d'écriture : quatre renvois faux, la clause M4-2 (a) absente de trois statuts, une prémisse absente d'un quatrième (T50 (d)), une liste de mentions incomplète, une lecture oubliée dans la suite sous (b).

Quatorze corrections, C-1 à C-14, au mot près, en partie 8.

La consigne nomme le profil `population/verificateur.md` ; ce fichier n'existe pas. J'ai suivi `population/verificateur-formel.md`.

## 1. Pas modifiés et routes nouvelles

| Cible | Verdict | Remarque | Contrôle |
|---|---|---|---|
| L16 (a), Or_Q, avec (b) et les choix | VALIDE | au fini, les choix n'y ont pas d'emploi | mécanique (5416) ; choix, main |
| L16 (c), second sens | VALIDE | seule la part « ce qui a `Q` existe » de chaque limite sert | mécanique (4076) |
| T49 (f), Reg et TP ; Reg et PdT | VALIDE | « Uniq entraîne Reg » aussi (4165189) | mécanique (106102, deux fois) |
| T49 (g), Reg_i et PdT | VALIDE | avec TP, le modèle `{g, h, t}` est exact | mécanique (54090) |
| T49 (h), deux routes | VALIDE | | mécanique (1389 ; 145) |
| T50 (d), Reg donne Uniq_max, non Uniq | VALIDE | | mécanique (4187553) |
| T50 (e), `G`, H2_s, Sép | VALIDE | quatre objets, sans cycle, toute cause existant | mécanique (12) |
| T51 (e), incompatibilité | VALIDE | | mécanique (16354) |
| T51 (f), forme nouvelle | VALIDE | partie 3 ; clause absente du statut (C-1) | mécanique (42) ; choix, main |
| T51 (g), `¬`Cnst_i | VALIDE | clause absente du statut (C-1) | mécanique (180) |
| T52 (b), sans les limites | VALIDE | les extensions `Choisit(g, g)`, `Vise(g, g, g)` violent les limites, comme le texte le dit | mécanique (16435) |
| T52 (c), conditions exactes | VALIDE | R3, partie 2 | mécanique |
| T53 (a), H2_d et ChV dans `r` | VALIDE | | mécanique (717) |
| T53 (a), H2_s et ChT | VALIDE | ChT dans `r` suffit | mécanique (705) |
| H3_C par H2_u directe, un contingent, ChV | VALIDE | | mécanique (29076) |
| T53 (e), Prov vers `G` | VALIDE | Prov dans `r` suffit (1652) | mécanique (1396) ; choix, main |
| T53 (f), `¬`Kdep, `¬`Cdep, `¬`Fdep | VALIDE | KC aussi, avec Lim_C1 | mécanique (69 ; 10 ; 10) |
| T53 (g), Chx, Ag, « une chose vise » | VALIDE | par L16 (a) ; aucun repli sur (b_fin) | mécanique (5416) ; choix, main |
| T53 (h), H2_s ; Conn | VALIDE | | mécanique (3880 ; 25152) |
| T54 (e), (f), par L16 (b) | VALIDE | | mécanique (12224) |
| T54 (g), `G`, Nec, Pn_i, deux limites | VALIDE | Nec et Pn_i donnent bien Cnst (326) | mécanique (95) |
| T54 (h), Nht et Préc_f partout | VALIDE | C 735, F 735, KV 11760 ; KC, cas de C | mécanique, daté |
| T55 (b), K, C, F | VALIDE | | mécanique (254016) |
| T55 (f), C, F, KV | VALIDE | C 4845, F 4845, KV 130768 ; KC, cas de C | mécanique, daté |
| T55 (g), C et KC | VALIDE | | mécanique (244 chacune) |
| T55 (h), choix exercé partout | VALIDE | | mécanique (2554) |
| T55 (i), Cnst, C et KC | VALIDE | | mécanique (83138 chacune) |
| T56 | VALIDE | | mécanique (24) |
| T57 (d) et corollaire | VALIDE | PdT et Acyc donnent Ptc dans `r` (22750) | mécanique (4154 ; 159) |
| T57 (e), cinq groupes | VALIDE | ligne H2_s : aucune prémisse Pc, comme écrit | mécanique (6481 ; 39152 ; 6181 ; 15934 ; 13625) |
| T57 (f), `k` à l'ancien sens | VALIDE | | mécanique (1848) |
| T57 (g), `k` au sens de D36 | VALIDE | Pr_c dans `r` suffit, comme écrit | mécanique (1845) |

Trente-deux lignes, toutes VALIDES.

Pas anciens refaits au passage, sans défaut : T46, T47, T48, T49 (a) à (e), T50 (a) à (c), T51 (a) à (d), T53 (b) à (d), T54 (a) à (d), T55 (a), (c), (d), T57 (a) à (c), T58 (a) à (d).

## 2. R1 à R12

| N° | Verdict | Ce qui est établi | Contrôle |
|---|---|---|---|
| R1 | VALIDE | T54 (g), (h), T55 (f), (g), modèles communs et un témoin par prémisse. Préc_f dans `r` seul ne suffit pas. Modèle commun de T55 (g) : infini | mécanique ; infini, troncature |
| R2 | VALIDE | T55 (i), modèle commun : modèle 2 ; les deux limites y sont chacune nécessaires | mécanique |
| R3 | VALIDE | Condition exacte du nécessitariste, dans les deux sens : GI_C et GI_KC, `G` et Cnst (16435) ; GI_F, `G` et « aucun être nécessaire n'est cause » (16435) ; GI_KV, la même (810) ; GI_K, jamais (16435). Avec et sans Lim_K1. Chaque extension posée respecte les limites | mécanique, modèle par modèle ; main au-delà |
| R4 | VALIDE | Or_Q et (b_ens), sans choix successifs (5416) ; l'ensemble décrit au texte a bien la propriété voulue (41760) ; Sav, Or_K, Kdep, (b_ens) incompatibles (16354) ; (b_fin) ne remplace pas (b) avec Or_Q, ni avec Or_KC | mécanique au fini ; infini, main, ci-dessous |
| R5 | VALIDE | `¬`Kdep et GP_K, `¬`Cdep et GP_C, `¬`Fdep et GP_F, dans les deux sens, Pr_c et Pc étant pris dans toute situation (69 et 44 ; 10 et 34 ; 10 et 298) ; Or_K, Or_KC sous Uniq (3968, deux sens) ; ChV équivaut à Cnst sous non-H3_C, dans toute situation seulement : `{g} / {g, c}`, `g → c` dans `s2`. Statut : C-3 | mécanique |
| R6 | VALIDE | `{g, w, c} / {g, w}` : `G`, Cnst, GI_C vraies, et un fondement par intermédiaires ; modèle 1 avec `Connaît(a, a)` : GP_K sans fondé | mécanique |
| R7 | SOUS RÉSERVE | Les seize énoncés dits entraînés par `¬G` le sont ; Pht_i ne l'est pas : `{c, d} / ∅`, `c → d`, `c` hors du temps, `d` à `1`. La liste des équivalences vers `¬G` est juste et incomplète (C-8). T58 (d) se classe : « sans cette mention » (C-9) | mécanique |
| R8 | VALIDE | La route et ses six témoins. **Un miroir existe** : partie 5 | mécanique ; trois témoins par troncature |
| R9 | VALIDE pour les limites ; SOUS RÉSERVE pour la suite sous (b) | Partie 4. Sous M4-2 (b), H3_C ou H3_KC avec Lim_C1 (100), H3_F avec Lim_F1 (659), H3_KV avec les deux (188985) ne laissent aucun être nécessaire ; H3_K en laisse un, `Connaît(a, a)`. Le texte oublie H3_KV (C-11) | mécanique, deux choses et deux situations |
| R10 | VALIDE | Pour chacune des cinq lectures et chaque chose de `r`, un modèle où elle est Pers_L et un où elle ne l'est pas, mêmes faits dans `r` (108 cas par lecture) ; H3_L, non-H3_L, GP_L, GI_L, chacune vraie et chacune fausse (81 modèles par lecture) | mécanique, deux choses et deux situations ; observation quelconque, main |
| R11 | VALIDE | Chx ou Ag, avec Pn_i et les deux limites de C, donnent un contingent dans `r` (974) ; Mo, PdT, TP et deux choses sont incompatibles avec (b) (15625) ; modèles communs du théiste (𝔑⁺) et du nécessitariste (𝔑⁻) exacts, tels qu'écrits | mécanique |
| R12 | SOUS RÉSERVE | Citations conformes au journal, l. 27, 53, 65 et 140 ; compte de l'index exact (sept et deux) ; 69 liens, aucun mort. Quatre renvois faux et quatre statuts à compléter : partie 6 | liens, mécanique ; le reste, main |

**(b_ens) à l'infini, à la main.** Soit `S` l'ensemble des choses de `r` d'où une suite finie de causes, de zéro pas ou plus, mène à une chose qui a `Q`. Supposons que toute chose qui a `Q` ait une cause dans `r`. Un membre de `S` à un pas ou plus a pour cause le terme suivant de sa suite ; ce terme est dans `S`, car il est lui-même un effet, donc existe dans `r` (FE), ou bien il a `Q`, et il a une cause, donc existe aussi. Un membre à zéro pas a `Q` et une cause ; Or_Q lui donne une suite d'un pas au moins vers une chose qui a `Q`, et son premier terme est dans `S` de même. Tout membre de `S` a donc une cause dans `S`, contre (b_ens). Aucun choix, ni Pc.

**M4-12.** Les suites écrites sous (a), (b), (c) sont exactes : (a), Reg donne Uniq_max, et Uniq avec TP ou PdT ; (b), Reg_i donne Uniq avec PdT, non avec TP ; (c) ne pose rien. Mécanique, par T49 (f), (g) et T50 (b), (d).

## 3. « Cnst_i sert `G` », deux versions

| Version | Verdict | Contrôle |
|---|---|---|
| Ancienne (débat, partie 3.A), Pr_c et (b) pris dans `r` seul | **INVALIDE** | mécanique : les deux contre-modèles du formalisateur |
| Nouvelle, T51 (f), Pr_c, Pc et (b) dans toute situation | VALIDE | mécanique (42), chaque prémisse nécessaire ; choix, main |

- `{a} / {a, w}`, `w → a` dans `s2` : E1, Cnst_i, Pc, (b) et Pr_c dans `r` sont vraies ; `w` est contingent et sans cause dans `s2`, Pr_c y est fausse ; `a`, seul inévitable, y dépend de `w` : `G` est fausse.
- `{a} / {a, v, w}`, `v` et `w` causes l'une de l'autre, `w → a`, dans `s2` : Pr_c est vraie partout, (b) n'est vraie que dans `r` ; `G` est fausse.

Chacun retire une clause et une seule. Le témoin infini de (b), `{c1, c2, …} / ∅`, est exact aussi, par troncature.

## 4. Rôle de chaque limite

Preuve par retrait : la limite ôtée, les autres prémisses gardées, un modèle rend la conclusion fausse.

| Limite | Nécessaire en | Contre-modèle sans elle |
|---|---|---|
| Lim_C1 | T47, T54 (c), (g), (h), T55 (f) à (i), T56, T53 (f) pour C | modèle 1, `Choisit(a, a)`, daté hors du temps en (f) et (h) ; témoin de `¬`Cdep pour T53 (f) |
| Lim_C2 | T47, T54 (c), (g), T55 (g), (h), (i), T56 | `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout ; variantes des tables |
| Lim_F1 | T53 (c), (e), T53 (f) pour F, T54 (h), T55 (f) | modèle 2, `Vise(a, a, a)` en T53 ; modèle 1 hors du temps, `Vise(a, a, a)` |
| Lim_K1 | T53 (f) pour K, équivalence de Kdep | `{a} / ∅`, connu d'une chose hors de tout domaine |
| Lim_P2 | T50 (c), T57 (a), (f) | modèle 1, `a` partie de `a` ; `{a} / ∅`, `a` partie de `a` |
| Lim_P3 | T57 (a) | `m` et `n` parties l'un de l'autre |

**Aucune ne manque ailleurs.** L16 (a), (b), T51, T53 (a), (b), (d), (g), (h), T54 (a), (b), (d), (e), (f), T55 (a) à (d), T57 (b), (d), (e), (g) passent avec des extensions libres, qui violent les limites. Trois précisions, sans correction demandée : en T53 (f) et L16 (c), seule la part « ce qui choisit, connaît ou vise existe » sert ; ChT, Lim_C2 et Pn_i excluent qu'un être nécessaire cause un inévitable sans Lim_C1 (5425), comme les [hypothèses](../hypotheses.md) l'écrivent ; Lim_P1 n'est pas éprouvée, mes parties étant toujours prises dans la situation.

## 5. Table des camps

Les quatre clauses de (r) : 1, prémisses inscrites avec leur refus à la date du tableau ; 2, route démontrée ; 3, modèle commun ; 4, aucune prémisse superflue. La clause 1 est relue à la main, dans les textes des deux commits ; 2 à 4 sont mécaniques, sauf mention.

### Table A, commit a737f43

| Ligne | 1 | 2, 3, 4 | Verdict |
|---|---|---|---|
| Cnst, vers `¬G` | oui | oui (6244) | VALIDE |
| Cnst_i, vers `¬G` | oui | oui (1793) | VALIDE |
| Cnst_i, vers `G` | oui | oui (42) ; choix, sous la réserve de M3 | VALIDE |
| Prov, vers `G` | **non : Lim_F1** | oui (1396) ; choix, même réserve | SOUS RÉSERVE, C-10 |
| Sép | oui, H2_u en toutes lettres en M2 | oui (145) | VALIDE |
| Perm | oui | oui (227) | VALIDE |
| H3_C, H3_F, H3_KV, H3_KC, avec Nht et Préc_f | **non : Lim_C1, Lim_F1** | oui | SOUS RÉSERVE, C-10 |
| H3_C, H3_KC, avec Nec et Pn_i | **non : Lim_C1, Lim_C2** | oui (244) | SOUS RÉSERVE, C-10 |
| H3_C exercée partout | **non : les mêmes** | oui (2554) | SOUS RÉSERVE, C-10 |
| `¬`Kdep, `¬`Cdep, `¬`Fdep | **non : la limite d'existence** | oui (69 ; 10 ; 10) | SOUS RÉSERVE, C-10 |
| `¬`Cnst_i | oui | oui (180) | VALIDE |
| `¬`Perm | oui | oui (22656) | VALIDE ; « à la main » se lève |
| `¬`Uniq et les autres négations | oui | oui, chacune (74 au moins) | VALIDE ; « à la main » se lève |
| Le tout de *tous* les contingents | **non : Lim_P2** | oui (1848) | SOUS RÉSERVE, C-10 |
| `k`, tout des *autres* contingents | non, comme écrit | route VALIDE (1845) | VALIDE, « aucun à cette date » |
| Les autres, « aucun trouvé » | lecture | | VALIDE comme constat ; rien n'exclut une route non trouvée |

**Le défaut de date.** La table 3.A du débat a été faite quand les limites étaient dans les définitions, et elle dit de Prov : « dépend de M4-8 et M4-10 ». M4-10 (b) en fait des hypothèses. Le commit a737f43 ne contient aucun fichier de M4 : aucune limite n'y est inscrite. La table dit déjà « aucun à cette date » pour `k`, dont la route demande Ptc ; la même mesure vaut pour ces six lignes. Les routes restent démontrées. Le défaut touche les deux camps : trois lignes vers `G`, trois vers `¬G`.

### Table B, commit 693514f

| Ligne | 1 | 2, 3, 4 | Verdict |
|---|---|---|---|
| Conn | oui | oui (1389) | VALIDE |
| Mo, vers `G` | oui | oui (4154 ; 159) | VALIDE |
| Mo, vers `¬G` | **non pour « deux choses »** ; oui pour les quatre autres groupes | oui, les cinq | SOUS RÉSERVE pour ce groupe, C-10 |
| Ptc, PdT | oui | oui | VALIDE |
| TP, Mct | oui, sauf TP avec « deux choses » | oui | VALIDE par le groupe Cnst, TP, Mct |
| Kdep et H3_K ; Has et H3_F ; Pt, H3_L et Nht | oui | oui (254016 ; 64 ; C et F 5955840, K 627824) | VALIDE |
| Cdep et H3_C ; Fdep et H3_F | **non : Cdep, Fdep** ; le débat le disait, la note ne le dit plus | oui | SOUS RÉSERVE, C-10 |
| Cnst et H3_C (ou H3_KC) | oui pour C ; **non pour KC**, entrée avec M4-1 (a′) | oui (83138) | VALIDE pour C ; KC, C-10 |
| Cnst_i, Sép, Prov, Perm, H3_L | oui | comme en A | VALIDE |
| Lim_F1, vers `G` | oui | oui | VALIDE |
| Lim_F1, vers `¬G` | oui | oui | VALIDE |
| Lim_C1, vers `¬G` | oui | oui | VALIDE |
| Lim_C1 et Lim_C2, vers `¬G` | oui avec Nec et Pn_i, ou avec Cnst ; **non avec H3_C exercée partout**, alors définie comme portée « par nature », sans refus | oui, les trois routes | VALIDE par les deux premières routes ; la troisième, C-10 |
| Lim_K1, Lim_C1, Lim_F1, vers `G` | oui pour Kdep ; **non pour Cdep, Fdep** | oui | VALIDE pour K ; C et F, C-10 |
| Lim_P2, vers `G` | **non : l'existence de ce tout n'était pas inscrite** | oui | SOUS RÉSERVE, C-10 |
| Lim_P1, Lim_P3 | oui | aucune route trouvée | constat |

Les limites elles-mêmes comptent comme inscrites à cette date : elles sont l'énoncé propre des options de M4-10.

### Table C, mentions

- « Entraînée par `¬G` » : exacte (partie 2, R7). « Entraînée par `G` », E1 : exacte (1854).
- Équivalences vers `G`, vers « personnel », vers « non personnel », vers « au plus un » : exactes.
- Équivalences vers `¬G` : chaque ligne exacte, liste incomplète (C-8).
- « Sans cette mention » : exacte ; T58 (d) y entre (C-9). `¬G` n'entraîne aucune de ses quatre prémisses, même les trois autres étant vraies.

### Table D, autres cibles

Vingt-six lignes, toutes VALIDES, avec modèle commun et un témoin par prémisse, sauf la dernière, GI_L par T46, qui récrit sa conclusion. Les mentions sont exactes. Le « (R5) » des deux lignes Or_K et Or_KC se lève.

### Miroir trouvé pour T57 (g)

« `k` est un contingent de `r`, tout des autres contingents de `r`, dont un au moins existe », PdT, Uc et H2_d, les trois dans `r`, donnent `□¬G`. VALIDE (537).

Preuve. Soit `c` un autre contingent de `r` : `c` est partie de `k`, donc `k → c` (PdT). Si `G` est vrai, H2_d donne à `c` une cause nécessaire ; par Uc, c'est `k`. Or `k` est contingent. Contradiction ; T3d.

- Modèle commun : `{k, c} / ∅`, `c` partie de `k`, `k → c`.
- Témoins, `G` vrai. L'énoncé sur `k` : 𝔑. PdT : `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c`. Uc : le même, et `k → c`. H2_d : `{g, k, c} / {g}`, `c` partie de `k`, `g → k → c`.
- Deux bornes. Si `k` est le seul contingent, tout à vide, rien ne suit : `{g, k} / {g}`, `g → k`. Si `k` est inévitable, rien ne suit non plus : `{k, c} / {k}`, `c` partie de `k`, `k → c`.
- Mention : H2_d est entraînée par `¬G` ; sous les autres prémisses, elle équivaut à `¬G`.

Pour T57 (f), je n'ai rien trouvé.

## 6. Statuts et renvois, relus à la main

Statuts relus un par un, de L14 à T59 : hypothèses, choix successifs, Pc, Acyc et limites sont nommés partout où la preuve les emploie. Quatre défauts. L'un est une prémisse : T50 (d) donne Uniq avec TP, mais aussi avec PdT (T49 (f)), que son statut ne nomme pas (C-2). Les trois autres portent sur la clause M4-2 (a), qui doit être nommée là où l'on passe de « sans cause » à « ne dépend de rien ». T50 (a) la nomme bien que ses prémisses n'aient aucun mot nouveau ; la même règle demande de la nommer en T51 (f), (g) (C-1), en T58 (c) (C-2), et pour les équivalences de T54 et le remplacement de `G` par les prémisses de L7 (C-3). T55, T56, T57 (e) et T49 (h) vont de « nécessaire » à « sans cause » : ils n'en ont pas besoin.

Renvois faux, quatre : « T50 (b) » pour T50 (d), au refus de Reg (C-4) ; « T52 (c) » pour T52 (a), au refus de Pht_i, à celui de Pt et en D37 (C-5). T52 (a) dit bien ce que ces textes citent : 𝔑 daté étendu des deux façons, contrôlé.

## 7. Hors de M4

| Cible | Verdict | Remarque | Contrôle |
|---|---|---|---|
| MC_v dans g4 | VALIDE | | mécanique, daté (70) |
| MC_v dans n3 et n6 | VALIDE | n6 : 162 et 118 ; n3 : 126, 126, 514, 514 | mécanique, daté |
| MC_v dans n8 | VALIDE | | mécanique, daté (126) |
| MC_v dans g1 | VALIDE | Préc_ε et durées hors de portée du script | main |
| T45, statut | VALIDE | les choix successifs y sont nommés pour (d) | main |
| n13, n14 | VALIDE | témoins compris | mécanique, daté (1433 ; 115) |
| T45 (f) | VALIDE | incompatibilité, six témoins | mécanique, daté (3447 modèles parcourus) |
| « Sous Pc, n12 est un cas de n5 » | VALIDE | | mécanique, daté (801) |
| T19 (a), sans les choix successifs | VALIDE | ci-dessous | mécanique sur les troncatures (353) ; infini, main |

**T19 (a).** Contrôlé pour chaque relation `R` totale sur un ensemble d'une à trois choses, coupée à la profondeur 4 : le modèle des couples `(x, n)`, où `(y, n + 1)` est cause de `(x, n)` quand `R(x, y)`, n'a ni cycle ni cause de soi ; tout couple sous la coupe y a une cause ; toute suite de causes s'y projette sur une suite de choix pour `R`. Reste à la main : le modèle non coupé, où Pr vaut sans exception ; que (b) y donne une suite infinie ou s'y contredise ; un ensemble de choses infini. C'est là que le résultat se joue ; je le refais sans trouver de défaut.

## 8. Corrections demandées, au mot près

Les liens entre accents graves sont à écrire sans eux ; ils partent de `modules/m4/`.

- **C-1.** `resultats.md`, T51, statut. Remplacer la ligne par : « Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (f), (g), SOUS la clause M4-2 (a) de plus. Niveau : RC, modèle. »
- **C-2.** `resultats.md`, T58, statut. Remplacer « (c) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme ; » par : « (c) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme, SOUS la clause M4-2 (a) ; ». `resultats.md`, T50, statut. Remplacer « et TP pour Uniq » par « et TP, ou PdT, pour Uniq (T49 (f)) ».
- **C-3.** `resultats.md`, T54, statut. Remplacer la ligne par : « Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme, `G` compris ; SOUS la clause M4-2 (a) de plus là où `G` est remplacé par les prémisses de L7, et pour les équivalences, qui passent par L16 (c). Niveau : RC. »
- **C-4.** `hypotheses.md`, refus de Reg et Reg_i. Remplacer « s'il y a plusieurs nécessaires (T50 (b)) » par : « s'il y a plusieurs nécessaires (T50 (d)) ».
- **C-5.** `hypotheses.md`, Pht_i : remplacer « Aucune contradiction : T52 (c). » par « Aucune contradiction : T52 (a). ». `hypotheses.md`, Pt : remplacer « Aucune contradiction (T52 (c)). » par « Aucune contradiction (T52 (a)). ». `definitions.md`, D37 : remplacer « les deux ajouts sont possibles (T52 (c)) » par « les deux ajouts sont possibles (T52 (a)) ».
- **C-6.** `resultats.md`, T57. Après (g), ajouter la ligne : « (h) « `k` est un contingent de `r`, tout des autres contingents de `r`, dont un au moins existe », PdT, Uc et H2_d, les trois dans `r`, donnent `□¬G`. Miroir de (g). Personne ne la prend. » À la fin de la preuve : « (h) RC. Un autre contingent `c` est partie de `k`, donc `k → c` (PdT). Si `G`, H2_d donne à `c` une cause nécessaire ; par Uc, c'est `k`, qui est contingent. T3d. » Au statut, remplacer « (d) à (g) » par « (d) à (h) ». À la table : « | (h) | `{k, c} / ∅`, `c` partie de `k`, `k → c` | L'énoncé sur `k` : 𝔑. PdT : `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c`. Uc : le même, et `k → c`. H2_d : `{g, k, c} / {g}`, `c` partie de `k`, `g → k → c` | ».
- **C-7.** Suites de C-6. `resultats.md`, T59, ligne `G` : remplacer « pour T57 (f), (g), aucun trouvé » par « T57 (h) pour T57 (g) ; pour T57 (f), aucun trouvé ». Ligne `¬G`, routes : remplacer « T57 (e) ; T58 (d) » par « T57 (e), (h) ; T58 (d) ». `bilan.md`, « Miroirs non trouvés » : remplacer « T57 (f), (g) » par « T57 (f) ». `bilan.md`, « `G` seulement, à ce jour » : remplacer « l'existence de `k` » par « l'existence de `k` à l'ancien sens ». `bilan.md`, « Des deux côtés » : remplacer « Mo, Ptc, PdT ; » par « Mo, Ptc, PdT ; l'existence de `k` au sens de D36, vers `¬G` s'il est contingent et n'est pas seul ; ». `hypotheses.md`, « Existence de `k` » : remplacer « Routes vers `G` : T57 (f), (g). » par « Routes vers `G` : T57 (f), (g) ; vers `¬G` : T57 (h). ». `hypotheses.md`, table C, première puce « La même », vers `¬G` : ajouter « ; H2_d sous PdT, Uc et `k` contingent avec un autre contingent (T57 (h)) ».
- **C-8.** `hypotheses.md`, table C, équivalences vers `¬G`. À la fin de la puce, remplacer « ou sous Mo, PdT et un contingent. » par : « ou sous Mo, PdT et un contingent ; H3_F sous Has ; H3_C, ou H3_KC, sous Nec, Pn_i, Lim_C1 et Lim_C2 ; H3_L et Nht ensemble, sous Préc_f partout et Lim_C1 (C, KC), Lim_F1 (F), les deux (KV) ; H3_C, ou H3_KC, et Cnst ensemble, sous Lim_C1 et Lim_C2. »
- **C-9.** `hypotheses.md`, table C, dernière puce. Remplacer « Mo, PdT, TP et deux choses. T58 (d) n'est pas classée (R7). » par : « Mo, PdT, TP et deux choses ; Perm, PI_d, Us et HT0 (T58 (d)). ».
- **C-10.** `hypotheses.md`, tables A et B.
  - Après la table A, avant « **H3_L n'est donc pas neutre, sauf K.** », ajouter : « **Date des limites.** Sous M4-10 (b), les limites sont des hypothèses, et aucune n'était inscrite au commit a737f43. Les six lignes qui en nomment une (Prov ; H3_C, H3_F, H3_KV, H3_KC ; H3_C, H3_KC ; H3_C exercée partout ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; le tout de *tous* les contingents) ne remplissent la clause 1 de (r) que si ces limites appartiennent au sens des mots (M4-10 (a)). Sous (b), leur route est démontrée et leur camp se dit « à part ». »
  - Même endroit, remplacer « **H3_L n'est donc pas neutre, sauf K.** » par : « **Si les limites sont admises, H3_L n'est donc pas neutre, sauf K.** »
  - Après la table B, ajouter : « **Non inscrits avec leur refus au commit 693514f** : Cdep, Fdep et leurs négations ; H3_KC ; H3_C exercée partout ; « deux choses dans `r` » ; l'existence du tout de *tous* les contingents. Les routes qui les emploient sont démontrées ; à cette date, leur camp se dit « à part ». »
- **C-11.** `resultats.md`, en tête, suite sous (b). Remplacer « et `{Choisit(g, c)}`, sous Lim_C1, est une base de `E(g)` : qui choisit a une raison d'exister, donc H3_C, H3_F ou H3_KC, seule, donnerait `□¬G`, non H3_K. **À contrôler (R9).** » par : « et `{Choisit(g, c)}`, sous Lim_C1, `{Vise(g, c, c)}`, sous Lim_F1, sont des bases de `E(g)` : qui choisit ou vise a une raison d'exister. Donc H3_C ou H3_KC avec Lim_C1, H3_F avec Lim_F1, H3_KV avec les deux, donneraient `□¬G` sans autre prémisse. H3_K ne le donnerait pas : un être nécessaire pourrait ne connaître que lui-même ; sous Lim_K1, il ne pourrait connaître autre chose. »
- **C-12.** Mentions « à contrôler » à retirer, le contrôle étant fait.
  - `resultats.md` : en tête, la phrase « « À contrôler (R*n*) » : écrit, non encore contrôlé sous cette forme. » ; L16 (« **À contrôler (R4).** » et, au statut, « , à contrôler avec cette condition (R5) ») ; T50 (c) (« ; à contrôler, R9 ») ; T52 (c) et son statut (R3) ; T53, statut (la phrase « À contrôler sous leur forme présente … (R9). ») ; T55 (a) (« , après contrôle (R4), »), (f), (g), (i) et le statut ; T56, statut ; T57 (g) et le statut ; T59 (« Les modèles communs des deux premières positions restent à contrôler (R11). »).
  - `hypotheses.md` : en tête de la table des camps, remplacer la dernière phrase par « Le rôle de chaque limite est contrôlé, par retrait (`[recontrôle](tour2/verificateur-recontrole.md)`, partie 4). » ; lignes R1, R2, R8, R9 des tables A et B, écrire « MÉC » ; T51 (f), écrire « T51 (f), MÉC ; choix, à la main » ; Prov, « T53 (e), MÉC ; choix, à la main » ; `¬`Perm, « T58 (c), MÉC » ; négations, « MÉC » ; table C, retirer « **À contrôler (R7)**, comme les trois points suivants. ».
  - `definitions.md`, D32 : retirer « **À contrôler (R10).** ». `index.md` : retirer « (à contrôler, R3) ».
- **C-13.** États. `resultats.md`, en tête : remplacer « **le recontrôle du vérificateur reste à faire** » par « recontrôlé par le vérificateur le même jour (`[recontrôle](tour2/verificateur-recontrole.md)`) ». `index.md`, État : remplacer « ; le recontrôle du vérificateur reste à faire.** » par « et recontrôlées (`[recontrôle](tour2/verificateur-recontrole.md)`).** ». `bilan.md`, État : remplacer « **Le recontrôle du vérificateur vient ensuite : le module n'est pas clos.** » par « Recontrôle du vérificateur fait (`[recontrôle](tour2/verificateur-recontrole.md)`). **Le module n'est pas clos.** ».
- **C-14.** `bilan.md`, « Reste à contrôler ». Remplacer les trois puces par : « - Au-delà des classes finies du `[recontrôle](tour2/verificateur-recontrole.md)`, tout repose sur les preuves écrites. - Les choix successifs, et la validité des modèles infinis pour tout `n`, ne sont contrôlés qu'à la main. » `resultats.md`, « Contrôle mécanique » : à la place de « **que le vérificateur a à refaire** », écrire « refaits par le vérificateur (`[recontrôle](tour2/verificateur-recontrole.md)`) » ; et dans « Non éprouvé par script », ne garder que « (b_ens) à l'infini ; les choix successifs ; les suites infinies au-delà de leurs troncatures ».

C-1 à C-5 et C-8 à C-14 sont des corrections de texte, de statut ou de date. C-6 et C-7 ajoutent une route ; C-10 change ce que la table des camps dit de six lignes.

## 9. Scripts

Python 3.14.5, `python3 -I`, bibliothèque standard seule, hors du dépôt. Sources et sorties entières aux [annexes](../../../annexes/verifications.md).

| Script | Contrôles | Code | Mutants | Non tués | Code |
|---|---|---|---|---|---|
| `check_m4_rc.py` : pas non datés, limites, équivalences, tables, témoins finis | 195, 0 échec | 0 | 719 | 0 | 0 |
| `check_m4_rc_dated.py` : pas datés, restes de M3 | 59, 0 échec | 0 | 230 | 0 | 0 |
| `check_m4_rc_bases.py` : témoins infinis, T19 (a), clause M4-2, observation | 34, 0 échec | 0 | 52 | 0 | 0 |

Total : 288 contrôles, 1001 mutants. Chaque mutant tourne seul, sur son seul contrôle, et sort en 1. Aucun effectif nul. Scripts des deux premiers tours de M4 et de M3 relancés tels quels : 0 échec. Les mutants de M3 ont été relancés, tous tués ; ceux des scripts de M4 des deux premiers tours ne l'ont pas été.

**Échecs avant ces résultats.** Aucun ne touche un énoncé des notes.

1. `check_m4_rc.py`, premier lancement : 5 échecs sur 171. « Nec exclut un contingent » avait un effectif nul : récrit en incompatibilité. J'avais lu T57 (b) avec Pc dans `r` seul : attendu corrigé en Pc partout, comme le texte. Un témoin de T53 (f) viole aussi Lim_C2, que la route n'emploie pas : attendu élargi. Deux erreurs de lecture de modèles : script corrigé.
2. Même script, contrôles ajoutés : 1 échec sur 195. Au troisième modèle de T48, j'avais demandé Conn ; le texte dit seulement que les choses se touchent par des causes prises dans les deux sens : attendu corrigé.
3. Premier jeu de mutants : 7 sur 668 survivaient, faute d'une classe assez grande. Classe élargie pour ces contrôles.
4. `check_m4_rc_dated.py`, premier lancement : 1 échec sur 59, l'effectif nul de T45 (f), qui est une incompatibilité : l'effectif compte désormais les modèles parcourus.
5. Mes deux scripts lisaient d'abord KV dans deux situations différentes. D32 demande la même : scripts corrigés, contrôles et mutants relancés en entier.
6. `check_m4_rc_bases.py` : aucun échec au premier lancement ; trois contrôles ajoutés ensuite.

**Classes.** Non datées : trois choses et deux situations ; deux choses et trois situations ; deux et deux ; quatre et deux, sans cycle et toute cause existant, pour Plur et Fond. Cycles et causes hors de tout domaine permis ailleurs. Datée : deux choses, deux situations, deux blocs d'instants au plus par situation, trois dans `r` pour n3 et n8. `Vise(x, y, z)` est réduit à (`x`, `y`). Les parties sont lues dans `r` et prises dans la situation.

## 10. Ce qui n'est pas contrôlé

- **À la main seulement** : les choix successifs, partout où ils sont nommés ; la validité pour un nombre quelconque de choses ou de situations ; tout modèle infini au-delà de ses 6, 9 et 12 premiers termes ; (b_ens) à l'infini ; T19 (a) non coupé ; MC_v dans g1 ; une observation quelconque en R10 ; la clause 1 de la table des camps ; les statuts, les citations et les renvois.
- **Par construction** : sous M4-2 (b), le script pose que tout énoncé vrai à mot nouveau qui nomme deux choses donne une raison à celles que sa limite fait exister. Il vérifie la suite de cette lecture, non la lecture.
- Rien n'est prouvé au-delà de ces classes. « Aucun contre-modèle » n'est pas une preuve ; la preuve est au texte, refaite à la main.
