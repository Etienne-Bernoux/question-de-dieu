---
title: "Question de Dieu : décisions provisoires"
type: reference
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, decisions, provisoire]
status: draft
updated: 2026-12-23
---

# Décisions provisoires

Décisions prises par l'orchestrateur à la place de l'utilisateur, sur sa délégation du 2026-12-23, en son absence. Aucune n'est admise : chacune attend sa ratification, et le [journal](journal.md) n'est pas modifié avant elle. Le travail qui en dépend vit sur la branche `autonome-2026-12`, hors du site.

Mots de l'utilisateur (provenance) : « Comment faire pour que tu avance en autonomie sur les tokens de la semaine sans stop ni question ? » ; à la question « Me délègues-tu pour la semaine les arbitrages de l'examen, pris en provisoire selon une règle écrite, sur une branche hors du site, à ratifier d'un bloc à ton retour ? » : « oui, sans borne de module, lance le loop ».

## Règle d'arbitrage

1. Retenir l'option qui ne sert ni `G` ni `¬G` et qui ne rouvre aucune décision du journal.
2. Entre options neutres, retenir la moins coûteuse en corrections, les modules suivants compris.
3. Si toutes les options servent un camp, ne pas trancher : la suite s'écrit sous chaque option, en « si H, alors… ».
4. Quand l'utilisateur a déjà donné ses mots sur le point, retenir la forme la plus proche de ces mots, dans les limites du [protocole](protocole.md).

La règle 4 passe avant la règle 1 : une demande de l'utilisateur n'est pas écartée parce qu'elle sert un camp ; elle est signalée (contrainte 8).

## Comment ratifier

Chaque ligne se ratifie, se renverse ou se rouvre séparément, sauf ces dépendances : 3, suite, dépend de 3 ; le motif de 4 et les colonnes « Si renversée » de 6 et de 11 supposent Acyc admis ; 5 suppose 4 en (a) ; 2, suite, et « aucun être » au point 3 supposent 2 en (a) ; 8 précise 7 ; 10 dépend de 12. La colonne « Si renversée » dit ce qui est à refaire. Une ligne ratifiée passe au journal sous sa date de ratification ; la date de la décision provisoire reste citée.

## M2 (2026-12-23)

Points du [bilan de M2](../modules/m2/bilan.md), dans l'ordre où il demande de les soumettre.

Amendé le 2026-12-23 après objections des quatre membres et verdicts du synthétiseur ([débat](../modules/m2/debat.md), « Objections après les décisions provisoires »).

