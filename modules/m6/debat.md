---
title: "Question de Dieu : M6, débat"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, raison, logique, fiabilite, debat]
status: draft
updated: 2026-12-24
---

# M6, débat

Premier tour sur le [brouillon](index.md) : [théiste](tour1/theiste.md), [naturaliste](tour1/naturaliste.md), [nécessitariste](tour1/necessitariste.md), [sceptique](tour1/sceptique.md), [moraliste](tour1/moraliste.md), [vérificateur](tour1/verificateur.md). Suivent les verdicts provisoires du synthétiseur.

## Verdicts provisoires (2026-12-24)

Objet : les 84 objections du premier tour sur le brouillon de M6, les quinze corrections du vérificateur, les réponses à la question laissée par M5, et les positions des membres sur les décisions M6-1 à M6-11.

- **Provisoire.** Tout verdict peut être contesté en réplique. Aucune décision n'est tranchée ici : un sens de mot, un axiome, une clause du journal reviennent à l'utilisateur ou, en attendant, à l'[arbitrage provisoire](../../methode/decisions-provisoires.md).
- **Numérotation.** Th-1 à Th-14, Na-1 à Na-15, Né-1 à Né-15, Sc-1 à Sc-20, Mo-1 à Mo-20 et V-1 à V-15 sont les numéros des fichiers du premier tour. E-1 à E-20 sont les énoncés que je demande au vérificateur d'encoder ([partie 8](#8-les-questions-de-la-réplique)). Les lignes citées sont celles du brouillon.
- **Méthode.** Chaque objection a été lue contre le texte qu'elle vise, puis contre les contrôles du vérificateur (`check_m6_r1.py`, 1168 contrôles, 0 échec, 21 mutants tués sur 21). **Mes preuves et mes modèles sont faits à la main ; je n'ai exécuté aucun script.** « Refaite » veut dire : j'ai refait la dérivation à la main ; elle reste à encoder. Un accord entre membres n'est pas compté comme preuve.
- **Modèles cités.** Modèle 1 : `{a}`, `G` vraie. Modèle 2 : `{a} / ∅`, `¬G`. 𝔑 : `{g, c} / {g}`, `g → c`, `G` vraie. « Le lot » : Pr_c dans `r`, Pc partout, Pn_i.
- **Décompte.** 99 lignes : **80 FONDÉES, 17 FONDÉES EN PARTIE, 1 À TRANCHER PAR LA RÉPLIQUE (Mo-12), 1 DÉCISION RÉSERVÉE (Na-13), 0 NON FONDÉE en entier.**

| Membre | Lignes | Fondées | En partie | À trancher | Réservée | Non fondées |
|---|---|---|---|---|---|---|
| Théiste | 14 | 10 | 4 | 0 | 0 | 0 |
| Naturaliste | 15 | 12 | 2 | 0 | 1 | 0 |
| Nécessitariste | 15 | 12 | 3 | 0 | 0 | 0 |
| Sceptique | 20 | 15 | 5 | 0 | 0 | 0 |
| Moraliste | 20 | 17 | 2 | 1 | 0 | 0 |
| Vérificateur | 15 | 14 | 1 | 0 | 0 | 0 |
| Total | 99 | 80 | 17 | 1 | 1 | 0 |

- **Réserve sur ce décompte.** Zéro rejet en entier appelle la prudence. En M5, mes verdicts provisoires ne rejetaient rien non plus ; après la réplique, les retenues sont passées de 52 à 45, et une objection est tombée. « Fondée » porte sur le défaut signalé, non sur chaque remède : des remèdes et des parts d'objection sont écartés ([liste](#ce-qui-est-rejeté)). Beaucoup de lignes visent aussi le même défaut : l'infini de `Erre` en fait six à lui seul.

### 1. Verdicts

#### 1.1. Les convergences, d'abord

**(i) Qui juge juste une infinité d'énoncés « erre ».** Th-2, Na-1, Né-4, Sc-6, Mo-1, V-3. Établi : Fi_J demande un nombre fini de jugements (D48, l. 85) et `Erre` est « raisonne et n'est pas Fi_J » (l. 90) ; un être qui juge vrai tout ce qui est vrai, et rien d'autre, erre donc par le mot. Exe devient vraie de lui, et avec Vrc et H3_K, T80 (d) conclut `¬G` d'un être qui ne se trompe jamais. Le vérificateur propose de le *dire* ; les cinq membres, de changer la définition. **Le fait est pour les membres** : le dire laisse au mot la charge de décider, et le refus d'Exe (« il faut se tromper au moins une fois sur deux », hypothèses, l. 131) resterait faux.
  - Accord sur un point : tous les jugements justes, en nombre fini ou non, donc fiable.
  - Désaccord sur le reste : jugements en nombre infini, justes et faux mêlés. Fiable s'il n'y a qu'un nombre fini de faux (Th) ; `Erre` par défaut (Mo) ; ni l'un ni l'autre (Na, Né, Sc).
  - À surveiller : si un être peut n'être ni fiable ni errant, « rien n'erre » et « tout ce qui raisonne est fiable » ne sont plus équivalents. Tri_0 (Sc-11) et Ver_F (Th-1) se séparent alors.

**(ii) Ce que l'examen présuppose n'est pas Exf.** Sc-1, Mo-2, Na-9, Th-8. Établi : lire une preuve demande que *ses pas* aient été bien suivis. Exf dit qu'une chose juge juste plus d'une fois sur deux. Aucune n'entraîne l'autre : on peut suivre une preuve et se tromper le reste du temps ; on peut être fiable et rater celle-ci.
  - **Effet sur les statuts de M0 à M6 : aucun à refaire.** « DÉMONTRÉ » se lit déjà « une dérivation est écrite ». Une phrase suffit au registre (Sc-1) : « DÉMONTRÉ : une dérivation est écrite, un autre l'a contrôlée, aucune faute n'y a été trouvée. Cela suppose que ses pas ont été bien suivis ; cela ne suppose pas qu'une chose soit fiable au sens de D48. »
  - Conséquence pour M6-8 : son option (b) admettrait comme « présupposé commun » un énoncé que l'examen ne présuppose pas. L'option reste ouverte ; son motif tombe.
  - T83 (c) sort de la liste de ce qui est démontré : c'est une remarque sur l'emploi, comme son propre statut le dit.

**(iii) T82 : tous les cercles n'en sont pas au sens de D50.** Na-3, Sc-2, Sc-3, Né-10, Mo-4, Th-7, V-10. Établi : D50 appelle cercle de règle l'emploi d'une règle dont on démontre la validité. Une démonstration de « `a` est fiable » emploie des règles ; elle ne démontre pas une règle. T82 (c) est donc fausse à la lettre pour Fi_J, vraie pour Fi_R. V-10 borne aussi (b) : T79 (e) et T80 (b) partent d'Exfs et d'Exfc, non d'Exf. Il manque un troisième cas, l'emploi, dans une preuve, de la capacité dont elle parle : « cercle d'emploi » (Na, Sc) ou « cercle d'usage » (Né). **Un seul nom, à fixer.** Aucun cercle n'est une réfutation, d'aucun côté.

