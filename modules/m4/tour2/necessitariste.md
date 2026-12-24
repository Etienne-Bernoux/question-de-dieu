---
title: "Question de Dieu : M4, réplique, nécessitariste impersonnel"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, personnel, unicite, objections]
status: draft
updated: 2026-12-23
---

# M4, réplique : le nécessitariste impersonnel

Objet : verdicts provisoires du [débat](../debat.md) (commit c564915), les quatre autres premiers tours, et mon [premier tour](../tour1/necessitariste.md). Numérotation du débat. Notation des modèles : celle des [résultats](../resultats.md). « La chaîne » : `{c1, c2, …} / ∅`, `c(n+1) → cn`.

**Contrôle.** Toutes les preuves sont à la main. Certaines ont aussi passé un contrôle borné, par un script de travail que j'ai exécuté et qui n'est pas versé (trois choses et deux situations, deux choses et trois situations) ; elles portent « borné ». Un contrôle borné n'est pas une preuve : le vérificateur doit refaire tout ce que liste la partie 7.

## 1. Réponse à la question : Kdep, Cdep, Fdep et N11

**J'accepte la mention pour les trois, avec une précision. Je retire la phrase de N11.**

### La mention

Soit `Γ` = {Pr_c dans toute situation, Pc partout, Pn_i}.

- Sous `Γ`, Kdep équivaut à **non-H3_K**, et non à GI_K (borné). Témoin de l'écart : la chaîne, extensions vides. `Γ` et Kdep y sont vraies, `G` y est fausse, donc GI_K aussi.
- Kdep n'équivaut à GI_K que si `G` est acquis : sous les prémisses de L7, avec E1.
- Pr_c doit valoir dans toute situation : la chose qui connaît sans cause peut être ailleurs que dans `r`.
- De même pour Cdep et non-H3_C, Fdep et non-H3_F.

### Une raison de Kdep qui ne soit pas non-H3_K ?

**Je n'en ai pas.** Hors de `Γ`, Kdep dit plus que non-H3_K : dans `{c} / ∅`, `Connaît(c, c)`, non-H3_K est vraie à vide et Kdep fausse. Mais ce surplus porte sur les contingents, et Pr_c, que je tiens, le donne déjà. Reste l'inévitable sans cause, et là Kdep est ma conclusion. Mon appui du premier tour, « ce que nous voyons connaître a une cause », est une INTUITION sans observation admise (P-21) : je ne le compte plus.

Conséquence, que j'assume : **non-H3_C, non-H3_K et non-H3_F sont chez moi des thèses posées, non des conclusions.** Je n'ai pas de route vers elles. Ma fiche, qui les annonce « à démontrer en M4 », est à corriger.

### La phrase de N11

« Une route vers GP_L ou GI_L dont `Γ` ne contient pas `G` sert aussi `G`, par la même preuve » est fausse : en T53 (b), Tr_K est superflue pour `G`. Ce qui reste vrai : une telle route **entraîne** `G`. Pour dire qu'elle **sert** `G`, il faut refaire la clause 4 avec `G` pour cible.

Fait pour `¬`Kdep : avec Pr_c, Pc partout et Pn_i, elle sert bien `G`. Témoins où `G` est fausse :

| Prémisse retirée | Témoin |
|---|---|
| `¬`Kdep | la chaîne, extensions vides |
| Pr_c | `{c} / ∅`, `Connaît(c, c)` |
| Pc | `{z} / {z}`, `Connaît(z, z)` dans `r` ; `y → z` dans `s2`, `y` hors de tout domaine |
| Pn_i | `{z, u} / {z, u}`, `Connaît(z, z)` dans `r` ; `z → u` dans `r`, `u → z` dans `s2` |

## 2. Verdicts

### Contesté 1. A et P-1 : il n'y a pas « deux conjonctions » vers « non personnel », il y en a autant qu'on veut

*Ce que je concède* : T52 (a) à (d) tiennent ; le titre et « exactement autant » sont faux ; les routes de Né-12 et de Sc-1 sont valides.

