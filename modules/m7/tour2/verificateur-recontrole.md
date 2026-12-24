---
title: "Question de Dieu : M7, second tour, vérificateur formel, recontrôle"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, obligation, verification]
status: draft
updated: 2026-12-24
---

# M7, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant D-1 à D-30 (commits c637804 et 88ddf7f). Je contrôle la validité, jamais la solidité, et je ne conclus ni sur `G` ni sur `¬G`. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; NON VALIDE, avec un contre-modèle écrit ; NON CONTRÔLÉ. « Mécanique » : contrôlé par `check_m7_rc.py`, section « M7, recontrôle après corrections » des [annexes](../../../annexes/verifications.md). **Borne** : trois choses nommables au plus, une hors de tout domaine, trois situations au plus. Les contre-modèles sont exacts ; un VALIDE mécanique dit seulement qu'aucun contre-modèle n'existe dans cette borne.

**Deux numérotations.** Les points de ce fichier sont R-1 à R-20. Les routes de T96 sont toujours écrites « route R-n ».

Résultat.

1. Dernier lancement : code 0, 3671 contrôles, 0 échec non expliqué, dont 6 contrôles qui démentent mes attentes et restent écrits comme démentis. Mutants : 51 tués sur 51, après un premier passage à 48 sur 50.
2. Toutes les routes écrites en T89 à T94 et en T96 sont **VALIDES** pour leur conclusion écrite. Deux prémisses sont superflues pour une partie de leur conclusion : Lim_C1c dans la route R-17 pour GP_F, Lim_Dit dans la route R-18 pour `G`.
3. **Aucune correction demandée ne fait tomber une route.** Dix sont bloquantes : témoins faux, encodage contraire à D57, camps faux ou à un seul côté, phrases de refus fausses, sœurs manquantes, limite de M7-1 (c′) non écrite. Dix sont mineures.
4. D-13 est bien écrite dans la version juste (E-10).
5. Les routes R-9 et R-10 ont chacune une sœur vers `G`, valide et à la même mesure (R-8).
6. Lim_Af a un effet : elle sert les deux camps ; « aucun trouvé » est faux (R-4).
7. Les cinq positions révisées ont chacune un modèle. Aucune ne donne `G` ni `¬G` par une route écrite sans sa propre thèse sur `G`.

## 1. Attentes fixées avant de lancer

Écrites dans un fichier à part avant tout lancement (sha256 `e4e09f15…f003f0a12`), non modifiées depuis. **Cinq attentes démenties** :

| Attente | Ce que le script trouve | Ce que j'en ai fait |
|---|---|---|
| Sous Cc et Lim_F1c, 8 choix de T86 tombent par camp | aucun ne tombe sans Lim_F1e ni Pc | texte du module incomplet : R-7 |
| La sœur « Ch_D, E1, Aut_d, Aut_0 : `¬G` » est minimale | E1 y est superflue | attente fausse ; la sœur a trois prémisses : R-11 |
| Liste de l'excès en T96 | Cc manque des deux côtés, Lim_Dit vers `¬G` | attente fausse, et bilan incomplet au même endroit : R-14 |
| Les autres lignes des tables A, B, C sont exactes | Fdn sert aussi `¬G` | attente fausse, et ligne incomplète : R-5 |
| Tous les mutants sont tués | deux survivent au premier passage (`AutnB_un_suffit`, `LimDit_dans_r`) | mon mode mutant ne rejouait pas les contrôles du tour 2 qui portent ces deux énoncés ; il les rejoue |

**Mes fautes de script**, distinctes des attentes. Premier lancement : code 1, 7 échecs, dont 3 démentis ci-dessus et 4 fautes (deux noms lus dans le mauvais ordre en T87, une liste comparée avec son ordre, un second encodage absent). J'avais aussi mal recopié deux attentes : Ch_D oubliée, et Lim_Dit ajoutée, dans la liste de l'excès ; et j'avais ajouté Lim_F1e au contrôle de T86 sans le dire, ce qui cachait le premier démenti. Les trois sont rétablies d'après le fichier d'attentes. Deux contre-modèles ajoutés ensuite étaient faux ; ils sont refaits.

Les contrôles étiquetés « POST » sont écrits après lancement, pour valider les corrections demandées ici. Ils ne valent pas comme attentes tenues.

## 2. Conformité de D-1 à D-30

Lecture des textes, et script là où un verdict en dépend.

