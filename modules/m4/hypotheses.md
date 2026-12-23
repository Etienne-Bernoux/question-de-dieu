---
title: "Question de Dieu : M4, hypothèses examinées"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, hypotheses]
status: draft
updated: 2026-12-23
---

# Hypothèses examinées en M4

Aucune n'est admise ni proposée comme axiome (M4-9, option (a), provisoire). Provenance commune, sauf mention : formalisateur, M4. Résultats cités : [résultats](resultats.md). Définitions : [définitions](definitions.md). Décisions : [décisions provisoires](../../methode/decisions-provisoires.md). `L` désigne une lecture de « personnel » parmi C, K, F, KV, KC (D32).

Une hypothèse énoncée « dans toute situation » est inscrite aussi dans sa forme « **dans `r`** », plus faible ; son refus vaut pour elle. Les routes de T49, T53 et T57 emploient la forme « dans `r` » de Conn, Uc, H2_d, ChV, Prov, Ptc, PdT, Tr et Or ; T48 emploie Conn partout. Vers GI_L, la prémisse doit au contraire valoir dans toute situation.

## « Sert » et « route démontrée vers »

« `P` **sert** `X` avec `Γ` », `X` étant `G` ou `¬G`, garde le sens (r) ([m3-hypotheses](../m3/hypotheses.md)) : prémisses inscrites avec leur refus, route démontrée, modèle commun, aucune prémisse superflue. Réserve de M3, qui vaut ici : pour les choix successifs, aucun modèle n'est écrit qui les montre indispensables ; la clause n'est établie qu'avec (b_fin) ou (b_ens) à la place de (b) et des choix.

Pour les autres cibles, on écrit « **route démontrée vers** `X` », `X` parmi Uniq, Uniq_max, Plur, GP_L, GI_L, sans prémisse superflue (M4-7, option (c), provisoire). Quatre mentions sont obligatoires :

- « **entraînée par `X`** », si la conclusion donne la prémisse ;
- « **équivaut à `X` sous `Γ`** » : si `Γ` et `P` donnent `X` et si `X` entraîne `P`, alors `P` équivaut à `X` sous `Γ` ;
- « **`X` vraie si `¬G`** » ;
- « **conclusion récrite** ».

La mention ne réfute rien ; elle dit que `P` demande un appui propre.

« Fin L7 » : Pn_i et Pc partout ; « fin L4 » : les mêmes et (b_L4). « Aucune route trouvée » ne dit pas qu'il n'y en a pas.

## Table des camps

La liste `L` de (r) se lit au commit a737f43 pour M4-1 à M4-9, l'énoncé propre de chaque option comptant comme inscrit, et au commit 693514f pour les décisions ouvertes au débat, M4-10 à M4-13. Chaque tableau dit sa date. Table refaite aux verdicts définitifs ([débat](debat.md), partie 3) ; une ligne y est corrigée ici, celle de Cnst_i vers `G`. « MÉC » : contrôlé par script sur des modèles finis ; « à la main » : non éprouvé par script. Le rôle de chaque limite est contrôlé, par retrait ([recontrôle](tour2/verificateur-recontrole.md), partie 4).

### A. Au commit a737f43 : ce que servirait l'admission d'un énoncé de M4

| Énoncé admis | Sert | Avec | Contrôle |
|---|---|---|---|
| Cnst | `¬G` | H2_d, un contingent | T51 (c), MÉC |
| Cnst_i | `¬G` | H2_s, un contingent | T51 (d), MÉC |
| Cnst_i | `G` | E1, Pc, **Pr_c et (b), toutes trois dans toute situation**, choix successifs | T51 (f), MÉC ; choix, à la main |
| Prov | `G` | E1, Pc partout, (b), choix successifs, Pn_i, **et Lim_F1** | T53 (e), MÉC ; choix, à la main |
| Sép | `¬G` | H2_u | T49 (h), MÉC |
| Perm | `¬G` | PI_d, Us, HT0 | M3, n9 ; T58 (d) |
| H3_C, H3_F, H3_KV, H3_KC | `¬G` | Nht, Préc_f, partout, et Lim_C1 (C, KC), Lim_F1 (F), les deux (KV) | T55 (f), MÉC |
| H3_C, H3_KC | `¬G` | Nec, Pn_i, Lim_C1, Lim_C2 | T55 (g), MÉC |
| H3_C exercée partout | `¬G` | Pn_i, (c′_tot), Lim_C1, Lim_C2 | T55 (h), MÉC |
| `¬`Kdep, `¬`Cdep, `¬`Fdep | `G` | Pr_c et Pc partout, Pn_i, et Lim_K1, Lim_C1, Lim_F1 dans l'ordre | T53 (f), MÉC avec les limites |
| `¬`Cnst_i | `G` | Pn_i, Pc partout, (b_L4) | T51 (g), MÉC |
| `¬`Perm | `G` | Pn_i, Pc partout, (b_L4) | T58 (c), MÉC |
| `¬`Uniq, `¬`Uniq_max, `¬`Idn, `¬`Mn, `¬`Reg, `¬`Cnst, `¬`ChV, `¬`ChT, `¬`H3_L, `¬`non-H3_L | `G` | rien : chacune affirme un être nécessaire | MÉC |
| « Le contingent, tout de *tous* les contingents, existe » | `G` | Pn_i, Pc partout, (b_L4), Lim_P2 | T57 (f), MÉC |
| « `k`, tout de tous les *autres* contingents, existe dans `r` » | aucun à cette date | sa route demande Ptc, non inscrite | T57 (g), MÉC |
| H3_K ; non-H3_L ; Uniq, Uniq_max ; Kdep, Cdep, Fdep ; Has, Has_c ; Pt ; Mo, Ptc, PdT, TP, Mct ; Conn, Uc, Reg, Reg_i, Idn, Mn ; Tr, Tr∃, Or ; Sav, Chx, Ag, ChV, ChT ; Pht_i | aucun trouvé | leurs routes demandent une hypothèse non inscrite à cette date | lecture |

