---
title: "Question de Dieu : M8, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, silence, attributs, verification]
status: draft
updated: 2026-12-24
---

# M8, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M8 (commit aaf0db1), lu sans ouvrir les autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE ; NON VALIDE, avec un contre-modèle ou le pas fautif ; NON CONTRÔLÉ. « Mécanique » renvoie aux [annexes](../../../annexes/verifications.md), section « M8, premier tour (2026-12-24) » ; « main » veut dire refait à la main seulement.

Notation : celle des [résultats](../resultats.md) de M8. « E1 tenue vraie » : une prémisse retirée ne compte comme nécessaire que si la route tombe alors qu'une chose existe. « Dans la borne » : au plus trois choses nommables, une chose de plus hors de tout domaine, trois situations ; la recherche y est exhaustive, par solveur. Au-delà, l'absence de contre-modèle repose sur la preuve, relue à la main.

## Synthèse

- Toutes les routes de T98 à T106 sont VALIDES : aucun contre-modèle, un modèle commun chacune, aucune prémisse superflue, tous les témoins écrits sont exacts. 𝔑★ vérifie tout ce que T97 (b) en affirme.
- NON VALIDES à la lettre : la conséquence de T105 et la ligne du bilan qui la reprend, sans Lim_K1o (V-1) ; « sous ordre strict, il faut des témoins infinis » (V-2) ; « seuls sont faux, parmi les ponts » (V-3) ; T107 (a) et (b), si Lim_BM ne porte que sur ce qui existe (V-6).
- T101 n'est valide que sous une portée de Mm que son texte ne fixe pas (V-5).
- La table des camps manque des lignes qui changent sa lecture : Ign, que le module range vers `¬G`, donne aussi `G` avec Nk, pont déjà inscrit (V-4).
- Une mesure sur les situations ne suffirait pas à formuler la « forme d'évidence », contre ce que laisse croire M8-6 (b) (V-7).
- M0 à M7 : aucun changement de statut relevé.

## Encodage : ce que le texte ne fixe pas

`G`, la nécessité, `Cause`, `Choisit`, `Connaît`, `Vise`, `Bon`, `Mauvais`, `Erre`, H2, H3, H4 et les Lim gardent l'encodage de M4 à M7. Pour les mots neufs, le texte laisse ouverts les points suivants (V-11). Chaque ligne dit mon choix.

| Énoncé | Ce qui n'est pas dit | Choix | Cela change-t-il un résultat ? |
|---|---|---|---|
| `cont(x)` | « manque dans une situation », sans « existe » | existe là, et manque ailleurs (D3) | non trouvé |
| KM, PM, VM, Vg, Vl | où varie `y` | ce qui existe dans `r` | non trouvé |
| Grat | où varie `z` | ce qui existe dans `r` | oui : un `z` absent, admis, rend moins de maux gratuits. Les deux Grt ne sont pas équivalentes |
| Ign, Mc, Savc | où varie `z` de « connaît quelque chose » | toute chose, absente comprise | non trouvé |
| Kall | où varie `y` | ce qui existe dans la situation | oui : lue sur toute chose, Kall et Lim_K1o excluent à elles deux le contingent sous `G`, sans Imm_K |
| Lim_BM | « M2 à M5 », sans encodage | les deux lectures, contrôlées à part | oui : T107 (V-6) |
| Mm, PMM | quelle situation évalue « l'emporte » | la lettre de `premisses.md` ; neuf autres combinaisons de portées à part | oui : T101 (V-5) |
| `Faute(y, x)` | « ne connaît pas `x` par sa faute » entraîne « ne connaît pas `x` » ; la signature dit « aucune » contrainte | aucune | non trouvé |

## Lemmes et définitions

