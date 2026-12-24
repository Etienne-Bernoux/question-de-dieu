---
title: "Question de Dieu : M3, premier tour, le naturaliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, objections]
status: draft
updated: 2026-12-23
---

# Premier tour à l'aveugle : le naturaliste

Sauf mention, les preuves sont des dérivations ou des contre-modèles écrits ici, sans contrôle mécanique. Seule l'objection 3 a été contrôlée par un script borné, non versé au dépôt et à refaire par le vérificateur. Les lignes citées sont celles des fichiers du brouillon.

## 1. Objections

### Objection 1. Sous D8 (a), un changement observé se retire de lui-même

- **Cible** : D22, complément de D8, option (a) ([définitions](../definitions.md)) ; décision 2 de l'[index](../index.md), ligne 68.
- **Type** : coût omis, asymétrie.
- **Énoncé** : le brouillon n'impute qu'à D8 (b) l'obligation de « dater chaque énoncé ». D8 (a) l'impose aussi, dès qu'une chose change de propriété.
- **Preuve** (dérivation). Au §1, l'extension d'une propriété est fixée une fois par situation. D8 (a) garde une seule situation pour tous les instants. Soit un enregistrement `F(a)` fait à l'instant 0, et un enregistrement `¬F(a)` fait à l'instant 1, `a` ayant changé, chacun reproduit par un autre observateur.
  1. `F(a)` et `¬F(a)` se contredisent avec le seul socle (A2) : ils relèvent de la clause (2) d'AO.
  2. Les deux sont reproduits : les deux sont retirés.
  3. Le raisonnement vaut pour toute propriété et tout changement reproduit. Aucun changement de propriété n'est donc admissible comme observation, alors que rien n'y est mal observé.

  D23 ne répare pas : ses relations datent la présence des choses, non leurs propriétés. On peut faire de chaque état une chose (« la chaleur de `a` ») et la dater par `Avec` ; c'est ajouter des choses pour garder une notation.
- **Proposition** : écrire ce coût sous D8 (a), et dater les propriétés observées par un prédicat à deux places, `F(a, e)`, « `a` est F quand l'enregistrement `e` est présent ». La clause (2) d'AO ne trouve alors une contradiction qu'entre `F(a, e)` et `¬F(a, e)`. À faire en M3 : l'index (ligne 48) renvoie la variation à M4 et M8 pour le seul être nécessaire, alors que toute observation est touchée.

### Objection 2. « Hors du temps », dans D8 (a), ne pose aucune condition

- **Cible** : D22 et D8 (a) ; T38 (b), [résultats](../resultats.md), ligne 201.
- **Type** : définition qui tranche par le vocabulaire (circularité), charge de la preuve.
- **Énoncé** : D8 (a) dit ce qui existe par « hors du temps », que D22 définit par « existe ». La seconde moitié de la clause est vide, et T38 (b) l'emploie comme si elle disait quelque chose.
- **Preuve** (dérivation). Soit `D` le domaine de `s` et `P` l'ensemble des choses présentes à un instant de `s`, `P` inclus dans `D`. Par D22, les choses hors du temps sont `D` moins `P`. D8 (a) dit donc `D = P ∪ (D moins P)`, ce qui est vrai de tout `D` contenant `P`. Seule compte la première moitié, « présent, donc existant », qui est déjà une condition du modèle daté. « `¬E(a)` dit : `a` n'est présent à aucun instant et n'est pas hors du temps » se réduit à « `¬E(a)` dit `¬E(a)` ».

  Conséquence pour ma thèse 1 : que `a` soit absent à tout instant ne donne jamais `¬E(a)`. Il reste toujours à exclure que `a` existe hors du temps, ce qu'aucune observation datée ne fait. L'énoncé `¬E(a)` reste atomique nié, donc observable selon la lettre de D18, alors que son contenu dépasse ce qu'un enregistrement daté atteint. Ce dernier point est une intuition, non une preuve : la même difficulté existait avant M3 pour les lieux.
