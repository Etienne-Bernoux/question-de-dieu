---
title: "Question de Dieu : M8, premier tour, le moraliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, mal, souffrance, obligation, silence, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le moraliste

Brouillon examiné, au commit aaf0db1 : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Je n'ai lu aucune contribution d'un autre membre à M8. J'ai relu ma [fiche](../../../population/ph-moraliste.md) et des passages de celles des quatre autres.

Notations du brouillon : `{A} / {B}`, `x → y`, modèles 1 et 2, 𝔑 (`{g, c} / {g}`, `g → c`). « Sert » : le camp dont la correction allège la charge ou alourdit celle de l'autre. Les noms que je propose (`DoitE`, Bvm, Pem, Nmq, Cpe, Dme, Cmp, Sans_E, Avec_E, `Req_m`, H4_A) n'ont pas été trouvés dans le dépôt, hors `modules/m8/tour1/`, que je n'ai pas ouvert.

**Ma réponse au module, en quatre phrases.** De « c'est un mal » ne suit pas « qui peut l'empêcher le doit » : c'est une prémisse, et elle vaut pour une créature comme pour un Dieu, ou il faut dire la différence. Le brouillon ne l'écrit pas, et ce qu'il met à sa place, un vouloir prêté à tout être nécessaire, bon ou non, n'est pas l'objection de la souffrance. Une fois écrite, elle sert les deux camps. Je tiens qu'une chose souffre, sans appui ; je ne dis pas qui était tenu de l'empêcher.

## A. Objections

Douze objections. Mo-1 à Mo-4 sont les plus lourdes.

### Mo-1. Le mal, et celui qui le subit