| Cible | Verdict | Remarque | Correction | Contrôle |
|---|---|---|---|---|
| L22 | VALIDE | L'extension vide ne change la valeur d'aucun énoncé ancien ; une extension quelconque non plus. | | main ; 1500 structures au hasard, tous les énoncés anciens du script |
| D59 à D63, D66 à D68 | ni `G` ni `¬G` dans une définition | Pier contient `G` : le module le dit. | | main |
| D64 | ni `G` ni `¬G` | Un mal inévitable est requis, au sens modal, par tout ce qui est. Pour lui, `Grat` ne dépend plus que de `Bon` et de `Empo`. Le module ne le dit pas. | V-12 | mécanique |
| D65 | ni `G` ni `¬G` | « Capable de connaître quelque chose » n'est pas ce qui est écrit : la formule dit « connaît quelque chose ». | V-14 | main |

## Résultats

| Cible | Verdict | Remarque | Correction | Contrôle |
|---|---|---|---|---|
| T97 (a) | VALIDE | Les quatre modèles sont exacts. | | mécanique |
| T97 (b) | VALIDE pour l'énoncé ; NON VALIDE pour « seuls sont faux » | Les vingt-deux énoncés affirmés sont vrais dans 𝔑★. Y sont faux, outre VM, Vg, Vl, Mc, Rpr : PMM, Rpa, Imm_K, Imm_C, Cnst, Om_U, Lo, Pier. Quatre atomes ne servent à aucune affirmation : `d → c` dans `r`, `Bon(g)` dans `s2` et `s3`, `Mauvais(c)` dans `s3`. | V-3 | mécanique |
| T98 (a), (b) | VALIDE | AG entraîne KM, PM et VM à vide : sous Eff, les trois ensemble équivalent à AG. | V-8 | mécanique |
| T98 (c) | VALIDE | Contrôlée pour M, S, T, E ; la preuve vaut pour toute `Ma`. | | mécanique ; Priv, main |
| T99 (a), (b) | VALIDE | (a) reste valide sous la lecture causale de `Req`. | | mécanique |
| T99 (c) | VALIDE sous la lecture modale ; NON VALIDE sous la lecture causale | Contre-modèle causal : `{a, b} / {b}`, `a → b` : `b`, inévitable, est causé par `a`, contingent. Valide aussi en causal si `z` est nécessaire. | V-12 | mécanique |
| T100 (a), (b) | VALIDE | | | mécanique |
| T100 (c) | VALIDE | Lib gardée, H4_I, H2_s et Cm donnent encore `¬G`, avec un modèle commun, et chacune des trois y est nécessaire. | | mécanique |
| T101 | VALIDE à la lettre de `premisses.md` | Dépend de la portée de Mm. | V-5 | mécanique |
| T102 (a), (b) | VALIDE | | | mécanique |
| T103 (a), (b), (c) | VALIDE | Ign entraîne Savc, sans hypothèse. | V-4 | mécanique |
| T104 (a) | VALIDE | D4 est superflue : un être nécessaire n'a aucune cause (D2), donc pas lui-même. | V-9 | mécanique |
| T104 (b), (c), (d) | VALIDE | En (b), Om_C à la place d'Om_A ne donne pas l'unicité. (d), que le formalisateur n'avait pas contrôlée, est valide. | | mécanique |
| T105 (a), (b), (c), (d) | VALIDE | | | mécanique |
| T105, conséquence | NON VALIDE à la lettre | Lim_K1o manque. Contre-modèle : 𝔑, `Connaît(g, g)` et `Connaît(g, c)` dans les deux situations. C'est le témoin du module. | V-1 | mécanique |
| T106 | VALIDE | | | mécanique |
| T107 (a), (b) | VALIDE si Lim_BM et la conclusion portent sur les mêmes choses ; NON VALIDE sinon | Une chose absente, choisie ou visée, peut y être bonne et mauvaise. | V-6 | mécanique |
| T107 (c), (d) | VALIDE | Les quatre cas de (d) sont exacts, y compris ceux que le formalisateur n'avait pas contrôlés. | | mécanique |
| Forme d'évidence | exacte, incomplète | | V-7 | main |
| Extensions NON VALIDES | exactes | Un contre-modèle pour chacune. | | mécanique |