| Correction | Verdict | Remarque |
|---|---|---|
| D-1 | conforme | V-1 à V-5 et V-7 à V-14 ; V-6 sans objet |
| D-2, D-3 | conformes | texte de Sc-5 ; « coïncide avec » ; « Coïncider n'est pas adhérer » |
| D-4 | conforme au débat | la phrase « 8 tombent » omet une hypothèse, dans le débat comme ici : R-7 |
| D-5, D-6, D-7 | conformes | `EnVertu` a trois places ; le pont dû et interdit est à part |
| D-8 | **écart** | `premisses.md`, l. 58 : `Fin` sans « autre que lui-même » : R-1 |
| D-9 | conforme | « y suffiraient » a disparu |
| D-10 | conforme | trois cas, formes en `_P`, portée dite ; deux phrases de refus fausses : R-9 |
| D-11, D-12 | conformes | « causée » en T88 (f) ; Acyc en T87 (c) |
| D-13 | **conforme, version juste** | GP_F suit de T90 (a) et (e), et de la route R-8 ; ni de T90 (a′), (c), ni de T91 (a), T92 (a), T93 (a). Mécanique |
| D-14 | conforme | Np_f, Np_fd, Exa, Exa_d ; `Tenu` non élargi |
| D-15 | **écart** | quatre témoins faux (R-2) ; une prémisse de la route R-5 récrite autrement aux hypothèses (R-6) |
| D-16 | **écart** | table B : camps faux ou à un seul côté (R-3, R-4, R-5) |
| D-17, D-18 | conformes | coûts : lecture seule |
| D-19 | **écart mineur** | Ac_N, niée aussi par le nécessitariste, n'est pas dite : R-16 |
| D-20 | conforme | ponts du désir en mention |
| D-21 | conforme | aucun nombre donné comme mesure ; liste de l'excès incomplète pour T96 : R-14 |
| D-22 | conforme au débat | quinze questions ; la seizième vient de l'arbitrage : R-20 |
| D-23 | **écart mineur** | deux phrases sur le théiste sont périmées : R-15 |
| D-24 | conforme | la généralisation est contrôlée : partie 4, n° 1 |
| D-25 | conforme | effet sur la route R-13 contrôlé : R-4 |
| D-26 | conforme | deux portées, forme affaiblie |
| D-27 | conforme au débat | la limite, demandée par l'arbitrage M7-1, manque : R-10 |
| D-28 | conforme | |
| D-29 | conforme | les quatre contre-modèles sont exacts. Mécanique |
| D-30 | conforme | les 457 contrôles ne sont plus invoqués |

## 3. Énoncés et routes

**Routes.** Pour chacune : valide, modèle commun exact, chaque prémisse requise (un modèle où elle seule manque). « Mesure » : nombre de prémisses que la conclusion ne rend pas vraies. Ce nombre compare deux sœurs entre elles ; il ne mesure aucune force.

| Route | Verdict | Sœur, et mesure |
|---|---|---|
| T89 (vingt), T90, T91, T92, T93, T94 (b) à (e) | VALIDES, minimales, témoins exacts | comme écrit |
| R-1, R-2 (et leurs formes bis), R-3 | VALIDES, minimales | T91 (a), T93 (a), T90 (e) ; non |
| R-4, R-5, R-7 | VALIDES, minimales ; témoins faux en R-4 et R-7 | T91 (b), T93 (b), T90 (b″) ; oui |
| R-6 | VALIDE, minimale ; deux témoins faux | T90 (f) ; non |
| R-8 et sa sœur | VALIDES, minimales | non |
| R-9, R-10 | VALIDES, minimales | aucune écrite ; il y en a une chacune, même mesure (point R-8) |
| R-11 et R-12 ; R-13 et R-14 | VALIDES, minimales, avec Np_f et Exa comme avec Np_fd et la demande | sœurs l'une de l'autre ; oui |
| R-15, R-16, cinq lectures, deux formes | VALIDES, minimales, dans les deux portées | R-16 n'atteint pas `¬G` ; non |
| R-17 | VALIDE ; Lim_C1c requise pour `¬`Aut_0, superflue pour GP_F | point R-12 |
| R-18 et ses deux sœurs | VALIDES ; Lim_Dit requise pour « connaît, choisit ou vise », superflue pour `G` | point R-3 |
| Sans_Fo, Avec_Fo, avec Cc, une chose causée, Pc | VALIDES, minimales | sœurs l'une de l'autre ; oui |
| Ch_D, Aut_n, E1 | VALIDE, minimale ; donne aussi GP_F | point R-11 |

