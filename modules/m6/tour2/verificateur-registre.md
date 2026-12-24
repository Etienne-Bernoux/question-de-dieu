---
title: "Question de Dieu : M6, second tour, vérificateur formel, registre"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, verification]
status: draft
updated: 2026-12-24
---

# M6, registre, lexique et H1_F

Commits relus : 22dc2d9 et 9969b92 (report de R-1 à R-15, H1_F), 6bf70e4 (décisions provisoires), c48025c (registre et lexique). Numéros de ligne : ceux de 4215702. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. « Mécanique » renvoie à la section « M6, registre (2026-12-24) » des [annexes](../../../annexes/verifications.md) : classes finies, trois choses et trois situations au plus. « Main » : refait à la main seulement.

## Synthèse

1. Script `check_m6_reg.py` : code 0, 4980 contrôles, 0 échec ; 63 mutants, 55 anciens et 8 nouveaux, tous tués. Le premier lancement a passé sans échec.
2. **H1_F est VALIDE** : avec N elle donne `G`, et sous N elle lui équivaut. Les deux modèles, le refus, le camp et les places aux tables A et C sont exacts. Table A : **26 et 32, exact**.
3. R-1 à R-7, R-9 et R-11 à R-15 sont reportées au mot près. R-10 l'est, au bilan et aux décisions. R-8 ne l'est pas, et c'est dit.
4. Comptes du sceptique : M6-6 **exact** ; M6-8 **exact** pour les routes, T84 manque aux statuts ; M6-2 et Signalement 10 **inexacts** : huit routes vers `G`, non neuf. L'erreur vient de ma correction R-10.
5. Registre : 93 lignes de M6 ajoutées, aucune ôtée ; l. 1 à 20 et lignes de M0 à M5 inchangées. Quatre lignes fautives sur le fond : D48, Tri_0, T75, T80. Une phrase d'en-tête manque. Trois lignes portent une mention à lever : H1_F, D45, T74.
6. Lexique : six entrées fautives : D45, Fi_Φ, Fi_N, D49, Tri_0, T83. Deux mentions à lever : T74, H1_F.
7. Aucune ligne ne dit qu'un énoncé de M6 est admis. Aucune entrée n'élit une lecture. Aucun statut du registre n'est plus fort que celui du module.
8. 13 corrections, G-1 à G-13, en 51 remplacements. Aucune ne fait tomber une route ni ne change un camp.

**Une erreur de mon recontrôle.** R-10 complétait la liste des énoncés à refaire si M6-2 (c) était retenue ; T75 (c) y a sa place. Les décisions ont repris cette liste comme celle des « routes vers `G` ». T75 (c) n'en est pas une : sa conclusion est `¬`H3_L. J'aurais dû séparer les deux.

## 1. Report de R-1 à R-15

| Correction | Report | Verdict |
|---|---|---|
| R-1 à R-7, R-9, R-11 à R-15 | 22dc2d9 (`modules/m0/bilan.md` : 9969b92) | au mot près |
| R-8 | non reportée, dit au bilan, à l'index et au Signalement 4 | conforme : le choix revient à l'utilisateur (question 16) |
| R-10 | bilan, 22dc2d9 ; décisions, 6bf70e4 | au mot près ; la liste est mal employée en M6-2 (G-11) |

Ce que le formalisateur a écrit de plus :

| Texte | Verdict |
|---|---|
| bilan, M6-1, colonne « Rouvre » | exact |
| bilan, M6-2, colonne « Rouvre » | incomplet : (a), en vigueur, restreint aussi la l. 104 du journal (SD-6) ; G-12 |
| bilan, question 18, sur Mth | exact sous M6-11 (a), option retenue. Sous (b), N serait étendu : « N ne bouge pas » ne vaut que sous (a) |
| résultats, l. 86, « Le recontrôle a dit valide, à la main » | exact ; périmé par ce contrôle (G-9) |
| phrases de liaison, `index.md` | exact |

## 2. H1_F et les comptes

### H1_F

