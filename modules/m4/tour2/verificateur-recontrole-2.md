---
title: "Question de Dieu : M4, contrôle du report des corrections (vérificateur)"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, verification]
status: draft
updated: 2026-12-24
---

# M4, contrôle du report des corrections

Objet : le report de C-1 à C-14 ([recontrôle](verificateur-recontrole.md), partie 8) par les commits 27bc882 et 2e2a358, lu à ce253a1. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. « Mécanique » renvoie à la section « M4, contrôle du report » des [annexes](../../../annexes/verifications.md). Le nombre entre parenthèses est l'effectif : les modèles où l'antécédent est vrai.

Résultat.

- **Report : 13 CONFORME, 1 ÉCART SANS EFFET (C-12), aucun ÉCART À CORRIGER.**
- **T57 (h), telle qu'elle est écrite, est VALIDE**, avec son modèle commun, ses quatre témoins et ses deux bornes.
- **Les faits du point 4 du Signalement sont exacts à a737f43.**
- **Trois défauts viennent de mes propres demandes** (C-6, C-10, C-12) : le formalisateur les a reportées fidèlement, elles étaient incomplètes ou trop larges. Corrections E-3 à E-5.
- **D35** : texte de remplacement en E-1. Aucune route ne tombe.

## 1. Report, correction par correction

Trente-cinq passages demandés sont cherchés mot pour mot dans la note, et dans ma demande elle-même ; quatorze passages à retirer sont cherchés et absents. Le reste est relu à la main, sur les deux diffs.

| Correction | Verdict | Note |
|---|---|---|
| C-1 à C-7 | CONFORME, chacune | |
| C-8 | CONFORME | un « ; » à la place du point final, l'ajout de C-7 venant après |
| C-9, C-10, C-11 | CONFORME, chacune | défauts de C-10 : partie 3 |
| C-12 | ÉCART SANS EFFET | tous les retraits sont faits ; il reste une espace de trop au statut de T50 (c) (E-6) |
| C-13 | CONFORME | en 27bc882 ; 2e2a358 récrit ensuite l'état, ce qui n'est pas une question de validité |
| C-14 | CONFORME | |

**Au-delà de la demande.**

- « (R5) » levé sur Or_K et Or_KC, table D : justifié, partie 5 du recontrôle.
- « À la main » passé en « MÉC », et « à contrôler » levés : chaque passage correspond à une ligne VALIDE et mécanique du recontrôle, sauf un. À la ligne Lim_F1 vers `G` de la table B, « MÉC » seul est trop fort : les choix successifs y sont une prémisse, contrôlée à la main seulement. Cela suit ma demande C-12 (E-3).
- À l'inverse, « T55, MÉC ou à la main » (table B, Kdep, Has, Pt) est trop faible : les trois routes sont mécaniques (E-3).
- 2e2a358 ajoute au bilan la ligne T57 (h), la table des lignes « à part » et la liste de ce qui n'est fait qu'à la main : conformes aux parties 5 et 10 du recontrôle.
- Dans les cinq notes touchées, il ne reste que deux « à contrôler », dans des titres. Les renvois « (R4) » à « (R11) » qui restent sont des renvois, non des réserves.

## 2. Routes ajoutées

C-6 et C-7 n'ajoutent qu'une route, T57 (h). C-7 n'en écrit que les renvois.

**T57 (h) : VALIDE.** Contrôlée sur l'énoncé de `resultats.md` ; les modèles sont lus par le script dans la table de T57.

| Point | Résultat |
|---|---|
| Énoncé, trois objets, deux situations | vrai (537), aucun contre-modèle |
| Le même, `k` ayant aussi d'autres parties | vrai (633) : « et eux seuls » ne sert pas |
| Quatre objets, sans cycle, toute cause existant | aucun modèle avec `G`, sur 12288 cas |
| Modèle commun | conforme |
| Témoins : l'énoncé sur `k`, PdT, Uc, H2_d | conformes ; chacun garde les trois autres prémisses et `G` |
| Borne 1, `k` seul contingent : `{g, k} / {g}`, `g → k` | rien ne suit : « dont un au moins existe » est nécessaire |
| Borne 2, `k` inévitable : `{k, c} / {k}`, `c` partie de `k`, `k → c` | rien ne suit : « contingent » est nécessaire |
| H2_s à la place de H2_d | la route tombe |
| Mention de la table C | exacte : `¬G` donne H2_d, et ne donne ni l'énoncé sur `k`, ni PdT, ni Uc |

Preuve écrite : relue, correcte. Elle n'emploie aucune limite, ni la clause M4-2 (a) ; le statut est exact.

