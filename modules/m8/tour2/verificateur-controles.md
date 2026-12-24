---
title: "Question de Dieu : M8, tour 2, contrôles du vérificateur formel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, souffrance, silence, attributs, verification]
status: draft
updated: 2026-12-24
---

# M8, tour 2 : recontrôles du vérificateur

Objet : les douze points de la [partie 6 du débat](../debat.md), puis V-3, 𝔑★, les contre-modèles des membres, les hypothèses proposées et les routes sœurs. Une dérivation VALIDE est correcte ; cela n'accrédite aucune de ses prémisses. Verdicts : VALIDE (aucun contre-modèle dans la borne) ; NON VALIDE, avec contre-modèle ; CONFORME (un modèle rend vrai et faux ce que son auteur en dit) ; NON CONTRÔLÉ, avec le motif. Les répliques de ce tour n'ont pas été lues.

Script : `check_m8_t2.py`, [annexes](../../../annexes/verifications.md), section « M8, contrôles du tour 2 ». Version finale : code 0, 1009 contrôles, 0 échec ; 206 mutants, 206 tués. Le premier lancement a rendu le code 1 (967 contrôles, 4 échecs), et tous les mutants n'ont pas été tués au premier passage : voir « Attentes démenties ».

Borne : 2 ou 3 choses nommables, 2 ou 3 situations, plus une chose hors de tout domaine ; exhaustif dans chacune des quatre classes. Les 49 routes sont reprises en 4 choses et 2 situations, 4 et 3, 5 et 2 : aucune ne tombe.

Notation : celle du débat. `{choses de r} / {choses de la deuxième situation}` ; `s1` est `r`. « Constat » : la prémisse qui dit qu'une chose est ainsi dans `r`. « Bon dans `r` » : « tout être nécessaire est bon dans `r` ». Toute route vers `¬G` donne aussi `□¬G`, `G` ne dépendant pas de la situation.

## Synthèse

- **V-3 : le synthétiseur a raison contre moi.** Prn est fausse dans 𝔑★ ; mon premier tour ne l'avait jamais évaluée.
- **𝔑★ reste exact pour T97 (b)**, et les cinq membres ont raison sur les lectures : sous S, T, E, les ponts KM, PM, VM portent sur l'existence de la victime.
- **Une imprécision du débat change un verdict de validité.** Avec H4_V telle que M5 la définit (« dans une situation »), la route de Pont_BV et S1 sont **NON VALIDES**. Elles sont valides avec « bon dans `r` ».
- **Contre-modèles des membres** : tous conformes tels qu'écrits.
- **Hypothèses** : aucune incohérente, aucune ne tranche `G` seule. Trois camps sont à corriger : Lim_Ve, KM_P, et la comparaison de Req avec Req_K.
- **Sœurs** : celle de Bvm existe. Pour Imm_F et Kall_P, la forme montre qu'il n'y en a pas.

## Les douze points de la partie 6

