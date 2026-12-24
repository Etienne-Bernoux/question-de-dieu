---
title: "Question de Dieu : M3, réplique, nécessitariste impersonnel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, objections]
status: draft
updated: 2026-12-23
---

# M3, réplique : le nécessitariste impersonnel

Objet : verdicts provisoires du [débat](../debat.md) (commit c9a5caa), les quatre autres premiers tours, et mon [premier tour](../tour1/necessitariste.md). Numérotation du débat (Th, Né, Sc, Na, C). « `s2` vide » : une seconde situation, de domaine vide, sans instant.

Toutes les preuves ci-dessous sont faites à la main ; aucune n'a été contrôlée mécaniquement. Chaque modèle écrit est un modèle daté du socle, Acyc y valant aussi, sauf mention.

## 1. Réponses aux questions

**1. Né-3 au sens strict.** Elle se réduit à « D8 (b) ferme aussi la route de U0 ». Je maintiens ce contenu et retire le mot « camp ». Fermer une route n'est pas donner la conclusion contraire, pour U0 comme pour L7. La condition écrite en C9 pour U0 est toutefois trop large (partie 4).

**2. Né-1 avec la clause « une chose au moins est dans le temps ».** Confirmé dans les deux cas.

- *Avec Cnt_i*, « un contingent existe » est superflue : la clause donne une chose dans le temps, MC_ci la fait commencer, Cnt_i la rend contingente.
- *Avec Com_i*, elle reste requise. Témoin : toutes les situations ont le même domaine, {`g`, `c0`, `c1`, …}, les mêmes causes et le même temps ; `cn` est présent au seul instant `-n`, `c(n+1)` est cause de l'existence de `cn`, `g` est hors du temps, cause et effet de rien. Préc_f vaut (`-(n+1)` précède `-n`) ; MC_ci avec clause aussi (chaque `cn` a un seul instant, précédé d'un autre) ; Com_i aussi ; H2_s à vide, aucun contingent n'existant ; `G` est vrai par `g`.
- Les autres témoins de N1 (c) ont chacun une chose dans le temps : ils tiennent sous la clause.

**3. La clause.** Je la retire ; « le dire » suffit. Deux motifs.

- Sans elle, MC_v et MC_c sont plus faibles, donc les résultats qui les ont pour prémisses sont plus forts.
- La clause ne supprime pas le cas, elle le déplace : dans un temps où rien n'est présent, MC_v deviendrait fausse, et « le monde n'a pas commencé » se dirait d'un monde où rien n'est dans le temps.

C3 garde donc « un contingent existe » dans les deux cas, avec mon premier témoin (`g` seul, hors du temps). La phrase demandée en D27 : « vraies à vide si rien n'est dans le temps ».

**N11.** J'accepte le verdict partiel : que « agir » relève de H3 est une intuition, que le mot soit hors du cadre est constaté. La formule de C17, « si elle a une propriété relevant de H3 », me convient.

## 2. Verdicts relus

Bilan sur les 42 objections des autres membres : 3 contestées, toutes en étendue et non dans leur défaut ; 39 concédées. S'y ajoute un point du vérificateur, contesté.

### Contesté 1. Sc-4 et C21 : le sens strict, tel qu'écrit, ne sépare rien

*Ce que je concède* : « sert » a deux sens dans le brouillon, et « ferme une route » n'est pas « donne la conclusion contraire ».

*Ce que je conteste* : que « figure parmi les prémisses d'une route démontrée vers `X`, nommée avec toutes ses prémisses » soit un sens qui départage les camps. Le sceptique reproche au sens large que « presque tout énoncé sert les deux camps ». Le sens strict a le même défaut.

Preuve. Soit `X` un énoncé vrai dans un modèle où `G` est vrai, faux dans un modèle où `G` est faux.

1. Posons l'hypothèse `X → G`. De `X` et `X → G` suit `G` (MP) : c'est une route démontrée, ses prémisses sont nommées.
2. Elles sont vraies ensemble dans le premier modèle.
3. `X` n'y est pas superflue : dans le second, `X → G` est vraie et `G` faux.
4. Donc `X` « sert `G` ». Avec `X → ¬G`, `X` « sert `¬G` » dès qu'il est vrai dans un modèle où `G` est faux et faux dans un modèle où `G` est vrai.