## Routes

Chaque ligne : aucun contre-modèle, modèle commun du brouillon exact, chaque prémisse nécessaire E1 tenue vraie, chaque témoin exact. « Vide » : prémisse que la conclusion rend vraie. « Existence » : prémisse fausse dès que rien n'existe nulle part.

| Vers `¬G` | Prémisses | Vide | Existence |
|---|---|---|---|
| T98 (b), quatre lectures | 5 | KM, PM, VM, Eff | Exm |
| T99 (a) | 5 | KM, PM, Vg, Eff | Grt |
| T100 (a) | 5 | KM, PM, Vl, Eff | Nat |
| T101 | 4 | H3_C, Mm | |
| T102 (a) | 2 | Rpr | Irr |
| T103 (a) | 2 | Mc | Ign |
| T105 (a) | 4 | Kall, Imm_K | un contingent |
| T105 (b) | 4 | H3_C, Imm_C | |
| T105 (c), T51 (c) | 3 | Cnst, H2_d | un contingent |
| T105 (c), T55 (i) | 4 | H3_C, Cnst | |
| T106 | 3 | Bn, Lo | |

| Vers `G` | Prémisses | Vide | Existence |
|---|---|---|---|
| T102 (b) | 3 | aucune | Exl |
| T103 (b) | 2 | Nk | Savc |

## Refus

Chaque hypothèse de M8 et sa négation ont un modèle où une chose existe. Les modèles de refus écrits sont exacts. « Vraie si `¬G` » est exact pour KM, PM, VM, Vg, Vl, Eff, Mm, Rpr, Mc, Kall, Imm_K, Imm_C, Cnst, Bn, Lo et les quatre Om ; « vraie si `G` », pour Nk. Leur refus donne donc à lui seul `G`, et celui de Nk `¬G`. Le texte de chaque refus le dit (« un être nécessaire existe et ... »), sauf celui de Nk (V-10) ; la table des camps ne le dit pas.

Forces : VM entraîne Vg et Vl, Om_U entraîne Om_A, Om_A entraîne Om_C, sans réciproque : exact. Om_E donne PM pour les maux contingents, non pour tous : exact.

## Table des camps

Recherche : chaque énoncé de M8, Cm compris, et son refus, avec au plus trois énoncés antérieurs, pris dans une liste de 122 (donnée en annexe) où figurent H3_C, H3_K, H3_F et leurs refus, H4_V et son refus, H4_I, H4_C, H4_F, les trois H2, les Lim, les hypothèses de M5 à M7 et des « si » de routes (SG, AG, Dép, Aut_d, Tb_N, Don, Avec, Sans, Reste). Une combinaison ne compte que si elle a un modèle, si le contexte seul ne décide pas, et si chaque unité est nécessaire. Seconde recherche : les énoncés de M8 entre eux, avec treize énoncés antérieurs.

| Énoncé | Camp selon le module | Trouvé en plus | Avec |
|---|---|---|---|
| Ign | `¬G` (Mc) | **`G`** | Nk ; ou Prov et Aut_n |
| Savc | `G` (Nk) | **`¬G`** | Cnst et H2_d |
| Grt | `¬G` (ponts) | **`G`** | SG ; ou Fnd et O_F |
| Nat | `¬G` (ponts) | **`G`** | SG ; ou Fnd et O_F |
| Bpg | aucun seul | **les deux** | `G` : Exv, Sans_V. `¬G` : Exm, Avec_V |
| Lib | non dit | **les deux** | `G` : Exm, Prov, Aut_n. `¬G` : Exm, Cnst, H2_d |
| Prn | aucun par elle seule | **les deux** | `G` : Exv, Sans_V. `¬G` : Uval, Bdep |
| Om_A, Om_C | aucun seul trouvé | `¬G` | Cnst et un contingent ; ou Nht, Préc_f et un contingent |
| KM | `¬G` (ponts) | `¬G`, sans PM, VM ni Eff | Exm, et Kdep ou non-H3_K |
| Kall | `¬G` (Imm_K, Lim_K1o) | `¬G`, sans Imm_K ni contingent | Kdep ; ou non-H3_K |
| Bn | `¬G` (Lo, Mér) | `¬G` | non-H4_V ; ou Bdep |

