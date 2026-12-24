---
title: "Question de Dieu : M9, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, couts, comparaison, verification]
status: draft
updated: 2026-12-24
---

# M9, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M9 (commit 2e25d40), lu sans ouvrir les autres textes de ce tour. Un modèle montre qu'une position ne se contredit pas ; il n'accrédite rien de ce qu'elle tient. Un compte exact ne dit pas ce qu'il pèse. Verdicts : CONFIRMÉ ; INEXACT, avec ce qui sort ; NON CONTRÔLÉ, avec la raison. « Mécanique » renvoie aux [annexes](../../../annexes/verifications.md), section « M9, premier tour (2026-12-24) » ; « main » veut dire relu à la main seulement.

« Dans la borne » : au plus trois choses nommables, une chose de plus hors de tout domaine, trois situations ; la recherche y est exhaustive, par solveur. T, N, A, S, M : théiste, nécessitariste, naturaliste, sceptique, moraliste. Codes de réponse : `t` admise, `t′` tenue par conséquence, `n` niée, `n∧` conjonction niée, `s` suspendue, `é` écartée sans nier, `p` non prise, `v` vraie à vide ou par la thèse sur `G`.

Un manquement à l'aveugle, sans effet : une recherche de texte sur le dépôt entier a affiché les noms de deux fichiers de ce tour où figure la chaîne « (c′_tot) et ¬Sv ». Aucune ligne n'en a été affichée ni lue, et V-3 et V-12 étaient déjà établies.

## Synthèse

- **Cohérence** : chacune des cinq positions tenues a un modèle dans la borne, M8 compris, les deux branches du nécessitariste séparément, avec Savc comme avec Sav seul. Les positions P6 à P14 et P17 en ont un aussi. P15 et P16 : NON CONTRÔLÉ, hors du langage.
- **P9 a un modèle fini** (deux choses qui se causent l'une l'autre), tant qu'Acyc n'est pas prise (V-2).
- **Codage** : huit écarts entre la table et les fiches, qui touchent neuf réponses, dont quatre parmi les 90 de M8 (V-1). Corrigés, ils portent les totaux de 84, 80, 51, 61, 52 à 84, 76, 51, 61, 51 : le naturaliste et le moraliste deviennent ex aequo.
- **Comptes** : tous les nombres de C9-1 à C9-7 se retrouvent. Deux phrases qui les commentent sont inexactes (V-4, V-5), une troisième est démentie par la table elle-même (V-6).
- **C9-4** : aucune domination, classes réunies, sous toutes les conventions essayées au sens étroit de D73. Au sens large, le moraliste est dominé par le naturaliste sur l'épistémique seul (V-7).
- **Citations** : toutes celles de `couts.md` sont mot pour mot. Un renvoi au registre est faux (Sv, V-3) ; six citations du reste de M9 ne le sont pas à la lettre (V-9).
- **Pesée** : les ordres sont exacts. Refuser une règle ne donne jamais l'ordre inverse. Pvr n'est pas valide sans prémisse de plus ; en cas d'ex aequo entre `G` et `¬G`, elle donne une contradiction.

## 1. Cohérence des positions

Mécanique, sauf mention. Ensemble de chaque position : les énoncés que `premisses.md` lui fait admettre et nier. « Thèses de plus » : celles que sa fiche tient en M7 et M8 hors de la table. Témoins écrits « domaine de `r` / domaine de la seconde situation ». La liste du brouillon va de P1 à P17 ; P2 étant double, cela fait bien 18 positions.