**Date des limites.** Sous M4-10 (b), les limites sont des hypothèses, et aucune n'était inscrite au commit a737f43. Les six lignes qui en nomment une (Prov ; H3_C, H3_F, H3_KV, H3_KC ; H3_C, H3_KC ; H3_C exercée partout ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; le tout de *tous* les contingents) ne remplissent la clause 1 de (r) que si ces limites appartiennent au sens des mots (M4-10 (a)). Sous (b), leur route est démontrée et leur camp se dit « à part ».

**Si les limites sont admises, H3_L n'est donc pas neutre, sauf K.** Ces routes disent qu'on ne tient pas `G` avec H3_C et ces prémisses ; elles ne disent pas que l'être nécessaire est impersonnel. Nht et H3_L sont entraînées par `¬G`.

### B. Au commit 693514f : ce qui s'ajoute

| Énoncé | Sert | Avec | Contrôle |
|---|---|---|---|
| Conn | `¬G` | Cnst_i, un contingent | T49 (h), MÉC |
| Mo | `G` | Ptc dans `r`, Pr_c, Pc partout, Pn_i ; ou PdT dans `r` et Acyc à la place de Ptc | T57 (d), MÉC |
| Mo | `¬G` | H2_s, Ptc, Mct ; Cnst, TP, Mct ; Cnst, PdT, un contingent ; PdT, Mct ; PdT, TP, deux choses | T57 (e), MÉC |
| Ptc, PdT | les deux | lignes de Mo | MÉC |
| TP, Mct | `¬G` | lignes de Mo | MÉC |
| Kdep et H3_K ; Has et H3_F ; Pt, H3_L et Nht | `¬G` | l'une avec l'autre | T55, MÉC ou à la main |
| Cdep et H3_C ; Fdep et H3_F | `¬G` | l'une avec l'autre | T55 (b), MÉC |
| Cnst et H3_C (ou H3_KC) | `¬G` | l'une avec l'autre, Lim_C1, Lim_C2 | T55 (i), MÉC |
| Cnst_i, Sép, Prov, Perm, H3_L | comme en A | | |
| Lim_F1 | `G` | Prov, E1, Pc partout, (b), choix successifs, Pn_i | MÉC |
| Lim_F1 | `¬G` | H3_F, Nht, Préc_f partout | MÉC |
| Lim_C1 | `¬G` | H3_C, Nht, Préc_f partout | MÉC |
| Lim_C1, Lim_C2 | `¬G` | H3_C, Nec, Pn_i ; ou H3_C, Cnst ; ou H3_C exercée partout, Pn_i, (c′_tot) | MÉC |
| Lim_K1, Lim_C1, Lim_F1 | `G` | dans l'ordre `¬`Kdep, `¬`Cdep, `¬`Fdep, avec Pr_c et Pc partout, Pn_i | ajout du formalisateur, MÉC |
| Lim_P2 | `G` | « le contingent, tout de *tous* les contingents, existe », Pn_i, Pc partout, (b_L4) | ajout du formalisateur, MÉC |
| Lim_P1, Lim_P3 | aucune route trouvée | | |