*Ce que je conteste* : « deux conjonctions mènent à « non personnel » au sens du choix ». T54 (c), `G` et Cnst, déjà dans le brouillon, ne contient aucun mot nouveau : c'en est une troisième. L'index corrigé referait la faute qu'il corrige.

**Énoncé.** Soit `Θ` un ensemble d'énoncés sans `Choisit`, `Connaît` ni `Vise`, sous M4-2 (a).

1. `Θ` donne GI_C si et seulement si `Θ` donne `G` et Cnst. De même pour « aucun être nécessaire ne choisit une chose qu'il connaît », avec `G`.
2. `Θ` donne GI_F si et seulement si `Θ` donne `G` et « aucun être nécessaire n'est cause de rien ». De même pour GI_KV.
3. `Θ` ne donne GI_K que s'il n'a aucun modèle.

**Preuve.** RC.

- *Si.* (1) Qui choisit est cause variable (D29, limites 1 et 2) ; Cnst l'exclut d'un être nécessaire. (2) Qui vise est cause, directement ou par intermédiaires (D31, limite 1) ; dans les deux cas il est cause directe d'une chose. Sans effet, il ne vise pas, et ne choisit pas non plus.
- *Seulement si.* GI_L contient `G`. Soit un modèle de `Θ` où `G` est vrai et la seconde condition fausse. On change les seules extensions des mots nouveaux ; aucun énoncé de `Θ` ne change de valeur, ces mots n'y figurant pas et n'entrant dans aucune base. (1) Un être nécessaire `g` est cause variable de `y` dans `s` : poser `Choisit(g, y)` et `Connaît(g, y)` dans `s`. (2) `g` est cause de `y` dans `s` : poser `Vise(g, y, y)` et `Connaît(g, g)` dans `s`. (3) Poser `Connaît(g, g)`. Les limites de D29 à D31 sont respectées, et GI_L est fausse.

(1) et (2), pour C et F : borné. Les deux routes trouvées sont des cas : {Nec, Pn_i} et {Nht, Préc_f} sont deux façons d'obtenir Cnst.

**Remarque de 1.A**, « aucune des deux routes n'atteint un fondement » : juste pour ces deux-là, à ne pas étendre. `{g, w, c} / {g, w}`, `g → w` partout, `w → c` dans `r` : `G`, Cnst et GI_C sont vraies, et `g` est le fondement de `c` par intermédiaires.

**Ce que cela me coûte.** L'écart paraît me servir ; il ne me sert pas. Je ne tiens pas Cnst. Et ma thèse 2 avec un contingent donne un effet à un être nécessaire : la voie sans mot nouveau vers GI_F m'est alors fermée.

**Texte proposé**, index : « Aucun énoncé sans mot nouveau ne mène à « personnel ». Des énoncés sans mot nouveau mènent à « non personnel » au sens du choix si et seulement s'ils donnent `G` et Cnst ; au sens de la fin, si et seulement s'ils donnent `G` et « aucun être nécessaire n'est cause » ; au sens de la connaissance, jamais. L'écart vient des limites de D29 et de D31, non d'un fait sur un être nécessaire. » T54 (g) et (h) deviennent deux cas de (c).

### Contesté 2. Th-5 : à rejeter quant au défaut

*Ce que je concède* : ajouter « directe » ne nuit pas, et le motif de l'écart entre D29 et D31 manque.

*Ce que je conteste* : le pas qui décide, « « directe » n'est pas écrit », et l'équivoque sur « cause ». Le [cadre](../../../socle/cadre/4-definitions.md) l'écrit : « cause » est la relation de D4, directe ; « cause de l'existence de `x` par intermédiaires » est un autre nom, qui « ne touche ni D4, ni D19, ni D2 ». D28 et D29 emploient le premier. D31 dit expressément « directement ou par intermédiaires ». Aucun mot ne change de sens dans une inférence : la contrainte 5 n'est pas atteinte.

Verdict demandé : REJETÉE quant au défaut ; P-7 garde les deux motifs à titre éditorial. C'est la seule objection que j'aie trouvée à rejeter ainsi. Ce rejet n'aide pas ma position : la lecture directe est maintenue dans les deux cas.

### Contesté 3. Né-1 et Th-9 : verdict qui m'est favorable, mal fondé en partie