| Point | Objet | Option retenue | Règle | Si renversée |
|---|---|---|---|---|
| 2 | Décision 7 : définir « être » | (a) : « être » défini par `◇E(x)`, avec les dix corrections d'emploi | 4 : définition demandée par l'utilisateur à l'étape 6 ; (a) et (c) ne servent aucun camp, (b) sert `G` et rouvre U2 | Vers (c) : la ligne « Être » sort du cadre, du registre et du lexique ; les dix corrections peuvent rester, « chose » étant le mot déjà voulu. Vers (b) : U2 rouverte, (b) relue (b_∃), « (b) entraîne (b_L4) » à redémontrer |
| 2, suite | Forme du mot « chose » | (i) : décrire l'emploi du cadre, sans définition ; les objets d'un modèle comptent parmi les choses | 2 : aucune stipulation de plus ; compter les objets d'un modèle couvre ceux qui n'ont pas de nom, que la glose du brouillon manquait | Vers (ii) : une stipulation au cadre, au registre et au lexique ; aucune démonstration ne change |
| 3 | Décision 8 : aucun cycle de cause | (a) comme place, si l'utilisateur admet Acyc : axiome du socle, au §1 après FE. Jusqu'à ratification : hypothèse, signalée, sert `G`, candidate au rang d'axiome, hors du socle (contrainte 8), au même rang que Pc et Pn | 4. Mots de l'utilisateur, en entier : « les cycles sont imposible dans les liens de causalité et j'ai l'intuition que c'est facile a démontrer strictement » ; puis « Non ce n'est pas le temps, pas besoin de temps je pense. Juste une question de définition un être contingent ne peut pas être une de ses propre cause ». La démonstration attendue n'existe pas : une situation de domaine {`a`, `b`}, chacun cause de l'existence de l'autre, vérifie tout le reste du socle. Contre une clause de D4 qui peut être fausse, (b1) et (b2) lue (β) : la contrainte 8 la range parmi les axiomes. Contre (b3), définition qui ne peut être fausse : elle laisse possibles les cycles de production, qu'elle cesse seulement d'appeler causes, et elle change ce que disent « sans cause », « ne dépendre de rien » (D19) et « fait brut » (D6). (b3) reste offerte à la ratification. L'admission d'Acyc et le choix entre (a) et (b3) reviennent à l'utilisateur | Si ratifiée : Acyc entre au §1 ; les mentions « si Acyc est admis au socle » tombent ; (b) perd sa réfutation par un cycle observé. Si ratifiée sous (b3) : les effets sur (b) sont les mêmes, mais « sans cause », « ne dépendre de rien » (D19) et « fait brut » (D6) changent de sens ; voir les coûts du filtre ([bilan de M2](../modules/m2/bilan.md), décision 8) et relire les fiches sur ces trois termes. Si renversée : presque rien : les témoins refaits sans cycle restent valides, T18 est déjà écrit sous les deux formes, les mentions conditionnelles deviennent sans objet |
| 3, suite | Portée d'Acyc | Sur toute chose, écrit « aucun être » | 4 : « aucune chose -> aucun être non ? » ; même portée sous FE (bilan, point 3). Acyc_c, sur les seuls contingents, n'est pas retenu : ses effets ne sont pas inventoriés, et la première phrase de l'utilisateur porte sur tous les liens de cause | Vers Acyc_c : inventaire des effets à faire ; un cycle observé établit alors un inévitable, sous réserve |
| 4 | Décision 1 : cause par intermédiaires | (a) : admise telle quelle (`n ≥ 2`) | 2 : aucun camp. Si Acyc est admis, (a) et (a′) coïncident. Sinon, (a) garde son coût d'équivoque : dans un cycle, une chose est cause de sa propre existence par intermédiaires (suite `a, b, a`). L'option (a) est maintenue. La relation sert aux modules suivants (H2 et unicité, transmis à M4) | Vers (c) : H2_s s'écrit en toutes lettres ; aucun résultat ne change |
| 5 | Décision 2 : étendre la clause d'asymétrie | (a) : garder la clause | 1 : (b) rouvre la décision du 2026-11-08 ; aucun camp | Vers (b) : texte de la clause étendu au cadre, ligne D18 du registre |
| 6 | Clause d'asymétrie, énoncé à deux noms | (d) : lecture littérale, la clause ne s'applique pas à un énoncé à deux noms | 2 : aucun camp démontré ; (d) n'ajoute rien à la lettre admise le 2026-11-08 | Vers (b) : sous Acyc, aucune base qui contient un universel (O) ne donne le comment d'un énoncé `Cause(g, c)` vrai ; la phrase de T30 change |
| 7 | Décision 3 : lecture de H2 | (c) : aucune lecture fixée, H2_d et H2_s consignées sous leurs noms | 2 : aucune lecture ne sert un camp à elle seule ; (c) ne retire aucune des deux aux modules suivants. « H2 » ne s'écrit seul que pour un résultat qui vaut sous H2_d et sous H2_s ; sinon, nommer la lecture (T29 (c) les sépare) | Vers (a) ou (b) : une ligne du registre ; les résultats, écrits pour chaque lecture, ne changent pas |
| 8 | Portée de « il » dans H2 | (e) : existentielle, comme le brouillon | 2 : rien à écrire ; T29 vaut tel quel | Vers (u) : une ligne de variante au registre |
| 9 | Décision 4 : portée de (c′) | (b) : (c′_fin), sur les ensembles finis, lecture de travail, non départagée, choix rendu à l'utilisateur ; les résultats qui diffèrent selon la lecture s'écrivent sous (c′_fin) et sous (c′_s) ; (c′_tot) et (c′_s) restent des lignes sous leurs noms | 1 : écarte (a) et (d), qui servent `G` avec ¬Sv. Elle ne départage pas (b) et (c) : avec ¬Sv, chacune donne un inévitable sous une condition de plus, (b) si les contingents sont en nombre fini, (c) si une situation les contient tous. La règle 2 non plus, leurs coûts étant symétriques. (b) est gardée parce que les reports sont faits, ce qui n'est pas un motif de fond : le choix entre (b) et (c) revient à l'utilisateur | Vers (a) ou (d) : la ligne (c′) change de portée ; (c′_tot), qui garde sa ligne, porte déjà la route vers `G` (L6). Vers (c), (c′_s) : la ligne (c′) se réécrit sur les contingents d'une situation et (c′_fin) devient la variante ; même avec ¬Sv, elle ne donne pas d'inévitable (T28 (c)), sauf si de plus une situation contient tous les contingents |
| 11 | Décision 6 : Pc comme axiome | (a) : Pc reste une hypothèse | 1 : (a) ne sert aucun camp de plus et ne rouvre rien ; (b) sert `G` et `¬G`, à signaler des deux côtés ; (c) dépend d'un texte à rédiger et rouvre la décision du 2026-11-01 ; (d) sert `G` et rouvre la rédaction de D18 | Vers (b), (c) ou (d) : T24 tombe, le lemme du modèle canonique gagne un cas de plus, plus aucune hypothèse de M2 n'a d'épreuve d'observation |
| 12 | Décision 5 : Pn comme axiome | (a) : Pn reste une hypothèse | 1 : (b) à (d) servent `G` | Vers (b), (c) ou (d) : la définition du modèle du socle s'étend ; L4, L7, T26, T27 (b) et T29 (b) perdent une hypothèse |
| 10 | Lecture de Q3 | Sans objet : le point 12 ne retient pas (b) | | Rouvert si le point 12 passe à (b) |
| 13 | Stipulation de « varie » | (a) : admise | 2 : le brouillon l'emploie déjà ; aucun camp | Vers (b) : chaque emploi récrit en toutes lettres |
| 14 | Stipulation de « exiger » | (a) : admise | 2 : aucun camp ; (b) demande une lecture que seul l'utilisateur fixe | Vers (b) : la question de M2 récrite avec « entraîne » |

