# Pseudocode Toolkit — Khemani Chs 2–8 (printable)

Before you start · reading the pseudocode. Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Page numbers follow the digital edition; section and figure numbers are the reliable reference. Interactive version: [toolkit.html](../toolkit.html). "(ours)" marks our examples, not the book's. Every example and trace was re-run by script.

**Line references.** "Fig 2.18 l.12" means line 12 of the book's figure. The pseudocode blocks here are our own versions, written to follow the book's figures, with their own line numbers; each caption maps them to the book.
---

## 0. Where the notation comes from (pp. 62–69)

- Ch 2 first keeps OPEN/CLOSED as **sets** (SS-1..SS-3, pp. 63–67: `open ← open ∪ MoveGen(n)`), then from Fig 2.17 on uses **lists** and always picks the **head** of OPEN (p. 68).
- The list operations are the classic **Lisp** functions (our note: the book doesn't say so). No Lisp needed.

| Book | Lisp | Meaning |
|---|---|---|
| Head(L) | car, first | first element |
| Tail(L), Rest(L) | cdr, rest | list without first element |
| Cons(x, L) | cons | x in front of L |
| Append(L1, L2) | append | L1's elements then L2's |
| List(a, b…), MakeList | list | a list of exactly these |
| Second(L) | second, cadr | second element |
| Null(L) | null | empty? |
| Reverse, Length | reverse, length | same |
| Mapcar(L) | (mapcar #'car L) | heads of a list of lists (book's meaning, p. 67) |

**No box defines the notation.** Mark: p. 62 (OPEN a "bag"); p. 67 (mapcar, cons); p. 68 Fig 2.17 caption (List, Head, Second, Tail, Cons) + switch to lists, removeSeen/makeNodes; p. 69 Fig 2.18 caption (RemoveSeen, MakePairs), OPEN as stack; p. 70 BFS queue; p. 79 depth = third element; p. 92 sort_h; pp. 264, 266 progression/regression.

## 0½. Which chapter uses what

| Ch | Collections | Operations |
|---|---|---|
| 2 | OPEN/CLOSED sets, then lists of pairs/triples | Head, Tail, Rest, Second, Cons, List/MakeList, Append, Reverse, Length, Null, Mapcar, MakePairs, RemoveSeen, OccursIn, ReconstructPath, FindLink, MoveGen, GoalTest; ∪ \ { } |
| 3 | OPEN sorted on h; arrays (Tabu) | sort_h/Sort_h, Head, append, tail, Eval, Change, MoveTo, M[i], F[i] |
| 4 | current node, population p[1..n], tour list | Head(Sort_h(MoveGen)), RandomChoose, RandomNeighbour, Random(0,1), Append(tour, List(neighbour)) |
| 5 | OPEN of triples or nodes with g, f, parent; CLOSED set | Empty, Pick cheapest, Remove lowest f, ∈ ∉, switch/case, parent(m), g(m), f(m), PropagateImprovement |
| 6a | AND/OR graph G with h, marks, SOLVED; set M | X → a \| b, trace marked path → U, SOLVED, best cost (Σ AND, min OR), mark, deepest of M, parents of d, Futility, looping members, marked subgraph |
| 6b | WM of WMEs with time tags; conflict set; Rete | (p name …), literalize, <x>, predicate tests, { }, -( ), << >>, make, modify, remove, write …, Rete tokens |
| 7 | states/goals as sets of facts; goal stack; OPEN of (goal, plan) | ∪ − ∩ ⊆ ∈ φ, Push, PushSet, Pop, Empty, Head, Tail, Cons, List, Progress, Regress, Satisfies, Consistent, CHOOSE, plan · x |
| 8 | game tree; OPEN of <J, s, h> (SSS*) | recursion, Terminal, e(j), Max, Min, ±LARGE, j_i, J·j, Insert, Cons |

---

## 1. How to read the pseudocode (#notation)

| You see | Means | Example |
|---|---|---|
| `x ← e` | assignment: compute e, store in x (scan sometimes prints – ) | `open ← Append(new, Tail(open))` |
| `x = y` | comparison → TRUE/FALSE | `if GoalTest(node) = TRUE` |
| `if c then A else B` | first true branch runs | MakePairs |
| `while c do body` | test **before** each pass; may run 0 times | `while not Null(open)` |
| `repeat body until c` | body first, then test; ≥ 1 time | DFID Fig 2.29; SSS* `until FALSE` |
| `for each x in L` / `m ∈ S` | once per element; set order unspecified → fix MoveGen order | Fig 2.15, Fig 5.14 |
| `for i ← 1 to b` / `j ← b to 1` | counting up / down | Minimax l.4; SSS* l.9 |
| `switch / case` | exactly one case | Fig 5.14 l.13–31 |
| `return v` | leave the procedure **immediately** | |
| indentation | the only block structure | Fig 2.18 l.9–12 under else |
| `/* */` | comment | |
| `Name(a, b)` | procedure; calls match arguments by position | RemoveSeen(children, open, closed) |
| `f(n), g(m), parent(m), V(j)` | value attached to a node | `g(m) ← g(n) + k(n, m)` |
| `M[i], p[1..n]` | arrays | Tabu, GA |
| TRUE/FALSE, YES/NO, AND/OR/not | truth values | |
| NIL | nothing / no parent | `((start, NIL))`, `b ← NIL` |
| `()`, `{}`, `φ` | empty list; empty set | |
| `∞`, `±LARGE` | larger than anything | Dijkstra, BestMove |
| English lines | "Pick some node" = any; CHOOSE = nondeterministic (backtracking) | |

**Our pseudocode for Depth First Search — follows Khemani Fig 2.18 (§2.3, p. 69):**
```
DepthFirstSearch(start)
 1 open ← ((start NIL))                   ▷ one pair: the start, with no parent
 2 closed ← ()                            ▷ nothing expanded yet
 3 while not Null(open)                   ▷ stop when OPEN runs dry
 4    nodePair ← Head(open);  node ← Head(nodePair)   ▷ look at the front pair (it stays on OPEN for now)
 5    if GoalTest(node)                   ▷ goal tested when a node is PICKED
 6       then return ReconstructPath(nodePair, closed)
 7    closed ← Cons(nodePair, closed)     ▷ remember the pair, at the front of CLOSED
 8    children ← MoveGen(node)            ▷ every neighbour of node
 9    new ← MakePairs(RemoveSeen(children, open, closed), node)   ▷ unseen children, as (child, node)
10    open ← Append(new, Tail(open))      ▷ drop the front pair; new pairs go in FRONT
11 return FAILURE                         ▷ no goal reachable
```
Line map, ours → book: 4 → 4–5, 5 → 6, 6 → 7, 7 → 8, 8 → 9, 9 → 10–11, 10 → 12, 11 → 13 (the book hangs its lines 8–12 under an else; we put them after the return). Beginner misses: nothing says "remove from OPEN" — Tail(open) on line 10 does it; line 9 still sees the old OPEN and the new CLOSED; lines 7–10 run only for a non-goal.

**Traps:** ← is not =; return ends the procedure (only the current call in recursion); while tests at the top; Fig 4.7 l.13 indentation ambiguity (cooling).

**Check yourself.** Q1 `x ← 3; y ← x; x ← x+1`? Q2 Which lines of the DFS above run when the picked node is a goal? Q3 while vs repeat with empty OPEN?
*Answers:* 1) x = 4, y = 3. 2) 3, 4, 5, 6 (book 3–7) — goal pair never enters CLOSED, so ReconstructPath gets it separately. 3) while: 0 passes; repeat: runs once (Head of empty!).