Encodage : `N ≠ ∅`, ou une vérité logique n'est pas vraie dans `r`. L'atome « la logique ne vaut pas dans `s` » est libre ; N dit qu'il est faux partout. `Porte` n'y entre pas.

| Énoncé | Verdict | Contrôle |
|---|---|---|
| H1_F et N donnent `G` | VALIDE ; N lue dans `r` seule suffit | mécanique, main |
| aucune prémisse superflue | sans H1_F, modèle 2 ; sans N, `{a} / ∅` où la logique ne vaut pas dans `r` : H1_F vraie, `G` fausse | mécanique |
| modèle 1 | H1_F, N et `G` vraies | mécanique |
| modèle 2 | N vraie, H1_F et `G` fausses | mécanique |
| `G` rend H1_F vraie ; sous N, elles s'équivalent | VALIDE | mécanique, main |
| `¬`H1_F donne `¬G`, et « la logique vaut sans lui », sans N | VALIDE ; le refus est exact | mécanique, main |
| l'image, « s'il existait un être nécessaire, la logique ne vaudrait pas », donne `¬G` avec N | VALIDE, « de même » est exact | mécanique |
| H1_F et N n'entraînent aucune des lectures H1_r, H1_p, H1_u, H1_d, Pd | exact ; aucune d'elles, avec N, n'entraîne H1_F | mécanique |
| camp : `G`, avec N, sans autre prémisse | exact ; `¬`H1_F, `¬G` | mécanique |
| table C : équivaut à `G`, par N | exact | mécanique |

Hors compte des routes : juste, puisque sous N elle ne dit rien de plus que `G`.

À signaler, sans correction : H1_F et Sv n'ont pas de modèle commun sous N (H1_F y donne `G`, Sv donne `□¬G` par T10). T85 (d) ne le liste pas, et ne dit pas être complet.

### Table A

Les 58 couples (énoncé, camp) sont revérifiés un par un : route, modèle commun, retrait de chaque prémisse. Vers `G`, 26 ; vers `¬G`, 32 ; `¬`En_V des deux côtés, elle seule. Sans H1_F et `¬`H1_F : 25 et 31. Si l'infini mêlé n'est pas classé, Tri_0 et Ver_F se séparent, et `¬`Ver_F compte à part : 33 vers `¬G`. Le texte de la table, compté à part, donne les mêmes nombres.

Une condition est de trop, l. 49 : `¬`Vid affirme une situation vide par son énoncé, non « par N » (G-10). Le camp ne change pas.

### Comptes du sceptique

**M6-6, Exe lue « une chose erre » : exact.** S'allègent, vers `¬G`, T80 (d), (d′), (d″), (j), par Exe ; vers `G`, T79 (g), par Exec. En T79 (f), Exe s'allège et Tri_0 s'alourdit. Aucune autre route de T74, T75, T79 ou T80 ne lit « erre ». Hors des deux camps : T84 (b), et deux lignes de la table D, ont Exe pour prémisse ; Or_Er, en T84 (b), change sans devenir ni plus forte ni plus faible.

**M6-8 : les listes sont exactes.** Exf : vers `G`, T79 (a), (a′), (a″), (b), (b″), (c), (d), (h), (i) ; vers `¬G`, T80 (a), (b′), (c), (i). Exe : vers `G`, T79 (f) ; vers `¬G`, T80 (d), (d′), (d″), (j). Hors camp, T84 (a) a Exf et T84 (b) a Exe : leur statut changerait aussi (G-12).

**M6-2 et Signalement 10 : inexact.** Liste corrigée : T74 (a), (b), T75 (a), (a′), (a″), (g), (h), T79 (e), soit huit routes, ou dix si T74 (b) compte pour trois (H1_p, Vid, En). T75 (c) conclut `¬`H3_L. Sa conclusion entraîne bien `G`, mais sans K_p les trois autres prémisses la donnent déjà : c'est T75 (a). Aucune route vers `¬G` n'est dans la liste : exact.

