---
title: "Question de Dieu : M8, second tour, vérificateur formel, registre"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, silence, attributs, verification]
status: draft
updated: 2026-12-24
---

# M8, registre et lexique

Commit relu : `85c0cdc` ; les numéros de ligne sont les siens. « Sert » : route valide, modèle commun, aucune prémisse superflue. Une route valide n'accrédite aucune de ses prémisses. Je rapporte ; je ne tranche aucun point de fond et ne conclus ni sur `G` ni sur `¬G`.

## Synthèse

1. Complétude : tenue dans les deux sens. Aucun énoncé en attente n'a de ligne d'hypothèse.
2. Statuts : aucune entrée n'admet une hypothèse, aucun résultat « sous hypothèses » n'est dit établi. M8-1, M8-4, M8-6, M8-7 et D-4 sont inscrits non tranchés, avec leurs branches ; M8-8 a KM (a) seule.
3. Fidélité : énoncés, refus et coûts conformes, sauf Nat et Lib (G-1), SG_S et ses sœurs (G-2), Cm (G-4). Symétrie : deux phrases du module sur ce que donne un refus manquent (G-3).
4. Bornes : la même mention sur les 23 lignes de résultats ; fausse pour L22, le lemme et son miroir (G-5).
5. T104 (d) et T107 (d) sont contrôlées par script et valides (G-7).
6. 18 corrections, 5 bloquantes et 13 mineures, en 62 remplacements ; chaque ancien texte se trouve une fois et une seule dans la ligne nommée (script).

## 1. Attentes

Écrites avant tout lancement de script, dans un fichier à part (sha256 `d7e0d9432d5aed5234acec6394c6e9b894236c4021bd6f8132c4176e4e924c7e`). La première moitié du diff du registre et le diff du lexique avaient déjà été lus à l'œil : les attentes ne sont donc pas aveugles.

| Attente | Sort |
|---|---|
| A1. Les 21 numéros L22, D59 à D68 et T97 à T107 ont chacun une ligne au registre et au lexique ; les parties (a) à (d) y sont nommées | tenue ; mais ils sont 22 : erreur de compte dans mon attente |
| A2. Tout nom de la table des camps de `hypotheses.md` a une ligne aux deux fichiers ; aucun surnuméraire | tenue ; Bvm_e, Vg_m, SG_T, SG_E sont dans la ligne de leur sœur |
| A3. Aucun énoncé en attente (Pem, Nmq, Cpe, Dme, Cmp, Sans_E, Avec_E, Ign_c, Mc_c, Excr, Ncr, KM (b), S2, S3) n'a de ligne d'hypothèse | tenue |
| A4. Le camp et le « avec » de chaque ligne sont ceux du module, au caractère près | **démentie** : le camp propre de Nmx manque aux deux fichiers (G-10) |
| A5. Colonnes constantes, liens valides, ni tiret cadratin ni emoji | tenue |
| A6. Tout nombre écrit pour les contrôles se retrouve dans un de mes rapports | tenue : 56 énoncés, 48 noms, 1500 structures, bornes |
| A7. `check_m8.py` relancé sort en code 0, avec T104 (d) et T107 (d) passés | tenue |
| A8. La même mention de borne est posée sur L22 et sur le miroir, où elle est fausse | tenue |

## 2. Contrôles et codes de retour

Scripts lancés depuis un dossier temporaire, sur des copies ; aucun script antérieur n'a été modifié ; aucune exécution refusée.

| Script | Code | Résultat |
|---|---|---|
| `check_m8.py` (tour 1) | 0 | 516 contrôles, 0 échec |
| `check_m8_t2.py` (tour 2) | 0 | 1009 contrôles, 0 échec |
| `check_m8_rc.py` (recontrôle) | 0 | 743 contrôles, 0 échec |
| `ctl_reg.py` : complétude, colonnes, liens, caractères ; 108 lignes ajoutées au registre, 120 au lexique | 1 | 11 écarts, tous dans le contrôle des camps : noms coupés à la virgule par mon script, qui comparait aussi trop peu de texte |
| `ctl2.py` : camps comparés ligne entière, phrases du module absentes | 0 | le code ne signale rien : les écarts se lisent dans la sortie ; de là G-3 et G-10 |
| `build.py` : unicité de chaque ancien texte dans sa ligne | 0 | 62 remplacements, 0 écart |
| `ctl_doc.py` : ce fichier relu, anciens textes, liens (ceux des nouveaux textes compris), tirets, emojis | 0 | 62 anciens textes, 0 écart ; un premier lancement, code 1, prenait pour un emoji l'étoile de 𝔑★ |

