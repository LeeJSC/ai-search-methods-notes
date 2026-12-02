# Week 2: State Space Search (printable notes)

Week 2 · Khemani Ch 2 · pp. 55–87. Page numbers (p.N) are those of the digital edition; figure and section numbers are the reliable reference. Interactive version: [week-02-state-space-search.html](../week-02-state-space-search.html). All pseudocode here is our own (the book's logic and conventions, our wording and line numbers). Everything marked *(ours)* or *(not from the book)* is not from the book. Every trace was produced by the page's engine and matched line for line by an independent Python script.

**Thesis.** A problem becomes a graph you never store: states are nodes, moves are edges, MoveGen gives a node's neighbours on demand. Search is the bookkeeping of OPEN (seen, waiting) and CLOSED (already examined); the order in which OPEN is served decides everything.

---

## 0. Why this chapter exists

Every later week reuses this chapter's machinery: OPEN, CLOSED, node pairs, MoveGen, GoalTest, ReconstructPath. The one new idea: to search a problem you need only START, **MoveGen** (states one move away) and **GoalTest**. The algorithm is written once, domain-independently.

Later weeks build on this: [Week 3](../week-03-heuristic-search.html), [Week 4](../week-04-population-search.html), [Weeks 5–6](../weeks-05-06-optimal-paths.html).

Story arc: Generate & Test → SS-1 (OPEN bag; loops) → SS-2 (+CLOSED; returns only goal) → SS-3 (paths on OPEN) → node pairs + ReconstructPath → DFS (stack) / BFS (queue) → DBDFS (depth bound) → DFID (bounds 1, 2, 3, …).

## 0½. Reading this chapter's pseudocode

Our pseudocode keeps the book's logic, conventions and operation names, in our own wording and numbering: OPEN and CLOSED in capitals, `--` starts a comment, indentation shows block structure, and a returning `if` needs no `else`. Walkthroughs give the book's line number where it helps.

| Notation | Meaning | Example | Toolkit |
|---|---|---|---|
| `x ← e` | assignment | `OPEN ← ((S NIL))` | [notation](../toolkit.html#notation) |
| `{ } ∪ \ ∈` | sets (SS-1..3): empty, union, difference, member | `{A,B,C} \ {B} = {A,C}` | [sets](../toolkit.html#sets) |
| `( )`, NIL | list, empty list, "no parent" | `(A B C)` | [lists](../toolkit.html#lists) |
| take any n out of OPEN | any choice (rule left open in SS-1..3) | | [notation](../toolkit.html#notation) |
| Head(L) | first element | `Head((A B C)) = A` | [op-head](../toolkit.html#op-head) |
| Tail(L), Rest(L) | all but the first | `Tail((A B C)) = (B C)` | [op-tail](../toolkit.html#op-tail), [op-rest](../toolkit.html#op-rest) |
| Second(L) | second element | `Second((E A)) = A` | [op-second](../toolkit.html#op-second) |
| Head(Rest(Rest(L))) | third element (depth) | `… ((E A 2)) = 2` | [op-third](../toolkit.html#op-third) |
| Cons(x, L) | x in front of L | `Cons(A,(B C)) = (A B C)` | [op-cons](../toolkit.html#op-cons) |
| List(x), MakeList(…) | build a list | `List(G)=(G)`, `MakeList(E,A)=(E A)` | [op-list](../toolkit.html#op-list) |
| Append(L1, L2) | join, L1 first | `Append((X Y),(B C)) = (X Y B C)` | [op-append](../toolkit.html#op-append) |
| Reverse(L) | reverse | `Reverse((G D B S)) = (S B D G)` | [op-reverse](../toolkit.html#op-reverse) |
| Mapcar(OPEN) | heads of the OPEN paths (SS-3) | `((B S)(C S)(E A S)) → (B C E)` | [op-mapcar](../toolkit.html#op-mapcar) |
| Length(L) | number of elements | `Length(((E A 2)(B S 1))) = 2` | [op-length](../toolkit.html#op-length) |
| Null(L) | empty? | `Null(( )) = TRUE` | [op-null](../toolkit.html#op-null) |
| MoveGen(n) | n's children | `MoveGen(A) = (S B E)` | [op-movegen](../toolkit.html#op-movegen) |
| GoalTest(n) | is n a goal? | `GoalTest(G) = TRUE` | [op-goaltest](../toolkit.html#op-goaltest) |
| OccursIn(n, pairs) | n heads some pair? | `OccursIn(B,((A S)(B S))) = TRUE` | [op-occursin](../toolkit.html#op-occursin) |
| RemoveSeen(nodes, OPEN, CLOSED) | drop kids on OPEN or CLOSED | `(S B E) → (E)` | [op-removeseen](../toolkit.html#op-removeseen) |
| MakePairs(list, parent) | pair each with parent | `((D G), E) → ((D E)(G E))` | [op-makepairs](../toolkit.html#op-makepairs) |
| FindLink(x, CLOSED) | the pair headed by x | `FindLink(A,((E A)(A S)(S NIL))) = (A S)` | [op-findlink](../toolkit.html#op-findlink) |
| ReconstructPath(pair, CLOSED) | follow parents back | `→ (S A E G)` | [op-reconstructpath](../toolkit.html#op-reconstructpath) |

List box picture: `[A | B | C]` — Head = A, Tail = (B C).

---

## Intro (pp. 55–58): states, START, GOAL

- Problem solving = right move at the right time (football, Fig 2.1). Needs a **representation** of situation and moves. One agent for now; multi-agent (games) later.
- **Agent** = the problem solver. **Domain independence** (Fig 2.2): algorithms written once, domains plug in their functions.
- **State space**: elements are states (descriptions of the world). **START** = given state; **GOAL** = one or more desired states; a goal may be described completely (one state) or partially by properties (possibly many states).
- A move changes the state; find a **sequence of moves** START → GOAL (Fig 2.4: several solutions possible).
- The space is **implicit**: only generated states exist explicitly (Fig 2.3: all dotted).

## §2.1 Generate and Test (pp. 58–60)

*Our pseudocode for Generate and Test — follows Khemani Fig 2.5 (§2.1, p.58).*

```
GenerateAndTest()
1 while some candidate is still untried do
2    c ← the next candidate from the generator
3    if c passes the test then                   -- c solves the problem
4       return c                                 -- the book leaves this return unstated
5 return FAILURE                                 -- the generator has run dry
```

- **moveGen(State)**: the set of states reachable in one step (successors / children; input = parent). Fig 2.6.
- **goalTest(State)**: true if the state is a goal (goal given by properties). **goalTest(State, Goal)**: true if State matches the explicit Goal.
- States = nodes, moves = edges: a **graph defined implicitly by moveGen**. The part generated and explored = the **search tree** (Fig 2.7).

### Generate and Test in depth

- Intuition: forgotten padlock code; try 000, 001, … The generator decides everything: does it produce every candidate, without repeats? How many are there? *(our analogy)*
- Two kinds of generator: whole candidates, or one move at a time from seen states via moveGen. SS-1 is the first refinement of G&T: forward state space search (p. 62).
- Worked example *(ours, script-checked)*: 4-queens, one queen per row, columns as a list. Counting generator over all 4^4 = 256 lists: the **115th** candidate tested is the first solution **(2 4 1 3)**; the only other solution is (3 1 4 2). Row-by-row generator that offers only safe columns: 8 partial boards, same answer. 8-queens: 8^8 = 16,777,216 one-per-row candidates; C(64,8) = 4,426,165,368 if any 8 squares.
- Properties: complete iff the generator is **systematic**; reports failure only if candidates are finite and never repeated; time = candidates × cost of a test; Fig 2.5 leaves the return of the passing candidate implicit (our line 4 states it).
- Traps: a random generator is not systematic. SS-1 = G&T with moveGen as generator; its loops = the generator repeating candidates.

*Check:* (1) n-queens uses goalTest(State) (property); 8-puzzle uses goalTest(State, Goal). (2) Random generator on 4-queens: finds a solution with probability → 1, but can never report "no solution". (3) Fig 2.6's six states are successors/children; the centre is their parent.

## State space vs search tree; OPEN vs CLOSED vs not yet seen

Two common misconceptions.

**Misconception 1:** "state space = search tree" / "state space = all permutations of paths". **Wrong.** State space = set of states + moves, fixed by the problem. Search tree = what the algorithm has generated so far, with parent links; it can repeat states and be infinite even if the space is finite.

**Misconception 2:** "search tree = only visited nodes". **Wrong.** It also contains generated-but-not-expanded nodes (OPEN).

| | State space | Search tree |
|---|---|---|
| nodes | states, once each | copies of states with parent links; repeats possible |
| edges | moves | "generated as a child of" |
| defined by | the problem (MoveGen) | the algorithm, as it runs |
| size | fixed (tiny graph 7; MLGC 10) | grows; can be infinite |

Tiny graph and its search tree expanded to depth 2 with no memory (r = repeat):

```
graph: S-A S-B S-C A-B A-E B-D D-C D-E D-G C-G E-G      (7 states, fixed)

tree:              S
          /        |         \
         A         B          C
       / | \     / | \      / | \
      Sr Br E   Sr Ar D    Sr Dr G       13 nodes, 6 repeats; grows for ever
```

MLGC: 10 states, but MLGC-L → MG-R → MLGC-L → … makes the tree infinite without a repeat check. CLOSED exists to stop that.

Three colours: **not yet seen** (in neither list, not in the tree) · **OPEN** (generated, waiting: tree leaf) · **CLOSED** (picked and examined). Example: DFS after picking S and A on the tiny graph: CLOSED = ((A,S)(S,Nil)), OPEN = ((E,A)(B,S)(C,S)), not yet seen = D, G. Tree = S→A,B,C; A→E (5 nodes).

```mermaid
graph TD
  S["S (CLOSED)"] --> A["A (CLOSED)"]
  S --> B["B (OPEN)"]
  S --> C["C (OPEN)"]
  A --> E["E (OPEN)"]
```

Book's drawing conventions: Fig 2.14 shaded = CLOSED, dotted = OPEN, starburst = picked next; Fig 2.23 dark grey = CLOSED, light grey = OPEN; Fig 2.25 double circle = CLOSED, blank = OPEN, black = being examined.

**Check yourself** — Q1 tree size in the example? Q2 can a tree node be unexpanded? Q3 max tree size for SS-1 on MLGC? Q4 property of problem or algorithm?
*Answers:* 5 (S, A, E, B, C); yes, every OPEN node; unbounded; the tree belongs to the algorithm.

## Box 2.1 and river crossings (pp. 60–62)

- Missionaries & Cannibals (p. 60): 3 + 3, boat seats two, cannibals must never outnumber missionaries on a bank. Footnote 1 (p. 87): alternative rule, outnumbering missionaries convert cannibals.
- MLGC: man ferries lion, goat, cabbage; boat takes one; no goat alone with lion or with cabbage.
- **M&C solved** *(our BFS, script-checked)*: state = (missionaries left, cannibals left, boat side); legal if on each bank missionaries are 0 or ≥ cannibals. 20 legal states, 16 reachable (00L, 03R, 30L, 33R are not). Shortest solution, 11 crossings: `33L → 31R → 32L → 30R → 31L → 11R → 22L → 02R → 03L → 01R → 11L → 00R`. Key move goes backwards (11R → 22L).

Representation 1 (p. 61): `start S = ((M G L C B) ())`, `goal G = (() (M G L C B))`. Generate-all from start gives `((G L C)(M B)), ((L C)(M G B)), ((G C)(M L B)), ((G L)(M C B))`; only `((L C)(M G B))` is legal. Drawbacks: alternating directions; redundancy.

Representation 2: `start S = (M L G C Left)`, `goal G = (M L G C Right)`; list the boat's bank. M is redundant. (Our shorthand: MLGC-L, MG-R, …)

*Our pseudocode for the MLGC moveGen and its legality test — follows Khemani Box 2.1 (§2.1, pp.61–62). The book states moveGen as steps in words; the logic is the same.*

```
MoveGen(N)                                    -- N: who is on the boat's bank, and which bank that is
1 successors ← { }
2 far ← {M L G C} \ N                         -- who is on the other bank
3 side ← the bank opposite to N's bank
4 S ← far ∪ {M}, on side                      -- the man rows across alone
5 if Legal(S) then add S to successors
6 for each entity E in N, other than M, do
7    S' ← S ∪ {E}, on side                    -- the man takes E with him
8    if Legal(S') then add S' to successors
9 return successors

Legal(S)                                         -- S: the bank the man has just reached
1 if neither G nor C is in S then return FALSE   -- goat and cabbage left alone
2 if neither L nor G is in S then return FALSE   -- lion and goat left alone
3 return TRUE
```
The far bank (line 2) is the complement of N with respect to {M L G C}. A state is illegal when both G and C, or both L and G, are missing from the bank the man has reached ("missing" = left unattended on the other bank).

Worked: moveGen(MLGC-L) = (MG-R). moveGen(MLC-L) = (MG-R MLG-R MGC-R).

**Exercise: the whole MLGC state space.** Starting from (M L G C Left), apply MoveGen to every new state until no new states appear. How many states and moves are there? What are the shortest solutions? Try it before opening the answer.

<details><summary>Spoiler: answer to the MLGC exercise</summary>

10 states, 10 moves (script-verified):

```
            (M L G C Left)  START
                 | G across
            (M G Right)
                 | back alone
            (M L C Left)
      L across /        \ C across
  (M L G Right)          (M G C Right)
      | G back               | G back
  (M G C Left)           (M L G Left)
      C across \        / L across
            (M L C Right)
                 | back alone
            (M G Left)
                 | G across
            (M L G C Right)  GOAL
```
Why 10: far bank must be empty, one item, or {L,C}: 5 choices × 2 sides. Two shortest solutions, 7 crossings: G, back, L, G back, C, back, G (or C before L). Tree infinite with repeats. Key move: bring the goat back.

BFS on MLGC (script):

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(MLGC-L,Nil)**) | ( ) | start |
| 1 | (**(MG-R,MLGC-L)**) | ((MLGC-L,Nil)) | MLGC-L expanded: MG-R new |
| 2 | (**(MLC-L,MG-R)**) | ((MG-R,MLGC-L)(MLGC-L,Nil)) | MG-R expanded: MLC-L new, MLGC-L on CLOSED |
| 3 | (**(MLG-R,MLC-L)**(MGC-R,MLC-L)) | ((MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MLC-L expanded: MG-R on CLOSED, MLG-R new, MGC-R new |
| 4 | (**(MGC-R,MLC-L)**(MGC-L,MLG-R)) | ((MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MLG-R expanded: MLC-L on CLOSED, MGC-L new |
| 5 | (**(MGC-L,MLG-R)**(MLG-L,MGC-R)) | ((MGC-R,MLC-L)(MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MGC-R expanded: MLG-L new, MLC-L on CLOSED |
| 6 | (**(MLG-L,MGC-R)**(MLC-R,MGC-L)) | ((MGC-L,MLG-R)(MGC-R,MLC-L)(MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MGC-L expanded: MLG-R on CLOSED, MLC-R new |
| 7 | (**(MLC-R,MGC-L)**) | ((MLG-L,MGC-R)(MGC-L,MLG-R)(MGC-R,MLC-L)(MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MLG-L expanded: MLC-R on OPEN, MGC-R on CLOSED (nothing added) |
| 8 | (**(MG-L,MLC-R)**) | ((MLC-R,MGC-L)(MLG-L,MGC-R)(MGC-L,MLG-R)(MGC-R,MLC-L)(MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MLC-R expanded: MG-L new, MLG-L on CLOSED, MGC-L on CLOSED |
| 9 | (**(MLGC-R,MG-L)**) | ((MG-L,MLC-R)(MLC-R,MGC-L)(MLG-L,MGC-R)(MGC-L,MLG-R)(MGC-R,MLC-L)(MLG-R,MLC-L)(MLC-L,MG-R)(MG-R,MLGC-L)(MLGC-L,Nil)) | MG-L expanded: MLC-R on CLOSED, MLGC-R new |
| | **MLGC-R is at the head and is picked: GoalTest true. ReconstructPath gives MLGC-L MG-R MLC-L MLG-R MGC-L MLC-R MG-L MLGC-R.** (picks: 10) | | |

</details>

**Traps:** count legal reachable states, not 16 placements, not paths; apply legal() to the bank left behind.

## Eight puzzle, weak methods (p. 62)

```
Start      R:6 right   U:8 up     L:2 left    L then R    L then U    Goal
6 _ 2      _ 6 2       6 8 2      6 2 _       6 _ 2       6 2 4       1 2 3
1 8 4      1 8 4       1 _ 4      1 8 4       1 8 4       1 8 _       8 _ 4
7 3 5      7 3 5       7 3 5      7 3 5       7 3 5       7 3 5       7 6 5
```
Moves are named by the **tile's** direction (blank moves opposite). L then R returns to Start: a loop. Nilsson (1971). **Weak methods** = general methods for many domains. **Forward state space search**: START → GOAL.

---

## §2.2 SimpleSearch1 (pp. 62–65)

*Our pseudocode for SimpleSearch1 — follows Khemani Fig 2.9 (§2.2, p.63).*

```
SimpleSearch1()
1 OPEN ← {start}                    -- a bag of states waiting to be examined
2 while OPEN is not empty do
3    take any state n out of OPEN   -- no rule yet for which one
4    if GoalTest(n) then
5       return n                    -- the state only, not the path
6    OPEN ← OPEN ∪ MoveGen(n)       -- every child goes in, unchecked
7 return FAILURE                    -- nothing left to try
```
OPEN is a bag. Line 3 deliberately unspecified (the book chooses n, then removes it: book lines 3–4). Returns only the state.

**Box 2.2** Hydra/CombEx: each node removed puts many in; exponential growth; need sword skill (search) and knowledge of where to strike.

Tiny graph (Fig 2.10), MoveGen alphabetical: S(A B C) A(S B E) B(S A D) C(S D G) D(B C E G) E(A D G) G(C D E). Start S, goal G.

Fig 2.11 (book): `(S̲) (AB̲C) (S̲ACD) (AB̲CACD) (S̲ACACDACD) …` — picks S, B, S, B forever. (Its counts are a sketch: a bag gives 5, 7, 9… entries.) Our bag trace:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**S**) | ( ) | start |
| 1 | (A**B**C) | ( ) | S picked: A new, B new, C new |
| 2 | (**S**ADAC) | ( ) | B picked: S new, A new, D new |
| 3 | (A**B**CADAC) | ( ) | S picked: A new, B new, C new |
| 4 | (**S**ADACADAC) | ( ) | B picked: S new, A new, D new |
| 5 | (A**B**CADACADAC) | ( ) | S picked: A new, B new, C new |
| 6 | (SADACADACADAC) | ( ) | B picked: S new, A new, D new |
| | *…for ever: S, B, S, B, …* | | |

**Box 2.3** visibility: no mountain-top view; like a maze (Fig 2.12); mark visited places; Ch 3 adds clues.

*Check:* pick sequence reaching G fast? S, C, G. SS-1 on a finite tree terminates? Yes. Returns? the goal state only.

## SimpleSearch2 (pp. 65–66)

*Our pseudocode for SimpleSearch2 — follows Khemani Fig 2.13 (§2.2, p.65).*

```
SimpleSearch2()
1 OPEN ← {start}
2 CLOSED ← { }                             -- states already examined
3 while OPEN is not empty do
4    take any state n out of OPEN
5    CLOSED ← CLOSED ∪ {n}                 -- n counts as seen from now on
6    if GoalTest(n) then
7       return n
8    OPEN ← OPEN ∪ (MoveGen(n) \ CLOSED)   -- skip children already examined
9 return FAILURE
```
Optional (p. 65): also refuse successors already on OPEN → each state once in the tree. Trace (Figs 2.14, 2.16; sets, OPEN listed alphabetically):

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**S**) | ( ) | start |
| 1 | (**A**BC) | (S) | S picked: A new, B new, C new |
| 2 | (**B**CE) | (AS) | A picked: S on CLOSED, B on OPEN, E new |
| 3 | (C**D**E) | (BAS) | B picked: S on CLOSED, A on CLOSED, D new |
| 4 | (CE**G**) | (DBAS) | D picked: B on CLOSED, C on OPEN, E on OPEN, G new |
| | **G picked: goal. Returns G** | | |

Book Fig 2.16: OPEN (S)(ABC)(BCE)(CDE)(CGE), CLOSED ()(S)(SA)(SAB)(DABS) — same sets. Returns G. **Configuration problems** (n-queens) need only the state; **planning problems** need the path.

## SimpleSearch3 (pp. 66–68)

Paths stored reversed: S→B→D = `(D B S)`; `Cons(G,(D B S)) = (G D B S)`; `Reverse` gives `(S B D G)`; `Mapcar(OPEN)` = heads.

*Our pseudocode for SimpleSearch3 — follows Khemani Fig 2.15 (§2.2, p.67).*

```
SimpleSearch3()
 1 OPEN ← {(start)}                                       -- a set of paths, newest state first
 2 CLOSED ← { }                                           -- examined states (states, not paths)
 3 while OPEN is not empty do
 4    choose any path p in OPEN
 5    h ← Head(p)                                         -- the state p has reached
 6    if GoalTest(h) then
 7       return Reverse(p)                                -- the path, start first
 8    CLOSED ← CLOSED ∪ {h}
 9    fresh ← MoveGen(h) \ CLOSED \ Mapcar(OPEN)          -- not examined, not heading an OPEN path
10    OPEN ← OPEN \ {p}
11    for each s in fresh do OPEN ← OPEN ∪ {Cons(s, p)}   -- p, one move longer
12 return FAILURE
```
Knight's tour: path inside the state (10 × 10 array, centre 8 × 8, squares numbered in visiting order). Loop check "not already in own path" prunes less, saves CLOSED.

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S)**) | ( ) | start |
| 1 | (**(AS)**(BS)(CS)) | (S) | S picked: A new, B new, C new |
| 2 | (**(BS)**(CS)(EAS)) | (AS) | A picked: S on CLOSED, B on OPEN, E new |
| 3 | ((CS)**(DBS)**(EAS)) | (BAS) | B picked: S on CLOSED, A on CLOSED, D new |
| 4 | ((CS)(EAS)**(GDBS)**) | (DBAS) | D picked: B on CLOSED, C on OPEN, E on OPEN, G new |
| | **G picked: goal. Returns (S B D G)** | | |

Book: last row ((CS)(GDBS)(EAS)); returns **SBDG** (not shortest: SCG). OPEN holds paths, CLOSED states.

*Check:* line stopping duplicate E on OPEN? line 9 (its `\ Mapcar(OPEN)` part). SS-2 picking oldest? S A B C E D G (= BFS). Why CLOSED ∪ {h}? states, not paths, are "seen".

## Node pairs, ReconstructPath (p. 68)

*Our pseudocode for ReconstructPath and FindLink — follows Khemani Fig 2.17 (§2.2, p.68).*

```
ReconstructPath(pair, CLOSED)          -- pair = (goal parent)
1 path ← List(Head(pair))              -- (goal)
2 p ← Second(pair)                     -- the goal's parent
3 while p ≠ NIL do
4    path ← Cons(p, path)              -- prepend: the path grows towards the start
5    p ← Second(FindLink(p, CLOSED))   -- one step further back
6 return path                          -- already in start-to-goal order

FindLink(x, CLOSED)                                    -- the pair in CLOSED whose node is x
1 if x = Head(Head(CLOSED)) then return Head(CLOSED)
2 return FindLink(x, Tail(CLOSED))                     -- assumes x is in there
```
Worked (DFS result): (G,E), CLOSED ((D,E)(E,A)(A,S)(S,Nil)): (G) → (E G) → (A E G) → (S A E G); back pointers G→E, E→A, A→S. From here: lists, removeSeen, makeNodes (= MakePairs), always pick the head of OPEN.

Traps: CLOSED must hold pairs; the goal's own pair is passed in, not on CLOSED.

---

## §2.3 DFS (pp. 68–70)

*Our pseudocode for Depth First Search and its helpers RemoveSeen, OccursIn, MakePairs — follows Khemani Fig 2.18 (§2.3, p.69). Our OccursIn uses one parameter name throughout (the book's line 3 says n for node).*

```
DepthFirstSearch(start)
 1 OPEN ← ((start NIL))                              -- one node pair; the start has no parent
 2 CLOSED ← ( )
 3 while not Null(OPEN) do
 4    pair ← Head(OPEN)                              -- always the front of OPEN
 5    n ← Head(pair)
 6    if GoalTest(n) then                            -- goal test when a node is PICKED
 7       return ReconstructPath(pair, CLOSED)
 8    CLOSED ← Cons(pair, CLOSED)
 9    fresh ← RemoveSeen(MoveGen(n), OPEN, CLOSED)   -- children on neither list
10    new ← MakePairs(fresh, n)
11    OPEN ← Append(new, Tail(OPEN))                 -- new pairs in FRONT: a stack
12 return FAILURE

RemoveSeen(nodes, OPEN, CLOSED)                      -- keep the nodes found on neither list
1 if Null(nodes) then return ( )
2 x ← Head(nodes)
3 kept ← RemoveSeen(Tail(nodes), OPEN, CLOSED)       -- filter the rest first
4 if OccursIn(x, OPEN) or OccursIn(x, CLOSED) then
5    return kept                                     -- x was seen already: drop it
6 else
7    return Cons(x, kept)                            -- x is new: keep it, in its place

OccursIn(x, pairs)                            -- is x the node of some pair in the list?
1 if Null(pairs) then return FALSE
2 if x = Head(Head(pairs)) then return TRUE
3 return OccursIn(x, Tail(pairs))

MakePairs(nodes, parent)                               -- pair each node with parent, order kept
1 if Null(nodes) then return ( )
2 first ← MakeList(Head(nodes), parent)                -- (node parent)
3 return Cons(first, MakePairs(Tail(nodes), parent))
```
Helpers at the pick of (A,S): OccursIn(S, CLOSED) TRUE; OccursIn(B, OPEN) TRUE; RemoveSeen((S B E)) = (E); MakePairs((E),A) = ((E A)); Append(((E A)), ((B S)(C S))) = ((E A)(B S)(C S)). Line 11 (book line 12) is the only line that differs from BFS.

Fig 2.19 (matches the book row for row):

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil)**) | ( ) | start |
| 1 | (**(A,S)**(B,S)(C,S)) | ((S,Nil)) | S expanded: A new, B new, C new |
| 2 | (**(E,A)**(B,S)(C,S)) | ((A,S)(S,Nil)) | A expanded: S on CLOSED, B on OPEN, E new |
| 3 | (**(D,E)**(G,E)(B,S)(C,S)) | ((E,A)(A,S)(S,Nil)) | E expanded: A on CLOSED, D new, G new |
| 4 | (**(G,E)**(B,S)(C,S)) | ((D,E)(E,A)(A,S)(S,Nil)) | D expanded: B on OPEN, C on OPEN, E on CLOSED, G on OPEN (nothing added) |
| | **G is at the head and is picked: GoalTest true. ReconstructPath gives S A E G.** (picks: 5) | | |

Traps: examined order S A E D G (not generation order); MoveGen order matters (MoveGen(S) = (C B A) would give SCG); no shortest-path guarantee. Khemani: RemoveSeen checks OPEN and CLOSED; goal test on pick.

*Check:* why (B,S) below (G,E)? stack. Max OPEN? 4. Without the OPEN check? (B,A) also pushed: A → B → D … a different trace.

## §2.4 BFS (pp. 70–72)

*Our pseudocode for Breadth First Search — follows Khemani Fig 2.20 (§2.4, p.70). Only line 11 differs from DFS; the helpers are DFS's.*

```
BreadthFirstSearch(start)
 1 OPEN ← ((start NIL))                              -- one node pair; the start has no parent
 2 CLOSED ← ( )
 3 while not Null(OPEN) do
 4    pair ← Head(OPEN)                              -- always the front of OPEN
 5    n ← Head(pair)
 6    if GoalTest(n) then                            -- goal test when a node is PICKED
 7       return ReconstructPath(pair, CLOSED)
 8    CLOSED ← Cons(pair, CLOSED)
 9    fresh ← RemoveSeen(MoveGen(n), OPEN, CLOSED)   -- children on neither list
10    new ← MakePairs(fresh, n)
11    OPEN ← Append(Tail(OPEN), new)                 -- new pairs at the BACK: a queue
12 return FAILURE
```
BFS on the tiny graph *(our trace; the book gives none)*:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil)**) | ( ) | start |
| 1 | (**(A,S)**(B,S)(C,S)) | ((S,Nil)) | S expanded: A new, B new, C new |
| 2 | (**(B,S)**(C,S)(E,A)) | ((A,S)(S,Nil)) | A expanded: S on CLOSED, B on OPEN, E new |
| 3 | (**(C,S)**(E,A)(D,B)) | ((B,S)(A,S)(S,Nil)) | B expanded: S on CLOSED, A on CLOSED, D new |
| 4 | (**(E,A)**(D,B)(G,C)) | ((C,S)(B,S)(A,S)(S,Nil)) | C expanded: S on CLOSED, D on OPEN, G new |
| 5 | (**(D,B)**(G,C)) | ((E,A)(C,S)(B,S)(A,S)(S,Nil)) | E expanded: A on CLOSED, D on OPEN, G on OPEN (nothing added) |
| 6 | (**(G,C)**) | ((D,B)(E,A)(C,S)(B,S)(A,S)(S,Nil)) | D expanded: B on CLOSED, C on CLOSED, E on CLOSED, G on OPEN (nothing added) |
| | **G is at the head and is picked: GoalTest true. ReconstructPath gives S C G.** (picks: 7) | | |

Figs 2.21–2.22 (b = 3, depth 3, after four expansions): DFS examined root, first child, its first child, first leaf; 5th = next leaf (sibling). BFS examined root and its 3 children; 5th = leftmost node at depth 2.

Criteria (pp. 71–72): **completeness** (complete = systematic: explores everything before failing); **time** = nodes picked; **space** = nodes on OPEN (CLOSED ignored: similar for all; later methods drop it); **quality** = path length for now.

*Check:* BFS pick order S A B C E D G. With MoveGen(S) = (C B A): S C B A D G, path SCG. Difference between DFS and BFS: Append argument order on line 11 (book line 12).

---

## §2.5 Comparison (pp. 72–78)

**Completeness.** Same stopping rule, every unseen child goes on OPEN ⇒ both complete on finite spaces. Infinite with finite branching: DFS may run down an infinite path; BFS finds a solution if one exists. No solution in an infinite space: neither terminates.

**Time.** Depends where the goal lies (Figs 2.23, 2.24; footnote 2: "left to right" = MoveGen order). Model: depth d, branching b, goal at depth d.

```
I = 1 + b + … + b^(d−1) = (b^d − 1)/(b − 1)       (book prints "1 + b − b²": glyph error)
T = I + b^d = (b^(d+1) − 1)/(b − 1)
```
Table 2.1 (b = 10): depth d → leaves 10^d, internal 111…1 (d ones); depth 13: 10^13 leaves, ≈1.1 × 10^12 internal. Most work is at the deepest level. Time = size of CLOSED; hash table makes membership O(1).

```
DFS: best d+1, worst T.
N_DFS = [(d+1) + (b^(d+1) − 1)/(b − 1)] / 2 = (b^(d+1) + bd + b − d − 2) / 2(b − 1) ≈ b^(d+1)/2(b − 1)

BFS: I first, then 1 .. b^d at level d.
N_BFS = (b^d − 1)/(b − 1) + (1 + b^d)/2 = (b^(d+1) + b^d + b − 3) / 2(b − 1) ≈ b^d(b + 1)/2(b − 1)

N_BFS / N_DFS ≈ (b + 1)/b      (printed correctly)
```
**p. 75 prints** (verified on the page): N_DFS line 2 "(b^(d−1) − bd + b − d − 2)/2(b−1)", line 3 "≈ b^d/2"; N_BFS line 1 "+ (1 − b^d)/2", line 2 "b^(d−1) + …", line 3 "≈ b^d(b − 1)/2b". These are misprints; remember the derivation and the ratio. Simulation *(ours)*: averaging over all goal positions gives exactly the average of the extremes (b = d = 3: 22 and 27).

**Box 2.4:** 10^20 nodes at 10^6/s = 10^14 s; 10^5 s/day, 1000 days/year ⇒ 10^6 years. Hofstadter (1986); Gamow.

**Space.** DFS leaves b − 1 siblings per level: `O_DFS = (b − 1)(d − 1) + b = d(b − 1) + 1` (Fig 2.26: b = d = 5 → 21; shrinks as DFS moves right). Backtracking automatic. BFS: entering level d, b^d on OPEN; entering d+1, b^(d+1): exponential.

*Check:* b = 2, d = 3: N_DFS = 9.5, N_BFS = 11.5. b = 3, d = 4: max OPEN DFS 9, BFS 81. DFS complete on infinite spaces? No. Why ignore CLOSED? similar across methods; later methods drop it.

## §2.6 Quality (pp. 78–79)

No move costs ⇒ quality = length. BFS inspects candidates in increasing length ⇒ always shortest. DFS returns the first found (Fig 2.24: the longer one). Infinite: moveGen(⟨x,y⟩) = {⟨x+1,y⟩, ⟨x,y+1⟩}, start ⟨0,0⟩, goal ⟨46,64⟩: DFS runs ⟨1,0⟩, ⟨2,0⟩, … for ever; BFS reaches the goal at depth 110 *(ours)*. Remedy: depth bound.

DFS on ⟨m,n⟩ *(our trace, script-checked; moveGen order ⟨x+1,y⟩ then ⟨x,y+1⟩; RemoveSeen)*:

| # | OPEN (head first) | CLOSED size |
|---|---|---|
| 0 | (⟨0,0⟩) | 0 |
| 1 | (⟨1,0⟩ ⟨0,1⟩) | 1 |
| 2 | (⟨2,0⟩ ⟨1,1⟩ ⟨0,1⟩) | 2 |
| 3 | (⟨3,0⟩ ⟨2,1⟩ ⟨1,1⟩ ⟨0,1⟩) | 3 |
| 4 | (⟨4,0⟩ ⟨3,1⟩ ⟨2,1⟩ ⟨1,1⟩ ⟨0,1⟩) | 4 |
| 5 | (⟨5,0⟩ ⟨4,1⟩ ⟨3,1⟩ ⟨2,1⟩ ⟨1,1⟩ ⟨0,1⟩) | 5 |

Each pick ⟨k,0⟩ pushes ⟨k+1,0⟩ above ⟨k,1⟩: DFS never leaves the x-axis, never succeeds, never fails. BFS: level k (x+y = k) has k+1 points; levels 0–109 = 6,105 picks; ⟨46,64⟩ is 65th in level 110 (order ⟨110,0⟩, ⟨109,1⟩, …) ⇒ picked at **pick 6,170**, path of 110 moves.

Traps: shortest = fewest moves (not cheapest, Ch 5). DFS on an infinite space never returns (failure needs an empty OPEN). Direction of the dive depends on moveGen order. In the book: p. 78 last paragraph (§2.6); Fig 2.24 (p. 73).

*Check:* (1) ⟨x,y+1⟩ first: DFS runs up the y-axis for ever. (2) DBDFS bound 110 finds ⟨46,64⟩ (finitely many points within depth 110; every path to ⟨x,y⟩ has length x+y); bound 109 reports FAILURE. (3) BFS is shortest because it examines all depth-k nodes before depth k+1.

---

## §2.7 DBDFS (p. 79)

*Our pseudocode for Depth Bounded DFS and its MakePairs — follows Khemani Fig 2.27 (§2.7, p.79). Lines 14–15 add the step the book's figure leaves out; MakePairs' brackets are balanced.*

```
DepthBoundedDFS(start, depthBound)
 1 OPEN ← ((start NIL 0))                               -- triples: (node parent depth)
 2 CLOSED ← ( )
 3 while not Null(OPEN) do
 4    triple ← Head(OPEN)
 5    n ← Head(triple)
 6    if GoalTest(n) then                               -- nodes AT the bound are still tested
 7       return ReconstructPath(triple, CLOSED)
 8    CLOSED ← Cons(triple, CLOSED)
 9    depth ← Head(Rest(Rest(triple)))                  -- the third element
10    if depth < depthBound then
11       fresh ← RemoveSeen(MoveGen(n), OPEN, CLOSED)
12       new ← MakePairs(fresh, n, depth)
13       OPEN ← Append(new, Tail(OPEN))
14    else
15       OPEN ← Tail(OPEN)                              -- at the bound: drop it unexpanded
16 return FAILURE

MakePairs(nodes, parent, depth)                               -- depth = the parent's depth
1 if Null(nodes) then return ( )
2 first ← MakeList(Head(nodes), parent, depth + 1)
3 return Cons(first, MakePairs(Tail(nodes), parent, depth))
```
Triples (node, parent, depth); start depth 0; expand iff depth < bound; nodes at the bound are tested, not expanded. **Bug in the book's figure:** the OPEN update (book line 13) sits under *then*, so a node at the bound is never removed from OPEN (infinite loop as printed); our lines 14–15 write the intended `OPEN ← Tail(OPEN)`. Text says "Figure 2.20": it is 2.27. Not complete in general.

Bound 1 *(ours)*:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil,0)**) | ( ) | start |
| 1 | (**(A,S,1)**(B,S,1)(C,S,1)) | ((S,Nil,0)) | S expanded: A new, B new, C new |
| 2 | (**(B,S,1)**(C,S,1)) | ((A,S,1)(S,Nil,0)) | A picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 3 | (**(C,S,1)**) | ((B,S,1)(A,S,1)(S,Nil,0)) | B picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 4 | ( ) | ((C,S,1)(B,S,1)(A,S,1)(S,Nil,0)) | C picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| | *OPEN is empty: FAILURE.* | | |

Bound 2 *(ours)*:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil,0)**) | ( ) | start |
| 1 | (**(A,S,1)**(B,S,1)(C,S,1)) | ((S,Nil,0)) | S expanded: A new, B new, C new |
| 2 | (**(E,A,2)**(B,S,1)(C,S,1)) | ((A,S,1)(S,Nil,0)) | A expanded: S on CLOSED, B on OPEN, E new |
| 3 | (**(B,S,1)**(C,S,1)) | ((E,A,2)(A,S,1)(S,Nil,0)) | E picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(D,B,2)**(C,S,1)) | ((B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | B expanded: S on CLOSED, A on CLOSED, D new |
| 5 | (**(C,S,1)**) | ((D,B,2)(B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | D picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 6 | (**(G,C,2)**) | ((C,S,1)(D,B,2)(B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | C expanded: S on CLOSED, D on CLOSED, G new |
| | **G is at the head and is picked: GoalTest true. ReconstructPath gives S C G.** (picks: 7) | | |

## §2.8 DFID (pp. 79–82)

*Our pseudocode for the basic idea of DFID — follows Khemani Fig 2.28 (§2.8, p.80).*

```
IterativeDeepeningSketch(start)
1 for depthBound ← 1, 2, 3, … do
2    result ← DepthBoundedDFS(start, depthBound)
3    if result is a path then return result        -- the book leaves this stop unstated
```

*Our pseudocode for DFID — follows Khemani Fig 2.29 (§2.8, pp.80–81). Lines 7–20 are DBDFS inlined; the book's newNodes flag and repeat … until loop are replaced by the direct return on line 22, which has the same effect.*

```
DepthFirstIterativeDeepening(start)
 1 depthBound ← 1
 2 previousCount ← 0
 3 loop                                                    -- one cycle per depth bound
 4    count ← 0                                            -- nodes generated in this cycle
 5    OPEN ← ((start NIL 0))                               -- every cycle starts from scratch
 6    CLOSED ← ( )
 7    while not Null(OPEN) do                              -- a depth-bounded DFS
 8       triple ← Head(OPEN)
 9       n ← Head(triple)
10       if GoalTest(n) then
11          return ReconstructPath(triple, CLOSED)
12       CLOSED ← Cons(triple, CLOSED)
13       depth ← Head(Rest(Rest(triple)))
14       if depth < depthBound then
15          fresh ← RemoveSeen(MoveGen(n), OPEN, CLOSED)
16          new ← MakePairs(fresh, n, depth)
17          OPEN ← Append(new, Tail(OPEN))
18          count ← count + Length(new)
19       else
20          OPEN ← Tail(OPEN)                              -- at the bound: drop it unexpanded
21    if count = previousCount then                        -- a deeper bound found nothing new
22       return FAILURE
23    previousCount ← count
24    depthBound ← depthBound + 1
```
Fresh OPEN/CLOSED each cycle; count = nodes generated (text says "examined"); stop with failure when two successive cycles have equal counts. Lines 19–20 add the step the book's Fig 2.29 leaves out (as in Fig 2.27).

Tiny graph *(ours)*:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| | *Pass with depthBound = 1: OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start |
| 1 | (**(A,S,1)**(B,S,1)(C,S,1)) | ((S,Nil,0)) | S expanded: A new, B new, C new |
| 2 | (**(B,S,1)**(C,S,1)) | ((A,S,1)(S,Nil,0)) | A picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 3 | (**(C,S,1)**) | ((B,S,1)(A,S,1)(S,Nil,0)) | B picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 4 | ( ) | ((C,S,1)(B,S,1)(A,S,1)(S,Nil,0)) | C picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| | *OPEN empty, pass over. count = 3, previousCount = 0: different, so depthBound goes up by 1.* | | |
| | *Pass with depthBound = 2: fresh OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start of pass |
| 1 | (**(A,S,1)**(B,S,1)(C,S,1)) | ((S,Nil,0)) | S expanded: A new, B new, C new |
| 2 | (**(E,A,2)**(B,S,1)(C,S,1)) | ((A,S,1)(S,Nil,0)) | A expanded: S on CLOSED, B on OPEN, E new |
| 3 | (**(B,S,1)**(C,S,1)) | ((E,A,2)(A,S,1)(S,Nil,0)) | E picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(D,B,2)**(C,S,1)) | ((B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | B expanded: S on CLOSED, A on CLOSED, D new |
| 5 | (**(C,S,1)**) | ((D,B,2)(B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | D picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 6 | (**(G,C,2)**) | ((C,S,1)(D,B,2)(B,S,1)(E,A,2)(A,S,1)(S,Nil,0)) | C expanded: S on CLOSED, D on CLOSED, G new |
| | **G is at the head and is picked: GoalTest true. ReconstructPath gives S C G.** (picks: 11) | | |

**Overhead.** 𝓛 = b^d, I = (b^d − 1)/(b − 1), I/𝓛 → 1/(b − 1), (𝓛 + I)/𝓛 → b/(b − 1). Binary: at most ≈ 2× BFS; b = 10: ≈ 11% extra (Table 2.1).

**Box 2.5** tournament: each internal node eliminates b − 1 players ⇒ 𝓛 = (b − 1)I + 1, I = (𝓛 − 1)/(b − 1). N_DFID = Σ_{j=0..d} (b^(j+1) − 1)/(b − 1) = [b^(d+2) − b − (d+1)(b − 1)]/(b − 1)² ≈ b/(b−1) × T. (Fig 2.29 starts at bound 1, so its count is 1 less.)

**Our caveat (not in the book):** CLOSED inside a cycle can block a shorter route on graphs, and the count test can then fire early. Graph S–A, S–B, A–Z, Z–Y, B–Y, Y–G:

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| | *Pass with depthBound = 1: OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start |
| 1 | (**(A,S,1)**(B,S,1)) | ((S,Nil,0)) | S expanded: A new, B new |
| 2 | (**(B,S,1)**) | ((A,S,1)(S,Nil,0)) | A picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 3 | ( ) | ((B,S,1)(A,S,1)(S,Nil,0)) | B picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| | *OPEN empty, pass over. count = 2, previousCount = 0: different, so depthBound goes up by 1.* | | |
| | *Pass with depthBound = 2: fresh OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start of pass |
| 1 | (**(A,S,1)**(B,S,1)) | ((S,Nil,0)) | S expanded: A new, B new |
| 2 | (**(Z,A,2)**(B,S,1)) | ((A,S,1)(S,Nil,0)) | A expanded: S on CLOSED, Z new |
| 3 | (**(B,S,1)**) | ((Z,A,2)(A,S,1)(S,Nil,0)) | Z picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(Y,B,2)**) | ((B,S,1)(Z,A,2)(A,S,1)(S,Nil,0)) | B expanded: S on CLOSED, Y new |
| 5 | ( ) | ((Y,B,2)(B,S,1)(Z,A,2)(A,S,1)(S,Nil,0)) | Y picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| | *OPEN empty, pass over. count = 4, previousCount = 2: different, so depthBound goes up by 1.* | | |
| | *Pass with depthBound = 3: fresh OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start of pass |
| 1 | (**(A,S,1)**(B,S,1)) | ((S,Nil,0)) | S expanded: A new, B new |
| 2 | (**(Z,A,2)**(B,S,1)) | ((A,S,1)(S,Nil,0)) | A expanded: S on CLOSED, Z new |
| 3 | (**(Y,Z,3)**(B,S,1)) | ((Z,A,2)(A,S,1)(S,Nil,0)) | Z expanded: A on CLOSED, Y new |
| 4 | (**(B,S,1)**) | ((Y,Z,3)(Z,A,2)(A,S,1)(S,Nil,0)) | Y picked (depth 3 = bound): goal-tested, closed, NOT expanded |
| 5 | ( ) | ((B,S,1)(Y,Z,3)(Z,A,2)(A,S,1)(S,Nil,0)) | B expanded: S on CLOSED, Y on CLOSED (nothing added) |
| | *OPEN empty, pass over. count = 4, previousCount = 4: equal, so DFID returns FAILURE (line 22).* | | |

Fig 2.29 reports failure though S B Y G exists. None of the book's examples are affected.

Traps: first bound 1; expand iff depth < bound; start is re-tested every cycle; count = generated nodes.

*Check:* DBDFS bound 1 on tiny: S A B C, no solution. Why (D,B,2) not expanded: depth = bound. b = 5 overhead: 1.25. b = 4, 64 leaves: 21 matches.

## Closing discussion, Box 2.6 (pp. 82–84)

All three explode; DFS/DFID linear OPEN but exponential CLOSED. Ways forward: constraint propagation (shrink the space), knowledge (guide the search). Blind/uninformed: the goal is used only for termination. Box 2.6: 5-queens solution (columns 1 4 2 5 3) tiled into 25-queens (self-similarity, fractals, Barnsley 1988): knowledge beats search.

### The closing argument

1. Each level costs more than all levels above: b^d > (b^d − 1)/(b − 1) for b ≥ 2 ("ferocious nature of CombEx", p. 82).
2. Time = size of CLOSED, so DFS/DFID's memory is exponential after all (CLOSED).
3. Order fixed in advance; goal used only by GoalTest ⇒ blind/uninformed.
Ways out: constraint propagation (shrink the space; e.g. cross out attacked squares in n-queens *(our illustration)*); knowledge (from fetching stored solutions, as in Box 2.6, to heuristics, Ch 3).

*Check:* (1) Linear OPEN but exponential space: CLOSED holds every examined node. (2) b = 10, levels 0–5 done (111,111 nodes); level 6 = 10^6 ≈ 9× all previous. (3) BFS is blind: its order ignores the goal; shortest path is a by-product of level order.

### Box 2.6 worked out *(beyond the weekly syllabus)*

- 5-queens solution (Fig 2.30) c = (1 4 2 5 3). 25-board = 5 × 5 blocks; occupy the blocks the 5-solution picks; put the 5-solution in each (Fig 2.31). Formula *(ours)*: row 5(I−1)+r → column 5(c(I)−1)+c(r).

| Block-row I | c(I) | rows | queens' columns |
|---|---|---|---|
| 1 | 1 | 1–5 | 1 4 2 5 3 |
| 2 | 4 | 6–10 | 16 19 17 20 18 |
| 3 | 2 | 11–15 | 6 9 7 10 8 |
| 4 | 5 | 16–20 | 21 24 22 25 23 |
| 5 | 3 | 21–25 | 11 14 12 15 13 |

- Script: valid 25-queens; once more gives valid 125-queens. Limits *(ours)*: all 10 five-queens solutions compose validly; 4-queens (2 4 1 3) → invalid 16-board; 0 of 4 six-queens solutions; 28 of 40 seven-queens. The book claims only powers of 5.
- Point: no search at all; knowledge (self-similarity, fractals, Barnsley 1988) beats CombEx. One-per-row space for n = 25: 25^25 ≈ 9 × 10^34.

*Check:* (1) Row 8 → I = 2, r = 3 → column 5·3 + 2 = 17. (2) Columns distinct: c is a permutation of blocks, and each block uses each column once. (3) Box 2.6 involves no search: knowledge gives the answer directly.

---

## The chapter in one page

- START + MoveGen + GoalTest define the space implicitly; the search tree = CLOSED + OPEN with parent links.
- SS-1 loops; SS-2 adds CLOSED; SS-3 stores reversed paths; node pairs + ReconstructPath.
- DFS line 11 `Append(new, Tail(OPEN))` (stack) vs BFS `Append(Tail(OPEN), new)` (queue); book line 12. Goal test on pick; RemoveSeen checks OPEN and CLOSED.
- Tiny graph: DFS S A E D G → SAEG; BFS S A B C E D G → SCG; DFID → SCG.
- N_DFS ≈ b^(d+1)/2(b−1), N_BFS ≈ b^d(b+1)/2(b−1), ratio (b+1)/b. Space DFS d(b−1)+1, BFS b^d. BFS shortest.
- DBDFS: triples, expand iff depth < bound, incomplete. DFID: bounds 1,2,…; shortest, linear space, ≈ b/(b−1) × BFS.

## Properties table

| Algorithm | Complete | Shortest | Time | Space | Returns |
|---|---|---|---|---|---|
| SS-1 | no (loops) | no | — | — | state |
| SS-2 | finite spaces | no | — | — | state |
| SS-3 | finite spaces | no | — | — | path |
| DFS | finite spaces only | no | ≈ b^(d+1)/2(b−1) | d(b−1)+1 | path |
| BFS | yes (incl. infinite, finite b, if a solution exists) | yes | ≈ b^d(b+1)/2(b−1) | b^d → b^(d+1) | path |
| DBDFS | no | no | like DFS | linear | path |
| DFID | yes (stops on finite unsolvable) | yes (trees) | ≈ b/(b−1) × BFS | linear | path |

## Khemani vs Russell & Norvig

| Point | Khemani | R&N / slides |
|---|---|---|
| names | OPEN, CLOSED, MoveGen, node pair | frontier, explored/reached, actions, node |
| goal test | on pick, always | BFS often on generation |
| duplicates | RemoveSeen: OPEN or CLOSED | graph search: frontier/explored (3rd ed.) or reached (4th); tree search: none |
| time | nodes picked | nodes generated/expanded |
| DFS space | d(b−1)+1 | O(bm) |
| iterative deepening | bound from 1, depth < bound expands, CLOSED per cycle, count test | limit from 0, tree search, cutoff/failure |

## Misprints and doubtful readings

Line numbers in this table are the book's; our pseudocode already contains the corrected logic.

| Page | Printed | Meant | Sure | Status |
|---|---|---|---|---|
| 79, 80–81 | OPEN update (Fig 2.27 line 13, Fig 2.29 line 19) inside *then* of the depth test | also pop the head when not expanding | high | verified on the page; derived by script |
| 75 | N_DFS = (b^(d−1) − bd + b − d − 2)/2(b−1) ≈ b^d/2 | (b^(d+1) + bd + b − d − 2)/2(b−1) ≈ b^(d+1)/2(b−1) | high (glyphs medium) | verified on the page; derived by script |
| 75 | N_BFS … (1 − b^d)/2, b^(d−1), ≈ b^d(b−1)/2b | (1 + b^d)/2, b^(d+1), ≈ b^d(b+1)/2(b−1) | high | verified on the page; derived by script |
| 75 | "d nodes", "b^d nodes" | d+1; (b^(d+1)−1)/(b−1) | high | verified on the page |
| 74 | I = 1 + b − b² + … | + | high | verified on the page |
| 79 | "Figure 2.20" | Fig 2.27 | high | verified on the page |
| 79 | MakePairs line 3 brackets unbalanced | Cons(MakeList(…, depth+1), MakePairs(…)) | high | verified on the page |
| 69 | OccursIn line 3 `n` | node | high | verified on the page |
| 68 | "makeNodes" | MakePairs | high | verified on the page |
| 80 | "count of nodes examined" | nodes generated | high | verified on the page |
| 81 | "(𝓛+I)/𝓛 times extra work" | times the work | high | derived by script |
| 82 | Σ from j = 0 | algorithm starts at bound 1 (1 node less) | high | derived by script |
| 64 | Fig 2.11 entry counts | bag arithmetic differs; picks S,B,S,B are the point | medium-high | verified on the page; derived by script |
| 66 | stray edge labels 2, 4, 8 | ignore | high | verified on the page |
| 81 | "nodeP air" | nodePair | high | verified on the page |
| 86 | G drawn black | goal is J | high | verified on the page |
| 83 | "solution for 6. the 5-queens" | stray "6." | high | verified on the page |
| 80–82 | DFID "finds the shortest solution" | on trees; our graph counterexample | high | derived by script |

## Exercises guide (all answers derived, not the book's)

1. **Ex 1 (p.83), pose n-queens as search**: state = columns for rows 1..k; MoveGen adds a non-attacked queen in row k+1; goal k = n; DFS. Fig 2.30 = (1 4 2 5 3).
2. **Ex 2 (p.83), knight's tour algorithm**: 10 × 10 array with visit numbers; MoveGen = knight moves to 0-squares; goal = 64 written; DFS (Warnsdorff heuristic speeds it, outside the book).
3. **Ex 3 (p.84), rabbit leap (Fig 2.32)**: EEE_WWW; 72 reachable states, 13 dead ends, shortest 15 moves: EEE_WWW EE_EWWW EEWE_WW EEWEW_W EEW_WEW E_WEWEW _EWEWEW WE_EWEW WEWE_EW WEWEWE_ WEWEW_E WEW_WEE W_WEWEE WW_EWEE WWWE_EE WWW_EEE.
4. **Ex 4 (pp.84–85), shop visits under closing times**: state (location, shops done, time); move only if t + d_ij ≤ closing(j); DFS.
5. **Ex 5 (p.85), bridge crossing with one umbrella**: state (people on start side, umbrella side, minutes); optimum exactly 60: Amogh+Ameya (10), Amogh back (5), grandparents (25), Ameya back (10), Amogh+Ameya (10).
6. **Ex 6 (p.85), AllOut 5 × 5 as search**: 25 bits; click toggles 4 neighbours (as printed); ≤ 2^25 states; clicks commute and cancel ⇒ choose a subset: DFS over 25 yes/no decisions.
7. **Ex 7 (p.85), can a map be three-coloured?**: colour countries in order avoiding neighbours' colours; DFS; FAILURE refutes the claim that three colours suffice.
8. **Ex 8 (p.85), faster CLOSED membership**: hash table (p. 74), or a seen-bit array.
9. **Ex 9 (p.85), DFID order on Fig 2.33**: A B C | A B D E F C G → stops at G, path A C G.

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| | *Pass with depthBound = 1: OPEN = ((A,Nil,0)), CLOSED = ()* | | |
| 0 | (**(A,Nil,0)**) | ( ) | start |
| 1 | (**(B,A,1)**(C,A,1)) | ((A,Nil,0)) | A expanded: B new, C new |
| 2 | (**(C,A,1)**) | ((B,A,1)(A,Nil,0)) | B picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 3 | ( ) | ((C,A,1)(B,A,1)(A,Nil,0)) | C picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| | *OPEN empty, pass over. count = 2, previousCount = 0: different, so depthBound goes up by 1.* | | |
| | *Pass with depthBound = 2: fresh OPEN = ((A,Nil,0)), CLOSED = ()* | | |
| 0 | (**(A,Nil,0)**) | ( ) | start of pass |
| 1 | (**(B,A,1)**(C,A,1)) | ((A,Nil,0)) | A expanded: B new, C new |
| 2 | (**(D,B,2)**(E,B,2)(F,B,2)(C,A,1)) | ((B,A,1)(A,Nil,0)) | B expanded: D new, E new, F new |
| 3 | (**(E,B,2)**(F,B,2)(C,A,1)) | ((D,B,2)(B,A,1)(A,Nil,0)) | D picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(F,B,2)**(C,A,1)) | ((E,B,2)(D,B,2)(B,A,1)(A,Nil,0)) | E picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 5 | (**(C,A,1)**) | ((F,B,2)(E,B,2)(D,B,2)(B,A,1)(A,Nil,0)) | F picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 6 | (**(G,C,2)**(H,C,2)) | ((C,A,1)(F,B,2)(E,B,2)(D,B,2)(B,A,1)(A,Nil,0)) | C expanded: G new, H new |
| | **G is at the head and is picked: GoalTest true. ReconstructPath gives A C G.** (picks: 10) | | |

10. **Ex 10 (pp.85–86), DFS and BFS on Fig 2.34** (goal J). DFS: S D I H M L G C B F K E J → **SBFJ**. BFS: S D C B A I H G F J → **SAJ**.

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil)**) | ( ) | start |
| 1 | (**(D,S)**(C,S)(B,S)(A,S)) | ((S,Nil)) | S expanded: D new, C new, B new, A new |
| 2 | (**(I,D)**(C,S)(B,S)(A,S)) | ((D,S)(S,Nil)) | D expanded: S on CLOSED, I new, C on OPEN |
| 3 | (**(H,I)**(C,S)(B,S)(A,S)) | ((I,D)(D,S)(S,Nil)) | I expanded: D on CLOSED, H new |
| 4 | (**(M,H)**(L,H)(C,S)(B,S)(A,S)) | ((H,I)(I,D)(D,S)(S,Nil)) | H expanded: C on OPEN, I on CLOSED, M new, L new |
| 5 | (**(L,H)**(C,S)(B,S)(A,S)) | ((M,H)(H,I)(I,D)(D,S)(S,Nil)) | M expanded: L on OPEN, H on CLOSED (nothing added) |
| 6 | (**(G,L)**(C,S)(B,S)(A,S)) | ((L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | L expanded: G new, H on CLOSED, M on CLOSED |
| 7 | (**(C,S)**(B,S)(A,S)) | ((G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | G expanded: C on OPEN, L on CLOSED (nothing added) |
| 8 | (**(B,S)**(A,S)) | ((C,S)(G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | C expanded: S on CLOSED, D on CLOSED, H on CLOSED, G on CLOSED (nothing added) |
| 9 | (**(F,B)**(A,S)) | ((B,S)(C,S)(G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | B expanded: S on CLOSED, F new, A on OPEN |
| 10 | (**(K,F)**(J,F)(A,S)) | ((F,B)(B,S)(C,S)(G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | F expanded: B on CLOSED, K new, J new |
| 11 | (**(E,K)**(J,F)(A,S)) | ((K,F)(F,B)(B,S)(C,S)(G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | K expanded: E new, F on CLOSED |
| 12 | (**(J,F)**(A,S)) | ((E,K)(K,F)(F,B)(B,S)(C,S)(G,L)(L,H)(M,H)(H,I)(I,D)(D,S)(S,Nil)) | E expanded: A on OPEN, J on OPEN, K on CLOSED (nothing added) |
| | **J is at the head and is picked: GoalTest true. ReconstructPath gives S B F J.** (picks: 13) | | |

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| 0 | (**(S,Nil)**) | ( ) | start |
| 1 | (**(D,S)**(C,S)(B,S)(A,S)) | ((S,Nil)) | S expanded: D new, C new, B new, A new |
| 2 | (**(C,S)**(B,S)(A,S)(I,D)) | ((D,S)(S,Nil)) | D expanded: S on CLOSED, I new, C on OPEN |
| 3 | (**(B,S)**(A,S)(I,D)(H,C)(G,C)) | ((C,S)(D,S)(S,Nil)) | C expanded: S on CLOSED, D on CLOSED, H new, G new |
| 4 | (**(A,S)**(I,D)(H,C)(G,C)(F,B)) | ((B,S)(C,S)(D,S)(S,Nil)) | B expanded: S on CLOSED, F new, A on OPEN |
| 5 | (**(I,D)**(H,C)(G,C)(F,B)(J,A)(E,A)) | ((A,S)(B,S)(C,S)(D,S)(S,Nil)) | A expanded: S on CLOSED, B on CLOSED, J new, E new |
| 6 | (**(H,C)**(G,C)(F,B)(J,A)(E,A)) | ((I,D)(A,S)(B,S)(C,S)(D,S)(S,Nil)) | I expanded: D on CLOSED, H on OPEN (nothing added) |
| 7 | (**(G,C)**(F,B)(J,A)(E,A)(M,H)(L,H)) | ((H,C)(I,D)(A,S)(B,S)(C,S)(D,S)(S,Nil)) | H expanded: C on CLOSED, I on CLOSED, M new, L new |
| 8 | (**(F,B)**(J,A)(E,A)(M,H)(L,H)) | ((G,C)(H,C)(I,D)(A,S)(B,S)(C,S)(D,S)(S,Nil)) | G expanded: C on CLOSED, L on OPEN (nothing added) |
| 9 | (**(J,A)**(E,A)(M,H)(L,H)(K,F)) | ((F,B)(G,C)(H,C)(I,D)(A,S)(B,S)(C,S)(D,S)(S,Nil)) | F expanded: B on CLOSED, K new, J on OPEN |
| | **J is at the head and is picked: GoalTest true. ReconstructPath gives S A J.** (picks: 10) | | |

11. **Ex 11 (p.86), DFS storing move pairs**: one current state, OPEN of (forward, backward) moves; undo along the path when backtracking; O(bd) moves + one state.
12. **Ex 12 (p.86), BFS storing moves**: entries are in different branches; need the whole move sequence per entry: O(d·b^d), still exponential.
13. **Ex 13 (p.86), DFID order on Fig 2.34**: S D C B A | S D I C H G B F A J → **SAJ**.

| # | OPEN (**bold** = picked next) | CLOSED | previous step |
|---|---|---|---|
| | *Pass with depthBound = 1: OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start |
| 1 | (**(D,S,1)**(C,S,1)(B,S,1)(A,S,1)) | ((S,Nil,0)) | S expanded: D new, C new, B new, A new |
| 2 | (**(C,S,1)**(B,S,1)(A,S,1)) | ((D,S,1)(S,Nil,0)) | D picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 3 | (**(B,S,1)**(A,S,1)) | ((C,S,1)(D,S,1)(S,Nil,0)) | C picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(A,S,1)**) | ((B,S,1)(C,S,1)(D,S,1)(S,Nil,0)) | B picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| 5 | ( ) | ((A,S,1)(B,S,1)(C,S,1)(D,S,1)(S,Nil,0)) | A picked (depth 1 = bound): goal-tested, closed, NOT expanded |
| | *OPEN empty, pass over. count = 4, previousCount = 0: different, so depthBound goes up by 1.* | | |
| | *Pass with depthBound = 2: fresh OPEN = ((S,Nil,0)), CLOSED = ()* | | |
| 0 | (**(S,Nil,0)**) | ( ) | start of pass |
| 1 | (**(D,S,1)**(C,S,1)(B,S,1)(A,S,1)) | ((S,Nil,0)) | S expanded: D new, C new, B new, A new |
| 2 | (**(I,D,2)**(C,S,1)(B,S,1)(A,S,1)) | ((D,S,1)(S,Nil,0)) | D expanded: S on CLOSED, I new, C on OPEN |
| 3 | (**(C,S,1)**(B,S,1)(A,S,1)) | ((I,D,2)(D,S,1)(S,Nil,0)) | I picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 4 | (**(H,C,2)**(G,C,2)(B,S,1)(A,S,1)) | ((C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | C expanded: S on CLOSED, D on CLOSED, H new, G new |
| 5 | (**(G,C,2)**(B,S,1)(A,S,1)) | ((H,C,2)(C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | H picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 6 | (**(B,S,1)**(A,S,1)) | ((G,C,2)(H,C,2)(C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | G picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 7 | (**(F,B,2)**(A,S,1)) | ((B,S,1)(G,C,2)(H,C,2)(C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | B expanded: S on CLOSED, F new, A on OPEN |
| 8 | (**(A,S,1)**) | ((F,B,2)(B,S,1)(G,C,2)(H,C,2)(C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | F picked (depth 2 = bound): goal-tested, closed, NOT expanded |
| 9 | (**(J,A,2)**(E,A,2)) | ((A,S,1)(F,B,2)(B,S,1)(G,C,2)(H,C,2)(C,S,1)(I,D,2)(D,S,1)(S,Nil,0)) | A expanded: S on CLOSED, B on CLOSED, J new, E new |
| | **J is at the head and is picked: GoalTest true. ReconstructPath gives S A J.** (picks: 15) | | |

14. **Ex 14 (p.86), DFID without CLOSED**: cycles still end (bound); shortest path found (even on our trap graph); but counts keep growing on cyclic graphs (tiny graph, unreachable goal: 3, 11, 31, 70, 146, …) so no termination without a solution; with CLOSED it stops at bound 3 (3, 6, 6). Path must be kept on the stack (no CLOSED for ReconstructPath).
15. **Ex 15 (p.86), DFID effort = sum of its DFSs**: cycle j costs (b^(j+1) − 1)/(b − 1); sum = [b^(d+2) − b − (d+1)(b−1)]/(b−1)² ≈ b/(b−1) × last term.
16. **Ex 16 (p.86), which parallelises best**: BFS levels are parallel but need shared exponential memory; DFS/DFID split by subtree with linear memory per processor (DFID must coordinate cycles). Argue either; justify.
17. **Ex 17 (pp.86–87), choosing an algorithm**: (a) maze robot: DFS (physical backtracking); (b) a winning chess move: depth-bounded / DFID (game search, Ch 8); (c) all winning moves: exhaustive depth-bounded DFS; (d) sensor routing, little memory: DFID (shortest hops, linear memory).

## Web resources

- NPTEL 106106226 course page: https://nptel.ac.in/courses/106106226 (look for the early lectures on state space search, DFS, BFS and DFID).
- Wikipedia, Iterative deepening DFS: https://en.wikipedia.org/wiki/Iterative_deepening_depth-first_search (≈11% extra for b = 10, d = 5).
- PathFinding.js: https://qiao.github.io/PathFinding.js/visual/ (BFS; no DFS option).
- Wikipedia, Wolf, goat and cabbage: https://en.wikipedia.org/wiki/Wolf,_goat_and_cabbage_problem

## Glossary

agent; state / state space; START, GOAL; MoveGen / successors / parent; GoalTest; search tree (CLOSED + OPEN + parent links); OPEN (frontier); CLOSED (examined); pick / examine / expand; node pair / triple / back pointer; configuration vs planning problem; weak methods; forward search; complete = systematic; b, d, 𝓛, I; CombEx; blind = uninformed; self-similarity.

---

*Unofficial study notes for the NPTEL course* AI: Search Methods for Problem Solving *(Prof. Deepak Khemani) and the textbook Deepak Khemani,* A First Course in Artificial Intelligence *(McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book so you can read along. Found a mistake? [Open an issue](https://github.com/LeeJSC/ai-search-methods-notes/issues).*
