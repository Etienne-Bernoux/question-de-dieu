---
title: "Question de Dieu : M3, certifications croisées des fiches"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, certification]
status: draft
updated: 2026-12-23
---

# M3, certifications croisées des fiches

Objet : les lignes ajoutées ou révisées le 2026-12-23 dans les quatre fiches (commits 131d701, ff7e892, aafe8b0, c19e856, c4ce0f2), et elles seules. Chaque section est écrite de la place du certificateur, telle que sa fiche la décrit. Les notes sont lues à l'état a6ed14a : [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md), [décisions provisoires](../../../methode/decisions-provisoires.md), [recontrôle](verificateur-recontrole.md), [second recontrôle](verificateur-recontrole-2.md).

Certifier, c'est dire que la ligne rend les notes et que le membre assume ce qu'elle implique ; ce n'est accréditer aucune de ses prémisses. « l. » renvoie au numéro de ligne du fichier de la fiche à l'état c4ce0f2. « Lourd » : l'écart change ce que la ligne fait dire aux notes, ou tait une charge d'un seul camp. « Mineur » : précision. « Postérieur » : la ligne était conforme quand elle a été écrite ; les décisions ont été amendées ensuite (a6ed14a). Les fiches et les notes ne sont pas modifiées ici. Les preuves sont contrôlées à la main ; un script n'a servi qu'à vérifier que chaque passage cité à corriger figure bien dans la fiche.

| Fiche | Certificateur | Verdict |
|---|---|---|
| [théiste](../../../population/ph-theiste.md) | naturaliste | CERTIFIÉE AVEC ÉCARTS |
| [naturaliste](../../../population/ph-naturaliste.md) | théiste | CERTIFIÉE AVEC ÉCARTS |
| [nécessitariste](../../../population/ph-necessitariste.md) | sceptique | CERTIFIÉE AVEC ÉCARTS |
| [sceptique](../../../population/ph-sceptique.md) | nécessitariste | CERTIFIÉE AVEC ÉCARTS |

Deux constats valent pour les quatre fiches.

- **Mention réfutée** (« un contingent existe », « entraînée par `¬G`, sur E1 », retirée par a9f3de9) : aucune fiche ne la reprend. Le sceptique la cite (l. 111) pour la rejeter ; le nécessitariste (l. 118) et le naturaliste (l. 128) ne s'en servent pas.
- **Autorité et vocabulaire** : recherche par mots dans les lignes ajoutées, aucun auteur, école ni consensus invoqué. « Dieu », employé par le seul théiste, l'est au sens de D1, un être nécessaire, rien de plus.

## 1. Fiche du théiste

Certificateur : le naturaliste. Fiche : `population/ph-theiste.md`. Verdict : **CERTIFIÉE AVEC ÉCARTS**.

### La dérivation de la ligne T44, routes vers `¬G` (l. 132)

Énoncé : dans la situation réelle `r`, sans Pn_i, donc sans `G`, les hypothèses E1, Pr_c, Pc, (b) et les choix successifs excluent les prémisses de chaque route n, sauf n4 et n11.

**Verdict : VALIDE pour les neuf routes n1 à n3 et n5 à n10.** Deux précisions sont à porter à la ligne ; aucune ne fait tomber un pas.

Pas commun. E1 donne une chose dans `r`. Pc, (b) et les choix y arrêtent toute suite de causes sur une chose `z` sans cause ; Pr_c interdit qu'elle soit contingente. `z` est donc un inévitable sans cause (T26 (c)).

| Route | Contradiction obtenue dans `r` | Verdict |
|---|---|---|
| n1 | Deb_i : `z` a commencé ; Com_i : `z` a une cause | VALIDE |
| n2 | Deb_i, puis Cnt_i : `z` est contingent | VALIDE |
| n3 | un contingent a une cause (Pr_c) ; sa suite de causes s'arrête sur `z′`, sans cause, donc inévitable (Pr_c) ; `z′` est cause du terme précédent, donc dans le temps (Préc_f) ; il a commencé (MC_ci) ; Com_i lui donne une cause, ou Cnt_i le rend contingent. H2 n'est pas employée | VALIDE |
| n5 | MC_p, Préc_f, Pr_c et Cnt_1 ne sont pas vraies ensemble (T45 (b)) ; ni (b) ni les choix ne servent | VALIDE |
| n6 | HT0 : `z` est dans le temps ; MC_ci : il a commencé ; Com_i lui donne une cause, ou Cnt_i le rend contingent | VALIDE |
| n7 | HT0 et le bon ordre : `z` a un premier instant ; Com_1 : il a une cause | VALIDE |
| n8 | `z` n'est pas effet ; Iso : il est cause ; Préc_f : il est dans le temps ; MC_ci, puis Com_i : il a une cause | VALIDE |
| n9 | HT0 et Perm : `z` est présent à tout instant ; PI_d et Us l'excluent | VALIDE |
| n10 | PI_d et Cst : `z` a une cause | VALIDE |

