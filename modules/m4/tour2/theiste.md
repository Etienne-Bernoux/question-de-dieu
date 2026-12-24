---
title: "Question de Dieu : M4, second tour, le théiste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, replique, theiste]
status: draft
updated: 2026-12-23
---

# M4, réplique du théiste

Répond au [débat](../debat.md) (verdicts provisoires), aux premiers tours du [nécessitariste](../tour1/necessitariste.md), du [naturaliste](../tour1/naturaliste.md), du [sceptique](../tour1/sceptique.md) et du [vérificateur](../tour1/verificateur.md).

Toutes les preuves de ce fichier sont faites à la main. Aucun script n'a été lancé. La partie 7 liste ce que le vérificateur doit refaire. Une remarque sans preuve est dite intuition.

Notation : `{…} / {…}` donne les domaines, `r` d'abord ; `x → y` : `x` est cause de l'existence de `y`. Modèles nommés : modèle 1 (`a` nécessaire, seul), modèle 2 (`{a} / ∅`, `□¬G`), 𝔑 (`{g, c} / {g}`, `g → c`), la chaîne (`{c0, c1, …} / ∅`, `c(n+1) → cn`). KC : « choisit une chose qu'il connaît ».

## 1. Réponse à la question de la section 7

**J'assume (b) et les choix successifs pour la route vers « personnel ». Je ne reviens pas à Tr.**

**Le contre-modèle tient.** `r` = `{p, q0, q1, …}`, avec `p → qn` et `q(n+1) → qn` pour tout `n` ; `s2` = `{p}` ; `s3` = `{p, q0, q1, …}`, avec `p → qn` seulement. Dans `r` seul, `Choisit(q(n+1), qn)` et `Connaît(q(n+1), qn)`.

- La limite 1 de D29 est satisfaite dans `r`. La limite 2 l'est par `s3`, où `q(n+1)` existe et n'est pas cause de `qn` : sans `s3`, les choix seraient interdits. D'où la situation ajoutée.
- `p` est nécessaire, les `qn` sont contingents (`s2`). Pr_c, Pc et Pn_i sont vraies. (b_fin) l'est aussi : `p → qn` relie chaque `qn` à `p` en un pas. (b) est fausse : la suite des `qn` ne finit pas.
- Ag est vraie. Or_KC l'est : tout ce qui a KC est un `q(n+1)`, dont la cause `q(n+2)` a KC. Tr∃_KC l'est pour la même raison.
- `p` ne choisit rien : GP_KC est fausse.

Le cas est plus fort que le débat ne le dit : Uniq, Conn, H2_d, H2_s et H2_u y sont vraies aussi. Parmi mes prémisses, seule (b) exclut ce modèle.

**Pourquoi (b), et non Tr.** (b) et les choix successifs sont déjà dans ma route vers `G` (L7) : la réponse n'ajoute aucune prémisse. Avec Tr_KC, (b_fin) suffirait, sans choix, mais il faudrait que *toute* cause d'un être qui choisit en connaissant fasse de même. C'est le coût métaphysique que j'ai refusé au premier tour, et rien ne l'a allégé.

**Ce que cette réponse me coûte.**

1. Pour `G` seul, je peux me replier sur (b_fin), sans les choix. Pour « personnel », non. Mon repli de M3 ne couvre donc que la moitié de ma thèse.
2. (b) porte maintenant aussi une part de « personnel ». Qui la refuse m'ôte GP_KC, même s'il m'accorde un être nécessaire et (b_fin).
3. Les choix successifs sont indispensables à la montée par Or. Preuve : si le principe échoue pour un ensemble `X` et une relation `R` (chaque terme a un successeur, aucune suite infinie de successeurs), soit `r` = `X ∪ {p}`, `y → x`, `Choisit(y, x)` et `Connaît(y, x)` quand `R(x, y)`, et `p → x` pour tout `x` de `X` ; `s2` = `{p}` ; `s3` = `X ∪ {p}`, `p` seule cause. Aucune suite de dépendances ne se prolonge sans fin, donc (b) est vraie. Ag, Or_KC, Pr_c, Pc et Pn_i le sont. GP_KC est fausse. Ma prémisse entraîne donc le principe, sous les autres.
4. Une forme plus courte existe : « ce qui a KC est relié, par une suite finie de zéro pas ou plus, à une chose sans cause qui a KC ». Elle se passe de (b) et des choix. Je ne la prends pas : elle pose l'arrivée de la montée au lieu de la démontrer.

