---
title: "Question de Dieu : M3, décisions provisoires relues, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, temps, commencement, replique]
status: draft
updated: 2026-12-23
---

# M3, décisions provisoires relues : le sceptique

Objet : les quatorze lignes de la section « M3 » des [décisions provisoires](../../../methode/decisions-provisoires.md), le Signalement et « Ce qui revient à l'utilisateur seul ». Texte lu au commit 6c0208b. Les camps se jugent au sens (r) ([hypothèses](../hypotheses.md)), les options au [débat](../debat.md), section 4.

**Résultat.** Dix-huit objections. Aucune ne prouve qu'une option retenue sert un camp. Aucune ne demande de renverser une option ; une, SD4, demande que le choix aille à l'utilisateur. Les autres visent un motif, un coût, une citation ou une colonne « Si renversée ». Les trois plus lourdes : SD7 (M3-2), SD4 avec SD5 (M3-1 bis), SD1 (M3-8).

| Ligne | Option retenue | Neutre au sens (r) ? | Règle citée | Objections |
|---|---|---|---|---|
| M3-8 (r) | gardée | oui, mais « à une date dite » ne fixe pas la liste | juste | SD1, SD2 |
| M3-1 (a) | gardée | oui | la 2 décide, non la 1, contre (b1) et (b2) | SD3 |
| M3-1 bis (ii) | gardée d'ici la ratification | oui | même mesure non établie | SD4, SD5 |
| M3-1 ter (i) | gardée | oui | juste | SD6 |
| M3-2 (a) | gardée | oui | la 4 ne porte pas le sens unique | SD7 |
| M3-3 | gardée | oui | juste, motif à récrire | SD8 |
| M3-4 (a) | gardée, elle contient (e) | oui | juste | SD9 |
| M3-5 (c) | gardée | rien d'ajouté | la 1 ne départage pas (a) et (c) | SD10 |
| M3-6 (a) | gardée | oui, mais inscrire fait des camps | juste, incomplète | SD11 |
| M3-7 (a) | gardée | oui | juste, « toute autre option » est faux | SD12 |
| M3-9 (i) | gardée | oui | juste | aucune ; citation à compléter, SD7 |
| M3-10 (iii) | gardée | oui | juste | SD13 |
| M3-11 (i) | gardée | oui | juste | SD14 |
| M3-12 (i) | gardée | oui | juste, motif par accord | SD15 |

Deux de ces objections se retournent contre moi : SD1 vise des hypothèses que j'ai proposées, SD4 un argument de ma [réplique](sceptique.md) (partie 5, 1 bis).

## M3-8. Sens de « sert un camp »

### SD1. Une inscription fait un camp, et « à une date dite » ne la fixe pas

- **Cible** : M3-8, « relativement à la liste `L` des hypothèses inscrites au registre à une date dite » ; « Limite déclarée : un camp est relatif au registre du jour ».
- **Type** : équivoque (« à une date dite ») ; asymétrie de traitement.
- **Énoncé** : oui, un membre peut donner un camp à un énoncé en inscrivant la prémisse qui manque à sa route. La limite est déclarée ; son effet sur la règle 1 ne l'est pas. Et la date ne suffit pas : le registre change dans la journée.
- **Preuve** : sur les commits.
  - Suiv n'entre que dans g6, g8 et g9, qui demandent toutes « une chose présente maintenant ». Au commit 16070df (2026-12-23, 20:14), Suiv est inscrite et signalée « sert `G` » ; cette prémisse n'a de ligne ni au registre ni aux hypothèses. La clause 1 n'est pas remplie : Suiv ne sert personne. Au commit c29133d (même jour, 20:20), la prémisse est inscrite : Suiv sert `G`. Aucune preuve n'a changé entre les deux.
  - De l'autre côté, Nht n'entre que dans n4, qui demande « un contingent existe » : même absence au premier commit, même inscription au second. Nht passe d'aucun camp à `¬G`.
  - La règle 1 écarte les options qui servent un camp. Qui inscrit une prémisse entre l'examen d'une option et la décision peut donc la faire écarter, sans démonstration ni observation. Je ne dis pas que cela a eu lieu : aucune décision de M3 ne porte sur Suiv ou sur Nht.
- **Correction** :
  - M3-8, option : remplacer « à une date dite » par « à un commit cité, antérieur à l'ouverture de la décision que l'on juge ». Même remplacement aux hypothèses.
  - Ajouter à la limite : « Une hypothèse inscrite après l'ouverture d'une décision ne compte pas pour elle ; si elle donne un camp à une option, le dire à part, avec le nom de qui l'a proposée. »
