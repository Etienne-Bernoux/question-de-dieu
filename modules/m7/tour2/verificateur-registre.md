---
title: "Question de Dieu : M7, second tour, vérificateur formel, registre"
type: knowledge
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, logique, but, sens, obligation, verification]
status: draft
updated: 2026-12-24
---

# M7, registre et lexique

Commit relu : `4d96817` ; les numéros de ligne sont les siens. « Sert » a le sens (r) : route valide, modèle commun, aucune prémisse superflue, E1 mise à part. « À part » : la route emprunte une autre hypothèse de M7. Une route valide n'accrédite aucune de ses prémisses. Sorties : section « M7, relecture du registre (2026-12-24) » des [annexes](../../../annexes/verifications.md), abrégées ici `detail.txt`. Borne : trois choses nommables, une hors de tout domaine, trois situations au plus.

## Synthèse

1. Script `check_m7_reg.py` : 409 contrôles, dont 291 lignes de la colonne ou de ses oublis. Premier lancement, code 1, une attente démentie ; dernier, code 0, cette attente gardée comme démentie. 916 lignes faussées exprès, toutes vues ; 30 fautes d'encodage, toutes vues, après ajout de quatre contrôles que quatre d'entre elles avaient demandés.
2. Statut : aucune ligne n'admet une hypothèse de M7. Aucune entrée n'élit une lecture ni ne conclut sur `G`.
3. Colonne : fausse pour Ac_D, pour les quatre formes en `_P`, pour Lim_A et pour trois prémisses de routes. Le reste est conforme à la lettre, dont Eb_L, Rb_L, Aut_n, Nob et Fdm.
4. Presque toutes les routes tues ou niées vont vers `¬G` ; Lim_A en a une vers chaque camp. Les corrections les écrivent à la même mesure ; aucune ne fait tomber un résultat.
5. Résultats : T96 range mal les sœurs de R-18 ; T87 (c) est dite « à la main » à tort. L20, L21, T86, T88 à T95 sont conformes, T92 et T94 compris.
6. Lexique : D53 et D56 disent autre chose que leur définition.
7. 25 corrections, 9 bloquantes et 16 mineures, en 56 remplacements, contrôlés un à un : chaque ancien texte se trouve une fois et une seule.

**Trois manques de mon recontrôle.** La sœur de R-10 est entière pour le théiste : ma sortie le disait, ma liste l'omet (G-23). Je n'avais cherché ni les formes en `_P` avec H3_F ou non-H3_F ajoutée (G-2, G-3), ni Lim_A avec les « si » de Lim_Dit et de Lim_Af (G-9) : les « aucun camp trouvé » du registre viennent de là.

## 1. Les hésitations du formalisateur, tranchées

| Point | Verdict | Pièce |
|---|---|---|
| Np_r en hypothèse, bien qu'elle suive de D15 et D16 | conforme. La dérivation n'est ni écrite en pas, ni encodée ; la ranger en résultat dirait plus que ce qui est contrôlé | `premisses.md`, l. 36 et 86 ; décisions, M7-9 |
| Np_r « tenue par les cinq » | exact : les cinq fiches le disent. Cela ne l'établit pas (`debat.md`, l. 335), et le registre doit le dire | G-14 |
| D51 à D58 « retenue à titre provisoire » | conforme : c'est la formule de D28 à D50, et la ligne ajoute « à admettre ou non par l'utilisateur ». « Aucune n'est admise » (`premisses.md`, l. 14) porte sur les prémisses | registre, lignes D28 à D58 |
| Lim_A sous M7-4, Lim_Dit sous M7-10, Lim_Af sous M7-1 | rattachement acceptable, du fait du formalisateur : ces décisions portent sur le mot (`Adopte`, `Dit`, `Affirme`), non sur l'inscription de la limite. À dire ; pour Lim_Af, avec « lecture de travail » | décisions, l. 227, 230, 236 ; G-18 |
| « H3_F exercée partout » sous M4-3 (a) | conforme : M4-3 (a) nomme les trois portées, dont celle-ci | décisions, l. 108 |

## 2. Colonne des camps

- Conformes à la lettre (`detail.txt`) : Eb_L, Rb_L, Sans_L, Avec_L, Don_L, Reste_L, Nd, Aut_n, Aut_d, Aut_0, Don_N, Tb_N, Nob, « H3_F exercée partout », Chv, Chv_r, Eb_Ac, Ac_N, Inc_N, Fdn, Fdm, Fdt, les Ov, Np, Exa, Bf, Ob, Par, Cc, le pont, Lim_Dit, Lim_Af, et les refus cités.
- Aut_0 a d'autres routes que celles de sa ligne (Don_D et Aut_n, Don_A et Ac_N, R-10), dites à la ligne de l'autre prémisse. Aucun camp n'en dépend.
- Recherche, au plus trois énoncés en plus. Chaque hypothèse inscrite y est cherchée vers `G` et vers `¬G`, avec les seuls énoncés antérieurs, puis avec ceux de M7. Résultat, code 1 : 26 écarts avec la colonne, repris ou expliqués ici. Les formes en `_P` : G-2, G-3. Les prémisses de R-5, R-6, R-7 : G-4. Lim_A : G-9. Lim_Dit et Lim_Af vers `¬G` : la route écrite demande quatre énoncés en plus, un de trop pour la recherche ; elle est contrôlée comme ligne écrite. Une route trouvée par la seule recherche ne vaut que dans la borne : « Nd vers `¬G` avec Tb_N, Fde et Fdm » y passait, un modèle à quatre choses la réfute (`detail.txt`, « quatre choses »). Celles que les corrections reprennent se dérivent aussi à la main.
- « Aucun camp trouvé » pour Bf : la recherche n'en trouve pas non plus. Ce n'est pas une preuve qu'il n'y en a pas. Np_r n'est pas encodée : la mention y est à la main.
- Les routes « Lim_F1c, Nht, Préc_f, H2, L4 » dépassent trois énoncés : contrôlées comme lignes écrites, hors de la recherche.