| Position | Verdict | Énoncés | Remarque |
|---|---|---|---|
| P1, théiste | **modèle trouvé** | 50 ; 81 avec les thèses de plus | `{a, b} / {a}`, `a` cause et choisit `b` |
| P2-A, nécessitariste, Cnst | **modèle trouvé**, avec Savc | 37 ; 58 | `{a, b, c} / {b, c}`. Avec Sav sans Savc : modèle (38). Avec H2_d : aucun modèle, comme le veut T51 (c) |
| P2-B, nécessitariste, Cnst niée | **modèle trouvé**, avec Savc | 37 ; 58 | `{a, b} / {a}`. Avec Sav sans Savc : modèle (38) |
| P3, naturaliste | **modèle trouvé** | 8 ; 10 | `{b} / ∅` |
| P4, sceptique | **modèle trouvé**, avec `G` et avec `¬G` | 2 ; 2 | chacun des 62 énoncés encodés qu'il suspend est vrai dans un modèle et faux dans un autre |
| P5, moraliste | **modèle trouvé**, avec `G` et avec `¬G` | 8 ; 21 | |
| P6, P7 | **modèle trouvé** | 2 | |
| P8 | **modèles trouvés** | | les 62 énoncés encodés, chacun vrai dans un modèle et faux dans un autre. Un à un : non toutes leurs combinaisons |
| P9 | **modèle trouvé, fini** | 3 | `{a, b} / ∅`, `a` cause `b` et `b` cause `a`. Avec Acyc : aucun modèle dans la borne ; l'infini de T19 (b) devient alors nécessaire |
| P10 | **modèle trouvé** | 6 | oblige `G`. Reste cohérente si H3 et H4 sont fausses |
| P11 | **modèle trouvé** | 5 | oblige `¬G` |
| P12 | **modèle trouvé** | 2 | oblige `G` |
| P13, P14 | **modèle trouvé**, avec `G` et avec `¬G` | 2 | P14 aussi avec Exm |
| P15 | NON CONTRÔLÉ | | Lj_t est une règle sur nos jugements, hors du langage |
| P16 | NON CONTRÔLÉ | | Rj1 et Rj2 parlent de ce qui est « établi », hors du langage |
| P17 | **modèle trouvé**, avec Dme et avec Nmq, avec `G` et avec `¬G` | 3 | sous une lecture de `DoitE` qui reste en attente |

- Avec le codage corrigé (V-1), le nécessitariste garde un modèle dans les quatre cas.
- **Hors du contrôle**, dans toutes les lignes : Rj1, Np_r, Lj_n, Lj_t, les mots, l'évidence, la ligne 13, qui ne sont pas des énoncés du langage ; Com_i, Deb, Préc_f, HT0, passé, Perm, datés, qu'aucun membre n'admet ni ne nie ; (c′) ; KM au sens (b), si `SaitMal` est admis. Les choix successifs sont vrais dans toute structure finie : ces modèles n'en éprouvent rien.

## 2. Les treize conjonctions

Script : aucun modèle dans la borne, et chaque prémisse retirée en rend un.

| Conjonction | Résultat cité | Statut du résultat | Contrôle ici |
|---|---|---|---|
| X1 | L3, T7 | démontrés | main : le cadre l'impose par la forme de D2, rien n'est éprouvé |
| X2 | T19 (a) | démontré **sous hypothèse** : choix successifs | mécanique |
| X3 | T45 (a) | démontré ; choix successifs nommés à l'énoncé | mécanique pour la seule forme : « a commencé » y est un mot nu, sans D25. Je n'ai pas trouvé de contrôle antérieur par script du (a) : main |
| X4, X5, X6 | T69 (a), (c), (d) | démontré | mécanique |
| X7, X8, X9 | T85 (a), (f), (g) | démontré | mécanique |
| X10 | T104 (a) | démontré | mécanique |
| X11 | T105 (a) | démontré | mécanique |
| X12 | T98 (b) | démontré | mécanique |
| X13 | T65 (d) | démontré **sous les hypothèses de sa ligne** | mécanique |

