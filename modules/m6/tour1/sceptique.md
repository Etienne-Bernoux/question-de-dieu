---
title: "Question de Dieu : M6, premier tour, le sceptique"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, raison, fiabilite, objections]
status: draft
updated: 2026-12-24
---

# Premier tour à l'aveugle : le sceptique

Brouillon examiné, au commit 64eed0c : [index](../index.md), [définitions](../definitions.md), [hypothèses](../hypotheses.md), [prémisses](../premisses.md), [résultats](../resultats.md), [bilan](../bilan.md). Aucune contribution d'un autre membre n'a été lue. Dérivations et contre-modèles sont à la main. Les quatre routes que j'ajoute (Sc-11, Sc-12) ont passé de plus un contrôle borné, par un script à moi, non versé, sur deux situations et deux choses : aucun contre-modèle, chaque témoin trouvé. Ce n'est pas une preuve : tout reste à contrôler par le vérificateur. Les énoncés que je propose (Suivi, Tri_0, Exec, Dn_r, Uf, Gar_F) servent à éprouver le brouillon. Je n'en tiens aucun, et leur camp est « à part » au commit c07c6b2.

## 1. Objections

### Sc-1. Ce que l'examen suppose n'est pas qu'une chose soit fiable

- **Cible** : resultats.md T83 (c), l. 213, l. 215, l. 219 ; index.md l. 44 ; bilan.md l. 40 et M6-8.
- **Type** : équivoque (contrainte 5) ; statut trop fort.
- **Énoncé** : l'examen a besoin que ses preuves aient été bien suivies. Le brouillon appelle cela « une fiabilité », puis propose d'admettre Exf « comme présupposé commun ». Ce sont deux choses. Exf ne suffit pas à l'examen, et l'examen n'en a pas besoin.
- **Preuve** :
  - *Elle ne suffit pas.* `{a, b} / ∅`, `Fiable(b)`, `Erre(a)`, `a` étant celui qui examine : Exf est vraie, et l'examen est mal conduit. Exf dit « une chose », non « nous ». Et même `Fiable(a)` ne suffirait pas : juger juste plus d'une fois sur deux n'assure pas vingt pas de suite.
  - *Elle n'est pas nécessaire.* Qui se trompe d'ordinaire peut suivre juste cette preuve-ci.
  - *Elle ne peut pas le dire.* « Ce pas est valide » est un énoncé du langage d'analyse. D47 ne laisse juger que des énoncés du langage objet : la justesse dont l'examen a besoin est hors de Fi_J.
- **Peut-on écrire la chose sans cercle ?** Oui, à une condition : en faire une condition d'emploi, non une prémisse. Mise parmi les prémisses, elle ouvre une suite sans fin : pour tirer `P` de « si les pas sont suivis, `P` » et de « ils le sont », il faut un pas de plus, dont il faut encore dire qu'il est suivi.
- **Ce que cela fait au statut « DÉMONTRÉ », de M0 à M6** : rien sur ce que le résultat dit des modèles (T83 (b)) ; tout sur la confiance qu'on y met. « DÉMONTRÉ » se lit : « une dérivation est écrite, contrôlée par un autre que son auteur, et aucune faute n'y est trouvée ». Un contrôle réduit le risque de faute ; il n'établit pas qu'il n'y en a pas, puisqu'il raisonne aussi. L'effet est le même pour toutes les routes, dans les deux camps, et pour mes propres verdicts.
- **Correction** : T83 (c) : « **Suivi** : les pas que l'examen déclare valides le sont. C'est la condition sous laquelle on écrit DÉMONTRÉ. Ce n'est ni une prémisse d'un résultat, ni Exf, ni une conséquence d'Exf. Elle n'est pas établie ici, et rien ici ne l'établirait sans l'employer. » Index l. 44 : « Oui, l'examen suppose que ses pas ont été bien suivis : c'est une condition d'emploi, la même pour tous les camps, et non l'hypothèse Exf (T83). » Bilan l. 40 : retirer la ligne de « Ce que le module établit », puisque T83 (c) est dite « une remarque, non un théorème », et la porter à « Ce que le module n'établit pas ». Une phrase au registre, à côté de la définition de DÉMONTRÉ, suffit pour M0 à M6 ; aucun statut n'est à refaire.
- **Profite à** : aucun camp. Elle ôte à qui dit « tu raisonnes, donc tu m'accordes Exf » son premier pas, qu'il aille vers `G` ou vers `¬G`.

### Sc-2. D50 et T82 : trois défauts dans la définition des cercles

- **Cible** : definitions.md l. 112 et l. 88 ; resultats.md l. 203, l. 207.
- **Type** : définition sans base ; énoncé faux d'après la définition.
- **Énoncé et preuve** :
  - *Sans base.* D50 veut des prémisses « établies ». Les axiomes et les définitions sont admis, non établis (contrainte 8). À la lettre, aucune démonstration n'établit rien.
  - *Prémisse en amont.* T82 (b) appelle cercle de prémisse : Exf donne `G` (T79), puis `G` donne Exf (T78 (a)). Mais la seconde démonstration n'a pas Exf parmi ses prémisses ; elle a `G`, qu'on en a tirée. D50 ne couvre pas ce cas.
  - *Règle et raison confondues.* T82 (c) dit que « toute démonstration d'une fiabilité est au moins un cercle de règle ». Le cercle de règle conclut qu'une *règle* est fiable ; Exf conclut qu'une *chose* l'est. Montrer que `c` est fiable ne conclut rien sur aucune règle. Et si `c` n'est pas celui qui démontre, il n'y a aucun cercle.
  - *Fi_E hérite du trouble.* « Sans que rien de ce qui l'établit ne le suppose » : si « supposer » veut dire « avoir pour prémisse », Fi_E est possible ; s'il veut dire « employer », ma propre fiabilité n'est jamais Fi_E, par le mot seul.
