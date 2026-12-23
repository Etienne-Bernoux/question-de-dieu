---
title: "Question de Dieu : M3, réplique, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, replique]
status: draft
updated: 2026-12-23
---

# Réplique : le sceptique

Objet : les verdicts provisoires du synthétiseur ([débat](../debat.md)) et les quatre autres premiers tours. Numérotation du débat : Th-n, Né-n, Sc-n, Na-n, C1 à C27. τ1, τ2, τ3 et les modèles 1 et 2 sont ceux des [résultats](../resultats.md). `s2` est, sauf mention, une seconde situation possible, sans instant.

Tout est fait à la main ; aucun script n'a été lancé. Ce qui n'est pas prouvé est dit intuition.

**Résultat d'ensemble.** Sur les 35 objections des autres membres jugées fondées, aucune ne tombe : chaque défaut visé existe. Pour 8, la correction ou le motif dit plus que la preuve ne porte ; je les conteste en portée. Je concède les 27 autres. Je cherchais un verdict faux et n'en ai pas trouvé ; ce que j'ai trouvé est surtout dans les corrections. Limite : les 14 objections fondées qui viennent de moi ne sont pas éprouvées ici ; c'est aux autres membres de le faire.

## 1. Réponses

### 1.1 Choix successifs en T37 (b) et (d)

Une précision d'abord : sur ce point, `debat.md` ne me contredit pas. Sc-2 y est fondée, et le bilan de M2 (« État ») range L7 et T26 (c) parmi les emplois du principe. Seul le [vérificateur](../tour1/verificateur.md) écrit « à retirer de M3 ».

**La récurrence ne suffit pas.** Pas par pas : pour chaque nombre `N`, elle donne une suite de causes de longueur `N`, ou une suite plus courte qui s'arrête. Si aucune ne s'arrête, on a une suite finie de chaque longueur, qui peuvent différer d'un `N` à l'autre. Or (b) parle d'une suite : pour la contredire, il en faut une seule, infinie. L7, étape 3, la construit en choisissant une cause à chaque pas, sans fin et sans règle.

**On ne peut pas l'éviter par une autre preuve.** Dérivation : T37 (b) et (d), si elles valent dans tout modèle daté, donnent le principe lui-même.

1. Soit un ensemble `X` non vide et une relation `R` telle que, pour tout `x` de `X`, il y ait un `y` avec `R(x, y)`.
2. Modèle : `r` a pour domaine les couples `(x, n)`, `n ≥ 1` ; `(y, n+1)` est cause de l'existence de `(x, n)` si et seulement si `R(x, y)` ; `(x, n)` est présent au seul instant `-n`, les instants étant les entiers négatifs ; `s2` est vide.
3. FE, l'irréflexivité et Acyc valent (`n` croît de l'effet à la cause). E1 y est vraie sous la forme `∃x (x = x)`. Pc vaut. Chaque couple a un premier instant et des instants antérieurs : il a commencé aux deux sens, et MC_ci, Deb_c,i valent. Chaque couple a une cause : Com_i, Pr_c valent.
4. Toute chose de `r` y a une cause et est dans le temps. La conclusion de T37 (b), « un inévitable existe sans cause », et celle de (d), « une chose existe sans cause et hors du temps », y sont fausses.
5. Donc (b) est fausse dans `r`. Une suite finie s'y prolonge toujours ; (b) n'est donc fausse que s'il existe une suite infinie `(x1, n), (x2, n+1), …`. Les éléments `x1, x2, …` de `X` qu'elle contient vérifient `R(xk, x(k+1))` à chaque pas : c'est ce que le principe affirme.

Retirer le principe de T37 (b), (d) reviendrait donc à le démontrer. Il est superflu dans trois cas : domaine fini ; règle donnée d'avance (les choses rangées par des entiers, prendre chaque fois la première) ; longueur des suites majorée. Le troisième est T36 (d), où la borne est `B/ε` ; en T36 (c), `u1` est fixé une fois et chaque récurrence est finie. Le vérificateur a raison pour T36, non pour T37.

