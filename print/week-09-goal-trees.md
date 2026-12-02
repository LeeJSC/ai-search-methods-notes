# Week 9: Goal Trees and AO* — Khemani Ch 6 §6.1–6.3 (pp. 214–227)

Printable companion to the interactive page [week-09-goal-trees.html](../week-09-goal-trees.html). Covers the chapter opening, §6.1 SAINT, §6.2 Dendral, §6.3 Goal Trees and §6.3.1 (AO* traces), and Exercises 1–6. Page numbers are those of the digital edition; if your copy is offset, go by section and figure numbers.

Marked *(ours)* = our addition, not from the book. Node names (A, B, C …) on the book's graphs are ours; the book labels nodes only by heuristic values.

---

## 0. The story so far

- DFS, BFS, best-first and A* all grow **one path**. A* ranks paths by f = g + h; with h ≤ h* the first goal *picked* is optimal (Weeks 5–6 notes). Planning (Week 8) reasoned backward and split goals, but still produced one action sequence.
- Many problems are "split the job into parts that must **all** be done": evening = activity AND movie AND dinner; integral of a sum = integral of each term. A path-builder tries the parts in combination, so one bad early choice drags down everything after it.
- **New idea:** two kinds of branching. **OR** = pick one alternative. **AND** = solved only when all subproblems are solved. The space is an **AND/OR graph** (goal tree). A solution is a **subtree**: one child at OR nodes, all children at AND nodes, down to primitive (trivially solvable) problems.
- *(ours)* A* keeps OPEN, a list of paths, each with one number g + h. In AO* a candidate is a whole subtree whose cost is a sum over many leaves that changes whenever any leaf is refined, so AO* keeps the explicit graph with a "best option" pointer (mark) at every node instead of OPEN.

## 0½. Reading this chapter's pseudocode (our AO*, following Fig 6.9; productions of p. 214)

TOOLKIT = [toolkit.html](../toolkit.html). Line = our line number in §6.

| In our pseudocode | Line | Meaning | Example | Toolkit |
|---|---|---|---|---|
| `X → a \| b` | p. 214 | production: X can be done as a or as b | Dinner → Pizza Hut \| Saravana Bhavan | #op-other |
| `// …` | all | comment | // dead end | #notation |
| `G ← {start}` | 1 | explicit graph G = set of generated nodes, initially {start} | G = {S} | #notation, #sets |
| `h(n)` | 2, 9, 17, 19, 24 | current estimated cost of **solving** n; overwritten by the backed-up value after expansion | h(A): 42 → 45 | #op-other |
| `Futility` | 0, 3, 9 | maximum acceptable solution cost; value of a dead end | 45 in Ex 3 | — |
| `while …` | 3, 22 | loop | | #notation |
| SOLVED | 3, 17, 26–27, 30 | label: primitive, or marked connector all SOLVED | label s SOLVED | #op-other |
| `U ← … reached from start along marked connectors` | 5 | follow marked connectors from start; collect unexpanded unsolved nodes (a set, several members at AND) | U = {C, D} | #op-other |
| `n ← any member of U` | 6 | any member | n = D | #sets |
| `options ← successors of n, grouped into connectors` | 7 | AO*'s MoveGen | {(A,B), (C,D)} | #op-movegen |
| `if options is empty` | 8 | empty test: dead end | | #op-null |
| `discard every connector that contains n or an ancestor of n` | 11 | loop check | J's connector to I discarded | #op-removeseen, #op-occursin |
| `for each child s …` | 12 | loop over a set | | #notation, #sets |
| `add s to G` | 13–15 | G ← G ∪ {s}; a shared child only gains a parent | | #sets |
| `if s is primitive` | 16 | AO*'s goal test | ∫ z² dz | #op-goaltest |
| `M ← {n}`; `while M is not empty` | 21–22 | set of nodes to recompute | M = {D} | #sets, #op-null |
| `d ← the deepest node in M; remove d` | 23 | largest depth first (priority queue on depth) | M = {C, S} → C | #priority-queue, #op-other |
| `h(d) ← min over connectors of Σ (k(d,s) + h(s))` | 24 | backed-up value | min(6+7+2, 4+5+2) = 11 | #op-other |
| `mark the connector …` | 25 | pointer to the minimising connector | mark(S) = (C,D) | #op-other |
| `every child on the marked connector is SOLVED` | 26 | ∀ test on the marked connector | | #op-other |
| `… has changed` | 28 | value or SOLVED label changed (n always counts) | | #op-other |
| `M ← M ∪ parents(d)` | 29 | push all parents | parents(G) = {B, C} | #sets |
| `return the marked subgraph hanging from start` | 31 | the solution graph | | #op-reconstructpath, #op-other |
| FAILURE | 33 | no acceptable solution | | #notation |

