---
title: "Question de Dieu : M8, second tour, vérificateur formel, recontrôle"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, mal, souffrance, verification]
status: draft
updated: 2026-12-24
---

# M8, recontrôle après corrections

Objet : ce que le formalisateur a écrit en appliquant C-1 à C-41 (commit bd15f1f). Je contrôle la validité, jamais la solidité, et je ne conclus ni sur `G` ni sur `¬G`. Une route VALIDE est une dérivation correcte ; cela n'accrédite aucune de ses prémisses. Trois verdicts : VALIDE ; NON VALIDE, avec un contre-modèle écrit ; NON CONTRÔLÉ. « Mécanique » : contrôlé par `check_m8_rc.py`, section « M8, recontrôle » des [annexes](../../../annexes/verifications.md). **Borne** : trois choses nommables au plus, une hors de tout domaine, trois situations au plus. Les contre-modèles sont exacts ; un VALIDE mécanique dit seulement qu'aucun contre-modèle n'existe dans cette borne. Les 17 routes et les 74 lignes de camp de ce recontrôle sont reprises à 4 choses et 2 ou 3 situations, et à 5 choses et 2 situations.

## Résultat

1. Dernier lancement : code 0, 743 contrôles, 0 échec. Mutants : 99 tués sur 99 ; au premier passage, 93 sur 97.
2. Les routes ajoutées et rejouées ici sont **VALIDES**, chaque prémisse servant, sauf une : **la sœur de S1, telle qu'elle est encodée**, ne donne pas `G` (R-1).
3. **Neuf corrections bloquantes** (R-1 à R-9), **seize mineures** (R-10 à R-25). Aucune ne fait tomber une route vers `¬G`. Une route vers `G` tombe telle qu'écrite et se répare en un mot (R-1).
4. La colonne « toutes vraies » a **quatre cases fausses**, toutes dans le même sens (R-2). La case Pier est « non » (R-6).
5. Les faits « à la main » de l'arbitrage sont exacts pour M8-1, M8-5 et M8-6. M8-8 est exact, sauf que « (b) seule : `¬G` » n'est vrai que de S2 (R-8). M8-7 (b) omet une prémisse (R-9).
6. La variante `g → e` du modèle à quatre choses est conforme : la valeur de 𝔑★ sur 117 énoncés antérieurs.
7. Mon chiffre « 52 hypothèses », repris par le module, était faux : 56 énoncés contrôlés, 48 noms (R-17).

## 1. Attentes fixées avant de lancer

`attentes.md`, écrit avant tout lancement de ce recontrôle, sha256 `973f3b9f…f2d8ad68`, non modifié depuis. **Trois attentes démenties** :

| Attente | Ce que le script trouve | Ce que j'en ai fait |
|---|---|---|
| B9 : S1 et S2 sont valides sous M8-8 (b) | S2 oui ; S1 seulement si KM (a) reste, ou si Eff est lue elle aussi avec `SaitMal` | R-8 |
| B14 : chaque ligne de camp est valide avec ses compagnes | Lim_F2 avec Cnst ne donne pas `¬G` ; il faut Cnst_i | j'avais lu Cnst sous « causes constantes », que mon tour 2 écrivait sans nom : R-12 |
| B18 : un ou deux mutants survivants au premier passage | quatre | deux contrôles manquants, un indice faux, un mutant sans effet : corrigés |

**Mes fautes de script**, distinctes : au premier lancement, l'étoile de 𝔑★ était comptée comme emoji. **Contrôles ajoutés après lancement**, qui ne valent pas comme attentes tenues : la cohérence de 13 énoncés et de leur refus ; Lim_F2 avec Cnst ; T98 sous M8-8 (b) ; M8-7 (b) avec Savc ; les deux modèles de l'impersonnel (R-21) ; dix lignes de camp tirées de la recherche ; deux modèles pour tuer des mutants.

## 2. Lancements

Tous depuis le dossier de travail, jamais depuis la racine du dépôt.

