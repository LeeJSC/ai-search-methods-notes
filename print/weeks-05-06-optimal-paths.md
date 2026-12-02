# Weeks 5–6: Optimal Paths — Khemani Ch 5, pp. 168–213 (printable notes)

**Thesis.** Rank candidates by **what they have cost so far** plus **an estimate of what is left that never overestimates**; then spend the rest of the chapter getting the same guarantee in **less memory**.

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Page numbers follow the digital edition; section and figure numbers are the reliable reference. All pseudocode is our own, written to follow the book's figures (our line numbers; the book's are given where useful). Every trace was re-run by script. "ours" marks material not in the book. Interactive version with the A* stepper: [weeks-05-06-optimal-paths.html](../weeks-05-06-optimal-paths.html). Pseudocode Toolkit: [toolkit.html](../toolkit.html).

**How to use.** Read each section top to bottom; work the questions marked **Q** before reading the answers collected at the end of the section. Traps are marked **[Common traps]**; pointers into the book **[In the book]**.

**Contents.** Map of the chapter · Intro (p. 168) · 0½ Pseudocode notation · 5.1 British Museum · 5.2 Branch & Bound · 5.3 Refinement search, TSP · 5.4 Dijkstra · 5.5 A* · 5.6 Admissibility L1–L6 · 5.6.1 Monotone property, L7 · 5.6.2 Performance, Weighted A* · 5.7 IDA* · 5.8 RBFS · Box 5.1 · 5.9 DCFS, SMGS · 5.10 BFHS, Beam, DCBS, BSS · 5.11 DCBSS · 5.12 Discussion / chapter in one page · Properties · Khemani vs R&N · Misprints · Exercises · Web · Glossary

---

## Map of the chapter — One question, asked twice

The first half (§5.1–§5.6) asks: **how do we guarantee the cheapest path?** Each algorithm repairs a weakness of the one before it. The second half (§5.7–§5.11) asks: **A* guarantees it, but it runs out of memory, so how do we keep the guarantee with less memory?** Every answer in the second half buys memory with extra time.

- **British Museum** — look at everything — Optimal, but hopeless cost. p. 168

- **Branch & Bound** — extend the cheapest partial path (g) — Optimal. Blind (no direction), duplicates. pp. 169–177

- **Dijkstra** — cheapest first, one copy per node — Still blind, needs the whole graph. pp. 178–179

- **A*** — f = g + h, h ≤ h* — Optimal and directed. Weakness: memory. pp. 179–193

- **IDA*, RBFS** — linear space — Re-expand nodes, bad on graphs. pp. 193–196

- **DCFS, SMGS** — prune CLOSED — For grid-like spaces (sequence alignment). pp. 196–202

- **BFHS, Beam, DCBS, BSS** — prune OPEN — For exponential spaces. pp. 202–206

- **DCBSS** — 4w nodes + beam stack — Complete, admissible, almost constant space. pp. 206–208

**[Notation used throughout (pp. 179–181)]**

| Symbol | Meaning | Known while searching? |
|---|---|---|
| k(m, n) | cost of the move (edge) from m to n. Fig 5.2 writes K(m, n). | yes |
| g(n) | cost of the best path from S to n *found so far* ("looks behind") | yes |
| g*(n) | cost of the cheapest path from S to n | no |
| h(n) | estimated cost from n to the goal ("looks ahead") | yes |
| h*(n) | true cheapest cost from n to the goal | no |
| f(n) = g(n) + h(n) | estimated cost of the best S-to-G path that passes through n | yes |
| f*(n) = g*(n) + h*(n) | true cost of the best S-to-G path through n | no |
| f*(S) | the optimal solution cost (Russell & Norvig write C*) | no |

Two facts to keep in mind: g(n) ≥ g*(n) always (you may not have found the best route yet), and A* needs h(n) ≤ h*(n) (the estimate is a lower bound).

---

## Chapter introduction · p. 168 — From "find a solution fast" to "find the best solution"

**What changes.** In Chapters 2–4 the heuristic was there to make the *search* quick. Here the concern is the cost of *carrying out* the solution: a mission to Mars, or an assembly sequence that a factory will run thousands of times. When a plan is executed often, a slightly better plan is worth a lot of extra search.

**Why "number of moves" stops working.** Moves now have different costs. Khemani's example: one taxi ride is one move, but it can cost more than a journey with two bus changes. So each move gets a cost, and the quantity we minimise is the total cost. Optimisation people call it the **objective function**.

**The new demand.** Chapter 4 was content with *good* solutions found in reasonable time. Chapter 5 wants methods that **guarantee** the least-cost solution, while searching as little of the space as possible.

Footnote 1 (p. 213) adds a joke with a point: objectives change over time. Kitchen design once minimised walking; today you might want more of it, for exercise.

---

## Section 0½ · Reading this chapter's pseudocode — Every operation and notation in Figs 5.1–5.20

The pseudocode on this page is our own, written to follow the book's Figs 5.1, 5.2, 5.7, 5.9, 5.14 and 5.20 (same logic, our wording and line numbers; where it helps we give the book's line number too). It and the book's figures use the operations below. Each is explained again, in place, where it first appears; the links go to the shared Pseudocode Toolkit page.

