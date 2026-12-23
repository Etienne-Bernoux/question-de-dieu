---
title: "Question de Dieu : M3, contrôle des objections retenues, vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, verification]
status: draft
updated: 2026-12-23
---

# M3, second tour : contrôle de ce que le synthétiseur a retenu

Objet : les 53 verdicts et les corrections C1 à C27 de la [synthèse](../debat.md) (commit c9a5caa), lus sans les répliques du second tour. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; INVALIDE, avec le pas fautif ; SOUS RÉSERVE, avec la prémisse ou la clause qui manque. « Mécanique » renvoie aux contrôles bornés des [annexes](../../../annexes/verifications.md), section « M3, contrôle des objections retenues (2026-12-23) » ; « main » veut dire refait à la main seulement.

## Synthèse

- **Aucun des 49 verdicts FONDÉE n'est renversé.** Trois motifs ou énoncés de correction sont à rectifier (partie 4).
- **Toutes les routes de C3 à C6 sont VALIDES**, dans les deux sens, aux prémisses exactes de la partie 2.
- **Je retire un verdict du premier tour** : « choix successifs, à retirer de M3 » est faux pour T37 (b), seconde et troisième parties, et pour T37 (d). La preuve n'en dépend pas seulement : sans eux, l'énoncé peut être faux.
- **Relations datées** : stipulation et exclusion des bases sont cohérentes et suffisent, à condition d'étendre aussi le §1 et D18.
- **`F(a, e)`** : mal formé si `e` est un instant ; à admettre par une extension si `e` est un enregistrement.
- **Lemme du modèle canonique daté, au fini** : démontré, avec trois cas d'échec de plus.

## 1. Les quatre points renvoyés

### (i) Choix successifs en T37 (b) et (d)

Verdict : la prémisse est **nécessaire**. Le sceptique, le bilan de M2 et le synthétiseur ont raison contre mon premier tour (le synthétiseur ne contredit donc pas le sceptique, il le suit).

- Ce qu'une récurrence donne. De « toute chose de `r` a une cause qui existe dans `r` », elle tire, pour chaque entier `n`, une suite de `n` causes. (b) exclut une suite infinie, non des suites finies de toute longueur : `x` causé par `y(n, 1)` pour tout `n`, et `y(n, k)` par `y(n, k+1)` pour `k < n`, a des suites de toute longueur et vérifie (b) (mécanique, tronqué à 40).
- Sans le principe, l'énoncé tombe. S'il est faux, il existe un ensemble non vide `A` et une relation où chaque élément a un successeur, sans suite infinie. Soit `r` de domaine `A`, chaque élément causé par ses successeurs, tous présents au seul instant `1` d'un temps {`0`, `1`}, et une seconde situation vide. La relation n'a pas de boucle, qui donnerait une suite infinie. E1, Com_i, MC_ci, Deb_c,i, Pc partout, (b) et Pn_i sont vraies ; il n'y a ni inévitable ni chose hors du temps. T37 (b), seconde et troisième parties, et (d) y sont fausses. Main.
- Où le principe sert : T37 (b), deux dernières parties ; T37 (d) ; C5 vers `G` ; C17, seconde partie. En M2, par le même pas : L7, T26 (c), T27, T29 (b).
- Où il ne sert pas : T37 (a), première partie de (b), (c), (e), (f) ; T36 (c) à (e), par récurrence finie et borne sur les longueurs ; C3 (H2_s donne la suite) ; C4, C6.
- Deux moyens de l'éviter : un domaine fini ou énumérable ; ou (b) énoncée ainsi : « tout ensemble non vide de choses en contient une qui n'a de cause dans cet ensemble ». Cette forme entraîne (b) sans choix ; la réciproque les demande. La changer revient à l'utilisateur.

Correction : inscrire « choix successifs » au statut de T37 (b), (d) et de C5 vers `G`. La ligne 12 des prémisses, telle que C7 la récrit, est juste.