| N° | Lancement | Code | Résultat |
|---|---|---|---|
| 1 | `check_m8.py` (premier tour, copie inchangée) | 0 | 516 contrôles, 0 échec |
| 2 | `check_m8_t2.py` (tour 2, copie inchangée) | 0 | 1009 contrôles, 0 échec |
| 3 | `check_m8_rc.py`, version 1 | **1** | 646 contrôles, **2 échecs** : Lim_F2 avec Cnst ; l'étoile de 𝔑★ |
| 4 | version 1, `--camps 0/8` à `7/8` (huit lancements) | 0 (huit fois) | camps, au plus trois énoncés antérieurs |
| 5 | version 2 | 0 | 673 contrôles, 0 échec |
| 6 | version 2, `--all-mutants`, premier passage | **1** | 93 tués sur 97 ; survivants : `Mot_partout`, `CnoC_dans_r`, `var:e cause par d`, `texte:table` |
| 7 | version 3 | 0 | 675 contrôles, 0 échec |
| 8 | version 3, `--all-mutants` | 0 | 97 tués sur 97 |
| 9 | version 3, `--large` | **1** | 590 énoncés, 18 tombent |
| 10 | version 4 (finale) | 0 | **743 contrôles, 0 échec** |
| 11 | version 4, `--all-mutants` | 0 | **99 tués sur 99** |
| 12 | version 4, `--large` | **1** | 600 énoncés, 18 tombent : aucune route, aucune ligne de la table ; 18 lignes de la recherche n° 4, artefacts de la borne, non employées ici |
| 13 | version 4, `-v` | 0 | sortie détaillée |

Une commande `ps`, sans rapport avec les contrôles, a été refusée par le bac à sable ; je ne l'ai pas contournée.

## 3. Relevés

### Bloquants avant clôture

**R-1. La sœur de S1 ne donne pas `G` telle qu'encodée. NON VALIDE.** `premisses.md`, l. 79 ; `hypotheses.md`, l. 116 ; `resultats.md`, l. 225 ; `bilan.md`, l. 80. Bcm y est écrite avec `SaitMal`, Bvm (l. 78) avec `Connaît`. Contre-modèle : `{a, c} / ∅`, `Bon(a)`, `Mauvais(c)`, `SaitMal(a, c)`, `Connaît` et `Veut` vides : Bcm, Bvm et Vm_sans sont vraies, `G` est fausse. Avec `Connaît` partout, ou `SaitMal` partout : VALIDE, trois prémisses nécessaires. Le débat (C-9) lit Bcm avec `Connaît`.
- `premisses.md`, l. 79 : `∃x∃y (Bon x ∧ Mauvais y ∧ Connaît(x,y))`, sans « `SaitMal` non admis ». Ajouter : « sous M8-8 (b), Bcm et Bvm se lisent toutes deux avec `SaitMal` ».
- `hypotheses.md`, l. 116 : « Une chose bonne connaît une chose mauvaise. », et retirer « emploie `SaitMal`, terme non admis ».

Profite à `G`.

**R-2. Colonne « toutes vraies » : quatre cases fausses.** `resultats.md`, l. 226, 229, 230 et 232. Le texte dit « non » pour la sœur, le calcul dit « oui » : sous `G`, chaque « si `¬G`... » est vrai à vide, et il ne reste rien d'autre hors constat. Écrire « oui ; oui » (T99), « non ; oui » (T101), « non ; oui » (PMM_c), « oui ; oui pour les trois » (T102 (a)). Les 34 autres valeurs de cette colonne sont justes ; retirer le « NON CONTRÔLÉ » de la l. 219. Profite à `¬G` : la sœur perdait à tort sa ressemblance avec la route.

