---
title: "Question de Dieu : M5, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, verification]
status: draft
updated: 2026-12-24
---

# M5, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M5 (commit 8494a0a), lu à l'aveugle des autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE ; SOUS RÉSERVE, avec ce qui manque ; INVALIDE, avec un contre-modèle ; NON CONTRÔLÉ PAR SCRIPT, avec la raison. « Mécanique » renvoie aux [annexes](../../../annexes/verifications.md), section « M5, premier tour (2026-12-24) » ; « main » veut dire refait à la main seulement.

Notation des modèles : celle des [résultats](../resultats.md). « Le lot » désigne Pr_c et Pc partout, Pn_i.

## Synthèse

- **Les routes tiennent.** T60, T62, T65, T67, T68, T69, T70 : aucun contre-modèle, et chaque prémisse retirée fait tomber la route. Les points laissés ouverts par le formalisateur (T66 (g), T66 (h) par Nht et Pt, T67 (c) vers GP_K, T63 (b) pour F, L17, L18, T64, T70) sont couverts par script, hors ce qui est dit à la fin.
- **Un contre-modèle, selon la lecture d'une hypothèse de M4** : T66 (g) par Has. Lue avec la convention du module, Has laisse viser en produisant une chose absente, et la route tombe.
- **Quatre preuves ou phrases à corriger** : L17 (b) pour D43, L18 (a) pour D41, T63 (b) pour F, la conséquence de T61.
- **Une prémisse superflue** : E1, dans T70 (d) vers `¬G`.
- **Vide** : les deux affirmations du formalisateur sont exactes. Aucune route n'est circulaire par une seule prémisse. Une seule, T66 (c), a *toutes* ses prémisses rendues vraies par sa conclusion.
- **Sœurs** : T65 (c) en a une, Bdep et Bsc, vers `¬G`, et sans prémisse vraie à vide. Deux points ouverts du [bilan](../bilan.md) sont ainsi réglés, et un troisième en partie.
- **La table des camps est incomplète** : « aucun trouvé » est faux pour O_T, Cb, Cm, Tdep, Lim_BM et Lim_Be ; Fnd, O_F, Cb et Cm servent les deux camps.

## Lemmes

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction | Contrôle |
|---|---|---|---|---|
| L17 (a) | VALIDE | | | mécanique : 22 énoncés anciens, 6 000 structures ; main pour le cas général |
| L17 (b) | SOUS RÉSERVE | La preuve étend par des extensions vides « de D28 à D43 ». Sous Red_E, ou sous Priv, avec E1, l'extension vide n'est pas permise : une chose existe, donc est bonne, ou bonne ou mauvaise. L'énoncé reste vrai : D43 donne des définitions explicites, qui fixent l'extension. | n° 1 | mécanique pour l'échec ; main pour la réparation |
| L18 (a) | SOUS RÉSERVE | « Leurs définitions, symétriques en `Bon` et `Mauvais` » : D41 et D43 ne le sont pas. Si l'échange n'est pas fait aussi dans D41, l'énoncé transporté change de valeur dans 1 436 des 6 000 structures. Fait partout, il passe. | n° 2 | mécanique |
| L18 (b) | VALIDE | La lecture « obligation » nomme un mot pour `Bon` et un pour `Tient`, aucun pour `Mauvais`. | n° 3 | NON CONTRÔLÉ PAR SCRIPT : schéma sur des prédicats quelconques ; main |

