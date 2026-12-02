# Week 4: Population Search — Khemani Ch 4 §4.3–4.8 (pp. 127–167)

**Thesis.** Stop improving one candidate at a time. Keep a **population** and let its members **share what they have found**: GAs share it through their genes, ants share it through pheromone on the ground.

Page numbers refer to the digital edition; section and figure numbers are the reliable guide. Every trace below was re-run by script. Items marked **[ours]** are not from the book. All pseudocode is our own, following the book's figures (each caption names the figure). Interactive version: week-04-population-search.html (roulette wheel, crossover workbench, 2-edge exchange, Game of Life, ACO calculator, one-neuron calculator). Items marked **[beyond the weekly syllabus]** are book material the syllabus does not name; every page of pp. 127–167 is covered.

Contents: 0 Story so far · 0½ Pseudocode notation · 4.3 GA · 4.4 TSP · 4.4.1 Constructive · 4.4.2 Perturbation · 4.4.3 GAs for TSP (path, ordinal, adjacency) · Boxes 4.1–4.2 · 4.5 Neural networks · 4.6 Emergent systems · 4.7 ACO · 4.8 Discussion · Summary · Properties · Khemani vs R&N · Misprints · Exercises · Web · Glossary

---

## 0. The story so far (pp. 121–127; details in the Week 3 notes, week-03-heuristic-search.html)

- Hill Climbing works in the solution space, constant memory, stops at the first local optimum: pure **exploitation**. Tabu Search adds deterministic **exploration**.
- §4.1 **Iterated Hill Climbing** (Fig 4.1): restart HC from random points, keep the best. Good when the global maximum's footprint is large.
- §4.2 **Random Walk** (Fig 4.3): ignore the gradient, pure exploration. **Simulated Annealing** (Fig 4.7): one random neighbour, accepted with P = 1/(1 + e^(−ΔE/T)) (Eq 4.1); high T ≈ random walk, T → 0 ≈ Hill Climbing.
- Footnotes 1–2 (printed p. 165) belong to §4.1–4.2: fn 1, a tour joining every city to its two nearest neighbours would be optimal, but not every optimal tour does; fn 2, "annealing" = controlled cooling into a minimum-energy state, hence "energy" for the evaluation function.
- All of these follow **one** candidate per run; runs learn nothing from each other.
- **New idea this week:** many candidates at once, **sharing information**. GA: two good candidates produce children mixing their parts. ACO: each ant leaves pheromone notes on the edges it used.

## 0½. Reading this chapter's pseudocode (Toolkit: toolkit.html)

| Notation | Meaning | Example | Toolkit |
|---|---|---|---|
| `x ← e` | assignment | `last ← startCity` | #notation |
| `repeat … until C` | body first, then test; stop when C true | one generation per pass | #notation |
| `while C do` | test first | `while not Null(L)` | #notation |
| `p[1..n]` | array of n members | `p[2]` | #lists |
| draw n members with probability proportional to fitness | roulette-wheel selection, n picks **with replacement** | f = 7,6,5,4 → 7/22, 6/22, 5/22, 4/22 | #op-other |
| pair up at random | random pairs, crossover each pair | (s1,s2), (s3,s4) | #op-other |
| remove the k least fit, add the k fittest | sort by fitness, swap bottom k parents for top k children | k = n: full replacement | #op-sort |
| `List(x)` | one-element list | `List(A) = (A)` | #lists |
| `Append(L1, L2)` | join lists | `Append((A C),(D)) = (A C D)` | #op-append |
| `NearestAllowedNeighbour(c)` | closest unvisited city | from A: C if d(A,C) smallest | #op-other |
| `(2, 4, 7, 1, …)` | path representation, return to start implied | `(1,2,3)` = 1→2→3→1 | #lists |
| index in R, delete from R | ordinal representation | R=(A B C), C → 3, R=(A B) | #op-other |
| `{ j \| j ∉ tabu_k(t) }` | set-builder: cities not yet visited by ant k | tabu {A,C} → {B,D,E} | #sets |
| `Σ_{h ∈ allowed}` | sum over a set | 3 terms for {B,D,E} | #sets |
| `τ_ij ← Δ` | same small pheromone everywhere | τ = 0.1 | #op-other |
| `Head(Sort_h(MoveGen(n)))` | (recap) best neighbour | `Head((B C)) = B` | #op-head, #op-sort, #op-movegen |
| `RandomNeighbour`, `Random(0,1)` | (recap) one random successor; uniform number | 0.37 | #op-other |

---

## 4.3 Genetic Algorithms (pp. 127–133)

**Problem.** Random restarts waste information. A GA builds each generation out of the best of the previous one, so good parts found by different members can meet in one child.

**Motivation (pp. 127–130).** Forms that persist are what remains (Grand 2001). A good creature design is, in Khemani's phrase, "a candidate solution for the problem of life" (p. 129). Limited matter/energy → competition → survival of the fit (Darwin); competition *within* a species drives improvement (Cope's rule, fn 3). Sexual reproduction mixes both parents' features: a random move; some children beat both parents.

**More of pp. 127–130 [beyond the weekly syllabus].**
- Fig 4.8 (p. 128): a small food web; an arrow = one species' population positively influences another's. Species coexist in a **dynamic equilibrium**; catastrophes shift it (the extinction ~65 million years ago that ended the dinosaurs).
- p. 129: each species is a strategy (speed, cleverness, taste and looks of fruit, disguise); simple strategies (cockroach) last, complex ones (cheetah) are endangered. Cope's rule (fn 3): body size grows with evolution until the species becomes vulnerable (dinosaurs). Competition within a species may have driven human intelligence.
- DNA: two strands joined by hydrogen bonds; nucleotides A, C, G, T; originated 3.5–4.6 billion years ago; offspring genome = combination of the parents'.
- p. 130: a newborn is like a program let loose in a system that interprets it (simple programs: paramecium, cockroach; flexible ones: "intelligent" life). Fn 5: humans can model and tune their own strategy.
- Fn 22's marker is on p. 162 (§4.8): our sense of beauty judges how fit the offspring would be.


| Biology | Meaning | GA meaning |
|---|---|---|
| genotype, genome | inherited design (DNA) | encoded candidate string |
| chromosome, gene | DNA package; unit of instructions (nucleotides A, C, G, T) | the string; one component |
| phenotype | the body that competes | the solution as it behaves; normally not built |
| fitness | survival | evaluation function value |

First step: **encode** the problem, a fixed schema for candidates (p. 130).

**Three operators (Goldberg 1989, pp. 130–131).**
1. **Selection** (exploit): clone members in proportion to fitness; fittest get more copies, worst maybe none. Fitness function = evaluation function (phenotypes are not built, except in simulation, Sims 94). **Elitism**: best few copied unchanged.
2. **Recombination / crossover** (big jump): random pairs (fn 6: nothing special about pairs); children inherit components from both.
3. **Mutation** (small local change, explore): rare copying mistake; can create a gene no member has.

**Crossover vs mutation.** Mutation = perturbation = local move in the neighbourhood graph (what RW/SA do). Crossover = big jump; children may be far from both parents unless the parents are similar (p. 131). Its point is recombining parts that already proved good. The combined action of recombination and selection is what makes GAs different.