Cas : MC_d est vraie dans les modèles 1 et 2 avec τ1, fausse dans les modèles 1 et 2 avec τ2. Elle sert donc les deux camps, sans Préc_ε ni aucune cause.

Texte proposé pour C21 : « Une liste de prémisses Γ étant nommée, `X` sert `G` avec Γ si Γ et `X` donnent `G`, si elles sont vraies ensemble dans un modèle, et si un modèle montre que Γ seule ne donne pas `G`. De même pour `¬G`. "Sert `G`" sans Γ ne s'écrit pas. Quand Γ contient une hypothèse dont `X` est l'antécédent, le dire : la route vaut alors ce que vaut cette hypothèse. » La dernière phrase ne supprime pas la trivialité, elle la rend visible ; je ne connais pas de critère qui l'exclue sans exclure aussi des routes utiles.

### Contesté 2. Sc-11, moitié PI_d, et C6 : la route vers G est inscrite, son miroir est dit introuvable

*Ce que je concède* : la moitié Préc_f, H2, Nht ; le mot « néant démontré » ; la validité de la route PI_d, Réal, Suiv.

*Ce que je conteste* : « Miroir de la route de PI_d : aucune trouvée où PI_d serve comme prémisse. » Réal a PI_d dans son antécédent. Le même procédé donne le miroir.

Cst : « si PI_d vaut dans `r`, toute chose de `r` y a une cause qui y existe ».

1. PI_d et Cst donnent U0 dans `r` ; U0 donne `□¬G` (T22 (d)).
2. Compatibles : modèle de T36 (e), `cn` présent à `-n`, `c(n+1)` cause de `cn`, `s2` vide.
3. PI_d n'est pas superflue : modèle 1 avec τ1, Cst vraie à vide, `G` vrai.
4. Cst ne suit pas du socle : modèle 1 avec τ2, PI_d vraie, `a` sans cause.

Cst est aussi peu appuyée que Réal, et je ne la défends pas ; elle est même plus directe, Réal demandant encore Suiv, Pn_i, Pc et (b_L4) pour arriver à `G`. C'est à dire à côté d'elle, non un motif pour la taire. Correction : inscrire les deux routes, ou aucune. Cette contestation dessert ma position.

### Contesté 3. Na-1 : le coût est réel, son étendue est trop grande

*Ce que je concède* : `F(a)` et `¬F(a)`, tous deux reproduits, sont retirés (AO, clause (2)). C8 l'écrit exactement.

*Ce que je conteste* : l'étape 3 de la preuve, « aucun changement de propriété n'est donc admissible comme observation ».

Preuve. D18 admet comme prédicat « une propriété dont le modèle stipule l'extension ». Soient `e` et `e′` deux choses présentes, l'une avant l'autre, et deux propriétés à une place, stipulées : `Fe` (« F quand `e` est présent ») et `Fe′`. `Fe(a)` et `¬Fe′(a)` sont un énoncé atomique et la négation d'un autre, de prédicats différents. Modèle : domaine {`a`, `e`, `e′`}, `e` à `0`, `e′` à `1`, `a` aux deux, extension de `Fe` {`a`}, de `Fe′` vide. Les deux énoncés y sont vrais : le socle ne les oppose pas, la clause (2) ne retire rien. `Fe(a)` ne nomme que `a`, comme `F(a)` : il n'a pas le défaut d'`Avant(a, x)`, qui mettrait une seconde chose dans une base de `E(x)`, et aucune relation n'est ajoutée au cadre.

Coût : rien, dans la logique, ne lie `Fe`, `Fe′`, `F` et `Avec(a, e)` ; ce lien n'est que dans la lecture des prédicats. Limite : D18 exclut des bases les prédicats qui portent sur un enregistrement comme tel ; `e` doit donc être une chose ordinaire, non « l'enregistrement `e` ». Option à ajouter à la décision 1 ter.

