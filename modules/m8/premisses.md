---
title: "Question de Dieu : M8, prémisses et signature"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, silence, attributs, premisses]
status: draft
updated: 2026-12-24
---

# M8, prémisses

Aucune prémisse propre à M8 n'est admise. Les définitions D59 à D68 sont proposées. Ce qui vient de l'utilisateur : rien de propre à M8 n'a été trouvé.

## Décisions provisoires employées

| Décision | Ce qu'elle fixe ici |
|---|---|
| M4-2 (a) | `Choisit`, `Connaît`, `Vise` hors des bases et observations |
| M5-4 (a), M5-8 (a) | forme conditionnelle de H4 ; `Bon`, `Mauvais` hors des bases et observations |
| M6-1, M6-2 (a) | mots de M6 hors des bases et observations |
| M7-1 (a), M7-8 (a) pour `Doit` | mots de M7 de même ; `Doit` sur une action |
| proposée ici (M8-1 (a)) | les mots de M8 de même ; **lecture de travail non arbitrée** |

## Signature à encoder

Toutes les relations et prédicats sont évalués par situation. Les domaines peuvent être vides. `u` désigne un objet hors de tout domaine.

| Symbole | Places | Contrainte |
|---|---|---|
| `Cause(y, x)` | 2 | `y ≠ x` (D4) ; FE : `x` existe là |
| `Connaît(x, y)`, `Choisit(x, y)`, `Vise(x, y, z)` | 2, 2, 3 | aucune (les limites sont des hypothèses) |
| `Bon`, `Mauvais`, `Erre` | 1 | aucune |
| `Souffre`, `Jouit`, `Lésé`, `Lou` | 1 | aucune |
| `Répare(z, w)`, `Peut(x, y)`, `Veut(x, y)`, `Faute(y, x)` | 2 | aucune |
| `Empo(z, y)` | 2 | irréflexif |

Abréviations : `E(x)` : `x` est dans le domaine. `N(x)` : `x` existe dans toute situation et n'y a aucune cause (D2, sous FE). `cont(x)` : `x` existe dans la situation lue et manque dans une autre (D3). `∀y`, `∃y`, sauf mention, portent sur ce qui existe dans la situation lue ; dans `∃z Connaît(y, z)`, sur toute chose, absente comprise. `G` : `∃x N(x)`. `□`, `◇` : toutes, une situation. `Q(x)`, « `x` est quelqu'un » : `◇∃u∃v (Connaît(x,u) ∨ Choisit(x,u) ∨ Vise(x,u,v))`, « connaît, choisit ou vise dans une situation au moins » (D33 ; lecture de travail du vérificateur). « Quiconque » dans Bvm et Pem porte sur les choses de `r`, Nmq sur les maux de `r` (lecture de travail du vérificateur).

| Énoncé | Encodage, dans `r` sauf mention |
|---|---|
| Exm, Exs, Exl | `∃y Mauvais(y)` ; `∃y Souffre(y)` ; `∃w Lésé(w)` |
| KM, PM, VM | `∀g (N g → ∀y (Ma y → Connaît(g,y)))`, `Peut`, `Veut` |
| Eff | `∀g (N g → ∀y ¬(Connaît(g,y) ∧ Peut(g,y) ∧ Veut(g,y)))`, `y` dans le domaine |
| Grt | `∃y Grat(y)`, `Grat` comme en D64, avec `Ma = Mauvais` ; `Req(y,z)` sur toutes les situations |
| Vg, Vl | comme VM, pour `Grat(y)` ; pour `Ma(y) ∧ ¬∃w (cont w ∧ Choisit(w,y))` |
| Nat | `∃y (Ma y ∧ ¬∃w (cont w ∧ Choisit(w,y)))`, `w` dans le domaine de `r` |
| PMM | pour toute situation `s` et `y` de `D(s)`, il y a `t` et `z` de `D(t)` avec `Empo(z,y)` en `t` |
| Mm | `∀g N g` : si `Choisit(g,y)` dans une `s`, aucun `t`, `z` de `D(t)` avec `Empo(z,y)` en `t` |
| Irr, Rpa | `∃w (Lésé w ∧ ¬∃z Répare(z,w))` ; `∀w (Lésé w → ∃z Répare(z,w))` |
| Rpr | `∃g N g → Rpa` |
| Rpn | `∀w ∀z (Lésé w ∧ Répare(z,w) → N z)` |
| Ign | D65 |
| Mc | `∃g N g → ∀y (cont y ∧ ∃z Connaît(y,z) ∧ ¬∃x (N x ∧ Faute(y,x)) → ∃x (N x ∧ Connaît(y,x)))` |
| Savc, Nk | `∃y (cont y ∧ ∃z Connaît(y,z))` ; `¬G → ¬Savc` |
| Om_U, Om_A, Om_C | pour tout `g` nécessaire et `y` qui existe dans une situation (`y ≠ g` ; `y` contingent), `◇Cause(g,y)` |
| Om_E | `□∀y` contingent : `Peut(g,y)` |
| Pier | `◇∃g ∃y (N g ∧ cont y ∧ Cause(g,y) ∧ ¬Peut(g,y))` |
| Kall, Imm_K | `□∀y Connaît(g,y)` ; `◇Connaît(g,y) → □Connaît(g,y)` |
| Imm_C | `◇Choisit(g,y) → □Choisit(g,y)` |
| Lim_K1o | `Connaît(x,y)` dans `s` entraîne `y` dans `D(s)` |
| Lim_C1c | `Choisit(x,y)` entraîne `Cause(x,y)` |
| Lim_BM | rien de ce qui existe dans `s` n'y est bon et mauvais |
| H3_C, Lim_C2, H2_d, H2_s, Cnst | M2 à M5 |
| Bn, Lo, Mér | `□Bon(g)` ; `Lou(g)` dans `r` ; `∀x (Lou x → ◇(E x ∧ ¬Bon x))` |
| Bon_C, Bon_F | D41 |

