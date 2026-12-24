---
title: "Question de Dieu : M7, hypothèses"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, hypotheses]
status: draft
updated: 2026-12-24
---

# Hypothèses de M7

Écrites par le formalisateur. Statut commun : **hypothèse inscrite, non admise**. Provenance commune, sauf mention : formalisateur, M7 ; un « motif allégué » est un argument courant, écrit par le formalisateur, sans attribution à un auteur. Une seule vient d'un membre, Np (et ses formes Np_c, Np_r), et aucune de l'utilisateur. Résultats cités : [résultats](resultats.md). Définitions : [définitions](definitions.md).

Une hypothèse se lit dans la situation réelle `r`, sauf mention « partout ». « Une chose », « quelque chose » : qui existe dans la situation dite.

**Type d'un coût, un seul critère pour toutes les lignes**, celui de M6. Un refus qui oblige à admettre une existence, une absence de toute chose d'une sorte (D46), ou une chose étrange, a un coût métaphysique ; un refus qui ne laisse que quelque chose d'inexpliqué a un coût épistémique. Affirmer `G`, affirmer `¬G`, ou dire de tout être nécessaire ce qu'il est, relève du premier type, des deux côtés. Qu'une chose ait un but, ou soit tenue, ne suffit pas à rendre le coût métaphysique. Qui suspend une hypothèse, ou l'écarte sans la nier, garde un coût épistémique : il ne dit pas ce qu'il en est. **Contradiction** est réservé à la contradiction logique, dont performative ; un coût n'en est jamais une. Aucun coût n'est pesé ici (M9).

**Coût existentiel.** Il dit ce que l'on aurait à vivre si l'énoncé était tel (sens, morale, espérance). Il est pertinent, non probant (contrainte 3 du [protocole](../../methode/protocole.md)) : il n'est prémisse d'aucune route (T95). Il est relevé des deux côtés, avec la même question : « que perd, et que garde, celui qui vit avec cela ? ».

**Lecture de travail M7-1.** Les modèles cités ici où un être nécessaire porte un mot de M7 valent sous elle.

**Charge** (contrainte 7). Qui affirme l'une de ces hypothèses en doit l'appui ; qui affirme sa négation aussi ; qui suspend ne doit rien, et n'en tire rien. Le camp nommé à chaque ligne est celui dont une route l'emploie : c'est à lui de l'appuyer. « Camp » n'y donne que les routes propres à M7 ; les autres sont en table A. « S'il n'existe aucun être nécessaire, … » est vraie si `G`, « s'il existe un être nécessaire, … » est vraie si `¬G` : qui emploie l'une ou l'autre lui doit un appui pris hors de sa conclusion.

## « Sert » et « route démontrée vers »

« `P` **sert** `X` avec `Γ` », `X` étant `G` ou `¬G`, garde le sens (r) ([m3-hypothèses](../m3/hypotheses.md)) : prémisses inscrites avec leur refus, route démontrée, modèle commun, aucune prémisse superflue. Pour toute autre cible on écrit « route démontrée vers ». « Équivaut à `X` sous `Γ` » se prend à la lettre, comme en M5 : `Γ` et `P` donnent `X`, et `X` seul entraîne `P`.

« H2 » : l'une de H2_s, H2_d, H2_u. « L4 » : Pn_i, Pc partout, (b_L4). ℭ : `{a, c} / ∅`, `a → c`, sœur de 𝔑 où `¬G` est vraie ([résultats](resultats.md), conventions).

## Table des camps

La liste de (r) se lit au commit **4d956b5**, antérieur au brouillon de M7 ; l'énoncé propre de chaque ligne compte comme inscrit. Ne compte pas un énoncé qui ne ferait que tenir la place d'E1, en affirmant qu'une chose existe (règle dite en M4, [vérificateur](../m4/tour1/verificateur.md)). `L` parcourt D, A, Fo, V et O.

### A. À ce commit : ce que servirait l'admission d'un énoncé de M7