### Contesté 4. Vérificateur, « choix successifs : à retirer de M3 »

Le débat suit ici le sceptique et le bilan de M2, contre le vérificateur. Je conteste le vérificateur, non le débat. T36 : accordé, le principe y est inutile (Th-4, Sc-2). T37 (b), deuxième et troisième parties, et (d) : le principe est requis, et non par la seule manière dont L7 est écrite.

Preuve que la conclusion ne se tire pas de (b) sans lui. Supposer le principe faux : il existe un ensemble non vide `X` et une relation `R` sur `X` où tout élément a un successeur, et aucune suite infinie `x0, x1, …` où chaque terme a le suivant pour successeur. Prendre `r` de domaine `X`, `y` cause de l'existence de `x` si `y` est un successeur de `x`, `s2` vide ; instants `0` et `1`, tout étant présent au seul instant `1`.

1. Un cycle, ou `x` successeur de lui-même, donnerait une suite infinie : l'irréflexivité et Acyc valent, FE aussi.
2. Toute suite finie se prolonge, aucune n'est infinie : aucune suite n'est « qu'on ne peut plus prolonger », et (b) est vraie à vide dans `r`.
3. E1, Pc, Pr_c, Com_i, MC_ci et Deb_c,i valent dans `r` : chaque chose a commencé et a une cause.
4. Aucune chose de `r` n'est sans cause ; aucune n'est inévitable ni hors du temps.

T37 (b), T37 (d), L7 et T26 (c) y sont donc faux. Ils équivalent, sur ce point, au principe.

Preuve qu'une autre hypothèse le rend inutile. Soit (b_fin) : « dans toute situation `s`, toute chose qui existe dans `s` ne dépend de rien dans `s`, ou y est reliée, par une suite finie de choses dont chacune dépend de la suivante dans `s`, à une chose qui n'y dépend de rien ». C'est (b_L4) étendue des inévitables à toute chose.

1. Par E1, `x0` existe dans `r`. (b_fin) donne une suite finie `x0, …, zn`, déjà complète : aucun choix à chaque pas.
2. Par récurrence finie, chaque terme existe dans `r` (Pc) ; `zn` n'y a pas de cause.
3. La suite est celle de T26 (c), étape 4, de L7, étape 5, et de T37 (d) : inchangée. T19 (a) et T29 (b) se refont de même.

Rapports : avec le principe, (b) entraîne (b_fin). La réciproque est fausse : `r` de domaine {`g`, `c1`, `c2`, …}, `g` et `c(n+1)` causes de `cn` ; (b_fin) est vraie, (b) fausse. Camp : (b_fin) sert `G` avec E1, Pr_c, Pc et Pn_i, comme (b).

Coût, à écrire avec elle : aucun ensemble d'observations admises ne la réfute, pas même un cycle observé. Un objet sans nom, cause de tous les autres et effet de rien, ajouté au domaine de chaque situation d'un modèle des observations, la rend vraie en les gardant vraies. Elle échange donc un principe contre une épreuve. Je ne la substitue pas à (b) dans ma fiche.

À reporter aussi : la preuve de « (b) entraîne (b_L4) » ([m0-hypothèses](../../m0/hypotheses.md)) prolonge une suite pas à pas et emploie le même principe ; [m2-bilan](../../m2/bilan.md) ne la compte pas.

### Concédés

Une ligne chacun ; « refaite » : j'ai repris la preuve pas à pas.