- **Correction** : D50 : « … dont les prémisses sont établies ou admises (contrainte 8). Il y a **cercle de prémisse** si la conclusion figure parmi les prémisses, ou parmi celles dont on les a tirées ; **cercle de règle** si la démonstration emploie une règle dont elle conclut qu'elle est fiable ; **cercle d'emploi** si celui qui conduit la démonstration est celui dont elle conclut la fiabilité. » T82 (c) : « Toute démonstration, par quelqu'un, de sa propre fiabilité est un cercle d'emploi. La démonstration de Fi_R est un cercle de règle. » D48, Fi_E : remplacer « ne le suppose » par « ne l'a pour prémisse (cercle de prémisse, D50) ».
- **Profite à** : aucun camp.

### Sc-3. « Garantir » et « établir » se remplacent l'un l'autre, et le cercle n'est montré que d'un côté

- **Cible** : resultats.md l. 203, l. 205, l. 209 ; index.md l. 43 ; bilan.md l. 39.
- **Type** : équivoque ; symétrie annoncée, non montrée.
- **Énoncé** : D49 interdit de tirer « établi » de « garanti ». Or « en clair » de T82 et l'index disent « garantir la raison par un être que la raison a découvert, c'est tourner en rond ». Au sens de D49, c'est faux : une garantie est un fait, elle ne tourne pas. Ce qui tourne, c'est de l'*établir*.
- **Preuve** :
  - 𝔑, `Fiable(c)`, `Garantit(g, c)` : `c` est garanti par `g`, sans cercle. `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Garantit(a, c)` : `c` est garanti par une origine non nécessaire, sans cercle non plus.
  - Le cercle de prémisse de T82 (b), « à partir de `¬G` aussi », n'a aucun cas : aucune route écrite ne va de `¬G` à Exf. T78 (c), par Exh et Tri, n'emploie pas `¬G`.
  - À même mesure, on trouve ceci. Qui tient `G` par T79, puis Exf par T78 (a) ou (b), fait un cercle de prémisse. Qui tient `G` par L7 n'en fait pas. Qui tient Exf par Exh et Tri n'en fait pas ; il en ferait un s'il appuyait Tri sur une histoire naturelle dont il ne tient le récit que de sa fiabilité. Chacun, s'il parle de sa propre raison, fait le cercle d'emploi.
- **Correction** : « En clair : **être garantie** par un être nécessaire, ou par une origine sans dessein, n'est pas un cercle : c'est un fait, vrai ou faux. **Établir** que sa propre raison est fiable en est un, d'emploi, que l'on passe par un être nécessaire ou par une histoire naturelle. S'y ajoute un cercle de prémisse pour qui tire `G` de T79 et Exf de `G`, ou qui tire de la fiabilité de sa raison l'histoire qui l'établirait. » T82 (b), seconde moitié : « Aucune route écrite ne va de `¬G` à Exf ; s'il s'en trouve une, le même cercle la guette. » Index l. 43 : remplacer « La garantir » par « L'établir ».
- **Profite à** : les deux, également. Le théiste n'a plus à défendre que sa garantie soit un cercle ; le naturaliste non plus.

### Sc-4. T83 (d) n'est pas un théorème, c'est un paradoxe

- **Cible** : resultats.md l. 213 (d), l. 217, l. 219, l. 252 ; hypotheses.md l. 123, l. 125.
- **Type** : pas invalide ; conséquence trop forte.
- **Énoncé** : `ψ`, « aucun jugement n'est juste », porte sur lui-même une fois jugé. D47 écarte ces énoncés pour cette raison. T83 (d) les reprend hors de D47, et en tire un DÉMONTRÉ.
- **Preuve** : que `ψ` soit le seul énoncé jugé. S'il est vrai, ce jugement est juste, donc `ψ` est faux. S'il est faux, un jugement est juste ; il n'y a que lui ; donc `ψ` est vrai. Aucune valeur ne convient. Conclure « `ψ` est faux » reviendrait à prouver, par la seule logique, qu'un *autre* jugement a été porté et qu'il est juste. De même « la plupart des jugements ne sont pas justes » : à côté de deux jugements faux, il est vrai ; à côté d'un juste et d'un faux, aucune valeur ne convient.
- **Ce qui reste, avec les niveaux de D47** : « aucun jugement porté sur le langage objet n'est juste » se juge sans contradiction. Modèle 1, `a` ne jugeant que `¬∃y (y = y)` : l'énoncé est vrai, et il est d'un autre niveau que ce dont il parle.
- **Un doute sur la raison peut-il s'énoncer sans se servir d'elle ?** Non : l'énoncer, c'est juger, et le plaider, c'est employer des règles. Mais juger n'est pas juger juste : on n'en tire qu'Exr, au plus, et jamais Exf. Et douter n'est pas affirmer la négation (contrainte 7) : suspendre « une chose est fiable » n'est pas soutenir « rien ne l'est ». Ce constat ne sert aucun camp : Exr est compatible avec `G` et avec `¬G` (T77).
- **Correction** : (d) : « « Aucun jugement n'est juste », pris de tous les jugements, le sien compris, n'a pas de valeur stable : D47 l'écarte. Pris des seuls jugements sur le langage objet, il se juge sans contradiction. Le plaider emploie pourtant des règles qu'on dit ne pas tenir : coût épistémique. » Retirer « Douter de tout ne se soutient pas en acte ; douter de presque tout, si ». Exf l. 125 : retirer « et T83 (d) dit exactement ce qui se contredit ». Exr l. 123 : ajouter « contradiction performative qui demande de lire « juger » de ce refus lui-même, ce que D47 n'écrit pas ».
- **Profite à** : aucun camp. J'y gagne, et je le déclare : la phrase retirée visait le doute.

### Sc-5. T83 (a) est prouvé par l'absence d'un mot

- **Cible** : resultats.md l. 217, l. 219.
- **Type** : preuve insuffisante.
- **Énoncé** : « ces mots n'y figurent pas » montre l'absence du mot, non du contenu. E1 part d'un constat ; « observation » est un mot de réussite ; AO règle la confiance qu'on donne aux enregistrements. L'aveu de la l. 219 le dit à moitié.
- **Correction** : remplacer la preuve par : « L19 (a) et (b) : tout modèle des prémisses de M0 à M5 reste un modèle quand rien n'y juge, et quand tout ce qui juge y erre. Aucune ne contient donc Exr ni Exf, sous quelque mot que ce soit. Que l'admission d'une observation demande un observateur digne de foi relève d'AO, et de Suivi (Sc-1). »
- **Profite à** : aucun camp.

