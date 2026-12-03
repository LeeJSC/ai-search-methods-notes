# Week 3: Heuristic Search — Khemani Ch 3, §4.1–4.2 (pp. 88–127)

Printable companion to the interactive page (week-03-heuristic-search.html). Page numbers refer to the digital edition; section and figure numbers are the reliable guide. Every trace was re-run by script. **[ours]** = not from the book. All pseudocode is our own, following the book's figures (each caption names the figure).

Key figures: 3.4, 3.7, 3.11–3.13, 3.18, 3.19, 3.20, 4.1, 4.6, 4.7.

---

## 0. The story so far

- Ch 2 searches (DFS, BFS, DFID) are **blind/uninformed** (p. 88): the goal is only tested; the order of exploration ignores where the goal is.
- New idea: a cheap estimate **h(n)** of closeness to the goal decides which node to look at next.
- The chapter's question: once you can rank nodes, how many do you remember?
  - Best First: all of OPEN, sorted on h. Complete (finite), memory exponential in practice.
  - Hill Climbing: only the current node. Constant memory, gets stuck.
  - VND / Beam: look wider / keep b nodes.
  - Tabu: keep moving, forbid recent moves (deterministic escape).
  - Ch 4: IHC, Random Walk, SA (randomness).

## 0½. Reading the pseudocode

