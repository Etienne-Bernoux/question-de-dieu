---
title: "Question de Dieu : M4, second tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, verification]
status: draft
updated: 2026-12-23
---

# M4, second tour : contrôle de ce que le synthétiseur a retenu

Objet : les seize points de la section 7 du [débat](../debat.md) (commit c564915), les routes, contre-modèles et témoins du premier tour, les corrections P-1 à P-28. Lus sans les répliques du second tour. Trois verdicts : VALIDE ; INVALIDE, avec un contre-modèle ; SOUS RÉSERVE, avec ce qui manque. Une route VALIDE est une dérivation correcte : cela n'accrédite aucune de ses prémisses.

« Méc. » renvoie aux scripts des [annexes](../../../annexes/verifications.md), section « M4, second tour (2026-12-23) ». Ils parcourent des classes finies et petites : l'absence de contre-modèle n'y prouve rien au-delà. Un contre-modèle, lui, suffit. Chaque route dite VALIDE a donc aussi une preuve, ici ou au fichier cité.

Notation du brouillon : `{A} / {B}`, domaines de `r` et de `s2` ; `x → y`, `x` est cause de `y`, dans `r` sauf mention ; 𝔑, `{g, c} / {g}`, `g → c`.

## Synthèse

- **Seize points** : dix VALIDES (1, 2, 3, 7 à 12, 16), cinq SOUS RÉSERVE (4, 5, 13, 14, 15), un partagé (6 : routes VALIDES, coût de ChT INVALIDE).
- **Aucune route de la table H n'est réfutée.** Aucun contre-modèle ni témoin d'un membre n'est faux, parmi ceux que nomme la partie 2.
- **Un coût est mal décrit** : celui de ChT (table H, « inévitables compris »). Sous Pn_i, un être nécessaire ne peut choisir aucun inévitable ; le coût réel est qu'il n'en cause aucun.
- **Les contre-modèles du synthétiseur sous (b_fin) tiennent**, pour Or_K et pour Or_KC.
- **Une prémisse est à écrire partout où elle manque** : dans les équivalences de Kdep, Cdep, Fdep et dans la route de `¬`Kdep, Pr_c doit valoir dans toute situation, non dans `r` seul.
- **Corrections** : trois disent une chose fausse (P-1, P-18, P-28), huit sont à préciser (P-3, P-8, P-11, P-13, P-15, P-19, P-21, P-26). Textes en partie 3.

## 1. Les seize points

### 1. `G`, Nht, Préc_f vers GI_C, GI_F, GI_KV

**VALIDE**, Nht et Préc_f valant dans toute situation. Un être nécessaire est hors du temps ; toute cause est dans le temps ; il n'est donc cause de rien, et choisir ou viser exigent de l'être. Méc. : 735 modèles pour chaque lecture (5 880 pour KV), témoins de Sc-1 compris.

- Préc_f dans `r` seul ne suffit pas : `{g} / {g, c}`, `g` hors du temps, et dans `s2` `g → c`, `c` présent à l'instant 1, `Choisit(g, c)`, `Vise(g, c, c)`.
- La route ne donne pas GI_K : modèle 1, `a` hors du temps, `Connaît(a, a)`.
- « Aucune des deux routes n'atteint un fondement » : VALIDE. Nec exclut tout contingent (aucun modèle de Nec avec un contingent, sur 16 354) ; la seconde retire tout effet à l'être nécessaire.
- « L'écart vient des limites de D29 et D31 » est un argument, juste au sens où chaque preuve cite la limite. Ce n'est pas un énoncé contrôlable.

### 2. Les contre-modèles sous (b_fin)

**VALIDE**, pour les deux formes.