| Énoncé admis | Sert | Avec | Résultat |
|---|---|---|---|
| Rb_D | `G` | E1, Prov, L4 | ce qui existe sans dessein n'est pas contingent (Prov) ; T90 (c) |
| Nd ; `¬`Ac_D | `G` | Prov, L4 | T90 (c) ; `¬`Ac_D affirme Nd |
| Aut_n ; Sans_D | `G` | « un contingent existe », Prov | ce contingent a un but donné (Prov) ; T90 (a), T89 (a) |
| `¬`Nob | `G` | « un contingent existe » | ce contingent a un but donné par un être nécessaire |
| `¬`Fdm | `G` | E1, Has, L4 | Has ôte toute fin dernière, donc tout contingent (`¬`Fdm) ; ce qui existe est inévitable |
| Reste_D | `G` | Has | Has donne Rb_D ; T89 (c) |
| Sans_V | `G` | Exb | T89 (a) |
| Reste_V | `G` | `¬`Exb | T89 (c) |
| `¬`Avec_L ; `¬`Don_L (dix énoncés) | `G` | rien : chacune affirme un être nécessaire | sens de l'énoncé |
| `¬`Don_N ; `¬`Tb_N ; `¬`Aut_d ; `¬`Aut_0 ; `¬`Inc_N ; `¬`Fdt ; `¬`Ov_d ; `¬`Ov_0 ; `¬`Par_d ; `¬`Chv ; `¬`« H3_F exercée partout » | `G` | rien : de même | sens de l'énoncé |
| Ch_D | `¬G` | Lim_F1c | T90 (d) |
| Eb_D ; `¬`Aut_n ; Fde ; `¬`Fdn ; `¬`Bf ; `¬`Ob_D | `¬G` | Lim_F1c, Nht, Préc_f, H2, L4 | chacune affirme une chose qui a un but donné, donc causée ; ci-dessous |
| `¬`Ov_F ; `¬`Par_n | `¬G` | Nht, Préc_f, H2, L4 | chacune affirme une chose non nécessaire ; ci-dessous |
| Nob ; Fdm ; Eb_Ac ; Par_s | `¬G` | Cnst et H2_d ; ou Cnst_i et H2 ; ou Nht, Préc_f et H2 | chacune affirme un contingent, comme Exfc en M6 |
| Avec_D | `¬G` | « un contingent existe », Prov | T89 (b) |
| Don_D | `¬G` | Has | T89 (d) |
| Don_N ; Tb_N | `¬G` | non-H3_F ; et, pour Tb_N, « un contingent existe » | non-H3_F donne Aut_0 ; T90 (b′), (b″) |
| Aut_d | `¬G` | « un contingent existe », Prov, non-H3_F | T90 (b) |
| Fdt | `¬G` | « un contingent existe », Has | Has donne Fdm, avec ce contingent ; T91 (b) |
| Avec_V | `¬G` | Exb ; ou H4_V | T89 (b) ; un être nécessaire bon rendrait Exb vraie |
| Don_V | `¬G` | `¬`Exb | T89 (d) |
| Chv | `¬G` | H3_C, non-H3_F | un être nécessaire choisirait, donc viserait |
| « H3_F exercée partout » | `¬G` | non-H3_F, donc aussi Has | tout être nécessaire viserait, et aucun ne vise |
| `¬`Sans_L ; `¬`Reste_L (dix énoncés) | `¬G` | rien : chacune affirme qu'il n'existe aucun être nécessaire | sens de l'énoncé |
| tous les autres, et les refus non cités | aucun camp trouvé | leurs routes demandent une autre hypothèse de M7 | table B |

Preuve des lignes « ci-dessous », comme en M6. Supposons `G`. La chose affirmée est contingente, ou inévitable et causée. Contingente, H2 lui donne une cause nécessaire. Inévitable et causée, L4 donne en tête de suite une chose nécessaire, qui est cause. Dans les deux cas un être nécessaire est cause, donc dans le temps (Préc_f), contre Nht. Donc `¬G`. Pour Eb_D et ses voisines, la cause vient de Lim_F1c et de la première cause directe de la suite. Modèle commun, pour chacune : ℭ, avec l'atome qu'elle demande (`Vise(a, c, c)` ; `Vise(a, c, a)` pour Fde et `¬`Fdn ; `Bon(a)` de plus pour `¬`Bf ; `Doit(c, c)`, `EnVertu(c, a)` pour `¬`Ov_F ; `Dit(a, c, c)` pour `¬`Par_n). Témoin sans Pn_i : `{g, a, b} / {g, a, b}`, `b → a` dans `r`, `a → b` dans `s2`, avec les mêmes atomes portés par `b` et `a`. Pour `¬`Bf, sans H2 : `{g, b, c} / {g}`, `b → c`, `Vise(b, c, c)`, `Bon(b)` ; sans Pc : `{g, a, b} / {g, a, b}`, `u → b` et `b → a` partout, `Vise(b, a, a)`, `Bon(b)`. Pour Eb_V, qui est Exb : tables de [M5](../m5/hypotheses.md).

Compte : 31 énoncés vers `G`, 33 vers `¬G`, les groupes de dix et de onze comptés un à un ; aucun énoncé n'y est des deux côtés. L'écart ne mesure rien : nier « si `¬G`, … » affirme `¬G`, nier « si `G`, … » affirme `G`, et le nombre suit celui des formes écrites. Rb_D passe des deux côtés en table B.

### B. Avec les hypothèses de M7, toutes « à part »