### Sc-6. Qui juge juste une infinité d'énoncés « erre », par définition

- **Cible** : definitions.md l. 85, l. 90 ; hypotheses.md l. 131, l. 161, l. 163, l. 165, l. 169.
- **Type** : définition qui tranche par son sens.
- **Énoncé** : Fi_J exige des jugements « en nombre fini » ; `Erre` est « raisonne et n'est pas Fi_J ». Un être qui tient pour vraies toutes les vérités, et elles seules, juge une infinité d'énoncés. Il n'est pas Fi_J ; donc il « erre ».
- **Preuve** : modèle 1, `Connaît(a, a)`, `a` jugeant toutes les vérités du langage objet et rien d'autre. Aucun jugement n'est faux. Pourtant Exe est vraie, Vrc et NF sont fausses. L'argument de l'erreur (T80 (d)) pourrait partir d'un être qui ne se trompe jamais.
- **Correction** : Fi_J : ajouter « ou y juge une infinité d'énoncés, tous justes ». « **`Erre(x)`** : `x` raisonne dans `s`, y juge un nombre fini d'énoncés, et la moitié au moins de ses jugements n'y sont pas justes. » Ajouter : « Les autres cas infinis ne sont pas classés. » Vrc, Ord et Tri, qui concluent « est fiable », entraînent encore « n'erre pas » : T78 et T80 tiennent sans changement.
- **Profite à** : `G`. Le mot chargeait le théiste d'une erreur qui n'en est pas une.

### Sc-7. Les cinq lectures de « fiable » ne sont pas cinq lectures d'un même mot, et Fi_J est presque vide

- **Cible** : definitions.md l. 82 à 90, l. 69 ; hypotheses.md l. 125.
- **Type** : équivoque ; coût comparé sans appui.
- **Énoncé et preuve** :
  - Fi_R se dit des règles, Fi_E d'un énoncé sur une chose, Fi_J, Fi_P et Fi_D d'une chose. « Fiable » change de sujet d'une ligne à l'autre ; le tableau ne le dit pas.
  - Qui ne juge que `∃y (y = y)` est Fi_J : c'est la preuve même de L19 (b). Répéter une évidence suffit. Exf est donc une thèse bien plus faible que « notre raison juge bien de ce qui nous importe ». Les deux camps en tirent plus qu'elle ne dit.
  - Nier Exf dit que rien, dans `r`, ne juge juste plus d'une fois sur deux. Il n'en suit pas que « plus aucun jugement d'ensemble ne mérite confiance ». « Le plus lourd du module » est une comparaison que l'index renvoie à M9 (l. 71) : même défaut qu'en M5.
  - `Juge(x, φ)` : `φ` n'est pas un nom, le langage objet ne peut pas le prendre pour terme. La signature le remplace déjà par deux prédicats ; la définition doit le faire aussi.
- **Correction** : D48 : ajouter une colonne « se dit de ». Sous Fi_J : « Ne dit rien de l'étendue ni de la difficulté de ce qui est jugé. » Exf l. 125 : « Coût épistémique : aucun de ceux qui jugent, toi compris, ne jugerait juste plus d'une fois sur deux. » D47 : « une famille `Juge_φ(x)`, un prédicat par énoncé fermé, comme D14 a un prédicat par valeur ».
- **Profite à** : aucun camp. Exf coûte moins cher aux deux, et vaut moins aux deux.

### Sc-8. T77 et T78 : les options supposent déjà ce qu'on leur demande de donner

- **Cible** : definitions.md l. 98 ; resultats.md l. 117 à 129, l. 145 ; bilan.md l. 34, l. 35, l. 52.
- **Type** : glissement de sens ; statut mal nommé.
- **Énoncé** : les quatre cas de D49 sont dits « pour un `x` fiable ». Demander si une option « donne » la fiabilité n'a donc pas de sens : elle la suppose. La colonne « une chose erre » de T77 n'a aucun garant : elle ne range pas une chose dans une option, elle dit seulement qu'un être nécessaire existe, ou non.
- **Preuve** : les ponts ne parlent pas de `Garantit`. 𝔑, `Connaît(g, g)`, `Fiable(c)`, `Garantit` vide : `G`, H3_K, Vrc et Exr sont vraies, donc Exf (T78 (a)) ; et l'on est dans le cas « aucune garantie ». Vrc ne donne pas un garant. De même, « la quatrième option n'en doit pas » est faux : qui dit « rien ne garantit » doit Exf tout entière, sans pont pour l'obtenir.
- **Correction** : T77 : « Trois situations (il existe un être nécessaire personnel ; il en existe un, aucun n'est personnel ; il n'en existe pas), et dans chacune une raison fiable ou qui erre est possible ; et, pour une raison fiable, les quatre cas de D49 le sont. » T78 l. 145 : « La quatrième option ne doit pas de pont : elle doit Exf elle-même. » « Que ces charges soient égales n'est pas démontré » : écrire « **non formulé** : « charge égale » n'a pas de sens fixé dans le cadre ». Même correction au bilan, l. 52.
- **Profite à** : aucun camp. Elle retire au partisan de l'absence de garantie une exemption qu'il n'a pas.

### Sc-9. T81 (d) : le diagnostic est faux, et le miroir n'est pas écrit

