---
title: "Question de Dieu : M6, prémisses et signature"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, premisses]
status: draft
updated: 2026-12-24
---

# Prémisses de M6

Écrites par le formalisateur, non contrôlées. Chaque prémisse employée par les [résultats](resultats.md), avec son statut et sa provenance (contrainte 6), puis la signature à encoder. Les lignes 9 à 20 sont propres à M6 et ne sont pas au registre, sauf mention. Aucune n'est admise ; elles n'entrent que sous la forme « si H, alors… ». Refus : [hypothèses](hypotheses.md) et [définitions](definitions.md).

**Ce qui vient de l'utilisateur** (contrainte 8) : H1 et Nb, au registre ; la remarque sur le vide (journal, l. 56), dont Vid n'est qu'une lecture ; la distinction entre l'existence des substances et les éléments de la logique (journal, l. 64). Rien d'autre.

| N° | Identifiant | Énoncé, en bref | Statut | Provenance |
|---|---|---|---|---|
| 1 | Modèle du socle, correction étendue, identité entre situations, « Nommer », langage d'analyse, F1 ([cadre](../../socle/cadre/1-notation.md), §1) ; B, S, R, RC, N, U, T | ce que M5 en emploie, et N dans la situation vide | comme au registre | Registre |
| 2 | D1 à D4, D8, D15 à D20 ([cadre](../../socle/cadre/4-definitions.md)) | Dieu, nécessaire, contingent, cause, exister, établi, concevable, intelligible, dépendre, inévitable | DÉFINITION | Registre |
| 3 | E1 | quelque chose existe | DÉMONTRÉ, établi avec observation | M0 |
| 4 | Pr_c, Pc, (b), (b_L4), choix successifs, Pn_i, (c′_tot) | prémisses de L4, L6, L7 | HYPOTHÈSE | M0 à M3 |
| 5 | Sv, Nb, Abs, H1, H1′ | situation vide ; nombres ; abstraits ; validité de la logique et son miroir | HYPOTHÈSE | Registre ; Sv, Nb, H1 : utilisateur |
| 6 | D30 à D33 ; H3_K, non-H3_K ; GP_K | `Connaît`, `Vise` ; lecture K de « personnel » | proposées ; HYPOTHÈSE ; provisoires (M4-1, M4-3, M4-4) | M4 |
| 7 | D38, D39 | `Bon`, `Tient` | proposées, provisoires | M5 |
| 8 | L4, L6, L7, L16, L18, T3d, T9, T10, T12 (e), T67 (a) | résultats antérieurs | tels que le registre les porte | M0, M1, M4, M5 |
| 9 | D44 | valoir ; exister comme chose | proposée | formalisateur, d'après le journal, l. 56 et 64 |
| 10 | D45 | `Porte` ; lectures de H1 | proposée, terme premier, aucune lecture élue | formalisateur ; H1 : utilisateur |
| 11 | D46 | `Abstrait`, `Énoncé`, `Loi`, `Valeur` | proposée, sans axiome | formalisateur, sur le modèle de `Nombre` |
| 12 | D47, D48 | `Juge` ; raisonner ; lectures de « fiable » | proposées, aucune lecture élue | formalisateur |
| 13 | D49, D50 | `Garantit` ; quatre options ; établi, cercles | proposées | formalisateur |
| 14 | H1_r, H1_p, H1_u ; Vid, En, Mth ; Po_n, Po_c, Pd | la validité et ce qui la porte | HYPOTHÈSE | formalisateur ; Vid : lecture d'une remarque de l'utilisateur |
| 15 | K_e, K_i, K_c, K_p, K_t ; NecK, K_0 | sortes de choses | HYPOTHÈSE | formalisateur, en décomposant Abs |
| 16 | Exr, Exf, Exfc, Exfs, Exe, Exh | il y a de la raison, juste ou non | HYPOTHÈSE | formalisateur |
| 17 | Gar, Gar_n, Gar_d, Gar_0 ; Sds, Dn, Dv, Sh | d'où vient la fiabilité | HYPOTHÈSE | formalisateur, d'après des arguments connus, sans autorité |
| 18 | Min, Min_P, Min′ ; Vrc, Ord, Tri | ce que chaque option donne ou ôte | HYPOTHÈSE | formalisateur, de même |
| 19 | NF, Fidep, Or_Fi, Or_Er ; Rj | fiabilité et cause ; règle de justification | HYPOTHÈSE | formalisateur, sur le modèle de Kdep et Or_Q |
| 20 | Clause M6-2 (a) | aucun mot de M6 dans une base ni une observation | lecture de travail | sur le modèle de M4-2 (a) |

**Décisions provisoires employées.** M4-1 (a′) et M4-3 (a), pour Pers_K : T75 (b′), (c), T77, T78 (a), (b), T79 (d), T80 (d) à (d″). M4-2 (a), pour `Connaît` et `Vise` : les modèles de ces résultats, T79 (b) et T80 (b). M4-4 (a), pour H3_K, « tout être nécessaire l'est » : T75 (b′), T78 (a), T80 (d) ; sous (b), « il existe un être nécessaire personnel », H3_K contient `G` : T80 (d) et T75 (b′) ne donnent plus `¬G`, mais seulement que leurs prémisses ne tiennent pas ensemble. M5-8, lecture de travail : T75 (e). Acyc, provisoire, n'est employé par aucune preuve de M6.

