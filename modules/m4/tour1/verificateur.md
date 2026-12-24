---
title: "Question de Dieu : M4, premier tour, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, verification]
status: draft
updated: 2026-12-23
---

# M4, premier tour : verdicts du vérificateur formel

Objet : le brouillon de M4 (commit 693514f), lu à l'aveugle des autres textes de ce tour. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec la prémisse ou la clause qui manque. « Mécanique » renvoie aux contrôles bornés des [annexes](../../../annexes/verifications.md), section « M4, premier tour (2026-12-23) » ; « main » veut dire refait à la main seulement.

Notation des modèles : celle de [résultats](../resultats.md) ; `{…} / {…}` donne le domaine de `r`, puis celui de `s2`.

## Synthèse

- **Les preuves des routes tiennent** : L14, L16, T46, T47, T49 (a), (b), (d), (e), T50, T51, T53 à T55, T57, T58, et l'énoncé de T56. Aucune prémisse manquante dans leurs énoncés, aucune prémisse superflue.
- **Un énoncé faux, celui qu'on citera** : le titre de T52 et la phrase en gras de l'[index](../index.md). `G`, Nec et Pn_i, tous de M0 à M2, donnent GI_C et GI_V. T52 (a), (c), (d) tiennent.
- **Un témoin faux** : T48, troisième partie, si le contact vaut dans toute situation. L'énoncé tient avec un autre modèle.
- **Quatre phrases de commentaire invalides** : T56 (conséquence), T59 (𝔑⁻ et la lecture V), les refus de Prov et de Has_c.
- **Le tableau des camps est incomplet** : Conn, Cnst_i, Sép, Ptc, TP et Reg entrent dans des routes qu'il ne donne pas, dont une vers `G` et cinq vers `¬G`.
- **Définitions** : aucune, seule, ne donne `G`, `¬G`, « personnel » ni « non personnel ». Cinq sont à préciser (D11, D31, D32, D34, et D18 pour les mots nouveaux).
- **M3** : n12 est bien inscrite ; le paragraphe de MC_v est incomplet ; mes trois remarques deviennent trois résultats candidats.

## Définitions

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction minimale |
|---|---|---|---|
| D28 | VALIDE | | |
| D29 | VALIDE | | |
| D30 | VALIDE | | |
| D31 | SOUS RÉSERVE | Un être nécessaire n'a aucune cause, donc aucun dessein (limite 1) : tout être nécessaire est « par hasard » par la seule définition. Cela ne tranche ni `G` ni H3, mais un mot chargé lui est attaché d'avance. | Après « ce qui ne dit pas qu'il est sans cause », ajouter : « Un être nécessaire, s'il en est, est toujours par hasard en ce sens, faute de cause : le mot n'en dit rien de plus. » Ou réserver les deux mots aux contingents. |
| D32, Pers_KV | SOUS RÉSERVE | 1. Lue comme conjonction, elle laisse connaître dans une situation et choisir dans une autre. 2. Pers_KV^n a deux lectures : « dans chaque situation, C ou F », et « Pers_C^n ou Pers_F^n ». `{g, c} / {g, w}` où `g` choisit `c` dans `r`, vise `w` dans `s2` et se connaît partout les sépare. | Ajouter : « les deux membres peuvent être vrais dans deux situations différentes ; “par nature” se lit : dans chaque situation, il connaît, et il choisit ou vise. » |
| D32, le reste | VALIDE | | |
| D33 | VALIDE | | |
| D34, Uniq_max | SOUS RÉSERVE | `Partie` se lit dans une situation ; la définition n'en nomme aucune. Le pas fragile 10 dit « `r` ici », la définition non. | « n'est partie (D35), **dans `r`**, d'aucun autre être nécessaire ». |
| D34, le reste | VALIDE | | |
| D35, D36, D37 | VALIDE | | |
| D11, employée par Idn et Mn | SOUS RÉSERVE | « Propriété » n'est pas bornée. Si « être identique à `g` » en est une, Idn est vraie par définition et Mn équivaut à Uniq : la définition trancherait l'unicité. | « Propriété : un prédicat dont le modèle donne l'extension ; l'identité à une chose nommée n'en est pas une. » |

