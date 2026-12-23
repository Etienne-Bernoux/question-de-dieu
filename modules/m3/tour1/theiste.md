---
title: "Question de Dieu : M3, premier tour, le théiste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, objections, theiste]
status: draft
updated: 2026-12-23
---

# M3, premier tour à l'aveugle : le théiste

Texte visé : brouillon du commit af8ddc0. `r` est la situation réelle ; les modèles 1 et 2 et les temps τ1, τ2, τ3 sont ceux de [résultats](../resultats.md). Une objection « sert G » ou « sert ¬G » selon ce que sa correction ajoute ; je signale les deux.

Contrôle : O1, O5 et O6 ont été énumérées sur un script de travail non versé, à refaire par le vérificateur : deux situations, trois objets, au plus deux instants dans `r` et un dans l'autre, (b) remplacée par l'absence de cycle. Aucun contre-exemple aux trois implications ; la variante d'O5 au sens (1) en a, comme annoncé. Un contrôle borné n'est pas une preuve. Les autres objections ne reposent que sur les preuves écrites ici.

Trois énoncés sans nom dans le brouillon me servent à écrire les objections. Je les propose comme hypothèses à nommer, je n'en pose aucune :

- **Ct** : dans une situation, tout contingent qui existe est dans le temps ;
- **HT0** : dans une situation, toute chose qui existe est dans le temps ;
- **Nht** : dans toute situation, tout être nécessaire qui existe est hors du temps.

## 1. Objections

### O1. Le commencement sert encore, et dans les deux sens : la route et sa route miroir manquent