| Énoncé | Sert | Avec |
|---|---|---|
| Eb_L | **les deux** | `G` : Sans_L. `¬G` : Avec_L |
| Rb_L | **les deux** | `G` : Reste_L. `¬G` : Don_L |
| Sans_L ; Reste_L | `G` | Eb_L ; Rb_L |
| Avec_L ; Don_L | `¬G` | Eb_L ; Rb_L |
| Eb_D | **les deux** | de plus, `G` : Aut_n. `¬G` : Aut_d et Aut_0 |
| Rb_D | **les deux** | de plus, `¬G` : « H3_F exercée partout » et Lim_F1c |
| Aut_n | `G` | Eb_D ; ou Reste_D ; ou Eb_A et Ac_D |
| Aut_0 | `¬G` | Don_N ; ou Eb_D et Aut_d ; ou « H3_F exercée partout » et Lim_F1c (T94 (b)) |
| Don_N ; Aut_d | `¬G` | Aut_0 ; et, pour Aut_d, Eb_D |
| Tb_N | `¬G` | Nob ; ou Eb_Ac et Inc_N |
| Nob | `¬G` | Tb_N |
| Eb_A, Ac_D | `G` | l'une avec l'autre et Aut_n |
| Eb_Ac, Inc_N | `¬G` | l'une avec l'autre et Tb_N |
| Fde, Fdn | `G` | l'une avec l'autre |
| Fdm, Fdt | `¬G` | l'une avec l'autre |
| Eb_O | **les deux** | de plus, `G` : Ov_e et Ov_F. `¬G` : Ov_d et Ov_0 |
| Np, Exa ; Np_c, Exa_c | **les deux** | elles donnent Eb_O (T92 (c), (d)), et s'emploient à sa place |
| Ob_D ; Ob_A | **les deux** | avec Eb_D ; avec Eb_A : elles donnent Eb_O (T93 (c), (d)), et s'emploient à sa place |
| Par_e, Par_n | `G` | l'une avec l'autre |
| Par_s, Par_d | `¬G` | l'une avec l'autre |
| Np_r, Bf | aucun trouvé | |

### C. Mentions, des deux côtés

- **Équivaut à `G`** : Sans_L, sous Eb_L ; Reste_L, sous Rb_L ; Reste_D, sous Aut_n.
- **Équivaut à `¬G`** : Avec_L, sous Eb_L ; Don_L, sous Rb_L ; Don_N, sous Aut_0 ; non-H3_F, sous Don_N ; Chv, sous H3_C et non-H3_F ; « H3_F exercée partout », sous non-H3_F, ou sous Aut_0 et Lim_F1c ; Aut_0, sous Don_N, sous Eb_D et Aut_d ; Aut_d, sous Eb_D et Aut_0 ; Tb_N, sous Nob ; Inc_N, sous Eb_Ac et Tb_N ; Fdt, sous Fdm ; Ov_d, sous Eb_O et Ov_0 ; Ov_0, sous Eb_O et Ov_d ; Par_d, sous Par_s.

La longueur de ces listes suit le nombre de formes en « si…, … » écrites ; elle ne mesure rien.

### D. Routes démontrées vers les autres cibles

| Cible | Prémisses | Résultat |
|---|---|---|
| une chose est tenue (Eb_O) | Np, Exa ; ou Np_c, Exa_c ; ou Eb_D, Ob_D ; ou Eb_A, Ob_A | T92, T93 |
| une chose a un but donné par un être nécessaire (`¬`Aut_0) | `G`, « H3_F exercée partout », Lim_F1c | T94 (b) |
| rien n'a de but donné par un être nécessaire (Aut_0) | non-H3_F ; ou `¬G` | T94 (c), (d) |
| un être nécessaire vise (GP_F) | `G`, H3_C, Chv | T94 (e) |

## Présence d'un but : six énoncés par lecture

Ces six formes s'écrivent pour chaque lecture `L` : D, A, Fo, V, et O pour l'obligation. Les modèles ci-dessous donnent l'atome à ajouter : D, `Vise(g, c, c)` dans 𝔑, `Vise(a, c, c)` dans ℭ ; A, `Adopte(c, c)` ; Fo, `Concourt(c, g)` dans 𝔑, `Concourt(c, a)` dans ℭ ; V, `Bon(c)` ; O, `Doit(c, c)`. Les quatre formes conditionnelles sont le carré de L21 : deux par camp, et chaque coin a son miroir.

**Eb_L.** Une chose a un but au sens `L` (pour O : une chose est tenue). Eb_V est Exb, de M5. **Si tu la nies**, rien n'a de but en ce sens : c'est Rb_L. Aucune contradiction : modèle 1, modèle 2, sans atome. Pour A, contradiction performative si l'on nie en examinant et si examiner est un cas d'`Adopte`, ce que rien n'inscrit (M7-11) ; elle vaudrait alors pour les deux camps. Coût épistémique : dire ce que l'on décrit quand on parle de but, de fonction, de valeur ou de devoir. Coût existentiel : table plus bas. **Accepter coûte aussi** : pour D, une chose qui vise ; pour Fo, une autre chose ; pour V, un fait de valeur ; pour O, une obligation dont il faudra dire d'où elle vient, ou qu'elle ne vient de rien. Camp : **les deux**.

**Rb_L.** Rien n'a de but au sens `L`. Motif allégué, pour D : le cours des choses s'explique sans visée. **Si tu la nies**, une chose en a un : c'est Eb_L. Aucune contradiction : 𝔑 ou ℭ, avec l'atome. Coût épistémique : dire ce qui le donne, ou qu'il est sans source ; pour D, le cas ordinaire (un outil) suffit. **Accepter coûte aussi** : pour D, qu'aucun outil n'a été fait en vue de rien ; pour A, que nul ne se propose rien. Prov, Has et les cas ordinaires se discutent en M4. Camp : **les deux**.