**Contrainte 9.** Pour chaque lecture, `G`, `¬G`, GP_L, GI_L, et chacune des thèses H3_L et non-H3_L avec sa négation, ont un modèle qui respecte les définitions : pour C, K, F, KV, modèle 2, 𝔑⁻, 𝔑⁺ ; pour V, modèle 2, modèle 1 et 𝔑. Le cas mêlé en a un aussi. L15 ne le dit que de `G` et de `¬G` ; la phrase est à ajouter à sa conséquence. Mécanique, sur modèles écrits.

## Résultats

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction minimale | Contrôle |
|---|---|---|---|---|
| L14 | VALIDE | | | main |
| L15 | SOUS RÉSERVE | Que les mots nouveaux n'entrent dans aucune base (D18). Sinon `{Connaît(y, x)}` ou `{Partie(y, x)}` serait une base de `E(x)` portant sur `y` ; une chose sans cause aurait une raison, T12 (e) tomberait, et étendre un modèle changerait la valeur de `G`. | Dans « Repose sur » : « et sur la clause : `Choisit`, `Connaît`, `Vise` et `Partie` n'entrent dans aucune base (D18) ». Dans (b) : « correction étendue, qui vaut des modèles étendus ». À dire aussi dans M4-2 du [bilan](../bilan.md), pour l'option qui refuse la clause. | main |
| L16 (a), (b) | VALIDE | La fermeture de `Q` dans `r` suffit ; Pc sert dans `r` au pas 1, dans `s′` au pas 4 : « partout » est exact. | | mécanique, `Q` = connaître ; suites infinies, main |
| T46 (a), (b), (c) | VALIDE | L'exemple du cas mêlé n'est donné que pour K. | « (pour K : `{g, h}`, `Connaît(g, g)` seul ; pour V : `{g, h, c} / {g, h}`, `g → c`) » | mécanique |
| T47 | VALIDE | | | mécanique |
| T48, deux premières parties | VALIDE | | | mécanique |
| T48, troisième partie | INVALIDE dans son témoin | Dans `{g, h, c} / {g, h}`, `g → c`, `h → c`, rien ne relie `g` et `h` dans `s2` : le contact n'y vaut que dans `r`, alors que la forme faible de Conn ([hypothèses](../hypotheses.md)) est dite de toute situation. L'énoncé reste vrai. | Remplacer le troisième modèle par `{g, h, c} / {g, h, d}`, `g → c` et `h → c` dans `r`, `g → d` et `h → d` dans `s2`. | mécanique |
| T49 (a), (b), (d) | VALIDE | (b) tient pour les deux lectures de H2_u, directe et par suite. | | mécanique |
| T49 (c) | SOUS RÉSERVE | De la clause sur « propriété » (D11, ci-dessus). | Citer la clause dans « Repose sur ». | main |
| T49 (e) | VALIDE | Témoins non écrits. | Pour H2_u : sans Uniq, `{g, h, c} / {g, h}`, `g → c` ; sans H2_s, `{g, v} / {g}`. `G` ne sert qu'à Fond : sans elle, modèle 2 ; sans Uniq, `{g, h, c, d} / {g, h}`, `g → c`, `h → d`. | mécanique |
| T50 (a) à (d) | VALIDE | Reg et TP donnent ensemble Uniq : (d) le contient, aucune liste ne le porte. | Ajouter à T49 : « (f) Reg et TP donnent Uniq (T50 (d)) ». Modèle commun 𝔑. Sans TP : `{g, m} / {g, m}`, `g` partie de `m`. Sans Reg : `{g, h} / {g, h}`. Index : « cinq routes ». | mécanique ; quatre objets pour (a) |
| T51 (a) à (d) | VALIDE | Mention manquante : H2_d et H2_s sont, comme Cnst, entraînées par `¬G`. | L'ajouter en (c), (d). | mécanique ; suites infinies, main |
| T52, titre ; index, phrase en gras | INVALIDE | « Aucune prémisse de M0 à M3 ne mène à “non personnel” » au sens du choix. `G`, Nec et Pn_i donnent GI_C et GI_V. Preuve ci-dessous. | Titre : « Les prémisses de L7, de T29 (b) et de T37 (d) ne mènent ni à “personnel”, ni à “non personnel” ». Index : « Aucune prémisse de M0 à M3 ne mène à “personnel” ; celles de L7, de T29 (b) et de T37 (d) ne mènent pas non plus à “non personnel” ». Inscrire la route en T54 et T59. | mécanique |
| T52 (a), (c), (d) | VALIDE | | | mécanique, C, K, F, KV |
| T52 (b) | VALIDE | L'exclusion de `Partie` est inutile, et T57 cite T52 après Mo et Ptc, qui contiennent le mot. | « sans `Choisit`, `Connaît` ni `Vise`, ni mot défini par eux » ; preuve : garder l'extension de `Partie` du modèle. | main |
| T53 (a) à (d) | VALIDE | Pr_c est à bon droit absente de (c) : Prov l'entraîne. | | mécanique ; (d) daté, sens (1) et (2) |
| T53, conséquence | INVALIDE | « Aucune route ne donne H3_L ; il y faut Uniq » : Uniq suffit ; qu'il la faille n'est pas démontré. | « Uniq y suffit ». | main |
| T54 (a) à (d) | VALIDE | | | mécanique ; (b) daté |
| T53, T54, titres | SOUS RÉSERVE | GP_L et GI_L parlent d'un être nécessaire, qui peut n'être le fondement de rien (D34) : c'est le cas du modèle commun de T54 (c). | « Routes vers un être nécessaire personnel », « … non personnel ». | main |
| T55 (a) à (d) | VALIDE | (a) sans témoins écrits ; (c) sans la mention : Nht aussi est entraînée par `¬G`. | (a) Sans Sav : 𝔑. Sans Tr_K : 𝔑, `Connaît(c, c)`. Sans Kdep : modèle 1, `Connaît(a, a)`. Sans (b) : la chaîne, chacun se connaissant. | mécanique ; (c) daté |
| T55 (e), témoins | INVALIDE pour `L` = V | Dans 𝔑⁻, `g` est cause variable : non-H3_V y est fausse. | Ajouter : « ; pour V, modèle 1 et 𝔑 ». | mécanique |
| T56, énoncé | VALIDE | Un seul être nécessaire qui choisit « par nature » suffit. | | mécanique, 24 modèles |
| T56, conséquence | INVALIDE | « Le fondement choisit chaque effet » : la portée « par nature » demande un choix par situation, non un choix par effet. Contre-modèle : `{g, c, e} / {g, d}`, `g → c`, `g → e`, `Choisit(g, c)` seul dans `r` ; `g → d`, `Choisit(g, d)` dans `s2`. | « le fondement choisit un effet au moins dans chaque situation, mais ne peut pas ne rien produire ». | mécanique |
| T57 (a) à (e) | VALIDE | En (d), Ptc et Mo ne servent que dans `r` ; Pr_c de même. | | mécanique ; témoins infinis, main |
| T58 (a), (c), (d) | VALIDE | | | mécanique ; (d) par n9, déjà contrôlée |
| T58 (b) | VALIDE | Témoins non écrits pour V et KV. | « 𝔑⁺ et 𝔑⁻, `g` daté des deux façons ; pour V, 𝔑 suffit, daté de même ». | mécanique |
| T59, ligne `G` | INVALIDE | T53 (b) et (c) n'y sont pas des routes au sens (r) : Tr_K et Tr_F y sont superflues pour `G` (clause 4). | (c) : « Prov, E1, Pc partout, (b), choix successifs, Pn_i ». (b) : à retirer, ou à écrire L7 avec Sav à la place de E1. | mécanique |
| T59, miroirs | SOUS RÉSERVE | T55 (c) et (e) n'ont pas de miroir, et le tableau ne le dit pas. `¬`Mn seule, `¬`Idn seule, `¬`Reg seule donnent Plur. | Le dire. | main |
| T59, positions | INVALIDE pour `L` = V | « 𝔑⁻ vérifie non-H3_L » : faux pour V ; et ce qui sépare les deux positions se lit alors dans la cause (T51 (a)). | « `L` parmi C, K, F, KV », aux deux endroits. | mécanique |

