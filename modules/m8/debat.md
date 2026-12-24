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