Au Signalement 10, H1_c est nommée vers `¬G`, H1_F ne l'est pas vers `G` : la mesure n'est pas la même (G-11).

## 3. Registre et lexique

**Registre.** Énoncé, statut, niveau, camp, sœur et mentions relus à la main, ligne par ligne.

- D48 : Fi_P y perd « raisonne dans `s` ». Contre-modèle, mécanique : `{a}`, où `a` ne juge rien ; `a` est alors Fi_P à vide et n'est pas Fi_J, contre T76 (a). G-1.
- Tri_0 : Ver_F y perd sa condition. G-2.
- T75 (b′) et T80 (d) ne servent `¬G` que sous M4-4 (a) : sous (b), H3_K contient `G`. Le registre le dit de T80 (j) pour M5-4, et le tait pour elles. G-3.
- En-tête : M4 et M5 ont leur phrase « Toute entrée marquée… est provisoire » ; M6 n'en a pas. G-4.
- Les 86 autres lignes sont conformes, hors mentions de H1_F à lever (H1_F, D45, T74 ; G-8).
- Lectures de travail M6-1 et M6-6, sans entrée propre au module : elles disent ce que disent D44 et D48, et les décisions provisoires. Conformes.
- « Lecture de travail » et « à contrôler » sont là où il faut. T79 et T80 ne donnent pas les prémisses de chaque route, comme T65 et T66 pour M5 : conforme au précédent.

**Lexique.** Chaque énoncé de M6 inscrit au registre y a son entrée.

- T83 dit « les résultats de l'examen », alors que T79, T80 et T84 ont Exf ou Exe pour prémisse ; et il omet Exr. G-5.
- Fi_Φ, Fi_N, D49, Tri_0 : G-6. D45 : G-7.
- Les autres entrées sont conformes.

## 4. Corrections demandées

Entre les doubles accents graves, le texte exact. Chaque ancien texte se trouve une fois et une seule dans son fichier.

### G-1. Le registre. Faute de sens : une prémisse manque

- `socle/registre.md`, D48. Sans « raisonne dans s », ce qui ne raisonne nulle part est Fi_P à vide, et T76 (a) est fausse : `{a}`, où `a` ne juge rien.
  - ancien : `` Fi_P, de portée : Fi_J dans toute situation où il raisonne ``
  - nouveau : `` Fi_P, de portée : x raisonne dans s, et il est Fi_J dans toute situation où il raisonne ``

### G-2. Le registre. Ver_F mal cité

- `socle/registre.md`, Tri_0. Sans sa condition, Ver_F est « tout ce qui raisonne est fiable », plus forte que Tri_0.
  - ancien : `` sous laquelle Ver_F, « tout ce qui raisonne est fiable », est le même énoncé ``
  - nouveau : `` sous laquelle Ver_F, « s'il n'existe aucun être nécessaire, tout ce qui raisonne dans r est fiable », est le même énoncé ``

### G-3. Le registre. M4-4 (a), dite à la même mesure que M5-4

- `socle/registre.md`, T75.
  - ancien : `` (b′) NecK, K_p, H3_L ; ``
  - nouveau : `` (b′) NecK, K_p, H3_L, qui ne sert ¬G que sous M4-4 (a), provisoire ; ``
- `socle/registre.md`, T80. `premisses.md`, l. 41, le dit des trois lignes ; le registre ne le dit que de (j).
  - ancien : `` (j) ne sert ¬G que sous la lecture de travail M5-4 ``
  - nouveau : `` (d) ne sert ¬G que sous M4-4 (a), provisoire, et (j) que sous la lecture de travail M5-4 ``

### G-4. Le registre. La phrase d'en-tête sur M6 manque