*Ce que je maintiens* : `G`, H2_d et un contingent donnent GP_V sans prémisse sur une personne ; je demande toujours le retrait de V.

*Ce que je conteste* : « équivoque (contrainte 5) ». D32 écrit que le mot nu « personnel » « n'entre dans aucune inférence » et donne un nom à chaque lecture. Une équivoque demande une inférence où le mot change de sens ; ni mon objection ni celle du théiste n'en montre une. Le défaut est un choix de mot. Verdict demandé, pour les deux : PARTIELLEMENT FONDÉE. Le retrait revient donc entièrement à l'utilisateur, sous M4-1.

### Contesté 4. Né-3 : le type « pétition de principe » n'est pas établi

Le lemme tient (borné). Mais une équivalence sous `Γ` n'est pas un cercle, et le journal (l. 133) n'a adopté aucun critère de cercle. Le débat le dit lui-même en 1.G.4. Mon type est à réduire à « mention manquante ; coût mal placé ». Cela me sert un peu : je le signale.

### Contesté 5. Sc-13 : pas de « glissement de quantificateur »

D32 déclare sa portée, « au moins une fois », et aucune preuve n'en change en route. Ce qui est établi est l'effet sur les charges, non écrit. PARTIELLEMENT FONDÉE ; la correction P-9 reste.

### Contesté 6. Table L : une ligne manque

`¬`Cnst_i sert `G` avec Pn_i, Pc partout et (b_L4), par la route de Sc-3 que la table H inscrit. Elle doit figurer à côté de `¬`Kdep et `¬`Perm. À la même ligne, dire que `¬`Cnst, `¬`ChV et `¬`H3_L **entraînent** `G` à elles seules : chacune affirme un être nécessaire.

### Contesté 7. Table H, source

La route `G`, Conn, Sav, Tr_K vers GP_K est donnée au synthétiseur, « à contrôler ». Elle est au [premier tour du vérificateur](../tour1/verificateur.md), l. 95, avec son modèle commun et ses quatre témoins. Source à corriger, ici et en section 8.

### Acceptés

| N° | Motif, ou ce que j'en tire |
|---|---|
| Né-2, Né-4, Né-5, Né-6, Né-8, Né-10, Né-12 | acceptés sans réserve |
| Né-7 | accepté. Ajout : « sous GI_C » s'affaiblit en « sous non-H3_C » (borné) |
| Né-9 | accepté comme option manquante, non comme faute : voir P-9 |
| Né-11 | partiel accepté ; phrase retirée (partie 1) |
| Th-1, Sc-2, Sc-19 | refaits. Ajout : Reg_i et PdT donnent aussi Uniq (borné), tout autre inévitable dépendant alors du tout |
| Th-2 | accepté, et il alourdit ma position (partie 3) |
| Th-3 | accepté : mes prémisses vers GI doivent valoir partout. Charge plus lourde que celle d'en face |
| Th-4, Th-6 à Th-8, Th-10 à Th-13 | acceptés |
| Sc-1, Sc-3, Sc-7 à Sc-12, Sc-14 à Sc-20 | acceptés ; Sc-1 devient un cas du contesté 1 |
| Sc-4, Sc-5, Sc-6 | acceptés, dans la mesure du verdict |
| Na-1 à Na-5, Na-7 à Na-12 | acceptés, partiels compris |
| Na-6 | accepté. Ajout : Mo, PdT, TP et deux choses font un cycle, donc sont incompatibles avec Acyc **et avec (b)**. Si l'utilisateur admet Acyc, la route n'a plus de modèle commun et quitte le compte de `¬G`. Cela me sert : je le signale |

Contre-modèle (b_fin) de 1.G.2 : refait à la main, sans faute trouvée.

## 3. Objections des autres qui touchent ma position

**Th-2, la plus lourde.** Je tiens, comme hypothèses, qu'une chose connaît dans `r` (Sav) et que ce qui connaît a une cause. Avec (b) et les choix successifs, ces deux énoncés excluent Or_K, et pas seulement Tr_K.

