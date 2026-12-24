---
title: "Question de Dieu : M6, second tour, vérificateur formel, recontrôle"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, verification]
status: draft
updated: 2026-12-24
---

# M6, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant D-1 à D-21 et les options retenues à titre provisoire (commits 8ef0a93, 1a2c991, a80dd53, 02d3b60). Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; NON VALIDE, avec un contre-modèle écrit ; NON TRANCHÉ. « Mécanique » renvoie à la section « M6, recontrôle (2026-12-24) » des [annexes](../../../annexes/verifications.md) : aucun contre-modèle dans des classes finies, ou modèle écrit évalué tel quel. « Main » : refait à la main seulement. Les numéros de ligne sont ceux de 3537fe8, où les fichiers contrôlés sont dans l'état de 02d3b60.

Résultat.

1. Script `check_m6_rc.py` : code 0, 4334 contrôles, 0 échec ; 55 mutants, 41 anciens et 14 nouveaux, 55 tués. Premier lancement : code 1, 29 échecs, tous des fautes du script (partie 8).
2. Les 42 routes telles qu'écrites sont VALIDES, aucune prémisse superflue, camps exacts.
3. Un texte est **NON VALIDE** : Fi_Φ ne donne pas `Fiable(x)` même quand le sujet contient tout, faute de demander que `x` existe (R-2). Un autre est **faux tel qu'écrit** : « deux routes tombent » avec des seuils différents ; il en tombe vingt-six sur les vingt-sept de T79 et T80 (R-1).
4. Les deux contre-modèles de seuil, T80 (d) et T79 (c), sont exacts. Avec un seuil commun, aucune route ne tombe.
5. Table A : **29 est exact** pour le texte tel qu'écrit. Mon second tour disait 30 parce qu'il comptait Tri_0 et Ver_F pour deux. Une fois `¬`Gar_nF et H1_d contrôlés, ils y entrent : 25 et 31 (R-5).
6. Coûts : le critère est appliqué de la même façon à toutes les paires sœurs. Une ligne sans sœur lui échappe : Cg (R-13).
7. Conformité : D-15 est non conforme en partie (R-9), D-21 n'est reportée qu'en partie (R-15). Les dix-neuf autres sont conformes. D-22 porte sur les fiches, hors de portée ici.
8. La phrase ajoutée au registre ne change la lettre d'aucun statut, mais, prise à la lettre, elle retire leur condition aux DÉMONTRÉ de M2 (R-8).
9. Des listes sont incomplètes : T82 (b), T83, M6-8, table C, points ouverts du bilan (R-3, R-4, R-10, R-11).

Quinze corrections, R-1 à R-15, au mot près, en partie 9. Aucune ne fait tomber une route.

**Une erreur de mon second tour.** En V-10, je demandais pour D50 « qu'aucune étape ne démontre ». Le texte retenu, « sauf celles qu'un maillon antérieur démontre », est le bon : avec le mien, deux maillons qui se démontrent l'un l'autre n'auraient plus de prémisse commune, et le cercle disparaîtrait.

## 1. Conformité de D-1 à D-21

| Correction | Verdict | Remarque |
|---|---|---|
| D-1 | conforme | textes V-1 à V-15 au mot près |
| D-2 | conforme | Fi_J et `Erre` selon V-3 bis ; la convention sur (∞, ∞) est dite |
| D-3 | conforme | Fi_H et Fi_Φ : textes du formalisateur ; Fi_H valide, Fi_Φ à corriger (R-2) |
| D-4 | conforme | les quatre cas de D49 sont exhaustifs et exclusifs (partie 2) |
| D-5 | conforme | le texte de D50 corrige le mien ; T82 (b) : liste incomplète (R-3) |
| D-6, D-7 | conformes | |
| D-8 | conforme | la phrase du formalisateur sur les cas 1 et 2 est valide |
| D-9, D-10 | conformes | |
| D-11 | conforme | liste incomplète dans la conséquence de T83 (R-3) |
| D-12 | conforme | vingt routes, statuts exacts |
| D-13 | conforme | les 24 hypothèses y sont, chacune avec refus, coût et camp. Gar_N : une phrase inexacte (R-12) |
| D-14 | conforme | les deux comptes, 29 et 30, sont dits, avec leur cause |
| D-15 | **non conforme en partie** | bilan, l. 95 : « et en T75 (a′), la sorte » n'est pas dans V-19, et le débat l'en a sortie (K4) : R-9 |
| D-16, D-17 | conformes | |
| D-18 | conforme | la liste de M6-8 (b), prescrite par D-18 même, est incomplète (R-3) |
| D-19 | conforme | dix-sept questions ; seuls les renvois internes des n° 7 et 16 diffèrent de la partie 8 |
| D-20 | conforme | ligne de M5 en place, valide |
| D-21 | **non conforme en partie** | registre reporté ; `modules/m0/bilan.md`, l. 16, périmée, non corrigée : R-15 |