Exceptions.

- **n4 : fondée.** Préc_f, Nht, H2 et un contingent restent compatibles avec les cinq hypothèses : deux inévitables sans être nécessaire, H2 vraie à vide.
- **n11 : fondée, mais pour une raison que la ligne tait.** La preuve n'emploie que l'inévitabilité de `z` ; or n11 dit que chaque instant est une situation possible, et Deb_2 qu'un instant de chaque chose précède sa présence. Si les cinq hypothèses étaient tenues sous D8 (b), `z`, présent à chaque instant, contredirait Deb_2. L'exception tient à ce que Pc tombe sous D8 (b), là où un effet survit à ses causes (T38 (d)) : l'inévitable `z` n'y est plus obtenu.
- **Portée trop courte.** « Dans les autres situations, son refus ne repose que sur `G` » : le membre assume Pr_c, Pc et (b) dans toute situation ; la dérivation y vaut dès que la situation n'est pas vide, E1 ne servant qu'à le garantir dans `r`. Seules les situations vides, avec n4 et n11, restent à la charge de `G`.

### Écarts

| Ligne de la fiche | Écart | Preuve | Correction au mot près |
|---|---|---|---|
| l. 132, T44, routes vers `¬G` | portée trop courte, exception n11 sans motif | ci-dessus | « (RC, dérivation à contrôler) » → « (RC, dérivation contrôlée à la main : [certifications](../modules/m3/tour2/certifications.md)) ». « Contre n4 et n11, et dans les autres situations, son refus ne repose que sur `G`. » → « La même dérivation vaut dans toute situation non vide, Pr_c, Pc et (b) y étant assumées. Contre n4, et dans les situations vides, son refus ne repose que sur `G` ; contre n11 aussi, parce que Pc, d'où vient `z`, tombe sous D8 (b) là où un effet survit à ses causes (T38 (d)). » |
| l. 101, ligne 13 et HTr | **lourd**, contrainte 4 : sous (b1), la ligne nomme les routes vers `¬G` qui perdent une prémisse et tait celles de son camp | décisions, M3-1 : HT0 et Deb_i y sont fausses, donc g7 aussi perd une prémisse ; si un instant est contingent, Ct et Deb_c,i le sont aussi | « et n1, n2, n6, n7 et n9 y perdent une prémisse » → « et n1, n2, n6, n7 et n9 y perdent une prémisse, g7 aussi (HT0) ; si un instant y est contingent, g4, g10 et g13 y perdent Ct, et g3, g5 et g12, Deb_c,i » |
| l. 129, T37, T42 | choix successifs tus là où la preuve les emploie | T37 (b), T42 (a) ; hypothèses, « Choix successifs » | « ne conclut pas sans Deb_c,i, ou Ct, puis Pn_i et Pc partout » → « ne conclut pas sans Deb_c,i, ou Ct, et les choix successifs, puis Pn_i et Pc partout » |
| l. 113, Préc | énumération incomplète, règle 7 : nier Préc_f ouvre quatre cas, non deux ; la l. 132 le dit plus largement | hypothèses, « Si tu nies Préc », « Si tu nies Préc_f » | « donc à affirmer l'une ou l'autre » → « donc à affirmer l'une ou l'autre, ou un effet hors du temps, ou une cause présente seulement après l'effet ou entre ses présences » |
| l. 123, Choix successifs | « sert » affirmé, alors que la clause 4 n'est pas établie ; la l. 107 de la même fiche le dit bien | hypothèses, table de tête et « Choix successifs » ; T44, « Fins » | « et elle sert encore `G` avec (b) et les prémisses de L7 » → « et elle reste signalée du côté de `G`, avec (b) et les prémisses de L7 » |
| l. 103, D23 | postérieur : la perte d'épreuve n'est pas égale ; ici l'écart est au détriment du membre certifié | décisions, Signalement, point 2 : Pc_m et Préc, vers `G`, perdent leur épreuve ; aucune trouvée du côté de `¬G` seul | « et les deux camps sont privés d'épreuve sur le temps » → « et les deux camps perdent des épreuves sur le temps, non les mêmes : du côté de `G` seul, celles de Pc_m et de Préc ; du côté de `¬G` seul, aucune trouvée » |
| l. 102, 103, 105 à 107, 111, 112, 114 à 121, 124 à 132 | coûts énoncés sans leur classe | protocole, contrainte 3 ; population, règle 7 ; les l. 100, 101, 104, 108 à 110, 113, 122 et 123 classent | insérer « coût métaphysique : » devant : « un être nécessaire peut n'être plus présent » (l. 102), « une chose existe sans avoir commencé » (l. 111), « une chose hors du temps peut être contingente » (l. 114), « sans Perm, un être nécessaire » (l. 118), « Il laisse ouvert qu'une infinité » (l. 121), « Pr_c, le coût le plus lourd » (l. 131), et devant chaque coût de la l. 132. Insérer « coût épistémique : » devant : « Pc perd son épreuve » (l. 102), « aucun fait daté n'entre » (l. 103), « il renonce à » (l. 114, 117, 120), « plus d'épreuve par une cause disparue » (l. 131). Les autres lignes ne portent pas de coût propre : y écrire « aucun coût propre » |