- Or_K : `{p, q0, q1, …} / {p}`, `p → qn`, `q(n+1) → qn`, chaque `qn` se connaissant. Pour tout `n`, `qn` a pour cause `q(n+1)`, qui connaît (Tr∃_K, donc Or_K), et `p`, qui n'a pas de cause ((b_fin)). Kdep, Pr_c, Pc, Pn_i, Acyc vraies ; (b), Tr_K et GP_K fausses.
- Or_KC : ajouter la situation `{p, q0, q1, …}` où seule `p` est cause des `qn` ; dans `r`, `q(n+1)` choisit et connaît `qn`. La limite 2 de D29 est respectée grâce à elle. Ag, Or_KC et sa forme Tr∃ vraies, GP_KC fausse.
- Au fini, un cycle `q1 ↔ q2` sous `p` fait de même, sans Acyc. Sous Acyc, seul un modèle infini sépare.
- Tr_K suffit avec (b_fin) (méc., 2 606 modèles) : la suite finie donnée d'avance porte `Q` jusqu'à son terme.

Méc. au fini ; pour l'infini, règles lues sur 6, 9 et 12 termes, le passage à tout `n` se voyant sur la règle.

### 3. L16 (a) avec Or_Q, strictitude, formes « dans `r` »

**VALIDE.** Montée avec Or_Q pour K, C, F et KC, tout étant lu dans `r` sauf Pc et Pn_i.

- Pas à écrire dans la preuve, au-delà de l'ancienne : Or_Q donne une suite d'un pas au moins vers une chose qui a `Q`. Mettre ces suites bout à bout, par les choix successifs, donne une suite infinie de causes si l'on n'atteint jamais une chose sans cause ; (b) l'exclut.
- Tr entraîne Tr∃, qui entraîne Or, sans réciproque. Tr∃ sans Tr : `{g, p, c} / {g}`, `g → p`, `g → c`, `p → c`, `g` et `c` se connaissant. Or sans Tr∃ : le même sans `g → c`.
- Formes dans `r` suffisantes : Conn, Uc (avec H2_u), PdT (T49 (d), T57 (e)), Ptc (T57 (d)), ChV et H2_d (T53 (a)), Tr, Or, Prov (T53 (c)).
- Kdep, Cdep et Fdep dans `r` ne suffisent pas pour GI : `{g} / {g, c}`, `g → c` dans `s2`, où `g` se connaît, choisit et vise `c`.

### 4. L16 (c) et les équivalences

**SOUS RÉSERVE** pour Kdep, Cdep, Fdep : la réciproque demande **Pr_c dans toute situation**. « Pr_c, Pc partout » se lit, ailleurs dans le brouillon, « Pr_c dans `r`, Pc partout ». Contre-modèle à cette lecture : `{g} / {g, c}`, aucune cause, `Connaît(c, c)` dans `s2`. Pr_c dans `r`, Pc partout, Pn_i vraies ; aucun être nécessaire ne connaît ; Kdep fausse.

Avec Pr_c partout : VALIDE, dans les deux sens. Le sens « Kdep donne non-H3_K » ne demande aucune prémisse.

**VALIDE** pour les autres, toutes dans `r` :

- Conn équivaut à Uniq sous les prémisses de L7. Conn donne Uniq seule.
- Or_K équivaut à « l'être nécessaire connaît une chose dans `r` » sous L7, Sav et Uniq. Sav ne sert qu'à l'aller, Uniq qu'au retour. Le retour emploie (b) : `{p, c0, c1, …} / {p}`, `c(n+1) → cn`, `p` isolé, `p` et `c0` se connaissant, n'a pas Or_K.
- Kdep dans `r` équivaut à « aucun être nécessaire ne connaît rien dans `r` », Pr_c dans `r` suffisant alors (Th-11 (b)).

### 5. `¬`Kdep, `¬`Cnst_i

- `¬`Kdep, Pr_c, Pc, Pn_i vers GP_K : **SOUS RÉSERVE**, même clause, Pr_c partout. Avec Pr_c dans `r` seul, le modèle du point 4 réfute GP_K. `G` elle-même peut y être fausse : `{a, b} / {d}`, `a ↔ b`, `Connaît(d, d)` dans `s2`, `d` sans cause. Avec Pr_c partout, VALIDE ; la chaîne où rien ne connaît est bien un témoin sans `¬`Kdep. Les mêmes routes valent pour `¬`Cdep et `¬`Fdep.
- `¬`Cnst_i, Pn_i, Pc partout, (b_L4) vers `G` : **VALIDE**. Modèle commun 𝔑. Témoins : sans `¬`Cnst_i, modèle 2 ; sans Pc, `{z, c} / {z}`, `z → c`, `y → z` dans `s2`, `y` hors de tout domaine ; sans Pn_i, `{z, u}` partout, `z → u` puis `u → z` ; sans (b_L4), `{z, y, c} / {z, y}`, `z ↔ y` partout, `z → c`.