## 2. Définitions

- **D45, H1_c.** VALIDE : c'est Pd, mot pour mot. Mécanique.
- **D45, H1_d.** VALIDE : ni G ni `¬G` seule. Mécanique.
- **D48, Fi_J et `Erre`.** VALIDE : toute chose qui raisonne est fiable ou erre, jamais les deux, infinis compris. Mécanique, par nombres de jugements.
- **D48, Fi_H et Fi_D.** VALIDE : elles se partagent les choses fiables. Élire Fi_D rend Sds vraie par le mot, élire Fi_H rend Sh vraie par le mot. Mécanique.
- **D48, Fi_Φ.** Que ni Fi_J ni Fi_Φ n'entraîne l'autre : VALIDE. Témoins : deux jugements justes hors du sujet et un faux dedans ; un juste dedans et deux faux dehors. Mais le texte est **NON VALIDE** comme lecture de « fiable ». Contre-modèle : `r` vide, `a` hors de `D(r)`, `Juge(a, φ)`, `φ` vrai et dans `Φ`. `a` remplit Fi_Φ sans exister, alors que Fi_J demande `E(x)` et que rien ne borne `Juge` à ce qui existe (D47). R-2.
- **D48, `Fiable_k` et `Erre_k`.** VALIDE : à `k` = 1/2, on retrouve Fi_J pour tout nombre fini de jugements. Le texte ne dit rien d'un nombre infini (R-1).
- **D48, seuils.** Vers `¬G`, modèle 1, `Connaît(a, a)`, six justes sur dix, Exe à 0,9 et Vrc à 0,5 : T80 (d) tombe, exact. Vers `G`, modèle 2, mêmes jugements, Exf à 0,5 et Min à 0,9 : T79 (c) tombe, exact. Sur une grille de cent couples de seuils : T80 (d) tombe si et seulement si celui d'Exe dépasse celui de Vrc ; T79 (c), si et seulement si celui d'Exf est au-dessous de celui de Min. « Deux routes tombent » est faux : si une seule prémisse change de seuil, vingt-six des vingt-sept routes de T79 et T80 tombent, d'un côté ou de l'autre. T79 (e) tient : une seule de ses prémisses parle de fiabilité.
- **D49.** VALIDE : « un seul cas vaut » est maintenant juste. Avec Pers_K seul dans les cas 1 et 2, il ne l'était pas : un garant qui choisit sans connaître n'avait pas de cas. Mécanique. Les treize lignes qui nomment « personnel » restent valides, sans prémisse superflue, lues avec Pers_C, avec Pers_F, ou avec « l'un des trois » partout. Mécanique.
- **D50.** VALIDE. Main. Les trois cercles ne se recouvrent pas par définition ; Suivi n'est prémisse d'aucun résultat.

## 3. Résultats