`ctl2.py` a été écrit après les attentes et après la sortie du premier : c'est un contrôle ajouté après coup. Les quatre scripts de cette relecture n'ont pas été éprouvés par des fautes faites exprès.

## 3. Résultat par résultat : par script, à la main, non contrôlé

D'après mes trois rapports et leurs sorties relancées. « Script » : exhaustif dans la borne (trois choses nommables, une hors domaine, trois situations) ; au-delà, l'énoncé ne tient que par sa preuve, relue à la main.

| Ligne | Résultat | Par script | À la main seulement |
|---|---|---|---|
| 603 | L22 | 1500 structures au hasard, énoncés anciens du script seulement | l'énoncé général |
| 604 | T97 (a), (b) | les quatre modèles ; 𝔑★ | |
| 605 | T98 (a), (b), (c) | M, S, T, E (tour 1) ; `Priv` (tour 2) ; corollaire sur `Laisse` (tour 2, recontrôle) | « pour toute `Ma` » en (c) |
| 606 | T99 (a), (b), (c) | tout ; (c) valide en lecture modale, en causale si `z` est nécessaire | |
| 607 | T100 (a), (b), (c) | tout | |
| 608 | T101 | tout | |
| 609 | T102 (a), (b) | tout | |
| 610 | T103 (a), (b), (c) | tout | |
| 611 | T104 (a) à (d) | tout, **(d) comprise** | |
| 612 | T105 (a) à (d) | tout (tour 1) ; route Cm, KM, Imm_K, Lim_K1o (recontrôle) | |
| 613 | T106 | tout | |
| 614 | T107 (a) à (d) | tout, **les quatre cas de (d) compris** | |
| 615 | route sur l'état | tours 2 et recontrôle | |
| 616, 617 | S1, avec Bvm ou Bvm_p ; Pont_BV | tour 2 ; Bvm_p au recontrôle | |
| 618 à 622 | C-1, Ne-2, C-2, C-3, C-4 | tour 2 | |
| 623 | conclusion bornée | recontrôle | |
| 624 | lemme et miroir | chaque énoncé listé a la propriété dite (recontrôle) | la preuve des deux |
| 625 | extensions non valides | un contre-modèle pour chacune (tour 1) | |

Colonne « toutes vraies par la conclusion » (sœurs) : calculée au recontrôle, quatre cases corrigées (R-2) ; le report de ces corrections n'est pas recontrôlé. T3d, qui fait passer de `¬G` à `□¬G`, est repris des modules antérieurs, non recontrôlé ici.

## 4. Le fait sur T104 (d) et T107 (d)

Le bilan (l. 166) les dit non contrôlées ; mon premier tour (`tour1/verificateur.md`, l. 67 et 72) les dit valides. **Le premier tour a raison.** Sortie relancée, code 0 :

- `ROUTE T104 (d) : Om_E => ~Pier`, aucun contre-modèle ; `COHERENCE T104 (d)` passée ;
- `MODELE T107 (d)`, quatre cas : gratuit et but ; ni gratuit ni but ; gratuit sans but ; but sans gratuit. Tous exacts, et de nouveau au recontrôle.

Le bilan rapportait l'état du script du formalisateur et n'a pas été mis à jour. Corrections : G-7.

## 5. Ce que le formalisateur dit avoir écrit sans contrôle