**Route sœur, trouvée par un mutant.** TP à la place de PdT donne aussi `□¬G` : VALIDE (618). `c` est partie de `k`, donc `c → k` (TP) ; si `G`, H2_d donne à `k`, contingent, une cause nécessaire ; par Uc, c'est `c`, qui est contingent. T3d. Modèle commun : `{k, c} / ∅`, `c` partie de `k`, `c → k`. Témoins : l'énoncé sur `k`, 𝔑 ; TP, `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c` ; Uc, le même, et `c → k` ; H2_d, `{g, k, c} / {g}`, `c` partie de `k`, `g → c → k`. Bornes : la borne 1 ; et, pour `k` inévitable, `{g, k, c} / {g, k}`, `c` partie de `k`, `g → c → k`. Elle n'infirme rien de ce qui est écrit ; l'inscrire est facultatif (F-1).

## 3. Table des camps

### Chaque ligne dit-elle « à part » ou « au sens (r) » ?

**Non dans la ligne ; oui dans les deux paragraphes qui suivent les tables.** C'est ce que C-10 demandait. Table A : les six lignes énumérées sont les bonnes, et les autres tiennent au sens (r). Mais la colonne « Sert », lue seule, dit encore « `G` » ou « `¬G` » pour ces six lignes (F-2).

Table B : trois défauts, dont deux venus de C-10.

1. « Cnst_i, Sép, Prov, Perm, H3_L : comme en A ». Depuis C-10, « comme en A » veut dire « à part » pour Prov et H3_L. Or, à 693514f, les limites comptent comme inscrites : Prov, H3_C, H3_F et H3_KV y tiennent au sens (r). Restent à part H3_KC et H3_C exercée partout (E-4).
2. L'existence de `k` au sens de D36 manque à la liste des énoncés non inscrits. À 693514f, le contingent pris comme une chose est un sens écrit en D36, « qu'aucune route de ce module n'emploie », et n'a pas de refus. T57 (g) et (h) sont donc à part à cette date aussi. Le bilan range `k` « des deux côtés » sans le dire (E-5).
3. La ligne Lim_F1 vers `G` (partie 1, E-3).

En table A, la ligne `k` dit « sa route demande Ptc » : depuis T57 (h), il y a deux routes (E-5). « Aucun à cette date » reste exact, PdT et Uc n'étant pas inscrites non plus.

### Les faits du Signalement, point 4

Clause 1 relue à la main dans les textes de a737f43, l'énoncé propre comptant comme inscrit. Clauses 2 à 4 : mécaniques.

| Fait | Prémisses inscrites avec leur refus | Route | Verdict |
|---|---|---|---|
| Cnst_i vers `G`, T51 (f) | oui | vraie (42) ; tombe si Pr_c, ou (b), ne vaut que dans `r` | EXACT, sous la réserve de M3 sur les choix |
| Cnst_i vers `¬G`, T51 (d) | oui | vraie (1793) | EXACT |
| `¬`Cnst_i vers `G`, avec Pn_i, Pc partout, (b_L4) | oui | vraie (180) | EXACT |
| `¬`Perm vers `G`, avec les mêmes | oui | vraie (22656) | EXACT |
| Cnst vers `¬G`, avec H2_d et un contingent | oui | vraie (6244) | EXACT |
| Sép vers `¬G`, avec H2_u | oui, sous le nom « lecture universelle de « il » » | vraie (145) | EXACT |
| Les dix négations, chacune vers un être nécessaire | aucune autre prémisse | vraies, chacune (74 au moins) | EXACT |

« H3_L » et « non-H3_L » sont contrôlées avec une extension quelconque du mot, donc pour toute lecture `L`. Aucune des dix n'emploie de limite. La réserve de M3 : aucun modèle ne montre les choix successifs indispensables ; la clause 4 n'est établie qu'avec (b_fin) ou (b_ens) à la place de (b) et des choix. Le Signalement ne la redit pas ; `hypotheses.md` la porte.

## 4. D35

La glose « autre que `x` » contient Lim_P2 : la nier contredirait le mot. Remplacement : E-1. Le refus de Lim_P2 cite l'ancienne glose et change avec elle : E-2.

**Textes qui emploient une chose partie d'elle-même.** Trois, et trois seulement, tous dans `resultats.md`. La glose actuelle les contredit ; E-1 les met en règle, sans rien y changer.

- T50 (c), statut : modèle 1, `a` partie de `a`.
- T57 (a), témoin sans Lim_P2 : `{m, n}`, tout étant partie de tout, soi compris.
- T57 (f), témoin sans Lim_P2 : `{a} / ∅`, `a` partie de `a`.

**Résultats qui supposent qu'il n'y en a pas.** Les trois mêmes, et chacun nomme déjà Lim_P2. Une fois Lim_P2 retirée, tous leurs contre-modèles ont une chose partie d'elle-même.

**Les autres routes sur `Partie` tiennent sans Lim_P2**, contrôlées avec des extensions libres dans `r` :

