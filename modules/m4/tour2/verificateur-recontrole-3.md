---
title: "Question de Dieu : M4, contrôle des moitiés des limites et du registre (vérificateur)"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, tout-et-partie, verification]
status: draft
updated: 2026-12-24
---

# M4, contrôle des moitiés des limites et du registre

Objet : la scission de Lim_K1, Lim_C1 et Lim_F1 et le report de E-1 à E-6, F-1, F-2 (commit 9a03ad5), l'inscription de M4 au registre et au lexique (714fe50), lus à a507d39. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. « Mécanique » renvoie à la section « M4, moitiés des limites » des [annexes](../../../annexes/verifications.md). Le nombre entre parenthèses est l'effectif : les modèles où l'antécédent est vrai.

Résultat.

- **Les douze pas allégés sont VALIDES avec les seules moitiés nommées, et chaque moitié nommée est nécessaire.** Aucune n'est superflue, aucune ne manque. La mention « la preuve par retrait est à refaire » se lève.
- **Lim_C1c avec `¬`Cdep, Lim_F1c avec `¬`Fdep, vers `G` : VALIDES.** Le formalisateur a raison contre le tableau du synthétiseur. « À recontrôler » se lève.
- **Camps des six moitiés : confirmés.** Pour Lim_K1o, une route vers `G` existe, contre « aucune route trouvée » ; elle ne lui donne pas de camp au sens (r).
- **E-1 à E-6, F-1, F-2 : CONFORMES, toutes.**
- **Registre et lexique : rien n'y est dit admis, aucun statut n'est faux.** Un énoncé y est trop large (T47). Les deux ajouts sont justifiés ; la mention E1 manque, elle, à la note.

## 1. Preuve par retrait des moitiés

Chaque énoncé est lu tel qu'il est écrit dans les [résultats](../resultats.md). « Retrait » : un contre-modèle apparaît quand on ôte la moitié. Partout où une moitié « est cause » est nommée, il apparaît aussi si l'on met la moitié « existe » à sa place.