### 6. Montées et arrêts pour C et F, ChT

- Chx, Or_C, L7 vers GP_C ; « une chose vise », Or_F, L7 vers GP_F ; Ag, Or_KC, L7 vers GP_KC : **VALIDE**, un témoin par prémisse.
- `G`, Cdep vers GI_C ; `G`, Fdep vers GI_F ; Has entraîne Fdep, sans réciproque : **VALIDE**.
- `G`, H2_s, un contingent, ChT vers GP_C : **VALIDE**, un témoin par prémisse. ChV à la place de ChT ne suffit pas (`{g, w, c} / {g, w}`, `g → w` partout, `w → c`).
- « Sous L7, un être nécessaire choisit alors tout ce dont il est cause, inévitables compris ». Deux lectures.
  - Comme un simple universel, c'est ChT elle-même : vrai, et vrai à vide pour les inévitables.
  - Comme un coût, « il choisit aussi des inévitables » : **INVALIDE**. Contre-modèle : 𝔑, `Choisit(g, c)`, où les prémisses de L7 et ChT sont vraies et où `g` ne choisit aucun inévitable. Il n'y a même aucun modèle où il en choisisse un : si `g` nécessaire est cause d'un inévitable `w`, il l'est dans toute situation (Pn_i), et la limite 2 de D29 exclut `Choisit(g, w)` ; sous ChT, il n'en est donc pas cause. Texte exact en P-13.

### 7. Plur, GP_K, GP_F par H2_s

**VALIDE.** Tous les modèles communs et témoins de Sc-3 sont exacts.

- Plur : `G`, H2_s, Sép, dans la classe à quatre objets (douze modèles seulement ont les trois prémisses ; la preuve, elle, est générale : si `g` était le seul être nécessaire, il terminerait les deux suites).
- `G`, Conn, Sav, Tr_K vers GP_K : VALIDE, les quatre dans `r`. Par Conn, toute chose autre que `g` est au bout d'une suite partie de `g`.
- Sous H2_s, Or ne remplace pas Tr : `{g, p, c} / {g}`, `g → p`, `g → c`, `p ↔ c`, `p` et `c` se connaissant. Ce modèle a un cycle ; sans cycle, le modèle infini du point 2 fait de même. Avec (b), Or suffit, mais ce sont alors les prémisses de la montée.

### 8. H3_C par H2_u directe ; T51 (e)

**VALIDE** toutes deux, un témoin par prémisse. Pour H3_C, le modèle `{g, h, c} / {g, h}`, `g` et `h` choisissant tous deux `c`, montre qu'Uniq n'y sert pas. Pour T51 (e), aucun modèle des cinq prémisses finies sur 16 354 ; à la main, la preuve demande les choix successifs.

### 9. Na-5, Na-6, T57 à parties

**VALIDE.** Modèles communs et témoins exacts, y compris la chaîne et son tout, infinie, pour PdT.

- PdT et Acyc entraînent Ptc. La route de Na-5 est donc un cas de T57 (d), aux prémisses plus fortes : à inscrire avec cette mention, non comme une route indépendante.
- Na-6 : Mo, PdT, TP et deux choses donnent `¬G` ; avec Acyc, aucun modèle.
- T57 (d) à parties : `{m, a} / {m}`, `a` partie de `m`, **`m → a`**, ou `{m, a} / {m, a}` sans cause. T57 (e) : `{m, a} / {m}`, `m → a`, est le témoin sans Mct.

### 10. H3_C exercée partout, Pn_i, (c′_tot)