### (ii) Relations datées stipulées et exclues des bases

Verdict : cohérent et **suffisant pour L10 et T12 (e)** ; SOUS RÉSERVE pour l'emploi comme observations, tant que le §1 et D18 ne sont pas étendus.

- Cohérence. D18 exclut déjà d'une base des prédicats bien formés (« observation », « enregistrement admis »). Le socle ne fait rien suivre de cette exclusion.
- Chaque moitié a son rôle. Sans stipulation, `Avant` est un terme défini, que D18 remplace par un énoncé quantifié : ce n'est plus une observation. Sans exclusion, {`Avant(a, x)`} est une base de `E(x)`.
- Suffisance. Sur 3 910 couples de situations datées, la dépendance reste la cause (T12 (e)) et `G` garde sa valeur : 0 écart. Si `Avant`, `Avec` ou `Dur_1` entre dans les bases, les trois mutants échouent.
- Prémisse manquante. D18 n'admet que `E`, `=`, la cause et des propriétés stipulées. Une relation datée n'y est donc ni dans une base ni un énoncé atomique, donc ni une observation. Il faut deux clauses distinctes : « `Avant`, `Avec`, `Dur_q` sont des énoncés atomiques » (§1, D18) et « aucun n'entre dans une base ». C10 les confond sous « à étendre ».
- Coût à écrire : aucun fait daté ne peut alors donner le comment d'un autre.

### (iii) `F(a, e)`

- Si `e` est un **instant** : INVALIDE, mal formé. Sous D21 (a), le langage objet n'a pas de nom d'instant.
- Si `e` est un **enregistrement**, comme l'écrit le naturaliste : bien formé comme relation entre deux noms, mais SOUS RÉSERVE : ni le §1 ni D18 ne donnent d'extension à une relation autre que la cause et l'identité.
- Sans rien étendre : une propriété par enregistrement, `F_e(a)`, comme D14 en a une par valeur. `F_e(a)` et `¬F_e′(a)` ne se contredisent pas.
- T12 (e) : une clause la garde. Il suffit de ne pas tirer `E(a)` de `F(a, e)` par une clause du modèle. L'existence vient alors du seul complément d'« observation », qui n'appartient pas aux bases ; la condition d'usage de T12 est remplie (288 cas, 0 écart). Avec la clause « `F(a, e)` n'est vrai que si `a` existe », le défaut d'`Avant` revient (mutant). Le complément, qui ne parle que de `F(a)`, est à étendre.

### (iv) Lemme du modèle canonique daté, au fini

Verdict : **VALIDE**, liste d'échecs complète, preuve à écrire par le formalisateur. Énoncé : un ensemble fini `Ω` d'énoncés atomiques, datés ou non, et de négations, a un modèle daté du socle, sauf dans les quatre cas du lemme de M1 (cinq avec Acyc) et dans trois autres :

6. une classe de noms qui figure dans un énoncé daté positif, et `¬E` d'un de ses noms ;
7. des contraintes d'ordre et de durée sans solution : sans durée, un cycle qui contient un « avant » ; avec durées, un cycle dont la somme se contredit ;
8. un `¬Avec(a, b)` ou un `¬Dur_q(a, b)` alors que les autres énoncés imposent un instant commun ou l'écart `q` ; en particulier `¬Avec(a, a)` si `a` figure dans un énoncé daté positif.

Preuve, en bref. Seules les classes qui figurent dans un énoncé daté positif reçoivent des instants. Chacune a une variable ; chaque `Avec(a, b)` une variable commune ; chaque `Dur_q(a, b)` un couple d'écart `q` ; chaque `¬Avant(a, b)` entre deux classes datées un couple `t ≥ u` ; `Avant(a, b)` place toute variable de `a` avant toute variable de `b`. Hors du cas 7, les solutions forment un convexe non vide. Un convexe contenu dans une réunion finie d'hyperplans l'est dans l'un d'eux ; hors du cas 8, aucun ne le contient. Une solution rend donc vraies toutes les négations à la fois. Mécanique : 45 927 ensembles d'énoncés, critère et énumération d'accord partout.