**Single-point crossover (p. 131):**
```
P1 = X1 X2 X3 X4 X5 X6 X7 X8
P2 = Y1 Y2 Y3 Y4 Y5 Y6 Y7 Y8     cut between 5 and 6
C1 = Y1 Y2 Y3 Y4 Y5 X6 X7 X8
C2 = X1 X2 X3 X4 X5 Y6 Y7 Y8
```
Two-point = doing it twice. Children must be valid: easy for SAT (bit i = variable i); cut at component level; fails for TSP (§4.4.3).

*Our pseudocode for the Genetic Algorithm — follows Khemani Fig 4.9 (§4.3, p. 132).*

```
GeneticAlgorithm(n, k)                              -- n = population size; k = parents replaced per generation
 1 P ← n candidates (random, or seeded by another method)
 2 repeat                                           -- one pass = one generation
 3     score every member of P with the fitness function
 4     S ← n draws from P with replacement; x is drawn with probability fitness(x) / total fitness
 5     pair up the members of S at random           -- n/2 pairs
 6     C ← the two children of every pair, made by crossover  -- n children
 7     mutate a few members of C, each with a small probability
 8     remove the k least fit members of P
 9     add the k fittest members of C to P          -- n − k parents survive
10 until a stopping rule fixed in advance holds
11 return the fittest member of P
```
k = number of parents replaced each generation; n − k survive.

| Line | Does | Why / what breaks without it |
|---|---|---|
| 1 | n random (or seeded) candidates | population = all the memory |
| 2, 10 | one pass = one generation; stop test open | GAs don't know when they have the optimum |
| 3 | score everyone | selection needs scores |
| 4 | n independent fitness-proportionate picks (with replacement) | the exploit step; without it no pull to good regions |
| 5–6 | random pairs → n children | without crossover: n parallel RW/SAs (p. 131) |
| 7 | rare mutation | lost values could never return |
| 8–9 | replace k weakest parents by k strongest children; n − k parents survive | k = n full replacement; small k cautious |
| 11 | best of final population | with k = n a good earlier member can be lost [ours] |

**Roulette wheel.** Book gives only "probability proportional to fitness" and **no numbers**. Implementation: cumulative totals; draw r in [0, total); pick first member whose cumulative total > r.

**[ours] SAT example.** Variables a b c d e; clauses (¬b∨e)(a∨¬b)(c∨¬d)(¬a∨c)(a∨d)(b∨c)(¬b∨¬d)(¬c∨b); fitness = satisfied clauses (8 = all).

| Member | String | f | share | cumulative | slice | expected copies 4f/Σf |
|---|---|---|---|---|---|---|
| p1 | 10101 | 7 | 0.318 | 7 | [0,7) | 1.27 |
| p2 | 11000 | 6 | 0.273 | 13 | [7,13) | 1.09 |
| p3 | 01000 | 5 | 0.227 | 18 | [13,18) | 0.91 |
| p4 | 01010 | 4 | 0.182 | 22 | [18,22) | 0.73 |

r = 0.10, 0.55, 0.30, 0.85 of 22 → 2.2, 12.1, 6.6, 18.7 → p1, p2, p1, p4.

**[ours] One generation, n = 4, k = 2:**

| Line | Step | Result |
|---|---|---|
| 3 | fitness | 10101 (7), 11000 (6), 01000 (5), 01010 (4); average 5.5 |
| 4 | roulette | selected = 10101, 11000, 10101, 01010 |
| 5–6 | pair 1, cut after 2 (C1 = head of 2nd + tail of 1st) | 11\|101 → 11101 (8); 10\|000 → 10000 (6) |
| 5–6 | pair 2, cut after 3 | 010\|01 → 01001 (6); 101\|10 → 10110 (7) |
| 7 | no mutation | offspring 11101, 10000, 01001, 10110 |
| 8–9 | replace 01010 (4), 01000 (5) by 11101 (8), 10110 (7) | p = 10101, 11000, 11101, 10110; average 7.0 |

11101 is the only assignment satisfying all 8 clauses (checked all 32); neither parent had it.

**Schema intuition [ours].** Patterns like 1\*1\*1; each string tests many patterns; selection multiplies good patterns, short ones survive cutting → building blocks combine. Not stated in the book; nearest is Goldberg's Building Blocks (Box 4.1, p. 144); the book uses "schema" only for the encoding layout (p. 130).

**Properties.** Population 1 + mutation only = Random Walk / SA; no crossover = parallel RW/SA (p. 131). Population gathers near peaks (Fig 4.10); few peaks → similar members, smaller steps; one peak → variation lost (Fig 4.11; fn 7 cheetah); like SA settling. Not complete, not optimal. Space: population n. Nature's mating is not random (attraction, geography, clans; fn 22), GA's is (p. 133).

**Khemani vs R&N.** Replacement of k weakest (R&N basic GA replaces all). C1 = head of P2 + tail of P1 (R&N: head of x + tail of y). "Roulette wheel" not used by Khemani.

**Common traps.** Selection exploits; mutation explores. Selection is with replacement; the best is not guaranteed a copy. Pop 1 + mutation = RW/SA. k = number replaced. Expected copies = n·f/Σf.

**In the book.** p. 131 crossover example; p. 132 Fig 4.9 and 4.10; p. 133 Fig 4.11.

**Check yourself.**
1. Fitness 2, 3, 5, 10: P(member 4) and expected copies (n = 4)?
2. Cumulative totals for 2, 3, 5, 10; which member for r = 0.30?
3. Single-point crossover of 110011 and 001100, cut after 2, book convention.
4. Why can't crossover create a bit missing from every member?
5. n = 10: k = 10 vs k = 2?

*Answers.* 1: 10/20 = 0.5; 2 copies. 2: 2, 5, 10, 20; 6 lies in [5,10) → member 3. 3: C1 = 000011, C2 = 111100. 4: crossover copies each position from a parent; only mutation changes a position. 5: k = 10 fast turnover, can lose the best (unless elitism); k = 2 keeps the top 8.

---

## 4.4 The Travelling Salesman Problem (pp. 133–135)

**Definition.** Cities = nodes, edges labelled with costs; find a cycle containing each city exactly once with least total cost. Usually completely connected (add very expensive edges if not).

**Path representation:** (1, 2, …, N); last city returns to the first.

**Count:** N! orderings ÷ N rotations ÷ 2 directions = **N!/(N × 2) = (N − 1)!/2** (9 cities: 20,160; 5 cities: 12).

**Size (p. 134).** 2^100 = 1,267,650,600,228,229,401,496,703,205,376 ≈ 10^30; paper 0.1 mm folded 100 times = 13.4 billion light years; 100! > 10^157 (158 digits). DP exact: printed "O(2^n))"; NP-hard (Garey & Johnson 1979, printed "Gary"). Fn 9: Lisp is used because it has built-in big integers; long the favourite AI language.

| Record | Size | Method |
|---|---|---|
| German cities (2001) | 15,112 | DFJ cutting planes; 110 processors ≈ 22.6 years on a 500 MHz Alpha |
| Sweden (May 2004) | 24,978 | ≈ 72,500 km, proven optimal |
| circuit board (Mar 2005) | 33,810 | Concorde; 66,048,945 units; ≈ 15.7 CPU years |
| random cities, SLS | 25 million | within 0.3% in 8 CPU days |
| World TSP | 1,904,711 | DIMACS |
| National / VLSI | 28–71,009 (27 problems, 13 unsolved) / 131–744,710 (102 problems) | |

