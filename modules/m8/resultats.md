---
title: "Question de Dieu : M8, résultats"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, silence, attributs, resultats]
status: draft
updated: 2026-12-24
---

# M8, résultats

Brouillon non contrôlé par le vérificateur. « RC » : dérivation par le cadre. Les modèles ont été évalués par un script du formalisateur, hors dépôt (voir « Contrôle »).

**Lecture de travail** : M4-2 (a), M5-8 (a), M6-2 (a), M7-1 (a), M8-1 (a). Elle porte sur tout statut qui emploie une base ou une observation, et sur les modèles où un être nécessaire porte un mot de M4 à M8.

Conventions : `{A} / {B}` : domaines de `r`, `s2` ; `x → y` : `x` cause `y` ; écrit pour `r` sauf mention ; tout ce qui n'est pas dit est vide. **Modèle 1**, `{a}` ; **modèle 2**, `{a} / ∅` ; **𝔑**, `{g, c} / {g}`, `g → c`.

## L22. Les mots de M8 n'ajoutent aucun énoncé ancien

Énoncé. Un énoncé sans mot de M8, vrai dans tout modèle du socle enrichi des prédicats de M8, l'est dans tout modèle du socle.
Preuve. Étendre un modèle du socle en laissant vides `Souffre`, `Jouit`, `Lésé`, `Lou`, `Répare`, `Peut`, `Veut`, `Faute`, `Empo` ; `Req` et `Grat` sont des abréviations. Aucune contrainte n'est violée (`Empo` vide est irréflexif).
Statut : DÉMONTRÉ. Niveau : modèle. N'emporte rien sur les hypothèses.

## T97. Les constats seuls n'excluent ni `G`, ni `¬G`

Énoncé. (a) Les quatre cas `{G, ¬G} × {Exm, ¬Exm}` ont chacun un modèle. (b) Un même modèle vérifie `G`, H3_C, H3_F, une connaissance de l'être nécessaire, Bon_C, Bon_F, H4_V, Om_C, Om_E, Kall, KM, PM, Eff, Exm, Grt, Nat, Ign, Irr, Lim_BM, Lim_C1c, Lim_C2, Lim_K1o.

En clair : un Dieu qui connaît tout, peut empêcher, choisit et vise le bien, avec un mal, une souffrance, un tort et un inconnu : aucune contradiction, tant que rien ne dit qu'il **veut** les empêcher, ni qu'il se fait connaître, ni qu'il répare.

Preuve. (a) `Mauvais(c)` dans 𝔑 ; 𝔑 nu ; `Mauvais(a)` au modèle 2 ; modèle 2 nu.
(b) **𝔑★** : `{g, d, c} / {g} / {g, c}` (`r`, `s2`, `s3`). `r` : `g → d → c`, `Choisit(g, d)`, `Vise(g, d, g)`, `Connaît(g, g)`, `(g, d)`, `(g, c)`, `(c, c)`, `Peut(g, c)`, `(g, d)`, `Bon(g)`, `Bon(d)`, `Mauvais(c)`, `Souffre(c)`, `Lésé(c)`. `s2` : `Connaît(g, g)`, `Bon(g)`. `s3` : `g → c`, `Connaît(g, g)`, `(g, c)`, `Peut(g, c)`, `Bon(g)`, `Mauvais(c)`. Seuls sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr.

Niveau : modèle. Statut : DÉMONTRÉ, SOUS la lecture de travail pour (b).
Conséquence. Il n'y a d'objection qu'avec un pont. **Coûte à** qui présente un constat comme objection : écrire le pont, avec son refus.

## T98. La forme logique du mal

Énoncé. (a) KM, PM, VM, Eff entraînent AG. (b) Exm, KM, PM, VM, Eff donnent `□¬G`. (c) De même pour chaque lecture `Ma`, constat et ponts lus avec elle.