Contrôlées et exactes au fond : l. 93, 102, 108, 110 à 112, 114 à 121, 124 à 128, 130, 131. Le membre nomme la charge la plus lourde de sa route (Pr_c), refuse de compter les routes et dit que toute route vers `G` emploie une prémisse qui ne se constate pas : fidèle à T31 (c) et à T44.

## 2. Fiche du naturaliste

Certificateur : le théiste. Fiche : `population/ph-naturaliste.md`. Verdict : **CERTIFIÉE AVEC ÉCARTS**.

### L'incohérence déclarée ouverte (thèse 3, l. 20 ; l. 118 ; « À résoudre », point 5 (a))

**Verdict : FONDÉE, sous condition.** Elle est sans objet sous M3-1 bis (ii), état en vigueur, et la fiche le dit. Sous (i), elle est réelle.

1. Sous (i), `Avant`, `Avec` et `Dur_q` entrent au langage objet, et les clauses de D23 et D24 deviennent des conditions posées sur leurs extensions. `¬∃x Avant(x, x)` est alors un énoncé du langage objet, de la forme que la thèse 3 réserve à la logique, aux définitions et à trois énoncés nommés.
2. L'issue « elles font partie du sens des relations » ne suffit pas à elle seule. L'irréflexivité de la cause fait partie de D4, et la thèse 3 la nomme quand même. Même traitement, donc même obligation de nommer.
3. L'exemple de la fiche est exact mais incomplet. Les mêmes conditions donnent `¬∃x ∃y (Avant(x, y) ∧ Avant(y, x))`, `¬∃x ∃y (Avant(x, y) ∧ Avec(x, y))` et, pour tout nom `b`, `¬∃x (Avant(x, b) ∧ ¬E(b))`.

Ce n'est pas une contradiction de sa position actuelle : elle est déclarée, et la liste reste à réviser si (i) est retenue.

### Écarts

