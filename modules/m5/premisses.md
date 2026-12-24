---
title: "Question de Dieu : M5, prémisses et signature"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, premisses]
status: draft
updated: 2026-12-24
---

# Prémisses de M5

Brouillon du formalisateur, 2026-12-24. Chaque prémisse employée par les [résultats](resultats.md), avec son statut et sa provenance (contrainte 6), puis la signature à encoder. Les lignes 8 à 19 sont propres à M5 et ne sont pas au registre. Aucune n'est admise ; elles n'entrent que sous la forme « si H, alors… ». Refus : [hypothèses](hypotheses.md) et [définitions](definitions.md).

**Aucune prémisse propre à M5 ne vient de l'utilisateur** (contrainte 8). Il a dit que « bon » se démontrerait plus tard, « avec d'autres axiomes » ([journal](../../methode/journal.md)) ; il n'en a donné aucun.

| N° | Identifiant | Énoncé, en bref | Statut | Provenance |
|---|---|---|---|---|
| 1 | Modèle du socle, correction étendue, identité entre situations, langage d'analyse ([cadre](../../socle/cadre/1-notation.md), §1) ; B, S, R, RC, U | ce que M4 en emploie | comme en M4 ([m4-prémisses](../m4/premisses.md), lignes 1 et 3) | Registre |
| 2 | D1, D2, D3, D4, D11, D12, D16, D19, D20 ([cadre](../../socle/cadre/4-definitions.md)) | Dieu, nécessaire, contingent, cause, nature, accident, observation, dépendre, inévitable | DÉFINITION | Registre |
| 3 | E1 | quelque chose existe | DÉMONTRÉ, établi avec observation | M0 |
| 4 | Pr_c, Pc, (b), choix successifs, Pn_i | prémisses de L7 | HYPOTHÈSE | M0, M2, M3 |
| 5 | H2_s, H2_u ; Nht, Préc_f | lectures de H2 ; hors du temps ; une cause précède, dans le temps | HYPOTHÈSE | M2, M3, M4 |
| 6 | D30 à D33 ; Fdep, Kdep, Has, Pt ; Lim_F1c ; GP_L | `Connaît`, `Vise` ; lectures K et F ; vers « non personnel » | proposées ; HYPOTHÈSE ; provisoires | M4 |
| 7 | L15, L16, T12 (e), T46, T52, T55 | résultats antérieurs | tels que le registre les porte | M1, M4 |
| 8 | D38 | bon, mauvais, valeur | proposée ; termes premiers | formalisateur ; H4 : registre |
| 9 | D39 | tenir à une attitude ; fini | proposée ; terme premier | formalisateur, sur la demande des lectures de « objectif » |
| 10 | D40 | O_T, O_F, O_D, O_N ; O_E, O_R non formalisées | proposée, aucune lecture élue | formalisateur ; O_E, O_R : [moraliste](../../population/ph-moraliste.md), membre provisoire |
| 11 | D41, D42 | lectures de « bon » dit d'un être ; ce que H4 demande | proposées, aucune élue | formalisateur, forme de D32 et D33 |
| 12 | D43 | mots réduits Red_D, Red_H, Red_E, Priv | rechanges de D38 | formalisateur ; Red_D, Red_H : lectures du moraliste |
| 13 | Exv, Exb, Exm, Cb, Cm | une valeur, un bien, un mal existe | HYPOTHÈSE | formalisateur |
| 14 | Fnd, Dép, Tdep | d'où vient la valeur | HYPOTHÈSE | formalisateur |
| 15 | O_T, O_F, O_D, O_N, Var_f, Var_d | « objectif » pris comme thèse ; attitude qui aurait pu varier | HYPOTHÈSE | formalisateur |
| 16 | Bdep, Mdep, Bsc, Or_B, Or_M | la valeur et la cause | HYPOTHÈSE | formalisateur, sur le modèle de Kdep et de Or_Q (M4) |
| 17 | H4_L, non-H4_L | les lectures de H4 et leurs contraires | HYPOTHÈSE | H4 : registre ; lectures : formalisateur |
| 18 | Lim_BM, Lim_Be, Lim_Me, Lim_Te, Lim_Tv, Lim_Tk | limites sorties de D38 et D39 | HYPOTHÈSE | formalisateur ; forme de M4-10 (b), provisoire |
| 19 | Clause M4-2 (a) étendue | aucun énoncé en `Bon`, `Mauvais`, `Tient` dans une base ni une observation | lecture de travail, provisoire (M5-8) | extension d'une clause elle-même provisoire de M4 |