## 3. Symétrie et décisions

- Les deux camps ont la même forme de ligne, le même « à part », la même mention « vraie si `G` » ou « vraie si `¬G` ». Aucun compte n'est donné comme mesure.
- Options citées : M7-2 à M7-7, M7-10 à M7-12 conformes. M7-9 : « aucune forme élue », conforme. M7-13, réservée à l'utilisateur, n'est citée nulle part comme arbitrée. M7-1 et M7-8 pour `Doit` : G-18.

## 4. Écarts de sens signalés

| Écart | Réel | Bien décrit |
|---|---|---|
| lecture V, M5 et M7 | oui | oui ; nuance : M5 (D41) dit « dans une situation au moins », M7 dit « dans s » |
| « fin », lecture F de M5 et D57 | oui | oui |
| « tenir », D39, D47 ; `Tenu`, M5-9 | oui | oui, sauf « tenir une thèse » : G-21 |
| affirmer, juger | oui | oui |
| `Chv`, `ChV` | oui | au registre et en tête du lexique ; absent de la ligne Chv : G-20 |
| Dessein, D31 | oui | oui, au point manquant près : G-20 |

Tus : trois équivoques, G-21. Aucune n'entre dans une route contrôlée.

## 5. Provenance

- Contrôlé : renvois des lignes lues, auteurs nommés, signataires d'Exa (G-12), tenant de Np_c (G-13), phrase de Chv (G-22).
- Une définition d'« assigner » : je n'en trouve pas. `definitions.md`, l. 39, dit de la fin assignée sans être produite : « Le troisième n'est pas écrit » ; le registre et le lexique le disent aussi. Une recherche vide n'établit pas l'absence.
- Une définition de « but » par l'utilisateur : `index.md`, l. 20, et `premisses.md`, l. 16, disent qu'il n'en a pas donné. Le journal, l. 140, parle du pourquoi et du dessein.
- « Sans Dieu, tout est permis » : source non vérifiée, dit au module ; je ne la vérifie pas.

## 6. Corrections demandées

Entre les doubles accents graves, le texte exact.

### G-1. Le registre. Ac_D : deux routes sans leur prémisse Eb_A

Gravité : **bloquante**. `detail.txt` : « Ac_D, Avec_D » et « Ac_D, Aut_d, Aut_0 » ne donnent pas `¬G` ; contre-modèle, le modèle 1, sans atome : rien n'a de but, et les trois énoncés sont vrais avec `G`. Avec Eb_A en plus, les deux routes servent. La table B des hypothèses abrège de la même façon.

- `socle/registre.md`, l. 252.
  - ancien : `` ¬G avec Avec_D, ou Aut_d et Aut_0, ou par R-3 et R-9. Avec des hypothèses antérieures, son refus, ¬Ac_D ``
  - nouveau : `` ¬G avec Eb_A et Avec_D, ou avec Eb_A, Aut_d et Aut_0 (R-3), ou par R-9. Avec des hypothèses antérieures, son refus, ¬Ac_D ``
- `modules/m7/hypotheses.md`, l. 109.
  - ancien : `` `¬G` : Avec_D ; ou Aut_d et Aut_0 ; ou R-3 ; pour Ac_D, aussi R-9 | ``
  - nouveau : `` `¬G` : l'une avec l'autre, et Avec_D, ou Aut_d et Aut_0 (R-3) ; pour Ac_D, aussi R-9 | ``

### G-2. Avec_LP, Don_LP : un camp est trouvé, `¬G`

Gravité : **bloquante**. `detail.txt`, pour les cinq lectures : Avec_LP avec Eb_L et H3_F, et Don_LP avec Rb_L et H3_F, servent `¬G`. H3_F dit que, s'il existe un être nécessaire, un tel être vise : la route R-16 s'arrête à non-H3_F, une prémisse de plus la mène à `¬G`. Sans hypothèse de M7 : Avec_VP avec Exb et H3_F ; Don_VP avec `¬`Exb et H3_F ; Avec_DP avec « un contingent existe », Prov et H3_F, ou avec Exf et Dv_n (recherche). Elles ne peuvent servir `G` : elles sont vraies dès que `¬G`. L'énoncé de T96 sur R-16 est exact pour la route seule. Mon recontrôle n'avait pas cherché ces formes avec H3_F.