## Résultats

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction | Contrôle |
|---|---|---|---|---|
| T60 (a) à (d) | VALIDE | (d) : les seules implications d'une lecture à une autre sont O_T vers O_F et O_T vers O_D. | | mécanique |
| T61 (a), (b) | VALIDE | | | mécanique ; `Δ` quelconque, main |
| T61, conséquence | INVALIDE à la lettre | « Si `Δ` exclut que rien existe » : il suffit que rien n'existe **dans `r`**. `∅ / {a}` : une chose existe, ailleurs, et Exb est fausse sous toute extension. | n° 4 | mécanique |
| T62 (a) à (d) | VALIDE | Contrôlé pour les cinq lectures, non pour V seule. | | mécanique |
| T63 (a), (c), (d) | VALIDE | | | mécanique |
| T63 (b), S | VALIDE | Sans Lim_Tk, tombe. | | mécanique |
| T63 (b), F | SOUS RÉSERVE | « Bon_F entraîne Pers_F » vaut d'un être nécessaire. Pour une chose quelconque, D41 ne dit pas qu'elle existe là où elle vise, et D32 le demande. Contre-modèle : modèle 2, `Vise(a, a, a)` et `Bon(a)` dans `s2`, où `a` n'existe pas. | n° 5 | mécanique |
| T64 (a) à (d) | VALIDE | (d), pour F : « `Bon` vraie de tout » doit couvrir les choses absentes ; vraie des seules choses qui existent, le « seulement si » tombe. | n° 6 | mécanique ; `Δ` quelconque, main |
| T65 (a), (b) | VALIDE | | | mécanique |
| T65 (c) | VALIDE | Pr_c et Pc : « partout » est exact, « dans `r` » ne suffit pas. | | mécanique ; le témoin en chaîne, main |
| T66 (a) à (f′) | VALIDE | | | mécanique |
| T66 (g), Has | SOUS RÉSERVE | Voir « Le contre-modèle de T66 (g) ». | n° 7 | mécanique |
| T66 (g), Fdep ; Nht et Pt ; Nht, Préc_f et Lim_F1c | VALIDE | | | mécanique |
| T66 (h), Kdep ; Nht et Pt | VALIDE | | | mécanique |
| T67 (a), (b) | VALIDE | | | mécanique ; choix successifs et chaînes, main |
| T67 (c), (d), (e), (g) | VALIDE | Dans (g), `G` est bien superflue pour H4_V. | | mécanique |
| T67 (f) | VALIDE | H2_s seule ne donne pas GN_I ; H2_u le donne, et H2_s avec Uniq aussi. | n° 8 | mécanique |
| T68 (a) à (c) | VALIDE | Deux exclusions de plus : voir « Cohérence ». | n° 9 | mécanique |
| T69 (a) à (d) | VALIDE | (b) n'a pas de témoins écrits. | n° 10 | mécanique |
| T70 (a), (b), (c), (e) | VALIDE | | | mécanique |
| T70 (d) | VALIDE ; une prémisse superflue | Vers `¬G`, E1 ne sert pas : si `G`, un être nécessaire existe dans `r`, il a une valeur par Priv, et la suite est celle de T66 (a). Vers `G`, E1 est nécessaire. | n° 11 | mécanique |
| M5-7 (b) | VALIDE | « Fini » lu « contingent », T65 (a) ne donne qu'un inévitable ; `G` demande Pn_i, Pc partout et (b_L4), chacune nécessaire. | | mécanique |

**Prémisses retirées ou affaiblies.** Hors T70 (d), chaque retrait fait tomber sa route, E1 tenue vraie ou non. Chaque prémisse écrite « partout » et essayée « dans `r` » fait tomber la route aussi : aucune portée n'est trop forte. Tous les témoins et modèles communs finis des tables sont exacts.

### Le contre-modèle de T66 (g)

Les [définitions](../definitions.md) gardent la convention de M4 : « `∃x`, `∀x` portent sur ce qui existe dans la situation considérée ; un énoncé atomique peut être vrai d'une chose absente ». Has dit : « rien n'a de dessein ». Lue ainsi, elle ne parle que des choses qui existent.

**Contre-modèle** : modèle 1, `Bon(a)`, `Vise(a, u, a)`, `u` hors de tout domaine. `a` est nécessaire, donc `G`. `a` vise, et ce qu'il vise est bon, donc H4_F. Aucune chose *qui existe* n'a de dessein : `u` n'existe pas. Has est vraie, et `G` aussi.

Trois réparations, chacune suffisante : lire Has « `Vise` n'est vrai de rien » ; ajouter Lim_F1c ; ajouter « la chose produite existe ». La première est la plus légère, et c'est ainsi que la route est VALIDE. Le point touche aussi T54 (d) et T55 de M4, qui emploient Has de la même façon : à signaler, je ne les ai pas refaits ici.