**Sans_L.** S'il n'existe aucun être nécessaire, rien n'a de but au sens `L`. Motif allégué : sans Dieu, rien n'a de but ; pour O, « sans Dieu, tout est permis », formule courante, source non vérifiée. **Si tu la nies**, il n'existe aucun être nécessaire et une chose a un but en ce sens : tu affirmes `¬G`. Aucune contradiction : ℭ, avec l'atome. Coût métaphysique : aucun être nécessaire ; il faut aussi dire d'où vient ce but. **Accepter coûte aussi** : le motif montre qu'un donneur manque, non que tout but en demande un, encore moins un donneur nécessaire ; et sous Eb_L elle équivaut à `G`. Vraie si `G`. Camp : `G`, avec Eb_L, à part. Sœur : Avec_L.

**Avec_L** (miroir). S'il existe un être nécessaire, rien n'a de but au sens `L`. Motif allégué : la créature d'un autre n'a pas de but à elle, et ce qui n'est bon ou dû que parce qu'il le veut ne l'est pas. **Si tu la nies**, un être nécessaire existe et une chose a un but en ce sens. Aucune contradiction : 𝔑, avec l'atome. Coût métaphysique : cet être existe. **Accepter coûte aussi** : le motif montre qu'un but pourrait être imposé, non qu'il n'y en a pas ; pour D, il va contre l'usage même du mot, qui veut un donneur ; et sous Eb_L elle équivaut à `¬G`. Vraie si `¬G`. Camp : `¬G`, avec Eb_L, à part.

**Don_L.** S'il existe un être nécessaire, une chose a un but au sens `L`. Motif allégué : un Dieu ne fait rien en vain. **Si tu la nies**, un être nécessaire existe et rien n'a de but en ce sens. Aucune contradiction : modèle 1. Coût métaphysique : cet être existe, et ne vise, ne fonde ou n'appelle rien. **Accepter coûte aussi** : D2 n'en dit rien ; un être nécessaire peut ne rien viser (T47). Vraie si `¬G`. Camp : `¬G`, avec Rb_L, à part. Sœur : Reste_L.

**Reste_L** (miroir). S'il n'existe aucun être nécessaire, une chose a un but au sens `L`. Motif allégué : là où rien n'est donné, il reste au moins ce que chacun se propose, ou ce que les vivants font les uns pour les autres. **Si tu la nies**, il n'existe aucun être nécessaire et rien n'a de but en ce sens. Aucune contradiction : modèle 2. Coût métaphysique : aucun être nécessaire. **Accepter coûte aussi** : l'absence d'un être nécessaire ne fait exister ni agent, ni but ; une situation sans lui peut être vide de tout but. Vraie si `G`. Camp : `G`, avec Rb_L, à part. Personne n'allègue cette route : elle est écrite parce que sa sœur l'est.

### Coût existentiel, par lecture et par option

À gauche, ce que vit celui pour qui la ligne est vraie s'il existe un être nécessaire ; à droite, s'il n'en existe aucun. Rien ici n'est un argument (T95).

| Énoncé | Avec un être nécessaire | Sans être nécessaire |
|---|---|---|
| Eb_D | être là en vue de quelque chose que l'on n'a pas choisi, peut-être sans le savoir ; ce peut être un bien, ou un mal | la même chose, d'un donneur qui aurait pu ne pas être : parents, communauté |
| Rb_D | cet être existe, et l'on n'est là en vue de rien | l'on n'est là en vue de rien ; nul n'a manqué à le dire |
| Eb_A | se proposer quelque chose, en accord ou en conflit avec ce que cet être vise, s'il vise | se proposer quelque chose, sans instance plus haute qui le confirme ou le démente |
| Rb_A | ne rien se proposer ; l'existence d'un tel être n'y change rien | ne rien se proposer ; son absence n'y change rien |
| Eb_Fo, Rb_Fo | être utile à d'autres, ou à rien ; savoir par quoi l'on a été causé ne le dit pas | de même |
| Eb_V | des vies valent ; il reste à savoir si c'est par lui (M5) | des vies valent ; il reste à savoir par quoi, ou par rien (M5) |
| Rb_V | aucune ne vaut, malgré lui ; aucune n'est mauvaise par cela seul | aucune ne vaut ; aucune n'est mauvaise par cela seul |
| Eb_O | être tenu, peut-être envers lui, peut-être non | être tenu, sans que rien de nécessaire l'exige |
| Rb_O | n'être tenu à rien, même envers lui | n'être tenu à rien |

Chaque ligne peut être reçue comme une perte ou comme un soulagement, dans les deux colonnes : une fin reçue peut soutenir ou peser, une fin absente peut accabler ou libérer. Le formalisateur ne dit pas laquelle des deux est commune.

## Qui donne le but