| Énoncé | Verdict | Contrôle |
|---|---|---|
| L19 (b), (c) | VALIDE | main ; (a) aussi mécanique, sur 3000 structures |
| T72 (a), (d) | VALIDE | main |
| T73 (f), (g) et sa table | VALIDE. En (g), dans `{a, l} / {b, l}`, Pc, (b) et (b_L4) sont vraies, Pn_i est fausse, et Pr_c aussi (`a` est contingent et sans cause) | mécanique |
| T74, conséquence | VALIDE | main |
| T75 (d), (f) ; réserve sur H1_d | VALIDE : T9 porte sur des énoncés sans nom ; H1_d en est un si la logique n'est pas nommée | (d) mécanique ; (f) main |
| T76 (e), (f) | VALIDE | mécanique pour Fi_H ; Fi_Φ par nombres de jugements, une fois R-2 faite |
| T78, conséquences | VALIDE : (a) donne le cas 1, avec Gar_d ; (b) ne donne pas le cas 2 sous Pers_K seul, et le donne sous « l'un des trois » partout | mécanique |
| T78 (d) du sceptique | VALIDE, aucune prémisse superflue. Elle n'est pas dans les résultats ; Ver_F y porte maintenant le nom Tri_0 | mécanique |
| Exf, Gar_F et Gar_nF donnent `G` | VALIDE, aucune superflue ; `G` rend vraies les deux Gar | mécanique |
| T79, T80 : conclusions « récrites » | VALIDE, exactement T79 (c), (d), (f), (h) et T80 (a), (b′), (c), (d), (d′), (d″), (j) | mécanique |
| T81 (d) et son miroir | VALIDE | main |
| T82 (a), (c), (d) | VALIDE ; « en T80 (g), Uf donne Exf avec E1 » est exact, et Uf seule ne la donne pas | (a) mécanique ; (c), (d) main |
| T82 (b) | VALIDE, liste incomplète (R-3) | mécanique, par les prémisses |
| T83 (a), (c), (d), (e) | VALIDE ; liste incomplète dans la conséquence (R-3) | main |
| T84, témoins | VALIDE. L7 y demande les choix successifs, que le script ne porte pas | mécanique hors choix successifs |

**Lecture de travail M6-2.** Dans les résultats, la mention est sur tous les statuts qui l'emploient. Elle n'est de trop qu'en T81 (a), sans effet. T80 (e) à (h) n'en ont pas besoin pour leur preuve : D2 suffit. Les listes du bilan et des décisions, elles, omettent T75 (a″), (c), (g) et (h) (R-10).

## 4. Hypothèses

- **Contre-modèle au motif de Vrc et de Vrc_B.** VALIDE : dans 𝔑, avec `Connaît(g, g)`, `Connaît(g, c)`, `Choisit(g, c)`, `Bon(g)`, `Erre(c)`, un être nécessaire connaît, choisit et est bon, et Vrc et Vrc_B sont fausses. Mécanique.
- **Gar_nF.** VALIDE : refus, témoin, camp `G`, sœur Gar_0 non exacte. Mécanique.
- **Cg.** Camp VALIDE : Exfc, Cg, Gar_0 et H2_s donnent `¬G`, aucune superflue. Mécanique. Coût : R-13.
- **Min′_P, Min′_I.** VALIDE : ensemble, elles valent Min′ ; chacune seule ne donne aucun camp avec Exf. Mécanique.
- **Lim_J.** VALIDE : `¬G` avec NF et les trois non-H3, aucune superflue. Mécanique.
- **H1_d, des deux côtés.** VALIDE. (b_L4) ne sert que si la chaîne des causes peut être sans tête : avec quatre choses en cercle, elle ne peut être ôtée. Mécanique.
- **Refus et témoins.** Les 24 hypothèses ajoutées et H1_d ont chacune un modèle du refus. Mécanique.
- **Tables B et D.** VALIDES. Mécanique.
- **Table A.** Chaque ligne VALIDE. Compte exact, 25 et 29. Deux entrées à ajouter : `¬`Gar_nF donne `¬G` sans rien d'autre ; H1_d le donne avec Nht, Préc_f, H2, Pn_i, Pc partout et (b_L4). Vers `G`, H1_d demande K_i, hypothèse de M6 : elle n'entre pas en A de ce côté.
- **Table C.** Chaque ligne inscrite est VALIDE. Treize mentions manquent (R-4). Avec elles, la table est complète pour les 42 routes et les quatre combinaisons à part (Gar_nF, Cg, Min′_P avec Min′_I, Lim_J). Mécanique.