| N° | Verdict | Ce qui est établi, et la réserve |
|---|---|---|
| 1 | VALIDE | Constat, KM_e, PM_e, VM_e, Eff_e donnent `¬G` sous M, S, T et E. Constat et SG de la même lecture donnent `G`. Chaque prémisse est nécessaire, chaque témoin conforme. |
| 2 | CONFORME | Le modèle à quatre choses et celui du théiste rendent vrai ce que T97 (b) affirme. Détail plus bas. |
| 3 | VALIDE, une phrase à corriger | Req_m entraîne Req et Req_K. **Req et Req_K ne s'entraînent dans aucun sens** : dire que Req_K rend moins de maux gratuits que Req (D-10 et partie 4 du débat, M8-4) est faux en général. Contre-modèle : `{a, b} / {a, b}`, `Bon(a)`, `Empo(a, b)`, `Mauvais(b)` dans `r` seulement : `b` n'est pas gratuit sous Req, il l'est sous Req_K. En sens inverse : `{a, b} / {a}`, les mêmes dans `r`, `Mauvais(a)` dans `s2`. T99 passe sous Req_m et sous Req_K. T99 (c) élargie : VALIDE. T99 (c) causale : VALIDE avec Pn_i et Pc, les deux nécessaires, NON VALIDE sans l'une d'elles. |
| 4 | VALIDE | Nat_s entraîne Nat, Vl entraîne Vl_s ; aucune réciproque. Nat_s, KM, PM, Vl_s, Eff donnent `¬G`, cinq prémisses nécessaires. |
| 5 | VALIDE avec « bon dans `r` », NON VALIDE avec H4_V | Voir la section suivante. Ne-2 : VALIDE vers « aucun être nécessaire n'est à la fois quelqu'un et bon dans `r` », NON VALIDE vers `¬G`. Prémisses toutes nécessaires (7, 6 et 5). |
| 6 | VALIDE | S2 et S3 vers `¬G` ; Cpe, Pem, Sans_E et Dme, Sans_E vers `G`. Prémisses nécessaires, témoins du moraliste conformes. En outre, Bpg et Cmp ensemble : nul n'est tenu d'empêcher une chose mauvaise de `r`. |
| 7 | VALIDE | C-1 à C-4. T105 (b) donne « aucun être nécessaire ne choisit », et `¬G` avec H3_C. |
| 8 | VALIDE | H3_C, Lim_C1c, Lim_C2, Pn_i, PMM_c, Mm_c donnent `¬G`, six prémisses nécessaires. |
| 9 | VALIDE | KM, PM, Eff suffisent au corollaire sur `Laisse` ; `G` et Exm y sont superflues (sans elles il est vrai à vide). ¬Mc équivaut à « `G` et Ign » ; ¬Nk équivaut à « `¬G` et Savc ». |
| 10 | VALIDE | Les huit couples donnent `G`, deux prémisses nécessaires chacun : Exch et Nch ; Mxr et Nmx ; Exlo et Nlo ; Exj et Njo ; Rpa et Irr_sans ; Bpg et Grt_sans ; Exl et SG_T ; Irr et « si `¬G`, Rpa ». |
| 11 | VALIDE, sauf une part NON CONTRÔLÉE | Ign_c et Mc_c donnent `¬G` ; « un contingent croit » et « si `¬G`, personne ne croit » donnent `G` ; Mc et Mc_c indépendantes. M8-8 (b), KM lu « sait que `y` est mauvais » : T98 reste valide. PM bornée aux contingents, avec Cm : valide. M8-7 (b) : NON CONTRÔLÉ, le texte ne donne pas la signature d'une Faute définie par `Doit`. T103 tient pour toute lecture de Faute, qui y est un prédicat quelconque. |
| 12 | CONFORME | Ne-4 : `G`, H2_s, Cnst, ExCont, Pn_i, Pc et « aucun cycle » vraies, H2_d fausse. ExCont, Cnst, H2_d donnent `¬G` ; avec H2_s à la place de H2_d, NON VALIDE. Le miroir de Ne-13 et sa forme bornée : VALIDES. |

### H4_V n'est pas « bon dans `r` »

M5 donne à H4_V la forme de D33 : bon **dans une situation au moins**. D-6 et le tableau 3.2 du débat écrivent « H4_V » ; le théiste écrivait « tout être nécessaire est bon dans `r` (H4_V sous condition) ».

| Prémisses | Vers `¬G` |
|---|---|
| H4_V (M5), « choisit dans `r` », Pont_BV, Exm, KM, PM, Eff | **NON VALIDE** : `{b} / {b}` ; `s1` : `Mauvais(b)`, `Connaît(b, b)`, `Peut(b, b)`, `Choisit(b, u)` ; `s2` : `Bon(b)` |
| S1 : Exm, KM, PM, H4_V (M5), Bvm, Eff | **NON VALIDE** : le même, sans le choix |
| Les deux, avec « bon dans `r` » ou « H4_V partout » | VALIDE |
| S1 sans aucune des deux | donne « aucun être nécessaire n'est bon dans `r` » |

Dans ces contre-modèles, l'être nécessaire est bon ailleurs que dans `r`, et mauvais dans `r`. Le pendant de Th-6 (« mauvais » pour « bon », avec « une chose est bonne ») est valide, et conclut lui aussi à `¬G`.

## V-3 : « il manque Prn »

