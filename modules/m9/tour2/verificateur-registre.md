---
title: "Question de Dieu : M9, second tour, vérificateur formel, registre"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, couts, tableau, verification]
status: draft
updated: 2026-12-24
---

# M9, registre et lexique

Commit relu : `f65ca87` ; les numéros de ligne sont les siens. Les décisions sont lues à `320cd94`, qui ne change ni le registre ni le lexique. Ordre partout : théiste, nécessitariste, naturaliste, sceptique, moraliste ; les deux premiers tiennent `G`, le troisième tient `¬G`, les deux derniers suspendent. Je rapporte ; je ne corrige ni le registre ni le lexique, je ne tranche aucun point de fond et ne conclus ni sur `G` ni sur `¬G`. Aucun nombre ne vient du [débat](../debat.md).

## Synthèse

1. **Complétude : tenue dans les deux sens.** Les 22 règles et ponts, D69 à D74, C9-1 à C9-9, D-23 et M9-1 à M9-11 ont chacun une ligne au registre et une au lexique. « Une erreur qui nuit pèse plus » n'a aucune ligne d'hypothèse.
2. **Nombres : aucune valeur fausse** aux lignes 667 à 677. Trois séries de C9-7 manquent (G-6). Les totaux et les classes des lignes 7, 8, 10 et 11, d'après R-3, sont retrouvés par un second script, sur `couts.md` tel quel.
3. **Symétrie : deux défauts au registre.** La ligne de non-conclusion ne montre que les routes vers `G` (G-1) ; C9-7 ne garde que le rapport où le sceptique est le plus bas (G-6).
4. **Lexique : le formalisateur a raison, et le défaut est plus large.** Aucune des 22 lignes ne dit le camp NON CONTRÔLÉ ; dix camps sont coupés, onze absents (G-2).
5. **Points non tranchés** : tous dits tels, avec leurs branches au registre. M9-4, M9-8 et M9-9 (a) sont dits lectures de travail. Aucun total n'est donné comme « le » total. Des branches manquent au lexique (G-16).
6. **17 corrections, 6 bloquantes et 11 mineures**, en 89 remplacements ; chaque ancien texte se trouve une fois et une seule dans chaque ligne nommée (script).

« Bloquante » : l'entrée dit autre chose que le module ou que mes contrôles, ou ne traite pas les camps à la même mesure.

## 1. Attentes

Écrites avant tout lancement de script, dans deux fichiers à part : `attentes.md` (sha256 `9417a2e2618e466f415df114bdb637e46bd2aef3f6078ce6a469d8a13cbebaea`) et, avant le recompte, `attentes2.md` (sha256 `1ab65177d4e5e16fb78406fcfb7a3376834bb594ed4d6076a6fa1d78d3152750`). Les lignes M9 avaient déjà été lues à l'œil : ces attentes ne sont pas aveugles.

| Attente | Sort |
|---|---|
| A1. Tout nom du module a une ligne au registre et une au lexique | tenue |
| A2. Tout nom inscrit est dans le module ; aucune ligne d'hypothèse pour l'erreur qui nuit | tenue |
| A3. Aucun écart de valeur aux lignes 667 à 677 | tenue ; trois séries omises (G-6) |
| A4. Lignes 500 à 511 : texte des décisions, sauf M9-6 | **démentie** : M9-5 aussi s'en écarte (G-5) ; en M9-2, M9-5 et M9-8, de simples renvois reformulés |
| A5. La réserve C-39 manque hors des lignes 667 à 677 | tenue (G-3) |
| A6. NON CONTRÔLÉ sur les camps : registre 349 à 364 oui, 365 à 370 non ; lexique, jamais | tenue (G-2, G-12) |
| A7. Camps du registre fidèles ; au lexique, coupes et onze absents | tenue, sauf Pes_Q au registre (G-13) |
| A8. « Aucun terme premier nouveau » absent du module | tenue (G-11) |
| A9. Trois renvois « registre l. N » décalés | tenue (G-17) |
| A10. Colonnes, liens, ni tiret cadratin ni emoji | tenue |
| A11. Rien ne conclut, aucune règle admise, aucun total sans branche | tenue |
| A12. Toutes les fautes faites exprès sont vues | **démentie** : 13 sur 15 |
| B1 à B8. Recompte après R-3 : totaux, C9-2 à C9-7, têtes des règles sur les lignes 7 et 8 | tenues, après correction d'une règle de mon script (section 2) |

**Éléments que le brief demandait de situer.** C9-1 à C9-9 et D69 à D74 sont numérotés tels quels par le module. La ligne « totaux » (676) reprend la table des totaux de [resultats](../resultats.md), la ligne C-38 (677) sa table des corrections, la ligne de non-conclusion (678) sa dernière section : ces textes sont du module, sans numéro propre. La ligne 371, « mentions communes », rassemble des phrases de [hypotheses](../hypotheses.md) : c'est un regroupement du formalisateur. Les « 12 points » sont D-23 de M8, portée, et M9-1 à M9-11 : le module en numérote onze. Au lexique seul, sans ligne au registre : codes de réponse, P1 à P28, X1 à X13, lignes nouvelles, Pvr (écarté comme mal formé), l'erreur qui nuit (dite non inscrite comme hypothèse) ; je ne demande rien, le registre renvoie au module.

## 2. Contrôles et codes de retour

Scripts lancés depuis un dossier temporaire, sur des copies ; rien de modifié dans le dépôt hors ce fichier.