La version infinie est fausse (Sc-10, Na-7). La restriction « tout ensemble fini » est donc à garder dans T31, T35 et l'index.

## 2. Les routes de C3 à C6

Statut commun : DÉMONTRÉ SOUS HYPOTHÈSES, celles de la colonne « Prémisses », toutes dans une même situation `s` sauf mention « partout ». « E1 » demande en plus « établi avec observation ». Aucune ne sert un camp sans une hypothèse au moins qui n'est pas établie.

| Route | Verdict | Prémisses employées, et elles seules | Conclusion | Contrôle |
|---|---|---|---|---|
| C3, énoncé 1 (Né-1) | VALIDE | Préc_f, MC_ci, H2_s (ou H2_d), un contingent, Com_i **ou** Cnt_i | `□¬G` | mécanique, i = 1, 2 |
| C3, énoncé 2 (Sc-11) | VALIDE | Préc_f, aucun être nécessaire n'est dans le temps, H2_s (ou H2_d), un contingent | `□¬G` | mécanique |
| C4, ligne 1 (Th-2) | VALIDE | T36 (c), (d), avec MC_v ou MC_p à la place de MC_d : Préc_ε ; pour l'inévitable, E1 et Pr_c ; pour `G`, Pc partout et Pn_i | inévitable ; `G` | MC vers MC_o par troncature ; le reste, main |
| C4, ligne 2 (Th-2, Na-3) | VALIDE | MC_p, Préc_f | une chose sans cause a commencé (1) | mécanique |
| même route, suite | VALIDE | et Pr_c dans `r` ; puis Pc partout et Pn_i | cette chose est inévitable ; puis `G` | mécanique |
| C4, ligne 3 (Th-2) | VALIDE | MC_p, Préc_f, Pr_i dans `r` | un contingent sans cause | mécanique |
| C4, ligne 3 | VALIDE | MC_p, Préc_f, Cnt_1, H2_s (ou H2_d) | `□¬G` | mécanique |
| C4, incompatibilité | VALIDE | MC_p, Préc_f, Pr_c, Cnt_1 | contradiction | mécanique |
| C4, Préc suffit | VALIDE | Pc, HT0, Préc | Préc_f | mécanique |
| C5, vers `G` (Th-1) | VALIDE | Ct, MC_ci, Com_i | Pr_c dans `r` | mécanique, i = 1, 2 |
| même route, suite | VALIDE | et E1, Pc, (b), choix successifs ; puis Pc partout et Pn_i | un inévitable sans cause, hors du temps ; puis `G` | mécanique au fini, où les choix ne servent pas |
| C5, miroir (Th-1) | VALIDE | HT0, MC_ci, Com_i | `□¬G` | mécanique, i = 1, 2 |
| C5, miroir par Cnt, absent de C5 | VALIDE | HT0, MC_ci, Cnt_i | aucun inévitable, donc `□¬G` | mécanique, i = 1, 2 |
| C5, corollaire | VALIDE | HT0, Com_1, tout ensemble non vide d'instants a un premier terme | `□¬G` | mécanique au fini ; main |
| C6, Deb_c,2 | VALIDE | Deb_c,2, premier instant occupé ; puis Pn_i, Pc partout, (b_L4) | un inévitable ; puis `G` | mécanique |
| C6, PI_d | VALIDE | PI_d, Réal, Suiv, une chose présente maintenant ; puis Pn_i, Pc partout, (b_L4) | un inévitable ; puis `G` | mécanique, PI_d accordée |
| C6, Épu et Rep | VALIDE | PI_d, Épu, Rep | une chose hors du temps ou un inévitable, pas davantage | mécanique, PI_d accordée |
| C6, charge de PI_d | VALIDE | `¬G`, E1, Pr_c, Pc partout, Pn_i, Préc_ε | PI_d | contraposée de T36 (d), main |
| T37 (c), lettre actuelle (Sc-1) | **INVALIDE** | pas fautif : « y joindre d'autres prémisses sur la seule situation réelle, compatibles avec elles, n'y change rien » ; Deb_c,i, lue dans `r`, est compatible et donne un inévitable | | mécanique |