**Ch_D.** Toute chose de `r` a un but donné. Motif allégué : rien n'existe pour rien. **Si tu la nies**, une chose existe qui n'a été produite en vue de rien : c'est Nd. Aucune contradiction : modèle 1 ; modèle 2. Coût épistémique : cette chose, qui n'est là en vue de rien, reste sans « en vue de quoi ». **Accepter coûte aussi** : avec Lim_F1c, tout a une cause, donc rien n'est nécessaire dans `r`, et les suites de causes ne s'arrêtent pas ou tournent en rond. Qui la tient et tient `G` refuse Lim_F1c. Camp : `¬G`, avec Lim_F1c.

**Nd.** Une chose de `r` n'a pas de but donné. **Si tu la nies**, toute chose en a un : c'est Ch_D. Aucune contradiction : `{a, c} / ∅`, `a → c`, `c → a`, `Vise(a, c, c)`, `Vise(c, a, a)` ; sans cycle, la chaîne, chaque terme visé par le suivant. Coût métaphysique avec Lim_F1c : une suite de causes sans premier terme, ou un cycle ; sans elle, une chose qui se vise elle-même. **Accepter coûte aussi** : il faut dire laquelle, ou se contenter de « une » ; `G` et Lim_F1c la donnent. Camp : `G`, avec Prov et L4.

**Aut_n.** Tout but donné l'est, au moins en partie, par un être nécessaire : toute chose qui a un but donné en a un d'un tel être. Motif allégué : seul ce qui n'a pas reçu sa fin peut en donner une. **Si tu la nies**, une chose a un but donné, et aucun ne vient d'un être nécessaire. Aucune contradiction : ℭ, `Vise(a, c, c)`. Coût métaphysique : une chose non nécessaire donne un but ; c'est le cas ordinaire, un artisan et son outil. **Accepter coûte aussi** : ce cas ordinaire est exclu, ou doublé d'un donneur caché. Camp : `G`, avec Eb_D, avec Reste_D, ou avec Eb_A et Ac_D, à part.

**Aut_d** (miroir). S'il existe un être nécessaire, toute chose qui a un but donné en a un de lui. C'est Aut_n sous condition, comme Gar_d l'est de Gar. **Si tu la nies**, un être nécessaire existe et un but est donné sans lui. Aucune contradiction : `{g, b, c} / {g}`, `b → c`, `Vise(b, c, c)`. Coût métaphysique : cet être existe, et des buts ne tiennent pas à lui. **Accepter coûte aussi** : D2 n'en dit rien. Vraie si `¬G`. Camp : `¬G`, avec Eb_D et Aut_0, à part.

**Aut_0** (miroir). Rien n'a de but donné par un être nécessaire. Motif allégué : ce qui est immuable n'a rien à obtenir, donc rien à viser. **Si tu la nies**, un être nécessaire donne un but à une chose. Aucune contradiction : 𝔑, `Vise(g, c, c)`. Coût métaphysique : on affirme cet être, et qu'il vise. **Accepter coûte aussi** : viser pour un autre n'est pas manquer de quelque chose ; il faut l'exclure. Provenance voisine : le nécessitariste la tient par non-H3_F, le naturaliste par `¬G` (T94). Vraie si `¬G`. Camp : `¬G`, avec Don_N, à part.

**Don_N.** S'il existe un être nécessaire, une chose a un but donné par un être nécessaire. Motif allégué : un Dieu personnel et bon ne laisserait pas tout sans but. **Si tu la nies**, un être nécessaire existe et ne donne de but à rien. Aucune contradiction : modèle 1. Coût métaphysique : cet être existe, et ce qui est n'est pas voulu par lui en vue de quelque chose. **Accepter coûte aussi** : le motif suppose H3_F, que `G` ne donne pas ; `¬`Aut_0 dit alors la même chose que `G`. Vraie si `¬G`. Camp : `¬G`, avec Aut_0, à part. Le théiste ne la tient pas : il suspend H3_F.

**Tb_N.** S'il existe un être nécessaire, toute chose contingente a un but donné par un être nécessaire. Motif allégué : un Dieu créateur ne crée rien au hasard. **Si tu la nies**, un être nécessaire existe et une chose contingente n'est pas visée par lui. Aucune contradiction : 𝔑. Coût métaphysique : cet être existe, et une chose est là sans qu'il l'ait voulue en vue de rien. **Accepter coûte aussi** : la chose la plus nuisible a alors une fin voulue par lui, bonne ou non (M8). Entraîne Don_N s'il existe un contingent. Vraie si `¬G`. Camp : `¬G`, avec Nob, à part. Sans sœur alléguée vers `G` : « s'il n'existe aucun être nécessaire, toute chose contingente a un but donné » s'écrit ; personne ne la soutient.

**Nob.** Une chose contingente n'a pas de but donné par un être nécessaire. Motif allégué : une vie brève ou un malheur sans fruit ne paraît voulu en vue de rien. **Si tu la nies**, tout contingent est visé par un être nécessaire, ou il n'y a aucun contingent. Aucune contradiction : 𝔑, `Vise(g, c, c)` ; modèle 1. Coût métaphysique : cet être existe et vise tout, ou rien n'aurait pu ne pas être. **Accepter coûte aussi** : « on ne voit pas de but » n'est pas « il n'y en a pas » ; aucune observation ne l'établit, sous la clause M4-2 (a). Entraînée par `¬G` et un contingent. Camp : `¬G`, avec Tb_N, à part.