---

## 1. Chapter opening (pp. 214–217): decomposition and AND/OR graphs

**Problem.** Forward search = forward-looking trial and error. Backward reasoning from the goal can reveal that the goal splits into independently solvable parts, each with a small search space. (For city-map path finding the two directions are equivalent.)

**Evening example (p. 214; our summary, with the top-level AND written out):**
```
Plan outing → Evening AND Movie AND Dinner        (all three phases)
Evening     → Visit Mall | Visit Beach                (one of these)
Movie       → The Matrix | Artificial Intelligence: AI | Bhuvan Shome | Seven Samurai
Dinner      → Pizza Hut | Saravana Bhavan
```
Wanted: Visit Beach, The Matrix, Saravana Bhavan.

**Forward tree (Fig 6.1, p. 215):** 2 × 4 × 2 = 16 leaves. DFS left to right searches the whole Visit Mall subtree (8 fruitless plans) first.

- **Chronological backtracking** (p. 214): on failure go back to the *most recent* choice.
- **Dependency-directed backtracking** (p. 215; Ch 9): go back to the choice that *caused* the failure.
- DFS = **bottom-up** (assemble primitive moves, then test). Ch 6 = **top-down** (decompose until trivial; library of primitive problems). Assumes parts are independent.

**AND/OR tree (Fig 6.2, p. 216):**
```
                 Plan outing
           ______/  |  \______      (AND arc across all three edges)
          /         |         \
      Evening     Movie      Dinner
      /    \     / | | \      /    \
   Mall  BEACH MATRIX AI Bhuvan 7Sam  Pizza  SARAVANA      (OR edges)
```
Capitals = the solution subtree (solid lines in the book).

**Definitions (p. 216).** AND arc: all connected edges must be traversed — a **hyper-edge**; AND edges. OR edges: go down one or another. **AND node**: only an AND edge out; **OR node**: only OR edges out. Mixed nodes can be made pure with extra nodes (Fig 6.3). Names: **goal trees** (Charniak & McDermott 1985), **AND/OR trees/graphs**, **AO graphs**. Solution = **subtree/subgraph**, not a path.

**Fig 6.3:** G → A | (B AND C) becomes G → A | N, N → B AND C. (The book labels N as "B": misprint.)

**Blind search (p. 217):** DFS works if it spawns one search per AND child (three searches: Evening, Movie, Dinner); 2 + 4 + 2 options instead of 16 plans. Large AND/OR spaces still need heuristics.

**Traps.** The arc sits on the edges near the parent. A plain edge beside an AND group is an *alternative* to the group. The solution of Fig 6.2 has 3 leaves.

**In the book.** p. 215 Fig 6.1 (shaded leaf), p. 216 Fig 6.2 (AND arc, "OR arc" label), Fig 6.3 (middle "B" = new node).

**Check yourself**
1. How many complete plans does DFS try in Fig 6.1 before the wanted one?
2. Why is a solution of an AND/OR graph not a path?
3. Chronological vs dependency-directed backtracking?
4. Make X → P | Q | (R AND S) pure.

*Answers.* 1: 8 (Visit Mall subtree) + 1 (Beach, Matrix, Pizza Hut) fail; the 10th is wanted *(our count)*. 2: every child of an AND node must be in the solution, so it branches: a tree. 3: most recent choice vs the culprit choice. 4: X → P | Q | N; N → R AND S.

---

## 2. Primer: costs in an AND/OR graph *(our summary of pp. 221–222)*

- Cost of a solution graph = all its arc costs + costs of its primitive leaves (0 in integration; non-zero e.g. "install a door").
- **One connector:** cost(n via connector) = Σ over its children c [ k(n, c) + cost(c) ].
- **A node:** cost(n) = min over its connectors. Primitive: its own cost.
- **AND adds, OR takes the minimum.** Unknown children: use h → **backed-up value**.
- Fig 6.7 check: via A: 4 + 42 = 46; via (B, C): 3 + 22 + 2 + 24 = 52 → 46.
- Single node h is not enough: B has the least h (22) but is on the 52 option.
- Hidden assumption: AND subproblems are independent; a shared subproblem is paid per use (see Ex 4).

**Check yourself.** 1. Options: OR edge cost 5 to X (h 10); AND arc costs 1,1,1 to P (3), Q (4), R (2). 2. Same, with P, Q, R SOLVED (cost 0).
*Answers.* 1: 15 vs 12 → 12, mark AND. 2: 3, SOLVED.