- `socle/registre.md`, l. 239.
  - ancien : `` signalées ; aucun camp trouvé : avec Eb_L ou Rb_L elles donnent non-H3_F (T96, R-16), non ¬G ; ``
  - nouveau : `` signalées (servent ¬G, « à part » : Avec_LP avec Eb_L et H3_F, Don_LP avec Rb_L et H3_F ; vraies si ¬G). Avec Eb_L ou Rb_L seules elles donnent non-H3_F (T96, R-16), non ¬G. Avec des hypothèses antérieures : Avec_VP sert ¬G (Exb, H3_F), Don_VP sert ¬G (¬Exb, H3_F), Avec_DP sert ¬G (un contingent existe, Prov, H3_F ; ou Exf, Dv_n). Leurs refus servent G ; ``
- `lexique.md`, l. 607.
  - ancien : `` (Sans_LP, Reste_LP : servent G ; Avec_LP, Don_LP : aucun camp trouvé) ``
  - nouveau : `` (Sans_LP, Reste_LP : les deux camps ; Avec_LP, Don_LP servent ¬G) ``
- `modules/m7/resultats.md`, l. 299.
  - ancien : `` | non-H3_F, aucun camp | de même | R-15 | ``
  - nouveau : `` | non-H3_F ; avec H3_F en plus, `¬G` | de même | R-15 | ``

### G-3. Sans_LP, Reste_LP : le camp `¬G` est tu

Gravité : **bloquante**. `detail.txt`, pour les cinq lectures : Sans_LP avec Don_L et non-H3_F, Reste_LP avec Avec_L et non-H3_F, servent `¬G`. Sous non-H3_F leur condition est vraie, leur conclusion vaut donc sans condition. Le registre ne dit que `G`. Même mesure que G-2 : les quatre formes en `_P` ont chacune leur route vers `¬G`.

- `socle/registre.md`, l. 238.
  - ancien : `` signalées (servent G, « à part » : avec Eb_L pour la première, avec Rb_L pour la seconde, elles donnent GP_F, donc G, T96 R-15) ; ``
  - nouveau : `` signalées, les deux camps, « à part » : G avec Eb_L pour la première, avec Rb_L pour la seconde (elles donnent GP_F, T96 R-15) ; ¬G avec non-H3_F, et Don_L pour la première, Avec_L pour la seconde ; ``
- `modules/m7/hypotheses.md`, l. 172.
  - ancien : `` R-15 donne « un être nécessaire vise dans `r` », et R-16 sa négation. ``
  - nouveau : `` R-15 donne « un être nécessaire vise dans `r` », et R-16 sa négation. Camps, à part : Sans_LP et Reste_LP, **les deux** (`G` : R-15 ; `¬G` : non-H3_F, et Don_L pour la première, Avec_L pour la seconde) ; Avec_LP et Don_LP, `¬G` (H3_F, et Eb_L pour la première, Rb_L pour la seconde). ``

### G-4. Le registre. « Autres prémisses » : trois servent aussi l'autre camp

Gravité : **bloquante**. `detail.txt`. « Une chose contingente n'a pas de but donné » (R-7, route vers `G`) sert `¬G` avec Tb_N ; « … n'a reçu aucune parole » (R-5) avec Par_d ; « ce qui a un but donné n'en prend aucun » (R-6) avec Eb_Ac et Tb_N. Table A des hypothèses, l. 87 et 88, dit déjà R-7 et R-5 vers `¬G`. Et « tout être nécessaire choisit une chose dans r » sert `¬G` avec non-H3_C seul, sans hypothèse de M7 : pas seulement « à part ». Écrire « chacune du camp de sa route » charge un camp de moins (contraintes 4 et 7).

- `socle/registre.md`, l. 280.
  - ancien : `` signalées, chacune du camp de sa route, « à part » ; aucune n'est appuyée ``
  - nouveau : `` signalées, « à part » : ¬G pour celles de R-1, R-2, R-10 et R-13 ; les deux camps pour celles de R-5 (G par R-5 ; ¬G avec Par_d), R-6 (G par R-6 ; ¬G avec Eb_Ac et Tb_N) et R-7 (G par R-7 ; ¬G avec Tb_N) ; G pour celle de R-17. Avec des hypothèses antérieures : ¬G pour celles de R-5 et R-7 (Nht, Préc_f et H2) et de R-10 (non-H3_C). Aucune n'est appuyée ``

### G-5. Le registre. T96 : les sœurs de R-18 rangées vers G

Gravité : **bloquante**. `detail.txt` : la première sœur (Par_e, Lim_Dit, la négation de la conclusion de R-18) conclut `¬`Par_n, ni `G` ni `¬G` ; la seconde conclut `¬G` et est incompatible avec `G`. `modules/m7/resultats.md`, l. 332, le dit. R-1 bis et R-2 bis concluent `¬G`, ce que le registre ne dit pas. La lecture « (G) » vaut pour R-9 et R-10 seules.

- `socle/registre.md`, l. 517.
  - ancien : `` Variantes : R-1 bis, R-2 bis, sœurs de R-8 (¬G), de R-18, de R-9 et de R-10 (G). ``
  - nouveau : `` Variantes : R-1 bis, R-2 bis et la sœur de R-8 (¬G) ; les deux sœurs de R-18 (¬Par_n pour l'une, ¬G pour l'autre) ; les sœurs de R-9 et de R-10 (G). ``

### G-6. Le registre. D57 sans `n ≥ 1`