- **Proposition** : une seule clause, « être présent à un instant de `s`, quel qu'il soit, suffit pour exister dans `s` ; ce n'est pas requis ». Ajouter : « qu'une chose existe hors du temps est une thèse, à la charge de qui l'affirme (contrainte 7) ». Dire en T38 (b) que l'absence datée s'écrit `¬Avec(a, e)`, et que passer de là à `¬E(a)` demande l'hypothèse que `a` serait dans le temps.

### Objection 3. Route omise, et son miroir : un premier instant occupé suffit

- **Cible** : T36 (d) et T37 (f), [résultats](../resultats.md) ; tableau des camps, [hypothèses](../hypotheses.md), où MC_p ne figure pas ; décision 4 (d).
- **Type** : asymétrie, coût omis. La première moitié **sert `G`**, donc dessert ma position ; je la signale.
- **Énoncé** : Préc_f et MC_p dans `r` donnent, sans (b), sans délai minimal, sans Com et sans choix successifs, une chose qui a commencé au sens (1) et n'a pas de cause dans `r`. Pr_c en fait un inévitable, Pr_i un contingent. Le brouillon n'écrit que le cas où Com_1 s'y ajoute.
- **Preuve** (dérivation).
  1. Par MC_p, soit `t0` un instant où `x` est présent, et avant lequel rien ne l'est. `x` a commencé au sens (1).
  2. Si `y` était cause de l'existence de `x` dans `r`, Préc_f placerait `y` à un instant avant `t0` : contre MC_p. `x` n'a donc pas de cause dans `r`.
  3. Avec Pr_c dans `r`, `x` n'est pas contingent : il est inévitable (D20).
  4. Avec de plus Pc dans toute situation et Pn_i, une cause de `x` dans une situation `s` y existerait et serait cause de `x` dans `r`, contre l'étape 2. `x` ne dépend de rien dans aucune situation : `G`.
  5. Miroir. Avec Pr_i au lieu de Pr_c, `x` est contingent : un fait brut (D6), daté du premier instant occupé. Pr_i donnait déjà `□¬G` à elle seule ; elle donne ici, de plus, un fait brut qui existe.

  Aucune prémisse n'est de trop :
  - sans Pr_c : `r` de domaine {`a`}, `a` présent à 0, sans cause ; `s2` vide. Aucun inévitable ;
  - Préc au lieu de Préc_f, même avec Pc : `a` présent à 0, causé par `w1` ; `w1` et `w2` hors du temps, chacun cause de l'autre ; `s2` vide. Pr_c est vraie, aucun inévitable ;
  - MC_d au lieu de MC_p : le modèle des instants `1/n` (T36 (b)). Préc_f, Pr_c, Pc et MC_d y sont vraies, aucun inévitable ;
  - sans Pn_i : `r` de domaine {`a`}, `a` présent à 0, sans cause ; `s2` de domaine {`a`, `b`}, `b` cause de `a`. `a` est inévitable, et `G` ne suit pas de lui : `G` est faux.

  Contrôle borné : deux situations, trois objets et deux instants au plus, trois causes au plus par situation. Aucun contre-exemple à l'étape 3 (11 718 cas où les prémisses sont vraies) ni à l'étape 4 (820 cas). Les mutants sans Pr_c, avec Préc au lieu de Préc_f, et sans Pn_i ont chacun des contre-exemples.
- **Proposition** : ajouter T37 (g) avec ses deux moitiés. Inscrire MC_p au tableau des camps : « sert `G` avec Préc_f, Pr_c, Pc, Pn_i ». Écrire à la décision 4 que (d) n'est pas neutre une fois Préc_f et Pr_c posées. Noter que, sous Pc et « toute chose qui existe est dans le temps », Préc suffit à la place de Préc_f.

### Objection 4. `Avant`, tel que D23 le définit, ne s'enregistre pas