| Ligne de la fiche | Écart | Preuve | Correction au mot près |
|---|---|---|---|
| l. 140, T37, T42 | **lourd**, contrainte 4 : « même forme » cache des prix inégaux ; à Com_i et à son énoncé sur le commencement, la route vers `G` ajoute E1, Pc partout, (b), les choix et Pn_i ; celle vers `¬G`, rien | T37 (a), (b) ; T44, n1 et g3. L'écart joue contre le camp du certificateur, et il est dit pour cela | « T37 (a) et (b) ont même forme : Com_i sert `¬G` avec Deb_i, `G` avec Deb_c,i. » → « T37 (a) et (b) se répondent, à prix inégal : Com_i sert `¬G` avec Deb_i seule, `G` avec Deb_c,i, E1, Pc, (b), les choix successifs, puis Pn_i et Pc partout. » |
| l. 128, Réal, Suiv, Us | **lourd** : la donnée `Dur_q` est la version résumée que le recontrôle a jugée INVALIDE ; il y manque l'instant auquel la durée est comptée | T44, paragraphe sur la donnée de durée ; second recontrôle | « Alors une donnée `Dur_q` plus longue que `B`, avec Réal_B et Suiv, mènerait à un inévitable » → « Alors une donnée `Dur_q(a, e)`, `q > B`, l'instant de `e` à la durée `q` de `a` étant maintenant, mènerait, avec Réal_B et Suiv, à un inévitable » |
| l. 128, même ligne | règle 7 : « un contingent existe » suspendu, Suiv, Rep, Us et Us_c écartées, sans coût écrit | hypothèses ; T44, g6, g8 à g10, n9 | ajouter à la fin : « « Un contingent existe » : l'affirmer nierait Nec, qu'aucun constat ne donne (ligne M0 Nec) ; la nier, E1 étant tenu, affirmerait un inévitable ; `¬G` et E1 ne la donnent pas. Suiv, Rep et Us_c serviraient `G` (g6, g8 à g10), Us `¬G` (n9) : coût métaphysique, il laisse ouverts une chose présente après un instant vide et un contingent aussi éloigné qu'on veut. » |
| l. 142, routes g1 à g13 | règle 7 : deux branches manquent au groupe g6, g8, g9, g10 | T44 : ces quatre routes emploient « une chose présente maintenant » ; Fin entre aussi en g10 avec Us_c | « ou une infinité de choses (g8), ou la fin fausse » → « ou une infinité de choses (g8, ou g10 avec Us_c), ou rien de présent maintenant, ou la fin fausse » |
| l. 125, Préc | énumération incomplète | hypothèses, « Si tu nies Préc », « Si tu nies Préc_f » | « laisse ouvert qu'une cause ne soit présente qu'avec son effet, ou après lui » → « laisse ouvert qu'une cause ne soit présente qu'avec son effet, après lui ou entre ses présences, et, pour Préc_f, que la cause ou l'effet soit hors du temps » |
| l. 123, Com_1, Com_2 | n3 omise ; T17 citée pour un énoncé qu'elle ne porte pas (elle traite de Pr et de Pr_c) | T44, n3 ; T17 ; hypothèses, Com_i | « l'admettre lui ouvrirait n1, n6, n7 et n8 vers `¬G` » → « l'admettre lui ouvrirait n1, n3, n6, n7 et n8 vers `¬G` ». « ne l'établit ni ne le réfute (T17) » → « ne l'établit ni ne le réfute (même construction qu'en T17) » |
| l. 107, Pc | la condition porte sur les deux membres de la phrase, la ligne ne l'écrit que pour le second | hypothèses, Pc ; décisions, Signalement, point 2 : « Pc jointe à HT0 » perd son épreuve sous (ii) | « Pc la retrouverait jointe à HT0, qu'il écarte ; Pc_m est exposée si M3-1 bis passe à (i) » → « Si M3-1 bis passe à (i), Pc la retrouverait jointe à HT0, qu'il écarte, si `¬Avec(a, a)` peut s'enregistrer, et Pc_m serait exposée » |
| l. 118, D23 | postérieur : perte dite égale, elle ne l'est pas | décisions, Signalement, point 2 | « Les deux camps sont privés d'épreuve également. » → « Les deux camps y perdent, non à égalité : du côté de `G` seul, les épreuves de Pc_m et de Préc ; du côté de `¬G` seul, aucune trouvée. » |
| l. 118, même ligne | exemple incomplet (point 3 ci-dessus) | D23, D24 | « telle `¬∃x Avant(x, x)`, hors de la liste fermée de la thèse 3 : il devrait réviser cette liste, ou montrer » → « telles `¬∃x Avant(x, x)`, `¬∃x ∃y (Avant(x, y) ∧ Avec(x, y))` ou, pour tout nom `b`, `¬∃x (Avant(x, b) ∧ ¬E(b))`, hors de la liste fermée de la thèse 3 : il devrait y ajouter une entrée, « les conditions qui lient `Avant`, `Avec` et `Dur_q` à la présence », même s'il montre » |
| l. 134, (b_fin), (b_ens) | « sa seule épreuve » : L7 garde celle de Pc | T24, T43 (d) | « et perdrait sa seule épreuve » → « et perdrait son épreuve par un cycle observé ; il ne lui resterait que celle de Pc, par `¬E(a)`, qu'aucune absence datée ne donne » |
| l. 129, Perm, Iso, Cst | prémisse omise | T44, n9 | « Perm sert n9 avec Us et HT0 » → « Perm sert n9 avec PI_d, Us et HT0 » |
| l. 131, Fin | routes omises | T44, g8, g10 | ajouter après « non. » : « Avec Us_c, elle entre aussi en g8 et en g10. » |
| l. 139, T36, T40 | portée omise | T44, g11 : Préc_f partout | « ni MC_p, Préc_f, Pr_c et Pn_i (T40, g11) » → « ni MC_p, Préc_f partout, Pr_c et Pn_i (T40, g11) » |
| l. 116, temps | mineur : « accepte » une hypothèse que l'utilisateur seul admet | prémisses, ligne 13 | « accepte la ligne 13 » → « assume la ligne 13 comme hypothèse » |
| l. 117, D8 (a) | mineur : n11 ne vaut que dans la forme de D8 (b) où chaque instant est une situation possible | T44, n11 | « (b) lui offrant la route n11 avec Deb_2 » → « (b), si chaque instant est une situation possible, lui offrant la route n11 avec Deb_2 » |
| l. 132, 134 | coûts non classés | protocole, contrainte 3 | l. 132 : « état en vigueur : Pc_m » → « coût épistémique : en l'état, Pc_m ». L. 134 : « (b_fin) et (b_ens) servent » → « coût épistémique de les suspendre : il renonce à des énoncés qui dispensent des choix successifs. (b_fin) et (b_ens) servent » |

