---
title: "Question de Dieu : M7, premier tour, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, dessein, obligation, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le sceptique

Brouillon examiné, au commit 387dc3b : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Aucune contribution d'un autre membre n'a été lue. Les dérivations sont à la main. Les modèles que j'ajoute (Sc-2, Sc-7, Sc-9, Sc-14, Sc-17, Sc-19) ont passé un petit script à moi, non versé : quatorze contrôles, aucun échec. Les cinq dérivations que j'ajoute ou modifie (Sc-7, Sc-8, Sc-9, Sc-14) n'ont eu aucun contre-modèle sur 300 000 modèles tirés, d'au plus trois choses et deux situations. Ce n'est pas une preuve : tout reste à contrôler par le vérificateur. Les énoncés que je propose (Cc, Ac_N) servent à éprouver le brouillon ; je ne tiens ni l'un ni l'autre.

## 1. Objections

### Sc-1. La question présuppose son objet, et le module ne le dit pas

- **Cible** : index.md l. 27 (question 1) ; definitions.md D55, l. 82 à 95 ; hypotheses.md l. 118 (Rb_L) ; bilan.md M7-2, l. 100.
- **Type** : présupposé non inscrit.
- **Énoncé** : « le but de l'existence » suppose que l'existence soit de ces choses qui ont un but, ou à qui un but manque. Le brouillon demande *quel* sens de « but », et *de quoi* ; il ne demande jamais si la question s'applique. Or « n'a pas de but » se lit de deux façons : une simple négation, vraie d'une pierre qui ne se propose rien ; ou un manque. Rb_L n'est que la première. Rien ne prévient le lecteur, qui entendra la seconde.
- **Preuve** : modèle 2, sans atome : Rb_L y est vraie pour les cinq lectures, et rien dans le modèle ne dit que `a` soit privé de quoi que ce soit. Passer de l'une à l'autre demande une prémisse (« une telle chose devrait avoir un but »), inscrite nulle part.
- **Correction** : D55, à ajouter : « « Ne pas avoir de but » est ici une négation, non un manque. Qu'une chose soit de celles à qui un but manquerait est un énoncé de plus, non inscrit. » Index, question 1 : « Que demande-t-on quand on demande le but d'une chose, d'une vie, de tout ; et la question s'applique-t-elle à chacune des trois ? » M7-2 : ajouter « (f) la question ne s'applique pas à l'existence prise en entier ». Je n'affirme pas (f) ; je dis qu'elle manque.
- **Profite à** : aucun camp. Elle ôte à l'un « sans Dieu, il nous manque un but » ; à l'autre, « nous avons découvert qu'il manque ».

### Sc-2. Le coût existentiel : des mots qui penchent, et pas de colonne pour qui suspend

- **Cible** : hypotheses.md l. 20, et table l. 128 à 144.
- **Type** : présupposé non inscrit ; deux mesures.
- **Énoncé** :
  1. « Que perd, et que garde, celui qui vit avec cela ? » : on ne *perd* que ce qui valait pour soi. C'est `BonPour`, que M7-5 n'inscrit pas. Le mot « coût » fait donc entrer une valeur que rien n'établit, dans un module qui sépare avec soin but et valeur.
  2. « Pertinent, non probant » ne dit pas *pertinent à quoi*.
  3. La table a une colonne pour chaque réponse, aucune pour qui ne répond pas. Le lecteur croira que suspendre ne coûte rien à vivre. C'est faux, et cela m'avantage.
  4. Quatre expressions penchent. « Un donneur qui aurait pu ne pas être » (l. 134) est faux : n'être pas nécessaire n'est pas être contingent. « Nul n'a manqué à le dire » (l. 135) suppose à gauche un reproche que rien n'écrit. « Malgré lui » (l. 140) suppose qu'il voulait le contraire. « Sans instance plus haute » (l. 136) dit plus que « sans instance nécessaire ».
- **Preuve** du quatrième point : `{a, b, c} / {a, d}`, `b → a`, `a → c`, `d → a` dans `s2`, `Vise(a, c, c)`. `¬G` est vraie, et le donneur `a` existe dans toute situation.
- **Correction** : l. 20 : « Il dit ce qui change pour celui qui vit avec l'énoncé. Il est pertinent pour qui doit vivre avec une réponse, non pour la vérité de cette réponse. L'appeler « coût » suppose que ce qui change vaille pour lui, ce que ce module n'établit pas (M7-5). » Et la question : « qu'est-ce qui change pour celui qui vit avec cela ? » L. 134 : « d'un donneur qui n'est pas nécessaire ». L. 135 : finir à « en vue de rien ». L. 136 : « sans instance nécessaire ». L. 140 : « aucune ne vaut ; aucune n'est mauvaise par cela seul », dans les deux colonnes. Ajouter une troisième colonne, « Pour qui suspend » :

| Énoncés | Pour qui suspend |
|---|---|
| Eb_D, Rb_D | ne pas savoir si l'on est là en vue de quelque chose ; peut-être le manquer sans le savoir, peut-être chercher ce qui n'est pas |
| Eb_A, Rb_A | se conduire vers des fins sans pouvoir dire ici que c'en sont |
| Eb_Fo, Rb_Fo | ne pas dire si l'on est utile à quoi que ce soit |
| Eb_V, Rb_V | vivre sans dire si cela vaut |
| Eb_O, Rb_O | agir ou s'abstenir sans dire si l'on y est tenu ; ne blâmer personne au nom d'un devoir, et ne s'en excuser non plus |

- **Profite à** : aucun camp. La troisième colonne ne coûte qu'à moi.

### Sc-3. T88 compte les pertes à deux mesures