- **Cible** : resultats.md l. 193, l. 197 ; index.md l. 53 ; bilan.md l. 51, l. 122 ; definitions.md l. 121.
- **Type** : statut mal nommé ; miroir manquant.
- **Énoncé** : le brouillon dit qu'il manque une mesure sur les situations. Une telle mesure ne servirait à rien.
- **Preuve** : par T7, `◇G` et `◇¬G` ne sont pas vraies ensemble. Dans un modèle, `G` est donc vraie dans toutes les situations, ou dans aucune. Toute mesure lui donne 1 ou 0. « La probabilité que nous soyons fiables si `¬G` » et « si `G` » ne peuvent pas être définies toutes les deux : il faut diviser par 0 pour l'une. Ce qu'il faudrait mesurer, c'est ce que *nous* tenons, sans savoir laquelle des deux est vraie ; le cadre n'a rien pour cela. « Peu probable » n'a donc pas de sens ici, ni pour ni contre.
- **Ce qui se démontre** : par L19 (b), dans tout modèle, pour toute mesure sur ses situations non vides, la part de celles où une chose est fiable peut être 0 ou 1, que `G` soit vraie ou fausse.
- **Correction** : « (d) **non formulé** : le cadre ne donne pas de sens à « peu probable » pour un énoncé qui, comme `G`, ne varie pas d'une situation à l'autre (T7). » Écrire le miroir au même endroit : « « Si `G`, il est peu probable que nous soyons fiables, faute de savoir ce que veut cet être, ou s'il veut quelque chose » : non formulé non plus. » Index l. 53, bilan l. 51, definitions l. 121 : remplacer « non démontré, faute de mesure » par « non formulé ». Bilan l. 122 : « une mesure de ce que l'on tient, et non des situations ».
- **Profite à** : aucun camp. Les deux arguments tombent au même titre.

### Sc-10. Les comptes : deux colonnes ne mesurent que la rédaction, la troisième mesure `G`

- **Cible** : index.md l. 46 à 51 ; bilan.md l. 61 à 66 ; hypotheses.md l. 66.
- **Type** : comparaison sans objet.
- **Énoncé et preuve** :
  - *« 1 contre 10 ».* Si `Γ` et `P` donnent `G`, alors `Γ` et « si `¬G`, alors `P` » donnent `G` ; et `G` entraîne ce nouvel énoncé. De même en face avec « si `G`, alors `P` ». Toute route a donc une sœur dont une prémisse est vraie quand sa conclusion l'est. Le 1 et le 10 comptent des tournures.
  - *« 10 contre 10 ».* Le total dépend du découpage. T74 (b) vaut une route pour trois prémisses de départ (H1_p, Vid, En) ; T80 (d), (d′), (d″), qui partagent la même Exe, en valent trois. Comptées comme T80, les routes vers `G` sont 12 ; comptées comme T74 (b), les routes vers `¬G` sont 8.
  - *« 10 contre 6 », prémisse d'existence.* Ici le côté de `G` ne dépend pas de l'écriture. Dans un modèle dont toutes les situations sont vides, `G` est fausse : toute route vers `G` a donc une prémisse qui y est fausse, c'est-à-dire qui demande que quelque chose existe quelque part. Ce n'est pas un défaut des routes : `G` affirme une existence, et `¬G` n'en affirme aucune.
- **Conséquence** : le bilan dit que les nombres « ne mesurent rien », et l'index les affiche quand même sans le lemme. Un lecteur pressé retient « à égalité », ou « neuf de plus qui supposent leur conclusion ». Les deux sont faux.
- **Correction** : retirer le tableau de l'index. Y écrire : « Des routes démontrées vont vers les deux conclusions ; aucune n'a ses prémisses établies ; leur nombre ne mesure rien. » Bilan : garder la liste des lettres, ôter les nombres, écrire le lemme et le fait de la troisième colonne. Hypotheses l. 66 : remplacer « La liste est plus longue » par le lemme.
- **Contre moi** : en M5, j'ai soutenu qu'aucun déséquilibre ne se lisait, et je l'ai retiré. Je ne dis pas ici que les deux camps sont à égalité ; je dis que ces nombres ne permettent de dire ni oui ni non.
- **Profite à** : aucun camp.

### Sc-11. L'erreur n'est lue que vers `¬G` ; la fiabilité partout, nulle part

- **Cible** : resultats.md l. 167, l. 189 ; bilan.md l. 70 à 79 ; hypotheses.md l. 55, l. 56.
- **Type** : miroirs manquants.
- **Énoncé** : Exe ne sert que `¬G` dans la table B, et le bilan dit T80 (d′) « sans sœur exacte ». Elle en a une. Je n'en tiens aucune prémisse.
- **Preuve**, RC, dans `r` :
  - **Vers `G`, sœur de T80 (d′).** **Tri_0** : s'il n'existe aucun être nécessaire, rien de ce qui raisonne n'erre. Motif allégué : sans lui, seul le tri fait les raisons, et ce qui jugeait mal a disparu. Exe et Tri_0 donnent `G`. Modèle commun : modèle 1, `Erre(a)`. Témoins, `G` fausse : sans Exe, modèle 2 ; sans Tri_0, modèle 2, `Erre(a)`. Tri_0 est vraie si `G` ; la nier affirme `¬G`.
  - **Vers `G`, par le dessein.** **Exec** : une chose contingente erre. **Dn_r** : ce qui vise une chose qui raisonne, en la produisant, est nécessaire. Exec, Tri et Dn_r donnent `G` : ce qui erre n'est pas sorti du tri, donc il a un dessein (Tri), donc un être nécessaire le vise (Dn_r). Modèle commun : 𝔑, `Erre(c)`, `Vise(g, c, c)`. Témoins, `G` fausse : sans Exec, modèle 2 ; sans Tri, modèle 2, `Erre(a)` ; sans Dn_r, `{a, c} / ∅`, `a → c`, `Erre(c)`, `Vise(a, c, c)`. Aucune prémisse n'y est vraie par la conclusion. Tri sert donc `G` par l'erreur, et non seulement par Exf.
  - **Vers `¬G`, sans prémisse que `¬G` rende vraie.** **Uf** : toute chose qui existe est fiable. Uf et Fidep : tout ce qui existe a une cause, donc `¬G`. Modèle commun : `{a} / ∅`, `u → a`, `Fiable(a)`. Témoins, `G` vraie : sans Uf, modèle 1 ; sans Fidep, modèle 1, `Fiable(a)`. C'est, par L19 (c), T66 (l) de M5, dont la prémisse sur `Mauvais` est vide. Uf entraîne NF : la route est plus chère que T80 (e) ; elle montre seulement que « 10 sur 10 » tient au choix des lignes.