Applications: drilling circuit boards, X-ray crystallography, genome sequencing, VLSI (up to 1.2 million cities). Euclidean TSP: Arora (1998) poly-time (1 + 1/c)-approximation. Cities on a convex polygon → NN optimal.

**Traps.** (N − 1)!/2 symmetric; (N − 1)! asymmetric. TSP grows factorially, SAT exponentially.

**Check.** 6 cities symmetric / asymmetric? *Answer:* 60 / 120.

---

## 4.4.1 Constructive methods (pp. 135–137)

*Our pseudocode for TSP Nearest Neighbour — follows Khemani Fig 4.12 (§4.4.1, p. 135).*

```
TSPNearestNeighbour(startCity)                -- n cities in all
1 tour ← List(startCity)                      -- path representation
2 last ← startCity
3 repeat n − 1 times                          -- one new city per pass
4     last ← NearestAllowedNeighbour(last)    -- closest city not yet in tour
5     tour ← Append(tour, List(last))         -- add it at the end
6 return tour                                 -- the edge back to startCity is implied
```
Caption: NearestAllowedNeighbour picks the nearest unvisited city; the return to startCity is implicit.

Walkthrough: 1–2 start the list; 3 loop n − 1 times (the book loops while an unvisited city exists); 4 nearest *unvisited* ("allowed") city; 5 Append needs two lists, hence List(); 6 return the tour; no choice is ever undone.

- NN: **O(bn)** (b = max degree, n − 1 if complete); most greedy TSP methods O(n²). With triangle inequality (fn 12): ≤ **(⌈log₂ n⌉ + 1)/2 × optimal** (Rosenkrantz et al. 1977). A few long edges at the end. Fig 4.13: near-convex cities plus two outliers.
- **Extend at either end:** grow from whichever end has the nearer city.
- **Nearest insertion:** city nearest to *any* tour city, spliced next to it; ≤ **2 × optimal**.
- **Greedy (edges):** sort edges; add cheapest that keeps degrees ≤ 2 and makes no early cycle; ≤ (1 + log n)/2 "longer than" optimal (Ong & Moore 1984).
- **Savings:** base n_b; start with (n − 1) tours (n_b, n_i, n_b); (n − 2) merges, each removes two edges to n_b and joins the hanging nodes; choose the max saving among the four combinations. Saving s(i,j) = d(b,i) + d(b,j) − d(i,j). Bound twice Greedy's, empirically better. Figs 4.14, 4.15.

**[ours] Traces on the Ex 11 matrix** (AB 70, AC 20, AD 50, AE 60, BC 40, BD 10, BE 30, CD 30, CE 40, DE 70; optimum 150 = A-C-D-B-E-A = A-C-E-B-D-A):

| Method | Trace | Result |
|---|---|---|
| NN from A | A→C(20)→D(30)→B(10)→E(30)→A(60) | 150 (150 from every start) |
| Greedy | BD10 ✓, AC20 ✓, BE30 ✓, CD30 ✓, BC40 ✗, CE40 ✗, AD50 ✗, AE60 ✓ | A-C-D-B-E-A, 150 |
| Savings base A | s(BD)=110, s(BE)=100, s(BC)=50, s(CD)=s(CE)=s(DE)=40; join BD, BE, (BC ✗), CD | A-C-D-B-E-A, 150 |

**[ours] NN failing:** P=0, Q=1, R=−2, S=4 on a line. NN from P: P-Q-R-S-P = 1+3+6+4 = 14; optimal 12 (P-Q-S-R-P); extend-at-either-end gives R-P-Q-S = 12.

**Traps.** NN O(bn); bounds as above (NN needs triangle inequality); Greedy adds edges; NN optimal on convex polygon.

**Check.** 1. NN from E. 2. Why is BC rejected in Greedy? 3. s(C,E) base A.
*Answers.* 1: E-B-D-C-A-E = 150. 2: B already has degree 2. 3: 20 + 60 − 40 = 40.

---

## 4.4.2 Perturbation methods (pp. 138–139)

- **2-city exchange (Fig 4.16):** swap two cities. (2,3,4,1,7,6,5,8,9) exchange 4 and 5 → **(2,3,5,1,7,6,4,8,9)**. ^N C_2 neighbours (36 for N = 9).
- **k-city exchange:** remove 3, reinsert in (3! − 1) = 5 other ways → ^N C_3 × 5 (420 for N = 9). Denser as k grows.
- **2-edge exchange (Fig 4.17):** in (2,3,4,1,7,6,5,8,9) remove **4–1 and 8–9**, add **4–8 and 9–1** → **(2,3,4,8,5,6,7,1,9)** = reverse subsequence 1-7-6-5-8. Only valid way: removing two edges leaves paths 9-2-3-4 and 1-7-6-5-8; pairing 4–9 & 1–8 makes two subtours; 4–1 & 8–9 is the original. Standard name 2-opt. [our layout] length 1007 → 814 (optimal).
```
before: 2-3-4-[1-7-6-5-8]-9      after: 2-3-4-[8-5-6-7-1]-9
```
- Edge exchanges beat city exchanges in experiments; can undo a crossing; can target long edges (p. 139).
- **3-edge exchange (Fig 4.18):** 4 ways. With paths S1 S2 S3 and ′ = reversed: S1 S2′ S3′, S1 S3 S2, S1 S3 S2′, S1 S3′ S2.
- 2-city exchange = special case of **4**-edge exchange. k = n: every permutation a neighbour. VND (Ch 3) can use increasingly dense neighbourhoods.

**Traps.** Reverse the whole slice; counts ^N C_2, ^N C_3 × 5, 4 per edge triple; 2-city = 4-edge.

**In the book.** p. 138 Figs 4.16–4.17; p. 139 Fig 4.18.

**Check.** 1. (1..8), remove 2–3 and 6–7? 2. Number of 2-edge neighbours? 3. Exchange 2 and 9 in (2,3,4,1,7,6,5,8,9): which edges change?
*Answers.* 1: (1,2,6,5,4,3,7,8). 2: N(N − 3)/2 [derived]. 3: (9,3,4,1,7,6,5,8,2); 2 and 9 are adjacent, so only 2–3 and 8–9 are replaced, by 9–3 and 8–2.

---

## 4.4.3 GAs for TSP (pp. 139–143)

Good components in TSP = segments and subtours.

**Naive crossover fails (p. 140):**
```
P1 = (2, 4, 7, 1, 5, 9, 8, 3, 6)   (printed "3.6")
P2 = (4, 5, 7, 2, 6, 8, 1, 9, 3)
C1 = (2, 4, 7, 1 | 6, 8, 1, 9, 3)  1 twice, 5 missing
C2 = (4, 5, 7, 2 | 5, 9, 8, 3, 6)  5 twice, 1 missing
```

**PMX (p. 140), positions 4–7:**

| Step | C1 (segment P1, rest P2) | C2 (segment P2, rest P1) |
|---|---|---|
| segment | (x,x,x,1,5,9,8,x,x) | (x,x,x,2,6,8,1,x,x) |
| mappings | 1↔2, 5↔6, 9↔8, 8↔1 | same |
| direct copies | (4,x,7,1,5,9,8,x,3) | (x,4,7,2,6,8,1,3,x) |
| chains | pos 2: 5→6; pos 8: 9→8→1→2 | pos 1: 2→1→8→9; pos 9: 6→5 |
| result | **(4,6,7,1,5,9,8,2,3)** | **(9,4,7,2,6,8,1,3,5)** ✓ |

