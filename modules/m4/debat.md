---
title: "Question de Dieu : M4, débat"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, debat, objections, verdicts]
status: draft
updated: 2026-12-24
---

# M4, débat

Premier tour sur le [brouillon](index.md) : [théiste](tour1/theiste.md), [nécessitariste](tour1/necessitariste.md), [naturaliste](tour1/naturaliste.md), [sceptique](tour1/sceptique.md), [vérificateur](tour1/verificateur.md). Suivent les verdicts provisoires du synthétiseur, puis, après les répliques et le second contrôle, ses [verdicts définitifs](#verdicts-définitifs-2026-12-23). Les corrections sont [appliquées](#corrections-d-1-à-d-31-appliquées-2026-12-23) ; le vérificateur les a recontrôlées. À la fin, les [points laissés par les certifications croisées](#certifications-croisées--points-tranchés-par-le-synthétiseur-2026-12-24), qui corrigent les types de coût de la partie 6 des verdicts définitifs.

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

## Verdicts définitifs (2026-12-23)

Après les répliques du [théiste](tour2/theiste.md), du [nécessitariste](tour2/necessitariste.md), du [naturaliste](tour2/naturaliste.md) et du [sceptique](tour2/sceptique.md), et le second contrôle du [vérificateur](tour2/verificateur.md). Cette section remplace les parties 1.L, 2, 5, 6 et 8 des verdicts provisoires. La table des routes (1.H) reste en vigueur, corrigée par D-13, D-17 et D-18. Le reste demeure comme trace, sauf les points que la table K corrige.

- **Numérotation.** K1 à K44 : contestations du second tour. **D-1 à D-31, avec un trait, sont des corrections ; D1 à D36, sans trait, restent les définitions.** D-1 à D-28 reprennent P-1 à P-28 dans le même ordre ; D-29 à D-31 sont nouvelles. Les P ne s'emploient plus.
- **Portée de mes contrôles.** J'ai relu et refait à la main chaque preuve et chaque témoin cités. **Mes preuves sont à la main ; je n'ai exécuté aucun script.** Trois sources sont distinguées : **MÉC**, contrôlé par script par le vérificateur, dans ses bornes ([annexes](../../annexes/verifications.md), « M4, premier tour », « M4, second tour ») ; **MEMBRE**, énuméré par un membre, script non versé au dépôt, donc non compté comme contrôle ; **MAIN**, preuve à la main. Ce qui n'est que MEMBRE ou MAIN et que le vérificateur n'a pas vu porte « à contrôler », avec un renvoi R*n* à la liste de la partie 7.
- **Accord.** L'accord des membres est rapporté ; il n'est employé nulle part comme motif.

**Décompte définitif : 57 objections, 35 FONDÉES, 21 PARTIELLEMENT FONDÉES, 1 REJETÉE** (Th-13). Aucun de ces verdicts n'est « à contrôler ».

**Pourquoi ce n'est plus 51 et 6.** Le provisoire employait deux mesures : il disait partielles certaines objections dont une part était rejetée, et fondées d'autres dans le même cas (Th-1, Sc-4, Sc-8, Sc-12). Le naturaliste et le sceptique ont raison sur ce point. Une seule règle est appliquée ici : **une objection est PARTIELLEMENT FONDÉE dès qu'une part de son énoncé, de sa preuve ou du type de défaut qu'elle allègue est rejetée ; un remède écarté ne compte pas.** Leurs comptes, 46 et 11, 47 et 10, ne sont pas repris : chacun applique la règle à l'énoncé et à la preuve, non au type de défaut. Poussée au type, elle retire aussi « équivoque », « pétition de principe », « glissement de quantificateur » et « circularité » là où ils ne sont pas établis. Par auteur : théiste 8, 4 et 1 ; nécessitariste 8 et 4 ; naturaliste 6 et 6 ; sceptique 13 et 7.

### 1. Ce que le second tour change

| N° | Auteur | Cible | Verdict | Pas qui décide | Suite |
|---|---|---|---|---|---|
| K1 | Naturaliste, sceptique | Décompte | RETENUE | Deux mesures dans le provisoire | Partie 2 |
| K2 | Nécessitariste | Th-5, à rejeter quant au défaut | PARTIELLE | Le §4 du cadre écrit déjà que « cause » est la relation de D4 : ni équivoque, ni oubli de « directe ». Reste établi : le brouillon ne donne pas le motif de l'écart entre D29 (directe) et D31 (intermédiaires admis) | Th-5 partielle ; D-7 |
| K3 | Théiste | Th-13, sa propre objection | RETENUE | T59 et la ligne 20 des prémisses ne lui prêtent rien de faux ; elles sont incomplètes, ce que D-20 règle | Th-13 REJETÉE |
| K4 | Nécessitariste | Th-9, Né-1 : « équivoque » | RETENUE | D32 sépare les lectures, et le mot nu n'entre dans aucune inférence. Reste : V appelle personnel ce qui varie | Partielles ; D-2 |
| K5 | Nécessitariste | Né-3 : « pétition de principe » | RETENUE | L'équivalence est établie ; le journal (l. 133) n'a adopté aucun critère de cercle | Partielle |
| K6 | Nécessitariste | Sc-13 : « glissement de quantificateur » | RETENUE | La portée est écrite en D32 ; il manque l'aveu de son effet, non un quantificateur | Partielle |
| K7 | Nécessitariste, naturaliste | Né-9, Na-12 : défaut ou ajout | RETENUE | D32 déclare sa portée : une option manque, aucun énoncé n'est faux | Partielles |
| K8 | Naturaliste | Na-7 : « prémisse superflue » | RETENUE | La clause 4 se juge route par route ; la forme « dans `r` » allège la prémisse, elle ne la rend pas superflue | Partielle |
| K9 | Naturaliste | Na-9 : « circularité » | RETENUE | Même motif que K5 ; « équivalente à sa conclusion » | Partielle |
| K10 | Naturaliste | Routes vers `¬G` dont une prémisse équivaut à `¬G` | RETENUE | Si `Γ` et `P` donnent `X` et si `X` entraîne `P`, alors `P` équivaut à `X` sous `Γ`. Dessert son auteur | Table 3.C ; R7 |
| K11 | Naturaliste | E1 équivaut à `G` sous le reste de L7 | RETENUE | `G` entraîne E1, par le même principe | Table 3.C ; R7 |
| K12 | Théiste, sceptique | Table 1.L : H3_C, F, KV, KC « aucun camp » | RETENUE, **erreur du synthétiseur** | Nht, Préc_f, Nec et Pn_i sont inscrites avec refus à a737f43 ; l'énoncé propre de l'option compte comme inscrit | Table 3.A |
| K13 | Nécessitariste, sceptique | Table 1.L : `¬`Cnst_i, `¬`Cdep, `¬`Fdep omises | RETENUE | La route de `¬`Cnst_i n'emploie que Pn_i, Pc et (b_L4) | Table 3.A |
| K14 | Vérificateur, théiste, nécessitariste, sceptique | P-1, « deux conjonctions » | RETENUE, **erreur du synthétiseur** | `G` et Cnst (T54 (c)) en sont une troisième | D-1 |
| K15 | Nécessitariste | Condition exacte pour GI_C, GI_F, GI_K | RETENUE | On change les seules extensions des mots nouveaux dans un modèle de `Θ` | D-1 ; R3 |
| K16 | Vérificateur | Coût de ChT, table H | RETENUE, **erreur du synthétiseur** (seul INVALIDE) | Sous Pn_i, un être nécessaire ne peut choisir aucun inévitable. Th-4 avait écrit le bon coût | D-13 |
| K17 | Vérificateur | Équivalences de Kdep, Cdep, Fdep | RETENUE | Pr_c doit valoir dans toute situation : `{g} / {g, c}`, `c` sans cause, `Connaît(c, c)` dans `s2` | D-11, D-15 |
| K18 | Théiste | L16 (c), condition manquante | RETENUE | Modèle 1, `Q` vraie d'une chose hors de tout domaine | D-11 ; R5 |
| K19 | Théiste | Choix successifs avec Or_Q | RETENUE | Or_Q ne donne qu'une suite par chose ; les enchaîner sans fin est un choix successif | D-11 ; R4 |
| K20 | Sceptique | (b_ens) et Or_Q suffisent, sans choix successifs | RETENUE | L'ensemble des choses d'où une suite de causes, de zéro pas ou plus, mène à une chose qui a `Q` : chacune y a une cause | D-11, D-17 ; R4 |
| K21 | Théiste, sceptique | `¬`Kdep, mention tue | RETENUE | GP_K donne `¬`Kdep, un être nécessaire n'ayant pas de cause (D2) | D-13, D-15 ; R5 |
| K22 | Sceptique | « Aucun fondement », dit d'un seul côté | RETENUE | Modèle 1, `Connaît(a, a)` : GP_K vraie, `a` ne fonde rien | D-24 ; R6 |
| K23 | Théiste, nécessitariste | « Aucune des deux routes n'atteint un fondement » | RETENUE comme limite | Vrai de (g) et (h) (MÉC), faux de (c) : `{g, w, c} / {g, w}`, `g → w` partout, `w → c` dans `r` | D-24 ; R6 |
| K24 | Vérificateur | 𝔑⁺ et GP_KC | RETENUE | 𝔑⁺ n'a pas `Connaît(g, c)` | D-9, D-13 |
| K25 | Vérificateur, naturaliste | Na-5, route ou corollaire | RETENUE | PdT et Acyc entraînent Ptc : cas de T57 (d) | D-18 |
| K26 | Vérificateur | Reg_i et PdT donnent Uniq | RETENUE | Un être nécessaire partie d'un tout en dépendrait, contre D2 | D-3 |
| K27 | Nécessitariste | H3_C et Cnst donnent `□¬G` | RETENUE | Limite 2 de D29 ; miroir de H3_F et Has | D-17 ; R2 |
| K28 | Théiste | Route vers `G` par « `k`, tout des *autres* contingents, existe » | RETENUE | `k` contingent a une cause qui n'est pas une de ses parties, donc un inévitable | D-6 ; R8 |
| K29 | Théiste, nécessitariste | P-16 contre P-12 : ChV et Cnst | RETENUE | `{g} / {g, c}`, `g → c` dans `s2` : ChV dans `r` vraie, Cnst fausse | D-16 ; R5 |
| K30 | Naturaliste | Th-3, P-12 : effet `G` omis | RETENUE | Prov dans `r` allège une route vers `G` | D-12 |
| K31 | Théiste, nécessitariste, naturaliste, sceptique | P-20, textes et inégalité | RETENUE | Une position énumérait toutes ses prémisses, l'autre non | D-20 |
| K32 | Vérificateur | Motif de la ligne C de l'épreuve | RETENUE | Argument, non dérivation ; ρ (T23) serait à remplacer sous M4-2 (b) | D-26 |
| K33 | Sceptique | Retrait de V « par Q10 » | RETENUE | Q10 borne « produire » ; sa lettre reste sauve sous V. Bon motif : D28 dit que varier n'est pas choisir | D-2 |
| K34 | Sceptique | Sc-5 : « clause contenue dans les mots » contre « clause ajoutée » | PARTIELLE | Critère applicable ; mais la l. 110 lit une clause ajoutée comme sens. C'est une option, non une obligation | M4-10 (c) |
| K35 | Sceptique | M4-10, « aucun camp » | RETENUE, **erreur du synthétiseur** | Témoins sans chaque limite, table 3.B | M4-10 ; R9 |
| K36 | Sceptique, nécessitariste | M4-8 et M4-10 | RETENUE | Même objet : la limite 1 de D31 | Partie 5, liens |
| K37 | Théiste | M4-2 (b) sert `¬G` | PARTIELLE | Le mécanisme est exact ; mais H3_C n'était pas inscrite à a737f43 : hors du sens (r) strict, à écrire « à part » | M4-2 ; R9 |
| K38 | Sceptique | Mots de l'utilisateur (l. 53, 54, 91), et « a pu la rendre caduque » | RETENUE, **erreurs du synthétiseur** | Journal relu | D-30 |
| K39 | Sceptique | Corrections suspendues à moitié | RETENUE | P-4, 5, 8, 9, 18 et 24 dépendent de décisions non nommées | chaque D |
| K40 | Nécessitariste | Source de « `G`, Conn, Sav, Tr_K » | RETENUE | [Vérificateur](tour1/verificateur.md), premier tour, l. 95, non le synthétiseur | Table H |
| K41 | Sceptique | Uc et l'observation | RETENUE | Deux noms ne font pas deux choses | D-21 |
| K42 | Vérificateur, nécessitariste, sceptique | P-8 : inévitable qui dépend | RETENUE | `{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)` : ni l'un ni l'autre mot | D-8 |
| K43 | Nécessitariste | Extension de T19 (a) | RETENUE | VALIDE (vérificateur, point 16) ; modèle infini, à la main | D-29 |
| K44 | Sceptique | Deux mesures pour une définition : M3-1 (d) et l. 110 | RETENUE | L'une classe une définition, l'autre dit la clause sans camp | M4-13 |

Décompte : 41 RETENUE, 3 PARTIELLE (K2, K34, K37), aucune REJETÉE. Ce nombre a une cause : les répliques visent surtout mes textes, et quatre erreurs reconnues sont les miennes, plus celles de K38.

### 2. Table définitive des 57 verdicts

F : FONDÉE. PF : PARTIELLEMENT FONDÉE. R : REJETÉE. « = » : verdict inchangé. Le motif du provisoire vaut là où rien n'est écrit de contraire.

| N° | Provisoire | Définitif | Ce qui change, et pourquoi ; part rejetée si PF | Correction |
|---|---|---|---|---|
| Th-1 | F | **PF** | Rejeté : « les deux phrases de l'utilisateur » ; TP est hors guillemets. La route tient (MÉC) | D-3, D-4 |
| Th-2 | F | F = | (b_ens) et Or_Q ajoutées ; pas de repli sur (b_fin) (modèle MAIN, relu VALIDE) | D-11 |
| Th-3 | F | F = | Effet `G` ajouté (K30) | D-12 |
| Th-4 | F | F = | Son coût de ChT était le bon ; le mien était faux (K16) | D-13, D-14 |
| Th-5 | F | **PF** | Rejeté : l'équivoque sur « cause » et le manque de « directe ». Tenu : motif de l'écart D29, D31 (K2) | D-7 |
| Th-6 | F | F = | KC entraîne KV dans une même situation, qui entraîne KV éclatée (MÉC) | D-9 |
| Th-7 | F | **PF** | Rejeté : l'argument tiré de D11, retiré par son auteur | D-9, D-10 |
| Th-8 | F | F = | Route MÉC ; H3_C exercée partout équivaut à `¬G` sous Pn_i et (c′_tot) | D-17 |
| Th-9 | F | **PF** | Rejeté : le type « équivoque » (K4) | D-2 |
| Th-10 | F | F = | Texte de remplacement changé (K14, K15) | D-1, D-14 |
| Th-11 | F | F = | Pr_c partout ; Or_KC ajoutée (K17) | D-15 |
| Th-12 | F | F = | E1 porte à son tour la mention « entraînée par `G` » (K11) | D-19, D-27 |
| Th-13 | F | **R** | Rejetée à la demande de son auteur, et pour le motif de K3 : aucun des deux passages n'est fautif | aucune ; D-20 pour le texte |
| Né-1 | F | **PF** | Comme Th-9 | D-2 |
| Né-2 | F | F = | Sans objet si V est retirée | D-2 |
| Né-3 | F | **PF** | Rejeté : « pétition de principe » (K5) | D-15 |
| Né-4 | F | F = | Mention ajoutée : `¬`Kdep équivaut à GP_K (K21) | D-13, D-15 |
| Né-5 | F | F = | rien | D-13, D-14 |
| Né-6 | F | F = | rien | D-14 |
| Né-7 | F | F = | Condition affaiblie : non-H3_C suffit (K29) | D-16 |
| Né-8 | F | F = | rien | D-8 |
| Né-9 | F | **PF** | Rejeté : la faute ; tenu : l'option manquante (K7) | D-9 |
| Né-10 | F | F = | Mention portée des deux côtés (K22) | D-24 |
| Né-11 | PF | PF = | La phrase rejetée est retirée par son auteur | D-25 |
| Né-12 | F | F = | (g) et (h) deviennent des cas de (c) | D-1 |
| Na-1 | PF | PF = | Rejeté : la contrainte 9, retirée par son auteur | D-6 |
| Na-2 | PF | PF = | Rejeté : l'origine observée du sens, gardée comme INTUITION | D-7, D-21 |
| Na-3 | PF | PF = | Rejeté : la ligne C comme dérivation. Sans objet sous M4-2 (a), sauf une phrase | D-26 |
| Na-4 | F | F = | rien | D-1 |
| Na-5 | F | F = | Route exacte, mais cas de T57 (d) (K25) | D-18 |
| Na-6 | F | F = | Incompatible avec Acyc, donc avec (b) | D-18 |
| Na-7 | F | **PF** | Rejeté : « prémisse superflue » (K8) | D-12, D-18 |
| Na-8 | F | F = | rien | D-14 |
| Na-9 | F | **PF** | Rejeté : « circularité » (K9) ; le constat s'étend (K10) | D-17, D-19 |
| Na-10 | F | F = | rien | D-3 |
| Na-11 | F | F = | rien | D-8 |
| Na-12 | F | **PF** | Rejeté : l'équivoque de portée ; tenu : l'ajout « dans `s` » (K7) | D-9 |
| Sc-1 | F | F = | MÉC : 735 modèles par lecture, 5 880 pour KV ; Nht et Préc_f partout | D-1 |
| Sc-2 | F | F = | Reg_i et PdT vers Uniq ajoutée (K26) | D-3, D-4 |
| Sc-3 | F | F = | rien | D-13, D-14 |
| Sc-4 | F | **PF** | Rejeté : l'énoncé que le texte de M1 exige une cause ; retiré par son auteur. Le défaut de « par hasard » tient | D-8 |
| Sc-5 | PF | PF = | Critère proposé, option de M4-10 (K34) | D-7 |
| Sc-6 | F | F = | MÉC : sans la clause, T12 (d), (e) et L15 (a) tombent | D-22 |
| Sc-7 | F | F = | rien | D-24 |
| Sc-8 | F | **PF** | Rejeté : la route de Prov sans E1 (domaines vides) | D-19 |
| Sc-9 | PF | PF = | Rejeté : « rouvre M3-8 » | D-25 |
| Sc-10 | F | **PF** | Rejeté : dans son tableau, la ligne Prov sans E1 et H3_L sans camp. Le défaut de date tient | D-25 |
| Sc-11 | F | F = | rien | D-17, D-23 |
| Sc-12 | F | **PF** | Rejeté : la route de Prov sans E1. Les mentions tiennent, étendues | D-19 |
| Sc-13 | F | **PF** | Rejeté : « glissement de quantificateur » (K6) | D-9 |
| Sc-14 | F | F = | rien | D-9, D-30 |
| Sc-15 | F | F = | rien | D-7, D-21 |
| Sc-16 | F | F = | MÉC | D-13 |
| Sc-17 | F | F = | rien | D-21 |
| Sc-18 | F | F = | MÉC pour l'incompatibilité | D-16 |
| Sc-19 | F | F = | MÉC | D-5 |
| Sc-20 | F | F = | rien | D-23 |

Seize verdicts changent : quinze de F à PF (Th-1, 5, 7, 9 ; Né-1, 3, 9 ; Na-7, 9, 12 ; Sc-4, 8, 10, 12, 13), un de F à R (Th-13). Aucun ne change parce qu'une preuve serait tombée : ils changent parce que la mesure est tenue jusqu'au type de défaut. Aucune correction n'en est perdue.

### 3. Table des camps, refaite

Sens (r) : `P` sert `X` avec `Γ`, relativement à une liste `L` d'hypothèses inscrites avec leur refus. `L` se lit au commit **a737f43** pour M4-1 à M4-9, au commit **693514f** pour M4-10 à M4-13. L'énoncé propre de l'option compte comme inscrit.

#### 3.A. À a737f43 : ce que servirait l'admission d'un énoncé de M4

| Énoncé admis | Sert | Avec | Source |
|---|---|---|---|
| Cnst | `¬G` | H2_d, un contingent | T51 (c), MÉC |
| Cnst_i | `¬G` | H2_s, un contingent | T51 (d), MÉC |
| Cnst_i | `G` | E1, Pr_c, Pc partout, (b), choix successifs | MÉC au fini ; choix, MAIN |
| Prov | `G` | E1, Pc partout, (b), choix successifs, Pn_i, **et la limite 1 de D31** | T53, MAIN ; dépend de M4-8 et M4-10 |
| Sép | `¬G` | H2_u, inscrite en M2 en toutes lettres | MÉC |
| Perm | `¬G` | PI_d, Us, HT0 | M3, n9 ; T58 (d) |
| H3_C, H3_F, H3_KV, H3_KC | `¬G` | Nht, Préc_f, partout | Contraposée du point 1, MÉC ; sous cette forme, R1 |
| H3_C, H3_KC | `¬G` | Nec, Pn_i | Contraposée de T54 (g), MÉC ; sous cette forme, R1 |
| H3_C exercée partout | `¬G` | Pn_i, (c′_tot) | MÉC (point 10) |
| `¬`Kdep, `¬`Cdep, `¬`Fdep | `G` | Pr_c et Pc partout, Pn_i | MÉC (point 5) |
| `¬`Cnst_i | `G` | Pn_i, Pc partout, (b_L4) | MÉC (point 5) |
| `¬`Perm | `G` | Pn_i, Pc partout, (b_L4) | T58 (c), MAIN |
| `¬`Uniq, `¬`Uniq_max, `¬`Idn, `¬`Mn, `¬`Reg, `¬`Cnst, `¬`ChV, `¬`ChT, `¬`H3_L, `¬`non-H3_L | `G` | rien : chacune affirme un être nécessaire | MAIN |
| « Le contingent, tout de *tous* les contingents, existe » | `G` | Pn_i, Pc partout, (b_L4) | MÉC (point 12) |
| « `k`, tout de tous les *autres* contingents, existe dans `r` » | aucun à cette date | sa route demande Ptc, non inscrite | R8 |
| H3_K ; non-H3_L ; Uniq, Uniq_max ; Kdep, Cdep, Fdep ; Has, Has_c ; Pt ; Mo, Ptc, PdT, TP, Mct ; Conn, Uc, Reg, Reg_i, Idn, Mn ; Tr, Tr∃, Or ; Sav, Chx, Ag, ChV, ChT ; Pht_i | aucun trouvé | leurs routes demandent une hypothèse non inscrite à cette date | lecture |

**H3_L n'est donc pas neutre, sauf K.** Ces routes disent qu'on ne tient pas `G` avec H3_C et ces prémisses ; elles ne disent pas que l'être nécessaire est impersonnel. Mentions obligatoires : Nht et H3_L sont entraînées par `¬G`.

#### 3.B. À 693514f : ce qui s'ajoute

| Énoncé | Sert | Avec | Source |
|---|---|---|---|
| Conn | `¬G` | Cnst_i, un contingent | MÉC |
| Mo | `G` | Ptc dans `r`, Pr_c, Pc partout, Pn_i ; ou PdT dans `r` et Acyc à la place de Ptc | T57 (d), MÉC |
| Mo | `¬G` | H2_s, Ptc, Mct ; Cnst, TP, Mct ; Cnst, PdT, un contingent ; PdT, TP, deux choses | T57 (e), MÉC |
| Ptc, PdT | les deux | lignes de Mo | MÉC |
| TP, Mct | `¬G` | lignes de Mo | MÉC |
| Kdep et H3_K ; Has et H3_F ; Pt, H3_L et Nht | `¬G` | l'une avec l'autre | T55, MÉC ou MAIN |
| Cdep et H3_C ; Fdep et H3_F | `¬G` | l'une avec l'autre ; Cdep et Fdep ne sont inscrites que par D-14 | MÉC |
| Cnst et H3_C | `¬G` | l'une avec l'autre | MAIN, R2 |
| Cnst_i, Sép, Prov, Perm, H3_L | comme en 3.A | | |
| Limite 1 de D31 | `G` | Prov, E1, Pc partout, (b), choix successifs, Pn_i | MAIN ; témoin sans elle : modèle 2, `Vise(a, a, a)` ; R9 |
| Limite 1 de D31 | `¬G` | H3_F, Nht, Préc_f | MAIN ; témoin : modèle 1, `a` hors du temps, `Vise(a, a, a)` ; R9 |
| Limite 1 de D29 | `¬G` | H3_C, Nht, Préc_f | MAIN ; témoin : modèle 1, `a` hors du temps, `Choisit(a, a)` ; R9 |
| Limites 1 et 2 de D29 | `¬G` | H3_C, Nec, Pn_i ; ou H3_C, Cnst | MAIN ; témoin sans la limite 2 : `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout ; R9 |

#### 3.C. Mentions, des deux côtés

- **« Entraînée par `¬G` »** : Uniq, Uniq_max, Uniq_f(`s`), H2_d, H2_s, H2_u, Nht, Idn, Mn, Reg, Has_c, Cnst, ChV, ChT, H3_L et non-H3_L. Pht_i ne l'est pas.
- **« Entraînée par `G` »** : E1.
- **« Équivaut à sa conclusion sous `Γ` »**, vers `G` : E1, sous les autres prémisses de L7, de la route par Prov ou de la route par Cnst_i.
- **La même**, vers `¬G` : Cnst et H2_d ensemble, sous un contingent ; H2_s, sous Cnst_i et un contingent ; H3_K sous Kdep, H3_F sous Fdep, H3_C sous Cdep ; H3_L et Nht ensemble, sous Pt ; H3_C exercée partout, sous Pn_i et (c′_tot) ; H2_u sous Sép ; H2_s sous Mo, Ptc, Mct ; Cnst sous Mo, TP, Mct, ou sous Mo, PdT et un contingent.
- **La même**, vers « personnel » : `¬`Kdep, `¬`Cdep, `¬`Fdep, sous Pr_c et Pc partout et Pn_i ; Or_K sous L7, Sav, Uniq ; Or_KC sous L7, Ag, Uniq. **Vers « non personnel »** : Kdep, Cdep, Fdep. **Vers « au plus un »** : Conn sous L7.
- **Sans cette mention, vers `¬G`** : T57 (e) ; Conn, Cnst_i et un contingent ; Mo, PdT, TP et deux choses ; T58 (d) n'est pas classée (R7).

La mention ne réfute rien. Elle dit que la prémisse demande un appui propre. E1 en a un : elle est établie avec observation. H3_L, H2, Nht et Cnst n'en ont pas dans M0 à M4 ; Or_K, Or_KC, Conn et Kdep non plus. L'écart entre `G` et `¬G` sur ce point est réel, et c'est le naturaliste qui l'écrit contre lui. Il ne supprime pas la charge de `G` : Pr_c et (b) restent sans appui.

### 4. Corrections définitives pour le formalisateur

Liste autonome. J'énonce le contenu ; le formalisateur écrit les preuves. **[Vér]** : texte de remplacement du vérificateur, repris. **Dépend** : décision qui conditionne la correction ; « d'aucune » veut dire applicable tout de suite. Statut, partout : « DÉMONTRÉ SOUS HYPOTHÈSES … » avec leurs noms ; « établi avec observation (E1) » quand E1 sert. Une ligne marquée R*n* n'entre au registre comme démontrée qu'après le passage du vérificateur ; d'ici là elle est écrite « à contrôler » ou omise.

- **D-1.** T52, T54, T59, index. **Dépend** de M4-2 (a) et, pour la dernière phrase, de M4-10 : sous (b) ou (c), écrire « si ces limites sont admises ».
  - Index : « **Aucun ensemble d'énoncés sans `Choisit`, `Connaît` ni `Vise`, s'il a un modèle, ne mène à « personnel ». Parmi les énoncés de M0 à M3, deux conjonctions au moins mènent à « non personnel » au sens du choix, l'une aussi au sens de la fin, parce que choisir et viser demandent, par définition, d'être cause (T54 (g), (h)).** » [Vér, dont « où `G` est vrai » est retiré : les extensions vides suffisent, que `G` soit vrai ou non.]
  - Après R3, ajouter : « Un tel ensemble mène à GI_C si et seulement s'il donne `G` et Cnst ; à GI_F ou GI_KV, si et seulement s'il donne `G` et « aucun être nécessaire n'est cause » ; à GI_K, jamais. L'écart vient des limites de D29 et de D31, non d'un fait sur un être nécessaire. »
  - Titre de T52 : « Les prémisses de L7, de T29 (b) et de T37 (d) ne mènent ni à « personnel », ni à « non personnel » ».
  - Conséquence de T52 : « exactement autant » devient « de même : chacun doit une prémisse que M0 à M3 ne démontrent pas ». Ajouter : « Ce résultat tient à ce que D29 à D31 n'ont pas de condition suffisante ; une définition qui en aurait une demanderait de le refaire. Il ne couvre pas des observations qui contiendraient ces mots (M4-2). »
  - T54 (g) : « `G`, Nec et Pn_i donnent GI_C ; Nec exclut tout contingent. Cas de (c). » T54 (h) : « `G`, Nht et Préc_f, ces deux dernières dans toute situation, donnent GI_C, GI_F et GI_KV, non GI_K ; l'être nécessaire n'y est cause de rien. Pour C, cas de (c). » [Vér] Témoins : partie 1.A du provisoire ; Préc_f dans `r` seul ne suffit pas : `{g} / {g, c}`.
  - T59, dernière phrase : « aucun énoncé sans mot nouveau, évalué dans 𝔑, ne les sépare ».
- **D-2.** D28, D32, D33, T47, T51, T52 (d), T54 (c), tableau. **Dépend** de M4-1 (a′).
  - D28 : « C'est une condition de `Choisit` (D29), non une lecture de « personnel » : varier n'est pas choisir. » Retirer Pers_V de D32 et V de D33. Ne pas invoquer Q10 comme motif.
  - T51 (a) : « un être nécessaire cause variable », sans « : GP_V ». T54 (c) : « aucun être nécessaire n'est cause variable, donc GI_C ». Fondre non-H3_V dans Cnst.
  - Si M4-1 garde V : témoins de T55 (e) « ; pour V, modèle 1 et 𝔑 » ; positions de T59 « `L` parmi C, K, F, KV » ; cas mêlé `{g, h, c} / {g, h}`, `g → c`.
- **D-3.** T49, D34, index. **Dépend** d'aucune ; la ligne Reg_i, de M4-12 pour son nom seulement.
  - Titre de T49 : « Routes vers au plus un être nécessaire ». Ajouter (f) : « Reg et TP donnent Uniq ; Reg et PdT aussi. Sous TP, Reg équivaut à Uniq. » Ajouter (g) : « Reg_i et PdT donnent Uniq ; Reg_i et TP ne le donnent pas : `{g, h, t}` dans toute situation, `g` et `h` parties de `t`, `g → t`, `h → t` ; `t` est inévitable et dépend, donc n'est pas nécessaire. »
  - D34 : « Trois cas, exclusifs : aucun (`¬G`), un (Un), plusieurs (Plur). Uniq réunit les deux premiers. »
  - Index : « sept routes mènent à au plus un être nécessaire (T49 (a) à (d), (f), qui en compte deux, et (g)), donc à un seul si `G` ; deux à plusieurs (T50), dont `G` est une prémisse ou une conséquence ». [Vér, avec (g)]
- **D-4.** T50, Reg, TP, prémisses ligne 18. **Dépend** de M4-12 pour ce que Reg, Reg_i ou TP disent de l'utilisateur.
  - T50 (d), « exclut TP » devient : « Reg donne Uniq_max, et non Uniq ; avec TP, elle donne Uniq (T49 (f)) ». Conséquence : « Reg et TP ne tiennent ensemble que s'il y a au plus un être nécessaire ; il n'y a alors rien à regrouper. L'utilisateur seul peut dire si l'une ou l'autre lit sa pensée. »
  - Reg : citer la l. 53 du journal selon D-30, puis : « Reg en est une lecture, sur les nécessaires de D2. Reg_i, sur les inévitables, en est une autre : s'il existe des inévitables, l'un d'eux a tous les autres pour parties. Une troisième lecture n'admet aucun tout : plusieurs êtres, appelés d'un seul nom. »
  - Provenances : « Reg : d'après une phrase de l'utilisateur, à confirmer ; TP : journal, motif du renvoi, hors des mots cités de l'utilisateur ».
- **D-5.** D34, Reg. **Dépend** de M4-5. Uniq_max(`s`) et Reg(`s`) : « n'est partie (D35), **dans `s`**, d'aucun autre être nécessaire ». T50 (d) : « Reg(`s`) donne Uniq_max(`s`) ». Uniq_max nue : dans `r`.
- **D-6.** D36. **Dépend** d'aucune.
  - « **Le contingent pris comme une chose** serait un tout dont les parties sont tous les autres contingents. Qu'il existe est une hypothèse, distincte de Mo ; qu'il soit contingent ou non ne se tire pas de sa définition. »
  - Inscrire à part, pour l'ancien sens (« tous les contingents ») : « son existence, Pn_i, Pc partout et (b_L4) donnent `G` ». Modèle commun `{k, c} / {k}`, `c` partie de `k`, `k → c`.
  - Après R8 : « Au sens corrigé, l'existence de `k` dans `r`, Ptc et Pr_c dans `r`, Pc partout, Pn_i et (b_L4) donnent `G`. » Modèle commun et six témoins : [théiste](tour2/theiste.md), partie 4, P-6.
- **D-7.** D28 à D31. **Dépend** d'aucune pour les deux premiers points.
  - En tête de « Mots nouveaux du langage » : « Ces termes n'ont que des conditions nécessaires. Rien ici ne dit ce qui suffit à choisir, connaître ou viser. »
  - D28, D29 : « cause directe (D4) » ; ce n'est pas une réparation, le §4 le dit déjà. D29 : « une variation introduite par un intermédiaire n'est pas celle du premier terme » ; D31 : « on peut viser une fin éloignée ».
  - D30 : « Exclut » devient « N'est pas impliqué par : porter un enregistrement ; être cause ».
  - Statut des limites : phrase à écrire selon M4-10.
- **D-8.** D31. **Dépend** de M4-11 (a) ; la phrase sur la limite 1, de M4-8 et M4-10. « **Par providence** : `y`, contingent, existe dans `s` et y a un dessein. **Par hasard** : `y`, contingent, existe dans `s` et n'y a aucun dessein, ce qui ne dit pas qu'il est sans cause. Un inévitable qui dépend d'une autre chose n'est ni par providence ni par hasard : les deux mots ne parlent que des contingents [Vér] ; on en dit « avec dessein » ou « sans dessein ». Si la limite 1 est admise, un être nécessaire est sans dessein, ce qui n'est pas une thèse sur lui ; Prov entraîne Pr_c, à portée égale ; et tout contingent sans cause est sans dessein. »
- **D-9.** D32, index, T53. **Dépend** : KV dans une même situation et KC, de M4-1 ; noms des portées, de M4-3 ; le reste, d'aucune.
  - Ajouter « Pers_L dans `s` ». « Par nature » devient « **exercée partout** », sans renvoi à D11. Ajouter : « « au moins une fois » allège GP_L et charge GI_L ; « exercée partout » fait l'inverse ».
  - Pers_KV : « dans une même situation, il connaît, et il choisit ou vise ». Pers_KC : « il choisit une chose qu'il y connaît ». KC entraîne KV ainsi écrite, qui entraîne KV éclatée ; les réciproques sont fausses. Témoin de GP_KC : 𝔑⁺ avec `Connaît(g, c)` de plus.
  - Citer Q10 et D1 selon D-30 ; dire que les lire F, C et K est du formalisateur. T53 : « les quatre routes (a) à (d) donnent leur conclusion dans `r` ».
- **D-10.** T56. **Dépend** de M4-3 pour le mot du titre. Titre : « Le prix du choix exercé partout ». Conséquence : « le fondement choisit un effet au moins dans chaque situation, et ne peut pas ne rien produire ». « **Coûte au** théiste qui tient à la fois que le fondement choisit dans toute situation et qu'il aurait pu être seul ; non à qui tient que pouvoir choisir est de sa nature. »
- **D-11.** L16. **Dépend** d'aucune.
  - (a) : « si, dans `r`, toute chose qui a `Q` et qui a une cause est reliée par une suite finie de causes, d'un pas au moins, à une chose qui a `Q` (Or_Q), alors, avec (b) et les choix successifs, … ». « Tr_Q entraîne Tr∃_Q, qui entraîne Or_Q ; aucune réciproque. Avec Or_Q ou Tr∃_Q, (b_fin) ne remplace pas (b) : `{p, q0, q1, …} / {p}`, `p → qn`, `q(n+1) → qn`, chaque `qn` ayant `Q`, `p` non. Il faut alors Tr_Q. » Après R4 : « (b_ens) remplace (b) et les choix successifs avec Or_Q. »
  - (c) : « `Q` n'étant vraie, dans une situation, que de choses qui y existent. Sous Pn_i, et sous Pr_c et Pc valant toutes deux dans toute situation, « dans toute situation, ce qui a `Q` a une cause » équivaut à « aucun être nécessaire n'a `Q` dans aucune situation ». Le premier entraîne le second sans prémisse. » [Vér, première phrase ajoutée]
  - « (b) est plus courte que (a) parce qu'elle pose un universel sur `Q` ; le nombre de prémisses ne mesure pas la charge. »
- **D-12.** Conn, Uc, PdT, Ptc, ChV, H2_d, Tr, Or, Prov. **Dépend** d'aucune. Écrire les formes « dans `r` » et les employer en T49, T53 et T57. T54 : « ici la prémisse doit valoir dans toute situation », pour Kdep, Cdep, Fdep comme pour Cnst. T48 garde la forme partout. Effet à noter : Prov dans `r` allège aussi la route vers `G`.
- **D-13.** T50, T53. **Dépend** de M4-1 (a′) pour KC ; de M4-9 (a) pour inscrire sans admettre Or_K, Or_F, Or_C, Or_KC, Chx, Ag, ChT et « une chose vise dans `r` », chacune avec son refus.
  - Ajouter les routes GP_L de la table H du provisoire. Corrections à cette table : « `G`, Conn, Sav, Tr_K » a pour source le vérificateur (premier tour, l. 95) ; coût de ChT : « avec Pn_i, ChT exclut qu'un être nécessaire soit cause d'un inévitable ; avec Pc partout et (b_L4) de plus, tout inévitable est nécessaire » [Vér] ; mention « ChT est vraie si `¬G` ».
  - Route par `¬`Kdep : « `¬`Kdep équivaut à GP_K sous Pr_c et Pc partout et Pn_i ; de même `¬`Cdep et GP_C, `¬`Fdep et GP_F. Celui qui connaît peut n'être cause de rien. »
  - Route KC : « Ag, Or_KC, (b), choix successifs, Pr_c, Pc partout, Pn_i ; aucun repli sur (b_fin). Pour `G` seule, Ag et Or_KC sont superflues. »
  - « Sous H2_s, le modèle de T51 (b) laisse `g` sans choix » devient « sous H2_s, ChV ne suffit pas ; ChT suffit ». « Il y faut Uniq » devient : « Les routes (a) à (d) ne donnent que GP_L ; Uniq y suffit pour passer à H3_L. Avec H2_u directe à la place de H2_d, (a) donne H3_C, sans Uniq. »
  - T50 : ajouter « `G`, H2_s et Sép donnent Plur », miroir de T49 (b).
- **D-14.** T54, Has, Has_c, Kdep. **Dépend** de M4-9 (a). Inscrire **Cdep** et **Fdep** : « dans toute situation, ce qui choisit (ce qui vise) une chose a une cause ». Refus : « si tu la nies, une chose choisit (vise) sans rien devoir à une autre ; sous Pr_c et Pc partout et Pn_i, c'est affirmer un être nécessaire qui choisit (vise) ». T54 (e), (f) : `G` et Cdep donnent GI_C ; `G` et Fdep donnent GI_F. Has reste citée comme plus forte. Has_c : « donne : aucun être nécessaire ne vise en produisant un contingent ; ne donne pas GI_F : `{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)` ». Ajouter : « Kdep, Cdep, Fdep, Pt, Cnst et Has sont, comme les prémisses de T53, des énoncés que rien n'appuie dans M0 à M3 ».
- **D-15.** T49, T53, T54, tableau. **Dépend** d'aucune. Porter les mentions de 3.C, avec le principe : « Si `Γ` et `P` donnent `X` et si `X` entraîne `P`, alors `P` équivaut à `X` sous `Γ`. La mention ne réfute rien ; elle dit que `P` demande un appui propre. » Pour l'arrêt : « Kdep équivaut à non-H3_K sous Pr_c et Pc dans toute situation et Pn_i ; à GI_K si l'on ajoute de quoi avoir `G`, par exemple E1, (b) et les choix successifs. De même Cdep, Fdep. » Pour la montée : « sous L7, Conn dans `r` équivaut à Uniq ; avec Sav et Uniq, Or_K équivaut à « l'être nécessaire connaît une chose dans `r` » ; avec Ag et Uniq, Or_KC équivaut à « l'être nécessaire choisit dans `r` une chose qu'il y connaît » (R5) ».
- **D-16.** Cnst, ChV, T51, index. **Dépend** d'aucune. Miroir de T53 (a) : « Cdep donne GI_C (T54 (e)) ». Refus de ChV : « Cnst l'entraîne ; sous non-H3_C, ChV dans toute situation équivaut à Cnst ». Index : « par intermédiaires, on n'en tire qu'un inévitable cause variable ». T51 (e) : « Cnst_i, un contingent, Pr_c et Pc dans `r`, (b) et les choix successifs sont incompatibles ».
- **D-17.** T55, index. **Dépend** de M4-10 pour les routes par une limite : sous (b) ou (c), nommer la limite dans leur statut.
  - (a) : « avec Or_K, (b) et les choix successifs ; ou, avec (b_fin), Tr_K ; ou, après R4, Or_K et (b_ens) ». (e) : « et réciproquement (T46 (a)) : c'est `¬G` récrite ; n'est pas comptée parmi les routes ».
  - Ajouter, vers `□¬G` : H3_C exercée partout, Pn_i et (c′_tot) ; H3_C et Cdep ; H3_F et Fdep ; H3_C, H3_F, H3_KV ou H3_KC avec Nht et Préc_f (R1) ; H3_C ou H3_KC avec Nec et Pn_i (R1) ; H3_C et Cnst (R2), modèle commun : modèle 2 ; témoins : modèle 1, puis 𝔑 avec `Choisit(g, c)`. Mention : H3_L et Nht sont entraînées par `¬G`.
  - Index : accorder le compte.
- **D-18.** T57. **Dépend** de M4-6 : si une chose seule n'est pas un monde-chose, les modèles à parties deviennent nécessaires ; dans l'autre cas ils sont préférables.
  - Écrire Ptc et PdT dans `r`. Modèles : « `{m, a} / {m}`, `a` partie de `m`, `m → a`, pour (d) et pour le témoin de (e) sans Mct ; ou, pour (d) seule, `{m, a} / {m, a}`, `a` partie de `m`, sans cause » [Vér].
  - (d), ajouter : « Corollaire : Mo, PdT dans `r`, Acyc, Pr_c, Pc partout et Pn_i donnent `G`, parce que PdT et Acyc entraînent Ptc dans `r`. » Ce n'est pas une route de plus.
  - (e), ajouter : « H2_s, Mo, Ptc, Mct ; Cnst, Mo, TP, Mct ; Cnst, Mo, PdT, un contingent ; Mo, PdT, TP, deux choses au moins, incompatible avec Acyc, donc avec (b) ». Garder : « sous Pc et Acyc, ses prémisses affirment un contingent sans cause ».
- **D-19.** Tableau des camps, T59. **Dépend** d'aucune ; la ligne des limites, de M4-10. Remplacer le tableau par 3.A, 3.B et 3.C, chacun avec sa date. « Retirer T53 (b) de la ligne `G`, Tr_K y étant superflue ; T55 (b) reste à la ligne `¬G`. » Prov : « E1, Pc partout, (b), choix successifs, Pn_i, et la limite 1 de D31 ». Écrire une fois, pour les deux camps : « nier un énoncé que `¬G` rend vrai à vide affirme `G` ».
- **D-20.** T59, positions ; prémisses, lignes 19 à 21. **Dépend** d'aucune ; textes demandés par chaque tenant.
  - Théiste : « `G`, Uniq, H2_s, H3_KC ; il doit les prémisses de L7, (b) et choix successifs compris, sans repli sur (b_fin) pour H3_KC, Conn dans `r`, Ag et Or_KC ; Or_KC équivaut à sa conclusion sous les autres, Conn à Uniq ».
  - Nécessitariste : « `G` ; tout contingent est relié à un être nécessaire ; non-H3_C, non-H3_K, non-H3_F, **posées**. Il doit les prémisses de L7 et ces trois thèses ; Kdep, Cdep, Fdep en sont une autre écriture sous Pr_c et Pc partout et Pn_i. »
  - Naturaliste : « tient `¬G` comme hypothèse, non comme un résultat. Par elle, H3_L et non-H3_L sont vraies à vide, GP_L et GI_L fausses. Sans elle, il ne pose ni l'une ni l'autre. »
  - Sceptique : inchangé.
- **D-21.** Refus de Has, Pt, Uc, PdT, Sav, Prov, Idn, Mn, Reg. **Dépend** d'aucune ; Sav, de la réponse de l'utilisateur sur son propre acte.
  - Retirer « expérience commune », « pas d'exemple connu », « récits ordinaires », « cas ordinaire », ou écrire « INTUITION, sans observation admise ». De même pour l'origine observée du sens de `Choisit` : INTUITION du naturaliste.
  - Uc : « se réfute, sous réserve, par l'observation de deux causes directes d'une même chose et de ce qu'elles sont deux ».
  - Sav : « coût épistémique : aucun acte de celui qui examine n'est un cas de `Connaît` ; que savoir un énoncé en soit un, D30 ne le dit pas ». Prov : « ajoute une visée à une cause au moins, directe ou par intermédiaires, de chaque contingent » [Vér]. Idn, Mn, Reg : « Les nier, c'est affirmer `G`, et plus d'un être nécessaire. »
- **D-22.** L15, préambule des définitions, T52 (b), D18, §1. **Dépend** de M4-2. Sous (a) : « aucun énoncé en `Choisit`, `Connaît`, `Vise` ou `Partie` n'entre dans une base, ni dans une observation ». La clause suffit pour les quatre mots (MÉC). Sans elle, écrire que T12 (d), (e) et L15 (a) tombent. D18 et le §1 sont des textes admis : l'utilisateur ratifie. Retirer « Comme `Avant` (D23) ». Ajouter `Partie` en T52 (b). Conséquence de L15 : la contrainte 9 vaut aussi pour H3_L, non-H3_L, GP_L, GI_L.
- **D-23.** T46, T48, T49 (c), T57, T58 (b). **Dépend** d'aucune.
  - T48, troisième témoin : `{g, h, c} / {g, h, d}`, `g → c` et `h → c` dans `r`, `g → d` et `h → d` dans `s2`.
  - T46 : « Qui affirme `G` et l'une des deux en doit la charge ; `G` seule n'oblige à aucune. Qui nie `G` peut accorder H3_L ou non-H3_L sans autre coût que celui de `¬G`. »
  - T49 (c) : « où « propriété » est un prédicat dont le modèle donne l'extension ; l'identité à une chose nommée n'en est pas une. Sinon Idn est vraie d'office et Mn équivaut à Uniq. » D11 n'est pas modifiée.
  - T57 : « (d) **coûte au** naturaliste qui accorderait Mo, Ptc dans `r`, Pr_c, Pc partout et Pn_i ; il n'en accorde aucune ».
- **D-24.** T53, T54, D34. **Dépend** de M4-5 pour Uniq_f ; les titres, d'aucune. Titres : « Routes vers un être nécessaire personnel » ; « Routes vers « aucun être nécessaire n'est personnel » ». D34 : « **Uniq_f(`s`)** : au plus un fondement dans `s`. Uniq l'entraîne ; la réciproque est fausse (`{g, h, c} / {g, h}`, `g → c`) ; Uniq_f dépend de `s`. » Ajouter, des deux côtés : « GP_L et GI_L ne disent pas que l'être nécessaire fonde quoi que ce soit : modèle 1, avec ou sans `Connaît(a, a)`. T54 (g) et (h) excluent même qu'il soit un fondement ; T54 (c) non : `{g, w, c} / {g, w}` (R6). » Index : dire laquelle répond à la question du sommaire.
- **D-25.** Hypothèses, `L` et « conduit à ». **Dépend** de M4-7 pour le mot ; les mentions, d'aucune.
  - « Pour M4-1 à M4-9, `L` se lit au commit a737f43, l'énoncé propre de chaque option comptant comme inscrit ; pour les décisions ouvertes au débat, au commit 693514f. Le tableau dit sa date. »
  - Sous (c) : « route démontrée vers `X` », `X` parmi Uniq, Uniq_max, Plur, GP_L, GI_L, sans prémisse superflue. Mentions : « entraînée par `X` » ; « équivalente à `X` sous `Γ` » (principe de D-15) ; « `X` vraie si `¬G` » ; « conclusion récrite ».
- **D-26.** D32. **Dépend** de M4-2.
  - Sous (a) : « **Aucune lecture, C, K, F, KV ou KC, n'est établie ni réfutée par des observations, pour une chose qui existe : l'extension vide et l'extension pleine, au besoin avec un effet ou une situation de plus, gardent toute observation. Il en va de même de H3_L, non-H3_L, GP_L et GI_L. La charge est égale.** » (R10)
  - Sous (c), et comme note sous (a) : le tableau de Na-3, avec, pour C : « argument : la limite 2 parle d'une autre situation, ce qu'aucun enregistrement de `r` ne contient ; `Choisit` n'est donc pas pris pour un prédicat d'observation. S'il l'était, un cas observé établirait Pers_C, et ρ (T23) serait à remplacer. » [Vér]
- **D-27.** Prémisses, index. **Dépend** d'aucune. Acyc : « employée en M4 par le corollaire de T57 (d) ». E1 : « employée par la route de Prov vers `G`, par celle de Cnst_i, et là où `G` est remplacé par les prémisses de L7 ; entraînée par `G` ». Lignes 19 à 21 : D-20. Index, « Débat » : deux tours faits.
- **D-28.** `modules/m3/`. **Dépend** d'aucune.
  - Hypothèses, MC_v : « **Signalée, sert `G`** par « MC_d ou MC_v » (g1) et, à la place de MC_c2, avec les prémisses de g4 ; **et `¬G`**, de même, avec celles de n3, n6 ou n8, au sens (2). Vraie à vide si un temps existe et que rien n'y est présent. » [Vér] Ajouter sa ligne au tableau.
  - T45, statut : « celle de (b) » devient « celle de (d) ». Inscrire les candidats 1 et 2 en T44, le 3 en T45. T44 : « HT0, Préc et Pc donnent Préc_f ; sous Pc, n12 est un cas de n5 ».
- **D-29.** Fiche du nécessitariste, l. 83, et T19 en M2. **Dépend** d'aucune. Porter l'extension de T19 (a), sans les choix successifs : énoncé et preuve dans [sa réplique](tour2/necessitariste.md), partie 6. Statut : « VALIDE au second contrôle ; quatre pas et 353 relations finies contrôlés par script ; le modèle infini, à la main ».
- **D-30.** Tous fichiers de M4 : mots de l'utilisateur. **Dépend** d'aucune. Toute citation est entière, avec sa ligne ; ce qui est hors guillemets au journal est dit tel ; aucune supposition sur son intention. Textes à employer :
  - l. 27 : « Personnel et bon se démontrent plus tard, avec d'autres axiomes ; on se concentre sur nécessaire, dont la caractéristique intrinsèque est d'être, d'être sa propre causalité » ;
  - l. 53 : « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu » ; hors guillemets : « regroupement transmis à M4, car un tout dépend de ses parties » ;
  - l. 54 : « J'ai l'intuition que le nécessaire par un autre n'est plus si nécessaire » ;
  - l. 91 : « une définition fixe un mot ; tout énoncé qui peut être faux et qu'on admet sans preuve est un axiome » ; hors guillemets : « elle vaut aussi pour la factivité de l'effet et la règle d'admission des observations » ;
  - l. 140 : « le pourquoi c'est le dessein, pas la raison » ; hors guillemets : « providence ou hasard (sans intention, ce qui ne veut pas dire sans cause) » ;
  - l. 65 et l. 110 : hors guillemets, donc jamais « l'utilisateur dit ».
- **D-31.** D29 à D31 et D35, seulement si M4-10 (b), (c) ou (d). Inscrire chaque limite qui sort de la définition comme hypothèse nommée, avec son refus et ses camps de 3.B, et la nommer dans le statut de T51 à T57. Sous (a), rien à inscrire, mais dire les deux camps sous l'option.

Applicables sans attendre une décision : D-3, D-6, D-7 (deux premiers points), D-11, D-12, D-15, D-16, D-19 (sauf les limites), D-20, D-21, D-23, D-27 à D-30.

### 5. Décisions à arbitrer

**Je ne tranche pas.** L'arbitrage provisoire revient à l'orchestrateur, selon sa règle ; les mots de l'utilisateur passent avant la neutralité. « Aucun camp » veut dire : aucune route trouvée au sens (r), à la date dite. **« À part »** signale un effet que le sens (r) ne compte pas, parce qu'une hypothèse n'était pas inscrite à cette date. Les positions des membres sont données à titre d'information ; **leur accord n'est pas un motif d'arbitrage.**

**Liens.**

- **M4-8 et M4-10 ont le même objet pour la limite 1 de D31.** M4-8 (a) l'admet comme sens, M4-8 (a″) comme hypothèse. Trancher l'une tranche l'autre sur ce point. Le camp paraît différer parce que `L` se lit à deux dates : Prov n'est pas inscrite à a737f43, elle l'est à 693514f. À trancher ensemble.
- **M4-2 (b) dépend de M4-10** : son effet passe par la limite 1 de D29.
- **M4-10 (b) ou (c) entraîne D-31, et rouvre le compte de M4-9** : les limites sorties des définitions deviennent des hypothèses à inscrire sans les admettre.
- **M4-1 et M4-3** commandent D-9. **M4-11** reçoit sa phrase « si la limite 1 est admise » de M4-8 et M4-10.
- **M4-5, M4-6 et M4-12** se touchent par Reg, TP et PdT : mettre TP dans la définition du monde-chose (M4-6 (b)) revient à l'attribuer au regroupement (M4-12).
- **M4-13** règle la mesure par laquelle M4-8 et M4-10 se lisent.

#### M4-1. Sens de « personnel »

| Option | Camp (a737f43) | Route ou motif |
|---|---|---|
| (a) lectures séparées, V comprise | aucun | L15. À part : V donne « personnel » à qui a `G`, H2_d et un contingent |
| (a′) séparées, sans V, KV dans une même situation, KC ajoutée | aucun | L15. À part : KC charge le théiste, KV est la plus facile à nier |
| (b) KV seule ; (c) une seule autre ; (d) un autre sens | aucun pour (b) et (c) ; (d) à juger | Choisir le sens n'est pas admettre H3_L. Admise, H3_C, F, KV ou KC sert `¬G` (3.A) ; H3_K, aucun camp trouvé |

Mots de l'utilisateur : l. 27, entière en D-30. Ils disent que « personnel » se démontre plus tard, avec d'autres axiomes ; ils ne donnent aucun sens. Hors guillemets, l. 65 : « intention, volonté, connaissance » ; elle borne « produire ». Rien sur la variation, ni sur « et » ou « ou ». **À lui seul** : le sens du mot. Membres : (a′) chez les quatre.

#### M4-2. Les mots nouveaux dans les bases et les observations

| Option | Camp (a737f43) | Route ou motif |
|---|---|---|
| (a) ni l'un ni l'autre, avec la clause de D-22 | aucun | L15 et T12 (d), (e) gardés, MÉC. Coût : aucune lecture ne s'éprouve par observation |
| (b) les deux | aucun au sens strict. **À part : `¬G`** | `{Choisit(g, c)}` serait une base de `E(g)` par la limite 1 de D29 ; H3_C, F ou KC donnerait alors une raison à tout être nécessaire, donc `□¬G`. Pas K : on peut se connaître soi-même. H3_C n'était pas inscrite à cette date, et l'effet suppose M4-10 (a) (R9). Défait aussi T12 (d), (e) |
| (c) observations seulement | aucun | Une observation de `Connaît` donnerait Sav ; un cas observé de `Choisit` réfuterait « Nec et Pn_i » ; ρ de T23 à remplacer. Aucun critère d'enregistrement n'a été fourni |

Mots de l'utilisateur : aucun. La l. 104 (hors guillemets) admet « une propriété dont le modèle stipule l'extension » ; prise à la lettre, elle laisserait entrer les mots nouveaux. **À lui seul** : ratifier la clause, qui complète deux textes admis. Membres : (a) avec clause chez les quatre ; le naturaliste a retiré (c), faute de critère.

#### M4-3. Portée de Pers_L

| Option | Camp (a737f43) | Route ou motif |
|---|---|---|
| (a) au moins une fois | aucun | Allège GP, charge GI |
| (b) exercée partout | aucun au sens strict. **À part : `¬G`** | avec H3_C, Pn_i et (c′_tot) (MÉC) |
| (c) dans `s` | aucun | Donne la conclusion des routes de T53 dans `r` |

H3_C avec Nht et Préc_f sert `¬G` sous (a) comme sous (b). Mots de l'utilisateur : aucun. Membres : (a), les trois portées étant nommées, chez les quatre.

#### M4-4. H3 : « si `G`, alors » ou « il existe »

(a) tout être nécessaire est personnel, vraie à vide si `¬G` : aucun camp comme forme. (b) `G` contenue dans H3 : **sert `G`**, par son propre énoncé. Mots de l'utilisateur, l. 27 : « Personnel et bon se démontrent plus tard, avec d'autres axiomes ; on se concentre sur nécessaire, dont la caractéristique intrinsèque est d'être, d'être sa propre causalité » : une thèse qui vient après `G`. Le plus proche : (a). Ils ne disent rien de la forme logique. Membres : (a) chez les quatre.

#### M4-5. Unicité, et le mot nu « unique »

| Option | Camp (a737f43) | Motif |
|---|---|---|
| (a) Uniq seule ; (b) Uniq_max seule ; (c) formes séparées et nommées, avec Un et Uniq_f | aucun | Uniq et Uniq_max sont entraînées par `¬G` |
| Mot nu : (i) Un | aucun comme mot. À part : l'affirmer, c'est affirmer `G` | Un contient `G` |
| Mot nu : (ii) Uniq ; (iii) banni de toute inférence | aucun | (ii) le rend vrai quand il n'y en a aucun |

Mots de l'utilisateur : **aucun sur ce point.** Le provisoire tirait « penche vers Un » de la l. 53 ; c'est retiré. La phrase, entière en D-30, parle de regrouper, non de compter ; elle relève de M4-12. La règle 4 est muette ici. Membres : (c) chez les quatre ; mot nu : Un pour le théiste et le nécessitariste, hors de toute inférence ou interdit pour le naturaliste et le sceptique.

#### M4-6. Monde-chose

| Option | Camp (a737f43) | Route ou motif |
|---|---|---|
| (a) la définition ne pose et n'exclut aucune cause | aucun | |
| (b) TP dans la définition | aucun au sens strict. **À part : `¬G`** | Cnst, Mo, Mct ; ou Mo, PdT, deux choses |
| (c) PdT dans la définition | aucun au sens strict. **À part : les deux** | `¬G` : Cnst, Mo, un contingent. `G` : Mo, Acyc, Pr_c, Pc partout, Pn_i |
| Une chose seule est un monde-chose : oui, à vide, ou non | aucun | sans enjeu si D-18 est appliquée |

Mots de l'utilisateur : aucun ; « un tout dépend de ses parties » est hors guillemets (l. 53). Membres : (a) chez les quatre ; chose seule : non pour le théiste, oui à vide pour le nécessitariste et le naturaliste, sans enjeu pour le sceptique.

#### M4-7. « Conduit à »

(a) garder le mot avec les mentions de D-25 ; (b) étendre « sert » à d'autres conclusions, ce qui rouvre M3-8 ; (c) « route démontrée vers », sans mot nouveau. Aucun camp pour les trois. (c) demande le moins de corrections. Mots de l'utilisateur : aucun, c'est un mot du formalisateur. Membres : (c) chez les quatre, avec les mentions ; le théiste et le nécessitariste ont retiré (a).

#### M4-8. Un dessein exige-t-il quelqu'un qui vise, et qui soit cause ?

| Option | Camp (a737f43) | Route ou motif |
|---|---|---|
| (a) oui, dans la définition | aucun au sens strict. **À part : `G`** avec Prov ; **`¬G`** avec H3_F, Nht, Préc_f | Prov entraîne Pr_c, puis L7. Ni Prov ni H3_F n'étaient inscrites à cette date. À 693514f, c'est M4-10 (a) |
| (a″) oui, comme hypothèse à part | aucun pour l'option, qui n'admet rien | L'hypothèse porte les deux camps de 3.B |
| (b) non | aucun | Prov ne donne plus Pr_c, ni `G` |

Mots de l'utilisateur, l. 140 : « le pourquoi c'est le dessein, pas la raison ». Ils distinguent dessein et raison ; ils ne disent pas si un dessein peut n'être celui de personne, ni si celui qui vise est cause. Membres : (a) chez le théiste, qui la limite à la cause, le nécessitariste et le naturaliste ; (a″) chez le sceptique.

#### M4-9. Admettre une hypothèse de M4

(a) aucune, toutes inscrites avec refus, et avec elles Or_K, Or_F, Or_C, Or_KC, Chx, Ag, ChT, Cdep, Fdep, Tr_C, Reg_i, « une chose vise dans `r` », l'existence de `k` aux deux sens de D-6 : **aucun camp**. (b) en admettre une : **camp selon 3.A**. Mots de l'utilisateur : l. 27, « avec d'autres axiomes », sans en nommer ; et l. 46 : « Les prémisses doivent être la sortie d'un axiome, pas venir de moi ». **À lui seul** : tout axiome. Membres : (a) chez les quatre.

#### M4-10. Statut des limites de D29 à D31 et D35

| Option | Camp (693514f) | Route |
|---|---|---|
| (a) toutes, partie du sens du mot | **les deux** | `G` : limite 1 de D31, avec Prov, E1, Pc partout, (b), choix successifs, Pn_i. `¬G` : limite 1 de D31, avec H3_F, Nht, Préc_f ; limite 1 de D29, avec H3_C, Nht, Préc_f ; limites 1 et 2 de D29, avec H3_C et Cnst, ou H3_C, Nec et Pn_i |
| (b) toutes, hypothèses à part | aucun pour l'option | Chaque limite inscrite porte alors ses camps. Allonge les statuts de T51 à T57, des deux côtés |
| (c) limite par limite : sens si la clause est dans les mots, hypothèse si elle parle de ce qui existe ou produit | aucun trouvé | Selon le sceptique : hypothèses, les limites 1 et 2 de D29, 1 de D30, 1 de D31, 1 de D35 ; sens, la première moitié de la limite 2 de D35 ; suspendue, la transitivité |
| (d) la cause dans la définition, l'existence de la cause en hypothèse (cas de Pc) | **les deux** | Mêmes routes que (a), les limites 1 y restant |

Correction du provisoire : « aucun camp » était faux pour (a). Les textes sont de sens contraire. L. 91, entière en D-30, est de l'utilisateur ; ce qui la suit, hors guillemets, l'applique à la factivité de l'effet, une limite de même forme. L. 110, hors guillemets, dit l'irréflexivité de la cause « partie du sens de D4 ». Les mots entre guillemets sont pour (b) ou (c) ; le précédent est pour (a). **À lui seul** : dire si « choisir » et « viser » contiennent, dans leur sens, « produire ». Membres : (d) théiste ; (a) nécessitariste, pourvu que la limite soit nommée dans les statuts ; (a) naturaliste, pourvu qu'on dise qu'elles ne suffisent pas ; (c) sceptique.

#### M4-11. « Providence », « hasard »

(a) des seuls contingents ; (b) de ce qui a une cause ; (c) de toute chose, avec avertissement. **Aucun camp** (693514f) : Prov garde le même énoncé et la même route dans les trois. À part : (c) attache un mot chargé à tout être nécessaire, si la limite 1 est admise ; (b) laisse un contingent sans cause sans aucun des deux mots. Mots de l'utilisateur : la l. 140 ne contient sur le hasard qu'un texte hors guillemets, « sans intention, ce qui ne veut pas dire sans cause ». Il dit que le hasard n'exclut pas une cause ; il n'en exige pas. Le plus proche : (a). Membres : (a) chez les quatre ; le sceptique a retiré (b).

#### M4-12. « On peut les regrouper en un seul être appelé Dieu »

| Option | Camp (693514f) | Route ou motif |
|---|---|---|
| (a) Reg, sur les êtres nécessaires | aucun trouvé | Reg est entraînée par `¬G`. Avec TP ou PdT : Uniq |
| (b) Reg_i, sur les inévitables | aucun trouvé | Avec PdT : Uniq. Avec TP : un tout qui dépend, donc pas nécessaire au sens de D2 |
| (c) façon de parler : plusieurs êtres, un seul nom | aucun | Ne demande aucun tout |
| De plus : reprendre « un tout dépend de ses parties » (TP) | **`¬G`** | Cnst, Mo, Mct ; ou Mo, PdT, deux choses (MÉC) |

Mots de l'utilisateur, en entier. L. 53 : « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu ». L. 54 : « J'ai l'intuition que le nécessaire par un autre n'est plus si nécessaire ». La première admet des êtres « nécessaires » qui dépendent : le cadre les appelle aujourd'hui inévitables, et réserve « nécessaire » à l'être par soi. « Appelé » laisse ouverte (c). **Le provisoire ajoutait que la seconde phrase « a pu » rendre la première caduque : c'était une supposition sur son intention, elle est supprimée.** Le journal ne dit pas qu'il a retiré la première. **À lui seul** : ce que « regrouper » veut dire, et s'il tient encore cette phrase. Membres : le théiste penche vers (b) ; le nécessitariste et le naturaliste n'en prennent aucune ; le sceptique demande de ne pas trancher.

#### M4-13, nouvelle. Une définition peut-elle servir un camp ?

Question de méthode, posée par le sceptique. (a) Une option de définition se classe tant qu'elle est à décider : mesure de M3-1, où l'option (d), un temps tiré de la cause, est dite servir `G`. (b) Une clause qui fait partie du sens ne se classe pas : lettre de la l. 110. Le texte de M3-8 met « les définitions **admises** » au fond, qui ne se classe pas : lu à la lettre, il accorde les deux, avant et après l'admission. C'est la mesure que j'ai suivie dans les tables ci-dessus ; sous (b), M4-10 (a) et (d) et M4-8 (a) seraient dites « aucun camp », avec les mêmes routes. Camp de M4-13 : aucun, elle ne pose aucun énoncé sur les choses. Mots de l'utilisateur : aucun. Membres : seul le sceptique se prononce ; il demande une mesure unique, sans choisir.

**Ce qui revient à l'utilisateur seul** : le sens de « personnel » (M4-1) et de « regrouper » (M4-12) ; si choisir et viser contiennent « produire » (M4-8, M4-10) ; la clause à D18 et au §1 (M4-2) ; tout axiome (M4-9) ; et son propre acte, quand il examine : est-ce un cas de `Connaît` au sens de D30 ?

### 6. Position finale de chaque membre

Coûts : L, contradiction logique ; M, métaphysique ou É, épistémique ; X, existentiel. Aucune des positions n'encourt de coût L démontré.

**Théiste. Assume une route entière.** Thèses : `G`, Uniq, H2_s, H3_KC.

| Prémisse | Donne | Coût |
|---|---|---|
| E1 | point de départ | établie avec observation |
| Pr_c, partout | `G`, KC | M, sans motif démontré |
| (b), sans repli sur (b_fin) | `G`, KC | M |
| Choix successifs | `G`, KC | É ; évitables par (b_ens), si R4 passe |
| Pc partout, Pn_i | `G`, KC | É |
| Ag (une chose qui existe choisit ce qu'elle connaît) | KC | É ; avec Pn_i, entraîne un contingent dans `r` |
| **Or_KC** | GP_KC | **M, le plus lourd** ; équivaut à sa conclusion sous les autres et Uniq |
| Conn dans `r` | Uniq, donc H3_KC | M ; équivaut à Uniq sous L7 |

Modèle commun : 𝔑 avec `Choisit(g, c)` et `Connaît(g, c)`. Nie Kdep, Cdep, Cnst, Nec, Sép (M). Écarte Mo, Pt, Préc_f, Has ; suspend Nht, TP, F, Prov (É). Son exposition propre : H3_KC sert `¬G` avec Nht et Préc_f, ou Nec et Pn_i. Il doit donc refuser une prémisse de chaque groupe : il écarte Préc_f et nie Nec.

**Nécessitariste. Assume une route vers `G`, aucune vers « non personnel ».** Thèses : `G` ; tout contingent est relié à un être nécessaire ; aucun être nécessaire ne choisit, ne connaît, ni ne vise. Rien sur le nombre.

| Prémisse | Donne | Coût |
|---|---|---|
| E1 | point de départ | établie avec observation |
| Pr_c partout ; (b) | `G`, relation des contingents | M |
| Pc partout ; Pn_i ; choix successifs | les mêmes | É |
| **non-H3_K, non-H3_C, non-H3_F** | GI_K, GI_C, GI_F, GI_KV | **É, le plus lourd** : trois thèses posées, sans raison distincte d'elles |
| Sav ; une chose vise dans `r` | tenues, non employées | M, avec les autres : nier Or_K et Or_F |

Modèle commun : `{g, c, d} / {g, c} / {g}`, `g → c` dans `r` et `s2`, `c → d` dans `r`, `Connaît(c, c)`, `Vise(c, d, d)`. Coût X, non probant : rien de nécessaire ne le connaît ni ne le destine à quoi que ce soit.

**Naturaliste. N'assume aucune route.** `¬G` est tenue comme hypothèse, non comme un résultat : coût É, « ni route ni source ; même charge que `G` ». Par elle, Uniq, H3_L et non-H3_L sont vraies à vide et n'appuient rien. Il écarte sans nier les hypothèses de M4 (M pour Kdep, Conn, Mo et leurs semblables ; É pour Tr, Or, Sav), et suspend Pr_c, Pc, (b), les choix successifs et l'existence d'un contingent. Coût le plus lourd : É, l'abstention elle-même ; à « serait-il un seul, serait-il personnel ? », aucune réponse, et sous M4-2 (a) aucun moyen d'en chercher une par observation. Coût X : ni dessein à offrir, ni « aucun » à affirmer. Il écrit les prémisses qui lui feraient lâcher `¬G` (sa partie 6).

**Sceptique. N'assume aucune route ; suspend tout.** Il ne pose ni `G`, ni `¬G`, ni aucune hypothèse de M4. Coûts : É, ne jamais nier un énoncé vrai à vide sous `¬G`, la négation affirmant `G` ; É et X, le plus lourd à ses yeux, ne pas dire au sens de D30 qu'il connaît qu'il existe ; X, « en vue de quoi suis-je là ? » sans réponse ; M, léger, ne rien dire du monde comme d'une chose. Il assume en échange des exclusions : `G` ne tient pas avec {H3_C, Nec, Pn_i}, {H3_C exercée partout, Pn_i, (c′_tot)}, {Mo, PdT, TP, deux choses}, {Conn, Cnst_i, un contingent}, {H2_s, Mo, Ptc, Mct} ; {Sav, Or_K, Kdep, (b_ens)} ne tient pas (R4).

**Qui assume quoi.** Pr_c, Pc, (b), choix successifs, Pn_i : théiste et nécessitariste, qui les doivent également. Vers « personnel » : le théiste seul. Vers « non personnel » : personne ; le nécessitariste pose la thèse. Vers `¬G` : personne ; le naturaliste pose la thèse. Vers « au plus un » : le théiste seul. Vers « plusieurs » : personne.

### 7. Restes de M3, symétrie, et recontrôle

#### Restes de M3

| Reste | État | Ce qui reste à faire |
|---|---|---|
| MC_v, camp | **SOLDÉ** : `G` par g1 et g4, `¬G` par n3, n6 et n8 | appliquer D-28 |
| T45, statut « (d) » | **SOLDÉ** : exact | appliquer D-28 |
| Trois candidats (HT0 et Nht ; HT0, Cnt_1, bon ordre ; HT0, Préc, MC_p, Cnt_1, Pr_c, Pc) | **SOLDÉS** : VALIDES, témoins compris | inscrire (D-28) |
| n12 | **SOLDÉ** : les quatre l'ont reçue ; sous Pc, cas de n5 ; aucun tenant. Naturaliste : « équivalente », non « circulaire » ; sceptique : exclusion ajoutée | reports aux fiches : théiste l. 112, 115 ; nécessitariste l. 128 ; naturaliste et sceptique |
| T19 (a), extension | **SOLDÉ quant à la validité** ; le passage à l'infini reste à la main | D-29 |
| « Aucun coût propre » | **SOLDÉ quant au verdict** : la mention serait fausse aux quatre places | textes des tenants à porter : théiste l. 115, 124 ; nécessitariste l. 101, 128 |

#### Contrôle de symétrie

| Ce que le second tour change | Aide | Dessert |
|---|---|---|
| H3_C, F, KV, KC servent `¬G` (3.A) | `¬G` | `G`, personnel |
| `¬`Cnst_i, `¬`Cdep, `¬`Fdep servent `G` (3.A) | `G` | `¬G` |
| Équivalences des routes vers `¬G` (3.C) | | `¬G` |
| E1 « entraînée par `G` » | | `G` |
| Mention sur `¬`Kdep, `¬`Cdep, `¬`Fdep, Or_KC | | personnel |
| Kdep, Cdep, Fdep : Pr_c partout, thèses « posées » | | non personnel |
| Condition exacte de GI_C, GI_F (D-1) | non personnel, par la portée | non personnel, par la source écrite |
| (b_ens) avec Or_Q | personnel par T53, `¬G` par T55 | |
| Route par `k` au sens corrigé | `G` | |
| H3_C et Cnst vers `¬G` | `¬G` | |
| Na-5 ramenée à un corollaire | | `G` |
| Limites de D29 et D31 classées | `G` par une route, `¬G` par quatre | |

- **Mes erreurs, et leur sens.** La ligne H3_L cachait un coût au théiste. « Aucun camp » en M4-10 cachait une route à chaque camp. La mention tue sur `¬`Kdep servait « personnel ». P-20 inégale servait le nécessitariste. Le coût de ChT était surévalué, contre le théiste. Elles ne penchent pas toutes d'un côté.
- **Même mesure.** La règle du type de défaut frappe chaque auteur : théiste quatre partielles nouvelles et un rejet, nécessitariste trois, naturaliste trois, sceptique cinq. Le sceptique et le naturaliste, qui l'ont demandée, en perdent huit.
- **Déséquilibres qui restent.** 1. Vers « non personnel », des routes sans mot nouveau existent, vers « personnel » aucune ; cela vient des limites de D29 et D31. 2. Une prémisse vers GP peut ne valoir que dans `r`, une prémisse vers GI doit valoir partout ; cela vient de la forme des énoncés. 3. Plus de routes vers `¬G` que vers `G` reposent sur une prémisse que leur conclusion rend vraie. 4. H3_L sert `¬G`, et non-H3_L ne sert aucun camp trouvé à a737f43. Aucun des quatre n'établit quoi que ce soit sur `G`.
- **Ce que je n'ai pas cherché.** D'autres routes que celles des fichiers. Un miroir où l'existence de `k` servirait `¬G`. Une route où H3_K servirait un camp. « Aucun camp trouvé » ne dit pas qu'il n'y en a pas.

#### Ce que le recontrôle du vérificateur doit exécuter

Aucun de ces points ne change un verdict de la partie 2. Ils conditionnent des lignes de D.

- **R1.** {H3_C, H3_F, H3_KV ou H3_KC ; Nht ; Préc_f} et {H3_C ou H3_KC ; Nec ; Pn_i} vers `□¬G`, sous cette forme, avec modèles communs et un témoin par prémisse ([sceptique](tour2/sceptique.md), 3.1). D-17, 3.A.
- **R2.** {H3_C, Cnst} vers `□¬G`, modèle 2, modèle 1, 𝔑. D-17.
- **R3.** Condition exacte de D-1 : les deux sens, pour C, F, KV et K, au fini ; que chaque extension posée respecte D29 à D31. D-1.
- **R4.** (b_ens) et Or_Q sans choix successifs, au fini puis relue à l'infini ; dépendance des choix successifs avec (b) et Or_Q ; incompatibilité de {Sav, Or_K, Kdep, (b_ens)}. D-11, D-17.
- **R5.** L16 (c) avec la clause d'existence de `Q` ; `¬`Kdep et GP_K, `¬`Cdep et GP_C, `¬`Fdep et GP_F, dans les deux sens ; Or_KC avec Ag et Uniq ; ChV et Cnst sous non-H3_C, et le contre-modèle `{g} / {g, c}`. D-11, D-13, D-15, D-16.
- **R6.** `{g, w, c} / {g, w}` : `G`, Cnst et GI_C vraies, `g` fondement par intermédiaires ; modèle 1, `Connaît(a, a)`. D-24.
- **R7.** Table des équivalences de 3.C, ligne par ligne, E1 comprise ; classement de T58 (d) ; ChT, ChV, Uniq_max vraies si `¬G`, Pht_i non. D-15, D-19.
- **R8.** Route par `k`, tout des autres contingents, et ses six témoins, dont trois infinis. D-6. Chercher un miroir vers `¬G`.
- **R9.** Rôle de chaque limite (3.B) : les routes et les témoins sans elle ; `{Choisit(g, c)}` base de `E(g)` sous M4-2 (b), pour C, F, KC, et non pour K. M4-2, M4-8, M4-10.
- **R10.** Extensions vide et pleine pour C, K, F, KV, KC, H3_L, non-H3_L, GP_L, GI_L, contre les observations admises sous M4-2 (a). D-26.
- **R11.** Ag et Pn_i donnent un contingent dans `r` ; {Mo, PdT, TP, deux choses} incompatible avec (b) ; modèles communs des positions du théiste et du nécessitariste (partie 6). D-18, D-20.
- **R12.** Après application : chaque texte des D, mot pour mot, contre les définitions et les statuts ; le compte des routes de l'index ; les citations de D-30 contre le journal.

**Ce que cette section n'établit pas.** Elle ne dit pas si `G` est vraie, ni si un être nécessaire serait personnel ou unique. Elle dit de quelles prémisses chaque réponse a besoin, qui les prend, et à quel prix.

## Corrections D-1 à D-31 appliquées (2026-12-23)

Par le formalisateur, sous les options des [décisions provisoires](../../methode/decisions-provisoires.md), section M4. Commits : `6fd53c9` (M3), `f577aaf` (M1 et une fiche), `61c9d12` (M4). Rien de ce qui suit n'est recontrôlé par le vérificateur ; le module n'est pas clos.

### Une ligne par correction

- **D-1.** Appliquée autrement. M4-10 (b) sort les limites des définitions : « si ces limites sont admises », non « par définition ». T52 en sort en trois parts : (b), sans les limites, ni GP_L ni GI_L ; (c), avec elles, la condition exacte (R3), étendue à KC. T54 (g), (h) et la dernière phrase de T59 : au mot près.
- **D-2.** Appliquée, option (a′). Pers_V et V retirées ; D28 dit que varier n'est pas choisir. Les textes prévus pour le cas où V resterait n'ont pas d'emploi.
- **D-3.** Appliquée. T49 (f), (g), titre, D34, compte de l'index : sept et deux.
- **D-4.** Appliquée autrement. Ni Reg ni Reg_i n'est donnée « d'après » l'utilisateur : lectures possibles, écrites par le formalisateur et par le sceptique ; suite écrite sous (a), (b), (c) (M4-12). TP : motif du renvoi, hors des mots cités.
- **D-5.** Appliquée. Mot nu « unique » hors de toute inférence.
- **D-6.** Appliquée. Ancien sens de `k` en T57 (f), avec Lim_P2, que le texte ne nommait pas ; sens de D36 en T57 (g), à contrôler (R8).
- **D-7.** Appliquée ; statut des limites selon M4-10 (b).
- **D-8.** Appliquée ; la phrase sur la limite 1 dit « si Lim_F1 est admise ».
- **D-9.** Appliquée. `Connaît(g, c)` ajoutée à 𝔑⁺.
- **D-10.** Appliquée ; Lim_C1 et Lim_C2 au statut.
- **D-11.** Appliquée. (b_ens) avec Or_Q : à contrôler (R4) ; (c) : R5.
- **D-12.** Appliquée.
- **D-13.** Appliquée. Limites d'existence ajoutées aux routes par `¬`Kdep, `¬`Cdep, `¬`Fdep.
- **D-14.** Appliquée ; même ajout pour les équivalences.
- **D-15.** Appliquée ; équivalences à contrôler (R5, R7).
- **D-16.** Appliquée.
- **D-17.** Appliquée ; (e) n'est plus comptée ; limites nommées ; R1, R2, R4 visibles.
- **D-18.** Appliquée ; témoins à parties préférés ; une chose seule reste un monde-chose, à vide (M4-6 (a)).
- **D-19.** Appliquée autrement. Tables A à D, datées. La ligne « Cnst_i sert `G` » (partie 3.A) était fausse telle quelle si Pr_c et (b) ne valent que dans `r` : `{a} / {a, w}`, `w → a` dans `s2` ; `{a} / {a, v, w}`, `v` et `w` causes l'une de l'autre, `w → a`, dans `s2`. Elle est écrite avec Pr_c, Pc et (b) **dans toute situation** (T51 (f)). Deux ajouts aux lignes des limites : Lim_K1, Lim_C1, Lim_F1 avec `¬`Kdep, `¬`Cdep, `¬`Fdep ; Lim_P2 avec l'ancien sens de `k`.
- **D-20.** Appliquée au mot près ; une phrase à part rappelle que l'« autre écriture » du nécessitariste demande aussi les limites d'existence.
- **D-21.** Appliquée.
- **D-22.** Appliquée autrement. La clause est portée au statut (« SOUS la clause M4-2 (a) ») et écrite en tête des notes de M4 ; rien n'est écrit à D18 ni au §1. La suite sous (b) est en tête des [résultats](resultats.md) (R9).
- **D-23.** Appliquée. T58 (b), pour quoi D-23 ne donnait pas de texte : modèles 𝔑⁺ et 𝔑⁻, `g` daté des deux façons.
- **D-24.** Appliquée ; phrase sur le fondement à contrôler (R6).
- **D-25.** Appliquée, M4-7 (c).
- **D-26.** Appliquée sous (a) (R10) ; le tableau de Na-3 est en note, pour (c).
- **D-27.** Appliquée ; la route par Cnst_i selon D-19.
- **D-28.** Appliquée : MC_v et sa ligne au tableau ; T45, statut ; les trois candidats, n13 et n14 en T44, (f) en T45, avec leur statut.
- **D-29.** Appliquée autrement : T19 est en M1, non en M2. Extension à `modules/m1/resultats.md`, fiche corrigée à la l. 83.
- **D-30.** Appliquée ; citations entières, relues contre le journal.
- **D-31.** Appliquée sous (b) : sept hypothèses, Lim_C1, Lim_C2, Lim_K1, Lim_F1, Lim_P1, Lim_P2, Lim_P3, avec refus et camps.

Aucune correction n'est laissée de côté. Hors de la liste, non fait : les reports aux fiches des membres pour n12 et pour « aucun coût propre ».

### Résultats dont le statut ou l'énoncé a changé

- **Une ou plusieurs limites entrent au statut** : T47 (première phrase), T50 (c), T53 (c), T54 (c), T56, T57 (a).
- **La clause M4-2 (a) entre au statut** : L15, L16 (a) et (c), T50 (a), T52, T53 (b) et (c), T57 (d), modèles à mots nouveaux.
- **Prémisse affaiblie** : T53 (b), (c) et T55 (a), Or au lieu de Tr ; T53 (a), ChV et H2_d dans `r` ; T57 (d), Ptc dans `r`.
- **Lignes nouvelles** : L16 (c) ; T49 (f), (g), (h) ; T50 (e) ; T51 (e), (f), (g) ; T52 (c) ; T53 (a) seconde forme, (e) à (h) ; T54 (e) à (h) ; T55 (b) pour C et F, (f) à (i) ; T57 (d) corollaire, (e) quatre groupes, (f), (g).
- **Retirés** : T52 (d), et toute ligne sur V.

Numérotation inchangée : D28 à D37, L14 à L16, T46 à T59.

### Ce que le vérificateur doit recontrôler

1. **Pas modifiés.** L16 (a) avec Or_Q, et (c) avec sa condition d'existence ; T49 (f), (g), (h) ; T50 (d), (e) ; T51 (e), (f), (g) ; T52 (b), dont les extensions violent les limites et ne valent que sans elles, et (c) ; T56 ; T57 (e), en particulier la ligne H2_s, qui se passe de Pc par FE.
2. **Routes nouvelles.** Vers `G` : T51 (f), (g), T53 (e), (f), (g), T57 (f), (g). Vers `¬G` : T49 (h), T55 (b) pour C et F, (f) à (i), T57 (e). Vers « personnel » : T53 (a) avec ChT, (f) à (h), et H3_C par H2_u directe. Vers « non personnel » : T54 (e) à (h).
3. **Témoins et modèles communs** des tables de T49, T50 (e), T51 (f), (g), T53 à T57. Le formalisateur en a évalué par script la part finie et non datée (355 contrôles, aucun écart) ; restent entièrement à faire : les datés (T53 (d), T54 (b), (h), T55 (c), (f)) et les infinis ((b), (b_L4), Ptc, T54 (g), T55 (g)).
4. **Rôle de chaque limite**, tous les contrôles MÉC du second tour ayant été faits avec les limites dans les définitions : Lim_C1 et Lim_C2 en T47, T54 (c), (g), T55 (g), (h), (i), T56 ; Lim_C1 ou Lim_F1 en T54 (h), T55 (f) ; Lim_F1 en T53 (c), (e) ; Lim_K1, Lim_C1, Lim_F1 en T53 (f) et dans les équivalences de T54 ; Lim_P2 en T50 (c), T57 (f) ; Lim_P2 et Lim_P3 en T57 (a). Et l'absence de toute limite ailleurs, L16, T51, T53 (a), (b), (g), (h), T55 (b) à (d) compris.
5. **Clause M4-2 (a).** Qu'elle soit nommée partout où T12 (e) porte sur un modèle à mots nouveaux ; la suite écrite sous (b).
6. **R1 à R12**, là où ils sont marqués : R1, T54 (g), (h), T55 (f), (g) ; R2, T55 (i) ; R3, T52 (c) ; R4, L16, T55 (a) ; R5, L16 (c), T53, hypothèses ; R6, T53, T54 ; R7, table C des hypothèses ; R8, T57 (g), et le miroir à chercher ; R9, point 4 et point 5 ; R10, D32 ; R11, T56, T57 (e), positions de T59 ; R12, tous les textes, le compte de l'index, les citations.
7. **Hors de M4.** M3 : MC_v dans g4, n3, n6, n8 ; n13, n14, T45 (f) ; « sous Pc, n12 est un cas de n5 ». M1 : T19 (a) sans les choix successifs, dans sa forme écrite.

## Recontrôle après les corrections définitives (2026-12-23)

Le vérificateur a recontrôlé ce que le formalisateur avait écrit en appliquant D-1 à D-31 ([recontrôle](tour2/verificateur-recontrole.md)).

- **Pas modifiés et routes nouvelles** : 32 lignes, toutes VALIDES dans les classes essayées. Aucune route écrite ne tombe. L'ancienne ligne « Cnst_i sert `G` » est bien INVALIDE ; T51 (f) est VALIDE.
- **R1 à R12** : R1 à R6, R8, R10, R11 VALIDES (un miroir existe pour R8). SOUS RÉSERVE : R7 (liste d'équivalences incomplète, T58 (d) non classée), R9 pour la seule suite sous (b) (les limites sont VALIDES), R12 (quatre renvois, quatre statuts). Les réserves sont l'objet de C-1 à C-5, C-8, C-9 et C-11.
- **Table des camps** : six lignes de la table A, et une partie de six lignes de la table B, ne tiennent pas à leur date sous M4-10 (b).
- **Contrôle** : 288 contrôles, 1001 mutants, aucun survivant. Classes non datées : trois choses et deux situations ; deux et trois ; deux et deux ; quatre et deux, sans cycle et toute cause existant, pour Plur et Fond. Datée : deux choses, deux situations, deux blocs d'instants au plus par situation, trois choses dans `r` pour n3 et n8.

### Une ligne par correction C-n

- **C-1.** Appliquée. Statut de T51 : clause M4-2 (a) pour (f), (g).
- **C-2.** Appliquée. Clause au statut de T58 (c) ; PdT au statut de T50 (d).
- **C-3.** Appliquée. Statut de T54.
- **C-4.** Appliquée. « T50 (b) » devient « T50 (d) » au refus de Reg.
- **C-5.** Appliquée. « T52 (c) » devient « T52 (a) » (Pht_i, Pt, D37).
- **C-6.** Appliquée. T57 (h) : énoncé, preuve, statut, témoins.
- **C-7.** Appliquée. T59, bilan, hypothèses ; l'ajout à la table C est placé à la fin de la puce allongée par C-8.
- **C-8.** Appliquée. Liste des équivalences vers `¬G` complétée.
- **C-9.** Appliquée. T58 (d) classée « sans cette mention ».
- **C-10.** Appliquée. Date des limites, tables A et B.
- **C-11.** Appliquée. Suite sous (b), avec H3_KV.
- **C-12.** Appliquée. Le « (R5) » des deux lignes Or_K et Or_KC de la table D est levé aussi (partie 5 du recontrôle, hors de la partie 8). Le titre « Pas fragiles, à contrôler d'abord » des résultats, que C-12 ne nomme pas, reste.
- **C-13.** Appliquée au mot près ; au commit suivant, l'état du bilan et de l'index passe à « clos à titre provisoire, un recontrôle », ce qui remplace « Le module n'est pas clos ».
- **C-14.** Appliquée. Le bilan ajoute sous les deux puces la liste « à la main » de la partie 10.

### Ce qui reste ouvert

- C-1 à C-14, dont T57 (h) telle qu'écrite dans les notes, n'ont pas été recontrôlées à leur tour.
- À la main seulement ([recontrôle](tour2/verificateur-recontrole.md), partie 10) : les choix successifs, partout où ils sont nommés ; la validité pour un nombre quelconque de choses ou de situations ; tout modèle infini au-delà de ses 6, 9 et 12 premiers termes ; (b_ens) à l'infini ; T19 (a) non coupé, au-delà de la profondeur 4 ; MC_v dans g1 (M3) ; une observation quelconque en R10 ; la clause 1 de la table des camps ; les statuts, les citations et les renvois.
- Rien n'est prouvé au-delà des classes essayées.
- Les treize décisions provisoires et les questions qui reviennent à l'utilisateur seul ([décisions provisoires](../../methode/decisions-provisoires.md), section M4).
- Les reports ([bilan](bilan.md), « Reports ») : rien n'est fait.

## Certifications croisées : points tranchés par le synthétiseur (2026-12-24)

Objet : ce que les certifications des quatre fiches ([théiste](tour2/certification-theiste.md), [naturaliste](tour2/certification-naturaliste.md), [nécessitariste](tour2/certification-necessitariste.md), [sceptique](tour2/certification-sceptique.md)) laissent et qui dépasse une fiche. Les textes « → » se reportent au mot près ; ceux des certifications s'appliquent aussi, sauf ceux que cette section remplace en les nommant. Aucune thèse n'est tranchée ici. Lignes des fiches : état au commit f4a11c0.

### 1. Type de coût d'un même geste

**Critère.** Protocole, contrainte 3 : le coût métaphysique ou épistémique « oblige à admettre de l'étrange ou de l'inexpliqué ». Le texte ne dit pas lequel va avec quoi ; la lecture « étrange : métaphysique ; inexpliqué : épistémique » est la mienne. Contrainte 7 : « Écarter une prémisse, c'est refuser de l'admettre, pas affirmer sa négation ». D'où :

- **Écarter sans nier, ou suspendre : épistémique, pour tous.** Rien n'est affirmé, donc rien d'étrange n'est admis ; une question reste sans réponse, ou une route est perdue. « Laisse ouvert que… » décrit ce geste.
- **Nier : le type de ce que la négation affirme.** `¬`Kdep reste métaphysique chez le théiste, qui affirme une connaissance sans origine. `¬`Cnst et `¬`Cnst_i : métaphysique, une causalité qui varie d'une situation à l'autre, et épistémique, rien ne dit pourquoi ici et non là (T30) ; R-15 du théiste le fait déjà.
- **Nier une conjonction** : métaphysique si chaque branche l'est ; sinon épistémique, « il ne sait pas laquelle est fausse ».

Donc : écarter Mo, écarter Pt, suspendre Lim_K1 (ou n'en rien dire) : **épistémique**. De même Kdep, Cdep, Fdep, Conn, Sép, Uc, Cnst_i, Pht_i, Perm, Ptc, PdT, TP et Mct, écartées ou suspendues. Une exception, par raison écrite : Préc_f chez le théiste (l. 153) reste métaphysique, parce qu'il nie la conjonction de Nht et de Préc_f, dont chaque branche est étrange.

**D'où vient l'écart.** Les deux répliques classaient elles-mêmes, chacune à sa façon ([naturaliste](tour2/naturaliste.md), table des choix ; [théiste](tour2/theiste.md), « Ce que je refuse ») ; la partie 6 des verdicts a recopié les deux sans les unifier. L'erreur est la mienne. Le choix des membres ne change pas, seul son type change.

**Partie 6 des verdicts définitifs, à lire ainsi.**

- Naturaliste : « Il écarte sans nier Kdep, Cdep, Fdep, Pt, Tr, Tr∃, Or, Has, Prov, Conn, Sép, Uc, Cnst_i, Pht_i, Perm, Mo, Ptc, PdT, TP et Mct, et suspend Sav (É pour toutes ; X aussi, pour Has et Prov) ; il suspend aussi Pr_c, Pc, (b), les choix successifs et l'existence d'un contingent. » « Les hypothèses de M4 » disait plus que sa table.
- Sceptique : « É, léger, ne rien dire du monde comme d'une chose ».
- Théiste : inchangé.

**Fiche du naturaliste** (la dernière ligne remplace le second passage de R14)

- l. 148 : « Coût métaphysique : laisse ouvert qu'une chose choisisse » → « Coût épistémique : laisse ouvert qu'une chose choisisse »
- l. 148 : « ou sans rien produire. Coût épistémique : les routes des deux camps s'allongent » → « ou sans rien produire ; les routes des deux camps s'allongent »
- l. 152 : « Coût métaphysique : « le monde » reste » → « Coût épistémique : « le monde » reste »
- l. 155 : « Coût métaphysique : laisse ouvert » → « Coût épistémique : laisse ouvert »
- l. 157 : « Coût métaphysique : ne dit pas » → « Coût épistémique : ne dit pas »
- l. 158 : « Coût métaphysique : laisse ouvert » → « Coût épistémique : laisse ouvert »
- l. 160 : « Coût métaphysique : laisse ouvert » → « Coût épistémique : laisse ouvert »
- l. 163 : « Coût métaphysique : si `¬G` est vraie » → « Coût épistémique : si `¬G` est vraie »
- l. 167 : « Coût métaphysique : il laisse ouverts le fait brut contingent » → « Coût métaphysique : par `¬G` et E1, une au moins des prémisses de L7 est fausse, sans qu'il sache laquelle, et tout inévitable, s'il y en a, est dépendant. Coût épistémique : il laisse ouverts le fait brut contingent »

**Fiche du sceptique**

- l. 131 : « coût métaphysique, léger » → « coût épistémique, léger »

**Fiche du nécessitariste**

- l. 144 : « coût métaphysique, inchangé : un être nécessaire » → « coût épistémique : un être nécessaire »
- l. 141 : « coût épistémique : avec H2_s et un contingent » → « coût métaphysique, si un contingent existe : un inévitable cause ici et non là ; coût épistémique : avec H2_s et un contingent »

**Lignes M2 et M3, même geste, même erreur, dans trois fiches.** « oût métaphysique » → « oût épistémique », une seule occurrence par ligne : naturaliste, l. 99, 123, 124, 125, 128, 129, 131 ; théiste, l. 114, 118, 121 ; nécessitariste, l. 107, 108, 110, 114, 115. Sans elles, Perm porterait deux types dans une même fiche. Les « coût métaphysique, sous condition » du sceptique disent le prix d'une négation qu'il ne fait pas : exacts, à garder.

**Non réglé.** Le type de « une prémisse de L7 est fausse » (R14) est laissé tel que certifié. Les refus de Mo et de Lim_C1 dans [hypothèses](hypotheses.md) portent un « coût d'expression », type que la contrainte 3 ne connaît pas : au formalisateur de le classer, ou à l'utilisateur d'ajouter ce type.

### 2. Positions ajoutées au report

**Les certifications n'étaient pas égales** : une position ajoutée était admise si déclarée chez le théiste (R-7, R-8, R-21, R-24, R-27), refusée chez le naturaliste (R1 à R3) et chez le nécessitariste (l. 135, 136, 151). Contrainte 4 : une seule règle.

**Règle, la même pour les quatre.** Une position entre dans une fiche si le membre l'a écrite dans un texte signé de lui (tour, réplique, relecture des décisions), ou si elle suit de ce qu'il y assume, inférence montrée. Sinon la fiche écrit **« position non prise, en attendant un tour »** : l'énoncé n'est ni assumé, ni suspendu, ni écarté, ni nié, et ne sert dans aucune inférence du membre. « Prise au report, déclarée » n'est retenue pour personne : déclarer un ajout ne le fait pas soutenir. Une phrase générale du synthétiseur ne vaut pas position. Garder une limite dans le sens d'un mot n'est pas l'assumer comme hypothèse. Appui : [population](../../population/population.md), règle 7, « Quand un membre choisit […], il l'inscrit » : c'est lui qui choisit.

| Membre | Cas | Verdict |
|---|---|---|
| Naturaliste | M4-13 ; Chx, Ag, « une chose vise dans `r` », « un contingent connaît », « un contingent vise » ; les sept limites ; « deux choses dans `r` » | non prises : R1, R2, R3, R13, R15 confirmés |
| | existence de `k`, du tout de tous les contingents ; Reg_i | non prises. Sur `k`, il a contesté puis accepté P-6, sans choisir ; sur Reg_i, sa réplique dit « aucune à écarter en son nom » (M4-12) |
| Nécessitariste | parts de Lim_K1, Lim_C1, Lim_F1 et le reste des limites ; M4-13 | non prises : l. 135, 136, 151, 153, 162 de sa certification confirmées. Il les gardait dans les définitions |
| | existence de `k` | non prise. Mo, Ptc, PdT, TP, Mct : écartées, premier tour |
| Théiste | Lim_C1, Lim_C2 | **prises** : sa réplique en tire la fausseté de Nec et de Cnst |
| | Lim_K1, Lim_F1, Lim_P1, Lim_P2, Lim_P3 ; M4-13 ; Uc, Reg_i, ChT, Mct, Has_c, Fdep ; Ptc hors le cas où Mo serait établie ; prémisse retirée contre T57 (h) | non prises |
| | option mixte M4-10 (d) | **pas un ajout** : soutenue en réplique (partie 5), omise de la fiche ; R-4 la rend |
| Sceptique | M4-10, de (c) à (b) | **prise**, dans sa relecture (SD8, « L'option tient ») ; révision à déclarer, R6 confirmé |
| | M4-13 (a) | **prise** (SD1) |
| | six limites suspendues, Lim_P2 à part | prises (réplique, partie 8) |

Le théiste assume Lim_C1 et le nécessitariste non : la différence est dans leurs textes. Le premier nie Cnst et Nec par ces limites ; aucune thèse du second n'en dépend.

**Fiche du théiste.** Ces textes remplacent R-7, R-8, R-16, R-21, R-24 et R-27. R-9 tient, dans la même cellule que la l. 139.

- l. 137 : « assume, comme hypothèse ; ne l'emploie dans aucune inférence » → « position non prise, en attendant un tour : il demandait la clause de cause dans la définition et la clause d'existence en hypothèse (réplique, partie 5) ; ne l'emploie dans aucune inférence »
- l. 137 : « métaphysique : tout contingent sans cause » → « si elle est admise, métaphysique : tout contingent sans cause »
- l. 137 : « l'existence de Dieu n'a pas de dessein ; ce n'est pas une thèse sur ce que Dieu vise » → « néant tant qu'elle n'est pas prise ; si elle l'est, l'existence de Dieu n'a pas de dessein, ce qui n'est pas une thèse sur ce que Dieu vise »
- l. 138 : « suspend ; H3_KC ne la demande pas » → « position non prise, en attendant un tour ; H3_KC ne la demande pas »
- l. 139 : « assume Lim_P2, aucune chose n'est partie d'elle-même ; suspend Lim_P1 et Lim_P3 » → « Lim_P1, Lim_P2 (aucune chose n'est partie d'elle-même) et Lim_P3 : position non prise, en attendant un tour ; il gardait « autre que `x` » dans la définition (réplique, partie 5) »
- l. 148 : « Pn_i et la limite d'existence » → « Pn_i et la limite d'existence (pour Kdep, celle de Lim_K1, sur laquelle il n'a pas pris position : ce sens de l'équivalence ne lui est pas acquis ; pour Cdep, celle de Lim_C1, qu'il assume) »
- l. 151 : « suspend Uc et Reg_i » → « Uc et Reg_i : position non prise, en attendant un tour »
- l. 152 : « ne les prend pas ; les suspend » → « ne prend ni ChV ni Pht_i, comme il l'a dit au premier tour ; ChT : position non prise, en attendant un tour »
- l. 154 : « suspend Prov, H3_F, Has_c et Fdep » → « suspend Prov et H3_F ; Has_c et Fdep : position non prise, en attendant un tour »
- l. 155 : « suspend Ptc, TP et Mct » → « suspend TP ; Ptc et Mct : position non prise, en attendant un tour, sauf ce qu'il a dit de Ptc si Mo était établie (premier tour) »
- l. 156 : « il retire l'énoncé sur `k` ; coût épistémique : « le contingent » ne se dit que chose par chose (D9) » → « laquelle de ses prémisses il retire : position non prise, en attendant un tour, (h) venant du recontrôle ; il ne tient aucune des quatre ; coût épistémique : il ne dit pas laquelle est fausse »
- l. 159 : « T57 (h) : l'énoncé sur `k`. » → « T57 (h) : prémisse retirée, position non prise. »
- l. 160 : « accepte ; ne demande aucun axiome » → « accepte les deux premières ; M4-13 : position non prise, en attendant un tour ; ne demande aucun axiome »
- l. 161 : « « unique » lu Uniq ; V comme lecture » → « « unique » lu Uniq »
- l. 162 : « hors de cette route, Lim_C1, Lim_C2, Lim_F1 et Lim_P2 » → « hors de cette route, Lim_C1 et Lim_C2, qu'il emploie pour nier Cnst et Nec »
- l. 174 : « et Lim_K1, Lim_P1 et Lim_P3, qu'il suspend, sont à relire » → « et Lim_K1, Lim_F1, Lim_P1, Lim_P2 et Lim_P3, sur lesquelles il n'a pas pris position, sont à relire »

**Fiche du naturaliste** (en plus de R1 à R3, R13, R15 ; ajouter à la liste de R15 : « ; l'existence de `k` et celle du tout de tous les contingents ; Reg_i »)

- l. 152 : « écarte sans nier chacune ; admet T57 » → « écarte sans nier Mo, Ptc, PdT, TP et Mct ; existence de `k` et du tout de tous les contingents : position non prise, en attendant un tour ; admet T57 »
- l. 159 : « écarte Reg_i sans la nier ; ne prend position » → « Reg_i : position non prise, en attendant un tour ; ne prend position »
- l. 165 : « l'existence de `k`, PdT et Uc sont écartées » → « PdT et Uc sont écartées ; sur l'existence de `k`, position non prise »

**Fiche du nécessitariste** (remplace le texte de sa certification pour la l. 148)

- l. 148 : « suspend les hypothèses » → « écarte Mo, Ptc, PdT, TP et Mct, sans les nier ; existence de `k` : position non prise, en attendant un tour »

**Questions à l'ouverture de M5.** À chacune : assumer, écarter sans nier, suspendre ou nier, avec le coût.

- **Aux quatre** : « un contingent a commencé », au sens (i), que personne n'a pris ; les parts des limites, si la scission de la partie 3 est faite ; Lim_P2, si la glose de D35 perd « autre que `x` ».
- **Théiste** : (1) Lim_K1, Lim_F1, Lim_P1, Lim_P2, Lim_P3. (2) M4-13, (a) ou (b). (3) Contre T57 (h) : l'énoncé sur `k`, PdT, Uc ou H2_d ? (4) Uc, ChT, Ptc, Mct, Reg_i, Has_c, Fdep.
- **Naturaliste** : (1) les sept limites, prises comme hypothèses. (2) M4-13. (3) Chx, Ag, « une chose vise dans `r` », « un contingent connaît », « un contingent vise » : suspendues comme Sav, ou écartées comme Tr et Or ? (4) « deux choses dans `r` ». (5) L'existence de `k`, celle du tout de tous les contingents, Reg_i.
- **Nécessitariste** : (1) quelles limites assume-t-il ? (2) Sans condition d'existence, garde-t-il Kdep, Cdep et Fdep avec leur surplus, ou les récrit-il « ce qui existe et connaît a une cause » ? (3) M4-13. (4) L'existence de `k`.
- **Sceptique** : (1) Lim_P2, la seule limite qu'il ne suspend pas. (2) « deux choses dans `r` » et « H3_C exercée partout », qu'il emploie dans ses exclusions sans position. (3) L'existence du tout de tous les contingents : sa réplique suspend « le contingent pris comme une chose », sans dire si ce tout y est compris.

### 3. Scinder Lim_K1, Lim_C1 et Lim_F1

**Fondé, avec une rectification** : pour Lim_K1, la seconde moitié n'est pas « y est cause » mais « ce qui est connu existe ». D30 ne lie pas connaître et causer.

**Preuve.** Chaque limite est une conjonction, et son refus est déjà écrit en deux moitiés, « une chose est connue là où elle n'est pas, ou connaît là où elle n'est pas » ([hypothèses](hypotheses.md)). Les résultats n'emploient qu'une moitié à la fois :

| Moitié | Où elle sert | Camp |
|---|---|---|
| ce qui connaît, choisit ou vise existe | L16 (c), T53 (f), équivalences de Kdep, Cdep, Fdep et de leurs négations (T53, T54) ; suite écrite sous M4-2 (b) | `G`, avec `¬`Kdep, `¬`Cdep ou `¬`Fdep |
| qui choisit est cause directe | T47, T52 (c), T54 (c), (g), (h), T55 (f) à (i), T56 | `¬G`, avec H3_C ou H3_KC |
| qui vise est cause | T52 (c), T53 (c), (e), T54 (h), T55 (f) | `G`, avec Prov ; `¬G`, avec H3_F, Nht, Préc_f |
| ce qui est connu existe | aucune route sous M4-2 (a) | aucun trouvé |

Dans les lignes 2 et 3, l'existence de l'agent vient d'ailleurs : de « nécessaire », ou de Pc.

**Effet.** Aucune route ne tombe : qui a la limite entière a ses deux moitiés. Les statuts nomment une hypothèse plus faible, donc disent plus. Deux lignes de la table des camps changent : Lim_C1 ne sert plus `G` que par sa moitié d'existence, Lim_K1 de même. Aucun camp ne gagne de route. L'option (d) du théiste devient exprimable, et la question (2) au nécessitariste se pose sur la seule moitié utile. Je l'ai lu dans les notes, sans rien contrôler à la machine.

**Texte demandé au formalisateur.** « Remplacer Lim_K1, Lim_C1 et Lim_F1 par six hypothèses, chacune avec son refus, son type de coût, son camp et sa date d'inscription (2026-12-24, donc « à part » pour toute date antérieure) :

- Lim_K1e : si `Connaît(x, y)` dans `s`, `x` existe dans `s`. Lim_K1o : si `Connaît(x, y)` dans `s`, `y` existe dans `s`.
- Lim_C1e : si `Choisit(x, y)` dans `s`, `x` existe dans `s`. Lim_C1c : si `Choisit(x, y)` dans `s`, `x` est dans `s` cause directe de l'existence de `y`.
- Lim_F1e : si `Vise(x, y, z)` dans `s`, `x` existe dans `s`. Lim_F1c : si `Vise(x, y, z)` dans `s`, `x` est dans `s` cause de l'existence de `y`, directement ou par intermédiaires.

Lim_K1, Lim_C1 et Lim_F1 restent des abréviations de la conjonction des deux. Récrire avec la seule moitié employée les statuts et les tables des résultats cités ci-dessus, les tables A à D des hypothèses, D29 à D31, M4-8 et M4-10 aux décisions provisoires, le lexique. »

**Au vérificateur** : refaire la preuve par retrait des seuls statuts récrits, et dire si, pour chacun, la moitié non nommée est bien inutile.

### 4. Autres points qui dépassent une fiche

1. **M4-7 (c).** La ligne ne manque que chez le sceptique ; les trois autres l'ont (théiste l. 160, naturaliste l. 161, nécessitariste l. 151). R17 du sceptique suffit.
2. **« L'être nécessaire ».** D34 : l'expression « ne s'écrit que sous Un ». Le théiste tient `G` et Uniq : rien à changer. Le sceptique ne fait que la citer. Le nécessitariste écrit qu'il ne peut pas l'employer « comme un nom » (l. 145) ; sa certification corrige neuf lignes, il en reste quinze. Le naturaliste (l. 150) « ne dit pas « l'être nécessaire », même pour le nier », et l'emploie l. 83.

   Nécessitariste :

   - l. 31 : « l'être nécessaire qu'il affirme en est un » → « tout être nécessaire en est un »
   - l. 55 : « l'être nécessaire qu'il affirme ne se produit pas lui-même » → « aucun être nécessaire ne se produit lui-même »
   - l. 68 : « l'être nécessaire qu'il affirme est un inévitable » → « tout être nécessaire est un inévitable »
   - l. 73 : « vraie pour l'être nécessaire `g` qu'il affirme » → « vraie pour tout être nécessaire `g` »
   - l. 78 : « de l'être nécessaire qu'il affirme » → « de tout être nécessaire »
   - l. 82 : « la raison de l'être nécessaire » → « la raison d'un être nécessaire »
   - l. 85 : « l'être nécessaire qu'il affirme est un être » → « tout être nécessaire est un être »
   - l. 87 : « en l'être nécessaire dont il est séparé » → « en un être nécessaire dont il est séparé »
   - l. 88 : « met dans le temps l'être nécessaire dont dépend » → « met dans le temps un être nécessaire dont dépend »
   - l. 90 : « le passage à l'être nécessaire » → « le passage à un être nécessaire »
   - l. 97 : « que l'être nécessaire ait causé `c` » → « qu'un être nécessaire ait causé `c` »
   - l. 98 : « de l'être nécessaire, il dit » → « d'un être nécessaire, il dit »
   - l. 101 : « aucun instant n'est son être nécessaire » → « aucun instant n'est un être nécessaire »
   - l. 109 : « l'être nécessaire qu'il affirme n'est pas dit » → « aucun être nécessaire n'est dit »
   - l. 112 : « l'être nécessaire est dans le temps ou hors du temps » → « un être nécessaire est dans le temps ou hors du temps »

   Naturaliste :

   - l. 83 : « « l'être nécessaire a-t-il une raison ? » » → « « un être nécessaire a-t-il une raison ? » »

3. **Trois énoncés sans ligne dans les fiches.** « Deux choses dans `r` » : entraînée chez le théiste par `G` et un contingent, chez le nécessitariste par `G`, Sav et non-H3_K ; non prise chez les deux autres. « H3_C exercée partout » : non affirmée par le théiste (l. 140), niée par le nécessitariste (`G` et non-H3_C), vraie à vide chez le naturaliste, non prise chez le sceptique. « Un contingent a commencé » : non prise par personne.
4. **L'acte d'examiner est-il un cas de `Connaît` ?** Question à l'utilisateur, déjà posée. R8 en écrit l'effet chez le sceptique seul. Si la réponse est oui, Sav est vraie, et cela touche aussi le naturaliste (l. 156, il la suspend), le nécessitariste (l. 137, il la tient sans cet appui) et le théiste (l. 144, il ne le compte pas). À écrire dans les quatre fiches ou dans aucune, une fois la réponse donnée.
5. **Le second [contrôle du report](tour2/verificateur-recontrole-2.md) est venu depuis.** Le point ouvert « C-1 à C-14 […] n'ont pas été recontrôlées », plus haut, est levé. Restent ses corrections E-1 à E-6, au formalisateur ; E-1 ôte « autre que `x` » de D35, ce qui rend Lim_P2 discutable pour les quatre.

### Ce qui n'est pas contrôlé

- Un script a vérifié que chaque passage à remplacer figure une fois, et une seule, à la ligne dite. Le reste est lu à la main, par moi seul.
- « Position non prise » repose sur une recherche de mots dans les tours, les répliques et la relecture du sceptique : une position dite en d'autres termes a pu m'échapper. Le membre peut la rétablir en citant sa ligne.
- Les fiches corrigées ne seront plus certifiées telles quelles : les lignes touchées ici sont à relire par le même certificateur.

## Second recontrôle et scission des limites : report (2026-12-24)

Report du formalisateur : corrections du [second recontrôle](tour2/verificateur-recontrole-2.md), partie 5, puis scission demandée à la section précédente, partie 3. Rien de ce qui suit n'est recontrôlé.

### Une ligne par correction

- **E-1.** Appliquée au mot près (D35).
- **E-2.** Appliquée au mot près (refus de Lim_P2).
- **E-3.** Appliquée ; la ligne porte désormais Lim_F1c.
- **E-4.** Appliquée au mot près, table B et bilan. Ajout sous la table B : les limites entières comptent comme inscrites au commit 693514f, les moitiés non.
- **E-5.** Appliquée au mot près, table A, sous la table B, bilan.
- **E-6.** Appliquée au mot près (T50, énoncé (d) et statut).
- **F-1.** Appliquée au mot près (T57 (h)) ; portée aussi à l'index.
- **F-2.** Appliquée aux six lignes de la table A.
- **Scission.** Appliquée : six hypothèses avec refus, coût, ce que le refus invalide, camp et date ; D28 à D31, prémisses, résultats, tables A à D, bilan et index récrits. Les anciens noms abrègent la conjonction.

### Écarts à la demande de scission

- **Lim_C1c sert aussi `G`.** Le tableau de la partie 3 ne lui donne que `¬G`. Avec `¬`Cdep, Pr_c et Pc partout et Pn_i, elle donne GP_C, donc `G` : sous Pc, qui cause existe, donc Lim_C1c entraîne Lim_C1e. De même Lim_F1c avec `¬`Fdep. Ce n'est pas une route neuve : c'est T53 (f), une moitié à la place de l'autre. Écrit à T53 (f), à la table B et au refus de Lim_C1c ; à contrôler.
- **Types de coût**, que la demande laissait au formalisateur : métaphysique pour Lim_K1e, Lim_C1e et Lim_F1e, dont le refus affirme l'acte d'un absent ; épistémique pour Lim_K1o, Lim_C1c et Lim_F1c, dont le refus laisse sans explication ce que le mot dit encore. Le « coût d'expression » du refus de Lim_C1 disparaît ainsi ; celui de Mo reste, et revient à l'utilisateur.
- **M4-8 et M4-10** aux décisions provisoires : non récrites, hors de la tâche du formalisateur. La mention « Reste à faire » de M4-10 n'a plus d'objet depuis E-1.

### Pas dont le statut s'allège

La preuve par retrait est à refaire pour chacun, avec la seule moitié nommée.

| Pas | Avant | Après |
|---|---|---|
| L16 (c), pour « connaît », « choisit », « vise » | une part de Lim_K1, Lim_C1, Lim_F1 | Lim_K1e, Lim_C1e, Lim_F1e |
| T47, première phrase | Lim_C1, Lim_C2 | Lim_C1c, Lim_C2 |
| T52 (c) | Lim_C1, Lim_C2, Lim_F1 | Lim_C1c, Lim_C2, Lim_F1c |
| T53 (c), (e) | Lim_F1 | Lim_F1c |
| T53 (f) et ses équivalences ; équivalences de T54 ; dernière phrase de T59 | Lim_K1, Lim_C1, Lim_F1 | Lim_K1e, Lim_C1e, Lim_F1e |
| T54 (c), (g) | Lim_C1, Lim_C2 | Lim_C1c, Lim_C2 |
| T54 (h) ; T55 (f) | Lim_C1, Lim_F1 | Lim_C1c, Lim_F1c |
| T55 (g), (h), (i) | Lim_C1, Lim_C2 | Lim_C1c, Lim_C2 |
| T56, et « Ag, ou Chx, et Pn_i » | Lim_C1, Lim_C2 | Lim_C1c, Lim_C2 |

La suite écrite sous M4-2 (b), en tête des [résultats](resultats.md), nomme aussi les moitiés : Lim_K1o pour ce qui est connu, Lim_K1e, Lim_C1e et Lim_F1e pour qui connaît, choisit ou vise. Aucun pas ne garde une limite entière par doute.

### Ce qui reste ouvert

- La preuve par retrait des pas ci-dessus. Le formalisateur en a contrôlé une partie par script, sur deux et trois choses et deux situations ([résultats](resultats.md), « Contrôle mécanique ») ; T47, T52 (c), T53 (c) et (e) en entier, T54 (h), T55 (f) et (h) ne l'ont pas été avec les moitiés.
- Le type de coût des six moitiés, à relire ; celui de Mo, à l'utilisateur.
- La position de chaque membre sur les six moitiés et sur Lim_P2, à l'ouverture de M5.
- Les treize décisions provisoires et les sept questions à l'utilisateur ([décisions provisoires](../../methode/decisions-provisoires.md), section M4).

## Troisième recontrôle : report (2026-12-24)

Source : [troisième recontrôle](tour2/verificateur-recontrole-3.md), partie 5.

- G-1 (T47 au registre, refus de Lim_C1c) : appliquée.
- G-2 (mention E1 aux statuts de T51 (f), T53 (e), T54) : appliquée.
- G-3 (T54 au registre) : appliquée.
- G-4 (« aucun camp trouvé » pour Lim_K1o, Lim_P1 à Lim_P3) : appliquée.
- G-5 (levées des mentions « à recontrôler ») : appliquée, sauf M4-10 aux [décisions provisoires](../../methode/decisions-provisoires.md) : écart, fichier hors du périmètre de ce report.
- G-6 (n13, n14 et T45 (f) de M3 au registre et au lexique) : appliquée.
- G-7 (huit questions, puce « Reports » du bilan) : appliquée.

M4 est clos à titre provisoire, trois recontrôles ; restent à la main les choix successifs, la clause 1 et l'au-delà des classes finies.