- Trois mises en garde. Dans les lignes Savc et Lib vers `¬G`, et Ign avec Prov, l'énoncé ne sert qu'à dire qu'une chose contingente existe. Grt et Nat vers `G` ne servent qu'à dire qu'un mal existe. La ligne Ign et Nk emploie Savc, que Ign entraîne.
- Recontrôle, après coup, des lignes trouvées et des routes à quatre choses nommables (deux et trois situations) et à cinq (deux situations) : quatre lignes tombent, toutes de Bpg vers `¬G`, avec Cm, Cnst et H2_s, H2_u ou Dep_c. Elles n'étaient vraies que par la borne ; elles ne figurent pas ci-dessus. Les autres et toutes les routes tiennent.
- **Aucun camp trouvé** avec les seuls énoncés antérieurs, dans cette borne : Exs, Exl, Sm, Irr, Rpa, Rpn, Rpr, PM, VM, Vg, Vl, Eff, Mm, PMM, Mc, Nk, Imm_K, Om_E, Lo, Mér. La seconde recherche ajoute Exs et Sm ensemble, avec SG, vers `G` (un mal existe) ; Om_E n'y a toujours aucun camp. Sa sortie entière est en annexe.
- Les lignes écrites de la table sont toutes exactes. « D4 », à la ligne Om_U, est de trop (V-9).

## Symétrie

| Paire | Prémisses | Même mesure ? |
|---|---|---|
| T98 (b) et T65 (d) | 5, 2 | non. Quatre prémisses sur cinq sont vides sous `¬G` ; une sur deux, SG, l'est sous `G`. Le miroir exact est (Exm, AG) et (Exm, SG) |
| T98 (b) et T65 (a) | 5, 3 | non. Fnd et O_F sont catégoriques : `G` n'en rend vraie aucune |
| T102 (a), (b) | 2, 3 | non. Rpr est conditionnelle ; Rpa et Rpn sont catégoriques |
| T103 (a), (b) | 2, 2 | presque : Mc vide sous `¬G`, Nk sous `G`, mais Savc est plus faible qu'Ign. À constat égal, (Ign, Mc) et (Ign, Nk) se répondent |

Sœurs formelles (L21), VALIDES, minimales, avec modèle commun, vers `G` : Grt et « si `¬G`, Bpg » ; Nat et « si `¬G`, Lib » ; la négation de PMM et « si `¬G`, PMM » ; Irr et « si `¬G`, Rpa » ; un contingent et « si `¬G`, tout ce qui existe est inévitable ». Le module n'écrit que celle de T99. Qu'elles aient un motif n'est pas de mon ressort.

## Équivoque

- **`Connaît`.** D30 le lit « connaît que `y` existe ». Mc reçoit pour motif un être qui « se fait connaître », ce qui dit plus. Aucune dérivation ne passe d'un sens à l'autre ; le motif, si. Dans T105, « science de tout » veut dire seulement : connaît l'existence de tout ce qui existe.
- **« Meilleur ».** Mm dit que rien ne l'emporte sur le choisi. Cela ne demande pas un meilleur : deux choses sans rapport le vérifient, et le témoin H3_C de T101 vérifie `G`, Mm et PMM ensemble. « Il faut qu'il y ait un meilleur » et « il choisit le meilleur » disent plus (V-5, V-10).
- **`Veut` et `Vise`, `Peut` et `Cause`.** Aucun lien n'est inscrit. 𝔑★ en dépend : `g` y cause `d`, qui cause `c`, il peut empêcher `c`, et il ne veut pas le contraire. À dire, non à corriger.
- **Lecture modale flottante.** T99 (c) : `Req` (V-12). T101 : portée de Mm (V-5). M8-1 (a) : les statuts disent « SOUS la lecture de travail », alors qu'elle est « proposée ici, non arbitrée » (V-14).
- **Ponts « si un être nécessaire existe ».** Ils sont vrais à vide sous `¬G`. Aucune route n'est pour autant une pétition : chaque route a au moins une prémisse que `¬G` ne rend pas vraie (table des routes).

