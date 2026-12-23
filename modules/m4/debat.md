---
title: "Question de Dieu : M4, débat"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, debat, objections, verdicts]
status: draft
updated: 2026-12-23
---

# M4, débat

Premier tour sur le [brouillon](index.md) : [théiste](tour1/theiste.md), [nécessitariste](tour1/necessitariste.md), [naturaliste](tour1/naturaliste.md), [sceptique](tour1/sceptique.md), [vérificateur](tour1/verificateur.md). Suivent les verdicts provisoires du synthétiseur ; la réplique et le recontrôle restent à faire.

## Verdicts provisoires (2026-12-23)

Objet : les 57 objections du premier tour sur le brouillon (commit 693514f), les restes de M3 confiés à ce tour, et les décisions M4-1 à M4-9.

- **Provisoire.** Tout verdict peut être contesté en réplique. Aucune décision n'est tranchée ici : une définition, un axiome ou un mot admis par l'utilisateur reviennent à lui.
- **Numérotation.** Th-1 à Th-13, Né-1 à Né-12, Na-1 à Na-12, Sc-1 à Sc-20 renvoient à O*n*, N*n*, « Objection *n* » et O*n* des fichiers du premier tour. « Vér » renvoie au fichier du vérificateur et aux [annexes](../../annexes/verifications.md), section « M4, premier tour ».
- **Méthode.** Chaque objection a été lue contre le texte qu'elle vise, puis contre les contrôles du vérificateur. **Mes preuves et mes modèles sont faits à la main ; je n'ai exécuté aucun script.** Ce qui en dépend et que personne d'autre n'a contrôlé porte « à contrôler ». Un accord entre membres n'est pas compté comme preuve.
- **Décompte.** 57 objections : **51 FONDÉES, 6 PARTIELLEMENT FONDÉES** (Né-11, Na-1, Na-2, Na-3, Sc-5, Sc-9), **aucune REJETÉE en entier, aucune À CONTRÔLER** quant à son verdict. Un reste de M3, l'extension de T19 (a), est À CONTRÔLER.
- **Réserve sur ce décompte.** Zéro rejet appelle la prudence. Il tient pour partie à ce que beaucoup d'objections visent le même défaut (le tableau des camps, « par hasard », le titre de T52), pour partie à ce que « fondée » porte sur le défaut, non sur le remède : plusieurs remèdes sont écartés. Les parts rejetées sont en section 2, « Ce qui est rejeté ».

### 1. Ce qui est tranché, par cible

| | Cible | Objections | Verdict sur la cible |
|---|---|---|---|
| A | T52, sa portée | Sc-1, Né-12, Th-10, Na-4, Vér | T52 (a) à (d) et leurs preuves tiennent. Le titre, la phrase en gras de l'index et « exactement autant » sont faux |
| B | Lecture V | Th-9, Né-1, Né-2, Vér | Équivoque ; retrait de V proposé, sous M4-1 |
| C | T50, regroupement | Th-1, Sc-2, Sc-19, Vér | Reg et TP sont compatibles et donnent Uniq ; provenances à corriger |
| D | D36 | Na-1 | Prémisse glissée ; la contrainte 9 n'est pas violée |
| E | D29 à D31, D35 : statut | Na-2, Sc-5, Sc-15, Sc-17 | Conditions nécessaires seulement ; sens du mot ou hypothèses : à l'utilisateur |
| F | « Par hasard » (D31) | Né-8, Na-11, Sc-4, Vér | Le mot couvre par définition tout être nécessaire : à corriger |
| G | Montée et arrêt (L16) | Th-2, Th-3, Th-4, Th-11, Né-3 à Né-7, Na-8, Sc-3 | Prémisses trop fortes, routes omises, équivalences tues, des deux côtés |
| H | Tableau des camps, T59 | Th-8, Th-12, Na-5, Na-6, Na-7, Na-9, Sc-8, Sc-11, Sc-12, Vér | Incomplet des deux côtés |
| I | « Fondement », « un seul » | Né-10, Na-10, Sc-7, Vér | Titres plus forts que les énoncés |
| J | Portées | Th-6, Th-7, Né-9, Na-12, Sc-13, Vér | Ajouter « dans `s` » ; KV dans une même situation |
| K | L15 et les bases (M4-2) | Sc-6, Vér | M4-2 (a) demande une clause ; T12 (e) en dépend |
| L | La liste `L` | Sc-10 | Commit a737f43 pour M4-1 à M4-9 |
| M | « Conduit à » | Né-11, Sc-9 | Second sens à préciser ; choix sous M4-7 |
| N | Épreuve par observation | Na-3 | Table à joindre, conditionnelle à M4-2 |

#### A. Portée de T52

**T52 est vrai, son titre est faux.** Ses quatre parties disent que des listes précises de prémisses (celles de L7, de T29 (b), de T37 (d)) ne donnent ni « personnel » ni « non personnel ». Le titre et l'index étendent cela à « aucune prémisse de M0 à M3 ». Deux routes sans mot nouveau l'infirment :

1. **`G`, Nec et Pn_i donnent GI_C** (Né-12 ; Vér, contrôle mécanique). Si rien n'est contingent et si un inévitable qui dépend d'une chose en dépend dans toute situation (Pn_i), rien n'est cause variable ; or choisir l'exige (D29). Elle ne donne pas GI_F.
2. **`G`, Nht et Préc_f, dans toute situation, donnent GI_C, GI_F et GI_KV** (Sc-1). Un être nécessaire est hors du temps (Nht), toute cause précède son effet dans le temps (Préc_f), donc il ne cause rien ; choisir et viser exigent d'être cause. Modèle commun : modèle 1, `a` hors du temps. Témoins : sans `G`, modèle 2 ; sans Nht, `{g, c} / {g}`, `g` à l'instant 0, `c` à l'instant 1, `g → c`, `Choisit(g, c)`, `Vise(g, c, c)`, `Connaît(g, g)` ; sans Préc_f, 𝔑⁺ daté, `g` hors du temps. À contrôler mécaniquement.

Aucune prémisse sans mot nouveau ne mène à GP_L, ni à GI_K dans un ensemble de prémisses qui a un modèle où `G` est vrai (L15 : on y choisit les extensions).

**Remarque du synthétiseur, à contrôler.** Aucune des deux routes n'atteint un *fondement* (D34) : la première exclut tout contingent, la seconde prive l'être nécessaire de tout effet. Avec H2 et un contingent, la première contredit Nec et la seconde redonne n4. L'écart entre « personnel » et « non personnel » ne vient donc pas d'une découverte sur le premier être. Il vient des limites de D29 et D31, qui lient choisir et viser à la causalité. Il faut écrire les deux faits, l'écart et sa source.

Na-4 est juste et complète la correction : le résultat tient à ce que D29 à D31 n'ont aucune condition suffisante. Né-2 et Né-12 ne se contredisent pas : « T52 exact » y vise la preuve, la route vise le titre.

#### B. Lecture V

V satisfait la contrainte 9 et D28 est bien formée : c'est ce que Vér juge VALIDE. L'objection est d'une autre nature. Sous V, `G`, H2_d et un contingent donnent « personnel » (GP_V) sans aucune prémisse sur une personne, et Cnst donne « non personnel » de même. Or la décision Q10 de M0 admet que « produire » n'implique « aucune propriété relevant de H3 (intention, volonté, connaissance) » ([journal](../../methode/journal.md), l. 65, texte admis, hors guillemets), et aucun texte de l'utilisateur ne rapproche personne et variation. Garder V sous le mot « personnel » est une équivoque (contrainte 5). **Verdict : D28 reste, sous le nom « cause variable », condition de `Choisit` ; V quitte D32 et D33.** Le retrait dessert le théiste, qui le demande ; il retire aussi au nécessitariste le GI_V gratuit sous Cnst. Comme il touche le sens de « personnel », il est proposé sous M4-1, non décidé.

Si l'utilisateur maintient V, trois corrections de Vér deviennent nécessaires : témoins de T55 (e) (« ; pour V, modèle 1 et 𝔑 »), positions de T59 (« `L` parmi C, K, F, KV »), cas mêlé `{g, h, c} / {g, h}`, `g → c`.

#### C. T50 : regrouper, dépendre de ses parties

J'ai relu le journal. Ligne « Nécessaire par un autre », colonne « Décision de l'utilisateur », entre guillemets, en entier :

> « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu »

Hors des guillemets, la même ligne ajoute la mise en forme (démontrable sous Pn, Pc et (b), L4) et le motif du renvoi à M4 : un tout dépend de ses parties. La ligne suivante cite : « J'ai l'intuition que le nécessaire par un autre n'est plus si nécessaire » ; « nécessaire » est depuis réservé à l'être par soi, et D20 nomme « inévitable » le reste.