**(iv) « Garantir » porte trois sens.** Na-2, Th-5, Né-5, Mo-11, Sc-3. *Contribuer* (D49, « en tout ou en partie »), *assurer* (faire que cela ne puisse pas manquer), *établir* (le prouver). Établi : le motif de Gar_n vaut pour assurer, celui de Gar pour contribuer. Contre-modèles de Na-2, refaits : modèle 2, `Fiable(a)`, `Garantit(a, a)`, `Assure` vide (vers `G`) ; 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Assure` vide (vers `¬G`). Les routes T79 (a) et T80 (a) restent valides ; ce sont leurs motifs qui ne portent pas leurs lettres. Garder ou retirer « en tout ou en partie » : question de réplique.

**(v) Des motifs donnent « inévitable », le texte écrit « nécessaire ».** Th-4, Sc-13, Mo-7. Motifs de Gar_n et de Po_n, question 7. Contre-modèle de T73 : `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Fiable(a)`, `Garantit(a, a)`. `a` est partout, dépend partout, et `¬G` est vraie. Il manque Pn_i, Pc partout et (b_L4).

**(vi) T79 et T80 ne sont pas des miroirs, sauf en (c).** Th-3, Na-6, Né-6, V-8. Établi par le vérificateur et refait. « (a), (b), (c) et (e) sont les miroirs » (résultats, l. 189) est faux. Et cinq routes vers `¬G`, T80 (a), (c), (d), (d′), (d″), sont **`¬G` récrite** (Na-4, Mo-17) : sous `¬G`, toutes leurs prémisses autres qu'Exf ou Exe sont vraies ; avec Exf ou Exe, elles donnent `¬G`. C'est la mesure que le brouillon applique à T79 (c), et à elle seule. Précision : ces cinq routes restent informatives, puisque Exf ou Exe est affirmée et ne suit de rien. T66 (c) de M5, elle, équivalait à `¬G` sans rien de plus. **La mention est due ; le retrait du compte, non.**

**(vii) Les comptes dépendent de l'écriture.** Th-1, Na-5, Sc-10, Sc-12, V-14. Partie 2.

**(viii) La quatrième option de D49 n'est pas gratuite.** Th-10, Na-11, Sc-8, Mo-3. T78 dit que chaque option doit un pont, puis que la quatrième n'en doit pas. Établi : modèle 2, `Erre(a)`, sans garantie : la quatrième option n'y est pas vraie, faute de chose fiable. Elle affirme qu'une chose est fiable *et* que rien ne la garantit ; elle doit Exf comme les autres. Elle n'est pas propre à `¬G` : 𝔑, `Fiable(c)`, `Garantit` vide.

**(ix) T81 (d), l'argument de l'improbable.** Sc-9, Na-10, Th-11, Né-9, Mo-16. Accord : il ne démontre rien, et son miroir manque (« si `G`, rien ne dit que l'être nécessaire veuille que nous jugions juste »). Désaccord sur le statut : « non démontré, faute de mesure », ou « non formulé ». Établi : par T7, `G` ne varie pas d'une situation à l'autre ; aucun modèle ne porte donc à la fois « probable si `G` » et « probable si `¬G` ». La *comparaison* n'a pas de sens dans le cadre. La moitié « si `¬G`, peu probable » se mesurerait, elle, à l'intérieur d'un modèle ; ce qui lui manque est une prémisse. Réplique.

**(x) Des coûts pesés, ou mal typés.** Th-13, Na-15, Né-8, Né-15, Sc-7, Sc-17, Sc-18, Mo-18, Mo-19. « Léger », « le plus lourd », « ordinaire » sont des pesées ; elles sont renvoyées à M9. Règle de M4 : écarter sans nier est épistémique ; nier prend le type de ce qui est affirmé. Nier un énoncé en « s'il existe un être nécessaire… » affirme cet être : coût métaphysique (Né-8), que Gar_0 dit et que Min′ ne dit pas.

**(xi) L'être nécessaire impersonnel manque à l'appel.** Né-1, Né-2, Né-7, Sc-20 ; Th-12 et Né-14 pour l'index, l. 40. Établi : Min_P a son énoncé, Min_I non ; Min′ mêle deux motifs ; NF n'exclut pas l'impersonnel (modèle 1, `Fiable(a)`, sans `Connaît`). « `G`, mais sans personne » est trop fort : `{a, b}`, `K(a)`, `Connaît(b, b)` porte l'abstrait nécessaire et quelqu'un.

**(xii) « Faite pour juger juste » est offerte, « issue sans dessein » ne l'est pas.** Na-7, Mo-9. Fi_D sert `G` par Sds ; sa sœur, Fi_H, « fiable, et rien ne la vise », servirait `¬G`. M5 avait inscrit Red_D et Red_N ensemble. À inscrire toutes les deux ou aucune.

**(xiii) Routes ajoutées par les membres, à encoder.** Numéros uniques proposés ; plusieurs membres avaient pris les mêmes lettres.

| N° | Prémisses | Conclusion | Source |
|---|---|---|---|
| T74 (e) | Pd_F, Po_n | `G` | Th-1, Th-3 |
| T75 (a″) | une chose de sorte `K` existe dans `r`, K_c, Pr_c | `G` | Né-11 |
| T75 (g) | K_F, K_i, K_c | `G` | Th-1 |
| T75 (h) | Exv, En_V, K_i et K_c pour `Valeur` | `G` | Mo-8 |
| T79 (a′) | Exf, Gar_F, Gar_n | `G` | Th-1, Sc-12 ; contrôlée par le vérificateur |
| T79 (a″) | Exf, Gar_N | `G` | Th-5 |
| T79 (b′) | Exfc, Sds_c, Dn | GP_F, donc `G` | Né-6 |
| T79 (b″) | Exf, Sds_F, Dn | `G` | Th-1 |
| T79 (f) | Exe, Tri_0 (ou Ver_F) | `G` | Sc-11, Th-1 |
| T79 (g) | Exec, Tri, Dn_r | `G` | Sc-11 |
| T79 (h) | Exf, Min_I | `G`, et un être nécessaire n'est pas Pers_K | Né-1 |
| T79 (i) | Exf, V_R, Fnd, O_F | `G` | Mo-6 |
| T75 (b″) | NecK, K_a, H2_s, un contingent existe dans `r` | `¬G` | Né-11 |
| T80 (b′) | Exf, Dv_n, Sh_0 | `¬G` | Th-3 |
| T80 (b″) | Exfc, Dv, Dn, non-H3_F | `¬G` | Né-3 |
| T80 (f) | Fidep, Fsc (NF_c) | `¬G`, puis `□¬G` | Th-1, Na-12 |
| T80 (g) | Uf, Fidep | `¬G` | Sc-11 |
| T80 (h) | NF, Sds, Lim_F1c | `¬G` | Né-6 |
| T80 (i) | Exf, V_R, Dép, O_D | `¬G` | Mo-6 |
| T80 (j) | Exe, Vrc_B, H4_V | `¬G` | Mo-10 |
| table D | Exe, Vrc | aucun être nécessaire n'est Pers_K | Th-3, Né-2 |
| table D | Exf, Min′_P | aucun être nécessaire n'est Pers_K | Né-1 |
| table D | Exf, Min′_I | tout être nécessaire est Pers_K | Né-1 |
| table D | `G`, Exe, Ord | un être nécessaire est Pers_K | Né-2 |

Douze vers `G`, huit vers `¬G`, quatre ailleurs. Sauf T79 (a′), elles n'ont passé que les scripts non versés de leurs auteurs, ou la main.

#### 1.2. Table des 99 verdicts

Effet de la correction, une fois faite : `G`, elle ajoute une route ou un appui vers `G`, ou retire ou charge une route vers `¬G` ; `¬G`, l'inverse ; 2, les deux ; N, neutre. **c.** : l'auteur la dit contre lui, ou elle l'est.

| N° | Cible | Verdict | Motif | Effet | Correction |
|---|---|---|---|---|---|
| Th-1 | index l. 46-51, tables B et C, bilan, T80 | FONDÉE EN PARTIE | remplacer `P` par « si non-`X`, `P` » garde la route : le compte des prémisses vides mesure l'écriture. Mais Pd_F et K_F sont fausses dans une situation unique et vide, comme une prémisse de toute route vers `G` : la colonne d'existence dit quelque chose de `G` | 2 | la phrase générale de Th-1 ; formes en « _F » et Fsc avec leur refus ; « toutes, telles qu'écrites ici » ; Exe sert les deux |
| Th-2 | D48, l. 85, 90 | FONDÉE | tous justes, en nombre infini : « erre » par le mot | `G` | (i) ; le cas mêlé à la réplique ; écrire à M6-6 que l'infini y est réglé |
| Th-3 | T80, l. 189 ; T74 | FONDÉE EN PARTIE | (a), (b), (e) ne sont pas des miroirs, et H1_r n'est pas prémisse de T74 (d) (modèle 2, `Porte` vide). Mais ses deux « miroirs exacts » ne le sont pas : `¬G` rend vraies Dv_n et Sh_0 ensemble, `G` ne rend vraies ni Dn ni Gar_n (𝔑, `Garantit(c, c)`) | 2 | V-8 ; route (b′) inscrite sans le mot « exact » ; Exe et Vrc à la table D ; T74 corrigée |
| Th-4 | motifs de Gar_n, Po_n ; Po_c ; question 7 | FONDÉE | `{a, b} / {a}`, `b → a` dans `r`, `Fiable(a)`, `Garantit(a, a)` : le garant ne peut pas manquer, et n'est pas nécessaire | `¬G`, c. | (v) ; pour Po_c, « rien de nécessaire ne porte » suffit à la route |
| Th-5 | D49, Gar_n, Gar_0 | FONDÉE | « en partie » fait nier à Gar_n toute contribution d'un maître ou d'une histoire, à Gar_0 toute part lointaine d'un être nécessaire ; Exf et Gar_N donnent `G` (refaite) | 2 | les deux phrases de coût de Th-5 ; Gar_N et son refus |
| Th-6 | D45, lectures de H1 | FONDÉE | « la validité tient à l'être nécessaire s'il existe » n'est aucune des lectures offertes ; `Porte` ne parle que de la logique | N | H1_c = Pd, comme lecture ; les maths nommées à part |
| Th-7 | D48, Fi_E, l. 88 ; index l. 41 | FONDÉE | si Fi_E exclut tout cercle, elle est vide ; si elle n'exclut que le cercle de prémisse, non. T76 (b), (c) sépare quatre lectures par des modèles ; Fi_E n'est séparée que par une remarque | N | « sans cercle de prémisse » ; « quatre séparées par des modèles, la cinquième par sa définition » |
| Th-8 | D48 | FONDÉE | ce que la lecture d'une preuve demande n'est aucune des cinq ; Fi_J ne dit pas sur quoi | N | (ii) ; Fi_Φ (Na-8) |
| Th-9 | T83 (a), (e) | FONDÉE | un mot absent ne prouve pas l'indépendance ; « plutôt que » compare, et la preuve ne montre que deux compatibilités | N | (a) par L19 (Sc-5) ; (e) : « compatible avec `G` et avec `¬G` » |
| Th-10 | T78, conséquence | FONDÉE EN PARTIE | la contradiction est réelle. Son texte, « la quatrième ne prétend rien donner », est écarté : elle affirme une chose fiable | N | texte de Mo-3 |
| Th-11 | T81 (d) | FONDÉE EN PARTIE | comparer deux probabilités et perdre un appui sont deux arguments. « Faute de mesure » est contesté par Sc-9, et la sape demande une règle de retrait d'appui que rien n'inscrit | N | deux alinéas ; statut à la réplique |
| Th-12 | index l. 40 | FONDÉE | `{a, b}`, `K(a)`, `Connaît(b, b)` : l'abstrait nécessaire n'exclut pas quelqu'un | `G` | « par un être nécessaire qui n'est pas personnel ; qu'un autre le soit n'est pas exclu » |
| Th-13 | hypothèses, bilan, coûts | FONDÉE | même témoin contre Dn et Sh, deux mots différents ; « le plus lourd » et « léger » pèsent ; coût existentiel de Vrc non dit « non probant » | 2 | ses six points |
| Th-14 | T79 (b), glose | FONDÉE | Sds demande qu'une chose soit visée, non qu'elle le soit *pour juger juste* : `{g, c, d} / {g}`, `Vise(g, c, d)` | `¬G`, c. | « visée en la produisant », sans dire à quelle fin |
| Na-1 | D48 | FONDÉE | même défaut que Th-2 | `G`, c. | (i) |
| Na-2 | D49, Gar, Gar_n, Gar_0 | FONDÉE | deux modèles, refaits (iv) : le motif parle d'assurer, la lettre de contribuer | 2 | `Assure` nommé, hors de toute inférence ; phrases à Gar_n et à Gar_0 |
| Na-3 | T82 (c), D50 | FONDÉE | « `a` est fiable » n'est pas une règle ; D50 ne parle que de règles (vérificateur, V-10). Il l'attribue à `¬G` ; les routes vers `G` sont dans le même cas | N | (iii) |
| Na-4 | T80, table C, bilan | FONDÉE | `¬G` rend vraies toutes les prémisses de T80 (a), (c), (d), (d′), (d″) hors Exf ou Exe (table du vide du vérificateur), et la réciproque est la route | `G`, c. | sa phrase ; ajouter que ces routes restent informatives, et que T79 (f) est `G` récrite de même |
| Na-5 | bilan l. 63, « 1 » | FONDÉE EN PARTIE | T74 (b) par Vid et T79 (d) comptent selon le découpage ; « 3 » est trop ferme, le vérificateur trouve 1 à 3. Sa route sans prémisse vide en a deux, si l'on compte sur sa conclusion propre, « aucun inévitable », comme il le fait pour T79 (d) | `¬G` | V-14 ; Vid à la table C ; la phrase générale de Th-1 |
| Na-6 | T79, T80 | FONDÉE | même constat que V-8 ; formes faibles des deux côtés | 2 | V-8 ; les quatre formes, à encoder |
| Na-7 | D48, Fi_D | FONDÉE | la lecture qui sert `G` est offerte, sa sœur non ; M5 avait Red_D et Red_N | `¬G` | Fi_H (nom de Mo-9) |
| Na-8 | D48 | FONDÉE | on peut juger juste des outils et faux des dieux ; Fi_J ne le dit pas | N | Fi_Φ, « fiable sur `Φ` » |
| Na-9 | T83 (c), index l. 44 | FONDÉE | Exf n'est ni suffisante ni requise pour lire une preuve | N | (ii) ; T83 (c) hors de ce qui est démontré |
| Na-10 | T81 (d) | FONDÉE EN PARTIE | l'argument passe de `¬G` à « sans dessein » sans prémisse : exact. Sa réécriture garde une mesure dont Sc-9 conteste le sens | N | la prémisse nommée, le miroir écrit ; statut à la réplique |
| Na-11 | T78, D49 cas 4 | FONDÉE | 𝔑, `Fiable(c)`, `Garantit` vide : l'absence de garant va avec `G` aussi | N, c. | texte de Mo-3 |
| Na-12 | T80, comptes | FONDÉE | refaite : sans cause, donc fiable, donc causé. Ensemble, les deux prémisses équivalent à Pr dans `r` | `¬G`, c. | T80 (f), avec la mention « Pr récrite » |
| Na-13 | M6-2 (a), D46, Nb | DÉCISION RÉSERVÉE | fait : `Nombre` vient de M0 et échappe à la clause. Étendre la clause change ce qu'une observation peut dire : c'est au journal, donc à l'utilisateur | `¬G` | signaler à M6-2 |
| Na-14 | question 1, Vid | FONDÉE | « non » à la question refuse N, ou garde N et rend le vide impossible ; la question ne dit pas lequel | `¬G` | question récrite (partie 8) |
| Na-15 | coûts d'Exf, Dn, Exr ; Vrc, Sh | FONDÉE | « suspendre » n'est pas « nier » ; la négation de Vrc affirme un être nécessaire | `G` | ses trois coûts, sa glose |
| Né-1 | Min, Min_P, Min′ | FONDÉE | l'impersonnel manque ; trois routes par application directe, refaites | 2 | Min_I, Min′_P, Min′_I, avec leur refus |
| Né-2 | Min′, Vrc, Ord | FONDÉE | tromper suppose de connaître ou de viser ; modèle 1, `Connaît(a, a)`, `Erre(a)` : rien ne relie connaître et justesse | 2 | ses trois textes ; deux routes à la table D |
| Né-3 | T79 (b), T85, D49 | FONDÉE EN PARTIE | T79 (b) donne GP_F, plus que `G` : exact, l'être obtenu vise. Exf, Sds, Dn et non-H3_F n'ont pas de modèle ; mêler les lectures casse T80 (d) (𝔑, `Vise(g, c, c)`, `Erre(c)`). Son point 4 change la lecture de « personnel » : M6-10 | 2 | points 1, 2, 3 et 5 ; point 4 à M6-10 ; fondre avec V-4 |
| Né-4 | D48 | FONDÉE | même défaut que Th-2 | `G`, c. | (i) |
| Né-5 | D49, Gar_d, Gar_0 | FONDÉE EN PARTIE | l'équivoque est établie. Retirer « en tout ou en partie » n'est qu'un remède ; Th-5, Na-2 et Mo-11 la gardent et la chiffrent | 2 | Cg inscrite ; le reste à la réplique |
| Né-6 | T80, l. 189 ; Sds | FONDÉE | V-8 ; Exfc, Sds_c, Dn et NF, Sds, Lim_F1c refaites. Le mot « sœur exacte » est de trop : `¬G` rend Dv vraie, `G` ne rend pas Sds_c vraie | 2 | Sds_c ; T79 (b′), T80 (h) ; son texte sur (c) |
| Né-7 | NF, l. 169 | FONDÉE | modèle 1, `Fiable(a)`, sans `Connaît`, `Choisit` ni `Vise` : un nécessaire impersonnel est fiable | N | « un être nécessaire qui ne juge rien est exclu » ; Lim_J |
| Né-8 | refus de Min′, Vrc, Ord, Dv | FONDÉE | nier « s'il existe un être nécessaire, `P` » affirme un être nécessaire : coût métaphysique, dit clairement à Gar_0 seul | N, c. | la même phrase à chaque refus de cette forme |
| Né-9 | T81 (d) | FONDÉE | 𝔑, `Vise` vide : l'origine sans dessein va avec `G` | `¬G`, c. | « d'une origine sans dessein », et non « de `¬G` » |
| Né-10 | T82 (c) ; T78 (b) | FONDÉE | même constat que Na-3 | N | (iii) |
| Né-11 | T75 | FONDÉE | refaites : sans cause dans aucune situation (K_c, l. 109) et sans contingence dans `r` (Pr_c), l'abstrait est nécessaire ; et H2_s contre K_a | 2, c. | T75 (a″), (b″) ; K_a et son refus |
| Né-12 | D45, T9 | FONDÉE EN PARTIE | `Porte` suppose déjà M6-1 (a), et T9 vaut si aucun nom ne désigne la logique. Que H1_d soit « la lecture littérale » de l'utilisateur n'est pas établi : c'est M6-3 | `G` | H1_d inscrite, sans le mot « littérale » |
| Né-13 | Sv, `¬`Vid | FONDÉE | « la situation vide comprise » en suppose une ; `¬`Vid affirme Sv, donc `¬G` (V-12) | 2 | « s'il y en a une » |
| Né-14 | index l. 40 | FONDÉE | même défaut que Th-12 | `G`, c. | texte de Th-12 |
| Né-15 | question 9 ; coût d'Exf | FONDÉE | « presque toujours » n'est pas Exe ; « le plus lourd » pèse | N | question récrite ; mot retiré |
| Sc-1 | T83, index l. 44, bilan | FONDÉE | suivre une preuve et être fiable sont indépendants | N | (ii) ; la phrase au registre |
| Sc-2 | D50, T82 | FONDÉE EN PARTIE | « établies ou admises », et la règle confondue avec la raison : fondés. La « prémisse en amont » : T82 (b) tient si l'on lit la chaîne comme une seule démonstration, ce que fait le vérificateur ; D50 ne dit pas laquelle | N | les deux premiers points ; une phrase à D50 sur la chaîne |
| Sc-3 | D49, D50, index l. 43 | FONDÉE | qu'un être garantisse ma raison ne demande pas que je l'établisse ; le cercle n'est que dans l'établissement | 2 | « *établir* la fiabilité par ce qu'elle a établi est un cercle », des deux côtés |
| Sc-4 | T83 (d) ; Exf, Exr | FONDÉE | si « aucun jugement n'est juste » est le seul énoncé jugé, aucune valeur ne lui convient. **Contre le vérificateur**, qui dit (d) valide | N | texte de Sc-4 ; relire Exr, Exf et le bilan, qui renvoient à (d) |
| Sc-5 | T83 (a) | FONDÉE | une prémisse peut manquer de nom et être entraînée ; L19 (a), (b) prouve ce que l'absence d'un mot ne prouve pas | N | preuve par L19 |
| Sc-6 | D48 | FONDÉE | même défaut que Th-2 | `G` | (i) |
| Sc-7 | D48, tableau | FONDÉE | Fi_R se dit de règles, Fi_J de choses, Fi_E d'une établissabilité | N | colonne « se dit de » |
| Sc-8 | T77, T78 | FONDÉE EN PARTIE | T78 (a) à (c) ne parlent pas de `Garantit` : 𝔑, `Connaît(g, g)`, `Fiable(c)`, `Garantit` vide. « Non formulé » pour l'égalité des charges, contre « non démontré » : réplique | N | « T78 donne une chose fiable, non un garant » |
| Sc-9 | T81 (d) | FONDÉE EN PARTIE | T7 : la comparaison n'a pas de sens dans un modèle. Mais « si `¬G`, peu probable », pris seul, en a un ; il y manque une prémisse | N | le miroir écrit ; le statut à la réplique |
| Sc-10 | index l. 46-51, bilan | FONDÉE | 12 et 10, 10 et 8 selon le découpage (vérificateur) ; la troisième colonne mesure la forme de `G` | N | partie 2 |
| Sc-11 | table B, T80 (d′) | FONDÉE | trois routes refaites ; Exe sert aussi `G` | 2 | T79 (f), (g) ; Uf en remarque, T80 (g) |
| Sc-12 | l. 66, T79 | FONDÉE | M5 inscrit Dép_F ; M6 mentionne Gar_F sans refus ni route ; route contrôlée | `G` | Gar_F, T79 (a′) |
| Sc-13 | motifs, question 7 | FONDÉE | `{a, b} / {a, c}` (v) | `¬G` | (v) |
| Sc-14 | question 9 | FONDÉE | Exe demande la moitié, la question « presque toujours » | `G` | question récrite |
| Sc-15 | M6-8, question 11 | FONDÉE | admettre Exf sans Exe retire une prémisse aux routes par la fiabilité, et non à celles par l'erreur | `¬G` | poser les deux ensemble ou aucune |
| Sc-16 | index l. 38, T72, table A | FONDÉE | Vid ne donne `¬`Sv qu'avec N ; Sv est une hypothèse du registre, de provenance « Utilisateur » (l. 63). Le brouillon présente comme un sens de mot ce qui oblige à choisir entre un axiome et elle | `¬G` | « c'est refuser N, ou, si l'on garde N, dire que le vide total est impossible » |
| Sc-17 | Dn, Sh ; T79 (b) | FONDÉE EN PARTIE | même témoin, « ordinaire » d'un côté, cher de l'autre. Écrire « léger » aux deux, ou « tout le poids sur Dn », reste une pesée | 2 | même phrase aux deux, sans adjectif |
| Sc-18 | Min, l. 155 | FONDÉE | Min′ a un motif et sa critique, Min ni l'un ni l'autre | `¬G` | motif allégué, et ce qu'il ne montre pas |
| Sc-19 | Rj, l. 177 | FONDÉE | « exiger la fiabilité établie » et « sans elle, rien n'est établi » sont deux énoncés ; nier l'un laisse l'autre | N | Rj1, Rj2 |
| Sc-20 | NF, M6-4 (b), Gar, scripts | FONDÉE EN PARTIE | NF : fondé (Né-7). Motif de M6-4 (b) : contrainte 5 et non 9, fondé. Scripts non versés : fondé. « Gar presque gratuite » : non, 𝔑, `Fiable(c)`, `Garantit` vide la rend fausse | N | les trois premiers |
| Mo-1 | D48 | FONDÉE | même défaut que Th-2 | `G` | (i) |
| Mo-2 | T83 (c), index | FONDÉE | même constat que Sc-1 | N | (ii) |
| Mo-3 | T78, D49 | FONDÉE | les modèles communs de T78 tombent dans le cas 4 : le pont donne une chose fiable, pas une garantie | N | son texte sur la quatrième option |
| Mo-4 | T82 (c) | FONDÉE | même constat que Na-3 | N | (iii) |
| Mo-5 | D48, index | FONDÉE | un compte de réussites n'autorise pas ; rien ne passe de « juge juste » à « a droit de juger » | N | une phrase ; Fi_N en remarque |
| Mo-6 | L19 (c), M6-8 (b) | FONDÉE | Exf et V_R donnent Exb ; T65 (a) et T66 (a) s'ouvrent ; routes refaites | 2 | V_R et son refus ; T79 (i), T80 (i) |
| Mo-7 | questions 7, 9, 10 | FONDÉE | 7 : modèle de (v). 9 : modèle 1, six faux sur dix. 10 : « notre » raison, là où Gar_d et Dv disent « toute » | 2 | questions récrites |
| Mo-8 | bilan, index, T75 (e) | FONDÉE | T75 (e) dit « n'entraîne pas », le bilan « n'est pas » | `G` | « n'oblige pas à compter une chose de plus, ni ne l'interdit » ; En_V, T75 (h) |
| Mo-9 | Fi_D | FONDÉE | même constat que Na-7 | `¬G` | Fi_H |
| Mo-10 | Vrc | FONDÉE EN PARTIE | 𝔑, `Connaît(g, g)`, `Mauvais(g)`, `Erre(c)` : connaître n'empêche pas d'errer. Que la prémisse manquante soit *morale* n'est pas montré ; Né-2 en voit une autre | N | Vrc_B et sa route ; « non probant » ; le motif à la réplique |
| Mo-11 | Gar_n, Gar_0 | FONDÉE | nier Gar_n, c'est dire qu'une chose non nécessaire *contribue*, non qu'elle suffise | 2 | son texte de refus ; Gar_N |
| Mo-12 | bilan, « la fiabilité n'y travaille pas » | À TRANCHER PAR LA RÉPLIQUE | aucun critère écrit : fondé. La liste change selon le critère ; celui de M5 fait travailler `Fiable` en T80 (e), l'autre non | N | critère à choisir (E-15), puis la liste |
| Mo-13 | D44, fiches | FONDÉE | valoir, exister et obliger sont trois ; une règle vraie n'ordonne rien par elle-même | N, c. | une phrase à D44 |
| Mo-14 | question 12 | FONDÉE | Rj dit ce qui est établi, non ce qu'il faut faire | N | question récrite |
| Mo-15 | D49, D45 | FONDÉE EN PARTIE | la mesure doit être dite. Mais il concède que le premier motif contre `Vient` ne vaut pas ici | N | dire en D49 pourquoi le mot est pris premier |
| Mo-16 | T81 (d) | FONDÉE | passer de « peu probable » à « ne t'y fie pas » demande une règle ; elle n'est pas inscrite | N | la règle nommée ; statut selon Sc-9 |
| Mo-17 | T80 | FONDÉE | même constat que Na-4 | `G` | celle de Na-4 |
| Mo-18 | Exr | FONDÉE | il s'appuie sur T83 (d), que Sc-4 défait : la contradiction n'est pas démontrée | N | « contradiction performative, si l'on parle de ce refus même » |
| Mo-19 | hypothèses, bilan | FONDÉE | « le plus lourd » et « léger » pèsent, et M9 doit peser | `G` | mots retirés |
| Mo-20 | bilan, appuis manquants | FONDÉE | liste incomplète des deux côtés | N | sa liste, augmentée des hypothèses nouvelles |
| V-1 | résultats l. 24 | FONDÉE | `Fiable(x)` entraîne `E(x)` : la chose doit exister dans la situation | N | son texte |
| V-2 | résultats l. 24, 30, 227 | FONDÉE | vrai des routes, non des résultats qui affirment un modèle | N | son texte |
| V-3 | D48, hypothèses l. 131 | FONDÉE EN PARTIE | le défaut est confirmé ; « le dire » ne suffit pas (i) | `G` | la définition corrigée |
| V-4 | D49, l. 101 | FONDÉE | 𝔑, `Garantit(g, c)`, `Garantit(c, c)`, `Connaît(c, c)` : aucun des quatre cas ne vaut | N | son texte, fondu avec Né-3 |
| V-5 | résultats l. 34, 38 | FONDÉE | pour `a = a`, D18 écarte aussi la base vide | N | « au plus une base » |
| V-6 | T75 (d), hypothèses l. 75, 119 | FONDÉE | `{a} / {a}`, `K(a)` dans une seule : la sorte change | N | K_s |
| V-7 | T75 (f), l. 89, 91 | FONDÉE | des jugements peuvent contenir le nom ; la preuve doit les fixer d'abord | N | son texte |
| V-8 | l. 189 | FONDÉE | (vi) | N | son texte |
| V-9 | T81 (a), (b), l. 193 | FONDÉE | l'indépendance vaut des énoncés sans aucun mot de M6, non sans le mot « fiable » seul | N | son texte |
| V-10 | T82, l. 203, 209 | FONDÉE | (iii) | N | son texte, et le troisième cercle nommé |
| V-11 | T82 (d), Rj, bilan l. 39 | FONDÉE | une suite sans premier établissement échappe à la preuve | N | son texte |
| V-12 | table A | FONDÉE | quinze refus omis : quatorze vers `¬G`, un vers `G` | `¬G` | ses sept lignes |
| V-13 | table C | FONDÉE | équivalences manquantes des deux côtés | 2 | son texte |
| V-14 | bilan l. 63, index l. 48 | FONDÉE | le compte dépend du découpage | `¬G` | « 1 à 3, selon le découpage » |
| V-15 | bilan l. 95 | FONDÉE | la cause au sens de Pc est exigée | N | « devient, avec Pc, Fidep » |

#### Ce qui est rejeté

- **Th-1**, « la colonne d'existence ne résiste pas mieux ». Dans une situation unique et vide, `G` est fausse ; toute route vers `G` y a donc une prémisse fausse, Pd_F et K_F comprises.
- **Th-3** et **Né-6**, le mot « exact » pour les sœurs de T79 (a), (b), T80 (b). Seule la paire (c) l'est.
- **Th-10**, « la quatrième ne prétend rien donner ».
- **Na-5**, « 3 » comme compte ferme, et sa route « sans prémisse vide ».
- **Na-3**, l'effet au seul profit de `¬G`.
- **Né-3**, point 4, et **Né-12**, « lecture littérale » : ils trancheraient M6-10 et M6-3.
- **Sc-2**, T82 (b) « sans fondement » : le vérificateur la tient, à une lecture de D50 qui n'est pas exclue.
- **Sc-17**, « léger » écrit deux fois. **Sc-20**, « Gar presque gratuite ».
- **Mo-10**, « la prémisse cachée est morale ». **Mo-15**, `Vient` refusé « pour le même défaut ».
- **V-3**, « le dire, sans changer la définition ».
- Tout ce qui trancherait ici M6-2 (Na-13), M6-3 (Né-12), M6-6 (Sc, Mo) ou M6-10 (Né-3).

#### Où les membres se contredisent

| Point | D'un côté | De l'autre | État |
|---|---|---|---|
| La colonne d'existence | à retirer (Th-1) | elle mesure `G` (Sc-10), ou à garder (Mo-20) | elle mesure la forme de `G`, non un camp (partie 2) |
| « En tout ou en partie » | à retirer (Né-5) | à garder et à chiffrer (Th-5, Na-2, Mo-11) | réplique |
| La quatrième option | ne doit rien (Th-10) | doit Exf (Na-11, Sc-8, Mo-3) | le fait est pour les trois |
| T81 (d) et l'égalité des charges | « non formulé » (Sc) | « non démontré » (Th, Na, Né, Mo) | réplique |
| Infini, justes et faux mêlés | fiable si les faux sont en nombre fini (Th) | `Erre` (Mo) ; non classé (Na, Né, Sc) | réplique |
| Le seuil | (a), plus de la moitié (Th, Na, Né) | (c), non fixé (Sc, Mo) | M6-6 |
| Le sens de « personnel » | chaque lecture (Né) | lecture K (les quatre autres) | M6-10 |
| « Léger » | l'écrire aux deux (Sc-17) | le retirer (Th-13, Na-15, Mo-19) | retiré : c'est une pesée |
| Ce qui « travaille » en T80 (e) | la fiabilité travaille (Mo-12) | elle n'y travaille pas, c'est Pr (Na-12, de T80 (f)) | réplique, critère à dire |
| Ce qui manque à Vrc | une prémisse morale (Mo-10) | un lien entre connaître et justesse (Né-2) | réplique |
| Rj | niée (Th, Na, Mo) | écartée (Né) ; ni tenue ni niée (Sc) | positions |

**Un membre contre le vérificateur.**

| Point | Membre | Vérificateur | Qui a le fait pour lui |
|---|---|---|---|
| Infini et `Erre` | changer la définition (les cinq) | le dire (V-3) | les membres : le mot tranche encore, une fois dit |
| T83 (d) | paradoxe (Sc-4) | valide | le sceptique : cas d'un seul énoncé jugé, aucune valeur |
| T83 (a) | preuve insuffisante (Sc-5, Th-9) | valide par les mots | l'énoncé est juste ; la preuve est à remplacer par L19 |
| T82 (b) | non couverte par D50 (Sc-2) | valide, chaîne entière lue comme une preuve | plutôt le vérificateur ; D50 doit le dire |
| T81 (d) | non formulé (Sc-9) | non tranché, pas de mesure | partagé, réplique |
| Prémisses vides vers `G` | 3 (Na-5) | 1 à 3 | le vérificateur |
| L19 (b), (c), T72, T75 (d), T81 (a), (b) | tenus sans objection (Sc, Né, et Mo en partie) | inexacts à la lettre (V-1, 2, 5, 6, 9) | le vérificateur, modèles à l'appui |

### 2. L'asymétrie

**Ce que chacun dit.** Le formalisateur : dix routes vers `G`, dix vers `¬G` ; une seule route vers `G` a une prémisse que sa conclusion rend vraie, dix vers `¬G` ; dix routes vers `G` affirment une existence, six vers `¬G`. Le vérificateur : 10 et 10 exact, ou 12 et 10, ou 10 et 8 ; 1 à 3, et non 1 ; 10 et 6 exact. Le théiste et le sceptique : retirer le tableau, ou deux de ses colonnes. Le naturaliste : le corriger. Le moraliste : garder l'existence, compléter la liste des appuis manquants.

| Mesure | Brouillon, `G` / `¬G` | Vérificateur | Ce qui la fait varier |
|---|---|---|---|
| Routes | 10 / 10 | 10 / 10 ; 12 / 10 si les trois départs de T74 (b) comptent à part ; 10 / 8 si T80 (d), (d′), (d″) n'en font qu'une | le découpage |
| Une prémisse que la conclusion rend vraie | 1 / 10 | 1 à 3 / 10 | le découpage, et la forme choisie |
| Une prémisse d'existence | 10 / 6 | 10 / 6 | la forme de `G`, en partie |
| Table A : refus qui servent un camp | 16 / 2 | 17 / 16 | quinze refus omis |

**Établi.**

1. Les nombres du brouillon, une fois corrigés, sont vrais *des routes telles qu'écrites* (vérificateur).
2. **Le compte des prémisses vides mesure l'écriture, des deux côtés.** Toute route de `Γ` et `P` vers `X` reste valide si l'on écrit « si non-`X`, `P` » à la place de `P`, et `X` rend vraie cette forme (Th-1 ; déjà montré en M5, partie 2). Vers `G` : Pd_F, K_F, Gar_F, Sds_F, Ver_F. À l'inverse, Fidep et Fsc donnent `¬G`, et `¬G` ne rend vraie ni l'une ni l'autre.
3. **Le compte des existences mesure en partie la forme de `G`.** `G` affirme qu'un être existe ; dans une situation unique et vide, elle est fausse ; toute route vers `G` a donc une prémisse que le vide rend fausse. `¬G` n'a pas cette charge. Le naturaliste n'y gagne pas un appui : les quatre routes vers `¬G` qui s'en passent demandent autre chose, un énoncé général que rien n'appuie.
4. **Un reste de forme subsiste**, comme en M5. `¬G` rend vraies *ensemble* les deux prémisses de garantie de T80 (a) ; `G` rend vraie Gar_F, non Gar_n (𝔑, `Fiable(c)`, `Garantit(c, c)`). Le miroir pris à la lettre, Exf, Gar et Gar_0, ne donne pas `¬G` : même modèle (vérificateur).
5. **Cinq routes vers `¬G`, et T79 (c) et (f) vers `G`, sont leur conclusion récrite** dès qu'on accorde Exf ou Exe (Na-4). Le brouillon ne le dit que de T79 (c).
6. Table A : 17 et 16. Le brouillon lisait 16 et 2 ; l'écart de quatorze venait d'omissions, non des énoncés.
7. Deux des routes que les membres ajoutent vers `¬G` sans prémisse vide, T80 (f) et (g), équivalent à Pr dans `r` ou l'entraînent. Elles ne donnent à `¬G` rien que Pr ne donnait déjà.

**Non établi.**

- Que les charges soient égales, ou inégales. Aucun de ces nombres ne mesure une force.
- Qu'un camp soit mieux appuyé. Aucun membre ne donne d'appui, pris hors de sa conclusion, à Gar_n, Sds, Dn ou Min ; aucun n'en donne à Gar_d, Gar_0, Dv, Sh, Vrc, Ord ou NF. Chacun le dit des siennes.
- Que la liste des routes soit complète. Le premier tour en a ajouté vingt ; un autre lecteur en trouverait d'autres.

**Texte demandé**, à la place du tableau de l'index (l. 46-51) : « Ce module écrit des routes vers `G` et des routes vers `¬G`. Leur nombre dépend du découpage. Le nombre de prémisses que la conclusion rend vraies dépend de l'écriture : toute route se récrit ainsi. Toute route vers `G` affirme quelque part une existence, parce que `G` en affirme une. Rien de cela ne dit quel camp a raison. Aucune prémisse propre à ces routes n'a reçu d'appui, d'aucun côté. » Le tableau corrigé peut rester au bilan.

**À éprouver.** Le procédé du point 2 sur les dix routes (E-2) ; le point 4 sous les noms Gar_F et Gar_n (E-3) ; le point 5 sur T79 (f), selon que Tri_0 et Ver_F sont ou non le même énoncé (E-1, E-13).

### 3. Les onze décisions, positions des cinq membres

Rien n'est tranché ici. « Am. » : avec amendement. **L'accord des cinq n'est pas un argument** : (a) est souvent l'option qui ne décide rien.

| N° | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| M6-1, valoir et exister | (a) | (a) | (a), am. : « s'il y en a une » | (a), lecture de travail | (a), am. : ajouter « obliger » |
| M6-2, mots de M6 dans bases et observations | (a), lecture de travail, intérêt déclaré | (a), am. : `Nombre` aussi | (a) | (a), lecture de travail | (a), lecture de travail |
| M6-3, sens de H1 | (a), am. : H1_c | (a) | (a), am. : H1_d | (a) | (a) |
| M6-4, « abstrait » | (a) | (a) | (a) | (a), motif corrigé | (a) |
| M6-5, « fiable » | (a), am. : Fi_E, Fi_Φ, Fi_I | (a), am. : Fi_H, Fi_Φ | (a), am. : l'infini | (a), am. : « se dit de » | (a), am. : Fi_H, Fi_N |
| M6-6, seuil | (a), am. : l'infini | (a), am. : `Erre` | (a) | **(c)** | **(c)**, un paramètre `k` |
| M6-7, « garantir » | (a), am. : coûts de « en partie » | (a), am. : `Assure` | (a), am. : sans « en tout ou en partie » | (a), am. : distinct d'établir | (a), am. : Mo-11, Mo-15 |
| M6-8, Exf | (a) | (a) | (a) | (a), am. : ce qui est présupposé, à part | (a) |
| M6-9, Rj | (a) | (a) | (a) | (a), am. : Rj1 et Rj2 | (a), niée |
| M6-10, « personnel » | (a) | (a) | **(b)** | (a) | (a), am. : Vrc_B |
| M6-11, maths | (a) | (a) | (a) | (a) | (a) |

**Ce que chaque option sert**, au sens (r) quand il est nu, « à part » quand l'effet passe par une hypothèse inscrite après. Seulement là où un fait le montre.

| N° | Option | Effet montré |
|---|---|---|
| M6-1 | (a) | garde N et la situation vide compatibles ; laisse T10 ouverte à `¬G` (le naturaliste le déclare) |
| | (b), (c) | servent `G` à part : En ou Vid rend le vide impossible, donc `¬`Sv ; T10 perd sa prémisse |
| M6-2 | (a) | restreint les l. 74 et 104 du journal, comme M5-8 ; tient T81 (a) à (c). Fait de Na-13 : `Nombre` lui échappe |
| | (b), (c) | rouvrent T81 ; aucun camp montré |
| M6-3 | (a) | aucun effet : les lectures restent séparées |
| | (b), (c) | servent `G`, à part : départ de T74 (a) ou (b) |
| | (d) | rend H1 fausse par le mot : N donne la validité partout, base vide |
| M6-4 | (a) | aucun effet |
| | (b) | sert `G` par le mot, dès qu'un abstrait existe ; second nom de « nécessaire » (contrainte 5) |
| | (d) | donne K_c, une des trois prémisses de T75 (a) |
| M6-5 | (a) | aucun effet, si Fi_D et Fi_H sont écrites ensemble |
| | (c) | sert `G`, à part : Sds devient vraie par le mot. Sa sœur, « issue sans dessein », servirait `¬G` de même |
| | (d) | rend Exf hors d'atteinte sans prémisse sur la fiabilité |
| M6-6 | (a) | telle quelle, fait errer l'infini (i) : profite à T80 (d) à (d″) |
| | (b) | « tous justes » : allège Exe, alourdit Exf et Vrc ; un seuil bas ferait l'inverse. Effet net sur T80 (d) non tranché |
| | (c) | aucun effet ; Exf et Exe deviennent des familles d'énoncés, et qui en affirme un doit dire son seuil (Sc) |
| M6-7 | (a) | aucun effet |
| | (b) | Gar devient, avec Pc, Fidep, qui sert `¬G` avec NF et `G` par le lot (V-15) |
| | (c), (d) | (c) Gar devient Sds, Gar_n devient Dn : T79 (a) et (b) se confondent. (d) garantir devient établir, donc cercle des deux côtés |
| M6-8 | (a) | aucun effet |
| | (b) | retire une prémisse à refuser à T79 (a) à (d) et à T80 (a), (c) ; non à T80 (d) à (d″), qui partent d'Exe (Sc-15). Avec V_R, donne Exv (Mo-6). Son motif, le « présupposé commun », tombe (ii) |
| M6-9 | (b) | arrête tout, sous la condition de V-11 |
| M6-10 | (a) | les routes de Vrc et d'Ord ne valent que pour Pers_K |
| | (b) | les étend, si la lecture est la même partout ; met d'accord D49 et T79 (b) |
| M6-11 | (a), (b) | aucun effet montré sur `G` |

**Ce que l'arbitrage provisoire doit savoir.**

- M6-2 (a) porte sur une clause du journal. M5-8 et M4-2 (a), de même forme, ont été tenues pour « lecture de travail », non arbitrées comme clause. Le théiste, le sceptique et le moraliste demandent le même statut.
- M6-6 : (a) et (c) dépendent d'un défaut à corriger d'abord, l'infini. Une fois `Erre` corrigé, (a) ne sert plus un camp par le mot.
- M6-8 et question 11 : admettre Exf seule n'est pas neutre pour qui part de l'erreur (Sc-15).
- M6-10 : la contradiction entre D49, cas 2, et T79 (b) demeure sous (a) ; elle disparaît sous (b), ou avec V-4 fondu à Né-3.

### 4. Positions et coûts

Tel que chacun l'a écrit. Types du protocole : contradiction logique, éventuellement performative ; coût métaphysique ou épistémique ; coût existentiel, pertinent et non probant.

**Théiste.** Une seule route, celle du lot (L7), hors de M6.
- *Assume* Exr, Exf comme hypothèse, Pd sous la lecture H1_c. *Nie* Po_c (métaphysique), En (métaphysique), NecK pour les nombres et les lois (métaphysique), K_e pour les mêmes (épistémique), Min′ (épistémique), H1′ (« aucun coût trouvé »), Rj (épistémique).
- *Écarte* Vrc, Dv, Dn, Tri, NecK des autres abstraits. *Suspend* Gar, Gar_n, Gar_N, Gar_d, Gar_0, Sds, Sh, Sh_0, Dv_n, Exe, Exfc, Exfs, NF, Fidep, Fsc. *Position non prise* : Po_n, Mth, K_i, K_c, K_0, K_p, K_t, Or_Fi, Or_Er.
- *Coût le plus lourd, d'après lui* : épistémique. Il tient `G` et ne peut pas dire que Dieu garantit notre raison.
- *Mal classés* : Min′ niée affirme un être nécessaire, donc coût métaphysique (Né-8) ; H1′ niée sans coût dit doit en recevoir un, ou une raison.

**Naturaliste.** Aucune route de M6 tenue.
- *Accepte* N ; *assume* Nb. *Nie* K_e pour les nombres et Rj (épistémiques).
- *Suspend* Exr, Exf, Exfc, Exfs, Exe, Exh, Vid. *Écarte* les lectures de H1, En, Po_n, Po_c, Mth, Gar, Gar_n, Sds, Dn, Sh, Tri, Min, Min_P, Fidep, Or_Fi, Or_Er. Il ne compte pas comme appui ce que `¬G` rend vrai.
- *Coût le plus lourd* : épistémique. Il ne peut pas dire fiable la raison qui écrit ses preuves.
- *Mal classé* : rien de net. S'il venait à nier Min, il affirmerait `¬G`, qu'il tient déjà.

**Nécessitariste.**
- *Assume* M6-1 (a) et Lim_J. *Tient*, sans l'employer, Exf, Exr, et Fidep par conséquence (métaphysique).
- *Nie* NF, Min_P, Min′, Min′_I, Exfs, Or_Fi, K_e pour les nombres ; et des conjonctions, dont Exe et Ord, Sds et Dn, Gar_d et Gar_0. *Écarte* En, Gar et ses variantes, Cg, Sds, Dn, Dv, Sh, Exfc, Exh, Tri, Ord, Exe, Or_Er, Rj. *Position non prise* : H1 et ses lectures.
- *Coût le plus lourd* : épistémique, trois thèses non-H3 et Lim_J sans route. S'y ajoute un coût existentiel, non probant.
- *Mal classés* : Min_P niée est dite épistémique ; par sa propre règle (Né-8), la nier affirme une chose fiable et l'absence d'un être nécessaire personnel, ce qu'il tient d'ailleurs. Exfs niée est dite épistémique, et Fidep, sa négation, métaphysique : un même énoncé, un seul type.

**Sceptique.** *Suspend* tout, ne nie rien ; ne tient ni Rj1 ni Rj2.
- Coûts : épistémiques (Exf, Exe, Exr, garant, H1) ; existentiel, non probant : ne pas savoir si l'on peut se fier à sa raison.
- *Mal classé* : « nier Exr, contradiction performative » suppose que « juger » se dise du refus lui-même. Son propre Sc-4 et D47 l'écartent ; à écrire sous condition.

**Moraliste.**
- *Assume* Np et Exr. *Nie* Rj (épistémique). *Écarte* tout le reste, négations comprises.
- *Coût le plus lourd* : Np, épistémique : dire d'où vient une norme sans l'appuyer sur `G` ni sur `¬G`.
- *Mal classés* : Pd, NecK, Po_c, K_0, Vid, En et En_V, écartées sans être niées, portent un coût dit métaphysique. Écarter sans nier est épistémique (règle de M4).

### 5. Réponses à la question laissée par M5

M5 demandait : la valeur est-elle une chose de plus ? M6 pose le parallèle : la logique est-elle une chose qui existe ?

| Membre | La valeur | La logique |
|---|---|---|
| Théiste | position non prise dans son texte de M6 | non : une loi est un énoncé qui vaut. Sa validité tient à l'être nécessaire, s'il existe (H1_c) |
| Naturaliste | n'en admet aucune comme chose ; « il n'y en a pas » : position non prise | non : elle vaut partout, sans être une chose |
| Nécessitariste | position non prise | validité sans objet ; H1 elle-même : position non prise |
| Sceptique | accepte T75 (e), « n'entraîne pas » ; l'existence de valeurs est suspendue | accepte M6-1 (a) comme lecture de travail ; H1 suspendue |
| Moraliste | « non démontré, dans les deux sens » ; écarte En_V et sa négation | position de M6-1 (a) ; écarte En |

**Ce qui est établi.** « Ceci est bon » n'entraîne pas qu'une valeur existe (T75 (e)) ; « ceci est valide » n'entraîne pas qu'une loi existe (T72 (b)). Ni l'un ni l'autre ne dit que la valeur, ou la loi, *n'est pas* une chose. Le brouillon garde cette réserve pour la logique et la perd pour la valeur (Mo-8).

**Où le parallèle s'arrête** (Mo-8, refait). N dit que la logique vaut partout ; aucun axiome ne dit qu'une chose ait une valeur. En nie donc à elle seule la situation vide, En_V non : modèle 2, `Bon(a)`, `Valeur(a)`. Et Nb exclut les nombres comme choses ; rien d'inscrit n'en fait autant pour les valeurs.

**Texte demandé**, au bilan et à l'index : « Dire qu'une chose est bonne n'oblige pas à compter une chose de plus, et ne l'interdit pas. De même pour la logique. »

### 6. Le moraliste double-t-il le sceptique ?

**Par les objections, à moitié.** Sur ses vingt objections :

| | Nombre | Lesquelles |
|---|---|---|
| Déjà faites par le sceptique | 8 | Mo-1, 2, 3, 4, 7, 14, 18, 19 |
| En partie | 3 | Mo-5, 16, 20 |
| Non faites par le sceptique | 9 | Mo-6, 8, 9, 10, 11, 12, 13, 15, 17 |

Parmi ces neuf, trois ont été faites par un autre membre (Mo-9 par Na-7, Mo-11 par Th-5 et Na-2, Mo-17 par Na-4). Propres au moraliste dans toute la population : Mo-6 (V_R, la fiabilité comme bien), Mo-8 (En_V), Mo-12, Mo-13 (obliger), Mo-15, la part de Mo-5 sur le droit, et Vrc_B de Mo-10.

**Par les positions sur `G`, oui.** Aucune différence sur les hypothèses qui mènent à `G` ou à `¬G` : il le dit lui-même, et je n'en trouve pas. Même choix à M6-6, (c).

**Ce qui les sépare :** Np, assumée par l'un, suspendue par l'autre ; Exr, assumée contre suspendue ; Rj, niée contre ni tenue ni niée. Aucune des trois ne touche `G`.

**Constat.** Le moraliste apporte à M6 des prémisses que personne d'autre n'écrit, toutes de valeur ou de norme ; il n'y apporte pas une position de plus sur la question du module. Je ne propose rien quant à sa présence : c'est à l'utilisateur.

### 7. Effet sur M0 à M5

**Aucun statut à changer.** Le vérificateur le constate pour T5, T8, T9, T12, M5-4 et M5-8.

- **« DÉMONTRÉ »** : le sens du mot ne change pas ; une phrase du registre le dit (ii). Un résultat démontré est vrai dans tout modèle de ses prémisses, que quelque chose y raisonne ou non (T83 (b)).
- **T9** reste vraie sous la condition qu'aucun nom ne désigne la logique comme chose ; M6-1 (a) la remplit. À écrire en renvoi (Né-12).
- **T10** (`¬G` par la situation vide) garde sa prémisse sous M6-1 (a). Vid la lui ôterait, si l'on garde N.
- **T5 et T8** ne seraient rouvertes que par M6-1 (c) prise contre N. Personne ne la tient.
- **Table A de M5** : deux refus omis, `¬`Or_B et `¬`Or_M. Rien de faux ; deux lignes à ajouter, au même titre que V-12 ici.
- **L19 (c)** transporte les routes de M5, non ses résultats d'indépendance (V-2). Tout renvoi de M6 à T67 passe par L19 (b).
- **M0, l. 56 du journal** : la phrase de l'utilisateur sur le néant est l'objet de la question 1. Sv en est tirée, et le registre (l. 63) la dit de provenance « Utilisateur » ; c'est une hypothèse, non un énoncé admis. Aucune des deux lectures de sa phrase n'est à lui attribuer avant sa réponse.

### 8. Les questions de la réplique

**Au théiste.**
1. Tes « miroirs exacts » (Th-3) : `¬G` rend vraies Dv_n et Sh_0 ensemble ; que rend vrai `G` en T79 (b) ? Gardes-tu le mot ?
2. « En partie » : quand tu dis Gar ou Gar_n, parles-tu de contribuer ou d'assurer ? Les deux au même sens (Na-2, Né-5) ?
3. Gar_n, Gar_N, Sds, Dn : un appui qui ne soit pas déjà `G` (Na, Sc) ? Sinon, dis-le en une ligne.
4. Vrc : est-ce parce qu'il connaît, ou parce qu'il est bon (Mo-10, Né-2) ? Tiens-tu qu'un être nécessaire bon ne laisserait pas errer ?
5. La quatrième option de D49 affirme une chose fiable (Na-11, Sc-8, Mo-3). Que reste-t-il de Th-10 ?
6. L'infini mêlé : pourquoi « fiable sauf un nombre fini de faux », et non « non classé » ?
7. T81 (d) : ton second argument, la perte d'un appui, demande une règle. Laquelle ? Tient-elle contre T7 (Sc-9) ?
8. Min′ niée affirme un être nécessaire : reclasses-tu ce coût (Né-8) ? Et quel coût donnes-tu à nier H1′ ?
9. La colonne d'existence : que réponds-tu au cas de la situation unique et vide ?

**Au naturaliste.**
1. « 3 » ou « 1 à 3 » (V-14) ? Et ta route sans prémisse vide en a deux, comptée sur sa conclusion propre.
2. Gar_d, Dv, Sh ou Sh_0 : lesquelles tiens-tu, et avec quel appui qui ne soit pas « aucun être nécessaire n'existe » (Th) ?
3. Tri : un appui, qui ne soit pas la seule survie (Né, Sc, Mo) ? Un jugement utile et faux survit aussi.
4. T80 (f) est Pr récrite. Tu suspends Pr : la tiens-tu pour une route à compter ?
5. T80 (e) : la fiabilité y travaille-t-elle ? Quel critère (Mo-12) ?
6. T81 (d) : ta réécriture garde-t-elle un sens si l'on admet Sc-9 ? Sinon, quel statut ?
7. Fi_H : gardes-tu ce nom, le théiste ayant pris Fi_S pour autre chose ?
8. « Il n'y a pas de valeurs » : position à prendre ou à suspendre, avec son coût.

**Au nécessitariste.**
1. Retires-tu « en tout ou en partie », ou suffit-il de chiffrer le coût (Th-5, Na-2, Mo-11) ? Donne un énoncé que le retrait change.
2. Ord : quel lien entre un être nécessaire sans connaissance et la justesse d'un jugement (Th, Sc, Mo) ? Ton objection à Vrc vaut-elle contre elle ?
3. T79 (b) et ta route T80 (b″) : gardes-tu non-H3_F si Dn est accordée ?
4. Min_P et Exfs niées : reclasses-tu ces deux coûts selon ta règle Né-8 et la négation de Fidep ?
5. H1_d : retires-tu « lecture littérale » ? Sinon, quelle preuve que c'est celle de l'utilisateur ?
6. M6-10 (b) : V-4 fondu à Né-3 suffit-il, sous (a) ?
7. T75 (a″) : tu tiens Pr_c. Admets-tu un abstrait ici ? Si oui, il est nécessaire, et `G` vraie par lui.
8. La valeur, H1 et ses lectures : position, ou « suspend », avec le coût.
9. « Cercle d'usage » ou « cercle d'emploi » ?

**Au sceptique.**
1. T81 (d) : la comparaison n'a pas de sens ; « si `¬G`, peu probable » seul en a un. Écris-tu « non formulé » pour les deux, ou pour la comparaison seulement ?
2. L'égalité des charges de T78 : « non formulé » ou « non démontré » ? Dis ce qui changerait pour un lecteur.
3. T82 (b) : quelle phrase de D50 exclut de lire la chaîne entière comme une démonstration ?
4. « Nier Exr est une contradiction performative » : comment, après ton Sc-4 ?
5. Rj1 et Rj2 : ne nier aucune, alors que tu tiens T72 et T82 pour démontrés, est-ce tenable (Mo) ?
6. M6-6 (c) : sans seuil, que dit encore Exe ? Le paramètre `k` du moraliste te convient-il ?
7. « Léger » : maintiens-tu un adjectif de poids, alors que la pesée est à M9 ?
8. Tri_0 et Ver_F sont-elles le même énoncé, une fois l'infini mêlé laissé hors classe ?

**Au moraliste.**
1. Mo-12 : choisis un critère de « travailler », et donne la liste qu'il rend pour les vingt routes. Accordes-tu qu'en T80 (e) l'autre critère donne l'inverse ?
2. Vrc : qu'est-ce qui montre que le motif manquant est moral, et non un lien entre connaître et justesse (Né-2) ?
3. L'infini mêlé `Erre` par défaut : pourquoi, et qui y perd ?
4. Rj : nier, alors que le nécessitariste écarte et que le sceptique suspend ; quel énoncé tiens-tu qui t'y oblige ?
5. Pd, NecK, Po_c, K_0, Vid, En : écartées sans être niées ; reclasses-tu leur coût en épistémique ?
6. Mo-15 : tu concèdes le premier motif contre `Vient`. Que reste-t-il de l'objection ?
7. Qu'apportes-tu à M6 que le sceptique n'ait pas (partie 6) : confirme ou corrige.

**Au formalisateur.** Ne corrige rien avant la réplique, sauf ce qu'aucun membre ne conteste : V-1, V-2, V-4 à V-11, V-13 et V-15. À préparer :
1. Fi_J et `Erre` corrigées, avec les trois traitements de l'infini mêlé, et la liste des preuves qui supposeraient « raisonne, donc fiable ou erre ».
2. Les refus des hypothèses nouvelles : Pd_F, K_F, Gar_F, Sds_F, Tri_0, Gar_N, Sds_c, Exec, Dn_r, Min_I, Min′_P, Min′_I, V_R, En_V, K_a, K_s, Dv_n, Sh_0, Fsc, Uf, Vrc_B, Lim_J, Cg.
3. T83 : (a) par L19, (c) hors de ce qui est démontré, (d) selon Sc-4, (e) sans « plutôt que » ; et les quatre renvois à (d) dans Exr, Exf, le bilan et les questions.
4. D50 : le troisième cercle, sous un nom unique ; dire si une chaîne de démonstrations se lit comme une seule.
5. La phrase du registre (ii) ; le texte à la place du tableau de l'index (partie 2).
6. Un nom par énoncé : Fi_S a deux sens (théiste, naturaliste) ; Ver_F et Tri_0, Fsc et NF_c en ont peut-être un seul ; (b′) est prise deux fois.

**Au vérificateur, à encoder.**

| N° | Énoncé |
|---|---|
| E-1 | Fi_J et `Erre` corrigées, dans les trois traitements ; toutes les routes par Exe et par Vrc rejouées |
| E-2 | le procédé de Th-1 : `Γ`, `P` vers `X` donne `Γ`, « si non-`X`, `P` » vers `X` ; sur les vingt routes, avec les mêmes modèles et témoins |
| E-3 | T74 (e), T75 (g), T79 (a′), (b″), (f) ; T80 (b′) ; ce que `G` et `¬G` rendent vrai dans chacune |
| E-4 | T79 (a″) ; Gar et Gar_n donnent Gar_N, non l'inverse (𝔑, `Garantit(g, c)`, `Garantit(c, c)`) |
| E-5 | les deux modèles de Na-2, avec `Assure` |
| E-6 | les cinq équivalences de Na-4, sous Exf ou sous Exe ; la même pour T79 (c) et (f) |
| E-7 | la route de Na-5, point 4, et les quatre formes faibles de Na-6 |
| E-8 | T80 (f) ; Fidep et Fsc équivalent à Pr dans `r` ; T80 (g), T80 (h) |
| E-9 | T79 (h), les deux lignes d'Exf avec Min′_P et Min′_I, les deux lignes de Né-2 |
| E-10 | T80 (b″), Exf, Sds, Dn et non-H3_F sans modèle, T79 (b) vers GP_F ; D49 corrigé par V-4 et Né-3 ensemble : les quatre cas couvrent tout, sans recouvrement |
| E-11 | T75 (a″) et (b″), avec des modèles où `K` varie d'une situation à l'autre |
| E-12 | Lim_J avec les trois thèses non-H3 : NF équivaut à `¬G` |
| E-13 | T79 (g) ; Tri_0 et Ver_F, équivalentes ou non selon E-1 |
| E-14 | la table de Mo-6 : T79 (i), T80 (i) ; celle de Mo-8 : T75 (h) ; T80 (j) |
| E-15 | les deux critères de Mo-12 sur les vingt routes et sur les nouvelles |
| E-16 | dans une situation unique et vide, chaque route vers `G` a une prémisse fausse, formes en « _F » comprises |
| E-17 | T83 (d) : l'énoncé jugé seul n'a aucune valeur ; pris du seul langage objet, il en a une |
| E-18 | la remarque de T7 pour T81 (d) : aucun modèle où `G` varie d'une situation à l'autre |
| E-19 | un modèle de cohérence pour les positions du théiste, du nécessitariste et du moraliste, énoncés niés compris |
| E-20 | le contre-modèle de (v) avec Exf, Gar, et « aucun contingent ne garantit » |

Les scripts des membres sont restés hors du dépôt (Sc-20) : rien de ce qu'ils ont contrôlé ne compte avant ces encodages.

**Questions du bilan à récrire.** Celles que des membres jugent orientées, ou qui font dire à la réponse plus qu'elle ne dit. Les textes sont des propositions.

| N° | Défaut | Vers | Texte proposé |
|---|---|---|---|
| 1 | ne dit pas que « non » refuse N ou Sv (Na-14, Sc-16) ; prend l'arithmétique pour exemple de logique (Th-6) | `G` | « Dans le néant, “si rien n'existe, alors rien n'existe” serait-il encore vrai ? » Un « non » refuse l'axiome N ; ou, si N est gardé, il dit qu'un néant total est impossible, contre l'hypothèse Sv tirée de ta remarque. Pour « deux et deux font quatre », la question se pose à part (Mth). |
| 7 | « non » donne un inévitable, pas un être nécessaire (Sc-13, Mo-7, Th-4) | `G` | « Une chose qui aurait pu ne pas exister peut-elle être ce garant ? » Un « non » donne : seul un inévitable garantit. Avec « oui » aux questions 6 et 11, il mène à un inévitable, et à `G` avec Pn_i, Pc partout et (b_L4). |
| 9 | « presque toujours » n'est pas Exe, qui demande la moitié (Sc-14, Mo-7, Né-15) | `¬G` | « Si Dieu existe, une raison peut-elle se tromper au moins une fois sur deux ? » Un « non », joint à une seule raison de cette sorte, mène à `¬G`. |
| 10 | demande de *notre* raison ce que Gar_d et Dv disent de *toute* raison (Mo-7) | `¬G` | « Si Dieu existe, *toute* raison qui tombe juste tient-elle forcément à lui, ou a-t-elle forcément été voulue ? » |
| 11 | demande Exf sans Exe (Sc-15) ; la dit présupposée (ii) | selon la route | « Admets-tu qu'une chose au moins juge juste plus d'une fois sur deux ? Et qu'une chose au moins se trompe au moins une fois sur deux ? » L'examen n'a besoin ni de l'une ni de l'autre pour que ses preuves tiennent. |
| 12 | demande un devoir, là où Rj parle d'établir (Mo-14) ; mêle Rj1 et Rj2 (Sc-19) | aucun | « Un énoncé démontré par une raison dont on n'a pas prouvé la fiabilité est-il établi ? » Un « non » donne Rj1 ; il n'arrête tout qu'avec Rj2. |

Question à ajouter (Sc-3) : « Quand tu demandes une garantie, demandes-tu qu'elle *existe*, ou que nous puissions *l'établir* ? »

### 9. Contrôle de symétrie de ce travail

Verdicts FONDÉE, d'après la colonne « Effet ».

| Effet de la correction | Nombre | Dont contre leur auteur |
|---|---|---|
| `G` | 14 | 4 (Na-1, Na-4, Né-4, Né-14) |
| `¬G` | 13 | 4 (Th-4, Th-14, Na-12, Né-9) |
| les deux | 15 | 1 (Né-11) |
| neutre | 38 | 3 (Na-11, Né-8, Mo-13) |

- **L'écart, 14 contre 13**, ne dit rien. Un seul défaut, l'infini, compte cinq fois vers `G`. En comptant chaque défaut une fois, il reste 8 vers `G` et 10 vers `¬G`. Je ne connais pas de verdict à changer pour rapprocher ces nombres, et les rapprocher n'est pas un but.
- **En partie** : dix-sept. Vers `G`, Né-12 et V-3 ; vers `¬G`, Na-5 ; les deux, Th-1, Th-3, Né-3, Né-5 et Sc-17 ; neutres, les neuf autres.
- **Routes ajoutées** : douze vers `G`, huit vers `¬G`, quatre à la table D. Cinq des douze sont des formes en « si `¬G`… », que le procédé de Th-1 fabrique à volonté ; Fsc avec Fidep est Pr récrite. Ces nombres ne mesurent rien.
- **Même mesure.** Ce qui est appelé « récrite » l'est des deux côtés : T79 (c) et (f), cinq routes de T80. Le mot « exact » est ôté au théiste comme au nécessitariste. La mention « sans appui hors de la conclusion » est écrite pour les prémisses des deux camps. « Compté sur la conclusion propre » vaut pour T79 (d) comme pour la route de Na-5.
- **Où elle a pu manquer.** J'ai jugé Th-3 en partie et Né-6 fondée pour le même mot « exact » : le premier l'inscrit dans le texte demandé, le second seulement dans sa preuve. Le théiste peut le contester. Et zéro rejet en entier, deux modules de suite, dit peut-être quelque chose de ma lecture plutôt que des objections.
- **Mes apports**, à contester comme ceux d'un membre : la remarque sur « fiable ou erre » (i) ; le partage de T81 (d) entre la comparaison et sa moitié (ix) ; l'argument de la situation unique et vide contre Th-1 ; le rejet du mot « exact » ; la numérotation des routes ; la question 1 récrite ; les « mal classés » de la partie 4.
- **Ce que je n'ai pas fait** : aucun script exécuté sur les preuves, aucun autre fichier modifié, aucune décision tranchée, aucune position prise.

## Verdicts définitifs (2026-12-24)

Après les répliques du [théiste](tour2/theiste.md), du [naturaliste](tour2/naturaliste.md), du [nécessitariste](tour2/necessitariste.md), du [sceptique](tour2/sceptique.md) et du [moraliste](tour2/moraliste.md), et le second contrôle du [vérificateur](tour2/verificateur.md). Cette section remplace les parties 1 à 9 des verdicts provisoires là où elle dit autre chose ; le reste tient. « Provisoire, partie n » renvoie à ces verdicts.

- **Numérotation.** D-1 à D-22, avec un trait, sont des corrections demandées ; D44 à D50, sans trait, restent les définitions. K1 à K20 sont les verdicts contestés. V-1 à V-22 sont les textes du vérificateur : V-1 à V-15 au [tour 1](tour1/verificateur.md), V-3 bis, V-4, V-10, V-12 à V-14 récrites et V-16 à V-22 ajoutées au [tour 2, partie 7](tour2/verificateur.md). Le tour 2 l'emporte quand les deux donnent un texte.
- **Portée de mes contrôles.** « Vérificateur » : contrôlé par lui, au tour indiqué ; son script du tour 2 annonce 3428 contrôles, 0 échec, 41 mutants tués sur 41, chiffres que je rapporte. « À la main » : refait par moi sans script, ou écrit par un membre et non contrôlé. **Je n'ai exécuté aucun script.** Le vérificateur n'a pas lu les répliques des membres.
- **Accord.** L'accord des membres est rapporté ; il n'est employé nulle part comme motif.
- **Aucune décision n'est tranchée.** M6-1 à M6-11 reviennent à l'utilisateur ou, en attendant, à l'[arbitrage provisoire](../../methode/decisions-provisoires.md).
- **Décompte définitif.** 99 objections : **77 FONDÉES, 21 FONDÉES EN PARTIE, 1 DÉCISION RÉSERVÉE (Na-13), 0 à trancher, 0 non fondée.**

| Membre | Objections | Fondées | En partie | Réservée |
|---|---|---|---|---|
| Théiste | 14 | 9 | 5 | 0 |
| Naturaliste | 15 | 11 | 3 | 1 |
| Nécessitariste | 15 | 11 | 4 | 0 |
| Sceptique | 20 | 15 | 5 | 0 |
| Moraliste | 20 | 17 | 3 | 0 |
| Vérificateur | 15 | 14 | 1 | 0 |
| Total | 99 | 77 | 21 | 1 |

### 1. Verdicts contestés

#### 1.1. Un par un

| N° | Auteur | Ce qui est contesté | Verdict | Raison | Contrôle |
|---|---|---|---|---|---|
| K1 | Théiste, sceptique | Partie 2, point 4 : « un reste de forme subsiste », contre `G` | **MODIFIÉ** : le reste existe des deux côtés | **Gar_nF** : « s'il n'existe aucun être nécessaire, rien de ce qui existe ne garantit une fiabilité ». Exf, Gar_F et Gar_nF donnent `G`, et `G` rend vraies Gar_F et Gar_nF ensemble, comme `¬G` rend vraies Gar_d et Gar_0. Limite : Gar_0, sans condition, a pour image Gar_n ; aucune des deux n'est *la* sœur | validité : cas de E-2 appliqué à T79 (a′), rapprochement de moi ; témoins des deux membres, à la main |
| K2 | Naturaliste | Partie 2, point 3 : les prémisses générales sans appui, dites de `¬G` seul | **MODIFIÉ** | Texte : « Les routes vers `¬G` qui se passent d'une prémisse d'existence reposent sur des énoncés généraux que rien n'appuie. Les routes vers `G` aussi, en plus de leur prémisse d'existence. Cela ne mesure pas une charge. » Routes sans prémisse d'existence, les ajoutées comprises : T74 (d), T75 (b), (b′), T80 (e), (f), (g), (h), soit sept | vérificateur, tour 2, pour le compte |
| K3 | Nécessitariste | « Toute route vers `G` affirme une existence » : trop court | **ACCEPTÉ**, avec cette précision : « cette existence peut n'être que E1, que tous accordent (L7) ; les routes de M6 en affirment le plus souvent une de plus : une chose fiable, un abstrait, une valeur » | Dans la situation unique et vide, `G` est fausse : une prémisse au moins y est fausse. Elle peut être E1 | le fait : vérificateur, E-16 ; la précision : à la main, comme K13 de M5 |
| K4 | Naturaliste, moraliste, vérificateur | [Bilan](bilan.md), l. 81 : où la fiabilité, ou l'abstrait, ne travaille pas | **ACCEPTÉ** : la liste est T74 (a), T74 (b), T79 (e) ; T75 (a′) en sort | Critère de M5 : un mot travaille si, lu à part dans chaque prémisse, il laisse la conclusion fausse | vérificateur, E-15 ; texte V-19 |
| K5 | Naturaliste, sur lui-même | Ses coûts, « rien de net » | **RENVERSÉ** : trois coûts métaphysiques | Il nie Min s'il tient Exf, il nie Gar_n, il nie K_e pour les nombres avec Nb : nier un énoncé sur ce qui existe ou dépend prend le type de ce qui est affirmé. Même mesure au théiste, qui nie K_e et Min_I et les dit épistémiques dans sa table finale : métaphysiques. Le nécessitariste a reclassé les siens de lui-même | types du [protocole](../../methode/protocole.md) ; à la main |
| K6 | Nécessitariste | Partie 4 : ce qu'il nie est incomplet | **ACCEPTÉ** : « et, tenant Exf, les conjonctions Sds et Dn, Gar_d et Gar_0 ; sans condition, Exe et Ord » | Tenir `G` et non-H3 sous trois lectures rend fausse l'une au moins des prémisses de chaque paire. Modèle 1 sans rien de fiable : Sds, Dn, Gar_d, Gar_0 y sont vraies avec `G`, d'où « tenant Exf » | cohérence : vérificateur, E-19 ; le modèle : à la main |
| K7 | Nécessitariste | T81 (d) : la moitié « d'une origine sans dessein, une raison fiable est improbable » serait « non formulée » | **EN PARTIE** | Chaque moitié est **non démontrée**, et n'a de sens qu'une fois une mesure posée : le dire. La comparaison de `G` et `¬G` est **non formulée** (T7). Écrire « d'une origine sans dessein », non « si `¬G` » : les deux ne se valent pas | vérificateur, E-18, V-18 ; le reste à la main |
| K8 | Sceptique | Th-7, fondée | **RENVERSÉ : EN PARTIE** | Son motif, « si Fi_E exclut tout cercle, elle est vide », s'appuie sur T82 (c), que V-10 corrige : démontrer la fiabilité d'un *autre* n'exerce pas la capacité qu'on dit fiable. Ses deux corrections tiennent | T82 (c) : vérificateur, V-10 ; le reste à la main |
| K9 | Sceptique | Né-6, fondée | **RENVERSÉ : EN PARTIE** | Il dit la route « sœur exacte », le mot qui a fait juger Th-3 en partie. `¬G` rend Dv vraie ; `G` ne rend pas Sds_c vraie. La route reste | route : vérificateur, E-10 ; le défaut du mot : à la main |
| K10 | Sceptique | Sc-15 : effet `¬G` | **MODIFIÉ : les deux** | T79 (f) et (g) partent aussi d'Exe ou d'Exec. Admettre Exf sans Exe ne leur retire rien non plus | routes : vérificateur, tour 2 |
| K11 | Sceptique | Mo-18 : motif | **FONDÉE, MOTIF CHANGÉ** | Le refus d'Exr ne se contredit que par D47 : affirmer que rien ne raisonne, si affirmer est juger, est juger. « Contradiction performative, si l'on parle de ce refus même et si affirmer est juger ; sinon coût épistémique. » T83 (d) n'y sert pas | à la main |
| K12 | Sceptique | L'argument de la situation unique et vide, que je m'attribuais | **ACCEPTÉ** : il est de Sc-10, troisième point | Lu au premier tour : « Dans un modèle dont toutes les situations sont vides, `G` est fausse » | lecture |
| K13 | Moraliste | Mo-12, laissée à la réplique | **TRANCHÉE : FONDÉE** | Le critère manquait, la liste était inexacte ; le critère de M5 est choisi parce qu'il est déjà écrit et contrôlable (K4) | vérificateur, E-15 |
| K14 | Moraliste | Na-12, fondée | **RENVERSÉ : EN PARTIE** | « La fiabilité n'y travaille pas » est faux de T80 (f), au critère de M5 : `Fiable` lu à part en Fidep et en Fsc laisse `G` possible. Le naturaliste retire la phrase. La route et « Pr dans `r` récrite » tiennent | route, équivalence, critère : vérificateur, E-8, E-15 |
| K15 | Moraliste, vérificateur | « Cinq routes récrites » vers `¬G` | **COMPLÉTÉ** : sept vers `¬G`, T80 (a), (b′), (c), (d), (d′), (d″), (j) ; quatre vers `G`, T79 (c), (f), et (d), (h) lues vers leur conclusion propre | Sous Exf ou Exe, les autres prémisses équivalent ensemble à la conclusion. T80 (i) ne l'est que si V_R est aussi accordée : à part | vérificateur, E-6, partie 4 ; T80 (i) à la main |
| K16 | Moraliste | D48 : « le seuil ne sert à aucune preuve » | **ACCEPTÉ** : vrai d'un seuil commun à toutes les prémisses, faux sinon | Contre-modèles en partie 5.3. Le théiste et le sceptique ont trouvé le même fait | à la main, non contrôlé |
| K17 | Moraliste, sur lui-même | Np, « coût le plus lourd » | **RETIRÉ** : c'est une pesée, qui revient à M9 | Règle du protocole : un type, aucun poids. Même retrait partout (D-16) | lecture |
| K18 | Moraliste | « En T80 (e), les deux prémisses équivalent ensemble à “tout être nécessaire a une cause” » | **REJETÉ** | Modèle 2, `Fiable(a)` : `¬G` vraie, donc « tout être nécessaire a une cause » vraie à vide ; Fidep fausse. Le tableau du nécessitariste dit autre chose : une extension de `Fiable` rend les deux prémisses vraies dès que `¬G` ; exact, sans être une équivalence. La mention « récrite » sans condition ne vaut que pour T80 (f) | à la main |
| K19 | Vérificateur, contre moi | T82 (b), L19 (b) et (c), T72 (d), T75 (d), T81 (a) et (b), V-14 « 1 à 3 » | **JE SUIS SES FAITS** : les sept tiennent aux textes V-n | Le sceptique concède T82 (b) en entier. « 1 à 3 » demeure pour les lignes d'origine ; le naturaliste retire « 3 » comme chiffre ferme, Na-5 reste en partie. Lui concède V-3, T83 (d), la preuve de T83 (a), une moitié de T81 (d) | vérificateur, tour 2 |
| K20 | Moraliste, sur lui-même | Mo-11, fondée | **RENVERSÉ : EN PARTIE** | L'objection affirmait que « assurer sans faute » est « un mot de droit ». Son auteur le retire : c'est un fait. Même règle que Th-7, Né-6 et Na-12 : une objection qui affirme quelque chose de faux est fondée en partie, même quand ses corrections tiennent. Elles tiennent : son texte de refus, Gar_N | lecture ; Gar_N : vérificateur, E-4 |

**Suites, de mon fait.**

- **Un seul nom, Gar_nF**, pour ce que le théiste et le sceptique écrivent sous deux noms. Il s'inscrit en remarque sous T79 (a′), et n'est pas compté comme une route de plus.
- **La phrase de V-10 pour D50 est à changer.** Elle dit : « ses prémisses sont celles qu'aucune étape ne démontre ». Dans la chaîne « Exf, donc `G`, donc Exf », Exf est démontrée par la dernière étape : elle cesserait d'être une prémisse, et le cercle que T82 (b) établit disparaîtrait. Le texte du sceptique n'a pas ce défaut : « Une chaîne de démonstrations se lit comme une seule ; ses prémisses sont celles de tous ses maillons, sauf celles qu'un maillon antérieur démontre. » À contrôler.
- **La règle de K20 est appliquée partout.** Sc-1 reste fondée : c'est son remède, non son constat, qui glissait. Le reste des 77 a été relu au provisoire, non une seconde fois mot à mot.

#### 1.2. Table des verdicts qui changent

| N° | Provisoire | Définitif | Ce qui change |
|---|---|---|---|
| Th-7 | FONDÉE | **EN PARTIE** | motif retiré ; les deux corrections restent (D-3) |
| Né-6 | FONDÉE | **EN PARTIE** | « sœur exacte » retiré ; T79 (b′) et Sds_c restent (D-12) |
| Na-12 | FONDÉE | **EN PARTIE** | « la fiabilité n'y travaille pas » retiré ; T80 (f) reste |
| Mo-11 | FONDÉE | **EN PARTIE** | « un mot de droit » retiré ; refus de Gar_n et Gar_N restent |
| Mo-12 | À TRANCHER | **FONDÉE** | critère de M5 ; V-19 |
| Sc-15 | FONDÉE, effet `¬G` | FONDÉE, effet **les deux** | M6-8 cite aussi T79 (f), (g) |
| Mo-18 | FONDÉE, par Sc-4 | FONDÉE, par **D47** | texte du refus d'Exr |
| Mo-10 | FONDÉE | FONDÉE, précisée | Vrc_B à part, avec la même mention « motif non donné » qu'Ord |
| Na-5, Mo-15 | EN PARTIE | EN PARTIE | Na-5 : « 3 » retiré par son auteur ; Mo-15 : ramenée à trois points par le sien |
| Na-13 | RÉSERVÉE | RÉSERVÉE | portée à l'utilisateur, question 5 |

Les autres verdicts provisoires sont définitifs sans changement.

#### 1.3. Mes verdicts étaient-ils trop généreux ?

**Oui, quatre fois.** Th-7 (neutre), Né-6 et Mo-11 (les deux), Na-12 (`¬G`) étaient dites fondées et ne le sont qu'en partie. Le défaut est le même : je jugeais la correction demandée et non les phrases de l'objection.

**Trop sévère deux fois**, hors des verdicts, dans la partie 2 : le point 4 disait contre `G` ce qui vaut des deux côtés (K1) ; le point 3 disait contre `¬G` ce qui vaut des deux côtés (K2).

**Le contrôle du sceptique** propose 78 fondées, 19 en partie, 1 à trancher, 1 réservée. Ses deux baisses sont justes, et l'effet de Sc-15 aussi. L'écart avec 77 et 21 vient de trois verdicts qu'il n'avait pas à connaître : Na-12 et Mo-11 baissent, Mo-12 est tranchée.

| Effet des FONDÉES | Provisoire | Définitif |
|---|---|---|
| `G` | 14 | 14 |
| `¬G` | 13 | 11 |
| les deux | 15 | 14 |
| neutre | 38 | 38 |
| Total | 80 | 77 |

L'écart de 14 à 11 ne mesure rien : un seul défaut, l'infini dans `Erre`, y compte cinq fois vers `G`. En comptant chaque défaut une fois, il reste 8 et 8, et cette égalité ne mesure rien non plus.

**« Fondée » couvre trois choses différentes** : un énoncé faux, une omission, un complément. Th-6, Na-8, Né-1, Mo-6 et Mo-13 ne signalent rien de faux. Aucune objection n'est rejetée en entier, pour le deuxième module de suite. Je n'en ai pas trouvé qui doive l'être ; je n'en fabrique pas. Seul un lecteur extérieur peut dire si c'est ma lecture.

### 2. L'asymétrie, état définitif

**Les comptes** (vérificateur, tour 2, partie 4). Une « prémisse rendue vraie » l'est par la seule conclusion de sa route ; une « prémisse d'existence » dit qu'une chose existe.

| Découpage | Vers `G` : routes, rendue vraie, existence | Vers `¬G` : routes, rendue vraie, existence |
|---|---|---|
| lignes d'origine, T74 (b) comptée trois fois | 12, 3, 12 | 10, 10, 6 |
| routes ajoutées | 12, 6, 12 | 8, 6, 5 |
| **ensemble** | **24, 9, 24** | **18, 16, 11** |
| T74 (b) comptée une fois | 22, 8, 22 | inchangé |
| de plus, T79 (d) et (h) lues vers `G` | 22, 6, 22 | inchangé |
| T80 (d), (d′), (d″) comptées une fois | inchangé | 16, 14, 9 |
| sans T80 (f) et (g) | inchangé | 16, 16, 11 |
| toutes les routes récrites selon Th-1 | 24, 24, 24 | 18, 18, 0 |

| Nombre | Ce qu'il mesure | Ce qu'il ne mesure pas |
|---|---|---|
| 24 et 18 | combien de lignes ont été écrites, selon ce découpage | une force, un avantage : le découpage le change, et la liste n'est pas complète |
| 9 et 16 | combien de prémisses ont été écrites en « si…, … » | rien de plus : `Γ` et `P` donnent `X`, donc `Γ` et « si non-`X`, `P` » aussi (E-2). Toutes les routes passent ainsi à 24 et 18 |
| 24 et 11 | que `G` affirme une existence et que `¬G` n'en affirme aucune | une charge plus lourde pour `G` ; l'existence affirmée peut n'être que E1 (K3) |
| 7 et 4 routes « récrites » | qu'une prémisse accordée, les autres reviennent ensemble à la conclusion | que la route soit vide : les 42 lignes restent informatives, aucune prémisse n'est à elle seule la conclusion |
| 25 et 30, table A | combien d'énoncés, joints aux routes et au lot, mènent à chaque camp | un écart entre les camps : il suit le nombre de formes en « si…, … » écrites. 29 au lieu de 30 si Tri_0 et Ver_F ne font qu'une ; `¬`En_V est des deux côtés |

**Aucun de ces nombres n'est un appui pour un camp.** Ils dépendent de l'écriture ou du découpage. Un seul fait n'en dépend pas, la présence d'une prémisse d'existence dans toute route vers `G` ; il tient à ce que disent `G` et `¬G`. Il a son miroir : toute route vers `¬G` a une prémisse fausse dans le modèle 1, où `G` est vraie.

**Le constat commun des répliques.** Chacun l'écrit pour son camp. Le théiste : aucun appui pour aucun pont de la fiabilité vers `G`, ni pour Pd. Le naturaliste : rien dans M6 n'appuie `¬G`. Le nécessitariste : à la question de ce module, rien. Le sceptique : les routes ne départagent pas à ce jour. Le moraliste : le module ne penche ni vers `G`, ni vers `¬G`.

**Ce qui l'établit n'est pas leur accord.** C'est, d'une part, que les fiabilités de D48 ont un modèle avec `G` et un modèle avec `¬G` (T77, vérificateur) ; d'autre part, qu'aucune prémisse de pont n'a d'appui écrit dans le module, ce qui se constate en le lisant.

**Ses limites.**

- À ce jour, sous D44 à D50 telles que proposées, et pour les routes écrites : la liste n'est pas démontrée complète.
- Une absence d'appui trouvé ne dit pas que ces prémisses sont fausses, ni qu'elles se valent. Les comparer est l'affaire de M9.
- Il ne dit rien de L7 ni des modules M0 à M5.
- Il ne dit pas que `G` et `¬G` sont également probables : aucune mesure ne porte sur elles (T7, T81).

**Texte à porter à l'[index](index.md), l. 46-51** : « Ce module écrit des routes vers `G` et des routes vers `¬G`. Leur nombre dépend du découpage. Le nombre de prémisses que la conclusion rend vraies dépend de l'écriture : toute route se récrit ainsi. Toute route vers `G` affirme quelque part une existence, parce que `G` en affirme une ; ce peut n'être que “quelque chose existe”. Rien de cela ne dit quel camp a raison. Aucune prémisse propre à ces routes n'a reçu d'appui, d'aucun côté. »

### 3. Les points qui étaient à trancher

**T81 (d) et les charges de T78 : tranchés.** La comparaison (« une raison fiable est plus probable si `G` que si `¬G` », ou l'inverse) est **non formulée** : `G` a la même valeur dans toute situation d'un modèle (T7), aucune mesure sur les situations ne la porte. Chaque moitié, « d'une origine sans dessein, une raison fiable est improbable », et son miroir, est **non démontrée**, faute de mesure. De même en T78 : la comparaison des charges des options est non formulée, aucune charge n'étant définie (M9). Reste écrit, parce que c'est un fait : les options (a) et (b) ont `G` pour prémisse, (c) non. La règle « une croyance dont l'origine rend la vérité improbable perd son appui » n'est tenue par aucun membre : la dire non inscrite.

**« En tout ou en partie », dans D49 : gardé, ses coûts écrits.** Le nécessitariste a renoncé à demander le retrait. Le retrait change 𝔑 quand `g` et `c` contribuent chacun ; il ne change la valeur d'aucun énoncé écrit, dit le nécessitariste. Quatre sens sont à séparer : contribuer (D49), assurer (`Assure`), établir (Fi_E), autoriser (Fi_N). `Assure` est nommé, et n'entre dans aucune inférence. Cg reste une hypothèse avec son refus.

**L'infini mêlé, dans `Erre` : tranché pour l'essentiel, un cas laissé ouvert.** Le texte retenu est V-3 bis, écrit par le théiste au premier tour et seul à passer les épreuves P1 à P4 du vérificateur : une infinité de jugements justes sauf un nombre fini est fiable ; une infinité de faux sauf un nombre fini erre. Reste (∞, ∞), une infinité de justes et une infinité de faux.

| Position sur (∞, ∞) | Qui | Ce qu'elle entraîne |
|---|---|---|
| erre, par convention (V-3 bis) | aucun membre ne la tient ; le théiste, son auteur, l'a retirée | Exe devient plus facile par le mot, des deux côtés : T80 (d) à (d″), T79 (f), (g) ; Tri_0 et Ver_F sont un seul énoncé |
| non classé, comme tout mêlé infini | théiste, naturaliste, nécessitariste | trois classes ; cinq refus à récrire (Exe, NF, Vrc, Ord, Tri) ; Tri_0 et Ver_F restent deux |
| non classé pour (∞, ∞) seul | sceptique, moraliste | les mêmes récritures ; motif : la part de justes y dépend de l'ordre où on les compte |

Les 42 routes sont valides sous chacune (vérificateur, E-1). Aucune ne sert un camp. V-3 bis est demandée en D-2 parce que son texte est contrôlé et ne demande aucun refus à récrire ; elle dit elle-même qu'elle est une convention. Le cas est porté à l'utilisateur avec M6-6 (question 7).

**« Travailler » : tranché.** Critère de M5, en une phrase (V-19), sans colonne au tableau. Il « vaut des prémisses telles qu'inscrites », réserve du sceptique : fondre deux prémisses en une change le résultat. Pour T80 (f), la mention est : « ensemble, ces deux prémisses équivalent à Pr dans `r` ».

**Le motif de Vrc : non donné, et à dire tel.** Contre-modèle : 𝔑, `Connaît(g, g)`, `Connaît(g, c)`, `Choisit(g, c)`, `Bon(g)`, `Erre(c)` : un être nécessaire connaît, choisit, est bon, et une chose erre. Ni la connaissance ni la bonté ne donnent donc Vrc. Vrc_B s'inscrit à part. Ord reçoit la même mention. Le contre-modèle est à contrôler.

**L'appui des ponts : aucun, d'aucun côté.** Chaque membre le dit des siens. Le moraliste ajoute que les motifs allégués de Gar_n et de Min′ parlent de ce qu'on a le droit de croire, non de ce qui est. Épreuve proposée par le sceptique pour la suite : un appui doit entraîner le pont, ne pas être entraîné par la conclusion, et être vrai dans un modèle de `G` et dans un modèle de `¬G`. Aucun candidat ne lui est soumis à ce jour.

**Mo-12 : tranchée, fondée** (K13).

**Rj : scindée.** **Rj1** : « rien n'est établi par un raisonnement dont la fiabilité ne l'est pas déjà. » **Rj2** : « une fiabilité ne s'établit que par un raisonnement. » T82 (d) demande les deux, et que les établissements aient un premier. Les cinq nient Rj1 ; Rj2 est écartée par quatre et suspendue par le sceptique. Coût du refus de Rj1 : épistémique.

**Ce que l'examen présuppose.** Pas Exf. Il suppose que les pas soient suivis correctement (**Suivi**), qu'on puisse établir sans avoir d'abord établi la fiabilité de qui établit (non-Rj1), RC et N. Phrase du sceptique pour le registre : « DÉMONTRÉ se dit d'un énoncé dérivé. On l'écrit quand une dérivation est écrite, qu'un autre l'a contrôlée et qu'aucune faute n'y a été trouvée. Que ses pas soient justes est alors tenu, non établi. Cela ne suppose pas qu'une chose soit fiable au sens de D48. » Sa réserve est exacte et doit rester à côté : tous les membres et le vérificateur tournent sur le même modèle ; le contrôleur est un autre rôle, non un esprit indépendant. Question 16.

**Chaque DÉMONTRÉ de M0 à M5 a-t-il été contrôlé par un autre que son auteur ?** Réponse d'après les documents. « Autre » y veut dire : un autre rôle, le vérificateur, distinct du formalisateur. Le dépôt porte le nom d'un seul auteur de commits et ne prouve pas cette distinction ; il la déclare.

| Module | Réponse | Preuve | Ce qui manque |
|---|---|---|---|
| M0 | **oui, déclaré pour tous les pas** | [solidité](../m0/solidite.md), « Recontrôle » : « Tous les pas de la liste ont reçu un verdict de validité, après correction » ; pas modifiés revus les 2026-11-05 et 06 | les rapports ne sont pas conservés ; l'annexe ne porte que des matrices et P1, T3e, T7, T10, sans nommer l'auteur du script. Le [bilan](../m0/bilan.md), l. 16, dit encore que des pas attendent : phrase périmée |
| M1 | **oui, déclaré pour les 34 pas** | [bilan](../m1/bilan.md), l. 20 : 27 valides, 6 sous réserve levés, 1 invalide corrigé ; scripts du vérificateur pour T12 à T16 et Circ ; T19 (a) sans choix successifs relue en M4 (recontrôle) | les rapports ne sont pas conservés |
| M2 | **non établi résultat par résultat** | [débat](../m2/debat.md) : le vérificateur contrôle les preuves et rend, au recontrôle, 50 verdicts sur les pas modifiés ; `check_m2.py` porte T22 à T30, L8 et L9 | aucun verdict écrit par résultat ; scripts d'origine perdus, récrits ; l'annexe dit non contrôlées par script la généralité de L8, T22 (c), T23, T30 (a), (c1), (c2), et les témoins infinis |
| M3 | **oui** | tables de verdicts : tour 1 (L10, L11, T31 à T39), tour 2 (les routes devenues T40 à T42 et T44), recontrôles (L12, L13, T42 (d), T43, T44, T45) | les dernières corrections n'ont pas été recontrôlées une fois appliquées, il le dit |
| M4 | **oui** | tour 1 : L14 à L16, T46 à T59, un verdict par ligne ; trois recontrôles | L14, L15, T49 (c), T52 (b) à la main seulement |
| M5 | **oui** | tour 1 : L17, L18, T60 à T71, un verdict par ligne ; tour 2, recontrôle, registre | les corrections R-1 à R-9, écrites par le vérificateur, n'ont pas de contrôle postérieur ici constaté |

Donc : établi par des tables pour M3, M4 et M5 ; déclaré sans rapport conservé pour M0 et M1 ; non établi, résultat par résultat, pour M2. La lecture porte sur les titres, synthèses et tables de ces rapports, non sur chaque ligne. En M6, T5, T8, T9, T12, M5-4 et M5-8, que des corrections touchent, n'ont été dits qu'« inchangés ».

**Deux points de plus.** *Le nom du cercle.* « Cercle d'emploi » (naturaliste, nécessitariste, vérificateur) ou « cercle d'usage » (sceptique, parce que « condition d'emploi » désigne déjà Suivi). Je demande « cercle d'emploi », et qu'on ne dise plus « condition d'emploi » de Suivi. *T78 (d).* Le sceptique écrit : `¬G`, Ver_F et Exr donnent Exf. Dérivation refaite à la main : Ver_F, sous `¬G`, rend fiable tout ce qui raisonne ; Exr donne une chose qui raisonne. Elle sert `¬G`. À contrôler avant d'entrer.

### 4. Corrections demandées au formalisateur

J'énonce le contenu ; le formalisateur écrit les preuves. **Dépend** : la décision qui conditionne la correction ; « d'aucune » veut dire applicable tout de suite. Le brouillon est écrit sous l'option (a) de chaque décision : une correction qui répare un texte faux ou incomplet quelle que soit l'option est dite « d'aucune » ; les autres sont listées à la fin, sous leur option. Une ligne « à contrôler » n'entre pas comme démontrée avant le passage du vérificateur. Les numéros de ligne sont ceux du commit e5de2bd.

- **D-1.** Textes du vérificateur gardés du tour 1. **Dépend** d'aucune. V-1, V-2, V-5, V-6, V-7, V-8, V-9, V-11 et V-15, au mot près de [sa table](tour1/verificateur.md). V-3 est retirée, remplacée par D-2.
- **D-2.** Fi_J et `Erre`. **Dépend** d'aucune, le cas (∞, ∞) étant signalé avec M6-6. [Définitions](definitions.md).
  - L. 85, V-3 bis : « `x` existe dans `s`, y juge des énoncés en nombre fini, au moins un, et plus de la moitié de ses jugements y sont justes » devient « `x` existe dans `s` et y juge au moins un énoncé ; si ses jugements y sont en nombre fini, plus de la moitié sont justes ; sinon, tous le sont sauf un nombre fini ». Colonne « ne dit pas » : ajouter « ni sur quoi il juge bien ; ni qu'on soit fondé à s'y fier ».
  - L. 90, V-3 bis : « `x` raisonne et n'est pas Fi_J. » devient « `x` raisonne et n'est pas Fi_J. Une infinité de jugements justes et une infinité de faux comptent ainsi comme errer : c'est une convention, aucune fréquence n'y est définie. »
  - [Hypothèses](hypotheses.md), l. 131 : inchangée ; le second texte de V-3 n'est pas appliqué.
- **D-3.** D48. **Dépend** d'aucune.
  - Définitions, l. 88, Fi_E : « sans que rien de ce qui l'établit ne le suppose (D50) » devient « sans cercle de prémisse (D50) ».
  - Définitions, l. 90 : « Le seuil, « plus de la moitié », ne sert à aucune preuve (M6-6). » devient « Le seuil n'entre dans aucune preuve, pourvu qu'il soit le même dans toutes les prémisses d'une route (M6-6). » Les contre-modèles de la partie 5.3 sont à contrôler.
  - Index, l. 41 : « « Fiable » a cinq lectures séparées. » devient « « Fiable » a cinq lectures. Des modèles en séparent quatre ; la cinquième, « établie », se distingue par sa définition. »
  - Tableau de D48 : une colonne « se dit de », qui dise si la lecture porte sur une chose dans une situation, sur une chose à travers les situations, sur une règle, ou sur un énoncé établi.
- **D-4.** D49. **Dépend** d'aucune ; vaut sous M6-10 (a) comme sous (b). Définitions.
  - L. 100, V-4 avec Né-3 : « un être nécessaire qui est Pers_K (D32) le garantit » devient « un être nécessaire qui est Pers_K, Pers_C ou Pers_F (D32) le garantit ».
  - L. 101, V-4 avec Né-3 : « et aucun de ceux qui le garantissent n'est Pers_K » devient « et aucun être nécessaire qui le garantit n'est Pers_K, Pers_C ou Pers_F ». Les deux ensemble : Né-3 seule ne ferme pas les quatre cas (E-10).
  - L. 96 : « C'est la forme de `Tient` (D39), dit de la fiabilité et non de la valeur. » devient « Il a les places de `Tient` (D39), et ne parle d'aucune attitude. Il est pris comme terme premier parce que des routes l'emploient ; aucun critère écrit ici ne le sépare de « cause ». Causer l'existence d'une chose n'est pas, par le mot, contribuer à sa fiabilité : c'est Cg, une hypothèse. »
  - Après l. 96 : « **`Assure(y, x)`** : « `y` fait que la fiabilité de `x` ne puisse pas manquer ». Nommé pour être distingué de D49 ; il n'entre dans aucune inférence. »
  - L. 105, ajouter : « Garantir n'est pas établir : rien ne dit qu'une garantie qui existe puisse être établie. »
- **D-5.** D50 et T82. **Dépend** d'aucune.
  - Définitions, l. 112, V-10 modifiée : « **cercle de règle** si la démonstration emploie une règle dont elle conclut qu'elle est fiable ; **cercle d'emploi** si celui qui démontre y exerce la capacité dont il conclut qu'elle est fiable. Une chaîne de démonstrations se lit comme une seule ; ses prémisses sont celles de tous ses maillons, sauf celles qu'un maillon antérieur démontre. » La dernière phrase est du sceptique, à contrôler.
  - [Résultats](resultats.md), l. 203 : (b), texte de V-10 au tour 1 ; (c), texte de V-10 au tour 2. L. 209 : « et le cercle de règle demeure » devient « et la remarque de T83 (c) demeure ».
  - Index, l. 43 : « La garantir par ce qu'elle a découvert est un cercle, que ce soit Dieu ou une histoire naturelle (T82). » devient « L'*établir* par ce qu'elle a établi est un cercle, que ce soit Dieu ou une histoire naturelle (T82). »
- **D-6.** D44. **Dépend** d'aucune.
  - Définitions, l. 26 : « la situation vide comprise » devient « la situation vide comprise, s'il y en a une ».
  - Définitions, D44 : distinguer valoir, exister et obliger (Mo-13). Que la logique vaille ne dit pas qu'on doive la suivre ; Np est une thèse à part.
  - Index, l. 38 : le texte de [Sc-16](tour1/sceptique.md).
- **D-7.** T72 à T75. **Dépend** d'aucune. Avec V-5, V-6 et V-7.
  - Hypothèses, l. 93, Po_n : donner le motif, et dire qu'« inévitable » n'est pas « nécessaire ».
  - Résultats, l. 76, T74 (d) : H1_r n'y est pas une prémisse ; la retirer.
  - Index, l. 40, et résultats, l. 103 : « par un être nécessaire qui n'est pas personnel ; qu'un autre le soit n'est pas exclu ».
  - Index, l. 40, et bilan, l. 32 : « Dire d'une chose qu'elle est bonne n'ajoute aucune chose », « un bien n'est pas une chose de plus » deviennent « Dire d'une chose qu'elle est bonne n'oblige pas à compter une chose de plus, et ne l'interdit pas. De même pour la logique ».
- **D-8.** T77, T78. **Dépend** d'aucune. Quatrième option : le texte de [Mo-3](tour1/moraliste.md). T78 donne une chose fiable, non un garant : le dire. Résultats, l. 145 : « Que ces charges soient égales n'est pas démontré. » devient « La comparaison de ces charges n'est pas formulée : aucune charge n'est définie (M9). » Bilan, l. 52 : « non démontré » devient « non formulé ».
- **D-9.** T79, T80. **Dépend** d'aucune. Résultats.
  - L. 189 : V-8, puis V-22, dont la liste devient, les routes de D-12 inscrites, (a), (b′), (c), (d), (d′), (d″) et (j). La même mention sous T79, pour (c), (f), et pour (d), (h) lues vers leur conclusion propre.
  - T79 (b), l. 152 : « visée en la produisant », sans dire à quelle fin ; la conclusion est GP_F, donc `G`.
  - L. 165 : retirer « Le poids de (b) est sur Dn autant que sur Sds ».
  - T80 (f) : « Ensemble, ces deux prémisses équivalent à Pr dans `r`. » Ne pas écrire que la fiabilité n'y travaille pas.
  - Sous T79 (a′) : « Exf, Gar_F et Gar_nF donnent aussi `G`, et `G` rend vraies Gar_F et Gar_nF ensemble, comme `¬G` rend vraies Gar_d et Gar_0 en T80 (a). » À contrôler ; non comptée.
- **D-10.** T81. **Dépend** d'aucune. V-9 ; V-18, trois textes. De plus : écrire « d'une origine sans dessein », non « si `¬G` » ; écrire le miroir à côté ; dire que la règle qui retire son appui à une croyance n'est pas inscrite ; dire que chaque moitié n'a de sens qu'une fois une mesure posée. Bilan, l. 51, et index, l. 53 : de même.
- **D-11.** T83. **Dépend** d'aucune. V-16, V-17. (c) n'est pas un énoncé démontré : le sortir de la liste et l'écrire en remarque. (e) : « compatible avec `G` et avec `¬G` ». Résultats, l. 215, index, l. 44, bilan, l. 40 : l'examen suppose que ses pas sont suivis correctement (Suivi), non que nous raisonnons bien d'ordinaire. Index, l. 44 : « L'examen suppose que ses preuves sont suivies correctement ; il ne suppose pas qu'une chose soit fiable au sens de D48. C'est vrai pour tous les camps (T83). » Hypothèses, l. 123, Exr : « contradiction performative, si l'on parle de ce refus même et si affirmer est juger (D47) ; sinon coût épistémique ».
- **D-12.** Les vingt routes ajoutées. **Dépend** d'aucune. Statut de chacune : DÉMONTRÉ SOUS HYPOTHÈSES celles de sa ligne ; validité et prémisses toutes utiles : vérificateur, tour 2. Modèles et témoins : fichiers des membres cités au provisoire, partie 1, (xiii).

  | Route | Prémisses | Vers | Mention |
  |---|---|---|---|
  | T74 (e) | Pd_F, Po_n | `G` | `G` rend Pd_F vraie |
  | T75 (a″) | K_e et Pr_c dans `r`, K_c | `G` | |
  | T75 (g) | K_F, K_i, K_c | `G` | `G` rend K_F vraie |
  | T75 (h) | Exv, En_V, K_i et K_c pour `Valeur` | `G` | `¬`En_V sert les deux |
  | T79 (a′) | Exf, Gar_F, Gar_n | `G` | `G` rend Gar_F vraie ; remarque de D-9 |
  | T79 (a″) | Exf, Gar_N | `G` | Gar et Gar_n donnent Gar_N, non l'inverse |
  | T79 (b′) | Exfc, Sds_c, Dn | GP_F, donc `G` | ne pas dire « sœur exacte » |
  | T79 (b″) | Exf, Sds_F, Dn | `G` | `G` rend Sds_F vraie |
  | T79 (f) | Exe, Tri_0 | `G` | récrite ; `G` rend Tri_0 vraie |
  | T79 (g) | Exec, Tri, Dn_r | `G` | |
  | T79 (h) | Exf, Min_I | `G`, et un être nécessaire non Pers_K | récrite, vers sa conclusion propre |
  | T79 (i) | Exf, V_R, Fnd, O_F | `G` | par la valeur |
  | T75 (b″) | NecK, K_a, H2_s, un contingent existe dans `r` | `¬G` | K_a au texte de V-21, sinon non valide |
  | T80 (b′) | Exf, Dv_n, Sh_0 | `¬G` | récrite ; `¬G` rend vraies Dv_n et Sh_0 |
  | T80 (b″) | Exfc, Dv, Dn, non-H3_F | `¬G` | `¬G` rend Dv vraie |
  | T80 (f) | Fidep, Fsc | `¬G`, puis `□¬G` | équivaut à Pr dans `r` ; Fsc est aussi nommée NF_c : garder Fsc |
  | T80 (g) | Uf, Fidep | `¬G` | donne Pr, non l'inverse |
  | T80 (h) | NF, Sds, Lim_F1c | `¬G` | avec Sds, non Sds_c |
  | T80 (i) | Exf, V_R, Dép, O_D | `¬G` | récrite si V_R est aussi accordée |
  | T80 (j) | Exe, Vrc_B, H4_V | `¬G` | récrite |

  Table D, quatre lignes hors compte : Exe et Vrc, aucun être nécessaire n'est Pers_K ; Exf et Min′_P, de même ; Exf et Min′_I, tout être nécessaire est Pers_K ; `G`, Exe et Ord, un être nécessaire est Pers_K.
- **D-13.** Hypothèses à inscrire avec leur refus et leur coût, sans les admettre. **Dépend** d'aucune. Sœurs en « s'il n'existe aucun être nécessaire, … », images des formes en « s'il existe… » : Pd_F, K_F, Gar_F, Gar_nF (à contrôler), Sds_F, Tri_0. Autres : Gar_N, Sds_c, Exec, Dn_r, Min_I, Min′_P, Min′_I, V_R, En_V, K_a (V-21), K_s (V-6), Dv_n, Sh_0, Fsc, Uf, Vrc_B, Lim_J, Cg. Sous D-2, Ver_F et Tri_0 sont le même énoncé : un seul nom, Tri_0. Dire de chacune quel camp elle sert, avec sa sœur ou la raison pour laquelle elle n'en a pas.
- **D-14.** Tables des camps. **Dépend** d'aucune. Hypothèses. Table A : V-12, soit les sept lignes du tour 1 et les huit de la [partie 5 du tour 2](tour2/verificateur.md), et l. 39 « tous les autres, et les refus non cités ». Compte : 25 vers `G` et, vers `¬G`, 30 avec Tri_0 et Ver_F sous deux noms, 29 sous un seul. Table B : Exe sert les deux ; ajouter les lignes que D-12 rend nécessaires. Table C : V-13, trois textes. L. 66 : « La liste est plus longue » devient « La longueur de ces listes suit le nombre de formes en « si…, … » écrites ; elle ne mesure rien ».
- **D-15.** Comptes. **Dépend** d'aucune. Bilan, l. 61-66 : le premier tableau de la partie 2, avec tous ses découpages, à la place de l'ancien et de V-14. Bilan, l. 81 : V-19. Index, l. 46-51 : le texte de la partie 2. Résultats, l. 239-246, récapitulation : les routes de D-12, leur camp, et « le nombre dépend du découpage ».
- **D-16.** Refus et coûts. **Dépend** d'aucune. Hypothèses.
  - Coût **métaphysique**, non épistémique, pour qui nie : K_e (l. 105), Gar_n (l. 139), Dv (l. 151), Min′ (l. 159), Vrc (l. 161), Ord (l. 163), NF, Gar_d, et, une fois inscrites, Min_P, Exfs, Or_Fi. Raison : le refus affirme qu'une chose existe, ou dépend, ou ne dépend pas. Qui suspend ou écarte garde un coût épistémique.
  - Gar_n, l. 139 : « **Si tu la nies**, une chose non nécessaire suffit » devient « **Si tu la nies**, une chose non nécessaire contribue à garantir une fiabilité ». Motif, ajouter : « « garantir » y veut dire « assurer » (`Assure`), plus que D49 ; et ce qui est inévitable n'est pas pour autant nécessaire ».
  - Retirer les pesées : « le plus lourd du module » (l. 125), « léger » (l. 149). L. 161 : coût existentiel « pertinent, non probant ». Mêmes phrases à Dn et à Sh, dans les deux sens.
  - NF, l. 169 : « un être nécessaire impersonnel est exclu » devient « un être nécessaire qui ne juge rien est exclu ».
  - Min et Min′ : motif allégué, puis ce qu'il ne montre pas, au texte de [Sc-18](tour1/sceptique.md).
  - Vrc, Vrc_B et Ord : « motif non donné », avec le contre-modèle de la partie 3 (à contrôler).
- **D-17.** Rj. **Dépend** d'aucune. Hypothèses, l. 177 : deux énoncés, Rj1 et Rj2 (partie 3), chacun avec son refus, coût épistémique ; V-11. T82 (d) : « sous Rj1 et Rj2, et si les établissements ont un premier ».
- **D-18.** Bilan. **Dépend** d'aucune. M6-4 (b) : « contrainte 9 » devient « contrainte 5 ». M6-7 (b) : V-15. M6-8 (b) : « retire une prémisse à T79 (a) à (d) et à T80 (a), (c), non à T80 (d) à (d″), ni à T79 (f), (g) » ; retirer le motif « présupposé commun ». M6-6 : ajouter le fait des seuils. L. 123, points ouverts : le texte de [Mo-20](tour1/moraliste.md), avec un appui à chercher pour chaque pont des deux camps. Dire quels scripts des membres n'ont pas été versés (Sc-20).
- **D-19.** Questions du bilan, l. 105-117. **Dépend** d'aucune. À remplacer par la partie 8.
- **D-20.** M5, V-20. **Dépend** d'aucune. `modules/m5/hypotheses.md`, table A, après la l. 40, la ligne : `¬`Or_B et `¬`Or_M, vers `¬G`, avec Nht, Préc_f, l'une de H2_s, H2_d, H2_u, et Pn_i, Pc partout, (b_L4) ; « la valeur n'y travaille pas : l'énoncé nié affirme une chose qui a une cause (L4 ; T41) ». Texte exact : [tour 2, partie 5](tour2/verificateur.md).
- **D-21.** Registre. **Dépend** d'aucune ; à signaler à l'utilisateur, le fichier fixe les statuts. `socle/registre.md`, l. 14, après « DÉMONTRÉ : dérivé d'axiomes, de définitions et d'observations. » : la phrase du sceptique (partie 3), puis « Le contrôleur est un autre rôle, tenu par le même modèle : ce n'est pas un esprit indépendant. » Porter au même endroit le constat sur M2 (partie 3), et corriger la l. 16 du [bilan de M0](../m0/bilan.md), périmée.
- **D-22.** Fiches. **Dépend** d'aucune pour les concessions. Positions et coûts de la partie 6, table « Lignes de fiche à récrire ». Certification par un membre opposé, comme aux modules précédents.

**Applicables sans attendre** : les vingt-deux. Celles qui contiennent un élément « à contrôler » (D-3, D-5, D-9, D-13, D-16) l'écrivent avec cette mention, non comme démontré.

**Corrections suspendues, sous l'option dont elles dépendent.** Aucune n'est à faire avant l'arbitrage.

| Si l'on retient | Alors corriger |
|---|---|
| M6-1 (b) ou (c) | T72 ; tous les modèles à situation vide, de M0 à M6, dont le modèle 2 ; T10 et Sv |
| M6-2 (a) | dire « lecture de travail », ou bien clause, et alors les l. 74 et 104 du [journal](../../methode/journal.md) ; `Nombre` y entre ou non (question 5) |
| M6-2 (b) ou (c) | (b) statuts d'Exr et de T78 ; (c) T12 (e), puis T74 (a), (b), T75 (a), (a′), T79 (e), T84 |
| M6-3 (a) | D45 : ajouter H1_c (« ce qui vaut tient à lui, s'il existe » ; c'est Pd) et H1_d, sans le mot « littérale » ; les mathématiques à part |
| M6-3 (b), (c) ou (d) | D45, T73, T74 ; l'entrée H1 du registre pour (b), (c) |
| M6-4 (b), (c) ou (d) | T75 et Abs ; D22 pour (c) |
| M6-5 (a) | Fi_D et Fi_H toutes deux ou aucune ; Fi_Φ ; Fi_N en remarque, « on est fondé à s'y fier », hors de toute route |
| M6-5 (b), (c) ou (d) | (b) T76 à T81 ; (c) T79 et T80 ; (d) tout le module après D48 |
| M6-6 (b) ou (c) | (b) relire Exf, Exe, Vrc ; (c) `Fiable_k` : part de justes > `k` ; `Erre_k` : part ≤ `k` ; 0 ≤ `k` < 1 ; un seul `k` par route ; « tous » à part |
| M6-6, cas (∞, ∞) dit non classé | V-3 bis à récrire ; refus d'Exe, NF, Vrc, Ord, Tri ; Tri_0 et Ver_F sous deux noms ; table A à 30 |
| M6-7 (b), (c) ou (d) | D49, T77, T79 (a), T80 (a), T85 |
| M6-8 (a) ou (b) | (a) Suivi nommé, Exf et Exe traitées ensemble ; (b) statuts de T79, T80, T85 |
| M6-9 (b) | l'examen entier |
| M6-10 (a) ou (b) | (a) « qui connaît quelque chose », « qui ne connaît rien » en toutes lettres dans Vrc, Ord, Min_P et leurs sœurs, avec : « ces routes valent pour chacune des trois lectures, si c'est la même partout » ; (b) un tableau de plus en T78 à T80 |
| M6-11 (b) | N, axiome du socle ; T9 et T72 |

### 5. Les onze décisions, positions finales et faits

**Je ne tranche pas.** « Sert » est pris au sens (r) de l'[arbitrage](../../methode/decisions-provisoires.md). Aucune option n'est dite admise.

#### 5.1. Positions

| N° | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| M6-1 | (a), « s'il y en a une » | (a) | (a) | (a), lecture de travail | (a), obliger mis à part |
| M6-2 | (a), lecture de travail | (a), de même ; `Nombre` à l'utilisateur | (a), de même | (a), de même | (a), de même |
| M6-3 | (a), avec H1_c, sans « littérale » | (a) | (a) | (a) | (a) |
| M6-4 | (a) | (a) | (a) | (a) | (a) |
| M6-5 | (a), Fi_N signalée | (a), Fi_D et Fi_H ensemble | (a) | (a) | (a), Fi_N signalée |
| M6-6 | (a) ; accepte un `k` commun | (a) ; accepte un `k` commun | (a), contre (c) | **(c)** ; accepte (a) si la moitié est dite convention | **(c)** ; accepte (a) si le seuil est dit le même partout |
| M6-7 | (a), « en partie » gardé | (a) | (a) ; a renoncé au retrait | (a) | (a) |
| M6-8 | (a), Exf et Exe ensemble | (a) | (a) | (a), Suivi à part | (a) |
| M6-9 | (a), Rj1 et Rj2 | (a) | (a) | (a) | (a) |
| M6-10 | (a), en toutes lettres | (a) | (a) ; a quitté (b) | (a) | (a), Vrc_B à côté |
| M6-11 | (a) | (a) | (a) | (a) | (a) |

Un seul écart demeure, M6-6. Que les cinq s'accordent sur les dix autres ne les tranche pas.

#### 5.2. Ce que chaque option sert, ce qu'elle rouvre, ce qu'elle coûte

| N° | Option | Sert | Rouvre | Coût en corrections |
|---|---|---|---|---|
| M6-1 | (a) | aucun | rien | aucun |
| | (b), (c) | `G`, à part : `¬`Sv, T10 perd sa prémisse | journal, l. 64 ; Sv | T72, tous les modèles à situation vide |
| M6-2 | (a) | aucun ; fait de Na-13 : `Nombre` lui échappe | comme clause, l. 74 et 104 du journal ; comme lecture de travail, rien | aucun |
| | (b) | aucun camp montré ; rouvre T81 | M4-2 (a), par symétrie | Exr, T78 |
| | (c) | aucun camp montré ; rouvre T81 | de plus, l. 104 du journal | T12 (e) et ses suites |
| M6-3 | (a) | aucun | rien | deux lignes de table |
| | (b), (c) | `G`, à part : départ de T74 (a) ou (b) | l'entrée H1 du registre | D45, T73, T74 |
| | (d) | rend H1 fausse par le mot | la thèse de l'utilisateur, perdue par un choix de mot | les mêmes |
| M6-4 | (a) | aucun | rien | aucun |
| | (b) | `G`, dès qu'un abstrait existe | contrainte 5 : second nom de « nécessaire » | T75, Abs |
| | (c) | aucun montré | D22 et ses décisions provisoires | T75, Abs |
| | (d) | donne K_c, une des trois prémisses de T75 (a) | rien | T75, Abs |
| M6-5 | (a) | aucun, si Fi_D et Fi_H vont ensemble | rien | une ligne |
| | (b) | aucun : Exf et Exe changent des deux côtés | rien | T76 à T81 |
| | (c) | `G`, à part : Sds vraie par le mot ; sa sœur servirait `¬G` | l'esprit de la contrainte 9 | T79, T80 |
| | (d) | aucun ; Exf hors d'atteinte sans prémisse sur la fiabilité | rien | tout le module après D48 |
| M6-6 | (a) | aucun, `Erre` corrigé | rien | aucun, hors D-3 |
| | (b) | effet net sur T80 (d) non tranché | rien | Exf, Exe, Vrc |
| | (c) | aucun, si `k` est commun | rien | un paramètre dans chaque prémisse |
| M6-7 | (a) | aucun | rien | aucun, hors D-4 |
| | (b) | les deux : Gar devient, avec Pc, Fidep | rien | D49, T77, T79 (a), T80 (a), T85 |
| | (c), (d) | (c) confond T79 (a) et (b) ; (d) fait un cercle des deux côtés | rien | les mêmes |
| M6-8 | (a) | aucun | rien | une phrase |
| | (b) | les deux ; ne touche pas les routes par l'erreur | contrainte 8 : c'est à l'utilisateur | statuts de T79, T80, T85 |
| M6-9 | (a) | aucun | rien | aucun, hors D-17 |
| | (b) | aucun ; arrête tout, sous la condition de V-11 | tout résultat établi depuis M0 | l'examen entier |
| M6-10 | (a) | aucun | rien ; élire K rouvrirait M4-1 (a′) | quelques mots |
| | (b) | aucun | rien | un tableau de plus |
| M6-11 | (a) | aucun montré | rien | aucun |
| | (b) | aucun montré sur `G` | N, axiome du socle | le socle, T9, T72 |

#### 5.3. Faits utiles à l'arbitrage

- **M6-6, (a) contre (c).** Avec des seuils différents d'une prémisse à l'autre, deux routes tombent. *Vers `¬G`* : modèle 1, `Connaît(a, a)`, `a` juge dix énoncés, six justes ; Exe au seuil 0,9, Vrc au seuil 0,5 et H3_K y sont vraies, `¬G` fausse : T80 (d) tombe. *Vers `G`* : modèle 2, les mêmes jugements ; Exf au seuil 0,5 et Min au seuil 0,9 y sont vraies, `G` fausse : T79 (c) tombe. T80 (d) demande que le seuil d'Exe ne dépasse pas celui de Vrc ; T79 (c), que celui d'Exf ne soit pas au-dessous de celui de Min. Le fait touche les deux camps. Écrits par le moraliste, trouvés aussi par le théiste et le sceptique, refaits par moi à la main, **non contrôlés par le vérificateur**. Sous (a), un seul seuil est fixé pour tous : le défaut ne se produit pas. Sous (c), il faut écrire « le même `k` » ; (a) est alors le cas `k` = 1/2 de (c). Dans les deux cas, que ce soit « la moitié » est une convention.
- **M6-2.** Comme clause, (a) touche deux lignes du journal, 74 et 104. M4-2 (a) et M5-8, de même forme, ont été tenues pour lectures de travail, non arbitrées comme clauses. Les cinq demandent le même statut.
- **Na-13, l'extension à `Nombre`, est réservée à l'utilisateur.** `Nombre` vient de M0 et échappe à la clause. L'étendre met Nb et K_e, pour les nombres, hors d'atteinte d'un constat : cela sert `¬G`, et protège aussi Nb du théiste. Ne pas l'étendre laisse accessible à un constat une prémisse de T75 (a). Observer un nombre ne donnerait pas `G` pour autant (modèle 2, `Nombre(a)`).
- **M6-10 : plus d'écart.** Le nécessitariste a quitté (b). La contradiction entre D49, cas 2, et T79 (b) est levée par D-4 sous les deux options.
- **M6-8.** Le motif de (b), « présupposé commun », est tombé : l'examen suppose Suivi, non Exf. Admettre Exf sans Exe retire une prémisse à T79 (a) à (d) et à T80 (a), (c), et rien à T80 (d) à (d″), ni à T79 (f), (g).
- **M6-4 (b).** Le motif contre elle est la contrainte 5, non la 9.
- **M6-9.** (b) n'arrête tout que si les établissements ont un premier.

### 6. Positions finales et coûts

Règle : *écarter sans nier, ou suspendre, est un coût épistémique ; nier prend le type de ce qui est affirmé*. Un coût existentiel s'ajoute et ne prouve rien. La dernière colonne donne le coût principal que chacun nomme ; ce n'est pas une pesée de ma part.

| | Assume ou tient | Suspend ou écarte | Nie | Coût principal qu'il nomme |
|---|---|---|---|---|
| **Théiste** | `G` ; Exr ; Exf, comme hypothèse ; Pd, lecture H1_c de H1, partout. Vraies par `G`, avec Pd, Uniq ou H3_K pour certaines, jamais employées : H1_r, H1_p, H1_u, Vid, Min, Min_P, Ord, Min′_I, Pd_F, K_F, Gar_F, Gar_nF, Sds_F, Tri_0, Ver_F | suspend Gar, Gar_n, Gar_N, Gar_d, Gar_0, Sds, Sds_c, Sh, Sh_0, Dv_n, Exe, Exfc, Exfs, Exh, NF, Fidep, Fsc, Uf, Cg ; écarte Vrc et Vrc_B (qu'il nierait si Exe était établie), Dv, Dn, Tri, Abs, Rj2 ; Po_n, Mth, V_R, En_V et d'autres : position non prise | Po_c, En, K_e et NecK (nombres et lois), Min′, Min′_P, H1′, Min_I : **métaphysique** ; Rj1 : épistémique | **épistémique** : il tient `G` et ne peut pas dire que Dieu garantit notre raison |
| **Naturaliste** | `¬G`, comme hypothèse ; N ; Nb (métaphysique). Vraies à vide, non comptées : Pd, NecK, Gar_d, Gar_0, Dv, Dv_n, Sh_0, Min′, Min′_P, Min′_I, Vrc, Vrc_B, Ord, NF, H1′ | suspend Exr, Exf, Exfc, Exfs, Exe, Exec, Exh, Vid, Pr, « il n'y a pas de valeurs » ; écarte les autres, les ponts des deux camps compris ; Np : position non prise | `G` ; K_e pour les nombres : **métaphysique** ; Rj1 : épistémique. S'il tenait Exf : Min, Min_P, Min_I, Gar_N, et Gar_n avec Gar : **métaphysique** | **épistémique** : il demande qu'on lise ses preuves sans pouvoir dire établi que la raison qui les écrit est fiable |
| **Nécessitariste** | `G`, H2_s, non-H3_K, non-H3_C, non-H3_F ; Lim_J ; Exf et Exr, dans aucune route ; Fidep, par conséquence (métaphysique). Vraies chez lui, non comptées : Vid, Min, Pd_F, K_F, Gar_F, Sds_F, Ver_F, Tri_0, Vrc, Min′_P, Min_I, Sh_0 | écarte Gar, Gar_n, Gar_N, Gar_d, Gar_0, Cg, Sds, Dn, Dv, Sh, Exe, Tri, Ord, V_R, Vrc_B, Rj2 et leurs voisines ; suspend les lectures de H1, Po_n, Po_c, Mth, Abs | Min_P, Min′, Min′_I, NF, Exfs, Or_Fi, un garant nécessaire personnel, K_e pour les nombres, H1′, Fsc, Uf, Dv_n : **métaphysique** ; Rj1 : épistémique. Des conjonctions, sans dire quelle prémisse est fausse : tenant Exf, Sds et Dn, Gar_d et Gar_0 ; sans condition, Exe et Ord | **épistémique** : ses trois thèses non-H3 et Lim_J n'ont pas de route ; il ne décrit pas comment ce qui juge vient de ce qui ne juge pas |
| **Sceptique** | rien parmi les hypothèses de M6 ; tient les résultats non conditionnels pour établis, sous Suivi, D44 à D50 et les corrections V | toutes les hypothèses de M6 et du débat, Exr, Exf, Exe et Rj2 comprises | Rj1 : épistémique | **épistémique** : il se sert d'une raison dont il ne dit pas qu'elle est fiable |
| **Moraliste** | Np, sans appui ; Exr, comme hypothèse | écarte toutes les autres et leurs négations, les siennes comprises (V_R, Vrc_B, En_V) | Rj1 : épistémique | **épistémique** : Np, une obligation dont il ne connaît pas l'origine |

**Contradiction logique** : aucune trouvée chez aucun. Cela ne montre pas qu'il n'y en ait pas ; les modèles de cohérence sont dits en partie 9.

**Coûts existentiels joints, non probants** : se fier à sa raison pour vivre sans pouvoir dire qu'elle le mérite (sceptique, moraliste, naturaliste) ; pour le nécessitariste, qu'au terme des causes rien n'ait voulu qu'il y ait une raison ; pour le théiste, s'il en vient à nier Vrc, que l'être qu'il dit personnel laisse une raison errer.

**Coûts reclassés**, au même critère pour tous (K5, D-16).

| Membre | Énoncés | Ancien type | Type définitif |
|---|---|---|---|
| Théiste | Min′, Min′_P, H1′ niées | épistémique, ou « aucun » | métaphysique, et épistémique ; par lui |
| | K_e (nombres, lois) et Min_I niées | épistémique | métaphysique ; par moi, à contester |
| | refus d'Exr | performatif | épistémique, hors D47 |
| Naturaliste | K_e (nombres), Min et Gar_n niées | épistémique | métaphysique ; par lui |
| Nécessitariste | Min_P, Exfs, K_e (nombres) niées | épistémique | métaphysique ; par lui |
| Sceptique | Exr suspendue | performatif | épistémique ; par lui |
| Moraliste | Pd, NecK, Po_c, K_0, Vid, En, En_V écartées | métaphysique | épistémique ; par lui |

**Lignes de fiche à récrire.** Les concessions sont signées dans les répliques ; elles se reportent telles quelles. Aucune fiche n'a changé ici.

| Fiche | Concessions à reporter | À récrire |
|---|---|---|
| [Théiste](../../population/ph-theiste.md) | [sa réplique](tour2/theiste.md), partie 5. D'abord : aucun appui pour aucun pont de la fiabilité vers `G`, ni pour Pd | l. 47, ligne N de M0 : « ses inférences valides l'engagent » devient « ce qui suit de ce qu'il tient, il le tient aussi, ou il se contredit » ; H1′, avec son coût ; K_e et Min_I, coût métaphysique ; lignes M6 à créer |
| [Naturaliste](../../population/ph-naturaliste.md) | [sa réplique](tour2/naturaliste.md), partie 6, « Ce que je retire » et « Ce que je concède », n° 1 à 6. D'abord, son n° 6 : rien dans M6 n'appuie `¬G` | l. 51, ligne N : retirer « obligent » ; ses trois coûts métaphysiques ; Fi_S remplacée par Fi_H ; Rj1 seule niée ; lignes M6 à créer |
| [Nécessitariste](../../population/ph-necessitariste.md) | [sa réplique](tour2/necessitariste.md), partie 5, « Je concède » et « Je retire ». D'abord : sur la fiabilité, `G` ne lui donne aucun avantage sur le naturaliste | H1′ niée, avec son coût ; coûts de Min_P, Exfs et K_e ; « tenant Exf » devant les conjonctions qui la demandent ; Rj1 niée, non écartée ; lignes M6 à créer |
| [Sceptique](../../population/ph-sceptique.md) | [sa réplique](tour2/sceptique.md), partie 9, n° 1 à 9. D'abord : il nie Rj1, « je n'en nie aucune » n'est plus vrai | lignes M6 à créer ; sa position sur les textes corrigés de M5 reste due, il le dit |
| [Moraliste](../../population/ph-moraliste.md) | [sa réplique](tour2/moraliste.md), partie 8, n° 1 à 11. D'abord : sur ce qui mène à `G` ou à `¬G`, sa position ne se distingue pas de celle du sceptique | Exr assumée ; Rj1 niée, Rj2 écartée ; sept coûts passés à épistémique ; Np sans « le plus lourd » ; lignes M6 à créer |

### 7. Le moraliste : constat

**Ce qu'il avoue.** Sur les hypothèses de M6 qui mènent à `G` ou à `¬G`, sa position ne se distingue pas de celle du sceptique (sa concession 11). Écarter un énoncé et sa négation, c'est le suspendre.

**Ce qu'il a apporté de propre.**

| Apport | Compte |
|---|---|
| Objections | 20, dont 17 fondées et 3 en partie ; aucune rejetée |
| Déjà faites par le sceptique | 8 en entier, 3 en partie ; 9 ne le sont pas. Le moraliste confirme ce compte |
| Routes | 4 des 20 ajoutées : T75 (h) et T79 (i) vers `G`, T80 (i) et (j) vers `¬G` |
| Hypothèses et sens | V_R, En_V, Vrc_B, Fi_N |
| Distinctions | valoir et obliger (Mo-13) ; le critère de « travailler » à écrire (Mo-12), puis sa table |
| Fait | les seuils différents d'une prémisse à l'autre (M6-6), trouvé aussi par le théiste et le sceptique ; non contrôlé |

**Ce qui reste de différence avec le sceptique.** Trois points.

| Point | Moraliste | Sceptique | Nature |
|---|---|---|---|
| Np | assumée, comme une obligation | une règle sous condition | thèse, déjà connue de M5 |
| Exr | assumée, comme hypothèse | suspendue | thèse, nouvelle ; aucune route vers `G` ou `¬G` n'en part |
| Rj1 | niée, parce qu'il tient la preuve de correction du cadre pour établie | niée, parce qu'il tient T72 pour établie | motif seulement : la position est la même depuis la réplique du sceptique |

Donc deux différences de thèse et une de motif. **Aucune ne porte sur ce qui mène à `G` ou à `¬G`.** Les options sont les mêmes aux onze décisions, M6-6 (c) comprise ; en M6-10, il demande seulement Vrc_B à côté.

**Constat pour l'utilisateur.** Par les objections, il ne fait double emploi qu'en partie : neuf sur vingt n'ont pas été faites par le sceptique. Par la position, il fait double emploi en M6 sur la question du module : compter les deux voix comme deux avis serait compter deux fois le même. Le constat de M5 est donc le même ici, avec une thèse de différence en plus, Exr. M7, sur l'obligation, est le module où Np devrait faire une différence. Je ne propose ni son maintien ni son retrait.

### 8. Questions pour l'utilisateur seul

Cette liste remplace celle du [bilan](bilan.md), l. 105-117 (D-19). Aucune réponse n'admet rien d'office. Sous chaque question, ce que la réponse décide, dans les deux sens quand il y en a deux.

1. Dans le néant, « si rien n'existe, alors rien n'existe » serait-il encore vrai ? (M6-1.) Un « oui » garde N et Sv ensemble. Un « non » refuse l'axiome N ; ou, si N est gardé, il dit qu'un néant total est impossible, contre l'hypothèse Sv tirée de ta remarque. Pour « deux et deux font quatre », la question se pose à part (Mth).
2. Tu as dit que, sans l'être nécessaire, « la logique ou les maths n'existent pas ». Voulais-tu dire que nos raisonnements seraient faux s'il n'existait pas ; que quelque chose doit porter leur validité, toujours la même chose ou non ; ou seulement que, s'il existe, ce qui vaut tient à lui ? (M6-3.) La première lecture, jointe à N, donne `G` d'emblée. La deuxième, H1_r, H1_p ou H1_u, est une prémisse de routes vers `G`, qui en demandent d'autres. La troisième, H1_c, ne mène pas à `G` ; avec Po_c, elle mène à `¬G`.
3. Une loi de la nature, une phrase vraie, un bien : sont-ce des choses, ou des façons de parler des choses ? (M6-4, K_e, En, En_V.) « Des choses » ouvre des routes vers `G`, qui demandent d'autres prémisses ; « des façons de parler » les ferme et ne donne à elle seule aucun camp.
4. Si des nombres existaient dans toute situation, sans dépendre de rien, dirais-tu « alors Dieu existe » ? (T75, D1.) D1 le dit. Un « non » demande de changer D1, ou d'y ajouter une condition.
5. Un constat peut-il montrer qu'un nombre existe ? Et qu'une chose raisonne ? (M6-2, Na-13.) Un « non » met la prémisse correspondante hors d'atteinte de l'observation : K_e pour les nombres, qui sert `G`, et Nb, sa contraire ; Exr, qui ne sert aucun camp seule.
6. Quand tu fais confiance à ta raison, veux-tu dire qu'elle tombe juste le plus souvent, qu'elle le ferait en toute situation, qu'elle a été faite pour cela, que c'est prouvé, ou que tu as le droit de t'y fier ? (M6-5.) La réponse fixe le sens de « fiable » dans tout le module.
7. Si l'on dit « le plus souvent », est-ce plus de la moitié, ou une autre part ? Et si une raison jugeait juste une infinité de fois et faux une infinité de fois, dirais-tu qu'elle se trompe, qu'elle est fiable, ou ni l'un ni l'autre ? (M6-6 ; partie 3.) Aucun camp n'y gagne, si la part est la même partout.
8. Une raison qui tombe juste a-t-elle besoin de quelque chose qui y contribue ? Et de quelque chose qui l'empêche de se tromper ? (Gar, `Assure`.) Ce sont deux demandes : seule la première est dans les routes écrites.
9. Une chose qui aurait pu ne pas exister peut-elle être ce garant ? (Gar_n.) Un « non » donne : seul un inévitable garantit. Avec un « oui » à la première demande de la question 8 et à la première de la question 13, il mène à un inévitable, et à `G` avec Pn_i, Pc partout et (b_L4). Un « oui » ferme cette route et ne donne à lui seul aucun camp.
10. Une origine sans dessein peut-elle donner une raison qui tombe juste ? (Sds.) Un « non » donne Sds, qui ne mène à `G` qu'avec Exf et Dn. Un « oui » n'exclut pas un dessein.
11. Si Dieu existe, une raison peut-elle se tromper au moins une fois sur deux ? (Vrc, Ord.) Un « non », joint à une seule raison de cette sorte, mène à `¬G` (T80 (d), (d′)). Un « oui » ferme cette route ; il ne dit pas que Dieu existe.
12. Si Dieu existe, *toute* raison qui tombe juste tient-elle à lui, ou a-t-elle été voulue ? (Gar_d, Dv.) Un « oui » est une prémisse de routes vers `¬G`, qui demandent aussi une raison fiable, et Gar_0 ou Sh. Un « non » les ferme ; il ne dit pas que Dieu existe.
13. Admets-tu qu'une chose au moins juge juste plus d'une fois sur deux ? Et qu'une chose au moins se trompe au moins une fois sur deux ? (Exf, Exe ; M6-8.) Chacune est une prémisse de routes vers les deux camps. L'examen n'a besoin ni de l'une ni de l'autre pour que ses preuves tiennent.
14. Un énoncé démontré par une raison dont on n'a pas prouvé la fiabilité est-il établi ? (Rj1 ; M6-9.) Un « non » donne Rj1 ; il n'arrête tout, dans les deux camps, qu'avec Rj2 et si les établissements ont un premier.
15. Quand tu demandes une garantie, demandes-tu qu'elle *existe*, ou que nous puissions *l'établir* ? (D49, D50.) T82 vise la seconde demande, non la première.
16. Un contrôle fait par un autre agent du même modèle suffit-il pour écrire DÉMONTRÉ au registre ? (Partie 3, D-21.) Un « non » demande un lecteur extérieur, ou un autre statut ; il touche tous les modules.
17. Admets-tu les définitions D44 à D50, une fois corrigées ? Un refus fait tomber les résultats qui emploient la définition refusée, dans les deux camps.

La question sur le maintien du cinquième philosophe, posée en M5 (n° 10), reste ouverte ; la partie 7 y ajoute le constat de M6.

### 9. Ce qui n'est pas contrôlé

- **Aucun script exécuté par moi.** Ce que je dis « vérificateur » l'est par lui, au tour cité ; le reste est à la main.
- **Ajouts des répliques, que le vérificateur n'a pas lus.** Listes de leurs auteurs, à reprendre en entier : [théiste](tour2/theiste.md), partie 6, n° 1 à 7 ; [naturaliste](tour2/naturaliste.md), partie 7, n° 1 à 9 ; [nécessitariste](tour2/necessitariste.md), partie 6, n° 1 à 9 ; [sceptique](tour2/sceptique.md), partie 7, n° 1 à 7 ; [moraliste](tour2/moraliste.md), partie 7, n° 1 à 6.
- **À la main, à encoder d'abord**, parce que des corrections s'y appuient :
  1. Exf, Gar_F, Gar_nF donnent `G` ; leurs témoins ; `G` rend vraies Gar_F et Gar_nF (K1, D-9).
  2. Les deux contre-modèles de seuil, et les conditions sur les deux seuils (partie 5.3, D-3).
  3. Le contre-modèle à Vrc, et le même pour Vrc_B (partie 3, D-16).
  4. T78 (d), « `¬G`, Ver_F et Exr donnent Exf », et son échec possible avec Tri_0 si (∞, ∞) n'est pas classé.
  5. T80 (i), récrite si V_R est accordée (K15).
  6. Le modèle qui rend Dn fausse sous `G` : `{g, c, d} / {g}`, `g → c`, `c → d`, `Fiable(d)`, `Vise(c, d, d)`.
  7. Le modèle de K18 : `¬G` vraie, Fidep fausse.
  8. T80 (d) avec Exe lue « une chose erre », sous chacune des trois positions sur (∞, ∞).
  9. Les ponts de T78, deux à deux.
- **Non encodable dans le script actuel, à relire à la main par un autre que l'auteur** : la phrase du sceptique pour D50 ; Rj1 et Rj2, avec la condition d'un premier établissement ; Mth ; T82 ; la phrase du registre ; les ensembles infinis de jugements ; les choix successifs.
- **Modèles de cohérence.** E-19 porte sur les positions du premier tour. Les positions finales y ajoutent H1′, Fsc, Uf, Dv_n et Min′_P : à refaire pour le théiste et le nécessitariste.
- **Table A.** Contrôlée pour les énoncés et les accompagnements que le vérificateur a essayés (29 hypothèses, 12 accompagnements). Elle n'est pas démontrée complète, ni la liste des routes.
- **À repasser au script après les corrections** : les 42 routes, avec leurs modèles communs et leurs témoins, sous le texte corrigé de `Erre` et de D49 ; les quatre cas de D49 ; les prémisses rendues vraies par la conclusion, les prémisses d'existence, les routes récrites et leurs mentions ; les tables A à D ; les comptes de la partie 2 ; la ligne ajoutée à M5 (V-20) ; les renvois et numéros de ligne.
- **Contrôle de M0 à M5 par un autre que l'auteur** : lu par titres, synthèses et tables, non ligne à ligne. « Déclaré » n'est pas « constaté ». Les corrections finales de M3 et de M5 sont sans contrôle postérieur constaté.
- **Le coût des corrections** (règle 2 de l'arbitrage) : estimé par lecture, non compté.
- **Mes apports propres**, à contester comme ceux d'un membre : le rapprochement d'E-2 et de Gar_nF ; le défaut trouvé dans la phrase de V-10 pour D50 ; le choix de « cercle d'emploi » ; K18 ; la règle de K20 ; le reclassement de K_e et de Min_I chez le théiste ; la réponse sur le contrôle de M0 à M5 ; les gloses des questions 3 à 8.
- **Non modifiés** : fiches, brouillon de M6, fichiers de M5, registre, section des verdicts provisoires.