---

## 2. Hand-tracing on paper (#trace-howto)

1. **Conventions at the top:** MoveGen order (alphabetical/left-to-right), tie rule, goal test on pick.
2. **Columns:** step | picked = Head(open) | goal? | MoveGen | after RemoveSeen | new | OPEN after | CLOSED after (+ g, h, f in Chs 3, 5).
3. Row 0 = lines 1–2.
4. One row per loop pass, left to right in execution order; copy OPEN/CLOSED in full.
5. Stop when the picked node is a goal; ReconstructPath as its own small table.
6. Checks: each node at most once in OPEN ∪ CLOSED; OPEN −1 + |new|; CLOSED +1.

**Tiny graph (Fig 2.10, p. 64), undirected:** S–A, S–B, S–C, A–B, A–E, B–D, D–E, D–G, D–C, C–G, E–G. MoveGen alphabetical: S(A B C), A(B E S), B(A D S), C(D G S), D(B C E G), E(A D G), G(C D E).

**DFS trace (OPEN/CLOSED = Fig 2.19, p. 70):**

| step | picked | goal? | MoveGen | RemoveSeen | new | OPEN after | CLOSED after |
|---|---|---|---|---|---|---|---|
| 0 | | | | | | ((S,NIL)) | () |
| 1 | (S,NIL) | no | (A B C) | (A B C) | ((A,S)(B,S)(C,S)) | ((A,S)(B,S)(C,S)) | ((S,NIL)) |
| 2 | (A,S) | no | (B E S) | (E) | ((E,A)) | ((E,A)(B,S)(C,S)) | ((A,S)(S,NIL)) |
| 3 | (E,A) | no | (A D G) | (D G) | ((D,E)(G,E)) | ((D,E)(G,E)(B,S)(C,S)) | ((E,A)(A,S)(S,NIL)) |
| 4 | (D,E) | no | (B C E G) | () | () | ((G,E)(B,S)(C,S)) | ((D,E)(E,A)(A,S)(S,NIL)) |
| 5 | (G,E) | **yes** | ReconstructPath → **(S A E G)** | | | | |

Adapting: Best First/B&B/A* add g, h, f + re-sort; hill climbing: node | neighbours with h | best | better?; Minimax/AlphaBeta: call-stack method (§9) + α, β; SSS*: whole sorted OPEN of <J, s, h> per iteration (pp. 336–338); GSP: stack | state | plan, one row per push/pop (pp. 273–274).

**Check.** Q1 Why isn't B added as A's child in step 2? Q2 Which nodes were expanded?
*Answers:* 1) (B,S) is on OPEN, OccursIn(B, open) = TRUE. 2) S, A, E, D (G picked but not expanded).

---

## 3. Lists from scratch (#lists)

- List = ordered elements in round brackets; order matters; repeats allowed. Atom = non-list element (S, 3, NIL). List of lists: `((A S) (B S) (C S))`.
- Head = first element; Tail = list of the rest (always a list).
- Empty list `()`: length 0, no head/tail. NIL = "nothing" (in Lisp NIL and () are the same). Test with Null.

**Box-and-pointer:** each cell = [element | pointer to rest]; last pointer = slash.
```
L ─→ [S|•]─→[A|•]─→[B|/]          (G) = [G|/]        () = no cells

open ─→ [•|•]─────────→ [•|/]
         ↓               ↓
        [S|•]→[NIL|/]   [A|•]→[S|/]        Head(open) = (S NIL); Head(Head(open)) = S
```
Cost: Head/Tail/Null/Cons instant (Cons shares L); Append copies all of L1 (DFS copies only new; BFS copies all of OPEN — our note); Length/Reverse/OccursIn walk the chain.

| Written | Meaning | Where |
|---|---|---|
| (S A B) | 3 atoms | throughout |
| (ABC), (SAB) | spaces squeezed | Figs 2.11, 2.16 |
| ((S, Nil)) ((A, S)(B, S)) | list of pairs, commas optional | Fig 2.19; Fig 2.18 l.1 no comma |
| ((start, NIL, 0)) | one triple (node, parent, depth) | Fig 2.27 |
| ((AS) (BS) (CS)) | SS-3 OPEN: backwards paths | Fig 2.16 |
| <J, s, h> | SSS* triple | Fig 8.33 |
| (pickup(B), stack(B, C)) | a plan | p. 273 |
| {start}, {} | sets, not lists | Figs 2.9–2.15, 5.2, 5.14 |

Python uses `[ ]`; the book uses `[ ]` only for arrays.

**Confusions:** (G) ≠ G; (()) is not empty; Length counts top level only.

**Check.** Q1 Cells in ((A S)(B S)(C S))? Q2 Head and Tail of ((A S)(B S))?
*Answers:* 1) 3 top-row, 9 total. 2) (A S); ((B S)).

---

## 4. The operations

### Head(L) (#op-head) — first element; L non-empty. Lisp car/first.
Head((S A B)) = S · Head((G)) = G · Head(((S NIL)(A S))) = (S NIL) · Head(Head(((A S)(B S)))) = A · Head(()) undefined.
Used: Fig 2.15 l.5; 2.17; 2.18 l.4–5 + helpers; 2.20; 2.27/2.29 Head(Rest(Rest(…))); Fig 3.7 l.2,5 & 4.1 Head(Sort_h(MoveGen)); Fig 5.2 l.7,9,12 Head(n); Fig 7.7 l.5, 7.8 l.4, 7.12 l.3.
Mistake: Head returns an element, not (S); on a list of pairs you need Head twice (line 4 of our DFS; book lines 4–5).

### Tail(L) (#op-tail) — list without first element. Lisp cdr/rest.
Tail((S A B)) = (A B) · Tail((A B)) = (B) · Tail((G)) = () · Tail(((A S)(B S)(C S))) = ((B S)(C S)) · Tail(()) undefined.
Used: DFS/BFS l.12; FindLink l.3; RemoveSeen, OccursIn, MakePairs; p. 92 Best First; Fig 7.7 l.6, 7.8 l.7, 7.12 l.4.
Mistake: Tail((A B)) = (B) not B; Tail(open) is how the picked node leaves OPEN.

### Rest(L) (#op-rest) = Tail(L). Used only in Head(Rest(Rest(nodePair))) (Fig 2.27 l.9,12; Fig 2.29 l.14,18).
Rest((D E 3)) = (E 3) · Rest(Rest((D E 3))) = (3) · Head(Rest(Rest((D E 3)))) = 3. Mistake: Rest(Rest(x)) is a list.

### First(L) (#op-first) = Head(L). Not printed in pseudocode; p. 270: Goal(node), Plan(node) return the first and second member of (goal, plan).

### Second(L) (#op-second) = Head(Tail(L)) — the parent in a pair. Fig 2.17 l.2, 6.
Second((E A)) = A · Second((S NIL)) = NIL (stops ReconstructPath) · Second((D E 3)) = E · Second((G)) undefined. Mistake: Second ≠ Tail.

### Third(L) (#op-third) = Head(Rest(Rest(L))) — depth (Fig 2.27 l.9: `if Head(Rest(Rest(nodePair))) < depthBound`), h in Best First (p. 92), cost in B&B (Fig 5.2).
Third((D E 3)) = 3 · Third((start NIL 0)) = 0 · Third((A S)) undefined.