## Vide

**Première affirmation : exacte.** Toute route de T66 a au moins une prémisse que `¬G` rend vraie. **Seconde affirmation : exacte.** Aucune prémisse de T65 (a), (b), (c) n'est rendue vraie par `G`.

« Informative » : chaque prémisse a un modèle avec `G`, et la liste privée d'une quelconque de ses prémisses en a un aussi. « Circulaire » : une prémisse, à elle seule, contient la conclusion.

| Route | Rendues vraies par `¬G` | Non rendues vraies par `¬G` | Verdict |
|---|---|---|---|
| T66 (a) | Dép, O_D | Exv | informative |
| T66 (b) | Dép, Var_d | Exv, O_N | informative |
| **T66 (c)** | **H4_S, O_D** | **aucune** | informative prémisse par prémisse ; la paire *équivaut* à `¬G` |
| T66 (c′) | non-H4_S, Dép | Exb | informative |
| T66 (d) | H4_I, H2_s | Cm | informative |
| T66 (d′) | non-H4_P, H2_s | Cb | informative |
| T66 (e) | H4_V | Bdep | informative |
| T66 (e′) | non-H4_V | Bsc | informative |
| T66 (f) | H4_P, Nht | Préc_f | informative |
| T66 (f′) | non-H4_I, Nht | Préc_f | informative |
| T66 (g), Has | H4_F | Has | informative |
| T66 (g), Fdep | H4_F | Fdep | informative |
| T66 (g), Nht, Pt | H4_F, Nht | Pt | informative |
| T66 (g), Nht, Préc_f | H4_F, Nht | Préc_f, Lim_F1c | informative |
| T66 (h), Kdep | H4_S | Lim_Tk, Kdep | informative |
| T66 (h), Nht, Pt | H4_S, Nht | Lim_Tk, Pt | informative |
| T65 (a), (b), (c) | sans objet : aucune par `G` | toutes | informative |

T66 (c) n'est donc pas une faute, mais elle n'apprend rien à qui doute de `G` : tenir ses deux prémisses, c'est tenir `¬G`, ni plus ni moins (n° 12).

**Une part du déséquilibre vient de la forme des énoncés.** Dép est écrite « s'il existe un être nécessaire, … » ; Fnd n'a pas de condition.

- Avec la condition symétrique, « si `¬G`, toute chose qui a une valeur la tient d'une chose qui existe », Exv et O_F donnent encore `G`, et `G` rend cette Fnd conditionnelle vraie. C'est une route vers `G` dont une prémisse est entraînée par `G`.
- Sans sa condition, Dép et Exv donnent `G`.

## Sœurs

Substitution essayée : « nécessaire » et « fini », `G` et `¬G`, échangés. **Obstacle commun** : par D2, un être nécessaire est sans cause et existe dans `r` ; aucune définition ne rend une chose finie causée, ni dans le temps, ni présente dans `r`. La substitution demande donc E1 et, quand la route emploie la cause ou le temps, une prémisse de plus. Toutes les lignes qui suivent sont VALIDES et ont un modèle commun ; chaque prémisse est nécessaire (mécanique).

**T65 (c) a une sœur.** Bdep et Bsc, dans `r`, donnent `¬G`. Preuve : si `g` est nécessaire, il existe dans `r` sans cause (D2) ; il y est bon (Bsc) ; il a donc une cause (Bdep). Contradiction.

- Modèle commun : `{a} / ∅`, `u → a`. Témoins : sans Bdep, modèle 1, `Bon(a)` ; sans Bsc, modèle 1.
- Aucune des deux n'est rendue vraie par `¬G`. C'est la route « vers `¬G` sans prémisse vraie à vide » que le bilan demande.
- Son prix : ensemble, elles donnent « toute chose de `r` a une cause », donc Pr dans `r`. Avec E1, Pc et (b), elles n'ont pas de modèle ; sans Pc, ou sans (b), elles en ont un.
- Par la négation, la sœur est du même côté : `¬`Bsc et le lot donnent `G`.