---

## 3. §6.1 SAINT (pp. 217–218)

James Slagle's doctoral thesis (1961; Slagle 1963): one of the first AI systems on AO graphs; symbolic integration; precursor of many systems.

Problem: ∫ x⁴/(1 − x²)^{5/2} dx. Answer: (1/3) tan³(arcsin x) − tan(arcsin x) + arcsin x (sympy-verified).

Fig 6.4 (p. 218, from Nilsson 1971), corrected:
```
∫ x⁴/(1−x²)^{5/2} dx                 [printed (1−x)^{5/2}]
  | x = sin y
∫ sin⁴y/cos⁴y dy
  |-- OR: ∫ cot⁻⁴y dy  → ∫ dz/(z⁴(1+z²))   [printed with x]       (dashed)
  |-- OR: ∫ tan⁴y dy                                              (USED)
  |        | z = tan y
  |      ∫ z⁴/(1+z²) dz                    [printed 1+z⁴]
  |        | divide
  |      ∫ (−1 + z² + 1/(1+z²)) dz         [printed garbled]
  |        AND (sum rule)                  [printed "Integration by parts"]
  |        ├ ∫ −dz        → w = −z   → ∫ dw   SOLVED
  |        ├ ∫ z² dz                         SOLVED
  |        └ ∫ dz/(1+z²)  → z = tan w → ∫ dw  SOLVED   [printed "dw"]
  |-- OR: z = tan(y/2): ∫ 32 z⁴/((1+z²)(1−z²)⁴) dz             (dashed)
```
Reassembly: −z + z³/3 + arctan z; z = tan y; y = arcsin x.

**Traps.** The AND arc is the sum rule, not integration by parts. The root needs x².

**Check yourself.** 1. Which node is AND, with how many children? 2. Why do SOLVED nodes cost 0 here? 3. In what sense is SAINT backward reasoning?
*Answers.* 1: ∫(−1 + z² + 1/(1+z²)) dz, three. 2: table integrals are looked up. 3: it starts from the integral wanted and reduces it to simpler problems.

---

## 4. §6.2 Dendral (pp. 218–220; footnotes 1–2 p. 255)

- Dendral ("Dendritic Algorithm"), Stanford 1965–1980: Lederberg, Feigenbaum, Buchanan, Djerassi (Lindsay et al. 1980, 1993). First AI program to stress **specialised knowledge** over general methods.
- Task: find a compound's **structure**; properties depend on arrangement (fn 1: graphite vs diamond, allotropes of carbon). Candidates grow combinatorially (millions).
- **CONGEN** (CONstrained GENerator): chemist constrains generation. Fig 6.5: candidates for C₆H₁₃NO₂ (hydrogens omitted).
- Candidates → **synthetic spectrograms** compared with real ones (generate and test). Knowledge as rules on allowed/taboo connections → only plausible candidates.
- Quote (fn 2, Lederberg papers, NLM), paraphrased: constraints ruled out implausible atom combinations; generate-and-test traced branches of a tree of configurations until one matched the instrument data; name from Greek *dendron*, tree; faster than an expert, comparable accuracy.
- **Fig 6.6** (from Mainzer 2003): root C₅H₁₂ (OR) → two candidates with C=C, neopentane (SOLVED), |C₂H₅|–CH(CH₃)–CH₃ (AND → solved fragment + |C₂H₅|—), |C₂H₅|–CH₂–|C₂H₅| (AND → |C₂H₅|—, |C₂H₅|—, –CH₂– SOLVED). All three |C₂H₅|— lead to one ethyl node (SOLVED): shared → a graph.
- Why included: real systems search AND/OR spaces; knowledge, not cleverer search, made Dendral work (leads to §6.4–6.6).

**Check yourself.** 1. Role of the synthetic spectrogram? 2. What makes Fig 6.6 a graph? 3. What does CONGEN add?
*Answers.* 1: the test in generate-and-test. 2: the shared ethyl node. 3: chemist-supplied constraints.

---

## 5. §6.3 Goal trees (pp. 221–223)

**Setting (p. 221).** h estimates the cost of **solving** a node (no g). Primitive problems are SOLVED and have a cost (0 or not). Arcs have transformation costs. h must be a **lower bound** for optimality (like B&B and A*; the book says "Chapter 4", they are in Ch 5); the search continues after a solution while something cheaper is possible.