| Routes | Pourquoi |
|---|---|
| T50 (d) ; T57 (b), (d), (g) ; T57 (e), ligne H2_s, Ptc, Mct | vraies aussi dans les modèles où une chose est partie d'elle-même |
| T49 (d), (f), (g) ; T50 (b) ; T57 (h) ; T57 (e), les quatre autres lignes | PdT ou TP y exclut déjà qu'une chose soit partie d'elle-même : elle serait sa propre cause, contre D4 |

Les autres témoins et modèles communs finis de ces routes ont été contrôlés au recontrôle avec Lim_P1 à Lim_P3 vraies ; les infinis, relus, n'écrivent aucune chose partie d'elle-même. Rien à refaire.

**À relire sans rien y changer** : « un tout est une chose qui a au moins une partie » (D35). Sans Lim_P2, une chose partie d'elle seule est un tout. Aucune route n'en dépend. D36, Reg, Reg_i, Uniq_max et l'énoncé sur `k` disent « autre » en toutes lettres et ne bougent pas.

## 5. Corrections demandées, au mot près

- **E-1.** `definitions.md`, D35. Remplacer « « `y` est une partie de `x`, autre que `x` ». Il n'implique aucune cause, dans aucun sens : » par « « `y` est une partie de `x` ». Le mot n'exclut pas qu'une chose soit partie d'elle-même : c'est Lim_P2 qui l'exclut. Il n'implique aucune cause, dans aucun sens : ».
- **E-2.** `hypotheses.md`, refus de Lim_P2. Remplacer « « partie, autre que le tout » ne se lit plus à la lettre. » par « une chose, quelque part, est partie d'elle-même : « partie » se lit au sens large. Aucune contradiction : `{a} / ∅`, `a` partie de `a`. ».
- **E-3.** `hypotheses.md`, table B. Ligne Lim_F1 vers `G` : remplacer « MÉC » par « MÉC ; choix, à la main ». Ligne « Kdep et H3_K ; Has et H3_F ; Pt, H3_L et Nht » : remplacer « T55, MÉC ou à la main » par « T55, MÉC ».
- **E-4.** `hypotheses.md`, table B. Remplacer la ligne « | Cnst_i, Sép, Prov, Perm, H3_L | comme en A | | | » par deux lignes : « | Cnst_i, Sép, Perm | comme en A | | | » et « | Prov ; H3_C, H3_F, H3_KV | mêmes routes qu'en A, au sens (r) | les limites, énoncé propre des options de M4-10, comptent ici comme inscrites | | ». `bilan.md`, « Date des limites » : remplacer « Elles ne valent au sens (r) que si M4-10 passe à (a). » par « À cette date, elles ne valent au sens (r) que si M4-10 passe à (a). »
- **E-5.** `hypotheses.md`, table A, ligne `k` : remplacer « sa route demande Ptc, non inscrite | T57 (g), MÉC » par « ses routes demandent Ptc (vers `G`), PdT et Uc (vers `¬G`), non inscrites | T57 (g), (h), MÉC ». `hypotheses.md`, après la table B, et `bilan.md`, « Au commit 693514f » : remplacer « l'existence du tout de *tous* les contingents. » par « l'existence du tout de *tous* les contingents ; l'existence de `k` au sens de D36. ».
- **E-6.** `resultats.md`, T50. Statut : remplacer « `a` partie de `a` ) » par « `a` partie de `a`) ». Énoncé (d) : remplacer « avec TP, elle donne Uniq (T49 (f)) » par « avec TP, ou avec PdT, elle donne Uniq (T49 (f)) », comme au statut.

Facultatives :

- **F-1.** `resultats.md`, T57 (h). Après « Miroir de (g). », ajouter : « TP à la place de PdT le donne aussi (`[contrôle du report](tour2/verificateur-recontrole-2.md)`, partie 2). » Le lien s'écrit sans accents graves.
- **F-2.** `hypotheses.md`, table A, colonne « Sert » des six lignes que nomme « Date des limites » : écrire « `G`, à part » ou « `¬G`, à part » au lieu de « `G` » ou « `¬G` ».

E-1 et E-2 vont ensemble. E-3 à E-5 changent ce que les tables disent de leurs lignes ; aucune ne change une route. Après E-1, la mention « Reste à faire » de la ligne M4-10 de `methode/decisions-provisoires.md` se lève.

## 6. Ce qui n'est pas contrôlé

- Au-delà des classes finies : T57 (h) et sa route sœur reposent sur leur preuve écrite.
- Les choix successifs, en T51 (f) et T53 (e) : à la main.
- Les parties d'une chose dans une autre situation que `r` : les scripts les laissent vides dans les contrôles de la partie 4. Les routes contrôlées ne lisent `Partie` que dans `r`, sauf T50 (b), T50 (d) et T57 (a), dont la preuve se fait situation par situation.
- La clause 1, la fidélité des passages en « MÉC » et le journal du débat : relus à la main.
- Les commits postérieurs à 2e2a358, hors du point 4 du Signalement et de la ligne M4-10.