**Non inscrits avec leur refus au commit 693514f** : Cdep, Fdep et leurs négations ; H3_KC ; H3_C exercée partout ; « deux choses dans `r` » ; l'existence du tout de *tous* les contingents. Les routes qui les emploient sont démontrées ; à cette date, leur camp se dit « à part ».

### C. Mentions, des deux côtés

- **« Entraînée par `¬G` »** : Uniq, Uniq_max, Uniq_f(`s`), H2_d, H2_s, H2_u, Nht, Idn, Mn, Reg, Has_c, Cnst, ChV, ChT, H3_L et non-H3_L. Pht_i ne l'est pas.
- **« Entraînée par `G` »** : E1.
- **« Équivaut à sa conclusion sous `Γ` »**, vers `G` : E1, sous les autres prémisses de L7, de la route par Prov ou de la route par Cnst_i.
- **La même**, vers `¬G` : Cnst et H2_d ensemble, sous un contingent ; H2_s, sous Cnst_i et un contingent ; H3_K sous Kdep, H3_F sous Fdep, H3_C sous Cdep ; H3_L et Nht ensemble, sous Pt ; H3_C exercée partout, sous Pn_i, (c′_tot) et les deux limites de C ; H2_u sous Sép ; H2_s sous Mo, Ptc, Mct ; Cnst sous Mo, TP, Mct, ou sous Mo, PdT et un contingent ; H3_F sous Has ; H3_C, ou H3_KC, sous Nec, Pn_i, Lim_C1 et Lim_C2 ; H3_L et Nht ensemble, sous Préc_f partout et Lim_C1 (C, KC), Lim_F1 (F), les deux (KV) ; H3_C, ou H3_KC, et Cnst ensemble, sous Lim_C1 et Lim_C2 ; H2_d sous PdT, Uc et `k` contingent avec un autre contingent (T57 (h)).
- **La même**, vers « personnel » : `¬`Kdep, `¬`Cdep, `¬`Fdep, sous Pr_c et Pc partout, Pn_i et la limite d'existence ; Or_K sous L7, Sav, Uniq ; Or_KC sous L7, Ag, Uniq (R5). **Vers « non personnel »** : Kdep, Cdep, Fdep. **Vers « au plus un »** : Conn dans `r`, sous L7.
- **Sans cette mention, vers `¬G`** : T57 (e), Mo, PdT, Mct ; Conn, Cnst_i et un contingent ; Mo, PdT, TP et deux choses ; Perm, PI_d, Us et HT0 (T58 (d)).

E1 a un appui propre : elle est établie avec observation. H3_L, H2, Nht et Cnst n'en ont pas dans M0 à M4 ; Or_K, Or_KC, Conn et Kdep non plus. L'écart entre `G` et `¬G` sur ce point est réel ; il ne supprime pas la charge de `G` : Pr_c et (b) restent sans appui.

**Pour les deux camps** : nier un énoncé que `¬G` rend vrai à vide, c'est affirmer `G`. Le nombre de lignes de chaque table ne mesure rien.

### D. Routes démontrées vers les autres cibles

Statut de chacune : DÉMONTRÉ SOUS HYPOTHÈSES celles de sa ligne ([résultats](resultats.md)).

| Cible | Prémisses | Résultat | Mention |
|---|---|---|---|
| Uniq | Conn dans `r` | T49 (a) | équivaut à Uniq sous L7 |
| Uniq | H2_u, Uc dans `r`, un contingent | T49 (b) | H2_u entraînée par `¬G` |
| Uniq | Idn, Mn | T49 (c) | entraînées par `¬G` |
| Uniq | Mo, PdT dans `r` | T49 (d) | |
| Uniq | Reg, TP ; ou Reg, PdT | T49 (f) | Reg entraînée par Uniq |
| Uniq | Reg_i, PdT | T49 (g) | |
| Uniq_max | Reg | T50 (d) | Reg entraînée par `¬G` |
| Plur | Sép, L7 | T50 (a) | |
| Plur | `G`, H2_s, Sép | T50 (e) | |
| GP_C | `G`, H2_d, un contingent, ChV dans `r` | T53 (a) | ChV vraie si `¬G` |
| GP_C | `G`, H2_s, un contingent, ChT | T53 (a) | ChT vraie si `¬G` |
| GP_C | Chx, Or_C, L7 | T53 (g) | |
| GP_KC | Ag, Or_KC, L7 | T53 (g) | Or_KC équivaut, sous Uniq |
| GP_K | Sav, Or_K, L7 | T53 (b) | Or_K équivaut, sous Uniq |
| GP_K | `G`, H2_s, Tr_K, un contingent connaît | T53 (h) | |
| GP_K | `G`, Conn, Sav, Tr_K | T53 (h) | |
| GP_F | Prov, un contingent, Or_F, Pc partout, (b), choix successifs, Pn_i, Lim_F1 | T53 (c) | |
| GP_F | une chose vise dans `r`, Or_F, L7 | T53 (g) | |
| GP_F | `G`, H2_s, Tr_F, un contingent vise | T53 (h) | |
| GP_K, GP_C, GP_F | `¬`Kdep, `¬`Cdep, `¬`Fdep, Pr_c et Pc partout, Pn_i, la limite d'existence | T53 (f) | équivaut à la conclusion |
| GI_K, GI_C, GI_F | `G`, et Kdep, Cdep, Fdep | T54 (a), (e), (f) | équivaut à la conclusion |
| GI_C, GI_K, GI_F | `G`, Pt, Nht | T54 (b) | |
| GI_C | `G`, Cnst, Lim_C1, Lim_C2 | T54 (c) | |
| GI_C | `G`, Nec, Pn_i, Lim_C1, Lim_C2 | T54 (g) | cas de T54 (c) |
| GI_C, GI_F, GI_KV | `G`, Nht, Préc_f partout, Lim_C1 et/ou Lim_F1 | T54 (h) | |
| GI_L | `G`, non-H3_L | T46 | conclusion récrite |