**R-3. Camps de Lib_s et de Bpg_K faux.** `hypotheses.md`, l. 135 et 138. « Si `¬G`, Lib_s » est la compagne de Nat_s, non de Lib_s : Lib_s et Nat_s se contredisent, et Lib_s avec « si `¬G`, Lib_s » ne donne pas `G`. De même pour Bpg_K. Écrire :
- Lib_s : « **les deux** ; `G`, avec Exm et Nch, ou Exm, Prov et Aut_n ; `¬G`, avec Exm, Cnst et H2_d » ;
- Bpg_K : « **les deux** ; `G`, avec Exm et Sans_V, ou avec « si `¬G`, Grt_K » ; `¬G`, avec Exm et Avec_V ».

Profite aux deux camps.

**R-4. Pem bornée : la sœur tombe aussi.** `hypotheses.md`, l. 169. « Bornée aux contingents, S2 tombe et la sœur tient » est faux pour la sœur : ce qui est inévitable et causé n'est ni nécessaire ni contingent. Contre-modèle, `¬G` : `{a, w, c} / {b, w}`, `a → w` dans `r`, `b → w` dans `s2`, `Mauvais(c)`, `Connaît(w, c)`, `Peut(w, c)`, `DoitE` vide. Écrire : « Si Pem est bornée à ce qui n'est pas nécessaire, S2 tombe et la sœur tient ; bornée aux êtres nécessaires, S2 tient et la sœur tombe ; bornée aux contingents, les deux tombent », et retirer « (à la main) ». Profite à `¬G`.

**R-5. Sm : deux camps contraires dans le même fichier.** `hypotheses.md`, l. 32 « **les deux** » ; l. 204 « n'en a aucun trouvé ». Exs, Sm, SG donnent `G` ; Exs, Sm, KM, PM, VM, Eff donnent `¬G` ; chaque prémisse sert. L. 204 : « **les deux** | `G` : Exs et SG ; `¬G` : Exs et les quatre ponts ». Garder la phrase sur M8-2, option (c). Profite aux deux.

**R-6. Pier n'est pas à `G` ce qu'Om_U est à `¬G`.** `resultats.md`, l. 152 et 237 ; `bilan.md`, l. 86. Om_U équivaut à `¬G`. Pier entraîne `G` et n'en est pas entraînée : 𝔑, `Peut(g, c)`. Écrire « Pier entraîne `G`, sans l'équivaloir ; Om_U équivaut à `¬G` ». L. 237, dernière colonne : « oui ; non ». Profite à `G` : Pier dit plus que `G`, elle n'en est pas la redite.

**R-7. Deux refus inexacts.**
- VM_P, `hypotheses.md`, l. 122 : « quelqu'un peut être indifférent ou mauvais » n'est pas la négation, ne donne pas `G`, et garde le mot que D-24 retire. Écrire : « un être nécessaire est quelqu'un, et ne veut pas qu'une chose mauvaise de `r` n'existe pas ; `G` seul ».
- Rpn, l. 76 : « un contingent répare un tort » est trop fort ; un être inévitable et causé peut réparer. Écrire : « une chose qui n'est pas nécessaire répare un tort ».

Le premier profite à `G`, en cessant de charger tout « quelqu'un » ; le second ne sert aucun camp que je voie.

**R-8. M8-8 : « (b) seule : `¬G` » n'est vrai que de S2.** `bilan.md`, l. 105 ; `hypotheses.md`, l. 171. Si KM (b) remplace KM (a), Eff reste écrite avec `Connaît` : T98 et S1 ne sont plus valides. Elles le redeviennent si Eff se lit avec `SaitMal`, ou si KM (a) reste. S2 n'emploie pas Eff et reste valide. Le reste de la ligne est exact, à condition de dire que Bvm et Pem y sont lues avec `SaitMal` : avec `Connaît`, S1 est valide sous (a). Écrire : « (b) seule : `¬G`, par S2 ; par T98 et S1 si Eff se lit aussi avec `SaitMal` ». L'arbitrage porte la même phrase ; je ne le modifie pas. Profite à `G`.

