---
title: "Question de Dieu : M3, bilan, décisions et reports"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, decisions]
status: draft
updated: 2026-12-23
---

# M3, bilan, décisions et reports

## État

**M3 est clos à titre provisoire (2026-12-23), en attente de ratification par l'utilisateur** (provisoire (2026-12-23), à ratifier : [décisions provisoires](../../methode/decisions-provisoires.md), section M3). Débat rendu, corrections D-1 à D-33 appliquées, recontrôlées par le [vérificateur](tour2/verificateur-recontrole.md), puis ses quatorze corrections appliquées le même jour ([débat](debat.md), « Recontrôle après les corrections définitives »). Trois recontrôles au total ; les corrections du troisième n'ont été relues que par le formalisateur ([débat](debat.md), « Troisième recontrôle »). Aucune définition, aucune hypothèse, aucun axiome n'est admis par l'utilisateur.

Ce qui est transmis à M4 et aux modules suivants : « Transmis à la suite », ci-dessous.

## Validité

Verdicts et objections : [débat](debat.md). Au recontrôle, aucune conclusion de route ne tombe ; trois pas étaient invalides (le témoin « `r` vide » de g6, la donnée de durée, la phrase de M2 sur la finitude), avec des réserves ; tous sont corrigés. Les corrections issues de ce recontrôle ont été recontrôlées le 2026-12-23 ([second recontrôle](tour2/verificateur-recontrole-2.md)) : huit corrections en sont sorties, appliquées, puis relues par le formalisateur seul.

Contrôles mécaniques du [recontrôle](tour2/verificateur-recontrole.md), scripts aux [vérifications](../../annexes/verifications.md), section « M3, recontrôle après corrections (2026-12-23) » : `check_m3_recheck.py`, code 0, 32 contrôles, 109 489 024 couples de situations, 167 mutants ; `check_m3_witnesses.py`, code 0, 240 modèles, 1 630 clauses, 240 mutants ; `check_m3_other.py`, code 0, 22 contrôles, 49 mutants. Un contrôle borné n'est pas une preuve.

Le [troisième recontrôle](tour2/verificateur-recontrole-3.md) a porté sur la route n12, les épreuves perdues et les corrections laissées au formalisateur : `check_m3_recheck3.py`, code 0, 18 contrôles, 40 mutants ([vérifications](../../annexes/verifications.md), « M3, troisième recontrôle (2026-12-23) »). Ses corrections, appliquées, ont été relues à la main par le formalisateur seul.

Non contrôlé :

- les choix successifs ;
- plus de trois objets ou plus de deux situations ; le passé sans borne au-delà de quatre formes par chose et de deux instants arbitraires ;
- la seconde situation au-delà de son domaine, de sa cause et de la possibilité de Préc_f ;
- les témoins infinis au-delà de la troncature à 6 et à 12 ;
- L12 (iii), la convexité de L13 et l'allongement de T35, T36 (c) pour toute longueur : relus à la main ;
- les statuts, les renvois, le registre et le lexique : relus à la main ;
- n12 au-delà de trois choses et des trois formes de temps du troisième recontrôle : à la main ;
- la recherche d'épreuves au-delà de deux noms, sans `Dur_q`, maintenant ni propriété ;
- la vérité des prémisses et le choix de l'utilisateur entre les options.

## Ce que le module établit

Sur les modèles datés, donc sans la ligne 13. Tout énoncé sur le passé de la situation réelle porterait « SOUS HYPOTHÈSES ligne 13 et HTr », avec une durée nommée là où MC_d, PI_d ou Préc_ε y figure.