### Cons(x, L) (#op-cons) — x in front (p. 67). Head(Cons(x,L)) = x, Tail(Cons(x,L)) = L. One new cell, L shared.
Cons(C, (A B)) = (C A B) · Cons(G, ()) = (G) · Cons((A B), (C)) = ((A B) C) · Cons((E,A), ((A,S)(S,NIL))) = ((E,A)(A,S)(S,NIL)).
Used: Fig 2.15 l.13; 2.17 l.4; 2.18/2.20 l.8, RemoveSeen l.6, MakePairs l.3; 2.27, 2.29 l.13; Fig 7.8 l.12 (plan grows backwards), l.17 (Depth First); Fig 8.33 l.11, 13, 20, 21, 23.
Mistake: Cons doesn't join lists (use Append); element first, list second.

### List / MakeList (#op-list) — List(G) = (G) · MakeList(E, A) = (E A) · MakeList(D, E, 3) = (D E 3).
Used: Fig 2.17 l.1; MakePairs; Fig 4.12 l.2, 5; Fig 5.14 l.1; Fig 7.8 l.16.

### Append(L1, L2) (#op-append) — both lists.
Append((A B),(C D)) = (A B C D) · Append((C D),(A B)) = (C D A B) · Append((),(C)) = (C) · Append((A B),((C D))) = (A B (C D)) · Append(((D,E)(G,E)),((B,S)(C,S))) = ((D,E)(G,E)(B,S)(C,S)).
Used: DFS l.12 `Append(new, Tail(open))` vs BFS l.12 `Append(Tail(open), new)`; Figs 2.27, 2.29; p. 92 and p. 98; Fig 4.12 l.5 `Append(tour, List(neighbour))`.
Mistake: Append(tour, neighbour) — needs List(neighbour); order matters.

### Reverse(L) (#op-reverse) — top level only. SS-3 returns Reverse(n) (Fig 2.15 l.7) because paths are stored backwards.
Reverse((G D B S)) = (S B D G) (Fig 2.16 SBDG) · Reverse((A)) = (A) · Reverse(()) = () · Reverse(((A B) C)) = (C (A B)).

### Length(L) (#op-length) — top-level count. Fig 2.29 l.20 `count ← count + Length(new)`.
Length((S A B)) = 3 · Length(((S NIL))) = 1 · Length(()) = 0.

### Null / Empty (#op-null)
Null(()) = TRUE · Null((S)) = FALSE · Null((())) = FALSE · Null(Tail((G))) = TRUE.
Used: `while not Null(open)` (Ch 2); base case of RemoveSeen/OccursIn/MakePairs; `Empty(open)` Fig 5.2 l.4; "open is not EMPTY" Fig 5.14; Empty(plan/open/stack/flaws/resolvers) Ch 7. Empty OPEN = failure.