**Misprint:** book prints C1 = (4,6,7,1,5,9,8,**6**,3) (6 twice, 2 missing; verified on the page); its text stops the chain at 1 (via 9↔8 and 8↔1), one step early. Keep following the map until the city is not in the child.

**OX (pp. 140–141), book style:** segment first, then the other parent's remaining cities in its order from its start.
- C1: 1,5,9,8 + P2 minus {1,5,9,8} = 4,7,2,6,3 → **(1,5,9,8,4,7,2,6,3)**
- C2: 2,6,8,1 + P1 minus {2,6,8,1} = 4,7,5,9,3 → **(2,6,8,1,4,7,5,9,3)**
- **Usual OX (Davis/OX1):** segment stays in positions 4–7; read other parent from position 8 wrapping, write from position 8 wrapping: C1 = (7,2,6,1,5,9,8,3,4), C2 = (7,5,9,2,6,8,1,3,4). Not a mere rotation of the book's child: as cycles 1-5-9-8-4-7-2-6-3 vs 1-5-9-8-3-4-7-2-6. For the course: the book's version.

**CX (p. 141).** Position i in cycle → P2[i] → its position in P1 = next. C1 takes P1 on the cycle, P2 elsewhere.

| pos | C1 takes P1's | P2 has | at P1 position |
|---|---|---|---|
| 1 | 2 | 4 | 2 |
| 2 | 4 | 5 | 5 |
| 5 | 5 | 6 | 9 |
| 9 | 6 | 3 | 8 |
| 8 | 3 | 9 | 6 |
| 6 | 9 | 8 | 7 |
| 7 | 8 | 1 | 4 |
| 4 | 1 | 2 | 1 = start |

Book: C1 = (2,4,x,1,5,9,8,3,6), C2 = (4,5,x,2,6,8,1,9,3); position 3 is 7 in both → C1 = P1, C2 = P2. (Text "which is C1" means P1.)

Example 2: P3 = (1,…,9), P4 = (3,4,6,5,2,7,9,8,1). Cycle 1→3→6→7→9→1. C3 = (1,x,3,x,x,6,7,x,9) → **(1,4,3,5,2,6,7,8,9)**; C4 = (3,x,6,x,x,7,9,x,1) → **(3,2,6,4,5,7,9,8,1)** ✓ ("from P1/P2" means P3/P4). The book sums CX up as a carefully chosen multipoint crossover.

**Ordinal (pp. 141–142).** R = (A,…,I); index in current R, then delete. Tour C-D-F-E-B-G-I-H-A:

| City | index | L | R after |
|---|---|---|---|
| C | 3 | (3) | A B D E F G H I |
| D | 3 | (3,3) | A B E F G H I |
| F | 4 | (3,3,4) | A B E G H I |
| E | 3 | (3,3,4,3) | A B G H I |
| B | 2 | (…,2) | A G H I |
| G | 2 | (…,2) | A H I |
| I | 3 | (…,3) | A H |
| H | 2 | (…,2) | A |
| A | 1 | **(3,3,4,3,2,2,3,2,1)** | () |

Why any 1-point crossover is valid: 1 ≤ L[i] ≤ n − i + 1 for every code, a positional condition preserved by splicing; any such code decodes to a permutation. [ours] (3,3,4,3|2,2,3,2,1) × (9,8,7,6|5,4,3,2,1) → (3,3,4,3,5,4,3,2,1) = C-D-F-E-I-H-G-B-A and (9,8,7,6,2,2,3,2,1) = I-H-G-F-B-C-E-D-A. Downside [ours]: tails change meaning, so little is inherited.

**Adjacency (pp. 142–143).** Position j = city after j. (4,5,7,2,6,8,1,9,3) → **1-4-2-5-6-8-9-3-7-1**. Not every permutation is a tour: starting with 1 (1→1); (3,x,5,x,1,…) has subcycle 1-3-5-1. 1-point crossover fails.
- **HX:** random start; take the parent's successor with the shorter edge; if it closes a cycle, random city that doesn't.
- **AEX:** alternate parents.
- **SSX:** a run of edges from one parent, then the other; like PMX. All need cycle checks.

[ours] A1 = P1 in adjacency = (5,4,6,7,9,2,1,3,8); A2 = (9,6,4,5,7,8,2,1,3). Rule on block: other parent's successor, else lowest unvisited.

| AEX from | A1 | A2 | turn | go |
|---|---|---|---|---|
| 1 | 5 | 9 | A1 | 5 |
| 5 | 9 | 7 | A2 | 7 |
| 7 | 1 used | 2 | A1 blocked | 2 |
| 2 | 4 | 6 | A2 | 6 |
| 6 | 2 used | 8 | A1 blocked | 8 |
| 8 | 3 | 1 used | A2 blocked | 3 |
| 3 | 6 used | 4 | A1 blocked | 4 |
| 4 | 7 used | 5 used | both | 9 |

Child 1-5-7-2-6-8-3-4-9-1 = adjacency (5,6,4,9,7,8,2,3,1). HX from 5 on our layout: 5-7-1-9-3-4-2-6-8, length 1285 < parents 1971, 1624.

**Summary point (p. 143).** Shortest segments need not add up to a valid tour; if they did, greedy would work.

**Traps.** PMX: chain until free. OX book: segment first. CX may return parents. Ordinal: index in shrinking R; last entry 1. Adjacency: follow pointers from 1.

**In the book.** p. 140 fix C1 (6 → 2) and "3.6" → "3, 6"; p. 141 "C1" → P1, "P1/P2" → P3/P4.

**Check.** 1. Ordinal of A-…-I and I-…-A. 2. Decode (2,2,1,1), R = (A,B,C,D). 3. Decode adjacency (3,1,4,2). 4. Is (2,1,4,3) a tour? 5. PMX P3/P4 positions 3–5, P3's segment.
*Answers.* 1: (1,…,1), (9,8,…,1). 2: B-C-A-D. 3: 1-3-4-2, valid. 4: no (1-2-1). 5: mappings 3↔6, 4↔5, 5↔2; child (6,2,3,4,5,7,9,8,1).

---

## Boxes 4.1–4.2 (pp. 143–149) [beyond the weekly syllabus]

### Box 4.1 · A Note on Innovation and Creativity (pp. 143–146)

**Problem.** Nature had ~3.5 billion years (species count unknown: 3 to 100 million); unconstrained GAs are too slow for our problems (Grand 1998; Goldberg 2002), so GAs need more structure.

**Competent GA (Goldberg 2002):** solves hard problems quickly, accurately, reliably: near-global solutions in time polynomial in the number of decision variables, with high probability, for **nearly decomposable** problems (Simon 1969: strong interaction inside sub-problems, weak between them).

| Hardness feature (Goldberg) | Meaning / why it hurts [ours] |
|---|---|
| large subsolutions discovered whole | half-right blocks earn nothing; selection can't reward progress |
| badly scaled subsolutions | big contributors dominate selection; small ones drift |
| many local optima | population converges on a wrong peak |
| high subsolution interaction | parts can't be improved separately |
| external noise / stochasticity | selection rewards luck |

**Building Blocks (BB):** competent GA decomposes, finds sub-solutions, combines them; explicitly **finds and preserves BBs** (unlike Fig 4.9). Fn 13: the vertebra, found late (Cambrian, ~530 Mya). Designing fast GAs is still more art than science.

