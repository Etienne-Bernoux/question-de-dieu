---
title: "Question de Dieu : M6, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, verification]
status: draft
updated: 2026-12-24
---

# M6, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M6 (commit 64eed0c), lu sans ouvrir les autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE ; NON VALIDE, avec un contre-modèle ou le pas fautif ; NON TRANCHÉ. « Mécanique » renvoie aux [annexes](../../../annexes/verifications.md), section « M6, premier tour (2026-12-24) » ; « main » veut dire refait à la main seulement.

Notation : celle des [résultats](../resultats.md) de M6. Modèle 1, `{a}` ; modèle 2, `{a} / ∅` ; 𝔑, `{g, c} / {g}`, `g → c`. « H2 » : l'une quelconque de H2_s, H2_d, H2_u, partout.

## Synthèse

- Les vingt routes de T74, T75, T79 et T80 sont VALIDES : aucun contre-modèle, et aucune prémisse superflue. De même T75 (c), T78, T84, T85.
- NON VALIDES à la lettre : L19 (b) et (c), T72 (d), T75 (d) première phrase, T75 (f) dans sa preuve, T81 (a) et (b), T82 (b), (c), et (d) dans son énoncé, D49 (cas 2), la phrase de T80 sur les miroirs. Chacun se répare sans toucher une route.
- La table A est incomplète : quinze énoncés rangés « aucun camp » en servent un, quatorze vers `¬G` et un vers `G`.
- 10 et 10 est le compte exact des lignes du brouillon ; « 10 contre 1 » dépend du découpage. T79 et T80 ne sont des miroirs exacts qu'en (c).
- M0 à M5 : aucun résultat ne change de statut.