**Coûts.** Je ne juge pas le classement, seulement sa cohérence. Entre 8ef0a93 et 02d3b60, les huit coûts cités, et eux seuls, passent d'épistémique à métaphysique. Les paires sœurs reçoivent le même type : Min et Min′, Min_I et Min′_I, K_c et K_0, Pd et Pd_F, Gar_F et Gar_d, Sds_F et Dv_n, et les autres. Deux remarques :

- Cg n'a pas de sœur. Son refus porte sur une chose fiable et sur une cause de cette chose. Le critère dit qu'une cause ainsi admise rend le coût métaphysique, et Or_Fi, dont le refus a la même forme, y est classée. Cg est restée épistémique : incohérent.
- K_p est métaphysique et Lim_J épistémique. La différence tient au mot « chose étrange », que le critère ne définit pas : NON TRANCHÉ. Ce n'est pas une paire sœur.

## 5. Encodages

Comparés un à un à ceux de `check_m6_r2.py`. Tous disent la même chose. Écarts :

- Tri_0 y est écrite « tout ce qui raisonne est fiable », encodage de Ver_F ; `check_m6_r2.py` avait « rien n'erre ». À deux classes, ce que D48 retient, c'est le même énoncé.
- Manquaient à mon script, et y sont ajoutés : Gar_nF, H1_d, Fi_H, Fi_Φ, `Fiable_k`, les trois lectures de « personnel » et leur disjonction, H4_V sous M5-4 (b).
- La troisième classe, « ni fiable ni errante », n'est plus dans le texte. Le script la garde comme variante.
- La signature omet `Choisit` et `Mauvais`, que des énoncés emploient (R-7).

## 6. Routes et comptes

| | Vers `G` | Vers `¬G` |
|---|---|---|
| Routes | 24 | 18 |
| appariées | 14 | 10 |
| sans sœur exacte | 10 | 8 |
| avec une prémisse que la conclusion rend vraie | 9 | 16 |

Exact, comme le reste des comptes du bilan. Ces nombres dépendent du découpage, et le bilan le dit.

Paires ajoutées. T79 (f) et T80 (d′) : miroir exact, puisque Vrc et Ord ensemble sont l'image de Tri_0. T74 (e) et (d) : miroir non exact, Po_c disant « non inévitable » et Po_n « nécessaire ». T79 (b″) et T80 (b′), T79 (i) et T80 (i) : elles se répondent sans miroir exact, comme le bilan le dit. Note de seuil en M6-6 : exacte. La liste « Sans sœur exacte » est exacte.

Statuts : tous les « DÉMONTRÉ SOUS HYPOTHÈSES » de T74, T75, T78, T79, T80 sont portés par le script, sauf la part de L7 due aux choix successifs.

## 7. M0 à M5

- **Table A de M5**, `¬`Or_B et `¬`Or_M : VALIDE. Mécanique.
- **T5, T8, T9** : tiennent avec les mots de M6. Mécanique, 3000 structures au hasard chacun, et main. **T12 (e)** : tient, SOUS la lecture de travail M6-2 ; main. **M5-8** : tient ; main.
- **M5-4** : T80 (j) emploie H4_V sous (a). Sous (b), H4_V contient `G` : les prémisses de T80 (j) n'ont alors plus de modèle commun, et elle ne sert plus `¬G`. À dire (R-6).
- **Registre.** Le texte est celui que D-21 demandait. Il ne change aucun statut inscrit. Mais il dit que DÉMONTRÉ s'écrit quand « un autre » a contrôlé, puis que ce contrôle est « non établi résultat par résultat pour M2 ». À la lettre, les DÉMONTRÉ de M2 ne remplissent donc plus leur propre condition. C'est la question 16 du bilan : elle revient à l'utilisateur, et R-8 propose un texte qui ne la tranche pas d'avance.

## 8. Le script

Premier lancement : code 1, 4332 contrôles, 29 échecs. Aucun ne venait du texte contrôlé.

- 28 : pour lire « personnel » autrement que « qui connaît », le script récrivait les témoins, et manquait ceux dont les faits étaient séparés sans espace. Réparé.
- 1 : j'attendais Pr_c dans le modèle de T73 (g). Elle y est fausse, et le texte ne l'affirme pas. Attente retirée.
- De plus, deux contrôles sur Fi_D et Fi_H passaient sans écrire la substitution qu'ils annonçaient. Quatre énoncés substitués les remplacent.

