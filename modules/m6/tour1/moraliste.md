---
title: "Question de Dieu : M6, premier tour, le moraliste"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, raison, fiabilite, norme, valeur, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le moraliste

Brouillon examiné, au commit 64eed0c : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Je n'ai lu aucune contribution d'un autre membre à M6. J'ai lu la fiche du sceptique, et des passages de celles du théiste et du naturaliste. Dérivations et contre-modèles sont faits à la main, sans script : ils sont à contrôler par le vérificateur.

Notations du brouillon : `{A} / {B}`, `x → y`, modèles 1, 2 et 𝔑, « le lot ». « À qui la correction profite » : au camp dont elle allège la charge ou ajoute une route ; « aucun » si elle ne fait ni l'un ni l'autre.

## 1. Objections

Vingt objections. Mo-1 à Mo-8 sont les plus lourdes.

### Mo-1. Qui juge vrai tout ce qui est vrai « erre »

- **Cible** : [définitions](../definitions.md), D48, Fi_J (« y juge des énoncés en nombre fini ») et `Erre(x)` (« `x` raisonne et n'est pas Fi_J »).
- **Type** : définition qui tranche par son sens (contrainte 9).
- **Énoncé** : une chose dont les jugements sont en nombre infini et tous justes n'est pas Fi_J, faute de nombre fini. Elle raisonne. Donc elle « erre », par le mot, sans une seule erreur.
- **Preuve** : modèle 1, `Connaît(a, a)`, et `Juge(a, φ)` pour tout énoncé `φ` vrai, et pour eux seuls. Il y en a une infinité. `Erre(a)` est vraie, donc Exe aussi ; Vrc et NF sont fausses. Trois suites : qui tient qu'un être nécessaire connaît tout le vrai perd Vrc, donc T78 (a), par le mot ; il accorde Exe à T80 (d), par le mot ; et NF, « tout être nécessaire est fiable », exclut l'être le plus fiable qui soit.
- **Correction** : Fi_J, écrire : « `x` existe dans `s`, y juge au moins un énoncé, et ou bien tous ses jugements y sont justes, ou bien ils sont en nombre fini et plus de la moitié le sont ». Ajouter : « Une infinité de jugements dont certains sont faux n'est pas comptée : `Erre` y est vraie par défaut, ce qui ne dit pas que `x` se trompe souvent. » L19 (b) et les routes ne bougent pas.
- **Profite à** : `G`. Le brouillon lui faisait payer un mot.

### Mo-2. Suivre une preuve n'est pas être fiable : l'examen ne présuppose pas Exf

- **Cible** : [résultats](../resultats.md), T83 (c), « c'est une fiabilité, celle de qui examine », et l'« En clair » ; [index](../index.md), « Oui, l'examen suppose que nous raisonnons assez bien » ; [bilan](../bilan.md), M6-8 (b), « présupposé commun ».
- **Type** : équivoque (contrainte 5) sur un mot que D48 vient de séparer.
- **Énoncé** : « ces pas ont été bien suivis » n'est aucune des cinq lectures de D48. Fi_R ne dit pas que quelqu'un suive les règles ; Fi_J, Fi_P, Fi_D comptent des jugements ; Fi_E porte sur une preuve de fiabilité.
- **Preuve** : ni l'un n'entraîne l'autre. Trois jugements : deux faux, et `∃y (y = y)`, conclu par des pas corrects. `Erre(a)` est vraie, et ces pas ont été suivis. Trois jugements encore : deux justes, et un faux tiré d'un pas manqué. `Fiable(a)` est vraie, et ces pas n'ont pas été suivis. L'examen suppose donc, preuve par preuve, que *cette* preuve a été bien lue. Il ne suppose pas que qui que ce soit juge juste plus d'une fois sur deux.
- **Correction** : T83 (c) : « Qu'il soit établi pour nous demande que ses pas aient été bien suivis. Ce n'est aucune des lectures de D48 : on peut suivre cette preuve et se tromper d'ordinaire. » Index : « L'examen suppose que chaque preuve a été bien lue ; il ne suppose pas Exf. » M6-8 (b) : retirer « comme présupposé commun ».
- **Profite à** : aucun. Exf reste à appuyer, pour les deux.

### Mo-3. T78 ne donne aucune des options de D49, et la quatrième doit sa preuve

- **Cible** : [résultats](../resultats.md), T78, titre « option par option » et conséquence, « La quatrième option, aucune garantie, n'en doit pas » ; bilan, « Chaque option doit une prémisse de pont ».
- **Type** : prémisse cachée ; charge de la preuve mal placée (contrainte 7).
- **Énoncé** : les options de D49 disent *qui garantit*. T78 (a) à (c) concluent Exf et ne disent rien d'un garant.
- **Preuve** : les modèles communs du brouillon le montrent. 𝔑, `Connaît(g, g)`, `Fiable(c)` pour (a) ; 𝔑, `Fiable(c)` pour (b) ; modèle 2, `Fiable(a)` pour (c). `Garantit` y est vide : tous trois tombent au cas 4, « aucune garantie ». L'être nécessaire personnel y existe, la raison y est fiable, et rien ne la garantit. Pour arriver au cas 1 ou 2, il faut Gar_d en plus.
  Quant à la quatrième option : *écarter* Gar ne doit rien. *Affirmer* « une chose est fiable et rien ne la garantit », c'est affirmer Exf et nier Gar pour cette chose. Ce sont deux affirmations ; chacune doit sa preuve, ou l'aveu qu'elle n'en a pas.
- **Correction** : titre : « Ce qui donnerait une raison fiable, selon qu'il existe un être nécessaire ». Ajouter : « Aucune ne dit qui garantit : leurs modèles communs sont au cas 4 de D49. Avec Gar_d, (a) donne le cas 1 pour une chose fiable, (b) le cas 2. » Remplacer la phrase sur la quatrième option par : « Qui affirme “aucune garantie” doit Exf et la négation de Gar ; qui ne fait qu'écarter Gar ne doit rien, et n'a pas d'option. »
  Garder « que ces charges soient égales n'est pas démontré », et ajouter ce qui l'est : « (a) et (b) ont `G` parmi leurs prémisses ; Exf obtenue par elles ne peut pas entrer en T79 sans cercle de prémisse (T82 (b)). (c) n'a ni `G` ni `¬G` : Exf obtenue par elle peut entrer en T79 comme en T80. » C'est une différence de forme, non de poids.
- **Profite à** : aucun ; le cas 4 va avec `G` comme avec `¬G`.

### Mo-4. T82 (c) est faux à la lettre de D50

- **Cible** : [résultats](../resultats.md), T82 (c), « Toute démonstration d'une fiabilité est au moins un cercle de règle », DÉMONTRÉ ; ce qui en dépend : la conséquence de T82, et M6-7 (d) au bilan.
- **Type** : statut trop fort.
- **Énoncé** : D50 définit le cercle de règle par une règle « dont elle conclut qu'elle est fiable ». Une démonstration qui conclut qu'une *chose* est Fi_J ne conclut rien d'une règle.
- **Preuve** : « `c` existe et ne juge que `∃y (y = y)` ; cet énoncé est vrai dès que `c` existe ; donc `c` est Fi_J. » Les règles employées ne figurent pas dans la conclusion. C'est la démonstration de L19 (b). Le motif donné, « elle emploie la raison dont elle parle », suppose que celui qui démontre est celui dont il parle.
- **Correction** : « (c) Toute démonstration de Fi_R est un cercle de règle. Une démonstration qu'une chose est Fi_J n'en est pas un par D50. Si l'on démontre sa propre fiabilité, on se fie, pour chaque pas, à ce que l'on fait ; c'est une troisième situation, que D50 ne nomme pas. » M6-7 (d) : remplacer « est un cercle (T82) » par « peut être un cercle ». T82 (a), (b), (d) ne sont pas touchés.
- **Profite à** : aucun.

### Mo-5. « Fiable » compte ; le texte s'en sert pour autoriser

- **Cible** : [hypothèses](../hypotheses.md), refus d'Exf, « plus aucun jugement d'ensemble ne *mérite confiance* » ; refus d'Exe, « juge *bien* » ; bilan, question 11, « raisonne *bien* » ; T83 au tableau, « une raison qui juge *bien* ».
- **Type** : équivoque entre un fait et une norme ; passage de l'un à l'autre sans prémisse.
- **Énoncé** : Fi_J est un compte. « Mériter confiance », « avoir le droit de s'y fier », « bien » sont des mots de norme. Aucune définition de M6 ne va du premier aux seconds.
- **Preuve** : dans les deux sens. Deux jugements justes sur trois, tombés justes au hasard : Exf est vraie, et rien n'y mérite confiance. Dix jugements, cinq conclus par des pas corrects, cinq faux : si `a` est seul à juger, Exf est fausse, et cinq de ses jugements sont bien fondés. À la limite, L19 (b) rend fiable qui ne juge qu'une banalité. Nier Exf n'ôte donc à personne le droit de tenir un énoncé démontré.
- **Correction** : D48, signaler une sixième lecture, non formalisée : « **Fi_N**, de droit : on est fondé à tenir pour vrai ce que `x` juge. Demande une norme de pensée, que le cadre n'a pas, comme O_R (D40). Ni Fi_J ni Fi_N n'est donnée par l'autre. » Refus d'Exf : « rien de ce qui juge ne juge juste plus d'une fois sur deux, ou rien ne juge ». Refus d'Exe : « juge juste ». Question 11 : « qu'une chose au moins juge juste plus d'une fois sur deux ? »
- **Profite à** : aucun. Exf perd son air d'évidence des deux côtés.

### Mo-6. Si raisonner juste est un bien, M5 s'applique, et le brouillon ne le dit pas

- **Cible** : [résultats](../resultats.md), L19 (c), qui transporte la *forme* de M5 en remplaçant `Bon` par `Fiable`, sans dire ce que donne le *lien* entre les deux ; bilan, M6-8 (b), « ôte une prémisse à refuser à T79 (a) à (d), T80 (a) et (c) ».
- **Type** : hypothèse manquante ; effet non déclaré.
- **Énoncé** : inscrire **V_R** : dans `r`, toute chose fiable est bonne (D38). Exf et V_R donnent Exb, donc Exv. Les deux routes de M5 par la source de la valeur s'ouvrent alors avec une prémisse de fait à la place d'une prémisse de valeur.
- **Preuve** : par T65 (a) et T66 (a).

| Route | Modèle commun | Prémisse retirée : témoin |
|---|---|---|
| Exf, V_R, Fnd, O_F, vers `G` | modèle 1, `Fiable(a)`, `Bon(a)`, `Tient(a, a)` | Exf : modèle 2 ; V_R : modèle 2, `Fiable(a)` ; Fnd : modèle 2, `Fiable(a)`, `Bon(a)` ; O_F : le même, `Tient(a, a)` |
| Exf, V_R, Dép, O_D, vers `¬G` | modèle 2, `Fiable(a)`, `Bon(a)` | Exf : modèle 1 ; V_R : modèle 1, `Fiable(a)` ; Dép : modèle 1, `Fiable(a)`, `Bon(a)` ; O_D : le même, `Tient(a, a)` |

- **Refus de V_R** : une chose juge juste plus d'une fois sur deux, et ce n'est pas un bien. Aucune contradiction : modèle 2, `Fiable(a)`. Coût épistémique : dire à quel titre on préfère juger juste. **Accepter coûte aussi** : un compte devient une valeur, y compris celui qui tombe juste au hasard (Mo-5).
- **Correction** : inscrire V_R, provenance moraliste, et les deux routes, « à part ». M6-8 (b), ajouter : « avec V_R, donne Exv, et ouvre T65 (a) comme T66 (a) ». Je n'admets ni V_R ni sa négation.
- **Profite à** : les deux, par la même prémisse.

### Mo-7. Trois questions à l'utilisateur lui font dire plus que sa réponse

- **Cible** : bilan, questions 7, 9 et 10 ; [hypothèses](../hypotheses.md), motifs de Gar_n et de Po_n.
- **Type** : prémisse cachée dans une question, des deux côtés.
- **Énoncé et preuve** :
  - *Question 7*, vers `G`. « Une chose qui aurait pu ne pas exister peut-elle être ce garant ? Un “non” donne Gar_n. » Non : il donne « seul un *inévitable* garantit ». Contre-modèle, celui de T73 : `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Fiable(a)`, `Garantit(a, a)`. Exf et Gar y sont vraies, aucun contingent n'y garantit rien, et `¬G` y est vraie : `a` est inévitable, mais dépend. Il manque Pn_i, Pc partout, (b_L4). Même saut dans le motif de Gar_n (« ce qui peut manquer ou varier ne garantit rien ») et dans celui de Po_n (« ce qui peut manquer ») : le même modèle, `Porte(a)` partout, l'établit.
  - *Question 9*, vers `¬G`. « Une raison peut-elle se tromper *presque toujours* ? Un “non” […] mène à `¬G`. » Non : Exe ne demande que la moitié. Contre-modèle : modèle 1, `a` juge dix énoncés, dont six faux. `Erre(a)` est vraie, rien ne se trompe presque toujours, et `G` est vraie.
  - *Question 10*, vers `¬G`. Elle demande si *notre* raison tient à lui ; Gar_d et Dv parlent de *toute* chose fiable, ou contingente et fiable.
- **Correction** : 7 : « Un “non” donne : seul un inévitable garantit. Avec les réponses “oui” à la question 6 et à la question 11, il mène à un inévitable, et à `G` avec Pn_i, Pc partout et (b_L4). » 9 : « peut-elle se tromper au moins une fois sur deux ? » 10 : « toute raison qui tombe juste tient-elle forcément à lui […] ? » Motifs de Gar_n et de Po_n : ajouter « ce motif donne un inévitable, non un être nécessaire ».
- **Profite à** : `¬G` pour la 7 et les motifs ; `G` pour la 9 et la 10.

### Mo-8. La valeur et la logique ne sont pas traitées à la même mesure

- **Cible** : bilan, « un bien n'est pas une chose de plus » (tableau, T75) ; index, « Dire d'une chose qu'elle est bonne n'ajoute aucune chose » ; contre T75 (e), « n'*entraîne* l'existence d'aucune seconde chose », et contre le bilan lui-même, « n'établit pas […] qu'une valeur soit une chose, ou n'en soit pas une ».
- **Type** : statut trop fort ; miroir manquant (contrainte 4).
- **Énoncé** : « ne suit pas » est devenu « n'est pas ». Pour la logique, le brouillon ne fait pas ce saut : T72 (b) dit « n'entraîne pas », et le passage refusé a son nom, En. Pour la valeur, le passage n'a pas de nom.
- **Preuve** : inscrire **En_V** (partout) : là où une chose a une valeur, une chose de sorte `Valeur` existe. Alors Exv, En_V, et K_i, K_c pour `Valeur`, donnent `G` : une chose de sorte `Valeur` existe dans `r`, et T75 (a) s'applique.

| Modèle commun | Prémisse retirée : témoin |
|---|---|
| modèle 1, `Bon(a)`, `Valeur(a)` | Exv : modèle 2 ; En_V : modèle 2, `Bon(a)` ; K_i : modèle 2, `Bon(a)`, `Valeur(a)` ; K_c : `{a, b} / {a}`, `b → a` dans `r`, `Valeur(a)` partout, `Bon(a)` dans `r` |

  **Où le parallèle tient, où il s'arrête.** Même forme : « ceci est vrai » ne donne pas un énoncé, « ceci est bon » ne donne pas une valeur ; En et En_V sont le même refus de D44. Trois différences. (1) N assure que la logique vaut partout ; aucun axiome n'assure qu'une chose ait une valeur : il faut Exv en plus. (2) Pour cette raison, En nie à elle seule la situation vide ; En_V, non : modèle 2, `Bon(a)`, `Valeur(a)`. (3) Nb exclut les nombres comme choses ; rien d'inscrit ne le fait pour les valeurs. Le miroir de la route est T75 (b), NecK et K_0 dites de `Valeur` ; il est déjà là.
- **Refus d'En_V** : une chose est bonne sans qu'aucune chose soit sa valeur : c'est D44 étendu à la valeur. Aucune contradiction : modèle 2, `Bon(a)`. Coût métaphysique : du vrai en valeur sans rien qui le soit. **Accepter coûte aussi** : une chose de plus par bien, ou une pour tous, et rien ne dit laquelle.
- **Correction** : bilan et index : « dire qu'une chose est bonne n'oblige pas à compter une chose de plus ; ni ne l'interdit ». Inscrire En_V et sa route, « à part ».
- **Profite à** : `G`, d'une route ; elle montre aussi ce que doit qui va du bien à Dieu par les valeurs prises comme choses.

### Mo-9. Fi_D est écrite, son miroir non

- **Cible** : [définitions](../definitions.md), D48, Fi_D ; bilan, M6-5 (c), « `G` : Sds vraie par le mot ».
- **Type** : miroir manquant (contrainte 4).
- **Énoncé** : **Fi_H**, sans dessein : `x` est Fi_J dans `s`, et rien de ce qui y existe ne le vise en le produisant.
- **Preuve** : lue ainsi, Sh est vraie par le mot, T80 (b) n'a plus qu'Exfc et Dv, et Sds équivaut à « rien n'est fiable » : T79 (b) tombe. C'est, mot pour mot, l'effet que le bilan décrit pour Fi_D, retourné.
- **Correction** : signaler Fi_H à côté de Fi_D, avec son effet, `¬G`, dans M6-5 ; ou ne garder aucune des deux au tableau. C'est la mesure prise en M5 pour Red_D et Red_N.
- **Profite à** : `¬G`, en rétablissant l'égalité de traitement ; je ne prends ni l'une ni l'autre.

### Mo-10. La véracité cache une prémisse morale

- **Cible** : [hypothèses](../hypotheses.md), Vrc, et son refus, « Coût existentiel et épistémique » ; T78 (a), T80 (d).
- **Type** : prémisse cachée ; coût mal typé.
- **Énoncé** : Vrc passe de « il connaît » à « il ne laisse personne se tromper d'ordinaire ». Connaître n'y suffit pas. Ce qui le ferait croire est qu'il est *bon*, et que laisser errer est mal. T63 sépare personnel et bon. Vrc n'a pas de motif écrit, alors que Gar_n, Po_n, Min′, Sh, Gar_0 et Fidep en ont un.
- **Preuve** : 𝔑, `Connaît(g, g)`, `Mauvais(g)`, `Erre(c)` : personnel, et il laisse errer. Le motif de Min′, « il pourrait nous tromper », est la même prémisse prise à l'envers.
- **Correction** : ajouter à Vrc : « Motif allégué : un être bon ne laisserait pas errer ; ce motif est moral, et H3 ne le donne pas. » Inscrire **Vrc_B** : « s'il existe un être nécessaire bon (Bon_V), tout ce qui raisonne est fiable ». Exe, Vrc_B, H4_V donnent `¬G`. Modèle commun : modèle 2, `Erre(a)` ; témoins : Exe, modèle 1, `Bon(a)` ; Vrc_B, modèle 1, `Bon(a)`, `Erre(a)` ; H4_V, modèle 1, `Erre(a)`. De l'autre côté, `G`, H4_V, Vrc_B, Exr donnent Exf. Même Vrc_B doit encore son pont : « bon » n'entraîne pas « empêche », VO n'étant pas inscrite. Coût existentiel de Vrc : ajouter « non probant » (contrainte 3).
- **Profite à** : aucun. La charge est nommée des deux côtés : T78 (a) et T80 (d) emploient la même Vrc.

### Mo-11. Gar_n et Gar_0 demandent plus que leurs routes, et le refus de Gar_n plus que sa négation

- **Cible** : [hypothèses](../hypotheses.md), Gar_n, « Si tu la nies, une chose non nécessaire *suffit* » ; motif, « ne garantit rien » ; Gar_0.
- **Type** : refus inexact ; équivoque sur « garantir ».
- **Énoncé et preuve** : D49 dit « tient, en tout *ou en partie* ». Nier Gar_n, c'est donc dire qu'une chose non nécessaire *contribue*. Témoin : 𝔑, `Fiable(c)`, `Garantit(g, c)`, `Garantit(c, c)`. Gar_n y est fausse, et un être nécessaire y garantit aussi. Le motif prend « garantir » au sens d'« assurer sans faute », qui n'est pas « tenir à » ; c'est un mot de droit glissé dans un mot de dépendance.
  Et chaque camp paie trop. Vers `G`, « toute chose fiable qui a un garant en a un nécessaire » suffit à T79 (a), avec Exf et Gar. Vers `¬G`, « une chose fiable n'est garantie par aucun être nécessaire » suffit avec Gar_d, sans dire qu'il n'en garantit aucune. Témoins : ceux de T79 (a) et de T80 (a).
- **Correction** : refus : « une chose non nécessaire contribue à garantir une fiabilité ». Motif : ajouter « “garantir” y veut dire “assurer sans faute”, plus que D49 ». Mentionner les deux formes faibles sous T79 (a) et T80 (a), ensemble.
- **Profite à** : les deux, à la même mesure.

### Mo-12. « La fiabilité n'y travaille pas » : critère non dit, liste inexacte

- **Cible** : bilan, sous les paires, « La fiabilité n'y travaille pas : T79 (e) […]. De même en T74 (a) […], et en T75 (a′) ».
- **Type** : même mesure (contrainte 4).
- **Énoncé** : aucun critère n'est donné. Avec celui de M5 ([réplique](../../m5/tour2/moraliste.md), 3.1), un mot travaille s'il y a une structure où la conclusion est fausse et où chaque prémisse, prise seule, est rendue vraie par une extension de ce mot.
- **Preuve** :
  - T79 (e), T74 (a) : ne travaille pas. Accord.
  - T74 (b) : une seule prémisse contient `Porte`, et elle demande « aucune situation n'est vide » ; les autres prémisses donnent alors `G`. Ne travaille pas, et manque à la liste.
  - T75 (a′) : modèle 2 ; K_e est vraie avec `K(a)`, K_i avec `K` vide, le reste y est vrai. La sorte *travaille* : à retirer.
  - T80 (e) : modèle 1 ; NF est vraie avec `Fiable(a)`, Fidep avec `Fiable` vide. Travaille.

  Si le critère du brouillon est plutôt « ensemble, les prémisses disent la même chose sans le mot », T75 (a′) reste, mais T80 (e) y entre : NF et Fidep donnent « tout être nécessaire a une cause ». Aucun des deux critères ne rend la liste écrite.
- **Correction** : citer le critère de M5, et écrire « T79 (e), T74 (a), T74 (b) ».
- **Profite à** : aucun ; une route vers `G` entre dans la liste, une autre en sort.

### Mo-13. Valoir, exister, et obliger

- **Cible** : [définitions](../definitions.md), D44, « Exclut ».
- **Type** : distinction manquante.
- **Énoncé** : D44 sépare deux notions ; il en faut trois. « La logique vaut » n'est pas « on est tenu de raisonner ainsi ».
- **Preuve** : dans une situation vide, la logique vaut (T72 (a)), et il n'y a personne qui soit tenu. Là où quelqu'un juge, N donne que `P → P` y est vrai, non qu'il ait tort *au sens d'un manquement* de juger autrement. La fiche du naturaliste écrit, sur N, « les normes de raisonnement obligent partout » ; celle du théiste, « ses inférences valides l'engagent ». Mon Np affirme aussi une obligation. Aucun de nous trois ne la tire de N.
- **Correction** : D44, « Exclut », ajouter : « passer de “la logique vaut” à “on est tenu de raisonner selon elle”. L'obligation est renvoyée à M7. »
- **Profite à** : aucun. Il me coûte : M6 ne donne pas à Np l'appui qui lui manque.

### Mo-14. La question 12 demande un devoir, Rj n'en est pas un

- **Cible** : bilan, question 12, « *Faut-il* avoir prouvé que la raison est fiable avant de s'en servir ? (M6-9.) Un “oui” arrête tout ».
- **Type** : équivoque entre une norme et une thèse.
- **Énoncé** : Rj dit que rien n'est *établi* sans fiabilité déjà établie. « Il faudrait l'avoir prouvée » dit qu'on *manque* à quelque chose en s'en servant avant.
- **Preuve** : on peut manquer à un devoir et avoir démontré : D15 et D16 ne demandent pas que le démontrant soit en règle. Un « oui » au devoir n'arrête donc rien. Np ne donne pas Rj non plus : elle laisse dire « je n'ai pas de preuve ».
- **Correction** : « Un énoncé démontré par une raison dont on n'a pas prouvé la fiabilité est-il établi ? Un “non” donne la première moitié de Rj ; il faut aussi que la fiabilité ne s'établisse que par raisonnement. »
- **Profite à** : aucun.

### Mo-15. `Garantit` et `Porte` admis, `Vient` refusé, pour le même défaut

- **Cible** : [définitions](../definitions.md), D45, D49, « C'est la forme de `Tient` (D39) » ; résultats, pas fragile 5 ; contre la décision provisoire M5-13.
- **Type** : même mesure, d'un module à l'autre.
- **Énoncé** : M5 a refusé `Vient`, source d'une valeur sans attitude, au motif qu'aucun résultat n'en a besoin et qu'aucun critère ne le sépare de « cause d'un bien ». `Garantit` et `Porte` sont des sources sans attitude. Le second motif vaut pour eux : le pas fragile 5 dit qu'on n'y sait pas ce que l'on affirme. Le premier ne vaut pas : T74, T79 et T80 les emploient.
- **Preuve** : « la forme de `Tient` » n'est vraie que des places. `Tient(y, x)` parle de l'*attitude* de `x` ; `Garantit(y, x)`, d'aucune. Le transport de L19 (c) garde la validité, non le sens.
- **Correction** : D49 : « C'est la forme de `Tient`, sans l'attitude que D39 y met ; le plus proche serait `Vient`, non inscrit en M5. » M6-7 (a) et M6-3 (a) : écrire que ces termes sont gardés parce que des routes les emploient, et sans critère qui les sépare d'une cause.
- **Profite à** : aucun.

### Mo-16. T81 (d) : il manque une mesure, et aussi une norme

- **Cible** : [résultats](../resultats.md), T81 (d).
- **Type** : motif incomplet. Le statut « non démontré » est juste ; je le garde.
- **Énoncé et preuve** : (1) *La mesure ne manque pas par oubli.* `{a} / {b}`, `Fiable(a)`, `Erre(b)`, sans visée : `¬G` et l'origine sans dessein sont vraies partout. Poids 9/10 et 1/10 : la raison fiable y est probable. Poids inverses : improbable. Mêmes énoncés vrais, réponses contraires. De même avec `G` : `{g, a} / {g, b}`. Les prémisses ne fixent donc pas la réponse ; qui pose la mesure doit l'appuyer (Np). (2) *Une fois la mesure donnée*, « peu probable » n'est pas « tu ne dois pas t'y fier ». Ce second pas demande une norme de pensée, que ni `G` ni `¬G` ne fournit.
- **Correction** : ajouter ces deux points à la preuve de (d), et à la conséquence : « L'argument ne “mine” une position qu'avec une prémisse sur ce qu'on doit croire ; elle n'est pas inscrite. » De même pour le miroir.
- **Profite à** : aucun.

### Mo-17. « `G` récrite » est dit, « `¬G` récrite » non

- **Cible** : [résultats](../resultats.md), conséquence de T79, « (c) est `G` récrite, dès qu'on accorde Exf » ; conséquence de T80, muette sur (c).
- **Type** : même mesure (contrainte 4).
- **Preuve** : la table C des hypothèses porte les deux équivalences, Min et Min′, sous Exf. La conséquence n'en dit qu'une.
- **Correction** : T80, ajouter : « (c) est `¬G` récrite, dès qu'on accorde Exf. »
- **Profite à** : `G`.

### Mo-18. Nier Exr n'est pas démontré contradictoire

- **Cible** : [hypothèses](../hypotheses.md), Exr, « contradiction logique, performative ».
- **Type** : coût mal typé.
- **Énoncé et preuve** : « rien ne raisonne » contient un mot de M6 ; D47 n'en fait donc pas l'objet d'un `Juge(x, φ)`. Et D47 dit « tenir pour vrai », non « affirmer ». La contradiction demande deux prémisses : qu'affirmer soit juger, et que ce jugement-là compte. T83 (d) dit qu'il sort du langage de D47 ; Exr ne le dit pas. M5 a tenu la règle inverse pour Exv : « contradiction performative : non démontrée ».
- **Correction** : « contradiction performative dans le langage d'analyse seulement, comme T83 (d), et si affirmer est juger ; dans le cadre, aucune : modèle 1. Coût épistémique. »
- **Profite à** : aucun.

### Mo-19. Deux coûts sont pesés, alors que la pesée est renvoyée à M9

- **Cible** : [hypothèses](../hypotheses.md), Exf, « le plus lourd du module » ; Dn, « Coût métaphysique *léger* » ; contre l'index, « classés ici, non comparés ».
- **Type** : statut trop fort.
- **Énoncé** : aucune mesure ne range ces coûts. « Léger » n'est dit qu'une fois, pour qui refuse une prémisse de `G`.
- **Correction** : retirer les deux mots. Dn : garder « c'est le cas ordinaire », qui est un constat.
- **Profite à** : `G` pour Dn ; aucun pour Exf.

### Mo-20. La liste de ce qui manque d'appui est incomplète des deux côtés

- **Cible** : bilan, « Points ouverts », « Un appui pour Gar_n, Sds, Dn, Min d'un côté ; pour Gar_d, Gar_0, Dv, Sh, Min′, Vrc, Ord de l'autre » ; et le tableau des routes, 10 contre 6.
- **Type** : charge de la preuve (contrainte 7).
- **Énoncé** : Gar manque du premier côté ; NF et Fidep, du second ; Exf, Exfc, Exe nulle part, alors que les routes par la fiabilité partent de l'une d'elles, sauf T79 (e), qui part d'Exfs, et T80 (e). Le lecteur croit que T79 (a) ne doit que Gar_n.
- **Correction** : « Un appui pour Exf, que les deux camps emploient ; pour Gar, Gar_n, Sds, Dn, Min, Min_P, Exfs, H1_r, H1_p, H1_u, Vid, En, Po_n, K_e, K_i, K_c d'un côté ; pour Gar_d, Gar_0, Exfc, Dv, Sh, Min′, Exe, Vrc, Ord, NF, Fidep, Pd, Po_c, NecK, K_0, K_p de l'autre. La longueur des listes ne mesure rien. » Sous le tableau, redire la raison donnée en M5 : toute route vers `G` a une prémisse fausse dans la situation unique et vide, parce que `G` affirme une existence.
- **Profite à** : aucun.

## 2. Les onze décisions

« À part » : par une hypothèse de M6. Aucune n'est ratifiée ; je ne donne que mon option.

| N° | Mon option | Pourquoi | Ce qu'elle me coûte |
|---|---|---|---|
| M6-1 | (a), avec « obliger » en plus (Mo-13) | (b) et (c) font d'une thèse sur les situations un sens de mot, et servent `G` | métaphysique : du vrai là où il n'y a rien |
| M6-2 | (a), lecture de travail | aucun critère écrit ne dit quand on a constaté un jugement, et non une parole ; même règle qu'en M4-2 et M5-8 | épistémique : Np parle de « qui affirme », et je ne peux pas inscrire comme observé que quelqu'un juge |
| M6-3 | (a) | (b) et (c) servent `G` ; (d) rend H1 fausse par le mot | épistémique : H1 reste une thèse sans lecture élue |
| M6-4 | (a) | (b) fait de « abstrait » l'être nécessaire ; (d) donne K_c par le mot | épistémique : « valeur » comme sorte n'a aucun contenu |
| M6-5 | (a), avec Mo-1, Fi_H (Mo-9) et Fi_N signalée (Mo-5) | élire l'une tranche entre un compte, un dessein, une preuve et un droit | épistémique : ce qu'on demande d'ordinaire à une raison, le droit de s'y fier, n'est pas écrit |
| M6-6 | (c), écrite avec un paramètre : « au moins la part `k` », `0 < k ≤ 1` | un seuil dit ce qui *compte* comme assez bon : c'est une norme, que personne n'a appuyée. La contrainte 9 demande d'essayer chaque valeur ; L19 (b) tient pour toutes, avec un seul jugement, juste ou faux | épistémique : Exf, Exe et Vrc changent de poids avec `k`. Près de 1, Exe s'allège, Exf et Vrc s'alourdissent ; près de 0, l'inverse. À écrire sous chaque route |
| M6-7 | (a), corrigée par Mo-11 et Mo-15 | (b) à (d) remplacent la question par une autre | épistémique : un terme dont je ne sais pas ce qui le sépare d'une cause |
| M6-8 | (a) | le motif de (b), « présupposé commun », tombe (Mo-2) ; et la contrainte 8 le réserve à l'utilisateur | épistémique : je ne peux pas dire établi que quelqu'un juge juste d'ordinaire, moi compris |
| M6-9 | (a) : inscrite, non admise ; et je la nie (partie 3) | l'admettre défait tout ce que je tiens pour démontré | épistémique : une confiance de départ que rien n'établit |
| M6-10 | (a), avec Vrc_B à côté (Mo-10) | les preuves ne dépendent pas de la lecture ; mais « personnel » y tient la place de « bon » | aucun trouvé |
| M6-11 | (a) | N est un axiome sur les vérités logiques ; l'étendre est une admission | épistémique : je ne dis pas si une vérité mathématique vaut partout |

## 3. Ce que j'assume, ce que j'écarte, ce que je nie

« J'écarte » : je n'admets pas, sans affirmer la négation (contrainte 7).

| Énoncé | Choix | Coût, classé |
|---|---|---|
| D44 à D50 | acceptées comme sens de mots, avec les corrections demandées | épistémique : trois termes premiers de plus, que rien n'explique |
| L19 (a), (b), T72, T73, T76, T77, T81 (a) à (c) | tenus, si le vérificateur les confirme | aucun trouvé |
| T74, T75, T78 à T80, T84, T85 | tenus comme « si, alors » ; T78 sans son titre ni sa conséquence sur la quatrième option (Mo-3) | aucun trouvé |
| T82 (c), T83 (c) | non tenus tels qu'écrits (Mo-4, Mo-2) | aucun trouvé |
| De « la logique vaut » ne suit pas « on est tenu de raisonner ainsi » ; de « fiable » ne suit pas « on est fondé à s'y fier » | tenus, comme non-conséquences | épistémique : je ne dis pas d'où viendrait le droit de se fier à une preuve |
| Np | assumée, comme en M5 ; M6 ne lui donne pas d'origine | épistémique, le plus lourd de ma position |
| Exr | assumée, comme hypothèse : je tiens E1 pour vrai, et c'est juger au sens de D47 | épistémique : sous M6-2 (a), je ne peux pas l'inscrire comme observée |
| **Rj** | **niée** | épistémique : je me fie à une raison que je n'ai pas prouvée fiable |
| Exf, Exfc, Exfs, Exe, Exh | écartées, et leurs négations | épistémique : je ne sais pas si nous jugeons juste plus d'une fois sur deux |
| V_R, Vrc_B, En_V, que je propose | écartées, et leurs négations | épistémique : je nomme trois ponts et n'en prends aucun |
| Gar, Gar_n, Sds, Dn, Min_P, Fidep, Sh, Tri, Or_Fi, Or_Er | écartées, et leurs négations | épistémique : aucune réponse à « qui garantit ? » |
| Min | écartée ; la nier affirmerait `¬G` | épistémique |
| Gar_d, Gar_0, Dv, Min′, Vrc, Ord, NF | écartées ; les nier affirmerait `G` | épistémique |
| H1_r, H1_p, H1_u, Po_n | écartées, et leurs négations | épistémique : je ne dis pas si la validité tient à quelque chose |
| Pd, NecK | écartées ; les nier affirmerait `G` | métaphysique : ce qui est nécessaire, s'il l'est, reste sans description |
| Po_c, K_0 | écartées ; les nier affirmerait un inévitable | métaphysique, le même |
| Vid, En | écartées ; je tiens N, et chacune nierait alors la situation vide | métaphysique : je laisse ouvert que rien n'ait existé |
| K_e, K_i, K_c, K_p, K_t, Mth | écartées, et leurs négations | épistémique : je ne dis pas si des abstraits sont des choses |

**Pourquoi je nie Rj, et non l'écarte.** Je tiens des énoncés pour établis par raisonnement, T72 par exemple. Avec Rj, rien ne l'est (T82 (d)). Tenir les deux serait une contradiction ; écarter Rj sans la nier serait ne pas voir la suite de ce que je tiens. Cette négation n'affirme ni `G`, ni `¬G`, ni Exf.

**Np et Rj.** Sous Rj, personne n'aurait de preuve par raisonnement, et Np ne se remplirait, de ce côté, que par l'aveu. Elle ne deviendrait pas fausse. Np ne donne donc pas Rj, et n'en dépend pas.

**La valeur est-elle une chose de plus ?** Ma fiche disait « position non prise, en attendant un tour ». Elle devient : *non démontré, dans les deux sens*. « Ceci est bon » n'oblige pas à compter une valeur (T75 (e)), et rien ne l'interdit (Mo-8). J'écarte En_V et sa négation. Coût métaphysique : s'il y a un bien, je ne dis pas ce qu'il ajoute au monde.

**La norme du raisonnement est-elle une valeur ?** Position non prise. Je n'ai de raison ni pour V_R, ni contre elle. Si elle l'est, les questions de M5 s'y posent telles quelles : tient-elle à notre accord, à l'attitude d'un être nécessaire, ou à aucune ? Les trois réponses mènent respectivement à nier O_F, à nier O_D, à nier Fnd, une fois Exf et V_R accordées. Elles s'appliquent aussi à Np, dont je ne connais pas l'origine.

**En quoi je diffère du sceptique**, d'après sa fiche, qui ne dit rien des hypothèses de M6 :
1. Sur les hypothèses qui mènent à `G` ou à `¬G`, je ne vois aucune différence : j'écarte chacune et sa négation, il les suspendrait. Sur Rj non plus : ce qu'il tient pour démontré l'oblige à la nier comme moi.
2. Une différence de thèse, déjà connue : Np. Pour moi, prouver ou avouer est une obligation ; pour lui, une règle conditionnelle de l'examen. D'où Mo-13 et Mo-14, qui me coûtent et ne lui coûtent rien.
3. Une différence possible : j'assume Exr ; il suspend Sav, et je ne sais pas s'il suspendrait Exr. Si oui, elle est mince.

## 4. Réponses aux questions du bilan

Les treize questions s'adressent à l'utilisateur ; aucune n'est posée aux membres. Je n'y réponds pas à sa place. Trois sont à récrire avant d'être posées, la 7, la 9 et la 10 (Mo-7), et deux à reformuler, la 11 (Mo-5) et la 12 (Mo-14).

Aux « Points ouverts », deux réponses. *Un sens de « garantir » qui dise plus que « tenir à »* : le plus proche de l'usage est « donner le droit de s'y fier » ; il demande une norme, et je n'ai pas de quoi la définir. *Une mesure pour l'argument par les probabilités* : je n'en ai pas, et Mo-16 montre qu'une mesure ne suffirait pas.

## 5. Ce que j'attends de chacun

1. **Du théiste.** Si tu tiens Vrc, est-ce parce que l'être nécessaire est *personnel*, ou parce qu'il est *bon* ? Dans le second cas, Vrc est une thèse morale : dis d'où tu tires qu'un être bon ne laisse pas errer, et ce que tu réponds à une seule raison qui se trompe une fois sur deux. Et quand ta fiche écrit, sur N, « ses inférences valides l'engagent », est-ce N en d'autres mots, ou une obligation ?
2. **Du naturaliste.** « Les normes de raisonnement obligent partout » : qui obligent-elles dans une situation vide ? Si la phrase veut dire « la logique vaut partout », retire « obligent ». Si elle affirme une obligation, d'où vient-elle, et pourquoi l'accordes-tu à la pensée si tu ne l'accordes pas à l'action ? Et Tri : qu'est-ce qui fait passer de « ce jugement a servi à durer » à « ce jugement est juste » ?
3. **Du nécessitariste.** Tiens-tu Ord, Gar_d, ou aucune des deux ? Si Ord : par quoi un être qui ne connaît rien rend-il *juste* un jugement, et non seulement existant ? Si aucune : ta raison est-elle au cas 3 ou au cas 4 de D49, et que dois-tu alors pour l'affirmer ?
4. **Du sceptique.** Tu tiens des résultats pour démontrés : nies-tu Rj, ou la suspends-tu, et comment la suspendre sans suspendre T82 (d) ou ces résultats ? Et ta règle « si l'on veut établir, alors on démontre » : qu'est-ce qui la rend *juste* plutôt que *convenue* ? Si c'est notre accord, dis ce que tu réponds à qui n'a pas donné le sien.

Signé : le moraliste, 2026-12-24