Chacune est réfutée par le résultat cité. La colonne « Qui doit choisir » est conforme au registre pour X2 et X3 (relues). La liste est incomplète, et le brouillon le dit ; manquent par exemple T69 (b) et (e), T85 (b) à (e), T105 (b) et (c). Le compte « 6 contre 3 » est exact ; sa raison (« parce que les modules ont éprouvé plus d'énoncés sur… ») n'a pas de source : NON CONTRÔLÉ (V-11).

## 3. Codage des réponses

**Méthode.** Lignes M8 : les 18 bifurcations, 90 réponses, relues en entier contre les fiches ; 86 conformes. Hors M8 : 40 cellules tirées au sort sur 266 (graine 9), 2 écarts ; plus les 49 cellules, sur 356, dont la ligne de fiche citée ne nomme pas l'énoncé, relues une à une. Le script contrôle en outre si chaque réponse « tenue par conséquence » ou « vraie à vide » suit de la position, et si chaque réponse suspendue est ouverte. Le reste des cellules hors M8 : NON CONTRÔLÉ contre les fiches.

| N° | Réponse | Codée | Selon la fiche | Appui |
|---|---|---|---|---|
| a | A, Bn | non prise | vraie à vide, non comptée | [ph-naturaliste](../../../population/ph-naturaliste.md) l. 239 ; elle suit de `¬G` (mécanique) |
| b | A, O_T | vraie à vide | écartée sans nier, épistémique | même fiche l. 173, non l. 172. O_T ne suit pas de `¬G` ; O_D, oui (mécanique) |
| c | N, O_T | tenue par conséquence, deux classes | écartée sans nier, épistémique | [ph-necessitariste](../../../population/ph-necessitariste.md) l. 159 ; la l. 156, citée, parle d'O_D et de Lim_Tp. O_D ne donne pas O_T (mécanique) |
| d | N, Imm | niée | vraie à vide, non comptée ; seule Kall est niée | même fiche l. 237 ; le premier énoncé du groupe est Imm_C |
| e | T et N, Irr | conjonction niée | suspendue ; seule la conjonction d'Irr et de Rpr est niée | [ph-theiste](../../../population/ph-theiste.md) l. 238 et ph-necessitariste l. 230. Grt, Lib et PMM, de même forme, sont codées suspendues |
| f | N, Or_KC | niée | niée **si** Ag est établie : sous condition | ph-necessitariste l. 141 ; la l. 140, citée, nie Or_K et Or_F. Nier Or_KC sans condition donne Ag, qu'il suspend (mécanique) |
| g | N, Ag | suspendue, deux classes | suspendue, épistémique seul | même fiche l. 141 ; la l. 139, citée, parle de Sav, qu'il tient |
| h | M, HT0 | écartée, épistémique | position non prise, aucun type | [ph-moraliste](../../../population/ph-moraliste.md) l. 142 : elle nomme Nht, non HT0 ; « Sur le reste de M0 à M4 : position non prise » |

À signaler, sans correction demandée :

- A, H1 et H2_s sont codées écartées, comme la fiche les écrit ; elles sont vraies sous `¬G`, comme H3, H4, Cnst, ChV, codées vraies à vide. La règle n'est pas la même d'une ligne à l'autre.
- T, Bn « tenue par conséquence » ne suit pas de ses réponses de la table : elle demande O_Nd, qui n'y est pas.
- N, Kdep « tenue » : la fiche (l. 136) tient Kdep_e, qui suit de non-H3_K, Pr_c, Pc et Pn_i ; Kdep n'en suit pas.
- N, Vrc et Chv_r « par sa thèse sur `G` » : elles suivent de ses trois non-H3, non de `G`.

**Effet des huit corrections** (mécanique) :

| | T | N | A | S | M |
|---|---|---|---|---|---|
| Total, brouillon | 84 | 80 | 51 | 61 | 52 |
| Total, corrigé | 84 | 76 | 51 | 61 | 51 |
| Métaphysiques, corrigé | 30 | 20 | 3 | 0 | 1 |
| Épistémiques, corrigé | 54 | 56 | 48 | 61 | 50 |

Coûts communs : 12, Irr s'ajoutant. Coûts propres : T gagne O_T et Or_KC (métaphysiques), N perd Ag, M perd HT0. C9-4 et C9-5 ne changent pas. Ordres : Pes_M et Pes_E inchangés ; Pes_n met A et M ex aequo. Si H1 et H2_s du naturaliste passaient aussi « vraies à vide », A serait à 50, seul premier.

## 4. Table des coûts

| Contrôle | Verdict | Détail |
|---|---|---|
| Citations mot pour mot | CONFIRMÉ | 440 lignes, 435 segments, au gras près ; 5 lignes sans citation |
| Type écrit dans la cellule | CONFIRMÉ, avec réserve | aux lignes 83, 155, 156 et 158, l'extrait cité ne montre pas le type ; la cellule le porte |
| Type : une classe du protocole | CONFIRMÉ pour ce qui est compté | « aucun de plus, ou néant », « sous condition », « type non écrit » ne sont pas des classes ; elles ne sont pas comptées |
| Doublons | aucun | 9 citations servent sous deux types ; la cellule porte les deux |
| Registre | INEXACT pour Sv | [premisses](../premisses.md) l. 36 renvoie au registre l. 58, « (c′_tot) et ¬Sv » ; Sv est l. 63. Écarts de forme, sans effet : Deb, Lim, Eb_D, Eb_A, Eb_O, Or_KC, H1, Pem renvoient à une ligne de famille |
| Ligne 193, SG chez N | INEXACT | « aucun coût propre à cet énoncé dans la cellule, qui parle d'un autre » : la même cellule écrit « Dép_F et SG : aucun en plus de `G` » (V-8) |

Une même cellule de fiche sert plusieurs bifurcations : 7 cellules chez T, 7 chez N, 17 chez A, 15 chez S, 12 chez M. La plus chargée : ph-moraliste l. 142, sept bifurcations. C'est ce que mesure la convention « chaque ligne une seule fois ».

## 5. Résultats C9-1 à C9-8

| Cible | Verdict | Remarque |
|---|---|---|
| C9-1 | CONFIRMÉ, sous le codage du brouillon | « 44 bifurcations où les cinq ont une ligne et un type écrit » n'est vrai que si « aucun de plus, ou néant » vaut un type. À la lettre : 32, avec les totaux 41, 40, 29, 31, 33, et « sans type » 10, 10, 20, 12, 1 (V-4) |
| Phrase « de 51 à 58 » | INEXACT | les vraies à vide seules portent A à 56 ; les « déjà comptées » seules, à 53 ; les deux, à 58 (V-5) |
| C9-2 | CONFIRMÉ : 11, et 25 au sens large | 12 après correction du codage |
| C9-3 | CONFIRMÉ : 36 coûts propres | 12 seulement là où les quatre autres ont une ligne typée |
| C9-4 | CONFIRMÉ au sens étroit, sous sept conventions | au sens large de D73, sur les bifurcations renseignées des deux côtés ou sur les 44, M est dominé par A sur l'épistémique seul. Si « renseigné » exige une classe : M dominé par S, classes réunies, et par les quatre autres sur l'épistémique seul (V-7) |
| C9-5 | CONFIRMÉ : six relations | « par construction » est démenti par la table (V-6) |
| C9-6 | CONFIRMÉ | |
| C9-7 | CONFIRMÉ | T et N gardent les deux plus longs totaux quel que soit le module retiré, des neuf |
| C9-8 | CONFIRMÉ : citations exactes | |

**Ce qui dépend de la convention.** L'ordre de A, S et M : des cinq conventions de C9-7, trois mettent A premier (travail, avec l'existentiel, sur les 44) ; deux mettent M premier (avec le vrai à vide et le déjà compté, 52 contre 58 ; chaque ligne une seule fois, 31 contre 39 pour A et S). Les 44 communes. La domination de M sur l'épistémique seul. **Ce qui n'en dépend pas**, parmi celles essayées : T et N ont les deux plus longs totaux ; aucune domination de T, N, A ou S classes réunies.