| Script | Code | Résultat |
|---|---|---|
| `ctl_reg9.py` : complétude, statuts, nombres, textes des décisions, camps, colonnes, liens, caractères | 1, puis 1, puis 1 | 9 écarts, dont 2 fautes de mon script ; 7 après correction ; 8 une fois les camps comptés comme contrôle. Les 8 : trois séries de C9-7 ; M9-2, M9-5, M9-6, M9-8 contre les décisions ; Pes_Q |
| `ctl_fid.py` : phrases du module non reprises | 0 | 111 phrases listées, lues à l'œil ; le code ne signale rien |
| `mutants.py` : 15 fautes faites exprès sur des copies du registre et du lexique | 1 | **13 vues sur 15** |
| `recount9.py` : recompte sur `couts.md` après R-3 | 1, puis 0 | 36 conformes et 1 démenti, dû à ma règle (« existentiel, sous condition » compté comme existentiel) ; puis 37 conformes, 0 démenti |
| `mut_rec.py` : 3 fautes faites exprès sur une copie de `couts.md` | 0 | **3 vues sur 3** |
| `rank9.py` : rangs de six règles sur les lignes 7 et 8 | 0 | les douze lignes de [hypotheses](../hypotheses.md) retrouvées |
| `extra9.py` : vrai à vide, déjà compté, ligne de fiche une fois, conjonctions, 45 communes, C9-9 | 1 | tout conforme, sauf 2 démentis de ma comparaison par noms seuls ; au sens de D73 (`exl.py`, code 0), la seule inclusion existentielle est bien celle du naturaliste dans le sceptique |
| `r21.py` : lignes de fiche laissées de côté | 0 | 147, 136, 153, 120, 48 à `2e25d40` ; la série 140, 127, 153, 119, 47 n'est pas retrouvée |
| `build9.py` : unicité de chaque ancien texte dans sa ligne | 0 | 89 remplacements, 0 écart |
| `ctl_reg9.py` sur les copies corrigées | 1 | 7 écarts, aucun de forme : cinq sont des textes de décisions (trois récrits par G-4, G-5 et G-14, deux renvois reformulés), deux les camps de Pes_X et Pes_Q, que G-13 récrit hors des mots du module |
| `ctl_doc9.py` : ce fichier relu, anciens textes, liens, tirets, emojis | 0 | 89 remplacements, 27 liens, 0 écart ; liens des nouveaux textes compris |

**Fautes non vues, 2 sur 18 en tout** : dans C9-3, « gagne KM, KM_e » changé en « KM, VM_e » ; le refus de Pes_n inversé. Mon script ne lit ni les listes de noms de C9-3 ni le texte des refus. Ces deux champs ont été lus à l'œil ; les listes de C9-3 sont en outre recomptées par `recount9.py`, à partir de valeurs que j'y ai recopiées. `extra9.py`, `rank9.py`, `r21.py` et `ctl_fid.py` n'ont pas été éprouvés par des fautes.

**Refus.** Un crochet a demandé une autre forme de commande pour une lecture de `resultats.md` ; la forme demandée a été suivie. Le bac à sable a refusé une substitution de processus dans une comparaison de fichiers ; non relancée, sans effet sur le contrôle. Rien n'a été contourné.

## 3. Résultat par résultat : par script, à la main, non contrôlé

« Script » : un comptage sur `couts.md` tel qu'il est, qui n'est pas accordé aux fiches mises à jour (C-39). Il contrôle le compte, jamais que la cellule dise ce que dit la fiche.

| Ligne | Résultat | Par script, après R-3 | À la main | NON CONTRÔLÉ |
|---|---|---|---|---|
| 667 | C9-1 | totaux, classes, existentiels, deux lectures | 40 cellules tirées et 49 relues au tour 1, et les 90 de M8 | les autres cellules hors M8 ; D-23 (p) |
| 668 | C9-2 | 12, 20, 27, 29, et les noms des 12 | | |
| 669 | C9-3 | propres par classe, deux lectures | texte de la ligne | |
| 670 | C9-4 | aucune domination, classes réunies et épistémique seul, lignes 7, 8, 10, 11 | | |
| 671 | C9-5 | six inclusions, lignes 7, 8, 10, 11 | effet du type commun | |
| 672 | C9-6 | séries étroite et large ; M9-3 (b) | partage des quatre du nécessitariste | M9-3 (c) ; M9-3 (b) avec M9-5 (c) d'après R-3 ; conjonctions du naturaliste et du moraliste |
| 673 | C9-7 | toutes les séries inscrites, et le total par réponse omis | quotient épistémique sur non-réponse | le surplus |
| 674 | C9-8 | | citations | leur sens, et le choix des lignes |
| 675 | C9-9 | cas « sans règle de tenue » | l'énoncé général, par le sens des mots | |
| 676 | totaux | lignes 7, 8, 10, 11 ; sans conjonctions niées | arithmétique des branches | « une phrase » chez les quatre autres |
| 677 | C-38 | les deux lignes définitives, par soustraction des totaux | | « D-23 seule » d'après R-3 |
| 349 à 370 | règles | rangs de six règles, lignes 7 et 8 | texte, refus, prix | **tous les camps** ; rangs sur les 45 communes ; rangs des règles inscrites après le débat |

Le registre dit juste les bornes de 668, 670, 671, 674, 675 et 677. Il sous-estime le contrôle en 505 et 676 (G-5). En 667, 669, 672 et 673 il disait juste à sa date ; ce fichier change l'état (G-7).

## 4. Ce que le formalisateur dit avoir écrit sans contrôle

- **« Aucun terme premier nouveau »** : le module n'en dit rien ; c'est bien sa lecture, et la colonne de statut la fait passer pour celle du module (G-11).
- **La transcription** : énoncés, statuts, refus et prix des 22 règles conformes à la lecture ; définitions conformes, sauf deux phrases perdues (G-11) ; résultats conformes, avec des omissions (G-1, G-6, G-8 à G-10) ; décisions conformes, sauf M9-6 (G-4) et la fin de M9-5 (G-5).
- **Les camps résumés au lexique** : relevé complet en G-2.

## 5. Signalé, sans correction demandée

- Les [décisions](../../../methode/decisions-provisoires.md), section M9, se contredisent à `320cd94` : « Lignes à écrire » dit les lignes 10 et 11 refaites, la ligne M9-5 et le Signalement 8 disent le contraire. À l'orchestrateur.
- [index](../index.md) l. 16, ligne « État », périmée : à l'orchestrateur (G-17).
- [sommaire](../../../sommaire.md) l. 59 dit encore « M2 à M9 : les modules à venir ».
- [resultats](../resultats.md) l. 25, « Un seul auteur : **NON CONTRÔLÉ** par un autre » : vrai du brouillon, à relire après la section 3.