1. **Reg est d'après une phrase de l'utilisateur ; TP ne l'est pas.** TP reprend un motif écrit au journal hors de ses mots. Les prémisses (ligne 18) et la fiche TP sont à corriger. Th-1 se trompe sur ce point en parlant des « deux phrases de l'utilisateur » ; sa route reste juste.
2. **La phrase citée porte sur ce que le cadre appelle aujourd'hui des inévitables** (elle admet un être « nécessaire » dépendant). Reg, écrite sur les nécessaires de D2, n'en est qu'une lecture. L'autre est Reg_i (Sc-2) : « s'il existe des inévitables, l'un d'eux a tous les autres pour parties ».
3. **Reg et TP sont compatibles** : 𝔑 les vérifie. Ensemble elles donnent Uniq (Th-1) : si `t` a pour partie un autre être nécessaire `u`, TP fait dépendre `t` de `u`, contre D2. De même Reg et PdT. « Exclut » donne à lire une contradiction où il y a une route. Sous TP, Reg équivaut à Uniq : la route établit qu'il n'y a rien à regrouper, non que le regroupement réussit.
4. **Trouvaille du synthétiseur, à contrôler.** Reg_i et TP sont vraies ensemble avec deux êtres nécessaires : `{g, h, t} / {g, h, t}`, `g` et `h` parties de `t`, `g → t` et `h → t` partout. Le tout `t` est alors inévitable et dépendant, donc non nécessaire, donc pas Dieu au sens de D1. La conséquence de T50 ne vaut que pour la lecture Reg.

**Aucun texte ne doit dire que l'utilisateur se contredit.** Il a dit une phrase ; elle a deux lectures ; le motif sur les parties n'est pas entre ses guillemets.

#### D. D36 et la contrainte 9

La preuve de Na-1 est juste. « Le contingent pris comme une chose » a pour parties *tous* les contingents. S'il était contingent, il serait partie de lui-même, ce que D35 exclut. S'il existe, il est donc inévitable. Avec Pn_i, Pc partout et (b_L4), son existence donne `G` ; modèle commun `{k, c} / {k}`, `c` partie de `k`, `k → c`.

Mais la contrainte 9 interdit à une définition de *trancher* `G`. Celle-ci ne donne rien tant que l'existence de `k` n'est pas posée : le modèle 2 satisfait la définition, sans `k` et sans `G`. Le défaut est une **prémisse glissée** (contraintes 5 et 8) : « le contingent pris comme une chose » se lit comme s'il désignait, et comme s'il désignait un contingent. Correction du naturaliste retenue ; il la demande contre une expression faite pour lui. Vér juge D36 VALIDE sans avoir examiné cette expression : pas de contradiction.

#### E et F. D29 à D31, et « par hasard »

