---
title: "Question de Dieu : M7, prémisses et signature"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, premisses]
status: draft
updated: 2026-12-24
---

# Prémisses de M7

Écrites par le formalisateur ; attaquées au [débat](debat.md) et contrôlées par le vérificateur dans leur forme antérieure aux corrections D-1 à D-30, dont ce qu'elles ajoutent est contrôlé dans la borne du [recontrôle](tour2/verificateur-recontrole.md) ; le report des corrections que celui-ci demande n'est pas recontrôlé. Chaque prémisse employée par les [résultats](resultats.md), avec son statut et sa provenance (contrainte 6), puis la signature à encoder. Les lignes 9 à 18 sont propres à M7, inscrites au registre à titre provisoire (commit `4d96817`). Aucune n'est admise ; elles n'entrent que sous la forme « si H, alors… ». Refus : [hypothèses](hypotheses.md) et [définitions](definitions.md).

**Ce qui vient de l'utilisateur** (contrainte 8) : la question du module ([sommaire](../../sommaire.md), l. 66) ; « le pourquoi c'est le dessein, pas la raison » ([journal](../../methode/journal.md), l. 140), que le journal rend, hors guillemets, par « en vue de quoi existe-t-elle ? » et « une thèse, providence ou hasard », et dont D51 est la lecture la plus proche. Le journal dit aussi, hors guillemets, qu'un cinquième philosophe est « centré sur la morale et le sens » (l. 80), sans définir « le sens » ; et l'utilisateur demande qu'un philosophe assume une prémisse « sur sa vision du monde et les implications sur son mode de vie » (l. 79), ce que porte le coût existentiel. Rien d'autre : aucun de ses mots ne définit « but », « but de l'existence », « sens de la vie » ni « finalité ».