**Énoncés.** Mécanique, sauf mention.

- **Cc.** VALIDE : Lim_Fo l'entraîne, non l'inverse. T86 garde ses 64 modèles. Sous Cc, voir R-7. Avec une chose causée dans `r` et Pc, seize choix tombent par camp, tous ceux sans Fo : exact.
- **Chv_r.** VALIDE : Chv l'entraîne, elle entraîne sa forme affaiblie, jamais l'inverse. Ni `G`, ni H3_F, exercée dans `r` ou non, ne la donnent.
- **Ac_N.** VALIDE : elle entraîne Ac_D et Sans_A ; Ac_D et Aut_n l'entraînent ; avec Inc_N, elle donne Rb_A.
- **Lim_A, Lim_Dit, Lim_Af.** Deux à deux indépendantes. Lim_A : aucun camp trouvé avec trois autres énoncés inscrits au plus.
- **`¬`Ov_e.** VALIDE : elle entraîne les formes IF et ID de M5, non l'inverse.
- **Formes en `_P`.** VALIDE : Sans_LP et Reste_LP strictement plus fortes que Sans_L et Reste_L ; Avec_LP et Don_LP strictement plus faibles.
- **T88 (b), forme générale.** VALIDE sous Lim_F1c seule ; Nd demande `G` en plus. **T88 (e).** VALIDE, minimale, avec Pc ou avec Lim_F1e. **T88 (f).** VALIDE, sept prémisses requises. Sans Pr_c : `{g, b, c} / {g}`, `b → c`, `Vise(b, c, c)`.
- **T87.** Modèles exacts ; (c) demande bien Lim_F1c, Lim_F1e et Acyc, chacune.
- **T92 (c) à (f), T93 (c) à (e), T94 (a), (a′), (b), (f), T95.** Exacts, l'atome Fo de T94 (f) compris. Np_fd avec l'Exa sans demande ne donne pas Eb_O.
- **Les « si » des routes et leurs refus.** Les dix lignes de la table sont exactes.

## 4. Les treize points de la partie 9 du débat

1. **Récriture. VALIDE.** Reste_L et Sans_L équivalent ensemble à `G`, Avec_L et Don_L à `¬G`, pour les cinq lectures. Toute route écrite de T90 à T96 vers un camp, récrite sous « si `¬X` », reste valide et minimale, avec un modèle commun, et ses prémisses équivalent ensemble à sa conclusion. Mécanique. La généralité tient en deux lignes, à la main : `X` rend vraie chaque « si `¬X`, p » ; et si toutes sont vraies avec `¬X`, les p le sont, donc `X`. La récriture ôte l'excès et met le cercle à sa place : elle n'appuie rien.
2. **Témoins de l'excès. VALIDES** pour Fdn, Ac_D, Prov d'un côté, Ch_D et Lim_F1c de l'autre ; aussi pour Aut_n, Ov_e, Ov_F et Par_n. Liste incomplète pour T96 : R-14.
3. **Le théiste nie Ac_D et Ac_N. VALIDE** : choix dans `r`, Chv_r, pont dans `r`, Lim_F1c donnent `¬`Ac_D, donc `¬`Ac_N ; les quatre sont requises. **La forme affaiblie de Chv_r suffit**, et suffit aussi à Eb_D, avec Lim_F1c ou Lim_C1c. `¬`Aut_0, un choix et Lim_C1c ne redonnent pas Chv_r.
4. **Eb_A et Ac_N. VALIDE** : `¬G` et Eb_A donnent `¬`Ac_N (naturaliste) ; non-H3_F et Eb_A aussi (nécessitariste). `G` et Eb_A, non.
5. **Lim_Af.** Cohérente avec les thèses du nécessitariste. Effet sur la route R-13 : R-4.
6. **Cc sans Acyc. VALIDE** : Eb_D, Lim_F1c, Cc donnent Eb_Fo avec Pc, ou avec Lim_F1e. Sans l'une ni l'autre, NON VALIDE : `{a} / ∅`, `u → a`, `Vise(u, a, a)`, `Concourt(u, a)`.
7. **Formes en `_P` sous leurs deux portées. VALIDE** : « dans `r` » rend Sans_LP et Reste_LP plus fortes, Avec_LP et Don_LP plus faibles. La route R-15 donne alors « un être nécessaire vise dans `r` », la route R-16 sa négation.
8. **Ne-4 et Th-12. VALIDES** : avec `G` et non-H3_F, seule Don_N tombe ; avec Eb_D, tombent aussi Aut_n, Aut_d et Avec_D. ℭ, `Vise(a, c, c)`, `Adopte(c, c)`, `Dit` vide : Eb_D et Eb_A vraies, Par_e fausse, `¬G`.
9. **Ch_D, Aut_n et E1. VALIDE** : `G`, minimale. R-11.
10. **M7-1 (c′).**
    - Exa seule ne donne aucun camp. Avec Np_f elle donne Eb_O ; avec Np_fd, non. Mécanique.
    - La limite du sceptique est fondée : « une chose affirme » ne donne pas `Affirme(a)` pour un nom donné, et l'inverse est vrai. Mécanique. Or une observation est un énoncé atomique ou sa négation (journal, l. 74) : le critère de (c′) n'en fournit donc pas une.
    - Si une observation `Affirme(a)` était admise, Exa serait établie sous la même réserve, et T92 (c) sous Np_f seule ; Exa_d et Exa_cd ne le seraient pas.
    - T12 (e) et L7 : par lecture des dépendances, `Affirme` n'entrerait que dans les observations, non dans les bases, et ces résultats n'y toucheraient pas. **NON CONTRÔLÉ** par script.
    - M6-2 : « juger » n'est pas examiné. **NON CONTRÔLÉ.**