**G, Nec et Pn_i donnent GI_V et GI_C.** RC. Soit `g` nécessaire, cause de `y` dans une situation `s`. `y` y existe (FE), donc est inévitable (Nec), donc dépend de `g` dans toute situation (Pn_i). `g` n'est pas cause variable ; il ne choisit rien (T47). DÉMONTRÉ SOUS HYPOTHÈSES `G`, Nec, Pn_i. Modèle commun : modèle 1. Témoins : sans `G`, `{a, b}` en cycle dans une seule situation possible ; sans Nec, 𝔑 avec `Choisit(g, c)` ; sans Pn_i, le témoin Pn_i de T56. Conforme à T52 (b), dont la condition pour GI_C tombe ici, et à la conséquence de T52 (« un effet qui varie pour C »).

## Hypothèses, tableau des camps

Routes trouvées que le tableau ne donne pas. Toutes DÉMONTRÉ SOUS HYPOTHÈSES celles de leur ligne ; RC ; contrôlées au fini, témoins compris.

| Route | Preuve | Modèle commun ; témoin par prémisse retirée |
|---|---|---|
| E1, Pr_c, Pc partout, (b), choix successifs, **Cnst_i** donnent `G` | Si une situation avait un contingent, T51 (b) y donnerait un inévitable cause variable, contre Cnst_i. Tout ce qui existe est donc inévitable. L7, étapes 1 à 3, donne `z` sans cause dans `r` ; si `y → z` ailleurs, `y` y existe (Pc), est inévitable, donc cause `z` dans `r` aussi (Cnst_i) : contradiction. | Modèle 1. E1 : domaines vides. Pr_c : modèle 2. Pc : `{z} / {z}`, `y → z` dans `s2`, `y` hors de tout domaine. (b) : la chaîne. Cnst_i : `{z, u} / {z, u}`, `z → u`, puis `u → z` |
| **Conn**, Cnst_i, un contingent donnent `□¬G` | Conn donne H2_u par suite finie : si `g` est nécessaire, toute autre chose est reliée à `g`, qui n'a pas de cause. Puis T51 (d). | Modèle 2. Conn : `{g, v} / {g}`. Cnst_i : 𝔑. Un contingent : modèle 1 |
| **Sép** et H2_u donnent `□¬G` | Si `G`, un même `g` termine les deux contingents de Sép. H2_u est entraînée par `¬G`. | `{c, d} / ∅`. Sép : 𝔑. H2_u : `{g, c, d} / {g}` |
| H2_s, Mo, **Ptc**, Mct donnent `□¬G` | Si `G`, le monde-chose `m` est contingent, donc relié à un nécessaire (H2_s). Sa cause directe est ce nécessaire, ou l'effet d'une autre chose : dans les deux cas elle existe dans `r` et diffère de `m`, donc en est une partie, contre Ptc. H2_s est entraînée par `¬G`. | Modèle 2. H2_s : `{g, m} / {g}`, `g` partie de `m`. Ptc : le même, `g → m`. Mo : 𝔑. Mct : modèle 1 |
| Cnst, Mo, **TP**, Mct donnent `□¬G` | Si `G`, un nécessaire est partie de `m` contingent, donc sa cause (TP), et non là où `m` manque, contre Cnst. | Modèle 2. Cnst : `{g, m} / {g}`, `g` partie de `m`, `g → m`. TP : le même sans cause. Mo : `{g, v} / {g}`. Mct : modèle 1 |
| Cnst, Mo, **PdT**, un contingent donnent `□¬G` | Si `G`, le nécessaire n'a pas de cause : c'est `m` (PdT). Il cause le contingent dans `r`, non là où celui-ci manque. | Modèle 2. Cnst : `{m, a} / {m}`, `a` partie de `m`, `m → a`. PdT : le même sans cause. Mo : `{g, v} / {g}`. Un contingent : modèle 1 |