- Dater un modèle ne change aucun énoncé sans terme de temps (L10). Ni un commencement ni un passé sans fin ne tranche `G` ; aucun énoncé interne à une situation ne donne `G`, certains donnent `¬G` (T31).
- « Le passé est sans fin » a trois sens, « le monde a commencé » cinq (T33). L'un et l'autre sont concevables ; l'argument de la traversée et son miroir ont chacun une prémisse qui n'est pas établie (T34).
- Commencer, être présent à tout instant, être hors du temps, être contingent, inévitable ou nécessaire : aucune des neuf inférences examinées de l'un à l'autre n'est valide (T32).
- Une régression infinie de causes n'est pas un passé sans fin (T36 (a), (b)). Sous Préc_ε, « MC_d ou MC_v » donne (b) (T36 (c)) ; sous Acyc, la finitude la donne aussi (L11).
- Une cause qui a cessé d'être présente ne réfute pas Pc, sous D8 (a) (T38). L'ordre du temps ne donne pas celui des causes, ni l'inverse (T39).
- Treize routes vers `G`, douze vers `¬G`, chacune sous hypothèses (T44) ; douze conjonctions de prémisses incompatibles, en cinq groupes (T45).

## Ce que le module n'établit pas

- Ni `G`, ni `¬G`, ni `◇G`, ni l'existence d'un inévitable.
- Ni que le monde a commencé, ni que le passé est sans fin, ni même que la situation réelle a un temps (HTr).
- Aucune des hypothèses examinées. Aucune route de T44 n'a ses prémisses établies.
- Qu'il n'y ait pas d'autre route : « aucune route trouvée » dit seulement que le débat n'en a pas donné.
- Ce qu'une donnée mesurée sur l'âge du monde apporterait : le dépôt n'a pas de source (M3-10), et les relations datées n'ont pas statut d'observation (M3-1 bis).

## Routes par camp

Prémisses complètes, conclusions, mentions et témoins : T44 ([résultats](resultats.md)). « Fin L4 » : Pn_i, Pc partout et (b_L4). « Fin L7 » : Pn_i et Pc partout. Chaque route est DÉMONTRÉ SOUS HYPOTHÈSES toutes celles de sa ligne. Le nombre de lignes ne mesure rien : une hypothèse se découpe en autant de formes qu'on veut.

| Vers `G` | Prémisses | Vers `¬G`, en miroir | Prémisses |
|---|---|---|---|
| g3 | Com_i, Deb_c,i, E1, Pc, (b), choix successifs, fin L7 | n1 | Com_i, Deb_i |
| g4 | Ct, MC_ci, Com_i, E1, Pc, (b), choix successifs, fin L7 | n6 | HT0, MC_ci, et Com_i ou Cnt_i |
| g2 | MC_p, Préc_f, Pr_c, fin L7 | n5 | MC_p, Préc_f, Cnt_1, H2 (entraînée par `¬G`) |
| g13 | Ct, Com_1, bon ordre, E1, Pc, (b), choix successifs, fin L7 | n7 | HT0, Com_1, bon ordre |
| g8 | PI_d, Us_c, Fin, Suiv, une chose présente maintenant, fin L4 | n9 | PI_d, Us, Perm, HT0 |
| g6 | PI_d, Réal (entraînée par `G`, a PI_d pour condition), Suiv, une chose présente maintenant, fin L4 | n10 | PI_d, Cst (a PI_d pour condition) |
| g7 | HT0, Préc, MC_p, Pr_c, Pc partout, Pn_i | n12 | HT0, Préc, MC_p, Cnt_1, H2 (entraînée par `¬G`) |

« Une chose présente maintenant » (g6, g8 à g10) et « un contingent » (n3, n4) sont des hypothèses, inscrites avec leur refus ([hypothèses](hypotheses.md)) ; si M3-1 bis passe à (i), la première est une observation. En g10, elle est superflue avec Épu, Réal_B, ou Us_c jointe à Fin, non avec Réal.

Sans miroir trouvé :