Second lancement : code 0, 4334 contrôles, 0 échec. Les mutants ont été lancés sur cette version.

## 9. Corrections demandées, au mot près

**R-1.** `definitions.md`, D48.
- L. 105 : « Avec des seuils différents, deux routes tombent, **à contrôler par le vérificateur**. » devient « Avec des seuils différents, presque toutes tombent : vingt-six des vingt-sept de T79 et T80, T79 (e) seule tenant. Deux exemples. »
- L. 103 : « 0 ≤ `k` < 1, un seul `k` par route, » devient « 0 ≤ `k` < 1, un seul `k` par route, une infinité de jugements se lisant comme pour Fi_J, ».

**R-2.** `definitions.md`, l. 94, Fi_Φ : « `x` juge au moins un énoncé de `Φ`, » devient « `x` existe et juge au moins un énoncé de `Φ`, ».

**R-3.** Listes de routes.
- `resultats.md`, T82 (b), l. 253 : « à partir de `G` obtenu par T79 (a) à (d) est donc un cercle de prémisse ; à partir de `¬G` obtenu par T80 (a) ou (c) aussi. Par T79 (e) ou T80 (b), la prémisse, » devient « à partir de `G` obtenu par T79 (a), (a′), (a″), (b), (b″), (c), (d), (h) ou (i) est donc un cercle de prémisse ; à partir de `¬G` obtenu par T80 (a), (b′), (c) ou (i) aussi. Par T79 (b′), (e) ou T80 (b), (b″), la prémisse, ».
- `resultats.md`, T83, l. 271 : « à T79 (a) à (d) et à T80 (a) et (c), » devient « à T79 (a), (a′), (a″), (b), (b″), (c), (d), (h), (i) et à T80 (a), (b′), (c), (i), ».
- `bilan.md`, M6-8, l. 110 : « à T79 (a) à (d) et à T80 (a), (c), non à T80 (d) à (d″), ni à T79 (f), (g) » devient « à T79 (a), (a′), (a″), (b), (b″), (c), (d), (h), (i) et à T80 (a), (b′), (c), (i), non aux autres ».

**R-4.** `hypotheses.md`, table C.
- Fin de la ligne « Équivaut à `G` » : « Tri_0, sous Exe. » devient « Tri_0, sous Exe ; Gar_F, sous Exf et Gar_nF ; Gar_nF, sous Exf et Gar_F. »
- Fin de la ligne « Équivaut à `¬G` » : « ou sous Exe et non-H3_K. » devient « ou sous Exe et non-H3_K ; H2_s, sous NecK, K_a et « un contingent existe », ou sous Exfc, Cg et Gar_0 ; Gar_0, sous Exfc, Cg et H2_s ; Dép, sous Exf, V_R et O_D ; O_D, sous Exf, V_R et Dép ; Min′_P, sous Exf et Min′_I ; Min′_I, sous Exf et Min′_P ; NF, sous Lim_J, non-H3_K, non-H3_C et non-H3_F ; chacune de ces trois, sous NF, Lim_J et les deux autres. »

**R-5.** `hypotheses.md`, tables A et B.
- Table A : « `¬`Pd_F ; `¬`K_F ; `¬`Gar_F ; » devient « `¬`Pd_F ; `¬`K_F ; `¬`Gar_F ; `¬`Gar_nF ; ». « `¬`Dn_r ; `¬`K_a ; `¬`Cg ; » devient « H1_d ; `¬`Dn_r ; `¬`K_a ; `¬`Cg ; ».
- Compte, l. 66 : « 29 vers `¬G` » devient « 31 vers `¬G` » ; « 30 si Tri_0 » devient « 32 si Tri_0 » ; ôter « `¬`Gar_nF et H1_d, à contrôler, n'y entrent pas. ».
- Table B, l. 72, Exf : « `G` : Gar et Gar_n ; Gar_F et Gar_n ; » devient « `G` : Gar et Gar_n ; Gar_F et Gar_n ; Gar_F et Gar_nF ; » ; « Gar_d et Gar_0 ; Min′ ; » devient « Gar_d et Gar_0 ; Min′ ; Min′_P et Min′_I ; ».
- Table B, ligne « Gar_d, Gar_0 ; Min′ ; Dv_n, Sh_0 » : « Exf, et sa compagne » devient « Exf, et sa compagne ; Gar_0 aussi avec Exfc, Cg et H2_s ».
- Table B, ligne Exfc : « Dv, Dn et non-H3_F » devient « Dv, Dn et non-H3_F ; Cg, Gar_0 et H2_s ».
- Table B, l. 105, à remplacer par deux lignes : « | Cg | `¬G` | Gar_0, Exfc et H2_s | » et « | Gar_nF | `G` | Exf et Gar_F | ».