**VALIDE.** Dans la situation sans contingent, l'être nécessaire choisit un inévitable, contre Pn_i et la limite 2 (preuve du point 6). Témoins : sans H3_C exercée partout, 𝔑 ; sans Pn_i, `{g, w, u}` partout, `g → w` dans `r`, `g → u` dans `s2`, chacun choisi ; sans (c′_tot), `{g, c} / {g, d}`, chacun choisi ; modèle commun, modèle 2.

### 11. Regroupement

**VALIDE.** Reg et TP, Reg et PdT donnent Uniq, TP et PdT lues dans `r`. Sous TP, Uniq équivaut à Reg.

- Reg_i et TP avec deux êtres nécessaires : le modèle `{g, h, t}` partout, `g` et `h` parties et causes de `t`, est exact. Pn_i, Pc et (b) y sont vraies ; Reg y est fausse.
- **Route non inscrite** : Reg_i et PdT donnent aussi Uniq. Le tout `t` est cause de tout autre inévitable ; aucun autre n'est donc nécessaire.
- Reg(`s`) donne Uniq_max(`s`), la même `s`. L'indice est nécessaire : `{g, h}` partout, `g` partie de `h` dans `r`, l'inverse dans `s2`. Reg et Uniq_max sont vraies dans chaque situation, et aucun des deux n'est le tout dans les deux.

### 12. L'existence de `k` (D36, ancien sens)

**VALIDE.** Avec les parties prises parmi *tous* les contingents, `k` est inévitable ; avec Pn_i, Pc partout et (b_L4), `G`. Modèle commun : `{k, c} / {k}`, `c` partie de `k`, `k → c` ou sans cause.

| Prémisse retirée | Témoin, `G` fausse |
|---|---|
| `k` existe | modèle 2 |
| Pn_i | `{z, u, c} / {z, u}`, `c` partie de `z`, `z → u` ; `u → z` dans `s2` |
| Pc | `{k, c} / {k}`, `c` partie de `k`, `y → k` dans `s2`, `y` hors de tout domaine |
| (b_L4) | `{z, y, c} / {z, y}`, `c` partie de `z`, `z ↔ y` partout |

Au nouveau sens (P-6), `k` peut être contingent (`{k, c} / ∅`) ou inévitable (`{k, c} / {k}`).

### 13. Pers_KC et KV dans une même situation

Implications et séparations : **VALIDE**. KC entraîne KV dans une même situation, qui entraîne KV éclatée. Sans retour : 𝔑, `Choisit(g, c)`, avec `Connaît(g, g)` dans `r` (KV, non KC), ou dans `s2` seul (KV éclatée seulement).

Modèles de T52 : **SOUS RÉSERVE**. 𝔑⁺, tel qu'il est écrit (`Connaît(g, g)`), rend vraie KV dans une même situation, et **fausse GP_KC**. Il y faut `Connaît(g, c)`. Ce qui manque : l'ajouter à 𝔑⁺, et à 𝔑⁺ daté, si KC entre dans D32.

### 14. La clause de D18

Avec la clause, T12 (d), (e) et L15 (a) : **VALIDE**. Sur trois noms et au plus trois énoncés positifs, les bases minimales pour `E(x)` sont exactement celles de T12.

Sans elle, `{Connaît(g, c)}` est une base minimale de `E(c)` par la limite de D30, et T12 tombe, (d) et (e) avec lui : dans `{g, c} / {g}` sans cause, `c` a une raison en `g`, qui n'en est pas cause. L15 (a) tombe : `{a, b}` partout, sans cause, `Connaît(a, b)` et `Connaît(b, a)` dans `r` ; `G`, vraie avant l'extension, devient fausse.

Pour L7, « tomberait » est **SOUS RÉSERVE** de la lecture. Si ses prémisses parlent de la cause seule, le modèle `{a, b}` ci-dessus la réfute (Pr_c, Pc, (b), Pn_i vraies, `G` fausse). Si elles parlent de dépendance (D19), sa preuve passe sans la clause. Ce qui manque : dire laquelle, ou poser la clause. Le même défaut vient de `Partie` si D35 exige que les deux existent. La clause suffit pour les quatre mots.

### 15. Le tableau d'épreuve de Na-3