- **Cible** : [définitions](../definitions.md), D60, lignes S, T et E ; D62, « `x` peut empêcher que `y` existe » ; D63, « `x` veut que `y` n'existe pas » ; [hypothèses](../hypotheses.md), VM, « tout être nécessaire veut que n'existe aucune chose `Ma` » ; [résultats](../resultats.md), T98 (c), « La preuve n'emploie rien de `Ma` ».
- **Type** : équivoque (contrainte 5).
- **Énoncé** : `Souffre(x)` se dit de celui qui souffre, `Lésé(w)` de celui qui a subi, `Erre(x)` de celui qui se trompe. Sous ces lectures, « empêcher `y` » n'est pas empêcher la souffrance : c'est empêcher que la victime existe.
- **Preuve** : lire VM sous S. « Tout être nécessaire veut que n'existe aucune chose qui souffre. » Qui veut qu'un enfant ne souffre pas ne veut pas que l'enfant ne soit pas. T98 (c) reste valide, et n'est plus l'objection de la souffrance. De même, Nat et Lib sous S parlent de qui a choisi la victime, non sa peine. Dans 𝔑★ (T97 (b)), un seul `c` est le mal, celui qui souffre, celui qui est lésé et celui qui ignore : le modèle ne sépare rien de ce que l'objection sépare.
- **Correction demandée** : lire les ponts sur le fait que `y` soit `Ma`, non sur son existence : « `x` sait que `y` est `Ma` » (c'est M8-8 (b)), « `x` peut empêcher que `y` soit `Ma` », « `x` veut que `y` ne soit pas `Ma` » ; Eff de même. T98 garde sa forme. Et un modèle pour T97 (b) où la victime, l'ignorant et la chose mauvaise sont distincts.
- **Qui elle sert** : `¬G`. Tel qu'écrit, le théiste nie VM à bas prix : « il ne veut pas que cet enfant n'existe pas ». Corrigé, il doit nier « il veut que cet enfant ne souffre pas ». Elle me sert aussi : l'objet que ma fiche m'attribue est la souffrance.

### Mo-2. « Requis » ne dit pas que le mal est requis

- **Cible** : D64, « `Req(y, z) := □(E(z) → E(y))` » ; « Un mal que ne requiert aucun bien qui l'emporte sur lui » ; et « Exclut : qu'un bien qui existerait sans ce mal le compense. »
- **Type** : définition qui ne dit pas ce que sa glose dit ; même racine que Mo-1.
- **Énoncé** : `Req` demande que la chose existe partout où le bien existe, non qu'elle y soit mauvaise. Or D38 n'exclut pas « une valeur qui change d'une situation à l'autre ». Un bien qui existerait sans ce mal le compense donc, contre la clause « Exclut ». Le défaut vaut déjà sous la lecture M, celle des encodages.
- **Preuve** : contre-modèle, contrôlé par script. Trois situations : `r = {g, c, d}`, `s2 = {g, c, d}`, `s3 = {g}` ; `g → c`, `g → d` dans `r` et `s2` ; `Mauvais(c)` dans `r` seulement ; `Bon(d)`, `Empo(d, c)` dans `r`. En `s2`, le bien `d` existe et `c` n'est pas mauvais. Pourtant `Req(c, d)` est vraie, `Grat(c)` fausse, et Bpg vraie.
- **Correction demandée** : `Req_m(y, z) := □(E(z) → E(y) ∧ Ma(y))`, et `Grat` avec `Req_m`. T99 (c) devient plus large : si `z` est inévitable et si `y` n'est pas un mal dans toute situation, `z` ne requiert pas ce mal, que `y` soit contingent ou non.
- **Qui elle sert** : `¬G`. Tout mal gratuit au sens du brouillon l'est au sens corrigé, non l'inverse : Grt devient plus facile à tenir, Bpg plus lourde.

### Mo-3. Le motif « il est bon » n'est pas dans la route

- **Cible** : hypothèses, VM, Vg, Vl ; T98 (b) ; « le motif allégué est « il est bon », que ni D2 ni aucune lecture de H4 (D41) ne change en un vouloir ».
- **Type** : prémisse cachée ; cible déplacée de H4 vers `G`.
- **Énoncé** : l'objection de la souffrance dit : un être bon ne le voudrait pas. VM dit : tout être nécessaire, bon ou non, ne le veut pas. Le « bon » a disparu de la route et n'est plus qu'un coût de VM. T98 paraît donc atteindre `G` là où l'objection n'atteint que « `G` et H4 ».
- **Preuve** : scinder VM. **Bvm** : « ce qui est bon veut que n'existe aucun mal qu'il connaît », dit de toute chose. Alors H4_V, Bvm et KM donnent VM. Sans H4_V, les prémisses Exm, KM, PM, Bvm, Eff ne donnent que ceci : aucun être nécessaire n'est bon. Témoin où `G` reste vraie : 𝔑, `Mauvais(c)`, `Connaît(g, c)`, `Peut(g, c)`, `g` non bon. Et Bvm n'est pas dans le sens de « bon » : D38, « Dit de quelqu'un, il ne dit pas qu'il agit bien ».
- **Correction demandée** : inscrire Bvm avec son refus ; écrire T98 en deux temps, « aucun être nécessaire n'est bon », puis « `¬G` si H4_V » ; faire de même pour Vg et Vl. Au bilan, objet « Souffrance », dire que la cible est H4.
- **Qui elle sert** : `G`, surtout impersonnel : qui tient un être nécessaire ni bon ni connaissant nie H4_V ou KM sans rien perdre. À la même mesure, elle coûte au théiste. Il a signé en M5 : « « Dieu est bon », chez moi, dit une valeur, non une conduite. » Il peut donc nier Bvm sans se contredire ; mais son « bon » ne promet alors rien à qui souffre, et cela doit figurer dans le coût de ce refus.

### Mo-4. « Devoir empêcher » n'est écrit nulle part

- **Cible** : [bilan](../bilan.md), table « Ce que chaque cas donne à vivre », « devait être empêchée, ou servir un bien » ; question 3, « Un être bon qui sait et peut doit-il vouloir empêcher tout mal » ; hypothèses, Mm, « dire ce qu'un être bon doit choisir ».
- **Type** : passage d'un mot à un autre sans prémisse (contrainte 5) ; asymétrie de charge (7).
- **Énoncé** : aucune route de M8 ne contient de devoir : ni `Doit`, ni `EnVertu`. Je n'en trouve donc aucune qui passe en symboles de « c'est un mal » à « qui peut l'empêcher le doit ». Mais le bilan et les questions y passent en français. De VM (« il veut ») ne suit pas « devait » : T93 (e) a montré la même chose pour un but. Et D56 ne peut pas l'écrire : « `Doit` n'écrit ni interdire ni s'abstenir », et ne dit que faire exister.
- **Preuve** : 𝔑, `Bon(g)`, `Mauvais(c)`, `Connaît(g, c)`, `Peut(g, c)`, rien de dû. Même modèle pour une créature : `{c, v} / ∅`, `Bon(c)`, `Mauvais(v)`, `Connaît(c, v)`, `Peut(c, v)`, rien de dû.
- **Correction demandée** : inscrire
  - le terme premier `DoitE(x, y)`, « `x` est tenu d'empêcher que `y` existe » (ou « soit un mal », selon Mo-1), et sa forme « en vertu de `w` » ;
  - **Pem**, le pont : « Quiconque sait qu'une chose est un mal et peut l'empêcher est tenu de l'empêcher. » Il est dit de tout être ;
  - **Nmq** : « Un être nécessaire ne manque à rien de ce qu'il est tenu d'empêcher » ;
  - les deux routes de la partie C (S2 et sa sœur), et récrire les trois passages cités avec ces mots.
- **Qui elle sert** : les deux camps : Pem entre dans une route de chaque côté. Elle me sert : elle rend à M8 le mot qui est mon objet. À déclarer pour M7-13.

### Mo-5. Un seul mot, deux vouloirs

- **Cible** : D63 ; Eff, « Aucun être nécessaire n'a à la fois la connaissance d'une chose, le pouvoir de l'empêcher et la volonté qu'elle n'existe pas » ; VM.
- **Type** : équivoque ; restriction non motivée.
- **Énoncé** : VM est plausible si « vouloir » est souhaiter, toutes choses égales. Eff est plausible si « vouloir » est décider, tout pesé. Au premier sens, Eff est douteuse : on souhaite, et on s'abstient pour une raison. Au second, VM suppose que rien ne pèse contre. D63 ne choisit pas. De plus Eff n'est dite que des êtres nécessaires, sans motif ; or on voit mal pourquoi savoir, pouvoir et vouloir suffiraient chez lui et non chez une créature.
- **Preuve** : hypothèses, Eff, nomme déjà « un vouloir concurrent, par exemple » : c'est dire que `Veut` y est le premier sens. Le refus de Vg le mêle aussi : « il existe et laisse vouloir un mal que rien ne requiert » ; ne pas vouloir qu'une chose cesse n'est pas la vouloir.
- **Correction demandée** : fixer dans D63 un seul des deux sens, relire VM, Vg, Vl et Eff avec lui, et dire pourquoi Eff ne vise que les êtres nécessaires ; corriger le refus de Vg : « il existe et ne veut pas empêcher un mal que rien ne requiert ».
- **Qui elle sert** : `G` : les deux ponts ne sont plus plausibles ensemble gratuitement.

### Mo-6. Compenser n'est pas permettre

- **Cible** : D64 ; Vg ; Bpg, « Coût métaphysique : pour chaque mal, un bien existe qui l'exige et le dépasse » ; T100, « La liberté peut justifier de ne pas vouloir empêcher ».
- **Type** : prémisse cachée ; coût tu (contrainte 3) ; asymétrie de charge.
- **Énoncé** : trois pas manquent.
  1. **De « l'emporte » à « on peut laisser faire ».** « Justifier » n'a aucun terme en M8. La prémisse est : **Cmp**, « Nul n'est tenu d'empêcher un mal que requiert un bien qui l'emporte. »
  2. **Pour qui ?** Rien ne dit que ce bien revienne à celui qui souffre. `BonPour`, que je signalais en M5, est au bilan « non traité » : c'est ici qu'il manque.
  3. **Et la créature ?** Bpg et Cmp ensemble donnent : nul n'est tenu d'empêcher aucun des maux qui existent. Qui laisse un enfant se noyer aurait laissé faire un bien plus grand. Même mesure pour la liberté : si le libre choix d'un autre dispense un Dieu d'empêcher, dire pourquoi il n'en dispense pas un témoin.
- **Preuve** : soit `y` un mal existant ; Bpg : il n'est pas gratuit ; Cmp : nul n'est tenu de l'empêcher. Contrôlé par script.
- **Correction demandée** : inscrire Cmp ; ajouter au coût de Bpg la ligne 3 ; remplacer « peut justifier » par « peut être allégué comme motif de » ; à Lib, la même question pour la créature.
- **Qui elle sert** : `¬G` surtout, par un coût de plus sur Bpg. Contre l'autre camp, à la même mesure : qui répond « ce mal a servi » sans Dieu emploie Cmp aussi.

### Mo-7. Des sœurs dites absentes, et qui sont là

- **Cible** : résultats, récapitulation, « T98 : T65 (a), (d) ; T99, T100 : non trouvée » ; T100, « **Sœur** : non trouvée avec motif. » ; bilan, « ignorer, ou savoir ».
- **Type** : route sans sa sœur ; deux mesures.
- **Énoncé** : SG est comptée comme sœur de T98. Or Grt dit qu'une chose mauvaise existe, et Nat aussi, sous la lecture M. Grt, SG donnent donc `G` ; Nat, SG aussi. Si SG vaut pour T98, elle vaut pour T99 et T100 ; si elle ne vaut pas, faute de motif, elle ne vaut pour aucune. Pour le silence, la paire est mal séparée : Ign contient Savc. Donc Ign et Nk donnent `G` : c'est la même ignorance qui sert les deux camps, non « ignorer » d'un côté et « savoir » de l'autre.
- **Preuve** : D65 : `Ign(y)` comprend `E(y)`, `¬□E(y)` et `∃z Connaît(y, z)` ; c'est Savc. Modèle commun d'Ign et Nk : 𝔑, `Connaît(c, c)`. Témoin sans Nk : modèle 2, `Connaît(a, a)`.
- **Correction demandée** : inscrire ces trois sœurs ; récapitulation : « T99, T100 : T65 (d), même constat » ; bilan, T103 : « Mc ou Nk ». SG vient de moi, et je répète que je ne l'appuie pas.
- **Qui elle sert** : `G`.

### Mo-8. Np n'a pas d'appui à perdre

- **Cible** : hypothèses, Lj : pris largement, « il retire aussi Exb, donc T65 (e) et T67 (a) du côté du bien, et l'appui de Np ».
- **Type** : position mal rendue, la mienne ; asymétrie.
- **Énoncé** : Np est inscrite en M7 « sans appui depuis M5 ». Elle n'est pas non plus un jugement de bien ou de mal : j'ai refusé M7-7 (c). Lj, même large, ne lui retire rien. En revanche le brouillon tait ce que Lj retire à tous : Exm, donc T98 et T65 (d) ensemble ; et, pris étroitement mais jugé vrai de nous en général, il dit à une créature qu'elle ne sait jamais si un mal est à empêcher.
- **Correction demandée** : retirer « et l'appui de Np » ; écrire « Exb et Exm » ; ajouter le prix pour les créatures : « sous Cmp, qui ne peut juger de la compensation ne peut juger s'il était tenu d'empêcher ».
- **Qui elle sert** : moi, pour la première moitié ; `¬G` pour la seconde, qui alourdit une réponse du théiste.

### Mo-9. « Tort » et « faute » sont des mots de devoir, et on ne le dit pas

- **Cible** : D61, « `w` a subi un tort » ; D60, ligne T ; D65, « `y` ne connaît pas `x` par sa faute » ; bilan, M8-7.
- **Type** : prémisse portée par un mot (contraintes 5 et 9).
- **Énoncé** : subir un tort n'est pas subir un malheur : un tort suppose que quelqu'un a manqué à ce qu'il devait. « Par sa faute » suppose que l'on devait chercher. Aucun des deux liens n'est écrit, et D61 n'est pas au tableau « Croisements de sens », où `Faute` figure. Ainsi une victime d'un séisme serait `Lésé` ou non, sans que rien ne le dise ; et sous T, `Ma` mêle une valeur et un devoir violé.
- **Preuve** : `Lésé(c)` au modèle 𝔑, avec `Doit` et `Mauvais` vides, satisfait D61 : un tort sans auteur, sans devoir et sans mal. La définition l'admet et ne le signale pas.
- **Correction demandée** : ajouter `Lésé` au tableau des croisements, avec `Doit` et `Mauvais` ; dire dans D61 que l'auteur et le devoir ne sont pas écrits ; inscrire à part « un tort suppose que quelqu'un a manqué à ce qu'il devait » et « ne pas savoir par sa faute suppose qu'on était tenu de chercher », chacune avec son refus. Garder les termes premiers.
- **Qui elle sert** : aucun camp. Elle me sert : elle ramène deux mots vers l'obligation.

### Mo-10. La table de ce que chaque cas donne à vivre

- **Cible** : bilan, même table : « devait être empêchée, ou servir un bien » ; « peut être attendu comme réparé » ; « reste, avec un fondement indifférent » ; « ne reçoit que la réponse de ceux qui la voient ».
- **Type** : asymétrie ; prémisses tues.
- **Énoncé** : quatre écarts.
  1. Première colonne : « veut empêcher » ne donne ni « devait » (Mo-4), ni « réparé » (Rpr est une autre prémisse).
  2. Avec le constat, KM, PM et Eff, cette colonne n'a pas de modèle : c'est T98. Elle décrit un cas que le module exclut, sauf à nier l'un des trois ponts, ce qu'elle ne dit pas.
  3. Deuxième colonne : ne pas vouloir qu'une chose cesse n'est pas être indifférent ; `¬Veut(g, y)` ne dit rien d'autre que l'absence d'un vouloir.
  4. Troisième colonne : « ne reçoit que » est privatif, d'un seul côté. Sous la deuxième colonne aussi, la réponse vient de ceux qui la voient, si l'être nécessaire se tait.
- **Correction demandée** : colonne 1, « voulue empêchée, et pourtant là ; dire ce qui a manqué, savoir, pouvoir ou faire » ; « peut être attendu comme réparé » sous Rpr seulement ; colonne 2, « nul vouloir contre elle n'est affirmé » ; colonne 3, « reçoit la réponse de ceux qui la voient ».
- **Qui elle sert** : 1 et 2, aucun ; 3, `G` ; 4, `¬G`.

### Mo-11. La paire de mon objection 3 est close, mais non par ce qui est dit

- **Cible** : bilan, renvois : « traité : T100 (c), T67 (a), (f) ; la remontée porte l'un comme l'autre, sous H2_s ».
- **Type** : renvoi mal traité ; deux remontées confondues.
- **Énoncé** : par la cause, sous H2_s, un être nécessaire a un effet mauvais dès qu'un contingent est mauvais : T66 (d), T67 (f). Par la valeur, il est lui-même mauvais, ou bon, sous Or_M ou Or_B avec L7 : T67 (a), qui n'a pas H2_s parmi ses prémisses. Le mot « remontée » couvre les deux, et « avoir un effet mauvais » n'est ni « être mauvais », ni « avoir manqué à un devoir ».
- **Preuve** : 𝔑, `Bon(g)`, `Mauvais(c)` : H2_s vraie, `g` a un effet mauvais et n'est pas mauvais.
- **Ce que je constate** : ma question au théiste a reçu sa réponse en M5. Il nie H4_I, donc accorde la première remontée ; il nie Or_M et dit : « Je n'ai trouvé aucune différence entre Or_B et Or_M. » Il pose que Dieu est bon, il ne le tire plus du bien des choses. Je n'ai rien à demander de plus : le coût est payé et déclaré.
- **Correction demandée** : « traité : par la cause, T66 (d), T67 (f), sous H2_s ; par la valeur, T67 (a), sous Or_B ou Or_M et L7 ; réponse du théiste en M5 ; de « cause d'un mal » à « en faute », il faut Pem ou un autre pont ».
- **Qui elle sert** : `G` : une demande de moins contre le théiste. Je retire la paire de ma fiche.

### Mo-12. « Bon » passe de ce qui vaut à qui agit bien, deux fois

- **Cible** : Mm, « dire ce qu'un être bon doit choisir » ; D68, « `x` mérite qu'on le loue d'être bon » ; T101, « l'argument du meilleur monde ».
- **Type** : équivoque.
- **Énoncé** : Mm est dite de tout être nécessaire, son motif est « un être bon choisit le meilleur » : même défaut que Mo-3. Et le motif, même mesure, mettrait en défaut toute créature qui choisit moins que le meilleur possible. De plus `Empo` compare deux choses, non deux mondes : le nom promet plus que l'énoncé. Dans D68, on loue d'ordinaire quelqu'un d'agir bien ; `Bon` ne dit que la valeur. T106 porte donc sur « avoir de la valeur », et le mérite dont on dispute porte sur la conduite.
- **Correction demandée** : Mm : nommer le motif comme prémisse à part, dite de tout être bon, avec son prix pour les créatures ; T101 : « argument du meilleur choix » ; D68 et T106 : préciser que `Bon` est pris au sens de D38 et que la forme sur « agir bien » n'est pas écrite.
- **Qui elle sert** : `G`, dont deux routes adverses perdent leur appui de langue.

## B. Hypothèses

« Écarte » : je n'emploie pas et je ne nie pas. Coût commun : épistémique, je ne dis pas ce qu'il en est.

### Celles du brouillon

| Énoncés | Choix | Coût, ou motif |
|---|---|---|
| **Exs** | **assumée**, sans appui, au sens S_r, ressenti comme douleur | épistémique : aucun critère d'enregistrement (M5-8, M8-1). Motif, non appui : mes objections de fiche parlent d'êtres « capables de souffrir » et n'ont pas d'objet sans elle |
| Exm, Sm, Cm, Exl, Nat, Irr, Grt et leurs négations | écartées | épistémique ; existentiel : à qui dit « j'ai mal », je ne dis pas que c'est un mal |
| Lib, Bpg | écartées, comme négations de Nat et de Grt | le même |
| KM, PM, VM, Vg, Vl, Eff, Mm, Rpr, Mc, Bn, Lo | écartées, sans les nier : chacune est vraie si `¬G`, la nier affirmerait `G` | épistémique |
| Nk ; SG (M5) | écartées, sans les nier : la nier affirmerait `¬G` | épistémique |
| Rpa, Rpn, PMM, Mér et leurs négations | écartées | épistémique |
| Ign, Savc et leurs négations | écartées | épistémique : je n'ai pas pris position sur `Connaît` ni sur ma propre contingence |
| Prn | écartée, avec Exm | épistémique |
| Lj, étroit | **tenu**, comme refus d'établir : je n'ai de preuve ni de Grt, ni de Bpg | épistémique : je ne sais pas non plus juger quand une créature laisse faire « pour un bien » |
| Lj, large | écarté | il ôterait à chacun Exm et Exb |
| Om_A, Om_C, Om_E, Kall, Imm_K, Imm_C, Cnst | écartées, sans les nier, de même | épistémique |
| Om_U | écartée ; elle équivaut à `¬G` (T104 (a)) | épistémique |
| Pier | écartée, sans la nier ; la tenir affirmerait `G` | épistémique |

Définitions : D59, D62 et D66 à D67 acceptées comme sens de mots ; D60 à D65 et D68 acceptées sous Mo-1, Mo-2, Mo-5, Mo-9 et Mo-12. T97 à T107 : je les tiens comme des « si, alors », sans tenir leurs prémisses, si le vérificateur les confirme ; T98 (c) sous Mo-1 ; T99 sous Mo-2.

### Celles qui manquent

Provenance : le moraliste, sauf mention. Aucune n'est appuyée. Je les écarte toutes ; je demande qu'elles soient inscrites.

| Nom et texte | Si tu la nies | Accepter coûte aussi | Sert |
|---|---|---|---|
| **Bvm.** Ce qui est bon veut que n'existe aucun mal qu'il connaît. | une chose bonne connaît un mal et ne veut pas qu'il cesse. Aucune contradiction : 𝔑, `Bon(g)`, `Mauvais(c)`, `Connaît(g, c)`. Épistémique : dire ce que « bon » promet alors | « bon » dit une conduite, contre D38 ; et vaut des créatures bonnes | `¬G`, avec Exm, KM, PM, H4_V, Eff (S1) |
| **Pem.** Quiconque sait qu'une chose est un mal et peut l'empêcher est tenu de l'empêcher. | quelqu'un sait, peut, et n'est pas tenu. Aucune contradiction : le même modèle avec `Peut(g, c)`. Épistémique : dire ce qui l'en dispense, ou ce qu'on reproche à qui laisse faire | nul n'est dispensé : ni un Dieu, ni celui qui a déjà tout donné | **les deux** (S2 et sa sœur) |
| **Nmq.** Un être nécessaire ne manque à rien de ce qu'il est tenu d'empêcher. | un être nécessaire existe et manque à un devoir. Aucune contradiction : 𝔑, `DoitE(g, c)`. Métaphysique | que cet être soit de ceux qui peuvent devoir | `¬G` ; vraie si `¬G` |
| **Cpe.** Une chose sait qu'une chose qui existe est un mal, et peut l'empêcher. | nul ne sait et ne peut à la fois. Aucune contradiction : modèle 1. Métaphysique, une absence ; existentiel | Exm, qu'elle contient | **les deux** |
| **Dme.** Quelqu'un est tenu d'empêcher un mal qui existe. | nul ne l'est. Aucune contradiction : modèle 1. Métaphysique, une absence ; existentiel : aucun reproche à qui a laissé faire | un devoir manqué, dont il faut dire l'origine | **les deux** (S3 et sa sœur) |
| **Cmp.** Nul n'est tenu d'empêcher un mal que requiert un bien qui l'emporte. | on est tenu d'empêcher même au prix d'un plus grand bien. Aucune contradiction. Épistémique : dire ce que « l'emporte » veut dire alors | la victime peut n'avoir aucune part à ce bien | `¬G`, dans S3 ; sert aussi de motif à qui répond par Bpg |
| **Sans_E.** S'il n'existe aucun être nécessaire, nul n'est tenu d'empêcher quoi que ce soit. | un devoir d'empêcher, sans être nécessaire. Aucune contradiction : `{c, v} / ∅`, `DoitE(c, v)`. Épistémique : dire en vertu de quoi | la même question, reportée sur cet être | `G` ; vraie si `G` |
| **Avec_E** (miroir). S'il existe un être nécessaire, nul n'est tenu d'empêcher quoi que ce soit. | un être nécessaire et un devoir d'empêcher. Aucune contradiction : `{g, c, v} / {g}`, `DoitE(c, v)`. Métaphysique | rien n'est plus reprochable à qui laisse souffrir | `¬G` ; vraie si `¬G`. Motif allégué : ce qui arrive sert (Bpg, Cmp), pour les maux qui existent |

**Signalée, non inscrite : H4_A**, une lecture de H4 au sens « agit bien » : tout être nécessaire fait tout ce à quoi il est tenu. C'est elle que l'on entend souvent par « Dieu est bon », et aucune lecture de D41 ne la dit. Défaut, dit : si rien n'est dû, elle est vraie à vide.

## C. Mes routes

Je n'en tiens aucune comme preuve : je n'en tiens pas les prémisses. Je les écris à la même force des deux côtés.

| Route | Prémisses | Conclusion | Celles que je tiens |
|---|---|---|---|
| **S1**, le bon qui voudrait | Exm, KM, PM, H4_V, Bvm, Eff | `¬G` | aucune. Sans H4_V : « aucun être nécessaire n'est bon » |
| **S2**, le devoir d'empêcher | Exm, KM, PM, Pem, Nmq | `¬G` | aucune |
| **S2, sœur** | Cpe, **Pem**, Sans_E | `G` | aucune |
| **S3**, le devoir contre la compensation | Dme, KM, PM, Vg, Eff, Cmp | `¬G` | aucune |
| **S3, sœur** | **Dme**, Sans_E | `G` | aucune |

Dérivations. **S1** : `g` nécessaire, `y` le mal ; `g` est bon (H4_V), connaît `y` (KM), donc le veut absent (Bvm), et le peut (PM) ; Eff l'exclut. **S2** : `g` connaît `y` et peut l'empêcher, donc y est tenu (Pem) ; `y` existe, contre Nmq. **Sœur** : Cpe et Pem donnent quelqu'un de tenu ; Sans_E donne `G`. **S3** : soit `x` tenu d'empêcher le mal `y` ; Cmp : `y` est gratuit ; s'il existe un `g` nécessaire, Vg, KM, PM donnent ce que Eff exclut. **Sœur** : Sans_E. Partout, `¬G` donne `□¬G` et `G` donne `□G` (T3d).

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| S1 | modèle 2, `Mauvais(a)` | `G` vraie : Exm : modèle 1, `Bon(a)`. Les autres dans 𝔑, `Mauvais(c)`, avec `Bon(g)`, `Connaît(g, c)`, `Peut(g, c)`, `Veut(g, c)`, moins : KM, `Connaît` et `Veut` ; PM, `Peut` ; H4_V, `Bon` et `Veut` ; Bvm, `Veut` ; Eff, rien |
| S2 | modèle 2, `Mauvais(a)` | `G` vraie : Exm : modèle 1. Les autres dans 𝔑, `Mauvais(c)`, avec `Connaît(g, c)`, `Peut(g, c)`, `DoitE(g, c)`, moins : KM, `Connaît` et `DoitE` ; PM, `Peut` et `DoitE` ; Pem, `DoitE` ; Nmq, rien |
| S2, sœur | `{g, c, v} / {g}`, `g → c`, `g → v`, `Mauvais(v)`, `Connaît(c, v)`, `Peut(c, v)`, `DoitE(c, v)` | `¬G` vraie : Cpe : `{c} / ∅` ; Pem : `{c, v} / ∅`, les mêmes sans `DoitE` ; Sans_E : le même avec `DoitE(c, v)` |
| S3 | `{c, v} / ∅`, `Mauvais(v)`, `DoitE(c, v)` | `G` vraie : Dme : 𝔑. Les autres dans `{g, c, v} / {g}` ci-dessus, `DoitE(c, v)`, avec `Connaît(g, v)`, `Peut(g, v)`, `Veut(g, v)`, moins : KM, `Connaît` ; PM, `Peut` ; Vg, `Veut` ; Eff, rien ; Cmp : on ajoute `d`, `g → d`, `Bon(d)`, `Empo(d, v)`, sans `Veut` |

**Sur la force des sœurs.** S2 et sa sœur partagent Pem ; ce qui les sépare est un « si » de chaque côté : « cet être ne manque à rien » ou « sans lui, nul n'est tenu ». S3 et sa sœur partagent Dme, et la sœur est plus courte : Sans_E concentre en une prémisse ce que S3 écrit en cinq. Le nombre ne mesure rien.

**Même mesure sur Pem.** Si Pem est vraie, toute créature qui sait un mal, pouvait l'empêcher, et l'a laissé, a manqué à un devoir. Qui emploie S2 contre Dieu se l'applique. Qui veut Pem pour les créatures et non pour Dieu, ou l'inverse, doit une différence nommée, écrite comme prémisse.

### Contrôle

Script `routes.py`, dossier temporaire `t1_m8_moraliste`, hors dépôt, code de retour 0, aucun échec.

- **Validité et nécessité de chaque prémisse** de S1, S2, S3, leurs sœurs, S1 sans H4_V, Bpg avec Cmp, Grt avec SG, Nat avec SG, et la forme de T98 (b). Les prémisses y sont des clauses universelles ; `N`, `Grat` et « non choisie » y sont des prédicats libres. Avec autant de choses que de constantes (trois), cette recherche est complète pour ces clauses, si mon encodage est juste. « Sait que c'est un mal » y est encodé par `Connaît` et `Ma`, faute du terme de M8-8 (b). Deux routes fausses, mises exprès, sont refusées.
- **Modèles écrits ci-dessus**, évalués sur les définitions, situation par situation, dont le contre-modèle de Mo-2.
- **Ign entraîne Savc** : 4096 modèles, deux choses, deux situations, sans cause ; la preuve est celle de Mo-7, à la main.
- **Non contrôlé** : l'encodage, relu par moi seul ; les formes corrigées de Mo-1 (« que `y` soit `Ma` ») et de T99 (c) dans Mo-2 ; H4_A ; « en vertu de » ; les modèles de Mo-9 et de Mo-11, faits à la main.

## D. Les trois objections

### Le contrôle des mots

| Mot | Sens fixé avant M8 | Dans M8 |
|---|---|---|
| mal | M5, D38 : `Mauvais`, une valeur ; Priv, à part | gardé sous M. S, T et E sont d'autres mots : annoncés, mais dits de la victime (Mo-1) |
| tort | aucun trouvé en M5 | terme nouveau, D61 ; mot de devoir, lien non dit (Mo-9) |
| devoir empêcher | aucun : D56 ne dit que faire exister | aucun terme ; le français y passe trois fois (Mo-4) |
| permettre | aucun | le mot n'est employé d'aucun mal ; l'idée passe par « justifier » et « l'emporte » (Mo-6) |

### Un être bon est-il tenu d'empêcher ?

1. **Pas par le sens des mots.** D38 : « bon » dit une valeur. Le modèle de Mo-4 a un être bon, qui sait, qui peut, un mal, et rien de dû ; un Dieu ou une créature, le même modèle.
2. **S'il l'est, ce n'est pas parce qu'il est bon.** Pem ne contient pas « bon » : elle lierait aussi bien un méchant, et c'est lui qu'on blâme. Être bon, au sens d'agir bien, serait s'acquitter de ce devoir, non en être la source. « Un être bon doit empêcher » joint deux énoncés : quiconque sait et peut le doit ; un être bon fait ce qu'il doit.
3. **En vertu de quoi ?** Je ne sais pas. Quatre réponses s'écrivent avec `EnVertu`, une fois étendu à l'empêchement : de celui qui souffre ; de l'être tenu lui-même ; d'un autre ; de rien. La première est niée par Ov_F dès que la victime n'est pas nécessaire. Sous Ov_d, un Dieu ne serait tenu qu'en vertu d'un être nécessaire, donc de lui-même s'il est seul. J'écarte les Ov, comme en M7.
4. **« Dieu n'est tenu à rien. »** Je ne peux pas le tenir en général : Np lie quiconque affirme et à qui l'on demande sa preuve. Que Dieu ne soit pas tenu d'empêcher reste ouvert. Prix pour qui le dit : on ne peut plus le louer de n'avoir manqué à rien.

### Mes positions

| Objection | Position | Raison | Coût, classé |
|---|---|---|---|
| **Souffrance** | n'atteint pas `G` seul ; atteint « `G`, avec un être bon qui sait et peut » si l'on ajoute Bvm ou Pem, et ce qui les accompagne (S1, S2). J'écarte ces ponts sans les nier. Je tiens Exs | aucun pont n'a d'appui, et Pem sert aussi `G` | logique : aucune contradiction trouvée. Épistémique : je ne dis pas si laisser souffrir est un manquement. Existentiel, à part : à qui souffre, je ne peux dire ni que c'est un mal, ni que quelqu'un devait l'empêcher, ni le contraire |
| **Silence** | n'atteint pas `G` seul ; Mc est un pont de même espèce : de « bon, et peut se faire connaître » à « se fait connaître ». J'écarte Ign, Mc, Nk | le même constat sert les deux (Mo-7) ; et Np n'y aide pas : qui se tait n'affirme rien, et ne doit pas de preuve à ce titre | logique : aucune. Épistémique : je ne dis pas si se taire est manquer à quelqu'un. Existentiel, à part : qui a cherché sans rien entendre ne reçoit de moi aucun reproche, ni aucune excuse pour celui qui se tait |
| **Attributs** | T104 à T106 tenus comme « si, alors » ; aucune position sur leurs prémisses | D2 ne porte aucun de ces attributs ; la même forme frappe un fondement impersonnel (T51 (c)) | logique : aucune. Épistémique : je ne dis pas quel Dieu reste possible quand on lui ajoute ces mots. Existentiel : aucun trouvé |

Même mesure : je demande à qui dit « Dieu devait l'empêcher » de tenir Pem pour lui-même ; à qui dit « Dieu avait ses raisons », de dire pourquoi un homme qui laisse faire ne peut pas dire la même chose.

### Ce qui me sépare du sceptique dans M8, et ce qui ne m'en sépare pas

- **M'en sépare** : Np et Eb_O, comme en M7. Il écrit : « je ne peux donc reprocher à personne un manquement » ; je peux en reprocher un, celui de ne pas répondre de ce qu'on affirme, à une créature ou à un Dieu qui parlerait. Dans M8, Eb_O n'entre dans aucune route : elle est écrite avec `Doit`, non avec `DoitE`. Exs, que j'assume : je ne sais pas ce qu'il en dira.
- **Ne m'en sépare pas** : tout ce qui mène à `G` ou à `¬G` dans ce module ; aucun pont tenu ; Grt et Bpg toutes deux sans preuve ; la même réserve sur Mc et Nk.
- **Pour M7-13**, sans la trancher : sur les routes de M8, ma position fait double emploi avec la sienne. Ce que j'apporte est une question et ses termes (Mo-1, Mo-4, Mo-6). Avis intéressé.

## E. Les huit décisions

| N° | Option | Pourquoi, et ce qu'elle sert | Ce qu'elle coûte | Ce que je redouterais |
|---|---|---|---|---|
| M8-1 | (a), lecture de travail | aucun camp trouvé. (c′) m'arrangerait : elle établirait Exs, que je tiens sans appui | Exs reste une hypothèse, même pour qui souffre | (b) : `Lésé` et `Faute`, mots de devoir, entreraient comme observés |
| M8-2 | (a), sous Mo-1 | aucun. Chaque lecture garde ses prémisses | dire à chaque fois laquelle | (c) : toute souffrance serait un mal par le mot ; Sm deviendrait une définition |
| M8-3 | (a) | aucun | T104 reste sous « si » | (c) : `¬G` par définition |
| M8-4 | (a), avec `Req_m` (Mo-2) | (a) aucun trouvé ; ma correction sert `¬G` | Bpg devient plus lourde à tenir | (b) sans relire T99 (c) |
| M8-5 | (a) | aucun | « l'emporte » peut tourner en rond | aucune |
| M8-6 | (a) | aucun ; m'arrange : je n'ai pas à peser | l'objection la plus courante, « tant de mal », reste sans énoncé | (b) avec une mesure choisie par un camp |
| M8-7 | (a), les ponts de Mo-9 inscrits à part | aucun trouvé | deux mots, `Faute` et `Doit`, dont le lien est dit et non défini | (b) : là où rien n'est dû, nul ne serait en faute, et Ign serait acquise à bas prix, vers `¬G` avec Mc |
| M8-8 | (b), par suite de Mo-1 | un peu `G` : KM demande un savoir de plus. M'arrange : on ne peut être tenu d'empêcher ce qu'on ne sait pas être un mal | un terme de plus ; le savoir des valeurs n'est écrit nulle part | (a) sans le dire : « il savait » voudrait dire « il savait que cela existait » |

M8-1 (b) touche en plus T12 (e), comme le dit le bilan ; je n'ai pas examiné la suite.

## F. Ce que je concède, ce que je n'ai pas contrôlé

**Je concède, sans y être forcé** :

1. La souffrance, seule, ne prouve rien contre `G`, ni contre « `G` et Dieu est bon » au sens de D38. Ma discipline n'a pas d'arme contre un camp ici.
2. Je n'ai aucun appui pour Pem, dont le refus me choque. Être choqué n'est pas une preuve.
3. Si je reproche un jour à quelqu'un d'avoir laissé souffrir, je devrai Pem, ou un pont voisin ; elle vaudra alors pour un être nécessaire qui sait et peut, ou je devrai dire la différence.
4. Je tiens pour dû de répondre de ce que l'on affirme, et je ne tiens toujours pas pour dû d'empêcher une souffrance. L'ordre était étrange en M7 ; il est plus lourd ici.
5. À la lettre, Np s'applique à celui qui dit « ce qu'on m'a fait est un mal » : si on le lui demande, il doit une preuve, ou l'aveu qu'il n'en a pas. Coût existentiel, et je le paie : cet aveu ne retire rien à ce qu'il a subi, et n'établit pas non plus que ce soit un mal.
6. La paire de l'objection 3 contre le théiste est close (Mo-11).
7. SG et AG, que j'ai proposées en M5, travaillent dans M8 sans motif connu. T98 donne à AG des raisons ; SG n'en a toujours pas. Sur ce point, le côté `¬G` est mieux fourni.

**Non contrôlé** : les démonstrations de T100, T101, T104 à T107 et L22, lues sans les refaire ; les textes de M2 à M4 cités par M8 ; le script du formalisateur, non vu ; les fiches des autres au-delà des lignes sur M5 et M7 ; les entrées de mes tables sans modèle écrit (Cmp niée) ; que mes huit hypothèses ne redisent pas une hypothèse d'un autre membre à ce tour.

**Position non prise** : S_v (souffrir est-ce vouloir que cela cesse) ; si une souffrance est une chose (Act n'en dit rien) ; si un animal souffre ; ma propre contingence ; la réparation d'un tort par un contingent.

Signé : le moraliste, 2026-12-24