**Recombination + selection = the only known route to creativity:**

| Source | Point | GA step |
|---|---|---|
| Hadamard 1954 | invention = combining ideas, not chance | recombination |
| Valéry | invention takes two: one combines, one chooses | both |
| Carson 2003 (Harvard) | **latent inhibition** = filtering out irrelevant input; low LI → more mental elements → creativity if intelligent and good working memory, else risk of disorder | big varied pool |
| Begley 2005 | minimum intelligence needed; need sufficient supply of elements | material + selector |
| Simonton 2004 | creativity = Darwinian variation + selection | both |
| Pauling | lots of ideas, throw away the bad | both |
| Poincaré | ideas collided until pairs interlocked into stable combinations | recombination |
| Einstein | combinatory play | recombination |
| Ludwig 1995 (~1000 biographies) | mental illness: composers 60%, visual artists 73%, playwrights 74%, novelists 77%, poets 87%; scientists/politicians/architects/business ~20% | madness–creativity link |

Conclusion: the brain's pathways and flexible connectivity decide which thoughts mate.

**Limits of GAs (p. 146):** fixed-length strings, fixed schema (exceptions: variable length; trees, Koza 1992); no integrated representation across problems; Ch 15 memory-based agents also fixed-schema; so no long-distance cross-connections; changes stay within a species, so to speak. Needed: common pool of diverse ideas + ability to combine + ability to recognise good ones.

```
pool of ideas (population) --> combine (crossover) --> choose (fitness) --+
        ^-----------------------------------------------------------------+
```
**Check.** 1. Competent vs Fig 4.9 GA? 2. Map Valéry onto Fig 4.9. 3. Why no long-distance leaps? 4. Latent inhibition?
*Answers.* 1: finds and preserves building blocks; polynomial time w.h.p. 2: combine = crossover/mutation (l. 6–8); choose = selection (l. 4–5) + replacement (l. 9–10). 3: each system's fixed representation; no common pool. 4: ignoring seemingly irrelevant input; low LI floods the mind, useful only if one can handle it.

### Box 4.2 · Swarms in the Semiosphere (pp. 146–149)

**Emergent systems:** simple parts *can* come together into complex systems because their behaviours mesh (fn 14: can, not will; selection decides). Examples: ant colonies, brains.

| Term | Meaning |
|---|---|
| semiosis, sign process | something comes to signify something else to a receiver (any system that a sign can alert) |
| (bio)semiotics | study of signs / of living systems as sign processes (Hoffmeyer) |
| semiosphere (Lotman 1990) | world of meaning: sounds, odours, movements, colours, electric fields, chemicals, touch |
| Umwelt (von Uexküll) | a creature's subjective universe; perception + action make objects meaning-carriers; each population occupies a semiotic niche |
| semetic interaction (semeion = sign, etos = habit) | wherever there is a habit, some organism will treat it as a sign |

Signs everywhere: termites/ants; mammals mark territory; human language; teams (football). Swarms of simpler entities form more complex systems; we ourselves are semiospheres binding our cells.

**Grassé's termites (p. 148):**

| Stage | Sign | Habit | Result |
|---|---|---|---|
| 1 | — | wander, drop pellets on raised spots | small heaps |
| 2 | heap | build on top | columns (species-specific height) |
| 3 | column with neighbours nearby (lone column ignored) | build sloping towards neighbour | arches → nest |

Looks designed → Dawkins' *Blind Watchmaker*. **Heredity** = semiotic survival: message in the fertilised egg's genome = **vertical** semiotic system; communication across ecological space = **horizontal** system. Hierarchies: similar members, different roles (company staff; body organs with the same genetic code). Hoffmeyer's bottom-up, swarm view of body and mind: semiosis as the basic principle of life, up to thoughts and language.