- **Gloses du lexique** : comparées une à une au module, à la lecture. Conformes, sauf Nat et Lib (G-1), SG_S (G-2), Cm (G-4), VM_P (G-9), Nmx (G-10), signatures (G-16).
- **« Repose sur »** : conforme aux prémisses des routes passées au script, sauf T105 (G-12). La colonne ne porte pas les variantes (formes en `_K` et `_s`, PMM_c, Mm_c, Req causale) nommées dans les énoncés de T99 à T101 : constat, sans correction demandée.
- **Proposants** : quatre lignes disent « non nommé » alors que les fiches ou le module nomment ; Bvm_e est attribuée au moraliste (G-11).
- **Points non tranchés** : M8-1, M8-4, M8-6, M8-7, D-4 (l. 465 à 469) conformes aux décisions, avec ce que sert chaque branche. M8-8 : statut exact, première phrase à corriger (G-14).
- **Thèses à examiner** : section inchangée ; je n'ai trouvé au bilan aucune thèse que M8 ouvre ou ferme.

## 6. Corrections demandées

Les bloquantes d'abord. « Bloquante » : l'entrée dit autre chose que le module ou que mon contrôle, ou ne traite pas les deux camps à la même mesure.

### G-1. Nat et Lib : deux énoncés contraires, un seul écrit

Gravité : **bloquante**

Lib est le refus de Nat (`modules/m8/hypotheses.md`, l. 38 : « Si tu la nies (Lib), tout mal vient d'un choix d'un contingent »). Les deux fichiers donnent sous les deux noms l'énoncé de Nat seul : lu à la lettre, Lib dit le contraire de ce qu'elle dit, et ses camps (l. 192) portent sur le mauvais énoncé.

- `socle/registre.md`, l. 285
  - ancien : `` | Nat, Lib | Une chose mauvaise n'est choisie par aucune chose contingente. | ``
  - nouveau : `` | Nat ; Lib, son refus | Nat : une chose mauvaise n'est choisie par aucune chose contingente. Lib : tout mal vient d'un choix d'un contingent. | ``
- `lexique.md`, l. 677
  - ancien : `` | Une chose mauvaise n'est choisie par aucune chose contingente. | ``
  - nouveau : `` | Nat : une chose mauvaise n'est choisie par aucune chose contingente. Lib, son refus : tout mal vient d'un choix d'un contingent. | ``

### G-2. SG_S, SG_T, SG_E : une condition que leur énoncé n'emploie pas

Gravité : **bloquante**

