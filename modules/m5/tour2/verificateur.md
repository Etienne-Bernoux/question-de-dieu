---
title: "Question de Dieu : M5, second tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, bien, mal, objectif, verification]
status: draft
updated: 2026-12-24
---

# M5, second tour : verdicts du vérificateur formel

Objet : les énoncés E-1 à E-14 du [débat](../debat.md), les treize routes ajoutées, les équivalences annoncées, l'effacement du mot moral, et l'effet sur M4. Aucune réplique du second tour n'a été lue. Je juge si une conclusion suit, jamais si une prémisse est vraie.

Verdicts : VALIDE ; VALIDE SOUS RÉSERVE, avec ce qui manque ; INVALIDE, avec un contre-modèle ; NON CONTRÔLÉ PAR SCRIPT. « Mécanique » : aucun contre-modèle dans les classes finies du premier tour (2 choses et 2 situations, 3 et 2, 2 et 3, 3 et 3, une chose de plus hors de tout domaine). Script, commandes et codes : [annexes](../../../annexes/verifications.md), section « M5, second tour (2026-12-24) ».

Notation des [résultats](../resultats.md). « Le lot » : Pr_c et Pc partout, Pn_i. (b) se lit « aucun cycle ». Les choix successifs ne passent pas en script.

## Synthèse

- **Les treize routes ajoutées sont valides**, et aucune prémisse n'y est superflue. Deux portées sont trop fortes : (l) et Lim_Tk en (n) se contentent de `r`.
- **E-1 à E-14** : valides, sauf une partie de E-13. « T55 contre H3_C vaut contre H4_C » est faux de T55 (h).
- **Asymétrie, comptée** : 3 routes sur 8 vers `G` ont une prémisse que leur conclusion rend vraie ; 22 sur 24 vers `¬G`. Les 8 routes vers `G` affirment une existence ; 8 sur 24 vers `¬G`. Une seule route est sa conclusion récrite, T66 (c).
- **O_F′ est entraînée par `G`**, O_F ne l'est pas. « Sœurs exactes » est faux à la lettre : l'échange mot à mot envoie O_D sur O_F, non sur O_F′. Mais O_D équivaut à « s'il existe un être nécessaire, O_D », dont l'image est O_F′.
- **Le mot moral** : un prédicat neuf, le même partout, laisse les 32 routes valides ; ce test ne sépare rien. Le critère du synthétiseur sépare : T65 (c) d'un côté, T66 (f), (f′), (g), (h) de l'autre se passent du mot. En (h), tout dépend de savoir si `Tient` est un mot moral.
- **M4** : sous « choses qui existent », T54 (d), T55 (d) et « Has est plus forte que Fdep » tombent toutes les trois, par le même modèle. Sous « toutes choses », les trois tiennent.

## 1. E-1 à E-14