11. **`Tenu` à une place.** Np écrite avec `Tenu`, et Exa_d, donnent « une chose est tenue » sans pont, mais non Eb_O. Avec « `Doit(x, y)` entraîne `Tenu(x)` », Np_fd donne la forme en `Tenu`, non l'inverse. T92 (a) et (b) ne partent pas de `Tenu` seul : NON VALIDES ; (a) redevient valide avec le pont inverse, « qui est tenu doit quelque chose ».
12. **Conjonctions niées.** Chacune contredit la position révisée de qui la nie. Mécanique. Deux formules du texte sont trop courtes : R-16.
13. **Sœurs des routes R-9 et R-10.** Il y en a une pour chacune : R-8.

## 5. Les cinq modèles de cohérence

Refaits sur les répliques et la partie 6 du débat, bases fixées avant lancement. Un modèle montre qu'une position n'est pas contradictoire dans la borne, rien de plus.

| Position | Modèle | Reste ouvert, dans les deux sens |
|---|---|---|
| Théiste | `{g, c, d} / {g}`, `g → c`, `g → d`, `Choisit`, `Connaît`, `Adopte(g, c)`, `Vise(g, c, c)`, `Adopte(c, c)`, `Affirme(c)`, `g` et `c` bons, `d` mauvais | Bf, Tb_N, Nob, Fde, Fdm, Fdt, Eb_O, Ov_F, Ov_0, Np_c, Par_e, Par_s, Prov, Eb_Fo |
| Nécessitariste | `{g, c, d} / {g, c} / {g}`, `g → c` ; en `s2`, `g → c` ; `c → d`, `Vise(c, d, d)`, `Connaît(c, c)`, `Adopte(c, d)`, `Concourt(c, d)`, `Affirme(c)`, `Examine(c)` | Eb_V, Eb_O, Ac_D, les quatre Fd, les Ov, Np, Bf, Ob_D, Ob_A, Par_e, Par_n |
| Naturaliste | modèle 2, `Adopte(a, a)` ; et ℭ où D, A, Fo, V et O sont présentes | Eb_D, Eb_Fo, Eb_V, Eb_O, Nd, Nob, Eb_Ac, Fde, Fdm, Par_e, Par_s, Exa |
| Sceptique | 𝔑 et ℭ, `Affirme(c)`, avec les 32 choix de lectures dans chacun | `G`, les cinq lectures, Np, Aut_n, Aut_d, Aut_0, Ac_D, Ac_N, Par_e, Par_n |
| Moraliste | `{g, b, c} / {g}` et `{a, b, c} / ∅`, la cause produisant les deux autres ; `b` affirme, examine, est interrogé, doit, et se propose un but | `G`, Eb_D, Eb_Fo, Eb_V, les quatre Ov |

