---
title: "Question de Dieu : vérifications mécaniques"
type: reference
scope: perso
projet: []
domaine: [philosophie, logique]
tags: [question-de-dieu, matrices, verification]
status: draft
updated: 2026-12-24
---

# Vérifications mécaniques

Matrices citées dans [cadre](../socle/cadre/index.md) et [m0-resultats](../modules/m0/index.md). Une matrice attribue à chaque énoncé une valeur et dit quelles valeurs comptent pour « vrai » (valeurs désignées). Un principe y « vaut » s'il est désigné sous toute attribution ; une règle y « vaut » si, sous toute attribution où ses prémisses sont désignées, sa conclusion l'est. Tout ce qui se dérive de principes et de règles qui valent dans une matrice y vaut aussi : un principe qui y échoue ne se dérive donc pas d'eux. Le script énumère toutes les attributions (2 à 64 selon la matrice et le nombre de variables).

| Matrice | Valeurs (désignées en gras) | Non | Et / ou | Si... alors | Sert à |
|---|---|---|---|---|---|
| 0 | 0, **1** | 1 − a | min / max | max(1 − a, b) | B et S : tout le retenu vaut |
| 1 | 0, 1, **2** | 2 si a = 0, sinon 0 | min / max | 2 si a ≤ b, sinon b | T0 ; refus de A3 |
| 2 | 0, **1**, **2** | 2 − a | min / max | max(2 − a, b) | refus de A2 : un énoncé et sa négation tenus ensemble pour vrais n'entraînent pas tout ; la formule A2 y reste désignée |
| 3 | 0, 1, **2** | 0 si a = 2, sinon 2 | min / max | 2 si a ≤ b, sinon b | refus de A4 sans S |
| 4 | 0, 1, 2, **3** | 3 − a | et / ou bit à bit | (3 − a) ou b | refus de B |

La recherche finale balaie les 27 négations possibles sur trois valeurs, trois définitions de « si... alors » (à seuil, additive, maximale) et deux choix de valeurs désignées.

## Résultat de l'exécution (2026-11-01, `python3 -I`)

```text
== Matrice 0 : deux valeurs, connecteurs classiques (B et S)
  A1                       True
  A2                       True
  A3                       True
  A4                       True
  contraposition           True
  absurde negatif          True
  MP                       True
  MT                       True
  SD                       True
  elim conjonction         True
  enchainement             True
  double negation (DNE)    True
  explosion                True
  P ou non-P vrai, pas les deux True
== Matrice 1 : trois valeurs, negation forte (T0, refus de A3)
  A1                       True
  A2                       True
  A3                       False   (echec attendu)
  A4                       True
  contraposition           True
  absurde negatif          True
  MP                       True
  MT                       True
  SD                       True
  elim conjonction         True
  enchainement             True
  double negation (DNE)    False   (echec attendu)
  explosion                True
  P ou non-P vrai, pas les deux False   (echec attendu)
== Matrice 2 : trois valeurs F<B<V, B et V designees (refus de A2)
  A1                       True
  A2                       True
  A3                       True
  A4                       True
  contraposition           True
  absurde negatif          True
  MP                       False   (echec attendu)
  MT                       False   (echec attendu)
  SD                       False   (echec attendu)
  elim conjonction         True
  enchainement             False   (echec attendu)
  double negation (DNE)    True
  explosion                False   (echec attendu)
  P ou non-P vrai, pas les deux False   (echec attendu)
== Matrice 3 : trois valeurs, A3 vaut mais A4 echoue (refus de A4 sans S)
  A1                       True
  A2                       True
  A3                       True
  A4                       False   (echec attendu)
  contraposition           False   (echec attendu)
  absurde negatif          False   (echec attendu)
  MP                       True
  MT                       True
  SD                       True
  elim conjonction         True
  enchainement             True
  double negation (DNE)    True
  explosion                True
  P ou non-P vrai, pas les deux True
== Matrice 4 : quatre valeurs, algebre a quatre elements (refus de B)
  A1                       True
  A2                       True
  A3                       True
  A4                       True
  contraposition           True
  absurde negatif          True
  MP                       True
  MT                       True
  SD                       True
  elim conjonction         True
  enchainement             True
  double negation (DNE)    True
  explosion                True
  P ou non-P vrai, pas les deux False   (echec attendu)
== Matrice 4, temoin P = 1 : P vrai False ; non-P vrai False ; P ou non-P vrai True
== Recherche : cadres a trois valeurs respectant tout le retenu et refusant A4 : 0
```

## Script

```python
from itertools import product


def check(name, V, neg, con, dis, imp, des, expect_false=()):
    def valid(f, n):
        return all(des(f(*v)) for v in product(V, repeat=n))

    def rule(prem, concl, n):
        return all(des(concl(*v)) for v in product(V, repeat=n) if all(des(p(*v)) for p in prem))

    tests = {
        "A1": lambda: valid(lambda p: imp(p, p), 1),
        "A2": lambda: valid(lambda p: neg(con(p, neg(p))), 1),
        "A3": lambda: valid(lambda p: dis(p, neg(p)), 1),
        "A4": lambda: valid(lambda p: imp(p, neg(neg(p))), 1),
        "contraposition": lambda: valid(lambda p, q: imp(imp(p, q), imp(neg(q), neg(p))), 2),
        "absurde negatif": lambda: valid(lambda p, q: imp(imp(p, con(q, neg(q))), neg(p)), 2),
        "MP": lambda: rule([lambda p, q: imp(p, q), lambda p, q: p], lambda p, q: q, 2),
        "MT": lambda: rule([lambda p, q: imp(p, q), lambda p, q: neg(q)], lambda p, q: neg(p), 2),
        "SD": lambda: rule([lambda p, q: dis(p, q), lambda p, q: neg(p)], lambda p, q: q, 2),
        "elim conjonction": lambda: rule([lambda p, q: con(p, q)], lambda p, q: p, 2),
        "enchainement": lambda: rule([lambda p, q, r: imp(p, q), lambda p, q, r: imp(q, r)], lambda p, q, r: imp(p, r), 3),
        "double negation (DNE)": lambda: rule([lambda p: neg(neg(p))], lambda p: p, 1),
        "explosion": lambda: rule([lambda p, q: con(p, neg(p))], lambda p, q: q, 2),
        "P ou non-P vrai, pas les deux": lambda: all((des(p) or des(neg(p))) and not (des(p) and des(neg(p))) for p in V),
    }
    print(f"== {name}")
    for k, t in tests.items():
        r = t()
        print(f"  {k:24} {r}{'   (echec attendu)' if k in expect_false else ''}")


check("Matrice 0 : deux valeurs, connecteurs classiques (B et S)",
      [0, 1], lambda a: 1 - a, min, max,
      lambda a, b: max(1 - a, b), lambda a: a == 1,
      expect_false=())

check("Matrice 1 : trois valeurs, negation forte (T0, refus de A3)",
      [0, 1, 2], lambda a: 2 if a == 0 else 0, min, max,
      lambda a, b: 2 if a <= b else b, lambda a: a == 2,
      expect_false=("A3", "double negation (DNE)", "P ou non-P vrai, pas les deux"))

check("Matrice 2 : trois valeurs F<B<V, B et V designees (refus de A2)",
      [0, 1, 2], lambda a: 2 - a, min, max,
      lambda a, b: max(2 - a, b), lambda a: a >= 1,
      expect_false=("explosion", "MP", "MT", "SD", "enchainement", "P ou non-P vrai, pas les deux"))

check("Matrice 3 : trois valeurs, A3 vaut mais A4 echoue (refus de A4 sans S)",
      [0, 1, 2], lambda a: 0 if a == 2 else 2, min, max,
      lambda a, b: 2 if a <= b else b, lambda a: a == 2,
      expect_false=("A4", "contraposition", "absurde negatif"))

check("Matrice 4 : quatre valeurs, algebre a quatre elements (refus de B)",
      [0, 1, 2, 3], lambda a: 3 - a, lambda a, b: a & b, lambda a, b: a | b,
      lambda a, b: (3 - a) | b, lambda a: a == 3,
      expect_false=("P ou non-P vrai, pas les deux",))

print("== Matrice 4, temoin P = 1 : P vrai", 1 == 3, "; non-P vrai", (3 - 1) == 3, "; P ou non-P vrai", (1 | 2) == 3)

V = [0, 1, 2]
imps = {"seuil": lambda a, b: 2 if a <= b else b,
        "additive": lambda a, b: min(2, 2 - a + b),
        "maximale": lambda a, b: max(2 - a, b)}
found = 0
for n in product(V, repeat=3):
    neg = lambda a, n=n: n[a]
    for imp in imps.values():
        for D in ({2}, {1, 2}):
            des = lambda a, D=D: a in D
            ok = all([
                all(des(imp(p, p)) for p in V),
                all(des(neg(min(p, neg(p)))) for p in V),
                all(des(max(p, neg(p))) for p in V),
                all(des(imp(imp(p, q), imp(neg(q), neg(p)))) for p, q in product(V, V)),
                all(des(imp(imp(p, min(q, neg(q))), neg(p))) for p, q in product(V, V)),
                all(des(q) for p, q in product(V, V) if des(imp(p, q)) and des(p)),
                all(des(neg(p)) for p, q in product(V, V) if des(imp(p, q)) and des(neg(q))),
                all(des(q) for p, q in product(V, V) if des(max(p, q)) and des(neg(p))),
                all(des(imp(p, r)) for p, q, r in product(V, V, V) if des(imp(p, q)) and des(imp(q, r))),
            ])
            if ok and not all(des(imp(p, neg(neg(p)))) for p in V):
                found += 1
print("== Recherche : cadres a trois valeurs respectant tout le retenu et refusant A4 :", found)
```

## Énumération des calculs de « si... alors » à deux valeurs

Les 16 façons de calculer « si P alors Q » à partir des valeurs de P et Q, testées contre A1, A4, la contraposition, l'absurde négatif, le modus ponens, le modus tollens et l'enchaînement. Deux passent : celle de S `(1, 1, 0, 1)` et celle où « si P alors Q » est vrai exactement quand P et Q ont la même valeur `(1, 0, 0, 1)`. Exécuté le 2026-11-01 (`python3 -I`).

```text
si P alors Q, valeurs pour (P,Q) = (0,0) (0,1) (1,0) (1,1) : (1, 0, 0, 1)
si P alors Q, valeurs pour (P,Q) = (0,0) (0,1) (1,0) (1,1) : (1, 1, 0, 1)
```

```python
from itertools import product
V = [0, 1]
neg = lambda a: 1 - a
for bits in product(V, repeat=4):
    f = {(0, 0): bits[0], (0, 1): bits[1], (1, 0): bits[2], (1, 1): bits[3]}
    imp = lambda a, b: f[(a, b)]
    d = lambda a: a == 1
    ok = all([
        all(d(imp(p, p)) for p in V),
        all(d(imp(p, neg(neg(p)))) for p in V),
        all(d(imp(imp(p, q), imp(neg(q), neg(p)))) for p, q in product(V, V)),
        all(d(imp(imp(p, min(q, neg(q))), neg(p))) for p, q in product(V, V)),
        all(d(q) for p, q in product(V, V) if d(imp(p, q)) and d(p)),
        all(d(neg(p)) for p, q in product(V, V) if d(imp(p, q)) and d(neg(q))),
        all(d(imp(p, r)) for p, q, r in product(V, V, V) if d(imp(p, q)) and d(imp(q, r))),
    ])
    if ok:
        print("si P alors Q, valeurs pour (P,Q) = (0,0) (0,1) (1,0) (1,1) :", bits)
```

## Modèles à situations : P1, T3e, T7, T10

Le script énumère tous les modèles, toutes situations possibles l'une depuis l'autre, de 1 à 3 situations avec 2 objets, et de 2 situations avec 3 objets : pour chaque situation, un domaine (un sous-ensemble des objets, vide compris) et une relation de dépendance entre objets distincts. Un objet est nécessaire s'il appartient à tous les domaines et ne dépend de rien dans aucune situation (D2, D19, D20). `G` est évalué dans chaque situation. Il compte les modèles où échouent P1 (L3), T3e, T7 (`◇G ∧ ◇¬G` jamais vrai) et T10 (un domaine vide exclut `◇G`), puis évalue le modèle B sous la lecture de D2 que le cadre écarte (ne dépendre de rien dans la seule situation considérée). Exécuté le 2026-11-03 (`python3 -I`) : aucun échec sur 266 512 modèles ; dans le modèle B, sous cette lecture, P1 est fausse. L'énumération comprend des modèles à cycle de dépendance, qu'Acyc écarte depuis le 2026-12-23 : l'absence d'échec sur tous vaut pour ceux qui restent ; leur nombre n'est pas recompté.

```text
1 2 (16, {'P1': 0, 'T3e': 0, 'T7': 0, 'T10': 0})
2 2 (256, {'P1': 0, 'T3e': 0, 'T7': 0, 'T10': 0})
3 2 (4096, {'P1': 0, 'T3e': 0, 'T7': 0, 'T10': 0})
2 3 (262144, {'P1': 0, 'T3e': 0, 'T7': 0, 'T10': 0})
modele B lecture locale G par situation [True, False] P1 fausse
```

```python
from itertools import product
def run(nS, nO):
    objs=range(nO); pairs=[(x,y) for x in objs for y in objs if x!=y]
    n=0; bad={"P1":0,"T3e":0,"T7":0,"T10":0}
    for doms in product(range(2**nO), repeat=nS):
        for deps in product(range(2**len(pairs)), repeat=nS):
            n+=1
            dom=[{o for o in objs if d>>o&1} for d in doms]
            dep=[{pairs[i] for i in range(len(pairs)) if m>>i&1} for m in deps]
            nec=[x for x in objs if all(x in d for d in dom) and not any(p[0]==x for s in dep for p in s)]
            G=[any(x in dom[s] for x in nec) for s in range(nS)]
            boxG=all(G); dG=any(G); dnG=not all(G)
            if not all((not G[s]) or boxG for s in range(nS)): bad["P1"]+=1
            if not (boxG or not dG): bad["T3e"]+=1
            if dG and dnG: bad["T7"]+=1
            if any(not d for d in dom) and dG: bad["T10"]+=1
    return n,bad
for nS,nO in [(1,2),(2,2),(3,2),(2,3)]:
    print(nS,nO,run(nS,nO))
# modele B, lecture locale de D2
dom=[{0},{0,1}]; dep=[set(),{(0,1)}]
Gloc=[any(x in dom[s] and all(x in d for d in dom) and not any(p[0]==x for p in dep[s]) for x in (0,1)) for s in range(2)]
print("modele B lecture locale G par situation", Gloc, "P1 vraie" if all((not g) or all(Gloc) for g in Gloc) else "P1 fausse")
```

Une énumération bornée ne démontre pas un résultat : elle cherche un contre-modèle parmi les petits modèles. Les démonstrations sont dans [m0-resultats](../modules/m0/index.md).

## M1 : bases d'existence, raisons, observations

Contrôles mécaniques cités dans [m1-resultats](../modules/m1/resultats.md), exécutés le 2026-11-07 avec `python3 -I`, chaque script dans son dossier ; ceux du vérificateur lisent `check_m1.py` ou `check_t16_bases.py`, passés en argument ou placés à côté d'eux. Un contrôle borné ne démontre rien : il cherche un contre-exemple parmi les petits modèles. Les démonstrations sont dans les notes de M1.

**Sous Acyc** (décision 8, provisoire (2026-12-23), à ratifier : [décisions provisoires](../methode/decisions-provisoires.md)) : les modèles à cycle des scripts de M1 ne sont plus des modèles du socle, à savoir le témoin « Pr et Pc, sans (b) » de T19 (b), la construction (iv) de T17, le modèle `cyc` de T18 (c) et le modèle `big` de T18 (d). Les contrôles ont été **refaits sous Acyc le 2026-12-23** : `check_m1_acyc.py`, `count_premises_acyc.py` et `check_t16_acyc.py`, en fin de section. Aucun contre-exemple. Les sorties rapportées sous chaque script d'origine restent celles des exécutions d'origine, sans Acyc. Deviennent non contrôlables sur des modèles finis : T19 (a), dont l'antécédent (Pr, Pc, E1) n'y est jamais rempli, et la négation de (b), qu'aucun modèle fini n'exhibe ; les témoins de T19 (b) et de T17 (iv) sont infinis, et seules leurs troncatures sont contrôlées. L'exécution d'origine garde un usage pour T19 (a) : elle a contrôlé l'énoncé, (b) fausse comprise, sur les modèles à cycle, qui vérifient FE et l'irréflexivité sans être des modèles du socle amendé. Acyc étant depuis hors du socle jusqu'à ratification, ce paragraphe et les trois scripts qu'il cite se lisent « si Acyc est admis au socle » ; T18 est recontrôlé dans ses deux états en fin de section M2, [Après le changement de statut d'Acyc](#après-le-changement-de-statut-dacyc-2026-12-23).

### `check_m1.py` : modèles écrits et contrôles bornés (formalisateur)

Vérifie que chaque modèle écrit dans [m1-resultats](../modules/m1/resultats.md) (T14, T15, T17 et T18 sur un exemple fini, T19 (b) et (c), la remarque sur (b_s), T20 sous « toutes retenues ») est un modèle du socle et donne aux énoncés les valeurs annoncées. Sur tous les modèles finis du socle d'au plus trois objets et trois situations, il cherche un contre-exemple à T16 (découpage par classe, la raison d'exister étant codée comme une cause ou une raison de soi retenue), à « Pr entraîne ¬G » sous « retenues pour les seuls contingents » et « aucune retenue », à T19 (a), à l'incompatibilité de Pr, (b_s) et `∃x (x = x)` sous « aucune retenue », à L7 sous ses deux valeurs et à la première ligne de T20, et vérifie l'existence de témoins pour T20 sous « toutes retenues ».

Bornes : 1 969 708 modèles (tailles (1, 1) à (3, 3), objets × situations) ; environ huit minutes.

Code de sortie : 0.

Ne couvre pas : les modèles infinis (construction de T18 (b)) ; les noms et les chaînes d'identités ; les universels ; la généralité en `Ω` ; le calcul de la raison d'exister à partir de D18 (voir `check_t16_bases.py`).

Résultat (`python3 -I check_m1.py`) :

```text
models enumerated: 1969708
failures: 0
exit=0
```

```python
"""Mechanical checks for the M1 draft (Question de Dieu).

Finite models of the socle: situations, designated situation 0, objects,
domains D[s], cause relation C[s] (pairs (cause, effect)), with FE (effect in
D[s]) and irreflexivity. Dependence in s (D19 under FE, T12 (e)): x depends on
y in s iff (y, x) in C[s]. Names are only used in the named counter-models.

Part 1 checks the counter-models written in the notes.
Part 2 runs bounded exhaustive checks (all models up to 3 objects and
3 situations).
Exit code 0 iff every check passes.
"""

import itertools
import sys

VALUES = ("toutes", "inev", "cont", "aucune")
FAILURES = []


def check(label, condition):
    if not condition:
        FAILURES.append(label)
        print("FAIL", label)


class Model:
    def __init__(self, objects, domains, causes, names=None):
        self.objects = tuple(objects)
        self.S = range(len(domains))
        self.D = [frozenset(d) for d in domains]
        self.C = [frozenset(c) for c in causes]
        self.names = names or {}

    def is_socle_model(self):
        for s in self.S:
            for (y, x) in self.C[s]:
                if x not in self.D[s] or y == x:
                    return False
        return True

    def inev(self, o):
        return all(o in self.D[s] for s in self.S)

    def causes_of(self, x, s):
        return {y for (y, z) in self.C[s] if z == x}

    def nec(self, o):
        return self.inev(o) and all(not self.causes_of(o, s) for s in self.S)

    def G(self):
        return any(self.nec(o) for o in self.objects)

    def self_reason(self, x, value):
        if value == "toutes":
            return True
        if value == "inev":
            return self.inev(x)
        if value == "cont":
            return not self.inev(x)
        return False

    def reason(self, x, s, value):
        return bool(self.causes_of(x, s)) or self.self_reason(x, value)

    def Pr(self, value, only=None):
        sits = self.S if only is None else [only]
        return all(self.reason(x, s, value) for s in sits for x in self.D[s])

    def Prc(self, value, only=None):
        sits = self.S if only is None else [only]
        return all(self.reason(x, s, value)
                   for s in sits for x in self.D[s] if not self.inev(x))

    def Pc(self, only=None):
        sits = self.S if only is None else [only]
        return all(y in self.D[s] for s in sits for (y, _x) in self.C[s])

    def _acyclic(self, nodes, edges):
        graph = {n: set() for n in nodes}
        for (a, b) in edges:
            graph[a].add(b)
        state = {}

        def visit(n):
            state[n] = 1
            for m in graph[n]:
                if state.get(m) == 1:
                    return False
                if m not in state and not visit(m):
                    return False
            state[n] = 2
            return True

        return all(visit(n) for n in nodes if n not in state)

    def b(self, only=None):
        sits = self.S if only is None else [only]
        for s in sits:
            edges = [(x, y) for (y, x) in self.C[s]]
            if not self._acyclic(self.objects, edges):
                return False
        return True

    def b_s(self, only=None):
        sits = self.S if only is None else [only]
        for s in sits:
            dom = self.D[s]
            edges = [(x, y) for (y, x) in self.C[s] if x in dom and y in dom]
            if not self._acyclic(dom, edges):
                return False
            for v in dom:
                out = self.causes_of(v, s)
                if out and not (out & dom):
                    return False
        return True

    def Pn_i(self):
        existing = {o for s in self.S for o in self.D[s]}
        for x in self.objects:
            if not self.inev(x):
                continue
            for y in existing:
                deps = [(y, x) in self.C[s] for s in self.S]
                if any(deps) and not all(deps):
                    return False
        return True

    def E1(self):
        return bool(self.D[0])

    def E(self, name, s):
        return self.names[name] in self.D[s]

    def box_E(self, name):
        return all(self.E(name, s) for s in self.S)

    def dia_E(self, name):
        return any(self.E(name, s) for s in self.S)

    def dia_not_E(self, name):
        return any(not self.E(name, s) for s in self.S)

    def box_not_E(self, name):
        return all(not self.E(name, s) for s in self.S)

    def cause_named(self, u, t, s):
        return (self.names[u], self.names[t]) in self.C[s]


# Part 1. Named counter-models of the notes.

model1 = Model(["a"], [{"a"}], [set()])
model2 = Model(["a"], [{"a"}, set()], [set(), set()])
for m in (model1, model2):
    check("T6 models are socle models", m.is_socle_model())
check("model 1 of T6: G", model1.G())
check("model 2 of T6: not G", not model2.G())
for v in VALUES:
    check(f"contrainte 9, value {v}: model 1 keeps socle and E1 with G",
          model1.E1() and model1.G())
    check(f"contrainte 9, value {v}: model 2 keeps socle and E1 with not G",
          model2.E1() and not model2.G())

# T14 (Circ): E(x) with the chain does not entail Cause(u, t) nor box E(t).
m14 = Model(["a", "b"], [{"a"}, set()], [set(), set()],
            names={"x": "a", "t": "a", "u": "b"})
check("T14 model is a socle model", m14.is_socle_model())
check("T14: E(x) true in s1", m14.E("x", 0))
check("T14 (b): Cause(u, t) false in s1", not m14.cause_named("u", "t", 0))
check("T14 (c): box E(t) false", not m14.box_E("t"))

# T15: diamond forms do not give E(x).
m15a = Model(["a"], [set(), {"a"}], [set(), set()], names={"x": "a", "t": "a"})
check("T15 model a is a socle model", m15a.is_socle_model())
check("T15 (b): dia E(t) true, E(x) false in s1",
      m15a.dia_E("t") and not m15a.E("x", 0))
check("T15 (b): dia not E(t) true, E(x) false in s1",
      m15a.dia_not_E("t") and not m15a.E("x", 0))
m15b = Model(["a"], [set()], [set()], names={"x": "a", "t": "a"})
check("T15 (b): box not E(t) true, E(x) false",
      m15b.box_not_E("t") and not m15b.E("x", 0))

# T19 (b): pairwise witnesses under "aucune retenue".
w_pr_pc = Model(["a", "b"], [{"a", "b"}], [{("a", "b"), ("b", "a")}])
check("T19 (b) Pr Pc E1 not (b)",
      w_pr_pc.is_socle_model() and w_pr_pc.Pr("aucune") and w_pr_pc.Pc()
      and w_pr_pc.E1() and not w_pr_pc.b())
w_pr_b = Model(["x", "a"], [{"x"}], [{("a", "x")}])
check("T19 (b) Pr (b) E1 not Pc",
      w_pr_b.is_socle_model() and w_pr_b.Pr("aucune") and w_pr_b.b()
      and w_pr_b.E1() and not w_pr_b.Pc())
check("T19 (b) remark: same model makes (b_s) false", not w_pr_b.b_s())
check("T19 (b) Pc (b) E1 not Pr",
      model2.Pc() and model2.b() and model2.E1() and not model2.Pr("aucune"))
for v, m in (("toutes", model1), ("inev", model1), ("cont", model2)):
    check(f"T19 (c) value {v}: Pr Pc (b) E1 together",
          m.Pr(v) and m.Pc() and m.b() and m.E1())

# T20, value toutes: package with G and with not G.
for m, g in ((model1, True), (model2, False)):
    check(f"T20 toutes: package true, G={g}",
          m.Pr("toutes") and m.Pc() and m.b() and m.Pn_i() and m.E1()
          and m.G() == g)

# T17: constructions A and B applied to an example.
base = Model(["a", "b"], [{"a", "b"}], [{("a", "b")}])
omega = lambda m: (("a", "b") in m.C[0] and "a" in m.D[0] and "b" in m.D[0]
                   and ("b", "a") not in m.C[0])
check("T17 example: Omega true", omega(base))
a_cont = Model(["a", "b", "v"], [{"a", "b", "v"}, set()], [{("a", "b")}, set()])
check("T17 A (contingent v without cause): Omega kept, Pr_c false",
      a_cont.is_socle_model() and omega(a_cont) and a_cont.E1()
      and not a_cont.Prc("inev") and not a_cont.Prc("aucune")
      and not a_cont.Pr("inev") and not a_cont.Pr("aucune"))
a_inev = Model(["a", "b", "v"], [{"a", "b", "v"}], [{("a", "b")}])
check("T17 A (inevitable v without cause): Omega kept, Pr false under cont",
      a_inev.is_socle_model() and omega(a_inev) and not a_inev.Pr("cont"))
b_all = Model(["a", "b", "w"], [{"a", "b"}],
              [{("a", "b"), ("w", "a"), ("w", "b")}])
check("T17 B (absent w causes everything): Omega kept, Pr and Pr_c true",
      b_all.is_socle_model() and omega(b_all)
      and all(b_all.Pr(v) and b_all.Prc(v) for v in VALUES))
b_pc = Model(["a", "b", "w1", "w2"], [{"a", "b", "w1", "w2"}],
             [{("a", "b"), ("w1", "w2"), ("w2", "w1"), ("w1", "a"), ("w1", "b")}])
check("T17 B' (with Pc): Omega kept, Pr, Pr_c and Pc true",
      b_pc.is_socle_model() and omega(b_pc) and b_pc.Pc()
      and all(b_pc.Pr(v) and b_pc.Prc(v) for v in VALUES))

# T18 (c) and (d).
cyc = Model(["a", "b"], [{"a", "b"}], [{("a", "b"), ("b", "a")}])
check("T18 (c): observed cycle makes (b) false", not cyc.b())
big = Model(["a", "b", "c"], [{"a", "b", "c"}, {"a"}],
            [{("a", "b"), ("c", "a"), ("b", "c")}, set()])
cut = Model(["a", "b", "c"], [{"a", "b", "c"}, {"a"}],
            [{("a", "b")}, set()])
check("T18 (d): acyclic observed causes, model cut to them makes (b) true",
      big.is_socle_model() and cut.is_socle_model() and not big.b() and cut.b())

# Part 2. Bounded exhaustive checks.


def all_models(n_obj, n_sit):
    objs = list(range(n_obj))
    subsets = [frozenset(c) for r in range(n_obj + 1)
               for c in itertools.combinations(objs, r)]
    for doms in itertools.product(subsets, repeat=n_sit):
        per_sit = []
        for d in doms:
            pairs = [(y, x) for x in d for y in objs if y != x]
            rels = [frozenset(c) for r in range(len(pairs) + 1)
                    for c in itertools.combinations(pairs, r)]
            per_sit.append(rels)
        for causes in itertools.product(*per_sit):
            yield Model(objs, doms, causes)


counts = {"models": 0}
witness = {v: {"G": False, "notG": False} for v in VALUES}
for n_obj, n_sit in ((1, 1), (2, 1), (3, 1), (1, 2), (2, 2), (3, 2), (1, 3), (2, 3), (3, 3)):
    for m in all_models(n_obj, n_sit):
        counts["models"] += 1
        e1 = m.E1()
        pc, bb, pni = m.Pc(), m.b(), m.Pn_i()
        for s in m.S:
            for x in m.D[s]:
                caused = bool(m.causes_of(x, s))
                for v in VALUES:
                    r = m.reason(x, s, v)
                    if m.nec(x):
                        check(f"T16 (a) {v}", r == (v in ("toutes", "inev")))
                    elif not m.inev(x):
                        if v in ("toutes", "cont"):
                            check(f"T16 (b) {v}", r)
                        else:
                            check(f"T16 (b) {v}", r == caused)
                    else:
                        if v in ("toutes", "inev"):
                            check(f"T16 (c) {v}", r)
                        else:
                            check(f"T16 (c) {v}", r == caused)
        for v in ("cont", "aucune"):
            if m.Pr(v):
                check(f"Pr entails not G under {v}", not m.G())
        if e1 and m.Pr("aucune") and pc:
            check("T19 (a): Pr Pc E1 under aucune make (b) false", not bb)
        if e1 and m.Pr("aucune"):
            check("remark: Pr (b_s) E1 incompatible under aucune", not m.b_s())
        if e1 and m.Prc("inev", only=0) and m.Pc(only=0) and m.b(only=0):
            check("L7 under inev: an inevitable exists",
                  any(m.inev(o) for o in m.D[0]))
        if e1 and m.Prc("aucune", only=0) and m.Pc(only=0) and m.b(only=0):
            check("L7 under aucune: an inevitable exists",
                  any(m.inev(o) for o in m.D[0]))
        if e1 and m.Pr("inev") and pc and bb and pni:
            check("T20 inev: package entails G", m.G())
        if e1 and m.Pr("toutes") and pc and bb and pni:
            witness["toutes"]["G" if m.G() else "notG"] = True

check("T20 toutes: bounded witnesses with G and with not G",
      witness["toutes"]["G"] and witness["toutes"]["notG"])

print(f"models enumerated: {counts['models']}")
print(f"failures: {len(set(FAILURES))}")
sys.exit(1 if FAILURES else 0)
```

### `count_premises_strict.py` : les contrôles conditionnels ne sont pas vides (vérificateur)

Compte, sur les mêmes tailles que `check_m1.py`, les modèles qui vérifient l'antécédent de chaque contrôle conditionnel, et les trois classes de T16 ; sort en 1 si un effectif est nul. Il remplace un script de comptage antérieur, qui n'en testait aucun.

Bornes : mêmes tailles que `check_m1.py`, dont (1, 3) et (3, 3) ; environ quarante secondes.

Code de sortie : 0 ; aucun effectif nul.

Ne couvre pas : ce qu'il compte n'est pas une preuve des contrôles eux-mêmes ; mêmes limites que `check_m1.py`.

Résultat (`python3 -I count_premises_strict.py check_m1.py`) :

```text
{'T16a_nec': 144660, 'T16b_cont': 5079203, 'T16c_inevdep': 8917098, 'PrG_cont': 687819, 'PrG_aucune': 262206, 'T19a': 29797, 'remark_bs': 262206, 'L7_inev': 324553, 'L7_aucune': 324553, 'T20_inev': 1183, 'T20_toutes_G': 4361, 'T20_toutes_notG': 5506}
empty antecedents: []
```

```python
"""Non-vacuity of every conditional check of check_m1.py, on the same sizes.

Reuses the Model class and generator of check_m1.py (path given as argv[1])
without running its checks. Exit 1 if any antecedent count is zero.
"""
import sys

src = open(sys.argv[1]).read()
ns = {}
exec(compile(src.split("# Part 1.")[0], "model", "exec"), ns)
exec(compile(src.split("# Part 2. Bounded exhaustive checks.")[1].split("counts = ")[0], "gen", "exec"), ns)
all_models = ns["all_models"]
SIZES = ((1, 1), (2, 1), (3, 1), (1, 2), (2, 2), (3, 2), (1, 3), (2, 3), (3, 3))
c = {k: 0 for k in ("T16a_nec", "T16b_cont", "T16c_inevdep", "PrG_cont", "PrG_aucune",
                    "T19a", "remark_bs", "L7_inev", "L7_aucune", "T20_inev",
                    "T20_toutes_G", "T20_toutes_notG")}
for n_obj, n_sit in SIZES:
    for m in all_models(n_obj, n_sit):
        for s in m.S:
            for x in m.D[s]:
                if m.nec(x):
                    c["T16a_nec"] += 1
                elif not m.inev(x):
                    c["T16b_cont"] += 1
                else:
                    c["T16c_inevdep"] += 1
        e1 = m.E1()
        if m.Pr("cont"):
            c["PrG_cont"] += 1
        if m.Pr("aucune") and m.D[0]:
            c["PrG_aucune"] += 1
        if e1 and m.Pr("aucune") and m.Pc():
            c["T19a"] += 1
        if e1 and m.Pr("aucune"):
            c["remark_bs"] += 1
        if e1 and m.Prc("inev", only=0) and m.Pc(only=0) and m.b(only=0):
            c["L7_inev"] += 1
        if e1 and m.Prc("aucune", only=0) and m.Pc(only=0) and m.b(only=0):
            c["L7_aucune"] += 1
        pkg = m.Pc() and m.b() and m.Pn_i() and e1
        if pkg and m.Pr("inev"):
            c["T20_inev"] += 1
        if pkg and m.Pr("toutes"):
            c["T20_toutes_G" if m.G() else "T20_toutes_notG"] += 1
print(c)
empty = [k for k, v in c.items() if v == 0]
print("empty antecedents:", empty)
sys.exit(1 if empty else 0)
```

### `check_t16_bases.py` : T12, T13, T14, T16 et Circ′ calculés à partir de D18 (vérificateur)

Ne code pas la raison d'exister : il la calcule. Sur 14 parties possibles d'une base pour les noms `x`, `t`, `u` (`E(t)`, `E(u)`, les six `Cause(a, b)`, les trois identités, `□E(x)`, `□E(t)`, `□E(u)`), il décide « M entraîne `E(x)` » par recherche exhaustive de contre-modèles du socle, garde les bases minimales, applique la clause d'identité (lecture étroite, parties `□` opaques) et les parties admises de chaque valeur, écriture modale distinguée, puis compare le résultat à la table de T16 sur 54 modèles d'essai. Il contrôle aussi T12 et T13 (ii) (une seule partie non identitaire par base minimale), T14, Circ′ et la faille de la clôture de Circ sur `{□E(x)}`. Preuve par retrait faite par le vérificateur : retirer l'écriture modale de la valeur attendue fait échouer 2 comparaisons ; admettre `□E` sous toute valeur en fait échouer 4.

Bornes : contre-modèles bornés à 3 objets et 2 situations, noms rigides ; 19 bases minimales ; 54 modèles d'essai (9 où la chose est nécessaire, 18 contingente, 27 inévitable dépendante).

Code de sortie : 0.

Ne couvre pas : ces 14 parties seulement, sans négation ni universel ; un seul nom de plus pour l'objet de `x` ; contre-modèles bornés.

Résultat (`python3 -I check_t16_bases.py`) :

```text
closed Circ leaves {box E(x)} outside the circle: True
minimal bases in pool: 19 test models per class: {'nec': 9, 'cont': 18, 'inevdep': 27}
failures: 0
```

```python
"""Non-tautological check of T16 (and T12, T13, T14, Circ', closure of Circ).

Reasons are not coded as "a cause or a retained self-reason". They are
computed from D18: enumerate every subset M of a finite pool of base parts,
decide "M entails E(x)" by exhaustive countermodel search over bounded models
of the socle (3 objects, 2 situations), take minimal bases, apply the identity
clause (entailment by identity alone, with box parts opaque) and the admitted
parts of each parameter value, then compare with the T16 table on test models.
Exit 0 iff every comparison and every stated verdict holds.
"""
import itertools
import sys

NAMES = ("x", "t", "u")
PARTS = []
for n in ("t", "u"):
    PARTS.append(("E", n))
for a in NAMES:
    for b in NAMES:
        if a != b:
            PARTS.append(("C", a, b))
for a, b in (("t", "x"), ("u", "x"), ("t", "u")):
    PARTS.append(("I", a, b))
for n in NAMES:
    PARTS.append(("B", n))
EX = len(PARTS)
NBITS = EX + 1
BMASK = sum(1 << i for i, p in enumerate(PARTS) if p[0] == "B")
IDX = {p: i for i, p in enumerate(PARTS)}
FAIL = []


def check(label, cond):
    if not cond:
        FAIL.append(label)
        print("FAIL", label)


def valuation(dom, cause0, nm):
    """dom: list of domains per situation (0 designated); cause0: pairs at s0."""
    m = 0
    for i, p in enumerate(PARTS):
        if p[0] == "E":
            v = nm[p[1]] in dom[0]
        elif p[0] == "C":
            v = (nm[p[1]], nm[p[2]]) in cause0
        elif p[0] == "I":
            v = nm[p[1]] == nm[p[2]]
        else:
            v = all(nm[p[1]] in d for d in dom)
        if v:
            m |= 1 << i
    if nm["x"] in dom[0]:
        m |= 1 << EX
    return m


def models(fe, irreflexive):
    objs = range(3)
    subsets = [frozenset(c) for r in range(4) for c in itertools.combinations(objs, r)]
    for d0 in subsets:
        for d1 in subsets:
            if fe:
                pairs = [(a, b) for b in d0 for a in objs if (a != b or not irreflexive)]
            else:
                pairs = [(a, b) for a in objs for b in objs if (a != b or not irreflexive)]
            for r in range(len(pairs) + 1):
                for c in itertools.combinations(pairs, r):
                    for assign in itertools.product(objs, repeat=3):
                        yield [d0, d1], frozenset(c), dict(zip(NAMES, assign))


def masks(fe, irreflexive, opaque_box=False):
    out = set()
    for dom, c, nm in models(fe, irreflexive):
        m = valuation(dom, c, nm)
        if opaque_box:
            m |= BMASK
        out.add(m)
    return out


def entail_table(ms, target_bit):
    """ent[Q] True iff premises Q (bitmask over NBITS) entail the target bit."""
    size = 1 << NBITS
    counter = bytearray(size)
    for m in ms:
        if not (m >> target_bit) & 1:
            counter[m] = 1
    for b in range(NBITS):
        bit = 1 << b
        for q in range(size):
            if not q & bit and counter[q | bit]:
                counter[q] = 1
    return [not counter[q] for q in range(size)]


socle = masks(fe=True, irreflexive=True)
anymodel = masks(fe=False, irreflexive=False)
identity_only = masks(fe=False, irreflexive=False, opaque_box=True)

ENT = entail_table(socle, EX)
ENT_ALL = entail_table(anymodel, EX)
ENT_ID = entail_table(identity_only, EX)
ENT_PART = {i: entail_table(socle, i) for i in range(EX)}
ENT_PART_NOFE = {i: entail_table(anymodel, i) for i in range(EX)}

FULL = (1 << EX) - 1


def minimal(M):
    if not ENT[M]:
        return False
    for i in range(EX):
        if M >> i & 1 and ENT[M & ~(1 << i)]:
            return False
    return True


MINIMAL = [M for M in range(1 << EX) if minimal(M)]
IDS = sum(1 << i for i, p in enumerate(PARTS) if p[0] == "I")


def circ(M):
    prem = (M & IDS) | (1 << EX)
    return all(ENT_PART[i][prem] for i in range(EX) if M >> i & 1)


def circ_prime(M):
    return ENT_ALL[M]


def circ_closed(M):
    """Closure by consequence without FE: M entails a base that Circ calls circular."""
    for N in MINIMAL:
        if circ(N) and all(ENT_PART_NOFE[i][M] for i in range(EX) if N >> i & 1):
            return True
    return False


def form(M):
    kinds = sorted({PARTS[i][0] for i in range(EX) if M >> i & 1})
    return "".join(kinds)


# T12 / T13 (ii): minimal bases are E+chain, C+chain, B+chain.
for M in MINIMAL:
    nonid = [PARTS[i] for i in range(EX) if M >> i & 1 and PARTS[i][0] != "I"]
    check(f"T12/T13 (ii): one non-identity part in minimal base {form(M)}", len(nonid) == 1)
# T14 and Circ' verdicts by form.
for M in MINIMAL:
    k = [PARTS[i][0] for i in range(EX) if M >> i & 1 and PARTS[i][0] != "I"][0]
    check(f"T14: Circ on form {k}", circ(M) == (k == "E"))
    check(f"Circ': on form {k}", circ_prime(M) == (k in ("E", "B")))
    check(f"identity clause (reading a): blocks only form {k}", ENT_ID[M] == (k == "E"))
# Closure gap: {box E(x)} (empty chain) is not circular under Circ closed by consequence.
bx = 1 << IDX[("B", "x")]
check("{box E(x)} is a minimal base", bx in MINIMAL)
gap = not circ_closed(bx)
btx = (1 << IDX[("B", "t")]) | (1 << IDX[("I", "t", "x")])
check("{box E(t), t = x} is circular under closed Circ", circ_closed(btx))
print("closed Circ leaves {box E(x)} outside the circle:", gap)

# T16 on test models: objects X=0, U=1; names x, t -> X ; u -> U.
VALUES = ("toutes", "inev_id", "inev_modal", "cont", "aucune")


def retains(value, cls):
    return {"toutes": True, "inev_id": cls != "cont", "cont": cls == "cont",
            "aucune": False, "inev_modal": False}[value]


nm = {"x": 0, "t": 0, "u": 1}
tested = {c: 0 for c in ("nec", "cont", "inevdep")}
subs = [frozenset(), frozenset({1}), frozenset({0}), frozenset({0, 1})]
for d0 in (frozenset({0}), frozenset({0, 1})):
    for d1 in subs:
        dom = [d0, d1]
        pairs = [[(a, b) for b in d for a in (0, 1) if a != b] for d in dom]
        for c0 in (frozenset(c) for r in range(len(pairs[0]) + 1) for c in itertools.combinations(pairs[0], r)):
            for c1 in (frozenset(c) for r in range(len(pairs[1]) + 1) for c in itertools.combinations(pairs[1], r)):
                inev = all(0 in d for d in dom)
                caused_somewhere = any((1, 0) in c for c in (c0, c1))
                cls = "cont" if not inev else ("nec" if not caused_somewhere else "inevdep")
                tested[cls] += 1
                true_parts = valuation(dom, c0, nm) & FULL
                caused_s = (1, 0) in c0
                for v in VALUES:
                    got = False
                    for M in MINIMAL:
                        if M & ~true_parts:
                            continue
                        if M & BMASK and v != "inev_modal":
                            continue
                        if ENT_ID[M] and not retains(v, cls):
                            continue
                        got = True
                        break
                    expected = caused_s or retains(v, cls) or (v == "inev_modal" and cls != "cont")
                    check(f"T16 {cls} {v}", got == expected)
print("minimal bases in pool:", len(MINIMAL), "test models per class:", tested)
check("T16: every class tested", all(tested.values()))
print("failures:", len(set(FAIL)))
sys.exit(1 if FAIL else 0)
```

### `check_t16_miroir.py` : extension à la partie miroir (vérificateur)

Même méthode que `check_t16_bases.py`, l'ensemble des parties étendu à la partie miroir `E(t) ∧ ◇¬E(t)` pour chaque nom, les bases minimales restreintes à celles qui sont satisfiables. Vérifie T13 étendu ((ii′) : une seule partie non identitaire par base minimale ; `{E(x) ∧ ◇¬E(x)}` est une base minimale ; Circ ne la range pas parmi les cercles), Circ′ sur les trois formes, et T16 sous l'écriture miroir de « retenues pour les seuls contingents » et sous « aucune retenue » avec le lien de D18 (les bases modale et miroir ne donnent une raison que sous la valeur qui les retient).

Bornes : comme `check_t16_bases.py` ; 18 bases minimales satisfiables ; 54 modèles d'essai.

Code de sortie : 0.

Ne couvre pas : mêmes limites que `check_t16_bases.py` ; aucune base qui mêle plusieurs parties modales.

Résultat (`python3 -I check_t16_miroir.py`) :

```text
closed Circ leaves {box E(x)} outside the circle: True
minimal bases in pool: 18 test models per class: {'nec': 9, 'cont': 18, 'inevdep': 27}
failures: 0
```

```python
"""Non-tautological check of T16 (and T12, T13, T14, Circ', closure of Circ).

Reasons are not coded as "a cause or a retained self-reason". They are
computed from D18: enumerate every subset M of a finite pool of base parts,
decide "M entails E(x)" by exhaustive countermodel search over bounded models
of the socle (3 objects, 2 situations), take minimal bases, apply the identity
clause (entailment by identity alone, with box parts opaque) and the admitted
parts of each parameter value, then compare with the T16 table on test models.
Exit 0 iff every comparison and every stated verdict holds.
"""
import itertools
import sys

NAMES = ("x", "t", "u")
PARTS = []
for n in ("t", "u"):
    PARTS.append(("E", n))
for a in NAMES:
    for b in NAMES:
        if a != b:
            PARTS.append(("C", a, b))
for a, b in (("t", "x"), ("u", "x"), ("t", "u")):
    PARTS.append(("I", a, b))
for n in NAMES:
    PARTS.append(("B", n))
for n in NAMES:
    PARTS.append(("M", n))
EX = len(PARTS)
NBITS = EX + 1
BMASK = sum(1 << i for i, p in enumerate(PARTS) if p[0] in ("B", "M"))
ONLYB = sum(1 << i for i, p in enumerate(PARTS) if p[0] == "B")
ONLYM = sum(1 << i for i, p in enumerate(PARTS) if p[0] == "M")
IDX = {p: i for i, p in enumerate(PARTS)}
FAIL = []


def check(label, cond):
    if not cond:
        FAIL.append(label)
        print("FAIL", label)


def valuation(dom, cause0, nm):
    """dom: list of domains per situation (0 designated); cause0: pairs at s0."""
    m = 0
    for i, p in enumerate(PARTS):
        if p[0] == "E":
            v = nm[p[1]] in dom[0]
        elif p[0] == "C":
            v = (nm[p[1]], nm[p[2]]) in cause0
        elif p[0] == "I":
            v = nm[p[1]] == nm[p[2]]
        elif p[0] == "B":
            v = all(nm[p[1]] in d for d in dom)
        else:
            v = nm[p[1]] in dom[0] and any(nm[p[1]] not in d for d in dom)
        if v:
            m |= 1 << i
    if nm["x"] in dom[0]:
        m |= 1 << EX
    return m


def models(fe, irreflexive):
    objs = range(3)
    subsets = [frozenset(c) for r in range(4) for c in itertools.combinations(objs, r)]
    for d0 in subsets:
        for d1 in subsets:
            if fe:
                pairs = [(a, b) for b in d0 for a in objs if (a != b or not irreflexive)]
            else:
                pairs = [(a, b) for a in objs for b in objs if (a != b or not irreflexive)]
            for r in range(len(pairs) + 1):
                for c in itertools.combinations(pairs, r):
                    for assign in itertools.product(objs, repeat=3):
                        yield [d0, d1], frozenset(c), dict(zip(NAMES, assign))


def masks(fe, irreflexive, opaque_box=False):
    out = set()
    for dom, c, nm in models(fe, irreflexive):
        m = valuation(dom, c, nm)
        if opaque_box:
            m |= BMASK
        out.add(m)
    return out


def entail_table(ms, target_bit):
    """ent[Q] True iff premises Q (bitmask over NBITS) entail the target bit."""
    size = 1 << NBITS
    counter = bytearray(size)
    for m in ms:
        if not (m >> target_bit) & 1:
            counter[m] = 1
    for b in range(NBITS):
        bit = 1 << b
        for q in range(size):
            if not q & bit and counter[q | bit]:
                counter[q] = 1
    return [not counter[q] for q in range(size)]


socle = masks(fe=True, irreflexive=True)
anymodel = masks(fe=False, irreflexive=False)
identity_only = masks(fe=False, irreflexive=False, opaque_box=True)

ENT = entail_table(socle, EX)
ENT_ALL = entail_table(anymodel, EX)
ENT_ID = entail_table(identity_only, EX)
ENT_PART = {i: entail_table(socle, i) for i in range(EX)}
ENT_PART_NOFE = {i: entail_table(anymodel, i) for i in range(EX)}

FULL = (1 << EX) - 1


def minimal(M):
    if not ENT[M]:
        return False
    for i in range(EX):
        if M >> i & 1 and ENT[M & ~(1 << i)]:
            return False
    return True


SAT = bytearray(1 << NBITS)
for m in socle:
    SAT[m] = 1
for b in range(NBITS):
    bit = 1 << b
    for q in range(1 << NBITS):
        if not q & bit and SAT[q | bit]:
            SAT[q] = 1
MINIMAL = [M for M in range(1 << EX) if minimal(M) and SAT[M]]
IDS = sum(1 << i for i, p in enumerate(PARTS) if p[0] == "I")


def circ(M):
    prem = (M & IDS) | (1 << EX)
    return all(ENT_PART[i][prem] for i in range(EX) if M >> i & 1)


def circ_prime(M):
    return ENT_ALL[M]


def circ_closed(M):
    """Closure by consequence without FE: M entails a base that Circ calls circular."""
    for N in MINIMAL:
        if circ(N) and all(ENT_PART_NOFE[i][M] for i in range(EX) if N >> i & 1):
            return True
    return False


def form(M):
    kinds = sorted({PARTS[i][0] for i in range(EX) if M >> i & 1})
    return "".join(kinds)


# T12 / T13 (ii): minimal bases are E+chain, C+chain, B+chain.
for M in MINIMAL:
    nonid = [PARTS[i] for i in range(EX) if M >> i & 1 and PARTS[i][0] != "I"]
    check(f"T12/T13 (ii), (ii'): one non-identity part in minimal base {form(M)}", len(nonid) == 1)
# T14 and Circ' verdicts by form.
for M in MINIMAL:
    k = [PARTS[i][0] for i in range(EX) if M >> i & 1 and PARTS[i][0] != "I"][0]
    check(f"T14: Circ on form {k}", circ(M) == (k == "E"))
    check(f"Circ': on form {k}", circ_prime(M) == (k in ("E", "B", "M")))
    check(f"identity clause (reading a): blocks only form {k}", ENT_ID[M] == (k == "E"))
mx = 1 << IDX[("M", "x")]
check("(ii'): {E(x) & dia not E(x)} is a minimal base", mx in MINIMAL)
check("Circ: miroir base not circular", not circ(mx))

# Closure gap: {box E(x)} (empty chain) is not circular under Circ closed by consequence.
bx = 1 << IDX[("B", "x")]
check("{box E(x)} is a minimal base", bx in MINIMAL)
gap = not circ_closed(bx)
btx = (1 << IDX[("B", "t")]) | (1 << IDX[("I", "t", "x")])
check("{box E(t), t = x} is circular under closed Circ", circ_closed(btx))
print("closed Circ leaves {box E(x)} outside the circle:", gap)

# T16 on test models: objects X=0, U=1; names x, t -> X ; u -> U.
VALUES = ("toutes", "inev_id", "inev_modal", "cont", "cont_miroir", "aucune")


def retains(value, cls):
    return {"toutes": True, "inev_id": cls != "cont", "cont": cls == "cont",
            "aucune": False, "inev_modal": False, "cont_miroir": False}[value]


nm = {"x": 0, "t": 0, "u": 1}
tested = {c: 0 for c in ("nec", "cont", "inevdep")}
subs = [frozenset(), frozenset({1}), frozenset({0}), frozenset({0, 1})]
for d0 in (frozenset({0}), frozenset({0, 1})):
    for d1 in subs:
        dom = [d0, d1]
        pairs = [[(a, b) for b in d for a in (0, 1) if a != b] for d in dom]
        for c0 in (frozenset(c) for r in range(len(pairs[0]) + 1) for c in itertools.combinations(pairs[0], r)):
            for c1 in (frozenset(c) for r in range(len(pairs[1]) + 1) for c in itertools.combinations(pairs[1], r)):
                inev = all(0 in d for d in dom)
                caused_somewhere = any((1, 0) in c for c in (c0, c1))
                cls = "cont" if not inev else ("nec" if not caused_somewhere else "inevdep")
                tested[cls] += 1
                true_parts = valuation(dom, c0, nm) & FULL
                caused_s = (1, 0) in c0
                for v in VALUES:
                    got = False
                    for M in MINIMAL:
                        if M & ~true_parts:
                            continue
                        if M & ONLYB and v != "inev_modal":
                            continue
                        if M & ONLYM and v != "cont_miroir":
                            continue
                        if ENT_ID[M] and not retains(v, cls):
                            continue
                        got = True
                        break
                    expected = caused_s or retains(v, cls) or (v == "inev_modal" and cls != "cont") or (v == "cont_miroir" and cls == "cont")
                    check(f"T16 {cls} {v}", got == expected)
print("minimal bases in pool:", len(MINIMAL), "test models per class:", tested)
check("T16: every class tested", all(tested.values()))
print("failures:", len(set(FAIL)))
sys.exit(1 if FAIL else 0)
```

### `check_tie.py` : effet du lien de D18 (vérificateur)

Retire le lien de D18 et compte, sous « aucune retenue » et la lecture étroite, les modèles d'essai où la chose n'a pas de cause et a pourtant une raison d'exister. Le résultat, 8 sur 8, montre que, sans le lien, « aucune retenue » prendrait l'extension de « toutes retenues ». Il lit `check_t16_miroir.py` dans le même dossier.

Bornes : 8 modèles d'essai sans cause, 2 situations.

Code de sortie : 0.

Ne couvre pas : il ne teste pas le lien lui-même, seulement son effet ; les limites de `check_t16_miroir.py`.

Résultat (`python3 -I check_tie.py`) :

```text
closed Circ leaves {box E(x)} outside the circle: True
uncaused test models: 8 with a reason anyway (no tie): 8
```

```python
"""Without the tie of D18, under 'aucune retenue' and reading (a), every existing thing has a reason."""
import sys
src = open("check_t16_miroir.py").read().split("# T16 on test models")[0]
ns = {"__name__": "lib"}
exec(compile(src, "lib", "exec"), ns)
MIN, ENT_ID, valuation, FULL = ns["MINIMAL"], ns["ENT_ID"], ns["valuation"], ns["FULL"]
import itertools
nm = {"x": 0, "t": 0, "u": 1}
bad = 0
total = 0
subs = [frozenset(), frozenset({1}), frozenset({0}), frozenset({0, 1})]
for d0 in (frozenset({0}), frozenset({0, 1})):
    for d1 in subs:
        dom = [d0, d1]
        tp = valuation(dom, frozenset(), nm) & FULL
        total += 1
        got = any(not (M & ~tp) and not ENT_ID[M] for M in MIN)
        if not got:
            bad += 1
print("uncaused test models:", total, "with a reason anyway (no tie):", total - bad)
sys.exit(0 if bad == 0 else 1)
```

### `check_closure.py` : clôtures de Circ (vérificateur)

Sur les parties de `check_t16_bases.py`, vérifie les verdicts des clôtures de Circ : par conséquence, `{□E(x)}` reste hors du cercle ; avec FE, le verdict dépend du nom employé (`{Cause(u, t), t = x}` circulaire, `{Cause(u, x)}` non) ; par un nom nouveau et sans FE, les verdicts de Circ′ sur toute base minimale testable.

Bornes : les bornes de `check_t16_bases.py`.

Code de sortie : 0.

Ne couvre pas : les limites de `check_t16_bases.py`.

Résultat (`python3 -I check_closure.py check_t16_bases.py`) :

```text
closed Circ leaves {box E(x)} outside the circle: True
with FE, {Cause(u,t), t=x} closed-circular: True
with FE, {Cause(u,x)} closed-circular: False
without FE, {box E(t), t=x} closed-circular: True
without FE, {box E(x)} closed-circular: False
fresh name, without FE: verdicts of Circ' on every testable minimal base: True
fresh name, with FE: {Cause(u,x)} closed-circular: True
```

```python
"""Closure variants of Circ, on the pool of check_t16_bases.py (argv[1])."""
import sys
ns = {"__name__": "lib"}
src = open(sys.argv[1]).read().split("# T16 on test models")[0]
exec(compile(src, "lib", "exec"), ns)
P, IDX, EX, MIN = ns["PARTS"], ns["IDX"], ns["EX"], ns["MINIMAL"]
circ, ENTF, ENTN = ns["circ"], ns["ENT_PART"], ns["ENT_PART_NOFE"]
fails = []


def bit(*parts):
    return sum(1 << IDX[p] for p in parts)


def closed(M, table, fresh):
    names = {n for i in range(EX) if M >> i & 1 for n in P[i][1:]}
    variants = [M]
    if fresh:
        variants = [M | bit(("I", n, "x")) for n in ("t", "u") if n not in names and n != "x"]
    for V in variants:
        for N in MIN:
            if circ(N) and all(table[i][V] for i in range(EX) if N >> i & 1):
                return True
    return False


def kind(M):
    return [P[i][0] for i in range(EX) if M >> i & 1 and P[i][0] != "I"][0]


def show(label, value, expected):
    print(label, value)
    if value != expected:
        fails.append(label)


m1, m2 = bit(("C", "u", "t"), ("I", "t", "x")), bit(("C", "u", "x"))
bx, btx = bit(("B", "x")), bit(("B", "t"), ("I", "t", "x"))
show("with FE, {Cause(u,t), t=x} closed-circular:", closed(m1, ENTF, False), True)
show("with FE, {Cause(u,x)} closed-circular:", closed(m2, ENTF, False), False)
show("without FE, {box E(t), t=x} closed-circular:", closed(btx, ENTN, False), True)
show("without FE, {box E(x)} closed-circular:", closed(bx, ENTN, False), False)
fresh_nofe = all(closed(M, ENTN, True) == (kind(M) in ("E", "B")) for M in MIN
                 if any(n not in {q for i in range(EX) if M >> i & 1 for q in P[i][1:]} for n in ("t", "u")))
show("fresh name, without FE: verdicts of Circ' on every testable minimal base:", fresh_nofe, True)
show("fresh name, with FE: {Cause(u,x)} closed-circular:", closed(m2, ENTF, True), True)
sys.exit(1 if fails else 0)
```

### `extra.py` : lecture (b_∃) (vérificateur)

Vérifie le témoin de T19 (b) pour (b_∃) (Pr, (b), (b_∃) et `∃x (x = x)` vrais, Pc fausse, sous « aucune retenue ») et que le témoin du brouillon ne vérifie pas (b_∃) ; compte, sur les tailles de `check_m1.py` hors (3, 3), les inévitables dépendants, l'antécédent de L7 sous « aucune retenue », et les modèles où Pr, (b_∃) et `∃x (x = x)` sont vrais ensemble sous « aucune retenue ».

Bornes : tailles (1, 1) à (2, 3), objets × situations.

Code de sortie : 0.

Ne couvre pas : la taille (3, 3) ; les modèles infinis.

Résultat (`python3 -I extra.py check_m1.py`) :

```text
T19(b) witness Pr,(b_exists),E1, not Pc: True
draft witness satisfies (b_exists): False
{'inev_dep': 57723, 'l7_aucune': 3657, 'pr_b_exists_aucune': 276}
```

```python
import sys
src_path = sys.argv[1]
src = open(src_path).read()
part1 = src.split("# Part 1.")[0]
gen = src.split("# Part 2. Bounded exhaustive checks.")[1].split("counts = ")[0]
ns = {}
exec(compile(part1, "part1", "exec"), ns)
exec(compile(gen, "gen", "exec"), ns)
Model, all_models = ns["Model"], ns["all_models"]
fails = []

def b_exists(m):
    existing = {o for s in m.S for o in m.D[s]}
    for s in m.S:
        if not m._acyclic(m.objects, [(x, y) for (y, x) in m.C[s]]):
            return False
        for v in existing:
            out = m.causes_of(v, s)
            if out and not (out & existing):
                return False
    return True

w = Model(["x", "a"], [{"x"}, {"a"}], [{("a", "x")}, {("x", "a")}])
ok = (w.is_socle_model() and w.Pr("aucune") and not w.Pc() and w.b() and b_exists(w) and w.E1())
print("T19(b) witness Pr,(b_exists),E1, not Pc:", ok)
old = Model(["x", "a"], [{"x"}], [{("a", "x")}])
print("draft witness satisfies (b_exists):", b_exists(old))
if not ok: fails.append("witness")

c = dict(inev_dep=0, l7_aucune=0, pr_b_exists_aucune=0)
for n_obj, n_sit in ((1,1),(2,1),(3,1),(1,2),(2,2),(3,2),(1,3),(2,3)):
    for m in all_models(n_obj, n_sit):
        for s in m.S:
            for x in m.D[s]:
                if m.inev(x) and not m.nec(x):
                    c["inev_dep"] += 1
        if m.E1() and m.Prc("aucune", only=0) and m.Pc(only=0) and m.b(only=0):
            c["l7_aucune"] += 1
        if m.E1() and m.Pr("aucune") and b_exists(m):
            c["pr_b_exists_aucune"] += 1
print(c)
sys.exit(1 if fails else 0)
```

### `check_m1_acyc.py` : `check_m1.py` refait sous Acyc (vérificateur)

Reprend mot pour mot la classe, les modèles écrits et les contrôles bornés de `check_m1.py`, à deux changements près : un modèle du socle n'a de cycle de cause dans aucune situation ; T19 (a), sans effectif sur les modèles finis, est remplacé par les deux énoncés finis qu'il donne (Pr et E1 excluent Pc ; Pc et E1 excluent Pr). Il contrôle :

- que les modèles écrits de `check_m1.py` rejetés sous Acyc sont exactement les trois attendus (T19 (b) « Pr et Pc, sans (b) », T17 (iv), T18 (d)), les autres gardant leurs valeurs ;
- que leurs remplaçants, chaînes `w1`, …, `wN` coupées à N de 2 à 12, sont des modèles du socle où Pc et E1 sont vrais et où le dernier terme est seul sans cause ; pour T17 (iv), que `Ω` est gardé ;
- que le cycle observé de T18 (c) vérifie FE et l'irréflexivité et n'est pas un modèle du socle ; que, pour T18 (d), un modèle supposé sans cycle et le modèle réduit aux couples de `Ω` rendent (b) vraie ;
- T16, « Pr entraîne ¬G », la remarque sur (b_s), L7 et T20 sur l'énumération filtrée.

Bornes : 411 372 modèles sans cycle, mêmes tailles que `check_m1.py` ; environ quarante secondes.

Code de sortie : 0. Mutants : 14, chacun sort en 1 et ne fait échouer que des contrôles de l'énoncé visé ; `--all-mutants` sort en 0. Sans mutant propre : les contrôles sur modèles écrits repris sans changement de `check_m1.py`, la liste des modèles rejetés, « `Ω` gardé » de T17 (iv).

Ne couvre pas : Pr dans les chaînes infinies (fausse dans chaque troncature, au dernier terme) ; T19 (a) avec sa conclusion ; la négation de (b) ; ce que `check_m1.py` ne couvrait pas.

Résultat (`python3 -I check_m1_acyc.py check_m1.py`) :

```text
written models of check_m1.py rejected under Acyc:
   T17 B' (with Pc): Omega kept, Pr, Pr_c and Pc true
   T18 (d): acyclic observed causes, model cut to them makes (b) true
   T19 (b) Pr Pc E1 not (b)
T19 (b), T17 (iv): chains cut at 2 to 12
models enumerated: 411372
failures: 0
exit=0
```

Mutants (`python3 -I check_m1_acyc.py check_m1.py --all-mutants`) :

```text
exit=1 target alone [T16a] -> ['T16 (a) inev']
exit=1 target alone [T16b] -> ['T16 (b) aucune', 'T16 (b) inev']
exit=1 target alone [T16c] -> ['T16 (c) aucune', 'T16 (c) cont']
exit=1 target alone [PrG] -> ['Pr entails not G under aucune', 'Pr entails not G under cont']
exit=1 target alone [T19a-1] -> ['T19 (a) finite: Pr, E1 exclude Pc']
exit=1 target alone [T19a-2] -> ['T19 (a) finite: Pc, E1 exclude Pr']
exit=1 target alone [remark (b) for (b_s)] -> ['remark: Pr (b_s) E1 incompatible under aucune']
exit=1 target alone [L7 inev no Pc] -> ['L7 under inev: an inevitable exists']
exit=1 target alone [L7 aucune no Pc] -> ['L7 under aucune: an inevitable exists']
exit=1 target alone [T20 inev no Pn_i] -> ['T20 inev: package entails G']
exit=1 target alone [T20 toutes] -> ['T20 toutes: bounded witnesses with G and with not G']
exit=1 target alone [written chain closed] -> ['T19 (b), T17 (iv) truncated: socle, Pc, E1, the last term alone without a cause']
exit=1 target alone [written cycle opened] -> ['T18 (c) under Acyc: the observed cycle has no model of the socle']
exit=1 target alone [written big closed] -> ['T18 (d) under Acyc: supposed model and model cut to the observed causes, (b) true in both']
exit=0
```

```python
"""check_m1.py under Acyc: written models replaced, enumeration filtered.

Reads check_m1.py (path given as argv[1]) and reuses its Model class, its
written models and its bounded checks, word for word but for two changes:
a model of the socle has no cycle in any situation, and T19 (a), whose
antecedent no finite model meets, is replaced by the two finite statements it
gives. Usage: check_m1_acyc.py check_m1.py [--mutant NAME | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails checks of its target alone).
"""
import contextlib
import io
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor

SRC = open(sys.argv[1]).read()
HEAD, REST = SRC.split("# Part 1. Named counter-models of the notes.")
PART1, PART2 = REST.split("# Part 2. Bounded exhaustive checks.")
GENERATOR, LOOP = PART2.split('counts = {"models": 0}')
LOOP = 'counts = {"models": 0}' + LOOP
OLD_T19 = '''        if e1 and m.Pr("aucune") and pc:
            check("T19 (a): Pr Pc E1 under aucune make (b) false", not bb)
'''
NEW_T19 = '''        if e1 and m.Pr("aucune"):
            check("T19 (a) finite: Pr, E1 exclude Pc", not pc)
        if e1 and pc:
            check("T19 (a) finite: Pc, E1 exclude Pr", not m.Pr("aucune"))
'''
assert LOOP.count(OLD_T19) == 1
LOOP = LOOP.replace(OLD_T19, NEW_T19)

# name -> (text of the loop, altered text, prefix of the labels targeted)
MUTANTS = {
    "T16a": ('r == (v in ("toutes", "inev"))', 'r == (v in ("toutes",))',
             "T16 (a)"),
    "T16b": ('check(f"T16 (b) {v}", r == caused)',
             'check(f"T16 (b) {v}", r)', "T16 (b)"),
    "T16c": ('check(f"T16 (c) {v}", r == caused)',
             'check(f"T16 (c) {v}", r)', "T16 (c)"),
    "PrG": ("if m.Pr(v):", "if m.Prc(v):", "Pr entails not G"),
    "T19a-1": ('if e1 and m.Pr("aucune"):\n            check("T19',
               'if e1 and m.Prc("aucune"):\n            check("T19',
               "T19 (a) finite: Pr, E1"),
    "T19a-2": ('exclude Pr", not m.Pr("aucune")',
               'exclude Pr", not m.Prc("aucune")', "T19 (a) finite: Pc, E1"),
    "remark (b) for (b_s)": ("not m.b_s()", "not m.b()", "remark: Pr (b_s)"),
    "L7 inev no Pc": ('m.Prc("inev", only=0) and m.Pc(only=0)',
                      'm.Prc("inev", only=0)', "L7 under inev"),
    "L7 aucune no Pc": ('m.Prc("aucune", only=0) and m.Pc(only=0)',
                        'm.Prc("aucune", only=0)', "L7 under aucune"),
    "T20 inev no Pn_i": ('m.Pr("inev") and pc and bb and pni',
                         'm.Pr("inev") and pc and bb', "T20 inev"),
    "T20 toutes": ('m.Pr("toutes") and pc', 'm.Pr("aucune") and pc',
                   "T20 toutes"),
    "written chain closed": (None, None, "T19 (b), T17 (iv) truncated"),
    "written cycle opened": (None, None, "T18 (c) under Acyc"),
    "written big closed": (None, None, "T18 (d) under Acyc"),
}


def run(mutant=None):
    ns = {}
    exec(compile(HEAD, "head", "exec"), ns)
    Model, check = ns["Model"], ns["check"]
    loose = Model.is_socle_model
    Model.is_socle_model = lambda m: loose(m) and m.b()

    with contextlib.redirect_stdout(io.StringIO()):
        exec(compile(PART1, "part1", "exec"), ns)
    rejected = sorted(ns["FAILURES"])
    ns["FAILURES"].clear()
    print("written models of check_m1.py rejected under Acyc:")
    for label in rejected:
        print("  ", label)
    check("exactly the three witnesses with a cycle are rejected",
          rejected == ["T17 B' (with Pc): Omega kept, Pr, Pr_c and Pc true",
                       "T18 (d): acyclic observed causes, model cut to them "
                       "makes (b) true", "T19 (b) Pr Pc E1 not (b)"])

    omega = ns["omega"]
    lengths = range(2, 13)
    for N in lengths:
        w = [f"w{i}" for i in range(1, N + 1)]
        arcs = {(w[i + 1], w[i]) for i in range(N - 1)}
        if mutant == "written chain closed":
            arcs.add((w[0], w[-1]))
        chain = Model(w, [set(w)], [arcs])
        added = Model(["a", "b"] + w, [{"a", "b", *w}],
                      [{("a", "b"), (w[0], "a"), (w[0], "b")} | arcs])
        for m in (chain, added):
            uncaused = [x for x in m.D[0] if not m.causes_of(x, 0)]
            check("T19 (b), T17 (iv) truncated: socle, Pc, E1, the last term "
                  "alone without a cause",
                  m.is_socle_model() and m.Pc() and m.E1()
                  and uncaused == [w[-1]])
        check("T17 (iv) truncated: Omega kept", omega(added))
    print(f"T19 (b), T17 (iv): chains cut at {lengths[0]} to {lengths[-1]}")

    cyc = Model(["a", "b"], [{"a", "b"}],
                [{("a", "b")} if mutant == "written cycle opened"
                 else {("a", "b"), ("b", "a")}])
    check("T18 (c) under Acyc: the observed cycle has no model of the socle",
          loose(cyc) and not cyc.is_socle_model())
    c_to_b = {("a", "b"), ("c", "b"), ("a", "c")}
    if mutant == "written big closed":
        c_to_b.add(("b", "a"))
    big = Model(["a", "b", "c"], [{"a", "b", "c"}, {"a"}], [c_to_b, set()])
    cut = Model(["a", "b", "c"], [{"a", "b", "c"}, {"a"}],
                [{("a", "b")}, set()])
    check("T18 (d) under Acyc: supposed model and model cut to the observed "
          "causes, (b) true in both",
          all(m.is_socle_model() and m.b() and ("a", "b") in m.C[0]
              for m in (big, cut)))

    exec(compile(GENERATOR, "generator", "exec"), ns)
    every = ns["all_models"]
    ns["all_models"] = lambda o, s: (m for m in every(o, s)
                                     if m.is_socle_model())
    loop = LOOP
    if mutant and MUTANTS[mutant][0]:
        old, new, _ = MUTANTS[mutant]
        assert loop.count(old) == 1, mutant
        loop = loop.replace(old, new)
    out = io.StringIO()
    code = 0
    with contextlib.redirect_stdout(out):
        try:
            exec(compile(loop, "loop", "exec"), ns)
        except SystemExit as stop:
            code = stop.code
    print("\n".join(line for line in out.getvalue().splitlines()
                    if not line.startswith("FAIL")))
    for label in sorted(set(ns["FAILURES"])):
        print("failed:", label)
    return code


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = (code == 1 and failed and not err
                     and all(f.startswith(MUTANTS[name][2]) for f in failed))
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] -> {failed} {err[-300:]}")
    return 1 if status else 0


if sys.argv[2:3] == ["--all-mutants"]:
    sys.exit(all_mutants())
sys.exit(run(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

### `count_premises_acyc.py` : effectifs de M1 recomptés sous Acyc (vérificateur)

Exécute mot pour mot `count_premises_strict.py` et `extra.py` sur les seuls modèles sans cycle. Il exige que l'effectif de T19 (a) soit nul et tout autre non nul, et compte les deux moitiés de l'antécédent (Pr et E1 ; Pc et E1).

Bornes : 411 372 modèles ; pour `extra.py`, les tailles (1, 1) à (2, 3) ; environ vingt secondes.

Code de sortie : 0. Mutant (`--without-acyc`, cycles gardés) : 1, l'effectif de T19 (a) n'étant plus nul ; il redonne les 1 969 708 modèles et tous les effectifs des exécutions d'origine.

Ne couvre pas : ce qu'il compte n'est pas une preuve des contrôles eux-mêmes.

Résultat (`python3 -I count_premises_acyc.py check_m1.py count_premises_strict.py extra.py`) :

```text
models: 411372
{'T16a_nec': 86268, 'T16b_cont': 1280078, 'T16c_inevdep': 1271504, 'PrG_cont': 148941, 'PrG_aucune': 15650, 'T19a': 0, 'remark_bs': 15650, 'L7_inev': 86387, 'L7_aucune': 86387, 'T20_inev': 1183, 'T20_toutes_G': 4361, 'T20_toutes_notG': 5506, 'T19a_Pr_E1': 15650, 'T19a_Pc_E1': 55093}
extra.py: T19(b) witness Pr,(b_exists),E1, not Pc: True
draft witness satisfies (b_exists): False
{'inev_dep': 14960, 'l7_aucune': 1918, 'pr_b_exists_aucune': 276} (exit 0)
empty antecedents: ['T19a']
exit=0
```

Mutant (même commande, `--without-acyc`) :

```text
models: 1969708
{'T16a_nec': 144660, 'T16b_cont': 5079203, 'T16c_inevdep': 8917098, 'PrG_cont': 687819, 'PrG_aucune': 262206, 'T19a': 29797, 'remark_bs': 262206, 'L7_inev': 324553, 'L7_aucune': 324553, 'T20_inev': 1183, 'T20_toutes_G': 4361, 'T20_toutes_notG': 5506, 'T19a_Pr_E1': 262206, 'T19a_Pc_E1': 512348}
extra.py: T19(b) witness Pr,(b_exists),E1, not Pc: True
draft witness satisfies (b_exists): False
{'inev_dep': 57723, 'l7_aucune': 3657, 'pr_b_exists_aucune': 276} (exit 0)
empty antecedents: []
exit=1
```

```python
"""count_premises_strict.py and the counts of extra.py, under Acyc.

Runs both scripts word for word on the models of check_m1.py without a cycle
in any situation. The antecedent of T19 (a) (Pr, Pc, E1) must be empty: under
Acyc no finite model meets it. Its two halves are counted instead.
Usage: count_premises_acyc.py check_m1.py count_premises_strict.py extra.py
       [--without-acyc]
Exit 0 iff the T19a count is zero and every other count is not.
--without-acyc is the mutant: it must give back the original counts, exit 1.
"""
import contextlib
import io
import sys

M1, STRICT, EXTRA = sys.argv[1:4]
KEEP_CYCLES = sys.argv[4:] == ["--without-acyc"]
halves = {"T19a_Pr_E1": 0, "T19a_Pc_E1": 0, "models": 0}


def filtered(all_models, tally):
    def generate(n_obj, n_sit):
        for m in all_models(n_obj, n_sit):
            if KEEP_CYCLES or m.b():
                if tally:
                    halves["models"] += 1
                    halves["T19a_Pr_E1"] += m.E1() and m.Pr("aucune")
                    halves["T19a_Pc_E1"] += m.E1() and m.Pc()
                yield m
    return generate


def run(path, tally):
    """Execute the script with its generator filtered; return its counts."""
    src = open(path).read()
    if tally:
        old = 'all_models = ns["all_models"]\n'
        new = 'all_models = FILTER(ns["all_models"])\n'
    else:
        old = 'Model, all_models = ns["Model"], ns["all_models"]\n'
        new = ('Model, all_models = ns["Model"], '
               'FILTER(ns["all_models"])\n')
    assert src.count(old) == 1
    space = {"FILTER": lambda g: filtered(g, tally)}
    argv, sys.argv = sys.argv, [path, M1]
    out = io.StringIO()
    with contextlib.redirect_stdout(out):
        try:
            exec(compile(src.replace(old, new), path, "exec"), space)
        except SystemExit as stop:
            code = stop.code
    sys.argv = argv
    return space["c"], code, out.getvalue()


strict, _, _ = run(STRICT, True)
extra, extra_code, extra_out = run(EXTRA, False)
print("models:", halves.pop("models"))
print({**strict, **halves})
print("extra.py:", extra_out.strip(), f"(exit {extra_code})")
empty = [k for k, v in {**strict, **halves, **extra}.items() if v == 0]
print("empty antecedents:", empty)
sys.exit(0 if empty == ["T19a"] and extra_code == 0 else 1)
```

### `check_t16_acyc.py` : T12 à T16 et clôtures de Circ sous Acyc (vérificateur)

Exécute `check_t16_bases.py` et `check_t16_miroir.py` avec des contre-modèles du socle et des modèles d'essai sans cycle, en ne gardant que les bases minimales satisfiables, ce que `check_t16_miroir.py` faisait déjà. Ce second changement est nécessaire : sous Acyc, un ensemble qui énonce un cycle, tel que `{Cause(t, u), Cause(u, t)}`, contredit le socle et entraîne donc tout ; il a deux parties non identitaires, contre la forme donnée par T12 et T13 (ii). Ce n'est pas un contre-exemple à ces résultats, une base étant vraie dans la situation où elle donne une raison (D18). `check_tie.py` et `check_closure.py` sont relancés sur les scripts ainsi modifiés (`--emit`, dossier `acyc`).

Bornes : celles des scripts d'origine ; 40 modèles d'essai au lieu de 54 (9 où la chose est nécessaire, 15 contingente, 16 inévitable dépendante) ; 13 bases minimales satisfiables pour `check_t16_bases.py`, 18 pour `check_t16_miroir.py`.

Codes de sortie : 0 pour les quatre scripts. Mutant (`--keep-unsatisfiable`, ensembles contradictoires gardés) : 1 dans les deux cas ; seul le contrôle de T12 et T13 (ii) échoue.

Ne couvre pas : les limites des scripts d'origine ; les autres contrôles de ces scripts n'ont pas de mutant propre ici.

Résultat (chaque ligne `$` donne les arguments passés à `python3 -I`) :

```text
$ check_t16_acyc.py check_t16_bases.py
closed Circ leaves {box E(x)} outside the circle: True
unsatisfiable minimal sets: 7
minimal bases in pool: 13 test models per class: {'nec': 9, 'cont': 15, 'inevdep': 16}
failures: 0
exit=0
$ check_t16_acyc.py check_t16_bases.py --keep-unsatisfiable
FAIL T12/T13 (ii): one non-identity part in minimal base C
closed Circ leaves {box E(x)} outside the circle: True
unsatisfiable minimal sets: 7
minimal bases in pool: 20 test models per class: {'nec': 9, 'cont': 15, 'inevdep': 16}
failures: 1
exit=1
$ check_t16_acyc.py check_t16_miroir.py
closed Circ leaves {box E(x)} outside the circle: True
unsatisfiable minimal sets: 11
minimal bases in pool: 18 test models per class: {'nec': 9, 'cont': 15, 'inevdep': 16}
failures: 0
exit=0
$ check_t16_acyc.py check_t16_miroir.py --keep-unsatisfiable
FAIL T12/T13 (ii), (ii'): one non-identity part in minimal base C
FAIL T12/T13 (ii), (ii'): one non-identity part in minimal base BM
FAIL T12/T13 (ii), (ii'): one non-identity part in minimal base BIM
FAIL T12/T13 (ii), (ii'): one non-identity part in minimal base BIM
FAIL T12/T13 (ii), (ii'): one non-identity part in minimal base BM
closed Circ leaves {box E(x)} outside the circle: True
unsatisfiable minimal sets: 11
minimal bases in pool: 29 test models per class: {'nec': 9, 'cont': 15, 'inevdep': 16}
failures: 3
exit=1
$ check_tie.py
closed Circ leaves {box E(x)} outside the circle: True
uncaused test models: 8 with a reason anyway (no tie): 8
exit=0
$ check_closure.py acyc/check_t16_bases.py
closed Circ leaves {box E(x)} outside the circle: True
with FE, {Cause(u,t), t=x} closed-circular: True
with FE, {Cause(u,x)} closed-circular: False
without FE, {box E(t), t=x} closed-circular: True
without FE, {box E(x)} closed-circular: False
fresh name, without FE: verdicts of Circ' on every testable minimal base: True
fresh name, with FE: {Cause(u,x)} closed-circular: True
exit=0
```

```python
"""check_t16_bases.py and check_t16_miroir.py, under Acyc.

Runs the script given as argv[1] word for word, but for three changes: the
countermodels of the socle and the test models have no cycle in a situation;
only satisfiable minimal bases are kept (a base is true in s, D18), since a
base that states a cycle now contradicts the socle and entails everything.
With --keep-unsatisfiable the last change is left out: the mutant.
With --emit the altered script is printed, not run, for check_tie.py and
check_closure.py, which read it. Exit code: that of the script.
"""
import inspect
import sys

src = open(sys.argv[1]).read()
KEEP = sys.argv[2:] == ["--keep-unsatisfiable"]


def swap(old, new, times=1):
    global src
    assert src.count(old) == times, (old, src.count(old))
    src = src.replace(old, new)


def acyclic(pairs):
    left = set(pairs)
    while left:
        effects = {b for _a, b in left}
        rest = {(a, b) for a, b in left if a in effects}
        if rest == left:
            return False
        left = rest
    return True


swap("""                for c in itertools.combinations(pairs, r):
                    for assign""", """                for c in itertools.combinations(pairs, r):
                    if fe and not ACYCLIC(c):
                        continue
                    for assign""")
swap("                inev = all(0 in d for d in dom)\n",
     "                if not (ACYCLIC(c0) and ACYCLIC(c1)):\n"
     "                    continue\n"
     "                inev = all(0 in d for d in dom)\n")
SAT = """SAT = bytearray(1 << NBITS)
for m in socle:
    SAT[m] = 1
for b in range(NBITS):
    bit = 1 << b
    for q in range(1 << NBITS):
        if not q & bit and SAT[q | bit]:
            SAT[q] = 1
"""
PLAIN = "MINIMAL = [M for M in range(1 << EX) if minimal(M)]\n"
if PLAIN in src:
    swap(PLAIN, SAT + PLAIN.replace("minimal(M)]", "minimal(M) and SAT[M]]"))
dropped = "[M for M in range(1 << EX) if minimal(M) and not SAT[M]]"
if KEEP:
    swap("if minimal(M) and SAT[M]]", "if minimal(M)]")
swap('print("minimal bases in pool:"',
     f'print("unsatisfiable minimal sets:", len({dropped}))\n'
     'print("minimal bases in pool:"')
src = inspect.getsource(acyclic).replace("acyclic", "ACYCLIC") + src
if sys.argv[2:] == ["--emit"]:
    print(src)
    sys.exit(0)
sys.argv = [sys.argv[1]]
exec(compile(src, sys.argv[0], "exec"), {"__name__": "__main__"})
```

## M2 : dépendance, contingence, raison du contingent

Contrôles mécaniques de [m2-resultats](../modules/m2/resultats.md), exécutés le 2026-12-23 avec `python3 -I`, sous le socle amendé par Acyc (décision 8, provisoire (2026-12-23), à ratifier : [décisions provisoires](../methode/decisions-provisoires.md)). Les scripts cités par les notes de M2 (`check_m2.py` du 2026-11-09, ses mutants, `check_cycles.py`, `check_etre.py`) n'ont pas été versés et sont introuvables : ceux qui suivent sont **récrits**, non retrouvés. Ils portent les mêmes noms ; leurs effectifs ne se comparent pas à ceux que rapportent les notes. Les scripts du vérificateur, du nécessitariste et du sceptique cités par les mêmes notes ne sont pas récrits.

Acyc est depuis, le même jour, une hypothèse hors du socle : ces sorties se lisent « si Acyc est admis au socle », et les contrôles refaits sans lui sont en fin de section, [Après le changement de statut d'Acyc](#après-le-changement-de-statut-dacyc-2026-12-23).

Aucun contre-exemple à un résultat de M2 n'a été trouvé. Un contrôle borné ne démontre rien : il cherche un contre-exemple parmi les petits modèles. Les démonstrations sont dans les notes.

Règles communes. Un contrôle conditionnel affiche son effectif (`count`, modèles où l'antécédent est vrai) et échoue si cet effectif est nul. Chaque contrôle a au moins un mutant, énoncé, modèle ou socle altéré en un point ; un mutant est exécuté dans son propre processus, doit sortir en 1 et faire échouer le contrôle visé et lui seul. Dans les sorties, ici comme dans les compléments de M1, la dernière ligne `exit=` est écrite par le shell : c'est le code de sortie du script.

Ce qu'aucun de ces scripts ne contrôle :

- la part de (b) et de (b_L4) dans les résultats. Sous Acyc, les deux sont vraies dans tout modèle fini (`check_cycles.py`, A3) : elles sont omises des antécédents, et aucun modèle fini ne montre ce que leur refus changerait. Retirer Acyc du socle fait échouer T26 (b), (c), (d) et T29 (b), ce qui montre que ces contrôles emploient l'absence de cycle ; les hypothèses y sont remises, et leur refus éprouvé, dans `check_m2_hyp.py` ([Après le changement de statut d'Acyc](#après-le-changement-de-statut-dacyc-2026-12-23)) ;
- les propriétés des témoins infinis : Pr avec Pc, U0, négation de (b), de (b_L4) (φ′ de T23), (c′_fin) avec ¬Sv sans inévitable (T28). Sur les troncatures, seuls sont contrôlés le socle, `Ω` et le fait que la propriété n'échoue qu'au dernier terme ; ce dernier contre-modèle, dont une troncature ne contrôle rien d'utile, n'est pas contrôlé du tout ;
- T22 (d) (ii), étape 1 (U0 entraîne ¬G) : sous Acyc, U0 n'est vrai dans une situation finie que si elle est vide ;
- la généralité en `Ω` (L8), les démonstrations par correction étendue (T22 (c), T23, T30 (a), (c1), (c2) sous Loi_n), les universels de T22 (d) (i), dont seule est contrôlée la raison : β laisse la situation désignée inchangée.

### `check_m2.py` : T22 à T30, L8, L9 (vérificateur)

Quatre sortes de contrôles :

- énoncés conditionnels, sur toute l'énumération : T25 (a), (b), (c), (e) ; L9 ; T26 (a) à (d) ; T27 (a), (b) ; T28 (a), (b), (c) ; T29 (a), (b), (c) ; T30 (a) pour les parties `E(c)` et `Cause(y, c)`, T30 (b) pour « la cause de `c` ne l'est pas là où `c` manque » ;
- contre-modèles que l'énumération doit trouver : réciproques de T25 (c) et de T29 (c), T25 (d), L9 sans Pc, T26 (a) sans Pc et sans Pn_i, T26 (d) sans H2 et avec Pc dans `r` seulement, T27 avec (b) au lieu de (b_s), T28 (c), conséquence de T24 ;
- modèles écrits dans les notes, avec les valeurs annoncées, dont les deux modèles de la lecture universelle de H2 ([hypothèses](../modules/m2/hypotheses.md)) ;
- constructions α, β, ρ, γ, δ, ε, η, sur chaque modèle de départ avec E1, chaque objet étant traité comme nommé (le cas le plus exigeant pour L8) : modèle du socle, `Ω` gardé, valeurs annoncées par T22, T23 et T24 (b), Pn dans ρ et δ comprise ; T24 (a) et (c) sur tout `Ω` satisfiable de trois noms, négations et identités comprises ; les deux bases de T30 (sans Loi_n ; `U`), entraînement et minimalité.

Bornes : 3 181 932 modèles, tous ceux du socle amendé de tailles (objets, situations) (1, 1) à (3, 3), (4, 1) et (4, 2). Trois objets et deux situations suffisent au plus grand contre-modèle fini des notes de résultats (T29 (c)) ; une troisième situation et un quatrième objet sont ajoutés pour chercher au-delà ; (4, 3) demanderait plus de quatre milliards de modèles. Constructions : 5 993 modèles de départ, tailles (1, 1) à (3, 2) et (1, 3), (2, 3). T24 : 24 960 `Ω` avec un couple `Cause(a, b)`, `¬E(a′)`, et 76 800 sans. Environ une minute.

Code de sortie : 0 ; 64 contrôles. Mutants : 73, au moins un par contrôle, tous en 1, le contrôle visé échouant seul ; `--all-mutants` sort en 0 (une dizaine de minutes, dix processus).

Socle altéré (`--socle`, tailles jusqu'à trois objets et deux situations, énumération seule) : sans Acyc, sans FE, sans irréflexivité, le script sort en 1. Ces trois mutants font échouer plusieurs contrôles à la fois, ceux qui emploient l'axiome retiré : la règle « lui seul » ne leur est pas appliquée.

Ne couvre pas : la liste ci-dessus. Le lemme de T27 est inscrit dans l'encodage de (b_s) (contrôlé à part : `check_etre.py`, B10), qui contient l'absence de cycle : T27 n'échoue donc pas sans Acyc. (c′_s) et (c′_tot) diffèrent sur les modèles finis ; (c′_fin) y coïncide avec (c′_tot).

Résultat (`python3 -I check_m2.py`) :

```text
sizes (objects, situations): ((1, 1), (2, 1), (3, 1), (4, 1), (1, 2), (2, 2), (3, 2), (4, 2), (1, 3), (2, 3), (3, 3))
models enumerated: 3181932
-- conditional checks: count = models of the antecedent
ok   T25a Pr => Pr_c, Pr_i: count=311709 bad=0
ok   T25a Pr_c, Pr_i => Pr: count=311709 bad=0
ok   T25b Pr_i, an inevitable => not G: count=685974 bad=0
ok   T25c Cont => Pr_i: count=135719 bad=0
ok   T25e Pr, E1 => not G: count=310498 bad=0
ok   L9 variant => Pn_i: count=90767 bad=0
ok   L9 Pc, Pn_i => variant: count=12491 bad=0
ok   T26a G => not Pr_i: count=549523 bad=0
ok   T26a Pc, Pn_i, not Pr_i => G: count=12491 bad=0
ok   T26b Pc, Pn_i, an inevitable => G, not Pr_i: count=12491 bad=0
ok   T26b Pc, Pn_i, Cont => not G, Pr_i: count=8709 bad=0
ok   T26c Pc in r, E1, Pr_c in r => not Pr_i: count=856851 bad=0
ok   T26d H2_d, G => Pr_c, not Pr_i: count=4455 bad=0
ok   T26d H2_s, G => Pr_c, not Pr_i: count=6561 bad=0
ok   T26d H2, not G => Pr_i, not Pr_c: count=6509 bad=0
ok   T27a => an uncaused inevitable in D[r]: count=1189677 bad=0
ok   T27b => G: count=21783 bad=0
ok   T28a (c'_tot) => (c') on every set: count=2203628 bad=0
ok   T28a not (c'_tot) => not (c') on every set: count=978304 bad=0
ok   T28b (c'_tot) => exactly one of Sv, an inevitable: count=2203628 bad=0
ok   T28b (c'_tot) => (Cont iff Sv): count=2203628 bad=0
ok   T28c (c'_tot) => (c'_s): count=2203628 bad=0
ok   T29a G, H2_d => Pr_c: count=153248 bad=0
ok   T29a G, H2_s => Pr_c: count=206942 bad=0
ok   T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being: count=5102 bad=0
ok   T29c H2_d => H2_s: count=153248 bad=0
ok   T30b cause of a contingent: not one where it is absent: count=2209640 bad=0
ok   T30a no E(c), Cause(y, c) true in every situation: count=2209640 bad=0
-- witnesses found by the enumeration: count = models found
ok   T25c converse: Pr_i, not Cont: count=685974 bad=0
     D0={1} causes0=[(0, 1)]
ok   T25d Pr_c, E1, G: count=440837 bad=0
     D0={0} causes0=[]
ok   T25d Pr_c, E1, not G: count=1440780 bad=0
     D0={1} causes0=[(0, 1)]
ok   L9 without Pc: Pn_i, not variant: count=43544 bad=0
     D0={0} causes0=[] ; D1={0} causes1=[(1, 0)]
ok   T26a without Pc: Pn_i, not Pr_i, not G: count=22358 bad=0
     D0={0} causes0=[] ; D1={0} causes1=[(1, 0)]
ok   T26a without Pn_i: Pc, not Pr_i, not G: count=258282 bad=0
     D0={0} causes0=[] ; D1={0,1} causes1=[(1, 0)]
ok   T26d without H2: G, Pc, Pn_i, E1, not Pr_c: count=5930 bad=0
     D0={0} causes0=[] ; D1={0,1} causes1=[]
ok   T26d Pc in r only: H2, Pn_i, E1, equivalence false: count=3886 bad=0
     D0={0} causes0=[] ; D1={0} causes1=[(1, 0)]
ok   T27 with (b) for (b_s): E1, Pr_c, Cont: count=26604 bad=0
     D0={1} causes0=[(0, 1)] ; D1={} causes1=[]
ok   T28c (c'_s), not Sv, Cont: count=52408 bad=0
     D0={0} causes0=[] ; D1={1} causes1=[]
ok   T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d: count=2106 bad=0
     D0={0} causes0=[] ; D1={0,1,2} causes1=[(0, 1), (1, 2)]
ok   T24 consequence: not Pc with (b_s), Pr_c, Pn_i, E1, G: count=9498 bad=0
     D0={0,2} causes0=[(0, 2), (1, 2)]
-- models written in the notes
ok   model T24 consequence: count=1 bad=[]
ok   model T25c: count=1 bad=[]
ok   model T25d, model 1 of T6: count=1 bad=[]
ok   model T25d, not G: count=1 bad=[]
ok   model T26a without Pc: count=1 bad=[]
ok   model T26a without Pn_i: count=1 bad=[]
ok   model T26d without H2: count=1 bad=[]
ok   model T27 with (b): count=1 bad=[]
ok   model T28c: count=1 bad=[]
ok   model T29c: count=1 bad=[]
ok   model L9: count=1 bad=[]
ok   model H2, universal reading false: count=1 bad=[]
ok   model H2, universal reading true: count=1 bad=[]
-- constructions: count = base models with E1
ok   alpha (T22a, T23): count=5993 bad=[]
ok   beta (T22b, T22d(i), T23): count=5993 bad=[]
ok   rho (T23): count=5993 bad=[]
ok   gamma (T23): count=5993 bad=[]
ok   delta (T23): count=5993 bad=[]
ok   epsilon (T24b): count=5993 bad=[]
ok   eta (T23): count=5993 bad=[]
-- T24 on three names, T30 on one situation
ok   T24a Cause(a, b), not E(a') => not Pc: count=24960 bad=0
ok   T24c canonical model with Pc everywhere: count=76800 bad=0
ok   T30c2 base of F(a) without Loi_n: count=264 bad=[]
ok   T30 base {U, ...} of Cause(g, c): count=5328 bad=[]
checks failed: 0
exit=0
```

Mutants (`python3 -I check_m2.py --all-mutants`) :

```text
exit=1 target alone [T25a-1] -> ['T25a Pr => Pr_c, Pr_i']
exit=1 target alone [T25a-2] -> ['T25a Pr_c, Pr_i => Pr']
exit=1 target alone [T25b] -> ['T25b Pr_i, an inevitable => not G']
exit=1 target alone [T25c] -> ['T25c Cont => Pr_i']
exit=1 target alone [T25e] -> ['T25e Pr, E1 => not G']
exit=1 target alone [L9-1] -> ['L9 variant => Pn_i']
exit=1 target alone [L9-2 no Pc] -> ['L9 Pc, Pn_i => variant']
exit=1 target alone [T26a-1] -> ['T26a G => not Pr_i']
exit=1 target alone [T26a-2 no Pc] -> ['T26a Pc, Pn_i, not Pr_i => G']
exit=1 target alone [T26a-2 no Pn_i] -> ['T26a Pc, Pn_i, not Pr_i => G']
exit=1 target alone [T26b-1 no Pc] -> ['T26b Pc, Pn_i, an inevitable => G, not Pr_i']
exit=1 target alone [T26b-1 no Pn_i] -> ['T26b Pc, Pn_i, an inevitable => G, not Pr_i']
exit=1 target alone [T26b-2 E1 for Cont] -> ['T26b Pc, Pn_i, Cont => not G, Pr_i']
exit=1 target alone [T26c no Pc] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26c no E1] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26c no Pr_c] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26d-d no H2_d] -> ['T26d H2_d, G => Pr_c, not Pr_i']
exit=1 target alone [T26d-s no H2_s] -> ['T26d H2_s, G => Pr_c, not Pr_i']
exit=1 target alone [T26d-3 no E1] -> ['T26d H2, not G => Pr_i, not Pr_c']
exit=1 target alone [T27a no (b_s)] -> ['T27a => an uncaused inevitable in D[r]']
exit=1 target alone [T27b no Pn_i] -> ['T27b => G']
exit=1 target alone [T27b (b_s) in r only] -> ['T27b => G']
exit=1 target alone [T28a-1 sets of all things] -> ["T28a (c'_tot) => (c') on every set"]
exit=1 target alone [T28a-2 singletons only] -> ["T28a not (c'_tot) => not (c') on every set"]
exit=1 target alone [T28b-1 (c'_s)] -> ["T28b (c'_tot) => exactly one of Sv, an inevitable"]
exit=1 target alone [T28b-2 (c'_s)] -> ["T28b (c'_tot) => (Cont iff Sv)"]
exit=1 target alone [T28c] -> ["T28c (c'_tot) => (c'_s)"]
exit=1 target alone [T29a-d no H2_d] -> ['T29a G, H2_d => Pr_c']
exit=1 target alone [T29a-s no H2_s] -> ['T29a G, H2_s => Pr_c']
exit=1 target alone [T29b no Pc] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29b no Pn_i] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29b no Pr_c] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29c] -> ['T29c H2_d => H2_s']
exit=1 target alone [T30b every other situation] -> ['T30b cause of a contingent: not one where it is absent']
exit=1 target alone [T30a inevitables too] -> ['T30a no E(c), Cause(y, c) true in every situation']
exit=1 target alone [X T25c] -> ['T25c converse: Pr_i, not Cont']
exit=1 target alone [X T25d G] -> ['T25d Pr_c, E1, G']
exit=1 target alone [X T25d not G] -> ['T25d Pr_c, E1, not G']
exit=1 target alone [X L9] -> ['L9 without Pc: Pn_i, not variant']
exit=1 target alone [X T26a Pc] -> ['T26a without Pc: Pn_i, not Pr_i, not G']
exit=1 target alone [X T26a Pn_i] -> ['T26a without Pn_i: Pc, not Pr_i, not G']
exit=1 target alone [X T26d H2] -> ['T26d without H2: G, Pc, Pn_i, E1, not Pr_c']
exit=1 target alone [X T26d Pc] -> ['T26d Pc in r only: H2, Pn_i, E1, equivalence false']
exit=1 target alone [X T27 (b_s)] -> ['T27 with (b) for (b_s): E1, Pr_c, Cont']
exit=1 target alone [X T28c (c'_tot)] -> ["T28c (c'_s), not Sv, Cont"]
exit=1 target alone [X T29c H2_s] -> ['T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d']
exit=1 target alone [X T24 Pc_r] -> ['T24 consequence: not Pc with (b_s), Pr_c, Pn_i, E1, G']
exit=1 target alone [W T24] -> ['model T24 consequence']
exit=1 target alone [W T25c] -> ['model T25c']
exit=1 target alone [W T25d-1] -> ['model T25d, model 1 of T6']
exit=1 target alone [W T25d-2] -> ['model T25d, not G']
exit=1 target alone [W T26a-1] -> ['model T26a without Pc']
exit=1 target alone [W T26a-2] -> ['model T26a without Pn_i']
exit=1 target alone [W T26d] -> ['model T26d without H2']
exit=1 target alone [W T27] -> ['model T27 with (b)']
exit=1 target alone [W T28c] -> ['model T28c']
exit=1 target alone [W T29c] -> ['model T29c']
exit=1 target alone [W L9] -> ['model L9']
exit=1 target alone [W H2-1] -> ['model H2, universal reading false']
exit=1 target alone [W H2-2] -> ['model H2, universal reading true']
exit=1 target alone [C alpha drops an object of D[s]] -> ['alpha (T22a, T23)']
exit=1 target alone [C alpha, g in s only] -> ['alpha (T22a, T23)']
exit=1 target alone [C beta without the empty situation] -> ['beta (T22b, T22d(i), T23)']
exit=1 target alone [C rho keeps every situation] -> ['rho (T23)']
exit=1 target alone [C gamma without s2+] -> ['gamma (T23)']
exit=1 target alone [C delta, h outside every domain] -> ['delta (T23)']
exit=1 target alone [C epsilon, w in D[s]] -> ['epsilon (T24b)']
exit=1 target alone [C eta without v] -> ['eta (T23)']
exit=1 target alone [T24a no Cause(a, b)] -> ["T24a Cause(a, b), not E(a') => not Pc"]
exit=1 target alone [T24a identities ignored] -> ['T24c canonical model with Pc everywhere']
exit=1 target alone [T24c causes left out of D[s]] -> ['T24c canonical model with Pc everywhere']
exit=1 target alone [T30c2 base without E(a)] -> ['T30c2 base of F(a) without Loi_n']
exit=1 target alone [T30U base without E(c)] -> ['T30 base {U, ...} of Cause(g, c)']
mutants: 73 ; checks: 64 ; checks without a mutant: []
exit=0
```

Socle altéré (extrait : effectif, contrôles en échec, code de sortie) :

```text
$ check_m2.py --socle noacyc
models enumerated: 15846
checks failed: 4
failed: T26b Pc, Pn_i, an inevitable => G, not Pr_i
failed: T26c Pc in r, E1, Pr_c in r => not Pr_i
failed: T26d H2, not G => Pr_i, not Pr_c
failed: T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being
exit=1
$ check_m2.py --socle nofe
models enumerated: 40362
checks failed: 2
failed: T30b cause of a contingent: not one where it is absent
failed: T30a no E(c), Cause(y, c) true in every situation
exit=1
$ check_m2.py --socle noirr
models enumerated: 137004
checks failed: 4
failed: T26b Pc, Pn_i, an inevitable => G, not Pr_i
failed: T26c Pc in r, E1, Pr_c in r => not Pr_i
failed: T26d H2, not G => Pr_i, not Pr_c
failed: T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being
exit=1
```

```python
"""Bounded mechanical checks of M2 (Question de Dieu), socle amended by Acyc.

A model: objects 0..n-1, situations 0..k-1 (0 is the designated one), a domain
D[s] and a cause relation in each situation, stored as cause[x] = bitmask of
the causes of x. Filters of the socle, applied to every relation on the
objects: FE (an effect is in D[s]; a cause may be in no domain),
irreflexivity, Acyc (no cycle inside one situation). Value "aucune retenue":
a reason to exist is a cause. (b) and (b_L4) hold in every finite model of the
socle (check_cycles.py, A3): they are left out of the antecedents.

Three kinds of checks. ALL: antecedent => consequent over the enumeration,
fails on a counter-example or on an empty antecedent. EX: a model of the
condition must be found. ONE: written models and constructions.
Usage: check_m2.py [--mutant NAME | --socle noacyc|nofe|noirr | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails its target alone).
"""
import itertools
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor

SIZES = ((1, 1), (2, 1), (3, 1), (4, 1), (1, 2), (2, 2), (3, 2), (4, 2),
         (1, 3), (2, 3), (3, 3))
SMALL = ((1, 1), (2, 1), (3, 1), (1, 2), (2, 2), (3, 2))
BASES = ((1, 1), (2, 1), (3, 1), (1, 2), (2, 2), (3, 2), (1, 3), (2, 3))


def bits(mask):
    return [i for i in range(mask.bit_length()) if mask >> i & 1]


class Sit:
    """One situation: domain, causes, and what depends on them alone."""

    def __init__(self, n, D, cause):
        self.D, self.cause = D, tuple(cause)
        self.caused = sum(1 << x for x in range(n) if cause[x])
        self.causes = 0
        for c in cause:
            self.causes |= c
        anc = list(cause)
        for _ in range(n):
            for x in range(n):
                for y in bits(anc[x]):
                    anc[x] |= anc[y]
        self.anc = tuple(anc)
        self.acyclic = all(not anc[x] >> x & 1 for x in range(n))
        self.irreflexive = all(not cause[x] >> x & 1 for x in range(n))
        self.fe = not self.caused & ~D
        self.pc = not self.causes & ~D
        self.bs = self.acyclic and all(
            not cause[x] or cause[x] & D for x in bits(D))


def socle_ok(s, socle=""):
    if s.acyclic:
        return s.fe or socle == "nofe"
    if socle == "noacyc":
        return s.irreflexive and s.fe
    if socle == "noirr":
        looped = [c & ~(1 << x) for x, c in enumerate(s.cause)]
        return s.fe and Sit(len(looped), s.D, looped).acyclic
    return False


class Model:
    def __init__(self, n, sits):
        self.n, self.S = n, sits
        self.inter, self.union, ever = (1 << n) - 1, 0, 0
        for s in sits:
            self.inter &= s.D
            self.union |= s.D
            ever |= s.caused
        self.nec = self.inter & ~ever
        self.G = self.nec != 0
        self.inev = self.inter != 0
        self.E1 = sits[0].D != 0
        self.Sv = any(not s.D for s in sits)
        self.Pc = all(s.pc for s in sits)
        self.Pc_r = sits[0].pc
        self.Pr = all(not s.D & ~s.caused for s in sits)
        self.Pri = all(not self.inter & ~s.caused for s in sits)
        self.Prc = all(not s.D & ~self.inter & ~s.caused for s in sits)
        self.Prc_r = not sits[0].D & ~self.inter & ~sits[0].caused
        self.bs_r = sits[0].bs
        self.bs = all(s.bs for s in sits)

    @property
    def Cont(self):
        return not self.inev

    @property
    def conts(self):
        """Contingents that exist in at least one situation."""
        return self.union & ~self.inter

    @property
    def Nec(self):
        return all(s.D == self.S[0].D for s in self.S)

    @property
    def Pni(self):
        first = self.S[0].cause
        return all((s.cause[x] ^ first[x]) & self.union == 0
                   for x in bits(self.inter) for s in self.S)

    @property
    def Pni_all(self):
        first = self.S[0].cause
        return all(s.cause[x] == first[x]
                   for x in bits(self.inter) for s in self.S)

    @property
    def Pn(self):
        return all(len({s.cause[x] & self.union for s in self.S
                        if s.D >> x & 1}) <= 1 for x in range(self.n))

    def avoids(self, group):
        return any(not s.D & group for s in self.S)

    @property
    def ctot(self):
        return self.avoids(~self.inter)

    def call(self, size=None):
        """(c') on every set of contingents (of at most size members)."""
        pool = [x for x in range(self.n) if not self.inter >> x & 1]
        top = len(pool) if size is None else min(size, len(pool))
        return all(self.avoids(sum(1 << x for x in group))
                   for r in range(top + 1)
                   for group in itertools.combinations(pool, r))

    @property
    def cs(self):
        return all(self.avoids(s.D & ~self.inter) for s in self.S)

    def linked(self, direct):
        """Every existing contingent has a necessary cause / ancestor."""
        return all((s.cause if direct else s.anc)[x] & self.nec
                   for s in self.S for x in bits(s.D & ~self.inter))

    @property
    def H2d(self):
        return not self.G or self.linked(True)

    @property
    def H2s(self):
        return not self.G or self.linked(False)

    @property
    def H2s_univ(self):
        return not self.G or all(s.anc[x] & self.nec == self.nec
                                 for s in self.S
                                 for x in bits(s.D & ~self.inter))

    @property
    def b(self):
        return all(s.acyclic for s in self.S)

    def show(self):
        return " ; ".join(
            f"D{i}={{{','.join(map(str, bits(s.D)))}}} causes{i}="
            f"{[(y, x) for x in range(self.n) for y in bits(s.cause[x])]}"
            for i, s in enumerate(self.S))


def situations(n, socle=""):
    out = []
    for rel in itertools.product(range(1 << n), repeat=n):
        if socle != "noirr" and any(rel[x] >> x & 1 for x in range(n)):
            continue
        probe = Sit(n, (1 << n) - 1, rel)
        if not socle_ok(probe, socle):
            continue
        for D in range(1 << n):
            s = Sit(n, D, rel)
            if socle_ok(s, socle):
                out.append(s)
    return out


def enumerate_models(sizes, socle=""):
    cache = {}
    for n, k in sizes:
        if n not in cache:
            cache[n] = situations(n, socle)
        for sits in itertools.product(cache[n], repeat=k):
            yield Model(n, sits)


def make(objects, domains, causes):
    """Model from names: domains as strings of letters, causes as 'yx'."""
    idx = {o: i for i, o in enumerate(objects)}
    sits = []
    for d, c in zip(domains, causes):
        cause = [0] * len(objects)
        for pair in c.split():
            cause[idx[pair[1]]] |= 1 << idx[pair[0]]
        sits.append(Sit(len(objects), sum(1 << idx[o] for o in d), cause))
    return Model(len(objects), sits)


# ALL: name -> (antecedent, consequent).
ALL = {
    "T25a Pr => Pr_c, Pr_i": (lambda m: m.Pr, lambda m: m.Prc and m.Pri),
    "T25a Pr_c, Pr_i => Pr": (lambda m: m.Prc and m.Pri, lambda m: m.Pr),
    "T25b Pr_i, an inevitable => not G": (
        lambda m: m.Pri and m.inev, lambda m: not m.G),
    "T25c Cont => Pr_i": (lambda m: m.Cont, lambda m: m.Pri),
    "T25e Pr, E1 => not G": (lambda m: m.Pr and m.E1, lambda m: not m.G),
    "L9 variant => Pn_i": (lambda m: m.inev and m.Pni_all, lambda m: m.Pni),
    "L9 Pc, Pn_i => variant": (
        lambda m: m.inev and m.Pc and m.Pni, lambda m: m.Pni_all),
    "T26a G => not Pr_i": (lambda m: m.G, lambda m: not m.Pri),
    "T26a Pc, Pn_i, not Pr_i => G": (
        lambda m: m.Pc and not m.Pri and m.Pni, lambda m: m.G),
    "T26b Pc, Pn_i, an inevitable => G, not Pr_i": (
        lambda m: m.inev and m.Pc and m.Pni, lambda m: m.G and not m.Pri),
    "T26b Pc, Pn_i, Cont => not G, Pr_i": (
        lambda m: m.Cont and m.Pc and m.Pni, lambda m: not m.G and m.Pri),
    "T26c Pc in r, E1, Pr_c in r => not Pr_i": (
        lambda m: m.Pc_r and m.E1 and m.Prc_r, lambda m: not m.Pri),
    "T26d H2_d, G => Pr_c, not Pr_i": (
        lambda m: m.G and m.Pc and m.E1 and m.Pni and m.H2d,
        lambda m: m.Prc and not m.Pri),
    "T26d H2_s, G => Pr_c, not Pr_i": (
        lambda m: m.G and m.Pc and m.E1 and m.Pni and m.H2s,
        lambda m: m.Prc and not m.Pri),
    "T26d H2, not G => Pr_i, not Pr_c": (
        lambda m: not m.G and m.Pc and m.E1 and m.Pni,
        lambda m: m.Pri and not m.Prc),
    "T27a => an uncaused inevitable in D[r]": (
        lambda m: m.bs_r and m.E1 and m.Prc_r,
        lambda m: m.inter & ~m.S[0].caused and not m.Pri),
    "T27b => G": (
        lambda m: m.bs and m.E1 and m.Prc_r and m.Pni, lambda m: m.G),
    "T28a (c'_tot) => (c') on every set": (
        lambda m: m.ctot, lambda m: m.call()),
    "T28a not (c'_tot) => not (c') on every set": (
        lambda m: not m.ctot, lambda m: not m.call()),
    "T28b (c'_tot) => exactly one of Sv, an inevitable": (
        lambda m: m.ctot, lambda m: m.Sv != m.inev),
    "T28b (c'_tot) => (Cont iff Sv)": (
        lambda m: m.ctot, lambda m: m.Cont == m.Sv),
    "T28c (c'_tot) => (c'_s)": (lambda m: m.ctot, lambda m: m.cs),
    "T29a G, H2_d => Pr_c": (
        lambda m: m.G and m.conts and m.H2d, lambda m: m.Prc),
    "T29a G, H2_s => Pr_c": (
        lambda m: m.G and m.conts and m.H2s, lambda m: m.Prc),
    "T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being": (
        lambda m: m.Prc and m.Pc and m.conts and m.Pni,
        lambda m: m.linked(False) and m.H2s),
    "T29c H2_d => H2_s": (
        lambda m: m.G and m.conts and m.H2d, lambda m: m.H2s),
    "T30b cause of a contingent: not one where it is absent": (
        lambda m: any(s.caused & m.conts for s in m.S),
        lambda m: all(not s.cause[c] for s in m.S for c in bits(m.conts)
                      if not s.D >> c & 1)),
    "T30a no E(c), Cause(y, c) true in every situation": (
        lambda m: any(s.caused & m.conts for s in m.S),
        lambda m: all(any(not s.D >> c & 1 for s in m.S)
                      and all(any(not s.cause[c] >> y & 1 for s in m.S)
                              for y in range(m.n))
                      for c in bits(m.conts))),
}

# EX: name -> condition a model of the socle must meet.
EX = {
    "T25c converse: Pr_i, not Cont": lambda m: m.inev and m.Pri,
    "T25d Pr_c, E1, G": lambda m: m.E1 and m.G and m.Prc,
    "T25d Pr_c, E1, not G": lambda m: m.E1 and not m.G and m.Prc,
    "L9 without Pc: Pn_i, not variant": lambda m: m.Pni and not m.Pni_all,
    "T26a without Pc: Pn_i, not Pr_i, not G": (
        lambda m: not m.Pri and not m.G and m.Pni),
    "T26a without Pn_i: Pc, not Pr_i, not G": (
        lambda m: m.Pc and not m.Pri and not m.G),
    "T26d without H2: G, Pc, Pn_i, E1, not Pr_c": (
        lambda m: m.G and m.Pc and m.E1 and not m.Prc and m.Pni),
    "T26d Pc in r only: H2, Pn_i, E1, equivalence false": (
        lambda m: m.Pc_r and m.E1 and m.Pni and m.H2d and m.H2s
        and not (m.G == m.Prc == (not m.Pri))),
    "T27 with (b) for (b_s): E1, Pr_c, Cont": (
        lambda m: m.E1 and m.Cont and m.Prc and m.b),
    "T28c (c'_s), not Sv, Cont": lambda m: m.Cont and not m.Sv and m.cs,
    "T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d": (
        lambda m: m.G and m.Prc and m.Pc and m.Pni and m.H2s and not m.H2d),
    "T24 consequence: not Pc with (b_s), Pr_c, Pn_i, E1, G": (
        lambda m: m.G and m.E1 and not m.Pc and m.bs and m.Prc and m.Pni),
}

# Models written in the notes: (objects, domains, causes, expected values).
# A cause 'yx' reads: y is a cause of the existence of x.
WRITTEN = {
    "model T24 consequence": (
        "abg", ("bg", "g"), ("ab gb", ""),
        "bs Prc Pni E1 G not-Pc"),
    "model T25c": ("aw", ("a",), ("wa",), "Pri inev not-Cont"),
    "model T25d, model 1 of T6": ("a", ("a",), ("",), "Prc E1 G"),
    "model T25d, not G": ("xw", ("x", ""), ("wx", ""), "Prc E1 not-G"),
    "model T26a without Pc": (
        "zy", ("z", "z"), ("", "yz"), "Pni not-Pc not-Pri not-G"),
    "model T26a without Pn_i": (
        "zy", ("z", "zy"), ("", "yz"), "Pc not-Pni not-Pri not-G"),
    "model T26d without H2": (
        "gv", ("gv", "g"), ("", ""), "G Pc Pni E1 not-Prc not-H2d not-H2s"),
    "model T27 with (b)": (
        "xa", ("x", ""), ("ax", ""), "b E1 Prc not-bs_r not-inev"),
    "model T28c": ("ab", ("a", "b"), ("", ""), "cs not-ctot not-Sv not-inev"),
    "model T29c": (
        "gwc", ("gwc", "g"), ("gw wc", ""),
        "Prc Pc Pni G E1 H2s not-H2d"),
    "model L9": ("xy", ("x", "x"), ("yx", ""), "Pni not-Pni_all not-Pc"),
    "model H2, universal reading false": (
        "ghc", ("ghc", "gh"), ("gc", ""),
        "Prc Pc Pni E1 G H2s not-H2s_univ"),
    "model H2, universal reading true": (
        "ghc", ("ghc", "gh"), ("gc hc", ""), "Prc Pc Pni E1 G H2s_univ"),
}

# Constructions: base model -> new model, with the values announced.
def extend(m, added, extra_sits, edit):
    """Copy m with added objects; edit(i, D, cause) changes situation i."""
    n = m.n + added
    out = []
    for i, s in enumerate(m.S):
        D, cause = edit(i, s.D, list(s.cause) + [0] * added)
        out.append(Sit(n, D, cause))
    out += [Sit(n, D, [0] * n) for D in extra_sits]
    return Model(n, out)


def alpha(m):
    g = 1 << m.n
    return extend(m, 1, [], lambda i, D, c: (D | g, c))


def beta(m):
    return extend(m, 0, [0], lambda i, D, c: (D, c))


def rho(m):
    return Model(m.n, m.S[:1])


def gamma(m):
    p, q = 1 << m.n, 2 << m.n
    return extend(m, 2, [p, q],
                  lambda i, D, c: (D | p | (q if i == 0 else 0), c))


def delta(m):
    g, h = m.n, m.n + 1

    def edit(i, D, c):
        if i == 0:
            c[g] = 1 << h
            return D | 1 << g | 1 << h, c
        return D | 1 << g, c
    return extend(m, 2, [1 << g] if len(m.S) == 1 else [], edit)


def epsilon(m):
    v, w = m.n, m.n + 1

    def edit(i, D, c):
        if i == 0:
            c[v] = 1 << w
            return D | 1 << v, c
        return D, c
    return extend(m, 2, [], edit)


def eta(m):
    g, v = 1 << m.n, 2 << m.n
    return extend(m, 2, [g] if len(m.S) == 1 else [],
                  lambda i, D, c: (D | g | (v if i == 0 else 0), c))


CONSTRUCTIONS = {
    "alpha (T22a, T23)": (alpha, "G inev not-Cont not-Sv not-Pri"),
    "beta (T22b, T22d(i), T23)": (
        beta, "Sv Cont ctot call cs Pri H2d H2s not-G not-Nec not-inev"),
    "rho (T23)": (rho, "Nec Pni Pni_all Pn"),
    "gamma (T23)": (gamma, "not-ctot not-call not-cs"),
    "delta (T23)": (delta, "not-Pni not-Pn"),
    "epsilon (T24b)": (epsilon, "not-Pc_r not-Pc"),
    "eta (T23)": (eta, "G not-H2d not-H2s not-Prc"),
}


def wrong_values(m, expected):
    bad = []
    for word in expected.split():
        name = word.removeprefix("not-")
        value = getattr(m, name)
        value = value() if callable(value) else value
        if bool(value) == word.startswith("not-"):
            bad.append(word)
    return bad


def run_written(spec):
    objects, domains, causes, expected = spec
    m = make(objects, domains, causes)
    bad = wrong_values(m, expected)
    if not all(socle_ok(s) for s in m.S):
        bad.append("socle")
    return 1, bad


def run_construction(spec):
    """Every object of the base counts as named (the hardest case of L8)."""
    build, expected = spec
    count, bad = 0, set()
    for base in enumerate_models(BASES):
        if not base.E1:
            continue
        count += 1
        m = build(base)
        old = (1 << base.n) - 1
        if not all(socle_ok(s) for s in m.S):
            bad.add("socle")
        if (m.S[0].D & old != base.S[0].D or not m.E1
                or any(m.S[0].cause[x] & old != base.S[0].cause[x]
                       for x in range(base.n))):
            bad.add("Omega")
        bad.update(wrong_values(m, expected))
    return count, sorted(bad)


# T24 (a), (c): every Omega on three names, literals E(t), Cause(t, u), t = u.
NAMES = 3
PAIRS = list(itertools.permutations(range(NAMES), 2))
IDS = list(itertools.combinations(range(NAMES), 2))


def literals(value_E, value_C, value_I):
    """Bitset of the true literals; bit 2i the atom i, 2i + 1 its negation."""
    values = ([value_E(t) for t in range(NAMES)]
              + [value_C(t, u) for t, u in PAIRS]
              + [value_I(t, u) for t, u in IDS])
    return sum(1 << 2 * i + (not v) for i, v in enumerate(values))


def literals_of(m, names):
    s = m.S[0]
    return literals(lambda t: s.D >> names[t] & 1,
                    lambda t, u: s.cause[names[u]] >> names[t] & 1,
                    lambda t, u: names[t] == names[u])


def canonical(E, C, I, add_causes=True):
    cls = list(range(NAMES))
    for t, u in I:
        old, new = cls[u], cls[t]
        cls = [new if c == old else c for c in cls]
    cause, D = [0] * (NAMES + 1), 1 << NAMES
    for t in E:
        D |= 1 << cls[t]
    for t, u in C:
        cause[cls[u]] |= 1 << cls[t]
        D |= 1 << cls[u]
        if add_causes:
            D |= 1 << cls[t]
    empty = Sit(NAMES + 1, 0, [0] * (NAMES + 1))
    return Model(NAMES + 1, [Sit(NAMES + 1, D, cause), empty]), cls


def run_T24(add_causes=True, use_identities=True, use_cause=True):
    truth, truth_pc = set(), set()
    for s in situations(NAMES):
        for names in itertools.product(range(NAMES), repeat=NAMES):
            t = literals_of(Model(NAMES, [s]), names)
            truth.add(t)
            if s.pc:
                truth_pc.add(t)
    atoms = NAMES + len(PAIRS) + len(IDS)
    n_a, bad_a, n_c, bad_c = 0, 0, 0, 0
    for signs in itertools.product((0, 1, 2), repeat=atoms):
        omega = sum(1 << 2 * i + v - 1 for i, v in enumerate(signs) if v)
        if not any(t & omega == omega for t in truth):
            continue
        E = [t for t in range(NAMES) if signs[t] == 1]
        C = [p for i, p in enumerate(PAIRS) if signs[NAMES + i] == 1]
        I = [p for i, p in enumerate(IDS)
             if signs[NAMES + len(PAIRS) + i] == 1]
        m, cls = canonical(E, C, I, add_causes)
        absent = {t for t in range(NAMES) if signs[t] == 2}
        blocked = any(cls[t] == cls[a] if use_identities else t == a
                      for t, _u in C for a in absent)
        if not use_cause:
            blocked = bool(absent)
        if blocked:
            n_a += 1
            bad_a += any(t & omega == omega for t in truth_pc)
        else:
            n_c += 1
            ok = (all(socle_ok(s) for s in m.S) and m.E1 and m.Pc
                  and literals_of(m, cls) & omega == omega)
            bad_c += not ok
    return {"T24a Cause(a, b), not E(a') => not Pc": (n_a, bad_a),
            "T24c canonical model with Pc everywhere": (n_c, bad_c)}


# T30: entailment inside one situation, by exhaustion (2 objects, F, H).
def worlds(n, names):
    for s in situations(n):
        for F in range(1 << n):
            for H in range(1 << n):
                for ref in itertools.product(range(n), repeat=names):
                    yield s, F, H, ref


def entails(space, parts, goal):
    models = [w for w in space if all(p(*w) for p in parts)]
    return bool(models) and all(goal(*w) for w in models)


def run_T30_c2(drop=None):
    """Without Loi_n: a minimal base of F(a) with no varying atom."""
    base = {
        "all x (H -> F)": lambda s, F, H, r: not s.D & H & ~F,
        "H(a)": lambda s, F, H, r: H >> r[0] & 1,
        "E(a)": lambda s, F, H, r: s.D >> r[0] & 1,
    }
    goal = lambda s, F, H, r: F >> r[0] & 1
    space = list(worlds(1, 1)) + list(worlds(2, 1))
    parts = [p for k, p in base.items() if k != drop]
    bad = [] if entails(space, parts, goal) else ["entailment"]
    for i in range(len(parts)):
        if entails(space, parts[:i] + parts[i + 1:], goal):
            bad.append("minimality")
    here = Sit(1, 1, [0])
    if not all(p(here, 1, 1, (0,)) for p in parts):
        bad.append("base true in s")
    if goal(here, 0, 1, (0,)) or not (base["H(a)"](here, 0, 1, (0,))
                                      and base["E(a)"](here, 0, 1, (0,))):
        bad.append("atoms true, goal false in s'")
    return len(space), bad


def run_T30_U(drop=None):
    """Base {U, F(g), not F(c), E(g), E(c)} of Cause(g, c)."""
    def U(s, F, H, r):
        return all(s.cause[x] >> y & 1 for y in bits(s.D & F)
                   for x in bits(s.D & ~F))
    base = {
        "U": U,
        "F(g)": lambda s, F, H, r: F >> r[0] & 1,
        "not F(c)": lambda s, F, H, r: not F >> r[1] & 1,
        "E(g)": lambda s, F, H, r: s.D >> r[0] & 1,
        "E(c)": lambda s, F, H, r: s.D >> r[1] & 1,
    }
    goal = lambda s, F, H, r: s.cause[r[1]] >> r[0] & 1
    space = [w for w in worlds(3, 2) if w[2] == 0]
    parts = [p for k, p in base.items() if k != drop]
    bad = [] if entails(space, parts, goal) else ["entailment"]
    for i in range(len(parts)):
        if entails(space, parts[:i] + parts[i + 1:], goal):
            bad.append("minimality")
    m = make("gc", ("gc", "g"), ("gc", ""))
    s1, s2 = m.S
    if not (socle_ok(s1) and socle_ok(s2) and goal(s1, 1, 0, (0, 1))
            and all(p(s1, 1, 0, (0, 1)) for p in parts)
            and U(s1, 1, 0, (0, 1)) and U(s2, 1, 0, (0, 1))):
        bad.append("written model")
    if [k for k, p in base.items() if not p(s2, 1, 0, (0, 1))] != ["E(c)"]:
        bad.append("only E(c) varies")
    return len(space), bad


def M(new):
    """Drop or add a hypothesis: the antecedent, or the EX condition."""
    return "ante", new


def Q(new):
    return "cons", new


def cut_alpha(m):
    new = alpha(m)
    low = m.S[0].D & -m.S[0].D
    s = new.S[0]
    return Model(new.n, [Sit(new.n, s.D & ~low, s.cause)] + new.S[1:])


# Mutants: name -> (target check, kind, altered part).
MUTANTS = {
    "T25a-1": ("T25a Pr => Pr_c, Pr_i", *M(lambda m: m.Prc)),
    "T25a-2": ("T25a Pr_c, Pr_i => Pr", *M(lambda m: m.Pri)),
    "T25b": ("T25b Pr_i, an inevitable => not G",
             *M(lambda m: m.Prc and m.inev)),
    "T25c": ("T25c Cont => Pr_i", *M(lambda m: m.E1)),
    "T25e": ("T25e Pr, E1 => not G", *M(lambda m: m.Prc and m.E1)),
    "L9-1": ("L9 variant => Pn_i", *M(lambda m: m.inev and m.Pc)),
    "L9-2 no Pc": ("L9 Pc, Pn_i => variant", *M(lambda m: m.inev and m.Pni)),
    "T26a-1": ("T26a G => not Pr_i", *M(lambda m: m.inev)),
    "T26a-2 no Pc": ("T26a Pc, Pn_i, not Pr_i => G",
                     *M(lambda m: not m.Pri and m.Pni)),
    "T26a-2 no Pn_i": ("T26a Pc, Pn_i, not Pr_i => G",
                       *M(lambda m: m.Pc and not m.Pri)),
    "T26b-1 no Pc": ("T26b Pc, Pn_i, an inevitable => G, not Pr_i",
                     *M(lambda m: m.inev and m.Pni)),
    "T26b-1 no Pn_i": ("T26b Pc, Pn_i, an inevitable => G, not Pr_i",
                       *M(lambda m: m.inev and m.Pc)),
    "T26b-2 E1 for Cont": ("T26b Pc, Pn_i, Cont => not G, Pr_i",
                           *M(lambda m: m.E1 and m.Pc and m.Pni)),
    "T26c no Pc": ("T26c Pc in r, E1, Pr_c in r => not Pr_i",
                   *M(lambda m: m.E1 and m.Prc_r)),
    "T26c no E1": ("T26c Pc in r, E1, Pr_c in r => not Pr_i",
                   *M(lambda m: m.Pc_r and m.Prc_r)),
    "T26c no Pr_c": ("T26c Pc in r, E1, Pr_c in r => not Pr_i",
                     *M(lambda m: m.Pc_r and m.E1)),
    "T26d-d no H2_d": ("T26d H2_d, G => Pr_c, not Pr_i",
                       *M(lambda m: m.G and m.Pc and m.E1 and m.Pni)),
    "T26d-s no H2_s": ("T26d H2_s, G => Pr_c, not Pr_i",
                       *M(lambda m: m.G and m.Pc and m.E1 and m.Pni)),
    "T26d-3 no E1": ("T26d H2, not G => Pr_i, not Pr_c",
                     *M(lambda m: not m.G and m.Pc and m.Pni)),
    "T27a no (b_s)": ("T27a => an uncaused inevitable in D[r]",
                      *M(lambda m: m.E1 and m.Prc_r)),
    "T27b no Pn_i": ("T27b => G", *M(lambda m: m.bs and m.E1 and m.Prc_r)),
    "T27b (b_s) in r only": ("T27b => G", *M(
        lambda m: m.bs_r and m.E1 and m.Prc_r and m.Pni)),
    "T28a-1 sets of all things": (
        "T28a (c'_tot) => (c') on every set",
        *Q(lambda m: m.avoids((1 << m.n) - 1))),
    "T28a-2 singletons only": (
        "T28a not (c'_tot) => not (c') on every set",
        *Q(lambda m: not m.call(1))),
    "T28b-1 (c'_s)": ("T28b (c'_tot) => exactly one of Sv, an inevitable",
                      *M(lambda m: m.cs)),
    "T28b-2 (c'_s)": ("T28b (c'_tot) => (Cont iff Sv)", *M(lambda m: m.cs)),
    "T28c": ("T28c (c'_tot) => (c'_s)", *M(lambda m: m.Cont)),
    "T29a-d no H2_d": ("T29a G, H2_d => Pr_c", *M(lambda m: m.G and m.conts)),
    "T29a-s no H2_s": ("T29a G, H2_s => Pr_c", *M(lambda m: m.G and m.conts)),
    "T29b no Pc": (
        "T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being",
        *M(lambda m: m.Prc and m.conts and m.Pni)),
    "T29b no Pn_i": (
        "T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being",
        *M(lambda m: m.Prc and m.conts and m.Pc)),
    "T29b no Pr_c": (
        "T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being",
        *M(lambda m: m.Pc and m.conts and m.Pni)),
    "T29c": ("T29c H2_d => H2_s", *M(lambda m: m.G and m.conts)),
    "T30b every other situation": (
        "T30b cause of a contingent: not one where it is absent",
        *Q(lambda m: all(not s.cause[c] for s in m.S[1:]
                         for c in bits(m.conts)))),
    "T30a inevitables too": (
        "T30a no E(c), Cause(y, c) true in every situation",
        *Q(lambda m: all(any(not s.D >> c & 1 for s in m.S)
                         for c in bits(m.union)))),
    "X T25c": ("T25c converse: Pr_i, not Cont",
               *M(lambda m: m.inev and m.Pri and m.G)),
    "X T25d G": ("T25d Pr_c, E1, G",
                 *M(lambda m: m.E1 and m.G and m.Prc and m.Pri)),
    "X T25d not G": ("T25d Pr_c, E1, not G", *M(
        lambda m: m.E1 and not m.G and m.Prc and m.bs and m.Pni)),
    "X L9": ("L9 without Pc: Pn_i, not variant",
             *M(lambda m: m.Pc and m.Pni and not m.Pni_all)),
    "X T26a Pc": ("T26a without Pc: Pn_i, not Pr_i, not G", *M(
        lambda m: m.Pc and not m.Pri and not m.G and m.Pni)),
    "X T26a Pn_i": ("T26a without Pn_i: Pc, not Pr_i, not G", *M(
        lambda m: m.Pc and not m.Pri and not m.G and m.Pni)),
    "X T26d H2": ("T26d without H2: G, Pc, Pn_i, E1, not Pr_c", *M(
        lambda m: m.G and m.Pc and m.E1 and not m.Prc and m.Pni and m.H2s)),
    "X T26d Pc": ("T26d Pc in r only: H2, Pn_i, E1, equivalence false", *M(
        lambda m: m.Pc and m.E1 and m.Pni and m.H2d and m.H2s
        and not (m.G == m.Prc == (not m.Pri)))),
    "X T27 (b_s)": ("T27 with (b) for (b_s): E1, Pr_c, Cont", *M(
        lambda m: m.E1 and m.Cont and m.Prc and m.bs_r)),
    "X T28c (c'_tot)": ("T28c (c'_s), not Sv, Cont", *M(
        lambda m: m.Cont and not m.Sv and m.ctot)),
    "X T29c H2_s": (
        "T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d", *M(
            lambda m: m.G and m.Prc and m.Pc and m.Pni and m.H2d
            and not m.H2s)),
    "X T24 Pc_r": (
        "T24 consequence: not Pc with (b_s), Pr_c, Pn_i, E1, G", *M(
            lambda m: m.G and m.E1 and not m.Pc and m.bs and m.Prc and m.Pni
            and not m.S[0].causes & ~m.S[0].D and len(m.S) == 1)),
    "W T24": ("model T24 consequence", "spec",
              ("abg", ("abg", "g"), ("ab gb", ""), "bs Prc Pni E1 G not-Pc")),
    "W T25c": ("model T25c", "spec",
               ("aw", ("a",), ("",), "Pri inev not-Cont")),
    "W T25d-1": ("model T25d, model 1 of T6", "spec",
                 ("a", ("a", ""), ("", ""), "Prc E1 G")),
    "W T25d-2": ("model T25d, not G", "spec",
                 ("xw", ("x", ""), ("", ""), "Prc E1 not-G")),
    "W T26a-1": ("model T26a without Pc", "spec",
                 ("zy", ("z", "z"), ("yz", "yz"),
                  "Pni not-Pc not-Pri not-G")),
    "W T26a-2": ("model T26a without Pn_i", "spec",
                 ("zy", ("z", "zy"), ("", ""), "Pc not-Pni not-Pri not-G")),
    "W T26d": ("model T26d without H2", "spec",
               ("gv", ("gv", "g"), ("gv", ""),
                "G Pc Pni E1 not-Prc not-H2d not-H2s")),
    "W T27": ("model T27 with (b)", "spec",
              ("xa", ("xa", ""), ("ax", ""), "b E1 Prc not-bs_r not-inev")),
    "W T28c": ("model T28c", "spec",
               ("ab", ("a", "ab"), ("", ""), "cs not-ctot not-Sv not-inev")),
    "W T29c": ("model T29c", "spec",
               ("gwc", ("gwc", "g"), ("gw wc gc", ""),
                "Prc Pc Pni G E1 H2s not-H2d")),
    "W L9": ("model L9", "spec",
             ("xy", ("x", "x"), ("yx", "yx"), "Pni not-Pni_all not-Pc")),
    "W H2-1": ("model H2, universal reading false", "spec",
               ("ghc", ("ghc", "gh"), ("gc hc", ""),
                "Prc Pc Pni E1 G H2s not-H2s_univ")),
    "W H2-2": ("model H2, universal reading true", "spec",
               ("ghc", ("ghc", "gh"), ("gc", ""),
                "Prc Pc Pni E1 G H2s_univ")),
    "C alpha drops an object of D[s]": (
        "alpha (T22a, T23)", "spec",
        (cut_alpha, "G inev not-Cont not-Sv not-Pri")),
    "C alpha, g in s only": ("alpha (T22a, T23)", "spec", (
        lambda m: extend(m, 1, [0], lambda i, D, c: (
            D | (1 << m.n if i == 0 else 0), c)),
        "G inev not-Cont not-Sv not-Pri")),
    "C beta without the empty situation": (
        "beta (T22b, T22d(i), T23)", "spec",
        (lambda m: m, CONSTRUCTIONS["beta (T22b, T22d(i), T23)"][1])),
    "C rho keeps every situation": (
        "rho (T23)", "spec", (lambda m: m, "Nec Pni Pni_all Pn")),
    "C gamma without s2+": ("gamma (T23)", "spec", (
        lambda m: Model(m.n + 2, gamma(m).S[:-1]),
        "not-ctot not-call not-cs")),
    "C delta, h outside every domain": ("delta (T23)", "spec", (
        lambda m: Model(m.n + 2, [
            Sit(m.n + 2, s.D & ~(2 << m.n), s.cause) for s in delta(m).S]),
        "not-Pni not-Pn")),
    "C epsilon, w in D[s]": ("epsilon (T24b)", "spec", (
        lambda m: Model(m.n + 2, [
            Sit(m.n + 2, s.D | (2 << m.n if i == 0 else 0), s.cause)
            for i, s in enumerate(epsilon(m).S)]), "not-Pc_r not-Pc")),
    "C eta without v": ("eta (T23)", "spec", (
        lambda m: Model(m.n + 2, [
            Sit(m.n + 2, s.D & ~(2 << m.n), s.cause) for s in eta(m).S]),
        "G not-H2d not-H2s not-Prc")),
    "T24a no Cause(a, b)": (
        "T24a Cause(a, b), not E(a') => not Pc", "T24",
        {"use_cause": False}),
    "T24a identities ignored": (
        "T24c canonical model with Pc everywhere", "T24",
        {"use_identities": False}),
    "T24c causes left out of D[s]": (
        "T24c canonical model with Pc everywhere", "T24",
        {"add_causes": False}),
    "T30c2 base without E(a)": (
        "T30c2 base of F(a) without Loi_n", "T30", "E(a)"),
    "T30U base without E(c)": (
        "T30 base {U, ...} of Cause(g, c)", "T30", "E(c)"),
}


def run(mutant=None, socle="", quiet=False):
    target, kind, new = MUTANTS[mutant] if mutant else (None, None, None)
    sizes = SMALL if socle else SIZES
    conditional = {k: list(v) for k, v in ALL.items()}
    exists = dict(EX)
    written, built = dict(WRITTEN), dict(CONSTRUCTIONS)
    if target in conditional:
        conditional[target][0 if kind == "ante" else 1] = new
    elif target in exists:
        exists[target] = new
    elif target in written:
        written[target] = new
    elif target in built:
        built[target] = new
    results, first = {}, {}
    count_ante = dict.fromkeys(conditional, 0)
    count_bad = dict.fromkeys(conditional, 0)
    found = dict.fromkeys(exists, 0)
    rows = [(k, a, c) for k, (a, c) in conditional.items()]
    conds = list(exists.items())
    total = 0
    for m in enumerate_models(sizes, socle):
        total += 1
        for name, ante, cons in rows:
            if ante(m):
                count_ante[name] += 1
                if not cons(m):
                    count_bad[name] += 1
                    first.setdefault(name, m.show())
        for name, cond in conds:
            if cond(m):
                found[name] += 1
                first.setdefault(name, m.show())
    failed = []

    def report(name, count, bad, ok, note=""):
        if not ok:
            failed.append(name)
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} "
              f"bad={bad}{note}")

    print(f"sizes (objects, situations): {sizes}")
    print(f"models enumerated: {total}")
    print("-- conditional checks: count = models of the antecedent")
    for name in conditional:
        ok = count_ante[name] > 0 and count_bad[name] == 0
        note = f"\n     {first[name]}" if name in first else ""
        report(name, count_ante[name], count_bad[name], ok, note)
    print("-- witnesses found by the enumeration: count = models found")
    for name in exists:
        note = f"\n     {first[name]}" if name in first else ""
        report(name, found[name], 0, found[name] > 0, note)
    if not socle:
        print("-- models written in the notes")
        for name, spec in written.items():
            count, bad = run_written(spec)
            report(name, count, bad, not bad)
        print("-- constructions: count = base models with E1")
        for name, spec in built.items():
            count, bad = run_construction(spec)
            report(name, count, bad, count > 0 and not bad)
        print("-- T24 on three names, T30 on one situation")
        options = new if kind == "T24" else {}
        for name, (count, bad) in run_T24(**options).items():
            report(name, count, bad, count > 0 and not bad)
        drop = new if target == "T30c2 base of F(a) without Loi_n" else None
        count, bad = run_T30_c2(drop)
        report("T30c2 base of F(a) without Loi_n", count, bad, not bad)
        drop = new if target == "T30 base {U, ...} of Cause(g, c)" else None
        count, bad = run_T30_U(drop)
        report("T30 base {U, ...} of Cause(g, c)", count, bad, not bad)
    print(f"checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, "--mutant", name],
                           capture_output=True, text=True)
        failed = [line[8:] for line in p.stdout.splitlines()
                  if line.startswith("failed: ")]
        return name, p.returncode, failed, p.stderr
    status = 0
    with ThreadPoolExecutor(10) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] -> {failed} {err[-300:]}")
    targets = {t for t, _k, _n in MUTANTS.values()}
    names = (list(ALL) + list(EX) + list(WRITTEN) + list(CONSTRUCTIONS)
             + ["T24a Cause(a, b), not E(a') => not Pc",
                "T24c canonical model with Pc everywhere",
                "T30c2 base of F(a) without Loi_n",
                "T30 base {U, ...} of Cause(g, c)"])
    missing = [n for n in names if n not in targets]
    print(f"mutants: {len(MUTANTS)} ; checks: {len(names)} ; "
          f"checks without a mutant: {missing}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    args = sys.argv[1:]
    if args[:1] == ["--all-mutants"]:
        sys.exit(all_mutants())
    if args[:1] == ["--mutant"]:
        sys.exit(run(mutant=args[1]))
    if args[:1] == ["--socle"]:
        sys.exit(run(socle=args[1]))
    sys.exit(run())
```

### `check_cycles.py` : Acyc et les témoins refaits (vérificateur)

Lit `check_m2.py`. Contrôle, pour [définitions](../modules/m2/definitions.md), « Acyc » :

- A1, A2 : sous FE, « aucune chose », « aucun être » et « aucune chose qui existe dans `s` » interdisent les mêmes cycles ; sans FE, non ;
- A3 : (b), calculée par les suites, et (b_L4) vraies dans tout modèle fini ; A4 : dans une situation non vide où tout a une cause, ni Pc ni U0 ;
- A5 à A7 : aucune suite de causes ne répète un terme ; la cause par intermédiaires est irréflexive, (a) et (a′) coïncident ; elle n'est pas la cause de D4 (chaîne `c`, `b`, `a`) ;
- B1, B2 : avec Nec, Pc et E1, l'absence de cycle dans la réunion des situations donne `G`, Acyc par situation ne le donne pas ;
- C1, C2 : témoin 7 et sa variante, finis ;
- D1, D2 : le modèle du cycle vérifie FE et l'irréflexivité et n'est plus un modèle du socle, par Acyc seul ; aucun modèle énuméré n'a de cycle ;
- E1, E2 : les modèles 1 et 2 de T6 vérifient le socle avec Acyc et E1, l'un avec `G`, l'autre avec `¬G` : contrainte 9 non déclenchée ;
- F1 à F6, F8, F9 : troncatures des témoins infinis 1 à 6, 8 et 9.

Bornes : 7 292 modèles, tailles (1, 1) à (3, 2) et (4, 1) ; A1 et les mutants sans Acyc, jusqu'à (3, 2) ; troncatures à N de 1 à 12, témoins 5 et 6 ajoutés à 66 modèles de départ (avec E1), N = 2, 3, 4. Environ une seconde.

Code de sortie : 0 ; 23 contrôles. Mutants : 23, un par contrôle, tous en 1, le contrôle visé échouant seul ; `--all-mutants` sort en 0.

Ne couvre pas : la propriété infinie de chaque témoin tronqué (négation de (b), Pr avec Pc, U0, négation de (b_L4)) ; l'effet d'Acyc sur AO.

Résultat (`python3 -I check_cycles.py check_m2.py`) :

```text
ok   A1 under FE the variants 'thing' and 'being' forbid the same cycles: count=12820 bad=[]
ok   A2 without FE they differ: two objects outside every domain: count=1 bad=[]
ok   A3 (b) and (b_L4) hold in every finite model: count=7178 bad=[]
ok   A4 Pr in s, D[s] not empty => not Pc in s, not U0 in s: count=4152 bad=[]
ok   A5 no suite of causes repeats a term: count=6264 bad=[]
ok   A6 cause through intermediaries: irreflexive, (a) and (a') coincide: count=4776 bad=[]
ok   A7 chain c, b, a: linked through b, Cause(c, a) false: count=1 bad=[]
ok   B1 union of the relations acyclic, Nec, Pc, E1 => G: count=1031 bad=[]
ok   B2 Acyc in each situation, Nec, Pc, E1, not G: a model exists: count=248 bad=[]
ok   C1 witness 7: Pr_i, an inevitable, one absent cause: count=1 bad=[]
ok   C2 witness 7, variant: Pr_c, E1, not G: count=1 bad=[]
ok   D1 the model of the cycle is rejected by Acyc alone, (b) false: count=1 bad=[]
ok   D2 no model of the enumeration has a cycle in a situation: count=7178 bad=[]
ok   E1 model 1 of T6: socle with Acyc, E1, G: count=1 bad=[]
ok   E2 model 2 of T6: socle with Acyc, E1, not G: count=1 bad=[]
ok   F1 witness 1, the chain: count=12 bad=[]
ok   F2 witness 2, the bounded chain: count=12 bad=[]
ok   F3 witness 3, the chain with an absent cause: count=12 bad=[]
ok   F4 witness 4, the contingent chain: count=12 bad=[]
ok   F8 witness 8, clause 1: count=12 bad=[]
ok   F9 witness 9, refusal of H2_s: count=12 bad=[]
ok   F5 witness 5, the added chain (T17 (iv), T22 (d) (ii)): count=198 bad=[]
ok   F6 witness 6, phi' (T23): count=198 bad=[]
checks failed: 0
exit=0
```

Mutants (`python3 -I check_cycles.py check_m2.py --all-mutants`) :

```text
exit=1 target alone [A1] checks failed: 1 A1
exit=1 target alone [A2] checks failed: 1 A2
exit=1 target alone [A3] checks failed: 1 A3
exit=1 target alone [A4] checks failed: 1 A4
exit=1 target alone [A5] checks failed: 1 A5
exit=1 target alone [A6] checks failed: 1 A6
exit=1 target alone [A7] checks failed: 1 A7
exit=1 target alone [B1] checks failed: 1 B1
exit=1 target alone [B2] checks failed: 1 B2
exit=1 target alone [C1] checks failed: 1 C1
exit=1 target alone [C2] checks failed: 1 C2
exit=1 target alone [D1] checks failed: 1 D1
exit=1 target alone [D2] checks failed: 1 D2
exit=1 target alone [E1] checks failed: 1 E1
exit=1 target alone [E2] checks failed: 1 E2
exit=1 target alone [F1] checks failed: 1 F1
exit=1 target alone [F2] checks failed: 1 F2
exit=1 target alone [F3] checks failed: 1 F3
exit=1 target alone [F4] checks failed: 1 F4
exit=1 target alone [F8] checks failed: 1 F8
exit=1 target alone [F9] checks failed: 1 F9
exit=1 target alone [F5] checks failed: 1 F5
exit=1 target alone [F6] checks failed: 1 F6
exit=0
```

```python
"""Acyc: what the axiom forbids and gives on finite models, and truncations.

Reuses the encoding of check_m2.py (path given as argv[1]). Each check is a
function of one flag: True runs its mutant, altered in one point.
Usage: check_cycles.py check_m2.py [--mutant NAME | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails its target alone).
"""
import subprocess
import sys

ns = {"__name__": "m2"}
exec(compile(open(sys.argv[1]).read(), "check_m2", "exec"), ns)
Sit, Model, bits, make = ns["Sit"], ns["Model"], ns["bits"], ns["make"]
enumerate_models, socle_ok = ns["enumerate_models"], ns["socle_ok"]
SIZES = ((1, 1), (2, 1), (3, 1), (4, 1), (1, 2), (2, 2), (3, 2))
LOOSE = ((1, 1), (2, 1), (3, 1), (1, 2), (2, 2), (3, 2))
LENGTHS = range(1, 13)
CHECKS = {}


def check(name):
    return lambda f: CHECKS.setdefault(name, f)


def suites(s, start, steps):
    """Cause suites start, z1, ..., each term caused by the next one."""
    found = [[start]]
    for _ in range(steps):
        found = [w + [y] for w in found for y in bits(s.cause[w[-1]])]
    return found


def restricted(s, group):
    """The situation with its causes cut to the members of group."""
    return Sit(len(s.cause), s.D, [c & group if group >> x & 1 else 0
                                   for x, c in enumerate(s.cause)])


def tally(models, ante, cons):
    count, bad = 0, []
    for m in models:
        if ante(m):
            count += 1
            if not cons(m):
                bad.append(m.show())
    return count, bad[:1]


def b_by_suites(m):
    """(b): no suite of dependence longer than the number of objects."""
    return all(not suites(s, x, m.n) for s in m.S for x in range(m.n))


def b_L4(m, group=None):
    """An inevitable that depends on something is linked, by a finite suite,
    to a thing that depends on nothing (terms in group when given)."""
    for s in m.S:
        t = s if group is None else restricted(s, group)
        for x in bits(m.inter):
            if t.cause[x] and not any(not s.cause[y] for y in bits(t.anc[x])):
                return False
    return True


@check("A1 under FE the variants 'thing' and 'being' forbid the same cycles")
def a1(mut):
    count, bad = 0, []
    for m in enumerate_models(LOOSE, "nofe+noacyc" if mut else "noacyc"):
        for s in m.S:
            if s.acyclic:
                continue
            count += 1
            if (restricted(s, m.union).acyclic or restricted(s, s.D).acyclic):
                bad.append(m.show())
    return count, bad[:1]


@check("A2 without FE they differ: two objects outside every domain")
def a2(mut):
    m = make("ab", ("a" if mut else "",), ("ab" if mut else "ab ba",))
    s = m.S[0]
    return 1, [] if (not s.acyclic and restricted(s, m.union).acyclic
                     and s.irreflexive and not s.fe) else [m.show()]


@check("A3 (b) and (b_L4) hold in every finite model")
def a3(mut):
    return tally(enumerate_models(LOOSE if mut else SIZES,
                                  "noacyc" if mut else ""),
                 lambda m: any(s.caused for s in m.S),
                 lambda m: b_by_suites(m) and b_L4(m))


@check("A4 Pr in s, D[s] not empty => not Pc in s, not U0 in s")
def a4(mut):
    count, bad = 0, []
    for m in enumerate_models(LOOSE if mut else SIZES,
                              "noacyc" if mut else ""):
        for s in m.S:
            if s.D and not s.D & ~s.caused:
                count += 1
                if s.pc or all(s.cause[x] & s.D for x in bits(s.D)):
                    bad.append(m.show())
    return count, bad[:1]


@check("A5 no suite of causes repeats a term")
def a5(mut):
    count, bad = 0, []
    for m in enumerate_models(LOOSE if mut else SIZES,
                              "noacyc" if mut else ""):
        for s in m.S:
            for x in range(m.n):
                for steps in range(2, m.n + 1):
                    for w in suites(s, x, steps):
                        count += 1
                        if len(set(w)) < len(w):
                            bad.append(m.show())
    return count, bad[:1]


@check("A6 cause through intermediaries: irreflexive, (a) and (a') coincide")
def a6(mut):
    count, bad = 0, []
    for m in enumerate_models(LOOSE if mut else SIZES,
                              "noacyc" if mut else ""):
        for s in m.S:
            linked, distinct = set(), set()
            for x in range(m.n):
                for steps in range(2, m.n + 1):
                    for w in suites(s, x, steps):
                        linked.add((w[-1], x))
                        if len(set(w)) == len(w):
                            distinct.add((w[-1], x))
            if linked:
                count += 1
                if linked != distinct or any(y == x for y, x in linked):
                    bad.append(m.show())
    return count, bad[:1]


@check("A7 chain c, b, a: linked through b, Cause(c, a) false")
def a7(mut):
    m = make("abc", ("abc",), ("cb ba ca" if mut else "cb ba",))
    s = m.S[0]
    return 1, [] if (socle_ok(s) and [0, 1, 2] in suites(s, 0, 2)
                     and not s.cause[0] >> 2 & 1) else [m.show()]


def union_acyclic(m):
    whole = [0] * m.n
    for s in m.S:
        whole = [a | b for a, b in zip(whole, s.cause)]
    return Sit(m.n, m.union, whole).acyclic


@check("B1 union of the relations acyclic, Nec, Pc, E1 => G")
def b1(mut):
    return tally(enumerate_models(SIZES),
                 lambda m: m.E1 and m.Pc and m.Nec
                 and (mut or union_acyclic(m)), lambda m: m.G)


@check("B2 Acyc in each situation, Nec, Pc, E1, not G: a model exists")
def b2(mut):
    count, _ = tally(enumerate_models(SIZES),
                     lambda m: m.E1 and m.Pc and m.Nec and not m.G
                     and (not mut or union_acyclic(m)), lambda m: True)
    w = make("ab", ("ab", "ab"), ("ba", "ab"))
    ok = (all(socle_ok(s) for s in w.S) and w.Nec and w.Pc and w.E1
          and not w.G and not union_acyclic(w))
    return count, [] if ok else [w.show()]


@check("C1 witness 7: Pr_i, an inevitable, one absent cause")
def c1(mut):
    m = make("aw", ("a",), ("aw" if mut else "wa",))
    return 1, [] if socle_ok(m.S[0]) and m.Pri and m.inev else [m.show()]


@check("C2 witness 7, variant: Pr_c, E1, not G")
def c2(mut):
    m = make("xw", ("x", "x" if mut else ""), ("wx", ""))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.Prc and m.E1
                     and not m.G and not m.inev) else [m.show()]


@check("D1 the model of the cycle is rejected by Acyc alone, (b) false")
def d1(mut):
    m = make("ab", ("ab",), ("ab" if mut else "ab ba",))
    s = m.S[0]
    ok = (s.fe and s.irreflexive and not socle_ok(s)
          and socle_ok(s, "noacyc") and not b_by_suites(m))
    return 1, [] if ok else [m.show()]


@check("D2 no model of the enumeration has a cycle in a situation")
def d2(mut):
    return tally(enumerate_models(LOOSE if mut else SIZES,
                                  "noacyc" if mut else ""),
                 lambda m: any(s.caused for s in m.S), b_by_suites)


@check("E1 model 1 of T6: socle with Acyc, E1, G")
def e1(mut):
    m = make("a", ("a", "") if mut else ("a",), ("", "") if mut else ("",))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.E1 and m.G
                     and b_by_suites(m)) else [m.show()]


@check("E2 model 2 of T6: socle with Acyc, E1, not G")
def e2(mut):
    m = make("a", ("a", "a") if mut else ("a", ""), ("", ""))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.E1 and not m.G
                     and b_by_suites(m)) else [m.show()]


# Truncations at N of the infinite witnesses. The chain is o, o+1, ...,
# o+N-1, each caused by the next; mut closes it into a cycle.
def chain(cause, o, N, mut):
    for i in range(N - 1):
        cause[o + i] |= 1 << o + i + 1
    if mut:
        cause[o + N - 1] |= 1 << o
    return cause


def longest(m, s):
    k = 0
    while any(suites(s, x, k + 1) for x in range(m.n)):
        k += 1
    return k


def truncation(name, build):
    """build(N, mut) -> (model, extra condition true of the truncation)."""
    @check(name)
    def run(mut):
        count, bad = 0, []
        for N in LENGTHS:
            if N < 2 and mut:
                continue
            m, ok = build(N, mut)
            count += 1
            if not (all(socle_ok(s) for s in m.S) and ok
                    and longest(m, m.S[0]) >= N - 1):
                bad.append(N)
        return count, bad


def only_last(s, o, N):
    """In the domain, the last term of the chain alone has no cause."""
    return s.D & ~s.caused == 1 << o + N - 1


def w1(N, mut):
    m = Model(N, [Sit(N, (1 << N) - 1, chain([0] * N, 0, N, mut))])
    return m, only_last(m.S[0], 0, N) and m.Pc


def w2(N, mut):
    cause = chain([0] * (N + 1), 1, N, mut)
    for i in range(1, N + 1):
        cause[i] |= 1
    m = Model(N + 1, [Sit(N + 1, (2 << N) - 1, cause)])
    return m, m.nec == 1 and b_L4(m) if not mut else False


def w3(N, mut):
    cause = chain([0] * (N + 1), 0, N, mut)
    cause[0] |= 1 << N
    m = Model(N + 1, [Sit(N + 1, (1 << N) - 1, cause)])
    s = m.S[0]
    want = 0 if N == 1 else 1 << N - 1
    return m, s.D & ~s.caused == want and not m.Pc


def w4(N, mut):
    m = Model(N, [Sit(N, (1 << N) - 1, chain([0] * N, 0, N, mut)),
                  Sit(N, 0, [0] * N)])
    return m, only_last(m.S[0], 0, N) and m.Pc and m.E1 and not m.inev


def w8(N, mut):
    n = N + 2
    cause = chain([0] * n, 2, N, mut)
    for i in range(1, n):
        cause[i] |= 1
    m = Model(n, [Sit(n, (1 << n) - 1, cause), Sit(n, 1, [0] * n)])
    return m, m.nec == 1 and m.H2d and m.H2s


def w9(N, mut):
    n = N + 1
    m = Model(n, [Sit(n, (1 << n) - 1, chain([0] * n, 1, N, mut)),
                  Sit(n, 1, [0] * n)])
    s = m.S[0]
    return m, (m.nec == 1 and not any(s.anc[x] & 1 for x in range(1, n))
               and s.D & ~s.caused == 1 | 1 << N)


truncation("F1 witness 1, the chain", w1)
truncation("F2 witness 2, the bounded chain", w2)
truncation("F3 witness 3, the chain with an absent cause", w3)
truncation("F4 witness 4, the contingent chain", w4)
truncation("F8 witness 8, clause 1", w8)
truncation("F9 witness 9, refusal of H2_s", w9)


def added_chain(everywhere):
    """Witness 5 (everywhere) or 6 (in s only), added to every base model."""
    def run(mut):
        count, bad = 0, []
        for base in enumerate_models(((1, 1), (2, 1), (1, 2), (2, 2))):
            if not base.E1:
                continue
            for N in (2, 3, 4):
                count += 1
                n, o, old = base.n + N, base.n, (1 << base.n) - 1
                sits = []
                for i, s in enumerate(base.S):
                    cause = list(s.cause) + [0] * N
                    if everywhere or i == 0:
                        chain(cause, o, N, mut)
                    if everywhere:
                        for x in bits(s.D):
                            cause[x] |= 1 << o
                    sits.append(Sit(n, s.D | (1 << n) - 1 & ~old, cause))
                m = Model(n, sits)
                s = m.S[0]
                ok = (all(socle_ok(t) for t in m.S)
                      and s.D & old == base.S[0].D
                      and all(s.cause[x] & old == base.S[0].cause[x]
                              for x in range(base.n)))
                if everywhere:
                    ok = ok and all(only_last(t, o, N) for t in m.S)
                    ok = ok and m.Pc == base.Pc
                else:
                    ok = (ok and m.inter >> o & 1
                          and s.anc[o] == sum(1 << o + i
                                              for i in range(1, N))
                          and [y for y in range(o, n)
                               if not s.cause[y]] == [n - 1])
                if not ok:
                    bad.append(m.show())
        return count, bad[:1]
    return run


check("F5 witness 5, the added chain (T17 (iv), T22 (d) (ii))")(
    added_chain(True))
check("F6 witness 6, phi' (T23)")(added_chain(False))


def patched_socle_ok(s, socle=""):
    if socle == "nofe+noacyc":
        return s.irreflexive
    return socle_ok(s, socle)


ns["socle_ok"] = patched_socle_ok


def main(mutant=None):
    failed = []
    for name, f in CHECKS.items():
        count, bad = f(name.split()[0] == mutant)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name.split()[0])
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} bad={bad}")
    print(f"checks failed: {len(failed)} {' '.join(failed)}")
    return 1 if failed else 0


def all_mutants():
    status = 0
    for name in (n.split()[0] for n in CHECKS):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        last = (p.stdout.splitlines() or [""])[-1]
        alone = (p.returncode == 1 and not p.stderr
                 and last == f"checks failed: 1 {name}")
        status |= not alone
        print(f"exit={p.returncode} "
              f"{'target alone' if alone else 'NOT ALONE'} [{name}] {last}")
    return 1 if status else 0


if sys.argv[2:3] == ["--all-mutants"]:
    sys.exit(all_mutants())
sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

### `check_etre.py` : « être » défini par `◇E(x)` (vérificateur)

Lit `check_m2.py`. Contrôle la décision 7 (provisoire (2026-12-23), à ratifier : [décisions provisoires](../methode/decisions-provisoires.md)) et les corrections de [définitions](../modules/m2/definitions.md), « Être » :

- B1 à B3 : être un être ne varie pas d'une situation à l'autre (U) ; tout ce qui existe, tout inévitable, tout effet est un être ;
- B4 à B6 : sans Pc, une cause peut n'être pas un être ; un contingent (D3) peut n'être pas un être contingent ; (c′) n'en change sous aucune lecture ;
- B7, B8 : correction 2, (b) vraie avec (b_L4) fausse sur les êtres et vraie sur les choses ; sous Pc, (b_L4) vraie sur les uns comme sur les autres ;
- B9, B10 : correction 3, le lemme lu sur les êtres ne donne pas (b_s) ; (b_s) équivaut à (b) jointe au lemme lu sur les choses ;
- B11 : correction 4, sous Pc « dépend d'un être » et « dépend d'une chose » s'accordent ;
- B12 : `∀x F(x)` vrai et « toute chose a F » faux dans un même modèle ;
- B13, B14 : contrainte 9, modèles 1 et 2 de T6, Acyc compris, l'un avec `G`, l'autre avec `¬G`, chaque chose nommée étant un être.

Bornes : 7 804 modèles, tailles (1, 1) à (3, 2), (4, 1) et (2, 3). Moins d'une seconde.

Code de sortie : 0 ; 14 contrôles. Mutants : 14, un par contrôle, tous en 1, le contrôle visé échouant seul ; `--all-mutants` sort en 0.

Ne couvre pas : les emplois des mots « être » et « chose » dans les notes, qui se relisent et ne se calculent pas ; les places d'« être » dans une base (D18) ; Nb.

Résultat (`python3 -I check_etre.py check_m2.py`) :

```text
ok   B1 being a being does not vary from one situation to another (U): count=4886 bad=[]
ok   B2 E(x) => being (L5, T); inevitables, necessary beings included: count=7796 bad=[]
ok   B3 every effect is a being (FE): count=7626 bad=[]
ok   B4 a cause that is not a being: found without Pc: count=2182 bad=[]
ok   B5 a contingent (D3) that is not a contingent being: found: count=2496 bad=[]
ok   B6 (c'_tot), (c'_s), (c') on sets: same over contingent beings: count=6570 bad=[]
ok   B7 correction 2: (b) true, (b_L4) false on beings, true on things: count=1 bad=[]
ok   B8 Pc => (b_L4) on beings holds as on things: count=1950 bad=[]
ok   B9 correction 3: (b) and the lemma on beings, not (b_s): count=1 bad=[]
ok   B10 (b_s) iff (b) and the lemma on things: count=7626 bad=[]
ok   B11 correction 4 (L4, step 3): Pc => 'a being' and 'a thing' agree: count=2234 bad=[]
ok   B12 gloss: all x F(x) true, 'every thing is F' false: count=1 bad=[]
ok   B13 constraint 9: model 1 of T6, G, every named thing a being: count=1 bad=[]
ok   B14 constraint 9: model 2 of T6, not G, every named thing a being: count=1 bad=[]
checks failed: 0
exit=0
```

Mutants (`python3 -I check_etre.py check_m2.py --all-mutants`) :

```text
exit=1 target alone [B1] checks failed: 1 B1
exit=1 target alone [B2] checks failed: 1 B2
exit=1 target alone [B3] checks failed: 1 B3
exit=1 target alone [B4] checks failed: 1 B4
exit=1 target alone [B5] checks failed: 1 B5
exit=1 target alone [B6] checks failed: 1 B6
exit=1 target alone [B7] checks failed: 1 B7
exit=1 target alone [B8] checks failed: 1 B8
exit=1 target alone [B9] checks failed: 1 B9
exit=1 target alone [B10] checks failed: 1 B10
exit=1 target alone [B11] checks failed: 1 B11
exit=1 target alone [B12] checks failed: 1 B12
exit=1 target alone [B13] checks failed: 1 B13
exit=1 target alone [B14] checks failed: 1 B14
exit=0
```

```python
"""Decision 7, "x is a being" := dia E(x), on finite models with Acyc.

Reuses the encoding of check_m2.py (argv[1]). Each check is a function of one
flag: True runs its mutant, altered in one point.
Usage: check_etre.py check_m2.py [--mutant NAME | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails its target alone).
"""
import subprocess
import sys

ns = {"__name__": "m2"}
exec(compile(open(sys.argv[1]).read(), "check_m2", "exec"), ns)
Sit, Model, bits, make = ns["Sit"], ns["Model"], ns["bits"], ns["make"]
enumerate_models, socle_ok = ns["enumerate_models"], ns["socle_ok"]
SIZES = ((1, 1), (2, 1), (3, 1), (4, 1), (1, 2), (2, 2), (3, 2), (2, 3))
CHECKS = {}


def check(name):
    return lambda f: CHECKS.setdefault(name, f)


def being(m, x, s, reach=None):
    """dia E(x) evaluated in situation s; reach: situations possible from s
    (U: all of them, unless a mutant gives fewer)."""
    return any(m.S[t].D >> x & 1
               for t in (range(len(m.S)) if reach is None else reach(s)))


def beings(m):
    return sum(1 << x for x in range(m.n) if being(m, x, 0))


def tally(ante, cons, socle=""):
    count, bad = 0, []
    for m in enumerate_models(SIZES, socle):
        if ante(m):
            count += 1
            if not cons(m):
                bad.append(m.show())
    return count, bad[:1]


def b_L4(m, group):
    """(b_L4) with every term of the suite taken in group."""
    for s in m.S:
        cause = [c & group for c in s.cause]
        t = Sit(m.n, s.D, cause)
        for x in bits(m.inter):
            if cause[x] and not any(not s.cause[y] for y in bits(t.anc[x])):
                return False
    return True


def all_things(m):
    return (1 << m.n) - 1


def lemma(m, group):
    """What exists in s and depends there on a member of group depends on
    something that exists in s."""
    return all(s.cause[x] & s.D for s in m.S for x in bits(s.D)
               if s.cause[x] & group)


@check("B1 being a being does not vary from one situation to another (U)")
def b1(mut):
    reach = (lambda s: [s]) if mut else None
    return tally(lambda m: len(m.S) > 1 and m.conts,
                 lambda m: all(len({being(m, x, s, reach)
                                    for s in range(len(m.S))}) == 1
                               for x in range(m.n)))


@check("B2 E(x) => being (L5, T); inevitables, necessary beings included")
def b2(mut):
    reach = (lambda s: [t for t in range(8) if t != s]) if mut else None

    def cons(m):
        k = len(m.S)
        view = reach and (lambda s: [t for t in reach(s) if t < k])
        return all(being(m, x, i, view)
                   for i, s in enumerate(m.S) for x in bits(s.D | m.inter))
    return tally(lambda m: m.union, cons)


@check("B3 every effect is a being (FE)")
def b3(mut):
    return tally(lambda m: any(s.caused for s in m.S),
                 lambda m: not (sum(1 << x for x in range(m.n) if any(
                     (s.causes if mut else s.caused) >> x & 1 for s in m.S))
                     & ~beings(m)))


@check("B4 a cause that is not a being: found without Pc")
def b4(mut):
    count, _ = tally(lambda m: (not mut or m.Pc) and any(
        s.causes & ~beings(m) for s in m.S), lambda m: True)
    return count, []


@check("B5 a contingent (D3) that is not a contingent being: found")
def b5(mut):
    count, _ = tally(lambda m: all_things(m) & ~m.inter
                     & ~(all_things(m) if mut else beings(m)),
                     lambda m: True)
    return count, []


@check("B6 (c'_tot), (c'_s), (c') on sets: same over contingent beings")
def b6(mut):
    def cons(m):
        pool = (m.S[0].D if mut else beings(m)) & ~m.inter
        total = m.avoids(pool)
        local = all(m.avoids(s.D & pool) for s in m.S)
        return total == m.ctot == m.call() and local == m.cs
    return tally(lambda m: all_things(m) & ~m.inter, cons)


@check("B7 correction 2: (b) true, (b_L4) false on beings, true on things")
def b7(mut):
    m = make("xyab", ("xyb" if mut else "xy",), ("ax yx by",))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.b
                     and not b_L4(m, beings(m)) and b_L4(m, all_things(m))
                     ) else [m.show()]


@check("B8 Pc => (b_L4) on beings holds as on things")
def b8(mut):
    return tally(lambda m: (mut or m.Pc) and any(
        s.cause[x] for s in m.S for x in bits(m.inter)),
        lambda m: b_L4(m, beings(m)) and b_L4(m, all_things(m)))


@check("B9 correction 3: (b) and the lemma on beings, not (b_s)")
def b9(mut):
    m = make("xa", ("x", "a" if mut else ""), ("ax", ""))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.b
                     and lemma(m, beings(m)) and not lemma(m, all_things(m))
                     and not m.bs) else [m.show()]


@check("B10 (b_s) iff (b) and the lemma on things")
def b10(mut):
    return tally(lambda m: any(s.caused for s in m.S),
                 lambda m: m.bs == (m.b and lemma(
                     m, beings(m) if mut else all_things(m))))


@check("B11 correction 4 (L4, step 3): Pc => 'a being' and 'a thing' agree")
def b11(mut):
    return tally(lambda m: (mut or m.Pc) and any(s.caused for s in m.S),
                 lambda m: all(bool(s.cause[x] & beings(m))
                               == bool(s.cause[x])
                               for s in m.S for x in range(m.n)))


@check("B12 gloss: all x F(x) true, 'every thing is F' false")
def b12(mut):
    D, F, b = (0b11 if mut else 0b01), 0b01, 1
    return 1, [] if not D & ~F and not F >> b & 1 else ["D, F, b"]


@check("B13 constraint 9: model 1 of T6, G, every named thing a being")
def b13(mut):
    m = make("a", ("a", "") if mut else ("a",), ("", "") if mut else ("",))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.E1 and m.G
                     and beings(m) == all_things(m)) else [m.show()]


@check("B14 constraint 9: model 2 of T6, not G, every named thing a being")
def b14(mut):
    m = make("a", ("a", "a") if mut else ("a", ""), ("", ""))
    return 1, [] if (all(socle_ok(s) for s in m.S) and m.E1 and not m.G
                     and beings(m) == all_things(m)) else [m.show()]


def main(mutant=None):
    failed = []
    for name, f in CHECKS.items():
        count, bad = f(name.split()[0] == mutant)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name.split()[0])
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} bad={bad}")
    print(f"checks failed: {len(failed)} {' '.join(failed)}")
    return 1 if failed else 0


def all_mutants():
    status = 0
    for name in (n.split()[0] for n in CHECKS):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        last = (p.stdout.splitlines() or [""])[-1]
        alone = (p.returncode == 1 and not p.stderr
                 and last == f"checks failed: 1 {name}")
        status |= not alone
        print(f"exit={p.returncode} "
              f"{'target alone' if alone else 'NOT ALONE'} [{name}] {last}")
    return 1 if status else 0


if sys.argv[2:3] == ["--all-mutants"]:
    sys.exit(all_mutants())
sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

### Après le changement de statut d'Acyc (2026-12-23)

Acyc est une hypothèse signalée, hors du socle jusqu'à ratification ([définitions](../modules/m2/definitions.md), « Acyc » ; [débat](../modules/m2/debat.md), corrections C1 à C16). Un modèle du socle vérifie FE, l'irréflexivité de D4 et la rigidité ; il peut avoir un cycle de cause dans une situation. Les scripts ci-dessus encodent Acyc comme filtre du socle : leurs sorties se lisent « si Acyc est admis au socle ». Repassés ce jour sans modification, `check_m2.py`, `check_cycles.py`, `check_etre.py` et `check_m1_acyc.py` sortent en 0 ; `check_m1.py`, qui n'encode pas Acyc, aussi : ses témoins à cycle (T17 (iv), T18 (d), T19 (b)) sont de nouveau des modèles du socle.

**1. Acyc retiré, antécédents inchangés** (`python3 -I check_m2.py --socle noacyc`) : 15 846 modèles, code de sortie 1, quatre contrôles en échec sur 40. Les 36 autres passent, T26 (a), les deux sens « `G` donne » de T26 (d), T27 et T29 (a) compris.

| Contrôle en échec | Effectif | Contre-exemples | Condition portée par les notes ([m2-resultats](../modules/m2/resultats.md)) | Manque dans la note |
|---|---|---|---|---|
| T26 (b), sens « un inévitable existe » | 420 | 86 | (b_L4), dans l'énoncé et par L4 | rien |
| T26 (c) | 8 498 | 2 003 | (b) dans `r`, dans l'énoncé ; employée à l'étape 3 | rien |
| T26 (d), sens « `¬G` donne Pr_i et `¬`Pr_c » | 204 | 111 | (b) dans `r`, dans l'énoncé ; employée par L7 | rien |
| T29 (b) | 210 | 86 | (b), dans toute situation, dans l'énoncé ; employée à l'étape 2 | rien |

Le premier contre-exemple est le même pour les quatre, à une situation vide près : deux objets, chacun cause de l'existence de l'autre. L'échec vient du script, qui omettait (b) et (b_L4), vraies dans tout modèle fini sous Acyc ; aucun énoncé des notes n'est atteint.

**2. Hypothèses remises dans les antécédents** : `check_m2_hyp.py`, ci-dessous, lit `check_m2.py`, retire Acyc partout (énumération, modèles écrits, constructions, T24, T30) et modifie :

- les quatre antécédents du tableau, avec la condition des notes et elle seule : (b_L4), (b) dans `r`, (b) dans `r`, (b) partout ;
- trois contre-modèles cherchés et quatre modèles écrits, où il exige de plus (b), que les notes y disent vraie (dans `r` seulement pour le deuxième) : T26 (d) sans H2, T26 (d) avec Pc dans `r` seulement, réciproque de T29 (c), les deux modèles de la lecture universelle de H2 ;
- il ajoute : (b) lue sur les suites équivaut à l'absence de cycle dans un modèle fini ; (b) entraîne (b_L4), sans réciproque ; (b_s) entraîne (b) ; T19 (a) dans sa lettre, avec un effectif non nul ; T19 (b), Pr et Pc avec E1, par un cycle ; les deux modèles à cycle de la fiche du nécessitariste ; un cycle d'inévitables, où L4 échoue sans (b_L4).

Bornes : 1 976 269 modèles, tailles (1, 1) à (3, 3) et (4, 1). La taille (4, 2) est omise : 43 millions de modèles sans Acyc ; ses modèles sans cycle sont ceux de `check_m2.py`. Constructions : 16 359 modèles de départ. T24 : 26 880 `Ω` avec un couple `Cause(a, b)`, `¬E(a′)`, et 96 704 sans. Environ une minute.

Code de sortie : 0 ; 73 contrôles, aucun effectif nul. Mutants : 89, au moins un par contrôle, dont un par antécédent modifié qui en retire (b) ou (b_L4), tous en 1, le contrôle visé échouant seul ; `--all-mutants` sort en 0 (une dizaine de minutes, dix processus).

**3. T18 et le lemme du modèle canonique** : `check_canonical.py`, ci-dessous. `Ω` parcourt tous les ensembles de littéraux, chaque atome étant absent, affirmé ou nié, sur deux familles : deux noms avec `E`, `F`, `Cause` et `=` sur tous les couples, `a = a` et `Cause(a, a)` compris (177 147 `Ω`) ; trois noms avec `E`, `Cause` entre noms distincts et `=`, pour les cycles de longueur 3 (531 441 `Ω`).

- K1, K2 : sans Acyc, `Ω` n'a pas de modèle si et seulement s'il est dans l'un des quatre cas ; avec Acyc, si et seulement s'il est dans l'un des cinq. Chaque cas est seul en cause pour au moins un `Ω` : aucun n'est superflu ;
- K3, K4 : pour tout `Ω` qui a un modèle, le modèle canonique est un modèle du socle où `Ω` et E1 sont vrais ; il est sans cycle si et seulement si `Ω` a un modèle sous Acyc ;
- C : T18 (c), (b) fausse dans `s` partout où les deux couples sont vrais ;
- D : T18 (d), relation réduite aux couples de `Ω`, (b) vraie, puis (b_s) avec l'objet ajouté ; (b_∃), entre les deux, suit de (b_s) ;
- E1, E2 : T18 (e), sous Acyc, aucun modèle pour un `Ω` qui contient les deux couples ; tout `Ω` qui a un modèle en a un où (b) et (b_s) sont vraies ;
- F : sans Acyc, un `Ω` qui a un modèle force la fausseté de (b) si et seulement si ses couples, pris sur les classes de noms, forment un cycle : « un ensemble fini ne la réfute que par un cycle ».

Code de sortie : 0 ; 9 contrôles, chacun sur les deux familles. Mutants : 17, au moins un par contrôle, tous en 1, le contrôle visé échouant seul ; `--all-mutants` sort en 0. Une vingtaine de secondes.

Ne couvrent pas, ni l'un ni l'autre :

- les régressions infinies : un modèle fini n'exhibe la négation de (b) ou de (b_L4) que par un cycle ; T18 (b), φ′ (T23) et T22 (d) (ii) restent contrôlés par les seules troncatures de `check_cycles.py` ;
- la généralité en `Ω` : plus de trois noms, plus d'une propriété, propriété et trois noms à la fois ; le lemme de réduction et la clause (2 bis) d'AO, qui portent des enregistrements à `Ω` ;
- dans D, le modèle supposé réduit à sa situation désignée : les autres, dont la relation de cause est vidée, ne sont pas construites ;
- les phrases des notes sur ce qu'Acyc « ferait » s'il était admis, qui se relisent et ne se calculent pas.

Résultat (`python3 -I check_m2_hyp.py check_m2.py`, sans les modèles que l'énumération affiche) :

```text
sizes (objects, situations): ((1, 1), (2, 1), (3, 1), (4, 1), (1, 2), (2, 2), (3, 2), (1, 3), (2, 3), (3, 3))
models enumerated: 1976269
-- conditional checks: count = models of the antecedent
ok   T25a Pr => Pr_c, Pr_i: count=270487 bad=0
ok   T25a Pr_c, Pr_i => Pr: count=270487 bad=0
ok   T25b Pr_i, an inevitable => not G: count=463805 bad=0
ok   T25c Cont => Pr_i: count=228110 bad=0
ok   T25e Pr, E1 => not G: count=266301 bad=0
ok   L9 variant => Pn_i: count=55911 bad=0
ok   L9 Pc, Pn_i => variant: count=10718 bad=0
ok   T26a G => not Pr_i: count=50906 bad=0
ok   T26a Pc, Pn_i, not Pr_i => G: count=7906 bad=0
ok   T26b Pc, Pn_i, an inevitable => G, not Pr_i: count=7723 bad=0
ok   T26b Pc, Pn_i, Cont => not G, Pr_i: count=26476 bad=0
ok   T26c Pc in r, E1, Pr_c in r => not Pr_i: count=325218 bad=0
ok   T26d H2_d, G => Pr_c, not Pr_i: count=2814 bad=0
ok   T26d H2_s, G => Pr_c, not Pr_i: count=3642 bad=0
ok   T26d H2, not G => Pr_i, not Pr_c: count=11400 bad=0
ok   T27a => an uncaused inevitable in D[r]: count=386076 bad=0
ok   T27b => G: count=5416 bad=0
ok   T28a (c'_tot) => (c') on every set: count=1424981 bad=0
ok   T28a not (c'_tot) => not (c') on every set: count=551288 bad=0
ok   T28b (c'_tot) => exactly one of Sv, an inevitable: count=1424981 bad=0
ok   T28b (c'_tot) => (Cont iff Sv): count=1424981 bad=0
ok   T28c (c'_tot) => (c'_s): count=1424981 bad=0
ok   T29a G, H2_d => Pr_c: count=8458 bad=0
ok   T29a G, H2_s => Pr_c: count=12790 bad=0
ok   T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being: count=1054 bad=0
ok   T29c H2_d => H2_s: count=8458 bad=0
ok   T30b cause of a contingent: not one where it is absent: count=1604516 bad=0
ok   T30a no E(c), Cause(y, c) true in every situation: count=1604516 bad=0
ok   encoding: (b) read off the suites iff no cycle: count=1975571 bad=0
ok   (b) => (b_L4): count=308352 bad=0
ok   (b_s) => (b): count=87656 bad=0
ok   T19a Pr, Pc, E1 => not (b): count=32312 bad=0
-- witnesses found by the enumeration: count = models found
ok   T25c converse: Pr_i, not Cont: count=463805 bad=0
ok   T25d Pr_c, E1, G: count=34396 bad=0
ok   T25d Pr_c, E1, not G: count=1010861 bad=0
ok   L9 without Pc: Pn_i, not variant: count=5608 bad=0
ok   T26a without Pc: Pn_i, not Pr_i, not G: count=2902 bad=0
ok   T26a without Pn_i: Pc, not Pr_i, not G: count=427354 bad=0
ok   T26d without H2: G, Pc, Pn_i, E1, not Pr_c: count=3178 bad=0
ok   T26d Pc in r only: H2, Pn_i, E1, equivalence false: count=968 bad=0
ok   T27 with (b) for (b_s): E1, Pr_c, Cont: count=8972 bad=0
ok   T28c (c'_s), not Sv, Cont: count=22808 bad=0
ok   T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d: count=402 bad=0
ok   T24 consequence: not Pc with (b_s), Pr_c, Pn_i, E1, G: count=1098 bad=0
ok   (b_L4) without (b): count=333276 bad=0
ok   T19b with a cycle: Pr, Pc, E1: count=32312 bad=0
-- models written in the notes
ok   model T24 consequence: count=1 bad=[]
ok   model T25c: count=1 bad=[]
ok   model T25d, model 1 of T6: count=1 bad=[]
ok   model T25d, not G: count=1 bad=[]
ok   model T26a without Pc: count=1 bad=[]
ok   model T26a without Pn_i: count=1 bad=[]
ok   model T26d without H2: count=1 bad=[]
ok   model T27 with (b): count=1 bad=[]
ok   model T28c: count=1 bad=[]
ok   model T29c: count=1 bad=[]
ok   model L9: count=1 bad=[]
ok   model H2, universal reading false: count=1 bad=[]
ok   model H2, universal reading true: count=1 bad=[]
ok   model of the necessitarian, cycle: (b) false, G and H2_s true: count=1 bad=[]
ok   model of the necessitarian, cycle: Pr_c true, G false: count=1 bad=[]
ok   model of an inevitable cycle: L4 without (b_L4): count=1 bad=[]
-- constructions: count = base models with E1
ok   alpha (T22a, T23): count=16359 bad=[]
ok   beta (T22b, T22d(i), T23): count=16359 bad=[]
ok   rho (T23): count=16359 bad=[]
ok   gamma (T23): count=16359 bad=[]
ok   delta (T23): count=16359 bad=[]
ok   epsilon (T24b): count=16359 bad=[]
ok   eta (T23): count=16359 bad=[]
-- T24 on three names, T30 on one situation
ok   T24a Cause(a, b), not E(a') => not Pc: count=26880 bad=0
ok   T24c canonical model with Pc everywhere: count=96704 bad=0
ok   T30c2 base of F(a) without Loi_n: count=296 bad=[]
ok   T30 base {U, ...} of Cause(g, c): count=9000 bad=[]
checks failed: 0
exit=0
```

Mutants (`python3 -I check_m2_hyp.py check_m2.py --all-mutants` ; extrait : ceux des contrôles modifiés ou ajoutés, et la dernière ligne) :

```text
exit=1 target alone [T26b-1 no Pc] -> ['T26b Pc, Pn_i, an inevitable => G, not Pr_i']
exit=1 target alone [T26b-1 no Pn_i] -> ['T26b Pc, Pn_i, an inevitable => G, not Pr_i']
exit=1 target alone [T26c no Pc] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26c no E1] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26c no Pr_c] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26d-3 no E1] -> ['T26d H2, not G => Pr_i, not Pr_c']
exit=1 target alone [T29b no Pc] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29b no Pn_i] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29b no Pr_c] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [X T26d H2] -> ['T26d without H2: G, Pc, Pn_i, E1, not Pr_c']
exit=1 target alone [X T26d Pc] -> ['T26d Pc in r only: H2, Pn_i, E1, equivalence false']
exit=1 target alone [X T29c H2_s] -> ['T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d']
exit=1 target alone [W T26d] -> ['model T26d without H2']
exit=1 target alone [W T29c] -> ['model T29c']
exit=1 target alone [W H2-1] -> ['model H2, universal reading false']
exit=1 target alone [W H2-2] -> ['model H2, universal reading true']
exit=1 target alone [T26b-1 no (b_L4)] -> ['T26b Pc, Pn_i, an inevitable => G, not Pr_i']
exit=1 target alone [T26c no (b) in r] -> ['T26c Pc in r, E1, Pr_c in r => not Pr_i']
exit=1 target alone [T26d-3 no (b) in r] -> ['T26d H2, not G => Pr_i, not Pr_c']
exit=1 target alone [T29b no (b)] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [T29b (b) in r only] -> ['T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being']
exit=1 target alone [W T26d with a cycle] -> ['model T26d without H2']
exit=1 target alone [W T29c with a cycle] -> ['model T29c']
exit=1 target alone [encoding (b) by (b_L4)] -> ['encoding: (b) read off the suites iff no cycle']
exit=1 target alone [(b_L4) from (b) in r] -> ['(b) => (b_L4)']
exit=1 target alone [(b) from (b_s) in r] -> ['(b_s) => (b)']
exit=1 target alone [T19a no Pc] -> ['T19a Pr, Pc, E1 => not (b)']
exit=1 target alone [X (b_L4) from (b)] -> ['(b_L4) without (b)']
exit=1 target alone [X T19b with (b)] -> ['T19b with a cycle: Pr, Pc, E1']
exit=1 target alone [W necessitarian 1 cut] -> ['model of the necessitarian, cycle: (b) false, G and H2_s true']
exit=1 target alone [W necessitarian 2 cut] -> ['model of the necessitarian, cycle: Pr_c true, G false']
exit=1 target alone [W inevitable cycle cut] -> ['model of an inevitable cycle: L4 without (b_L4)']
mutants: 89 ; checks: 73 ; checks without a mutant: []
exit=0
```

Résultat (`python3 -I check_canonical.py check_m2.py`) :

```text
two names: 177147 Omega, 144 worlds ; with a model: 21568, under Acyc: 20416
three names: 531441 Omega, 3375 worlds ; with a model: 123584, under Acyc: 101760
ok   K1 Acyc outside: Omega has no model iff one of the four cases [two names]: count=155579 bad=[] ; in one case alone: {1: 26960, 2: 2048, 3: 4896, 4: 18096}
ok   K1 Acyc outside: Omega has no model iff one of the four cases [three names]: count=407857 bad=[] ; in one case alone: {1: 2880, 2: 27648, 3: 87112, 4: 20160}
ok   K2 Acyc admitted: Omega has no model iff one of the five cases [two names]: count=156731 bad=[] ; in one case alone: {1: 25520, 2: 2048, 3: 3456, 4: 16656, 5: 1152}
ok   K2 Acyc admitted: Omega has no model iff one of the five cases [three names]: count=429681 bad=[] ; in one case alone: {1: 2880, 2: 21504, 3: 49536, 4: 17568, 5: 21824}
ok   K3 Omega with a model: the canonical one is of the socle, E1, Omega [two names]: count=21568 bad=[]
ok   K3 Omega with a model: the canonical one is of the socle, E1, Omega [three names]: count=123584 bad=[]
ok   K4 the canonical model has no cycle iff Omega has a model under Acyc [two names]: count=21568 bad=[] ; with a cycle: 1152
ok   K4 the canonical model has no cycle iff Omega has a model under Acyc [three names]: count=123584 bad=[] ; with a cycle: 21824
ok   C Cause(a, b), Cause(b, a): (b) false in every model of the socle [two names]: count=8 bad=[]
ok   C Cause(a, b), Cause(b, a): (b) false in every model of the socle [three names]: count=654 bad=[]
ok   D couples of Omega without a cycle: reduced model, (b) and (b_s) true [two names]: count=192 bad=[]
ok   D couples of Omega without a cycle: reduced model, (b) and (b_s) true [three names]: count=12465 bad=[]
ok   E1 Acyc admitted: no model for Omega with Cause(a, b), Cause(b, a) [two names]: count=107163 bad=[]
ok   E1 Acyc admitted: no model for Omega with Cause(a, b), Cause(b, a) [three names]: count=158193 bad=[]
ok   E2 Acyc admitted: Omega with a model has one with (b) and (b_s) true [two names]: count=20416 bad=[]
ok   E2 Acyc admitted: Omega with a model has one with (b) and (b_s) true [three names]: count=101760 bad=[]
ok   F Acyc outside: a satisfiable Omega forces not (b) iff its couples form a cycle [two names]: count=21568 bad=[] ; forced: 1152
ok   F Acyc outside: a satisfiable Omega forces not (b) iff its couples form a cycle [three names]: count=123584 bad=[] ; forced: 21824
checks failed: 0
exit=0
```

Mutants (`python3 -I check_canonical.py check_m2.py --all-mutants`) :

```text
exit=1 target alone [K1 without case 1]
exit=1 target alone [K1 without case 2]
exit=1 target alone [K1 without case 3]
exit=1 target alone [K1 without case 4]
exit=1 target alone [K1 with case 5]
exit=1 target alone [K2 without case 5]
exit=1 target alone [K3 without d]
exit=1 target alone [K3 without the effects in D[s]]
exit=1 target alone [K4 with a cause of d]
exit=1 target alone [C one of the two only]
exit=1 target alone [D relation not reduced]
exit=1 target alone [D without the added object]
exit=1 target alone [D couples with a cycle]
exit=1 target alone [E1 Acyc outside]
exit=1 target alone [E2 Acyc outside]
exit=1 target alone [E2 without the added object]
exit=1 target alone [F cycles of length 2 only]
mutants: 17 ; checks: 9 ; checks without a mutant: []
exit=0
```

`check_m2_hyp.py` :

```python
"""check_m2.py with Acyc outside the socle: FE, irreflexivity, rigidity only.

Reads check_m2.py (argv[1]) and reuses its encoding, its checks, its written
models, its constructions and its mutants. Changes: a model of the socle may
have a cycle in a situation; (b) and (b_L4) go back in the antecedents where
the notes state them, no longer true in every finite model; checks on cycles
are added. Size (4, 2) is left out (43 million models without Acyc).
Usage: check_m2_hyp.py check_m2.py [--mutant NAME | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails its target alone, and every check has a mutant).
"""
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor

ns = {"__name__": "m2"}
exec(compile(open(sys.argv[1]).read(), "check_m2", "exec"), ns)
Model, bits, M, Q = ns["Model"], ns["bits"], ns["M"], ns["Q"]
ALL, EX, WRITTEN = ns["ALL"], ns["EX"], ns["WRITTEN"]
MUTANTS = ns["MUTANTS"]
ns["socle_ok"] = lambda s, socle="": s.irreflexive and s.fe
ns["SIZES"] = tuple(z for z in ns["SIZES"] if z != (4, 2))

T26B = "T26b Pc, Pn_i, an inevitable => G, not Pr_i"
T26C = "T26c Pc in r, E1, Pr_c in r => not Pr_i"
T26D = "T26d H2, not G => Pr_i, not Pr_c"
T29B = "T29b Pr_c, Pc, Pn_i => contingents linked to a necessary being"
X_H2 = "T26d without H2: G, Pc, Pn_i, E1, not Pr_c"
X_PC = "T26d Pc in r only: H2, Pn_i, E1, equivalence false"
X_29 = "T29c converse: Pr_c, Pc, Pn_i, G, H2_s, not H2_d"


def b_L4(m):
    """An inevitable that depends on something is linked, by a finite suite,
    to a thing that depends on nothing."""
    return all(any(not s.cause[y] for y in bits(s.anc[x]))
               for s in m.S for x in bits(m.inter) if s.cause[x])


def b_by_suites(m):
    """(b) read off the suites: none has more terms than there are objects."""
    def endless(s, x, left):
        return left == 0 or any(endless(s, y, left - 1)
                                for y in bits(s.cause[x]))
    return not any(endless(s, x, m.n) for s in m.S for x in range(m.n))


Model.bL4 = property(b_L4)
Model.b_r = property(lambda m: m.S[0].acyclic)

STATED = {T26B: lambda m: m.bL4, T26C: lambda m: m.b_r,
          T26D: lambda m: m.b_r, T29B: lambda m: m.b}
STATED_EX = {X_H2: lambda m: m.b, X_PC: lambda m: m.b_r,
             X_29: lambda m: m.b}


def both(f, g):
    return lambda m: f(m) and g(m)


OLD = {name: ALL[name][0] for name in STATED}
for name, hyp in STATED.items():
    ALL[name] = (both(OLD[name], hyp), ALL[name][1])
for name, hyp in STATED_EX.items():
    EX[name] = both(EX[name], hyp)
for name, (target, kind, new) in list(MUTANTS.items()):
    hyp = STATED.get(target) or STATED_EX.get(target)
    if hyp:
        MUTANTS[name] = (target, kind, both(new, hyp))

ALL.update({
    "encoding: (b) read off the suites iff no cycle": (
        lambda m: any(s.caused for s in m.S),
        lambda m: b_by_suites(m) == m.b),
    "(b) => (b_L4)": (
        lambda m: m.b and any(s.cause[x] for s in m.S for x in bits(m.inter)),
        lambda m: m.bL4),
    "(b_s) => (b)": (
        lambda m: m.bs and any(s.caused for s in m.S), lambda m: m.b),
    "T19a Pr, Pc, E1 => not (b)": (
        lambda m: m.Pr and m.Pc and m.E1, lambda m: not m.b),
})
EX.update({
    "(b_L4) without (b)": lambda m: m.inev and m.bL4 and not m.b,
    "T19b with a cycle: Pr, Pc, E1": lambda m: m.Pr and m.Pc and m.E1,
})
for name, extra in (("model T26d without H2", " b"),
                    ("model T29c", " b"),
                    ("model H2, universal reading false", " b"),
                    ("model H2, universal reading true", " b")):
    WRITTEN[name] = (*WRITTEN[name][:3], WRITTEN[name][3] + extra)
for name in ("W T26d", "W T29c", "W H2-1", "W H2-2"):
    target, kind, spec = MUTANTS[name]
    MUTANTS[name] = (target, kind, (*spec[:3], spec[3] + " b"))
WRITTEN.update({
    "model of the necessitarian, cycle: (b) false, G and H2_s true": (
        "gab", ("gab", "g"), ("ga ab ba", ""),
        "not-b not-b_r bL4 G E1 Pc Pni Prc H2s not-Pri"),
    "model of the necessitarian, cycle: Pr_c true, G false": (
        "ab", ("ab", ""), ("ab ba", ""), "not-b Prc E1 Pc Pni not-G"),
    "model of an inevitable cycle: L4 without (b_L4)": (
        "ab", ("ab",), ("ab ba",), "not-bL4 inev Pc Pni E1 not-G Pri"),
})
MUTANTS.update({
    "T26b-1 no (b_L4)": (T26B, *M(OLD[T26B])),
    "T26c no (b) in r": (T26C, *M(OLD[T26C])),
    "T26d-3 no (b) in r": (T26D, *M(OLD[T26D])),
    "T29b no (b)": (T29B, *M(OLD[T29B])),
    "T29b (b) in r only": (T29B, *M(both(OLD[T29B], lambda m: m.b_r))),
    "W T26d with a cycle": ("model T26d without H2", "spec", (
        "gvab", ("gvab", "g"), ("ab ba", ""),
        "G Pc Pni E1 not-Prc not-H2d not-H2s b")),
    "W T29c with a cycle": ("model T29c", "spec", (
        "gwc", ("gwc", "g"), ("gw wc cw", ""),
        "Prc Pc Pni G E1 H2s not-H2d b")),
    "encoding (b) by (b_L4)": (
        "encoding: (b) read off the suites iff no cycle",
        *Q(lambda m: b_by_suites(m) == m.bL4)),
    "(b_L4) from (b) in r": ("(b) => (b_L4)", *M(lambda m: m.b_r)),
    "(b) from (b_s) in r": ("(b_s) => (b)", *M(lambda m: m.bs_r)),
    "T19a no Pc": ("T19a Pr, Pc, E1 => not (b)",
                   *M(lambda m: m.Pr and m.E1)),
    "X (b_L4) from (b)": ("(b_L4) without (b)", *M(
        lambda m: m.inev and not m.bL4 and m.b)),
    "X T19b with (b)": ("T19b with a cycle: Pr, Pc, E1", *M(
        lambda m: m.Pr and m.Pc and m.E1 and m.b)),
    "W necessitarian 1 cut": (
        "model of the necessitarian, cycle: (b) false, G and H2_s true",
        "spec", ("gab", ("gab", "g"), ("ga ab", ""),
                 "not-b not-b_r bL4 G E1 Pc Pni Prc H2s not-Pri")),
    "W necessitarian 2 cut": (
        "model of the necessitarian, cycle: Pr_c true, G false", "spec",
        ("ab", ("ab", ""), ("ab", ""), "not-b Prc E1 Pc Pni not-G")),
    "W inevitable cycle cut": (
        "model of an inevitable cycle: L4 without (b_L4)", "spec",
        ("ab", ("ab",), ("ab",), "not-bL4 inev Pc Pni E1 not-G Pri")),
})


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(10) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] -> {failed} {err[-300:]}", flush=True)
    names = (list(ALL) + list(EX) + list(WRITTEN) + list(ns["CONSTRUCTIONS"])
             + ["T24a Cause(a, b), not E(a') => not Pc",
                "T24c canonical model with Pc everywhere",
                "T30c2 base of F(a) without Loi_n",
                "T30 base {U, ...} of Cause(g, c)"])
    targets = {t for t, _k, _n in MUTANTS.values()}
    missing = [n for n in names if n not in targets]
    print(f"mutants: {len(MUTANTS)} ; checks: {len(names)} ; "
          f"checks without a mutant: {missing}")
    return 1 if status or missing else 0


if sys.argv[2:3] == ["--all-mutants"]:
    sys.exit(all_mutants())
sys.exit(ns["run"](sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

`check_canonical.py` :

```python
"""Lemma of the canonical model, with four and five cases, and T18 (c) to (e).

Reuses Sit and situations of check_m2.py (argv[1]). Omega runs over every set
of literals, each atom absent, asserted or denied, on two families of atoms:
  two names: E, F, Cause and = on every pair, a = a and Cause(a, a) included;
  three names: E, Cause on distinct names, = (cycles of length 3 included).
Omega has a model iff it has one whose objects are the named ones: every
situation with as many objects as names, and every reference, are enumerated.
Usage: check_canonical.py check_m2.py [--mutant NAME | --all-mutants]
Exit code 0 iff every check passes (--all-mutants: iff each mutant exits 1
and fails its target alone).
"""
import itertools
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor

ns = {"__name__": "m2"}
exec(compile(open(sys.argv[1]).read(), "check_m2", "exec"), ns)
Sit, bits = ns["Sit"], ns["bits"]
ns["socle_ok"] = lambda s, socle="": s.irreflexive and s.fe
ALL_CASES = (1, 2, 3, 4, 5)


class Family:
    def __init__(self, n, atoms):
        self.n, self.atoms = n, atoms
        self.pow = [3 ** i for i in range(len(atoms))]
        self.worlds = [(s, F, ref) for s in ns["situations"](n)
                       for F in (range(1 << n) if ("F", 0) in atoms else (0,))
                       for ref in itertools.product(range(n), repeat=n)]
        self.sat = self.closure(self.worlds)
        self.sat_acyc = self.closure(w for w in self.worlds if w[0].acyclic)

    def values(self, s, F, ref):
        def value(a):
            if a[0] == "E":
                return s.D >> ref[a[1]] & 1
            if a[0] == "F":
                return F >> ref[a[1]] & 1
            if a[0] == "C":
                return s.cause[ref[a[2]]] >> ref[a[1]] & 1
            return ref[a[1]] == ref[a[2]]
        return [bool(value(a)) for a in self.atoms]

    def closure(self, worlds):
        """Bytearray over base-3 codes: has Omega a model among worlds?"""
        table = bytearray(3 ** len(self.atoms))
        for w in worlds:
            table[sum(p * (1 if v else 2)
                      for p, v in zip(self.pow, self.values(*w)))] = 1
        for p in self.pow:
            for code in range(len(table)):
                if not code // p % 3 and (table[code + p]
                                          or table[code + 2 * p]):
                    table[code] = 1
        return table

    def omegas(self):
        for code in range(len(self.sat)):
            yield code, [code // p % 3 for p in self.pow]

    def split(self, signs):
        pos = [a for a, v in zip(self.atoms, signs) if v == 1]
        neg = [a for a, v in zip(self.atoms, signs) if v == 2]
        return pos, neg


def classes(n, pos):
    cls = list(range(n))
    for a in pos:
        if a[0] == "I":
            old, new = cls[a[2]], cls[a[1]]
            cls = [new if c == old else c for c in cls]
    return cls


def cyclic(couples):
    left = set(couples)
    while left:
        effects = {x for _y, x in left}
        keep = {(y, x) for y, x in left if y in effects}
        if keep == left:
            return True
        left = keep
    return False


def failing(n, pos, neg):
    """The cases of the lemma met by Omega."""
    cls = classes(n, pos)
    on = lambda a: (a[0], *(cls[t] for t in a[1:]))
    asserted = {on(a) for a in pos if a[0] != "I"}
    found = set()
    if any(a[0] == "I" and cls[a[1]] == cls[a[2]] for a in neg):
        found.add(1)
    if any(a[0] != "I" and on(a) in asserted for a in neg):
        found.add(2)
    couples = [(cls[a[1]], cls[a[2]]) for a in pos if a[0] == "C"]
    if any(a[0] == "E" and cls[a[1]] == x for a in neg for _y, x in couples):
        found.add(3)
    if any(y == x for y, x in couples):
        found.add(4)
    if cyclic([(y, x) for y, x in couples if y != x]):
        found.add(5)
    return found


def canonical(n, pos, drop="", supplement=False):
    """Situation s of the canonical model, extension of F, classes. Object n
    is d. supplement: an uncaused object, cause of each effect of which no
    cause exists in s (T18 (d), for the variants of (b))."""
    cls = classes(n, pos)
    size = n + 2
    cause, F, D = [0] * size, 0, 0 if drop == "d" else 1 << n
    for a in pos:
        if a[0] == "E":
            D |= 1 << cls[a[1]]
        elif a[0] == "F":
            F |= 1 << cls[a[1]]
        elif a[0] == "C":
            cause[cls[a[2]]] |= 1 << cls[a[1]]
            if drop != "effects":
                D |= 1 << cls[a[2]]
    if supplement:
        for x in range(n):
            if cause[x] and not cause[x] & D:
                cause[x] |= 1 << n + 1
        D |= 1 << n + 1
    return Sit(size, D, cause), F, cls


def holds(fam, signs, s, F, ref):
    return all(v == 0 or t == (v == 1)
               for v, t in zip(signs, fam.values(s, F, ref)))


CHECKS, MUTANTS = {}, {}


def check(name, *mutants):
    def add(f):
        CHECKS[name] = f
        MUTANTS.update({f"{name.split()[0]} {m}": (name, m) for m in mutants})
        return f
    return add


def lemma(fam, table, cases):
    count, bad, alone = 0, [], dict.fromkeys(cases, 0)
    for code, signs in fam.omegas():
        found = failing(fam.n, *fam.split(signs)) & set(cases)
        count += not table[code]
        if len(found) == 1:
            alone[min(found)] += 1
        if bool(found) == bool(table[code]):
            bad.append(signs)
    return count, bad[:1], f" ; in one case alone: {alone}"


@check("K1 Acyc outside: Omega has no model iff one of the four cases",
       "without case 1", "without case 2", "without case 3",
       "without case 4", "with case 5")
def k1(fam, mut):
    cases = set(ALL_CASES[:4])
    if mut:
        cases ^= {int(mut[-1])}
    return lemma(fam, fam.sat, sorted(cases))


@check("K2 Acyc admitted: Omega has no model iff one of the five cases",
       "without case 5")
def k2(fam, mut):
    return lemma(fam, fam.sat_acyc, ALL_CASES[:4 if mut else 5])


@check("K3 Omega with a model: the canonical one is of the socle, E1, Omega",
       "without d", "without the effects in D[s]")
def k3(fam, mut):
    count, bad = 0, []
    drop = {"without d": "d",
            "without the effects in D[s]": "effects"}.get(mut, "")
    for code, signs in fam.omegas():
        if fam.sat[code]:
            count += 1
            s, F, cls = canonical(fam.n, fam.split(signs)[0], drop)
            if not (s.irreflexive and s.fe and s.D
                    and holds(fam, signs, s, F, cls)):
                bad.append(signs)
    return count, bad[:1], ""


@check("K4 the canonical model has no cycle iff Omega has a model under Acyc",
       "with a cause of d")
def k4(fam, mut):
    count, bad, cycles = 0, [], 0
    for code, signs in fam.omegas():
        if fam.sat[code]:
            count += 1
            s = canonical(fam.n, fam.split(signs)[0])[0]
            if mut and s.caused:
                x = bits(s.caused)[0]
                s = Sit(fam.n + 2, s.D, [c | (1 << fam.n if i == x else 0)
                                         | (1 << x if i == fam.n else 0)
                                         for i, c in enumerate(s.cause)])
            cycles += not s.acyclic
            if s.acyclic != bool(fam.sat_acyc[code]):
                bad.append(signs)
    return count, bad[:1], f" ; with a cycle: {cycles}"


def both_ways(pos):
    return any(a[0] == "C" and ("C", a[2], a[1]) in pos for a in pos)


@check("C Cause(a, b), Cause(b, a): (b) false in every model of the socle",
       "one of the two only")
def c18(fam, mut):
    count, bad = 0, []
    for w in fam.worlds:
        pos = [a for a, v in zip(fam.atoms, fam.values(*w)) if v]
        if any(a[0] == "C" for a in pos) if mut else both_ways(pos):
            count += 1
            if w[0].acyclic:
                bad.append(w[0].cause)
    return count, bad[:1], ""


def reductions(fam):
    """Every world, every set P of its true statements of cause: the largest
    Omega true there whose positive statements of cause are P."""
    for s, F, ref in fam.worlds:
        true = fam.values(s, F, ref)
        causes = [i for i, a in enumerate(fam.atoms)
                  if a[0] == "C" and true[i]]
        for r in range(len(causes) + 1):
            for P in itertools.combinations(causes, r):
                signs = [0 if i in causes and i not in P else 1 if v else 2
                         for i, v in enumerate(true)]
                couples = {(ref[fam.atoms[i][1]], ref[fam.atoms[i][2]])
                           for i in P}
                yield s, F, ref, signs, couples


@check("D couples of Omega without a cycle: reduced model, (b) and (b_s) true",
       "relation not reduced", "without the added object",
       "couples with a cycle")
def d18(fam, mut):
    count, bad = 0, []
    for s, F, ref, signs, couples in reductions(fam):
        if cyclic(couples) and mut != "couples with a cycle":
            continue
        count += 1
        cause = [0] * (fam.n + 1)
        for y, x in couples:
            cause[x] |= 1 << y
        if mut == "relation not reduced":
            cause = list(s.cause) + [0]
        cut = Sit(fam.n + 1, s.D, cause)
        D = s.D
        for x in range(fam.n):
            if cause[x] and not cause[x] & s.D:
                cause[x] |= 1 << fam.n
                D |= 1 << fam.n
        plus = cut if mut == "without the added object" else Sit(
            fam.n + 1, D, cause)
        ok = (cut.fe and cut.irreflexive and cut.acyclic
              and holds(fam, signs, cut, F, ref)
              and plus.fe and plus.irreflexive and plus.bs
              and holds(fam, signs, plus, F, ref))
        if not ok:
            bad.append((signs, s.D, s.cause, ref))
    return count, bad[:1], ""


@check("E1 Acyc admitted: no model for Omega with Cause(a, b), Cause(b, a)",
       "Acyc outside")
def e1(fam, mut):
    count, bad = 0, []
    for code, signs in fam.omegas():
        if both_ways(fam.split(signs)[0]):
            count += 1
            if (fam.sat if mut else fam.sat_acyc)[code]:
                bad.append(signs)
    return count, bad[:1], ""


@check("E2 Acyc admitted: Omega with a model has one with (b) and (b_s) true",
       "Acyc outside", "without the added object")
def e2(fam, mut):
    count, bad = 0, []
    table = fam.sat if mut == "Acyc outside" else fam.sat_acyc
    for code, signs in fam.omegas():
        if table[code]:
            count += 1
            s, F, cls = canonical(fam.n, fam.split(signs)[0], supplement=(
                mut != "without the added object"))
            if not (s.fe and s.irreflexive and s.D and s.acyclic and s.bs
                    and holds(fam, signs, s, F, cls)):
                bad.append(signs)
    return count, bad[:1], ""


@check("F Acyc outside: a satisfiable Omega forces not (b) iff its couples "
       "form a cycle", "cycles of length 2 only")
def f18(fam, mut):
    count, bad, forced = 0, [], 0
    for code, signs in fam.omegas():
        if fam.sat[code]:
            count += 1
            pos = fam.split(signs)[0]
            cls = classes(fam.n, pos)
            pairs = {(cls[a[1]], cls[a[2]]) for a in pos if a[0] == "C"}
            cycle = (any((x, y) in pairs for y, x in pairs) if mut
                     else cyclic(pairs))
            forced += not fam.sat_acyc[code]
            if cycle == bool(fam.sat_acyc[code]):
                bad.append(signs)
    return count, bad[:1], f" ; forced: {forced}"


def families():
    two, three = range(2), range(3)
    return {
        "two names": Family(2, [("E", t) for t in two]
                            + [("F", t) for t in two]
                            + [("C", t, u) for t in two for u in two]
                            + [("I", 0, 0), ("I", 1, 1), ("I", 0, 1)]),
        "three names": Family(3, [("E", t) for t in three]
                              + [("C", t, u) for t, u
                                 in itertools.permutations(three, 2)]
                              + [("I", t, u) for t, u
                                 in itertools.combinations(three, 2)]),
    }


def main(mutant=None):
    target, option = MUTANTS[mutant] if mutant else (None, None)
    failed = []
    fams = families()
    for label, fam in fams.items():
        print(f"{label}: {len(fam.sat)} Omega, {len(fam.worlds)} worlds ; "
              f"with a model: {sum(fam.sat)}, under Acyc: "
              f"{sum(fam.sat_acyc)}")
    for name, f in CHECKS.items():
        for label, fam in fams.items():
            count, bad, note = f(fam, option if name == target else None)
            ok = count > 0 and not bad
            if not ok and name not in failed:
                failed.append(name)
            print(f"{'ok  ' if ok else 'FAIL'} {name} [{label}]: "
                  f"count={count} bad={bad}{note}")
    print(f"checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = [c for c in CHECKS if c not in {t for t, _m in
                                              MUTANTS.values()}]
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {missing}")
    return 1 if status or missing else 0


if sys.argv[2:3] == ["--all-mutants"]:
    sys.exit(all_mutants())
sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

## M3, premier tour (2026-12-23)

Contrôles du vérificateur sur le brouillon de M3 (commit af8ddc0) : L10, L11, T31 à T39 ([m3-resultats](../modules/m3/resultats.md)). Verdicts : [vérificateur, premier tour](../modules/m3/tour1/verificateur.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule.

Règles communes. Chaque contrôle compte les cas où son antécédent est vrai (`count`) et échoue si ce nombre est nul. Pour un contrôle de témoins, `count` est le nombre de clauses vérifiées. Chaque mutant modifie un seul contrôle (prémisse retirée, sens changé, modèle altéré), tourne dans son propre processus, et doit sortir en 1 avec ce contrôle pour seul échec.

| Commande | Code | Résultat | Durée |
|---|---|---|---|
| `python3 -I check_m3.py` | 0 | 39 contrôles, 0 échec | 5 s |
| `python3 -I check_m3.py --all-mutants` | 0 | 66 mutants, tous en 1, cible seule | 45 s |
| `python3 -I check_m3_infinite.py` | 0 | 17 contrôles, 0 échec | 30 s |
| `python3 -I check_m3_infinite.py --all-mutants` | 0 | 20 mutants, tous en 1, cible seule | 90 s |
| `python3 -I check_canonical.py check_m2.py` | 0 | 9 contrôles sur deux familles, 0 échec | |
| `python3 -I check_canonical.py check_m2.py --all-mutants` | 0 | 17 mutants, tous en 1, cible seule | |

Les deux dernières lignes repassent, sans les modifier, les scripts de la section M2, pour T18 (c), T18 (e) et le nombre de cas du lemme du modèle canonique : quatre sans Acyc, cinq avec.

Encodage. Un modèle du socle vérifie FE et l'irréflexivité de D4 ; Acyc n'est exigée que là où un contrôle la nomme. Une cause peut être hors du domaine. (b) est calculée sur les suites de causes, non remplacée par l'absence de cycle ; (b_s) suit la lecture R1. Les noms sont rigides : les objets servent de noms.

Bornes de `check_m3.py` : trois objets, trois instants, soit 41 704 situations datées. Pour les énoncés sur plusieurs situations, une seconde situation au plus, prise sans temps parmi 125 : seuls son domaine et ses causes comptent (5 254 704 modèles). Exceptions : L10 et T31 (b), α, à deux objets ; T35 à deux noms et quatre instants ; T36 (c) à chaînes de trois causes ; T38 (b) jusqu'à cinq objets `e`, au lieu d'un nombre quelconque.

Par troncature, `check_m3_infinite.py` : un temps est une suite d'au plus trois blocs (un instant ; les `1/n` ; les entiers négatifs, en premier seulement). Un quantificateur sur les instants, placé sous `d` autres, parcourt les `5 × 3^d` premiers termes de chaque bloc infini : un instant sans prédécesseur dans son échantillon en trouve un dans le suivant. « Durée non bornée » veut dire « dépasse chaque entier jusqu'à 39 » (19 pour le contrôle « d'un instant, donc de tous »).

Ce que les mutants apprennent de plus :

- L10 : si `Avant` entre dans les bases de D18, dater change la valeur de `G` dans 94 cas sur 3 910 ; si `Avec` y entre, dans 495. D'où la réserve sur D23 ;
- T33 (a) : « PI_n(t) pour tout `t` entraîne PI_s » passe, ce qui réfute « aucune réciproque ne vaut » ; limitée au dernier instant, elle échoue dans 28 cas sur 112, le premier étant le temps des `1/n` et de `0`, contre-modèle de la note ;
- T37 (a) : 1 475 838 cas au sens (1), dont 504 sans cycle et avec Pc, tous à domaine vide.

Ce qu'aucun de ces scripts ne contrôle :

- la généralité en `Ω`, en 𝒱 et en Θ, au-delà des bornes ; T31 (c), sauf la construction β ; L10 (b) ; L11 (c) ; la conséquence de T35 sur les observations admises ;
- les récurrences de T36 (c) à (e) pour toute longueur, et la négation de (b) dans les modèles infinis de T36 ;
- une implication dont MC_t, MC_d ou MC_c1 est prémisse, par le fini : elles y sont vraies d'office ;
- les ordres sans durée réelle, et les candidates D21 (b) et (d).

### `check_m3.py` : modèles datés finis (vérificateur)

```python
"""Bounded checks of M3 (L10, L11, T31 to T39) on finite dated models.

Usage: check_m3.py [--mutant NAME | --all-mutants]
"""
import itertools
import subprocess
import sys
from collections import Counter, namedtuple
from concurrent.futures import ThreadPoolExecutor
from functools import lru_cache

World = namedtuple("World", "n dom cause k pres")


def subsets(items):
    items = list(items)
    return [frozenset(c) for r in range(len(items) + 1)
            for c in itertools.combinations(items, r)]


@lru_cache(None)
def static_worlds(n):
    return [(dom, cause) for dom in subsets(range(n))
            for cause in subsets((y, x) for x in dom for y in range(n)
                                 if y != x)]


@lru_cache(None)
def dated_worlds(n, kmax):
    out = []
    for dom, cause in static_worlds(n):
        for k in range(kmax + 1):
            choices = [subsets(range(k)) if x in dom else [frozenset()]
                       for x in range(n)]
            for pres in itertools.product(*choices):
                out.append(World(n, dom, cause, k, pres))
    return out


def causes(w, x):
    return {y for y, z in w.cause if z == x}


def timed(w):
    return {x for x in w.dom if w.pres[x]}


def out_of_time(w):
    return set(w.dom) - timed(w)


def begun(w, i):
    if i == 1:
        return {x for x in timed(w) if any(
            all(u not in w.pres[x] for u in range(t)) for t in w.pres[x])}
    return {x for x in timed(w)
            if any(all(t < u for u in w.pres[x]) for t in range(w.k))}


def before(w, x, y):
    return bool(w.pres[x] and w.pres[y]) and all(
        t < u for t in w.pres[x] for u in w.pres[y])


def together(w, x, y):
    return bool(w.pres[x] & w.pres[y])


def occupied(w):
    return {t for p in w.pres for t in p}


def theses(w):
    occ, inst = occupied(w), range(w.k)
    first = any(all(not u < t for u in inst) for t in inst)
    return {
        "MC_t": first,
        "MC_v": any(all(t < u for u in occ) for t in inst),
        "MC_p": any(all(u not in occ for u in range(t)) for t in occ),
        "MC_c1": timed(w) <= begun(w, 1),
        "MC_c2": timed(w) <= begun(w, 2),
    }


def com(w, i):
    return all(causes(w, x) for x in begun(w, i))


def deb(w, i):
    return set(w.dom) <= begun(w, i)


def prec(w, forced=False):
    for y, x in w.cause:
        if w.pres[x] and w.pres[y]:
            if not any(all(t < u for u in w.pres[x]) for t in w.pres[y]):
                return False
        elif forced:
            return False
    return True


@lru_cache(None)
def acyclic(cause):
    reach = set(cause)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return all(a != b for a, b in reach)
        reach |= more


@lru_cache(None)
def b_holds(n, cause):
    def longest(path):
        if len(path) > n + 1:
            return True
        return any(longest(path + [y]) for y, z in cause if z == path[-1])
    return not any(longest([x]) for x in range(n))


@lru_cache(None)
def b_s_holds(n, dom, cause):
    inner = frozenset((y, x) for y, x in cause if y in dom and x in dom)
    ends = all(any(y in dom for y, z in cause if z == x)
               for x in dom if any(z == x for _y, z in cause))
    return ends and b_holds(n, inner)


def pc(dom, cause):
    return all(y in dom for y, _x in cause)


def pc_m(w):
    return all(y in w.dom and (not w.pres[y] or w.pres[x] <= w.pres[y])
               for y, x in w.cause)


def inevitable(statics):
    return frozenset.intersection(*[d for d, _c in statics])


def necessary(statics):
    return {x for x in inevitable(statics)
            if not any(z == x for _d, c in statics for _y, z in c)}


def pn_i(statics):
    somewhere = frozenset.union(*[d for d, _c in statics])
    return all(len({(y, x) in c for _d, c in statics}) == 1
               for x in inevitable(statics) for y in somewhere if y != x)


CHECKS, MUTANTS = {}, {}


def check(name, **mutants):
    def add(f):
        CHECKS[name] = f
        for key, option in mutants.items():
            MUTANTS[f"{name} | {key}"] = (name, option)
        return f
    return add


def implication(models, ante, concl):
    count, bad, first = 0, 0, None
    for m, weight in models:
        if ante(m):
            count += weight
            if not concl(m):
                bad += weight
                first = first or m
    return count, bad, first


def worlds3():
    return ((w, 1) for w in dated_worlds(3, 3))


View = namedtuple("View", "dom cause beg1 beg2 timed precf")


@lru_cache(None)
def pairs():
    views = Counter()
    for w in dated_worlds(3, 3):
        views[View(w.dom, w.cause, frozenset(begun(w, 1)),
                   frozenset(begun(w, 2)), frozenset(timed(w)),
                   prec(w, True))] += 1
    small = [(v, m) for v, m in views.items()]
    others = [None] + static_worlds(3)
    out = []
    for v, m in small:
        for o in others:
            st = ((v.dom, v.cause),) + ((o,) if o else ())
            out.append((v, st, m))
    return out


Facts = namedtuple("Facts", "inev nec pni pc_all")


@lru_cache(None)
def facts(st):
    return Facts(inevitable(st), necessary(st), pn_i(st),
                 all(pc(d, c) for d, c in st))


def pair_implication(ante, concl):
    count = bad = acyc = 0
    first = None
    for v, st, m in pairs():
        f = facts(st)
        if ante(v, f):
            count += m
            acyc += m * (acyclic(v.cause) and pc(v.dom, v.cause))
            if not concl(v, f):
                bad += m
                first = first or (v, st)
    return count, bad, first, f"acyclic with Pc: {acyc}"


def vcom(v, i):
    return all(any(z == x for _y, z in v.cause) for x in v[1 + i])


def vuncaused(v):
    return {x for x in v.dom if not any(z == x for _y, z in v.cause)}


@check("D21c: Avant drawn from instants is an interval order",
       one_side="drop second disjunct")
def d21c(mut):
    ps = [p for p in subsets(range(4)) if p]
    count = bad = 0
    first = None
    for a, b, c, d in itertools.product(ps, repeat=4):
        lt = lambda p, q: max(p) < min(q)
        if lt(a, b) and lt(c, d):
            count += 1
            if not (lt(a, d) or (not mut and lt(c, b))):
                bad += 1
                first = first or (a, b, c, d)
    return count, bad, first


@check("T33b: MC_v or MC_p in every non-empty finite time",
       no_v="MC_p alone", no_p="MC_v alone")
def t33b(mut):
    def concl(w):
        t = theses(w)
        return (t["MC_v"] and mut != "MC_p alone"
                or t["MC_p"] and mut != "MC_v alone")
    return implication(worlds3(), lambda w: w.k > 0, concl)


@check("T33d: in a finite time every timed thing has begun (1)",
       sense="2")
def t33d(mut):
    i = 2 if mut else 1
    return implication(worlds3(), lambda w: timed(w),
                       lambda w: theses(w)[f"MC_c{i}"])


@check("L11a: Acyc gives (b) on a finite domain", no_acyc="drop")
def l11a(mut):
    models = [(m, 1) for m in static_worlds(3)]
    return implication(models, lambda m: mut or acyclic(m[1]),
                       lambda m: b_holds(3, m[1]))


@check("L10: G keeps its value, dependence read on D18 bases",
       before_in_bases="before", together_in_bases="together")
def l10(mut):
    names = (0, 1)
    static = [("E", x) for x in names] + [("C", y, x) for y in names
                                          for x in names if x != y]
    dated = {None: [], "before": [("B", 0, 1), ("B", 1, 0)],
             "together": [("T", 0, 1)]}[mut]

    def true(atom, w, den):
        objs = [den[a] for a in atom[1:]]
        return {"E": lambda: objs[0] in w.dom,
                "C": lambda: tuple(objs) in w.cause,
                "B": lambda: before(w, *objs),
                "T": lambda: together(w, *objs)}[atom[0]]()
    table = [(w, den) for w in dated_worlds(2, 2)
             for den in itertools.product((0, 1), repeat=2)]

    def bases(x, atoms):
        found = []
        for m in subsets(a for a in atoms if a != ("E", x)):
            if len(m) > 2 or any(f <= m for f in found):
                continue
            if all(true(("E", x), w, den) for w, den in table
                   if all(true(a, w, den) for a in m)):
                found.append(m)
        return found
    base = {x: bases(x, static + dated) for x in names}

    def depends(w, x):
        return any(all(true(a, w, names) for a in m)
                   and any(y != x for a in m for y in a[1:])
                   for m in base[x])
    count = bad = 0
    first = None
    for w in dated_worlds(2, 2):
        for other in dated_worlds(2, 1):
            pair = (w, other)
            st = tuple((v.dom, v.cause) for v in pair)
            count += 1
            new = any(not any(depends(v, x) for v in pair)
                      for x in inevitable(st))
            if new != bool(necessary(st)):
                bad += 1
                first = first or pair
    return count, bad, first


def diagram(w, names):
    return {(k, x, y): v for x in names for y in names for k, v in
            (("E", x in w.dom), ("C", (x, y) in w.cause),
             ("B", before(w, x, y)), ("T", together(w, x, y)))}


@check("T31b alpha: observations and theses kept, G true",
       g_dated="g present at the first instant", g_partial="g in s only")
def alpha(mut):
    count = bad = 0
    first = None
    for w in dated_worlds(2, 3):
        for other in static_worlds(2):
            p = frozenset({0} if mut and "present" in mut and w.k else ())
            new = World(3, w.dom | {2}, w.cause, w.k, w.pres + (p,))
            o = (other[0] if mut == "g in s only" else other[0] | {2},
                 other[1])
            count += 1
            ok = (theses(new) == theses(w)
                  and diagram(new, (0, 1)) == diagram(w, (0, 1))
                  and 2 in necessary(((new.dom, new.cause), o)))
            if not ok:
                bad += 1
                first = first or (w, other)
    return count, bad, first


@check("T31b beta: an empty situation makes box not-G true",
       full="the situation added is a copy of s")
def beta(mut):
    count = bad = 0
    first = None
    for d, c in static_worlds(3):
        for other in static_worlds(3):
            added = (d, c) if mut else (frozenset(), frozenset())
            count += 1
            if necessary(((d, c), other, added)):
                bad += 1
                first = first or ((d, c), other)
    return count, bad, first


@check("T35 shortening: finite Theta kept, MC values as stated",
       no_dur="witnesses of Dur_q dropped",
       no_neg="witnesses of not-Avant dropped")
def shorten(mut):
    count = bad = 0
    first = None
    for gaps in [()] + [g for r in (1, 2, 3)
                        for g in itertools.product((1, 2), repeat=r)]:
        pos = [sum(gaps[:i]) for i in range(len(gaps) + 1)]
        ps = subsets(range(len(pos)))
        for pa, pb, use_dur in itertools.product(ps, ps, (True, False)):
            if not pa | pb:
                continue
            count += 1

            def lits(p):
                out = {}
                for x, y in itertools.product((0, 1), repeat=2):
                    out["B", x, y] = bool(p[x] and p[y]) and all(
                        t < u for t in p[x] for u in p[y])
                    out["T", x, y] = bool(p[x] & p[y])
                    for q in range(1, 7 if use_dur else 1):
                        out["D", x, y, q] = any(
                            pos[u] - pos[t] == q for t in p[x] for u in p[y])
                return out
            p = (pa, pb)
            old, keep = lits(p), set()
            for x in (0, 1):
                keep |= set(sorted(p[x])[:1])
            for key, val in old.items():
                x, y = key[1:3]
                if key[0] == "T" and val:
                    keep.add(min(p[x] & p[y]))
                if key[0] == "D" and val and mut != "witnesses of Dur_q dropped":
                    keep |= set(next((t, u) for t in p[x] for u in p[y]
                                     if pos[u] - pos[t] == key[3]))
                if (key[0] == "B" and not val and p[x] and p[y]
                        and mut != "witnesses of not-Avant dropped"):
                    keep |= set(next((t, u) for t in p[x] for u in p[y]
                                     if not t < u))
            q = tuple(frozenset(r & keep) for r in p)
            f = sorted(keep)

            def dated(extra):
                return World(2, frozenset({0, 1}), frozenset(),
                             len(f) + extra,
                             tuple(frozenset(f.index(t) + extra for t in r)
                                   for r in q))
            short = {"MC_t": True, "MC_v": False, "MC_p": True,
                     "MC_c1": True, "MC_c2": False}
            ok = (lits(q) == old and theses(dated(0)) == short
                  and theses(dated(1))["MC_v"] and theses(dated(1))["MC_c2"])
            if not ok:
                bad += 1
                first = first or (pos, p, use_dur)
    return count, bad, first


@check("T36c truncated: a chain of m causes under Prec_eps fills m*eps",
       no_eps="plain precedence")
def t36c(mut):
    count = bad = 0
    first = None
    m = 3
    for r in (2, 3, 4):
        for gaps in itertools.product((1, 2, 3), repeat=r):
            pos = [sum(gaps[:i]) for i in range(r + 1)]
            ps = [p for p in subsets(range(r + 1)) if p]
            for eps in (1, 2):
                need = 1 if mut else eps
                step = {p: [q for q in ps
                            if any(all(pos[u] - pos[t] >= need for u in p)
                                   for t in q)] for p in ps}
                for a in ps:
                    for b in step[a]:
                        for c in step[b]:
                            for d in step[c]:
                                count += 1
                                low = [min(pos[t] for t in p)
                                       for p in (a, b, c, d)]
                                ok = (pos[-1] - pos[0] >= m * eps and all(
                                    low[i + 1] <= low[i] - eps
                                    for i in range(m)))
                                if not ok:
                                    bad += 1
                                    first = first or (pos, eps, a, b, c, d)
    return count, bad, first


@check("T36d finite: E1, Pr_c, Prec_f give an uncaused inevitable",
       prec_only="drop", no_prc="noprc")
def t36d(mut):
    return pair_implication(
        lambda v, f: v.dom and (v.precf or mut == "drop")
        and (mut == "noprc" or not (vuncaused(v) - f.inev)),
        lambda v, f: vuncaused(v) & f.inev)


@check("T36d finite: with Pc everywhere and Pn_i, G", no_pni="pni",
       no_pc="pc")
def t36d_g(mut):
    return pair_implication(
        lambda v, f: v.dom and v.precf and not (vuncaused(v) - f.inev)
        and (mut == "pni" or f.pni) and (mut == "pc" or f.pc_all),
        lambda v, f: f.nec)


for I in (1, 2):
    @check(f"T37a_{I}: Com and Deb in one situation exclude G",
           no_deb="deb", no_com="com")
    def t37a(mut, i=I):
        return pair_implication(
            lambda v, f: (mut == "com" or vcom(v, i))
            and (mut == "deb" or v.dom <= v[1 + i]),
            lambda v, f: not f.nec)

    @check(f"T37b_{I}: Com and Deb_c give Pr_c", no_com="com", no_deb="deb")
    def t37b(mut, i=I):
        return pair_implication(
            lambda v, f: v.dom - f.inev and (mut == "com" or vcom(v, i))
            and (mut == "deb" or v.dom - f.inev <= v[1 + i]),
            lambda v, f: not (vuncaused(v) - f.inev))

    @check(f"T37b_{I}: with E1, Pc, (b), an uncaused inevitable",
           no_b="b", no_pc="pc")
    def t37b2(mut, i=I):
        return pair_implication(
            lambda v, f: v.dom and vcom(v, i) and v.dom - f.inev <= v[1 + i]
            and (mut == "pc" or pc(v.dom, v.cause))
            and (mut == "b" or b_holds(3, v.cause)),
            lambda v, f: vuncaused(v) & f.inev)

    @check(f"T37b_{I}: with Pc everywhere and Pn_i, G", no_pni="pni",
           no_pc="pc")
    def t37b3(mut, i=I):
        return pair_implication(
            lambda v, f: v.dom and vcom(v, i) and v.dom - f.inev <= v[1 + i]
            and pc(v.dom, v.cause) and b_holds(3, v.cause)
            and (mut == "pc" or f.pc_all) and (mut == "pni" or f.pni),
            lambda v, f: f.nec)

    @check(f"T37d_{I}: E1, Com, MC_c, Pc, (b): uncaused and out of time",
           **({"no_com": "com", "no_pc": "pc", "no_b": "b"} if I == 1 else
              {"no_com": "com", "no_pc": "pc", "no_b": "b", "no_mc": "mc"}))
    def t37d(mut, i=I):
        return implication(
            worlds3(),
            lambda w: w.dom and (mut == "com" or com(w, i))
            and (mut == "mc" or timed(w) <= begun(w, i))
            and (mut == "pc" or pc(w.dom, w.cause))
            and (mut == "b" or b_holds(3, w.cause)),
            lambda w: any(not causes(w, x) for x in out_of_time(w)))

    @check(f"T37e_{I}: G and Com: no necessary being has begun",
           no_com="com")
    def t37e(mut, i=I):
        return pair_implication(
            lambda v, f: f.nec and (mut or vcom(v, i)),
            lambda v, f: not (f.nec & v[1 + i]))

    @check(f"Cnt_{I} and Deb: no inevitable", no_deb="deb", no_cnt="cnt")
    def cnt1(mut, i=I):
        return pair_implication(
            lambda v, f: (mut == "cnt" or not (v[1 + i] & f.inev))
            and (mut == "deb" or v.dom <= v[1 + i]),
            lambda v, f: not f.inev)

    @check(f"Cnt_{I} and Pr_c give Com", no_cnt="cnt", no_prc="prc")
    def cnt2(mut, i=I):
        return pair_implication(
            lambda v, f: v[1 + i]
            and (mut == "cnt" or not (v[1 + i] & f.inev))
            and (mut == "prc" or not (vuncaused(v) - f.inev)),
            lambda v, f: vcom(v, i))


@check("T37e: under sense 1, finite time: necessary beings are out of time",
       sense="2")
def t37e_out(mut):
    i = 2 if mut else 1
    return pair_implication(lambda v, f: f.nec and vcom(v, i),
                            lambda v, f: not (f.nec & v.timed))


def first_occupants(w):
    occ = occupied(w)
    return [x for x in range(w.n) if occ and min(occ) in w.pres[x]]


@check("T37f: Com_1, Prec, Pc: first occupants have a cause out of time",
       no_com="com", no_prec="prec", no_pc="pc", sense2="sense")
def t37f(mut):
    return implication(
        worlds3(),
        lambda w: occupied(w)
        and (mut == "com" or com(w, 2 if mut == "sense" else 1))
        and (mut == "prec" or prec(w))
        and (mut == "pc" or pc(w.dom, w.cause)),
        lambda w: all(causes(w, x) & out_of_time(w)
                      for x in first_occupants(w)))


@check("T37f: Com_1, Prec_f and MC_p contradict each other",
       prec="weak", no_com="com")
def t37f2(mut):
    return implication(
        worlds3(), lambda w: occupied(w) and (mut == "com" or com(w, 1)),
        lambda w: not prec(w, mut != "weak"))


@check("T38b: finitely many absences do not refute Pc",
       dated_e="a present with e1")
def t38b(mut):
    count = bad = 0
    for n in range(3, 8):
        pres = [frozenset({0, 1} if mut else {0})] + [frozenset({1})] * (n - 1)
        w = World(n, frozenset(range(n)), frozenset({(0, 1)}), 2, tuple(pres))
        count += 1
        bad += not (all(not together(w, 0, e) for e in range(2, n))
                    and pc(w.dom, w.cause))
    return count, bad, None


@check("T38c: Cause(a, b) and Avant(a, b) refute Pc_m", overlap="weak")
def t38c(mut):
    return implication(
        worlds3(),
        lambda w: any(before(w, y, x) if not mut else
                      w.pres[y] and w.pres[x] and min(w.pres[y])
                      < min(w.pres[x]) for y, x in w.cause),
        lambda w: not pc_m(w))


@check("T38d: under D8 (b), a lost sole cause falsifies Pc and (b_s)",
       other_cause="drop")
def t38d(mut):
    count = bad = 0
    first = None
    for w in dated_worlds(3, 2):
        for y, x in w.cause:
            if causes(w, x) != {y} and not mut:
                continue
            for t in w.pres[x]:
                if y in timed(w) and t not in w.pres[y]:
                    now = frozenset(z for z in w.dom
                                    if not w.pres[z] or t in w.pres[z])
                    link = frozenset(c for c in w.cause if c[1] in now)
                    count += 1
                    if pc(now, link) or b_s_holds(3, now, link):
                        bad += 1
                        first = first or (w, t)
    return count, bad, first


@check("T39a: Prec excludes a cycle among timed things", no_prec="drop")
def t39a(mut):
    def inner(w):
        ti = timed(w)
        return frozenset(c for c in w.cause if set(c) <= ti)
    return implication(worlds3(), lambda w: inner(w) and (mut or prec(w)),
                       lambda w: acyclic(inner(w)))


@check("T39a: Prec_f gives Acyc and Pc", prec="weak")
def t39a2(mut):
    return implication(
        worlds3(), lambda w: w.cause and prec(w, not mut),
        lambda w: acyclic(w.cause) and pc(w.dom, w.cause))


def world(dom, cause, k, **pres):
    ids = "abgc"
    return World(4, frozenset(ids.index(x) for x in dom),
                 frozenset((ids.index(c[0]), ids.index(c[1])) for c in cause),
                 k, tuple(frozenset(pres.get(x, ())) for x in ids))


EMPTY = (frozenset(), frozenset())
A = frozenset({0})
TIMES = {"tau1": world("a", (), 1, a=[0]), "tau3": world("a", (), 2, a=[1])}


def witness(claims):
    failed = [text for text, value in claims if not value]
    return len(claims), len(failed), failed or None


@check("T31a, T32: finite rows and finite witnesses",
       tau3="a present at both instants")
def t31a(mut):
    t1, t3 = TIMES["tau1"], TIMES["tau3"]
    if mut:
        t3 = world("a", (), 2, a=[0, 1])
    keys = ("MC_t", "MC_v", "MC_p", "MC_c1", "MC_c2")
    row = lambda w: tuple(theses(w)[k] for k in keys)
    m1 = lambda w: ((w.dom, w.cause),)
    m2 = lambda w: ((w.dom, w.cause), EMPTY)
    return witness([
        ("tau1 row", row(t1) == (True, False, True, True, False)),
        ("tau3 row", row(t3) == (True,) * 5),
        ("model 1: G", necessary(m1(t1)) == A),
        ("model 2: no inevitable", not inevitable(m2(t1))),
        ("T32a", necessary(m1(t3)) == A and begun(t3, 1) == A == begun(t3, 2)),
        ("T32b sense 2", 0 not in begun(t1, 2) and not inevitable(m2(t1))),
        ("T32c", t1.pres[0] == {0} and not inevitable(m2(t1))),
        ("T32d", 0 not in t3.pres[0] and inevitable(m1(t3)) == A),
        ("T32e", necessary(m1(t1)) == A and 0 in timed(t1)),
        ("T33d (1) without (2)", 0 in begun(t1, 1) - begun(t1, 2))])


@check("T37 witnesses of (b), (c), (f)", timed_w="g present at 0")
def t37w(mut):
    g = [0] if mut else []
    r = world("gc", ("gc",), 2, g=g, c=[1])
    s = (r.dom, r.cause)
    with_g, without = (s, (frozenset({2}), frozenset())), (s, EMPTY)
    free = world("a", (), 1, a=[0])
    return witness([
        ("Com_1", com(r, 1)), ("Com_2", com(r, 2)),
        ("MC_c", all(theses(r)[k] for k in ("MC_c1", "MC_c2"))),
        ("Pc, (b), Prec", pc(*s) and b_holds(4, s[1]) and prec(r)),
        ("Deb_c", {3} == begun(r, 1) & begun(r, 2)),
        ("(b): G, Pn_i", necessary(with_g) == {2} and pn_i(with_g)),
        ("(c): no inevitable", not inevitable(without)),
        ("(f): Com_2, Prec, MC_p, no cause",
         com(free, 2) and prec(free) and theses(free)["MC_p"])])


@check("T38a, T39b, T39c witnesses", late="a present at 1 as well")
def t38w(mut):
    past = world("ab", ("ab",), 2, a=[0, 1] if mut else [0], b=[1])
    same = world("ab", ("ab",), 1, a=[0], b=[0])
    loop = world("ab", ("ab", "ba"), 1, a=[0], b=[0])
    free = world("ab", (), 2, a=[0], b=[1])
    back = world("ab", ("ba",), 2, a=[0], b=[1])
    ant = lambda w: not any(before(w, x, y) for y, x in w.cause)
    return witness([
        ("T38a", before(past, 0, 1) and pc(past.dom, past.cause)),
        ("T39b simultaneous", acyclic(same.cause) and not prec(same)),
        ("T39b cycle", ant(loop) and not acyclic(loop.cause)),
        ("T39c", before(free, 0, 1) and not free.cause),
        ("T39c backward", before(back, 0, 1) and (1, 0) in back.cause)])


@check("Hypotheses: independence and refusal witnesses",
       tau1="a present at 1 of two instants")
def hyp(mut):
    t1, t3 = TIMES["tau1"], TIMES["tau3"]
    if mut:
        t1 = t3
    return witness([
        ("Com_2 with tau1", com(t1, 2)), ("Deb_1 with tau1", deb(t1, 1)),
        ("Deb_2 with tau3", deb(t3, 2)), ("Cnt_2 with tau1", not begun(t1, 2)),
        ("not Com_1 with tau1", not com(t1, 1)),
        ("not Com_2 with tau3", not com(t3, 2)),
        ("not Cnt, model 1 with tau3", begun(t3, 1) == A == begun(t3, 2))])


def main(mutant=None):
    target, option = MUTANTS[mutant] if mutant else (None, None)
    failed = []
    print(f"worlds: {len(dated_worlds(3, 3))} dated, "
          f"{len(static_worlds(3))} undated ; views with a second "
          f"situation: {len(pairs())}, "
          f"models: {sum(m for _v, _s, m in pairs())}")
    for name, f in CHECKS.items():
        count, bad, first, *note = f(option if name == target else None)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name)
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} bad={bad}"
              f"{' ; ' + note[0] if note else ''}"
              f"{' ; first: ' + str(first) if bad else ''}")
    print(f"checks: {len(CHECKS)} ; checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, "--mutant", name],
                           capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = set(CHECKS) - {t for t, _o in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[1:2] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[2] if sys.argv[1:2] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
worlds: 41704 dated, 125 undated ; views with a second situation: 282870, models: 5254704
ok   D21c: Avant drawn from instants is an interval order: count=289 bad=0
ok   T33b: MC_v or MC_p in every non-empty finite time: count=41579 bad=0
ok   T33d: in a finite time every timed thing has begun (1): count=41204 bad=0
ok   L11a: Acyc gives (b) on a finite domain: count=74 bad=0
ok   L10: G keeps its value, dependence read on D18 bases: count=3910 bad=0
ok   T31b alpha: observations and theses kept, G true: count=3636 bad=0
ok   T31b beta: an empty situation makes box not-G true: count=15625 bad=0
ok   T35 shortening: finite Theta kept, MC values as stated: count=4650 bad=0
ok   T36c truncated: a chain of m causes under Prec_eps fills m*eps: count=221312 bad=0
ok   T36d finite: E1, Pr_c, Prec_f give an uncaused inevitable: count=170553 bad=0 ; acyclic with Pc: 170553
ok   T36d finite: with Pc everywhere and Pn_i, G: count=8346 bad=0 ; acyclic with Pc: 8346
ok   T37a_1: Com and Deb in one situation exclude G: count=1475838 bad=0 ; acyclic with Pc: 504
ok   T37b_1: Com and Deb_c give Pr_c: count=955773 bad=0 ; acyclic with Pc: 40044
ok   T37b_1: with E1, Pc, (b), an uncaused inevitable: count=141428 bad=0 ; acyclic with Pc: 141428
ok   T37b_1: with Pc everywhere and Pn_i, G: count=6146 bad=0 ; acyclic with Pc: 6146
ok   T37d_1: E1, Com, MC_c, Pc, (b): uncaused and out of time: count=1528 bad=0
ok   T37e_1: G and Com: no necessary being has begun: count=74012 bad=0 ; acyclic with Pc: 42812
ok   Cnt_1 and Deb: no inevitable: count=41708 bad=0 ; acyclic with Pc: 13259
ok   Cnt_1 and Pr_c give Com: count=105273 bad=0 ; acyclic with Pc: 13044
ok   T37a_2: Com and Deb in one situation exclude G: count=134316 bad=0 ; acyclic with Pc: 504
ok   T37b_2: Com and Deb_c give Pr_c: count=465246 bad=0 ; acyclic with Pc: 80496
ok   T37b_2: with E1, Pc, (b), an uncaused inevitable: count=642373 bad=0 ; acyclic with Pc: 642373
ok   T37b_2: with Pc everywhere and Pn_i, G: count=23698 bad=0 ; acyclic with Pc: 23698
ok   T37d_2: E1, Com, MC_c, Pc, (b): uncaused and out of time: count=478 bad=0
ok   T37e_2: G and Com: no necessary being has begun: count=408982 bad=0 ; acyclic with Pc: 273574
ok   Cnt_2 and Deb: no inevitable: count=5896 bad=0 ; acyclic with Pc: 1954
ok   Cnt_2 and Pr_c give Com: count=331326 bad=0 ; acyclic with Pc: 67536
ok   T37e: under sense 1, finite time: necessary beings are out of time: count=74012 bad=0 ; acyclic with Pc: 42812
ok   T37f: Com_1, Prec, Pc: first occupants have a cause out of time: count=3192 bad=0
ok   T37f: Com_1, Prec_f and MC_p contradict each other: count=20457 bad=0
ok   T38b: finitely many absences do not refute Pc: count=5 bad=0
ok   T38c: Cause(a, b) and Avant(a, b) refute Pc_m: count=7536 bad=0
ok   T38d: under D8 (b), a lost sole cause falsifies Pc and (b_s): count=1632 bad=0
ok   T39a: Prec excludes a cycle among timed things: count=2976 bad=0
ok   T39a: Prec_f gives Acyc and Pc: count=1248 bad=0
ok   T31a, T32: finite rows and finite witnesses: count=10 bad=0
ok   T37 witnesses of (b), (c), (f): count=8 bad=0
ok   T38a, T39b, T39c witnesses: count=5 bad=0
ok   Hypotheses: independence and refusal witnesses: count=7 bad=0
checks: 39 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [D21c: Avant drawn from instants is an interval order | one_side] 
exit=1 target alone [T33b: MC_v or MC_p in every non-empty finite time | no_v] 
exit=1 target alone [T33b: MC_v or MC_p in every non-empty finite time | no_p] 
exit=1 target alone [T33d: in a finite time every timed thing has begun (1) | sense] 
exit=1 target alone [L11a: Acyc gives (b) on a finite domain | no_acyc] 
exit=1 target alone [L10: G keeps its value, dependence read on D18 bases | before_in_bases] 
exit=1 target alone [L10: G keeps its value, dependence read on D18 bases | together_in_bases] 
exit=1 target alone [T31b alpha: observations and theses kept, G true | g_dated] 
exit=1 target alone [T31b alpha: observations and theses kept, G true | g_partial] 
exit=1 target alone [T31b beta: an empty situation makes box not-G true | full] 
exit=1 target alone [T35 shortening: finite Theta kept, MC values as stated | no_dur] 
exit=1 target alone [T35 shortening: finite Theta kept, MC values as stated | no_neg] 
exit=1 target alone [T36c truncated: a chain of m causes under Prec_eps fills m*eps | no_eps] 
exit=1 target alone [T36d finite: E1, Pr_c, Prec_f give an uncaused inevitable | prec_only] 
exit=1 target alone [T36d finite: E1, Pr_c, Prec_f give an uncaused inevitable | no_prc] 
exit=1 target alone [T36d finite: with Pc everywhere and Pn_i, G | no_pni] 
exit=1 target alone [T36d finite: with Pc everywhere and Pn_i, G | no_pc] 
exit=1 target alone [T37a_1: Com and Deb in one situation exclude G | no_deb] 
exit=1 target alone [T37a_1: Com and Deb in one situation exclude G | no_com] 
exit=1 target alone [T37b_1: Com and Deb_c give Pr_c | no_com] 
exit=1 target alone [T37b_1: Com and Deb_c give Pr_c | no_deb] 
exit=1 target alone [T37b_1: with E1, Pc, (b), an uncaused inevitable | no_b] 
exit=1 target alone [T37b_1: with E1, Pc, (b), an uncaused inevitable | no_pc] 
exit=1 target alone [T37b_1: with Pc everywhere and Pn_i, G | no_pni] 
exit=1 target alone [T37b_1: with Pc everywhere and Pn_i, G | no_pc] 
exit=1 target alone [T37d_1: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_com] 
exit=1 target alone [T37d_1: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_pc] 
exit=1 target alone [T37d_1: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_b] 
exit=1 target alone [T37e_1: G and Com: no necessary being has begun | no_com] 
exit=1 target alone [Cnt_1 and Deb: no inevitable | no_deb] 
exit=1 target alone [Cnt_1 and Deb: no inevitable | no_cnt] 
exit=1 target alone [Cnt_1 and Pr_c give Com | no_cnt] 
exit=1 target alone [Cnt_1 and Pr_c give Com | no_prc] 
exit=1 target alone [T37a_2: Com and Deb in one situation exclude G | no_deb] 
exit=1 target alone [T37a_2: Com and Deb in one situation exclude G | no_com] 
exit=1 target alone [T37b_2: Com and Deb_c give Pr_c | no_com] 
exit=1 target alone [T37b_2: Com and Deb_c give Pr_c | no_deb] 
exit=1 target alone [T37b_2: with E1, Pc, (b), an uncaused inevitable | no_b] 
exit=1 target alone [T37b_2: with E1, Pc, (b), an uncaused inevitable | no_pc] 
exit=1 target alone [T37b_2: with Pc everywhere and Pn_i, G | no_pni] 
exit=1 target alone [T37b_2: with Pc everywhere and Pn_i, G | no_pc] 
exit=1 target alone [T37d_2: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_com] 
exit=1 target alone [T37d_2: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_pc] 
exit=1 target alone [T37d_2: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_b] 
exit=1 target alone [T37d_2: E1, Com, MC_c, Pc, (b): uncaused and out of time | no_mc] 
exit=1 target alone [T37e_2: G and Com: no necessary being has begun | no_com] 
exit=1 target alone [Cnt_2 and Deb: no inevitable | no_deb] 
exit=1 target alone [Cnt_2 and Deb: no inevitable | no_cnt] 
exit=1 target alone [Cnt_2 and Pr_c give Com | no_cnt] 
exit=1 target alone [Cnt_2 and Pr_c give Com | no_prc] 
exit=1 target alone [T37e: under sense 1, finite time: necessary beings are out of time | sense] 
exit=1 target alone [T37f: Com_1, Prec, Pc: first occupants have a cause out of time | no_com] 
exit=1 target alone [T37f: Com_1, Prec, Pc: first occupants have a cause out of time | no_prec] 
exit=1 target alone [T37f: Com_1, Prec, Pc: first occupants have a cause out of time | no_pc] 
exit=1 target alone [T37f: Com_1, Prec, Pc: first occupants have a cause out of time | sense2] 
exit=1 target alone [T37f: Com_1, Prec_f and MC_p contradict each other | prec] 
exit=1 target alone [T37f: Com_1, Prec_f and MC_p contradict each other | no_com] 
exit=1 target alone [T38b: finitely many absences do not refute Pc | dated_e] 
exit=1 target alone [T38c: Cause(a, b) and Avant(a, b) refute Pc_m | overlap] 
exit=1 target alone [T38d: under D8 (b), a lost sole cause falsifies Pc and (b_s) | other_cause] 
exit=1 target alone [T39a: Prec excludes a cycle among timed things | no_prec] 
exit=1 target alone [T39a: Prec_f gives Acyc and Pc | prec] 
exit=1 target alone [T31a, T32: finite rows and finite witnesses | tau3] 
exit=1 target alone [T37 witnesses of (b), (c), (f) | timed_w] 
exit=1 target alone [T38a, T39b, T39c witnesses | late] 
exit=1 target alone [Hypotheses: independence and refusal witnesses | tau1] 
mutants: 66 ; checks: 39 ; checks without a mutant: []
```

### `check_m3_infinite.py` : temps infinis, par troncature (vérificateur)

```python
"""M3 on infinite times, read on symbolic instants with nested bounds.

A time is an ordered sum of blocks. "p": one instant. "b": instants 1/n,
n >= 1, descending without a first one, bounded. "u": instants -n, n >= 1,
descending without a first one, unbounded, in first place only. An instant
quantifier in the scope of d others ranges over n <= N * 3 ** d in each
infinite block, so that an instant without a predecessor in the sample of
its own depth finds one in the next. Truncation, not proof.

Usage: check_m3_infinite.py [--mutant NAME | --all-mutants]
"""
import itertools
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor
from fractions import Fraction

N = 5
CHECKS, MUTANTS = {}, {}


class Time:
    def __init__(self, blocks, holds, objects):
        self.blocks, self.holds, self.objs = blocks, holds, objects
        self.cache = {}

    def instants(self, depth):
        if depth not in self.cache:
            top = N * 3 ** depth
            out = [(i, n) for i, kind in enumerate(self.blocks)
                   for n in range(1, 2 if kind == "p" else top + 1)]
            self.cache[depth] = sorted(out, key=self.at)
        return self.cache[depth]

    def at(self, t):
        i, n = t
        return {"p": Fraction(2 * i), "b": 2 * i + Fraction(1, n),
                "u": Fraction(2 * i - n)}[self.blocks[i]]

    def objects(self, depth):
        return self.objs(N * 3 ** depth) if callable(self.objs) else self.objs

    def occupied(self, t):
        top = N * 3 ** 4
        return any(self.holds(x, t) for x in (
            self.objs(top) if callable(self.objs) else self.objs))

    def before(self, t, depth):
        return [u for u in self.instants(depth) if self.at(u) < self.at(t)]


def pi_n(m, t):
    return len(m.before(t, 1)) >= 2 * N


def pi_s(m):
    return all(m.before(t, 1) for t in m.instants(0))


def pi_d(m):
    t = m.instants(0)[-1]
    return all(any(m.at(t) - m.at(u) > bound for u in m.before(t, 2))
               for bound in range(1, 8 * N))


def begun(m, x, i, depth=0):
    if i == 1:
        return any(m.holds(x, t) and not any(m.holds(x, u) for u
                                             in m.before(t, depth + 1))
                   for t in m.instants(depth))
    return any(all(m.at(t) < m.at(u) for u in m.instants(depth + 1)
                   if m.holds(x, u)) for t in m.instants(depth))


def theses(m):
    out = {
        "MC_t": not pi_s(m), "MC_d": not pi_d(m), "PI_s": pi_s(m),
        "PI_d": pi_d(m), "PI_n": pi_n(m, m.instants(0)[-1]),
        "MC_v": any(all(m.at(t) < m.at(u) for u in m.instants(1)
                        if m.occupied(u)) for t in m.instants(0)),
        "MC_p": any(m.occupied(t) and not any(
            m.occupied(u) for u in m.before(t, 1)) for t in m.instants(0)),
    }
    for i in (1, 2):
        out[f"MC_c{i}"] = all(
            begun(m, x, i, 1) for x in m.objects(0)
            if any(m.holds(x, t) for t in m.instants(2)))
    return out


def constant(blocks, **where):
    return Time(blocks, lambda x, t: t[0] in where[x], sorted(where))


def library(objects="ab"):
    shapes = []
    for size in (1, 2, 3):
        for blocks in itertools.product("pbu", repeat=size):
            if "u" not in blocks[1:]:
                shapes.append("".join(blocks))
    for s in shapes:
        sets = [c for r in range(len(s) + 1)
                for c in itertools.combinations(range(len(s)), r)]
        for choice in itertools.product(sets, repeat=len(objects)):
            yield constant(s, **dict(zip(objects, choice)))


def check(name, **mutants):
    def add(f):
        CHECKS[name] = f
        for key, option in mutants.items():
            MUTANTS[f"{name} | {key}"] = (name, option)
        return f
    return add


def claims(items):
    failed = [text for text, ok in items if not ok]
    return len(items), failed


def over(models, ante, concl):
    count, bad = 0, []
    for m in models:
        if ante(m):
            count += 1
            if not concl(m):
                bad.append((m.blocks, [(x, i) for x in m.objects(0) for i in
                                       range(len(m.blocks))
                                       if m.holds(x, (i, 1))]))
    return count, bad


TAU2 = constant("up", a=(0, 1))
ONE_OVER_N = constant("b", a=(0,))


@check("T31a, T34a: the row of tau2", late="a present at 0 only")
def row_tau2(mut):
    m = constant("up", a=(1,)) if mut else TAU2
    want = dict.fromkeys(("MC_t", "MC_d", "MC_v", "MC_p", "MC_c1", "MC_c2"),
                         False) | dict.fromkeys(("PI_n", "PI_s", "PI_d"), True)
    got = theses(m)
    return claims([(k, got[k] == v) for k, v in want.items()])


@check("T32b, T32c: a present at every instant, never begun",
       tau1="one instant")
def t32(mut):
    m = constant("p", a=(0,)) if mut else TAU2
    return claims([("always", all(m.holds("a", t) for t in m.instants(2))),
                   ("not (1)", not begun(m, "a", 1)),
                   ("not (2)", not begun(m, "a", 2))])


@check("T33a: PI_d gives PI_s", converse="PI_s gives PI_d")
def t33a1(mut):
    a, b = (pi_s, pi_d) if mut else (pi_d, pi_s)
    return over(library("a"), a, b)


@check("T33a: PI_s gives PI_n(t) for every t",
       some="PI_n of the last instant gives PI_s")
def t33a2(mut):
    if mut:
        return over(library("a"), lambda m: pi_n(m, m.instants(0)[-1]), pi_s)
    return over(library("a"), pi_s,
                lambda m: all(pi_n(m, t) for t in m.instants(0)))


@check("T33a, refuted clause: PI_n(t) for every t gives PI_s back",
       last="for the last instant only")
def t33a3(mut):
    return over(library("a"), lambda m: all(
        pi_n(m, t) for t in (m.instants(0)[-1:] if mut else m.instants(0))),
        pi_s)


@check("T33a: PI_d holds of one instant iff of all", early="PI_n instead")
def t33a4(mut):
    def far(m, t):
        if mut:
            return pi_n(m, t)
        return all(any(m.at(t) - m.at(u) > c for u in m.before(t, 3))
                   for c in range(1, 4 * N))
    return over(library("a"), lambda m: True,
                lambda m: len({far(m, t) for t in m.instants(0)}) == 1)


@check("T33a: the 1/n, and the 1/n with 0", no_zero="0 left out")
def t33a5(mut):
    zero = ONE_OVER_N if mut else constant("pb", a=(1,))
    return claims([
        ("1/n: PI_s, not PI_d", pi_s(ONE_OVER_N) and not pi_d(ONE_OVER_N)),
        ("with 0: PI_n(1), not PI_s",
         pi_n(zero, zero.instants(0)[-1]) and not pi_s(zero))])


@check("T33b: MC_t gives MC_d", converse="MC_d gives MC_t")
def t33b1(mut):
    key = ("MC_d", "MC_t") if mut else ("MC_t", "MC_d")
    return over(library("a"), lambda m: theses(m)[key[0]],
                lambda m: theses(m)[key[1]])


@check("T33b: MC_t gives MC_v or MC_p, empty times included",
       no_mct="MC_t dropped")
def t33b2(mut):
    return over(library("a"), lambda m: mut or theses(m)["MC_t"],
                lambda m: theses(m)["MC_v"] or theses(m)["MC_p"])


def family(blocks, block):
    return Time(blocks, lambda x, t: t == (block, x),
                lambda top: range(1, top + 1))


@check("T33c: four compatibility models", c0="a present at 0 as well",
       chain="one thing for all instants")
def t33c(mut):
    chain = constant("u", a=(0,)) if mut and "one" in mut else family("u", 0)
    zero = constant("pb", a=(0, 1) if mut and "0" in mut else (1,))
    a, b, c, d = map(theses, (chain, constant("up", a=(1,)), zero,
                              constant("pb", a=(0,), b=(1,))))
    return claims([
        ("things begin, the world does not", a["MC_c1"] and a["MC_c2"]
         and a["PI_d"] and not (a["MC_t"] or a["MC_v"] or a["MC_p"])),
        ("MC_v, MC_p with PI_d", b["MC_v"] and b["MC_p"] and b["PI_d"]),
        ("MC_t without MC_p", c["MC_t"] and not c["MC_p"]),
        ("MC_p without MC_c", d["MC_p"] and not d["MC_c1"]
         and not d["MC_c2"])])


@check("T33d: (2) without (1)", no_zero="0 left out")
def t33d(mut):
    m = ONE_OVER_N if mut else constant("pb", a=(1,))
    return claims([("(2)", begun(m, "a", 2)), ("not (1)",
                                               not begun(m, "a", 1))])


@check("T34b: Trav on t and its past is MC_t",
       whole="Trav on every end segment")
def t34b(mut):
    def trav(m):
        ok = all(any(not m.before(u, 2) for u in [t] + m.before(t, 1))
                 for t in m.instants(0))
        if mut:
            ok = ok and "b" not in m.blocks and "u" not in m.blocks
        return ok
    return over(library("a"), lambda m: True,
                lambda m: trav(m) == theses(m)["MC_t"])


def diagram(x_pres, y_pres):
    out = {}
    named = (("a", x_pres), ("b", y_pres))
    for (x, p), (y, q) in itertools.product(named, repeat=2):
        out["B", x, y] = bool(p and q) and max(p) < min(q)
        out["T", x, y] = bool(set(p) & set(q))
        for k in range(1, 5):
            out["D", x, y, k] = any(u - t == k for t in p for u in q)
    return out


@check("T35 lengthening: Theta kept, durations positive and additive, "
       "theses as stated", no_bound="B left out",
       no_object="no thing present throughout")
def t35(mut):
    count, bad = 0, []
    for gaps in itertools.product((1, 2), repeat=2):
        old = [Fraction(sum(gaps[:i])) for i in range(3)]
        sets = [c for r in range(4) for c in itertools.combinations(old, r)]
        for pa, pb in itertools.product(sets, repeat=2):
            for star in old:
                count += 1
                bound = 0 if mut == "B left out" else star - old[0]
                top = 40
                new = [("u", n) for n in range(top, 0, -1)]
                times = new + [("t", t) for t in old]

                def dist(s, t):
                    if t[0] == "u":
                        return Fraction(s[1] - t[1])
                    if s[0] == "u":
                        return s[1] + bound + t[1] - star
                    return t[1] - s[1]
                ok = all(dist(s, t) > 0
                         for s, t in itertools.combinations(times[-12:], 2))
                ok &= all(dist(s, t) + dist(t, v) == dist(s, v) for s, t, v
                          in itertools.combinations(times[-12:], 3))
                ok &= dist(times[0], times[-1]) > top - 1
                put = {t: -dist(t, times[-1]) for t in times}
                shift = old[-1]
                pres = [[put["t", t] + shift for t in p] for p in (pa, pb)]
                ok &= diagram(*pres) == diagram(pa, pb)
                where = {"a": pa, "b": pb}
                blocks = "uppp"
                m = Time(blocks, lambda x, t, w=where: x == "o" or t[0] > 0
                         and old[t[0] - 1] in w[x],
                         ["a", "b"] + ([] if mut and "thing" in mut
                                       else ["o"]))
                got = theses(m)
                ok &= got["PI_d"] and got["PI_s"] and not any(
                    got[k] for k in got if k.startswith("MC"))
                if not ok:
                    bad.append((old, pa, pb, star))
    return count, bad


@check("T35: an infinite Theta gives PI_d", no_link="Dur_n(a_n, b) missing")
def t35_inf(mut):
    top = 60
    b, c = 0, 1
    a = {n: -n for n in range(1, top)}
    lits = [("Avant(b, c)", b < c)]
    lits += [(f"Dur_{n}", b - a[n] == n) for n in a]
    past = max(c - t for t in ([b] if mut else a.values()))
    return claims(lits + [("past longer than any n", past > top - 1)])


def regress(cause_time, m, eps=0):
    top = N * 9
    rows = range(1, top)
    prec = all(m.at(cause_time(n + 1)) < m.at(cause_time(n)) for n in rows)
    prec_eps = eps and all(m.at(cause_time(n)) - m.at(cause_time(n + 1))
                           >= eps for n in rows)
    return prec, prec_eps


@check("T36a: one instant, infinitely many causes", spread="the 1/n")
def t36a(mut):
    m = family("b", 0) if mut else Time(
        "p", lambda x, t: True, lambda top: range(1, top + 1))
    got = theses(m)
    return claims([(k, got[k]) for k in ("MC_t", "MC_d", "MC_p", "MC_c1")])


@check("T36b: Prec, MC_t, MC_d with a regress on the 1/n",
       ints="regress on the integers", no_zero="0 left out")
def t36b(mut):
    if mut and "integers" in mut:
        m, block = family("u", 0), 0
    elif mut:
        m, block = family("b", 0), 0
    else:
        m, block = family("pb", 1), 1
    prec, _ = regress(lambda n: (block, n), m)
    got = theses(m)
    _, eps = regress(lambda n: (block, n), m, Fraction(1, 100))
    return claims([("Prec", prec), ("MC_t", got["MC_t"]),
                   ("MC_d", got["MC_d"]), ("no common eps", not eps)])


@check("T36e, T37a: c_n at -n, eps = 1", bounded="c_n at 1/n")
def t36e(mut):
    m = family("b" if mut else "u", 0)
    prec, eps = regress(lambda n: (0, n), m, 1)
    got = theses(m)
    return claims([("Prec", prec), ("Prec_eps", eps), ("PI_d", got["PI_d"]),
                   ("begun (1)", got["MC_c1"]), ("begun (2)", got["MC_c2"])])


def main(mutant=None):
    target, option = MUTANTS[mutant] if mutant else (None, None)
    failed = []
    for name, f in CHECKS.items():
        count, bad = f(option if name == target else None)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name)
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} "
              f"bad={len(bad)}{' ; first: ' + str(bad[0]) if bad else ''}")
    print(f"checks: {len(CHECKS)} ; checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, "--mutant", name],
                           capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = set(CHECKS) - {t for t, _o in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[1:2] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[2] if sys.argv[1:2] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   T31a, T34a: the row of tau2: count=9 bad=0
ok   T32b, T32c: a present at every instant, never begun: count=3 bad=0
ok   T33a: PI_d gives PI_s: count=42 bad=0
ok   T33a: PI_s gives PI_n(t) for every t: count=84 bad=0
ok   T33a, refuted clause: PI_n(t) for every t gives PI_s back: count=84 bad=0
ok   T33a: PI_d holds of one instant iff of all: count=126 bad=0
ok   T33a: the 1/n, and the 1/n with 0: count=2 bad=0
ok   T33b: MC_t gives MC_d: count=42 bad=0
ok   T33b: MC_t gives MC_v or MC_p, empty times included: count=42 bad=0
ok   T33c: four compatibility models: count=4 bad=0
ok   T33d: (2) without (1): count=2 bad=0
ok   T34b: Trav on t and its past is MC_t: count=126 bad=0
ok   T35 lengthening: Theta kept, durations positive and additive, theses as stated: count=768 bad=0
ok   T35: an infinite Theta gives PI_d: count=61 bad=0
ok   T36a: one instant, infinitely many causes: count=4 bad=0
ok   T36b: Prec, MC_t, MC_d with a regress on the 1/n: count=4 bad=0
ok   T36e, T37a: c_n at -n, eps = 1: count=5 bad=0
checks: 17 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [T31a, T34a: the row of tau2 | late] 
exit=1 target alone [T32b, T32c: a present at every instant, never begun | tau1] 
exit=1 target alone [T33a: PI_d gives PI_s | converse] 
exit=1 target alone [T33a: PI_s gives PI_n(t) for every t | some] 
exit=1 target alone [T33a, refuted clause: PI_n(t) for every t gives PI_s back | last] 
exit=1 target alone [T33a: PI_d holds of one instant iff of all | early] 
exit=1 target alone [T33a: the 1/n, and the 1/n with 0 | no_zero] 
exit=1 target alone [T33b: MC_t gives MC_d | converse] 
exit=1 target alone [T33b: MC_t gives MC_v or MC_p, empty times included | no_mct] 
exit=1 target alone [T33c: four compatibility models | c0] 
exit=1 target alone [T33c: four compatibility models | chain] 
exit=1 target alone [T33d: (2) without (1) | no_zero] 
exit=1 target alone [T34b: Trav on t and its past is MC_t | whole] 
exit=1 target alone [T35 lengthening: Theta kept, durations positive and additive, theses as stated | no_bound] 
exit=1 target alone [T35 lengthening: Theta kept, durations positive and additive, theses as stated | no_object] 
exit=1 target alone [T35: an infinite Theta gives PI_d | no_link] 
exit=1 target alone [T36a: one instant, infinitely many causes | spread] 
exit=1 target alone [T36b: Prec, MC_t, MC_d with a regress on the 1/n | ints] 
exit=1 target alone [T36b: Prec, MC_t, MC_d with a regress on the 1/n | no_zero] 
exit=1 target alone [T36e, T37a: c_n at -n, eps = 1 | bounded] 
mutants: 20 ; checks: 17 ; checks without a mutant: []
```

## M3, contrôle des objections retenues (2026-12-23)

Contrôles du vérificateur sur ce que le synthétiseur a retenu au premier tour de M3 ([synthèse](../modules/m3/debat.md), commit c9a5caa) : corrections C3 à C6, C8, C10, C14, C15, C18, C23, et les quatre points renvoyés. Verdicts : [vérificateur, second tour](../modules/m3/tour2/verificateur.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule.

Les deux scripts chargent ceux de la section « M3, premier tour (2026-12-23) », passés en premier argument et non modifiés. Mêmes règles : `count` est l'effectif de l'antécédent, ou le nombre de clauses d'un témoin ; un contrôle échoue si ce nombre est nul. Chaque mutant retire une prémisse ou altère un modèle, dans un seul contrôle, tourne dans son propre processus, et doit sortir en 1 avec ce contrôle pour seul échec.

| Commande | Code | Résultat | Durée |
|---|---|---|---|
| `python3 -I check_m3.py` (repassé) | 0 | 39 contrôles, 0 échec | |
| `python3 -I check_m3_retained.py check_m3.py` | 0 | 50 contrôles, 0 échec | 10 s |
| `python3 -I check_m3_retained.py check_m3.py --all-mutants` | 0 | 129 mutants, tous en 1, cible seule | 200 s environ |
| `python3 -I check_m3_retained_infinite.py check_m3_infinite.py` | 0 | 9 contrôles, 0 échec | 17 s |
| `python3 -I check_m3_retained_infinite.py check_m3_infinite.py --all-mutants` | 0 | 12 mutants, tous en 1, cible seule | 62 s |

Un défaut du script, trouvé par son propre contrôle : au premier passage, le critère du lemme daté ne reconnaissait pas `¬E` (2 680 désaccords sur 19 683). C'était une faute d'écriture du critère, non du lemme ; corrigée avant les passages ci-dessus.

Bornes. Routes : trois objets, trois instants (41 704 situations datées), et une seconde situation au plus, sans temps, parmi 125. D23 : deux objets, 3 910 couples. `F(a, e)` : deux objets, extension quelconque. Lemme daté : deux noms avec identité, existence, cause et ordre ; trois noms avec l'ordre seul ; deux noms avec durées `1` et `2`, sur dix instants séparés d'un tiers d'unité. AO : deux propriétés, deux instants, chaque enregistrement reproduit ou non.

Encodage. Réal, Suiv, Épu et Rep sont lues avec PI_d accordée, « maintenant » étant le dernier instant. H2_s est lue par la fermeture transitive de la cause. (b_L4) est lue à la lettre, dans toute situation, pour les seuls inévitables qui y ont une cause. « Aucun être nécessaire n'est dans le temps » n'est lue que dans la première situation, ce qui affaiblit la prémisse et renforce le contrôle.

Ce que les contrôles apprennent de plus :

- Com_i, MC_ci et Préc_f, avec une chose dans le temps, n'ont aucun modèle fini : le témoin de C3 par Com_i est infini ;
- MC_o équivaut, dans un temps non vide, à « MC_d ou MC_v » ;
- le cas « instant commun imposé » du lemme daté ne se présente que par une identité, par `¬Avec(a, a)` ou par une durée : dans l'ordre pur à trois noms distincts, seul le cycle échoue.

Ce qu'aucun de ces scripts ne contrôle :

- les choix successifs, qu'aucun modèle fini ne met en défaut ;
- une implication dont MC_t, MC_d ou MC_c1 est prémisse, par le fini : elles y sont vraies d'office ; PI_d y est fausse ;
- la partie modale des témoins infinis de C3 et de C4 ; T36 (c) à (e) avec MC_o ;
- le lemme daté pour un nombre quelconque de noms et de durées, et son cinquième cas (Acyc) ;
- la lecture des clauses d'AO et de D18, que l'encodage suppose.

### `check_m3_retained.py` : routes, bases, AO et lemme daté (vérificateur)

```python
"""Bounded checks of the objections retained by the synthesizer of M3.

Built on check_m3.py (first round), whose path is the first argument.
Usage: check_m3_retained.py check_m3.py [--mutant NAME | --all-mutants]
"""
import importlib.util
import itertools
import subprocess
import sys
from collections import Counter
from concurrent.futures import ThreadPoolExecutor
from functools import lru_cache

spec = importlib.util.spec_from_file_location("check_m3", sys.argv[1])
m3 = importlib.util.module_from_spec(spec)
spec.loader.exec_module(m3)
World, subsets, causes = m3.World, m3.subsets, m3.causes
timed, begun, together, before = m3.timed, m3.begun, m3.together, m3.before
CHECKS, MUTANTS = {}, {}


def check(name, **mutants):
    def add(f):
        CHECKS[name] = f
        for key, option in mutants.items():
            MUTANTS[f"{name} | {key}"] = (name, option or key)
        return f
    return add


FIELDS = {
    "dom": lambda w: w.dom, "cause": lambda w: w.cause,
    "timed": lambda w: frozenset(timed(w)),
    "beg1": lambda w: frozenset(begun(w, 1)),
    "beg2": lambda w: frozenset(begun(w, 2)),
    "prec": lambda w: m3.prec(w), "precf": lambda w: m3.prec(w, True),
    "first": lambda w: frozenset(m3.first_occupants(w)),
    "zero": lambda w: 0 in m3.occupied(w),
    "occ": lambda w: (w.k, frozenset(m3.occupied(w))),
}


class V:
    def __init__(self, names, values):
        self.__dict__.update(zip(names, values))
        self.uncaused = frozenset(
            x for x in self.dom if not any(z == x for _y, z in self.cause))

    def com(self, i):
        return not getattr(self, f"beg{i}") & self.uncaused

    def mcc(self, i):
        return self.timed <= getattr(self, f"beg{i}")

    def show(self):
        return {k: v for k, v in self.__dict__.items() if k != "uncaused"}


@lru_cache(None)
def views(names):
    names = ("dom", "cause") + names
    count = Counter(tuple(FIELDS[f](w) for f in names)
                    for w in m3.dated_worlds(3, 3))
    return [(V(names, values), n) for values, n in count.items()]


@lru_cache(None)
def reach(cause):
    out = set(cause)
    while True:
        more = {(a, d) for a, b in out for c, d in out if b == c} - out
        if not more:
            return frozenset(out)
        out |= more


@lru_cache(None)
def b_l4(static, inevitable):
    _dom, cause = static
    ends = {y for y in range(3) if not any(z == y for _u, z in cause)}
    return all(any((y, x) in reach(cause) for y in ends)
               for _y, x in cause if x in inevitable)


class F:
    def __init__(self, st):
        base = m3.facts(st)
        self.inev, self.nec = base.inev, base.nec
        self.pni, self.pc_all = base.pni, base.pc_all
        dom, cause = st[0]
        self.cont = dom - self.inev
        self.h2d = not self.nec or all(
            any((g, x) in cause for g in self.nec) for x in self.cont)
        self.h2s = not self.nec or all(
            any((g, x) in reach(cause) for g in self.nec) for x in self.cont)
        self.b_all = all(b_l4(s, self.inev) for s in st)


@lru_cache(None)
def facts(st):
    return F(st)


def modal(names, ante, concl):
    count = bad = 0
    first = None
    for v, weight in views(names):
        for other in [None] + m3.static_worlds(3):
            st = ((v.dom, v.cause),) + ((other,) if other else ())
            f = facts(st)
            if ante(v, f):
                count += weight
                if not concl(v, f):
                    bad += weight
                    first = first or (v.show(), other)
    return count, bad, first


def one(names, ante, concl):
    count = bad = 0
    first = None
    for v, weight in views(names):
        if ante(v):
            count += weight
            if not concl(v):
                bad += weight
                first = first or v.show()
    return count, bad, first


def pr_c(v, f):
    return not v.uncaused & f.cont


def rule(premises, mut):
    if mut is not None and mut not in premises:
        raise ValueError(mut)
    kept = [p for name, p in premises.items() if name != mut]
    return lambda *a: all(p(*a) for p in kept)


for I in (1, 2):
    B = f"beg{I}"
    MC = {"mc": lambda v, f, i=I: v.mcc(i)}
    NO_MC = {} if I == 1 else {"mc": None}
    NAMES = ("timed", B, "precf")

    @check(f"C3 first, Com_{I}: Prec_f, MC_c, H2_s, a contingent: box not-G",
           com=None, precf=None, h2=None, contingent=None, **NO_MC)
    def c3_com(mut, i=I, mc=MC, names=NAMES):
        return modal(names, rule({
            "com": lambda v, f: v.com(i), "precf": lambda v, f: v.precf,
            "h2": lambda v, f: f.h2s, "contingent": lambda v, f: f.cont,
            **mc}, mut), lambda v, f: not f.nec)

    @check(f"C3 first, Cnt_{I}: Prec_f, MC_c, H2_s, a contingent: box not-G",
           cnt=None, precf=None, h2=None, contingent=None, **NO_MC)
    def c3_cnt(mut, i=I, b=B, mc=MC, names=NAMES):
        return modal(names, rule({
            "cnt": lambda v, f: not getattr(v, b) & f.inev,
            "precf": lambda v, f: v.precf,
            "h2": lambda v, f: f.h2s, "contingent": lambda v, f: f.cont,
            **mc}, mut), lambda v, f: not f.nec)

    @check(f"C14 clause, Cnt_{I}: MC_c with a timed thing gives a contingent",
           cnt=None, timed=None, **NO_MC)
    def c14_cnt(mut, i=I, b=B, mc=MC, names=NAMES):
        return modal(names, rule({
            "cnt": lambda v, f: not getattr(v, b) & f.inev,
            "timed": lambda v, f: v.timed, **mc}, mut),
            lambda v, f: f.cont)

    @check(f"C14 clause, Com_{I}: no finite model with MC_c and Prec_f",
           com=None, timed=None, **NO_MC)
    def c14_com(mut, i=I, names=NAMES):
        return one(names, rule({
            "com": lambda v: v.com(i), "timed": lambda v: v.timed,
            **({} if i == 1 else {"mc": lambda v: v.mcc(2)})}, mut),
            lambda v: not v.precf)

    @check(f"C5, Ct, MC_c{I}, Com_{I}: Pr_c", ct=None, com=None, **NO_MC)
    def c5_prc(mut, i=I, b=B, mc=MC):
        return modal(("timed", b), rule({
            "ct": lambda v, f: f.cont <= v.timed,
            "com": lambda v, f: v.com(i), **mc}, mut), pr_c)

    @check(f"C5, {I}: with E1, Pc, (b), an uncaused inevitable out of time",
           ct=None, com=None, pc=None, b=None, e1=None, **NO_MC)
    def c5_inev(mut, i=I, b=B, mc=MC):
        return modal(("timed", b), rule({
            "ct": lambda v, f: f.cont <= v.timed,
            "com": lambda v, f: v.com(i),
            "pc": lambda v, f: m3.pc(v.dom, v.cause),
            "b": lambda v, f: m3.b_holds(3, v.cause),
            "e1": lambda v, f: v.dom, **mc}, mut),
            lambda v, f: (v.uncaused & f.inev) - v.timed)

    @check(f"C5, {I}: with Pc everywhere and Pn_i, G", pc_all=None, pni=None)
    def c5_g(mut, i=I, b=B, mc=MC):
        return modal(("timed", b), rule({
            "pc_all": lambda v, f: f.pc_all, "pni": lambda v, f: f.pni,
            "rest": lambda v, f: f.cont <= v.timed and v.com(i) and v.dom
            and m3.pc(v.dom, v.cause) and m3.b_holds(3, v.cause),
            **mc}, mut), lambda v, f: f.nec)

    @check(f"C5 mirror, HT0, MC_c{I}, Com_{I}: box not-G",
           ht0=None, com=None, **NO_MC)
    def c5_mirror(mut, i=I, b=B, mc=MC):
        return modal(("timed", b), rule({
            "ht0": lambda v, f: v.dom <= v.timed,
            "com": lambda v, f: v.com(i), **mc}, mut),
            lambda v, f: not f.nec)

    @check(f"C5 mirror, HT0, MC_c{I}, Cnt_{I}: no inevitable",
           ht0=None, cnt=None, **NO_MC)
    def c5_mirror_cnt(mut, i=I, b=B, mc=MC):
        return modal(("timed", b), rule({
            "ht0": lambda v, f: v.dom <= v.timed,
            "cnt": lambda v, f: not getattr(v, b) & f.inev, **mc}, mut),
            lambda v, f: not f.inev)


@check("C3 second: Prec_f, no necessary being in time, H2_s, a contingent: "
       "box not-G", precf=None, nht=None, h2=None, contingent=None)
def c3_nht(mut):
    return modal(("timed", "precf"), rule({
        "precf": lambda v, f: v.precf,
        "nht": lambda v, f: not f.nec & v.timed,
        "h2": lambda v, f: f.h2s, "contingent": lambda v, f: f.cont}, mut),
        lambda v, f: not f.nec)


@check("H2_d gives H2_s", converse=None)
def h2(mut):
    return modal((), lambda v, f: f.h2s if mut else f.h2d,
                 lambda v, f: f.h2d if mut else f.h2s)


@check("T29a: G and H2_s give Pr_c", g=None, h2=None)
def t29a(mut):
    return modal((), rule({"g": lambda v, f: f.nec,
                           "h2": lambda v, f: f.h2s}, mut), pr_c)


@check("C4 line 2: MC_p, Prec_f: an uncaused thing has begun (1)",
       mcp=None, precf=None)
def c4_two(mut):
    return one(("beg1", "first", "precf"), rule({
        "mcp": lambda v: v.first, "precf": lambda v: v.precf}, mut),
        lambda v: v.uncaused & v.beg1)


@check("C4 line 2: with Pr_c in r, that thing is inevitable",
       prc=None, mcp=None, precf=None)
def c4_two_inev(mut):
    return modal(("beg1", "first", "precf"), rule({
        "mcp": lambda v, f: v.first, "precf": lambda v, f: v.precf,
        "prc": pr_c}, mut), lambda v, f: v.uncaused & v.beg1 & f.inev)


@check("C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay",
       pc_all=None, pni=None, prc=None, mcp=None, precf=None)
def c4_two_g(mut):
    return modal(("first", "precf"), rule({
        "mcp": lambda v, f: v.first, "precf": lambda v, f: v.precf,
        "prc": pr_c, "pc_all": lambda v, f: f.pc_all,
        "pni": lambda v, f: f.pni}, mut), lambda v, f: f.nec)


@check("C4 line 3: MC_p, Prec_f, Pr_i: a contingent without a cause",
       mcp=None, precf=None, pri=None)
def c4_three_brute(mut):
    return modal(("first", "precf"), rule({
        "mcp": lambda v, f: v.first, "precf": lambda v, f: v.precf,
        "pri": lambda v, f: not v.uncaused & f.inev}, mut),
        lambda v, f: v.uncaused & f.cont)


@check("C4 line 3: Pr_i alone gives box not-G", pri=None)
def c4_pri(mut):
    return modal((), lambda v, f: mut or not v.uncaused & f.inev,
                 lambda v, f: not f.nec)


@check("C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G",
       mcp=None, precf=None, cnt=None, h2=None)
def c4_three(mut):
    return modal(("beg1", "first", "precf"), rule({
        "mcp": lambda v, f: v.first, "precf": lambda v, f: v.precf,
        "cnt": lambda v, f: not v.beg1 & f.inev,
        "h2": lambda v, f: f.h2s}, mut), lambda v, f: not f.nec)


@check("C4: MC_p, Prec_f, Pr_c and Cnt_1 are not true together",
       mcp=None, precf=None, prc=None)
def c4_clash(mut):
    return modal(("beg1", "first", "precf"), rule({
        "mcp": lambda v, f: v.first, "precf": lambda v, f: v.precf,
        "prc": pr_c}, mut), lambda v, f: v.beg1 & f.inev)


@check("C4: under Pc and HT0, Prec gives Prec_f", pc=None, ht0=None,
       prec=None)
def c4_ht0(mut):
    return one(("timed", "prec", "precf"), rule({
        "pc": lambda v: m3.pc(v.dom, v.cause),
        "ht0": lambda v: v.dom <= v.timed, "prec": lambda v: v.prec}, mut),
        lambda v: v.precf)


@check("C6: Deb_c2 and a timed thing not begun (2): an inevitable",
       debc=None, unbegun=None)
def c6_debc(mut):
    return modal(("timed", "beg2"), rule({
        "debc": lambda v, f: f.cont <= v.beg2,
        "unbegun": lambda v, f: v.timed - v.beg2}, mut),
        lambda v, f: f.inev)


@check("C6: Deb_c2 and an occupied first instant: an inevitable",
       debc=None, zero=None)
def c6_zero(mut):
    return modal(("beg2", "zero"), rule({
        "debc": lambda v, f: f.cont <= v.beg2,
        "zero": lambda v, f: v.zero}, mut), lambda v, f: f.inev)


@check("C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G",
       debc=None, zero=None, pni=None, pc_all=None, b_l4=None)
def c6_g(mut):
    return modal(("beg2", "zero"), rule({
        "debc": lambda v, f: f.cont <= v.beg2,
        "zero": lambda v, f: v.zero, "pni": lambda v, f: f.pni,
        "pc_all": lambda v, f: f.pc_all, "b_l4": lambda v, f: f.b_all}, mut),
        lambda v, f: f.nec)


def gap(v):
    k, occ = v.occ
    return [t for t in range(k) if t not in occ]


REAL = {
    "real": lambda v, f: v.dom & f.inev or any(
        t < v.occ[0] - 1 for t in gap(v)),
    "suiv": lambda v, f: all(u not in v.occ[1] for t in gap(v)
                             for u in range(t, v.occ[0])),
    "now": lambda v, f: v.occ[0] - 1 in v.occ[1]}


@check("C6: Real (PI_d granted), Suiv, a thing present now: an inevitable",
       real=None, suiv=None, now=None)
def c6_real(mut):
    return modal(("occ",), rule(REAL, mut), lambda v, f: f.inev)


@check("C6: Real, Suiv, a thing present now, Pn_i, Pc, (b_L4): G",
       pni=None, pc_all=None, b_l4=None)
def c6_real_g(mut):
    return modal(("occ",), rule({
        **REAL, "pni": lambda v, f: f.pni,
        "pc_all": lambda v, f: f.pc_all, "b_l4": lambda v, f: f.b_all}, mut),
        lambda v, f: f.nec)


@check("C6: Epu (PI_d granted), Rep: a thing out of time or an inevitable",
       epu=None, rep=None)
def c6_epu(mut):
    return modal(("occ", "timed"), rule({
        "epu": lambda v, f: v.dom & f.inev or any(
            t < u for t in gap(v) for u in v.occ[1]),
        "rep": lambda v, f: v.dom - v.timed or REAL["suiv"](v, f)}, mut),
        lambda v, f: v.dom - v.timed or f.inev)


@check("C6: Epu, Rep do not give an inevitable", inevitable=None)
def c6_epu_only(mut):
    count, bad, first = modal(
        ("occ", "timed"), lambda v, f: (mut or not f.inev) and any(
            t < u for t in gap(v) for u in v.occ[1]) and v.dom - v.timed,
        lambda v, f: not f.inev)
    return count, bad, first


@check("T37c: Deb_c read in r, premises of T37b true, and G; Deb_c is not "
       "internal to r", g_begins=None)
def t37c(mut):
    r = m3.world("gc", ("gc",), 2, g=[1] if mut else [], c=[1])
    s = (r.dom, r.cause)
    st = (s, (frozenset({2}), frozenset()))
    debc = lambda models: r.dom - m3.inevitable(models) <= begun(r, 1) & begun(
        r, 2)
    return m3.witness([
        ("Com_1, Com_2", m3.com(r, 1) and m3.com(r, 2)),
        ("MC_c1, MC_c2", timed(r) <= begun(r, 1) & begun(r, 2)),
        ("Prec, Pc, (b)", m3.prec(r) and m3.pc(*s) and m3.b_holds(4, s[1])),
        ("Deb_c", debc(st)), ("G", m3.necessary(st) == {2}),
        ("Deb_c lost when an empty situation is added",
         not debc(st + (m3.EMPTY,)))])


@check("C23 (P1): Pc_m carries presence along a chain of timed causes",
       pc_only=None, untimed=None)
def p1(mut):
    count = bad = 0
    first = None
    for w in m3.dated_worlds(3, 3):
        if not w.cause or not (m3.pc(w.dom, w.cause) if mut == "pc_only"
                               else m3.pc_m(w)):
            continue
        links = frozenset((y, x) for y, x in w.cause
                          if mut == "untimed" or w.pres[y])
        for z, x in reach(links):
            if w.pres[x] and (w.pres[z] or not mut):
                count += 1
                if not w.pres[x] <= w.pres[z]:
                    bad += 1
                    first = first or w
    return count, bad, first


@check("C23: Cause(a, b), Avec(a, c), Avec(b, e), not Avec(a, e) refute Pc_m",
       avec_ac=None, not_avec=None)
def c23(mut):
    count = bad = 0
    first = None
    for w in m3.dated_worlds(3, 3):
        for (a, b), c, e in itertools.product(w.cause, range(3), range(3)):
            if (together(w, b, e) and (mut == "avec_ac" or together(w, a, c))
                    and (mut == "not_avec" or not together(w, a, e))):
                count += 1
                if m3.pc_m(w):
                    bad += 1
                    first = first or w
    return count, bad, first


@check("C15: Avant(a, b) gives b begun (2)", avec=None)
def c15(mut):
    pairs = [(x, y) for x in range(3) for y in range(3) if x != y]
    rel = together if mut else before
    return m3.implication(
        m3.worlds3(), lambda w: any(rel(w, x, y) for x, y in pairs),
        lambda w: all(y in begun(w, 2) for x, y in pairs if rel(w, x, y)))


@check("C8, N4: without not-E(a), no dated observation refutes Pc",
       absence=None)
def n4(mut):
    def seen(w):
        out = {(k, x, y): v for x in range(3) for y in range(3)
               for k, v in (("C", (x, y) in w.cause),
                            ("B", before(w, x, y)), ("T", together(w, x, y)))}
        out |= {("E", x): True for x in w.dom}
        if mut:
            out |= {("not E", x): True for x in range(3) if x not in w.dom}
        return out
    count = bad = 0
    first = None
    for w in m3.dated_worlds(3, 3):
        if m3.pc(w.dom, w.cause):
            continue
        more = w._replace(dom=w.dom | {y for y, _x in w.cause})
        count += 1
        kept = seen(w).items() <= seen(more).items()
        if not (kept and m3.pc(more.dom, more.cause)):
            bad += 1
            first = first or w
    return count, bad, first


RECORDS = [(p, sign, t) for p in ("F", "L") for sign in (True, False)
           for t in (0, 1)]


def admitted(records, indexed, soft=False):
    kept = dict(records)
    clash = [(a, b) for a, b in itertools.combinations(kept, 2)
             if a[0] == b[0] and a[1] != b[1]
             and (not indexed or a[2] == b[2])]
    out = set()
    for a, b in clash:
        if kept[a] == kept[b]:
            out |= set() if soft and kept[a] else {a, b}
        else:
            out.add(b if kept[a] else a)
    return set(kept) - out


@check("AO (2), D8 (a): no observed change of property stays admitted",
       indexed=None, soft=None)
def ao(mut):
    count = bad = 0
    first = None
    for size in range(1, len(RECORDS) + 1):
        for chosen in itertools.combinations(RECORDS, size):
            changes = [(a, b) for a, b in itertools.combinations(chosen, 2)
                       if a[0] == b[0] and a[1] != b[1] and a[2] != b[2]]
            if not changes:
                continue
            for flags in itertools.product((True, False), repeat=size):
                rest = admitted(list(zip(chosen, flags)), mut == "indexed",
                                mut == "soft")
                count += 1
                if any(a in rest and b in rest for a, b in changes):
                    bad += 1
                    first = first or (chosen, flags)
    return count, bad, first


@check("AO (2): both records of a lone change retired iff in the same case",
       soft=None)
def ao_same(mut):
    count = bad = 0
    first = None
    pair = (("F", True, 0), ("F", False, 1))
    for flags in itertools.product((True, False), repeat=2):
        rest = admitted(list(zip(pair, flags)), False, mut == "soft")
        want = set() if flags[0] == flags[1] else {
            pair[0] if flags[0] else pair[1]}
        count += 1
        if rest != want:
            bad += 1
            first = first or flags
    return count, bad, first


@check("Na-1 limit: a change of presence is stated without contradiction",
       at_both=None)
def presence_change(mut):
    w = m3.world("abg", (), 2, a=[0, 1] if mut else [0], b=[0], g=[1])
    return m3.witness([("Avec(a, e1)", together(w, 0, 1)),
                       ("not Avec(a, e2)", not together(w, 0, 2)),
                       ("e1, e2 exist", {1, 2} <= w.dom)])


def bases_check(atoms, table, value):
    base = {}
    for x in (0, 1):
        found = []
        for m in subsets(a for a in atoms if a != ("E", x)):
            if len(m) > 2 or any(f <= m for f in found):
                continue
            if all(value(("E", x), w, den) for w, den in table
                   if all(value(a, w, den) for a in m)):
                found.append(m)
        base[x] = found

    def on(w, x):
        return {y for m in base[x] if all(value(a, w, (0, 1)) for a in m)
                for a in m for y in a[1:] if y != x}
    return on


def static_value(atom, w, den):
    objs = tuple(den[a] for a in atom[1:])
    if atom[0] == "E":
        return objs[0] in w.dom
    if atom[0] == "C":
        return objs in w.cause
    if atom[0] == "B":
        return before(w, *objs)
    if atom[0] == "T":
        return together(w, *objs)
    return any(u - t == 1 for t in w.pres[objs[0]] for u in w.pres[objs[1]])


STATIC = [("E", 0), ("E", 1), ("C", 0, 1), ("C", 1, 0)]
DENS = list(itertools.product((0, 1), repeat=2))


@check("D23, stipulated, linked and barred from bases: T12e and G kept",
       before=None, together=None, duration=None)
def d23(mut):
    extra = {None: [], "before": [("B", 0, 1), ("B", 1, 0)],
             "together": [("T", 0, 1)],
             "duration": [("D", 0, 1), ("D", 1, 0)]}[mut]
    table = [(w, den) for w in m3.dated_worlds(2, 2) for den in DENS]
    on = bases_check(STATIC + extra, table, static_value)
    count = bad = 0
    first = None
    for w in m3.dated_worlds(2, 2):
        for other in m3.dated_worlds(2, 1):
            st = tuple((v.dom, v.cause) for v in (w, other))
            count += 1
            t12e = all(on(v, x) == causes(v, x) for v in (w, other)
                       for x in (0, 1))
            new = any(not on(w, x) and not on(other, x)
                      for x in m3.inevitable(st))
            if not t12e or new != bool(m3.necessary(st)):
                bad += 1
                first = first or (w, other)
    return count, bad, first


@check("F(a, e) with a free extension, admitted in bases: T12e kept",
       existence=None)
def fae(mut):
    couples = [(x, y) for x in (0, 1) for y in (0, 1)]
    models = [(d, c, r) for d, c in m3.static_worlds(2)
              for r in subsets(couples)
              if not mut or all(x in d for x, _e in r)]

    def value(atom, m, den):
        objs = tuple(den[a] for a in atom[1:])
        return (objs[0] in m[0] if atom[0] == "E" else
                objs in m[1] if atom[0] == "C" else objs in m[2])
    atoms = STATIC + [("R", x, y) for x, y in couples]
    table = [(m, den) for m in models for den in DENS]
    on = bases_check(atoms, table, value)
    count = bad = 0
    first = None
    for m in models:
        for x in (0, 1):
            count += 1
            if on(m, x) != {y for y, z in m[1] if z == x}:
                bad += 1
                first = first or m
    return count, bad, first


STEP = 1000


def verdict(pos, neg, drop=None):
    """Failure cases of the dated canonical lemma for a finite set."""
    names = sorted({x for a in pos | neg for x in a[1:3]
                    if isinstance(x, str)})
    link = {x: x for x in names}

    def root(x):
        while link[x] != x:
            x = link[x]
        return x
    for a in pos:
        if a[0] == "=":
            link[root(a[1])] = root(a[2])

    def norm(a):
        return (a[0], *(root(x) for x in a[1:3]), *a[3:])
    p, n = {norm(a) for a in pos}, {norm(a) for a in neg}
    dated = {x for a in p if a[0] in "BTD" for x in a[1:3]}
    if any(a[0] == "=" and a[1] == a[2] for a in n):
        return "identity"
    if any(a in p for a in n if a[0] in "EC"):
        return "same atom"
    if any(a[0] == "C" and (a[1] == a[2] or ("E", a[2], a[2]) in n) for a in p):
        return "cause"
    if drop != "absent" and any(("E", x, x) in n for x in dated):
        return "timed and absent"
    own = {x: [f"{x}*"] for x in dated}
    var, edges = 0, []
    for a in sorted(p) + sorted(n):
        if a[0] not in "BTD" or a in n and not (
                a[0] == "B" and {a[1], a[2]} <= dated) or a in p and a[
                    0] == "B":
            continue
        u, v = f"{var}u", f"{var}v"
        var += 1
        if a in p and a[0] == "T":
            own[a[1]].append(u)
            if a[1] != a[2]:
                own[a[2]].append(u)
            continue
        own[a[1]].append(u)
        own[a[2]].append(v)
        if a[0] == "D":
            edges += [(u, v, a[3] * STEP), (v, u, -a[3] * STEP)]
        else:
            edges.append((u, v, 0))
    for a in p:
        if a[0] == "B":
            edges += [(v, u, -1) for u in own[a[1]] for v in own[a[2]]]
    ids = sorted({v for vs in own.values() for v in vs})
    far = 10 ** 9
    d = {(u, v): 0 if u == v else far for u in ids for v in ids}
    for u, v, c in edges:
        if u == v and c < 0:
            return "cycle" if drop != "cycle" else None
        d[u, v] = min(d[u, v], c)
    for w, u, v in itertools.product(ids, repeat=3):
        if d[u, w] + d[w, v] < d[u, v]:
            d[u, v] = d[u, w] + d[w, v]
    if any(d[u, u] < 0 for u in ids):
        return "cycle" if drop != "cycle" else None
    for a in n:
        if a[0] in "TD" and {a[1], a[2]} <= dated and drop != "forced":
            q = a[3] * STEP if a[0] == "D" else 0
            if any(d[u, v] == q and d[v, u] == -q
                   for u in own[a[1]] for v in own[a[2]]):
                return "forced"
    return None


def compare(atoms, diagrams, drop):
    sat = set()
    for full in diagrams:
        choice = [((i, 1), None) if full >> i & 1 else ((i, 0), None)
                  for i in range(len(atoms))]
        for picks in itertools.product(*choice):
            sat.add((sum(1 << c[0] for c in picks if c and c[1]),
                     sum(1 << c[0] for c in picks if c and not c[1])))
    count = bad = 0
    first, seen = None, Counter()
    full = (1 << len(atoms)) - 1
    for signs in itertools.product((0, 1, 2), repeat=len(atoms)):
        pos = frozenset(a for a, s in zip(atoms, signs) if s == 1)
        neg = frozenset(a for a, s in zip(atoms, signs) if s == 2)
        key = (sum(1 << i for i, s in enumerate(signs) if s == 1),
               sum(1 << i for i, s in enumerate(signs) if s == 2))
        why = verdict(pos, neg, drop)
        count += 1
        seen[why] += 1
        if (why is None) != (key in sat):
            bad += 1
            first = first or (sorted(pos), sorted(neg), why)
    return count, bad, first, dict(seen)


def read(atoms, value):
    return sum(1 << i for i, a in enumerate(atoms) if value(a))


def order(p, q):
    return bool(p and q) and p < (q & -q)


@check("Dated canonical lemma, socle and order, two names: the failure "
       "cases are complete", absent=None, cycle=None, forced=None)
def lemma_two(mut):
    atoms = [("=", "a", "b"), ("E", "a", "a"), ("E", "b", "b"),
             ("C", "a", "b"), ("B", "a", "b"), ("B", "b", "a"),
             ("T", "a", "a"), ("T", "b", "b"), ("T", "a", "b")]
    found = set()
    for w in m3.dated_worlds(2, 4):
        bits = [sum(1 << t for t in p) for p in w.pres]
        for da, db in DENS:
            den = {"a": da, "b": db}

            def value(a):
                x, y = den[a[1]], den[a[2]]
                return {"=": x == y, "E": x in w.dom, "C": (x, y) in w.cause,
                        "B": order(bits[x], bits[y]),
                        "T": bool(bits[x] & bits[y])}[a[0]]
            found.add(read(atoms, value))
    return compare(atoms, found, mut)


@check("Dated canonical lemma, order, three names: the failure cases are "
       "complete", cycle=None)
def lemma_three(mut):
    atoms = [("B", x, y) for x in "abc" for y in "abc" if x != y] + [
        ("T", x, y) for x, y in ("ab", "ac", "bc")]
    found = set()
    for pres in itertools.product(range(1 << 6), repeat=3):
        den = dict(zip("abc", pres))
        found.add(read(atoms, lambda a: order(den[a[1]], den[a[2]])
                       if a[0] == "B" else bool(den[a[1]] & den[a[2]])))
    return compare(atoms, found, mut)


@check("Dated canonical lemma, durations, two names, thirds of a unit: the "
       "failure cases are complete", cycle=None, forced=None)
def lemma_durations(mut):
    atoms = [("B", "a", "b"), ("B", "b", "a"), ("T", "a", "a"),
             ("T", "a", "b"), ("D", "a", "b", 1), ("D", "b", "a", 1),
             ("D", "a", "a", 1), ("D", "a", "b", 2)]
    found = set()
    for pres in itertools.product(range(1 << 10), repeat=2):
        den = dict(zip("ab", pres))
        found.add(read(atoms, lambda a: order(den[a[1]], den[a[2]])
                       if a[0] == "B" else bool(den[a[1]] & den[a[2]])
                       if a[0] == "T" else
                       bool(den[a[1]] << 3 * a[3] & den[a[2]])))
    return compare(atoms, found, mut)


@check("Sc-10, as reworded in the debate: satisfiable without the clause "
       "of the single instant", single=None)
def sc10(mut):
    n = 30
    c = [{0, 1}] * n
    b = {2}
    lits = [all(1 in {u - t for t in c[i] for u in c[i + 1]}
                for i in range(n - 1)),
            all(max(p) < min(b) for p in c)]
    if mut:
        lits.append(all(1 not in {u - t for t in p for u in p} for p in c))
    return m3.witness(list(zip(("Dur_1(cn, cn+1)", "Avant(cn, b)",
                                "not Dur_1(cn, cn)"), lits)))


def main(mutant=None):
    target, option = MUTANTS[mutant] if mutant else (None, None)
    failed = []
    for name, f in CHECKS.items():
        count, bad, first, *note = f(option if name == target else None)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name)
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} bad={bad}"
              f"{' ; ' + str(note[0]) if note else ''}"
              f"{' ; first: ' + str(first) if bad else ''}")
    print(f"checks: {len(CHECKS)} ; checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = set(CHECKS) - {t for t, _o in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[2:3] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   C3 first, Com_1: Prec_f, MC_c, H2_s, a contingent: box not-G: count=868 bad=0
ok   C3 first, Cnt_1: Prec_f, MC_c, H2_s, a contingent: box not-G: count=7425 bad=0
ok   C14 clause, Cnt_1: MC_c with a timed thing gives a contingent: count=177044 bad=0
ok   C14 clause, Com_1: no finite model with MC_c and Prec_f: count=20457 bad=0
ok   C5, Ct, MC_c1, Com_1: Pr_c: count=2364746 bad=0
ok   C5, 1: with E1, Pc, (b), an uncaused inevitable out of time: count=141428 bad=0
ok   C5, 1: with Pc everywhere and Pn_i, G: count=6146 bad=0
ok   C5 mirror, HT0, MC_c1, Com_1: box not-G: count=1475838 bad=0
ok   C5 mirror, HT0, MC_c1, Cnt_1: no inevitable: count=41708 bad=0
ok   C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G: count=868 bad=0
ok   C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G: count=2300 bad=0
ok   C14 clause, Cnt_2: MC_c with a timed thing gives a contingent: count=43792 bad=0
ok   C14 clause, Com_2: no finite model with MC_c and Prec_f: count=3006 bad=0
ok   C5, Ct, MC_c2, Com_2: Pr_c: count=356180 bad=0
ok   C5, 2: with E1, Pc, (b), an uncaused inevitable out of time: count=40838 bad=0
ok   C5, 2: with Pc everywhere and Pn_i, G: count=1946 bad=0
ok   C5 mirror, HT0, MC_c2, Com_2: box not-G: count=134316 bad=0
ok   C5 mirror, HT0, MC_c2, Cnt_2: no inevitable: count=5896 bad=0
ok   C3 second: Prec_f, no necessary being in time, H2_s, a contingent: box not-G: count=87951 bad=0
ok   H2_d gives H2_s: count=5121489 bad=0
ok   T29a: G and H2_s give Pr_c: count=643695 bad=0
ok   C4 line 2: MC_p, Prec_f: an uncaused thing has begun (1): count=2105 bad=0
ok   C4 line 2: with Pr_c in r, that thing is inevitable: count=168109 bad=0
ok   C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay: count=8002 bad=0
ok   C4 line 3: MC_p, Prec_f, Pr_i: a contingent without a cause: count=15101 bad=0
ok   C4 line 3: Pr_i alone gives box not-G: count=2759289 bad=0
ok   C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G: count=6557 bad=0
ok   C4: MC_p, Prec_f, Pr_c and Cnt_1 are not true together: count=168109 bad=0
ok   C4: under Pc and HT0, Prec gives Prec_f: count=1737 bad=0
ok   C6: Deb_c2 and a timed thing not begun (2): an inevitable: count=2914484 bad=0
ok   C6: Deb_c2 and an occupied first instant: an inevitable: count=2914484 bad=0
ok   C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G: count=46556 bad=0
ok   C6: Real (PI_d granted), Suiv, a thing present now: an inevitable: count=3422148 bad=0
ok   C6: Real, Suiv, a thing present now, Pn_i, Pc, (b_L4): G: count=64356 bad=0
ok   C6: Epu (PI_d granted), Rep: a thing out of time or an inevitable: count=4669688 bad=0
ok   C6: Epu, Rep do not give an inevitable: count=6624 bad=0
ok   T37c: Deb_c read in r, premises of T37b true, and G; Deb_c is not internal to r: count=6 bad=0
ok   C23 (P1): Pc_m carries presence along a chain of timed causes: count=13470 bad=0
ok   C23: Cause(a, b), Avec(a, c), Avec(b, e), not Avec(a, e) refute Pc_m: count=49056 bad=0
ok   C15: Avant(a, b) gives b begun (2): count=12864 bad=0
ok   C8, N4: without not-E(a), no dated observation refutes Pc: count=3195 bad=0
ok   AO (2), D8 (a): no observed change of property stays admitted: count=5936 bad=0
ok   AO (2): both records of a lone change retired iff in the same case: count=4 bad=0
ok   Na-1 limit: a change of presence is stated without contradiction: count=3 bad=0
ok   D23, stipulated, linked and barred from bases: T12e and G kept: count=3910 bad=0
ok   F(a, e) with a free extension, admitted in bases: T12e kept: count=288 bad=0
ok   Dated canonical lemma, socle and order, two names: the failure cases are complete: count=19683 bad=0 ; {None: 4640, 'forced': 1824, 'cycle': 2592, 'timed and absent': 6010, 'cause': 3159, 'same atom': 1458}
ok   Dated canonical lemma, order, three names: the failure cases are complete: count=19683 bad=0 ; {None: 7104, 'cycle': 12579}
ok   Dated canonical lemma, durations, two names, thirds of a unit: the failure cases are complete: count=6561 bad=0 ; {None: 2792, 'forced': 1204, 'cycle': 2565}
ok   Sc-10, as reworded in the debate: satisfiable without the clause of the single instant: count=2 bad=0
checks: 50 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [C3 first, Com_1: Prec_f, MC_c, H2_s, a contingent: box not-G | com]
exit=1 target alone [C3 first, Com_1: Prec_f, MC_c, H2_s, a contingent: box not-G | precf]
exit=1 target alone [C3 first, Com_1: Prec_f, MC_c, H2_s, a contingent: box not-G | h2]
exit=1 target alone [C3 first, Com_1: Prec_f, MC_c, H2_s, a contingent: box not-G | contingent]
exit=1 target alone [C3 first, Cnt_1: Prec_f, MC_c, H2_s, a contingent: box not-G | cnt]
exit=1 target alone [C3 first, Cnt_1: Prec_f, MC_c, H2_s, a contingent: box not-G | precf]
exit=1 target alone [C3 first, Cnt_1: Prec_f, MC_c, H2_s, a contingent: box not-G | h2]
exit=1 target alone [C3 first, Cnt_1: Prec_f, MC_c, H2_s, a contingent: box not-G | contingent]
exit=1 target alone [C14 clause, Cnt_1: MC_c with a timed thing gives a contingent | cnt]
exit=1 target alone [C14 clause, Cnt_1: MC_c with a timed thing gives a contingent | timed]
exit=1 target alone [C14 clause, Com_1: no finite model with MC_c and Prec_f | com]
exit=1 target alone [C14 clause, Com_1: no finite model with MC_c and Prec_f | timed]
exit=1 target alone [C5, Ct, MC_c1, Com_1: Pr_c | ct]
exit=1 target alone [C5, Ct, MC_c1, Com_1: Pr_c | com]
exit=1 target alone [C5, 1: with E1, Pc, (b), an uncaused inevitable out of time | ct]
exit=1 target alone [C5, 1: with E1, Pc, (b), an uncaused inevitable out of time | com]
exit=1 target alone [C5, 1: with E1, Pc, (b), an uncaused inevitable out of time | pc]
exit=1 target alone [C5, 1: with E1, Pc, (b), an uncaused inevitable out of time | b]
exit=1 target alone [C5, 1: with E1, Pc, (b), an uncaused inevitable out of time | e1]
exit=1 target alone [C5, 1: with Pc everywhere and Pn_i, G | pc_all]
exit=1 target alone [C5, 1: with Pc everywhere and Pn_i, G | pni]
exit=1 target alone [C5 mirror, HT0, MC_c1, Com_1: box not-G | ht0]
exit=1 target alone [C5 mirror, HT0, MC_c1, Com_1: box not-G | com]
exit=1 target alone [C5 mirror, HT0, MC_c1, Cnt_1: no inevitable | ht0]
exit=1 target alone [C5 mirror, HT0, MC_c1, Cnt_1: no inevitable | cnt]
exit=1 target alone [C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G | com]
exit=1 target alone [C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G | precf]
exit=1 target alone [C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G | h2]
exit=1 target alone [C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G | contingent]
exit=1 target alone [C3 first, Com_2: Prec_f, MC_c, H2_s, a contingent: box not-G | mc]
exit=1 target alone [C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G | cnt]
exit=1 target alone [C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G | precf]
exit=1 target alone [C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G | h2]
exit=1 target alone [C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G | contingent]
exit=1 target alone [C3 first, Cnt_2: Prec_f, MC_c, H2_s, a contingent: box not-G | mc]
exit=1 target alone [C14 clause, Cnt_2: MC_c with a timed thing gives a contingent | cnt]
exit=1 target alone [C14 clause, Cnt_2: MC_c with a timed thing gives a contingent | timed]
exit=1 target alone [C14 clause, Cnt_2: MC_c with a timed thing gives a contingent | mc]
exit=1 target alone [C14 clause, Com_2: no finite model with MC_c and Prec_f | com]
exit=1 target alone [C14 clause, Com_2: no finite model with MC_c and Prec_f | timed]
exit=1 target alone [C14 clause, Com_2: no finite model with MC_c and Prec_f | mc]
exit=1 target alone [C5, Ct, MC_c2, Com_2: Pr_c | ct]
exit=1 target alone [C5, Ct, MC_c2, Com_2: Pr_c | com]
exit=1 target alone [C5, Ct, MC_c2, Com_2: Pr_c | mc]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | ct]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | com]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | pc]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | b]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | e1]
exit=1 target alone [C5, 2: with E1, Pc, (b), an uncaused inevitable out of time | mc]
exit=1 target alone [C5, 2: with Pc everywhere and Pn_i, G | pc_all]
exit=1 target alone [C5, 2: with Pc everywhere and Pn_i, G | pni]
exit=1 target alone [C5 mirror, HT0, MC_c2, Com_2: box not-G | ht0]
exit=1 target alone [C5 mirror, HT0, MC_c2, Com_2: box not-G | com]
exit=1 target alone [C5 mirror, HT0, MC_c2, Com_2: box not-G | mc]
exit=1 target alone [C5 mirror, HT0, MC_c2, Cnt_2: no inevitable | ht0]
exit=1 target alone [C5 mirror, HT0, MC_c2, Cnt_2: no inevitable | cnt]
exit=1 target alone [C5 mirror, HT0, MC_c2, Cnt_2: no inevitable | mc]
exit=1 target alone [C3 second: Prec_f, no necessary being in time, H2_s, a contingent: box not-G | precf]
exit=1 target alone [C3 second: Prec_f, no necessary being in time, H2_s, a contingent: box not-G | nht]
exit=1 target alone [C3 second: Prec_f, no necessary being in time, H2_s, a contingent: box not-G | h2]
exit=1 target alone [C3 second: Prec_f, no necessary being in time, H2_s, a contingent: box not-G | contingent]
exit=1 target alone [H2_d gives H2_s | converse]
exit=1 target alone [T29a: G and H2_s give Pr_c | g]
exit=1 target alone [T29a: G and H2_s give Pr_c | h2]
exit=1 target alone [C4 line 2: MC_p, Prec_f: an uncaused thing has begun (1) | mcp]
exit=1 target alone [C4 line 2: MC_p, Prec_f: an uncaused thing has begun (1) | precf]
exit=1 target alone [C4 line 2: with Pr_c in r, that thing is inevitable | prc]
exit=1 target alone [C4 line 2: with Pr_c in r, that thing is inevitable | mcp]
exit=1 target alone [C4 line 2: with Pr_c in r, that thing is inevitable | precf]
exit=1 target alone [C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay | pc_all]
exit=1 target alone [C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay | pni]
exit=1 target alone [C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay | prc]
exit=1 target alone [C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay | mcp]
exit=1 target alone [C4 line 2: with Pc everywhere and Pn_i, G, without (b) or delay | precf]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Pr_i: a contingent without a cause | mcp]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Pr_i: a contingent without a cause | precf]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Pr_i: a contingent without a cause | pri]
exit=1 target alone [C4 line 3: Pr_i alone gives box not-G | pri]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G | mcp]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G | precf]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G | cnt]
exit=1 target alone [C4 line 3: MC_p, Prec_f, Cnt_1, H2_s: box not-G | h2]
exit=1 target alone [C4: MC_p, Prec_f, Pr_c and Cnt_1 are not true together | mcp]
exit=1 target alone [C4: MC_p, Prec_f, Pr_c and Cnt_1 are not true together | precf]
exit=1 target alone [C4: MC_p, Prec_f, Pr_c and Cnt_1 are not true together | prc]
exit=1 target alone [C4: under Pc and HT0, Prec gives Prec_f | pc]
exit=1 target alone [C4: under Pc and HT0, Prec gives Prec_f | ht0]
exit=1 target alone [C4: under Pc and HT0, Prec gives Prec_f | prec]
exit=1 target alone [C6: Deb_c2 and a timed thing not begun (2): an inevitable | debc]
exit=1 target alone [C6: Deb_c2 and a timed thing not begun (2): an inevitable | unbegun]
exit=1 target alone [C6: Deb_c2 and an occupied first instant: an inevitable | debc]
exit=1 target alone [C6: Deb_c2 and an occupied first instant: an inevitable | zero]
exit=1 target alone [C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G | debc]
exit=1 target alone [C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G | zero]
exit=1 target alone [C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G | pni]
exit=1 target alone [C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G | pc_all]
exit=1 target alone [C6: Deb_c2, occupied first instant, Pn_i, Pc, (b_L4): G | b_l4]
exit=1 target alone [C6: Real (PI_d granted), Suiv, a thing present now: an inevitable | real]
exit=1 target alone [C6: Real (PI_d granted), Suiv, a thing present now: an inevitable | suiv]
exit=1 target alone [C6: Real (PI_d granted), Suiv, a thing present now: an inevitable | now]
exit=1 target alone [C6: Real, Suiv, a thing present now, Pn_i, Pc, (b_L4): G | pni]
exit=1 target alone [C6: Real, Suiv, a thing present now, Pn_i, Pc, (b_L4): G | pc_all]
exit=1 target alone [C6: Real, Suiv, a thing present now, Pn_i, Pc, (b_L4): G | b_l4]
exit=1 target alone [C6: Epu (PI_d granted), Rep: a thing out of time or an inevitable | epu]
exit=1 target alone [C6: Epu (PI_d granted), Rep: a thing out of time or an inevitable | rep]
exit=1 target alone [C6: Epu, Rep do not give an inevitable | inevitable]
exit=1 target alone [T37c: Deb_c read in r, premises of T37b true, and G; Deb_c is not internal to r | g_begins]
exit=1 target alone [C23 (P1): Pc_m carries presence along a chain of timed causes | pc_only]
exit=1 target alone [C23 (P1): Pc_m carries presence along a chain of timed causes | untimed]
exit=1 target alone [C23: Cause(a, b), Avec(a, c), Avec(b, e), not Avec(a, e) refute Pc_m | avec_ac]
exit=1 target alone [C23: Cause(a, b), Avec(a, c), Avec(b, e), not Avec(a, e) refute Pc_m | not_avec]
exit=1 target alone [C15: Avant(a, b) gives b begun (2) | avec]
exit=1 target alone [C8, N4: without not-E(a), no dated observation refutes Pc | absence]
exit=1 target alone [AO (2), D8 (a): no observed change of property stays admitted | indexed]
exit=1 target alone [AO (2), D8 (a): no observed change of property stays admitted | soft]
exit=1 target alone [AO (2): both records of a lone change retired iff in the same case | soft]
exit=1 target alone [Na-1 limit: a change of presence is stated without contradiction | at_both]
exit=1 target alone [D23, stipulated, linked and barred from bases: T12e and G kept | before]
exit=1 target alone [D23, stipulated, linked and barred from bases: T12e and G kept | together]
exit=1 target alone [D23, stipulated, linked and barred from bases: T12e and G kept | duration]
exit=1 target alone [F(a, e) with a free extension, admitted in bases: T12e kept | existence]
exit=1 target alone [Dated canonical lemma, socle and order, two names: the failure cases are complete | absent]
exit=1 target alone [Dated canonical lemma, socle and order, two names: the failure cases are complete | cycle]
exit=1 target alone [Dated canonical lemma, socle and order, two names: the failure cases are complete | forced]
exit=1 target alone [Dated canonical lemma, order, three names: the failure cases are complete | cycle]
exit=1 target alone [Dated canonical lemma, durations, two names, thirds of a unit: the failure cases are complete | cycle]
exit=1 target alone [Dated canonical lemma, durations, two names, thirds of a unit: the failure cases are complete | forced]
exit=1 target alone [Sc-10, as reworded in the debate: satisfiable without the clause of the single instant | single]
mutants: 129 ; checks: 50 ; checks without a mutant: []
```

### `check_m3_retained_infinite.py` : complément par troncature (vérificateur)

```python
"""Retained objections of M3 on infinite times, by truncation.

Built on check_m3_infinite.py (first round), whose path is the first argument.
Usage: check_m3_retained_infinite.py check_m3_infinite.py [--mutant NAME |
--all-mutants]
"""
import importlib.util
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor
from fractions import Fraction

spec = importlib.util.spec_from_file_location("base", sys.argv[1])
base = importlib.util.module_from_spec(spec)
spec.loader.exec_module(base)
Time, theses, claims, N = base.Time, base.theses, base.claims, base.N
CHECKS, MUTANTS = {}, {}


def check(name, *mutants):
    def add(f):
        CHECKS[name] = f
        for key in mutants:
            MUTANTS[f"{name} | {key}"] = (name, key)
        return f
    return add


def mc_o(m):
    return all(any(all(m.at(t) - m.at(u) <= bound for u in m.before(t, 2)
                       if m.occupied(u)) for bound in (4 * N,))
               for t in m.instants(0)[-3:] + m.instants(0)[:1]
               if m.occupied(t))


ROWS = [(m, theses(m), mc_o(m)) for m in base.library("ab")]


def rows(ante, concl):
    kept = [r for r in ROWS if ante(r)]
    return len(kept), [r[0].blocks for r in kept if not concl(r)]


for KEY in ("MC_t", "MC_d", "MC_v", "MC_p"):
    @check(f"C4: {KEY} gives MC_o", "premise dropped")
    def bound(mut, key=KEY):
        return rows(lambda r: mut or r[1][key], lambda r: r[2])


@check("C4: MC_o is MC_d or MC_v, in a non-empty time", "MC_d alone",
       "MC_v alone")
def same(mut):
    return rows(lambda r: r[0].blocks, lambda r: r[2] == (
        r[1]["MC_d"] and mut != "MC_v alone"
        or r[1]["MC_v"] and mut != "MC_d alone"))


@check("C18: Etp, no instant after infinitely many, gives MC_t", "converse")
def etp(mut):
    def strong(m):
        return not any(base.pi_n(m, t) for t in m.instants(0))
    if mut:
        return rows(lambda r: r[1]["MC_t"], lambda r: strong(r[0]))
    return rows(lambda r: strong(r[0]), lambda r: r[1]["MC_t"])


@check("C3, Com_i, clause of C14: c_n at -n, c_(n+1) cause of c_n",
       "all at one instant", "c_1 without a cause")
def c3(mut):
    at_once = mut == "all at one instant"
    m = Time("p", lambda x, t: True, lambda top: range(1, top + 1)) if (
        at_once) else base.family("u", 0)
    top = N * 9
    cause = {(n + 1, n) for n in range(2 if mut and not at_once else 1, top)}
    place = (lambda n: (0, 1)) if at_once else (lambda n: (0, n))
    got = theses(m)
    return claims([
        ("something is in time", any(m.holds(1, t) for t in m.instants(0))),
        ("MC_c1, MC_c2", got["MC_c1"] and got["MC_c2"] or at_once),
        ("every cause before its effect, both in time",
         all(m.at(place(y)) < m.at(place(x)) for y, x in cause)),
        ("Com: every c_n below the truncation has a cause",
         {x for _y, x in cause} == set(range(1, top)))])


@check("C4 line 2 needs Prec_f: w_n out of time, w_(n+1) cause of w_n, "
       "w_1 cause of a at 0", "w_1 in time, before a", "cycle")
def c4(mut):
    top = N * 9
    cause = {(n + 1, n) for n in range(top)}
    if mut == "cycle":
        cause.add((0, top // 2))
    pres = {0: 0}
    if mut and "before" in mut:
        pres[1] = -1
    seen, stack = set(), [0]
    while stack:
        x = stack.pop()
        for y, z in cause:
            if z == x and y not in seen:
                seen.add(y)
                stack.append(y)
    begun_uncaused = {x for x in pres if x not in {z for _y, z in cause}}
    return claims([
        ("Prec", all(pres[y] < pres[x] for y, x in cause
                     if y in pres and x in pres)),
        ("a alone in time: the first occupant", set(pres) == {0}),
        ("every begun thing has a cause", not begun_uncaused),
        ("every w_n below the truncation has a cause",
         {z for _y, z in cause} >= set(range(top))),
        ("no cycle through a", 0 not in seen)])


@check("T37b: sequences of every finite length without an infinite one",
       "one endless branch")
def lengths(mut):
    top = 40
    cause = {}
    for n in range(1, top + 1):
        cause.setdefault("x", []).append((n, 1))
        for k in range(1, n):
            cause[n, k] = [(n, k + 1)]
    if mut:
        cause[1, 1] = [(1, 1)]

    def longest(n):
        k, steps = (n, 1), 1
        while k in cause and steps <= 2 * top:
            k, steps = cause[k][0], steps + 1
        return steps
    found = [longest(n) for n in range(1, top + 1)]
    return claims([("every length up to the bound",
                    set(range(2 if mut else 1, top + 1)) <= set(found)),
                   ("every branch ends", max(found) <= top)])


def main(mutant=None):
    target, option = MUTANTS[mutant] if mutant else (None, None)
    failed = []
    for name, f in CHECKS.items():
        count, bad = f(option if name == target else None)
        ok = count > 0 and not bad
        if not ok:
            failed.append(name)
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} "
              f"bad={len(bad)}{' ; first: ' + str(bad[0]) if bad else ''}")
    print(f"checks: {len(CHECKS)} ; checks failed: {len(failed)}")
    for name in failed:
        print(f"failed: {name}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = set(CHECKS) - {t for t, _o in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[2:3] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   C4: MC_t gives MC_o: count=292 bad=0
ok   C4: MC_d gives MC_o: count=584 bad=0
ok   C4: MC_v gives MC_o: count=219 bad=0
ok   C4: MC_p gives MC_o: count=318 bad=0
ok   C4: MC_o is MC_d or MC_v, in a non-empty time: count=876 bad=0
ok   C18: Etp, no instant after infinitely many, gives MC_t: count=84 bad=0
ok   C3, Com_i, clause of C14: c_n at -n, c_(n+1) cause of c_n: count=4 bad=0
ok   C4 line 2 needs Prec_f: w_n out of time, w_(n+1) cause of w_n, w_1 cause of a at 0: count=5 bad=0
ok   T37b: sequences of every finite length without an infinite one: count=2 bad=0
checks: 9 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [C4: MC_t gives MC_o | premise dropped]
exit=1 target alone [C4: MC_d gives MC_o | premise dropped]
exit=1 target alone [C4: MC_v gives MC_o | premise dropped]
exit=1 target alone [C4: MC_p gives MC_o | premise dropped]
exit=1 target alone [C4: MC_o is MC_d or MC_v, in a non-empty time | MC_d alone]
exit=1 target alone [C4: MC_o is MC_d or MC_v, in a non-empty time | MC_v alone]
exit=1 target alone [C18: Etp, no instant after infinitely many, gives MC_t | converse]
exit=1 target alone [C3, Com_i, clause of C14: c_n at -n, c_(n+1) cause of c_n | all at one instant]
exit=1 target alone [C3, Com_i, clause of C14: c_n at -n, c_(n+1) cause of c_n | c_1 without a cause]
exit=1 target alone [C4 line 2 needs Prec_f: w_n out of time, w_(n+1) cause of w_n, w_1 cause of a at 0 | w_1 in time, before a]
exit=1 target alone [C4 line 2 needs Prec_f: w_n out of time, w_(n+1) cause of w_n, w_1 cause of a at 0 | cycle]
exit=1 target alone [T37b: sequences of every finite length without an infinite one | one endless branch]
mutants: 12 ; checks: 9 ; checks without a mutant: []
```

## M3, recontrôle après corrections (2026-12-23)

Contrôles du vérificateur sur ce que le formalisateur a écrit en appliquant les corrections D-1 à D-33 (commits 79f6a5a, 0dc20ff, 2754226). Verdicts : [vérificateur, recontrôle](../modules/m3/tour2/verificateur-recontrole.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule.

`check_m3_recheck.py` et `check_m3_other.py` chargent `check_m3.py` (section « M3, premier tour (2026-12-23) »), passé en premier argument et non modifié. `table.json` est produit par `--build` ; il n'est pas reproduit ici. `count` est l'effectif de l'antécédent ; un contrôle échoue si ce nombre est nul. Chaque mutant retire une prémisse ou altère un modèle, dans un seul contrôle, tourne dans son propre processus, et doit sortir en 1 avec ce contrôle pour seul échec.

| Commande | Code | Résultat | Durée |
|---|---|---|---|
| `python3 -I check_m3_recheck.py check_m3.py table.json --build` | 0 | 109 489 024 couples de situations | 64 s |
| `python3 -I check_m3_recheck.py check_m3.py table.json` | 0 | 32 contrôles, 0 échec | moins de 1 s |
| `python3 -I check_m3_recheck.py check_m3.py table.json --all-mutants` | 0 | 167 mutants, tous en 1, cible seule | 2 s environ |
| `python3 -I check_m3_witnesses.py` | 0 | 240 modèles, 1 630 clauses, 0 échec | moins de 1 s |
| `python3 -I check_m3_witnesses.py --all-mutants` | 0 | 240 mutants, tous en 1, cible seule | |
| `python3 -I check_m3_other.py check_m3.py` | 0 | 22 contrôles, 0 échec | 1 s |
| `python3 -I check_m3_other.py check_m3.py --all-mutants` | 0 | 49 mutants, tous en 1, cible seule | 8 s |

Deux défauts des scripts, corrigés avant les passages ci-dessus : l'affichage « without » du premier rendait des lignes vides quand des contre-exemples existaient ; le second donnait à tort une seconde situation au modèle 1.

Bornes. Routes : première situation de trois objets, avec trois instants au plus, ou un passé non borné suivi de deux instants, chaque chose y étant présente à aucun instant, à tous, aux pairs ou aux impairs ; seconde situation absente, ou de domaine et de cause quelconques sur trois objets. Témoins : deux profondeurs, 6 et 12, une clause devant y avoir la même valeur. Autres contrôles : trois objets et trois instants, ou quatre objets sans temps pour (b), (b_fin) et (b_ens) ; donnée de durée, sept instants ; second exemple de T35, six termes au plus sur huit instants, et vingt-neuf parties finies ; D21 (b), deux objets et trois instants.

Encodage. Dans les routes, les hypothèses sont lues dans la première situation, sauf mention « All » ; Fin et Préc_ε y sont accordées par la borne du domaine. Dans `check_m3_witnesses.py`, chaque témoin est lu ainsi, puis avec les hypothèses lues dans toute situation ; la liste « holds in r, not with the premises read in every situation » donne ceux qui ne passent que la première lecture. Les témoins « corrected » doivent passer les deux. La donnée de durée est lue sous sa forme contraposée : tout est supposé contingent, et l'on cherche Réal_B et Suiv vraies ensemble ; le mutant `as_written` est la lettre de T44, et il échoue. Dans `check_m3_other.py`, T36 (e) compte les situations examinées, et échoue si l'une vérifie les prémisses.

Ce que les contrôles apprennent de plus :

- E1 et Ct étant données, « une chose présente maintenant » est superflue en g10 avec Épu, avec Réal_B, et avec Us_c jointe à Fin ; elle ne l'est pas avec Réal ;
- MC_p n'est non superflue, en g2, g7 et g11, que par un modèle à domaine infini, celui de T36 (e) ;
- le témoin « `r` vide » de g6 contredit E1 ;
- les témoins « Sans Pn_i » de T44 ne valent, pour la plupart, que si les autres prémisses sont lues dans `r` ; un témoin à deux situations de même domaine, la cause y étant renversée, vaut dans les deux lectures ;
- la donnée de durée écrite après T44 a un contre-modèle : instants `0`, `1`, `2`, `a` à `0`, `e` à `1` (maintenant) et `2`, `B = 1`, `q = 2`.

Ce qu'aucun de ces scripts ne contrôle :

- les choix successifs, qu'aucun modèle fini ne met en défaut ;
- plus de trois objets dans les routes, un passé non borné d'une autre forme, une troisième situation ;
- les témoins infinis dans leur entier : une troncature n'est pas une preuve ;
- L12 (iii), la convexité dans la preuve de L13, l'additivité de T36 (c) pour une longueur quelconque ;
- les statuts, les renvois, les conditionnels, le registre et le lexique, relus à la main.

### `check_m3_recheck.py` : routes de T44 et de T45, passé non borné compris (vérificateur)

La table compte les couples de situations par ensemble de propriétés ; les contrôles la lisent. Après chaque route, les lignes « without » donnent la même implication sans la prémisse dite.

```python
"""Recheck of T44 and T45 on dated models, some with an unbounded past.

First situation: three objects; instants 0..k-1 (k <= 3), or an unbounded
past followed by two instants, each thing having there no instant, all of
them, the even ones or the odd ones. Every property read below is exact on
that class. Second situation: absent, or any domain and cause on three
objects, dated so that Prec_f holds in it whenever some dating allows it.

Usage: check_m3_recheck.py check_m3.py table.json
       [--build | --mutant NAME | --all-mutants]
"""
import importlib.util
import itertools
import json
import subprocess
import sys
from collections import Counter
from concurrent.futures import ThreadPoolExecutor
from functools import lru_cache

spec = importlib.util.spec_from_file_location("check_m3", sys.argv[1])
m3 = importlib.util.module_from_spec(spec)
spec.loader.exec_module(m3)
OBJ = range(3)
NAMES = """PI Real RealB Epu Suiv Rep Now Ct Us Usc HT0 Prec Precf PrecfAll
MCp Prc Pc PcAll Pni bL4 b bfin Com1 Com2 MCc2 Debc1 Debc2 First WO E1 Perm
Cst Iso Inev UncInev UncInevOut G InevOrOut""".split()
BIT = {n: 1 << i for i, n in enumerate(NAMES)}


@lru_cache(None)
def reach(cause):
    out = set(cause)
    while True:
        more = {(a, d) for a, b in out for c, d in out if b == c} - out
        if not more:
            return frozenset(out)
        out |= more


def caused(cause):
    return {x for _y, x in cause}


@lru_cache(None)
def linked(cause):
    """Things without a cause, or linked to one by a finite sequence."""
    ends = set(OBJ) - caused(cause)
    return ends | {x for y, x in reach(cause) if y in ends}


@lru_cache(None)
def modal(dom, cause):
    out = Counter()
    r = (dom, cause)
    seconds = [None] + [(s, False) for s in m3.static_worlds(3)] + [
        (s, True) for s in m3.static_worlds(3)
        if m3.acyclic(s[1]) and m3.pc(*s)]
    for second in seconds:
        st = (r,) + ((second[0],) if second else ())
        f = m3.facts(st)
        bl4 = all(x in linked(c) for _d, c in st for x in f.inev & caused(c))
        out[f.inev, frozenset(f.nec), f.pni, f.pc_all, bl4,
            second is None or second[1] or not second[0][1]] += 1
    return out


def shapes():
    """(unbounded, instants, now); tails are read by parity."""
    for k in (1, 2, 3):
        for now in range(k):
            yield False, k, now
    for now in (0, 1):
        yield True, 2, now


def states(unbounded, k):
    tails = [(0, 0), (1, 1), (1, 0), (0, 1)] if unbounded else [(0, 0)]
    return [(t, w) for t in tails for w in m3.subsets(range(k))]


def first_features(unbounded, k, now, dom, pres):
    timed = {x for x in dom if any(pres[x][0]) or pres[x][1]}
    tail = {x for x in timed if any(pres[x][0])}
    odd = [any(pres[x][0][i] for x in dom) for i in (0, 1)]
    occ = {t for x in dom for t in pres[x][1]}
    hole = unbounded and not all(odd)
    empty = [t for t in range(k) if t not in occ]
    beg1 = timed - tail
    beg2 = {x for x in beg1 if unbounded or 0 not in pres[x][1]}
    full = {x for x in timed if len(pres[x][1]) == k
            and (not unbounded or all(pres[x][0]))}
    suiv = not any(t < u for t in empty for u in occ) and not (
        hole and (occ or any(odd)))
    return dict(
        timed=timed, tail=tail, beg1=beg1, beg2=beg2, full=full, suiv=suiv,
        past_hole=hole or any(t < now for t in empty),
        bounded_runs=not (unbounded and all(odd)),
        hole_before=not suiv, now=now in occ,
        mcp=not tail and bool(occ), first=not unbounded and 0 in occ)


def precedes(p, q, forced):
    """p present at an instant before all those of q."""
    tp, tq = any(p[0]) or p[1], any(q[0]) or q[1]
    if not (tp and tq):
        return not forced
    if any(q[0]):
        return False
    return any(p[0]) or min(p[1]) < min(q[1])


def build():
    table = Counter()
    for unbounded, k, now in shapes():
        for dom in m3.subsets(OBJ):
            lists = [states(unbounded, k) if x in dom else [((0, 0),
                     frozenset())] for x in OBJ]
            for pres in itertools.product(*lists):
                w = first_features(unbounded, k, now, dom, pres)
                pairs = [(y, x) for x in dom for y in OBJ if y != x]
                soft = {p for p in pairs
                        if precedes(pres[p[0]], pres[p[1]], False)}
                hard = {p for p in pairs
                        if precedes(pres[p[0]], pres[p[1]], True)}
                for cause in m3.subsets(pairs):
                    fill(table, w, unbounded, dom, cause, cause <= soft,
                         cause <= hard)
    return table


def fill(table, w, pi, dom, cause, prec, precf):
    unc = dom - caused(cause)
    timed, out_of_time = w["timed"], dom - w["timed"]
    acyc = m3.acyclic(cause)
    base = dict(
        PI=pi, Suiv=w["suiv"], Rep=bool(out_of_time) or w["suiv"],
        Now=w["now"], Us=not w["tail"], HT0=not out_of_time, Prec=prec,
        Precf=precf, MCp=w["mcp"], Pc=m3.pc(dom, cause), b=acyc,
        bfin=dom <= linked(cause), Com1=not w["beg1"] & unc,
        Com2=not w["beg2"] & unc, MCc2=timed <= w["beg2"], First=w["first"],
        WO=not pi, E1=bool(dom),
        Cst=not pi or all(any((y, x) in cause and y in dom for y in OBJ)
                          for x in dom),
        Iso=dom <= caused(cause) | {y for y, _x in cause})
    for (inev, nec, pni, pcall, bl4, precf2), n in modal(dom, cause).items():
        cont = dom - inev
        every = not dom & inev
        v = dict(
            base, Real=not (every and pi) or w["past_hole"],
            RealB=not every or w["bounded_runs"],
            Epu=not (every and pi) or w["hole_before"], Ct=cont <= timed,
            Usc=not w["tail"] & cont, PrecfAll=precf and precf2,
            Prc=not cont & unc, PcAll=pcall, Pni=pni, bL4=bl4,
            Debc1=cont <= w["beg1"], Debc2=cont <= w["beg2"],
            Perm=not (inev & timed) - w["full"], Inev=bool(inev),
            UncInev=bool(inev & unc), UncInevOut=bool(inev & unc - timed),
            G=bool(nec), InevOrOut=bool(inev or cont & out_of_time))
        table[sum(BIT[n] for n, ok in v.items() if ok)] += n


L4, L7 = ["Pni", "PcAll", "bL4"], ["Pni", "PcAll"]
FAR = {"Epu": ["Epu"], "Real": ["Real"], "RealB": ["RealB"],
       "Us_c with Fin": ["Usc"]}
ROUTES = {
    "g1: uncaused inevitable (finite domain, delay granted)": (
        ["E1", "Prc", "Precf"], "UncInev", ""),
    "g1: G, Prec_f everywhere, without Pc": (
        ["E1", "Prc", "PrecfAll", "Pni"], "G", ""),
    "g2: uncaused inevitable": (["MCp", "Precf", "Prc"], "UncInev", ""),
    "g2: G": (["MCp", "Precf", "Prc"] + L7, "G", ""),
    "g5: inevitable": (["Debc2", "First"], "Inev", ""),
    "g5: G": (["Debc2", "First"] + L4, "G", ""),
    "g6: inevitable": (["PI", "Real", "Suiv", "Now"], "Inev", ""),
    "g6: G": (["PI", "Real", "Suiv", "Now"] + L4, "G", ""),
    "g7: G": (["HT0", "Prec", "MCp", "Prc"] + L7, "G", ""),
    "g8: inevitable (Fin granted)": (
        ["PI", "Usc", "Suiv", "Now"], "Inev", ""),
    "g8: G (Fin granted)": (["PI", "Usc", "Suiv", "Now"] + L4, "G", ""),
    "g9: inevitable": (["PI", "RealB", "Suiv", "Now"], "Inev", ""),
    "g9: G": (["PI", "RealB", "Suiv", "Now"] + L4, "G", ""),
    "g11: G": (["PrecfAll", "MCp", "Prc", "Pni"], "G", ""),
    "g12: G": (["PrecfAll", "Debc2", "First", "Pni"], "G", ""),
    "g13: uncaused inevitable": (
        ["Ct", "Com1", "WO", "E1", "Pc", "b"], "UncInev", ""),
    "g13: G": (["Ct", "Com1", "WO", "E1", "Pc", "b"] + L7, "G", "Pc"),
    "g13 with b_fin: G": (
        ["Ct", "Com1", "WO", "E1", "Pc", "bfin"] + L7, "G", "Pc"),
    "n9: not G": (["PI", "Us", "Perm", "HT0"], "not G", ""),
    "n10: not G": (["PI", "Cst"], "not G", ""),
    "g10 without Ct, Epu: an inevitable or a contingent out of time": (
        ["PI", "Epu", "Rep"], "InevOrOut", ""),
    "g10, Epu, no thing present now: G": (
        ["PI", "Rep", "Ct", "Epu"] + L4, "G", ""),
    "g10, RealB, E1 for a thing present now: G": (
        ["PI", "Rep", "Ct", "RealB", "E1"] + L4, "G", ""),
    "g10, Us_c with Fin, E1 for a thing present now: G": (
        ["PI", "Rep", "Ct", "Usc", "E1"] + L4, "G", ""),
}
for key, form in FAR.items():
    ROUTES[f"g10, {key}: inevitable"] = (
        ["PI", "Rep", "Ct", "Now"] + form, "Inev",
        "Now" if key != "Real" else "")
    ROUTES[f"g10, {key}: G"] = (
        ["PI", "Rep", "Ct", "Now"] + form + L4, "G",
        "Now" if key != "Real" else "")
MUTANTS = {f"{r} | {p}": (r, p) for r, (ps, _c, skip) in ROUTES.items()
           for p in ps if p not in skip.split()}


def query(table, premises, conclusion):
    mask = sum(BIT[p] for p in premises)
    want = BIT[conclusion.removeprefix("not ")]
    flip = conclusion.startswith("not ")
    count = bad = 0
    for bits, n in table.items():
        if bits & mask == mask:
            count += n
            bad += n * (bool(bits & want) == flip)
    return count, bad


def ground(table):
    """Clause 4 with E1 granted: premises without a counterexample."""
    for name, (premises, conclusion, _skip) in ROUTES.items():
        idle = [p for p in premises if p != "E1" and not query(
            table, [q for q in premises if q != p] + ["E1"], conclusion)[1]]
        if idle:
            print(f"E1 granted, {name}: superfluous in the class: {idle}")


def main(mutant):
    table = {int(k): v for k, v in json.load(open(sys.argv[2])).items()}
    failed = 0
    print(f"situations pairs: {sum(table.values())}")
    for name, (premises, conclusion, skip) in ROUTES.items():
        if mutant and MUTANTS[mutant][0] == name:
            premises = [p for p in premises if p != MUTANTS[mutant][1]]
        count, bad = query(table, premises, conclusion)
        if bad or not count:
            failed += 1
            print("failed:", name)
        print(f"{'FAIL' if bad or not count else 'ok  '} {name}: "
              f"count={count} bad={bad}")
        for p in skip.split() if not mutant else ():
            c, b = query(table, [q for q in premises if q != p], conclusion)
            print(f"     without {p}: count={c} bad={b}")
    if not mutant:
        ground(table)
    print(f"checks: {len(ROUTES)} ; checks failed: {failed}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, *sys.argv[1:3],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    print(f"mutants: {len(MUTANTS)} ; checks: {len(ROUTES)}")
    return 1 if status else 0


if __name__ == "__main__":
    option = sys.argv[3:4]
    if option == ["--build"]:
        json.dump(build(), open(sys.argv[2], "w"))
        sys.exit(0)
    if option == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[4] if option == ["--mutant"] else None))
```

Sortie, code 0 :

```text
situations pairs: 109489024
ok   g1: uncaused inevitable (finite domain, delay granted): count=2914536 bad=0
ok   g1: G, Prec_f everywhere, without Pc: count=121956 bad=0
ok   g2: uncaused inevitable: count=696744 bad=0
ok   g2: G: count=42420 bad=0
ok   g5: inevitable: count=11211852 bad=0
ok   g5: G: count=201441 bad=0
ok   g6: inevitable: count=54772452 bad=0
ok   g6: G: count=1375515 bad=0
ok   g7: G: count=36714 bad=0
ok   g8: inevitable (Fin granted): count=34225380 bad=0
ok   g8: G (Fin granted): count=577179 bad=0
ok   g9: inevitable: count=54772452 bad=0
ok   g9: G: count=1375515 bad=0
ok   g11: G: count=32076 bad=0
ok   g12: G: count=33183 bad=0
ok   g13: uncaused inevitable: count=494322 bad=0
ok   g13: G: count=27816 bad=0
     without Pc: count=27816 bad=0
ok   g13 with b_fin: G: count=34908 bad=0
     without Pc: count=34908 bad=0
ok   n9: not G: count=15520 bad=0
ok   n10: not G: count=37282120 bad=0
ok   g10 without Ct, Epu: an inevitable or a contingent out of time: count=68040480 bad=0
ok   g10, Epu, no thing present now: G: count=1570884 bad=0
ok   g10, RealB, E1 for a thing present now: G: count=1570884 bad=0
ok   g10, Us_c with Fin, E1 for a thing present now: G: count=696708 bad=0
ok   g10, Epu: inevitable: count=58469700 bad=0
     without Now: count=65033760 bad=0
ok   g10, Epu: G: count=1421475 bad=0
     without Now: count=1570884 bad=0
ok   g10, Real: inevitable: count=58469700 bad=0
ok   g10, Real: G: count=1421475 bad=0
ok   g10, RealB: inevitable: count=58469700 bad=0
     without Now: count=65034088 bad=328
ok   g10, RealB: G: count=1421475 bad=0
     without Now: count=1571122 bad=238
ok   g10, Us_c with Fin: inevitable: count=37234884 bad=0
     without Now: count=41604712 bad=328
ok   g10, Us_c with Fin: G: count=623427 bad=0
     without Now: count=696946 bad=238
E1 granted, g2: uncaused inevitable: superfluous in the class: ['MCp']
E1 granted, g2: G: superfluous in the class: ['MCp']
E1 granted, g7: G: superfluous in the class: ['MCp']
E1 granted, g11: G: superfluous in the class: ['MCp']
E1 granted, g10, Epu: inevitable: superfluous in the class: ['Now']
E1 granted, g10, Epu: G: superfluous in the class: ['Now']
E1 granted, g10, RealB: inevitable: superfluous in the class: ['Now']
E1 granted, g10, RealB: G: superfluous in the class: ['Now']
E1 granted, g10, Us_c with Fin: inevitable: superfluous in the class: ['Now']
E1 granted, g10, Us_c with Fin: G: superfluous in the class: ['Now']
checks: 32 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [g1: uncaused inevitable (finite domain, delay granted) | E1]
exit=1 target alone [g1: uncaused inevitable (finite domain, delay granted) | Prc]
exit=1 target alone [g1: uncaused inevitable (finite domain, delay granted) | Precf]
exit=1 target alone [g1: G, Prec_f everywhere, without Pc | E1]
exit=1 target alone [g1: G, Prec_f everywhere, without Pc | Prc]
exit=1 target alone [g1: G, Prec_f everywhere, without Pc | PrecfAll]
exit=1 target alone [g1: G, Prec_f everywhere, without Pc | Pni]
exit=1 target alone [g2: uncaused inevitable | MCp]
exit=1 target alone [g2: uncaused inevitable | Precf]
exit=1 target alone [g2: uncaused inevitable | Prc]
exit=1 target alone [g2: G | MCp]
exit=1 target alone [g2: G | Precf]
exit=1 target alone [g2: G | Prc]
exit=1 target alone [g2: G | Pni]
exit=1 target alone [g2: G | PcAll]
exit=1 target alone [g5: inevitable | Debc2]
exit=1 target alone [g5: inevitable | First]
exit=1 target alone [g5: G | Debc2]
exit=1 target alone [g5: G | First]
exit=1 target alone [g5: G | Pni]
exit=1 target alone [g5: G | PcAll]
exit=1 target alone [g5: G | bL4]
exit=1 target alone [g6: inevitable | PI]
exit=1 target alone [g6: inevitable | Real]
exit=1 target alone [g6: inevitable | Suiv]
exit=1 target alone [g6: inevitable | Now]
exit=1 target alone [g6: G | PI]
exit=1 target alone [g6: G | Real]
exit=1 target alone [g6: G | Suiv]
exit=1 target alone [g6: G | Now]
exit=1 target alone [g6: G | Pni]
exit=1 target alone [g6: G | PcAll]
exit=1 target alone [g6: G | bL4]
exit=1 target alone [g7: G | HT0]
exit=1 target alone [g7: G | Prec]
exit=1 target alone [g7: G | MCp]
exit=1 target alone [g7: G | Prc]
exit=1 target alone [g7: G | Pni]
exit=1 target alone [g7: G | PcAll]
exit=1 target alone [g8: inevitable (Fin granted) | PI]
exit=1 target alone [g8: inevitable (Fin granted) | Usc]
exit=1 target alone [g8: inevitable (Fin granted) | Suiv]
exit=1 target alone [g8: inevitable (Fin granted) | Now]
exit=1 target alone [g8: G (Fin granted) | PI]
exit=1 target alone [g8: G (Fin granted) | Usc]
exit=1 target alone [g8: G (Fin granted) | Suiv]
exit=1 target alone [g8: G (Fin granted) | Now]
exit=1 target alone [g8: G (Fin granted) | Pni]
exit=1 target alone [g8: G (Fin granted) | PcAll]
exit=1 target alone [g8: G (Fin granted) | bL4]
exit=1 target alone [g9: inevitable | PI]
exit=1 target alone [g9: inevitable | RealB]
exit=1 target alone [g9: inevitable | Suiv]
exit=1 target alone [g9: inevitable | Now]
exit=1 target alone [g9: G | PI]
exit=1 target alone [g9: G | RealB]
exit=1 target alone [g9: G | Suiv]
exit=1 target alone [g9: G | Now]
exit=1 target alone [g9: G | Pni]
exit=1 target alone [g9: G | PcAll]
exit=1 target alone [g9: G | bL4]
exit=1 target alone [g11: G | PrecfAll]
exit=1 target alone [g11: G | MCp]
exit=1 target alone [g11: G | Prc]
exit=1 target alone [g11: G | Pni]
exit=1 target alone [g12: G | PrecfAll]
exit=1 target alone [g12: G | Debc2]
exit=1 target alone [g12: G | First]
exit=1 target alone [g12: G | Pni]
exit=1 target alone [g13: uncaused inevitable | Ct]
exit=1 target alone [g13: uncaused inevitable | Com1]
exit=1 target alone [g13: uncaused inevitable | WO]
exit=1 target alone [g13: uncaused inevitable | E1]
exit=1 target alone [g13: uncaused inevitable | Pc]
exit=1 target alone [g13: uncaused inevitable | b]
exit=1 target alone [g13: G | Ct]
exit=1 target alone [g13: G | Com1]
exit=1 target alone [g13: G | WO]
exit=1 target alone [g13: G | E1]
exit=1 target alone [g13: G | b]
exit=1 target alone [g13: G | Pni]
exit=1 target alone [g13: G | PcAll]
exit=1 target alone [g13 with b_fin: G | Ct]
exit=1 target alone [g13 with b_fin: G | Com1]
exit=1 target alone [g13 with b_fin: G | WO]
exit=1 target alone [g13 with b_fin: G | E1]
exit=1 target alone [g13 with b_fin: G | bfin]
exit=1 target alone [g13 with b_fin: G | Pni]
exit=1 target alone [g13 with b_fin: G | PcAll]
exit=1 target alone [n9: not G | PI]
exit=1 target alone [n9: not G | Us]
exit=1 target alone [n9: not G | Perm]
exit=1 target alone [n9: not G | HT0]
exit=1 target alone [n10: not G | PI]
exit=1 target alone [n10: not G | Cst]
exit=1 target alone [g10 without Ct, Epu: an inevitable or a contingent out of time | PI]
exit=1 target alone [g10 without Ct, Epu: an inevitable or a contingent out of time | Epu]
exit=1 target alone [g10 without Ct, Epu: an inevitable or a contingent out of time | Rep]
exit=1 target alone [g10, Epu, no thing present now: G | PI]
exit=1 target alone [g10, Epu, no thing present now: G | Rep]
exit=1 target alone [g10, Epu, no thing present now: G | Ct]
exit=1 target alone [g10, Epu, no thing present now: G | Epu]
exit=1 target alone [g10, Epu, no thing present now: G | Pni]
exit=1 target alone [g10, Epu, no thing present now: G | PcAll]
exit=1 target alone [g10, Epu, no thing present now: G | bL4]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | PI]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | Rep]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | Ct]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | RealB]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | E1]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | Pni]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | PcAll]
exit=1 target alone [g10, RealB, E1 for a thing present now: G | bL4]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | PI]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | Rep]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | Ct]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | Usc]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | E1]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | Pni]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | PcAll]
exit=1 target alone [g10, Us_c with Fin, E1 for a thing present now: G | bL4]
exit=1 target alone [g10, Epu: inevitable | PI]
exit=1 target alone [g10, Epu: inevitable | Rep]
exit=1 target alone [g10, Epu: inevitable | Ct]
exit=1 target alone [g10, Epu: inevitable | Epu]
exit=1 target alone [g10, Epu: G | PI]
exit=1 target alone [g10, Epu: G | Rep]
exit=1 target alone [g10, Epu: G | Ct]
exit=1 target alone [g10, Epu: G | Epu]
exit=1 target alone [g10, Epu: G | Pni]
exit=1 target alone [g10, Epu: G | PcAll]
exit=1 target alone [g10, Epu: G | bL4]
exit=1 target alone [g10, Real: inevitable | PI]
exit=1 target alone [g10, Real: inevitable | Rep]
exit=1 target alone [g10, Real: inevitable | Ct]
exit=1 target alone [g10, Real: inevitable | Now]
exit=1 target alone [g10, Real: inevitable | Real]
exit=1 target alone [g10, Real: G | PI]
exit=1 target alone [g10, Real: G | Rep]
exit=1 target alone [g10, Real: G | Ct]
exit=1 target alone [g10, Real: G | Now]
exit=1 target alone [g10, Real: G | Real]
exit=1 target alone [g10, Real: G | Pni]
exit=1 target alone [g10, Real: G | PcAll]
exit=1 target alone [g10, Real: G | bL4]
exit=1 target alone [g10, RealB: inevitable | PI]
exit=1 target alone [g10, RealB: inevitable | Rep]
exit=1 target alone [g10, RealB: inevitable | Ct]
exit=1 target alone [g10, RealB: inevitable | RealB]
exit=1 target alone [g10, RealB: G | PI]
exit=1 target alone [g10, RealB: G | Rep]
exit=1 target alone [g10, RealB: G | Ct]
exit=1 target alone [g10, RealB: G | RealB]
exit=1 target alone [g10, RealB: G | Pni]
exit=1 target alone [g10, RealB: G | PcAll]
exit=1 target alone [g10, RealB: G | bL4]
exit=1 target alone [g10, Us_c with Fin: inevitable | PI]
exit=1 target alone [g10, Us_c with Fin: inevitable | Rep]
exit=1 target alone [g10, Us_c with Fin: inevitable | Ct]
exit=1 target alone [g10, Us_c with Fin: inevitable | Usc]
exit=1 target alone [g10, Us_c with Fin: G | PI]
exit=1 target alone [g10, Us_c with Fin: G | Rep]
exit=1 target alone [g10, Us_c with Fin: G | Ct]
exit=1 target alone [g10, Us_c with Fin: G | Usc]
exit=1 target alone [g10, Us_c with Fin: G | Pni]
exit=1 target alone [g10, Us_c with Fin: G | PcAll]
exit=1 target alone [g10, Us_c with Fin: G | bL4]
mutants: 167 ; checks: 32
```

### `check_m3_witnesses.py` : témoins de T44, écrits et corrigés (vérificateur)

Chaque mutant altère un seul modèle.

```python
"""Witnesses of T44, T36 (e), T40, T41 and T43, read at two depths.

A model is a list of situations. A situation is built at a depth N: it may
contain the family c0, c1, ... or w1, w2, ... cut at N, the last member
being a frontier: nothing universal is asked of it. "left" says that the
instants go on without bound before the first one kept. A clause must have
the same value at both depths. Truncation, not proof.

Usage: check_m3_witnesses.py [--mutant NAME | --all-mutants]
"""
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor
from fractions import Fraction

DEPTHS = (6, 12)


class S:
    def __init__(self, dom, cause=(), inst=(), left=False, front=(), **pres):
        self.dom, self.cause = set(dom), set(cause)
        self.inst, self.left, self.front = sorted(inst), left, set(front)
        self.pres = {x: set(pres.get(x, ())) for x in self.dom}
        self.timed = {x for x in self.dom if self.pres[x]}
        self.occ = set().union(*self.pres.values()) if self.dom else set()
        self.core = self.dom - self.front
        start = self.inst[0] if self.inst else None
        self.tail = {x for x in self.timed
                     if left and start in self.pres[x] and x in self.core}

    def causes(self, x):
        return {y for y, z in self.cause if z == x}

    def begun(self, i):
        out = (self.timed & self.core) - self.tail
        if i == 1 or self.left:
            return out
        return {x for x in out if self.inst[0] not in self.pres[x]}

    def reach(self, x):
        seen, todo = set(), [x]
        while todo:
            for y in self.causes(todo.pop()) - seen:
                seen.add(y)
                todo.append(y)
        return seen


class M:
    def __init__(self, *worlds):
        self.w, self.r = worlds, worlds[0]
        self.inev = set.intersection(*[s.dom for s in worlds])
        self.nec = {x for x in self.inev
                    if not any(s.causes(x) for s in worlds)}


def uncaused(s):
    return {x for x in s.core if not s.causes(x)}


def cont(m, s):
    return s.dom - m.inev


def prec(s, forced, delay=False):
    for y, x in s.cause:
        p, q = s.pres.get(y, set()), s.pres.get(x, set())
        if not (p and q):
            if forced:
                return False
        elif not (min(p) < min(q) or y in s.tail and x not in s.tail):
            return False
    return True


def min_delay(s):
    gaps = [min(s.pres[x]) - min(s.pres[y]) for y, x in s.cause
            if s.pres.get(x) and s.pres.get(y)]
    return min(gaps, default=Fraction(1))


def endless(s):
    return any(x in s.reach(x) or s.reach(x) & s.front
               for x in s.dom | {y for y, _x in s.cause})


def linked(s, x):
    return any(not s.causes(z) and z not in s.front
               for z in s.reach(x) | {x})


def holes(s):
    return [t for t in s.inst if t not in s.occ]


def suiv(s):
    return not any(t < u for t in holes(s) for u in s.occ)


def every_contingent(m, s):
    return not s.dom & m.inev


def run_bounded(s):
    return not s.left or s.inst[0] not in s.occ


IN_R = set("""E1 PI MCdv MCp MCc1 MCc2 First WO Now Real RealB Epu Suiv Rep
Us Usc cont Cst""".split())
LOCAL = {
    "E1": lambda m, s: bool(s.dom),
    "PI": lambda m, s: s.left,
    "MCdv": lambda m, s: not s.left or s.inst[0] not in s.occ,
    "MCp": lambda m, s: bool(s.occ) and any(
        min(s.occ) in s.pres[x] for x in s.core) and not (
        s.left and s.inst[0] in s.occ),
    "MCc1": lambda m, s: s.timed & s.core <= s.begun(1),
    "MCc2": lambda m, s: s.timed & s.core <= s.begun(2),
    "Com1": lambda m, s: not s.begun(1) & uncaused(s),
    "Com2": lambda m, s: not s.begun(2) & uncaused(s),
    "Cnt1": lambda m, s: not s.begun(1) & m.inev,
    "Cnt2": lambda m, s: not s.begun(2) & m.inev,
    "Deb1": lambda m, s: s.core <= s.begun(1),
    "Deb2": lambda m, s: s.core <= s.begun(2),
    "Debc1": lambda m, s: cont(m, s) - s.front <= s.begun(1),
    "Debc2": lambda m, s: cont(m, s) - s.front <= s.begun(2),
    "Prc": lambda m, s: not uncaused(s) & cont(m, s),
    "U0": lambda m, s: not uncaused(s) and all(y in s.dom
                                               for y, _x in s.cause),
    "Pc": lambda m, s: all(y in s.dom for y, _x in s.cause),
    "b": lambda m, s: not endless(s),
    "bfin": lambda m, s: all(linked(s, x) for x in s.core),
    "bL4": lambda m, s: all(linked(s, x) for x in s.core & m.inev),
    "Prec": lambda m, s: prec(s, False),
    "Precf": lambda m, s: prec(s, True),
    "Ct": lambda m, s: cont(m, s) <= s.timed,
    "HT0": lambda m, s: s.dom <= s.timed,
    "Nht": lambda m, s: not m.nec & s.timed,
    "H2": lambda m, s: not m.nec & s.dom or all(
        s.reach(x) & m.nec for x in cont(m, s)),
    "H2d": lambda m, s: not m.nec & s.dom or all(
        s.causes(x) & m.nec for x in cont(m, s)),
    "cont": lambda m, s: bool(cont(m, s)),
    "First": lambda m, s: bool(s.inst) and not s.left
    and s.inst[0] in s.occ,
    "WO": lambda m, s: not s.left,
    "Now": lambda m, s: bool(s.inst) and s.inst[-1] in s.occ,
    "Real": lambda m, s: not (every_contingent(m, s) and s.left) or any(
        t < s.inst[-1] for t in holes(s)),
    "RealB": lambda m, s: not every_contingent(m, s) or run_bounded(s),
    "Epu": lambda m, s: not (every_contingent(m, s) and s.left) or
    not suiv(s),
    "Suiv": lambda m, s: suiv(s),
    "Rep": lambda m, s: s.dom - s.timed or suiv(s),
    "Fin": lambda m, s: not s.front,
    "Us": lambda m, s: not s.tail,
    "Usc": lambda m, s: not s.tail & cont(m, s),
    "Perm": lambda m, s: all(s.pres[x] == set(s.inst)
                             for x in m.inev & s.timed),
    "Iso": lambda m, s: s.core <= {x for p in s.cause for x in p},
    "Cst": lambda m, s: not s.left or all(s.causes(x) & s.dom
                                          for x in s.core),
}


def pni(m):
    somewhere = set().union(*[s.dom for s in m.w])
    return all(len({(y, x) in s.cause for s in m.w}) == 1
               for x in m.inev for y in somewhere)


def value(build, clause, everywhere):
    seen = set()
    for n in DEPTHS:
        m = build(n)
        if clause == "Pni":
            seen.add(pni(m))
        elif clause == "G":
            seen.add(bool(m.nec))
        elif clause == "PcAll":
            seen.add(all(bool(LOCAL["Pc"](m, s)) for s in m.w))
        elif clause == "bL4":
            seen.add(all(LOCAL["bL4"](m, s) for s in m.w))
        elif clause == "Preceps":
            a, b = (min_delay(build(k).r) for k in DEPTHS)
            seen.add(prec(m.r, True) and a == b)
        else:
            sites = m.w if everywhere and clause not in IN_R else m.w[:1]
            seen.add(all(bool(LOCAL[clause](m, s)) for s in sites))
    if len(seen) != 1:
        raise ValueError(f"{clause}: not the same at both depths")
    return seen.pop()


Z = Fraction(0)
O = Fraction(1)


def neg(n):
    return [Fraction(-i) for i in range(n + 1)]


def tau(kind, n):
    return {"t1": ([Z], False, [Z]), "t2": (neg(n), True, neg(n)),
            "t3": ([Z, O], False, [O]), "t2_0": (neg(n), True, [Z]),
            "t2_none": (neg(n), True, []), "none": ([Z], False, [])}[kind]


def one(kind, necessary, extra=()):
    def build(n):
        inst, left, at = tau(kind, n)
        s = S({"a", *extra}, (), inst, left, a=at)
        return M(s) if necessary else M(s, S(()))
    return build


m1 = lambda kind: one(kind, True)
m2 = lambda kind: one(kind, False)


def family(where, extra=(), left=False, instants=None, second=()):
    """c0..cn, c(i+1) cause of ci; where(i) is the instant of ci."""
    def build(n):
        names = [f"c{i}" for i in range(n + 1)]
        at = {c: [where(i)] for i, c in enumerate(names)}
        inst = {t for p in at.values() for t in p} | set(instants or ())
        return M(S({*names, *extra},
                   {(f"c{i + 1}", f"c{i}") for i in range(n)},
                   inst, left, {names[-1]}, **at), S(set(second)))
    return build


T36a = family(lambda i: Z)
T36b = family(lambda i: Fraction(1, i + 1), instants=[Z])
T36e = family(lambda i: Fraction(-i), left=True)
T36e_g = family(lambda i: Fraction(-i), {"g"}, True, second={"g"})


def T40(n):
    names = [f"w{i}" for i in range(1, n + 1)]
    cause = {("w1", "a")} | {(f"w{i + 1}", f"w{i}") for i in range(1, n)}
    return M(S({"a", *names}, cause, [Z], False, {names[-1]}, a=[Z]), S(()))


def pair(necessary, w=None, c=None, inst=(Z, O), left=False, cause=True,
         single=False):
    """r = {w, c}, w cause of c; second situation {w} or empty, or none."""
    def build(n):
        full = neg(n)
        ins = full if left else list(inst)
        at = {"w": full if w == "all" else w or [], "c": c or []}
        r = S({"w", "c"}, {("w", "c")} if cause else (), ins, left, **at)
        return M(r) if single else M(r, S({"w"} if necessary else set()))
    return build


T37b, T37c = pair(True, c=[O]), pair(False, c=[O])
CAUSE_ALL = pair(True, "all", [Z], left=True)
CAUSE_0 = pair(True, [Z], [O])
CAUSE_0B = pair(True, [Z], [O], (Fraction(-1), Z, O))
OUTSIDE = lambda t, ins: (lambda n: M(
    S({"x"}, {("o", "x")}, ins, False, x=[t]), S(())))
NOPNI_OLD = lambda kind: (lambda n: M(
    S({"z"}, (), tau(kind, n)[0], tau(kind, n)[1], z=tau(kind, n)[2]),
    S({"z", "y"}, {("y", "z")}, [Z, O], False, y=[Z], z=[O])))


def NOPNI_NEW(kind):
    """{z, u} twice; z cause of u in r, u cause of z in the second."""
    def build(n):
        def sit(y, x):
            if kind == "t2":
                at = {y: neg(n), x: neg(n)}
                return S({y, x}, {(y, x)}, neg(n), True, **at)
            at = {y: [Z] if kind == "t1" else [], x: [O]}
            return S({y, x}, {(y, x)}, [Z, O], False, **at)
        return M(sit("z", "u"), sit("u", "z"))
    return build


NOPC = lambda kind: (lambda n: M(
    S({"z"}, (), tau(kind, n)[0], tau(kind, n)[1], z=tau(kind, n)[2]),
    S({"z"}, {("o", "z")})))
NOBL4 = lambda kind: (lambda n: M(*[S(
    {"z", "y"}, {("y", "z"), ("z", "y")}, tau(kind, n)[0], tau(kind, n)[1],
    y=tau(kind, n)[2], z=tau(kind, n)[2])] * 2))
OUT_T2 = one("t2_none", False)
EMPTY_T2 = lambda n: M(S((), (), neg(n), True))
L4, L7 = ["Pni", "PcAll", "bL4"], ["Pni", "PcAll"]
G3 = lambda i: [f"Com{i}", f"Debc{i}", "E1", "Pc", "bfin"] + L7
G4 = lambda i: ["Ct", f"MCc{i}", f"Com{i}", "E1", "Pc", "bfin"] + L7
G13 = ["Ct", "Com1", "WO", "E1", "Pc", "bfin"] + L7
FAR = {"Epu": ["Epu"], "Real": ["Real"], "RealB": ["RealB"],
       "Usc": ["Usc", "Fin"]}

ROUTES = {
    "g1": (["E1", "Prc", "Preceps", "MCdv"] + L7, "G", m1("t1"), {
        "Prc": m2("t1"), "Preceps": T36b, "MCdv": T36e,
        "Pni": NOPNI_OLD("t1"), "PcAll": NOPC("t1")}),
    "g2": (["MCp", "Precf", "Prc"] + L7, "G", m1("t1"), {
        "MCp": T36e, "Precf": T40, "Prc": m2("t1"),
        "Pni": NOPNI_OLD("t1"), "PcAll": NOPC("t1")}),
    "g5": (["Debc2", "First"] + L4, "G", m1("t1"), {
        "Debc2": m2("t1"), "First": m2("t3"), "Pni": NOPNI_OLD("t1"),
        "PcAll": NOPC("t1"), "bL4": NOBL4("t1")}),
    "g6": (["PI", "Real", "Suiv", "Now"] + L4, "G", m1("t2"), {
        "PI": m2("t1"), "Real": m2("t2"), "Suiv": m2("t2_0"),
        "Now": OUT_T2, "Pni": NOPNI_OLD("t2"), "PcAll": NOPC("t2"),
        "bL4": NOBL4("t2")}),
    "g7": (["HT0", "Prec", "MCp", "Prc"] + L7, "G", m1("t1"), {
        "HT0": T40, "Prec": T36a, "MCp": T36e, "Prc": m2("t1"),
        "PcAll": OUTSIDE(Z, [Z]), "Pni": NOPNI_OLD("t1")}),
    "g8": (["PI", "Usc", "Fin", "Suiv", "Now"] + L4, "G", m1("t2"), {
        "PI": m2("t1"), "Usc": m2("t2"), "Fin": T36e, "Suiv": m2("t2_0"),
        "Now": OUT_T2, "Pni": NOPNI_OLD("t2"), "PcAll": NOPC("t2"),
        "bL4": NOBL4("t2")}),
    "g9": (["PI", "RealB", "Suiv", "Now"] + L4, "G", m1("t2"), {
        "PI": m2("t1"), "RealB": m2("t2"), "Suiv": m2("t2_0"),
        "Now": OUT_T2, "Pni": NOPNI_OLD("t2"), "PcAll": NOPC("t2"),
        "bL4": NOBL4("t2")}),
    "g11": (["PrecfAll", "MCp", "Prc", "Pni"], "G", m1("t1"), {
        "MCp": T36e, "PrecfAll": T40, "Prc": m2("t1"),
        "Pni": NOPNI_OLD("t1")}),
    "g12": (["PrecfAll", "Debc2", "First", "Pni"], "G", m1("t1"), {
        "Debc2": m2("t1"), "First": m2("t3"), "PrecfAll": NOPC("t1"),
        "Pni": NOPNI_OLD("t1")}),
    "g13": (G13, "G", T37b, {
        "Ct": T37c, "Com1": m2("t1"), "WO": m2("t2"), "bfin": T36a,
        "PcAll+Pc": OUTSIDE(O, [Z, O]), "Pni": NOPNI_OLD("none"),
        "PcAll": NOPC("none")}),
    "n8, i=2": (["Iso", "Precf", "MCc2", "Com2"], "not G", T36e, {
        "Iso": T36e_g, "Precf": T37b, "MCc2": CAUSE_ALL,
        "Com2": CAUSE_0B}),
    "n8, i=1": (["Iso", "Precf", "MCc1", "Com1"], "not G", T36e, {
        "Iso": T36e_g, "Precf": T37b, "MCc1": CAUSE_ALL, "Com1": CAUSE_0}),
    "n9": (["PI", "Us", "Perm", "HT0"], "not G", T36e, {
        "PI": m1("t1"), "Us": m1("t2"), "Perm": m1("t2_0"),
        "HT0": m1("t2_none")}),
    "n10": (["PI", "Cst"], "not G", T36e, {
        "PI": m1("t1"), "Cst": m1("t2")}),
    "n1, i=1": (["Deb1", "Com1"], "not G", T36e, {
        "Deb1": m1("t2"), "Com1": m1("t3")}),
    "n1, i=2": (["Deb2", "Com2"], "not G", T36e, {
        "Deb2": m1("t2"), "Com2": m1("t3")}),
    "n4": (["Precf", "Nht", "H2", "cont"], "not G", m2("t1"), {
        "Precf": T37b, "Nht": CAUSE_0, "H2": pair(True, cause=False),
        "cont": m1("t2_none")}),
    "n5": (["MCp", "Precf", "Cnt1", "H2"], "not G", m2("t1"), {
        "MCp": CAUSE_ALL, "Precf": T37b, "Cnt1": m1("t1"),
        "H2": pair(True, c=[Z], cause=False)}),
    "n7": (["HT0", "Com1", "WO"], "not G", T36a, {
        "HT0": T37b, "Com1": m1("t1"), "WO": m1("t2")}),
}
for i in (1, 2):
    ROUTES[f"g3, i={i}"] = (G3(i), "G", T37b, {
        f"Com{i}": m2("t1" if i == 1 else "t3"), f"Debc{i}": m2("t2"),
        "bfin": T36e, "PcAll+Pc": OUTSIDE(O, [Z, O]),
        "Pni": NOPNI_OLD("none"), "PcAll": NOPC("none")})
    ROUTES[f"g4, i={i}"] = (G4(i), "G", T37b, {
        "Ct": T37c, f"MCc{i}": m2("t2"),
        f"Com{i}": m2("t1" if i == 1 else "t3"), "bfin": T36e,
        "PcAll+Pc": OUTSIDE(O, [Z, O]), "Pni": NOPNI_OLD("none"),
        "PcAll": NOPC("none")})
    ROUTES[f"n2, i={i}"] = ([f"Deb{i}", f"Cnt{i}"], "not G", m2("t3"), {
        f"Deb{i}": m1("t2"), f"Cnt{i}": m1("t3")})
    for third, cp in ((f"Com{i}", T36e), (f"Cnt{i}", m2("t3"))):
        ROUTES[f"n3, {third}"] = (
            ["Precf", f"MCc{i}", "H2", "cont", third], "not G", cp, {
                "Precf": T37b, f"MCc{i}": CAUSE_ALL, "H2": T36e_g,
                "cont": m1("t2_none"),
                third: CAUSE_0 if i == 1 else CAUSE_0B})
        ROUTES[f"n6, {third}"] = (["HT0", f"MCc{i}", third], "not G", cp, {
            "HT0": T37b, f"MCc{i}": m1("t2"), third: m1("t3")})
for key, form in FAR.items():
    extra = {"Fin": T36e} if key == "Usc" else {}
    ROUTES[f"g10, {key}"] = (["PI", "Rep", "Ct", "Now"] + form + L4, "G",
                             m1("t2"), {
        "PI": m2("t1"), "Rep": m2("t2_0"),
        "Ct": one("t2_0", False, {"h"}), form[0]: m2("t2"), **extra,
        "Pni": NOPNI_OLD("t2"), "PcAll": NOPC("t2"), "bL4": NOBL4("t2")})


ROUTES["n8, i=2, corrected"] = (ROUTES["n8, i=2"][0], "not G", T36e, {
    "Precf": pair(True, c=[O], single=True),
    "MCc2": pair(True, "all", [Z], left=True, single=True),
    "Com2": pair(True, [Z], [O], (Fraction(-1), Z, O), single=True)})
ROUTES["n8, i=1, corrected"] = (ROUTES["n8, i=1"][0], "not G", T36e, {
    "Precf": pair(True, c=[O], single=True),
    "MCc1": pair(True, "all", [Z], left=True, single=True),
    "Com1": pair(True, [Z], [O], single=True)})


def late(n):
    """a contingent, present until -5, absent since; now is 0."""
    return M(S({"a"}, (), neg(n), True, a=[t for t in neg(n) if t < -4]),
             S(()))


ROUTES["g10, Real"][3]["Now"] = late
ROUTES["g3, i=2, corrected end"] = (G3(2), "G", T37b,
                                    {"Pni": NOPNI_NEW("none")})
ROUTES["g3, i=1, corrected end"] = (G3(1), "G", T37b,
                                    {"Pni": NOPNI_NEW("none")})
for i in (1, 2):
    ROUTES[f"g4, i={i}, corrected end"] = (G4(i), "G", T37b,
                                           {"Pni": NOPNI_NEW("none")})
for name, kind in (("g1", "t1"), ("g2", "t1"), ("g5", "t1"), ("g7", "t1"),
                   ("g11", "t1"), ("g12", "t1"), ("g13", "none"),
                   ("g6", "t2"), ("g8", "t2"), ("g9", "t2"),
                   ("g10, Epu", "t2"), ("g10, Real", "t2"),
                   ("g10, RealB", "t2"), ("g10, Usc", "t2")):
    ps, goal, cp, _ = ROUTES[name]
    ROUTES[f"{name}, corrected end"] = (ps, goal, cp,
                                        {"Pni": NOPNI_NEW(kind)})


def clause(build, name, everywhere):
    if name == "PrecfAll":
        return value(build, "Precf", True)
    return value(build, name, everywhere)


def goal_of(build, goal):
    return value(build, "G", False) == (goal == "G")


def verdict(premises, goal, build, dropped, everywhere):
    """Faults of a witness: a premise kept but false, one dropped but true."""
    gone = dropped.split("+") if dropped else []
    faults = [p for p in premises if p not in gone
              and not clause(build, p, everywhere)]
    if dropped:
        if goal_of(build, goal):
            faults.append("conclusion holds")
        if all(clause(build, p, everywhere) for p in gone):
            faults.append("dropped premise holds")
    elif not goal_of(build, goal):
        faults.append("conclusion fails")
    return faults


ITEMS = {}
for route, (premises, goal, cp, witnesses) in ROUTES.items():
    if "corrected" not in route:
        ITEMS[f"{route}: compatible"] = (premises, goal, cp, None)
    for p, w in witnesses.items():
        ITEMS[f"{route}: without {p}"] = (premises, goal, w, p)


def main(mutant):
    failed = count = 0
    strict = []
    for name, (premises, goal, build, dropped) in ITEMS.items():
        if name == mutant:
            build = ROUTES[name.split(":")[0]][2] if dropped else (
                m2("t1") if goal == "G" else m1("t1"))
        faults = verdict(premises, goal, build, dropped,
                         "corrected" in name)
        if goal == "G" and not all(build(n).r.dom for n in DEPTHS):
            faults.append("E1")
        count += len(premises) + 1
        if faults:
            failed += 1
            print("failed:", name)
            print("   ", faults)
        elif not mutant:
            wide = verdict(premises, goal, build, dropped, True)
            if wide:
                strict.append((name, wide))
    if not mutant:
        for route in ("g6", "g8", "g9"):
            premises, goal, _cp, _w = ROUTES[route]
            print(f"{route}, r empty, without Now:", verdict(
                premises + ["E1"], goal, EMPTY_T2, "Now", False))
        print("holds in r, not with the premises read in every situation:")
        for name, wide in strict:
            print("   ", name, wide)
    print(f"witnesses: {len(ITEMS)} ; clauses: {count} ; failed: {failed}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, "--mutant",
                            name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, ITEMS):
            alone = code == 1 and failed == [name] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    print(f"mutants: {len(ITEMS)}")
    return 1 if status else 0


if __name__ == "__main__":
    if sys.argv[1:2] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[2] if sys.argv[1:2] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
g6, r empty, without Now: ['E1']
g8, r empty, without Now: ['E1']
g9, r empty, without Now: ['E1']
holds in r, not with the premises read in every situation:
    g1: without Pni ['Prc']
    g2: without Pni ['Prc']
    g2: without PcAll ['Precf']
    g5: without Pni ['Debc2']
    g7: without Pni ['Prc']
    g11: without Pni ['Prc']
    g12: without Pni ['Debc2']
    g13: without Pni ['Com1']
    g13: without PcAll ['Pc']
    n8, i=2: without Precf ['Iso']
    n8, i=2: without MCc2 ['Iso']
    n8, i=2: without Com2 ['Iso']
    n8, i=1: without Precf ['Iso']
    n8, i=1: without MCc1 ['Iso']
    n8, i=1: without Com1 ['Iso']
    g3, i=1: without Pni ['Com1']
    g3, i=1: without PcAll ['Pc']
    g4, i=1: without Pni ['Com1']
    g4, i=1: without PcAll ['Pc']
    g3, i=2: without Pni ['Debc2']
    g3, i=2: without PcAll ['Pc']
    g4, i=2: without PcAll ['Pc']
witnesses: 240 ; clauses: 1630 ; failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [g1: compatible]
exit=1 target alone [g1: without Prc]
exit=1 target alone [g1: without Preceps]
exit=1 target alone [g1: without MCdv]
exit=1 target alone [g1: without Pni]
exit=1 target alone [g1: without PcAll]
exit=1 target alone [g2: compatible]
exit=1 target alone [g2: without MCp]
exit=1 target alone [g2: without Precf]
exit=1 target alone [g2: without Prc]
exit=1 target alone [g2: without Pni]
exit=1 target alone [g2: without PcAll]
exit=1 target alone [g5: compatible]
exit=1 target alone [g5: without Debc2]
exit=1 target alone [g5: without First]
exit=1 target alone [g5: without Pni]
exit=1 target alone [g5: without PcAll]
exit=1 target alone [g5: without bL4]
exit=1 target alone [g6: compatible]
exit=1 target alone [g6: without PI]
exit=1 target alone [g6: without Real]
exit=1 target alone [g6: without Suiv]
exit=1 target alone [g6: without Now]
exit=1 target alone [g6: without Pni]
exit=1 target alone [g6: without PcAll]
exit=1 target alone [g6: without bL4]
exit=1 target alone [g7: compatible]
exit=1 target alone [g7: without HT0]
exit=1 target alone [g7: without Prec]
exit=1 target alone [g7: without MCp]
exit=1 target alone [g7: without Prc]
exit=1 target alone [g7: without PcAll]
exit=1 target alone [g7: without Pni]
exit=1 target alone [g8: compatible]
exit=1 target alone [g8: without PI]
exit=1 target alone [g8: without Usc]
exit=1 target alone [g8: without Fin]
exit=1 target alone [g8: without Suiv]
exit=1 target alone [g8: without Now]
exit=1 target alone [g8: without Pni]
exit=1 target alone [g8: without PcAll]
exit=1 target alone [g8: without bL4]
exit=1 target alone [g9: compatible]
exit=1 target alone [g9: without PI]
exit=1 target alone [g9: without RealB]
exit=1 target alone [g9: without Suiv]
exit=1 target alone [g9: without Now]
exit=1 target alone [g9: without Pni]
exit=1 target alone [g9: without PcAll]
exit=1 target alone [g9: without bL4]
exit=1 target alone [g11: compatible]
exit=1 target alone [g11: without MCp]
exit=1 target alone [g11: without PrecfAll]
exit=1 target alone [g11: without Prc]
exit=1 target alone [g11: without Pni]
exit=1 target alone [g12: compatible]
exit=1 target alone [g12: without Debc2]
exit=1 target alone [g12: without First]
exit=1 target alone [g12: without PrecfAll]
exit=1 target alone [g12: without Pni]
exit=1 target alone [g13: compatible]
exit=1 target alone [g13: without Ct]
exit=1 target alone [g13: without Com1]
exit=1 target alone [g13: without WO]
exit=1 target alone [g13: without bfin]
exit=1 target alone [g13: without PcAll+Pc]
exit=1 target alone [g13: without Pni]
exit=1 target alone [g13: without PcAll]
exit=1 target alone [n8, i=2: compatible]
exit=1 target alone [n8, i=2: without Iso]
exit=1 target alone [n8, i=2: without Precf]
exit=1 target alone [n8, i=2: without MCc2]
exit=1 target alone [n8, i=2: without Com2]
exit=1 target alone [n8, i=1: compatible]
exit=1 target alone [n8, i=1: without Iso]
exit=1 target alone [n8, i=1: without Precf]
exit=1 target alone [n8, i=1: without MCc1]
exit=1 target alone [n8, i=1: without Com1]
exit=1 target alone [n9: compatible]
exit=1 target alone [n9: without PI]
exit=1 target alone [n9: without Us]
exit=1 target alone [n9: without Perm]
exit=1 target alone [n9: without HT0]
exit=1 target alone [n10: compatible]
exit=1 target alone [n10: without PI]
exit=1 target alone [n10: without Cst]
exit=1 target alone [n1, i=1: compatible]
exit=1 target alone [n1, i=1: without Deb1]
exit=1 target alone [n1, i=1: without Com1]
exit=1 target alone [n1, i=2: compatible]
exit=1 target alone [n1, i=2: without Deb2]
exit=1 target alone [n1, i=2: without Com2]
exit=1 target alone [n4: compatible]
exit=1 target alone [n4: without Precf]
exit=1 target alone [n4: without Nht]
exit=1 target alone [n4: without H2]
exit=1 target alone [n4: without cont]
exit=1 target alone [n5: compatible]
exit=1 target alone [n5: without MCp]
exit=1 target alone [n5: without Precf]
exit=1 target alone [n5: without Cnt1]
exit=1 target alone [n5: without H2]
exit=1 target alone [n7: compatible]
exit=1 target alone [n7: without HT0]
exit=1 target alone [n7: without Com1]
exit=1 target alone [n7: without WO]
exit=1 target alone [g3, i=1: compatible]
exit=1 target alone [g3, i=1: without Com1]
exit=1 target alone [g3, i=1: without Debc1]
exit=1 target alone [g3, i=1: without bfin]
exit=1 target alone [g3, i=1: without PcAll+Pc]
exit=1 target alone [g3, i=1: without Pni]
exit=1 target alone [g3, i=1: without PcAll]
exit=1 target alone [g4, i=1: compatible]
exit=1 target alone [g4, i=1: without Ct]
exit=1 target alone [g4, i=1: without MCc1]
exit=1 target alone [g4, i=1: without Com1]
exit=1 target alone [g4, i=1: without bfin]
exit=1 target alone [g4, i=1: without PcAll+Pc]
exit=1 target alone [g4, i=1: without Pni]
exit=1 target alone [g4, i=1: without PcAll]
exit=1 target alone [n2, i=1: compatible]
exit=1 target alone [n2, i=1: without Deb1]
exit=1 target alone [n2, i=1: without Cnt1]
exit=1 target alone [n3, Com1: compatible]
exit=1 target alone [n3, Com1: without Precf]
exit=1 target alone [n3, Com1: without MCc1]
exit=1 target alone [n3, Com1: without H2]
exit=1 target alone [n3, Com1: without cont]
exit=1 target alone [n3, Com1: without Com1]
exit=1 target alone [n6, Com1: compatible]
exit=1 target alone [n6, Com1: without HT0]
exit=1 target alone [n6, Com1: without MCc1]
exit=1 target alone [n6, Com1: without Com1]
exit=1 target alone [n3, Cnt1: compatible]
exit=1 target alone [n3, Cnt1: without Precf]
exit=1 target alone [n3, Cnt1: without MCc1]
exit=1 target alone [n3, Cnt1: without H2]
exit=1 target alone [n3, Cnt1: without cont]
exit=1 target alone [n3, Cnt1: without Cnt1]
exit=1 target alone [n6, Cnt1: compatible]
exit=1 target alone [n6, Cnt1: without HT0]
exit=1 target alone [n6, Cnt1: without MCc1]
exit=1 target alone [n6, Cnt1: without Cnt1]
exit=1 target alone [g3, i=2: compatible]
exit=1 target alone [g3, i=2: without Com2]
exit=1 target alone [g3, i=2: without Debc2]
exit=1 target alone [g3, i=2: without bfin]
exit=1 target alone [g3, i=2: without PcAll+Pc]
exit=1 target alone [g3, i=2: without Pni]
exit=1 target alone [g3, i=2: without PcAll]
exit=1 target alone [g4, i=2: compatible]
exit=1 target alone [g4, i=2: without Ct]
exit=1 target alone [g4, i=2: without MCc2]
exit=1 target alone [g4, i=2: without Com2]
exit=1 target alone [g4, i=2: without bfin]
exit=1 target alone [g4, i=2: without PcAll+Pc]
exit=1 target alone [g4, i=2: without Pni]
exit=1 target alone [g4, i=2: without PcAll]
exit=1 target alone [n2, i=2: compatible]
exit=1 target alone [n2, i=2: without Deb2]
exit=1 target alone [n2, i=2: without Cnt2]
exit=1 target alone [n3, Com2: compatible]
exit=1 target alone [n3, Com2: without Precf]
exit=1 target alone [n3, Com2: without MCc2]
exit=1 target alone [n3, Com2: without H2]
exit=1 target alone [n3, Com2: without cont]
exit=1 target alone [n3, Com2: without Com2]
exit=1 target alone [n6, Com2: compatible]
exit=1 target alone [n6, Com2: without HT0]
exit=1 target alone [n6, Com2: without MCc2]
exit=1 target alone [n6, Com2: without Com2]
exit=1 target alone [n3, Cnt2: compatible]
exit=1 target alone [n3, Cnt2: without Precf]
exit=1 target alone [n3, Cnt2: without MCc2]
exit=1 target alone [n3, Cnt2: without H2]
exit=1 target alone [n3, Cnt2: without cont]
exit=1 target alone [n3, Cnt2: without Cnt2]
exit=1 target alone [n6, Cnt2: compatible]
exit=1 target alone [n6, Cnt2: without HT0]
exit=1 target alone [n6, Cnt2: without MCc2]
exit=1 target alone [n6, Cnt2: without Cnt2]
exit=1 target alone [g10, Epu: compatible]
exit=1 target alone [g10, Epu: without PI]
exit=1 target alone [g10, Epu: without Rep]
exit=1 target alone [g10, Epu: without Ct]
exit=1 target alone [g10, Epu: without Epu]
exit=1 target alone [g10, Epu: without Pni]
exit=1 target alone [g10, Epu: without PcAll]
exit=1 target alone [g10, Epu: without bL4]
exit=1 target alone [g10, Real: compatible]
exit=1 target alone [g10, Real: without PI]
exit=1 target alone [g10, Real: without Rep]
exit=1 target alone [g10, Real: without Ct]
exit=1 target alone [g10, Real: without Real]
exit=1 target alone [g10, Real: without Pni]
exit=1 target alone [g10, Real: without PcAll]
exit=1 target alone [g10, Real: without bL4]
exit=1 target alone [g10, Real: without Now]
exit=1 target alone [g10, RealB: compatible]
exit=1 target alone [g10, RealB: without PI]
exit=1 target alone [g10, RealB: without Rep]
exit=1 target alone [g10, RealB: without Ct]
exit=1 target alone [g10, RealB: without RealB]
exit=1 target alone [g10, RealB: without Pni]
exit=1 target alone [g10, RealB: without PcAll]
exit=1 target alone [g10, RealB: without bL4]
exit=1 target alone [g10, Usc: compatible]
exit=1 target alone [g10, Usc: without PI]
exit=1 target alone [g10, Usc: without Rep]
exit=1 target alone [g10, Usc: without Ct]
exit=1 target alone [g10, Usc: without Usc]
exit=1 target alone [g10, Usc: without Fin]
exit=1 target alone [g10, Usc: without Pni]
exit=1 target alone [g10, Usc: without PcAll]
exit=1 target alone [g10, Usc: without bL4]
exit=1 target alone [n8, i=2, corrected: without Precf]
exit=1 target alone [n8, i=2, corrected: without MCc2]
exit=1 target alone [n8, i=2, corrected: without Com2]
exit=1 target alone [n8, i=1, corrected: without Precf]
exit=1 target alone [n8, i=1, corrected: without MCc1]
exit=1 target alone [n8, i=1, corrected: without Com1]
exit=1 target alone [g3, i=2, corrected end: without Pni]
exit=1 target alone [g3, i=1, corrected end: without Pni]
exit=1 target alone [g4, i=1, corrected end: without Pni]
exit=1 target alone [g4, i=2, corrected end: without Pni]
exit=1 target alone [g1, corrected end: without Pni]
exit=1 target alone [g2, corrected end: without Pni]
exit=1 target alone [g5, corrected end: without Pni]
exit=1 target alone [g7, corrected end: without Pni]
exit=1 target alone [g11, corrected end: without Pni]
exit=1 target alone [g12, corrected end: without Pni]
exit=1 target alone [g13, corrected end: without Pni]
exit=1 target alone [g6, corrected end: without Pni]
exit=1 target alone [g8, corrected end: without Pni]
exit=1 target alone [g9, corrected end: without Pni]
exit=1 target alone [g10, Epu, corrected end: without Pni]
exit=1 target alone [g10, Real, corrected end: without Pni]
exit=1 target alone [g10, RealB, corrected end: without Pni]
exit=1 target alone [g10, Usc, corrected end: without Pni]
mutants: 240
```

### `check_m3_other.py` : T35 à T37, T42, T43, n8, n11, donnée de durée, D21 (b) (vérificateur)

Un contrôle par énoncé modifié, hors routes.

```python
"""Recheck of T35 to T37, T42 (d), T43, n8, n11, duration datum, D21 (b).

Usage: check_m3_other.py check_m3.py [--mutant NAME | --all-mutants]
"""
import importlib.util
import itertools
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor
from functools import lru_cache

spec = importlib.util.spec_from_file_location("check_m3", sys.argv[1])
m3 = importlib.util.module_from_spec(spec)
spec.loader.exec_module(m3)
CHECKS, MUTANTS = {}, {}


def check(name, *mutants):
    def add(f):
        CHECKS[name] = f
        for key in mutants:
            MUTANTS[f"{name} | {key}"] = (name, key)
        return f
    return add


def scan(models, premises, concl, mut):
    kept = [p for k, p in premises.items() if k != mut]
    count = bad = 0
    first = None
    for m in models:
        if all(p(m) for p in kept):
            count += 1
            if not concl(m):
                bad += 1
                first = first or m
    return count, bad, first


@lru_cache(None)
def reach(cause):
    out = set(cause)
    while True:
        more = {(a, d) for a, b in out for c, d in out if b == c} - out
        if not more:
            return frozenset(out)
        out |= more


def uncaused(w):
    return {x for x in w.dom if not m3.causes(w, x)}


def b_fin(objects, dom, cause):
    ends = set(objects) - {x for _y, x in cause}
    return all(x in ends or any((z, x) in reach(cause) for z in ends)
               for x in dom)


def b_ens(objects, cause):
    return all(any(not any((y, x) in cause for y in d) for x in d)
               for d in m3.subsets(objects) if d)


def worlds():
    return m3.dated_worlds(3, 3)


for I in (1, 2):
    COM = {"com": lambda w, i=I: m3.com(w, i),
           "mc": lambda w, i=I: m3.timed(w) <= m3.begun(w, i)}
    PCB = {"pc": lambda w: m3.pc(w.dom, w.cause),
           "b": lambda w: m3.acyclic(w.cause)}
    DROP = ["com", "pc", "b"] + (["mc"] if I == 2 else [])

    @check(f"T37d part 2, sense {I}, without E1", *DROP, "timed")
    def t37d2(mut, premises={**COM, **PCB}):
        count = bad = 0
        first = None
        for w in worlds():
            if not all(p(w) for k, p in premises.items() if k != mut):
                continue
            good = uncaused(w) - m3.timed(w)
            for x in (w.dom if mut == "timed" else m3.timed(w)):
                count += 1
                if not any((z, x) in reach(w.cause) for z in good):
                    bad += 1
                    first = first or (w, x)
        return count, bad, first

    @check(f"T42d, sense {I}: b_fin and b false",
           *[k for k in DROP if k != "b"], "ht0", "e1")
    def t42d(mut, premises={**COM, "pc": PCB["pc"],
                            "ht0": lambda w: w.dom <= m3.timed(w),
                            "e1": lambda w: w.dom}):
        return scan(worlds(), premises, lambda w: not b_fin(
            range(3), w.dom, w.cause) and not m3.acyclic(w.cause), mut)

    @check(f"n8, sense {I}, read at g: g has a cause",
           "iso", "precf", "com", *(["mc"] if I == 2 else []))
    def n8(mut, i=I):
        count = bad = 0
        first = None
        for w in worlds():
            if mut != "precf" and not m3.prec(w, True):
                continue
            for g in w.dom:
                caused = bool(m3.causes(w, g))
                if mut != "iso" and not caused and not any(
                        y == g for y, _x in w.cause):
                    continue
                if mut != "mc" and w.pres[g] and g not in m3.begun(w, i):
                    continue
                if mut != "com" and g in m3.begun(w, i) and not caused:
                    continue
                count += 1
                if not caused:
                    bad += 1
                    first = first or (w, g)
        return count, bad, first


@check("n8: Iso and Prec_f give HT0", "iso", "precf")
def iso_ht0(mut):
    return scan(worlds(), {
        "iso": lambda w: w.dom <= {x for p in w.cause for x in p},
        "precf": lambda w: m3.prec(w, True)},
        lambda w: w.dom <= m3.timed(w), mut)


def longest(cause, x0):
    best = 0
    todo = [(x0, 0)]
    while todo:
        x, n = todo.pop()
        best = max(best, n)
        todo += [(y, n + 1) for y, z in cause if z == x]
    return best


@check("T36c: length of a sequence through x1 at u1, delay 1", "half")
def t36c(mut):
    count = bad = 0
    first = None
    for w in worlds():
        if not w.cause or not m3.prec(w, True):
            continue
        for x1, x0 in w.cause:
            for u1 in w.pres[x1]:
                low = min(t for p in w.pres for t in p)
                count += 1
                bound = 1 + (u1 - low if mut is None else (u1 - low) // 2)
                if 1 + longest(w.cause, x1) > bound:
                    bad += 1
                    first = first or (w, x1, u1)
    return count, bad, first


@check("T36c: Prec_f in a finite time gives (b), no cycle", "precf")
def t36c_b(mut):
    return scan([w for w in worlds() if w.cause],
                {"precf": lambda w: m3.prec(w, True)},
                lambda w: m3.acyclic(w.cause), mut)


@check("T36e: E1, U0 and Prec_f have no model with a finite domain",
       "e1", "u0", "precf")
def t36e(mut):
    premises = {"e1": lambda w: w.dom, "u0": lambda w: not uncaused(w)
                and m3.pc(w.dom, w.cause),
                "precf": lambda w: m3.prec(w, True)}
    found = scan(worlds(), premises, lambda w: False, mut)[1]
    return len(worlds()), found, None


@check("T43a: b_ens gives b and b_fin", "ens")
def t43a(mut):
    return scan(m3.static_worlds(4),
                {"ens": lambda s: b_ens(range(4), s[1])},
                lambda s: m3.acyclic(s[1]) and b_fin(range(4), *s), mut)


@check("T43b, finite domain: b gives b_ens and b_fin", "b")
def t43b(mut):
    return scan(m3.static_worlds(4), {"b": lambda s: m3.acyclic(s[1])},
                lambda s: b_ens(range(4), s[1]) and b_fin(range(4), *s), mut)


@check("T43b: b_fin does not give b", "no_g")
def t43b_not(mut):
    c = frozenset({(1, 0), (0, 1)} | ({(2, 0)} if mut is None else set()))
    dom = frozenset({0, 1, 2})
    return 1, int(not b_fin(range(3), dom, c) or m3.acyclic(c)), None


@check("T43c: b_fin, Pc, E1 give a thing without a cause that exists",
       "bfin", "pc", "e1")
def t43c(mut):
    return scan(m3.static_worlds(4), {
        "bfin": lambda s: b_fin(range(4), *s), "pc": lambda s: m3.pc(*s),
        "e1": lambda s: s[0]},
        lambda s: any(all(z != x for _y, z in s[1]) for x in s[0]), mut)


@check("T43d: one cause added to every effect gives b_fin, named facts kept",
       "not_added", "added_to_all")
def t43d(mut):
    count = bad = 0
    first = None
    for dom, cause in m3.static_worlds(3):
        for exists in (False, True):
            effects = {x for _y, x in cause}
            goal = dom if mut == "added_to_all" else effects
            new = cause | (frozenset() if mut == "not_added" else
                           frozenset((3, x) for x in goal))
            dom2 = dom | ({3} if exists else frozenset())
            kept = {p for p in new if 3 not in p} == set(cause) and {
                x for _y, x in new} == effects
            fe = all(x in dom2 for _y, x in new)
            count += 1
            if not (kept and fe and b_fin(range(4), dom2, new)):
                bad += 1
                first = first or (dom, cause)
    return count, bad, first


@check("n11: instants taken as situations, Deb_2: no inevitable",
       "deb", "instants")
def n11(mut):
    count = bad = 0
    first = None
    sets = lambda k: m3.subsets(range(k))
    for k in (1, 2, 3):
        for pres in itertools.product([None] + sets(k), repeat=3):
            here = {x for x in range(3) if pres[x] is not None}
            begun = {x for x in here if pres[x] and 0 not in pres[x]}
            if mut != "deb" and not here <= begun:
                continue
            sits = [{x for x in here if not pres[x] or t in pres[x]}
                    for t in range(k)]
            if mut == "instants":
                sits = [here]
            count += 1
            if set.intersection(*sits):
                bad += 1
                first = first or (k, pres)
    return count, bad, first


def datum(clause):
    """a at 0, e at now and perhaps later; Real_B with B, all contingent."""
    count = bad = 0
    first = None
    size = 7
    for now in range(1, size):
        for others in m3.subsets(range(1, size)):
            for more in m3.subsets(range(now + 1, size)):
                e = more | {now}
                occ = others | e | {0}
                for b in range(1, size):
                    runs = all(any(t not in occ for t in range(lo, hi + 1))
                               for lo in range(now + 1)
                               for hi in range(lo, now + 1) if hi - lo > b)
                    hole = [t for t in range(size) if t not in occ]
                    suiv = not any(t < u for t in hole for u in occ)
                    at_q = [u for u in e if u > b and clause(u, now, more)]
                    if at_q:
                        count += 1
                        if runs and suiv:
                            bad += 1
                            first = first or (now, sorted(occ), sorted(e), b)
    return count, bad, first


@check("Dur_q(a, e), q > B, that instant of e being now: not all contingent",
       "as_written")
def dur_now(mut):
    return datum(lambda u, now, more: mut or u == now)


@check("Dur_q(a, e), q > B, e at no instant after now: not all contingent",
       "as_written")
def dur_last(mut):
    return datum(lambda u, now, more: mut or not more)


GRID = 8


@lru_cache(None)
def chain_models(size, letter, single):
    """c(1)..c(size), b on a grid of 0..GRID-1, at most two instants each."""
    spots = [p for p in m3.subsets(range(GRID)) if 1 <= len(p) <= 2
             and not (single and len(p) == 2)]
    dur = lambda p, q: any(u - t == 1 for t in p for u in q)
    link = (lambda p, q: dur(q, p)) if letter else dur
    chains = [(p,) for p in spots]
    for _ in range(size - 1):
        chains = [c + (q,) for c in chains for q in spots if link(c[-1], q)]
    return [(c, t) for c in chains for t in range(GRID)
            if all(max(p) < t for p in c)]


@check("T35, second example: b is later than c1 by more than N - 1",
       "not_single", "letter")
def t35_far(mut):
    count = bad = 0
    first = None
    for size in range(2, 7):
        found = chain_models(size, mut == "letter", mut != "not_single") if (
            size < 5 or mut != "not_single") else []
        for c, t in found:
            count += 1
            if t - min(c[0]) <= size - 1:
                bad += 1
                first = first or (c, t)
    return count, bad, first


@check("T35, second example: every finite part has a model", "b_early")
def t35_part(mut):
    bad = 0
    for size in range(1, 30):
        at = {n: n for n in range(1, size + 1)}
        b = size + (0 if mut else 1)
        bad += not (all(at[n + 1] - at[n] == 1 for n in range(1, size))
                    and all(t < b for t in at.values()))
    return 29, bad, None


@check("D21 b1: an instant that exists, at no instant: not HT0, not Deb_i",
       "b2")
def d21b1(mut):
    count = bad = 0
    first = None
    for w in m3.dated_worlds(2, 3):
        if not w.k:
            continue
        w2 = extended(w, bool(mut))
        count += 1
        if w2.dom <= m3.timed(w2) or w2.dom <= m3.begun(w2, 1):
            bad += 1
            first = first or w
    return count, bad, first


def extended(w, itself):
    pres = w.pres + tuple(frozenset({t}) if itself else frozenset()
                          for t in range(w.k))
    return m3.World(w.n + w.k, w.dom | frozenset(range(w.n, w.n + w.k)),
                    w.cause, w.k, pres)


@check("D21 b2: MC_v false, MC_p with MC_t, Com_1 asks each instant a cause",
       "b1")
def d21b2(mut):
    count = bad = 0
    first = None
    for w in m3.dated_worlds(2, 3):
        if not w.k:
            continue
        w2 = extended(w, not mut)
        t = m3.theses(w2)
        count += 1
        if t["MC_v"] or t["MC_p"] != t["MC_t"] or not set(
                range(w.n, w.n + w.k)) <= m3.begun(w2, 1):
            bad += 1
            first = first or w
    return count, bad, first


def main(mutant):
    failed = 0
    for name, f in CHECKS.items():
        option = MUTANTS[mutant][1] if mutant and MUTANTS[
            mutant][0] == name else None
        count, bad, first = f(option)
        if bad or not count:
            failed += 1
            print("failed:", name)
            print("    first:", first)
        print(f"{'FAIL' if bad or not count else 'ok  '} {name}: "
              f"count={count} bad={bad}")
    print(f"checks: {len(CHECKS)} ; checks failed: {failed}")
    return 1 if failed else 0


def all_mutants():
    def launch(name):
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        return name, p.returncode, [x[8:] for x in p.stdout.splitlines()
                                    if x.startswith("failed: ")], p.stderr
    status = 0
    with ThreadPoolExecutor(8) as pool:
        for name, code, failed, err in pool.map(launch, MUTANTS):
            alone = code == 1 and failed == [MUTANTS[name][0]] and not err
            status |= not alone
            print(f"exit={code} {'target alone' if alone else 'NOT ALONE'} "
                  f"[{name}] {err[-300:]}")
    missing = set(CHECKS) - {t for t, _o in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks: {len(CHECKS)} ; "
          f"checks without a mutant: {sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[2:3] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   T37d part 2, sense 1, without E1: count=2265 bad=0
ok   T42d, sense 1: b_fin and b false: count=10194 bad=0
ok   n8, sense 1, read at g: g has a cause: count=1464 bad=0
ok   T37d part 2, sense 2, without E1: count=480 bad=0
ok   T42d, sense 2: b_fin and b false: count=786 bad=0
ok   n8, sense 2, read at g: g has a cause: count=1464 bad=0
ok   n8: Iso and Prec_f give HT0: count=532 bad=0
ok   T36c: length of a sequence through x1 at u1, delay 1: count=3264 bad=0
ok   T36c: Prec_f in a finite time gives (b), no cycle: count=1248 bad=0
ok   T36e: E1, U0 and Prec_f have no model with a finite domain: count=41704 bad=0
ok   T43a: b_ens gives b and b_fin: count=1664 bad=0
ok   T43b, finite domain: b gives b_ens and b_fin: count=1664 bad=0
ok   T43b: b_fin does not give b: count=1 bad=0
ok   T43c: b_fin, Pc, E1 give a thing without a cause that exists: count=1691 bad=0
ok   T43d: one cause added to every effect gives b_fin, named facts kept: count=250 bad=0
ok   n11: instants taken as situations, Deb_2: no inevitable: count=73 bad=0
ok   Dur_q(a, e), q > B, that instant of e being now: not all contingent: count=3648 bad=0
ok   Dur_q(a, e), q > B, e at no instant after now: not all contingent: count=960 bad=0
ok   T35, second example: b is later than c1 by more than N - 1: count=55 bad=0
ok   T35, second example: every finite part has a model: count=29 bad=0
ok   D21 b1: an instant that exists, at no instant: not HT0, not Deb_i: count=395 bad=0
ok   D21 b2: MC_v false, MC_p with MC_t, Com_1 asks each instant a cause: count=395 bad=0
checks: 22 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [T37d part 2, sense 1, without E1 | com]
exit=1 target alone [T37d part 2, sense 1, without E1 | pc]
exit=1 target alone [T37d part 2, sense 1, without E1 | b]
exit=1 target alone [T37d part 2, sense 1, without E1 | timed]
exit=1 target alone [T42d, sense 1: b_fin and b false | com]
exit=1 target alone [T42d, sense 1: b_fin and b false | pc]
exit=1 target alone [T42d, sense 1: b_fin and b false | ht0]
exit=1 target alone [T42d, sense 1: b_fin and b false | e1]
exit=1 target alone [n8, sense 1, read at g: g has a cause | iso]
exit=1 target alone [n8, sense 1, read at g: g has a cause | precf]
exit=1 target alone [n8, sense 1, read at g: g has a cause | com]
exit=1 target alone [T37d part 2, sense 2, without E1 | com]
exit=1 target alone [T37d part 2, sense 2, without E1 | pc]
exit=1 target alone [T37d part 2, sense 2, without E1 | b]
exit=1 target alone [T37d part 2, sense 2, without E1 | mc]
exit=1 target alone [T37d part 2, sense 2, without E1 | timed]
exit=1 target alone [T42d, sense 2: b_fin and b false | com]
exit=1 target alone [T42d, sense 2: b_fin and b false | pc]
exit=1 target alone [T42d, sense 2: b_fin and b false | mc]
exit=1 target alone [T42d, sense 2: b_fin and b false | ht0]
exit=1 target alone [T42d, sense 2: b_fin and b false | e1]
exit=1 target alone [n8, sense 2, read at g: g has a cause | iso]
exit=1 target alone [n8, sense 2, read at g: g has a cause | precf]
exit=1 target alone [n8, sense 2, read at g: g has a cause | com]
exit=1 target alone [n8, sense 2, read at g: g has a cause | mc]
exit=1 target alone [n8: Iso and Prec_f give HT0 | iso]
exit=1 target alone [n8: Iso and Prec_f give HT0 | precf]
exit=1 target alone [T36c: length of a sequence through x1 at u1, delay 1 | half]
exit=1 target alone [T36c: Prec_f in a finite time gives (b), no cycle | precf]
exit=1 target alone [T36e: E1, U0 and Prec_f have no model with a finite domain | e1]
exit=1 target alone [T36e: E1, U0 and Prec_f have no model with a finite domain | u0]
exit=1 target alone [T36e: E1, U0 and Prec_f have no model with a finite domain | precf]
exit=1 target alone [T43a: b_ens gives b and b_fin | ens]
exit=1 target alone [T43b, finite domain: b gives b_ens and b_fin | b]
exit=1 target alone [T43b: b_fin does not give b | no_g]
exit=1 target alone [T43c: b_fin, Pc, E1 give a thing without a cause that exists | bfin]
exit=1 target alone [T43c: b_fin, Pc, E1 give a thing without a cause that exists | pc]
exit=1 target alone [T43c: b_fin, Pc, E1 give a thing without a cause that exists | e1]
exit=1 target alone [T43d: one cause added to every effect gives b_fin, named facts kept | not_added]
exit=1 target alone [T43d: one cause added to every effect gives b_fin, named facts kept | added_to_all]
exit=1 target alone [n11: instants taken as situations, Deb_2: no inevitable | deb]
exit=1 target alone [n11: instants taken as situations, Deb_2: no inevitable | instants]
exit=1 target alone [Dur_q(a, e), q > B, that instant of e being now: not all contingent | as_written]
exit=1 target alone [Dur_q(a, e), q > B, e at no instant after now: not all contingent | as_written]
exit=1 target alone [T35, second example: b is later than c1 by more than N - 1 | not_single]
exit=1 target alone [T35, second example: b is later than c1 by more than N - 1 | letter]
exit=1 target alone [T35, second example: every finite part has a model | b_early]
exit=1 target alone [D21 b1: an instant that exists, at no instant: not HT0, not Deb_i | b2]
exit=1 target alone [D21 b2: MC_v false, MC_p with MC_t, Com_1 asks each instant a cause | b1]
mutants: 49 ; checks: 22 ; checks without a mutant: []
```

## M3, second recontrôle (2026-12-23)

Contrôles du vérificateur sur le commit c29133d, qui applique les corrections du recontrôle, et sur les chiffres du commit 6c0208b. Verdicts : [vérificateur, second recontrôle](../modules/m3/tour2/verificateur-recontrole-2.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `count` est l'effectif de l'antécédent, ou le nombre de modèles lus ; un contrôle échoue si ce nombre est nul. Chaque mutant touche un seul contrôle, tourne dans son propre processus, et doit sortir en 1 avec ce contrôle pour seul échec.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m3_recheck2.py DEPOT` | 0 | 19 contrôles, 0 échec |
| `python3 -I check_m3_recheck2.py DEPOT --all-mutants` | 0 | 44 mutants, tous en 1, cible seule |
| `check_m3_recheck.py`, `--build` puis lecture, relancé | 0, 0 | sortie identique à celle de la section précédente |
| `check_m3_witnesses.py`, relancé | 0 | sortie identique |
| `check_m3_other.py`, relancé | 0 | sortie identique |
| les trois mêmes, `--all-mutants`, relancés | 0, 0, 0 | 167, 240 et 49 mutants |

Les scripts relancés sont extraits de ce fichier, sans modification.

Bornes. Classe datée : deux objets, trois instants, seuls ou après un passé sans borne où chaque chose est toujours présente ou jamais ; seconde situation absente, ou de domaine quelconque sur les deux objets ; Fin y est accordée. Mention de « un contingent existe » : deux objets, une ou deux situations, causes quelconques sous FE. T38 (b) : un à huit objets `e`, puis trois objets et deux instants. Donnée de durée : deux grilles de six instants, tout supposé contingent.

Trois contrôles réussissent quand un contre-modèle existe, ou quand un modèle donné en est un : la mention « entraînée par `¬G`, sur E1 », le témoin « Sans Pn_i » lu contre elle, et la donnée de durée lue avec un intervalle passé qui s'arrête avant maintenant. `datum` cherche Réal_B et Suiv vraies ensemble ; la lecture « peut finir à maintenant » est celle que `check_m3_other.py` prenait sans le dire (`range(now + 1)`).

Non contrôlé ici : les témoins infinis, les choix successifs, un ensemble infini d'énoncés d'absence, les statuts et les renvois. Le contrôle des chiffres compare les nombres, non leur attribution à chaque script, relue à la main.

### `check_m3_recheck2.py` : témoins, mention, T38 (b), donnée de durée, T45, chiffres (vérificateur)

```python
"""Second recheck of M3: what commit c29133d wrote.

Dated class: two objects, three instants, or the same three after an
unbounded past where each thing is present always or never ("tail").
Every property below is exact on that class.

Usage: check_m3_recheck2.py REPOSITORY [--mutant NAME | --all-mutants]
"""
import itertools
import pathlib
import re
import subprocess
import sys

REPO = pathlib.Path(sys.argv[1])
CHECKS, MUTANTS = {}, {}


def check(name, *mutants):
    def add(f):
        CHECKS[name] = f
        MUTANTS.update({f"{name} | {m}": (name, m) for m in mutants})
        return f
    return add


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1)
            for c in itertools.combinations(items, n)]


class Dated:
    """pres: thing -> (present in all the tail, instants among 0, 1, 2)."""
    def __init__(self, past, now, pres, second):
        self.key = past, now, pres, second
        dom = set(pres)
        cont = dom if second is None else dom - second
        cont = set() if second is None else cont
        tails = [x for x in dom if pres[x][0]]
        occ = {t for x in dom for t in pres[x][1]}
        empty = [t for t in range(3) if t not in occ]
        gap = past and not tails
        timed = {x for x in dom if pres[x][0] or pres[x][1]}
        every = cont == dom
        before = any(t < u for t in empty for u in occ) or gap and bool(occ)
        self.p = dict(
            E1=bool(dom), PI=past, Now=now in occ,
            Real=not (every and past) or gap or any(t < now for t in empty),
            RealB=not every or not (past and tails),
            Epu=not (every and past) or before,
            Suiv=not before, Rep=bool(dom - timed) or not before,
            Usc=not any(pres[x][0] for x in cont), Ct=cont <= timed,
            Inev=bool(dom - cont))


def dated():
    for past in (False, True):
        states = [(t, w) for t in ((False, True) if past else (False,))
                  for w in subsets(range(3))]
        for now in range(3):
            for dom in subsets("ab"):
                for st in itertools.product(states, repeat=len(dom)):
                    for second in [None] + subsets("ab"):
                        yield Dated(past, now, dict(zip(sorted(dom), st)),
                                    second)


CLASS = list(dated())


def entails(premises, mut, goal="Inev"):
    kept = [p for p in premises if p != mut]
    hits = [m for m in CLASS if all(m.p[p] for p in kept)]
    bad = [m for m in hits if not m.p[goal]]
    return len(hits), len(bad), bad[0].key if bad else None


ROUTES = {"g6": ["PI", "Real", "Suiv", "Now"],
          "g8 (Fin granted)": ["PI", "Usc", "Suiv", "Now"],
          "g9": ["PI", "RealB", "Suiv", "Now"]}
OUTSIDE = {"a": (False, frozenset())}
for route, prem in ROUTES.items():
    @check(f"{route}: an inevitable", *prem)
    def route_holds(mut, prem=prem):
        return entails(prem, mut)

    @check(f"{route}: witness without a thing present now", "at_0",
           "r_empty")
    def witness(mut, prem=prem):
        pres = {None: OUTSIDE, "r_empty": {},
                "at_0": {"a": (False, frozenset({2}))}}[mut]
        m = Dated(True, 2, pres, frozenset()).p
        faults = [p for p in prem + ["E1"] if m[p] == (p == "Now")]
        return 1, len(faults) + m["Inev"], faults

for form in ("Epu", "RealB", "Usc"):
    @check(f"g10, {form}: with E1 and Ct, no thing present now needed",
           "Ct", "Rep", form)
    def superfluous(mut, form=form):
        return entails(["PI", "Rep", "Ct", "E1", form], mut)


@check("g10, Real: a thing present now is needed, witness until -5",
       "present_now")
def late(mut):
    window = frozenset({2}) if mut else frozenset()
    m = Dated(True, 2, {"a": (True, window)}, frozenset()).p
    faults = [p for p in ("PI", "Rep", "Ct", "E1", "Real") if not m[p]]
    return 1, len(faults) + m["Now"] + m["Inev"], faults


def static():
    objects = "zu"
    out = []
    for dom in subsets(objects):
        pairs = [(y, x) for x in dom for y in objects if y != x]
        out += [(dom, c) for c in subsets(pairs)]
    return out


def linked(cause, x):
    """A finite sequence of causes from x to a thing without a cause."""
    seen, todo = {x}, [x]
    while todo:
        y = todo.pop()
        up = {a for a, b in cause if b == y}
        if not up:
            return True
        todo += up - seen
        seen |= up
    return False


def modal(st):
    inev = frozenset.intersection(*[d for d, _c in st])
    some = frozenset.union(*[d for d, _c in st])
    nec = {x for x in inev if not any(x == b for _d, c in st for _a, b in c)}
    return dict(
        E1=bool(st[0][0]), notG=not nec, cont=bool(st[0][0] - inev),
        Pni=all(len({(y, x) in c for _d, c in st}) == 1
                for x in inev for y in some),
        PcAll=all(y in d for d, c in st for y, _x in c),
        bL4=all(linked(c, x) for d, c in st for x in inev))


PAIRS = [(a, b) for a in static() for b in static()] + [
    (a,) for a in static()]


@check("mention 'entailed by not G, on E1' as written has a countermodel",
       "Pni_PcAll_bL4_joined")
def mention(mut):
    joined = ["Pni", "PcAll", "bL4"] if mut else []
    hits = [st for st in PAIRS if all(modal(st)[p]
                                      for p in ["E1", "notG"] + joined)]
    counter = [st for st in hits if not modal(st)["cont"]]
    print(f"    antecedent {len(hits)}, countermodels {len(counter)}")
    return len(hits), int(not counter), None


@check("not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r",
       "E1", "notG", "Pni", "PcAll", "bL4")
def mention_joined(mut):
    kept = [p for p in ("E1", "notG", "Pni", "PcAll", "bL4") if p != mut]
    hits = [st for st in PAIRS if all(modal(st)[p] for p in kept)]
    bad = [st for st in hits if not modal(st)["cont"]]
    return len(hits), len(bad), bad[0] if bad else None


@check("the witness 'without Pn_i' (z, u, cause reversed) is one of them",
       "not_reversed")
def reversed_pair(mut):
    d = frozenset("zu")
    m = modal(((d, frozenset({("z", "u")})),
               (d, frozenset({("z", "u") if mut else ("u", "z")}))))
    good = m["E1"] and m["notG"] and not m["cont"] and m["PcAll"] and m["bL4"]
    return 1, int(not good or m["Pni"]), m


@check("T38 (b): Cause(a, b), n denials not With(a, e), Pc true, HT0 true",
       "a_at_1", "a_absent")
def t38(mut):
    count = bad = 0
    for n in range(1, 9):
        at = {"a": {1} if mut == "a_at_1" else {0}, "b": {1}}
        at.update({f"e{i}": {1} for i in range(n)})
        if mut == "a_absent":
            del at["a"]
        count += 1
        denied = all(not at.get("a", set()) & at[f"e{i}"] for i in range(n))
        bad += not (denied and "a" in at and all(at.values()))
    return count, bad, None


@check("T38 (b): under HT0, Cause(a, b) and not With(a, a) make Pc false",
       "HT0", "cause", "denial")
def t38_ht0(mut):
    count = bad = 0
    first = None
    for dom in subsets("abc"):
        pairs = [(y, x) for x in dom for y in "abc" if y != x]
        for cause in subsets(pairs):
            for st in itertools.product(subsets((0, 1)), repeat=len(dom)):
                at = dict(zip(sorted(dom), st))
                if mut != "HT0" and not all(at.values()):
                    continue
                if mut != "cause" and ("a", "b") not in cause:
                    continue
                if mut != "denial" and at.get("a"):
                    continue
                count += 1
                if all(y in dom for y, _x in cause):
                    bad += 1
                    first = first or (at, sorted(cause))
    return count, bad, first


GRIDS = [(0, 1, 2, 3, 4, 5), (0, 1, 3, 4, 7, 9)]


def datum(at_now, end_included):
    """All contingent: is there a model of the datum, Real_B and Suiv?"""
    count = bad = 0
    first = None
    for grid in GRIDS:
        for now in grid[1:]:
            for occ in subsets(grid[1:]):
                if now not in occ:
                    continue
                occ = occ | {0}
                empty = [t for t in grid if t not in occ]
                suiv = not any(t < u for t in empty for u in occ)
                past = [t for t in grid if t < now or
                        end_included and t == now]
                for b in range(1, grid[-1]):
                    q = [u for u in occ if u > b and (not at_now or u == now)]
                    if not q:
                        continue
                    count += 1
                    real_b = all(any(lo <= t <= hi for t in empty)
                                 for lo in past for hi in past if hi - lo > b)
                    if real_b and suiv:
                        bad += 1
                        first = first or (grid, "now", now, "occupied",
                                          sorted(occ), "B", b)
    return count, bad, first


@check("duration datum, past interval that may end now: an inevitable",
       "clause_removed")
def datum_closed(mut):
    return datum(mut is None, True)


@check("duration datum, past interval strictly before now: countermodel",
       "end_included")
def datum_strict(mut):
    count, bad, first = datum(True, mut is not None)
    print(f"    antecedent {count}, countermodels {bad}, first {first}")
    return count, int(not bad), None


def section(path, start, stop=None):
    text = (REPO / path).read_text()
    text = text[text.index(start):]
    return text[:text.index(stop, len(start))] if stop else text


@check("T45: eleven conjunctions in five groups", "one_per_line")
def t45(mut):
    text = section("modules/m3/resultats.md", "## T45.", "Preuve.")
    lines = [x for x in text.splitlines() if re.match(r"- \([a-e]\)", x)]
    total = len(lines) if mut else sum(1 + x.count(" ; ") for x in lines)
    return len(lines), int(len(lines) != 5 or total != 11), total


@check("figures of the summary and the debate are those of the outputs",
       "one_figure")
def figures(mut):
    out = section("annexes/verifications.md",
                  "## M3, recontrôle après corrections (2026-12-23)",
                  "\n## " if "\n## M3, second" in (
                      REPO / "annexes/verifications.md").read_text()
                  else None)
    wanted = [r"^situations pairs: (\d+)", r"^mutants: (\d+) ; checks: 32$",
              r"^checks: (\d+) ; checks failed: 0$",
              r"^witnesses: (\d+) ; clauses: (\d+) ; failed: 0$",
              r"^mutants: (\d+)$", r"^mutants: (\d+) ; checks: 22 ;"]
    found = []
    for pattern in wanted:
        for hit in re.findall(pattern, out, re.M):
            found += hit if isinstance(hit, tuple) else (hit,)
    count = bad = 0
    for path in ("modules/m3/bilan.md", "modules/m3/debat.md"):
        line = next(x for x in (REPO / path).read_text().splitlines()
                    if x.startswith("Contrôles mécaniques du [recontrôle]"))
        part = line[line.index("`check_m3_recheck.py`"):]
        said = re.findall(r"(\d[\d ]*) (?:contrôles|couples|mutants|modèles"
                          r"|clauses)", part)
        said = [x.replace(" ", "") for x in said]
        if mut:
            said[0] = "33"
        count += len(said)
        bad += sorted(said) != sorted(found)
        print(f"    {path}: {said}")
    print(f"    outputs: {found}")
    return count, bad, None


def main(mutant):
    failed = 0
    for name, f in CHECKS.items():
        hit = mutant and MUTANTS[mutant][0] == name
        count, bad, first = f(MUTANTS[mutant][1] if hit else None)
        wrong = bad or not count
        failed += bool(wrong)
        print(f"{'FAIL' if wrong else 'ok  '} {name}: "
              f"count={count} bad={bad}")
        if wrong:
            print("    first:", first)
    print(f"class: {len(CLASS)} ; pairs: {len(PAIRS)} ; "
          f"checks: {len(CHECKS)} ; checks failed: {failed}")
    return 1 if failed else 0


def all_mutants():
    status = 0
    for name, (target, _m) in MUTANTS.items():
        p = subprocess.run([sys.executable, "-I", __file__, sys.argv[1],
                            "--mutant", name], capture_output=True, text=True)
        lines = [x for x in p.stdout.splitlines() if x.startswith("FAIL")]
        alone = (p.returncode == 1 and len(lines) == 1 and not p.stderr
                 and lines[0].startswith(f"FAIL {target}: count="))
        status |= not alone
        print(f"exit={p.returncode} "
              f"{'target alone' if alone else 'NOT ALONE'} [{name}] "
              f"{p.stderr[-300:]}")
    missing = set(CHECKS) - {t for t, _m in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks without a mutant: "
          f"{sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[2:3] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   g6: an inevitable: count=1260 bad=0
ok   g6: witness without a thing present now: count=1 bad=0
ok   g8 (Fin granted): an inevitable: count=852 bad=0
ok   g8 (Fin granted): witness without a thing present now: count=1 bad=0
ok   g9: an inevitable: count=1260 bad=0
ok   g9: witness without a thing present now: count=1 bad=0
ok   g10, Epu: with E1 and Ct, no thing present now needed: count=1710 bad=0
ok   g10, RealB: with E1 and Ct, no thing present now needed: count=1710 bad=0
ok   g10, Usc: with E1 and Ct, no thing present now needed: count=1206 bad=0
ok   g10, Real: a thing present now is needed, witness until -5: count=1 bad=0
    antecedent 58, countermodels 30
ok   mention 'entailed by not G, on E1' as written has a countermodel: count=58 bad=0
ok   not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r: count=8 bad=0
ok   the witness 'without Pn_i' (z, u, cause reversed) is one of them: count=1 bad=0
ok   T38 (b): Cause(a, b), n denials not With(a, e), Pc true, HT0 true: count=8 bad=0
ok   T38 (b): under HT0, Cause(a, b) and not With(a, a) make Pc false: count=78 bad=0
ok   duration datum, past interval that may end now: an inevitable: count=464 bad=0
    antecedent 464, countermodels 29, first ((0, 1, 2, 3, 4, 5), 'now', 2, 'occupied', [0, 1, 2], 'B', 1)
ok   duration datum, past interval strictly before now: countermodel: count=464 bad=0
ok   T45: eleven conjunctions in five groups: count=5 bad=0
    modules/m3/bilan.md: ['32', '109489024', '167', '240', '1630', '240', '22', '49']
    modules/m3/debat.md: ['32', '109489024', '167', '240', '1630', '240', '22', '49']
    outputs: ['109489024', '167', '32', '22', '240', '1630', '240', '49']
ok   figures of the summary and the debate are those of the outputs: count=16 bad=0
class: 5550 ; pairs: 90 ; checks: 19 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 target alone [g6: an inevitable | PI]
exit=1 target alone [g6: an inevitable | Real]
exit=1 target alone [g6: an inevitable | Suiv]
exit=1 target alone [g6: an inevitable | Now]
exit=1 target alone [g6: witness without a thing present now | at_0]
exit=1 target alone [g6: witness without a thing present now | r_empty]
exit=1 target alone [g8 (Fin granted): an inevitable | PI]
exit=1 target alone [g8 (Fin granted): an inevitable | Usc]
exit=1 target alone [g8 (Fin granted): an inevitable | Suiv]
exit=1 target alone [g8 (Fin granted): an inevitable | Now]
exit=1 target alone [g8 (Fin granted): witness without a thing present now | at_0]
exit=1 target alone [g8 (Fin granted): witness without a thing present now | r_empty]
exit=1 target alone [g9: an inevitable | PI]
exit=1 target alone [g9: an inevitable | RealB]
exit=1 target alone [g9: an inevitable | Suiv]
exit=1 target alone [g9: an inevitable | Now]
exit=1 target alone [g9: witness without a thing present now | at_0]
exit=1 target alone [g9: witness without a thing present now | r_empty]
exit=1 target alone [g10, Epu: with E1 and Ct, no thing present now needed | Ct]
exit=1 target alone [g10, Epu: with E1 and Ct, no thing present now needed | Rep]
exit=1 target alone [g10, Epu: with E1 and Ct, no thing present now needed | Epu]
exit=1 target alone [g10, RealB: with E1 and Ct, no thing present now needed | Ct]
exit=1 target alone [g10, RealB: with E1 and Ct, no thing present now needed | Rep]
exit=1 target alone [g10, RealB: with E1 and Ct, no thing present now needed | RealB]
exit=1 target alone [g10, Usc: with E1 and Ct, no thing present now needed | Ct]
exit=1 target alone [g10, Usc: with E1 and Ct, no thing present now needed | Rep]
exit=1 target alone [g10, Usc: with E1 and Ct, no thing present now needed | Usc]
exit=1 target alone [g10, Real: a thing present now is needed, witness until -5 | present_now]
exit=1 target alone [mention 'entailed by not G, on E1' as written has a countermodel | Pni_PcAll_bL4_joined]
exit=1 target alone [not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r | E1]
exit=1 target alone [not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r | notG]
exit=1 target alone [not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r | Pni]
exit=1 target alone [not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r | PcAll]
exit=1 target alone [not G, E1, Pn_i, Pc everywhere, b_L4: a contingent in r | bL4]
exit=1 target alone [the witness 'without Pn_i' (z, u, cause reversed) is one of them | not_reversed]
exit=1 target alone [T38 (b): Cause(a, b), n denials not With(a, e), Pc true, HT0 true | a_at_1]
exit=1 target alone [T38 (b): Cause(a, b), n denials not With(a, e), Pc true, HT0 true | a_absent]
exit=1 target alone [T38 (b): under HT0, Cause(a, b) and not With(a, a) make Pc false | HT0]
exit=1 target alone [T38 (b): under HT0, Cause(a, b) and not With(a, a) make Pc false | cause]
exit=1 target alone [T38 (b): under HT0, Cause(a, b) and not With(a, a) make Pc false | denial]
exit=1 target alone [duration datum, past interval that may end now: an inevitable | clause_removed]
exit=1 target alone [duration datum, past interval strictly before now: countermodel | end_included]
exit=1 target alone [T45: eleven conjunctions in five groups | one_per_line]
exit=1 target alone [figures of the summary and the debate are those of the outputs | one_figure]
mutants: 44 ; checks without a mutant: []
```

## M3, troisième recontrôle (2026-12-23)

Contrôles du vérificateur sur la route miroir de g7 (débat de M3, SD5, commit 4549690), sur la liste des épreuves perdues sous M3-1 bis (ii) (commit a6ed14a) et sur les corrections laissées au formalisateur. Verdicts : [vérificateur, troisième recontrôle](../modules/m3/tour2/verificateur-recontrole-3.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `count` est l'effectif de l'antécédent, ou le nombre d'objets lus ; un contrôle échoue si ce nombre est nul. Chaque mutant touche un seul contrôle, tourne dans son propre processus sur ce seul contrôle, et doit sortir en 1 sur un effectif non nul.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m3_recheck3.py DEPOT` | 0 | 18 contrôles, 0 échec |
| `python3 -I check_m3_recheck3.py DEPOT --all-mutants` | 0 | 40 mutants, tous en 1 |

Classe datée. Le temps de `r` est une suite de zéro à trois blocs : `P`, un instant ; `W`, une copie des `1/n`, sans premier instant ; `U`, en tête seulement, une copie des entiers jusqu'à `0`, passé sans borne. Une chose est présente sur des blocs entiers, ou hors du temps. Les blocs `W` sont nécessaires : sur des temps finis, HT0 et Cnt_1 donnent déjà la conclusion.

Bornes. Route : deux choses et une cause hors de tout domaine, trois blocs ; trois choses, deux blocs. Épreuves : deux noms, `a` et `b`, une troisième chose hors du temps ou toujours présente, trois blocs ; hypothèses lues dans `r`. Une observation est la valeur, vraie ou fausse, de `E`, `Cause`, `Avec` et `Avant` sur `a` et `b` ; une hypothèse est réfutée si aucun modèle de la classe ne la rend vraie avec elles. Les trois nombres de chaque ligne comptent les diagrammes qui la réfutent : avec les énoncés datés ; avec eux, sans `¬Avec(a, a)` ni `¬Avec(b, b)` ; sans eux.

Un échec du premier lancement, corrigé : trois contrôles sortaient en échec. Pour deux, la classe manquait de temps où `a` et `b` alternent, ce qui faisait paraître réfutées Deb_i, HT0 et Ct sans `¬Avec(a, a)` ; les diagrammes ont été tirés de trois blocs au lieu de deux, et trois temps de quatre blocs ajoutés. Pour le troisième, deux colonnes du tableau des camps étaient lues collées. Les résultats attendus n'ont pas été changés.

Non contrôlé ici : `Dur_q`, maintenant, les propriétés, plus de deux noms, Préc_ε, Fin, les choix successifs, U0, Pr, Pr_i et Sv, l'inscription des prémisses et leurs refus. L'absence d'épreuve ne vaut que dans la classe. Dans `camps`, la place de Préc_ε en n3, n4, n5 et n8 et les renvois abrégés de Ct sont donnés au script, non lus.

### `check_m3_recheck3.py` : route miroir de g7, épreuves perdues, camps (vérificateur)

```python
"""Third recheck of M3: the mirror of g7, and what M3-1 bis (ii) removes.

Time of r: at most three blocks, in order. "P" is one instant; "W" is a
copy of 1/n, n >= 1 (no first instant, bounded); "U", first only, is a
copy of the integers up to 0 (no first instant, unbounded). A thing is
present on whole blocks. The table of lost tests adds three times of four
blocks, so that a and b may alternate after an empty block. Second situation: a domain only, no cause.
Hypotheses are read in r. An outsider "o" exists in no situation.

Usage: check_m3_recheck3.py REPOSITORY [--mutant NAME | --all-mutants]
"""
import itertools
import pathlib
import re
import subprocess
import sys

REPO = pathlib.Path(sys.argv[1])
CHECKS, MUTANTS = {}, {}


def check(name, *mutants):
    def add(f):
        CHECKS[name] = f
        MUTANTS.update({f"{name} | {m}": (name, m) for m in mutants})
        return f
    return add


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1)
            for c in itertools.combinations(items, n)]


def times(size):
    out = [""]
    for n in range(1, size + 1):
        out += ["".join(t) for t in itertools.product(
            "PWU", *["PW"] * (n - 1))]
    return out


class M:
    """pres: thing of r -> blocks; cause: pairs (cause, effect)."""
    def __init__(self, time, pres, second, cause):
        self.time, self.pres, self.cause = time, pres, cause
        self.dom = frozenset(pres)
        self.inev = self.dom & second
        self.cont = self.dom - second
        self.timed = frozenset(x for x in pres if pres[x])
        self.occ = sorted(set().union(*pres.values()) if pres else ())
        self.nec = frozenset(
            x for x in self.inev if not any(e == x for _c, e in cause))

    def causes(self, x):
        return {c for c, e in self.cause if e == x}

    def begun(self, x, i):
        if x not in self.timed:
            return False
        first = min(self.pres[x])
        return self.time[first] == "P" if i == 1 else first > 0

    def precedes(self, c, x):
        return min(self.pres[c]) < min(self.pres[x])

    def linked(self, x):
        seen, todo = set(), [x]
        while todo:
            for c in self.causes(todo.pop()) - seen:
                seen.add(c)
                todo.append(c)
        return seen

    def empty_before_occupied(self):
        return any(t not in self.occ and t < u
                   for t in range(len(self.time)) for u in self.occ)


def all_begun(m, things, i):
    return all(m.begun(x, i) for x in things)


def prec(m):
    return all(m.precedes(c, x) for c, x in m.cause
               if c in m.timed and x in m.timed)


def precf(m):
    return all(c in m.timed and x in m.timed and m.precedes(c, x)
               for c, x in m.cause)


def real(m):
    return (bool(m.inev) or "U" not in m.time
            or len(m.occ) < len(m.time))


def cycle(m):
    return any(x in m.linked(x) for x in m.dom)


H = {
    "Com_1": lambda m: all(m.causes(x) for x in m.dom if m.begun(x, 1)),
    "Com_2": lambda m: all(m.causes(x) for x in m.dom if m.begun(x, 2)),
    "Deb_c,1": lambda m: all_begun(m, m.cont, 1),
    "Deb_c,2": lambda m: all_begun(m, m.cont, 2),
    "Deb_1": lambda m: all_begun(m, m.dom, 1),
    "Deb_2": lambda m: all_begun(m, m.dom, 2),
    "Cnt_1": lambda m: all(x in m.cont for x in m.dom if m.begun(x, 1)),
    "Cnt_2": lambda m: all(x in m.cont for x in m.dom if m.begun(x, 2)),
    "MC_d or MC_v": lambda m: bool(m.time) and (
        "U" not in m.time or 0 not in m.occ),
    "MC_p": lambda m: bool(m.occ) and m.time[m.occ[0]] == "P",
    "MC_c1": lambda m: all_begun(m, m.timed, 1),
    "MC_c2": lambda m: all_begun(m, m.timed, 2),
    "PI_d": lambda m: "U" in m.time,
    "Prec": prec,
    "Prec_f": precf,
    "Ct": lambda m: m.cont <= m.timed,
    "HT0": lambda m: m.dom == m.timed,
    "Nht": lambda m: not m.nec & m.timed,
    "H2_d": lambda m: not m.nec or all(
        m.causes(x) & m.nec for x in m.cont),
    "H2_s": lambda m: not m.nec or all(
        m.linked(x) & m.nec for x in m.cont),
    "Real": real,
    "Real_B": lambda m: bool(m.inev) or "U" not in m.time or 0 not in m.occ,
    "Epu": lambda m: (bool(m.inev) or "U" not in m.time
                      or m.empty_before_occupied()),
    "Suiv": lambda m: not m.empty_before_occupied(),
    "Rep": lambda m: m.dom != m.timed or not m.empty_before_occupied(),
    "Us": lambda m: "U" not in m.time or 0 not in m.occ,
    "Us_c": lambda m: "U" not in m.time or not any(
        0 in m.pres[x] for x in m.cont),
    "Perm": lambda m: all(len(m.pres[x]) in (0, len(m.time))
                          for x in m.inev),
    "Iso": lambda m: all(any(x in p for p in m.cause) for x in m.dom),
    "Cst": lambda m: "U" not in m.time or all(
        m.causes(x) & m.dom for x in m.dom),
    "Pc": lambda m: all(c in m.dom for c, _x in m.cause),
    "Pc_m": lambda m: all(
        c in m.dom and (not m.pres[c] or m.pres[x] <= m.pres[c])
        for c, x in m.cause),
    "(b), (b_ens)": lambda m: not cycle(m),
    "HTr": lambda m: bool(m.time),
    "Now": lambda m: bool(m.occ),
    "A contingent": lambda m: bool(m.cont),
    "Good order": lambda m: set(m.time) <= {"P"},
    "First occupied": lambda m: m.time[:1] == "P" and 0 in m.occ,
    "Nec in r": lambda m: not m.cont,
    "Cont in r": lambda m: not m.inev,
    "Pr_c": lambda m: all(m.causes(x) for x in m.cont),
}
NAMES = list(H)
G_ONLY = ["Deb_c,1", "Deb_c,2", "MC_d or MC_v", "Ct", "Real", "Real_B",
          "Epu", "Suiv", "Rep", "Us_c", "Pc", "Pc_m", "(b), (b_ens)",
          "Now", "First occupied", "Pr_c"]
NOT_G_ONLY = ["Deb_1", "Deb_2", "Cnt_1", "Cnt_2", "Nht", "H2_d", "H2_s",
              "Us", "Perm", "Iso", "Cst", "A contingent"]


def models(things, size, outsider=True, fe=True):
    """Every model of the class whose things exist in r, or not."""
    for time in times(size):
        states = [None] + subsets(range(len(time)))
        for st in itertools.product(states, repeat=len(things)):
            pres = {x: s for x, s in zip(things, st) if s is not None}
            effects = list(pres) + (["o"] if not fe else [])
            source = list(things) + (["o"] if outsider else [])
            pairs = [(c, x) for x in effects for c in source if c != x]
            for second in subsets(pres):
                for cause in subsets(pairs):
                    yield M(time, pres, second, cause)


MIRROR = ["HT0", "Prec", "MC_p", "Cnt_1"]
for h2 in ("H2_d", "H2_s"):
    @check(f"mirror route, {h2}: no necessary being", *MIRROR, h2)
    def route(mut, h2=h2):
        kept = [H[p] for p in MIRROR + [h2] if p != mut]
        hits = [m for m in models("xg", 3) if all(p(m) for p in kept)]
        bad = [m for m in hits if m.nec]
        first = (bad[0].time, bad[0].pres, bad[0].cause) if bad else ""
        return len(hits), len(bad), first


@check("mirror route, H2_s, three things, two blocks", *MIRROR, "H2_s")
def route_three(mut):
    kept = [H[p] for p in MIRROR + ["H2_s"] if p != mut]
    hits = [m for m in models("xzg", 2, outsider=False)
            if all(p(m) for p in kept)]
    return len(hits), sum(bool(m.nec) for m in hits), ""


@check("mirror route needs FE, not Pc: H2_s through a missing thing",
       "FE_kept")
def needs_fe(mut):
    kept = [H[p] for p in MIRROR + ["H2_s"]]
    hits = [m for m in models("xg", 2, fe=bool(mut))
            if m.nec and all(p(m) for p in kept)]
    missing = [m for m in hits if ("g", "o") in m.cause
               and ("o", "x") in m.cause]
    return 1, not missing, len(missing)


@check("mirror route: premises true with Pc false", "Pc_joined")
def without_pc(mut):
    kept = [H[p] for p in MIRROR + ["H2_d", "H2_s"]]
    hits = [m for m in models("xg", 2) if all(p(m) for p in kept)
            and H["Pc"](m) == bool(mut)]
    bad = [m for m in hits if m.nec or H["Pc"](m)]
    return len(hits), len(bad), ""


P0 = frozenset({0})
ALL = frozenset({0, 1})
ONE = frozenset({1})
WITNESS = {
    "none": M("P", {"a": P0}, frozenset(), frozenset()),
    "HT0": M("P", {"x": P0, "g": frozenset()}, frozenset("g"),
             frozenset({("g", "x")})),
    "Prec": M("PW", {"x": P0, "g": ONE}, frozenset("g"),
              frozenset({("g", "x")})),
    "MC_p": M("UP", {"x": ONE, "g": ALL}, frozenset("g"),
              frozenset({("g", "x")})),
    "Cnt_1": M("P", {"a": P0}, frozenset("a"), frozenset()),
    "H2": M("PW", {"x": P0, "g": ONE}, frozenset("g"), frozenset()),
}
SPOILT = {
    "none": M("P", {"a": P0}, frozenset("a"), frozenset()),
    "HT0": M("P", {"x": P0, "g": P0}, frozenset("g"),
             frozenset({("g", "x")})),
    "Prec": M("PP", {"x": P0, "g": ONE}, frozenset("g"),
              frozenset({("g", "x")})),
    "MC_p": M("PP", {"x": ONE, "g": ALL}, frozenset("g"),
              frozenset({("g", "x")})),
    "Cnt_1": M("P", {"a": P0}, frozenset(), frozenset()),
    "H2": M("PW", {"x": P0, "g": ONE}, frozenset("g"),
            frozenset({("g", "x")})),
}
for gone in WITNESS:
    @check(f"witness, premise removed: {gone}", "spoilt")
    def witness(mut, gone=gone):
        m = (SPOILT if mut else WITNESS)[gone]
        want = {p: p != gone for p in MIRROR}
        want.update(H2_d=gone != "H2", H2_s=gone != "H2")
        faults = [p for p in want if H[p](m) != want[p]]
        if bool(m.nec) != (gone != "none"):
            faults.append("G")
        if gone != "HT0" and not all(H[p](m) for p in ("Pc",)):
            faults.append("Pc")
        return 1, len(faults), faults


@check("good order: HT0 and Cnt_1 already give the conclusion",
       "HT0", "Cnt_1", "Good order")
def good_order(mut):
    kept = [H[p] for p in ("HT0", "Cnt_1", "Good order") if p != mut]
    hits = [m for m in models("xg", 2) if m.dom and all(p(m) for p in kept)]
    return len(hits), sum(bool(m.nec) for m in hits), ""


@check("HT0 and Nht give the conclusion", "HT0", "Nht")
def two(mut):
    kept = [H[p] for p in ("HT0", "Nht") if p != mut]
    hits = [m for m in models("xg", 2) if m.dom and all(p(m) for p in kept)]
    return len(hits), sum(bool(m.nec) for m in hits), ""


@check("HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict", "HT0", "Prec",
       "MC_p", "Cnt_1", "Pr_c", "Pc")
def conjunction(mut):
    need = ["HT0", "Prec", "MC_p", "Cnt_1", "Pr_c", "Pc"]
    kept = [H[p] for p in need if p != mut]
    count = bad = 0
    for m in models("xg", 2):
        rest = sum(not p(m) for p in kept)
        count += rest <= 1
        bad += not rest
    return count, bad, ""


def diagram(m):
    """Truth of the ten atoms on the names a and b."""
    d = m.dom
    pa, pb = (m.pres.get(x, frozenset()) for x in "ab")
    return ("a" in d, "b" in d, ("a", "b") in m.cause,
            ("b", "a") in m.cause, bool(pa), bool(pb), bool(pa & pb),
            bool(pa and pb) and max(pa) < min(pb),
            bool(pa and pb) and max(pb) < min(pa))


def build(change=None):
    """diagram -> masks of the hypotheses true together above it."""
    hyps = dict(H)
    if change:
        hyps.update(change)
    tests = [hyps[n] for n in NAMES]
    base = {diagram(m) for m in models("ab", 3, outsider=False)}
    table = {d: set() for d in base}
    for time in times(3) + ["PPPP", "WPPP", "UPPP"]:
        free = (None,) if len(time) == 4 else (None, "out", "always")
        blocks = subsets(range(len(time)))
        whole = frozenset(range(len(time)))
        for sa, sb, sg in itertools.product(
                [None] + blocks, [None] + blocks, free):
            if sg == "always" and not time:
                continue
            pres = {x: s for x, s in (("a", sa), ("b", sb)) if s is not None}
            if sg:
                pres["g"] = whole if sg == "always" else frozenset()
            pairs = [(c, x) for x in pres for c in "abg" if c != x]
            for cause in subsets(pairs):
                d = diagram(M(time, pres, frozenset(), cause))
                if d not in table:
                    continue
                for second in subsets(pres):
                    m = M(time, pres, second, cause)
                    table[d].add(sum(1 << i for i, t in enumerate(tests)
                                     if t(m)))
    return table


CACHE = {}


def table(key="plain", change=None):
    if key not in CACHE:
        CACHE[key] = build(change)
    return CACHE[key]


def visible(d, mode):
    """What is recorded: all; all but 'a is at no instant'; no dated atom."""
    if mode == "dated":
        return d
    if mode == "no self-absence":
        return d[:4] + (d[4] or None, d[5] or None) + d[6:]
    return d[:4]


def refuted(tab, wanted, mode):
    """Diagrams above which no model of the class makes wanted true."""
    out = []
    want = sum(1 << NAMES.index(n) for n in wanted)
    good = {d for d, ms in tab.items() if any(k & want == want for k in ms)}
    for d in tab:
        v = visible(d, mode)
        if not any(all(p is None or p == q for p, q in zip(v, e))
                   for e in good):
            out.append(d)
    return out


def loses(tab, wanted):
    """(refuted if dated, without self-absence, without dated atoms)."""
    return tuple(len(refuted(tab, wanted, mode)) for mode in
                 ("dated", "no self-absence", "undated"))


FOUND = {"Deb_1": (1, 0, 0), "Deb_2": (1, 0, 0), "HT0": (1, 0, 0),
         "Prec": (1, 1, 0), "Prec_f": (1, 1, 1), "Pc": (0, 0, 1),
         "Pc_m": (1, 1, 1), "(b), (b_ens)": (0, 0, 1)}


@check("lost tests, one hypothesis at a time", "Deb_out_of_time_allowed",
       "HT0_as_Ct")
def singles(mut):
    change = {
        None: None,
        "Deb_out_of_time_allowed": {
            f"Deb_{i}": (lambda m, i=i: all_begun(m, m.timed, i))
            for i in (1, 2)},
        "HT0_as_Ct": {"HT0": H["Ct"]}}[mut]
    tab = table(mut or "plain", change)
    bad, shown = 0, []
    for n in NAMES:
        dated, noself, undated = loses(tab, [n])
        more = dated > undated
        got = (int(more), int(noself > undated), int(undated > 0))
        want = FOUND.get(n, (0, 0, 0))
        if got != want:
            bad += 1
            shown.append(f"{n}: {got}, expected {want}")
        elif any(got):
            shown.append(f"{n}: {dated}, {noself}, {undated}")
    return len(tab), bad, "\n      ".join([""] + shown)


PAIRS = ["Deb_c,1", "Deb_c,2", "Ct", "Cnt_1", "Cnt_2", "Perm", "Nht",
         "H2_d", "H2_s", "Com_1", "Com_2", "Iso", "Cst", "Us", "Us_c"]


def pairs(tab, goal):
    out = {}
    for n in PAIRS:
        got = loses(tab, [n, goal])
        if got[0] > got[2]:
            out[n] = int(got[1] > got[2])
    return out


@check("dated data that give an inevitable, one hypothesis joined",
       "Ct_dropped")
def give_inevitable(mut):
    change = {"Ct": lambda m: True} if mut else None
    got = pairs(table(mut or "plain", change), "Cont in r")
    want = {"Deb_c,1": 0, "Deb_c,2": 0, "Ct": 0}
    return len(PAIRS), got != want, got


@check("dated data that give a contingent, one hypothesis joined",
       "Perm_dropped")
def give_contingent(mut):
    change = {"Perm": lambda m: True} if mut else None
    got = pairs(table(mut or "plain", change), "Nec in r")
    want = {"Cnt_2": 1, "Perm": 1}
    return len(PAIRS), got != want, got


TOKENS = {
    "Com_i": r"Com_", "Deb_c,i": r"Deb_c", "Deb_i": r"Deb_[i2]",
    "Cnt_i": r"Cnt_", "« MC_d ou MC_v »": r"MC_d ou MC_v",
    "MC_p": r"MC_p", "MC_ci": r"MC_ci", "PI_d": r"PI_d",
    "Préc": r"Préc(?!_)", "Préc_f": r"Préc_f", "Préc_ε": r"Préc_ε",
    "Ct": r"\bCt\b", "HT0": r"HT0", "Nht": r"Nht",
    "H2 (M0, M2)": r"\bH2\b", "Réal": r"Réal(?!_)", "Réal_B": r"Réal_B",
    "Épu": r"Épu", "Suiv": r"Suiv", "Rep": r"\bRep\b",
    "Us": r"\bUs\b(?!_)", "Us_c": r"Us_c", "Perm": r"Perm",
    "Iso": r"\bIso\b", "Cst": r"Cst", "Fin": r"\bFin\b",
    "Une chose présente maintenant": r"une chose présente maintenant",
    "Un contingent existe": r"\bun contingent\b(?! hors)"}
INDIRECT = {"Préc_ε": {"n3", "n4", "n5", "n8"}, "H2 (M0, M2)": set()}


@check("camps: the table and the routes of T44 agree", "Deb_i_to_G",
       "n4_dropped")
def camps(mut):
    text = (REPO / "modules/m3/resultats.md").read_text()
    lines = re.findall(r"^\| ([gn]\d+) \| ([^|]+) \|", text, re.M)
    routes = {}
    for name, premises in lines:
        routes.setdefault(name, premises)
    if mut == "n4_dropped":
        del routes["n4"]
    if mut == "Deb_i_to_G":
        routes["g5"] = routes["g5"].replace("Deb_c,2", "Deb_2")
    rows = re.findall(r"^\| ([^|]+) \| [^|]+ \| ([^|]+) \| ([^|]+) \|$",
                      (REPO / "modules/m3/hypotheses.md").read_text(), re.M)
    bad, shown = 0, []
    for name, to_g, to_not in rows:
        if name not in TOKENS:
            continue
        used = {r for r, p in routes.items() if re.search(TOKENS[name], p)}
        used |= INDIRECT.get(name, set())
        cited = set(re.findall(r"\b[gn]\d+", to_g + " " + to_not))
        cited |= {"g4", "g10", "g13"} & used if name == "Ct" else set()
        label = (bool({r for r in used if r[0] == "g"}),
                 bool({r for r in used if r[0] == "n"}))
        side = {(1, 0): "G", (0, 1): "not G", (1, 1): "both",
                (0, 0): "none"}[label]
        diff = used ^ cited
        bad += bool(diff)
        shown.append(f"{name}: {side} {sorted(used)}"
                     + (f" DIFFERS {sorted(diff)}" if diff else ""))
    return len(shown), bad, "\n      ".join([""] + shown)


def main(mutant):
    target, change = MUTANTS[mutant] if mutant else (None, None)
    names = [target] if target and "--quick" in sys.argv else list(CHECKS)
    failed = 0
    for name in names:
        count, bad, note = CHECKS[name](change if name == target else None)
        ok = count > 0 and not bad
        failed += not ok
        print(f"{'ok  ' if ok else 'FAIL'} {name}: count={count} "
              f"bad={int(bad)} {note}".rstrip())
    print(f"checks: {len(names)} ; checks failed: {failed}")
    return 1 if failed else 0


def all_mutants():
    """Each mutant alone on its target: the others get no change."""
    status = 0
    for name, (target, _m) in MUTANTS.items():
        p = subprocess.run([sys.executable, "-I", __file__, str(REPO),
                            "--mutant", name, "--quick"],
                           capture_output=True, text=True)
        good = (p.returncode == 1 and not p.stderr
                and p.stdout.startswith(f"FAIL {target}: count=")
                and not p.stdout.startswith(f"FAIL {target}: count=0 "))
        status |= not good
        print(f"exit={p.returncode} {'fails' if good else 'WRONG'} "
              f"[{name}] {p.stderr[-300:]}".rstrip())
    missing = set(CHECKS) - {t for t, _m in MUTANTS.values()}
    print(f"mutants: {len(MUTANTS)} ; checks without a mutant: "
          f"{sorted(missing)}")
    return 1 if status or missing else 0


if __name__ == "__main__":
    if sys.argv[2:3] == ["--all-mutants"]:
        sys.exit(all_mutants())
    sys.exit(main(sys.argv[3] if sys.argv[2:3] == ["--mutant"] else None))
```

Sortie, code 0 :

```text
ok   mirror route, H2_d: no necessary being: count=2168 bad=0
ok   mirror route, H2_s: no necessary being: count=2168 bad=0
ok   mirror route, H2_s, three things, two blocks: count=734 bad=0
ok   mirror route needs FE, not Pc: H2_s through a missing thing: count=1 bad=0 4
ok   mirror route: premises true with Pc false: count=152 bad=0
ok   witness, premise removed: none: count=1 bad=0 []
ok   witness, premise removed: HT0: count=1 bad=0 []
ok   witness, premise removed: Prec: count=1 bad=0 []
ok   witness, premise removed: MC_p: count=1 bad=0 []
ok   witness, premise removed: Cnt_1: count=1 bad=0 []
ok   witness, premise removed: H2: count=1 bad=0 []
ok   good order: HT0 and Cnt_1 already give the conclusion: count=192 bad=0
ok   HT0 and Nht give the conclusion: count=3087 bad=0
ok   HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict: count=369 bad=0
ok   lost tests, one hypothesis at a time: count=37 bad=0 
      Deb_1: 16, 0, 0
      Deb_2: 16, 0, 0
      Prec: 6, 6, 0
      Prec_f: 19, 13, 11
      HT0: 16, 0, 0
      Pc: 4, 4, 4
      Pc_m: 13, 13, 4
      (b), (b_ens): 7, 7, 7
ok   dated data that give an inevitable, one hypothesis joined: count=15 bad=0 {'Deb_c,1': 0, 'Deb_c,2': 0, 'Ct': 0}
ok   dated data that give a contingent, one hypothesis joined: count=15 bad=0 {'Cnt_2': 1, 'Perm': 1}
ok   camps: the table and the routes of T44 agree: count=28 bad=0 
      Com_i: both ['g13', 'g3', 'g4', 'n1', 'n3', 'n6', 'n7', 'n8']
      Deb_c,i: G ['g12', 'g3', 'g5']
      Deb_i: not G ['n1', 'n11', 'n2']
      Cnt_i: not G ['n2', 'n3', 'n5', 'n6']
      « MC_d ou MC_v »: G ['g1']
      MC_p: both ['g11', 'g2', 'g7', 'n5']
      MC_ci: both ['g4', 'n3', 'n6', 'n8']
      PI_d: both ['g10', 'g6', 'g8', 'g9', 'n10', 'n9']
      Préc: G ['g7']
      Préc_f: both ['g11', 'g12', 'g2', 'n3', 'n4', 'n5', 'n8']
      Préc_ε: both ['g1', 'n3', 'n4', 'n5', 'n8']
      Ct: G ['g10', 'g13', 'g4']
      HT0: both ['g7', 'n6', 'n7', 'n9']
      Nht: not G ['n4']
      H2 (M0, M2): not G ['n3', 'n4', 'n5']
      Réal: G ['g10', 'g6']
      Réal_B: G ['g10', 'g9']
      Épu: G ['g10']
      Suiv: G ['g6', 'g8', 'g9']
      Rep: G ['g10']
      Us: not G ['n9']
      Us_c: G ['g10', 'g8']
      Perm: not G ['n9']
      Iso: not G ['n8']
      Cst: not G ['n10']
      Fin: G ['g10', 'g8']
      Une chose présente maintenant: G ['g10', 'g6', 'g8', 'g9']
      Un contingent existe: not G ['n3', 'n4']
checks: 18 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [mirror route, H2_d: no necessary being | HT0]
exit=1 fails [mirror route, H2_d: no necessary being | Prec]
exit=1 fails [mirror route, H2_d: no necessary being | MC_p]
exit=1 fails [mirror route, H2_d: no necessary being | Cnt_1]
exit=1 fails [mirror route, H2_d: no necessary being | H2_d]
exit=1 fails [mirror route, H2_s: no necessary being | HT0]
exit=1 fails [mirror route, H2_s: no necessary being | Prec]
exit=1 fails [mirror route, H2_s: no necessary being | MC_p]
exit=1 fails [mirror route, H2_s: no necessary being | Cnt_1]
exit=1 fails [mirror route, H2_s: no necessary being | H2_s]
exit=1 fails [mirror route, H2_s, three things, two blocks | HT0]
exit=1 fails [mirror route, H2_s, three things, two blocks | Prec]
exit=1 fails [mirror route, H2_s, three things, two blocks | MC_p]
exit=1 fails [mirror route, H2_s, three things, two blocks | Cnt_1]
exit=1 fails [mirror route, H2_s, three things, two blocks | H2_s]
exit=1 fails [mirror route needs FE, not Pc: H2_s through a missing thing | FE_kept]
exit=1 fails [mirror route: premises true with Pc false | Pc_joined]
exit=1 fails [witness, premise removed: none | spoilt]
exit=1 fails [witness, premise removed: HT0 | spoilt]
exit=1 fails [witness, premise removed: Prec | spoilt]
exit=1 fails [witness, premise removed: MC_p | spoilt]
exit=1 fails [witness, premise removed: Cnt_1 | spoilt]
exit=1 fails [witness, premise removed: H2 | spoilt]
exit=1 fails [good order: HT0 and Cnt_1 already give the conclusion | HT0]
exit=1 fails [good order: HT0 and Cnt_1 already give the conclusion | Cnt_1]
exit=1 fails [good order: HT0 and Cnt_1 already give the conclusion | Good order]
exit=1 fails [HT0 and Nht give the conclusion | HT0]
exit=1 fails [HT0 and Nht give the conclusion | Nht]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | HT0]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | Prec]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | MC_p]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | Cnt_1]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | Pr_c]
exit=1 fails [HT0, Prec, MC_p, Cnt_1, Pr_c, Pc contradict | Pc]
exit=1 fails [lost tests, one hypothesis at a time | Deb_out_of_time_allowed]
exit=1 fails [lost tests, one hypothesis at a time | HT0_as_Ct]
exit=1 fails [dated data that give an inevitable, one hypothesis joined | Ct_dropped]
exit=1 fails [dated data that give a contingent, one hypothesis joined | Perm_dropped]
exit=1 fails [camps: the table and the routes of T44 agree | Deb_i_to_G]
exit=1 fails [camps: the table and the routes of T44 agree | n4_dropped]
mutants: 40 ; checks without a mutant: []
```

## M4, premier tour (2026-12-23)

Contrôles du vérificateur sur le brouillon de M4 (commit 693514f) et sur trois restes de M3. Verdicts : [vérificateur, premier tour de M4](../modules/m4/tour1/verificateur.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `count` est l'effectif de l'antécédent, ou le nombre de modèles écrits ; un contrôle échoue si ce nombre est nul. Pour les conjonctions incompatibles (« no model »), `count` est le nombre de modèles parcourus, les prémisses n'en ayant aucun. Chaque mutant retire une prémisse, altère une clause ou inverse une valeur attendue ; il tourne dans son propre processus sur un seul contrôle, s'arrête au premier contre-modèle, et doit sortir en 1 sur un effectif non nul.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m4.py` | 0 | 80 contrôles, 0 échec |
| `python3 -I check_m4.py --all-mutants` | 0 | 270 mutants, tous en 1 |
| `python3 -I check_m4.py --explore` | 0 | 57 ensembles minimaux de prémisses, à trier à la main |
| `python3 -I check_m4_dated.py` | 0 | 32 contrôles, 0 échec |
| `python3 -I check_m4_dated.py --all-mutants` | 0 | 137 mutants, tous en 1 |

Classes non datées. A : trois objets, deux situations. B : deux objets, trois situations. E : deux objets, deux situations. Cycles permis, causes hors de tout domaine permises. D : quatre objets, deux situations, sans cycle, toute cause existant. `Choisit`, `Connaît`, `Vise`, `Partie` reçoivent toute extension que leurs limites permettent ; `Vise(x, y, z)` y est réduit à la paire (`x`, `y`). Classe datée : deux choses, deux situations, une suite de zéro à deux blocs (trois pour n3) ; `P`, un instant ; `W`, une copie des `1/n`, sans premier instant.

Au fini, (b) veut dire « aucun cycle », et les choix successifs n'ont pas d'emploi. Là où le texte donne une chaîne infinie pour témoin de (b), le script emploie un cycle.

Échecs avant ces résultats, corrigés dans les scripts, sans changer un énoncé contrôlé. 1. Un témoin de ma main était faux : `{g, h, c} / {g, h}`, `g → c`, ne rend pas Fond fausse ; il y faut deux contingents. 2. Six mutants de `check_m4.py` survivaient, faute d'objets : T49 (e) a reçu la classe D, T53 (c) la classe A. 3. Un mutant de `check_m4_dated.py` survivait (n3, sans Cnt_2) : il demande trois blocs. 4. Deux lancements trop longs ont été arrêtés ; les bornes de `Vise` et du volet daté ont été réduites à celles dites ici.

`--explore` cherche les ensembles minimaux d'au plus six énoncés qui donnent `G`, ou `¬G`, dans A et B. Il propose, il ne prouve pas : plusieurs lignes ne tiennent qu'à la petitesse de la classe (H2_d et Sép, par exemple, tombe avec quatre objets : `{g, h, c, d} / {g, h}`, `g → c`, `h → d`). Seules les lignes redémontrées à la main sont au verdict ; elles y ont leurs témoins, contrôlés ici.

Non contrôlé ici : L14, L15, T49 (c), T52 (b) ; T58 (d), contrôlée en M3 (n9) ; les suites infinies, les choix successifs, un nombre quelconque de choses ; Fin, D18 et les bases ; MC_v en n8 ; l'inscription des prémisses et les refus.

### `check_m4.py` : résultats non datés, routes ajoutées, témoins (vérificateur)

```python
"""M4, first round: undated results, by enumeration and by written models.

Classes: A, three objects and two situations; B, two objects and three
situations; D, four objects and two situations, no cycle, every cause
exists; E, two objects and two situations. An object in no domain may be
a cause. Cycles are allowed in A, B and E: there, "no regress" is "no
cycle". Situation 0 is the real one. Checks on F use B and E, or E
alone, where "no cycle" is not a premise.
Words: K[s], the things that know something; C[s], pairs (x, y), x
chooses y; F[s], pairs (x, y), x produces y in view of something; P[s],
pairs (y, x), y is a part of x.

Usage: check_m4.py [--mutant CHECK NAME | --all-mutants | --explore]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    for n in range(len(items) + 1):
        for c in itertools.combinations(items, n):
            yield frozenset(c)


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return frozenset(reach)
        reach |= more


class Model:
    def __init__(self, n, doms, causes, words=None):
        self.n, self.doms, self.causes = n, doms, causes
        self.k = range(len(doms))
        self.inev = frozenset.intersection(*doms)
        self.some = frozenset.union(*doms)
        self.eff = [frozenset(x for _, x in c) for c in causes]
        self.reach = [CLOSED(c) for c in causes]
        self.nec = self.inev - frozenset.union(*self.eff)
        self.G = bool(self.nec)
        self.words = words or {}

    def with_words(self, words):
        other = object.__new__(Model)
        other.__dict__.update(self.__dict__)
        other.words = words
        return other

    def cont(self, s):
        return self.doms[s] - self.inev

    def show(self):
        parts = [f"{sorted(self.doms[s])} {sorted(self.causes[s])}" for s in self.k]
        return " / ".join(parts) + "".join(f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


CACHE = {}


def CLOSED(pairs):
    if pairs not in CACHE:
        CACHE[pairs] = closure(pairs)
    return CACHE[pairs]


def situations(n):
    out = []
    for dom in subsets(range(n)):
        pairs = [(y, x) for x in dom for y in range(n) if y != x]
        out += [(dom, c) for c in subsets(pairs)]
    return out


def models(name):
    n, k = {"A": (3, 2), "B": (2, 3), "D": (4, 2), "E": (2, 2)}[name]
    sits = situations(n)
    if name == "D":
        sits = [(d, c) for d, c in sits if all(y in d for y, _ in c) and not any(a == b for a, b in CLOSED(c))]
    for combo in itertools.product(sits, repeat=k):
        yield Model(n, [d for d, _ in combo], [c for _, c in combo])


def strict_orders(dom):
    pairs = [(a, b) for a in dom for b in dom if a != b]
    for c in subsets(pairs):
        if not any((b, a) in c for a, b in c) and all((a, d) in c for a, b in c for e, d in c if b == e):
            yield c


ORDERS, LIMITS = {}, {"other outcome": True}


def options(m, word, s):
    if word == "K":
        return subsets(m.doms[s])
    if word == "C":
        return subsets((x, y) for x, y in m.causes[s] if x in m.doms[s]
                       and (not LIMITS["other outcome"]
                            or any(x in m.doms[t] and (x, y) not in m.causes[t] for t in m.k)))
    if word == "F":
        return subsets((x, y) for x, y in m.reach[s] if x in m.doms[s])
    if m.doms[s] not in ORDERS:
        ORDERS[m.doms[s]] = list(strict_orders(m.doms[s]))
    return ORDERS[m.doms[s]]


def extensions(m, words):
    per = [[list(options(m, w, s)) for s in m.k] for w in words]
    for combo in itertools.product(*[itertools.product(*p) for p in per]):
        yield m.with_words(dict(zip(words, combo)))


H, WORDS = {}, {}


def hyp(name, words=""):
    def put(f):
        H[name], WORDS[name] = f, words
        return f
    return put


def plain(name, f, words=""):
    H[name], WORDS[name] = f, words


plain("G", lambda m: m.G)
plain("not G", lambda m: not m.G)
plain("E1", lambda m: bool(m.doms[0]))
plain("contingent", lambda m: bool(m.cont(0)))
plain("Pr_c", lambda m: all(m.cont(s) <= m.eff[s] for s in m.k))
plain("Pc", lambda m: all(y in m.doms[s] for s in m.k for y, _ in m.causes[s]))
plain("(b)", lambda m: not any(a == b for s in m.k for a, b in m.reach[s]))
plain("(b_L4)", lambda m: all(any(z not in m.eff[s] for z, y in m.reach[s] if y == x)
                              for s in m.k for x in m.inev & m.eff[s]))
plain("Pn_i", lambda m: all((y, x) in m.causes[t] for s in m.k for y, x in m.causes[s]
                            if x in m.inev and y in m.some for t in m.k))
plain("Nec", lambda m: m.some == m.inev)
plain("H2_d", lambda m: not m.G or all(any((g, c) in m.causes[s] for g in m.nec) for s in m.k for c in m.cont(s)))
plain("H2_s", lambda m: not m.G or all(any((g, c) in m.reach[s] for g in m.nec) for s in m.k for c in m.cont(s)))
plain("H2_u,d", lambda m: all((g, c) in m.causes[s] for s in m.k for c in m.cont(s) for g in m.nec))
plain("H2_u,s", lambda m: all((g, c) in m.reach[s] for s in m.k for c in m.cont(s) for g in m.nec))
plain("Uc", lambda m: all(sum(1 for _, y in m.causes[s] if y == x) <= 1 for s in m.k for x in m.doms[s]))
plain("Cnst", lambda m: all((g, x) in m.causes[t] for s in m.k for g, x in m.causes[s] if g in m.nec for t in m.k))
plain("Cnst_i", lambda m: all((g, x) in m.causes[t] for s in m.k for g, x in m.causes[s] if g in m.inev for t in m.k))
plain("Uniq", lambda m: len(m.nec) <= 1)
plain("Plur", lambda m: len(m.nec) >= 2)
plain("Fond", lambda m: all(any(all((g, c) in m.reach[s] for c in m.cont(s)) for g in m.nec) for s in m.k))
plain("inevitable variable cause", lambda m: any(varies(m, x) for x in m.inev))
plain("a contingent everywhere", lambda m: all(m.cont(s) for s in m.k))
plain("some situation without contingent", lambda m: any(not m.cont(s) for s in m.k))
plain("no contingent anywhere", lambda m: not any(m.cont(s) for s in m.k))


def joined(m, s, x, y):
    r = m.reach[s]
    return (x, y) in r or (y, x) in r or any((z, x) in r and (z, y) in r for z in range(m.n) if z not in (x, y))


plain("Conn", lambda m: all(joined(m, s, x, y) for s in m.k for x, y in itertools.combinations(m.doms[s], 2)))
plain("Sep", lambda m: any(not joined(m, 0, x, y) for x, y in itertools.combinations(m.cont(0), 2)))


def contact(m, s):
    links = closure({p for a, b in m.causes[s] for p in ((a, b), (b, a))})
    return all((x, y) in links for x, y in itertools.combinations(m.doms[s], 2))


plain("Contact in r", lambda m: contact(m, 0))
plain("Contact", lambda m: all(contact(m, s) for s in m.k))
plain("TP", lambda m: all((y, x) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")
plain("PdT", lambda m: all((x, y) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")
plain("Ptc", lambda m: not any((y, x) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")


def worlds(m, s):
    return [x for x in m.doms[s] if all((y, x) in m.words["P"][s] for y in m.doms[s] if y != x)]


def tops(m):
    return [g for g in m.nec if not any((g, h) in m.words["P"][0] for h in m.nec)]


plain("Mo", lambda m: bool(worlds(m, 0)), "P")
plain("Mct", lambda m: all(x not in m.inev for x in worlds(m, 0)), "P")
plain("Reg", lambda m: not m.G or any(all((h, t) in m.words["P"][0] for h in m.nec if h != t) for t in m.nec), "P")
plain("Uniq_max", lambda m: len(tops(m)) <= 1, "P")
plain("one world-thing at most", lambda m: all(len(worlds(m, s)) <= 1 for s in m.k), "P")
plain("one thing with a part at most", lambda m: all(len({x for _, x in m.words["P"][s]}) <= 1 for s in m.k), "P")
plain("causes of the world-thing are parts",
      lambda m: all((y, x) in m.words["P"][s] for s in m.k for x in worlds(m, s) for y, z in m.causes[s] if z == x), "P")
plain("nothing composite is necessary", lambda m: not any(x in m.nec for s in m.k for _, x in m.words["P"][s]), "P")
plain("a necessary part of a necessary being",
      lambda m: any(y in m.nec and x in m.nec for s in m.k for y, x in m.words["P"][s]), "P")
plain("world-thing of r necessary", lambda m: any(x in m.nec for x in worlds(m, 0)), "P")
plain("Sav", lambda m: bool(m.words["K"][0]), "K")
plain("Tr_K", lambda m: all(y in m.words["K"][s] for s in m.k for y, x in m.causes[s] if x in m.words["K"][s]), "K")
plain("Kdep", lambda m: all(m.words["K"][s] <= m.eff[s] for s in m.k), "K")
plain("ChV", lambda m: all((g, y) in m.words["C"][s] for s in m.k for g, y in m.causes[s] if g in m.nec
                           and any((g, y) not in m.causes[t] for t in m.k)), "C")
plain("H3_C by nature", lambda m: all(any(x == g for x, _ in m.words["C"][s]) for g in m.nec for s in m.k), "C")


def aims(m, s):
    return {x for x, _ in m.words["F"][s]}


plain("Prov", lambda m: all(any(y == c for _, y in m.words["F"][s]) for s in m.k for c in m.cont(s)), "F")
plain("Has", lambda m: not any(m.words["F"]), "F")
plain("Has_c", lambda m: not any(x in m.nec and y in m.cont(s) for s in m.k for x, y in m.words["F"][s]), "F")
plain("Tr_F", lambda m: all(y in aims(m, s) for s in m.k for y, x in m.causes[s] if x in aims(m, s)), "F")


def varies(m, x):
    return any(x in m.doms[s] and x in m.doms[t] and a == x and (a, y) not in m.causes[t]
               for s in m.k for a, y in m.causes[s] for t in m.k)


PERS = {"V": (varies, ""),
        "C": (lambda m, x: any(a == x for c in m.words["C"] for a, _ in c), "C"),
        "K": (lambda m, x: any(x in k for k in m.words["K"]), "K"),
        "F": (lambda m, x: any(a == x for f in m.words["F"] for a, _ in f), "F")}
PERS["KV"] = (lambda m, x: PERS["K"][0](m, x) and (PERS["C"][0](m, x) or PERS["F"][0](m, x)), "KCF")
for L, (p, w) in PERS.items():
    plain(f"H3_{L}", lambda m, p=p: all(p(m, x) for x in m.nec), w)
    plain(f"non-H3_{L}", lambda m, p=p: not any(p(m, x) for x in m.nec), w)
    plain(f"GP_{L}", lambda m, p=p: any(p(m, x) for x in m.nec), w)
    plain(f"GI_{L}", lambda m, p=p: m.G and not any(p(m, x) for x in m.nec), w)
plain("C gives V", lambda m: all(PERS["V"][0](m, x) for x in range(m.n) if PERS["C"][0](m, x)), "C")

CHECKS, MUTANTS = {}, {}


def run_implication(classes, premises, conclusion, first=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS[p] for p in premises + [conclusion]))))
    core = [H[p] for p in premises if not WORDS[p]]
    late = [H[p] for p in premises if WORDS[p]]
    goal = H[conclusion]
    for c in classes:
        for m in models(c):
            if not all(f(m) for f in core):
                continue
            for e in (extensions(m, words) if words else [m]):
                if all(f(e) for f in late):
                    count += 1
                    if not goal(e):
                        bad, example = bad + 1, example or e.show()
                        if first:
                            return count, bad, example
    return count, bad, example


def implication(name, classes, premises, conclusion, superfluous=()):
    CHECKS[name] = lambda: run_implication(classes, premises, conclusion)
    MUTANTS[name] = {p: (lambda p=p: run_implication(classes, [q for q in premises if q != p], conclusion, True))
                     for p in premises if p not in superfluous}


FIN = ["Pr_c", "Pc", "(b)", "Pn_i"]
implication("L16 (a), T53 (b): GP_K", "AB", ["Sav", "Tr_K"] + FIN, "GP_K")
implication("L16 (b), T54 (a): GI_K", "AB", ["G", "Kdep"], "GI_K")


def without_other_outcome():
    LIMITS["other outcome"] = False
    return run_implication("AB", ["G"], "C gives V", True)


implication("T47: C gives V", "AB", ["G"], "C gives V", ("G",))
MUTANTS["T47: C gives V"] = {"D29, limit 2": without_other_outcome}
implication("T49 (a): Uniq", "AB", ["Conn"], "Uniq")
implication("T49 (b), H2_u direct: Uniq", "AB", ["H2_u,d", "Uc", "contingent"], "Uniq")
implication("T49 (b), H2_u by a chain: Uniq", "AB", ["H2_u,s", "Uc", "contingent"], "Uniq")
implication("T49 (d): Uniq", "A", ["Mo", "PdT"], "Uniq")
implication("T49 (e): H2_u, without G", "AB", ["H2_s", "Uniq"], "H2_u,s")
implication("T49 (e): Fond", "ABD", ["G", "H2_s", "Uniq"], "Fond")
implication("T50 (a): Plur, four things", "D", ["Sep", "Pr_c", "Pn_i"], "Plur")
implication("T50 (b): nothing composite is necessary", "A", ["TP"], "nothing composite is necessary")
implication("T50 (c): Plur", "A", ["a necessary part of a necessary being"], "Plur")
implication("T50 (d): Uniq_max", "A", ["Reg"], "Uniq_max")
implication("T50 (d): Reg and TP give Uniq", "A", ["Reg", "TP"], "Uniq")
implication("T51 (a): GP_V", "AB", ["G", "H2_d", "contingent"], "GP_V")
implication("T51 (b), first: an inevitable varies", "AB", ["G", "H2_s", "contingent"], "inevitable variable cause")
implication("T51 (b), second: an inevitable varies", "AB", ["Pr_c", "Pc", "(b)", "contingent"], "inevitable variable cause")
implication("T51 (c): not G", "AB", ["Cnst", "H2_d", "contingent"], "not G")
implication("T51 (d): not G", "AB", ["Cnst_i", "H2_s", "contingent"], "not G")
implication("against T52: G, Nec, Pn_i give GI_V", "AB", ["G", "Nec", "Pn_i"], "GI_V")
implication("against T52: G, Nec, Pn_i give GI_C", "AB", ["G", "Nec", "Pn_i"], "GI_C")
implication("T53 (a): GP_C", "AB", ["G", "H2_d", "contingent", "ChV"], "GP_C")
implication("T53 (c): Prov gives Pr_c", "E", ["Prov"], "Pr_c")
implication("T53 (c): GP_F", "AB", ["Prov", "contingent", "Tr_F", "Pc", "(b)", "Pn_i"], "GP_F")
implication("T53 (c) towards G: Tr_F is superfluous", "AB", ["Prov", "contingent", "Pc", "(b)", "Pn_i"], "G")
implication("T53 (c) towards G: E1 is enough", "AB", ["Prov", "E1", "Pc", "(b)", "Pn_i"], "G")
implication("T54 (c): GI_V", "AB", ["G", "Cnst"], "GI_V")
implication("T54 (c): GI_C", "AB", ["G", "Cnst"], "GI_C")
implication("T54 (d): GI_F", "BE", ["G", "Has"], "GI_F")
implication("T55 (b): not G", "AB", ["H3_K", "Kdep"], "not G")
implication("T55 (d): not G", "BE", ["H3_F", "Has"], "not G")
for L in "VCKF":
    implication(f"T55 (e), {L}: not G", "E" if L == "F" else "AB", [f"H3_{L}", f"non-H3_{L}"], "not G")
implication("T56: a contingent everywhere", "AB", ["G", "H3_C by nature", "Pn_i"], "a contingent everywhere")
implication("T57 (a): one world-thing at most", "A", [], "one world-thing at most")
MUTANTS["T57 (a): one world-thing at most"] = {
    "one part is enough": lambda: run_implication("A", [], "one thing with a part at most", True)}
implication("T57 (b): causes are parts", "A", ["Pc"], "causes of the world-thing are parts")
implication("T57 (d): the world-thing is necessary", "A", ["Mo", "Ptc", "Pr_c", "Pc", "Pn_i"], "world-thing of r necessary")
implication("T57 (e): not G", "A", ["Mo", "PdT", "Mct"], "not G")
implication("new: Cnst_i gives G", "AB", ["Cnst_i", "E1", "Pr_c", "Pc", "(b)"], "G")
implication("new: Cnst gives non-H3_V", "AB", ["Cnst"], "non-H3_V")
implication("new: non-H3_V gives Cnst", "AB", ["non-H3_V"], "Cnst")
implication("new: Conn gives H2_u", "AB", ["Conn"], "H2_u,s")
implication("new: Conn, Cnst_i give not G", "AB", ["Conn", "Cnst_i", "contingent"], "not G")
implication("new: H2_s, Mo, Ptc, Mct give not G", "A", ["H2_s", "Mo", "Ptc", "Mct"], "not G")
implication("new: Cnst, Mo, TP, Mct give not G", "A", ["Cnst", "Mo", "TP", "Mct"], "not G")
implication("new: Cnst, Mo, PdT give not G", "A", ["Cnst", "Mo", "PdT", "contingent"], "not G")
implication("new: Sep, H2_u give not G", "D", ["Sep", "H2_u,s"], "not G")
implication("new: G, Conn, Sav, Tr_K give GP_K", "AB", ["G", "Conn", "Sav", "Tr_K"], "GP_K")
implication("new: H3_V, Cnst give not G", "AB", ["H3_V", "Cnst"], "not G")
implication("new: H3_C, Cnst give not G", "AB", ["H3_C", "Cnst"], "not G")


def not_g_vacuous(keep=lambda m: not m.G):
    count = bad = 0
    for m in models("A"):
        if keep(m):
            for L in "VCKF":
                for e in itertools.islice(extensions(m, PERS[L][1]), 40):
                    count += 1
                    bad += not (H[f"H3_{L}"](e) and H[f"non-H3_{L}"](e) and not H[f"GP_{L}"](e) and not H[f"GI_{L}"](e))
    return count, bad, ""


CHECKS["T46 (a), (b): both hold without G"] = not_g_vacuous
MUTANTS["T46 (a), (b): both hold without G"] = {"with G instead": lambda: not_g_vacuous(lambda m: m.G)}


def with_g_not_vacuous(keep=lambda m: m.G):
    count = bad = 0
    for m in models("A"):
        if keep(m):
            for L in "VCKF":
                count += 1
                e = next(extensions(m, PERS[L][1]))
                bad += H[f"H3_{L}"](e) and H[f"non-H3_{L}"](e)
    return count, bad, ""


CHECKS["T46 (c): never both with G"] = with_g_not_vacuous
MUTANTS["T46 (c): never both with G"] = {"without G instead": lambda: with_g_not_vacuous(lambda m: not m.G)}


def incompatible(premises):
    def run():
        words = "".join(sorted(set("".join(WORDS[p] for p in premises))))
        count = bad = 0
        example = ""
        for c in "AB":
            for m in models(c):
                for e in extensions(m, words):
                    count += 1
                    if all(H[p](e) for p in premises):
                        bad, example = bad + 1, example or e.show()
        return count, bad, example
    return run


INC = ["Sav", "Tr_K", "Kdep", "(b)"]
CHECKS["T55 (a): no model"] = incompatible(INC)
MUTANTS["T55 (a): no model"] = {p: incompatible([q for q in INC if q != p]) for p in INC}


def read(text):
    fields = [f.strip() for f in text.split(";")]
    names, doms = [], [frozenset(d.split()) for d in fields[0].split("/")]
    k = len(doms)
    raw = {}
    for f in fields[1:]:
        tag, body = f.split(":", 1)
        raw[tag.strip()] = [tuple(tuple(p.split(">")) for p in b.split()) for b in (body.split("/") + [""] * k)[:k]]
    for d in doms:
        names += sorted(d)
    for e in raw.values():
        for b in e:
            for p in b:
                names += p
    names = list(dict.fromkeys(names))
    num = {a: i for i, a in enumerate(names)}
    code = lambda e: tuple(frozenset(tuple(num[a] for a in p) for p in b) for b in e)
    empty = [()] * k
    m = Model(len(names), [frozenset(num[a] for a in d) for d in doms], list(code(raw.get("cause", empty))))
    words = {w: code(raw.get(w, empty)) for w in "CFP"}
    words["K"] = tuple(frozenset(p[0] for p in b) for b in code(raw.get("K", empty)))
    for s in m.k:
        for w in "CF":
            assert words[w][s] <= frozenset().union(*options(m, w, s)), text
        order = words["P"][s]
        assert words["K"][s] <= m.doms[s] and all(y in m.doms[s] and x in m.doms[s] for y, x in order), text
        assert CLOSED(order) == order and all(y != x for y, x in order), text
    return m.with_words(words)


def value(m, wanted):
    return not H[wanted[1:]](m) if wanted[0] == "~" else H[wanted](m)


def written(name, rows):
    def run(spoil=None):
        bad = []
        for i, (text, wanted) in enumerate(rows):
            m = read(text)
            wanted = wanted.split(", ")
            if spoil == i:
                last = wanted[-1]
                wanted = wanted[:-1] + [last[1:] if last[0] == "~" else "~" + last]
            bad += [(text, w) for w in wanted if not value(m, w)]
        return len(rows), len(bad), str(bad[:2]) if bad else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"line {i}": (lambda i=i: run(i)) for i in range(len(rows))}


N = "g c / g ; cause: g>c"
SEVEN = "E1, Pr_c, Pc, (b), Pn_i"
written("models of the note", [
    ("a", "G, ~contingent"), ("a /", "contingent, ~G"),
    (N, SEVEN + ", contingent, H2_d, H2_s, H2_u,d, H2_u,s, Uniq, G")])
written("T47, separations", [
    (N, "GP_V, ~GP_C, ~GP_K, ~GP_F"), (N + " ; C: g>c", "GP_C, GP_V, ~GP_K, ~GP_F"),
    ("a ; K: a", "GP_K, ~GP_V, ~GP_C, ~GP_F"),
    ("g w / g w ; cause: g>w / g>w ; F: g>w", "GP_F, ~GP_V, ~GP_C, ~GP_K")])
BASE = "G, contingent, " + SEVEN + ", H2_d, "
written("T48, as written", [
    (N, BASE + "Contact, Uniq"),
    ("g h c / g h ; cause: g>c", BASE + "~H2_u,s, Plur"),
    ("g h c / g h ; cause: g>c h>c", BASE + "H2_u,d, Contact in r, Plur")])
written("T48, contact fails in the second situation", [
    ("g h c / g h ; cause: g>c h>c", BASE + "H2_u,d, Plur, ~Contact"),
    ("g h c / g h d ; cause: g>c h>c / g>d h>d", BASE + "H2_u,d, Plur, Contact")])
written("T49, common models and witnesses", [
    (N, "Conn, H2_u,d, Uc, contingent, Uniq"), ("m a / m ; cause: m>a ; P: a>m", "Mo, PdT, Uniq, G"),
    ("g h c / g h ; cause: g>c h>c", "~Conn, ~Uniq"), ("g h / g h", "~contingent, H2_u,d, Uc, ~Uniq"),
    ("g h c / g h ; cause: g>c", "Uc, contingent, ~H2_u,d, ~H2_u,s, ~Uniq"),
    ("g h c / g h ; cause: g>c h>c", "H2_u,d, contingent, ~Uc, ~Uniq"),
    ("g h / g h", "PdT, ~Mo, ~Uniq"), ("m g / m g ; P: g>m / g>m", "Mo, ~PdT, ~Uniq"),
    ("g h c / g h ; cause: g>c", "G, H2_s, ~Uniq, ~H2_u,s"),
    ("g h c d / g h ; cause: g>c h>d", "G, H2_s, ~Uniq, ~Fond"),
    ("g c / g", "G, Uniq, ~H2_s, ~H2_u,s, ~Fond"), ("a /", "H2_s, Uniq, ~G, ~Fond")])
P50 = "Pc, (b), Pn_i, "
written("T50 (a), common model and witnesses", [
    ("g h c d / g h ; cause: g>c h>d", "Sep, Pr_c, " + P50 + "Plur"),
    ("g c d / g ; cause: g>c g>d", "Pr_c, " + P50 + "~Sep, ~Plur"),
    ("c d /", "Sep, " + P50 + "~Pr_c, ~Plur"),
    ("c d / ; cause: u>c v>d", "Sep, Pr_c, (b), Pn_i, ~Pc, ~Plur"),
    ("z u c y v d / z u y v ; cause: z>u u>c y>v v>d / u>z v>y", "Sep, Pr_c, Pc, (b), ~Pn_i, ~Plur")])
written("T50 (d) and the route Reg, TP", [
    ("g m / g m ; P: g>m / g>m", "Reg, ~TP, Uniq_max, ~Uniq"),
    ("g h / g h", "TP, ~Reg, ~Uniq"), (N, "Reg, TP, G, Uniq")])
written("T51, models and witnesses", [
    ("g w c / g w ; cause: g>w w>c / g>w", "G, H2_s, contingent, ~H2_d, inevitable variable cause, Cnst, ~GP_V"),
    ("a /", "Cnst, Cnst_i, H2_d, H2_s, contingent, ~G"), (N, "H2_d, contingent, ~Cnst, ~Cnst_i, G"),
    ("g v / g", "Cnst, Cnst_i, contingent, ~H2_d, ~H2_s, G"), ("a", "Cnst, Cnst_i, H2_d, ~contingent, G")])
SMALL = BASE + "Uniq, H2_u,d, "
written("T52 (a), (d)", [
    (N, SMALL + "GI_C, GI_K, GI_F, GI_KV"),
    (N + " ; C: g>c ; K: g ; F: g>c", SMALL + "GP_C, GP_K, GP_F, GP_KV"),
    (N, "contingent, " + SEVEN + ", GP_V"),
    ("g w c / g w ; cause: g>w w>c / g>w", "contingent, " + SEVEN + ", GI_V")])
written("against T52: witnesses of G, Nec, Pn_i", [
    ("a", "G, Nec, Pn_i, GI_V, GI_C"), ("a b ; cause: a>b b>a", "Nec, Pn_i, ~G, ~GI_C"),
    (N + " ; C: g>c", "G, Pn_i, ~Nec, ~GI_C"),
    ("g w u / g w u ; cause: g>w / g>u ; C: g>w / g>u", "G, Nec, ~Pn_i, ~GI_C")])
written("T53 (a)", [
    (N + " ; C: g>c", "G, H2_d, contingent, ChV, GP_C"), ("a /", "H2_d, contingent, ChV, ~G, ~GP_C"),
    ("g v / g", "G, contingent, ChV, ~H2_d, ~GP_C"), ("a", "G, H2_d, ChV, ~contingent, ~GP_C"),
    (N, "G, H2_d, contingent, ~ChV, ~GP_C")])
written("T53 (b)", [
    (N + " ; K: g c", "Sav, Tr_K, " + SEVEN + ", GP_K"), (N, "Tr_K, " + SEVEN + ", ~Sav, ~GP_K"),
    (N + " ; K: c", "Sav, " + SEVEN + ", ~Tr_K, ~GP_K"), ("c / ; K: c", "Sav, Tr_K, Pc, (b), Pn_i, ~Pr_c, ~GP_K"),
    ("z / z ; cause: / y>z ; K: z", "Sav, Tr_K, Pr_c, (b), Pn_i, ~Pc, ~GP_K"),
    ("z u / z u ; cause: z>u / u>z ; K: z u / z u", "Sav, Tr_K, Pr_c, Pc, (b), ~Pn_i, ~GP_K")])
P53 = "contingent, Tr_F, "
written("T53 (c)", [
    (N + " ; F: g>c", "Prov, " + P53 + SEVEN + ", GP_F"), (N, P53 + SEVEN + ", ~Prov, ~GP_F"),
    ("a", "Prov, Tr_F, " + SEVEN + ", ~contingent, ~GP_F"),
    ("g w c / g w ; cause: g>w w>c / g>w ; F: w>c", "Prov, contingent, " + SEVEN + ", ~Tr_F, ~GP_F"),
    ("z c / z ; cause: z>c / y>z ; F: z>c", "Prov, " + P53 + "(b), Pn_i, ~Pc, ~GP_F"),
    ("z u c / z u ; cause: z>u u>c / u>z ; F: z>c u>c", "Prov, " + P53 + "Pc, (b), ~Pn_i, ~GP_F")])
written("T54 (a), (c), (d)", [
    (N + " ; K: c", "G, Kdep, GI_K, GI_KV"), ("a /", "Kdep, Cnst, Has, ~G"), ("a ; K: a", "G, ~Kdep, ~GI_K"),
    ("a", "G, Cnst, GI_V, GI_C"), (N + " ; C: g>c", "G, ~Cnst, ~GI_V, ~GI_C"),
    (N, "G, Has, GI_F"), (N + " ; F: g>c", "G, ~Has, ~GI_F")])
written("T55 (b), (d), (e)", [
    ("a /", "H3_K, Kdep, H3_F, Has, H3_V, non-H3_V, H3_C, non-H3_C, H3_KV, non-H3_KV, ~G"),
    (N, "Kdep, Has, ~H3_K, ~H3_F, G"), ("a ; K: a", "H3_K, ~Kdep, G"), (N + " ; F: g>c", "H3_F, ~Has, G"),
    (N, "non-H3_C, non-H3_K, non-H3_F, non-H3_KV, ~H3_C, ~H3_K, ~H3_F, ~H3_KV, G"),
    (N + " ; C: g>c ; K: g ; F: g>c", "H3_C, H3_K, H3_F, H3_KV, ~non-H3_C, ~non-H3_K, ~non-H3_F, ~non-H3_KV, G")])
written("T55 (e) and T59, reading V: the bare model does not do", [
    (N, "G, ~non-H3_V"), ("a", "G, ~H3_V, non-H3_V")])
written("T55 (a), a witness for each premise", [
    (N, "Tr_K, Kdep, (b), ~Sav"), (N + " ; K: c", "Sav, Kdep, (b), ~Tr_K"), ("a ; K: a", "Sav, Tr_K, (b), ~Kdep"),
    ("a b / ; cause: a>b b>a ; K: a b", "Sav, Tr_K, Kdep, ~(b)")])
written("T56", [
    ("g c / g d ; cause: g>c / g>d ; C: g>c / g>d", "G, H3_C by nature, Pn_i, a contingent everywhere"),
    ("a /", "H3_C by nature, Pn_i, ~G, ~a contingent everywhere"),
    (N + " ; C: g>c", "G, Pn_i, ~H3_C by nature, H3_C, ~a contingent everywhere"),
    ("g w u / g w u ; cause: g>w / g>u ; C: g>w / g>u", "G, H3_C by nature, ~Pn_i, ~a contingent everywhere"),
    ("g c e / g d ; cause: g>c g>e / g>d ; C: g>c / g>d", "G, H3_C by nature, Pn_i, ~ChV")])
written("T57 (d), (e)", [
    ("a", "Mo, Ptc, Pr_c, Pc, Pn_i, G"), ("a /", "Mo, Ptc, Pc, Pn_i, ~Pr_c, ~G"),
    ("x / ; cause: u>x", "Mo, Ptc, Pr_c, Pn_i, ~Pc, ~G"),
    ("z u / z u ; cause: z>u / u>z ; P: u>z / z>u", "Mo, Ptc, Pr_c, Pc, ~Pn_i, ~G"),
    ("m a / ; cause: m>a ; P: a>m", "Mo, PdT, Mct, ~G"), ("g v / g", "PdT, Mct, ~Mo, G"),
    ("g m / g ; P: g>m", "Mo, Mct, ~PdT, G"), ("a", "Mo, PdT, ~Mct, G")])
written("T57 (c), four invalid inferences", [
    ("m c / m ; cause: m>c ; P: c>m", "Mo, world-thing of r necessary, contingent"),
    ("g m / g ; cause: g>m ; P: g>m", "Mo, Mct, G, contingent")])
written("sentences outside the results", [
    ("g w c / g w ; cause: g>w w>c / g>w ; F: w>c", "Prov, (b), Pc, H2_s, GI_F"),
    ("g w / g w ; cause: g>w / g>w ; F: g>w", "Has_c, G, ~GI_F"),
    ("/ ", "Prov, Pc, (b), Pn_i, ~G")])
written("new: Cnst_i towards G, witnesses", [
    ("a", "Cnst_i, E1, Pr_c, Pc, (b), G"), ("z u / z u ; cause: z>u / u>z", "E1, Pr_c, Pc, (b), ~Cnst_i, ~G"),
    ("/ ", "Cnst_i, Pr_c, Pc, (b), ~E1, ~G"), ("a /", "Cnst_i, E1, Pc, (b), ~Pr_c, ~G"),
    ("z / z ; cause: / y>z", "Cnst_i, E1, Pr_c, (b), ~Pc, ~G"),
    ("a b / ; cause: a>b b>a", "Cnst_i, E1, Pr_c, Pc, ~(b), ~G")])
PART = "g m / g ; P: g>m"
written("new routes towards not G, models and witnesses", [
    ("a /", "Conn, Cnst_i, Cnst, contingent, H2_s, Mo, Ptc, TP, PdT, Mct, ~G"),
    ("a", "Conn, Cnst_i, Cnst, H2_s, Mo, Ptc, TP, PdT, ~contingent, ~Mct, G"),
    ("g v / g", "Cnst_i, Cnst, contingent, TP, PdT, Mct, ~Conn, ~Mo, G"), (N, "Conn, contingent, ~Cnst_i, G"),
    (PART, "Mo, Ptc, Mct, Cnst, ~H2_s, ~TP, G"), (PART + " ; cause: g>m", "H2_s, Mo, Mct, TP, ~Ptc, ~Cnst, G"),
    (N, "H2_s, Ptc, Mct, ~Mo, G"), ("m a / m ; P: a>m", "Cnst, Mo, contingent, ~PdT, G"),
    ("m a / m ; P: a>m ; cause: m>a", "Mo, PdT, contingent, ~Cnst, G"),
    ("c d /", "Sep, H2_u,s, H2_u,d, ~G"), (N, "H2_u,s, ~Sep, G"), ("g c d / g", "Sep, ~H2_u,s, G")])
written("new: G, Conn, Sav, Tr_K, witnesses", [
    (N + " ; K: g c", "G, Conn, Sav, Tr_K, GP_K"), ("a / ; K: a", "Conn, Sav, Tr_K, ~G, ~GP_K"),
    ("g v / g ; K: v", "G, Sav, Tr_K, ~Conn, ~GP_K"), (N, "G, Conn, Tr_K, ~Sav, ~GP_K"),
    (N + " ; K: c", "G, Conn, Sav, ~Tr_K, ~GP_K")])
written("each reading: with G, held and not held", [
    (N, "GP_V, H3_V"), ("a", "GI_V, non-H3_V"),
    ("g h ; K: g", "GP_K, ~H3_K, ~non-H3_K"),
    ("g h c / g h ; cause: g>c", "GP_V, ~H3_V, ~non-H3_V")])


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def explore():
    core = ["E1", "contingent", "Pr_c", "Pc", "(b)", "Pn_i", "H2_d", "H2_s", "Conn", "Uc", "Cnst", "Cnst_i", "Sep"]
    families = {"core": ([], ""), "part": (["TP", "PdT", "Ptc", "Mo", "Mct", "Reg"], "P"),
                "know": (["Sav", "Tr_K", "Kdep", "H3_K", "non-H3_K"], "K"), "choose": (["ChV", "H3_C", "non-H3_C"], "C")}
    for family, (extra, word) in families.items():
        names = core + extra
        masks = {True: set(), False: set()}
        for c in "AB":
            for m in models(c):
                low = sum(1 << i for i, p in enumerate(core) if H[p](m))
                for e in (extensions(m, word) if word else [m]):
                    masks[m.G].add(low | sum(1 << i + len(core) for i, p in enumerate(extra) if H[p](e)))
        for goal in (True, False):
            other = masks[not goal]
            top = [a for a in other if not any(a != b and a & b == a for b in other)]
            routes = []
            for size in range(1, 7):
                for combo in itertools.combinations(range(len(names)), size):
                    bits = sum(1 << i for i in combo)
                    if any(bits & r == r for r in routes) or any(bits & t == bits for t in top):
                        continue
                    routes.append(bits)
                    if any(bits & g == bits for g in masks[goal]) and (not extra or bits >> len(core)):
                        print(family, "G" if goal else "not G", ":", ", ".join(names[i] for i in combo))


def main(argv):
    if argv[:1] == ["--explore"]:
        explore()
        return 0
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

```text
ok   L16 (a), T53 (b): GP_K | count 1670 | failures 0
ok   L16 (b), T54 (a): GI_K | count 12224 | failures 0
ok   T47: C gives V | count 7080 | failures 0
ok   T49 (a): Uniq | count 11121 | failures 0
ok   T49 (b), H2_u direct: Uniq | count 2136 | failures 0
ok   T49 (b), H2_u by a chain: Uniq | count 2160 | failures 0
ok   T49 (d): Uniq | count 79404 | failures 0
ok   T49 (e): H2_u, without G | count 15848 | failures 0
ok   T49 (e): Fond | count 175156 | failures 0
ok   T50 (a): Plur, four things | count 12 | failures 0
ok   T50 (b): nothing composite is necessary | count 259081 | failures 0
ok   T50 (c): Plur | count 15624 | failures 0
ok   T50 (d): Uniq_max | count 1878465 | failures 0
ok   T50 (d): Reg and TP give Uniq | count 258783 | failures 0
ok   T51 (a): GP_V | count 243 | failures 0
ok   T51 (b), first: an inevitable varies | count 303 | failures 0
ok   T51 (b), second: an inevitable varies | count 150 | failures 0
ok   T51 (c): not G | count 6244 | failures 0
ok   T51 (d): not G | count 1793 | failures 0
ok   against T52: G, Nec, Pn_i give GI_V | count 90 | failures 0
ok   against T52: G, Nec, Pn_i give GI_C | count 90 | failures 0
ok   T53 (a): GP_C | count 333 | failures 0
ok   T53 (c): Prov gives Pr_c | count 572 | failures 0
ok   T53 (c): GP_F | count 216 | failures 0
ok   T53 (c) towards G: Tr_F is superfluous | count 240 | failures 0
ok   T53 (c) towards G: E1 is enough | count 1412 | failures 0
ok   T54 (c): GI_V | count 468 | failures 0
ok   T54 (c): GI_C | count 768 | failures 0
ok   T54 (d): GI_F | count 70 | failures 0
ok   T55 (b): not G | count 254016 | failures 0
ok   T55 (d): not G | count 740 | failures 0
ok   T55 (e), V: not G | count 14500 | failures 0
ok   T55 (e), C: not G | count 83046 | failures 0
ok   T55 (e), K: not G | count 470222 | failures 0
ok   T55 (e), F: not G | count 645 | failures 0
ok   T56: a contingent everywhere | count 24 | failures 0
ok   T57 (a): one world-thing at most | count 1885129 | failures 0
ok   T57 (b): causes are parts | count 1577536 | failures 0
ok   T57 (d): the world-thing is necessary | count 1881 | failures 0
ok   T57 (e): not G | count 6396 | failures 0
ok   new: Cnst_i gives G | count 42 | failures 0
ok   new: Cnst gives non-H3_V | count 14968 | failures 0
ok   new: non-H3_V gives Cnst | count 14968 | failures 0
ok   new: Conn gives H2_u | count 11121 | failures 0
ok   new: Conn, Cnst_i give not G | count 1216 | failures 0
ok   new: H2_s, Mo, Ptc, Mct give not G | count 5631 | failures 0
ok   new: Cnst, Mo, TP, Mct give not G | count 6063 | failures 0
ok   new: Cnst, Mo, PdT give not G | count 14256 | failures 0
ok   new: Sep, H2_u give not G | count 1841 | failures 0
ok   new: G, Conn, Sav, Tr_K give GP_K | count 3804 | failures 0
ok   new: H3_V, Cnst give not G | count 14500 | failures 0
ok   new: H3_C, Cnst give not G | count 83046 | failures 0
ok   T46 (a), (b): both hold without G | count 855754 | failures 0
ok   T46 (c): never both with G | count 7204 | failures 0
ok   T55 (a): no model | count 547066 | failures 0
ok   models of the note | count 3 | failures 0
ok   T47, separations | count 4 | failures 0
ok   T48, as written | count 3 | failures 0
ok   T48, contact fails in the second situation | count 2 | failures 0
ok   T49, common models and witnesses | count 12 | failures 0
ok   T50 (a), common model and witnesses | count 5 | failures 0
ok   T50 (d) and the route Reg, TP | count 3 | failures 0
ok   T51, models and witnesses | count 5 | failures 0
ok   T52 (a), (d) | count 4 | failures 0
ok   against T52: witnesses of G, Nec, Pn_i | count 4 | failures 0
ok   T53 (a) | count 5 | failures 0
ok   T53 (b) | count 6 | failures 0
ok   T53 (c) | count 6 | failures 0
ok   T54 (a), (c), (d) | count 7 | failures 0
ok   T55 (b), (d), (e) | count 6 | failures 0
ok   T55 (e) and T59, reading V: the bare model does not do | count 2 | failures 0
ok   T55 (a), a witness for each premise | count 4 | failures 0
ok   T56 | count 5 | failures 0
ok   T57 (d), (e) | count 8 | failures 0
ok   T57 (c), four invalid inferences | count 2 | failures 0
ok   sentences outside the results | count 3 | failures 0
ok   new: Cnst_i towards G, witnesses | count 6 | failures 0
ok   new routes towards not G, models and witnesses | count 12 | failures 0
ok   new: G, Conn, Sav, Tr_K, witnesses | count 5 | failures 0
ok   each reading: with G, held and not held | count 4 | failures 0
checks: 80 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [L16 (a), T53 (b): GP_K | Sav]
exit=1 fails [L16 (a), T53 (b): GP_K | Tr_K]
exit=1 fails [L16 (a), T53 (b): GP_K | Pr_c]
exit=1 fails [L16 (a), T53 (b): GP_K | Pc]
exit=1 fails [L16 (a), T53 (b): GP_K | (b)]
exit=1 fails [L16 (a), T53 (b): GP_K | Pn_i]
exit=1 fails [L16 (b), T54 (a): GI_K | G]
exit=1 fails [L16 (b), T54 (a): GI_K | Kdep]
exit=1 fails [T47: C gives V | D29, limit 2]
exit=1 fails [T49 (a): Uniq | Conn]
exit=1 fails [T49 (b), H2_u direct: Uniq | H2_u,d]
exit=1 fails [T49 (b), H2_u direct: Uniq | Uc]
exit=1 fails [T49 (b), H2_u direct: Uniq | contingent]
exit=1 fails [T49 (b), H2_u by a chain: Uniq | H2_u,s]
exit=1 fails [T49 (b), H2_u by a chain: Uniq | Uc]
exit=1 fails [T49 (b), H2_u by a chain: Uniq | contingent]
exit=1 fails [T49 (d): Uniq | Mo]
exit=1 fails [T49 (d): Uniq | PdT]
exit=1 fails [T49 (e): H2_u, without G | H2_s]
exit=1 fails [T49 (e): H2_u, without G | Uniq]
exit=1 fails [T49 (e): Fond | G]
exit=1 fails [T49 (e): Fond | H2_s]
exit=1 fails [T49 (e): Fond | Uniq]
exit=1 fails [T50 (a): Plur, four things | Sep]
exit=1 fails [T50 (a): Plur, four things | Pr_c]
exit=1 fails [T50 (a): Plur, four things | Pn_i]
exit=1 fails [T50 (b): nothing composite is necessary | TP]
exit=1 fails [T50 (c): Plur | a necessary part of a necessary being]
exit=1 fails [T50 (d): Uniq_max | Reg]
exit=1 fails [T50 (d): Reg and TP give Uniq | Reg]
exit=1 fails [T50 (d): Reg and TP give Uniq | TP]
exit=1 fails [T51 (a): GP_V | G]
exit=1 fails [T51 (a): GP_V | H2_d]
exit=1 fails [T51 (a): GP_V | contingent]
exit=1 fails [T51 (b), first: an inevitable varies | G]
exit=1 fails [T51 (b), first: an inevitable varies | H2_s]
exit=1 fails [T51 (b), first: an inevitable varies | contingent]
exit=1 fails [T51 (b), second: an inevitable varies | Pr_c]
exit=1 fails [T51 (b), second: an inevitable varies | Pc]
exit=1 fails [T51 (b), second: an inevitable varies | (b)]
exit=1 fails [T51 (b), second: an inevitable varies | contingent]
exit=1 fails [T51 (c): not G | Cnst]
exit=1 fails [T51 (c): not G | H2_d]
exit=1 fails [T51 (c): not G | contingent]
exit=1 fails [T51 (d): not G | Cnst_i]
exit=1 fails [T51 (d): not G | H2_s]
exit=1 fails [T51 (d): not G | contingent]
exit=1 fails [against T52: G, Nec, Pn_i give GI_V | G]
exit=1 fails [against T52: G, Nec, Pn_i give GI_V | Nec]
exit=1 fails [against T52: G, Nec, Pn_i give GI_V | Pn_i]
exit=1 fails [against T52: G, Nec, Pn_i give GI_C | G]
exit=1 fails [against T52: G, Nec, Pn_i give GI_C | Nec]
exit=1 fails [against T52: G, Nec, Pn_i give GI_C | Pn_i]
exit=1 fails [T53 (a): GP_C | G]
exit=1 fails [T53 (a): GP_C | H2_d]
exit=1 fails [T53 (a): GP_C | contingent]
exit=1 fails [T53 (a): GP_C | ChV]
exit=1 fails [T53 (c): Prov gives Pr_c | Prov]
exit=1 fails [T53 (c): GP_F | Prov]
exit=1 fails [T53 (c): GP_F | contingent]
exit=1 fails [T53 (c): GP_F | Tr_F]
exit=1 fails [T53 (c): GP_F | Pc]
exit=1 fails [T53 (c): GP_F | (b)]
exit=1 fails [T53 (c): GP_F | Pn_i]
exit=1 fails [T53 (c) towards G: Tr_F is superfluous | Prov]
exit=1 fails [T53 (c) towards G: Tr_F is superfluous | contingent]
exit=1 fails [T53 (c) towards G: Tr_F is superfluous | Pc]
exit=1 fails [T53 (c) towards G: Tr_F is superfluous | (b)]
exit=1 fails [T53 (c) towards G: Tr_F is superfluous | Pn_i]
exit=1 fails [T53 (c) towards G: E1 is enough | Prov]
exit=1 fails [T53 (c) towards G: E1 is enough | E1]
exit=1 fails [T53 (c) towards G: E1 is enough | Pc]
exit=1 fails [T53 (c) towards G: E1 is enough | (b)]
exit=1 fails [T53 (c) towards G: E1 is enough | Pn_i]
exit=1 fails [T54 (c): GI_V | G]
exit=1 fails [T54 (c): GI_V | Cnst]
exit=1 fails [T54 (c): GI_C | G]
exit=1 fails [T54 (c): GI_C | Cnst]
exit=1 fails [T54 (d): GI_F | G]
exit=1 fails [T54 (d): GI_F | Has]
exit=1 fails [T55 (b): not G | H3_K]
exit=1 fails [T55 (b): not G | Kdep]
exit=1 fails [T55 (d): not G | H3_F]
exit=1 fails [T55 (d): not G | Has]
exit=1 fails [T55 (e), V: not G | H3_V]
exit=1 fails [T55 (e), V: not G | non-H3_V]
exit=1 fails [T55 (e), C: not G | H3_C]
exit=1 fails [T55 (e), C: not G | non-H3_C]
exit=1 fails [T55 (e), K: not G | H3_K]
exit=1 fails [T55 (e), K: not G | non-H3_K]
exit=1 fails [T55 (e), F: not G | H3_F]
exit=1 fails [T55 (e), F: not G | non-H3_F]
exit=1 fails [T56: a contingent everywhere | G]
exit=1 fails [T56: a contingent everywhere | H3_C by nature]
exit=1 fails [T56: a contingent everywhere | Pn_i]
exit=1 fails [T57 (a): one world-thing at most | one part is enough]
exit=1 fails [T57 (b): causes are parts | Pc]
exit=1 fails [T57 (d): the world-thing is necessary | Mo]
exit=1 fails [T57 (d): the world-thing is necessary | Ptc]
exit=1 fails [T57 (d): the world-thing is necessary | Pr_c]
exit=1 fails [T57 (d): the world-thing is necessary | Pc]
exit=1 fails [T57 (d): the world-thing is necessary | Pn_i]
exit=1 fails [T57 (e): not G | Mo]
exit=1 fails [T57 (e): not G | PdT]
exit=1 fails [T57 (e): not G | Mct]
exit=1 fails [new: Cnst_i gives G | Cnst_i]
exit=1 fails [new: Cnst_i gives G | E1]
exit=1 fails [new: Cnst_i gives G | Pr_c]
exit=1 fails [new: Cnst_i gives G | Pc]
exit=1 fails [new: Cnst_i gives G | (b)]
exit=1 fails [new: Cnst gives non-H3_V | Cnst]
exit=1 fails [new: non-H3_V gives Cnst | non-H3_V]
exit=1 fails [new: Conn gives H2_u | Conn]
exit=1 fails [new: Conn, Cnst_i give not G | Conn]
exit=1 fails [new: Conn, Cnst_i give not G | Cnst_i]
exit=1 fails [new: Conn, Cnst_i give not G | contingent]
exit=1 fails [new: H2_s, Mo, Ptc, Mct give not G | H2_s]
exit=1 fails [new: H2_s, Mo, Ptc, Mct give not G | Mo]
exit=1 fails [new: H2_s, Mo, Ptc, Mct give not G | Ptc]
exit=1 fails [new: H2_s, Mo, Ptc, Mct give not G | Mct]
exit=1 fails [new: Cnst, Mo, TP, Mct give not G | Cnst]
exit=1 fails [new: Cnst, Mo, TP, Mct give not G | Mo]
exit=1 fails [new: Cnst, Mo, TP, Mct give not G | TP]
exit=1 fails [new: Cnst, Mo, TP, Mct give not G | Mct]
exit=1 fails [new: Cnst, Mo, PdT give not G | Cnst]
exit=1 fails [new: Cnst, Mo, PdT give not G | Mo]
exit=1 fails [new: Cnst, Mo, PdT give not G | PdT]
exit=1 fails [new: Cnst, Mo, PdT give not G | contingent]
exit=1 fails [new: Sep, H2_u give not G | Sep]
exit=1 fails [new: Sep, H2_u give not G | H2_u,s]
exit=1 fails [new: G, Conn, Sav, Tr_K give GP_K | G]
exit=1 fails [new: G, Conn, Sav, Tr_K give GP_K | Conn]
exit=1 fails [new: G, Conn, Sav, Tr_K give GP_K | Sav]
exit=1 fails [new: G, Conn, Sav, Tr_K give GP_K | Tr_K]
exit=1 fails [new: H3_V, Cnst give not G | H3_V]
exit=1 fails [new: H3_V, Cnst give not G | Cnst]
exit=1 fails [new: H3_C, Cnst give not G | H3_C]
exit=1 fails [new: H3_C, Cnst give not G | Cnst]
exit=1 fails [T46 (a), (b): both hold without G | with G instead]
exit=1 fails [T46 (c): never both with G | without G instead]
exit=1 fails [T55 (a): no model | Sav]
exit=1 fails [T55 (a): no model | Tr_K]
exit=1 fails [T55 (a): no model | Kdep]
exit=1 fails [T55 (a): no model | (b)]
exit=1 fails [models of the note | line 0]
exit=1 fails [models of the note | line 1]
exit=1 fails [models of the note | line 2]
exit=1 fails [T47, separations | line 0]
exit=1 fails [T47, separations | line 1]
exit=1 fails [T47, separations | line 2]
exit=1 fails [T47, separations | line 3]
exit=1 fails [T48, as written | line 0]
exit=1 fails [T48, as written | line 1]
exit=1 fails [T48, as written | line 2]
exit=1 fails [T48, contact fails in the second situation | line 0]
exit=1 fails [T48, contact fails in the second situation | line 1]
exit=1 fails [T49, common models and witnesses | line 0]
exit=1 fails [T49, common models and witnesses | line 1]
exit=1 fails [T49, common models and witnesses | line 2]
exit=1 fails [T49, common models and witnesses | line 3]
exit=1 fails [T49, common models and witnesses | line 4]
exit=1 fails [T49, common models and witnesses | line 5]
exit=1 fails [T49, common models and witnesses | line 6]
exit=1 fails [T49, common models and witnesses | line 7]
exit=1 fails [T49, common models and witnesses | line 8]
exit=1 fails [T49, common models and witnesses | line 9]
exit=1 fails [T49, common models and witnesses | line 10]
exit=1 fails [T49, common models and witnesses | line 11]
exit=1 fails [T50 (a), common model and witnesses | line 0]
exit=1 fails [T50 (a), common model and witnesses | line 1]
exit=1 fails [T50 (a), common model and witnesses | line 2]
exit=1 fails [T50 (a), common model and witnesses | line 3]
exit=1 fails [T50 (a), common model and witnesses | line 4]
exit=1 fails [T50 (d) and the route Reg, TP | line 0]
exit=1 fails [T50 (d) and the route Reg, TP | line 1]
exit=1 fails [T50 (d) and the route Reg, TP | line 2]
exit=1 fails [T51, models and witnesses | line 0]
exit=1 fails [T51, models and witnesses | line 1]
exit=1 fails [T51, models and witnesses | line 2]
exit=1 fails [T51, models and witnesses | line 3]
exit=1 fails [T51, models and witnesses | line 4]
exit=1 fails [T52 (a), (d) | line 0]
exit=1 fails [T52 (a), (d) | line 1]
exit=1 fails [T52 (a), (d) | line 2]
exit=1 fails [T52 (a), (d) | line 3]
exit=1 fails [against T52: witnesses of G, Nec, Pn_i | line 0]
exit=1 fails [against T52: witnesses of G, Nec, Pn_i | line 1]
exit=1 fails [against T52: witnesses of G, Nec, Pn_i | line 2]
exit=1 fails [against T52: witnesses of G, Nec, Pn_i | line 3]
exit=1 fails [T53 (a) | line 0]
exit=1 fails [T53 (a) | line 1]
exit=1 fails [T53 (a) | line 2]
exit=1 fails [T53 (a) | line 3]
exit=1 fails [T53 (a) | line 4]
exit=1 fails [T53 (b) | line 0]
exit=1 fails [T53 (b) | line 1]
exit=1 fails [T53 (b) | line 2]
exit=1 fails [T53 (b) | line 3]
exit=1 fails [T53 (b) | line 4]
exit=1 fails [T53 (b) | line 5]
exit=1 fails [T53 (c) | line 0]
exit=1 fails [T53 (c) | line 1]
exit=1 fails [T53 (c) | line 2]
exit=1 fails [T53 (c) | line 3]
exit=1 fails [T53 (c) | line 4]
exit=1 fails [T53 (c) | line 5]
exit=1 fails [T54 (a), (c), (d) | line 0]
exit=1 fails [T54 (a), (c), (d) | line 1]
exit=1 fails [T54 (a), (c), (d) | line 2]
exit=1 fails [T54 (a), (c), (d) | line 3]
exit=1 fails [T54 (a), (c), (d) | line 4]
exit=1 fails [T54 (a), (c), (d) | line 5]
exit=1 fails [T54 (a), (c), (d) | line 6]
exit=1 fails [T55 (b), (d), (e) | line 0]
exit=1 fails [T55 (b), (d), (e) | line 1]
exit=1 fails [T55 (b), (d), (e) | line 2]
exit=1 fails [T55 (b), (d), (e) | line 3]
exit=1 fails [T55 (b), (d), (e) | line 4]
exit=1 fails [T55 (b), (d), (e) | line 5]
exit=1 fails [T55 (e) and T59, reading V: the bare model does not do | line 0]
exit=1 fails [T55 (e) and T59, reading V: the bare model does not do | line 1]
exit=1 fails [T55 (a), a witness for each premise | line 0]
exit=1 fails [T55 (a), a witness for each premise | line 1]
exit=1 fails [T55 (a), a witness for each premise | line 2]
exit=1 fails [T55 (a), a witness for each premise | line 3]
exit=1 fails [T56 | line 0]
exit=1 fails [T56 | line 1]
exit=1 fails [T56 | line 2]
exit=1 fails [T56 | line 3]
exit=1 fails [T56 | line 4]
exit=1 fails [T57 (d), (e) | line 0]
exit=1 fails [T57 (d), (e) | line 1]
exit=1 fails [T57 (d), (e) | line 2]
exit=1 fails [T57 (d), (e) | line 3]
exit=1 fails [T57 (d), (e) | line 4]
exit=1 fails [T57 (d), (e) | line 5]
exit=1 fails [T57 (d), (e) | line 6]
exit=1 fails [T57 (d), (e) | line 7]
exit=1 fails [T57 (c), four invalid inferences | line 0]
exit=1 fails [T57 (c), four invalid inferences | line 1]
exit=1 fails [sentences outside the results | line 0]
exit=1 fails [sentences outside the results | line 1]
exit=1 fails [sentences outside the results | line 2]
exit=1 fails [new: Cnst_i towards G, witnesses | line 0]
exit=1 fails [new: Cnst_i towards G, witnesses | line 1]
exit=1 fails [new: Cnst_i towards G, witnesses | line 2]
exit=1 fails [new: Cnst_i towards G, witnesses | line 3]
exit=1 fails [new: Cnst_i towards G, witnesses | line 4]
exit=1 fails [new: Cnst_i towards G, witnesses | line 5]
exit=1 fails [new routes towards not G, models and witnesses | line 0]
exit=1 fails [new routes towards not G, models and witnesses | line 1]
exit=1 fails [new routes towards not G, models and witnesses | line 2]
exit=1 fails [new routes towards not G, models and witnesses | line 3]
exit=1 fails [new routes towards not G, models and witnesses | line 4]
exit=1 fails [new routes towards not G, models and witnesses | line 5]
exit=1 fails [new routes towards not G, models and witnesses | line 6]
exit=1 fails [new routes towards not G, models and witnesses | line 7]
exit=1 fails [new routes towards not G, models and witnesses | line 8]
exit=1 fails [new routes towards not G, models and witnesses | line 9]
exit=1 fails [new routes towards not G, models and witnesses | line 10]
exit=1 fails [new routes towards not G, models and witnesses | line 11]
exit=1 fails [new: G, Conn, Sav, Tr_K, witnesses | line 0]
exit=1 fails [new: G, Conn, Sav, Tr_K, witnesses | line 1]
exit=1 fails [new: G, Conn, Sav, Tr_K, witnesses | line 2]
exit=1 fails [new: G, Conn, Sav, Tr_K, witnesses | line 3]
exit=1 fails [new: G, Conn, Sav, Tr_K, witnesses | line 4]
exit=1 fails [each reading: with G, held and not held | line 0]
exit=1 fails [each reading: with G, held and not held | line 1]
exit=1 fails [each reading: with G, held and not held | line 2]
exit=1 fails [each reading: with G, held and not held | line 3]
mutants: 270 ; not killed: 0 ; checks without a mutant: []
```

Recherche de routes :

```text
core G : E1, Pr_c, Pc, (b), Pn_i
core G : E1, Pr_c, Pc, (b), Cnst_i
core G : contingent, Pr_c, Pc, (b), Pn_i
core not G : H2_d, Sep
core not G : H2_s, Sep
core not G : contingent, H2_d, Cnst
core not G : contingent, H2_d, Cnst_i
core not G : contingent, H2_s, Cnst_i
core not G : contingent, Conn, Cnst_i
part G : Pr_c, Pc, (b), Pn_i, Mo
part G : Pr_c, Pc, (b), Cnst_i, Mo
part G : Pr_c, Pc, Pn_i, Ptc, Mo
part G : contingent, Pr_c, Pc, Cnst_i, Ptc, Mo
part G : Pr_c, Pc, (b), TP, PdT, Mo
part G : Pr_c, Pc, (b), TP, Ptc, Mo
part not G : Sep, TP, Mo
part not G : PdT, Mo, Mct
part not G : contingent, Cnst, PdT, Mo
part not G : contingent, Cnst_i, PdT, Mo
part not G : contingent, TP, PdT, Mo
part not G : contingent, TP, Ptc, Mo
part not G : H2_d, Cnst, Mo, Mct
part not G : H2_d, Cnst_i, Mo, Mct
part not G : H2_d, Ptc, Mo, Mct
part not G : H2_s, Cnst_i, Mo, Mct
part not G : H2_s, Ptc, Mo, Mct
part not G : Conn, Cnst_i, Mo, Mct
part not G : Conn, Ptc, Mo, Mct
part not G : Cnst, TP, Mo, Mct
part not G : Cnst_i, TP, Mo, Mct
part not G : TP, Ptc, Mo, Mct
part not G : contingent, Pr_c, Cnst_i, TP, Mo
part not G : contingent, Uc, Cnst, TP, Mo
part not G : contingent, Uc, Cnst_i, TP, Mo
part not G : contingent, Pr_c, (b), Cnst, TP, Mo
part not G : contingent, Pc, Pn_i, Cnst, TP, Mo
part not G : contingent, Pc, Pn_i, Cnst_i, TP, Mo
part not G : contingent, (b), H2_s, Cnst, TP, Mo
part not G : contingent, (b), Conn, Cnst, TP, Mo
know G : Pr_c, Pc, (b), Pn_i, Sav
know G : Pr_c, Pc, (b), Cnst_i, Sav
know not G : Kdep, H3_K
know not G : H3_K, non-H3_K
know not G : Conn, Sav, Tr_K, Kdep
know not G : Conn, Sav, Tr_K, non-H3_K
know not G : Cnst, Sep, Sav, Kdep
know not G : Cnst_i, Sep, Sav, Kdep
know not G : Sep, Sav, Tr_K, Kdep
know not G : contingent, H2_d, Sav, Tr_K, Kdep
know not G : contingent, H2_s, Sav, Tr_K, Kdep
know not G : contingent, Pn_i, H2_d, Sav, Tr_K, non-H3_K
know not G : contingent, Pn_i, H2_s, Sav, Tr_K, non-H3_K
know not G : contingent, H2_s, Cnst, Sav, Tr_K, non-H3_K
choose not G : Cnst, H3_C
choose not G : Cnst_i, H3_C
choose not G : H3_C, non-H3_C
choose not G : contingent, H2_d, ChV, non-H3_C
```

### `check_m4_dated.py` : résultats datés, restes de M3 (vérificateur)

```python
"""M4, first round: dated results, and three remarks left over from M3.

Two things, two situations. The time of a situation is a sequence of
blocks: "P", one instant; "W", a copy of 1/n, n >= 1, without a first
instant. A thing is present on whole blocks, or out of time. At most two
blocks a situation, three for n3; at most one where knowing or aiming occurs, since
those premises only ask whether a thing is in time. Situation 0 is the
real one. A thing in no domain may be a cause.

Usage: check_m4_dated.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return frozenset(reach)
        reach |= more


class Situation:
    def __init__(self, dom, causes, time, pres):
        self.dom, self.causes, self.time, self.pres = dom, causes, time, pres
        self.reach = closure(causes)
        self.eff = frozenset(x for _, x in causes)
        self.timed = frozenset(x for x in dom if pres[x])
        self.first = {x: min(pres[x]) for x in self.timed}
        self.occupied = frozenset().union(*pres.values()) if pres else frozenset()
        self.began = {1: {x for x in self.timed if time[self.first[x]] == "P"},
                      2: {x for x in self.timed if self.first[x] > 0}}

    def show(self):
        return f"{sorted(self.dom)} {sorted(self.causes)} time={self.time or '-'} " + str({x: sorted(p) for x, p in self.pres.items()})


def situations(things, blocks):
    out = []
    times = ["".join(t) for n in range(blocks + 1) for t in itertools.product("PW", repeat=n)]
    for dom in subsets(range(things)):
        for causes in subsets((y, x) for x in dom for y in range(things) if y != x):
            for time in times:
                for pres in itertools.product(subsets(range(len(time))), repeat=len(dom)):
                    out.append(Situation(dom, causes, time, dict(zip(sorted(dom), pres))))
    return out


class Model:
    def __init__(self, sits, words=None):
        self.s, self.words = sits, words or {}
        self.inev = sits[0].dom & sits[1].dom
        self.some = sits[0].dom | sits[1].dom
        self.nec = self.inev - sits[0].eff - sits[1].eff
        self.G = bool(self.nec)

    def show(self):
        return " / ".join(t.show() for t in self.s) + "".join(f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


def options(m, word, i):
    s, t = m.s[i], m.s[1 - i]
    if word == "K":
        return subsets(s.dom)
    if word == "C":
        return subsets(p for p in s.causes if p[0] in s.dom and p[0] in t.dom and p not in t.causes)
    return subsets(p for p in s.reach if p[0] in s.dom)


def extensions(m, words):
    for combo in itertools.product(*[itertools.product(options(m, w, 0), options(m, w, 1)) for w in words]):
        yield Model(m.s, dict(zip(words, combo)))


R, H, WORDS = {}, {}, {}


def real(name, f):
    R[name] = f


def whole(name, f, words=""):
    H[name], WORDS[name] = f, words


real("E1", lambda s: bool(s.dom))
real("HT0", lambda s: s.dom == s.timed)
real("Prec", lambda s: all(s.first[y] < s.first[x] for y, x in s.causes if y in s.timed and x in s.timed))
real("Prec_f", lambda s: all(y in s.timed and x in s.timed and s.first[y] < s.first[x] for y, x in s.causes))
real("Pc in r", lambda s: all(y in s.dom for y, _ in s.causes))
real("(b) in r", lambda s: not any(a == b for a, b in s.reach))
real("MC_p", lambda s: bool(s.occupied) and s.time[min(s.occupied)] == "P")
real("MC_v", lambda s: bool(s.time) and (not s.occupied or min(s.occupied) > 0))
real("good order", lambda s: "W" not in s.time)
for i in (1, 2):
    real(f"MC_c{i}", lambda s, i=i: s.timed <= s.began[i])
    real(f"Com_{i}", lambda s, i=i: s.began[i] <= s.eff)
whole("not G", lambda m: not m.G)
whole("G", lambda m: m.G)
whole("impossible", lambda m: False)
whole("Pr_c in r", lambda m: m.s[0].dom - m.inev <= m.s[0].eff)
whole("contingent", lambda m: bool(m.s[0].dom - m.inev))
whole("Nht in r", lambda m: not (m.nec & m.s[0].timed))
whole("Nht", lambda m: not any(m.nec & s.timed for s in m.s))
whole("Ct in r", lambda m: m.s[0].dom - m.inev <= m.s[0].timed)
whole("H2_d in r", lambda m: not m.G or all(any((g, c) in m.s[0].causes for g in m.nec) for c in m.s[0].dom - m.inev))
whole("H2_d", lambda m: not m.G or all(any((g, c) in s.causes for g in m.nec) for s in m.s for c in s.dom - m.inev))
whole("Pc", lambda m: all(y in s.dom for s in m.s for y, _ in s.causes))
whole("(b_L4)", lambda m: all(any(z not in s.eff for z, y in s.reach if y == x) for s in m.s for x in m.inev & s.eff))
whole("Pn_i", lambda m: all((y, x) in t.causes for s in m.s for y, x in s.causes if x in m.inev and y in m.some for t in m.s))
whole("Uniq", lambda m: len(m.nec) <= 1)


def always(s, x):
    return not s.pres[x] or len(s.pres[x]) == len(s.time)


whole("Perm", lambda m: all(always(s, x) for s in m.s for x in m.inev))
whole("not Perm", lambda m: not H["Perm"](m))
whole("here and not there is contingent", lambda m: all(x not in m.inev for s in m.s for x in s.dom if not always(s, x)))
whole("Pt", lambda m: all({p[0] for w in "CF" for p in m.words[w][i]} | m.words["K"][i] <= m.s[i].timed for i in (0, 1)), "CKF")
for i in (1, 2):
    whole(f"Cnt_{i} in r", lambda m, i=i: not (m.s[0].began[i] & m.inev))
    whole(f"a contingent began {i}", lambda m, i=i: bool(m.s[0].began[i] - m.inev))
    whole(f"Pht_{i}", lambda m, i=i: all((y, x) in m.words["C"][k] for k in (0, 1) for y, x in m.s[k].causes
                                         if y in m.s[k].dom - m.s[k].timed and x in m.s[k].began[i]), "C")
PERS = {"V": (lambda m, x: x in m.inev and any(p[0] == x for p in m.s[0].causes ^ m.s[1].causes), ""),
        "C": (lambda m, x: any(p[0] == x for e in m.words["C"] for p in e), "C"),
        "K": (lambda m, x: any(x in e for e in m.words["K"]), "K"),
        "F": (lambda m, x: any(p[0] == x for e in m.words["F"] for p in e), "F")}
PERS["KV"] = (lambda m, x: PERS["K"][0](m, x) and (PERS["C"][0](m, x) or PERS["F"][0](m, x)), "KCF")
for L, (p, w) in PERS.items():
    whole(f"H3_{L}", lambda m, p=p: all(p(m, x) for x in m.nec), w)
    whole(f"non-H3_{L}", lambda m, p=p: not any(p(m, x) for x in m.nec), w)
    whole(f"GP_{L}", lambda m, p=p: any(p(m, x) for x in m.nec), w)
    whole(f"GI_{L}", lambda m, p=p: m.G and not any(p(m, x) for x in m.nec), w)

SITS = situations(2, 2)
CHECKS, MUTANTS = {}, {}


def run_implication(premises, conclusion, first=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS.get(p, "") for p in premises + [conclusion]))))
    inner = [R[p] for p in premises if p in R]
    core = [H[p] for p in premises if p in H and not WORDS[p]]
    late = [H[p] for p in premises if p in H and WORDS[p]]
    second = SITS if any(p in SECOND for p in premises + [conclusion]) or words else BARE
    base = LONG if "Prec_f" in premises else SITS
    small = any(w in words for w in "KF") or "Pt" in premises
    if small:
        second = SMALL
    for a in SMALL if small else base:
        if not all(f(a) for f in inner):
            continue
        for b in second:
            m = Model((a, b))
            if not all(f(m) for f in core):
                continue
            for e in (extensions(m, words) if words else [m]):
                if all(f(e) for f in late):
                    count += 1
                    if not H[conclusion](e):
                        bad, example = bad + 1, example or e.show()
                        if first:
                            return count, bad, example
    return count, bad, example


SECOND = {"Nht", "Perm", "not Perm", "Pt", "here and not there is contingent", "Pht_1", "Pht_2"}
LONG = situations(2, 3)
SMALL = [s for s in SITS if s.time in ("", "P") and not any(a == b for a, b in s.reach)]
BARE = [s for s in SITS if not s.time]


def implication(name, premises, conclusion):
    CHECKS[name] = lambda: run_implication(premises, conclusion)
    MUTANTS[name] = {p: (lambda p=p: run_implication([q for q in premises if q != p], conclusion, True)) for p in premises}


for i in (1, 2):
    implication(f"T53 (d), sense {i}: GP_C", ["G", "H2_d", "Nht", f"a contingent began {i}", f"Pht_{i}"], "GP_C")
for L in ("C", "K", "F", "KV"):
    implication(f"T54 (b): GI_{L}", ["G", "Nht", "Pt"], f"GI_{L}")
    implication(f"T55 (c), {L}: not G", [f"H3_{L}", "Nht", "Pt"], "not G")
implication("T58 (a), one way", ["Perm"], "here and not there is contingent")
implication("T58 (a), other way", ["here and not there is contingent"], "Perm")
implication("T58 (c): G", ["not Perm", "Pn_i", "Pc", "(b_L4)"], "G")
implication("remark 1: HT0, Nht", ["HT0", "Nht in r"], "not G")
implication("remark 2: HT0, Cnt_1, good order", ["HT0", "Cnt_1 in r", "good order"], "not G")
implication("MC_v gives MC_c2", ["MC_v"], "MC_c2 of r")
whole("MC_c2 of r", lambda m: R["MC_c2"](m.s[0]))
implication("n6 with MC_v and Com_2", ["HT0", "MC_v", "Com_2"], "not G")
implication("n6 with MC_v and Cnt_2", ["HT0", "MC_v", "Cnt_2 in r"], "not G")
implication("n3 with MC_v and Cnt_2", ["Prec_f", "MC_v", "H2_d in r", "contingent", "Cnt_2 in r"], "not G")
implication("g4 with MC_v", ["Ct in r", "MC_v", "Com_2", "E1", "Pc", "(b) in r", "Pn_i"], "G")


def never_counted(name, premises, dropped):
    run = lambda ps, first=False: run_implication(ps, "impossible", first)
    CHECKS[name] = lambda: (len(SITS) * len(BARE),) + run(premises)[1:]
    MUTANTS[name] = {p: (lambda p=p: run([q for q in premises if q != p], True)) for p in dropped}


SIX = ["HT0", "Prec", "MC_p", "Cnt_1 in r", "Pr_c in r", "Pc in r"]
never_counted("remark 3: no model", SIX, SIX)


def sit(names, dom, causes="", time="", pres=""):
    num = {a: i for i, a in enumerate(names)}
    at = {a: frozenset() for a in dom}
    for p in pres.split():
        at[p[0]] = frozenset(int(c) for c in p[1:])
    return Situation(frozenset(num[a] for a in dom), frozenset((num[p[0]], num[p[1]]) for p in causes.split()),
                     time, {num[a]: v for a, v in at.items()})


def model(names, r, s2, **words):
    num = {a: i for i, a in enumerate(names)}
    full = {}
    for w in "CKF":
        full[w] = tuple(frozenset(num[p] if w == "K" else (num[p[0]], num[p[1]]) for p in part.split())
                        for part in (words.get(w, "") + "/").split("/")[:2])
    m = Model((sit(names, *r), sit(names, *s2)), full)
    assert all(full[w][i] <= frozenset().union(*options(m, w, i)) for w in "CKF" for i in (0, 1)), names
    return m


def value(m, name):
    positive = name.lstrip("~")
    found = R[positive](m.s[0]) if positive in R else H[positive](m)
    return found != name.startswith("~")


def written(name, rows):
    def run(spoil=None):
        bad = []
        for k, (m, wanted) in enumerate(rows):
            wanted = wanted.split(", ")
            if spoil == k:
                last = wanted[-1]
                wanted = wanted[:-1] + [last[1:] if last[0] == "~" else "~" + last]
            bad += [(k, w) for w in wanted if not value(m, w)]
        return len(rows), len(bad), str(bad[:3]) if bad else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"line {k}": (lambda k=k: run(k)) for k in range(len(rows))}


def dated(**w):
    return model("gc", ("gc", "gc", "PP", "c1"), ("g",), **w)


FULL = {"C": "gc", "K": "g", "F": "gc"}
T37D = "E1, Com_1, Com_2, MC_c1, MC_c2, Pc in r, (b) in r, Nht, "
IN = dict(r=("gc", "gc", "PP", "c1 g01"), s2=("g",))
written("T52 (c): both extensions of the dated model", [
    (dated(), T37D + "GI_C, GI_K, GI_F, GI_KV"), (dated(**FULL), T37D + "GP_C, GP_K, GP_F, GP_KV")])
written("T53 (d), common model and witnesses", [
    (dated(C="gc"), "G, H2_d, Nht, a contingent began 1, a contingent began 2, Pht_1, Pht_2, GP_C"),
    (model("gc", ("c", "", "PP", "c1"), ("",)), "H2_d, Nht, a contingent began 1, a contingent began 2, Pht_1, Pht_2, ~G, ~GP_C"),
    (model("gv", ("gv", "", "PP", "v1"), ("g",)), "G, Nht, a contingent began 1, a contingent began 2, Pht_1, Pht_2, ~H2_d, ~GP_C"),
    (model("gc", IN["r"], IN["s2"]), "G, H2_d, a contingent began 1, a contingent began 2, Pht_1, Pht_2, ~Nht, ~GP_C"),
    (model("gc", ("gc", "gc", "PP"), ("g",)), "G, H2_d, Nht, Pht_1, Pht_2, ~a contingent began 1, ~a contingent began 2, ~GP_C"),
    (dated(), "G, H2_d, Nht, a contingent began 1, a contingent began 2, ~Pht_1, ~Pht_2, ~GP_C")])
written("T54 (b), T55 (c), common model and witnesses", [
    (dated(), "G, Nht, Pt, GI_C, GI_K, GI_F, GI_KV, ~H3_C, ~H3_K, ~H3_F, ~H3_KV"),
    (model("a", ("a",), ("",)), "Nht, Pt, H3_C, H3_K, H3_F, H3_KV, ~G"),
    (model("gc", IN["r"], IN["s2"], **FULL), "G, Pt, H3_C, H3_K, H3_F, H3_KV, ~Nht"),
    (dated(**FULL), "G, Nht, H3_C, H3_K, H3_F, H3_KV, ~Pt")])
P58 = []
for L in ("C", "K", "F", "KV", "V"):
    for pres, perm in (("c1 g01", "Perm"), ("c1 g1", "~Perm")):
        P58.append((model("gc", ("gc", "gc", "PP", pres), ("g",), **FULL), f"G, Uniq, H3_{L}, {perm}"))
        if L != "V":
            P58.append((model("gc", ("gc", "gc", "PP", pres), ("g",)), f"G, Uniq, ~H3_{L}, {perm}"))
written("T58 (b): Perm and each reading are independent", P58)
written("T58 (c), common model and witnesses", [
    (model("a", ("a", "", "PP", "a1"), ("a",)), "not Perm, Pn_i, Pc, (b_L4), G"),
    (model("a", ("a", "", "PP", "a1"), ("",)), "Pn_i, Pc, (b_L4), ~not Perm, ~G"),
    (model("xab", ("xa", "ax", "PP", "x1"), ("xb", "bx", "PP", "x1")), "not Perm, Pc, (b_L4), ~Pn_i, ~G"),
    (model("zy", ("z", "", "PP", "z1"), ("z", "yz", "PP", "z1")), "not Perm, Pn_i, (b_L4), ~Pc, ~G"),
    (model("zy", ("zy", "yz zy", "PP", "z1"), ("zy", "yz zy", "PP", "z1")), "not Perm, Pn_i, Pc, ~(b_L4), ~G")])
written("remark 1, common model and witnesses", [
    (model("a", ("a", "", "P", "a0"), ("",)), "HT0, Nht in r, ~G"),
    (model("a", ("a",), ("a",)), "Nht in r, G, ~HT0"), (model("a", ("a", "", "P", "a0"), ("a",)), "HT0, G, ~Nht in r")])
written("remark 2, common model and witnesses", [
    (model("a", ("a", "", "P", "a0"), ("",)), "HT0, Cnt_1 in r, good order, ~G"),
    (model("a", ("a", "", "P"), ("a",)), "Cnt_1 in r, good order, G, ~HT0"),
    (model("a", ("a", "", "P", "a0"), ("a",)), "HT0, good order, G, ~Cnt_1 in r"),
    (model("a", ("a", "", "W", "a0"), ("a",)), "HT0, Cnt_1 in r, G, ~good order")])
written("remark 3, a witness for each premise", [
    (model("gx", ("gx", "gx", "P", "x0"), ("g",)), "Prec, MC_p, Cnt_1 in r, Pr_c in r, Pc in r, ~HT0"),
    (model("gx", ("gx", "gx", "PW", "x0 g1"), ("g",)), "HT0, MC_p, Cnt_1 in r, Pr_c in r, Pc in r, ~Prec"),
    (model("gx", ("gx", "gx", "WP", "x1 g01"), ("g",)), "HT0, Prec, Cnt_1 in r, Pr_c in r, Pc in r, ~MC_p"),
    (model("a", ("a", "", "P", "a0"), ("a",)), "HT0, Prec, MC_p, Pr_c in r, Pc in r, ~Cnt_1 in r"),
    (model("a", ("a", "", "P", "a0"), ("",)), "HT0, Prec, MC_p, Cnt_1 in r, Pc in r, ~Pr_c in r"),
    (model("xo", ("x", "ox", "P", "x0"), ("",)), "HT0, Prec, MC_p, Cnt_1 in r, Pr_c in r, ~Pc in r")])

CYCLE = ("ab", "ab ba", "PP", "a1 b1")
written("MC_v in n6, common models and witnesses", [
    (model("a", ("a", "", "PP", "a1"), ("",)), "HT0, MC_v, Cnt_2 in r, ~G"),
    (model("ab", CYCLE, ("",)), "HT0, MC_v, Com_2, ~G"),
    (model("a", ("a", "", "P"), ("a",)), "MC_v, Com_2, Cnt_2 in r, G, ~HT0"),
    (model("a", ("a", "", "P", "a0"), ("a",)), "HT0, Com_2, Cnt_2 in r, G, ~MC_v"),
    (model("a", ("a", "", "PP", "a1"), ("a",)), "HT0, MC_v, G, ~Com_2, ~Cnt_2 in r")])
written("MC_v in n3, common model and witnesses", [
    (model("a", ("a", "", "PP", "a1"), ("",)), "Prec_f, MC_v, H2_d in r, contingent, Cnt_2 in r, ~G"),
    (dated(), "MC_v, H2_d in r, contingent, Cnt_2 in r, G, ~Prec_f"),
    (model("gc", ("gc", "gc", "PP", "g0 c1"), ("g",)), "Prec_f, H2_d in r, contingent, Cnt_2 in r, G, ~MC_v"),
    (model("gv", ("gv", "", "PP", "v1"), ("g",)), "Prec_f, MC_v, contingent, Cnt_2 in r, G, ~H2_d in r"),
    (model("a", ("a", "", "P"), ("a",)), "Prec_f, MC_v, H2_d in r, Cnt_2 in r, G, ~contingent"),
    (model("gc", ("gc", "gc", "PPP", "g1 c2"), ("g",)), "Prec_f, MC_v, H2_d in r, contingent, G, ~Cnt_2 in r")])
written("MC_v in g4, common model and witnesses", [
    (model("a", ("a", "", "P"), ("a",)), "Ct in r, MC_v, Com_2, E1, Pc, (b) in r, Pn_i, G"),
    (model("a", ("a", "", "P"), ("",)), "MC_v, Com_2, E1, Pc, (b) in r, Pn_i, ~Ct in r, ~G"),
    (model("a", ("a", "", "P", "a0"), ("",)), "Ct in r, Com_2, E1, Pc, (b) in r, Pn_i, ~MC_v, ~G"),
    (model("a", ("a", "", "PP", "a1"), ("",)), "Ct in r, MC_v, E1, Pc, (b) in r, Pn_i, ~Com_2, ~G"),
    (model("a", ("", "", "P"), ("",)), "Ct in r, MC_v, Com_2, Pc, (b) in r, Pn_i, ~E1, ~G"),
    (model("xo", ("x", "ox", "PP", "x1"), ("",)), "Ct in r, MC_v, Com_2, E1, (b) in r, Pn_i, ~Pc, ~G"),
    (model("ab", CYCLE, ("",)), "Ct in r, MC_v, Com_2, E1, Pc, Pn_i, ~(b) in r, ~G"),
    (model("zu", ("zu", "zu", "P"), ("zu", "uz")), "Ct in r, MC_v, Com_2, E1, Pc, (b) in r, ~Pn_i, ~G")])


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

```text
ok   T53 (d), sense 1: GP_C | count 98 | failures 0
ok   T53 (d), sense 2: GP_C | count 56 | failures 0
ok   T54 (b): GI_C | count 172 | failures 0
ok   T55 (c), C: not G | count 3148 | failures 0
ok   T54 (b): GI_K | count 172 | failures 0
ok   T55 (c), K: not G | count 3148 | failures 0
ok   T54 (b): GI_F | count 172 | failures 0
ok   T55 (c), F: not G | count 3148 | failures 0
ok   T54 (b): GI_KV | count 172 | failures 0
ok   T55 (c), KV: not G | count 3148 | failures 0
ok   T58 (a), one way | count 37249 | failures 0
ok   T58 (a), other way | count 37249 | failures 0
ok   T58 (c): G | count 22656 | failures 0
ok   remark 1: HT0, Nht | count 1433 | failures 0
ok   remark 2: HT0, Cnt_1, good order | count 115 | failures 0
ok   MC_v gives MC_c2 | count 1062 | failures 0
ok   n6 with MC_v and Com_2 | count 162 | failures 0
ok   n6 with MC_v and Cnt_2 | count 118 | failures 0
ok   n3 with MC_v and Cnt_2 | count 514 | failures 0
ok   g4 with MC_v | count 70 | failures 0
ok   remark 3: no model | count 3447 | failures 0
ok   T52 (c): both extensions of the dated model | count 2 | failures 0
ok   T53 (d), common model and witnesses | count 6 | failures 0
ok   T54 (b), T55 (c), common model and witnesses | count 4 | failures 0
ok   T58 (b): Perm and each reading are independent | count 18 | failures 0
ok   T58 (c), common model and witnesses | count 5 | failures 0
ok   remark 1, common model and witnesses | count 3 | failures 0
ok   remark 2, common model and witnesses | count 4 | failures 0
ok   remark 3, a witness for each premise | count 6 | failures 0
ok   MC_v in n6, common models and witnesses | count 5 | failures 0
ok   MC_v in n3, common model and witnesses | count 6 | failures 0
ok   MC_v in g4, common model and witnesses | count 8 | failures 0
checks: 32 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [T53 (d), sense 1: GP_C | G]
exit=1 fails [T53 (d), sense 1: GP_C | H2_d]
exit=1 fails [T53 (d), sense 1: GP_C | Nht]
exit=1 fails [T53 (d), sense 1: GP_C | a contingent began 1]
exit=1 fails [T53 (d), sense 1: GP_C | Pht_1]
exit=1 fails [T53 (d), sense 2: GP_C | G]
exit=1 fails [T53 (d), sense 2: GP_C | H2_d]
exit=1 fails [T53 (d), sense 2: GP_C | Nht]
exit=1 fails [T53 (d), sense 2: GP_C | a contingent began 2]
exit=1 fails [T53 (d), sense 2: GP_C | Pht_2]
exit=1 fails [T54 (b): GI_C | G]
exit=1 fails [T54 (b): GI_C | Nht]
exit=1 fails [T54 (b): GI_C | Pt]
exit=1 fails [T55 (c), C: not G | H3_C]
exit=1 fails [T55 (c), C: not G | Nht]
exit=1 fails [T55 (c), C: not G | Pt]
exit=1 fails [T54 (b): GI_K | G]
exit=1 fails [T54 (b): GI_K | Nht]
exit=1 fails [T54 (b): GI_K | Pt]
exit=1 fails [T55 (c), K: not G | H3_K]
exit=1 fails [T55 (c), K: not G | Nht]
exit=1 fails [T55 (c), K: not G | Pt]
exit=1 fails [T54 (b): GI_F | G]
exit=1 fails [T54 (b): GI_F | Nht]
exit=1 fails [T54 (b): GI_F | Pt]
exit=1 fails [T55 (c), F: not G | H3_F]
exit=1 fails [T55 (c), F: not G | Nht]
exit=1 fails [T55 (c), F: not G | Pt]
exit=1 fails [T54 (b): GI_KV | G]
exit=1 fails [T54 (b): GI_KV | Nht]
exit=1 fails [T54 (b): GI_KV | Pt]
exit=1 fails [T55 (c), KV: not G | H3_KV]
exit=1 fails [T55 (c), KV: not G | Nht]
exit=1 fails [T55 (c), KV: not G | Pt]
exit=1 fails [T58 (a), one way | Perm]
exit=1 fails [T58 (a), other way | here and not there is contingent]
exit=1 fails [T58 (c): G | not Perm]
exit=1 fails [T58 (c): G | Pn_i]
exit=1 fails [T58 (c): G | Pc]
exit=1 fails [T58 (c): G | (b_L4)]
exit=1 fails [remark 1: HT0, Nht | HT0]
exit=1 fails [remark 1: HT0, Nht | Nht in r]
exit=1 fails [remark 2: HT0, Cnt_1, good order | HT0]
exit=1 fails [remark 2: HT0, Cnt_1, good order | Cnt_1 in r]
exit=1 fails [remark 2: HT0, Cnt_1, good order | good order]
exit=1 fails [MC_v gives MC_c2 | MC_v]
exit=1 fails [n6 with MC_v and Com_2 | HT0]
exit=1 fails [n6 with MC_v and Com_2 | MC_v]
exit=1 fails [n6 with MC_v and Com_2 | Com_2]
exit=1 fails [n6 with MC_v and Cnt_2 | HT0]
exit=1 fails [n6 with MC_v and Cnt_2 | MC_v]
exit=1 fails [n6 with MC_v and Cnt_2 | Cnt_2 in r]
exit=1 fails [n3 with MC_v and Cnt_2 | Prec_f]
exit=1 fails [n3 with MC_v and Cnt_2 | MC_v]
exit=1 fails [n3 with MC_v and Cnt_2 | H2_d in r]
exit=1 fails [n3 with MC_v and Cnt_2 | contingent]
exit=1 fails [n3 with MC_v and Cnt_2 | Cnt_2 in r]
exit=1 fails [g4 with MC_v | Ct in r]
exit=1 fails [g4 with MC_v | MC_v]
exit=1 fails [g4 with MC_v | Com_2]
exit=1 fails [g4 with MC_v | E1]
exit=1 fails [g4 with MC_v | Pc]
exit=1 fails [g4 with MC_v | (b) in r]
exit=1 fails [g4 with MC_v | Pn_i]
exit=1 fails [remark 3: no model | HT0]
exit=1 fails [remark 3: no model | Prec]
exit=1 fails [remark 3: no model | MC_p]
exit=1 fails [remark 3: no model | Cnt_1 in r]
exit=1 fails [remark 3: no model | Pr_c in r]
exit=1 fails [remark 3: no model | Pc in r]
exit=1 fails [T52 (c): both extensions of the dated model | line 0]
exit=1 fails [T52 (c): both extensions of the dated model | line 1]
exit=1 fails [T53 (d), common model and witnesses | line 0]
exit=1 fails [T53 (d), common model and witnesses | line 1]
exit=1 fails [T53 (d), common model and witnesses | line 2]
exit=1 fails [T53 (d), common model and witnesses | line 3]
exit=1 fails [T53 (d), common model and witnesses | line 4]
exit=1 fails [T53 (d), common model and witnesses | line 5]
exit=1 fails [T54 (b), T55 (c), common model and witnesses | line 0]
exit=1 fails [T54 (b), T55 (c), common model and witnesses | line 1]
exit=1 fails [T54 (b), T55 (c), common model and witnesses | line 2]
exit=1 fails [T54 (b), T55 (c), common model and witnesses | line 3]
exit=1 fails [T58 (b): Perm and each reading are independent | line 0]
exit=1 fails [T58 (b): Perm and each reading are independent | line 1]
exit=1 fails [T58 (b): Perm and each reading are independent | line 2]
exit=1 fails [T58 (b): Perm and each reading are independent | line 3]
exit=1 fails [T58 (b): Perm and each reading are independent | line 4]
exit=1 fails [T58 (b): Perm and each reading are independent | line 5]
exit=1 fails [T58 (b): Perm and each reading are independent | line 6]
exit=1 fails [T58 (b): Perm and each reading are independent | line 7]
exit=1 fails [T58 (b): Perm and each reading are independent | line 8]
exit=1 fails [T58 (b): Perm and each reading are independent | line 9]
exit=1 fails [T58 (b): Perm and each reading are independent | line 10]
exit=1 fails [T58 (b): Perm and each reading are independent | line 11]
exit=1 fails [T58 (b): Perm and each reading are independent | line 12]
exit=1 fails [T58 (b): Perm and each reading are independent | line 13]
exit=1 fails [T58 (b): Perm and each reading are independent | line 14]
exit=1 fails [T58 (b): Perm and each reading are independent | line 15]
exit=1 fails [T58 (b): Perm and each reading are independent | line 16]
exit=1 fails [T58 (b): Perm and each reading are independent | line 17]
exit=1 fails [T58 (c), common model and witnesses | line 0]
exit=1 fails [T58 (c), common model and witnesses | line 1]
exit=1 fails [T58 (c), common model and witnesses | line 2]
exit=1 fails [T58 (c), common model and witnesses | line 3]
exit=1 fails [T58 (c), common model and witnesses | line 4]
exit=1 fails [remark 1, common model and witnesses | line 0]
exit=1 fails [remark 1, common model and witnesses | line 1]
exit=1 fails [remark 1, common model and witnesses | line 2]
exit=1 fails [remark 2, common model and witnesses | line 0]
exit=1 fails [remark 2, common model and witnesses | line 1]
exit=1 fails [remark 2, common model and witnesses | line 2]
exit=1 fails [remark 2, common model and witnesses | line 3]
exit=1 fails [remark 3, a witness for each premise | line 0]
exit=1 fails [remark 3, a witness for each premise | line 1]
exit=1 fails [remark 3, a witness for each premise | line 2]
exit=1 fails [remark 3, a witness for each premise | line 3]
exit=1 fails [remark 3, a witness for each premise | line 4]
exit=1 fails [remark 3, a witness for each premise | line 5]
exit=1 fails [MC_v in n6, common models and witnesses | line 0]
exit=1 fails [MC_v in n6, common models and witnesses | line 1]
exit=1 fails [MC_v in n6, common models and witnesses | line 2]
exit=1 fails [MC_v in n6, common models and witnesses | line 3]
exit=1 fails [MC_v in n6, common models and witnesses | line 4]
exit=1 fails [MC_v in n3, common model and witnesses | line 0]
exit=1 fails [MC_v in n3, common model and witnesses | line 1]
exit=1 fails [MC_v in n3, common model and witnesses | line 2]
exit=1 fails [MC_v in n3, common model and witnesses | line 3]
exit=1 fails [MC_v in n3, common model and witnesses | line 4]
exit=1 fails [MC_v in n3, common model and witnesses | line 5]
exit=1 fails [MC_v in g4, common model and witnesses | line 0]
exit=1 fails [MC_v in g4, common model and witnesses | line 1]
exit=1 fails [MC_v in g4, common model and witnesses | line 2]
exit=1 fails [MC_v in g4, common model and witnesses | line 3]
exit=1 fails [MC_v in g4, common model and witnesses | line 4]
exit=1 fails [MC_v in g4, common model and witnesses | line 5]
exit=1 fails [MC_v in g4, common model and witnesses | line 6]
exit=1 fails [MC_v in g4, common model and witnesses | line 7]
mutants: 137 ; not killed: 0 ; checks without a mutant: []
```

## M4, second tour (2026-12-23)

Contrôles du vérificateur sur les verdicts provisoires et les corrections P-1 à P-28 du [débat de M4](../modules/m4/debat.md) (commit c564915), lus sans les répliques. Verdicts : [vérificateur, second tour de M4](../modules/m4/tour2/verificateur.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `count` est l'effectif de l'antécédent, ou le nombre de modèles écrits, ou, pour « no model », le nombre de modèles parcourus ; un contrôle échoue si ce nombre est nul. Un mutant retire une prémisse, altère une clause ou inverse une valeur attendue ; il ne rejoue que son contrôle, dans son propre processus, et doit sortir en 1 sur un effectif non nul.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m4_r2.py` | 0 | 133 contrôles, 0 échec |
| `python3 -I check_m4_r2.py --all-mutants` | 0 | 400 mutants, tous en 1 |
| `python3 -I check_m4_r2_dated.py` | 0 | 26 contrôles, 0 échec |
| `python3 -I check_m4_r2_dated.py --all-mutants` | 0 | 95 mutants, tous en 1 |
| `python3 -I check_m4_r2_bases.py` | 0 | 44 contrôles, 0 échec |
| `python3 -I check_m4_r2_bases.py --all-mutants` | 0 | 50 mutants, tous en 1 |
| `python3 -I check_m4.py`, premier tour, relancé | 0 | 80 contrôles, 0 échec |
| `python3 -I check_m4_dated.py`, premier tour, relancé | 0 | 32 contrôles, 0 échec |

**Classes.** Non datées : A, trois objets, deux situations ; B, deux objets, trois situations ; E, deux objets, deux situations ; cycles permis, causes hors de tout domaine permises. D : quatre objets, deux situations, sans cycle, toute cause existant (Plur seulement). T : trois objets, deux situations, sans cycle ; elle remplace A pour `Vise`. Datée : deux choses, deux situations, zéro à deux blocs d'instants, trois dans `r` dès que Préc_f est prémisse. Bases : trois noms, au plus trois énoncés. Constructions de T22 et T23 : deux objets, deux situations, les mots dans `r`. `Vise(x, y, z)` est réduit à (`x`, `y`). Choisir ce qu'on connaît est un mot à part (`A`), aux limites de `Choisit`.

**Infini.** Un modèle infini est donné par ses règles et lu sur ses 6, 9 et 12 premiers termes ; on n'évalue un énoncé qu'aux termes dont toutes les causes sont en vue, et « (b) fausse » se lit sur une longueur de chaîne qui croît avec la troncature. Que la règle vaille pour tout `n` se voit à la main. Au fini, (b) et Acyc disent la même chose, et les choix successifs n'ont pas d'emploi.

**Échecs avant ces résultats.** Aucun ne touche un énoncé des membres ou du synthétiseur.

1. Premier lancement de `check_m4_r2.py` arrêté sans sortie, trop long : `Vise` parcourait la classe A. Il parcourt B et T. T excluait d'abord les causes hors de tout domaine : trois mutants (Pc) survivaient ; elle les admet.
2. Deux modèles écrits de ma main étaient faux. L'analogue fini d'Or_KC sous (b_fin) violait la limite 2 de D29 : une troisième situation a été ajoutée. Le modèle « Uniq_f dépend de `s` » avait un `c` inévitable : même remède.
3. Une conclusion attendue était trop faible (« tout être nécessaire choisit », vraie à vide) : quatre mutants survivaient. Elle est devenue « il y en a un seul, et il choisit ce qu'il connaît ».
4. Trois prémisses retirées ne font rien tomber dans ces classes finies, sans être superflues : (b), dans « GP_K donne Or_K » et dans H3_KC ; PdT, dans la route de Na-5. Leurs témoins sont infinis, ou écrits à part : ils sont contrôlés dans `check_m4_r2_bases.py`, et, pour H3_KC, par le modèle à cycle de `check_m4_r2.py`.
5. Volet daté : un mutant survivait, `G` étant superflue dans « un être nécessaire n'est cause de rien » ; elle en a été retirée. Pc l'était de même en n12, que la fiche énonce sans elle.

`check_m4_r2_bases.py` est passé au premier lancement ; seul un modèle y a été ajouté ensuite (point 4).

**Non contrôlé ici**, donc à la main : la validité pour un nombre quelconque de choses ou de situations ; les choix successifs ; la construction φ′ de T23 ; T49 (c), Idn, Mn ; D18 au-delà des énoncés atomiques positifs (négations, universels, énoncés modaux) ; la preuve abstraite de L7 sans la clause de D18.

### `check_m4_r2.py` : routes, équivalences, modèles écrits (vérificateur)

```python
"""M4, second round: undated routes, equivalences and written models.

Same engine as check_m4.py (first round). Classes: A, three objects and
two situations; B, two objects and three situations; D, four objects and
two situations, no cycle, every cause exists; E, two objects and two
situations; T, three objects and
two situations, no cycle. An object in no domain may be a cause. Cycles are allowed in
A, B and E: there, "(b)" and Acyc are both "no cycle", and "(b_fin)" is
weaker. Situation 0 is the real one; a name ending in "in r" is read
there only.
Words: K[s], the things that know something; C[s], pairs (x, y), x
chooses y; A[s], pairs (x, y), x chooses y and knows y; F[s], pairs
(x, y), x produces y in view of something; P[s], pairs (y, x), y is a
part of x.

Usage: check_m4_r2.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    for n in range(len(items) + 1):
        for c in itertools.combinations(items, n):
            yield frozenset(c)


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return frozenset(reach)
        reach |= more


class Model:
    def __init__(self, n, doms, causes, words=None):
        self.n, self.doms, self.causes = n, doms, causes
        self.k = range(len(doms))
        self.inev = frozenset.intersection(*doms)
        self.some = frozenset.union(*doms)
        self.eff = [frozenset(x for _, x in c) for c in causes]
        self.reach = [CLOSED(c) for c in causes]
        self.nec = self.inev - frozenset.union(*self.eff)
        self.G = bool(self.nec)
        self.words = words or {}

    def with_words(self, words):
        other = object.__new__(Model)
        other.__dict__.update(self.__dict__)
        other.words = words
        return other

    def cont(self, s):
        return self.doms[s] - self.inev

    def show(self):
        parts = [f"{sorted(self.doms[s])} {sorted(self.causes[s])}" for s in self.k]
        return " / ".join(parts) + "".join(f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


CACHE = {}


def CLOSED(pairs):
    if pairs not in CACHE:
        CACHE[pairs] = closure(pairs)
    return CACHE[pairs]


def situations(n):
    out = []
    for dom in subsets(range(n)):
        pairs = [(y, x) for x in dom for y in range(n) if y != x]
        out += [(dom, c) for c in subsets(pairs)]
    return out


def models(name):
    n, k = {"A": (3, 2), "B": (2, 3), "D": (4, 2), "E": (2, 2), "T": (3, 2)}[name]
    sits = situations(n)
    if name in "DT":
        sits = [(d, c) for d, c in sits if (name == "T" or all(y in d for y, _ in c)) and not any(a == b for a, b in CLOSED(c))]
    for combo in itertools.product(sits, repeat=k):
        yield Model(n, [d for d, _ in combo], [c for _, c in combo])


def strict_orders(dom):
    pairs = [(a, b) for a in dom for b in dom if a != b]
    for c in subsets(pairs):
        if not any((b, a) in c for a, b in c) and all((a, d) in c for a, b in c for e, d in c if b == e):
            yield c


ORDERS, LIMITS = {}, {"other outcome": True, "aims at effects": True}


def options(m, word, s):
    if word == "K":
        return subsets(m.doms[s])
    if word == "C":
        return subsets((x, y) for x, y in m.causes[s] if x in m.doms[s]
                       and (not LIMITS["other outcome"]
                            or any(x in m.doms[t] and (x, y) not in m.causes[t] for t in m.k)))
    if word == "A":
        return options(m, "C", s)
    if word == "F":
        return subsets((x, y) for x, y in (m.reach[s] if LIMITS["aims at effects"] else itertools.permutations(m.doms[s], 2))
                       if x in m.doms[s])
    if m.doms[s] not in ORDERS:
        ORDERS[m.doms[s]] = list(strict_orders(m.doms[s]))
    return ORDERS[m.doms[s]]


def extensions(m, words):
    per = [[list(options(m, w, s)) for s in m.k] for w in words]
    for combo in itertools.product(*[itertools.product(*p) for p in per]):
        yield m.with_words(dict(zip(words, combo)))


H, WORDS = {}, {}


def hyp(name, words=""):
    def put(f):
        H[name], WORDS[name] = f, words
        return f
    return put


def plain(name, f, words=""):
    H[name], WORDS[name] = f, words


plain("G", lambda m: m.G)
plain("not G", lambda m: not m.G)
plain("E1", lambda m: bool(m.doms[0]))
plain("contingent", lambda m: bool(m.cont(0)))
plain("Pr_c", lambda m: all(m.cont(s) <= m.eff[s] for s in m.k))
plain("Pc", lambda m: all(y in m.doms[s] for s in m.k for y, _ in m.causes[s]))
plain("(b)", lambda m: not any(a == b for s in m.k for a, b in m.reach[s]))
plain("(b_L4)", lambda m: all(any(z not in m.eff[s] for z, y in m.reach[s] if y == x)
                              for s in m.k for x in m.inev & m.eff[s]))
plain("Pn_i", lambda m: all((y, x) in m.causes[t] for s in m.k for y, x in m.causes[s]
                            if x in m.inev and y in m.some for t in m.k))
plain("Nec", lambda m: m.some == m.inev)
plain("H2_d", lambda m: not m.G or all(any((g, c) in m.causes[s] for g in m.nec) for s in m.k for c in m.cont(s)))
plain("H2_s", lambda m: not m.G or all(any((g, c) in m.reach[s] for g in m.nec) for s in m.k for c in m.cont(s)))
plain("H2_u,d", lambda m: all((g, c) in m.causes[s] for s in m.k for c in m.cont(s) for g in m.nec))
plain("H2_u,s", lambda m: all((g, c) in m.reach[s] for s in m.k for c in m.cont(s) for g in m.nec))
plain("Uc", lambda m: all(sum(1 for _, y in m.causes[s] if y == x) <= 1 for s in m.k for x in m.doms[s]))
plain("Cnst", lambda m: all((g, x) in m.causes[t] for s in m.k for g, x in m.causes[s] if g in m.nec for t in m.k))
plain("Cnst_i", lambda m: all((g, x) in m.causes[t] for s in m.k for g, x in m.causes[s] if g in m.inev for t in m.k))
plain("Uniq", lambda m: len(m.nec) <= 1)
plain("Plur", lambda m: len(m.nec) >= 2)
plain("Fond", lambda m: all(any(all((g, c) in m.reach[s] for c in m.cont(s)) for g in m.nec) for s in m.k))
plain("inevitable variable cause", lambda m: any(varies(m, x) for x in m.inev))
plain("a contingent everywhere", lambda m: all(m.cont(s) for s in m.k))
plain("some situation without contingent", lambda m: any(not m.cont(s) for s in m.k))
plain("no contingent anywhere", lambda m: not any(m.cont(s) for s in m.k))


def joined(m, s, x, y):
    r = m.reach[s]
    return (x, y) in r or (y, x) in r or any((z, x) in r and (z, y) in r for z in range(m.n) if z not in (x, y))


plain("Conn", lambda m: all(joined(m, s, x, y) for s in m.k for x, y in itertools.combinations(m.doms[s], 2)))
plain("Sep", lambda m: any(not joined(m, 0, x, y) for x, y in itertools.combinations(m.cont(0), 2)))


def contact(m, s):
    links = closure({p for a, b in m.causes[s] for p in ((a, b), (b, a))})
    return all((x, y) in links for x, y in itertools.combinations(m.doms[s], 2))


plain("Contact in r", lambda m: contact(m, 0))
plain("Contact", lambda m: all(contact(m, s) for s in m.k))
plain("TP", lambda m: all((y, x) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")
plain("PdT", lambda m: all((x, y) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")
plain("Ptc", lambda m: not any((y, x) in m.causes[s] for s in m.k for y, x in m.words["P"][s]), "P")


def worlds(m, s):
    return [x for x in m.doms[s] if all((y, x) in m.words["P"][s] for y in m.doms[s] if y != x)]


def tops(m):
    return [g for g in m.nec if not any((g, h) in m.words["P"][0] for h in m.nec)]


plain("Mo", lambda m: bool(worlds(m, 0)), "P")
plain("Mct", lambda m: all(x not in m.inev for x in worlds(m, 0)), "P")
plain("Reg", lambda m: not m.G or any(all((h, t) in m.words["P"][0] for h in m.nec if h != t) for t in m.nec), "P")
plain("Uniq_max", lambda m: len(tops(m)) <= 1, "P")
plain("one world-thing at most", lambda m: all(len(worlds(m, s)) <= 1 for s in m.k), "P")
plain("one thing with a part at most", lambda m: all(len({x for _, x in m.words["P"][s]}) <= 1 for s in m.k), "P")
plain("causes of the world-thing are parts",
      lambda m: all((y, x) in m.words["P"][s] for s in m.k for x in worlds(m, s) for y, z in m.causes[s] if z == x), "P")
plain("nothing composite is necessary", lambda m: not any(x in m.nec for s in m.k for _, x in m.words["P"][s]), "P")
plain("a necessary part of a necessary being",
      lambda m: any(y in m.nec and x in m.nec for s in m.k for y, x in m.words["P"][s]), "P")
plain("world-thing of r necessary", lambda m: any(x in m.nec for x in worlds(m, 0)), "P")
plain("Sav", lambda m: bool(m.words["K"][0]), "K")
plain("Tr_K", lambda m: all(y in m.words["K"][s] for s in m.k for y, x in m.causes[s] if x in m.words["K"][s]), "K")
plain("Kdep", lambda m: all(m.words["K"][s] <= m.eff[s] for s in m.k), "K")
plain("ChV", lambda m: all((g, y) in m.words["C"][s] for s in m.k for g, y in m.causes[s] if g in m.nec
                           and any((g, y) not in m.causes[t] for t in m.k)), "C")
plain("H3_C by nature", lambda m: all(any(x == g for x, _ in m.words["C"][s]) for g in m.nec for s in m.k), "C")


def aims(m, s):
    return {x for x, _ in m.words["F"][s]}


plain("Prov", lambda m: all(any(y == c for _, y in m.words["F"][s]) for s in m.k for c in m.cont(s)), "F")
plain("Has", lambda m: not any(m.words["F"]), "F")
plain("Has_c", lambda m: not any(x in m.nec and y in m.cont(s) for s in m.k for x, y in m.words["F"][s]), "F")
plain("Tr_F", lambda m: all(y in aims(m, s) for s in m.k for y, x in m.causes[s] if x in aims(m, s)), "F")


def varies(m, x):
    return any(x in m.doms[s] and x in m.doms[t] and a == x and (a, y) not in m.causes[t]
               for s in m.k for a, y in m.causes[s] for t in m.k)


PERS = {"V": (varies, ""),
        "C": (lambda m, x: any(a == x for c in m.words["C"] for a, _ in c), "C"),
        "K": (lambda m, x: any(x in k for k in m.words["K"]), "K"),
        "F": (lambda m, x: any(a == x for f in m.words["F"] for a, _ in f), "F")}
PERS["KV"] = (lambda m, x: PERS["K"][0](m, x) and (PERS["C"][0](m, x) or PERS["F"][0](m, x)), "KCF")
for L, (p, w) in PERS.items():
    plain(f"H3_{L}", lambda m, p=p: all(p(m, x) for x in m.nec), w)
    plain(f"non-H3_{L}", lambda m, p=p: not any(p(m, x) for x in m.nec), w)
    plain(f"GP_{L}", lambda m, p=p: any(p(m, x) for x in m.nec), w)
    plain(f"GI_{L}", lambda m, p=p: m.G and not any(p(m, x) for x in m.nec), w)
plain("C gives V", lambda m: all(PERS["V"][0](m, x) for x in range(m.n) if PERS["C"][0](m, x)), "C")


QUALITY = {"K": lambda m, s: m.words["K"][s], "C": lambda m, s: {x for x, _ in m.words["C"][s]},
           "F": aims, "A": lambda m, s: {x for x, _ in m.words["A"][s]}}
for w, q in QUALITY.items():
    plain(f"some {w} in r", lambda m, q=q: bool(q(m, 0)), w)
    plain(f"a contingent {w} in r", lambda m, q=q: bool(q(m, 0) & m.cont(0)), w)
    plain(f"Or_{w} in r", lambda m, q=q: all(any((z, x) in m.reach[0] for z in q(m, 0)) for x in q(m, 0) & m.eff[0]), w)
    plain(f"Ex_{w} in r", lambda m, q=q: all(any((z, x) in m.causes[0] for z in q(m, 0)) for x in q(m, 0) & m.eff[0]), w)
    plain(f"Tr_{w} in r", lambda m, q=q: all(z in q(m, 0) for z, x in m.causes[0] if x in q(m, 0)), w)
    plain(f"dep_{w}", lambda m, q=q: all(q(m, s) <= m.eff[s] for s in m.k), w)
    plain(f"not dep_{w}", lambda m, q=q: any(q(m, s) - m.eff[s] for s in m.k), w)
    plain(f"dep_{w} in r", lambda m, q=q: q(m, 0) <= m.eff[0], w)
    plain(f"GP_{w} in r", lambda m, q=q: bool(q(m, 0) & m.nec), w)
    plain(f"no necessary {w}", lambda m, q=q: not any(q(m, s) & m.nec for s in m.k), w)
    plain(f"every necessary {w}", lambda m, q=q: all(any(g in q(m, s) for s in m.k) for g in m.nec), w)


def together(m, s):
    return m.words["K"][s] & (QUALITY["C"](m, s) | QUALITY["F"](m, s))


def split(m):
    return {x for x in range(m.n) if PERS["KV"][0](m, x)}


plain("KV split", lambda m: bool(split(m)), "KCF")
plain("KV in one situation", lambda m: any(together(m, s) for s in m.k), "KCF")
plain("GP_KV split", lambda m: bool(split(m) & m.nec), "KCF")
plain("GP_KV in one situation", lambda m: any(together(m, s) & m.nec for s in m.k), "KCF")
plain("choice known", lambda m: all(m.words["A"][s] <= m.words["C"][s] and QUALITY["A"](m, s) <= m.words["K"][s] for s in m.k), "KCA")
plain("KC", lambda m: any(m.words["A"]), "A")
plain("(b_fin)", lambda m: all(any(z not in m.eff[s] for z, y in m.reach[s] if y == x) for s in m.k for x in m.doms[s] & m.eff[s]))
plain("(b) in r", lambda m: not any(a == b for a, b in m.reach[0]))
plain("Pr_c in r", lambda m: m.cont(0) <= m.eff[0])
plain("Pc in r", lambda m: all(y in m.doms[0] for y, _ in m.causes[0]))
plain("Conn in r", lambda m: all(joined(m, 0, x, y) for x, y in itertools.combinations(m.doms[0], 2)))
plain("H2_d in r", lambda m: all(any((g, c) in m.causes[0] for g in m.nec) for c in m.cont(0)) or not m.G)
plain("H2_s in r", lambda m: all(any((g, c) in m.reach[0] for g in m.nec) for c in m.cont(0)) or not m.G)
plain("H2_u,d in r", lambda m: all((g, c) in m.causes[0] for c in m.cont(0) for g in m.nec))
plain("Uc in r", lambda m: all(sum(1 for _, y in m.causes[0] if y == x) <= 1 for x in m.doms[0]))
plain("ChV in r", lambda m: all((g, y) in m.words["C"][0] for g, y in m.causes[0] if g in m.nec
                                and any((g, y) not in m.causes[t] for t in m.k)), "C")
plain("ChT", lambda m: all((g, y) in m.words["C"][s] for s in m.k for g, y in m.causes[s] if g in m.nec), "C")
plain("not Cnst_i", lambda m: not H["Cnst_i"](m))
plain("no necessary causes an inevitable", lambda m: not any(g in m.nec and x in m.inev for c in m.causes for g, x in c))
plain("every inevitable is necessary", lambda m: m.inev == m.nec)
plain("a necessary varies through a chain", lambda m: any(g in m.nec and (g, c) not in m.reach[t]
                                                          for s in m.k for g, c in m.reach[s] for t in m.k))
plain("TP in r", lambda m: all((y, x) in m.causes[0] for y, x in m.words["P"][0]), "P")
plain("PdT in r", lambda m: all((x, y) in m.causes[0] for y, x in m.words["P"][0]), "P")
plain("Ptc in r", lambda m: not any((y, x) in m.causes[0] for y, x in m.words["P"][0]), "P")
plain("two things in r", lambda m: len(m.doms[0]) >= 2)
plain("Reg_i", lambda m: not m.inev or any(all((h, t) in m.words["P"][0] for h in m.inev if h != t) for t in m.inev), "P")
plain("not Reg", lambda m: not H["Reg"](m), "P")


def tops_in(m, s):
    return [g for g in m.nec if not any((g, h) in m.words["P"][s] for h in m.nec)]


for t in (0, 1):
    plain(f"Reg({t})", lambda m, t=t: not m.G or any(all((h, x) in m.words["P"][t] for h in m.nec if h != x) for x in m.nec), "P")
    plain(f"Uniq_max({t})", lambda m, t=t: len(tops_in(m, t)) <= 1, "P")
plain("a necessary is a top everywhere", lambda m: any(all(g in tops_in(m, s) for s in m.k) for g in m.nec), "P")


def grouped(m, others):
    return [k for k in m.doms[0] if (m.cont(0) - ({k} if others else set())) and
            {y for y, x in m.words["P"][0] if x == k} == m.cont(0) - ({k} if others else set())]


plain("k exists", lambda m: bool(grouped(m, False)), "P")
plain("k is inevitable", lambda m: all(k in m.inev for k in grouped(m, False)), "P")
plain("k in the new sense", lambda m: bool(grouped(m, True)), "P")
plain("k in the new sense is inevitable", lambda m: all(k in m.inev for k in grouped(m, True)), "P")


def founded(m, s):
    return {g for g in m.nec if any((g, c) in m.reach[s] for c in m.cont(s))}


plain("a foundation", lambda m: any(founded(m, s) for s in m.k))
plain("no foundation", lambda m: not any(founded(m, s) for s in m.k))
plain("Uniq_f(0)", lambda m: len(founded(m, 0)) <= 1)
plain("Uniq_f(1)", lambda m: len(founded(m, 1)) <= 1)
plain("what is aimed at has a cause", lambda m: all(y in m.eff[s] for s in m.k for _, y in m.words["F"][s]), "F")
plain("no necessary has a design", lambda m: not any(y in m.nec for s in m.k for _, y in m.words["F"][s]), "F")
plain("impossible", lambda m: False)

CHECKS, MUTANTS = {}, {}


def run_implication(classes, premises, conclusion, first=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS[p] for p in premises + [conclusion]))))
    core = [H[p] for p in premises if not WORDS[p]]
    late = [H[p] for p in premises if WORDS[p]]
    goal = H[conclusion]
    for c in classes:
        for m in models(c):
            if not all(f(m) for f in core):
                continue
            for e in (extensions(m, words) if words else [m]):
                if all(f(e) for f in late):
                    count += 1
                    if not goal(e):
                        bad, example = bad + 1, example or e.show()
                        if first:
                            return count, bad, example
    return count, bad, example


def implication(name, classes, premises, conclusion, superfluous=()):
    CHECKS[name] = lambda: run_implication(classes, premises, conclusion)
    MUTANTS[name] = {p: (lambda p=p: run_implication(classes, [q for q in premises if q != p], conclusion, True))
                     for p in premises if p not in superfluous}


def equivalent(name, classes, premises, left, right):
    implication(f"{name}, one way", classes, premises[0] + [left], right)
    implication(f"{name}, other way", classes, premises[1] + [right], left)


def no_model(name, classes, premises):
    def run():
        size = sum(1 for c in classes for _ in models(c))
        return (size,) + run_implication(classes, premises, "impossible")[1:]
    CHECKS[name] = run
    MUTANTS[name] = {p: (lambda p=p: run_implication(classes, [q for q in premises if q != p], "impossible", True)) for p in premises}


def with_limit(limit, *args):
    def run():
        LIMITS[limit] = False
        return run_implication(*args, True)
    return run


FIN = ["Pr_c", "Pc", "(b)", "Pn_i"]
FROM_G = ["Pr_c", "Pc", "Pn_i"]

implication("3. Tr_K gives Ex_K", "AB", ["Tr_K in r"], "Ex_K in r")
implication("3. Ex_K gives Or_K", "AB", ["Ex_K in r"], "Or_K in r")
for w in "KCFA":
    implication(f"3, 6. ascent with Or_{w}", "AB", [f"some {w} in r", f"Or_{w} in r"] + FIN, f"GP_{w} in r")
implication("2. ascent by Tr_K with (b_fin)", "AB", ["some K in r", "Tr_K in r", "Pr_c", "Pc", "(b_fin)", "Pn_i"], "GP_K in r")
implication("3. T49 (a) in r", "AB", ["Conn in r"], "Uniq")
implication("3. T49 (b) in r", "AB", ["H2_u,d in r", "Uc in r", "contingent"], "Uniq")
implication("3. T49 (d) in r", "A", ["Mo", "PdT in r"], "Uniq")
implication("3. T53 (a) in r", "AB", ["G", "H2_d in r", "contingent", "ChV in r"], "GP_C in r")
plain("Prov in r", lambda m: all(any(y == c for _, y in m.words["F"][0]) for c in m.cont(0)), "F")
implication("3. T53 (c) in r, with Or_F", "BT", ["Prov in r", "contingent", "Or_F in r", "Pc", "(b)", "Pn_i"], "GP_F in r")
implication("P-19. Prov in r and E1 give G", "BT", ["E1", "Prov in r", "Pc", "(b)", "Pn_i"], "G")
SPAN = {"K": "AB", "C": "AB", "A": "AB", "F": "BT"}
for w in "KCF":
    equivalent(f"4. dep_{w} and no necessary {w}", SPAN[w], ([], FROM_G), f"dep_{w}", f"no necessary {w}")
    implication(f"5. not dep_{w}", SPAN[w], [f"not dep_{w}"] + FROM_G, "G")
    implication(f"5. not dep_{w}: a necessary {w}", SPAN[w], [f"not dep_{w}"] + FROM_G, f"GP_{w}")
    implication(f"6. G and dep_{w}", SPAN[w], ["G", f"dep_{w}"], f"GI_{w}")
    implication(f"P-17. every necessary {w}, dep_{w}", SPAN[w], [f"every necessary {w}", f"dep_{w}"], "not G")
plain("no necessary K in r", lambda m: not (m.words["K"][0] & m.nec), "K")
equivalent("4. dep_K in r and no necessary K in r", "AB", ([], ["Pr_c in r", "Pc", "Pn_i"]), "dep_K in r", "no necessary K in r")
equivalent("4. Conn in r and Uniq", "AB", ([], FIN), "Conn in r", "Uniq")
equivalent("4. Or_K in r and the necessary being knows in r", "AB", (["some K in r"] + FIN, ["Uniq"] + FIN), "Or_K in r", "GP_K in r")
MUTANTS["4. Or_K in r and the necessary being knows in r, other way"].pop("(b)")
implication("5. not Cnst_i", "AB", ["not Cnst_i", "Pn_i", "Pc", "(b_L4)"], "G")
implication("6. ChT under H2_s", "AB", ["G", "H2_s in r", "contingent", "ChT"], "GP_C")
implication("6. ChT and Pn_i", "AB", ["ChT", "Pn_i"], "no necessary causes an inevitable")
implication("6. ChT and the end of L4", "AB", ["ChT", "Pn_i", "Pc", "(b_L4)"], "every inevitable is necessary")
implication("7. Plur", "D", ["G", "H2_s in r", "Sep"], "Plur")
for w in "KF":
    implication(f"7. GP_{w} by H2_s", "AB", ["G", "H2_s in r", f"Tr_{w} in r", f"a contingent {w} in r"], f"GP_{w} in r")
implication("7. G, Conn, Sav, Tr_K, all in r", "AB", ["G", "Conn in r", "some K in r", "Tr_K in r"], "GP_K in r")
implication("8. H3_C by H2_u direct", "AB", ["H2_u,d in r", "contingent", "ChV in r"], "H3_C")
no_model("8. T51 (e): no model", "AB", ["Cnst_i", "contingent", "Pr_c in r", "Pc in r", "(b) in r"])
implication("9. Mo, PdT, Acyc give G", "A", ["Mo", "PdT in r", "(b) in r", "Pr_c in r", "Pc", "Pn_i"], "G", ("PdT in r",))
implication("9. PdT and Acyc give Ptc", "A", ["PdT in r", "(b) in r"], "Ptc in r")
implication("9. Mo, PdT, TP, two things", "A", ["Mo", "PdT in r", "TP in r", "two things in r"], "not G")
no_model("9. the same with Acyc: no model", "A", ["Mo", "PdT in r", "TP in r", "two things in r", "(b) in r"])
implication("9. T57 (d) with Ptc in r", "A", ["Mo", "Ptc in r", "Pr_c in r", "Pc", "Pn_i"], "G")
implication("9. T57 (e) with PdT in r", "A", ["Mo", "PdT in r", "Mct"], "not G")
implication("10. a choice everywhere", "AB", ["H3_C by nature", "Pn_i", "some situation without contingent"], "not G")
implication("11. Reg and TP in r", "A", ["Reg", "TP in r"], "Uniq")
implication("11. Reg and PdT in r", "A", ["Reg", "PdT in r"], "Uniq")
implication("11. Reg_i and PdT in r", "A", ["Reg_i", "PdT in r"], "Uniq")
implication("11. Uniq gives Reg", "A", ["Uniq"], "Reg")
for t in (0, 1):
    implication(f"11. Reg({t}) gives Uniq_max({t})", "A", [f"Reg({t})"], f"Uniq_max({t})")
implication("12. k is inevitable", "A", [], "k is inevitable")
MUTANTS["12. k is inevitable"] = {
    "parts are the other contingents": lambda: run_implication("A", [], "k in the new sense is inevitable", True)}
implication("12. k exists", "A", ["k exists", "Pn_i", "Pc", "(b_L4)"], "G")
implication("13. KC gives KV in one situation", "E", ["KC", "choice known"], "KV in one situation")
implication("13. KV in one situation gives KV split", "E", ["KV in one situation"], "KV split")
implication("1. Nec: no foundation", "AB", ["Nec"], "no foundation")
no_model("1. Nec and a contingent: no model", "AB", ["Nec", "contingent"])
no_model("1. Nec, Pn_i and a choice: no model", "AB", ["Nec", "Pn_i", "some C in r"])
implication("P-16. H2_s gives an inevitable variable cause", "AB", ["G", "H2_s in r", "contingent"], "inevitable variable cause")
implication("P-8. what is aimed at has a cause", "BE", [], "what is aimed at has a cause")
MUTANTS["P-8. what is aimed at has a cause"] = {
    "D31, limit 1": with_limit("aims at effects", "BE", [], "what is aimed at has a cause")}
implication("P-8. no necessary has a design", "BE", [], "no necessary has a design")
MUTANTS["P-8. no necessary has a design"] = {
    "D31, limit 1": with_limit("aims at effects", "BE", [], "no necessary has a design")}
implication("P-7. a chain is enough for a wide reading of D28", "AB", ["G", "H2_s in r", "contingent"], "a necessary varies through a chain")
equivalent("P-2. Cnst and non-H3_V", "AB", ([], []), "Cnst", "non-H3_V")
implication("P-16. Cnst gives ChV", "AB", ["Cnst"], "ChV")
implication("P-16. GI_C and ChV give Cnst", "AB", ["GI_C", "ChV"], "Cnst")
for w in "CKF":
    implication(f"P-13. GP_{w} and Uniq", SPAN[w], [f"GP_{w}", "Uniq"], f"H3_{w}")
implication("P-14. Has gives dep_F", "BE", ["Has"], "dep_F")
no_model("P-17. T55 (a) with Or_K: no model", "AB", ["some K in r", "Or_K in r", "dep_K", "(b)"])
no_model("P-17. T55 (a) with Tr_K and (b_fin): no model", "AB", ["some K in r", "Tr_K in r", "dep_K", "(b_fin)"])
for p in ("Uniq", "H2_d", "H2_s", "H2_u,d", "H2_u,s", "Cnst", "ChV", "ChT", "Has_c", "Reg", "Uniq_max", "Uniq_f(0)"):
    implication(f"P-19. {p} follows from not G", "A" if WORDS[p] != "F" else "BE", ["not G"], p)
implication("P-20. H2_s from the premises of L7", "AB", FIN, "H2_s")
plain("the only necessary being is A in r", lambda m: len(m.nec) == 1 and m.nec <= QUALITY["A"](m, 0), "A")
implication("P-20. H3_KC", "AB", ["Conn in r", "some A in r", "Or_A in r"] + FIN, "the only necessary being is A in r", ("(b)",))
implication("P-21. not Reg gives Plur", "A", ["not Reg"], "Plur")
implication("P-24. Uniq gives Uniq_f", "AB", ["Uniq"], "Uniq_f(0)")


def read(text):
    fields = [f.strip() for f in text.split(";")]
    names, doms = [], [frozenset(d.split()) for d in fields[0].split("/")]
    k = len(doms)
    raw = {}
    for f in fields[1:]:
        tag, body = f.split(":", 1)
        raw[tag.strip()] = [tuple(tuple(p.split(">")) for p in b.split()) for b in (body.split("/") + [""] * k)[:k]]
    for d in doms:
        names += sorted(d)
    for e in raw.values():
        for b in e:
            for p in b:
                names += p
    names = list(dict.fromkeys(names))
    num = {a: i for i, a in enumerate(names)}
    code = lambda e: tuple(frozenset(tuple(num[a] for a in p) for p in b) for b in e)
    empty = [()] * k
    m = Model(len(names), [frozenset(num[a] for a in d) for d in doms], list(code(raw.get("cause", empty))))
    words = {w: code(raw.get(w, empty)) for w in "ACFP"}
    words["K"] = tuple(frozenset(p[0] for p in b) for b in code(raw.get("K", empty)))
    for s in m.k:
        for w in "ACF":
            assert words[w][s] <= frozenset().union(*options(m, w, s)), text
        order = words["P"][s]
        assert words["K"][s] <= m.doms[s] and all(y in m.doms[s] and x in m.doms[s] for y, x in order), text
        assert CLOSED(order) == order and all(y != x for y, x in order), text
    return m.with_words(words)


def value(m, wanted):
    return not H[wanted[1:]](m) if wanted[0] == "~" else H[wanted](m)


def written(name, rows):
    def run(spoil=None):
        bad = []
        for i, (text, wanted) in enumerate(rows):
            m = read(text)
            wanted = wanted.split(", ")
            if spoil == i:
                last = wanted[-1]
                wanted = wanted[:-1] + [last[1:] if last[0] == "~" else "~" + last]
            bad += [(text, w) for w in wanted if not value(m, w)]
        return len(rows), len(bad), str(bad[:2]) if bad else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"line {i}": (lambda i=i: run(i)) for i in range(len(rows))}


N = "g c / g ; cause: g>c"
END = "Pr_c, Pc, (b), Pn_i, "
written("2. a finite witness, (b) false and (b_fin) true", [
    ("p q1 q2 / p ; cause: p>q1 p>q2 q1>q2 q2>q1 ; K: q1 q2",
     "some K in r, Or_K in r, Ex_K in r, dep_K, Pr_c, Pc, (b_fin), Pn_i, ~(b), ~Tr_K in r, ~GP_K"),
    ("p q1 q2 / p / p q1 q2 ; cause: p>q1 p>q2 q1>q2 q2>q1 / / p>q1 p>q2 ; C: q1>q2 q2>q1 ; A: q1>q2 q2>q1 ; K: q1 q2",
     "some A in r, Or_A in r, Ex_A in r, Pr_c, Pc, (b_fin), Conn in r, Pn_i, ~(b), ~GP_A in r")])
written("3. the three forms are distinct", [
    ("g p c / g ; cause: g>p g>c p>c ; K: g c", "Ex_K in r, Or_K in r, ~Tr_K in r"),
    ("g p c / g ; cause: g>p p>c ; K: g c", "Or_K in r, ~Ex_K in r, ~Tr_K in r"),
    (N + " ; K: c", "~Or_K in r")])
written("3. what holds in r only", [
    ("g c / g d e ; cause: g>c", "Conn in r, ~Conn"),
    ("g / g c ; cause: / g>c ; K: / g", "G, dep_K in r, ~dep_K, ~GI_K"),
    ("g / g c ; cause: / g>c ; C: / g>c", "G, dep_C in r, ~dep_C, ~GI_C"),
    ("g / g c ; cause: / g>c ; F: / g>c", "G, dep_F in r, ~dep_F, ~GI_F")])
written("4. Pr_c is needed everywhere", [
    ("g / g c ; K: / c", "Pr_c in r, Pc, Pn_i, no necessary K, ~dep_K, ~Pr_c"),
    ("a b / d ; cause: a>b b>a ; K: / d", "E1, Pr_c in r, Pc, Pn_i, not dep_K, ~Pr_c, ~G"),
    ("a ; K: a", "Pr_c, Pc, Pn_i, ~dep_K, ~no necessary K")])
written("4. Tr_K and Sav are not GP_K", [
    ("g h c / g h ; cause: h>c ; K: g c", "some K in r, GP_K, ~Tr_K in r"), (N + " ; K: / g", "GP_K, ~some K in r")])
written("5. not dep_K towards GP_K", [
    ("a ; K: a", "not dep_K, " + END + "GP_K"), (N, END + "~not dep_K, ~GP_K"),
    ("c / ; K: c", "not dep_K, Pc, (b), Pn_i, ~Pr_c, ~GP_K, ~G"),
    ("z / z ; cause: / y>z ; K: z", "not dep_K, Pr_c, (b), Pn_i, ~Pc, ~GP_K, ~G"),
    ("z u / z u ; cause: z>u / u>z ; K: z", "not dep_K, Pr_c, Pc, (b), ~Pn_i, ~GP_K, ~G")])
written("5. not Cnst_i towards G", [
    (N, "not Cnst_i, Pn_i, Pc, (b_L4), G"), ("a /", "Pn_i, Pc, (b_L4), ~not Cnst_i, ~G"),
    ("z c / z ; cause: z>c / y>z", "not Cnst_i, Pn_i, (b_L4), ~Pc, ~G"),
    ("z y c / z y ; cause: z>y y>z z>c / z>y y>z", "not Cnst_i, Pn_i, Pc, ~(b_L4), ~G"),
    ("z u / z u ; cause: z>u / u>z", "not Cnst_i, Pc, (b_L4), ~Pn_i, ~G")])
SHAPES = {"C": ("some C in r", "Or_C in r", "GP_C"), "F": ("some F in r", "Or_F in r", "GP_F"),
          "A": ("some A in r", "Or_A in r", "GP_A in r")}
for w, (some, up, goal) in SHAPES.items():
    also = lambda pairs, w=w: f" ; {w}: {pairs}"
    written(f"6. ascent for {w}, common model and witnesses", [
        (N + also("g>c"), f"{some}, {up}, {END}{goal}"), (N, f"{up}, {END}~{some}, ~{goal}"),
        ("g w c / g w ; cause: g>w w>c / g>w" + also("w>c"), f"{some}, {END}~{up}, ~{goal}"),
        ("v c / v / ; cause: v>c" + also("v>c"), f"{some}, {up}, Pc, (b), Pn_i, ~Pr_c, ~{goal}, ~G"),
        ("z c / z ; cause: z>c / y>z" + also("z>c"), f"{some}, {up}, Pr_c, (b), Pn_i, ~Pc, ~{goal}, ~G"),
        ("z u c / z u ; cause: z>u u>c / u>z" + also("z>u u>c"), f"{some}, {up}, Pr_c, Pc, (b), ~Pn_i, ~{goal}, ~G")])
written("6. dep_C and dep_F, models and witnesses", [
    (N, "G, dep_C, GI_C, dep_F, GI_F"), ("a /", "dep_C, dep_F, ~G"), (N + " ; C: g>c ; F: g>c", "G, ~dep_C, ~GI_C, ~dep_F, ~GI_F"),
    ("g c d / g ; cause: g>c c>d ; F: c>d", "G, dep_F, GI_F, ~Has"), (N, "G, dep_C, ~Cnst"),
    ("a b / ; cause: a>b ; F: a>b", "~G, ~dep_F")])
written("6. ChT, common model and witnesses", [
    (N + " ; C: g>c", "G, H2_s, contingent, ChT, GP_C"), ("a /", "H2_s, contingent, ChT, ~G, ~GP_C"),
    ("g v / g", "G, contingent, ChT, ~H2_s, ~GP_C"), ("a", "G, H2_s, ChT, ~contingent, ~GP_C"),
    (N, "G, H2_s, contingent, ~ChT, ~GP_C"),
    ("g w c / g w ; cause: g>w w>c / g>w", "G, H2_s, contingent, ChV, ~ChT, ~GP_C")])
written("7. Plur, common model and witnesses", [
    ("g h c d / g h ; cause: g>c h>d", "G, H2_s, Sep, Plur"), ("g c d / g ; cause: g>c g>d", "G, H2_s, ~Sep, ~Plur"),
    ("c d /", "H2_s, Sep, ~G, ~Plur"), ("g c d / g", "G, Sep, ~H2_s, ~Plur")])
written("7. GP_K by H2_s, common model and witnesses", [
    (N + " ; K: g c", "G, H2_s, Tr_K, a contingent K in r, GP_K in r"), ("c / ; K: c", "H2_s, Tr_K, a contingent K in r, ~G, ~GP_K"),
    ("g v / g ; K: v", "G, Tr_K, a contingent K in r, ~H2_s, ~GP_K"),
    (N + " ; K: c", "G, H2_s, a contingent K in r, ~Tr_K, ~GP_K"), (N, "G, H2_s, Tr_K, ~a contingent K in r, ~GP_K")])
W = "g w c / g ; cause: g>w w>c"
written("7. GP_F by H2_s, common model and witnesses", [
    (W + " ; F: w>c g>w", "G, H2_s, Tr_F, a contingent F in r, GP_F in r"),
    ("c d / ; cause: c>d ; F: c>d", "H2_s, Tr_F, a contingent F in r, ~G, ~GP_F"),
    ("g c d / g ; cause: c>d ; F: c>d", "G, Tr_F, a contingent F in r, ~H2_s, ~GP_F"),
    (W + " ; F: w>c", "G, H2_s, a contingent F in r, ~Tr_F, ~GP_F"), (N, "G, H2_s, Tr_F, ~a contingent F in r, ~GP_F")])
written("7. under H2_s, Or_K does not do", [
    ("g h c / g h ; cause: g>c h>c ; K: c h", "G, H2_s, Or_K in r, a contingent K in r, GP_K, ~Tr_K in r"),
    ("g p c / g ; cause: g>p g>c p>c c>p ; K: p c", "G, H2_s, Or_K in r, a contingent K in r, ~(b), ~GP_K")])
written("8. H3_C, common model and witnesses", [
    ("g h c / g h ; cause: g>c h>c ; C: g>c h>c", "H2_u,d, contingent, ChV, H3_C, ~Uniq, G"),
    ("g h c / g h ; cause: g>c ; C: g>c", "contingent, ChV, H2_d, ~H2_u,d, ~H3_C"),
    ("a", "H2_u,d, ChV, ~contingent, ~H3_C"), (N, "H2_u,d, contingent, ~ChV, ~H3_C")])
written("8. T51 (e), a witness for each premise", [
    (N, "contingent, Pr_c, Pc, (b), ~Cnst_i"), ("a", "Cnst_i, Pr_c, Pc, (b), ~contingent"),
    ("a /", "Cnst_i, contingent, Pc, (b), ~Pr_c"), ("x / ; cause: u>x", "Cnst_i, contingent, Pr_c, (b), ~Pc"),
    ("a b / ; cause: a>b b>a", "Cnst_i, contingent, Pr_c, Pc, ~(b)")])
NA5 = "Mo, PdT, "
written("9. Mo, PdT, Acyc towards G", [
    ("m a / m ; cause: m>a ; P: a>m", NA5 + END + "G, contingent"), (N, "PdT, " + END + "G"),
    ("m a / ; cause: m>a a>m ; P: a>m", NA5 + "Pr_c, Pc, Pn_i, ~(b), ~G"),
    ("m a / ; cause: m>a ; P: a>m", NA5 + "Pc, (b), Pn_i, ~Pr_c, ~G"),
    ("x / ; cause: u>x", NA5 + "Pr_c, (b), Pn_i, ~Pc, ~G"),
    ("z u / z u ; cause: z>u / u>z ; P: u>z / z>u", NA5 + "Pr_c, Pc, (b), ~Pn_i, ~G")])
written("9. Mo, PdT, TP, two things", [
    ("m a / ; cause: m>a a>m ; P: a>m", "Mo, PdT, TP, two things in r, ~(b), ~G"),
    ("g v / g", "PdT, TP, two things in r, ~Mo, G"), ("m g / g ; cause: g>m ; P: g>m", "Mo, TP, two things in r, ~PdT, G"),
    ("m a / m ; cause: m>a ; P: a>m", "Mo, PdT, two things in r, ~TP, G"), ("a", "Mo, PdT, TP, ~two things in r, G")])
PARTS = "two things in r, Mo, "
written("9. T57 (d), (e), models with parts", [
    ("m a / m ; cause: m>a ; P: a>m", PARTS + "Ptc, Pr_c, Pc, Pn_i, G"),
    ("m a / m a ; P: a>m / a>m", PARTS + "Ptc, Pr_c, Pc, Pn_i, G"),
    ("m a / ; cause: m>a ; P: a>m", PARTS + "Ptc, Pc, Pn_i, ~Pr_c, ~G"),
    ("m a / ; cause: m>a u>m ; P: a>m", PARTS + "Ptc, Pr_c, Pn_i, ~Pc, ~G"),
    ("m a / ; cause: m>a a>m ; P: a>m", PARTS + "Pr_c, Pc, Pn_i, ~Ptc, ~G"),
    ("z u / z u ; cause: z>u / u>z ; P: u>z / z>u", PARTS + "Ptc, Pr_c, Pc, ~Pn_i, ~G"),
    ("m a / ; cause: m>a ; P: a>m", PARTS + "PdT, Mct, ~G"), ("m a / m ; cause: m>a ; P: a>m", PARTS + "PdT, ~Mct, G")])
written("10. a choice everywhere, common model and witnesses", [
    ("a /", "H3_C by nature, Pn_i, some situation without contingent, ~G"),
    (N, "Pn_i, some situation without contingent, ~H3_C by nature, G"),
    ("g w u / g w u ; cause: g>w / g>u ; C: g>w / g>u", "H3_C by nature, some situation without contingent, ~Pn_i, G"),
    ("g c / g d ; cause: g>c / g>d ; C: g>c / g>d", "H3_C by nature, Pn_i, ~some situation without contingent, G")])
written("11. grouping", [
    (N, "Reg, TP, PdT, Reg_i, Uniq, G"), ("g m / g m ; P: g>m / g>m", "Reg, Reg_i, ~TP, ~PdT, ~Uniq"),
    ("g h / g h", "TP, PdT, ~Reg, ~Reg_i, ~Uniq"),
    ("g h t / g h t ; cause: g>t h>t / g>t h>t ; P: g>t h>t / g>t h>t", "Reg_i, TP, Pn_i, Pc, (b), ~Reg, Plur"),
    ("g h / g h ; P: g>h / h>g", "Reg(0), Reg(1), Uniq_max(0), Uniq_max(1), ~a necessary is a top everywhere, Plur")])
K12 = "k c / k ; P: c>k"
written("12. k towards G, common model and witnesses", [
    (K12 + " ; cause: k>c", "k exists, Pn_i, Pc, (b_L4), G"), ("a /", "Pn_i, Pc, (b_L4), ~k exists, ~G"),
    ("z u c / z u ; cause: z>u / u>z ; P: c>z", "k exists, Pc, (b_L4), ~Pn_i, ~G"),
    (K12 + " ; cause: / y>k", "k exists, Pn_i, (b_L4), ~Pc, ~G"),
    ("z y c / z y ; cause: z>y y>z / z>y y>z ; P: c>z", "k exists, Pn_i, Pc, ~(b_L4), ~G")])
written("12. the new sense of k", [
    ("k c / ; P: c>k", "k in the new sense, ~k exists, ~G"), (K12, "k in the new sense, k exists, G")])
KNOWS = "g c / g ; cause: g>c ; C: g>c"
written("13. KC and KV", [
    (KNOWS + " ; A: g>c ; K: g", "KC, KV in one situation, KV split"), (KNOWS + " ; K: g", "KV in one situation, ~KC"),
    (KNOWS + " ; K: / g", "KV split, ~KV in one situation, GP_KV, ~GP_KV in one situation"),
    ("g c / g ; cause: g>c ; F: g>c ; K: g", "KV in one situation, ~KC, ~GP_C"),
    ("a ; K: a", "GP_K, ~KV split"), ("g w / g w ; cause: g>w / g>w ; F: g>w", "GP_F, ~KV split")])
written("13. T52: the extended model lacks KC", [
    (KNOWS + " ; K: g ; F: g>c", END + "GP_KV in one situation, ~GP_A in r"),
    (KNOWS + " ; K: g ; F: g>c ; A: g>c", END + "GP_KV in one situation, GP_A in r"),
    (N, END + "~GP_KV split, ~GP_A in r")])
written("1. founded or not", [
    (N, "a foundation, G"), ("a", "G, Nec, Pn_i, no foundation"),
    (N, "G, Pn_i, H2_d, contingent, a foundation, ~Nec")])
written("P-6, P-24. Uniq_f", [
    ("g h c / g h ; cause: g>c", "Uniq_f(0), ~Uniq"),
    ("g h c d / g h c / g h ; cause: g>c h>d / g>c /", "Uniq_f(1), ~Uniq_f(0)")])
written("P-14. Has_c and Fdep", [
    ("g w / g w ; cause: g>w / g>w ; F: g>w", "Has_c, G, ~GI_F, ~dep_F")])
written("P-19. what Prov needs", [
    ("/", "Prov, Pc, (b), Pn_i, ~E1, ~G")])
written("P-22. constraint 9 for the readings", [
    ("a /", "E1, H3_K, non-H3_K, ~GP_K, ~GI_K"), (N + " ; C: g>c ; K: g ; F: g>c", "E1, H3_K, H3_C, H3_F, ~non-H3_K, ~GI_C, ~GI_F"),
    (N, "E1, GI_K, GI_C, GI_F, ~H3_K, ~H3_C, ~H3_F")])
written("P-12. T48 keeps the form everywhere", [
    ("g h c / g h d ; cause: g>c h>c / g>d h>d", "G, contingent, " + END + "H2_d, H2_u,d, Contact, Plur"),
    ("g h c / g h ; cause: g>c h>c", "Contact in r, H2_u,d, Plur, ~Contact")])
written("P-10. T56 and choosing in each situation", [
    ("g c e / g d ; cause: g>c g>e / g>d ; C: g>c / g>d", "G, H3_C by nature, Pn_i, a contingent everywhere, ~ChV")])
written("the necessitarian's common model", [
    ("g c d / g c / g ; cause: g>c c>d / g>c ; K: c / c ; C: c>d ; F: c>d",
     "G, contingent, H2_s, Pr_c, Pc, (b), Pn_i, dep_K, dep_C, dep_F, some K in r, ~Cnst_i, ~Tr_K, ~Tr_F, ~Has, GI_K, GI_C, GI_F")])
written("the theist's common model", [
    (N + " ; C: g>c ; A: g>c ; K: g", "G, Uniq, H2_s, Conn in r, some A in r, Or_A in r, " + END + "every necessary A")])
written("the two positions with Prov", [
    ("g w c / g w ; cause: g>w w>c / g>w ; F: w>c", "G, Prov, dep_F, GI_F")])


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   3. Tr_K gives Ex_K | count 248071 | failures 0
ok   3. Ex_K gives Or_K | count 302746 | failures 0
ok   3, 6. ascent with Or_K | count 2594 | failures 0
ok   3, 6. ascent with Or_C | count 94 | failures 0
ok   3, 6. ascent with Or_F | count 1104 | failures 0
ok   3, 6. ascent with Or_A | count 94 | failures 0
ok   2. ascent by Tr_K with (b_fin) | count 2606 | failures 0
ok   3. T49 (a) in r | count 13523 | failures 0
ok   3. T49 (b) in r | count 3292 | failures 0
ok   3. T49 (d) in r | count 214188 | failures 0
ok   3. T53 (a) in r | count 461 | failures 0
ok   3. T53 (c) in r, with Or_F | count 236 | failures 0
ok   P-19. Prov in r and E1 give G | count 1696 | failures 0
ok   4. dep_K and no necessary K, one way | count 266240 | failures 0
ok   4. dep_K and no necessary K, other way | count 4076 | failures 0
ok   5. not dep_K | count 4662 | failures 0
ok   5. not dep_K: a necessary K | count 4662 | failures 0
ok   6. G and dep_K | count 12224 | failures 0
ok   P-17. every necessary K, dep_K | count 254016 | failures 0
ok   4. dep_C and no necessary C, one way | count 62178 | failures 0
ok   4. dep_C and no necessary C, other way | count 363 | failures 0
ok   5. not dep_C | count 216 | failures 0
ok   5. not dep_C: a necessary C | count 216 | failures 0
ok   6. G and dep_C | count 2838 | failures 0
ok   P-17. every necessary C, dep_C | count 59340 | failures 0
ok   4. dep_F and no necessary F, one way | count 23428 | failures 0
ok   4. dep_F and no necessary F, other way | count 5154 | failures 0
ok   5. not dep_F | count 1526 | failures 0
ok   5. not dep_F: a necessary F | count 1526 | failures 0
ok   6. G and dep_F | count 1854 | failures 0
ok   P-17. every necessary F, dep_F | count 21574 | failures 0
ok   4. dep_K in r and no necessary K in r, one way | count 383248 | failures 0
ok   4. dep_K in r and no necessary K in r, other way | count 7082 | failures 0
ok   4. Conn in r and Uniq, one way | count 13523 | failures 0
ok   4. Conn in r and Uniq, other way | count 126 | failures 0
ok   4. Or_K in r and the necessary being knows in r, one way | count 2594 | failures 0
ok   4. Or_K in r and the necessary being knows in r, other way | count 1662 | failures 0
ok   5. not Cnst_i | count 180 | failures 0
ok   6. ChT under H2_s | count 349 | failures 0
ok   6. ChT and Pn_i | count 4313 | failures 0
ok   6. ChT and the end of L4 | count 674 | failures 0
ok   7. Plur | count 12 | failures 0
ok   7. GP_K by H2_s | count 1596 | failures 0
ok   7. GP_F by H2_s | count 3411 | failures 0
ok   7. G, Conn, Sav, Tr_K, all in r | count 14694 | failures 0
ok   8. H3_C by H2_u direct | count 21652 | failures 0
ok   8. T51 (e): no model | count 16354 | failures 0
ok   9. Mo, PdT, Acyc give G | count 1821 | failures 0
ok   9. PdT and Acyc give Ptc | count 233410 | failures 0
ok   9. Mo, PdT, TP, two things | count 5 | failures 0
ok   9. the same with Acyc: no model | count 15625 | failures 0
ok   9. T57 (d) with Ptc in r | count 4062 | failures 0
ok   9. T57 (e) with PdT in r | count 8892 | failures 0
ok   10. a choice everywhere | count 2518 | failures 0
ok   11. Reg and TP in r | count 696525 | failures 0
ok   11. Reg and PdT in r | count 696525 | failures 0
ok   11. Reg_i and PdT in r | count 236265 | failures 0
ok   11. Uniq gives Reg | count 1867128 | failures 0
ok   11. Reg(0) gives Uniq_max(0) | count 1878465 | failures 0
ok   11. Reg(1) gives Uniq_max(1) | count 1878465 | failures 0
ok   12. k is inevitable | count 1885129 | failures 0
ok   12. k exists | count 768 | failures 0
ok   13. KC gives KV in one situation | count 3104 | failures 0
ok   13. KV in one situation gives KV split | count 9893 | failures 0
ok   1. Nec: no foundation | count 4994 | failures 0
ok   1. Nec and a contingent: no model | count 16354 | failures 0
ok   1. Nec, Pn_i and a choice: no model | count 16354 | failures 0
ok   P-16. H2_s gives an inevitable variable cause | count 331 | failures 0
ok   P-8. what is aimed at has a cause | count 18252 | failures 0
ok   P-8. no necessary has a design | count 18252 | failures 0
ok   P-7. a chain is enough for a wide reading of D28 | count 331 | failures 0
ok   P-2. Cnst and non-H3_V, one way | count 14968 | failures 0
ok   P-2. Cnst and non-H3_V, other way | count 14968 | failures 0
ok   P-16. Cnst gives ChV | count 83814 | failures 0
ok   P-16. GI_C and ChV give Cnst | count 768 | failures 0
ok   P-13. GP_C and Uniq | count 3864 | failures 0
ok   P-13. GP_K and Uniq | count 54999 | failures 0
ok   P-13. GP_F and Uniq | count 10313 | failures 0
ok   P-14. Has gives dep_F | count 810 | failures 0
ok   P-17. T55 (a) with Or_K: no model | count 16354 | failures 0
ok   P-17. T55 (a) with Tr_K and (b_fin): no model | count 16354 | failures 0
ok   P-19. Uniq follows from not G | count 13824 | failures 0
ok   P-19. H2_d follows from not G | count 13824 | failures 0
ok   P-19. H2_s follows from not G | count 13824 | failures 0
ok   P-19. H2_u,d follows from not G | count 13824 | failures 0
ok   P-19. H2_u,s follows from not G | count 13824 | failures 0
ok   P-19. Cnst follows from not G | count 13824 | failures 0
ok   P-19. ChV follows from not G | count 81362 | failures 0
ok   P-19. ChT follows from not G | count 81362 | failures 0
ok   P-19. Has_c follows from not G | count 18094 | failures 0
ok   P-19. Reg follows from not G | count 1578768 | failures 0
ok   P-19. Uniq_max follows from not G | count 1578768 | failures 0
ok   P-19. Uniq_f(0) follows from not G | count 13824 | failures 0
ok   P-20. H2_s from the premises of L7 | count 158 | failures 0
ok   P-20. H3_KC | count 79 | failures 0
ok   P-21. not Reg gives Plur | count 6664 | failures 0
ok   P-24. Uniq gives Uniq_f | count 16280 | failures 0
ok   2. a finite witness, (b) false and (b_fin) true | count 2 | failures 0
ok   3. the three forms are distinct | count 3 | failures 0
ok   3. what holds in r only | count 4 | failures 0
ok   4. Pr_c is needed everywhere | count 3 | failures 0
ok   4. Tr_K and Sav are not GP_K | count 2 | failures 0
ok   5. not dep_K towards GP_K | count 5 | failures 0
ok   5. not Cnst_i towards G | count 5 | failures 0
ok   6. ascent for C, common model and witnesses | count 6 | failures 0
ok   6. ascent for F, common model and witnesses | count 6 | failures 0
ok   6. ascent for A, common model and witnesses | count 6 | failures 0
ok   6. dep_C and dep_F, models and witnesses | count 6 | failures 0
ok   6. ChT, common model and witnesses | count 6 | failures 0
ok   7. Plur, common model and witnesses | count 4 | failures 0
ok   7. GP_K by H2_s, common model and witnesses | count 5 | failures 0
ok   7. GP_F by H2_s, common model and witnesses | count 5 | failures 0
ok   7. under H2_s, Or_K does not do | count 2 | failures 0
ok   8. H3_C, common model and witnesses | count 4 | failures 0
ok   8. T51 (e), a witness for each premise | count 5 | failures 0
ok   9. Mo, PdT, Acyc towards G | count 6 | failures 0
ok   9. T57 (d), (e), models with parts | count 8 | failures 0
ok   10. a choice everywhere, common model and witnesses | count 4 | failures 0
ok   11. grouping | count 5 | failures 0
ok   12. k towards G, common model and witnesses | count 5 | failures 0
ok   12. the new sense of k | count 2 | failures 0
ok   13. KC and KV | count 6 | failures 0
ok   13. T52: the extended model lacks KC | count 3 | failures 0
ok   1. founded or not | count 3 | failures 0
ok   P-6, P-24. Uniq_f | count 2 | failures 0
ok   P-14. Has_c and Fdep | count 1 | failures 0
ok   P-19. what Prov needs | count 1 | failures 0
ok   P-22. constraint 9 for the readings | count 3 | failures 0
ok   P-12. T48 keeps the form everywhere | count 2 | failures 0
ok   P-10. T56 and choosing in each situation | count 1 | failures 0
ok   the necessitarian's common model | count 1 | failures 0
ok   the theist's common model | count 1 | failures 0
ok   the two positions with Prov | count 1 | failures 0
checks: 133 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [3. Tr_K gives Ex_K | Tr_K in r]
exit=1 fails [3. Ex_K gives Or_K | Ex_K in r]
exit=1 fails [3, 6. ascent with Or_K | some K in r]
exit=1 fails [3, 6. ascent with Or_K | Or_K in r]
exit=1 fails [3, 6. ascent with Or_K | Pr_c]
exit=1 fails [3, 6. ascent with Or_K | Pc]
exit=1 fails [3, 6. ascent with Or_K | (b)]
exit=1 fails [3, 6. ascent with Or_K | Pn_i]
exit=1 fails [3, 6. ascent with Or_C | some C in r]
exit=1 fails [3, 6. ascent with Or_C | Or_C in r]
exit=1 fails [3, 6. ascent with Or_C | Pr_c]
exit=1 fails [3, 6. ascent with Or_C | Pc]
exit=1 fails [3, 6. ascent with Or_C | (b)]
exit=1 fails [3, 6. ascent with Or_C | Pn_i]
exit=1 fails [3, 6. ascent with Or_F | some F in r]
exit=1 fails [3, 6. ascent with Or_F | Or_F in r]
exit=1 fails [3, 6. ascent with Or_F | Pr_c]
exit=1 fails [3, 6. ascent with Or_F | Pc]
exit=1 fails [3, 6. ascent with Or_F | (b)]
exit=1 fails [3, 6. ascent with Or_F | Pn_i]
exit=1 fails [3, 6. ascent with Or_A | some A in r]
exit=1 fails [3, 6. ascent with Or_A | Or_A in r]
exit=1 fails [3, 6. ascent with Or_A | Pr_c]
exit=1 fails [3, 6. ascent with Or_A | Pc]
exit=1 fails [3, 6. ascent with Or_A | (b)]
exit=1 fails [3, 6. ascent with Or_A | Pn_i]
exit=1 fails [2. ascent by Tr_K with (b_fin) | some K in r]
exit=1 fails [2. ascent by Tr_K with (b_fin) | Tr_K in r]
exit=1 fails [2. ascent by Tr_K with (b_fin) | Pr_c]
exit=1 fails [2. ascent by Tr_K with (b_fin) | Pc]
exit=1 fails [2. ascent by Tr_K with (b_fin) | (b_fin)]
exit=1 fails [2. ascent by Tr_K with (b_fin) | Pn_i]
exit=1 fails [3. T49 (a) in r | Conn in r]
exit=1 fails [3. T49 (b) in r | H2_u,d in r]
exit=1 fails [3. T49 (b) in r | Uc in r]
exit=1 fails [3. T49 (b) in r | contingent]
exit=1 fails [3. T49 (d) in r | Mo]
exit=1 fails [3. T49 (d) in r | PdT in r]
exit=1 fails [3. T53 (a) in r | G]
exit=1 fails [3. T53 (a) in r | H2_d in r]
exit=1 fails [3. T53 (a) in r | contingent]
exit=1 fails [3. T53 (a) in r | ChV in r]
exit=1 fails [3. T53 (c) in r, with Or_F | Prov in r]
exit=1 fails [3. T53 (c) in r, with Or_F | contingent]
exit=1 fails [3. T53 (c) in r, with Or_F | Or_F in r]
exit=1 fails [3. T53 (c) in r, with Or_F | Pc]
exit=1 fails [3. T53 (c) in r, with Or_F | (b)]
exit=1 fails [3. T53 (c) in r, with Or_F | Pn_i]
exit=1 fails [P-19. Prov in r and E1 give G | E1]
exit=1 fails [P-19. Prov in r and E1 give G | Prov in r]
exit=1 fails [P-19. Prov in r and E1 give G | Pc]
exit=1 fails [P-19. Prov in r and E1 give G | (b)]
exit=1 fails [P-19. Prov in r and E1 give G | Pn_i]
exit=1 fails [4. dep_K and no necessary K, one way | dep_K]
exit=1 fails [4. dep_K and no necessary K, other way | Pr_c]
exit=1 fails [4. dep_K and no necessary K, other way | Pc]
exit=1 fails [4. dep_K and no necessary K, other way | Pn_i]
exit=1 fails [4. dep_K and no necessary K, other way | no necessary K]
exit=1 fails [5. not dep_K | not dep_K]
exit=1 fails [5. not dep_K | Pr_c]
exit=1 fails [5. not dep_K | Pc]
exit=1 fails [5. not dep_K | Pn_i]
exit=1 fails [5. not dep_K: a necessary K | not dep_K]
exit=1 fails [5. not dep_K: a necessary K | Pr_c]
exit=1 fails [5. not dep_K: a necessary K | Pc]
exit=1 fails [5. not dep_K: a necessary K | Pn_i]
exit=1 fails [6. G and dep_K | G]
exit=1 fails [6. G and dep_K | dep_K]
exit=1 fails [P-17. every necessary K, dep_K | every necessary K]
exit=1 fails [P-17. every necessary K, dep_K | dep_K]
exit=1 fails [4. dep_C and no necessary C, one way | dep_C]
exit=1 fails [4. dep_C and no necessary C, other way | Pr_c]
exit=1 fails [4. dep_C and no necessary C, other way | Pc]
exit=1 fails [4. dep_C and no necessary C, other way | Pn_i]
exit=1 fails [4. dep_C and no necessary C, other way | no necessary C]
exit=1 fails [5. not dep_C | not dep_C]
exit=1 fails [5. not dep_C | Pr_c]
exit=1 fails [5. not dep_C | Pc]
exit=1 fails [5. not dep_C | Pn_i]
exit=1 fails [5. not dep_C: a necessary C | not dep_C]
exit=1 fails [5. not dep_C: a necessary C | Pr_c]
exit=1 fails [5. not dep_C: a necessary C | Pc]
exit=1 fails [5. not dep_C: a necessary C | Pn_i]
exit=1 fails [6. G and dep_C | G]
exit=1 fails [6. G and dep_C | dep_C]
exit=1 fails [P-17. every necessary C, dep_C | every necessary C]
exit=1 fails [P-17. every necessary C, dep_C | dep_C]
exit=1 fails [4. dep_F and no necessary F, one way | dep_F]
exit=1 fails [4. dep_F and no necessary F, other way | Pr_c]
exit=1 fails [4. dep_F and no necessary F, other way | Pc]
exit=1 fails [4. dep_F and no necessary F, other way | Pn_i]
exit=1 fails [4. dep_F and no necessary F, other way | no necessary F]
exit=1 fails [5. not dep_F | not dep_F]
exit=1 fails [5. not dep_F | Pr_c]
exit=1 fails [5. not dep_F | Pc]
exit=1 fails [5. not dep_F | Pn_i]
exit=1 fails [5. not dep_F: a necessary F | not dep_F]
exit=1 fails [5. not dep_F: a necessary F | Pr_c]
exit=1 fails [5. not dep_F: a necessary F | Pc]
exit=1 fails [5. not dep_F: a necessary F | Pn_i]
exit=1 fails [6. G and dep_F | G]
exit=1 fails [6. G and dep_F | dep_F]
exit=1 fails [P-17. every necessary F, dep_F | every necessary F]
exit=1 fails [P-17. every necessary F, dep_F | dep_F]
exit=1 fails [4. dep_K in r and no necessary K in r, one way | dep_K in r]
exit=1 fails [4. dep_K in r and no necessary K in r, other way | Pr_c in r]
exit=1 fails [4. dep_K in r and no necessary K in r, other way | Pc]
exit=1 fails [4. dep_K in r and no necessary K in r, other way | Pn_i]
exit=1 fails [4. dep_K in r and no necessary K in r, other way | no necessary K in r]
exit=1 fails [4. Conn in r and Uniq, one way | Conn in r]
exit=1 fails [4. Conn in r and Uniq, other way | Pr_c]
exit=1 fails [4. Conn in r and Uniq, other way | Pc]
exit=1 fails [4. Conn in r and Uniq, other way | (b)]
exit=1 fails [4. Conn in r and Uniq, other way | Pn_i]
exit=1 fails [4. Conn in r and Uniq, other way | Uniq]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | some K in r]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | Pr_c]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | Pc]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | (b)]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | Pn_i]
exit=1 fails [4. Or_K in r and the necessary being knows in r, one way | Or_K in r]
exit=1 fails [4. Or_K in r and the necessary being knows in r, other way | Uniq]
exit=1 fails [4. Or_K in r and the necessary being knows in r, other way | Pr_c]
exit=1 fails [4. Or_K in r and the necessary being knows in r, other way | Pc]
exit=1 fails [4. Or_K in r and the necessary being knows in r, other way | Pn_i]
exit=1 fails [4. Or_K in r and the necessary being knows in r, other way | GP_K in r]
exit=1 fails [5. not Cnst_i | not Cnst_i]
exit=1 fails [5. not Cnst_i | Pn_i]
exit=1 fails [5. not Cnst_i | Pc]
exit=1 fails [5. not Cnst_i | (b_L4)]
exit=1 fails [6. ChT under H2_s | G]
exit=1 fails [6. ChT under H2_s | H2_s in r]
exit=1 fails [6. ChT under H2_s | contingent]
exit=1 fails [6. ChT under H2_s | ChT]
exit=1 fails [6. ChT and Pn_i | ChT]
exit=1 fails [6. ChT and Pn_i | Pn_i]
exit=1 fails [6. ChT and the end of L4 | ChT]
exit=1 fails [6. ChT and the end of L4 | Pn_i]
exit=1 fails [6. ChT and the end of L4 | Pc]
exit=1 fails [6. ChT and the end of L4 | (b_L4)]
exit=1 fails [7. Plur | G]
exit=1 fails [7. Plur | H2_s in r]
exit=1 fails [7. Plur | Sep]
exit=1 fails [7. GP_K by H2_s | G]
exit=1 fails [7. GP_K by H2_s | H2_s in r]
exit=1 fails [7. GP_K by H2_s | Tr_K in r]
exit=1 fails [7. GP_K by H2_s | a contingent K in r]
exit=1 fails [7. GP_F by H2_s | G]
exit=1 fails [7. GP_F by H2_s | H2_s in r]
exit=1 fails [7. GP_F by H2_s | Tr_F in r]
exit=1 fails [7. GP_F by H2_s | a contingent F in r]
exit=1 fails [7. G, Conn, Sav, Tr_K, all in r | G]
exit=1 fails [7. G, Conn, Sav, Tr_K, all in r | Conn in r]
exit=1 fails [7. G, Conn, Sav, Tr_K, all in r | some K in r]
exit=1 fails [7. G, Conn, Sav, Tr_K, all in r | Tr_K in r]
exit=1 fails [8. H3_C by H2_u direct | H2_u,d in r]
exit=1 fails [8. H3_C by H2_u direct | contingent]
exit=1 fails [8. H3_C by H2_u direct | ChV in r]
exit=1 fails [8. T51 (e): no model | Cnst_i]
exit=1 fails [8. T51 (e): no model | contingent]
exit=1 fails [8. T51 (e): no model | Pr_c in r]
exit=1 fails [8. T51 (e): no model | Pc in r]
exit=1 fails [8. T51 (e): no model | (b) in r]
exit=1 fails [9. Mo, PdT, Acyc give G | Mo]
exit=1 fails [9. Mo, PdT, Acyc give G | (b) in r]
exit=1 fails [9. Mo, PdT, Acyc give G | Pr_c in r]
exit=1 fails [9. Mo, PdT, Acyc give G | Pc]
exit=1 fails [9. Mo, PdT, Acyc give G | Pn_i]
exit=1 fails [9. PdT and Acyc give Ptc | PdT in r]
exit=1 fails [9. PdT and Acyc give Ptc | (b) in r]
exit=1 fails [9. Mo, PdT, TP, two things | line 0]
exit=1 fails [9. Mo, PdT, TP, two things | line 1]
exit=1 fails [9. Mo, PdT, TP, two things | line 2]
exit=1 fails [9. Mo, PdT, TP, two things | line 3]
exit=1 fails [9. Mo, PdT, TP, two things | line 4]
exit=1 fails [9. the same with Acyc: no model | Mo]
exit=1 fails [9. the same with Acyc: no model | PdT in r]
exit=1 fails [9. the same with Acyc: no model | TP in r]
exit=1 fails [9. the same with Acyc: no model | two things in r]
exit=1 fails [9. the same with Acyc: no model | (b) in r]
exit=1 fails [9. T57 (d) with Ptc in r | Mo]
exit=1 fails [9. T57 (d) with Ptc in r | Ptc in r]
exit=1 fails [9. T57 (d) with Ptc in r | Pr_c in r]
exit=1 fails [9. T57 (d) with Ptc in r | Pc]
exit=1 fails [9. T57 (d) with Ptc in r | Pn_i]
exit=1 fails [9. T57 (e) with PdT in r | Mo]
exit=1 fails [9. T57 (e) with PdT in r | PdT in r]
exit=1 fails [9. T57 (e) with PdT in r | Mct]
exit=1 fails [10. a choice everywhere | H3_C by nature]
exit=1 fails [10. a choice everywhere | Pn_i]
exit=1 fails [10. a choice everywhere | some situation without contingent]
exit=1 fails [11. Reg and TP in r | Reg]
exit=1 fails [11. Reg and TP in r | TP in r]
exit=1 fails [11. Reg and PdT in r | Reg]
exit=1 fails [11. Reg and PdT in r | PdT in r]
exit=1 fails [11. Reg_i and PdT in r | Reg_i]
exit=1 fails [11. Reg_i and PdT in r | PdT in r]
exit=1 fails [11. Uniq gives Reg | Uniq]
exit=1 fails [11. Reg(0) gives Uniq_max(0) | Reg(0)]
exit=1 fails [11. Reg(1) gives Uniq_max(1) | Reg(1)]
exit=1 fails [12. k is inevitable | parts are the other contingents]
exit=1 fails [12. k exists | k exists]
exit=1 fails [12. k exists | Pn_i]
exit=1 fails [12. k exists | Pc]
exit=1 fails [12. k exists | (b_L4)]
exit=1 fails [13. KC gives KV in one situation | KC]
exit=1 fails [13. KC gives KV in one situation | choice known]
exit=1 fails [13. KV in one situation gives KV split | KV in one situation]
exit=1 fails [1. Nec: no foundation | Nec]
exit=1 fails [1. Nec and a contingent: no model | Nec]
exit=1 fails [1. Nec and a contingent: no model | contingent]
exit=1 fails [1. Nec, Pn_i and a choice: no model | Nec]
exit=1 fails [1. Nec, Pn_i and a choice: no model | Pn_i]
exit=1 fails [1. Nec, Pn_i and a choice: no model | some C in r]
exit=1 fails [P-16. H2_s gives an inevitable variable cause | G]
exit=1 fails [P-16. H2_s gives an inevitable variable cause | H2_s in r]
exit=1 fails [P-16. H2_s gives an inevitable variable cause | contingent]
exit=1 fails [P-8. what is aimed at has a cause | D31, limit 1]
exit=1 fails [P-8. no necessary has a design | D31, limit 1]
exit=1 fails [P-7. a chain is enough for a wide reading of D28 | G]
exit=1 fails [P-7. a chain is enough for a wide reading of D28 | H2_s in r]
exit=1 fails [P-7. a chain is enough for a wide reading of D28 | contingent]
exit=1 fails [P-2. Cnst and non-H3_V, one way | Cnst]
exit=1 fails [P-2. Cnst and non-H3_V, other way | non-H3_V]
exit=1 fails [P-16. Cnst gives ChV | Cnst]
exit=1 fails [P-16. GI_C and ChV give Cnst | GI_C]
exit=1 fails [P-16. GI_C and ChV give Cnst | ChV]
exit=1 fails [P-13. GP_C and Uniq | GP_C]
exit=1 fails [P-13. GP_C and Uniq | Uniq]
exit=1 fails [P-13. GP_K and Uniq | GP_K]
exit=1 fails [P-13. GP_K and Uniq | Uniq]
exit=1 fails [P-13. GP_F and Uniq | GP_F]
exit=1 fails [P-13. GP_F and Uniq | Uniq]
exit=1 fails [P-14. Has gives dep_F | Has]
exit=1 fails [P-17. T55 (a) with Or_K: no model | some K in r]
exit=1 fails [P-17. T55 (a) with Or_K: no model | Or_K in r]
exit=1 fails [P-17. T55 (a) with Or_K: no model | dep_K]
exit=1 fails [P-17. T55 (a) with Or_K: no model | (b)]
exit=1 fails [P-17. T55 (a) with Tr_K and (b_fin): no model | some K in r]
exit=1 fails [P-17. T55 (a) with Tr_K and (b_fin): no model | Tr_K in r]
exit=1 fails [P-17. T55 (a) with Tr_K and (b_fin): no model | dep_K]
exit=1 fails [P-17. T55 (a) with Tr_K and (b_fin): no model | (b_fin)]
exit=1 fails [P-19. Uniq follows from not G | not G]
exit=1 fails [P-19. H2_d follows from not G | not G]
exit=1 fails [P-19. H2_s follows from not G | not G]
exit=1 fails [P-19. H2_u,d follows from not G | not G]
exit=1 fails [P-19. H2_u,s follows from not G | not G]
exit=1 fails [P-19. Cnst follows from not G | not G]
exit=1 fails [P-19. ChV follows from not G | not G]
exit=1 fails [P-19. ChT follows from not G | not G]
exit=1 fails [P-19. Has_c follows from not G | not G]
exit=1 fails [P-19. Reg follows from not G | not G]
exit=1 fails [P-19. Uniq_max follows from not G | not G]
exit=1 fails [P-19. Uniq_f(0) follows from not G | not G]
exit=1 fails [P-20. H2_s from the premises of L7 | Pr_c]
exit=1 fails [P-20. H2_s from the premises of L7 | Pc]
exit=1 fails [P-20. H2_s from the premises of L7 | (b)]
exit=1 fails [P-20. H2_s from the premises of L7 | Pn_i]
exit=1 fails [P-20. H3_KC | Conn in r]
exit=1 fails [P-20. H3_KC | some A in r]
exit=1 fails [P-20. H3_KC | Or_A in r]
exit=1 fails [P-20. H3_KC | Pr_c]
exit=1 fails [P-20. H3_KC | Pc]
exit=1 fails [P-20. H3_KC | Pn_i]
exit=1 fails [P-21. not Reg gives Plur | not Reg]
exit=1 fails [P-24. Uniq gives Uniq_f | Uniq]
exit=1 fails [2. a finite witness, (b) false and (b_fin) true | line 0]
exit=1 fails [2. a finite witness, (b) false and (b_fin) true | line 1]
exit=1 fails [3. the three forms are distinct | line 0]
exit=1 fails [3. the three forms are distinct | line 1]
exit=1 fails [3. the three forms are distinct | line 2]
exit=1 fails [3. what holds in r only | line 0]
exit=1 fails [3. what holds in r only | line 1]
exit=1 fails [3. what holds in r only | line 2]
exit=1 fails [3. what holds in r only | line 3]
exit=1 fails [4. Pr_c is needed everywhere | line 0]
exit=1 fails [4. Pr_c is needed everywhere | line 1]
exit=1 fails [4. Pr_c is needed everywhere | line 2]
exit=1 fails [4. Tr_K and Sav are not GP_K | line 0]
exit=1 fails [4. Tr_K and Sav are not GP_K | line 1]
exit=1 fails [5. not dep_K towards GP_K | line 0]
exit=1 fails [5. not dep_K towards GP_K | line 1]
exit=1 fails [5. not dep_K towards GP_K | line 2]
exit=1 fails [5. not dep_K towards GP_K | line 3]
exit=1 fails [5. not dep_K towards GP_K | line 4]
exit=1 fails [5. not Cnst_i towards G | line 0]
exit=1 fails [5. not Cnst_i towards G | line 1]
exit=1 fails [5. not Cnst_i towards G | line 2]
exit=1 fails [5. not Cnst_i towards G | line 3]
exit=1 fails [5. not Cnst_i towards G | line 4]
exit=1 fails [6. ascent for C, common model and witnesses | line 0]
exit=1 fails [6. ascent for C, common model and witnesses | line 1]
exit=1 fails [6. ascent for C, common model and witnesses | line 2]
exit=1 fails [6. ascent for C, common model and witnesses | line 3]
exit=1 fails [6. ascent for C, common model and witnesses | line 4]
exit=1 fails [6. ascent for C, common model and witnesses | line 5]
exit=1 fails [6. ascent for F, common model and witnesses | line 0]
exit=1 fails [6. ascent for F, common model and witnesses | line 1]
exit=1 fails [6. ascent for F, common model and witnesses | line 2]
exit=1 fails [6. ascent for F, common model and witnesses | line 3]
exit=1 fails [6. ascent for F, common model and witnesses | line 4]
exit=1 fails [6. ascent for F, common model and witnesses | line 5]
exit=1 fails [6. ascent for A, common model and witnesses | line 0]
exit=1 fails [6. ascent for A, common model and witnesses | line 1]
exit=1 fails [6. ascent for A, common model and witnesses | line 2]
exit=1 fails [6. ascent for A, common model and witnesses | line 3]
exit=1 fails [6. ascent for A, common model and witnesses | line 4]
exit=1 fails [6. ascent for A, common model and witnesses | line 5]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 0]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 1]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 2]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 3]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 4]
exit=1 fails [6. dep_C and dep_F, models and witnesses | line 5]
exit=1 fails [6. ChT, common model and witnesses | line 0]
exit=1 fails [6. ChT, common model and witnesses | line 1]
exit=1 fails [6. ChT, common model and witnesses | line 2]
exit=1 fails [6. ChT, common model and witnesses | line 3]
exit=1 fails [6. ChT, common model and witnesses | line 4]
exit=1 fails [6. ChT, common model and witnesses | line 5]
exit=1 fails [7. Plur, common model and witnesses | line 0]
exit=1 fails [7. Plur, common model and witnesses | line 1]
exit=1 fails [7. Plur, common model and witnesses | line 2]
exit=1 fails [7. Plur, common model and witnesses | line 3]
exit=1 fails [7. GP_K by H2_s, common model and witnesses | line 0]
exit=1 fails [7. GP_K by H2_s, common model and witnesses | line 1]
exit=1 fails [7. GP_K by H2_s, common model and witnesses | line 2]
exit=1 fails [7. GP_K by H2_s, common model and witnesses | line 3]
exit=1 fails [7. GP_K by H2_s, common model and witnesses | line 4]
exit=1 fails [7. GP_F by H2_s, common model and witnesses | line 0]
exit=1 fails [7. GP_F by H2_s, common model and witnesses | line 1]
exit=1 fails [7. GP_F by H2_s, common model and witnesses | line 2]
exit=1 fails [7. GP_F by H2_s, common model and witnesses | line 3]
exit=1 fails [7. GP_F by H2_s, common model and witnesses | line 4]
exit=1 fails [7. under H2_s, Or_K does not do | line 0]
exit=1 fails [7. under H2_s, Or_K does not do | line 1]
exit=1 fails [8. H3_C, common model and witnesses | line 0]
exit=1 fails [8. H3_C, common model and witnesses | line 1]
exit=1 fails [8. H3_C, common model and witnesses | line 2]
exit=1 fails [8. H3_C, common model and witnesses | line 3]
exit=1 fails [8. T51 (e), a witness for each premise | line 0]
exit=1 fails [8. T51 (e), a witness for each premise | line 1]
exit=1 fails [8. T51 (e), a witness for each premise | line 2]
exit=1 fails [8. T51 (e), a witness for each premise | line 3]
exit=1 fails [8. T51 (e), a witness for each premise | line 4]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 0]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 1]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 2]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 3]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 4]
exit=1 fails [9. Mo, PdT, Acyc towards G | line 5]
exit=1 fails [9. T57 (d), (e), models with parts | line 0]
exit=1 fails [9. T57 (d), (e), models with parts | line 1]
exit=1 fails [9. T57 (d), (e), models with parts | line 2]
exit=1 fails [9. T57 (d), (e), models with parts | line 3]
exit=1 fails [9. T57 (d), (e), models with parts | line 4]
exit=1 fails [9. T57 (d), (e), models with parts | line 5]
exit=1 fails [9. T57 (d), (e), models with parts | line 6]
exit=1 fails [9. T57 (d), (e), models with parts | line 7]
exit=1 fails [10. a choice everywhere, common model and witnesses | line 0]
exit=1 fails [10. a choice everywhere, common model and witnesses | line 1]
exit=1 fails [10. a choice everywhere, common model and witnesses | line 2]
exit=1 fails [10. a choice everywhere, common model and witnesses | line 3]
exit=1 fails [11. grouping | line 0]
exit=1 fails [11. grouping | line 1]
exit=1 fails [11. grouping | line 2]
exit=1 fails [11. grouping | line 3]
exit=1 fails [11. grouping | line 4]
exit=1 fails [12. k towards G, common model and witnesses | line 0]
exit=1 fails [12. k towards G, common model and witnesses | line 1]
exit=1 fails [12. k towards G, common model and witnesses | line 2]
exit=1 fails [12. k towards G, common model and witnesses | line 3]
exit=1 fails [12. k towards G, common model and witnesses | line 4]
exit=1 fails [12. the new sense of k | line 0]
exit=1 fails [12. the new sense of k | line 1]
exit=1 fails [13. KC and KV | line 0]
exit=1 fails [13. KC and KV | line 1]
exit=1 fails [13. KC and KV | line 2]
exit=1 fails [13. KC and KV | line 3]
exit=1 fails [13. KC and KV | line 4]
exit=1 fails [13. KC and KV | line 5]
exit=1 fails [13. T52: the extended model lacks KC | line 0]
exit=1 fails [13. T52: the extended model lacks KC | line 1]
exit=1 fails [13. T52: the extended model lacks KC | line 2]
exit=1 fails [1. founded or not | line 0]
exit=1 fails [1. founded or not | line 1]
exit=1 fails [1. founded or not | line 2]
exit=1 fails [P-6, P-24. Uniq_f | line 0]
exit=1 fails [P-6, P-24. Uniq_f | line 1]
exit=1 fails [P-14. Has_c and Fdep | line 0]
exit=1 fails [P-19. what Prov needs | line 0]
exit=1 fails [P-22. constraint 9 for the readings | line 0]
exit=1 fails [P-22. constraint 9 for the readings | line 1]
exit=1 fails [P-22. constraint 9 for the readings | line 2]
exit=1 fails [P-12. T48 keeps the form everywhere | line 0]
exit=1 fails [P-12. T48 keeps the form everywhere | line 1]
exit=1 fails [P-10. T56 and choosing in each situation | line 0]
exit=1 fails [the necessitarian's common model | line 0]
exit=1 fails [the theist's common model | line 0]
exit=1 fails [the two positions with Prov | line 0]
mutants: 400 ; not killed: 0 ; checks without a mutant: []
```

### `check_m4_r2_dated.py` : volet daté (vérificateur)

```python
"""M4, second round: dated routes, "Prec_f everywhere", MC_v in n8.

Same engine as check_m4_dated.py (first round). Two things, two
situations. The time of a situation is a sequence of blocks: "P", one
instant; "W", a copy of 1/n, n >= 1, without a first instant. Three
blocks in r as soon as "Prec_f" is a premise, two otherwise. A thing is present on
whole blocks, or out of time. Situation 0 is the real one. A thing in no
domain may be a cause. In a written model, None stands for a situation
the row does not use.

Usage: check_m4_r2_dated.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return frozenset(reach)
        reach |= more


class Situation:
    def __init__(self, dom, causes, time, pres):
        self.dom, self.causes, self.time, self.pres = dom, causes, time, pres
        self.reach = closure(causes)
        self.eff = frozenset(x for _, x in causes)
        self.timed = frozenset(x for x in dom if pres[x])
        self.first = {x: min(pres[x]) for x in self.timed}
        self.occupied = frozenset().union(*pres.values()) if pres else frozenset()
        self.began = {1: {x for x in self.timed if time[self.first[x]] == "P"},
                      2: {x for x in self.timed if self.first[x] > 0}}

    def show(self):
        return f"{sorted(self.dom)} {sorted(self.causes)} time={self.time or '-'} " + str({x: sorted(p) for x, p in self.pres.items()})


def situations(things, blocks):
    out = []
    times = ["".join(t) for n in range(blocks + 1) for t in itertools.product("PW", repeat=n)]
    for dom in subsets(range(things)):
        for causes in subsets((y, x) for x in dom for y in range(things) if y != x):
            for time in times:
                for pres in itertools.product(subsets(range(len(time))), repeat=len(dom)):
                    out.append(Situation(dom, causes, time, dict(zip(sorted(dom), pres))))
    return out


class Model:
    def __init__(self, sits, words=None):
        self.s, self.words = sits, words or {}
        self.inev = sits[0].dom & sits[1].dom
        self.some = sits[0].dom | sits[1].dom
        self.nec = self.inev - sits[0].eff - sits[1].eff
        self.G = bool(self.nec)

    def show(self):
        return " / ".join(t.show() for t in self.s) + "".join(f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


def options(m, word, i):
    s, t = m.s[i], m.s[1 - i]
    if word == "K":
        return subsets(s.dom)
    if word == "C":
        return subsets(p for p in s.causes if p[0] in s.dom and p[0] in t.dom and p not in t.causes)
    return subsets(p for p in s.reach if p[0] in s.dom)


def extensions(m, words):
    for combo in itertools.product(*[itertools.product(options(m, w, 0), options(m, w, 1)) for w in words]):
        yield Model(m.s, dict(zip(words, combo)))


R, H, WORDS = {}, {}, {}


def real(name, f):
    R[name] = f


def whole(name, f, words=""):
    H[name], WORDS[name] = f, words


real("E1", lambda s: bool(s.dom))
real("HT0", lambda s: s.dom == s.timed)
real("Prec", lambda s: all(s.first[y] < s.first[x] for y, x in s.causes if y in s.timed and x in s.timed))
real("Prec_f", lambda s: all(y in s.timed and x in s.timed and s.first[y] < s.first[x] for y, x in s.causes))
real("Pc in r", lambda s: all(y in s.dom for y, _ in s.causes))
real("(b) in r", lambda s: not any(a == b for a, b in s.reach))
real("MC_p", lambda s: bool(s.occupied) and s.time[min(s.occupied)] == "P")
real("MC_v", lambda s: bool(s.time) and (not s.occupied or min(s.occupied) > 0))
real("good order", lambda s: "W" not in s.time)
for i in (1, 2):
    real(f"MC_c{i}", lambda s, i=i: s.timed <= s.began[i])
    real(f"Com_{i}", lambda s, i=i: s.began[i] <= s.eff)
whole("not G", lambda m: not m.G)
whole("G", lambda m: m.G)
whole("impossible", lambda m: False)
whole("Pr_c in r", lambda m: m.s[0].dom - m.inev <= m.s[0].eff)
whole("contingent", lambda m: bool(m.s[0].dom - m.inev))
whole("Nht in r", lambda m: not (m.nec & m.s[0].timed))
whole("Nht", lambda m: not any(m.nec & s.timed for s in m.s))
whole("Ct in r", lambda m: m.s[0].dom - m.inev <= m.s[0].timed)
whole("H2_d in r", lambda m: not m.G or all(any((g, c) in m.s[0].causes for g in m.nec) for c in m.s[0].dom - m.inev))
whole("H2_d", lambda m: not m.G or all(any((g, c) in s.causes for g in m.nec) for s in m.s for c in s.dom - m.inev))
whole("Pc", lambda m: all(y in s.dom for s in m.s for y, _ in s.causes))
whole("(b_L4)", lambda m: all(any(z not in s.eff for z, y in s.reach if y == x) for s in m.s for x in m.inev & s.eff))
whole("Pn_i", lambda m: all((y, x) in t.causes for s in m.s for y, x in s.causes if x in m.inev and y in m.some for t in m.s))
whole("Uniq", lambda m: len(m.nec) <= 1)


def always(s, x):
    return not s.pres[x] or len(s.pres[x]) == len(s.time)


whole("Perm", lambda m: all(always(s, x) for s in m.s for x in m.inev))
whole("not Perm", lambda m: not H["Perm"](m))
whole("here and not there is contingent", lambda m: all(x not in m.inev for s in m.s for x in s.dom if not always(s, x)))
whole("Pt", lambda m: all({p[0] for w in "CF" for p in m.words[w][i]} | m.words["K"][i] <= m.s[i].timed for i in (0, 1)), "CKF")
for i in (1, 2):
    whole(f"Cnt_{i} in r", lambda m, i=i: not (m.s[0].began[i] & m.inev))
    whole(f"a contingent began {i}", lambda m, i=i: bool(m.s[0].began[i] - m.inev))
    whole(f"Pht_{i}", lambda m, i=i: all((y, x) in m.words["C"][k] for k in (0, 1) for y, x in m.s[k].causes
                                         if y in m.s[k].dom - m.s[k].timed and x in m.s[k].began[i]), "C")
PERS = {"V": (lambda m, x: x in m.inev and any(p[0] == x for p in m.s[0].causes ^ m.s[1].causes), ""),
        "C": (lambda m, x: any(p[0] == x for e in m.words["C"] for p in e), "C"),
        "K": (lambda m, x: any(x in e for e in m.words["K"]), "K"),
        "F": (lambda m, x: any(p[0] == x for e in m.words["F"] for p in e), "F")}
PERS["KV"] = (lambda m, x: PERS["K"][0](m, x) and (PERS["C"][0](m, x) or PERS["F"][0](m, x)), "KCF")
for L, (p, w) in PERS.items():
    whole(f"H3_{L}", lambda m, p=p: all(p(m, x) for x in m.nec), w)
    whole(f"non-H3_{L}", lambda m, p=p: not any(p(m, x) for x in m.nec), w)
    whole(f"GP_{L}", lambda m, p=p: any(p(m, x) for x in m.nec), w)
    whole(f"GI_{L}", lambda m, p=p: m.G and not any(p(m, x) for x in m.nec), w)



def later(s):
    return all(y in s.timed and x in s.timed and s.first[y] < s.first[x] for y, x in s.causes)


real("Iso", lambda s: all(any(x in p for p in s.causes) for x in s.dom))
whole("HT0 of r", lambda m: R["HT0"](m.s[0]))
whole("Prec_f of r", lambda m: R["Prec_f"](m.s[0]))
whole("Prec_f everywhere", lambda m: all(map(later, m.s)))
whole("a necessary causes nothing", lambda m: not any(y in m.nec for s in m.s for y, _ in s.causes))
whole("H2_s in r", lambda m: not m.G or all(any((g, c) in m.s[0].reach for g in m.nec) for c in m.s[0].dom - m.inev))
whole("no contingent in r", lambda m: not (m.s[0].dom - m.inev))

SITS = situations(2, 2)
LONG = situations(2, 3)
BARE = [s for s in SITS if not s.time]
EVERYWHERE = {"Nht", "Prec_f everywhere"}
CHECKS, MUTANTS = {}, {}


def run_implication(premises, conclusion, first=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS.get(p, "") for p in premises + [conclusion]))))
    inner = [R[p] for p in premises if p in R]
    core = [H[p] for p in premises if p in H]
    base = [a for a in (LONG if "Prec_f" in premises else SITS) if all(f(a) for f in inner)]
    second = SITS if EVERYWHERE & set(premises) else BARE
    if "Prec_f everywhere" in premises:
        base, second = [a for a in base if later(a)], [b for b in second if later(b)]
    for a in base:
        for b in second:
            m = Model((a, b))
            if not all(f(m) for f in core):
                continue
            for e in (extensions(m, words) if words else [m]):
                count += 1
                if not H[conclusion](e):
                    bad, example = bad + 1, example or e.show()
                    if first:
                        return count, bad, example
    return count, bad, example


def implication(name, premises, conclusion):
    CHECKS[name] = lambda: run_implication(premises, conclusion)
    MUTANTS[name] = {p: (lambda p=p: run_implication([q for q in premises if q != p], conclusion, True)) for p in premises}


HARD = ["G", "Nht", "Prec_f everywhere"]
implication("2. Nht, Prec_f everywhere: a necessary causes nothing", HARD[1:], "a necessary causes nothing")
for L in ("V", "C", "F", "KV"):
    implication(f"2. G, Nht, Prec_f everywhere: GI_{L}", HARD, f"GI_{L}")
implication("Nht follows from not G", ["not G"], "Nht")
for h in ("H2_d in r", "H2_s in r"):
    implication(f"T44, n4, with {h}", ["Prec_f", "Nht in r", h, "contingent"], "not G")
    implication(f"T44, n5, with {h}", ["MC_p", "Prec_f", "Cnt_1 in r", h], "not G")
    implication(f"T44, n12, with {h}", ["HT0", "Prec", "MC_p", "Cnt_1 in r", h], "not G")
    for p in ("Com_2", "Cnt_2 in r"):
        implication(f"n3 with MC_v, {p}, {h}", ["Prec_f", "MC_v", h, "contingent", p], "not G")
implication("n8 with MC_v and Com_2", ["Iso", "Prec_f", "MC_v", "Com_2"], "not G")
implication("HT0, Prec, Pc give Prec_f", ["HT0", "Prec", "Pc in r"], "Prec_f of r")
implication("Iso, Prec_f give HT0", ["Iso", "Prec_f"], "HT0 of r")


def sit(names, dom, causes="", time="", pres=""):
    num = {a: i for i, a in enumerate(names)}
    at = {a: frozenset() for a in dom}
    for p in pres.split():
        at[p[0]] = frozenset(int(c) for c in p[1:])
    return Situation(frozenset(num[a] for a in dom), frozenset((num[p[0]], num[p[1]]) for p in causes.split()),
                     time, {num[a]: v for a, v in at.items()})


def model(names, r, s2, **words):
    num = {a: i for i, a in enumerate(names)}
    full = {}
    for w in "CKF":
        full[w] = tuple(frozenset(num[p] if w == "K" else (num[p[0]], num[p[1]]) for p in part.split())
                        for part in (words.get(w, "") + "/").split("/")[:2])
    m = Model((sit(names, *r), sit(names, *s2)), full)
    assert all(full[w][i] <= frozenset().union(*options(m, w, i)) for w in "CKF" for i in (0, 1)), names
    return m


def value(m, name):
    positive = name.lstrip("~")
    found = R[positive](m.s[0]) if positive in R else H[positive](m)
    return found != name.startswith("~")


def written(name, rows):
    def run(spoil=None):
        bad = []
        for k, (m, wanted) in enumerate(rows):
            wanted = wanted.split(", ")
            if spoil == k:
                last = wanted[-1]
                wanted = wanted[:-1] + [last[1:] if last[0] == "~" else "~" + last]
            bad += [(k, w) for w in wanted if not value(m, w)]
        return len(rows), len(bad), str(bad[:3]) if bad else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"line {k}": (lambda k=k: run(k)) for k in range(len(rows))}


def dated(**w):
    return model("gc", ("gc", "gc", "PP", "c1"), ("g",), **w)


FULL = {"C": "gc", "K": "g", "F": "gc"}
PLAIN = ("gc", "gc", "PP", "g0 c1")
written("2. G, Nht, Prec_f everywhere, common model and witnesses", [
    (model("a", ("a",), ("a",)), "G, Nht, Prec_f everywhere, a necessary causes nothing, GI_V, GI_C, GI_F, GI_KV"),
    (model("a", ("a",), ("",)), "Nht, Prec_f everywhere, ~G, ~GI_V, ~GI_C, ~GI_F, ~GI_KV"),
    (model("gc", PLAIN, ("g",), **FULL), "G, Prec_f everywhere, ~Nht, ~GI_V, ~GI_C, ~GI_F, ~GI_KV"),
    (dated(**FULL), "G, Nht, ~Prec_f everywhere, ~GI_V, ~GI_C, ~GI_F, ~GI_KV")])
written("2. Prec_f in r is not enough, and K is out of reach", [
    (model("gc", ("g",), ("gc", "gc", "PP", "c1"), C="/gc", F="/gc"), "G, Nht, Prec_f, ~Prec_f everywhere, ~GI_V, ~GI_C, ~GI_F"),
    (model("a", ("a",), ("a",), K="a"), "G, Nht, Prec_f everywhere, GI_V, GI_C, GI_F, GI_KV, ~GI_K")])
written("n8 with MC_v, common model and witnesses", [
    (model("a", ("", "", "P"), ("",)), "Iso, Prec_f, MC_v, Com_2, ~G"),
    (model("g", ("g", "", "P"), ("g",)), "Prec_f, MC_v, Com_2, G, ~Iso"),
    (dated(), "Iso, MC_v, Com_2, G, ~Prec_f"),
    (model("gc", PLAIN, ("g",)), "Iso, Prec_f, Com_2, G, ~MC_v"),
    (model("gc", ("gc", "gc", "PPP", "g1 c2"), ("g",)), "Iso, Prec_f, MC_v, G, ~Com_2")])
written("n8 with MC_ci, witnesses of the draft", [
    (dated(), "Iso, MC_c1, MC_c2, Com_1, Com_2, G, ~Prec_f"),
    (model("gc", ("gc", "gc", "WP", "g01 c1"), ("g",)), "Iso, Prec_f, Com_1, Com_2, G, ~MC_c1, ~MC_c2"),
    (model("gc", PLAIN, ("g",)), "Iso, Prec_f, MC_c1, G, ~Com_1"),
    (model("gc", ("gc", "gc", "PPP", "g1 c2"), ("g",)), "Iso, Prec_f, MC_c2, G, ~Com_2")])
written("MC_v in n6 and g4, models of the sceptic", [
    (model("a", ("a", "", "PP", "a1"), ("",)), "HT0, MC_v, Cnt_2 in r, ~G"),
    (model("a", ("a", "", "P"), ("a",)), "MC_v, Cnt_2 in r, Com_2, G, ~HT0"),
    (model("a", ("a", "", "W", "a0"), ("a",)), "HT0, Cnt_2 in r, Com_2, G, ~MC_v"),
    (model("a", ("a", "", "PP", "a1"), ("a",)), "HT0, MC_v, G, ~Cnt_2 in r, ~Com_2"),
    (dated(), "Ct in r, MC_v, Com_2, E1, Pc, (b) in r, Pn_i, G"),
    (model("a", ("a", "", "W", "a0"), ("",)), "Ct in r, Com_2, E1, Pc, (b) in r, Pn_i, ~MC_v, ~G")])
written("MC_v and MC_c2 are not the same", [
    (model("a", ("a", "", "PP", "a1"), ("",)), "MC_v, MC_c2"), (model("a", ("a",), ("a",)), "MC_c2, ~MC_v"),
    (model("a", ("a", "", "P"), ("",)), "MC_v, MC_c2, ~MC_p")])
written("P-28. HT0, Prec without Pc", [
    (model("xo", ("x", "ox", "P", "x0"), ("",)), "HT0, Prec, ~Pc in r, ~Prec_f")])


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   2. Nht, Prec_f everywhere: a necessary causes nothing | count 4300 | failures 0
ok   2. G, Nht, Prec_f everywhere: GI_V | count 735 | failures 0
ok   2. G, Nht, Prec_f everywhere: GI_C | count 735 | failures 0
ok   2. G, Nht, Prec_f everywhere: GI_F | count 735 | failures 0
ok   2. G, Nht, Prec_f everywhere: GI_KV | count 5880 | failures 0
ok   Nht follows from not G | count 2518 | failures 0
ok   T44, n4, with H2_d in r | count 3225 | failures 0
ok   T44, n5, with H2_d in r | count 865 | failures 0
ok   T44, n12, with H2_d in r | count 123 | failures 0
ok   n3 with MC_v, Com_2, H2_d in r | count 126 | failures 0
ok   n3 with MC_v, Cnt_2 in r, H2_d in r | count 514 | failures 0
ok   T44, n4, with H2_s in r | count 3225 | failures 0
ok   T44, n5, with H2_s in r | count 865 | failures 0
ok   T44, n12, with H2_s in r | count 123 | failures 0
ok   n3 with MC_v, Com_2, H2_s in r | count 126 | failures 0
ok   n3 with MC_v, Cnt_2 in r, H2_s in r | count 514 | failures 0
ok   n8 with MC_v and Com_2 | count 126 | failures 0
ok   HT0, Prec, Pc give Prec_f | count 801 | failures 0
ok   Iso, Prec_f give HT0 | count 2295 | failures 0
ok   2. G, Nht, Prec_f everywhere, common model and witnesses | count 4 | failures 0
ok   2. Prec_f in r is not enough, and K is out of reach | count 2 | failures 0
ok   n8 with MC_v, common model and witnesses | count 5 | failures 0
ok   n8 with MC_ci, witnesses of the draft | count 4 | failures 0
ok   MC_v in n6 and g4, models of the sceptic | count 6 | failures 0
ok   MC_v and MC_c2 are not the same | count 3 | failures 0
ok   P-28. HT0, Prec without Pc | count 1 | failures 0
checks: 26 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [2. Nht, Prec_f everywhere: a necessary causes nothing | Nht]
exit=1 fails [2. Nht, Prec_f everywhere: a necessary causes nothing | Prec_f everywhere]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_V | G]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_V | Nht]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_V | Prec_f everywhere]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_C | G]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_C | Nht]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_C | Prec_f everywhere]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_F | G]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_F | Nht]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_F | Prec_f everywhere]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_KV | G]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_KV | Nht]
exit=1 fails [2. G, Nht, Prec_f everywhere: GI_KV | Prec_f everywhere]
exit=1 fails [Nht follows from not G | not G]
exit=1 fails [T44, n4, with H2_d in r | Prec_f]
exit=1 fails [T44, n4, with H2_d in r | Nht in r]
exit=1 fails [T44, n4, with H2_d in r | H2_d in r]
exit=1 fails [T44, n4, with H2_d in r | contingent]
exit=1 fails [T44, n5, with H2_d in r | MC_p]
exit=1 fails [T44, n5, with H2_d in r | Prec_f]
exit=1 fails [T44, n5, with H2_d in r | Cnt_1 in r]
exit=1 fails [T44, n5, with H2_d in r | H2_d in r]
exit=1 fails [T44, n12, with H2_d in r | HT0]
exit=1 fails [T44, n12, with H2_d in r | Prec]
exit=1 fails [T44, n12, with H2_d in r | MC_p]
exit=1 fails [T44, n12, with H2_d in r | Cnt_1 in r]
exit=1 fails [T44, n12, with H2_d in r | H2_d in r]
exit=1 fails [n3 with MC_v, Com_2, H2_d in r | Prec_f]
exit=1 fails [n3 with MC_v, Com_2, H2_d in r | MC_v]
exit=1 fails [n3 with MC_v, Com_2, H2_d in r | H2_d in r]
exit=1 fails [n3 with MC_v, Com_2, H2_d in r | contingent]
exit=1 fails [n3 with MC_v, Com_2, H2_d in r | Com_2]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_d in r | Prec_f]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_d in r | MC_v]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_d in r | H2_d in r]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_d in r | contingent]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_d in r | Cnt_2 in r]
exit=1 fails [T44, n4, with H2_s in r | Prec_f]
exit=1 fails [T44, n4, with H2_s in r | Nht in r]
exit=1 fails [T44, n4, with H2_s in r | H2_s in r]
exit=1 fails [T44, n4, with H2_s in r | contingent]
exit=1 fails [T44, n5, with H2_s in r | MC_p]
exit=1 fails [T44, n5, with H2_s in r | Prec_f]
exit=1 fails [T44, n5, with H2_s in r | Cnt_1 in r]
exit=1 fails [T44, n5, with H2_s in r | H2_s in r]
exit=1 fails [T44, n12, with H2_s in r | HT0]
exit=1 fails [T44, n12, with H2_s in r | Prec]
exit=1 fails [T44, n12, with H2_s in r | MC_p]
exit=1 fails [T44, n12, with H2_s in r | Cnt_1 in r]
exit=1 fails [T44, n12, with H2_s in r | H2_s in r]
exit=1 fails [n3 with MC_v, Com_2, H2_s in r | Prec_f]
exit=1 fails [n3 with MC_v, Com_2, H2_s in r | MC_v]
exit=1 fails [n3 with MC_v, Com_2, H2_s in r | H2_s in r]
exit=1 fails [n3 with MC_v, Com_2, H2_s in r | contingent]
exit=1 fails [n3 with MC_v, Com_2, H2_s in r | Com_2]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_s in r | Prec_f]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_s in r | MC_v]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_s in r | H2_s in r]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_s in r | contingent]
exit=1 fails [n3 with MC_v, Cnt_2 in r, H2_s in r | Cnt_2 in r]
exit=1 fails [n8 with MC_v and Com_2 | Iso]
exit=1 fails [n8 with MC_v and Com_2 | Prec_f]
exit=1 fails [n8 with MC_v and Com_2 | MC_v]
exit=1 fails [n8 with MC_v and Com_2 | Com_2]
exit=1 fails [HT0, Prec, Pc give Prec_f | HT0]
exit=1 fails [HT0, Prec, Pc give Prec_f | Prec]
exit=1 fails [HT0, Prec, Pc give Prec_f | Pc in r]
exit=1 fails [Iso, Prec_f give HT0 | Iso]
exit=1 fails [Iso, Prec_f give HT0 | Prec_f]
exit=1 fails [2. G, Nht, Prec_f everywhere, common model and witnesses | line 0]
exit=1 fails [2. G, Nht, Prec_f everywhere, common model and witnesses | line 1]
exit=1 fails [2. G, Nht, Prec_f everywhere, common model and witnesses | line 2]
exit=1 fails [2. G, Nht, Prec_f everywhere, common model and witnesses | line 3]
exit=1 fails [2. Prec_f in r is not enough, and K is out of reach | line 0]
exit=1 fails [2. Prec_f in r is not enough, and K is out of reach | line 1]
exit=1 fails [n8 with MC_v, common model and witnesses | line 0]
exit=1 fails [n8 with MC_v, common model and witnesses | line 1]
exit=1 fails [n8 with MC_v, common model and witnesses | line 2]
exit=1 fails [n8 with MC_v, common model and witnesses | line 3]
exit=1 fails [n8 with MC_v, common model and witnesses | line 4]
exit=1 fails [n8 with MC_ci, witnesses of the draft | line 0]
exit=1 fails [n8 with MC_ci, witnesses of the draft | line 1]
exit=1 fails [n8 with MC_ci, witnesses of the draft | line 2]
exit=1 fails [n8 with MC_ci, witnesses of the draft | line 3]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 0]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 1]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 2]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 3]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 4]
exit=1 fails [MC_v in n6 and g4, models of the sceptic | line 5]
exit=1 fails [MC_v and MC_c2 are not the same | line 0]
exit=1 fails [MC_v and MC_c2 are not the same | line 1]
exit=1 fails [MC_v and MC_c2 are not the same | line 2]
exit=1 fails [P-28. HT0, Prec without Pc | line 0]
mutants: 95 ; not killed: 0 ; checks without a mutant: []
```

### `check_m4_r2_bases.py` : modèles infinis, T19 (a), bases, épreuve par observation (vérificateur)

```python
"""M4, second round: infinite models, T19 (a), bases of D18, trial by observation.

Part I. An infinite model is given by rules on "p" and the integers and is
read on its first N terms, N = 6, 9, 12; a statement on every term is read on the terms
whose causes are all in view; "no infinite chain" fails when the longest
chain grows with N.
Part II. T19 (a) extended to successive choices: for a relation R, total
on a set of one to three things, the model of pairs (x, n), where
(y, n + 1) is cause of (x, n) when R(x, y).
Part III. Bases of D18: every set of at most three atomic statements on
three names, E, Cause, =, Knows, Part, and what it gives by FE, identity
and the limits of Knows and Part.
Part IV. The constructions of T22 and T23 on every model with two things
and two situations, with the words added.

Usage: check_m4_r2_bases.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys

CHECKS, MUTANTS = {}, {}


def check(name, run, **mutants):
    CHECKS[name] = run
    MUTANTS[name] = {k.replace("_", " "): (lambda v=v: run(**v)) for k, v in mutants.items()}


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return reach
        reach |= more


def longest(causes):
    up = {}
    for y, x in causes:
        up.setdefault(x, set()).add(y)
    memo = {}

    def depth(x, trail=()):
        if x in trail:
            return 10 ** 6
        if x not in memo:
            memo[x] = 1 + max((depth(y, trail + (x,)) for y in up.get(x, ())), default=0)
        return memo[x]
    return max(map(depth, list(up)), default=0)


def read(rule, size):
    """rule(size) -> list of (domain, causes, words); terms are the integers below size."""
    sits = rule(size)
    border = size - 2
    seen = lambda x: not isinstance(x, int) or x < border
    inev = set.intersection(*[set(d) for d, _, _ in sits])
    eff = [{x for _, x in c} for _, c, _ in sits]
    nec = {x for x in inev if seen(x) and not any(x in e for e in eff)}
    dom, causes, words = sits[0]
    reach = closure(causes)
    out = {"G": bool(nec), "longest": longest(causes),
           "Acyc": all(longest(c) < 10 ** 6 for _, c, _ in sits),
           "Pr_c": all(x in e for (d, _, _), e in zip(sits, eff) for x in d if seen(x) and x not in inev),
           "Pc": all(y in d for d, c, _ in sits for y, _ in c),
           "(b_fin)": all(x not in e or any(y not in e and seen(y) for y, z in (reach if d is dom else closure(c)) if z == x)
                          for (d, c, _), e in zip(sits, eff) for x in d if seen(x)),
           "Pn_i": all((y, x) in c for _, k, _ in sits for y, x in k if x in inev for _, c, _ in sits),
           "Mo": any(all((y, x) in words.get("P", ()) for y in dom if y != x) for x in dom),
           "PdT": all((x, y) in causes for y, x in words.get("P", ()))}
    for w in "KCAF":
        have = [{x if w == "K" else x[0] for x in u.get(w, ())} for _, _, u in sits]
        here = {x for x in have[0] if seen(x) and x in eff[0]}
        out[f"some {w}"] = bool(have[0])
        out[f"Or_{w}"] = all(any(z in have[0] for z, y in reach if y == x) for x in here)
        out[f"Ex_{w}"] = all(any(z in have[0] for z, y in causes if y == x) for x in here)
        out[f"Tr_{w}"] = all(z in have[0] for z, y in causes if y in here)
        out[f"dep_{w}"] = all(x in e for h, e in zip(have, eff) for x in h if seen(x))
        out[f"GP_{w}"] = any(h & nec for h in have)
    out["limits"] = all(x in d and (x, y) in c and any(x in e and (x, y) not in k for e, k, _ in sits)
                        for d, c, u in sits for w in "CA" for x, y in u.get(w, ())) and all(
                        (x, y) in closure(c) for _, c, u in sits for x, y in u.get("F", ()))
    return out


def chain(n, step=1):
    return {(k + step, k) for k in range(n - step)}


def inner(n, **words):
    q = set(range(n))
    return {"p"} | q, {("p", k) for k in q} | chain(n), words


def rows():
    q = range
    chain_of = lambda n, **w: (set(q(n)), chain(n), w)
    pc = lambda n: ({"p"} | set(q(n)), {("p", k) for k in q(n)}, {})
    alone = ({"p"}, set(), {})
    none = (set(), set(), {})
    mo = lambda n: ({"m"} | set(q(n)), chain(n) | {(0, "m")}, {"P": {(k, "m") for k in q(n)}})
    base = "Pr_c, Pc, Pn_i, Acyc, limits, "
    return {
        "2. (b_fin) without (b), each term knowing": (
            lambda n: [inner(n, K=set(q(n))), alone],
            base + "(b_fin), some K, Or_K, Ex_K, dep_K, G, ~(b), ~Tr_K, ~GP_K"),
        "2. (b_fin) without (b), each term choosing what it knows": (
            lambda n: [inner(n, K=set(q(1, n)), C=chain(n), A=chain(n)), alone, pc(n)],
            base + "(b_fin), some A, Or_A, Ex_A, dep_A, G, ~(b), ~Tr_A, ~GP_A"),
        "3. the chain, each term knowing": (
            lambda n: [chain_of(n, K=set(q(n))), none], base + "some K, Or_K, Tr_K, ~(b), ~(b_fin), ~GP_K, ~G"),
        "5. the chain, nobody knowing": (lambda n: [chain_of(n), none], base + "dep_K, ~(b), ~GP_K, ~G"),
        "6. the chain, each term chosen": (
            lambda n: [chain_of(n, C=chain(n)), (set(q(n)), chain(n, 2), {}), none],
            base + "some C, Or_C, ~(b), ~GP_C, ~G"),
        "6. the chain, each term aimed at": (
            lambda n: [chain_of(n, F=chain(n)), none], base + "some F, Or_F, ~(b), ~GP_F, ~G"),
        "6. the chain, each term choosing what it knows": (
            lambda n: [chain_of(n, C=chain(n), A=chain(n), K=set(q(1, n))), (set(q(n)), chain(n, 2), {}), none],
            base + "some A, Or_A, ~(b), ~GP_A, ~G"),
        "4. a necessary knower beside the chain, the last term knowing": (
            lambda n: [({"p"} | set(q(n)), chain(n), {"K": {"p", 0}}), alone],
            base + "some K, GP_K, G, ~(b), ~Or_K"),
        "9. the chain, no part": (lambda n: [chain_of(n), none], base + "PdT, ~Mo, ~G"),
        "9. the chain and its whole": (lambda n: [mo(n), none], base + "Mo, ~PdT, ~G"),
    }


def infinite(rule, wanted, spoil=False):
    wanted = wanted.split(", ")
    if spoil:
        wanted[-1] = wanted[-1].lstrip("~")
    found = [read(rule, n) for n in (6, 9, 12)]
    growing = found[0]["longest"] < found[1]["longest"] < found[2]["longest"] < 10 ** 6
    for f in found:
        f["(b)"] = not growing
    bad = [(k, w) for k, f in enumerate(found) for w in wanted if f[w.lstrip("~")] == w.startswith("~")]
    return len(found), len(bad), str(bad[:3]) if bad else ""


for name, (rule, wanted) in rows().items():
    CHECKS[name] = lambda rule=rule, wanted=wanted: infinite(rule, wanted)
    MUTANTS[name] = {"last statement reversed": lambda rule=rule, wanted=wanted: infinite(rule, wanted, True)}


def extension(total=True, indexed=True, straight=True, depth=4):
    count, bad, example = 0, 0, ""
    for n in (1, 2, 3):
        cells = list(itertools.product(range(n), repeat=2))
        for bits in itertools.product((0, 1), repeat=len(cells)):
            rel = {c for c, b in zip(cells, bits) if b}
            if total and any(not any((x, y) in rel for y in range(n)) for x in range(n)):
                continue
            if not total and not rel:
                continue
            count += 1
            level = lambda k: k if indexed else 0
            causes = {((y, level(k + 1)), (x, level(k))) for x, y in rel for k in range(depth)}
            if not straight:
                causes = {(e, c) for c, e in causes}
            wrong = [(x, k) for x in range(n) for k in range(depth) if not any(e == (x, level(k)) for _, e in causes)]
            wrong += [c for c in causes if c[0] == c[1]] + (["cycle"] if any(a == b for a, b in closure(causes)) else [])
            up = {}
            for c, e in causes:
                up.setdefault(e, []).append(c)
            paths = [[(x, 0)] for x in range(n)]
            for _ in range(depth):
                paths = [p + [c] for p in paths for c in up.get(p[-1], [])]
            wrong += [p for p in paths if any((a[0], b[0]) not in rel for a, b in zip(p, p[1:]))]
            if wrong:
                bad, example = bad + 1, example or f"{sorted(rel)}: {wrong[0]}"
    return count, bad, example


check("16. T19 (a) towards successive choices", extension,
      a_relation_not_total=dict(total=False), no_index=dict(indexed=False), cause_reversed=dict(straight=False))

NAMES = "abc"
PLAIN = [("E", x) for x in NAMES] + [("=", x, y) for x, y in itertools.combinations(NAMES, 2)] + [
    ("Cause", x, y) for x in NAMES for y in NAMES if x != y]
WORDED = [("Knows", x, y) for x in NAMES for y in NAMES] + [("Part", x, y) for x in NAMES for y in NAMES if x != y]


def gives(base, fe=True, limits=True):
    group = {x: {x} for x in NAMES}
    for a in base:
        if a[0] == "=":
            merged = group[a[1]] | group[a[2]]
            for x in merged:
                group[x] = merged
    if any(a[0] in ("Cause", "Part") and a[2] in group[a[1]] for a in base):
        return None
    live = set()
    for a in base:
        live |= {"E": {a[1]}, "=": set(), "Cause": {a[-1]} if fe else set()}.get(a[0], set(a[1:]) if limits else set())
    return {y for x in live for y in group[x]}


def shape(base, x):
    heads = [a for a in base if a[0] != "="]
    if len(heads) != 1 or heads[0][0] not in ("E", "Cause"):
        return False
    t = heads[0][-1]
    links = [a for a in base if a[0] == "="]
    if heads[0] == ("E", x):
        return False
    path = lambda ls: x in (gives(ls + [("E", t)], True) or ())
    return path(links) and not any(path([a for a in links if a != b]) for b in links)


def bases(atoms, **how):
    count, bad, example = 0, 0, ""
    for size in (1, 2, 3):
        for base in itertools.combinations(atoms, size):
            if ("E", "a") in base:
                continue
            got = gives(base, **how)
            if got is None:
                continue
            enough = "a" in got
            minimal = enough and not any("a" in gives(tuple(b for b in base if b != d), **how) for d in base)
            count += minimal
            if minimal != shape(list(base), "a"):
                bad, example = bad + 1, example or str(base)
    return count, bad, example


check("14. T12, no new word in a base", lambda atoms=PLAIN, **how: bases(atoms, **how),
      the_clause_dropped=dict(atoms=PLAIN + WORDED), no_FE=dict(fe=False))
check("14. T12, new words without their limits", lambda **how: bases(PLAIN + WORDED, **{"limits": False, **how}),
      with_their_limits=dict(limits=True))


def necessary(sits, clause):
    def rests(k, x):
        d, c, w = sits[k]
        return any(e == x for _, e in c) or (not clause and any(x in p and set(p) != {x} for p in w))
    return {x for x in set.intersection(*[set(d) for d, _, _ in sits]) if not any(rests(k, x) for k in range(len(sits)))}


def l15(clause=True):
    count, bad, example = 0, 0, ""
    doms = [frozenset(d) for n in range(3) for d in itertools.combinations("ab", n)]
    for d0, d1 in itertools.product(doms, repeat=2):
        options = [[frozenset(s) for n in range(3) for s in itertools.combinations([p for p in (("a", "b"), ("b", "a")) if p[1] in d], n)] for d in (d0, d1)]
        for c0, c1 in itertools.product(*options):
            words = [[frozenset(s) for n in range(3) for s in itertools.combinations([p for p in (("a", "b"), ("b", "a")) if set(p) <= d], n)] for d in (d0, d1)]
            for w0, w1 in itertools.product(*words):
                count += 1
                old = necessary([(d0, c0, ()), (d1, c1, ())], True)
                new = necessary([(d0, c0, w0), (d1, c1, w1)], clause)
                if bool(old) != bool(new):
                    bad, example = bad + 1, example or f"{sorted(d0)} {sorted(c0)} {sorted(w0)} / {sorted(d1)} {sorted(c1)} {sorted(w1)}"
    return count, bad, example


check("14. L15 (a) for G", l15, the_clause_dropped=dict(clause=False))


def defeats():
    two = frozenset("ab")
    knows = (("a", "b"), ("b", "a"))
    rows_ = [bool(necessary([(two, (), knows), (two, (), ())], True)), not necessary([(two, (), knows), (two, (), ())], False)]
    one = [(frozenset("gc"), (), (("g", "c"),)), (frozenset("g"), (), ())]
    rows_ += [not any(e == "c" for _, e in one[0][1]), "a" in gives([("Knows", "b", "a")])]
    return rows_


def defeated(spoil=None):
    got = [v != (spoil == k) for k, v in enumerate(defeats())]
    return len(got), got.count(False), str(got) if False in got else ""


check("14. without the clause, the two models", defeated, **{f"line_{k}": dict(spoil=k) for k in range(4)})


def worded():
    doms = [frozenset(d) for n in range(3) for d in itertools.combinations("ab", n)]
    power = lambda items: [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]
    for d0 in doms[1:]:
        for d1 in doms:
            for c0 in power([p for p in (("a", "b"), ("b", "a")) if p[1] in d0]):
                for c1 in power([p for p in (("a", "b"), ("b", "a")) if p[1] in d1]):
                    for k in power([(x, y) for x in sorted(d0) for y in sorted(d0)]):
                        for f in power([p for p in sorted(c0) if p[0] in d0]):
                            for c in power([p for p in sorted(c0) if p[0] in d0 and p[0] in d1 and p not in c1]):
                                yield [(d0, c0, {"K": k, "F": f, "C": c}), (d1, c1, {})]


def add(sit, things=(), causes=(), **words):
    d, c, w = sit
    return d | set(things), c | set(causes), {k: w.get(k, frozenset()) | set(words.get(k, ())) for k in "KFC"}


def alpha(m):
    return [add(s, "g") for s in m]


def beta(m):
    return m + [(frozenset(), frozenset(), {})]


def rho(m):
    return m[:1]


def gamma(m):
    return [add(m[0], "pq")] + [add(s, "p") for s in m[1:]] + [(frozenset("p"), frozenset(), {}), (frozenset("q"), frozenset(), {})]


def delta(m):
    return [add(m[0], "gh", [("h", "g")])] + [add(s, "g") for s in m[1:]]


def eta(m):
    return [add(m[0], "gv")] + [add(s, "g") for s in m[1:]]


def rho_n(m):
    return [m[0], (m[0][0], frozenset(), {})]


def rho_c(m):
    return m[:1] + [(m[0][0] - {b}, frozenset(p for p in m[0][1] if p[1] != b), {}) for _, b in sorted(m[0][2].get("C", ()))]


def kept(m, n):
    old, new = m[0], n[0]
    same = all((x in old[0]) == (x in new[0]) for x in "ab") and old[1] == {p for p in new[1] if set(p) <= {"a", "b"}}
    words = all({p for p in new[2].get(w, ()) if set(p) <= {"a", "b"}} == old[2].get(w, frozenset()) for w in "KFC")
    limits = all(x in d and y in d for d, _, w in n for x, y in w.get("K", ())) and all(
        x in d and p in closure(c) for d, c, w in n for p in w.get("F", ()) for x in p[:1]) and all(
        p in c and p[0] in d and any(p[0] in e and p not in k for e, k, _ in n) for d, c, w in n for p in w.get("C", ()))
    return same and words and limits


def facts(n):
    inev = set.intersection(*[set(d) for d, _, _ in n])
    some = set().union(*[d for d, _, _ in n])
    nec = {x for x in inev if not any(e == x for _, c, _ in n for _, e in c)}
    has = lambda w: {p[0] for _, _, v in n for p in v.get(w, ())}
    out = {"G": bool(nec), "an inevitable": bool(inev), "Nec": all(d == n[0][0] for d, _, _ in n),
           "Pn_i": all(p in k for _, c, _ in n for p in c if p[1] in inev and p[0] in some for _, k, _ in n),
           "Pn": all(p in k for _, c, _ in n for p in c if p[0] in some for d, k, _ in n if p[1] in d),
           "(c'_tot)": any(d <= inev for d, _, _ in n),
           "H2_d": not nec or all(any((g, x) in c for g in nec) for d, c, _ in n for x in d - inev)}
    for w in "KFC":
        out[f"H3_{w}"], out[f"non-H3_{w}"] = nec <= has(w), not nec & has(w)
        for x in "ab":
            out[f"{x} is {w}"] = x in has(w)
    for x in "ab":
        out[f"{x} is V"] = x in inev and any(p[0] == x for _, c, _ in n for p in c if any(p not in k for _, k, _ in n))
    return out


def trial(build, wanted, keep=("K", "F", "C"), only=None):
    def run(build=build, wanted=wanted, keep=keep):
        count, bad, example = 0, 0, ""
        for m in worded():
            if only and not only(m):
                continue
            if any(m[0][2][w] for w in "KFC" if w not in keep):
                continue
            count += 1
            n = build(m)
            f = facts(n)
            if not kept(m, n) or any(f[w.lstrip("~")] == w.startswith("~") for w in wanted):
                bad, example = bad + 1, example or str(m)
        return count, bad, example
    return run


ALL = ("K", "F", "C")
flip = lambda names: [names[0][1:] if names[0][0] == "~" else "~" + names[0]] + names[1:]
for label, build, wanted in [("T22 (a), alpha", alpha, ["G", "an inevitable"]), ("T22 (b), beta", beta, ["~G", "~an inevitable"]),
                             ("T23, beta", beta, ["(c'_tot)", "H2_d", "~Nec"]), ("T23, gamma", gamma, ["~(c'_tot)"]),
                             ("T23, delta", delta, ["~Pn_i", "~Pn"]), ("T23, eta", eta, ["~H2_d"]),
                             ("T23, rho for Pn, new construction", rho_c, ["Pn", "Pn_i"]), ("T23, rho for Nec, new construction", rho_n, ["Nec"])]:
    check(f"15. {label}, the three words observed", trial(build, wanted), first_statement_reversed=dict(wanted=flip(wanted)))
check("15. T23, rho, Knows and Aims observed", trial(rho, ["Nec", "Pn_i", "Pn"], ("K", "F")),
      Chooses_observed_too=dict(keep=ALL))


def with_word(w, cause=False):
    def build(m):
        extra = {w: [("g", "e" if cause else "g")]} if w != "F" else {w: [("g", "e")]}
        return [add(m[0], "ge", [("g", "e")] if w != "K" else (), **extra)] + [add(s, "g") for s in m[1:]]
    return build


for w in "KFC":
    check(f"15. H3_{w} and non-H3_{w} both true, beta", trial(beta, [f"H3_{w}", f"non-H3_{w}"]),
          first_statement_reversed=dict(wanted=[f"~H3_{w}", f"non-H3_{w}"]))
    check(f"15. H3_{w} false, alpha", trial(alpha, [f"~H3_{w}"]), statement_reversed=dict(wanted=[f"H3_{w}"]))
    check(f"15. non-H3_{w} false", trial(with_word(w, w == "C"), [f"~non-H3_{w}"]), statement_reversed=dict(wanted=[f"non-H3_{w}"]))


def later(w):
    def build(m):
        if w == "K":
            return m + [(frozenset("a"), frozenset(), {"K": {("a", "a")}})]
        return m + [(frozenset("ae"), frozenset({("a", "e")}), {w: {("a", "e")}} if w != "V" else {})]
    return build


exists = lambda m: "a" in m[0][0] & m[1][0]
for w in "KFCV":
    check(f"15. a is {w}: not refuted", trial(later(w), [f"a is {w}"], only=exists),
          the_model_unchanged=dict(build=lambda m: m))
check("15. a is V: not established", trial(rho, ["~a is V"], ("K", "F")), Chooses_observed_too=dict(keep=ALL))
for w in "KFC":
    check(f"15. a is {w}: not established if the word is not observed",
          trial(lambda m: m, [f"~a is {w}"], tuple(set(ALL) - {w})), observed=dict(keep=ALL))
    observed = lambda m, w=w: any(p[0] == "a" for p in m[0][2][w])
    check(f"15. a is {w}: established by one observed case", trial(lambda m: m, [f"a is {w}"], only=observed),
          statement_reversed=dict(wanted=[f"~a is {w}"]))


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   2. (b_fin) without (b), each term knowing | count 3 | failures 0
ok   2. (b_fin) without (b), each term choosing what it knows | count 3 | failures 0
ok   3. the chain, each term knowing | count 3 | failures 0
ok   5. the chain, nobody knowing | count 3 | failures 0
ok   6. the chain, each term chosen | count 3 | failures 0
ok   6. the chain, each term aimed at | count 3 | failures 0
ok   6. the chain, each term choosing what it knows | count 3 | failures 0
ok   4. a necessary knower beside the chain, the last term knowing | count 3 | failures 0
ok   9. the chain, no part | count 3 | failures 0
ok   9. the chain and its whole | count 3 | failures 0
ok   16. T19 (a) towards successive choices | count 353 | failures 0
ok   14. T12, no new word in a base | count 8 | failures 0
ok   14. T12, new words without their limits | count 8 | failures 0
ok   14. L15 (a) for G | count 441 | failures 0
ok   14. without the clause, the two models | count 4 | failures 0
ok   15. T22 (a), alpha, the three words observed | count 2200 | failures 0
ok   15. T22 (b), beta, the three words observed | count 2200 | failures 0
ok   15. T23, beta, the three words observed | count 2200 | failures 0
ok   15. T23, gamma, the three words observed | count 2200 | failures 0
ok   15. T23, delta, the three words observed | count 2200 | failures 0
ok   15. T23, eta, the three words observed | count 2200 | failures 0
ok   15. T23, rho for Pn, new construction, the three words observed | count 2200 | failures 0
ok   15. T23, rho for Nec, new construction, the three words observed | count 2200 | failures 0
ok   15. T23, rho, Knows and Aims observed | count 1368 | failures 0
ok   15. H3_K and non-H3_K both true, beta | count 2200 | failures 0
ok   15. H3_K false, alpha | count 2200 | failures 0
ok   15. non-H3_K false | count 2200 | failures 0
ok   15. H3_F and non-H3_F both true, beta | count 2200 | failures 0
ok   15. H3_F false, alpha | count 2200 | failures 0
ok   15. non-H3_F false | count 2200 | failures 0
ok   15. H3_C and non-H3_C both true, beta | count 2200 | failures 0
ok   15. H3_C false, alpha | count 2200 | failures 0
ok   15. non-H3_C false | count 2200 | failures 0
ok   15. a is K: not refuted | count 1528 | failures 0
ok   15. a is F: not refuted | count 1528 | failures 0
ok   15. a is C: not refuted | count 1528 | failures 0
ok   15. a is V: not refuted | count 1528 | failures 0
ok   15. a is V: not established | count 1368 | failures 0
ok   15. a is K: not established if the word is not observed | count 169 | failures 0
ok   15. a is K: established by one observed case | count 1614 | failures 0
ok   15. a is F: not established if the word is not observed | count 920 | failures 0
ok   15. a is F: established by one observed case | count 784 | failures 0
ok   15. a is C: not established if the word is not observed | count 1368 | failures 0
ok   15. a is C: established by one observed case | count 448 | failures 0
checks: 44 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [2. (b_fin) without (b), each term knowing | last statement reversed]
exit=1 fails [2. (b_fin) without (b), each term choosing what it knows | last statement reversed]
exit=1 fails [3. the chain, each term knowing | last statement reversed]
exit=1 fails [5. the chain, nobody knowing | last statement reversed]
exit=1 fails [6. the chain, each term chosen | last statement reversed]
exit=1 fails [6. the chain, each term aimed at | last statement reversed]
exit=1 fails [6. the chain, each term choosing what it knows | last statement reversed]
exit=1 fails [4. a necessary knower beside the chain, the last term knowing | last statement reversed]
exit=1 fails [9. the chain, no part | last statement reversed]
exit=1 fails [9. the chain and its whole | last statement reversed]
exit=1 fails [16. T19 (a) towards successive choices | a relation not total]
exit=1 fails [16. T19 (a) towards successive choices | no index]
exit=1 fails [16. T19 (a) towards successive choices | cause reversed]
exit=1 fails [14. T12, no new word in a base | the clause dropped]
exit=1 fails [14. T12, no new word in a base | no FE]
exit=1 fails [14. T12, new words without their limits | with their limits]
exit=1 fails [14. L15 (a) for G | the clause dropped]
exit=1 fails [14. without the clause, the two models | line 0]
exit=1 fails [14. without the clause, the two models | line 1]
exit=1 fails [14. without the clause, the two models | line 2]
exit=1 fails [14. without the clause, the two models | line 3]
exit=1 fails [15. T22 (a), alpha, the three words observed | first statement reversed]
exit=1 fails [15. T22 (b), beta, the three words observed | first statement reversed]
exit=1 fails [15. T23, beta, the three words observed | first statement reversed]
exit=1 fails [15. T23, gamma, the three words observed | first statement reversed]
exit=1 fails [15. T23, delta, the three words observed | first statement reversed]
exit=1 fails [15. T23, eta, the three words observed | first statement reversed]
exit=1 fails [15. T23, rho for Pn, new construction, the three words observed | first statement reversed]
exit=1 fails [15. T23, rho for Nec, new construction, the three words observed | first statement reversed]
exit=1 fails [15. T23, rho, Knows and Aims observed | Chooses observed too]
exit=1 fails [15. H3_K and non-H3_K both true, beta | first statement reversed]
exit=1 fails [15. H3_K false, alpha | statement reversed]
exit=1 fails [15. non-H3_K false | statement reversed]
exit=1 fails [15. H3_F and non-H3_F both true, beta | first statement reversed]
exit=1 fails [15. H3_F false, alpha | statement reversed]
exit=1 fails [15. non-H3_F false | statement reversed]
exit=1 fails [15. H3_C and non-H3_C both true, beta | first statement reversed]
exit=1 fails [15. H3_C false, alpha | statement reversed]
exit=1 fails [15. non-H3_C false | statement reversed]
exit=1 fails [15. a is K: not refuted | the model unchanged]
exit=1 fails [15. a is F: not refuted | the model unchanged]
exit=1 fails [15. a is C: not refuted | the model unchanged]
exit=1 fails [15. a is V: not refuted | the model unchanged]
exit=1 fails [15. a is V: not established | Chooses observed too]
exit=1 fails [15. a is K: not established if the word is not observed | observed]
exit=1 fails [15. a is K: established by one observed case | statement reversed]
exit=1 fails [15. a is F: not established if the word is not observed | observed]
exit=1 fails [15. a is F: established by one observed case | statement reversed]
exit=1 fails [15. a is C: not established if the word is not observed | observed]
exit=1 fails [15. a is C: established by one observed case | statement reversed]
mutants: 50 ; not killed: 0 ; checks without a mutant: []
```

## M4, recontrôle après corrections (2026-12-23)

Contrôles du vérificateur sur ce que le formalisateur a écrit en appliquant les corrections D-1 à D-31 du [débat de M4](../modules/m4/debat.md) (commits 61c9d12 et 9287c47), et, hors de M4, sur les commits 6fd53c9 (M3) et f577aaf (M1). Verdicts : [vérificateur, recontrôle de M4](../modules/m4/tour2/verificateur-recontrole.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `count` est l'effectif de l'antécédent, ou le nombre de modèles écrits, ou, pour une incompatibilité, le nombre de modèles parcourus ; un contrôle échoue si ce nombre est nul. Les limites Lim_* sont ici des prémisses. Un mutant retire une prémisse, altère une clause ou inverse une valeur attendue ; il ne rejoue que son contrôle, dans son propre processus, et doit sortir en 1.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m4_rc.py` | 0 | 195 contrôles, 0 échec |
| `python3 -I check_m4_rc.py --all-mutants` | 0 | 719 mutants, tous en 1 |
| `python3 -I check_m4_rc_dated.py` | 0 | 59 contrôles, 0 échec |
| `python3 -I check_m4_rc_dated.py --all-mutants` | 0 | 230 mutants, tous en 1 |
| `python3 -I check_m4_rc_bases.py` | 0 | 34 contrôles, 0 échec |
| `python3 -I check_m4_rc_bases.py --all-mutants` | 0 | 52 mutants, tous en 1 |

Les classes, les échecs des premiers lancements et ce qui n'est contrôlé qu'à la main sont aux parties 9 et 10 du recontrôle. Un modèle infini est lu sur ses 6, 9 et 12 premiers termes ; « no finite witness for [...] » veut dire que la table n'écrit pas de témoin pour cet énoncé : soit son témoin est infini, et il est dans `check_m4_rc_bases.py` ; soit un mutant de la route donne déjà le contre-modèle (T53 (f), KC, sans Lim_C1 : « not dep_A with Lim_C1 | without Lim_C1 ») ; soit la table évalue des modèles écrits et ne retire rien.

### `check_m4_rc.py` : routes non datées, limites, équivalences, tables, témoins finis (vérificateur)

```python
"""M4, recheck after corrections: undated routes, limits as premises, witnesses.

Classes: A, three objects and two situations (15625); B, two objects and
three situations (729); E, two objects and two situations (81); T, class A
without a cycle; D, four objects and two situations, no cycle, every cause exists. An object in no domain may be a cause.
Situation 0 is the real one.
Words, one part for each situation: Q, a set of things, which may be out of
the domain, standing for "knows", "chooses", "aims", "chooses what it
knows"; K, the things that know; C, F, A, pairs (x, y): x chooses y, x
produces y in view of something, x chooses y and knows y; P, pairs (y, x):
y is a part of x. Extensions are free: a limit is a premise. A class with a
star keeps, for each word, the extensions that respect its limits.

Usage: check_m4_rc.py [--check NAME | --mutant CHECK NAME | --all | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]


CACHE = {}


def closure(pairs):
    if pairs not in CACHE:
        reach = set(pairs)
        while True:
            more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
            if not more:
                break
            reach |= more
        CACHE[pairs] = frozenset(reach)
    return CACHE[pairs]


class Model:
    def __init__(self, n, doms, causes, words=None):
        self.n, self.doms, self.causes, self.words = n, doms, causes, words or {}
        self.k = range(len(doms))
        self.inev = frozenset.intersection(*doms)
        self.some = frozenset.union(*doms)
        self.eff = [frozenset(x for _, x in c) for c in causes]
        self.reach = [closure(c) for c in causes]
        self.nec = self.inev - frozenset.union(*self.eff)
        self.G = bool(self.nec)

    def having(self, words):
        other = object.__new__(Model)
        other.__dict__.update(self.__dict__)
        other.words = words
        return other

    def cont(self, s):
        return self.doms[s] - self.inev

    def show(self):
        return " / ".join(f"{sorted(self.doms[s])} {sorted(self.causes[s])}" for s in self.k) + "".join(
            f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


def models(name):
    n, k = {"A": (3, 2), "B": (2, 3), "E": (2, 2), "T": (3, 2), "D": (4, 2)}[name[0]]
    sits = [(d, c) for d in subsets(range(n)) for c in subsets((y, x) for x in d for y in range(n) if y != x)
            if name[0] not in "TD" or not any(a == b for a, b in closure(c)) and (name[0] == "T" or all(y in d for y, _ in c))]
    for combo in itertools.product(sits, repeat=k):
        yield Model(n, [d for d, _ in combo], [c for _, c in combo])


def options(m, w, s, limits):
    everything = [(x, y) for x in range(m.n) for y in range(m.n)]
    d = m.doms[s]
    if w in "QN":
        return subsets(range(m.n))
    if w == "K":
        return subsets(d if "Lim_K1" in limits else range(m.n))
    if w in "CA":
        if "Lim_C1" in limits:
            everything = [p for p in m.causes[s] if p[0] in d]
        if "Lim_C2" in limits:
            everything = [p for p in everything if any(p[0] in m.doms[t] and p not in m.causes[t] for t in m.k)]
        if w == "A" and "Lim_K1" in limits:
            everything = [p for p in everything if set(p) <= d]
        return subsets(everything)
    if w == "F":
        return subsets([p for p in m.reach[s] if p[0] in d] if "Lim_F1" in limits else everything)
    if s:
        return [frozenset()]
    parts = [p for p in everything if set(p) <= d and ("Lim_P2" not in limits or p[0] != p[1])]
    return [p for p in subsets(parts) if "Lim_P3" not in limits or closure(p) == p]


LIMITS = {"C": {"Lim_C1", "Lim_C2"}, "A": {"Lim_C1", "Lim_C2", "Lim_K1"}, "K": {"Lim_K1"}, "F": {"Lim_F1"},
          "P": {"Lim_P2", "Lim_P3"}, "Q": set(), "N": set()}
EVERY = set().union(*LIMITS.values())


def extensions(m, words, limits):
    per = [list(itertools.product(*[options(m, w, s, limits) for s in m.k])) for w in words]
    for combo in itertools.product(*per):
        yield m.having(dict(zip(words, combo)))


H, WORDS = {}, {}


def plain(name, f, words=""):
    H[name], WORDS[name] = f, words


ALL = lambda f: lambda m: all(f(m, s) for s in m.k)
IN_R = lambda f: lambda m: f(m, 0)


def both(name, f, words=""):
    plain(name, ALL(f), words)
    plain(f"{name} in r", IN_R(f), words)


def ends(m, s, x):
    return any(z not in m.eff[s] for z, y in m.reach[s] if y == x)


def varies(m, x):
    return any(x in m.doms[t] and p[0] == x and x in m.doms[s] and p not in m.causes[t]
               for s in m.k for p in m.causes[s] for t in m.k)


def joined(m, s, x, y):
    r = m.reach[s]
    return (x, y) in r or (y, x) in r or any((z, x) in r and (z, y) in r for z in range(m.n) if z not in (x, y))


plain("G", lambda m: m.G)
plain("not G", lambda m: not m.G)
plain("impossible", lambda m: False)
plain("E1", lambda m: bool(m.doms[0]))
plain("contingent", lambda m: bool(m.cont(0)))
both("Pr_c", lambda m, s: m.cont(s) <= m.eff[s])
both("Pc", lambda m, s: all(y in m.doms[s] for y, _ in m.causes[s]))
both("(b)", lambda m, s: not any(a == b for a, b in m.reach[s]))
both("(b_fin)", lambda m, s: all(ends(m, s, x) for x in m.doms[s] & m.eff[s]))
both("(b_ens)", lambda m, s: all(any(not any((y, x) in m.causes[s] for y in e) for x in e) for e in subsets(range(m.n)) if e))
plain("(b_L4)", lambda m: all(ends(m, s, x) for s in m.k for x in m.inev & m.eff[s]))
plain("Pn_i", lambda m: all(p in m.causes[t] for s in m.k for p in m.causes[s] if p[1] in m.inev and p[0] in m.some for t in m.k))
plain("Nec", lambda m: m.some == m.inev)
for r_, tag in (("causes", "d"), ("reach", "s")):
    both(f"H2_{tag}", lambda m, s, r_=r_: not m.G or all(any((g, c) in getattr(m, r_)[s] for g in m.nec) for c in m.cont(s)))
    both(f"H2_u{tag}", lambda m, s, r_=r_: all((g, c) in getattr(m, r_)[s] for c in m.cont(s) for g in m.nec))
both("Uc", lambda m, s: all(sum(p[1] == x for p in m.causes[s]) <= 1 for x in m.doms[s]))
plain("Cnst", lambda m: not any(varies(m, g) for g in m.nec))
plain("Cnst_i", lambda m: not any(varies(m, g) for g in m.inev))
plain("not Cnst_i", lambda m: any(varies(m, g) for g in m.inev))
plain("Uniq", lambda m: len(m.nec) <= 1)
plain("Plur", lambda m: len(m.nec) >= 2)
plain("Fond", lambda m: all(any(all((g, c) in m.reach[s] for c in m.cont(s)) for g in m.nec) for s in m.k))
both("Conn", lambda m, s: all(joined(m, s, x, y) for x, y in itertools.combinations(m.doms[s], 2)))
plain("Sep", lambda m: any(not joined(m, 0, x, y) for x, y in itertools.combinations(m.cont(0), 2)))
plain("(c'_tot)", lambda m: any(not m.cont(s) for s in m.k))
plain("a contingent everywhere", lambda m: all(m.cont(s) for s in m.k))
plain("two things in r", lambda m: len(m.doms[0]) >= 2)
plain("a nec. variable cause", lambda m: any(varies(m, g) for g in m.nec))
plain("an inev. variable cause", lambda m: any(varies(m, g) for g in m.inev))
plain("a nec. is a cause", lambda m: any(p[0] in m.nec for c in m.causes for p in c))
plain("a nec. causes an inev.", lambda m: any(p[0] in m.nec and p[1] in m.inev for c in m.causes for p in c))
plain("every inev. is nec.", lambda m: m.inev == m.nec)
plain("a foundation in r", lambda m: any((g, c) in m.reach[0] for g in m.nec for c in m.cont(0)))

plain("Lim_C1", lambda m: all(p[0] in m.doms[s] and p in m.causes[s] for w in "CA" if w in m.words for s in m.k for p in m.words[w][s]))
plain("Lim_C2", lambda m: all(any(p[0] in m.doms[t] and p not in m.causes[t] for t in m.k)
                              for w in "CA" if w in m.words for s in m.k for p in m.words[w][s]))
plain("Lim_K1", lambda m: all(("K" not in m.words or m.words["K"][s] <= m.doms[s]) and
                              all(set(p) <= m.doms[s] for p in m.words.get("A", {s: ()})[s]) for s in m.k))
plain("Lim_F1", lambda m: all(p[0] in m.doms[s] and p in m.reach[s] for s in m.k for p in m.words["F"][s]), "F")
plain("Lim_P1", lambda m: all(set(p) <= m.doms[s] for s in m.k for p in m.words["P"][s]), "P")
plain("Lim_P2", lambda m: all(a != b for e in m.words["P"] for a, b in e), "P")
plain("Lim_P3", lambda m: all(closure(e) == e for e in m.words["P"]), "P")
LATE = {"Lim_C1", "Lim_C2", "Lim_K1"}

WHO = {"Q": lambda m, s: m.words["Q"][s], "K": lambda m, s: m.words["K"][s]}
for w_ in "CFA":
    WHO[w_] = lambda m, s, w_=w_: {p[0] for p in m.words[w_][s]}
for w_, who in WHO.items():
    plain(f"{w_} exists", lambda m, who=who: all(who(m, s) <= m.doms[s] for s in m.k), w_)
    plain(f"some {w_} in r", lambda m, who=who: bool(who(m, 0) & m.doms[0]), w_)
    plain(f"a contingent {w_} in r", lambda m, who=who: bool(who(m, 0) & m.cont(0)), w_)
    both(f"Tr_{w_}", lambda m, s, who=who: all(y in who(m, s) for y, x in m.causes[s] if x in who(m, s) & m.doms[s]), w_)
    both(f"Ex_{w_}", lambda m, s, who=who: all(any((z, x) in m.causes[s] for z in who(m, s)) for x in who(m, s) & m.doms[s] & m.eff[s]), w_)
    both(f"Or_{w_}", lambda m, s, who=who: all(any((z, x) in m.reach[s] for z in who(m, s)) for x in who(m, s) & m.doms[s] & m.eff[s]), w_)
    both(f"dep_{w_}", lambda m, s, who=who: who(m, s) <= m.eff[s], w_)
    plain(f"not dep_{w_}", lambda m, who=who: any(who(m, s) - m.eff[s] for s in m.k), w_)
    plain(f"GP_{w_}", lambda m, who=who: any(who(m, s) & m.nec for s in m.k), w_)
    plain(f"GP_{w_} in r", lambda m, who=who: bool(who(m, 0) & m.nec), w_)
    plain(f"GI_{w_}", lambda m, who=who: m.G and not any(who(m, s) & m.nec for s in m.k), w_)
    plain(f"H3_{w_}", lambda m, who=who: all(any(g in who(m, s) for s in m.k) for g in m.nec), w_)
    plain(f"non-H3_{w_}", lambda m, who=who: not any(who(m, s) & m.nec for s in m.k), w_)
    plain(f"H3_{w_} everywhere", lambda m, who=who: all(g in who(m, s) for s in m.k for g in m.nec), w_)
    plain(f"the only nec. is {w_} in r", lambda m, who=who: len(m.nec) == 1 and m.nec <= who(m, 0), w_)


def known_and(m, x, words):
    return any(x in m.words["K"][s] and any(p[0] == x for w in words for p in m.words[w][s]) for s in m.k)


plain("H3_KV", lambda m: all(known_and(m, g, "CF") for g in m.nec), "KCF")
plain("GP_KV", lambda m: any(known_and(m, g, "CF") for g in m.nec), "KCF")
plain("GI_KV", lambda m: m.G and not any(known_and(m, g, "CF") for g in m.nec), "KCF")
both("ChV", lambda m, s: all(p in m.words["C"][s] for p in m.causes[s] if p[0] in m.nec and any(p not in m.causes[t] for t in m.k)), "C")
both("ChT", lambda m, s: all(p in m.words["C"][s] for p in m.causes[s] if p[0] in m.nec), "C")
both("Prov", lambda m, s: all(any(p[1] == c for p in m.words["F"][s]) for c in m.cont(s)), "F")
plain("Has", lambda m: not any(m.words["F"]), "F")
plain("Has_c", lambda m: not any(p[0] in m.nec and p[1] in m.cont(s) for s in m.k for p in m.words["F"][s]), "F")

parts = lambda m, x, s=0: {y for y, z in m.words["P"][s] if z == x}
worlds = lambda m, s=0: [x for x in m.doms[s] if m.doms[s] - {x} <= parts(m, x, s)]
both("TP", lambda m, s: all(p in m.causes[s] for p in m.words["P"][s]), "P")
both("PdT", lambda m, s: all((x, y) in m.causes[s] for y, x in m.words["P"][s]), "P")
both("Ptc", lambda m, s: not any(p in m.causes[s] for p in m.words["P"][s]), "P")
plain("Mo", lambda m: bool(worlds(m)), "P")
plain("Mct", lambda m: all(x not in m.inev for x in worlds(m)), "P")
plain("one world-thing at most", lambda m: all(len(worlds(m, s)) <= 1 for s in m.k), "P")
plain("causes of the world-thing are parts", lambda m: all(y in parts(m, x, s) for s in m.k for x in worlds(m, s) for y, z in m.causes[s] if z == x), "P")
plain("world-thing nec.", lambda m: any(x in m.nec for x in worlds(m)), "P")
for s_ in (0, 1):
    plain(f"Reg({s_})", lambda m, s=s_: not m.G or any(m.nec - {t} <= parts(m, t, s) for t in m.nec), "P")
    plain(f"Uniq_max({s_})", lambda m, s=s_: sum(not any((g, h) in m.words["P"][s] for h in m.nec if h != g) for g in m.nec) <= 1, "P")
plain("Reg", H["Reg(0)"], "P")
plain("Uniq_max", H["Uniq_max(0)"], "P")
plain("Reg_i", lambda m: not m.inev or any(m.inev - {t} <= parts(m, t) for t in m.inev), "P")
plain("a composite is nec.", lambda m: any(p[1] in m.nec for e in m.words["P"] for p in e), "P")
plain("a nec. part of a nec.", lambda m: any(set(p) <= m.nec for e in m.words["P"] for p in e), "P")
kall = lambda m: [k for k in m.doms[0] if m.cont(0) and parts(m, k) == m.cont(0)]
kone = lambda m: [k for k in m.doms[0] if m.cont(0) - {k} and parts(m, k) == m.cont(0) - {k}]
plain("k of all contingents", lambda m: bool(kall(m)), "P")
plain("k of the others", lambda m: bool(kone(m)), "P")
plain("k of the others is contingent", lambda m: any(k in m.cont(0) for k in kone(m)), "P")

nature = lambda m, x: all(x in m.words["N"][s] for s in m.k)
plain("Idn", lambda m: all(nature(m, g) != nature(m, h) for g, h in itertools.combinations(m.nec, 2)), "N")
plain("Mn", lambda m: len({nature(m, g) for g in m.nec}) <= 1, "N")
both("contact", lambda m, s: all((x, y) in closure(m.causes[s] | {(b, a) for a, b in m.causes[s]}) for x, y in itertools.combinations(m.doms[s], 2)))
both("Uniq_f", lambda m, s: sum(all((g, c) in m.reach[s] for c in m.cont(s)) for g in m.nec) <= 1)
plain("each chooser is a variable cause", lambda m: all(varies(m, p[0]) for e in m.words["C"] for p in e), "C")
plain("GI_Q or GP_Q", lambda m: H["GI_Q"](m) or H["GP_Q"](m), "Q")
VACUOUS = ["Uniq", "Uniq_max", "Uniq_f", "H2_d", "H2_s", "H2_us", "H2_ud", "Idn", "Mn", "Reg", "Has_c", "Cnst", "ChV", "ChT", "H3_Q", "non-H3_Q"]
for v_ in VACUOUS:
    plain(f"not {v_}", lambda m, v_=v_: not H[v_](m), WORDS[v_])

CHECKS, MUTANTS, SHARED = {}, {}, {}


def implies(classes, premises, conclusion, first=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS[p] for p in premises + [conclusion]))))
    core = [H[p] for p in premises if not WORDS[p] and p not in LATE]
    late = [H[p] for p in premises if WORDS[p] or p in LATE]
    goal = H[conclusion]
    for c in classes.split():
        limits = (EVERY if c.endswith("*") else set()) | set(premises)
        for m in models(c):
            if all(f(m) for f in core):
                for e in (extensions(m, words, limits) if words else [m]):
                    if all(f(e) for f in late):
                        count += 1
                        if not goal(e):
                            bad, example = bad + 1, example or e.show()
                            if first:
                                return count, bad, example
    return count, bad, example


def route(name, classes, premises, conclusion, unused=(), mutant_classes=None, at={}):
    CHECKS[name] = lambda: implies(classes, premises, conclusion)
    where = lambda p: at.get(p) or mutant_classes or ("E A*" if p.startswith("Lim") else classes)
    MUTANTS[name] = {f"without {p}": (lambda p=p: implies(where(p), [q for q in premises if q != p], conclusion, True))
                     for p in premises if p not in unused}


def follows(name, classes, premise, conclusions, other):
    """premise gives each conclusion; the mutant asks for one that does not follow."""
    def run(goals=conclusions):
        total = [implies(classes, premise, g) for g in goals]
        wrong = [g for g, t in zip(goals, total) if t[1] or not t[0]]
        return min(t[0] for t in total), len(wrong), str(wrong) if wrong else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"{o} added": (lambda o=o: run(conclusions + [o])) for o in other}


def no_model(name, classes, premises):
    def run():
        size = sum(1 for c in classes.split() for _ in models(c))
        return (size,) + implies(classes, premises, "impossible")[1:]
    CHECKS[name] = run
    MUTANTS[name] = {f"without {p}": (lambda p=p: implies(classes, [q for q in premises if q != p], "impossible", True)) for p in premises}


EV = ["Pr_c", "Pc", "Pn_i"]
FIN = ["Pr_c", "Pc", "(b)", "Pn_i"]
ENS = ["Pr_c", "Pc", "(b_ens)", "Pn_i"]

route("L16 (a), T53 (b), (g): some Q, Or_Q, (b)", "A B", ["some Q in r", "Or_Q in r"] + FIN, "GP_Q in r")
route("L16 (a), R4: some Q, Or_Q, (b_ens)", "A B", ["some Q in r", "Or_Q in r"] + ENS, "GP_Q in r")
route("L16 (a): some Q, Tr_Q, (b_fin)", "A B", ["some Q in r", "Tr_Q in r", "Pr_c", "Pc", "(b_fin)", "Pn_i"], "GP_Q in r")
route("L16 (b), T54 (a), (e), (f): dep_Q, G", "A B", ["G", "dep_Q"], "GI_Q")
route("L16 (c), second way", "A B", ["non-H3_Q", "Q exists"] + EV, "dep_Q")
route("T53 (f): not dep_Q", "A B", ["not dep_Q", "Q exists"] + EV, "GP_Q")
follows("T53 (f): GP_Q gives not dep_Q", "A B", ["GP_Q"], ["not dep_Q", "G"], ["not dep_Q", "some Q in r"][1:])
for w_, lim in (("K", ["Lim_K1"]), ("C", ["Lim_C1"]), ("F", ["Lim_F1"]), ("A", ["Lim_C1"])):
    small = "E"
    route(f"T53 (f): not dep_{w_} with {lim[0]}", small, [f"not dep_{w_}"] + lim + EV, f"GP_{w_}", at={"Pc": "A*"})
    route(f"T54, equivalence: non-H3_{w_} gives dep_{w_} with {lim[0]}", small, [f"non-H3_{w_}"] + lim + EV, f"dep_{w_}", at={"Pc": "A*"})
no_model("T55 (a): some Q, Or_Q, dep_Q, (b)", "A B", ["some Q in r", "Or_Q in r", "dep_Q", "(b)"])
no_model("T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens)", "A B", ["some Q in r", "Or_Q in r", "dep_Q", "(b_ens)"])
no_model("T55 (a): some Q, Tr_Q, dep_Q, (b_fin)", "A B", ["some Q in r", "Tr_Q in r", "dep_Q", "(b_fin)"])
route("T55 (b): H3_Q, dep_Q", "A B", ["H3_Q", "dep_Q"], "not G")
route("T53 (h): G, H2_s, Tr_Q, a contingent Q", "A B", ["G", "H2_s in r", "Tr_Q in r", "a contingent Q in r"], "GP_Q in r")
route("T53 (h): G, Conn, Tr_Q, some Q", "A B", ["G", "Conn in r", "Tr_Q in r", "some Q in r"], "GP_Q in r")

route("T49 (f): Reg, TP", "A", ["Reg", "TP in r"], "Uniq")
route("T49 (f): Reg, PdT", "A", ["Reg", "PdT in r"], "Uniq")
route("T49 (f): Uniq gives Reg", "A", ["Uniq"], "Reg")
route("T49 (g): Reg_i, PdT", "A", ["Reg_i", "PdT in r"], "Uniq")
route("T49 (h): Conn, Cnst_i, a contingent", "A B", ["Conn in r", "Cnst_i", "contingent"], "not G")
route("T49 (h): Sep, H2_u", "A", ["Sep", "H2_us in r"], "not G")
route("T49 (h): Sep, H2_u direct", "A", ["Sep", "H2_ud in r"], "not G")
route("T49 (e): H2_s, Uniq give H2_u", "A B", ["H2_s", "Uniq"], "H2_us")
route("T49 (e): G, H2_s, Uniq give Fond", "A B", ["G", "H2_s", "Uniq"], "Fond", at={"Uniq": "D"})
no_model("T50 (b): TP and a composite necessary", "A", ["TP", "a composite is nec."])
route("T50 (c): Lim_P2, a necessary part of a necessary", "E", ["Lim_P2", "a nec. part of a nec."], "Plur")
route("T50 (d): Reg gives Uniq_max", "A", ["Reg"], "Uniq_max")
route("T50 (e): G, H2_s, Sep", "D", ["G", "H2_s in r", "Sep"], "Plur")
no_model("T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r", "A B", ["Cnst_i", "contingent", "Pr_c in r", "Pc in r", "(b) in r"])
route("T51 (f), new form", "A B", ["E1", "Cnst_i", "Pr_c", "Pc", "(b)"], "G")
route("T51 (g)", "A B", ["not Cnst_i"] + ["Pn_i", "Pc", "(b_L4)"], "G")
route("T51 (d)", "A B", ["Cnst_i", "H2_s in r", "contingent"], "not G")
route("T51 (c)", "A B", ["Cnst", "H2_d in r", "contingent"], "not G")

route("T53 (a): G, H2_d, a contingent, ChV", "E A* B*", ["G", "H2_d in r", "contingent", "ChV in r"], "GP_C in r")
route("T53 (a): G, H2_s, a contingent, ChT in r", "E A* B*", ["G", "H2_s in r", "contingent", "ChT in r"], "GP_C in r")
route("T53, H3_C: H2_u direct, a contingent, ChV", "E A* B*", ["H2_ud in r", "contingent", "ChV in r"], "H3_C")
route("T53 (e): Prov, E1", "E T", ["E1", "Prov", "Lim_F1", "Pc", "(b)", "Pn_i"], "G", mutant_classes="E")
route("T53 (e): Prov in r is enough", "E T", ["E1", "Prov in r", "Lim_F1", "Pc", "(b)", "Pn_i"], "G", mutant_classes="E")
route("T53 (c): Prov, a contingent, Or_F", "E T", ["contingent", "Prov", "Or_F in r", "Lim_F1", "Pc", "(b)", "Pn_i"], "GP_F in r", mutant_classes="E T")
route("T53 (c): Prov gives Pr_c", "E B T", ["Prov", "Lim_F1"], "Pr_c", mutant_classes="E")

route("T54 (c): G, Cnst", "E A B", ["G", "Cnst", "Lim_C1", "Lim_C2"], "GI_C", mutant_classes="E")
route("T54 (c), KC: G, Cnst", "E A B", ["G", "Cnst", "Lim_C1", "Lim_C2"], "GI_A", mutant_classes="E")
route("T54 (d): G, Has", "E", ["G", "Has"], "GI_F")
route("T54 (g): G, Nec, Pn_i", "E A B", ["G", "Nec", "Pn_i", "Lim_C1", "Lim_C2"], "GI_C", unused=("G",), mutant_classes="E")
route("T54 (g): Nec, Pn_i give Cnst", "A B", ["Nec", "Pn_i"], "Cnst")
no_model("T54 (g): Nec and a contingent", "A B", ["Nec", "contingent"])
route("T55 (d): H3_F, Has", "E", ["H3_F", "Has"], "not G")
for w_ in "CA":
    route(f"T55 (g): H3_{w_}, Nec, Pn_i", "E A B", [f"H3_{w_}", "Nec", "Pn_i", "Lim_C1", "Lim_C2"], "not G", mutant_classes="E")
    route(f"T55 (i): H3_{w_}, Cnst", "E A B", [f"H3_{w_}", "Cnst", "Lim_C1", "Lim_C2"], "not G", mutant_classes="E")
route("T55 (h): H3_C everywhere, Pn_i, (c'_tot)", "E A B", ["H3_C everywhere", "Pn_i", "(c'_tot)", "Lim_C1", "Lim_C2"], "not G", mutant_classes="E T*")
route("T56: G, H3_C everywhere, Pn_i", "E A B", ["G", "H3_C everywhere", "Pn_i", "Lim_C1", "Lim_C2"], "a contingent everywhere", mutant_classes="E T*")
for w_ in "CA":
    route(f"R11: some {w_} in r, Pn_i give a contingent in r", "E A B", [f"some {w_} in r", "Pn_i", "Lim_C1", "Lim_C2"], "contingent", mutant_classes="E")
route("ChV and non-H3_C give Cnst", "E A* B*", ["ChV", "non-H3_C"], "Cnst")
route("Cnst gives ChV", "E A* B*", ["Cnst"], "ChV")
plain("no nec. causes an inev.", lambda m: not H["a nec. causes an inev."](m))
route("ChT, Lim_C2, Pn_i: no necessary causes an inevitable", "E A B", ["ChT", "Lim_C2", "Lim_C1", "Pn_i"], "no nec. causes an inev.", unused=("Lim_C1",), mutant_classes="E")
route("ChT, Lim_C2, Pn_i, without Lim_C1", "E", ["ChT", "Lim_C2", "Pn_i"], "no nec. causes an inev.")
route("ChT, Lim_C2, Pn_i, Pc, (b_L4)", "E A*", ["ChT", "Lim_C2", "Pn_i", "Pc", "(b_L4)"], "every inev. is nec.", mutant_classes="E")

route("T57 (a): Lim_P2, Lim_P3", "A", ["Lim_P2", "Lim_P3"], "one world-thing at most")
route("T57 (b): Pc", "A", ["Pc"], "causes of the world-thing are parts")
route("T57 (d): Mo, Ptc", "A", ["Mo", "Ptc in r", "Pr_c in r", "Pc", "Pn_i"], "world-thing nec.")
route("T57 (d): Mo, PdT, Acyc", "A", ["Mo", "PdT in r", "(b) in r", "Pr_c in r", "Pc", "Pn_i"], "G", unused=("PdT in r",))
route("T57 (d): PdT, Acyc give Ptc", "A", ["PdT in r", "(b) in r"], "Ptc in r")
route("T57 (e): Mo, PdT, Mct", "A", ["Mo", "PdT in r", "Mct"], "not G")
route("T57 (e): Mo, H2_s, Ptc, Mct", "A", ["Mo", "H2_s in r", "Ptc in r", "Mct"], "not G")
route("T57 (e): Mo, Cnst, TP, Mct", "A", ["Mo", "Cnst", "TP in r", "Mct"], "not G")
route("T57 (e): Mo, Cnst, PdT, a contingent", "A", ["Mo", "Cnst", "PdT in r", "contingent"], "not G")
route("T57 (e): Mo, PdT, TP, two things", "A", ["Mo", "PdT in r", "TP in r", "two things in r"], "not G")
no_model("T57 (e), R11: Mo, PdT, TP, two things, (b)", "A", ["Mo", "PdT in r", "TP in r", "two things in r", "(b) in r"])
route("T57 (f): k, tout de tous les contingents", "A", ["k of all contingents", "Lim_P2", "Pn_i", "Pc", "(b_L4)"], "G", mutant_classes="E A")
route("T57 (g): k, tout des autres contingents", "A", ["k of the others", "Ptc in r", "Pr_c in r", "Pn_i", "Pc", "(b_L4)"], "G")
route("T57 (g), mirror found: k contingent, PdT, Uc, H2_d", "A", ["k of the others is contingent", "PdT in r", "Uc in r", "H2_d in r"], "not G")

NOT_G = ["Uniq", "H2_d", "H2_s", "H2_ud", "H2_us", "Cnst"]
follows("Table C: what not G gives, no word", "A B", ["not G"], NOT_G, ["Cnst_i", "contingent", "Conn", "Uc", "E1", "Nec", "Pn_i"])
follows("Table C: what not G gives, parts", "A", ["not G"], ["Uniq_max", "Reg"], ["Reg_i", "Mo", "PdT in r", "TP in r", "Mct", "Ptc in r"])
follows("Table C: what not G gives, choice", "E A* B*", ["not G"], ["ChV", "ChT", "H3_C", "non-H3_C", "H3_C everywhere"], ["dep_C"])
follows("Table C: what not G gives, aim", "E", ["not G"], ["Has_c", "H3_F", "non-H3_F"], ["Has", "Prov"])
follows("Table C: what not G gives, KV", "E*", ["not G"], ["H3_KV"], ["GP_KV"])
follows("Table C: G gives E1", "A B", ["G"], ["E1"], ["contingent"])
follows("Table C: what GP_Q in r gives", "A B", ["GP_Q in r"], ["G", "some Q in r", "not dep_Q"], ["Or_Q in r", "Tr_Q in r"])
follows("Table C: what GI_Q gives", "A B", ["GI_Q"], ["G", "non-H3_Q"], ["dep_Q", "H3_Q"])
follows("Table C: Plur gives G", "A B", ["Plur"], ["G"], ["Sep"])
route("Table C: Conn in r under L7", "A B", ["Uniq"] + FIN, "Conn in r")
route("Table C: Conn in r gives Uniq", "A B", ["Conn in r"], "Uniq")
route("Table C: the only necessary being is Q in r gives Or_Q under L7", "A B", ["the only nec. is Q in r"] + FIN, "Or_Q in r", unused=("(b)",))
route("Table C: Or_Q, Uniq give it", "A B", ["Uniq", "some Q in r", "Or_Q in r"] + FIN, "the only nec. is Q in r")


def characterise(kind, limits_k=False, shift=False):
    """T52 (c): on each model, GI_L in every extension that respects the limits, if and only if G and the condition."""
    count, bad, example = 0, 0, ""
    for c in ("E", "B", "A"):
        for m in models(c):
            cause = any(p[0] in m.nec for e in m.causes for p in e)
            wanted = m.G and {"C": H["Cnst"](m), "A": H["Cnst"](m), "F": not cause, "KV": not cause, "K": False}[kind]
            if shift:
                wanted = m.G and {"C": not cause, "A": not cause, "F": H["Cnst"](m), "KV": H["Cnst"](m), "K": True}[kind]
            lim = {"Lim_C1", "Lim_C2", "Lim_F1", "Lim_K1"} if limits_k else {"Lim_C1", "Lim_C2", "Lim_F1"}
            if kind == "KV":
                if c == "A":
                    continue
                words, goal = "KCF", "GI_KV"
            else:
                words, goal = kind, f"GI_{kind}"
            always = all(H[goal](e) for e in extensions(m, words, lim))
            empty = all(not H[g](m.having({w: tuple(frozenset() for _ in m.k) for w in words}))
                        for g in ([f"GP_{kind}"] if kind != "KV" else ["GP_KV"]))
            count += 1
            if always != wanted or not empty:
                bad, example = bad + 1, example or m.show()
    return count, bad, example


for kind in ("C", "A", "F", "KV", "K"):
    for lk in (False, True):
        name = f"T52 (c), R3: exact condition for GI_{kind}{', Lim_K1 kept' if lk else ''}"
        CHECKS[name] = lambda kind=kind, lk=lk: characterise(kind, lk)
        MUTANTS[name] = {"the other condition": lambda kind=kind, lk=lk: characterise(kind, lk, True)}


def without_limits(spoil=False):
    """T52 (b): without a limit, neither GP_L nor GI_L is forced."""
    count, bad, example = 0, 0, ""
    for c in ("E", "B", "A"):
        for m in models(c):
            count += 1
            blank = tuple(frozenset() for _ in m.k)
            full = (frozenset((g, g) for g in m.nec),) + blank[1:]
            low = m.having({"K": blank, "C": blank, "F": blank, "A": blank})
            high = m.having({"K": (m.nec,) + blank[1:], "C": full, "F": full, "A": full})
            for w in ("K", "C", "F", "A", "KV"):
                if H[f"GP_{w}"](low) or H[f"GI_{w}"](high) or (spoil and not H["Lim_C1"](high)):
                    bad, example = bad + 1, example or m.show()
                    break
    return count, bad, example


CHECKS["T52 (b): no limit, words on the necessary being itself"] = without_limits
MUTANTS["T52 (b): no limit, words on the necessary being itself"] = {"Lim_C1 asked": lambda: without_limits(True)}


def lemma(ascent=True):
    """(b_ens) with Or_Q: every relation on 2 to 4 things, every Q."""
    count, bad, example = 0, 0, ""
    for n in (2, 3, 4):
        pairs = [(y, x) for x in range(n) for y in range(n) if x != y]
        for rel in subsets(pairs):
            reach = closure(rel)
            eff = {x for _, x in rel}
            for q in subsets(range(n)):
                if not q or not q <= eff:
                    continue
                if ascent and not all(any((z, x) in reach for z in q) for x in q):
                    continue
                count += 1
                e = {x for x in range(n) if x in q or any((z, x) in reach for z in q)}
                if not all(any((y, x) in rel for y in e) for x in e):
                    bad, example = bad + 1, example or f"{sorted(rel)} {sorted(q)}"
    return count, bad, example


CHECKS["L16 (a), R4: the set used with (b_ens)"] = lemma
MUTANTS["L16 (a), R4: the set used with (b_ens)"] = {"without Or_Q": lambda: lemma(False)}


def read(text):
    fields = [f.strip() for f in text.split(";")]
    doms = [frozenset(d.split()) for d in fields[0].split("/")]
    raw = {}
    for f in fields[1:]:
        tag, body = f.split(":", 1)
        raw[tag.strip()] = [tuple(tuple(p.split(">")) for p in b.split()) for b in (body.split("/") + [""] * len(doms))[:len(doms)]]
    names = list(dict.fromkeys([a for d in doms for a in sorted(d)] + [a for e in raw.values() for b in e for p in b for a in p]))
    num = {a: i for i, a in enumerate(names)}
    code = lambda t: tuple(frozenset(tuple(num[a] for a in p) for p in b) for b in raw.get(t, [()] * len(doms)))
    words = {w: code(w) for w in "CAFP"}
    words["K"] = tuple(frozenset(p[0] for p in b) for b in code("K"))
    for w in "QN":
        words[w] = tuple(frozenset(p[0] for p in b) for b in code(w))
    return Model(max(1, len(names)), [frozenset(num[a] for a in d) for d in doms], list(code("cause")), words)


def value(m, w):
    return H[w.lstrip("~")](m) != w.startswith("~")


LIMS = "Lim_C1, Lim_C2, Lim_K1, Lim_F1, Lim_P1, Lim_P2, Lim_P3"


def table(name, premises, conclusion, common, rows, also=()):
    """The common model has every premise; each witness has all but one, and not the conclusion.
    The limits hold in every line, unless the line drops one."""
    lines = [(common, premises + ([conclusion] if conclusion != "not G" else ["not G"]))]
    for dropped, text in rows:
        lines.append((text, [p for p in premises if p != dropped] + [f"~{dropped}", f"~{conclusion}"]))
    lines += [(t, w.split(", ")) for t, w in also]

    def run(spoil=None):
        bad = []
        for i, (text, wanted) in enumerate(lines):
            m = read(text)
            dropped = rows[i - 1][0] if 0 < i <= len(rows) else ""
            free = {dropped, "Lim_C2"} if dropped == "Lim_C1" and "Lim_C2" not in premises else {dropped}
            wanted = wanted + ([l for l in LIMS.split(", ") if l not in free and f"~{l}" not in wanted] if i <= len(rows) else [])
            if spoil == i:
                j = len(premises) if i <= len(rows) else 0
                wanted = [w if k != j else (w[1:] if w[0] == "~" else "~" + w) for k, w in enumerate(wanted)]
            bad += [(text, w) for w in wanted if not value(m, w)]
        return len(lines), len(bad), str(bad[:4]) if bad else ""
    missing = [p for p in premises if p not in [d for d, _ in rows]]
    CHECKS[name] = run
    MUTANTS[name] = {f"line {i}": (lambda i=i: run(i)) for i in range(len(lines))}
    if missing:
        SHARED[name] = missing


N = "g c / g ; cause: g>c"
CH = "Pr_c, Pc, (b), Pn_i"
PCZ = "z / z ; cause: / y>z"
PNZ = "z u / z u ; cause: z>u / u>z"
UNI = [("Conn in r", "g h c / g h ; cause: g>c h>c")]
table("w T49 (a)", ["Conn in r"], "Uniq", N, UNI)
table("w T49 (b)", ["contingent", "H2_us", "Uc in r"], "Uniq", N, [
    ("contingent", "g h / g h"), ("H2_us", "g h c / g h ; cause: g>c"), ("Uc in r", "g h c / g h ; cause: g>c h>c")])
table("w T49 (d)", ["Mo", "PdT in r"], "Uniq", "m a / m ; P: a>m ; cause: m>a", [("Mo", "g h / g h"), ("PdT in r", "m g / m g ; P: g>m")])
table("w T49 (e)", ["H2_s", "Uniq"], "H2_us", N, [("H2_s", "g v / g"), ("Uniq", "g h c / g h ; cause: g>c")],
      [("a /", "H2_s, Uniq, H2_us, ~G, ~Fond"), ("g h c d / g h ; cause: g>c h>d", "G, H2_s, ~Uniq, ~Fond"), ("g v / g", "G, Uniq, ~H2_s, ~Fond")])
GM = "g m / g m ; P: g>m / g>m"
for rel in ("TP", "PdT"):
    table(f"w T49 (f), {rel}", ["Reg", rel], "Uniq", N, [("Reg", "g h / g h"), (rel, GM)])
table("w T49 (g)", ["Reg_i", "PdT"], "Uniq", N, [("Reg_i", "g h / g h"), ("PdT", GM)],
      [("g h t / g h t ; cause: g>t h>t / g>t h>t ; P: g>t h>t / g>t h>t", "Reg_i, TP, ~Uniq, Pn_i, Pc, (b), ~Reg")])
table("w T49 (h), Conn", ["Conn in r", "Cnst_i", "contingent"], "not G", "a /", [("Conn in r", "g v / g"), ("Cnst_i", N), ("contingent", "a")])
table("w T49 (h), Sep", ["Sep", "H2_us"], "not G", "c d /", [("Sep", N), ("H2_us", "g c d / g")])
table("w T50 (a)", ["Sep", "Pr_c", "Pc", "(b)", "Pn_i"], "Plur", "g h c d / g h ; cause: g>c h>d", [
    ("Sep", "g c d / g ; cause: g>c g>d"), ("Pr_c", "c d /"), ("Pc", "c d / ; cause: u>c v>d"),
    ("Pn_i", "z u c y v d / z u y v ; cause: z>u u>c y>v v>d / u>z v>y")])
table("w T50 (c), (d)", ["Lim_P2", "a nec. part of a nec."], "Plur", GM, [("Lim_P2", "a ; P: a>a"), ("a nec. part of a nec.", "a")],
      [(GM, "Reg, Uniq_max, ~Uniq, Lim_P1, Lim_P2, Lim_P3"),
       ("g h / g h ; P: g>h / h>g", "Reg(0), Reg(1), Uniq_max(0), Uniq_max(1), ~Uniq, Lim_P1, Lim_P2, Lim_P3")])
table("w T50 (e)", ["G", "H2_s", "Sep"], "Plur", "g h c d / g h ; cause: g>c h>d", [
    ("G", "c d /"), ("H2_s", "g c d / g"), ("Sep", "g c d / g ; cause: g>c g>d")])
table("w T51 (c)", ["Cnst", "H2_d", "contingent"], "not G", "a /", [("Cnst", N), ("H2_d", "g v / g"), ("contingent", "a")],
      [("g w c / g w ; cause: g>w w>c / g>w", "Cnst, H2_s, contingent, G, ~H2_d, an inev. variable cause, ~a nec. variable cause")])
table("w T51 (d)", ["Cnst_i", "H2_s", "contingent"], "not G", "a /", [("Cnst_i", N), ("H2_s", "g v / g"), ("contingent", "a")])
table("w T51 (f), new form", ["E1", "Cnst_i", "Pc", "Pr_c", "(b)"], "G", "a", [
    ("E1", "/"), ("Cnst_i", PNZ), ("Pc", PCZ), ("Pr_c", "a /"), ("Pr_c", "a / a w ; cause: / w>a"),
    ("(b)", "a b / a b ; cause: a>b b>a / a>b b>a"), ("(b)", "a / a v w ; cause: / w>a v>w w>v")],
      [("a / a w ; cause: / w>a", "E1, Cnst_i, Pr_c in r, Pc, (b), ~G"),
       ("a / a v w ; cause: / w>a v>w w>v", "E1, Cnst_i, Pr_c, Pc, (b) in r, ~G"),
       ("a / a w ; cause: / w>a ", "Pr_c in r, (b) in r, Pc in r, ~Pn_i, ~G")])
table("w T51 (g)", ["not Cnst_i", "Pn_i", "Pc", "(b_L4)"], "G", N, [
    ("not Cnst_i", "a /"), ("Pn_i", PNZ), ("Pc", "z c / z ; cause: z>c / y>z"), ("(b_L4)", "z y c / z y ; cause: z>y y>z z>c / z>y y>z")])
NC = N + " ; C: g>c"
table("w T53 (a), ChV", ["G", "H2_d", "contingent", "ChV"], "GP_C", NC, [("G", "a /"), ("H2_d", "g v / g"), ("contingent", "a"), ("ChV", N)])
table("w T53 (a), ChT", ["G", "H2_s", "contingent", "ChT"], "GP_C", NC, [("G", "a /"), ("H2_s", "g v / g"), ("contingent", "a"), ("ChT", N)],
      [("g w c / g w ; cause: g>w w>c / g>w", "G, H2_s, contingent, ChV, ~ChT, ~GP_C")])
table("w T53 (b)", ["some K in r", "Or_K in r", "Pr_c", "Pc", "Pn_i"], "GP_K", N + " ; K: g c", [
    ("some K in r", N), ("Or_K in r", N + " ; K: c"), ("Pr_c", "c / ; K: c"), ("Pc", PCZ + " ; K: z"), ("Pn_i", PNZ + " ; K: z u")])
table("w T53 (c)", ["Prov", "contingent", "Or_F in r", "Pc", "Pn_i", "Lim_F1"], "GP_F", N + " ; F: g>c", [
    ("Prov", N), ("contingent", "a"), ("Or_F in r", "g w c / g w ; cause: g>w w>c / g>w ; F: w>c"),
    ("Pc", "z c / z ; cause: z>c / y>z ; F: z>c"), ("Pn_i", "z u c / z u ; cause: z>u u>c / u>z ; F: z>c u>c"), ("Lim_F1", "a / ; F: a>a")])
table("w T53 (e)", ["Prov", "E1", "Pc", "Pn_i", "Lim_F1"], "G", N + " ; F: g>c", [
    ("Prov", "a /"), ("E1", "/"), ("Pc", "z c / z ; cause: z>c / y>z ; F: z>c"),
    ("Pn_i", "z u c / z u ; cause: z>u u>c / u>z ; F: z>c u>c"), ("Lim_F1", "a / ; F: a>a")])
table("w T53 (f), K", ["not dep_K", "Pr_c", "Pc", "Pn_i", "Lim_K1"], "GP_K", "a ; K: a", [
    ("not dep_K", N), ("Pr_c", "c / ; K: c"), ("Pc", PCZ + " ; K: z"), ("Pn_i", PNZ + " ; K: z"), ("Lim_K1", " ; K: u")])
for w_, d_, lim in (("C", ["some C in r", "Or_C in r"], "Lim_C1"), ("F", ["some F in r", "Or_F in r"], "Lim_F1"), ("A", ["some A in r", "Or_A in r"], "Lim_C1")):
    ap = lambda pairs, w=w_: f" ; {w}: {pairs}" + (f" ; C: {pairs} ; K: {' '.join(sorted({p[0] for p in pairs.split()}))}" if w == "A" else "")
    vz = "v c / v / ; cause: v>c" + ap("v>c")
    pc = "z c / z ; cause: z>c / y>z" + ap("z>c")
    pn = "z u c / z u ; cause: z>u u>c / u>z" + ap("z>u u>c")
    table(f"w T53 (g), {w_}", d_ + ["Pr_c", "Pc", "Pn_i"], f"GP_{w_}", N + ap("g>c"), [
        (d_[0], N), (d_[1], "g w c / g w ; cause: g>w w>c / g>w" + ap("w>c")), ("Pr_c", vz), ("Pc", pc), ("Pn_i", pn)])
    table(f"w T53 (f), {w_}", [f"not dep_{w_}", "Pr_c", "Pc", "Pn_i", lim], f"GP_{w_}", N + ap("g>c"), [
        (f"not dep_{w_}", N), ("Pr_c", vz), ("Pc", pc), ("Pn_i", pn), (lim, f" ; {w_}: u>u")][:4 if w_ == "A" else 5])
table("w T53 (h), H2_s, Tr_K", ["G", "H2_s", "Tr_K", "a contingent K in r"], "GP_K", N + " ; K: g c", [
    ("G", "c / ; K: c"), ("H2_s", "g v / g ; K: v"), ("Tr_K", N + " ; K: c"), ("a contingent K in r", N)])
table("w T53 (h), Conn, Tr_K", ["G", "Conn in r", "some K in r", "Tr_K"], "GP_K", N + " ; K: g c", [
    ("G", "a / ; K: a"), ("Conn in r", "g v / g ; K: v"), ("some K in r", N), ("Tr_K", N + " ; K: c")])
W3 = "g w c / g ; cause: g>w w>c"
table("w T53 (h), H2_s, Tr_F", ["G", "H2_s", "Tr_F", "a contingent F in r"], "GP_F", W3 + " ; F: w>c g>w", [
    ("G", "c d / ; cause: c>d ; F: c>d"), ("H2_s", "g c d / g ; cause: c>d ; F: c>d"), ("Tr_F", W3 + " ; F: w>c"), ("a contingent F in r", N)])
table("w T53, H3_C", ["H2_ud", "contingent", "ChV"], "H3_C", NC, [
    ("H2_ud", "g h c / g h ; cause: g>c ; C: g>c"), ("ChV", N), ("contingent", "a")],
      [("g h c / g h ; cause: g>c h>c ; C: g>c h>c", "H2_ud, contingent, ChV, H3_C, ~Uniq, " + LIMS)])
table("w T54 (a)", ["G", "dep_K"], "GI_K", N + " ; K: c", [("G", "a /"), ("dep_K", "a ; K: a")])
CST = [("Lim_C1", "a ; C: a>a"), ("Lim_C2", "g w / g w ; cause: g>w / g>w ; C: g>w / g>w")]
table("w T54 (c)", ["G", "Cnst", "Lim_C1", "Lim_C2"], "GI_C", "a", [("G", "a /"), ("Cnst", NC)] + CST)
table("w T54 (d)", ["G", "Has"], "GI_F", N, [("G", "a /"), ("Has", N + " ; F: g>c")])
table("w T54 (e)", ["G", "dep_C"], "GI_C", N, [("G", "a /"), ("dep_C", NC)])
table("w T54 (f)", ["G", "dep_F"], "GI_F", N, [("G", "a /"), ("dep_F", N + " ; F: g>c")], [
    ("g w / g w ; cause: g>w / g>w ; F: g>w", "G, Has_c, ~GI_F, " + LIMS), ("g c d / g ; cause: g>c c>d ; F: c>d", "G, dep_F, ~Has, " + LIMS)])
PNC = "g w / g w ; cause: g>w ; C: g>w"
table("w T54 (g)", ["Nec", "Pn_i", "Lim_C1", "Lim_C2"], "GI_C", "a", [("Nec", NC), ("Pn_i", PNC)] + CST)
R_ONLY = "g / g c ; cause: / g>c"
table("w T54: what holds in r only", ["G"], "G", "a", [], [
    (R_ONLY + " ; K: / g", "G, dep_K in r, ~dep_K, ~GI_K, " + LIMS), (R_ONLY + " ; C: / g>c", "G, dep_C in r, ~dep_C, ~GI_C, " + LIMS),
    (R_ONLY + " ; F: / g>c", "G, dep_F in r, ~dep_F, ~GI_F, " + LIMS), (R_ONLY, "non-H3_C, ChV in r, ~Cnst")])
for w_, com, dep in (("K", "a ; K: a", "K"), ("C", NC, "C"), ("F", N + " ; F: g>c", "F")):
    table(f"w T55 (b), {w_}", [f"H3_{w_}", f"dep_{w_}"], "not G", "a /", [(f"H3_{w_}", N), (f"dep_{w_}", com)])
table("w T55 (a)", ["some K in r"], "some K in r", "a ; K: a", [], [
    (N, "Or_K in r, Tr_K in r, dep_K, (b), (b_fin), (b_ens), ~some K in r"),
    (N + " ; K: c", "some K in r, dep_K, (b), (b_fin), (b_ens), ~Or_K in r, ~Tr_K in r"),
    ("a ; K: a", "some K in r, Or_K in r, Tr_K in r, (b), (b_fin), (b_ens), ~dep_K")])
table("w T55 (d)", ["H3_F", "Has"], "not G", "a /", [("H3_F", N), ("Has", N + " ; F: g>c")])
KC = lambda w: [("Lim_C1", "a ; C: a>a" + (" ; A: a>a ; K: a" if w == "A" else "")),
                ("Lim_C2", "g w / g w ; cause: g>w / g>w ; C: g>w / g>w" + (" ; A: g>w / g>w ; K: g / g" if w == "A" else ""))]
for w_ in "CA":
    x = " ; A: g>c ; K: g" if w_ == "A" else ""
    y = " ; A: g>w ; K: g" if w_ == "A" else ""
    table(f"w T55 (i), {w_}", [f"H3_{w_}", "Cnst", "Lim_C1", "Lim_C2"], "not G", "a /", [(f"H3_{w_}", "a"), ("Cnst", NC + x)] + KC(w_))
    table(f"w T55 (g), {w_}, common model apart", [f"H3_{w_}", "Nec", "Pn_i", "Lim_C1", "Lim_C2"], "not G",
          "a b / a b ; cause: a>b b>a / a>b b>a", [(f"H3_{w_}", "a"), ("Nec", NC + x), ("Pn_i", PNC + y)] + KC(w_),
          [("a /", "~Nec")])
ALLC = "g c / g d ; cause: g>c / g>d ; C: g>c / g>d"
PNW = "g w u / g w u ; cause: g>w / g>u ; C: g>w / g>u"
CST2 = [("Lim_C1", "a ; C: a>a"), ("Lim_C2", "g w / g w ; cause: g>w / g>w ; C: g>w / g>w")]
table("w T55 (h)", ["H3_C everywhere", "Pn_i", "(c'_tot)", "Lim_C1", "Lim_C2"], "not G", "a /", [
    ("H3_C everywhere", NC), ("Pn_i", PNW), ("(c'_tot)", ALLC)] + CST2)
table("w T56", ["G", "H3_C everywhere", "Pn_i", "Lim_C1", "Lim_C2"], "a contingent everywhere", ALLC, [
    ("G", "a /"), ("H3_C everywhere", NC), ("Pn_i", PNW)] + CST2,
      [("g c e / g d ; cause: g>c g>e / g>d ; C: g>c / g>d", "G, H3_C everywhere, Pn_i, a contingent everywhere, ~ChV, " + LIMS)])
MA = "m a / m ; cause: m>a ; P: a>m"
CYC = "m a / ; cause: m>a a>m ; P: a>m"
table("w T57 (d)", ["Mo", "Ptc", "Pr_c", "Pc", "Pn_i"], "G", MA, [
    ("Ptc", "m a b / ; cause: a>m a>b b>a ; P: a>m b>m"), ("Pr_c", "m a / ; cause: m>a ; P: a>m"),
    ("Pc", "m a / ; cause: m>a u>m ; P: a>m"), ("Pn_i", "z u / z u ; cause: z>u / u>z ; P: u>z / z>u")])
table("w T57 (d), corollary", ["Mo", "PdT", "(b)", "Pr_c", "Pc", "Pn_i"], "G", MA, [
    ("Pr_c", "m a / ; cause: m>a ; P: a>m"), ("Pc", "m a / ; cause: m>a u>m ; P: a>m"), ("(b)", CYC),
    ("Pn_i", "z u / z u ; cause: z>u / u>z ; P: u>z / z>u")])
NOCAUSE = "g m / g ; P: g>m"
WITH = "g m / g ; P: g>m ; cause: g>m"
table("w T57 (e), PdT, Mct", ["Mo", "PdT", "Mct"], "not G", "m a / ; cause: m>a ; P: a>m", [("Mo", "g v / g"), ("PdT", NOCAUSE), ("Mct", MA)])
table("w T57 (e), H2_s, Ptc, Mct", ["Mo", "H2_s", "Ptc", "Mct"], "not G", "a /", [("Mo", N), ("H2_s", NOCAUSE), ("Ptc", WITH), ("Mct", "a")])
table("w T57 (e), Cnst, TP, Mct", ["Mo", "Cnst", "TP", "Mct"], "not G", "a /", [("Mo", "g v / g"), ("Cnst", WITH), ("TP", NOCAUSE), ("Mct", "a")])
table("w T57 (e), Cnst, PdT, a contingent", ["Mo", "Cnst", "PdT", "contingent"], "not G", "a /", [
    ("Mo", "g v / g"), ("Cnst", MA), ("PdT", "m a / m ; P: a>m"), ("contingent", "a")])
table("w T57 (e), PdT, TP, two things", ["Mo", "PdT", "TP", "two things in r"], "not G", CYC, [
    ("Mo", "g v / g"), ("PdT", "m g / g ; cause: g>m ; P: g>m"), ("TP", MA), ("two things in r", "a")])
table("w T57 (f)", ["k of all contingents", "Pn_i", "Pc", "(b_L4)", "Lim_P2"], "G", "k c / k ; P: c>k ; cause: k>c", [
    ("k of all contingents", "a /"), ("Pn_i", "z u c / z u ; P: c>z ; cause: z>u / u>z"), ("Pc", "k c / k ; P: c>k ; cause: / y>k"),
    ("(b_L4)", "z y c / z y ; P: c>z ; cause: z>y y>z / z>y y>z"), ("Lim_P2", "a / ; P: a>a")])
table("w T57 (g), finite part", ["k of the others", "Ptc", "Pr_c", "Pc", "Pn_i"], "G", "g k c / g ; P: c>k ; cause: g>k g>c", [
    ("Pr_c", "k c / ; P: c>k"), ("Pc", "k c / ; P: c>k ; cause: u>k u>c"),
    ("Pn_i", "z u k c / z u ; P: c>k ; cause: z>u u>k u>c / u>z")],
      [("k c / ; P: c>k", "k of the others is contingent"), ("k c / k ; P: c>k", "k of the others, ~k of the others is contingent")] )
table("w T57 (a)", ["Lim_P2", "Lim_P3"], "one world-thing at most", "m a ; P: a>m", [("Lim_P2", "m n ; P: m>n n>m m>m n>n"), ("Lim_P3", "m n ; P: m>n n>m")])
table("w T57 (c)", ["G"], "G", "a", [], [
    ("m c / m ; P: c>m ; cause: m>c", "Mo, world-thing nec., contingent, " + LIMS), ("g m / g ; P: g>m ; cause: g>m", "Mo, Mct, contingent, " + LIMS)])
table("w T57 (g), mirror", ["k of the others is contingent", "PdT", "Uc", "H2_d"], "not G", "k c / ; P: c>k ; cause: k>c", [
    ("k of the others is contingent", N), ("PdT", "g k c / g ; P: c>k ; cause: g>k g>c"), ("Uc", "g k c / g ; P: c>k ; cause: g>k g>c k>c"),
    ("H2_d", "g k c / g ; P: c>k ; cause: g>k k>c")])
table("w L16", ["Q exists"], "Q exists", "a ; Q: a", [], [
    ("a ; Q: u", "non-H3_Q, Pr_c, Pc, Pn_i, ~Q exists, ~dep_Q"), ("g / g c ; Q: / c", "non-H3_Q, Q exists, Pr_c in r, Pc, Pn_i, ~Pr_c, ~dep_Q"),
    ("g p c / g ; cause: g>p g>c p>c ; Q: g c", "Ex_Q in r, ~Tr_Q in r"), ("g p c / g ; cause: g>p p>c ; Q: g c", "Or_Q in r, ~Ex_Q in r")])
table("w R6", ["G"], "G", "a", [], [
    ("g w c / g w ; cause: g>w w>c / g>w", "G, Cnst, GI_C, a foundation in r, contingent, " + LIMS), ("a ; K: a", "G, GP_K, ~a foundation in r, " + LIMS),
    ("a", "G, GI_K, GI_C, ~a foundation in r, " + LIMS)])
table("w positions", ["G"], "G", "a", [], [
    (NC + " ; A: g>c ; K: g c ; F: g>c", f"G, Uniq, H2_s, {CH}, Conn in r, some A in r, Or_A in r, H3_A, H3_KV, " + LIMS),
    (N, f"G, H2_s, {CH}, dep_K, dep_C, dep_F, GI_K, GI_C, GI_F, GI_KV, GI_A, " + LIMS),
    ("g c d / g c / g ; cause: g>c c>d / g>c ; K: c ; C: c>d ; F: c>d", f"G, H2_s, contingent, {CH}, dep_K, dep_C, dep_F, some K in r, some C in r, some F in r, GI_K, GI_C, GI_F, " + LIMS)])
table("w Table C: T57 (e), T49 (h), premises that not G does not give", ["not G"], "not G", "a /", [], [
    ("a b / ", "not G, ~Mo, ~Conn"), (GM.replace("g m / g m", "g m / "), "not G, ~PdT, ~TP"), (PNZ, "not G, ~Cnst_i, ~contingent"),
    ("a b / a b ; cause: a>b b>a / a>b b>a ; P: a>b", "not G, Mo, ~Mct"), ("a /", "not G, ~two things in r")])

follows("Table C: what not G gives, vacuously", "E", ["not G"], VACUOUS, ["Prov", "Cnst_i", "Reg_i", "Conn in r", "PdT", "Mo"])
for v_ in VACUOUS:
    route(f"Table A: not {v_} gives G", "E" if WORDS[v_] in ("C", "F") else "A" if v_ in ("Uniq_max", "Reg") else "E A", [f"not {v_}"], "G")
route("T46 (c): G gives GP or GI", "E B", ["G"], "GI_Q or GP_Q")
route("T47: Lim_C1, Lim_C2 make each chooser a variable cause", "E", ["Lim_C1", "Lim_C2"], "each chooser is a variable cause")
route("T49 (c): Idn, Mn", "E A", ["Idn", "Mn"], "Uniq")
table("w T49 (c)", ["Idn", "Mn"], "Uniq", N, [("Mn", "g h / g h ; N: g / g"), ("Idn", "g h / g h")])
table("w T46, T47, T48", ["G"], "G", "a", [], [
    ("g h ; K: g", "G, GP_K, ~H3_K, ~non-H3_K, " + LIMS),
    (N, "a nec. variable cause, GI_C, GI_K, GI_F, " + LIMS),
    (NC, "GP_C, GI_K, GI_F, " + LIMS), ("a ; K: a", "GP_K, GI_C, GI_F, " + LIMS),
    ("g w / g w ; cause: g>w / g>w ; F: g>w", "GP_F, GI_C, GI_K, ~a nec. variable cause, " + LIMS),
    (NC + " ; K: g", "GP_KV, GI_A, " + LIMS), (NC + " ; K: / g", "GP_K, GP_C, ~GP_KV, " + LIMS),
    ("a ; C: a>a", "~Lim_C1, ~each chooser is a variable cause"),
    ("g w / g w ; cause: g>w / g>w ; C: g>w / g>w", "~Lim_C2, ~each chooser is a variable cause"),
    ("g h c / g h ; cause: g>c", f"G, contingent, {CH}, H2_d, ~H2_us, ~Uniq"),
    (N, f"G, contingent, {CH}, H2_d, H2_us, Uniq"),
    ("g h c / g h d ; cause: g>c h>c / g>d h>d", f"G, contingent, {CH}, H2_d, H2_us, contact, ~Conn, ~Uniq")])
NPLUS = NC + " ; A: g>c ; K: g ; F: g>c"
table("w positions, the model N+ as written", ["G"], "G", "a", [], [
    (NPLUS, f"G, Uniq, H2_s, {CH}, Conn in r, some A in r, Or_A in r, some K in r, Or_K in r, H3_A, H3_K, H3_C, H3_F, H3_KV, " + LIMS)])
table("w T48 (e), Reg_i, Uniq_f", ["G"], "G", "a", [], [
    ("g h c / g h ; cause: g>c", "Uniq_f in r, ~Uniq_f, ~Uniq"), ("g h / g h", "~Reg_i, ~Reg, G"),
    ("a b / a b ; cause: a>b b>a / a>b b>a", "~Reg_i, Reg, ~G"), ("a ; K: a", "not dep_K, G"), ("c / ; K: c", "not dep_K, ~G")])


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    note = f" | no finite witness for {SHARED[name]}" if name in SHARED and ok else ""
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else "") + note)
    return ok


def call(args):
    return subprocess.run([sys.executable, "-I", __file__, *args], capture_output=True, text=True)


def main(argv):
    if argv[:1] == ["--check"]:
        return 0 if report(argv[1], CHECKS[argv[1]]()) else 1
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    mutants = argv[:1] == ["--all-mutants"]
    jobs = [("--mutant", c, n) for c in MUTANTS for n in MUTANTS[c]] if mutants else [("--check", c) for c in CHECKS]
    wrong = 0
    with concurrent.futures.ThreadPoolExecutor(10) as pool:
        for job, done in zip(jobs, pool.map(call, jobs)):
            if mutants:
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[1]} | {job[2]}]")
            else:
                wrong += done.returncode != 0
                print(done.stdout.strip() or f"FAIL {job[1]} | crash | {done.stderr.strip()[-300:]}")
    kind = "mutants" if mutants else "checks"
    bare = [c for c in CHECKS if not MUTANTS.get(c)]
    print(f"{kind}: {len(jobs)} ; {'not killed' if mutants else 'checks failed'}: {wrong} ; checks without a mutant: {bare}")
    return 1 if wrong else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   L16 (a), T53 (b), (g): some Q, Or_Q, (b) | count 5416 | failures 0
ok   L16 (a), R4: some Q, Or_Q, (b_ens) | count 5416 | failures 0
ok   L16 (a): some Q, Tr_Q, (b_fin) | count 5608 | failures 0
ok   L16 (b), T54 (a), (e), (f): dep_Q, G | count 12224 | failures 0
ok   L16 (c), second way | count 4076 | failures 0
ok   T53 (f): not dep_Q | count 4662 | failures 0
ok   T53 (f): GP_Q gives not dep_Q | count 90302 | failures 0
ok   T53 (f): not dep_K with Lim_K1 | count 69 | failures 0
ok   T54, equivalence: non-H3_K gives dep_K with Lim_K1 | count 44 | failures 0
ok   T53 (f): not dep_C with Lim_C1 | count 10 | failures 0
ok   T54, equivalence: non-H3_C gives dep_C with Lim_C1 | count 34 | failures 0
ok   T53 (f): not dep_F with Lim_F1 | count 10 | failures 0
ok   T54, equivalence: non-H3_F gives dep_F with Lim_F1 | count 298 | failures 0
ok   T53 (f): not dep_A with Lim_C1 | count 10 | failures 0
ok   T54, equivalence: non-H3_A gives dep_A with Lim_C1 | count 34 | failures 0
ok   T55 (a): some Q, Or_Q, dep_Q, (b) | count 16354 | failures 0
ok   T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens) | count 16354 | failures 0
ok   T55 (a): some Q, Tr_Q, dep_Q, (b_fin) | count 16354 | failures 0
ok   T55 (b): H3_Q, dep_Q | count 254016 | failures 0
ok   T53 (h): G, H2_s, Tr_Q, a contingent Q | count 3880 | failures 0
ok   T53 (h): G, Conn, Tr_Q, some Q | count 25152 | failures 0
ok   T49 (f): Reg, TP | count 106102 | failures 0
ok   T49 (f): Reg, PdT | count 106102 | failures 0
ok   T49 (f): Uniq gives Reg | count 4165189 | failures 0
ok   T49 (g): Reg_i, PdT | count 54090 | failures 0
ok   T49 (h): Conn, Cnst_i, a contingent | count 1389 | failures 0
ok   T49 (h): Sep, H2_u | count 145 | failures 0
ok   T49 (h): Sep, H2_u direct | count 145 | failures 0
ok   T49 (e): H2_s, Uniq give H2_u | count 15848 | failures 0
ok   T49 (e): G, H2_s, Uniq give Fond | count 1348 | failures 0
ok   T50 (b): TP and a composite necessary | count 15625 | failures 0
ok   T50 (c): Lim_P2, a necessary part of a necessary | count 3 | failures 0
ok   T50 (d): Reg gives Uniq_max | count 4187553 | failures 0
ok   T50 (e): G, H2_s, Sep | count 12 | failures 0
ok   T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | count 16354 | failures 0
ok   T51 (f), new form | count 42 | failures 0
ok   T51 (g) | count 180 | failures 0
ok   T51 (d) | count 1793 | failures 0
ok   T51 (c) | count 6244 | failures 0
ok   T53 (a): G, H2_d, a contingent, ChV | count 717 | failures 0
ok   T53 (a): G, H2_s, a contingent, ChT in r | count 705 | failures 0
ok   T53, H3_C: H2_u direct, a contingent, ChV | count 29076 | failures 0
ok   T53 (e): Prov, E1 | count 1396 | failures 0
ok   T53 (e): Prov in r is enough | count 1652 | failures 0
ok   T53 (c): Prov, a contingent, Or_F | count 212 | failures 0
ok   T53 (c): Prov gives Pr_c | count 37878 | failures 0
ok   T54 (c): G, Cnst | count 777 | failures 0
ok   T54 (c), KC: G, Cnst | count 777 | failures 0
ok   T54 (d): G, Has | count 17 | failures 0
ok   T54 (g): G, Nec, Pn_i | count 95 | failures 0
ok   T54 (g): Nec, Pn_i give Cnst | count 326 | failures 0
ok   T54 (g): Nec and a contingent | count 16354 | failures 0
ok   T55 (d): H3_F, Has | count 64 | failures 0
ok   T55 (g): H3_C, Nec, Pn_i | count 244 | failures 0
ok   T55 (i): H3_C, Cnst | count 83138 | failures 0
ok   T55 (g): H3_A, Nec, Pn_i | count 244 | failures 0
ok   T55 (i): H3_A, Cnst | count 83138 | failures 0
ok   T55 (h): H3_C everywhere, Pn_i, (c'_tot) | count 2554 | failures 0
ok   T56: G, H3_C everywhere, Pn_i | count 24 | failures 0
ok   R11: some C in r, Pn_i give a contingent in r | count 974 | failures 0
ok   R11: some A in r, Pn_i give a contingent in r | count 974 | failures 0
ok   ChV and non-H3_C give Cnst | count 100327 | failures 0
ok   Cnst gives ChV | count 102502 | failures 0
ok   ChT, Lim_C2, Pn_i: no necessary causes an inevitable | count 4368 | failures 0
ok   ChT, Lim_C2, Pn_i, without Lim_C1 | count 5425 | failures 0
ok   ChT, Lim_C2, Pn_i, Pc, (b_L4) | count 3565 | failures 0
ok   T57 (a): Lim_P2, Lim_P3 | count 171625 | failures 0
ok   T57 (b): Pc | count 2637360 | failures 0
ok   T57 (d): Mo, Ptc | count 4154 | failures 0
ok   T57 (d): Mo, PdT, Acyc | count 159 | failures 0
ok   T57 (d): PdT, Acyc give Ptc | count 22750 | failures 0
ok   T57 (e): Mo, PdT, Mct | count 6481 | failures 0
ok   T57 (e): Mo, H2_s, Ptc, Mct | count 39152 | failures 0
ok   T57 (e): Mo, Cnst, TP, Mct | count 6181 | failures 0
ok   T57 (e): Mo, Cnst, PdT, a contingent | count 15934 | failures 0
ok   T57 (e): Mo, PdT, TP, two things | count 13625 | failures 0
ok   T57 (e), R11: Mo, PdT, TP, two things, (b) | count 15625 | failures 0
ok   T57 (f): k, tout de tous les contingents | count 1848 | failures 0
ok   T57 (g): k, tout des autres contingents | count 1845 | failures 0
ok   T57 (g), mirror found: k contingent, PdT, Uc, H2_d | count 537 | failures 0
ok   Table C: what not G gives, no word | count 14500 | failures 0
ok   Table C: what not G gives, parts | count 3601423 | failures 0
ok   Table C: what not G gives, choice | count 99430 | failures 0
ok   Table C: what not G gives, aim | count 16384 | failures 0
ok   Table C: what not G gives, KV | count 13329 | failures 0
ok   Table C: G gives E1 | count 1854 | failures 0
ok   Table C: what GP_Q in r gives | count 60520 | failures 0
ok   Table C: what GI_Q gives | count 28354 | failures 0
ok   Table C: Plur gives G | count 74 | failures 0
ok   Table C: Conn in r under L7 | count 126 | failures 0
ok   Table C: Conn in r gives Uniq | count 13523 | failures 0
ok   Table C: the only necessary being is Q in r gives Or_Q under L7 | count 3968 | failures 0
ok   Table C: Or_Q, Uniq give it | count 3968 | failures 0
ok   T52 (c), R3: exact condition for GI_C | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_C, Lim_K1 kept | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_A | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_A, Lim_K1 kept | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_F | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_F, Lim_K1 kept | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_KV | count 810 | failures 0
ok   T52 (c), R3: exact condition for GI_KV, Lim_K1 kept | count 810 | failures 0
ok   T52 (c), R3: exact condition for GI_K | count 16435 | failures 0
ok   T52 (c), R3: exact condition for GI_K, Lim_K1 kept | count 16435 | failures 0
ok   T52 (b): no limit, words on the necessary being itself | count 16435 | failures 0
ok   L16 (a), R4: the set used with (b_ens) | count 41760 | failures 0
ok   w T49 (a) | count 2 | failures 0
ok   w T49 (b) | count 4 | failures 0
ok   w T49 (d) | count 3 | failures 0
ok   w T49 (e) | count 6 | failures 0
ok   w T49 (f), TP | count 3 | failures 0
ok   w T49 (f), PdT | count 3 | failures 0
ok   w T49 (g) | count 4 | failures 0
ok   w T49 (h), Conn | count 4 | failures 0
ok   w T49 (h), Sep | count 3 | failures 0
ok   w T50 (a) | count 5 | failures 0 | no finite witness for ['(b)']
ok   w T50 (c), (d) | count 5 | failures 0
ok   w T50 (e) | count 4 | failures 0
ok   w T51 (c) | count 5 | failures 0
ok   w T51 (d) | count 4 | failures 0
ok   w T51 (f), new form | count 11 | failures 0
ok   w T51 (g) | count 5 | failures 0
ok   w T53 (a), ChV | count 5 | failures 0
ok   w T53 (a), ChT | count 6 | failures 0
ok   w T53 (b) | count 6 | failures 0
ok   w T53 (c) | count 7 | failures 0
ok   w T53 (e) | count 6 | failures 0
ok   w T53 (f), K | count 6 | failures 0
ok   w T53 (g), C | count 6 | failures 0
ok   w T53 (f), C | count 6 | failures 0
ok   w T53 (g), F | count 6 | failures 0
ok   w T53 (f), F | count 6 | failures 0
ok   w T53 (g), A | count 6 | failures 0
ok   w T53 (f), A | count 5 | failures 0 | no finite witness for ['Lim_C1']
ok   w T53 (h), H2_s, Tr_K | count 5 | failures 0
ok   w T53 (h), Conn, Tr_K | count 5 | failures 0
ok   w T53 (h), H2_s, Tr_F | count 5 | failures 0
ok   w T53, H3_C | count 5 | failures 0
ok   w T54 (a) | count 3 | failures 0
ok   w T54 (c) | count 5 | failures 0
ok   w T54 (d) | count 3 | failures 0
ok   w T54 (e) | count 3 | failures 0
ok   w T54 (f) | count 5 | failures 0
ok   w T54 (g) | count 5 | failures 0
ok   w T54: what holds in r only | count 5 | failures 0 | no finite witness for ['G']
ok   w T55 (b), K | count 3 | failures 0
ok   w T55 (b), C | count 3 | failures 0
ok   w T55 (b), F | count 3 | failures 0
ok   w T55 (a) | count 4 | failures 0 | no finite witness for ['some K in r']
ok   w T55 (d) | count 3 | failures 0
ok   w T55 (i), C | count 5 | failures 0
ok   w T55 (g), C, common model apart | count 7 | failures 0
ok   w T55 (i), A | count 5 | failures 0
ok   w T55 (g), A, common model apart | count 7 | failures 0
ok   w T55 (h) | count 6 | failures 0
ok   w T56 | count 7 | failures 0
ok   w T57 (d) | count 5 | failures 0 | no finite witness for ['Mo']
ok   w T57 (d), corollary | count 5 | failures 0 | no finite witness for ['Mo', 'PdT']
ok   w T57 (e), PdT, Mct | count 4 | failures 0
ok   w T57 (e), H2_s, Ptc, Mct | count 5 | failures 0
ok   w T57 (e), Cnst, TP, Mct | count 5 | failures 0
ok   w T57 (e), Cnst, PdT, a contingent | count 5 | failures 0
ok   w T57 (e), PdT, TP, two things | count 5 | failures 0
ok   w T57 (f) | count 6 | failures 0
ok   w T57 (g), finite part | count 6 | failures 0 | no finite witness for ['k of the others', 'Ptc']
ok   w T57 (a) | count 3 | failures 0
ok   w T57 (c) | count 3 | failures 0 | no finite witness for ['G']
ok   w T57 (g), mirror | count 5 | failures 0
ok   w L16 | count 5 | failures 0 | no finite witness for ['Q exists']
ok   w R6 | count 4 | failures 0 | no finite witness for ['G']
ok   w positions | count 4 | failures 0 | no finite witness for ['G']
ok   w Table C: T57 (e), T49 (h), premises that not G does not give | count 6 | failures 0 | no finite witness for ['not G']
ok   Table C: what not G gives, vacuously | count 64 | failures 0
ok   Table A: not Uniq gives G | count 74 | failures 0
ok   Table A: not Uniq_max gives G | count 7436 | failures 0
ok   Table A: not Uniq_f gives G | count 74 | failures 0
ok   Table A: not H2_d gives G | count 538 | failures 0
ok   Table A: not H2_s gives G | count 418 | failures 0
ok   Table A: not H2_us gives G | count 430 | failures 0
ok   Table A: not H2_ud gives G | count 550 | failures 0
ok   Table A: not Idn gives G | count 2954 | failures 0
ok   Table A: not Mn gives G | count 1770 | failures 0
ok   Table A: not Reg gives G | count 7572 | failures 0
ok   Table A: not Has_c gives G | count 1024 | failures 0
ok   Table A: not Cnst gives G | count 1358 | failures 0
ok   Table A: not ChV gives G | count 1024 | failures 0
ok   Table A: not ChT gives G | count 1408 | failures 0
ok   Table A: not H3_Q gives G | count 29772 | failures 0
ok   Table A: not non-H3_Q gives G | count 87534 | failures 0
ok   T46 (c): G gives GP or GI | count 3664 | failures 0
ok   T47: Lim_C1, Lim_C2 make each chooser a variable cause | count 117 | failures 0
ok   T49 (c): Idn, Mn | count 996608 | failures 0
ok   w T49 (c) | count 3 | failures 0
ok   w T46, T47, T48 | count 13 | failures 0 | no finite witness for ['G']
ok   w positions, the model N+ as written | count 2 | failures 0 | no finite witness for ['G']
ok   w T48 (e), Reg_i, Uniq_f | count 6 | failures 0 | no finite witness for ['G']
checks: 195 ; checks failed: 0 ; checks without a mutant: []
```

Mutants, code de la série 0 :

```text
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without some Q in r]
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without Or_Q in r]
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without Pr_c]
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without Pc]
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without (b)]
exit=1 fails [L16 (a), T53 (b), (g): some Q, Or_Q, (b) | without Pn_i]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without some Q in r]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without Or_Q in r]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without Pr_c]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without Pc]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without (b_ens)]
exit=1 fails [L16 (a), R4: some Q, Or_Q, (b_ens) | without Pn_i]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without some Q in r]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without Tr_Q in r]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without Pr_c]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without Pc]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without (b_fin)]
exit=1 fails [L16 (a): some Q, Tr_Q, (b_fin) | without Pn_i]
exit=1 fails [L16 (b), T54 (a), (e), (f): dep_Q, G | without G]
exit=1 fails [L16 (b), T54 (a), (e), (f): dep_Q, G | without dep_Q]
exit=1 fails [L16 (c), second way | without non-H3_Q]
exit=1 fails [L16 (c), second way | without Q exists]
exit=1 fails [L16 (c), second way | without Pr_c]
exit=1 fails [L16 (c), second way | without Pc]
exit=1 fails [L16 (c), second way | without Pn_i]
exit=1 fails [T53 (f): not dep_Q | without not dep_Q]
exit=1 fails [T53 (f): not dep_Q | without Q exists]
exit=1 fails [T53 (f): not dep_Q | without Pr_c]
exit=1 fails [T53 (f): not dep_Q | without Pc]
exit=1 fails [T53 (f): not dep_Q | without Pn_i]
exit=1 fails [T53 (f): GP_Q gives not dep_Q | some Q in r added]
exit=1 fails [T53 (f): not dep_K with Lim_K1 | without not dep_K]
exit=1 fails [T53 (f): not dep_K with Lim_K1 | without Lim_K1]
exit=1 fails [T53 (f): not dep_K with Lim_K1 | without Pr_c]
exit=1 fails [T53 (f): not dep_K with Lim_K1 | without Pc]
exit=1 fails [T53 (f): not dep_K with Lim_K1 | without Pn_i]
exit=1 fails [T54, equivalence: non-H3_K gives dep_K with Lim_K1 | without non-H3_K]
exit=1 fails [T54, equivalence: non-H3_K gives dep_K with Lim_K1 | without Lim_K1]
exit=1 fails [T54, equivalence: non-H3_K gives dep_K with Lim_K1 | without Pr_c]
exit=1 fails [T54, equivalence: non-H3_K gives dep_K with Lim_K1 | without Pc]
exit=1 fails [T54, equivalence: non-H3_K gives dep_K with Lim_K1 | without Pn_i]
exit=1 fails [T53 (f): not dep_C with Lim_C1 | without not dep_C]
exit=1 fails [T53 (f): not dep_C with Lim_C1 | without Lim_C1]
exit=1 fails [T53 (f): not dep_C with Lim_C1 | without Pr_c]
exit=1 fails [T53 (f): not dep_C with Lim_C1 | without Pc]
exit=1 fails [T53 (f): not dep_C with Lim_C1 | without Pn_i]
exit=1 fails [T54, equivalence: non-H3_C gives dep_C with Lim_C1 | without non-H3_C]
exit=1 fails [T54, equivalence: non-H3_C gives dep_C with Lim_C1 | without Lim_C1]
exit=1 fails [T54, equivalence: non-H3_C gives dep_C with Lim_C1 | without Pr_c]
exit=1 fails [T54, equivalence: non-H3_C gives dep_C with Lim_C1 | without Pc]
exit=1 fails [T54, equivalence: non-H3_C gives dep_C with Lim_C1 | without Pn_i]
exit=1 fails [T53 (f): not dep_F with Lim_F1 | without not dep_F]
exit=1 fails [T53 (f): not dep_F with Lim_F1 | without Lim_F1]
exit=1 fails [T53 (f): not dep_F with Lim_F1 | without Pr_c]
exit=1 fails [T53 (f): not dep_F with Lim_F1 | without Pc]
exit=1 fails [T53 (f): not dep_F with Lim_F1 | without Pn_i]
exit=1 fails [T54, equivalence: non-H3_F gives dep_F with Lim_F1 | without non-H3_F]
exit=1 fails [T54, equivalence: non-H3_F gives dep_F with Lim_F1 | without Lim_F1]
exit=1 fails [T54, equivalence: non-H3_F gives dep_F with Lim_F1 | without Pr_c]
exit=1 fails [T54, equivalence: non-H3_F gives dep_F with Lim_F1 | without Pc]
exit=1 fails [T54, equivalence: non-H3_F gives dep_F with Lim_F1 | without Pn_i]
exit=1 fails [T53 (f): not dep_A with Lim_C1 | without not dep_A]
exit=1 fails [T53 (f): not dep_A with Lim_C1 | without Lim_C1]
exit=1 fails [T53 (f): not dep_A with Lim_C1 | without Pr_c]
exit=1 fails [T53 (f): not dep_A with Lim_C1 | without Pc]
exit=1 fails [T53 (f): not dep_A with Lim_C1 | without Pn_i]
exit=1 fails [T54, equivalence: non-H3_A gives dep_A with Lim_C1 | without non-H3_A]
exit=1 fails [T54, equivalence: non-H3_A gives dep_A with Lim_C1 | without Lim_C1]
exit=1 fails [T54, equivalence: non-H3_A gives dep_A with Lim_C1 | without Pr_c]
exit=1 fails [T54, equivalence: non-H3_A gives dep_A with Lim_C1 | without Pc]
exit=1 fails [T54, equivalence: non-H3_A gives dep_A with Lim_C1 | without Pn_i]
exit=1 fails [T55 (a): some Q, Or_Q, dep_Q, (b) | without some Q in r]
exit=1 fails [T55 (a): some Q, Or_Q, dep_Q, (b) | without Or_Q in r]
exit=1 fails [T55 (a): some Q, Or_Q, dep_Q, (b) | without dep_Q]
exit=1 fails [T55 (a): some Q, Or_Q, dep_Q, (b) | without (b)]
exit=1 fails [T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens) | without some Q in r]
exit=1 fails [T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens) | without Or_Q in r]
exit=1 fails [T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens) | without dep_Q]
exit=1 fails [T55 (a), R4: some Q, Or_Q, dep_Q, (b_ens) | without (b_ens)]
exit=1 fails [T55 (a): some Q, Tr_Q, dep_Q, (b_fin) | without some Q in r]
exit=1 fails [T55 (a): some Q, Tr_Q, dep_Q, (b_fin) | without Tr_Q in r]
exit=1 fails [T55 (a): some Q, Tr_Q, dep_Q, (b_fin) | without dep_Q]
exit=1 fails [T55 (a): some Q, Tr_Q, dep_Q, (b_fin) | without (b_fin)]
exit=1 fails [T55 (b): H3_Q, dep_Q | without H3_Q]
exit=1 fails [T55 (b): H3_Q, dep_Q | without dep_Q]
exit=1 fails [T53 (h): G, H2_s, Tr_Q, a contingent Q | without G]
exit=1 fails [T53 (h): G, H2_s, Tr_Q, a contingent Q | without H2_s in r]
exit=1 fails [T53 (h): G, H2_s, Tr_Q, a contingent Q | without Tr_Q in r]
exit=1 fails [T53 (h): G, H2_s, Tr_Q, a contingent Q | without a contingent Q in r]
exit=1 fails [T53 (h): G, Conn, Tr_Q, some Q | without G]
exit=1 fails [T53 (h): G, Conn, Tr_Q, some Q | without Conn in r]
exit=1 fails [T53 (h): G, Conn, Tr_Q, some Q | without Tr_Q in r]
exit=1 fails [T53 (h): G, Conn, Tr_Q, some Q | without some Q in r]
exit=1 fails [T49 (f): Reg, TP | without Reg]
exit=1 fails [T49 (f): Reg, TP | without TP in r]
exit=1 fails [T49 (f): Reg, PdT | without Reg]
exit=1 fails [T49 (f): Reg, PdT | without PdT in r]
exit=1 fails [T49 (f): Uniq gives Reg | without Uniq]
exit=1 fails [T49 (g): Reg_i, PdT | without Reg_i]
exit=1 fails [T49 (g): Reg_i, PdT | without PdT in r]
exit=1 fails [T49 (h): Conn, Cnst_i, a contingent | without Conn in r]
exit=1 fails [T49 (h): Conn, Cnst_i, a contingent | without Cnst_i]
exit=1 fails [T49 (h): Conn, Cnst_i, a contingent | without contingent]
exit=1 fails [T49 (h): Sep, H2_u | without Sep]
exit=1 fails [T49 (h): Sep, H2_u | without H2_us in r]
exit=1 fails [T49 (h): Sep, H2_u direct | without Sep]
exit=1 fails [T49 (h): Sep, H2_u direct | without H2_ud in r]
exit=1 fails [T49 (e): H2_s, Uniq give H2_u | without H2_s]
exit=1 fails [T49 (e): H2_s, Uniq give H2_u | without Uniq]
exit=1 fails [T49 (e): G, H2_s, Uniq give Fond | without G]
exit=1 fails [T49 (e): G, H2_s, Uniq give Fond | without H2_s]
exit=1 fails [T49 (e): G, H2_s, Uniq give Fond | without Uniq]
exit=1 fails [T50 (b): TP and a composite necessary | without TP]
exit=1 fails [T50 (b): TP and a composite necessary | without a composite is nec.]
exit=1 fails [T50 (c): Lim_P2, a necessary part of a necessary | without Lim_P2]
exit=1 fails [T50 (c): Lim_P2, a necessary part of a necessary | without a nec. part of a nec.]
exit=1 fails [T50 (d): Reg gives Uniq_max | without Reg]
exit=1 fails [T50 (e): G, H2_s, Sep | without G]
exit=1 fails [T50 (e): G, H2_s, Sep | without H2_s in r]
exit=1 fails [T50 (e): G, H2_s, Sep | without Sep]
exit=1 fails [T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | without Cnst_i]
exit=1 fails [T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | without contingent]
exit=1 fails [T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | without Pr_c in r]
exit=1 fails [T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | without Pc in r]
exit=1 fails [T51 (e): Cnst_i, a contingent, Pr_c, Pc, (b) in r | without (b) in r]
exit=1 fails [T51 (f), new form | without E1]
exit=1 fails [T51 (f), new form | without Cnst_i]
exit=1 fails [T51 (f), new form | without Pr_c]
exit=1 fails [T51 (f), new form | without Pc]
exit=1 fails [T51 (f), new form | without (b)]
exit=1 fails [T51 (g) | without not Cnst_i]
exit=1 fails [T51 (g) | without Pn_i]
exit=1 fails [T51 (g) | without Pc]
exit=1 fails [T51 (g) | without (b_L4)]
exit=1 fails [T51 (d) | without Cnst_i]
exit=1 fails [T51 (d) | without H2_s in r]
exit=1 fails [T51 (d) | without contingent]
exit=1 fails [T51 (c) | without Cnst]
exit=1 fails [T51 (c) | without H2_d in r]
exit=1 fails [T51 (c) | without contingent]
exit=1 fails [T53 (a): G, H2_d, a contingent, ChV | without G]
exit=1 fails [T53 (a): G, H2_d, a contingent, ChV | without H2_d in r]
exit=1 fails [T53 (a): G, H2_d, a contingent, ChV | without contingent]
exit=1 fails [T53 (a): G, H2_d, a contingent, ChV | without ChV in r]
exit=1 fails [T53 (a): G, H2_s, a contingent, ChT in r | without G]
exit=1 fails [T53 (a): G, H2_s, a contingent, ChT in r | without H2_s in r]
exit=1 fails [T53 (a): G, H2_s, a contingent, ChT in r | without contingent]
exit=1 fails [T53 (a): G, H2_s, a contingent, ChT in r | without ChT in r]
exit=1 fails [T53, H3_C: H2_u direct, a contingent, ChV | without H2_ud in r]
exit=1 fails [T53, H3_C: H2_u direct, a contingent, ChV | without contingent]
exit=1 fails [T53, H3_C: H2_u direct, a contingent, ChV | without ChV in r]
exit=1 fails [T53 (e): Prov, E1 | without E1]
exit=1 fails [T53 (e): Prov, E1 | without Prov]
exit=1 fails [T53 (e): Prov, E1 | without Lim_F1]
exit=1 fails [T53 (e): Prov, E1 | without Pc]
exit=1 fails [T53 (e): Prov, E1 | without (b)]
exit=1 fails [T53 (e): Prov, E1 | without Pn_i]
exit=1 fails [T53 (e): Prov in r is enough | without E1]
exit=1 fails [T53 (e): Prov in r is enough | without Prov in r]
exit=1 fails [T53 (e): Prov in r is enough | without Lim_F1]
exit=1 fails [T53 (e): Prov in r is enough | without Pc]
exit=1 fails [T53 (e): Prov in r is enough | without (b)]
exit=1 fails [T53 (e): Prov in r is enough | without Pn_i]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without contingent]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without Prov]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without Or_F in r]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without Lim_F1]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without Pc]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without (b)]
exit=1 fails [T53 (c): Prov, a contingent, Or_F | without Pn_i]
exit=1 fails [T53 (c): Prov gives Pr_c | without Prov]
exit=1 fails [T53 (c): Prov gives Pr_c | without Lim_F1]
exit=1 fails [T54 (c): G, Cnst | without G]
exit=1 fails [T54 (c): G, Cnst | without Cnst]
exit=1 fails [T54 (c): G, Cnst | without Lim_C1]
exit=1 fails [T54 (c): G, Cnst | without Lim_C2]
exit=1 fails [T54 (c), KC: G, Cnst | without G]
exit=1 fails [T54 (c), KC: G, Cnst | without Cnst]
exit=1 fails [T54 (c), KC: G, Cnst | without Lim_C1]
exit=1 fails [T54 (c), KC: G, Cnst | without Lim_C2]
exit=1 fails [T54 (d): G, Has | without G]
exit=1 fails [T54 (d): G, Has | without Has]
exit=1 fails [T54 (g): G, Nec, Pn_i | without Nec]
exit=1 fails [T54 (g): G, Nec, Pn_i | without Pn_i]
exit=1 fails [T54 (g): G, Nec, Pn_i | without Lim_C1]
exit=1 fails [T54 (g): G, Nec, Pn_i | without Lim_C2]
exit=1 fails [T54 (g): Nec, Pn_i give Cnst | without Nec]
exit=1 fails [T54 (g): Nec, Pn_i give Cnst | without Pn_i]
exit=1 fails [T54 (g): Nec and a contingent | without Nec]
exit=1 fails [T54 (g): Nec and a contingent | without contingent]
exit=1 fails [T55 (d): H3_F, Has | without H3_F]
exit=1 fails [T55 (d): H3_F, Has | without Has]
exit=1 fails [T55 (g): H3_C, Nec, Pn_i | without H3_C]
exit=1 fails [T55 (g): H3_C, Nec, Pn_i | without Nec]
exit=1 fails [T55 (g): H3_C, Nec, Pn_i | without Pn_i]
exit=1 fails [T55 (g): H3_C, Nec, Pn_i | without Lim_C1]
exit=1 fails [T55 (g): H3_C, Nec, Pn_i | without Lim_C2]
exit=1 fails [T55 (i): H3_C, Cnst | without H3_C]
exit=1 fails [T55 (i): H3_C, Cnst | without Cnst]
exit=1 fails [T55 (i): H3_C, Cnst | without Lim_C1]
exit=1 fails [T55 (i): H3_C, Cnst | without Lim_C2]
exit=1 fails [T55 (g): H3_A, Nec, Pn_i | without H3_A]
exit=1 fails [T55 (g): H3_A, Nec, Pn_i | without Nec]
exit=1 fails [T55 (g): H3_A, Nec, Pn_i | without Pn_i]
exit=1 fails [T55 (g): H3_A, Nec, Pn_i | without Lim_C1]
exit=1 fails [T55 (g): H3_A, Nec, Pn_i | without Lim_C2]
exit=1 fails [T55 (i): H3_A, Cnst | without H3_A]
exit=1 fails [T55 (i): H3_A, Cnst | without Cnst]
exit=1 fails [T55 (i): H3_A, Cnst | without Lim_C1]
exit=1 fails [T55 (i): H3_A, Cnst | without Lim_C2]
exit=1 fails [T55 (h): H3_C everywhere, Pn_i, (c'_tot) | without H3_C everywhere]
exit=1 fails [T55 (h): H3_C everywhere, Pn_i, (c'_tot) | without Pn_i]
exit=1 fails [T55 (h): H3_C everywhere, Pn_i, (c'_tot) | without (c'_tot)]
exit=1 fails [T55 (h): H3_C everywhere, Pn_i, (c'_tot) | without Lim_C1]
exit=1 fails [T55 (h): H3_C everywhere, Pn_i, (c'_tot) | without Lim_C2]
exit=1 fails [T56: G, H3_C everywhere, Pn_i | without G]
exit=1 fails [T56: G, H3_C everywhere, Pn_i | without H3_C everywhere]
exit=1 fails [T56: G, H3_C everywhere, Pn_i | without Pn_i]
exit=1 fails [T56: G, H3_C everywhere, Pn_i | without Lim_C1]
exit=1 fails [T56: G, H3_C everywhere, Pn_i | without Lim_C2]
exit=1 fails [R11: some C in r, Pn_i give a contingent in r | without some C in r]
exit=1 fails [R11: some C in r, Pn_i give a contingent in r | without Pn_i]
exit=1 fails [R11: some C in r, Pn_i give a contingent in r | without Lim_C1]
exit=1 fails [R11: some C in r, Pn_i give a contingent in r | without Lim_C2]
exit=1 fails [R11: some A in r, Pn_i give a contingent in r | without some A in r]
exit=1 fails [R11: some A in r, Pn_i give a contingent in r | without Pn_i]
exit=1 fails [R11: some A in r, Pn_i give a contingent in r | without Lim_C1]
exit=1 fails [R11: some A in r, Pn_i give a contingent in r | without Lim_C2]
exit=1 fails [ChV and non-H3_C give Cnst | without ChV]
exit=1 fails [ChV and non-H3_C give Cnst | without non-H3_C]
exit=1 fails [Cnst gives ChV | without Cnst]
exit=1 fails [ChT, Lim_C2, Pn_i: no necessary causes an inevitable | without ChT]
exit=1 fails [ChT, Lim_C2, Pn_i: no necessary causes an inevitable | without Lim_C2]
exit=1 fails [ChT, Lim_C2, Pn_i: no necessary causes an inevitable | without Pn_i]
exit=1 fails [ChT, Lim_C2, Pn_i, without Lim_C1 | without ChT]
exit=1 fails [ChT, Lim_C2, Pn_i, without Lim_C1 | without Lim_C2]
exit=1 fails [ChT, Lim_C2, Pn_i, without Lim_C1 | without Pn_i]
exit=1 fails [ChT, Lim_C2, Pn_i, Pc, (b_L4) | without ChT]
exit=1 fails [ChT, Lim_C2, Pn_i, Pc, (b_L4) | without Lim_C2]
exit=1 fails [ChT, Lim_C2, Pn_i, Pc, (b_L4) | without Pn_i]
exit=1 fails [ChT, Lim_C2, Pn_i, Pc, (b_L4) | without Pc]
exit=1 fails [ChT, Lim_C2, Pn_i, Pc, (b_L4) | without (b_L4)]
exit=1 fails [T57 (a): Lim_P2, Lim_P3 | without Lim_P2]
exit=1 fails [T57 (a): Lim_P2, Lim_P3 | without Lim_P3]
exit=1 fails [T57 (b): Pc | without Pc]
exit=1 fails [T57 (d): Mo, Ptc | without Mo]
exit=1 fails [T57 (d): Mo, Ptc | without Ptc in r]
exit=1 fails [T57 (d): Mo, Ptc | without Pr_c in r]
exit=1 fails [T57 (d): Mo, Ptc | without Pc]
exit=1 fails [T57 (d): Mo, Ptc | without Pn_i]
exit=1 fails [T57 (d): Mo, PdT, Acyc | without Mo]
exit=1 fails [T57 (d): Mo, PdT, Acyc | without (b) in r]
exit=1 fails [T57 (d): Mo, PdT, Acyc | without Pr_c in r]
exit=1 fails [T57 (d): Mo, PdT, Acyc | without Pc]
exit=1 fails [T57 (d): Mo, PdT, Acyc | without Pn_i]
exit=1 fails [T57 (d): PdT, Acyc give Ptc | without PdT in r]
exit=1 fails [T57 (d): PdT, Acyc give Ptc | without (b) in r]
exit=1 fails [T57 (e): Mo, PdT, Mct | without Mo]
exit=1 fails [T57 (e): Mo, PdT, Mct | without PdT in r]
exit=1 fails [T57 (e): Mo, PdT, Mct | without Mct]
exit=1 fails [T57 (e): Mo, H2_s, Ptc, Mct | without Mo]
exit=1 fails [T57 (e): Mo, H2_s, Ptc, Mct | without H2_s in r]
exit=1 fails [T57 (e): Mo, H2_s, Ptc, Mct | without Ptc in r]
exit=1 fails [T57 (e): Mo, H2_s, Ptc, Mct | without Mct]
exit=1 fails [T57 (e): Mo, Cnst, TP, Mct | without Mo]
exit=1 fails [T57 (e): Mo, Cnst, TP, Mct | without Cnst]
exit=1 fails [T57 (e): Mo, Cnst, TP, Mct | without TP in r]
exit=1 fails [T57 (e): Mo, Cnst, TP, Mct | without Mct]
exit=1 fails [T57 (e): Mo, Cnst, PdT, a contingent | without Mo]
exit=1 fails [T57 (e): Mo, Cnst, PdT, a contingent | without Cnst]
exit=1 fails [T57 (e): Mo, Cnst, PdT, a contingent | without PdT in r]
exit=1 fails [T57 (e): Mo, Cnst, PdT, a contingent | without contingent]
exit=1 fails [T57 (e): Mo, PdT, TP, two things | without Mo]
exit=1 fails [T57 (e): Mo, PdT, TP, two things | without PdT in r]
exit=1 fails [T57 (e): Mo, PdT, TP, two things | without TP in r]
exit=1 fails [T57 (e): Mo, PdT, TP, two things | without two things in r]
exit=1 fails [T57 (e), R11: Mo, PdT, TP, two things, (b) | without Mo]
exit=1 fails [T57 (e), R11: Mo, PdT, TP, two things, (b) | without PdT in r]
exit=1 fails [T57 (e), R11: Mo, PdT, TP, two things, (b) | without TP in r]
exit=1 fails [T57 (e), R11: Mo, PdT, TP, two things, (b) | without two things in r]
exit=1 fails [T57 (e), R11: Mo, PdT, TP, two things, (b) | without (b) in r]
exit=1 fails [T57 (f): k, tout de tous les contingents | without k of all contingents]
exit=1 fails [T57 (f): k, tout de tous les contingents | without Lim_P2]
exit=1 fails [T57 (f): k, tout de tous les contingents | without Pn_i]
exit=1 fails [T57 (f): k, tout de tous les contingents | without Pc]
exit=1 fails [T57 (f): k, tout de tous les contingents | without (b_L4)]
exit=1 fails [T57 (g): k, tout des autres contingents | without k of the others]
exit=1 fails [T57 (g): k, tout des autres contingents | without Ptc in r]
exit=1 fails [T57 (g): k, tout des autres contingents | without Pr_c in r]
exit=1 fails [T57 (g): k, tout des autres contingents | without Pn_i]
exit=1 fails [T57 (g): k, tout des autres contingents | without Pc]
exit=1 fails [T57 (g): k, tout des autres contingents | without (b_L4)]
exit=1 fails [T57 (g), mirror found: k contingent, PdT, Uc, H2_d | without k of the others is contingent]
exit=1 fails [T57 (g), mirror found: k contingent, PdT, Uc, H2_d | without PdT in r]
exit=1 fails [T57 (g), mirror found: k contingent, PdT, Uc, H2_d | without Uc in r]
exit=1 fails [T57 (g), mirror found: k contingent, PdT, Uc, H2_d | without H2_d in r]
exit=1 fails [Table C: what not G gives, no word | Cnst_i added]
exit=1 fails [Table C: what not G gives, no word | contingent added]
exit=1 fails [Table C: what not G gives, no word | Conn added]
exit=1 fails [Table C: what not G gives, no word | Uc added]
exit=1 fails [Table C: what not G gives, no word | E1 added]
exit=1 fails [Table C: what not G gives, no word | Nec added]
exit=1 fails [Table C: what not G gives, no word | Pn_i added]
exit=1 fails [Table C: what not G gives, parts | Reg_i added]
exit=1 fails [Table C: what not G gives, parts | Mo added]
exit=1 fails [Table C: what not G gives, parts | PdT in r added]
exit=1 fails [Table C: what not G gives, parts | TP in r added]
exit=1 fails [Table C: what not G gives, parts | Mct added]
exit=1 fails [Table C: what not G gives, parts | Ptc in r added]
exit=1 fails [Table C: what not G gives, choice | dep_C added]
exit=1 fails [Table C: what not G gives, aim | Has added]
exit=1 fails [Table C: what not G gives, aim | Prov added]
exit=1 fails [Table C: what not G gives, KV | GP_KV added]
exit=1 fails [Table C: G gives E1 | contingent added]
exit=1 fails [Table C: what GP_Q in r gives | Or_Q in r added]
exit=1 fails [Table C: what GP_Q in r gives | Tr_Q in r added]
exit=1 fails [Table C: what GI_Q gives | dep_Q added]
exit=1 fails [Table C: what GI_Q gives | H3_Q added]
exit=1 fails [Table C: Plur gives G | Sep added]
exit=1 fails [Table C: Conn in r under L7 | without Uniq]
exit=1 fails [Table C: Conn in r under L7 | without Pr_c]
exit=1 fails [Table C: Conn in r under L7 | without Pc]
exit=1 fails [Table C: Conn in r under L7 | without (b)]
exit=1 fails [Table C: Conn in r under L7 | without Pn_i]
exit=1 fails [Table C: Conn in r gives Uniq | without Conn in r]
exit=1 fails [Table C: the only necessary being is Q in r gives Or_Q under L7 | without the only nec. is Q in r]
exit=1 fails [Table C: the only necessary being is Q in r gives Or_Q under L7 | without Pr_c]
exit=1 fails [Table C: the only necessary being is Q in r gives Or_Q under L7 | without Pc]
exit=1 fails [Table C: the only necessary being is Q in r gives Or_Q under L7 | without Pn_i]
exit=1 fails [Table C: Or_Q, Uniq give it | without Uniq]
exit=1 fails [Table C: Or_Q, Uniq give it | without some Q in r]
exit=1 fails [Table C: Or_Q, Uniq give it | without Or_Q in r]
exit=1 fails [Table C: Or_Q, Uniq give it | without Pr_c]
exit=1 fails [Table C: Or_Q, Uniq give it | without Pc]
exit=1 fails [Table C: Or_Q, Uniq give it | without (b)]
exit=1 fails [Table C: Or_Q, Uniq give it | without Pn_i]
exit=1 fails [T52 (c), R3: exact condition for GI_C | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_C, Lim_K1 kept | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_A | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_A, Lim_K1 kept | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_F | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_F, Lim_K1 kept | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_KV | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_KV, Lim_K1 kept | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_K | the other condition]
exit=1 fails [T52 (c), R3: exact condition for GI_K, Lim_K1 kept | the other condition]
exit=1 fails [T52 (b): no limit, words on the necessary being itself | Lim_C1 asked]
exit=1 fails [L16 (a), R4: the set used with (b_ens) | without Or_Q]
exit=1 fails [w T49 (a) | line 0]
exit=1 fails [w T49 (a) | line 1]
exit=1 fails [w T49 (b) | line 0]
exit=1 fails [w T49 (b) | line 1]
exit=1 fails [w T49 (b) | line 2]
exit=1 fails [w T49 (b) | line 3]
exit=1 fails [w T49 (d) | line 0]
exit=1 fails [w T49 (d) | line 1]
exit=1 fails [w T49 (d) | line 2]
exit=1 fails [w T49 (e) | line 0]
exit=1 fails [w T49 (e) | line 1]
exit=1 fails [w T49 (e) | line 2]
exit=1 fails [w T49 (e) | line 3]
exit=1 fails [w T49 (e) | line 4]
exit=1 fails [w T49 (e) | line 5]
exit=1 fails [w T49 (f), TP | line 0]
exit=1 fails [w T49 (f), TP | line 1]
exit=1 fails [w T49 (f), TP | line 2]
exit=1 fails [w T49 (f), PdT | line 0]
exit=1 fails [w T49 (f), PdT | line 1]
exit=1 fails [w T49 (f), PdT | line 2]
exit=1 fails [w T49 (g) | line 0]
exit=1 fails [w T49 (g) | line 1]
exit=1 fails [w T49 (g) | line 2]
exit=1 fails [w T49 (g) | line 3]
exit=1 fails [w T49 (h), Conn | line 0]
exit=1 fails [w T49 (h), Conn | line 1]
exit=1 fails [w T49 (h), Conn | line 2]
exit=1 fails [w T49 (h), Conn | line 3]
exit=1 fails [w T49 (h), Sep | line 0]
exit=1 fails [w T49 (h), Sep | line 1]
exit=1 fails [w T49 (h), Sep | line 2]
exit=1 fails [w T50 (a) | line 0]
exit=1 fails [w T50 (a) | line 1]
exit=1 fails [w T50 (a) | line 2]
exit=1 fails [w T50 (a) | line 3]
exit=1 fails [w T50 (a) | line 4]
exit=1 fails [w T50 (c), (d) | line 0]
exit=1 fails [w T50 (c), (d) | line 1]
exit=1 fails [w T50 (c), (d) | line 2]
exit=1 fails [w T50 (c), (d) | line 3]
exit=1 fails [w T50 (c), (d) | line 4]
exit=1 fails [w T50 (e) | line 0]
exit=1 fails [w T50 (e) | line 1]
exit=1 fails [w T50 (e) | line 2]
exit=1 fails [w T50 (e) | line 3]
exit=1 fails [w T51 (c) | line 0]
exit=1 fails [w T51 (c) | line 1]
exit=1 fails [w T51 (c) | line 2]
exit=1 fails [w T51 (c) | line 3]
exit=1 fails [w T51 (c) | line 4]
exit=1 fails [w T51 (d) | line 0]
exit=1 fails [w T51 (d) | line 1]
exit=1 fails [w T51 (d) | line 2]
exit=1 fails [w T51 (d) | line 3]
exit=1 fails [w T51 (f), new form | line 0]
exit=1 fails [w T51 (f), new form | line 1]
exit=1 fails [w T51 (f), new form | line 2]
exit=1 fails [w T51 (f), new form | line 3]
exit=1 fails [w T51 (f), new form | line 4]
exit=1 fails [w T51 (f), new form | line 5]
exit=1 fails [w T51 (f), new form | line 6]
exit=1 fails [w T51 (f), new form | line 7]
exit=1 fails [w T51 (f), new form | line 8]
exit=1 fails [w T51 (f), new form | line 9]
exit=1 fails [w T51 (f), new form | line 10]
exit=1 fails [w T51 (g) | line 0]
exit=1 fails [w T51 (g) | line 1]
exit=1 fails [w T51 (g) | line 2]
exit=1 fails [w T51 (g) | line 3]
exit=1 fails [w T51 (g) | line 4]
exit=1 fails [w T53 (a), ChV | line 0]
exit=1 fails [w T53 (a), ChV | line 1]
exit=1 fails [w T53 (a), ChV | line 2]
exit=1 fails [w T53 (a), ChV | line 3]
exit=1 fails [w T53 (a), ChV | line 4]
exit=1 fails [w T53 (a), ChT | line 0]
exit=1 fails [w T53 (a), ChT | line 1]
exit=1 fails [w T53 (a), ChT | line 2]
exit=1 fails [w T53 (a), ChT | line 3]
exit=1 fails [w T53 (a), ChT | line 4]
exit=1 fails [w T53 (a), ChT | line 5]
exit=1 fails [w T53 (b) | line 0]
exit=1 fails [w T53 (b) | line 1]
exit=1 fails [w T53 (b) | line 2]
exit=1 fails [w T53 (b) | line 3]
exit=1 fails [w T53 (b) | line 4]
exit=1 fails [w T53 (b) | line 5]
exit=1 fails [w T53 (c) | line 0]
exit=1 fails [w T53 (c) | line 1]
exit=1 fails [w T53 (c) | line 2]
exit=1 fails [w T53 (c) | line 3]
exit=1 fails [w T53 (c) | line 4]
exit=1 fails [w T53 (c) | line 5]
exit=1 fails [w T53 (c) | line 6]
exit=1 fails [w T53 (e) | line 0]
exit=1 fails [w T53 (e) | line 1]
exit=1 fails [w T53 (e) | line 2]
exit=1 fails [w T53 (e) | line 3]
exit=1 fails [w T53 (e) | line 4]
exit=1 fails [w T53 (e) | line 5]
exit=1 fails [w T53 (f), K | line 0]
exit=1 fails [w T53 (f), K | line 1]
exit=1 fails [w T53 (f), K | line 2]
exit=1 fails [w T53 (f), K | line 3]
exit=1 fails [w T53 (f), K | line 4]
exit=1 fails [w T53 (f), K | line 5]
exit=1 fails [w T53 (g), C | line 0]
exit=1 fails [w T53 (g), C | line 1]
exit=1 fails [w T53 (g), C | line 2]
exit=1 fails [w T53 (g), C | line 3]
exit=1 fails [w T53 (g), C | line 4]
exit=1 fails [w T53 (g), C | line 5]
exit=1 fails [w T53 (f), C | line 0]
exit=1 fails [w T53 (f), C | line 1]
exit=1 fails [w T53 (f), C | line 2]
exit=1 fails [w T53 (f), C | line 3]
exit=1 fails [w T53 (f), C | line 4]
exit=1 fails [w T53 (f), C | line 5]
exit=1 fails [w T53 (g), F | line 0]
exit=1 fails [w T53 (g), F | line 1]
exit=1 fails [w T53 (g), F | line 2]
exit=1 fails [w T53 (g), F | line 3]
exit=1 fails [w T53 (g), F | line 4]
exit=1 fails [w T53 (g), F | line 5]
exit=1 fails [w T53 (f), F | line 0]
exit=1 fails [w T53 (f), F | line 1]
exit=1 fails [w T53 (f), F | line 2]
exit=1 fails [w T53 (f), F | line 3]
exit=1 fails [w T53 (f), F | line 4]
exit=1 fails [w T53 (f), F | line 5]
exit=1 fails [w T53 (g), A | line 0]
exit=1 fails [w T53 (g), A | line 1]
exit=1 fails [w T53 (g), A | line 2]
exit=1 fails [w T53 (g), A | line 3]
exit=1 fails [w T53 (g), A | line 4]
exit=1 fails [w T53 (g), A | line 5]
exit=1 fails [w T53 (f), A | line 0]
exit=1 fails [w T53 (f), A | line 1]
exit=1 fails [w T53 (f), A | line 2]
exit=1 fails [w T53 (f), A | line 3]
exit=1 fails [w T53 (f), A | line 4]
exit=1 fails [w T53 (h), H2_s, Tr_K | line 0]
exit=1 fails [w T53 (h), H2_s, Tr_K | line 1]
exit=1 fails [w T53 (h), H2_s, Tr_K | line 2]
exit=1 fails [w T53 (h), H2_s, Tr_K | line 3]
exit=1 fails [w T53 (h), H2_s, Tr_K | line 4]
exit=1 fails [w T53 (h), Conn, Tr_K | line 0]
exit=1 fails [w T53 (h), Conn, Tr_K | line 1]
exit=1 fails [w T53 (h), Conn, Tr_K | line 2]
exit=1 fails [w T53 (h), Conn, Tr_K | line 3]
exit=1 fails [w T53 (h), Conn, Tr_K | line 4]
exit=1 fails [w T53 (h), H2_s, Tr_F | line 0]
exit=1 fails [w T53 (h), H2_s, Tr_F | line 1]
exit=1 fails [w T53 (h), H2_s, Tr_F | line 2]
exit=1 fails [w T53 (h), H2_s, Tr_F | line 3]
exit=1 fails [w T53 (h), H2_s, Tr_F | line 4]
exit=1 fails [w T53, H3_C | line 0]
exit=1 fails [w T53, H3_C | line 1]
exit=1 fails [w T53, H3_C | line 2]
exit=1 fails [w T53, H3_C | line 3]
exit=1 fails [w T53, H3_C | line 4]
exit=1 fails [w T54 (a) | line 0]
exit=1 fails [w T54 (a) | line 1]
exit=1 fails [w T54 (a) | line 2]
exit=1 fails [w T54 (c) | line 0]
exit=1 fails [w T54 (c) | line 1]
exit=1 fails [w T54 (c) | line 2]
exit=1 fails [w T54 (c) | line 3]
exit=1 fails [w T54 (c) | line 4]
exit=1 fails [w T54 (d) | line 0]
exit=1 fails [w T54 (d) | line 1]
exit=1 fails [w T54 (d) | line 2]
exit=1 fails [w T54 (e) | line 0]
exit=1 fails [w T54 (e) | line 1]
exit=1 fails [w T54 (e) | line 2]
exit=1 fails [w T54 (f) | line 0]
exit=1 fails [w T54 (f) | line 1]
exit=1 fails [w T54 (f) | line 2]
exit=1 fails [w T54 (f) | line 3]
exit=1 fails [w T54 (f) | line 4]
exit=1 fails [w T54 (g) | line 0]
exit=1 fails [w T54 (g) | line 1]
exit=1 fails [w T54 (g) | line 2]
exit=1 fails [w T54 (g) | line 3]
exit=1 fails [w T54 (g) | line 4]
exit=1 fails [w T54: what holds in r only | line 0]
exit=1 fails [w T54: what holds in r only | line 1]
exit=1 fails [w T54: what holds in r only | line 2]
exit=1 fails [w T54: what holds in r only | line 3]
exit=1 fails [w T54: what holds in r only | line 4]
exit=1 fails [w T55 (b), K | line 0]
exit=1 fails [w T55 (b), K | line 1]
exit=1 fails [w T55 (b), K | line 2]
exit=1 fails [w T55 (b), C | line 0]
exit=1 fails [w T55 (b), C | line 1]
exit=1 fails [w T55 (b), C | line 2]
exit=1 fails [w T55 (b), F | line 0]
exit=1 fails [w T55 (b), F | line 1]
exit=1 fails [w T55 (b), F | line 2]
exit=1 fails [w T55 (a) | line 0]
exit=1 fails [w T55 (a) | line 1]
exit=1 fails [w T55 (a) | line 2]
exit=1 fails [w T55 (a) | line 3]
exit=1 fails [w T55 (d) | line 0]
exit=1 fails [w T55 (d) | line 1]
exit=1 fails [w T55 (d) | line 2]
exit=1 fails [w T55 (i), C | line 0]
exit=1 fails [w T55 (i), C | line 1]
exit=1 fails [w T55 (i), C | line 2]
exit=1 fails [w T55 (i), C | line 3]
exit=1 fails [w T55 (i), C | line 4]
exit=1 fails [w T55 (g), C, common model apart | line 0]
exit=1 fails [w T55 (g), C, common model apart | line 1]
exit=1 fails [w T55 (g), C, common model apart | line 2]
exit=1 fails [w T55 (g), C, common model apart | line 3]
exit=1 fails [w T55 (g), C, common model apart | line 4]
exit=1 fails [w T55 (g), C, common model apart | line 5]
exit=1 fails [w T55 (g), C, common model apart | line 6]
exit=1 fails [w T55 (i), A | line 0]
exit=1 fails [w T55 (i), A | line 1]
exit=1 fails [w T55 (i), A | line 2]
exit=1 fails [w T55 (i), A | line 3]
exit=1 fails [w T55 (i), A | line 4]
exit=1 fails [w T55 (g), A, common model apart | line 0]
exit=1 fails [w T55 (g), A, common model apart | line 1]
exit=1 fails [w T55 (g), A, common model apart | line 2]
exit=1 fails [w T55 (g), A, common model apart | line 3]
exit=1 fails [w T55 (g), A, common model apart | line 4]
exit=1 fails [w T55 (g), A, common model apart | line 5]
exit=1 fails [w T55 (g), A, common model apart | line 6]
exit=1 fails [w T55 (h) | line 0]
exit=1 fails [w T55 (h) | line 1]
exit=1 fails [w T55 (h) | line 2]
exit=1 fails [w T55 (h) | line 3]
exit=1 fails [w T55 (h) | line 4]
exit=1 fails [w T55 (h) | line 5]
exit=1 fails [w T56 | line 0]
exit=1 fails [w T56 | line 1]
exit=1 fails [w T56 | line 2]
exit=1 fails [w T56 | line 3]
exit=1 fails [w T56 | line 4]
exit=1 fails [w T56 | line 5]
exit=1 fails [w T56 | line 6]
exit=1 fails [w T57 (d) | line 0]
exit=1 fails [w T57 (d) | line 1]
exit=1 fails [w T57 (d) | line 2]
exit=1 fails [w T57 (d) | line 3]
exit=1 fails [w T57 (d) | line 4]
exit=1 fails [w T57 (d), corollary | line 0]
exit=1 fails [w T57 (d), corollary | line 1]
exit=1 fails [w T57 (d), corollary | line 2]
exit=1 fails [w T57 (d), corollary | line 3]
exit=1 fails [w T57 (d), corollary | line 4]
exit=1 fails [w T57 (e), PdT, Mct | line 0]
exit=1 fails [w T57 (e), PdT, Mct | line 1]
exit=1 fails [w T57 (e), PdT, Mct | line 2]
exit=1 fails [w T57 (e), PdT, Mct | line 3]
exit=1 fails [w T57 (e), H2_s, Ptc, Mct | line 0]
exit=1 fails [w T57 (e), H2_s, Ptc, Mct | line 1]
exit=1 fails [w T57 (e), H2_s, Ptc, Mct | line 2]
exit=1 fails [w T57 (e), H2_s, Ptc, Mct | line 3]
exit=1 fails [w T57 (e), H2_s, Ptc, Mct | line 4]
exit=1 fails [w T57 (e), Cnst, TP, Mct | line 0]
exit=1 fails [w T57 (e), Cnst, TP, Mct | line 1]
exit=1 fails [w T57 (e), Cnst, TP, Mct | line 2]
exit=1 fails [w T57 (e), Cnst, TP, Mct | line 3]
exit=1 fails [w T57 (e), Cnst, TP, Mct | line 4]
exit=1 fails [w T57 (e), Cnst, PdT, a contingent | line 0]
exit=1 fails [w T57 (e), Cnst, PdT, a contingent | line 1]
exit=1 fails [w T57 (e), Cnst, PdT, a contingent | line 2]
exit=1 fails [w T57 (e), Cnst, PdT, a contingent | line 3]
exit=1 fails [w T57 (e), Cnst, PdT, a contingent | line 4]
exit=1 fails [w T57 (e), PdT, TP, two things | line 0]
exit=1 fails [w T57 (e), PdT, TP, two things | line 1]
exit=1 fails [w T57 (e), PdT, TP, two things | line 2]
exit=1 fails [w T57 (e), PdT, TP, two things | line 3]
exit=1 fails [w T57 (e), PdT, TP, two things | line 4]
exit=1 fails [w T57 (f) | line 0]
exit=1 fails [w T57 (f) | line 1]
exit=1 fails [w T57 (f) | line 2]
exit=1 fails [w T57 (f) | line 3]
exit=1 fails [w T57 (f) | line 4]
exit=1 fails [w T57 (f) | line 5]
exit=1 fails [w T57 (g), finite part | line 0]
exit=1 fails [w T57 (g), finite part | line 1]
exit=1 fails [w T57 (g), finite part | line 2]
exit=1 fails [w T57 (g), finite part | line 3]
exit=1 fails [w T57 (g), finite part | line 4]
exit=1 fails [w T57 (g), finite part | line 5]
exit=1 fails [w T57 (a) | line 0]
exit=1 fails [w T57 (a) | line 1]
exit=1 fails [w T57 (a) | line 2]
exit=1 fails [w T57 (c) | line 0]
exit=1 fails [w T57 (c) | line 1]
exit=1 fails [w T57 (c) | line 2]
exit=1 fails [w T57 (g), mirror | line 0]
exit=1 fails [w T57 (g), mirror | line 1]
exit=1 fails [w T57 (g), mirror | line 2]
exit=1 fails [w T57 (g), mirror | line 3]
exit=1 fails [w T57 (g), mirror | line 4]
exit=1 fails [w L16 | line 0]
exit=1 fails [w L16 | line 1]
exit=1 fails [w L16 | line 2]
exit=1 fails [w L16 | line 3]
exit=1 fails [w L16 | line 4]
exit=1 fails [w R6 | line 0]
exit=1 fails [w R6 | line 1]
exit=1 fails [w R6 | line 2]
exit=1 fails [w R6 | line 3]
exit=1 fails [w positions | line 0]
exit=1 fails [w positions | line 1]
exit=1 fails [w positions | line 2]
exit=1 fails [w positions | line 3]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 0]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 1]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 2]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 3]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 4]
exit=1 fails [w Table C: T57 (e), T49 (h), premises that not G does not give | line 5]
exit=1 fails [Table C: what not G gives, vacuously | Prov added]
exit=1 fails [Table C: what not G gives, vacuously | Cnst_i added]
exit=1 fails [Table C: what not G gives, vacuously | Reg_i added]
exit=1 fails [Table C: what not G gives, vacuously | Conn in r added]
exit=1 fails [Table C: what not G gives, vacuously | PdT added]
exit=1 fails [Table C: what not G gives, vacuously | Mo added]
exit=1 fails [Table A: not Uniq gives G | without not Uniq]
exit=1 fails [Table A: not Uniq_max gives G | without not Uniq_max]
exit=1 fails [Table A: not Uniq_f gives G | without not Uniq_f]
exit=1 fails [Table A: not H2_d gives G | without not H2_d]
exit=1 fails [Table A: not H2_s gives G | without not H2_s]
exit=1 fails [Table A: not H2_us gives G | without not H2_us]
exit=1 fails [Table A: not H2_ud gives G | without not H2_ud]
exit=1 fails [Table A: not Idn gives G | without not Idn]
exit=1 fails [Table A: not Mn gives G | without not Mn]
exit=1 fails [Table A: not Reg gives G | without not Reg]
exit=1 fails [Table A: not Has_c gives G | without not Has_c]
exit=1 fails [Table A: not Cnst gives G | without not Cnst]
exit=1 fails [Table A: not ChV gives G | without not ChV]
exit=1 fails [Table A: not ChT gives G | without not ChT]
exit=1 fails [Table A: not H3_Q gives G | without not H3_Q]
exit=1 fails [Table A: not non-H3_Q gives G | without not non-H3_Q]
exit=1 fails [T46 (c): G gives GP or GI | without G]
exit=1 fails [T47: Lim_C1, Lim_C2 make each chooser a variable cause | without Lim_C1]
exit=1 fails [T47: Lim_C1, Lim_C2 make each chooser a variable cause | without Lim_C2]
exit=1 fails [T49 (c): Idn, Mn | without Idn]
exit=1 fails [T49 (c): Idn, Mn | without Mn]
exit=1 fails [w T49 (c) | line 0]
exit=1 fails [w T49 (c) | line 1]
exit=1 fails [w T49 (c) | line 2]
exit=1 fails [w T46, T47, T48 | line 0]
exit=1 fails [w T46, T47, T48 | line 1]
exit=1 fails [w T46, T47, T48 | line 2]
exit=1 fails [w T46, T47, T48 | line 3]
exit=1 fails [w T46, T47, T48 | line 4]
exit=1 fails [w T46, T47, T48 | line 5]
exit=1 fails [w T46, T47, T48 | line 6]
exit=1 fails [w T46, T47, T48 | line 7]
exit=1 fails [w T46, T47, T48 | line 8]
exit=1 fails [w T46, T47, T48 | line 9]
exit=1 fails [w T46, T47, T48 | line 10]
exit=1 fails [w T46, T47, T48 | line 11]
exit=1 fails [w T46, T47, T48 | line 12]
exit=1 fails [w positions, the model N+ as written | line 0]
exit=1 fails [w positions, the model N+ as written | line 1]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 0]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 1]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 2]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 3]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 4]
exit=1 fails [w T48 (e), Reg_i, Uniq_f | line 5]
mutants: 719 ; not killed: 0 ; checks without a mutant: []
```

### `check_m4_rc_dated.py` : routes datées, restes de M3 (vérificateur)

```python
"""M4, recheck after corrections: dated routes, limits as premises, MC_v, n13, n14, T45 (f).

Engine of check_m4_r2_dated.py. Two things, two situations. The time of a
situation is a sequence of at most two blocks (three in r when a route needs
them): "P", one instant; "W", a copy of 1/n, n >= 1, without a first instant.
A thing is present on whole blocks, or out of time. Situation 0 is the real
one. A thing in no domain may be a cause.
Words: K, the things that know; C and F, pairs (x, y). Extensions are free: a
limit is a premise. When a limit is a premise, only the extensions that respect
it are listed. KC is not listed apart: a pair of KC is a pair of C.
Part "T58 (d)": the time of r is none, bounded or without bound in the past; a
thing is out of time, always present, present in a bounded part, or present as
far as one likes but not always.

Usage: check_m4_rc_dated.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys


def subsets(items):
    items = list(items)
    return [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return frozenset(reach)
        reach |= more


class Situation:
    def __init__(self, dom, causes, time, pres):
        self.dom, self.causes, self.time, self.pres = dom, causes, time, pres
        self.reach = closure(causes)
        self.eff = frozenset(x for _, x in causes)
        self.timed = frozenset(x for x in dom if pres[x])
        self.first = {x: min(pres[x]) for x in self.timed}
        self.occupied = frozenset().union(*pres.values()) if pres else frozenset()
        self.began = {1: {x for x in self.timed if time[self.first[x]] == "P"},
                      2: {x for x in self.timed if self.first[x] > 0}}

    def show(self):
        return f"{sorted(self.dom)} {sorted(self.causes)} time={self.time or '-'} " + str({x: sorted(p) for x, p in self.pres.items()})


def situations(things, blocks):
    out = []
    times = ["".join(t) for n in range(blocks + 1) for t in itertools.product("PW", repeat=n)]
    for dom in subsets(range(things)):
        for causes in subsets((y, x) for x in dom for y in range(things) if y != x):
            for time in times:
                for pres in itertools.product(subsets(range(len(time))), repeat=len(dom)):
                    out.append(Situation(dom, causes, time, dict(zip(sorted(dom), pres))))
    return out


class Model:
    def __init__(self, sits, words=None):
        self.s, self.words = sits, words or {}
        self.inev = sits[0].dom & sits[1].dom
        self.some = sits[0].dom | sits[1].dom
        self.nec = self.inev - sits[0].eff - sits[1].eff
        self.G = bool(self.nec)

    def show(self):
        return " / ".join(t.show() for t in self.s) + "".join(f" {w}={[sorted(v) for v in e]}" for w, e in self.words.items())


THINGS = (0, 1)
PAIRS = [(x, y) for x in THINGS for y in THINGS]


def options(m, word, i, limits):
    s, t = m.s[i], m.s[1 - i]
    if word == "K":
        return subsets(THINGS)
    if word == "C":
        allowed = [p for p in PAIRS if "Lim_C1" not in limits or p in s.causes and p[0] in s.dom]
        return subsets(p for p in allowed if "Lim_C2" not in limits or p[0] in t.dom and p not in t.causes)
    return subsets(p for p in PAIRS if "Lim_F1" not in limits or p in s.reach and p[0] in s.dom)


def extensions(m, words, limits):
    for combo in itertools.product(*[itertools.product(options(m, w, 0, limits), options(m, w, 1, limits)) for w in words]):
        yield Model(m.s, dict(zip(words, combo)))


R, H, WORDS = {}, {}, {}


def real(name, f):
    R[name] = f


def whole(name, f, words=""):
    H[name], WORDS[name] = f, words


real("E1", lambda s: bool(s.dom))
real("HT0", lambda s: s.dom == s.timed)
real("Prec", lambda s: all(s.first[y] < s.first[x] for y, x in s.causes if y in s.timed and x in s.timed))
real("Prec_f", lambda s: all(y in s.timed and x in s.timed and s.first[y] < s.first[x] for y, x in s.causes))
real("Pc in r", lambda s: all(y in s.dom for y, _ in s.causes))
real("(b) in r", lambda s: not any(a == b for a, b in s.reach))
real("MC_p", lambda s: bool(s.occupied) and s.time[min(s.occupied)] == "P")
real("MC_v", lambda s: bool(s.time) and (not s.occupied or min(s.occupied) > 0))
real("good order", lambda s: "W" not in s.time)
for i in (1, 2):
    real(f"MC_c{i}", lambda s, i=i: s.timed <= s.began[i])
    real(f"Com_{i}", lambda s, i=i: s.began[i] <= s.eff)
whole("not G", lambda m: not m.G)
whole("G", lambda m: m.G)
whole("impossible", lambda m: False)
whole("Pr_c in r", lambda m: m.s[0].dom - m.inev <= m.s[0].eff)
whole("contingent", lambda m: bool(m.s[0].dom - m.inev))
whole("Nht in r", lambda m: not (m.nec & m.s[0].timed))
whole("Nht", lambda m: not any(m.nec & s.timed for s in m.s))
whole("Ct in r", lambda m: m.s[0].dom - m.inev <= m.s[0].timed)
whole("H2_d in r", lambda m: not m.G or all(any((g, c) in m.s[0].causes for g in m.nec) for c in m.s[0].dom - m.inev))
whole("H2_d", lambda m: not m.G or all(any((g, c) in s.causes for g in m.nec) for s in m.s for c in s.dom - m.inev))
whole("Pc", lambda m: all(y in s.dom for s in m.s for y, _ in s.causes))
whole("(b_L4)", lambda m: all(any(z not in s.eff for z, y in s.reach if y == x) for s in m.s for x in m.inev & s.eff))
whole("Pn_i", lambda m: all((y, x) in t.causes for s in m.s for y, x in s.causes if x in m.inev and y in m.some for t in m.s))
whole("Uniq", lambda m: len(m.nec) <= 1)


def always(s, x):
    return not s.pres[x] or len(s.pres[x]) == len(s.time)


whole("Perm", lambda m: all(always(s, x) for s in m.s for x in m.inev))
whole("not Perm", lambda m: not H["Perm"](m))
whole("here and not there is contingent", lambda m: all(x not in m.inev for s in m.s for x in s.dom if not always(s, x)))
whole("Pt", lambda m: all({p[0] for w in "CF" for p in m.words[w][i]} | m.words["K"][i] <= m.s[i].timed for i in (0, 1)), "CKF")
for i in (1, 2):
    whole(f"Cnt_{i} in r", lambda m, i=i: not (m.s[0].began[i] & m.inev))
    whole(f"a contingent began {i}", lambda m, i=i: bool(m.s[0].began[i] - m.inev))
    whole(f"Pht_{i}", lambda m, i=i: all((y, x) in m.words["C"][k] for k in (0, 1) for y, x in m.s[k].causes
                                         if y in m.s[k].dom - m.s[k].timed and x in m.s[k].began[i]), "C")
def later(s):
    return all(y in s.timed and x in s.timed and s.first[y] < s.first[x] for y, x in s.causes)


used = lambda m, i: {p[0] for w in "CF" for p in m.words.get(w, ((), ()))[i]} | set(m.words.get("K", ((), ()))[i])
PERS = {"C": (lambda m, x: any(p[0] == x for e in m.words["C"] for p in e), "C"),
        "K": (lambda m, x: any(x in e for e in m.words["K"]), "K"),
        "F": (lambda m, x: any(p[0] == x for e in m.words["F"] for p in e), "F")}
PERS["KV"] = (lambda m, x: any(x in m.words["K"][i] and any(p[0] == x for w in "CF" for p in m.words[w][i]) for i in (0, 1)), "KCF")
for L, (p, w) in PERS.items():
    whole(f"H3_{L}", lambda m, p=p: all(p(m, x) for x in m.nec), w)
    whole(f"non-H3_{L}", lambda m, p=p: not any(p(m, x) for x in m.nec), w)
    whole(f"GP_{L}", lambda m, p=p: any(p(m, x) for x in m.nec), w)
    whole(f"GI_{L}", lambda m, p=p: m.G and not any(p(m, x) for x in m.nec), w)
    whole(f"Pt, {L}", lambda m: all(used(m, i) <= m.s[i].timed for i in (0, 1)), w)
whole("GP_C in r", lambda m: any(p[0] in m.nec for p in m.words["C"][0]), "C")
whole("Lim_C1", lambda m: all(p in m.s[i].causes and p[0] in m.s[i].dom for i in (0, 1) for p in m.words["C"][i]), "C")
whole("Lim_C2", lambda m: all(p[0] in m.s[1 - i].dom and p not in m.s[1 - i].causes for i in (0, 1) for p in m.words["C"][i]), "C")
whole("Lim_F1", lambda m: all(p in m.s[i].reach and p[0] in m.s[i].dom for i in (0, 1) for p in m.words["F"][i]), "F")
whole("Lim_K1", lambda m: all(m.words["K"][i] <= m.s[i].dom for i in (0, 1)), "K")
whole("Prec_f everywhere", lambda m: all(map(later, m.s)))
whole("a necessary causes nothing", lambda m: not any(y in m.nec for s in m.s for y, _ in s.causes))
whole("H2_s in r", lambda m: not m.G or all(any((g, c) in m.s[0].reach for g in m.nec) for c in m.s[0].dom - m.inev))
whole("Prec_f of r", lambda m: R["Prec_f"](m.s[0]))
real("Iso", lambda s: all(any(x in p for p in s.causes) for x in s.dom))

SITS = situations(2, 2)
LONG = situations(2, 3)
BARE = [s for s in SITS if not s.time]
EVERYWHERE = {"Nht", "Prec_f everywhere", "Perm", "not Perm", "here and not there is contingent"}
CHECKS, MUTANTS = {}, {}


def run_implication(premises, conclusion, first=False, long=False):
    count, bad, example = 0, 0, ""
    words = "".join(sorted(set("".join(WORDS.get(p, "") for p in premises + [conclusion]))))
    inner = [R[p] for p in premises if p in R]
    core = [H[p] for p in premises if p in H and not WORDS[p]]
    late = [H[p] for p in premises if p in H and WORDS[p]]
    limits = {p for p in premises if p.startswith("Lim")}
    base = [a for a in (LONG if long else SITS) if all(f(a) for f in inner)]
    wide = EVERYWHERE & (set(premises) | {conclusion}) or any(p.startswith(("Pt", "Pht")) for p in premises)
    second = SITS if wide else BARE
    if "Prec_f everywhere" in premises:
        base, second = [a for a in base if later(a)], [b for b in second if later(b)]
    for a in base:
        for b in second:
            m = Model((a, b))
            if not all(f(m) for f in core):
                continue
            for e in (extensions(m, words, limits) if words else [m]):
                if not all(f(e) for f in late):
                    continue
                count += 1
                if not H[conclusion](e):
                    bad, example = bad + 1, example or e.show()
                    if first:
                        return count, bad, example
    return count, bad, example


def implication(name, premises, conclusion, long=False):
    CHECKS[name] = lambda: run_implication(premises, conclusion, long=long)
    MUTANTS[name] = {f"without {p}": (lambda p=p: run_implication([q for q in premises if q != p], conclusion, True, long)) for p in premises}


HARD = ["Nht", "Prec_f everywhere"]
LIM = {"C": ["Lim_C1"], "F": ["Lim_F1"], "KV": ["Lim_C1", "Lim_F1"]}
for L, lim in LIM.items():
    implication(f"T54 (h): GI_{L}", ["G"] + HARD + lim, f"GI_{L}")
    implication(f"T55 (f): H3_{L}", [f"H3_{L}"] + HARD + lim, "not G")
implication("T54 (h): a necessary being causes nothing", HARD, "a necessary causes nothing")
for L in "CKF":
    implication(f"T54 (b): GI_{L}", ["G", "Nht", f"Pt, {L}"], f"GI_{L}")
    implication(f"T55 (c): H3_{L}", [f"H3_{L}", "Nht", f"Pt, {L}"], "not G")
for i in (1, 2):
    implication(f"T53 (d), sense {i}", ["G", "H2_d in r", "Nht", f"a contingent began {i}", f"Pht_{i}"], "GP_C in r")
implication("T58 (a), first way", ["Perm"], "here and not there is contingent")
implication("T58 (a), second way", ["here and not there is contingent"], "Perm")
implication("T58 (c)", ["not Perm", "Pn_i", "Pc", "(b_L4)"], "G")
implication("Table C: not G gives Nht", ["not G"], "Nht")
for L in "CKF":
    implication(f"Table C: not G gives H3_{L}", ["not G"], f"H3_{L}")
implication("M3, n13", ["HT0", "Nht in r"], "not G")
implication("M3, n14", ["HT0", "Cnt_1 in r", "good order"], "not G")
SIX = ["HT0", "Prec", "MC_p", "Cnt_1 in r", "Pr_c in r", "Pc in r"]
implication("M3, T45 (f)", SIX, "impossible")
CHECKS["M3, T45 (f)"] = lambda: (len(SITS) * len(BARE),) + run_implication(SIX, "impossible")[1:]
implication("M3, n12 as a case of n5", ["HT0", "Prec", "Pc in r"], "Prec_f of r")
implication("M3, g4 with MC_v", ["Ct in r", "Com_2", "E1", "MC_v", "Pc", "(b) in r", "Pn_i"], "G")
for p in ("Com_2", "Cnt_2 in r"):
    implication(f"M3, n6 with MC_v, {p}", ["HT0", "MC_v", p], "not G")
    for h in ("H2_d in r", "H2_s in r"):
        implication(f"M3, n3 with MC_v, {p}, {h}", ["Prec_f", "MC_v", h, "contingent", p], "not G", long=True)
implication("M3, n8 with MC_v and Com_2", ["Iso", "Prec_f", "MC_v", "Com_2"], "not G", long=True)


def sit(names, dom, causes="", time="", pres=""):
    num = {a: i for i, a in enumerate(names)}
    at = {a: frozenset() for a in dom}
    for p in pres.split():
        at[p[0]] = frozenset(int(c) for c in p[1:])
    return Situation(frozenset(num[a] for a in dom), frozenset((num[p[0]], num[p[1]]) for p in causes.split()),
                     time, {num[a]: v for a, v in at.items()})


def model(names, r, s2, **words):
    num = {a: i for i, a in enumerate(names)}
    full = {}
    for w in "CKF":
        full[w] = tuple(frozenset(num[p] if w == "K" else (num[p[0]], num[p[1]]) for p in part.split())
                        for part in (words.get(w, "") + "/").split("/")[:2])
    return Model((sit(names, *r), sit(names, *s2)), full)


def value(m, name):
    positive = name.lstrip("~")
    found = R[positive](m.s[0]) if positive in R else H[positive](m)
    return found != name.startswith("~")


LIMS = ["Lim_C1", "Lim_C2", "Lim_K1", "Lim_F1"]


def written(name, rows):
    """Every limit holds in each line, unless the line denies it."""
    def run(spoil=None):
        bad = []
        for k, (m, wanted) in enumerate(rows):
            wanted = wanted.split(", ") if isinstance(wanted, str) else wanted
            if spoil == k:
                last = wanted[-1]
                wanted = wanted[:-1] + [last[1:] if last[0] == "~" else "~" + last]
            wanted = wanted + [l for l in LIMS if f"~{l}" not in wanted and l not in wanted and not (l == "Lim_C2" and "~Lim_C1" in wanted)]
            bad += [(k, w) for w in wanted if not value(m, w)]
        return len(rows), len(bad), str(bad[:3]) if bad else ""
    CHECKS[name] = run
    MUTANTS[name] = {f"line {k}": (lambda k=k: run(k)) for k in range(len(rows))}


def table(name, premises, conclusion, common, rows, also=()):
    lines = [(common, premises + [conclusion])]
    lines += [(m, [p for p in premises if p != d] + [f"~{d}", f"~{conclusion}"]) for d, m in rows]
    assert {d for d, _ in rows} | {"(b_L4)", "(b) in r"} >= set(premises), name
    written(name, lines + list(also))


ONE = model("a", ("a",), ("a",))
TWO = model("a", ("a",), ("",))
FULL = {"C": "gc", "K": "g", "F": "gc"}


def dated(g="", c="c1", **w):
    return model("gc", ("gc", "gc", "PP", f"{g} {c}"), ("g",), **w)


for i in (1, 2):
    table(f"w T53 (d), sense {i}", ["G", "H2_d in r", "Nht", f"a contingent began {i}", f"Pht_{i}"], "GP_C in r", dated(C="gc"), [
        ("G", model("c", ("c", "", "PP", "c1"), ("",))), ("H2_d in r", model("gv", ("gv", "", "PP", "v1"), ("g",))),
        ("Nht", dated("g01")), (f"a contingent began {i}", dated(c="")), (f"Pht_{i}", dated())])
for L in "CKF":
    table(f"w T54 (b), {L}", ["G", "Nht", f"Pt, {L}"], f"GI_{L}", dated(), [
        ("G", TWO), ("Nht", dated("g01", **FULL)), (f"Pt, {L}", dated(**FULL))])
    table(f"w T55 (c), {L}", [f"H3_{L}", "Nht", f"Pt, {L}"], "not G", TWO, [
        (f"H3_{L}", dated()), ("Nht", dated("g01", **FULL)), (f"Pt, {L}", dated(**FULL))])
HERE = dated("g0", **FULL)
OFF = {"C": {"C": "aa"}, "F": {"F": "aa"}}
for L, lim in LIM.items():
    know = {"K": "a"} if L == "KV" else {}
    broken = [(l, model("a", ("a",), ("a",), **OFF[l[4]], **know)) for l in lim]
    table(f"w T54 (h), {L}", ["G"] + HARD + lim, f"GI_{L}", ONE, [("G", TWO), ("Nht", HERE), ("Prec_f everywhere", dated(**FULL))] + broken, [
        (model("gc", ("g",), ("gc", "gc", "PP", "c1"), C="/gc", F="/gc", K="/g"), f"G, Nht, Prec_f, ~Prec_f everywhere, ~GI_{L}")])
    table(f"w T55 (f), {L}", [f"H3_{L}"] + HARD + lim, "not G", TWO, [
        (f"H3_{L}", ONE), ("Nht", HERE), ("Prec_f everywhere", dated(**FULL))] + broken)
written("w T54 (h): K out of reach", [(model("a", ("a",), ("a",), K="a"), "G, Nht, Prec_f everywhere, ~GI_K")])
written("w T52 (a), dated N extended both ways: Pht_i, Pt", [
    (dated(**FULL), ["G", "Nht", "Pht_1", "Pht_2", "~Pt, C", "~Pt, F", "~Pt, K"]),
    (dated(), ["G", "Nht", "Pt, C", "Pt, F", "Pt, K", "~Pht_1", "~Pht_2"])])
ONCE = model("a", ("a", "", "PP", "a1"), ("a",))
XAB = model("xab", ("xa", "ax", "PP", "x1"), ("xb", "bx"))
table("w T58 (c)", ["not Perm", "Pn_i", "Pc", "(b_L4)"], "G", ONCE, [
    ("not Perm", TWO), ("Pn_i", XAB), ("Pc", model("zy", ("z", "", "PP", "z1"), ("z", "yz")))], [
    (model("zy", ("zy", "yz zy", "PP", "z1"), ("zy", "yz zy")), "not Perm, Pn_i, Pc, ~(b_L4), ~G")])
written("w T58 (b)", [
    (model("a", ("a", "", "P", "a0"), ("a",)), "G, Uniq, Perm"), (ONCE, "G, Uniq, not Perm"),
    (dated("g01", **FULL), "G, H3_C, H3_K, H3_F, H3_KV, Perm"), (dated("g0", **FULL), "G, H3_C, H3_K, H3_F, H3_KV, not Perm"),
    (dated("g01"), "G, GI_C, GI_K, GI_F, GI_KV, Perm"), (dated("g0"), "G, GI_C, GI_K, GI_F, GI_KV, not Perm")])
written("w Table C: Pht_i is not given by not G", [
    (model("cd", ("cd", "cd", "PP", "d1"), ("",)), "not G, ~Pht_1, ~Pht_2")])
WHEN = lambda dom, time, pres, s2="": model("a", (dom, "", time, pres), (s2,))
written("w M3, n13", [(WHEN("a", "P", "a0"), "HT0, Nht in r, not G"), (WHEN("a", "", "", "a"), "Nht in r, ~HT0, ~not G"),
                      (WHEN("a", "P", "a0", "a"), "HT0, ~Nht in r, ~not G")])
written("w M3, n14", [(WHEN("a", "P", "a0"), "HT0, Cnt_1 in r, good order, not G"),
                      (WHEN("a", "", "", "a"), "Cnt_1 in r, good order, ~HT0, ~not G"),
                      (WHEN("a", "P", "a0", "a"), "HT0, good order, ~Cnt_1 in r, ~not G"),
                      (WHEN("a", "W", "a0", "a"), "HT0, Cnt_1 in r, ~good order, ~not G")])
but = lambda p: [q for q in SIX if q != p] + [f"~{p}"]
written("w M3, T45 (f)", [
    (model("gc", ("gc", "gc", "P", "c0"), ("g",)), but("HT0")),
    (model("gc", ("gc", "gc", "PW", "c0 g1"), ("g",)), but("Prec")),
    (model("gc", ("gc", "gc", "WP", "g01 c1"), ("g",)), but("MC_p")),
    (WHEN("a", "P", "a0", "a"), but("Cnt_1 in r")), (WHEN("a", "P", "a0"), but("Pr_c in r")),
    (model("xu", ("x", "ux", "P", "x0"), ("",)), but("Pc in r"))])
written("w M3, MC_v in n3, n6, n8, g4", [
    (model("a", ("a", "", "PP", "a1"), ("",)), "HT0, MC_v, Cnt_2 in r, not G"),
    (model("a", ("a", "", "P"), ("a",)), "MC_v, Cnt_2 in r, Com_2, G, ~HT0"),
    (model("a", ("a", "", "W", "a0"), ("a",)), "HT0, Cnt_2 in r, Com_2, G, ~MC_v"),
    (model("a", ("a", "", "PP", "a1"), ("a",)), "HT0, MC_v, G, ~Cnt_2 in r, ~Com_2"),
    (model("a", ("", "", "P"), ("",)), "Iso, Prec_f, MC_v, Com_2, not G"),
    (dated(), "Iso, MC_v, Com_2, contingent, H2_d in r, G, ~Prec_f"),
    (dated("g0"), "Iso, Prec_f, Com_2, contingent, H2_d in r, G, ~MC_v"),
    (dated(), "Ct in r, MC_v, Com_2, E1, Pc, (b) in r, Pn_i, G"),
    (model("a", ("a", "", "W", "a0"), ("",)), "Ct in r, Com_2, E1, Pc, (b) in r, Pn_i, ~MC_v, ~G")])

STATES = {"none": ["out"], "bounded": ["out", "always", "part"], "past": ["out", "always", "part", "far"]}
FAR = {("past", "always"), ("past", "far")}
SAY = {"Perm": lambda m: all(p in ("out", "always") for d, _, t, at in m for x, p in at.items() if all(x in e[0] for e in m)),
       "PI_d": lambda m: m[0][2] == "past",
       "Us": lambda m: not any((m[0][2], p) in FAR for p in m[0][3].values()),
       "HT0": lambda m: "out" not in m[0][3].values(),
       "not G": lambda m: not any(all(x in d and all(e != x for _, e in c) for d, c, _, _ in m) for x in THINGS)}


def far(premises, conclusion="not G"):
    sits = [(d, c, t, dict(zip(sorted(d), at))) for d in subsets(THINGS) for c in subsets((y, x) for x in d for y in THINGS if x != y)
            for t in STATES for at in itertools.product(STATES[t], repeat=len(d))]
    count, bad, example = 0, 0, ""
    for m in itertools.product(sits, repeat=2):
        if all(SAY[p](m) for p in premises):
            count += 1
            if not SAY[conclusion](m):
                bad, example = bad + 1, example or str(m)
    return count, bad, example


NINE = ["Perm", "PI_d", "Us", "HT0"]
CHECKS["T58 (d), n9"] = lambda: far(NINE)
MUTANTS["T58 (d), n9"] = {f"without {p}": (lambda p=p: far([q for q in NINE if q != p])) for p in NINE}


def not_given(names=tuple(NINE)):
    """not G gives none of the four, even with the three others."""
    lost = [p for p in names if far(["not G"] + [q for q in NINE if q != p and q in names], p)[1] == 0]
    return len(names), len(lost), str(lost) if lost else ""


CHECKS["T58 (d): not G gives none of its premises"] = not_given
SAY["given"] = lambda m: SAY["not G"](m) or SAY["Perm"](m)
MUTANTS["T58 (d): not G gives none of its premises"] = {"a premise that not G gives": lambda: not_given(tuple(NINE) + ("given",))}


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(10) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   T54 (h): GI_C | count 735 | failures 0
ok   T55 (f): H3_C | count 4845 | failures 0
ok   T54 (h): GI_F | count 735 | failures 0
ok   T55 (f): H3_F | count 4845 | failures 0
ok   T54 (h): GI_KV | count 11760 | failures 0
ok   T55 (f): H3_KV | count 130768 | failures 0
ok   T54 (h): a necessary being causes nothing | count 4300 | failures 0
ok   T54 (b): GI_C | count 27489 | failures 0
ok   T55 (c): H3_C | count 5955840 | failures 0
ok   T54 (b): GI_K | count 9457 | failures 0
ok   T55 (c): H3_K | count 627824 | failures 0
ok   T54 (b): GI_F | count 27489 | failures 0
ok   T55 (c): H3_F | count 5955840 | failures 0
ok   T53 (d), sense 1 | count 12544 | failures 0
ok   T53 (d), sense 2 | count 7168 | failures 0
ok   T58 (a), first way | count 37249 | failures 0
ok   T58 (a), second way | count 37249 | failures 0
ok   T58 (c) | count 22656 | failures 0
ok   Table C: not G gives Nht | count 96240 | failures 0
ok   Table C: not G gives H3_C | count 644608 | failures 0
ok   Table C: not G gives H3_K | count 40288 | failures 0
ok   Table C: not G gives H3_F | count 644608 | failures 0
ok   M3, n13 | count 1433 | failures 0
ok   M3, n14 | count 115 | failures 0
ok   M3, T45 (f) | count 3447 | failures 0
ok   M3, n12 as a case of n5 | count 801 | failures 0
ok   M3, g4 with MC_v | count 70 | failures 0
ok   M3, n6 with MC_v, Com_2 | count 162 | failures 0
ok   M3, n3 with MC_v, Com_2, H2_d in r | count 126 | failures 0
ok   M3, n3 with MC_v, Com_2, H2_s in r | count 126 | failures 0
ok   M3, n6 with MC_v, Cnt_2 in r | count 118 | failures 0
ok   M3, n3 with MC_v, Cnt_2 in r, H2_d in r | count 514 | failures 0
ok   M3, n3 with MC_v, Cnt_2 in r, H2_s in r | count 514 | failures 0
ok   M3, n8 with MC_v and Com_2 | count 126 | failures 0
ok   w T53 (d), sense 1 | count 6 | failures 0
ok   w T53 (d), sense 2 | count 6 | failures 0
ok   w T54 (b), C | count 4 | failures 0
ok   w T55 (c), C | count 4 | failures 0
ok   w T54 (b), K | count 4 | failures 0
ok   w T55 (c), K | count 4 | failures 0
ok   w T54 (b), F | count 4 | failures 0
ok   w T55 (c), F | count 4 | failures 0
ok   w T54 (h), C | count 6 | failures 0
ok   w T55 (f), C | count 5 | failures 0
ok   w T54 (h), F | count 6 | failures 0
ok   w T55 (f), F | count 5 | failures 0
ok   w T54 (h), KV | count 7 | failures 0
ok   w T55 (f), KV | count 6 | failures 0
ok   w T54 (h): K out of reach | count 1 | failures 0
ok   w T52 (a), dated N extended both ways: Pht_i, Pt | count 2 | failures 0
ok   w T58 (c) | count 5 | failures 0
ok   w T58 (b) | count 6 | failures 0
ok   w Table C: Pht_i is not given by not G | count 1 | failures 0
ok   w M3, n13 | count 3 | failures 0
ok   w M3, n14 | count 4 | failures 0
ok   w M3, T45 (f) | count 6 | failures 0
ok   w M3, MC_v in n3, n6, n8, g4 | count 9 | failures 0
ok   T58 (d), n9 | count 227 | failures 0
ok   T58 (d): not G gives none of its premises | count 4 | failures 0
checks: 59 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [T54 (h): GI_C | without G]
exit=1 fails [T54 (h): GI_C | without Nht]
exit=1 fails [T54 (h): GI_C | without Prec_f everywhere]
exit=1 fails [T54 (h): GI_C | without Lim_C1]
exit=1 fails [T55 (f): H3_C | without H3_C]
exit=1 fails [T55 (f): H3_C | without Nht]
exit=1 fails [T55 (f): H3_C | without Prec_f everywhere]
exit=1 fails [T55 (f): H3_C | without Lim_C1]
exit=1 fails [T54 (h): GI_F | without G]
exit=1 fails [T54 (h): GI_F | without Nht]
exit=1 fails [T54 (h): GI_F | without Prec_f everywhere]
exit=1 fails [T54 (h): GI_F | without Lim_F1]
exit=1 fails [T55 (f): H3_F | without H3_F]
exit=1 fails [T55 (f): H3_F | without Nht]
exit=1 fails [T55 (f): H3_F | without Prec_f everywhere]
exit=1 fails [T55 (f): H3_F | without Lim_F1]
exit=1 fails [T54 (h): GI_KV | without G]
exit=1 fails [T54 (h): GI_KV | without Nht]
exit=1 fails [T54 (h): GI_KV | without Prec_f everywhere]
exit=1 fails [T54 (h): GI_KV | without Lim_C1]
exit=1 fails [T54 (h): GI_KV | without Lim_F1]
exit=1 fails [T55 (f): H3_KV | without H3_KV]
exit=1 fails [T55 (f): H3_KV | without Nht]
exit=1 fails [T55 (f): H3_KV | without Prec_f everywhere]
exit=1 fails [T55 (f): H3_KV | without Lim_C1]
exit=1 fails [T55 (f): H3_KV | without Lim_F1]
exit=1 fails [T54 (h): a necessary being causes nothing | without Nht]
exit=1 fails [T54 (h): a necessary being causes nothing | without Prec_f everywhere]
exit=1 fails [T54 (b): GI_C | without G]
exit=1 fails [T54 (b): GI_C | without Nht]
exit=1 fails [T54 (b): GI_C | without Pt, C]
exit=1 fails [T55 (c): H3_C | without H3_C]
exit=1 fails [T55 (c): H3_C | without Nht]
exit=1 fails [T55 (c): H3_C | without Pt, C]
exit=1 fails [T54 (b): GI_K | without G]
exit=1 fails [T54 (b): GI_K | without Nht]
exit=1 fails [T54 (b): GI_K | without Pt, K]
exit=1 fails [T55 (c): H3_K | without H3_K]
exit=1 fails [T55 (c): H3_K | without Nht]
exit=1 fails [T55 (c): H3_K | without Pt, K]
exit=1 fails [T54 (b): GI_F | without G]
exit=1 fails [T54 (b): GI_F | without Nht]
exit=1 fails [T54 (b): GI_F | without Pt, F]
exit=1 fails [T55 (c): H3_F | without H3_F]
exit=1 fails [T55 (c): H3_F | without Nht]
exit=1 fails [T55 (c): H3_F | without Pt, F]
exit=1 fails [T53 (d), sense 1 | without G]
exit=1 fails [T53 (d), sense 1 | without H2_d in r]
exit=1 fails [T53 (d), sense 1 | without Nht]
exit=1 fails [T53 (d), sense 1 | without a contingent began 1]
exit=1 fails [T53 (d), sense 1 | without Pht_1]
exit=1 fails [T53 (d), sense 2 | without G]
exit=1 fails [T53 (d), sense 2 | without H2_d in r]
exit=1 fails [T53 (d), sense 2 | without Nht]
exit=1 fails [T53 (d), sense 2 | without a contingent began 2]
exit=1 fails [T53 (d), sense 2 | without Pht_2]
exit=1 fails [T58 (a), first way | without Perm]
exit=1 fails [T58 (a), second way | without here and not there is contingent]
exit=1 fails [T58 (c) | without not Perm]
exit=1 fails [T58 (c) | without Pn_i]
exit=1 fails [T58 (c) | without Pc]
exit=1 fails [T58 (c) | without (b_L4)]
exit=1 fails [Table C: not G gives Nht | without not G]
exit=1 fails [Table C: not G gives H3_C | without not G]
exit=1 fails [Table C: not G gives H3_K | without not G]
exit=1 fails [Table C: not G gives H3_F | without not G]
exit=1 fails [M3, n13 | without HT0]
exit=1 fails [M3, n13 | without Nht in r]
exit=1 fails [M3, n14 | without HT0]
exit=1 fails [M3, n14 | without Cnt_1 in r]
exit=1 fails [M3, n14 | without good order]
exit=1 fails [M3, T45 (f) | without HT0]
exit=1 fails [M3, T45 (f) | without Prec]
exit=1 fails [M3, T45 (f) | without MC_p]
exit=1 fails [M3, T45 (f) | without Cnt_1 in r]
exit=1 fails [M3, T45 (f) | without Pr_c in r]
exit=1 fails [M3, T45 (f) | without Pc in r]
exit=1 fails [M3, n12 as a case of n5 | without HT0]
exit=1 fails [M3, n12 as a case of n5 | without Prec]
exit=1 fails [M3, n12 as a case of n5 | without Pc in r]
exit=1 fails [M3, g4 with MC_v | without Ct in r]
exit=1 fails [M3, g4 with MC_v | without Com_2]
exit=1 fails [M3, g4 with MC_v | without E1]
exit=1 fails [M3, g4 with MC_v | without MC_v]
exit=1 fails [M3, g4 with MC_v | without Pc]
exit=1 fails [M3, g4 with MC_v | without (b) in r]
exit=1 fails [M3, g4 with MC_v | without Pn_i]
exit=1 fails [M3, n6 with MC_v, Com_2 | without HT0]
exit=1 fails [M3, n6 with MC_v, Com_2 | without MC_v]
exit=1 fails [M3, n6 with MC_v, Com_2 | without Com_2]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_d in r | without Prec_f]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_d in r | without MC_v]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_d in r | without H2_d in r]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_d in r | without contingent]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_d in r | without Com_2]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_s in r | without Prec_f]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_s in r | without MC_v]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_s in r | without H2_s in r]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_s in r | without contingent]
exit=1 fails [M3, n3 with MC_v, Com_2, H2_s in r | without Com_2]
exit=1 fails [M3, n6 with MC_v, Cnt_2 in r | without HT0]
exit=1 fails [M3, n6 with MC_v, Cnt_2 in r | without MC_v]
exit=1 fails [M3, n6 with MC_v, Cnt_2 in r | without Cnt_2 in r]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_d in r | without Prec_f]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_d in r | without MC_v]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_d in r | without H2_d in r]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_d in r | without contingent]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_d in r | without Cnt_2 in r]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_s in r | without Prec_f]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_s in r | without MC_v]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_s in r | without H2_s in r]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_s in r | without contingent]
exit=1 fails [M3, n3 with MC_v, Cnt_2 in r, H2_s in r | without Cnt_2 in r]
exit=1 fails [M3, n8 with MC_v and Com_2 | without Iso]
exit=1 fails [M3, n8 with MC_v and Com_2 | without Prec_f]
exit=1 fails [M3, n8 with MC_v and Com_2 | without MC_v]
exit=1 fails [M3, n8 with MC_v and Com_2 | without Com_2]
exit=1 fails [w T53 (d), sense 1 | line 0]
exit=1 fails [w T53 (d), sense 1 | line 1]
exit=1 fails [w T53 (d), sense 1 | line 2]
exit=1 fails [w T53 (d), sense 1 | line 3]
exit=1 fails [w T53 (d), sense 1 | line 4]
exit=1 fails [w T53 (d), sense 1 | line 5]
exit=1 fails [w T53 (d), sense 2 | line 0]
exit=1 fails [w T53 (d), sense 2 | line 1]
exit=1 fails [w T53 (d), sense 2 | line 2]
exit=1 fails [w T53 (d), sense 2 | line 3]
exit=1 fails [w T53 (d), sense 2 | line 4]
exit=1 fails [w T53 (d), sense 2 | line 5]
exit=1 fails [w T54 (b), C | line 0]
exit=1 fails [w T54 (b), C | line 1]
exit=1 fails [w T54 (b), C | line 2]
exit=1 fails [w T54 (b), C | line 3]
exit=1 fails [w T55 (c), C | line 0]
exit=1 fails [w T55 (c), C | line 1]
exit=1 fails [w T55 (c), C | line 2]
exit=1 fails [w T55 (c), C | line 3]
exit=1 fails [w T54 (b), K | line 0]
exit=1 fails [w T54 (b), K | line 1]
exit=1 fails [w T54 (b), K | line 2]
exit=1 fails [w T54 (b), K | line 3]
exit=1 fails [w T55 (c), K | line 0]
exit=1 fails [w T55 (c), K | line 1]
exit=1 fails [w T55 (c), K | line 2]
exit=1 fails [w T55 (c), K | line 3]
exit=1 fails [w T54 (b), F | line 0]
exit=1 fails [w T54 (b), F | line 1]
exit=1 fails [w T54 (b), F | line 2]
exit=1 fails [w T54 (b), F | line 3]
exit=1 fails [w T55 (c), F | line 0]
exit=1 fails [w T55 (c), F | line 1]
exit=1 fails [w T55 (c), F | line 2]
exit=1 fails [w T55 (c), F | line 3]
exit=1 fails [w T54 (h), C | line 0]
exit=1 fails [w T54 (h), C | line 1]
exit=1 fails [w T54 (h), C | line 2]
exit=1 fails [w T54 (h), C | line 3]
exit=1 fails [w T54 (h), C | line 4]
exit=1 fails [w T54 (h), C | line 5]
exit=1 fails [w T55 (f), C | line 0]
exit=1 fails [w T55 (f), C | line 1]
exit=1 fails [w T55 (f), C | line 2]
exit=1 fails [w T55 (f), C | line 3]
exit=1 fails [w T55 (f), C | line 4]
exit=1 fails [w T54 (h), F | line 0]
exit=1 fails [w T54 (h), F | line 1]
exit=1 fails [w T54 (h), F | line 2]
exit=1 fails [w T54 (h), F | line 3]
exit=1 fails [w T54 (h), F | line 4]
exit=1 fails [w T54 (h), F | line 5]
exit=1 fails [w T55 (f), F | line 0]
exit=1 fails [w T55 (f), F | line 1]
exit=1 fails [w T55 (f), F | line 2]
exit=1 fails [w T55 (f), F | line 3]
exit=1 fails [w T55 (f), F | line 4]
exit=1 fails [w T54 (h), KV | line 0]
exit=1 fails [w T54 (h), KV | line 1]
exit=1 fails [w T54 (h), KV | line 2]
exit=1 fails [w T54 (h), KV | line 3]
exit=1 fails [w T54 (h), KV | line 4]
exit=1 fails [w T54 (h), KV | line 5]
exit=1 fails [w T54 (h), KV | line 6]
exit=1 fails [w T55 (f), KV | line 0]
exit=1 fails [w T55 (f), KV | line 1]
exit=1 fails [w T55 (f), KV | line 2]
exit=1 fails [w T55 (f), KV | line 3]
exit=1 fails [w T55 (f), KV | line 4]
exit=1 fails [w T55 (f), KV | line 5]
exit=1 fails [w T54 (h): K out of reach | line 0]
exit=1 fails [w T52 (a), dated N extended both ways: Pht_i, Pt | line 0]
exit=1 fails [w T52 (a), dated N extended both ways: Pht_i, Pt | line 1]
exit=1 fails [w T58 (c) | line 0]
exit=1 fails [w T58 (c) | line 1]
exit=1 fails [w T58 (c) | line 2]
exit=1 fails [w T58 (c) | line 3]
exit=1 fails [w T58 (c) | line 4]
exit=1 fails [w T58 (b) | line 0]
exit=1 fails [w T58 (b) | line 1]
exit=1 fails [w T58 (b) | line 2]
exit=1 fails [w T58 (b) | line 3]
exit=1 fails [w T58 (b) | line 4]
exit=1 fails [w T58 (b) | line 5]
exit=1 fails [w Table C: Pht_i is not given by not G | line 0]
exit=1 fails [w M3, n13 | line 0]
exit=1 fails [w M3, n13 | line 1]
exit=1 fails [w M3, n13 | line 2]
exit=1 fails [w M3, n14 | line 0]
exit=1 fails [w M3, n14 | line 1]
exit=1 fails [w M3, n14 | line 2]
exit=1 fails [w M3, n14 | line 3]
exit=1 fails [w M3, T45 (f) | line 0]
exit=1 fails [w M3, T45 (f) | line 1]
exit=1 fails [w M3, T45 (f) | line 2]
exit=1 fails [w M3, T45 (f) | line 3]
exit=1 fails [w M3, T45 (f) | line 4]
exit=1 fails [w M3, T45 (f) | line 5]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 0]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 1]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 2]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 3]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 4]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 5]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 6]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 7]
exit=1 fails [w M3, MC_v in n3, n6, n8, g4 | line 8]
exit=1 fails [T58 (d), n9 | without Perm]
exit=1 fails [T58 (d), n9 | without PI_d]
exit=1 fails [T58 (d), n9 | without Us]
exit=1 fails [T58 (d), n9 | without HT0]
exit=1 fails [T58 (d): not G gives none of its premises | a premise that not G gives]
mutants: 230 ; not killed: 0 ; checks without a mutant: []
```

### `check_m4_rc_bases.py` : témoins infinis, T19 (a), clause M4-2, observation (vérificateur)

```python
"""M4, recheck after corrections: infinite witnesses, clause M4-2, trial by observation, T19 (a).

Part I. An infinite model is given by rules on letters and the integers and
read on its first N terms, N = 6, 9, 12. A statement on every term is read on
the terms whose causes are in view (the two last terms are left out); "(b)" is
taken as false when the longest chain of causes grows with N. This stands for
the infinite model, it does not prove what holds of it. Two finite models are
read by the same rules.
Part II. T19 (a) towards successive choices: for each relation R, total on a set
of one to three things, the model of pairs (x, n), where (y, n + 1) is cause of
(x, n) when R(x, y), cut at depth 4.
Part III. Clause M4-2: under option (b) a thing also rests on another thing
when a true statement with a new word names both and gives, by its limits, that
the first exists. Every model with two things and two situations.
Part IV. R10: for each model of the base with two things and two situations,
and each reading, one extended model where a thing of r is Pers_L and one where
it is not; then H3_L, non-H3_L, GP_L, GI_L each true and each false; the facts of r are kept.

Usage: check_m4_rc_bases.py [--mutant CHECK NAME | --all-mutants]
"""
import concurrent.futures
import itertools
import subprocess
import sys

CHECKS, MUTANTS = {}, {}


def check(name, run, **mutants):
    CHECKS[name] = run
    MUTANTS[name] = {k.replace("_", " "): (lambda v=v: run(**v)) for k, v in mutants.items()}


def closure(pairs):
    reach = set(pairs)
    while True:
        more = {(a, d) for a, b in reach for c, d in reach if b == c} - reach
        if not more:
            return reach
        reach |= more


def longest(causes):
    up = {}
    for y, x in causes:
        up.setdefault(x, set()).add(y)
    memo = {}

    def depth(x, trail=()):
        if x in trail:
            return 10 ** 6
        if x not in memo:
            memo[x] = 1 + max((depth(y, trail + (x,)) for y in up.get(x, ())), default=0)
        return memo[x]
    return max(map(depth, list(up)), default=0)


def read(rule, size):
    """rule(size): a list of (domain, causes, words); a term is an integer, or a letter and an integer."""
    sits = rule(size)
    rank = lambda x: x if isinstance(x, int) else x[1] if isinstance(x, tuple) else 0
    seen = lambda x: rank(x) < size - 2
    inev = set.intersection(*[set(d) for d, _, _ in sits])
    some = set().union(*[d for d, _, _ in sits])
    eff = [{x for _, x in c} for _, c, _ in sits]
    reaches = [closure(c) for _, c, _ in sits]
    nec = {x for x in inev if seen(x) and not any(x in e for e in eff)}
    dom, causes, words = sits[0]
    reach = reaches[0]
    cont = dom - inev
    parts = lambda m: {y for y, x in words.get("P", ()) if x == m}
    ends = lambda k, x: any(y not in eff[k] and seen(y) for y, z in reaches[k] if z == x)
    joined = lambda x, y: (x, y) in reach or (y, x) in reach or any((z, x) in reach and (z, y) in reach for z in dom)
    varies = lambda x: any(p[0] == x and x in d and p not in c for _, k, _ in sits for p in k for d, c, _ in sits)
    whole_of = [k for k in dom if cont - {k} and parts(k) == cont - {k}]
    out = {"E1": bool(dom), "G": bool(nec), "longest": max(longest(c) for _, c, _ in sits),
           "contingent": bool(cont),
           "Acyc": all(longest(c) < 10 ** 6 for _, c, _ in sits),
           "Pr_c": all(x in e for (d, _, _), e in zip(sits, eff) for x in d if seen(x) and x not in inev),
           "Pc": all(y in d for d, c, _ in sits for y, _ in c),
           "(b_fin)": all(x not in eff[k] or ends(k, x) for k, (d, _, _) in enumerate(sits) for x in d if seen(x)),
           "(b_L4)": all(x not in eff[k] or ends(k, x) for k in range(len(sits)) for x in inev if seen(x)),
           "Pn_i": all(p in c for _, k, _ in sits for p in k if p[1] in inev and p[0] in some for _, c, _ in sits),
           "Nec": some == inev, "Plur": len(nec) > 1,
           "Sep": any(not joined(x, y) for x, y in itertools.combinations(sorted((x for x in cont if seen(x)), key=str), 2)),
           "Cnst_i": not any(varies(x) for x in inev),
           "Mo": any(dom - {x} <= parts(x) for x in dom),
           "Ptc": not any(p in causes for p in words.get("P", ())),
           "PdT": all((x, y) in causes for y, x in words.get("P", ())),
           "k": bool(whole_of), "an inevitable": bool(inev),
           "Prov": all(any(p[1] == x for p in u.get("F", ())) for d, _, u in sits for x in d - inev if seen(x))}
    for w in "KCAF":
        have = [{x if w == "K" else x[0] for x in u.get(w, ())} for _, _, u in sits]
        here = {x for x in have[0] if seen(x) and x in eff[0]}
        out[f"some {w}"] = bool(have[0])
        out[f"Or_{w}"] = all(any(z in have[0] for z, y in reach if y == x) for x in here)
        out[f"Ex_{w}"] = all(any(z in have[0] for z, y in causes if y == x) for x in here)
        out[f"Tr_{w}"] = all(z in have[0] for z, y in causes if y in here)
        out[f"dep_{w}"] = all(x in e for h, e in zip(have, eff) for x in h if seen(x))
        out[f"GP_{w}"] = any(h & nec for h in have)
        out[f"H3_{w}"] = all(any(g in h for h in have) for g in nec)
    out["limits"] = all(p[0] in d and p in c and any(p[0] in e and p not in k for e, k, _ in sits)
                        for d, c, u in sits for w in "CA" for p in u.get(w, ())) and all(
                        p in s and p[0] in d for (d, _, u), s in zip(sits, reaches) for p in u.get("F", ())) and all(
                        u.get("K", set()) <= d for d, _, u in sits) and not any(x == y for _, _, u in sits for x, y in u.get("P", ()))
    return out


def chain(n, step=1, tag=None):
    name = (lambda k: k) if tag is None else (lambda k: (tag, k))
    return {(name(k + step), name(k)) for k in range(n - step)}


def rows():
    q = lambda n: set(range(n))
    none = (set(), set(), {})
    line = lambda n, **w: (q(n), chain(n), w)
    base = "Pr_c, Pc, Pn_i, Acyc, limits, "
    two = lambda n: ({(t, k) for t in "xy" for k in range(n)}, chain(n, tag="x") | chain(n, tag="y"), {})
    inner = lambda n, **w: ({"p"} | q(n), {("p", k) for k in q(n)} | chain(n), w)
    alone = ({"p"}, set(), {})
    single = lambda n: ({"p"} | q(n), {("p", k) for k in q(n)}, {})
    others = lambda n: (q(n), chain(n, 2), {})
    return {
        "T50 (a) without (b): two chains": (lambda n: [two(n), none], base + "Sep, contingent, ~(b), ~Plur"),
        "T51 (f) without (b): the chain": (lambda n: [line(n), none], "E1, Cnst_i, Pr_c, Pc, limits, ~(b), ~G"),
        "T53 (b) without (b): each term knowing": (
            lambda n: [line(n, K=q(n)), none], base + "some K, Or_K, Tr_K, ~(b), ~(b_fin), ~GP_K, ~G"),
        "T53 (c), (e) without (b): each term aimed at": (
            lambda n: [line(n, F=chain(n)), none], base + "E1, contingent, Prov, some F, Or_F, ~(b), ~GP_F, ~G"),
        "T53 (g), C, without (b)": (lambda n: [line(n, C=chain(n)), others(n), none], base + "some C, Or_C, ~(b), ~GP_C, ~G"),
        "T53 (g), KC, without (b)": (
            lambda n: [line(n, C=chain(n), A=chain(n), K=q(n) - {0}), others(n), none], base + "some A, Or_A, ~(b), ~GP_A, ~G"),
        "T53 (g), F, without (b)": (lambda n: [line(n, F=chain(n)), none], base + "some F, Or_F, ~(b), ~GP_F"),
        "T54 (g) without G, common model of T55 (g)": (
            lambda n: [line(n), line(n)], base + "Nec, H3_C, H3_A, H3_F, H3_K, ~(b_L4), ~G"),
        "T55 (a) without (b)": (lambda n: [line(n, K=q(n)), none], "some K, Or_K, Tr_K, dep_K, limits, ~(b), ~(b_fin)"),
        "T57 (d) without Mo: the chain": (lambda n: [line(n), none], base + "Ptc, PdT, ~Mo, ~G"),
        "T57 (d) without Ptc: the chain and its whole": (
            lambda n: [({"m"} | q(n), chain(n) | {(0, "m")}, {"P": {(k, "m") for k in q(n)}}), none], base + "Mo, ~Ptc, ~PdT, ~G"),
        "T57 (g) without k: the chain": (lambda n: [line(n), none], base + "Ptc, (b_L4), ~k, ~G"),
        "T57 (g) without Ptc": (
            lambda n: [({"k"} | q(n), chain(n) | {(0, "k")}, {"P": {(j, "k") for j in q(n)}}), none], base + "k, (b_L4), ~Ptc, ~G"),
        "T57 (g) without (b_L4)": (
            lambda n: [({"k", "c"} | q(n), chain(n) | {(0, "k"), (0, "c")}, {"P": {("c", "k")}}), line(n)],
            base + "k, Ptc, an inevitable, ~(b_L4), ~G"),
        "T58 (c) without (b_L4), dates left aside": (lambda n: [line(n), line(n)], base + "an inevitable, ~(b_L4), ~G"),
        "L16: (b_fin) for (b), Or and Ex, each q knowing": (
            lambda n: [inner(n, K=q(n)), alone], base + "(b_fin), some K, Or_K, Ex_K, dep_K, G, ~(b), ~Tr_K, ~GP_K"),
        "L16: (b_fin) for (b), Or_KC": (
            lambda n: [inner(n, K=q(n) - {0}, C=chain(n), A=chain(n)), alone, single(n)],
            base + "(b_fin), some A, Or_A, Ex_A, G, ~(b), ~Tr_A, ~GP_A"),
        "finite: k inevitable, caused by its part": (
            lambda n: [({"k", "c"}, {("c", "k")}, {"P": {("c", "k")}}), ({"k"}, set(), {})],
            "k, Pc, (b), (b_L4), ~Ptc, ~Pn_i, ~G"),
        "finite: a contingent alone, no other contingent, H2_d, Uc, PdT": (
            lambda n: [({"g", "k"}, {("g", "k")}, {}), ({"g"}, set(), {})], base + "contingent, PdT, (b), ~k, G"),
    }


def infinite(rule, wanted, spoil=False):
    wanted = wanted.split(", ")
    if spoil:
        wanted[-1] = wanted[-1][1:] if wanted[-1][0] == "~" else "~" + wanted[-1]
    found = [read(rule, n) for n in (6, 9, 12)]
    growing = found[0]["longest"] < found[1]["longest"] < found[2]["longest"] < 10 ** 6
    for f in found:
        f["(b)"] = not growing
    bad = [(k, w) for k, f in enumerate(found) for w in wanted if f[w.lstrip("~")] == w.startswith("~")]
    return len(found), len(bad), str(bad[:3]) if bad else ""


for name, (rule, wanted) in rows().items():
    CHECKS[name] = lambda rule=rule, wanted=wanted: infinite(rule, wanted)
    MUTANTS[name] = {"last statement reversed": lambda rule=rule, wanted=wanted: infinite(rule, wanted, True)}


def extension(total=True, indexed=True, straight=True, depth=4):
    count, bad, example = 0, 0, ""
    for n in (1, 2, 3):
        cells = list(itertools.product(range(n), repeat=2))
        for bits in itertools.product((0, 1), repeat=len(cells)):
            rel = {c for c, b in zip(cells, bits) if b}
            if total and any(not any((x, y) in rel for y in range(n)) for x in range(n)):
                continue
            if not total and not rel:
                continue
            count += 1
            level = lambda k: k if indexed else 0
            dom = {(x, level(k)) for x in range(n) for k in range(depth + 1)}
            causes = {((y, level(k + 1)), (x, level(k))) for x, y in rel for k in range(depth)}
            if not straight:
                causes = {(e, c) for c, e in causes}
            wrong = [(x, k) for x in range(n) for k in range(depth) if not any(e == (x, level(k)) for _, e in causes)]
            wrong += [c for c in causes if c[0] == c[1] or not set(c) <= dom]
            wrong += ["cycle"] if any(a == b for a, b in closure(causes)) else []
            up = {}
            for c, e in causes:
                up.setdefault(e, []).append(c)
            paths = [[(x, 0)] for x in range(n)]
            for _ in range(depth):
                paths = [p + [c] for p in paths for c in up.get(p[-1], [])]
            wrong += [p for p in paths if any((a[0], b[0]) not in rel for a, b in zip(p, p[1:]))]
            if wrong:
                bad, example = bad + 1, example or f"{sorted(rel)}: {wrong[0]}"
    return count, bad, example


check("T19 (a) towards successive choices, cut at depth 4", extension,
      a_relation_not_total=dict(total=False), no_index=dict(indexed=False), cause_reversed=dict(straight=False))

power = lambda items: [frozenset(c) for n in range(len(items) + 1) for c in itertools.combinations(items, n)]
DOMS = [frozenset(d) for n in range(3) for d in itertools.combinations("ab", n)]
CROSS = (("a", "b"), ("b", "a"))
EACH = [(x, y) for x in "ab" for y in "ab"]


def bare():
    for d0, d1 in itertools.product(DOMS, repeat=2):
        for c0 in power([p for p in CROSS if p[1] in d0]):
            for c1 in power([p for p in CROSS if p[1] in d1]):
                yield [(d0, c0, {}), (d1, c1, {})]


def allowed(word, m, k, limited):
    d, c, _ = m[k]
    e, f, _ = m[1 - k]
    if not limited:
        return EACH
    if word == "K":
        return [p for p in EACH if set(p) <= d]
    if word == "F":
        return [p for p in closure(c) if p[0] in d]
    return [p for p in c if p[0] in d and p[0] in e and p not in f]


def necessary(m, clause):
    """clause 'a': only a cause makes a thing rest on another. 'b': a statement with a new word too."""
    inev = set.intersection(*[set(d) for d, _, _ in m])
    rests = {x for _, c, _ in m for _, x in c}
    if clause == "b":
        rests |= {x for _, _, w in m for e in w.values() for p in e for x in p if len(set(p)) == 2}
    return inev - rests


def under_two(clause="b", limited=True):
    """H3_KV: in one situation, the necessary being knows, and chooses or aims."""
    count, bad, example = 0, 0, ""
    for m in bare():
        options = [[{"K": k, "C": c, "F": f} for k in power(allowed("K", m, i, limited))
                    for c in power(allowed("C", m, i, limited)) for f in power(allowed("F", m, i, limited))] for i in (0, 1)]
        for w0, w1 in itertools.product(*options):
            nec = necessary([(m[0][0], m[0][1], w0), (m[1][0], m[1][1], w1)], clause)
            has = {x for w in (w0, w1) for x in "ab" if holds("KV", x, w)}
            if not nec <= has:
                continue
            count += 1
            if nec:
                bad, example = bad + 1, example or f"{m} {w0} {w1}"
    return count, bad, example


def under(word, clause="b", limited=True, conclusion="no necessary being"):
    count, bad, example = 0, 0, ""
    for m in bare():
        for e0, e1 in itertools.product(power(allowed(word, m, 0, limited)), power(allowed(word, m, 1, limited))):
            n = [(m[0][0], m[0][1], {word: e0}), (m[1][0], m[1][1], {word: e1})]
            nec = necessary(n, clause)
            has = {p[0] for e in (e0, e1) for p in e}
            if not nec <= has:
                continue
            count += 1
            if nec:
                bad, example = bad + 1, example or str(n)
    return count, bad, example


for w, label in (("C", "H3_C, and H3_KC"), ("F", "H3_F")):
    check(f"M4-2 (b): {label} leaves no necessary being", lambda w=w, **how: under(w, **how),
          clause_a=dict(clause="a"), without_the_limits=dict(limited=False))

check("M4-2 (b): H3_KV leaves no necessary being", under_two, clause_a=dict(clause="a"))


def lines(spoil=None):
    knows = {"K": frozenset({("a", "a")})}
    crossed = {"K": frozenset(CROSS)}
    ab, a, no = frozenset("ab"), frozenset("a"), frozenset()
    chosen = [(ab, frozenset({("a", "b")}), {"C": frozenset({("a", "b")})}), (a, no, {})]
    got = [necessary([(a, no, knows), (a, no, knows)], "b") == {"a"},
           necessary([(ab, no, crossed), (ab, no, crossed)], "a") == {"a", "b"},
           necessary([(ab, no, crossed), (ab, no, crossed)], "b") == set(),
           necessary(chosen, "a") == {"a"}, necessary(chosen, "b") == set()]
    got = [v != (spoil == k) for k, v in enumerate(got)]
    return len(got), got.count(False), str(got) if False in got else ""


check("M4-2: (a) and (b) on the models of the notes", lines, **{f"line_{k}": dict(spoil=k) for k in range(5)})

READINGS = ("C", "K", "F", "KV", "KC")


def holds(reading, x, w):
    who = lambda t: any(p[0] == x for p in w.get(t, ()))
    return {"C": who("C"), "K": who("K"), "F": who("F"), "KV": who("K") and (who("C") or who("F")),
            "KC": any(p[0] == x and p in w.get("K", ()) for p in w.get("C", ()))}[reading]


def words_for(reading, x, y):
    one = frozenset({(x, y)})
    return {"C": {"C": one}, "K": {"K": frozenset({(x, x)})}, "F": {"F": one}, "KV": {"K": frozenset({(x, x)}), "F": one},
            "KC": {"C": one, "K": one}}[reading]


def pers(reading, x, m):
    return any(x in d and holds(reading, x, w) for d, _, w in m)


def respected(m):
    for d, c, w in m:
        for p in w.get("C", ()):
            if p not in c or p[0] not in d or not any(p[0] in e and p not in f for e, f, _ in m):
                return False
        if any(not set(p) <= d for p in w.get("K", ())) or any(p not in closure(c) or p[0] not in d for p in w.get("F", ())):
            return False
    return True


def same_r(m, n):
    names = {"a", "b"}
    return m[0][0] == n[0][0] & names and m[0][1] == {p for p in n[0][1] if set(p) <= names}


def acting(m, x, reading):
    """One more situation, where x produces a new thing e; the words hold there."""
    return m + [(frozenset({x, "e"}), frozenset({(x, "e")}), words_for(reading, x, "e"))]


def one_thing(reading, act=True, empty=True):
    count, bad, example = 0, 0, ""
    for m in bare():
        for x in sorted(m[0][0]):
            count += 1
            full = acting(m, x, reading) if act else m
            none = m if empty else acting(m, x, reading)
            good = pers(reading, x, full) and respected(full) and same_r(m, full) and not pers(reading, x, none)
            if not good:
                bad, example = bad + 1, example or f"{m} {x}"
    return count, bad, example


def add(m, thing):
    return [(d | {thing}, c, w) for d, c, w in m]


def thesis(reading, g_everywhere=True, act=True):
    """H3_L, non-H3_L, GP_L, GI_L: each true and each false, for the same facts of r."""
    count, bad, example = 0, 0, ""
    for m in bare():
        count += 1
        built = [m + [(frozenset(), frozenset(), {})], add(m, "g") if g_everywhere else m]
        built.append(acting(built[1], "g", reading) if act else built[1])
        table = []
        for n in built:
            nec = necessary(n, "a")
            are = [pers(reading, x, n) for x in nec]
            table.append((all(are), not any(are), any(are), bool(nec) and not any(are)))
        good = table == [(True, True, False, False), (False, True, False, True), (True, False, True, False)]
        if not good or not all(respected(n) and same_r(m, n) for n in built):
            bad, example = bad + 1, example or f"{m} {table}"
    return count, bad, example


for L in READINGS:
    check(f"R10: a thing of r is {L}, or not, for the same facts", lambda L=L, **how: one_thing(L, **how),
          no_situation_added=dict(act=False), words_not_emptied=dict(empty=False))
    check(f"R10: H3_{L}, non-H3_{L}, GP_{L}, GI_{L}, each way", lambda L=L, **how: thesis(L, **how),
          no_necessary_being_added=dict(g_everywhere=False), no_situation_added=dict(act=False))


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def main(argv):
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    if argv[:1] == ["--all-mutants"]:
        jobs = [(c, n) for c in MUTANTS for n in MUTANTS[c]]
        call = lambda j: subprocess.run([sys.executable, "-I", __file__, "--mutant", *j], capture_output=True, text=True)
        wrong = 0
        with concurrent.futures.ThreadPoolExecutor(6) as pool:
            for job, done in zip(jobs, pool.map(call, jobs)):
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[0]} | {job[1]}]")
        print("mutants:", len(jobs), "; not killed:", wrong, "; checks without a mutant:", [c for c in CHECKS if not MUTANTS.get(c)])
        return 1 if wrong else 0
    failed = sum(not report(n, f()) for n, f in CHECKS.items())
    print("checks:", len(CHECKS), "; checks failed:", failed)
    return 1 if failed else 0


sys.exit(main(sys.argv[1:]))
```

Sortie, code 0 :

```text
ok   T50 (a) without (b): two chains | count 3 | failures 0
ok   T51 (f) without (b): the chain | count 3 | failures 0
ok   T53 (b) without (b): each term knowing | count 3 | failures 0
ok   T53 (c), (e) without (b): each term aimed at | count 3 | failures 0
ok   T53 (g), C, without (b) | count 3 | failures 0
ok   T53 (g), KC, without (b) | count 3 | failures 0
ok   T53 (g), F, without (b) | count 3 | failures 0
ok   T54 (g) without G, common model of T55 (g) | count 3 | failures 0
ok   T55 (a) without (b) | count 3 | failures 0
ok   T57 (d) without Mo: the chain | count 3 | failures 0
ok   T57 (d) without Ptc: the chain and its whole | count 3 | failures 0
ok   T57 (g) without k: the chain | count 3 | failures 0
ok   T57 (g) without Ptc | count 3 | failures 0
ok   T57 (g) without (b_L4) | count 3 | failures 0
ok   T58 (c) without (b_L4), dates left aside | count 3 | failures 0
ok   L16: (b_fin) for (b), Or and Ex, each q knowing | count 3 | failures 0
ok   L16: (b_fin) for (b), Or_KC | count 3 | failures 0
ok   finite: k inevitable, caused by its part | count 3 | failures 0
ok   finite: a contingent alone, no other contingent, H2_d, Uc, PdT | count 3 | failures 0
ok   T19 (a) towards successive choices, cut at depth 4 | count 353 | failures 0
ok   M4-2 (b): H3_C, and H3_KC leaves no necessary being | count 100 | failures 0
ok   M4-2 (b): H3_F leaves no necessary being | count 659 | failures 0
ok   M4-2 (b): H3_KV leaves no necessary being | count 188985 | failures 0
ok   M4-2: (a) and (b) on the models of the notes | count 5 | failures 0
ok   R10: a thing of r is C, or not, for the same facts | count 108 | failures 0
ok   R10: H3_C, non-H3_C, GP_C, GI_C, each way | count 81 | failures 0
ok   R10: a thing of r is K, or not, for the same facts | count 108 | failures 0
ok   R10: H3_K, non-H3_K, GP_K, GI_K, each way | count 81 | failures 0
ok   R10: a thing of r is F, or not, for the same facts | count 108 | failures 0
ok   R10: H3_F, non-H3_F, GP_F, GI_F, each way | count 81 | failures 0
ok   R10: a thing of r is KV, or not, for the same facts | count 108 | failures 0
ok   R10: H3_KV, non-H3_KV, GP_KV, GI_KV, each way | count 81 | failures 0
ok   R10: a thing of r is KC, or not, for the same facts | count 108 | failures 0
ok   R10: H3_KC, non-H3_KC, GP_KC, GI_KC, each way | count 81 | failures 0
checks: 34 ; checks failed: 0
```

Mutants, code de la série 0 :

```text
exit=1 fails [T50 (a) without (b): two chains | last statement reversed]
exit=1 fails [T51 (f) without (b): the chain | last statement reversed]
exit=1 fails [T53 (b) without (b): each term knowing | last statement reversed]
exit=1 fails [T53 (c), (e) without (b): each term aimed at | last statement reversed]
exit=1 fails [T53 (g), C, without (b) | last statement reversed]
exit=1 fails [T53 (g), KC, without (b) | last statement reversed]
exit=1 fails [T53 (g), F, without (b) | last statement reversed]
exit=1 fails [T54 (g) without G, common model of T55 (g) | last statement reversed]
exit=1 fails [T55 (a) without (b) | last statement reversed]
exit=1 fails [T57 (d) without Mo: the chain | last statement reversed]
exit=1 fails [T57 (d) without Ptc: the chain and its whole | last statement reversed]
exit=1 fails [T57 (g) without k: the chain | last statement reversed]
exit=1 fails [T57 (g) without Ptc | last statement reversed]
exit=1 fails [T57 (g) without (b_L4) | last statement reversed]
exit=1 fails [T58 (c) without (b_L4), dates left aside | last statement reversed]
exit=1 fails [L16: (b_fin) for (b), Or and Ex, each q knowing | last statement reversed]
exit=1 fails [L16: (b_fin) for (b), Or_KC | last statement reversed]
exit=1 fails [finite: k inevitable, caused by its part | last statement reversed]
exit=1 fails [finite: a contingent alone, no other contingent, H2_d, Uc, PdT | last statement reversed]
exit=1 fails [T19 (a) towards successive choices, cut at depth 4 | a relation not total]
exit=1 fails [T19 (a) towards successive choices, cut at depth 4 | no index]
exit=1 fails [T19 (a) towards successive choices, cut at depth 4 | cause reversed]
exit=1 fails [M4-2 (b): H3_C, and H3_KC leaves no necessary being | clause a]
exit=1 fails [M4-2 (b): H3_C, and H3_KC leaves no necessary being | without the limits]
exit=1 fails [M4-2 (b): H3_F leaves no necessary being | clause a]
exit=1 fails [M4-2 (b): H3_F leaves no necessary being | without the limits]
exit=1 fails [M4-2 (b): H3_KV leaves no necessary being | clause a]
exit=1 fails [M4-2: (a) and (b) on the models of the notes | line 0]
exit=1 fails [M4-2: (a) and (b) on the models of the notes | line 1]
exit=1 fails [M4-2: (a) and (b) on the models of the notes | line 2]
exit=1 fails [M4-2: (a) and (b) on the models of the notes | line 3]
exit=1 fails [M4-2: (a) and (b) on the models of the notes | line 4]
exit=1 fails [R10: a thing of r is C, or not, for the same facts | no situation added]
exit=1 fails [R10: a thing of r is C, or not, for the same facts | words not emptied]
exit=1 fails [R10: H3_C, non-H3_C, GP_C, GI_C, each way | no necessary being added]
exit=1 fails [R10: H3_C, non-H3_C, GP_C, GI_C, each way | no situation added]
exit=1 fails [R10: a thing of r is K, or not, for the same facts | no situation added]
exit=1 fails [R10: a thing of r is K, or not, for the same facts | words not emptied]
exit=1 fails [R10: H3_K, non-H3_K, GP_K, GI_K, each way | no necessary being added]
exit=1 fails [R10: H3_K, non-H3_K, GP_K, GI_K, each way | no situation added]
exit=1 fails [R10: a thing of r is F, or not, for the same facts | no situation added]
exit=1 fails [R10: a thing of r is F, or not, for the same facts | words not emptied]
exit=1 fails [R10: H3_F, non-H3_F, GP_F, GI_F, each way | no necessary being added]
exit=1 fails [R10: H3_F, non-H3_F, GP_F, GI_F, each way | no situation added]
exit=1 fails [R10: a thing of r is KV, or not, for the same facts | no situation added]
exit=1 fails [R10: a thing of r is KV, or not, for the same facts | words not emptied]
exit=1 fails [R10: H3_KV, non-H3_KV, GP_KV, GI_KV, each way | no necessary being added]
exit=1 fails [R10: H3_KV, non-H3_KV, GP_KV, GI_KV, each way | no situation added]
exit=1 fails [R10: a thing of r is KC, or not, for the same facts | no situation added]
exit=1 fails [R10: a thing of r is KC, or not, for the same facts | words not emptied]
exit=1 fails [R10: H3_KC, non-H3_KC, GP_KC, GI_KC, each way | no necessary being added]
exit=1 fails [R10: H3_KC, non-H3_KC, GP_KC, GI_KC, each way | no situation added]
mutants: 52 ; not killed: 0 ; checks without a mutant: []
```

## M4, contrôle du report (2026-12-24)

Contrôles du vérificateur sur le report des corrections C-1 à C-14 (commits 27bc882 et 2e2a358), lu à ce253a1. Verdicts : [vérificateur, contrôle du report](../modules/m4/tour2/verificateur-recontrole-2.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. `check_m4_report.py` charge `check_m4_rc.py`, extrait tel quel de la section précédente et placé dans le même dossier ; `DEPOT` est le chemin du dépôt. Il lit les notes par `git show` : après les corrections suivantes, les contrôles de textes peuvent échouer sans que rien ne soit faux.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m4_report.py DEPOT` | 0 | 44 contrôles, 0 échec |
| `python3 -I check_m4_report.py DEPOT --all-mutants` | 0 | 237 mutants, tous en 1 |
| `python3 -I check_m4_rc.py` | 0 | relancé : 195 contrôles, 0 échec |
| `python3 -I check_m4_rc_dated.py` | 0 | relancé : 59 contrôles, 0 échec, dont T58 (c), 22656 |

Codes de sortie lus directement, sans pipe. Les mutants des deux scripts du recontrôle n'ont pas été relancés.

Échecs des premiers lancements. Deux fautes du script : le titre « Reste à contrôler » du bilan n'était pas attendu ; la ligne « (h) » était lue dans la table d'un autre résultat. Un mutant survivant, « PdT remplacée par TP » en T57 (h) : ce n'est pas une faute, la route tient aussi avec TP. Il est devenu le contrôle « sister of T57 (h) », et un autre mutant, Ptc à la place de PdT, l'a remplacé.

Pour « self-parts », `count` est le nombre de modèles de l'antécédent, parties de soi permises dans `r` ; la note dit combien en ont une.

### `check_m4_report.py` : textes, T57 (h), faits datés, parties de soi (vérificateur)

```python
"""M4, check of the applied corrections: texts, T57 (h) as written, dated facts, self-parts.

Usage: check_m4_report.py REPO [--check NAME | --mutant CHECK NAME | --all-mutants]
Needs check_m4_rc.py in the same folder; its classes, words and premises are reused.
The demanded texts are read in the recheck (part 8), the applied ones in the notes at HEAD
and at 27bc882; the witnesses of T57 (h) are read in the table of resultats.md.
"""
import concurrent.futures
import importlib.util
import itertools
import pathlib
import re
import subprocess
import sys

HERE = pathlib.Path(__file__).resolve()
REPO = sys.argv[1]
spec = importlib.util.spec_from_file_location("rc", HERE.with_name("check_m4_rc.py"))
rc = importlib.util.module_from_spec(spec)
spec.loader.exec_module(rc)
H, WORDS, plain, implies = rc.H, rc.WORDS, rc.plain, rc.implies
CHECKS, MUTANTS = {}, {}


def add(name, run, mutants):
    CHECKS[name], MUTANTS[name] = run, mutants


def git(rev, path):
    return subprocess.run(["git", "-C", REPO, "show", f"{rev}:{path}"], capture_output=True, text=True, check=True).stdout


def note(name, rev="HEAD"):
    return git(rev, f"modules/m4/{name}.md")


LINK = "[recontrôle](tour2/verificateur-recontrole.md)"
demand = note("tour2/verificateur-recontrole").replace(f"`{LINK}`", LINK)
demand = demand[demand.index("## 8. Corrections"):demand.index("## 9. Scripts")]
ASKED = {m[1]: m[0] for m in re.finditer(r"- \*\*(C-\d+)\.\*\*.*?(?=\n- \*\*C-|\n\nC-1 à)", demand, re.S)}

R, HY, D, B, I = "resultats", "hypotheses", "definitions", "bilan", "index"
NEW = [
    ("C-1", R, ["Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme ; (f), (g), SOUS la clause M4-2 (a) de plus. Niveau : RC, modèle."]),
    ("C-2", R, ["(c) DÉMONTRÉ SOUS HYPOTHÈSES celles qu'elle nomme, SOUS la clause M4-2 (a) ;", "et TP, ou PdT, pour Uniq (T49 (f))"]),
    ("C-3", R, ["Statut : DÉMONTRÉ SOUS HYPOTHÈSES celles que chaque ligne nomme, `G` compris ; SOUS la clause M4-2 (a) de plus là où `G` est remplacé par les prémisses de L7, et pour les équivalences, qui passent par L16 (c). Niveau : RC."]),
    ("C-4", HY, ["s'il y a plusieurs nécessaires (T50 (d))"]),
    ("C-5", HY, ["Aucune contradiction : T52 (a).", "Aucune contradiction (T52 (a))."]),
    ("C-5", D, ["les deux ajouts sont possibles (T52 (a))"]),
    ("C-6", R, ["(h) « `k` est un contingent de `r`, tout des autres contingents de `r`, dont un au moins existe », PdT, Uc et H2_d, les trois dans `r`, donnent `□¬G`. Miroir de (g). Personne ne la prend.",
                "(h) RC. Un autre contingent `c` est partie de `k`, donc `k → c` (PdT). Si `G`, H2_d donne à `c` une cause nécessaire ; par Uc, c'est `k`, qui est contingent. T3d.", "(d) à (h)",
                "| (h) | `{k, c} / ∅`, `c` partie de `k`, `k → c` | L'énoncé sur `k` : 𝔑. PdT : `{g, k, c} / {g}`, `c` partie de `k`, `g → k`, `g → c`. Uc : le même, et `k → c`. H2_d : `{g, k, c} / {g}`, `c` partie de `k`, `g → k → c` |"]),
    ("C-7", R, ["T57 (h) pour T57 (g) ; pour T57 (f), aucun trouvé", "T57 (e), (h) ; T58 (d)"]),
    ("C-7", B, ["l'existence de `k` à l'ancien sens", "Mo, Ptc, PdT ; l'existence de `k` au sens de D36, vers `¬G` s'il est contingent et n'est pas seul ;"]),
    ("C-7", HY, ["Routes vers `G` : T57 (f), (g) ; vers `¬G` : T57 (h).", "; H2_d sous PdT, Uc et `k` contingent avec un autre contingent (T57 (h))"]),
    ("C-8", HY, ["ou sous Mo, PdT et un contingent ; H3_F sous Has ; H3_C, ou H3_KC, sous Nec, Pn_i, Lim_C1 et Lim_C2 ; H3_L et Nht ensemble, sous Préc_f partout et Lim_C1 (C, KC), Lim_F1 (F), les deux (KV) ; H3_C, ou H3_KC, et Cnst ensemble, sous Lim_C1 et Lim_C2"]),
    ("C-9", HY, ["Mo, PdT, TP et deux choses ; Perm, PI_d, Us et HT0 (T58 (d))."]),
    ("C-10", HY, ["**Date des limites.** Sous M4-10 (b), les limites sont des hypothèses, et aucune n'était inscrite au commit a737f43. Les six lignes qui en nomment une (Prov ; H3_C, H3_F, H3_KV, H3_KC ; H3_C, H3_KC ; H3_C exercée partout ; `¬`Kdep, `¬`Cdep, `¬`Fdep ; le tout de *tous* les contingents) ne remplissent la clause 1 de (r) que si ces limites appartiennent au sens des mots (M4-10 (a)). Sous (b), leur route est démontrée et leur camp se dit « à part ».",
                  "**Si les limites sont admises, H3_L n'est donc pas neutre, sauf K.**",
                  "**Non inscrits avec leur refus au commit 693514f** : Cdep, Fdep et leurs négations ; H3_KC ; H3_C exercée partout ; « deux choses dans `r` » ; l'existence du tout de *tous* les contingents. Les routes qui les emploient sont démontrées ; à cette date, leur camp se dit « à part »."]),
    ("C-11", R, ["et `{Choisit(g, c)}`, sous Lim_C1, `{Vise(g, c, c)}`, sous Lim_F1, sont des bases de `E(g)` : qui choisit ou vise a une raison d'exister. Donc H3_C ou H3_KC avec Lim_C1, H3_F avec Lim_F1, H3_KV avec les deux, donneraient `□¬G` sans autre prémisse. H3_K ne le donnerait pas : un être nécessaire pourrait ne connaître que lui-même ; sous Lim_K1, il ne pourrait connaître autre chose."]),
    ("C-12", HY, [f"Le rôle de chaque limite est contrôlé, par retrait ({LINK}, partie 4).", "T51 (f), MÉC ; choix, à la main", "T53 (e), MÉC ; choix, à la main", "T58 (c), MÉC"]),
    ("C-13", R, [f"recontrôlé par le vérificateur le même jour ({LINK})"]),
    ("C-13", I, [f"et recontrôlées ({LINK}).**"]),
    ("C-13", B, [f"Recontrôle du vérificateur fait ({LINK}). **Le module n'est pas clos.**"]),
    ("C-14", B, [f"- Au-delà des classes finies du {LINK}, tout repose sur les preuves écrites.", "- Les choix successifs, et la validité des modèles infinis pour tout `n`, ne sont contrôlés qu'à la main."]),
    ("C-14", R, [f"refaits par le vérificateur ({LINK})", "(b_ens) à l'infini ; les choix successifs ; les suites infinies au-delà de leurs troncatures"]),
]
OLD = [(R, "un être nécessaire dépend"), (R, "et TP pour Uniq"), (HY, "s'il y a plusieurs nécessaires (T50 (b))"), (HY, "T52 (c)"), (D, "T52 (c)"),
       (R, "(d) à (g) DÉMONTRÉ"), (R, "pour T57 (f), (g), aucun trouvé"), (HY, "T58 (d) n'est pas classée"), (HY, "** H3_L n'est donc"),
       (HY, "**H3_L n'est donc pas neutre"), (R, "le recontrôle du vérificateur reste à faire"), (I, "reste à faire"), (B, "le module n'est pas clos.**"),
       (R, "que le vérificateur a à refaire"), (B, "T57 (f), (g)")][1:]
REMARKS = re.compile(r"à contrôler", re.I)


def texts(alter=None):
    """Each demanded text is in the recheck, and in the note at 27bc882; at HEAD too, but for C-13 replaced by 2e2a358."""
    count, bad, seen = 0, [], []
    for number, name, wanted in NEW:
        for text in wanted:
            count += 1
            seen.append(number)
            applied = text.replace("(", "[", 1) if alter == count - 1 and "(" in text else text + "x" if alter == count - 1 else text
            if text.strip(" ;.") not in ASKED[number]:
                bad.append(f"{number} not in the demand: {text[:50]}")
            if applied not in note(name, "27bc882"):
                bad.append(f"{number} not applied: {text[:50]}")
            if number != "C-13" and applied not in note(name):
                bad.append(f"{number} not at HEAD: {text[:50]}")
    if set(seen) != {f"C-{n}" for n in range(1, 15)} or set(seen) != set(ASKED):
        bad.append(f"numbers {sorted(set(ASKED) ^ set(seen))}")
    return count, len(bad), " || ".join(bad)


def removed(extra=()):
    bad = [f"{n}: {t}" for n, t in OLD + list(extra) if t in note(n)]
    return len(OLD), len(bad), " || ".join(bad)


def mentions(limit=2):
    """The only "à contrôler" left at HEAD: two titles."""
    left = [(n, line.strip()[:80]) for n in (R, HY, D, B, I) for line in note(n).splitlines() if REMARKS.search(line)]
    wrong = [x for x in left if x[1] not in ("## Pas fragiles, à contrôler d'abord", "## Reste à contrôler")]
    return 5, len(wrong) if limit else len(left), " || ".join(map(str, wrong if limit else left))


add("texts demanded by C-1 to C-14, word for word", texts, {f"text {i} altered": (lambda i=i: texts(i)) for i in range(sum(len(w) for *_, w in NEW))})
add("texts to be removed are gone", removed, {"a text still there": lambda: removed([(R, "T57 (h) pour T57 (g)")])})
add("no other mention to be checked", mentions, {"the titles counted": lambda: mentions(0)})

others = lambda m, k: m.cont(0) - {k}
exact = lambda m: [k for k in m.doms[0] if others(m, k) and rc.parts(m, k) == others(m, k)]
atleast = lambda m: [k for k in m.doms[0] if others(m, k) and rc.parts(m, k) >= others(m, k)]
loose = lambda m: [k for k in m.doms[0] if rc.parts(m, k) == others(m, k)]
plain("k: contingent, whole of the other contingents, one at least", lambda m: any(k in m.cont(0) for k in exact(m)), "P")
plain("k: the same, other parts allowed", lambda m: any(k in m.cont(0) for k in atleast(m)), "P")
plain("k: whole of the others, one at least, contingent or not", lambda m: bool(exact(m)), "P")
plain("k: contingent, whole of the others, even with none", lambda m: any(k in m.cont(0) for k in loose(m)), "P")
plain("a self-part in r", lambda m: any(a == b for a, b in m.words["P"][0]), "P")
plain("Lim_P2 in r", lambda m: not any(a == b for a, b in m.words["P"][0]), "P")
KH = "k: contingent, whole of the other contingents, one at least"
BASE = ["PdT in r", "Uc in r", "H2_d in r"]


def route(name, classes, premises, conclusion, changes=()):
    add(name, lambda: implies(classes, premises, conclusion),
        {**{f"without {p}": (lambda p=p: implies(classes, [q for q in premises if q != p], conclusion, True)) for p in premises},
         **{f"{a} -> {b}": (lambda a=a, b=b: implies(classes, [b if q == a else q for q in premises], conclusion, True)) for a, b in changes}})


route("T57 (h), as written", "A", [KH] + BASE, "not G",
      [(KH, "k: whole of the others, one at least, contingent or not"), (KH, "k: contingent, whole of the others, even with none"), ("H2_d in r", "H2_s in r"), ("PdT in r", "Ptc in r")])
route("T57 (h), other parts allowed", "A", ["k: the same, other parts allowed"] + BASE, "not G")
add("T57 (h), table C: not G gives H2_d, not the others", lambda: implies("A", ["not G"], "H2_d in r"),
    {f"{p} instead": (lambda p=p: implies("A", ["not G"], p, True)) for p in [KH, "PdT in r", "Uc in r"]})


SISTER = [KH, "TP in r", "Uc in r", "H2_d in r"]
route("sister of T57 (h), TP for PdT", "A", SISTER, "not G",
      [(KH, "k: whole of the others, one at least, contingent or not"), (KH, "k: contingent, whole of the others, even with none"), ("H2_d in r", "H2_s in r"), ("TP in r", "Ptc in r")])


def minimal(keep=(0, 1, 2)):
    """Four objects: PdT is weakest when the only parts are those the statement asks for, so one extension settles all."""
    count, bad, example = 0, 0, ""
    for m in rc.models("D"):
        if not m.G:
            continue
        for k in m.cont(0):
            rest = others(m, k)
            if not rest:
                continue
            e = m.having({"P": (frozenset((c, k) for c in rest), frozenset())})
            count += 1
            if all(H[BASE[i]](e) for i in keep):
                bad, example = bad + 1, example or e.show()
    return count, bad, example


add("T57 (h), four objects, no model with G", minimal, {f"without {BASE[i]}": (lambda i=i: minimal([j for j in range(3) if j != i])) for i in range(3)})


def parse(text, base=None):
    """Reads a model written in the notes: `{..} / {..}`, `a` partie de `b`, `a → b → c`."""
    out = base or {"doms": None, "cause": set(), "P": set()}
    out = {"doms": out["doms"], "cause": set(out["cause"]), "P": set(out["P"])}
    for part in re.finditer(r"`(\w)` partie de `(\w)`", text):
        out["P"].add(part.groups())
    for token in re.findall(r"`([^`]*)`", text):
        if "/" in token:
            out["doms"] = [set(re.findall(r"\w", d)) for d in token.split("/")]
        elif "→" in token:
            chain = [t.strip() for t in token.split("→")]
            out["cause"] |= set(zip(chain, chain[1:]))
    return out


def model(p):
    names = sorted(set.union(*p["doms"]))
    num = {a: i for i, a in enumerate(names)}
    code = lambda pairs: frozenset((num[a], num[b]) for a, b in pairs)
    return rc.Model(len(names), [frozenset(num[a] for a in d) for d in p["doms"]], [code(p["cause"]), frozenset()],
                    {"P": (code(p["P"]), frozenset())})


def row_h():
    text = note(R)
    row = next(l for l in text[text.index("## T57"):text.index("## T58")].splitlines() if l.startswith("| (h) |"))
    _, _, common, cells, _ = [c.strip() for c in row.split("|")]
    n_model = parse("`{g, c} / {g}`, `g → c`")
    say = re.fullmatch(r"L'énoncé sur `k` : 𝔑\. PdT : (.*)\. Uc : le même, et (.*)\. H2_d : (.*)", cells)
    pdt = parse(say[1])
    return [("common", parse(common)), (KH, n_model), ("PdT in r", pdt), ("Uc in r", parse(say[2], pdt)), ("H2_d in r", parse(say[3]))]


BOUNDS = [("k alone", "`{g, k} / {g}`, `g → k`", "k: contingent, whole of the others, even with none"),
          ("k inevitable", "`{k, c} / {k}`, `c` partie de `k`, `k → c`", "k: whole of the others, one at least, contingent or not")]
LIMP = ["Lim_P1", "Lim_P2", "Lim_P3"]


def judge(lines, flip):
    bad = []
    for i, (name, p, wanted) in enumerate(lines):
        m = model(p)
        if not all(p_ in m.doms[0] and q_ in m.doms[0] for p_, q_ in m.causes[0]):
            bad.append(f"{name}: outside the domain")
        for j, (q, v) in enumerate(wanted):
            if H[q](m) != (v if flip != (i, j) else not v):
                bad.append(f"{name}: {q}")
    return len(lines), len(bad), " || ".join(bad)


def witnesses(flip=None):
    lines = [(name, p, [(q, q != name) for q in [KH] + BASE] + [("G", name != "common")] + [(l, True) for l in LIMP]) for name, p in row_h()]
    lines += [(name, parse(text), [(weak, True), (KH, False)] + [(q, True) for q in BASE] + [("G", True)] + [(l, True) for l in LIMP])
              for name, text, weak in BOUNDS]
    return judge(lines, flip)


add("T57 (h), common model, four witnesses, two bounds, read in the table", witnesses,
    {f"line {i}, value {j}": (lambda i=i, j=j: witnesses((i, j))) for i in range(7) for j in range(8 if i < 5 else 9)})

PART = "`c` partie de `k`"
SISTERS = [("common", f"`{{k, c}} / {{}}`, {PART}, `c → k`"), (KH, "`{g, c} / {g}`, `g → c`"), ("TP in r", f"`{{g, k, c}} / {{g}}`, {PART}, `g → k`, `g → c`"),
           ("Uc in r", f"`{{g, k, c}} / {{g}}`, {PART}, `g → k`, `g → c`, `c → k`"), ("H2_d in r", f"`{{g, k, c}} / {{g}}`, {PART}, `g → c → k`")]
SISTER_BOUNDS = [BOUNDS[0], ("k inevitable", f"`{{g, k, c}} / {{g, k}}`, {PART}, `g → c → k`", BOUNDS[1][2])]


def sister(flip=None):
    lines = [(n, parse(t), [(q, q != n) for q in SISTER] + [("G", n != "common")] + [(l, True) for l in LIMP]) for n, t in SISTERS]
    lines += [(n, parse(t), [(weak, True), (KH, False)] + [(q, True) for q in SISTER[1:]] + [("G", True)] + [(l, True) for l in LIMP]) for n, t, weak in SISTER_BOUNDS]
    return judge(lines, flip)


add("sister of T57 (h), common model, four witnesses, two bounds", sister,
    {f"line {i}, value {j}": (lambda i=i, j=j: sister((i, j))) for i in range(7) for j in range(8 if i < 5 else 9)})

for v in ["Uniq", "Uniq_max", "Idn", "Mn", "Reg", "Cnst", "ChV", "ChT", "H3_Q", "non-H3_Q"]:
    c = "E" if WORDS[v] == "C" else "A" if WORDS[v] == "P" else "E A"
    add(f"a737f43: not {v} gives G, and has a model", lambda v=v, c=c: implies(c, [f"not {v}"], "G"),
        {"premise removed": lambda c=c: implies(c, ["E1"], "G", True), "premise affirmed": lambda v=v, c=c: implies(c, [v], "G", True)})
for name, c, prem, goal in [
        ("Cnst_i to G", "A B", ["E1", "Cnst_i", "Pr_c", "Pc", "(b)"], "G"), ("Cnst_i to not G", "A B", ["Cnst_i", "H2_s in r", "contingent"], "not G"),
        ("not Cnst_i to G", "A B", ["not Cnst_i", "Pn_i", "Pc", "(b_L4)"], "G"), ("Cnst to not G", "A B", ["Cnst", "H2_d in r", "contingent"], "not G"),
        ("Sep to not G", "A", ["Sep", "H2_us in r"], "not G")]:
    route(f"a737f43: {name}", c, prem, goal)
for q in ("Pr_c", "(b)"):
    MUTANTS["a737f43: Cnst_i to G"][f"{q} in r only"] = lambda q=q: implies("A B", ["E1", "Cnst_i", "Pc"] + [p if p != q else f"{q} in r" for p in ("Pr_c", "(b)")], "G", True)

PARTS = {
    "T49 (d)": (["Mo", "PdT in r"], "Uniq"), "T49 (f), TP": (["Reg", "TP in r"], "Uniq"), "T49 (f), PdT": (["Reg", "PdT in r"], "Uniq"),
    "T49 (g)": (["Reg_i", "PdT in r"], "Uniq"), "T50 (d)": (["Reg"], "Uniq_max"),
    "T57 (b)": (["Pc"], "causes of the world-thing are parts"), "T57 (d)": (["Mo", "Ptc in r", "Pr_c in r", "Pc", "Pn_i"], "world-thing nec."),
    "T57 (e), PdT, Mct": (["Mo", "PdT in r", "Mct"], "not G"), "T57 (e), H2_s, Ptc, Mct": (["Mo", "H2_s in r", "Ptc in r", "Mct"], "not G"),
    "T57 (e), Cnst, TP, Mct": (["Mo", "Cnst", "TP in r", "Mct"], "not G"), "T57 (e), Cnst, PdT": (["Mo", "Cnst", "PdT in r", "contingent"], "not G"),
    "T57 (e), PdT, TP": (["Mo", "PdT in r", "TP in r", "two things in r"], "not G"),
    "T57 (g)": (["k of the others", "Ptc in r", "Pr_c in r", "Pn_i", "Pc", "(b_L4)"], "G"), "T57 (h)": ([KH] + BASE, "not G"),
    "T50 (c)": (["a nec. part of a nec."], "Plur"), "T57 (a)": (["Lim_P3"], "one world-thing at most"),
    "T57 (f)": (["k of all contingents", "Pn_i", "Pc", "(b_L4)"], "G")}
NEEDS = {"T50 (c)", "T57 (a)", "T57 (f)"}


def selfparts(name, spoil=False):
    """Three classes: the route holds with self-parts (seen in count), no model has one, or Lim_P2 is needed."""
    prem, goal = PARTS[name]
    whole = implies("A", prem, goal)
    seen = implies("A", prem + ["a self-part in r"], goal)
    kind = "needs Lim_P2" if whole[1] else "holds, models with a self-part" if seen[0] else "holds, premises exclude self-parts"
    wanted = "needs Lim_P2" if name in NEEDS else "holds, premises exclude self-parts" if {"PdT in r", "TP in r"} & set(prem) else "holds, models with a self-part"
    limited = implies("A", prem + ["Lim_P2 in r"], goal)
    ok = kind == wanted and not limited[1] and limited[0] and seen[1] == whole[1]
    if spoil:
        ok = kind != wanted
    return whole[0], 0 if ok else 1, f"{kind} ; antecedents {whole[0]}, with a self-part {seen[0]}, counter-models {whole[1]}, all with a self-part"


for n in PARTS:
    add(f"self-parts: {n}", lambda n=n: selfparts(n), {"other kind asked": lambda n=n: selfparts(n, True)})
add("self-parts: T50 (b), no composite is necessary under TP", lambda: (sum(1 for _ in rc.models("A")),) + implies("A", ["TP in r", "a composite is nec."], "impossible")[1:],
    {"without TP": lambda: implies("A", ["a composite is nec."], "impossible", True)})


def written(spoil=False):
    """The models written in the notes where a thing is a part of itself."""
    found = [(l.split(".")[0][:12], m[0]) for l in note(R).splitlines() for m in re.finditer(r"`(\w)` partie de `\1`|soi compris", l)]
    return 1, abs(len(found) - (2 if spoil else 3)), str(found)


add("self-parts: models written with one", written, {"two expected": lambda: written(True)})


def report(name, result):
    count, bad, example = result
    ok = count > 0 and bad == 0
    print(f"{'ok  ' if ok else 'FAIL'} {name} | count {count} | failures {bad}" + (f" | {example}" if example else ""))
    return ok


def call(args):
    return subprocess.run([sys.executable, "-I", str(HERE), REPO, *args], capture_output=True, text=True)


def main(argv):
    if argv[:1] == ["--check"]:
        return 0 if report(argv[1], CHECKS[argv[1]]()) else 1
    if argv[:1] == ["--mutant"]:
        return 0 if report(f"{argv[1]} | {argv[2]}", MUTANTS[argv[1]][argv[2]]()) else 1
    mutants = argv[:1] == ["--all-mutants"]
    jobs = [("--mutant", c, n) for c in MUTANTS for n in MUTANTS[c]] if mutants else [("--check", c) for c in CHECKS]
    wrong = 0
    with concurrent.futures.ThreadPoolExecutor(10) as pool:
        for job, done in zip(jobs, pool.map(call, jobs)):
            if mutants:
                killed = done.returncode == 1 and done.stdout.startswith("FAIL") and "count 0 " not in done.stdout
                wrong += not killed
                print(f"exit={done.returncode} {'fails' if killed else 'WRONG'} [{job[1]} | {job[2]}]")
            else:
                wrong += done.returncode != 0
                print(done.stdout.strip() or f"FAIL {job[1]} | crash | {done.stderr.strip()[-600:]}")
    print(f"{'mutants' if mutants else 'checks'}: {len(jobs)} ; {'not killed' if mutants else 'checks failed'}: {wrong} ; "
          f"checks without a mutant: {[c for c in CHECKS if not MUTANTS.get(c)]}")
    return 1 if wrong else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[2:]))
```

Sortie :

```text
ok   texts demanded by C-1 to C-14, word for word | count 35 | failures 0
ok   texts to be removed are gone | count 14 | failures 0
ok   no other mention to be checked | count 5 | failures 0
ok   T57 (h), as written | count 537 | failures 0
ok   T57 (h), other parts allowed | count 633 | failures 0
ok   T57 (h), table C: not G gives H2_d, not the others | count 13824 | failures 0
ok   sister of T57 (h), TP for PdT | count 618 | failures 0
ok   T57 (h), four objects, no model with G | count 12288 | failures 0
ok   T57 (h), common model, four witnesses, two bounds, read in the table | count 7 | failures 0
ok   sister of T57 (h), common model, four witnesses, two bounds | count 7 | failures 0
ok   a737f43: not Uniq gives G, and has a model | count 74 | failures 0
ok   a737f43: not Uniq_max gives G, and has a model | count 7436 | failures 0
ok   a737f43: not Idn gives G, and has a model | count 2954 | failures 0
ok   a737f43: not Mn gives G, and has a model | count 1770 | failures 0
ok   a737f43: not Reg gives G, and has a model | count 7572 | failures 0
ok   a737f43: not Cnst gives G, and has a model | count 1358 | failures 0
ok   a737f43: not ChV gives G, and has a model | count 1024 | failures 0
ok   a737f43: not ChT gives G, and has a model | count 1408 | failures 0
ok   a737f43: not H3_Q gives G, and has a model | count 29772 | failures 0
ok   a737f43: not non-H3_Q gives G, and has a model | count 87534 | failures 0
ok   a737f43: Cnst_i to G | count 42 | failures 0
ok   a737f43: Cnst_i to not G | count 1793 | failures 0
ok   a737f43: not Cnst_i to G | count 180 | failures 0
ok   a737f43: Cnst to not G | count 6244 | failures 0
ok   a737f43: Sep to not G | count 145 | failures 0
ok   self-parts: T49 (d) | count 36125 | failures 0 | holds, premises exclude self-parts ; antecedents 36125, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T49 (f), TP | count 106102 | failures 0 | holds, premises exclude self-parts ; antecedents 106102, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T49 (f), PdT | count 106102 | failures 0 | holds, premises exclude self-parts ; antecedents 106102, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T49 (g) | count 54090 | failures 0 | holds, premises exclude self-parts ; antecedents 54090, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T50 (d) | count 4187553 | failures 0 | holds, models with a self-part ; antecedents 4187553, with a self-part 3650882, counter-models 0, all with a self-part
ok   self-parts: T57 (b) | count 2637360 | failures 0 | holds, models with a self-part ; antecedents 2637360, with a self-part 2305520, counter-models 0, all with a self-part
ok   self-parts: T57 (d) | count 4154 | failures 0 | holds, models with a self-part ; antecedents 4154, with a self-part 3541, counter-models 0, all with a self-part
ok   self-parts: T57 (e), PdT, Mct | count 6481 | failures 0 | holds, premises exclude self-parts ; antecedents 6481, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T57 (e), H2_s, Ptc, Mct | count 39152 | failures 0 | holds, models with a self-part ; antecedents 39152, with a self-part 33433, counter-models 0, all with a self-part
ok   self-parts: T57 (e), Cnst, TP, Mct | count 6181 | failures 0 | holds, premises exclude self-parts ; antecedents 6181, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T57 (e), Cnst, PdT | count 15934 | failures 0 | holds, premises exclude self-parts ; antecedents 15934, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T57 (e), PdT, TP | count 13625 | failures 0 | holds, premises exclude self-parts ; antecedents 13625, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T57 (g) | count 1845 | failures 0 | holds, models with a self-part ; antecedents 1845, with a self-part 1416, counter-models 0, all with a self-part
ok   self-parts: T57 (h) | count 537 | failures 0 | holds, premises exclude self-parts ; antecedents 537, with a self-part 0, counter-models 0, all with a self-part
ok   self-parts: T50 (c) | count 309979 | failures 0 | needs Lim_P2 ; antecedents 309979, with a self-part 307135, counter-models 281883, all with a self-part
ok   self-parts: T57 (a) | count 1449125 | failures 0 | needs Lim_P2 ; antecedents 1449125, with a self-part 1277500, counter-models 62000, all with a self-part
ok   self-parts: T57 (f) | count 25453 | failures 0 | needs Lim_P2 ; antecedents 25453, with a self-part 23605, counter-models 11005, all with a self-part
ok   self-parts: T50 (b), no composite is necessary under TP | count 15625 | failures 0
ok   self-parts: models written with one | count 1 | failures 0 | [('Statut : (a)', '`a` partie de `a`'), ('Statut : (a)', 'soi compris'), ('| (f) | `{k,', '`a` partie de `a`')]
checks: 44 ; checks failed: 0 ; checks without a mutant: []
```

Mutants :

```text
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 0 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 1 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 2 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 3 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 4 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 5 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 6 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 7 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 8 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 9 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 10 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 11 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 12 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 13 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 14 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 15 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 16 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 17 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 18 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 19 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 20 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 21 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 22 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 23 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 24 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 25 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 26 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 27 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 28 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 29 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 30 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 31 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 32 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 33 altered]
exit=1 fails [texts demanded by C-1 to C-14, word for word | text 34 altered]
exit=1 fails [texts to be removed are gone | a text still there]
exit=1 fails [no other mention to be checked | the titles counted]
exit=1 fails [T57 (h), as written | without k: contingent, whole of the other contingents, one at least]
exit=1 fails [T57 (h), as written | without PdT in r]
exit=1 fails [T57 (h), as written | without Uc in r]
exit=1 fails [T57 (h), as written | without H2_d in r]
exit=1 fails [T57 (h), as written | k: contingent, whole of the other contingents, one at least -> k: whole of the others, one at least, contingent or not]
exit=1 fails [T57 (h), as written | k: contingent, whole of the other contingents, one at least -> k: contingent, whole of the others, even with none]
exit=1 fails [T57 (h), as written | H2_d in r -> H2_s in r]
exit=1 fails [T57 (h), as written | PdT in r -> Ptc in r]
exit=1 fails [T57 (h), other parts allowed | without k: the same, other parts allowed]
exit=1 fails [T57 (h), other parts allowed | without PdT in r]
exit=1 fails [T57 (h), other parts allowed | without Uc in r]
exit=1 fails [T57 (h), other parts allowed | without H2_d in r]
exit=1 fails [T57 (h), table C: not G gives H2_d, not the others | k: contingent, whole of the other contingents, one at least instead]
exit=1 fails [T57 (h), table C: not G gives H2_d, not the others | PdT in r instead]
exit=1 fails [T57 (h), table C: not G gives H2_d, not the others | Uc in r instead]
exit=1 fails [sister of T57 (h), TP for PdT | without k: contingent, whole of the other contingents, one at least]
exit=1 fails [sister of T57 (h), TP for PdT | without TP in r]
exit=1 fails [sister of T57 (h), TP for PdT | without Uc in r]
exit=1 fails [sister of T57 (h), TP for PdT | without H2_d in r]
exit=1 fails [sister of T57 (h), TP for PdT | k: contingent, whole of the other contingents, one at least -> k: whole of the others, one at least, contingent or not]
exit=1 fails [sister of T57 (h), TP for PdT | k: contingent, whole of the other contingents, one at least -> k: contingent, whole of the others, even with none]
exit=1 fails [sister of T57 (h), TP for PdT | H2_d in r -> H2_s in r]
exit=1 fails [sister of T57 (h), TP for PdT | TP in r -> Ptc in r]
exit=1 fails [T57 (h), four objects, no model with G | without PdT in r]
exit=1 fails [T57 (h), four objects, no model with G | without Uc in r]
exit=1 fails [T57 (h), four objects, no model with G | without H2_d in r]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 0, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 1, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 2, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 3, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 4, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 5, value 8]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 0]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 1]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 2]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 3]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 4]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 5]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 6]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 7]
exit=1 fails [T57 (h), common model, four witnesses, two bounds, read in the table | line 6, value 8]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 0, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 1, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 2, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 3, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 4, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 5, value 8]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 0]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 1]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 2]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 3]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 4]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 5]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 6]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 7]
exit=1 fails [sister of T57 (h), common model, four witnesses, two bounds | line 6, value 8]
exit=1 fails [a737f43: not Uniq gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Uniq gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not Uniq_max gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Uniq_max gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not Idn gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Idn gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not Mn gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Mn gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not Reg gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Reg gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not Cnst gives G, and has a model | premise removed]
exit=1 fails [a737f43: not Cnst gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not ChV gives G, and has a model | premise removed]
exit=1 fails [a737f43: not ChV gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not ChT gives G, and has a model | premise removed]
exit=1 fails [a737f43: not ChT gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not H3_Q gives G, and has a model | premise removed]
exit=1 fails [a737f43: not H3_Q gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: not non-H3_Q gives G, and has a model | premise removed]
exit=1 fails [a737f43: not non-H3_Q gives G, and has a model | premise affirmed]
exit=1 fails [a737f43: Cnst_i to G | without E1]
exit=1 fails [a737f43: Cnst_i to G | without Cnst_i]
exit=1 fails [a737f43: Cnst_i to G | without Pr_c]
exit=1 fails [a737f43: Cnst_i to G | without Pc]
exit=1 fails [a737f43: Cnst_i to G | without (b)]
exit=1 fails [a737f43: Cnst_i to G | Pr_c in r only]
exit=1 fails [a737f43: Cnst_i to G | (b) in r only]
exit=1 fails [a737f43: Cnst_i to not G | without Cnst_i]
exit=1 fails [a737f43: Cnst_i to not G | without H2_s in r]
exit=1 fails [a737f43: Cnst_i to not G | without contingent]
exit=1 fails [a737f43: not Cnst_i to G | without not Cnst_i]
exit=1 fails [a737f43: not Cnst_i to G | without Pn_i]
exit=1 fails [a737f43: not Cnst_i to G | without Pc]
exit=1 fails [a737f43: not Cnst_i to G | without (b_L4)]
exit=1 fails [a737f43: Cnst to not G | without Cnst]
exit=1 fails [a737f43: Cnst to not G | without H2_d in r]
exit=1 fails [a737f43: Cnst to not G | without contingent]
exit=1 fails [a737f43: Sep to not G | without Sep]
exit=1 fails [a737f43: Sep to not G | without H2_us in r]
exit=1 fails [self-parts: T49 (d) | other kind asked]
exit=1 fails [self-parts: T49 (f), TP | other kind asked]
exit=1 fails [self-parts: T49 (f), PdT | other kind asked]
exit=1 fails [self-parts: T49 (g) | other kind asked]
exit=1 fails [self-parts: T50 (d) | other kind asked]
exit=1 fails [self-parts: T57 (b) | other kind asked]
exit=1 fails [self-parts: T57 (d) | other kind asked]
exit=1 fails [self-parts: T57 (e), PdT, Mct | other kind asked]
exit=1 fails [self-parts: T57 (e), H2_s, Ptc, Mct | other kind asked]
exit=1 fails [self-parts: T57 (e), Cnst, TP, Mct | other kind asked]
exit=1 fails [self-parts: T57 (e), Cnst, PdT | other kind asked]
exit=1 fails [self-parts: T57 (e), PdT, TP | other kind asked]
exit=1 fails [self-parts: T57 (g) | other kind asked]
exit=1 fails [self-parts: T57 (h) | other kind asked]
exit=1 fails [self-parts: T50 (c) | other kind asked]
exit=1 fails [self-parts: T57 (a) | other kind asked]
exit=1 fails [self-parts: T57 (f) | other kind asked]
exit=1 fails [self-parts: T50 (b), no composite is necessary under TP | without TP]
exit=1 fails [self-parts: models written with one | two expected]
mutants: 237 ; not killed: 0 ; checks without a mutant: []
```

## M4, moitiés des limites (2026-12-24)

Contrôles du vérificateur sur les moitiés de Lim_K1, Lim_C1 et Lim_F1 (commit 9a03ad5) et sur l'inscription de M4 au registre (714fe50). Verdicts : [vérificateur, contrôle des moitiés](../modules/m4/tour2/verificateur-recontrole-3.md). Python 3.14.5, `python3 -I`, bibliothèque standard seule. Les scripts chargent `check_m4_rc.py` et `check_m4_rc_dated.py`, extraits tels quels de la section « M4, recontrôle après corrections » et placés dans le même dossier ; `DEPOT` est le chemin du dépôt.

| Commande | Code | Résultat |
|---|---|---|
| `python3 -I check_m4_halves.py` | 0 | 77 contrôles, 0 échec |
| `python3 -I check_m4_halves.py --all-mutants` | 0 | 314 mutants, tous tués |
| `python3 -I check_m4_halves_dated.py` | 0 | 14 contrôles, 0 échec |
| `python3 -I check_m4_halves_dated.py --all-mutants` | 0 | 68 mutants, tous tués |
| `python3 -I check_m4_halves_camps.py` | 0 | 104 routes minimales ; exploration, non preuve |
| `python3 -I check_m4_halves_text.py DEPOT` | 0 | 10 contrôles, 0 échec ; chaque correction manque au commit d'avant |

Codes de sortie lus directement, sans pipe. Un mutant ôte une prémisse, ou met la moitié « existe » à la place de « est cause » ; il est tué s'il fait paraître un contre-modèle.

Échecs des premiers lancements : cinq mutants survivants sur 253.

- « Lim_K1o à la place de Lim_K1e », vers `G` : ce n'est pas une faute, la route tient aussi. Elle est devenue les contrôles « new route: Lim_K1o ».
- T55 (h) et T56 sans Pn_i : la classe nommée n'existait pas, faute du script. T55 (h) sans (c′_tot), et la route de Lim_K1o sans (b) : classe à deux choses trop petite. Les quatre sont tués à trois choses.

Ajoutés ensuite : les contrôles « E1 held », où E1 reste vraie dans chaque retrait, parce qu'elle est du fond au sens (r) ; et « L7: E1 makes not Kdep and Lim_K1o superfluous ».

Lecture. `J` : les couples « `x` connaît `y` » ; `K` : ceux qui connaissent ; `A` : choisir ce qu'on connaît ; `dep_C` : Cdep ; `u` : un objet hors de tout domaine. `count` : les modèles où l'antécédent est vrai ; pour « does not give » et « escapes », `failures 0` veut dire qu'un contre-modèle, imprimé, a été trouvé. T56 a peu de modèles (54) : il y faut trois choses.

### `check_m4_halves.py` : routes non datées, retraits, camps, témoins écrits (vérificateur)

```python
"""M4, halves of the split limits: undated routes, proof by removal, camps, written witnesses.

Halves: Lim_K1e, Lim_C1e, Lim_F1e, who knows, chooses, aims exists there; Lim_K1o, what is
known exists there; Lim_C1c, who chooses y is a direct cause of y there; Lim_F1c, who aims in
producing y is a cause of y there, directly or not. Needs check_m4_rc.py in the same folder;
its classes, statements and runner are reused. Extensions are free, absent things included:
each half is a premise. J, pairs (x, y): x knows y.
minimal_routes, used by check_m4_halves_camps.py: every minimal set, of a given size at most,
that holds the half and gives G, or not G, in class E, kept if it also holds in class B.

Usage: check_m4_halves.py [--check NAME | --mutant CHECK NAME | --all-mutants]
"""
import importlib.util
import itertools
import pathlib
import sys

HERE = pathlib.Path(__file__).resolve()
spec = importlib.util.spec_from_file_location("rc", HERE.with_name("check_m4_rc.py"))
rc = importlib.util.module_from_spec(spec)
spec.loader.exec_module(rc)
rc.CHECKS, rc.MUTANTS, rc.SHARED, rc.__file__ = {}, {}, {}, str(HERE)
H, WORDS, plain, implies, whole_options = rc.H, rc.WORDS, rc.plain, rc.implies, rc.options


def options(m, w, s, limits):
    if w not in "JKCAF":
        if w == "P":
            free = itertools.product(range(m.n), repeat=2)
            return rc.subsets(p for p in free if "Lim_P1" not in limits or set(p) <= m.doms[s])
        return whole_options(m, w, s, limits)
    d = m.doms[s]
    if w == "K":
        return rc.subsets(d if "Lim_K1e" in limits else range(m.n))
    pairs = list(itertools.product(range(m.n), repeat=2))
    who = {"J": "Lim_K1e", "C": "Lim_C1e", "A": "Lim_C1e", "F": "Lim_F1e"}[w]
    if who in limits:
        pairs = [p for p in pairs if p[0] in d]
    if w == "J" and "Lim_K1o" in limits:
        pairs = [p for p in pairs if p[1] in d]
    if w in "CA" and "Lim_C1c" in limits:
        pairs = [p for p in pairs if p in m.causes[s]]
    if w in "CA" and "Lim_C2" in limits:
        pairs = [p for p in pairs if any(p[0] in m.doms[t] and p not in m.causes[t] for t in m.k)]
    if w == "F" and "Lim_F1c" in limits:
        pairs = [p for p in pairs if p in m.reach[s]]
    return rc.subsets(pairs)


rc.options = options


def on_pairs(words, f):
    return lambda m: all(f(m, s, p) for w in words if w in m.words for s in m.k for p in m.words[w][s])


plain("Lim_K1e", lambda m: on_pairs("J", lambda m, s, p: p[0] in m.doms[s])(m)
      and all(e <= m.doms[s] for s, e in enumerate(m.words.get("K", ()))))
plain("Lim_K1o", on_pairs("J", lambda m, s, p: p[1] in m.doms[s]))
plain("Lim_C1e", on_pairs("CA", lambda m, s, p: p[0] in m.doms[s]))
plain("Lim_C1c", on_pairs("CA", lambda m, s, p: p in m.causes[s]))
plain("Lim_F1e", on_pairs("F", lambda m, s, p: p[0] in m.doms[s]))
plain("Lim_F1c", on_pairs("F", lambda m, s, p: p in m.reach[s]))
plain("Lim_P1", on_pairs("P", lambda m, s, p: set(p) <= m.doms[s]))
HALVES = ["Lim_K1e", "Lim_K1o", "Lim_C1e", "Lim_C1c", "Lim_F1e", "Lim_F1c"]
rc.LATE |= {*HALVES, "Lim_P1"}

knows = lambda m, s: {p[0] for p in m.words["J"][s]}
plain("some J in r", lambda m: bool(knows(m, 0) & m.doms[0]), "J")
plain("dep_J", lambda m: all(knows(m, s) <= m.eff[s] for s in m.k), "J")
plain("not dep_J", lambda m: not H["dep_J"](m), "J")
plain("GP_J", lambda m: any(knows(m, s) & m.nec for s in m.k), "J")
plain("GI_J", lambda m: m.G and not H["GP_J"](m), "J")
plain("H3_J", lambda m: all(any(g in knows(m, s) for s in m.k) for g in m.nec), "J")
plain("non-H3_J", lambda m: not H["GP_J"](m), "J")
plain("Or_J", lambda m: all(any((z, x) in m.reach[s] for z in knows(m, s)) for s in m.k
                            for x in knows(m, s) & m.doms[s] & m.eff[s]), "J")
plain("each existing chooser is a variable cause",
      lambda m: all(rc.varies(m, p[0]) for s in m.k for p in m.words["C"][s] if p[0] in m.doms[s]), "C")
for w_ in "CF":
    plain(f"{w_} everywhere c", lambda m: True, w_)
for rel in ("TP", "PdT"):
    plain(f"not {rel} in r", lambda m, rel=rel: not H[f"{rel} in r"](m), "P")

OTHER = {"Lim_C1c": "Lim_C1e", "Lim_F1c": "Lim_F1e", "Lim_K1e": "Lim_K1o"}


def step(name, classes, premises, conclusion, small="E", skip=(), at={}, swap=True):
    rc.CHECKS[name] = lambda: implies(classes, premises, conclusion)
    less = {f"without {p}": [q for q in premises if q != p] for p in premises if p not in skip}
    if swap:
        less |= {f"{OTHER[p]} for {p}": [OTHER[p] if q == p else q for q in premises] for p in premises if p in OTHER}
    rc.MUTANTS[name] = {k: (lambda k=k, v=v: implies(at.get(k[8:], small), v, conclusion, True)) for k, v in less.items()}


def unchanged(name, classes, premises, conclusion):
    """Not a consequence: the check passes when a counter-model exists."""
    def run(goal=conclusion):
        count, bad, example = implies(classes, premises, goal, True)
        return count, 0 if bad else 1, example or "no counter-model"
    rc.CHECKS[name] = run
    rc.MUTANTS[name] = {"a premise asked instead": lambda: run(premises[0])}


EV = ["Pr_c", "Pc", "Pn_i"]
CC = ["Lim_C1c", "Lim_C2"]

step("L16 (c), T59: who has Q exists", "A B", ["non-H3_Q", "Q exists"] + EV, "dep_Q", "A B")
for w, e, c in (("J", "Lim_K1e", None), ("C", "Lim_C1e", "Lim_C1c"), ("F", "Lim_F1e", "Lim_F1c")):
    step(f"L16 (c), T54, T59: non-H3_{w} gives dep_{w} with {e}", "E B", [f"non-H3_{w}", e] + EV, f"dep_{w}", "E B")
    step(f"T53 (f): not dep_{w} with {e}", "E B", [f"not dep_{w}", e] + EV, f"GP_{w}", "E B")
    step(f"camp G: not dep_{w} with {e}", "E B", [f"not dep_{w}", e] + EV, "G", "E B", swap=w != "J")
    if c:
        for goal in (f"GP_{w}", "G"):
            step(f"T53 (f), camp: not dep_{w} with {c} gives {goal}", "E B" + (" A" if w == "C" else " T"),
                 [f"not dep_{w}", c] + EV, goal, "E B", swap=False)
        step(f"T54: non-H3_{w} gives dep_{w} with {c}", "E B", [f"non-H3_{w}", c] + EV, f"dep_{w}", "E B", swap=False)

step("T47, first sentence", "E A B", CC, "each existing chooser is a variable cause")
unchanged("T47: a chooser that does not exist escapes", "E", CC, "each chooser is a variable cause")
step("T47 for every chooser, Lim_C1e added", "E A B", CC + ["Lim_C1e"], "each chooser is a variable cause", swap=False)

step("T53 (c): Prov gives Pr_c", "E B T", ["Prov", "Lim_F1c"], "Pr_c")
step("T53 (c): Prov in r gives Pr_c in r", "E T", ["Prov in r", "Lim_F1c"], "Pr_c in r")
step("T53 (c)", "E T", ["contingent", "Prov", "Or_F in r", "Pc", "(b)", "Pn_i", "Lim_F1c"], "GP_F in r", "E T")
step("T53 (e)", "E T", ["Prov", "E1", "Pc", "(b)", "Pn_i", "Lim_F1c"], "G")

for w in "CA":
    step(f"T54 (c), {w}", "E A B", ["G", "Cnst"] + CC, f"GI_{w}")
    step(f"T54 (g), {w}", "E A B", ["G", "Nec", "Pn_i"] + CC, f"GI_{w}", skip=("G",))
    step(f"T55 (g), {w}", "E A B", [f"H3_{w}", "Nec", "Pn_i"] + CC, "not G")
    step(f"T55 (i), {w}", "E A B", [f"H3_{w}", "Cnst"] + CC, "not G")
    step(f"T56, R11: some {w} in r", "E A B", [f"some {w} in r", "Pn_i"] + CC, "contingent")
step("T55 (h)", "E A B", ["H3_C everywhere", "Pn_i", "(c'_tot)"] + CC, "not G",
     at={"Pn_i": "T", "(c'_tot)": "T"})
step("T56", "E A B", ["G", "H3_C everywhere", "Pn_i"] + CC, "a contingent everywhere", at={"Pn_i": "T"})

step("Pc and Lim_C1c give Lim_C1e", "E B", ["Pc", "Lim_C1c", "C everywhere c"], "Lim_C1e", skip=("C everywhere c",), swap=False)
step("Pc and Lim_F1c give Lim_F1e", "E B", ["Pc", "Lim_F1c", "F everywhere c"], "Lim_F1e", skip=("F everywhere c",), swap=False)
for a, b, w in (("Lim_C1e", "Lim_C1c", "C"), ("Lim_F1e", "Lim_F1c", "F")):
    unchanged(f"{a} does not give {b}, even with Pc", "E", [a, "Pc", f"{w} everywhere c"], b)
    unchanged(f"{b} does not give {a}", "E", [b, f"{w} everywhere c"], a)
for a, b in (("Lim_K1e", "Lim_K1o"), ("Lim_K1o", "Lim_K1e")):
    unchanged(f"{a} does not give {b}, even with Pc", "E", [a, "Pc", "not dep_J"], b)

step("new route: Lim_K1o, not Kdep", "E B", ["not dep_J", "Lim_K1o", "Pr_c", "Pc", "(b)", "Pn_i"], "G", "E B", at={"(b)": "A"})
plain("something exists somewhere", lambda m: any(m.doms))
step("new route: its last step, three things", "E A B", ["something exists somewhere", "Pr_c", "Pc", "(b)", "Pn_i"], "G", "E A B")
for w in "CA":
    step(f"R11, T51: some {w} in r, Cnst, H2_d", "E A B", [f"some {w} in r", "Pn_i", "Cnst", "H2_d"] + CC, "not G", "E A", swap=False)
    step(f"R11, T51: some {w} in r, Cnst_i, H2_s", "E A B", [f"some {w} in r", "Cnst_i", "H2_s"] + CC, "not G", "E A", skip=("H2_s",), swap=False)
for rel in ("TP", "PdT"):
    step(f"new route: Lim_P1, not {rel}", "E B", [f"not {rel} in r", "Lim_P1", "Pr_c", "Pc", "(b)", "Pn_i"], "G", "E B")


for w, e, c in (("J", "Lim_K1e", None), ("C", "Lim_C1e", "Lim_C1c"), ("F", "Lim_F1e", "Lim_F1c")):
    for half in filter(None, (e, c)):
        step(f"camp G, E1 held: not dep_{w} with {half}", "E B", ["E1", f"not dep_{w}", half] + EV, "G", "E B", skip=("E1",), swap=False)
step("camp G, E1 held: Prov with Lim_F1c", "E T", ["E1", "Prov", "Lim_F1c", "Pc", "(b)", "Pn_i"], "G", "E T", skip=("E1",), swap=False)
step("L7: E1 makes not Kdep and Lim_K1o superfluous", "E A B", ["E1", "Pr_c", "Pc", "(b)", "Pn_i"], "G", "E A B")


def exact(kind, limits, wrong=False):
    """T52 (c): GI_L in every extension that respects the limits, if and only if G and the condition."""
    count, bad, example = 0, 0, ""
    for c in ("E", "B") if kind == "KV" else ("E", "B", "A"):
        for m in rc.models(c):
            idle = not H["a nec. is a cause"](m)
            wanted = m.G and {"C": H["Cnst"](m), "A": H["Cnst"](m), "F": idle, "KV": idle, "J": False}[kind]
            words, goal = ("KCF", "GI_KV") if kind == "KV" else (kind, f"GI_{kind}")
            always = all(H[goal](e) for e in rc.extensions(m, words, limits))
            blank = m.having({w: tuple(frozenset() for _ in m.k) for w in words})
            count += 1
            if always != wanted or H["GP" + goal[2:]](blank):
                bad, example = bad + 1, example or m.show()
                if wrong:
                    return count, bad, example
    return count, bad, example


NAMED = {"Lim_C1c", "Lim_C2", "Lim_F1c"}
USED = {"C": CC, "A": CC, "F": ["Lim_F1c"], "KV": ["Lim_C1c", "Lim_F1c"], "J": []}
for kind, used in USED.items():
    for label, more in (("as named", set()), ("existence halves joined", {"Lim_C1e", "Lim_F1e"}), ("all joined", {"Lim_C1e", "Lim_F1e", "Lim_K1e", "Lim_K1o"})):
        name = f"T52 (c), {kind}, {label}"
        if kind == "J" and label == "as named" or kind != "J" or label == "all joined":
            rc.CHECKS[name] = lambda kind=kind, more=more: exact(kind, NAMED | more)
            rc.MUTANTS[name] = {f"without {l}": (lambda kind=kind, more=more, l=l: exact(kind, (NAMED | more) - {l}, True)) for l in used}
            if kind == "J":
                rc.MUTANTS[name] = {"who knows is never necessary": lambda more=more: implies("E", ["G", *more], "GI_J", True)}


def written(name, rows):
    """Each witness, as written in the notes: the statements listed hold, those with ~ fail."""
    def run(spoil=None):
        bad = []
        for i, (text, wanted) in enumerate(rows):
            m = rc.read(text)
            m.words["J"] = JW(text, m)
            wanted = wanted.split(", ")
            if spoil == i:
                wanted[-1] = wanted[-1][1:] if wanted[-1][0] == "~" else "~" + wanted[-1]
            bad += [(text, w) for w in wanted if not rc.value(m, w)]
        return len(rows), len(bad), str(bad[:4]) if bad else ""
    rc.CHECKS[name] = run
    rc.MUTANTS[name] = {f"line {i}": (lambda i=i: run(i)) for i in range(len(rows))}


def JW(text, m):
    """The pairs of J, read with the numbering of rc.read."""
    probe = rc.read(text.replace(" J:", " Q:").replace(";J:", "; Q:"))
    if " J:" not in text:
        return tuple(frozenset() for _ in m.k)
    code = rc.read(text.replace(" J:", " A:"))
    return code.words["A"]


KE = "Pr_c, Pc, Pn_i"
EMPTY = " ; {}: u>u"
written("witnesses of the halves, T53 (f)", [
    (" ; J: u>u", f"not dep_J, {KE}, ~Lim_K1e, ~GP_J, ~G"),
    ("a / ; J: / u>u", "~Lim_K1e, ~Lim_K1o, ~GP_J"),
    (" ; C: u>u", f"not dep_C, {KE}, ~Lim_C1e, ~Lim_C1c, ~GP_C, ~G"),
    (" ; F: u>u", f"not dep_F, {KE}, ~Lim_F1e, ~Lim_F1c, ~GP_F, ~G"),
    ("g c / g ; cause: g>c ; C: g>c", f"not dep_C, {KE}, Lim_C1e, Lim_C1c, GP_C, G"),
    ("g c / g ; cause: g>c ; F: g>c", f"not dep_F, {KE}, Lim_F1e, Lim_F1c, GP_F, G"),
    ("a ; J: a>a", f"not dep_J, {KE}, Lim_K1e, Lim_K1o, GP_J, G")])
written("witnesses of the halves, T47, T52 to T56", [
    ("a ; C: a>a", "G, Cnst, Lim_C1e, Lim_C2, ~Lim_C1c, ~GI_C, ~each existing chooser is a variable cause"
     .replace("Lim_C2, ", "")),
    ("g w / g w ; cause: g>w / g>w ; C: g>w / g>w", "G, Cnst, Nec, Pn_i, H3_C everywhere, (c'_tot), Lim_C1e, Lim_C1c, ~Lim_C2, ~GI_C, "
     "~a contingent everywhere, ~each existing chooser is a variable cause"),
    ("a ; C: a>a / a>a", "G, Cnst, Nec, Pn_i, H3_C everywhere, (c'_tot), Lim_C1e, ~Lim_C1c, ~a contingent everywhere"),
    ("a / ; F: a>a", "Prov, E1, contingent, Or_F in r, Pc, (b), Pn_i, Lim_F1e, ~Lim_F1c, ~Pr_c, ~G"),
    ("g c / g d ; cause: g>c / g>d ; C: g>c / g>d", "G, H3_C everywhere, Pn_i, Lim_C1c, Lim_C1e, Lim_C2, a contingent everywhere"),
    ("g w u / g w u ; cause: g>w / g>u ; C: g>w / g>u", "G, H3_C everywhere, (c'_tot), Lim_C1c, Lim_C1e, Lim_C2, ~Pn_i, ~a contingent everywhere"),
    ("g c / g ; cause: g>c ; C: g>c ; J: g>g g>c ; F: g>c ; K: g", "GP_C, GP_J, GP_F, GP_KV, Lim_C1e, Lim_C1c, Lim_C2, Lim_F1e, Lim_F1c, Lim_K1e, Lim_K1o")])
written("witness of R11, T51, H2_s removed", [
    ("g x y / g x / g ; cause: x>y ; C: x>y", "some C in r, Cnst_i, Lim_C1c, Lim_C2, G, ~H2_s"),
    ("x y / x / ; cause: x>y ; C: x>y", "some C in r, Cnst_i, H2_s, Cnst, H2_d, Pn_i, Lim_C1c, Lim_C2, ~G")])
written("witnesses of independence", [
    ("a ; C: a>a", "Pc, Lim_C1e, ~Lim_C1c"), ("c / c ; cause: u>c ; C: u>c", "Lim_C1c, ~Lim_C1e, ~Pc"),
    ("a ; F: a>a", "Pc, Lim_F1e, ~Lim_F1c"), ("c / c ; cause: u>c ; F: u>c", "Lim_F1c, ~Lim_F1e, ~Pc"),
    ("a ; J: a>u", "Pc, Lim_K1e, ~Lim_K1o"), ("a ; J: u>a", "Pc, Lim_K1o, ~Lim_K1e")])
L7 = "Pr_c, Pc, (b), Pn_i"
written("witnesses of the new route, Lim_K1o", [
    ("a ; J: a>a", f"not dep_J, Lim_K1o, {L7}, G"), (" ; J: u>u", f"not dep_J, {L7}, ~Lim_K1o, ~G"),
    ("a / ; J: a>a", "not dep_J, Lim_K1o, Pc, (b), Pn_i, ~Pr_c, ~G"), ("/ ", f"Lim_K1o, {L7}, ~not dep_J, ~G"),
    ("z / z ; cause: / y>z ; J: z>z", "not dep_J, Lim_K1o, Pr_c, (b), Pn_i, ~Pc, ~G".replace("Pn_i, ", "")),
    ("z u / z u ; cause: z>u / u>z ; J: z>z", "not dep_J, Lim_K1o, Pr_c, Pc, (b), ~Pn_i, ~G"),
    ("a b / a b ; cause: a>b b>a / a>b b>a ; J: u>a", "not dep_J, Lim_K1o, Pr_c, Pc, Pn_i, ~(b), ~G")])

BASE = ["E1", "contingent", "Pr_c", "Pc", "(b)", "Pn_i", "Nec", "Cnst", "Cnst_i", "H2_d", "H2_s", "H2_us", "Conn", "Uc", "(c'_tot)", "Uniq"]
POOLS = {"Lim_K1e": ("J", ["Lim_K1o", "some J in r", "dep_J", "not dep_J", "Or_J", "H3_J"]),
         "Lim_K1o": ("J", ["Lim_K1e", "some J in r", "dep_J", "not dep_J", "Or_J", "H3_J"]),
         "Lim_C1e": ("C", ["Lim_C1c", "Lim_C2", "some C in r", "dep_C", "not dep_C", "Or_C", "H3_C", "H3_C everywhere", "ChV", "ChT"]),
         "Lim_C1c": ("C", ["Lim_C1e", "Lim_C2", "some C in r", "dep_C", "not dep_C", "Or_C", "H3_C", "H3_C everywhere", "ChV", "ChT"]),
         "Lim_F1e": ("F", ["Lim_F1c", "some F in r", "dep_F", "not dep_F", "Or_F", "H3_F", "Prov", "Has", "Has_c"]),
         "Lim_F1c": ("F", ["Lim_F1e", "some F in r", "dep_F", "not dep_F", "Or_F", "H3_F", "Prov", "Has", "Has_c"])}
POOLS = {h: (w, BASE + more) for h, (w, more) in POOLS.items()}
UNIVERSE = {}


def universe(word, names):
    key = (word, tuple(names))
    if key not in UNIVERSE:
        rows = [e for m in rc.models("E") for e in rc.extensions(m, word, set())]
        UNIVERSE[key] = len(rows), {p: sum(1 << i for i, e in enumerate(rows) if H[p](e)) for p in names}
    return UNIVERSE[key]


def minimal_routes(half, word, pool, goal, size):
    """Minimal sets with the half, from the pool, that give the goal in class E, then in B."""
    names = [half] + [p for p in pool if p != half]
    total, mask = universe(word, names + ["G", "not G"])
    full = (1 << total) - 1
    against = mask["not G" if goal == "G" else "G"]
    found, seen = [], set()

    def left(chosen):
        out = against
        for p in chosen:
            out &= mask[p]
        return out

    def grow(chosen):
        key = frozenset(chosen)
        if key in seen:
            return
        seen.add(key)
        rest = left(chosen)
        if not rest:
            if all(left([q for q in chosen if q != p]) for p in chosen):
                found.append(key)
            return
        if len(chosen) == size:
            return
        row = rest & -rest
        for p in names:
            if not mask[p] & row & full:
                grow(chosen + [p])

    grow([half])
    alive = lambda s: rc.implies("E", sorted(s), goal)[0]
    solid = [s for s in found if alive(s) and implies("B", sorted(s), goal, True)[1] == 0]
    return sorted(sorted(s) for s in solid)


if __name__ == "__main__":
    sys.exit(rc.main(sys.argv[1:]))
```

### `check_m4_halves_dated.py` : T54 (h) et T55 (f), modèles datés (vérificateur)

```python
"""M4, halves of the split limits: the two dated steps, T54 (h) and T55 (f).

Needs check_m4_rc_dated.py in the same folder: its engine, two things and two dated
situations, is reused without its checks. Extensions are free: each half is a premise.

Usage: check_m4_halves_dated.py [--mutant CHECK NAME | --all-mutants]
"""
import pathlib
import sys

HERE = pathlib.Path(__file__).resolve()
SOURCE = HERE.with_name("check_m4_rc_dated.py").read_text()
END = "sys.exit(main(sys.argv[1:]))"
assert SOURCE.rstrip().endswith(END)
rc = {"__name__": "engine", "__file__": str(HERE)}
exec(compile(SOURCE.rstrip()[:-len(END)], "check_m4_rc_dated.py", "exec"), rc)
rc["CHECKS"].clear()
rc["MUTANTS"].clear()
CHECKS, MUTANTS, H, HARD = rc["CHECKS"], rc["MUTANTS"], rc["H"], rc["HARD"]
whole, table, model, run = rc["whole"], rc["table"], rc["model"], rc["run_implication"]


def options(m, word, i, limits):
    s = m.s[i]
    if word == "K":
        return rc["subsets"](s.dom if "Lim_K1e" in limits else rc["THINGS"])
    pairs = rc["PAIRS"]
    if f"Lim_{word}1e" in limits:
        pairs = [p for p in pairs if p[0] in s.dom]
    if f"Lim_{word}1c" in limits:
        pairs = [p for p in pairs if p in (s.causes if word == "C" else s.reach)]
    return rc["subsets"](pairs)


rc["options"] = options
for w in "CF":
    whole(f"Lim_{w}1e", lambda m, w=w: all(p[0] in m.s[i].dom for i in (0, 1) for p in m.words[w][i]), w)
whole("Lim_C1c", lambda m: all(p in m.s[i].causes for i in (0, 1) for p in m.words["C"][i]), "C")
whole("Lim_F1c", lambda m: all(p in m.s[i].reach for i in (0, 1) for p in m.words["F"][i]), "F")
whole("Lim_K1e", lambda m: all(m.words["K"][i] <= m.s[i].dom for i in (0, 1)), "K")
rc["LIMS"].clear()

NEED = {"C": ["Lim_C1c"], "F": ["Lim_F1c"], "KV": ["Lim_C1c", "Lim_F1c"]}
OFF = {"C": {"C": "aa"}, "F": {"F": "aa"}}
for L, lim in NEED.items():
    know = {"K": "a"} if L == "KV" else {}
    broken = [(l, model("a", ("a",), ("a",), **OFF[l[4]], **know)) for l in lim]
    for step, start, goal, common, rows in (
            ("T54 (h)", "G", f"GI_{L}", rc["ONE"], [("G", rc["TWO"])]),
            ("T55 (f)", f"H3_{L}", "not G", rc["TWO"], [(f"H3_{L}", rc["ONE"])])):
        given = [start] + HARD + lim
        name = f"{step}, {L}"
        CHECKS[name] = lambda given=given, goal=goal: run(given, goal)
        swapped = {f"{l[:-1]}e for {l}": [l[:-1] + "e" if q == l else q for q in given] for l in lim}
        less = {f"without {p}": [q for q in given if q != p] for p in given}
        MUTANTS[name] = {k: (lambda v=v, goal=goal: run(v, goal, True)) for k, v in (less | swapped).items()}
        table(f"w {name}", given, goal, common,
              rows + [("Nht", rc["HERE"]), ("Prec_f everywhere", rc["dated"](**rc["FULL"]))] + broken)
for goal, start in (("GI_K", "G"), ("not G", "H3_K")):
    def missed(start=start, goal=goal, more=()):
        count, bad, example = run([start] + HARD + ["Lim_K1e", *more], goal, True)
        return count, 0 if bad else 1, example or "no counter-model"
    CHECKS[f"K stays out of reach: {start}, {goal}"] = missed
    MUTANTS[f"K stays out of reach: {start}, {goal}"] = {"no knower added": lambda missed=missed: missed(more=("non-H3_K", "Pt, K"))}

if __name__ == "__main__":
    sys.exit(rc["main"](sys.argv[1:]))
```

### `check_m4_halves_camps.py` : exploration des routes minimales (vérificateur)

```python
"""M4, halves of the split limits: the minimal routes to G and to not G, seven statements at most.

An exploration, not a proof: two things and two situations, then three situations. A line may
hold there only. Needs check_m4_halves.py and check_m4_rc.py in the same folder.
"""
import importlib.util
import pathlib

spec = importlib.util.spec_from_file_location("h", pathlib.Path(__file__).with_name("check_m4_halves.py"))
h = importlib.util.module_from_spec(spec)
spec.loader.exec_module(h)
for half, (word, pool) in h.POOLS.items():
    for goal in ("G", "not G"):
        for route in h.minimal_routes(half, word, pool, goal, 7):
            print(half, "|", goal, "|", ", ".join(q for q in route if q != half))
```

### `check_m4_halves_text.py` : E-1 à E-6, F-1, F-2, registre et lexique (vérificateur)

```python
"""M4: E-1 to E-6, F-1, F-2 as asked, and what the register and the glossary say of M4.

Texts are read with git show at the commit given (default 714fe50); the mutants read the
commit before the corrections, 9a03ad5~1, where each check must fail.
Usage: check_m4_halves_text.py REPO [COMMIT]
"""
import re
import subprocess
import sys

REPO = sys.argv[1]
M4 = "modules/m4/"
NEW, OLD = sys.argv[2] if len(sys.argv) > 2 else "714fe50", "9a03ad5~1"
HYP, RES, DEF, BIL = (M4 + f for f in ("hypotheses.md", "resultats.md", "definitions.md", "bilan.md"))
REG, LEX = "socle/registre.md", "lexique.md"


def read(commit, path):
    return subprocess.run(["git", "-C", REPO, "show", f"{commit}:{path}"], capture_output=True, text=True, check=True).stdout


TEXTS = {
    "E-1": [(DEF, "« `y` est une partie de `x` ». Le mot n'exclut pas qu'une chose soit partie d'elle-même : c'est Lim_P2 qui l'exclut. Il n'implique aucune cause, dans aucun sens", "est une partie de `x`, autre que `x`")],
    "E-2": [(HYP, "une chose, quelque part, est partie d'elle-même : « partie » se lit au sens large. Aucune contradiction : `{a} / ∅`, `a` partie de `a`.", "ne se lit plus à la lettre. Aucune contradiction : `{a}")],
    "E-3": [(HYP, "MÉC ; choix, à la main", "T55, MÉC ou à la main"), (HYP, "| Kdep et H3_K ; Has et H3_F ; Pt, H3_L et Nht | `¬G` | l'une avec l'autre | T55, MÉC |", None)],
    "E-4": [(HYP, "| Cnst_i, Sép, Perm | comme en A |", "| Cnst_i, Sép, Prov, Perm, H3_L |"), (HYP, "| Prov ; H3_C, H3_F, H3_KV | mêmes routes qu'en A, au sens (r) | les limites, énoncé propre des options de M4-10, comptent ici comme inscrites | |", None),
            (BIL, "À cette date, elles ne valent au sens (r) que si M4-10 passe à (a).", "Elles ne valent au sens (r) que si")],
    "E-5": [(HYP, "ses routes demandent Ptc (vers `G`), PdT et Uc (vers `¬G`), non inscrites | T57 (g), (h), MÉC", "sa route demande Ptc, non inscrite"),
            (HYP, "l'existence du tout de *tous* les contingents ; l'existence de `k` au sens de D36.", None), (BIL, "l'existence du tout de *tous* les contingents ; l'existence de `k` au sens de D36.", None)],
    "E-6": [(RES, "modèle 1, `a` partie de `a`)", "`a` partie de `a` )"), (RES, "avec TP, ou avec PdT, elle donne Uniq (T49 (f))", "avec TP, elle donne Uniq (T49 (f))")],
    "F-1": [(RES, "TP à la place de PdT le donne aussi ([contrôle du report](tour2/verificateur-recontrole-2.md), partie 2).", None)],
}


def missing(name, commit):
    return [w or "?" for path, w, gone in TEXTS[name] for t in [read(commit, path)] if w not in t or gone and gone in t]


def six_lines(commit):
    text = read(commit, HYP)
    rows = [l for l in text.splitlines() if l.startswith("|") and l.count("|") == 5 and "À part" not in l]
    return [r[:60] for r in rows if re.search(r"\| `¬?G`, à part \|", r)]


def rows(path, commit):
    return [l for l in read(commit, path).splitlines() if l.startswith("|") and "; M4 |" in l or l.startswith("|") and "modules/m4/" in l]


def statuses(commit):
    bad = [l[:70] for p in (REG, LEX) for l in rows(p, commit) if re.search(r"\badmise?s?\b", l) and "à admettre" not in l and not re.search(r"non admis|ni admis", l)]
    ids = {i for l in read(commit, REG).splitlines() for i in re.findall(r"^\| (L\d+|T\d+) \|", l)}
    lacking = [i for i in ["L14", "L15", "L16", *(f"T{n}" for n in range(46, 60))] if i not in ids]
    halves = [h for h in ("Lim_K1e", "Lim_K1o", "Lim_C1e", "Lim_C1c", "Lim_F1e", "Lim_F1c", "H2_u") for p in (REG, LEX) if h not in read(commit, p)]
    return bad + lacking + halves


def main():
    wrong = 0
    for name in TEXTS:
        now, before = missing(name, NEW), missing(name, OLD)
        wrong += bool(now) or not before
        print(f"{'ok  ' if not now else 'FAIL'} {name} | texts {len(TEXTS[name])} | lacking now {len(now)} | mutant, before: lacking {len(before)}" + (f" | {now}" if now else ""))
    now, before = six_lines(NEW), six_lines(OLD)
    wrong += len(now) != 6 or bool(before)
    print(f"{'ok  ' if len(now) == 6 else 'FAIL'} F-2 | lines marked apart {len(now)} | mutant, before: {len(before)} | {now if len(now) != 6 else ''}")
    now, before = statuses(NEW), statuses("714fe50~1")
    wrong += bool(now) or not before
    print(f"{'ok  ' if not now else 'FAIL'} register and glossary, M4 | faults {len(now)} | mutant, before 714fe50: {len(before)}" + (f" | {now}" if now else ""))
    m3 = {w: w in read(NEW, REG) for w in ("n13", "n14", "six groupes")}
    wrong += any(m3.values())
    print(f"{'FAIL' if any(m3.values()) else 'ok  '} register lacks n13, n14, T45 (f) of M3 | present: {[w for w, v in m3.items() if v]}")
    print("texts: checks failed:", wrong)
    return 1 if wrong else 0


sys.exit(main())
```

Sortie de `python3 -I check_m4_halves.py` :

```text
ok   L16 (c), T59: who has Q exists | count 4076 | failures 0
ok   L16 (c), T54, T59: non-H3_J gives dep_J with Lim_K1e | count 5504 | failures 0
ok   T53 (f): not dep_J with Lim_K1e | count 20850 | failures 0
ok   camp G: not dep_J with Lim_K1e | count 20850 | failures 0
ok   L16 (c), T54, T59: non-H3_C gives dep_C with Lim_C1e | count 5504 | failures 0
ok   T53 (f): not dep_C with Lim_C1e | count 20850 | failures 0
ok   camp G: not dep_C with Lim_C1e | count 20850 | failures 0
ok   T53 (f), camp: not dep_C with Lim_C1c gives GP_C | count 2232 | failures 0
ok   T53 (f), camp: not dep_C with Lim_C1c gives G | count 2232 | failures 0
ok   T54: non-H3_C gives dep_C with Lim_C1c | count 176 | failures 0
ok   L16 (c), T54, T59: non-H3_F gives dep_F with Lim_F1e | count 5504 | failures 0
ok   T53 (f): not dep_F with Lim_F1e | count 20850 | failures 0
ok   camp G: not dep_F with Lim_F1e | count 20850 | failures 0
ok   T53 (f), camp: not dep_F with Lim_F1c gives GP_F | count 1536 | failures 0
ok   T53 (f), camp: not dep_F with Lim_F1c gives G | count 1536 | failures 0
ok   T54: non-H3_F gives dep_F with Lim_F1c | count 5228 | failures 0
ok   T47, first sentence | count 121177 | failures 0
ok   T47: a chooser that does not exist escapes | count 15 | failures 0 | [0] [] / [1] [(0, 1)] C=[[], [(0, 1)]]
ok   T47 for every chooser, Lim_C1e added | count 90243 | failures 0
ok   T53 (c): Prov gives Pr_c | count 64738 | failures 0
ok   T53 (c): Prov in r gives Pr_c in r | count 74643 | failures 0
ok   T53 (c) | count 212 | failures 0
ok   T53 (e) | count 1396 | failures 0
ok   T54 (c), C | count 879 | failures 0
ok   T54 (g), C | count 95 | failures 0
ok   T55 (g), C | count 244 | failures 0
ok   T55 (i), C | count 113154 | failures 0
ok   T56, R11: some C in r | count 1388 | failures 0
ok   T54 (c), A | count 879 | failures 0
ok   T54 (g), A | count 95 | failures 0
ok   T55 (g), A | count 244 | failures 0
ok   T55 (i), A | count 113154 | failures 0
ok   T56, R11: some A in r | count 1388 | failures 0
ok   T55 (h) | count 2620 | failures 0
ok   T56 | count 54 | failures 0
ok   Pc and Lim_C1c give Lim_C1e | count 1872 | failures 0
ok   Pc and Lim_F1c give Lim_F1e | count 14400 | failures 0
ok   Lim_C1e does not give Lim_C1c, even with Pc | count 3 | failures 0 | [] [] / [0] [] C=[[], [(0, 0)]]
ok   Lim_C1c does not give Lim_C1e | count 4 | failures 0 | [] [] / [0] [(1, 0)] C=[[], [(1, 0)]]
ok   Lim_F1e does not give Lim_F1c, even with Pc | count 3 | failures 0 | [] [] / [0] [] F=[[], [(0, 0)]]
ok   Lim_F1c does not give Lim_F1e | count 4 | failures 0 | [] [] / [0] [(1, 0)] F=[[], [(1, 0)]]
ok   Lim_K1e does not give Lim_K1o, even with Pc | count 2 | failures 0 | [] [] / [0] [] J=[[], [(0, 1)]]
ok   Lim_K1o does not give Lim_K1e, even with Pc | count 2 | failures 0 | [] [] / [0] [] J=[[], [(1, 0)]]
ok   new route: Lim_K1o, not Kdep | count 20850 | failures 0
ok   new route: its last step, three things | count 165 | failures 0
ok   R11, T51: some C in r, Cnst, H2_d | count 1033 | failures 0
ok   R11, T51: some C in r, Cnst_i, H2_s | count 144 | failures 0
ok   R11, T51: some A in r, Cnst, H2_d | count 1033 | failures 0
ok   R11, T51: some A in r, Cnst_i, H2_s | count 144 | failures 0
ok   new route: Lim_P1, not TP | count 14340 | failures 0
ok   new route: Lim_P1, not PdT | count 14340 | failures 0
ok   camp G, E1 held: not dep_J with Lim_K1e | count 20850 | failures 0
ok   camp G, E1 held: not dep_C with Lim_C1e | count 20850 | failures 0
ok   camp G, E1 held: not dep_C with Lim_C1c | count 48 | failures 0
ok   camp G, E1 held: not dep_F with Lim_F1e | count 20850 | failures 0
ok   camp G, E1 held: not dep_F with Lim_F1c | count 48 | failures 0
ok   camp G, E1 held: Prov with Lim_F1c | count 1396 | failures 0
ok   L7: E1 makes not Kdep and Lim_K1o superfluous | count 165 | failures 0
ok   T52 (c), C, as named | count 16435 | failures 0
ok   T52 (c), C, existence halves joined | count 16435 | failures 0
ok   T52 (c), C, all joined | count 16435 | failures 0
ok   T52 (c), A, as named | count 16435 | failures 0
ok   T52 (c), A, existence halves joined | count 16435 | failures 0
ok   T52 (c), A, all joined | count 16435 | failures 0
ok   T52 (c), F, as named | count 16435 | failures 0
ok   T52 (c), F, existence halves joined | count 16435 | failures 0
ok   T52 (c), F, all joined | count 16435 | failures 0
ok   T52 (c), KV, as named | count 810 | failures 0
ok   T52 (c), KV, existence halves joined | count 810 | failures 0
ok   T52 (c), KV, all joined | count 810 | failures 0
ok   T52 (c), J, as named | count 16435 | failures 0
ok   T52 (c), J, all joined | count 16435 | failures 0
ok   witnesses of the halves, T53 (f) | count 7 | failures 0
ok   witnesses of the halves, T47, T52 to T56 | count 7 | failures 0
ok   witness of R11, T51, H2_s removed | count 2 | failures 0
ok   witnesses of independence | count 6 | failures 0
ok   witnesses of the new route, Lim_K1o | count 7 | failures 0
checks: 77 ; checks failed: 0 ; checks without a mutant: []
```

Sortie de `python3 -I check_m4_halves_dated.py` :

```text
ok   T54 (h), C | count 735 | failures 0
ok   w T54 (h), C | count 5 | failures 0
ok   T55 (f), C | count 4845 | failures 0
ok   w T55 (f), C | count 5 | failures 0
ok   T54 (h), F | count 735 | failures 0
ok   w T54 (h), F | count 5 | failures 0
ok   T55 (f), F | count 4845 | failures 0
ok   w T55 (f), F | count 5 | failures 0
ok   T54 (h), KV | count 11760 | failures 0
ok   w T54 (h), KV | count 6 | failures 0
ok   T55 (f), KV | count 130768 | failures 0
ok   w T55 (f), KV | count 6 | failures 0
ok   K stays out of reach: G, GI_K | count 2 | failures 0 | [0] [] time=- {0: []} / [0] [] time=- {0: []} K=[[], [0]]
ok   K stays out of reach: H3_K, not G | count 3144 | failures 0 | [0] [] time=- {0: []} / [0] [] time=- {0: []} K=[[], [0]]
checks: 14 ; checks failed: 0
```

Sortie de `python3 -I check_m4_halves_text.py DEPOT` :

```text
ok   E-1 | texts 1 | lacking now 0 | mutant, before: lacking 1
ok   E-2 | texts 1 | lacking now 0 | mutant, before: lacking 1
ok   E-3 | texts 2 | lacking now 0 | mutant, before: lacking 2
ok   E-4 | texts 3 | lacking now 0 | mutant, before: lacking 3
ok   E-5 | texts 3 | lacking now 0 | mutant, before: lacking 3
ok   E-6 | texts 2 | lacking now 0 | mutant, before: lacking 2
ok   F-1 | texts 1 | lacking now 0 | mutant, before: lacking 1
ok   F-2 | lines marked apart 6 | mutant, before: 0 | 
ok   register and glossary, M4 | faults 0 | mutant, before 714fe50: 31
ok   register lacks n13, n14, T45 (f) of M3 | present: []
texts: checks failed: 0
```

Sortie de `python3 -I check_m4_halves_camps.py` :

```text
Lim_K1e | G | (b), Or_J, Pn_i, Pr_c, contingent, some J in r
Lim_K1e | G | Cnst_i, Nec, Pc, not dep_J
Lim_K1e | G | Cnst_i, Pc, Pr_c, not dep_J
Lim_K1e | G | Nec, Pc, Pn_i, not dep_J
Lim_K1e | G | Pc, Pn_i, Pr_c, not dep_J
Lim_K1e | G | Pn_i, Pr_c, contingent, not dep_J
Lim_K1o | G | Cnst_i, Nec, Pc, not dep_J
Lim_K1o | G | Cnst_i, Pc, Pr_c, not dep_J
Lim_K1o | G | Nec, Pc, Pn_i, not dep_J
Lim_K1o | G | Pc, Pn_i, Pr_c, not dep_J
Lim_C1e | G | (b), Or_C, Pn_i, Pr_c, contingent, some C in r
Lim_C1e | G | Cnst_i, Lim_C1c, Nec, not dep_C
Lim_C1e | G | Cnst_i, Lim_C1c, Pr_c, not dep_C
Lim_C1e | G | Cnst_i, Nec, Pc, not dep_C
Lim_C1e | G | Cnst_i, Pc, Pr_c, not dep_C
Lim_C1e | G | Lim_C1c, Nec, Pn_i, not dep_C
Lim_C1e | G | Lim_C1c, Pn_i, Pr_c, not dep_C
Lim_C1e | G | Nec, Pc, Pn_i, not dep_C
Lim_C1e | G | Pc, Pn_i, Pr_c, not dep_C
Lim_C1e | G | Pn_i, Pr_c, contingent, not dep_C
Lim_C1c | G | (b), Cnst_i, Nec, some C in r
Lim_C1c | G | (b), Cnst_i, Pr_c, some C in r
Lim_C1c | G | (b), Nec, Pn_i, some C in r
Lim_C1c | G | (b), Pn_i, Pr_c, some C in r
Lim_C1c | G | Cnst_i, Lim_C1e, Nec, not dep_C
Lim_C1c | G | Cnst_i, Lim_C1e, Pr_c, not dep_C
Lim_C1c | G | Cnst_i, Nec, Pc, not dep_C
Lim_C1c | G | Cnst_i, Nec, not dep_C, some C in r
Lim_C1c | G | Cnst_i, Pc, Pr_c, not dep_C
Lim_C1c | G | Lim_C1e, Nec, Pn_i, not dep_C
Lim_C1c | G | Lim_C1e, Pn_i, Pr_c, not dep_C
Lim_C1c | G | Nec, Pc, Pn_i, not dep_C
Lim_C1c | G | Nec, Pn_i, not dep_C, some C in r
Lim_C1c | G | Pc, Pn_i, Pr_c, not dep_C
Lim_C1c | not G | Cnst, H3_C, Lim_C2
Lim_C1c | not G | Cnst, H3_C, contingent
Lim_C1c | not G | Cnst, Lim_C2, not dep_C
Lim_C1c | not G | Cnst, Lim_C2, some C in r
Lim_C1c | not G | Cnst, contingent, not dep_C
Lim_C1c | not G | Cnst, contingent, some C in r
Lim_C1c | not G | Cnst_i, H3_C, Lim_C2
Lim_C1c | not G | Cnst_i, H3_C, contingent
Lim_C1c | not G | Cnst_i, Lim_C2, not dep_C
Lim_C1c | not G | Cnst_i, contingent, not dep_C
Lim_C1c | not G | Cnst_i, contingent, some C in r
Lim_C1c | not G | Conn, H3_C, Lim_C2, Nec
Lim_C1c | not G | Conn, Lim_C2, Nec, not dep_C
Lim_C1c | not G | Conn, Lim_C2, Nec, some C in r
Lim_C1c | not G | H3_C, Lim_C2, Nec, Pn_i
Lim_C1c | not G | H3_C everywhere, Lim_C2
Lim_C1c | not G | H3_C everywhere, contingent
Lim_C1c | not G | dep_C, some C in r
Lim_F1e | G | (b), Lim_F1c, Pn_i, Prov, contingent
Lim_F1e | G | (b), Or_F, Pn_i, Pr_c, Prov, contingent
Lim_F1e | G | (b), Or_F, Pn_i, Pr_c, contingent, some F in r
Lim_F1e | G | Cnst_i, Lim_F1c, Nec, not dep_F
Lim_F1e | G | Cnst_i, Lim_F1c, Pr_c, not dep_F
Lim_F1e | G | Cnst_i, Lim_F1c, Prov, not dep_F
Lim_F1e | G | Cnst_i, Nec, Pc, not dep_F
Lim_F1e | G | Cnst_i, Pc, Pr_c, not dep_F
Lim_F1e | G | Lim_F1c, Nec, Pn_i, not dep_F
Lim_F1e | G | Lim_F1c, Pn_i, Pr_c, not dep_F
Lim_F1e | G | Lim_F1c, Pn_i, Prov, not dep_F
Lim_F1e | G | Nec, Pc, Pn_i, not dep_F
Lim_F1e | G | Pc, Pn_i, Pr_c, not dep_F
Lim_F1e | G | Pn_i, Pr_c, contingent, not dep_F
Lim_F1c | G | (b), Cnst_i, E1, Pc, Prov
Lim_F1c | G | (b), Cnst_i, Nec, some F in r
Lim_F1c | G | (b), Cnst_i, Pr_c, some F in r
Lim_F1c | G | (b), Cnst_i, Prov, some F in r
Lim_F1c | G | (b), E1, Pc, Pn_i, Prov
Lim_F1c | G | (b), Lim_F1e, Pn_i, Prov, contingent
Lim_F1c | G | (b), Nec, Pn_i, some F in r
Lim_F1c | G | (b), Pc, Prov, contingent
Lim_F1c | G | (b), Pn_i, Pr_c, some F in r
Lim_F1c | G | (b), Pn_i, Prov, some F in r
Lim_F1c | G | Cnst_i, Lim_F1e, Nec, not dep_F
Lim_F1c | G | Cnst_i, Lim_F1e, Pr_c, not dep_F
Lim_F1c | G | Cnst_i, Lim_F1e, Prov, not dep_F
Lim_F1c | G | Cnst_i, Nec, Pc, not dep_F
Lim_F1c | G | Cnst_i, Nec, not dep_F, some F in r
Lim_F1c | G | Cnst_i, Pc, Pr_c, not dep_F
Lim_F1c | G | Cnst_i, Pc, Prov, not dep_F
Lim_F1c | G | Lim_F1e, Nec, Pn_i, not dep_F
Lim_F1c | G | Lim_F1e, Pn_i, Pr_c, not dep_F
Lim_F1c | G | Lim_F1e, Pn_i, Prov, not dep_F
Lim_F1c | G | Nec, Pc, Pn_i, not dep_F
Lim_F1c | G | Nec, Pn_i, not dep_F, some F in r
Lim_F1c | G | Pc, Pn_i, Pr_c, not dep_F
Lim_F1c | G | Pc, Pn_i, Prov, not dep_F
Lim_F1c | not G | Cnst, H3_F, contingent
Lim_F1c | not G | Cnst, Prov, contingent
Lim_F1c | not G | Cnst, contingent, not dep_F
Lim_F1c | not G | Cnst, contingent, some F in r
Lim_F1c | not G | Cnst_i, H3_F, contingent
Lim_F1c | not G | Cnst_i, Prov, contingent
Lim_F1c | not G | Cnst_i, contingent, not dep_F
Lim_F1c | not G | Cnst_i, contingent, some F in r
Lim_F1c | not G | H3_F, Has_c, contingent
Lim_F1c | not G | Has_c, Prov, contingent
Lim_F1c | not G | Has_c, contingent, not dep_F
Lim_F1c | not G | Has_c, contingent, some F in r
Lim_F1c | not G | Prov, contingent, dep_F
Lim_F1c | not G | dep_F, some F in r
```

Dernières lignes des mutants, `check_m4_halves.py` puis `check_m4_halves_dated.py` :

```text
mutants: 314 ; not killed: 0 ; checks without a mutant: []
mutants: 68 ; not killed: 0 ; checks without a mutant: []
```