Gravité : **bloquante**. `modules/m7/definitions.md`, D57, demande `n ≥ 1`. Sans cette clause la suite peut être vide, et toute chose sans but donné devient sa propre fin dernière : Fde est alors vraie aux modèles 1 et 2, où elle est fausse (`detail.txt`, « D57 avec n = 0 »).

- `socle/registre.md`, l. 382.
  - ancien : `` z est une fin dernière de y si une suite finie de buts donnés mène de y à z et que z ``
  - nouveau : `` z est une fin dernière de y si une suite finie de buts donnés, d'au moins un, mène de y à z et que z ``

### G-7. Le lexique. D53 : « qui existe » manque

Gravité : **bloquante**. `modules/m7/definitions.md`, D53 : « contribue à ce que `w`, qui existe, dure ou agisse ». Le lexique dit « à ce qu'une autre existe, dure ou agisse » : contribuer à l'existence devient une fonction, ce que D53 laisse à Cc. Deux sens d'un même mot (contrainte 5). Le registre et la ligne `Concourt` du lexique sont exacts. Même glissement au refus de Cc.

- `lexique.md`, l. 263.
  - ancien : `` ce qu'une chose fait contribue à ce qu'une autre existe, dure ou agisse ; ``
  - nouveau : `` ce qu'une chose fait contribue à ce qu'une autre, qui existe, dure ou agisse ; ``
- `modules/m7/hypotheses.md`, l. 270.
  - ancien : `` une chose en cause une autre sans contribuer à ce qu'elle existe, dure ou agisse ``
  - nouveau : `` une chose en cause une autre sans contribuer à ce que celle-ci, qui existe, dure ou agisse ``

### G-8. Le lexique. D56 : « de personne »

Gravité : **bloquante**. `modules/m7/definitions.md`, l. 117 : « Exclut : une obligation de personne. N'exclut pas : une obligation en vertu de rien, de soi, d'un mauvais maître, ou d'une chose qui n'est personne. » Le lexique admet ce que D56 exclut.

- `lexique.md`, l. 266.
  - ancien : `` une obligation peut n'être de personne à personne, ni en vertu de rien ; ``
  - nouveau : `` une obligation est toujours celle de quelque chose ; elle peut n'être en vertu de rien, ou en vertu d'une chose qui n'est personne ; ``

### G-9. Lim_A : les deux camps, comme Lim_Dit et Lim_Af

Gravité : **bloquante**. Recherche, puis `detail.txt` : Lim_A avec Eb_A et « si `¬G`, rien dans `r` ne connaît, ne choisit, ni ne vise » sert `G`. À la main : une chose prend un but dans `r`, donc y connaît, choisit ou vise ; si `¬G`, rien ne le fait ; donc `G`. À la même mesure, elle sert `¬G` avec « si `G`, un être nécessaire prend un but dans `r` », non-H3_K, non-H3_C et non-H3_F. Ce sont les deux routes que le registre écrit pour Lim_Dit et Lim_Af. Mon recontrôle (l. 100) n'avait cherché qu'avec les énoncés inscrits, sans ces « si ». Laisser « aucun camp » à Lim_A seule rompt la symétrie (contraintes 4 et 7). L'énoncé « si `G`, un être nécessaire prend un but dans `r` » est de moi, écrit pour la symétrie : à inscrire avec les autres « si ».

- `socle/registre.md`, l. 276.
  - ancien : `` y connaît, y choisit ou y vise | HYPOTHÈSE, inscrite avec son refus, non admise ; aucun camp trouvé | Nécessitariste ; ``
  - nouveau : `` y connaît, y choisit ou y vise | HYPOTHÈSE, inscrite avec son refus, non admise ; signalée, les deux camps, « à part » : ¬G avec « si G, un être nécessaire prend un but dans r », non-H3_K, non-H3_C, non-H3_F ; G avec Eb_A et « si ¬G, rien dans r ne connaît, ne choisit ni ne vise ». Aucun camp trouvé sans hypothèse de M7 | Nécessitariste ; ``
- `lexique.md`, l. 620.
  - ancien : `` (Lim_A : aucun camp trouvé ; Lim_Dit, Lim_Af : les deux camps) ``
  - nouveau : `` (les deux camps) ``
- `modules/m7/hypotheses.md`, l. 131.
  - ancien : `` | Np_r, Bf, Lim_A | aucun trouvé | | ``
  - nouveau : `` | Np_r, Bf | aucun trouvé | | ``
- `modules/m7/hypotheses.md`, l. 130.
  - ancien : `` | Lim_Af | **les deux** | ``
  - nouveau : `` | Lim_Af ; Lim_A | **les deux** | ``
- `modules/m7/hypotheses.md`, l. 130.
  - ancien : `` « si `¬G`, rien dans `r` ne connaît, ne choisit, ni ne vise » ; même mesure | ``
  - nouveau : `` « si `¬G`, rien dans `r` ne connaît, ne choisit, ni ne vise » ; même mesure. Pour Lim_A, « si `G`, un être nécessaire prend un but dans `r` » au lieu du premier « si », et Eb_A au lieu du second | ``

### G-10. Le registre. Ch_D : la route qui donne GP_F est mal désignée