## Corrections demandées au mot près

Lignes du commit aaf0db1. **Majeures** : V-1 à V-7. Moyennes : V-8 à V-12. Mineures : V-13, V-14.

| N° | Fichier, ligne | Ancien texte | Nouveau texte |
|---|---|---|---|
| V-1 | `resultats.md`, 146 | « Une science de tout et une science qui ne varie pas ne vont pas ensemble avec un contingent. » | « Sous Lim_K1o, chez un être nécessaire, une science de tout et une science qui ne varie pas ne vont pas ensemble avec un contingent. » |
| V-1 | `hypotheses.md`, 82 | « **Accepter les deux coûte** tout contingent (T105 (a)). » | « **Accepter les deux**, avec `G` et Lim_K1o, **coûte** tout contingent (T105 (a)). » |
| V-1 | `bilan.md`, 32 | « Science de tout et science immuable excluent le contingent » | « Chez un être nécessaire et sous Lim_K1o, science de tout et science immuable excluent le contingent » |
| V-2 | `bilan.md`, 83 | « sous (b), les témoins en cycle de T101 tombent ; il en faut d'infinis » | « sous (b), les témoins en cycle de T101 tombent ; il en reste de finis, où l'ordre s'inverse d'une situation à l'autre (`{a, b} / {a, b} / ∅`, `Empo(a, b)` dans `r`, `Empo(b, a)` dans `s2`) ; si l'ordre est le même partout, il en faut d'infinis » |
| V-2 | `hypotheses.md`, 66 | « avec trois choses finies, l'emporter doit tourner en rond, ou il en faut une infinité (M8-5). » | « avec un nombre fini de choses, l'emporter doit tourner en rond, dans une situation ou d'une situation à l'autre ; sinon il en faut une infinité (M8-5). » |
| V-3 | `resultats.md`, 33 | « Seuls sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr. » | « Sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr, Rpa, PMM, Om_U, Pier, Imm_K, Imm_C, Cnst et Lo. » |
| V-4 | `hypotheses.md`, 36 | « Camp : `¬G`, avec Mc. » | « Camp : **les deux** ; `¬G`, avec Mc ; `G`, avec Nk, car Ign entraîne Savc. » |
| V-4 | `hypotheses.md`, 78 | « Camps : Om_U, `¬G` ; les autres, aucun seul trouvé. » | « Camps : Om_U, `¬G` ; Om_A et Om_C, `¬G`, avec Cnst et un contingent ; Om_E, aucun trouvé. » |
| V-4 | `hypotheses.md`, table des camps | (rien) | Ajouter les onze lignes de la table ci-dessus, et : « le refus d'un énoncé vrai si `¬G` donne `G` ; celui de Nk donne `¬G` ». |
| V-4 | `bilan.md`, 70 | « ignorer, ou savoir » | « le « si » : Ign contient un savoir et sert les deux ; avec Mc, `¬G`, avec Nk, `G` » |
| V-5 | `hypotheses.md`, 64 | « Si `N`, rien de ce qui peut exister ne l'emporte sur ce qu'un être nécessaire choisit. » | « Si `N`, dans aucune situation une chose qui y existe ne l'emporte, là, sur ce qu'un être nécessaire choisit dans une situation quelconque. » |
| V-5 | `resultats.md`, 194 | « T101 dépend de ce que Mm porte sur « tout ce qui peut exister ». » | « T101 dépend de la portée de Mm. Elle tombe si Mm ne vaut que des choix faits dans `r`, ou si Mm compare dans la situation du choix quand PMM compare dans celle de `z`. Elle tient si les deux comparent dans la même situation. » |
| V-5 | `resultats.md`, 91 | « gardée avec Mm, elle donne `¬G`. » | « gardée avec Mm, H3_C et Lim_C1c, elle donne `¬G`. » |
| V-5 | `bilan.md`, 29 | « « Pas de meilleur » joint à « il choisit le meilleur » donne `¬G` » | « « Pas de meilleur » joint à « il choisit, et rien ne l'emporte sur ce qu'il choisit » donne `¬G`, sous Lim_C1c » |
| V-6 | `resultats.md`, 162 | « (a) Si `x` est Bon_C et Lim_BM, rien de ce que `x` choisit n'est mauvais. (b) Si `x` est Bon_F et Lim_BM, aucune chose mauvaise n'est la fin `z` d'une visée de `x`. » | « Lim_BM portant sur ce qui existe : (a) Si `x` est Bon_C et Lim_BM, rien de ce que `x` choisit et qui existe là n'est mauvais. (b) Si `x` est Bon_F et Lim_BM, aucune chose qui existe là et y est mauvaise n'est la fin `z` d'une visée de `x`. » |
| V-7 | `resultats.md`, 171 | « et le cadre n'a pas de mesure sur les situations (T81 (d), [M6](../m6/resultats.md)). » | « et le cadre n'a pas de mesure sur les situations ; une telle mesure ne suffirait pas, car `G` a la même valeur dans toutes les situations d'un modèle (T81 (d), [M6](../m6/resultats.md)). » |
| V-7 | `bilan.md`, 84 | « (b) inscrire une mesure sur les situations » | « (b) inscrire une mesure, qui ne peut pas porter sur les seules situations (T81 (d)) » |
| V-8 | `resultats.md`, 49 | « **Sœurs, à la même mesure** » | « **Sœurs, sans être des miroirs exacts** (T98 a quatre prémisses vraies si `¬G` ; SG seule est vraie si `G`, Fnd et O_F ne le sont pas) » |
| V-8 | `resultats.md`, 50 | « M8 en écrit les raisons. » | « M8 en écrit les raisons ; sous Eff, KM, PM et VM ensemble équivalent à AG. » |
| V-9 | `resultats.md`, 126 | « (a) Sous D4, Om_U équivaut à `¬G`. » | « (a) Om_U équivaut à `¬G`. » |
| V-9 | `resultats.md`, 128 | « `◇Cause(x, x)` contredit D4 » | « `◇Cause(x, x)` contredit D2, `x` n'ayant aucune cause (et D4) » |
| V-9 | `hypotheses.md`, 101 | « D4 » | « rien : équivalente » |
| V-10 | `hypotheses.md`, 74 | « **Si tu la nies**, un contingent connaît sans être nécessaire. » | « **Si tu la nies**, il n'existe aucun être nécessaire, et un contingent connaît quelque chose. » |
| V-10 | `hypotheses.md`, 64 | « il faut qu'il y ait un meilleur. » | « il ne choisit que ce que rien n'emporte ; sous PMM et Lim_C1c, il ne choisit donc rien. » |
| V-10 | `hypotheses.md`, 36 | « ou est en faute de ne pas en connaître. » | « ou est en faute de ne pas en connaître ; s'il n'existe aucun être nécessaire, c'est dire qu'aucun contingent ne connaît rien. » |
| V-10 | `hypotheses.md`, 52 | « il existe et laisse vouloir un mal que rien ne requiert » | « il existe et ne veut pas qu'un mal gratuit n'existe pas » |
| V-11 | `premisses.md`, 39 | « `cont(x)` : `x` manque dans une situation. » | « `cont(x)` : `x` existe dans la situation lue et manque dans une autre (D3). `∀y`, `∃y`, sauf mention, portent sur ce qui existe dans la situation lue ; dans `∃z Connaît(y, z)`, sur toute chose, absente comprise. » |
| V-11 | `premisses.md`, 62 | « M2 à M5 » | Écrire chaque encodage, au moins : « Lim_K1o : `Connaît(x, y)` dans `s` entraîne `y` dans `D(s)` ; Lim_C1c : `Choisit(x, y)` entraîne `Cause(x, y)` ; Lim_BM : rien de ce qui existe dans `s` n'y est bon et mauvais ». |
| V-12 | `resultats.md`, 54 | « (c) Si `y` est contingent et `z` inévitable, `¬Req(y, z)`. » | « (c) Sous la lecture modale de `Req`, si `y` est contingent et `z` inévitable, `¬Req(y, z)` ; sous la lecture causale, seulement si `z` est nécessaire. » |
| V-12 | `resultats.md`, 63 | « ce bien doit être une chose qui pourrait manquer (ou dépendante, qui ne soit pas inévitable). » | « ce bien doit être une chose qui pourrait manquer. Un mal inévitable, lui, est requis par tout ce qui est, au sens modal : il ne reste alors qu'à dire quel bien l'emporte. » |
| V-12 | `bilan.md`, 82 | « T99 (c), le témoin Grt » | « T99 (c), et le témoin Grt, à remplacer par `g → c → d` ; T99 (a) reste » |
| V-13 | `bilan.md`, 71 | « (la sœur formelle de L21 s'écrit toujours) » | « (la sœur formelle de L21 s'écrit toujours ; celles de T99, T100, T101, T102 (a) et T105 (a) sont contrôlées, [vérificateur](tour1/verificateur.md)) » |
| V-14 | `definitions.md`, 110 | « un contingent capable de connaître quelque chose ne connaît » | « un contingent qui connaît quelque chose ne connaît » |
| V-14 | `resultats.md`, 16 | « M7-1 (a), M8-1 (a). » | « M7-1 (a), et M8-1 (a), proposée et non arbitrée. » |