## Signature à encoder

Tous les prédicats se lisent dans une situation ; un domaine `D(s)` par situation, peut-être vide ; `r` est la première.

| Prédicat | Places | Contrainte dans le modèle |
|---|---|---|
| `Cause(x, y)` | 2 | irréflexif ; l'effet existe (`y ∈ D(s)`) ; la cause peut être hors de `D(s)` ; Acyc non imposée |
| `Bon(y)`, `Mauvais(y)` | 1 | aucune, sauf limite nommée |
| `Tient(y, x)` | 2 | aucune |
| `Connaît(x, y)`, `Vise(x, y, z)` | 2, 3 | aucune |
| `HorsTemps(x)` | 1 | pour Nht, Préc_f, Pt |

Défini : inévitable, dans tous les domaines ; nécessaire, inévitable et sans cause dans aucune situation ; contingent, non inévitable ; fini, non nécessaire ; `x ⇝ y` dans `s`, suite finie de causes, d'un pas au moins ; `Val`, `Bon` ou `Mauvais` ; `N`, l'ensemble des nécessaires.

| Énoncé | Encodage |
|---|---|
| Exv, Exb, Exm | un `y ∈ D(r)` avec `Val`, `Bon`, `Mauvais` dans `r` |
| Cb, Cm | de même, `y` contingent |
| Fnd | `∀s ∀y∈D(s) : Val(y) → ∃x∈D(s) Tient(y, x)` |
| Dép | `N ≠ ∅ → ∀s ∀y∈D(s) : Val(y) → ∃x∈N Tient(y, x)` |
| O_T ; O_F ; O_D | `∀s ∀y∈D(s) : Val(y) → aucun x` avec `Tient(y, x)`, dans l'ordre `x ∈ D(s)` ; `x ∈ D(s)`, fini ; `x ∈ N` |
| O_N | `∀s, s′ ∀y∈D(s)∩D(s′)` : `Bon(y)` a la même valeur de vérité dans `s` et `s′`, `Mauvais(y)` aussi |
| Var_f ; Var_d | `∀s ∀y∈D(s)` : si `Val(y)` et `Tient(y, x)` pour un `x ∈ D(s)` fini ; pour un `x ∈ N`, il y a `s′` où `y` existe et où `Bon(y)` ou `Mauvais(y)` change de valeur de vérité |
| Bdep ; Bsc | `∀s ∀y∈D(s)` : `Bon(y) → ∃x Cause(x, y)` ; `¬∃x Cause(x, y) → Bon(y)` |
| Or_B | dans `r`, `∀y∈D(r)` : si `Bon(y)` et `y` a une cause, il y a `z ⇝ y` avec `Bon(z)` |
| Tdep | `∀s ∀y ∀x≠y : Tient(y, x) → Cause(x, y)` |
| Bon_V | `∃s : Bon(x)` |
| Bon_I | aucun `s`, aucun `y ∈ D(s)` avec `Mauvais(y)` et `x ⇝ y` |
| Bon_P | un `s`, un `y ∈ D(s)` avec `Bon(y)` et `x ⇝ y` |
| Bon_F | `∃s, y, z : Vise(x, y, z)`, et `∀s, y, z : Vise(x, y, z) → Bon(z)` dans `s` |
| Bon_S | un `s` où `x` existe, un `y ∈ D(s)` avec `Bon(y)` et `Tient(y, x)` |
| H4_L ; non-H4_L ; GB_L ; GN_L | `N ⊆ Bon_L` ; `N ∩ Bon_L = ∅` ; `N ∩ Bon_L ≠ ∅` ; `N ≠ ∅` et `N ∩ Bon_L = ∅` |
| Lim_Tk | `∀s ∀y ∀x : Tient(y, x) → ∃z Connaît(x, z)` |

« Dans `r` » : remplacer `∀s` par `r`. Mdep, Or_M : `Mauvais` à la place de `Bon`.

## Lectures suivies

- **D1 est un prédicat.** « Dieu est bon » se lit « tout être nécessaire l'est ». M5 écrit « un être nécessaire », jamais « l'être nécessaire » sans Un.
- **« Objectif »** nu n'entre dans aucune inférence ; ni « bon » dit d'un être nécessaire sans indice de lecture.
- **« Tenir à »** n'est pas « dépendre » (D19) : le premier porte sur la valeur, le second sur l'existence.
- **H2** nue est interdite : H2_s ou H2_u.
- Lien avec M4 : « personnel » n'est employé que par ses lectures K et F ; C, KV et KC ne sont dans aucune route de M5.