Par bifurcation typée, le nombre de coûts est de 1,31 (T), 1,27 (N), 1,02 (A), 1,00 (S), 1,02 (M).

## 6. Règles de pesée

| Règle | Ordre écrit | Camp écrit | Refus |
|---|---|---|---|
| Pes_0 | aucun : exact | exact | ouvre la recherche d'une mesure ; n'en donne aucune |
| Pes_n | exact | « contre `G` » : tient sous toutes les conventions | plus de total, aucun ordre |
| Pes_M | exact | exact | ôte l'avantage de S et M ; aucun ordre |
| Pes_E | exact | « contre qui suspend, le sceptique d'abord » : exact sur les 44 ; sur les 77, démenti en partie, M, qui suspend `G`, est deuxième (51) | aucun ordre |
| Pes_L | aucun : exact | aucun trouvé | aucun ordre |
| Pes_X | exact | exact ; l'existentiel seul : T et A 6, N et S 7, M 8 | garde la contrainte 3 ; aucun ordre |
| Pes_A | exact | exact | aucun ordre |
| Pes_Q | exact | exact | aucun ordre |
| Pes_d | exact : rien, classes réunies ; six relations sur la métaphysique seule | exact | aucun ordre |

- **Refuser une règle n'est pas adopter la règle inverse.** Chaque refus ôte à un camp l'avantage que la règle lui donnait, sans le donner à l'autre. Le brouillon ne donne pas l'ordre du refus et ne le dit pas (V-10).
- Pes_Q n'est l'inverse exact de Pes_A que si l'on compte les bifurcations sans ligne : 26 T, 35 N, 52 A, 68 M, 73 S. Sans elles, A et M s'échangent. Le brouillon a raison de signaler les 25 lignes manquantes du moraliste.
- Compte sur ces tables : cinq règles défavorables à `G` (Pes_n, Pes_X, Pes_M, Pes_A et, un peu, Pes_E), une favorable (Pes_Q). Le brouillon le dit.
- « 57 fois », « 7 coûts, contre 1 et 1 », « il en prend 9 » : exacts.