| Operation or notation | What it does | Tiny example | Toolkit |
|---|---|---|---|
| x ← e | Assignment: evaluate e, store it in x | cost(start) ← 0 | [#notation] |
| while … do, repeat … until, for each m ∈ X do | Loops: test first / test after the body / once for every member of X | for each m ∈ (A B C) | [#notation] |
| { }, ∈, ∉, AND | Empty set; membership; non-membership; both conditions true | m ∉ open AND m ∉ closed = "m is new" | [#sets] |
| (start, NIL, 0) | B&B's OPEN entry: a triple (node, parent, cost); NIL = no parent | (S, NIL, 0) | [#pairs] |
| Empty(open) | True when the list has no members | Empty(( )) = TRUE | [#op-null] |
| take the cheapest entry off OPEN (B&B: lowest cost; A*: lowest f) | OPEN used as a priority queue: take out the entry with the smallest cost (B&B) or f (A*); ties need a rule | OPEN = (A 10, B 9) → pick B | [#priority-queue] |
| Head(n) | First element of a list; for a triple, the node itself | Head((A S 3)) = A | [#op-head] |
| GoalTest(n) | Is n a goal? In this book it is applied when n is **picked** | GoalTest(G) = TRUE | [#op-goaltest] |
| MoveGen(n) | The neighbours (successors) of n | MoveGen(S) = (A B C) | [#op-movegen] |
| ReconstructPath(n) | Follow parent links back from n to the start and reverse; in A* it follows the explicit parent pointers (p. 184) | G → E → A → S gives S-A-E-G | [#op-reconstructpath] |
| K(m, n), k(n, m) | Cost of the edge between the two nodes | k(S, A) = 3 | [#notation] |
| add (m, Head(n), c) to open; add n to closed | Insert an entry into the list or set (B&B does not check for duplicates) | add (A, S, 3) | [#op-other] |
| List(start) | Make a one-element list | List(S) = (S) | [#lists] |
| colour(n) ← white / black; cost(n) ← ∞ | Dijkstra's bookkeeping: white = not finished, black = shortest path known; ∞ = no path found yet | cost(G) = ∞ until a path appears | [#op-other] |
| parent(m) ← n | Re-point m's back pointer to n (one copy per node, Dijkstra and A*) | parent(G) ← E | [#op-other] |
| if … else if … else | Exactly one of three cases for m: new, on OPEN, on CLOSED (the book writes it as switch / case) | m on OPEN → A* lines 13–15 | [#notation] |
| PropagateImprovement(m) | A recursive procedure: pass a lower g to m's neighbours, and recurse through those on CLOSED | 27 → 35 → 39 (Fig 5.16) | [#recursion] |
| refine the cheapest candidate | Generalized B&B: split the cheapest partial solution by specifying one more component | {all tours} → {tours with CB}, {tours without CB} | [#op-other] |
| depth-first search inside the cutoff | IDA*'s inner loop: depth-first search that refuses nodes with f > cutoff | cutoff 9: S, B, D only | [#stack-queue] |
| min { f(child) \| child is a successor of node } | Set-builder minimum: the smallest value over all successors (RBFS backed-up value) | min{61, 61, 60} = 60 | [#sets] |

How to hand-trace any of these: [Toolkit #trace-howto]. The book's step-by-step pictures (Figs 5.4, 5.10, 5.15–5.16) are traces in exactly this sense. The previous chapter's methods ([Week 4, population search]) found good solutions with no guarantee; this chapter's all guarantee the optimum.

---

## §5.1 · Brute force · pp. 168–169 — The British Museum Procedure

```
BritishMuseum()
1 best ← none
2 for each solution s in the whole search space    ▷ look at everything
3    if best = none or cost(s) < cost(best)
4       then best ← s
5 return best                                     ▷ nothing unseen can be cheaper
```

Our pseudocode for the British Museum Procedure — follows Khemani Fig 5.1 (§5.1, p. 168).

**Idea.** Enumerate every solution and keep the cheapest. It is obviously correct: if you have looked at everything, nothing better can be hiding. The book calls it simple in concept but "mindlessly expensive" to run. The name comes from P. H. Winston (1992): the only sure way to find something in the British Museum is to search the whole museum.

**Why it matters anyway.** It sets the target for the chapter: keep the guarantee, but prove that some parts of the space *cannot* contain a better solution, so you never visit them. Every later algorithm is a way of making that proof cheaply.

---

## §5.2 · Branch & Bound · pp. 169–173 — Branch & Bound: always extend the cheapest candidate

**The problem it attacks.** British Museum looks at every solution. B&B wants to skip regions that are *known* not to contain a better solution.

**Core idea (p. 169).** Arrange the space so that no solution is excluded. It can be a *state space*, where a candidate is a partial sequence of moves, or a *refinement space*, where a candidate is a partly specified solution (§5.3). Then repeatedly refine the **cheapest** candidate, and stop when

- a complete solution has been found, and

- no candidate, partial or complete, has a smaller estimated cost than that complete solution.

**Why that stopping rule is safe.** Edge costs are positive, so extending a partial path can only make it dearer. If every remaining partial path already costs at least as much as the complete one in hand, none of them can grow into something cheaper.

```
BranchAndBound(start)
1 open ← {(start, NIL, 0)}               ▷ triples (node, parent, cost so far)
2 loop
3    if Empty(open) then return FAILURE
4    n ← the cheapest triple on open;  take n off open
5    if GoalTest(Head(n))                   ▷ goal tested when PICKED
6       then return ReconstructPath(n)
7    for each m ∈ MoveGen(Head(n))
8       c ← Cost(n) + k(Head(n), m)          ▷ the "bound" bookkeeping
9       add (m, Head(n), c) to open           ▷ no duplicate check
```

Our pseudocode for Branch & Bound — follows Khemani Fig 5.2 (§5.2, p. 169). Our line 4 = book line 6, 5 = 7, 6 = 8, 8 = 11, 9 = 12. The book's figure also creates a CLOSED set (book line 2) that nothing uses; we leave it out. OPEN holds triples (node, parent, cost).

**[Read the pseudocode carefully]**

- **Line 5 (book line 7) tests the goal when a node is picked**, not when it is generated. This is what makes B&B optimal. A goal sitting on OPEN is only a *candidate*.

- **The book's line 2 creates closed and nothing ever uses it** (so our version omits it). B&B as written keeps no record of visited nodes, so the same node can appear on OPEN several times with different costs (p. 179 points this out). Its search space is a *tree* of paths.

- Line 8 (book line 11) is the "bound" bookkeeping: the cost of a child path is the parent's cost plus the edge.

### The tiny graph (Fig 5.3, p. 170)

This graph is used three times in the chapter (B&B, Dijkstra, and in our own A* example). The edges are undirected; the costs are the book's, the layout is ours. The optimal path is **S–A–E–G = 3 + 6 + 1 = 10** (highlighted).

*[Figure: Tiny graph: S-A 3, S-B 4, S-C 8, A-B 2, A-E 6, B-D 3, D-E 4, D-G 4, D-C 2, C-G 3, E-G 1. Optimal path S-A-E-G highlighted.]*

```
            3          6
      S --------- A ---------------- E
      | \         |                / |
      |  \ 4      | 2          4 /   | 1
      |   \       |            /     |
    8 |     ----- B --- 3 --- D --4-- G
      |                       |      /
      |                     2 |    / 3
       ---------------------- C --
   (undirected; optimal S-A-E-G = 3 + 6 + 1 = 10)
```

### Worked example: B&B on the tiny graph (Fig 5.4, pp. 171–173)

Each OPEN entry is a whole path with its cost. As in the book's figure, a child never repeats a node already on its own path (A's children are B and E, never S). Ties are broken in favour of the goal, then in favour of the entry that has waited longest. That reproduces the book's order exactly.

| # | Picked path | cost | Paths added to OPEN (cost) |
|---|---|---|---|
| 1 | S | 0 | S-A 3, S-B 4, S-C 8 |
| 2 | S-A | 3 | S-A-B 5, S-A-E 9 |
| 3 | S-B | 4 | S-B-A 6, S-B-D 7 |
| 4 | S-A-B | 5 | S-A-B-D 8 (a second copy of D) |
| 5 | S-B-A | 6 | S-B-A-E 12 |
| 6 | S-B-D | 7 | S-B-D-C 9, S-B-D-E 11, **S-B-D-G 11**: a goal is now on OPEN |
| 7 | S-C | 8 | S-C-D 10, S-C-G 11. The book notes B&B carries on because C (8) is cheaper than the 11 already found. |
| 8 | S-A-B-D | 8 | S-A-B-D-C 10, S-A-B-D-E 12, S-A-B-D-G 12 |
| 9 | S-A-E | 9 | S-A-E-D 13, **S-A-E-G 10** |
| 10 | S-B-D-C | 9 | S-B-D-C-G 12 |
| 11 | **S-A-E-G** | **10** | Goal **picked**: stop. Three entries tie at 10 (S-C-D, S-A-B-D-C, S-A-E-G); the book assumes the goal wins the tie. |

Checked by script: 11 picks, in the same order as Fig 5.4.

**[Common traps]**

- "When does B&B first *find* a path to G, and when does it *stop*?" Found at pick 6 (cost 11), stops at pick 11 (cost 10).

- If the tie at 10 had gone to S-C-D or S-A-B-D-C, B&B would expand one more node and still return 10: their extensions cost more than 10. Ties never change the answer, only the work.

- B&B is not the same as "stop at the first goal you generate". That version would return 11 here.

**[In the book]**

Fig 5.4 (pp. 171–173) draws this as a growing tree. The starburst marks the node being expanded, shaded nodes are closed. Find the panel where G first appears at 11, then count how many more expansions happen before G at 10 is picked. The last panel's note says B&B found longer paths earlier but ignored them.

### Check yourself

**Q1.** 1. In the B&B trace on the tiny graph, when does a path to G first enter OPEN, at what cost, and why does B&B not stop there?

**Q2.** 2. What would B&B return here if it tested the goal when a path is generated?

**Q3.** 3. The book's Fig 5.2 creates a closed set (its line 2). What uses it?

**Answers.**

*Q1.* At pick 6 (S-B-D expanded): S-B-D-G at 11. The goal test happens only when a path is *picked*, and cheaper partial paths (S-C 8, S-A-B-D 8, S-A-E 9, S-B-D-C 9, then S-A-E-G 10) are still on OPEN, so they are picked first.

*Q2.* S-B-D-G at cost 11, generated at pick 6. The optimal 10 is found only because the test waits for the pick.

*Q3.* Nothing. B&B keeps no record of visited nodes, so duplicates such as S-B-D (7) and S-A-B-D (8) both sit on OPEN.

---

## §5.3 · Refinement search · pp. 173–178 — B&B in a space of partial solutions: the TSP

**The shift in viewpoint.** In a refinement (solution) space a node is not a place on a map. It is a *partly specified solution*, which stands for the set of all complete solutions that agree with what has been specified so far. A refinement step specifies one more detail and so splits the set in two (Kambhampati, 1997). State-space search is a special case: the partial path S→n stands for every complete path that begins S→n.

**What B&B needs here.** An *estimate* of the cost of each partial solution. B&B refines the candidate with the lowest estimate. For the result to be optimal the estimate must be a **lower bound**: no complete solution inside the set may be cheaper than its estimate. It should also be as **high** (tight) as possible, because a higher bound pushes more candidates above the cost of a known solution, and those can be discarded unseen.

**[The same idea returns as A3]**

"The estimate must be a lower bound" here is exactly "h(n) ≤ h*(n)" in A*. "As tight as possible" is exactly "a more informed heuristic searches less" (L6). Learn it once here.

### Table 5.1 (p. 174): five cities, distances in km

|  | Chennai | Goa | Mumbai | Delhi | Bangalore |
|---|---|---|---|---|---|
| Chennai (C) | 0 | 800 | 1280 | 2190 | 360 |
| Goa (G) | 800 | 0 | 590 | 2080 | 570 |
| Mumbai (M) | 1280 | 590 | 0 | 1540 | 1210 |
| Delhi (D) | 2190 | 2080 | 1540 | 0 | 2434 |
| Bangalore (B) | 360 | 570 | 1210 | 2434 | 0 |

### The lower bound (Michalewicz and Fogel, 2004), and why it works

**Recipe (p. 174).** For each city (row), add its two smallest positive distances. Add up the five row sums. Divide by 2. Why the smallest pair is the right choice for each city (p. 174): Chennai's two tour edges cost least when it sits between its two nearest cities, Bangalore (360) and Goa (800); no tour can do better for Chennai.

**Why it is a lower bound.** In any tour every city has exactly two tour edges. Those two edges cost at least as much as the city's two cheapest options. Summing over all cities counts every tour edge twice, once from each end. So the sum of the five "two cheapest" pairs is at most twice the tour cost; halve it and you have a number no tour can beat.

**Why it may not be reachable.** Each city picks its favourite neighbours on its own, and those choices need not fit together into one tour. Fig 5.5 (p. 175) shows two clusters of cities joined by two long edges: every tour must use both, yet neither is any city's cheapest choice, so the bound ignores them.

| City | No constraint | Include CM | Include CM and MB | … and exclude BC |
|---|---|---|---|---|
| Chennai | 360 + 800 = 1160 | 360 + **1280** = 1640 | 360 + **1280** = 1640 | 800 + **1280** = 2080 |
| Goa | 570 + 590 = 1160 | 1160 | 1160 | 1160 |
| Mumbai | 590 + 1210 = 1800 | 590 + **1280** = 1870 | **1210** + **1280** = 2490 | 2490 |
| Delhi | 1540 + 2080 = 3620 | 3620 | 3620 | 3620 |
| Bangalore | 360 + 570 = 930 | 930 | 360 + **1210** = 1570 | 570 + **1210** = 1780 |
| **Sum / 2** | **8670 / 2 = 4335** | **9220 / 2 = 4610** book prints 9010 / 2 = 4505 | **10480 / 2 = 5240** | **11130 / 2 = 5565** |

Bold numbers are forced edges. The bounds are on pp. 175–177. Every sum was re-checked by script.

**[Two misprints in this example]**

- **p. 174:** the text says to pick "350 and 800" from row 1. The table has 360, and the formula on p. 175 uses 360. Use 360.

- **p. 176, include CM:** the book prints [(360+1280) + (570+590) + (590+1280) + (1540+2080) + (360+570)] / 2 = 9010 / 2 = 4505, and repeats 4505 in the next paragraph. Its own terms add to **9220 / 2 = 4610**. The bounds 4335, 5240 and 5565 are correct.

**Step by step through the columns.**

- **Include CM (1280).** A forced edge must be counted at both of its ends. In the Chennai row 1280 replaces the dearer of the two cheapest picks (800); in the Mumbai row it replaces 1210.

- **Also include MB (1210).** Now both of Mumbai's edges are fixed (1210 + 1280), and Bangalore must count 1210 as one of its two.

- **Reasoning gives more (pp. 176–177).** With C–M and M–B in the tour, the edge B–C (360) would close the triangle C–M–B–C, which is not a tour of all five cities. So BC is excluded, and both places where 360 was counted switch to the next-cheapest option: 800 for Chennai and 570 for Bangalore. Both happen to be edges to Goa, and the book hints that reasoning about Goa (it can take only two edges) would raise the bound further.

- **The source of slack (p. 177).** The recipe lets each city choose its two cheapest edges independently, so some city may end up "counted" with more than two edges overall (here, two different cities both lean on Goa). Any reasoning that rules out such impossible combinations makes the estimate more accurate, at a price in computation.

**The trade-off the book points out.** Reasoning makes bounds tighter and prunes more, but the reasoning itself costs time. This tension between a better estimate and the cost of computing it comes back with every heuristic in the course.

**A sanity check you can always apply.** Adding constraints can only remove tours from a node's set, so a node's bound should never be lower than its parent's. Here 4335 → 4610 → 5240 → 5565 rises at every step.

### The refinement tree (Fig 5.6, p. 176), redrawn

Each node says which edges are included (CB) or excluded (¬CB), on top of everything its ancestors said. The five-city problem has 12 distinct tours, all leaves of the full tree. The book shows part of it.

*[Figure: Refinement tree for the TSP with estimates; the fully refined tour GM 5250 is optimal.]*

```
S (all tours)
├── CB
│   ├── BG
│   │   ├── GM ........ 5250  tour C-B-G-M-D-C  ← optimal, fully refined
│   │   └── ¬GM ....... 5830  (tour C-B-G-D-M-C)
│   └── ¬BG
│       ├── GM
│       │   ├── GD .... 6430  (printed "¬GD"; tour C-B-M-G-D-C)
│       │   └── ¬GD ... 5724  (tour C-B-D-M-G-C)
│       └── ¬GM ....... 7380  (printed; unverified, see Misprints)
└── ¬CB
    ├── BG
    │   ├── GM ........ 7064  (tour B-G-M-C-D-B)
    │   └── ¬GM ....... 5670  (row bound 11340/2)
    └── ¬BG ........... 6267  (row bound 12534/2)
```

Redrawn from Fig 5.6 (our layout). *The book prints "¬GD" on both children of the middle GM node; see the note below.

**How to read it.** The leaf **GM 5250** (CB, BG, GM) is a fully refined tour: C-B-G-M-D-C = 360 + 570 + 590 + 1540 + 2190 = 5250. Every other node in the picture carries a number above 5250, so B&B stops and returns it. The book's callout makes the point that B&B ends once the lower-bound estimates of all other candidates exceed a fully refined tour, and that it met dearer tours earlier but ignored them.

**What the other numbers are (our arithmetic, checked by script).** Some leaves already pin down a single tour and show its cost: 5830 (C-B-G-D-M-C), 5724 (C-B-D-M-G-C), 7064 (B-G-M-C-D-B). Two are lower bounds from the row recipe with the constraints applied, and both match exactly: 6267 for (¬CB, ¬BG) = 12534 / 2, and 5670 for (¬CB, BG, ¬GM) = 11340 / 2.

**[Two readings to be careful with]**

- **GD vs ¬GD.** Both children of the middle GM node are printed "¬GD" (verified on the page). They cannot both be ¬GD. The 6430 child must be **GD**: C-B-M-G-D-C contains G–D and costs 360 + 1210 + 590 + 2080 + 2190 = 6430. The 5724 child really is ¬GD.

- **7380 is unverified.** The node (CB, ¬BG, ¬GM) contains exactly one tour, C-B-M-D-G-C, which costs 5990 by our arithmetic; the row recipe gives 5860. We could not reproduce 7380 from Table 5.1. It does not change the conclusion, since all three numbers exceed 5250.

### Generalized B&B (Fig 5.7, p. 177)

```
GeneralizedBranchAndBound()
1 candidates ← { one candidate standing for all solutions }   ▷ nothing specified yet
2 loop
3    s ← the candidate with the lowest estimated cost          ▷ estimate = a lower bound
4    if s is fully refined (a single complete solution)
5       then return s
6    replace s by its refinements, each fixing one more component
```

Our pseudocode for Generalized Branch & Bound — follows Khemani Fig 5.7 (§5.3, p. 177).

The only condition the book attaches: the estimated cost must be a **lower bound** on the actual cost. Lines 4–5 are the same stopping rule as Branch & Bound's lines 5–6, in refinement language: stop when the cheapest thing on the table is a complete solution.

### Properties of B&B (p. 177)

- **Complete and admissible:** it finds a solution if one exists, and that solution is optimal.

- It generalises **Breadth First Search** to moves with costs. BFS expands in order of number of moves, B&B in order of cost.

- Like BFS it is **uninformed** and conservative, with no sense of direction. Fig 5.8 (p. 178) shows a map, drawn to scale, where B&B spends its time on nodes near the start, including those in the opposite direction, before it ever reaches the far-away goal.

- Time and space both tend to be **exponential**.

### Check yourself

**Q4.** 1. Compute the root lower bound from Table 5.1.

**Q5.** 2. The bound with CM included: what does the book print, and what is correct?

**Q6.** 3. Why can a child's bound never be below its parent's?

**Answers.**

*Q4.* Row pairs: C 360 + 800, G 570 + 590, M 590 + 1210, D 1540 + 2080, B 360 + 570. Sum 8670, halved: **4335**.

*Q5.* The book prints 9010/2 = 4505. Its own terms (360 + 1280) + (570 + 590) + (590 + 1280) + (1540 + 2080) + (360 + 570) add to 9220, so the bound is **4610**.

*Q6.* A child adds a constraint, so its set of tours is a subset of the parent's. The cheapest tour in a subset cannot be cheaper than the cheapest in the whole set, and the bound recipe only ever replaces a cheapest choice by a dearer one.

---

## §5.4 · Dijkstra's algorithm · pp. 178–180 — Dijkstra: one copy per node, and re-pointed parents

**What it is.** The classic single-source shortest path algorithm (Dijkstra, 1959; Cormen et al., 2001). It finds the cheapest path from the source to **every** node, so it has no particular goal. It needs the whole graph in advance and starts with every node white. In each cycle it takes the cheapest white node, whose shortest path is now known, and colours it black.

**What it fixes in B&B.** B&B keeps duplicate copies of a node (S-B and S-A-B are two entries). Dijkstra keeps **one** entry per node with a back pointer. When it finds a cheaper route it **changes the cost and the parent** instead of adding a copy. A* inherits this trick.

```
Dijkstra(start)
 1 for each node n of the graph
 2    colour(n) ← white;  cost(n) ← ∞       ▷ ∞ = no path found yet
 3 cost(start) ← 0;  parent(start) ← NIL
 4 while some node is still white
 5    n ← the white node with the lowest cost
 6    colour(n) ← black                      ▷ cost(n) is now final
 7    for each white neighbour m of n
 8       if cost(n) + k(n, m) < cost(m)     ▷ a cheaper route to m, through n
 9          then cost(m) ← cost(n) + k(n, m)
10               parent(m) ← n              ▷ re-point m's back pointer
```

Our pseudocode for Dijkstra's algorithm — follows Khemani Fig 5.9 (§5.4, p. 178). Our lines 7–10 = book lines 9–12.

### Worked example: the tiny graph (Fig 5.10, p. 180)

| # | Coloured black | Updates to white neighbours (lines 7–10) |
|---|---|---|
| 1 | S (0) | A = 3, B = 4, C = 8, all with parent S |
| 2 | A (3) | B: 3 + 2 = 5, not < 4, no change · E = 3 + 6 = 9, parent A |
| 3 | B (4) | D = 4 + 3 = 7, parent B |
| 4 | D (7) | E: 7 + 4 = 11, not < 9 · C: 7 + 2 = 9, not < 8 · G = 7 + 4 = 11, parent D |
| 5 | C (8) | G: 8 + 3 = 11, not < 11, no change |
| 6 | E (9) | G: 9 + 1 = **10 < 11** → cost(G) = 10, **parent(G) ← E** |
| 7 | G (10) | last node; all black, stop |

Checked by script: black order S, A, B, D, C, E, G; parent(G) = E at the end.

**What to notice.** 7 cycles instead of B&B's 11, because the duplicates are gone. G's entry was created at 11 and later *improved in place* to 10. Following parent pointers back from any node gives its shortest path, not just G's (p. 179).

**What is still wrong.** Dijkstra has no idea where G is: it blackens C, which does not help reach G cheaply. It also needs the complete graph up front, which is impossible for the huge implicit graphs of AI problems, where MoveGen produces neighbours on demand.

**[Common trap]**

Line 7 relaxes only **white** neighbours. A black node's cost is final: it was the cheapest white node when chosen, and with non-negative edges nothing found later can undercut it. A* with a consistent heuristic has the same property (L7, §5.6.1); A* without one does not, which is why Fig 5.14 has a CLOSED case.

### Check yourself

**Q7.** 1. In what order does Dijkstra colour the tiny graph's nodes black, and what are G's final cost and parent?

**Q8.** 2. Why does line 7 relax only white neighbours?

**Answers.**

*Q7.* S 0, A 3, B 4, D 7, C 8, E 9, G 10. G's cost is set to 11 (parent D) when D is blackened and improved to 10 (parent E) when E is blackened.

*Q8.* A black node was the cheapest white node when chosen; with non-negative edges no later path can be cheaper, so its cost is final.

---

## §5.5 · Algorithm A* · pp. 179–185 — A*: look behind and look ahead

**What broke before.** B&B and Dijkstra look only *behind*: they rank a node by the cost already paid to reach it, so they are optimal but blind. Best First Search (Chapter 3; Fig 5.11, p. 180) looks only *ahead*: it ranks by the estimated distance to the goal, so it has direction but can return a dearer path.

**Core idea.** A* (Hart, Nilsson and Raphael, 1968; Nilsson, 1980) ranks every OPEN node by f(n) = g(n) + h(n): the known cost from S to n plus an estimate of the cost from n to G. So f(n) estimates the cost of the whole trip through n, and A* always expands the node whose whole trip looks cheapest. It combines B&B (the g part), Dijkstra (one copy per node with movable parent pointers) and Best First (the h part).

*[Figure: f of n equals g of n, the known cost from S to n, plus h of n, the estimated cost from n to G]*

Fig 5.12 (p. 181) redrawn: for every node on OPEN, f(n) = g(n) + h(n).

**The two inequalities (p. 181).** g(n) ≥ g*(n) is automatic: the best path found so far can be no better than the best path. h(n) ≤ h*(n) is a requirement on the heuristic: it must *underestimate* (be a lower bound). Khemani says that when this holds, the *algorithm* A* "is said to be admissible". Russell and Norvig attach the word to the heuristic instead.

### Why h must underestimate: P and Q (Fig 5.13, pp. 181–183)

P and Q are both on OPEN with g = 100, each one move from G. True costs: **P→G = 30**, **Q→G = 40**, so the best answer goes through P at 130. Both heuristics below make the *same mistake*: they rate Q as nearer than P. Only one recovers.

### A1*: h1 overestimates

h1(P) = 50, h1(Q) = 45

1. f1(P) = 150, f1(Q) = 145 → pick Q. It generates G with g = 100 + 40 = 140.

2. OPEN: P at 150, G at 140 + 0 = 140 → pick **G**.

3. Returns the path of cost **140**. Wrong.

P's f of 150 claimed "no path through me costs under 150". That was false (130), and it was enough to hide P behind G.

### A2*: h2 underestimates

h2(P) = 20, h2(Q) = 15

1. f2(P) = 120, f2(Q) = 115 → pick Q. It generates G with g = 140.

2. OPEN: P at 120, G at 140 → pick **P**.

3. P reaches G at 100 + 30 = 130 < 140, so G's g becomes 130 and its parent becomes P. G is picked next: **130**. Correct.

G on OPEN at 140 cannot be picked while a node promising less (P at 120) is still waiting.

**[The intuition in one sentence]**

An **optimistic** estimate can only make A* look at a node *too early*, which wastes time but is safe. A **pessimistic** estimate can make A* dismiss the node that leads to the best path, and it never comes back. A* is optimal even when h misjudges which node is closer, as long as it never overestimates (the book stresses this again on p. 208).

### A* as graph search: the pseudocode (Fig 5.14, p. 184)

Like Dijkstra, A* works on a graph and keeps one copy of each node. Unlike Dijkstra, it builds the graph as it goes, calling MoveGen only on nodes it expands. Because a cheaper route can turn up to a node that has *already been expanded*, it must also pass that saving on to the node's descendants (p. 183).

```
AStar(start)
 1 g(start) ← 0;  f(start) ← h(start);  parent(start) ← NIL
 2 open ← List(start);  closed ← {}
 3 while not Empty(open)
 4    n ← the node on open with the lowest f;  remove n from open
 5    add n to closed
 6    if GoalTest(n)                        ▷ goal tested when PICKED
 7       then return ReconstructPath(n)     ▷ follow parent pointers back to start
 8    for each m ∈ MoveGen(n)
 9       newg ← g(n) + k(n, m)              ▷ cost of reaching m through n
10       if m ∉ open and m ∉ closed        ▷ case 1: m has never been seen
11          then parent(m) ← n;  g(m) ← newg;  f(m) ← newg + h(m)
12               add m to open
13       else if m ∈ open                  ▷ case 2: m is waiting on OPEN
14          then if newg < g(m)
15                  then parent(m) ← n;  g(m) ← newg;  f(m) ← newg + h(m)
16       else if newg < g(m)               ▷ case 3: m is on CLOSED
17          then parent(m) ← n;  g(m) ← newg;  f(m) ← newg + h(m)
18               PropagateImprovement(m)  ▷ m stays on CLOSED: it is not reopened
19 return FAILURE                           ▷ OPEN ran dry: no path

PropagateImprovement(m)                    ▷ pass m's lower g on to its neighbours
1 for each s ∈ MoveGen(m)
2    newg ← g(m) + k(m, s)
3    if newg < g(s)
4       then parent(s) ← m;  g(s) ← newg;  f(s) ← newg + h(s)
5            if s ∈ closed
6               then PropagateImprovement(s)   ▷ recurse through CLOSED nodes only
```

Our pseudocode for A* and PropagateImprovement — follows Khemani Fig 5.14 (§5.5, p. 184). Line map, ours → book: 4 → 7, 5 → 8, 6–7 → 9–10, 10–12 → 14–18 (new node), 13–15 → 20–24 (on OPEN), 16–18 → 26–31 (on CLOSED), 18 → 31. Our version sets g(start) and, in PropagateImprovement, f(s): both are missing from the printed figure (see the box below).

**Read it as three cases for each neighbour m of the node n just expanded.**

- **New (lines 10–12).** Record parent, g and f, and put it on OPEN.

- **Already on OPEN (lines 13–15).** If the route through n is cheaper, re-point the parent and lower g and f. This is Dijkstra's relaxation.

- **Already on CLOSED (lines 16–18).** If the route through n is cheaper, do the same, and then call PropagateImprovement, because m's children got their g-values from m's old, higher g. The node **stays on CLOSED**; it is not reopened.

**PropagateImprovement** walks outward from m. Any neighbour s that becomes cheaper via m gets m as its parent and the new g. If s is itself on CLOSED, the walk continues from s; if s is on OPEN it stops there, since OPEN nodes have no children yet.

**Representation (p. 184).** This is not Chapter 2's nodePair list. Each node exists once and has an explicit, reassignable parent pointer, so ReconstructPath simply follows parent pointers from the goal back to S. The book leaves the revised ReconstructPath as an exercise.

**[Three things to know about the book's printed figure]**

- **g(start) is never set.** The book's line 2 sets only f(start) = h(start). Read it as g(start) = 0, as our line 1 does.

- **The printed PropagateImprovement updates g(s) but never f(s).** It obviously should (f(s) ← g(s) + h(s)), otherwise an improved OPEN node keeps its old, too-high f. Treat it as an omission; our line 4 updates both.

- **No reopening.** Many textbooks and slides (Russell & Norvig style) move an improved CLOSED node back to OPEN. Khemani updates it in place and propagates. In a hand trace for this course, follow the book.

### Worked example: Figs 5.15 and 5.16 (pp. 185–186), "N is about to be expanded"

Boxes hold g-values, double-lined boxes are CLOSED, single-lined boxes are OPEN, arrows are parent pointers. N is on OPEN with g = 25 (its parent is a CLOSED node with g = 20). N has four successors. Here is what A* does with each, in the language of the three cases:

| Successor of N | edge | old g | 25 + edge | Case and effect |
|---|---|---|---|---|
| a brand-new node (in a cloud) | 7 | – | 32 | new (10–12): goes on OPEN with g = **32**, parent N |
| OPEN node (right) | 7 | 36 | 32 | on OPEN (13–15): 32 < 36, so g = **32**, parent N |
| CLOSED node (middle) | 2 | 30 | 27 | on CLOSED (16–18): g = **27**, parent N, then PropagateImprovement |
| CLOSED node | 12 | 38 | 37 | on CLOSED: 37 < 38, but the propagation from 27 makes it 35 anyway (27 + 8). Final g = **35**. |

The propagation then ripples: 38 → **35** → its CLOSED neighbour 40 → **39** (35 + 4) → the OPEN nodes below: 46 → **45**, 47 → **44**, 46 → **43**. Unchanged: 0, 10, 15, both 20s, 16, the left 30 (27 + 4 = 31 is not better than 30) and the left 36.

The final values match the book's five numbered callouts in Fig 5.16 (N to CLOSED; new node 32; better path to an OPEN node; better costs to CLOSED nodes; improved g-values passed to OPEN descendants). We re-ran the propagation by script with edge costs read off the figure; the unlabelled edges' costs (8 for 30→38, 6, 9, 8 below) are inferred from the g-value differences.

**[In the book]**

Put Fig 5.15 (p. 185) and Fig 5.16 (p. 186) side by side and find each of the five effects. This is exactly the skill Exercise 1 tests on the bigger Fig 5.33.

### Worked example: A* on the tiny graph

The book does not run A* on the tiny graph, so here is one with a heuristic of our own our example: h1 = {S 9, A 7, B 5, C 3, D 2, E 1, G 0}. It never exceeds the true distances h* = {S 10, A 7, B 7, C 3, D 4, E 1, G 0}, and it is consistent (monotone). Ties: lowest f, then the goal, then the node that entered OPEN first.

| # | Pick (g / f) | What happens to its neighbours | OPEN afterwards (f) |
|---|---|---|---|
| 1 | S (0 / 9) | A new: 3 + 7 = 10 · B new: 4 + 5 = 9 · C new: 8 + 3 = 11 | B9 A10 C11 |
| 2 | B (4 / 9) | A on OPEN: 6 ≥ 3, no change · D new: 7 + 2 = 9 · S closed: no change | D9 A10 C11 |
| 3 | D (7 / 9) | C on OPEN: 9 ≥ 8 · E new: 11 + 1 = 12 · G new: 11 + 0 = 11 | A10 G11 C11 E12 |
| 4 | A (3 / 10) | E on OPEN: 3 + 6 = 9 < 11 → g 9, f 10, parent A | E10 G11 C11 |
| 5 | E (9 / 10) | G on OPEN: 9 + 1 = 10 < 11 → g 10, f 10, parent E | G10 C11 |
| 6 | G (10 / 10) | goal picked: stop. Path S-A-E-G, cost 10 | C11 |

6 picks against Dijkstra's 7 and B&B's 11; C is never expanded. Notice that A* expanded B and D first, which are *not* on the optimal path: h1 made them look as good as anything else (f = 9 each), and only when their f-values ran out did A turn up. That is normal: A* expands every node with f below the optimal cost (L5), not only the nodes on the optimal path.

**Static version of the stepper: every pick (g / f), re-run from the page's engine** (ties: lowest f, then the goal, then earliest into OPEN)

| Heuristic | Picks in order (g / f) | Path, cost |
|---|---|---|
| h = 0 | S(0/0) A(3/3) B(4/4) D(7/7) C(8/8) E(9/9) G(10/10) | S-A-E-G, 10 |
| h1 (admissible, consistent) | S(0/9) B(4/9) D(7/9) A(3/10) E(9/10) G(10/10) | S-A-E-G, 10 |
| h = h* | S(0/10) A(3/10) E(9/10) G(10/10) | S-A-E-G, 10 |
| h1 with h(E) = 8 (overestimates) | S(0/9) B(4/9) D(7/9) A(3/10) G(11/11) | S-B-D-G, 11 |
| f = g + 2·h1 (Weighted A*) | S(0/18) B(4/14) D(7/11) G(11/11) | S-B-D-G, 11 |

| Heuristic on the tiny graph | picks | path | cost | Lesson |
|---|---|---|---|---|
| h = 0 | 7 | S-A-E-G | 10 | Picks in exactly Dijkstra's order, but stops at the goal. |
| h1 (admissible, consistent) | 6 | S-A-E-G | 10 | Better h, less work, same optimal answer. |
| h = h* | 4 | S-A-E-G | 10 | Walks straight down the optimal path. |
| h1 but h(E) = 8 (overestimates) | 5 | S-B-D-G | **11** | Wrong: E is 1 from G but looks 8 away, so the goal at 11 is picked first. |
| f = g + 2·h1 (Weighted A*) | 4 | S-B-D-G | **11** | Less work, no guarantee (§5.6.2). |

All five rows were re-run by script. One more fact, checked by brute force: on this graph *no* admissible heuristic (all 28,160 integer choices with h ≤ h*) ever triggers the CLOSED case, so to see lines 16–18 at work you need a graph like Fig 5.15.

### Check yourself

**Q9.** 1. P/Q example with h2 (P 20, Q 15): after Q is expanded, what is on OPEN, and what is picked next?

**Q10.** 2. A* on the tiny graph with h1: which node is picked 4th, and which OPEN entry improves?

**Q11.** 3. In Fig 5.14, a cheaper path is found to a node m on CLOSED. What happens that does not happen for a node on OPEN?

**Q12.** 4. Figs 5.15–5.16: why does the CLOSED node with g 38 end at 35, not 37?

**Answers.**

*Q9.* P with f = 120 and G with f = 140 + 0 = 140. A* picks P, which then reaches G at 130, and G at 130 is picked: the right answer.

*Q10.* A (g 3, f 10). E improves from g 11 / f 12 (via D) to g 9 / f 10, parent A.

*Q11.* After updating parent, g and f (line 17), A* calls PropagateImprovement(m) (line 18) to pass the saving to m's descendants. m stays on CLOSED: the book does not reopen it.

*Q12.* N's direct edge offers 25 + 12 = 37, but the propagation from the improved 27 node (27 + 8) gives 35, which is lower.

---

## §5.6 · Admissibility of A* · pp. 185–189 — Why A* always returns the cheapest path

The book proves admissibility in the style of Nilsson (1998), as a chain of lemmas, and then proves that a better heuristic does less work. First the three assumptions (p. 185):

| A1 | The branching factor is finite: finitely many choices at every node. | So there are finitely many paths of any given length. |
|---|---|---|
| A2 | Every move costs more than some small fixed ε > 0: for all m, n: k(m, n) > ε (5.1) | So a path's cost grows at least in proportion to its length. |
| A3 | The heuristic underestimates: for all n: h(n) ≤ h*(n) (5.2) | The optimism condition from the P/Q example. |

**Q13.** Why "> ε" and not just "> 0"? (footnote 2, p. 213; Exercise 6)

**L1**

**The algorithm always terminates for finite graphs. (p. 186)**

**In words.** Every cycle moves one node from OPEN to CLOSED, and in Fig 5.14 nothing ever moves back (improved CLOSED nodes are updated in place). With finitely many nodes there can only be finitely many cycles, whether or not the goal is reachable.

**L2**

**If a path to the goal exists, OPEN always contains a node n′ from an optimal path, and f(n′) ≤ f*(S). (pp. 186–187)**

**In words, part 1.** Take any optimal path S, n1, n2, …, G. At the start S is on OPEN. Whenever A* removes a node of this path, it puts the next one on OPEN (or already has it there). So until G itself is removed, some node of the optimal path is always waiting on OPEN. Pick the first such node and call it n′. Every node before it has been expanded along the optimal path, so g(n′) = g*(n′). **Part 2, the estimate is never too high:**

```
f(n′) = g(n′) + h(n′)
      = g*(n′) + h(n′)     n′ is on the optimal path, so g(n′) = g*(n′)
      ≤ g*(n′) + h*(n′)    by A3, h(n′) ≤ h*(n′)
      = f*(n′)
      = f*(S)              every node on the optimal path has f* = f*(S)
∴ f(n′) ≤ f*(S)                                          (5.3)
```

Fig 5.17 (p. 187) shows OPEN as a ring around Start with one optimal-path node on it. The book writes the last two steps with ≤; equality holds, and ≤ is all that is needed.

**L3**

**If a path from start to goal exists, A* finds a path, even if the graph is infinite. (p. 187)**

**In words.** Each extension adds more than ε (A2), and each node has finitely many children (A1). So only finitely many partial paths cost less than g*(Goal). A* takes the cheapest first, works through all of them in finite time, and then the path to the goal is the cheapest thing left.

**L4**

**A* finds the least-cost path to the goal. (p. 187)**

**In words.** Suppose A* stopped at a goal G′ with g(G′) > f*(S) (the book calls this assumption A4). Just before it picked G′, L2 guarantees some n′ on OPEN with f(n′) ≤ f*(S). Since h(G′) = 0, f(G′) = g(G′) > f*(S) ≥ f(n′). A* picks the lowest f, so it would have picked n′, not G′. Contradiction.

```
f(n′) ≤ f*(S) < g(G′) = f(G′)   ⇒   A* picks n′ before G′
```

**L5**

**For every node n expanded by A*, f(n) ≤ f*(S). (p. 188)**

**In words.** When n was picked, the optimal-path representative n′ of L2 was also on OPEN, and A* preferred n. So f(n) ≤ f(n′) ≤ f*(S) (5.4). A* never expands anything that *looks* worse than the optimal cost. This is what bounds its work, and it drives L6.

**L6**

**A more informed heuristic leads to more focussed search. (pp. 188–189)**

**Setup.** Two admissible versions of A*, called A_{1} and A_{2}, use h1 and h2 with **h2(n) > h1(n) for all n**. Then h2 is "more informed": closer to h*, with both still at most h*. Claim: every node expanded by A_{2} is also expanded by A_{1}, so A_{2} never generates more nodes. **Proof by induction on depth.** Property P: expands(n, A_{2}) ⇒ expands(n, A_{1}). Basis: both expand S. Hypothesis: P holds up to depth k. Step, by contradiction: let L at depth k+1 be expanded by A_{2} while A_{1} terminates without expanding it.

```
A2 picked L, so by (5.4):    g2(L) + h2(L) ≤ f*(S)
                             h2(L) ≤ f*(S) − g2(L)          (5.5)
A1 never picked L:           f*(S) ≤ g1(L) + h1(L)
g1(L) ≤ g2(L) (induction):   f*(S) ≤ g2(L) + h1(L)
                             f*(S) − g2(L) ≤ h1(L)          (5.6)
(5.5) and (5.6):             h2(L) ≤ h1(L)   contradicts h2 > h1
```

**Why g1(L) ≤ g2(L).** By the hypothesis, A_{1} has expanded every node up to depth k that A_{2} expanded, so it has seen every route to L that A_{2} saw, and its best route to L is at least as good. **Why "A_{1} never picked L" gives f*(S) ≤ f1(L).** A_{1} stopped by picking the goal at cost f*(S) while L (generated, since its parent was expanded) sat on OPEN. So L's f was not smaller.

*[Figure: Nested ellipses: the region searched with h2 lies inside the region searched with h1.]*

The idea of Fig 5.18 (p. 189), redrawn: A_{2}'s search space sits inside A_{1}'s. On the tiny graph: h = 0, h1, h* need 7, 6, 4 picks.

**[Traps and subtleties]**

- **L2 is the key lemma.** L4 (optimality) and L5 (bounded work) follow from it in one line each, and L6 rests on L5.

- **Both heuristics must be admissible in L6.** Otherwise "bigger is better" would be silly: h = 10^(6) everywhere is "bigger" and explores almost nothing, but gives wrong answers.

- **Strict > in Khemani.** L6 assumes h2(n) > h1(n) for all n. Russell & Norvig's "h2 dominates h1" uses ≥. With ties the claim needs care, because tie-breaking can make either version expand a node with f exactly f*(S).

- **Name clash.** In L6 "A1, A2" are two *algorithms*; earlier A1–A3 were *assumptions* and A4 an assumption inside L4's proof. Read the context.

- **L1 depends on no reopening.** In a version that moves improved nodes back to OPEN, termination needs a different argument.

**[Misprint, p. 189]**

The conclusion of L6's proof says the assumption that "A_{2} terminates without expanding L" is false, so "A_{2} must expand L". Both should read A_{1}: the assumption was that A_{1} terminates without expanding L. (Verified on the page.)

### Check yourself

**Q14.** 1. The tiny graph with h1 but h(E) = 8: which assumption fails, and what does A* return?

**Q15.** 2. State L2 and say why L4 follows from it in one line.

**Q16.** 3. How many picks do h = 0, h1 and h* need on the tiny graph, and which lemma predicts the trend?

**Answers.**

*Q13.* With costs that are merely positive, an infinite path could have edges costing ½, ¼, ⅛, … Its total cost is below 1 however far you go. If the real goal costs 1, every node on that endless path has f < 1, so A* keeps expanding it forever and never picks the goal. Requiring every edge to cost more than a fixed ε means a path of n steps costs more than nε, which eventually exceeds any bound. Khemani credits the observation to his student Arvind Narayanan at IIT Madras in the mid-nineties, and points to Zeno's paradox.

*Q14.* A3, since h(E) = 8 > h*(E) = 1. A* returns S-B-D-G at 11 instead of 10: E looks too far away, so G at 11 is picked before E.

*Q15.* If a path to the goal exists, OPEN always holds a node n′ of an optimal path with f(n′) ≤ f*(S). If A* were about to pick a goal G′ with g(G′) > f*(S), then f(G′) > f(n′), so A* would pick n′ instead.

*Q16.* 7, 6 and 4. L6: a more informed admissible heuristic expands no more nodes.

---

## §5.6.1 · The monotone property · pp. 189–192 — Monotone (consistent) heuristics, and Lemma L7

**Definition (p. 190).** A heuristic is monotone (consistent) if for every node n that is a successor of a node m on a path A* is building,

```
h(m) − h(n) ≤ k(m, n)                                    (5.7)
equivalently   h(m) ≤ k(m, n) + h(n)      (Russell & Norvig's form)
```

**In words.** Taking one step from m to n, the estimate may drop by at most what the step costs. Admissibility says h underestimates the *whole* remaining trip; consistency says it underestimates *every segment*. For a step in a bad direction this is easy (h rises); the property demands it even for steps along an optimal path.

**Picture it as a triangle inequality.** The direct estimate from m cannot beat "walk to n, then use n's estimate".

*[Figure: Triangle m, n, G: h(m) is at most k(m,n) plus h(n).]*

### Consequence: f never decreases along a path (p. 190)

```
h(m) + g(m) ≤ k(m, n) + h(n) + g(m)      add g(m) to both sides of (5.7)
g(m) + k(m, n) = g(n)                     n is the successor of m on this path
h(m) + g(m) ≤ h(n) + g(n)                                          (5.8)
f(m) ≤ f(n)                                                        (5.9)
```

**Meaning.** Along any path A* builds, f-values go up (or stay level) as you approach G, even along the optimal path. The estimate of the total gets *better* as you go, because less of it is guessed (h shrinks) and more is known (g grows). An aside from the book: hill climbing on f would therefore not work, since f never improves.

**Check it on the tiny graph.** h1 is consistent; the tightest edge is A–E: h1(A) − h1(E) = 7 − 1 = 6 ≤ 6. Along S-A-E-G the f-values are 9, 10, 10, 10: never decreasing. The bad heuristic with h(E) = 8 breaks consistency on E–G (8 − 0 = 8 > 1) and admissibility at E (8 > 1).

**The payoff (p. 190).** With a monotone heuristic, whenever A* picks a node it has already found the optimal path to it. So **the CLOSED case of A* never fires** (our lines 16–18, book lines 26–31 of Fig 5.14): no CLOSED node ever needs updating, and PropagateImprovement is never called.

**L7**

**If the monotone condition holds, then when A* picks a node n for expansion, g(n) = g*(n). (pp. 190–192)**

**Setup (Fig 5.19, p. 191).** A* is about to pick n with value g(n). Take an optimal path from S to n. Let n_{L} be the **last** node on it that has been expanded, and n_{L+1} its successor on that path, which must be on OPEN. Both lie on an optimal path to n, so their g-values are already optimal.

```
h(nL) + g*(nL) ≤ h(nL+1) + g*(nL+1)      (5.8) along the optimal path
h(nL+1) + g*(nL+1) ≤ h(n) + g*(n)         chaining (5.8) up to n       (5.10)
i.e.  f(nL+1) ≤ h(n) + g*(n)
A* picks n, not nL+1:  f(n) ≤ f(nL+1)
h(n) + g(n) ≤ h(nL+1) + g*(nL+1)                                       (5.11)
(5.10) + (5.11):  h(n) + g(n) ≤ h(n) + g*(n)  ⇒  g(n) ≤ g*(n)
and always g(n) ≥ g*(n)   ⇒   g(n) = g*(n)                          q.e.d.
```

**In words.** f is non-decreasing along the optimal path to n, so the waiting node n_{L+1} has f no bigger than "h(n) + the optimal cost to n". A* chose n over n_{L+1}, so n's actual f is no bigger either. The h(n) terms cancel, leaving g(n) ≤ g*(n). It can't be smaller, so it is equal.

**[Misprints in the L7 proof (pp. 191–192)]**

The book prints n_{L−1} three times where the argument needs n_{L+1}: (1) the right-hand side of the first inequality, printed h(n_{L−1}) + g(n_{L+1}); (2) eq. (5.10), printed h(n_{L−1}) + g*(n_{L+1}) ≤ h(n) + g*(n); (3) the line h(n) + g(n) ≤ f(n_{L−1}) at the top of p. 192. n_{L−1} never appears in the setup. Read all three as n_{L+1}. (In (5.10) only the h term is misprinted; the g* subscript reads L+1.)

**[Think about it (Exercise 7)]**

L7's proof ends with every inequality squeezed to an equality. Exercise 7 asks you to show that the node n being expanded is in fact n_{L+1} itself. Hint in the exercises guide below.

### Check yourself

**Q17.** 1. Check the monotone condition for h1 on the edge A–E (cost 6).

**Q18.** 2. What are the f-values along S-A-E-G with h1, and what property do they show?

**Q19.** 3. With a monotone heuristic, which lines of the A* pseudocode never do anything, and why?

**Answers.**

*Q17.* h1(A) − h1(E) = 7 − 1 = 6 ≤ 6. It holds, with equality.

*Q18.* 9, 10, 10, 10: never decreasing along a path, as Eq 5.9 says for a monotone heuristic.

*Q19.* Lines 16–18 (book lines 26–31), the CLOSED case. By L7 every node is picked with g(n) = g*(n), so no cheaper path to a CLOSED node can ever be found.

---

## §5.6.2 · Performance of A* · pp. 192–193 — How fast, how big, and the Weighted A* dial

- **Complete and admissible**, as proved above.

- Time and space depend directly on h. With a **perfect** heuristic A* goes straight to the goal in **linear time and linear space**. With realistic, imperfect heuristics both can be **exponential**, though with a smaller effective branching factor than the real one (as with Best First Search in Chapter 3).

- Fig 5.18 also shows that a more accurate h needs less space and therefore less time: the size of CLOSED measures the time spent.

- **A warning about the pictures.** Ellipse diagrams suggest the explored area grows like a square (quadratically). In many problems each layer is a multiple of the previous one, so growth is exponential. The pictures suit problems whose space really grows quadratically but which contain combinatorially many paths (Box 5.1).

### Weighted A* (p. 193)

```
f(n) = g(n) + k * h(n)
```

The book says time can improve only with a better heuristic or by giving up admissibility. Weighted A* gives up admissibility in a controlled way. k sets the pull of the heuristic:

- **k → 0:** g dominates, and the search behaves like Branch & Bound.

- **larger k:** h dominates, and it behaves more like Best First Search.

- **k > 1:** the optimality guarantee is lost, but a smaller part of the space is explored.

**On the tiny graph** (script-checked): with f = g + 2·h1, A* picks S (0 + 18), B (4 + 10 = 14), D (7 + 4 = 11), G (11 + 0 = 11) and returns S-B-D-G at **11**: 4 picks instead of 6, and not optimal.

**Why k > 1 breaks the proof.** k·h may exceed h*, which is A3 failing. A standard result not stated in the book: if h is admissible, the answer is at most k times the optimum.

Space can also be traded for time, and the rest of the chapter does exactly that.

### Check yourself

**Q20.** 1. Weighted A* with f = g + 2·h1 on the tiny graph: picks and result?

**Q21.** 2. In f = g + k·h, what does the search resemble as k → 0, and as k grows large?

**Answers.**

*Q20.* S (18), B (14), D (11), G (11): path S-B-D-G at 11, in 4 picks. Faster, not optimal.

*Q21.* k → 0: Branch & Bound (g only). Large k: Best First Search (h dominates).

---

## §5.7 · Iterative Deepening A* · pp. 193–195 — IDA*: depth-first search inside an f-value fence

**What broke.** A* keeps every generated node in OPEN or CLOSED, and that memory grows exponentially with imperfect heuristics.

**Core idea (Korf, 1985a).** The book's one-liner: IDA* is to A* what DFID was to DFS. DFS needs only linear space; DFID (Chapter 2) repeats DFS with a growing *depth* limit. IDA* repeats DFS with a growing *f-value* limit called **cutoff**. Each pass explores, depth first, only nodes with f ≤ cutoff.

- The first cutoff is f(S) = h(S), a lower bound on the solution cost, so any solution found within the cutoff is optimal.

- Because h underestimates, the first pass rarely succeeds. When a pass fails, the cutoff becomes the **smallest f-value that exceeded it** during that pass (the book: the next lowest f-value "from the list OPEN"; in a DFS this is the set of nodes that were pruned).

- Raising the cutoff to exactly that value means no pass can jump over a cheaper solution, which keeps IDA* admissible.

```
IDAStar(start)
1 cutoff ← f(start)                     ▷ = h(start), a lower bound on the optimal cost
2 loop
3    search depth first from start, pruning every node whose f exceeds cutoff
4    if the search picked a goal then return its path
5    if no node was pruned then return FAILURE       ▷ nothing lies beyond the fence
6    cutoff ← the smallest f among the nodes pruned in this pass
```

Our pseudocode for IDA* — follows Khemani Fig 5.20 (§5.7, p. 193). The book's loop condition (its line 2) is printed with "or"; the intended reading is "goal not found *and* new nodes still exist", which our lines 4–5 implement.

*[Figure: Nested f-value contours around Start, stretched toward the goal; each IDA* pass explores inside one contour.]*

The idea of Fig 5.21 (p. 194), redrawn as contours. DFS itself has no sense of direction; the f-fence gives it one.

### Worked example: IDA* on the tiny graph with h1

Our example (not in the book), checked by script. DFS tries neighbours in alphabetical order and never revisits a node already on its current path. "Pruned" means generated with f > cutoff.

| Pass | cutoff | DFS visits (g / f) | Pruned (f) | Result |
|---|---|---|---|---|
| 1 | 9 = h(S) | S (0/9) → B (4/9) → D (7/9) | A 10, C 11 from S; A 13 from B; C 12, E 12, G 11 from D | fail; smallest pruned f = **10** |
| 2 | 10 | S (0/9) → A (3/10) → B (5/10) → D (8/10), then back to A → E (9/10) → **G (10/10)** | C 13, E 13, G 12 from D; D 15 from E | **S-A-E-G, cost 10** |

Notice pass 2 reaches B by S-A-B at g = 5, although B's best g is 4. With no CLOSED list, IDA* does not know it has been there by a cheaper route. That is harmless here, but it is the seed of the drawback below.

With h = 0 instead, the cutoff climbs 0, 3, 4, 5, 6, 7, 8, 9, 10: **nine passes and 46 node visits** (1 + 2 + 3 + 4 + 5 + 6 + 8 + 10 + 7), against 7 picks for A* with h = 0. Each pass admits only one or two new nodes, which is the worst case the book warns about.

### Properties and drawbacks (pp. 193–195)

- **Space** grows linearly with depth, like DFS. No CLOSED list is needed if the current path is kept explicitly.

- **Parallelism.** It is easy to parallelise: give different successors (different partial solutions) to different machines.

- **Drawback 1: graphs with many routes.** In route finding there are many paths to the same node. Without CLOSED, IDA* expands an internal node once for every path that reaches it within the cutoff, and that can be combinatorially many. It is a good option when the number of combinations is small.

- **Drawback 2: tiny increments.** If each new cutoff admits only a few new nodes (worst case one per pass), the passes repeat almost all the earlier work. The book's trade-off: raise the cutoff by a fixed **δ** each time. Then the solution can be worse than optimal, but by at most δ. Fig 5.22 (p. 195): two goals fall inside the new cutoff, and since the search is depth first it may reach the dearer one first.

**[Common traps]**

- The new cutoff is the **minimum** f among pruned nodes, not "old cutoff + 1" and not the f of the deepest node.

- With the δ rule IDA* is no longer admissible; the extra cost is bounded by δ.

- "Linear space" refers to the DFS stack. Time can be far worse than A* on graphs with many paths to each node.

### Check yourself

**Q22.** 1. IDA* on the tiny graph with h1: the first two cutoffs, and the result?

**Q23.** 2. Why must the new cutoff be the smallest f that exceeded the old one?

**Q24.** 3. If the cutoff is raised by a fixed δ each pass, how bad can the answer be?

**Answers.**

*Q22.* 9 (= h(S)); the pass fails and the smallest pruned f is 10, so the next cutoff is 10, which finds S-A-E-G at 10.

*Q23.* Any larger jump could admit a dearer solution while a cheaper one lies between the two cutoffs; the depth-first pass might find the dearer one first. The minimum keeps IDA* admissible.

*Q24.* At most δ more than the optimal cost (Fig 5.22).

---

## §5.8 · Recursive Best First Search · pp. 195–196 — RBFS: best-first in linear space, with memory of what it gave up

**What broke.** IDA*'s DFS has no sense of direction *within* a pass: it goes down the first child, not the best one.

**Core idea (Korf, 1993).** Think of RBFS as a heuristic depth-first search that always goes down the **best** child, and **backtracks** as soon as the current node no longer leads to the best OPEN node. Its key trick: when it backtracks from a subtree, it **remembers** the best f-value found in that subtree by writing it onto the subtree's root, as a backed-up value:

```
backed-up f of a node  =  f(node)                                      for a node not yet expanded
                       =  min of the backed-up f of its children           for an expanded node
```

**Mechanics (p. 195).** While going down, RBFS keeps the best alternative it has passed over (the next-best value) as an **upper bound**. As long as the best child of the current node is within the bound, it keeps descending. When every child is costlier than the bound, it backs up the smallest child value to the current node, rolls back one level, and repeats the test there. It holds only one path (plus siblings) in memory, so its space is linear.

### Worked example: Fig 5.23 (p. 196), step by step

*[Figure: RBFS on Figure 5.23: the middle path is followed until every child of 58 exceeds 59; lowest values are backed up and the search moves to 59.]*

```
                 50
        /         |          \
      59        55→60         62
               /  |   \
             61   61   56→60
                     /   |    \
                   60   56→60  62
                       /  |   \
                    57→60 67   60
                   /  |   \
                 64  60   58→61
                         / |  \
                       63 61  62
 (x→y: value x backed up to y; RBFS then switches to 59 with bound 60)
```

Fig 5.23 redrawn (our layout; f-values from the book, verified on the page). Left: the search just before backtracking. Right: the root after backing up.

| # | Action | Children (f) | Best vs bound |
|---|---|---|---|
| 1 | expand 50 | 59, 55, 62 | go to 55; bound = 59 (best alternative) |
| 2 | expand 55 | 61, 61, 56 | 56 ≤ 59: go down |
| 3 | expand 56 | 60, 56, 62 | 56 ≤ 59: go down |
| 4 | expand 56 (lower) | 57, 67, 60 | 57 ≤ 59: go down |
| 5 | expand 57 | 64, 60, 58 | 58 ≤ 59: go down |
| 6 | expand 58 | 63, 61, 62 | best 61 > 59: back up **61** to 58 |
| 7 | at 57 | 64, 60, (58→)61 | best 60 > 59: back up **60** to 57 |
| 8 | at lower 56 | (57→)60, 67, 60 | 60 > 59: back up **60** |
| 9 | at upper 56 | 60, (56→)60, 62 | 60 > 59: back up **60** |
| 10 | at 55 | 61, 61, (56→)60 | 60 > 59: back up **60** |
| 11 | at the root | 59, (55→)**60**, 62 | switch to 59; its bound is now **60**, the remembered value of the abandoned subtree |

Checked by a small RBFS implementation on this tree: it backs up 61, 60, 60, 60, 60 and then asks to expand 59 with bound 60. This matches the book's description: it reverts to the left sibling 59 and revises the middle node's estimate from 55 to 60.

**Why remembering matters.** If the subtree under 59 turns out to cost more than 60, RBFS will come back to the middle subtree, and it knows exactly how promising it is (60), not the stale 55. Without the backed-up value it would keep revisiting a subtree it already knows is worse than it looked.

**Cost (p. 196).** Time is hard to characterise. In a large space RBFS may switch attention often, sometimes back and forth between the same two paths, regenerating the same subtrees. Experiments found it much slower on problems where the space grows only polynomially but the number of paths grows combinatorially. Like IDA*, it revisits nodes repeatedly: the price both pay for saving space.

**[Common traps (also Exercise 9)]**

- The value backed up is the **minimum** over the children, not the maximum and not the parent's own f.

- The bound when descending is the **best alternative seen so far** (the smallest f among all siblings on the way down), not the f of the parent.

- When RBFS switches to 59, the bound for 59's subtree is 60: the next-best alternative is now the remembered middle subtree.

**[Bridge to the next sections (p. 196)]**

CLOSED does two jobs: it stops the search from expanding nodes again, and it is how the path is reconstructed at the end. §5.9 prunes CLOSED but keeps both jobs, again paying with extra time.

### Check yourself

**Q25.** 1. In Fig 5.23, what value ends up on the middle child (55), and where does RBFS go next, with what bound?

**Q26.** 2. A node's children have f-values 63, 61 and 62. What value is backed up to it?

**Answers.**

*Q25.* 60. It switches to the left child 59, with bound 60 (the remembered value of the abandoned middle subtree).

*Q26.* 61, the minimum.

---

## Box 5.1 · When is CLOSED a problem? · pp. 196–198 — Grids, combinatorial paths, and DNA sequence alignment

**The usual expectation.** In an exponentially growing space, OPEN is much bigger than CLOSED, so OPEN is the memory problem.

**The exception.** When the underlying space is a **graph** with many routes to each node, as in route finding on a grid, the number of nodes grows slowly but the number of *paths* explodes. Then CLOSED becomes the bottleneck.

*[Figure: 3 by 4 grid A to L with arcs going right and down; path A-B-F-G-K-L highlighted.]*

```
 A → B → C → D
 ↓   ↓   ↓   ↓
 E → F → G → H
 ↓   ↓   ↓   ↓
 I → J → K → L     10 paths A→L = 5!/(2!·3!)
```

The Box 5.1 lattice redrawn (p. 197): arcs go right and down. One of the paths (A-B-F-G-K-L) is highlighted.

**The 10 paths from A to L** (book's list, re-enumerated by script):

ABCDHL · ABCGHL · ABCGKL · ABFGHL · ABFGKL · ABFJKL · AEFGHL · AEFGKL · AEFJKL · AEIJKL

**Count in an (n+1) × (m+1) grid:** (n + m)! / (n! m!). Every path makes n moves down and m moves right in some order; choose which of the n + m moves are the "down" ones.

Here n = 2, m = 3: 5! / (2! 3!) = 120 / 12 = **10**.

**Why this hurts.** The problem size grows only quadratically (the number of grid points), but DFS or IDA* explore paths, and there are combinatorially many. The book says a 25 × 25 grid has about 10^(14) paths. Meanwhile CLOSED grows quadratically while OPEN (the frontier, a diagonal line across the grid) grows only linearly. So for large problems it is CLOSED that eats memory, and algorithms that prune CLOSED are valuable.

A check on the 10^(14): if "25 × 25" means 25 × 25 cells (26 × 26 points), the count is 50! / (25! 25!) ≈ 1.26 × 10^(14). If it means 25 × 25 points, it is 48! / (24! 24!) ≈ 3.2 × 10^(13). Either way, about 10^(13)–10^(14).

### Sequence alignment (Korf et al., 2005; Korf and Zhang, 2000)

**The problem.** Computational biology needs to line up two DNA sequences, allowing gaps to be inserted in either one, so that the alignment is as cheap as possible. The book's costs: **mismatch = 1, gap = 2, match = 0**.

**The book's example (p. 197).** ACGTACGTACGT and ATGTCGTCACGT are best aligned with two gaps:

| seq 1 | A | C | G | T | A | C | G | T | – | A | C | G | T |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| seq 2 | A | T | G | T | – | C | G | T | C | A | C | G | T |  |
| cost | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | **= 5** |

One mismatch (the second characters, C and T, which the book points out) plus two gaps: 1 + 2 + 2 = **5**, the cost the book gives. The worst alignment puts all 12 characters of one sequence against gaps and then all 12 of the other: 24 gaps, cost 48 (our arithmetic).

**Something the book does not say (checked by script):** with these costs the best alignment is *not unique*. Aligning the sequences straight, with no gaps, gives five mismatches (positions 2, 5, 6, 7, 8) and also costs 5. Exactly these two alignments achieve 5. Change the costs and the tie breaks, which is why Exercise 10 asks for user-adjustable costs.

### Alignment as path finding (Needleman and Wunsch, 1970)

Put one sequence along each axis of a grid like the one above, and add a **diagonal** arc in every cell. A path from the top-left to the bottom-right corner *is* an alignment:

- a **diagonal** move aligns the next character of each sequence: cost 0 if they are the same, 1 if not;

- a **horizontal** or **vertical** move consumes a character from one sequence only, against a gap: cost 2.

The cheapest alignment is the cheapest corner-to-corner path. The value at each grid point (i, j) is g*(i, j): the cost of the best alignment of the first i characters of one sequence with the first j of the other. Dynamic programming fills it in with

```
g*(i, j) = min( g*(i−1, j−1) + (0 if same character, else 1),
                g*(i−1, j) + 2,
                g*(i, j−1) + 2 )
```

*[Figure: Alignment grid for ACGTA against CGTAC; optimal path of cost 4 highlighted.]*

Our small example (not in the book): ACGTA down the side, CGTAC across the top. Solid teal diagonals are matches (cost 0); dashed diagonals are mismatches (cost 1); straight moves are gaps (cost 2). The number at each point is g*. The highlighted path costs **4**: ACGTA– over –CGTAC (gap, four matches, gap). Going straight down the diagonal would cost 5 (five mismatches).

**Why this belongs in a search chapter.** For long sequences the grid has (length)² points, and real problems align several sequences: n sequences give an **n-dimensional** grid (p. 198). Storing every visited point (CLOSED) becomes the memory limit, while the frontier (OPEN) stays thin. That is exactly the situation §5.9 attacks.

### Check yourself

**Q27.** 1. How many right/down paths cross a grid of 3 × 3 points (n = m = 2)?

**Q28.** 2. With mismatch 1, gap 2 and match 0, what does the book's alignment of ACGTACGTACGT and ATGTCGTCACGT cost, and is it the only optimum?

**Q29.** 3. Why is CLOSED, not OPEN, the memory problem in grid-like spaces?

**Answers.**

*Q27.* (2 + 2)! / (2! 2!) = 24 / 4 = 6.

*Q28.* 5 (one mismatch, two gaps). It is not unique: the gap-free alignment has five mismatches and also costs 5.

*Q29.* The number of grid points grows quadratically and CLOSED holds the visited ones, while OPEN is only the frontier, a diagonal line that grows linearly.

---

## §5.9 · Pruning the CLOSED list · pp. 198–202 — Keep CLOSED's two jobs, drop most of CLOSED

**Job 1: stop re-expansion.** A CLOSED node can only be expanded again if some OPEN node regenerates it as a child. Chapter 2's DFS (Fig 2.18) handled this with removeSeen, which checked new nodes against what had been seen. The other way is to never *regenerate* old nodes at all. For the search to "leak back" into CLOSED it must pass through the children of OPEN nodes, so it is enough to stop each expanded node from generating successors that lie "behind" it (p. 198).

**The condition that makes this safe: consistency.** By L7 (§5.6.1), with a consistent heuristic every CLOSED node already has its best path. So A* never needs to generate a CLOSED node again; nothing is lost by refusing to.

**Job 2: reconstruct the path.** If CLOSED is thrown away, the parent pointers go with it. Both algorithms below keep a few **relay** nodes and rebuild the path afterwards by divide and conquer.

### §5.9.1 Divide-and-Conquer Frontier Search, DCFS (pp. 198–199)

**No leaking back, without CLOSED (Korf and Zhang, 2000).** Each node on OPEN carries a **tabu list** of disallowed successors. When X is generated as a successor of Y, Y goes on X's tabu list; if X is generated again from Z, Z goes on it too. In other words, every expanded node is put on the tabu list of each of its successors, and expansion generates only non-tabu successors. Every arc is then traversed once, in one direction only, so the search can only move forward. (Footnote 3: Korf's group describes such arcs as marked "used".)

**Q30.** Illustration on the tiny graph (ours, using the h1 expansion order S, B, D, A, E, G)

**Relay nodes for the path.** Each OPEN node stores a pointer to a **relay** node roughly **halfway** along its path from Start. Halfway can be judged as the point where a node's g-value is close to its h-value. Every OPEN node beyond halfway points to its own relay; different OPEN nodes can have different relays (Fig 5.24, p. 199).

**Reconstruction.** When DCFS picks the goal it knows the solution *cost* but not the path, only the goal's relay. It then calls itself twice: Start → Relay, and Relay → Goal. Each of those calls finds its own halfway relay, and so on, until the full path is rebuilt.

*[Figure: DCFS keeps only the frontier; each frontier node points to a relay node about halfway back to Start.]*

The idea of Fig 5.24 (p. 199), redrawn.

**Time (p. 199).** If T(d) is the time to search a path of length d, DCFS spends

```
T(d) + 2*T(d/2) + 4*T(d/4) + ... + k*T(d/k),   where d/k = 1
  = T(d) * lg(T(d))       (book's claim)
  for T(d) = b^d:  O(b^d * d)    "about d searches instead of one"
```

Each level of the recursion halves the path length and doubles the number of searches. The book concludes that divide-and-conquer reconstruction in an exponential space costs roughly the equivalent of d searches instead of one.

Our own check, not the book's: for linear T(d) = d the sum is d·lg d, which is exactly T(d)·lg T(d). For T(d) = b^(d) the first term dominates (2·b^(d/2) is tiny next to b^(d)), so O(b^(d)·d) is a safe but generous upper bound. In an assignment or the exam, quote the book's answer.

**Origin.** Divide-and-conquer reconstruction comes from dynamic programming for sequence comparison (Hirschberg, 1975; Myers and Miller, 1988), before memory limits pushed researchers toward A* variants.

### §5.9.2 Sparse-Memory Graph Search, SMGS (pp. 200–202)

**Different idea (Zhou and Hansen, 2003).** Instead of changing how OPEN nodes generate successors, keep just the **boundary** of CLOSED: the CLOSED nodes that still have at least one neighbour (successor) on OPEN. Each expanded node keeps a counter of its children on OPEN, decremented each time one of those children is expanded. While the counter is positive the node is on the boundary; at zero it joins the **kernel**.

**Why the kernel can go.** Kernel nodes can only be reached through boundary nodes. So checking new successors against the boundary is enough to stop leaking back, and the kernel can be pruned (Fig 5.25, p. 200).

**Three kinds of node.** Kernel: expanded, and all its successors expanded. Boundary: expanded, some successors still on OPEN. OPEN: generated, not yet expanded. Kernel + boundary = CLOSED. Initially Start is marked as a relay.

*[Figure: SMGS: kernel inside, boundary layer around it, OPEN frontier outside.]*

The idea of Figs 5.25 and 5.26 (pp. 200–201), redrawn.

**PruneClosed** is called only when SMGS senses it is **running out of memory** (p. 201). Paraphrasing its steps:

1. For every node on OPEN, mark the corresponding boundary nodes as relay nodes.

2. For each boundary node, follow back pointers to the most recent relay node and set an ancestor pointer to it. (The first time, that is Start.)

3. Delete every kernel node that is not a relay node.

4. Carry on picking and expanding nodes from OPEN.

**Many relay layers.** On a large problem PruneClosed may run several times, leaving several relay layers. When the goal is picked SMGS has a **Sparse Solution Path** from Start through the relays; it then solves each segment between consecutive relays recursively to get the **Dense Solution Path** (Fig 5.27, p. 202, shows three segments, one never pruned). Between prunings it behaves exactly like A*.

|  | DCFS | SMGS |
|---|---|---|
| How leaking back is stopped | OPEN nodes carry tabu lists, so only forward successors are generated | Keeps a boundary layer of CLOSED; leaves OPEN alone |
| When CLOSED is pruned | All the time, as it goes | Only when memory runs low |
| Relays | One relay per OPEN node, near halfway | A whole relay layer per PruneClosed call |
| Reconstruction splits the problem into | 2 parts, recursively | as many parts as there were PruneClosed calls |

Comparison paraphrased from p. 202. Pruning only when necessary saves reconstruction work; allowing many relay layers lets SMGS handle larger problems.

### Check yourself

**Q31.** 1. DCFS on the tiny graph (h1 order S, B, D, A, E): what is A's tabu list when A is expanded, and what does A generate?

**Q32.** 2. In SMGS, which CLOSED nodes form the boundary, and why may the kernel be deleted?

**Q33.** 3. DCFS vs SMGS: when does each prune CLOSED?

**Answers.**

*Q30.* 

| Expand | Its tabu list | Successors generated | Tabu lists afterwards |
|---|---|---|---|
| S | {} | A, B, C | A {S}, B {S}, C {S} |
| B | {S} | A, D (not S) | A {S, B}, D {B} |
| D | {B} | C, E, G (not B) | C {S, D}, E {D}, G {D} |
| A | {S, B} | E only | E {D, A} |
| E | {D, A} | G only | G {D, E} |
| G | goal picked |  |  |

 No expansion ever generates an already-expanded node, and no CLOSED list was consulted. The cost updates (E to 9, G to 10) happen exactly as in A*.

*Q31.* {S, B}. It generates only E.

*Q32.* Boundary: expanded nodes with at least one successor still on OPEN. Kernel nodes can only be reached through boundary nodes, so checking against the boundary stops leaking back; the kernel (except relay nodes) can go.

*Q33.* DCFS all the time, as it goes; SMGS only when PruneClosed senses that memory is running low.

---

## §5.10 · Pruning the OPEN list · pp. 202–206 — When OPEN is the problem: bounds, beams and a beam stack

Pruning CLOSED suits spaces that grow polynomially with depth, where OPEN stays small, often linear. When the space grows **exponentially**, OPEN holds most of the memory, so OPEN must be pruned (p. 202).

### §5.10.1 Breadth First Heuristic Search, BFHS (pp. 202–203)

**Idea (Zhou and Hansen, 2004).** Breadth First Search drowns in memory because it is uninformed. Suppose we know an **upper bound U** on the optimal cost, for example from a cheap Beam Search that uses only h(n). Since f(n) is a lower bound on any solution through n, every node with **f(n) > U** can be thrown away: no solution through it can beat one we already have. BFHS explores breadth first but prunes those nodes. A better heuristic gives tighter f-values, so more is pruned.

**Properties (p. 203).** **Complete and admissible**, because a pruned node cannot be on an optimal path. It has been shown to need **less memory for OPEN** than A*, but it **may expand more nodes** than A*. Its OPEN is largest around the **halfway mark** and then shrinks, because near the goal h contributes less, f becomes accurate, and fewer nodes stay under U.

**[Why breadth first beats best first on memory here]**

A* must keep every OPEN node because any of them might be needed next. BFHS processes one layer at a time, and with U in hand it only keeps a layer's nodes that could still be on an optimal path. Fig 5.28 (p. 203) compares the three frontiers: Breadth First OPEN (a big circle around Start), Best First OPEN, and the BFHS OPEN cut off by the bound on f.

### §5.10.2 Beam Search and Divide and Conquer Beam Search, DCBS (pp. 203–204)

**Beam Search with f-values** prunes OPEN much harder (Fig 5.29). With a consistent heuristic f only increases toward the goal, so "move only to better nodes" would get stuck. Instead Beam Search keeps the best **w** nodes at each level (the beam width). Memory is proportional to **d·w**, linear in depth. The price: it is **inadmissible**, and not even guaranteed to find a solution (p. 204).

**Q34.** Illustration: Beam Search on the tiny graph with f = g + h1 (ours, checked by script)

**Adding §5.9's trick.** BFHS and Beam Search both still keep the full CLOSED list. Pruning CLOSED gives **Divide-and-Conquer BFHS (DCBFHS)** and **Divide-and-Conquer Beam Search (DCBS)**. Because they go layer by layer, only four layers are ever needed (Fig 5.30, p. 205):

*[Figure: DCBS keeps four layers of width w: RELAY, CLOSED, OPEN and CLOSED, and OPEN.]*

The idea of Fig 5.30 (p. 205), redrawn. (The figure's heading says "Divide and Conquer BFHS keeps four layers" while the caption says DCBS; the four-layer scheme applies to both.)

- **Current layer:** partly expanded, so it holds both CLOSED and OPEN nodes.

- **Next layer:** a partly formed OPEN.

- **Previous layer:** only CLOSED nodes. The previous and current layers together form the boundary that stops leaking back.

- **RELAY layer:** around the halfway point; OPEN nodes point to it for reconstruction. Before the search crosses halfway, those pointers point to Start.

**Memory.** DCBS keeps at most w nodes in each of the four layers: **4w, a constant**. It can search to any depth in constant memory, so w can be set as large as resources allow. Its one problem: it is **incomplete** (p. 204).

### §5.10.3 Beam Stack Search, BSS (pp. 204–206)

**What broke.** IDA* and RBFS are slow partly because they follow one path at a time and leave most of the memory unused. Beam Search follows w paths at once, but like Hill Climbing it cannot switch paths midway, so it is incomplete.

**Idea (Zhou and Hansen, 2005).** Beam Search **with backtracking**. Like Beam Search it may prune nodes it shouldn't, but it keeps enough information to come back for them later. At each level it sorts nodes on f and records the range of f-values it let into the beam as a half-open window **[f_{min}, f_{max})**, on a separate stack: the **beam stack** (Fig 5.31, p. 206).

- **f_{max}** is the lowest f among the nodes pushed out of the beam at that level.

- **On backtracking to a level**, slide its window: new f_{min} ← old f_{max}, and new f_{max} ← U (the current upper bound). f_{max} is lowered again only if more nodes fall in the window than the beam can hold.

- Repeating this, BSS systematically covers the whole space A* would have explored, never going beyond U.

Toy example of one level's window (ours, not the book's)

| Moment | Nodes at this level, sorted by f | Window | Nodes in the beam (w = 2) |
|---|---|---|---|
| first visit | 10 11 \| 12 14 15 | [10, 12) | 10, 11 (12 is the lowest pushed out, so f_{max} = 12) |
| later, a solution of cost 15 is found, so U = 15 | the search continues, looking for something cheaper |  |  |
| backtrack to this level | 12 14 | [12, 15) | 12, 14 (both fit, so f_{max} stays U; 15 is excluded since it cannot beat U) |
| backtrack again | none | [15, 15) | empty: this level is exhausted, backtrack further up |

**An anytime algorithm (p. 206).** At first BSS behaves like Beam Search. Each time it finds a solution cheaper than U it lowers U. From the first solution on, it can hand back the best solution so far whenever asked, while it keeps looking for better ones. Because it explores lowest f first, it is likely to find the best solution early.

**Properties.** A **complete and admissible** version of Beam Search. Like Beam Search with a CLOSED list, its space is **linear in depth**. Adding divide and conquer gives an algorithm that is complete, admissible and almost constant in space: §5.11.

### Check yourself

**Q35.** 1. Beam Search with w = 1 and f = g + h1 on the tiny graph: what path does it return?

**Q36.** 2. Beam Stack Search: a level's window was [10, 12) and later U = 15. On backtracking, what is the new window?

**Q37.** 3. How much memory does DCBS need, and what does it give up?

**Answers.**

*Q34.* 

| Level | Candidates (f) | Beam w = 1 | Beam w = 2 |
|---|---|---|---|
| 1 | A 10, B 9, C 11 | B | B, A |
| 2 | w = 1: A 13, D 9 · w = 2: D 9, E 10 | D | D, E |
| 3 | w = 1: C 12, E 12, G 11 · w = 2: G 10 (via E), C 12 | G at **11** (S-B-D-G) | G at **10** (S-A-E-G) |

 With w = 1 the beam discards A at level 1 and can never get back to it, so it returns a dearer path. With w = 2 it happens to keep A. Nothing guarantees that in general. A cheap run like the w = 1 one is also exactly how BFHS could obtain its upper bound U = 11.

*Q35.* S-B-D-G at 11. It drops A at level 1 and can never return to it.

*Q36.* [12, 15): new f_{min} = old f_{max}, new f_{max} = U (lowered only if more nodes fall in the window than the beam holds).

*Q37.* At most w nodes in each of four layers: 4w, constant. It is incomplete.

---

## §5.11 · Divide and Conquer Beam Stack Search · pp. 206–208 — DCBSS: four layers, a beam stack, and regeneration

**Idea (Zhou and Hansen, 2005).** Combine DCBS (four layers of width w: RELAY, CLOSED, OPEN and CLOSED, OPEN) with BSS (a beam stack of [f_{min}, f_{max}) per layer). Fig 5.32 (p. 207) shows the four layers deep inside the search, under the upper bound U.

**Space.** Strictly, not constant: the beam stack grows linearly with depth. But it stores only two numbers per layer, far less than a node's state. The number of **nodes** kept is constant, **4w**, so w can be large.

**Backtracking without the layers.** Unlike DCBS, DCBSS may backtrack, for completeness. But it has "burnt its bridges": the earlier layers are gone. So it does not backtrack chronologically. It **regenerates** the layer it needs by searching forward again from the relay, using the stored f_{min} and f_{max} of each layer to admit exactly the same nodes as before.

**Start with a finite U.** Without one, DCBSS can loop on an **undirected** graph, exploring the same nodes again and again: it does not keep a complete boundary layer, so the search can leak back to nodes it saw earlier. A suitable U stops this, because each trip round a loop raises a node's g, and once f > U the node is pruned (footnote 4 credits this to I. Murugeswari; the text points to "Exercise 5.11", which should be Exercise 12).

**Reconstruction can wait.** Divide-and-conquer reconstruction needs memory too, so it can be postponed to a convenient moment, such as when backtracking is needed. Meanwhile the algorithm only tracks the best solution cost and uses it to tighten U.

**Verdict (p. 208).** DCBSS is **complete and admissible with almost constant space**. It can search very deep spaces without running out of memory, and the larger w is, the less often it needs to backtrack.

### Check yourself

**Q38.** 1. Is DCBSS's memory truly constant?

**Q39.** 2. Why must DCBSS start with a finite upper bound U on an undirected graph?

**Answers.**

*Q38.* Its node count is: 4w. The beam stack grows linearly with depth but holds only two numbers per layer, hence "almost constant".

*Q39.* It keeps no complete boundary, so it can leak back and loop over the same nodes. Each trip round a loop raises g; with finite U the node's f eventually exceeds U and it is pruned (Exercise 12 shows the loop).

---

## §5.12 · Discussion · pp. 208–209 — The chapter in one page

1. **Optimal but blind:** Branch & Bound (or Dijkstra) extends the cheapest candidate.

2. **Add a pull toward the goal:** A*. It is admissible when h underestimates, and stays optimal even when h misjudges which candidate is nearer the goal.

3. **Consistent h** (underestimates every move): A* finds the optimal path to each node it expands.

4. **A*'s weak spot is space**, because heuristics are rarely perfect. IDA* (iterative deepening on f) and RBFS (best first with backtracking) use linear space, but both suffer on graphs with many paths to each node.

5. **Sequence alignment** made this pressing. Answer: prune CLOSED and rebuild the path by divide and conquer, an idea taken from dynamic programming.

6. **Exponential spaces:** prune OPEN. Beam Search has linear space but is incomplete; the beam stack adds backtracking and makes it anytime; combining it with divide and conquer gives DCBSS with almost constant space.

7. **Every one of them trades time for space.** In practice you choose the trade-off that fits the problem.

8. All of these treat problem solving as a trajectory through a space of states or solutions. Chapter 6 instead breaks a problem into sub-problems that can be solved independently.

---

## Summary — Properties of every algorithm, as the book states them

"Not stated" means the book does not say it; we have not filled the gap from other sources except where marked.

| Algorithm | Complete? | Optimal (admissible)? | Time | Space | Conditions, remarks |
|---|---|---|---|---|---|
| British Museum | yes | yes | explores everything | everything | "mindlessly expensive" (p. 168) |
| Branch & Bound | yes | yes | tends to be exponential | tends to be exponential | estimates must be lower bounds; uninformed, no direction; generalises BFS (p. 177) |
| Dijkstra | finds shortest paths to all nodes | yes | not stated | not stated | needs the whole graph; no goal direction (pp. 178–179) |
| A* | yes, even on infinite graphs (L3) | yes (L4) | perfect h: linear; otherwise can be exponential | same as time | needs A1 finite branching, A2 k > ε, A3 h ≤ h* (pp. 185–192). Better h, fewer nodes (L6). Consistent h: no CLOSED updates (L7) |
| Weighted A* (f = g + k·h) | not stated | no guarantee for k > 1 | explores less | – | k → 0 like B&B, large k like Best First (p. 193) |
| IDA* | not stated | yes, cutoff raised to the next lowest f (p. 193); within δ if raised by δ (p. 194) | more than A*; re-expands nodes reached by many paths | linear in depth | parallelises easily (pp. 193–195) |
| RBFS | not stated | not stated | hard to characterise; can be much slower | linear (one path) | backed-up f-values (pp. 195–196) |
| DCFS | not stated | not stated (behaves like A*) | T(d)·lg T(d); O(b^(d)·d) for T(d) = b^(d) | no CLOSED; relay per OPEN node | needs a consistent h (pp. 198–199) |
| SMGS | not stated | not stated (like A* between prunings) | extra recursive reconstruction | prunes the kernel when memory runs low | pp. 200–202 |
| BFHS | yes | yes | may expand more nodes than A* | less OPEN than A*; peaks near halfway | needs an upper bound U (pp. 202–203) |
| Beam Search (f) | no | no | – | ∝ d·w | p. 204 |
| DCBS | no | no | – | 4w nodes, constant | p. 204 |
| Beam Stack Search | yes | yes; anytime | – | linear in depth | window [f_{min}, f_{max}) per level (pp. 205–206) |
| DCBSS | yes | yes | extra regeneration and reconstruction | 4w nodes + 2 numbers per layer: "almost constant" | start with a finite U on undirected graphs (pp. 206–208) |

---

## Comparison — Khemani vs Russell & Norvig (and most slides)

**[Same ideas, different conventions: know both]**

| Topic | Khemani, Ch 5 | Russell & Norvig style |
|---|---|---|
| Goal test | When a node is **picked** from OPEN (Fig 5.2 l. 7, Fig 5.14 l. 9; our B&B line 5, A* line 6) | Same for uniform-cost search and A*. (R&N's breadth-first search tests on generation, which is fine only for unit costs.) |
| Cheaper path to an expanded node | Updated **in place** on CLOSED, then PropagateImprovement | Usually **reopened**: put back on OPEN (or, with tree search, simply a duplicate) |
| The word "admissible" | The **algorithm** A* is admissible when h(n) ≤ h*(n) (p. 181) | The **heuristic** is admissible |
| Optimal cost | f*(S) | C* |
| Consistency | "Monotone property": h(m) − h(n) ≤ k(m, n) (5.7) | "Consistent": h(n) ≤ c(n, a, n′) + h(n′) |
| Better heuristic | "More informed": h2(n) **>** h1(n) for all n (L6) | "Dominates": h2(n) **≥** h1(n) |
| Edge-cost condition | k(m, n) > ε (A2), with the Zeno footnote | Step costs ≥ ε for completeness of uniform-cost search |
| Node representation | One copy per node, explicit parent pointer | Search-tree nodes with parent pointers |
| RBFS | Defined through backed-up values and an upper bound, no line-numbered code | Full recursive pseudocode with an f_limit argument |
| Memory-bounded search | IDA*, RBFS, then DCFS, SMGS, BFHS, DCBS, BSS, DCBSS | IDA*, RBFS, MA*/SMA*; the divide-and-conquer and beam-stack family is not covered |

For this course follow Khemani's conventions in hand traces, especially the no-reopening rule and goal-on-pick.

Want to see g, h and f visually? [Red Blob Games' introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html) animates BFS, Dijkstra, greedy best-first and A* on grids (it uses the reopening convention). Prof. Khemani's own lectures are on the [NPTEL course page](https://nptel.ac.in/courses/106106226).

---

## Checks — Misprints and doubtful readings in Chapter 5

Collected in one place so you can mark your copy of the book. Each was verified on the page.

| Page | What is printed | What is meant / what to use |
|---|---|---|
| 174 | "select 350 and 800 from row 1" | 360 (the table and the formula use 360) |
| 176 | LB with CM = 9010 / 2 = 4505 (twice) | The same terms add to **9220 / 2 = 4610** |
| 176 | Fig 5.6: both children of the middle GM node labelled ¬GD | The 6430 child is GD (its tour C-B-M-G-D-C uses G–D) |
| 176 | Fig 5.6: estimate 7380 for (CB, ¬BG, ¬GM) | **Unverified.** We get 5990 for its only tour and 5860 for the row bound; either way above 5250 |
| 184 | Fig 5.14 (A*): g(start) never set; PropagateImprovement sets g(s) but not f(s) | g(start) = 0; also set f(s) ← g(s) + h(s) |
| 189 | L6 conclusion: "A_{2} terminates without expanding L … A_{2} must expand L" | A_{1} in both places |
| 191–192 | L7 proof: n_{L−1} three times | n_{L+1} |
| 193 | Fig 5.20 (IDA*) line 2: the loop condition joins its two tests with "or" | while the goal is not found *and* new nodes still exist |
| 197 | "A 25 × 25 grid would have 10^(14) paths" | True for 25 × 25 cells (≈ 1.26 × 10^(14)); for 25 × 25 points it is ≈ 3.2 × 10^(13) |
| 199 | DCFS time sums to T(d)·lg T(d), O(b^(d)·d) | Exact for linear T; a generous upper bound for exponential T (our note). Quote the book in an assignment or the exam |
| 205 | Fig 5.30 heading "Divide and Conquer BFHS"; caption "DCBS" | The four-layer scheme applies to both |
| 207, 212 | "see Exercise 5.11"; Exercise 12 says "Figure 5.37" | Exercise 12, and Fig 5.38 (the graph with A, …, I) |
| 211 | Fig 5.35: the edge E–H is drawn without a weight | Unknown. The answer to Ex 2 depends on it (S-E-H-L-R-G for weights up to 43, else 174 via B, C, J); assume one and say so |
| 211 | Fig 5.36: start _ 3 2 / 1 4 8 / 7 5 6, goal 1 2 3 / 8 _ 4 / 7 6 5 | This goal **cannot be reached** from this start: inversion counts 8 and 7 have different parity, and a BFS exhausts all 181,440 reachable states (verified on the page; derived by script). Ex 4's heuristic question still works |

---

## Exercises · pp. 209–213 — Exercises guide: what each one tests, and how to start

Try each one before opening it. The book prints no answers: every answer below is marked as derived (ours), and every one with numbers was re-run by script.

**Q40.** **Ex 1** (pp. 209–210, Fig 5.33): redraw the graph after A* expands N

**Q42.** **Ex 2** (pp. 210–211, Figs 5.34 and 5.35): A* from S to G with the Manhattan heuristic, 1 grid unit = 10 km

**Q45.** **Ex 3** (p. 210): is Manhattan distance monotone here? Euclidean?

**Q47.** **Ex 4** (pp. 210–211, Fig 5.36): a better 8-puzzle heuristic

**Q49.** **Ex 5** (p. 211): Weighted A* on the 8- and 15-puzzles

**Q50.** **Ex 6** (p. 211): Arvind's claim with "edge cost > 0"

**Q52.** **Ex 7** (pp. 211–212): show that n in L7 is n_{L+1}

**Q54.** **Ex 8** (p. 212): which is easiest to parallelise: Best First, A*, IDA*, RBFS?

**Q56.** **Ex 9** (p. 212, Fig 5.37): RBFS, two more expansions

**Q58.** **Ex 10** (p. 212): a sequence alignment program

**Q59.** **Ex 11** (p. 212): Beam Stack Search vs A* on a city map

**Q60.** **Ex 12** (pp. 212–213): DCBSS with beam width 2

**Answers.**

*Q40.* **Tests:** the three cases of Fig 5.14 and PropagateImprovement, exactly like Figs 5.15/5.16. **Approach:** N is on OPEN with g = 60. For each edge out of N compute 60 + cost, classify the neighbour (new, OPEN, CLOSED) and compare with its current g. For every CLOSED node that improves, follow its children and pass the saving on, recursing through CLOSED nodes only. Redraw with new g-values and parent arrows. **Hint:** two of N's neighbours are CLOSED nodes with g = 80. Check both. Where an arrow has no cost label, the figure intends the cost to be the difference of the two g-values. The two dashed "New" nodes simply get 60 + their edge costs. *Answer (derived, not the book's; re-run by script)* We read Fig 5.33 from the page. Arrow costs not printed were taken as the difference of the two g-values, as the exercise intends. N (g 60) moves to CLOSED; its neighbours are the CLOSED 80 to its left (edge 10), the CLOSED 50 above (edge 10, its parent), the CLOSED 80 to its right (edge 15) and two New nodes (edges 15, 20). 

| Node (old g) | New g, new parent | Why |
|---|---|---|
| New (left), New (right) | 75, 80; parent N; on OPEN | 60 + 15, 60 + 20 (case new) |
| CLOSED 80, left of N | **70**, parent N | 60 + 10 < 80 (case CLOSED) → PropagateImprovement |
| CLOSED 90 | **80**, parent: the 70 node | 70 + 10; CLOSED, so propagate again |
| CLOSED 100 (far left) | **95**, parent: the 80 (was 90) node | 80 + 15; CLOSED, propagate again |
| OPEN 120, 110, 115 (children of that node) | **115, 105, 110** | 95 + 20, 95 + 10, 95 + 15 (115 via 90's edge of 30 also gives 110) |
| OPEN 100 below the 90 node | **90**, parent: the 70 node | 70 + 20 |
| CLOSED 80, right of N | **75**, parent N | 60 + 15 → propagate |
| OPEN 100 below it, OPEN 97 | **95** and **95**; 97's parent becomes the 75 node | 75 + 20 and 75 + 20 (97 came from 55 + 42) |
| Everything else (0, 20s, 30, 35, 40s, 50, 55, 60, 70, 75, 80 and 90 near the 60 node) | unchanged | no cheaper route through N; e.g. 50 + … is already below 60 + 10 |

*Q42.* **Tests:** a complete hand trace: OPEN/CLOSED with f-values at termination, order of closing, parent pointers and any reassignments. **Approach:** read each node's grid position, compute h = 10 × (|Δcolumn| + |Δrow|) to G, then run Fig 5.14 with a table (node, parent, g, h, f). Note every time a parent changes. **Hint:** G sits at the bottom-right grid point, so h(S) = 10 × (8 + 6) = 140. Two parent reassignments happen on OPEN; none on CLOSED (see Ex 3 for why). *Answer key to check against (ours, not in the book)* We read the node positions and all 26 edge weights off Fig 5.34 and ran A* by script. h-values: S 140, A 110, B 100, C 80, D 120, E 50, F 120, H 80, K 60, I 100, J 80, L 100, M 70, N 40, O 80, P 50, Q 10, R 60, T 20, G 0. Closing order (f): S 140, D 145, I 151, M 153, P 156, A 167, B 168, F 169, K 170, L 172 and C 172 (a tie; the order depends on your tie rule), H 173, N 177, O 178, G 179. OPEN updates: E 142 → 132 (via C), Q 172 → 169 (via N). Path **S-D-A-B-K-N-G, cost 25 + 32 + 11 + 42 + 27 + 42 = 179**. Status: the book prints no answer. The inputs were read from the page and the run derived by script; treat it as a check, not as the book's answer. *The second graph, Fig 5.35 (p. 211): derived answer* The exercise says "the two graphs"; the second is Fig 5.35. We read it on the same 10 km grid: S (0,0), B (2,1), C (4,1), A (6,0), D (7,1), E (0,2), H (1,3), I (3,3), J (4,3), F (6,3), K (7,3), L (3,4), M (5,4), N (0,5), O (2,5), P (7,5), Q (1,6), R (4,6), G (8,6) (column, row). Edges: S–B 32, S–E 27, B–C 26, B–I 33, C–A 40, C–J 21, A–D 26, D–F 37, F–K 12, E–I 42, H–L 30, H–N 36, J–L 22, L–R 31, M–F 23, M–K 34, M–P 35, M–R 35, K–P 22, P–G 27, N–Q 28, Q–O 23, O–R 34, R–G 42, and **E–H, which is drawn with no weight** (see Misprints). h (Manhattan × 10): S 140, B 110, C 90, A 80, D 60, E 120, H 100, I 80, J 70, F 50, K 40, L 70, M 50, N 90, O 70, P 20, Q 70, R 40, G 0. **The answer depends on the missing weight x of E–H.** The best route is S-E-H-L-R-G = 130 + x if x ≤ 43, otherwise S-B-C-J-L-R-G = 174. With the smallest weight consistent with the grid, x = 20 (E and H are two grid units apart), A* closes S 140, B 142, I 145, E 147, H 147, L 147, C 148, R 148 (J improves on OPEN 169 → 149), J 149, G 150, and returns **S-E-H-L-R-G, 150**. With x ≥ 44 it returns S-B-C-J-L-R-G, 174. (Script-checked for x = 20, 25, 30, 40, 43, 44, 45, 60; ties broken lowest f, then goal, then earliest inserted.) In an answer, state the weight you assume.

*Q45.* **Tests:** the monotone condition (5.7) on a concrete graph. **Approach:** for every edge m–n check h(m) − h(n) ≤ k(m, n) in both directions. Faster: the condition holds on an edge whenever the edge's cost is at least 10 × the Manhattan (or straight-line) distance between its endpoints. Why? **Hint:** the difference of two distances to G is at most the distance between the two points (triangle inequality). Then compare that distance with the printed edge weight. *Answer (derived; script-checked)* **Yes for both heuristics, on both graphs** (on Fig 5.35, for every printed edge, and for E–H whenever its weight is at least 20). Reason: Manhattan distance obeys the triangle inequality, so |h(m) − h(n)| ≤ 10 × (Manhattan distance between m and n). Every edge in both figures costs at least that (for example Fig 5.35's H–L: H (1,3), L (3,4), 10 × 3 = 30 = its weight, the tightest case). So h(m) − h(n) ≤ k(m, n) on every edge. Euclidean distance is never larger than Manhattan distance and also obeys the triangle inequality, so the same argument works. A script checked every edge for both heuristics and found no violation.

*Q47.* **Tests:** designing an informative but still admissible heuristic (it is what is often called "linear conflict"). **Setup:** start rows [blank, 3, 2] / [1, 4, 8] / [7, 5, 6]; goal rows [1, 2, 3] / [8, blank, 4] / [7, 6, 5]. The pairs {2, 3}, {4, 8} and {5, 6} are each in their goal row but in the wrong order. **Hint:** Manhattan distance lets two tiles in the same row slide past each other, which the puzzle forbids. One of them must leave the row and come back. How many moves does that add at least? Then argue that adding it keeps h ≤ h*. *Answer (derived) and a problem with the figure* **The heuristic.** Manhattan distance of the start state: tiles 1, 2, 3, 4, 5, 6 are one move away from their goal squares, tile 8 two, tile 7 zero: **8**. Manhattan distance lets two tiles in the same row slide through each other. For each pair in its goal row but in reversed order, one tile must step out of the row and back, which costs at least 2 extra moves, and the pairs {2, 3}, {4, 8}, {5, 6} need disjoint extra moves. So h = 8 + 3 × 2 = **14**. Adding 2 per such pair (this is the standard "linear conflict" heuristic) never overestimates, so A* stays admissible, and it is more informed than Manhattan alone (L6). **But the printed instance has no solution.** Reading Fig 5.36: start _ 3 2 / 1 4 8 / 7 5 6, goal 1 2 3 / 8 _ 4 / 7 6 5. Counting inversions (pairs out of order, reading the tiles row by row and ignoring the blank) gives 8 for the start and 7 for the goal. On a 3 × 3 board every move keeps that parity, so the goal cannot be reached. A breadth-first search from the start visits all 181,440 reachable states without meeting the goal. The question "what heuristic value?" still makes sense (h = 14), but h* is infinite here.

*Q49.* **Tests:** the time/quality dial of §5.6.2, experimentally. **Approach:** implement f = g + K·h, run on random solvable instances for several K, and record nodes examined and solution length. Expect fewer nodes and longer solutions as K grows above 1; K = 1 is A*; K → 0 approaches Branch & Bound.

*Q50.* **Tests:** why A2 says k(m, n) > ε, not > 0. **Hint:** footnote 2 (p. 213) is the key. Try to build an infinite path whose edge costs shrink fast enough that the total stays below the cost of the real solution, and ask which lemma's proof breaks (look at L3). *Answer (derived)* **Agree, for infinite graphs.** Let S have an edge of cost 1 to G, and also an endless chain S → n_{1} → n_{2} → … with edge costs ½, ¼, ⅛, … and h = 0 everywhere (admissible). Every chain node has f = g < 1, below f(G) = 1, so A* expands the chain forever and never picks G. All three of Arvind's conditions hold, yet A* does not terminate with the shortest path. The book's A2 (every cost > a fixed ε) blocks this: after n steps the chain costs more than nε, which passes 1 eventually, as the L3 proof needs. On finite graphs costs > 0 are enough (L1 needs no ε).

*Q52.* **Tests:** reading a proof closely. **Hint:** the proof gives f(n) ≤ f(n_{L+1}) (A* chose n) and, from monotonicity along the optimal path, f(n_{L+1}) ≤ f(n). So the two are equal. Now ask what it would mean for n to come strictly after n_{L+1} on the optimal path while A* picks it first, and what role tie-breaking plays. *Answer outline (derived)* The L7 proof works for *any* optimal path to n. Once we know g(n) = g*(n), the path A* has found (follow n's parent pointers) is itself optimal, and every node on it except n has been expanded. Choose that path: its last expanded node n_{L} is n's parent, so its successor n_{L+1} on the path is n itself. Equivalently, the chain of inequalities collapses to equalities, f(n) = f(n_{L+1}), and with that choice of path the two nodes coincide.

*Q54.* **Tests:** algorithm structure. **Hint:** which algorithms depend on one global, sorted OPEN list that every step must consult? Which only need a fixed cutoff that every worker can know in advance? The book's §5.7 remark is relevant. *Answer (derived)* **IDA*.** Within a pass every machine knows the same fixed cutoff, so the successors of the start (different partial solutions) can be handed to different machines that search depth first independently, exactly the scheme §5.7 describes. Best First, A* and RBFS all need one globally ordered OPEN (or, for RBFS, a bound that depends on every sibling along the path), so each step depends on information from the others.

*Q56.* **Tests:** backed-up values and the upper bound, as in Fig 5.23. **Approach:** f-values in circles; double circles are CLOSED, single circles OPEN, dashed nodes not yet generated (but their f-values are given). Find the current path, the best alternative (the bound) at each level, expand the best OPEN node on the path, and decide whether to continue or back up. Do it twice, then mark the node to be inspected next. **Hint:** start by listing, for each node on the current path, its children's values; the smallest value off the path is the bound. *Answer (derived; our RBFS implementation agrees)* The current path is 500 → 550 → 570 → 590 (all CLOSED). The bound is the best alternative along the way: min(630, 680, 690, 700, 680, 650) = **630**. 

| Step | What RBFS does |
|---|---|
| Expansion 1 | At 590 the best child is 620 ≤ 630: expand 620, giving 700, 710, 720. |
| Back up | All of 620's children exceed 630: 620 ← 700. At 590: children 700, 650, 660, best 650 > 630: 590 ← 650. At 570: 650, 680, 650: 570 ← 650. At 550: 690, 650, 700: 550 ← 650. |
| Switch | At the root the children are 680, 550 (now 650), 630: go to 630 with bound 650. |
| Expansion 2 | Expand 630, giving 680, 670, 640. |
| Next | 640 ≤ 650, so the node to inspect next is **the 640 child of 630**. |

*Q58.* **Tests:** Box 5.1 turned into code. **Approach:** use the recurrence in Box 5.1 with mismatch 3, gap 2, match 0 as parameters; fill the table, then trace back from the bottom-right corner to print the two aligned strings with gaps, and the cost. Let the user change the costs. **Hint:** test it on the book's pair with mismatch 1, gap 2: you should get cost 5 (and there are two optimal alignments).

*Q59.* **Tests:** a project. Compare nodes inspected and solution quality for several beam widths; expect BSS with a small w to find a first solution fast and then improve it (anytime behaviour).

*Q60.* **Tests:** why DCBSS needs a finite U on undirected graphs (§5.11, footnote 4). **Setup:** the text says Fig 5.37 but means **Fig 5.38**: start A, goal I; edges A–B 2, A–C 1, A–D 1, A–E 2, B–F 2, C–F 1, D–G 1, E–G 2, F–H 8, G–H 7, H–I 8. **Hint:** with h = 0 the first layer is B, C, D, E and only two survive. When F and G are expanded, which of their neighbours are still remembered as "behind" them, and which are not? Then repeat with an admissible h and see what changes. *Answer (derived; layer-by-layer simulation by script)* **h = 0, w = 2.** Layer 1 from A: C 1, D 1, B 2, E 2; keep C, D (B and E are pushed out, so they are forgotten). Layer 2: F (g 2, via C), G (g 2, via D). The previous layer (C, D) is kept as the boundary, so F and G do not regenerate C or D. But B and E are no longer in memory: **F's successors are B (g 4) and H (g 10); G's successors are E (g 4) and H (g 9)**. Layer 3 keeps B and E (f 4), and from them the search leaks back to A (g 6), then to C and D again: it loops back towards the start. Only a finite upper bound U stops this, because each loop raises g until f > U (§5.11, footnote 4). **With an admissible h** (we used the exact distances to I: A 17, B 18, C 17, D 16, E 17, F 16, G 15, H 8, I 0): layer 1 keeps D 17, C 18; layer 2 keeps G 17, F 18; layer 3 keeps H (g 9, f 17) and E (f 21) over B (f 22); layer 4 reaches I with g = **17** = the optimal A-D-G-H-I. The heuristic steers the beam forward, so the leak back is pushed out of the beam.

---

## Web resources — Verified links

Each link was opened on 28 Nov 2026 and is on topic. Wikipedia follows Russell & Norvig's conventions (reopening, "admissible heuristic"); for hand traces follow the book.

- [NPTEL course 106106226](https://nptel.ac.in/courses/106106226): Prof. Khemani's lectures for this course.

- [Red Blob Games, Introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html): animated BFS, Dijkstra, greedy best-first and A* on grids.

- [Branch and bound](https://en.wikipedia.org/wiki/Branch_and_bound): branching, bounding and pruning, with the TSP as origin.

- [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm): pseudocode and proof.

- [A* search algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm): admissibility and consistency (monotonicity).

- [Iterative deepening A*](https://en.wikipedia.org/wiki/Iterative_deepening_A*): the f-threshold loop (Korf 1985).

- [Beam search](https://en.wikipedia.org/wiki/Beam_search): beam width, incompleteness.

- [Needleman–Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm): sequence alignment by dynamic programming (Box 5.1).

- [15 puzzle](https://en.wikipedia.org/wiki/15_puzzle): solvability by parity; half of all positions are unsolvable (relevant to Fig 5.36).

---

## Glossary — Terms

| Term | Meaning (page) |
|---|---|
| A1, A2, A3 | A*'s assumptions: finite branching; every edge costs more than ε; h(n) ≤ h*(n) (p. 185) |
| Admissible | Guaranteed to return an optimal solution; Khemani applies it to the algorithm (p. 181) |
| Anytime algorithm | Can return its best solution so far whenever asked, and keeps improving it (BSS, p. 206) |
| Backed-up value | RBFS: the minimum f over a subtree's frontier, stored at its root (p. 195) |
| Beam, beam width w | The w best nodes kept at each level (p. 203) |
| Beam stack | Stack of [f_{min}, f_{max}) windows, one per level (p. 205) |
| Boundary / kernel | SMGS: CLOSED nodes with / without successors still on OPEN (p. 200) |
| British Museum Procedure | Explore the whole space, return the best (p. 168) |
| Consistent, monotone | h(m) − h(n) ≤ k(m, n) for every successor n of m (Eq 5.7, p. 190) |
| Cutoff | IDA*'s bound on f for one depth-first pass (p. 193) |
| Dense / sparse solution path | SMGS: the full path / the path through relay nodes only (p. 201) |
| Divide-and-conquer reconstruction | Rebuild a path by solving Start→Relay and Relay→Goal recursively (p. 199) |
| f, g, h; f*, g*, h* | Estimated total, cost so far, estimate to go; and their true optimal values (pp. 179–181) |
| Leaking back | The search regenerating nodes it has already closed (p. 198) |
| Lower bound | An estimate never above the true cost; needed for B&B and A* to be optimal (p. 174) |
| More informed | h2(n) > h1(n) for all n, both admissible (L6, p. 188) |
| Objective function | The quantity to be minimised (p. 168) |
| PropagateImprovement | Passes a cheaper g from an improved CLOSED node to its descendants (Fig 5.14) |
| Refinement search | Search over partial solutions, each a set of complete solutions, split by specifying one more component (p. 173) |
| Relay node / layer | A remembered node roughly halfway along a path, used for reconstruction (pp. 198–201) |
| Sequence alignment | Lining up two strings with gaps at least cost; a grid path-finding problem (Box 5.1) |
| Tabu list (DCFS) | Successors an OPEN node may not generate, so arcs are used one way only (p. 198) |
| Upper bound U | Cost of a known solution; nodes with f > U are pruned (p. 202) |
| Weighted A* | f = g + k·h; k > 1 trades optimality for speed (p. 193) |

Notes on Khemani, *A First Course in Artificial Intelligence*, Chapter 5 (pp. 168–213). Prose is paraphrased; all pseudocode is our own, written to follow the book's figures, with the book's line numbers given where useful; formulas follow the book; figures are redrawn. Examples marked "ours" are not in the book. Every trace and every number on this page was re-computed by script or verified on the page.

[Top]

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book so you can read along. Found a mistake? [Open an issue](https://github.com/LeeJSC/ai-search-methods-notes/issues).