Contrôlées et exactes : thèses 1 et 3, critère positif, l. 63, 66, 70, 71, 73, 83, 96 à 99, 106, 110, 112 à 114, 119 à 122, 124, 126, 127, 130, 133, 135 à 138, 141, 143. Le membre dit lui-même que onze routes mènent à ce qu'il tient et que `¬G` reste chez lui sans route ni source : aucun coût tu sur ce point.

## 3. Fiche du nécessitariste

Certificateur : le sceptique. Fiche : `population/ph-necessitariste.md`. Verdict : **CERTIFIÉE AVEC ÉCARTS**.

### « Aucun modèle n'est écrit où les choix successifs manquent » (l. 83 ; l. 137, point 4)

**Verdict : exact, mais incomplet ; et la question laissée ouverte au point 4 est tranchée.**

- Exact : T44, « Fins », et la réserve des hypothèses disent qu'aucun témoin n'est écrit. La clause 4 de « sert » n'est donc pas établie pour ce principe.
- Tranché : « requis, ou seulement employés ». Ils sont requis en L7, T26 (c), T37 (b) et (d) : ces énoncés, s'ils valaient sans le principe, le démontreraient (réplique du [sceptique](sceptique.md), 1.1 ; repris aux décisions, M3-12). Construction : un ensemble `X` où toute chose est en relation avec une autre ; `r` a pour domaine les couples `(x, n)`, `(y, n+1)` étant cause de `(x, n)` si et seulement si `R(x, y)`. E1, Pc et Pr_c y valent, et rien n'y est sans cause ; (b) y est donc fausse, ce qui donne la suite infinie que le principe affirme.
- La même construction vaut pour T19 (a) : toute chose y a une cause, donc Pr y vaut sous « aucune retenue ». Cette adaptation est faite ici, à la main ; elle n'est pas dans les notes.
- Conséquence : si le principe est vrai, aucun modèle ne le met en défaut. Que le modèle manque n'est pas un travail inachevé.
- La fiche se contredit : sa l. 121 dit déjà que, sans le principe, (b) pourrait être vraie à vide sans que rien soit sans cause. La l. 137 est à aligner sur elle.

### Écarts