**Texte demandé.** Garder la ligne 12 de C7. Statut de T37 (b), deuxième et troisième parties, et (d) : « DÉMONTRÉ SOUS HYPOTHÈSES [celles de la ligne] et choix successifs ». La seconde partie ajoutée à (d) par C17 et la route de C5 vers `G` prolongent aussi une suite : même mention.

### 1.2 Question 1 : O6

Je retire la seconde moitié. « Le refus n'est pas neutre » prenait « servir » au sens large, que Sc-4 refuse. Aucune route complète vers `G` dont les prémisses soient inscrites ne part de ce refus : il y manque que des instants existent dans toute situation et n'y dépendent de rien.

Texte pour la ligne 13, à la place de « (L10) » : « Refuser cette ligne donne D21 (b). Aucune route démontrée vers `G` ou vers `¬G` ne l'a pour prémisse, ni elle ni son refus. »

### 1.3 Question 2 : Suiv et Rep

La question est juste, et ma conclusion y perd.

- **Suiv′**, avec la réserve de Rep : « si, à un instant de `r`, rien n'est présent, et si rien n'est hors du temps de `r`, rien n'est présent ensuite ».
- **Ce qui reste.** Soit PI_d, une chose présente maintenant, Réal et Suiv′. Si toute chose était contingente et dans le temps, un instant passé serait vide (Réal), et rien ne serait présent maintenant (Suiv′). Donc un inévitable existe, ou un contingent hors du temps. Ajouter Ct ferme la seconde branche et rend l'inévitable.
- **Refus de Suiv′.** « Tu poses qu'à un instant rien n'est présent, que rien n'est hors du temps, et qu'une chose est présente ensuite. Aucune contradiction : modèle 1 avec τ3, où `G` est vrai ; modèle 2 avec τ3, où `□¬G` l'est. Coût métaphysique : une chose vient après un temps vide, sans rien qui existe hors du temps. »
- **Coût de Suiv sans réserve.** Elle est fausse dès qu'une chose est présente après un instant vide, quoi qu'il y ait hors du temps : elle exclut MC_v dès qu'une chose est dans le temps. Suiv′ ne l'exclut que si rien n'est hors du temps. Je remplace Suiv par Suiv′.
- **Faiblesse que je n'avais pas dite.** Réal suppose que toute chose de `r` est contingente : elle est vraie à vide dès qu'un inévitable existe, donc dès que `G` est vrai. Sous Suiv, avec une chose présente maintenant, Réal équivaut à « si PI_d, un inévitable existe ». La route n'apprend rien de plus que Réal. Épu a le même défaut. À écrire dans C6 (mention, 3.3).

### 1.4 Question 3 : la ligne 13

**Statut : hypothèse nommée, hors du socle, candidate au rang d'axiome.** Je ne la refuse pas et je ne l'accepte pas. C'est la place que l'examen donne à Acyc en attendant l'utilisateur.

Ce que l'on garde sans elle :

- L10, T31 à T39 comme énoncés sur les modèles datés. L'axiome du §1 couvre « les objets d'un modèle, les ensembles et les suites de ceux-ci, et des nombres ». Les instants de tous les modèles écrits dans M3 sont des nombres. Pour un ordre quelconque, l'ensemble `I(s)` fait partie du modèle : c'est ma lecture du texte, à confirmer.
- T35 entier comme énoncé sur ces modèles, et la preuve de T36 (d), (e).

Ce que l'on perd : le passage à la situation réelle. « Le passé réel a duré… », « dans `r`, MC_d » deviennent « SOUS HYPOTHÈSES ligne 13 et HTr, avec une durée ». Les conséquences de T35, T36 (d), (e) et T37 (b) à (d) lues de la situation réelle prennent cette mention ; les énoncés, non.

## 2. Verdicts des autres membres

### 2.1 Contestés en portée : 8

**Né-1 et Th-6 (C3).** *Tenu* : les dérivations sont valides et la case « néant démontré » est fausse. *Contesté* : C3 donne la route pour un équivalent, du côté de `¬G`, des routes de C4 vers `G`.