| Route | Route de l'autre côté | Remarque |
|---|---|---|
| T66 (g), Has | E1, « toute chose finie est Bon_F », Has : `G` | sœur exacte, à E1 près ; Has lue comme plus haut |
| T66 (g), Fdep | E1, « toute chose finie est Bon_F », Lim_F1e, « rien de ce qui a une cause ne vise », « toute chose finie a une cause » : `G` | Fdep telle quelle n'y donne rien ; il faut son inverse, et une prémisse sur les choses finies |
| T66 (g), Fdep | `¬`Fdep et le lot : GP_F, donc `G` | par la négation ; déjà en M4 (T53 (f)), avec Lim_F1e ; ici Fdep parle de ce qui existe |
| T66 (g), Nht et Pt | E1, « toute chose finie est Bon_F », Lim_F1e, « toute chose finie est dans le temps », « rien de ce qui est dans le temps ne connaît ni ne vise » : `G` | Pt telle quelle n'y sert pas : il faut son inverse |
| T66 (h), Kdep | E1, « toute chose finie est Bon_S », Lim_Tk, « rien de ce qui a une cause ne connaît », « toute chose finie a une cause » : `G` | comme pour Fdep |
| T66 (h), Kdep | `¬`Kdep et le lot : GP_K, donc `G` | par la négation ; M4 (T53 (f)) |
| T66 (h), Nht et Pt | E1, « toute chose finie est Bon_S », Lim_Tk, « toute chose finie est dans le temps », « rien de ce qui est dans le temps ne connaît ni ne vise » : `G` | comme plus haut |
| T66 (c) | E1, « toute chose finie est Bon_S », O_F : `G` | sœur exacte, à E1 près |

**Par non-H4_F** : non-H4_F, H3_F et « tout ce qui est visé est bon » donnent `¬G`. Un être nécessaire viserait (H3_F), et tout ce qu'il vise serait bon. La troisième prémisse n'est pas inscrite.

## Camps

### Clause 1, à la main

Lues au commit 6de0cca, avec leur refus : Pr_c, Pc, Pn_i, (b), Nec ([M0](../../m0/hypotheses.md)) ; H2_s, H2_d, H2_u ([M2](../../m2/hypotheses.md)) ; Nht, Préc_f, « un contingent existe » ([M3](../../m3/hypotheses.md)) ; Cnst, Cnst_i, Has, Fdep, Kdep, Pt, Lim_F1c, H3_L ([M4](../../m4/hypotheses.md)). Les routes de la table A satisfont donc la clause 1. Réserve sur trois lignes : « sous Red_D », « sous Red_E » nomment des définitions de D43, ni admises ni inscrites à cette date ; elles disent ce que *ferait* le mot, non un camp au sens (r) (n° 13).

### Clauses 2 à 4, par script

Toutes les lignes de A et de B qui nomment une route sont exactes, E1 tenue vraie. « MÉC pour V », à la ligne de T62, vaut maintenant pour les cinq lectures. Ce qui manque :

**Table A, au commit 6de0cca**

| Énoncé admis | Sert | Avec | Mention |
|---|---|---|---|
| `¬`Bsc | `G` | Pr_c et Pc partout, Pn_i | comme `¬`Bdep |
| `¬`Dép ; `¬`O_D ; `¬`Var_d | `G` | rien : chacune affirme un être nécessaire | comme `¬`H4_L |
| Cb ; Cm | `¬G` | Cnst et H2_d ; ou Cnst_i et l'une de H2_s, H2_d, H2_u ; ou Nht, Préc_f et l'une de Pr_c, H2_s, H2_d, H2_u | la valeur n'y travaille pas : Cb et Cm y tiennent la place de « un contingent existe » (T51 (c), (d) ; T41) |

**Table B, avec ce brouillon**