- **Fidélité** : le débat (section 4, décision 8) dit qu'une hypothèse inscrite demain peut donner un camp à une option neutre aujourd'hui. Je montre que « demain » peut être la même date.
- **Engagements** : Suiv, Réal, Iso et « une chose présente maintenant » viennent de moi. La correction leur ôte tout poids sur les quatorze décisions déjà prises.

### SD2. « Un contingent existe » n'est pas entraînée par `¬G`, même sur E1

- **Cible** : la mention « entraînée par `¬G`, sur E1 », que M3-8 rend obligatoire et que portent le [registre](../../../socle/registre.md) (ligne « Un contingent existe ») et les hypothèses (tableau et paragraphe). Le débat la dit ajoutée par le formalisateur, sans énoncé du vérificateur.
- **Type** : invalidité.
- **Énoncé** : `¬G` dit qu'aucun être n'est nécessaire, non qu'aucun n'est inévitable. Un inévitable qui dépend d'autre chose n'est ni nécessaire (D2) ni contingent (D3) : c'est le cas que D9 met à part.
- **Preuve** : modèle. Deux situations, de même domaine `c0, c1, c2, …` ; dans chacune, `c(n+1)` est cause de l'existence de `cn`, et rien d'autre n'est cause. FE, l'irréflexivité et Acyc valent. E1 y est vraie sous la forme `∃x (x = x)`. Chaque `cn` existe dans toute situation : aucun n'est contingent. Chacun dépend d'une cause : aucun n'est nécessaire, et `¬G` est vrai. Si Acyc n'est pas du socle, un modèle fini suffit : `a` et `b`, dans toute situation, chacun cause de l'existence de l'autre.
- **Correction** : retirer « entraînée par `¬G`, sur E1 » de ces trois endroits. Écrire : « `¬G` et E1 ne la donnent pas : des inévitables dont chacun dépend d'un autre, sans fin ». Le reste de la ligne ne change pas.
- **Fidélité** : le [second recontrôle](verificateur-recontrole-2.md) trouve le même défaut, par un autre modèle ; je l'ai lu après avoir écrit ceci. La mention voulait garder la symétrie avec Réal, « entraînée par `G` ». Celle de Réal est juste : `G` rend son antécédent faux.
- **Engagements** : le défaut chargeait `¬G` d'une prémisse qu'il ne donne pas ; la mention retirée, n3 et n4 demandent une prémisse que `¬G` n'accorde pas d'avance.

## M3-1. Sens de « temps »

### SD3. Contre (b1) et (b2), c'est la règle 2 qui décide

- **Cible** : M3-1, « (b1), (b2) et (d) servent `G` » ; « Vers (c) : T33, T34, T36 perdus ou à reprendre. Vers (b1), (b2) : L10, T31, T35 et les témoins à refaire ».
- **Type** : asymétrie de traitement.
- **Énoncé** : au sens (r), que la ligne suppose, (b1) et (b2) ne servent aucun camp. La colonne « Si renversée » est incomplète.
- **Preuve** : la seule route citée au débat pour (b1) et (b2) demande « un instant existe dans toute situation et n'y dépend de rien ». Cette prémisse n'est inscrite ni au registre, ni aux hypothèses, ni au tableau du débat ; elle ne figure que dans les [définitions](../definitions.md), D21 (b), et au débat, comme une prémisse que (b) n'entraîne pas. Clause 1 non remplie. (d) sert bien `G`, avec Acyc et Fin, toutes deux inscrites. Quant aux colonnes : T35 énonce ses thèses sur un ensemble d'instants et une durée, que (c) n'a pas ; sous (b1), HT0 et Deb_i sont fausses dans toute situation qui a un temps, donc les routes n1, n2, n6, n7 et n9 vers `¬G`, et g7 vers `G`, y sont sans application.
- **Correction** :
  - Règle : « 1, puis 2 : (a), (b1), (b2), (c), (e), a-partiel et a-mesure ne servent aucun camp ; (a) est la moins coûteuse. (b1) et (b2) auraient une route vers `G` si l'on inscrivait « un instant existe dans toute situation et n'y dépend de rien ». (d) sert `G`, a-occupé les deux. »
  - Si renversée : « Vers (c) : T33 à T36 perdus ou à reprendre. Vers (b1), (b2) : L10, T31, T35, et les témoins de T33 (c), T36, T37 et T40 à T44 à refaire ; de plus, sous (b1), HT0 et Deb_i sont fausses de toute situation qui a un temps, ce qui y laisse n1, n2, n6, n7, n9 et g7 sans application. »