- **Cible** : resultats.md T88, l. 80 à 88 ; index.md l. 41 ; bilan.md l. 33 et 34.
- **Type** : deux mesures ; statut trop fort.
- **Énoncé** :
  1. (b) n'est pas ce que `G` ôte. Sous Lim_F1c, *toute* chose sans cause est sans but donné, nécessaire ou non : `a`, dans le modèle 2 et dans ℭ, autant que `g`. `G` ne retire rien à cet être ; elle affirme qu'il y en a un.
  2. (a) est vraie par les mots : sans être nécessaire, rien n'est donné par un être nécessaire. Mise en face de (b), elle a l'air d'une découverte de même poids.
  3. (c) dit que `G` ne donne aucun but ; (d), que `¬G` n'en exclut aucun. Les deux autres cases manquent : `¬G` n'en donne aucun non plus ; et `G` n'en exclut aucun d'une chose causée. Tel quel, `G` paraît décevoir et `¬G` permettre.
- **Preuve** : `¬G` n'en donne aucun : modèle 2, en aucune des cinq lectures. `G` n'en exclut pas : 𝔑, `Vise(g, c, c)`. Pour 1 : la preuve de (b) ne prend de « nécessaire » que « sans cause directe ».
- **Correction** : T88 (b) : « Sous Lim_F1c, une chose sans cause n'a pas de but donné, qu'elle soit nécessaire ou non ; `G` et Lim_F1c donnent donc Nd. » (c) : « Ni `G` ni `¬G` ne donne un but donné : 𝔑 et modèle 2, `Vise` vide. » (d) : « Ni `G` ni `¬G` n'exclut un but donné d'une chose causée : 𝔑, `Vise(g, c, c)` ; ℭ, `Vise(a, c, c)`. » « En clair » : « l'absence de Dieu ne laisse aucun but qui viendrait de lui ; sa présence, à elle seule, n'en donne aucun. Pour le reste, l'une et l'autre laissent la question où elle était. » Retirer « Les deux pertes ne sont ni égales, ni comparées » et ce qui suit dans la phrase. Bilan l. 34 : « Ce qui n'a pas de cause n'a pas de but donné, sous chaque option ; `G` affirme une telle chose ».
- **Profite à** : `G`, un peu. Le texte actuel la chargeait.

### Sc-4. Du concevable au possible

- **Cible** : resultats.md l. 46 (« on peut être là… que Dieu existe ou non ») et l. 208 (« tout le reste leur demeure ouvert ») ; index.md l. 39 (« chacune peut être présente ou absente ») et l. 41 (« tout autre but reste possible »).
- **Type** : équivoque (contrainte 5).
- **Énoncé** : T86 montre que rien, dans les mots et le socle, n'interdit chaque cas. Elle ne montre pas que chaque cas soit possible au sens du cadre : du concevable au possible, il n'y a pas de passage gratuit (T6). De plus, la séparation est obtenue à bon compte : `Adopte`, `Concourt`, `Doit` sont des mots sans axiome, que l'on remplit comme on veut. Séparés dans la signature n'est pas séparés dans les choses.
- **Correction** : T86, « En clair », à ajouter : « Cela dit que rien, dans les mots et le socle, n'interdit ces cas ; non qu'ils soient possibles (T6), ni que les choses dont on parle soient aussi séparées que les mots. » Index l. 39 : « les mots et le socle n'excluent la présence ni l'absence d'aucune ». Index l. 41 : « aucun autre but n'est exclu ». Résultats l. 208 : « et rien, dans leurs thèses, n'exclut le reste ».
- **Profite à** : aucun camp.

### Sc-5. D51 appelle « but de `y` » la visée de `x`