| Pas | Moitiés nommées | Verdict | Contre-modèle au retrait |
|---|---|---|---|
| L16 (c), second sens ; T59, dernière phrase | Lim_K1e, Lim_C1e, Lim_F1e, dans l'ordre | VALIDE (4076 pour `Q` quelconque ; 5504 pour chacune) | modèle 2, `Connaît(u, u)`, `u` hors de tout domaine ; de même `Choisit`, `Vise` |
| T47, première phrase | Lim_C1c, Lim_C2 | VALIDE (121177) | sans Lim_C1c, modèle 1, `Choisit(a, a)` ; sans Lim_C2, `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout |
| T52 (c) | Lim_C1c et Lim_C2 (C, KC) ; Lim_F1c (F) ; Lim_C1c et Lim_F1c (KV) | VALIDE, dans les deux sens (16435 modèles du socle ; KV 810) | les mêmes, et modèle 1, `Vise(a, a, a)`. Joindre les autres moitiés ne change rien au résultat |
| T53 (c) | Lim_F1c | VALIDE (212) ; « Prov entraîne Pr_c » (64738), dans `r` (74643) | `{a} / ∅`, `Vise(a, a, a)` dans `r` |
| T53 (e) | Lim_F1c | VALIDE (1396) | le même |
| T53 (f) | Lim_K1e, Lim_C1e, Lim_F1e | VALIDE (20850 pour chacune) | modèle 2, `u` absent, comme en L16 (c) |
| T54 (c), (g) | Lim_C1c, Lim_C2 | VALIDE (879 ; 95) | ceux de T47 |
| T54 (h) | Lim_C1c (C, KC), Lim_F1c (F), les deux (KV) | VALIDE (735 ; 735 ; 11760) | modèle 1, `a` hors du temps, avec `Choisit(a, a)`, `Vise(a, a, a)` ; pour KV, `Connaît(a, a)` de plus |
| T55 (f) | les mêmes | VALIDE (4845 ; 4845 ; 130768) | les mêmes |
| T55 (g), (i) | Lim_C1c, Lim_C2 | VALIDE (244 ; 113154) | ceux de T47 |
| T55 (h) | Lim_C1c, Lim_C2 | VALIDE (2620) | les mêmes, le choix exercé partout |
| T56, et R11 dont elle dépend | Lim_C1c, Lim_C2 | VALIDE (54 ; R11 1388) | les mêmes |

T54, équivalences : Kdep, Cdep, Fdep avec Lim_K1e, Lim_C1e, Lim_F1e, VALIDES (5504 chacune). K reste hors d'atteinte de T54 (h) et T55 (f), comme écrit, même avec Lim_K1e.

**Une réserve sur les mots, non sur la preuve.** T47 dit « Pers_C entraîne « cause variable » », et Pers_C suppose que celui qui choisit existe (D32). « Qui choisit est cause variable », sans plus, est plus fort et INVALIDE avec Lim_C1c et Lim_C2 seules : `∅ / {a}`, `u → a` et `Choisit(u, a)` dans `s2`, `u` hors de tout domaine. Il redevient valide si Lim_C1e est jointe (90243). La note est juste ; le registre écrit la forme trop large (partie 4).

**Entraînements.** Sous Pc, Lim_C1c donne Lim_C1e (1872) et Lim_F1c donne Lim_F1e (14400) : VALIDE. Sans Pc, non : `{c} / {c}`, `u → c` dans `r`, `u` absent. La moitié « existe » ne donne jamais l'autre, même sous Pc ; Lim_K1e et Lim_K1o sont indépendantes, même sous Pc. Conforme aux [hypothèses](../hypotheses.md).

## 2. Camps des moitiés

**Les deux routes à recontrôler.** `¬`Cdep, Lim_C1c, Pr_c et Pc partout, Pn_i donnent GP_C et `G` (2232). `¬`Fdep, Lim_F1c et les mêmes donnent GP_F et `G` (1536). VALIDES. Preuve : qui choisit est cause ; par Pc, il existe dans la situation où il cause ; on est ramené à Lim_C1e, puis à L16 (c). Les cinq prémisses sont nécessaires, en deux choses. Modèle commun : 𝔑 avec `Choisit(g, c)`, ou `Vise(g, c, c)`. Le tableau du synthétiseur, qui ne donnait que `¬G` à Lim_C1c, est donc incomplet.

| Moitié | Clause 2, route | Clause 3, modèle commun | Clause 4, aucune superflue | Camp, à part avant le 2026-12-24 |
|---|---|---|---|---|
| Lim_K1e | `¬`Kdep, Pr_c, Pc, Pn_i | modèle 1, `Connaît(a, a)` | oui | `G` |
| Lim_C1e | `¬`Cdep, les mêmes | 𝔑, `Choisit(g, c)` | oui | `G` |
| Lim_F1e | `¬`Fdep, les mêmes | 𝔑, `Vise(g, c, c)` | oui | `G` |
| Lim_C1c | `G` : `¬`Cdep, les mêmes. `¬G` : T55 (f) à (i) | 𝔑, `Choisit(g, c)` ; ceux de T55 | oui | `G` et `¬G` |
| Lim_F1c | `G` : T53 (e), ou `¬`Fdep, les mêmes. `¬G` : T55 (f) | 𝔑, `Vise(g, c, c)` ; ceux de T55 | oui | `G` et `¬G` |
| Lim_K1o | `G` : ci-dessous | modèle 1, `Connaît(a, a)` | **non**, sous E1 | aucun |

Pc et Pr_c se lisent dans toute situation. E1 est du fond au sens (r) : chaque retrait vers `G` a donc été refait avec E1 vraie. Il réussit pour toutes les moitiés, Lim_K1o exceptée. Exemple, sans Lim_K1e : `{a, b} / ∅`, `a` et `b` causes l'un de l'autre dans `r`, `Connaît(a, a)` dans `s2`, où `a` n'est pas.

**Lim_K1o : une route, pas de camp.** `¬`Kdep, Lim_K1o, Pr_c et Pc partout, (b), choix successifs, Pn_i donnent `G` : dans la situation où l'on connaît, ce qui est connu existe, et la suite de L7 part de lui. VALIDE (20850 ; dernier pas à trois choses, 165). Les sept prémisses y sont toutes nécessaires tant que E1 n'est pas supposée ((b), à trois choses, les choix à la main). Mais E1 suffit au même départ : Pr_c, Pc, (b), choix et Pn_i donnent alors `G` sans `¬`Kdep ni Lim_K1o (L7). E1 étant du fond, les deux sont superflues, et la clause 4 échoue. « Aucun camp trouvé » est donc exact ; « aucune route trouvée » ne l'est pas.

**Même cas hors des six : Lim_P1.** `¬`TP, ou `¬`PdT, dans `r`, avec Lim_P1 et les mêmes prémisses, donnent `G` (14340 chacune) : un tout qui a une partie existe. Superflue sous E1, pour la même raison. Aucun camp.

**Routes de plus vers `¬G`, sans effet sur les camps.** Chx (ou Ag), Lim_C1c, Lim_C2, Pn_i, Cnst et H2_d (1033) ; Chx (ou Ag), Lim_C1c, Lim_C2, Cnst_i et H2_s (144, sans Pn_i). Elles ne font que donner le contingent de T51 (c) ou (d) par R11.

**Recherche au-delà des tables.** Toutes les routes minimales d'au plus sept énoncés, tirés d'un vivier de 22 à 26, ont été énumérées à deux choses et deux situations, puis gardées si elles tiennent à trois situations : 104. Aucune ne mène Lim_K1e, Lim_C1e, Lim_F1e ou Lim_K1o à `¬G`. Le vivier n'a ni Nht, ni Préc_f, ni aucun énoncé daté ; plusieurs des 104 ne valent qu'à deux choses. La liste montre une absence, elle n'établit aucune route.

**Clause 1, à la main.** Au commit 693514f, D29 à D31 portent chacune une « limite 1 » entière, inscrite avec son refus ; aucune moitié n'y figure. Kdep y est, avec son refus ; Cdep et Fdep n'y sont pas. Le camp de chaque moitié est donc « à part » avant le 2026-12-24, comme le disent les tables, le registre et le lexique. Les routes par `¬`Cdep et `¬`Fdep le seraient de toute façon à 693514f, limites entières comprises.

## 3. Report de E-1 à E-6, F-1, F-2

Les passages demandés sont cherchés mot pour mot, ceux à retirer sont cherchés et absents ; le même contrôle échoue sur le commit d'avant 9a03ad5. Le voisinage est relu à la main.

| Correction | Verdict | Note |
|---|---|---|
| E-1, E-2 | CONFORME | D35 et le refus de Lim_P2 vont ensemble |
| E-3, E-5, E-6 | CONFORME | |
| E-4 | CONFORME | les deux lignes de la table B, et « À cette date » au bilan |
| F-1 | CONFORME | lien écrit sans accents graves |
| F-2 | CONFORME | six lignes portent « à part » |

## 4. Registre et lexique

Contrôle : aucune entrée M4 ne dit « admis » ; L14 à L16 et T46 à T59 sont toutes au registre, comme les six moitiés et H2_u aux deux tables. Les statuts sont relus un à un contre la note. D28 à D37 : « proposée, retenue à titre provisoire ». Hypothèses : « hypothèse ». Résultats : mêmes hypothèses, mêmes clauses.

| Point | Verdict |
|---|---|
| Statuts M4 du registre et du lexique | CONFORMES, sous les trois lignes suivantes |
| T47 au registre, « qui choisit est cause variable » | ÉCART À CORRIGER : plus fort que la note, et invalide ainsi (partie 1). G-1 |
| T51 (f), T53 (e), T54, « établi avec observation (E1) » | JUSTIFIÉ : la règle en tête du registre dit tout résultat établi sans observation, sauf mention. C'est la note qui est incomplète. G-2. À T54, « alors » laisse croire que les équivalences sont visées aussi. G-3 |
| Lim_K1o, Lim_P1, Lim_P3, « aucune route trouvée » | ÉCART SANS EFFET sur les camps ; phrase inexacte pour les deux premières. G-4 |
| H2_u au registre | JUSTIFIÉ : hypothèse employée par T49 (h), avec son refus dans les [hypothèses de M2](../../m2/hypotheses.md) sous le nom « Lecture universelle de « il » » ; le bilan de M2 demandait cette ligne. Énoncé, camp et mentions exacts |
| Lim_C1c, Lim_F1c, « à recontrôler » | se lève. G-5 |

**Manques de M3 au registre, confirmés.** T44 s'y arrête à n12 et T45 à cinq groupes ; n13, n14 et T45 (f), DÉMONTRÉS SOUS HYPOTHÈSES dans les [résultats de M3](../../m3/resultats.md) (ajouts de M4, 2026-12-23), n'y sont pas. HT0, Nht, Cnt_i, le bon ordre et le lexique ont la même lacune. Texte en G-6.

## 5. Corrections demandées, au mot près

- **G-1.** Registre, T47. Énoncé : remplacer « qui choisit est cause variable, non l'inverse » par « ce qui est Pers_C est cause variable, non l'inverse ». Statut : remplacer « « qui choisit est cause variable » : DÉMONTRÉ » par « « ce qui est Pers_C est cause variable » : DÉMONTRÉ ». `hypotheses.md`, refus de Lim_C1c : remplacer « « qui choisit est cause variable » (T47) » par « « Pers_C entraîne cause variable » (T47) ».
- **G-2.** `resultats.md`, statuts. T51 : remplacer « (f), (g), SOUS la clause M4-2 (a) de plus. » par « (f), (g), SOUS la clause M4-2 (a) de plus ; (f), établi avec observation (E1). » T53 : remplacer « « ligne 13 et HTr ». Niveau : RC. » par « « ligne 13 et HTr » ; (e), établi avec observation (E1). Niveau : RC. » T54 : remplacer « qui passent par L16 (c). Niveau : RC. » par « qui passent par L16 (c) ; établi avec observation là où E1 figure. Niveau : RC. »
- **G-3.** Registre, T54 : remplacer « , alors établi avec observation (E1) » par « ; établi avec observation là où E1 figure ».
- **G-4.** Lim_K1o. Registre : remplacer « aucune route trouvée, sous la clause M4-2 (a) » par « aucun camp trouvé, sous la clause M4-2 (a) ; avec `¬`Kdep et les prémisses de L7, elle mène à G, mais y est superflue dès que E1 est tenue ». `hypotheses.md`, table B : remplacer « aucune route trouvée, sous la clause M4-2 (a) » par « aucun camp trouvé, sous la clause M4-2 (a) » ; refus de Lim_K1o : remplacer « Aucun camp trouvé. » par « Aucun camp trouvé : avec `¬`Kdep, Pr_c et Pc partout, (b), choix successifs et Pn_i, elle mène à `G`, mais E1, qui est du fond, l'y rend superflue. » Registre, ligne Lim_P1 à Lim_P3 : remplacer « aucune route trouvée pour les deux autres » par « aucun camp trouvé pour les deux autres ». Le lexique, « aucun camp trouvé », ne bouge pas.
- **G-5.** Levées. Registre, Lim_C1c : « T53 (f), à recontrôler) » devient « T53 (f)) » ; Lim_F1c : « T53 (f), à recontrôler ; » devient « T53 (f) ; ». `hypotheses.md`, avant la table A : remplacer « et contrôlée en partie seulement ([résultats](resultats.md), « Contrôle mécanique ») ; la preuve par retrait est à refaire. » par « et contrôlée par retrait ([troisième recontrôle](tour2/verificateur-recontrole-3.md), partie 1). » ; table B, ligne Lim_C1c, Lim_F1c : « MÉC à deux choses » devient « MÉC ». `resultats.md`, « Contrôle mécanique », puce des moitiés : remplacer « La preuve par retrait est à refaire par le vérificateur. » par « Tous éprouvés depuis, retrait compris ([troisième recontrôle](tour2/verificateur-recontrole-3.md), partie 1). » `bilan.md`, « Reste à contrôler » : retirer la puce de la scission ; en tête : remplacer « Ce dernier report n'est pas recontrôlé. » par « Ce dernier report est recontrôlé ([troisième recontrôle](tour2/verificateur-recontrole-3.md)). » ; `index.md` du module : même remplacement pour « ce report n'est pas recontrôlé ». `methode/decisions-provisoires.md`, M4-10 : remplacer « et la preuve par retrait des moitiés reste à recontrôler » par « et la preuve par retrait des moitiés est faite (troisième recontrôle) ».
- **G-6.** M3 au registre et au lexique.
  - Registre, T44, énoncé : remplacer « n1 à n12 vers ¬G » par « n1 à n14 vers ¬G (n13 : HT0 et Nht ; n14 : HT0, Cnt_1 et le bon ordre des instants ; ajouts de M4, 2026-12-23) ».
  - Registre, T45, énoncé : remplacer « cinq groupes de prémisses qu'aucun modèle daté du socle ne rend vraies ensemble » par « six groupes de prémisses qu'aucun modèle daté du socle ne rend vraies ensemble ; le sixième, (f) : HT0, Préc, MC_p, Cnt_1, Pr_c et Pc (ajout de M4, 2026-12-23) ».
  - Registre, HT0 : « n7, n9 et n12 » devient « n7, n9, n12, n13 et n14 ». Nht : après « T41 (b) », ajouter « ; avec HT0, n13 ». Cnt_i : « n3, n5, n6 ou n12 » devient « n3, n5, n6, n12 ou n14 ». Bon ordre : après « (n7) », ajouter « ou avec HT0 et Cnt_1 (n14) ».
  - Lexique, ligne de T44 : « `n1` à `n12` » devient « `n1` à `n14` ».
- **G-7.** Hors tâche, vus en passant. `bilan.md` (« Elle finit par sept questions ») et `index.md` du module (« sept questions pour l'utilisateur ») : écrire « huit », comme aux [décisions provisoires](../../../methode/decisions-provisoires.md). `bilan.md`, « Reports » : retirer « M4-8 et M4-10 aux décisions provisoires, où la scission n'est pas écrite », fait au commit a507d39.

G-1 est la seule qui corrige un énoncé invalide. G-2 à G-7 complètent ou lèvent des mentions. Aucune route ne tombe.

## 6. Ce qui n'est pas contrôlé

- Au-delà des classes finies : au plus trois choses et deux situations, ou deux choses et trois situations. « Aucun contre-modèle » n'est pas une preuve ; la validité repose sur les preuves écrites.
- Les choix successifs, en T53 (c), (e) et dans la route de Lim_K1o : à la main.
- KC : éprouvée par « `x` choisit ce qu'il connaît », une sous-relation de `Choisit`, non par une extension de `Connaît` à part.
- L'absence de camp de Lim_K1e, Lim_C1e, Lim_F1e et Lim_K1o vers `¬G` avec des prémisses datées : non cherchée.
- La clause 1, le type de chaque coût (métaphysique ou épistémique) donné par le formalisateur, et la fidélité des statuts recopiés au lexique : relus à la main, le type des coûts non jugé.