**Figs 6.7–6.8 (pp. 221–222):**
```
                G (h was 45)        value 46 → 49
        4 /           \ 3     \ 2    (B,C) = 52   [AND arc over B, C]
         A (42 → 45)   B (22)  C (24)
   4 / 3 \    3 / 2 \
    D    E      F    G'        D 23, E 24, F 22, G' 18
  (D,E) = 4+23+3+24 = 54      (F,G') = 3+22+2+18 = 45  ← marked
```
- Step 1: choose by backed-up values 46 vs 52 → refine A (not B, despite h(B) = 22 lowest).
- Neither h nor g + h of one node suffices: a node is only part of a solution (AND siblings/cousins add cost). Mark the best option at each node after every expansion; refine the marked solution.
- Step 2: A → 45 (option (F, G′) marked); G's left option 4 + 45 = 49 < 52; next expand F or G′.
- With underestimating h values only rise; a mark switches when its option rises above another.

**AO* cycle (pp. 222–223):** follow marks from the root to a set U of unsolved nodes; pick n ∈ U and refine; propagate revised estimates to all ancestors; a node whose marked AND successors are all SOLVED becomes SOLVED; an OR node whose cheapest successor is SOLVED becomes SOLVED; stop when the root is SOLVED. (Martelli & Montanari 1978; Nilsson 1980; Fig 6.9 from Rich & Knight 1991.)

*(ours)* **No OPEN:** candidates are partial solution graphs; the marks encode the current best one, h(root) is its cost, U is its frontier.

**Check yourself.** 1. Fig 6.7 with AND arc costs 1, 1: which next? 2. In Fig 6.8, what h(F) makes G switch to (B, C)? 3. Why not expand the least-h node?
*Answers.* 1: (B,C) = 48 > 46 → A. 2: 4 + 23 + h(F) > 52 → h(F) > 25. 3: AND partners add cost (B: 52 vs 46).

---

## 6. Algorithm AO* (our pseudocode; follows Fig 6.9, p. 224)

Our pseudocode for AO* — follows Khemani Fig 6.9 (§6.3, p. 224), which the book adapts from Rich and Knight (1991). Same logic and conventions; our wording, layout and line numbers.

```
    AO*(start, Futility)                                      // Futility: the dearest solution we would accept
 1  G ← {start}                                               // one explicit graph replaces OPEN and CLOSED
 2  h(start) ← heuristic estimate of start
 3  while start is not SOLVED and h(start) ≤ Futility
 4      // forward phase: refine the best partial solution found so far
 5      U ← unexpanded, unsolved nodes reached from start along marked connectors
 6      n ← any member of U
 7      options ← successors of n, grouped into connectors    // AO*'s MoveGen
 8      if options is empty
 9          h(n) ← Futility                                   // dead end: n cannot be solved
10      else
11          discard every connector that contains n or an ancestor of n  // loop check
12          for each child s in the remaining connectors
13              make n a parent of s
14              if s is not yet in G                          // a node already in G is shared, not copied
15                  add s to G
16                  if s is primitive
17                      label s SOLVED;  h(s) ← cost of s     // often 0
18                  else
19                      h(s) ← heuristic estimate of s
20      // backward phase: bring the values above n up to date
21      M ← {n}                                               // nodes whose value may now be stale
22      while M is not empty
23          d ← the deepest node in M;  remove d from M
24          h(d) ← min over connectors c of d of  Σ_{s ∈ c} ( k(d, s) + h(s) )
25          mark the connector of d that gives this minimum
26          if every child on the marked connector of d is SOLVED
27              label d SOLVED
28          if d = n, or h(d) or the SOLVED label of d has changed  // n always counts: it was just expanded
29              M ← M ∪ parents(d)
30  if start is SOLVED
31      return the marked subgraph hanging from start
32  else
33      return FAILURE
```

| Our lines | Book lines | What | Why |
|---|---|---|---|
| 1 | 1–3 | explicit graph G is the only structure | holds nodes, links, values, marks |
| 2 | 4 | h(start) | tested on line 3 |
| 3 | 5–6 | loop until root SOLVED or h(root) > Futility | Futility stops unsolvable/too-costly problems |
| 4–5 | 7–8 | follow marked connectors only; collect U | the marks are the current best candidate; U its frontier |
| 6 | 9 | any n ∈ U | all must be solved anyway; with bad h the choice matters |
| 7 | 10 | successors grouped into connectors | AO*'s MoveGen |
| 8–9 | 11–12 | dead end → Futility | pushes marks away from it |
| 10–11 | 13–14 | discard connectors leading back to n or an ancestor | prevents circular solutions and propagation cycles (J → I in Trace 2) |
| 12–15 | 15–16 | n becomes a parent; new children added to G; shared child not duplicated | graph search |
| 16–19 | 17–19 | new primitive → SOLVED, h = its cost (often 0); other new child → heuristic h | **book line 19 is printed under `then`; meant for every new s** |
| 20–21 | 20–22 | M = {n} | only n changed directly |
| 22–23 | 23–24 | deepest first | children final before parents |
| 24 | 25 | min over connectors of Σ(arc + h(child)); replaces h even if lower | add at AND, min at OR |
| 25 | 26 | mark minimiser | next forward phase follows it |
| 26–27 | 27–28 | marked connector all SOLVED → SOLVED | SOLVED rises to the root |
| 28–29 | 29–30 | if changed (n always), push all parents | stops early; all parents since another parent's choice may flip |
| 30–33 | 31–33 | return marked subgraph or FAILURE | AND/OR ReconstructPath |