## Les limites sorties des définitions

Provenance : brouillon des définitions, commit 693514f ; sorties par M4-10 (b), provisoire. Chacune peut être fausse sans contradiction : un modèle étendu peut stipuler l'extension contraire. La question « cela fait-il partie du sens du mot ? » revient à l'utilisateur.

**Lim_C1.** Si `Choisit(x, y)` dans `s`, `x` existe dans `s` et y est cause directe de l'existence de `y`. **Si tu la nies**, une chose choisit ce qu'elle ne produit pas directement, ou choisit là où elle n'est pas : choisir se sépare de produire. Coût : d'expression, « produit par choix » ne se lit plus à la lettre. **Accepter coûte aussi** : choisir de s'abstenir, ou choisir une fin éloignée, n'est plus choisir. Camps : A et B.

**Lim_C2.** Si `Choisit(x, y)` dans `s`, `x` existe dans une situation possible où il n'est pas cause de l'existence de `y`. **Si tu la nies**, tu admets un choix sans autre issue possible : un être qui produit `y` dans toute situation où il existe pourrait le choisir. « Choix entre possibles » ne se lit plus alors dans les situations. **Accepter coûte aussi** : choisir est refusé d'office à tout être dont la causalité ne varie pas. Camps : A et B, avec Lim_C1.

**Lim_K1.** Si `Connaît(x, y)` dans `s`, `x` et `y` existent dans `s`. **Si tu la nies**, une chose est connue là où elle n'est pas, ou connaît là où elle n'est pas. **Accepter coûte aussi** : connaître un possible, ou ce qui n'est pas, n'est pas connaître au sens de D30. Camp trouvé : `G`, avec `¬`Kdep, Pr_c et Pc partout, Pn_i.

**Lim_F1.** Si `Vise(x, y, z)` dans `s`, `x` existe dans `s` et y est cause de l'existence de `y`, directement ou par intermédiaires. **Si tu la nies**, une chose est visée par ce qui ne la produit pas, ou un dessein est celui d'un être absent. **Accepter coûte aussi** : tout contingent sans cause est sans dessein, et tout être nécessaire l'est aussi, sans qu'on ait rien examiné d'eux. Camps : A et B, dans les deux sens.

**Lim_P1, Lim_P2, Lim_P3.** Tout et partie existent dans la situation ; aucune chose n'est partie d'elle-même ; une partie d'une partie de `x` est partie de `x`. **Si tu nies Lim_P1**, un tout a une partie qui n'est pas là. **Si tu nies Lim_P2**, « partie, autre que le tout » ne se lit plus à la lettre. **Si tu nies Lim_P3**, la partie d'une partie peut n'être pas une partie, et deux monde-choses peuvent exister ensemble. **Accepter coûte aussi** : trois traits de structure posés sur toute situation, qu'aucune observation n'établit sous la clause M4-2 (a). Camp trouvé : Lim_P2, `G`, avec l'existence du « tout de *tous* les contingents » (T57 (f)).

## De « un » à « le même »

**Conn.** Dans toute situation, de deux choses distinctes qui existent, l'une est reliée à l'autre par une suite finie de causes, ou une troisième chose est au terme de suites parties de chacune. Dans `r`, elle suffit à Uniq (T49 (a)). **Si tu la nies**, deux choses existent quelque part sans aucune origine commune. Aucune contradiction : modèle à deux objets sans cause. Coût métaphysique : ce qui existe se partage en lignées étrangères l'une à l'autre. **Accepter coûte aussi** : au plus une chose sans cause dans chaque situation, nécessaire ou non. Sous L7, Conn dans `r` équivaut à Uniq. Sa forme faible, « toutes choses se touchent par des causes prises dans un sens ou dans l'autre », ne donne pas Uniq (T48).