- **Cible** : D23 et D24, [définitions](../definitions.md) ; T35 ; T38 (c).
- **Type** : équivoque, prémisse glissée.
- **Énoncé** : D23 fait de `Avant` à la fois un prédicat du langage objet, donc observable, et un terme défini par un universel sur les instants, donc non observable selon D18.
- **Preuve** (dérivation). D18 : le prédicat d'un énoncé atomique est l'existence, l'identité, la cause ou une propriété dont le modèle stipule l'extension ; un terme défini se remplace par sa définition. D23 fixe l'extension d'`Avant` à partir de la présence : le modèle ne la stipule pas. Remplacé, `Avant(a, b)` dit : « chaque instant de `a` précède chaque instant de `b` », un universel, qu'une observation ne contient pas (§4). La preuve de T35 le constate elle-même (ligne 114) : `Avant`, `¬Avec` et `¬Dur_q` « disent quelque chose de toutes les présences ». Admettre l'extension du §1, comme D23 le demande, ne suffit pas tant que la définition reste.
- **Proposition** : le modèle stipule `Avant`, `Avec` et `Dur_q` ; les clauses de D23 et D24 deviennent des conditions qui les lient à la présence, avec leur paragraphe de refus. À défaut, dire que `Avant` est une hypothèse. Pc_m se réfute d'ailleurs sans `Avant` : `Cause(a, b)`, `Avec(a, c)`, `Avec(b, e)` et `¬Avec(a, e)`. Si `e` n'est présent qu'à un instant, `¬Avec(a, e)` se constate à cet instant et ne dit rien des autres.

### Objection 5. Les données mesurées sont exclues pour un motif qui n'exclut pas

- **Cible** : [index](../index.md), ligne 51 (« aucun, faute de source au dépôt ») ; [résultats](../resultats.md), ligne 122.
- **Type** : charge de la preuve, coût omis.
- **Énoncé** : la contrainte 8 compte les observations parmi les trois points de départ. L'absence de source au dépôt justifie de ne pas employer une donnée aujourd'hui. Elle ne justifie pas d'écrire qu'aucun module ne la traitera.
- **Preuve** (dérivation). La contrainte 1 demande une source publiée ; elle est remplie dès qu'une source est fournie. Le motif est donc une lacune du dépôt, non une propriété de l'objet. T35 montre en outre que la donnée aurait un effet : elle établirait, sous réserve, une borne inférieure de la durée du passé.

  Conditions pour qu'une observation datée entre :
  1. les relations de temps sont au langage objet et stipulées (objection 4) ;
  2. la source est publiée, avec sa procédure (contraintes 1 et 6, D14) ;
  3. l'énoncé est singulier, `Dur_q(a, e)`, `e` étant un enregistrement. Une durée calculée par une loi emploie un universel (O) : elle est une conclusion sous hypothèse, la loi nommée, non une observation ;
  4. D14 parle d'une propriété ; il faut l'étendre à une relation entre deux choses ;
  5. la valeur est un intervalle : une procédure reproductible donne une valeur à une précision près, alors que `Dur_q` en demande une exacte ;
  6. `Dur_q` doit pouvoir être contredite. Elle dit « à un instant de `a` et à un instant de `b` ». Avec `a` présent à 0 et à 1, et `b` à 6, `Dur_6(a, b)` et `Dur_5(a, b)` sont vraies ensemble : deux mesures divergentes ne se contredisent pas, et la clause (2) d'AO n'a pas de prise. Il faut dater entre premiers instants, ou entre choses présentes à un seul instant ;
  7. les lemmes sur les observations admises couvrent les énoncés datés (objection 7).
- **Proposition** : remplacer « aucun » par « M3, dès qu'une source est fournie aux conditions suivantes », et écrire la liste. Garder la limite de T35 : une telle donnée dit « au moins `q` », jamais « pas davantage ».

### Objection 6. Rien n'établit que la situation réelle a un temps