- **Correction** : inscrire Tri_0, Exec et Dn_r avec leur refus, et les deux premières routes en T79, sous (f) et (g). Table B : « Exe : les deux ; `G` avec Tri_0 ». « Tri : ajouter `G`, avec Exec et Dn_r ». Table A : « `¬`Tri_0 : `¬G`, sens de l'énoncé ». Bilan l. 79 : T80 (d′) a pour sœur la route par Tri_0. Citer Uf en remarque sous T80 (e).
- **Profite à** : `G` pour les deux premières ; `¬G` pour la troisième.

### Sc-12. Gar_F : ce que M5 a inscrit, M6 le mentionne en passant

- **Cible** : hypotheses.md l. 66 ; bilan.md l. 66 ; resultats.md l. 151.
- **Type** : même énoncé traité à une autre mesure que dans le module précédent.
- **Énoncé** : L19 (c) promet que chaque route de M5 a sa sœur. T65 (a′) emploie Dép_F, inscrite avec son refus et comptée. Sa sœur, **Gar_F** (« s'il n'existe aucun être nécessaire, toute fiabilité a un garant »), n'a ici ni nom, ni refus, ni route.
- **Preuve** : Exf, Gar_F, Gar_n donnent `G`. Modèle commun : modèle 1, `Fiable(a)`. Témoins, `G` fausse : modèle 2 ; modèle 2, `Fiable(a)` ; modèle 2, `Fiable(a)`, `Garantit(a, a)`.
- **Correction** : l'inscrire, avec T79 (a′), et cette mention : « Entraînée par `G` ; la nier affirme `¬G`. Qui l'emploie lui doit un appui pris hors de `G`. »
- **Profite à** : `G`, par une prémisse plus faible ; sa charge est alors écrite.

### Sc-13. Deux motifs donnent « inévitable », et le texte écrit « nécessaire »

- **Cible** : hypotheses.md l. 93 (Po_n), l. 139 (Gar_n) ; bilan.md l. 111, question 7.
- **Type** : glissement de sens.
- **Énoncé** : « ce qui peut manquer ne garantit rien » exclut le contingent. Il n'exclut pas ce qui existe partout et dépend d'autre chose : un inévitable n'est ni contingent ni, toujours, nécessaire (D20). La question 7 dit qu'un « non » donne Gar_n. C'est faux, et la réponse mènerait l'utilisateur à `G` sans qu'il l'ait dite.
- **Preuve** : `{a, b} / {a, c}`, `b → a` dans `r`, `c → a` dans `s2`, `Fiable(a)`, `Garantit(a, a)`. Rien de contingent ne garantit ; Exf et Gar sont vraies ; `G` est fausse. Avec `Porte(a)`, le même modèle vaut contre le motif de Po_n. Pour aller à `G`, il faut encore Pn_i, Pc partout et (b_L4) (L4).
- **Correction** : aux deux lignes, « Le motif allégué donne « aucun contingent », non « seul un nécessaire » ; il y manque Pn_i, Pc partout et (b_L4). » Coût de Po_n niée : « une validité sans exception tient à une chose qui peut manquer, *ou qui dépend d'une autre* ». Question 7 : « Un « non » dit : aucun contingent ne garantit. Il ne donne `G` qu'avec les prémisses de L4, et des « oui » à la question 6 et à « une chose raisonne bien ». »
- **Profite à** : `¬G`.

### Sc-14. La question 9 demande une chose et en conclut une autre

- **Cible** : bilan.md l. 113.
- **Type** : question qui dépasse son énoncé.
- **Énoncé** : « Si Dieu existe, une raison peut-elle se tromper *presque toujours* ? Un « non »… mène à `¬G` (T80 (d), (d′)). » T80 emploie Vrc et Ord, qui refusent qu'elle se trompe *une fois sur deux*. On peut répondre « non » à la question et refuser Vrc.
- **Preuve** : modèle 1, `Connaît(a, a)`, `a` jugeant deux énoncés, un vrai et un faux. Il n'erre pas presque toujours ; il `Erre` ; Vrc est fausse et `G` vraie.
- **Correction** : « Si Dieu existe, une raison peut-elle se tromper au moins une fois sur deux ? Un « non » donne Vrc et Ord ; joint à une seule raison de cette sorte, il mène à `¬G` (T80 (d′)). »
- **Profite à** : `G`.

### Sc-15. On propose d'admettre « une chose raisonne bien », non « une chose raisonne mal »

- **Cible** : bilan.md l. 96 (M6-8 (b)), l. 115, question 11 ; resultats.md l. 219.
- **Type** : deux énoncés de même forme, traités à deux mesures.
- **Énoncé** : Exf et Exe ont la même forme et le même manque d'appui. Admettre la première seule ôte une prémisse à T79 (a) à (d) et à T80 (a), (c) ; elle laisse entière celle de T80 (d), (d′), (d″), qui partent de l'erreur. « Cela n'avantage aucun camp plus que l'autre » n'est donc pas montré : T83 (e) montre qu'il y a une route de chaque côté, non que l'effet soit égal.
- **Correction** : poser les deux ensemble, ou aucune : « Admets-tu qu'une chose au moins raisonne bien ? Et qu'une chose au moins se trompe d'ordinaire ? » Remplacer la dernière phrase par : « La première allège T79 (a) à (d), T80 (a) et (c) ; la seconde, T80 (d) à (d″). Que ces effets se compensent n'est pas montré. » Et dire que l'examen ne demande ni l'une ni l'autre (Sc-1).
- **Profite à** : `¬G`.

### Sc-16. Vid : ce qu'elle contredit est N, non l'utilisateur