La quatrième est le miroir le plus proche de T57 (d) : Mo et Ptc y servent `¬G`, avec Mct et H2_s à la place de Pr_c et de la fin L7. De plus `G`, Conn, Sav et Tr_K donnent GP_K : modèle commun, 𝔑, `g` et `c` se connaissant ; témoins : `G`, modèle 2, `Connaît(a, a)` ; Conn, `{g, v} / {g}`, `Connaît(v, v)` ; Sav, 𝔑 ; Tr_K, 𝔑, `Connaît(c, c)`.

| Cible | Verdict | Pas fautif | Correction minimale |
|---|---|---|---|
| Tableau, « aucune route trouvée » : Conn, Sép, Ptc, TP vers `¬G` ; Cnst_i vers `G` | INVALIDE au vu de ces routes | | Porter les six lignes ; Cnst_i sert les deux camps, Ptc aussi. Mentions « entraînée par `¬G` » : voir ci-dessus. |
| Tableau, Prov, « sert `G` » | SOUS RÉSERVE | Domaines vides : Prov, Pc, (b), Pn_i vraies, `G` fausse. | « E1, Pc partout, (b), choix successifs, Pn_i ». La phrase des [prémisses](../premisses.md) sur E1 est à suivre. |
| Tableau, Reg et TP, « conduit à » | SOUS RÉSERVE | T50 (d). | « Uniq : l'une avec l'autre ». |
| Tableau, Sav, Sép (« superflue dans L7 »), Mo | SOUS RÉSERVE | Chacune entraîne E1. À la lettre de la clause 4, chacune sert `G` dans L7 où elle remplace E1. | Dire la règle : « ne compte pas une hypothèse qui n'entre qu'à la place de E1 ». |
| Refus de Cnst | VALIDE | Cnst équivaut à non-H3_V : un nécessaire existe partout. | Le dire : T51 (c) est la contraposée de T51 (a). |
| Refus de Prov, « ajoute une visée à chaque cause ultime » | INVALIDE | Une cause intermédiaire peut viser seule : témoin Tr_F de T53 (c), où `w` vise et `g` non. | « ajoute une visée à une cause au moins de chaque contingent ». |
| Refus de Has, « Has_c suffit au nécessitariste » | INVALIDE pour GI_F | `{g, w} / {g, w}`, `g → w` et `Vise(g, w, w)` : Has_c et `G` vraies, GI_F fausse. | « suffit au nécessitariste s'il ne parle que des contingents », comme T54. |