**H3_F exercée partout.** Tout être nécessaire vise une fin dans toute situation possible. C'est la portée forte de D32, inscrite pour F comme elle l'est pour C. **Si tu la nies**, un être nécessaire ne vise rien dans une situation. Aucune contradiction : modèle 1. Coût métaphysique : cet être existe, et n'a là aucune fin. **Accepter coûte aussi** : avec Lim_F1c, aucune situation où il n'y aurait que lui. Vraie si `¬G`. Camp : `¬G`, avec non-H3_F ; ou avec Aut_0 et Lim_F1c, à part. Provenance : D32 (M4-3).

**Chv.** Partout, ce qu'un être nécessaire choisit, il le vise. Motif allégué : choisir, c'est choisir en vue de quelque chose. **Si tu la nies**, un être nécessaire choisit une chose sans la viser. Aucune contradiction : 𝔑, `Choisit(g, c)`. Coût métaphysique : cet être existe, et son choix n'a pas de fin. **Accepter coûte aussi** : D29 sépare choisir et viser, et la réunion se paie en hypothèse. C'est ce que le théiste aurait à ajouter pour passer de ses thèses à un but donné par Dieu ; il écrit : « que Dieu choisisse ne dit pas en vue de quoi ». Vraie si `¬G`. Camp : `¬G`, avec H3_C et non-H3_F.

## Se proposer un but

**Eb_Ac.** Une chose contingente prend un but. **Si tu la nies**, rien de contingent ne se propose rien. Aucune contradiction : modèle 1, `Adopte(a, a)`. Contradiction performative aux mêmes conditions qu'Eb_A, et si celui qui nie est contingent. Coût épistémique : dire ce que nous faisons quand nous nous proposons quelque chose. **Accepter coûte aussi** : une chose contingente, et un mot de M7 qu'aucun constat n'établit sous M7-1. Camp : `¬G`, avec Inc_N et Tb_N, à part.

**Ac_D.** Ne prend un but que ce qui en a un donné. Motif allégué : on ne se propose rien si l'on n'a pas d'abord été fait pour quelque chose. **Si tu la nies**, une chose qui n'a été faite pour rien se propose quelque chose. Aucune contradiction : modèle 2, `Adopte(a, a)`. Coût épistémique : dire d'où vient ce pouvoir. **Accepter coûte aussi** : la même question se pose pour le premier donneur, qui vise sans but donné si la suite s'arrête. Camp : `G`, avec Eb_A et Aut_n, à part.

**Inc_N** (sœur). Ce qui a un but donné par un être nécessaire n'en prend aucun. Motif allégué : si ma fin est fixée d'avance par lui, je n'en ai pas qui soit la mienne. **Si tu la nies**, une chose reçoit un but d'un être nécessaire et s'en propose un. Aucune contradiction : 𝔑, `Vise(g, c, c)`, `Adopte(c, c)`. Coût métaphysique : on affirme cet être ; il ne fige pas ce qu'il fait. **Accepter coûte aussi** : qu'un but soit donné n'empêche pas d'en prendre un autre, ni de prendre celui-là ; un enfant voulu en vue de quelque chose se propose des fins. Vraie si `¬G`. Camp : `¬G`, avec Eb_Ac et Tb_N, à part.

## La fin dernière

**Fde.** Une chose a une fin dernière. Motif allégué : une suite de « en vue de quoi » doit s'arrêter. **Si tu la nies**, toute suite de buts donnés tourne en rond ou continue, ou il n'y en a aucune. Aucune contradiction : ℭ, `Vise(a, c, c)` ; modèle 2. Coût épistémique : « et cela, en vue de quoi ? » n'a jamais de dernière réponse. **Accepter coûte aussi** : ce terme n'est lui-même là en vue de rien. Provenance : analogue de (b) pour les fins, non entraîné par elle. Camp : `G`, avec Fdn, à part.

**Fdn.** Toute fin dernière est un être nécessaire. Motif allégué : ce qui met fin à la question doit se suffire. **Si tu la nies**, une chose non nécessaire, ou absente, est une fin dernière. Aucune contradiction : ℭ, `Vise(a, c, a)`. Coût épistémique : dire pourquoi la suite s'arrête là. **Accepter coûte aussi** : ne pas avoir été produit en vue d'autre chose n'est pas exister par soi ; un être contingent sans but donné peut être la fin de ce qu'il fait. Camp : `G`, avec Fde, à part.

**Fdm.** Une chose contingente n'a pas de fin dernière. **Si tu la nies**, tout contingent en a une, ou il n'y en a aucun. Aucune contradiction : 𝔑, `Vise(g, c, g)` ; modèle 1. Coût métaphysique : tout contingent est visé, ou rien n'aurait pu ne pas être. **Accepter coûte aussi** : n'en pas voir n'est pas l'exclure. Camp : `¬G`, avec Fdt, à part.