**Pvr.** Forme : pour toute position `p` de la liste, si `p` est la moins coûteuse, alors `p` est vraie. Le passage de « `p` est la moins coûteuse » à « `p` est vraie » est valide avec Pvr, non valide sans elle : rien dans le cadre ne relie un compte de coûts à une valeur de vérité. Trois points de forme.

- « La moins coûteuse » demande une seule première. En cas d'ex aequo entre positions incompatibles, Pvr les rend toutes vraies : contradiction. C'est le cas de l'existentiel seul (T et A : `G` et `¬G`).
- Une première qui suspend `G` (S sous Pes_M et Pes_A) ne donne rien sur `G`.
- La conclusion change avec la règle et la convention jointes : `¬G` sous Pes_n sur les 77, `G` sous Pes_Q, rien sous Pes_M. Deux règles de pesée admises ensemble avec Pvr peuvent se contredire.

## 7. Symétrie

Écarts dits, non jugés. Camp d'une bifurcation : celui que le registre donne à son premier énoncé (main).

| Mesure | `G` | `¬G` | Autre |
|---|---|---|---|
| Bifurcations, hors `G` elle-même | 13 | 24 | les deux camps 24 ; aucun camp dit 15 |
| Positions sans tenant | 3 (P6, P10, P12) | 3 (P7, P9, P11) | 6 sans camp seul (P8, P13 à P17) |
| Conjonctions qui atteignent la thèse | 6 | 3 | 4 |
| Membres | 2 | 1 | 2 suspendent |
| Charges imputées par autrui | 8 contre T et N | 5 contre A | 7 contre S et M ; 4 sans membre unique |
| dont retirées | 1 | 1 | 0 |

| Lignes de fiche | T | N | A | S | M |
|---|---|---|---|---|---|
| Laissées de côté, selon le brouillon | 140 | 127 | 153 | 119 | 47 |
| Laissées de côté, recompte | 147 sur 213 | 136 sur 203 | 153 sur 209 | 120 sur 172 | 48 sur 80 |
| dont portent un mot de type | 66 | 67 | 78 | 61 | 37 |
| dont portent « métaphysique » | 19 | 15 | 19 | 2 | 3 |