Précisions pour le formalisateur.

- **T37 (c).** Témoin : `r` de domaine {`g`, `c`}, `g` hors du temps cause de `c`, présent à `1` ; seconde situation {`g`}. Deb_c lue dans `r` y est vraie avec Com_i, MC_ci, Préc, Pc, (b), et `G` est vrai. Une situation vide de plus rend Deb_c fausse : elle n'est pas interne à `r`. Avec « prémisses internes à `r` » (C2), (c) est VALIDE.
- **C3 et H2 vide.** Le synthétiseur demande si C3 et C4, ligne 3, ne reposent que sur T29 (a) et T3d. Oui pour C4. **Non pour C3** : T29 (a) ne donne que Pr_c, et Pr_c n'y suffit pas. Témoin : `cn` à `-n`, `c(n+1)` cause de `cn`, `g` hors du temps, seconde situation {`g`} ; Préc_f, MC_ci, Com_i, Pr_c, un contingent et `G` sont vrais, H2_s est fausse. C3 emploie la suite que H2_s donne sous l'hypothèse `G`, puis T3d.
- **Témoins de C3 sous la clause de C14** (« une chose au moins est dans le temps »). Avec Cnt_i, « un contingent existe » est superflu. Avec Com_i, aucun modèle fini n'existe : le témoin est infini, `cn` à `-n`, avec une seconde situation vide. Le témoin « sans contingent », les mêmes `cn` dans toute situation et `g` hors du temps, est correct.
- **Témoin de C4 sans cycle** : `w1`, `w2`, … hors du temps, `w(n+1)` cause de `wn`, `w1` cause de `a`, présent à `0`. Préc et MC_p y sont vraies, Préc_f fausse, et rien n'est sans cause. Correct.
- **MC_o est superflue comme nom.** Dans un temps non vide, elle équivaut à « MC_d ou MC_v ». Si MC_d est fausse et que les instants occupés avant `t` sont à une durée bornée, un instant plus lointain les précède tous : c'est MC_v (mécanique, par troncature). T36 (c) à (e) peuvent s'énoncer avec « MC_d ou MC_v » ; MC_t et MC_p entraînent cette disjonction.
- **MC_c1, au fini,** est toujours vraie : le mutant qui la retire n'existe que pour le sens (2).

## 3. D8 (a) et les épreuves

| Cible | Verdict | Pas |
|---|---|---|
| Na-1 : aucun changement de propriété observé n'est admissible | VALIDE, motif à rectifier | Voir ci-dessous. |
| Né-4 : sous D8 (a), Pc perd toute épreuve par constat daté | VALIDE, et plus fort | Soit un ensemble quelconque, fini ou non, d'observations datées vrai dans un modèle, sans `¬E(a)`. Ajouter au domaine toute cause absente, sans présence : aucun énoncé positif, aucun `¬Avant`, `¬Avec`, `¬Dur_q` ne change de valeur, et Pc devient vraie. Mécanique : 3 195 situations où Pc est fausse, 0 échec ; avec `¬E(a)`, le mutant échoue. |

Na-1, contre la lettre d'AO. `F(a)` et `¬F(a)` se contredisent avec le seul socle (A2) ; l'ensemble est minimal, de deux enregistrements, et (2 bis) (i) renvoie alors à (2). Quatre cas :

1. tous deux reproduits : tous deux retirés ;
2. ni l'un ni l'autre : tous deux retirés ;
3. et 4. un seul reproduit : l'autre est retiré.