**Sous M4-2 (a) : VALIDE**, les cinq lignes et la remarque 1. Les constructions de T22 et T23 gardent les observations, et laissent H3_L et non-H3_L sans épreuve pour K, F et C, charge égale.

**Sous (c)** (`Connaît`, `Vise`, `Partie` observables, `Choisit` non) : VALIDE aussi. Un seul `Connaît(a, b)` observé établit « `a` est Pers_K » ; rien ne le réfute. ρ, α, β, γ, δ et η respectent les limites de `Connaît` et de `Vise`.

**SOUS RÉSERVE** pour deux phrases :

- Ligne C, « non, même si l'on observait `Choisit(a, b)` » : si cet énoncé était une observation, il établirait Pers_C pour `a`. La raison donnée (la limite 2 parle d'une autre situation) est un argument pour ne pas en faire une observation, non une dérivation. Il manque : « argument ».
- Si `Choisit` était observable (option (b)), la construction ρ de T23 violerait la limite 2 : une seule situation ne permet aucun choix. T23 garde ses verdicts avec deux constructions de remplacement (méc., 2 200 modèles). Pour Nec : ajouter une situation de même domaine que `s`, sans cause. Pour Pn et Pn_i : garder `s` et, pour chaque chose choisie `b`, ajouter `s` privée de `b`, les autres causes inchangées. Une même construction ne peut servir aux deux : Nec, Pn_i et un seul choix sont incompatibles. Sous (b), un choix observé réfuterait donc « Nec et Pn_i ».

### 16. M3 : MC_v, trois candidats, T19 (a)

**VALIDE**, avec une omission.

- MC_v à la place de MC_c2, au sens (2) : g4, n3 et n6, avec témoins. **Elle vaut aussi en n8**, que P-28 omet : Iso, Préc_f, MC_v, Com_2 donnent `¬G`. Témoins : sans Iso, `g` nécessaire hors du temps, sans lien, un instant ; sans Préc_f, 𝔑 daté ; sans MC_v, 𝔑, `g` à 0, `c` à 1 ; sans Com_2, 𝔑, instants 0, 1, 2, `g` à 1, `c` à 2. Modèle commun : un instant, `r` vide.
- Trois candidats de M3 (`HT0`, Nht vers `¬G` ; HT0, Cnt_1 et bon ordre vers `¬G` ; HT0, Préc, MC_p, Cnt_1, Pr_c, Pc incompatibles) : relancés, routes et témoins exacts.
- Extension de T19 (a) aux choix successifs : VALIDE. Soit `R` une relation où tout élément de `A`, non vide, a un successeur. Prendre pour domaine `A × ℕ`, `(y, n+1) → (x, n)` si `R(x, y)`. Toute chose a une cause qui existe, sans cycle. T19 (a), sans le principe, y nie (b) : une suite infinie de causes existe, et sa première coordonnée est la suite cherchée. Méc. pour les 353 relations sur une à trois choses, quatre pas.

## 2. Routes, contre-modèles et témoins des membres

| Objet | Source | Verdict |
|---|---|---|
| Reg, TP ; Reg, PdT vers Uniq | Th-1 | VALIDE |
| Routes GP_C, GP_F, GP_K, GP_KC de la table H | Th-4, Th-6, Né-5, Sc-3 | VALIDE |
| Or_K à la place de Tr_K sous (b) et les choix ; insuffisant sous (b_fin) | Th-2, synthétiseur | VALIDE |
| Lecture large de D28 : sous H2_s, tout être nécessaire suivi d'un contingent varierait par une suite | Th-5 | VALIDE ; « cause directe » (P-7) est donc nécessaire |
| Uniq_f sans Uniq ; elle dépend de `s` | Sc-7 | VALIDE. Exemple : `{g, h, c, d} / {g, h, c} / {g, h}`, `g → c` dans les deux premières, `h → d` : vraie dans `s2`, fausse dans `r` |
| Has_c sans GI_F | Na-8, Sc-3 | VALIDE |
| Fdep sans Has, `¬G` sans Fdep | Na-8, Né-5 | VALIDE |
| Cdep sans Cnst ; Cnst entraîne ChV ; équivalentes sous GI_C | Né-7 | VALIDE |
| GP_K sans Tr_K ; GP_K sans Sav | Né-3, Né-9 | VALIDE |
| `G`, Nec, Pn_i vers GI_C | Né-12 | VALIDE ; ne donne pas GI_F |
| H3_C et Cdep ; H3_F et Fdep vers `¬G` | Th-4, Né-5 | VALIDE |
| Prov, E1, Pc partout, (b), choix, Pn_i vers `G` | Th-12 | VALIDE ; sans E1, domaines vides. Prov dans `r` suffit |
| `k` et `G` | Na-1 | VALIDE |
| Position du nécessitariste : ses prémisses ont un modèle commun | Né | VALIDE : `{g, c, d} / {g, c} / {g}` |
| « Par hasard » couvre tout être nécessaire | Né-8, Sc-4, Na-11 | VALIDE : par la limite 1, ce qui a un dessein a une cause |