- **Cible** : index.md l. 38 ; resultats.md l. 36, l. 40 ; hypotheses.md l. 87 et table A.
- **Type** : provenance (contraintes 6 et 8) ; conséquence sans sa condition.
- **Énoncé** : l'utilisateur a apporté Sv (« une situation possible est vide ») et la remarque sur le néant. Lue au sens (ii), la remarque ne nie pas Sv : elle la suppose, et dit que la logique n'y vaut plus. C'est donc N qu'elle refuse. Le brouillon lui fait dire que « le vide total est impossible », ce qui n'est vrai que si l'on garde N contre lui.
- **Preuve** : Vid et Sv ensemble donnent une situation vide où une vérité logique n'est pas vraie, contre N. Sans N, elles tiennent ensemble. Vid n'entraîne `¬`Sv qu'avec N.
- **Correction** : index l. 38 : « Dire qu'elle n'y vaudrait pas, c'est refuser N ; ou, si l'on garde N, dire que le vide total est impossible (T72). » Même phrase en T72, « En clair » et conséquence. Table A : « Vid : `G`, avec N (axiome) et… ». Question 1 : nommer Sv, et dire qu'elle est de lui.
- **Profite à** : `¬G`, qui garde T10 tant que l'utilisateur n'a pas choisi contre Sv.

### Sc-17. Le même fait est « ordinaire » contre Dn, et cher contre Sh

- **Cible** : hypotheses.md l. 149, l. 153, l. 147 ; definitions.md l. 87 ; resultats.md l. 165.
- **Type** : coût mal pesé.
- **Énoncé** : qu'un être non nécessaire produise à dessein une chose fiable rend Dn fausse et Sh fausse. À Dn, le brouillon dit « coût métaphysique léger : c'est le cas ordinaire ». À Sh, « coût métaphysique », avec pour seul témoin un être nécessaire qui vise.
- **Preuve** : `{a, c} / ∅`, `a → c`, `Fiable(c)`, `Vise(a, c, c)` rend les deux fausses, sans être nécessaire. Et la fin de D31 est qu'une chose existe : un enfant voulu par ses parents a un dessein, qu'on ait voulu ou non qu'il juge bien. Sds est donc bien moins qu'une thèse sur l'origine de la raison ; tout le poids de T79 (b) est sur Dn, non « autant » sur les deux.
- **Correction** : Sh : ce témoin, et « coût métaphysique léger : c'est le cas ordinaire ». Sds, à « En clair » : remplacer « une origine sans dessein ne donne pas une raison fiable » par « ce qui est fiable a été voulu par quelque chose, qui peut ne pas être premier ». T79 l. 165 : « Le poids de (b) est sur Dn. » Je ne demande pas qu'on préjuge que des parents visent, au sens de D31 : le mot reste hors des observations (M4-2 (a)).
- **Profite à** : `G` pour Sh, `¬G` pour Dn.

### Sc-18. Min sans motif ni critique ; Min′ avec les deux

