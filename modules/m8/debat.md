---
title: "Question de Dieu : M8, débat"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, mal, silence, attributs, debat]
status: draft
updated: 2026-12-24
---

# M8, débat

Premier tour sur le [brouillon](index.md) : [théiste](tour1/theiste.md), [naturaliste](tour1/naturaliste.md), [nécessitariste](tour1/necessitariste.md), [sceptique](tour1/sceptique.md), [moraliste](tour1/moraliste.md), [vérificateur](tour1/verificateur.md). Suivent les verdicts provisoires du synthétiseur.

## Verdicts provisoires (2026-12-24)

Objet : les 69 objections des cinq membres au premier tour sur le brouillon de M8 (commit aaf0db1), les quatorze corrections du vérificateur, et les positions des membres sur les points M8-1 à M8-8.

- **Provisoire.** Tout verdict peut être contesté en réplique. Rien n'est conclu sur `G` ni sur `¬G`. Un sens de mot, un terme premier, une clause du journal reviennent à l'utilisateur ou, en attendant, à l'[arbitrage provisoire](../../methode/decisions-provisoires.md).
- **Numérotation.** Th-, Na-, Ne-, Sc-, Mo- et V- sont les numéros des fichiers du premier tour. D-1 à D-29, avec trait, sont les décisions ci-dessous ; à ne pas confondre avec les définitions D59 à D68, sans trait. E-1 à E-16 sont les écarts ([partie 7](#7-points-ouverts-et-écarts)) ; à ne pas confondre avec l'observation E1.
- **Méthode.** Chaque objection a été lue contre le texte qu'elle vise. « **Contrôlé (script)** » : modèle évalué, ou route cherchée en défaut, par un petit script à moi, non versé au dépôt. Pour quinze routes (T98 ; les ponts sur l'état ; `Laisse` ; Pont_BV ; S1 ; S2, S3 et leurs sœurs ; Ne-2 ; C-1 à C-4 ; la route de Th-5), 120 000 modèles tirés au hasard (60 000 pour les ponts sur l'état), au plus trois choses et trois situations : aucun contre-exemple, et un témoin trouvé pour chaque prémisse retirée. Ce n'est pas une recherche exhaustive. « **Contrôlé (main)** » : refait à la main ou relu sur pièce. « **Repris** » : je le tiens du membre ou du vérificateur, sans l'avoir refait. Aucune preuve n'est jugée sur le nombre de membres qui la donnent.
- **Modèles cités.** Notation `{situation r} / {autre situation}` ; `x → y` : `x` cause `y`, dans `r` sauf mention. Modèle 1 : `{a}`, `G` vraie. Modèle 2 : `{a} / ∅`, `¬G`. 𝔑 : `{g, c} / {g}`, `g → c`, `G` vraie. 𝔑★ : le modèle de T97 (b), `{g, d, c} / {g} / {g, c}`.
- **Classes.** RETENUE : le défaut est prouvé, la correction est dite, aucune décision du journal n'est touchée. RETENUE EN PARTIE : une part est prouvée, une autre est inexacte, ou son remède dépend d'un choix ; la part écartée est nommée. NON RETENUE : la preuve manque. RENVOYÉE À L'ARBITRAGE : le défaut est réel ou possible, et le remède est un choix. RENVOYÉE À L'UTILISATEUR : la correction changerait un terme ou une décision qui est à lui.
- **Décompte.** Compté par script sur la [table finale](#9-table-des-objections) : 83 lignes, une par objection ou correction : 65 RETENUES, 13 RETENUES EN PARTIE, 5 RENVOYÉES À L'ARBITRAGE, 0 NON RETENUE, 0 RENVOYÉE À L'UTILISATEUR en entier (une part de Mo-4 l'est).

| Membre | Lignes | Retenues | En partie | À l'arbitrage |
|---|---|---|---|---|
| Théiste | 13 | 9 | 2 | 2 |
| Naturaliste | 15 | 13 | 1 | 1 |
| Nécessitariste | 13 | 11 | 1 | 1 |
| Sceptique | 16 | 12 | 4 | 0 |
| Moraliste | 12 | 7 | 4 | 1 |
| Vérificateur | 14 | 13 | 1 | 0 |
| **ensemble** | **83** | **65** | **13** | **5** |

- **Par décision** : 21 RETENUES ; 5 RETENUES EN PARTIE (D-3, D-7, D-10, D-15, D-16) ; 3 RENVOYÉES À L'ARBITRAGE (D-4, D-5, D-23). La classe d'une objection peut différer de celle de sa décision : la table finale fait foi pour chacune.
- **Réserve sur ce décompte.** Aucun rejet en entier. « Retenue » porte sur le défaut, non sur chaque remède. Plusieurs lignes visent le même défaut : le nombre de lignes ne mesure rien, et surtout pas le poids d'un camp.

### 1. Verdicts

#### Le constat du mal et ses ponts

**D-1. Sous les lectures S, T et E, les ponts parlent de la victime, non du mal.** Th-1, Na-1, Ne-1, Sc-1, Mo-1.
- **Verdict : RETENUE.** Cible : T98, « (c) De même pour chaque lecture `Ma`, constat et ponts lus avec elle. »
- **Motif.** Avec `Ma(x)` lu « `x` souffre », VM dit que l'être nécessaire veut que celui qui souffre n'existe pas. **Contrôlé (script)** : 𝔑 avec `Souffre(c)`, `Connaît(g, c)`, `Peut(g, c)`, `Veut` vide : KM, PM, Eff vraies, VM fausse, sans contradiction. Et `{g, c, e} / {g, c} / {g}`, `g → c → e`, `Souffre(c)`, `Mauvais(e)`, `Veut(g, e)`, `Connaît` des deux : VM lue avec M vraie, VM lue avec S fausse. Un être peut donc vouloir que le mal n'existe pas sans vouloir que la victime n'existe pas.
- **Contre le vérificateur ?** Non : T98 (c) reste valide, puisque « La preuve n'emploie rien de `Ma`. » C'est le sens des ponts qui change (partie 1 bis, ligne 1).
- **Correction.** (1) D60, texte du sceptique : « Sous S, T et E, `Ma(x)` désigne ce qui subit ou se trompe. Les ponts de T98 à T100 y parlent de son existence, non de son état. » (2) T98 (c) : « La route est valide sous les quatre lectures ; sous S, T et E, le motif des ponts n'y passe pas. » (3) Inscrire les ponts sur l'état, KM_e, PM_e, VM_e, Eff_e (partie 3), et la route Exs, KM_e, PM_e, VM_e, Eff_e ⊢ `□¬G` (**contrôlé, script**), avec Exs, SG_S ⊢ `G` à côté. (4) Dire que la lecture M a le même défaut quand la chose mauvaise est quelqu'un.
- **Remèdes concurrents.** Ponts sur l'état (Na, Ne, Sc, Mo), ou l'épisode de souffrance tenu pour une chose (Th). L'état demande des termes premiers de plus ; l'épisode, une ontologie de plus (Act, M5). Rien dans le module ne les départage quant au fond. J'inscris l'état, qui ne suppose aucune chose nouvelle, et je signale l'épisode. Les termes premiers nouveaux sont signalés à l'utilisateur.
- **Sert.** Retirer « De même » sert `G` (l'argument de la souffrance n'est plus écrit) ; inscrire les ponts sur l'état sert `¬G` (il l'est de nouveau, avec quatre prémisses à appuyer). Ne faire que la moitié servirait un camp : les deux vont ensemble.

**D-2. 𝔑★ confond la victime, l'ignorant et le mal, et porte une fin que personne ne tient.** Th-1 (3), Th-12, Mo-1.
- **Verdict : RETENUE.** 𝔑★ est exact pour ce que T97 (b) affirme (**contrôlé, script**) ; il est seulement peu parlant : `c` y est à la fois ce qui est mauvais, qui souffre, qui est lésé et qui ignore, et l'être nécessaire s'y vise lui-même (`Vise(g, d, g)`).
- **Correction.** Remplacer 𝔑★. Le modèle du théiste, `{g, d, e} / {g} / {g, d, e}`, sépare le mal `e` de la victime `d`, mais `d` y reste victime et ignorant. Je propose un modèle à quatre choses, qui sépare les trois : `{g, d, i, e} / {g} / {g, d, i, e}` ; dans `r`, `g → d`, `g → i`, `d → e`, `Choisit(g, d)`, `Vise(g, d, d)`, `Souffre(d)`, `Lésé(d)`, `Connaît(i, i)`, `Mauvais(e)` ; dans `s3`, `g → d`, `g → i`, `g → e`, `Mauvais(e)` ; dans `r` et `s3`, `g` connaît tout, `Peut(g, d)`, `(g, i)`, `(g, e)`, et `g`, `d`, `i` sont bons ; dans `s2`, `Connaît(g, g)`, `Bon(g)`. **Contrôlé (script)** : `G` et les 33 énoncés que mon script encode ont la même valeur dans ce modèle, dans celui du théiste et dans 𝔑★. T107 (c) : reprendre le témoin de Th-12, `{g, d, c} / {g}`, `Vise(g, c, d)`, `Vise(g, d, d)` (**repris**).
- **Sert.** Aucun camp trouvé dans cette borne : aucune valeur ne change.

**D-3. « Seuls sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr. »** Na-10, Ne-10, Sc-15, V-3.
- **Verdict : RETENUE EN PARTIE.** La phrase est fausse (**contrôlé, script et main**). Les listes de Ne-10 (sans Pier ni Prn), de Sc-15 (sans Lo) et de V-3 (sans Prn) sont incomplètes ; celle de Na-10 est complète pour les ponts.
- **Correction.** « Sont faux dans 𝔑★, parmi les ponts et les attributs : VM, Vg, Vl, Mc, Rpr, Rpa, Prn, PMM, Om_U, Pier, Cnst, Imm_C, Imm_K et Lo ; et, parmi les constats, Lib et Bpg. » (Pour Om_U : T104.) Ajouter la réserve de Sc-15 : l'absence de contradiction vaut pour ce qui est écrit, les mots de M8 n'ayant pas d'axiome (L22) ; et la même réserve aux modèles de `¬G`.
- **Sert.** Aucun camp : la correction allonge la liste de ce que le modèle ne montre pas, pour qui tient `G`, et met la même réserve de l'autre côté.

**D-4. Deux sens de « vouloir ».** Th-4, Mo-5.
- **Verdict : RENVOYÉE À L'ARBITRAGE** quant au remède ; l'équivoque est établie (**contrôlé, main** : le motif d'Eff vaut pour un vouloir tout compte fait, celui de VM pour un désir ; avec un prédicat pour chacun, 𝔑 rend vraies ensemble `G`, Exm, KM, PM, VM au second sens et Eff au premier).
- **Remèdes incompatibles.** (a) Théiste : écrire les deux lectures en D63, et à T98, T99, T100 : « `Veut` au même sens dans toutes les prémisses ». (b) Moraliste : « fixer dans D63 un seul des deux sens », dire pourquoi Eff ne vise que les êtres nécessaires, corriger le refus de Vg.
- **Ce qui les départage.** La preuve n'a besoin que du même sens partout ; (a) y suffit et n'élit aucune lecture, comme D59 et D60. (b) élit : si vouloir est désirer, Eff devient la prémisse douteuse ; si c'est décider, c'est VM. Dans les deux cas, demander le même sens alourdit la route, donc sert `G`.
- **À retenir sans attendre.** De Mo-5 : le refus de Vg est à réécrire (texte en D-23), et Eff doit dire pourquoi elle ne porte que sur les êtres nécessaires.

**D-5. Savoir que cela existe, savoir que c'est un mal, savoir à temps.** Na-3, Th-11. Point M8-8.
- **Verdict : RENVOYÉE À L'ARBITRAGE.** L'écart est réel (**contrôlé, main**) : KM dit « connaît cette chose », ni « comme un mal », ni « avant ». Une forme faible (il connaît la chose) et une forme forte (il sait que c'est un mal, assez tôt) n'ont pas le même refus.
- **Correction minimale**, quelle que soit l'option : l'entrée KM dit ce qu'elle ne couvre pas : « connaître une chose mauvaise n'est ni savoir qu'elle est mauvaise, ni l'avoir su à temps pour l'empêcher ». KM_e porte le premier des deux.
- **Sert.** `G` si la forme faible est seule écrite et présentée comme suffisante ; `¬G` si la forte est inscrite sans son refus. La mention seule : aucun camp trouvé.

**D-6. Le motif « il est bon, donc il veut » n'est pas dans la route ; les ponts visent plus que leurs motifs.** Th-6, Mo-3, Ne-2, Na-4.
- **Verdict : RETENUE.** VM ne nomme ni bonté ni personne ; son motif, si. **Contrôlé (script)** : H4_V, « tout être nécessaire choisit une chose dans `r` », Pont_BV, Exm, KM, PM, Eff ⊢ `¬G` ; Exm, KM, PM, H4_V, Bvm, Eff ⊢ `¬G` (S1) ; Cm, KM_P, PM_P, VM_B, Eff ⊢ aucun être nécessaire n'est à la fois quelqu'un et bon dans `r` (Ne-2).
- **Correction.** Inscrire Pont_BV, Bvm et VM_B côte à côte, avec leurs refus et la remarque : trois formes du même motif, non trois appuis (partie 3). T98 : dire en tête que la forme sans « bon » conclut contre tout être nécessaire, et que son motif ne vise que l'être bon et personnel. Ajouter la phrase du naturaliste : « T98 à T100, T102 (a), T103 (a) et T93 (b) ont des prémisses distinctes et un même motif, qu'aucune lecture de H4 ne donne : qu'un être bon veuille empêcher. Leur nombre n'ajoute rien. »
- **Sert.** Les deux : `G`, la conclusion contre l'être impersonnel perdant son motif, et les routes ne s'additionnant plus ; `¬G`, la route S1 étant écrite avec les mots de l'objection. Ne-2 et Na-4 déclarent leur intérêt, ou son contraire.

**D-7. « Peut, donc doit ».** Mo-4.
- **Verdict : RETENUE EN PARTIE.** Établi (**contrôlé, main**) : le français du module emploie le devoir sans l'inscrire : « devait être empêchée, ou servir un bien » (bilan), « Un être bon qui sait et peut doit-il vouloir empêcher tout mal, le seul mal gratuit, ou aucun ? » (question 3). Les routes S2 et S3 et leurs deux sœurs passent (**contrôlé, script**).
- **Correction.** Récrire les deux phrases avec « veut » là où la route dit « veut ». Inscrire Pem, Nmq, Cpe, Dme, Cmp, Sans_E, Avec_E comme hypothèses, chacune avec son refus.
- **Part renvoyée à l'utilisateur** : `DoitE(x, y)`, « `x` est tenu d'empêcher `y` », est un terme premier nouveau, voisin de `Doit` (M5). Tant qu'il n'est pas accepté, S2 et S3 restent signalées et non inscrites.
- **Sert.** Les deux, à la même mesure : S2 et S3 vers `¬G`, leurs sœurs par Sans_E vers `G`.

**D-8. Compenser n'est pas permettre ; laisser n'est pas écrit.** Mo-6, Sc-12.
- **Verdict : RETENUE.** `Grat` compare des choses ; il ne dit pas qu'il soit permis de laisser l'une pour l'autre. Et **contrôlé (script)** : KM, PM et Eff donnent que tout être nécessaire connaît, peut empêcher et ne veut pas empêcher chaque chose mauvaise de `r`.
- **Correction.** T100, « La liberté peut justifier de ne pas vouloir empêcher (nier VM, garder Vl) » : écrire « peut être alléguée comme motif de ne pas vouloir empêcher ». Abréviation `Laisse(x, y) := E(y) ∧ Connaît(x, y) ∧ Peut(x, y) ∧ ¬Veut(x, y)`, et le corollaire de T98 : « `G`, Exm, KM, PM, Eff : tout être nécessaire laisse chaque chose mauvaise de `r` ». D64 : « compenser un mal n'est pas être en droit de le laisser ».
- **Sert.** `¬G` par la charge qu'elle nomme chez qui tient `G`. Miroir à écrire pour l'autre camp : sous `¬G`, nul être nécessaire ne laisse le mal, et rien n'en rend compte non plus ; ce n'est un coût que pour qui demande un compte.

**D-9. « Tort » et « faute » sont des mots de devoir.** Mo-9, Na-15 (3). Point M8-7.
- **Verdict : RETENUE.** `Lésé` et `Faute` sont sans axiome, mais leur glose suppose qu'on doive quelque chose à quelqu'un (**contrôlé, main**). Qui nie tout devoir tient `¬Faute` à vide : Ign lui coûte alors moins, et avec Mc elle donne `¬G`.
- **Correction.** Le dire en D61 et D65 ; à M8-7 (b), écrire ce camp au lieu de « aucun ». Ponts de Mo-9 : signalés, non inscrits tant que D-7 n'est pas tranchée.
- **Sert.** `G` : elle fait apparaître une prémisse de plus dans les routes de T102 et T103. Elle coûte aussi à T102 (b), qui va vers `G` avec le même mot.

#### Le mal gratuit, la liberté, le meilleur

**D-10. `Req` et `Grat`.** Th-3, Na-11, Ne-5, Sc-11, Mo-2, V-12. Point M8-4.
- **Verdict : RETENUE EN PARTIE**, l'option allant à l'arbitrage.
- **Prouvé.** (1) `Req` dit « va partout avec », non « a besoin de » : dans le témoin de T99, `Req(c, d)` et `Req(d, c)` valent ensemble. (2) `Req` ne dit pas que le mal soit requis **comme mal** : modèle de Mo-2, `{g, c, d} / {g, c, d} / {g}`, `c` mauvais dans `r` seulement, `Bon(d)`, `Empo(d, c)` : `Req(c, d)` vraie, `Grat(c)` fausse, alors que le mal pouvait manquer avec le bien (**contrôlé, script**). (3) « pour rien » dit trop : un mal gratuit peut avoir causé un bien (Sc-11, T107 (d)). (4) T99 (c) ne vaut sous la lecture causale que si `z` est nécessaire (V-12 ; `{y, z} / {z}`, `y → z`, **contrôlé, script**) ; Ne-5 ajoute qu'elle revient sous Pn_i et Pc : compatible.
- **Écarté.** Remplacer `Req` par l'une des deux formes proposées. **Req_m** (`□(E(z) → E(y) ∧ Ma(y))`, Mo-2) rend plus de maux gratuits, et sert `¬G`. **Req_K** (`□(E(z) → ∃y′ Ma(y′))`, Th-3) en rend moins, et sert `G`. Chacune des deux est une réponse à un tenant différent, et rien ne les départage. Req_m entraîne Req et Req_K ; Req n'entraîne aucune des deux (modèle de Mo-2 ; **contrôlé, main**).
- **Correction.** D64 : « En clair : aucun bien plus grand ne l'exigeait. » ; « `Req(y, z)` : `y` accompagne `z` partout ; ce n'est pas un besoin ». Écrire Req_m et Req_K côte à côte, avec le prix de chacune ; pour Req_K, celui que le théiste écrit lui-même : « Un seul bien qui demande un seul mal couvrirait tous les maux qu'il dépasse ». T99 (c) : texte de V-12, plus la ligne de Ne-5.
- **Sert.** La glose : aucun camp trouvé (elle coûte un peu à Grt, dite plus faible, et facilite d'autant sa défense). Req_m : `¬G`. Req_K : `G`. Les deux ensemble : les deux.

**D-11. Choisir le mal, ou choisir ce dont il suit.** Th-2, Sc-14.
- **Verdict : RETENUE.** **Contrôlé (script)** : `{g, w, a, c} / {g}`, `g → w → a → c`, `Choisit(w, a)`, `Mauvais(c)` : Nat vraie, Lib fausse, alors que le mal suit d'un choix.
- **Correction.** Inscrire Nat_s, Lib_s, Vl_s (texte du théiste) à côté de Nat, Lib, Vl. Dire l'envers, d'après Sc-1 : `{g, w, c} / {g}` avec `Choisit(w, c)` et `c` victime rend Lib vraie trop facilement sous S.
- **Sert.** `G` : Nat_s est plus forte que Nat, donc plus chère pour la route. La route par Nat_s et Vl_s vers `¬G` reste, et doit être écrite avec.

**D-12. Mm, PMM et « le meilleur ».** Th-5, Na-8, Mo-12, V-5.
- **Verdict : RETENUE.** **Contrôlé (script)** : 𝔑 avec `Choisit(g, c)`, `Empo(g, c)` rend Mm fausse parce que l'être nécessaire vaut mieux que sa créature, ce que personne n'objecte (Th-5) ; `{g, d, e} / {g}`, `Choisit(g, d)`, `(g, e)`, `Empo(e, d)` : il choisit tout, le meilleur compris, et Mm est fausse (Na-8). Route H3_C, Lim_C1c, Lim_C2, Pn_i, PMM_c, Mm_c ⊢ `¬G` : aucun contre-exemple.
- **Correction.** Textes de V-5. Mm renommée « rien ne l'emporte sur aucune chose qu'il choisit ». Inscrire PMM_c et Mm_c avec leur route. D68 et T106 : dire que `Bon` y est au sens de D38, et qu'« agir bien » est un autre sens (Mo-12).
- **Sert.** `¬G` par PMM_c et Mm_c (la sortie « Dieu l'emporte » se ferme) ; `G` par le nouveau nom et la portée dite.

**D-13. « L'emporter » d'une situation à l'autre, et le titre de T101.** Sc-7, V-2. Point M8-5.
- **Verdict : RETENUE.** **Contrôlé (script)** : `{a, b} / {a, b} / ∅`, `Empo(a, b)` dans `r`, `Empo(b, a)` dans `s2` : PMM vraie, trois situations, deux choses, chaque situation ordonnée sans cycle ; de même avec `G`, `{g, c} / {g, c} / {g}`. « il en faut d'infinis » (bilan) est donc faux.
- **Correction.** Textes de V-2, qui dit le cycle d'une situation à l'autre. T101 : retirer que la réponse se retourne contre qui la donne ; titre : « « Il n'y a pas de meilleur » ne va pas avec « rien ne l'emporte sur ce qu'il choisit » ».
- **Sert.** `G` pour le titre (l'argument du meilleur choix ne se retourne pas tout seul : il y faut Mm, H3_C et Lim_C1c) ; aucun camp trouvé pour les modèles finis, qui existent des deux côtés.

#### Le silence

**D-14. Ne pas connaître, ne pas croire, être caché.** Th-9, Na-7, Sc-2, Ne-6, V-14.
- **Verdict : RETENUE.** **Contrôlé (script)** : 𝔑 avec `Connaît(c, g)` et rien d'autre : Ign fausse, Mc vraie, alors que `c` peut ne pas savoir que `g` est nécessaire (Na-7). ¬Mc équivaut à « `G` et Ign » : aucun écart sur 60 000 modèles, et preuve à la main (Ne-6). Donc T103 (a) n'ajoute à Ign que « si `G`, non-Ign ».
- **Correction.** D65 : texte de V-14 (« un contingent qui connaît quelque chose ne connaît »). T103 : remplacer « un être nécessaire caché » par « un être nécessaire inconnu de quelqu'un sans faute de sa part » (« caché » suppose quelqu'un qui se cache). Écrire l'équivalence de Ne-6. Inscrire Ign_c et Mc_c (partie 3). Statut : « M7-1 (a), et M8-1 (a), proposée et non arbitrée. »
- **Question 4.** « tu es seul à pouvoir le dire » est inexact : nul ne peut dire de soi qu'il ignore un être nécessaire, si « connaître » demande qu'il existe (Sc-2). Libellé de départ, celui du théiste : « Tiens-tu ton ignorance, ou ta connaissance, pour sans faute ? » ; la forme finale est à l'arbitrage.
- **Sert.** `G` par l'équivalence (la route du silence montre sa vraie prémisse) ; `¬G` par Ign_c et Mc_c, plus près de ce qu'on objecte ; le mot « caché » : aucun camp trouvé.

#### Les sœurs, les camps, les coûts

**D-15. Les sœurs, « avec motif », « à la même mesure ».** Th-8, Na-5, Na-6, Sc-4, Mo-7, Ne-13, V-8, V-13.
- **Verdict : RETENUE EN PARTIE.**
- **Prouvé.** Les mentions « **Sœur** : non trouvée avec motif. » (T100) et « Pas de sœur trouvée. » (T106) jugent des motifs sans critère, et d'un seul côté. Par L21, du même constat, toute route a une sœur formelle (**contrôlé, main**). « **Sœurs, à la même mesure** : Exm, SG donnent `G` » est inexact : KM, PM, VM et Eff sont quatre prémisses vraies si `¬G` ; SG en est une, vraie si `G` ; Fnd et O_F ne sont vraies à vide d'aucun côté (V-8, **contrôlé, main**). Aucune route n'emploie `Jouit` (Ne-13, Na-6, Sc : **contrôlé**, une seule ligne des résultats le nomme).
- **Écarté.** De Th-8 et Sc-4 : la route par L7 donnée comme sœur de T105 (a). Elle ne part pas du même constat ; le sceptique écrit lui-même que le contingent « n'y est pas même demandé ». La sœur formelle est : un contingent, et « si `¬G`, tout ce qui existe est inévitable » (V-13). La route L7 peut être citée, sous son nom.
- **Correction.** Remplacer partout « avec motif » par deux colonnes : « Sœur formelle (L21) » et « Prémisse établie », cette dernière valant « aucune » des deux côtés. T98 : texte de V-8. Ajouter le compte de Na-5 en colonne : prémisses, hors constat, que la conclusion rend vraies. Inscrire les paires de la partie 3, dont Exj et Njo.
- **T102 (a), trois sœurs proposées, à ne pas confondre.** Rpa et Irr_sans (Na-6) : constat contraire. Exl et « s'il n'existe aucun être nécessaire, aucun tort n'est subi » (Sc-9) : constat plus faible. Irr et « si `¬G`, Rpa » (V) : la seule au même constat. Écrire les trois, avec cette étiquette.
- **Sert.** Les sœurs ajoutées : `G`. Le texte de V-8 (pas de miroir exact) : les deux, le compte des prémisses vides étant défavorable à la route de T98, et l'appui de Fnd et O_F restant dû. Les colonnes : aucun camp trouvé.

**D-16. La table des camps.** V-4, Sc-8.
- **Verdict : RETENUE EN PARTIE** : V-4 l'est en entier, Sc-8 en partie.
- **Motif.** Ign a deux camps : `¬G` avec Mc, `G` avec Nk, puisque Ign donne Savc et que ¬Nk équivaut à « `¬G` et Savc » (**contrôlé, script**). Les autres lignes de V-4 : **reprises**. Sc-8 a raison que « aucun trouvé » n'est pas « neutre » ; mais la ligne Exs de la table dit déjà les deux camps « par la lecture S de `Ma`, avec les ponts lus de même », de sorte que « que le module n'écrit pas » est trop dit : ce qui manque est SG lue avec S.
- **Correction.** Textes de V-4 ; « aucun trouvé » devient « aucun trouvé, avec au plus trois énoncés antérieurs » ; ajouter SG_S. M8-2 (c) : dire que le retrait de Sm coûte T65 (a).
- **Sert.** Les deux : V-4 ajoute des camps de chaque côté.

**D-17. La forme d'évidence.** Sc-5, V-7. Point M8-6.
- **Verdict : RETENUE.** « et le cadre n'a pas de mesure sur les situations » n'est pas la bonne raison : une telle mesure ne suffirait pas, `G` ayant la même valeur dans toutes les situations d'un modèle (T7 ; T81 (d) ; **contrôlé sur pièce**).
- **Correction.** Textes de V-7. Retirer de Nat « y compris ceux où aucun vivant ne paraît », et relire le module pour tout mot qui pèse (« tant de », « aucun motif n'en est connu ») : ou bien la forme d'évidence est écrite, ou bien elle ne revient pas par les mots.
- **Sert.** Le texte de V-7 : aucun camp. Le retrait des mots : `G`. Le fait que la forme d'évidence ne soit pas traitée sert `G`, et deux membres le déclarent (partie 4).

**D-18. Lj, Np et la limite de nos jugements.** Na-9, Sc-6, Mo-8.
- **Verdict : RETENUE.** Lj mêle deux énoncés : « que nous ne voyions pas de motif ne montre pas qu'il n'y en a pas » (l'état du dossier) et « nous ne sommes pas en état de juger de ses motifs » (une thèse). Le second a une portée qui ne s'arrête pas au mal. Et « et l'appui de Np » (coût de Lj) n'est pas exact : M7 écrit de Np « sans appui depuis M5 » (**contrôlé sur pièce**).
- **Correction.** Lj_n et Lj_t, textes de Sc-6, les deux listes de ce que Lj_t emporte comprises. Remplacer « et l'appui de Np » par « et Exb et Exm ». Provenance, d'après Na-9 : « contrainte 7 ; tenue sous sa forme étroite par le naturaliste, dit aussi scepticisme théiste ».
- **Sert.** Lj_n : qui n'affirme pas. Lj_t : `G` contre Grt, et coûte à `G` tout appui tiré de ce que nous jugeons bon. Écrire les deux effets.

#### Les attributs

**D-19. T105 : ce qui varie, et chez qui.** V-1, Ne-4, Ne-9.
- **Verdict : RETENUE.** « Une science de tout et une science qui ne varie pas ne vont pas ensemble avec un contingent. » n'est vraie que sous Lim_K1o et chez un être nécessaire (V-1). « T51 (c) frappe le nécessitarisme impersonnel à l'identique » : T51 (c) demande Cnst et H2_d ; ce qui atteint le membre sous H2_s et un contingent est T51 (b), qui ne donne qu'un inévitable cause variable (**contrôlé sur pièce**). Les routes C-2, C-3, C-4 passent (**contrôlé, script**).
- **Correction.** Textes de V-1. Texte de Ne-4 : « T51 (b) charge le nécessitariste impersonnel : un inévitable au moins varie, sans comment. T51 (c) ne l'atteint que s'il ajoute Cnst et H2_d. » D67 : ajouter Imm_F, avec Lim_F2. T105 (b) : écrire la conclusion plus forte, « aucun être nécessaire ne choisit », puis `¬G` avec H3_C.
- **Sert.** Ne-4 : le nécessitarisme impersonnel, qui le déclare ; ce qu'il en paie (« Je ne le dis pas », sur ce qu'est `w`) est à écrire à côté. Imm_F : contre un être nécessaire qui vise, donc contre `G` personnel, non contre `G`.

**D-20. Immuable, et le temps.** Sc-10, Na-2, Ne-12.
- **Verdict : RETENUE.** D67 porte le titre « Immuabilité et simplicité » et dit « Ne couvre pas : la variation dans le temps. » Le mot promet plus que l'énoncé (**contrôlé sur pièce**). De même VM : ne pas vouloir qu'un mal n'ait jamais été n'est pas ne pas vouloir qu'il cesse (Na-2).
- **Correction.** D67 : « Invariance d'une situation à l'autre, et simplicité ». Refus de VM : ajouter « ou il veut que ce mal cesse, non qu'il n'ait jamais été ». Irr et Ign : « à aucun moment de `r` ». Écrire le renvoi de [M4](../m4/index.md) sur la causalité qui varie comme rappelé, non clos.
- **Sert.** Na-2 : `G`. Le titre : aucun camp trouvé.

**D-21. Puissance.** Sc-13, V-9, Ne-8, Th-13 (2).
- **Verdict : RETENUE.** **Contrôlé (script)** : 𝔑 avec `Peut` vide (il cause sans que l'énoncé dise qu'il peut empêcher), et `{g, c} / {g}` sans cause mais `Peut(g, c)` : causer et pouvoir empêcher sont indépendants. Om_U équivaut à `¬G` sans D4, puisqu'un être nécessaire n'a pas de cause (D2 ; **contrôlé, main**).
- **Correction.** Textes de V-9. T104 (a) : dire que personne ne revendique Om_U. PM : la borner aux contingents, avec Cm à la place d'Exm (Ne-8), ou dire qu'elle demande de pouvoir empêcher ce qui ne peut manquer. Index : « Trois conjonctions sur les attributs excluent » devient « Un attribut seul (Om_U) et deux conjonctions (T105, T106) excluent ».
- **Sert.** Borner PM : `¬G` (la prémisse devient plus facile à accorder) ; T104 (a) ainsi située : `G`.

**D-22. Vouloir et réparer chez un être que rien n'habite.** Ne-7.
- **Verdict : RETENUE**, comme hypothèses. Rien n'empêche dans le module un être impersonnel de porter `Veut` ou `Répare` (**contrôlé, main** : aucun axiome).
- **Correction.** Inscrire Lim_Ve et Lim_Ré (qui veut, qui répare est quelqu'un), avec leur refus et cette remarque : ce sont des limites de sens ; elles ferment VM au nécessitariste impersonnel par un mot, non par une raison.
- **Sert.** Lim_Ré ouvre une route vers un être personnel (T102 (b)), donc sert `G` ; Lim_Ve sert le nécessitarisme impersonnel.

**D-23. Les coûts.** Th-10, Ne-3, Na-14, Sc-9, V-10.
- **Verdict : RENVOYÉE À L'ARBITRAGE** pour le critère ; les textes suivants sont retenus sans attendre.
- **Critères en concurrence.** Ne-3 : « le coût du refus est ce qu'il ajoute à la thèse sur `G` de celui qui refuse ». Na-14 : le critère de M7. Objection à Ne-3 : nier un pont affirme l'existence d'un être nécessaire ; qui tient `G` n'y ajoute rien, qui la suspend y ajoute tout. Le coût dépendrait donc de qui refuse. Ce n'est pas une réfutation : c'est ce qu'il faudra écrire si ce critère est pris.
- **Retenu.** Refus de Vg : « il existe et laisse vouloir un mal que rien ne requiert » n'est pas la négation de Vg ; texte de V-10 : « il existe et ne veut pas qu'un mal gratuit n'existe pas » (**contrôlé, main** : D63 porte sur « n'existe pas »). Refus de Nk : « il n'existe aucun être nécessaire, et un contingent connaît quelque chose » (V-10) ; « Coût métaphysique sous `¬G` : nul » est à retirer. D60, D66, D67, D68 n'ont pas de ligne « Symétrie » (Na-14, **contrôlé**) : l'ajouter. Coût de qui tient `¬G` et de qui suspend : à écrire à chaque ligne « **Coûte à** » (Sc-9).
- **Sert.** Le critère de Ne-3 allège qui tient `G` ; celui de M7 classe pareil pour tous. Les textes retenus : les deux.

#### Le bilan, les renvois, la rédaction

**D-24. « Ce que chaque cas donne à vivre ».** Th-7, Ne-11, Mo-10, Sc-16, Na-12.
- **Verdict : RETENUE.** « reste, avec un fondement indifférent » : l'énoncé dit `¬Veut`, l'absence d'un vouloir ; « indifférent » dit un état (**contrôlé, main**). « les positions sans Dieu » réunit des thèses distinctes.
- **Correction.** Ajouter trois colonnes : « Contre un être nécessaire impersonnel », « Qui suspend `G` », « Un être nécessaire bon sait, peut, et n'a pas voulu empêcher ». Remplacer « rien à expliquer » et « ne pas savoir à qui la dire » par ce que l'énoncé dit.
- **Reste à l'arbitrage** : le mot. « dont on ne sait pas s'il s'en soucie » (Th), « nul vouloir contre elle n'est affirmé » (Mo), « qui ne le veut pas réparé » (Sc), deux lignes selon qu'il est quelqu'un ou non (Ne). Le texte de Mo dit exactement `¬Veut` au sens d'une absence d'affirmation ; celui de Sc dit la négation. Je propose « rien ne dit qu'il l'ait voulue empêchée » quand le vouloir est suspendu, et le texte de Sc quand il est nié.
- **Sert.** Retirer « indifférent » : `G`. Ajouter « sait, peut, et n'a pas voulu empêcher » : `¬G`.

**D-25. Sm n'est pas l'énoncé que le naturaliste écarte.** Na-13.
- **Verdict : RETENUE.** `{a, b} / ∅`, `Souffre(a)`, `Mauvais(b)` : une chose souffre, une autre est mauvaise, et le lien reste à dire (**contrôlé, main**). Il écarte « ce qui souffre est mauvais », non « souffrir est un mal ». **Correction** : le dire dans la ligne Sm et dans la position rapportée. **Sert** : aucun camp trouvé ; rend sa position plus exacte.

**D-26. « Compossibles ».** Sc-3.
- **Verdict : RETENUE.** Un modèle commun montre l'absence de contradiction dans ce qui est écrit, non une possibilité (cadre du socle). **Correction** : index, « Lesquels, ajoutés, ont un modèle commun ? » ; bilan : « Que les attributs de D2 se contredisent : D2 a un modèle (modèle 1), et sa négation aussi (modèle 2). Aucun des deux ne dit ce qui est possible. » **Contrôlé (script)** pour les deux modèles. **Sert** : `¬G` (un argument de possibilité n'est plus suggéré), et `G` à égalité (« incohérent » non plus).

**D-27. T107 et Lim_BM.** V-6.
- **Verdict : RETENUE.** Texte de V-6. **Contrôlé (main)** : sans Lim_BM, être bon et avoir choisi une chose mauvaise ne se heurtent pas. **Sert** : `G` (la limite est nommée comme prémisse).

**D-28. Encodage des prémisses.** V-11.
- **Verdict : RETENUE.** Textes de V-11. Clause de contrôle, **reprise**. **Sert** : aucun camp.

**D-29. Renvois et décomptes.** Th-13 (1), Na-15 (1) et (2), Ne-12, Mo-11.
- **Verdict : RETENUE.** Un renvoi rappelé n'est pas un renvoi traité. **Correction** : dans la table des renvois, trois états : traité, traité en partie, rappelé ; pour l'objection 3 du moraliste, son texte : « traité : par la cause, T66 (d), T67 (f), sous H2_s ; par la valeur, T67 (a), sous Or_B ou Or_M et L7 ; réponse du théiste en M5 ; de « cause d'un mal » à « en faute », il faut Pem ou un autre pont ». Les renvois à T66 et T67 : **repris**. **Sert** : aucun camp.

#### 1 bis. Où les textes se contredisent

| N° | D'un côté | De l'autre | État |
|---|---|---|---|
| 1 | Vérificateur : « Toutes les routes de T98 à T106 sont VALIDES », T98 (c) comprise | Les cinq philosophes : sous S, T, E, ce n'est plus l'objection | **Résolue.** Validité et sens sont deux questions. Le théiste l'écrit : « T98 (c) est valide : sa preuve n'emploie rien de `Ma`. C'est le sens des ponts qui change. » (D-1) |
| 2 | Vérificateur : « 𝔑★ vérifie tout ce que T97 (b) en affirme. » | Théiste, moraliste : il confond victime et mal | **Résolue.** Exact et peu parlant (D-2) |
| 3 | Vérificateur, V-3 : liste sans Prn | Naturaliste, sceptique : Prn y est fausse | **Tranchée contre V-3** : `Mauvais(c)` dans 𝔑★ (D-3) |
| 4 | Vérificateur : T99 (c) non valide sous la lecture causale | Nécessitariste : valide sous Pn_i et Pc ; naturaliste, sceptique : si `z` est nécessaire | **Compatibles** : prémisses différentes (D-10) |
| 5 | Vérificateur : aucune prémisse superflue dans T105 (b) | Nécessitariste : H3_C n'est pas requise pour une conclusion voisine | **Compatibles** : la conclusion n'est pas la même (D-19) |
| 6 | Vérificateur : SG et T98 ne sont pas des miroirs exacts | Théiste, moraliste : « même mesure » | **Tranchée** sur le compte des prémisses vides ; **ouverte** sur ce que « même mesure » doit vouloir dire (E-14) |
| 7 | Vérificateur : il reste des témoins finis pour PMM | Sceptique : le texte « reste juste si l'on y compte ces tours-là » | **Compatibles** ; le texte de V-2 est pris (D-13) |
| 8 | Vérificateur : aucun camp trouvé pour plusieurs énoncés | Membres : ces énoncés ont des sœurs | **Compatibles** : le vérificateur ne combine que les énoncés déjà écrits ; les sœurs sont neuves (D-16) |
| 9 | Des membres disent des routes creuses, ou vraies à vide | Vérificateur : « Aucune route n'est pour autant une pétition » | **Résolue** : KM, PM, VM, Eff sont vraies si `¬G`, chacune seule ; aucune ne contient la conclusion. Le compte est écrit en colonne (D-15) |

### 2. L'asymétrie

À la même mesure des deux côtés, sans total :

- **Ce que le brouillon laissait contre `G` sans le dire** : des ponts dont le motif suppose un être bon et personnel, et dont la conclusion vise tout être nécessaire (D-6) ; un même motif employé dans plusieurs routes (D-6) ; des sœurs dites absentes, qui s'écrivent (D-15) ; des mots qui pèsent là où la forme d'évidence n'est pas traitée (D-17).
- **Ce qu'il laissait contre `¬G`, ou pour `G`, sans le dire** : une objection de la souffrance qui n'est pas celle qu'on fait (D-1), donc plus facile à écarter ; aucun énoncé qui dise « il sait, il peut, il laisse » (D-8) ; aucune route qui parte du devoir (D-7) ; une liste trop courte des ponts faux dans 𝔑★ (D-3) ; la forme d'évidence nommée et non traitée (M8-6).
- **Ce qui n'était à la charge de personne** : ce que paie celui qui suspend (D-23, D-24).
- **Ce qui a été moins attaqué.** La position du sceptique, sur sa règle : suspendre tout ce qui n'est pas démontré est une règle qu'il ne démontre pas. Le nécessitarisme impersonnel, sur ce qu'est `w`. Le naturalisme, sur l'origine du ressentir. La [partie 5](#5-ce-que-la-réplique-doit-dire) le corrige par des questions.

### 3. Hypothèses proposées

Aucune n'est admise. « Inscrire » veut dire : la mettre dans les [hypothèses](hypotheses.md) avec son refus et son camp, pour que chacun puisse la signer ou la refuser.

#### 3.1. Les mêmes sous deux noms

| À inscrire sous | Autres noms | Pourquoi c'est la même | Contrôle |
|---|---|---|---|
| KM_e, PM_e, VM_e, Eff_e (schéma en `Ma`) | KS, PS, VS, FS (Na) ; ponts sur `Sait_S`, `Peut_S`, `Veut_S` et Eff_S (Ne) ; ponts corrigés de Mo-1 | la lecture S du schéma donne les énoncés des autres | main |
| SG_S (et SG lue avec T, avec E) | Souf_sans (Na) | « s'il n'existe aucun être nécessaire, rien ne souffre » | main |
| Nch | Chx_sans (Na) | « s'il n'existe aucun être nécessaire, aucun contingent ne choisit » | main |
| Nat_s, Lib_s, Vl_s | seconde forme de Sc-14 | même suite de causes | main |
| Mxr | la négation de PMM | par définition | main |
| Nmx | « si `¬G`, PMM » (V) | idem | main |

**Voisines, à ne pas confondre.** Pont_BV (bon et choisit quelque chose, donc veut, pour tout mal), Bvm (bon et connaît le mal, donc veut) et VM_B (nécessaire, quelqu'un et bon, donc veut) : KM_P et Bvm donnent VM_B ; aucune autre entraînement entre elles n'est affirmé ici. Irr_sans va avec Rpa, la sœur du vérificateur avec Irr ; Grt_sans va avec Bpg, celle du vérificateur avec Grt. Mc et Mc_c ne s'entraînent pas, faute de lien entre `Croit` et `Connaît`.

#### 3.2. À inscrire, avec refus, camp et sœur

| Hypothèse | Qui la refuse affirme | Camp, avec quoi | Sœur écrite ? |
|---|---|---|---|
| KM_e, PM_e, VM_e, Eff_e | un être nécessaire ignore cet état, n'y peut rien, ou ne veut pas qu'il cesse ; pour Eff_e, il a les trois et l'état demeure | `¬G`, avec Exs | oui, SG_S |
| SG_S | `¬G`, et une chose souffre | `G`, avec Exs | oui, les quatre ponts |
| Pont_BV | une chose bonne, qui choisit, ne veut pas l'absence d'un mal | `¬G`, avec H4_V, un choix, Exm, KM, PM, Eff | oui, le pendant de Th-6 (« mauvais » pour « bon ») ; il ne mène pas à `G` |
| Bvm | une chose bonne connaît un mal et ne le veut pas absent | `¬G` (S1) | **non**, à demander |
| VM_B, KM_P, PM_P, VM_P, Cm | un être nécessaire, quelqu'un (et bon), ne veut pas, ne connaît pas ou ne peut pas ; pour Cm, tout mal est inévitable | contre un être nécessaire personnel (C-1), ou personnel et bon (Ne-2) | oui, Exm et SG_P |
| SG_P | il n'existe aucun être nécessaire qui soit quelqu'un, et une chose est mauvaise | un être nécessaire personnel, avec Exm | oui, C-1 |
| Nat_s, Lib_s, Vl_s | texte de Th-2 | `¬G` pour Nat_s et Vl_s | formelle seulement (« si `¬G`, Lib_s »), à écrire |
| Req_m, Req_K, et Grt_K, Bpg_K, Vg_K | textes de Mo-2 et Th-3 | Req_m, `¬G` ; Req_K, `G` ; Grt_K et Vg_K, `¬G` | l'une est l'envers de l'autre ; sœurs L21 à écrire |
| PMM_c, Mm_c | un contingent que rien de contingent n'emporte ; un être nécessaire choisit un contingent dépassé | `¬G`, avec H3_C, Lim_C1c, Lim_C2, Pn_i | formelle seulement (la négation de PMM_c, et « si `¬G`, PMM_c »), à écrire |
| Mxr, Nmx | tout est dépassé ; `¬G`, et une chose ne l'est pas | ensemble, `G` | oui, PMM et Mm |
| Exch, Nch | aucun contingent ne choisit ; `¬G`, et l'un choisit | ensemble, `G` | oui, T100 |
| Exlo, Nlo | rien n'est louable ; `¬G`, et une chose l'est | ensemble, `G` | oui, T106 |
| Exj, Njo | rien ne jouit ; `¬G`, et une chose jouit | ensemble, `G` | oui, son miroir de forme : une chose jouit, et « si `N`, rien ne jouit », que personne ne propose |
| Irr_sans, Grt_sans | `¬G`, et tout tort est réparé (Irr_sans) ; `¬G`, et rien n'est gratuit (Grt_sans) | `G`, avec Rpa ; avec Bpg | oui, T102 (a) ; T99 (a) |
| Lj_n, Lj_t | le défaut d'appui tranche (n) ; nous pouvons juger de ses raisons (t) | (n) aucun ; (t) contre Grt, et contre tout appui tiré du bien que nous jugeons | sans objet : Lj_t frappe les deux usages, à écrire |
| Lim_Ve, Lim_Ré | un être qui n'est pas quelqu'un veut, ou répare | Lim_Ré, un être nécessaire personnel, avec T102 (b) ; Lim_Ve, le nécessitarisme impersonnel | non cherchée |
| Imm_F, Lim_F2 | ce qu'un être nécessaire vise change d'une situation à l'autre ; il est partout cause de ce qu'il vise | contre un être nécessaire qui vise (C-4) | **non** : l'auteur la dit « non cherchée » au-delà de T53 |
| Kall_P | un être nécessaire connaît quelque chose et ignore une chose qui existe | contre un être nécessaire qui connaît (C-2) | **non**, à demander |

#### 3.3. À préciser, ou en attente

- **`DoitE`, Pem, Nmq, Cpe, Dme, Cmp, Sans_E, Avec_E** : leurs routes passent (S2, S3 et sœurs, contrôlé, script). Chaque route a sa sœur, et Avec_E est le miroir de Sans_E. En attente de l'utilisateur, `DoitE` étant un terme premier (D-7). À préciser : est-on tenu d'empêcher une chose ou un état (même défaut que D-1) ?
- **`Croit`, Ign_c, Mc_c** : sœur écrite par le théiste, « un contingent croit » et « si aucun être nécessaire n'existe, personne ne croit », qui n'a pas de nom ; lui en donner un. `Croit` est un terme premier : à l'utilisateur.
- **Imm_T** : position non prise par son auteur, sans modèle propre. Signalée, non inscrite.
- **H4_A** : signalée par le moraliste, non inscrite ; vraie à vide si rien n'est dû.
- **`Laisse`** : une abréviation, non une hypothèse (D-8).

### 4. Positions des cinq membres

Telles qu'ils les ont écrites. L'accord de tous ne prouve rien.

| Objection | Théiste | Naturaliste | Nécessitariste | Sceptique | Moraliste |
|---|---|---|---|---|---|
| Souffrance | « Je garde `G`, le mal, un Dieu bon, qui sait et qui peut. Je nie VM » | « je ne tiens ni la forme logique, ni la forme d'évidence. » | « L'objection, sous ses ponts, ne m'atteint pas. » | « Elle ne tranche pas. » | « n'atteint pas `G` seul » ; atteint un être nécessaire bon, qui sait et peut, avec Bvm ou Pem et ce qui les accompagne |
| Silence | assume Ign ; « Je nie donc Mc. » | « non tenue, et comptée avec la souffrance, non en plus. » | « Je nie Mc. » | « Je ne peux pas dire qu'il y a un silence. » | « Mc est un pont de même espèce » ; écarte Ign, Mc, Nk |
| Attributs | « Aucune des conjonctions de T104 à T106 ne m'atteint, et ce n'est pas un mérite » | « je concède que `G`, au sens de D2, n'est pas incohérent » | « la cohérence ne nous départage pas » | « Ce qui est démontré, je l'accepte comme conditionnel » | « T104 à T106 tenus comme « si, alors » » |
| Exm, Exs | assume les deux | suspend Exm, assume Exs | suspend Exm, assume Exs | suspend | écarte Exm, assume Exs sans appui |

| Point | Ce que chacun a écrit | Ce que l'option (a) sert, et l'intérêt déclaré |
|---|---|---|
| M8-1 | (a) pour les cinq ; position du naturaliste sur (c′) : non prise | allège `G` : elle laisse la souffrance hors des observations. Théiste : « moi : elle protège T12 (e), donc L7 ». Naturaliste : « elle me protège ». Nécessitariste : « m'arrange : L7 garde ses bases ». Sceptique : elle l'arrange, et « Allège `G` ». Moraliste : « aucun camp trouvé. (c′) m'arrangerait » |
| M8-2 | (a) pour les cinq ; avec la clause du porteur (D-1) | aucun camp trouvé pour (a) ; sans D-1, elle sert `G` |
| M8-3 | (a) pour les cinq | naturaliste : « elle sert plutôt `G` » ; nécessitariste : elle l'arrange |
| M8-4 | (a) pour les cinq, chacun avec un ajout : Req_K (Th) ; T99 sous (b) à côté (Na) ; nom changé et lecture causale à côté (Ne) ; glose (Sc) ; Req_m (Mo) | (a) seule rend le mal gratuit plus rare que Req_m et plus fréquent que Req_K. Naturaliste : « (b) m'arrangerait ». Nécessitariste : son ajout « sert un peu `G` » |
| M8-5 | (a) pour les cinq ; le sceptique, en disant si l'on compare d'une situation à l'autre | ne ferme aucune route ; aucun camp trouvé |
| M8-6 | (a) pour les cinq | protège `G`. Théiste : « moi : la forme d'évidence est sans doute celle qui pèse le plus sur ma position, et (a) la fait taire ». Naturaliste : « elle me coûte ». Nécessitariste : « protège `G`, donc moi ». Sceptique : elle l'arrange. Moraliste : « m'arrange : je n'ai pas à peser » |
| M8-7 | (a) pour les cinq ; le moraliste, avec ses ponts de Mo-9 | naturaliste : « elle sert plutôt `G` » ; (b) sert `¬G`, avec Mc, pour qui nie tout devoir (D-9) |
| M8-8 | **partagé** : (a) avec mention (Th) ; (a) encodée, (b) écrite à côté (Na) ; (b), KM (a) restant écrite (Ne) ; (a), KM_e portant l'autre sens (Sc) ; (b) (Mo) | (a) seule allège qui tient `G` si elle est prise pour la forme entière ; théiste : « moi, un peu » |

**Intérêts de tête.** Théiste : « M8 est le module qui me coûte le plus. » Naturaliste : « M8 est le module qui m'arrange le plus. » Sceptique : « M8-1 (a) et M8-6 (a) m'arrangent. Avec elles, presque tout M8 finit chez moi. »

**Remarque.** Sur M8-1 et M8-6, l'accord réunit des membres que l'option arrange, sauf le naturaliste sur M8-6. Ce n'est pas un motif de la prendre ; c'en est un de faire dire à la réplique ce que (b) coûterait à chacun.

### 5. Ce que la réplique doit dire

Chaque réplique répond par : concéder, maintenir avec une preuve nouvelle, signer ou refuser, ou payer un coût nommé.

**À tous.**
1. Signer, refuser ou suspendre : KM_e, PM_e, VM_e, Eff_e et SG_S ; Lj_t. Pour qui nie une conjonction, dire laquelle de ses parties il croit la plus faible, ou qu'il ne le sait pas.
2. Pont_BV, Bvm, VM_B : lequel est le motif de l'objection ? Lequel est faux, et sur quel cas ?
3. Pem, dite aussi des créatures : la refuser pour l'être nécessaire et la garder pour nous demande une différence ; laquelle ?
4. Req_m et Req_K : les accepter ensemble, ou dire pourquoi l'une.
5. M8-1 et M8-6 : que vous coûterait (b) ?

**Au théiste.**
1. VM est niée seulement parce que `G` est tenue. Avez-vous un motif de la nier qui ne vienne pas de `G` ? Sinon, l'écrire comme coût.
2. Que promet « bon », si l'être bon ne veut pas, tout compte fait, empêcher chaque mal ? Dire un cas que ce mot exclut.
3. Répondre à S1, S2 et S3 : quelle prémisse tombe dans chacune ?
4. Req_K et le surplus : « pourquoi autant ? » reste sans réponse ; la garder à ce prix ?
5. Lj_t : si nous ne pouvons pas juger de ses raisons, que reste-t-il de vos appuis tirés du bien (M5, M7) ?
6. KM et PM sont assumées sur la chose. Les signez-vous sur l'état ?

**Au naturaliste.**
1. Vous niez Souf_sans et assumez Exs : d'où vient le ressentir ? « je ne le sais pas » est un coût ; où le classez-vous ?
2. Exm suspendue, vous échappez à la fois à SG, et à Fnd et O_F. Laquelle refuseriez-vous si Exm était établie ?
3. La cohérence de vos propres thèses n'est pas examinée dans M8. Donnez-en l'énoncé, qu'on puisse l'attaquer comme on a attaqué les attributs.
4. Savc est suspendue, alors que vous argumentez : que devient-elle si vous connaissez quelque chose ?
5. Sans_E : si rien n'est tenu de rien, l'objection du mal perd-elle pour vous son mot ?

**Au nécessitariste.**
1. Qu'est-ce que `w`, où vous placez la variation ? Vous écrivez ne pas le dire. Sans réponse, le coût est-il égal à celui du théiste ?
2. Lim_Ve ferme VM par un mot. Avez-vous une raison qui ne soit pas de vocabulaire ?
3. SG_P et Exm : « Je n'ai rien contre SG_P que je n'aie aussi contre VM_P ». Laquelle céderait ?
4. En quoi votre être nécessaire, face à qui souffre, diffère-t-il de l'absence de tout être nécessaire ? Le dire dans la table du bilan.
5. Kall_P et Imm_F n'ont pas de sœur : les écrire, ou dire qu'on n'en trouve pas dans une borne nommée.

**Au sceptique.**
1. Votre règle, suspendre ce qui n'est pas démontré à partir de ce qui est admis, n'est pas démontrée. L'assumez-vous comme choix, et à quel coût ?
2. M8-1 (a) et M8-6 (a) font finir M8 chez vous. Donnez l'énoncé le plus fort contre ces options.
3. Devant quelqu'un qui souffre, que dit la suspension, dans la table à vivre ?
4. Lj_t : jusqu'où ? Si nous ne pouvons pas juger des raisons d'un être nécessaire, pouvons-nous suspendre à bon droit, ou seulement nous taire ?
5. Vous ne pouvez pas dire qu'il y a un silence : pouvez-vous dire qu'un contingent connaît quelque chose (Savc) ?

**Au moraliste.**
1. À la question du sceptique : qu'est-ce qui est mauvais, l'être, son état, ou ce qui le cause ? D-1 en dépend.
2. Pem pour les créatures : la signez-vous, avec ce qu'elle exige de chacun, ou la refusez-vous alors que ce refus vous choque ?
3. Bvm lit « bon » comme « qui agit bien », et D38 ne le fait pas. Quel mot prenez-vous ?
4. `DoitE` porte-t-il sur l'existence d'une chose ou sur un état ?
5. Dme et Sans_E donnent `G`. Refusez-vous Sans_E, et comme quoi ?
6. M7-13 : qu'apportez-vous ici que le sceptique n'apporte pas ?

### 6. Ce que le vérificateur doit recontrôler

Mes contrôles sont des tirages, non des recherches exhaustives. À refaire par un script versé :

1. Exs, KM_e, PM_e, VM_e, Eff_e ⊢ `□¬G`, sous S, T et E ; Exs, SG_S ⊢ `□G` ; témoins prémisse par prémisse.
2. Le modèle à quatre choses de D-2 et celui du théiste ; ce que T97 (b) en affirme ; les valeurs de tous les ponts et attributs, Prn, Lo, Lib et Bpg comprises (D-3).
3. Req_m, Req_K, Grt_K, Vg_K : entraînements, route de T99 sous chacune, T99 (c) élargie.
4. Nat_s, Vl_s ; la route avec KM, PM, Eff.
5. Pont_BV (sept prémisses), S1, Ne-2 ; minimalité.
6. S2, S3 et leurs sœurs, si `DoitE` est accepté.
7. C-1 à C-4 ; T105 (b) avec la conclusion plus forte.
8. H3_C, Lim_C1c, Lim_C2, Pn_i, PMM_c, Mm_c ⊢ `□¬G`.
9. `Laisse` ; l'équivalence de ¬Mc avec « `G` et Ign ».
10. Sœurs neuves : Exch et Nch ; Exlo et Nlo ; Mxr et Nmx ; Exj et Njo ; Irr_sans ; Grt_sans ; Exl et son « si `¬G` ».
11. Ign_c et Mc_c ; M8-7 (b) ; M8-8 (b) ; PM bornée aux contingents, avec Cm.
12. Le modèle de Ne-4, `{g, w, c} / {g, w}`, que son auteur dit n'avoir pas passé au script ; le miroir de Ne-13 de même.

### 7. Points ouverts et écarts

#### 7.1. Écarts

- **E-1. La forme d'évidence.** Nommée, non traitée ; aucune hypothèse écrite. Si M8-6 (a) est prise, dire où elle est renvoyée.
- **E-2. Un but bon et une fin présente** (D-5 de M7) : renvoyé à M8, non traité par le brouillon.
- **E-3. Ressentir et approuver** (M5-13) : la frontière reste à dire ; D-1 en a besoin.
- **E-4. Ce qui souffre sans être mauvais** (M5-8, `Doul`) : D59 pose `Souffre` à côté, sans dire le rapport.
- **E-5. `BonPour`** : bon pour qui ? Ni Bpg ni D-8 ne disent à qui le bien doit revenir.
- **E-6. Le bien et la victime.** Aucun énoncé ne demande que le bien qui compense échoie à celui qui a subi. Le moraliste le dit en prose (Mo-6) ; aucune forme n'est écrite.
- **E-7. Le temps.** Mal qui cesse, tort réparé plus tard, connaissance qui vient, être nécessaire dans le temps (Imm_T, T32 (i)) : le cadre n'en dit rien, et D67 l'écrit.
- **E-8. Quelle fin un être nécessaire viserait** : renvoi non repris.
- **E-9. Le tort que nul n'a vu, l'erreur qui nuit** : traités en partie ; l'erreur tombe sous D-1.
- **E-10. L'axiome N et l'incohérence des attributs** (cadre du socle, [modalité](../../socle/cadre/3-modalite.md)) : L22 dit l'absence de contradiction de ce qui est écrit, non celle des attributs comme on les entend.
- **E-11. NON CONTRÔLÉ par le vérificateur**, d'après son texte : au-delà de trois choses nommables et trois situations ; L22 en général ; T3d, repris ; `Priv`, Lj, Simp_a, Simp_p, `Jouit` ; choix successifs et infini ; combinaisons de quatre énoncés antérieurs ou plus ; ce que chaque option sert, sauf en M8-4 (b), M8-5 (b), M8-6 (b) ; provenances, motifs, types de coût ; table à vivre et table des renvois.
- **E-12. Ce que personne n'a attaqué** : L22 (relu sans objection) ; T106 sur Mér, à peine ; qui répare, si c'est un contingent (D61) ; Simp_p ; S_r et S_v (D59) ; la lecture E pour elle-même ; `Priv`.
- **E-13. La cohérence des thèses sans être nécessaire** : le bilan écrit qu'elle « n'est pas examinée ici ». L'asymétrie est dite, non réparée.
- **E-14. « À la même mesure »** : trois sens en usage, même constat, même nombre de prémisses, même compte de prémisses vides. En fixer un.
- **E-15. Un seul mal, ou beaucoup.** Toutes les routes partent d'un seul mal. Que le nombre change quelque chose n'est écrit nulle part, ni que non.
- **E-16. Registre et lexique du socle** : non mis à jour pour D59 à D68, T97 à T107 ; à faire après la réplique.

#### 7.2. Ce qui revient à l'arbitrage provisoire

Règle rappelée : l'option qui ne sert ni `G` ni `¬G` et ne rouvre aucune décision ; puis la moins coûteuse ; si toutes servent un camp, ne pas trancher et écrire « si H, alors… » sous chacune.

1. M8-1 à M8-7, avec l'intérêt déclaré en partie 4. Pour M8-1 et M8-6, (a) sert un camp : la règle demande d'écrire les deux branches.
2. M8-8, où les membres se partagent (D-5).
3. M8-4 : `Req` seule, ou `Req`, Req_m et Req_K côte à côte (D-10).
4. Le remède aux deux sens de `Veut` (D-4). Avis : deux lectures et la mention du même sens.
5. Le critère du coût d'un refus (D-23).
6. Le mot qui remplace « indifférent » (D-24), et la question 4 (D-14).
7. État ou épisode (D-1).

#### 7.3. Ce qui revient à l'utilisateur seul

1. Les définitions D59 à D68, et les sens qu'elles donnent à ses mots.
2. Les termes premiers nouveaux : ceux des ponts sur l'état (D-1), `DoitE` (D-7), `Croit` (D-14).
3. M8-3 (b), qui toucherait D1 ; M8-1 (c′), sa propre douleur comme observation.
4. Les questions 1 à 5 du [bilan](bilan.md).

### 8. Contrôle de symétrie de ce texte

**Ce qui est de moi, et qu'aucun membre n'a relu** : le modèle à quatre choses (D-2) ; la liste jointe de D-3 ; l'objection au critère de Ne-3 (D-23) ; le miroir de `Laisse` (D-8) ; les écarts E-6, E-14, E-15 ; le libellé « rien ne dit qu'il l'ait voulue empêchée » (D-24). À contester en réplique.

**Limite.** J'ai jugé l'effet d'une correction d'après ce qu'elle change dans une route, non d'après ce que son auteur en dit. Là où je n'ai trouvé aucun camp, c'est après examen à la main des routes du brouillon et de la partie 3, sans recherche mécanique. Je n'ai pas refait les contrôles du vérificateur sur T97 à T107 : je les reprends.

### 9. Table des objections

Engendrée par script, qui a vérifié que chaque numéro figure dans l'en-tête de la décision où il est rangé ; un second script a comparé la liste aux titres des six fichiers du premier tour.

| Objection | Décision | Classe | Part réservée |
|---|---|---|---|
| Th-1 | D-1, D-2 | RETENUE |  |
| Th-2 | D-11 | RETENUE |  |
| Th-3 | D-10 | RETENUE EN PARTIE | Req_K inscrite à côté, non à la place |
| Th-4 | D-4 | RENVOYÉE À L'ARBITRAGE | équivoque établie, remède à choisir |
| Th-5 | D-12 | RETENUE |  |
| Th-6 | D-6 | RETENUE |  |
| Th-7 | D-24 | RETENUE |  |
| Th-8 | D-15 | RETENUE EN PARTIE | route L7 non retenue comme sœur |
| Th-9 | D-14 | RETENUE |  |
| Th-10 | D-23 | RETENUE |  |
| Th-11 | D-5 | RENVOYÉE À L'ARBITRAGE | écart établi, M8-8 à choisir |
| Th-12 | D-2 | RETENUE |  |
| Th-13 | D-21, D-29 | RETENUE |  |
| Na-1 | D-1 | RETENUE |  |
| Na-2 | D-20 | RETENUE |  |
| Na-3 | D-5 | RENVOYÉE À L'ARBITRAGE | écart établi, M8-8 à choisir |
| Na-4 | D-6 | RETENUE |  |
| Na-5 | D-15 | RETENUE |  |
| Na-6 | D-15 | RETENUE |  |
| Na-7 | D-14 | RETENUE |  |
| Na-8 | D-12 | RETENUE |  |
| Na-9 | D-18 | RETENUE |  |
| Na-10 | D-3 | RETENUE |  |
| Na-11 | D-10 | RETENUE |  |
| Na-12 | D-24 | RETENUE |  |
| Na-13 | D-25 | RETENUE |  |
| Na-14 | D-23 | RETENUE EN PARTIE | critère à l'arbitrage |
| Na-15 | D-9, D-29 | RETENUE |  |
| Ne-1 | D-1 | RETENUE |  |
| Ne-2 | D-6 | RETENUE |  |
| Ne-3 | D-23 | RENVOYÉE À L'ARBITRAGE | critère à choisir |
| Ne-4 | D-19 | RETENUE |  |
| Ne-5 | D-10 | RETENUE |  |
| Ne-6 | D-14 | RETENUE |  |
| Ne-7 | D-22 | RETENUE |  |
| Ne-8 | D-21 | RETENUE |  |
| Ne-9 | D-19 | RETENUE |  |
| Ne-10 | D-3 | RETENUE EN PARTIE | liste sans Pier ni Prn |
| Ne-11 | D-24 | RETENUE |  |
| Ne-12 | D-20, D-29 | RETENUE |  |
| Ne-13 | D-15 | RETENUE |  |
| Sc-1 | D-1 | RETENUE |  |
| Sc-2 | D-14 | RETENUE |  |
| Sc-3 | D-26 | RETENUE |  |
| Sc-4 | D-15 | RETENUE EN PARTIE | route L7 non retenue comme sœur |
| Sc-5 | D-17 | RETENUE |  |
| Sc-6 | D-18 | RETENUE |  |
| Sc-7 | D-13 | RETENUE EN PARTIE | texte de V-2 préféré |
| Sc-8 | D-16 | RETENUE EN PARTIE | « que le module n'écrit pas » trop dit |
| Sc-9 | D-23 | RETENUE |  |
| Sc-10 | D-20 | RETENUE |  |
| Sc-11 | D-10 | RETENUE |  |
| Sc-12 | D-8 | RETENUE |  |
| Sc-13 | D-21 | RETENUE |  |
| Sc-14 | D-11 | RETENUE |  |
| Sc-15 | D-3 | RETENUE EN PARTIE | liste sans Lo |
| Sc-16 | D-24 | RETENUE |  |
| Mo-1 | D-1, D-2 | RETENUE |  |
| Mo-2 | D-10 | RETENUE EN PARTIE | Req_m inscrite à côté, non à la place |
| Mo-3 | D-6 | RETENUE |  |
| Mo-4 | D-7 | RETENUE EN PARTIE | `DoitE` à l'utilisateur |
| Mo-5 | D-4 | RENVOYÉE À L'ARBITRAGE | équivoque établie, remède à choisir |
| Mo-6 | D-8 | RETENUE |  |
| Mo-7 | D-15 | RETENUE EN PARTIE | « même mesure » non exact pour SG |
| Mo-8 | D-18 | RETENUE |  |
| Mo-9 | D-9 | RETENUE EN PARTIE | ponts en attente de D-7 |
| Mo-10 | D-24 | RETENUE |  |
| Mo-11 | D-29 | RETENUE |  |
| Mo-12 | D-12 | RETENUE |  |
| V-1 | D-19 | RETENUE |  |
| V-2 | D-13 | RETENUE |  |
| V-3 | D-3 | RETENUE EN PARTIE | liste sans Prn |
| V-4 | D-16 | RETENUE |  |
| V-5 | D-12 | RETENUE |  |
| V-6 | D-27 | RETENUE |  |
| V-7 | D-17 | RETENUE |  |
| V-8 | D-15 | RETENUE |  |
| V-9 | D-21 | RETENUE |  |
| V-10 | D-23 | RETENUE |  |
| V-11 | D-28 | RETENUE |  |
| V-12 | D-10 | RETENUE |  |
| V-13 | D-15 | RETENUE |  |
| V-14 | D-14 | RETENUE |  |

## Verdicts définitifs (2026-12-24)

Après les répliques du [théiste](tour2/theiste.md), du [naturaliste](tour2/naturaliste.md), du [nécessitariste](tour2/necessitariste.md), du [sceptique](tour2/sceptique.md) et du [moraliste](tour2/moraliste.md), et le second contrôle du [vérificateur](tour2/verificateur-controles.md). Cette section remplace les parties 1 à 9 des verdicts provisoires là où elle dit autre chose ; le reste tient. « Provisoire, partie n » renvoie à ces verdicts. Rien n'y a été récrit : ce que je rectifie est dit ici, avec le nom de l'erreur.

- **Numérotation.** R2-n : une contestation du tour 2. I-n : une incompatibilité. C-n : une correction pour le formalisateur. Le nécessitariste a nommé C-1 à C-4 quatre de ses routes ; je les appelle « route C-1 du nécessitariste », et ainsi de suite. (Th), (Na), (Ne), (Sc), (Mo), (V) suivis d'un nombre renvoient à la partie de la réplique.
- **Portée de mes contrôles.** « main » : la preuve ou le modèle est refait à la main, et écrit ici ou dans la source citée. « texte » : relu dans le texte cité. « repris (V) », « repris (Sc) »... : non refait par moi.
- **Aucun script de ma main n'a tourné à ce tour.** Un script de contrôle a été écrit ; son exécution n'a pas été autorisée dans mon environnement. Là où la consigne demandait un script, il n'y a donc qu'une main ou une reprise, et je l'écris à chaque ligne. Tout ce qui porte « main » seul est à repasser par le vérificateur (partie I).
- **Le vérificateur n'a pas lu les répliques.** Ce qu'elles apportent de neuf n'a, au mieux, que mon contrôle à la main.
- **L'accord des membres n'est pas un motif.** Là où les cinq convergent, je l'écris comme un fait et je ne m'en sers pas.
- **Aucune conclusion sur `G`, ni sur `¬G`.** Aucun compte de cette section n'est une mesure.

### A. Verdicts contestés

#### A.1. Table

| N° | Décision | Qui, quoi | Verdict | Raison | Contrôle |
|---|---|---|---|---|---|
| R2-1 | D-1 | Sc, Na, Mo précisent ; Th retire l'épisode | **MAINTENU**, complété | Validité et sens restent deux questions. À ajouter : `Ma` est une lettre, et un énoncé lu sur la souffrance n'est pas le même énoncé lu sur le mal (Mo 4). État ou épisode : partie F | main ; repris (V) pour les 18 modèles |
| R2-2 | D-2 | Sc 3 : « **Demande** : garder 𝔑★ comme témoin, donner le nouveau comme illustration. » ; V : modèle conforme | **MODIFIÉ** | Partie A.2. Mon erreur : avoir écrit « Remplacer 𝔑★. » et « aucune valeur ne change » | main |
| R2-3 | D-3 | V : « le synthétiseur a raison contre moi. » ; Sc le confirme ; Mo 4 ajoute trois énoncés | **MAINTENU**, complété | `Mauvais(c)` dans 𝔑★ rend Prn fausse. Si Pont_BV, Bvm et VM_B sont inscrites, elles y sont fausses aussi : `g` est bon, choisit, connaît `c`, et `Veut` est vide | main ; liste entière, repris (V) |
| R2-4 | D-4 | Sc 2.7, contre mon motif : « C'est une perte d'appui, non une prémisse de plus. » ; Mo concède | Motif **MODIFIÉ** ; le point reste à l'arbitrage | Mon erreur : « alourdit la route ». Demander le même sens n'ajoute aucune prémisse à la preuve ; cela retire à l'une d'elles, VM ou Eff, le motif qu'elle tirait de l'autre sens | main |
| R2-5 | D-5 | Mo 3 : preuve pour (b) ; Sc 5 : KM_e ne dit « sait que c'est un mal » que sous M | **MODIFIÉ** ; le point reste à l'arbitrage | Mon erreur : « KM_e porte le premier des deux. » n'est vrai que si l'état est « être mauvais ». Sous S, KM_e dit qu'il sait que la chose souffre | main |
| R2-6 | D-6 | V, correction 1 : H4_V ne suffit pas | **MODIFIÉ** | Partie A.3. Mon erreur : avoir écrit H4_V pour « bon dans `r` » | main ; repris (V) |
| R2-7 | D-6 | Sc 2.6 : la phrase de Na-4 dit trop | **MODIFIÉ** | La phrase est bornée à T98, T99 et T100. T102 (a), T103 (a) et T93 (b) passent par « réparer », « se faire connaître », ou un devoir : quatre modèles bâtis sur 𝔑 séparent VM de Rpr et de Mc dans les deux sens. Na 1 retire de même sa seconde phrase | main |
| R2-8 | D-6 | Th 1.1 demande la forme « et peut empêcher » de Bvm | **RETENU** | Plus faible que Bvm, elle suffit à S1, puisque PM y est. Elle est donc la prémisse la plus juste pour cette route | main |
| R2-9 | D-7 | Mo 3 | **MODIFIÉ** | « Les routes S2 et S3 et leurs deux sœurs passent » n'est vrai que si « sait que c'est un mal » s'encode par `Connaît` et `Ma`. Avec un terme à part, S2 et S1 tombent sous KM (a) (partie F, M8-8) | main |
| R2-10 | D-8 | V, correction 11 ; Na, Th, Mo, Sc contre le miroir | **MODIFIÉ** | Partie A.4 | main ; repris (V) |
| R2-11 | D-9 | Sc 2.7 : aucune prémisse de plus | **MODIFIÉ** | Mon erreur : « elle fait apparaître une prémisse de plus ». Dire que « tort » suppose un devoir explicite une présupposition du mot ; aucune preuve de T102 ou T103 ne gagne de prémisse. Le camp « aucun trouvé » reste sous M8-7 (a) ; celui que j'écrivais ne vaut que sous (b), NON CONTRÔLÉ (V) | main |
| R2-12 | D-10 | V, correction 2 ; Th 2 | **MODIFIÉ** | Partie A.5. Mon erreur : écrire de Req_K qu'elle « en rend moins » contredisait « Req n'entraîne aucune des deux » deux lignes plus bas | main ; repris (V) |
| R2-13 | D-10, D64 | V, correction 3, sur le modèle de Mo-2 | **RETENU** | La clause « Exclut : qu'un bien qui existerait sans ce mal le compense. » est fausse : dans `{g, c, d} / {g, c, d} / {g}`, `d` existe là où `c` n'est pas un mal, et le compense | main |
| R2-14 | D-14 | Na 5, Sc 2.2 : une équivalence écrite d'un seul côté | **MODIFIÉ** | Ils ont raison. ¬Mc équivaut à « `G` et Ign » ; ¬Nk à « `¬G` et Savc » ; ¬SG à « `¬G` et Exm » ; ¬SG_S à « `¬G` et Exs ». Même forme, `A → ¬B`. Les quatre s'écrivent, ou aucune | main |
| R2-15 | D-15, E-14 | Sc 2.1 ; Na, Ne, Mo, Th sur le compte | **MODIFIÉ** | Partie A.6. Mon erreur : « le compte des prémisses vides étant défavorable à la route de T98 » traite un compte comme une mesure | main |
| R2-16 | D-19 | Ne 3 | **MODIFIÉ** | Ajouter sa phrase : « S'il tient Cnst, aucun être nécessaire n'est cause directe d'un contingent, et Om_A comme Om_C sont perdues dès qu'un contingent existe. » Preuve : par Cnst et FE, ce qu'un être nécessaire cause existe partout, donc n'est pas contingent ; Om_C demande le contraire | main |
| R2-17 | D-20 et D-23 | Sc 2.4 | **RÉSOLU** | Mon erreur : avoir ajouté au refus de VM « ou il veut que ce mal cesse, non qu'il n'ait jamais été ». Un refus est la négation nue ; le reste est une réponse possible, et va parmi les réponses (I-2) | main |
| R2-18 | D-21 | Sc 2.8 : deux remèdes, aucun choisi | **MODIFIÉ** | Deux routes, chacune avec son constat (partie A.7) | main |
| R2-19 | D-21, D-24, 3.2 | V, correction 6 : Lim_Ve à l'envers | **MODIFIÉ** (D-22 et partie 3.2) | Mon erreur : avoir donné Lim_Ve au nécessitarisme impersonnel. `G`, Exm, VM et Lim_Ve donnent « un être nécessaire est quelqu'un » : par Exm et VM il veut quelque chose, par Lim_Ve ce qui veut est quelqu'un. L'impersonnel n'en tire que la contraposée | main |
| R2-20 | D-23, critère | Ne 5 retire Ne-3 ; Th, Na, Sc, Mo pour le critère de M7 | Le point reste à l'arbitrage ; Ne-3 **RETIRÉE par son auteur** | Partie F. Un fait nouveau, de Ne : « Il suffit alors de mettre un refus dans sa thèse pour qu'il ne coûte rien » | texte |
| R2-21 | D-23, texte | Sc 2.5 : j'ai employé le critère que je renvoyais | **RETENU** | Écrire « « Coût métaphysique sous `¬G` : nul » est à retirer » supposait un critère. Sous celui de M7, le texte est « déjà compté » ; sous celui de Ne-3, « nul ». Les deux branches sont en C-29 | texte |
| R2-22 | D-24 | Na 5, Th 2, Sc 2.9, Mo 7 | **MODIFIÉ** ; le mot reste à l'arbitrage | Le texte de Sc-16, « qui ne le veut pas réparé », parle de réparer, et D63 parle d'exister : il ne vaut qu'à la ligne du tort. Quand `¬Veut` est affirmé, « rien ne dit » est trop faible | main |
| R2-23 | 3.2, refus de KM_e à Eff_e | Na 5 : « ou ne veut pas que cet état ne soit pas » | **RETENU** | « ne veut pas qu'il cesse » parle du temps, que le cadre n'a pas (D-20) | main |
| R2-24 | 3.2, camps | V, corrections 7 à 10 | **RETENUES** | KM_P gagne un camp `¬G` ; Nat_s et Grt_K, un camp `G` ; Exch, un camp `¬G` ; Imm_F et Kall_P : « exclue par la forme » | repris (V) ; main pour le lemme et pour Nat_s, Grt_K |
| R2-25 | D-18 | Mo 4 : « l'appui de Np » | **MAINTENU** | Déjà retiré par D-18 ; Mo dit la même chose de son côté : il tient Np sans appui | texte |
| R2-26 | D-16, colonne « Sœur écrite ? » | Sc 3 : elle suit un critère que D-15 retire | **RETENU** | La colonne est remplacée par la partie C | main |

**Non contestées, MAINTENUES** : D-11, D-12, D-13, D-16 (camps complétés par R2-24), D-17, D-25, D-26, D-27, D-28, D-29. **Aucune décision n'est retirée en entier.** Sont retirées des clauses, nommées ci-dessus : le remplacement de 𝔑★ (D-2), H4_V dans S1 et la route de Pont_BV (D-6), la seconde moitié du miroir (D-8), « une prémisse de plus » (D-9), l'ordre entre Req et Req_K (D-10), « défavorable » (D-15), l'ajout au refus de VM (D-20), le camp de Lim_Ve (D-22).

#### A.2. Le modèle à quatre choses, et 𝔑★

Deux textes s'opposaient. Le vérificateur : « Il a la valeur de 𝔑★ sur 117 énoncés du module et sur tous ceux du tour 2. » Le sceptique : « Que toute chose qui souffre soit mauvaise est vrai dans 𝔑★, faux dans les deux remplaçants ». **Les deux sont vrais** : ils ne parlent pas des mêmes énoncés.

| Énoncé | 𝔑★ | Quatre choses, `d → e` | Quatre choses, `g → e` dans `r` | Contrôle |
|---|---|---|---|---|
| Ce que T97 (b) affirme | vrai | vrai | vrai | main ; repris (V) pour les deux premiers |
| Sm, « s'il existe une chose qui souffre, il existe une chose mauvaise » | vrai | vrai (`e`) | vrai (`e`) | main |
| Toute chose qui souffre est mauvaise | vrai (`c`) | faux (`d` est bon) | faux | main |
| Tr_K, « toute cause d'une chose qui a `Q` a `Q` » pour la connaissance | faux (`d` cause `c`, qui connaît, sans rien connaître) | vrai | vrai (seul `i` connaît parmi ce qui est causé, et `g` connaît) | main |
| KM_e, PM_e, VM_e sous S, tels quels | faux | faux | faux, rien n'étant posé sur l'état | repris (V) ; main pour le troisième |

- **Conforme** : le modèle à quatre choses est un modèle du cadre et tient tout ce que T97 (b) affirme.
- **Non conforme à ce que j'en disais** : « aucune valeur ne change » est faux hors des énoncés encodés. Et `d → e` fait de la victime la cause du mal : l'illustration dirait une chose que personne ne soutient. La variante du sceptique, `g → e` dans `r`, l'évite et garde les énoncés de T97 (b) : `Om_C` et Cnst y ont déjà leur valeur par `s3` et par `g → d`, `Nat` et `Lib` ne lisent que `Choisit` (**main** ; les 117 énoncés du vérificateur n'ont pas été relancés sur elle : NON CONTRÔLÉ).
- **Ce que la variante ne dit pas** : rien n'y lie `e` à la souffrance de `d` (Sc 3). Une légende doit le dire.
- **Décision.** 𝔑★ **reste le témoin** de T97 (b). Le modèle à quatre choses, avec `g → e`, est donné à côté comme illustration, où victime, ignorant et mal sont trois choses. Si T97 (b) doit parler de souffrance, y ajouter « sait » et « peut » sur l'état : KM_e et PM_e deviennent vraies et VM_e reste fausse (repris, V).

#### A.3. S1 et la route de Pont_BV

- **L'erreur est de moi.** Th-6 écrivait « bon dans `r` ». En passant à H4_V, qui dit seulement « bon dans une situation au moins », j'ai rendu les deux routes non valides.
- **Contre-modèle** (V, refait à la main) : `{b} / {b}` ; dans `r`, `Mauvais(b)`, `Connaît(b, b)`, `Peut(b, b)`, `Choisit(b, u)` ; dans l'autre situation, `Bon(b)`. `b` n'est pas bon dans `r` : Pont_BV et Bvm y sont vraies à vide, `Veut` est vide, Eff est vraie, et `G` aussi.
- **Texte juste.** S1 : Exm, KM, PM, « tout être nécessaire est bon dans `r` », Bvm, Eff ⊢ `¬G`. Preuve : soit `y` mauvaise (Exm) et `g` nécessaire ; `g` connaît `y` et peut l'empêcher ; il est bon dans `r`, donc il veut qu'elle n'existe pas (Bvm, ou sa forme « et peut empêcher ») ; Eff l'exclut. Sans la clause « bon dans `r` », la route donne encore « aucun être nécessaire n'est bon dans `r` ».
- La réserve vaut aussi pour la route sur l'état que Mo écrit avec H4_V.
- **Sert.** La correction, prise seule, sert `G` ; la forme juste, inscrite, sert `¬G`. Les deux vont ensemble.

#### A.4. `Laisse` et son miroir

- **Prémisses.** KM, PM et Eff suffisent : par KM et PM il connaît et peut, par Eff il ne veut pas. `G` et Exm n'évitent que le cas vide (**main**).
- **Le miroir était faux en partie.** Reste : sous `¬G`, nul être nécessaire ne laisse le mal. Sont retirées « et rien n'en rend compte non plus » et l'excuse « ce n'est un coût que pour qui demande un compte », que Na nomme ainsi : « La dernière clause est une excuse. »
- **Contre-modèles** (**main**). Un mal causé sous `¬G` : `{w, c} / ∅`, `w → c`, `Mauvais(c)`. Un mal laissé sous `¬G` : `{c, v} / ∅`, `Mauvais(v)`, `Connaît(c, v)`, `Peut(c, v)`, `Veut` vide (Mo 4).
- **Contre Mo aussi** : son texte « sous `¬G`, s'il est laissé, il l'est par des contingents » est faux en général. `{a, w, c} / {b, w}`, `a → w` dans `r`, `b → w` dans l'autre, `Mauvais(c)`, `Connaît(w, c)`, `Peut(w, c)`, `Veut` vide : `¬G`, et `w`, qui laisse `c`, existe partout ; il n'est pas nécessaire parce qu'il est causé (**main**).
- **Texte définitif du miroir** : « sous `¬G`, nul être nécessaire ne laisse le mal, et aucun n'en rend compte ; ce mal peut avoir une cause, et une chose qui n'est pas nécessaire peut le laisser ; ce qui l'explique reste à dire ».

#### A.5. `Req`, Req_m, Req_K

- Req_m entraîne les deux autres (**main**, par la définition). Req et Req_K ne s'entraînent dans aucun sens (**main**) :
  - `{a, b} / {a, b}`, `Bon(a)`, `Empo(a, b)`, `Mauvais(b)` dans `r` seulement : `b` n'est pas gratuit avec Req (`b` accompagne `a` partout), et l'est avec Req_K (dans l'autre situation, `a` existe et rien n'est mauvais).
  - `{a, b} / {a}`, même `r`, `Mauvais(a)` dans l'autre : `b` est gratuit avec Req, et ne l'est pas avec Req_K.
- Texte : « Req et Req_K ne se comparent pas ; seule Req_m se compare aux deux. » (V). Th 2 ajoute la condition où l'ordre revient : « sauf si ce qui est mauvais l'est partout où il existe ».
- **Sous S, T et E**, `Req(y, z)` demande que la victime existe, non qu'elle souffre. `{g, c, d} / {g, c, d} / {g}`, `Souffre(c)` dans `r` seulement, `Bon(d)`, `Empo(d, c)` : Req compense la souffrance de `c` par `d`, alors que `d` existe ailleurs sans que `c` souffre ; Req_m ne la compense pas (**main**). Suite en I-1.

#### A.6. « À la même mesure »

- **Ce qui est retiré.** Le compte des prémisses, vides ou non, comme colonne de force. Il change avec la façon d'écrire : KM, PM, VM et Eff ensemble équivalent à AG et Eff, où AG dit « s'il existe un être nécessaire, rien n'est mauvais » ; et SG s'écrit aussi en plusieurs énoncés tous vrais si `G` (Sc 2.1 ; **main** pour la première équivalence : sous Exm et `G`, les quatre se contredisent ; sinon les trois ponts sont vrais à vide).
- **Ce qui reste.** L'information est juste, et le vérificateur la maintient sans juger de la force. Elle entre comme réponse par oui ou non : toutes les prémisses, hors constat, sont-elles rendues vraies par la conclusion ?
- Th, Na et Mo demandaient le compte à côté de « même constat ». Le compte n'apprend rien que la réponse par oui ou non ne dise, et invite à additionner : je ne le garde pas.
- **E-14 est close**, sur le texte du sceptique, qui ne sert aucun camp trouvé puisqu'il pose les mêmes questions aux deux routes : « « À la même mesure » veut dire : les mêmes questions posées aux deux routes. Partent-elles du même constat ? Sont-elles valides ? Leurs prémisses, hors constat, sont-elles toutes rendues vraies par la conclusion, oui ou non ? Laquelle est établie, et par quoi ? Qu'affirme qui la refuse ? Aucun compte de prémisses n'entre dans la mesure. Quand seule la première question est posée, on écrit « du même constat ». »

#### A.7. PM : deux routes, non deux remèdes au choix

- PM non bornée, avec Exm : T98 telle quelle. Elle demande de pouvoir empêcher aussi un mal qui existe partout.
- PM bornée aux contingents, avec Cm : valide (un mal contingent `y` ; `g` le connaît, peut l'empêcher, le veut absent ; Eff l'exclut). Bornée avec Exm seule, elle ne l'est pas : modèle 1, `Mauvais(a)`, `Connaît(a, a)`, `Veut(a, a)`, `Peut` vide (**main** ; Sc 2.8).
- Qui refuse Cm affirme : tout mal de `r` existe dans toute situation. Qui refuse PM non bornée peut n'affirmer que l'impuissance sur ce qui ne peut manquer. Les deux refus s'écrivent.

### B. Incompatibilités entre corrections

| N° | D'un côté | De l'autre | État |
|---|---|---|---|
| I-1 | D-1 : sous S, T et E, les ponts parlent de l'existence de la victime | D-10 : garder `Req`, Req_m et Req_K côte à côte, sous toute lecture | **Résolue sur le fait** : sous S, T et E, seule Req_m parle de l'état (A.5). **À l'arbitrage sur la suite**, en M8-4. Sc 2.3 : « `Req` cède la place à Req_m. Req_K reste à côté ». Th 1.9 : « **Les accepter ensemble, à côté de `Req`.** » |
| I-2 | D-20 : ajouter au refus de VM « ou il veut que ce mal cesse » | D-23 : un refus est la négation de l'énoncé, rien de plus | **Résolue.** Le refus de VM est nu ; « il y mettra fin » passe parmi les réponses, avec T100 et Lj |
| I-3 | D-10 : Req_K « en rend moins, et sert `G` » | D-10 : « Req n'entraîne aucune des deux » | **Résolue** : la première phrase est retirée |
| I-4 | D-2 : remplacer 𝔑★ | D-3 : liste des énoncés faux « dans 𝔑★ » | **Résolue** : 𝔑★ reste le témoin, la liste garde son sujet |
| I-5 | D-4 : deux sens de `Veut` | D-8 et D-24 : `Laisse` et « n'a pas voulu » emploient `¬Veut` sans dire lequel | **Suit D-4.** Deux textes de Sc 2.9, selon le sens : « *et rien ne dit s'il voulait qu'elle ne soit pas* » ; « *et il n'a pas voulu qu'elle ne soit pas* ». Branches en C-7 |
| I-6 | D-15 : plus de mention de motif, ni de sœur « trouvée » sans critère | 3.2 : colonne « Sœur écrite ? » avec « non, à demander » | **Résolue** : la partie C remplace la colonne |
| I-7 | D-15 : aucun compte ne sert d'argument | D-6 : « Leur nombre n'ajoute rien. » ; D-15 : « défavorable » | **Résolue** : la phrase de D-6 tient, celle de D-15 tombe |
| I-8 | D-23 : le critère va à l'arbitrage | D-23 : « « Coût métaphysique sous `¬G` : nul » est à retirer » | **Résolue** : deux branches (C-29) |
| I-9 | D-24 : « qui ne le veut pas réparé » pour `¬Veut` | D63 : `Veut` porte sur l'existence | **Résolue** : ce mot va à la seule ligne du tort, avec `Répare` |
| I-10 | D-14 : ¬Mc équivaut à « `G` et Ign » | T103 (b) et T65 (d) : rien d'écrit pour Nk et SG | **Résolue** : les quatre équivalences |
| I-11 | D-9 : « à M8-7 (b), écrire ce camp au lieu de « aucun » » | D-9 : « elle fait apparaître une prémisse de plus » | **Résolue** : le camp ne vaut que sous (b) ; aucune prémisse de plus |

### C. L'asymétrie, état final

#### C.1. Chaque route et sa sœur

Quatre états, d'après le vérificateur. **Trouvée** : la sœur part d'un énoncé proposé pour lui-même. **Formelle seulement** : sa seconde prémisse n'est que « si `¬G`, le contraire du constat ». **Exclue par la forme** : aucune route vers `G` ne peut employer la prémisse. **Non trouvée** : dans la borne dite. La table ne dit pas laquelle est croyable.

| Route vers `¬G` | Même constat ? | Sœur vers `G` | État de la sœur |
|---|---|---|---|
| T98 : Exm, KM, PM, VM, Eff | oui | Exm, SG (T65 (d)) | trouvée |
| Sur l'état : Exs, KM_e, PM_e, VM_e, Eff_e | oui | Exs, SG_S | trouvée |
| S1, et Pont_BV, avec « bon dans `r` » | non | « Une chose bonne sait qu'une chose qui existe est un mal. » (Bcm), Bvm, « rien de bon ne veut l'absence d'un mal » si `¬G` | trouvée ; elle emploie Bvm, comme S1 |
| T99 : Grt, KM, PM, Vg, Eff | non (contraire) | Bpg, Grt_sans | trouvée ; de Grt même, Grt et SG donnent `G` |
| T100 : Nat, KM, PM, Vl, Eff | non | Exch, Nch | trouvée ; Nat et SG aussi |
| La même avec Nat_s, Vl_s | oui | Nat_s, « si `¬G`, Lib_s » | formelle seulement |
| T101 : H3_C, Lim_C1c, PMM, Mm | non (contraire) | Mxr, Nmx | trouvée |
| La même avec PMM_c, Mm_c, Lim_C2, Pn_i | non (contraire) | ¬PMM_c, « si `¬G`, PMM_c » | formelle seulement |
| T99 avec Grt_K, Vg_K | oui | Grt_K, « si `¬G`, Bpg_K » | formelle seulement |
| T102 (a) : Irr, Rpr | non (contraire) ; oui pour la troisième | Rpa, Irr_sans ; Exl, SG_T ; Irr, « si `¬G`, Rpa » | trouvées, trouvées, formelle |
| T103 (a) : Ign, Mc | non : Savc est plus faible qu'Ign | Savc, Nk (T103 (b)) | trouvée ; Ign et Nk aussi, puisque Ign entraîne Savc |
| Ign_c, Mc_c | non | Excr, Ncr | trouvée ; Ncr n'a pas de motif, son auteur le dit |
| S2 : Exm, KM, PM, Pem, Nmq | non | Cpe, Pem, Sans_E | trouvée |
| S3 : Dme, KM, PM, Vg, Eff, Cmp | oui (Dme) | Dme, Sans_E | trouvée |
| T104 (a) : Om_U | sans constat | Pier | contenue dans `G`, comme Om_U l'est dans `¬G` |
| T105 (a) : Kall, Imm_K, Lim_K1o, un contingent | oui | un contingent, « si `¬G`, tout ce qui existe est inévitable » (V-13) | formelle seulement ; L7 n'en est pas une |
| T105 (b) : H3_C, Imm_C, Lim_C1c, Lim_C2 | non | Exch, Nch | trouvée |
| T106 : Bn, Lo, Mér | non | Exlo, Nlo | trouvée |

- **D'autres paires vers `G`, sans route jumelle vers `¬G` au même constat** : Exj et Njo ; T102 (b), Exl, Rpa, Rpn. Le miroir de forme d'Exj et Njo, « si `N`, rien ne jouit », n'est proposé par personne.
- **Contre un être nécessaire qui serait quelqu'un, non contre `G`.** Routes C-1 à C-4 du nécessitariste et Ne-2. Pendants : Exm et SG_P pour C-1 et Ne-2 ; pour C-2 et C-4, il propose des sœurs de motif : « ce qu'un être nécessaire cause là et non partout, il le connaît là » et « ce qu'un être nécessaire cause là et non partout, il vise quelque chose en le produisant » (Ne 2.5). Elles demandent `G`, H2_d et un contingent.
- **Le lemme** (V ; refait à la main). « Un énoncé vrai dès que `¬G` n'est jamais une prémisse nécessaire d'une route vers `G` ». Preuve : si les autres prémisses ne donnaient pas `G`, il y aurait un modèle de `¬G` où elles sont vraies, et l'énoncé y serait vrai aussi. **Exclus par la forme** : Imm_F, Kall_P, Vl_s, Vg_K, Mm_c. Les sœurs de motif du nécessitariste n'y contredisent pas : elles n'emploient ni Imm_F ni Kall_P.
- **Le lemme a son miroir** (**main**, même preuve) : un énoncé vrai dès que `G` n'est jamais une prémisse nécessaire d'une route vers `¬G`. Donc SG_S, Nk, Nch, Nmx, Nlo, Njo, Irr_sans, Grt_sans, Sans_E et Ncr sont exclues de l'autre côté. L'écrire des deux côtés, ou d'aucun.
- **Non trouvé, dans la borne dite** : un camp contraire pour Lim_Ve et Lim_Ré, avec trois énoncés antérieurs au plus. Aucune recherche au-delà.
- **Sans constat du tout** : Irr_sans avec SG_T donnent `G` ; Grt_sans avec SG aussi ; de l'autre côté, « si `G`, Irr » avec Rpr donnent `¬G` (**main** : dans chaque paire, la seconde contredit la première sous l'hypothèse commune).

#### C.2. Ce que les rectifications déplacent, sans total

- **Vers `¬G`** : l'argument de la souffrance s'écrit sur l'état ; S1 s'écrit avec « bon dans `r` » et la forme juste de Bvm ; PM bornée devient plus facile à accorder ; KM_P et Exch gagnent un camp ; la forme d'évidence, si elle est inscrite (F, M8-6).
- **Vers `G`** : H4_V ne suffit pas à S1 ; sous KM (a), S1 et S2 tombent si « sait que c'est un mal » est un terme à part ; Nat_s et Grt_K gagnent un camp ; la sœur de Bvm s'écrit.
- **Vers `¬G` encore** : la phrase de Na-4 ne couvre plus T102 et T103, dont les motifs restent donc distincts de celui de T98.
- **À la charge de qui suspend** : suspendre chaque prémisse une à une ne suffit pas quand leur conjonction donne une conclusion ; le sceptique l'écrit de lui-même (Sc 6).
- **Mes erreurs** ne vont pas toutes du même côté : H4_V et Lim_Ve allaient l'une vers `¬G`, l'autre vers l'être impersonnel ; « défavorable » allait contre `¬G`, et « une prémisse de plus » vers `G`.

### D. Corrections définitives, pour le formalisateur

Dans cette partie, les guillemets donnent le texte à écrire ; il vient des membres ou du vérificateur, sauf les phrases de liaison, qui sont de moi. « Texte de V-n » renvoie à [tour1, vérificateur](tour1/verificateur.md), « Corrections demandées au mot près ». « ARBITRAGE » : écrire selon la décision ; les deux branches sont données et je n'en choisis aucune. « UTILISATEUR » : ne pas inscrire avant son accord. « Sert » dit ce que la correction, prise seule, déplace.

#### D.1. `definitions.md`

| N° | Cible | Texte ou forme exacte | D'où | Sert | Dépend de |
|---|---|---|---|---|---|
| C-1 | D60 ; D66, D67, D68 | D60 : « Sous S, T et E, `Ma(x)` désigne ce qui subit ou se trompe. Les ponts de T98 à T100 y parlent de son existence, non de son état. `Ma` est une lettre : un énoncé lu sur la souffrance n'est pas le même énoncé lu sur le mal. Sous M, le même défaut paraît quand la chose mauvaise est quelqu'un. » À D60, D66, D67 et D68 : une ligne « **Symétrie.** », qui donne la valeur de la définition au modèle 1 et au modèle 2 nus | D-1, D-23 | `G` sans C-8 ; les deux avec | rien |
| C-2 | D61, D65 | D65 : texte de V-14 ; ajouter « à aucun moment de `r` » à D65 et à l'énoncé d'Irr. D61 et D65 : « Le mot suppose que quelque chose est dû à quelqu'un ; aucun énoncé du module ne le dit, et aucune preuve ne s'en sert. Qui nie tout devoir tient `¬Faute` à vide. » | D-9, D-14, D-20 | aucun camp trouvé | M8-7 pour le camp : sous (b) seulement |
| C-3 | D63 | **Branche (a)** : « `Veut` a deux lectures : vouloir tout compte fait, et désirer. Le module n'en élit aucune. Dans une route, `Veut` a le même sens dans toutes les prémisses. » **Branche (b)** : la définition fixe un seul des deux sens, et dit laquelle de VM ou d'Eff y perd son motif | D-4 | (a) : une perte d'appui pour l'une des deux prémisses, donc `G` ; (b) : idem | ARBITRAGE, D-4 |
| C-4 | D64 | « En clair : aucun bien plus grand ne l'exigeait. » ; « `Req(y, z)` : `y` accompagne `z` partout ; ce n'est pas un besoin » ; « compenser un mal n'est pas être en droit de le laisser » ; à la place de la clause « Exclut » : « Exclut : qu'un bien qui existe quelque part sans cette chose la compense. N'exclut pas qu'un bien la compense alors qu'il existe ailleurs avec elle sans qu'elle y soit un mal : c'est ce que change Req_m. » | D-8, D-10, R2-13 | aucun camp trouvé pour la glose ; la clause corrigée montre une porte ouverte à `G` | rien |
| C-5 | D64, à la suite | Req_m := `□(E(z) → E(y) ∧ Ma(y))`. Req_K := `□(E(z) → ∃y′ Ma(y′))`. « Req et Req_K ne se comparent pas ; seule Req_m se compare aux deux. » Prix de Req_K : « Un seul bien qui demande un seul mal couvrirait tous les maux qu'il dépasse, le surplus compris. » Prix de Req_m : elle demande que ce soit partout un mal, non seulement une chose. **Sous S, T et E, branche 1** : les trois restent, avec « seule Req_m parle de l'état ». **Branche 2** : « `Req` cède la place à Req_m », Req_K à côté | D-10, I-1 | Req_m : `¬G` ; Req_K : `G` ; les deux ensemble : les deux | ARBITRAGE, M8-4 |
| C-6 | D67, titre et texte | « Invariance d'une situation à l'autre, et simplicité ». Ajouter Imm_F et Lim_F2 (textes en C-18) | D-19, D-20 | titre : aucun camp ; Imm_F : contre un être nécessaire qui vise | rien |
| C-7 | après D63, abréviation ; `resultats.md`, T98, corollaire | `Laisse(x, y) := E(y) ∧ Connaît(x, y) ∧ Peut(x, y) ∧ ¬Veut(x, y)`. « KM, PM, Eff : tout être nécessaire laisse chaque chose mauvaise de `r`. `G` et Exm n'évitent que le cas vide. » Miroir : texte d'A.4. **Si D-4 (a)** : dire que le corollaire n'a que le sens de « vouloir » employé dans Eff. **Si D-4 (b)** : le sens fixé | D-8, V 11 | corollaire : `¬G`, par la charge nommée ; miroir : les deux | suit D-4 |

#### D.2. `hypotheses.md`, à inscrire

Aucune n'est admise. Le signataire est celui de la partie E ; « signée de personne » s'écrit tel quel.

| N° | Hypothèse | Texte | Qui la refuse affirme | Camp, avec quoi | Signée |
|---|---|---|---|---|---|
| C-8 | **KM_e, PM_e, VM_e, Eff_e** (réunit KS, PS, VS, FS, et les ponts corrigés de Mo-1) | Sous S : « Si `N`, tout être nécessaire sait, de chaque chose qui souffre, qu'elle souffre. » ; « Si `N`, tout être nécessaire peut empêcher que souffre chaque chose qui souffre. » ; « Si `N`, tout être nécessaire veut que ne souffre aucune des choses qui souffrent. » ; « Aucun être nécessaire ne sait qu'une chose souffre, ne peut l'empêcher et ne veut qu'elle ne souffre pas, quand elle souffre. » Sous M, T, E : le même schéma | un être nécessaire existe, et ignore cet état, n'y peut rien, ou ne veut pas que cet état ne soit pas ; pour Eff_e, il a les trois et l'état demeure. Chacun de ces refus donne `G` à lui seul, par sa forme | `¬G`, avec Exs | KM_e, PM_e, Eff_e : Th, sans appui, sous M et S. VM_e : personne |
| C-8 | **SG_S** (réunit Souf_sans ; de même SG_T, SG_E) | « S'il n'existe aucun être nécessaire, rien ne souffre. » | aucun être nécessaire n'existe, et une chose souffre ; ce refus donne `¬G` à lui seul | `G`, avec Exs | personne |
| C-9 | **Bvm** | « Ce qui est bon veut que n'existe aucun mal qu'il connaît. » | une chose bonne connaît un mal et ne le veut pas absent | `¬G` par S1, avec « bon dans `r` » ; `G` par sa sœur | personne |
| C-9 | **Bvm, forme « et peut »** (sans nom ; le formalisateur en donne un) | « ce qui est bon veut que n'existe aucun mal qu'il connaît **et peut empêcher** » | une chose bonne connaît un mal, peut l'empêcher, et ne le veut pas absent | `¬G`, dans S1, à la place de Bvm. Dans la sœur, il faut alors « une chose bonne connaît un mal et peut l'empêcher » : avec Bcm seule, `{a, c} / ∅`, `Bon(a)`, `Mauvais(c)`, `Connaît(a, c)` la défait (**main**) | personne |
| C-9 | **Bcm, Vm_sans** (sœur de Bvm) | « Une chose bonne sait qu'une chose qui existe est un mal. » ; « S'il n'existe aucun être nécessaire, rien ne veut qu'un mal n'existe pas. » La forme du vérificateur, plus faible, suffit : « s'il n'existe aucun être nécessaire, rien de bon ne veut l'absence d'un mal » ; l'inscrire de préférence, la première n'étant qu'une variante | rien de bon ne sait qu'une chose est un mal ; aucun être nécessaire, et une chose (bonne) veut qu'un mal n'existe pas | `G`, avec Bvm | personne |
| C-10 | **Pont_BV** | « ce qui, dans `r`, est bon et y choisit quelque chose veut que n'y existe aucune chose mauvaise » ; pendant : « ce qui, dans `r`, est mauvais et y choisit quelque chose veut que n'y existe aucune chose bonne » | une chose est bonne, choisit, et ne veut pas qu'un mal n'existe pas | `¬G`, avec « bon dans `r` » (et non H4_V), un choix dans `r`, Exm, KM, PM, Eff. Le pendant conclut aussi `¬G` | personne |
| C-11 | **KM_P, PM_P, VM_P, VM_B, Cm** | « tout être nécessaire qui est quelqu'un connaît chaque chose mauvaise de `r` » ; « il peut empêcher chacune qui est contingente » ; « tout être nécessaire qui est quelqu'un veut qu'aucune chose mauvaise de `r` n'existe » ; « s'il est de plus bon dans `r`, il veut qu'aucune n'existe » ; Cm : une chose mauvaise de `r` est contingente | un être nécessaire est quelqu'un (et bon), et ne connaît pas, ne peut pas, ou ne veut pas ; pour Cm, tout mal de `r` existe partout | contre un être nécessaire qui est quelqu'un (route C-1 du nécessitariste), ou quelqu'un et bon (Ne-2) ; **KM_P : aussi `¬G`**, avec K_dep, H3_C et Exm | KM_P, PM_P, Cm : Th, sans appui. VM_P, VM_B : personne |
| C-11 | **SG_P** | « Si aucun être nécessaire n'est quelqu'un, rien de ce qui existe dans `r` n'est mauvais. » | il n'existe aucun être nécessaire qui soit quelqu'un, et une chose est mauvaise | un être nécessaire qui est quelqu'un, avec Exm, Grt, Nat ou Cm | personne |
| C-12 | **Nat_s, Lib_s, Vl_s** | Nat_s : « une chose mauvaise n'est ni choisie par un contingent, ni issue, par une suite finie de causes, d'une chose qu'un contingent choisit ». Lib_s : la négation de Nat_s. Vl_s : « si `N`, tout être nécessaire veut que n'existe aucun mal tel que Nat_s le décrit » | Nat_s : « derrière chaque mal, directement ou par ses causes, un contingent a choisi » ; Vl_s : « un être nécessaire existe et ne veut pas empêcher un mal qu'aucun choix n'amène » | Nat_s : `¬G` avec KM, PM, Vl_s, Eff ; **et `G`** avec SG, puisqu'elle pose un mal. Vl_s : `¬G`. Sœur formelle : « si `¬G`, Lib_s » | personne |
| C-13 | **Grt_K, Bpg_K, Vg_K** | Grt, Bpg et Vg avec Req_K à la place de Req ; de même avec Req_m | Grt_K : « pour chaque mal, un bien existe, plus grand, qui ne va jamais sans quelque mal » (Bpg_K) ; Vg_K : un être nécessaire existe et ne veut pas empêcher un mal que nul bien ne demande | Grt_K, et Grt sous Req_m : `¬G` avec KM, PM, le Vg de même forme, Eff ; **et `G`** avec SG. Sœur formelle : « si `¬G`, Bpg_K » | personne |
| C-14 | **PMM_c, Mm_c** | « pour toute chose contingente qui existe dans une situation, une chose contingente existant dans une situation l'emporte sur elle » ; « si `N`, aucune chose contingente qui peut exister ne l'emporte sur ce qu'un être nécessaire choisit » | « une chose contingente n'est dépassée par aucune autre » ; « un être nécessaire choisit moins que ce qui se pouvait » | `¬G`, avec H3_C, Lim_C1c, Lim_C2, Pn_i. Sœur formelle : « si `¬G`, PMM_c » avec la négation de PMM_c | personne |
| C-15 | **Exch, Nch** (Nch réunit Chx_sans) ; **Mxr** (la négation de PMM), **Nmx** ; **Exlo, Nlo** ; **Exj, Njo** | « une chose contingente choisit » ; « s'il n'existe aucun être nécessaire, aucune chose contingente ne choisit » ; « une chose existe sur laquelle rien de ce qui peut exister ne l'emporte » ; « s'il n'existe aucun être nécessaire, PMM » ; « une chose est louable d'être bonne » ; « s'il n'existe aucun être nécessaire, rien n'est louable d'être bon » ; « Une chose jouit » ; « s'il n'existe aucun être nécessaire, rien ne jouit » | aucun contingent ne choisit ; tout est dépassé ; rien n'est louable d'être bon ; rien ne jouit. Pour chaque « si `¬G` » : aucun être nécessaire, et le constat est vrai ; ce refus donne `¬G` à lui seul | chaque paire : `G`. **Exch : aussi `¬G`**, avec Cnst et Om_A ou Om_C. **Nch** : aussi `G` avec Exm (ou Grt) et Lib | Exj : Ne et Mo, sans appui. Les autres : personne |
| C-16 | **Irr_sans, Grt_sans** | « S'il n'existe aucun être nécessaire, un tort au moins reste sans réparation. » ; « s'il n'existe aucun être nécessaire, un mal au moins est gratuit » | aucun être nécessaire n'existe, et tout tort est réparé ; ou nul mal n'est gratuit | `G`, avec Rpa ; avec Bpg. Ajouter : « Avec SG_T, Irr_sans donne `G` sans constat ; avec SG, Grt_sans aussi. De même, « si `G`, Irr » et Rpr donnent `¬G`. » | personne |
| C-17 | **Lim_Ve, Lim_Ré** | « Dans toute situation, ce qui y existe et veut qu'une chose n'existe pas y connaît, y choisit ou y vise. » ; « De même pour `Répare(z, w)`. » | un être qui n'est pas quelqu'un veut, ou répare | **Un être nécessaire personnel** : Lim_Ve avec `G`, Exm, VM ; Lim_Ré avec Exl, Rpa, Rpn. Qui tient qu'aucun être nécessaire n'est quelqu'un a la contraposée. « Limites de sens, non raisons. » Camp contraire : non trouvé avec trois énoncés au plus | les deux : Ne, sans appui |
| C-18 | **Imm_F, Lim_F2, Kall_P** | « Ce qu'un être nécessaire vise dans une situation, et en produisant quoi, il le vise dans toute situation. » ; « Si `Vise(x, y, z)` dans `s`, `x` existe dans une situation où il n'est pas cause, directe ou par intermédiaires, de `y`. » ; « Tout être nécessaire qui connaît quelque chose connaît, dans toute situation, tout ce qui y existe. » | ce qu'un être nécessaire vise change d'une situation à l'autre ; une chose est partout cause de ce qu'elle vise en le produisant ; un être nécessaire connaît quelque chose et ignore une chose qui existe | contre un être nécessaire qui vise, ou qui connaît (routes C-4 et C-2 du nécessitariste) ; Imm_F et Lim_F2, aussi `¬G`, avec Lim_F1c, H3_F et les compléments de V. Sœur : « exclue par la forme » pour Imm_F et Kall_P, et non « à demander » | personne |
| C-19 | **Lj_n, Lj_t** | « Grt n'est pas établie ; ne pas voir de bien n'est pas voir qu'il n'y en a pas. » ; « nous ne pouvons pas juger des raisons qu'aurait un être nécessaire. » Coût de Lj : « et Exb et Exm » à la place de « et l'appui de Np » | le défaut d'appui tranche ; nous pouvons juger de ses raisons | Lj_n : aucun. Lj_t : contre Grt, et contre tout appui tiré du bien que nous jugeons | Lj_n : les cinq. Lj_t : personne |
| C-20 | **Sœurs de motif** (Ne 2.5 ; sans nom) | « ce qu'un être nécessaire cause là et non partout, il le connaît là » ; « ce qu'un être nécessaire cause là et non partout, il vise quelque chose en le produisant » | un être nécessaire cause quelque chose là et non partout, sans le connaître ; ou sans rien viser | un être nécessaire qui connaît, ou qui vise, avec `G`, H2_d et un contingent (**main** : H2_d donne une cause nécessaire à ce contingent là où il existe, et il manque ailleurs) | personne |

- **Voisines, à ne pas réunir** : Pont_BV, Bvm et VM_B ; KM_P et Bvm entraînent VM_B, et aucune des trois n'en entraîne une autre à elle seule (V). Th 1.8 : « **Bvm est le motif, VM_B sa forme bornée à Dieu, Pont_BV une forme plus large** ». Écrire : trois formes du même motif, non trois appuis.
- **Bvm_e**, de Na 1, « ce qui est bon veut que ne souffre rien de ce qu'il sait souffrir » : la même que Bvm, lue sur l'état. Un seul nom, avec la lecture.

#### D.3. `hypotheses.md`, en attente ou à corriger

| N° | Cible | Texte ou forme exacte | D'où | Sert | Dépend de |
|---|---|---|---|---|---|
| C-21 | Pem, Nmq, Cpe, Dme, Cmp, Sans_E, Avec_E ; `DoitE` | Textes : « Quiconque sait qu'une chose est un mal et peut l'empêcher est tenu de l'empêcher. » ; « Un être nécessaire ne manque à rien de ce qu'il est tenu d'empêcher. » ; « Une chose sait qu'une chose qui existe est un mal, et peut l'empêcher. » ; « Quelqu'un est tenu d'empêcher un mal qui existe. » ; « Nul n'est tenu d'empêcher un mal que requiert un bien qui l'emporte. » ; « S'il n'existe aucun être nécessaire, nul n'est tenu d'empêcher quoi que ce soit. » ; « S'il existe un être nécessaire, nul n'est tenu d'empêcher quoi que ce soit. » Refus : ceux de Mo, [tour 1](tour1/moraliste.md). Les sept : signées de personne. `DoitE`, sur la chose : « tenu d'empêcher que `y` existe » ; sur l'état : « tenu d'empêcher que `y` soit un mal, ou souffre » | D-7 | S2, S3 : `¬G` ; leurs sœurs : `G`. Ajouter la table de Mo 1.2 : Pem bornée aux contingents, S2 tombe et la sœur tient ; bornée aux êtres nécessaires, l'inverse (**main**) | UTILISATEUR |
| C-22 | `Croit`, Ign_c, Mc_c, Excr, Ncr | « un contingent connaît quelque chose, n'est en faute envers aucun être nécessaire, et ne croit pas » ; « si `N`, tout contingent qui connaît quelque chose et n'est en faute envers aucun croit » ; « un contingent croit » ; « si aucun être nécessaire n'existe, personne ne croit ». Refus : « qui sait quelque chose et ne croit pas est en faute » ; « un être nécessaire existe, et quelqu'un sans faute ne croit pas » ; aucun contingent ne croit ; aucun être nécessaire, et quelqu'un croit | D-14 | Ign_c et Mc_c : `¬G` ; Excr et Ncr : `G` | UTILISATEUR |
| C-23 | Refus de VM, Vg, Nk ; Eff ; équivalences | VM : « il existe et ne veut pas qu'un mal n'existe pas », et rien de plus ; « il y mettra fin » passe parmi les réponses. Vg : « il existe et ne veut pas qu'un mal gratuit n'existe pas ». Nk : « il n'existe aucun être nécessaire, et un contingent connaît quelque chose ». Eff : dire pourquoi elle ne vise que les êtres nécessaires. Les quatre lignes : « ¬Mc équivaut à « `G` et Ign » » ; « ¬Nk équivaut à « `¬G` et Savc » » ; « ¬SG équivaut à « `¬G` et Exm » » ; « ¬SG_S équivaut à « `¬G` et Exs » » | D-14, D-20, D-23, I-2, I-10 | les quatre ensemble : les deux ; une seule : son camp | rien |
| C-24 | KM | Dans tous les cas : « Ne couvre pas : connaître une chose mauvaise n'est ni savoir qu'elle est mauvaise, ni l'avoir su à temps pour l'empêcher. » **Branche (a)** : KM telle quelle ; dire que S1 et S2 ne passent que si « sait que c'est un mal » se lit « connaît, et c'en est un ». **Branche (b)** : inscrire à côté une prémisse « si `N`, tout être nécessaire sait, de chaque chose mauvaise, que c'en est un », avec son terme premier (UTILISATEUR) et son refus : « un être nécessaire existe, et ne sait pas d'un mal que c'en est un » | D-5 | (a) seule : `G`, puisque S1 et S2 tombent et que la sœur de S2 reste debout ; (b) seule, sans son refus : `¬G` | ARBITRAGE, M8-8 |
| C-25 | PM | Deux formes : non bornée, avec Exm ; bornée aux contingents, avec Cm. « Bornée, avec Exm seule, la route ne passe pas : modèle 1, `Mauvais(a)`, `Connaît(a, a)`, `Veut(a, a)`, `Peut` vide. » ; textes de V-9 | D-21 | la forme bornée : `¬G`, plus facile à accorder ; Cm : `G`, un constat plus fort | rien |
| C-26 | Table des camps | Textes de V-4 ; « aucun trouvé, avec au plus trois énoncés antérieurs » ; Ign : les deux ; Om_U : sans D4 ; ajouter les lignes de C-8 à C-19 avec leurs camps ; M8-2 (c) : le retrait de Sm coûte T65 (a) ; Sm : elle ne dit pas que ce qui souffre est mauvais (D-25) | D-16, D-21, D-25, V 6, V 7 | les deux | rien |

#### D.4. `resultats.md`

| N° | Cible | Texte ou forme exacte | D'où | Sert | Dépend de |
|---|---|---|---|---|---|
| C-27 | T97 (b) | Garder 𝔑★. À la place de « Seuls sont faux, parmi les ponts : VM, Vg, Vl, Mc, Rpr. » : la liste de D-3, Prn comprise, suivie de « et Pont_BV, Bvm et VM_B, si elles sont inscrites ». Réserve : l'absence de contradiction vaut pour ce qui est écrit ; la même pour les modèles de `¬G`. Illustration : le modèle à quatre choses, `g → e` dans `r`, avec « Victime, ignorant et mal y sont trois choses ; rien n'y lie `e` à la souffrance de `d` ; ce n'est pas le témoin. » Si le texte parle de souffrance : y ajouter « sait » et « peut » sur l'état | D-2, D-3 | aucun camp trouvé pour la liste | rien |
| C-28 | T98, T99, T100 | T98 (c), sans « De même » : « La route est valide sous les quatre lectures ; sous S, T et E, les ponts portent sur l'existence de la victime, non sur son état. » Inscrire à côté la route Exs, KM_e, PM_e, VM_e, Eff_e ⊢ `□¬G`, et sa sœur Exs, SG_S ⊢ `G`. En tête de T98 : « Cette forme conclut contre tout être nécessaire ; son motif ne vise que l'être bon et personnel. » Phrase bornée de Na-4 : « T98 à T100 ont des prémisses distinctes et un même motif, qu'aucune lecture de H4 ne donne : qu'un être bon veuille empêcher. Leur nombre n'ajoute rien. T102 (a) et T103 (a) *supposent aussi un être bon, avec un autre passage*. » T99 (c) : texte de V-12, et la ligne de Ne-5 | D-1, D-6, D-10 | la première phrase : `G` ; la route sur l'état : `¬G` | rien |
| C-29 | Lignes « **Coûte à** » de tout le module, et refus de Nk, Mm, Ign, Grt (textes de V-10) | Coût pour qui tient `G`, pour qui tient `¬G`, pour qui suspend. **Branche « critère de M7 »** : même classe pour tous, « déjà compté » là où la position contient le refus ; « nul » est retiré partout, à Nk et Rpn compris. **Branche « critère de Ne-3 »** : le coût est ce que le refus ajoute à la thèse sur `G` ; « nul » reste, et s'écrit alors aussi pour les ponts chez qui tient `G` | D-23, I-8 | M7 : aucun camp trouvé ; Ne-3 : qui pose davantage paie moins | ARBITRAGE, D-23 |
| C-30 | Routes neuves | S1 et la route de Pont_BV, avec « tout être nécessaire est bon dans `r` » ; dire que H4_V ne suffit pas, avec le contre-modèle d'A.3 ; routes C-1 du nécessitariste et Ne-2, qui ne concluent pas `¬G` ; la conclusion bornée de Na 1 en clair | D-6, V 1 | `¬G`, ou contre un être nécessaire qui est quelqu'un | S1 : suit M8-8 (C-24) |
| C-31 | « Sœurs, à la même mesure » (T98) et toute mention « avec motif », « non trouvée » | Texte de V-8, puis deux colonnes : « Sœur » (trouvée, formelle seulement, exclue par la forme, non trouvée dans telle borne : table C.1) et « Prémisses, hors constat, toutes vraies si la conclusion l'est : oui, non ». Aucun nombre. En tête du fichier : le texte d'E-14 (A.6) | D-15, V 8, V 9 | `G` par les sœurs ajoutées ; la colonne : aucun camp trouvé | rien |
| C-32 | T100, T101, T102, T103 | T100 : « peut être alléguée comme motif de ne pas vouloir empêcher ». T101 : titre et textes de D-12, D-13, V-2, V-5. T102 : les trois sœurs, étiquetées. T103 : « un être nécessaire inconnu de quelqu'un sans faute de sa part » à la place de « un être nécessaire caché » ; statut : « M7-1 (a), et M8-1 (a), proposée et non arbitrée. » | D-8, D-12 à D-15 | voir D-n | rien |
| C-33 | T104, T105 | T104 (a) : textes de V-9 ; personne ne revendique Om_U. T105 : textes de V-1 ; « aucun être nécessaire ne choisit », puis `¬G` avec H3_C ; route de Th 3.3, « **Cm, KM, Imm_K et Lim_K1o donnent `¬G`** » (**main** : le mal contingent connu dans `r` l'est partout, donc existe partout) ; routes C-2 à C-4 du nécessitariste. Chez l'impersonnel : « T51 (b) charge le nécessitariste impersonnel : un inévitable au moins varie, sans comment. T51 (c) ne l'atteint que s'il ajoute Cnst et H2_d. » et la phrase de R2-16 | D-19, D-21 | Ne-4 : l'impersonnel ; la phrase de R2-16 : contre lui | rien |
| C-34 | T107, « forme d'évidence », Nat, Grt | Texte de V-6 ; texte de V-7. **Branche M8-6 (a)** : « la forme d'évidence n'est pas jugée ; ce module n'écrit pas qu'elle échoue », et retrait des mots qui pèsent (D-17). **Branche (b)** : une mesure est inscrite ; dire que `G` a la même valeur dans toutes les situations d'un modèle, donc qu'elle ne suffit pas. **Branche (b′)** : le terme « *`P` est plus attendu si `H` que si non-`H`* » et les deux énoncés de Sc 5, ensemble ou pas du tout | D-17, D-27 | (a) : `G` ; (b′) : la première de la paire `¬G`, la seconde `G` | ARBITRAGE, M8-6 |

#### D.5. `bilan.md`, `index.md`, `premisses.md`

| N° | Cible | Texte ou forme exacte | D'où | Sert | Dépend de |
|---|---|---|---|---|---|
| C-35 | bilan, « Ce que chaque cas donne à vivre » | Trois colonnes de plus : « Contre un être nécessaire impersonnel », « Qui suspend `G` », « Un être nécessaire bon sait, peut, et n'a pas voulu empêcher ». « devait être empêchée, ou servir un bien » : récrire avec « veut ». Première des trois, texte de Ne 2.4 : « **Un être nécessaire existe, et aucun n'est quelqu'un.** ». À la place de « indifférent », ligne de la souffrance : **vouloir nié**, « il ne l'a pas voulue empêchée » (Na) ou « un être nécessaire savait, pouvait, et n'a pas voulu l'empêcher » (Th) ; **vouloir suspendu**, « rien ne dit qu'il l'ait voulue empêchée ». Ligne du tort : « qui ne le veut pas réparé » (Sc). Impersonnel : « aucun être nécessaire ne veut quoi que ce soit » (Ne). « rien à expliquer » et « ne pas savoir à qui la dire » : dire ce que l'énoncé dit | D-24, D-7 | retirer « indifférent » : `G` ; la troisième colonne : `¬G` | ARBITRAGE, D-24, pour les mots |
| C-36 | bilan, trois objections, routes par camp, points à trancher | Remplacer la ligne « non trouvée avec motif » par la table C.1. Ligne des attributs : textes de V-1. M8-4, M8-5, M8-6 : textes de V-12, V-2, V-7 et options neuves de la partie F. M8-8 : le fait de R2-9. M8-1 : la branche (c′) avec sa demande de critère | D-15, D-19 | les deux | rien |
| C-37 | bilan, questions 3 et 4 | 3 : « Un être bon qui sait et peut veut-il empêcher tout mal, le seul mal gratuit, ou aucun ? », la forme « doit-il » n'étant posée que si `DoitE` est admis. 4 : l'un des trois libellés de la partie F ; retirer « tu es seul à pouvoir le dire » | D-7, D-14 | aucun camp trouvé | ARBITRAGE, question 4 |
| C-38 | index | « Lesquels, ajoutés, ont un modèle commun ? » ; « Un attribut seul (Om_U) et deux conjonctions (T105, T106) excluent `G` ou un contingent » ; « La forme d'évidence n'est pas formulée » avec le motif de V-7 | D-21, D-26, D-17 | voir D-n | rien |
| C-39 | premisses | Textes de V-11 ; encodage des hypothèses de C-8 à C-20 ; dire que « quelqu'un » s'encode « connaît, choisit ou vise dans une situation au moins » (D33), lecture de travail du vérificateur | D-28 | aucun camp | rien |
| C-40 | bilan, renvois | Trois états : traité, traité en partie, rappelé (D-29). Renvoyer, avec leur nom : la forme d'évidence (E-1), le bien et la victime (E-6), le temps (E-7), un seul mal ou beaucoup (E-15), la causalité qui varie | D-29 | E-6 : `¬G` ; E-15 : suit M8-6 | rien |
| C-41 | tous | Relever une à une les corrections au mot près de V-1 à V-14 ; V-3 est remplacée par la liste de D-3 | D-12 à D-28 | voir D-n | rien |

**Les onze corrections du vérificateur** sont toutes reprises : 1 en C-10 et C-30 ; 2 en C-5 ; 3 en C-4 ; 4 en C-28 ; 5 en C-27 ; 6 en C-17 ; 7 en C-11, C-12, C-13 et C-15 ; 8 en C-9 et C-18 ; 9 en C-12, C-13 et C-14 ; 10 en C-16 ; 11 en C-7.

### E. Signatures

#### E.1. Hypothèse par hypothèse

D'après les répliques seules : Th 4 ; Na 7 ; Ne 7 ; Sc 6 ; Mo 6, sauf autre renvoi. « Vide » : vraie chez lui parce que sa thèse sur `G`, ou sur ce qu'est un être nécessaire, la rend vraie ; il ne s'en sert pas, et ce n'est pas une signature. « Écarte » : ne la tient pas, sans la nier. « np » : position non prise, ou texte en attente.

| Hypothèse | Th | Na | Ne | Sc | Mo |
|---|---|---|---|---|---|
| Exs | signe, sans appui | signe, sans appui | signe, sans appui | suspend (Sc 4.2) | signe, sans appui |
| KM_e, PM_e, Eff_e | signe, sans appui, sous M et S ; T et E : np | vide | nie les quatre ensemble, KM_e la première | suspend | écarte ; nie les cinq ensemble avec SG_S |
| VM_e | **nie** | vide | idem | suspend | idem |
| SG_S | vide | **nie** | vide | suspend | écarte ; idem |
| Bvm | **nie** | écarte | np | suspend | écarte (auteur) |
| Bvm, forme « et peut » | **nie** (1.1) | np | np | np | np |
| Pont_BV | **nie** | écarte | np | suspend | écarte |
| VM_B, VM_P | **nie** | vide | vide | suspend | écarte |
| KM_P, PM_P | signe, sans appui | vide | vide | suspend | écarte |
| Cm | signe, sans appui | non relevée | suspend | suspend | écarte |
| SG_P | vide (sa thèse d'un être personnel) | suspend, avec Exm | nie avec Exm ; seule, suspend | suspend | écarte |
| Nat_s, Lib_s | suspend | suspend | suspend | suspend | écarte |
| Vl_s | suspend ; nie Nat_s et Vl_s ensemble | vide | suspend | suspend | écarte |
| Grt_K, Bpg_K | suspend | suspend | suspend | suspend | écarte |
| Vg_K | suspend ; nie Grt_K et Vg_K ensemble | vide | suspend | suspend | écarte |
| PMM_c | suspend | np | suspend | suspend | écarte |
| Mm_c | suspend ; nie PMM_c et Mm_c ensemble | vide | vide | suspend | écarte |
| Exch | np | suspend | np | suspend | écarte |
| Nch | vide | suspend | vide | suspend | écarte |
| Mxr | suspend | np | suspend | suspend | écarte |
| Nmx | vide | np | vide | suspend | écarte |
| Exlo | suspend | np | np | suspend | écarte |
| Nlo | vide | écarte | vide | suspend | écarte |
| Exj | np | np | signe, sans appui | suspend | signe, sans appui |
| Njo | vide | np | vide | suspend | écarte |
| Irr_sans, Grt_sans | vide | suspend | vide | suspend | écarte |
| Lj_n | signe, comme une règle | tient | accepte | **signe, avec appui** (elle suit du sens d'« établi ») | tient |
| Lj_t | écarte | écarte | écarte | suspend (Sc 1.1) | écarte |
| Lim_Ve, Lim_Ré | écarte | écarte | signe, sans appui ; nie Lim_Ré avec Exl, Rpa, Rpn | suspend | np |
| Imm_F | **nie** | vide | vide | suspend | écarte |
| Lim_F2 | écarte | écarte | écarte | suspend | écarte |
| Kall_P | écarte | vide | vide | suspend | écarte |
| Pem | écarte, pour Dieu et pour les créatures (1.7) | écarte | np | suspend (1.2) ; rangée np en 6 | écarte (auteur) ; « **Position sur Pem : non prise, ni signée ni niée, pour les créatures comme pour un être nécessaire.** » (1.1) |
| Nmq | écarte ; nie Pem et Nmq ensemble | vide | np | np | écarte |
| Cpe | tient par conséquence, de KM, PM, Exm et `G` (1.3) | suspend | np | np | écarte |
| Dme | suspend | suspend | np | np | écarte |
| Cmp | écarte | écarte | np | np | écarte |
| Sans_E | vide | écarte | np | np | écarte ; nie Dme, Sans_E et Avec_E ensemble |
| Avec_E | suspend | vide | np | np | écarte ; idem |
| Ign_c | signe, sans appui | suspend | np | np | écarte |
| Mc_c | **nie** | vide | np | np | écarte |
| Excr | tient, sans appui (3.1) | np | np | np | np |
| Ncr | vide | np | np | np | np |
| Bcm, Vm_sans | np | np | np | np | écarte : « **Je ne tiens ni Bcm, ni Bvm, ni Vm_sans.** » (1.3) |
| Sœurs de motif (C-20) | np | np | nie chacune avec H2_d et un contingent (2.5) | np | np |
| Req_m, Req_K, comme définitions | accepte | accepte | accepte côte à côte ; les écarte comme prémisses | accepte | accepte |

- **Signées de personne** : VM_e, SG_S, Bvm sous ses deux formes, Pont_BV, VM_B, VM_P, SG_P, Nat_s, Lib_s, Vl_s, Grt_K, Bpg_K, Vg_K, PMM_c, Mm_c, Exch, Nch, Mxr, Nmx, Exlo, Nlo, Njo, Irr_sans, Grt_sans, Lj_t, Imm_F, Lim_F2, Kall_P, Pem, Nmq, Cpe (tenue par conséquence seulement), Dme, Cmp, Sans_E, Avec_E, Mc_c, Ncr, Bcm, Vm_sans, les deux sœurs de motif, la paire de Sc 5 pour M8-6 (b′).
- **Signées** : Exs (Th, Na, Ne, Mo) ; Exj (Ne, Mo) ; KM_e, PM_e, Eff_e, KM_P, PM_P, Cm, Ign_c, Excr (Th) ; Lim_Ve, Lim_Ré (Ne) ; Lj_n (les cinq). Une seule de ces signatures est dite avec appui : celle de Lj_n par le sceptique.
- **Changements sur des hypothèses antérieures** : Ne n'assume plus Ign et la suspend, avec Mc : « *de Mc et d'Ign, l'une est vraie et l'autre fausse* » ; il assume Savc, sans appui.
- **Relevé à la main, non recoupé par script.** « Non relevée » : je n'ai pas trouvé l'énoncé dans la réplique.

#### E.2. Qui tient toutes les prémisses d'une route ?

| Route | Qui en a toutes les prémisses | À quel titre |
|---|---|---|
| Exs, KM_e, PM_e, VM_e, Eff_e ⊢ `¬G` | le naturaliste | Exs sans appui ; les quatre autres vides, vraies par `¬G`. Il l'écrit : « **Parmi elles, une seule a chez moi toutes ses prémisses** », et ne l'emploie pas. S'en servir serait un cercle |
| Exs, SG_S ⊢ `G` | le théiste, le nécessitariste | Exs sans appui ; SG_S vraie par `G` seul. Même cercle, de l'autre côté |
| Exm, SG et Exm, SG_P ; Excr, Ncr | le théiste | même cercle |
| Exj, Njo ; Savc, Nk | le nécessitariste | même cercle |
| S1, S2, S3, T98 sous M, T99, T100, routes de C-10 à C-14 | personne | Th nie ou écarte au moins une prémisse de chacune ; Na n'a pas les constats ; Ne, Sc et Mo ne signent aucun pont |
| Routes C-1 à C-4 du nécessitariste, Ne-2 | personne n'a été trouvé | Ne écrit : « **Je ne tiens toutes les prémisses d'aucune route vers mon camp** » |
| L7, avec E1 (module antérieur) | le théiste | « **Routes vers mon camp dont je tiens toutes les prémisses autrement que par `G` : une seule, L7**, avec E1. » |

**« Aucune route de M8 n'est tenue en entier » est donc trop large.** Exact : aucune n'est tenue en entier par des prémisses indépendantes de la conclusion. Trois membres ont toutes les prémisses d'une route dont une part n'est vraie chez eux que par ce qu'elle prouve. La même phrase vaut des deux côtés. Le sceptique n'en a aucune : « Je ne tiens toutes les prémisses d'aucune, ni vers `G`, ni vers `¬G`. »

### F. Points à trancher et arbitrage

Je ne tranche rien. Pour chacun : la position finale de chaque membre, les faits, ce que l'option sert compte tenu de ces faits. L'accord de plusieurs, même des cinq, n'est pas un motif. « Repris » vaut pour ce que je n'ai pas refait.

**M8-1. Les mots de M8 dans une base ou une observation.** (a) aucun ; (b) tous ; (c′) `Souffre` de soi-même observé.
- Th : « **(a) comme lecture de travail, les deux branches écrites** ». Na : (a) ; de (c′), « n'a pas de critère écrit ». Ne : (a). Sc : « (a), lecture de travail, avec la branche (c′) écrite ». Mo : « (a), les deux branches écrites ».
- **Faits.** Sous (c′), Exs serait observée. Elle ne va pas avec les cinq autres énoncés ensemble : SG_S donnerait `G`, les quatre ponts sur l'état donneraient `¬G` (**main**). (c′) ne donne donc aucun des deux camps ; elle retire à chacun le droit de suspendre le constat. Aucun membre n'a écrit l'énoncé qui ferait retirer une telle observation ; Sc demande « un énoncé qui dise ce qui le retirerait ». M7-1 (c′) a été admise à côté, sous réserve, pour `Affirme`.
- **Sert.** (a) : allège qui devrait répondre d'une souffrance ; elle laisse L7 telle quelle, donc `G` ; elle protège aussi Na, qui le dit. (b), (c′) : les deux camps.
- **Intérêts déclarés.** Th : « et moi, par L7 ». Na : « allège `G` ; elle me protège aussi ». Ne : « **m'arrange** (L7) ». Sc retire que (a) l'arrange. Mo : « Contre (c′), je n'ai rien ; qu'elle m'arrange n'est pas un motif de la prendre ».

**M8-2. « mal ».** (a) aucune lecture élue ; (b) `Mauvais` ; (c) `Souffre`.
- Les cinq : (a). Na, avec les ponts sur l'état ; Sc, avec la clause du porteur ; Mo, avec D-1.
- **Faits.** Sous S, T et E, les ponts de T98 parlent de la victime (D-1). Sous (c), Sm n'a plus d'objet, et T65 (a) la perd (D-16).
- **Sert.** (a) avec C-1 et C-8 : aucun camp trouvé ; sans C-8 : `G`.

**M8-3. Puissance.** (a) hypothèse seulement ; (b) Om_C dans ce que « Dieu » veut dire ; (c) Om_U dans la définition.
- Les cinq : (a).
- **Faits.** (c) donne `¬G` par définition. (b) toucherait D1, réservée à l'utilisateur. Avec Cnst et un contingent, Om_C et `G` ne vont pas ensemble (R2-16).
- **Sert.** (a) : `G`, dont la charge n'est pas alourdie ; Th : « m'arrange : je n'affirme pas la toute-puissance » ; Ne : « **m'arrange** » ; Na : « sert `G`, et me dessert » ; Mo : « plutôt `G` ».

**M8-4. `Req`.** (a) modal ; (b) causal ; et, sous (a), quelle forme.
- Th : « (a), **avec `Req`, Req_m et Req_K côte à côte** ». Na, Ne : (a), avec les trois ; Na y ajoute la forme causale. Mo : « (a), les trois formes côte à côte ». Sc : « sous M, (a), avec Req_m et Req_K à côté ; sous S, T, E, Req_m ».
- **Faits.** Req et Req_K ne se comparent pas ; Req_m entraîne les deux (A.5). T99 passe avec chacune (repris, V). Sous S, T et E, seule Req_m parle de l'état. Sous (b), T99 (c) demande Pn_i et Pc, ou que `z` soit nécessaire (repris, V).
- **Sert.** Req_m seule : `¬G`. Req_K seule : `G`. Req seule sous S, T, E : `G`, une souffrance y étant compensée par un bien qui n'en avait pas besoin. Les trois ensemble : les deux.
- **Intérêts déclarés.** Na : « Req_m m'arrange ». Mo : « Req_m est de moi ». Req_K vient du théiste, qui ne la tient pas.

**M8-5. `Empo`.** (a) irréflexif seul ; (b) ordre strict.
- Les cinq : (a) ; Th et Sc demandent de dire si l'on compare d'une situation à l'autre.
- **Faits.** Sous (b), pris situation par situation, il reste des témoins finis à deux choses (D-13). Rouvre-t-elle un camp : NON CONTRÔLÉ.
- **Sert.** Aucun camp trouvé.

**M8-6. Forme d'évidence.** (a) non formulée ; (b) une mesure sur les situations ; (b′), demandée par Sc, un terme de comparaison.
- Th : « **(a), les deux branches écrites** ». Na, Ne : (a). Mo : « (a), les deux branches écrites ». Sc : « (a) pour le travail, et l'option manquante (b′) écrite ».
- **Le terme de (b′)** : « *`P` est plus attendu si `H` que si non-`H`* ». Sa paire : « *tant de souffrance est plus attendue si `¬G` que si `G`* » ; « *qu'il y ait de la connaissance, ou de la joie, est plus attendu si `G` que si `¬G`* ». Refus de chacune : « *ne l'est pas davantage* ». Condition de son auteur : « la paire est inscrite ensemble ou pas du tout ».
- **Faits.** (b) ne suffit pas : dans un modèle, `G` a la même valeur en toute situation, donc aucune mesure sur les situations ne la rend plus ou moins attendue (repris de T7 et T81 (d) ; **main**). (b′) demande un terme premier de plus, sans axiome : sans lui, elle nomme l'argument et ne le juge pas. Aucun appui n'a été donné à l'une ni à l'autre des deux phrases.
- **Sert.** (a) : `G`, et qui suspend. (b′) : chaque phrase sert un camp ; la paire, les deux.
- **Intérêts déclarés.** Th : « `G`, et moi d'abord ». Na : « sert `G`, me coûte ». Ne : le sien irait plutôt à (b). Sc : « (a) sert `G` et m'arrange ; (b′) me coûte ». Mo : « protège `G`, et ma suspension ».

**M8-7. `Faute`.** (a) terme premier ; (b) défini par `Doit`.
- Les cinq : (a). Th : « me sert peu ». Na : « sert plutôt `G` ». Mo : « plutôt `G` ».
- **Faits.** (b) : NON CONTRÔLÉ (V). Le camp écrit en D-9 ne vaut que sous (b).
- **Sert.** (a) : plutôt `G`, d'après deux membres ; je n'ai rien trouvé qui le prouve ni l'exclue.

**M8-8, avec D-5. `KM`.** (a) « sait que `y` existe » ; (b) « sait que `y` est mauvais ».
- Pour (a) : Th, « **(a), avec sa mention, et KM_e inscrite à côté** » ; Sc, (a) avec mention ; Na, « (a) encodée, (b) et KM_e écrites à côté ». Pour (b) : Mo, « **(b) comme terme à part, KM (a) restant écrite** » ; Ne, « (b), KM (a) restant écrite », parce que « savoir qu'une chose existe ne donne aucune raison de l'empêcher ».
- **Faits (main).** Dans 𝔑 avec `Mauvais(c)`, `Bon(g)`, `Connaît(g, c)`, `Peut(g, c)`, `Veut` vide, et « sait que c'est un mal » vide : `G`, Exm, KM (a), PM, Eff, Pem, Nmq et Bvm sont vraies ensemble. Donc S1 et S2 ne passent sous (a) que si « sait que c'est un mal » se lit « connaît, et c'en est un ». Sous (b), elles passent. La sœur de S2 ne contient pas KM : elle passe dans les deux cas. T98 ne contient ni Bvm ni Pem : elle passe sous (a) comme sous (b).
- **Sert.** (a) seule : `G`, puisque « **(a) seule laisse tomber la route vers `¬G` et laisse debout sa sœur vers `G`** ». (b) seule : `¬G`, avec une prémisse plus forte, donc un refus moins coûteux. Les deux écrites, avec leurs refus : aucun camp trouvé.
- **Ce que chacun déclare.** Th : « (a) seule servirait `G` » ; il signe les deux. Na : « la mention sert `G`, qui voit une prémisse de plus ». Ne : « aucun camp ; coût : un terme de plus ». Sc : « (a) seule sert un peu `G` ; la mention l'ôte ». Mo : « les deux ; mes routes en dépendent ».

**D-1. État ou épisode.**
- Les cinq : l'état. Th a retiré l'épisode ; Na et Mo demandent qu'il reste signalé, ou le nomment pour l'écarter.
- **Faits.** L'état demande quatre termes premiers nouveaux (savoir, pouvoir, vouloir, sur un état). L'épisode demande que les souffrances soient des choses, avec Act. Pont d'existence et pont d'état sont indépendants (repris, V).
- **Sert.** Aucun camp trouvé pour le choix lui-même.

**D-4. Deux sens de `Veut`.** (a) deux lectures, et « au même sens » ; (b) un seul sens fixé.
- Les cinq : (a). Mo, auteur de (b), l'abandonne : « **Concédé** », et prend (a) « contre mon remède ». **Plus personne ne défend (b).**
- **Faits.** Avec un prédicat pour chaque sens, 𝔑 rend vraies ensemble `G`, Exm, KM, PM, VM au second sens et Eff au premier (**main**) : sans la clause « au même sens », T98 ne passe pas. Sous (b), le choix du sens dit quelle prémisse perd son motif.
- **Sert.** (a) : `G`, par une perte d'appui et non par une prémisse de plus. (b) : idem, sur une prémisse désignée. Th : « `G`, donc moi ». Na : « alourdit ma route ».

**D-23. Le coût d'un refus.**
- Th : « **le critère de M7, même classe pour tous**, avec la mention « déjà compté » chez qui tient `G` ». Na : « critère de M7 pour le type ; Ne-3 au niveau de la position ». Ne, auteur de Ne-3 : « Je garde celui de M7, le même pour tous. » Sc, Mo : M7.
- **Faits.** Sous Ne-3, « Il suffit alors de mettre un refus dans sa thèse pour qu'il ne coûte rien ». M7 contient déjà ce que Ne-3 cherchait : « Une existence, un `G` ou un `¬G` que la position de qui refuse contient déjà est compté une fois, non à chaque refus. » Le mot « nul » du brouillon supposait Ne-3.
- **Sert.** M7 : aucun camp trouvé. Ne-3 : qui affirme davantage. Sc : « m'arrange, déclaré ». Ne : contre son intérêt.

**D-24. Le mot à la place d'« indifférent ».**
- Vouloir nié : Na, « il ne l'a pas voulue empêchée » ; Th, « **un être nécessaire savait, pouvait, et n'a pas voulu l'empêcher** » ; Sc 2.9, « *et il n'a pas voulu qu'elle ne soit pas* ». Vouloir suspendu : « rien ne dit qu'il l'ait voulue empêchée », gardé par Na et Mo. Ligne du tort : « qui ne le veut pas réparé ». Impersonnel : Ne, « aucun être nécessaire ne veut quoi que ce soit ».
- **Faits.** Trois énoncés distincts : `¬Veut` affirmé, `Veut` non affirmé, `¬Veut` par absence de tout vouloir. Un seul mot ne les dit pas. « Rien ne dit » n'est exact que pour le deuxième ; l'employer quand Th nie VM adoucirait sa propre thèse.
- **Sert.** Un seul mot faible : `G`. Le premier texte partout : `¬G`. Un texte par énoncé : aucun camp trouvé.

**Question 4.**
- Th, Na, Mo : « Tiens-tu ton ignorance, ou ta connaissance, pour sans faute ? ». Sc : « *Quand tu ne sais pas s'il existe un être nécessaire, le tiens-tu pour une faute de ta part ?* ». Ne : « Tu peux dire ce que tu as cherché et n'as pas trouvé ».
- **Faits.** « tu es seul à pouvoir le dire » est inexact (Sc-2). Le libellé de Sc nomme l'ignorance seule ; celui de Th nomme les deux côtés ; celui de Ne ne demande pas un jugement de faute, donc ne dit rien d'Ign.
- **Sert.** Celui de Th : aucun camp trouvé. Celui de Sc : `¬G` s'il est seul, le côté de Savc manquant.

**E-14** : close (A.6). **E-6** : à écrire comme manque ; Sc le dit au service de `¬G`. **E-15** : sous E-1 et M8-6.

### G. Positions finales sur les trois objections

Relues dans les répliques, parties « position finale ». Les coûts sont classés ; l'existentiel est à part et n'est jamais un argument.

**Le théiste.**
- Souffrance : « il y a un mal ; un être nécessaire, bon, le savait, pouvait l'empêcher, et ne l'a pas voulu. Je nie Bvm ». Silence : « quelqu'un ignore Dieu, ou n'y croit pas, sans faute. Je nie Mc et Mc_c, par là même ». Attributs : ni immuabilité du choix ou de la visée, ni simplicité au sens de Simp_a, ni science de tout qui ne varie pas ; la toute-puissance n'est pas affirmée.
- Logique : aucune contradiction, d'après son script, que personne n'a contrôlé. Métaphysique : « un être nécessaire qui laisse chaque mal » ; « au moins trois accidents en Dieu (ce qu'il cause, choisit et vise varie), et aucun comment pour ce qui varie ». Épistémique, dit le plus lourd : « aucun motif de nier Bvm hors de `G` » ; « bon » n'exclut aucune conduite ; Ign et Ign_c sans appui.
- À part : « je n'ai rien à dire à qui souffre qu'il puisse attendre ».
- Changé : Bvm niée sous ses deux formes, sans motif ; Pem écartée pour Dieu et pour les créatures ; trois ponts sur l'état signés ; l'épisode retiré ; Imm_F niée. « **M8 ne m'apporte aucun appui.** »

**Le naturaliste.**
- Souffrance : « Pas un argument pour `¬G` chez moi, sous aucune de ses formes. » Silence : « Non tenue. Ign suspendue, Mc vide. » Attributs : « `G`, au sens de D2, n'est pas incohérent. »
- Logique : aucun trouvé. Métaphysique : `¬G`, compté une fois. Épistémique : l'origine du ressentir ; une dérogation à sa règle, pour Exs ; et « **Coût le plus lourd.** Je suspends que la souffrance soit un mal. »
- À part : « Devant qui souffre, je n'ai personne à accuser et personne à qui demander. »
- Changé : sa concession est réduite et garde sa conclusion ; Irr_sans, Grt_sans et Nch passent d'écartées à suspendues ; « un même motif » est borné.

**Le nécessitariste.**
- Souffrance : « Aucun être nécessaire ne l'a sue, voulue ni permise. » et « ce n'est pas une réponse, c'est l'absence d'accusé ». Silence : « Il n'y a pas de parole retenue. Je ne dis plus qu'il y a, au sens d'Ign, une ignorance. » Attributs : « La cohérence ne nous départage pas. »
- Logique : aucune contradiction, « à condition de nier Cnst avec Om_C et un contingent » (R2-16, **main**). Métaphysique : ce qu'il place au premier rang « a cette souffrance dans la suite de ses effets, et ignore toute souffrance » ; la variation, au même prix que chez le théiste, ou plus cher d'un `w`. Épistémique : non-H3_K, Lim_Ve et le lien entre savoir et connaître sans appui.
- À part : « personne à qui demander raison ».
- Changé : l'avantage tiré de `w` (« **Je concède, et je retire l'avantage.** ») ; Ne-3 ; Ign et Mc, d'assumée et niée à suspendues ; deux sœurs écrites contre lui-même.

**Le sceptique.**
- Souffrance : « Elle ne tranche pas. » Silence : « Je ne peux pas dire qu'il y a un silence, puisque je suspends Savc et Ign. » Attributs : « T104 à T106 acceptés comme conditionnels. »
- Logique : aucune trouvée. Métaphysique : aucun, faute d'attribut affirmé. Épistémique : « je ne dis pas que souffrir soit un mal » ; « j'examine sans pouvoir dire que je connais » ; et « ma règle est un choix ».
- À part : « Devant qui cherche sans trouver, je ne peux dire ni qu'on se tait, ni que personne n'est là. »
- Changé : il ne dit plus que la forme d'évidence ne pèse rien ; trois de ses propres textes retirés (`¬Veut` dans `Laisse` tant que D-4 est ouvert, « qui ne le veut pas réparé », KM_e porteuse du second sens de savoir).

**Le moraliste.**
- Souffrance : « Elle n'atteint pas `G` seul. Elle atteint un être nécessaire qui sait que c'est un mal, peut l'empêcher, et serait bienveillant ou tenu. » Silence : « J'écarte Ign, Mc et Nk avec ce qui les relaie. » Attributs : « Je ne tiens aucune des prémisses de T104 à T107 qui iraient au-delà des définitions. »
- Logique ni performative : aucune trouvée. Métaphysique : les deux existences affirmées, Exs et Exj. Épistémique : cinq énoncés ne vont pas ensemble, sans savoir lequel tombe ; il ne sait pas d'où viendrait le devoir d'empêcher.
- À part : « je n'ai pas de reproche à offrir à qui souffre, ni de raison à lui donner ».
- Changé : l'encodage de S1 et S2 retiré ; la sœur de Bvm écrite ; Exj signée ; ses remèdes de D-4 et D-10, et son libellé de D-24, abandonnés.
- **À signaler** : son silence contient un énoncé neuf, sur un être nécessaire qui aurait affirmé sans rendre compte. Il s'appuie sur Np et sur la place du moraliste, donc sur M7-13, non arbitrée. Il écrit lui-même : « Cela ne donne pas `¬G` ». NON CONTRÔLÉ.

### H. Questions pour l'utilisateur seul

1. **D59 à D68** : ses mots sont-ils bien rendus ? En particulier D60 (« mal » sous quatre lectures), D63 (« vouloir »), D64 (« pour rien »), D65 (« sans faute »).
2. **Termes premiers nouveaux.** Savoir, pouvoir et vouloir qui portent sur un état, non sur une chose (C-8). « Savoir que c'est un mal », si M8-8 (b) est écrite (C-24). « Plus attendu si », si M8-6 (b′) est écrite (C-34).
3. **`DoitE`**, avec ses deux lectures : tenu d'empêcher que la chose existe ; tenu d'empêcher qu'elle soit un mal, ou souffre. S'il l'admet, le `Tenu` de M7 devra dire s'il la couvre (Mo 1.4). Sans elle, S2, S3 et leurs sœurs restent signalées.
4. **`Croit`** : l'admettre, avec Ign_c, Mc_c, Excr et Ncr, ou s'en tenir à `Connaît`.
5. **M8-3 (b)** : la toute-puissance fait-elle partie de ce que « Dieu » veut dire ? Elle toucherait D1.
6. **M8-1 (c′)** : tient-il sa propre douleur pour une observation, et qu'est-ce qui la lui ferait retirer ?
7. **Les questions 1 à 5 du [bilan](bilan.md)**, la 3 et la 4 récrites (C-37).
8. **M7-13** : la place d'un homme sans foi en Dieu qui tient le devoir de vérité pour vrai n'est pas tranchée. « En attendant, le moraliste reste à titre provisoire ». Ses positions de M8 dépendent de cette place ; aucune route n'en dépend.

### I. Non contrôlé, constats, table

#### I.1. À recontrôler après les corrections

1. **Tout ce qui porte « main » seul dans cette section**, aucun script de ma main n'ayant tourné. D'abord : la variante `g → e` sur les 117 énoncés du vérificateur ; les contre-modèles d'A.4 ; ceux de « sait que c'est un mal » pour S1 et S2 ; la forme « et peut » de Bvm dans S1 et dans sa sœur ; PM bornée ; le miroir du lemme (C.1).
2. **Neuf et non relu par le vérificateur** : R1 à R5 du nécessitariste (R1 et R2 : **main** ; R3 à R5 : repris) ; les deux sœurs de motif (C-20, **main**) ; Excr et Ncr ; Vm_sans ; la conclusion bornée de Na 1 ; la route de Th 3.3 (**main**) ; la table de Pem bornée ; Bvm_e.
3. **Non contrôlé par le vérificateur, d'après son texte** : au-delà de sa borne, modèles infinis, choix successifs ; Lj_n et Lj_t ; M8-7 (b) ; Simp_a, Simp_p, Imm_T, H4_A ; L22 en général ; camps à quatre énoncés ou plus ; plausibilité, motifs, coûts.
4. **Non contrôlé par personne** : le script du théiste et sa cohérence d'ensemble ; les motifs, quels qu'ils soient ; la table des signatures, relevée à la main ; ce que « sert » chaque texte, jugé d'après l'effet sur une route et non d'après une mesure.
5. **Après inscription** : chaque refus est-il la négation de son énoncé ? chaque camp tient-il avec les hypothèses neuves ? la non-régression de T97 à T107.

#### I.2. Constats du module

- **Ce que M8 établit.** Mal, tort, ignorance sans faute et attributs, posés seuls, n'excluent ni `G` ni `¬G` (T97), pour ce qui est écrit. Chacune des objections de la souffrance et du silence devient valide avec un pont ; sous le constat, la conjonction des ponts équivaut à `¬G` pour T98, T99, T100, T102 (a) et T103 (a) (repris, V). Une route vers `G` part de l'autre côté, avec un pont de même forme. Les attributs s'excluent par groupes, non `G`.
- **Ce que M8 n'établit pas.** Aucun pont, ni d'un côté ni de l'autre, n'a reçu d'appui. Aucun constat de mal n'est établi, Exs comprise. La forme d'évidence n'est pas jugée : ne pas l'avoir écrite n'est pas l'avoir réfutée. Une absence de contradiction n'est pas une possibilité.
- **Ce que le tour 2 a changé quant au fond.** L'argument de la souffrance parle maintenant de l'état et non de la victime. La forme « bon et personnel » de l'objection a sa route, sous deux conditions qu'elle ne disait pas : bon **dans `r`**, et sachant **que c'est un mal**. Celui qui refuse cette route, le théiste, écrit qu'il n'a pas de motif hors de `G` ; ceux qui en écrivent les prémisses ne les signent pas.
- **Rien ici ne conclut à `G`, ni à `¬G`.**

#### I.3. Table des objections, état final

Relevée de la partie 9 des verdicts provisoires, puis modifiée là où la colonne « Changement » le dit. Les contestations du tour 2 ont leur décision dans la table A.1.

| Objection | Décision | Classe finale | Changement |
|---|---|---|---|
| Th-1 | D-1, D-2 | RETENUE | son remède, l'épisode, retiré par lui |
| Th-2 | D-11 | RETENUE |  |
| Th-3 | D-10 | EN PARTIE | l'effet de Req_K corrigé |
| Th-4 | D-4 | ARBITRAGE | motif corrigé |
| Th-5 | D-12 | RETENUE |  |
| Th-6 | D-6 | RETENUE | son « bon dans `r` » était juste |
| Th-7 | D-24 | RETENUE |  |
| Th-8 | D-15 | EN PARTIE |  |
| Th-9 | D-14 | RETENUE |  |
| Th-10 | D-23 | RETENUE |  |
| Th-11 | D-5 | ARBITRAGE |  |
| Th-12 | D-2 | RETENUE | témoin de T107 (c) seulement |
| Th-13 | D-21, D-29 | RETENUE |  |
| Na-1 | D-1 | RETENUE |  |
| Na-2 | D-20 | EN PARTIE | l'ajout passe du refus aux réponses |
| Na-3 | D-5 | ARBITRAGE |  |
| Na-4 | D-6 | EN PARTIE | phrase bornée à T98, T99, T100 |
| Na-5 | D-15 | EN PARTIE | l'information gardée par oui ou non, le compte retiré |
| Na-6 | D-15 | RETENUE |  |
| Na-7 | D-14 | RETENUE |  |
| Na-8 | D-12 | RETENUE |  |
| Na-9 | D-18 | RETENUE |  |
| Na-10 | D-3 | RETENUE |  |
| Na-11 | D-10 | RETENUE |  |
| Na-12 | D-24 | RETENUE |  |
| Na-13 | D-25 | RETENUE |  |
| Na-14 | D-23 | EN PARTIE | le critère, à l'arbitrage |
| Na-15 | D-9, D-29 | RETENUE |  |
| Ne-1 | D-1 | RETENUE |  |
| Ne-2 | D-6 | RETENUE |  |
| Ne-3 | D-23 | RETIRÉE | par son auteur ; le point reste à l'arbitrage |
| Ne-4 | D-19 | RETENUE | phrase ajoutée contre lui |
| Ne-5 | D-10 | RETENUE |  |
| Ne-6 | D-14 | RETENUE | étendue aux trois autres équivalences |
| Ne-7 | D-22 | RETENUE | camp de Lim_Ve inversé |
| Ne-8 | D-21 | EN PARTIE | deux routes, non un remplacement |
| Ne-9 | D-19 | RETENUE |  |
| Ne-10 | D-3 | EN PARTIE |  |
| Ne-11 | D-24 | RETENUE |  |
| Ne-12 | D-20, D-29 | RETENUE |  |
| Ne-13 | D-15 | RETENUE |  |
| Sc-1 | D-1 | RETENUE |  |
| Sc-2 | D-14 | RETENUE |  |
| Sc-3 | D-26 | RETENUE |  |
| Sc-4 | D-15 | EN PARTIE |  |
| Sc-5 | D-17 | RETENUE |  |
| Sc-6 | D-18 | RETENUE |  |
| Sc-7 | D-13 | EN PARTIE |  |
| Sc-8 | D-16 | EN PARTIE |  |
| Sc-9 | D-23 | RETENUE |  |
| Sc-10 | D-20 | RETENUE |  |
| Sc-11 | D-10 | RETENUE |  |
| Sc-12 | D-8 | EN PARTIE | prémisses réduites ; `¬Veut` suit D-4 |
| Sc-13 | D-21 | RETENUE |  |
| Sc-14 | D-11 | RETENUE |  |
| Sc-15 | D-3 | EN PARTIE |  |
| Sc-16 | D-24 | EN PARTIE | son texte ne vaut qu'à la ligne du tort |
| Mo-1 | D-1, D-2 | RETENUE | 𝔑★ gardé comme témoin |
| Mo-2 | D-10 | EN PARTIE | son modèle corrige aussi D64 |
| Mo-3 | D-6 | RETENUE | S1 avec « bon dans `r` » ; suit M8-8 |
| Mo-4 | D-7 | EN PARTIE | S2 et S3 suivent M8-8 et `DoitE` |
| Mo-5 | D-4 | ARBITRAGE | son remède abandonné par lui |
| Mo-6 | D-8 | RETENUE |  |
| Mo-7 | D-15 | EN PARTIE |  |
| Mo-8 | D-18 | RETENUE |  |
| Mo-9 | D-9 | EN PARTIE | aucune prémisse de plus |
| Mo-10 | D-24 | RETENUE |  |
| Mo-11 | D-29 | RETENUE |  |
| Mo-12 | D-12 | RETENUE |  |
| V-1 | D-19 | RETENUE |  |
| V-2 | D-13 | RETENUE |  |
| V-3 | D-3 | EN PARTIE | confirmée incomplète par son auteur |
| V-4 | D-16 | RETENUE |  |
| V-5 | D-12 | RETENUE |  |
| V-6 | D-27 | RETENUE |  |
| V-7 | D-17 | RETENUE |  |
| V-8 | D-15 | RETENUE |  |
| V-9 | D-21 | RETENUE |  |
| V-10 | D-23 | RETENUE | « nul » : deux branches |
| V-11 | D-28 | RETENUE |  |
| V-12 | D-10 | RETENUE |  |
| V-13 | D-15 | RETENUE |  |
| V-14 | D-14 | RETENUE |  |