## 6. Corrections demandées

Les bloquantes d'abord. Un remplacement par ligne nommée ; « ancien » est exact au caractère près, espaces et apostrophes compris.

### G-1. « Ce que le module ne conclut pas » : un seul côté est écrit

Gravité : **bloquante**. La ligne retient la phrase sur les routes assumées, qui vont vers `G`, et omet la table à deux colonnes qui la précède dans le module ([resultats](../resultats.md) l. 301 à 307) : ce qu'il resterait à admettre vers `G` **et** vers `¬G`. Un lecteur du registre seul voit des routes d'un côté et rien de l'autre (contraintes 4 et 9). La dernière phrase, « M9 n’ouvre ni ne ferme aucune thèse à examiner », ne se trouve dans aucun fichier du module : lecture du formalisateur, non dite telle.

- `socle/registre.md`, l. 678
  - ancien : `` Les seules routes dont un membre dit tenir toutes les prémisses vont vers `G`, chez le théiste et le nécessitariste : ce fait décrit deux fiches, non `G`. M9 n’ouvre ni ne ferme aucune thèse à examiner. ``
  - nouveau : `` Pour qu’une conclusion suive, il resterait à admettre l’une des choses suivantes ; aucune n’est admise. Vers `G` : `◇G` ; E1, Pr_c, Pc, (b), choix successifs et Pn_i (L7) ; Exm et SG (T65 (d)) ; Exs et SG_S, si le terme est admis ; deux sœurs de Sv, soit Abs, soit (c′_tot) avec `¬Sv`, Pn_i, Pc et (b_L4). Vers `¬G` : `◇¬G` ; Pr sous « aucune retenue », ou Pr_i (T25 (b)) ; Exm, KM, PM, VM et Eff (T98 (b)) ; Exs, KM_e, PM_e, VM_e et Eff_e, si les termes sont admis ; Sv (T10). Les seules routes dont un membre dit tenir toutes les prémisses vont vers `G`, chez le théiste et le nécessitariste : ce fait décrit deux fiches, non `G`. ``

### G-2. Lexique : camps coupés ou absents, et aucun dit NON CONTRÔLÉ

