---
title: "Question de Dieu : M7, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, verification]
status: draft
updated: 2026-12-24
---

# M7, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M7 (commit 387dc3b), lu sans ouvrir les autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE ; NON VALIDE, avec un contre-modèle ou le pas fautif ; NON CONTRÔLÉ. « Mécanique » renvoie aux [annexes](../../../annexes/verifications.md), section « M7, premier tour (2026-12-24) » ; « main » veut dire refait à la main seulement.

Notation : celle des [résultats](../resultats.md) de M7. « E1 tenue vraie » : une prémisse retirée ne compte comme nécessaire que si la route tombe alors qu'une chose existe.

## Synthèse

- Les dix-sept routes vers `G` et les dix-huit vers `¬G` sont VALIDES : aucun contre-modèle, un modèle commun chacune, aucune prémisse superflue, tous les témoins écrits sont exacts. De même T92 (c) à (e), T93 (c), (d), T94 (b) à (e), T88 (b), pour les formes encodées.
- NON VALIDES à la lettre : T92 (c) et (d) si Np et Np_c sont prises dans leur texte (V-1) ; la ligne Avec_V et H4_V de la table A (V-3) ; T95 (b), « contraires » (V-7) ; une phrase de D55 (V-8) ; « à la même mesure » en T90 (V-4). Aucune ne touche une route vers `G` ou `¬G`.
- La table A compte bien 31 et 33 lignes, mais elle est incomplète, et « aucun énoncé n'y est des deux côtés » est faux : cinq énoncés servent les deux (V-2).
- Les neuf paires répondent chacune à la même question. Sept routes sœurs valides manquent, trois vers `¬G` et quatre vers `G` (V-5).
- M0 à M6 : aucun résultat ne change de statut.

## Lemmes et définitions

| Cible | Verdict | Remarque | Correction | Contrôle |
|---|---|---|---|---|
| L20 (a), (b) | VALIDE | La récurrence sur la forme est correcte sous la clause M7-1. | | main |
| L21 (a) à (e) | VALIDE | | | mécanique, table de vérité |
| D51 à D54, D56 à D58 | ni `G` ni `¬G` dans une définition, aucune circularité | « Donné par un être nécessaire » entraîne `G` ; D51 le dit. | | main ; non-conséquences, mécanique (T86) |
| D55 | une phrase NON VALIDE | « Toutes le même » entraîne « chacune » (∃∀ donne ∀∃), et « une vie » entraîne « une chose ». La table de D55 dit d'ailleurs « plus forte ». | V-8 | main |

## Résultats

| Cible | Verdict | Remarque | Correction | Contrôle |
|---|---|---|---|---|
| T86 (a), (b) | VALIDE | Les 64 modèles, chacun avec exactement les lectures choisies ; Lim_F1c, Lim_F1e, Pc, Pn_i, (b_L4), H2_s vraies partout. Le statut omet les lectures M4-2 (a) et M5-8. | V-10 | mécanique |
| T87 (a), (b), (d) | VALIDE | | | mécanique |
| T87 (c) | VALIDE | Aucune des trois hypothèses n'est superflue ; compatible avec `G` et avec `¬G`. | | mécanique, au fini |
| T88 (a) à (d) | VALIDE | Pour (b), Lim_F1c lue dans `r` suffit. | | mécanique |
| T89, vingt routes | VALIDE | Détail plus bas. | V-10 | mécanique |
| T90, neuf routes | VALIDE | La conséquence « (a′) et (b′) sont à la même mesure » est NON VALIDE. | V-4 | mécanique ; chaîne infinie de (d), NON CONTRÔLÉ |
| T91 (a), (b), (c) | VALIDE | « (b) » y désigne deux choses. | V-13 | mécanique |
| T92 (a), (b), (e) | VALIDE | | | mécanique |
| T92 (c), (d) | VALIDE pour la forme encodée ; NON VALIDE par le texte de Np | Le pont manque. | V-1 | mécanique |
| T92 (f) | VALIDE pour Np et Exa | « Np_r suit de D15 » et « Np_r n'entraîne pas Eb_O » : NON CONTRÔLÉ, Np_r n'est pas encodée. Le modèle proposé est bien un modèle où `Doit` est vide. | | mécanique, sauf Np_r |
| T93 (a) à (e) | VALIDE | Une phrase de la conséquence dit plus que ce qui est montré. | V-9 | mécanique |
| T94 (a) à (f) | VALIDE | (f) : les 32 choix avec `G`, et ceux de `¬G`. | | mécanique |
| T94, table des positions | NON CONTRÔLÉ | Lecture de fiches. Une case se contrôle : H4_V ne donne pas Exb. | V-3 | case H4_V, mécanique |
| T95 (a) | VALIDE | Par L20 (b) et T86. | | modèles nommés, mécanique ; le reste, main |
| T95 (b) | NON VALIDE à la lettre | Deux contraires peuvent être faux ensemble : la règle ne donne alors aucune contradiction. Il faut deux contradictoires, et c'est ce que la preuve emploie. | V-7 | mécanique, table de vérité |