Les autres paragraphes de refus : aucune contradiction trouvée dans ce que chaque refus pose ; les modèles cités conviennent (main).

## Restes de M3

| Cible | Verdict | Pas fautif ou prémisse manquante | Correction minimale | Contrôle |
|---|---|---|---|---|
| m3-hypotheses, MC_ci | VALIDE | Camps et `Γ` exacts : g4 ; n3, n6, n8. | | main, contre T44 |
| m3-hypotheses, MC_v | INVALIDE | « Elle n'entre dans les routes que par “MC_d ou MC_v” ». Elle entraîne MC_c2, comme le paragraphe le dit lui-même : elle prend sa place en g4, n3 et n6. | « **Signalée, sert `G`** par “MC_d ou MC_v” (g1) et, à la place de MC_c2, avec les prémisses de g4 ; **et `¬G`**, de même, avec celles de n3 ou n6, au sens (2). » | mécanique : implications, modèles communs, témoins. n8 : l'implication seule, main |
| n12, T44 | VALIDE | Ligne, preuve, cinq témoins, mention « H2 entraînée par `¬G` », miroir de g7 : conformes au troisième recontrôle. | | main |
| n12, T45 (c) | VALIDE | | | main |
| T45, statut, « celle de (b) nomme les choix successifs » | INVALIDE | Aucune conjonction de (b) ne les nomme ; la seconde de (d) le fait. | « celle de (d) ». | main |