Gravité : **bloquante**. Relevé des 22 lignes. **Aucune** ne porte la mention NON CONTRÔLÉ, que le module pose sur tous les camps ([hypotheses](../hypotheses.md) l. 152) et le registre sur seize. **Coupés** : Pes_0, Pes_n, Pes_M (« contre `G` » omis), Pes_E, Pes_L, Pes_X (l'usage par chaque camp omis), Pes_A (« contre `G` » omis), Pes_Q (« contre qui suspend » omis), Pes_c, Pvr_R. **Absents** : Pes_r, Pes_rt, Pes_h, Pes_s, Pes_I, Pes_u, Pes_S, Pes_P, Nm, Pvr_f, Pvr_p, soit onze. **Complet** : Pes_d seul. Les coupes ne tombent pas d'un seul côté : Pes_M et Pes_A y perdent ce qui dessert `G`, Pes_rt, Pes_s et Pes_u ce qui le sert.

`lexique.md`, colonne de statut :

| Ligne | Ancien | Nouveau |
|---|---|---|
| 787 | `` hypothèse, non admise ; sert qui suspend `` | `` hypothèse, non admise ; sert qui suspend ; ni `G` ni `¬G` n’en tire rien ; camp : NON CONTRÔLÉ `` |
| 788 | `` hypothèse, non admise ; contre `G` sur ces tables `` | `` hypothèse, non admise ; contre `G` sur ces tables ; sert le naturaliste ou les deux membres sans thèse, selon la convention ; camp : NON CONTRÔLÉ `` |
| 789 | `` hypothèse, non admise ; qui suspend, puis `¬G` `` | `` hypothèse, non admise ; qui suspend d’abord, `¬G` ensuite, contre `G` ; camp : NON CONTRÔLÉ `` |
| 790 | `` hypothèse, non admise ; contre qui suspend sur ces tables, et entre `G` et `¬G` pour `¬G` `` | `` hypothèse, non admise ; contre qui suspend sur ces tables, et entre `G` et `¬G` pour `¬G` ; camp de principe non établi : NON CONTRÔLÉ `` |
| 791 | `` hypothèse, non admise ; aucun camp trouvé `` | `` hypothèse, non admise ; aucun camp trouvé, faute d’ordre : NON CONTRÔLÉ `` |
| 792 | `` hypothèse, non admise ; contre `G` sur ces tables `` | `` hypothèse, non admise ; contre `G` sur ces tables ; en principe, chaque camp peut l’invoquer : NON CONTRÔLÉ `` |
| 793 | `` hypothèse, non admise ; qui suspend `` | `` hypothèse, non admise ; qui suspend ; contre `G` ; camp : NON CONTRÔLÉ `` |
| 794 | `` hypothèse, non admise ; `G` `` | `` hypothèse, non admise ; `G`, le théiste d’abord ; contre qui suspend ; camp : NON CONTRÔLÉ `` |
| 795 | `` hypothèse, non admise ; aucun camp, classes réunies ; qui suspend sur la métaphysique seule `` | `` hypothèse, non admise ; aucun camp, classes réunies ; qui suspend sur la métaphysique seule : NON CONTRÔLÉ `` |
| 796 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; le sceptique, ou le nécessitariste sous D-23 large ; camp : NON CONTRÔLÉ `` |
| 797 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; `G` (le théiste) ; camp : NON CONTRÔLÉ `` |
| 798 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; qui suspend ; entre `G` et `¬G`, `¬G` ; camp : NON CONTRÔLÉ `` |
| 799 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; `G` ; ne range ni le sceptique ni le moraliste ; l’inverse si un autre tenait `¬G` par Pr ; camp : NON CONTRÔLÉ `` |
| 800 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; qui suspend ; rien entre `G` et `¬G` ; à refaire après C-17 ; camp : NON CONTRÔLÉ `` |
| 801 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; `G` sur ces tables, et le moraliste ; camp : NON CONTRÔLÉ `` |
| 802 | `` hypothèse, signée de personne ; camp instable `` | `` hypothèse, signée de personne ; camp instable, `¬G` au brouillon, égalité ou `G` après corrections ; contre qui suspend : NON CONTRÔLÉ `` |
| 803 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; qui suspend ; camp : NON CONTRÔLÉ `` |
| 804 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; `G` et `¬G` à égalité ; camp : NON CONTRÔLÉ `` |
| 805 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; camp celui de la règle jointe : NON CONTRÔLÉ `` |
| 806 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; camp celui de la règle jointe : NON CONTRÔLÉ `` |
| 807 | `` hypothèse, signée de personne `` | `` hypothèse, signée de personne ; camp celui de la règle jointe : NON CONTRÔLÉ `` |
| 808 | `` camp celui de R `` | `` camp celui de R ; seul, aucun : NON CONTRÔLÉ `` |

### G-3. Réserve C-39 absente hors des lignes de compte

Gravité : **bloquante**. Les lignes 667 à 677 portent la réserve. Les autres lignes qui donnent un compte ou un rang tiré de `couts.md` ne la portent pas, et 29 d'entre elles disent C-39 « non reportée » alors que les cinq fiches ont été mises à jour avant `f65ca87` (`5158c54` à `f720d0f`) et que `couts.md` ne l'a pas été depuis `2eef1b9`. Que ces mises à jour couvrent toute C-39 : NON CONTRÔLÉ.

- `socle/registre.md`, l. 349 à 371, 494 à 499 (une fois par ligne)
  - ancien : `` C-39 non reportée, plusieurs en partie ``
  - nouveau : `` C-39 portée dans les fiches (en entier ou non : NON CONTRÔLÉ), non dans couts.md : réserve sur tout compte tiré de couts.md ; plusieurs en partie ``
- `socle/registre.md`, l. 500
  - ancien : `` NON TRANCHÉ ; en attente de l’utilisateur ``
  - nouveau : `` NON TRANCHÉ ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `socle/registre.md`, l. 502
  - ancien : `` NON TRANCHÉ ; en attente de l’utilisateur ``
  - nouveau : `` NON TRANCHÉ ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `socle/registre.md`, l. 503
  - ancien : `` NON TRANCHÉ ; en attente de l’utilisateur ``
  - nouveau : `` NON TRANCHÉ ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `socle/registre.md`, l. 505
  - ancien : `` NON TRANCHÉ ; en attente de l’utilisateur ``
  - nouveau : `` NON TRANCHÉ ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `socle/registre.md`, l. 507
  - ancien : `` PROVISOIRE, option (a) ; (c) à l’utilisateur ; en attente de l’utilisateur ``
  - nouveau : `` PROVISOIRE, option (a) ; (c) à l’utilisateur ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `socle/registre.md`, l. 510
  - ancien : `` (Np_r et Lj_n ; lecture des groupes) ; en attente de l’utilisateur ``
  - nouveau : `` (Np_r et Lj_n ; lecture des groupes) ; en attente de l’utilisateur ; comptes tirés de couts.md, non accordé aux fiches mises à jour (C-39) ``
- `lexique.md`, l. 522
  - ancien : `` 12 coûts communs aux cinq, tous épistémiques ; 20 sans le moraliste ``
  - nouveau : `` 12 coûts communs aux cinq, tous épistémiques ; 20 sans le moraliste ; sous réserve de C-39 ``

### G-4. M9-6 : un texte remplacé depuis, puis contredit dans la même case

Gravité : **bloquante**. La ligne recopie l'ancien texte de la décision (rangs « à refaire […] avant d'être écrits »), puis dit qu'ils sont refaits. Le commit `320cd94` a récrit cette phrase dans [les décisions](../../../methode/decisions-provisoires.md), section M9 ; son nouveau texte dit « chaque règle écrite », quand six seulement sont refaites, d'où un remplacement qui ne le recopie pas. `rank9.py` retrouve les douze lignes de rangs (Pes_n, Pes_M, Pes_E, Pes_X, Pes_A, Pes_Q sur les lignes 7 et 8, les 77 bifurcations) ; les rangs « sur les 45 communes » et les camps ne sont pas refaits.

- `socle/registre.md`, l. 506
  - ancien : `` les rangs que chaque règle écrite donnerait sont à refaire par script sur les corrections définitives avant d'être écrits. ``
  - nouveau : `` les rangs que six des règles écrites donneraient (Pes_n, Pes_M, Pes_E, Pes_X, Pes_A, Pes_Q) sont refaits par script sur les lignes 7 et 8 ([hypotheses](../modules/m9/hypotheses.md)) et retrouvés par un second script ([relecture](../modules/m9/tour2/verificateur-registre.md)), sauf ceux des 45 communes, NON CONTRÔLÉS ; les lignes « Camp » de ces règles ne sont pas refaites. ``
- `socle/registre.md`, l. 506
  - ancien : ``  D’après le module, les rangs sont depuis refaits par script sur les lignes 7 et 8, les lignes « Camp » ne l’étant pas : NON CONTRÔLÉ ([hypotheses](../modules/m9/hypotheses.md)). ``
  - nouveau : (rien : supprimer)

### G-5. Lignes 10 et 11 dites « NON CONTRÔLÉ par un autre »

Gravité : **bloquante**. Mon recontrôle avait déjà retrouvé les totaux et les classes des lignes 10 et 11, avant le rétablissement de R-3 (nécessitariste 84 dont 16 métaphysiques, 79 dont 11). `recount9.py` les retrouve après, avec les lignes 7 et 8. Le niveau de contrôle inscrit n'est donc pas celui de mes fichiers. « Un autre » veut dire un autre script ; le modèle est le même, et les cellules ne sont pas relues.

- `socle/registre.md`, l. 505
  - ancien : `` les lignes 10 et 11 sont, d’après le module, refaites après révisions par le script du formalisateur, sans contrôle par un autre ([resultats](../modules/m9/resultats.md) ; la section M9 des décisions les dit non refaites). ``
  - nouveau : `` les lignes 10 et 11 sont refaites après révisions par le script du formalisateur ([resultats](../modules/m9/resultats.md)) et retrouvées par un second script, sur couts.md tel quel ([relecture](../modules/m9/tour2/verificateur-registre.md)) ; le point M9-5 des décisions les dit encore non refaites. ``