Le registre et le lexique les suspendent à l'admission de `Sait_e`, `Peut_e`, `Veut_e`. Leur énoncé n'emploie que « souffre », « est lésé », « erre ». Exs et SG_S donnent `G` sans aucun de ces termes (script : `ROUTE ETATs_S`, tour 2 ; `TEXTE B7`, recontrôle ; de même T et E). La table des camps du module (l. 206) ne pose pas la condition, et la ligne Exs du registre non plus. La condition ne vaut que pour KM_e, PM_e, VM_e, Eff_e, vers `¬G` : posée des deux côtés, elle suspend une route vers `G` qui ne l'est pas. L'origine est dans le module, l. 100 (« ces lignes sont des branches »), qui contredit sa l. 206 : à corriger aussi. À la même mesure : Bvm_e (« ce qu'il sait souffrir », « veut que ne souffre rien »), vers `¬G`, emploie deux de ces termes, et sa ligne ne le dit pas.

- `socle/registre.md`, l. 314
  - ancien : `` « ce qui est bon veut que ne souffre rien de ce qu'il sait souffrir ») ``
  - nouveau : `` « ce qui est bon veut que ne souffre rien de ce qu'il sait souffrir » ; cette lecture emploie `Sait_e` et `Veut_e`, non admis) ``
- `socle/registre.md`, l. 313
  - ancien : ``  ; branche : seulement si les termes proposés `Sait_e`, `Peut_e`, `Veut_e` sont admis, et ils ne le sont pas. ``
  - nouveau : ``  ; n'emploie aucun des termes proposés `Sait_e`, `Peut_e`, `Veut_e` et n'attend pas leur admission, à la différence de KM_e, PM_e, VM_e, Eff_e. ``
- `lexique.md`, l. 705
  - ancien : ``  ; branche, termes non admis ; signée de personne ``
  - nouveau : ``  ; signée de personne ``
- `socle/registre.md`, l. 615
  - ancien : ``  ; seulement si les termes proposés sont admis | ``
  - nouveau : ``  ; vers `¬G`, seulement si les termes proposés sont admis ; la sœur Exs, SG_S n'en emploie aucun | ``
- `modules/m8/hypotheses.md`, l. 100
  - ancien : `` ces lignes sont des branches ``
  - nouveau : `` les lignes KM_e, PM_e, VM_e, Eff_e sont des branches ; SG_S, SG_T et SG_E n'emploient aucun de ces termes ``

### G-3. Ce que donne un refus : écrit pour Nk, non pour les ponts

Gravité : **bloquante**

Deux phrases générales du module manquent aux deux fichiers : l. 20 (les énoncés « si `N`, ... » sont vrais si `¬G` : toute leur charge est dans le « si ») et l. 176 (le refus d'un énoncé vrai si `¬G` donne `G` ; celui de Nk donne `¬G`). Sans elles, la ligne Nk dit « Vraie si `G` », et KM, PM, VM, Vg, Vl, Mm, Rpr, Mc, Kall, Imm_K, Imm_C ne disent pas « vraie si `¬G` » (seule Eff le dit). Symétrie (contrainte 4) : la même mention des deux côtés. La seconde moitié est élargie ici aux autres énoncés du miroir ; script : `LEMME miroir` pour SG_S, Nk, Nch, Nmx, Nlo, Njo, Irr_sans, Grt_sans.

- `socle/registre.md`, l. 348
  - ancien : `` Un refus compté « seul » ( ``
  - nouveau : `` `N` = « il existe un être nécessaire ». Les énoncés « si `N`, ... » sont vrais si `¬G` : toute leur charge est dans le « si ». Le refus d'un énoncé vrai si `¬G` donne `G` ; celui d'un énoncé vrai si `G` (Nk, SG_S, Nch, Nmx, Nlo, Njo, Irr_sans, Grt_sans) donne `¬G`. Un refus compté « seul » ( ``

### G-4. Cm : un même énoncé, deux lignes, deux camps

Gravité : **bloquante**

« Dans `r`, un contingent est mauvais » (M5 : registre l. 140, lexique l. 594, « les deux camps ») et « une chose mauvaise de `r` est contingente » (M8) sont le même énoncé. La ligne de M8 lui donne d'autres camps, un autre proposant, et ne renvoie pas à la première, alors que la l. 348 dit que Cm (M5) garde sa ligne. Un lecteur de la seule ligne de M8 ne voit pas qu'elle sert aussi `G`.

- `socle/registre.md`, l. 323
  - ancien : `` | Cm | Une chose mauvaise de `r` est contingente. | ``
  - nouveau : `` | Cm (M5), rappel | Une chose mauvaise de `r` est contingente : même énoncé qu'à la ligne « Cb, Cm » de M5, dont les camps (les deux) demeurent ; ne sont écrits ici que ceux que M8 ajoute. | ``
- `socle/registre.md`, l. 323
  - ancien : `` Proposée au débat de M8 par le nécessitariste ``
  - nouveau : `` Inscrite en M5 (formalisateur) ; reprise au débat de M8 par le nécessitariste ``
- `lexique.md`, l. 715
  - ancien : `` | Une chose mauvaise de `r` est contingente. | ``
  - nouveau : `` | Une chose mauvaise de `r` est contingente : même énoncé que Cm de M5, dont les camps (les deux) demeurent. | ``

### G-5. L22, lemme et miroir : une borne de script posée sur des preuves à la main

Gravité : **bloquante**

La même phrase (trois choses nommables, une hors domaine, trois situations) est sur les 23 lignes de résultats, 603 à 625. Elle est fausse pour L22, dont l'argument général n'est passé à aucun script (`tour2/verificateur-controles.md`, l. 199), et pour la preuve du lemme et du miroir, relue à la main (`tour2/verificateur-recontrole.md`, l. 150). Ce que le script contrôle là est autre chose : 1500 structures au hasard pour L22 ; pour le lemme, la propriété de chaque énoncé listé.

- `socle/registre.md`, l. 603
  - ancien : `` Contrôle du vérificateur, tel qu’il le rapporte ([tour 2](../modules/m8/tour2/verificateur-controles.md), [recontrôle](../modules/m8/tour2/verificateur-recontrole.md)) : borne de trois choses nommables, une hors domaine, trois situations. NON CONTRÔLÉ : la solidité des prémisses, au-delà de la borne, le report de R-1 à R-25 ``
  - nouveau : `` Contrôle du vérificateur ([tour 1](../modules/m8/tour1/verificateur.md)) : preuve générale relue à la main, passée à aucun script ; valeur inchangée sur 1500 structures au hasard, pour les seuls énoncés anciens de son script. NON CONTRÔLÉ par script : L22 en général ; le report de R-1 à R-25 ``
- `socle/registre.md`, l. 624
  - ancien : `` Contrôle du vérificateur, tel qu’il le rapporte ([tour 2](../modules/m8/tour2/verificateur-controles.md), [recontrôle](../modules/m8/tour2/verificateur-recontrole.md)) : borne de trois choses nommables, une hors domaine, trois situations. NON CONTRÔLÉ : la solidité des prémisses, au-delà de la borne, le report de R-1 à R-25 ``
  - nouveau : `` Contrôle du vérificateur ([recontrôle](../modules/m8/tour2/verificateur-recontrole.md)) : preuve du lemme et du miroir relue à la main ; par script, dans la borne de trois choses nommables, une hors domaine, trois situations, chaque énoncé listé a la propriété dite. NON CONTRÔLÉ : la solidité des prémisses, le report de R-1 à R-25 ``

### G-6. T97 à T107 et extensions : le premier tour n'est pas cité

Gravité : **mineure**

Ces lignes renvoient au tour 2 et au recontrôle, alors que leur contrôle principal est au tour 1 (`tour1/verificateur.md`, l. 53 à 74), même borne. Même remplacement sur chacune des douze lignes.

- `socle/registre.md`, l. 604 à 614 et 625, une fois dans chacune
  - ancien : `` ([tour 2](../modules/m8/tour2/verificateur-controles.md), [recontrôle](../modules/m8/tour2/verificateur-recontrole.md)) ``
  - nouveau : `` ([tour 1](../modules/m8/tour1/verificateur.md), [tour 2](../modules/m8/tour2/verificateur-controles.md), [recontrôle](../modules/m8/tour2/verificateur-recontrole.md)) ``

### G-7. T104 (d) et T107 (d) : contrôlées, valides

Gravité : **mineure**

`tour1/verificateur.md`, l. 67 et 72, contrôle mécanique. Relancé : `ROUTE T104 (d) : Om_E => ~Pier`, aucun contre-modèle, avec sa cohérence ; les quatre cas de T107 (d) exacts, au tour 1 et de nouveau au recontrôle. La l. 166 du bilan ne valait que pour le script du formalisateur.

- `socle/registre.md`, l. 611
  - ancien : ``  ; (d) : le bilan (l. 166) dit son encodage non contrôlé ; le vérificateur, tour 1, la dit valide ``
  - nouveau : ``  ; (d) contrôlée par script au tour 1 : valide ``
- `socle/registre.md`, l. 614
  - ancien : ``  ; une partie de (d) : le bilan (l. 166) la dit non contrôlée ; le vérificateur, tour 1, dit les quatre cas exacts ``
  - nouveau : ``  ; les quatre cas de (d) contrôlés par script au tour 1 : exacts ``
- `modules/m8/bilan.md`, l. 166
  - ancien : `` - L'encodage de T104 (d) et une partie de T107 (d). ``
  - nouveau : `` - L'encodage de T104 (d) et une partie de T107 (d) : non contrôlés par le script du formalisateur ; contrôlés et valides chez le [vérificateur](tour1/verificateur.md). ``

### G-8. Lignes périmées

Gravité : **mineure**

Le registre et le lexique ont été mis à jour par le commit relu. L'introduction du registre (l. 16) a un paragraphe pour M7 et aucun pour M8 ; celle du lexique arrête les séries à T96 et L21 et ne dit pas l'emploi de `N` en M8 (il est à la l. 122).

- `modules/m8/bilan.md`, l. 167
  - ancien : `` - Le registre et le lexique ne sont pas mis à jour. ``
  - nouveau : `` - Le registre et le lexique sont mis à jour (commit 85c0cdc), relus par le [vérificateur](tour2/verificateur-registre.md) ; ses corrections sont à reporter. ``
- `socle/registre.md`, l. 16
  - ancien : `` Les résultats de M7 sont dans  ``
  - nouveau : `` Les résultats de M8 sont dans [m8-resultats](../modules/m8/resultats.md), ses définitions dans [m8-definitions](../modules/m8/definitions.md), ses hypothèses dans [m8-hypotheses](../modules/m8/hypotheses.md). Toute entrée marquée « M8 » est provisoire, non ratifiée : aucune définition ni hypothèse de M8 n'est admise, et M8-1, M8-4, M8-6, M8-7 et D-4 ne sont pas tranchés. Les résultats de M7 sont dans  ``
- `lexique.md`, l. 16
  - ancien : `` la série des résultats T0 à T96 ``
  - nouveau : `` la série des résultats T0 à T107 ``
- `lexique.md`, l. 16
  - ancien : `` la série L1 à L21 ``
  - nouveau : `` la série L1 à L22 ``
- `lexique.md`, l. 16
  - ancien : `` `N` est un principe modal et, dans T11, un ensemble de noms ``
  - nouveau : `` `N` est un principe modal, dans T11 un ensemble de noms et, en M8, « il existe un être nécessaire » ``

### G-9. VM_P : Ne-2 ne l'emploie pas

Gravité : **mineure**

Ne-2 a pour prémisses Cm, KM_P, PM_P, VM_B, Eff (`resultats.md`, l. 207). VM_P ne sert que C-1. Origine : la ligne groupée « PM_P, VM_P » du module, l. 209.

- `socle/registre.md`, l. 322
  - ancien : `` PM_P, VM_P : contre un être nécessaire qui est quelqu'un, avec : C-1, Ne-2 ``
  - nouveau : `` VM_P : contre un être nécessaire qui est quelqu'un, avec : C-1 ``
- `lexique.md`, l. 714
  - ancien : `` PM_P, VM_P : contre un être nécessaire qui est quelqu'un, avec : C-1, Ne-2 ``
  - nouveau : `` VM_P : contre un être nécessaire qui est quelqu'un, avec : C-1 ``
- `modules/m8/hypotheses.md`, l. 209
  - ancien : `` | C-1, Ne-2 | ``
  - nouveau : `` | C-1 ; PM_P aussi Ne-2 | ``

### G-10. Nmx : camp propre absent

Gravité : **mineure**

Le module lui en donne un (l. 234 : `G`, avec Mxr). Nlo et Njo ont le leur dans les deux fichiers.

- `socle/registre.md`, l. 337
  - ancien : `` avec : la compagne (Nmx, Nlo, Njo, Rpa, Bpg) | ``
  - nouveau : `` avec : la compagne (Nmx, Nlo, Njo, Rpa, Bpg) ; Nmx : `G`, avec : Mxr | ``
- `lexique.md`, l. 729
  - ancien : `` (Nmx, Nlo, Njo, Rpa, Bpg)) ; ``
  - nouveau : `` (Nmx, Nlo, Njo, Rpa, Bpg) ; Nmx : `G`, avec : Mxr) ; ``

### G-11. Proposants non nommés, alors que les fiches les nomment

Gravité : **mineure**

VM_B, Imm_F et Lim_F2 : le nécessitariste (`tour1/necessitariste.md`, l. 44, 182, 183). Req_m : le moraliste (`tour1/moraliste.md`, l. 39 ; `hypotheses.md`, l. 161). Bvm_e : le naturaliste (`hypotheses.md`, l. 161 ; `tour2/naturaliste.md`, l. 49), non le moraliste. Bvm_p : « proposée au débat par le débat » n'attribue rien ; le module n'en dit pas plus.

- `socle/registre.md`, l. 319
  - ancien : `` Ajoutée au débat de M8 ; proposant non nommé par la liste de provenance du module ``
  - nouveau : `` Proposée au débat de M8 par le nécessitariste ``
- `socle/registre.md`, l. 341
  - ancien : `` Ajoutée au débat de M8 ; proposant non nommé par la liste de provenance du module ``
  - nouveau : `` Proposée au débat de M8 par le nécessitariste ``
- `socle/registre.md`, l. 342
  - ancien : `` Ajoutée au débat de M8 ; proposant non nommé par la liste de provenance du module ``
  - nouveau : `` Proposée au débat de M8 par le nécessitariste ``
- `socle/registre.md`, l. 333
  - ancien : `` Ajoutée au débat de M8 ; proposant non nommé par la liste de provenance du module ``
  - nouveau : `` Forme en Req_m, proposée au débat de M8 par le moraliste ``
- `socle/registre.md`, l. 314
  - ancien : `` Proposée au débat de M8 par le moraliste ``
  - nouveau : `` Proposée au débat de M8 par le moraliste ; Bvm_e, par le naturaliste ``
- `socle/registre.md`, l. 315
  - ancien : `` Proposée au débat de M8 par le débat ``
  - nouveau : `` Issue du débat de M8, sans proposant nommé par le module ``

### G-12. « Repose sur » de T105 : deux routes sans leurs prémisses

Gravité : **mineure**

L'énoncé porte la route Cm, KM, Imm_K, Lim_K1o et, en (c), celle de T55 (i) ; la colonne ne les nomme pas. En (c), le contingent manque aussi.

- `socle/registre.md`, l. 612
  - ancien : `` (c) Cnst, H2_d ; clause M4-2 (a) ``
  - nouveau : `` (c) Cnst, H2_d, un contingent ; ou H3_C, Cnst, Lim_C1c, Lim_C2 ; autre route : Cm, KM, Imm_K, Lim_K1o ; clause M4-2 (a) ``

### G-13. C-2 à C-4 : le titre dit plus que la conclusion

Gravité : **mineure**

Leurs conclusions sont « ne connaît », « ne choisit », « ne vise » ; aucune n'est « n'est pas quelqu'un ». Le lexique (l. 490) le dit bien. La phrase sur les pendants, recopiée à l'identique, ne dit pas que le module n'en donne aucun pour C-3 (`resultats.md`, l. 212).

- `socle/registre.md`, l. 620
  - ancien : `` Contre un être nécessaire qui est quelqu’un, non contre `G` ``
  - nouveau : `` Contre un être nécessaire qui connaît, non contre `G` ``
- `socle/registre.md`, l. 621
  - ancien : `` Contre un être nécessaire qui est quelqu’un, non contre `G` ``
  - nouveau : `` Contre un être nécessaire qui choisit, non contre `G` ``
- `socle/registre.md`, l. 621
  - ancien : `` Pendants : Exm et SG_P pour C-1 et Ne-2 ; pour C-2 et C-4, ``
  - nouveau : `` Pendant : le module n'en donne pas pour C-3 ; il en donne pour C-1 et Ne-2, Exm et SG_P ; pour C-2 et C-4, ``
- `socle/registre.md`, l. 622
  - ancien : `` Contre un être nécessaire qui est quelqu’un, non contre `G` ``
  - nouveau : `` Contre un être nécessaire qui vise, non contre `G` ``

### G-14. M8-8 : l'énoncé s'ouvre sur ce qui n'est pas fait

Gravité : **mineure**

Le statut est exact (KM (a) seule inscrite). L'énoncé commence par « Les deux inscrites », démenti par sa deuxième phrase.

- `socle/registre.md`, l. 470
  - ancien : `` **Les deux inscrites** : ``
  - nouveau : `` **Les deux formes retenues, KM (a) seule inscrite à ce jour** : ``

### G-15. M8-3 : le camp n'est pas dit

Gravité : **mineure**

Les décisions (l. 283 et 299) et le bilan (l. 99) signalent que (a) sert `G` et n'est pas neutre. D66 et T104 la suivent sans le dire, et la l. 468 y renvoie (« compte ici comme en M8-3 »).

- `socle/registre.md`, l. 461
  - ancien : `` Aucune n'est dans D2 (M8-3, (a)). ``
  - nouveau : `` Aucune n'est dans D2 (M8-3, (a), qui n'est pas neutre : elle sert `G` ; (b), avec Cnst et un contingent, servirait `¬G`). ``

### G-16. Signatures : le lexique n'écrit que leur absence, et l'oublie pour Njo

Gravité : **mineure**

Le lexique écrit « signée de personne » là où c'est le cas et n'écrit jamais qui signe les autres. L'absence de mention est donc le seul signe d'une signature, et elle manque pour Njo, signée de personne (registre, l. 339). Dans les lignes Lj_n et Lj_t, « le texte ne fixe pas de signature » parle de la forme logique, non de qui la tient.

- `lexique.md`, l. 731
  - ancien : `` Njo : `G`, avec : Exj) ``
  - nouveau : `` Njo : `G`, avec : Exj) ; Njo signée de personne ``