- **Cible** : [résultats](../resultats.md), T37, première conséquence (« il faut Deb_c, qui avec Com donne Pr_c […] et le commencement du monde n'y sert plus ») ; [hypothèses](../hypotheses.md), tableau des camps ; D22, « si tu nies que « hors du temps » ait un sens ».
- **Type** : camp mal décrit, coût omis.
- **Énoncé** : Deb_c n'est pas requise. Une hypothèse strictement plus faible, Ct, suffit si l'on garde MC_ci, et c'est alors le commencement qui fait le travail. La même construction avec HT0 au lieu de Ct donne `□¬G`. Le brouillon ne nomme ni l'une ni l'autre route.
- **Preuve**. RC, `i` valant 1 ou 2, tout dans `r`.
  1. Ct et MC_ci entraînent Deb_c,i : un contingent qui existe est dans le temps (Ct), donc a commencé (MC_ci). La réciproque est fausse. Ct est strictement plus faible que Deb_c,i : modèle 2 avec τ2, `a` est dans le temps et n'a pas commencé.
  2. *Vers G.* Com_i, MC_ci et Ct donnent Pr_c dans `r` (1, puis T37 (b)) ; avec E1, Pc et (b) dans `r`, un inévitable `z` existe sans cause dans `r` (T26 (c)) ; il n'a pas commencé (Com_i, contraposée), donc est hors du temps (MC_ci) ; avec Pc partout et Pn_i, `G`. Sans passer par Pr_c : T37 (d) donne une chose sans cause et hors du temps ; Ct dit qu'elle n'est pas contingente. Prémisses compatibles : le modèle de T37 (b).
  3. *Vers ¬G.* Com_i, MC_ci et HT0 donnent Deb_i dans `r` (toute chose est dans le temps, donc a commencé), d'où `□¬G` (T37 (a)). Prémisses compatibles, avec un commencement du temps : le modèle de T36 (b), `s1` désignée de domaine {`c1`, `c2`, …}, `c(n+1)` cause de l'existence de `cn`, `cn` présent au seul instant `1/n`, instants `0` et `1/n`, `s2` vide. Chaque `cn` a commencé aux deux sens et a une cause ; Com_1, Com_2, MC_c1, MC_c2, HT0, MC_t, MC_d, MC_v, Pc, Préc_f et Acyc sont vraies ; (b) est fausse, `□¬G` est vrai.
  4. Corollaire. Si tout ensemble non vide d'instants de `r` a un premier terme, MC_c1 est vraie (T33 (d)) : un tel commencement, Com_1 et HT0 donnent `□¬G`. « Sert ¬G : néant démontré » n'est donc pas à lire comme « un commencement ne sert que G ».
- **Proposition** : remplacer « il faut Deb_c […] n'y sert plus » par : « Pour atteindre un inévitable, il suffit de Deb_c, ou de Ct jointe à MC_ci ; pour `¬G`, de Deb, ou de HT0 jointe à MC_ci ». Inscrire Ct (sert G) et HT0 (sert ¬G) au tableau, avec leur paragraphe de refus ; déplacer dans celui de HT0 le texte de D22, qui la dit déjà « une thèse ». Ct et HT0 se séparent comme Pr_c et Pr : la même hypothèse, sur les contingents ou sur toute chose. Sert les deux camps ; la seconde route me dessert.

### O2. T36 (c) à (e) demandent plus qu'il ne faut, et taisent le sens de « commencé » qui compte

- **Cible** : [résultats](../resultats.md), T36 (c), (d), (e) ; [hypothèses](../hypotheses.md), ligne MC_d ; [index](../index.md), décisions 4 (c) et 7 (b).
- **Type** : coût omis, asymétrie.
- **Énoncé** : ce qui, avec Préc_ε, exclut la régression n'est pas la durée du temps, c'est que les instants **occupés** soient bornés vers le passé. MC_v et MC_p y suffisent donc, même si PI_d est vraie. Et MC_p, avec Préc_f, donne une chose sans cause sans (b), sans Pc et sans délai minimal. Une route vers `¬G` part du même point.
- **Preuve**. RC. Une chose présente à un instant de `r` existe dans `r` (D22).
  1. *Forme générale.* MC_o : « pour un instant `t` où une chose est présente, les durées `d(u, t)`, `u < t` et `u` occupé, sont bornées ». Chacune de MC_t, MC_d, MC_v et MC_p l'entraîne, si une chose est dans le temps : pour MC_t et MC_d, toutes les durées du passé sont bornées ; pour MC_v, un instant `t0` précède tout instant occupé, donc `d(u, t) < d(t0, t)` ; pour MC_p, `t0` est le premier instant occupé, donc `d(u, t) ≤ d(t0, t)`. La borne vaut alors pour tout `t` occupé (calcul de T33 (a), restreint aux instants occupés).
  2. Préc_ε et MC_o entraînent (b) : les instants `un` de la preuve de T36 (c) sont occupés, et `d(un, u1) ≥ (n - 1)ε` les suppose non bornés.
  3. *Sans délai.* Sous MC_p, soit `x` présent au premier instant occupé `t0`. Sous Préc_f, une cause de `x` serait présente avant `t0`, contre MC_p : `x` n'a pas de cause. Avec Pr_c dans `r`, `x` est inévitable. Avec Pc partout et Pn_i, `G` (L7, étape 5). Ni (b), ni E1 à part, ni `ε`.
  4. *Route miroir.* Sous les mêmes MC_p et Préc_f, `x` a commencé au sens (1). Avec Cnt_1, `x` est contingent et sans cause : Pr_c est fausse. Avec H2, l'une ou l'autre lecture, `G` entraînerait Pr_c (T29 (a)) : donc `¬G`, et `□¬G` (T3d). Prémisses compatibles : modèle 2 avec τ1 (Préc_f et H2 vraies à vide). Corollaire : MC_p, Préc_f, Pr_c et Cnt_1 ne sont pas vraies ensemble.
  5. *Le délai reste requis pour (b).* Modèle : celui de T36 (b), plus `w` présent au seul instant `0`, sans cause ni effet. MC_p et Préc_f sont vraies, (b) est fausse.
  6. *T36 (e) dit trop peu.* U0, E1 et Préc_ε donnent la négation de MC_o (1, 2), donc PI_d, et de plus la fausseté de MC_v et de MC_p : à une durée passée aussi grande qu'on veut, une chose est présente.
- **Proposition** : énoncer (c) et (d) avec MC_o ; ajouter 3 et 4 comme lignes de T36, chacune avec son camp ; au tableau, écrire que MC_t, MC_d, MC_v et MC_p servent G avec Préc_ε et les autres, et que MC_p sert G avec Préc_f et Pr_c, `¬G` avec Préc_f, Cnt_1 et H2 ; ajouter Cnt_1 et Préc_f à « Sert ¬G, avec ». À la décision 4, retirer à MC_d le motif « ce que T36 emploie » comme avantage propre.

### O3. « La durée du passé » n'a pas de sens fixé pour la situation réelle

- **Cible** : [définitions](../definitions.md), D24, D26 (PI_d), D27 (MC_d) ; [index](../index.md), décision 7.
- **Type** : équivoque.
- **Énoncé** : D24 dit ce qu'est *une* durée sur `I(s)`, non laquelle. PI_d et MC_d, contradictoires pour une durée donnée, sont vraies l'une et l'autre du même temps, pour deux durées qui vérifient toutes deux D24. « La durée du passé est bornée », dit de la situation réelle, n'est donc pas encore une thèse.
- **Preuve**. Modèle 2 avec τ2 : instants `-n`, `n ≥ 0`. Première durée : `d1(-m, -n) = m - n`, pour `m > n` ; PI_d. Seconde : poser `f(-n) = -n/(n + 1)`, qui croît avec l'ordre des instants, et `d2(t, u) = f(u) - f(t)` ; `d2` est réelle, strictement positive et additive (D24), et toutes ses valeurs sont inférieures à 1 : MC_d. Mêmes instants, même ordre, même présence, mêmes causes. Préc_ε dépend du même choix : dans le modèle de T36 (e), elle vaut sous `d1` avec `ε = 1` ; sous `d2`, le délai de `c(n+1)` à `cn` est `1/((n + 1)(n + 2))`, sans borne inférieure positive.
- **Portée** : T31 à T36 tiennent, la durée faisant partie du modèle ; T36 (c) à (e) valent si Préc_ε et MC_d portent sur la même durée, ce qui n'est pas dit. Ce qui tombe est l'emploi de MC_d et PI_d comme « thèses sur la situation réelle » sans autre précision. MC_t, PI_s, MC_v, MC_p et MC_c n'ont pas ce défaut : elles ne tiennent qu'à l'ordre et à la présence.
- **Proposition** : écrire PI_d, MC_d et Préc_ε « pour une durée `d` donnée, la même dans tout énoncé qui les joint » ; à la décision 7, exiger de qui pose MC_d ou PI_d qu'il dise laquelle (une procédure de mesure, D14, et ce qui la prolonge au passé non observé) ; ajouter aux coûts de MC_d et de PI_d celui de ce choix. Neutre.

### O4. Un coût porté à tort : les choix successifs ne sont pas employés

- **Cible** : [résultats](../resultats.md), T36, « Repose sur » ; [prémisses](../premisses.md), ligne 12.
- **Type** : coût omis en sens inverse (coût compté à tort) ; prémisse superflue.
- **Énoncé** : (c), (d) et (e) se prouvent par récurrence finie. Elles ne reposent pas sur le principe que M2 laisse ouvert, et la preuve donne plus que (b) : une borne sur la longueur des suites.
- **Preuve**. RC. Soit `x0` dans `s`, sous Préc_ε, et `x0, …, xn` une suite finie, `n ≥ 1`, chaque terme cause de l'existence du précédent. `x0`, effet, est présent à un instant `t`. Q(`n`) : « `xn` est présent à un instant `u` avec `d(u, t) ≥ nε` ». Q(1) : Préc_ε appliquée à `x1` et `x0`. De Q(`n`) à Q(`n + 1`) : `x(n+1)` est présent à un `v` qui précède d'au moins `ε` tous les instants de `xn`, donc `u` ; par additivité, `d(v, t) ≥ (n + 1)ε`. Chaque Q(`n`) n'emploie qu'un nombre fini de pas ; aucune suite infinie d'instants n'est choisie.
  - (c) MC_d donne un majorant `B` des durées avant `t` : `n ≤ B/ε`. Une suite infinie donnée aurait des débuts de toute longueur : contradiction. Pour chaque `x0`, la longueur des suites de causes est bornée ; c'est strictement plus que (b), qui n'interdit pas à une même chose des suites finies de toute longueur (modèle : `x` causé par `y(n,1)`, `y(n,k)` par `y(n,k+1)` pour `k < n`, pour chaque `n ≥ 1`).
  - (d) Parmi les suites qui partent de la chose que donne E1, en prendre une de longueur maximale : son dernier terme existe dans `r` et n'y a pas de cause. Pr_c en fait un inévitable.
  - (e) Sous U0, par récurrence sur `n`, il existe pour chaque `n` une suite de longueur `n` ; Q(`n`) donne des durées aussi grandes qu'on veut : PI_d.
- **Proposition** : remplacer la preuve par celle-ci, retirer la ligne 12 des prémisses de T36, énoncer la borne sur la longueur en (c). Sert G par (d) et la charge de U0 par (e) : signalé des deux côtés.

### O5. Deb_c,2 donne un inévitable sans aucune prémisse de cause

- **Cible** : [hypothèses](../hypotheses.md), Deb_c et tableau ; D25, « Camp : aucun à lui seul » ; [index](../index.md), décision 3.
- **Type** : coût omis, prémisse glissée. L'omission sert ma position à tort.
- **Énoncé** : Deb_c,2 jointe à « une chose est présente au premier instant de `r` » entraîne qu'un inévitable existe, sans Com, sans Pr_c, sans (b). Deb_c,1 ne le fait pas. L'indice de « commencer » déplace donc une route vers `G`, ce que la décision 3 ne dit pas.
- **Preuve**. RC. Soit `x` présent au premier instant `t0` de `r`. Aucun instant ne précède `t0` : `x` n'a pas commencé au sens (2). Par Deb_c,2, contraposée, `x` n'est pas contingent ; il existe dans `r`, donc il est inévitable (D3, D20). Avec Pn_i, Pc et (b_L4), `G` (L4). Pour Deb_c,1, contre-modèle : modèle 2 avec τ1 ; Deb_c,1 est vraie, `a` occupe le premier instant, `□¬G`. Forme générale : dans `r`, Deb_c,i et la négation de MC_ci donnent un inévitable, avec la même preuve.
- **Proposition** : l'écrire dans « Ce qu'elle donne » et au tableau (« Sert G, avec : ou la négation de MC_ci dans `r`, Pn_i, Pc, (b_L4) »), et l'ajouter à la décision 3 : sous (2), poser Deb_c et un premier instant occupé, c'est poser un inévitable.

### O6. Préc_f a une route vers ¬G, que le tableau dit « néant démontré »

- **Cible** : [hypothèses](../hypotheses.md), Préc_f et tableau ; [index](../index.md), décision 6 (« Préc_f, Préc_ε […] servent `G` »).
- **Type** : camp mal décrit. L'omission sert ma position à tort.
- **Énoncé** : Préc_f, H2 (l'une ou l'autre lecture), Nht et l'existence d'un contingent dans une situation entraînent `□¬G`.
- **Preuve**. RC. Soit `c` contingent qui existe dans `s`. Supposons `G` dans `s`. Par H2_d ou H2_s, un être nécessaire `g` est cause dans `s` de l'existence d'une chose (de `c`, ou de l'avant-dernier terme de la suite). Par Préc_f, `g` est dans le temps de `s` ; par Nht, il est hors du temps : contradiction (A2). Donc `¬G` dans `s`, et `□¬G` (T3d). Prémisses compatibles : modèle 2 avec τ1, H2, Préc_f et Nht vraies à vide. Préc_ε, plus forte, donne de même.
- **Proposition** : écrire cette route au tableau et à la décision 6 ; Nht reçoit une ligne et un paragraphe de refus (sa négation est concevable : modèle 1 avec τ1, T32 (e)). « Elles coûtent en même temps à qui tient un être nécessaire hors du temps » devient le renvoi à cette ligne.

### O7. Fermer une route vers G n'est pas servir ¬G

- **Cible** : [définitions](../definitions.md), complément de D8 ; [index](../index.md), décision 2 (b) (« ce qui sert `¬G` »).
- **Type** : asymétrie, coût omis.
- **Énoncé** : l'index compte D8 (b) pour `¬G` parce qu'elle ferme L7 et T27. Aucune route vers `¬G` n'en est tirée. Et l'une des deux formes que le brouillon donne à D8 (b), prendre chaque instant pour une situation, rend contingent tout ce qui n'est pas toujours là : elle renforce Pr_c, ce qui n'est pas dit.
- **Preuve**. *Pas de route vers ¬G.* Modèle de T38 (d), plus `g` ajouté au domaine de chaque situation, sans cause ni effet, hors du temps : sous D8 (b), Pc est fausse à l'instant de `b`, et `g` y existe, hors du temps, comme partout : `G` reste vrai. *Contingence.* Si chaque instant compte pour une situation possible, soit `x` dans le temps, présent à `t`, absent à `t'` : `x` n'existe pas dans la situation `t'` ; il est contingent (D3). Tout ce qui a commencé au sens (2) est alors contingent : Cnt_2 devient vraie par définition, et T32 (a), au sens (2), tombe ; avec Pr_c, Com_2 suit.
- **Proposition** : écrire « (b) retire à `G` deux routes ; elle n'en donne aucune à `¬G` », et, pour (a), « (a) soustrait Pc à une épreuve ; elle ne donne aucune route de plus ». Ajouter à (b) le coût ci-dessus : une thèse sur la contingence y entre par le vocabulaire. Même mesure pour les deux options.

### O8. Ce que D8 (a) ôte à Pc est plus grand que ce qui est écrit

- **Cible** : [résultats](../resultats.md), T38 (b) et conséquence ; [index](../index.md), décision 2 (a) (« ôte à Pc une épreuve »).
- **Type** : coût omis. L'omission sert ma position à tort.
- **Énoncé** : T38 (b) limite le résultat à un ensemble « fini » de constats d'absence. Il vaut pour tout ensemble. Sous D8 (a), aucune absence constatée à des instants, si nombreux soient-ils, n'atteint Pc : il ne lui reste que `¬E(a)` admis comme tel, qu'aucun constat daté ne donne.
- **Preuve**. Modèle : `r` de domaine {`a`, `b`} et de choses `e` en nombre quelconque, infini compris, présentes dans le temps ; `s2` vide ; `a` cause de l'existence de `b` ; `b` présent à un instant, `a` hors du temps. Tous les `¬Avec(a, e)` sont vrais (D23), `Cause(a, b)` aussi, et Pc est vraie. Le sens formel de T24 (a) ne change pas (L10).
- **Proposition** : remplacer « aucun ensemble fini de constats » par « aucun ensemble de constats, fini ou non » ; écrire à la décision 2 : « (a) ôte à Pc toute épreuve par des absences datées ; T24 reste vrai, son second énoncé n'étant plus à portée d'un constat daté ». Dessert G ; je le demande.

### O9. Le coût de la négation de Deb_c est faux au sens (1), et hors du temps

- **Cible** : [hypothèses](../hypotheses.md), « Si tu nies Deb_c,i » : « une chose qui pourrait ne pas exister, sans que rien l'ait précédée ».
- **Type** : coût mal classé, asymétrie. L'erreur charge le refus d'une hypothèse qui sert G : elle me sert à tort.
- **Énoncé** : nier Deb_c,i n'oblige pas à admettre un contingent que rien n'a précédé, ni un contingent sans cause.
- **Preuve**. *Sens (1).* `s1` désignée de domaine {`a`, `b`}, `s2` vide ; instants `0` et `1/n`, `n ≥ 1` ; `b` présent à `0` seul, `a` à chaque `1/n` ; `b` cause de l'existence de `a`. `a` est contingent et n'a pas de premier instant : Deb_c,1 est fausse ; un instant et une chose le précèdent, et il a une cause. *Hors du temps, aux deux sens.* `r` de domaine {`g`, `w`}, `s2` de domaine {`g`}, `g` cause de l'existence de `w`, tous deux hors du temps : Deb_c,1 et Deb_c,2 sont fausses, `w` a une cause, et Pr_c, Pc, (b), Pn_i et `G` sont vrais.
- **Proposition** : « Coût métaphysique : un contingent hors du temps, ou dans le temps sans premier instant (sens 1), ou sans instant qui le précède (sens 2) ; il peut avoir une cause ».

### O10. D21 (b) n'est pas assez définie, et L10 y est fausse

- **Cible** : [définitions](../definitions.md), D21 (b) (« L11 (c) dit ce que (b) change ») ; [résultats](../resultats.md), L10, T37 (d), (f) ; [index](../index.md), décision 1.
- **Type** : équivoque, coût omis.
- **Énoncé** : sous (b), les instants sont des choses, et il n'est pas dit s'ils sont présents à un instant. Selon la réponse, Deb_i est réfutée par la seule existence d'un instant, et « une chose sans cause et hors du temps » peut n'être qu'un instant. De plus, L10 (a) ne vaut plus.
- **Preuve**. *L10.* Modèle 1 avec τ1, lu sous (b) : le domaine de `s1` devient {`a`, `0`} ; `∀x ∀y (x = y)`, énoncé sans terme de temps, était vrai et devient faux. *Présence.* Même domaine. Si seul (`a`, `0`) est dans `P(s1)`, l'instant `0` existe et n'est présent à aucun instant : il est hors du temps (D22), n'a pas commencé, et Deb_1 est fausse. Si (`0`, `0`) y est aussi, Deb_1 est vraie. Dans le premier cas, tout temps non vide rend Deb_i fausse et ferme T37 (a) par une clause de vocabulaire, et la chose `z` de T37 (d) peut être un instant contingent : même domaine, `s2` vide, l'instant `0` cause de l'existence de `a` ; Com_1, MC_c1, Pc, (b) et E1 sont vraies, et `z` est `0`.
- **Proposition** : ajouter à D21 (b) une clause sur la présence des instants, ou écrire les deux cas ; écrire que L10, T31, T35 et T37 ne sont établis que sous (a), et que « neutre selon L10 » ne se dit pas de (b). Dans le premier cas, (b) retire une route à `¬G` sans en donner à `G` : à signaler, à la même mesure qu'en O7.

### O11. L'argument de la traversée est donné sous une seule de ses formes

- **Cible** : [résultats](../resultats.md), T34 (b), titre et commentaire (« deux arguments qui supposent ce qu'ils concluent »).
- **Type** : camp mal décrit.
- **Énoncé** : l'argument peut se passer de Trav. Sa prémisse peut être Étp : « aucun instant n'est précédé d'une infinité d'instants » (un parcours d'une infinité d'étapes ne s'achève pas), négation de PI_n et non de PI_s. Elle est strictement plus forte que la conclusion et que Trav. Le reproche exact est « prémisse non démontrée, au coût élevé », non « prémisse qui est la conclusion ».
- **Preuve**. RC. *Étp entraîne Trav* : un ensemble dont le dernier terme est `t` n'a, outre `t`, que des instants avant `t`, en nombre fini ; fini, non vide et ordonné, il a un premier terme. *Non l'inverse* : instants `1 - 1/n`, `n ≥ 1`, et `1` ; tout ensemble non vide d'instants y a un premier terme, donc Trav ; une infinité d'instants précèdent `1`. *Étp n'est pas MC_t* : instants `0` et `1/n` ; MC_t vraie, Étp fausse.
- **Proposition** : ajouter la forme Étp, avec son coût : elle exclut aussi une infinité d'instants entre deux instants, donc plus qu'un passé sans fin. Garder le verdict : aucune des deux formes n'établit le commencement. Je ne demande rien de plus : je n'emploie l'argument sous aucune forme.

## 2. Les sept décisions

| Décision | Option que je demande | Ce qu'elle me coûte | Si une autre est retenue | Option manquante |
|---|---|---|---|---|
| 1. « Temps » | (a), instants du langage d'analyse, et oui aux relations datées | Métaphysique : un ordre réel dont les termes ne sont pas des choses. Épistémique : trois termes premiers, une exception de plus à « un seul sens d'exister », comme pour les nombres ; je renonce à la route de D21 (b) | (b) : je n'en tire pas `G` ; ce serait une route de la forme d'Abs, que j'écarte ; les instants contingents auraient une cause (Pr_c). (c) : aucune thèse ne change. (d) : je la refuse comme définition ; elle ferait de (b), que j'assume, un fait de vocabulaire (contrainte 9), et je porterais une thèse au lieu d'une hypothèse | Un ordre qui n'est pas total. La preuve de L10 n'emploie pas la totalité ; T33 (b) et T34 (b) l'emploient (deux instants sans ordre : aucun n'est premier de tous). Neutre ; je la signale, je ne la demande pas |
| 2. Complément de D8 | (a) | Métaphysique : ce qui a été et n'est plus existe au même sens que ce qui est là. Épistémique : Pc perd toute épreuve par absence datée (O8) ; mon engagement de M2 d'y renoncer sur observation devient presque sans objet, et cela ne compte pas pour un appui | (b) : je perds Pc dans toute situation où un effet dure après sa cause, donc L7 et L4 ; je garderais `G` comme hypothèse sans route, Pr_c, et (b) | Aucune ; corriger les camps (O7) |
| 3. « Commencer » | garder les deux indices | Épistémique : énoncés plus lourds ; je ne peux pas dire « ce qui commence a une cause » sans dire lequel | (1) : ce qui occupe un premier instant a commencé. (2) : Deb_c,2 et un premier instant occupé donneraient un inévitable (O5) ; je ne m'en sers pas | Aucune |
| 4. « Le monde a commencé », « passé infini » | (a), noms séparés, sans sens par défaut | Épistémique : aucune phrase simple sur « le commencement du monde » ne m'appuie | (b), (c), (d) : j'emploie le sens retenu, et je redis que les autres thèses restent ouvertes. Sous (c), la durée visée est à fixer (O3) | MC_o, « les instants occupés sont bornés vers le passé », la plus faible des thèses qui, avec Préc_ε, excluent la régression (O2) |
| 5. Pc dans le temps | (a), Pc relue sous D8 (a) | Métaphysique : une chose peut durer sans que sa cause soit encore présente. Épistémique : de L7, je ne tire pas un inévitable présent aujourd'hui | (b) : je n'assumerais pas Pc_m, qui sert pourtant ma route : je ne peux pas soutenir qu'aucune cause ne disparaît avant son effet. Je demanderais que Pc garde sa ligne ; sans elle, je perds L7. (c) : je garde Pc seule | Aucune |
| 6. Statut des hypothèses | (a) pour toutes, avec Ct, HT0, Nht et les ensembles incompatibles | Épistémique : aucune ne m'est acquise, y compris celles qui me servent | (b) : tout axiome qui sert G est signalé ; Com et Deb admises donnent `□¬G`, et je perdrais ma thèse 1. (c) : les routes d'O1, O2, O5 et O6 n'ont plus de nom, des deux côtés | Inscrire aussi les conjonctions qui se contredisent : Com_i, Deb_i et `G` ; Com_1, Préc_f et MC_p ; MC_p, Préc_f, Pr_c et Cnt_1 |
| 7. Le passé réel | (a), aucune thèse | Épistémique : je n'ai pas de commencement à invoquer. Métaphysique : aucun | (b) ou (c), avec une source : je les emploie comme hypothèses, sous une durée dite. Sous (b), je signale qu'elle me sert avec Préc_ε, que je n'assume pas | MC_p, absente, alors qu'elle agit dans les deux sens (O2) |

## 3. Mes choix

« Suspendre » : ni l'affirmer ni la nier. « Écarter » : refuser de l'employer, sans la nier (contrainte 7).

### Hypothèses

| Objet | Choix | Coûts et implications | Cohérence avec M0 à M2 |
|---|---|---|---|
| Com_i | suspend l'universel ; tiens sa part sur les contingents, qui suit de Pr_c | Je n'ai rien à dire d'un inévitable qui aurait commencé : s'il est nécessaire, il a commencé sans cause, fait brut que je n'exclus pas. Je renonce à l'argument « tout ce qui commence a une cause » comme appui propre | ligne Pr : « ne demande pas la cause de tout ce qui existe, seulement de ce qui pourrait ne pas exister » |
| Deb_c,i | écarte | Je perds la route de T37 (b) et celles d'O1 et O5. Un contingent hors du temps, ou sans commencement, reste possible ; Pr_c lui donne une cause | Pr_c n'en dépend pas ; aucune ligne ne change |
| Deb_i | écarte, sans la nier ; nie la conjonction Com_i et Deb_i, et la conjonction Cnt_i et Deb_i, que `G` exclut | `G` et mes hypothèses ne nient pas Deb_i seule (modèle 1 avec τ1 pour Deb_1, avec τ3 pour Deb_2) : je ne prétends pas qu'une chose est hors du temps. Si Com_i et Deb_i sont établies, je perds `G` | thèse 1 ; T37 (a), contraposée |
| Cnt_i | suspend | Qu'un être nécessaire ait commencé reste concevable (T32 (a)) ; je n'affirme pas le contraire. Avec MC_p et Préc_f, l'admettre me coûterait Pr_c (O2) | D2 et D20 portent sur les situations, non sur les instants |
| Préc | suspend | Je n'exclus pas une cause simultanée ou postérieure ; je n'ai pas de second appui pour Acyc | Acyc me vient de (b) seule |
| Préc_f | écarte | Sous H2_s, elle mettrait dans le temps l'être nécessaire où aboutit la suite ; je ne dis ni qu'il y est, ni qu'il n'y est pas. Je perds son appui à Pc et à Acyc, et les routes d'O2 | thèse 2, muette sur le temps |
| Préc_ε | écarte | Je perds T36 (d), qui doublerait (b). Aucune mesure ne donne un délai commun à toutes les causes, et j'en porterais la charge | (b) reste assumée par elle-même, dans la lecture consignée |
| Fin | suspend | Jointe à Acyc, elle donnerait (b) : je ne m'en sers pas. Une infinité de choses reste ouverte | ligne M2, Acyc : « n'emploie pas la finitude, et ne la nie pas » |
| Pc_m | écarte ; garde Pc | Je ne remplace pas en silence Pc par une hypothèse plus forte. Une chose peut survivre à sa cause | ligne (b_s) : « ne change pas de prémisse en silence » |
| MC_d, PI_d | suspend les deux | Aucun commencement ne me sert, aucun passé sans fin ne m'atteint : L7 est indifférente au passé. Avec Préc_ε, U0 et E1, PI_d est la charge d'un autre, non la mienne | T31, T35 ; Pr_c, Pc, (b), Pn_i inchangées |
| Ct, HT0, Nht (proposées) | écarte Ct ; suspend HT0 et Nht | Ct me servirait (O1). Si Com_i et MC_ci sont vraies dans `r`, `G` exige que HT0 y soit fausse. Nht avec Préc_f, H2 et un contingent me coûterait `G` (O6) ; je ne dis donc pas que Dieu est hors du temps | thèse 1, « ne dépend de rien », ne dit rien du temps |

### Définitions

| Objet | Choix | Coût assumé |
|---|---|---|
| D21 | accepte (a), avec l'extension du langage d'analyse (ligne 13) ; écarte (b) et (c) ; refuse (d) comme définition | un ordre total, dont je ne démontre rien ; les instants ne comptent pas parmi ce qui existe, comme les nombres (Nb, ligne F1) : aucune route vers `G` par eux |
| D22 et D8 (a) | accepte | voir décision 2 ; « Dieu existe » ne dira pas « Dieu est présent maintenant » |
| D23 | accepte, relations au langage objet | des observations datées peuvent contredire Pc_m, et aucune ne m'appuie |
| D24 | accepte, si PI_d, MC_d et Préc_ε nomment leur durée (O3) | aucune « durée du passé » sans dire laquelle |
| D25 | accepte les deux sens, avec indice ; écarte leur jonction comme sens par défaut | voir décision 3 |
| D26, D27 | accepte les trois et les cinq sens, sans défaut ; MC_c n'est pas un commencement du monde | je ne passe pas de « chaque chose a commencé » à « le monde a commencé » |

### Révisions de ma fiche que ces choix demandent (règle 7), à faire après les verdicts

1. Ligne M0, Pn : « une conduite appuyée sur un être qui ne dépend de rien n'a pas à redouter son absence » excède ce que je tiens si D22 est admise. Un inévitable existe dans toute situation, et peut n'être présent à aucun instant, ou manquer à certains (T32 (d)). À réécrire : « n'a pas à redouter qu'il n'existe pas ; qu'il soit présent à tel instant n'en suit pas ». La ligne P1 (« aucune situation ne le retire ») tient telle quelle.
2. Ligne M2, Pc : l'engagement « accepte d'avance l'observation qui lui coûterait sa route » reste vrai de `¬E(a)`, mais aucun constat d'absence daté ne donne cet énoncé sous D8 (a). À écrire comme une perte d'épreuve, non comme un appui.
3. Ligne M2, (b) : l'exclusion de la régression infinie n'est pas l'exclusion d'un passé sans fin (T36 (a)) ; à ajouter, pour qu'on ne me prête pas la seconde.

### Fidélité

Le brouillon ne décrit pas ma position nommément. La route qu'il prête à `G` par le commencement (T37, première conséquence) est incomplète : voir O1. Ma route reste L7 ; elle ne passe ni par un commencement, ni par Com. Je demande que cette phrase figure au débat.

## 4. Ce que le brouillon oublie dans son périmètre

1. **La route miroir du commencement.** Com_i, MC_ci et HT0 donnent `□¬G`, y compris avec un premier instant et une durée bornée (O1, 3) ; MC_p, Préc_f, Cnt_1 et H2 aussi (O2, 4). C'est l'oubli le plus lourd : tel qu'il est écrit, le tableau laisse croire qu'un commencement ne peut servir que `G`.
2. **Un passé sans fin comme prémisse vers un inévitable.** « PI_d ne sert aucun camp de façon démontrée » omet une forme à examiner. Épu : « dans `r`, si PI_d est vraie et si toute chose est contingente, rien n'est présent à un instant qui précède un instant occupé ». Rep : « dans `r`, si rien n'est présent à un instant et si rien n'est hors du temps, rien n'est présent ensuite ». Avec PI_d, elles donnent, dans `r`, une chose hors du temps ou un inévitable : sinon, tout y est contingent et dans le temps ; Épu donne un instant vide avant un instant occupé, contre Rep. Épu n'est démontrée par rien et ne suit pas du socle (modèle 2 avec τ2 : `a`, contingent, est présent à tous les instants). Je n'assume ni l'une ni l'autre ; je demande qu'on les écrive avec leur coût, comme route signalée qui sert G en partie. Sa conclusion n'est pas `G`, ni même un inévitable.
3. **La charge que PI_d fait porter à `¬G`, au-delà de U0.** Par contraposition de T36 (d) : `¬G`, E1, Pr_c, Pc partout, Pn_i et Préc_ε donnent PI_d dans `r`. Celui qui nie `G` sans tenir U0, mais accorde ces hypothèses, la porte aussi. À mettre en regard de T36 (e).
4. **Ce qu'une observation datée établit d'une chose.** `Avant(a, b)` donne « `b` a commencé au sens (2) » : un instant de `a` précède tous ceux de `b` (D23, D25). Le commencement d'une chose est donc à portée d'une observation, sous réserve (AO), quand celui du monde ne l'est pas (T35). Au sens (1), non : `a` à `0`, `b` à chaque `1/n`. Conséquence : Cnt_2 et `Avant(a, b)` donnent un contingent dans `r`, et rendent Nec fausse. T35 devrait le dire, et la décision 3 le compter pour (2).
5. **La permanence.** Rien n'est dit de Perm : « tout inévitable est présent à tout instant, ou hors du temps ». Elle seule ferait passer de L7 à un inévitable présent aujourd'hui (T38, conséquence). À nommer, au moins comme renvoi à M4.