Gravité : **mineure**. `detail.txt` : Ch_D avec Lim_F1c, ou avec Aut_d et Aut_0, ne donne pas GP_F ; avec Aut_n et E1, ou avec Lim_F1e, Exf et Dn, oui. « La première » se lit ici comme la route par Lim_F1c. Les routes par Lim_F1c et par Lim_F1e, Exf, Dn sont de la table A : elles ne sont pas « à part ».

- `socle/registre.md`, l. 240.
  - ancien : `` signalée, les deux camps, « à part » : ¬G avec Lim_F1c (T90 (d)), ou Aut_d et Aut_0 ; G avec Lim_F1e, Exf et Dn, ou avec Aut_n et E1. Les deux routes de la table B des hypothèses ne sont pas à la même mesure : la première donne aussi GP_F ``
  - nouveau : `` signalée, les deux camps. Avec des hypothèses antérieures : ¬G (Lim_F1c, T90 (d)) et G (Lim_F1e, Exf et Dn). « À part » : ¬G avec Aut_d et Aut_0 ; G avec Aut_n et E1. Les routes vers G donnent aussi GP_F ``

### G-11. Le registre. Np_f, Np_fd, Fde : des « ou » et des « et » à distribuer

Gravité : **mineure**. `detail.txt` : Np_fd avec Exa, sans demande, ne donne pas Eb_O ; Np_f avec Exa ou Exa_d, Np_fd avec Exa_d, oui. Fde avec Avec_D, Aut_d et Aut_0 lus ensemble a des prémisses superflues ; Avec_D suffit, ou Aut_d et Aut_0.

- `socle/registre.md`, l. 263.
  - ancien : `` avec Exa ou Exa_d, elles donnent Eb_O (T92 (c)) ``
  - nouveau : `` Np_f avec Exa ou Exa_d, Np_fd avec Exa_d seule, donnent Eb_O (T92 (c)) ``
- `socle/registre.md`, l. 255.
  - ancien : `` ¬G avec Avec_D, Aut_d et Aut_0, ou par R-1. Avec ``
  - nouveau : `` ¬G avec Avec_D ; ou avec Aut_d et Aut_0 ; ou par R-1. Avec ``

### G-12. Exa et Exa_c : les signataires

Gravité : **mineure**. Exa : théiste (`modules/m7/tour1/theiste.md`, l. 248 ; `tour2/theiste.md`, l. 180) et nécessitariste (`tour1/necessitariste.md`, l. 304 ; `tour2/necessitariste.md`, l. 198). Exa_c : nécessitariste seul ; le théiste la suspend (`tour1/theiste.md`, l. 264 ; `tour2/theiste.md`, l. 195). `tour2/moraliste.md`, l. 47, nomme les deux pour l'ancienne Exa seulement.

- `socle/registre.md`, l. 266.
  - ancien : `` Signées par deux membres ; écrites par le formalisateur ; ``
  - nouveau : `` Exa signée par le théiste et le nécessitariste, Exa_c par le nécessitariste seul ; écrites par le formalisateur ; ``