- `socle/registre.md`, l. 16. M4 et M5 ont chacun la leur.
  - ancien : `` « À recontrôler » : le pas attend le vérificateur. Les résultats de M5 sont dans ``
  - nouveau : `` « À recontrôler » : le pas attend le vérificateur. Les résultats de M6 sont dans [m6-resultats](../modules/m6/resultats.md), ses définitions dans [m6-definitions](../modules/m6/definitions.md), ses hypothèses, avec leur paragraphe de refus et leurs camps, dans [m6-hypotheses](../modules/m6/hypotheses.md). Toute entrée marquée « M6 » est provisoire, non ratifiée : aucune définition ni hypothèse de M6 n'est admise, ses résultats supposent D44 à D50 et ne valent que sous les hypothèses que leur statut nomme. Les résultats de M5 sont dans ``

### G-5. Le lexique. T83 : l'énoncé dépasse le résultat, et en omet la moitié

- `lexique.md`, T83. T79, T80 et T84 sont des résultats de l'examen, et ont Exf pour prémisse.
  - ancien : `` les résultats de l'examen n'ont pas « une chose est fiable » pour prémisse ``
  - nouveau : `` les résultats de M0 à M5 n'ont ni « une chose est fiable », ni « une chose raisonne » pour prémisse ``

### G-6. Le lexique. Quatre définitions qui ne disent pas celle du module

- `lexique.md`, Fi_Φ. L'existence est ce que R-2 demandait ; « domaine » a déjà un sens (D8).
  - ancien : `` [Fi_Φ, sur un domaine](modules/m6/definitions.md) | elle juge au moins un énoncé d'un ensemble `Φ`, et ``
  - nouveau : `` [Fi_Φ, sur un sujet](modules/m6/definitions.md) | elle existe et juge au moins un énoncé d'un ensemble `Φ`, et ``
- `lexique.md`, Fi_N.
  - ancien : `` juger comme il faut juger ; en remarque, hors de toute route ``
  - nouveau : `` on est fondé à s'y fier ; en remarque, hors de toute route ``
- `lexique.md`, D49. Le module n'exclut pas qu'un garant soit aussi une cause.
  - ancien : `` terme premier, qui n'est ni une cause, ni un dessein, ni une preuve ``
  - nouveau : `` terme premier, qui n'implique ni cause, ni dessein, ni preuve ``
- `lexique.md`, Tri_0.
  - ancien : `` rien de ce qui raisonne n'erre ; Ver_F, « tout ce qui raisonne est fiable », est le même énoncé ``
  - nouveau : `` rien de ce qui raisonne n'erre ; sous la lecture de travail M6-6, Ver_F, « s'il n'existe aucun être nécessaire, tout ce qui raisonne est fiable », est le même énoncé ``

### G-7. Le lexique. H1 n'est pas « Dieu fonde la logique »

- `lexique.md`, D45. H1 ne nomme pas Dieu ; dans H1_r, H1_p et H1_u, l'être peut être contingent.
  - ancien : `` neuf sens de « Dieu fonde la logique », aucun élu ``
  - nouveau : `` neuf sens de « la logique dépend d'un être », aucun élu ``

### G-8. H1_F est contrôlée : registre et lexique

- `socle/registre.md`, H1_F.
  - ancien : `` ¬H1_F affirme ¬G (table A) ; à contrôler par le vérificateur | ``
  - nouveau : `` ¬H1_F affirme ¬G (table A) | ``
- `socle/registre.md`, D45.
  - ancien : `` (Mth) ; H1_F, à contrôler par le vérificateur | ``
  - nouveau : `` (Mth) | ``
- `socle/registre.md`, T74, statut.
  - ancien : `` ; hors compte, H1_F : à contrôler par le vérificateur (passage de H1_F et N à G dit valide à la main au recontrôle ; rédaction, deux modèles et équivalence non contrôlés) ``
  - nouveau : rien ; le texte est ôté
- `socle/registre.md`, T74, niveau.
  - ancien : `` RC ; à la main : H1_F avec N, et la chaîne infinie, témoin de (b_L4) ``
  - nouveau : `` RC ; à la main : la chaîne infinie, témoin de (b_L4) ``
- `lexique.md`, D45.
  - ancien : `` retenue à titre provisoire ; H1_F, à contrôler par le vérificateur | ``
  - nouveau : `` retenue à titre provisoire | ``