**R-9. M8-7 (b) : une prémisse manque.** `bilan.md`, l. 104. « `¬G`, avec Mc, pour qui nie tout devoir » : Mc, nulle faute, et même Savc ne donnent pas `¬G`. Il faut « un contingent connaît quelque chose et ne connaît aucun être nécessaire » ; alors `¬G`, trois prémisses nécessaires. Sans faute possible, cet énoncé équivaut à Ign. Écrire : « `¬G`, avec Mc et un contingent qui connaît quelque chose sans connaître un être nécessaire, pour qui nie tout devoir », et retirer « (à la main) ». Que nier tout devoir donne « nulle faute » est la définition de l'option (b), non un contrôle. Profite à `G`.

### Mineurs

**R-10. T97 (b), liste incomplète.** `resultats.md`, l. 37. « Si elles sont inscrites » est dépassé : elles le sont. Sont fausses aussi dans 𝔑★, parmi les ponts et attributs inscrits : Bvm_p, VM_P, Vl_s, Vg_K, Vg_m, Imm_F, et la sœur de motif « viser » ; parmi les constats, Exch, Exj, Exlo, PMM_c ; parmi les énoncés en attente, Pem, Mc_c, Dme, et les ponts KM_e, PM_e, VM_e sous S et T. Profite à `¬G` : la réserve est plus large.

**R-11. T101, « À qui tient `¬G` ».** `resultats.md`, l. 105. Sous `¬G`, H3_C est vraie à vide, et Mm aussi ; ce qui reste à tenir est PMM et Lim_C1c. Écrire : « tenir PMM et Lim_C1c n'est pas requis pour sa thèse ; H3_C et Mm y sont vraies à vide ; ... ». Profite à `¬G`.

**R-12. Lim_F2, compagne non nommée.** `hypotheses.md`, l. 154. « Causes constantes requises » se lit Cnst, qui ne suffit pas ; c'est Cnst_i (M4). Écrire « `¬G` aussi, avec Lim_F1c, H3_F et Cnst_i ». L'imprécision vient de mon tour 2. Profite à `G`.

**R-13. T107 (c) et (d).** `resultats.md`, l. 186. Le modèle de Th-12 ne dit ni bien, ni mal, ni causes ; par la convention de la l. 22 ils sont vides, et Cm y est fausse. Écrire : « `{g, d, c} / {g}`, `g → d`, `g → c`, `Vise(g, c, d)`, `Vise(g, d, d)`, `Bon(g)`, `Bon(d)`, `Mauvais(c)` ». En (d), « Le même modèle » désigne depuis lors deux modèles : écrire « 𝔑, `Vise(g, c, g)`, `Bon(g)`, `Mauvais(c)` ». Les quatre cas de (d) sont exacts. Profite à `G`.

**R-14. T106 n'a pas de ligne « Coûte à ».** `resultats.md`, l. 180, alors que C-29 vise tout le module. À écrire par le formalisateur ; vrai par la forme : qui tient `G` nie Bn, Lo ou Mér ; sous `¬G`, Bn et Lo sont vraies à vide.

**R-15. Paragraphes en désaccord avec la table des camps.** `hypotheses.md`. Savc, l. 42 : « `G`, avec Nk » ; la table dit « les deux » (`¬G` avec Cnst et H2_d). Prn, l. 64 : « aucun trouvé par Prn seule » ; la table dit « les deux ». La table est juste. PMM, l. 72 : « `¬G` seule : aucun camp. » n'est pas une phrase lisible ; écrire « PMM seule : aucun camp trouvé. » Profite aux deux.

**R-16. Table des camps, lignes manquantes.** `hypotheses.md`, l. 178 à 219. C-26 demande tous les énoncés inscrits. Manquent : SG_T (`G`, Exl), SG_E, Bcm et Vm_sans (`G`, avec Bvm), Bvm_p (`¬G`, S1), Cm, Exs, Exl, Rpa, Lib_s, Bpg_K, Grt et Bpg sous Req_m, Vg_m, Nmx, Nlo, Njo, et les sœurs de motif. Celles-ci ont **aussi un camp `¬G`** : « connaître », avec H2_d, un contingent, et K_dep ou non-H3_K ; « viser », avec H2_d, un contingent, et non-H3_F ou Aut_0. Leur refus donne `G` seul. L. 208 : pour VM_B, écrire « quelqu'un et bon dans `r` ». Profite surtout à `¬G`, par les sœurs de motif.