Mon premier tour corrigeait la liste des énoncés faux dans 𝔑★, et en oubliait un lui-même. Recontrôlé par les deux encodages : `Mauvais(c)` dans `r`, donc « rien n'est mauvais dans `r` » est faux. **Le synthétiseur a raison.**

Motif de l'oubli : mon script rangeait les énoncés de 𝔑★ en quatre listes (vrais, faux, aussi, restants) et Prn n'était dans aucune. Il ne signalait pas un énoncé absent des quatre. Le nouveau script évalue tous les énoncés encodés et échoue si un énoncé faux manque à la liste.

La liste jointe de D-3 est exacte : VM, Vg, Vl, Mc, Rpr, Rpa, Prn, PMM, Om_U, Pier, Cnst, Imm_C, Imm_K, Lo, avec Lib et Bpg, sont fausses dans 𝔑★. Elle est complète parmi les 28 ponts, attributs et constats du module que le script encode.

## 𝔑★ et les lectures S, T, E

Je disais 𝔑★ exact, et il l'est : tout ce que T97 (b) en affirme est vrai. Ce que les membres ajoutent est vrai aussi, et mon premier tour ne le disait pas. Les deux ne se contredisent pas.

**Pourquoi.** `Ma` n'entre que dans l'antécédent des ponts. D30 lit `Connaît(g, y)` « sait que `y` existe », et `Veut(g, y)` porte sur l'existence de `y`. Si `Ma` est `Souffre`, `y` est qui souffre : VM dit alors « veut que la victime n'existe pas ».

| Route | M (Mauvais) | S, T, E |
|---|---|---|
| T98 (a) et (b), T99, T100, `Ma` lu selon chaque lecture | `¬G`, à partir de ponts sur l'existence du mal | `¬G`, mais à partir de ponts sur **l'existence de la victime** ; rien n'est dit de son état |
| T98 (c) | idem | idem ; la preuve n'emploie rien de `Ma` |
| T98 refaite avec KM_e, PM_e, VM_e, Eff_e | `¬G`, l'état étant « `y` est mauvaise » | `¬G`, à partir de ponts sur l'état : c'est l'argument de la souffrance |
| T101, T102, T103, T105, T106 | sans objet | sans objet : `Ma` n'y figure pas |

Pont d'existence et pont d'état sont **indépendants** : pour K, P et V, sous S, T et E, chacun peut être vrai et l'autre faux, avec `G` (18 modèles). La validité ne départage donc pas les lectures ; le sens des prémisses, si. Les routes passent aussi sous `Priv`, lu « existe et n'est pas bon ».

**Le modèle à quatre choses** (D-2) est conforme : victime, mal et ignorant y sont trois choses. Il a la valeur de 𝔑★ sur 117 énoncés du module et sur tous ceux du tour 2. Celui du théiste est conforme aussi ; l'ignorant y est la victime. Dans les trois, tels quels, les ponts d'état KM_e, PM_e, VM_e sous S sont faux, faute de rien poser sur l'état. Si l'on ajoute au modèle à quatre choses « sait » et « peut » sur l'état, KM_e et PM_e deviennent vrais, VM_e reste faux : c'est la forme à donner si T97 (b) doit parler de souffrance.

## Contre-modèles des membres

Une soixantaine de modèles repris un par un. **Aucun n'est non conforme.**

| Modèle | Verdict | Portée |
|---|---|---|
| Mo-2 | CONFORME | `d` existe dans `s2` sans que `c` y soit un mal, et pourtant Req est vraie et `c` n'est pas gratuit. Il contredit la clause « Exclut » de D64, qui est à corriger. Sous Req_m, `c` est gratuit. |
| Sc-7 | CONFORME | Deux choses suffisent pour M8-5 (b), ordre strict dans chaque situation, PMM vraie, avec `G` comme avec `¬G`. |
| Th-1 | CONFORME | La séparation VM sous M, VM sous S, et le modèle corrigé. |
| Na-5 | CONFORME, et plus | Sous `¬G`, les ponts sont vrais à vide. Sous le constat, leur conjonction **équivaut** à `¬G` pour T98, T99, T100, T102 (a) et T103 (a). |
| Ne-6 | VALIDE | Sous `G`, nier Mc équivaut à affirmer Ign. |
| Sc-3 | VALIDE | « Compossibles » lu « possible ensemble » donne `◇G`, donc `G`. Par la forme, sans L4 : `G` a la même valeur dans toute situation. |
| Mo-4, Mo-11 ; Sc-1, 2, 8, 11, 13, 14 ; Th-2, 3, 5, 6, 9, 12 et partie 3.3 ; Na-1, 6, 7, 8, 11, 13 et D ; Ne-4, 5, 7, 8 ; D-4, D-27 | CONFORMES | L'annexe donne chacun. |