**Aveu.** Mes scripts du premier tour ne parcouraient que des modèles finis, où (b) se réduit à l'absence de cycle. Ils ne pouvaient pas voir ce cas. O2 aurait dû le dire.

## 2. Verdicts relus

### Contestés

**Th-13 (la position qu'on me prête), dit FONDÉE : à rejeter.** C'est mon objection, et elle ne montre aucun défaut du brouillon.

- La ligne 20 des [prémisses](../premisses.md) porte « pour le théiste ; de même », et « de même » renvoie à « il ne l'a pas prise à son compte ». Je demandais d'écrire ce qui l'était déjà.
- T59 dit « H2_d ou H2_s » : c'est vrai de qui tient H2_s. « Une prémisse de T49, une de T53 » est générique, non faux.
- Le reste déclare une position. Il a sa place en P-20, comme mise à jour, non comme correction d'une faute.

**Th-5 (« directe »), dit FONDÉE : partiellement.** D31 écrit « directement ou par intermédiaires », par contraste avec D28 et D29, et la preuve de T51 (b) lit déjà « cause » comme directe. Le mot manque, le sens n'est pas équivoque. P-7 reste utile, à titre de précision.

**Th-11 et Né-4, FONDÉES : bien fondées, mais la mention n'est portée que d'un côté.** P-15 marque Kdep, Cdep et Fdep « équivaut à sa conclusion ». Or sous les mêmes Pr_c, Pc partout et Pn_i, `¬`Kdep équivaut à GP_K : c'est la même équivalence, niée des deux côtés. Un sens est celui de Né-4 ; pour l'autre, un être nécessaire qui connaît n'a pas de cause. La route ajoutée en P-13 à mon avantage doit donc porter la même mention. De même pour `¬`Cdep et `¬`Fdep. Cela me dessert.

**Section 1.L, dernière ligne : « une lecture H3_L : aucun camp ». Fausse sur a737f43.** Trois lectures, plus KC, servent `¬G`, avec des prémisses inscrites à ce commit et munies d'un refus.

- *H3_C, H3_F, H3_KV ou H3_KC, avec Nht et Préc_f, donne `□¬G`.* Un être nécessaire qui choisit ou vise est cause directe d'au moins une chose, son effet ou le premier intermédiaire ; Préc_f le met dans le temps, Nht hors du temps. Modèle commun : modèle 2. Témoins, `G` vrai : sans H3, modèle 1, `a` hors du temps ; sans Nht, 𝔑, `g` à l'instant 0, `c` à l'instant 1, `g` choisissant, connaissant et visant `c` ; sans Préc_f, 𝔑, `g` hors du temps, `c` dans le temps, mêmes extensions.
- *H3_C, H3_KC : avec Nec et Pn_i, `□¬G`.* C'est T54 (g) proposée, prise à l'envers. Modèle commun : `{x0, x1, …}` dans les deux situations, `x(n+1) → xn` partout. Témoins : sans H3_C, modèle 1 à deux situations égales ; sans Nec, 𝔑 avec `Choisit(g, c)` ; sans Pn_i, `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` dans `r` seul (pour KC, `Connaît(g, w)` aussi).

Ces routes manquent à la table H, et visent la thèse que je défends. Ma réponse : j'écarte Préc_f, je suspends Nht, je nie Nec. La ligne juste est : « H3_K : aucun camp trouvé ; H3_C, H3_F, H3_KV : sert `¬G` ». Conséquence pour M4-9 (b) : admettre une de ces lectures n'est pas neutre.

**Remarque de la section 1.A (« aucune des deux routes n'atteint un fondement ») : exacte, mais trop courte.** Avec Nec, il n'y a pas de contingent. Avec Nht et Préc_f, l'être nécessaire est sans effet. Une troisième route sans mot nouveau, elle, atteint un fondement : `G` et Cnst (T54 (c)). Modèle : `{g, w, c} / {g, w}`, `g → w` dans les deux situations, `w → c` dans `r`. Cnst, H2_s, un contingent et GI_C y sont vraies, et `g` est cause de `c` par intermédiaire. Un fondement « non personnel » au sens du choix s'obtient donc sans mot nouveau. Cela me dessert ; je nie Cnst.

### Cherché, sans rien trouver à rejeter

Le synthétiseur n'a rejeté aucune objection en entier. J'ai relu celles des autres avec cette question. Je n'en trouve pas qui doive tomber entière. J'ai refait en particulier Né-3, Né-4, Né-6, Né-7, Na-1, Na-5, Na-6, Sc-1, Sc-3, Sc-11 et Sc-16 : aucun pas fautif trouvé. Le seul rejet que je demande est le mien (Th-13).

### Acceptés, avec ce qu'ils me coûtent

| Verdict | Ce que je retire ou concède |
|---|---|
| Th-1 | La route tient. J'avais imputé TP à l'utilisateur : c'est faux, la phrase est hors guillemets au journal (l. 53). Sc-2 a raison |
| Th-7 | Je garde le renommage « exercée partout » et j'abandonne mon argument tiré de D11 : Pers_L est un mot défini, D11 ne s'y applique pas clairement |
| Th-8, P-17 | La route vers `¬G` par « exercée partout » et (c′_tot) me dessert ; je n'affirme que « au moins une fois » |
| Th-12 | Prov ne sert `G` qu'avec E1 |
| Sc-8 | T53 (b) quitte la ligne `G`. **Même règle pour ma route KC** : Ag et Or_KC y sont superflues pour `G`, elle ne compte pas comme route vers `G` |
| Sc-17 | Je retire deux motifs de mon premier tour : « sans exemple connu » (contre Pt) et « contraire au cas ordinaire » (contre PdT). J'écarte l'une et l'autre sans raison à l'appui : coût épistémique |
| Né-9, Na-12, Sc-13 | « Au moins une fois » allège ma thèse et charge celle du nécessitariste. Je l'assume parce que ma route donne plus : le choix a lieu dans `r` |
| Sc-15 | L'acte d'examiner n'établit pas Sav ; je n'emploie pas Sav |
| Né-12, Na-4 | « Exactement autant » tombe. T52 mesure en partie la pauvreté de D29 à D31 : il ne me donne aucun appui, et n'en ôte aucun |

Les autres verdicts sont acceptés sans réserve, partiels compris (Né-11, Na-1, Sc-5, Sc-9).

## 3. Objections des autres, et contradictions entre membres

**Objections à ma position.**

- *Nécessitariste, Kdep et Cdep.* Je les nie toutes deux. Coût métaphysique : une connaissance et un choix que rien ne produit. Lui comme moi tenons, sous Pr_c, Pc et Pn_i, un énoncé qui vaut sa conclusion : aucun de nous n'a d'appui indépendant à montrer ici. C'est un désaccord de points de départ, et je ne prétends pas l'avoir réduit.
- *Naturaliste, prémisse vers `G` par le contingent pris comme une chose (Na-1).* Sous la définition corrigée en P-6, elle ne tombe pas entièrement : voir partie 4, P-6. Je ne la prends pas.
- *Sceptique, « on est personnel ici par ce qu'on fait ailleurs ».* Juste pour GP_KC seule. Ma conclusion est plus forte : l'être nécessaire choisit dans `r`. Je demande que T53 le dise.
- *Sceptique, le choix comme fait sans comment.* Concédé (T30) : rien ne dit pourquoi l'être nécessaire choisit ceci et non cela. « Il choisit » nomme la variation, il ne l'explique pas.

**Une conséquence que je n'avais pas écrite.** Ag et Pn_i donnent un contingent dans `r`. Preuve : soit `x` qui choisit `y` dans `r`. `y` existe (FE) et dépend de `x`. Si `y` était inévitable, il dépendrait de `x` dans toute situation (Pn_i), donc `x` en serait cause partout (T12 (e)), contre la limite 2. Ma route m'engage donc à « un contingent existe » et à la fausseté de Nec. Sa conclusion, un être nécessaire qui choisit, m'engage encore à la fausseté de Cnst (D29, limites 1 et 2). Je le tenais déjà ; c'est maintenant une dette, non une option.

**Contradictions de la section 3 du débat.**

| N° | Ma position |
|---|---|
| 1, situation à une chose | Je n'y tiens plus. Rien n'en dépend, et une chose sans partie n'est pas un tout (D35). « Non » me va, les modèles de T57 étant donnés avec parties |
| 2, « unique » | **Révision.** Mot nu « un seul » : Un (exactement un). « Au plus un » : Uniq. Le naturaliste a raison : dire « un seul » d'un cas vide trompe. Je tiens Uniq et `G`, donc Un |
| 3, M4-7 | **Révision.** Je passe à (c), avec les mentions de P-25 |
| 4, M4-2 | (a), avec un argument de plus contre (b) (partie 5) |
| 5, « par hasard » | Les contingents seulement (M4-11 (a)) |
| 6, KV et KC | KV dans une même situation ; KC à côté, pour ce que je tiens |
| 7, statut des limites | Ni tout l'un ni tout l'autre (partie 5, M4-10) |
| 8, limite 1 et dessein | Je la garde pour la cause, non pour l'existence de celui qui vise (partie 5) |
| 9, E1 | E1 est requise : sans elle, un domaine vide rend tout vrai |
| 10, D11 | Argument abandonné, renommage gardé |
| 11, V | D'accord : contradiction apparente. V sort de D32 |

## 4. Corrections P-1 à P-28

Acceptées telles quelles : P-2 à P-5, P-7, P-10, P-14, P-17, P-18, P-21, P-23 à P-28. Les autres, au mot près.

**P-1, index.** « Aucun énoncé sans mot nouveau ne mène à « personnel » ; deux conjonctions mènent à « non personnel » » compte mal : T54 (c) en est une troisième, déjà au brouillon. Fixer un nombre refait la faute relevée. Texte proposé :

> « Aucun ensemble d'énoncés sans mot nouveau qui a un modèle ne mène à « personnel » (T52 (b)). Certains mènent à « non personnel », au sens du choix ou de la fin : trois routes écrites, T54 (c), (g) et (h) ; d'autres sont possibles. »

La conclusion de la section 8 du débat est à accorder.

**P-6, à compléter.** Avec la définition corrigée, une route vers `G` demeure, plus chère que celle de Na-1. *« `k`, tout dont les parties sont tous les autres contingents, existe dans `r` », Ptc et Pr_c dans `r`, Pc partout, Pn_i et (b_L4) donnent `G`.* Preuve : si `k` est contingent, il a une cause `u` (Pr_c), qui existe (Pc), distincte de `k` (D4), et qui n'est pas une de ses parties (Ptc) ; `u` n'est donc pas contingente. Sinon `k` est inévitable. Dans les deux cas un inévitable existe ; L4 conclut.

- Modèle commun : `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c`.
- Témoins, `G` faux. Sans `k` : la chaîne. Sans Ptc : `{k, c1, c2, …} / ∅`, `c(n+1) → cn`, `c1 → k`. Sans Pr_c : `{k, c} / ∅`, sans cause. Sans Pc : `{k, c} / ∅`, `u → k`, `u → c`, `u` n'existant dans aucune situation. Sans Pn_i : `{z, u, k, c} / {z, u}`, dans `r` `z → u`, `u → k`, `u → c`, dans `s2` `u → z`. Sans (b_L4) : `{z0, z1, …, k, c} / {z0, z1, …}`, `z(n+1) → zn` partout, `z0 → k`, `z0 → c`.

Elle sert `G` sans (b) sur les contingents ni choix successifs. Je l'inscris parce qu'elle manque, et **je ne la prends pas** : elle demande que le contingent forme une chose, ce que le journal refuse pour un ensemble (Q9), et Ptc. Aucun miroir trouvé où `k` serve `¬G` : à chercher.

**P-8.** « Prov entraîne Pr_c » : à portée égale. Prov lue dans `r` ne donne Pr_c que dans `r`. Cela suffit à L7.

**P-9.** T53 (a) et (d) donnent elles aussi leur conclusion dans `r`, le contingent y étant pris. Écrire : « les quatre donnent la conclusion dans `r` ».

**P-11, (c).** Il manque une condition : `Q` ne doit être vraie, dans une situation, que de choses qui y existent. Sans elle : modèle 1, `Q` vraie d'un `u` hors de tout domaine ; « ce qui a `Q` a une cause » est fausse, et aucun être nécessaire n'a `Q`. Les limites de D29 à D31 la remplissent pour K, C et F. Ajouter à (a) : « avec Or_Q, les choix successifs sont indispensables » (partie 1, point 3). La phrase sur (b_fin) est exacte.

**P-12 et P-16 ne s'accordent pas.** P-12 fait écrire ChV « dans `r` » ; P-16 dit que, sous GI_C, ChV équivaut à Cnst. Avec la forme restreinte, c'est faux : `{g} / {g, c}`, `g → c` dans `s2`, personne ne choisit. GI_C et ChV dans `r` sont vraies, Cnst est fausse. Écrire en P-16 : « sous sa forme « dans toute situation » ».

**P-13.** Ajouter à la route par `¬`Kdep : « `¬`Kdep équivaut à GP_K sous Pr_c, Pc partout et Pn_i ». Ajouter à la route par ChT : « ChT est vraie si `¬G` ».

**P-15.** Nommer ma vraie prémisse, non Or_K : « avec Ag et Uniq, sous les prémisses de L7, Or_KC équivaut à « l'être nécessaire choisit dans `r` une chose qu'il y connaît » ». Un sens : Or_KC, (b) et les choix mènent à une chose sans cause qui a KC, nécessaire, donc l'unique. L'autre : toute chose qui a une cause est reliée par L7 à un être nécessaire, donc à l'unique, qui a KC. Mention à ma charge.

**P-19.** « Entraînée par `¬G` » : ajouter ChT, ChV, Cnst et Uniq_max. Ajouter les routes par H3 de la partie 2 à la ligne `□¬G`.

**P-20.** Texte exact pour moi : « `G`, Uniq, H2_s, H3_KC ; il doit les prémisses de L7, (b) et choix successifs compris, sans repli sur (b_fin) pour H3_KC, Conn dans `r`, Ag et Or_KC ».

**P-22.** « N » est à revoir si M4-2 (b) est choisie : voir ci-dessous.

## 5. Décisions M4-1 à M4-12

Camp au sens (r). « Utilisateur » : la décision lui revient, je donne un avis. Je ne lui prête que les mots du journal.

| N° | Mon option | Camp de chaque option | Motif et coût |
|---|---|---|---|
| M4-1 | (a′) | Aucune option ne sert un camp : ce sont des sens | **Utilisateur.** « Avec d'autres axiomes » (l. 27) n'en choisit aucun. (b), KV seule, me chargerait moins que KC mais fondrait ce que je veux distinguer. (d) reste ouverte à lui seul |
| M4-2 | (a) | (a), (c) : aucun trouvé. **(b) sert `¬G`** avec H3_C, H3_F ou H3_KC, si M4-10 garde les limites dans le sens du mot : preuve plus bas | **Utilisateur** pour la clause à D18 et au §1. Coût de (a) : aucune observation n'établit jamais que quelqu'un connaît ou choisit ; Ag reste sans épreuve |
| M4-3 | (a), les trois portées nommées | Aucun ; (b) ouvre une route vers `¬G` avec H3_C, Pn_i et (c′_tot) | (a) m'allège : je le dis, et j'établis « dans `r` » |
| M4-4 | (a) | (a) aucun ; (b) contient `G` | (b) me ferait démontrer `G` par définition : je la refuse, contre moi |
| M4-5 | (c) ; mot nu : Un | Aucun ; Uniq est vraie si `¬G` | « un seul être appelé Dieu » (l. 53) penche vers Un. Jamais Uniq_max sous le mot nu |
| M4-6 | (a) ; situation à une chose : non | (a) aucun. (b) et (c) : non examiné ici | (b) et (c) logent une thèse réfutable dans une définition. Un monde-chose sans partie ne serait pas un tout (D35) |
| M4-7 | (c), « route démontrée vers », avec les mentions | Aucun ; (b) rouvre M3-8 | Règle 2 : aucun mot de plus. Le sceptique a raison |
| M4-8 | (a), limitée à la cause | (a) aucun par elle-même ; avec Prov, elle aide `G`. (a″) : de même, à découvert. (b) : aucun trouvé | « Le pourquoi c'est le dessein, pas la raison » (l. 140) ne dit pas si un dessein peut n'être celui de personne. **Utilisateur** s'il veut le dire |
| M4-9 | (a) | (a) aucun. (b) : table 1.L corrigée en partie 2 | **Utilisateur.** Je ne demande aucun axiome, pas même Ag ou Or_KC |
| M4-10 | mixte, plus bas | (a) allège les routes des deux côtés ; (b) les charge des deux côtés | **Utilisateur** |
| M4-11 | (a) | Aucun | Le plus proche de « ce qui ne veut pas dire sans cause » (l. 140, hors guillemets) |
| M4-12 | aucune demande ; la phrase penche vers (b) | Aucun. Reg donne Uniq avec TP, ou avec PdT ; elle est vraie si `¬G` | **Utilisateur.** Sa phrase admet des êtres nécessaires qui dépendent d'autres (l. 53) ; la suivante réserve « nécessaire » (l. 54). Sous (b) et TP, le tout a une cause : il ne serait pas Dieu au sens de D1. Je n'emploie aucun regroupement |

**M4-2, option (b) : elle n'est pas sans camp.** Supposons `Choisit(g, c)` vrai dans `s`, `g` et `c` distincts. Sous cette option, `{Choisit(g, c)}` peut être une base. Avec la limite 1, elle démontre `E(g)`. Elle est minimale, n'use pas de la seule identité, et porte sur `c`. Par le pont de D18, l'existence de `g` a donc sa raison en `c` ; par D19, `g` dépend de `c` ; par D2, `g` n'est pas nécessaire. Il en va de même de `{Connaît(g, c)}` et de `{Vise(g, c, z)}`.

- H3_C donne alors `□¬G` à elle seule. Modèle commun : modèle 2. Sans l'option, 𝔑 avec `Choisit(g, c)` vérifie H3_C et `G`. Sans H3_C, modèle 1.
- « Un être nécessaire ne connaît rien d'autre que lui » deviendrait vrai par le vocabulaire : contrainte 9.
- Qui choisit dépendrait de ce qu'il choisit, et réciproquement : tout choix ferait un cycle de dépendance, contre l'hypothèse (b).

Le débat avait vu que `E(c)` recevrait une raison sans cause (Sc-6). Le cas de `E(g)` est pire, puisqu'il tranche. L'argument suppose la limite 1 dans la définition ; si M4-10 en fait une hypothèse, elle n'est plus une partie admise d'une base, et il tombe. L'option (c) y échappe si les bases restent fermées. Mais le critère d'enregistrement demandé au naturaliste manque encore.

**M4-10, position mixte.** Deux textes admis s'opposent ; ils ne portent pas sur la même chose.

- Une limite qui redit la lecture du mot est un sens, comme « d'autre chose » (l. 110) : « `x` produit `y` » dans D29 et D31, donc la cause ; « autre que `x` » dans D35.
- Une limite qui pose qu'une chose existe a la forme de FE, que la règle de tri range parmi les axiomes (l. 91) : « `x` existe » en D29 et D31, « `x` et `y` existent » en D30 et D35. Pour qui choisit ou vise, « `x` existe » est même un cas de **Pc**, qui est une hypothèse du registre. La loger dans une définition donne à mon camp, sans le dire, un morceau de Pc.
- La limite 2 de D29 pose une autre situation possible. Je la crois du sens de « choisir », mais je ne peux pas le démontrer : intuition.

Je demande donc : la clause de cause dans la définition, les clauses d'existence en hypothèses avec refus, la limite 2 au choix de l'utilisateur. Effet, à signaler : l'option (b) entière remettrait un mot nouveau dans les prémisses des routes T54 (c), (g) et (h), ce qui m'arrange un peu ; elle allongerait aussi les miennes. S'il préfère (a) entière, je l'accepte, avec la mention « contient un cas de Pc ».

**Son acte d'examiner est-il un cas de `Connaît`, ou de `Choisit` ?** À lui seul de le dire. S'il répond oui pour les deux, sur un même objet, Ag ne serait plus pour lui sans appui. Je ne le compte pas.

**Restes de M3.** P-28 acceptée. n12 : je retire HT0, coût métaphysique (une chose existe sans être présente à aucun instant). « Aucun coût propre » est faux aux lignes 115 et 124 de ma fiche. Les trois candidats sont acceptés.

## 6. Position finale

**Thèse** : `G`, Uniq, H2_s, H3_KC. Il y a exactement un être nécessaire, tout contingent y est relié, et il choisit dans `r` une chose qu'il y connaît. Aucune n'est établie.

**Route** : Ag, Or_KC, Pr_c, Pc partout, (b), choix successifs, Pn_i donnent GP_KC dans `r`, donc `G`. Conn dans `r` donne Uniq. Les deux donnent H3_KC. (b) donne H2_s (T29 (b)), avec les prémisses de L7.

| Prémisse | Coût (contrainte 3) | Sert à |
|---|---|---|
| Pr_c | métaphysique, le plus lourd pour `G` | `G`, H2_s, KC |
| (b) | métaphysique | les mêmes ; **plus de repli sur (b_fin) pour KC** |
| Choix successifs | épistémique ; indispensables à la montée par Or | les mêmes |
| Pc partout, Pn_i | épistémique : énoncés sur toutes les situations, qui ne se constatent pas | les mêmes |
| Ag | épistémique : ni observée, ni appuyée ; entraîne un contingent, avec Pn_i | KC |
| **Or_KC** | **métaphysique, le plus lourd de tous** : sous le reste, avec Uniq, elle vaut ma conclusion | KC |
| Conn dans `r` | métaphysique ; sous L7, elle vaut Uniq | Uniq |

Aucune contradiction n'est démontrée entre ces prémisses : 𝔑 avec `Choisit(g, c)` et `Connaît(g, c)` les vérifie toutes. Coût existentiel : aucun établi ; je n'en invoque aucun à mon avantage.

**Ce que je refuse**, et son prix : Kdep, Cdep, Cnst, Nec et Sép niées (métaphysique) ; Mo, Pt, Préc_f et Has écartées, Nht, TP, F et Prov suspendues (épistémique : je ne peux dire ni que le monde pris comme une chose a une cause, ni que l'être nécessaire a une fin).

**Ce que je retire** : Th-13 ; l'imputation de TP à l'utilisateur ; l'argument par D11 ; deux appels au cas ordinaire ; l'usage de Or_KC avec (b_fin) ; l'idée que ma route KC serait une route de plus vers `G` ; M4-7 (a) ; « unique » lu Uniq.

**Ce que je concède au camp opposé.**

1. Rien dans M0 à M3 ne rapproche `G` de « personnel ». Des énoncés sans mot nouveau, Cnst par exemple, mènent à un fondement qui ne choisit pas. L'inverse n'existe pas.
2. Mes deux prémisses propres à M4, Or_KC et Conn, valent leurs conclusions sous les autres. Elles disent ce que je crois ; elles ne le fondent pas. Kdep et Cdep sont dans le même cas.
3. H3_C sert `¬G` avec des prémisses déjà inscrites. Tenir « personnel » m'expose plus que tenir `G` seul.
4. Qui m'accorde `G` et refuse Or_KC ne se contredit pas : `G` avec un être nécessaire qui ne choisit rien a un modèle (modèle 1).

## 7. À refaire par le vérificateur

Toutes à la main ici. Les modèles finis peuvent être scriptés, non les infinis.

1. Contre-modèle de Or_KC avec (b_fin), situation `s3` comprise, et les vérités ajoutées : Uniq, Conn, H2_d, H2_s, H2_u (infini).
2. Choix successifs indispensables à la montée par Or (infini).
3. `¬`Kdep équivaut à GP_K sous Pr_c, Pc partout, Pn_i ; de même pour C et F.
4. Or_KC équivaut à sa conclusion sous L7, Ag et Uniq.
5. H3_C, H3_F, H3_KV, H3_KC avec Nht et Préc_f ; H3_C et H3_KC avec Nec et Pn_i : preuves, témoins, et présence des prémisses au commit a737f43.
6. `{g, w, c} / {g, w}` : Cnst, H2_s, GI_C et un fondement.
7. Contre-modèles de P-11 (c) et de P-12 contre P-16.
8. Route par `k` : modèle commun, six témoins, miroir à chercher.
9. M4-2 (b) : `{Choisit(g, c)}` comme base de `E(g)`, contre le texte de D18 et D19.
10. Ag et Pn_i donnent un contingent dans `r`.