**Routes dont toutes les prémisses suivent d'une position.** Théiste : T89 (a) pour D, A, V, et la sœur de la route R-10. Nécessitariste : T89 (a) pour D, A, Fo, et Lim_A, Lim_Af et Lim_Dit vers `G`. Naturaliste : T89 (b) pour A, T90 (b′), la sœur de la route R-8 ; **trois est le bon compte**, sa réplique n'en nommait que deux. Sceptique et moraliste : aucune. Sans la thèse du membre sur `G`, aucune n'est entière. Vers GP_F ou son refus, non dit au module : théiste, les routes R-15 (D, A, V) et R-17 ; nécessitariste, les routes R-16 (D, A, Fo) ; naturaliste, la route R-16 (A).

## 6. Conformité aux arbitrages provisoires

| Point | Verdict | Remarque |
|---|---|---|
| M7-1 | **écart** | non arbitrée, (a) lecture de travail, (c′) à côté : conforme ; la limite de (c′) manque (R-10) |
| M7-2 à M7-5 | conformes | quatre lectures ; Cc seul, `Tend` en remarque ; `Adopte` ; `Bon`, `BonPour` en remarque |
| M7-6 | conforme | portée « contingente » ; (d) en deux thèses, non adoptées |
| M7-7, M7-8 | conformes | `EnVertu` à trois places ; `Tenu` non élargi ; (b) à côté pour `Doit` |
| M7-9 | conforme | trois formes inscrites, aucune élue |
| M7-10, M7-11 | conformes | |
| M7-12 | **écart mineur** | trois cas écrits ; la question ajoutée par l'arbitrage manque au bilan (R-20) |
| M7-13 | conforme | non arbitrée, réservée à l'utilisateur |

## 7. Symétrie

- Toute route écrite vers un camp a une sœur écrite, sauf les routes R-9 et R-10 (toutes deux vers `¬G`) et « Ch_D, Aut_n, E1 » (vers `G`). Les trois sœurs existent : R-8 et R-11.
- Les mentions « même mesure » de T96 sont exactes, oui comme non.
- **Camps dits d'un seul côté, à tort, des deux côtés** : Fdm et Nob sont dites `¬G` seulement ; Ac_N, Fdn, Ov_e et Ov_F, `G` seulement (R-5). Lim_Dit est dite `G` alors qu'elle y est superflue (R-3).
- Statuts : aucun DÉMONTRÉ trop fort parmi les routes, d'aucun côté. Trop forts : la phrase sur Cc en T86, sans camp (R-7), et trois phrases de refus (R-9), dont deux sur ce que ferait un être nécessaire et une sur Sans_DP.
- Une remarque vaut pour toutes les sœurs trouvées ici : plusieurs de leurs prémisses sont en « si », donc vraies dès que leur conclusion l'est. C'est aussi le cas des routes qu'elles reflètent. Aucune n'est appuyée.

## 8. Corrections demandées au formalisateur

### Bloquantes avant clôture

**R-1. `Fin` contraire à D57. NON VALIDE comme encodage.** 𝔑, `Vise(g, c, c)` : selon D57, `c` est sa propre fin dernière et Fde est vraie ; selon la ligne, elle est fausse.
`premisses.md`, l. 58. Remplacer « la clôture transitive de « `z` est un but donné de `y` », `z` sans `But` » par « la clôture transitive de « `z` est un but donné de `y` », `z` n'ayant pas de but donné autre que lui-même ».

**R-2. Quatre témoins faux en T96.** `{a}` est le modèle 1, où `G` est vraie : il ne peut pas être témoin d'une route vers `G`. Les quatre sont exacts avec `{a} / ∅`.
`resultats.md`, table des témoins. Lignes R-4 (Fdm), R-6 (Eb_Ac ; la deuxième) et R-7 (le constat) : remplacer « `{a}` » par « `{a} / ∅` », quatre fois.

**R-3. Camp de Lim_Dit.** Par_e et Par_n donnent déjà `G` (T93 (a)) : Lim_Dit y est superflue. Elle sert `¬G` par la sœur de la route R-18, et `G` par une autre.
`hypotheses.md`, table B. Remplacer la ligne Lim_Dit par : « | Lim_Dit | **les deux** | `¬G` : « si `G`, un être nécessaire dit », non-H3_K, non-H3_C et non-H3_F. `G` : « si `¬G`, une chose dit » et « si `¬G`, rien dans `r` ne connaît, ne choisit, ni ne vise » | ». Ligne Par_e : supprimer « ; ou Par_n et Lim_Dit (R-18) ».
`hypotheses.md`, l. 276. Remplacer « Camp : `G`, avec Par_e et Par_n (R-18). » par « Camp : **les deux** (table B). Dans R-18, elle ne sert pas `G`, que Par_e et Par_n donnent déjà : elle sert à conclure que cet être connaît, choisit ou vise. »