- `socle/registre.md`, l. 676
  - ancien : `` retrouve les lignes 1, 7, 8 et 9 (avant le rétablissement de R-3) ; lignes 10 et 11 refaites par le formalisateur après révisions, NON CONTRÔLÉ par un autre ``
  - nouveau : `` retrouve les lignes 1 et 7 à 11 (avant le rétablissement de R-3) ; lignes 7, 8, 10 et 11 retrouvées après, par un second script, sur couts.md tel quel ([relecture](../modules/m9/tour2/verificateur-registre.md)) ; cellules non relues une à une, NON CONTRÔLÉ ``

### G-6. C9-7 : un seul rapport donné, celui où le sceptique est dernier

Gravité : **bloquante**. Le module donne plusieurs rapports et dit que le premier rang en dépend ([resultats](../resultats.md), C9-7). Le registre ne garde que les coûts sur des réponses, par réponse, où le sceptique a le rapport le plus bas des cinq sous D-23 étroite (1,00). Sous « total par réponse », il a le plus élevé (15,25). Écrire l'un sans l'autre ne traite pas les cinq positions à la même mesure. Les valeurs ajoutées ici sont celles du module : le total par réponse est retrouvé par `recount9.py`, le quotient sur non-réponse à la main, le surplus n'est pas refait.

- `socle/registre.md`, l. 673
  - ancien : `` 1,02, 0,97, 1,17, 1,00, 1,11 (large). Le premier rang dépend lui aussi de la convention. ``
  - nouveau : `` 1,02, 0,97, 1,17, 1,00, 1,11 (large). Total par réponse : 1,69, 2,11, 4,58, 15,25, 5,78 (étroite) ; 1,55, 1,97, 4,58, 15,25, 5,78 (large). Coûts épistémiques sur non-réponse, par non-réponse : 0,92, 0,92, 0,79, 0,78, 0,98. Le surplus du module, 8, 7, 16, 22, 21, n’est pas recontrôlé. Le premier rang dépend lui aussi de la convention : sous « total par réponse », c’est le sceptique. ``

### G-7. Contrôles faits depuis sur C9-1, C9-3, C9-6 et C9-7

Gravité : **mineure**. Ces mentions étaient justes à `f65ca87`. `recount9.py` et `extra9.py` retrouvent depuis les valeurs d'après R-3 (section 3). La mention sur les 266 cellules omet ce que le tour 1 a relu, et que les 266 sont hors M8 ([tour 1](../tour1/verificateur.md) l. 76 ; [contrôles](verificateur-controles.md) l. 47).

- `socle/registre.md`, l. 667
  - ancien : `` rétabli ensuite, report non recontrôlé. NON CONTRÔLÉ : la relecture des 266 cellules contre les fiches ``
  - nouveau : `` rétabli ensuite ; totaux et classes retrouvés après ce report par un second script ([relecture](../modules/m9/tour2/verificateur-registre.md)). NON CONTRÔLÉ : la relecture entière, contre les fiches, des 266 cellules hors M8 (40 tirées au sort et 49 autres relues au tour 1) ``
- `socle/registre.md`, l. 669
  - ancien : `` la liste après R-3 et sous D-23 large n’est pas recontrôlée ``
  - nouveau : `` les listes après R-3, sous les deux lectures, sont retrouvées par un second script ([relecture](../modules/m9/tour2/verificateur-registre.md)) ``
- `socle/registre.md`, l. 672
  - ancien : `` les valeurs d’après R-3 ne sont pas recontrôlées ``
  - nouveau : `` les valeurs d’après R-3 sont retrouvées par un second script, sauf M9-3 (b) avec M9-5 (c) ([relecture](../modules/m9/tour2/verificateur-registre.md)) ``
- `socle/registre.md`, l. 673
  - ancien : `` les valeurs du nécessitariste d’après R-3 ne sont pas recontrôlées ``
  - nouveau : `` les valeurs d’après R-3 sont retrouvées par un second script, sauf le surplus ([relecture](../modules/m9/tour2/verificateur-registre.md)) ``

### G-8. C-38 : l’effet des types ajoutés n’est pas rappelé

Gravité : **mineure**. La ligne donne l'effet des corrections retenues, qui allège qui tient `G`. Le module met à côté l'effet de l'ajout des types ([resultats](../resultats.md) l. 94 à 101), qui charge les trois camps, qui suspend d'abord. Sous M9-5 (c), non tranché, il est inscrit à la ligne 505 seulement.

- `socle/registre.md`, l. 677
  - ancien : `` Les corrections retenues allègent qui tient `G` et chargent qui tient `¬G`, sous les deux lectures. ``
  - nouveau : `` Les corrections retenues allègent qui tient `G` et chargent qui tient `¬G`, sous les deux lectures. Ajouter tous les types, non tranché (M9-5 (c)), charge les trois : +17, +11, +41. ``

### G-9. C9-1, C9-5 et C9-6 : motifs et réserves omis

Gravité : **mineure**. C9-1 : le module donne le nombre de réponses et de non-réponses, sans lequel les totaux se lisent mal. C9-5 : la ligne dit pourquoi la liste est courte, non que le module refuse d'en faire une règle. C9-6 : la série « 1, 4 » laisse croire que ces unités s'ajoutent toutes au total ; le « 1 » du théiste (Pt) est déjà dans ses 57, et l'une des quatre du nécessitariste (Or_KC, sous condition) n'est pas comptée ([resultats](../resultats.md) l. 217).

- `socle/registre.md`, l. 667
  - ancien : `` existentiels, non probants, à part, 7, 7, 6, 21, 8. ``
  - nouveau : `` existentiels, non probants, à part, 7, 7, 6, 21, 8 ; réponses 49, 36, 12, 4, 9, non-réponses 25, 36, 52, 73, 43. ``