- La cause de l'écart entre les deux comptes n'est pas trouvée : NON CONTRÔLÉ (V-13).
- Les 24 énoncés qui servent `¬G` contre 13 pour `G` : T en nie 10 et N 13. Une bifurcation de cette sorte est surtout une occasion de coût pour qui tient `G`. Dans l'autre sens, A nie 3 des 13.
- Charges imputées et non reconnues : aucune ligne trouvée, dans la fiche visée, qui reconnaisse telle quelle une charge que la table dit imputée ; recherche par mots seulement, le reste NON CONTRÔLÉ. Seul le moraliste a ses quatre réponses écrites (sa fiche, l. 107 à 110) ; les autres ont encore une demande de charge ouverte : T 3, N 2, A 3, S 2.
- Test des définitions D69 à D74 : aucune ne contient `G` ni `¬G`, et permuter les deux ne change pas leur texte (main). Ce sont les conventions de comptage, non les définitions, qui déplacent un camp : « déjà compté » et « vrai à vide » ôtent 7 coûts à A, 1 à T, 1 à N.

## 8. Ce qui est de la main du formalisateur

| Point | Contrôle |
|---|---|
| Choix et groupement des bifurcations | le grouper change le compte : Imm, O_T, Irr, Or_KC et Ag réunissent des énoncés auxquels un même membre répond différemment ; Bn et HT0 aussi. Les huit écarts de codage portent tous sur une bifurcation groupée |
| Critère de sélection des positions | symétrique par le compte (3 et 3) ; son choix ne se contrôle pas |
| Colonne « État » des charges | conforme sur les lignes relues : N suspend H4_V (l. 154) ; A et S suspendent Pr_c ; T et N nient Pr et tiennent Pr_c ; un aveu contre lui-même chez N (l. 29). Le reste : NON CONTRÔLÉ |
| Colonne « Qui doit choisir » | conforme sur X2 et X3 ; ailleurs, elle se lit sur les prémisses |
| Explication de C9-3 | exacte : 24 des 36 coûts propres tiennent à une ligne absente ou sans type chez un autre |
| Explication de C9-5 | INEXACTE : V-6 |
| Explication de C9-7 | l'ordre des réponses (49, 38, 12, 4, 9) suit en gros celui des totaux ; mais S, qui répond le moins, a plus de coûts qu'A et M. « En partie » est juste |
| Manque à la liste de cette section | l'explication des « 6 contre 3 », et « la convention « métaphysique seul » sert donc qui suspend » |
| Sœur de Sv, « aucune trouvée » | INEXACT : le registre l. 58 inscrit « (c′_tot) et ¬Sv », qui sert `G` par L6, et [m2/premisses](../../m2/premisses.md) l. 56 écrit que (c′_tot) sert `G` et Sv `¬G`. Sœur de camp, non miroir de forme (V-12) |

## Corrections demandées au mot près

Lignes du commit 2e25d40. **Majeures** : V-1 à V-3, V-6, V-7. Moyennes : V-4, V-5, V-10, V-12. Mineures : V-8, V-9, V-11, V-13.