- **Fidélité** : l'option retenue ne change pas.
- **Engagements** : aucun sur ce qu'est un instant.

## M3-1 bis. Relations datées

### SD4. « Même mesure ici » n'est pas établi

- **Cible** : M3-1 bis, « (i) […] change la rédaction de D18, ce que le point 11 de M2 a compté comme rouvrir ; même mesure ici (contrainte 4) ».
- **Type** : asymétrie de traitement.
- **Énoncé** : le point 11 de M2 ne montre pas qu'une rédaction changée suffit à écarter une option neutre. Et M3 ne tient pas cette mesure ailleurs.
- **Preuve** :
  - Au point 11 de M2, l'option (d) est écartée par deux motifs joints : « sert `G` et rouvre la rédaction de D18 ». Le premier suffisait sous la règle 1. Ici, (i) ne sert aucun camp : il ne reste que le second.
  - La règle 1 parle d'une « décision du journal », non d'un texte. Le journal fixe les énoncés atomiques d'une base : `E`, `=`, la relation de cause, ou une propriété dont le modèle stipule l'extension. `Avant`, `Avec` et `Dur_q` n'y sont pas ; la clause qui les exclut des bases n'ôte ni n'ajoute rien à cette liste (débat, K47).
  - Dans la même section, M3-2 (a) complète D8, que le journal a fait réécrire, et la ligne ne compte pas ce complément comme une réouverture. Le motif possible, que le cadre l'annonçait, n'est pas écrit.
  - Il reste que (i) porte `Avant`, `Avec` et `Dur_q` au langage objet, donc au §1. Que ce soit rouvrir ou non, le texte des règles ne le dit pas.
- **Correction** :
  - Règle : « 1 et 2 ne départagent pas : (i) et (ii) ne servent aucun camp ; (i) garde le contenu de la décision du journal sur les bases, et change la rédaction du §1 et de D18, textes admis par l'utilisateur. (ii) est retenue d'ici sa réponse, parce qu'elle ne touche à aucun texte admis. »
  - Ajouter à « Ce qui revient à l'utilisateur seul » : « **Compter ou non les faits datés comme observations (M3-1 bis).** (ii) : non ; aucun énoncé daté n'est une observation. (i) : oui, au prix d'une clause au §1 et d'une clause à D18, qui les exclut des bases. Coûts de (ii) : liste de M3-1 bis. »
- **Fidélité** : j'ai moi-même écrit, dans ma réplique, que (i) n'était pas neutre à même mesure. Je le retire : je n'avais pas vu le premier motif du point 11.
- **Engagements** : je continue à accepter (ii) d'ici la ratification.

### SD5. Le coût de (ii) ne touche pas également les deux camps

- **Cible** : M3-1 bis, « Coût de (ii), déclaré : aucune observation datée n'entre » ; Signalement, « ce qui prive les deux camps d'épreuve sur le temps ».
- **Type** : coût mal classé.
- **Énoncé** : la phrase est vraie et ne dit pas qui perd quoi. L'épreuve perdue protège des hypothèses de façon inégale ; les données perdues manquent des deux côtés.
- **Preuve** : ce que (i) donnerait, sous réserve (AO).

| Perdu sous (ii) | Par quelles observations | Camp |
|---|---|---|
| épreuve de Pc_m | `Cause(a, b)`, `Avant(a, b)` (T38 (c)) | `G` seul, par Pc |
| épreuve de Préc, donc de Préc_f et de Préc_ε | `Cause(a, b)`, `Avant(b, a)` | Préc : `G` seul, par g7 (avec HT0) ; Préc_f et Préc_ε : les deux |
| épreuve de HT0, si `¬Avec(a, a)` s'enregistre (point ouvert du [bilan](../bilan.md)) | `E(a)`, `¬Avec(a, a)` | les deux |
| épreuve de Pc jointe à HT0, même réserve | `Cause(a, b)`, `¬Avec(a, a)` (T38 (b)) | `G` par Pc, les deux par HT0 |
| donnée pour HTr | `Avant(a, b)` | aucun |
| donnée pour « une chose présente maintenant » | `Avec(a, e)`, `e` l'enregistrement donné | `G` : g6, g8, g9, g10 |
| donnée pour « un contingent existe », avec Cnt_2 | `Avant(a, b)` : `b` a commencé au sens (2) | `¬G` : n3, n4 |
| donnée pour un inévitable, avec Réal_B et Suiv | `Dur_q(a, b)`, `q > B`, si l'intervalle passé de Réal_B comprend l'instant final, ce que les notes n'écrivent pas ([second recontrôle](verificateur-recontrole-2.md), correction 8) : si tout était contingent, un instant vide entre `a` et `b`, puis rien, contre la présence de `b` | `G`, avec la fin L4 |

  Parmi les hypothèses qui perdent une épreuve directe, deux n'ont qu'un camp au tableau des hypothèses, Pc_m et Préc, et c'est `G`. Du côté de `¬G` seul : aucune trouvée, ce qui ne démontre pas qu'il n'y en a aucune.