### Mapcar(L) (#op-mapcar) — heads of a list of lists (p. 67). Fig 2.15 l.10 `successors ← {successors \ Mapcar(open)}`.
Mapcar(((A S)(B S)(C S))) = (A B C) · Mapcar(((B S)(C S)(E A S))) = (B C E) · Mapcar(()) = ().
Real Lisp mapcar takes a function: (mapcar #'car L). Python [x[0] for x in L].

### Sort_h (#op-sort) — order by h, best first (smallest for distance; largest when maximising, Fig 4.1).
Sort_h((A B C)) = (C B A) with h A7 B5 C3 (ours).
Best First p. 92: `OPEN ← sort_h(append(NEW, tail(OPEN)))`; p. 98: `append(sort_h(NEW), tail(OPEN))` then `sort_h(NEW)` → Hill Climbing `Head(Sort_h(MoveGen(node)))` (Fig 3.7). Also the cheapest pick (Fig 5.2), lowest-cost white node (5.9), lowest-f removal (5.14), Insert (8.33).
Mistake: mixing the three variants; ties: use stable order unless the question says otherwise.

### Push / PushSet (#op-push) — `stack ← Cons(x, stack)`. Fig 7.9 l.4, 16, 21, 22. PushSet: (a) push the conjunction, (b) push the individual predicates in some order (p. 272).
Push(a, (b c)) → (a b c). PushSet({on(A,B), on(B,C)}) as on p. 273 → top on(B,C), then on(A,B), then the conjunction.
Last pushed = first handled (armempty pushed first so tackled last, p. 275).
Mistake: pushing children one at a time reverses them (DFS appends the block; SSS* loops j ← b to 1).

### Pop (#op-pop) — `x ← Head(stack); stack ← Tail(stack)`. Fig 7.9 l.6.
Pop((a b c)) → a, (b c) · Pop((a)) → a, () · Pop(()) undefined.

### MakePairs (#op-makepairs) — our pseudocode, follows Khemani Fig 2.18 (§2.3, p. 69; text p. 68 says makeNodes)
```
MakePairs(list, parent)
1 if Null(list)
2    then return ()                                 ▷ no children, no pairs
3 first ← MakeList(Head(list), parent)             ▷ pair up the first child
4 return Cons(first, MakePairs(Tail(list), parent)) ▷ …in front of the rest, paired the same way
```
MakePairs((D G), E) = ((D E)(G E)) · MakePairs((A B C), S) = ((A S)(B S)(C S)) · MakePairs((), D) = () · MakePairs((D G), E, 2) = ((D E 3)(G E 3)) (Fig 2.27: depth+1).
Unrolled: MakePairs((D G),E) = Cons((D E), MakePairs((G),E)) = Cons((D E), Cons((G E), ())) .
Fig 2.27 line 3 brackets unbalanced; read Cons(MakeList(Head(list), parent, depth+1), MakePairs(Tail(list), parent, depth)).

### RemoveSeen (#op-removeseen) — our pseudocode, follows Khemani Fig 2.18 (§2.3, p. 69)
```
RemoveSeen(nodeList, openList, closedList)
1 if Null(nodeList)
2    then return ()
3 n ← Head(nodeList)
4 rest ← RemoveSeen(Tail(nodeList), openList, closedList)   ▷ filter the remaining nodes first
5 if OccursIn(n, openList) or OccursIn(n, closedList)
6    then return rest                    ▷ n was seen before: drop it
7    else return Cons(n, rest)           ▷ n is new: keep it, in its place
```
Same result as the book's version (book lines 4–6 = our 5–7). DFS step 2: (B E S), open ((A S)(B S)(C S)), closed ((A S)(S NIL)): B on OPEN drop (line 6); E keep (line 7); S closed drop → (E).
Mistake: checking CLOSED only (SS-2 style).

### OccursIn (#op-occursin) — our pseudocode, follows Khemani Fig 2.18 (§2.3, p. 69; the book's l.3 prints n for node)
```
OccursIn(node, listOfPairs)
1 if Null(listOfPairs)
2    then return FALSE                        ▷ ran out of pairs: not there
3 if node = Head(Head(listOfPairs))           ▷ compare with the node of the first pair
4    then return TRUE
5 return OccursIn(node, Tail(listOfPairs))    ▷ otherwise keep looking in the rest
```
OccursIn(B, ((A S)(B S)(C S))) = TRUE · OccursIn(S, ((A S)(S NIL))) = TRUE · OccursIn(S, ((A S)(B S)(C S))) = **FALSE** (only a parent) · OccursIn(X, ()) = FALSE.

### ReconstructPath (#op-reconstructpath) — our pseudocode, follows Khemani Fig 2.17 (§2.2, p. 68)
```
ReconstructPath(nodePair, closed)
1 path ← List(Head(nodePair))              ▷ the path starts as (goal)
2 parent ← Second(nodePair)
3 while parent ≠ NIL                       ▷ only the start has parent NIL
4    path ← Cons(parent, path)            ▷ prepend: the path stays in forward order
5    parent ← Second(FindLink(parent, closed))   ▷ step back to that node's own parent
6 return path
```
Our line 5 does in one step what book lines 5–6 do in two. DFS: (G) /E → (E G) /A → (A E G) /S → (S A E G) /NIL. Ch 5 uses one-argument ReconstructPath(n) following parent(·) (p. 184, left as exercise).

### FindLink (#op-findlink) — our pseudocode, follows Khemani Fig 2.17 (§2.2, p. 68)
```
FindLink(child, closed)
1 pair ← Head(closed)
2 if Head(pair) = child                    ▷ found the child's own pair
3    then return pair
4    else return FindLink(child, Tail(closed))   ▷ no Null test: the pair is assumed to be there
```
FindLink(E, ((D E)(E A)(A S)(S NIL))) = (E A) (2 calls); FindLink(S, …) = (S NIL) (4 calls). Returns the pair, not the parent. No Null test: parent always on CLOSED.

### MoveGen (#op-movegen) — all neighbours (including seen ones; filtering is RemoveSeen's job). Box 2.1 p. 61 (MLGC).
Ch 2 order decides traces; Ch 3 VND `MoveGen(i)` = i-th neighbourhood function (Fig 3.16), Tabu `Change(c,i)`; Ch 4 RandomChoose(MoveGen), RandomNeighbour; Ch 5 + k(n,m); Ch 7 applicable (FSSP) / relevant (BSSP l.10) actions; Ch 8 "Generate j_i the i-th successor", J·j.

### GoalTest (#op-goaltest) — applied on PICK in every search (Figs 2.9–2.29; 5.2 l.7 `GoalTest(Head(n))`; 5.14 l.9). Hill climbing: none (stops when no better neighbour). Ch 7: Satisfies(state, goal) = goal ⊆ state. Ch 8: Terminal(j) = stop recursing, not a goal test.
B&B: G on OPEN at 11 via S–B–D, but S–A–E–G (10) is picked first.

### Everything else (#op-other)
**Ch 2:** `open ← {start}`, `open ∪ MoveGen(n)`, `open \ {n}` (SS-1); "Pick some node"; `MoveGen(n) \ closed` (SS-2); `Add Cons(s,n) to open` (SS-3); FAILURE / "No solution found"; depthBound, count, previousCount, newNodes.
**Ch 3:** h(n); Eval(n); arrays M[i], F[i], tabu[i], neighbour[i], value[i] (Fig 3.20); Change(c,i); MoveTo(index) (Fig 3.21); Penalty(F[i]); "is better than"; `;` separates statements.
**Ch 4:** random candidate solution; RandomChoose (Fig 4.3); RandomNeighbour, Random(0,1), ΔE, e^(−ΔE/T), CoolingFunction (Fig 4.7); p[1..n] etc. (Fig 4.9); NearestAllowedNeighbour (Fig 4.12); τ_ij(t) (Fig 4.25).
**Ch 5:** (start, NIL, Cost(start)); cheapest pick; K(m,n)/k(n,m); add (m, Head(n), cost) to open; Colour white/black, cost ← ∞ (Fig 5.9); g, h, f, parent; lowest-f removal; ∈ ∉; switch/case; PropagateImprovement; IDA* cutoff.
**Ch 7:** P, A, D, effects⁺/⁻, preconditions(a); Progress; Regress; Satisfies; Consistent; ValidPlan; Goal(n), Plan(n); emptyStack, Push, PushSet, Pop; (plan · x) extends at the end; CHOOSE; PlanProgress; OpenGoals ∪ Threats, Resolve, Refine; ≺.
**Ch 8:** Terminal(j); e(j); V(j), CV(j); j_i; Max, Min; ±LARGE; α, β; <J, s, h>, LIVE/SOLVED; J·j, J*1, J0*j+1; Insert (after the last triple with a higher value); removing J0's successors from open.

---

## 4+. Other operations explained (#op-other-ch3 … #op-other-ch8)

### Ch 3 and §4.1–4.2 (#op-other-ch3)
- **h(n), Eval(n)** (#op-other-eval): h = estimated distance to goal (smaller better, Fig 3.7); Eval = objective value (Figs 3.20, 4.7), e.g. SAT clauses satisfied (larger better). Ours: (a∨b)∧(¬a∨c)∧(¬b∨¬c): Eval(111) = 2, Eval(101) = 3. Fig 4.1 maximises h — check direction.
- **HillClimbing(node, moveGen)** (#op-other-hcparam): VND (Fig 3.16) passes the neighbourhood *function*. flip1(000) = (100 010 001); flip2(000) = (110 101 011). `moveGen ← MoveGen(i)` = i-th function.
- **M[i], F[i], tabu[i], neighbour[i], value[i]** (#op-other-tabuarrays): one slot per component. M = tabu countdown, F = change count, neighbour[i] = Change(c, i), value[i] = its Eval, tabu[i] = YES unless M[i] = 0. n = 4, tt = 2, after changing bit 1: M = [2 0 0 0], F = [1 0 0 0].
- **Change(c, i)** (#op-other-change): flip component i. Change(0000,1) = 1000; Change(0110,3) = 0100.
- **MoveTo(index)** (#op-other-moveto), our pseudocode, follows Khemani Fig 3.21 (§3.8, p. 115):
```
MoveTo(index)
1 c ← neighbour[index]                    ▷ make the chosen move
2 F[index] ← F[index] + 1                 ▷ one more change of this component
3 M[index] ← tt + 1                       ▷ tabu tenure; +1 because line 4 subtracts 1
4 for i ← 1 to n: if M[i] > 0 then M[i] ← M[i] − 1   ▷ every tabu counter ticks down
5 if value[index] is better than Eval(best)
6    then best ← c                        ▷ remember the best candidate ever seen
```
  tt = 2 from M = [0 0 0 0]: MoveTo(1) → M [2 0 0 0], F [1 0 0 0]; MoveTo(3) → M [1 0 2 0], F [1 0 1 0]; MoveTo(2) → M [0 2 1 0], F [1 1 1 0]. The decrement (line 4) hits the moved component too (hence tt + 1 on line 3). We update the memories before the best candidate; the book does it the other way round (independent steps). The book's Value(index) is the array entry value[index].
- **Penalty(F[i])** (#op-other-penalty): grows with F[i]; formula left open; only on the diversification branch (Fig 3.20 l.31–43): value[i] − Penalty(F[i]). Ours: Penalty(f) = f: 5 with F = 2 → 3.
- **"is better than"** (#op-other-better): > when maximising, < when minimising.
- **random candidate solution, RandomChoose, RandomNeighbour, Random(0,1)** (#op-other-random): random start point (01101); RandomChoose((A B C)) each 1/3 (Fig 4.3); RandomNeighbour(01010) → e.g. 01110 (Fig 4.7); Random(0,1) uniform; `if Random(0,1) < P` = with probability P (P 0.62: draw 0.41 accept, 0.80 reject). A hand-trace question gives you the random numbers.
- **CoolingFunction(T, time)** (#op-other-cooling): next lower T, no formula in the book (ours: 0.9T → 90, 81, 72.9). Acceptance P = 1/(1+e^(−ΔE/T)): ΔE −10, T 100 → 0.475; T 10 → 0.269; ΔE 0 → 0.5 (not R&N's e^(ΔE/T)).

### Ch 4 §4.3–4.8 (#op-other-ch4)
- **Roulette selection** (#op-other-roulette), Fig 4.9 l.4–5: fitness 7, 6, 5, 4 → total 22, running totals 7, 13, 18, 22; r = 15.4 → member 3; r = 3.0 → 1; r = 21.9 → 4. n spins, with replacement.
- **Partition and mate** (#op-other-mate), l.6–7: random pairs, e.g. (s3, s1), (s4, s2); each pair → 2 children. 11|000 × 00|111 → 11111, 00000.
- **NearestAllowedNeighbour(c)** (#op-other-nearest), Fig 4.12: nearest unvisited city. Ours: from A, B 5 (visited), C 7, D 3 → D. Closing edge implicit.
- **Ordinal: index in R, delete from R** (#op-other-ordinal), pp. 141–142: R = (A B C), tour C A B → (3 1 1). Book: R = (A…I), C D F E B G I H A → (3 3 4 3 2 2 3 2 1). Decode (2 2 1 1), R = (A B C D) → B C A D.
- **Initialize τij(0) = Δ** (#op-other-tauinit), Fig 4.25 l.1: same small pheromone on every edge; 4 cities → 6 edges at 0.1 (ours).

### Ch 5 (#op-other-ch5)
- **Add … to open / closed** (#op-other-add): B&B adds without duplicate check (B on OPEN at 4 and at 5 via A); A* `Add n to closed`.
- **Colour white/black, cost ← ∞** (#op-other-colour), Fig 5.9: white = not final, black = final. Fig 5.3: after S black: A 3, B 4, C 8, D/E/G ∞; black order S0 A3 B4 D7 C8 E9 G10.
- **parent(m) ← n** (#op-other-parent): D black → cost(G) 11, parent D; E black → 10, parent E.
- **Refining the cheapest candidate** (#op-other-refine), Fig 5.7: split a set of solutions by fixing one more decision ({all tours} → with CB / without CB); refine the least lower bound; correct only if the estimates are lower bounds.

### Ch 6 AO* (#op-other-ch6a) — our pseudocode, follows Khemani Fig 6.9 (§6.3, p. 224); traces on the Week 9 page ([week-09-goal-trees.html](../week-09-goal-trees.html))
```
AOStar(start)                                      ▷ no OPEN/CLOSED: G is the explicit graph
 1 G ← a graph holding only start;  compute h(start)
 2 while start is not SOLVED and h(start) ≤ Futility   ▷ Futility = the dearest acceptable cost
 3    ▷ forward phase: grow the current best partial solution
 4    U ← the unexpanded nodes reached by following marked options down from start
 5    n ← any node of U
 6    children ← the successors of n, minus any that would close a loop (ancestors of n)
 7    if children is empty
 8       then h(n) ← Futility                 ▷ a dead end
 9       else for each s ∈ children
10               add s to G
11               if s is primitive then label s SOLVED
12               compute h(s)                    ▷ can be 0 for a primitive node
13    ▷ backward phase: revise values and marks upwards
14    M ← {n}                                   ▷ nodes whose value may be out of date
15    while M is not empty
16       d ← a deepest node of M;  remove d from M
17       h(d) ← the least, over d's options, of Σ (arc cost + h(child))
18       mark the option that gives that least value
19       if every child in the marked option is SOLVED then label d SOLVED
20       if h(d) or d's SOLVED label changed
21          then M ← M ∪ parents(d)
22 if start is SOLVED
23    then return the marked subgraph rooted at start
24    else return FAILURE
```
Line map, ours → book: 1 → 3–4, 2 → 5, 4 → 8, 5 → 9, 6 → 10, 13–14, 7–8 → 11–12, 9–12 → 15–19, 14 → 22, 15 → 23, 16 → 24, 17 → 25, 18 → 26, 19 → 27–28, 20–21 → 29–30, 22–24 → 31–33.
- **X → a | b** (#op-other-production): | = alternatives (OR); side by side = all needed (AND). Dinner → PizzaHut | SaravanaBhavan; Trip → Ticket Packing (ours).
- **U, tips of the marked path** (#op-other-traceu, line 4): follow only marked options from start; collect the unexpanded, unsolved tips; a set. Ours: S marked (C, D) AND, C unexpanded, D marked → E unexpanded → U = {C, E}.
- **SOLVED** (#op-other-solved, lines 11, 19): primitive → SOLVED; d SOLVED when every child of its marked option is SOLVED.
- **Best cost + mark** (#op-other-bestcost, lines 17–18): per option Σ(arc + h(child)), then min. Ours: (A): 1 + 12 = 13; (B, C): 1+4+1+5 = 11 → h(d) = 11, mark (B, C). The new value replaces the old one even if lower.
- **d has changed → add parents** (#op-other-changed, lines 20–21): value or label differs → M ← M ∪ parents(d) (a graph node can have several parents). Unchanged → propagation stops there.
- **Deepest node of M** (#op-other-deepest, line 16): priority on depth, largest first. M = {S(0), C(1)} → C.
- **Futility** (#op-other-futility, lines 2, 8): maximum acceptable cost; a dead end gets h ← Futility; the loop ends (FAILURE) when h(start) > Futility.
- **Looping members** (#op-other-looping, line 6): remove a child that is an *ancestor* of n. NOT RemoveSeen: a child already elsewhere in G is kept (shared subproblem).
- **Marked subgraph** (#op-other-markedsubgraph, line 23): follow marks from start → solution graph (AND/OR ReconstructPath). S→(C,D), C→(G,H), D→(E) → {S, C, D, G, H, E}.

### Ch 6 OPS5 / Rete (#op-other-ch6b)
- **(p name LHS → RHS)** (#op-other-p): production; patterns, then actions. Adapted from the book's card-game rule (§6.6.2, p. 235): same patterns and action, our layout and comments.
```
; south's highest unplayed card in each suit
(p top-card
   ; a candidate: an unplayed card of south's, suit <s>, rank <r>
   (card-rank ^player south ^suit <s> ^card <c> ^rank <r> ^played no)
   ; ...and no unplayed card of south's in that suit with a smaller rank number
  -(card-rank ^player south ^suit <s> ^rank < <r> ^played no)
→
   (make (highest-card ^player south ^suit <s> ^card <c> ^rank <r>)))
```
- **literalize** (#op-other-literalize): declares class + attributes; (literalize block name colour) → (block ^name b1 ^colour red) (ours).
- **Time tags** (#op-other-timetag): increasing integer per WME; bigger = more recent (recency); modify gives a new tag.
- **<x>** (#op-other-ops5var): any value, the same value everywhere in one firing. (base ^block <x>)(top ^block <x>) won't match b1 with b2. Not SSS*'s <J, s, h>.
- **Predicate tests** (#op-other-ops5pred): ^area > 1 (2 matches, 1 fails); <> = not equal; ^rank < <r> with <r> = 3 matches rank 1.
- **{ } conjunction, {<pc> (…)} named pattern** (#op-other-ops5conj): ^rank {<n> > 0 < 5}: rank 3 matches (<n> = 3), 7 fails; then (remove <pc>).
- **-( ) negation, << a b >> disjunction** (#op-other-ops5neg): -(bid) true while there is no bid WME; ^player << north south >>.
- **make / modify n / remove n** (#op-other-make): create; change the WME matched by pattern n (new tag); delete.
- **write, crlf, tabto, accept, openfile, closefile, bind, compute** (#op-other-ops5io): print; newline; go to column; read input; files; set a variable; arithmetic. (bind <diff> (compute <n> - <ir>)) with 5, 2 → 3.
- **Rete tokens <+WME>, <–WME>** (#op-other-rete): each WM change flows through the network; + may complete matches, – withdraws them; modify = – old then + new.

### Ch 7 (#op-other-ch7)
- **Consistent(g)** (#op-other-consistent): filter for regressed goals; must never reject a consistent g; always-TRUE is correct but useless. {holding(A), holding(B)} → FALSE.
- **ValidPlan** (#op-other-validplan), our pseudocode, follows Khemani Fig 7.7 (§7.3, p. 270):
```
ValidPlan(plan, state, goal)
1 if Empty(plan)
2    then return Satisfies(state, goal)          ▷ no actions left: is goal ⊆ state?
3 next ← Progress(Head(plan), state)             ▷ apply the first action
4 return ValidPlan(Tail(plan), next, goal)       ▷ check the rest of the plan from there
```
  All on table, (pickup(B), stack(B,C)), goal {on(B,C)} → TRUE; (stack(B,C)) → FALSE (inapplicable); () → FALSE.
- **CHOOSE** (#op-other-choose): nondeterministic; implemented by trying options and backtracking. holding(B): pickup(B) or unstack(B, ?y).
- **OpenGoals, Threats, Resolve, Refine** (#op-other-flaws): open goal = unsupported precondition; threat = an action that may delete a causal link's fact between producer and consumer. Resolvers: link an existing action / add a new one; promotion / demotion / separation. Refine applies one; PSP recurses.
- **MATCH(S, G)** (#op-other-match): MEA's differences; simplest reading G − S: {on(A,B), on(B,C)} − {on(B,C), ontable(A)} = {on(A,B)} (ours).

### Ch 8 (#op-other-ch8)
- **J·j, J*1, J0*j+1** (#op-other-childnotation): j-th child; first child; next sibling of J0·j. root·2·1 = first child of the root's second child.
- **Terminal(j), e(j)** (#op-other-terminal): game end or horizon; static evaluation from MAX's view. Ours (tic-tac-toe, open lines X − O): X centre → 8 − 4 = 4; X centre, O corner → 5 − 4 = 1.
- **Purging J0's subtree from OPEN** (#op-other-removesucc, Fig 8.33 l.25): all descendants of J0 (not just children), done when a SOLVED MIN child of MAX node J0 heads OPEN. Book step 6: J0 = D removes <C1, SOLVED, 5>.

---

## 5. Node pairs, triples, ReconstructPath (#pairs)

Store (node, parent) instead of whole paths (p. 68); start's parent NIL; CLOSED keeps pairs so the path can be rebuilt; the goal pair is passed separately (our DFS returns at line 6, before line 7 could add it to CLOSED).

| Shape | Read with | Used in |
|---|---|---|
| (node, parent) | Head, Second | DFS, BFS |
| (node, parent, depth) | Head(Rest(Rest)) | DBDFS, DFID |
| (node, parent, h) | sorted on 3rd | Best First p. 92 |
| (node, parent, cost) | Head(n), Cost(n) | B&B Fig 5.2 |
| node with parent(n), g, f | attributes | Dijkstra, A* |
| (goal, plan) | Goal(n), Plan(n) | BSSP |
| <J, s, h> | | SSS* |

**Book DFS:** goal (G, E), CLOSED ((D,E)(E,A)(A,S)(S,NIL)) → (S A E G); D expanded but not on the path.

**BFS (ours):** goal (G, C), CLOSED ((D,B)(E,A)(C,S)(B,S)(A,S)(S,NIL)).

| pass | line 4: path | line 5: FindLink | compared | line 5: parent |
|---|---|---|---|---|
| init | (G) | — | — | C |
| 1 | (C G) | (C,S) | (D,B) (E,A) (C,S) | S |
| 2 | (S C G) | (S,NIL) | all 6 | NIL stop |

Result (S C G), 2 moves (BFS: fewest moves, p. 78). BFS tree: A,B,C→S; E→A; D→B; G→C.

**Traps:** path ≠ CLOSED order; parent = first generator (D's parent is B in BFS); DBDFS expands only if depth < bound.

**Check.** Q1 CLOSED ((C,B)(B,A)(A,S)(S,NIL)), goal (G,C): path and FindLink calls? Q2 Why can't SS-2 rebuild the path?
*Answers:* 1) (S A B C G); 1+2+3+4 = 10 calls (ours). 2) bare names carry no parent; SS-2 returns only the goal.

---

## 6. Stack vs queue: DFS vs BFS (#stack-queue)

Stack = LIFO (plates); queue = FIFO (ticket line). Both algorithms take Head(open); only where new pairs go differs (p. 70):
```
DFS  10 open ← Append(new, Tail(open))    new pairs in front: stack
BFS  10 open ← Append(Tail(open), new)    new pairs at the back: queue
```
| step | DFS picks | DFS OPEN after | BFS picks | BFS OPEN after |
|---|---|---|---|---|
| 0 | | (S,NIL) | | (S,NIL) |
| 1 | S | (A,S)(B,S)(C,S) | S | (A,S)(B,S)(C,S) |
| 2 | A | (E,A)(B,S)(C,S) | A | (B,S)(C,S)(E,A) |
| 3 | E | (D,E)(G,E)(B,S)(C,S) | B | (C,S)(E,A)(D,B) |
| 4 | D | (G,E)(B,S)(C,S) | C | (E,A)(D,B)(G,C) |
| 5 | G goal → SAEG | | E | (D,B)(G,C) |
| 6 | | | D | (G,C) |
| 7 | | | G goal → SCG | |

Line 10 of our DFS is the only line that changes (book: Figs 2.18 and 2.20 differ only in line 12). DFS = book Fig 2.19; BFS = ours (script). Other stacks: DBDFS/DFID; BSSP `open ← Cons(gp, open) /* Depth First */`; GSP's goal stack; recursion's call stack.

**Traps:** DFS children go in front as a block in MoveGen order (pushing one at a time reverses them); BFS goal enters OPEN at step 4 but is tested at step 7; "OPEN after step k" = after the Append line (our line 10, book line 12).

**Check.** Q1 BFS OPEN after C expanded; why isn't D added? Q2 With line 10 as Append(Reverse(new), Tail(open)), which child of S first?
*Answers:* 1) ((E,A)(D,B)(G,C)); D already on OPEN. 2) C.

---

## 7. Sorted OPEN: priority queue (#priority-queue)

| Algorithm | Key | Best | As written |
|---|---|---|---|
| Best First (p. 92) | h | smallest | OPEN ← sort_h(append(NEW, tail(OPEN))) |
| Hill Climbing (Fig 3.7) | h of children | smallest | Head(Sort_h(MoveGen(node))) |
| B&B (Fig 5.2) | g (Cost) | smallest | cheapest entry of open |
| Dijkstra (Fig 5.9) | cost | smallest white | lowest-cost white node |
| A* (Fig 5.14) | f = g + h | smallest | lowest-f node of open |
| Beam | h or f, keep w | smallest | prose |
| SSS* (Fig 8.33) | h (upper bound) | **largest** | Insert(<J, SOLVED, Min(h, e(J))>, open) |

**Insert:** place after all better entries; SSS* caption: after the last triple with a higher value. Example (ours): Insert(<X,7>, (<D1,11><A1,10><C1,5>)) = (<D1,11><A1,10><X,7><C1,5>).

**Ties:** earlier-inserted first (stable, default), alphabetical, or goal first. SSS* caption rule vs book's own p. 337 trace (<B1,7> before newer <D_21,7>) disagree — state your rule.

**Best First (ours; h S9 A7 B5 C3 D2 E1 G0):**

| pick | NEW | append | sorted OPEN |
|---|---|---|---|
| (S,NIL,9) | (A,S,7)(B,S,5)(C,S,3) | same | (C,S,3)(B,S,5)(A,S,7) |
| (C,S,3) | (D,C,2)(G,C,0) | (D,C,2)(G,C,0)(B,S,5)(A,S,7) | (G,C,0)(D,C,2)(B,S,5)(A,S,7) |
| (G,C,0) | goal → (S C G) | | |

**Goal test on pick, B&B Fig 5.4 (Fig 5.3 costs S–A 3, S–B 4, S–C 8, A–B 2, A–E 6, B–D 3, D–E 4, D–G 4, D–C 2, C–G 3, E–G 1):**
S0 → SA3 → SB4 → SAB5 → SBA6 → SBD7 (adds SBDG 11) → SC8 → SABD8 → SAE9 → SBDC9 → SAEG10 (picked, stop). Script: no revisits, ties goal-first then earliest.

Khemani vs R&N: R&N's BFS tests on generation; the book tests on pick everywhere.

**Check.** Q1 p. 98 variant after picking S? Q2 OPEN (P 12)(Q 14)(R 14), new T f=14: earlier-first? goal-first (T goal)?
*Answers:* 1) same (C,S,3)(B,S,5)(A,S,7) since tail empty; differs later. 2) (P)(Q)(R)(T); (P)(T)(Q)(R) (ours).

---

## 8. Sets and STRIPS (#sets)

Set: no order, no repeats.

| Symbol | Read | Example |
|---|---|---|
| {a, b}, {}, φ | set; empty set | open ← {start} |
| ∈, ∉ | member / not | case m ∈ open |
| ∪ | union | {A,B} ∪ {B,C} = {A,B,C} |
| ∩ | intersection | {A,B} ∩ {B,C} = {B} |
| \ , − | difference (Ch 2 \, Ch 7 −) | {A,B,S} \ {S} = {A,B} |
| ⊆ | subset | {clear(B)} ⊆ S |
| ⊂ | p. 262 "G ⊂ S" — read ⊆ | |
| ∧ | conjunction of facts = set | on(A,B) ∧ on(B,C) |

Ch 2: SS-1 `open ← open \ {n}`, `open ∪ MoveGen(n)`; SS-2 `{MoveGen(n) \ closed}`.

STRIPS (pp. 261–264). S0 (Fig 7.3) = {on(C,A), ontable(A), ontable(B), clear(B), clear(C), armempty}.
```
unstack(X, Y)                          lift block X off block Y
   preconditions  P = { on(X, Y), clear(X), armempty }
   add list       A = { holding(X), clear(Y) }
   delete list    D = { on(X, Y), armempty }
```
The STRIPS operator unstack as defined in the book (§7.1, p. 262), written as three sets.
Applicable iff P ⊆ S. Progression S′ ← {S − effects⁻(a)} ∪ effects⁺(a) (p. 264). Satisfied iff G ⊆ S.

Progress S0 over unstack(C,A): P ⊆ S0 ✓; S0 − {on(C,A), armempty} ∪ {holding(C), clear(A)} = **{ontable(A), ontable(B), clear(A), clear(B), clear(C), holding(C)}** (clear(C) stays: p. 262). pickup(A) not applicable in S0 (clear(A) ∉ S0).

Relevance (p. 266): g ∩ effects⁺(a) ≠ φ ∧ g ∩ effects⁻(a) = φ (book prints "≫"). Regression: g′ ← {g − effects(a)} ∪ preconditions(a).
Fig 7.6: g = {on(A,B), on(B,C)}; stack(A,B): P {holding(A), clear(B)}, A {on(A,B), clear(A), armempty}, D {holding(A), clear(B)}; relevant; g′ = **{holding(A), clear(B), on(B,C)}** (matches book). Next over stack(B,C): STRIPS add list gives {holding(A), holding(B), clear(C)}; the figure prints holding(A) ∧ clear(B) ∧ holding(B) ∧ clear(C) = the PDDL stack of Box 7.1 (our observation). Either way: two blocks held — not a state.

PSP: flaws ← OpenGoals(π) ∪ Threats(π); GSP: if x ∈ actions.

**Check.** Q1 progress S1 over putdown(C)? Q2 pickup(A) relevant to {on(A,B), on(B,C)}? Q3 S0 satisfies {clear(B), armempty}? {on(A,B), on(B,C)}?
*Answers:* 1) all three on table, all clear, armempty. 2) No (add list {holding(A)}). 3) yes; no.

---

## 9. Recursion (#recursion)

Base case + recursive case on something smaller. List pattern: if Null → base; else handle Head, recurse on Tail (MakePairs, RemoveSeen, OccursIn, FindLink; ValidPlan, PlanProgress). Each call has its own frame; frames form a LIFO stack.

Our pseudocode for Minimax — follows Khemani Fig 8.17 (§8.2.1, p. 322). Base case lines 1–2, recursive call line 5. Line map, ours → book: 1–2 → 2–3, 3–4 → 4–6, 5 → 7, 6–7 → 8–9, 8–10 → 10–12, 11 → 13.
```
Minimax(j)                                 ▷ returns the minimax value of node j
 1 if Terminal(j)
 2    then return e(j)                      ▷ base case: evaluate the position statically
 3 for i ← 1 to b                           ▷ b = number of successors of j
 4    ji ← the i-th successor of j
 5    v ← Minimax(ji)                       ▷ recursive call: wait here for its value
 6    if i = 1
 7       then CV ← v                        ▷ CV = current value of j so far
 8    else if j is a MAX node
 9       then CV ← Max(CV, v)
10       else CV ← Min(CV, v)
11 return CV
```
Tiny tree (ours): R MAX; L, M MIN; L1 3, L2 5, M1 2, M2 9.
```
call Minimax(R)
  call Minimax(L)
    Minimax(L1): Terminal → 3          CV(L) = 3
    Minimax(L2): Terminal → 5          CV(L) = Min(3,5) = 3
  → 3                                   CV(R) = 3
  call Minimax(M)
    Minimax(M1) → 2                    CV(M) = 2
    Minimax(M2) → 9                    CV(M) = Min(2,9) = 2
  → 2                                   CV(R) = Max(3,2) = 3
→ 3        (max 3 frames = depth + 1; script: value 3, 24 events)
```
Our pseudocode for PropagateImprovement — follows Khemani Fig 5.14 (§5.5, p. 184); same version as on the Weeks 5–6 page.
```
PropagateImprovement(m)                   ▷ pass m's lower g on to its neighbours
1 for each s ∈ MoveGen(m)
2    newg ← g(m) + k(m, s)
3    if newg < g(s)
4       then parent(s) ← m;  g(s) ← newg;  f(s) ← newg + h(s)
5            if s ∈ closed
6               then PropagateImprovement(s)   ▷ recurse through CLOSED nodes only
```
(As printed in the book, f(s) is not updated; our line 4 updates it.) Example (ours): edges S–A 1, S–B 5, A–B 1, B–C 1, C–D 1; CLOSED S(0), B(5,S), C(6,B); OPEN D(7,C). A (g 1) expanded: A*'s CLOSED case (book lines 26–31; our A* lines 16–18) sets g(B) 5 → 2, parent A, calls PI(B):

| frame | s | new g | < g(s)? | action |
|---|---|---|---|---|
| PI(B) | A | 3 | no | |
| PI(B) | C | 3 | yes (6) | parent C←B, g 3, closed → PI(C) |
| PI(C) | B | 4 | no | |
| PI(C) | D | 4 | yes (7) | parent D←C, g 4, on OPEN → stop |
| PI(B) | S | 7 | no | return |

Final g B 2, C 3, D 4.

On paper: one indented line per call; caller's locals on the caller's line; write "→ value" at return and resume after the call; base cases end a line.

**Traps:** return goes to the caller only (AlphaBeta, Fig 8.24 l.8, abandons that node's remaining children); parameters are copies (child's α doesn't change parent's); children left to right.

**Check.** Q1 M1 = 4: V(M), V(R)? Q2 Max frames for depth d? Q3 Base cases of OccursIn?
*Answers:* 1) 4, 4. 2) d + 1. 3) Null → FALSE and match → TRUE.

---

## 10. Playground
Interactive only (HTML page): apply Head, Tail, Rest, Second, Third, Length, Null, Reverse, Mapcar, Cons, MakePairs, OccursIn, Append both ways, RemoveSeen to a list and see box diagrams.

## 11. Cheat sheet

| Book | Lisp | Python | Example |
|---|---|---|---|
| Head(L), First | car, first | L[0] | Head((S A B)) = S |
| Tail(L), Rest | cdr, rest | L[1:] | Tail((G)) = () |
| Second(L) | cadr | L[1] | Second((E A)) = A |
| Head(Rest(Rest(L))) | caddr, third | L[2] | (D E 3) → 3 |
| Cons(x, L) | cons | [x] + L | Cons(C,(A B)) = (C A B) |
| List(a,b), MakeList | list | [a, b] | List(G) = (G) |
| Append(A, B) | append | A + B | (A B)+(C) = (A B C) |
| Reverse(L) | reverse | L[::-1] | (G D B S) → (S B D G) |
| Length(L) | length | len(L) | Length(((S NIL))) = 1 |
| Null(L), Empty | null | len(L) == 0 | Null(()) = TRUE |
| Mapcar(L) | (mapcar #'car L) | [x[0] for x in L] | ((A S)(B S)) → (A B) |
| Sort_h(L) | (sort L #'< :key h) | sorted(L, key=h) | |
| Push(x, S) | push | S.insert(0, x) | (a b c) |
| x ← Pop(S) | pop | x = S.pop(0) | a, (b c) |
| Insert(t, open) | | bisect.insort | sorted position |
| MakePairs(L, p) | mapcar lambda | [[x, p] for x in L] | ((D E)(G E)) |
| MakePairs(L, p, d) | | [[x, p, d+1] for x in L] | ((D E 3)(G E 3)) |
| OccursIn(n, P) | assoc | any(q[0]==n for q in P) | |
| RemoveSeen(L, O, C) | remove-if | [n for n in L if …] | (B E S) → (E) |
| FindLink(c, C) | assoc | next(q for q in C if q[0]==c) | (E A) |
| ReconstructPath(p, C) | loop | follow q[1] to NIL | (S A E G) |
| MoveGen(n) / GoalTest(n) | user | graph[n] / n == goal | on pick |
| ∪ ∩ \ | union, intersection, set-difference | A\|B, A&B, A-B | |
| ∈, ⊆ | member, subsetp | in, <= | |
| Progress(a, S) | | (S - D) \| A | |
| Regress(a, g) | | (g - A) \| P | |
| Max, Min, ±LARGE | max, min | max, min, ±inf | |

**Four lines:** DFS `open ← Append(new, Tail(open))` (stack) · BFS `open ← Append(Tail(open), new)` (queue) · Best First `OPEN ← sort_h(append(NEW, tail(OPEN)))` · goal test on PICK.

---

## Misprints in the notation

| Page | Printed | Meant | Sure | Checked |
|---|---|---|---|---|
| 68 | makeNodes | MakePairs | high | verified on the page |
| 68 | Fig 2.17 caption has no verb | "are the functions for…" | high | verified on the page |
| 69 | OccursIn l.3 `n` | node | high | verified on the page |
| 69/70 | ((start NIL)) vs ((start, NIL)) | same | high | verified on the page |
| 79 | "Figure 2.20 shows a depth bounded DFS" | Fig 2.27 | high | verified on the page |
| 79 | MakePairs l.3 unbalanced | Cons(MakeList(…, depth+1), MakePairs(Tail(list), parent, depth)) | high | verified on the page |
| 80 | `nodeP air` | nodePair | high | verified on the page |
| 98 | Fig 3.7 `return newNode` | probably node | medium | verified on the page |
| 184 | PropagateImprovement no f update | f(s) ← g(s)+h(s) | high | verified on the page |
| 262 | G ⊂ S | ⊆ | high | not yet verified on the page |
| 266 | relevance "≫" | ∧, effects⁺ | high | verified on the page |
| 266 | regression effects(a) | effects⁺(a) | medium | verified on the page |
| 269 | Fig 7.6 level 3 keeps clear(B); levels 4–5 omit armempty | PDDL stack; figure simplifies | medium | verified on the page; derived by script |
| 271 | BSSP l.16 List(p, g) | List(g, p) | medium | verified on the page |
| 272 | GSP l.7 `x ∈ ← actions`, l.13 `g ⊆ ← state`, l.17 `x ∉ givenState` | x ∈ actions; g ∉ state; x ∉ state | high/high/med | verified on the page |
| 326 | "j_i is the j-th child" | i-th | high | verified on the page |
| 336 | J*1, J0*j+1, no line 19 | child of; harmless | high | verified on the page |
| 127 | Fig 4.7 l.13 indentation | cool per epoch | medium | not yet verified on the page |

## Related pages
[Week 2](../week-02-state-space-search.html) · [Week 3](../week-03-heuristic-search.html) · [Week 4](../week-04-population-search.html) · [Weeks 5–6](../weeks-05-06-optimal-paths.html) · [Week 7 (Ch 8)](../week-07-game-playing.html) · [Week 8 (Ch 7)](../week-08-planning.html) · [Week 9: Goal Trees and AO*](../week-09-goal-trees.html) · [Week 10: Rule-Based Systems](../week-10-rule-based-systems.html) · [Study Guide](../study-guide.html)

## Glossary
atom; list; empty list/NIL; head/tail; cell; node pair; triple; back pointer; OPEN (frontier); CLOSED (expanded); expand; stack (LIFO); queue (FIFO); priority queue; set; fact/fluent; recursion; base case; call stack/frame; nondeterministic choice (CHOOSE, "pick some") — see HTML for definitions.

---

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book so you can read along. Found a mistake? [Open an issue](https://github.com/LeeJSC/ai-search-methods-notes/issues).
