---
title: "Question de Dieu : M4, bilan, décisions et reports"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, bilan, decisions]
status: draft
updated: 2026-12-24
---

# M4, bilan, décisions et reports

## État

**Module clos à titre provisoire** (2026-12-23), deux recontrôles (le second le 2026-12-24). Deux tours faits, verdicts définitifs rendus, corrections D-1 à D-31 appliquées, recontrôle du vérificateur fait ([recontrôle](tour2/verificateur-recontrole.md)), ses corrections C-1 à C-14 appliquées ([débat](debat.md#recontrôle-après-les-corrections-définitives-2026-12-23)). Second recontrôle ([contrôle du report](tour2/verificateur-recontrole-2.md)) : C-1 à C-14 relues, E-1 à E-6, F-1 et F-2 appliquées le 2026-12-24 ; D35 perd « , autre que `x` », que seule Lim_P2 porte désormais. Le même jour, Lim_K1, Lim_C1 et Lim_F1 sont scindées en six hypothèses ([débat](debat.md), « Second recontrôle et scission des limites »). Ce dernier report n'est pas recontrôlé. « Provisoire » : aucune définition, aucune hypothèse, aucun axiome n'est admis par l'utilisateur, et les treize décisions restent à ratifier.

## Validité

- Contrôlé par le vérificateur, au second tour, sur le texte d'avant les corrections : [contrôle](tour2/verificateur.md), [débat](debat.md). Les limites étaient alors dans les définitions.
- Recontrôle après correction ([recontrôle](tour2/verificateur-recontrole.md)) : les 32 pas et routes de la liste du formalisateur sont VALIDES dans les classes essayées ; aucune route écrite dans les notes ne tombe ; chaque limite nommée par un statut y est nécessaire. 288 contrôles, 1001 mutants. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses.
- Second recontrôle ([contrôle du report](tour2/verificateur-recontrole-2.md)) : treize des quatorze corrections conformes, un écart sans effet (C-12) ; T57 (h) VALIDE telle qu'écrite, et sa route sœur, avec TP à la place de PdT, aussi.
- Contrôle borné du formalisateur après les corrections D-1 à D-31, et contrôle partiel des moitiés de limites : [résultats](resultats.md), « Contrôle mécanique ».

## Ce que le module établit

Si D28 à D37 sont admises. « Clause » : SOUS la clause M4-2 (a). Les énoncés exacts et les statuts complets sont aux [résultats](resultats.md).

| Énoncé, en bref | Résultat | Sous quelles hypothèses |
|---|---|---|
| Le nombre des êtres nécessaires ne dépend pas de la situation | L14 | aucune |
| Les mots nouveaux n'ajoutent aucun énoncé ancien, donc ni `G` ni `¬G` | L15 | clause |
| H3_L et non-H3_L, toutes deux vraies si `¬G` | T46 | aucune |
| Les lectures C, K, F, KV, KC sont séparées | T47 | aucune ; « qui choisit est cause variable » : Lim_C1c, Lim_C2 |
| `G`, L7 et H2 ne donnent ni « au plus un » ni « plusieurs » | T48 | aucune |
| Au plus un être nécessaire | T49 | Conn ; H2_u, Uc, un contingent ; Idn, Mn ; Mo, PdT ; Reg, TP ; Reg, PdT ; Reg_i, PdT |
| Plusieurs êtres nécessaires | T50 | Sép avec L7 (clause), ou avec `G` et H2_s |
| Un contingent causé par un être nécessaire en fait une cause variable | T51 | `G`, H2_d, un contingent |
| Sans mot nouveau, ni GP_L ni GI_L | T52 (a), (b) | clause |
| Un être nécessaire est personnel, au sens `L` | T53 | à chaque route, une prémisse qui contient le mot : table D des [hypothèses](hypotheses.md) |
| Aucun être nécessaire ne l'est | T54 | `G`, et Kdep, Cdep, Fdep, Pt avec Nht, Has, ou Cnst, Nec, Préc_f avec Lim_C1c, Lim_C2 ou Lim_F1c selon la route |
| `□¬G` par la personne | T55 | H3_L et l'une de ces prémisses |
| Le choix exercé partout exclut une situation sans contingent | T56 | `G`, H3_C exercée partout, Pn_i, Lim_C1c, Lim_C2 |
| Le monde-chose est nécessaire | T57 (d) | Mo, Ptc dans `r`, Pr_c, Pc partout, Pn_i ; clause |
| `□¬G` par le monde-chose | T57 (e) | Mo, et l'un des cinq groupes nommés |
| `□¬G` par le contingent pris comme une chose, miroir de T57 (g) | T57 (h) | « `k` est un contingent de `r`, tout des autres contingents de `r`, dont un au moins existe », PdT, Uc, H2_d, les trois dans `r` |
| Perm ne suit de rien de tout cela, sa négation non plus | T58 | aucune ; modèles à mots nouveaux, clause |

Aucune route n'a ses prémisses établies.

## Ce que le module n'établit pas

- Ni `G`, ni `¬G` ; ni Uniq, ni Plur ; ni H3, ni sa contraire, en aucune lecture ; ni aucune hypothèse examinée.
- Que « personnel » ait l'un des sens de D32.
- Qu'il n'y ait pas d'autre route : « aucune trouvée » dit seulement que le débat n'en a pas donné.
- Qu'un être nécessaire personnel, ou non personnel, soit un fondement.

## Routes par camp

Tables A à D des [hypothèses](hypotheses.md) : A au commit a737f43, B au commit 693514f, C les mentions, D les autres cibles.

**Date des limites.** Sous M4-10 (b), les limites sont des hypothèses, et aucune n'était inscrite au commit a737f43. Six lignes de la table A en nomment une : leur route est démontrée et leur camp se dit « à part ». À cette date, elles ne valent au sens (r) que si M4-10 passe à (a). Les moitiés Lim_K1e, Lim_K1o, Lim_C1e, Lim_C1c, Lim_F1e et Lim_F1c sont inscrites le 2026-12-24 : une route écrite avec l'une d'elles est « à part » pour toute date antérieure.

| Vers | Lignes « à part » sous M4-10 (b) |
|---|---|
| `¬G` | H3_C, H3_F, H3_KV, H3_KC avec Nht et Préc_f ; H3_C, H3_KC avec Nec et Pn_i ; H3_C exercée partout |
| `G` | Prov ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; le tout de *tous* les contingents |

Au commit 693514f, ne sont pas inscrits avec leur refus, et leur camp se dit aussi « à part » : Cdep, Fdep et leurs négations ; H3_KC ; H3_C exercée partout ; « deux choses dans `r` » ; l'existence du tout de *tous* les contingents ; l'existence de `k` au sens de D36.

**Miroir trouvé pour T57 (g)** au recontrôle : T57 (h), vers `¬G`. Personne ne le prend. Pour T57 (f), aucun trouvé.

En bref, sans que le nombre mesure rien :

- **Des deux côtés** : Cnst_i ; Mo, Ptc, PdT ; l'existence de `k` au sens de D36, vers `¬G` s'il est contingent et n'est pas seul ; Lim_C1c et Lim_F1c, selon ce qu'on leur joint.
- **`G` seulement, à ce jour** : Prov ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; `¬`Cnst_i, `¬`Perm ; l'existence de `k` à l'ancien sens ; Lim_K1e, Lim_C1e, Lim_F1e, Lim_P2.
- **`¬G` seulement, à ce jour** : Cnst, Conn, Sép, Perm, TP, Mct, Lim_C2 ; Has, Pt, Kdep, Cdep, Fdep et H3_L, prises ensemble selon les lignes.
- **Aucun camp trouvé** : Lim_K1o, Lim_P1, Lim_P3.
- **Des deux côtés aussi** : nier un énoncé que `¬G` rend vrai à vide, c'est affirmer `G`.
- **Déséquilibres qui restent**, relevés au [débat](debat.md) : une prémisse vers GP peut ne valoir que dans `r`, une prémisse vers GI doit valoir partout ; vers « non personnel », des prémisses sans mot nouveau suffisent une fois les limites admises, vers « personnel » jamais ; plus de routes vers `¬G` que vers `G` reposent sur une prémisse que leur conclusion rend vraie.

## Décisions provisoires

Prises le 2026-12-23 en l'absence de l'utilisateur, **à ratifier**. Motifs, règle suivie et ce que changerait une autre option : [décisions provisoires](../../methode/decisions-provisoires.md), section M4, relue par le sceptique ([relecture](tour2/sceptique-decisions.md)). Elle finit par sept questions pour l'utilisateur.

| N° | Objet | Option retenue à titre provisoire |
|---|---|---|
| M4-1 | lecture de « personnel » (D32) | (a′) lectures séparées C, K, F, KV, KC, aucune élue ; « cause variable » hors des lectures |
| M4-2 | mots nouveaux dans les bases et les observations | (a), lecture de travail : ni dans les unes ni dans les autres ; portée au statut, non écrite à D18 ni au §1 |
| M4-3 | portée | (a) au moins une fois |
| M4-4 | ce que H3 affirme (D33) | (a) tout être nécessaire l'est |
| M4-5 | « unique » (D34) | (c) formes séparées et nommées ; le mot nu, hors de toute inférence |
| M4-6 | tout, partie, monde-chose | (a) la définition ne pose et n'exclut aucune cause ; une chose seule est un monde-chose, à vide |
| M4-7 | « conduit à » | (c) « route démontrée vers », avec mentions |
| M4-8 | dessein (D31) | (a″) quelqu'un qui vise et qui est cause : hypothèse à part |
| M4-9 | statut des hypothèses de M4 | (a) aucune n'est admise |
| M4-10 | limites de D29 à D31 et D35 | (b) sorties des définitions, inscrites comme hypothèses ; Lim_K1, Lim_C1, Lim_F1 en deux moitiés chacune depuis le 2026-12-24 |
| M4-11 | « providence », « hasard » | (a) pour les seuls contingents |
| M4-12 | « on peut les regrouper en un seul être appelé Dieu » | non tranchée : Reg et Reg_i inscrites, suite écrite sous (a), (b), (c) |
| M4-13 | classer une option de définition | (a) oui, tant qu'elle est à décider |

## Ce qui revient à l'utilisateur seul

1. Le sens de « personnel » : une lecture, plusieurs, ou une autre ; et sa portée.
2. « Choisir » et « viser » contiennent-ils, pour lui, « produire » ? Si oui, Lim_C1c et Lim_F1c reviennent aux définitions, et leurs routes perdent une hypothèse. Que celui qui choisit, connaît ou vise existe (Lim_C1e, Lim_K1e, Lim_F1e) est une question à part.
3. La clause M4-2 (a) s'écrit-elle à D18 et au §1, textes admis ? Sinon, la suite sous (b) est en tête des [résultats](resultats.md).
4. Que veut dire « regrouper » dans « Un être nécessaire ne doit dépendre que d'autres êtres nécessaires ou de personne ; on peut les regrouper en un seul être appelé Dieu » ([journal](../../methode/journal.md), l. 53) : un tout de nécessaires (Reg), un tout d'inévitables (Reg_i), une façon de parler, ou autre chose ? Tient-il encore cette phrase ?
5. Son propre acte d'examiner est-il un cas de `Connaît` ? S'il l'est, Sav est pour lui un constat, non une hypothèse, et la clause M4-2 (a) est à revoir.
6. L'admission de D28 à D37, et de toute hypothèse qu'il voudrait porter en axiome.
7. Le refus de Mo porte un « coût d'expression », type que la contrainte 3 ne connaît pas : l'ajouter, ou classer ce coût parmi les siens.

## Points ouverts

- Un sens de « personnel » dont M0 à M3 donneraient une part.
- Une route vers « au plus un » dont aucune prémisse ne porte déjà sur le lien, la nature ou le tout.
- Miroirs non trouvés : T49 (b) à (d), (f), (g) ; T49 (h) et T51 (c) ; T57 (f).
- Une route où H3_K servirait un camp au commit a737f43.

## Reste à contrôler

- Au-delà des classes finies du [recontrôle](tour2/verificateur-recontrole.md), tout repose sur les preuves écrites.
- Les choix successifs, et la validité des modèles infinis pour tout `n`, ne sont contrôlés qu'à la main.
- La scission de Lim_K1, Lim_C1 et Lim_F1 : que chaque statut récrit nomme la bonne moitié est lu dans les preuves, et contrôlé en partie seulement ; la preuve par retrait est à refaire par le vérificateur. Lim_C1c mène aussi à `G`, avec `¬`Cdep, par Pc : à contrôler.

À la main seulement ([recontrôle](tour2/verificateur-recontrole.md), partie 10) : les choix successifs, partout où ils sont nommés ; la validité pour un nombre quelconque de choses ou de situations ; tout modèle infini au-delà de ses 6, 9 et 12 premiers termes ; (b_ens) à l'infini ; T19 (a) non coupé, au-delà de la profondeur 4 ; MC_v dans g1 (M3) ; une observation quelconque en R10 ; la clause 1 de la table des camps ; les statuts, les citations et les renvois.

Par construction, sous M4-2 (b), le script du vérificateur vérifie la suite de cette lecture, non la lecture. « Aucun contre-modèle » n'est pas une preuve.

## Transmis à la suite

Provisoire : [index](index.md), « Renvoyé à plus tard ».

## Reports

Faits le 2026-12-24, à titre provisoire et non ratifiés : [registre](../../socle/registre.md) (D28 à D37, L14 à L16, T46 à T59, hypothèses et limites de M4) et [lexique](../../lexique.md). Restent : sommaire, journal, vérifications ; n13, n14 et T45 (f) de M3 au registre ; M4-8 et M4-10 aux décisions provisoires, où la scission n'est pas écrite. Les fiches des membres se corrigent à part, d'après leurs certifications.