| Énoncé | Ce que j'encode, et la source | Verdict | Réserve, ou ce que le contrôle ajoute |
|---|---|---|---|
| E-1, Bdep | Bdep ⇔ non-H4_V, sous le lot (N7) | VALIDE | De Bdep à non-H4_V, rien n'est employé. Retour : les trois prémisses du lot, Pr_c et Pc partout |
| E-1, Bsc | Bsc ⇔ « tout être nécessaire est bon dans toute situation », sous le lot (N7) | VALIDE | Même partage |
| E-1, Bsc dans `r` | Bsc dans `r` ⇔ « tout être nécessaire est bon dans `r` », sous Pr_c dans `r`, Pc partout, Pn_i (Th-5) | VALIDE | Même partage |
| E-1, Or_B, Or_M | Or_B ⇔ « l'être nécessaire est bon dans `r` », sous Exb, L7, Uniq (Th-5) ; Or_M de même, avec Exm | VALIDE | Voir la [partie 3](#3-les-équivalences-annoncées) : chaque sens a ses prémisses |
| E-1, Bdep et Bsc | ensemble dans `r` ⇔ Pr dans `r` (Na-1) | VALIDE | Aucune autre prémisse |
| E-2 | Exv ; Dép_F, Var_f dans `r` ; O_N ⊢ `G`. Sous Exv, Dép_F et O_F′ dans `r` ⇔ `G` (Th-1, Sc-1) | VALIDE | `G` entraîne Dép_F et O_F′, dans `r` et partout. Elle n'entraîne pas O_F |
| E-3 | SG : « s'il n'existe aucun être nécessaire, rien de mauvais n'existe dans `r` » ; AG : « s'il existe un être nécessaire, rien de mauvais n'existe dans `r` » (Mo-2). Exm, SG ⊢ `G` ; Exm, AG ⊢ `¬G` ; Fnd, O_F ⊢ SG ; Dép, O_D ⊢ AG | VALIDE | Aucune réciproque : SG ne donne pas Fnd, AG ne donne pas Dép |
| E-4 | T65 (e) et sa jumelle en mal ; T66 (l) ; T66 (p), « tout être nécessaire est mauvais dans une situation au moins » (Sc-2, Sc-11) | VALIDE | Les témoins écrits du sceptique sont exacts, sauf la chaîne, contrôlée à la main. En (e), Pc dans `r` ne suffit pas. En (l), `r` suffit |
| E-5 | IF : « dans `r`, une chose a une valeur qu'elle ne tient de l'attitude d'aucune chose non nécessaire » ; ID : « d'aucun être nécessaire » (Mo-12) | VALIDE | IF et ID entraînent chacune Exv. O_F ne suit pas de IF, ni O_D de ID |
| E-6 | non-H3_K, Lim_Tk ⊢ O_D ; `G`, non-H3_F ⊢ GN_F ; `G`, non-H3_K, Lim_Tk ⊢ GN_S ; T66 (n) (Né-5, Né-6) | VALIDE | En (n), Lim_Tk dans `r` suffit |
| E-7 | Fnd_f : « toute chose qui a une valeur la tient de l'attitude d'une chose non nécessaire qui y existe » (Na-12). H4_V, Fnd_f, Tdep ⊢ `¬G` | VALIDE | Fnd_f et Tdep partout, `r` ne suffit pas. Sans Exv, Fnd_f et O_F se concilient |
| E-8 | Fnd ⇔ `G` sous Exv, O_F, Dép dans `r` ; `¬`Bdep ⇔ `G` sous Bsc et le lot (Na-4) | VALIDE | Vers `G` : Exv et O_F ; retour : Dép seule. Vers `G` : le lot ; retour : Bsc seule, et Bsc dans `r` suffit |
| E-9 | `Vient(y, x)` à la place de `Tient` ; Fnd_v, O_Fv, Dép_v, O_Dv (Né-1 à Né-3) | VALIDE | Lim_TV n'est pas employée dans les routes. Aucun couple ne donne l'autre, même avec elle ; GP_K ne suit pas, même avec Lim_Tk |
| E-10 | 𝔑, `Bon(g)`, `Bon(c)`, `Tient(c, g)` (Né-10) | VALIDE | `g` est Bon_V, Bon_I, Bon_P, Bon_S, sans connaître, choisir ni viser. Sous Lim_Tk, retirer `Tient` : V, I, P restent, S tombe |
| E-11 | Red_N, sceptique l. 78, lue matériellement ; Exm ⊢ `¬G` | VALIDE | Red_N donne AG à elle seule, d'où la route. Même résultat que la chose qui réprouve existe ou non |
| E-12 | sous O_N, Var_f ⇔ O_F, Var_d ⇔ O_D (Sc-10) | VALIDE | À portée égale : `r` avec `r`, partout avec partout. Var_f dans `r` ne donne pas O_F partout. O_N ne sert que de Var vers O |
| E-13 | C : « `x` choisit une chose dans une situation au moins, et tout ce qu'il choisit, où que ce soit, y est bon » (Mo-7) | VALIDE SOUS RÉSERVE | T63 (a), séparations, T62 : valides. « T55 vaut contre H4_C » : INVALIDE pour (h), plus bas. « Bon_C entraîne Pers_C » vaut d'un être nécessaire, ou sous Lim_C1e |
| E-14, règle générale | si `Γ, P ⊢ X`, alors `Γ, (si non-X, P) ⊢ X`, et `X ⊢ (si non-X, P)` | VALIDE | À la main : sous non-`X`, `P` revient, donc `X`. Confirmé sur les 96 prémisses des 32 routes, une à une, puis toutes ensemble |
| E-14, Has | Has lue des seules choses qui existent ne donne ni GI_F ni Fdep | VALIDE | [Partie 5](#5-m4--les-deux-lectures-de-has) |

E-7 et E-9 annoncent `□¬G`. Le script montre `¬G` ; `G` a la même valeur dans toutes les situations d'une structure (T3d), donc `□¬G` suit.

**Le contre-modèle de E-13.** T55 (h) demande un choix de l'être nécessaire *dans toute situation*. C n'en demande qu'un, quelque part. 𝔑, `Bon(c)`, `Choisit(g, c)` dans `s1` : H4_C, Pn_i, (c′_tot), Lim_C1c, Lim_C2 sont vraies, et `G` aussi. Les lignes (b), (c), (f), (g), (i) valent contre H4_C, chaque prémisse restant nécessaire.

**Modèles de séparation de C.** C seule vraie de `g` : `{g, c, d} / {g}`, `g → c`, `Mauvais(c)`, `Bon(d)`, `Choisit(g, d)` ; Lim_C1c y est fausse, et doit l'être, car avec elle C donne P. V, I, P, F, S vraies de `g` et C fausse : 𝔑, `Bon(g)`, `Bon(c)`, `Tient(c, g)`, `Vise(g, c, c)`. Ligne en T63 (a) : C vraie, 𝔑, `Bon(c)`, `Choisit(g, c)` ; C fausse, 𝔑. Le lot, (b), Lim_C1c et Lim_C2 y sont vraies.

## 2. Les routes des deux camps

Trois questions. **(i)** Quelle prémisse est entraînée par la conclusion ? **(ii)** Quelle prémisse entraîne qu'une chose existe ? **(iii)** Chaque prémisse a-t-elle un modèle où la conclusion est fausse ? Si oui, la route est *informative* ; si toutes les prémisses sont entraînées par la conclusion, elle est *récrite*. Sans autre mention, une prémisse d'existence porte sur `r`. Toutes ces routes sont valides, sans prémisse superflue.

### Vers `G`

| Route | Prémisses | (i) rendue vraie par `G` | (ii) existence | (iii) |
|---|---|---|---|---|
| T65 (a) | Exv ; Fnd, O_F dans `r` | aucune | Exv | informative |
| T65 (b) | Exv ; Fnd, Var_f dans `r` ; O_N | aucune | Exv | informative |
| T65 (c) | `¬`Bdep ; le lot | aucune | `¬`Bdep, quelque part | informative |
| T65 (a′), ajoutée | Exv ; Dép_F, O_F dans `r` | Dép_F | Exv | informative |
| T65 (b′), ajoutée | Exv ; Dép_F, Var_f dans `r` ; O_N | Dép_F | Exv | informative |
| T65 (d), ajoutée | Exm, SG | SG | Exm | informative |
| T65 (e), ajoutée | Exb, Pr_cB, Or_B, Pc partout, (b), choix, Pn_i | aucune | Exb | informative |
| T65 (f), ajoutée | IF ; Fnd dans `r` | aucune | IF | informative |

### Vers `¬G`

| Route | Prémisses | (i) rendue vraie par `¬G` | (ii) existence | (iii) |
|---|---|---|---|---|
| T66 (a) | Exv ; Dép, O_D dans `r` | Dép, O_D | Exv | informative |
| T66 (b) | Exv ; Dép, Var_d dans `r` ; O_N | Dép, Var_d | Exv | informative |
| T66 (c) | H4_S, O_D | les deux | aucune | **récrite** |
| T66 (c′) | non-H4_S, Exb ; Dép dans `r` | non-H4_S, Dép | Exb | informative |
| T66 (d) | H4_I, H2_s, Cm | H4_I, H2_s | Cm | informative |
| T66 (d′) | non-H4_P, H2_s, Cb | non-H4_P, H2_s | Cb | informative |
| T66 (e) | H4_V, Bdep | H4_V | aucune | informative |
| T66 (e′) | non-H4_V, Bsc dans `r` | non-H4_V | aucune | informative |
| T66 (f) | H4_P, Nht, Préc_f | H4_P, Nht | aucune | informative |
| T66 (f′) | non-H4_I, Nht, Préc_f | non-H4_I, Nht | aucune | informative |
| T66 (g), Has | H4_F, Has « toutes choses » | H4_F | aucune | informative |
| T66 (g), Fdep | H4_F, Fdep | H4_F | aucune | informative |
| T66 (g), Nht et Pt | H4_F, Nht, Pt | H4_F, Nht | aucune | informative |
| T66 (g), Préc_f | H4_F, Nht, Préc_f, Lim_F1c | H4_F, Nht | aucune | informative |
| T66 (h), Kdep | H4_S, Lim_Tk, Kdep | H4_S | aucune | informative |
| T66 (h), Nht et Pt | H4_S, Lim_Tk, Nht, Pt | H4_S, Nht | aucune | informative |
| T66 (i), ajoutée | Bdep, Bsc dans `r` | aucune | aucune | informative |
| T66 (j), ajoutée | H4_V ; Fnd, O_D, Tdep partout | H4_V, O_D | aucune | informative |
| T66 (k), ajoutée | Exm, AG | AG | Exm | informative |
| T66 (l), ajoutée | Uval, Bdep, Mdep ; `r` suffit | aucune | aucune | informative |
| T66 (m), ajoutée | ID ; Dép dans `r` | Dép | ID | informative |
| T66 (n), ajoutée | Exv ; Dép dans `r` ; non-H3_K ; Lim_Tk, `r` suffit | Dép, non-H3_K | Exv | informative |
| T66 (o), ajoutée | H4_V ; Fnd_f, Tdep partout | H4_V | aucune | informative |
| T66 (p), ajoutée | « tout être nécessaire est mauvais » ; Mdep partout | la première | aucune | informative |

### Totaux

| Camp | Routes | (i) une prémisse rendue vraie | (ii) une existence | (iii) informatives | récrites |
|---|---|---|---|---|---|
| Vers `G`, anciennes | 3 | 0 | 3 | 3 | 0 |
| Vers `G`, ajoutées | 5 | 3 | 5 | 5 | 0 |
| **Vers `G`, toutes** | **8** | **3** | **8** | **8** | **0** |
| Vers `¬G`, anciennes | 16 | 16 | 5 | 15 | 1 |
| Vers `¬G`, ajoutées | 8 | 6 | 3 | 8 | 0 |
| **Vers `¬G`, toutes** | **24** | **22** | **8** | **23** | **1** |

Je compte (g) pour quatre et (h) pour deux, comme le sceptique ; la jumelle en mal de T65 (e) n'est pas comptée. Si T66 (c) sort des routes, comme le débat le demande, il en reste 23 vers `¬G`, dont 21 en (i).

**Ce que ces nombres ne disent pas.**

- La colonne (i) dépend de l'écriture. Par E-14, toute route se récrit avec une prémisse rendue vraie par sa conclusion. La route du sceptique, Exv, Dép_F et O_F′, vers `G`, en a deux ; elle est valide et informative. Elle n'est pas dans les treize.
- La colonne (i) dépend aussi de la conclusion lue. T65 (c) lue vers GB_V, comme T65 l'écrit, a une prémisse rendue vraie : `¬`Bdep. T65 (e) lue vers « un être nécessaire est bon dans `r` » en a une : Exb.
- La colonne (ii) vient de la forme des conclusions. Dans la situation unique et vide, `G` est fausse : toute route vers `G` y a une prémisse fausse. De même, toute route vers `¬G` a une prémisse fausse dans le modèle 1. Une route exclut chaque modèle où sa conclusion est fausse ; cela vaut des deux camps.
- T66 (l) n'a aucun modèle fini avec E1, Pc et (b). Le sceptique l'écrivait (T19).

## 3. Les équivalences annoncées

| Annonce | Verdict | Prémisses de chaque sens |
|---|---|---|
| Bdep et Bsc ⇔ Pr (naturaliste, objection 1) | VALIDE dans `r` | aucune |
| Bsc dans `r` ⇔ sa conclusion (théiste O5 (b)) | VALIDE | aller : aucune ; retour : Pr_c dans `r`, Pc partout, Pn_i |
| Or_B ⇔ « **un** être nécessaire est bon dans `r` » (théiste O5 (a)) | VALIDE | aller : Exb et L7, sans Uniq ; retour : L7 et Uniq, sans Exb |
| Or_B ⇔ « **tout** être nécessaire est bon dans `r` » | VALIDE | aller : Exb, L7, Uniq ; retour : L7 |
| Or_M, avec Exm | VALIDE | mêmes partages |
| Bdep ⇔ non-H4_V ; Bsc ⇔ « tout être nécessaire est bon partout » (N7) | VALIDE | aller : aucune ; retour : le lot |

« Aller » va de la prémisse à la conclusion qu'elle redit. Sans Uniq, le retour vers Or_B tombe avec « un être nécessaire » : `{g, h, y}`, `h → y`, `Bon(g)`, `Bon(y)` ; `g` est bon, et le bien `y` ne remonte qu'à `h`, qui ne l'est pas. Sans (b), il tombe aussi : `{a, b, g, y}`, `a → b → a`, `a → y`, `Bon(g)`, `Bon(y)`.

### Dép′ et O_F′, « sœurs exactes » ?

**Ce qui est vrai.** Dép′ et Dép_F sont un seul énoncé : sans être nécessaire, tout ce qui existe est non nécessaire. `G` entraîne Dép′ et O_F′ ; `¬G` entraîne Dép et O_D. Sous Exv, chaque couple équivaut à sa conclusion.

**O_F′ est entraînée par `G`.** Son « s'il n'existe aucun être nécessaire » est alors faux. O_F entraîne O_F′, non l'inverse. O_F n'est pas entraînée par `G` : 𝔑, `Bon(c)`, `Tient(c, c)`.

**Ce qui est faux.** La substitution « nécessaire » contre « non nécessaire », `G` contre `¬G`, envoie :

| Énoncé vers `¬G` | Image par substitution | Est-ce l'énoncé du sceptique ? |
|---|---|---|
| Dép, « s'il existe un être nécessaire, toute valeur se tient de l'attitude d'un être nécessaire » | « s'il n'existe aucun être nécessaire, toute valeur se tient de l'attitude d'une chose non nécessaire » | oui, Dép′ |
| O_D, « aucune valeur ne se tient de l'attitude d'un être nécessaire » | « aucune valeur ne se tient de l'attitude d'une chose non nécessaire » : O_F | non |
| « S'il existe un être nécessaire, O_D » | O_F′ | oui |

O_D et « s'il existe un être nécessaire, O_D » sont équivalentes. Selon celle qu'on écrit, l'image est O_F ou O_F′. La substitution ne respecte donc pas l'équivalence, parce que `¬G` n'est pas « une chose non nécessaire existe ». Poussée jusqu'au bout, elle change la condition de Dép en « s'il existe dans `r` une chose non nécessaire » ; Exv et O_F donnent alors « rien de non nécessaire n'existe dans `r` », plus fort que `G`.

**Verdict.** Dép′ est la sœur exacte de Dép. O_F′ est celle d'O_D dans l'une de ses deux écritures équivalentes, O_F dans l'autre. La logique ne choisit pas. Elle répond en revanche à la question (2) de la partie 2 du débat : dire qu'O_D « contient sa condition » et qu'O_F′ « la reçoit du dehors » est exact de la phrase, non de l'énoncé.

## 4. Effacer le mot moral

Trois tests, du plus faible au plus fort.

1. **Même mot neuf partout** : `Bon` et `Mauvais` remplacés dans toutes les prémisses par les mêmes prédicats neufs. C'est la demande à la lettre.
2. **Un mot neuf par prémisse**, `Tient` gardé. C'est exactement le critère du débat, (vi) : remplacer chaque prémisse par sa conséquence la plus forte sans mot moral.
3. **Un mot neuf par prémisse, `Tient` compris.**

Le test 1 ne peut pas échouer : aucune prémisse n'emploie autre chose que la forme de `Bon` et `Mauvais`, et `G` ne les contient pas (L18 (b)). « La route reste valide pour un prédicat quelconque » est donc vrai des 32 routes. Cela dit que la validité ne doit rien au sens du mot, non que le mot ne travaille pas. Le mot travaille quand il relie deux prémisses ; le test 2 le voit.

| Camp | Route | Test 1 | Test 2 | Test 3 |
|---|---|---|---|---|
| `G` | T65 (c) | tient | **tient** | **tient** |
| `G` | T65 (a), (b), (a′), (b′), (d), (e), (f) | tient | tombe | tombe |
| `¬G` | T66 (f), (f′), (g) quatre fois | tient | **tient** | **tient** |
| `¬G` | T66 (h) deux fois | tient | **tient** | tombe |
| `¬G` | T66 (a), (b), (c), (c′), (d), (d′), (e), (e′), (i) à (p) | tient | tombe | tombe |

| Camp | Routes | Test 1 | Test 2 | Test 3 |
|---|---|---|---|---|
| Vers `G` | 8 | 8 | 1 | 1 |
| Vers `¬G` | 24 | 24 | 8 | 6 |

- **Le moraliste a raison pour (h) si `Tient` n'est pas un mot moral.** H4_S donne à elle seule « tout être nécessaire a une attitude dont une chose tient » ; Lim_Tk en fait une connaissance. Le synthétiseur a raison de dire que `Tient` y travaille. Le désaccord porte sur le classement de `Tient`, non sur la logique.
- **(i) tombe au test 2.** `Bon` relie Bdep à Bsc. Il ne disparaît que de leur conjonction, Pr.
- **T65 (c)** ne tient que pour `G`. Vers GB_V, un mot par énoncé la fait tomber : le mot « bon » y sert à passer de `G` à GB_V, comme le moraliste l'écrit.
- **Aucune des treize routes ajoutées ne passe le test 2.** Le mot moral y travaille partout.

## 5. M4 : les deux lectures de Has

« Toutes choses » : dans aucune situation `Vise` n'est vrai de quoi que ce soit, choses absentes comprises. « Choses qui existent » : aucune chose qui existe n'a de dessein. La seconde est celle de la convention de M4, où « rien » et « un `x` » parcourent ce qui existe. J'en ai contrôlé deux formes, selon que l'on exige seulement l'existence de la chose produite, ou aussi celle de la chose qui vise ; les verdicts sont les mêmes.

| Énoncé de M4 | Toutes choses | Choses qui existent | Avec Lim_F1c partout |
|---|---|---|---|
| T54 (d) : `G` et Has donnent GI_F | VALIDE | INVALIDE | VALIDE |
| T55 (d) : H3_F et Has donnent `□¬G` | VALIDE | INVALIDE | VALIDE |
| Has est plus forte que Fdep | VALIDE | INVALIDE | VALIDE |
| M5, T66 (g) : H4_F et Has donnent `¬G` | VALIDE | INVALIDE | VALIDE |

**Un seul contre-modèle pour les trois de M4** : modèle 1, `Vise(a, u, a)`, `u` absent. `a` est nécessaire et vise : `G` et H3_F sont vraies, GI_F est fausse. `a` vise sans cause : Fdep est fausse. Aucune chose qui existe n'a de dessein. Lim_F1e y est vraie : elle ne répare rien. Le synthétiseur a donc raison sur le troisième point.

**Pourquoi Lim_F1c répare** : qui vise en produisant `y` en est la cause, donc `y` existe (FE). « La chose produite existe » suffit aussi. Il faut l'une ou l'autre *dans toute situation*. Fdep n'entraîne Has sous aucune lecture : `{g, c, d} / {g}`, `g → c → d`, `Vise(c, d, d)`. Has reste plus forte que Has_c sous les deux lectures.

**Le refus de Has est trop fort** : « une chose, quelque part, en vise une autre ». Nier Has admet aussi une chose qui se vise elle-même.

## 6. Corrections au mot près

### M5

1. **Débat, (ii), ligne Or_B ; Or_M**, colonne « Sous » : « L7 et Uniq ; de Or_B à sa conclusion, Exb de plus ; de Or_M, Exm ».
2. **T66 (l)** : remplacer « Uval, Bdep, Mdep partout » par « Uval, Bdep, Mdep dans `r` ». **T66 (n)** : « Lim_Tk dans `r` ».
3. **Hypothèses, l. 72, texte demandé** : remplacer « Chaque camp a des routes dont une prémisse est vraie si leur conclusion l'est : Dép, O_D, AG d'un côté, Dép_F, SG de l'autre » par « Chaque camp a des routes dont une prémisse est vraie si leur conclusion l'est : d'un côté Dép, O_D, Var_d, AG, et tout énoncé qui commence par « tout être nécessaire » ou « aucun être nécessaire », ou par « s'il existe un être nécessaire », comme H4_L, non-H4_L, Nht, non-H3_K, H2_s ; de l'autre Dép_F, SG ».
4. **Même texte**, après « `G` rend vraie Dép_F, non O_F » : ajouter « ; elle rend vraie O_F′, plus faible, qui suffit à la même route ».
5. **Sceptique O1, si le texte est repris** : remplacer « deux sœurs exactes » par « deux énoncés que `G` rend vrais, comme `¬G` rend vrais Dép et O_D ». Garder un seul nom pour Dép′ et Dép_F.
6. **Débat, (vi)** : remplacer « Et en (h), par ce critère, `Tient` travaille » par « En (h), par ce critère, la route tient si `Tient` est gardé, et tombe si on l'efface aussi : dire d'abord si `Tient` est un mot moral ». La mention « le mot moral ne sert ici qu'à passer à un énoncé sur la cause ou la visée » vaut de T65 (c) *pour `G`* : ajouter « ; pour GB_V, il travaille ».
7. **Sc-10** : « Sous O_N, Var_f équivaut à O_F, et Var_d à O_D, à portée égale : dans `r`, ou dans toute situation ».
8. **Mo-7** : remplacer « T55 contre H3_C vaut contre H4_C » par « T55 (b), (c), (f), (g) et (i), contre H3_C, valent contre H4_C ; non (h), qui demande un choix dans toute situation ». Remplacer « Bon_C entraîne Pers_C » par « Un être nécessaire Bon_C est Pers_C ».
9. **T66 (g)** : la correction n° 7 du premier tour est maintenue.

### M4, première voie : fixer la lecture

Deux phrases changent dans les [hypothèses](../../m4/hypotheses.md) ; T54, T55, le registre, le bilan et les tables de camps restent tels quels.

- L. 207, remplacer « Dans toute situation, rien n'a de dessein. **Si tu la nies**, une chose, quelque part, en vise une autre. » par « Dans aucune situation, `Vise` n'est vrai de quoi que ce soit, même en produisant une chose absente : rien n'a de dessein, et rien ne vise. **Si tu la nies**, une chose, quelque part, vise une fin, elle-même ou une autre (sous Lim_F1e, elle existe là où elle vise). »
- [Résultats](../../m4/resultats.md), T54, preuve de (d), remplacer « Qui vise en produisant `y` donne à `y` un dessein (D31) » par « Has dit que `Vise` n'est vrai de rien ».

### M4, seconde voie : garder le texte, ajouter Lim_F1c

- Résultats, T54 (d) : « `G`, Has et Lim_F1c, ces deux dernières dans toute situation, donnent GI_F ». Preuve : « Qui vise en produisant `y` est cause de `y` (Lim_F1c), donc `y` existe (FE) et a un dessein (D31) ». Table, ligne (d), ajouter : « Lim_F1c : modèle 1, `Vise(a, u, a)`, `u` absent ».
- T54, conséquence : « Sous Lim_F1c, Has est plus forte que Fdep ».
- T55 (d) : « H3_F, Has et Lim_F1c donnent `□¬G` ». Table, ligne (d) : le même témoin.
- Hypothèses, l. 71 et l. 94 : « Has et H3_F, sous Lim_F1c ». L. 209 : « Sous Lim_F1c, Has l'entraîne ».
- Hypothèses, l. 207 : le refus devient « une chose, quelque part, vise une fin, elle-même ou une autre ».
- Registre, l. 123 : « sert ¬G avec H3_F et Lim_F1c » et « avec G et Lim_F1c » ; l. 294 et l. 295, Lim_F1c à côté de Has. Bilan, l. 41 : « Has avec Lim_F1c ». M5, hypothèses, l. 35 et l. 68, et résultats, T66 (g) : de même.

Les statuts « DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme » ne changent pas de mot ; dans la seconde voie, la ligne en nomme une de plus. Sur la validité, les deux voies se valent. La première touche moins de textes ; la seconde dit la prémisse à voix haute.

## 7. Ce qui n'est pas contrôlé

- **Choix successifs** : dans T65 (e) et dans les équivalences d'Or_B et Or_M, le script lit (b) comme « aucun cycle » et n'a que des modèles finis. Le passage aux suites infinies est à la main, comme en L7.
- **Chaînes infinies** : le témoin de (b) en T65 (e), et le modèle de T66 (l) sous Pc et E1. À la main.
- **« Aucun contre-modèle »** veut dire : aucun dans les quatre classes. Les dérivations du débat et des membres, refaites à la main, portent le cas général.
- **« Superflue »** : jugée route par route ; je n'ai pas cherché toutes les listes minimales des routes ajoutées.
- **Le terme** (`Vient`, `TientN` ou `Mes`) : le script montre que les routes passent avec un prédicat neuf. Il ne dit rien du sens du mot, ni de ce qui le distingue de `Tient`.
- **`Tient` est-il un mot moral ?** Question de définition, à trancher avant de remplir la colonne « le mot moral travaille ».
- **L'appui des prémisses** : aucun nombre de ce fichier n'en donne.