- `modules/m7/hypotheses.md`, l. 244.
  - ancien : `` (formes d'origine, signées par deux membres) ``
  - nouveau : `` (formes d'origine ; Exa signée par le théiste et le nécessitariste, Exa_c par le nécessitariste seul) ``

### G-13. Np_c, Exa_cd : le moraliste les tient

Gravité : **mineure**. `population/ph-moraliste.md`, l. 180 : « Tient Np_c avec la demande, par suite de Np » ; il y assume « les Exa_d et Exa_cd ». `modules/m7/tour2/moraliste.md`, l. 183, de même. « Personne ne la revendique » est inexact.

- `socle/registre.md`, l. 264.
  - ancien : `` avec Exa_cd ; personne ne la revendique ``
  - nouveau : `` avec Exa_cd ; le moraliste la tient, avec la demande, par suite de Np ``
- `socle/registre.md`, l. 267.
  - ancien : `` le moraliste seul assume Exa_d ``
  - nouveau : `` le moraliste seul assume Exa_d et Exa_cd ``
- `modules/m7/hypotheses.md`, l. 240.
  - ancien : `` forme intermédiaire que personne ne revendique ``
  - nouveau : `` forme intermédiaire que le moraliste tient, avec la demande, par suite de Np ``

### G-14. Le registre. Np_r : ce qui est contrôlé

Gravité : **mineure**. Le statut HYPOTHÈSE est conforme (`premisses.md`, l. 36 ; décisions, M7-9). « Tenue par les cinq » est exact : les cinq fiches le disent (théiste l. 213, nécessitariste l. 197, moraliste l. 180, naturaliste l. 212, sceptique l. 162). Mais « elle suit de D15 et D16 » n'est ni écrit en pas, ni encodé (`premisses.md`, l. 86).

- `socle/registre.md`, l. 265.
  - ancien : `` aucun camp trouvé ; forme corrigée tenue par les cinq (M7-9), et non contrôlée sur l'aveu ``
  - nouveau : `` aucun camp trouvé, à la main ; forme corrigée tenue par les cinq (M7-9), ce qui ne l'établit pas ; non encodée, et sa dérivation depuis D15 et D16 NON CONTRÔLÉE ``

### G-15. T87 (c) est contrôlée par script

Gravité : **mineure**. Recontrôle, C2, et `detail.txt` : Lim_F1c, Lim_F1e et Acyc donnent T87 (c), les trois requises, modèle commun trouvé. « À la main seulement » est périmé. Restent à la main D55 et la lecture du tout hors des modèles.

- `socle/registre.md`, l. 508.
  - ancien : `` (c) DÉMONTRÉ SOUS HYPOTHÈSES Lim_F1c, Lim_F1e, Acyc, à la main seulement ; si D51 ``
  - nouveau : `` (c) DÉMONTRÉ SOUS HYPOTHÈSES Lim_F1c, Lim_F1e, Acyc, contrôlé dans la borne du recontrôle ; si D51 ``
- `lexique.md`, l. 431.
  - ancien : `` démontré ; (c) sous hypothèses, à la main | ``
  - nouveau : `` démontré ; (c) sous hypothèses | ``
- `modules/m7/resultats.md`, l. 369.
  - ancien : `` À la main seulement : L20, L21 (calcul propositionnel), T87 (c), les chaînes infinies, ``
  - nouveau : `` À la main seulement : L20, L21 (calcul propositionnel), D55 et la lecture du tout, les chaînes infinies, ``

### G-16. Le registre. Des « si » de routes ne sont pas inscrits

Gravité : **mineure**. `modules/m7/resultats.md` les emploie : R-2 bis, sœur de R-8, seconde sœur de R-18 (l. 330 à 332), Lim_Dit et Lim_Af (`hypotheses.md`, table B). « Une chose causée existe dans r » (routes par Fo) et « H3_F exercée dans r » (R-9) sont dans le même cas, parmi les prémisses catégoriques.

- `socle/registre.md`, l. 279.
  - ancien : `` R-4 : si ¬G, toute chose contingente a une fin dernière ; R-5 ``
  - nouveau : `` R-2 bis : si G, ce qui dit est nécessaire ; sœur de R-8 : si G, Ac_N ; sœur de R-18 : si G, un être nécessaire dit ; Lim_Dit et Lim_Af : si ¬G, une chose dit, ou affirme ; si G, un être nécessaire affirme ; Lim_A : si G, un être nécessaire prend un but dans r ; pour les trois : si ¬G, rien dans r ne connaît, ne choisit ni ne vise ; R-4 : si ¬G, toute chose contingente a une fin dernière ; R-5 ``
- `socle/registre.md`, l. 280.
  - ancien : `` (R-17, qui contient déjà G) | ``
  - nouveau : `` (R-17, qui contient déjà G) ; « tout être nécessaire vise dans r » (R-9, « H3_F exercée dans r ») ; « une chose causée existe dans r » (routes par Fo) | ``

### G-17. Le registre. D52 : la définition de « but pris » manque

Gravité : **mineure**. `modules/m7/definitions.md`, D52 : « `x` a un **but pris** s'il existe dans `s` et y prend quelque chose pour but. » Le registre ne donne que le terme premier.

- `socle/registre.md`, l. 377.
  - ancien : `` z peut être x, une autre chose ou une chose absente. `Vise(x, y, z)` avec ``
  - nouveau : `` z peut être x, une autre chose ou une chose absente ; x a un but pris s'il existe dans s et y prend quelque chose pour but. `Vise(x, y, z)` avec ``

### G-18. Le registre. M7-1 (a) et M7-8 (a), lectures de travail

Gravité : **mineure**. Décisions, M7-1 : « Non arbitrée. (a) sert de lecture de travail » ; M7-8 : (a) provisoire pour `Vise` et `Adopte`, lecture de travail pour `Doit`. Quatre lignes écrivent l'option sans le dire ; la même mention manque sur Ov_e et Ov_F, Ov_d et Ov_0, `¬`Ov_e, Np_f et Np_fd, où « M7-8 (a) » est à lire de même.

- `socle/registre.md`, l. 266.
  - ancien : `` M7-1 (a), M7-11 (a) ; ``
  - nouveau : `` M7-1 (lecture de travail (a), non arbitrée), M7-11 (a) ; ``
- `socle/registre.md`, l. 267.
  - ancien : `` M7-1 (a), M7-9 ; ``
  - nouveau : `` M7-1 (lecture de travail (a), non arbitrée), M7-9 ; ``
- `socle/registre.md`, l. 278.
  - ancien : `` M7-1 (a) ; [M7](../modules/m7/hypotheses.md) | ``
  - nouveau : `` M7-1 (lecture de travail (a), non arbitrée) ; rattachement du formalisateur ; [M7](../modules/m7/hypotheses.md) | ``
- `socle/registre.md`, l. 381.
  - ancien : `` M7-7 (a), M7-8 (a) ; [M7](../modules/m7/definitions.md) | ``
  - nouveau : `` M7-7 (a), M7-8 (lecture de travail (a) pour `Doit`) ; [M7](../modules/m7/definitions.md) | ``

### G-19. Le registre. Mentions d'un camp introuvable sans M7

Gravité : **mineure**. Table A des hypothèses, l. 90 : Chv_r, Ac_N, le pont, Lim_A, Lim_Dit et Np avec demande. Le registre le dit d'Ac_N et du pont, non de Chv_r ni de Lim_Dit.

- `socle/registre.md`, l. 250.
  - ancien : `` signalée (sert ¬G par R-10, « à part ») ; Chv l'entraîne ``
  - nouveau : `` signalée (sert ¬G par R-10, « à part » ; aucun camp trouvé sans hypothèse de M7) ; Chv l'entraîne ``
- `socle/registre.md`, l. 277.
  - ancien : `` Dans R-18 elle ne sert pas G, que Par_e et Par_n donnent déjà ``
  - nouveau : `` Aucun camp trouvé sans hypothèse de M7. Dans R-18 elle ne sert pas G, que Par_e et Par_n donnent déjà ``

### G-20. Le lexique. Dessein, Par, Exa, Chv

Gravité : **mineure**. Dessein : point manquant. Par_e à Par_d : les gloses ôtent « ce en vue de quoi elle existe », « qui se propose un but », « d'aucun être nécessaire ». Exa : une glose pour quatre énoncés distincts, dont T92 dépend. Chv : la ligne ne dit pas qu'il n'est pas ChV de M4 (`registre.md`, l. 115), que l'en-tête du lexique et le registre distinguent.

- `lexique.md`, l. 119.
  - ancien : `` sont examinées en M4 (D31) En M7, D51 ``
  - nouveau : `` sont examinées en M4 (D31). En M7, D51 ``
- `lexique.md`, l. 618.
  - ancien : `` | une chose est dite à une chose ; par un être nécessaire seul ; une chose contingente n'a rien reçu ; s'il en existe un, elle a reçu | ``
  - nouveau : `` | une chose dit à une chose ce en vue de quoi elle existe ; seul un être nécessaire le dit ; une chose contingente qui se propose un but n'a reçu cette parole d'aucun être nécessaire ; s'il en existe un, toutes celles qui se proposent un but l'ont reçue de lui | ``
- `lexique.md`, l. 616.
  - ancien : `` | une chose affirme, examine, est interrogée | ``
  - nouveau : `` | une chose affirme ; affirme et prend pour but d'examiner ; affirme, et on lui en demande la preuve ; les trois à la fois | ``
- `lexique.md`, l. 611.
  - ancien : `` | tout être nécessaire vise partout ; ce qu'il choisit, il le vise (partout ; dans `r`) | ``
  - nouveau : `` | tout être nécessaire vise partout ; ce qu'il choisit, il le vise (partout ; dans `r`) ; Chv n'est pas ChV (M4), qui dit ce qu'il choisit | ``

### G-21. Le lexique. Équivoques non signalées

Gravité : **mineure**. Aucune n'entre dans une route contrôlée : les symboles y sont distincts. « Tenir une thèse », « tenant » (registre, M7-9) contre « tenu » (D56). `Examine(x)` contre « prend pour but d'examiner » (Np_c, Exa_c). « Pont » : celui des prémisses de Np, celui de l'agir, celui du dû à l'interdit. L'entrée D56 du lexique distingue déjà D39 et D47.

- `lexique.md`, l. 266.
  - ancien : `` ni « tenir pour vrai » de D47 | ``
  - nouveau : `` ni « tenir pour vrai » de D47, ni « tenir une thèse » (en être le tenant) ; un « pont » s'y nomme toujours : de l'agir (`Vise` vers `Adopte`), ou des prémisses de Np (une preuve due, une chose à faire exister) | ``
- `lexique.md`, l. 267.
  - ancien : `` que examiner soit prendre un but n'est pas inscrit (M7-11) ``
  - nouveau : `` que examiner (`Examine`) soit prendre un but, comme le disent Np_c et Exa_c, n'est pas inscrit (M7-11) ``

### G-22. Chv : la phrase vient de la fiche du théiste, non de ses textes de M7

Gravité : **mineure**. `modules/m7/hypotheses.md`, l. 204, écrit « il écrit ». La phrase est à `population/ph-theiste.md`, l. 154, ligne M4 « D31, dessein », entrée au commit `30e6663` ; la fiche dit elle-même « aucun texte signé de lui ne l'écrit sous cette forme », et sa l. 227 « reste portée par la fiche, sans texte signé sous cette forme ». `certification-naturaliste.md`, C-1, demande la même chose. Contrainte 6.

- `modules/m7/hypotheses.md`, l. 204.
  - ancien : `` sans appui ; il écrit : « que Dieu choisisse ne dit pas en vue de quoi ». ``
  - nouveau : `` sans appui ; sa fiche porte depuis M4 (commit `30e6663`, ligne « D31, dessein »), sans texte signé sous cette forme : « que Dieu choisisse ne dit pas en vue de quoi ». ``

### G-23. La sœur de R-10 est entière pour le théiste

Gravité : **mineure**. Le naturaliste a raison (`certification-naturaliste.md`, l. 52). `detail.txt`, « POSITION theiste » : SR-10 seule. Lim_C1c et Sans_D suivent de sa position, les deux « si `¬G` » lui sont vraies par `G`. La sortie de mon recontrôle l'avait déjà (annexes, l. 30771) ; la liste que j'en ai tirée l'omet : erreur de report de ma part. De même, Lim_Af et Lim_Dit vers `G` sont entières pour le nécessitariste, et Lim_A vers `G` (G-9). Ôtée la thèse du membre sur `G`, aucune ne l'est : rien n'est gagné vers `G`. Les lignes de la colonne ont d'autres routes entières, listées dans la sortie ; aucun compte n'en est donné.

- `modules/m7/resultats.md`, l. 253.
  - ancien : `` théiste, T89 (a) pour D, A, V ; nécessitariste, T89 (a) pour D, A, Fo ; ``
  - nouveau : `` théiste, T89 (a) pour D, A, V, la sœur de R-10 ; nécessitariste, T89 (a) pour D, A, Fo, Lim_A, Lim_Af et Lim_Dit vers `G` ; ``
- `modules/m7/tour2/verificateur-recontrole.md`, l. 141.
  - ancien : `` Théiste : T89 (a) pour D, A, V. Nécessitariste : T89 (a) pour D, A, Fo. ``
  - nouveau : `` Théiste : T89 (a) pour D, A, V, et la sœur de la route R-10. Nécessitariste : T89 (a) pour D, A, Fo, et Lim_A, Lim_Af et Lim_Dit vers `G`. ``

### G-24. Les refus de quatre prémisses de routes n'ont pas de modèle écrit

Gravité : **mineure**. `modules/m7/hypotheses.md`, l. 303, ne donne pas de modèle pour le refus de celles de R-6, R-7, R-10 et R-17. Elles sont donc inscrites sans que leur refus soit montré possible. `refus.py` et `refus2.py`, code 0 : les quatre refus ont un modèle avec `G`.

- `modules/m7/hypotheses.md`, l. 303.
  - ancien : `` « ce qui a un but donné n'en prend aucun » (R-6) ; « une chose contingente n'a pas de but donné » (R-7, plus fort que Nob) ; ``
  - nouveau : `` « ce qui a un but donné n'en prend aucun » (R-6 ; nié par 𝔑, `Vise(g, c, c)`, `Adopte(c, c)`) ; « une chose contingente n'a pas de but donné » (R-7, plus fort que Nob ; nié par le modèle 1, où rien n'est contingent) ; ``
- `modules/m7/hypotheses.md`, l. 303.
  - ancien : `` (R-10) et « un être nécessaire choisit une chose dans `r` » (R-17, qui contient déjà `G`). ``
  - nouveau : `` (R-10) et « un être nécessaire choisit une chose dans `r` » (R-17, qui contient déjà `G`), niées toutes deux par le modèle 1, sans `Choisit`. ``

### G-25. Mentions périmées depuis 4d96817

Gravité : **mineure**. Le module dit encore que rien n'est au registre.

- `modules/m7/bilan.md`, l. 16.
  - ancien : `` Rien n'est au registre ni au lexique. ``
  - nouveau : `` L'inscription au registre et au lexique est provisoire (commit `4d96817`) : aucune hypothèse n'y est admise. ``
- `modules/m7/bilan.md`, l. 176.
  - ancien : `` Np n'est pas au registre ; ``
  - nouveau : `` Np est au registre depuis `4d96817`, sans être élue ; ``
- `modules/m7/index.md`, l. 16.
  - ancien : `` Rien n'est au registre. ``
  - nouveau : `` L'inscription au registre est provisoire (commit `4d96817`). ``
- `modules/m7/premisses.md`, l. 14.
  - ancien : `` sont propres à M7 et ne sont pas au registre. ``
  - nouveau : `` sont propres à M7, inscrites au registre à titre provisoire (commit `4d96817`). ``
- `modules/m7/premisses.md`, l. 36.
  - ancien : `` **absente du registre** ; ``
  - nouveau : `` absente du registre avant M7 ; ``
- `modules/m7/hypotheses.md`, l. 236.
  - ancien : `` **absente du registre à ce jour**. ``
  - nouveau : `` absente du registre avant M7. ``

## 7. Attentes démenties

- **B4, Reste_DP avec Has vers `G`** : attendue « sert » ; aucun modèle commun. Has ôte tout but donné, Reste_DP demande alors un être nécessaire qui vise, ce que Has exclut. Gardée dans `attentes.md`, affichée « attente démentie » par le script.
- **C2, Lim_A sans camp** : démentie, elle sert les deux (G-9).
- **C1, Lim_Dit et Lim_Af, les deux camps par la recherche** : démentie pour `¬G`, hors de la borne de trois énoncés ; la ligne écrite, elle, est confirmée.
- **C2, Nd vers `G` seul** : démentie par une première recherche, puis rétablie : la route vers `¬G` était un effet de la borne.
- Les autres attentes sont tenues, dont A1 à A5 (fautes du registre), B1 à B3, B5 et B6 (camps tus), E1 à E4 (positions).

## 8. NON CONTRÔLÉ

- L20 et L21 par script ; D55 et la lecture du tout ; la dérivation de Np_r depuis D15 et D16.
- Le texte de Np et de Np_c, et le pont qui les mène à leur forme encodée.
- Les chaînes infinies, les choix successifs, tout modèle au-delà de la borne.
- Les camps qui demandent plus de trois énoncés en plus ; « aucun camp trouvé » ne vaut que dans cette borne.
- La table des positions, lecture des fiches ; la colonne « sert » des décisions.
- Les coûts écrits aux refus, et les provenances au-delà des renvois lus.
- L'effet des corrections demandées ici : à recontrôler après report.