- `socle/registre.md`, l. 671
  - ancien : `` Ce n’est pas un appui pour `¬G`, et dire ``
  - nouveau : `` « Qui suspend n’admet rien : il a rarement un coût métaphysique. Ce n’est pas une règle. » Ce n’est pas un appui pour `¬G`, et dire ``
- `socle/registre.md`, l. 672
  - ancien : `` métaphysiques sur une condition, une conjonction ou un énoncé voisin nié 1, 4, 0, 0, 0. ``
  - nouveau : `` métaphysiques sur une condition, une conjonction ou un énoncé voisin nié 1, 4, 0, 0, 0 (la première, sur Pt, est déjà dans les 57 ; la quatrième des quatre, Or_KC sous condition, n’est pas comptée au total). ``

### G-10. Ligne des totaux : réserves et source

Gravité : **mineure**. Deux réserves du module manquent : les conjonctions niées ne sont pas relevées chez le naturaliste et le moraliste ([resultats](../resultats.md) l. 68) ; la lecture « une phrase » n'est pas faite chez les quatre autres (l. 65). Les nombres de la ligne 6 n'ont pas de source nommée : ils sont dans [les contrôles](verificateur-controles.md) l. 32.

- `socle/registre.md`, l. 676
  - ancien : `` 74, 67, 55, 61, 52 (ligne 8) ; une phrase pour plusieurs énoncés : moraliste 51 ou 52, ou 76 ou 77. ``
  - nouveau : `` 74, 67, 55, 61, 52 (ligne 8), celles du naturaliste et du moraliste n’étant pas relevées ; une phrase pour plusieurs énoncés : moraliste 51 ou 52, ou 76 ou 77, la même lecture n’étant pas faite chez les quatre autres : aucun total du moraliste ne se compare avant. ``
- `socle/registre.md`, l. 676
  - ancien : `` ligne 6 du débat avant révisions, 75, 68, 54, 60, 52 ``
  - nouveau : `` ligne 6 du débat avant révisions, 75, 68, 54, 60, 52 ([contrôles](../modules/m9/tour2/verificateur-controles.md) l. 32) ``

### G-11. « Aucun terme premier nouveau », et deux phrases perdues

Gravité : **mineure**. « Déclaré par le module » laisse croire que le module en parle. Il n'en dit rien pour D69 à D74 : la seule occurrence de « terme premier » est à [bilan](../bilan.md) l. 40, pour M9-9 (b). À la main, je n'en trouve aucun de signalé ; « position », « cohérente » et « coût » viennent du sommaire, « sans définition » ([definitions](../definitions.md) l. 18). En D71 et D72, deux phrases du module qui limitent la définition manquent. Les nombres de lignes en D72 datent d'avant la mise à jour des fiches (239, 221, 227, 194 et 100 à `320cd94`, même motif de recherche).

- `socle/registre.md`, l. 494 à 499 (une fois par ligne)
  - ancien : `` aucun terme premier nouveau déclaré par le module ``
  - nouveau : `` terme premier nouveau : aucun d’après le formalisateur, le module n’en dit rien, NON CONTRÔLÉ ``
- `socle/registre.md`, l. 496
  - ancien : `` « non contrôlée » n’est pas « incohérente ». ``
  - nouveau : `` « non contrôlée » n’est pas « incohérente ». Être compatible en tenant peu n’est pas un mérite. ``
- `socle/registre.md`, l. 497
  - ancien : `` qui avoue beaucoup a une longue liste. ``
  - nouveau : `` qui avoue beaucoup a une longue liste ; la longueur d’une liste mesure aussi la franchise et le nombre de tours. ``
- `socle/registre.md`, l. 497
  - ancien : `` lignes de module, comptées par script, code 0 ``
  - nouveau : `` lignes de module, comptées par script, code 0, avant la mise à jour des fiches ; 239, 221, 227, 194 et 100 depuis ``

### G-12. Statuts et camps des lignes 365 à 370, statut de C9-8 et C9-9

Gravité : **mineure**. Pes_S, Pes_P, Nm, Pvr_f et Pvr_p ne sont pas des règles de pesée : le module les range sous « Ce qu'on doit faire quand rien ne départage, et le passage à la vérité ». La contradiction pratique de Pes_S et Pes_P est écrite chez la première seule. Les six camps n'ont pas la mention NON CONTRÔLÉ des lignes 349 à 364. C9-8 (citations) et C9-9 (vrai par le sens des mots) ne dépendent pas de la convention de compte M9-2.

- `socle/registre.md`, l. 365
  - ancien : `` non admise ; règle de pesée ; M9 n’en retient aucune. Inscrite par paire ``
  - nouveau : `` non admise ; n’est pas une règle de pesée : dit quoi faire quand rien ne départage ; M9 n’en retient aucune. Inscrite par paire ``
- `socle/registre.md`, l. 366
  - ancien : `` non admise ; règle de pesée ; M9 n’en retient aucune. Inscrite par paire ``
  - nouveau : `` non admise ; n’est pas une règle de pesée : dit quoi faire quand rien ne départage ; M9 n’en retient aucune. Inscrite par paire ``
- `socle/registre.md`, l. 367
  - ancien : `` non admise ; règle de pesée ; M9 n’en retient aucune. Inscrite par paire ``
  - nouveau : `` non admise ; n’est pas une règle de pesée : dit laquelle tenir une fois les coûts comparés ; M9 n’en retient aucune. Inscrite par paire ``
- `socle/registre.md`, l. 368
  - ancien : `` non admise ; règle de pesée ; M9 n’en retient aucune. Inscrite par paire ``
  - nouveau : `` non admise ; n’est pas une règle de pesée : passage du coût à la croyance ou à la préférence ; M9 n’en retient aucune. Inscrite par paire ``
- `socle/registre.md`, l. 369
  - ancien : `` non admise ; règle de pesée ; M9 n’en retient aucune. Inscrite par paire ``
  - nouveau : `` non admise ; n’est pas une règle de pesée : passage du coût à la croyance ou à la préférence ; M9 n’en retient aucune. Inscrite par paire ``