**Uc.** Dans toute situation, une chose qui existe a au plus une cause directe. **Si tu la nies**, une chose a deux causes, chacune la produisant. Aucune contradiction. **Accepter coûte aussi** : le concours de deux causes est exclu partout, non pour le seul fondement. Elle se réfute, sous réserve, par l'observation de deux causes directes d'une même chose et de ce qu'elles sont deux : `Cause(a, c)`, `Cause(b, c)`, `¬(a = b)`. Route vers Uniq avec H2_u, la lecture universelle de « il » ([m2-hypotheses](../m2/hypotheses.md), H2), et « un contingent existe » (T49 (b)).

**Idn** : deux êtres nécessaires qui ont la même nature (D11) sont un seul être. **Mn** : tous les êtres nécessaires ont la même nature. Ensemble, elles donnent Uniq ; aucune seule (T49 (c)). **Les nier, c'est affirmer `G`, et plus d'un être nécessaire.** Nier Idn : deux êtres nécessaires ne diffèrent par aucune propriété qu'ils ne puissent perdre ; épistémique, rien ne dit alors ce qui les distingue. Nier Mn : deux êtres nécessaires diffèrent par nature ; métaphysique, être nécessaire ne fixe pas ce qu'on est. **Accepter coûte aussi** : jointes, elles ne disent guère plus que leur conclusion ; D2 ne contient ni l'une ni l'autre.

**Sép.** Dans `r`, deux contingents existent dont aucun n'est relié à l'autre par une suite de causes, et qu'aucune chose ne termine tous les deux. Négation de Conn, restreinte à deux contingents de `r`. **Si tu la nies**, tous les contingents de `r` ont deux à deux une origine commune : métaphysique, l'unité du contingent est posée. **Accepter coûte aussi** : une affirmation d'existence, qu'aucune observation n'établit, une absence de lien par une chose non observée ne s'enregistrant pas. Route vers Plur (T50 (a), (e)), miroir de T49 (a), (b).

**Reg.** S'il existe des êtres nécessaires, l'un d'eux a tous les autres pour parties ; **Reg(`s`)** : de même, « parties » se lisant dans `s` ; Reg, sans plus : dans `r`. **Reg_i.** S'il existe des inévitables, l'un d'eux a tous les autres pour parties.

Provenance. L'utilisateur dit (journal, l. 53) : « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu ». Hors guillemets, au même endroit : « regroupement transmis à M4, car un tout dépend de ses parties ». Reg, écrite par le formalisateur sur les nécessaires de D2, et Reg_i, écrite par le sceptique sur les inévitables, sont deux lectures possibles de cette phrase. Une troisième n'admet aucun tout : plusieurs êtres, appelés d'un seul nom. **Aucune n'est attribuée à l'utilisateur** (M4-12, non tranchée) ; lui seul peut dire laquelle, s'il en est une, lit sa pensée. La suite, sous chacune :

- si (a), Reg : Uniq_max ; avec TP ou avec PdT, Uniq (T49 (f)) ;
- si (b), Reg_i : avec PdT, Uniq (T49 (g)) ; avec TP, un tout inévitable qui dépend de ses parties, donc pas nécessaire au sens de D2, et Uniq ne suit pas ;
- si (c), façon de parler : aucun tout n'est demandé, et rien n'en suit sur le nombre.

**Si tu nies Reg**, tu affirmes `G`, et plus d'un être nécessaire, sans qu'ils en forment un. **Si tu nies Reg_i**, plusieurs inévitables existent, sans qu'aucun ait les autres pour parties. Aucune contradiction. **Accepter coûte aussi** : Reg seule laisse Uniq fausse s'il y a plusieurs nécessaires (T50 (d)), et donne Uniq_max, qui n'est pas Uniq ; Reg et TP ne tiennent ensemble que s'il y a au plus un être nécessaire, et il n'y a alors rien à regrouper.

## De « nécessaire » à « personnel », par le choix