| N° | Fichier, ligne | Ancien texte | Nouveau texte |
|---|---|---|---|
| V-1 a | `couts.md`, 334 ; `premisses.md`, 107 | « position non prise \| épistémique » ; `p` | « vraie à vide ou par sa thèse sur `G` \| aucun de plus, ou néant » ; `v` |
| V-1 b | `couts.md`, 294 ; `premisses.md`, 71 | « vraie à vide ou par sa thèse sur `G` \| aucun de plus, ou néant », l. 172 ; `v` | « écartée sans nier \| épistémique », citation de la l. 173 ; `é` |
| V-1 c | `couts.md`, 189 et 190 ; `premisses.md`, 71 | « tenue par conséquence », deux lignes, l. 156 ; `t′` | une ligne : « écartée sans nier \| épistémique », citation de la l. 159 ; `é` |
| V-1 d | `couts.md`, 240 ; `premisses.md`, 106 | « niée \| épistémique » ; `n` | « vraie à vide ou par sa thèse sur `G` \| aucun de plus, ou néant », remarque « Kall, du même groupe, est niée » ; `v` |
| V-1 e | `couts.md`, 124, 125, 234, 235 ; `premisses.md`, 103 | « conjonction niée » ; `n∧`, deux fois | « suspendue », remarque « la conjonction d'Irr et de Rpr est niée » ; `s`, deux fois |
| V-1 f | `couts.md`, 175 ; `premisses.md`, 59 | « niée \| métaphysique », l. 140 ; `n` | « suspendue \| métaphysique, sous condition », citation de la l. 141, remarque « niée si Ag est établie » ; `s` |
| V-1 g | `couts.md`, 173 et 174 | « suspendue », deux lignes, l. 139 | une ligne : « suspendue \| épistémique », citation de la l. 141 |
| V-1 h | `couts.md`, 444 ; `premisses.md`, 53 | « écartée sans nier \| épistémique » ; `é` | « position non prise \| type non écrit » ; `p` |
| V-1 | `premisses.md`, 135 à 140 ; `resultats.md`, `hypotheses.md`, `bilan.md` | listes et comptes tirés de ces codes | à refaire ; valeurs attendues au point 3 ci-dessus |
| V-2 | `premisses.md`, 151 | « un modèle, infini donc hors de la borne : T19 (b) » | « modèle fini dans la borne si Acyc n'est pas prise (deux choses qui se causent l'une l'autre) ; avec Acyc, modèle infini : T19 (b) » |
| V-2 | `premisses.md`, 135 à 140 | « **NON CONTRÔLÉ** », pour M8 | « modèle trouvé par script, M8 compris, dans la borne : [premier tour](tour1/verificateur.md), partie 1 » |
| V-2 | `premisses.md`, 150, 152, 155, 156, 159 | « **NON CONTRÔLÉ** » | « modèle trouvé dans la borne : [premier tour](tour1/verificateur.md), partie 1 » ; à la l. 159, garder « dépend du terme `DoitE`, en attente » |
| V-2 | `bilan.md`, 49 | « **La cohérence de P9, P10, P13 à P17**, et de P8 hors de `G`. Pour P9 le modèle est infini, hors de la borne. » | « **La cohérence de P15 et de P16**, hors du langage ; et, pour P8, toutes les combinaisons des énoncés suspendus. » |
| V-3 | `premisses.md`, 36 | « l. 58 » (registre) | « l. 63 » |
| V-4 | `resultats.md`, 22 | « où les cinq ont une ligne et un type écrit » | « où les cinq ont une ligne, et un type écrit ou la mention « aucun de plus, ou néant » ; 32 seulement si l'on exige une classe de la contrainte 3 » |
| V-5 | `resultats.md`, 25 | « Comptées, elles portent son total de 51 à 58. » | « Comptées, elles portent son total de 51 à 56 ; avec ce qui est « déjà compté », à 58. » |
| V-6 | `resultats.md`, 74 | « Qui suspend n'admet rien : il n'a pas de coût métaphysique **par construction**. » | « Qui suspend n'admet rien : il a rarement un coût métaphysique. Ce n'est pas une règle : les fiches en écrivent huit pour une réponse suspendue ou écartée, quatre chez le théiste (Com_i, Deb, Préc_f, Pt) et quatre chez le nécessitariste (Ag, Cnst, Gar, Sds). » Si V-1 g est prise : sept, et trois sans Ag |
| V-6 | `hypotheses.md`, 42 | « suspendre tout devient le meilleur choix par construction (C9-5) » | « suspendre tout devient le meilleur choix sur ces tables (C9-5) » |
| V-7 | `resultats.md`, 68 | « Chacune paie au moins un coût que chaque autre ne paie pas. » | ajouter : « Ce résultat tient au sens étroit de D73. Au sens large, sur les bifurcations renseignées des deux côtés, le moraliste est dominé par le naturaliste sur l'épistémique seul. » |
| V-8 | `couts.md`, 193 | « aucun coût propre à cet énoncé dans la cellule, qui parle d'un autre » | « Dép_F et SG : aucun en plus de `G` » |
| V-9 | `index.md`, 25 ; `premisses.md`, 117 | « Ce que chaque cas donne à vivre » … l. 64 | même titre, l. 62 |
| V-9 | `premisses.md`, 67 | « « coût d'expression » » | « « Coût : d'expression » » |
| V-9 | `premisses.md`, 148 | « « Charge entière (contrainte 7) » » | « « Charge entière (contrainte 7 du protocole) » », ou la coupe marquée […] |
| V-9 | `premisses.md`, 110 ; `resultats.md`, 74 | « plus attendu si » ; « métaphysique seul », entre guillemets près d'un lien | sans guillemets : ce ne sont pas des extraits de la ligne liée |
| V-10 | `hypotheses.md`, 52 | « contre qui suspend, le sceptique d'abord » | « contre le sceptique ; le moraliste, qui suspend aussi, est deuxième sur les 77 et dernier ex aequo sur les 44 » |
| V-10 | `hypotheses.md`, partie « Ce que l'ensemble montre » | (rien) | ajouter : « Refuser une règle ne donne aucun ordre, pas même l'ordre inverse : le refus ôte un avantage, il n'en crée pas. » |
| V-10 | `hypotheses.md`, Pvr | « Seul, aucun. » | ajouter : « Elle suppose une seule première : à égalité entre positions incompatibles, elle donne une contradiction. » |
| V-11 | `premisses.md`, 181 | « parce que les modules ont éprouvé plus d'énoncés sur ce que serait un être nécessaire que sur ce que serait le monde sans lui » | « ; la raison n'en a pas été cherchée » |
| V-12 | `resultats.md`, 126 | « aucune sœur inscrite de Sv trouvée par ce brouillon : NON CONTRÔLÉ » | « (c′_tot) et ¬Sv, L6 (registre, l. 58) : sœur de camp, non de forme » |
| V-13 | `bilan.md`, 39 | « 140 théiste, 127 nécessitariste, 153 naturaliste, 119 sceptique, 47 moraliste » | dire la règle de ce compte ; mon recompte donne 147, 136, 153, 120, 48 |