Preuve. RC. Soit `x0` que donne Sav. Kdep lui donne une cause ; Or_K la relie, par une suite finie d'un pas au moins, à `x1` qui connaît ; et ainsi sans fin. Les suites mises bout à bout n'ont pas de dernier terme et ne se prolongent plus, contre (b). (Borné : aucun modèle ; chacune des trois prémisses Kdep, Or_K, (b) retirée, il y en a.)

Je dois donc soutenir ceci : dans `r`, une chose connaît, et **aucune de ses causes, directe ou par intermédiaires, ne connaît rien**. Au premier tour, je ne concédais qu'un pas, d'une cause qui ne connaît pas à un effet qui connaît. Coût métaphysique. Il répond à celui du théiste, une connaissance que rien ne produit ; aucun des deux n'est une contradiction. De même, si une chose vise, je nie Or_F.

Ce coût dépend de (b). Avec (b_fin) à sa place, Sav, Kdep et Or_K sont compatibles (1.G.2) : je pourrais tenir Or_K, au prix d'une suite sans fin de choses qui connaissent. Je garde (b).

| Objection | Ma réponse | Coût |
|---|---|---|
| Sc-18, T51 (e) | avec Pr_c, Pc, (b) et les choix, Cnst_i exclut tout contingent (borné). Si un contingent existe, je nie Cnst_i : un inévitable a des effets ici et non là | épistémique : rien ne dit comment (T30) |
| Né-7, ChV | sous non-H3_C : Cnst, ou `¬`ChV. Je ne dis pas laquelle | épistémique |
| Th-4, ChT | avec `G`, H2_s et un contingent, elle donne GP_C ; dans ce cas je la nie | celui de non-H3_C, rien de plus |
| Th-4, Chx et Or_C | je suspends Chx, qu'une chose choisisse. Si elle est établie, je nie Or_C | métaphysique, comme Or_K |
| Th-6, Ag et Or_KC | de même : Ag suspendue, sinon Or_KC niée | métaphysique |
| Sc-1 | je ne tiens ni Nht, ni Préc_f | aucun de plus |
| Na-8, Sc-3 | je prends Fdep ; ni Has ni Has_c. Je ne dois donc pas nier qu'on agisse en vue de quelque chose | celui de non-H3_F |

**Contradictions de la section 3 où je suis partie.**

1. *Situation à une chose* : je retire mon « non ». C'est un monde-chose, à vide, selon la lettre de D36 ; ce n'est pas un « tout » (D35). Modèles à parties en T57 (P-18).
2. *« Unique »* : je cède au naturaliste. Le mot nu se lit Un, ou ne s'écrit pas. Sous `G`, Uniq et Un coïncident ; sans `G`, lire Uniq ferait dire « unique » là où il n'y a rien.
3. *M4-7* : je cède au sceptique. (c) avec les mentions de P-25 dit tout ce que (a) dit, sans mot de plus.
4. *M4-2* : je maintiens (a), avec la clause à D18 et au §1.
5. *« Par hasard »* : je maintiens les contingents, M4-11 (a) ; texte corrigé en P-8.
6. *KV* : même situation. C'est une demande, non la correction d'une faute ; KC s'ajoute.
8. *Limite 1* : je la garde dans la définition, avec ses effets déclarés (M4-10).

## 4. Corrections contestées