Preuve. RC. Soit `g` nécessaire et `y` de `r` avec `Ma(y)` : KM, `Connaît(g, y)` ; PM, `Peut(g, y)` ; VM, `Veut(g, y)` ; Eff, contradiction. Donc si `N`, rien n'est `Ma` : AG. Avec le constat, non-`N` ; T3d, `□¬G`. (c) La preuve n'emploie rien de `Ma`.

| Route | Modèle commun | Prémisse retirée : témoin, `G` vrai |
|---|---|---|
| (b) | modèle 2, `Mauvais(a)` | Exm : modèle 1 ; KM : 𝔑, `Mauvais(c)`, `Peut(g, c)`, `Veut(g, c)` ; PM : `Connaît`, `Veut` ; VM : `Connaît`, `Peut` ; Eff : les trois, `c` existant |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Niveau : RC.
**Sœurs, à la même mesure** : Exm, SG donnent `G` (T65 (d), [M5](../m5/resultats.md)) ; Exm, Fnd, O_F donnent `G` (T65 (a), en mal). Même constat, ponts opposés.
Conséquence. Toute la route tient dans AG, que T66 (k) emploie déjà : M8 en écrit les raisons. **Coûte à** qui tient `G` et Exm : nier KM, PM, VM ou Eff, chacun avec son coût.

## T99. Le mal gratuit, et ce que requiert un bien

Énoncé. (a) Grt, KM, PM, Vg, Eff donnent `□¬G`. (b) `G`, KM, PM, Vg, Eff entraînent Bpg. (c) Si `y` est contingent et `z` inévitable, `¬Req(y, z)`.

Preuve. RC. (a) Comme T98, `y` gratuit et Vg à la place de VM. (b) Contraposée de (a). (c) `z` existe partout ; `Req(y, z)` donnerait `y` partout, contre `y` contingent.

| Route | Modèle commun | Prémisse retirée : témoin, `G` vrai |
|---|---|---|
| (a) | modèle 2, `Mauvais(a)` | Grt : `{g, c, d} / {g}`, `g → c`, `g → d`, `Mauvais(c)`, `Bon(d)`, `Empo(d, c)`, `Connaît(g, c)`, `Peut(g, c)` ; KM, PM, Vg, Eff : ceux de T98 |

Statut : (a), (b) DÉMONTRÉS SOUS HYPOTHÈSES ; (c) DÉMONTRÉ. Niveau : RC.
Conséquence. La réponse « un bien plus grand » ne porte pas le mal contingent sur la bonté d'un être nécessaire : ce bien doit être une chose qui pourrait manquer (ou dépendante, qui ne soit pas inévitable). **Coûte au** théiste qui garde les quatre ponts : affirmer Bpg pour chaque mal.
**Sœur** : « une chose mauvaise est compensée » avec « s'il n'existe aucun être nécessaire, aucun mal n'est compensé » donne `G` par L21 ; aucun motif n'en est connu.

## T100. La liberté des créatures

Énoncé. (a) Nat, KM, PM, Vl, Eff donnent `□¬G`. (b) `G` et ces quatre ponts entraînent Lib. (c) Lib ne retire aucune prémisse de T66 (d).

Preuve. RC. (a), (b) comme T99. (c) T66 (d) (H4_I, H2_s dans `r`, Cm) n'emploie aucun choix : la suite de causes va de l'être nécessaire au mal, que le choix d'un maillon soit libre ou non.

| Route | Modèle commun | Prémisse retirée : témoin, `G` vrai |
|---|---|---|
| (a) | modèle 2, `Mauvais(a)` | Nat : `{g, c, w} / {g}`, `g → w → c`, `Choisit(w, c)`, `Mauvais(c)`, `Connaît(g, c)`, `Peut(g, c)` ; les autres : T98 |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Niveau : RC.
Conséquence. La liberté peut justifier de ne pas vouloir empêcher (nier VM, garder Vl) ; elle ne rend pas l'être nécessaire sans effet mauvais (Bon_I). T67 (a) et (f) vont dans le même sens : la remontée par les causes porte le bien comme le mal. **Coûte à** qui répond par la liberté : Lib, pour tout mal, ou nier Vl.
**Sœur** : non trouvée avec motif.