| N° | Motif |
|---|---|
| Th-1 | routes de Ct et de HT0 : valides ; la seconde atteint ma thèse 1 |
| Th-2 | MC_o suffit ; un premier instant occupé suffit avec Préc_f |
| Th-3 | refaite : même ordre, deux durées, deux réponses |
| Th-4 | accordé pour T36 |
| Th-5 | refaite : Deb_c,2 avec un premier instant occupé donne un inévitable sans prémisse de cause |
| Th-6 | valide ; me touche par H2_s si j'ajoutais Préc_f et Nht, que je ne tiens pas |
| Th-7 | fermer L7 n'est pas donner `¬G` |
| Th-8 | me coûte : Pc n'a plus d'épreuve par absence datée |
| Th-9 | refaite : « sans que rien l'ait précédée » est faux au sens (1) |
| Th-10 | L10 ne vaut pas sous D21 (b) |
| Th-11 | refaite : la prémisse sur les instants est la plus forte des deux |
| Sc-1 | refaite : T37 (b) contredit la lettre de (c) ; « internes à `r` » répare, T31 (c) tient |
| Sc-2 | voir contesté 4, où je l'appuie |
| Sc-3 | T27 survit à une cause disparue si une autre reste |
| Sc-5 | L10 suppose D21 (a) et D8 (a) |
| Sc-6 | partiel accepté |
| Sc-7 | MC_d et PI_d ne sont pas négation l'une de l'autre sans HTr |
| Sc-8 | aucun critère de cercle n'est adopté |
| Sc-9 | un commencement au sens (1) ne s'observe pas |
| Sc-10 | le cas infini n'a pas de modèle |
| Sc-12 | les deux variantes de D21 (b) sont à écrire |
| Sc-13 | l'`ε` commun à toutes les situations n'a pas de sens |
| Sc-14 | chiffre sans script au dépôt |
| Sc-15 | me coûte : `G` peut être vrai d'une chose qui n'est plus présente |
| Na-2 | la seconde moitié de D8 (a) ne dit rien ; son dernier point est une intuition déclarée |
| Na-3 | refaite, avec la réserve du débat sur le cycle |
| Na-4 | un terme défini n'est pas un prédicat atomique |
| Na-5 | partiel accepté |
| Na-6 | `r` sans instant est un modèle du socle avec E1 |
| Na-7 | le lemme du modèle canonique ne porte pas sur les énoncés datés |
| Na-8 | comme Sc-9 |
| Na-9 | comme Né-3, au sens réduit de la partie 1 |
| Na-10 | Ac et E1 seraient à dater sous D8 (b) |
| Na-11 | comme Th-10 |
| Na-12 | la cause hors du temps est à la charge de qui tient les quatre prémisses |
| Na-13 | trois temps que rien d'existant ne distingue |
| Na-14 | refaite : `G` sans rien hors du temps |
| Na-15 | me coûte, comme Th-8 |
| Na-16 | partiel accepté ; Né-1 suffit à écarter « seulement `G` » |

## 3. Désaccords réels

1. **Choix successifs.** Requis en T37 (b), (d), inutiles en T36 ; évitables par (b_fin) (contesté 4).
2. **Pc dans le temps.** (c), Pc et Pc_m distinctes. Deux thèses de force différente ne peuvent partager un nom : la seconde se réfute par `Cause(a, b)`, `Avant(a, b)`, la première non (T38).
3. **« Sert ».** Strict, relatif à une liste Γ nommée (contesté 1).
4. **Clause de présence.** Retirée ; « le dire » suffit (partie 1).
5. **PI_d.** Inscrire les deux jeux, chacun avec sa conclusion. Suiv, sans réserve, exclut par hypothèse le modèle de T37 (b) : rien n'est présent à `0`, `c` l'est à `1`, et `g`, hors du temps, en est la cause. Elle exclut donc une cause hors du temps d'un effet qui commence après un instant vide. Avec la réserve de Rep, la conclusion devient « une chose hors du temps ou un inévitable ». Ajouter Cst (contesté 2).
6. **Préc_f.** Elle sert `G` avec une liste (C4, ligne 2) et `¬G` avec une autre (C3 ; C4, ligne 3). Il n'y a pas de camp à choisir.
7. **« (a′) ».** Les trois noms conviennent. Le mien est a-partiel ; je l'ai signalé comme option, non demandé.
8. **MC_d ou PI_d.** Ma condition « si `r` a un temps » était incomplète : il y faut aussi une durée donnée (Th-3). Je la corrige.
9. **Miroir de la route par MC_p.** Cnt_1 et H2 : seule forme où MC_p travaille. Pr_i donne `□¬G` sans elle ; la mentionner à part.
10. **`Avant`, `Avec`, `Dur_q`.** Stipulées, et exclues des bases. Les deux clauses portent sur des choses différentes, ce qu'est un prédicat et où il entre ; je n'y vois pas de conflit, sous le contrôle demandé.
11. **Refus de Deb_c.** Le texte de C20 convient.
12. **Ligne 13.** Hypothèse tant que l'utilisateur ne l'a pas admise ; j'accepte D21 (a) à ce titre, et les énoncés sur les instants de `r` se lisent d'ici là « si elle vaut ».