**Why it matters:** GA = vertical sharing (genes); ACO = horizontal sharing through traces in the environment (pheromone ≈ termite heaps). [ours] Modern name: stigmergy (Grassé's word; not in the book).

**Check.** 1. Semetic interaction + termite example. 2. GA vs ACO: vertical or horizontal? 3. Fn 14? *Answers.* 1: habit → sign; heaps release building, nearby columns release arches. 2: GA vertical, ACO horizontal. 3: parts can, not will, come together; selection decides persistence.

---

## 4.5 Neural Networks (pp. 149–154) [beyond the weekly syllabus; learning is Ch 18]

**Pp. 149–150.** Life forms are colonies of cells in symbiotic equilibrium; with complexity comes awareness and a notion of self. Mind–body: Indian dualism — Gotama (6th c. BCE), Vatsyayana (2nd c. BCE), Vacaspati Misra (9th c. CE), Madhusadana Sarasvati (16th c. CE) (Chakrabarti 1999); Europe — Hobbes, Descartes (printed "16th century"; really 17th), Hume (18th) (Haugeland 1985). **Idealism**: all is mind, matter illusion. **Materialism**: all is matter, mind a construct of the brain. Book: thinking emerges in the brain; Minsky 1986 (society of simple faculties). Fn 16: CE/BCE = AD/BC, no year zero.

Brain: perhaps the most complex piece of matter in the universe (Ramachandran 2003); 10–100 billion neurons.

**Neuron (Fig 4.19, p. 151):** soma (nucleus; plasma membrane with gate proteins, ion channels driven by voltage or chemistry), dendrites (dendritic tree, inputs), axon (output; often thousands of times the soma's diameter; myelin sheath insulates), synapses (electrical and chemical; on dendrites or soma). Inputs arrive as spikes. Types: **afferent** (sensory, in), **efferent** (motor, out), **interneurons** (connect to each other; the brain).

```
y   = f(x1, …, xn)            (4.2)  Fig 4.20
y_i = φ(Σ_k w_ki x_k)         (4.3)  x_k from neuron k; w_ki weight k→i ("weighted average" = really a weighted SUM)
y_i = φ(Σ_k w_ki x_k + b)     (4.4)  b = bias
φ(x) = 1 if x ≥ 0; 0 if x < 0 (4.5)  threshold / Heaviside / McCulloch–Pitts 1943
φ(x) = 1/(1 + e^(−ax))        (4.6)  sigmoid; a = slope (like 1/T in Fig 4.6)
```
```
x1 --w1i--\
x2 --w2i---> [ Σ + b ] --s--> [ φ ] --> y_i      (stage 1 weighted sum, stage 2 activation)
xn --wni--/
```
**Bias:** fires iff Σ w x ≥ −b, so −b is the threshold. Positive weight = excitatory, negative = inhibitory [ours].

**Gates [ours, script-checked]:**

| Gate | w | b | sums (00, 01, 10, 11) | out |
|---|---|---|---|---|
| AND | (1,1) | −1.5 | −1.5, −0.5, −0.5, 0.5 | 0,0,0,1 |
| OR | (1,1) | −0.5 | −0.5, 0.5, 0.5, 1.5 | 0,1,1,1 |
| NAND | (−1,−1) | 1.5 | 1.5, 0.5, 0.5, −0.5 | 1,1,1,0 |
| NOT | (−1) | 0.5 | 0.5, −0.5 | 1,0 |

Sigmoid a = 2 for AND's sums: 0.047, 0.269, 0.269, 0.731.

**Why nonlinear / why networks [ours]:** one threshold unit = one straight line; XOR's 1s and 0s lie on opposite diagonals → impossible (grid search of 15,625 settings: none). Two layers: OR and NAND → AND gives 0,1,1,0 (hidden values (0,1),(1,1),(1,1),(1,0)). Linear φ would collapse any number of layers into one linear map.

| x | −2 | −1 | 0 | 1 | 2 |
|---|---|---|---|---|---|
| a = 1 | 0.119 | 0.269 | 0.5 | 0.731 | 0.881 |
| a = 2 | 0.018 | 0.119 | 0.5 | 0.881 | 0.982 |
| a = 5 | 0.000 | 0.007 | 0.5 | 0.993 | 1.000 |

Beyond scope (p. 153): temporal (burst) neuron models.

**Main point (pp. 153–154):** topology + weights decide what the network thinks; weights are **learnt** from training data (Ch 18). Newborn brain over-connected, pruned/strengthened by training; plastic (blind Braille readers use the visual cortex). Brain = complex system from many simple elements.

**Not in Ch 4 — preview of Ch 18 [ours]:** perceptron rule w ← w + η(t − y)x, b ← b + η(t − y). Learning OR, w = (0,0), b = 0, η = 1:

| Epoch | input → sum → y (t) | err | w, b after |
|---|---|---|---|
| 1 | (0,0) → 0 → 1 (0) | −1 | (0,0), −1 |
| 1 | (0,1) → −1 → 0 (1) | +1 | (0,1), 0 |
| 1 | (1,0) → 0 → 1; (1,1) → 1 → 1 | 0 | (0,1), 0 |
| 2 | (0,0) → 0 → 1 (0) | −1 | (0,1), −1 |
| 2 | (1,0) → −1 → 0 (1) | +1 | (1,1), 0 |
| 3 | (0,0) → 0 → 1 (0) | −1 | (1,1), −1 |
| 4 | all correct | 0 | (1,1), −1 = OR |

Backpropagation (multi-layer) needs a smooth φ such as the sigmoid. Both in Ch 18.

**Traps.** φ = 1 at x ≥ 0. 4.3 no bias, 4.4 bias. Weighted sum, not average. Afferent in, efferent out, interneurons = brain. No learning rules in Ch 4. **In the book.** pp. 151–153.
**Check.** 1. w = (2,−1), b = −1: outputs for (1,1), (1,0)? 2. Effect of large a; φ(0)? 3. Which neurons go to muscles; which form the brain? 4. Majority of 3 inputs: w, b? 5. Why no single-unit XOR? 6. Perceptron step from zero, input (1,1), t = 0?
*Answers.* 1: 1, 1 ((0,1) → 0). 2: approaches a step; φ(0) = 0.5. 3: efferent; interneurons. 4: (1,1,1), −1.5. 5: one line can't separate the diagonals; OR + NAND → AND works. 6: y = 1, err −1 → w = (−1,−1), b = −1.

---

## 4.6 Emergent Systems (pp. 154–158)

**Game of Life rules (p. 154):** 8 neighbours. (1) live cell survives iff 2 or 3 live neighbours (else loneliness/overcrowding); (2) dead cell born iff exactly 3. Applied **simultaneously**: a cellular automaton. Patterns: R-pentomino (F-pentomino), glider, guns (fn 18).

**Glider hand trace** (■ = alive; numbers = neighbour counts, gen 0):
```
0  1  1  1  0
0  1  ■1 2  1
1  3  5  ■3 2
1  ■1 ■3 ■2 2
1  2  3  2  1
gen 1 (rows 3–5, cols 2–4):  ■ . ■ / . ■ ■ / . ■ .
```
After 4 generations: same shape, one down and one right (Fig 4.21). Motion is an illusion (wave; orographic cloud; fn 19 Lincoln's axe).

**Sims (1994):** simulated 3-D physics; fitness for swimming, walking, jumping, following. Genotype = **directed graph** (nodes = rigid parts, connections = placement); recurrent links (Fig 4.22); phenotype = rigid parts, joints, muscles; distributed neural control with sensors, effectors, central neurons; local controllers replicated per part. Fig 4.23 walkers. Theme: give building blocks, let recombination + selection work.

**More of §4.6 [beyond the weekly syllabus].** Glider gens 0–4 (script; # live), moving down-right:
```
gen 0      gen 1      gen 2      gen 3      gen 4
. # . .    . . . .    . . . .    . . . .    . . . .
. . # .    # . # .    . . # .    . # . .    . . # .
# # # .    . # # .    # . # .    . . # #    . . . #
. . . .    . # . .    . # # .    . # # .    . # # #
```
[standard names, not the book's] still life (block), oscillator (blinker), spaceship (glider), gun. Fn 19: our atoms are replaced, the self persists (Lincoln's axe). Sims details: start population random / handcrafted / from other runs; node = part dimensions + joint type; connection = position, orientation, scale, reflection; brain = dynamical system with internal state (more than reactive); sensors = positions of body parts, contact, light; central neurons synchronise; circuitry replicated with parts (local controllers). Fn 20: Hoffmeyer's brain spread through the body; fingers remember passwords. Pp. 157–158: master-craftsman belief → Darwin, Dawkins; Hoffmeyer: two billion years for the eukaryotic cell; then building blocks → explosion of forms. Bridge to ACO: GAs pass information between generations; many species share it within a generation (semiotic, horizontal).
**More check.** 3. Glider period and shift? 4. Sims: varied / built / scored? 5. Live cell with 4, dead cell with 2? *Answers.* 3: 4 generations, one down one right. 4: graphs varied; phenotypes simulated; fitness for swim/walk/jump/follow. 5: dies; stays dead.

**Traps.** 8 neighbours; survive 2–3, birth 3; simultaneous; Sims' genotype = graph.
**Check.** 1. Blinker next gen? 2. 2×2 block? *Answers.* 1: vertical line (period 2). 2: unchanged (still life).

---

## 4.7 Ant Colony Optimization (pp. 158–162)

Ants find shortest nest–food paths with pheromone (Goss 1989; Beckers 1992). Two-ant thought experiment: food trail reinforced on return → more ants → stronger; trails dry up → all activity on the food trail. Obstacle (Fig 4.24): shorter detour rejoins sooner and wins.

**Distributed memory.** Experience is stored in the environment. Ants read (prefer strong edges) and write (deposit). Positive feedback = exploitation; evaporation = forgetting, keeps exploration alive and erases outdated trails.

ACO (Dorigo 2004): each move influenced by heuristic preference and pheromone. TSP-ACO (Colorni 1991): after building tours, each ant deposits pheromone on its edges inversely proportional to tour cost.

**Eqs 4.7–4.9 (p. 160):**
```
τ_ij(t + n) = (1 − ρ) τ_ij(t) + Δτ_ij(t, t + n)                (4.7)
Δτ_ij(t, t + n) = Σ_{k=1}^{m} Δτ^k_ij(t, t + n)                (4.8)
Δτ^k_ij(t, t + n) = Q / L_k  if ant k travels on segment i − j
                  = 0        otherwise                          (4.9)
```
0 ≤ ρ ≤ 1 evaporation coefficient; Q constant; L_k ant k's tour cost; τ_ij(0) = Δ (text prints t_ij).

[ours] τ_AC = 0.5, ρ = 0.2, Q = 100, ants with costs 150, 190: 0.4 + (0.667 + 0.526) = **1.593**; unused edge 0.5 → 0.4.

*Our pseudocode for TSP Ant Colony Optimization — follows Khemani Fig 4.25 (§4.7, p. 160).*

```
TSPACO(m)                                         -- m ants, n cities
1 τ_ij ← Δ on every edge i–j                      -- the same small positive amount
2 bestTour ← none
3 repeat                                          -- one round: every ant builds a full tour
4     each ant k = 1 … m builds a tour city by city, choosing every next city by Eq 4.10
5     if this round's shortest tour beats bestTour then bestTour ← it
6     update every τ_ij by Eqs 4.7–4.9: evaporate by (1 − ρ), add Q/L_k for each ant k that used i–j
7 until a stopping rule fixed in advance holds
8 return bestTour
```
Line 1: no experience yet, Δ > 0 (needed with the product rule). Line 4: probabilistic moves via Eq 4.10, tabu list. Line 5: best so far. Line 6: Eqs 4.7–4.9 once per round, after all ants finish.

**Eq 4.10 as printed (p. 161):**
```
            [ τ_ij(t)^α + [η_ij]^β ]
P^k_ij(t) = ─────────────────────────────────────    if j ∈ allowed_k(t)
            Σ_{h∈allowed_k(t)} ([τ_ih(t)]^α + [η_ih]^β)
          = 0                                         otherwise      (4.10)
allowed_k(t) = { j | j ∉ tabu_k(t) };  η_ij = 1/distance(city_i, city_j) = visibility
```
**Printed "+" (verified on the page); standard Ant System uses the product τ^α · η^β.** Product intended: sum mixes incompatible scales; Δ > 0 initialisation only matters for a product; the text says both factors govern the move. Assignments and exam: use the product unless the question prints the sum; if no option matches, try the sum.

[ours] Ant at A, tabu {B, A}, allowed C, D, E; τ = 0.5, 1.0, 0.2; d = 20, 50, 60; α = β = 1.
- Product: 0.025, 0.020, 0.00333 → P = **0.517, 0.414, 0.069** (C most likely).
- Printed sum: 0.550, 1.020, 0.217 → P = 0.308, 0.571, 0.121 (D most likely).

| | GA | ACO | SA |
|---|---|---|---|
| population | the solutions | agents constructing solutions (not coded) | one solution |
| sharing | inheritance | common pheromone pool | none |
| move | selection/crossover/mutation | weighs **all** allowed neighbours | **one** random neighbour, accept by ΔE, T |

ACO = parallel randomised search converging by learning (p. 161); simple ants, complexity from terrain (Minsky); good for the colony, not each ant (fn 21 market economy).

**Traps.** Update after all m ants finish; evaporate by (1 − ρ); deposit Q/L_k only on used edges; η = 1/d; tabu → 0; SA one neighbour vs ACO all.
**In the book.** p. 159 Fig 4.24; p. 160 Eqs 4.7–4.9, Fig 4.25; p. 161 Eq 4.10.
**Check.** 1. τ = 2, ρ = 0.5, Q = 10, costs 20, 25, 50? 2. ρ = 0.1: rounds unused until below half? 3. Product, α = 1, β = 2, τ = (1,1), d = (1,2)?
*Answers.* 1: 1 + 1.1 = 2.1. 2: 7 (0.9^7 = 0.478). 3: 0.8, 0.2.

---

## 4.8 Discussion (pp. 162–164)

| Method | exploit/explore | book |
|---|---|---|
| Hill Climbing | exploit | faith in the heuristic; stuck on local optima |
| Random Walk | explore | walks past local optima |
| SA | explore early, exploit late | one neighbour; bad moves possible |
| GA | selection exploits; crossover/mutation explore | mix genes of fit parents |
| ACO | pheromone exploits; probability explores | hard-wired experience sharing |

No method is foolproof (p. 163) → hybrids: seed GA with IHC; HC/SA on GA members; improve ACO solutions. Humans share knowledge via language; still on the OPEN list of humankind. Thesis: hard problems need good heuristics or shared experience — knowledge. Ch 5: methods that guarantee optimality. Further reading: Hoos & Stützle 2005; Michalewicz & Fogel 2004; Goldberg 1989, 2002; Dorigo 2004; Hassoun 1996; Yegnanarayana 1999.

**Traps.** SA one neighbour, ACO all weighted, HC all best. No guarantees. **Check.** 1. Three hybrids? 2. Order HC, RW, SA high T, SA low T. *Answers.* 1: as above. 2: exploit end HC, SA low T; explore end RW, SA high T.

**§4.8 paragraph by paragraph [beyond the weekly syllabus].**
```
exploit <---HC---SA(low T)------GA------ACO------SA(high T)---RW---> explore   [ours, qualitative]
```
| Page | Point |
|---|---|
| 161–162 | ant strategy hard-wired, good for the colony; human brains serve their owner (fn 21 market economy), secondary goals; language, reasoning; knowledge in later chapters |
| 162 | spaces too big; BestFirst runs out of memory; HC trusts h, sticks; RW ignores h, walks past local optima |
| 162 | SA: one neighbour, probability grows with gain; early exploration irrespective of gain or loss; later exploitation |
| 162–163 | GA: creatures as programs in genes; fittest mate (fn 22 beauty = survivability); children may beat both parents |
| 163 | none foolproof → hybrids |
| 163 | ACO: hard-wired, inflexible sharing; humans share knowledge cumulatively (fables, facts, stories, textbooks); catastrophe-avoidance still on humankind's OPEN list |
| 163–164 | emergent systems: brains, colonies, institutes, companies, departments; notes vs a melody |
| 164 | thesis: knowledge (heuristics or shared experience) beats the combinatorial explosion; Ch 5 guarantees optimality |

**More check.** 3. Which methods borrow the random walk's virtue? 4. Thesis? *Answers.* 3: SA, GA (mutation/crossover), ACO (probabilistic choice), each controlled by exploitation. 4: as in the last row.

---

## Chapter in one page
1. Population + information sharing. 2. GA: proportional selection (with replacement) → crossover → rare mutation → replace k weakest; pop 1 + mutation = RW/SA. 3. TSP: (N − 1)!/2 tours; NN O(bn) ≤ (⌈log₂n⌉+1)/2; insertion ≤ 2; Greedy; Savings; 2-city, 2-edge (= reversal), 3-edge (4 ways). 4. TSP crossovers: PMX, OX (book: segment first), CX; ordinal (any 1-point valid); adjacency (HX, AEX, SSX, need cycle checks). 5. Emergence: neurons, Life (2–3 survive, 3 born), Sims. 6. ACO: probabilistic construction, evaporate (1 − ρ), deposit Q/L_k. 7. Balance exploration/exploitation; knowledge beats the combinatorial explosion.

## Properties
| Algorithm | Complete/optimal | Time | Space | Remarks |
|---|---|---|---|---|
| GA | no/no | gens × pop | n | converges, loses variety |
| NN tour | tour/no | O(bn) | tour | ≤ (⌈log₂n⌉+1)/2 (triangle ineq.); optimal on convex polygon |
| Nearest insertion | tour/no | – | – | ≤ 2× |
| Greedy | tour/no | – | – | ≤ (1 + log n)/2 |
| Savings | tour/no | n − 2 merges | – | twice Greedy's bound; better in practice |
| DP | yes/yes | printed O(2^n) | – | |
| 2-/k-city exchange | neighbourhoods | ^N C_2; ^N C_3·5 | – | |
| 2-/3-edge exchange | neighbourhoods | 1 per pair; 4 per triple | – | better than city exchange |
| ACO | no/no | rounds × m × n | n² pheromone + m tours | learning |

## Khemani vs R&N
| Topic | Khemani | Usual |
|---|---|---|
| GA replacement | k weakest by k strongest | full replacement |
| crossover labels | C1 = head P2 + tail P1 | head x + tail y |
| OX | segment first, filler from other parent's start | segment in place, read/write from 2nd cut |
| 2-edge exchange | name | 2-opt |
| ACO rule | printed τ^α + η^β | τ^α · η^β |
| SA (recap) | sigmoid | Metropolis |

## Misprints (pp. 127–167)
| Page | Printed | Meant | Sure | Verified |
|---|---|---|---|---|
| 140 | PMX C1 (4,6,7,1,5,9,8,6,3); text "1 (from (9↔8),(8↔1))" | (4,6,7,1,5,9,8,2,3) | certain | verified on the page; derived by script |
| 140–141 | "3.6" | 3, 6 | certain | verified on the page |
| 140–141 | OX segment first | book convention; not a rotation of usual OX | certain | derived by script |
| 141 | "which is C1" | P1 | high | verified on the page |
| 141 | "from P1 / from P2" | P3 / P4 | high | verified on the page |
| 134 | "O(2^n))", "Gary" | stray ")"; Garey | certain | verified on the page |
| 137 | "(1 + log(n))/2 longer than" | ratio; base unstated | medium | verified on the page |
| 161 | Eq 4.10 "+" | product | "+" certain | verified on the page |
| 160 | "t ÷ n" glyph; t_ij in text | +; τ_ij | certain | verified on the page |
| 161 | malformed ∉ | ∉ | high | verified on the page |
| 161 | "constant amount of solution" | pheromone | high | verified on the page |
| 165 | Ex 12 σ(t) | τ(t) | high | verified on the page |
| 150 | Hobbes, Descartes "16th century" | 17th (Hobbes 1588–1679, Descartes 1596–1650) | high | verified on the page; dates are general knowledge |
| 150 | "Madhusadana" | Madhusūdana | medium | verified on the page |
| 152 | Eq 4.3 "weighted average" | weighted sum | certain | verified on the page |

## Exercises guide (pp. 164–165; Ex 2–3 in full in the Week 3 notes, week-03-heuristic-search.html)
- **Ex 1** exploitation vs exploration. [derived] use information vs try what it does not recommend; HC exploit, RW explore, SA slides, GA selection vs mutation/crossover, ACO pheromone vs probability.
- **Ex 2** [derived] SA (Fig 4.7): one random neighbour, accepted with P = 1/(1 + e^(−ΔE/T)), T lowered by a cooling function, best node kept. Prefer it with many local optima or huge/infinite neighbourhoods. High T → P ≈ 0.5 (random walk); low T → HC.
- **Ex 3** [derived] SA beats HC on rugged landscapes (worse moves early let it escape local optima). Prefer HC for single-peaked/smooth landscapes, a very good heuristic, or very little time; no schedule to tune.
- **Ex 4** IHC vs SA vs GA on k-SAT: programming; equal evaluation budget; bit strings.
- **Ex 5** GA motivation/strategy; good when solutions decompose into combinable parts, encoding suits crossover, many local optima.
- **Ex 6** population size; HC-seeded population: better start, watch diversity.
- **Ex 7** [derived] No tour is missing: (n − 1)! directed tours; path uses n! permutations (n each), adjacency exactly (n − 1)! valid ones (one each). Enumerated: 6, 24, 120 for n = 4, 5, 6.
- **Ex 8** [derived] remove H–G, F–C, E–D of DHGBFCAE: S1 = DH, S2 = GBF, S3 = CAE → DHFBGEAC, DHCAEGBF, DHCAEFBG, DHEACGBF. Count: book's way C(8,3) × 4 = 224; exact distinct with all three edges new = 96 (16 × 4 + 32 × 1 + 8 × 0); 116 including 2-edge-type.
- **Ex 9** [derived, cut 4–7] OX book: DEBAGIHFC / IDBHFCEAG; OX usual: GIHDEBAFC / CEAIDBHGF; PMX: IHGDEBAFC / FECIDBHAG; CX (cycle 1,5,4,2,7,8): FIGDEBAHC / EACIDBHFG.
- **Ex 10** [derived] (6,8,3,3,3,2,1,2,1) and (5,1,5,6,3,1,3,2,1).
- **Ex 11** [derived] two cheapest allowed edges per city (DE forced, AC banned): A 110, B 40, C 70, D 80, E 100 → 400/2 = **200**; feasible tours A-B-C-D-E-A and A-B-C-E-D-A both 270. Estimator must not overestimate; tight; cheap.
- **Ex 12** [derived] changes only at round end (t + N): Δ = −ρσ + Σ_{ants on edge} Q/L_k; up iff ΣQ/L_k > ρσ; unused → (1 − ρ)σ.
- **Ex 13** look-up (book: 10–100 billion neurons). **Ex 14** reading: Ant Fugue.

## Web resources (opened 27 Nov 2026)
- NPTEL 106106226: https://nptel.ac.in/courses/106106226
- Crossover (evolutionary algorithm): https://en.wikipedia.org/wiki/Crossover_(evolutionary_algorithm)
- Fitness proportionate selection: https://en.wikipedia.org/wiki/Fitness_proportionate_selection
- 2-opt: https://en.wikipedia.org/wiki/2-opt
- ACO algorithms: https://en.wikipedia.org/wiki/Ant_colony_optimization_algorithms
- Conway's Game of Life: https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life
- Karl Sims, Evolved Virtual Creatures: https://www.karlsims.com/evolved-virtual-creatures.html
- Artificial neuron (§4.5): https://en.wikipedia.org/wiki/Artificial_neuron
- Biosemiotics (Box 4.2): https://en.wikipedia.org/wiki/Biosemiotics
- Stigmergy (Box 4.2, termites): https://en.wikipedia.org/wiki/Stigmergy

## Glossary
Adjacency repr. (p. 142) · AEX/HX/SSX (p. 143) · Building block (p. 144) · Cellular automaton (p. 154) · Crossover (pp. 130–131) · CX/OX/PMX (pp. 140–141) · Elitism (p. 130) · Emergent system (Box 4.2) · ρ evaporation (p. 160) · Exploitation/exploration (pp. 121, 162) · Fitness function (p. 130) · Genotype/phenotype (pp. 129–130) · k-city/k-edge exchange (pp. 138–139) · Mutation (p. 131) · Ordinal repr. (p. 142) · Path repr. (p. 133) · Pheromone τ (p. 160) · Savings (p. 136) · Selection (p. 130) · Semetic interaction (p. 148) · Tabu_k (p. 161) · Visibility η = 1/d (p. 161) · Activation function φ (p. 152) · Afferent/efferent/interneuron (pp. 151–152) · Artificial life (p. 154) · Axon/dendrite/soma/synapse/myelin (p. 151) · Bias b: −b = threshold (p. 152) · Biosemiotics (p. 147) · Competent GA (pp. 143–144) · Glider/R-pentomino/gun (p. 154) · Latent inhibition (p. 144) · McCulloch–Pitts neuron (p. 153) · Nearly decomposable (p. 144) · Semiosphere/Umwelt (pp. 147–149) · Sigmoid (p. 153) · Threshold/Heaviside (p. 153) · Vertical/horizontal semiotic system (p. 148)

---

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book.