## Signature à encoder

Un domaine `D(s)` par situation, peut-être vide ; `r` est la première. `N` : les nécessaires ; `I` : les inévitables.

| Prédicat | Places | Contrainte dans le modèle |
|---|---|---|
| `Cause(x, y)` | 2 | irréflexif ; l'effet existe ; la cause peut être hors de `D(s)` |
| `Porte(x)` | 1 | aucune |
| `K(x)` : `Abstrait`, `Énoncé`, `Loi`, `Valeur`, `Nombre` | 1 | aucune |
| `Juge(x, φ)` | 2 | aucune ; remplacé par `Fiable(x)` et `Raisonne(x)`, avec `Fiable ⊆ Raisonne ⊆ D(s)` (L19 (b)) |
| `Garantit(y, x)` | 2 | aucune |
| `Vise(x, y, z)`, `Connaît(x, y)` | 3, 2 | aucune ; pour les routes, « `x` vise en produisant `y` » et « `x` connaît une chose » suffisent |

| Énoncé | Encodage |
|---|---|
| H1_r ; H1_p ; H1_u | un `x ∈ D(r)` avec `Porte(x)` ; de même pour chaque `s` ; un `x ∈ I` avec `Porte(x)` dans chaque `s` |
| Vid ; En | aucun `D(s)` vide (avec N) ; `∀s ∃x∈D(s) : Énoncé(x)` (avec N) |
| Po_n ; Po_c ; Pd | `∀x∈D(r) : Porte(x) → x ∈ N` ; `→ x ∉ I` ; `N ≠ ∅ → ∃x∈N Porte(x)` |
| K_e ; K_i ; K_c | `∃s ∃x∈D(s) : K(x)` ; `∀s ∀x∈D(s) : K(x) → x ∈ I` ; `→` aucun `s′`, aucun `y` avec `Cause(y, x)` |
| NecK ; K_0 | `∀x∈N ∃s : K(x)` ; `∀s ∀x∈I : ¬K(x)` |
| K_p ; K_t | `∀s ∀x∈D(s) : K(x) → ¬Pers_L(x)` ; `→ ∃y∈D(s) Connaît(y, x)` |
| Exr ; Exf ; Exfc ; Exe | un `x ∈ D(r)` avec `Raisonne` ; `Fiable` ; `Fiable` et `x ∉ I` ; `Raisonne` et non `Fiable` |
| Exfs ; Exh | `Fiable(x)` et aucune cause dans `r` ; `Raisonne(x)`, `x ∉ I`, et aucun `y ∈ D(r)` qui vise en produisant `x` |
| Gar ; Gar_n | `∀x∈D(r) : Fiable(x) → ∃y∈D(r) Garantit(y, x)` ; `Fiable(x)` et `Garantit(y, x)`, `y ∈ D(r) → y ∈ N` |
| Gar_d ; Gar_0 | `N ≠ ∅ → ∀x∈D(r) : Fiable(x) → ∃y∈N Garantit(y, x)` ; `Fiable(x) →` aucun `y ∈ N` avec `Garantit(y, x)` |
| Sds ; Dn ; Sh | `Fiable(x) → ∃y∈D(r), ∃z : Vise(y, x, z)` ; un tel `y` est dans `N` ; aucun tel `y` |
| Dv | `N ≠ ∅ → ∀x∈D(r) \ I : Fiable(x) → ∃y∈D(r), ∃z : Vise(y, x, z)` |
| Min ; Min_P ; Min′ | `N = ∅ →` aucun `Fiable` dans `r` ; `N ∩ Pers_K = ∅ →` de même ; `N ≠ ∅ →` de même |
| Vrc ; Ord | `N ∩ Pers_K ≠ ∅ → ∀x∈D(r) : Raisonne(x) → Fiable(x)` ; de même si `N ≠ ∅` et `N ∩ Pers_K = ∅` |
| Tri | `Raisonne(x)`, `x ∉ I`, sans `y ∈ D(r)` qui le vise `→ Fiable(x)` |
| NF ; Fidep | `N ⊆ Fiable` dans `r` ; `∀x∈D(r) : Fiable(x) → ∃y Cause(y, x)` |
| Or_Fi | dans `r`, si `Fiable(x)` et `x` a une cause, un `z ⇝ x` avec `Fiable(z)` ; Or_Er : `Erre` |

`z` peut être hors du domaine : une fin peut n'être pas atteinte (D31). Non encodés : Mth, Rj, T81 à T83, qui parlent de démonstrations.

## Lectures suivies

- **« La logique vaut »** n'est jamais « la logique existe ».
- **« Dépend »**, dans H1, n'est jamais D19 : on écrit « porte », ou le nom d'une lecture.
- **« Fiable »** seul abrège Fi_J, et rien d'autre. « Établi » n'est pas « vrai » ; « non établi » n'est pas « faux ».
- **D1 est un prédicat** : on écrit « un être nécessaire », jamais « l'être nécessaire » sans Un.
- **Personnel** : la lecture K sert d'exemple ; H3 nue n'est dans aucune route.