- **Correction** : au Signalement, remplacer « ce qui prive les deux camps d'épreuve sur le temps » par : « ce qui soustrait à l'observation Pc_m et Préc, qui n'ont de route que vers `G`, et Préc_f, Préc_ε et HT0, qui servent les deux ; et ce qui prive de données des routes des deux côtés : « une chose présente maintenant » et `Dur_q` vers `G`, « un contingent existe » vers `¬G` ». À M3-1 bis, renvoyer à cette liste.
- **Fidélité** : ôter une épreuve n'est pas servir un camp au sens (r) ; (ii) reste neutre en ce sens. La décision le dit d'ailleurs « à part » pour M3-2.
- **Engagements** : je ne tiens aucune de ces hypothèses, dans aucun des deux états.

## M3-1 ter. Changement de propriété

### SD6. Une phrase vraie sous (i) seulement

- **Cible** : M3-1 ter, « un changement de présence reste observable ».
- **Type** : prémisse glissée (M3-1 bis (i)).
- **Énoncé** : la phrase contredit M3-1 bis (ii), retenue deux lignes plus haut.
- **Preuve** : un changement de présence s'enregistre par `Avec(a, e1)` et `¬Avec(a, e2)` (débat, K3). Sous (ii), un énoncé daté n'est pas une observation (D23). Les définitions, D22, écrivent déjà la condition ; la décision, non.
- **Correction** : « si M3-1 bis passe à (i), un changement de présence reste observable ; sous (ii), ni l'un ni l'autre ne l'est ».
- **Fidélité** : la règle citée est la bonne ; (iv) attend toujours son contrôle, la ligne le dit.
- **Engagements** : aucun.

## M3-2. Complément de D8

### SD7. Les mots de l'utilisateur ne disent pas le sens unique

- **Cible** : M3-2, « 4, et 1 : les mots de l'utilisateur au journal désignent (a) » ; l'option, « une chose peut y exister sans être présente à aucun instant ».
- **Type** : équivoque (« on ») ; source manquante.
- **Énoncé** : non, « a existé ou existera si on est dans le temps » ne désigne pas D8 (a) à sens unique. Ces mots appuient une partie de (a) : le passé et le futur comptent. Ils ne disent pas qu'une chose puisse exister dans une situation qui a un temps sans y être présente. Cette seconde partie est un choix, et il touche les deux camps.
- **Preuve** :
  - Les mots entiers : « tout ce qui existe, a existé ou existera si on est dans le temps ; hors du temps, tout ce qui existe ». Ils répondent à « monde » (D7). Le journal les porte à D8 par « D8 lu sans indication de temps », et le cadre n'annonce que ceci : « D8 compte ce qui a existé et ce qui existera ». Aucun des trois ne parle du sens unique.
  - « On » a deux lectures. *La situation.* Dans une situation qui a un temps, tout ce qui existe existe à présent, a existé ou existera, donc est présent à un instant ; « hors du temps » nomme les situations sans temps. Cette lecture donne l'équivalence, et HT0 devient vraie par définition dans toute situation qui a un temps. *La chose.* Une chose dans le temps existe, a existé ou existera ; une chose hors du temps existe simplement. Cette lecture donne le sens unique et D22.
  - Le choix n'est pas sans effet : HT0 est prémisse de n6, n7 et n9, vers `¬G`, et de g7, vers `G`. Une définition qui la rendrait vraie de toute situation qui a un temps allégerait ces quatre routes d'une prémisse, là où il y a un temps.
  - Le sens unique se justifie donc par la règle 1, non par la règle 4 : il n'accorde HT0 à personne. Et l'option (d), aucun complément, a selon le débat le même contenu et est neutre ; la ligne ne dit pas pourquoi elle est écartée.