**R-17. « Chacune des 52 ».** `hypotheses.md`, l. 96. Mon chiffre du tour 2 était faux : ma liste a 56 énoncés, les quatre ponts sur l'état y comptant pour S, T et E ; cela fait 48 noms. Chacun a sa ligne ou son texte dans les tables. Écrire : « chacun des 56 énoncés contrôlés (48 noms, les quatre ponts sur l'état comptés sous S, T et E), et son refus, a un modèle... ». Ajoutés ici, avec leur refus : Bvm_p, Cm, Sm, Exs, les deux sœurs de motif, et les formes en `SaitMal` et bornées de R-1 et R-4. Restent NON CONTRÔLÉS : Lj_n, Lj_t. Aucun camp.

**R-18. D67, « les trois lignes ci-dessus ».** `definitions.md`, l. 165. La table en a quatre depuis l'ajout d'Imm_F. Écrire « donne Cnst, Imm_C et Imm_K ». Aucun camp.

**R-19. D64, où se fait la comparaison.** `definitions.md`, l. 111. M8-5 (a) est retenue « en disant si la comparaison se fait dans une situation ou de l'une à l'autre » ; « lu dans `s` » ne le dit pas. Ajouter : « Dans Grt, `Empo` se lit dans `r` ; dans PMM et Mm, `z` existe dans la situation où l'on lit `Empo`, et `y` peut n'exister que dans une autre. » Aucun camp.

**R-20. Encodages manquants ou à préciser.** `premisses.md`. Les deux sœurs de motif n'ont pas d'encodage (C-39 le demande) : pour tout `g` nécessaire, si `Cause(g, y)` dans `s` et non dans une `t`, alors `Connaît(g, y)` dans `s` (ou `∃z Vise(g, y, z)`). L. 77 : ajouter Grt, Bpg et Vg avec Req_m. L. 83 : dire si le `y` de Lim_Ve doit exister ; la route tient dans les deux cas. L. 86 : Mxr est la négation de PMM, donc lue dans une situation quelconque ; `hypotheses.md`, l. 144, écrire « Dans une situation, une chose existe sur laquelle... ». L. 71 : comparaison faite à la lecture, encodages identiques aux miens, sauf Bcm (R-1). Aucun camp.

**R-21. Bilan, ce que chaque cas donne à vivre.** `bilan.md`, l. 66.
- « Rien ne dit qu'il l'ait voulue empêchée » est dans la colonne « `G` suspendue ». L'arbitrage (D-24) l'écrit pour le vouloir non affirmé, ce qui suppose un être nécessaire. Dans cette colonne, écrire « ne pas savoir s'il existe un être nécessaire qui la veuille empêchée » ; la phrase sous la table garde l'autre cas.
- Dernière colonne mais une : « vient de cause en cause de quelque chose qui ne pouvait pas manquer » suppose H2_d ou H2_s (contre-modèle `{g, c} / {g}` sans cause) ; « aucun être nécessaire ne veut quoi que ce soit » suppose Lim_Ve (𝔑, `Veut(g, c)`, sans personne). Ajouter les deux conditions.

La première ne sert aucun camp que je voie ; la seconde profite à qui tient un être nécessaire impersonnel, en ne lui prêtant rien de plus.

**R-22. Bilan, trois objections.** `bilan.md`, l. 56 et 58. Souffrance contre l'impersonnel : les routes C-1 à C-4 ne le visent pas, mais T98 à T101 concluent contre **tout** être nécessaire, impersonnel compris, à qui accepte leurs ponts. À dire dans la case. Attributs : « T51 (c) frappe le nécessitarisme impersonnel à l'identique » : ajouter « sous Cnst et H2_d », comme la case voisine. La première phrase profite à `¬G`, la seconde au nécessitariste.