| Notation | Meaning | Example |
|---|---|---|
| `x ← e` | assignment | `node ← start` |
| `for i ← 1 to n` / `while C` | loops | |
| `Head(L)` / `Tail(L)` | first element / rest | `Head((B C A)) = B`, `Tail((B C A)) = (C A)` |
| `Append(L1, L2)` | join, L1 first | `Append((X Y),(C A)) = (X Y C A)` |
| `Cons(x, L)` | put x in front | `Cons(S,(A B)) = (S A B)` |
| `Null(L)` | empty list? | `Null(()) = TRUE` |
| `sort_h(L)` | sort on h, best first (lowest h for distances, highest for "achieved"/clause counts) | `sort_h((A·12 C·10 B·13)) = (C A B)` |
| `MoveGen(n)` | neighbours; in solution space = perturbation operator | `MoveGen(01010)` = 5 one-flip strings |
| `GoalTest(n)` | goal? (HC and later don't use it) | |
| `RemoveSeen(L, open, closed)` | drop nodes already on OPEN or CLOSED | |
| `OccursIn(n, pairs)` | n is first element of some pair? | |
| `MakePairs(L, parent)` | (m parent) for each m | `MakePairs((D E), C) = ((D C)(E C))` |
| `ReconstructPath` | follow parents through CLOSED | |
| `h(n)`, `Eval(n)` | heuristic / objective value | `Eval(11111) = 3` |
| `HillClimbing(current, MoveGen_k)` | procedure taking a function (VND) | |
| `M[i], F[i], value[i], allowed[i], neighbour[i]` | arrays, one slot per component; allowed[i] = (M[i] = 0), the book's tabu[i] = NO | `M = [2 0 0 0]` |
| `Change(c, i)` | neighbour with component i changed | `Change(0000,1) = 1000` |
| `MoveTo(j)` | Tabu bookkeeping (after Fig 3.21) | |
| `Penalty(F[i])` | unspecified penalty growing with F | Penalty(f) = f **[ours]** |
| `is better than` | ">" maximising, "<" minimising | |
| `RandomChoose(L)`, `RandomNeighbour(n)`, `Random(0,1)` | random element / random successor / uniform [0,1) | |
| `CoolingFunction(T, time)` | next lower T (no formula in book) | 0.9·T **[ours]** |

Toolkit anchors: #notation, #op-head, #op-tail, #op-append, #op-cons, #op-null, #op-sort, #op-movegen, #op-goaltest, #op-removeseen, #op-occursin, #op-makepairs, #op-reconstructpath; everything else #op-other.

---

## Ch 3 intro (pp. 88–89)

Fig 3.1: DFS wanders blindly whatever the goal's position. Fig 3.2: h estimates each child's distance to the goal; expand the child with the **lowest** value.

p. 88 in one line each: DFS dives and backtracks only at dead ends (may follow an endless path); BFS moves outward carefully (shortest solution, exponential space); DFID = a series of depth-first searches that behaves like a breadth-first search. All explore in the same order wherever the goal is.

*Check:* (1) The goal's only use in Ch 2: GoalTest on the picked node. (2) Ch 3 makes OPEN a list sorted on h (priority queue): Best First.

## §3.1 Heuristic functions (pp. 89–92)

- Must be **cheap**; simplest = **static evaluation function** (looks at the state and goal only), a **match/similarity** measure; **domain dependent** (with MoveGen and GoalTest). Ch 10: domain-independent heuristics from **relaxed** problems give lower bounds.
- "Heuristic" from Greek *heuriskō*, "I find" (same root as eureka).
- `searchNode = (currentState, parentState, heuristicValue)` (p. 90).
- Euclidean: `h(n) = sqrt((xGoal − xn)² + (yGoal − yn)²)` — optimistic, a lower bound.
- Manhattan: `h(n) = |xGoal − xn| + |yGoal − yn|`. **p. 91 prints "−" between the terms: misprint, use "+".**
- At this stage only the ranking matters, not accuracy.

**8-puzzle (Fig 3.3).** Start `6 _ 2 / 1 8 4 / 7 3 5`, goal `1 2 3 / 8 _ 4 / 7 6 5`. Moves named by the tile's direction: R (6 right), U (8 up), L (2 left).

| state | h2 terms (blank,1..8) | h2 | h1 (book, blank counted) | R&N h1 | R&N h2 |
|---|---|---|---|---|---|
| R `_ 6 2/1 8 4/7 3 5` | 2 1 1 3 0 0 2 0 1 | 10 | 6 (4,5,7 in place) | 5 | 8 |
| U `6 8 2/1 _ 4/7 3 5` | 0 1 1 3 0 0 3 0 2 | 10 | 5 (4,5,7 + blank) | 5 | 10 |
| L `6 2 _/1 8 4/7 3 5` | 2 1 0 3 0 0 3 0 1 | 10 | 5 (2,4,5,7) | 4 | 8 |

h1 = relaxed puzzle where a tile jumps home in one move; h2 = tiles slide over others. h2 ties all three. Scale: 15-puzzle ~10^13 states, 24-puzzle ~10^25.

**Khemani vs R&N:** book counts the blank; R&N do not (R&N h1 then picks L alone).

**Traps:** blank counted; h2 terms listed blank first; lower = better here (higher in §3.4); fix the Manhattan sign.

**Check yourself** — (1) h1, h2 of the start state? (2) Why is Euclidean optimistic? (3) R&N h1's choice?
*Answers:* (1) h1 = 6 (only 4, 5, 7 in place), h2 = 1+1+1+3+0+0+3+0+1 = 10. (2) No road is shorter than the straight line → lower bound. (3) L (h1 = 4).

---

## §3.2 Best First Search (pp. 92–94)

Change one line of DFS (p. 92): `OPEN ← Append(NEW, Tail(OPEN))` becomes `OPEN ← sort_h(Append(NEW, Tail(OPEN)))`. In practice a priority queue.

*Our pseudocode for Best First Search — follows Khemani Fig 2.18 (§2.3, p. 69) with the change of §3.2 (p. 92).*

```
BestFirstSearch(start)                            -- DFS with one change: OPEN is kept sorted on h
 1 OPEN ← ((start NIL))                           -- a list of node pairs (node parent)
 2 CLOSED ← ( )
 3 while not Null(OPEN)
 4     pair ← Head(OPEN)                          -- lowest h, because line 11 keeps OPEN sorted
 5     n ← Head(pair)
 6     if GoalTest(n)                             -- tested when picked, not when generated
 7         then return ReconstructPath(pair, CLOSED)
 8     CLOSED ← Cons(pair, CLOSED)
 9     fresh ← RemoveSeen(MoveGen(n), OPEN, CLOSED)  -- children never seen before
10     NEW ← MakePairs(fresh, n)
11     OPEN ← sort_h(Append(NEW, Tail(OPEN)))     -- the changed line: DFS has no sort
12 return FAILURE                                 -- OPEN ran dry: no path exists
```

Walkthrough (our lines): 1–2 init; 3 empty OPEN = failure (systematic, line 12); 4–5 head = lowest h; 6–7 goal test on PICK; 8 CLOSED for loops and paths; 9–10 children minus seen, paired with parent (book lines 9–11); 11 (book line 12) sort ALL of OPEN (an old node can return to the head). Ties: book silent; **[ours]** stable sort, so NEW wins ties.

**Fig 3.4 (p. 93)** city map, 1 km grid, Manhattan h. Letters ours; h, order, path are the book's.

| # | pick (h) | new children | OPEN after (sorted) |
|---|---|---|---|
| – | start | – | S14 |
| 0 | S 14 | A12 B13 C10 | C10 A12 B13 |
| 1 | C 10 | D10 E7 F9 | E7 F9 D10 A12 B13 |
| 2 | E 7 | H7 I8 | H7 I8 F9 D10 A12 B13 |
| 3 | H 7 | none (river) | I8 F9 D10 A12 B13 |
| 4 | I 8 | none | F9 D10 A12 B13 |
| 5 | F 9 | J6 | J6 D10 A12 B13 |
| 6 | J 6 | K8 L4 | L4 K8 D10 A12 B13 |
| 7 | L 4 | M4 N2 | N2 M4 K8 D10 A12 B13 |
| 8 | N 2 | G0 | G0 M4 K8 D10 A12 B13 |
| 9 | G 0 | goal | path S-C-F-J-L-N-G |

Order of h: 14,10,7,7,8,9,6,4,2,0 = book's labels 0–9. Lesson: h led to a dead end at a river; Best First changed its mind because F was still on OPEN. Left on OPEN: A12, B13, D10, K8, M4.

```
          S14 ── A12 ─────── K8
          │  \                │
         B13  C10 ── F9 ──── J6
              │  \           │  (bridge)
             D10  E7 ─ H7    L4 ── M4
                  │          │
                  I8         N2 ── G0
     (river between {E,H,I} and {L,M,N,G}; only J–L crosses)
```

## §3.2.1–3.2.4 Properties (pp. 94–97)

- **Complete** on finite spaces (only the order changed; failure only when OPEN empty = systematic). Infinite spaces: depends on h; h = 0 → behaves like DFS or BFS.
- **Not optimal**: ignores the cost of reaching a node; Fig 3.5: 5-move solution chosen over a 2-move one. Ch 5 adds g.
- **Space**: linear with perfect h; empirically exponential (changes its mind, sprouts branches; Winston 1977). Fig 3.6 frontiers.
- **Time**: linear with perfect h; exponential in practice.
- `effective branching factor = total-nodes-expanded / nodes-in-the-solution`; `penetrance = nodes-in-the-solution / total-nodes-expanded` (Nilsson). Perfect h: EBF → 1, penetrance 1; no solution: penetrance 0. Average over many problems.
- **[ours]** Fig 3.4: 10 picks / 7 solution nodes: EBF ≈ 1.43, penetrance 0.7 (state your counting).
- **Khemani vs R&N:** R&N's b* solves N+1 = 1 + b* + … + b*^d; the book uses the ratio.
- Wrap-up p. 97: next, trade completeness for low space.

**Traps:** re-sort all of OPEN; complete only on finite spaces; not optimal; this is greedy best-first, not A*.

**Check yourself** — (1) Head of OPEN after I is expanded? (2) h = 0, stable sort: which algorithm? (3) 40 expanded, 8-node solution: EBF, penetrance?
*Answers:* (1) F (9), generated at step 1. (2) DFS. (3) 5 and 0.2.

---

## §3.3 Hill Climbing (pp. 97–99)

Hill in the fog: feel the ground, step steepest uphill, stop when nothing goes up. `OPEN ← sort_h(NEW)` (p. 98; p. 98 prints the old form as `append(sort_h(NEW, tail(OPEN)))`, p. 92's form is right). Bridges burned → may not be complete; OPEN not needed.

*Our pseudocode for Hill Climbing — follows Khemani Fig 3.7 (§3.3, p. 98), returned node corrected; h minimised.*

```
HillClimbing(start)                           -- h is minimised here: lower is better
1 current ← start
2 loop                                        -- left only through line 5
3     best ← Head(Sort_h(MoveGen(current)))   -- every neighbour is looked at
4     if h(best) ≥ h(current)                 -- no neighbour is strictly better
5         then return current                 -- a local optimum (or the goal)
6     current ← best                          -- climb; the old node is forgotten
```

- 3: best neighbour (steepest; book lines 2 and 5). 4: continue only if strictly better → plateaus stop it, no cycling (book line 3). 5: return current, the optimum; the book's line 6 prints `return newNode`, a neighbour that is not better: a slip. 6: move; no OPEN/CLOSED.
- Termination: no better successor (not GoalTest). Search → **optimisation**; h = **objective function**; −h turns min into max; **steepest gradient ascent**.
- **MoveGen decides the neighbourhood**, h only assigns heights.

**[ours] HC on Fig 3.4:** S14 (nbrs A12 B13 C10) → C10 (D10 E7 F9 S14) → E7 (C10 H7 I8): best H7 not < 7 → stop at E. The book's printed line 6 would return H.

Best First keeps OPEN (exponential memory, complete on finite); HC throws it away (constant memory, not complete).

**Check yourself** — (1) What replaces GoalTest? (2) Why can't HC loop? (3) Line 4 for maximisation?
*Answers:* (1) "no neighbour strictly better": stops at any local optimum/plateau. (2) Strict improvement each step. (3) `if h(best) ≤ h(current)`, with the highest h sorted first.

---

## §3.4 Local maxima (pp. 99–104)

```
 h
 |              global max
 |    local      /\
 |     /\  ____/   \        plateau = flat "____": strict test fails
 |    /  \/         \
 |___/               \___   ridge [ours, R&N]: crest rising diagonally,
 +------------------------  every axis move goes down
```

- Local maximum: all neighbours lower, better node elsewhere, not connected by the neighbourhood (pp. 99, 108–109). Plateau: label in Fig 3.14. Ridge: not in the book.

**Blocks world** (Figs 3.10–3.13). Start `ABCD, EF`; goal `AEBCD, F` (top first). Successors of S: P (A→table: BCD·EF·A), Q (A→E: BCD·AEF), R (E→A: EABCD·F), T (E→table: ABCD·F·E). Both h **maximised**.
- h1: per block +1 if on the correct block/table, else −1 (goal 6).
- h2: per block, pile beneath correct → +(blocks beneath), else −(blocks beneath); table = 0 (goal 10).

| state | h1 terms A..F | h1 | h2 terms A..F | h2 |
|---|---|---|---|---|
| S | −1 1 1 1 −1 1 | 2 | −3 2 1 0 −1 0 | −1 |
| P | −1 1 1 1 −1 1 | 2 | 0 2 1 0 −1 0 | 2 |
| Q | 1 1 1 1 −1 1 | 4 | −2 2 1 0 −1 0 | 0 |
| R | −1 1 1 1 −1 1 | 2 | −3 2 1 0 −4 0 | −4 |
| T | −1 1 1 1 −1 1 | 2 | −3 2 1 0 0 0 | 0 |
| G | 1×6 | 6 | 4 2 1 0 3 0 | 10 |

- h1 → Q. From Q: P 2, S 2, U (CD·AEF·B) 2, V (CD·BAEF) 2 → **Q is a local maximum**, HC stops.
- h2 → P. From P: S −1, Q 0, W (BCD·F·EA) 2, X (EBCD·F·A) **6** → X → A onto E → goal 10. Path S→P→X→G (−1, 2, 6, 10).
- **[ours]** Fig 3.13 shows 4 of P's 8 moves; the others score 0, −2, −1, 3 (< 6). h2 numbers count blocks *beneath* (wording says "in the pile").
- Fig 3.14: terrain; smooth single-peaked function vs local maximum and plateau.

**Traps:** maximise here; local maxima depend on h and MoveGen.

**Check yourself** — (1) h1, h2 of T? (2) Why h1 likes Q, h2 not? (3) HC move from X with h2?
*Answers:* (1) 2 and 0. (2) h2 sees the pile under A (EF) is wrong: −2. (3) A onto E, h2 = 10.

## §3.4.1–3.4.4 HC properties (pp. 104–106)

Not complete (h = 0 → stops at once); no quality guarantee; **constant space** ("strongest feature"); **linear time** (length of ascent). Greedy. **Nonserializable subgoals** (Korf 1985): along a human Rubik's/8-puzzle solution h passes many local minima (Fig 3.15) → motivates Beam (§3.7) and macro operators (§3.9).

### Properties derived

- **3.4.1** Line 4's test (book line 3) never mentions the goal ⇒ HC stops at any node with no strictly better neighbour (goal, local optimum, plateau) and has no OPEN to fall back on. Examples: h1 blocks world stops at Q (4 vs 6); Fig 3.4 map stops at E. h = 0 ⇒ loop never runs.
- **3.4.2** No comparison of routes; value reached may be only local. **[ours]** Fig 3.7 returns a node, not a path: record moves if the path matters.
- **3.4.3** Holds current node, best neighbour, the neighbours being compared; never an old node. **[ours]** "Constant" = independent of search length; still proportional to the number of neighbours (S has 4, P has 8).
- **3.4.4** Time = (route length + 1) × neighbours per node × cost of h. **[ours]** Strict improvement ⇒ route ≤ number of distinct h values; SAT with m clauses: ≤ m moves.

**Work on the blocks world [ours, script]:**

| h | route (values) | moves | MoveGen calls | h evaluations | goal? |
|---|---|---|---|---|---|
| h1 | S (2) → Q (4) | 1 | 2 | 8 (4 + 4) | no |
| h2 | S (−1) → P (2) → X (6) → G (10) | 3 | 4 | 22 (4 + 8 + 7 + 3) | yes |

**Nonserializable subgoals on Fig 3.3's start [ours, script]:** shortest solution 13 moves (BFS). Along it, Manhattan (tiles only): 9 8 7 6 5 **6 7** 6 5 4 3 2 1 0; book's h2 (blank counted): 10 10 8 6 6 8 8 6 6 6 4 4 2 0. Even the optimal path goes uphill for two moves. HC with book h2 cannot start (all three successors 10 = start's 10); with book h1 it moves once (U or L, 5) then is stuck.

Traps: HC is not complete even on finite spaces; constant ≠ one node; linear in climb length, not space size; local optima come from (h, MoveGen). In the book: pp. 104–105; Fig 3.15 labels sit at successively deeper dips.

*Check:* (1) SAT with 20 clauses: ≤ 20 HC moves. (2) Fig 3.3 + book h2: all successors tie at 10 ⇒ strict test fails at once. (3) h2 blocks run: 22 evaluations, 4 MoveGen calls; the call at G ends the loop. (4) Nonserializable = subgoals cannot be achieved one after another without undoing earlier ones.

---

## §3.5 Solution space search (pp. 106–109)

- **Constructive** (extend partial solutions; N-queens from empty board) vs **perturbation** (nodes = candidates; move = perturb; N-queens from random placement). Global (Best First) vs local (HC). Local perturbation = **neighbourhood search**. h → **objective function**.

| | state space | solution space |
|---|---|---|
| node | situation on the way | complete candidate |
| move | action | perturbation |
| answer | path | single node |
| MoveGen | domain rules | design choice |

**Box 3.1 SAT.** `F = ((a ∨ ¬e) ∧ (e ∨ ¬c)) ⊃ (¬c ∨ ¬d)`, satisfied by {a=T, c=T, d=F, e=F}; CNF = `(¬a ∨ ¬c ∨ ¬d ∨ ¬e)` (verified over 16 assignments **[ours]**). NP-complete (Cook 1971); 2^100 ≈ 10^30; ~3×10^14 centuries at 10^6/s. 3-SAT NP-complete, 2-SAT polynomial. Believed: no NP-complete problem has better than exponential worst-case time. k-SAT complexity is measured in formula size (at most polynomial in the number of variables).

### Logic primer: Boolean operators behind Box 3.1

| Symbol | Name | Read as | True when |
|---|---|---|---|
| `¬x` | NOT | "not x" | x is false |
| `x ∧ y` | AND | "x and y" | both true |
| `x ∨ y` | OR (inclusive) | "x or y" | at least one true |
| `x ⊃ y` | IMPLIES (→, ⇒) | "if x then y" | every case except x=1, y=0 |

| x | y | ¬x | x∧y | x∨y | x⊃y |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | **0** |
| 1 | 1 | 0 | 1 | 1 | 1 |

- **⊃ as a promise:** "if it rains, I bring an umbrella" is broken only by rain without an umbrella. So **x ⊃ y ≡ ¬x ∨ y**.
- **Binding order:** ¬, then ∧, then ∨, then ⊃.
- **Rules:**
  - ¬(x∧y) ≡ ¬x∨¬y and ¬(x∨y) ≡ ¬x∧¬y (De Morgan: move the NOT inside and flip the operator).
  - ¬¬x ≡ x.
  - x∨(y∧z) ≡ (x∨y)∧(x∨z).
  - x∨¬x ≡ 1.
- **Reading F:** "if (a or ¬e) and (e or ¬c), then (¬c or ¬d)". The part before ⊃ is the premise; the part after is the conclusion.
- **Route 1, where F fails:** the premise must be 1 and the conclusion 0. Conclusion 0 needs c=d=1. Then e∨¬c needs e=1, and a∨¬e needs a=1. So F fails only at a=c=d=e=1, which gives `(¬a ∨ ¬c ∨ ¬d ∨ ¬e)`.
- **Route 2, algebra **[ours]**:**
  ```
  F = ¬[(a∨¬e)∧(e∨¬c)] ∨ ¬c ∨ ¬d     x⊃y ≡ ¬x∨y
    = ¬(a∨¬e) ∨ ¬(e∨¬c) ∨ ¬c ∨ ¬d    De Morgan on ∧
    = (¬a∧e) ∨ (¬e∧c) ∨ ¬c ∨ ¬d      De Morgan on ∨, ¬¬e = e
    = (¬a∧e) ∨ ¬e ∨ ¬c ∨ ¬d          (p∧c)∨¬c ≡ p∨¬c
    = ¬a ∨ ¬e ∨ ¬c ∨ ¬d              (¬a∧e)∨¬e ≡ ¬a∨¬e
  ```
  The trick is **(p∧q)∨¬q ≡ p∨¬q**: if q is false, ¬q already wins. Every line was checked by script to have the same truth table. 15 of the 16 assignments to a, c, d, e satisfy F; only 1111 fails.
- **The SAT skill you need:**
  - A clause is true if *any* literal is true.
  - A CNF formula is true only if *every* clause is.
  - So e(n) = the number of clauses with at least one true literal.
  - (x∨y) ≡ (¬x⊃y): a 2-clause is an implication, which is why 2-SAT is easy.
- ⊃ appears again in Week 10 (rules vs logical implications). Further reading: Wikipedia "Truth table", "Material conditional", "De Morgan's laws", "Conjunctive normal form".

**Instance (p. 108):** `(b∨¬c)(c∨¬d)(¬b)(¬a∨¬e)(e∨¬c)(¬c∨¬d)`, bits a b c d e.
- 1-flip of 01010: 11010 (4), 00010 (5), 01110 (3), 01000 (5), 01011 (4); e(01010) = 4 **[e-values ours]**.
- 2-flip: 10010, 11110, 11000, 11011, 00110, 00000, 00011, 01100, **01111** (book prints 01110: misprint), 01001. Count nCk.
- Sparse: cheap steps, more local optima; dense: fewer optima, expensive; all-subsets: no local optima (= brute force).
- **[ours]** Under 1-flip the only non-solution local max is 01101 (5); under 2-flip none.

**Check yourself** — 1-flip neighbours of 11111? *Answer:* 01111 4, 10111 3, 11011 3, 11101 4, 11110 3.

## §3.6 VND (p. 109)

*Our pseudocode for Variable Neighbourhood Descent — follows Khemani Fig 3.16 (§3.6, p. 109).*

```
VND(start, MoveGen_1, …, MoveGen_N)               -- listed sparsest first
1 current ← start
2 for k ← 1 to N
3     current ← HillClimbing(current, MoveGen_k)  -- start where round k − 1 stopped
4 return current                                  -- an optimum of the last neighbourhood
```
Sparse first, denser when stuck (Hansen & Mladenović 2002; Hoos & Stützle 2005). The book's caption says N, its loop n: the same number; the text's VDN = VND. Line 3 needs HC to start from a given node with a given MoveGen and return where it stopped.
**[ours]** From 11111: flip-1 HC 11111(3)→01111(4)→01101(5); flip-2 HC 01101→00001(6).

**Counted [ours, script]** (5 bits: 1-flip step = 5 evaluations, 2-flip step = 10):

| from 11111 | route (e) | evaluations | result |
|---|---|---|---|
| HC 1-flip | 3 → 4 → 5 | 15 | stuck at 5 |
| HC 2-flip | 11111 (3) → 01101 (5) → 00001 (6) | 30 | solved |
| VND 1 then 2 | … 01101 (5) → 00001 (6) | 15 + 20 = 35 | solved |

On a toy the dense neighbourhood alone is cheaper; VND pays when n is large (2-flip step ≈ n²/2 evaluations). Over all 32 starts: HC 1-flip reaches 6 from 28, VND from 32. **[ours]** "Denser" should mean nested: "flip exactly 3 bits" has three non-solution local maxima (00010, 01000, 10001) on this instance though 2-flip has none; use "flip up to k bits".

Properties (derived; book states none): constant space; time = sum of n HC runs; not complete (final node only an optimum of MoveGen(n); all-subsets last ⇒ global optimum by brute force).

Traps: each round starts where the last stopped; book's VND is one pass i = 1…n, never back to MoveGen(1) (many published VNDs restart at k = 1 **[outside the book]**); deterministic.

*Check:* (1) VND from 01101: round 1 no move (local max 5); round 2 → 00001 (6). (2) 100 variables: 1-flip step 100 evaluations, 2-flip 4,950. (3) Returned node is a MoveGen(1) optimum only if neighbourhoods are nested.

## §3.7 Beam Search (pp. 109–111)

Keep b best per level from successors of all b nodes; only better nodes (extension of HC); constant memory. Used in speech processing (Huang et al. 2001). **No pseudocode in the book.** Ours:

*Our pseudocode for Beam Search — the book gives none (§3.7, pp. 109–111).*

```
BeamSearch(start, b)                              -- ours: the book gives no pseudocode
 1 beam ← (start)
 2 loop
 3     if some node in beam is a goal then return it  -- e(n) = 6 for SAT
 4     candidates ← ( )
 5     for each n in beam
 6         for each m in MoveGen(n)
 7             if h(m) is better than h(n)        -- forward to better nodes only
 8                 then candidates ← Cons(m, candidates)
 9     if Null(candidates) then return the best node in beam  -- HC-style stop
10     beam ← first b elements of Sort_h(candidates)
```
(b = 1 is HC; duplicates kept as in Fig 3.18; add CLOSED on graphs.)

**Fig 3.18, b = 2, start 11111 (e = 3):**

| level | children (e) | beam |
|---|---|---|
| 1 | 01111 4, 10111 3, 11011 3, 11101 4, 11110 3 | 01111, 11101 |
| 2 | from 01111: 11111 3, 00111 4, 01011 4, 01101 5, 01110 3* ; from 11101: 01101 5, 10101 4, 11001 4, 11111 3, 11100 4 | 01101, 01101 |
| 3 | 11101 4, 00101 5, 01001 5, 01111 4, 01100 4 | none better → **fails** |

Duplicates make effective width 1. **[ours]** deduped widths 1–4 still end at 5. From 01110 (*): 01110(3)→01010(4)→00010(5)→00000(6). Solutions: 00000, 00001, 10000. Good start matters → Ch 4 random restarts. Alternative: don't stop at optima → Tabu.

**Check yourself** — Beam b = 2 from 01110? *Answer:* {01010, 01100} (4) → {00010, 01000} (5) → 00000 (6).

---

## §3.8 Tabu Search (pp. 111–115)

Exploit h + explore (Michalewicz & Fogel 2004). Don't stop at an optimum; keep best. Memory: circular-queue CLOSED of last k nodes, or **M vector** of recent component changes. **Tabu tenure tt**: with tt = 2 a flipped bit can be flipped back after two other moves; only bits with M = 0 may flip.

**Example (p. 112):** `C1(¬a∨¬b) C2(¬c∨b) C3(c∨d) C4(¬d∨b) C5(a∨d)`, order a b c d, tt = 2, start 0000 (e 3).

| step | candidate | printed C1..C5, e | true C1..C5, e |
|---|---|---|---|
| 1 | 0001 | 11111, 4 | 11101, 4 |
| 1 | 0010 | 10110, 3 | same |
| 1 | 0100 | 11010, 3 | same |
| 1 | 1000 | 11011, 4 | same |
| 2L (M 2000) | 1001 (shaded) | 11011, 4 | 11101, 4 |
| 2L | 1010 | 10101, **3** | 10111, **4** |
| 2L | 1100 | 01011, 3 | same |
| then | M = [1020]; 1011 (10101, 3), 1110 (01111, 4, shaded); M = [0210] | — follows 1010, not 1001 |
| 2R (M 0002) | 0011 / 0101 / 1001 | 10101 3 / 11111 5 / 11101 4 | all correct |
| 3R (M 0201) | 1101 / 0111 | 01111 4 / 11111 5 | correct; then M = [0120] |

Reading Fig 3.19 (p. 112): grey header cell with thick border = tabu value 2; grey without thick border = tabu value 1; shaded rows = the candidate moved to.

Text: left branch 0000→1000→1001, then only b or c may change (M = [1002]); 0001 is excluded on that path. **Aspiration**: tabu move allowed if all non-tabu moves are worse and it beats all values so far. **Frequency memory** F: penalise frequent moves → diversification.

*Our pseudocode for Tabu Search and MoveTo — follows Khemani Figs 3.20–3.21 (§3.8, pp. 114–115); ties broken as in the book.*

```
TabuSearch(start, tt)                                     -- maximise Eval; a candidate has N components
                                                          -- M[i]: moves until component i may change again
                                                          -- F[i]: how often component i has been changed
 1 for i ← 1 to N: M[i] ← 0, F[i] ← 0
 2 c ← start                                              -- random, or given (0000 in the example)
 3 best ← c
 4 repeat until a stopping rule fixed in advance holds
 5     for i ← 1 to N                                     -- (a) the whole neighbourhood
 6         neighbour[i] ← Change(c, i); value[i] ← Eval(neighbour[i])
 7         allowed[i] ← (M[i] = 0)                        -- false means tabu
 8         if allowed[i] then aIdx ← i, aVal ← value[i]   -- provisional: ends as the LAST allowed i
 9     bIdx ← 1, bVal ← value[1]
10     for i ← 1 to N                                     -- (b) best overall and best allowed; only a strictly better value replaces
11         if value[i] is better than bVal then bIdx ← i, bVal ← value[i]
12         if allowed[i] and value[i] is better than aVal then aIdx ← i, aVal ← value[i]
13     if aVal is not worse than Eval(c)                  -- (c) improving or sideways move
14         then MoveTo(aIdx)
15     else if bVal is better than Eval(best)             -- aspiration: a tabu move beats all so far
16         then MoveTo(bIdx)
17     else                                               -- diversify with the frequency memory
18         for i ← 1 to N
19             if allowed[i] then value[i] ← value[i] − Penalty(F[i]), aIdx ← i, aVal ← value[i]
20         for i ← 1 to N
21             if allowed[i] and value[i] is better than aVal then aIdx ← i, aVal ← value[i]
22         MoveTo(aIdx)                                   -- usually a step downhill
23 return best                                            -- the book leaves the return implicit
```

```
MoveTo(j)                                         -- bookkeeping shared by every move
1 c ← neighbour[j]
2 if Eval(c) is better than Eval(best) then best ← c  -- book: Value(index)
3 F[j] ← F[j] + 1
4 M[j] ← tt + 1                                   -- line 5 brings it down to tt
5 for i ← 1 to N: if M[i] > 0 then M[i] ← M[i] − 1
```

- Our lines: 1–3 init (book 1–4); 4 stopping rule fixed in advance (book 5); 5–7 all N neighbours, allowed if M[i] = 0 (book 6–13); 8 seed = **last** allowed (book 14–15); 9–12 overall best and best allowed, strict (book 18–27); 13–14 best allowed not worse than c → improve or sideways (book 28, 44–45); 15–16 aspiration (book 29–30); 17–22 diversify with penalty, move downhill (book 31–43); 23 return best (implicit in the book). MoveTo: move, update best, F+1, M = tt+1 then decrement all → moved bit ends at tt.
- **[derived]** The first tie (1000 vs 0001, both 4) goes to 0001 (line 8 seed = last allowed; strict > on line 12), exactly as in the book's Fig 3.20 → right branch, reproducing Fig 3.19 right side exactly.

| # | right (= algorithm as written) | left, text (1001) | left, figure (1010) |
|---|---|---|---|
| 1 | 0001 (4) M0002 | 1000 (4) M2000 | 1000 (4) M2000 |
| 2 | 0101 (5) M0201 improve | 1001 (4) M1002 sideways | 1010 (4) M1020 sideways |
| 3 | 0111 (5) M0120 sideways | 1101 (4) M0201 | 1110 (4) M0210 |
| 4 | 1111 (4) M2010 diversify | 0101 (5) M2100 improve | 1111 (4) M0102 |
| 5 | 1110 (4) M1002 | 0111 (5) M1020 | 0111 (5) M2001 improve |

(Penalty(F) = F **[ours]**.)

**Traps:** M entry 2 → 1 → 0; Tabu moves even when all allowed are worse; aspiration needs both conditions; Fig 3.19 has slips.

**Check yourself** — (1) M after 0000→1000→1001? (2) Why 0101→0111? (3) Aspiration at step 4 of the right branch?
*Answers:* (1) [1002]; only b, c may change. (2) Allowed a, c: 1101 (4), 0111 (5); 5 not worse than 5 → lines 13–14, sideways. (3) No: best overall 5 is not better than best so far 5 → diversify.

## §3.9 Peak to peak (pp. 115–117)

Macro operators package move sequences. **MEA** (Newell & Simon 1972): reduce the largest difference first (IIT Madras → IIT Bombay guesthouse: flyToMumbai, then two sub-problems). **Korf 1985**: macros between peaks of h on the Rubik's cube (Fig 3.15), applied blindly; can be **learned** offline. Author's six cube steps: top cross, top layer, middle layer, bottom corners in position, orientation, bottom cross. Knowledge = fast solving but costly acquisition.

**Why macros.** Nonserializable subgoals force good solutions to go down in h before up; a macro treats "down then up" as one move, so the climber only sees peak → higher peak.

**Worked example [ours, script]:** HC with h1 stuck at Q (BCD · AEF, 4). Best state within 2 moves of Q: 4 (no escape even for a 2-move neighbourhood); within 3 moves: the goal (6). Macro "A aside, E onto B, A onto E":

| step | piles | h1 |
|---|---|---|
| Q | BCD · AEF | 4 |
| A to table | BCD · EF · A | 2 |
| E onto B | EBCD · F · A | 4 |
| A onto E | AEBCD · F | 6 (goal) |

MEA tree: Madras → Bombay guesthouse; largest difference = city → flyToMumbai; sub-problems: IIT Madras → Chennai airport, Mumbai airport → guesthouse.

p. 116: knowledge = fast solving, expensive acquisition (worth it only with reuse); heuristics are a first step; most knowledge-based systems use tailored representations; general ones need one integrated representation; KR is an open challenge.

Traps: macros applied blindly (h not consulted inside); MEA reduces the largest difference first, top down; Korf's macros can be learned offline.

*Check:* (1) No 1- or 2-move neighbour of Q beats 4; first better state is 3 moves away. (2) After flyToMumbai: Madras → Chennai airport; Mumbai airport → guesthouse. (3) Macros pay off when similar problems recur.

## §3.10 Discussion (p. 117)

Heuristics give direction (domain dependent). Best First: complete, large space. HC: constant space, not complete, local optima. VND: increases connectivity. Beam: fixed options, constant space, better chances. Tabu: past optima with small memory. Macros: peak to peak with prior knowledge. **All deterministic.**

| method | remembers | at a peak | complete? |
|---|---|---|---|
| Best First | OPEN + CLOSED | takes next-best from OPEN | yes, finite |
| HC | current node | stops | no |
| VND | current node | denser neighbourhood; stops after the last | no |
| Beam | b per level | stops when no better child | no |
| Tabu | current, best, M, F | moves anyway | not claimed; preset criterion |
| Macros | learned macro library | jumps to next peak | not claimed |

*Check:* (1) Constant space: HC, VND, Beam, Tabu; not Best First. (2) Tabu continues past optima; stops by a preset criterion and returns best found. (3) Price of macros: knowledge acquired in advance.

---

## Ch 4 intro (p. 121)

2^100 candidates; at 1000/s since the Big Bang < 1% done (≈ 3.5×10^-10 **[ours]**). HC exploits; Tabu explores deterministically; Ch 4 explores with randomness.

Footnote 1 (p. 165): a tour where every city joins its two nearest neighbours is clearly optimal, but not every optimal tour has this property ⇒ no quick optimality check for TSP; SAT's optimum (all clauses true) is recognised at once. Plan of Ch 4: randomise HC (IHC, Random Walk, SA), then nature-inspired methods (GA, ACO: Week 4 notes, week-04-population-search.html).

*Check:* (1) SAT can stop at e = m; TSP has no optimality test. (2) Steepest ascent exploits; Tabu adds exploration deterministically. (3) 14×10^9 yr × 3.16×10^7 s × 10^3 ≈ 4.4×10^20 vs 2^100 ≈ 1.27×10^30 ⇒ 3.5×10^-10.

## §4.1 Iterated Hill Climbing (pp. 121–123)

*Our pseudocode for Iterated Hill Climbing — follows Khemani Fig 4.1 (§4.1, p. 122), with the newNode/node slip corrected.*

```
IteratedHillClimbing(n)                         -- maximise h; n climbs from random starts
1 bestNode ← a random candidate                 -- just something for line 4 to beat
2 for run ← 1 to n
3     top ← HillClimbing(a random candidate)    -- climb, "higher is better"; stop at a top
4     if h(top) > h(bestNode)                   -- compare the node where HC stopped
5         then bestNode ← top
6 return bestNode
```

- HC's end depends on start and surface; IHC = n random restarts. **Footprint** = starts from which HC reaches the global max (Fig 4.2). Constant space; different results per run; success depends on footprint size; small footprint → huge n → SA.
- **[ours]** miss probability (1 − f)^n; f = 0.05 needs n ≈ 59 for 95%.
- **[ours]** "hills" landscape (footprint 48/100), n = 5: seed 3 starts 3,45,7,76,48 → ends 15(45), 45(60), 15(45), 75(95), 48(60) → 95; seed 4 → 60 (no start in footprint). Plateau starts don't move.

## §4.2 Random Walk and Simulated Annealing (pp. 123–127)

*Our pseudocode for Random Walk — follows Khemani Fig 4.3 (§4.2, p. 123).*

```
RandomWalk(start, n)                            -- n = number of moves
1 current ← start                               -- or a random candidate
2 bestNode ← current
3 repeat n times
4     current ← RandomChoose(MoveGen(current))  -- always move; h is ignored
5     if h(current) > h(bestNode) then bestNode ← current
6 return bestNode
```
Pure exploration, depends on time, never stuck. HC = pure exploitation, depends on surface.

SA: probabilistic move in a random direction; probability grows with gain ΔE; downhill possible. ("Energy": footnote 2, p. 165, annealing = cooling a material at a controlled rate into a minimum-energy state.) **Fig 4.4:** loss A→C < loss B→C, gain C→B > C→A ⇒ A→B likelier than B→A: a tendency towards better maxima. SA suits jagged surfaces with a trend (Fig 4.5), maybe not Fig 4.2 surfaces. **Stochastic HC** = constant bias to better values; SA starts near Random Walk and becomes HC-like as T falls.

**Eq 4.1 (p. 125):** `P(C, N) ← 1/(1 + e^(−ΔE/T))`, ΔE = eval(N) − eval(C); maximisation. Minimisation: drop the minus: `1/(1 + e^(ΔE/T))`.
- T → ∞: P = 0.5 (Random Walk). ΔE = 0: P = 0.5 at all T. Finite T: better > ½, worse < ½. T → 0: step function (HC-like).

| ΔE | book T=1 | T=10 | T=100 | R&N T=1 | T=10 | T=100 |
|---|---|---|---|---|---|---|
| +10 | 1.0000 | 0.7311 | 0.5250 | 1 | 1 | 1 |
| +1 | 0.7311 | 0.5250 | 0.5025 | 1 | 1 | 1 |
| 0 | 0.5 | 0.5 | 0.5 | 1 | 1 | 1 |
| −1 | 0.2689 | 0.4750 | 0.4975 | 0.3679 | 0.9048 | 0.9900 |
| −10 | 0.0000454 | 0.2689 | 0.4750 | 0.0000454 | 0.3679 | 0.9048 |

**Khemani vs R&N:** book's sigmoid applies to every move (improving moves not certain, P(0) = 0.5); R&N/Metropolis accepts improving/equal moves always and worse with e^(ΔE/T). Book's "another variation" (probabilistic only for negative gain, p. 127) = R&N style.

Cooling schedule = how T is lowered; no formula in book (CoolingFunction). **[ours]** geometric αT, linear, logarithmic.

*Our pseudocode for Simulated Annealing — follows Khemani Fig 4.7 (§4.2, p. 127), sigmoid acceptance (Eq 4.1).*

```
SimulatedAnnealing(start)                         -- maximise Eval
 1 current ← start                                -- or a random candidate
 2 bestNode ← current
 3 T ← a large starting value
 4 for epoch ← 1 to numberOfEpochs
 5     repeat M times                             -- simplest inner stopping rule
 6         nb ← RandomNeighbour(current)          -- ONE random neighbour, not the best
 7         ΔE ← Eval(nb) − Eval(current)          -- the gain; positive = better
 8         if Random(0, 1) < 1/(1 + e^(−ΔE/T))    -- Eq 4.1: accept with this probability
 9             then current ← nb
10         if Eval(current) > Eval(bestNode) then bestNode ← current
11     T ← CoolingFunction(T, epoch)              -- once per epoch
12 return bestNode                                -- not the final node
```
One random neighbour (not the best) → works with huge/infinite neighbourhoods. r < P ⇔ move with probability P. Return bestNode.

**[ours] first moves, jagged landscape, seed 3, x = 72, T = 25:** 72→71 ΔE +3 P .530 r .456 yes; 71→70 +10 P .599 r .763 **no**; 71→70 +10 .599 .487 yes; 70→69 −6 .440 .263 **yes**; 69→70 +6 .560 .195 yes; 70→69 −6 .440 .714 no. Ends at the global max x = 58 (96).

**[ours] 300 seeded runs** (success = best equals global max; SA T0 25, α 0.9, 40×50):

| landscape | footprint | HC | IHC5 | IHC20 | RW2000 | SA book | SA R&N | SA ends near top | RW ends near top |
|---|---|---|---|---|---|---|---|---|---|
| local max + plateau | 48 | 47% | 96% | 100% | 57% | 75% | 82% | 75% | 10% |
| smooth few peaks | 31 | 32% | 86% | 100% | 67% | 38% | 48% | 37% | 11% |
| jagged trend | 5 | 6% | 22% | 61% | 67% | 54% | 73% | 61% | 7% |

**Traps:** P(ΔE=0) = 0.5; T→∞ RW, T→0 HC; minimisation sign; one random neighbour; return bestNode.

**Check yourself** — (1) Max, T=10, ΔE=−5? (2) Min, T=2, cost drops by 1? (3) T giving P=0.75 at ΔE=+6? (4) Why real-valued problems?
*Answers:* (1) 1/(1+e^0.5) = 0.378 (R&N 0.607). (2) ΔE = −1, 1/(1+e^(−0.5)) = 0.622. (3) T = 6/ln 3 = 5.46. (4) Needs only one random neighbour.

## Exploration vs exploitation

| method | exploits | explores | escapes optimum? | deterministic? |
|---|---|---|---|---|
| HC | best neighbour | — | no | yes |
| Best First | sorted OPEN | keeps alternatives | backs up | yes |
| VND | HC | denser neighbourhoods | sometimes | yes |
| Beam | best b | b−1 extra | no (fewer traps) | yes |
| Tabu | best allowed | memory (tabu, frequency) | yes | yes |
| IHC | HC | random restarts | by restarting | no |
| Random Walk | — | every move random | never stuck | no |
| SA | gain bias rising as T falls | random downhill moves | yes (early) | no |

Memory escapes traps by forbidding the way back; randomness by breaking "same situation, same move".

---

## Properties table

| algorithm | complete | optimal | time | space | page |
|---|---|---|---|---|---|
| Best First | finite: yes; infinite: depends on h | no | linear (perfect h) / exponential | exponential in practice | 94–97 |
| HC | no | no | linear | constant | 104–105 |
| VND | not stated | not stated | — | constant | 109 |
| Beam | no | no | — | constant | 109–111 |
| Tabu | runs to criterion | keeps best | — | small constant | 111–115 |
| Macro ops | — | — | fast solving | knowledge offline | 115–116 |
| IHC | no (footprint, n) | no | n HC runs | constant | 121–123 |
| Random Walk | no | no | n moves | constant | 123–124 |
| SA | no guarantee | no | epochs × M | constant | 124–127 |

## Khemani vs Russell & Norvig

| topic | Khemani | R&N |
|---|---|---|
| 8-puzzle h1, h2 | blank counted | blank excluded |
| Best First | h only (greedy) | family incl. A* |
| EBF | expanded / solution nodes | b* of uniform tree |
| terrain | local max, plateau | + shoulder, ridge |
| restarts | IHC, footprint | random-restart HC |
| stochastic HC | constant bias to better | random uphill choice |
| Beam | HC extension, only better | local beam search |
| SA acceptance | 1/(1+e^(−ΔE/T)) all moves, P(0)=0.5 | always accept better; e^(ΔE/T) worse |

## Misprints and doubtful readings

| page | printed | meant | sure? | verified |
|---|---|---|---|---|
| 91 | Manhattan with "−" | "+" | sure | verified on the page |
| 90 | moveGen and goalTest "described in Chapter 1" | Chapter 2 (§2.1) | sure | verified on the page |
| 93 | "methods seen in Chapter 1" | Chapter 2 | sure | verified on the page |
| 93 | Fig 3.4 dashed nodes/numbers | unexplained; ignore | – | verified on the page; derived by script |
| 98 | append(sort_h(NEW, tail(OPEN))) | sort_h(append(...)) as p. 92 | sure | verified on the page |
| 98 | Fig 3.7 line 6 return newNode | return node | sure | verified on the page |
| 101 | h2 "every block in the pile" | blocks beneath | sure | derived by script |
| 103 | Fig 3.13 4 successors | 8 exist; result unchanged | sure | derived by script |
| 108 | 9th 2-flip 01110 | 01111 | sure | derived by script |
| 108 | 3×10^14 centuries | 4.0×10^14 with 2^100 (book used 10^30) | sure | derived (arithmetic) |
| 109 | "VDN"; n vs N | VND; same | sure | verified on the page |
| 113 | row 0001 C4 = 1 | 0 (e right) | sure | verified on the page; derived by script |
| 113 | left row 1001 11011 | 11101 (e right) | sure | verified on the page; derived by script |
| 113 | row 1010 e = 3 | e = 4 (10111) | sure | verified on the page; derived by script |
| 113 | left branch shades 1001 / text 1001, but M=[1020], rows 1011, 1110, M=[0210] | those follow 1010 | sure | verified on the page; derived by script |
| 114 | Fig 3.20 seed = last allowed | not an error; decides ties | – | derived by script |
| 115 | MoveTo Value(index) | value of chosen neighbour | likely | verified on the page |
| 122 | Fig 4.1 lines 10–11 newNode | node | sure | verified on the page |
| 123 | Fig 4.3 n undeclared | n random moves | sure | verified on the page |
| 127 | Fig 4.7 line 13 indentation | once per epoch | likely | verified on the page |

---

## Exercises guide (answers hidden on the page; here at the end)

- **3.1** Devise h for Ch 2 exercises — one number for "how much of the goal is done"; cheap; ranks near states higher.
- **3.2** DFS → Best First — sort in the OPEN update (book line 12, our line 11); triples (node parent h).
- **3.3** N-queens h: (B) number of attacking pairs; (A) rank safe placements by free squares left.
- **3.4** 8-puzzle EBF experiment — generate solvable starts by backward random moves; state blank convention.
- **3.5** Parity (Johnson & Story 1879) — inversion parity of tiles (blank ignored) is invariant on 3×3.
- **3.6** HC and Best First on Figs 3.22/3.23 — compute h = 10(|Δcol| + |Δrow|); trace.
- **3.7** Beam width 2 on the same graphs, OPEN/CLOSED per level.
- **3.8** HC vs Tabu — HC on smooth surfaces/fast; Tabu on many local optima with budget.
- **3.9** Three Tabu expansions on the 4-variable formula `(¬a∨d)(c∨b)(¬c∨d)(¬d∨¬b)(a∨¬d)` from 0000, tt = 2.
- **3.10** Uniform Random k-SAT generator.
- **3.11** Compare HC, Beam (3,4), VND (3 neighbourhoods), Tabu (≤ 2 bits) on random 3-SAT; hard near m = 4.24n.
- **4.1** exploitation/exploration; **4.2** SA and temperature; **4.3** SA vs HC (small footprint; prefer HC on smooth surfaces); **4.4** IHC vs SA (vs GA, Week 4) on k-SAT.

**Derived answers [ours; edges as we read them from p. 119 — check against your copy of the book]:**
- 3.6, Fig 3.22: h S140 A110 B100 C80 D120 E50 F120 H80 K60 I100 J80 L100 M70 N40 O80 P50 Q10 R60 T20 G0. HC: S→D→I→M→P, stuck at P (50). Best First: S, D, I, M, P, J, H, N, G; path S-D-I-M-J-H-N-G.
- 3.6, Fig 3.23: h S140 A70 B110 C90 D60 E120 F50 H100 I80 J70 K40 L70 M50 N90 O70 P20 Q70 R40 G0. HC: S→B→I, stuck at I (80). Best First: S, B, I, C, A, D, F, K, P, G; path S-B-C-A-D-F-K-P-G.
- 3.7 (our Beam with CLOSED, dupes removed): Fig 3.22 {S}→{D}→{I,A}→{M,H}→{N,P}→{G,Q}, path S-D-A-H-N-G. Fig 3.23 {S}→{B,E}→{I,C}→{A,J}→{D}→{F}→{K}→{P}→{G}, path S-B-C-A-D-F-K-P-G.
- 3.9 (algorithm above, ties as in Fig 3.20, Penalty = F): step 1 from 0000 (e 4): 1000 00111 3, **0100 11111 5**, 0010 11011 4, 0001 10110 3 → 0100, M [0200]. Step 2: 1100 01111 4, 0000 10111 4 (b tabu), 0110 11011 4, 0101 11100 3 → all worse, no aspiration → diversify → 1100, M [2100]. Step 3: 0100 5 (a tabu), 1000 3 (b tabu), 1110 01011 3, 1101 11101 4 → 1101 sideways, M [1002].

## Web resources (checked 27 Nov 2026)

- NPTEL 106106226 course page: https://nptel.ac.in/courses/106106226 (lecture list not verifiable statically)
- https://en.wikipedia.org/wiki/Hill_climbing · /Tabu_search · /Simulated_annealing (Metropolis form) · /Beam_search · /Variable_neighborhood_search · /Boolean_satisfiability_problem

## Glossary

aspiration criterion · beam width · blind search · constructive search · cooling schedule · effective branching factor · exploitation/exploration · footprint · frequency memory · heuristic function · local maximum · macro operator · Means Ends Analysis · neighbourhood function · nonserializable subgoals · objective function · penetrance · perturbation search · plateau · steepest gradient ascent · tabu tenure · temperature — definitions on the page's Glossary.

---

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book.