- `lexique.md`, l. 736
  - ancien : `` NON CONTRÔLÉ : le texte ne fixe pas de signature ``
  - nouveau : `` NON CONTRÔLÉ : le texte ne fixe pas de forme logique ``
- `lexique.md`, l. 737
  - ancien : `` NON CONTRÔLÉ : le texte ne fixe pas de signature ``
  - nouveau : `` NON CONTRÔLÉ : le texte ne fixe pas de forme logique ``

### G-17. Sans_E et Ncr : cités sans dire qu'ils attendent

Gravité : **mineure**

Deux énoncés en attente sont nommés parmi les hypothèses dans la phrase du miroir ; ils n'ont, à raison, pas de ligne.

- `socle/registre.md`, l. 348
  - ancien : `` Sans_E et Ncr sont, notamment, exclues de l'autre ``
  - nouveau : `` Sans_E et Ncr, ces deux derniers en attente et non inscrits, sont, notamment, exclues de l'autre ``
- `socle/registre.md`, l. 624
  - ancien : `` Grt_sans, Sans_E, Ncr. ``
  - nouveau : `` Grt_sans, et Sans_E et Ncr, en attente et non inscrits. ``

### G-18. Renvois et morceaux copiés hors de leur contexte

Gravité : **mineure**

Copiés du module, ils ne désignent plus rien : « table ci-dessous » (l. 284), « les compléments ci-dessus » (l. 341, 342 ; lexique 733, 734), « table plus bas » (l. 606), « Routes ajoutées » (l. 612), « Même provenance. » dans l'énoncé de PM et VM (l. 291, 292 ; lexique 683, 684). Je donne les remplacements où le référent est sûr ; pour les autres, le formalisateur nomme le référent.

