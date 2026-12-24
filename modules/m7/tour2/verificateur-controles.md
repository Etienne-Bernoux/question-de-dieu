---
title: "Question de Dieu : M7, tour 2, contrôles du vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, verification]
status: draft
updated: 2026-12-24
---

# M7, tour 2 : recontrôles E-1 à E-20

Objet : la [partie 9 du débat](../debat.md#9-ce-que-le-vérificateur-doit-recontrôler). Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE ; NON VALIDE, avec contre-modèle ; NON CONTRÔLÉ, avec le motif. Les répliques de ce tour n'ont pas été lues.

Script : `check_m7_t2.py`, [annexes](../../../annexes/verifications.md), section « M7, contrôles du tour 2 (2026-12-24) ». Code 0, 2674 contrôles, 0 échec, 42 mutants, tous tués. « 0 échec » veut dire : chaque verdict obtenu est celui que le script attend. Trente-trois attentes du premier lancement, et neuf du deuxième, étaient fausses et ont été changées d'après le résultat ; l'annexe les donne.

Notation : celle des [résultats](../resultats.md) et du débat. `{choses de r} / {choses de la deuxième situation}`, comme au débat ; « *: » veut dire dans toute situation, « 2: » dans la deuxième. Sauf mention, les fins dernières suivent D57 corrigée (« autre que lui-même ») et `EnVertu` a trois places. « GP_F » : un être nécessaire vise. « Si `G`, X » : X, prise sous la condition que `G` soit vraie.

## Synthèse

- **Routes.** R-1 à R-18, leurs variantes, les deux routes de Rép et les deux ajouts à T88 sont VALIDES : aucun contre-modèle dans la borne, un modèle commun chacune. Aucune prémisse superflue, à deux réserves près : « Acyc » dans Ne-6, et « une chose causée existe » dans Ne-12 pour qui n'en tire que `G`.
- **Une imprécision du débat** : « 24 choix sur 32 » est le nombre de choix qui restent sous Cc ou Lim_Fo ; huit tombent (E-1).
- **Quatre extensions NON VALIDES**, que le débat n'écrit pas, et à ne pas tirer : « contingente » pour « causée » dans Ne-12 (E-2) ; R-9 avec H3_F simple (E-4) ; Fdm fausse aussi dans ℭ sous D57 corrigée (E-12) ; « rien n'est dû, donc rien n'est interdit » avec un pont en « si » seul (E-13).
- **Positions.** Les cinq ont un modèle de cohérence. Aucune ne contient toutes les prémisses d'une route, si l'on en retire la thèse sur `G`.
- **Verdicts provisoires.** Aucun n'est renversé. Les cinq « À CONTRÔLER » sont levés quant à la validité.

## Verdicts, point par point

| N° | Verdict | Ce qui est établi, et la réserve |
|---|---|---|
| E-1 | VALIDE | Le modèle `{g, c, d} / {g}`, et `{a, c, d} / ∅` pour `¬G`, remplace `Concourt(c, g)` dans les 64 cas de T86, dans les quatre routes de T89 pour Fo et dans T94 (f). Lim_F1c, Lim_F1e, Pc, Pn_i, (b_L4), H2_s y sont vraies ; aucun être nécessaire n'y porte `Concourt`. |
| E-1, comptes | précisé | Cc ou Lim_Fo, comme axiome : **8 choix perdus sur 32 par camp, 24 restants**, les huit étant ceux où D est présente et Fo absente. Si l'on demande en plus qu'une chose causée existe dans `r`, avec Pc, tous les choix sans Fo tombent, donc seize. |
| E-1, lien | VALIDE | Lim_Fo entraîne Cc. L'inverse, non : `{a, b, c} / ∅`, `a → b → c`, `Concourt(a, b)`, `Concourt(b, c)`, sans `Concourt(a, c)`. Ni l'une ni l'autre ne donne un camp, même avec Eb_Fo. |
| E-2, Th-2 | VALIDE | E1, Pc, « aucun cycle », Lim_F1c donnent Nd ; les quatre sont nécessaires ; ℭ est modèle commun, donc sans `G`. Lim_F1e peut remplacer Pc. Au fini, les choix successifs ne se voient pas : leur besoin est NON CONTRÔLÉ. |
| E-2, Ne-12 | VALIDE | non-H3_F, Lim_F1c et L4 donnent une chose causée sans but donné. L4 et « une chose causée existe » donnent déjà `G`, confirmé ; E1 suffit même à la place de « une chose causée existe ». **Ne pas écrire « contingente »** : contre-modèle, `{a, b, c} / {b, c}`, *: `b → c`, `c → a`, `Vise(c, a, a)` : la seule chose contingente, `a`, a un but donné, et la chose causée qui n'en a pas, `c`, existe partout. |
| E-3 | VALIDE | R-10 et R-17. R-17 donne `¬`Aut_0, et GP_F. Avec Lim_C1c, Lim_C2 et Pn_i, les trois nécessaires, la chose choisie est contingente. La première prémisse de R-17 contient déjà `G`. Chv_r ne suit ni de `G`, ni de H1_F, ni de H3_F : `{g, c} / {g}`, `g → c`, `Choisit(g, c)`, `Vise(g, u, u)`. Chv entraîne Chv_r, non l'inverse. |
| E-4 | VALIDE | R-9. Le pont, Lim_F1c et H3_F lus dans `r` seul suffisent. H3_F simple ne suffit pas : `{g} / {g}`, 2: `Vise(g, g, g)`. Ac_D ne change pas de ligne en **table A** au sens (r), le pont de R-9 étant une hypothèse nouvelle ; elle passe des deux côtés aux tables qui croisent les hypothèses de M7. |
| E-5 | VALIDE | R-1 bis et R-2 bis ont une deuxième prémisse strictement plus forte que R-1 et R-2. Dans `{g, b, c} / {g}`, `b → c`, `Vise(b, c, g)`, `Vise(b, c, b)`, celle de R-1 est vraie, celle de R-1 bis fausse. |
| E-6 | VALIDE | R-8 conclut GP_F, donc plus que `G`. Ac_N et Inc_N ont les mêmes deux termes : « n'en prend un que si » contre « n'en prend pas si » ; c'est la sœur d'écriture exacte. Ensemble, elles donnent Rb_A. Ac_N entraîne Ac_D et Sans_A ; Ac_D et Aut_n entraînent Ac_N ; Ac_N n'entraîne pas Aut_n. Avec un donneur non nécessaire à la place, aucun camp. |
| E-7 | VALIDE | R-11 et R-12, à deux et à trois places. `¬`Ov_e entraîne IF et ID ; ni l'une ni l'autre n'entraîne `¬`Ov_e. ID et Ov_d donnent `¬G` ; IF et Dép_F, `G` ; `¬`Ov_e et Dép°, `¬G`. La conditionnelle de R-12 équivaut à Dép_F transportée. Eb_O et Ov_0 entraînent ID, non l'inverse. O_F′, Dép_F et Eb_O donnent `G`. |
| E-8 | VALIDE | R-13 et R-14, trois fois chacune : avec Np_f ; avec la demande ; avec le texte de Np, la demande et `Tenu` élargi. Avec Np_f, le « si » de R-13 donne Don_O, et celui de R-14 donne Reste_O. |
| E-9 | VALIDE | Eb_O, Rép et l'arrêt des réponses donnent qu'**une obligation ne vient d'aucune demande**, et rien vers un camp. Avec « si `G`, toute obligation répond à la demande d'un être nécessaire » : `¬G`. Avec « si `¬G`, toute obligation répond à une demande » : `G`. Les quatre prémisses sont nécessaires. La même conditionnelle sans son « si » donne Rb_O. |
| E-10 | VALIDE | R-15 (dix formes) donne GP_F. R-16 (dix formes) donne non-H3_F et n'atteint aucun camp. Sans_LP et Reste_LP sont strictement plus fortes que Sans_L et Reste_L ; Avec_LP et Don_LP, strictement plus faibles qu'Avec_L et Don_L. Hors T89, GP_F suit de T90 (a) et (e), et non de (a′), (c), T91 (a), T92 (a), T93 (a) : confirmé, (c) en plus. |
| E-11 | VALIDE | R-18 conclut qu'un être nécessaire connaît, choisit ou vise, donc `G`. Deux sœurs : Par_e, Lim_Dit et la négation de cette conclusion donnent `¬`Par_n ; avec « si `G`, un être nécessaire dit », `¬G`. Lim_A et Lim_Dit sont indépendantes l'une de l'autre, et de chaque énoncé de M7 pris un à un, dans les quatre combinaisons. Prises avec plusieurs : NON CONTRÔLÉ. |
| E-12 | VALIDE | T91 (a), (b) et leurs témoins tiennent ; (c) tient avec deux choses qui sont l'une pour l'autre un but : `{g, c, d} / {g}`, `Vise(g, c, d)`, `Vise(g, d, c)`, et sa jumelle sans `G`. Fde, Fdt deviennent plus faibles ; Fdn, Fdm plus fortes : le compte de Sc-7 est exact. Dans 𝔑 avec `Vise(g, c, c)`, Fdn et Fdm, vraies avant, sont fausses ; **dans ℭ avec `Vise(a, c, c)`, Fdm reste vraie**, `a` n'ayant pas de fin. Modèle de Ne-7 exact. |
| E-13 | VALIDE | T92 (a), (b) à trois places. Le modèle de Mo-4 est exact. Si la forme à deux places se lit « pour une au moins de ses obligations » : Ov_e et Ov_d à trois places sont plus fortes, Ov_F et Ov_0 équivalentes. Pont vers « interdit » : en « si » seul, « rien n'est dû » ne donne pas « rien n'est interdit » (`{a} / ∅`, `Interdit(a, a)`) ; il faut « si et seulement si », et que tout état ait un contraire. |
| E-14 | VALIDE | Avec `Tenu` élargi à la preuve ou à l'aveu, Np dans son texte et Exa donnent « quelqu'un est tenu », sans pont ; de même Np_c et Exa_c. Avec la demande, il faut qu'on demande : Np et Exa ne suffisent plus. Np_f donne la forme élargie, non l'inverse. T92 (f) : son refus a un modèle dans chaque camp. |
| E-15 | VALIDE | T94 (a) avec H3_C, H3_K, H4_V, Lim_BM, Eb_V, Exf, et `Vise` vide : `{g, c, d} / {g}`. (a′) : `G`, H3_F, H4_V, Lim_F1c, Lim_F1e et aucun but donné dans `r` : `{g} / {g, c}`, 2: `g → c`, 2: `Vise(g, c, c)`. |
| E-16 | VALIDE | (a), avec un prédicat neuf `Pèse`, vrai de `c` ou de rien : chacun des 64 cas de T86, et chaque lecture, présente ou absente, a les deux variantes, sans L20. (b) par table finie : la contradiction arrive si et seulement si quelqu'un ne supporte pas `P` et quelqu'un ne supporte pas `¬P` ; « accable l'un, console l'autre » ne donne que `¬P` ; la règle bornée à « insupportable à tous » n'est touchée que si tous ne supportent ni l'un ni l'autre. |
| E-17 | VALIDE | Voir « Positions ». |
| E-18 | VALIDE | La première moitié d'Aut_n est strictement plus forte que la forme gardée : `{g, b, c} / {g}`, `Vise(g, c, c)`, `Vise(b, c, b)`. Contre-modèle de Sc-15 exact. Point 2 de Th-13 : Bf et Lim_BM donnent un donneur qui ne prend pas pour soi un but mauvais ; les deux sont nécessaires. |
| E-19 | VALIDE, une précision | Voir « Asymétrie ». |
| E-20 | en partie | Refaits et versés : tout ce que E-1 à E-19 demandent, et les modèles de Na-9, Na-11, Na-14, Ne-9, Sc-2, Sc-10, Sc-19, Mo-15, Th-6, Th-8. **Les 457 contrôles du formalisateur et les tirages au hasard des membres ne sont pas versés : NON CONTRÔLÉ, à ne pas invoquer.** |

## Routes nouvelles

« Même mesure » : même nombre de prémisses que la conclusion ne rend pas vraies. C'est le critère du premier tour ; il mesure l'écriture, non la force.

| Route | Conclut | Rendues vraies par la conclusion | Sœur | Même mesure ? |
|---|---|---|---|---|
| R-1, R-1 bis | `¬G` | 2 sur 3 | T91 (a) | non : 1 contre 2 |
| R-2 | `¬G` | 2 sur 3 | T93 (a) | non : 1 contre 2 |
| R-3 | `¬G` | 2 sur 4 | T90 (e) | non : 2 contre 3 |
| R-4 | `G` | 1 sur 2 | T91 (b) | oui, 1 et 1 |
| R-5 | `G` | 1 sur 2 | T93 (b) | oui, 1 et 1 |
| R-6 | `G` | 1 sur 3 | T90 (f) | non : 2 contre 1 |
| R-7 | `G` | 1 sur 2 | T90 (b″) | oui, 1 et 1 |
| R-8 | **GP_F** | 0 sur 2 | Eb_A ; si `G`, Ac_N ; Aut_0 : `¬G`, écrite ici | non : 2 contre 1 |
| R-9 | `¬G` | 1 sur 4 | aucune écrite, non cherchée | |
| R-10 | `¬G` | 3 sur 4 | aucune écrite ; R-17 est le même raisonnement, tourné contre Aut_0 | |
| R-11, R-12 | `¬G` ; `G` | 1 sur 2 ; 1 sur 2 | l'une de l'autre | oui, 1 et 1 |
| R-13, R-14 | `¬G` ; `G` | 2 sur 3 ; 2 sur 3 | l'une de l'autre | oui, 1 et 1 |
| R-15 | **GP_F** | 1 sur 2 | R-16, qui n'atteint pas `¬G` | non : conclusions de force différente |
| R-16 | non-H3_F, aucun camp | | R-15 | |
| R-17 | `¬`Aut_0, et GP_F | | R-10 | |
| R-18 | un être nécessaire connaît, choisit ou vise | | `¬`Par_n ; ou `¬G`, écrite ici | |
| Rép, deux routes | `¬G` ; `G` | 1 sur 4 ; 1 sur 4 | l'une de l'autre | oui, 3 et 3 |
| Fo : Sans_Fo, ou Avec_Fo, avec Cc, une chose causée, Pc | `G` ; `¬G` | 1 sur 4 ; 1 sur 4 | l'une de l'autre | oui, écrites ici |

- Hors R-8, R-15, R-17 et R-18, aucune route vers `G` ne conclut qu'un être nécessaire vise, choisit ou connaît.
- R-14 a une prémisse fausse quand rien n'existe, la conditionnelle ; R-13, aucune. C'est l'effet de la forme de `G` (partie 2 du débat, point 1), non une charge.

## Positions (E-17)

| Membre | Modèle | Routes dont toutes les prémisses suivent de la position |
|---|---|---|
| Théiste | `{g, c, d} / {g}`, `g → c`, `g → d`, `Choisit(g, c)`, `Connaît(g, c)`, `Vise(g, c, c)`, `Adopte(c, c)`, `Affirme(c)` ; *: `Bon(g)` ; `Bon(c)`, `Mauvais(d)`, `Fiable(c)` | T89 (a) pour D, A, V |
| Nécessitariste | `{g, c, d} / {g, c} / {g}`, `g → c` dans les deux premières, `c → d` dans `r`, `Vise(c, d, d)`, `Connaît(c, c)`, `Adopte(c, d)`, `Concourt(c, d)`, `Affirme(c)`, `Examine(c)` | T89 (a) pour D, A, Fo |
| Naturaliste | ℭ, `Adopte(c, c)` ; ou ℭ avec D, A, Fo, V, O | T89 (b) pour A ; T90 (b′) ; la sœur de R-8 |
| Sceptique | modèles 1 et 2 ; 𝔑 et ℭ avec les cinq lectures | aucune |
| Moraliste | 𝔑, ou ℭ, avec `c` qui affirme, examine, prend un but, est interrogé, et est tenu | aucune |

- **Dans chaque cas, c'est la thèse du membre sur `G` qui rend vraie une prémisse** : retirée, avec les énoncés qui la contiennent à eux seuls, plus aucune route n'est complète, chez aucun des cinq. L'employer tirerait `G` de `G`, ou `¬G` de `¬G`.
- Chaque énoncé suspendu, et sa négation, est compatible avec la position de qui le suspend. Pour le sceptique : chaque énoncé du module, ancien ou nouveau, et son refus.
- Il suit de la position du nécessitariste, sans qu'il le dise : la négation d'Ac_N ; Par_0 ; et Chv_r, vraie chez lui faute de choix.
- Réserve M7-1 : aucun de ces modèles ne donne un mot de M7 à un être nécessaire, sauf `Vise(g, c, c)`, sous M4-2 (a).

## Asymétrie (E-19)

- **Compte de Na-1, confirmé par script.** Hors T89, constat mis à part : vers `G`, 0 route sur 7 n'a que des prémisses que `G` rend vraies ; vers `¬G`, 7 sur 8, toutes sauf T90 (d). La liste des constats est de moi : Eb_D, Eb_A, Eb_O, Eb_Ac, Nd, Nob, Fde, Fdm, Par_e, Par_s. Une autre liste changerait le compte.
- **Récriture, confirmée.** Chacune des sept routes vers `G`, une fois ses autres prémisses écrites sous « si `¬G` », reste valide, minimale, avec un modèle commun, et entre dans la même classe ; T90 (d) aussi, sous « si `G` ». L'écart est donc d'écriture, comme le débat le dit au point 3.
- **Point 4, confirmé, avec une dissymétrie à dire.** Aut_d et Aut_0 **équivalent** ensemble à Avec_D, Ov_d et Ov_0 à Avec_O. Aut_n est **strictement plus forte** que Sans_D, et Ov_e avec Ov_F que Sans_O. T90 (b) et T92 (b) sont donc T89 (b) à la lettre ; T90 (a) et T92 (a) demandent plus que T89 (a). C'est l'excès que le point 3 nomme, et que la récriture ôte.
- Don_N et Aut_0, ensemble, équivalent à `¬G` ; `G` rend vraie Reste_D, non Aut_n : V-4 et Na-2 confirmées.

**Tables.** Avec les textes corrigés, la table A garde 34 énoncés vers `G` et 37 vers `¬G` ; B et C, sans changement. Les énoncés nouveaux y ajoutent 21 lignes vers `G` et 14 vers `¬G`, dont trois des deux côtés. **Vingt-deux de ces trente-cinq sont des refus**, d'énoncés en « si » ou qui parlent de « tout être nécessaire » ou « aucun » ; chacun donne un camp à lui seul : 15 vers `G`, 7 vers `¬G`. Ce nombre suit celui des routes inscrites, et ne mesure rien.

| Énoncé nouveau | `G`, avec | `¬G`, avec |
|---|---|---|
| tout être nécessaire choisit dans `r` | | non-H3_C ; ou Nht, Préc_f, Lim_C1c |
| tout être nécessaire vise dans `r` | | non-H3_F |
| `¬`Cc ; `¬`Lim_Fo | Pc, Uval, O_F de choses | Nht, Préc_f, H2, L4 |
| Aut_n, première moitié | un contingent existe, Prov | non-H3_F, Exfc, Dv |
| si `¬G`, tout contingent a une fin dernière ; ou un but donné | un contingent existe, Has | |
| un contingent n'a pas de but donné (R-7) | sa négation : E1, Has, L4 | Nht, Préc_f, H2 |
| un contingent prend un but, sans parole reçue (R-5) | | Nht, Préc_f, H2 |

« Aucun camp trouvé », avec au plus trois unités antérieures, et leurs refus pris seuls mis à part, pour Chv_r, Ac_N, le pont de R-9, Lim_A, Lim_Dit, Rép, l'arrêt des réponses et Np avec demande. Le tableau ne donne que des exemples, contrôlés un à un. Lim_C1c, Lim_C2 et Lim_BM, absentes de la recherche du premier tour, n'ajoutent aucune ligne aux anciens énoncés.

## Effet sur les verdicts provisoires

| Objection | Verdict provisoire | Après contrôle |
|---|---|---|
| Th-3 | À CONTRÔLER | levé : R-10, R-17 VALIDES. Dire que la première prémisse de R-17 contient `G` |
| Na-4 | À CONTRÔLER | levé : R-9 VALIDE. « Ac_D passerait alors les deux » : pas en table A (E-4) |
| Sc-14 | À CONTRÔLER | levé : R-8 VALIDE, et conclut GP_F. À ajouter à la liste d'Ne-3, et sa sœur vers `¬G` à la table |
| Mo-7, Mo-8 | À CONTRÔLER | levés : R-11 à R-14 VALIDES |
| Th-1 | FONDÉE EN PARTIE | inchangé ; T91 tient sous la clause corrigée |
| Th-2, Ne-12 | FONDÉES | confirmées ; pour Ne-12, garder « causée » |
| Th-4, Na-8, Ne-6, Sc-8 | FONDÉES | confirmées ; préciser « 24 choix restent, 8 tombent ». Un énoncé à garder : Cc suffit à tout ce qu'on en tire, Lim_Fo dit plus |
| Th-5, Na-3, Sc-7 | FONDÉES | confirmées ; l'effet sur Fdm est dans 𝔑, non dans ℭ |
| Th-10 | FONDÉE | confirmée ; ajouter que deux des quatre implications sont des équivalences |
| Th-13 | FONDÉE EN PARTIE | confirmée, point 2 compris |
| Na-1 | FONDÉE EN PARTIE | confirmée : fait exact, écart d'écriture |
| Na-5 | FONDÉE | confirmée ; ses deux formes sont strictement plus fortes que R-1 et R-2 |
| Na-10, Sc-15 | FONDÉES | confirmées |
| Ne-2, Ne-3, Ne-8 | FONDÉES | confirmées ; R-15, R-16, R-18 encodées |
| Ne-7, Ne-9, Sc-2, Sc-10, Sc-17, Na-9, Na-11, Na-14, Mo-15 | FONDÉES ou en partie | leurs modèles sont exacts ; le reste du verdict n'est pas de mon ressort |
| Mo-1 | FONDÉE EN PARTIE | confirmée : le remède par `Tenu` élargi est valide et dispense du pont de V-1. Le choix relève de M7-7 et M7-8 |
| Mo-2 | RELÈVE DE M7-9 | inchangé ; la clause de demande laisse T92 (c) valide si Exa la porte aussi |
| Mo-4, Sc-9 | FONDÉES | confirmées |
| Mo-5 | FONDÉE | confirmée ; le pont doit être en « si et seulement si » (E-13) |
| V-1 | FONDÉE | confirmée : avec le pont, Np donne Np_f ; avec `Tenu` élargi, le pont n'est pas nécessaire (E-14) |
| V-2, V-12 | FONDÉES | tables refaites avec les textes corrigés, mêmes comptes en table A |
| V-4, Na-2 | FONDÉES | confirmées |
| V-5 | FONDÉE | confirmée : R-1 à R-7 VALIDES ; quatre d'entre elles ne sont pas à la mesure de leur sœur (R-1, R-2, R-3, R-6) |
| V-7, Na-12, Ne-11, Sc-16, Mo-18 | FONDÉES | confirmées pour T95 (b) ; ce que L20 coûte n'est pas contrôlé |
| V-9 | FONDÉE | confirmée, avec Lim_F1c et Lim_F1e en plus (E-15) |
| Th-6, Th-8, Sc-19 | FONDÉES | leurs modèles sont exacts ; le reste du verdict n'est pas de mon ressort |
| Th-9 | FONDÉE | confirmée en partie : le modèle de E-15 vérifie Exm, Cb, Exr, Exf ; Cm, Pd, L7, Ag et Or_KC ne sont pas encodées |
| V-3, V-6, V-8, V-10, V-11, V-13, V-14, Th-7, Th-11, Th-12, Na-6, Na-7, Na-13, Ne-1, Ne-4, Ne-5, Ne-10, Ne-13, Ne-14, Sc-1, Sc-3, Sc-4, Sc-5, Sc-6, Sc-11, Sc-12, Sc-13, Sc-18, Sc-20, Mo-3, Mo-6, Mo-9, Mo-10, Mo-11, Mo-12, Mo-13, Mo-14, Mo-16, Mo-17 | FONDÉES, ou en partie | non touchées par ces contrôles : de texte, de coût ou de provenance, ou contrôlées au premier tour |

Corrections du débat touchées : D-12 (« causée »), D-13 (ajouter R-8 aux routes qui donnent GP_F), D-15 (rien n'empêche plus d'inscrire R-1 à R-18 et Rép ; les sœurs de R-8 et de R-18 sont écrites ci-dessus), D-7 (forme du pont).

## Ce qui n'est pas contrôlé

- **Borne.** Trois choses nommables au plus, une chose de plus hors de tout domaine, trois situations au plus. L'absence de contre-modèle est exhaustive dans cette borne, non au-delà.
- Les chaînes infinies, et ce que les choix successifs y ajoutent ; L20 ; D55 ; Np_r ; les refus des définitions.
- Les provenances, les coûts, la table du coût existentiel, la colonne « ce que l'option sert » de M7-1 à M7-13, et l'option (f) de M7-2.
- Cm et Pd de la fiche du théiste, sans encodage dans le script.
- La fidélité des bases de E-17 aux textes des membres : je les ai prises dans la partie 4 du débat, non dans leurs répliques. L'attribution de L7, d'Ag et d'Or_KC au modèle du théiste n'est pas encodée.
- Les camps à quatre unités ou plus. Les énoncés à écrire selon M7-3 (c), M7-8 (b), M7-10 (b).
- Les 457 contrôles du formalisateur, et les scripts non versés des membres (E-20).