- **Correction** :
  - Règle : « 4 pour le passé et le futur : « tout ce qui existe, a existé ou existera si on est dans le temps ; hors du temps, tout ce qui existe » (D7), que le cadre reporte à D8. 1 pour le sens unique : ces mots se lisent de la situation (tout ce qui existe y est présent à un instant : HT0) ou de la chose (sens unique) ; la première lecture rendrait HT0 vraie par définition. À confirmer par l'utilisateur. (d) a le même contenu ; elle est écartée parce que le cadre annonce ce complément. »
  - Si renversée, ajouter : « Vers l'équivalence : HT0 vraie par définition dans toute situation qui a un temps ; n6, n7, n9 et g7 à récrire sans elle ; T37 (c), T41 (b) et tout témoin où une chose est hors du temps d'une situation qui en a un, à refaire. »
  - Question à l'utilisateur, à joindre à la ratification : « Dans une situation qui a un temps, une chose peut-elle exister sans avoir été, être ni devoir être présente à aucun instant ? »
  - M3-9 et M3-1 citent les mêmes mots, tronqués : les donner en entier. En M3-9, c'est la seconde moitié, « hors du temps, tout ce qui existe », qui laisse ouvert le cas d'une situation sans temps.
- **Fidélité** : la ligne cite les mots de D7 en entier et dit que HT0 serait une thèse de plus : elle voit le choix, et l'attribue à la mauvaise règle. Le formalisateur a noté qu'un premier résumé de la décision valait HT0 (débat, D-8) : l'autre lecture n'est pas de mon invention.
- **Engagements** : je garde D8 (a), sous réserve ; je suspends HT0, et ne tiens aucune des deux lectures pour celle de l'utilisateur.

## M3-3 à M3-7

### SD8. M3-3 : une des routes perdues n'existe que sous une option écartée