| N° | Identifiant | Énoncé, en bref | Statut | Provenance |
|---|---|---|---|---|
| 1 | Modèle du socle, langage d'analyse ([cadre](../../socle/cadre/1-notation.md), §1) ; B, S, R, RC | ce que M6 en emploie | comme au registre | Registre |
| 2 | D1, D2, D4, D8, D15, D16, D18 à D20 ([cadre](../../socle/cadre/4-definitions.md)) | Dieu, nécessaire, cause, exister, établi, intelligible, dépendre, inévitable | DÉFINITION | Registre |
| 3 | E1 | quelque chose existe | DÉMONTRÉ, établi avec observation | M0 |
| 4 | Pn_i, Pc, (b_L4) ; Acyc ; « un contingent existe » | prémisses de L4 ; pas de cycle de causes | HYPOTHÈSE | M0 à M3 |
| 5 | Nht, Préc_f, Cnst, Cnst_i, H2_s, H2_d, H2_u | temps, constance, dépendance du contingent | HYPOTHÈSE | M2 à M4 |
| 6 | D29 à D33 ; Lim_F1c, Lim_F1e, Prov, Has, H3_C, H3_F, H3_K, non-H3_F, GP_F ; D36 | choisir, connaître, viser ; le monde-chose | proposées, provisoires ; HYPOTHÈSE | M4 |
| 7 | D38, D42 ; Exb, H4_V ; Fnd, O_F, Dép, O_D | `Bon` ; la source d'une valeur ; tout être nécessaire est bon | proposées, provisoires ; HYPOTHÈSE | M5 |
| 8 | L4, L15, L17, L18 (b), L19, T47, T65 (a), T66 (a), T82 | résultats antérieurs | tels que le registre les porte | M0, M4 à M6 |
| 9 | D51, D57 | but donné, fin dernière ; par `Vise`, sans mot nouveau | proposées | formalisateur, D51 d'après le journal, l. 140 |
| 10 | D52, D53 | `Adopte`, `Concourt` | proposées, termes premiers | formalisateur |
| 11 | D54, D55 | ce qui vaut, par `Bon` ; les portées | proposées | formalisateur ; `BonPour`, signalé en M5 |
| 12 | D56 | `Doit`, `EnVertu`, `Affirme`, `Examine`, `Demande` | proposées, termes premiers | formalisateur ; `Tenu`, signalé en M5 |
| 13 | D58 | `Dit` | proposée, terme premier | formalisateur ; l'interlocuteur, transmis par M4 |
| 14 | Eb_L, Rb_L, Sans_L, Avec_L, Don_L, Reste_L | présence d'un but, cinq lectures | HYPOTHÈSE | formalisateur ; Eb_V est Exb (M5) ; Sans_O : formule courante, source non vérifiée |
| 15 | Ch_D, Nd ; Aut_n, Aut_d, Aut_0 ; Don_N, Tb_N, Nob ; « H3_F exercée partout », Chv | qui donne le but, et à quoi | HYPOTHÈSE | formalisateur ; « exercée partout » : portée forte de D32 |
| 16 | Eb_Ac, Ac_D, Inc_N ; Fde, Fdn, Fdm, Fdt | se proposer un but ; la fin dernière | HYPOTHÈSE | formalisateur, d'après des arguments courants, sans autorité |
| 17 | Ov_e, Ov_F, Ov_d, Ov_0 ; Np (Np_f, Np_fd), Np_c, Np_r, Exa, Exa_c, Exa_d, Exa_cd | l'obligation | HYPOTHÈSE ; Np_r suit de D15 | les quatre premières : M5, par L18 (b) ; Np : moraliste, [fiche](../../population/ph-moraliste.md) et [débat de M5](../m5/debat.md), absente du registre avant M7 ; Np_r : d'après le sceptique ; le reste : formalisateur |
| 18 | Bf, Ob_D, Ob_A ; Par_e, Par_n, Par_d, Par_s ; lecture de travail M7-1 | du but à la valeur, au devoir, au savoir | HYPOTHÈSE ; lecture de travail, non arbitrée | formalisateur ; M7-1 sur le modèle de M6-2 |
| 19 | Sans_LP, Reste_LP, Avec_LP, Don_LP ; Ac_N ; Cc ; le pont de l'agir ; Chv_r ; Lim_A, Lim_Dit, Lim_Af ; `¬`Ov_e ; les « si » de R-1 à R-14 | formes en « un être nécessaire vise » et prémisses des routes | HYPOTHÈSE | [débat](debat.md), D-4, D-10, D-15, D-25, D-26 ; détail aux [hypothèses](hypotheses.md) |

**Décisions provisoires employées.** M4-1 (a′) et M4-3 (a), pour H3_F, non-H3_F, H3_C et GP_F : T94, et les lignes de la table A qui les nomment. M4-2 (a), pour `Vise`, `Choisit`, `Connaît` : tous les modèles où un être nécessaire porte l'un de ces mots, dont T86 à T91, T93, T94. M4-6 (a), pour le monde-chose : T87. M4-8, pour le dessein, qui demande quelqu'un qui vise : D51, D53, D57. M4-10 (b), pour Lim_F1c et Lim_F1e, tenues à part. M5-2 (a) et M5-8 (a), pour `Bon` : la lecture V, T93 (e), T94 (a), (b). M5-9 (a) : D56 fixe un sens que M5 a laissé ouvert. M5-10 (a) : l'état de choses et l'acte restent hors de D54 et de D56. M6-2 : T82, cité en D58. Si l'une est renversée, ces lignes sont à relire.

## Signature à encoder

Un domaine `D(s)` par situation, peut-être vide ; `r` est la première. `N` : les nécessaires ; `I` : les inévitables. Tout ce qui suit se lit dans `r`, sauf mention.

| Prédicat | Places | Contrainte dans le modèle |
|---|---|---|
| `Cause(x, y)` | 2 | irréflexif ; l'effet existe ; la cause peut être hors de `D(s)` |
| `Vise(x, y, z)`, `Choisit(x, y)`, `Connaît(x, y)` | 3, 2, 2 | aucune |
| `Bon(x)` | 1 | aucune |
| `Adopte(x, z)`, `Concourt(y, w)`, `Doit(x, y)` | 2 | aucune ; un terme peut être hors de `D(s)` |
| `EnVertu(x, y, w)` | 3 | aucune ; un terme peut être hors de `D(s)` |
| `Affirme(x)`, `Examine(x)`, `Demande(x)` | 1 | aucune |
| `Dit(x, y, z)` | 3 | aucune |
| `Partie(x, m)` (D36) | 2 | aucune ; employé en T87 |
| `HorsTemps(x)`, pour Nht et Préc_f | 1 | table A seulement |