**R-6.** `premisses.md`, l. 41 : « pour Pers_F, T79 (b′), T80 (b″). » devient « pour Pers_F, T79 (b), (b′), T80 (b″). » Après « T80 (i), (j). », ajouter : « M5-4 (a), pour H4_V, « tout être nécessaire est bon » : T80 (j) ; sous (b), H4_V contient `G`, et T80 (j) ne donne plus `¬G`. »

**R-7.** `premisses.md`, signature.
- « | `Vise(x, y, z)`, `Connaît(x, y)` | 3, 2 | » devient « | `Vise(x, y, z)`, `Connaît(x, y)`, `Choisit(x, y)` | 3, 2, 2 | ».
- « | `Bon(x)`, `Tient(x, y)` | 1, 2 | » devient « | `Bon(x)`, `Mauvais(x)`, `Tient(x, y)` | 1, 1, 2 | ».

**R-8.** `socle/registre.md`, l. 14, à soumettre à l'utilisateur : « On l'écrit quand une dérivation est écrite, qu'un autre l'a contrôlée et qu'aucune faute n'y a été trouvée. » devient « On l'écrit quand une dérivation est écrite et qu'aucune faute n'y est connue ; le contrôle par un autre est dit à part, et son absence ne retire pas le statut. »

**R-9.** `bilan.md`, l. 95 : ôter « ; et en T75 (a′), la sorte ».

**R-10.** `bilan.md`, M6-2, l. 104 : « T75 (a), (a′), T79 (e), T84 » devient « T75 (a), (a′), (a″), (c), (g), (h), T79 (e), T84 ». Même ajout dans `methode/decisions-provisoires.md`, M6-2 (l. 180) et signalement 10 (l. 202) ; « cinq routes vers `G` » y est à recompter.

**R-11.** `bilan.md`, l. 143 : « Gar_F, Gar_N, » devient « Gar_F, Gar_nF, Gar_N, » ; « Sh, Sh_0, Min′, Vrc, » devient « Sh, Sh_0, Min′, Min′_P, Min′_I, Cg, Lim_J, Vrc, ».

**R-12.** `hypotheses.md`, l. 219, Gar_N : « elle ne les donne pas. » devient « elle donne Gar, non Gar_n. »

**R-13.** `hypotheses.md`, l. 229, Cg : « Coût épistémique : » devient « Coût métaphysique : une cause a produit cette raison sans que sa fiabilité tienne à elle ; ». L'autre voie, resserrer le critère, obligerait à relire Or_Fi et Or_Er.