| Route | Prémisses |
|---|---|
| g1 | E1, Pr_c, Préc_ε, « MC_d ou MC_v », fin L7 |
| g5 | Deb_c,2, premier instant occupé, fin L4 |
| g9 | PI_d, Réal_B (entraînée par `G`), Suiv, une chose présente maintenant, fin L4 |
| g10 | PI_d, Rep, Ct, une chose présente maintenant, et l'une de Épu, Réal, Réal_B, ou Us_c avec Fin, fin L4 |
| g11 | Préc_f partout, MC_p, Pr_c, Pn_i |
| g12 | Préc_f partout, Deb_c,2, premier instant occupé, Pn_i |
| n2 | Deb_i, Cnt_i |
| n3 | Préc_f, MC_ci, H2 (entraînée par `¬G`), un contingent, et Com_i ou Cnt_i |
| n4 | Préc_f, Nht et H2 (entraînées par `¬G`), un contingent |
| n8 | Iso, Préc_f, MC_ci, Com_i |
| n11 | D8 (b) où chaque instant est une situation possible, Deb_2 |

## Décisions retenues à titre provisoire

Options, motifs, et ce qui change si l'une est renversée : [décisions provisoires](../../methode/decisions-provisoires.md), section M3 ; tableau avec les camps : [index](index.md). En bref : M3-8 (r) ; M3-1 (a) ; M3-1 bis (ii) ; M3-1 ter (i) ; M3-2 (a) ; M3-3 deux sens indicés ; M3-4 (a) ; M3-5 (c) ; M3-6 (a) ; M3-7 (a) ; M3-9 (i) ; M3-10 (iii) ; M3-11 (i) ; M3-12 (i).

Effet de M3-1 bis (ii) : tout ce qui demande une observation datée s'écrit « si M3-1 bis passe à (i), alors… ». Cela touche D23, D24, la lecture de L13 et de T35 sur les observations, l'épreuve de Pc_m (T38 (c)) et la donnée de durée (T44). Le §1 et D18 ne changent pas.

## Ce qui revient à l'utilisateur seul

La liste complète est dans les [décisions provisoires](../../methode/decisions-provisoires.md), « Ce qui revient à l'utilisateur seul » ; pour M3, en particulier :

- Ratifier ou renverser les quatorze décisions retenues à titre provisoire.
- Compter ou non les **faits datés comme observations** (M3-1 bis).
- Répondre à la question de M3-2 : dans une situation qui a un temps, une chose peut-elle exister sans avoir été, être ni devoir être présente à aucun instant ?
- Admettre ou non la **ligne 13** des [prémisses](premisses.md), l'extension du langage d'analyse aux instants. Si elle est refusée, les résultats sur les modèles datés restent ; les énoncés sur le passé réel se relisent sous D21 (b), ou se retirent.
- Admettre ou non les **définitions** D21 à D27 et le complément de D8.
- Porter une hypothèse au rang d'**axiome**, choix successifs compris.
- Changer la **forme de (b)**.
- Poser une **thèse sur le passé réel** : MC ou PI, dite de la situation réelle.

## Clause 4 de « sert » et choix successifs

La clause 4 (`P` non superflue) n'est pas établie pour les choix successifs en g3, g4 et g13 : aucun modèle n'est écrit, et, si le principe est vrai, aucun ne les met en défaut. Elle est établie avec (b_fin) à la place de (b) et des choix (T43).

### Emplois des choix successifs dans M0 à M2

Statut complété au résultat même, au registre et, s'il y a lieu, au lexique : L7 ; T19 (a) ; T20, par L7 et T19 (a) ; T26 (c) et (d) ; T27 ; T29 (b) ; et « (b) entraîne (b_L4) » ([m0-hypotheses](../m0/hypotheses.md)). L4 n'emploie que (b_L4) : son statut ne change pas.

Ces textes citent l'un de ces résultats et héritent de la mention ; ils ne sont pas récrits :