**R-23. Bilan, présentation.** L. 34, une ligne vide coupe la table des résultats : les deux dernières lignes en sortent. La table des points à trancher, comme `index.md` l. 50, omet D-24 et la question 4, que l'arbitrage tranche à titre provisoire. L. 130 : « Trois états », mais E-6 et E-15 (l. 153 et 154) portent un quatrième, « manque » : écrire « rappelé : non écrit ». Aucun camp.

**R-24. SG_S, colonne « Coût ».** `hypotheses.md`, l. 108. « Dire ce qui, sans être nécessaire, empêcherait de souffrir » est, chez le sceptique, un coût d'**accepter**. Écrire « accepter coûte : dire... ». Profite à `¬G`.

**R-25. Le lemme et son miroir.** `resultats.md`, l. 244 ; `hypotheses.md`, l. 221. Tout ce qui est listé est exact ; les listes ne sont pas complètes. Écrire « Exclus, notamment ». Manquent d'un côté : KM_P, PM_P, VM_P, VM_B, Vg_m, les ponts sur l'état, Nmq, Mc_c, Avec_E, les sœurs de motif ; de l'autre : SG_T, SG_E, Vm_sans. SG_P n'est pas du miroir. Profite aux deux.

## 4. Ce qui est conforme

**Routes, mécanique.** Valides, cohérentes avec E1, chaque prémisse servant, témoins exacts.

| Route | Verdict |
|---|---|
| Sur l'état sous S, T et E, et sœurs ; Pont_BV et pendant ; C-1 à C-4 ; Ne-2 ; S2, S3 et sœurs ; PM bornée avec Cm | VALIDES (scripts du tour 2, relancés) |
| S1 avec Bvm_p | VALIDE ; sœur avec « une chose bonne connaît un mal et peut l'empêcher », non avec Bcm seule |
| Cm, KM, Imm_K, Lim_K1o vers `¬G` | VALIDE ; retirer « (à la main) », `resultats.md`, l. 166 |
| Sœurs de motif, avec `G`, H2_d et un contingent | VALIDES |
| Conclusion bornée (Exm, Bvm) | VALIDE ; 𝔑 sans `Peut` est exact |
| Exm, VM, Lim_Ve, « aucun être nécessaire n'est quelqu'un » vers `¬G` | VALIDE |

**Textes.**

- **H4_V ne suffit pas à S1** : le contre-modèle `{b} / {b}` est exact. Elle ne suffit pas non plus à Pont_BV.
- **Corollaire `Laisse`** : VALIDE. Ses deux modèles miroirs sont exacts.
- **Quatre équivalences** : exactes, et celle de SG_S vaut aussi pour SG_T et SG_E.
- **Lemme et miroir** : la preuve écrite est correcte ; chaque énoncé listé a la propriété dite.
- **Lignes Symétrie** de D60, D66 et D67 : exactes aux modèles 1 et 2, Lim_F2 comprise ; Simp_a mise à part.
- **D64** : la clause « Exclut » est corrigée. Req_m entraîne Req et Req_K ; Req et Req_K ne se comparent pas (tour 2). Sous la lecture causale, T99 (c) avec `z` nécessaire est VALIDE, et le témoin `g → c → d` est exact.
- **Cnst** : aucun être nécessaire n'est alors cause directe d'un contingent ; Om_A et Om_C sont perdues dès qu'un contingent existe. Retirer « (à la main) ».
- **Table des camps** : toutes les lignes vers `G` ou `¬G` reprises ici sont exactes, sauf R-5 ; chaque énoncé y sert. C'est un contrôle de validité, non de complétude.
- **Variante `g → e`** (`resultats.md`, l. 41) : la valeur de 𝔑★ sur 117 énoncés antérieurs. Parmi 127 énoncés du débat, seuls KM_e et PM_e sous S changent, parce qu'on y pose « sait » et « peut » sur l'état ; VM_e reste fausse. Retirer le NON CONTRÔLÉ.
- **Forme** : les 41 liens des six fichiers résolvent ; ni tiret cadratin, ni emoji.