**R-14.** « À contrôler », à lever.
- `definitions.md` : l. 54 et l. 97, « **à contrôler par le vérificateur** » devient « contrôlé par le vérificateur » ; l. 107, ôter « ; pour Fi_H et Fi_Φ, à contrôler » ; l. 123, ôter « : **à contrôler par le vérificateur** » ; l. 129, ôter « (cette dernière phrase est à contrôler par le vérificateur) ».
- `resultats.md` : l. 14, « Les textes modifiés depuis sont **à recontrôler**. » devient « Les textes modifiés depuis ont été recontrôlés (`[recontrôle](tour2/verificateur-recontrole.md)`). » ; l. 66, « (a) à (e) DÉMONTRÉ, les modèles SOUS la lecture de travail M6-2 ; (f), (g) **à contrôler par le vérificateur**, les modèles sous la même lecture. » devient « DÉMONTRÉ, les modèles SOUS la lecture de travail M6-2. » ; l. 131, de même pour (a) à (d) et (e), (f) ; l. 103, ôter « : à contrôler » ; l. 163, ôter « (phrase à contrôler par le vérificateur) » ; après la table de T79, « À contrôler par le vérificateur, non comptée comme route : » devient « Non comptée comme route : ». « Contrôle mécanique » : « M6, réplique (2026-12-24) » devient « M6, réplique (2026-12-24) » et « M6, recontrôle (2026-12-24) ».
- `premisses.md` : l. 14, « ce qui a été ajouté ou modifié est à recontrôler » devient « ce qui a été ajouté ou modifié a été recontrôlé » ; l. 33, ôter « ; H1_d à contrôler » ; l. 36, ôter « ; Gar_nF à contrôler » ; l. 87, ôter « (à contrôler) » ; l. 89, « : à comparer à ceux des scripts du vérificateur » devient « , et comparés à ceux des scripts du vérificateur ».
- `hypotheses.md` : l. 74, ôter « (à contrôler par le vérificateur) » ; l. 163, ôter « ; **à contrôler par le vérificateur** » ; l. 223, ôter « (**à contrôler par le vérificateur**) » ; l. 229, 261 et 263, ôter « , **à contrôler par le vérificateur** ».
- `bilan.md` : l. 16, « les textes modifiés sont à recontrôler » devient « les textes modifiés ont été recontrôlés », et « sont reportées, et à contrôler » devient « sont reportées et contrôlées » ; l. 30, ôter « ; ce qui touche H1_c et H1_d est à contrôler » ; l. 33, ôter « ; ce qui touche Fi_H et Fi_Φ est à contrôler » ; l. 108, ôter « à contrôler : » ; « Reste à contrôler » : ôter les quatre premiers points, garder les deux derniers.
- `index.md` : l. 16, « les textes modifiés sont à recontrôler » devient « les textes modifiés ont été recontrôlés », et « sont reportées, et à contrôler » devient « sont reportées et contrôlées » ; l. 39, ôter « ; pour H1_c et H1_d, à contrôler » ; l. 41, « Des modèles en séparent quatre ; ceux qui séparent « sans dessein » (Fi_H) et « sur un sujet » (Fi_Φ) sont à contrôler ; » devient « Des modèles en séparent six ; ».

**R-15.** `modules/m0/bilan.md`, l. 16 (D-21) : « les pas modifiés ou ajoutés au contrôle de solidité attendent sa vérification ([m0-debat](debat.md), « Recontrôle »). » devient « les pas modifiés ou ajoutés au contrôle de solidité ont été revus les 2026-11-05 et 06 (`[solidité](solidite.md)`, « Recontrôle »). »

**À signaler, sans correction demandée.** [Décisions provisoires](../../../methode/decisions-provisoires.md), M6-3, l. 181, demande d'inscrire à D45 une lecture de plus : « s'il n'existait aucun être nécessaire, la logique ne vaudrait pas ». Elle n'y est pas encore. Avec N, elle donne `G` : VALIDE, à la main. T78 (d) peut être inscrite, sous Tri_0.

## 10. Ce qui n'est pas contrôlé par script

- **À la main seulement** : les choix successifs, partout où L7 les nomme ; les chaînes infinies (témoins de (b_L4) et d'Exfs) ; `Juge` lui-même, vu par des nombres de jugements ; Mth ; Rj1 et Rj2 ; T72 ; T75 (f) ; T81 ; T82 (c), (d) ; T83 ; T12 (e) ; M5-8 ; la conformité (partie 1) ; la cohérence des coûts.
- **Ni par script, ni à la main** : le classement des coûts lui-même ; ce que « chose étrange » veut dire ; l'attribution d'un texte à son auteur ; les fiches (D-22) ; ce qui a changé aux décisions provisoires après 02d3b60, au-delà des lignes citées.
- **Bornes** : trois choses et trois situations au plus, et une chose hors de tout domaine. « Aucun contre-modèle » n'est donc pas une preuve ; la preuve est au texte.
- Le vérificateur est un autre rôle, tenu par le même modèle.