| Énoncé | Sert | Avec |
|---|---|---|
| O_T | `¬G` | Exv et Dép ; ou H4_S ; ou H4_V et Fnd |
| `¬`O_T | `G` | O_F, dans `r` ; ou O_N et Var_f |
| `¬`Exb ; Bsc | `¬G` | l'une avec l'autre, dans `r` |
| Bdep ; Bsc | `¬G` | l'une avec l'autre, dans `r` |
| Fnd ; O_F | `¬G` | H4_V, O_D et l'une avec l'autre |
| Tdep | `¬G` | H4_V, Fnd, O_D |
| `¬`Fnd | `¬G` | Dép |
| Lim_BM | `¬G` | Dép, Var_d, Bsc |
| Lim_Be | `¬G` | Dép, O_D, H4_F |
| Cb ; Cm | `G` | Fnd et O_F : elles entraînent Exv |
| H4_L ; non-H4_L | `¬G` | l'une avec l'autre (T62 (b)) |

`¬`O_T et O_F est une forme plus légère de T65 (a) : Exv et Fnd donnent `¬`O_T, et `¬`O_T ne donne pas Fnd. Il suffit qu'*une* valeur tienne à une attitude.

**Exploration, non exhaustive.** Un seul énoncé de M5, avec au plus trois ou quatre énoncés anciens et E1 : 9 listes minimales vers `G`, 22 vers `¬G`. Énoncés de M5 seuls, trois au plus : 10 vers `G`, 54 vers `¬G`, dont beaucoup ne sont que des variantes. Ces nombres ne mesurent rien. « Aucun trouvé » reste une phrase que rien n'établit.

## Cohérence

- **Chaque route de T65 et de T66** a un modèle commun avec E1 et (b), et encore avec Pc et Pn_i en plus. Les acquis provisoires de M1 à M4 que chacune emploie sont donc satisfiables avec le reste.
- **Avec Pr_c en plus**, T65 garde un modèle, T66 n'en a plus aucun. C'est attendu : E1, Pr_c, (b), Pc, Pn_i donnent `G` (L7).
- **Une incompatibilité à écrire.** H4_I, Cm et L7 n'ont pas de modèle : L7 et un contingent donnent H2_s, donc un être nécessaire qui n'est pas innocent. De même, non-H4_P, Cb et L7. Qui tient L7 et un contingent mauvais renonce à H4_I ; Exm seule ne suffit pas (n° 14).
- **T62** : pour V, I, P, F, S, H4_L et non-H4_L sont vraies toutes deux dans tout modèle de `¬G` ; ensemble, elles n'ont aucun modèle avec `G` ; chacune, seule, en a un.
- **T68** : les trois cas sont exhaustifs et exclusifs dans toutes les classes ; chacun a un modèle où `G` est vraie et D2 respectée. Que la valeur tienne à Dieu ne contredit donc ni `G` ni D2 : D2 et D19 ne parlent que de l'existence. Deux exclusions de plus : (iii) par un être nécessaire, par O_N et Var_d ; (iii) par un fini seulement, par O_N et Var_f.

## Corrections demandées, au mot près