| Ligne de la fiche | Écart | Preuve | Correction au mot près |
|---|---|---|---|
| l. 137, « À résoudre », point 4 | **lourd** : question donnée pour ouverte, tranchée ; contredit la l. 121 | ci-dessus | « si les choix successifs sont requis, ou seulement employés, aucun modèle n'étant écrit où ils manquent » → « si les choix successifs sont vrais : ils sont requis en L7, T26 (c), T37 (b) et (d), qui sans eux les démontreraient, et aucun modèle n'est écrit où ils manquent » |
| l. 83, Pr | incomplet | ci-dessus | « Pour les choix successifs, aucun modèle n'est écrit (révision déclarée » → « Pour les choix successifs, aucun modèle n'est écrit, et, si le principe est vrai, aucun ne le met en défaut ; T19 (a) sans lui le démontrerait (révision déclarée » |
| l. 111, HTr, MC, PI | **lourd** : conditions de « MC_d ou PI_d » incomplètes ; g4 omise | T35, D26 : la ligne 13 et HTr sont requises ; T44, g4 : MC_ci | « si `r` a un temps et une durée nommée, MC_d ou PI_d est vraie » → « sous la ligne 13 et HTr, pour une durée nommée, MC_d ou PI_d est vraie de `r` ». « aux routes g1, g2 et g6 à g11 » → « aux routes g1, g2, g4 et g6 à g11 » |
| l. 112, Ct, HT0, Nht | **lourd**, contrainte 4 : g10 omise, et le double emploi de HT0 tu | T44, g7, g10, n6, n7, n9 ; décisions, Signalement, point 2 | « Poser Ct servirait `G` (g4, g13) : il y renonce. » → « Poser Ct servirait `G` (g4, g10, g13) : il y renonce. Poser HT0 servirait `¬G` (n6, n7, n9), et `G` avec Préc, MC_p et Pr_c (g7). ». « Jointe à Pc, HT0 rendrait à Pc une épreuve » → « Jointe à Pc, HT0 rendrait à Pc une épreuve, si M3-1 bis passe à (i) et si `¬Avec(a, a)` peut s'enregistrer » |
| l. 114, Suiv, Rep, Us, Us_c | contrainte 4 : le camp de Suiv et de Rep, le sien, est tu | T44, g6, g8, g9 (Suiv), g10 (Rep) | « Us_c servirait `G` avec Fin (g8, g10), Us sert `¬G` (n9) : aucune n'a de motif démontré, et il renonce à l'une comme à l'autre » → « Suiv servirait `G` (g6, g8, g9), Rep aussi (g10), et Us_c avec Fin (g8, g10) ; Us sert `¬G` (n9) : aucune n'a de motif démontré, et il renonce à toutes » |
| l. 110, Préc | énumération incomplète | hypothèses, « Si tu nies Préc », « Si tu nies Préc_f » | « Les écarter laisse possibles une cause présente seulement avec son effet, et une cause présente seulement après lui » → « Les écarter laisse possibles une cause présente seulement avec son effet, seulement après lui, ou entre ses présences, et, pour Préc_f, une cause ou un effet hors du temps » |
| l. 122, (b_fin), (b_ens) | mineur : « sans que (b) l'entraîne sans les choix » se lit comme un résultat ; T43 (b) donne la réciproque sous les choix | T43 (b) | « elle entraîne (b) sans que (b) l'entraîne sans les choix » → « elle entraîne (b), et la réciproque demande les choix (T43 (b)) » |
| l. 117, bon ordre, premier instant | mineur : route omise | T44, g12 | « un premier instant occupé sert `G` avec Deb_c,2 (g5) » → « un premier instant occupé sert `G` avec Deb_c,2 (g5, g12) » |
| l. 121, choix successifs | mineur : T20 omise | T20, statut | « L7, T19 (a), T26 (c), (d), T27 » → « L7, T19 (a), T20, T26 (c), (d), T27 » |
| l. 100 à 128 | coûts non classés sur toutes les lignes M3 | protocole, contrainte 3 ; population, règle 7 | insérer « coût métaphysique : » devant : « un être nécessaire peut n'être plus présent » (l. 102), « L'écarter laisse ouvert qu'un inévitable » (l. 107), « L'écarter laisse possibles un contingent » (l. 108), « la nier affirmerait un inévitable » (l. 109), « Les écarter laisse possibles » (l. 110), « nier HT0 affirmerait » (l. 112), « Suiv exclurait » (l. 114), « Tant qu'elle est suspendue » (l. 115), « Pr_c, le coût le plus lourd » (l. 126). Insérer « coût épistémique : » devant : « une hypothèse n'a plus de camp » (l. 100), « Pc perd son épreuve » (l. 102), « aucun énoncé daté n'est une observation » (l. 104), « il refuse ces gains » (l. 110), « il renonce, dans `r` » (l. 111), « s'en servir pour `G` » (l. 113), « il affirme une suite » (l. 121), « (b_fin) le dispenserait » (l. 122). Ailleurs : « aucun coût propre » |

Observation, sans correction due : la l. 128 donne des appuis sans `G` contre n1, n5, n6 (avec Com_i), n7 et n10. Tenant aussi Pr_c, le membre a droit à la dérivation contrôlée en section 1, qui ajoute n2, n3, n6 avec Cnt_i, n8 et n9. Il en dit moins qu'il ne pourrait ; ce n'est pas une faute.

Contrôlées et exactes au fond : thèses 1 à 3, « Ce qu'il défend », l. 60, 61, 65, 68, 81, 82, 84, 86, 88, 89, 91, 92, 94, 96, 98, 99, 101 à 109, 113, 115, 116, 118 à 120, 123 à 128, 130. Le membre refuse de tirer `G` de Réal, qu'il ne tient que par `G`, et le dit : aucun cercle.

## 4. Fiche du sceptique

Certificateur : le nécessitariste. Fiche : `population/ph-sceptique.md`. Verdict : **CERTIFIÉE AVEC ÉCARTS**.

| Ligne de la fiche | Écart | Preuve | Correction au mot près |
|---|---|---|---|
| l. 118, cohérence de l'ensemble | **lourd**, contrainte 4 et règle 7 : huit des groupes exclus contiennent `G`, aucun `¬G`. Qui suspend les deux assume les exclusions des deux côtés ; n7 et n10 manquent aussi | T44 : chaque route démontrée exclut ses prémisses avec la négation de sa conclusion ; T45 ne liste pas les g | « et {E1, Fin, Acyc, U0} (L11). » → « et {E1, Fin, Acyc, U0} (L11), et, des deux côtés, les prémisses de chaque route de T44 avec la négation de sa conclusion : celles de g1 à g13 avec `¬G`, celles de n7 et de n10 avec `G`. » |
| l. 107, HTr | **lourd** : nier HTr est mal rendu ; et la ligne 13 manque à la condition, que sa propre l. 101 donne | hypothèses, HTr ; D21 (a) ; T35 | « La nier, ce serait poser que rien n'est dans le temps » → « La nier, ce serait poser que la situation réelle n'a aucun instant, ou qu'« avant » n'y ordonne pas tous les instants entre eux ». « il ne tient que « si HTr, l'une des deux » » → « il ne tient que « si la ligne 13 et HTr, l'une des deux, pour une durée nommée » » |
| l. 107, même ligne | mineur : une observation `Avant(a, b)` donne des instants, non l'ordre total | D21 ; fiche du naturaliste, l. 122 | « une observation `Avant(a, b)` donnerait HTr, sous réserve » → « une observation `Avant(a, b)` donnerait des instants, sous réserve, non l'ordre total que HTr demande » |
| l. 111, Ct, HT0, Nht | **lourd** : « une route vers `G` » sans ses prémisses, à côté de la route vers `¬G` qui a les siennes ; choix successifs tus ; point manquant ; mention réfutée dite présente dans les notes | T42 (a) ; commit a9f3de9 | « et Ct, une route vers `G` (T42 (a)) » → « et Ct, avec MC_ci, Com_i, E1, Pc, (b), les choix successifs, puis Pn_i et Pc partout, donne `G` (T42 (a)) ». « contre une mention des notes que le second recontrôle juge invalide » → « contre une mention que les notes portaient et que le second recontrôle a fait retirer ». « ([décisions relues](../modules/m3/tour2/sceptique-decisions.md)) HT0 entraîne Ct » → « ([décisions relues](../modules/m3/tour2/sceptique-decisions.md)). HT0 entraîne Ct » |
| l. 113, choix successifs, (b_fin), (b_ens) | dispense trop large, parties de T37 et T42 non dites | T43 (c) ne couvre que L7, T37 (b), (d) et T42 (a) ; T27 emploie (b_s), non (b) | « T37 (b) et (d), T42 (a) et (d) ne valent » → « T37 (b), parties 2 et 3, et (d), T42 (a) et (d), seconde partie, et « (b) entraîne (b_L4) » ne valent ». « (b_fin) ou (b_ens) à la place de (b) les en dispense (T43) » → « (b_fin) ou (b_ens) à la place de (b) en dispense L7, T37 (b) et (d), et T42 (a) (T43 (c)) » |
| l. 114, Réal, Suiv, Us et autres | **lourd**, contrainte 4 : énoncés suspendus en bloc, sans camp ni ce que chacun ouvrirait | T44 | ajouter à la fin : « Suiv (g6, g8, g9), Rep (g10), Us_c et Fin (g8, g10), et un premier instant occupé (g5, g12) serviraient `G` ; Us et Perm (n9), Iso (n8) et Cst (n10), `¬G` ; le bon ordre, les deux (g13, n7). » |
| l. 94, Pn, Pn_i | liste incomplète, qui laisse croire que quatre routes seulement se passent des choix | T44 : seules g3, g4 et g13 les emploient | « les routes g1, g2, g7 et g11 de T44 ne les demandent pas, mais demandent Pn_i : sa suspension de Pn_i les arrête toutes, comme elle arrête les autres routes de T44 vers `G` » → « seules g3, g4 et g13 de T44 les demandent aussi ; les dix autres routes vers `G` s'en passent, mais demandent Pn_i : sa suspension de Pn_i les arrête toutes » |
| l. 102, D8 (a) | ce que le renversement ouvre vers `¬G` est tu, seules les pertes du côté de `G` sont dites | T44, n11 | ajouter à la fin : « Dans la forme de (b) où chaque instant est une situation possible, n11 s'ouvre vers `¬G`, avec Deb_2. » |
| l. 109, Com, Deb, Cnt | route omise : Cnt_i est suspendue sans dire ce qu'elle ouvre | T44, n2 | « Com_i et Deb_i donnent `□¬G` ; » → « Com_i et Deb_i donnent `□¬G` (n1), Deb_i et Cnt_i aussi (n2) ; » |
| l. 96, Pr_c, Pr_i, U0 | mineur : « quatre routes écrites » est périmé, T44 en compte treize | T44 | « qu'aucune des quatre routes écrites vers `G` ne porte » → « qu'aucune des quatre routes de M2 vers `G` ne porte » |
| l. 115, Trav, Étp, Préd | mineur : Étp est suspendue sans un mot | T34 (c) | « Trav entraîne MC_t, et Préd » → « Étp entraîne Trav, qui entraîne MC_t, et Préd » |
| l. 100 à 118 | coûts non classés sur toutes les lignes M3 | protocole, contrainte 3 ; population, règle 7 | insérer « coût épistémique : » devant : « dater un modèle ne change » (l. 100), « tout ce qu'il dit du passé réel » (l. 101), « deux états » (l. 103), « le cadre perd deux enregistrements » (l. 104), « un camp dépend » (l. 106), « aucune, seule, ne tranche » (l. 108), « ne valent pour lui que » (l. 113), « aucune de ces suspensions » (l. 118). Insérer « coût métaphysique, sous condition : » devant ce qu'il devrait tenir s'il levait une suspension : « la tenir avec la ligne 13 » (l. 107), « S'il venait à tenir `G` et Com_i » (l. 109), « tenir Préc_f partout » (l. 110), « la nier, ce serait affirmer » (l. 111), « les nier, ce serait affirmer » (l. 114). Ailleurs : « aucun coût propre » |

Contrôlées et exactes au fond : l. 63, 66, 85 à 88, 92, 93, 95, 97, 99 à 101, 103 à 106, 108, 110, 112, 116, 117. La symétrie que le membre refuse d'affirmer entière (l. 116 : aucun énoncé interne ne donne `G`, certains donnent `¬G`) est exacte (T31 (c)), et il la dit contre lui-même.

## Ce qui n'est pas contrôlé

- Rien n'a été refait à la machine : la dérivation du théiste et la construction sur T19 (a) sont lues à la main par un seul relecteur.
- Un même relecteur a tenu les quatre rôles : ce n'est pas une certification par quatre lecteurs indépendants.
- Les lignes non touchées le 2026-12-23 ne sont pas relues, et une ligne dite exacte l'est au regard des notes à l'état a6ed14a.
- La route miroir de g7 évoquée au débat (HT0, Préc, MC_p, Cnt_1, H2 vers `□¬G`) attend son contrôle ; aucune fiche ne la cite, et aucun écart n'est tiré d'elle.

## Écarts reportés (2026-12-23)

Les tables ci-dessus restent en l'état. Décompte par ligne de table.

| Fiche | Fait | Laissé, motif |
|---|---|---|
| théiste | les six écarts de fond ; le classement des coûts aux points d'insertion donnés ; « aucun coût propre » sur les l. 105 à 107, 112, 116, 119 et 125 à 130 | « aucun coût propre » aux l. 115 et 124 : la case nomme elle-même un prix (« au prix d'une chose qui existe sans être présente à aucun instant », « c'est le prix de l'énoncé consigné ») |
| naturaliste | les seize écarts | rien |
| nécessitariste | huit écarts de fond (l. 137, 111, 112, 114, 110, 122, 117, 121) ; le classement des coûts aux points d'insertion donnés ; « aucun coût propre » sur les l. 103, 105, 106, 116 à 120, 123 à 125 et 127 | l. 83 : la correction étend à T19 (a) une construction marquée à recontrôler. « Aucun coût propre » aux l. 101 et 128 : la case nomme elle-même une charge (« coûts qu'il assumerait », « charge de ces négations ») |
| sceptique | les douze écarts | rien |

Ajustements de forme :

- Signalement : les mentions « camps privés d'épreuve » (théiste l. 103, naturaliste l. 118) sont remplacées par l'état de la section M3 des [décisions provisoires](../../../methode/decisions-provisoires.md), et non par la correction de la table ; liste en cours de recontrôle par le vérificateur.
- Théiste l. 132 : « coût métaphysique : » remplace les quatre « coût, » au lieu de s'y ajouter.
- Sceptique l. 113 : « coût épistémique : » est placé en tête de case, devant « ne valent » coupant la phrase.
- Après un point, le « coût » inséré prend une majuscule ; après un deux-points ou un point-virgule, le mot qu'il précède perd la sienne.