## 4. Corrections C1 à C27

**Ce que les routes de C3 à C6 disent d'une volonté : rien.** Aucune ne contient de propriété. Leurs prémisses ne portent que sur ce qui existe, sur la relation de cause, sur les instants, la présence et les durées.

Lemme. Soit `F` une propriété stipulée. Dans tout modèle daté, changer l'extension de `F` garde la valeur de chaque prémisse et de chaque conclusion de ces routes, puisqu'aucune ne contient `F`. Elles ne donnent donc ni « un être nécessaire a F », ni « aucun être nécessaire n'a F ». Limite : H3 n'est pas définie avant M4 ; si M4 la définissait par la cause ou par le temps, le lemme ne s'appliquerait plus.

Le débat écrit « sert `G` », ce qui est exact, mais ne dit pas que `G` est commun à deux positions. À écrire en tête du tableau : « "Sert `G`" vaut pour toute position qui affirme un être nécessaire, avec ou sans propriété relevant de H3 ; aucune de ces routes ne sert H3, ni sa négation ; celles vers `¬G` atteignent les deux positions également. »

| N° | Défaut | Formulation proposée |
|---|---|---|
| C2 | la conséquence de T31 emploie les mêmes mots que T37 (c) : « aucun énoncé sur la seule situation réelle n'y suffit » | étendre la correction : « aucun énoncé interne à `r` ne donne `G` ; certains, comme U0, donnent `¬G` ». L'écart me dessert ; il est démontré |
| C4, ligne 3 | deux miroirs de rang inégal dans une même ligne | mettre « Pr_i donne `□¬G`, sans MC_p ni Préc_f (T25) » hors de la ligne, qui ne garde que Cnt_1 et H2 |
| C5, C6, HT0 | HT0 n'est marquée que vers `¬G` ; elle a une route vers `G`, que C4 contient (« sous Pc et HT0, Préc suffit ») sans la porter à la ligne HT0 | « HT0, Préc, MC_p et Pr_c dans `r`, Pc partout, Pn_i : `G`. » Preuve et témoins ci-dessous |
| C5, miroir | le coût de HT0, MC_ci, Com_i devant (b) est tu | « Avec E1 et Pc, elles rendent (b_fin) fausse, et (b) aussi sous les choix successifs : toute chose de `r` y a une cause qui y existe. Même coût que T37 (a). » |
| C6, PI_d | miroir déclaré introuvable | « PI_d, sert `¬G`, avec Cst (hypothèse dont PI_d est l'antécédent, comme Réal) » |
| C7 | le principe est dit propre à la route de L7 | ajouter : « avec (b_fin) à la place de (b), ni T37 (b), (d), ni L7 ne l'emploient ; (b_fin) ne se réfute par aucune observation » |
| C9 | « la route de U0 vers `¬G` là où une cause a cessé d'exister » est trop large | « L7 là où un effet survit à une de ses causes ; T27 et la route de U0 vers `¬G` là où il survit à toutes ». Contre-modèle ci-dessous |
| C12 | HTr y est demandée partout où MC_o est employée | « là où MC_d ou PI_d est employée ; MC_o, vraie à vide sans instant, ne demande que la durée ». En T36 (d), une chose de `r` est sans cause, ou Préc_ε la met dans le temps : HTr n'y sert pas |
| C14 | choix laissé ouvert | « vraies à vide si rien n'est dans le temps » ; C3 et T33 (b) inchangés |
| C17 | (d) reçoit deux parties sous un seul statut ; le modèle de (b) n'est lu que dans un sens | la seconde partie n'emploie pas E1, sa prémisse étant « une chose est dans le temps de `r` » : « SOUS HYPOTHÈSES », sans « établi avec observation ». Ajouter après la phrase sur H3 : « ce modèle n'établit pas non plus qu'une telle cause en soit privée ; qui l'affirme en porte la charge » |
| C21 | sens strict sans liste | texte du contesté 1, et la phrase sur H3 ci-dessus |

Les autres (C1, C3, C8, C10, C11, C13, C15, C16, C18 à C20, C22 à C27) : acceptées telles quelles.

**HT0 vers `G`, preuve (RC).**

1. MC_p donne dans `r` un instant `t0` et une chose `x` présente à `t0`, rien ne l'étant avant.
2. Si `x` avait une cause `y` dans `r`, `y` y existerait (Pc), serait dans le temps (HT0), et présente avant `t0` (Préc), contre 1. `x` n'a pas de cause dans `r`.
3. Par Pr_c, `x` n'est pas contingent : il est inévitable (D3, D20).
4. S'il dépendait d'un `y` dans une situation `s′`, `y` y existerait (Pc) et `x` dépendrait de `y` dans `r` (Pn_i), contre 2. `x` est nécessaire (D2) : `G`.

Compatibles : modèle 1 avec τ1. HT0 n'est pas superflue : `r` de domaine {`a`, `w1`, `w2`, …}, `a` à l'instant `0`, les `wn` hors du temps, `w(n+1)` cause de `wn`, `w1` cause de `a`, `s2` vide ; les autres prémisses valent, `G` est faux. L'être nécessaire obtenu est dans le temps et a commencé au sens (1). La route vaut pour toute position qui affirme `G` ; je ne tiens ni HT0, ni Préc, ni MC_p.

**C9, contre-modèle.** Sous D8 (b), à l'instant `1`, le domaine est {`b`, `u0`, `u1`, …} ; `a`, présent à `0` seulement, n'y est plus ; `a` et `u0` sont causes de `b`, `u(n+1)` de `un`. Une cause a cessé d'exister, et U0 est vraie à cet instant : `b` a `u0`, chaque `un` a `u(n+1)`. La route de U0 y reste ouverte. Cette correction rend à `¬G` ce que C9 lui ôtait de trop ; elle me dessert.

**Conjonctions incompatibles à inscrire (décision 6), en plus de la liste du débat.**

- Préc_f, MC_ci, H2_s, un contingent, Com_i ou Cnt_i, `G` (Né-1) ;
- HT0, MC_ci, Com_i, `G` (Th-1) ;
- HT0, MC_ci, Com_i, E1, Pc, (b_fin) ; avec (b) à sa place, sous les choix successifs.

## 5. Décisions révisées

| N° | Option que ma position demande | Coût pour moi | Description des camps |
|---|---|---|---|
| 1 | (a), comme instrument, l'extension d'axiome restant une hypothèse | je renonce à la route que (b) ouvre vers `G` ; je dois refuser (d), qui me servirait | exacte |
| 1 bis | (i) stipulées et exclues des bases | §1 et D18 à étendre ; aucun énoncé daté n'aura de rôle dans le pourquoi d'une existence | exacte ; (iii) touche `G` pour toute position qui l'affirme |
| 1 ter | (i), déclarer le coût | tant que rien n'est daté, un changement reproduit ne s'enregistre pas par `F(a)` et `¬F(a)` | incomplète : ajouter (iv), une propriété à une place par date, `Fe`, sans relation nouvelle ; son coût est au contesté 3 |
| 2 | (a), récrite en condition | Pc sans épreuve par absence datée ; un être nécessaire peut n'être plus présent | inexacte pour (b) : la fermeture de la route de U0 a une condition, celle de T27 |
| 3 | garder les deux indices | énoncés plus lourds | exacte |
| 4 | (a), sans clause, la vérité à vide étant dite | « le monde a commencé », au sens MC_v, se dit d'un monde où rien n'est dans le temps ; à rappeler à chaque emploi | exacte |
| 5 | (c) | je ne tiens que Pc : je ne dis pas que ce dont une chose dépend l'accompagne maintenant | exacte |
| 6 | (a), chaque hypothèse avec ses listes Γ | aucune ne m'est donnée ; Préc_f avec MC_ci et Com_i ou Cnt_i contredit ma thèse 2 dès qu'un contingent existe | à compléter : HT0 vers `G`, PI_d avec Cst vers `¬G`, (b_fin) |
| 7 | (a) ; (f) si une source est fournie | je renonce à T36 (d) dans `r` ; aucun âge mesuré ne m'appuie | exacte |
| 8 | (s), corrigé : relatif à une liste Γ | « Pc sert `G` » s'écrit désormais avec E1, Pr_c, (b), Pn_i ; de même pour chaque hypothèse de ma voie | inexacte : (s) sans liste fait, lui aussi, servir les deux camps à presque tout énoncé |
| 9 | (i) ; (ii) dès que 1 bis (i) est admise | aucun | exacte |
| 10 | (iii) | aucun ; je ne pourrai citer aucune donnée d'ici là | exacte |

**Ce que la décision 8 fait à la 2.**

- *Sens strict.* D8 (a) n'est prémisse d'aucune route : elle ne sert aucun camp. **Pour moi** : je garde L7 et T27, mais la perte d'épreuve de Pc doit s'écrire à part, sans quoi le sens strict cacherait un avantage de ma position. **Pour le sceptique** : (a) lui reste ouverte sans qu'il prenne parti ; en échange, la seconde moitié de Sc-6, « le refus n'est pas neutre », tombe avec le sens qu'il demande.
- *Sens large.* (a) protège Pc, donc une route vers `G`, et U0, donc une route vers `¬G` ; (b) ferme les deux sous condition, et laisse celle de Pr. Chaque option sert les deux camps. **Pour moi** : je devrais compter (a) comme un choix qui m'avantage par Pc et me dessert par U0. **Pour le sceptique** : il n'a plus d'option qui ne serve personne, donc plus de moyen de choisir en 2 sans se départir de sa suspension, sauf (d), aucun complément.

Je demande le sens strict parce que le large ne distingue plus rien, non parce qu'il m'arrange ; d'où ma demande d'écrire l'effet sur Pc à côté.

## 6. Certification croisée : fiche du sceptique, commit c3767ba

Lu : le diff entier ; il ne touche que [ph-sceptique](../../../population/ph-sceptique.md), lignes M1 AO (2 bis), M1 (b), M2 Acyc, M2 L8 à T30, M2 cohérence, et les points 3 et 4 de sa liste finale. Je n'y juge que ce qui touche ma position et ses coûts.

- **(b) « sert G »** : exact ; c'est une hypothèse de ma voie (L7).
- **Un cycle observé la réfute, sous réserve, tant qu'Acyc n'est pas ratifié** (T18 (c)) : exact, et c'est bien un coût de ma voie. La ligne ajoute que (b_∃) et (b_s) tombent avec elle : exact, elles l'entraînent.
- **Acyc ratifié, (b) perd sa seule réfutation par un ensemble fini d'observations** (T18 (e)), Pc restant la seule hypothèse de M2 qui se réfute ainsi (T24) : exact ; l'avantage pour ma voie est dit, comme il doit l'être.
- **Acyc sert `G` et ne tranche ni `G` ni `¬G`** (modèles 1 et 2 de T6) : exact.
- **`G`, Pr_c, Pc, (b), Pn_i, H2 suspendues ensemble**, avec les exclusions T19 (a) et T25 : aucune ne m'est prêtée comme démontrée, aucune n'est dite fausse. Exact.

**Certifié, sans écart.** Une note pour après M3, qui n'est pas un écart à ce jour : « Pc est la seule hypothèse de M2 qu'un ensemble fini d'observations réfute » restera vraie, mais sous D8 (a) `¬E(a)` ne sera donné par aucune observation datée. La phrase sera à dater ; le sceptique l'annonce lui-même dans son premier tour, et ma ligne M2 Pc demande la même révision.