- **Cible** : definitions.md D51, l. 28.
- **Type** : définition orientée.
- **Énoncé** : si `x` produit `y` en vue de `z`, `z` est d'abord ce que `x` cherche. Que ce soit *le but de `y`* est un pas de plus, que la définition fait sans le dire. Il porte tout l'intérêt de la question : si des parents ont un enfant pour qu'un champ soit cultivé, on ne dira pas sans discuter que c'est son but à lui. Et quand l'atome est `Vise(x, c, c)`, celui de presque toutes les tables, il ne dit qu'une chose : « `c` a été voulu ».
- **Correction** : D51, à ajouter : « Convention : ce que `x` vise en produisant `y` est appelé ici but de `y`. Que ce soit le but de `y` en un sens de plus (le sien, celui qu'il devrait suivre) n'est pas dit ; voir T93. Quand la fin est `y` lui-même, l'énoncé dit seulement que `y` a été voulu. »
- **Profite à** : aucun camp. Elle ôte à `G` le glissement de « voulu par Dieu » à « mon but » ; elle ôte à `¬G` ce qui rend Inc_N plausible, que la place soit déjà prise.

### Sc-6. « Le cas ordinaire » est opposé à un camp et refusé à l'autre

- **Cible** : hypotheses.md l. 118 (Rb_D : « le cas ordinaire (un outil) suffit »), l. 152 (Aut_n), l. 174 (Inc_N : « un enfant voulu »), l. 192 (Ov_F), l. 218 (Par_n) ; en face, l. 162 (Nob : « aucune observation ne l'établit, sous la clause M4-2 (a) »).
- **Type** : deux mesures.
- **Énoncé** : quand un cas de tous les jours gêne Aut_n, Ov_F ou Par_n, prémisses de routes vers `G`, il est cité comme un fait. Quand il servirait Nob, prémisse d'une route vers `¬G`, on rappelle que rien ne l'établit. La clause M4-2 (a) et la lecture M7-1 valent pour l'artisan, la promesse et l'enfant comme pour le malheur sans fruit.
- **Correction** : aux l. 152, 192 et 218, remplacer « c'est le cas ordinaire » (et « ce cas ordinaire ») par « c'est ce qu'on dit d'ordinaire ; rien ici ne l'établit (M4-2 (a), M7-1) ». L. 118 : « pour D, on cite un outil ; rien ici n'établit qu'il ait été visé ». L. 174 : « on dit d'un enfant voulu en vue de quelque chose qu'il se propose des fins ; rien ici ne l'établit ».
- **Profite à** : `G` sur trois lignes, `¬G` sur une (Inc_N), les deux sur Rb_D. Elle me coûte aussi : je ne peux pas invoquer mes propres outils.

### Sc-7. D57 refuse le nom de fin dernière à ce qui est voulu pour soi-même

- **Cible** : definitions.md D57, l. 112 à 119 ; resultats.md T91 (c), l. 154 ; hypotheses.md l. 178 (Fde) ; bilan.md l. 137.
- **Type** : définition orientée.
- **Énoncé** : dans ℭ, `Vise(a, c, c)`, à « en vue de quoi `c` ? » on répond « en vue de lui-même ». C'est une dernière réponse, et l'une des plus courantes quand on parle d'une personne. D57 dit au contraire que la suite « tourne en rond ». Sa glose, « ce au-delà de quoi « et cela, en vue de quoi ? » n'a plus de réponse », et sa condition ne prévoient pas ce cas.
- **Correction** : D57, fin : « …et si `z` n'a, dans `s`, aucun but donné autre que lui-même ». « En clair » : « ce au-delà de quoi « et cela, en vue de quoi ? » n'a plus d'*autre* réponse ». Au refus de D57, au refus de Fde et à T91 (c), première moitié : remplacer les modèles à `Vise(x, c, c)` par `{a, c, d} / ∅`, `a → c`, `a → d`, `Vise(a, c, d)`, `Vise(a, d, c)`, et par `{g, c, d} / {g}`, de même avec `g`. Bilan l. 137 : le point est alors traité.
- **Preuve que le reste tient** : les preuves de T91 (a) et (b) n'emploient pas la condition d'arrêt ; leurs modèles communs et leurs témoins gardent leur valeur.
- **Profite à** : personne nettement. Fde et Fdt deviennent plus faciles, Fdn et Fdm plus difficiles : une de chaque sorte par camp.

### Sc-8. Causer, est-ce concourir ?

- **Cible** : definitions.md D53, l. 58 à 64 ; resultats.md T86, l. 58 et 60.
- **Type** : prémisse cachée dans une séparation.
- **Énoncé** : `Concourt(y, w)` se lit « ce que fait `y` contribue à ce que `w` existe ou dure ». Dans ℭ sans l'atome de Fo, `a` cause l'existence de `c`, et T86 dit que rien n'y concourt à rien. À la lettre de la glose, c'est surprenant. Le lien entre cause et fonction devait être inscrit à part, selon la règle du module lui-même (definitions.md l. 20).
- **Preuve** : soit **Cc** : « ce qui est cause directe de l'existence d'une autre chose y concourt ». Avec Cc, Lim_F1c et Lim_F1e, Eb_D donne Eb_Fo : 1. `x` vise en produisant `y` (Eb_D). 2. `x` existe (Lim_F1e). 3. `x` est cause de `y`, donc cause directe d'une chose autre que lui (Lim_F1c). 4. Il y concourt (Cc). Le cas « D sans Fo » de T86 tombe alors, dans les deux camps.
- **Correction** : inscrire Cc avec son refus : « une chose en cause une autre sans y concourir ; aucune contradiction : ℭ ; coût épistémique : dire ce que « contribuer à ce que `w` existe » demande de plus que causer ». T86, à la fin de 4 : « Cc, elle, est fausse dans les soixante-quatre modèles ; avec Cc, Lim_F1c et Lim_F1e, D entraîne Fo. » D53, « Ne dit pas » : ajouter « que causer soit concourir (Cc) ». Je suspends Cc.
- **Profite à** : aucun camp.

### Sc-9. `EnVertu` ne dit pas de quelle obligation

- **Cible** : definitions.md D56, l. 99 ; premisses.md l. 50 et lignes Ov_* ; hypotheses.md l. 190 à 196 ; resultats.md T92 (a), (b).
- **Type** : équivoque.
- **Énoncé** : qui doit deux choses, l'une en vertu de quelqu'un, l'autre en vertu de rien, satisfait Ov_e, dont le texte dit pourtant « *tout* ce qui est tenu l'est en vertu d'une chose qui existe ». L'encodage porte sur celui qui doit, non sur ce qu'il doit.
- **Correction** : « `EnVertu(x, y, w)` : `x` est tenu à `y`, en tout ou en partie, en vertu de `w` ». Ov_e : « chaque fois qu'une chose est tenue à une autre, elle l'est en vertu d'une chose qui existe » ; Ov_F, Ov_d, Ov_0 de même. T92 (a) et (b) gardent leur preuve, l'obligation d'Eb_O étant choisie au pas 1 ; les atomes deviennent `EnVertu(c, c, g)` et `EnVertu(a, a, a)`.
- **Profite à** : aucun camp. Ov_e et Ov_d, une de chaque côté, en deviennent plus fortes, donc plus lourdes à appuyer.

### Sc-10. T92 (a) est résumée avec une prémisse de moins que sa sœur

- **Cible** : index.md l. 42 ; bilan.md l. 86.
- **Type** : deux mesures.
- **Énoncé** : vers `G`, « on est tenu, et seul un être nécessaire oblige » ; vers `¬G`, « on est tenu, il en serait la source, et rien de nécessaire n'oblige ». Deux prémisses contre trois, alors que chaque route en a trois. Il manque Ov_e, qu'on ne soit tenu qu'*en vertu de quelque chose*. C'est une dette à part entière, et c'est elle qui disparaît.
- **Preuve** : modèle 2, `Doit(a, a)`, `EnVertu` vide : on est tenu, rien de non nécessaire n'oblige, et `G` est fausse.
- **Correction** : aux deux endroits : « on est tenu, on ne l'est qu'en vertu de quelque chose, et seul un être nécessaire oblige ».
- **Profite à** : `¬G`.

### Sc-11. Le module emploie « devoir » dans sa prose, alors qu'Eb_O est en question

- **Cible** : hypotheses.md l. 24 (« en doit l'appui », « ne doit rien ») ; resultats.md l. 40 (« doit l'appui ») ; premisses.md, « Lectures suivies ».
- **Type** : présupposé ; équivoque.
- **Énoncé** : si « qui affirme en doit l'appui » dit une obligation, le module tient Eb_O pour vraie avant de l'examiner, et la contrainte 7 donne sa thèse au moraliste. Si c'est une règle, il faut le dire. Cela vaut pour moi : je demande des appuis à chaque page.
- **Correction** : « Lectures suivies », à ajouter : « « Charge », « devoir un appui », dits d'un membre ou d'un camp, s'entendent au sens de la contrainte 7 et de Np_r : sans appui, l'énoncé ne compte pas comme établi. Ils ne disent jamais `Doit`. »
- **Et une faveur qui m'est faite** : l. 24, « qui suspend ne doit rien, et n'en tire rien » est trop large. Lire : « qui suspend un énoncé n'en doit pas l'appui, et n'en tire rien ; il doit celui de tout ce qu'il affirme par ailleurs, y compris qu'un appui manque ».
- **Profite à** : aucun camp. La seconde partie me coûte.

### Sc-12. Np_r est mal écrite

- **Cible** : hypotheses.md l. 202.
- **Type** : statut ; équivoque.
- **Énoncé** : « Qui affirme sans preuve *ni aveu* n'a rien établi » laisse entendre qu'avec un aveu on aurait établi quelque chose. Et le motif est incomplet : D15 définit « établi sans observation » ; D16, « établi avec observation ».
- **Correction** : « **Np_r.** Qui affirme sans preuve n'a rien établi ; le reconnaître n'y change rien. » Au refus : « contradiction logique avec le sens d'« établi » (D15, D16) ». Un axiome admis n'est pas établi : il est admis, et cela se dit.
- **Profite à** : aucun camp.

### Sc-13. D58 : « fait savoir » s'accorde mal avec une parole fausse

- **Cible** : definitions.md D58, l. 123 à 127 ; hypotheses.md l. 216 ; index.md l. 23.
- **Type** : définition en désaccord avec sa propre remarque ; objet transmis et non écrit.
- **Énoncé** : on ne fait savoir que ce qui est vrai, à qui le comprend. La ligne suivante dit que D58 n'exclut ni une parole fausse, ni une parole incomprise. À côté : M6 a transmis « une parole qui dirait que notre raison est faite pour le vrai ». D58 ne peut pas l'écrire : `z` y est une chose, « le vrai » n'en est pas une.
- **Correction** : « `Dit(x, y, z)` : `x` dit à `y` que `z` est ce en vue de quoi `y` existe ». Par_e : « Une chose dit à une autre, ou à elle-même, ce en vue de quoi elle existe. » À ajouter à D58 : « Une parole qui dirait que notre raison est faite pour le vrai n'est pas écrite ici (M7-8). Ce qu'on en dit ne dépend pas de D58 : la recevoir et la juger vraie emploie déjà la raison (T82). »
- **Profite à** : aucun camp nettement ; « fait savoir » prêtait à Par_e, prémisse d'une route vers `G`, une vérité que rien n'appuie.

### Sc-14. T90 (e) et (f) ne sont pas des sœurs exactes

- **Cible** : resultats.md l. 132 ; hypotheses.md l. 172 et 174 ; bilan.md l. 84 et 89.
- **Type** : symétrie (contrainte 4).
- **Énoncé** : Inc_N dit « ce qui a un but donné *par un être nécessaire* n'en prend aucun ». Sa sœur exacte est **Ac_N** : « ne prend un but que ce qui en a un donné *par un être nécessaire* ». Le brouillon met en face Ac_D, plus faible, et demande Aut_n en plus. Le bilan l. 89 cite les paires qui ne sont pas des miroirs exacts, et omet celle-ci.
- **Preuve** : Eb_A, Ac_N : `G`. 1. Une chose prend un but (Eb_A). 2. Elle en a un donné par un être nécessaire (Ac_N). 3. Cet être existe partout, donc `G`. Modèle commun : 𝔑, `Vise(g, c, c)`, `Adopte(c, c)`. Sans Eb_A : modèle 2. Sans Ac_N : modèle 2, `Adopte(a, a)`.
- **Correction** : inscrire Ac_N, camp `G`, avec Eb_A, à part, et son refus : « une chose se propose un but sans en avoir reçu d'un être nécessaire ; aucune contradiction : modèle 2, `Adopte(a, a)` ; coût épistémique : dire d'où vient ce pouvoir. **Accepter coûte aussi** : le motif d'Ac_D donne au plus qu'il faut avoir été fait pour quelque chose, non par qui. » Ajouter la route en T90 (e′). L. 174 : la sœur d'Inc_N est Ac_N.
- **Profite à** : `G`, qui gagne une route à deux prémisses. Je ne tiens ni l'une ni l'autre.

### Sc-15. Aut_n : le motif donne moins que l'énoncé

- **Cible** : hypotheses.md l. 152.
- **Type** : motif trop faible pour ce qu'il appuie.
- **Énoncé** : « seul ce qui n'a pas reçu sa fin peut en donner une » conclut à un donneur *sans but donné*, non à un donneur *nécessaire*. Le texte le relève pour Fdn (l. 180) et ne le relève pas ici.
- **Preuve** : ℭ, `Vise(a, c, c)` : `a` n'a pas reçu de but, en donne un, et n'est pas nécessaire.
- **Correction** : « Accepter coûte aussi », en tête : « le motif donne un donneur sans but donné, non un donneur nécessaire ; ».
- **Profite à** : `¬G`.

### Sc-16. T95 réfute des arguments que personne ne soutient sous cette forme

- **Cible** : resultats.md T95, l. 231 à 239 ; index.md l. 47 ; bilan.md l. 41.
- **Type** : statut trop fort.
- **Énoncé** :
  1. (a) ajoute un mot sans axiome, puis constate qu'il n'entraîne rien. C'est L20. Cela montre qu'un pont est nécessaire, non qu'aucun n'existe.
  2. Les arguments courants ont un pont. Vers `G` : « un besoin que nous avons tous suppose ce qui le comblerait ». Vers `¬G` : « on y croit parce que cela console, donc cette croyance n'a pas d'autre appui » ; celui-là attaque un appui, non l'énoncé. T95 n'atteint ni l'un ni l'autre.
  3. (b) vaut pour « insupportable *à quelqu'un* ». Une règle bornée à « insupportable à tous » n'est pas touchée.
  4. « Les deux cas existent… dès que deux personnes la reçoivent à l'inverse » affirme un fait sur des gens, sans source.
- **Correction** : (a), à ajouter à l'énoncé : « sans une prémisse qui relie ce qu'on éprouve à ce qui est ». « Conséquence », à ajouter : « Deux arguments à pont ne sont pas traités : du besoin à ce qui le comble, vers `G` ; de la consolation au défaut d'appui de la croyance, vers `¬G`. Chacun a une prémisse de plus, à inscrire par qui le soutient. » (b), dernière phrase : « Si deux personnes reçoivent une ligne à l'inverse, les deux cas sont donnés. » Index l. 47 : « n'est, à elle seule, une preuve pour aucun camp ».
- **Profite à** : les deux, également.

### Sc-17. T94 ne répond pas à la question posée

- **Cible** : resultats.md T94, l. 206 à 210 et table l. 221 à 227 ; index.md l. 46 ; bilan.md M7-12.
- **Type** : résultat manquant ; lecture de fiche.
- **Énoncé** : la question oppose à `¬G` un Dieu *bon et personnel*. Le brouillon donne ce que donne « H3_F exercée partout ». Il ne dit pas ce que donne H3_F à la portée que M4-3 retient, « au moins une fois », jointe à `G` et à H4_V : *aucun but donné dans `r`*. C'est le résultat que le lecteur vient chercher.
- **Preuve** : `{g} / {g, c}`, `g → c` et `Vise(g, c, c)` dans `s2`, `Bon(g)` partout. `G`, H3_F, H4_V et Lim_F1c sont vraies ; dans `r`, rien n'a de but donné.
- **Correction** : ajouter (a′) : « `G`, H3_F et H4_V, même avec Lim_F1c, ne donnent aucun but donné dans `r`. » Index l. 46, première proposition : « Un Dieu bon, et qui vise quelque chose dans une situation possible, ne donne pas par là un but à ce qui existe ici ; il faut qu'il vise ici ».
- **Et ma ligne** (l. 226) : « rien » à ajouter est complaisant. Lire : « rien sur `G` ; mais il affirme et se propose des choses au sens courant, et ne peut pas l'écrire ici : coût épistémique, et existentiel ».
- **Profite à** : aucun camp par lui-même ; il ôte au théiste une réponse que l'on croirait acquise.

### Sc-18. Les comptes de routes

- **Cible** : bilan.md l. 66 à 75 ; hypotheses.md l. 68.
- **Type** : nombre qui passe pour une mesure.
- **Énoncé** : le texte écrit « aucun de ces nombres n'est un appui », puis en met la somme en gras. C'est mon reproche de M6 (Sc-10) : un nombre dont on dit qu'il ne mesure rien n'a pas sa place dans un bilan. T89 compte pour dix parce qu'il y a cinq lettres ; une seule lecture en laisserait deux.
- **Correction** : retirer la phrase l. 66 et la table l. 68 à 73. Garder : « Le nombre des routes dépend du découpage, et celui des prémisses que la conclusion rend vraies dépend de l'écriture ; aucun n'est donné. La symétrie se juge paire par paire. » Hypothèses l. 68 : retirer « 31 » et « 33 », garder « aucun énoncé n'y est des deux côtés ».
- **Profite à** : aucun camp.

### Sc-19. Quatre questions à l'utilisateur annoncent un effet qu'elles n'ont pas

- **Cible** : bilan.md l. 119 à 122.
- **Type** : charge mal placée ; équivoque.
- **Énoncé et correction** :
  - **Question 3.** On peut répondre « non » parce que des parents ne donnent pas *un but* : c'est refuser D51, non tenir Aut_n. Et le « oui » ne ferme rien : dans `{g, b, c} / {g}`, `g → b`, `b → c`, `Vise(b, c, c)`, `Vise(g, c, c)`, les parents donnent un but et Aut_n est vraie. Lire : « Un « non » a deux raisons possibles : seul un être nécessaire en donne (Aut_n), ou « donné » n'est pas le bon mot (D51 refusée) ; dis laquelle. Un « oui » n'exclut pas un second donneur : Aut_n perd son motif, elle n'est pas réfutée. »
  - **Question 4.** « Vrai but » demande quel sens de « but » on retient (M7-2) ; Ac_D parle d'un pouvoir. Lire : « Pourrait-on se proposer quoi que ce soit, si personne ne nous avait faits en vue de quelque chose ? »
  - **Question 5.** Ne pas pouvoir se proposer « autre chose » n'est pas Inc_N, qui dit « aucun but », même pas celui-là. Lire : « …pourrais-tu encore te proposer quoi que ce soit, même cela ? »
  - **Question 6.** Un « non » à « chaque chose » vise Tb_N et la route (b″) ; il laisse Don_N et (b′). Et nier Tb_N, au sens du module, affirme `G` (table A) ; la phrase « il ne dit pas que Dieu existe » n'est juste que si l'on écarte Tb_N sans la nier. Lire : « Un « non » écarte la route par Tb_N, non celle par Don_N ; il s'entend « je n'admets pas ce « si » », sans quoi il affirmerait `G`. »
- **Profite à** : aucun camp sur l'ensemble. Le « oui » de la question 3 ôtait trop à `G` ; la question 4 l'aidait par un mot, la question 5 aidait `¬G` de même.

### Sc-20. Points de moindre poids

- **T87 (c)**, resultats.md l. 64 et 66 : l'énoncé omet Acyc, qui n'est qu'au statut ; « En clair » omet toutes ses hypothèses. Énoncé : « sous Lim_F1c, Lim_F1e et Acyc ». « En clair » : « Et, si ce qui vise existe et est cause, rien ne vise le tout du dehors. »
- **M7-9 (c)**, bilan.md l. 107 : « T92 (c), (d) tombent ». Non : ce sont des conditionnels. Lire : « T92 (c), (d) restent, et personne n'en tient toutes les prémisses ».
- **M7-11 (b)**, l. 109 : « Eb_A serait établie » suppose que l'objet du but soit une chose. L'examen en est une si les actes en sont (Act, M5) ; « savoir ce qu'il en est » n'en est pas une (M7-8). Ajouter : « et, pour Eb_A, que l'examen compte comme une chose ».
- **D56**, definitions.md l. 104 : `Examine(x)`, « `x` prend pour but d'examiner », emprunte les mots de D52 sans que rien relie les deux. Lire : « `x` examine » ; le lien est M7-11.
- **Contrôle mécanique**, resultats.md l. 261 : « 457 contrôles, 0 échec », par un script « non versé au dépôt ». Personne ne peut le refaire. Même reproche qu'en M6 ; il m'atteint pour les miens.

**Relus sans objection trouvée** : L20, L21, T89, T90 (a) à (d), T92 (c) à (f), T93, T94 (b) à (f). Je n'ai pas refait chaque ligne des tables ; ce n'est pas un contrôle.

**Pas fragiles du brouillon.** 1, 2, 5 et 6 : d'accord. 3 : trop doux ; ce n'est pas un pas, c'est la limite de tout le module (Sc-4). 4 : exact, et il faut le dire à qui citera Np : T92 (c) donne « tenu de quelque chose », non « tenu de prouver ».

## 2. Définitions et hypothèses, position par position

### Définitions

| N° | Position | Raison |
|---|---|---|
| D51 | amendée | la convention « visée de `x` = but de `y` » est à dire (Sc-5) |
| D52 | acceptée | un seul mot pour deux actes ; le texte le signale (M7-4) |
| D53 | amendée | dire que causer n'y est pas, d'office, concourir (Sc-8) |
| D54 | acceptée comme mot ; à ranger à part, comme O | « elle vaut » ne répond pas à « en vue de quoi ? » : c'est une autre question, que l'on pose souvent avec le même mot |
| D55 | amendée | négation et manque (Sc-1) |
| D56 | amendée | `EnVertu` à trois places ; `Examine` (Sc-9, Sc-20) |
| D57 | amendée | ce qui est voulu pour soi (Sc-7) |
| D58 | amendée | « dit », non « fait savoir » (Sc-13) |

Accepter un mot n'est pas affirmer qu'une chose y réponde.

### Hypothèses

**Tenue, une seule : Np_r**, dans le texte de Sc-12. C'est le sens d'« établi », donc une convention, que j'assume comme telle. Elle ne me permet aucun reproche.

**Niée : aucune.** Nier Avec_L, Don_L, Aut_d, Aut_0, Don_N, Tb_N, Inc_N, Fdt, Ov_d, Ov_0, Par_d, Chv ou « H3_F exercée partout » affirme `G`. Nier Sans_L ou Reste_L affirme `¬G`. Nier les autres affirme qu'il y a un but, un devoir ou une parole, ou qu'il n'y en a pas. Je n'affirme rien de cela. Mon « je ne sais pas » ne se lit jamais « non ».

**Suspendues, toutes les autres.** Voici ce que chaque groupe me coûte.

| Hypothèses | Position | Pourquoi | Coût, classé |
|---|---|---|---|
| Eb_D, Rb_D, Ch_D, Nd | suspendues | Prov et Has le sont depuis M4 ; aucun constat ne tranche, sous M4-2 (a) | épistémique : je ne dis pas, au sens de D51, qu'un seul outil ait été fait en vue de quelque chose. C'est un prix élevé pour qui se sert d'outils |
| Eb_A, Rb_A, Eb_Ac | suspendues | rien ici ne les établit, sous M7-1 (a) ; voir plus bas | épistémique : je ne peux pas décrire ici ce que je fais quand je me propose d'examiner |
| Eb_Fo, Rb_Fo ; Cc | suspendues | `Concourt` n'a pas de critère | épistémique : je ne dis pas que le cœur a une fonction |
| Eb_V (Exb), Rb_V | suspendues | comme en M5 | épistémique : je ne dis pas que ma vie vaut, ni qu'elle ne vaut pas |
| Eb_O, Rb_O | suspendues | aucun appui trouvé, d'aucun côté | épistémique : je n'explique pas l'impression d'être tenu, et je ne la dis pas trompeuse |
| Sans_L, Avec_L, Don_L, Reste_L | suspendues | des « si » dont personne ne montre l'appui hors de sa conclusion | épistémique : je ne dis pas ce que l'existence de Dieu changerait au but, et c'est la question du module |
| Aut_n, Aut_d, Aut_0, Don_N, Tb_N, Nob | suspendues | de même ; pour Nob, ne pas voir de but n'est pas voir qu'il n'y en a pas | épistémique : je ne dis pas qui donne, s'il y a un don |
| Ac_D, Ac_N, Inc_N | suspendues | trois énoncés sur un pouvoir que personne n'a décrit | épistémique : je ne dis pas si ce que je me propose est de moi |
| « H3_F exercée partout », Chv | suspendues | H3_L l'est | épistémique : je ne dis pas ce que Dieu voudrait s'il existait |
| Fde, Fdn, Fdm, Fdt | suspendues | l'arrêt et la nécessité du dernier terme sont deux dettes (T91) | épistémique : je laisse « et cela, en vue de quoi ? » sans dernière réponse, sans dire qu'elle n'en a pas |
| Ov_e, Ov_F, Ov_d, Ov_0 | suspendues | comme Fnd, O_F, Dép, O_D en M5 | épistémique : s'il y a un devoir, je ne dis pas d'où il vient |
| Np, Np_c | suspendues | une règle, oui ; une obligation, je ne sais pas | épistémique : je ne peux pas dire « tu ne devrais pas » à qui affirme n'importe quoi |
| Exa, Exa_c | écartées comme prémisses ; ni niées, ni mises en doute | M7-1 (a), une convention ; voir plus bas | épistémique, et le plus visible de tous |
| Bf, Ob_D, Ob_A | suspendues | « voulu », « bon », « dû » : trois mots | épistémique : je ne dis pas ce qu'un but reçu ou pris changerait |
| Par_e, Par_n, Par_s, Par_d | suspendues | n'avoir rien entendu n'est pas que rien n'ait été dit ; qu'une parole soit rapportée ne dit pas de qui elle vient | épistémique : je n'explique ni les paroles rapportées, ni le silence rapporté |

**Ce que j'exclus sans l'affirmer.** Je suspends `G` : je ne peux donc tenir toutes les prémisses d'aucune route. Si j'admettais Eb_A, il me faudrait garder suspendues Ac_N, et l'une au moins d'Ac_D et d'Aut_n ; si j'admettais Eb_Ac, l'une au moins d'Inc_N et de Tb_N. J'assume ces exclusions.

### M7-11 : examiner est-il affirmer, et se proposer un but ?

**Affirmer.** Examiner n'est pas affirmer : on peut demander, essayer, attendre. Mais *moi*, dans cette page, j'affirme : vingt objections, des dérivations, « ceci n'est pas établi ». La contrainte 7 me fait porter la charge de ces assertions ; elle suppose donc que j'en fasse. Je ne peux pas nier Exa sans la montrer en acte. Ce qui m'en garde ici n'est pas un doute : c'est la lecture M7-1 (a), qui tient `Affirme` hors des observations. C'est une convention, et elle m'arrange. Si M7-1 passe à (c), je tiens Exa, établie sous réserve, et Exa_c avec elle. Eb_O n'en suit pas : Np et Np_c restent suspendues.

**Se proposer un but.** Suspendre n'est pas se proposer un but. Examiner, au sens courant, l'est : j'écris *pour* voir ce qui tient. Deux choses m'empêchent d'en tirer Eb_A : M7-1 (a), et ce que `Adopte` prend pour objet. La seconde ne me couvre qu'à moitié : « savoir ce qu'il en est » n'est pas une chose ; mais l'examen en est une, si les actes en sont. Si donc M7-1 (c) est retenue et que l'examen compte comme une chose, je tiens Eb_A, sous réserve. Je perds alors un refuge, non une thèse : Ac_D, Ac_N et Inc_N restent suspendues, et ni `G` ni `¬G` n'en suit.

**Le performatif.** Nier Exa par une affirmation est une contradiction performative, si cet acte est un cas d'`Affirme`. L'écarter comme prémisse, non : c'est une réserve sur ce qui peut entrer dans une preuve d'ici. Je ne prétends pas vivre comme si je n'affirmais rien ; ce serait une feinte.

### Coût existentiel de ma suspension, à la même mesure

Je vis avec des fins que je ne peux pas dire telles, sans dire si elles valent, si j'y suis tenu, ni si j'ai été voulu. S'il y a un but donné, je peux passer à côté sans le savoir. S'il n'y en a pas, je garde ouverte une question sans réponse, et j'y mets du temps. Et la conduite ne se suspend pas : ne pas répondre sur le but donné ressemble souvent, jour après jour, à vivre comme s'il n'y en avait pas. Ma position n'est donc pas neutre dans la vie ; elle ne l'est que dans la preuve. On peut aussi trouver un repos à ne pas répondre ; il ne montre pas que l'on ait raison. Tout cela est pertinent pour qui voudrait vivre ainsi, non probant.

### La parole transmise par M6

Si l'on me disait que ma raison est faite pour le vrai, je ne pourrais le juger qu'avec elle (T82). Je suspends donc, que cette parole vienne d'un être nécessaire ou que le récit vienne de la nature : même mesure.

## 3. Ce que chaque camp doit prouver, et ne prouve pas

| | `G` | `¬G` |
|---|---|---|
| Par le constat | l'appui de Sans_L ou de Reste_L, pris hors de `G` | l'appui d'Avec_L ou de Don_L, pris hors de `¬G` |
| Par le donneur | Eb_D et Aut_n : que nul autre ne suffise à donner | Eb_D, Aut_d et Aut_0 ; ou Tb_N et Nob : qu'il voudrait tout, et qu'une chose n'est pas voulue |
| Par le but pris | que se proposer demande d'avoir reçu : Ac_D et Aut_n, ou Ac_N | qu'avoir reçu empêche de se proposer, Inc_N ; et Tb_N |
| Par la fin dernière | l'arrêt (Fde) et la nécessité du terme (Fdn) | que tout serait ordonné (Fdt), et qu'une chose ne l'est pas (Fdm) |
| Par l'obligation | Eb_O, Ov_e, Ov_F | Eb_O, Ov_d, Ov_0 |
| Par la parole | que quelqu'un a parlé, et que seul du nécessaire le peut | que quelqu'un n'a rien reçu, et qu'il l'aurait reçu |
| Pour dire ce que devient *notre* but | que Dieu vise ici, non quelque part (Sc-17) ; que la fin soit bonne (Bf), due (Ob_D), sue | que les buts pris, les fonctions, la valeur ou le devoir qu'il garde soient bien là : `¬G` n'en donne aucun (Sc-3) |
| Prouvé à ce jour | rien | rien |

La dernière dette est la même des deux côtés : montrer qu'il y a un but. L'un ne l'a pas payée en disant « Dieu » ; l'autre ne l'a pas payée en disant « nous nous les donnons ». Et je n'ai pas prouvé qu'aucun appui n'existe : je n'en ai pas trouvé dans le brouillon.

## 4. Les treize décisions

| N° | Option | Raison | Ce qu'elle sert, et son coût |
|---|---|---|---|
| M7-1 | (a), lecture de travail | aucun critère ne dit quand on constate un but, un devoir, une affirmation | aucun camp seule ; elle garde L7 à `G`. **Elle m'arrange** : elle porte ma réserve sur Exa. À faire défendre par un autre que moi |
| M7-2 | (a), V rangée à part, option (f) ajoutée | élire une lecture répondrait à la question par un mot | aucun |
| M7-3 | (a) | (b) rouvre D31 et M4-8 sans besoin : D53 dit déjà la chose | aucun ; (b) les deux, à part |
| M7-4 | (a), la limite dite | (b) rend Ac_D vraie par le mot d'un côté, et allège Inc_N de l'autre | aucun ; (b) les deux, à part |
| M7-5 | (a), `BonPour` signalée là où l'on dit « coût » (Sc-2) | un mot de plus, qu'aucune route n'emploie | aucun |
| M7-6 | (a) | (b) sert `¬G` par le choix d'un mot ; (c) suppose que le tout soit une chose | aucun |
| M7-7 | (a), `EnVertu` à trois places | (c) règle par définition ce qui est en question | aucun |
| M7-8 | (a), lecture de travail | (b) rouvre D31 et ce qui en dépend | aucun ; coût pour tous : être heureux, juger juste, ne s'écrivent pas. **Elle m'arrange aussi**, à moitié (partie 2) |
| M7-9 | (c) pour moi ; les trois inscrites | chacun garde la sienne ; choisir pour le moraliste serait lui ôter sa thèse | (c) aucun ; (a), (b) les deux, à part |
| M7-10 | (a), avec le texte de Sc-13 | la promesse et le commandement demanderaient leurs sœurs | aucun |
| M7-11 | (a), avec ma réponse écrite au module | l'inscrire suppose M7-1 (c) | aucun ; (b) les deux, à part |
| M7-12 | (a), avec T94 (a′) (Sc-17) | (b) alourdit `G` et allège `¬G` sans rien montrer | aucun ; (b) `¬G` |
| M7-13 | **position non prise** | je suis partie : s'il se retire, une voix proche de la mienne disparaît ; s'il reste sans se distinguer, nous comptons double. Un fait, non un avis : Np met entre lui et moi une différence de thèse, sans effet sur `G` | aucun |

## 5. Concessions et positions non prises

**Concessions d'entrée.**

1. J'affirme en examinant. Je ne m'abrite que derrière une convention (M7-1 (a)), et je le reconnais si elle tombe.
2. Au sens courant, je me propose un but en écrivant ceci. Mon silence sur Eb_A tient aux règles du module ; ce n'est pas une découverte.
3. Avec Np_r seule, je renonce à « tu ne devrais pas ». Quand je demande un appui, je dis ce qui manque pour qu'un énoncé soit établi, et rien de plus.
4. Suspendre n'est pas neutre dans la conduite. Ma position a un coût à vivre, que le brouillon ne comptait pas.
5. T86 et T89 me paraissent valides ; Sc-4 vise ce qu'on leur fait dire. Du manque d'appui, je ne tire ni « il n'y a pas de but », ni « la question est vaine ».
6. Sc-3 et Sc-14 servent `G` ; Sc-10 et Sc-15 servent `¬G`. Je ne les ai pas choisies pour qu'elles s'équilibrent, et leur nombre ne mesure rien.

**Positions non prises.** Le maintien du cinquième philosophe (M7-13). Les textes corrigés de M5, que je dois encore. H1_F et H1′. L'option (f) de M7-2, que je demande d'inscrire sans la tenir. Qu'un but manque à celui qui n'en a pas (Sc-1). La pesée des coûts (M9). Le silence, et le malheur sans fruit (M8).

**Une question à chacun.** Au théiste : ton Dieu vise-t-il ici, ou seulement quelque part ? Au nécessitariste : qu'est-ce qui appuie non-H3_F, hors de ta thèse ? Au naturaliste : les buts que tu gardes, les établis-tu, ou les constates-tu en un sens que M7-1 exclut ? Au moraliste : si Np est catégorique, est-on tenu en vertu de quelque chose, ou de rien ? Les deux réponses ont un prix (Ov_e).

Signé : le sceptique, 2026-12-24