**Cnst.** Si un être nécessaire est cause d'une chose dans une situation, il l'est dans toute situation. **Si tu la nies**, tu poses un être nécessaire cause variable : c'est affirmer `G`. Aucune contradiction : modèle 𝔑 de [résultats](resultats.md). Coût épistémique : aucune base faite de ce qui est vrai partout ne dit pourquoi il cause ici et non là (T30). **Accepter coûte aussi** : avec `G` et H2_d, aucun contingent n'existe (T51 (c)). **Cnst_i** étend l'énoncé à tout inévitable. **Si tu la nies**, tu affirmes un inévitable cause variable ; avec Pn_i, Pc partout et (b_L4), c'est `G` (T51 (g)). **L'accepter** sert les deux camps, selon ce qui l'accompagne (T51 (d), (f)).

**ChV.** Dans toute situation, un être nécessaire choisit toute chose dont il est cause là et non partout. **Si tu la nies**, tu poses un être nécessaire dont la causalité varie sans choix : c'est affirmer `G`. Coût épistémique : la variation reste sans rien qui la distingue d'un fait sans comment. **Accepter coûte aussi** : « ne pas causer partout » devient « choisir » pour les seuls êtres nécessaires, et rien de démontré ne l'appuie. Cnst l'entraîne ; sous non-H3_C, ChV dans toute situation équivaut à Cnst (R5) ; « dans `r` », non : `{g} / {g, c}`, `g → c` dans la seconde.

**ChT.** Dans toute situation, un être nécessaire choisit toute chose dont il est cause directe. Vraie si `¬G`. **Si tu la nies**, tu poses un être nécessaire qui cause sans choisir : c'est affirmer `G`. **Accepter coûte aussi** : plus forte que ChV ; sous Lim_C2, avec Pn_i, elle exclut qu'un être nécessaire soit cause d'un inévitable ; avec Pc partout et (b_L4) de plus, tout inévitable est nécessaire.

**Chx.** Dans `r`, une chose qui existe choisit une chose. **Ag.** Dans `r`, une chose qui existe choisit une chose qu'elle y connaît. **Si tu les nies**, rien dans `r` ne choisit, ou rien n'y choisit ce qu'il connaît. Aucune contradiction : 𝔑. **Les accepter coûte aussi** : sous la clause M4-2 (a), aucune observation ne les donne. Sous Lim_C1 et Lim_C2, Ag (ou Chx) et Pn_i donnent un contingent dans `r` (R11).

**Tr_C**, **Tr∃_C**, **Or_C**, et **Or_KC** : ci-dessous, « Remonter la suite ».

**Cdep.** Dans toute situation, ce qui choisit une chose a une cause. **Si tu la nies**, une chose choisit sans rien devoir à une autre ; sous Pr_c et Pc partout, Pn_i et Lim_C1, c'est affirmer un être nécessaire qui choisit. **Accepter coûte aussi** : un universel sur tout ce qui choisit, possible compris, qu'aucune observation n'établit.

**Pht_i.** Si `y` est cause hors du temps (D37) de `x`, et si `x` a commencé au sens (i), `y` choisit `x`. **Si tu la nies**, une chose hors du temps produit sans choix ce qui commence. Aucune contradiction : T52 (a). Coût épistémique : rien dans la cause ne répond à « pourquoi à cet instant ? » ; mais le choix, sous Lim_C1 et Lim_C2, n'y répond pas non plus. **Accepter coûte aussi** : sous Lim_C2, la cause aurait pu ne pas produire l'effet, et cela se tire d'un énoncé sur les seuls instants. Elle n'est pas entraînée par `¬G`.

## Par la connaissance

**Sav.** Dans `r`, une chose qui existe connaît une chose. **Si tu la nies**, rien ne connaît rien, au sens de D30. Aucune contradiction dans le cadre. Coût épistémique : aucun acte de celui qui examine n'est un cas de `Connaît` ; que savoir un énoncé en soit un, D30 ne le dit pas. **Accepter coûte aussi** : l'acte d'examiner (§5) établit qu'une chose existe, non qu'il soit un cas de `Connaît` ; et sous la clause M4-2 (a), aucune observation ne le donne. Que l'utilisateur dise si son propre acte en est un ([bilan](bilan.md)).

**Kdep.** Dans toute situation, ce qui connaît une chose a une cause. **Si tu la nies**, une chose connaît sans rien devoir à une autre ; elle peut n'être cause de rien. Sous Pr_c et Pc partout, Pn_i et Lim_K1, c'est affirmer un être nécessaire qui connaît. Aucune contradiction : modèle 1, `a` se connaissant. Coût métaphysique : une connaissance sans origine. **Accepter coûte aussi** : une extension à tout ce qui connaît, possible compris ; aucune observation ne l'établit. Miroir de Tr_K : l'une fait remonter la connaissance, l'autre lui interdit le dernier terme (T55 (a)).

## Par la fin