- `socle/registre.md`, l. 365
  - ancien : `` Camp : qui suspend. ``
  - nouveau : `` Camp : qui suspend : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 366
  - ancien : `` Camp : `G` et `¬G` à égalité. ``
  - nouveau : `` Se contredit en pratique avec Pes_S : l’une permet, l’autre oblige. Camp : `G` et `¬G` à égalité : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 367
  - ancien : `` deux devoirs incompatibles à égalité. ``
  - nouveau : `` deux devoirs incompatibles à égalité : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 368
  - ancien : `` « plus crédible » n’a pas de mesure dans le cadre. ``
  - nouveau : `` « plus crédible » n’a pas de mesure dans le cadre : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 369
  - ancien : `` Camp : celui de la règle jointe. ``
  - nouveau : `` Camp : celui de la règle jointe : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 370
  - ancien : `` Camp : celui de la règle R ; seul, aucun. ``
  - nouveau : `` Camp : celui de la règle R ; seul, aucun : NON CONTRÔLÉ. ``
- `socle/registre.md`, l. 674
  - ancien : `` , sous convention non tranchée (M9-2) ``
  - nouveau : (rien : supprimer)
- `socle/registre.md`, l. 675
  - ancien : `` , sous convention non tranchée (M9-2) ``
  - nouveau : (rien : supprimer)

### G-13. Pes_Q et Pes_X : un avantage omis, un constat périmé

Gravité : **mineure**. Pes_Q : le module dit que laisser 25 bifurcations hors du compte **avantage** le moraliste ([hypotheses](../hypotheses.md) l. 101) ; le registre garde le fait sans l'effet. Pes_X : « l'existentiel seul ne range presque rien » date d'avant C-20 ; le module donne lui-même 6, 7, 7, 8 et 21 (l. 76), et la phrase est à corriger aux deux endroits.

- `socle/registre.md`, l. 356
  - ancien : `` 25 bifurcations sans ligne ne sont pas comptées au moraliste. ``
  - nouveau : `` 25 bifurcations sans ligne ne sont pas comptées au moraliste, ce qui l’avantage. ``
- `socle/registre.md`, l. 354
  - ancien : `` l’existentiel seul ne range presque rien ``
  - nouveau : `` l’existentiel seul (7, 7, 6, 21, 8) charge le sceptique depuis C-20 ``
- `modules/m9/hypotheses.md`, l. 80
  - ancien : `` l'existentiel seul ne range presque rien. ``
  - nouveau : `` l'existentiel seul (7, 7, 6, 21, 8) charge le sceptique depuis C-20. ``

### G-14. D-23 et M9-2 : citation absente, écart refait omis

Gravité : **mineure**. D-23 : « cité tel quel » annonce un texte qui n'y est pas. « La ligne 6 de D.6 » n'a pas de renvoi, dans un fichier où D.6 n'existe pas. M9-2 : l'écart sur la ligne 7 (R-12), 28, 23, 36, est dans [bilan](../bilan.md) l. 33 et manque ; seul celui du brouillon est inscrit.

- `socle/registre.md`, l. 500
  - ancien : `` Le texte de D-23 est cité tel quel (C-3) : il dit ``
  - nouveau : `` Le texte de D-23, cité tel quel (C-3) : « une existence, un `G` ou un `¬G` que la position de qui refuse contient déjà est compté une fois ». Il dit ``
- `socle/registre.md`, l. 500
  - ancien : `` est la ligne 6 de D.6 » ``
  - nouveau : `` est la ligne 6 de D.6 » ([débat](../modules/m9/debat.md), avant révisions) ``
- `socle/registre.md`, l. 502
  - ancien : `` écart du théiste au naturaliste : 33, 27, 37. ``
  - nouveau : `` écart du théiste au naturaliste : 33, 27, 37 au brouillon ; 28, 23, 36 sur la ligne 7. ``

### G-15. Introduction du registre : points laissés à l’utilisateur

Gravité : **mineure**. M9-6 est inscrit « non tranché » (l. 506) et manque à la liste des points non tranchés. M9-7 (c) et le terme de M9-9 reviennent aussi à l'utilisateur ([bilan](../bilan.md) l. 38 et 40).

- `socle/registre.md`, l. 16
  - ancien : `` M9-5, M9-9 et deux sous-points de M9-10 ne sont pas tranchés, M9-4, M9-6 et M9-8 revenant à l’utilisateur. ``
  - nouveau : `` M9-5, M9-6, M9-9 et deux sous-points de M9-10 ne sont pas tranchés, M9-4, M9-6, M9-7 (c), M9-8 et le terme de M9-9 revenant à l’utilisateur. ``

### G-16. Lexique : branches et homonymes manquants

Gravité : **mineure**. Six points donnent leur seule option retenue ou leurs sous-points sans branches, quand M9-2, M9-3, M9-4 et M9-9 les ont toutes. Le texte des branches vient de [bilan](../bilan.md) l. 32, 36, 38, 41 et 42. L'introduction n'annonce pas les homonymes `R` et `K` de Pvr_R, ni R-1 à R-22 de M9, à côté des `R-1` à `R-20` de M7 qu'elle cite.

- `lexique.md`, l. 320
  - ancien : `` (a) les cinq et les positions nommées par un module, par paires entières ``
  - nouveau : `` (a) les cinq et les positions nommées par un module, par paires entières ; (b) les cinq ; (c) toute combinaison sur une liste courte ``
- `lexique.md`, l. 324
  - ancien : `` trois sous-points : le critère ; le type ``
  - nouveau : `` trois sous-points : le critère, (a) laissées telles, (b) typées par le tenant, (c) par le vérificateur avec le critère de M6 ; le type ``
- `lexique.md`, l. 326
  - ancien : `` (a) montré à part, jamais compté ; (c) ``
  - nouveau : `` (a) montré à part, jamais compté ; (b) ôté ; (c) ``
- `lexique.md`, l. 329
  - ancien : `` (a) les 77 groupées, corrigées ; ``
  - nouveau : `` (a) les 77 groupées, corrigées ; (b) une par énoncé ; (c) une par module ; ``