## Routes

Chaque ligne : aucun contre-modèle, modèle commun du brouillon exact, chaque prémisse nécessaire E1 tenue vraie, chaque témoin exact. « Vide » : prémisse que la conclusion rend vraie. « Existence » : prémisse fausse dès que rien n'existe nulle part, critère de M6.

| Vers `G` | Verdict | Vide | Existence |
|---|---|---|---|
| T89 (a), D, A, Fo, V, O | VALIDE, cinq fois | Sans_L | Eb_L |
| T89 (c), D, A, Fo, V, O | VALIDE, cinq fois | Reste_L | Reste_L |
| T90 (a) | VALIDE | | Eb_D |
| T90 (a′) | VALIDE | Reste_D | Reste_D |
| T90 (c) | VALIDE | | Nd |
| T90 (e) | VALIDE | | Eb_A |
| T91 (a) | VALIDE | | Fde |
| T92 (a) | VALIDE | | Eb_O |
| T93 (a) | VALIDE | | Par_e |
| **17** | | **11** | **17** |

| Vers `¬G` | Verdict | Vide | Existence |
|---|---|---|---|
| T89 (b), D, A, Fo, V, O | VALIDE, cinq fois | Avec_L | Eb_L |
| T89 (d), D, A, Fo, V, O | VALIDE, cinq fois | Don_L | |
| T90 (b) | VALIDE | Aut_d, Aut_0 | Eb_D |
| T90 (b′) | VALIDE | Don_N, Aut_0 : **toutes** | |
| T90 (b″) | VALIDE | Tb_N | Nob |
| T90 (d) | VALIDE | | |
| T90 (f) | VALIDE | Inc_N, Tb_N | Eb_Ac |
| T91 (b) | VALIDE | Fdt | Fdm |
| T92 (b) | VALIDE | Ov_d, Ov_0 | Eb_O |
| T93 (b) | VALIDE | Par_d | Par_s |
| **18** | | **17** | **11** |

- Toute route vers `¬G` a une prémisse fausse dans le modèle 1 ; toute route vers `G`, une prémisse fausse dans la situation unique et vide.
- T90 (b′) est la seule des trente-cinq dont les prémisses, prises ensemble, équivalent à la conclusion : `¬G` les donne toutes les deux. Elle est valide, et n'apprend rien à qui ne tient pas déjà `¬G` par ailleurs.
- Portées : dans T90 (c), Prov et (b_L4) lues dans `r` suffisent, Pc non ; dans T88 (b), T90 (d), T94 (b), Lim_F1c lue dans `r` suffit ; dans T94 (e), Chv est employée partout. Le brouillon n'est pas faux ; il demande plus qu'il n'emploie.

## Refus