**Prov**, providence (thèse transmise par M1). Dans toute situation, tout contingent qui existe a un dessein. **Si tu la nies**, un contingent existe, quelque part, sans que rien ne le vise. Aucune contradiction ; il peut avoir une cause. Coût existentiel plus que métaphysique : ce contingent n'est là en vue de rien. **Accepter coûte aussi** : sous Lim_F1, elle entraîne Pr_c (T53 (c)), dont elle prend toute la charge, et ajoute une visée à une cause au moins, directe ou par intermédiaires, de chaque contingent. Prov dans `r` suffit à la route vers GP_F et allège aussi celle vers `G`.

**Une chose vise dans `r`.** Une chose qui existe dans `r` y vise une fin. **Si tu la nies**, rien dans `r` n'est en vue de rien. **Accepter coûte aussi** : comme Sav, sous la clause M4-2 (a), aucune observation ne la donne.

**Un contingent connaît, un contingent vise**, dans `r`. Plus fortes que Sav et que la précédente ; mêmes refus, restreints aux contingents.

**Has**, hasard généralisé (thèse transmise par M1). Dans toute situation, rien n'a de dessein. **Si tu la nies**, une chose, quelque part, en vise une autre. **Accepter coûte aussi** : l'action de qui examine n'est en vue de rien, au sens de D31 : coût existentiel lourd. Compatible avec Pr_c : sans dessein n'est pas sans cause. **Has_c** : dans aucune situation un être nécessaire ne vise en produisant un contingent ; plus faible que Has, elle garde l'action de tout le reste. Elle ne donne pas GI_F : `{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)`. Prov et Has ne s'opposent pas comme oui et non : entre elles, certains contingents ont un dessein et d'autres non.

**Fdep.** Dans toute situation, ce qui vise a une cause. **Si tu la nies**, une chose vise sans rien devoir à une autre ; sous Pr_c et Pc partout, Pn_i et Lim_F1, c'est affirmer un être nécessaire qui vise. **Accepter coûte aussi** : comme Cdep. Has l'entraîne ; la réciproque est fausse : `{g, c, d} / {g}`, `g → c → d`, `Vise(c, d, d)`.

Kdep, Cdep, Fdep, Pt, Cnst et Has sont, comme les prémisses de T53, des énoncés que rien n'appuie dans M0 à M3.

## Remonter la suite : Tr, Tr∃, Or

`Q` désigne « connaît une chose », « choisit une chose », « vise », ou « choisit une chose qu'il connaît », lu dans `r` pour les choses qui y existent ; l'indice est K, C, F ou KC.

- **Tr_Q** : toute cause d'une chose qui a `Q` a `Q`. **Tr_C** : la cause de ce qui choisit choisit.
- **Tr∃_Q** : si une chose qui a `Q` a une cause, l'une au moins de ses causes a `Q`.
- **Or_Q** : si une chose qui a `Q` a une cause, une suite finie de causes, d'un pas au moins, la relie à une chose qui a `Q`.

Tr_Q entraîne Tr∃_Q, qui entraîne Or_Q ; aucune réciproque : `{g, p, c} / {g}`, `g` et `c` ayant `Q`, `p` non ; avec `g → p`, `g → c`, `p → c`, Tr∃ est vraie et Tr fausse ; avec `g → p → c`, Or est vraie et Tr∃ fausse. **Si tu nies Or_K**, une chose qui connaît a une cause, et aucune de celles dont elle descend ne connaît. Aucune contradiction : 𝔑, `c` seul connaissant. Coût métaphysique : la connaissance paraît dans une suite qui ne la contient pas. **Accepter coûte aussi** : avec Sav et Uniq, sous L7, Or_K équivaut à « l'être nécessaire connaît une chose dans `r` » (R5) : elle demande un appui propre. **Si tu nies Tr_K**, une chose qui connaît est produite par une chose qui ne connaît rien ; **l'accepter** fait connaître toute cause d'un être qui connaît, la plus proche comprise. De même pour C, F et KC : nier Or_C, Or_F ou Or_KC, c'est poser une chose qui choisit, vise, ou choisit ce qu'elle connaît, sans que rien de tel la précède ; les accepter, avec Uniq, sous L7 et « une chose le fait », équivaut à le dire de l'être nécessaire.

## Par le temps

**Pt.** Dans toute situation, ce qui choisit, connaît ou vise est dans le temps. **Si tu la nies**, une chose hors du temps choisit, connaît ou vise. Aucune contradiction (T52 (a)). Coût épistémique : aucun énoncé du cadre ne dit ce que serait cet acte sans instant. **Accepter coûte aussi** : ni D29, ni D30, ni D31 ne contiennent d'ordre de temps ; l'hypothèse l'ajoute, et une absence d'exemple n'est pas une impossibilité. Miroir de Pht_i.