**Book conventions *(our reading of the figures)*.** Expanded node shows its backed-up value. On a tie keep the current mark; a node marked for the first time prefers an already SOLVED option.

**Traps.** Values can go *down* with an overestimating h (S 21 → 11). Arc costs are in the sum (15 not 13). Only nodes on the marked graph are in U. SOLVED propagates only through the marked option.

**Check yourself.** 1. Delete line 9? 2. Why deepest first? 3. Marked (P, Q), only P SOLVED: is d SOLVED? 4. Where is the goal test?
*Answers.* 1: dead ends keep small h, marks keep pointing at them, no progress. 2: so parents are computed from final child values. 3: no. 4: "primitive" (line 16) for leaves; "start is not SOLVED" (line 3) for the whole problem, after propagation.

---

## 7. §6.3.1 Trace 1: overestimating h (Figs 6.10–6.12, pp. 223–226)

Every arc costs **1**, SOLVED cost **0**, h is "quite wild" (overestimates).

**Fig 6.10 (our names):**
```
S(21): AND(A,B) | AND(C,D)
A(6):  AND(E,F) | t3          E(6): AND(t1,t2)    F(8): t2
B(7):  AND(G,H)               G(3): t4            H(4): t4
C(4):  AND(G,H) | I
D(5):  AND(t5,t6) | L         [AND arc missing in Fig 6.10; drawn in later frames]
I(7):  J | K | L              [arrowhead J→I in Fig 6.10 is reversed: I → J]
J(9):  t3 | K | I(loop)
K(10): t7                     L(10): t7          t1..t7 SOLVED
```
Layout: S top; A, B, C, D below; E, F under A; G, H shared by B and C; I under C; J, K, L bottom right.