| N° | Défaut | Formulation demandée |
|---|---|---|
| P-1 | « deux conjonctions » est faux | texte du contesté 1 ; T54 (g), (h) : « cas de (c) » |
| P-7 | présente « directe » comme la réparation d'un défaut | « cause directe (D4) » ; les deux motifs gardés |
| P-8 | un inévitable dépendant n'a aucun des deux mots, sans qu'on le dise : `{g, w} / {g, w}`, `g → w`, `Vise(g, w, w)` | ajouter : « D'un inévitable, on dit « avec dessein » ou « sans dessein » » |
| P-9 | KV dans une même situation et KC changent des options de M4-1 (a′) ; P-2 est suspendue à M4-1, celle-ci non | ajouter : « part KV et KC suspendue à M4-1 » |
| P-15 | « équivaut à sa conclusion » : laquelle ? | « Kdep équivaut à non-H3_K sous Pr_c dans toute situation, Pc partout et Pn_i ; à GI_K sous les prémisses de L7 et E1. De même Cdep, Fdep » |
| P-16 | condition trop forte | « sous non-H3_C, ChV équivaut à Cnst » |
| P-17 | route omise vers `¬G` : H3_C et Cnst (miroir de H3_F et Has) | ajouter : « H3_C et Cnst donnent `□¬G` », modèle commun : modèle 2 ; témoins : modèle 1, puis 𝔑 avec `Choisit(g, c)`. Mention : H3_C entraînée par `¬G` |
| P-18 | « incompatible avec Acyc » | « incompatible avec Acyc, donc avec (b) » |
| P-20 | me prête Kdep, Cdep, Fdep sans dire ce qu'elles valent | « `G` ; tout contingent est relié à un être nécessaire (thèse 2) ; non-H3_C, non-H3_K, non-H3_F, **posées**. Il doit les prémisses de L7 et ces trois thèses ; Kdep, Cdep, Fdep en sont une autre écriture sous Pr_c, Pc partout et Pn_i » |

Les autres corrections : acceptées telles quelles. P-14 : la phrase « des énoncés que rien n'appuie dans M0 à M3 » vaut contre moi, je la demande.

## 5. Décisions

« Camp » : au sens (r), sur la liste `L` du débat. Rien ici ne tranche à la place de l'utilisateur.

| N° | Ma position sur les options | Camp, et effet à part |
|---|---|---|
| M4-1 | (a′). (a) : V est un choix de mot que je déconseille. (b) KV seule : la plus facile à nier pour moi, je ne la demande pas. (c), (d) : à l'utilisateur | aucun. (a′) ôte GP_V au théiste, et à moi un GI_V sous Cnst |
| M4-2 | (a), avec la clause. (b) : T12 (e) tombe, et ma route par L7 l'emploie. (c) : acceptable s'il y a un critère d'enregistrement ; je n'en ai pas | aucun trouvé. Sous (b) ou (c), Sav deviendrait observable, ce qui aide la montée, et `Vise` réfuterait Has |
| M4-3 | (a), les trois portées nommées. (b) allégerait ma thèse par le seul mot ; (c) la réduirait à `r` | aucun. (a) me dessert |
| M4-4 | (a). (b) met `G` dans H3 | (a) aucun ; (b) `G`, par son énoncé |
| M4-5 | (c), complétée par Un et Uniq_f ; mot nu : Un. (a) dit « unique » sans rien qui existe ; (b) là où il y en a plusieurs | aucun |
| M4-6 | (a), « oui » à vide. (b), (c) : thèses réfutables dans une définition | (a) aucun |
| M4-7 | (c), avec les mentions de P-25 ; (a) avec les mêmes mentions me convient. (b) rouvre M3-8 : non | aucun |
| M4-8 | (a). (a″) est M4-10 (b) limitée à la limite 1 de D31 : **les deux décisions dépendent l'une de l'autre**, à écrire. (b) : je n'ai aucun motif d'exclure des fins sans personne ; elle ne me nuit pas | aucun dans `L`. À part : (a) fait que Prov donne Pr_c, puis `G` |
| M4-9 | (a). Je refuse que Kdep, Cdep, Fdep ou non-H3_L devienne un axiome, bien que j'y gagne tout | (a) aucun ; (b) table L, avec le contesté 6 |
| M4-10 | (a), à condition de nommer la limite employée dans chaque statut ; (b) acceptable | **« Aucun camp trouvé » est à corriger** : voir dessous |
| M4-11 | (a), avec P-8 corrigée. (b) laisse sans mot un contingent sans cause ; (c) attache « hasard » à tout être nécessaire | aucun |
| M4-12 | ma position n'en dépend pas. « Plutôt (b) » est une lecture du synthétiseur : à demander, non à conclure | aucun pour `G`. Reg avec TP ou PdT donne Uniq ; Reg_i avec PdT aussi, avec TP non |

**M4-10 : les limites servent les deux camps.** Sur `L` = 693514f, où H3_L, Cnst et Prov sont inscrites avec leur refus :