- **Cible** : M3-3, « chaque sens seul en retire des deux côtés ».
- **Type** : prémisse glissée.
- **Énoncé** : la phrase est vraie, mais non par la liste du débat à laquelle la ligne renvoie.
- **Preuve** : pour (1) seul, cette liste retire g5 et g12 vers `G`, et n11 vers `¬G`. Or n11 demande D8 (b), chaque instant étant une situation, que M3-2 écarte. Ce que (1) seul retire vraiment vers `¬G`, ce sont les formes d'indice 2 de n1, n2, n3, n6 et n8.
- **Correction** : ajouter « (pour (1) seul : g5, g12 et les formes d'indice 2 de g3 et g4 d'un côté, celles de n1, n2, n3, n6 et n8 de l'autre ; n11 ne compte que sous D8 (b)) ».
- **Fidélité** : règle et option sont justes.
- **Engagements** : aucun.

### SD9. M3-4 : l'option retenue en réunit deux

- **Cible** : M3-4, « (a) : noms séparés, aucune thèse ne porte le mot nu » ; « (b), (c), (d) donnent le mot courant à une thèse qui sert un camp ».
- **Type** : coût mal classé.
- **Énoncé** : deux options neutres du débat, (a′) et (e), ne sont pas citées ; (e) y coûte « aucun », moins que (a). Sous la règle 2, il faut le dire.
- **Preuve** : débat, décision 4 : (a), (a′) et (e) n'ont aucun camp. De plus, pour (b), seule MC_t a une route (g1) ; PI_s, son autre moitié, n'en a pas.
- **Correction** : « 1, puis 2 : (a), (a′) et (e) sont neutres. Le texte retenu garde les noms de (a) et l'interdit du mot nu ; il coûte une phrase de plus que (e), et évite qu'un argument emploie le mot sans dire lequel. (b), (c), (d) donnent le mot courant à une thèse qui sert un camp (pour (b), MC_t seule). »
- **Fidélité** : l'option reste la bonne.
- **Engagements** : aucun.

### SD10. M3-5 : l'accord des membres n'est pas une règle

- **Cible** : M3-5, « demandée par les quatre membres. (b) rouvre le point 11 de M2 ».
- **Type** : source manquante (accord mis pour motif, contrainte 1).
- **Énoncé** : la règle 1 ne sépare pas (a) de (c), qui n'ajoutent rien l'une et l'autre ; (a) coûte une ligne de moins. Le motif qui départage n'est pas écrit. Et le point 11 est une décision provisoire, non une décision du journal.
- **Preuve** : débat, décision 5 : (a), « rien d'ajouté » ; (c), « une ligne de plus » ; (b), « aucun au journal ». Le motif réel est en T38 : `Cause(a, b)` et `Avant(a, b)` sont compatibles avec Pc (a) et réfutent Pc_m (c). Sous un seul nom, la réfutation de l'une passerait pour celle de l'autre.
- **Correction** : « 1 ne départage pas (a) et (c). 2, modules suivants compris : deux thèses, dont une seule est exposée à une cause passée (T38 (a), (c)) ; un seul nom obligerait à les séparer dès qu'une source date une cause. (b) rouvre une décision provisoire de M2 (point 11), non le journal. »
- **Fidélité** : j'étais l'un des quatre ; mon accord ne prouve rien de plus que mon argument.
- **Engagements** : je suspends Pc et Pc_m.

### SD11. M3-6 : « inscrire n'admet pas », mais inscrire classe

- **Cible** : M3-6, « 1 : inscrire n'admet pas » ; la citation de l'utilisateur ; « Si renversée ».
- **Type** : coût mal classé.
- **Énoncé** : inscrire n'admet pas, c'est exact. Mais, sous (r), inscrire peut donner un camp (SD1). La citation est coupée, et l'option (c) manque.
- **Preuve** : les mots entiers, au débat, décision 6 : « une définition fixe un mot ; tout énoncé qui peut être faux et qu'on admet sans preuve est un axiome ». La moitié omise est celle qui justifie de tenir D21 à D27 à part des hypothèses. Pour (c), le débat dit : « « sert » ne s'applique plus », la clause 1 n'étant plus remplie.
- **Correction** : règle : « 1 : inscrire n'admet pas ; inscrire peut donner un camp à une hypothèse déjà inscrite (M3-8). Mots de l'utilisateur : « une définition fixe un mot ; tout énoncé qui peut être faux et qu'on admet sans preuve est un axiome » ». Si renversée, ajouter : « Vers (c) : les arguments restent, leurs prémisses n'ont plus de ligne, et « sert » au sens (r) ne s'applique plus à elles ».
- **Fidélité** : l'option est la seule qui garde la règle de tri et la contrainte 8.
- **Engagements** : aucun.

### SD12. M3-7 : « toute autre option demande une source » est faux de (e)

- **Cible** : M3-7, « toute autre option demande une source que le dépôt n'a pas ».
- **Type** : invalidité.
- **Énoncé** : l'option (e), « `r` n'a pas de temps », ne demande pas de source au débat ; son coût est autre : elle « rend MC et PI sans objet ». Elle pose la négation de HTr, que M3-9 laisse ouverte.
- **Preuve** : débat, décision 7, ligne (e) ; M3-9 (i).
- **Correction** : « 1, puis 2 : (a) est neutre, rien à corriger. (b), (c), (d), (d′) et (f) demandent une source que le dépôt n'a pas, et (f), M3-1 bis en (i). (e) n'a pas de camp trouvé ; elle poserait la négation de HTr, que M3-9 garde ouverte. »
- **Fidélité** : l'option retenue ne change pas.
- **Engagements** : je suspends HTr, et ne pose pas (e).

## M3-10 à M3-12

### SD13. M3-10 : une source ne suffira pas

- **Cible** : M3-10, « pour le jour où une source est versée ».
- **Type** : prémisse glissée.
- **Énoncé** : sous M3-1 bis (ii), une source versée ne donne aucune observation datée. La colonne « Si renversée » le dit ; la colonne « Règle » laisse croire que seule la source manque.
- **Preuve** : D23, statut des énoncés datés ; et une durée mesurée relève de D14, à étendre selon la même ligne.
- **Correction** : « pour le jour où une source est versée et où M3-1 bis passe à (i) ».
- **Fidélité** : règle et option sont justes.
- **Engagements** : aucun.

### SD14. M3-11 : ce que (b_fin) ôterait n'est pas dit

- **Cible** : M3-11, « Vers (ii) ou (iii) : revient à l'utilisateur ; preuves de M0 à M2 à relire ».
- **Type** : coût mal classé.
- **Énoncé** : passer à (b_fin) a deux effets de sens contraire pour qui tient `G`, tus tous deux.
- **Preuve** : T43 (c) : avec (b_fin), L7, T37 (b) et (d) et T42 (a) se passent des choix successifs. T43 (d) : (b_fin) n'est réfutée par aucun ensemble fini d'observations qui a un modèle du socle, alors que (b) l'est, sous réserve, par un cycle observé tant qu'Acyc n'est pas du socle.
- **Correction** : « Vers (ii), (b_fin) : revient à l'utilisateur ; les routes de L7 perdent la condition « choix successifs », et la prémisse perd sa seule épreuve d'observation ; T18, T19, T26, T27 et L11 à relire. Vers (iii), (b_ens) : même gain, l'épreuve par un cycle est gardée (T43 (d)) ; mêmes résultats à relire. »
- **Fidélité** : le motif, la ligne U2 du journal, est juste.
- **Engagements** : je suspends les trois formes.

### SD15. M3-12 : « trois membres et le vérificateur l'établissent »

- **Cible** : M3-12, « Trois membres et le vérificateur l'établissent nécessaire en T37 (b) et (d), comme en L7 et T26 (c) » ; « sert `G` avec (b) et les prémisses de L7 ».
- **Type** : source manquante (accord mis pour preuve, contrainte 1) ; coût mal classé.
- **Énoncé** : un nombre de membres n'établit rien ; la preuve existe, il faut la citer. « Sert `G` » n'est pas établi au sens (r). Et le principe ne travaille pas pour un seul camp.
- **Preuve** :
  - La preuve est dans ma réplique, 1.1 : T37 (b) et (d), si elles valent dans tout modèle daté, redonnent le principe.
  - Le bilan écrit que la clause 4 « n'est pas établie pour les choix successifs en g3, g4 et g13 ». Sans la clause 4, « sert » ne s'écrit pas.
  - T19 (a), qui l'emploie, exclut Pr jointe à Pc et (b) : le principe aide à fermer la route de Pr vers `¬G`. T42 (d), qui l'emploie aussi, rend (b) fausse sous HT0, MC_ci, Com_i, E1 et Pc : là, il va contre une prémisse des routes vers `G`.
- **Correction** : règle : « 1 : inscrire n'admet pas. Nécessaire en T37 (b) et (d) : si elles valaient sans lui, elles le démontreraient (réplique du sceptique, 1.1) ; employé de même en L7 et T26 (c) ». Si renversée : « Vers (ii), axiome du langage d'analyse : contrainte 8, revient à l'utilisateur. Prémisse de routes vers `G` (L7, g3, g4, g13), clause 4 de « sert » non établie ; à part, ferme avec Pc, (b) et E1 la route de Pr vers `¬G` (T19 (a)), et rend (b) fausse dans le cas de T42 (d). »
- **Fidélité** : l'option et la portée du principe sont justes.
- **Engagements** : je suspends le principe ; ma preuve dit qu'il est requis, non qu'il est vrai.

## L'introduction, le Signalement, ce qui revient à l'utilisateur

### SD16. Les dépendances

- **Cible** : « toutes supposent 8 en (r) ; 9 et 10 supposent 1 bis ; 12 suppose 11 en (i) ; 2 suppose 1 en (a) ».
- **Type** : invalidité.
- **Énoncé** : 9 (i) et 10 (iii) valent sous (i) comme sous (ii) ; ce sont leurs autres options qui demandent 1 bis en (i). Et 8 dépend de 6, ce qui n'est pas dit.
- **Preuve** : M3-1 bis, « Si renversée » : « M3-9 (ii) et M3-10 (ii) deviennent ouvertes ». Pour 8 : la liste `L` est faite des hypothèses inscrites, ce que règle M3-6 ; sous 6 (c), Fin n'a plus de ligne, et le camp d'Acyc, qui demande Fin, tombe.
- **Correction** : « toutes supposent 8 en (r), et 8 suppose 6 en (a) ; 9 (ii), 10 (i) et 10 (ii) supposent 1 bis en (i), non 9 (i) ni 10 (iii) ; 12 suppose 11 en (i) ; 2 suppose 1 en (a) ».
- **Fidélité** : aucune décision n'en est changée ; l'ordre de ratification, si.
- **Engagements** : aucun.

### SD17. Le Signalement est incomplet

- **Cible** : « Deux effets « à part » sont à voir en face ».
- **Type** : asymétrie de traitement ; coût mal classé.
- **Énoncé** : les deux effets cités touchent surtout des épreuves de prémisses de `G`. Il en manque, des deux côtés. Et le premier vaut moins qu'il n'est dit tant que M3-1 bis est en (ii).
- **Preuve** :
  - L'« épreuve par une absence datée » de Pc demande une observation datée. Sous (ii), il n'y en a pas : ce que M3-2 (a) ôte à Pc, M3-1 bis (ii) l'ôtait déjà. Les deux effets ne s'ajoutent pas.
  - Le débat dit de M3-2 (a) qu'elle « laisse la route de U0 », vers `¬G` ; la ligne M3-2 le dit, le Signalement non.
  - Sous D8 (a), `G` peut être vrai d'un être qui n'est plus présent ([définitions](../definitions.md), D22) : coût pour qui tient `G` et pour qui lit L7.
  - M3-1 ter retire des observations reproduites ; M3-6 et M3-8, ensemble, donnent des camps par inscription (SD1).
- **Correction** : « Signalement (contrainte 8) : aucune de ces décisions n'admet un énoncé qui sert un camp. Effets « à part », à voir en face : (1) M3-2 (a) fait qu'une absence datée ne réfute pas Pc, prémisse de routes vers `G`, et laisse ouverte la route de U0 vers `¬G` ; sous elle, un être nécessaire peut n'être plus présent alors que `G` est vrai. (2) M3-1 bis (ii) […, texte de SD5] ; tant qu'elle est retenue, le premier effet de (1) n'a pas d'emploi. (3) M3-1 ter (i) retire deux observations reproduites d'une propriété qui change. (4) M3-6 et M3-8 : une hypothèse inscrite peut donner un camp à une autre. »
- **Fidélité** : la première phrase du Signalement est exacte.
- **Engagements** : aucun.

### SD18. Ligne 13 : ce que le refus et l'accord coûtent n'est pas dit à l'utilisateur

- **Cible** : « Ce qui revient à l'utilisateur seul », premier point.
- **Type** : asymétrie de traitement ; coût mal classé.
- **Énoncé** : quatre défauts. La première phrase est trop forte. Le refus est décrit sans dire ce qu'il pose. L'accord n'a pas de coût. Et la liste omet ce que le [bilan](../bilan.md) réserve à l'utilisateur.
- **Preuve** :
  - « Dire que la situation réelle a des instants demande d'étendre […] l'axiome » : non, on peut le dire en les comptant parmi ce qui existe, sous D21 (b). Ce que l'axiome permet, c'est de le dire sans affirmer qu'ils existent ([prémisses](../premisses.md), ligne 13).
  - Même note, paragraphe « Ligne 13 » : le refus donne D21 (b) ; l'accord coûte « une exception de plus à « un seul sens d'exister » ». Les deux y sont écrits, aucun ici (contrainte 4).
  - Les mots de Q9 sont deux ; seul le second est cité. Le premier : « Il faut différencier l'existence des substances et des éléments de la logique ». Il parle d'une distinction que l'utilisateur fait déjà ; il ne dit pas de quel côté tombe un instant.
  - Le bilan réserve encore : les définitions D21 à D27 et le complément de D8, le rang d'axiome, la forme de (b), une thèse sur le passé réel. Aucun n'est dans la section pour M3.
- **Correction** :
  - Premier point : « Parler des instants de la situation réelle **sans affirmer qu'ils existent** demande d'étendre aux instants l'axiome que tu as admis pour les ensembles et les nombres. Tes mots (Q9 : « Il faut différencier l'existence des substances et des éléments de la logique » ; « il me semble qu'un nombre n'est pas un être ») ne disent pas de quel côté tombe un instant. Si tu l'acceptes : une exception de plus à « un seul sens d'exister », dont le statut est renvoyé à M6. Si tu la refuses : parler d'un instant de la situation réelle affirme qu'il existe (D21 (b)) ; les instants comptent alors dans le monde, un instant contingent tombe sous Pr_c, et un nombre fini de choses borne le passé (L11 (c)). Aucune route démontrée vers `G` ou vers `¬G` n'a cette ligne, ni son refus, pour prémisse. » Garder la suite, « En attendant ».
  - Ajouter : « **De M3, te reviennent aussi** : les définitions D21 à D27 et le complément de D8 ; compter ou non les faits datés comme observations (M3-1 bis) ; porter une hypothèse au rang d'axiome, choix successifs compris ; la forme de (b) ; toute thèse sur le passé de la situation réelle. »
- **Fidélité** : la suite du point, sur ce qui reste et ce qui se retire, est exacte.
- **Engagements** : je ne refuse ni n'accepte la ligne 13.

## Ce que je n'ai pas contrôlé

- Les routes et leurs témoins : je m'en tiens au [recontrôle](verificateur-recontrole.md). Le modèle de SD2 et la liste de SD5 sont faits à la main, sans exécution.
- Si un camp a pesé, en fait, sur le choix d'une option par le jeu décrit en SD1 : je n'en ai aucune trace, et ne l'avance pas.
- (iv) de M3-1 ter : sa neutralité attend toujours un contrôle (débat, K26, K63).

**Intuition**, sans preuve : l'examen perd plus à refuser les faits datés qu'à toucher D18, parce que M4 parlera de causes et de touts qui changent. Elle ne pèse pas dans SD4.