- `socle/registre.md`, l. 284
  - ancien : `` **les deux** (table ci-dessous) ``
  - nouveau : `` **les deux** ``
- `socle/registre.md`, l. 291
  - ancien : `` chaque chose `Ma`. Même provenance. | ``
  - nouveau : `` chaque chose `Ma`. | ``
- `socle/registre.md`, l. 292
  - ancien : `` aucune chose `Ma`. Même provenance. | ``
  - nouveau : `` aucune chose `Ma`. | ``
- `lexique.md`, l. 683
  - ancien : `` chaque chose `Ma`. Même provenance. | ``
  - nouveau : `` chaque chose `Ma`. | ``
- `lexique.md`, l. 684
  - ancien : `` aucune chose `Ma`. Même provenance. | ``
  - nouveau : `` aucune chose `Ma`. | ``
- `socle/registre.md`, l. 612
  - ancien : `` Routes C-2 à C-4 : « Routes ajoutées ». ``
  - nouveau : `` Routes C-2 à C-4 : lignes à leur nom, plus bas. ``

## 7. Non contrôlé

- La solidité de toute prémisse ; les modèles au-delà de la borne, sauf les routes et les camps repris à quatre et cinq choses ; les modèles infinis ; les choix successifs.
- Le report de R-1 à R-25 dans le module : je compare le registre au texte actuel du module, non le module à mes corrections.
- La complétude des camps au-delà de trois énoncés antérieurs. « Aucun camp trouvé » n'est pas « aucun ».
- Lj_n, Lj_t, Simp_a, Simp_p, `Peut_◇`, Imm_T, H4_A : non encodées. Les camps de `Req` causale, de l'option (b) de M8-5, de Bvm_p hors des routes citées et de Bpg sous Req_m.
- Les coûts : comparés au module, leur justesse ne se contrôle pas par la forme. Les signatures : comparées à la partie E du débat, à la lecture, non recoupées avec les fiches. Les proposants : seuls ceux de G-11 ont été cherchés dans les fiches ; pour les autres, je n'ai comparé qu'à la liste du module.
- Les gloses du lexique : lues, non encodées.
- L'effet de mes remplacements une fois appliqués : à relire après report.
- Indépendance : ce contrôle ne l'est pas ; tous les rôles tournent sur le même modèle.