**« Un contingent a commencé »**, au sens (i), dans `r`. **Si tu la nies**, tout contingent de `r` est hors du temps ou sans commencement. Affirmation sur le passé réel : SOUS HYPOTHÈSES ligne 13 et HTr, comme en M3.

**Perm**, transmise par M3 : tout inévitable est présent à tout instant, ou hors du temps, dans toute situation. Son refus est écrit en M3 ; M4 ajoute deux points. **Si tu la nies**, tu affirmes un inévitable, présent à certains instants et absent à d'autres ; cette négation sert `G` avec Pn_i, Pc partout et (b_L4) (T58), charge comprise. **Accepter coûte aussi** : elle ne suit ni de D2, ni de D20, ni d'aucune lecture de « personnel » ; elle joint « dans toute situation » à « à tout instant », que M3 a séparés (T32).

## Le monde pris comme une chose

**Mo.** Un monde-chose existe dans `r`. **Si tu la nies**, tout ce qui existe ne forme pas une chose : « le monde » n'est qu'une manière de dire « toutes les choses ». Coût : d'expression. **Accepter coûte aussi** : une chose de plus que ses parties, qu'aucune observation n'enregistre comme telle.

**Ptc.** Dans toute situation, aucune partie n'est cause de l'existence de son tout. **Si tu la nies**, une partie produit une chose dont elle est partie : un mur, l'une de ses pierres. **Accepter coûte aussi** : ce qu'un tout doit à ses parties doit se dire autrement que par « cause », et D19 n'a pas d'autre mot.

**TP.** Dans toute situation, chaque partie est cause de l'existence de son tout. Provenance : le journal, motif du renvoi à M4 (l. 53), hors des mots cités de l'utilisateur ; lue sous « aucune retenue », où dépendre est avoir pour cause (T12 (e)). Elle ne lui est pas attribuée. **Si tu la nies**, un tout ne dépend pas de l'une de ses parties. **Accepter coûte aussi** : rien de ce qui a des parties n'est nécessaire (T50 (b)). TP et Ptc s'excluent dès qu'une partie existe.

**PdT.** Dans toute situation, un tout est cause de l'existence de chacune de ses parties. **Si tu la nies**, une chose est partie d'une autre qui ne la produit pas. **Accepter coûte aussi** : la pierre produite par le mur. Avec Acyc, PdT dans `r` entraîne Ptc dans `r`.

**Mct.** Si `r` a un monde-chose, il est contingent. **Si tu la nies**, le monde pris comme une chose est inévitable. Aucune contradiction : modèle 1. **Accepter coûte aussi** : elle ne se tire pas de « chaque partie est contingente » (T57 (c)). Miroir de Mct dans la route vers `G` : Pr_c et Ptc.

**Existence de `k`.** Deux énoncés, distincts de Mo. **Au sens de D36** : une chose de `r` a pour parties tous les *autres* contingents de `r`, et eux seuls. **À l'ancien sens** : une chose de `r` a pour parties *tous* les contingents de `r`, et eux seuls. **Si tu les nies**, « le contingent » ne se dit que chose par chose (D9). **Les accepter coûte aussi** : une chose de plus, qu'aucune observation n'enregistre comme telle. L'ancien sens, sous Lim_P2, dit déjà qu'un inévitable existe dans `r` : `k` ne peut être l'un des contingents. Le sens de D36 ne le dit pas : `k` est contingent dans `{k, c} / ∅`, inévitable dans `{k, c} / {k}`. Routes vers `G` : T57 (f), (g) ; vers `¬G` : T57 (h). Aucun membre ne les prend.

**Deux choses dans `r`**, au moins. **Si tu la nies**, `r` contient au plus une chose. Employée par T57 (e) seulement.

## Les deux lectures de H2

H2_d et H2_s restent non fixées. M4 montre une différence de plus : avec `G` et un contingent, H2_d donne un être nécessaire cause variable ; H2_s ne donne qu'un inévitable cause variable (T51). Sous H2_s, ChV ne suffit pas pour GP_C ; ChT suffit (T53 (a)). Leur refus est en M2.

**H3_L et non-H3_L.** **Si tu nies H3_L**, un être nécessaire existe qui n'est pas Pers_L ; **si tu nies non-H3_L**, un être nécessaire existe qui l'est. Chaque négation affirme `G` (T46). **Accepter H3_L** coûte la charge de T53 : aucune prémisse de M0 à M3 ne la donne. **Accepter non-H3_L** coûte celle de T54, égale : l'absence de preuve de H3_L n'en est pas une de non-H3_L.