« Om_U équivaut à `¬G` » tient avec et sans D4.

## Hypothèses proposées

**Cohérence.** Chacune des 52, et son refus, a un modèle où une chose existe dans `r`. Aucune ne donne `G` ni `¬G` seule. Certains refus, si :

- refus qui donnent `G` seuls : les ponts d'état, VM_B, KM_P, PM_P, VM_P, Vl_s, Vg_m, Vg_K, Mm_c, Mc_c, Imm_F, Kall_P, Nmq, Avec_E ;
- refus qui donnent `¬G` seuls : SG_S, SG_T, SG_E, Nch, Nmx, Nlo, Njo, Irr_sans, Grt_sans, Sans_E.

C'est la forme « tout être nécessaire... » ou « si `¬G`... » qui le fait, non un appui : à écrire à côté de chaque refus.

**Camp.** Recherche avec au plus trois énoncés antérieurs, parmi les 122 du premier tour (H3_F et son refus compris, liste en annexe) et 14 « si » de routes. 710 lignes relues dans de plus grandes classes : 39 tombent (23 de PMM_c, 13 de ¬Cmp, 3 de ¬Grt_m) et ne sont pas comptées.

| Hypothèse | Camp au débat | Camp trouvé |
|---|---|---|
| Ponts d'état | `¬G`, avec le constat | confirmé par la route entière ; aucun à trois énoncés |
| SG_S | `G`, avec Exs | confirmé |
| Nch | `G`, avec Exch | confirmé ; aussi avec Grt et Lib, Exm et Lib |
| Pont_BV, Bvm | `¬G` | confirmé par les routes, avec « bon dans `r` » ; aucun à trois énoncés |
| VM_B, PM_P, VM_P | contre un être nécessaire personnel | confirmé (C-1, Ne-2) ; aucun à trois énoncés |
| **KM_P** | contre un être nécessaire personnel | **aussi `¬G`** : KM_P, « ce qui connaît est causé » (K_dep), H3_C, Exm |
| SG_P | être nécessaire personnel, avec Exm | confirmé ; aussi avec Grt, Nat ou Cm, qui posent chacun un mal |
| Nat_s | `¬G` | `¬G` avec KM, PM, Vl_s, Eff ; **et `G`** avec SG |
| Grt_K, et Grt sous Req_m | `¬G` | `¬G` avec les ponts ; **et `G`** avec SG |
| Vl_s, Vg_K | `¬G` | confirmé par les routes |
| PMM_c, Mm_c | `¬G` | confirmé (point 8). Les camps de PMM_c à trois énoncés étaient tous des artefacts de la borne. |
| Mxr, Exlo, Exj, Irr_sans, Grt_sans | `G`, avec la compagne | confirmé |
| Exch | `G`, avec Nch | confirmé ; **et `¬G`** avec Om_A (ou Om_C) et Cnst, entre autres |
| **Lim_Ve** | nécessitarisme impersonnel | **l'inverse** : `G`, Exm, VM et Lim_Ve donnent « un être nécessaire est quelqu'un ». Pour l'impersonnel, elle ne donne que la contraposée : s'il n'y en a aucun de tel, Exm, VM, Lim_Ve donnent `¬G`. |
| Lim_Ré | être nécessaire personnel, avec T102 (b) | confirmé : Exl, Rpa, Rpn, Lim_Ré |
| Imm_F, Lim_F2 | contre un être nécessaire qui vise | confirmé (C-4) ; et `¬G` avec Lim_F1c et H3_F (Imm_F demande en plus Aut_0, Avec_D ou Rb_D ; Lim_F2, que les causes soient constantes) |
| Kall_P | contre un être nécessaire qui connaît | confirmé (C-2) ; aucun à trois énoncés |
| Lj_n, Lj_t | aucun ; contre Grt | NON CONTRÔLÉ : le texte ne fixe pas de signature, et je n'en invente pas |