Les 39 hypothèses du compte, formes du carré comprises, ont chacune un modèle de leur négation ; ceux que le brouillon écrit sont exacts, et ceux des six formes du carré, que l'auteur n'avait pas contrôlés, aussi. « Vraie si `G` » et « vraie si `¬G` » sont exacts partout. Seule, une hypothèse de M7 ou sa négation ne donne un camp que là où la table A le dit. Le refus de Np nie la forme encodée, non le texte (V-1). Les refus de Np_r et des définitions ne sont pas encodés.

## Table des camps

- **A, lignes écrites.** 31 vers `G`, 33 vers `¬G` : le compte est exact. Toutes VALIDES, avec chacune des trois lectures de H2, Cnst et Cnst_i comprises, sauf une : Avec_V et H4_V (V-3). E1 est nécessaire aux lignes Rb_D et `¬`Fdm. Les témoins sans Pn_i, sans H2 et sans Pc sont exacts.
- **A, lignes absentes.** Recherche contre soixante-sept unités de prémisses (hypothèses de M0 à M6 inscrites au commit 4d956b5, quelques négations, L4 et le couple Nht, Préc_f comptant pour une unité), par trois au plus, au lieu de quinze. Cinq lignes changent la conclusion de la table (V-2). Complétée, elle compte 34 énoncés vers `G` et 37 vers `¬G`, dont cinq des deux côtés : Ch_D, Rb_D, Aut_n, `¬`Bf, Rb_V. Si Rb_V, qui est la négation d'Exb, reste à M5 comme Eb_V, le compte est 33, 36 et quatre.
- **« Aucun camp trouvé » confirmé dans cette borne** pour Eb_A, Rb_A, Eb_Fo, Rb_Fo, Eb_O, Rb_O, Sans_L, Avec_L, Don_L et Reste_L pour A, Fo et O, Ac_D, Inc_N, Fdn, Ov_e, Ov_F, Ov_d, Ov_0, Np, Np_c, Exa, Exa_c, Bf, Ob_D, Ob_A, Par_e, Par_n, Par_d, et les refus non cités.
- **B et C.** Toutes les lignes écrites sont VALIDES. Des lignes manquent (V-12).
- **D.** VALIDE, sous la réserve de V-1 pour Np et Np_c.

## Symétrie

| Paire | Prémisses | Même mesure ? |
|---|---|---|
| T89 (a), (b) ; T89 (c), (d) | 2, 2 | oui, miroirs exacts, `G` et `¬G` échangées |
| T90 (a), (b) | 2, 3 | non. Aut_n est catégorique, Aut_d conditionnelle. « Aut_n si `¬G` » équivaut à Sans_D : le miroir exact de (b) est T89 (a) |
| T90 (a′), (b′) | 2, 2 | non : une prémisse vide sur deux contre deux sur deux (V-4) |
| T90 (c), (d) | 5, 2 | non : même question, hypothèses différentes |
| T90 (e), (f) | 3, 3 | non : une prémisse vide de plus dans (f) ; portées « une chose » et « une chose contingente » |
| T91 (a), (b) | 2, 2 | non : (a) part d'une présence, (b) d'une absence |
| T92 (a), (b) | 3, 3 | non : Ov_e et Ov_F catégoriques, Ov_d conditionnelle ; dit en M5 pour T65 et T66 |
| T93 (a), (b) | 2, 2 | non : présence contre absence, comme T91 |

Sur les sept paires qui ne sont pas des miroirs exacts, le bilan n'en signale que trois. Sœurs valides, minimales, avec modèle commun, et absentes :

| Route écrite | Sœur absente | Vers |
|---|---|---|
| T91 (a) | Fde ; si `G`, ce qui a une fin dernière en a une nécessaire ; aucune fin dernière n'est nécessaire | `¬G` |
| T93 (a) | Par_e ; si `G`, qui a reçu une parole sur son but en a reçu une d'un être nécessaire ; aucun être nécessaire n'en dit | `¬G` |
| T90 (e) | Eb_A ; Ac_D ; Aut_d ; Aut_0 | `¬G` |
| T91 (b) | Fdm ; si `¬G`, toute chose contingente a une fin dernière | `G` |
| T93 (b) | une chose contingente qui se propose un but n'a reçu aucune parole ; si `¬G`, toutes en ont reçu une | `G` |
| T90 (f) | Eb_Ac ; ce qui a un but donné n'en prend aucun ; si `¬G`, tout contingent a un but donné | `G` |
| T90 (b″) | une chose contingente n'a pas de but donné ; si `¬G`, tout contingent en a un | `G`, signalée au bilan, non inscrite |