## Encodages des hypothèses ajoutées par le débat

Écrits par le formalisateur à partir des textes de [hypotheses.md](hypotheses.md) ; comparaison faite à la lecture par le vérificateur : encodages identiques aux siens, sauf Bcm, corrigé ci-dessous (R-1). Les énoncés en attente d'un terme ne sont pas encodés ; les symboles sur l'état ne sont pas admis.

| Énoncé | Encodage, dans `r` sauf mention |
|---|---|
| `Sait_e`, `Peut_e`, `Veut_e` (termes proposés) | 2 places, aucune contrainte ; KM_e, PM_e, VM_e, Eff_e : comme KM, PM, VM, Eff, sur `Souffre` |
| SG_S, SG_T, SG_E | `¬G → ¬∃y Souffre(y)` ; de même `Lésé`, `Erre` |
| Req_m, Req_K | les formes de D64 ([definitions.md](definitions.md)) ; Grt_K, Bpg_K, Vg_K comme Grt, Bpg, Vg avec Req_K ; Grt, Bpg et Vg (Vg_m) de même avec Req_m |
| Bvm, Bvm_p | `∀x∀y (Bon x ∧ Mauvais y ∧ Connaît(x,y) → Veut(x,y))` ; Bvm_p ajoute `Peut(x,y)` à l'antécédent |
| Bcm ; Vm_sans | `∃x∃y (Bon x ∧ Mauvais y ∧ Connaît(x,y))` ; `¬G → ¬∃x∃y (Bon x ∧ Mauvais y ∧ Veut(x,y))` ; sous M8-8 (b), Bcm et Bvm se lisent toutes deux avec `SaitMal` |
| Pont_BV | `∀x (Bon x ∧ ∃u Choisit(x,u) → ∀y (Mauvais y → Veut(x,y)))` |
| KM_P, PM_P, VM_P, VM_B | comme KM, PM, VM, l'antécédent `N g ∧ Q g` ; PM_P pour `y` contingent ; VM_B ajoute `Bon g` |
| Cm ; SG_P | `∃y (Mauvais y ∧ cont y)` ; `¬∃g (N g ∧ Q g) → ¬∃y Mauvais y` |
| Lim_Ve, Lim_Ré | dans toute situation : `∃y Veut(x,y)` (ou `∃w Répare(x,w)`), avec `x` existant, entraîne que `x` y connaît, choisit ou vise ; `y` est pris parmi ce qui existe là (convention ci-dessus), et la route tient aussi s'il n'est pas requis qu'il existe |
| Nat_s ; Lib_s ; Vl_s | un mal que nul contingent ne choisit, et qui n'est issu par une suite finie de causes d'aucune chose qu'un contingent choisit ; sa négation ; VM pour ces maux |
| PMM_c ; Mm_c | PMM, `y` et `z` contingents ; Mm, `z` contingent |
| Exch, Nch ; Mxr, Nmx | `∃w∃u (cont w ∧ Choisit(w,u))`, `¬G → ¬Exch` ; non-PMM (lue dans une situation quelconque, non dans `r`), `¬G → PMM` |
| Exlo, Nlo ; Exj, Njo | `∃x Lou(x)`, `¬G → ¬∃x Lou(x)` ; `∃x Jouit(x)`, `¬G → ¬∃x Jouit(x)` |
| Irr_sans, Grt_sans | `¬G → Irr` ; `¬G → Grt` |
| Imm_F ; Kall_P | `∀g (N g → (◇Vise(g,y,z) → □Vise(g,y,z)))` ; `∀g (N g ∧ ◇∃u Connaît(g,u) → □∀y Connaît(g,y))` |
| Lim_F2 | `Vise(x,y,z)` dans `s` entraîne une `t` où `x` existe et n'est cause, directe ou par intermédiaires, de `y` |
| Sœur de motif, connaître | pour tout `g` nécessaire, si `Cause(g, y)` dans `s` et non dans une `t`, alors `Connaît(g, y)` dans `s` |
| Sœur de motif, viser | pour tout `g` nécessaire, si `Cause(g, y)` dans `s` et non dans une `t`, alors `∃z Vise(g, y, z)` dans `s` |
| Lj_n, Lj_t | non encodées : elles parlent de l'examen, non des choses |

## Lectures suivies

`Ma` = `Mauvais` dans les encodages et les témoins, sauf mention ; les routes T98 à T100 valent pour toute lecture, prémisses relues avec elle (sous S, T et E, les ponts portent sur l'existence de la victime). H3 lu « tout être nécessaire » (M4-4).