Autres liens : KM_P et Bvm entraînent VM_B, comme le débat l'écrit ; entre Pont_BV, Bvm et VM_B, aucune n'en entraîne une autre à elle seule. Exl et Rpn entraînent Irr_sans.

## Routes sœurs

Toutes les routes sœurs écrites par le sceptique, le théiste et le naturaliste sont VALIDES, sans prémisse superflue.

**« Même force ».** Je peux compter les prémisses, et celles que la conclusion rend vraies à vide. Je ne peux pas dire laquelle est la plus croyable.

| Paire | Vers `¬G` : prémisses, dont non vides | Vers `G` : prémisses, dont non vides |
|---|---|---|
| T98 sur l'état, et constat avec SG | 5, dont 1 (le constat) | 2, dont 1 (le constat) |
| T99, T100, T102 (a), T103 (a), et leurs sœurs | 1 non vide | 2, dont 1 |
| T105 (b) | 4, dont 2 | sœur Exch, Nch : 2, dont 1 |
| Pont_BV ; S1 | 7, dont 2 ; 6, dont 2 | sœur de Bvm : 3, dont 2 |

Au sens « même nombre de prémisses non vides », T98 et sa sœur sont donc à égalité ; au sens « même nombre de prémisses », non. E-14 est à fixer avant d'écrire « même mesure ».

**Un lemme.** Un énoncé vrai dès que `¬G` n'est jamais une prémisse nécessaire d'une route vers `G` : là où la route pourrait échouer, il est déjà vrai. Donc :

- **Imm_F, Kall_P, Vl_s, Vg_K, Mm_c** : aucune sœur vers `G` ne peut les employer. Imm_F et Kall_P n'en ont pas non plus vers « un être nécessaire est quelqu'un ». Ce n'est pas « à demander », c'est exclu par la forme. Leur pendant ne peut être qu'un autre énoncé, de la forme « si `¬G`... ».
- **Bvm** n'est pas dans ce cas, et **sa sœur existe** : « une chose bonne de `r` y connaît un mal » ; Bvm ; « s'il n'existe aucun être nécessaire, rien de bon ne veut l'absence d'un mal ». Elles donnent `G`, trois prémisses nécessaires.
- **Sœurs formelles, textes** : Nat_s et « si `¬G`, Lib_s » ; ¬PMM_c et « si `¬G`, PMM_c » ; Grt_K et « si `¬G`, Bpg_K ». Les trois donnent `G`.
- **Lim_Ve, Lim_Ré** : elles servent déjà un être nécessaire personnel. Aucun camp contraire trouvé avec trois énoncés au plus ; je n'en ai pas cherché au-delà.

**Deux « si `¬G` » inscrits ensemble donnent `G` sans aucun constat** : Irr_sans et SG_T ; Grt_sans et SG. Le miroir est vrai aussi : « si `G`, Irr » et Rpr donnent `¬G`. Qui les inscrit côte à côte doit le dire.

## Ce que le premier tour laissait non contrôlé

- **Couvert maintenant** : les lectures S, T, E et `Priv` ; `Jouit`, dans Exj et Njo ; les hypothèses des membres ; les classes à 4 et 5 choses pour toutes les routes neuves et tous les camps trouvés.
- **Non-régression** : les verdicts du premier tour restent justes (script du premier tour relancé : code 0, 516 contrôles, 0 échec). Seul V-3 est retiré.

## Asymétrie

Mes erreurs et mes trouvailles ne vont pas toutes du même côté. La distinction existence ou état affaiblit T98 sous S, T, E telle qu'écrite, et la répare aussitôt à cinq prémisses. H4_V affaiblit deux routes vers `¬G`. Le lemme retire des sœurs vers `G` ; celle de Bvm en ajoute une. KM_P gagne un camp `¬G`, Nat_s et Grt_K un camp `G`. Rien ici ne dit que `G`, ni que `¬G`.