- **Cible** : hypotheses.md l. 155, l. 157, l. 159.
- **Type** : miroirs traités à deux mesures.
- **Énoncé** : Min′ reçoit un motif (« il pourrait nous tromper ») et sa critique (« on ne saurait pas » n'est pas « on se trompe »). Min et Min_P n'ont ni l'un ni l'autre. Or la critique vaut mot pour mot.
- **Correction** : Min et Min_P : « Motif allégué : sans lui, rien n'assurerait que nos jugements tombent juste. » Et : « le motif montre qu'on n'en serait pas assuré, non qu'on se tromperait ».
- **Profite à** : `¬G`.

### Sc-19. Rj est deux énoncés, et son refus n'en nie qu'un

- **Cible** : hypotheses.md l. 177 ; resultats.md l. 203 (d), l. 207, l. 251 ; bilan.md l. 116.
- **Type** : conjonction non scindée.
- **Énoncé** : **(Rj1)** rien n'est établi par un raisonnement dont la fiabilité ne l'est pas déjà ; **(Rj2)** une fiabilité ne s'établit que par un raisonnement. « Tu fais confiance à la raison avant de l'avoir éprouvée » ne nie que Rj1. Qui nie Rj2 dit qu'une fiabilité s'établit autrement, par un constat par exemple ; sous la clause M6-2 (a), l'examen ne le permet pas. Et « déjà » porte l'ordre que T82 (d) emploie : deux appuis qui se soutiennent l'un l'autre, sans premier, ne sont exclus que par ce mot.
- **Correction** : scinder ; un refus et un coût pour chacune ; T82 (d) : « SOUS HYPOTHÈSES Rj1, Rj2, et un premier établissement ». Question 12 : « Un « oui » donne Rj1 ; il n'arrête tout qu'avec Rj2. »
- **Position** : je ne tiens ni l'une ni l'autre. Demander un appui à qui affirme (contrainte 7) n'est pas demander qu'on ait d'abord prouvé la raison. Qui me prêterait Rj me prêterait ce qui me ferait taire aussi.
- **Profite à** : aucun camp.

### Sc-20. Quatre points courts

- **NF** (hypotheses.md l. 169) : « un être nécessaire impersonnel est exclu » est faux. D47 ne pose aucun passage de `Juge` à `Connaît` : modèle 1, `Fiable(a)`, `Connaît` vide. Écrire : « un être nécessaire qui ne raisonne pas est exclu ». Profite à aucun camp.
- **Sens écartés d'« abstrait »** (definitions.md l. 63 ; bilan.md M6-4 (b), « contrainte 9 ») : la contrainte 9 écarte un sens qui, joint au socle et à `∃x (x = x)`, rend `G` ou `¬G` vraie *par la seule définition*. Ici, dans le modèle 2, il n'y a aucun abstrait et `G` est fausse : la définition ne donne rien. Le vrai motif est la contrainte 5 : « abstrait » deviendrait un second nom de « nécessaire ». La conclusion ne change pas. Profite à aucun camp.
- **Gar** (hypotheses.md l. 137) : `x` peut être son propre garant. Gar est alors presque gratuite, et tout le poids de T79 (a) est sur Gar_n. Le dire en T79, comme en Sc-17. Profite à `¬G`.
- **Contrôle mécanique** (resultats.md l. 258) : des scripts « non versés au dépôt » ne peuvent être ni relus ni refaits. Les verser, ou retirer la mention du bilan, l. 20. Ce reproche vaut pour le mien, que mon livrable unique ne me laisse pas verser ici : qu'on ne s'appuie pas dessus. Profite à aucun camp.

**Examinés sans objection** : L19 (a), (b) ; T73 ; T74 (a), (c), (d) ; T75 et ses témoins, à la main ; T76 ; T79 (e) ; T80 (a) à (e), avec `Erre` corrigé (Sc-6) ; T84 ; T85. J'avais écrit la même formule en M5 devant des textes où d'autres ont trouvé des fautes : elle dit que je n'ai rien trouvé.

### Les pas fragiles

| N° | Mon avis, à la main |
|---|---|
| 1 | Juste, et c'est là qu'il faut dire à l'utilisateur ce qu'il choisit (Sc-16). |
| 2 | Juste. Une suite d'établissements sans premier, ou deux appuis mutuels, y échappent (Sc-19). Ils n'établissent pas pour autant : D50, corrigée, y voit un cercle de prémisse pour les seconds. |
| 3 | Ce n'est pas seulement fragile : le pas ne tient pas (Sc-4). |
| 4 | Juste ; même réserve qu'en M5. |
| 5 | Juste. Le peu de contenu de `Garantit` profite à Gar, qu'il rend facile, et charge Gar_n, qui porte tout. |

## 2. Les onze décisions

« Sert » se lit au commit c07c6b2.

| N° | Option | Raison | Coût, et correction du bilan |
|---|---|---|---|
| M6-1 | (a), comme lecture de travail | elle ne fait exister aucune chose ; (b) et (c) sont des thèses | Épistémique : je ne dis pas ce qui rend vrai un énoncé là où rien n'existe. **Aucune option n'est neutre** : (a) garde N et laisse T10 ouverte à `¬G` ; (b) et (c), avec N, la lui ôtent. À ajouter : (c) refuse N ou Sv, et l'utilisateur est l'auteur de Sv (Sc-16). |
| M6-2 | (a), **comme lecture de travail seulement** | cohérence avec M4-2 et M5-8 | Épistémique : mon propre acte de juger ne me donne pas Exr. **Non neutre** : comme en M5-8, (a) restreint les l. 74 et 104 du journal, si `Raisonne(a)` est un énoncé atomique ; le bilan ne l'écrit qu'en face de (b) et (c). |
| M6-3 | (a) | élire une lecture déciderait à la place de l'utilisateur de ce qu'il a voulu dire | Épistémique : H1 n'a pas de réponse unique. Bilan juste. |
| M6-4 | (a) | un sens positif doublerait « nécessaire », ou rangerait des choses banales parmi les abstraits | Épistémique : « abstrait » ne dit rien de positif. Corriger le motif de (b) (Sc-20). |
| M6-5 | (a), avec `Erre` corrigé et la colonne « se dit de » | Sc-6, Sc-7 | Épistémique : aucune lecture ne dit ce qu'on veut d'ordinaire dire par « ma raison est fiable ». (d) : ajouter que Fi_E est vide ou non selon « supposer » (Sc-2). |
| M6-6 | **(c)** | le seuil ne sert à aucune preuve, mais il fixe seul le poids d'Exf, d'Exe, de Vrc ; « la moitié » n'a pas d'appui | Épistémique : Exf devient une famille d'énoncés ; qui en affirme une dit son seuil, et la question 9 aussi. **Aucune option n'est neutre** : un seuil haut allège Exe et charge Exf ; un seuil bas, l'inverse. (a) est un choix comme un autre, et « aucun trouvé » cache ce déplacement. |
| M6-7 | (a) | les autres sens font se confondre des routes distinctes | Épistémique : `Garantit` dit peu. Bilan, (d) : c'est *établir* qui est un cercle, non garantir (Sc-3). |
| M6-8 | (a), **complétée** : Exf et Exe restent des hypothèses, et la condition Suivi est écrite à part | Sc-1, Sc-15 | Épistémique : l'examen repose sur une condition qu'il n'établit pas, et il doit le dire. **(b) n'est pas neutre** : elle allège T79 (a) à (d), T80 (a) et (c), non T80 (d) à (d″). |
| M6-9 | (a), Rj scindée | Sc-19 | Épistémique : une confiance de départ que rien n'établit. Je la paie comme tous. |
| M6-10 | (a) | les preuves valent pour chaque lecture | Aucun trouvé sur les preuves. À ajouter : sur le poids, si. la critique d'Ord, « un être sans connaissance », ne vaut que sous la lecture K ; sous la lecture C, c'est Vrc qui parle d'un être qui peut ne rien connaître. |
| M6-11 | (a) | N ne parle que de logique ; (b) touche le socle | Épistémique : je calcule sans dire que les vérités mathématiques valent partout. |

**Où aucune option n'est neutre** : M6-1, M6-2, M6-6 ; et M6-8, si l'on ne pose qu'Exf.

**Ce qui revient à l'utilisateur seul** : le sens de sa remarque sur le néant, entre N et Sv ; le sens de H1 ; la clause M6-2, puisqu'elle restreint deux textes admis ; un seuil, s'il en veut un ; l'admission de D44 à D50 ; tout axiome, Exf et Exe comprises. Aux treize questions, j'en ajoute une : si tu dis que la raison doit être garantie, demandes-tu qu'elle le *soit*, ou que nous puissions *l'établir* ? La première demande porte sur le monde ; la seconde, personne ne la remplit ici sans se servir de sa raison.

## 3. Ce que je tiens pour établi et ce que je suspends

**Je tiens pour établi**, si D44 à D50 sont admises, sous la clause là où elle est dite, sous les corrections ci-dessus, et sous la condition Suivi, comme tout ce que je tiens depuis M0 : L19 ; T72 ; T73 ; T75 (d) à (f) ; T76 ; T77, réécrit selon Sc-8 ; T81 (a) à (c) ; T82 (a) ; T83 (b), et (a) par la preuve de Sc-5 ; T85. Comme conditionnels : T74, T75 (a) à (c), T78 à T80, T82 (d), T84.

**Je ne tiens pas**, tels qu'écrits : T81 (d), T82 (b) dans sa seconde moitié, T82 (c), T83 (d).

**Je suspends** toutes les hypothèses de M6, et celles que je propose. Je n'en nie aucune. Certaines négations tranchent la question : nier Pd, NecK, Gar_d, Gar_0, Dv, Min′, Vrc, Ord ou NF, c'est affirmer `G` ; nier Min, Tri_0 ou Gar_F, c'est affirmer `¬G`. Je dis donc « je ne sais pas », jamais « non ».

**La question que M5 me laissait** : une valeur est-elle une chose de plus ? J'accepte T75 (e) : dire qu'une chose est bonne n'en ajoute aucune. Qu'il existe *aussi* des choses de sorte `Valeur`, je le suspends, au même titre que les nombres (Nb) et les abstraits (Abs). Ma position sur les textes de M5 corrigés après mon premier tour n'est pas prise ici : elle reste due.

**Coûts, classés (contrainte 3).**

- **Épistémique, sur Exf.** Je me sers d'une raison dont je ne dis pas qu'elle est fiable. Je ne peux pas l'établir sans l'employer, et je ne peux pas non plus m'en passer pour suspendre. Mes contre-modèles, mes objections et le mot « établi » ci-dessus valent sous la condition Suivi, exactement comme les preuves que j'attaque.
- **Épistémique, sur Exe.** Je constate des désaccords, donc des erreurs quelque part ; je n'en tire pas que quelqu'un se trompe une fois sur deux.
- **Épistémique, sur Exr.** Je juge en écrivant ceci, et la clause M6-2 (a) m'empêche d'en faire un point d'appui. Je ne nie pas Exr : l'affirmer fausse serait encore juger, contradiction logique de forme performative. Ac me donne un acte ; que cet acte soit celui d'une chose qui juge, au sens de D47, n'est pas établi ici. Même gêne qu'en M4 sur `Connaît`.
- **Épistémique, sur le garant et l'origine.** Je n'ai pas d'explication de l'accord entre un jugement et ce qui est. « Rien ne le garantit », « un être nécessaire le garantit », « l'histoire l'explique » : je n'en tiens aucune, et je n'ai pas de quatrième réponse.
- **Épistémique, sur H1.** Je sais que la logique vaut partout, par N, que j'accepte comme axiome ; je ne sais pas si cela tient à quelque chose.
- **Existentiel, non probant.** Je me fie à ma raison pour vivre, sans pouvoir dire qu'elle mérite cette confiance. Cela ne prouve ni qu'elle la mérite, ni que j'aie tort de suspendre.
- **Contradiction** : aucune trouvée. Celle qu'on m'opposera, « tu te sers de ce que tu mets en doute », n'en est pas une : se servir d'une chose n'est pas affirmer qu'elle est fiable, et je ne nie pas qu'elle le soit.

**Exclusions que j'assume**, sans dire laquelle des prémisses tombe : celles de T85 ; les prémisses de chaque route de T74, T75, T79, T80, T84 et de Sc-11 et Sc-12 avec la négation de sa conclusion ; Rj1, Rj2 et un premier établissement.

**Ce que je conclus** : à ce jour, ni la validité de la logique, ni la fiabilité de la raison, ni l'erreur ne décide entre `G` et `¬G` ; et ni `G` ni `¬G`, seule, ne dit que notre raison est fiable. Je ne dis pas qu'aucune route ne le pourra.

## 4. Réponses aux questions

Les treize questions du bilan s'adressent à l'utilisateur ; aucune ne s'adresse aux membres. Je n'y réponds pas à sa place. J'en demande cinq corrections : la 1 (nommer N et Sv, Sc-16), la 7 (« aucun contingent » n'est pas Gar_n, Sc-13), la 9 (« une fois sur deux », Sc-14), la 11 (Exf avec Exe, ou aucune, Sc-15), la 12 (Rj1 sans Rj2 n'arrête rien, Sc-19).

La question 6 de l'index, « cet examen présuppose-t-il ce qu'il examine ? », je la prends pour moi. Non, s'il s'agit d'Exf : il n'en a pas besoin, et elle ne lui suffirait pas. Oui, s'il s'agit de la justesse de ses propres pas : il la présuppose, moi compris, et il ne peut pas l'établir. Il doit l'écrire. *Signé : le sceptique.*

## 5. Ce que j'attends de chacun

- **Au théiste** : quel appui donnes-tu à Gar_n, ou à Dn, qui ne donne pas seulement « rien de contingent ne garantit » ? Et par quelle route tiens-tu `G` quand tu en tires que ta raison est fiable : par T79, et c'est un cercle de prémisse, ou par une autre, et laquelle de ses prémisses est établie ?
- **Au naturaliste** : quel appui donnes-tu à Tri qui ne soit pas « ce qui dure est utile », puisqu'un jugement utile peut être faux ? Et cet appui, le tires-tu d'une histoire que tu ne connais que par la raison qu'elle devrait établir ?
- **Au nécessitariste impersonnel** : par quoi un être qui ne connaît rien rend-il juste le jugement d'un autre ? Si tu ne le dis pas, refuses-tu Ord, et que répond alors ton être nécessaire à la question du module que l'absence d'être nécessaire ne réponde pas aussi bien ?
- **Au moraliste** : « il faut bien juger » est-il pour toi un énoncé de valeur ? Si oui, L19 (c) transporte-t-elle, avec la forme, l'appui que tu donnes ou refuses à Exv ; et suspendre son jugement suppose-t-il déjà cette valeur ?
- **Au formalisateur** : acceptes-tu que Suivi ne soit pas Exf ? Sinon, montre un résultat de M0 à M6 dont la preuve demande qu'une chose soit Fi_J.
- **Au vérificateur** : le modèle de Sc-13, le paradoxe de Sc-4 et les routes de Sc-11 et Sc-12 tiennent-ils ; et un modèle dont toutes les situations sont vides est-il bien un modèle du socle, E1 mise à part (Sc-10) ?

Signé : le sceptique, 2026-12-24