**Fdt** (sœur). S'il existe un être nécessaire, toute chose contingente a une fin dernière. Motif allégué : si Dieu existe, tout est ordonné à lui. **Si tu la nies**, un être nécessaire existe, et une chose contingente n'est ordonnée à rien de dernier. Aucune contradiction : 𝔑. Coût métaphysique : cet être existe, et n'ordonne pas tout. **Accepter coûte aussi** : D2 n'en dit rien ; elle demande un dessein pour tout contingent. Vraie si `¬G`. Camp : `¬G`, avec Fdm, à part.

## Être tenu

Ces quatre formes sont Fnd, O_F, Dép et O_D de M5, dites de l'obligation, par le transport de L18 (b), dans `r`. M5 en a transporté la forme, non l'appui ; le moraliste écarte les quatre.

**Ov_e.** Tout ce qui est tenu l'est en vertu d'une chose qui existe. Motif allégué : pas d'obligation sans quelqu'un qui oblige. **Si tu la nies**, une chose est tenue sans que rien d'existant l'y oblige. Aucune contradiction : modèle 2, `Doit(a, a)`. Coût épistémique : dire d'où vient ce « tu dois ». **Accepter coûte aussi** : là où nul n'oblige, rien n'est dû. Camp : `G`, avec Eb_O et Ov_F, à part.

**Ov_F.** Rien n'est tenu en vertu d'une chose non nécessaire. Motif allégué : nul homme n'oblige par sa seule volonté. **Si tu la nies**, une chose non nécessaire oblige. Aucune contradiction : modèle 2, `Doit(a, a)`, `EnVertu(a, a)`. Coût métaphysique : cette chose existe, et ce qu'elle oblige aurait pu ne pas être dû ; c'est le cas ordinaire de la promesse. **Accepter coûte aussi** : nos promesses et nos lois n'obligent pas, même en partie. Camp : `G`, avec Eb_O et Ov_e, à part.

**Ov_d** (miroir). S'il existe un être nécessaire, tout ce qui est tenu l'est en vertu d'un tel être. Motif allégué : un Dieu serait l'auteur de toute loi. **Si tu la nies**, un être nécessaire existe et une chose est tenue sans lui. Aucune contradiction : modèle 1, `Doit(a, a)`. Coût métaphysique : cet être existe, et un devoir ne tient pas à lui. **Accepter coûte aussi** : ce qu'il ne demanderait pas ne serait pas dû. Vraie si `¬G`. Camp : `¬G`, avec Eb_O et Ov_0, à part.

**Ov_0** (miroir). Rien n'est tenu en vertu d'un être nécessaire. Motif allégué : être puissant, ou être cause, ne dit pas qu'on doive obéir. **Si tu la nies**, un être nécessaire oblige. Aucune contradiction : 𝔑, `Doit(c, c)`, `EnVertu(c, g)`. Coût métaphysique : on affirme cet être. **Accepter coûte aussi** : le motif montre que la puissance ne suffit pas, non que rien d'autre n'y suffise. Vraie si `¬G`. Camp : `¬G`, avec Eb_O et Ov_d, à part.

**Np.** Qui affirme est tenu d'en donner une preuve, ou de dire qu'il n'en a pas. Provenance : [moraliste](../../population/ph-moraliste.md), qui l'assume sans appui depuis M5 ([débat](../m5/debat.md)) ; **absente du registre à ce jour**. Lecture catégorique : tenu, qu'il examine ou non. **Si tu la nies**, quelqu'un affirme sans rien devoir. Aucune contradiction : modèle 2, `Affirme(a)`. Contradiction performative : non démontrée ; nier Np sans preuve est faire ce que Np interdit, non dire le contraire de ce qu'on fait. Coût épistémique : dire ce qu'on reproche à qui affirme n'importe quoi. **Accepter coûte aussi** : une obligation dont l'origine n'est pas sue ; avec Exa, Eb_O. Camp : **les deux**, à part, avec Exa et les prémisses de T92 (a) ou (b) ; aucun seule.

**Np_c.** Qui affirme et prend pour but d'examiner est tenu d'en donner une preuve, ou de dire qu'il n'en a pas. Np sous condition, forme intermédiaire que personne ne revendique. **Si tu la nies**, quelqu'un affirme en examinant, et ne doit rien. Aucune contradiction : modèle 2, `Affirme(a)`, `Examine(a)`. Coût épistémique : dire ce qui distingue alors un examen d'une suite d'avis. **Accepter coûte aussi** : c'est encore une obligation, pour qui examine. Entraînée par Np, non l'inverse (T92 (e)). Camp : **les deux**, à part, comme Np, avec Exa_c.