- **Conditions nécessaires seulement** (Na-2) : exact. L'extension pleine respecte toutes les limites. Un texte doit dire qu'aucune condition suffisante n'est donnée.
- **Limites réfutables** (Sc-5) : la règle citée est exacte (l. 91 du journal : « tout énoncé qui peut être faux et qu'on admet sans preuve est un axiome »). Mais le journal contient le précédent inverse : l'irréflexivité de la cause est « partie du sens de D4 » (l. 110). Les deux voies ont donc un appui dans les textes admis. Le choix n'est ni au formalisateur ni à moi : **M4-10**.
- **« Par hasard »** : la limite 1 (qui vise est cause) et D2 (un être nécessaire n'a pas de cause) font de tout être nécessaire une chose « par hasard », par définition. Le mot est chargé et la contrainte 5 est atteinte. Trois remèdes : réserver les deux mots aux contingents (Né-8), à ce qui a une cause (Sc-4), ou avertir (Na-11, Vér). Le premier est le plus proche de la transmission de M1, « sans intention, ce qui ne veut pas dire sans cause » (l. 140, hors guillemets) : ce texte dit que le hasard n'exclut pas la cause, il n'exige pas qu'il y en ait une. Le choix est **M4-11**.
- **À déclarer dans tous les cas** : la limite 1 fait que Prov entraîne Pr_c, et que tout contingent sans cause est sans dessein.

#### G. Montée, arrêt, et prémisses qui valent leur conclusion

1. **Tr_K, Tr_F contre Or_K, Or_F** (Th-2) : FONDÉ. Or_Q (« toute chose qui a `Q` et qui a une cause est reliée, par une suite finie de causes d'un pas au moins, à une chose qui a `Q` ») suffit à la montée, avec (b) et les choix successifs. L'objection « un être qui connaît a parmi ses causes des choses qui ne connaissent rien » atteint Tr_K, non Or_K.
2. **Limite de ce gain, trouvée par le synthétiseur, à contrôler.** Avec (b_fin) à la place de (b) et des choix successifs, ni Or_Q ni Tr∃_Q ne suffisent. Modèle : `{p, q0, q1, …} / {p}`, `p → qn` et `q(n+1) → qn` pour tout `n`, chaque `qn` se connaissant, `p` ne connaissant rien. Sav, Or_K, Pr_c, Pc, (b_fin) et Pn_i y sont vraies, GP_K fausse. Kdep y est vraie aussi : T55 (a), si on l'établit par (b_fin), demande Tr_K. La réserve « établie avec (b_fin) » ne s'étend pas aux formes Or.
3. **Sous H2_s**, les routes de Sc-3 vers GP_K et GP_F demandent Tr, non Or : la suite finie est donnée d'avance, et Or peut en sortir.
4. **Équivalences, à écrire des deux côtés** (Th-11, Né-3). Sous Pr_c, Pc partout et Pn_i, ce qui n'a pas de cause dans une situation est nécessaire. Donc Kdep équivaut à non-H3_K, Cdep à non-H3_C, Fdep à non-H3_F. De même, sous les prémisses de L7, Conn dans `r` équivaut à Uniq ; et avec Sav et Uniq, Or_K équivaut à « l'être nécessaire connaît une chose dans `r` ». Une prémisse équivalente à sa conclusion n'est pas interdite ; elle porte la mention. Le journal (l. 133) n'a adopté aucun critère de cercle.
5. **Has** (Na-8, Né-6, Sc-3, Vér) : trop forte pour le nécessitariste comme pour le naturaliste. Has_c ne donne pas GI_F (`{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)`). Fdep suffit : « dans toute situation, ce qui vise a une cause ». Vdep, du naturaliste, est la même hypothèse ; garder le nom Fdep.
6. **`¬`Kdep** (Né-4) : avec Pr_c, Pc partout et Pn_i, elle donne GP_K, donc `G`. Témoin sans `¬`Kdep : la chaîne, extensions vides (Pr_c, Pc et Pn_i vraies, Kdep vraie, `G` fausse). Le nécessitariste l'apporte contre lui.
7. **Portées** (Th-3) : `r` suffit pour Conn, Uc, PdT, Ptc, ChV, Tr, Or, et pour Prov en T53 (c). Pour GI, la prémisse doit valoir partout. L'asymétrie est réelle et ne vient pas du brouillon : GP est existentielle, GI universelle.
8. **Cnst et ChV** (Né-7) : pas des miroirs. Cnst entraîne ChV à vide, et les deux s'équivalent sous GI_C.

#### H. Routes omises, des deux côtés

Les preuves sont dans les fichiers cités ; je les ai relues à la main sans trouver de pas fautif. « Méc. » : route contrôlée par script au premier tour.

| Conclusion | Prémisses | Source | À noter |
|---|---|---|---|
| `G` | E1, Pr_c, Pc partout, (b), choix successifs, Cnst_i | Vér, méc. | Cnst_i sert donc les deux camps |
| `G` | Mo, PdT dans `r`, Acyc, Pr_c, Pc partout, Pn_i | Na-5 | dessert son auteur ; Acyc est donc employée en M4 |
| `G` | `¬`Cnst_i, Pn_i, Pc partout, (b_L4) | Sc-3 | miroir de T51 (d), dit « aucun trouvé » |
| `G`, par GP_K | `¬`Kdep, Pr_c, Pc partout, Pn_i | Né-4 | dessert son auteur |
| `G` | « `k` existe » (D36), Pn_i, Pc partout, (b_L4) | Na-1 | dessert son auteur |
| `□¬G` | Conn, Cnst_i, un contingent | Vér, méc. | |
| `□¬G` | Sép, H2_u | Vér, méc. | |
| `□¬G` | H2_s, Mo, Ptc, Mct | Vér, méc. | |
| `□¬G` | Cnst, Mo, TP, Mct ; Cnst, Mo, PdT, un contingent | Vér, méc. | |
| `□¬G` | Mo, PdT, TP, au moins deux choses | Na-6 | incompatible avec Acyc |
| `□¬G` | H3_C exercée partout, Pn_i, (c′_tot) | Th-8 | dessert son auteur ; Pn_i y sert `¬G` |
| `□¬G` | H3_C, Cdep ; H3_F, Fdep | Th-4, Né-5 | miroirs des montées |
| Uniq | Reg, TP ; Reg, PdT | Th-1 | conséquence écrite, non inscrite |
| Plur | `G`, H2_s, Sép | Sc-3 | miroir de T49 (b) |
| GP_C | Chx, Or_C, prémisses de L7 | Th-4 | |
| GP_C | `G`, H2_s, un contingent, ChT | Th-4 | coût : sous L7, un être nécessaire choisit alors tout ce dont il est cause, inévitables compris |
| GP_F | une chose vise dans `r`, Or_F, prémisses de L7 | Né-5 | |
| GP_K ; GP_F | `G`, H2_s, Tr_K, un contingent connaît ; `G`, H2_s, Tr_F, un contingent vise | Sc-3 | |
| GP_K | `G`, Conn, Sav, Tr_K | synthétiseur | à contrôler |
| GP_KC | Ag, Or_KC, prémisses de L7 | Th-6 | |
| H3_C | H2_u directe, un contingent, ChV | Sc-16 | sans Uniq : « il y faut Uniq » est faux |
| GI_C ; GI_F | `G`, Cdep ; `G`, Fdep | Né-5, Na-8, Sc-3 | |
| GI_C | `G`, Nec, Pn_i | Né-12, Vér, méc. | A.1 |
| GI_C, GI_F, GI_KV | `G`, Nht, Préc_f | Sc-1 | A.2 |

Pour le théiste, sept routes vers GP_L de plus ; pour le nécessitariste, quatre vers GI_L ; cinq vers `G`, neuf vers `¬G`. Ces nombres ne mesurent aucune force : une seule prémisse douteuse suffit à neutraliser une route.

**Autres points du tableau.**

- **T55 (e)** équivaut à `¬G` par T46 (a) (Na-9, Sc-11). C'est `¬G` récrite : elle garde sa ligne avec la mention, et n'est plus comptée. Vér la dit VALIDE comme inférence : elle l'est.
- **T53 (b) quitte la ligne `G`** : Tr_K y est superflue (clause 4). Ses autres prémisses contiennent déjà L7.
- **Prov sert `G` avec E1**, Pc partout, (b), les choix successifs et Pn_i. Sur ce point, Th-12 et Vér ont raison contre Sc-8 et Sc-12, qui écrivent la route sans E1. Témoin sans E1 : domaines vides.
- **Mention « entraînée par `¬G` »** : à porter sur Uniq, H2_d, H2_s, H2_u, Nht, Idn, Mn, Reg et Has_c. Elle est la même pour tous et dessert les routes vers `¬G`.

#### I et J. Titres, unicité, portées

- « Fondement personnel » dit plus que GP_L (« un être nécessaire est personnel »). Les titres de T53 et T54 parlent d'« être nécessaire ».
- « Un seul » dit plus que Uniq, qui est vraie quand il n'y en a aucun. Trois cas exclusifs : aucun, un, plusieurs. Uniq_f(`s`), « au plus un fondement dans `s` », suit de Uniq sans l'entraîner (`{g, h, c} / {g, h}`, `g → c`).
- « Au moins une fois » allège GP_L et charge GI_L ; l'autre portée fait l'inverse. Il manque « dans `s` », que T53 (b) et (c) établissent dans `r`.
- « Par nature » (D11) → « exercée partout » : pouvoir choisir n'est pas choisir partout. L'argument de Th-7 par D11 et la clause de Vér sur « propriété » (un prédicat dont le modèle donne l'extension) ne s'accordent pas, puisque Pers_L est un mot défini ; le renommage vaut dans les deux cas, et D11 n'est pas touchée.
- KV peut être éclatée entre deux situations (Vér, Né-9) : l'écrire dans une même situation. Pers_KC (Th-6) entraîne KV ainsi écrite, qui entraîne KV éclatée.

#### K. L15, les bases et M4-2

L15 suppose qu'aucun mot nouveau n'entre dans une base. Ce n'est écrit nulle part dans D18 ni au §1, dont le texte admis dit : « ou une propriété dont le modèle stipule l'extension » (journal, l. 104). Si `{Connaît(g, c)}` ou `{Partie(y, x)}` pouvait être la base de `E(c)`, le contingent aurait une raison sans cause ; T12 (e) tomberait, et ce qui en dépend. **M4-2 (a) demande donc une clause**, à D18 et au §1, textes admis par l'utilisateur, ou une convention de M4 qu'il ratifie. M3 avait écarté une option pour ce motif : même mesure. « Comme `Avant` (D23) » est une analogie fausse : `Avant` est défini, et sa place vient d'une décision (M3-1 bis (ii)).

#### L. La liste `L`

`L` se lit à un commit antérieur à l'ouverture de la décision. Les décisions M4-1 à M4-9 s'ouvrent avec le brouillon 693514f ; **le commit est son parent, a737f43**. Le tableau du brouillon ne peut pas les juger : il a été écrit avec elles. Pour les décisions ouvertes par les présents verdicts (M4-10 à M4-12), le commit est 693514f. L'énoncé propre d'une option compte comme inscrit. Sur a737f43 :

| Option qui admettrait… | Camp |
|---|---|
| Cnst | sert `¬G` (H2_d, un contingent) |
| Cnst_i | sert `¬G` (H2_s, un contingent) et `G` (E1, Pr_c, Pc partout, (b), choix successifs) |
| Prov | sert `G` (E1, Pc partout, (b), choix successifs, Pn_i) |
| Sép | sert `¬G` (H2_u, inscrite en M2 avec son refus) |
| `¬`Kdep, `¬`Perm | sert `G` |
| Kdep, Has, Pt, une lecture H3_L, Mo, Ptc, PdT, Mct | aucun camp : leurs routes demandent une hypothèse non inscrite à cette date |

#### M et N

- **« Conduit à »** (Né-11, Sc-9) : le mot est employé pour Uniq, Plur, GP et GI alors que « sert » ne parle que de `G`. Défauts établis : Uniq_max absente de la liste des conclusions, `G` parfois dans les prémisses et dans la conclusion, conclusions récrites, Uniq vraie si `¬G`. L'emploi est **suspendu à M4-7** ; d'ici là le brouillon écrit « route démontrée vers ».
- **Épreuve par observation** (Na-3) : le tableau manque et la contrainte 7 le demande. Il dépend de M4-2 et porte sur T22 et T23, qui ne parlent pas des mots nouveaux : la partie sous (b) ou (c) est à contrôler.

### 2. Table des verdicts

Effet, si la correction est appliquée : `G`, `¬G` (ajoute une route ou en allège une) ; P, NP (personnel, non personnel) ; 1, Pl (au plus un, plusieurs) ; « moins » devant le côté qui y perd ; N, neutre. **c.** : dessert son auteur.

| N° | Cible | Verdict | Motif, ou pas qui décide | Effet | Correction |
|---|---|---|---|---|---|
| Th-1 | T50 (d), T49, T59 | FONDÉE | Reg et TP donnent Uniq ; le brouillon écrit la contraposée sans l'inscrire. Provenance de TP à corriger | 1 ; c. | P-3, P-4 |
| Th-2 | L16 (a), Tr_K, Tr_F | FONDÉE | Or_Q suffit avec (b) et les choix ; pas avec (b_fin) | P, `G` | P-11 |
| Th-3 | Portée des prémisses | FONDÉE | les preuves de T49 et T53 ne raisonnent que dans `r` | P, 1, `¬G` | P-12 |
| Th-4 | T53, choix | FONDÉE | deux routes omises, et leurs miroirs | P, NP, `¬G` | P-13, P-14 |
| Th-5 | D28, D29, « cause » | FONDÉE | « directe » n'est pas écrit ; D31 admet les intermédiaires | moins P ; c. | P-7 |
| Th-6 | Pers_KV | FONDÉE | le théiste tient plus : choisir ce qu'on connaît | N ; c. | P-9 |
| Th-7 | « Par nature » | FONDÉE | choisir partout n'est pas avoir pour nature de pouvoir choisir ; l'appui sur D11 reste discuté | P | P-9, P-10 |
| Th-8 | T56 | FONDÉE | avec (c′_tot), T56 donne `□¬G` | `¬G` ; c. | P-17 |
| Th-9 | Lecture V | FONDÉE | GP_V suit de la seule contingence de l'effet ; équivoque | moins P ; c. | P-2 |
| Th-10 | T52, conséquence ; T53, T54 | FONDÉE | les charges ne sont pas égales sans condition ; « que rien n'appuie » n'est dit que d'un côté | P, NP | P-1, P-14 |
| Th-11 | Prémisses équivalentes à leur conclusion | FONDÉE | sous L7, Conn vaut Uniq, Or_K vaut sa conclusion, Kdep la sienne | N ; c. | P-15 |
| Th-12 | Prov, E1 | FONDÉE | domaines vides : sans E1, la route ne donne pas `G` | moins `G` ; c. | P-19, P-27 |
| Th-13 | Position prêtée au théiste | FONDÉE | il tient Uniq, H2_s et H3_KC ; il ne prend pas Tr_K | N | P-20 |
| Né-1 | Lecture V | FONDÉE | même motif que Th-9 | moins P | P-2 |
| Né-2 | T59 pour V | FONDÉE | 𝔑⁻ : `g` y est cause variable ; sans objet si V est retirée | N | P-2 |
| Né-3 | Kdep | FONDÉE | sous Pr_c, Pc et Pn_i, Kdep équivaut à non-H3_K | moins NP ; c. | P-15 |
| Né-4 | `¬`Kdep | FONDÉE | ce qui connaît sans cause est nécessaire sous L7, étapes 3 et 4 | P, `G` ; c. | P-13 |
| Né-5 | Arrêt pour C et F | FONDÉE | L16 (b) vaut pour tout `Q` ; seul K est écrit | NP, P | P-13, P-14 |
| Né-6 | Has_c | FONDÉE | `{g, w} / {g, w}`, `Vise(g, w, w)` | moins NP ; c. | P-14 |
| Né-7 | Cnst, ChV | FONDÉE | Cnst entraîne ChV : pas un miroir | N | P-16 |
| Né-8 | « Par hasard » | FONDÉE | limite 1 et D2 suffisent à l'attacher à tout être nécessaire | N | P-8 |
| Né-9 | Portée ; KV éclatée | FONDÉE | connaître ici et choisir ailleurs vérifie KV | NP | P-9 |
| Né-10 | « Fondement personnel » | FONDÉE | GP_L ne dit pas que cet être fonde quelque chose | moins P | P-24 |
| Né-11 | « Conduit à » | PARTIELLEMENT FONDÉE | quatre défauts établis ; la phrase sur les routes sans `G` est fausse | N | P-25 |
| Né-12 | T52, titre ; « exactement autant » | FONDÉE | `G`, Nec et Pn_i donnent GI_C | NP | P-1 |
| Na-1 | D36, « le contingent pris comme une chose » | PARTIELLEMENT FONDÉE | preuve juste ; la contrainte 9 n'est pas violée, le modèle 2 le montre | `G` ; c. | P-6 |
| Na-2 | D29 à D31, conditions | PARTIELLEMENT FONDÉE | conditions nécessaires seulement : établi ; origine observée du sens : non établie | N | P-7, P-21 |
| Na-3 | Épreuve des lectures | PARTIELLEMENT FONDÉE | tableau manquant ; la cellule C est un argument, non une dérivation | N ; c. | P-26 |
| Na-4 | T52, ce qu'il mesure | FONDÉE | aucune condition suffisante : les extensions sont libres | N | P-1 |
| Na-5 | T57, route par PdT | FONDÉE | une cause du monde-chose serait l'une de ses parties, dont il est cause : cycle ; il est donc sans cause | `G` ; c. | P-18 |
| Na-6 | T57, route par TP | FONDÉE | si `g` est le tout, une partie le cause ; sinon le tout le cause ; contre D2 | `¬G` | P-18 |
| Na-7 | T49 (d), T57 (d), (e) | FONDÉE | `r` suffit ; les modèles sans parties dépendent de M4-6 | N | P-18 |
| Na-8 | Has | FONDÉE | nie l'action ordinaire sans nécessité ; Fdep suffit | NP | P-14 |
| Na-9 | T55 (e) | FONDÉE | équivaut à `¬G` par T46 (a) | moins `¬G` ; c. | P-17, P-19 |
| Na-10 | « Un seul » | FONDÉE | Uniq est vraie s'il n'y en a aucun | N | P-3 |
| Na-11 | « Par hasard » | FONDÉE | même motif que Né-8 | N | P-8 |
| Na-12 | Portée « dans `s` » | FONDÉE | T53 (b), (c) donnent plus que GP_L | N | P-9 |
| Sc-1 | T52, index | FONDÉE | `G`, Nht et Préc_f donnent GI_C, GI_F, GI_KV | NP | P-1 |
| Sc-2 | Reg, TP, provenance | FONDÉE | journal relu : TP est hors guillemets, la phrase vise des inévitables | N | P-4 |
| Sc-3 | Routes plus faibles ; miroirs | FONDÉE | chacune des routes refaite ; Tr, non Or, sous H2_s | Pl, P, NP, `G` | P-13, P-14 |
| Sc-4 | « Par hasard » | FONDÉE | défaut établi ; l'exigence d'une cause est une option, non une correction | N | P-8 |
| Sc-5 | Limites réfutables | PARTIELLEMENT FONDÉE | règle exacte, mais précédent inverse au journal (l. 110) | N | M4-10 |
| Sc-6 | M4-2 (a), D18, §1 | FONDÉE | `{Connaît(g, c)}` comme base défait T12 (e) | N | P-22 |
| Sc-7 | « Fondement », Uniq_f | FONDÉE | D34 définit le fondement par l'effet ; les titres ne le demandent pas | N | P-24 |
| Sc-8 | T59, T53 (b) | FONDÉE | Tr_K superflue pour `G`. La ligne de remplacement oublie E1 | moins `G` | P-19 |
| Sc-9 | « Conduit à » | PARTIELLEMENT FONDÉE | second sens établi ; M3-8 n'est pas rouverte | N | P-25 |
| Sc-10 | La liste `L` | FONDÉE | le tableau et les décisions sont du même commit | N | P-25 |
| Sc-11 | T55 (e), T46 | FONDÉE | même motif que Na-9 ; `G` seule n'oblige ni à H3 ni à sa contraire | moins `¬G` | P-17, P-23 |
| Sc-12 | Refus et mentions | FONDÉE | mentions absentes de Uniq, H2, Nht, Idn, Mn, Reg | N | P-19 |
| Sc-13 | « Au moins une fois » | FONDÉE | la portée possible allège GP et charge GI | N | P-9 |
| Sc-14 | Q10, D1 cités en partie | FONDÉE | journal relu, l. 27 et 65 | N | P-9 |
| Sc-15 | D30 | FONDÉE | `Connaît` prend une chose, non un énoncé quelconque ; « exclut » dit trop | moins P | P-7, P-21 |
| Sc-16 | T53, « il y faut Uniq » | FONDÉE | `{g, h, c} / {g, h}`, `g → c`, `h → c`, les deux choisissant | P | P-13 |
| Sc-17 | Appels à l'expérience | FONDÉE | aucune source ; contrainte 7 | N | P-21 |
| Sc-18 | T51, « seul » | FONDÉE | on n'en tire qu'un inévitable ; ce n'est pas « seul un inévitable » | N | P-16 |
| Sc-19 | Reg, Uniq_max | FONDÉE | `Partie` se lit dans une situation | N | P-5 |
| Sc-20 | Idn, Mn | FONDÉE | si l'identité à `g` est une propriété, Idn est vraie d'office et Mn vaut Uniq | N | P-23 |

**Points INVALIDES du vérificateur, repris tels quels** : T48, troisième témoin ; T52, titre ; T53, « il y faut Uniq » ; T55 (e), témoins pour V ; T56, conséquence (contre-modèle `{g, c, e} / {g, d}`) ; T59, ligne `G` et positions ; refus de Prov ; refus de Has ; tableau, six lignes ; MC_v ; T45, statut. Ses réserves sur D11, D31, D32, D34 et D18 sont en P-5, P-8, P-9, P-22 et P-23.

**Ce qui est rejeté**, dans des objections par ailleurs fondées :

| Où | Part rejetée | Motif |
|---|---|---|
| Na-1 | « ne peut pas » au titre de la contrainte 9 | l'existence de `k` est une hypothèse ; modèle 2 |
| Na-2 | le sens des mots « est emprunté à des choses observées » | affirmé, non démontré ; à écrire comme INTUITION du naturaliste |
| Na-3 | la cellule C comme dérivation | c'est un argument pour tenir `Choisit` hors des observations, non une preuve |
| Né-11 | « une route vers GP_L ou GI_L dont `Γ` ne contient pas `G` sert aussi `G`, par la même preuve » | la clause 4 l'interdit quand une prémisse devient superflue (T53 (b)) |
| Sc-5 | la première voie « suit sa règle à la lettre », donc s'impose | le journal contient le précédent de D4 |
| Sc-9 | l'emploi de « conduit à » rouvrirait M3-8 | le brouillon le déclare « à décider » (M4-7) |
| Th-1 | « les deux phrases de l'utilisateur » | TP est hors guillemets |
| Sc-8, Sc-12 | route de Prov sans E1 | domaines vides |
| Sc-4 | « par hasard » exige une cause | non exigé par le texte de M1 ; reste une option de M4-11 |

### 3. Où les membres se contredisent

1. **Situation à une seule chose, est-elle un monde-chose ?** Théiste et sceptique : oui, à vide. Nécessitariste et naturaliste : non. Rien n'en dépend si T57 (d) et (e) reçoivent des modèles à parties. M4-6.
2. **« Unique », mot nu.** Théiste et nécessitariste : Uniq (au plus un). Naturaliste : Un (exactement un). Le sceptique demande de plus Uniq_f. M4-5.
3. **M4-7.** Théiste, nécessitariste et naturaliste : (a), avec mentions. Sceptique : (c).
4. **M4-2.** Théiste, nécessitariste et sceptique : (a). Naturaliste : (c), avec un critère d'enregistrement.
5. **« Par hasard ».** Trois textes différents. M4-11.
6. **KV.** Deux situations possibles selon la lettre du brouillon ; une même situation selon le nécessitariste ; le théiste ajoute KC.
7. **Statut des limites de D29 à D31.** Sceptique : hypothèses, de préférence. Naturaliste : partie du sens, pourvu qu'on dise qu'elles ne suffisent pas. M4-10.
8. **Limite 1 et M4-8.** Théiste, nécessitariste et naturaliste la gardent dans la définition ; le sceptique la sort.
9. **E1 dans la route de Prov.** Théiste et vérificateur contre sceptique : les premiers ont raison.
10. **D11.** Th-7 y applique « avoir Pers_L », que la clause du vérificateur exclurait. Sans effet sur la correction.
11. **V.** Contradiction apparente seulement entre le vérificateur (forme) et les membres (sens).

### 4. Restes de M3

| Reste | Verdict | Suite |
|---|---|---|
| MC_v, camp | FONDÉ (Vér, sceptique) : elle entraîne MC_c2 et la remplace en g4, n3 et n6. n8 : l'implication seule, à contrôler. MC_ci est juste | P-28 |
| T45, statut, « celle de (b) » | FONDÉ : c'est la seconde conjonction de (d) qui nomme les choix successifs | P-28 |
| Candidat 1 : HT0 et Nht, même situation, donnent `□¬G` | Retenu. Mention : Nht entraînée par `¬G`. Témoins à contrôler mécaniquement | P-28 |
| Candidat 2 : HT0, Cnt_1, bon ordre des instants, donnent `□¬G` | Retenu comme variante de n7, non comme route de plus. Témoins à contrôler | P-28 |
| Candidat 3 : HT0, Préc, MC_p, Cnt_1, Pr_c et Pc incompatibles | Retenu, ligne de T45. Théiste et nécessitariste la dérivent chacun de leur côté ; je l'ai refaite. Témoins à contrôler | P-28 |
| n12 et n5 | Remarque du sceptique, retenue : HT0, Préc et Pc donnent Préc_f ; sous Pc, n12 se ramène à n5 | T44, une phrase |
| Extension de T19 (a), nécessitariste | **À CONTRÔLER** : modèle des couples `(x, n)`, relu sans faute trouvée. Ne pas l'écrire dans la fiche avant contrôle | vérificateur |
| « Aucun coût propre », quatre places | La mention serait **fausse partout** : fiche théiste l. 115 et 124, nécessitariste l. 101 et 128. Un coût est nommé dans chaque cas | textes des tenants |

**n12, position de chaque membre.** Tous acceptent la validité.

- **Théiste** : retire HT0. Coût métaphysique : une chose existe sans être présente à aucun instant. S'engage, si l'on établit HT0, Préc et MC_p, à nier Cnt_1.
- **Nécessitariste** : nie la conjonction sans désigner la prémisse fausse. Coût épistémique.
- **Naturaliste** : ne la prend pas à son compte. Il écarte HT0, Préc et Cnt_1, suspend MC_p, et note que H2, entraînée par `¬G`, y serait circulaire pour lui.
- **Sceptique** : suspend les prémisses ; ajoute {HT0, Préc, MC_p, Cnt_1, H2, `G`} à la liste de ce qu'il exclut.

Aucun ne la défend : n12 est inscrite, sans tenant. Reports aux fiches après la réplique : théiste l. 112, 115, 124 ; nécessitariste l. 83 (après contrôle), 101, 128 (« n1 à n12 ») ; naturaliste et sceptique, étendre à n12.

### 5. Corrections demandées au formalisateur (provisoires)

Entre crochets, le côté que la correction aide. À n'appliquer qu'après la réplique et les verdicts définitifs. Sauf mention, le statut des résultats ne change pas.

- **P-1** (A). T52, index, T54, T59 [NP ; écart et source écrits]
  - Index : « **Les prémisses de L7, de T29 (b) et de T37 (d) ne mènent ni à « personnel », ni à « non personnel » (T52). Aucun énoncé sans mot nouveau ne mène à « personnel » ; deux conjonctions mènent à « non personnel » au sens du choix, l'une aussi au sens de la fin, parce que choisir et viser demandent, par définition, d'être cause (T54 (g), (h)).** »
  - Titre de T52 : « Les prémisses de L7, de T29 (b) et de T37 (d) ne mènent ni à « personnel », ni à « non personnel » ».
  - Conséquence de T52 : remplacer « exactement autant » par « de même : chacun doit une prémisse que M0 à M3 ne démontrent pas ». Ajouter : « Ce résultat tient à ce que D29 à D31 n'ont pas de condition suffisante ; une définition qui en aurait une demanderait de le refaire. Il ne couvre pas des observations qui contiendraient ces mots (M4-2). »
  - T54 (g) : `G`, Nec et Pn_i donnent GI_C ; mention « Nec exclut tout contingent ». T54 (h) : `G`, Nht et Préc_f donnent GI_C, GI_F et GI_KV ; mention « l'être nécessaire n'y est cause de rien ». Témoins en 1.A.
  - T59, dernière phrase : « aucun énoncé sans mot nouveau, évalué dans 𝔑, ne les sépare ».
- **P-2** (B). D28, D32, D33, T47, T51, T52 (d), T54 (c), tableau [moins P et moins NP ; suspendue à M4-1]
  - D28 : « C'est une condition de `Choisit` (D29), non une lecture de « personnel ». » Retirer Pers_V de D32 et V de D33.
  - T51 (a) : « un être nécessaire cause variable », sans « : GP_V ». T54 (c) : « aucun être nécessaire n'est cause variable, donc GI_C ». Fondre non-H3_V dans Cnst.
- **P-3** (C, I). T49, D34, index [1 ; mention du cas vide]
  - Titre de T49 : « Routes vers au plus un être nécessaire ». Ajouter (f) : Reg et TP donnent Uniq ; Reg et PdT de même ; « sous TP, Reg équivaut à Uniq ».
  - D34 : « Trois cas, exclusifs : aucun (`¬G`), un (Un), plusieurs (Plur). Uniq réunit les deux premiers. »
  - Index : « cinq routes mènent à au plus un, donc à un seul si `G` ; deux à plusieurs (T50), `G` comprise ».
- **P-4** (C). T50, Reg, TP, prémisses ligne 18 [N]
  - T50 (d), remplacer « exclut TP » par : « Reg donne Uniq_max, et non Uniq ; avec TP, elle donne Uniq (T49 (f)) ». Conséquence : « Reg et TP ne tiennent ensemble que s'il y a au plus un être nécessaire ; il n'y a alors rien à regrouper. L'utilisateur seul peut dire si l'une ou l'autre lit sa pensée. »
  - Reg : citer la phrase entière du journal, puis : « Reg en est une lecture, sur les nécessaires de D2 ; Reg_i, sur les inévitables, en est une autre : s'il existe des inévitables, l'un d'eux a tous les autres pour parties ».
  - TP et prémisses : « Reg : d'après une phrase de l'utilisateur, à confirmer ; TP : journal, motif du renvoi, hors des mots cités de l'utilisateur ».
- **P-5** (C). D34, Reg [N] : Uniq_max(`s`) et Reg(`s`) : « n'est partie (D35), **dans `s`**, d'aucun autre être nécessaire ». T50 (d) : « Reg(`s`) donne Uniq_max(`s`) ». Uniq_max nue : dans `r`.
- **P-6** (D). D36 [ferme une prémisse vers `G`] : « **Le contingent pris comme une chose** serait un tout dont les parties sont tous les autres contingents. Qu'il existe est une hypothèse, distincte de Mo ; qu'il soit contingent ou non ne se tire pas de sa définition. » Inscrire à part la route de Na-1, pour l'ancien sens.
- **P-7** (E). D28 à D31 [moins P]
  - En tête de « Mots nouveaux du langage » : « Ces termes n'ont que des conditions nécessaires. Rien ici ne dit ce qui suffit à choisir, connaître ou viser. » Puis, selon M4-10.
  - D28, D29 : « cause **directe** ». D29 : « une variation introduite par un intermédiaire n'est pas celle du premier terme » ; D31 : « on peut viser une fin éloignée ».
  - D30 : remplacer « Exclut » par « N'est pas impliqué par : porter un enregistrement ; être cause ».
- **P-8** (F). D31 [N ; suspendue à M4-11] : Texte (a) : « **Par providence** : `y`, contingent, existe dans `s` et y a un dessein. **Par hasard** : `y`, contingent, existe dans `s` et n'y a aucun dessein, ce qui ne dit pas qu'il est sans cause. Un être nécessaire est sans dessein par la limite 1 ; ce n'est pas une thèse sur lui. » Ajouter : « Par la limite 1, Prov entraîne Pr_c, et tout contingent sans cause est sans dessein. »
- **P-9** (J). D32, index [NP pour KV ; charge le théiste pour KC]
  - Ajouter « Pers_L dans `s` ». Renommer « par nature » en « **exercée partout** », sans renvoi à D11. Ajouter : « « au moins une fois » allège GP_L et charge GI_L ; « exercée partout » fait l'inverse ».
  - Pers_KV : « dans une même situation, il connaît, et il choisit ou vise ». Ajouter **Pers_KC** : « il choisit une chose qu'il y connaît ».
  - Citer Q10 (« intention, volonté, connaissance ») et la phrase de D1 (l. 27) ; dire que les lire F, C et K est du formalisateur. T53 : (b) et (c) donnent la conclusion dans `r`.
- **P-10** (J). T56 [N] : Titre : « Le prix du choix exercé partout ». Conséquence : « le fondement choisit un effet au moins dans chaque situation, et ne peut pas ne rien produire ». « **Coûte au** théiste qui tient à la fois que le fondement choisit dans toute situation et qu'il aurait pu être seul ; non à qui tient que pouvoir choisir est de sa nature. »
- **P-11** (G). L16 [P et `G` pour (a) ; charge le nécessitariste pour (c)]
  - (a) : « si, dans `r`, toute chose qui a `Q` et qui a une cause est reliée par une suite finie de causes, d'un pas au moins, à une chose qui a `Q` ». Tr_Q, forme forte, entraîne Tr∃_Q, qui entraîne Or_Q. « La réserve « établie avec (b_fin) » ne vaut que pour Tr_Q. »
  - (c), nouveau : « Sous Pr_c, Pc partout et Pn_i, « dans toute situation, ce qui a `Q` a une cause » équivaut à « aucun être nécessaire n'a `Q` dans aucune situation » ».
  - « (b) est plus courte que (a) parce qu'elle pose un universel sur `Q` ; le nombre de prémisses ne mesure pas la charge. »
- **P-12** (G). Conn, Uc, PdT, Ptc, ChV, Tr, Or, Prov [P, 1, `¬G`] : Écrire les formes « dans `r` » et les employer en T49, T53 et T57. T54 : « ici la prémisse doit valoir dans toute situation ». T48 garde la forme partout.
- **P-13** (G, H). T50, T53 [P, `G`, Pl]
  - Ajouter les routes GP de la table H, leurs témoins et leurs coûts ; T53 (b), (c) avec Or. Remplacer « sous H2_s, le modèle de T51 (b) laisse `g` sans choix » par « sous H2_s, ChV ne suffit pas ; ChT suffit ».
  - Remplacer « il y faut Uniq » par : « Les routes (a) à (d) ne donnent que GP_L ; Uniq y suffit pour passer à H3_L. Avec H2_u directe à la place de H2_d, (a) donne H3_C, sans Uniq. »
  - T50 : ajouter `G`, H2_s et Sép vers Plur, miroir de T49 (b).
- **P-14** (G). T54, Has, Has_c, Kdep [NP, mieux fondé ; moins NP pour Has_c]
  - Inscrire **Cdep** et **Fdep** (« dans toute situation, ce qui choisit, vise, une chose a une cause »), avec refus : « si tu la nies, une chose vise sans rien devoir à une autre ; sous Pr_c, Pc partout et Pn_i, c'est affirmer un être nécessaire qui vise ». T54 (e), (f) : `G` et Cdep donnent GI_C ; `G` et Fdep donnent GI_F. Has reste citée comme plus forte.
  - Has_c : « donne : aucun être nécessaire ne vise en produisant un contingent ; ne donne pas GI_F ».
  - T54 : « Kdep, Cdep, Fdep, Pt, Cnst et Has sont, comme les prémisses de T53, des énoncés que rien n'appuie dans M0 à M3 ».
- **P-15** (G). T49, T53, T54, tableau [charge les deux côtés] : Mention « équivaut à sa conclusion sous Pr_c, Pc partout, Pn_i » : Kdep, Cdep, Fdep. Sous les prémisses de L7 : Conn dans `r` équivaut à Uniq ; avec Sav et Uniq, Or_K équivaut à « l'être nécessaire connaît une chose dans `r` ».
- **P-16** (G). Cnst, ChV, T51, index [N]
  - Miroir de T53 (a) : « Cdep donne GI_C (T54 (e)) ». Refus de ChV : « Cnst l'entraîne ; sous GI_C, elle équivaut à Cnst ».
  - Index : « par intermédiaires, on n'en tire qu'un inévitable cause variable ». T51 (e), nouveau : « Cnst_i, un contingent, Pr_c et Pc dans `r`, (b) et les choix successifs sont incompatibles ».
- **P-17** (H). T55 [`¬G` pour Th-8 ; moins `¬G` pour (e)]
  - (a) : avec Or_K ; avec (b_fin), Tr_K. (e) : « et réciproquement (T46 (a)) : c'est `¬G` récrite ; n'est pas comptée parmi les routes ».
  - Ajouter : H3_C exercée partout, Pn_i et (c′_tot) ; H3_C et Cdep ; H3_F et Fdep. Index : accorder le compte.
- **P-18** (H). T57 [`G` et `¬G`] : Écrire Ptc et PdT dans `r`. Remplacer les modèles sans parties par `{m, a} / {m}` ou `{m, a} / {m, a}`, `a` partie de `m`. Ajouter la route de Na-5 vers `G`, celles de Na-6 et de Vér vers `¬G`, avec « incompatible avec Acyc » pour Na-6.
- **P-19** (H). Tableau des camps, T59 [les deux camps]
  - Porter les lignes de la table H : Conn, Cnst_i (deux camps), Sép, Ptc (deux camps), PdT, TP, Reg, `¬`Kdep, `¬`Cnst_i. Retirer T53 (b) et son miroir de la ligne `G`.
  - Prov : « E1, Pc partout, (b), choix successifs, Pn_i ». Mention « entraînée par `¬G` » : Uniq, H2_d, H2_s, H2_u, Nht, Idn, Mn, Reg, Has_c.
- **P-20** (H). T59, positions [N]
  - Théiste : « `G`, Uniq, H2_s, H3_KC ; il doit les prémisses de L7, Conn dans `r`, Ag et Or_KC ». Nécessitariste : `G`, et Kdep, Cdep, Fdep.
  - Naturaliste : « s'il tient `¬G` comme hypothèse, il tient par elle H3_L et non-H3_L pour vraies à vide, GP_L et GI_L pour fausses ; sans elle, il ne pose ni l'une ni l'autre ». Sceptique : inchangé.
- **P-21** (E). Refus de Has, Pt, Uc, PdT, Sav, Prov [N]
  - Retirer « expérience commune », « pas d'exemple connu », « récits ordinaires », « cas ordinaire », ou écrire « INTUITION, sans observation admise ». Uc : « se réfute, sous réserve, par deux causes distinctes observées d'une même chose ».
  - Sav : « coût épistémique : aucun acte de celui qui examine n'est un cas de `Connaît` ; que savoir un énoncé en soit un, D30 ne le dit pas ». Prov : « ajoute une visée à une cause au moins de chaque contingent ». Idn, Mn, Reg, refus : « C'est affirmer `G`, et plus d'un être nécessaire. »
- **P-22** (K). L15, définitions (préambule), T52 (b) [N ; suspendue à M4-2] : L15 : « sous M4-2 (a) : aucun énoncé en `Choisit`, `Connaît`, `Vise` ou `Partie` n'entre dans une base ; deux textes admis, D18 et le §1, sont à compléter ». Retirer « Comme `Avant` (D23) ». Ajouter `Partie` en T52 (b). Conséquence de L15 : la contrainte 9 vaut aussi pour H3_L, non-H3_L, GP_L, GI_L.
- **P-23** (autres). T46, T48, T49 (c), T57, T58 (b) [N]
  - T48, troisième témoin : `{g, h, c} / {g, h, d}`, `g → c` et `h → c` dans `r`, `g → d` et `h → d` dans `s2`.
  - T46 : « qui affirme `G` et l'une des deux en doit la charge ; `G` seule n'oblige à aucune ».
  - T49 (c) : « où « propriété » est un prédicat dont le modèle donne l'extension ; l'identité à une chose nommée n'en est pas une. Sinon Idn est vraie d'office et Mn équivaut à Uniq. » D11 n'est pas modifiée. T57, T58 (b) : fidélités signalées par le naturaliste et le sceptique.
- **P-24** (I). T53, T54, D34 [moins P] : Titres : « Routes vers un être nécessaire personnel » ; « Routes vers « aucun être nécessaire n'est personnel » ». D34 : « **Uniq_f(`s`)** : au plus un fondement dans `s`. Uniq l'entraîne ; la réciproque est fausse ; Uniq_f dépend de `s`. » Index : dire laquelle répond à la question du sommaire.
- **P-25** (L, M). Hypothèses, « `L` » et « conduit à » [N ; second point suspendu à M4-7]
  - « Pour M4-1 à M4-9, `L` se lit au commit a737f43, l'énoncé propre de chaque option comptant comme inscrit. Le tableau se lit au commit 693514f ; il ne juge aucune de ces décisions. »
  - « Route démontrée vers `X` », `X` parmi Uniq, Uniq_max, Plur, GP_L, GI_L, sans prémisse superflue. Mentions : « entraînée par `X` » ; « équivalente à `X` sous `Γ` » ; « `X` vraie si `¬G` » ; « conclusion récrite ».
- **P-26** (N). D32 [N ; partie (c) suspendue à M4-2] : Joindre le tableau d'épreuve de Na-3, lignes C, K, F, KV, avec le motif de C écrit comme argument, et ses trois remarques.
- **P-27** (H). Prémisses [N] : Acyc : « employée en M4 par la route de Na-5 ». E1 : « employée par la route de Prov vers `G`, par celle de Cnst_i, et là où `G` est remplacé par les prémisses de L7 ». Lignes 19 à 21 : ce que chaque tenant prend à son compte (P-20). Index : « Débat », premier tour fait.
- **P-28** (M3). `modules/m3/` [les deux camps]
  - Hypothèses, MC_v : « **Signalée, sert `G`** par « MC_d ou MC_v » (g1) et, à la place de MC_c2, avec les prémisses de g4 ; **et `¬G`**, de même, avec celles de n3 ou n6, au sens (2). Vraie à vide si rien n'est dans le temps. » Ajouter sa ligne au tableau.
  - T45, statut : « celle de (b) » devient « celle de (d) ». Inscrire les candidats 1 et 2 en T44, le 3 en T45, après contrôle des témoins. T44 : « HT0, Préc et Pc donnent Préc_f ; sous Pc, n12 est un cas de n5 ».

### 6. Décisions à arbitrer

**Rien n'est tranché.** `L` : commit a737f43 pour M4-1 à M4-9, 693514f pour M4-10 à M4-12. « Aucun camp » veut dire : aucune route trouvée au sens (r). Règles d'arbitrage : 1, l'option neutre qui ne rouvre rien ; 2, la moins coûteuse ; 3, si toutes servent un camp, l'écrire ; 4, prioritaire, la plus proche des mots de l'utilisateur.

| N° | Question | Options, et demandes des membres | Camp au sens (r), et effet à part | Ce que disent les mots de l'utilisateur |
|---|---|---|---|---|
| M4-1 | Sens de « personnel » | (a) lectures séparées, V comprise ; **(a′)** séparées, sans V, KV dans une même situation, KC ajoutée (théiste, nécessitariste ; compatible avec les deux autres) ; (b) KV seule ; (c) une seule autre lecture ; (d) un autre sens, à dire | Aucun camp (L15). À part : V donne « personnel » à qui a `G`, H2_d et un contingent ; KC charge le théiste ; KV est la plus facile à nier | « Personnel et bon se démontrent plus tard, avec d'autres axiomes » (l. 27) ; hors guillemets : « intention, volonté, connaissance » (Q10) ; registre : « intelligence, volonté ». Ils penchent vers plusieurs composantes ; ils ne disent ni « et » ni « ou », et ne parlent pas de variation |
| M4-2 | Les mots nouveaux dans les bases, dans les observations | (a) ni l'un ni l'autre (théiste, nécessitariste, sceptique) ; (b) les deux ; (c) observations seulement (naturaliste). Toutes demandent une clause : (a) et (c) à D18 et au §1, (b) et (c) à « observation » | Aucun camp trouvé. (b) défait T12 (e) et ce qui en dépend. À part : sous (b) ou (c), une observation de `Connaît` donnerait Sav, et une de `Vise` réfuterait Has | Rien. L. 104 ne parle que de « propriété » ; texte admis à compléter |
| M4-3 | Portée de Pers_L | (a) au moins une fois ; (b) exercée partout ; (c) dans `s`. Les membres demandent (a), les trois portées étant nommées | Aucun camp. (a) allège GP et charge GI ; (b) l'inverse, et ouvre la route de Th-8 vers `¬G` | Rien |
| M4-4 | H3 : « si `G`, alors… » ou « il existe… » | (a) tout être nécessaire est personnel, vraie à vide si `¬G` (tous) ; (b) `G` contenue dans H3 | (a) aucun camp ; (b) met `G` dans H3, donc sert `G` par son énoncé | « Personnel et bon se démontrent plus tard, avec d'autres axiomes » : une thèse sur Dieu une fois posé. Règle 4 vers (a) |
| M4-5 | Unicité, et le mot nu « unique » | (a) Uniq ; (b) Uniq_max ; (c) formes séparées et nommées (théiste, nécessitariste), à compléter par Un et Uniq_f. Reste le mot nu : Uniq, ou Un (naturaliste) | Aucun camp. Uniq est vraie si `¬G` ; Uniq_max suit de Reg seule | « un seul être appelé Dieu » (l. 53). « Un seul » penche vers Un ; il ne dit pas si un tout de plusieurs compterait |
| M4-6 | Monde-chose : le tout est-il cause, effet, ou rien ? | (a) la définition ne pose aucune cause et n'en exclut aucune (tous) ; (b) TP dans la définition ; (c) PdT dans la définition. Puis : une situation à une chose, oui ou non | (a) aucun camp. (b), (c) mettent une thèse réfutable dans une définition | Le motif « un tout dépend de ses parties » est hors guillemets |
| M4-7 | « Conduit à » | (a) garder, avec les mentions de P-25 (théiste, nécessitariste, naturaliste) ; (b) étendre « sert » à d'autres conclusions que `G`, ce qui rouvre M3-8 ; (c) « route démontrée vers », sans nouveau mot (sceptique) | Aucun camp. (c) est la moins coûteuse ; (a) avec mentions dit la même chose | Rien : mot du formalisateur |
| M4-8 | Un dessein exige-t-il quelqu'un qui vise ? | (a) oui, dans la définition (théiste, nécessitariste, naturaliste) ; (a″) oui, mais comme hypothèse à part (sceptique) ; (b) non | Aucun camp dans `L`. **À part**, avec Prov, thèse transmise par M1 et écrite par le formalisateur en M4 : (a) fait que Prov entraîne Pr_c et donne `G` | « le pourquoi c'est le dessein, pas la raison » (l. 140). Il distingue dessein et raison ; il ne dit pas si un dessein peut n'être celui de personne |
| M4-9 | Admettre une des hypothèses de M4 | (a) aucune, toutes inscrites avec refus, et avec elles Or_K, Or_F, Or_C, Or_KC, Chx, Ag, ChT, Cdep, Fdep, Tr_C, « une chose vise dans `r` » (tous) ; (b) en admettre une | (a) aucun camp ; (b) voir le tableau de L, section 1 | Il attend « d'autres axiomes » (l. 27), sans en nommer. Un axiome revient à lui seul |
| M4-10 | **Nouvelle.** Limites de D29 à D31 et D35 | (a) partie du sens du mot, comme l'irréflexivité de D4 ; (b) hypothèses, chacune avec son refus, nommées dans les statuts | Aucun camp trouvé. (b) allonge la liste des prémisses de T53 à T56, des deux côtés | Deux textes admis, de sens contraire : l. 91 pour (b), l. 110 pour (a) |
| M4-11 | **Nouvelle.** « Providence », « hasard » : à quoi s'appliquent-ils ? | (a) aux contingents (nécessitariste) ; (b) à ce qui a une cause (sceptique, variante du naturaliste) ; (c) à toute chose, avec avertissement (vérificateur, naturaliste) | Aucun camp. (c) attache un mot chargé à tout être nécessaire ; (b) laisse un contingent sans cause sans aucun des deux mots | « sans intention, ce qui ne veut pas dire sans cause » (l. 140, hors guillemets). Le plus proche : (a) |
| M4-12 | **Nouvelle.** « On peut les regrouper en un seul être » | (a) Reg, sur les êtres nécessaires ; (b) Reg_i, sur les inévitables ; (c) façon de parler : une pluralité, sans tout. Et : reprend-il « un tout dépend de ses parties » ? | Aucun camp. Reg avec TP donne Uniq ; Reg_i avec TP donne un tout qui n'est pas nécessaire (à contrôler) | La phrase citée en 1.C, dite avant « nécessaire par un autre n'est plus si nécessaire » : elle vise des êtres dont certains dépendent, donc plutôt (b) ; la phrase suivante a pu la rendre caduque |

**Ce qui revient à l'utilisateur seul** : le sens de « personnel » (M4-1) et de « regrouper » (M4-12) ; le statut des limites (M4-10) ; toute clause à D18 et au §1 (M4-2) ; toute admission d'un axiome (M4-9). S'y ajoute un point sur Sav : son propre acte, quand il examine, est-il un cas de `Connaît` au sens de D30 (« `x` connaît que `y` existe ») ? Le brouillon le suppose dans le refus de Sav, D30 ne le dit pas, et aucun membre ne peut le dire à sa place.

### 7. Ce que la réplique doit trancher

**Au théiste.** Tu remplaces Tr_K par Or_KC pour échapper à l'objection des causes qui ne connaissent rien. Avec (b_fin), Or_KC ne suffit plus : au modèle de 1.G.2, ajoute une situation `{p, q0, q1, …}` où seule `p` est cause des `qn`, et fais choisir et connaître `qn` par `q(n+1)` dans `r` (à contrôler). Assumes-tu (b) et les choix successifs pour cette route, ou reviens-tu à une forme Tr ?

**Au nécessitariste.** Kdep, Cdep et Fdep équivalent, sous tes prémisses Pr_c, Pc et Pn_i, à tes conclusions, et `¬`Kdep donne `G`. Acceptes-tu que les trois portent la mention « équivaut à sa conclusion sous `Γ` », et retires-tu la phrase rejetée de N11 ; sinon, quelle raison donnes-tu de Kdep qui ne soit pas non-H3_K ?

**Au naturaliste.** Tu demandes M4-2 (c). Quel énoncé d'enregistrement, vérifiable sans supposer l'état de la chose enregistrée, ferait de `Connaît(a, b)` ou de `Vise(a, b, c)` une observation ? Sans critère écrit, acceptes-tu (a) ? Dis aussi si tu maintiens que D36 viole la contrainte 9, contre le modèle 2.

**Au sceptique.** « Ce qui ne veut pas dire sans cause » n'exige pas une cause. Sur quel texte appuies-tu l'exigence d'une cause dans « par hasard », et que perd-on, avec M4-7 (a) et les mentions de P-25, que (c) garderait ?

**Au vérificateur, second tour.** À contrôler, si possible par script :

1. `G`, Nht, Préc_f vers GI_C, GI_F, GI_KV : modèles datés et témoins (Sc-1) ; et la remarque « aucune des deux routes n'atteint un fondement » (1.A).
2. Contre-modèle (b_fin) de 1.G.2, et sa forme pour Or_KC (section 7, théiste), infinis, donc à la main : Sav, Or_K, Tr∃_K, Kdep, Pr_c, Pc, (b_fin), Pn_i vraies, GP_K fausse.
3. L16 (a) avec Or_Q ; strictitude Tr, Tr∃, Or (Th-2) ; formes « dans `r` » (Th-3).
4. L16 (c) et les équivalences : Kdep, Cdep, Fdep, Conn, Or_K avec Sav et Uniq (Né-3, Th-11).
5. `¬`Kdep, avec la chaîne pour témoin (Né-4) ; `¬`Cnst_i (Sc-3).
6. Montées et arrêts pour C et F : Chx avec Or_C, « une chose vise » avec Or_F, Cdep, Fdep ; ChT sous H2_s (Th-4, Né-5, Na-8).
7. Plur par `G`, H2_s, Sép ; GP_K et GP_F par H2_s et Tr ; `G`, Conn, Sav, Tr_K (Sc-3, 1.H).
8. H3_C par H2_u directe et ChV (Sc-16) ; T51 (e), incompatibilité de Cnst_i, un contingent, Pr_c et Pc dans `r`, (b), choix successifs (Sc-18).
9. Na-5, avec Acyc, et ses témoins ; Na-6, son modèle commun et son incompatibilité avec Acyc ; les modèles à parties de Na-7 et du nécessitariste pour T57 (d) et (e).
10. H3_C exercée partout, Pn_i, (c′_tot) (Th-8).
11. Reg et TP, Reg et PdT vers Uniq ; Reg_i et TP avec deux êtres nécessaires (1.C.4) ; Reg et Uniq_max lues dans une situation (Sc-19).
12. Existence de `k` (D36) vers `G`, avec un témoin par prémisse (Na-1).
13. Pers_KC, KV dans une même situation : séparations de T47, modèles de T52.
14. Clause de D18 : que T12 (e), L7 et L15 tiennent avec elle ; que `{Connaît(g, c)}` les défait sans elle (Sc-6).
15. Tableau d'épreuve de Na-3, sous M4-2 (a), puis (c), contre T22 et T23.
16. M3 : MC_v en g4, n3, n6 et n8 ; témoins des trois candidats ; extension de T19 (a).

### 8. Contrôle de symétrie de ce travail

Compte par effet, sur la colonne « Effet » (une objection peut en avoir plusieurs) :

| Effet | Pour | Contre |
|---|---|---|
| `G` | 5 : Th-2, Né-4, Na-1, Na-5, Sc-3 | 2 : Th-12, Sc-8 |
| `¬G` | 4 : Th-3, Th-4, Th-8, Na-6 | 2 : Na-9, Sc-11 |
| personnel | 9 : Th-2, Th-3, Th-4, Th-7, Th-10, Né-4, Né-5, Sc-3, Sc-16 | 5 : Th-5, Th-9, Né-1, Né-10, Sc-15 |
| non personnel | 8 : Th-4, Th-10, Né-5, Né-9, Né-12, Na-8, Sc-1, Sc-3 | 2 : Né-3, Né-6 |
| au plus un | 2 : Th-1, Th-3 | 0 |
| plusieurs | 1 : Sc-3 | 0 |

Neutres : 28. Objections qui desservent leur auteur : 14 (Th-1, Th-5, Th-6, Th-8, Th-9, Th-11, Th-12, Né-3, Né-4, Né-6, Na-1, Na-3, Na-5, Na-9).

- **Même mesure.** La mention « équivaut à sa conclusion » frappe Kdep, Cdep et Fdep comme Conn et Or_K. La mention « entraînée par `¬G` » frappe toutes les routes vers `¬G` qui emploient H2, Nht ou Uniq. La clause 4 retire T53 (b) de la ligne `G`, et T55 (e) quitte le compte de `¬G`.
- **Déséquilibre qui reste, et sa source.** Une prémisse vers GP peut ne valoir que dans `r`, une prémisse vers GI doit valoir partout ; en sens inverse, deux routes sans mot nouveau mènent à GI_C et aucune à GP_L. Le premier vient de la forme des énoncés, le second des limites de D29 et D31. Aucun des deux ne vient d'un fait sur `G`.
- **Les parts rejetées** touchent les quatre membres : théiste une, nécessitariste une, naturaliste trois, sceptique quatre.
- **Mes propres apports** : contre-modèle (b_fin), qui dessert le théiste ; Reg_i avec TP, sans camp ; `G`, Conn, Sav, Tr_K vers GP_K, qui le sert ; remarque sur les fondements, qui réduit la portée de deux routes vers « non personnel ». Tous à contrôler.

**Ce que je n'ai pas pu juger.** Les routes de la table H qui ne portent pas « méc. » reposent sur la relecture de leur auteur et sur la mienne, à la main. Le contre-modèle (b_fin) est infini : aucun script du dépôt ne l'atteint. Je n'ai pas cherché d'autre route sans mot nouveau que les deux de 1.A ; dire qu'il n'y en a pas d'autre serait refaire la faute de l'index. L'intention de l'utilisateur derrière « regrouper », « personnel » et « dessein » n'est pas connue ; les verdicts disent ce que ses mots permettent, pas ce qu'il a voulu dire.