## 3. Corrections P-1 à P-28

« Conforme » : ce que la correction dit de formel est exact. Je ne juge ni la fidélité, ni l'opportunité.

| | Verdict |
|---|---|
| P-1 | **À corriger** : « deux conjonctions » est faux (`G` et Cnst donnent aussi GI_C, sans mot nouveau) ; T54 (h) doit dire « dans toute situation » |
| P-2 | Conforme : non-H3_V et Cnst s'équivalent |
| P-3 | À préciser : le compte et « `G` comprise » |
| P-4, P-5, P-6, P-7 | Conformes |
| P-8 | À préciser : le cas de l'inévitable dépendant |
| P-9, P-10 | Conformes ; pour P-9, voir 𝔑⁺ au point 13 |
| P-11 | (a) conforme ; (c) à préciser : Pr_c partout |
| P-12 | Conforme |
| P-13 | À préciser : conforme, hors le coût de ChT qu'elle reprend de la table H (point 6) |
| P-14 | Conforme, « Pr_c, Pc partout » étant écrit comme en P-11 |
| P-15 | À préciser : Pr_c partout |
| P-16, P-17 | Conformes |
| P-18 | **À corriger** : `{m, a} / {m}` sans `m → a` n'est pas un modèle de Pr_c, ni de PdT |
| P-19 | À préciser : liste « entraînée par `¬G` » incomplète |
| P-20 | Conforme. H3_KC, Uniq, H2_s suivent des prémisses dites ; (b) y est nécessaire (point 2) |
| P-21 | À préciser pour Prov ; Uc et le refus de Reg conformes ; pour Idn et Mn, à la main |
| P-22, P-24 | Conformes |
| P-23 | Conforme : troisième témoin de T48 contrôlé ; T49 (c) à la main |
| P-25 | Rien de formel à contrôler, hors « `X` vraie si `¬G` » : exact |
| P-26 | À préciser : point 15 |
| P-27 | Conforme |
| P-28 | **À corriger** : n8 est omise ; « vraie à vide si rien n'est dans le temps » demande qu'un temps existe (`{a}` sans temps : MC_v fausse). « (b) » devient « (d) » en T45 : exact. « HT0, Préc et Pc donnent Préc_f ; sous Pc, n12 est un cas de n5 » : exact, Pc y étant nécessaire (`{x} / ∅`, `x` à 0, `o → x`, `o` hors de tout domaine) |

Textes de remplacement :