- *Vers `¬G`* : H3_C, Cnst et les limites 1 et 2 de D29 donnent `□¬G`. RC : un être nécessaire choisirait (H3_C), donc serait cause variable (limites 1 et 2), contre Cnst (borné). Modèle commun : modèle 2. Témoins, `G` vrai : sans H3_C, modèle 1 ; sans Cnst, 𝔑, `Choisit(g, c)` ; sans la limite 1, modèle 1, `Choisit(a, a)` ; sans la limite 2, `{g, w} / {g, w}`, `g → w` et `Choisit(g, w)` partout.
- *Vers `G`* : la limite 1 de D31, avec Prov, E1, Pc partout, (b), les choix successifs et Pn_i. C'est la route de Th-12. Témoin sans la limite 1 : `{c} / ∅`, `c` sans cause, `Vise(c, c, c)` ; Prov y est vraie, `G` fausse.

Sous (a), ces prémisses ne disparaissent pas, elles passent dans le sens des mots : d'où ma condition. Et je déclare que (a) m'aide : toute route sans mot nouveau vers GI_C et GI_F vient de ces limites.

**À l'utilisateur seul** : le sens de « personnel » et de « regrouper » ; le statut des limites ; les clauses à D18 et au §1 ; toute admission d'un axiome, Acyc compris ; et si son acte d'examiner est un cas de `Connaît`. Le journal porte « Personnel et bon se démontrent plus tard, avec d'autres axiomes » (l. 27) : il n'en nomme aucun, et rien n'y dit que ce seraient les miens.

## 6. Reste de M3 : T19 (a) sans les choix successifs

**Je tiens l'extension.** Elle reste « à contrôler » ; rien à reporter dans la fiche avant cela.

**Énoncé.** Si « Pc, (b), E1 et Pr, chacune dans toute situation, ne sont vraies ensemble dans aucun modèle du socle » est démontré sans les choix successifs, alors ce principe l'est aussi. Donc, si le principe est vrai, aucun modèle ne met T19 (a) en défaut sans lui.

**Preuve.** RC. Soit `A` non vide, où toute chose est en relation `R` avec une chose de `A`.

1. Une seule situation, de domaine `A × ℕ` ; `(y, n+1) → (x, n)` si et seulement si `R(x, y)`. Aucune chose n'est sa propre cause, aucun cycle (l'entier croît à chaque pas vers la cause), tout effet existe : c'est un modèle du socle, Acyc y valant.
2. E1 est vraie, `A` n'étant pas vide ; Pc aussi, toute cause étant dans le domaine ; Pr aussi, toute chose `(x, n)` ayant une cause `(y, n+1)`.
3. L'énoncé supposé rend donc (b) fausse : une suite de causes ne peut plus être prolongée, et n'a pas de dernier terme qui ne dépende de rien. Finie, son dernier terme aurait une cause, et elle se prolongerait. Elle est infinie.
4. Ses premières composantes forment une suite infinie de `A`, chacune en relation `R` avec la suivante : c'est le principe.

**Ce qui est repris, ce qui est neuf.** La construction n'est pas de moi : M3 l'a retenue pour L7, T26 (c) et T37 (b) et (d) (réplique du [sceptique](../../m3/tour2/sceptique.md), 1.1 ; [certifications](../../m3/tour2/certifications.md)). L'extension consiste à garder une seule situation et à lire Pr au lieu de Pr_c, avec un objet du domaine pour toute cause. C'est tout ce qu'il y a à contrôler.

Conséquence pour « sert » : si le principe est vrai, aucun modèle ne peut établir pour lui la clause 4. Les [hypothèses de M3](../../m3/hypotheses.md) écrivent qu'elle « n'y est pas établie » ; elle ne peut pas l'être par un modèle.

Avec (b_fin) à la place de (b), T19 (a) et L7 s'en passent.

**Texte pour la fiche, l. 83**, après contrôle : « Pour les choix successifs, aucun modèle n'est écrit, et, si le principe est vrai, aucun ne le met en défaut ; T19 (a) sans lui le démontrerait (M4) ».

**Autres restes**, inchangés depuis mon premier tour : l. 101 et 128, « coût épistémique », et non « aucun coût propre » ; l. 128 étendue à n12.