Abréviations. `Don(x, y, z)` : `y ∈ D(r)` et `Vise(x, y, z)`. `But(y)` : un `Don(x, y, z)`. `ButN(y)` : un `Don(x, y, z)` avec `x ∈ N`. `Fin(y, z)` : D57, la clôture transitive de « `z` est un but donné de `y` », `z` n'ayant pas de but donné autre que lui-même. `Tenu(x)` : `x ∈ D(r)` et un `Doit(x, y)` (`x` existe et est tenu à quelque chose). `Dû(x, y)` : `x ∈ D(r)` et `Doit(x, y)`. GP_F : `∃s ∃x∈N ∃y ∃z Vise(x, y, z)` dans `s`. « H3_F exercée dans `r` » : `∀x∈N ∃y ∃z Vise(x, y, z)` dans `r`.

| Énoncé | Encodage |
|---|---|
| Eb_D ; Eb_A ; Eb_Fo ; Eb_V ; Eb_O | un `y ∈ D(r)` avec `But(y)` ; `Adopte(y, z)` ; `Concourt(y, w)`, `w ≠ y` ; `Bon(y)` ; `Doit(y, z)` |
| Rb_L ; Sans_L ; Avec_L | non Eb_L ; `N = ∅ →` non Eb_L ; `N ≠ ∅ →` non Eb_L |
| Don_L ; Reste_L | `N ≠ ∅ →` Eb_L ; `N = ∅ →` Eb_L |
| Ch_D ; Nd | `∀y∈D(r) : But(y)` ; `∃y∈D(r) : ¬But(y)` |
| Aut_n ; Aut_d ; Aut_0 | `∀y∈D(r) : But(y) → ButN(y)` ; de même si `N ≠ ∅` ; aucun `ButN` |
| Don_N ; Tb_N ; Nob | `N ≠ ∅ → ∃y ButN(y)` ; `N ≠ ∅ → ∀y∈D(r) \ I : ButN(y)` ; `∃y∈D(r) \ I : ¬ButN(y)` |
| « H3_F exercée partout » ; Chv | `∀x∈N ∀s ∃y ∃z : Vise(x, y, z)` dans `s` ; `∀s ∀x∈N : Choisit(x, y) → ∃z Vise(x, y, z)` |
| Eb_Ac ; Ac_D ; Inc_N | un `x ∈ D(r) \ I` avec `Adopte(x, z)` ; `Adopte(x, z)`, `x ∈ D(r) → But(x)` ; `→ ¬ButN(x)` |
| Fde ; Fdn ; Fdm ; Fdt | `∃y∈D(r) ∃z Fin(y, z)` ; `Fin(y, z) → z ∈ N` ; `∃y∈D(r) \ I`, aucun `Fin(y, z)` ; `N ≠ ∅ → ∀y∈D(r) \ I ∃z Fin(y, z)` |
| Ov_e ; Ov_F | `∀x, y : Dû(x, y) → ∃w∈D(r) EnVertu(x, y, w)` ; `Dû(x, y)`, `EnVertu(x, y, w)`, `w ∈ D(r) → w ∈ N` |
| Ov_d ; Ov_0 | `N ≠ ∅ → ∀x, y : Dû(x, y) → ∃w∈N EnVertu(x, y, w)` ; `Dû(x, y) →` aucun `w ∈ N` avec `EnVertu(x, y, w)` |
| Np_f ; Np_fd | `x ∈ D(r)`, `Affirme(x) → Tenu(x)` ; `Affirme(x)`, `Demande(x) → Tenu(x)` |
| Np_c | `Affirme(x)`, `Examine(x)`, `Demande(x) → Tenu(x)` |
| Exa ; Exa_c | un `x ∈ D(r)` avec `Affirme` ; avec `Affirme` et `Examine` |
| Exa_d ; Exa_cd | un `x ∈ D(r)` avec `Affirme` et `Demande` ; avec `Examine` de plus |
| Cc | dans `r`, `∀x, y : Cause(x, y), x ≠ y → Concourt(x, y)` |
| le pont de l'agir | `Vise(x, y, z) → Adopte(x, z)` ; dans `r` seulement pour R-9, dans toute situation pour la forme forte |
| Chv_r ; forme affaiblie | dans `r`, `∀x∈N ∀y : Choisit(x, y) → ∃z Vise(x, y, z)` ; `∀x∈N : (∃y Choisit(x, y)) → ∃y ∃z (Choisit(x, y) et Vise(x, y, z))` |
| le choix (R-10 ; R-17) | `∀x∈N ∃y Choisit(x, y)` dans `r` ; `∃x∈N ∃y Choisit(x, y)` dans `r` |
| Ac_N | dans `r`, `x ∈ D(r)`, `∃z Adopte(x, z) → ButN(x)` |
| Lim_A ; Lim_Dit ; Lim_Af | dans toute `s`, `∀x∈D(s)` : `∃z Adopte(x, z)` ; ou `∃y ∃z Dit(x, y, z)` ; ou `Affirme(x)` ou `Examine(x)`, donne `∃z Connaît(x, z)` ou `∃z Choisit(x, z)` ou `∃y ∃z Vise(x, y, z)` |
| `¬`Ov_e | un `Dû(x, y)` avec aucun `w ∈ D(r)` tel que `EnVertu(x, y, w)` |
| Sans_LP ; Reste_LP | non GP_F `→` non Eb_L ; non GP_F `→` Eb_L |
| Avec_LP ; Don_LP | GP_F `→` non Eb_L ; GP_F `→` Eb_L |
| Np_r | non encodée : aucun prédicat « établi » dans la signature |
| Bf | `Don(x, y, z)`, `x ∈ D(r)`, `Bon(x)`, `z ∈ D(r) → Bon(z)` |
| Ob_D ; Ob_A | `Don(x, y, z) → Doit(y, z)` ; `Adopte(x, z)`, `x ∈ D(r) → Doit(x, z)` |
| Par_e ; Par_n | un `Dit(x, y, z)`, `x, y ∈ D(r)` ; un tel `x` est dans `N` |
| Par_s ; Par_d | un `y ∈ D(r) \ I` avec `Adopte(y, z)` et aucun `x ∈ N` avec `Dit(x, y, z′)` ; `N ≠ ∅ →` aucun tel `y` |