**R-4. Lim_Af : effet sur la route R-13.** VALIDE : avec non-H3_K, non-H3_C et non-H3_F, aucun être nécessaire n'affirme dans `r`. Le « si » de la route R-13 donne alors `¬G` à lui seul, et Np comme « aucun être nécessaire n'est tenu » deviennent superflues. Qui tient `G`, Lim_Af et ces trois refus, comme le nécessitariste, nie donc ce « si ». Aucun effet sur la route R-14.
`hypotheses.md`, table B. Retirer Lim_Af de la ligne « aucun trouvé » et ajouter : « | Lim_Af | **les deux** | `¬G` : « si `G`, un être nécessaire affirme », non-H3_K, non-H3_C et non-H3_F. `G` : « si `¬G`, une chose affirme » et « si `¬G`, rien dans `r` ne connaît, ne choisit, ni ne vise » ; même mesure | ».
`hypotheses.md`, l. 278. Remplacer « Son effet sur R-13 est à contrôler au recontrôle. » par « Avec non-H3_K, non-H3_C et non-H3_F, elle exclut qu'un être nécessaire affirme dans `r` : le « si » de R-13 donne alors `¬G` sans Np. Qui tient aussi `G` nie ce « si ». Sans effet sur R-14. Camp : **les deux** (table B). »

**R-5. Énoncés dits d'un seul camp, et qui servent les deux.** Chaque ligne ci-dessous est VALIDE et minimale.
`hypotheses.md`, table B. Remplacer les lignes Nob, Ac_N, Fdn et « Fdm, Fdt », et ajouter celle d'Ov_e et Ov_F :
« | Nob | **les deux** | `¬G` : Tb_N. `G` : Aut_n et « si `¬G`, tout contingent a un but donné » | »
« | Ac_N | **les deux** | `G` : Eb_A (R-8). `¬G` : Don_A et Aut_0 | »
« | Fdn | **les deux** | `G` : Fde. `¬G` : Nob, Fdt et « aucune fin dernière n'est nécessaire » (R-1) | »
« | Fdm | **les deux** | `¬G` : Fdt. `G` : R-4 | » ; « | Fdt | `¬G` | Fdm | »
« | Ov_e ; Ov_F | **les deux** | `G` : l'une avec l'autre et Eb_O. `¬G` : l'une avec l'autre, Don_O et Ov_0 | »
Aux entrées de Nob, Ac_N, Fdn, Fdm, Ov_e et Ov_F (l. 196, 272, 214, 216, 224, 226), remplacer « Camp : `¬G`, » ou « Camp : `G`, » et ce qui suit jusqu'au point par « Camp : **les deux**, à part (table B). »