- **P-1**, index : « Aucun énoncé sans mot nouveau, pris dans un ensemble de prémisses qui a un modèle où `G` est vrai, ne mène à « personnel ». Parmi les énoncés de M0 à M3, deux conjonctions au moins mènent à « non personnel » au sens du choix, l'une aussi au sens de la fin, parce que choisir et viser demandent, par définition, d'être cause (T54 (g), (h)). »
- **P-1**, T54 (h) : « `G`, Nht et Préc_f, ces deux dernières dans toute situation, donnent GI_C, GI_F et GI_KV, non GI_K ».
- **P-3**, index : « six routes mènent à au plus un être nécessaire (T49 (a) à (d), et (f), qui en compte deux), donc à un seul si `G` ; deux à plusieurs (T50), dont `G` est une prémisse ou une conséquence ». Avec Reg_i et PdT, sept.
- **P-8**, à ajouter : « Un inévitable qui dépend d'une autre chose n'est ni par providence ni par hasard : les deux mots ne parlent que des contingents. »
- **P-11** (c) : « Sous Pn_i, et sous Pr_c et Pc valant toutes deux dans toute situation, « dans toute situation, ce qui a `Q` a une cause » équivaut à « aucun être nécessaire n'a `Q` dans aucune situation ». Le premier entraîne le second sans prémisse. » Même clause en P-14 et P-15, et pour `¬`Kdep en P-19.
- **P-13**, coût de ChT : « avec Pn_i, ChT exclut qu'un être nécessaire soit cause d'un inévitable ; avec Pc partout et (b_L4) de plus, tout inévitable est nécessaire ».
- **P-18** : « `{m, a} / {m}`, `a` partie de `m`, `m → a`, pour (d) et pour le témoin de (e) sans Mct ; ou, pour (d) seule, `{m, a} / {m, a}`, `a` partie de `m`, sans cause ». La route de Na-5 : « cas de (d) : PdT et Acyc entraînent Ptc ».
- **P-19** : « Uniq, H2_d, H2_s, H2_u, Nht, Idn, Mn, Reg, Has_c, Cnst, ChV, ChT, Uniq_max, Uniq_f(`s`), et H3_L comme non-H3_L ».
- **P-21**, Prov : « ajoute une visée à une cause au moins, directe ou par intermédiaires, de chaque contingent ».
- **P-26** : motif de C, « argument : la limite 2 parle d'une autre situation, ce qu'aucun enregistrement de `r` ne contient ; `Choisit` n'est donc pas pris pour un prédicat d'observation. S'il l'était, un cas observé établirait Pers_C, et ρ (T23) serait à remplacer. »
- **P-28**, MC_v : « … et, à la place de MC_c2, avec les prémisses de g4 ; **et `¬G`**, de même, avec celles de n3, n6 ou n8, au sens (2). Vraie à vide si un temps existe et que rien n'y est présent. »

## 4. Contrôles mécaniques

| Script | Contrôles | Code | Mutants, tous en 1 | Code de la série |
|---|---|---|---|---|
| `check_m4_r2.py` | 133 | 0 | 400 | 0 |
| `check_m4_r2_dated.py` | 26 | 0 | 95 | 0 |
| `check_m4_r2_bases.py` | 44 | 0 | 50 | 0 |

Aucun effectif nul. Effectifs les plus bas parmi les énumérations : 5 (Na-6), 12 (Plur), 79 (H3_KC), 94 (montée pour C et pour KC). Les scripts du premier tour, relancés, passent (80 et 32 contrôles).

Aucun énoncé d'un membre n'a échoué par surprise au premier lancement. Les échecs venaient de mes scripts : deux modèles faux de ma main, une classe trop lente, une conclusion trop faible, des mutants survivants. Le détail et ce que j'ai changé sont en [annexe](../../../annexes/verifications.md).

## 5. Ce qui n'est contrôlé qu'à la main, ou pas du tout

- **Classes** : trois objets et deux situations, deux objets et trois situations, quatre objets et deux situations pour Plur seulement ; volet daté, deux choses, deux situations, trois blocs d'instants au plus. Rien au-delà n'est énuméré.
- **À la main** : le passage de chaque route à un nombre quelconque de choses ; les choix successifs, partout ; le passage des modèles infinis de leurs premiers termes à tout `n` ; φ′ (T23) ; T49 (c), Idn et Mn ; la preuve abstraite de L7 sans la clause de D18 ; les bases qui contiennent une négation, un universel ou un énoncé modal.
- **Réduction** : `Vise(x, y, z)` est contrôlé comme une paire ; `z` ne sert à aucune route.
- **Hors de mon contrôle** : le sens des mots (M4-1, M4-10 à M4-12), les refus et leurs coûts, sauf là où ils énoncent une conséquence, les comptes par camp au sens (r), les citations.