## Attentes démenties

- J'attendais que chaque réponse « tenue par conséquence » suive de la position et que chaque réponse suspendue reste ouverte, O_T du naturaliste mis à part. Neuf autres écarts sont sortis ; un vient de mon encodage (Acyc et (b) s'y confondent sur le fini), les autres sont dans la partie 3.
- J'attendais que les nombres de C9-1 se retrouvent tels quels : les 44 communes demandent une définition que le brouillon n'écrit pas.
- J'attendais plus de bifurcations qui servent `G` que `¬G` : c'est l'inverse, 13 contre 24.
- J'attendais que le sens de D73 ne change rien à C9-4 : il change l'épistémique seul, et, si « renseigné » est pris à la lettre, les classes réunies.
- J'attendais que toute réponse « vraie par sa thèse sur `G` » en suive : Vrc et Chv_r du nécessitariste n'en suivent pas.
- Coûts métaphysiques d'une suspension : premier compte faux, le mien comptait les lignes sous condition.
- Confirmées : 2 à 5 écarts attendus dans l'échantillon hors M8, 2 trouvés ; les modèles de P1 à P5, P10 à P14 et P17 ; le modèle fini de P9 ; les conjonctions, toutes sans modèle et toutes sans prémisse superflue.

Mutants : 94 fautes introduites, **94 tuées** à la fin (comptes 26, citations 24, positions 26, codage, recompte et symétrie 16, suspensions 2). Aux premiers passages, un survivant aux citations et cinq mutants mal écrits ; le détail et tous les codes de retour sont en annexe.

## Ce qui n'est pas contrôlé

- P15 et P16 ; les énoncés datés, (c′), les règles et les mots, dans les modèles ; les choix successifs ; tout ce qui dépasse la borne.
- Les cellules de réponse hors M8 qui ne sont ni dans l'échantillon ni parmi les 49 relues.
- T45 (a) avec sa définition datée ; X1, contrôlée à la main.
- La reconnaissance, dans les fiches, des charges imputées, au-delà d'une recherche par mots ; une partie de la colonne « État ».
- La raison des « 6 contre 3 » ; la cause de l'écart sur les lignes laissées de côté.
- La colonne « Coût du refus » de `premisses.md` : l'existence des lignes est contrôlée, non que le mot de type porte sur le refus.
- Le type que chaque fiche donne : il est relevé, non jugé.