## Attentes démenties

`attentes.md` est écrit avant tout lancement et n'a pas été retouché.

1. **J2** : j'attendais `G` de E1 et de deux des clauses de L4. Il faut E1, Pr_c, Pc, Pn_i et « aucun cycle » ; j'en avais oublié deux. Deux lancements en échec.
2. **L5** : KM_P était attendue sans camp ; elle en a un vers `¬G`. Imm_F et Lim_F2 aussi. Nat_s, Grt_m et Grt_K ont en outre un camp `¬G`.
3. **L3** : la liste des énoncés vrais à vide quand aucun être nécessaire n'est quelqu'un oubliait Mm_c. En outre, mon script, non `attentes.md`, attendait à tort que le refus de SG_P donne `¬G` seul.
4. **M4** : j'attendais tous les mutants tués au premier passage. Le compte affiché était 196 sur 196, mais la base était rouge : quatre n'étaient « tués » que par cet échec. Vrai compte : **192 sur 196**. Puis 194 sur 196 sur base verte ; puis, deux contrôles ajoutés et dix mutants de plus, **206 sur 206**.

Contrôles écrits après le premier lancement, à lire à part : les six « APRES » et les routes sœurs de Nat_s, PMM_c, Grt_K, Grt_m et des deux « si `¬G` » ; les deux petits scripts qui extraient les contre-modèles et résument les camps.

## Corrections demandées

1. D-6 et tableau 3.2 : écrire « tout être nécessaire est bon dans `r` » (ou « H4_V partout ») à la place de « H4_V », dans la route de Pont_BV et dans S1.
2. D-10 et M8-4 : retirer « Req_K en rend moins » et « plus fréquent que Req_K ». Écrire : Req et Req_K ne se comparent pas ; seule Req_m se compare aux deux.
3. D64, « Exclut » : corriger la clause que le modèle de Mo-2 contredit.
4. T98, T99, T100 : dire que, sous S, T, E, les ponts portent sur l'existence de la victime, et inscrire la route sur l'état à côté.
5. T97 (b) : compléter la liste des énoncés faux par celle de D-3, Prn comprise.
6. Lim_Ve : remplacer le camp « nécessitarisme impersonnel » par « un être nécessaire personnel, avec `G`, Exm, VM ».
7. KM_P : ajouter le camp `¬G`, avec K_dep, H3_C et Exm. Nat_s et Grt_K : ajouter le camp `G`, avec SG. Exch : ajouter un camp `¬G`.
8. Bvm : inscrire sa sœur. Imm_F et Kall_P : remplacer « à demander » par « exclue par la forme ».
9. Nat_s, PMM_c, Grt_K : inscrire les sœurs formelles avec le texte ci-dessus.
10. À côté d'Irr_sans et de Grt_sans : dire que, avec SG_T ou SG, elles donnent `G` sans constat.
11. `Laisse` (D-8) : retirer `G` et Exm des prémisses du corollaire, ou dire qu'elles n'y servent qu'à éviter le cas vide.

## Ce qui n'est pas contrôlé

- Tout ce qui dépasse la borne ; les modèles infinis ; les choix successifs. Les implications et les refus simples n'ont pas été repris à 4 ou 5 choses, les routes et les camps, si.
- Lj_n, Lj_t, M8-7 (b), Simp_a, Simp_p, `Peut_◇`, Imm_T, H4_A : pas de signature écrite, ou non inscrits.
- Les camps à quatre énoncés antérieurs ou plus, hors des routes écrites. Un « aucun camp » ne vaut que pour la liste et la borne dites.
- L22 en général : argument à la main seulement, non passé au script.
- La plausibilité des prémisses, les motifs, les coûts, et si une lecture française est la bonne.
- Trois lectures de travail sont les miennes : « quelqu'un » veut dire connaît, choisit ou vise dans une situation au moins (D33) ; « quiconque », dans Pem et Bvm, porte sur les choses de `r` ; Nmq porte sur les maux de `r`.