## Lemmes et définitions

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction | Contrôle |
|---|---|---|---|---|
| L19 (a) | VALIDE | Sous la clause M6-2 (a). | | main |
| L19 (b) | NON VALIDE à la lettre | Il manque « qui y existent ». Fi_J et « raisonne » demandent l'existence : dans modèle 2, `a` n'est ni fiable ni errante dans `s2`, sous aucune extension. La preuve, elle, écrit « Soit `x` qui existe dans `s` » et est correcte. | V-1 | main |
| L19 (c) | NON VALIDE à la lettre | Vrai des routes, faux des résultats qui affirment un modèle ou une indépendance. `Fiable(x)` entraîne `E(x)`, `Bon(x)` non : modèle 2, `Bon(a)` dans `s2`, n'a pas de transport. Et avec un mot toujours faux pour `Mauvais`, Exm n'a plus de modèle : « `¬`Exm n'est pas dérivable » (T61 (b)) devient faux. | V-2 | main |
| D48, `Erre` | cohérente, avec un effet non dit | Fi_J demande des jugements en nombre fini. Qui juge une infinité d'énoncés, tous justes, « raisonne et n'est pas Fi_J », donc erre. Le refus de Exe, « il faut se tromper au moins une fois sur deux », est alors faux. | V-3 | main |
| D49, « un seul vaut » | NON VALIDE | 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)`, `Connaît(c, c)` : un garant nécessaire impersonnel et un garant contingent personnel. Aucun des quatre cas ne vaut. Avec « aucun être nécessaire qui le garantit n'est Pers_K », un seul vaut toujours. | V-4 | mécanique |

## Résultats

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction | Contrôle |
|---|---|---|---|---|
| T72 (a), (b) | VALIDE | | | (b) mécanique ; (a) main |
| T72 (c) | VALIDE | N dit « vraie dans toute situation possible », la vide comprise. Alors l'antécédent « une vérité logique n'est pas vraie dans `s` » est toujours faux, et Vid équivaut à `¬`Sv. Rien d'autre que N n'est employé. Qui refuse N dans le vide perd (a) et (c), non (b). | | main ; `¬`Sv ne donne pas En : mécanique |
| T72 (d) | NON VALIDE à la lettre | D18 écarte une base dont une partie entraîne l'énoncé « par la seule identité ». `a = a` suit ainsi de la base vide : elle n'a aucune base. « Au plus une » est exact. La conséquence (la lecture de H1 par l'intelligibilité est fausse) tient. | V-5 | main |
| T73 (a) à (e) | VALIDE | | | mécanique |
| T74 (a) à (d) | VALIDE | (b) contrôlée pour H1_p, Vid et En. Pour (a), (b) et T75 (a′), (b_L4) lue dans `r` suffit. | | mécanique ; témoin infini de (b_L4), main |
| T75 (a), (a′), (b), (b′), (c) | VALIDE | (b′) et (c) : la même lecture L dans K_p et dans H3_L. | | mécanique, lecture K ; autres lectures, main |
| T75 (d), première phrase | NON VALIDE | K_i dit que la chose existe partout, non qu'elle est partout de sorte `K`. `{a} / {a}`, `K(a)` et `Connaît(a, a)` dans `s2` seulement : K_e, K_i, K_t vraies, et rien ne connaît rien dans `r`. Il manque « ce qui est de sorte `K` l'est partout où il existe ». Avec elle, VALIDE, et aucune des quatre n'est superflue. | V-6 | mécanique |
| T75 (d), seconde phrase | VALIDE | Le modèle vérifie aussi la prémisse ajoutée. | | mécanique |
| T75 (e) | VALIDE | | | main |
| T75 (f) | énoncé VALIDE si la base a un modèle ; preuve NON VALIDE | Deux pas. « Toutes les hypothèses de M6 » n'ont pas de modèle ensemble (T85) : la base donnerait tout, `E(a)` compris. Et « aucun énoncé sans ce nom ne change de valeur » est faux si un jugement contient le nom : modèle 1, où `a` juge seulement `E(a)`, donne Exf ; que le nom `a` désigne une chose hors de tout domaine, et Exf devient fausse. | V-7 | main |
| T76 (a) à (d) | VALIDE | | | (a) à (c) mécanique ; (d), `Δ` quelconque, main |
| T77 | VALIDE | Les modèles des dix cases et l'être nécessaire qui erre. | | mécanique |
| T78 (a) à (c) | VALIDE | | | mécanique |
| T79 (a) à (e) | VALIDE | | | mécanique ; la chaîne, main |
| T80 (a) à (e) | VALIDE | La conséquence « (a), (b), (c) et (e) sont les miroirs » : NON VALIDE, voir « Vide et symétrie ». Sans H3_K ni Ord, (d) ne donne que non-H3_K : exact. | V-8 | mécanique |
| T81 (a), (b) | NON VALIDE à la lettre | « Rien qui parle de fiabilité » ne suffit pas. « `a` existe et ne juge que `∃x (x = x)` », joint à `¬G`, n'en parle pas et donne Exf. Il faut « rien qui contienne un mot de M6 », comme en T76 (d). | V-9 | main |
| T81 (c) | VALIDE | | | mécanique |
| T81 (d) | NON TRANCHÉ, comme il le dit | Le cadre n'a pas de mesure. | | aucun |
| T82 (a) | VALIDE | | | mécanique pour Exfc et Exfs |
| T82 (b) | NON VALIDE pour T79 (e) et T80 (b) | D50 demande que la conclusion figure parmi les prémisses. Exfs et Exfc entraînent Exf et ne la sont pas. VALIDE pour les autres lignes. | V-10 | main |
| T82 (c) | NON VALIDE | D50 demande que la démonstration conclue qu'une règle qu'elle emploie est fiable. T78 (c) démontre Exf, qui parle d'une chose : ce n'est pas un cercle de règle. VALIDE pour Fi_R. | V-10 | main |
| T82 (d) | VALIDE avec la condition du statut, NON VALIDE sans elle | Des établissements numérotés par les entiers négatifs, chacun appuyé sur le précédent, vérifient Rj sans que rien n'en soit exclu. La condition manque dans l'énoncé, dans Rj, à l'index et au bilan. | V-11 | main |
| T83 (a), (b), (d), (e) | VALIDE | (a) : les mots « juge », « raisonne », « fiable » ne sont dans aucune prémisse de M0 à M5. | | (e) mécanique ; le reste, main |
| T83 (c) | remarque, non contrôlable | | | aucun |
| T84 (a), (b) | VALIDE | (b) lue dans `r` suffit. Les témoins viennent de L19 (b), non de (c). | V-2 | mécanique ; chaîne et choix successifs, main |
| T84 (c) | VALIDE | Pc n'y manque pas : l'ancêtre fiable existe par le sens de `Fiable`. | | mécanique, au fini ; suites infinies, main |
| T85 (a) à (g) | VALIDE | Chaque énoncé retiré rend un modèle. | | mécanique ; (e), par T9, main |

Refus écrits dans les [hypothèses](../hypotheses.md) : les 38 modèles qui y sont donnés rendent bien l'énoncé faux ; j'en ai ajouté un pour Or_Er, `¬`Or_Er vraie dans 𝔑, `Erre(c)`.

## Vide et symétrie

« Vide » : prémisse que la conclusion rend vraie. « Existence » : prémisse fausse dès que rien n'existe nulle part. Une route est informative si une de ses prémisses, au moins, n'est pas rendue vraie par sa conclusion.

| Vers `G` | Vide | Existence | Vers `¬G` | Vide | Existence |
|---|---|---|---|---|---|
| T74 (a) | aucune | H1_u | T74 (d) | Pd | aucune |
| T74 (b), par H1_p ; par En | aucune | H1_p ; En | T75 (b) | NecK | aucune |
| T74 (b), par Vid | Vid | Vid | T75 (b′) | NecK, H3_L | aucune |
| T74 (c) | aucune | H1_r | T80 (a) | Gar_d, Gar_0 | Exf |
| T75 (a), (a′) | aucune | K_e | T80 (b) | Dv | Exfc |
| T79 (a), (b) | aucune | Exf | T80 (c) | Min′ | Exf |
| T79 (c) | Min | Exf | T80 (d) | Vrc, H3_K | Exe |
| T79 (d) | Min_P, si la conclusion est GP_K | Exf | T80 (d′) | Vrc, Ord | Exe |
| T79 (e) | aucune | Exfs | T80 (d″) | Ord, non-H3_K | Exe |
| | | | T80 (e) | NF | aucune |

- **10 et 10** : exact, pour les lignes du brouillon. Les trois départs de T74 (b) comptés à part : 12 et 10. T80 (d), (d′), (d″) réunies : 10 et 8.
- **10 contre 1** : 10 vers `¬G` ne dépend pas du découpage. 1 vers `G` en dépend : Vid compte dès qu'on la sépare, T79 (d) dès que sa conclusion est GP_K, donc 1 à 3. Il dépend aussi de l'écriture : « si `¬G`, toute fiabilité a un garant » remplace Gar, et `G` la rend vraie ; contrôlé.
- **Existence** : 10 et 6, exact.
- **Informatives** : les vingt.

**T79 et T80, prémisse par prémisse.**

| Lettre | Verdict | Écart |
|---|---|---|
| (a) | miroir partiel | Gar_n et Gar_0 se répondent. Gar est sans condition et ne dit pas quel garant ; Gar_d commence par « s'il existe un être nécessaire » et le nomme. Le miroir exact, Exf, Gar, Gar_0, ne donne pas `¬G` : 𝔑, `Fiable(c)`, `Garantit(c, c)`. |
| (b) | non | Exf contre Exfc ; Sds sans condition contre Dv, conditionnelle et bornée aux contingents ; Dn contre Sh, qui exclut tout dessein, non le seul dessein nécessaire. Avec Exf au lieu de Exfc, T80 (b) tombe. |
| (c) | **miroir exact** | Min et Min′ s'échangent quand on échange `G` et `¬G`. |
| (d) | non | Fiabilité contre erreur ; le brouillon le dit. |
| (e) | non | Exfs et Fidep se nient ; le lot d'un côté, NF de l'autre. Fidep seule ne donne pas `¬G`. |

## Camps

**Table A, lignes écrites** : toutes VALIDES au sens (r), avec modèle commun, sans prémisse superflue (mécanique).

**Table A, « tous les autres : aucun camp » : NON VALIDE.** Quinze énoncés de M6 servent un camp avec les seules hypothèses du registre au commit c07c6b2.

| Énoncé admis | Sert | Avec | Preuve |
|---|---|---|---|
| `¬`Vid | `¬G` | rien | par N, elle affirme une situation vide ; T10 |
| `¬`Min_P | `¬G` | H3_K | elle affirme qu'aucun être nécessaire n'est Pers_K |
| Exfc ; Exh ; `¬`Tri ; `¬`K_i | `¬G` | Cnst et H2_d ; ou Cnst_i et H2 ; ou Nht, Préc_f et H2 | chacune affirme un contingent dans une situation : T51 (c), (d), T41, comme Cb et Cm en M5 |
| `¬`Po_n ; `¬`K_c ; `¬`Gar_n ; `¬`Dn ; `¬`Or_Fi ; `¬`Or_Er | `¬G` | Nht, Préc_f, H2, Pn_i, Pc partout, (b_L4) | ci-dessous |
| `¬`K_p | `¬G` | les mêmes, et Kdep ou non-H3_K | ci-dessous |
| `¬`Sh | `¬G` | les mêmes, et Lim_F1c | ci-dessous |
| `¬`Sds | `G` | Prov, Pn_i, Pc partout, (b_L4) | ce qui est fiable sans dessein n'est pas contingent (Prov) ; L4 |

Preuve des trois lignes. Chacune affirme, dans une situation, une chose contingente, ou une chose qui a une cause dans une situation. Supposons `G`. Si la chose est contingente, H2 lui donne une cause nécessaire. Si elle est inévitable et causée, (b_L4), Pc et Pn_i donnent en tête de suite une chose nécessaire, qui est cause (L4). Dans les deux cas un être nécessaire est cause, donc dans le temps (Préc_f), contre Nht. Donc `¬G`. Témoin sans (b_L4), à la main : `{g, c1, c2, …}`, `c(n+1) → cn`, `g` hors du temps, `cn` à l'instant `−n`, l'énoncé nié sur `c1`.

Avec ces lignes, la table A porte 17 énoncés vers `G` et 16 vers `¬G`, au lieu de 16 et 2.

**Table B.** Lignes écrites : VALIDES. Routes de plus, chacune sans contre-modèle : Exh, Tri et Dv vers `¬G` sans Sh ; Exfc, Sds et Dn vers `G` ; H1_p et Po_n vers `G` ; `¬`Gar et Gar_d, `¬`Exf et NF, `¬`H1_r et Pd, `¬`K_e et NecK, vers `¬G`.

**Table C.** Les treize mentions « équivaut » : VALIDES dans les deux sens, le contexte seul ne donnant jamais la conclusion. Omises : V-13.

**Table D.** « Dans toute situation, une chose en connaît une autre » : NON VALIDE, comme T75 (d). Les autres : VALIDES.

**M6-7 (b)**, « Gar devient Fidep » : NON VALIDE à la lettre. Fidep admet une cause qui n'existe pas (`{a}`, `u → a`, `Fiable(a)`) ; Gar, lue ainsi, demande qu'elle existe. Avec Pc, équivalentes. M6-5 (c) et M6-7 (c) : VALIDES.

## Cohérence

- **T5, T8** : inchangés. Ils tiennent à N, que M6 garde. Seule l'option M6-1 (c), prise contre N, les rouvrirait.
- **T9** : inchangé. Sa condition porte sur ce que la base entraîne. Aucun énoncé de M6 ne contient de nom, et toute partie de ses hypothèses qui a un modèle en a un où le nom `a` ne désigne rien qui existe (V-7). K_e, H1_u ou Exf affirment qu'une chose existe, sans dire laquelle : aucun `E(a)`. H1′ garde donc son emploi en T85 (e).
- **T12** : inchangé. (e) demande qu'aucun énoncé atomique d'une base n'entraîne l'existence d'une autre chose que par FE ; la clause M6-2 (a) en écarte les mots nouveaux. `Nombre` est un mot ancien, que cette clause ne couvre pas : sans axiome, il ne change rien.
- **M5-4** : non employée. **M5-8** : employée par T75 (e), et par L19 (c) à travers L18 (b). Aucune des deux ne change.
- **M5, table A** : par transport (L19 (c), réparé), la route de `¬`Or_Fi vaut pour `¬`Or_B et `¬`Or_M. Cette table nomme ses énoncés et ne range pas ces refus sous « aucun camp » : rien n'y est faux, deux lignes y manquent. À signaler, hors de ce tour.
- **T10** : `¬`Vid et `¬`En ne se valent pas ; seule la première donne `¬G`.

## Corrections demandées, au mot près

Lignes au commit 64eed0c. « Remplacer A par B ».

| N° | Fichier, ligne | Ancien texte | Nouveau texte |
|---|---|---|---|
| V-1 | `resultats.md`, l. 24 | « On peut faire de n'importe quelles choses, dans chaque situation, des choses fiables, et de n'importe quelles autres, des choses qui errent. » | « Dans chaque situation, on peut faire de n'importe quelles choses qui y existent des choses fiables, et de n'importe quelles autres qui y existent, des choses qui errent. » |
| V-2 | `resultats.md`, l. 24 | « Tout résultat de M5 reste vrai quand on y lit » | « Toute route de M5 reste valide quand on lit, dans ses prémisses et sa conclusion, » |
| V-2 | `resultats.md`, l. 30 | « (c) DÉMONTRÉ, avec les clauses des résultats transportés. » | « (c) DÉMONTRÉ, avec les clauses des routes transportées ; les résultats de M5 qui affirment un modèle ou une indépendance ne le sont pas, `Fiable(x)` entraînant `E(x)`. » |
| V-2 | `resultats.md`, l. 227 | « ceux de T67 (a), par L19 (c) » | « ceux de T67 (a), `Fiable` pour `Bon`, par L19 (b) » |
| V-3 | `definitions.md`, l. 90 | « `x` raisonne et n'est pas Fi_J. » | « `x` raisonne et n'est pas Fi_J ; qui juge une infinité d'énoncés, même tous justes, y est compté. » |
| V-3 | `hypotheses.md`, l. 131 | « il faut se tromper au moins une fois sur deux » | « il faut se tromper au moins une fois sur deux, ou juger une infinité d'énoncés » |
| V-4 | `definitions.md`, l. 101 | « et aucun de ceux qui le garantissent n'est Pers_K » | « et aucun être nécessaire qui le garantit n'est Pers_K » |
| V-5 | `resultats.md`, l. 34 | « n'a qu'une base minimale d'intelligibilité, la base vide » | « a au plus une base minimale d'intelligibilité, la base vide » |
| V-5 | `resultats.md`, l. 38 | « la base vide suffit, et toute base non vide n'est plus minimale » | « la base vide suffit, donc aucune base non vide n'est minimale ; et si la vérité suit de la seule identité, comme `a = a`, D18 écarte aussi la base vide » |
| V-6 | `resultats.md`, l. 87 | « K_e, K_i, K_t : dans toute situation » | « K_e, K_i, K_t, K_s : dans toute situation » |
| V-6 | `hypotheses.md`, l. 75 | « K_e, K_i, K_t » | « K_e, K_i, K_t, K_s » |
| V-6 | `hypotheses.md`, après l. 119 | (rien) | « **K_s** (partout). Une chose de sorte `K` l'est dans toute situation où elle existe. **Si tu la nies**, une chose est un énoncé ici, et autre chose ailleurs. Aucune contradiction : `{a} / {a}`, `K(a)` dans `s2` seulement. Coût épistémique : dire ce qui fait changer de sorte. **Accepter coûte aussi** : D46 ne le donne pas. Camp : aucun trouvé. » |
| V-7 | `resultats.md`, l. 89 | « joindre à la base de concevabilité des énoncés sans nom, comme toutes les hypothèses de M6, n'entraîne » | « joindre à la base de concevabilité des énoncés sans nom, comme le sont les hypothèses de M6, n'entraîne, si la base garde un modèle, » |
| V-7 | `resultats.md`, l. 91 | « Donner au nom `a` un objet hors de tout domaine (§1) : aucun énoncé sans ce nom ne change de valeur, et `E(a)` est faux. » | « Que chaque chose fiable n'y juge que `∃y (y = y)`, et chaque autre chose qui raisonne, que sa négation (L19 (b)) : aucune hypothèse de M6 ne change de valeur, et aucun jugement ne contient de nom. Donner alors au nom `a` un objet hors de tout domaine (§1), qui n'entre dans aucune extension : aucun énoncé sans ce nom ne change de valeur, et `E(a)` est faux. » |
| V-8 | `resultats.md`, l. 189 | « (a), (b), (c) et (e) sont les miroirs des mêmes lettres en T79 ; » | « (c) est le miroir exact de T79 (c) ; (a), (b) et (e) répondent aux mêmes lettres sans en être les miroirs exacts : Gar_d et Dv portent la condition « s'il existe un être nécessaire », que Gar et Sds n'ont pas, Sh exclut tout dessein, et (e) n'emploie pas le lot ; » |
| V-9 | `resultats.md`, l. 193 | « et rien qui parle de fiabilité, » | « et rien qui contienne un mot de M6, » |
| V-10 | `resultats.md`, l. 203 | « (b) Établir Exf à partir de `G` obtenu par T79 est donc un cercle de prémisse ; l'établir à partir de `¬G` obtenu par T80 (a) à (c) aussi. (c) Toute démonstration d'une fiabilité est au moins un cercle de règle : elle emploie la raison dont elle parle. La démonstration de Fi_R, la correction, en est un. » | « (b) Établir Exf à partir de `G` obtenu par T79 (a) à (d) est donc un cercle de prémisse ; à partir de `¬G` obtenu par T80 (a) ou (c) aussi. Par T79 (e) ou T80 (b), la prémisse, Exfs ou Exfc, donnait déjà Exf : l'établir ainsi n'apprend rien. (c) La démonstration de Fi_R, la correction, est un cercle de règle. Une démonstration d'Exf n'en est pas un au sens de D50, puisqu'elle conclut sur une chose et non sur une règle ; elle demande seulement que qui la fait raisonne bien (T83 (c)). » |
| V-10 | `resultats.md`, l. 209 | « mais toute route s'établit en raisonnant, et le cercle de règle demeure » | « mais toute route s'établit en raisonnant, et la remarque de T83 (c) demeure » |
| V-11 | `resultats.md`, l. 203 | « (d) Sous Rj, rien n'est établi par un raisonnement. » | « (d) Sous Rj, et si les établissements ont un premier, rien n'est établi par un raisonnement. » |
| V-11 | `hypotheses.md`, l. 177 | « plus rien n'est établi par raisonnement, ni » | « si les établissements ont un premier, plus rien n'est établi par raisonnement, ni » |
| V-11 | `bilan.md`, l. 39 | « sous Rj, rien n'est établi » | « sous Rj, et si les établissements ont un premier, rien n'est établi par raisonnement » |
| V-12 | `hypotheses.md`, avant l. 39 | (rien) | les sept lignes du tableau « Camps » ci-dessus, « Preuve » devenant « Résultat » ; et leur preuve, sous la table |
| V-12 | `hypotheses.md`, l. 39 | « tous les autres » | « tous les autres, et les refus non cités » |
| V-13 | `hypotheses.md`, l. 62 | « **Équivaut à `G`** : Min, sous Exf. » | « **Équivaut à `G`** : Min, sous Exf ; Vid, sous (c′_tot), Pn_i, Pc partout et (b_L4). » |
| V-13 | `hypotheses.md`, l. 63 | « NecK, sous K_0 ; » | « NecK, sous K_0, sous K_p et H3_L, ou, pour les nombres, sous Nb ; H3_L, sous NecK et K_p ; H3_K, sous Exe et Vrc ; non-H3_K, sous Exe et Ord ; » |
| V-14 | `bilan.md`, l. 63 | « 1 : T79 (c) » | « 1 : T79 (c) ; 2 de plus si l'on compte à part T74 (b) partant de Vid, et si T79 (d) conclut GP_K » |
| V-14 | `index.md`, l. 48 | « \| 10 \| 1 \| 10 \| » | « \| 10 \| 1 à 3, selon le découpage \| 10 \| » |
| V-15 | `bilan.md`, l. 95 | « (b) Gar devient Fidep : elle sert » | « (b) Gar devient, avec Pc, Fidep : elle sert » |

V-6 et V-12 ajoutent du texte ; les autres remplacent. Aucune ne change le statut d'une route.

## Ce qui n'est pas contrôlé

- **Au-delà des classes finies** : 2 et 3 choses, plus une hors de tout domaine, 2 et 3 situations. L'absence de contre-modèle n'y est pas une preuve ; chaque route a aussi été refaite à la main.
- **Choix successifs** : aucun modèle sans eux n'est écrit, comme en M5.
- **T81 (d)** : NON TRANCHÉ. **Mth**, **Rj**, T82, T83 : lus à la main ; ils parlent de démonstrations ou de jugements.
- **`Juge`** n'est pas encodé : `Fiable` et `Raisonne` le remplacent. Le nombre des jugements et le seuil ne sont vus qu'à la main.
- **Préc_f** est encodée par sa conséquence « ce qui cause et ce qui est causé est dans le temps » ; les modèles trouvés sont sans cycle, donc datables. **(b)** se lit « aucun cycle ».
- **Table A** : la recherche porte sur 24 hypothèses du registre, au plus 12 accompagnements par énoncé, et deux ou trois choses. Un énoncé resté « aucun camp » l'est dans ces bornes. L'inscription des hypothèses avec leur refus est lue au registre, non recontrôlée une à une.
- **Lectures de « personnel »** autres que K : à la main.
- **Le sens** de « porter », « garantir », « fiable » : hors de mon rôle, comme la vérité des prémisses.