Les deux premières et la troisième n'emploient que des formes déjà soutenues ailleurs dans le module (Ov_d et Ov_0, Aut_d et Aut_0). Que les quatre dernières aient un défenseur n'est pas de mon ressort.

## Équivoque

- « But », « donné », « tenu », « sens » : aucune dérivation n'emploie un de ces mots en deux lectures. L'échange des lectures D et A, V et O est tué comme mutant.
- « Prend pour but » sert à `Adopte` (D52) et à `Examine` (D56), sans lien inscrit. Aucune preuve ne passe de l'un à l'autre ; M7-11 le signale au bilan, D56 non (V-13).
- H4_V est lue « dans une situation au moins » par D41 et « dans `r` » par la table A et la table de T94 (V-3).
- Np : « tenu de » porte sur un acte dans le texte, sur une chose dans `Doit(x, y)` (V-1).

## Corrections demandées au mot près

Lignes du commit 387dc3b. **Majeures** : V-1 à V-5.

| N° | Fichier, ligne | Ancien texte | Nouveau texte |
|---|---|---|---|
| V-1 | `premisses.md`, 76 | « Np est encodée plus faible que son texte : « tenu de quelque chose », non « tenu d'en donner une preuve ou de dire qu'il n'en a pas ». T92 (c) n'emploie que cela. » | « Np est encodée « tenu de quelque chose ». Son texte porte sur un acte, donner une preuve ou dire qu'il n'en a pas, que M5-10 (a) laisse hors de D56. Le texte ne donne la forme encodée qu'avec un pont, qui n'est pas démontré : « qui est tenu d'en donner une preuve, ou de dire qu'il n'en a pas, est tenu de faire qu'une chose existe ». T92 (c) et (d) valent pour la forme encodée ; pour le texte, SOUS ce pont. De même pour Np_c. » |
| V-1 | `resultats.md`, 171 | « **(c)** Np, Exa : Eb_O. **(d)** Np_c, Exa_c : Eb_O. Par application directe. » | « **(c)** Np, Exa : Eb_O. **(d)** Np_c, Exa_c : Eb_O. Par application directe, Np et Np_c étant prises dans leur forme encodée ; dans leur texte, il y faut le pont dit aux [prémisses](premisses.md). » |
| V-1 | `hypotheses.md`, 198 | « **Si tu la nies**, quelqu'un affirme sans rien devoir. » | « **Si tu la nies**, quelqu'un affirme sans être tenu d'en donner une preuve ni de dire qu'il n'en a pas ; nier la forme encodée dit plus, qu'il n'est tenu à rien. » |
| V-2 | `hypotheses.md`, avant 64 | (rien) | « \| Ch_D \| `G` \| Lim_F1e, Exf, Dn \| ce qui est fiable a un but donné ; ce qui le vise existe, et est nécessaire \| » ; « \| `¬`Bf \| `G` \| Fnd, O_F \| elle affirme une chose bonne ; T65 (a) \| » ; « \| Rb_V \| `G` \| Exv, SG \| une chose est mauvaise \| » ; « \| Rb_D ; Aut_0 \| `¬G` \| Exf, Dv_n \| un être nécessaire viserait ce qui est fiable \| » ; « \| Aut_n \| `¬G` \| non-H3_F, Exfc, Dv \| la chose fiable aurait un but donné, donc donné par un être nécessaire \| » ; « \| Rb_V \| `¬G` \| Exv, AG ; ou Bsc \| une chose est mauvaise ; ou un être nécessaire serait bon \| » |
| V-2 | `hypotheses.md`, 68 | « Compte : 31 énoncés vers `G`, 33 vers `¬G`, les groupes de dix et de onze comptés un à un ; aucun énoncé n'y est des deux côtés. » | « Compte : 34 énoncés vers `G`, 37 vers `¬G`, les groupes de dix et de onze comptés un à un ; cinq sont des deux côtés, Ch_D, Rb_D, Aut_n, `¬`Bf et Rb_V. » |
| V-2 | `hypotheses.md`, 64 | « aucun camp trouvé » | « aucun camp trouvé, avec au plus trois hypothèses antérieures, L4 comptée pour une ([vérificateur](tour1/verificateur.md)) » |
| V-3 | `hypotheses.md`, 59 | « Exb ; ou H4_V » | « Exb ; ou « tout être nécessaire est bon dans `r` » » |
| V-3 | `resultats.md`, 223 | « l'être nécessaire est bon (H4_V), donc Exb » | « l'être nécessaire est bon dans `r` (H4_V dans `r`, qu'il pose en M5), donc Exb » |
| V-4 | `resultats.md`, 150 | « (a′) et (b′) sont, elles, à la même mesure. » | « (a′) et (b′) ont chacune deux prémisses, mais `¬G` rend vraies les deux de (b′), alors que `G` ne rend vraie que Reste_D dans (a′) : Don_N et Aut_0, ensemble, équivalent à `¬G`. » |
| V-5 | `bilan.md`, 89 | « T90 (a) et (b), (c) et (d), T93 (a) et (b) se répondent sans être des miroirs exacts. » | « Seules T89 (a) et (b), (c) et (d) sont des miroirs exacts ; les autres paires se répondent sans l'être. Six autres sœurs valides s'écrivent et ne sont pas inscrites : vers `¬G`, celles de T91 (a), de T93 (a) et de T90 (e) ; vers `G`, celles de T91 (b), de T93 (b) et de T90 (f) ([vérificateur](tour1/verificateur.md), « Symétrie »). » Ou bien les inscrire. |
| V-6 | `bilan.md`, 66 | « celles dont une prémisse dit qu'une chose existe. » | « celles dont une prémisse est fausse dès que rien n'existe (critère de M6). » |
| V-6 | `bilan.md`, 70, 71 et 73 | « 10, 10, 5 » (première colonne) ; « 4, 1, 3 » ; « **17, 11, 11** » | « 10, 10, 10 » ; « 4, 1, 4 » ; « **17, 11, 17** » |
| V-6 | `bilan.md`, 75 | « Ils dépendent de l'écriture ou du découpage. » | « Ils dépendent de l'écriture ou du découpage. Un seul fait n'en dépend pas : toute route vers `G` a une prémisse fausse dans la situation unique et vide, et toute route vers `¬G` en a une fausse dans le modèle 1. » |
| V-7 | `resultats.md`, 233 | « deux énoncés contraires » (deux fois) | « deux énoncés contradictoires » (deux fois) |
| V-8 | `definitions.md`, 84 | « aucune n'entraîne une autre sans prémisse, sauf de « chacune » à « une » s'il y a quelque chose (T87). » | « aucune n'entraîne une autre sans prémisse, sauf : de « toutes le même » à « chacune » ; de « chacune » à « toute chose d'une sorte `K` » ; de « une vie » à « une chose » ; et de « chacune » à « une chose » s'il y a quelque chose (T87). » |
| V-9 | `resultats.md`, 202 | « ne donne un but bon qu'avec Bf, un but dû qu'avec Ob_D, un but su qu'avec une parole. » | « ne donne à lui seul, dans `r`, ni un but donné, ni un but bon, ni un but dû, ni un but su. Bf, Ob_D et une parole sont des ponts possibles ; il faut de plus que H3_F soit exercée dans `r`, et H4_V vraie dans `r`. » |
| V-10 | `resultats.md`, 60 | « DÉMONTRÉ, sans hypothèse ; pour Fo avec `G`, SOUS la lecture de travail M7-1 » | « DÉMONTRÉ, sans hypothèse ; avec `G`, pour D SOUS la lecture M4-2 (a), pour Fo SOUS la lecture de travail M7-1 » |
| V-10 | `resultats.md`, 122 | « (T86), les autres sans elle. » | « (T86), ceux de D avec `G` SOUS la lecture M4-2 (a), les autres sans l'une ni l'autre. » |
| V-11 | `premisses.md`, après 52 | (rien) | « \| `Partie(x, m)` (D36) \| 2 \| aucune ; employé en T87 \| » ; « \| `HorsTemps(x)`, pour Nht et Préc_f \| 1 \| table A seulement \| » |
| V-12 | `hypotheses.md`, table B | lignes Ch_D, Fde, Eb_A, Ac_D, Eb_Ac, Aut_n | Ajouter. Ch_D : `G` avec Aut_n et E1. Fde : `G` avec Sans_D ou Aut_n ; `¬G` avec Avec_D, ou Aut_d et Aut_0. Eb_A, Ac_D : `¬G` avec Avec_D, ou Aut_d et Aut_0. Eb_Ac : `G` avec Sans_A, ou Ac_D et Aut_n. Par_s : `G` avec Sans_A. Aut_n : `¬G` avec Aut_0 et Don_D. |
| V-12 | `hypotheses.md`, table C | (rien) | Ajouter, vers `G` : Sans_D, sous « un contingent existe » et Prov ; Reste_D, sous Has ; Sans_V, sous Exb ; Reste_V, sous `¬`Exb. Vers `¬G` : Avec_D, sous « un contingent existe » et Prov ; Don_D, sous Has ; Avec_V, sous Exb ; Don_V, sous `¬`Exb ; Don_N, sous non-H3_F ; Tb_N, sous « un contingent existe » et non-H3_F, ou sous Eb_Ac et Inc_N ; Aut_d, sous « un contingent existe », Prov et non-H3_F ; Fdt, sous « un contingent existe » et Has ; Aut_0, sous « H3_F exercée partout » et Lim_F1c. |
| V-13 | `resultats.md`, 163 | « (b) (M1, M2) ne donne pas l'arrêt des fins » | « L'hypothèse (b) de M1 et M2 ne donne pas l'arrêt des fins » |
| V-13 | `definitions.md`, 104 | « « `x` prend pour but d'examiner ». Employés pour Np. » | « « `x` prend pour but d'examiner ». Employés pour Np. Que `Examine(x)` donne un `Adopte(x, z)` n'est pas inscrit (M7-11). » |
| V-14 | `resultats.md`, 148 | « qui tient Acyc prend la chaîne, `Vise(c(n+1), cn, cn)`, à la main. » | « qui tient Acyc prend `{a} / ∅`, `u → a`, `Vise(u, a, a)`, où la cause n'existe pas ; qui tient aussi Pc prend la chaîne, `Vise(c(n+1), cn, cn)`, à la main : il n'y a alors aucun modèle fini. » |

## Ce qui n'est pas contrôlé

- Au-delà de trois choses, une hors de tout domaine et trois situations : l'absence de contre-modèle est exhaustive dans cette borne, non au-delà. Les preuves à la main, courtes, ne dépendent pas de la borne ; je les ai relues, et elles sont correctes.
- L20, par récurrence sur les formules ; T95 (a) dans sa généralité ; les chaînes infinies, dont celle de T90 (d) ; Np_r.
- La table des positions de T94, les provenances, les motifs allégués, les types de coût, la table du coût existentiel.
- Les refus des définitions D51 à D58, et la colonne « ce que l'option sert » des points M7-1 à M7-13.
- Table A : les routes à quatre unités ou plus ; les lectures C et K de « personnel » croisées avec M7, hors H3_C, H3_K et leurs négations ; les hypothèses de M1 à M6 absentes de la liste du script.