- `lexique.md`, T74.
  - ancien : `` sous la lecture de travail M6-2 ; H1_F, à contrôler par le vérificateur | ``
  - nouveau : `` sous la lecture de travail M6-2 | ``
- `lexique.md`, H1_F.
  - ancien : `` hypothèse, signalée (sert G) ; à contrôler par le vérificateur | ``
  - nouveau : `` hypothèse, signalée (sert G) | ``

### G-9. H1_F est contrôlée : fichiers du module

- `modules/m6/definitions.md`, l. 56.
  - ancien : `` elle n'est pas élue. **À contrôler par le vérificateur.** ``
  - nouveau : `` elle n'est pas élue. Contrôlée par le vérificateur ([registre](tour2/verificateur-registre.md)). ``
- `modules/m6/hypotheses.md`, l. 42.
  - ancien : `` | T74, hors compte ; **à contrôler par le vérificateur** | ``
  - nouveau : `` | T74, hors compte | ``
- `modules/m6/hypotheses.md`, l. 43.
  - ancien : `` | sens de l'énoncé ; **à contrôler par le vérificateur** | ``
  - nouveau : `` | sens de l'énoncé | ``
- `modules/m6/hypotheses.md`, l. 112.
  - ancien : `` H1_F, par N (**à contrôler par le vérificateur**). ``
  - nouveau : `` H1_F, par N. ``
- `modules/m6/hypotheses.md`, l. 168.
  - ancien : `` la plus proche des mots de l'utilisateur ; **à contrôler par le vérificateur**) ``
  - nouveau : `` la plus proche des mots de l'utilisateur) ``
- `modules/m6/resultats.md`, l. 86.
  - ancien : `` **À contrôler par le vérificateur**, non comptée comme route : H1_F donne ``
  - nouveau : `` Contrôlée par le vérificateur ([registre](tour2/verificateur-registre.md)), non comptée comme route : H1_F donne ``
- `modules/m6/resultats.md`, l. 86, fin.
  - ancien : `` Le recontrôle a dit valide, à la main, le passage de cette lecture et de N à `G` ; la rédaction, les deux modèles et l'équivalence restent à contrôler. ``
  - nouveau : rien ; le texte est ôté
- `modules/m6/resultats.md`, l. 312.
  - ancien : `` « M6, réplique (2026-12-24) » et « M6, recontrôle (2026-12-24) » ``
  - nouveau : `` « M6, réplique (2026-12-24) », « M6, recontrôle (2026-12-24) » et « M6, registre (2026-12-24) » ``
- `modules/m6/resultats.md`, l. 312, fin.
  - ancien : `` Mth, Rj1 et Rj2 ; que H1_F et N donnent `G` (T74). ``
  - nouveau : `` Mth, Rj1 et Rj2. ``
- `modules/m6/premisses.md`, l. 33.
  - ancien : `` HYPOTHÈSE ; H1_F **à contrôler par le vérificateur** | ``
  - nouveau : `` HYPOTHÈSE | ``
- `modules/m6/premisses.md`, l. 88.
  - ancien : `` | H1_F (**à contrôler par le vérificateur**) | ``
  - nouveau : `` | H1_F | ``
- `modules/m6/bilan.md`, l. 16.
  - ancien : `` H1_F, inscrite après le recontrôle, est **à contrôler par le vérificateur**. ``
  - nouveau : `` H1_F, inscrite après le recontrôle, a été contrôlée depuis ([registre](tour2/verificateur-registre.md)). ``
- `modules/m6/bilan.md`, l. 30.
  - ancien : `` H1_F avec N, hors compte : à contrôler | ``
  - nouveau : `` H1_F avec N, hors compte | ``
- `modules/m6/bilan.md`, l. 74.
  - ancien : `` qui donne `G` avec N (T74), **à contrôler par le vérificateur** ; ``
  - nouveau : `` qui donne `G` avec N (T74) ; ``