Dans aucun cas la paire ne subsiste, donc aucun changement. La clause (3) n'y change rien, les deux énoncés étant ceux que le retrait atteint. Les clauses (2 bis) (ii) et (iii) ne jouent pas. Mécanique : 5 936 configurations de deux propriétés à deux instants, 0 où un changement subsiste ; si l'extension est indexée par instant, il subsiste.

Trois rectifications à C8 :

- le défaut vient du §1, où une propriété a une seule extension par situation. D8 (a) ne le crée pas, elle le garde ; il touche déjà le socle avant M3 ;
- « tous deux reproduits » est trop étroit : la conclusion vaut dans les quatre cas ;
- elle vaut des **propriétés**, non des présences : `Avec(a, e1)` et `¬Avec(a, e2)` sont vrais ensemble. Un changement de présence reste observable.

## 4. Les autres verdicts du synthétiseur

Relus un à un. Aucun FONDÉE n'est renversé ; les quatre PARTIELLEMENT tiennent. À rectifier dans la synthèse, sans changer les verdicts :

| Cible | Défaut | Rectification |
|---|---|---|
| Sc-10, motif | Tel que la synthèse le résume, l'ensemble **a** un modèle : tous les `cn` présents à `0` et à `1`, `b` à `2` (mécanique). L'objection, elle, contient la clause omise. | Ajouter : « chaque `cn` présent à un seul instant », c'est-à-dire `¬Dur_q(cn, cn)` pour tout `q`. |
| C5, conséquence 1 | « Il suffit de Deb_c, ou de Ct jointe à MC_ci » omet le reste des prémisses. | « Aux autres prémisses de (b), il suffit… » ; pour `□¬G` : « avec Com_i ou Cnt_i ». |
| C8, Na-1 | Partie 3. | Partie 3. |
| Question 6, C3 | Partie 2. | C3 repose sur H2 et T3d, non sur T29 (a). |

Autres corrections éprouvées, VALIDES : C15, `Avant(a, b)` donne que `b` a commencé au sens (2) (mécanique) ; C18, Étp est plus forte que MC_t (troncature) ; C23, P1 sous Pc_m, et la réfutation de Pc_m sans `Avant` (mécanique) ; C1, C2, C7, C9, C11 à C14, C16, C17 (avec les choix successifs), C19 à C22 (main).

## Contrôles mécaniques

| Script | Contrôles | Mutants | Codes |
|---|---|---|---|
| `check_m3_retained.py` | 50, 0 échec | 129, tous en 1, cible seule | 0 ; série 0 |
| `check_m3_retained_infinite.py` | 9, 0 échec | 12, tous en 1, cible seule | 0 ; série 0 |

Chaque prémisse de C3, C4 (lignes 2 et 3), C5 et C6 a son mutant, sauf MC_c1 (vraie d'office au fini) et ce que la partie suivante nomme.

## Ce qui n'est pas contrôlé

- Les choix successifs : aucun modèle fini ne les met en défaut. Leur nécessité est montrée à la main.
- PI_d : fausse dans tout temps fini. Dans les routes de C6, elle est accordée, non construite.
- T36 (c) à (e) avec MC_o, pour toute longueur de suite ; la charge de PI_d ; le corollaire de C5 dans un temps infini.
- Les témoins infinis de C3 et de C4 : seule leur partie datée et causale est éprouvée, par troncature ; leur partie modale est faite à la main.
- Au-delà de trois objets, trois instants et une seconde situation, prise sans temps. « Aucun être nécessaire n'est dans le temps » n'est donc lue que dans `s`, ce qui suffit à la preuve.
- Le lemme daté : éprouvé à deux et trois noms, avec les durées `1` et `2` seulement ; la preuve générale est à la main. La liste des échecs n'est pas éprouvée avec le cinquième cas (Acyc).
- La bonne formation de `F(a, e)` et la lecture d'AO : lecture de textes, que le script encode sans la justifier.
- Qu'une extension du §1 et de D18 soit neutre hors de M3 : à refaire quand elle sera écrite.