**Np_r.** Qui affirme sans preuve ni aveu n'a rien établi. Une règle : elle ne dit de personne qu'il soit tenu. Provenance : le [sceptique](../../population/ph-sceptique.md) l'accepte comme « règle de l'examen, de forme conditionnelle (« si l'on veut établir, alors on démontre » …) » et suspend que ce soit une norme qui oblige ; la lire comme Np_r est du formalisateur. **Si tu la nies**, on peut établir sans preuve : contradiction logique avec le sens d'« établi » (D15), qui la donne. Si l'on change ce sens, coût épistémique : « établi » ne dit plus rien. **Accepter coûte aussi** : rien de plus que D15 ; elle ne permet aucun reproche. Camp : aucun trouvé.

**Exa ; Exa_c.** Une chose affirme ; une chose affirme et prend pour but d'examiner. **Si tu les nies**, personne n'affirme, toi compris ; ou personne n'examine. Aucune contradiction : modèle 1, modèle 2. Contradiction performative si l'on affirme ce refus, et si cet acte est un cas d'`Affirme`, ce que rien n'inscrit (M7-11) ; sinon coût épistémique. **Accepter coûte aussi** : rien de trouvé, hors ce que Np en tire. Camp : **les deux**, à part, avec Np ou Np_c, et les prémisses de T92 (a) ou (b).

## Du but à la valeur et au devoir

**Bf.** La fin que vise ce qui est bon, si elle existe, est bonne. Motif allégué : le bon veut le bien. **Si tu la nies**, un être bon vise une chose qui n'est pas bonne. Aucune contradiction : 𝔑, `Vise(g, c, c)`, `Bon(g)` ; ℭ, `Vise(a, c, c)`, `Bon(a)`. Coût épistémique : dire ce que vaut une bonté qui ne passe pas à ce qu'elle vise. **Accepter coûte aussi** : il faut encore que ce qui vise soit bon ; et une bonne personne vise parfois mal. Camp : aucun trouvé.

**Ob_D.** Ce qui a un but donné est tenu de le faire exister. Motif allégué : on doit accomplir ce pour quoi l'on est fait. **Si tu la nies**, une chose a été faite en vue de quelque chose et n'y est pas tenue. Aucune contradiction : 𝔑, `Vise(g, c, c)` ; ℭ, `Vise(a, c, c)`. Coût épistémique : dire ce que le but donné change pour celui qui l'a. **Accepter coûte aussi** : qui a été fait en vue d'un mal est tenu à ce mal ; objection du [moraliste](../../population/ph-moraliste.md). Camp : **les deux**, à part, avec Eb_D et les prémisses de T92 (a) ou (b). Sœur : Ob_A.

**Ob_A** (sœur). Qui prend un but est tenu de le faire exister. Motif allégué : ce que je me propose m'engage. **Si tu la nies**, on se propose une fin sans y être tenu. Aucune contradiction : modèle 1, modèle 2, `Adopte(a, a)`. Coût épistémique : dire ce que se proposer un but change. **Accepter coûte aussi** : qui se propose un mal est tenu à ce mal ; et l'on ne pourrait plus renoncer. Camp : **les deux**, à part, avec Eb_A et les prémisses de T92 (a) ou (b).

## La parole

**Par_e.** Une chose fait savoir à une autre, ou à elle-même, ce en vue de quoi elle existe. Vraie ou fausse, la parole n'est pas jugée ici. **Si tu la nies**, rien n'a jamais été dit à personne sur son but. Aucune contradiction : modèle 1, modèle 2. Coût épistémique : dire ce que sont les paroles qu'on rapporte. **Accepter coûte aussi** : ce qui parle existe. Camp : `G`, avec Par_n, à part.

**Par_n.** Ce qui dit à une chose ce en vue de quoi elle existe est nécessaire. Motif allégué : seul l'auteur sait. **Si tu la nies**, un être non nécessaire l'a dit. Aucune contradiction : ℭ, `Dit(a, c, c)`. Coût métaphysique : cet être existe ; c'est le cas ordinaire, et la parole peut être fausse. **Accepter coûte aussi** : ce cas ordinaire est exclu, toute parole rapportée viendrait de Dieu. Camp : `G`, avec Par_e, à part.

**Par_s.** Une chose contingente, qui se propose un but, n'a reçu d'aucun être nécessaire une parole sur ce en vue de quoi elle existe. Motif allégué : beaucoup disent n'avoir rien entendu. **Si tu la nies**, toutes l'ont reçue, ou aucune chose contingente ne se propose rien. Aucune contradiction : 𝔑, `Adopte(c, c)`, `Dit(g, c, c)` ; modèle 1. Coût métaphysique dans le premier cas : un être nécessaire parle à toutes ; épistémique dans le second. **Accepter coûte aussi** : n'avoir rien entendu n'est pas n'avoir rien reçu. Camp : `¬G`, avec Par_d, à part.

**Par_d** (sœur). S'il existe un être nécessaire, toute chose contingente qui se propose un but a reçu de lui une telle parole. Motif allégué : un Dieu personnel et bon ne laisserait personne sans réponse. **Si tu la nies**, un être nécessaire existe et n'a rien dit à l'une d'elles. Aucune contradiction : 𝔑, `Adopte(c, c)`. Coût métaphysique : cet être existe, et se tait. **Accepter coûte aussi** : le motif suppose H3_K et H4_V, que `G` ne donne pas ; et un silence peut avoir une raison (M8). Vraie si `¬G`. Camp : `¬G`, avec Par_s, à part.
