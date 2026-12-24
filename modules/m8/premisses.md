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

Abréviations : `E(x)` : `x` est dans le domaine. `N(x)` : `x` existe dans toute situation et n'y a aucune cause (D2, sous FE). `cont(x)` : `x` manque dans une situation. `G` : `∃x N(x)`. `□`, `◇` : toutes, une situation.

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
| H3_C, Lim_C1c, Lim_C2, Lim_K1o, Lim_BM, H2_d, H2_s, Cnst | M2 à M5 |
| Bn, Lo, Mér | `□Bon(g)` ; `Lou(g)` dans `r` ; `∀x (Lou x → ◇(E x ∧ ¬Bon x))` |
| Bon_C, Bon_F | D41 |

## Lectures suivies

`Ma` = `Mauvais` dans les encodages et les témoins, sauf mention ; les routes T98 à T100 valent pour toute lecture, prémisses relues avec elle. H3 lu « tout être nécessaire » (M4-4).