- Preuve. H2_d et H2_s disent « si `G` est vrai dans `s`, alors… » : elles sont vraies à vide dès que `□¬G` est vrai. Nht aussi. Sous les autres prémisses de C3, H2 donne `¬G` (Né-1) et `¬G` donne H2 : elles s'équivalent. Tout le poids de la conclusion est dans H2. Aucune prémisse de C4, ligne 2 (MC_p, Préc_f, Pr_c, Pc, Pn_i), n'est ainsi entraînée par `G` : pour Pr_c, `r` de domaine {`g`, `c`}, `s2` de domaine {`g`}, sans cause ; pour les autres, le même modèle avec, selon le cas, un temps sans premier instant occupé, une cause hors du temps, une cause hors du domaine, ou un second inévitable qui a une cause dans une seule des deux situations.
- Ce que la route établit : une incompatibilité, à la charge de qui tient `G` avec H2. C'est le cas du nécessitariste, dont la thèse 2 donne H2_s.
- **Une route vers `¬G` sans ce défaut.** Soit **Iso** : « toute chose qui existe dans `s` y est cause de l'existence d'une chose, ou effet ». Dans une même situation `s`, Iso, Préc_f, MC_ci et Com_i entraînent `□¬G`. Preuve (RC) : par Iso, toute chose de `s` est l'un des termes d'un lien de cause ; par Préc_f, elle est dans le temps ; par MC_ci, elle a commencé ; par Com_i, elle a une cause, dont elle dépend (D19). Aucune n'est nécessaire (D2) : `¬G` dans `s`, donc `□¬G` (T3d). C'est la route de HT0 en C5, HT0 étant tirée d'Iso et de Préc_f.
- Prémisses compatibles : modèle de T36 (e) (`cn` au seul instant `-n`, `c(n+1)` cause de l'existence de `cn`, `s2` vide).
- Aucune n'est de trop ; `G` est vrai dans chaque témoin, `w` ou `g` existant dans les deux situations sans cause :
  - sans Préc_f : `w` hors du temps, cause de l'existence de `c`, instants `0` et `1`, `c` à `1` ;
  - sans MC_ci : temps de τ2, `w` présent à tous les instants, cause de `c`, présent à `0` seul ;
  - sans Com_i : `w` à `0`, `c` à `1`, `w` cause de `c` ; pour `i = 2`, un instant vide de plus avant `0` ;
  - sans Iso : modèle de T36 (e), avec `g` en plus, hors du temps, sans lien de cause.
- Aucune n'est entraînée par `□¬G` : modèle 2 pour Iso ; modèle 2 avec τ2 pour MC_ci, avec τ3 pour Com_i ; modèle de T37 (c) pour Préc_f.
- Coût d'Iso : elle est fausse dès qu'une chose existe sans être ni cause ni effet. Je ne la pose pas.

**Né-4, Th-8, Na-15 (C8).** *Tenu* : du seul socle, aucun ensemble de `¬Avec(a, e)` ne donne `¬E(a)`. *Contesté* : « Pc ne se réfute plus que par une observation `¬E(a)` ». Le pas commun, « mettre `a` hors du temps », emploie une prémisse non déclarée : qu'une chose puisse être hors du temps, c'est-à-dire que HT0 ne soit pas posée.

- Preuve. Sous HT0, toute chose qui existe est présente à un instant, donc `Avec(a, a)`. Alors `¬Avec(a, a)` donne `¬E(a)`, et, avec `Cause(a, b)`, Pc est fausse dans `r`. Cette incompatibilité réfute la conjonction de Pc et de HT0, non Pc seule.
- La réserve d'identité de T38 (b), jugée superflue, retrouve alors son rôle : `¬Avec(a, e)` avec `a = e` donne `¬Avec(a, a)`.
- Limite : `¬Avec(a, a)` parle de tous les instants. Qu'un enregistrement puisse le porter n'est pas établi ; je ne l'affirme pas.
- Texte : « Du seul socle, sous D8 (a), aucun ensemble d'absences datées ne donne `¬E(a)`. Jointe à HT0, Pc reste exposée à `Cause(a, b)` et `¬Avec(a, a)`. »

**Né-3 (C9).** *Tenu* : D8 (b) peut fermer la route de U0. *Contesté* : « ferme la route de U0 vers `¬G` là où **une** cause a cessé d'exister ». Il faut que toutes les causes d'une chose aient cessé.

- Contre-modèle, sous D8 (b), à l'instant `1` : existent `b`, `c1`, `c2`, … ; `c1` est cause de l'existence de `b`, `c(n+1)` de celle de `cn`. La chose `a`, présente à `0` seul, est aussi cause de `b`. À `1`, une cause a cessé d'exister, et chaque chose a une cause qui existe : U0 est vraie, sa route reste ouverte.
- Le nécessitariste l'écrivait dans sa « Limite » ; l'erreur est dans la correction. Son modèle suppose aussi que l'extension de la cause ne change pas d'un instant à l'autre, comme T38 (d) : à dire.
- Texte : « D8 (b) ferme L7 là où un effet survit à une de ses causes ; elle ferme T27, vers `G`, et la route de U0, vers `¬G`, là où un effet survit à toutes ses causes ; elle laisse la route de Pr. » La condition est la même pour T27 et pour U0.

**Na-1 (C8).** *Tenu* : deux enregistrements reproduits, `F(a)` et `¬F(a)`, se retirent l'un l'autre. *Contesté* : en faire un coût de D8 (a). La contradiction vient de ce que les extensions sont fixées par situation (§1) ; elle est la même sous D8 (c) et sous l'option (d) de la décision 2, et valait en M0. Seule D8 (b), qui date tout, y échappe. À inscrire à la décision 1 ter, « coût de toute option qui ne date pas les propriétés », non à la charge de (a).

**Na-3 (C4, ligne 3).** *Tenu* : MC_p et Préc_f donnent une chose sans cause. *Contesté* : « Pr_c en fait un inévitable, Pr_i un fait brut ». Ce n'est pas un contraste : sous « aucune retenue », toute chose qui existe sans cause est un fait brut, être nécessaire compris (D6, T16). Texte : « Pr_c en fait un inévitable, Pr_i un contingent ; dans les deux cas, un fait brut. »

### 2.2 Concédés : 27

- **Th-1** : Ct avec MC_ci donne bien Deb_c,i, HT0 donne Deb_i.
- **Th-2** : seuls des instants occupés servent en T36 (c) à (e).
- **Th-3** : deux durées sur τ2, l'une bornée, l'autre non ; refait.
- **Th-4** : mêmes récurrences finies qu'en Sc-2.
- **Th-5** : contraposée de Deb_c,2 ; aucune prémisse de cause ; Deb_c n'est pas entraînée par `G`.
- **Th-7** : fermer une route vers `G` n'est pas donner `¬G`.
- **Th-9** : le contingent sans premier instant y est précédé et causé.
- **Th-10** : dater sous D21 (b) change le nombre des choses.
- **Th-11** : `1 - 1/n` et `1` séparent bien les deux prémisses.
- **Né-2** : Préc entraîne D25 (2) pour l'effet.
- **Né-5** : modèle 1 avec τ2 ; le coût demandait MC_ci.
- **Né-6** : une chose hors du temps n'est pas pour autant une cause ; sa forme renforcée est valide, sous choix successifs.
- **Né-7** : MC_v et MC_c sont vraies à vide.
- **Né-8** : les quatre contre-modèles tiennent.
- **Né-9** : même constat qu'en Sc-12.
- **Né-10** : `g` présent aux instants de `x` garde les huit valeurs.
- **Na-2** : la seconde moitié de D8 (a) ne pose aucune condition.
- **Na-4** : un terme défini n'est pas atomique au sens de D18.
- **Na-6** : `r` sans instant vérifie le socle et E1.
- **Na-7** : les cas d'échec sont réels ; mon contre-exemple infini (Sc-10) va dans le même sens.
- **Na-8** : même pas qu'en Sc-9.
- **Na-9** : modèle juste, chaque `cn` n'y ayant qu'une cause.
- **Na-10** : Ac et E1 sont à dater sous D8 (b).
- **Na-11** : même pas que Th-10.
- **Na-12** : la cause hors du temps est à la charge des quatre prémisses, dans les deux camps.
- **Na-13** : trois temps que rien d'existant ne distingue.
- **Na-14** : même construction que Né-10.

Vérifié sans trouver de défaut, alors que je le cherchais : « Pc **partout** » en C4, ligne 2. Pn_i ne parle que d'objets qui existent dans une situation au moins. Avec `r` et `s′` de domaine {`z`}, `y` hors de tout domaine et cause de l'existence de `z` en `s′` seul, `z` présent à un unique instant de `r` : MC_p, Préc_f, Pr_c et Pc valent dans `r`, Pn_i vaut, et `G` est faux. La prémisse sert, et elle est déclarée.

Né-11, Na-5 et Na-16, partiels : verdicts acceptés.

## 3. Désaccords réels

1. **Choix successifs** : 1.1. À garder pour T37.
2. **Pc dans le temps** : (c). (a) laisse sans nom une thèse qui s'expose à l'observation, Pc_m ; la garder à part évite qu'une réfutation de l'une passe pour une réfutation de l'autre (T38 (a), (c)).
3. **« Sert »** : strict, comme la contrainte 8, « s'il sert à atteindre une conclusion visée ». Mais le texte de C21 est trop large : pour tout énoncé P, les prémisses P et « si P, alors `G` » forment une route démontrée vers `G`. Texte proposé :

   **Sert `X`** : figure parmi les prémisses, toutes inscrites au registre, d'une route démontrée vers `X`, dont aucune n'est superflue (un modèle témoin par prémisse retirée). La route est nommée avec toutes ses prémisses. Si l'une d'elles est entraînée par `X`, on l'écrit : « [prémisse] est entraînée par `X` ». « Ferme une route » et « ôte une épreuve » se disent avec ces mots, des deux côtés. Un énoncé qui sert les deux camps se signale des deux côtés.

   Le classement dépend alors de la liste inscrite : il est daté. J'ai envisagé d'exclure toute route dont une prémisse est entraînée par `X`, et je ne le propose pas : H1′ équivaut à `¬G` (T9), et le journal la signale à raison comme servant `¬G`. Une prémisse aussi proche de la conclusion est celle que la contrainte 8 veut voir signalée. D'où une mention, non une exclusion. Portent la mention : H2 et Nht vers `¬G` ; Réal et Épu vers `G`.
4. **Clause de présence** : dans MC_v seule. MC_v dit que le monde a commencé ; sans rien dans le temps, elle le dirait à tort. MC_c est un universel, comme Com et Deb ; vraie à vide, elle ne dit rien de faux. Avec ce choix, C3, C5 et T37 (d) ne changent pas, aucun témoin n'est à refaire, et T33 (b) garde sa condition, redevenue nécessaire.
5. **PI_d** : inscrire les deux jeux, le mien avec Suiv′ (1.3). Les deux conclusions deviennent la même disjonction ; Ct la réduit à l'inévitable dans l'un et l'autre.
6. **Camp de Préc_f** : les deux. Vers `G`, C4, ligne 2 ; vers `¬G`, avec Iso (2.1), et avec H2 sous la mention.
7. **a-mesure** : c'est mon (a′). J'accepte le nom.
8. **MC_d ou PI_d** : HTr et une durée sont requises. Sans instant dans `r`, aucune des deux n'est vraie (Sc-7).
9. **Miroir par MC_p** : écrire les deux. Avec Pr_i, dire que MC_p ne sert pas ; avec Cnt_1 et H2, qu'elle sert et que H2 porte la mention.
10. **`Avant`, `Avec`, `Dur_q`** : stipulées et exclues des bases, sous le contrôle demandé au vérificateur. L'exclusion change le texte de D18 : elle revient à l'utilisateur (partie 5, 1 bis).
11. **Refus de Deb_c** : j'accepte C20.
12. **Ligne 13** : 1.4.

## 4. Corrections C1 à C27

### Provenance (contrainte 6)

Aucune des prémisses nouvelles n'a de source. Colonne à écrire pour chacune : « proposée par [membre], hypothèse, à admettre ou non par l'utilisateur ».

| Prémisse | Proposée par | Remarque |
|---|---|---|
| Ct, HT0, Nht | théiste | Nht est mon HT ; garder Nht |
| Épu, Rep, Étp | théiste | Épu : mention, entraînée par `G` |
| Réal, Suiv′ | sceptique | Réal : mention, entraînée par `G` |
| Iso | sceptique, en réplique | à éprouver par les autres membres |
| HTr | sceptique et naturaliste | |
| MC_o | synthétiseur, d'après Th-2 et Na-3 | définition ; dépend de la durée nommée |
| Perm | nommée en C23 | renvoyée à M4 |

### Symétrie de C3 à C6

- **C3** : la garder, avec la mention, et la ranger aussi parmi les conjonctions incompatibles. Ajouter : « Dans une situation, Iso, Préc_f, MC_ci et Com_i entraînent `□¬G`. DÉMONTRÉ SOUS HYPOTHÈSES Iso, Préc_f, MC_ci, Com_i. Sert `¬G`. »
- **C4** : ligne 1, juste. Ligne 2, juste. Ligne 3 : « Pr_i un contingent » (Na-3) ; mention pour H2.
- **C5** : la route vers `G` et son miroir sont de même force ; aucune prémisse n'y est entraînée par la conclusion. Le corollaire n'est écrit que vers `¬G`. Son pendant : « Dans `r`, Ct, Com_1 et "tout ensemble non vide d'instants a un premier terme" donnent Pr_c ; avec E1, Pc et (b), un inévitable sans cause ; avec Pc partout et Pn_i, `G`. » Preuve : un contingent est dans le temps (Ct), y a un premier instant, donc a commencé au sens (1), donc a une cause. Statut : sous ces hypothèses et les choix successifs ; établi avec observation (E1).
- **C6** : ajouter la ligne Iso ; Suiv′ pour Suiv ; la mention pour H2, Nht, Réal, Épu. « Aucune route trouvée » remplace partout « néant démontré » : juste.

### Hypothèses tues et formulations à changer

- **C2** : juste, avec deux ajouts. Préc_ε n'est interne à `s` que sous la forme de C11, `ε` choisi dans chaque situation. Sont aussi internes : HT0, Iso, Rep, Suiv′, MC_o, Pc_m ; ne le sont pas : Réal, Épu, Perm.
- **C8, C9** : textes en 2.1.
- **C11** : « tout ordre total ne porte pas de durée » n'a pas de preuve écrite. La voici. Une durée donne une fonction strictement croissante des instants vers les réels : `0` en un instant fixé `t*`, `d(t*, t)` après, `-d(t, t*)` avant. Prendre pour instants les couples (réel, `0` ou `1`), rangés par le premier terme, puis par le second. Pour chaque réel `x`, les images de `(x, 0)` et de `(x, 1)` bornent un intervalle qui contient un nombre rationnel ; ces intervalles sont disjoints. Il y aurait autant de rationnels que de réels : impossible.
- **C12** : le refus de HTr, « tu poses qu'aucune chose de la situation réelle n'est présente à un instant », est inexact. Contre-exemple : trois instants dont deux ne sont pas ordonnés entre eux, une chose présente à chacun ; `r` n'a pas de temps au sens de D21 (a), l'ordre n'étant pas total, et des choses sont présentes à des instants. Dans l'autre sens, un temps où rien n'est présent, comme en Né-7, vérifie HTr. Texte : « Si tu nies HTr, tu poses que la situation réelle n'a aucun instant, ou que « avant » n'y ordonne pas tous les instants entre eux. Si tu nies qu'elle ait une durée, tu poses que cet ordre n'en porte aucune. Aucune contradiction. »
- **C13** : « aucun résultat de M3 n'est démontré sous (b), sauf L11 (c) » est trop fort. Les implications de T33 (a), T34 (b) et T36 (c) à (e) n'emploient ni que les instants soient hors du domaine, ni L10 : elles valent sous (b). Les témoins, eux, sont à refaire ; celui de T36 (e) y tombe sous (b1), où un instant n'a pas de cause que Préc_ε admette. Ajouter que, sous (b1), HT0 est fausse dans toute situation qui a un temps, et Ct dès qu'un instant y est contingent : les deux routes de C5 y sont touchées, dans les deux sens.
- **C17** : le statut porte les choix successifs, seconde partie comprise (1.1).
- **C21** : texte en 3.3.
- **C1, C15, C16, C18 à C20, C22 à C27** : aucune hypothèse tue trouvée. C10 et C14 : partie 5, 1 bis, et 3.4. C7 : 1.1.

## 5. Décisions

| N° | Options exhaustives ? | Camp et coût | Ma position |
|---|---|---|---|
| 1. Temps | oui, avec les ajouts du débat | exacts ; (b1), (b2) à compléter par C13 | (a) comme instrument ; ligne 13 en hypothèse (1.4) |
| 1 bis. Relations datées | oui | **(i) n'est pas neutre** au sens de la règle 1 : elle change le texte de D18. Le point 11 des [décisions provisoires](../../../methode/decisions-provisoires.md) écarte, pour Pc, une option au motif qu'elle « rouvre la rédaction de D18 » ; à même mesure, (i) aussi. (iii), « sert `¬G` » : la route n'est pas écrite | (i) si l'utilisateur l'admet ; d'ici là (ii), seule neutre |
| 1 ter. Changement de propriété | oui | y mettre le coût de Na-1 | (i) |
| 2. D8 | oui | (b) : corriger selon 2.1 (Né-3) | (a), par la règle 4 |
| 3. Commencer | « (1) ou (2) » examinée ci-dessous | exacts | les deux indices |
| 4. Mots nus | oui | exacts | (a), clause dans MC_v seule |
| 5. Pc | oui | exacts | (c) |
| 6. Statut des hypothèses | oui | ajouter Iso, et aux conjonctions incompatibles : Iso, Préc_f, MC_ci, Com_i, `G` ; H2_s, un contingent, Préc_f, MC_ci, Com_i ou Cnt_i, `G` ; H2, MC_p, Préc_f, Cnt_1, `G` | (a) |
| 7. Passé réel | non : MC_v et MC_c manquent | (b), (c) : dire qu'elles demandent HTr ; une durée pour MC_d et PI_d seulement | (a) |
| 8. « Sert » | non : manque (s′), le sens strict de 3.3, avec liste inscrite, témoins et mention | ci-dessous | (s′) |
| 9. HTr | oui | (ii) dépend de 1 bis (i), donc de D18 | (i) |
| 10. Donnée mesurée | oui | exacts | (iii) |

**1 bis (iii).** La route existe, il faut l'écrire. Si `Avant` entre dans les bases, `Avant(a, x)`, vraie, donne `E(x)` : `x` dépend de `a`. Si, dans une situation, toute chose est précédée d'une autre, aucune n'y est nécessaire : `□¬G`. Prémisses : (iii) et « toute chose qui existe est précédée d'une chose ». Témoin : `cn` présent à `-n`, `s2` vide.

**3, « (1) ou (2) ».** « A commencé » y veut dire : au sens (1) ou au sens (2). Com sous ce sens équivaut à Com_1 et Com_2 ensemble, donc est plus forte que chacune ; Deb, Deb_c et MC_c y sont plus faibles que sous chaque indice. T37 (a) reste valide, une chose qui a commencé en l'un des sens recevant une cause. Aucun camp de plus ; coût : l'observation d'un commencement (Sc-9) n'y dit plus lequel.

**2 et 8.** Le débat veut régler la 8 avant la 2. Ce n'est pas requis : l'utilisateur a donné ses mots sur D8 (« tout ce qui existe, a existé ou existera »), et la règle 4 passe avant la règle 1. (a) est retenue sous les deux sens de « sert » ; seul le signalement change.

### Décision 8 : effet sur M0 à M2

| Ligne | Aujourd'hui | Sous (s′) |
|---|---|---|
| Acyc | sert `G` | Classement inchangé, **motif à récrire**. Route : Fin et Acyc donnent (b) (L11 (a)) ; avec E1, Pr_c et Pc, un inévitable ; avec Pc partout et Pn_i, `G`. Acyc n'y est pas superflue : `s1` de domaine {`a`, `b`}, chacun cause de l'existence de l'autre, `s2` vide, vérifie Fin, E1, Pr_c et Pc, sans inévitable. Demande que Fin soit inscrite. « Ôte à (b) sa seule réfutation » se dit « ôte une épreuve », non « sert » |
| R1, lecture de (b_s) | sert `G` | Inchangé, par T27 ; « ferme la route de Pr vers `¬G` » devient une seconde mention |
| Pc | hypothèse, sert `G` | Inchangé, par L7 et L4. Pc admise comme axiome « sert `¬G` » (point 11) par H2 et un contingent : la route est à nommer, avec la mention que H2 est entraînée par `¬G` |
| Pn, Pn_i | sert `G` | Inchangé, par L4 et L7 |
| H2_d, H2_s, avec la négation de Pr_c | sert `¬G` (T29 (a)) | Inchangé, avec la même mention |
| Pr, Pr_i, Cont, U0, Sv | sert `¬G` | Inchangé |

**(s′) rouvre-t-il une décision du journal ?** Aucun classement de ce tableau ne change. Deux motifs du [journal](../../../methode/journal.md) ne s'accordent plus à la lettre :

- la valeur « raisons de soi retenues pour les seuls contingents » y est signalée « sert `¬G` : elle ferme L7 et garde la route de Pr ». Le premier motif est au sens large ; le classement tient par le second, si une valeur du paramètre compte comme prémisse des routes qu'elle garde ;
- l'irréflexivité de la cause, prémisse de « Pr entraîne `¬G` » et de L7, « ne sert aucun camp ». Sous (s′), on dirait « sert les deux ». La décision, l'inscrire comme partie du sens de D4, n'en dépend pas.

Aucune décision n'est donc rouverte sur le fond ; les deux motifs sont à signaler à l'utilisateur.

**Le sens large** ne déplace aucun camp du tableau : les effets qu'il ajoute à Acyc, à R1 et à Pc vont vers le camp déjà signalé. Mais il étend la contrainte 8, qui dit « atteindre une conclusion visée », et il ôte à la règle 1 toute option neutre à la décision 2 (débat, partie 5). Qu'il fasse servir les deux camps à presque tout énoncé est une intuition. L'étendre demande une décision de l'utilisateur.

### Sous quel statut M3 avance en attendant

La ligne 13 n'est pas un axiome tant que l'utilisateur ne l'a pas admise (contrainte 8). M3 peut se clore à titre provisoire ainsi :

1. les définitions du temps et les résultats L10, L11, T31 à T39 sont énoncés sur les modèles datés, sans la ligne 13 ;
2. tout énoncé sur le passé de la situation réelle porte « SOUS HYPOTHÈSES ligne 13 et HTr », et une durée là où elle sert ;
3. la ligne 13 est au registre « HYPOTHÈSE, candidate au rang d'axiome, hors du socle tant que l'utilisateur ne l'a pas admise » ;
4. aucun module suivant n'emploie un énoncé du point 2 sans reprendre cette mention.

Si l'utilisateur la refuse, seuls les énoncés du point 2 tombent, ou se relisent sous D21 (b), (c) ou a-mesure.

## 6. Certification croisée du nécessitariste

Relues dans [sa fiche](../../../population/ph-necessitariste.md) : les lignes révisées par f30c7ea (17:41), à la lumière de 3efd770 (18:07), qui applique S8 à S14 et n'a pas touché la fiche. Refaits à la main : « (b) entraîne Acyc » (un cycle répété sans fin est une suite sans dernier terme) et ses modèles.

| Objection | État dans la fiche |
|---|---|
| S8 : Acyc employée sans le dire | conforme ; L7 ne l'emploie pas |
| S9 : épreuve perdue par (b) | conforme, écrite |
| S10 : états d'Acyc et de (b3) | conforme, distingués |
| S11 | conforme |
| S12 : « seule » épreuve | conforme, conditionnelle |
| S13 : Pn_i | conforme, hypothèse |
| S14 : « jusqu'à ratification » | **écart** : la formule reste aux lignes 61, 86 et 101. À remplacer par « tant que l'utilisateur ne l'a pas admise » (C27) |

Certifiées : ces lignes ne caricaturent pas la position et ne lui prêtent aucune prémisse qu'elle ne déclare. La réserve est de forme. À noter pour la suite : la finitude, que la fiche dit hors registre, est nommée Fin en M3 ; la ligne sera à relire si elle est inscrite.