Mes trois remarques, énoncées comme **résultats candidats** ; aucune n'est inscrite comme route.

1. **HT0 et Nht, dans une même situation, donnent `□¬G`.** RC. Un être nécessaire y existerait (D20), dans le temps (HT0) et hors du temps (Nht) ; T3d. Modèle commun : modèle 2, τ1. Témoins, `G` vrai : sans HT0, modèle 1, `a` hors du temps ; sans Nht, modèle 1, τ1. Mention : Nht entraînée par `¬G`.
2. **HT0, Cnt_1 et « tout ensemble non vide d'instants a un premier terme » donnent `□¬G`.** RC. Un être nécessaire serait dans le temps (HT0), aurait commencé au sens (1) (T33 (d)), donc serait contingent (Cnt_1) ; contre D2. C'est n7, Cnt_1 à la place de Com_1. Modèle commun : modèle 2, τ1. Témoins : sans HT0, modèle 1, `a` hors du temps ; sans Cnt_1, modèle 1, τ1 ; sans le bon ordre, `{a} / {a}`, `a` présent à chaque `1/n`. T44 le dit déjà en remarque, sous n12.
3. **HT0, Préc, MC_p, Cnt_1, Pr_c et Pc, dans une même situation, sont incompatibles** (ligne candidate de T45). RC. Une chose `x` est présente au premier instant occupé (MC_p) ; c'est son premier instant, elle a commencé au sens (1), donc est contingente (Cnt_1), donc a une cause `y` (Pr_c), qui existe (Pc), dans le temps (HT0), présente avant tout instant de `x` (Préc) : contre MC_p. Témoins, les cinq autres vraies. HT0 : 𝔑, `c` au seul instant, `g` hors du temps. Préc : 𝔑, `c` présent à l'instant `0`, `g` à chaque `1/n`. MC_p : 𝔑, instants `1/n` puis `2`, `g` toujours présent, `c` à `2` seul. Cnt_1 : modèle 1, τ1. Pr_c : modèle 2, τ1. Pc : `{x} / ∅`, `x` au seul instant, cause hors de tout domaine.

## Ce qui n'est pas contrôlé

- **Échappe au fini** : toute suite infinie (la chaîne, témoin de (b), y est remplacée par un cycle), les choix successifs, un nombre quelconque de choses ou de situations. Une implication sans contre-modèle dans les bornes n'est pas démontrée par là : la preuve est celle, relue, du texte.
- **À la main seulement** : L14, L15, T49 (c), T52 (b), les refus, les conséquences, les statuts, et les phrases « aucune route trouvée », que rien n'établit. La recherche de routes a porté sur vingt-sept énoncés non datés, six au plus à la fois, sans Idn, Mn, Uniq, Nec, H2_u, ni les mots de la fin ; elle propose, la preuve décide.
- **Bornes propres** : `Vise` à deux objets, trois pour T53 (c) ; `Vise(x, y, z)` y est réduit à la paire (`x`, `y`), la fin `z` n'entrant dans aucune preuve ; L16 pour la seule propriété « connaître » ; routes datées à deux choses et au plus trois blocs d'instants.
- **Hors de mon rôle** : si une lecture de « personnel » est la bonne, si TP lit la phrase de l'utilisateur, si un coût est lourd.