Le point 1, la lecture R1 de (b_s), n'est pas une décision : lecture déjà suivie, à consigner au journal à la ratification. Cette lecture sert `G` : elle porte T27 et ferme sans Pc la route de Pr vers `¬G` ([hypothèses](../modules/m2/hypotheses.md)).

Signalement (contrainte 8) : de ces décisions, une seule retient un énoncé qui sert un camp : Acyc, qui sert `G`. La lecture R1 de (b_s), déjà suivie, sert aussi `G`. Admis, Acyc aurait deux effets. Du côté de `G`, (b) perdrait sa seule réfutation par un ensemble fini d'observations. Du côté de `¬G`, avec E1, U0, et Pr jointe à Pc, demanderaient chacune une infinité de choses dans la situation réelle ; ce n'est pas une réfutation. Aucun axiome n'est admis d'aucun côté : Acyc, Pn et Pc, qui servent `G`, Pr et U0, qui servent `¬G`, sont des hypothèses. Tout résultat des modules suivants qui emploie Acyc le dit dans sa colonne « Repose sur ».

## Ce qui revient à l'utilisateur seul

La délégation porte sur des arbitrages à ratifier. Ce qui suit la dépasse.

- **Admettre Acyc, ou non.** La démonstration que tu attendais n'existe pas : deux choses qui se causent l'une l'autre forment un modèle qui vérifie tout le reste du socle. Interdire les cycles demande donc de le poser. Tant que tu ne l'as pas admis, Acyc reste une hypothèse, hors du socle.
- **Sa place, (a) ou (b3).** (a) : un axiome, qui peut être faux. (b3) : une définition, qui ne peut pas l'être, plus près de « juste une question de définition ». Le motif contre (b3) : les cycles de production restent possibles, on cesse seulement de les appeler des causes, et cela change le sens de « sans cause », de « ne dépendre de rien » (D19) et de « fait brut » (D6).
- **La portée de (c′), (c′_fin) ou (c′_s).** Les règles d'arbitrage ne départagent pas. (c′_fin) sert de lecture de travail en attendant.
- **Consigner au journal, à la ratification**, tes mots sur les cycles et la lecture R1, qui n'y sont pas.
- **Fiches des membres.** Le changement de statut d'Acyc touche les lignes qui le disent admis, chez le théiste (M0 (b), M1 AO (2 bis), M2 Acyc et (b)) et le nécessitariste (M0 (b) et Pr_c, M1 AO (2 bis) et (b), M2 Acyc, (b) et finitude, ligne de cohérence). Chacun révise les siennes et peut tenir Acyc comme hypothèse assumée. Le refus partiel d'AO du naturaliste n'est plus requis avant ratification ; les lignes du sceptique sont déjà écrites pour les deux états. S'ajoutent, à réviser : chez le théiste, M0 Irréflexivité et « Par intermédiaires », M1 Asymétrie, M2 Cause par intermédiaires, Pc et (b_s) ; chez le nécessitariste, M2 Pc et cause par intermédiaires. Les révisions des deux fiches sont faites (commits 65917d3 et f30c7ea).
- **Case du naturaliste** dans [la population](../population/population.md). Texte proposé, à certifier par lui puis par un membre opposé avant report : « un énoncé établi sans observation ne conclut à aucun énoncé de la forme `∃x F(x)`, ni à sa possibilité ou à sa nécessité ; il ne conclut à la négation de l'un d'eux que par la logique, les définitions, FE, l'irréflexivité de la cause et la rigidité des noms ; il peut conclure à des conditionnels et à des disjonctions entre eux (P1, T3e) ; une observation parmi les prémisses est nécessaire, non suffisante ».