- `lexique.md`, l. 330
  - ancien : `` (a) à part, avec la réplique du visé ``
  - nouveau : `` (a) à part, avec la réplique du visé ; (b) comptées si reconnues ; (c) toutes ``
- `lexique.md`, l. 16
  - ancien : `` (é), (l), (p) des branches de D-23 de M8. ``
  - nouveau : `` (é), (l), (p) des branches de D-23 de M8 ; `R` et `K`, dans Pvr_R, une règle de pesée et une convention de compte ; `R-1` à `R-22` les points du recontrôle de M9. ``

### G-17. Lignes périmées du module

Gravité : **mineure**. Le module se dit encore hors du registre, ou non contrôlé là où il l'est. R-21 reste ouvert : 147, 136, 153, 120 et 48 retrouvés une fois de plus sur les fiches de `2e25d40`, 140, 127, 153, 119 et 47 jamais, cause inconnue. Les trois renvois « registre l. N » au-delà de la ligne 348 sont décalés par les insertions ; ceux d'avant ne bougent pas. **Signalé seulement, réservé à l'orchestrateur** : la ligne « État » de [index](../index.md) l. 16 dit encore « Ni débattu, ni contrôlé, ni inscrit au registre ».

- `modules/m9/bilan.md`, l. 14
  - ancien : `` sans contrôle du report par un autre. Rien n'est inscrit au registre. ``
  - nouveau : `` [recontrôlées](tour2/verificateur-recontrole.md) ; les relevés R-1 à R-22 de ce recontrôle sont reportés depuis, sans contrôle de ce second report, sauf pour les totaux ([relecture](tour2/verificateur-registre.md)). Inscrit au [registre](../../socle/registre.md) et au [lexique](../../lexique.md) à titre provisoire ; rien n'est admis. ``
- `modules/m9/bilan.md`, l. 50
  - ancien : `` Contrôlées jusqu'à M7 seulement, dans la borne ; les modèles de M8 sont faits à la main par les membres. ``
  - nouveau : `` Au brouillon, contrôlées jusqu'à M7 seulement, les modèles de M8 étant faits à la main par les membres ; depuis, le [vérificateur](tour1/verificateur.md) donne un modèle dans la borne pour chacune des cinq, M8 compris ; P2, P9, P2-A et P2-B, récrites après corrections, ne sont pas relancées : NON CONTRÔLÉ. ``
- `modules/m9/bilan.md`, l. 119
  - ancien : `` | **non reportée** | ``
  - nouveau : `` | reportée dans population/, non dans couts.md | ``
- `modules/m9/bilan.md`, l. 119
  - ancien : `` elle modifie population/, hors du périmètre de ce report ; les contradictions ``
  - nouveau : `` les fiches sont mises à jour après ce report ; les colonnes de couts.md ne leur sont pas accordées ; à relire, les contradictions ``
- `modules/m9/bilan.md`, l. 119
  - ancien : `` M l. 208) restent | ``
  - nouveau : `` M l. 208) : levée NON CONTRÔLÉE | ``
- `modules/m9/bilan.md`, l. 123
  - ancien : `` les lignes 10 et 11 (mon script, sans second contrôleur) ;  ``
  - nouveau : `` les cellules des lignes 10 et 11 (totaux [retrouvés](tour2/verificateur-registre.md) par un second script) ;  ``
- `modules/m9/definitions.md`, l. 14
  - ancien : `` Elles ne sont pas inscrites au registre : ce brouillon ne le modifie pas. ``
  - nouveau : `` Elles sont inscrites au [registre](../../socle/registre.md) à titre provisoire, non admises. ``
- `modules/m9/hypotheses.md`, l. 14
  - ancien : `` ils ne sont pas au registre. ``
  - nouveau : `` ils sont au [registre](../../socle/registre.md), à titre provisoire. ``
- `modules/m9/premisses.md`, l. 29
  - ancien : `` écart signalé, non résolu (R-21). ``
  - nouveau : `` écart signalé, non résolu, cause inconnue (R-21) ; ces nombres datent d'avant la mise à jour des fiches. ``
- `modules/m9/premisses.md`, l. 47
  - ancien : `` l. 633 ``
  - nouveau : `` l. 686 ``
- `modules/m9/premisses.md`, l. 110
  - ancien : `` l. 467 ``
  - nouveau : `` l. 490 ``
- `modules/m9/premisses.md`, l. 111
  - ancien : `` l. 425, l. 465 ``
  - nouveau : `` l. 448, l. 488 ``
- `modules/m9/index.md`, l. 60
  - ancien : `` | hors du rôle du formalisateur | ``
  - nouveau : `` | hors du rôle du formalisateur ; fait au [tour 1](tour1/verificateur.md) ; P2, P9, P2-A et P2-B, récrites depuis, NON CONTRÔLÉES | ``

## 7. Non contrôlé

- **Le sens des cellules.** Mes scripts comptent `couts.md` ; ils ne disent pas que chaque type écrit est celui de la fiche. La relecture entière des 266 cellules hors M8 : NON CONTRÔLÉ. Après la mise à jour des fiches, tout compte est à refaire une fois `couts.md` accordé.
- **Les camps des règles**, au registre, au lexique et dans le module : comparés entre eux, non recalculés.
- M9-3 (c) ; M9-3 (b) avec M9-5 (c) d'après R-3 ; D-23 (p) ; « une phrase » chez les quatre autres ; les conjonctions niées du naturaliste et du moraliste ; le surplus de C9-7 ; les rangs sur les 45 communes.
- La cause de l'écart R-21.
- Que les mises à jour des fiches couvrent toute C-39, dont les trois contradictions de [bilan](../bilan.md) l. 119.
- Les modèles de P2, P9, P2-A et P2-B après corrections ; aucun modèle relancé ici.
- Le sens des citations de C9-8. Les textes des refus et des prix, lus à l'œil seulement.
- La section M9 des [annexes](../../../annexes/verifications.md) : non lue en entier, consultée par recherche ciblée.
- **Je suis le même modèle que le formalisateur et que les vérificateurs précédents**, et `recount9.py` reprend la bibliothèque de mon recontrôle : un accord entre nous n'est pas une confirmation indépendante.