**R-6. Prémisse de la route R-5, récrite autrement aux hypothèses. NON VALIDE** sous les deux formes de la l. 296. Universelle (« aucune chose… n'a reçu ») : modèle 2. Forme de Par_s : ℭ, `Adopte(c, c)`, `Dit(a, c, c)`. T96, lui, est juste.
`hypotheses.md`, l. 296. Remplacer « « aucune chose contingente qui se propose un but n'a reçu de parole » sous sa forme de Par_s » par « « une chose contingente qui se propose un but n'a reçu aucune parole » (R-5, plus fort que Par_s ; nié par le modèle 2) ».

**R-7. T86 sous Cc : une hypothèse manque. NON VALIDE à la lettre.** Avec Cc et Lim_F1c seules, aucun choix ne tombe : `{a} / ∅`, `u → a`, `Vise(u, a, a)`, `Concourt(u, a)` a D sans Fo ; de même `{g, a} / {g}`. Avec Lim_F1e, ou Pc, huit tombent bien.
`resultats.md`, l. 60, et `hypotheses.md`, l. 266. Remplacer « les modèles gardant Lim_F1c » et « Lim_F1c gardée dans les modèles » par « les modèles gardant Lim_F1c et Lim_F1e » et « Lim_F1c et Lim_F1e gardées dans les modèles ».

**R-8. Sœurs des routes R-9 et R-10.** VALIDES, minimales, chacune à la même mesure que sa route.
`resultats.md`, après les sœurs de la route R-18, ajouter :
« - **Sœur de R-9** : si `¬G`, une chose de `r` sans cause dans `r` y vise une fin ; Ac_D ; le pont dans `r` ; Lim_F1c dans `r` : `G`. Sous `¬G`, cette chose prend cette fin (pont), a donc un but donné (Ac_D), donc une cause (Lim_F1c) : contradiction. Même mesure. Modèle commun : modèle 1. Témoins : le « si », modèle 2 ; le pont, ℭ, `Vise(a, c, c)` ; Ac_D, le même avec `Adopte(a, c)` ; Lim_F1c, modèle 2, `Vise(a, a, a)`, `Adopte(a, a)`. »
« - **Sœur de R-10** : si `¬G`, une chose de `r` y choisit une chose ; si `¬G`, ce qui choisit dans `r` vise ce qu'il choisit ; Lim_C1c ; Sans_D : `G`. Sous `¬G`, la chose choisie est visée et causée, donc a un but donné, contre Sans_D. Même mesure. Modèle commun : modèle 1. Témoins : le choix, modèle 2 ; la visée, ℭ, `Choisit(a, c)` ; Lim_C1c, modèle 2, `Choisit(a, u)`, `Vise(a, u, u)` ; Sans_D, ℭ, `Choisit(a, c)`, `Vise(a, c, c)`. »
Table des routes : à R-9, remplacer « aucune écrite, non cherchée » par « ci-dessous ; oui » ; à R-10, « aucune écrite ; R-17 » par « ci-dessous ; oui ». Supprimer « R-9 et R-10 vont vers `¬G` sans sœur écrite ; elle n'a pas été cherchée, et cette absence n'est pas un fait sur `G`. » `bilan.md`, l. 107 : remplacer « R-9 et R-10 n'ont pas de sœur écrite, et elle n'a pas été cherchée. » par « R-9 et R-10 ont chacune la leur, à la même mesure. »

**R-9. Trois phrases de refus fausses telles qu'écrites.**
- `hypotheses.md`, l. 170 (Sans_LP). « Le modèle 1, avec l'atome » ne nie pas Sans_DP si le donneur est `a` : il est nécessaire, et il vise. Remplacer « ℭ, ou le modèle 1, avec l'atome » par « ℭ, ou le modèle 1, avec l'atome (pour D, `u → a` et `Vise(u, a, a)`) ».
- `hypotheses.md`, l. 173 (Don_LP). `{g} / {g}`, `Vise(g, u, u)` nie Don_DP sans autre situation. Remplacer « (pour D, il vise alors dans une autre situation) » par « (pour D, il vise alors dans une autre situation, ou une chose absente de `r` ; sous Lim_F1c, seulement dans une autre situation) ».
- `hypotheses.md`, l. 206 (Ac_D). `{g} / {g, c}`, en `s2` `g → c`, `Vise(g, c, c)`, `Adopte(g, c)` : Ac_D, le pont et Lim_F1c y sont vraies, et un être nécessaire vise. Remplacer « ne peut dire qu'un être nécessaire vise » par « ne peut dire qu'un être nécessaire vise dans `r` ».

**R-10. M7-1 (c′) : la limite manque.** L'arbitrage la demande avec le critère et l'argument.
`bilan.md`, l. 131, après « donc M6-2. », ajouter : « Limite : le critère donne « une chose affirme », énoncé existentiel, alors qu'une observation est un énoncé atomique ou sa négation (journal, l. 74) ; il y faudrait une chose nommée, que le critère ne donne pas. » Même alinéa, remplacer « T12 (e) et L7 seraient à contrôler » par « T12 (e) et L7 ne seraient pas touchés, par lecture de leurs dépendances, non contrôlée par script ».

### Mineures

**R-11. « Ch_D, Aut_n et E1 ».** VALIDE. `hypotheses.md`, table B et l. 182 : supprimer « (à contrôler au recontrôle) » et « , à contrôler au recontrôle » ; ajouter à la ligne Ch_D : « `¬G` : Aut_d et Aut_0 ». Ces deux routes se répondent sans être à la même mesure ; la première donne aussi GP_F.

**R-12. Route R-17.** `resultats.md` : ajouter à sa ligne « Lim_C1c n'est requise que pour `¬`Aut_0 ; sans elle, GP_F suit déjà ».

**R-13. Table D, cible GP_F.** Ajouter : « ou Eb_D, Aut_n (T90 (a)) ; ou Eb_A, Ac_D, Aut_n (T90 (e)) ; ou Ch_D, Aut_n, E1 ; ou R-8, R-15, R-17 ». Aux formes en `_P`, on peut dire : « Lues « dans `r` », R-15 donne « un être nécessaire vise dans `r` », et R-16 sa négation. »

**R-14. Liste de l'excès.** `bilan.md`, l. 91, après « disent plus que leur conclusion n'en demande. », ajouter : « De même en T96 : vers `G`, Ac_N, Np, Cc et « ce qui a un but donné n'en prend aucun » (R-6) ; vers `¬G`, Ac_D, le pont, Lim_F1c, Lim_C1c, Np, Cc et Lim_Dit. »

**R-15. Deux phrases périmées sur le théiste.** Il assume Chv_r. `hypotheses.md`, l. 192 (Don_N) : remplacer « Le théiste ne la tient pas : il suspend H3_F. » par « Elle suit des positions révisées du théiste, par Chv_r. » L. 200 (Chv) : remplacer « C'est ce que le théiste aurait à ajouter pour passer de ses thèses à un but donné par Dieu » par « Le théiste n'en assume que la forme dans `r`, Chv_r, sans appui ».

**R-16. T94.** `resultats.md`, l. 247 : ajouter au nécessitariste « Ac_N niée, par Eb_A et non-H3_F ». L. 249 : remplacer « les constats de R-4 à R-7, R-12 et R-14 avec leur « si » » par « les prémisses de chacune des routes R-4 à R-7, R-12 et R-14, prises ensemble » ; pour R-6 et R-14, le constat et le « si » seuls ne contredisent pas `¬G`. L. 251 : remplacer « provisoires et à refaire » par « refaites au recontrôle », et la dernière phrase par « La réplique du naturaliste n'en nomme que deux ; trois suivent de ses thèses. »

**R-17. Atomes des routes R-15 et R-16.** `Vise(b, c, c)` et `Concourt(c, b)` nomment `b`, absent de ℭ et de 𝔑. Ajouter : « là où `b` n'existe pas, lire `u` ».

**R-18. T88 (f).** Aucun témoin n'y est écrit. Ajouter celui de Pr_c : `{g, b, c} / {g}`, `b → c`, `Vise(b, c, c)`.

**R-19. Mentions à lever.** « À contrôler au recontrôle » : `resultats.md`, l. 14, 92, 235 ; `premisses.md`, l. 14 ; `bilan.md`, l. 173 et 174 ; `index.md`, l. 16. Y dire « contrôlé dans la borne du recontrôle », sauf pour ce que la partie 9 laisse NON CONTRÔLÉ.

**R-20. Seizième question.** Elle est aux [décisions provisoires](../../../methode/decisions-provisoires.md), l. 266, et non au bilan. Ajouter à `bilan.md` : « 16. Quand tu demandes si la vie a un but selon que Dieu existe ou non, veux-tu dire un être nécessaire, ou un être nécessaire qui veut quelque chose ? (M7-12.) Les deux se séparent : le premier peut exister sans rien viser. Aucun camp n'y gagne sur `G` ; la réponse dit laquelle des deux questions est posée. »

## 9. Limites

- **Même modèle.** Je suis le même modèle que le formalisateur, les membres et le synthétiseur. Une erreur de lecture commune passe chez tous. Le script contrôle l'encodage ; que l'encodage rende le texte est une lecture.
- **Borne.** Trois choses nommables, une hors domaine, trois situations. Hors d'elle, la validité repose sur les preuves écrites.
- **NON CONTRÔLÉ** : les chaînes infinies (Acyc avec Pc en T90 (d), T91 (c)) ; les choix successifs de Th-2 ; L20 ; D55 et la lecture du tout, hors des modèles de T87 ; les provenances ; les coûts et leur type ; T12 (e), L7 et M6-2 sous M7-1 (c′) ; les camps au-delà de trois énoncés inscrits en plus de l'énoncé cherché.
- **Tables.** La colonne « Sert » vaut par ce qui a été cherché. Un énoncé que `G` rend vrai ne peut servir `¬G`, et inversement ; les autres ont été cherchés jusqu'à trois énoncés inscrits. Des routes plus longues restent possibles.
- **Conformité par lecture** : les textes de D-1 à D-30 sans contenu formel sont comparés à la main.
- **Second encodage.** Il recalcule les énoncés par une autre voie sur 3000 structures au hasard ; vingt-six formes préfixées y prennent l'une de leurs deux valeurs moins de vingt fois et sont donc peu éprouvées.
- **Recontrôle des corrections.** Les textes demandés en partie 8 sont contrôlés dans leur forme encodée ; leur report, une fois fait, ne l'est pas.