- M0 : [hypothèses](../m0/hypotheses.md), valeurs du paramètre ; [bilan](../m0/bilan.md), charge de `G`, lignes « être inévitable » et Pr, Pr_c.
- M1 : [prémisses](../m1/premisses.md), ligne 24 ; [paramètres](../m1/parametres.md), routes de chaque valeur ; [bilan](../m1/bilan.md), Pr et Pr_c, T19, points 4.
- M2 : [hypothèses](../m2/hypotheses.md), Pr_c, Pr_i, Cont, Nec, H2 ; [définitions](../m2/definitions.md), effets d'Acyc ; [résultats](../m2/resultats.md), « Ce que la valeur fixée change ».
- Socle : [registre](../../socle/registre.md), lignes Pn_i, Pc, Cont, Pr_c, Pr_i ; [cadre](../../socle/cadre/4-definitions.md), D2, D4 et le paramètre.

## Ce qui échappe au fini

Tout temps sans premier instant, les temps `1/n`, les régressions infinies de causes, PI_d, L12 (iii), les routes g1, g6, g8 à g10, n9 et n10, les choix successifs, et la généralité des résultats en `Ω`, `𝒱` et `Θ`. Un temps fini rend MC_t, MC_d et MC_c1 vraies d'office : un contrôle fini n'éprouve pas une implication dont elles sont prémisses. Détail : [résultats](resultats.md), « Contrôle mécanique ».

## Points ouverts, sans correction

- T36 sous un ordre partiel des instants : aucune preuve.
- Ce que dit `¬E(a)` face à un enregistrement daté ; l'asymétrie du passé et du futur devant les enregistrements.
- Si `¬Avec(a, a)` peut s'enregistrer.
- Les routes sans miroir trouvé.

## Transmis à la suite

| Énoncé | Contenu | Module |
|---|---|---|
| Perm | un inévitable peut-il être présent à certains instants seulement ? | M4 |
| Cause hors du temps | où elle est requise (T37 (d), (f), T42 (a)) ; M3 n'établit ni qu'elle ait une propriété relevant de H3, ni qu'elle en soit privée, ni qu'elle soit unique | M4 |
| Le monde pris comme une chose | D27 évite cette lecture | M4 |
| Variation d'une propriété dans le temps | deux observations `F(a)` et `¬F(a)` se retirent, le §1 ne datant pas : coût déclaré (M3-1 ter) | M4, M8 |
| Statut des instants | ligne 13, D21 (b), route de la forme de Abs appliquée à un instant | M6 |
| Pr_c, Pr_i, U0, Com | comparaison d'ensemble des coûts, avec les paires de T44 | M9 |
| Âge du monde | dès qu'une source est fournie, aux conditions que l'utilisateur aura admises ; « au moins `q` », jamais « pas davantage » | M3 |

Aucun module n'emploie un énoncé sur le passé réel sans la mention « SOUS HYPOTHÈSES ligne 13 et HTr ».

## Reports

Faits le 2026-12-23, sans rien admettre : [registre](../../socle/registre.md) (hypothèses, définitions « proposée, retenue à titre provisoire », L10 à L13, T31 à T45) ; [lexique](../../lexique.md) ; restes de M2 (formule et motif d'Acyc, statut du cinquième cas et de T24, choix successifs, T18).

Non faits :

- Cadre, D8 : la note « Quand M3 définira « temps », il ajoutera… » reste telle quelle tant que l'utilisateur n'a pas admis le complément.
- Cadre, §1 et D18 : rien, sauf si M3-1 bis passe à (i).
- Les quatre fiches prennent position sur n12 : reporté à l'ouverture de M4.
- [M2, bilan](../m2/bilan.md), décision 8 : l'option expose encore l'ancien motif d'Acyc ; texte de décision, laissé daté.
- Fiches de la population, à reprendre par leurs auteurs, pour la formule « jusqu'à ratification » : nécessitariste, lignes 61, 86 et 101 ; naturaliste, lignes 20 et 99.
- Textes datés, au choix de l'orchestrateur : débat de M2, lignes 225 et 257 ; vérifications, lignes 270 et 3598.