## Attentes démenties

Attentes écrites avant tout lancement, non modifiées depuis.

- « T104 (a) tombe sans D4 » : démentie. D2 suffit (V-9).
- « Bpg : aucun camp avec les seuls énoncés antérieurs » : démentie. Elle en a deux.
- KM, Kall et Bn : je n'avais pas prévu leurs camps sans les autres ponts.
- Après coup, hors de ce fichier : « AG ne donne pas KM » : démentie. AG la donne à vide (V-8).

Mutants : 78 tués sur 82 au premier passage. Les quatre survivants étaient la levée de D4, `Grat` sans `Bon`, Mc sans la clause de faute, et Mér sans l'existence : aucun modèle du brouillon ne sépare ces clauses. Quatre contrôles, étiquetés « après », les tuent : 82 sur 82 à la fin.

## Ce qui n'est pas contrôlé

- Au-delà de la borne, sauf les routes et les lignes de camps recontrôlées à quatre et cinq choses : la recherche ne dit rien. Les preuves de T98 à T107, courtes, n'en dépendent pas ; je les ai relues, et elles sont correctes, sous les réserves ci-dessus.
- L22 dans sa généralité : relue à la main ; mécanique sur les seuls énoncés anciens du script. Le passage de `¬G` à `□¬G` (T3d) est repris, non recontrôlé.
- Priv comme lecture de `Ma` ; Lj ; Simp_a et Simp_p ; `Jouit` ; `Peut_◇`, lecture écartée ; `Faute` définie par `Doit` (M8-7 (b)) ; KM « sait que `y` est mauvais » (M8-8 (b)).
- Les choix successifs et tout modèle infini : sous un ordre strict fixe, l'absence de modèle fini de PMM est montrée dans la borne, l'existence d'un modèle infini ne l'est pas.
- Les camps à quatre énoncés antérieurs ou plus, et avec des énoncés absents de la liste.
- La colonne « ce que l'option sert » des points M8-1 à M8-8, sauf M8-4 (b), M8-5 (b) et M8-6 (b) ; « même mesure » entre T105 (a) et T51 (c) ; les provenances, les motifs allégués, les types de coût, la table de ce que chaque cas donne à vivre, la table des renvois.