- **Cible** : D21 (a) (« une situation peut n'avoir aucun temps »), D23 (« maintenant »), [index](../index.md), lignes 14 et 31.
- **Type** : prémisse glissée.
- **Énoncé** : « le monde a-t-il commencé ? » suppose que `r` a un temps. Le brouillon ne nomme pas cette prémisse et ne dit pas ce qui l'établirait.
- **Preuve** (contre-modèle) : `r` de domaine {`e`}, sans instant ; `s2` vide. Le socle et E1 sont vrais, et aucune chose n'est dans le temps. Ac donne que l'enregistrement existe dans `r`, non qu'il y est présent à un instant.
- **Proposition** : ajouter la prémisse « `r` a un temps », et dire ce qui la donne sous réserve : une observation datée positive, par exemple `Avant(e1, e2)` entre deux enregistrements de celui qui raisonne. C'est un constat du même genre que celui d'E1. Il est neutre (T31 (b)).

### Objection 7. Le passage aux observations admises n'est pas démontré pour les énoncés datés

- **Cible** : [index](../index.md), ligne 22 (« quelles que soient les observations admises compatibles avec le socle ») ; T31 (b) ; T35 ; D23 (« Effet sur T11 et T12 : aucun »).
- **Type** : pas de preuve manquant.
- **Énoncé** : T31 (b) part d'un modèle daté où les observations sont déjà vraies. Que tout ensemble d'observations datées admises en ait un demande d'étendre le lemme de réduction, celui du modèle canonique et la clause (2 bis) d'AO. Le brouillon ne le dit pas.
- **Preuve** (dérivation). Le lemme du modèle canonique énumère les cas où la construction échoue. Les relations de temps en ajoutent : `Avant(a, b)` avec `Avant(b, a)` ; `Avant(a, b)` avec `¬E(a)` ; une chaîne d'`Avant` qui revient à son départ ; des `Dur_q` incompatibles par additivité. Aucun n'est traité.

  Pour un ensemble infini, l'extension est fausse : soit `Avant(x, a_n)`, `Avant(a_{n+1}, a_n)` et `Dur_1(a_{n+1}, a_n)` pour tout `n ≥ 1`, chaque chose n'étant présente qu'à un instant (`¬Dur_q(a, a)` pour tout `q`). Chaque partie finie a un modèle. Le tout n'en a pas : `x` précéderait `a_1` d'une durée plus grande que tout nombre, contre la clause « valeur finie » de D24.

  Conséquence tue : une observation datée positive place `a` et `b` dans le temps, donc donne `E(a)` et `E(b)`. `Cause(a, b)` et `Avant(a, b)` admises ensemble établissent l'existence de la **cause**, ce que `Cause(a, b)` seule ne fait pas. C'est un cas de Pc, non Pc : l'universel n'en suit pas. Cela sert ma thèse 1 et vaut d'être dit.
- **Proposition** : ajouter un lemme pour les ensembles finis d'observations datées, ou écrire « s'ils ont un modèle daté ». Limiter à « fini ». Ajouter à T38 le cas où la cause est établie.

### Objection 8. L'expérience ne montre aucun cas de Com_1

- **Cible** : Com, [hypothèses](../hypotheses.md), ligne 34 : « L'expérience courante en montre des cas » ; décision 3.
- **Type** : équivoque, source manquante.
- **Énoncé** : une observation datée peut établir qu'une chose a commencé au sens (2), jamais au sens (1). Or T37 (f), qui mène à une cause hors du temps, emploie Com_1.
- **Preuve**.
  - Sens (2) (dérivation) : `Avant(e, a)` place un instant de `e` avant tous ceux de `a`.
  - Sens (1) (modèle). Soit un ensemble fini Θ d'observations datées et `Ω`, vrais dans un modèle où `a` est dans le temps. Raccourcir à un temps fini (T35). Soit `t` le premier instant de `a`, et `p` l'instant juste avant s'il existe. Ajouter entre `p` et `t` des instants `v_n`, `n ≥ 1`, `v_{n+1}` avant `v_n`, avec `d(v_n, t) = δ·n/(n+1)`, `δ` positif et plus petit que `d(p, t)`. Seul `a` y est présent. `a` n'a plus de premier instant.
  - Ce qui était vrai le reste : `Avec`, `Dur_q` et `¬Avant` gardent leurs témoins ; `¬Avec` aussi, `a` étant seul aux `v_n` ; `Avant(x, a)` et `Avant(a, x)`, les `v_n` étant entre `p` et `t` ; `Ω` ne change pas (L10). Chaque `¬Dur_q` de Θ n'exclut qu'une quantité dénombrable de valeurs de `δ` : on en prend une autre.
- **Proposition** : retirer la phrase, qui est en outre sans source (contrainte 6), ou la limiter à Com_2. Ajouter ce résultat à T35 et à la décision 3. Il ne réfute pas Com_1 : il lui ôte un appui.

### Objection 9. D8 (a) protège aussi une hypothèse qui me sert

- **Cible** : D22, « Camp » ; décision 2 ; T38, conséquence.
- **Type** : asymétrie. Sert ma position à tort, si on le tait.
- **Énoncé** : le brouillon écrit que D8 (a) sert `G` en protégeant Pc. D8 (a) protège de la même façon U0, qui donne `□¬G`.
- **Preuve** (modèle de T36 (e)) : `cn` présent au seul instant `-n`, `c(n+1)` cause de `cn`. Sous D8 (a), toutes ces choses existent dans `r` et U0 y est vraie. Sous D8 (b), à l'instant `-n`, `cn` existe et sa seule cause n'existe pas : U0 est fausse.
- **Proposition** : « D8 (a) soustrait à l'épreuve d'une cause disparue Pc, qui sert `G`, et U0, qui sert `¬G` ; D8 (b) les y expose toutes deux. »

### Objection 10. D8 (b) heurte Ac

- **Cible** : D22, D8 (b) ; décision 2 (b).
- **Type** : coût omis, contre une option qui servirait `¬G`.
- **Énoncé** : sous D8 (b), un enregistrement passé n'existe plus, alors qu'Ac dit que tout enregistrement fait existe dans la situation réelle.
- **Preuve** (dérivation) : `e` présent à 0 et absent à 1, dans le temps. À l'instant 1, D8 (b) donne `¬E(e)`. Ac, sans date, donne `E(e)`. L'une des deux est à dater, et E1 avec elle, puisqu'il repose sur Ac.
- **Proposition** : ajouter Ac et E1 à la liste de ce que (b) oblige à dater (« D7, D8, D20 et le §3 »).

### Objection 11. L10 est fausse sous D21 (b)

- **Cible** : L10, « Repose sur D21 à D27 », et L11 (c), [résultats](../resultats.md) ; [index](../index.md), ligne 22.
- **Type** : invalidité, hors de D21 (a).
- **Énoncé** : L10 (a) ne vaut que si les instants n'existent pas. Le brouillon l'énonce pour D21 sans choisir la candidate.
- **Preuve** (contre-modèle) : `r` de domaine {`a`}. `∃x∃y ¬(x = y)` y est faux. Sous D21 (b), ajouter un instant `t` donne le domaine {`a`, `t`} : l'énoncé, sans terme de temps, devient vrai. De même, une situation vide qui reçoit un instant n'est plus vide. Enfin, sous (b), un instant existe et n'est présent à aucun instant, sauf stipulation contraire : D22 le dit « hors du temps », et la conclusion de T37 (d) est alors remplie par un instant sans cause.
- **Proposition** : écrire « sous D21 (a) » dans L10, T31 à T39 et l'index ; dire, sous (b), si un instant est présent à lui-même.

### Objection 12. T37 m'attribue un coût qui n'est pas celui de `¬G`

- **Cible** : T37, conséquences : « **Coûte à** qui tient `¬G`, Com_1, Préc et un premier instant occupé : une cause hors du temps ».
- **Type** : camp mal décrit.
- **Énoncé** : `¬G` n'est pas une prémisse de T37 (f), et Pc, qui en est une, manque à la phrase.
- **Preuve** (modèle de T37 (c)) : `w`, contingent et hors du temps, est cause de `c` ; `□¬G` est vrai avec Com_1, Préc, Pc et MC_p. Une cause hors du temps ne coûte donc rien à `¬G`. Elle coûte à qui refuse toute chose hors du temps. Je ne la refuse pas : je ne l'admets pas sans observation.
- **Proposition** : « Coûte à qui tient Com_1, Préc, Pc et un premier instant occupé, et refuse qu'une chose existe hors du temps, quel que soit son camp. »

### Objection 13. Un premier instant peut ne tenir à rien de ce qui existe

- **Cible** : D21 (a), « Coût de l'acceptation » ; prémisse 13 ; décision 7.
- **Type** : coût omis.
- **Énoncé** : sous D21 (a), deux situations peuvent avoir les mêmes choses, les mêmes causes et les mêmes relations `Avant`, `Avec`, `Dur_q`, et différer sur « le monde a commencé ».
- **Preuve** (modèle) : `a` présent à 0. Première situation : l'instant 0 seul ; MC_v fausse, MC_t vraie. Deuxième : un instant vide avant 0 ; MC_v vraie. Troisième : une suite sans fin d'instants vides avant 0 ; MC_t fausse, PI_s vraie. Rien de ce qui existe ne les distingue, ni aucune observation datée.
- **Proposition** : écrire ce coût. Proposer l'option (a′) à la décision 1 : D21 (a) avec la clause « à chaque instant, quelque chose est présent ». Son coût : MC_v devient fausse par définition. Elle ne touche pas `G`.

### Objection 14. T31 (b) n'a pas besoin d'une chose hors du temps

- **Cible** : T31 (b), construction vers `G`.
- **Type** : prémisse superflue. La correction renforce un résultat qui dessert ma position ; je la signale.
- **Énoncé** : le modèle place `g` hors du temps. Qui refuse ce sens (D22) peut écarter la preuve à tort.
- **Preuve** (modèle), si une chose `x` est présente à un instant `t` de `s` : placer `g` au seul instant `t`, et à un instant quelconque des autres situations. Les instants occupés de `s` ne changent pas : MC_t, MC_d, MC_v, MC_p et PI gardent leur valeur. MC_c1 aussi, `g` ayant un premier instant. MC_c2 aussi : si elle est vraie, un instant précède tous ceux de `x`, donc `t`, donc `g`. Si rien n'est dans le temps de `s`, cette variante ne s'applique pas.
- **Proposition** : ajouter la variante en une phrase.

### Objection 15 (mineure). « Aucun ensemble fini de constats d'absence »

- **Cible** : T38 (b), ligne 201.
- **Type** : équivoque.
- **Preuve** (modèle) : `a` hors du temps, cause de `b`, et une infinité de `e_n` dans le temps. Tous les `¬Avec(a, e_n)` sont vrais, et Pc aussi. Le mot « fini » laisse croire qu'un ensemble infini suffirait.
- **Proposition** : « aucun ensemble, fini ou non ».

### Objection 16 (mineure). Le camp de Préc varie d'un fichier à l'autre

- **Cible** : [prémisses](../premisses.md), ligne 38, et [hypothèses](../hypotheses.md), qui signalent les trois formes comme servant `G` ; décision 6, qui omet Préc.
- **Type** : asymétrie.
- **Preuve** (modèles). Préc seule ne donne pas Pc : `b` présent à 0, causé par `a` qui n'existe pas. Elle ne donne pas Acyc : deux choses hors du temps, chacune cause de l'autre.
- **Proposition** : « Préc : aucun camp à elle seule ; Préc_f et Préc_ε : signalées, servent `G` ».

### Verdict de fidélité

Ma position est rendue fidèlement, sauf la phrase de T37 visée par l'objection 12. Formulation demandée : « le naturaliste n'exclut pas qu'une chose existe hors du temps ; il n'en admet aucune sans observation ».

## 2. Les sept décisions

| N° | Option demandée | Ce qu'elle me coûte | Si une autre est retenue | Option manquante |
|---|---|---|---|---|
| 1. Temps | (a), avec `Avant`, `Avec` et `Dur_q` au langage objet, stipulées | des thèses sur le passé que rien d'observable ne distingue (objection 13) ; une exception de plus au sens unique d'exister | (b) : j'écarte sans nier que des instants existent, leur existence n'étant pas établie. (c) : recevable, je perds T33, T34 et T36. (d) : je refuse, elle tranche par définition et contredit la première limite de « produire » | (a′), quelque chose est présent à chaque instant |
| 2. D8 | (a), réécrite en une clause (objection 2), avec les propriétés datées (objection 1) | Pc n'est plus exposée à la cause disparue : mon engagement de la tenir pour fausse dans ce cas perd presque toute prise | (b) : j'assume de dater Ac, E1 et mon critère d'existence ; je ne la demande pas, bien qu'elle ferme des routes vers `G` | aucun complément, D22 suffisant avec « présent, donc existant » |
| 3. Commencer | garder les deux indices | des énoncés plus lourds | (2) seule : je l'accepte, c'est le seul sens qu'une observation établit. (1) seule : j'assume qu'aucun commencement ne s'observe. Jointes : même coût que (1) | néant |
| 4. Le monde a commencé | (a), noms séparés | aucune réponse courte à la question du module | (b), (c) : j'ajoute le nom omis à chaque usage. (d) : je demande que l'objection 3 y figure | néant |
| 5. Pc | (c), Pc et Pc_m distinctes | deux hypothèses à suivre, dont une seule exposée | (a) : la question « la cause est-elle là maintenant ? » reste sans nom. (b) : je suspendrais Pc_m comme Pc, et L7 deviendrait plus coûteuse à tenir | néant |
| 6. Statut | (a), hypothèses signalées | celles qui servent `¬G` (Deb, Cnt) restent des hypothèses aussi | (b) : je refuse chacune comme axiome, les miennes comprises. (c) : les arguments perdent leurs noms | statut par hypothèse, et non en bloc |
| 7. Passé réel | (a), aucune thèse | je ne réponds pas à « le monde a-t-il commencé ? » | (b) ou (c) : je demande la source, et l'universel (O) nommé qui prolonge l'observé | (d) : une observation datée sous réserve, « `r` a un temps » ou « le passé a duré au moins `q` », qui n'est ni MC ni PI |

## 3. Choix sur les hypothèses et les définitions

### Hypothèses

| Hypothèse | Choix | Coût et cohérence |
|---|---|---|
| Com_1, Com_2 | suspend | même choix que Pr_c : un universel que des cas ne donnent pas. Je n'exclus donc pas qu'une chose commence sans cause ; ce serait un fait brut, que ma thèse 2 tient pour admissible. Com_2 peut avoir des cas observés, Com_1 n'en a pas (objection 8) |
| Deb_c,i | écarte sans nier | rien ne l'établit ; je n'exclus pas un contingent sans commencement |
| Deb_i | écarte sans nier | elle me servirait avec Com_i ; même règle que pour U0. Je renonce à la route de T37 (a) |
| Cnt_i | écarte sans nier | elle me servirait avec Deb_i ; même motif |
| Préc | écarte sans nier | je n'exclus pas une cause simultanée, ni postérieure |
| Préc_f | écarte sans nier | elle donne Pc, que je suspends, et Acyc, que j'écarte : l'admettre contredirait ces deux lignes |
| Préc_ε | écarte sans nier | aucune mesure ne donne un délai minimal commun à toutes les causes |
| Fin | écarte sans nier | aucune observation ne l'établit ; je n'exclus pas une infinité de choses |
| Pc_m | écarte sans nier | je m'engage à la tenir pour fausse, sous réserve, si l'observation de l'objection 4 est admise. Pc n'en serait pas réfutée |
| MC_d, PI_d | suspend les deux | l'une est vraie (B), je ne sais pas laquelle ; aucune observation ne le dit (T35) |

Ce que je ne peux pas tenir ensemble, puisque je tiens `¬G` comme hypothèse :

- Com_i, Deb_c,i, Pc dans toute situation, (b) et Pn_i, avec E1 (T37 (b)) ;
- Pr_c, Préc_ε et MC_d dans `r`, Pc dans toute situation et Pn_i, avec E1 (T36 (d)) ;
- Pr_c, Préc_f et MC_p dans `r`, Pc dans toute situation et Pn_i (objection 3).

Je n'en assume aucune en entier : je suspends Pr_c et Pc, et j'écarte Pn_i. Si toutes les prémisses d'une de ces listes étaient établies, je retirerais `¬G`.

### Définitions

| Définition | Choix | Coût et cohérence |
|---|---|---|
| D21 (a) | accepte, avec la prémisse 13 | cohérent avec le statut que j'accepte pour les quantifications du langage d'analyse et avec Nb : parler d'un instant ne dit pas qu'il existe |
| D21 (b) | écarte sans nier | un instant n'est l'objet d'aucune observation admise ; thèse 1 |
| D21 (c) | recevable | proche de ce qui s'observe ; perd la durée et le premier instant |
| D21 (d) | refuse | tranche la question par définition |
| D22 | accepte le sens de « hors du temps » | écarte sans nier qu'une telle chose existe. Une observation positive `F(a)` donnerait `E(a)` sans dire si `a` est dans le temps |
| D8 (a), en une clause | accepte | une chose passée existe : une observation passée continue d'établir son objet |
| D8 (b) | refuse | heurte Ac, que j'accepte |
| D23, D24 | accepte, relations stipulées et valeurs par intervalle | tout ce qu'elles donnent est sous réserve (AO) |
| D25 | accepte (1) et (2), avec indices | (1) ne s'établit pas par observation |
| D26, D27 | accepte, noms séparés | aucune réponse unique à « le monde a-t-il commencé ? » |

Révision que j'annonce, à porter à ma fiche après les verdicts : si les relations de temps entrent au langage objet, une observation datée positive établit, sous réserve, l'existence des deux choses qu'elle relie. Ma thèse 1 et mon critère positif gagnent ce cas.

## 4. Ce que le brouillon n'examine pas

1. **Le changement de propriété** (objection 1). C'est l'oubli le plus lourd : le temps sert d'abord à dire qu'une chose change sans se contredire.
2. **L'existence d'un temps dans `r`** (objection 6).
3. **Le futur.** D8 (a) compte ce qui existera. Aucun enregistrement fait n'établit une existence à venir : il y faut un universel (O), donc une hypothèse. Le passé a au contraire ses enregistrements. L'asymétrie touche ma thèse 1 et n'est écrite nulle part. Elle ne sert aucun camp.
4. **Les observations datées dans les lemmes d'AO** (objection 7), et le cas où `Cause(a, b)` avec `Avant(a, b)` établit la cause.
5. **La route par un premier instant occupé, et son miroir** (objection 3) : Pr_c y donne un inévitable, Pr_i un fait brut contingent.
6. **Une route vers `¬G` qui n'est écrite qu'à l'envers.** T37 (e) dit : `G`, Com_1 et « tout ensemble non vide d'instants a un premier terme » donnent un être nécessaire hors du temps. Lu dans l'autre sens : Com_1, cette clause et « toute chose qui existe est dans le temps », dans une même situation, donnent `□¬G`. Preuve : la clause donne à chaque chose un premier instant, donc Deb_1 ; puis T37 (a). Ces prémisses sont compatibles : `c1`, `c2`, … présents à un seul instant, chacun causé par le suivant. À signaler comme servant `¬G`. Je ne la prends pas : j'écarte sans nier sa première et sa troisième prémisse, faute d'observation qui les établisse.