Np est encodée « tenu de quelque chose ». Son texte porte sur un acte, donner une preuve ou dire qu'il n'en a pas, que M5-10 (a) laisse hors de D56. Le texte ne donne la forme encodée qu'avec un pont, qui n'est pas démontré : « qui est tenu d'en donner une preuve, ou de dire qu'il n'en a pas, est tenu de faire qu'une chose existe ». Le [moraliste](../../population/ph-moraliste.md) n'assume pas ce pont. T92 (c) et (d) valent pour la forme encodée ; pour le texte, SOUS ce pont. De même pour Np_c.

## Lectures suivies

- **« But »** seul n'est dans aucune inférence : on écrit D, A, Fo ou V. O n'est pas une lecture de « but ».
- **« Donné »** ne dit pas « donné par un être nécessaire » ; quand c'est le cas, c'est écrit.
- **D1 est un prédicat** : on écrit « un être nécessaire », jamais « l'être nécessaire » sans Un. « Dieu » n'est que dans les « En clair » et les motifs allégués.
- **« Une chose »** est la portée des routes ; « toute chose » et « le tout » sont dites en toutes lettres (D55).
- **« Tenu »** n'est ni « bon », ni « visé », ni « voulu ».
- **« Sens »** : le sens d'un mot, rien d'autre. **« Sert »** : un camp, rien d'autre.