**Arbitrage, faits « main ».**

| Point | Verdict |
|---|---|
| M8-1 | exact. Exs et SG_S donnent `G` ; Exs et les quatre ponts sur l'état, `¬G` ; les six ensemble se contredisent ; Exs seule, aucun camp |
| M8-5 (b) | T101 reste VALIDE sous un ordre strict dans chaque situation, car on ajoute une prémisse. `{a, b} / {a, b} / ∅`, ordre inversé en `s2`, est exact. Si l'ordre est partout le même, aucun modèle fini dans la borne |
| M8-6 | exact. `G` a la même valeur dans toute situation d'un modèle ; toute mesure sur les situations lui donne 0 ou 1, et conditionner n'y change rien. Preuve par la forme, et 3000 structures |
| M8-7 (b) | exact, une prémisse omise : R-9 |
| M8-8 | 𝔑 avec `Mauvais(c)`, `Bon(g)`, `Connaît(g, c)`, `Peut(g, c)`, `SaitMal` et `Veut` vides rend vraies `G`, Exm, KM (a), PM, Eff, Nmq, et Pem et Bvm **lues avec `SaitMal`**. Sous (a), S1 et S2 ainsi lues tombent ; la sœur de S2 reste. Sous (b) : R-8 |

**Interprétations du formalisateur.** `Bvm_p` ne heurte aucun nom, mais son suffixe ressemble à celui de KM_P, PM_P et VM_P (« qui est quelqu'un ») : une phrase suffit pour les distinguer. C-35 est conforme au texte de l'arbitrage, sauf la case de R-21.

**Mes onze corrections du tour 2** : toutes reportées. La huitième (la sœur de Bvm) l'est avec l'écart de R-1 ; pour deux autres, l'imprécision était la mienne (R-12, R-17). V-1, V-2 et V-5 à V-14 : reportées, à la lecture.

**Reports C-1 à C-41, à la lecture.** Écarts : C-9 (R-1), C-13 (R-3), C-20 et C-39 (R-20), C-26 (R-16), C-27 (R-10), C-29 (R-11, R-14), C-35 (R-21), C-40 (R-23). Les autres : aucun écart relevé.

## 5. Asymétrie

R-1, R-6, R-8, R-9, R-12 et R-13 profitent à `G` ; R-2, R-4, R-10, R-11 et R-24 à `¬G` ; les autres aux deux, à l'impersonnel, ou à personne. R-2 vaut quatre cases dans le même sens : le module faisait paraître les sœurs vers `G` moins formelles qu'elles ne sont. R-1 va en sens inverse : la seule sœur de S1 ne tenait pas. Rien ici ne dit que `G`, ni que `¬G`.

## 6. NON CONTRÔLÉ

- Toute solidité : si une prémisse est vraie, plausible ou bien motivée.
- Au-delà de la borne : quatre choses et quatre situations, l'infini. « Il en faut d'infinis » (M8-5, même ordre partout) n'est contrôlé que comme absence de modèle fini dans la borne.
- La complétude des camps : au plus trois énoncés antérieurs, dans la liste des deux premiers tours. Un « aucun trouvé » n'est pas « aucun ».
- Le camp de `Req` causal, de l'option (b) de M8-5 et de `Bvm_p` hors des routes citées.
- Lj_n, Lj_t : le texte ne fixe pas de signature. Simp_a, `Peut_◇`, Imm_T, H4_A : non encodées.
- Les coûts, provenances et signatures : comparés à la lecture seulement pour SG_S ; leur justesse ne se contrôle pas par la forme.
- Le sens d'« accepter », « tenir », « suspendre » dans les lignes « Coûte à » : je n'y contrôle que la validité qu'elles supposent.