1. **L17**, énoncé (b) : remplacer « de D28 à D43 » par « de D28 à D42 ». À la fin de la preuve, ajouter : « D43 remplace `Bon` ou `Mauvais` par un mot défini, dont l'extension est fixée et peut ne pas être vide ; une définition explicite n'ajoute aucun énoncé sans ce mot. »
2. **L18 (a)**, preuve : remplacer « que leurs définitions, symétriques en `Bon` et `Mauvais`, et les prémisses nommées ; la substitution uniforme, faite aussi dans les prémisses, » par « que leurs définitions et les prémisses nommées ; la substitution uniforme, faite aussi dans les prémisses, dans D41 et dans D43, ».
3. **L18 (b)**, conséquence : après « `Tient(y, x)` », ajouter « et un mot pour `Mauvais(y)`, par exemple « `y` est interdit », là où une route l'emploie ».
4. **T61**, conséquence : remplacer « si `Δ` exclut que rien existe » par « si `Δ` exclut qu'une chose existe dans `r` ».
5. **T63 (b)** : remplacer « Bon_F entraîne Pers_F » par « Dit d'un être nécessaire, Bon_F entraîne Pers_F ; d'une chose quelconque, avec Lim_F1e ». Statut : « et pour F, dit d'une chose quelconque, DÉMONTRÉ SOUS HYPOTHÈSES Lim_F1e ».
6. **T64**, preuve (d) : « avec `Bon` vraie de tout, choses absentes comprises ».
7. **T66 (g)** : après « contre Has », ajouter « , lue “`Vise` n'est vrai de rien, dans aucune situation” ; lue des seules choses qui existent, il faut lui joindre Lim_F1c ». La même précision au paragraphe Has de M4.
8. **T67 (f)** : remplacer « Avec H2_u : GN_I. » par « Avec H2_u dans `r`, à la place de H2_s : GN_I. »
9. **T68 (c)**, table : ajouter « ; O_N et Var_d ensemble » à (iii) par un être nécessaire, « ; O_N et Var_f ensemble » à (iii) par un être fini seulement.
10. **T69** : ajouter « Témoins de (b) : Exv, modèle 1 ; Fnd, modèle 1, `Bon(a)` ; O_N, `{a} / {a}`, `Bon(a)`, `Tient(a, a)` dans `r` seul ; Var_f, modèle 2, `Bon(a)`, `Tient(a, a)` ; Var_d, modèle 1, `Bon(a)`, `Tient(a, a)`. »
11. **T70 (d)** : remplacer « et Dép et O_D dans `r`, avec E1, donnent `¬G` » par « et Dép et O_D dans `r` donnent `¬G`, sans E1 ».
12. **Hypothèses, C** : ajouter « H4_S et O_D ensemble équivalent à `¬G`, sans autre prémisse ». Remplacer « Les routes vers `¬G` reposent sur des énoncés que leur conclusion rend vrais » par « Les routes de T66 ont chacune une prémisse au moins que leur conclusion rend vraie ; celle par Bdep et Bsc n'en a aucune ».
13. **Hypothèses, A** : porter les trois lignes ci-dessus ; retirer Cb et Cm de la ligne « aucun trouvé », ou y écrire « Cb et Cm n'y remplacent que “un contingent existe” ». Sortir les trois lignes « sous Red_D », « sous Red_E » dans une table à part, « Ce que ferait un mot réduit ».
14. **T69** : ajouter « (e) H4_I, Cm et L7 ; non-H4_P, Cb et L7 ». **Hypothèses, B** : porter les onze lignes ci-dessus ; retirer la ligne « O_T, aucun trouvé », et Tdep, Lim_BM, Lim_Be de la dernière.
15. **Hypothèses, textes** : Tdep, « un contingent ne donne de valeur qu'à ses effets, **ou à lui-même** » ; Or_B, « un être nécessaire serait mauvais dès qu'une chose l'est, **si L7** » ; H4_S, « pour S, **si `G`**, le refus de O_D » ; O_T, Tdep, Lim_BM et Lim_Be, « Camp : `¬G` », avec les prémisses de la table.
16. **Bilan** : M5-1 (b), remplacer « aucun camp trouvé » par « `¬G`, à part, avec Exv et Dép » ; M5-1 (c), ajouter « ; et `¬G`, à part, avec H4_V, Fnd et O_D ». « Routes par camp » : refaire la liste d'après les tables. « Sans sœur trouvée » : T65 (c) en a une. « Points ouverts » : retirer le premier et le deuxième.

## Ce qui n'est pas contrôlé

- **Échappe au fini** : les choix successifs ; les suites infinies, remplacées par des cycles quand (b) est retirée ; un nombre quelconque de choses ou de situations. Les témoins en chaîne de T65 (c) et de T67 (a), (b) sont relus à la main et tiennent.
- **Classes** : au plus trois choses et trois situations, et une chose de plus hors de tout domaine. Le solveur les couvre en entier ; au-delà, seule la preuve relue décide.
- **Le temps** : réduit à « hors du temps » et à l'ordre des présences. Que tout ordre employé se réalise par des ensembles d'instants n'est pas contrôlé par script ; les témoins écrits l'ont été à la main.
- **À la main seulement** : L18 (b), les ensembles `Δ` quelconques de T61 et T64, la clause 1, les refus, les coûts et les statuts.
- **Hors de mon rôle** : si une lecture de « bon » ou d'« objectif » est la bonne ; si un coût est lourd ; si une prémisse est vraie.