**Run (book's choices):**

| # | U | expand | children (h) | revised | marks | SOLVED | h(S) |
|---|---|---|---|---|---|---|---|
| 1 | {S} | S | A6 B7 C4 D5 | S min(6+7+2, 4+5+2)=11 | S→(C,D) | – | 11 |
| 2 | {C,D} | D | t5 t6 L10 | D min(2, 11)=2; S 4+2+2=8 | D→(t5,t6) | D | 8 |
| 3 | {C} | C | G3 H4 I7 | C min(9, 8)=8; S 12 | C→I | – | 12 |
| 4 | {I} | I | J9 K10 | I min(10,11,11)=10; C min(9,11)=9; S 13 | I→J, C→(G,H) | – | 13 |
| 5 | {G,H} | G | t4 | G 1; C 1+4+2=7; S 11 | G→t4 | G | 11 |
| 6 | {H} | H | – | H 1; C 4; S 4+2+2=8 | H→t4 | H, C, S | 8 |

Solution: S→(C,D), C→(G,H), G→t4, H→t4, D→(t5,t6): **cost 8**. Missed: S→(A,B), A→t3, B→(G,H), G→t4, H→t4: **cost 7**. "Opinionated" search.

*(ours)* Leftmost-of-U variant: S, C, I, A, B, G, H; h(S) 11, 15, 15, 10, 12, 10, 7 → finds 7. The line-6 choice matters with a bad h.

**Check yourself.** 1. U after cycle 3? 2. Why does C switch to (G,H) in cycle 4? 3. Is AO* wrong to return 8?
*Answers.* 1: {I}. 2: I rose to 10 → C via I = 11 > 9. 3: no; h overestimates, so no guarantee.

---

## 8. §6.3.1 Trace 2: arcs cost 10 (Figs 6.13–6.15, pp. 224–227)

Dividing h by 10 ≡ arcs cost 10 → h underestimates (admissible at every node; checked). Optimal cost 70 (7 arcs).

| # | expand | revised | marks | SOLVED | h(S) correct | printed |
|---|---|---|---|---|---|---|
| 1 | S | min(33, 29) | S→(C,D) | – | 29 | 29 |
| 2 | D | D min(20, 20)=20 (tie → SOLVED pair); S (C,D) 44 vs (A,B) 33 | D→(t5,t6), S→(A,B) | D | 33 | 33 |
| 3 | B | B 27; S (A,B) 53 vs (C,D) 44 | B→(G,H), S→(C,D) | – | **44** | **35** |
| 4 | H | H 10; B 33; S 44 | H→t4 | H | 44 | 44 |
| 5 | C | C min(33, 17)=17; S 57 vs 59 | C→I | – | 57 | 57 |
| 6 | I | I 19; C 29; S (C,D) 69 vs (A,B) 59 | I→J, S→(A,B) | – | 59 | 59 |
| 7 | G | G 10; B 40; S 66 | G→t4 | G, B | 66 | 66 |
| 8 | A | A min(34, 10)=10; S (A,B) 70 vs (C,D) 69 | A→t3, S→(C,D) | A | 69 | 69 |
| 9 | J | loop J→I removed; J 10; I 20 (keeps J); C min(40,30)=30; S 70 = 70 (keeps (C,D)) | J→t3 | J, I, C, S | 70 | 70 |

**Slip:** Fig 6.13 frame 3 prints 35 (= 6 + 27 + 1 + 1, old arc cost). Correct 44, mark → (C,D); the book's 4th expansion (H) is then off the marked graph. From frame 4 on, all numbers match a replay.

*(ours)* Strict AO* (book's pick when legal): S, D, B, C, H, I, G, A, J; h(S) 29, 33, 44, 53, 57, 59, 66, 69, 70.

**Fig 6.15:** two optimal solutions (70). Right (reported): S→(C,D), C→I→J→t3, D→(t5,t6). Left: S→(A,B), A→t3 (arc x), B→(G,H), G→t4, H→t4. If x = 9 the left one costs 69 and is reported. Nine expansions vs six: underestimating h is safe but explores more (Fig 6.13 caption: tries more options; overestimating "plunged down one path").

**Check yourself.** 1. Why does S switch to (A,B) after cycle 2? 2. Why is I SOLVED in cycle 9? 3. Is h admissible? 4. Which nodes are never expanded?
*Answers.* 1: (C,D) = 44 > 33. 2: keeps mark J (tie), J SOLVED. 3: yes: S 21 ≤ 70, A 6 ≤ 10, B 7 ≤ 40, C 4 ≤ 30, D 5 ≤ 20, E 6 ≤ 20, F 8 ≤ 10, G 3 ≤ 10, H 4 ≤ 10, I 7 ≤ 20, J 9 ≤ 10, K 10 ≤ 10, L 10 ≤ 10. 4: E, F, K, L.

---

## 9. Properties (derived)

- **P1 Termination** *(ours)*: each cycle expands a new node; loops removed → ≤ n cycles.
- **P2** *(ours)*: if h ≤ true cost everywhere, Σ and min preserve lower bounds → every backed-up value ≤ true cost.
- **P3 Admissibility** (claim p. 221, demo p. 224): at termination the marked graph is all SOLVED so h(start) = its exact cost, and by P2 ≤ optimum → optimal.
- **P4** Overestimating h: no guarantee (Trace 1: 8 vs 7; Ex 5: 150 vs 140), "opinionated" (p. 223).
- **P5** *(ours)* Optimal under additive costs; shared subproblems paid per use (Ex 4).
- **P6** *(ours)* Space: whole explicit graph; time per cycle up to |G|.

| | A* | AO* |
|---|---|---|
| candidate | path | partial solution graph |
| its cost | f = g + h | h(root) backed up (Σ AND, min OR) |
| candidates stored | OPEN | marks |
| expands | least-f node | any node of U |
| after expansion | children get g, f; PropagateImprovement pushes improvements down | values revised up, deepest first; marks switch; SOLVED rises |
| stops | goal picked | root SOLVED or h(root) > Futility |
| returns | path | marked subgraph |
| optimal if | h ≤ h* | h ≤ true cost of solving each node |

## 10. Chapter in one page

Decomposition beats forward search when parts are independent (Fig 6.1 vs 6.2). AND/OR graphs: OR = alternatives, AND arc = all; solution = subtree. SAINT (integration), Dendral (chemistry; knowledge prunes). Costs: Σ at AND, min at OR; choose by backed-up values (46 vs 52), revise and mark (A 42→45, root 49). AO*: marks instead of OPEN; U; expand; revise deepest first; SOLVED upward; Futility. Trace 1 (arc 1): 11, 8, 12, 13, 11, 8 → 8, misses 7. Trace 2 (arc 10): → 70, two optima; printed 35 should be 44. Lower-bound h ⇒ optimal.

## 11. Properties table

| Algorithm | Complete? | Optimal? | Space | Page |
|---|---|---|---|---|
| DFS on forward tree | yes (finite) | n/a | linear | 214–215 |
| DFS spawning per AND child | yes (finite) | n/a | linear per search | 217 |
| AO* | terminates; finds solution ≤ Futility | if h ≤ true cost | explicit graph | 221–227 |

## 12. Khemani vs Russell & Norvig

| Topic | Khemani | Elsewhere |
|---|---|---|
| AND/OR meaning | problem decomposition | AIMA: nondeterministic actions (OR = agent choice, AND = outcomes), solution = conditional plan |
| Algorithm | AO* (heuristic, marks, SOLVED, Futility) | AIMA: AND-OR-GRAPH-SEARCH, depth-first, no costs; AO* from Rich & Knight / Nilsson *(our comparison)* |
| Value name | h(n), overwritten | Rich & Knight: h′ |
| Loops | discard connectors back to an ancestor (line 11) | AIMA: fail if state on current path |
| Solution | marked subgraph | Nilsson: solution graph; AIMA: conditional plan |

## 13. Misprints and doubtful readings

| Page | Printed | Meant | How sure (verified on the page; AO* values derived by script) |
|---|---|---|---|
| 216 Fig 6.3 | new node labelled "B" | new node "B and C" | high |
| 217 | search "below Outing" | below Evening | medium |
| 218 Fig 6.4 | (1 − x)^{5/2} | (1 − x²)^{5/2} | high |
| 218 Fig 6.4 | z⁴/(1 + z⁴) | z⁴/(1 + z²) | high |
| 218 Fig 6.4 | 1/(−1+z² 1+z²) | −1 + z² + 1/(1+z²) | high |
| 218 Fig 6.4 | "Integration by parts" | sum rule | high |
| 218 Fig 6.4 | "∫ –", "dw" | ∫ −dz, ∫ dw | high |
| 218 Fig 6.4 | dx/(x⁴(1+x²)) | variable z | medium |
| 221 | "Chapter 4" | Chapter 5 | high |
| 224 Fig 6.9, book line 19 | under `then` | every new s (our lines 16–19) | medium |
| 225 Fig 6.10 | no arc at D | AND arc | high |
| 225 Fig 6.10 | arrow J → I | I → J | high |
| 225 Fig 6.11 f1 | no root arcs | two AND arcs | high |
| 226 Fig 6.12 left | I as "1", children 9, 1, 1 | 10; 9, 10, 10 | high |
| 226 Fig 6.12 right | K, L as "1" | 10 | medium |
| 226 Fig 6.12 | "cosr" | cost | high |
| 226 Fig 6.13 f1 | B blank | 7 | high |
| 226 Fig 6.13 f3 | root 35 | 44, mark → (C,D) | high |
| 227 Fig 6.14 f8 | I printed 10 | 19 | high |
| 252 Fig 6.26 | single-circle leaves | literal reading has no solution; treat as SOLVED | medium |
| 253 Fig 6.27 | uniform leaf outline | SOLVED status as 6.26 (assumed) | low |

## 14. Exercises guide (Ex 1–6, pp. 251–253; all answers ours)

Ex 7–16 (Rete, rules) are on the [Week 10 page](../week-10-rule-based-systems.html#ex). No exercise spans both halves.

**Exercise 1 (p. 251): an AND/OR model of building a house, and a heuristic for it.** House → AND(Foundation, Structure, Roof, Services, Finish); OR choices per part (raft | strip | piles; brick | RCC frame AND infill; flat slab | tiled roof); primitives like "install door" with costs. h(n) = optimistic cost (quantity × cheapest unit rate, no overheads) → lower bound.

**Exercise 2 (p. 251): folding a house owner's preferences into the search.** Hard: remove violating options (or cost Futility). Soft: penalty cost on violating options; h includes penalties already unavoidable and stays a lower bound of the new objective.

**Exercise 3 (p. 251): a full AO* trace on Fig 6.24 with Futility 45.** Graph (h; arc costs in brackets):
```
R(5): A [1] | B [1]
A(2): AND(C [3], D [2])        B(2): D [3] | E [2]
C(3): t1 [3]                   D(1): AND(F [1], G [1])
E(1): AND(G [1], H [2])        F(1): t2 [1]     G(2): t3 [2]
H(3): I [1] | t4 [3]           I(3): t4 [3]
```
| # | U | expand | revised | marks | SOLVED | h(R) |
|---|---|---|---|---|---|---|
| 1 | {R} | R | R min(3,3)=3 | R→A | – | 3 |
| 2 | {A} | A | A 6+3=9; R min(10,3)=3 | A→(C,D), R→B | – | 3 |
| 3 | {B} | B | B min(4,3)=3; R 4 | B→E | – | 4 |
| 4 | {E} | E | E 3+5=8; B min(4,10)=4; R 5 | E→(G,H), B→D | – | 5 |
| 5 | {D} | D | D 2+3=5; B 8; A 13; R min(14,9)=9 | D→(F,G) | – | 9 |
| 6 | {F,G} | F | F 1 (same) | F→t2 | F | 9 |
| 7 | {G} | G | G 2 (same) | G→t3 | G, D, B, R | 9 |

Solution R→B→D→(F,G), F→t2, G→t3 = **9** = optimum; h admissible; Futility never reached.

**Exercise 4 (pp. 251–252): what AO* returns on Fig 6.25, and whether it is optimal** (Fig 6.25: G → AND(C, A); A → C | D; C = 500, D = 200 SOLVED). Assume arc costs 0. AO*: A = min(500, 200) = 200 (D); G = 500 + 200 = **700**. If A uses C, C is solved once: real cost **500**. AO* adds AND costs independently → misses it (interacting subgoals).

**Exercise 5 (p. 252): AO* on Fig 6.26 with edge cost 10; is the result optimal?** Adjacency (✓ = SOLVED, cost = number):
```
R: AND(A,B) | AND(C,D) | AND(F,E)
A50: N60 | AND(10✓,20✓)        N60: 30✓ | 40✓
B110: AND(N40a, N30)           N40a: 20✓ | 30      N30 (shared): 20
C100: AND(N30, N40b)           N40b: 20 | 40✓ (shared with N50)
D70: N50 | N80                 N50: 40✓ | 20✓
E90: 70✓ | N80                 N80 (shared): 80✓ | AND(20✓,20✓)
F90: AND(40, 40✓) | G90        G90: AND(30✓, 30)
```
Literal reading (single circles = dead ends) → no solution at all; so treat all leaves as SOLVED.
Trace: R 180 (A,B) [190, 200]; A 50 SOLVED; B 90, R 160; N40a 30 SOLVED, B 80, R 150; N30 30 SOLVED → B, R SOLVED. **150**. Optimum **140**: R→(C,D), C→(N30,N40b), N30→20, N40b→20, D→N50→20. Missed because h(C) = 100 > 80, h(D) = 70 > 40: not admissible, no guarantee.

**Exercise 6 (pp. 252–253): the same graph with Fig 6.27's values** (Fig 6.27: A's OR child 80 with leaves 90, 80; A's AND leaves 30, 40; N40a leaves 80, 90). Trace: R 180; A 90 SOLVED, R → (C,D) 190; C 90, R 180; N30 SOLVED; N40b 30 SOLVED, C 80 SOLVED, R 170; D 60, R 160; N50 30 SOLVED, D 40 SOLVED, R **140** SOLVED = optimum. Luck of the values: h still not admissible.

## 15. What comes next

§6.4 (p. 227) rule-based (production) systems; backward chaining over rules is AND/OR search; XCON (§6.5), rule-based expert systems (§6.6), Rete; Ex 7–16 → [Week 10: Rule-Based Systems](../week-10-rule-based-systems.html).

## 16. Web resources (checked)

- NPTEL course 106106226: https://nptel.ac.in/courses/106106226
- Wikipedia, And–or tree: https://en.wikipedia.org/wiki/And%E2%80%93or_tree
- Wikipedia, Dendral: https://en.wikipedia.org/wiki/Dendral
- Wikipedia, James Robert Slagle (SAINT): https://en.wikipedia.org/wiki/James_Robert_Slagle
- Weeks 5–6 notes: [weeks-05-06-optimal-paths.html](../weeks-05-06-optimal-paths.html) · Toolkit: [toolkit.html](../toolkit.html)

## 17. Glossary

AND arc / hyper-edge (216) · OR edge (216) · AND node / OR node (216) · goal tree, AND/OR graph, AO graph (216) · connector/option · solution graph (216) · primitive problem (221) · SOLVED (221–223) · backed-up value (221–222) · marked option (222) · U (224) · Futility (224) · opinionated search (223) · chronological backtracking (214) · dependency-directed backtracking (215) · SAINT (217) · Dendral, CONGEN (219).

---

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book.