## T101. « Il n'y a pas de meilleur » se retourne

Énoncé. H3_C, Lim_C1c, PMM, Mm donnent `□¬G`.

Preuve. RC. Soit `g` nécessaire. H3_C : `g` choisit un `y` dans une situation `s` ; Lim_C1c et FE : `y` existe dans `s`. PMM : une chose `z` d'une situation l'emporte sur `y`. Mm l'exclut.

| Route | Modèle commun | Prémisse retirée : témoin, `G` vrai |
|---|---|---|
| | `{a, b, e} / ∅`, `Empo(a, b)`, `(b, e)`, `(e, a)` | H3_C : `{g, c, d} / {g}`, `g → c`, `g → d`, `Empo` en cycle sur `g, c, d` ; Lim_C1c : le même et `Choisit(g, u)` ; PMM : 𝔑, `Choisit(g, c)` ; Mm : le premier témoin et `Choisit(g, c)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES, clause M4-2 (a). Niveau : RC.
Conséquence. La réponse « pas de meilleur » ne désarme l'argument du meilleur monde qu'en niant Mm ; gardée avec Mm, elle donne `¬G`. **Coûte à** qui tient un Dieu qui choisit et PMM : nier Mm.
**Sœur** : non trouvée.

## T102. Le tort sans réparation, des deux côtés

Énoncé. (a) Irr, Rpr donnent `□¬G`. (b) Exl, Rpa, Rpn donnent `G`.

Preuve. RC. (a) Si `N`, Rpr donne Rpa, contre Irr ; T3d. (b) Soit `w` lésé ; Rpa donne `z` qui répare ; Rpn donne `N(z)`.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 2, `Lésé(a)` | Irr : modèle 1 ; Rpr : modèle 1, `Lésé(a)` |
| (b) | 𝔑, `Lésé(c)`, `Répare(g, c)` | Exl : modèle 2 ; Rpa : modèle 2, `Lésé(a)` ; Rpn : modèle 2, `Lésé(a)`, `Répare(a, a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles de la ligne. Niveau : RC.
Conséquence. Le même tort sert les deux : sous (a) il reste, sous (b) il est réparé par un être nécessaire. Aucune des deux prémisses de départ n'est observée. **Coûte à** qui tient Irr sans Dieu : rien de logique, un coût existentiel. **Coûte à** qui tient `G` et Irr : nier Rpr.

## T103. Le silence

Énoncé. (a) Ign, Mc donnent `□¬G`. (b) Savc, Nk donnent `G`. (c) Sous `¬G`, il existe un `y` avec `Ign(y)` si et seulement si Savc.

Preuve. RC. (a) Soit `y` donné par Ign et `g` nécessaire : Mc donne un `x` nécessaire avec `Connaît(y, x)`, contre Ign. (b) Si `¬G`, Nk contredit Savc. (c) Sous `¬G`, la clause sur les êtres nécessaires est vide.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 2, `Connaît(a, a)` | Ign : modèle 1 ; Mc : 𝔑, `Connaît(c, c)` |
| (b) | 𝔑, `Connaît(c, c)` | Savc : modèle 2 ; Nk : modèle 2, `Connaît(a, a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES, clause M4-2 (a). Niveau : RC.
Rappel : T93 (b) (Par_s, Par_d : `¬G`) est la même forme avec `Dit`. Les deux ne sont pas liés sans un pont entre `Dit` et `Connaît`, non inscrit.
Route essayée et abandonnée : « un contingent connaît un être nécessaire » donne `G` par son seul énoncé (`N(x)` comprend l'existence) ; ce n'est pas une route.
Conséquence. L'ignorance sans faute ne coûte rien à qui tient `¬G` et un savoir ; elle coûte à qui tient `G` de nier Mc. Le savoir qu'elle suppose, pris avec Nk, va vers `G` sous un pont sans appui. **Coûte à** qui tient `G` et Ign : un être nécessaire caché.

## T104. La puissance

D2 n'en porte aucune. Énoncé. (a) Sous D4, Om_U équivaut à `¬G`. (b) `G`, Om_A entraînent qu'il n'y a qu'un être nécessaire. (c) `G`, Om_C, Om_E ont un modèle commun. (d) Om_E entraîne non-Pier.

Preuve. RC. (a) `y = x` : `◇Cause(x, x)` contredit D4 ; sous `¬G`, Om_U est vide. (b) Soient `g ≠ h` nécessaires ; Om_A : `g → h` quelque part, contre D2. (c) 𝔑, `Peut(g, c)`. (d) Pier donne `g` nécessaire, `y` contingent, `¬Peut(g, y)` dans une situation où `Cause(g, y)`, donc `y` existe (FE) : contre Om_E.

Statut : DÉMONTRÉ (a) ; (b), (d) SOUS HYPOTHÈSES ; (c) modèle. Niveau : RC, modèle.
Conséquence. La puissance sans restriction, mise dans la définition de Dieu, rendrait `¬G` vrai par définition : écartée (contrainte 9). « La pierre » ne contredit Om_E que si l'on affirme que la pierre est possible ; la pierre n'est alors pas contradictoire seule. **Coûte à** qui veut Om_A : n'avoir qu'un être nécessaire.
**Sœur** vers `G` : non trouvée.

## T105. Immuabilité, science, choix

Énoncé. (a) `G`, Kall, Imm_K, Lim_K1o entraînent que tout ce qui existe quelque part existe partout ; avec « un contingent existe », `□¬G`. (b) H3_C, Imm_C, Lim_C1c, Lim_C2 donnent `□¬G`. (c) Rappel : Cnst, H2_d et un contingent donnent `□¬G` (T51 (c)) ; H3_C, Cnst, Lim_C1c, Lim_C2 aussi (T55 (i)). (d) Sans immuabilité, 𝔑★ est un modèle.

Preuve. RC. (a) `c` existe dans `s` ; Kall : `Connaît(g, c)` dans `s` ; Imm_K : dans toute situation `t` ; Lim_K1o : `c` existe dans `t`. (b) H3_C : `g` choisit `y` dans `s` ; Imm_C : partout ; Lim_C2 : une `t` où `g` existe et ne cause pas `y` ; Lim_C1c : il le cause.

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| (a) | modèle 2, `Connaît(a, a)` | contingent : modèle 1, `Connaît(a, a)` ; Kall : 𝔑, `Connaît(g, g)` partout ; Imm_K : 𝔑, `Connaît(g, g)` partout, `(g, c)` dans `r` ; Lim_K1o : 𝔑, les deux partout |
| (b) | modèle 2 | H3_C : modèle 1 ; Lim_C2 : `{g, c} / {g, c}`, `g → c` et `Choisit(g, c)` partout ; Lim_C1c : modèle 1, `Choisit(a, a)` ; Imm_C : 𝔑, `Choisit(g, c)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES, clause M4-2 (a). Niveau : RC.
Conséquence. Une science de tout et une science qui ne varie pas ne vont pas ensemble avec un contingent. La même forme frappe le nécessitarisme impersonnel par Cnst et H2_d (T51 (c)), sans aucun mot personnel : **même mesure**. Sa sortie : faire varier la causalité sans choix, sans pourquoi dans ce qui est vrai partout (T30) ; celle du théiste : un choix qui varie, soit un accident (Simp_a perdue). **Coûte à** chacun : la variation, ou le contingent.
**Sœur** vers `G` : non trouvée.

## T106. Bonté nécessaire et mérite

Énoncé. Bn, Lo, Mér donnent `□¬G`.
Preuve. RC. `g` nécessaire : Lo, `Lou(g)` ; Mér : une situation où `g` existe et n'est pas bon ; Bn l'exclut.

| Modèle commun | Témoins, `G` vrai |
|---|---|
| modèle 2 | Bn : `{g} / {g}`, `Lou(g)`, `Bon(g)` dans `r` seul ; Lo : modèle 1, `Bon(a)` ; Mér : modèle 1, `Bon(a)`, `Lou(a)` |

Statut : DÉMONTRÉ SOUS HYPOTHÈSES. Niveau : RC. Pas de sœur trouvée.

## T107. Ce que le bien vise et choisit d'un mal

Énoncé. (a) Si `x` est Bon_C et Lim_BM, rien de ce que `x` choisit n'est mauvais. (b) Si `x` est Bon_F et Lim_BM, aucune chose mauvaise n'est la fin `z` d'une visée de `x`. (c) `G`, Bon_F, Tb_N, Cm ont un modèle commun. (d) « Gratuit » et « sans but donné » sont indépendants.

Preuve. RC pour (a), (b) : D41 dit bon tout ce que `x` choisit ou vise ; Lim_BM exclut qu'il soit mauvais. (c) 𝔑, `Vise(g, c, g)`, `Bon(g)`, `Mauvais(c)`. (d) Le même modèle : `c` a un but et est gratuit ; le témoin Grt de T99 : `c` n'a pas de but donné et n'est pas gratuit. Les deux autres cas : 𝔑, `Mauvais(c)` (gratuit, sans but) ; le témoin Grt, `Vise(g, c, d)` (ni l'un ni l'autre).

Statut : (a), (b) DÉMONTRÉS SOUS HYPOTHÈSES ; (c), (d) modèle. Niveau : RC, modèle.
Conséquence. Une chose mauvaise peut être visée, comme ce qui existe en vue d'une fin bonne ; elle n'est pas, chez un être Bon_F, la fin. Un « but donné qui serait un mal » (T93 (e)) est exclu par Bon_F et Lim_BM, non par le but. **Coûte à** qui tient Tb_N et Bon_F devant une chose nuisible : une fin bonne qu'il ne nomme pas.

## La forme d'évidence

« Le mal rend `G` moins crédible » n'est pas un énoncé du langage objet, et le cadre n'a pas de mesure sur les situations (T81 (d), [M6](../m6/resultats.md)). Compter des modèles n'est pas mesurer. Elle est **non formulée**, et de même « le bien rend `G` plus crédible ». Ce qui s'écrit : un constat et un « si » (T98 à T103), où tout le poids est dans le « si » (L21).

## Récapitulation

| Résultat | Vers | Sœur avec motif |
|---|---|---|
| T98, T99, T100 | `¬G` | T98 : T65 (a), (d) ; T99, T100 : non trouvée |
| T101 | `¬G` | non trouvée |
| T102 | les deux | (a) et (b) |
| T103 | les deux | (a) et (b) |
| T104 (a) | `¬G` | non trouvée |
| T105, T106 | `¬G` | non trouvée |

## Ce qui ne se tire pas : extensions NON VALIDES

- Exm ne donne pas `¬G` sans les quatre ponts (T97).
- `G` et H3, H4_V ne donnent ni VM, ni Mc, ni Rpr (𝔑★).
- Lib ne donne pas que l'être nécessaire est sans effet mauvais.
- `¬G` ne donne pas qu'aucun tort n'est réparé.

## Pas fragiles

- T99 (c) dépend de la lecture modale de `Req` (M8-4).
- T101 dépend de ce que Mm porte sur « tout ce qui peut exister ».
- T104 (a) dépend de ce que « toute chose » comprend `x`.
- T105 (a) emploie `Connaît` au sens « sait que `y` existe » et Lim_K1o.

## Contrôle

Script du formalisateur, hors dépôt (`check.py`, `run.py`, dossier temporaire) : modèles communs et témoins de T98 à T103, T105, T106 et 𝔑★ évalués, aucun échec ; 400 000 modèles tirés au hasard (au plus trois choses, trois situations) sans contre-exemple aux routes, à T99 (c), T104 (a), (b) et T107 (a), (b). Non contrôlés par script : (d) de T104, les témoins de (d) de T107 hors le premier, L22. Une recherche au hasard n'est pas une preuve.