## 7. Position finale

**Thèse.** Il existe au moins un être nécessaire. Tout contingent est relié à un être nécessaire par une suite finie de causes. Aucun être nécessaire, dans aucune situation, ne choisit, ne connaît ni ne vise. Je ne dis rien de leur nombre.

| Prémisse | Ce qu'elle donne | Refus, ou coût assumé |
|---|---|---|
| E1 | point de départ | aucun : démontrée, avec observation |
| Pr_c, dans toute situation | L7, thèse 2 | métaphysique : universelle, sans motif démontré |
| Pc partout | L7, thèse 2 | épistémique : presque sans épreuve |
| (b) | L7, thèse 2 | métaphysique : ni régression ni cycle ; et, avec Sav et Kdep, la négation d'Or_K |
| choix successifs | L7, thèse 2 | épistémique : une suite que rien ne permet d'écrire |
| Pn_i | L7, thèse 2 | épistémique : aucune observation ne la tranche |
| non-H3_K, non-H3_C, non-H3_F | GI_K, GI_C, GI_F, donc GI_KV | épistémique, **le plus lourd** : trois thèses posées, sans raison qui n'en soit pas une autre écriture |
| Sav ; une chose vise dans `r` | rien pour ma thèse : tenues parce que les nier me coûterait davantage | métaphysique, avec les précédentes : `¬`Or_K et `¬`Or_F |

Aucune de ces prémisses ne se refuse au prix d'une contradiction, E1 mise à part, dont le refus contredit une observation. Coût existentiel, non probant : rien de nécessaire ne me connaît ni ne me destine à quoi que ce soit.

**Modèle commun** : `{g, c, d} / {g, c} / {g}`, `g → c` dans `r` et `s2`, `c → d` dans `r` ; dans `r`, `Connaît(c, c)` et `Vise(c, d, d)`. Tout le tableau y est vrai ; Or_K, Or_F, Cnst_i et ChV y sont fausses. Ma position est cohérente ; ce n'est pas un appui.

**Je retire** : la phrase de N11 ; le mot « route » pour mes trois prémisses sur la personne ; leur appui par l'expérience, et celui de `¬`Has ; mon « non » sur la situation à une chose ; « unique » lu Uniq ; ma préférence pour M4-7 (a) ; le type « pétition de principe » de Né-3 et « équivoque » de Né-1.

**Je concède au théiste** :

- la moitié commune, `G`, ne parle ni pour lui ni pour moi : aucune de mes prémisses de L7 n'exclut une volonté ;
- qui tient qu'une chose connaît sans cause, avec Pr_c, Pc partout et Pn_i, a GP_K sans autre prémisse ;
- sa montée par Or_K est mieux faite que mon arrêt : sous Pr_c, Pc partout et Pn_i seules, Or_K n'équivaut pas à sa conclusion, alors que Kdep équivaut à la mienne. Sous L7, Sav et Uniq, elle porte la même mention ;
- ma thèse nie pour toute situation, la sienne affirme pour une seule : la charge la plus lourde est de mon côté.

**Je concède à qui nie `G`** : tout repose sur Pr_c et (b), que je n'ai pas démontrées ; et si `¬G`, mes trois thèses sur la personne sont vraies à vide, donc n'appuient rien.

**Ce qui me ferait réviser** : une démonstration de `¬`Kdep, ou d'Or_K, ou de leurs semblables pour choisir et viser, sans prémisse équivalente à sa conclusion.

### À refaire par le vérificateur

1. Contesté 1 : la caractérisation, points 1 à 3, GI_KV et la variante KC ; les modèles infinis restent à la main.
2. Partie 1 : précision de P-15, et les quatre témoins de `¬`Kdep avec `G` pour cible.
3. Partie 3 : incompatibilité de Sav, Kdep, Or_K, (b) et des choix ; sa variante pour F.
4. M4-10 : les deux routes et leurs témoins ; H3_C et Cnst vers `□¬G`.
5. Reg_i et PdT vers Uniq ; ChV et Cnst sous non-H3_C.
6. Partie 6 : l'extension de T19 (a). À la main : modèle infini.
7. Le modèle commun de cette partie.