- `modules/m6/bilan.md`, l. 105.
  - ancien : `` H1_F donne `G` avec N, à contrôler | ``
  - nouveau : `` H1_F donne `G` avec N | ``
- `modules/m6/bilan.md`, l. 151. Ligne à ôter.
  - ancien : `` - H1_F, inscrite après le recontrôle : D45, T74 (hors compte), refus, tables A et C des hypothèses, encodage. ``
  - nouveau : rien ; le texte est ôté
- `modules/m6/index.md`, l. 16.
  - ancien : `` H1_F, inscrite depuis, est **à contrôler par le vérificateur**. ``
  - nouveau : `` H1_F, inscrite depuis, a été contrôlée ([registre](tour2/verificateur-registre.md)). ``
- `modules/m6/index.md`, l. 39.
  - ancien : `` (T73, T74 ; pour H1_F, à contrôler par le vérificateur) ``
  - nouveau : `` (T73, T74) ``

### G-10. Table A : le compte, et une condition de trop

- `modules/m6/hypotheses.md`, l. 68.
  - ancien : `` Compte : 25 énoncés vers `G` et 31 vers `¬G`, `¬`En_V des deux côtés ; 32 si Tri_0 et sa variante « tout ce qui raisonne est fiable » (Ver_F) portent deux noms, ce que D48 ne demande pas. H1_F et `¬`H1_F, **à contrôler par le vérificateur**, n'y entrent pas ; avec elles, 26 vers `G` et 32 vers `¬G`. ``
  - nouveau : `` Compte : 26 énoncés vers `G` et 32 vers `¬G`, H1_F et `¬`H1_F comprises, `¬`En_V des deux côtés ; 33 vers `¬G` si Tri_0 et sa variante, « s'il n'existe aucun être nécessaire, tout ce qui raisonne est fiable » (Ver_F), portent deux noms, ce que D48 ne demande pas. ``
- `modules/m6/hypotheses.md`, l. 49, `¬`Vid. Nier Vid affirme par son énoncé une situation vide où la logique vaut ; N n'y sert pas. C'est Vid, non sa négation, qui a besoin de N.
  - ancien : `` | par N, elle affirme une situation vide ; T10 | ``
  - nouveau : `` | elle affirme une situation vide ; T10 | ``
- `methode/decisions-provisoires.md`, Signalement 2.
  - ancien : `` que le recontrôle a contrôlés (30 ou 32 si l'on ne classe pas l'infini mêlé) ``
  - nouveau : `` que le recontrôle a contrôlés, 26 et 32 avec H1_F et `¬`H1_F (vers `¬G`, respectivement 30, 32 et 33 si l'on ne classe pas l'infini mêlé) ``
- `methode/decisions-provisoires.md`, M6-6, « Si renversée ». 30 datait du texte à 29.
  - ancien : `` Tri_0 et Ver_F sous deux noms, table A à 30 ``
  - nouveau : `` Tri_0 et Ver_F sous deux noms, table A à 33 vers `¬G` ``

### G-11. M6-2 : huit routes vers `G`, non neuf

- `methode/decisions-provisoires.md`, M6-2, « Règle ».
  - ancien : `` (a) garde sans retouche neuf routes vers `G` (liste complétée par le vérificateur, R-10) (T74 (a), (b), T75 (a), (a′), (a″), (c), (g), (h), T79 (e)) et, ``
  - nouveau : `` (a) garde sans retouche huit routes vers `G` (T74 (a), (b), T75 (a), (a′), (a″), (g), (h), T79 (e) ; dix si T74 (b) compte pour trois, avec H1_p, Vid ou En), T75 (c), dont la conclusion est `¬`H3_L, et, ``
- `methode/decisions-provisoires.md`, Signalement 10. H1_c, vers `¬G`, y est nommée ; H1_F, vers `G`, ne l'est pas : même mesure pour les deux camps.
  - ancien : `` garde sans retouche T74 (a), (b), T75 (a), (a′), (a″), (c), (g), (h), T79 (e) et, par T12 (e), L7. ``
  - nouveau : `` garde sans retouche T74 (a), (b), T75 (a), (a′), (a″), (g), (h), T79 (e) et, par T12 (e), L7 ; M6-3 inscrit H1_F, qui y mène avec N. ``

### G-12. M6-8 et M6-2 : T84 et le journal

- `methode/decisions-provisoires.md`, M6-8, « Si renversée ». T84 (a) a Exf pour prémisse, T84 (b) Exe.
  - ancien : `` statuts de T79, T80, T85 ``
  - nouveau : `` statuts de T79, T80, T84, T85 ``
- `modules/m6/bilan.md`, l. 110.
  - ancien : `` | (b) : statuts de T79, T80, T85 | ``
  - nouveau : `` | (b) : statuts de T79, T80, T84, T85 | ``
- `modules/m6/bilan.md`, l. 104. SD-6 : (a) restreint la l. 104 aussi.
  - ancien : `` | (b), (c) : M4-2 (a), par symétrie ; (b) : journal, l. 104 | ``
  - nouveau : `` | (b), (c) : M4-2 (a), par symétrie ; (a), en vigueur, et (b) : journal, l. 104 | ``

### G-13. Décisions provisoires : ce qui n'est plus à contrôler

- `methode/decisions-provisoires.md`, « État ».
  - ancien : `` sont reportées (8ef0a93, 1a2c991, a80dd53, 02d3b60) et ne sont pas recontrôlées ; ``
  - nouveau : `` sont reportées (8ef0a93, 1a2c991, a80dd53, 02d3b60) et recontrôlées ([recontrôle](../modules/m6/tour2/verificateur-recontrole.md)) ; ``
- `methode/decisions-provisoires.md`, « État », fin.
  - ancien : `` Signalement 10) sont faits à la main, à contrôler par le vérificateur. ``
  - nouveau : `` Signalement 10), faits à la main, ont été contrôlés par le vérificateur ([registre](../modules/m6/tour2/verificateur-registre.md)) : ceux de M6-6 et de M6-8 sont exacts, celui de M6-2 est corrigé. ``
- `methode/decisions-provisoires.md`, M6-3, « Option ».
  - ancien : `` sous le nom H1_F (22dc2d9, à contrôler) ``
  - nouveau : `` sous le nom H1_F (22dc2d9, contrôlée) ``
- `methode/decisions-provisoires.md`, M6-3, « Règle ». Contrôlé au recontrôle.
  - ancien : `` H1_d sert les deux, ce qui est à contrôler | ``
  - nouveau : `` H1_d sert les deux | ``
- `methode/decisions-provisoires.md`, Signalement 9.
  - ancien : `` Les comptes repris du sceptique (M6-2, M6-6, M6-8, point 10) ne lui ont pas été soumis. ``
  - nouveau : `` Les comptes repris du sceptique (M6-2, M6-6, M6-8, point 10) et H1_F ont été contrôlés ensuite ([registre](../modules/m6/tour2/verificateur-registre.md)). ``
- `methode/decisions-provisoires.md`, Signalement 10.
  - ancien : `` M6-3, H1_d, à contrôler ; ``
  - nouveau : `` M6-3, H1_d ; ``

## 5. Non contrôlé

- Au-delà de trois choses et trois situations.
- Que « ne vaut pas » soit la bonne lecture des mots de l'utilisateur, « n'existent pas » (journal, l. 24) : c'est une lecture, non une dérivation. H1_F n'est pas son texte.
- Le classement des coûts dans le refus de H1_F, relu, non démontrable.
- À la main seulement, comme au recontrôle : `Juge` vu par des nombres de jugements, T72 hors (c), T75 (f), T81, T82 (c), (d), T83, Rj1, Rj2, Mth, T12 (e), M5-8, les choix successifs, les chaînes infinies. De même pour toute la partie 3, sauf Fi_P.
- Les fiches des philosophes.
- L'effet de G-1 à G-13 une fois reportées.
