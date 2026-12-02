# Week 7: Game Playing — Khemani Ch 8 · pp. 306–372

Printable companion to the interactive page (`week-07-game-playing.html`). Every trace here was re-run by script. All pseudocode is our own, following the book's figures (figure, section and page given with each block). "ours" / "our example" / "derived" = not in the book.

*Unofficial study notes for the NPTEL course AI: Search Methods for Problem Solving (Prof. Deepak Khemani) and the textbook Deepak Khemani, A First Course in Artificial Intelligence (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher.*

**Thesis.** Assume the opponent is as smart as you and back up values from the horizon (Minimax); skip every branch that cannot change the decision (AlphaBeta); or, like A*, keep the most promising strategies on a sorted list and refine the best one (SSS*).

Figures that matter most: 8.17–8.19, 8.22–8.26, 8.27–8.34.

---

## 0. The story so far

- Chapters 2–5: one agent chooses every move. A* keeps candidates on OPEN sorted by an optimistic f = g + h and stops when a complete solution is at the head.
- In a game half the moves belong to an opponent who wants the opposite. A solution must say what you do after every reply: a **strategy** (one move at your nodes, all moves at the opponent's).
- New idea: score positions assuming both sides play perfectly (max at MAX, min at MIN). Minimax computes it; AlphaBeta computes it with pruning; SSS* is A*-like best-first over strategies; B* drops the fixed depth.

## 0½. Reading this chapter's pseudocode

| Notation (book, and ours where it differs) | Meaning | Example |
|---|---|---|
| `x ← e` | assignment | `value ← −LARGE` |
| `for i ← 1 to b` | children left to right (b = branching factor) | i = 1, 2 |
| `for j ← b to 1` | counting down; pushing onto the head leaves child 1 first | j = 2, 1 |
| `j_i` (book: "Generate j_i") | the i-th child, produced by the move generator | |
| `J·j`, `J·1`, `J0·(j+1)` (book also: `J*1`, `J0*j+1`) | j-th child; first child; next sibling of J0·j | root·2 |
| `Terminal(j)` | game over, or node on the horizon (depth k) | |
| `e(j)` | static evaluation, MAX's point of view | 6 − 5 = 1 |
| `V(j)`, `CV(j)` | value; current (partial) value | |
| `Max`, `Min` | larger / smaller | Min(+LARGE, 7) = 7 |
| `±LARGE` | stand-ins for ±∞ (and won/lost games) | |
| recursion | the procedure calls itself on a child | |
| `<J, s, h>` | SSS* triple: node, status, upper bound | ⟨D1, SOLVED, 11⟩ |
| LIVE / SOLVED | not yet evaluated / value known (within the bound) | |
| `<J, s, h> ← Head(OPEN); OPEN ← Tail(OPEN)` | take the head off the list, keep the tail | Head((x y z)) = x |
| `Cons(x, open)` | put x at the front, no sorting | Cons(a,(b c)) = (a b c) |
| `Insert(x, open)` | put x in the list sorted by h, highest first | Insert(7,(11 10 5)) = (11 10 7 5) |
| delete from OPEN every triple below J0 (book: "successors" of J0) | delete every triple below J0 (all descendants) | |
| `loop` (book: `repeat … until FALSE`) | loop forever; exit only by `return` | |

Toolkit: [toolkit.html](../toolkit.html) (#notation, #recursion, #op-head, #op-cons, #priority-queue, #pairs, #op-movegen, #op-other, #trace-howto).

---

## Intro: why games; Prisoner's Dilemma (pp. 306–309)

- Games: clean, discrete, measurable, hard; a model of multi-agent interaction. History: Shannon 1950; Samuel's Checkers (Dartmouth 1956); Levy's 1968 bet, lost to Deep Thought 1989; Deep Blue beat Kasparov in a game 1996 and 3.5–2.5 in 1997.
- Prisoner's Dilemma payoffs (yours/his): both confess −100/−100; you deny & he confesses −200/−10; you confess & he denies −10/−200; both deny −50/−50.
- Worst-case reasoning: confess (worst −100) beats deny (worst −200). Both confess → **Nash equilibrium** (−100 each); both deny would be **Pareto optimal** (−50 each). Fig 8.4: **information set** (second player does not know the first's move).
- Board games: alternate moves, outcome known at the end; analysed with game trees.
### More on the introduction (pp. 306–309) — *beyond the weekly syllabus*
- **Why games:** perception and action are removed (no robot tennis), states are discrete, rules exact, success measurable, nothing lost in abstraction, yet the problems are hard. Also the standard model of **multi-agent** situations: agents may collaborate, compete or be antagonistic. Game theory (von Neumann & Morgenstern 1944) models rational choice when others also choose.
- **Normal form** = payoff table (Fig 8.1). **Extensive form** = tree, each branch a decision (fn 3; Figs 8.2, 8.3). **Information set** = merged nodes of a player who cannot see the previous move (Fig 8.4).

```
Fig 8.4 (redrawn)          He
                 Confesses /  \ Denies
            [ You — one information set ]
         Confess  Deny     Confess  Deny
          −100    −200       −10     −50      (your payoffs)
```

| Question (Fig 8.1 numbers; re-derived by script) | Result |
|---|---|
| Worst case: confess / deny | −100 / −200 → confess |
| Best reply if he confesses / denies | confess (−100 > −200) / confess (−10 > −50) → confessing is dominant |
| Nash equilibrium | only (confess, confess), −100 each |
| Best combined | both deny, total −100 |

- Paradox: individually rational (worst-case) choices give a jointly worse result. *Our note:* strictly, three cells are Pareto optimal (all but both-confess); both-deny is the jointly best one, which is what the book means.
- Lesson (p. 309, fn 4): this rationality is pessimistic; real people cooperate and often do better. Board games are sequences of moves: tables of whole strategies would be enormous → game trees.
- Footnotes: fn 1 chaturanga legend (Sissa; rajah = king, minister = queen, elephant = bishop, horse = knight, chariot = rook, infantry = pawn); fn 2 "if a computer can do it, it isn't intelligence"; fn 5 "opponent" = other player; fn 6 not Berne's sense of "game".

**Traps.** Nash = both confess; best joint = both deny. Information set = one merged node.
**Check.** (1) Both-deny becomes −5 each: dominant? worst-case choice? (2) Fig 8.2 vs Fig 8.4? (3) Why trees not tables?
*Answers:* (1) Not dominant any more (if he denies, deny −5 > −10), but the worst-case player still confesses (−100 vs −200). (2) 8.4 merges the second player's nodes: he cannot see the first choice. (3) Tables of whole strategies for long alternating games are far too large.


## §8.1 Board games (pp. 309–311)

Two person · zero sum · complete information · alternate move · deterministic. Relaxed by dice (Backgammon), hidden cards (Bridge), hidden rack (Scrabble), wars/price wars (negative sum), cooperation (positive sum). Samuel's program: parametric reinforcement learning of evaluation weights.
### Why each property matters (pp. 309–311) — *beyond the weekly syllabus*
- Two person: one number from MAX's view suffices; Bridge adds a partner to communicate with.
- Zero sum: MIN minimises MAX's score. Negative sum: war (both suffer), price war; positive sum: studying together, collusion. A price war is multi-player zero-sum if buyers are counted.
- Complete information: opponent's moves can be generated. Cards: hidden but the pack is known and finite → options bounded, inference; Bridge bidding is overheard → misinformation, deception. fn 7: a fictitious U.S. Army group kept a German army at Pas de Calais until Normandy was secured.
- Alternate move (PD is simultaneous); deterministic (dice remove the player's control of the next position).
- Samuel: parametric learning = fixed feature form, weights tuned from outcomes ("reinforcement learning"); beat its creator. Maven: heuristic = points made − cost of openings created. Bridge: attempts by Throop, Frank, Khemani, Smith, Ginsberg, Sterling, Nygate; no world-class program yet.

| Game (our table) | 2-person | zero-sum | complete info | alternate | deterministic |
|---|---|---|---|---|---|
| Chess, Checkers, Othello, Go, N&C | ✓ | ✓ | ✓ | ✓ | ✓ |
| Backgammon | ✓ | ✓ | ✓ | ✓ | ✗ dice |
| Scrabble | ✓ (or 4) | ✓ | ✗ | ✓ | ✗ draws |
| Bridge | ✗ 4 in 2 teams | ✓ teams | ✗ | ✓ | ✓ after deal |
| Prisoner's Dilemma | ✓ | ✗ | ✓ | ✗ | ✓ |

**Traps.** Backgammon has complete information (problem = chance). **Check.** (1) Scrabble breaks? (2) Price war zero-sum when? (3) What did Samuel learn? *Answers:* (1) complete info + determinism (maybe 2-person). (2) when buyers are players. (3) evaluation weights.


## §8.1.1 Game trees (pp. 311–316)

- MAX (boxes) moves at the root, MIN (circles) replies; layers alternate. Leaf values from MAX's view: win 1, draw 0, loss −1.

```
// the minimax rule: how a node gets its value from its children
value(N) = the outcome (+1, 0 or −1)               if N is a leaf
value(N) = the LARGEST  value(c) over children c   if MAX is to move at N
value(N) = the SMALLEST value(c) over children c   if MIN is to move at N
```
*Our pseudocode for the minimax rule — follows Khemani Fig 8.6 (§8.1.1, p. 313).*

- Intuition: assume the opponent is as smart as you. Root value = **minimax value** = outcome under perfect play.
- Fig 8.7 (re-run by script): root **W**; MIN children D, W, L; their MAX children D W W D | W W W W | L D D. MAX wins via the middle move.

```
ConstructStrategy(root)                             // builds ONE strategy for MAX: a subtree S
 1 S ← a tree holding only root
 2 Grow(root)
 3 return S

Grow(N)                                             // N is already in S; at a leaf nothing is added
 4 if N is a MAX node that is not a leaf
 5     pick ONE child c of N; add c to S; Grow(c)   // MAX commits to one move
 6 else if N is a MIN node that is not a leaf
 7     for each child c of N                        // every reply must be covered
 8         add c to S; Grow(c)
```
*Our pseudocode for ConstructStrategy — follows Khemani Fig 8.8 (§8.1.1, p. 314). The book states it informally as a walk from the root; ours writes the walk as a small recursive procedure.*

- Strategy value = **minimum leaf** (MIN steers there). Optimal strategy = highest value; value 1 = winning strategy. Both strategies fixed → the game is their intersection (Fig 8.10: a non-optimal MAX strategy, result draw).
- And-Or view: own moves = Or, opponent's = And; And node takes the **max** of costs, not sum. AO* would need all leaves → only small games (Noughts & Crosses = draw).
- Chess: 20 first moves; b ≈ 35, ~50 moves; book: "35^50 ≈ 10^120" leaves (**35^50 ≈ 1.6×10^77**; 10^120 is Shannon's number; quote 10^120). 10^10 leaves/s → 10^110 s → 10^102 years = 10^100 centuries; 10^75 particles in parallel → 10^27 years.

**Traps.** Values always from MAX's view. Strategy: one at MAX, all at MIN; value = min leaf. MIN nodes are the And nodes.

**Check yourself.** (1) MAX over L, D, L? MIN over W, D, W? (2) Leaves in one strategy of a 4-ply binary tree? (3) Strategy with leaves 3, 9, −2, 7 is worth?
*Answers:* (1) D, D. (2) 4. (3) −2.
**Also on these pages.** Fig 8.9: two strategies for MAX (one arrow at each MAX box reached, all at MIN circles; unreached boxes need no choice). Fig 8.10 in steps: follow the only arrow in both strategies at each node → the black path, a draw; MAX's grey strategy is not optimal. Fig 8.11: Noughts and Crosses (empty board, Cross wins, draw); solved: a draw. fn 8 ▲/▼ notation; fn 9 Chess rules assumed; fn 10 Napoleon's quip on "impossible".


## §8.1.2 The evaluation function (pp. 316–320)

- e(J) scores a position for MAX. Range [−1, 1] (−1/1 = wins; 0 = equally placed, **not** a draw), in practice [−Large, +Large] ≈ [−10000, 10000]. Usually a weighted sum of features.
- Chess: material (players 1/3/3/5/9, king fighting value ≈ 4 in the endgame; programs 100/300/325/500/900; balance 0 at the start) + position (mobility, centre, pawn structure, king safety, pins/forks; Deep Blue ≈ 8000 components).
- Fork (Fig 8.12): a pattern value replaces a few plies of search: **knowledge trades off against search**.
- One-ply (Fig 8.13: 35, 29, 47, −12, **228**, −14, 127) needs a near-perfect e. Fig 8.14 (b = 4): 64 nodes at 3 ply, then 256, 1024, 4096. 14–16 plies ≈ grandmaster (hypothesis); commercial programs 8–9 plies; iterative deepening under a clock; horizon = nodes at depth k.

**Traps.** e = 0 ≠ draw. No sign flipping per level (no negamax).
**Check.** Q+P vs R+N material (program values)? *+200.* e = 0 means draw? *No.*
**Look-ahead + evaluation, a two-move example (our example; checked by script).** a = QxP, b = quiet. 1-ply: a = +100, b = 0 → a. 2-ply: after a, MIN's replies 100 − 900 = −800 or +100 → −800; after b, 0 or −10 → −10 → plays b. If the recapture came only at ply 3, a 2-ply search would grab the pawn (horizon). More positional knowledge (p. 318): knights good in some endgames; doubled / blocked pawns bad; passed pawns good; schemata (Sowa 1983); deeper search with faster hardware.


## §8.2 GamePlay (pp. 320–321)

```
GamePlay(MAX)                                         // MAX's side of one complete game
 1 while the game is not over
 2     look k plies ahead from the current position   // Minimax, AlphaBeta or SSS*
 3     play the move with the best backed-up value
 4     if the game is now over then stop
 5     wait for MIN's reply: it fixes the new current position
```
*Our pseudocode for GamePlay — follows Khemani Fig 8.15 (§8.2, p. 320). Line 4 is our addition (MAX's own move may end the game).*

One k-ply search per move; each starts two plies deeper (Fig 8.16, nested cones). P nodes per search, N moves by both sides → **PN/2** nodes.
- Fig 8.16: nested cones, each search starting two plies below the previous one, along the moves actually played; most of each cone's work is discarded (Ex 8–9 reuse ply-2 values to order moves).
- Our numbers: P = 10^6, N = 80 → PN/2 = 4×10^7.

**Traps.** Two plies = MAX's move + MIN's reply. PN/2, not PN. **Check.** (1) P = 5×10^5, 60 moves? (2) Why re-search each move? *Answers:* (1) 1.5×10^7. (2) values exist only to the old horizon; the new search sees 2 plies further.


## §8.2.1 Minimax (pp. 321–323)

```
Minimax(j)                          // returns V(j), the backed-up value of node j
 1 if Terminal(j)                   // game over, or j lies on the horizon
 2     return e(j)                  // static evaluation, from MAX's side
 3 CV ← Minimax(j_1)                 // the first child's value starts CV
 4 for i ← 2 to b                   // the other children, left to right
 5     v ← Minimax(j_i)              // j_i is generated only now: depth-first
 6     if j is a MAX node
 7         CV ← Max(CV, v)          // MAX keeps the larger value
 8     else                         // j is a MIN node
 9         CV ← Min(CV, v)          // MIN keeps the smaller value
10 return CV                        // all b children seen: V(j) = CV
```
*Our pseudocode for Minimax — follows Khemani Fig 8.17 (§8.2.1, p. 322), which the book adapts from Pearl (1984). b is the branching factor; j_i is the i-th child of j.*

Walkthrough (our lines; book lines in brackets): 1–2 stop at horizon/game end [2–3] (depth test left to the reader = Ex 7, text says "number 5"); 3 the first child initialises CV [4–9 with i = 1]; 4–5 depth-first recursion on the later children [4–7]; 6–9 max/min [10–12]; 10 return [13].

```
BestMove(j)                             // which child of j should MAX play?
 1 best ← NIL; bestValue ← −LARGE       // every child beats −LARGE
 2 for each child c of j, left to right
 3     v ← Minimax(c)                   // value of the position after this move
 4     if v > bestValue                 // strictly better only: a tie keeps the earlier child
 5         best ← c; bestValue ← v
 6 return best
```
*Our pseudocode for BestMove — follows Khemani Fig 8.18 (§8.2.1, p. 322).*

BestMove turns the value into a move; line 1 starts at −LARGE so the first child always wins; the strict > in line 4 keeps the leftmost best. (The book uses `b` for both the branching factor and the best child; we write `best`.)

**Fig 8.19 trace** (leaves 20 10 8 −3 | 11 6 3 7 | −9 12 15 −17 | 18 21 17 −6):

| Level | Values |
|---|---|
| depth 3 MIN | 10, −3, 6, 3, −9, −17, 18, −6 |
| depth 2 MAX | 10, 6, −9, 18 |
| depth 1 MIN | **6, −9** |
| root | **6**, BestMove = left |

Fig 8.20: a successor worth +Large (figure prints "−Large") → stop searching the others.

**Properties.** Exact minimax value; b^k leaves; one path of memory; strictly left to right.
**Traps.** Returns a value (move via BestMove); never prunes.
**Check.** (1) Fig 8.19 with −9 → 30? *12, move right.* (2) Leaves, b = 3, 6 ply? *729.* (3) Why value ← −LARGE? *All children may be negative.*

## §8.2.2 AlphaBeta (pp. 323–329)

**Intuition.** MAX already has 7 from one MIN child; the next MIN child's first reply is 5 → that MIN ≤ 5 < 7 → MAX will never pick it → stop. Mirror image at MIN nodes. It works at a distance: carry α (best MAX guarantee above, lower bound) and β (best MIN guarantee above, upper bound) down the path. Only values strictly inside α < V < β can reach the root.

```
   −LARGE ────────[ α ======= window ======= β ]──────── +LARGE
   ≤ α: a MAX ancestor has better        ≥ β: a MIN ancestor has better
   α rises, β falls; α ≥ β → empty window → cut off
```

**Definitions (pp. 324–326).** α value = known value of a MAX (Alpha) node, a lower bound. β value = of a MIN (Beta) node, an upper bound (printed "a"/"b" on p. 324). **α cutoff**: below a β (MIN) node when it is forced ≤ the α of a MAX ancestor. **β cutoff**: an α (MAX) node whose lower bound exceeds the β of a MIN ancestor. Deep bounds: J matters only if α < V(J) < β, α = max{α1, α2, …}, β = min{β1, β2, …}. A node can be pruned only after it is partially evaluated.

**Noughts & Crosses (Fig 8.22, p. 325)**, e = open lines for MAX − open lines for MIN, X in a corner (A): O at middle-left 6−5 = 1; bottom-left 5−5 = 0; bottom-middle 6−5 = 1; bottom-right 5−5 = 0; centre 4−5 = −1 → β(A) = −1, root α ≥ −1. B (X middle-left edge), first reply O top-left: 5−6 = −1 ≤ −1 → **α cutoff** (on equality). A has 8 replies (book: seven); 5 distinct shown.

```
AlphaBeta(j, α, β)                            // first call: AlphaBeta(root, −LARGE, +LARGE)
 1 if Terminal(j)
 2     return e(j)
 3 if j is a MAX node                         // an Alpha node: it can only raise α
 4     for i ← 1 to b
 5         α ← Max(α, AlphaBeta(j_i, α, β))    // search child i inside the window
 6         if α ≥ β                           // a MIN ancestor will never let play reach j
 7             return β                       // β cutoff: children i+1 … b are skipped
 8     return α                               // every child was searched
 9 else                                       // a MIN (Beta) node: it can only lower β
10     for i ← 1 to b
11         β ← Min(β, AlphaBeta(j_i, α, β))
12         if α ≥ β                           // a MAX ancestor already has something as good
13             return α                       // α cutoff: children i+1 … b are skipped
14     return β                               // every child was searched
```
*Our pseudocode for AlphaBeta — follows Khemani Fig 8.24 (§8.2.2, p. 326). Same logic and the same "fail-hard" returns (β at a MAX cutoff, α at a MIN cutoff); the book returns α or β from inside the loop when i = b, we return after the loop.*

Walkthrough (our lines; book lines in brackets): children get the current (α, β); MAX raises α (line 5 [7]), cut at α ≥ β returning β (lines 6–7 [8], **β cutoff**), else α after the loop (line 8 [9]); MIN lowers β (line 11 [12]), cut returning α (lines 12–13 [13], **α cutoff**), else β (line 14 [14]). Returns V(J) inside the window, else β for an Alpha node, α for a Beta node ("fail-hard").

**Hand-trace recipe.** Write (α, β) on entering a node; update on each child's return; test α ≥ β immediately; name the cut by the node type (MIN → α, MAX → β); count evaluated leaves.

**Fig 8.25** (leaves 10 5 7 11 | 12 8 9 8 | 5 12 11 12 | 9 8 7 10): node names as in Fig 8.34 (A12 = MIN over A1, A2; AB, EF, B12, C12, D₂12, root·1 are our names).

| # | Node | (α, β) in | What happens | Returns |
|---|---|---|---|---|
| 1 | A12 MIN | (−L, +L) | 10, 5 | 5 |
| 2 | B12 MIN | (5, +L) | 7, 11 | 7 |
| 3 | AB MAX | (−L, +L) | max(5, 7) | 7 |
| 4 | E12 MIN | (−L, 7) | 12, 8 → min(7, 12, 8) | 7 (true 8) |
| 5 | EF MAX | (−L, 7) | α = 7 ≥ 7: **β cutoff**, F12 (9, 8) skipped | 7 |
| 6 | root·1 MIN | (−L, +L) | | 7 |
| 7 | root MAX | (−L, +L) | α = 7 after child 1 | — |
| 8 | C12 MIN | (7, +L) | 5 ≤ 7: **α cutoff** (deep, root's α), 12 skipped | 7 |
| 9 | D12 MIN | (7, +L) | 11, 12 | 11 |
| 10 | D MAX | (7, +L) | | 11 |
| 11 | D₁12 MIN | (7, 11) | 9, 8 | 8 |
| 12 | D₂12 MIN | (8, 11) | 7 ≤ 8: **α cutoff**, 10 skipped | 8 |
| 13 | D₁ MAX | (7, 11) | | 8 |
| 14 | DD₁ MIN | (7, +L) | min(11, 8) | 8 |
| 15 | root | | max(7, 8) = **8**, move right | 8 |

12 leaves (pruned: positions 7, 8, 10, 16 = 9, 8, 12, 10); 1 β + 2 α cutoffs ✓ p. 327.

**Fig 8.26** (flipped: 10 7 8 9 | 12 11 12 5 | 8 9 8 12 | 11 7 5 10): AB = 8 (MIN 7, 8); EF: E12 sees 12, 11, returns 8, α = 8 ≥ 8 → **β cutoff** (12, 5 skipped); root α = 8; C12: 8 ≤ 8 **α cutoff** (9 skipped); D12: 8 → **α cutoff** (12 skipped); D = 8; DD₁: β = 8 ≤ 8 → **α cutoff**, D₁ (11, 7, 5, 10) skipped. **8 leaves** (10 7 8 9 12 11 8 8) ✓ p. 328. **The book labels the DD₁ prune "Beta cutoff": by its own definition it is an α cutoff.** When the text says the cutoffs have gone up to eight, it means 8 leaves pruned.

**Ordering.** Better moves first → window shrinks sooner → more cuts. Remedies: domain heuristics (corners first in N&C); use one search to order the next (store third-ply values, Ex 8–9); give direction → SSS*.
*Ours (not in the book):* perfect ordering ⇒ b^⌈d/2⌉ + b^⌊d/2⌋ − 1 leaves (Knuth–Moore), worst = b^d. Book tree: best-first order 8 9 7 10 | 11 12 5 12 | 7 11 5 10 | 8 12 8 9 → **7** leaves; worst-first 12 8 9 8 | 10 5 11 7 | 12 5 12 11 | 10 7 9 8 → **16**, no cutoffs.

**Properties.** Same root value as Minimax (Ex 11); interior returns may be bounds; time between ≈ b^(d/2) and b^d; space = one path; uninformed left-to-right.

**Khemani vs R&N.** Fail-hard returns (R&N return v); Khemani names α/β cutoffs; both cut on equality.

**Traps.** Cut on equality; deep cutoffs use any ancestor's α/β; MIN-node cut = α, MAX-node cut = β; first child never cut; count the leaf that triggers a cut.

**Check.** (1) MIN entered (6, 12), first child 4? *β = 4 ≤ 6: α cutoff, return 6.* (2) MAX (3, 9), children 5 then 9? *α = 9 ≥ 9: return 9 (β cutoff if children remain).* (3) Why is C2 skipped but D2 evaluated in Fig 8.25? *C1 = 5 ≤ 7; D1 = 11 > 7.* (4) Can AB pick a worse move? *No.* (5) Best case, binary 6-ply? *15 (ours).*

## §8.2.3 SSS* (pp. 329–338)

**Built step by step.**
1. The answer is the best strategy; V(S) = min{V(L_i) | L_i a leaf in S}.
2. So V(S) ≤ V(L_i): **any leaf is an upper bound on every strategy containing it** (Fig 8.28: leaf 10 bounds S1 and S2).
3. A node / partial strategy = a **cluster** of strategies; its bound = min of leaves seen; refining replaces h by min(h, e): it only falls. For MAX the estimate must be an **upper** bound (as A* needs a lower bound when minimising).
4. Initial cover: reverse ConstructStrategy: **all** moves at MAX, **one** (leftmost) at MIN → 4 clusters of 2 strategies (Fig 8.29).
5. The book's motto (p. 329): keep refining the best-looking partial solution until the best-looking one is fully refined. Stop when a complete strategy is at the head.

| A* | SSS* |
|---|---|
| partial path | partial strategy (cluster) |
| f = g + h lower bound | h upper bound |
| OPEN lowest f first | OPEN highest h first |
| extending raises f | inspecting a leaf lowers h |
| stop when goal picked | stop when SOLVED root picked |
| one node type | MAX = Or, MIN = And (as AO*) |

**Number of strategies** (p. 330): (2n−1)- or 2n-ply, branching b: **b^((b^n − 1)/(b − 1))** (1 + b + … + b^(n−1) MAX decisions, b options each). Binary: 4-ply 8; 5/6-ply 128 = 2^7; 7/8-ply 2^15; next 2^31 (checked by brute force).

**Informal story (Figs 8.29–8.32)** on the Fig 8.25 tree: clusters A 10, B 7, C 5, D 11 → refine D (12 → stays 11), C drops out (the book calls it an α cutoff), go to X (= D₁) with bound 11: D₁ 9, D₂ 7; refine D₁ → 8; X = 8; then A → 5; terminate with **8**. Inspection order printed under Fig 8.32: A1 1, B1 2, C1 3, D1 4, D2 5, D₁1 6, D₂1 7, **A2 8, D₁2 9**.

> ⭐ **Discrepancy.** The story finishes D₁ (D₁2) before A, but the figure's numbers and the OPEN trace inspect **A2 before D₁2** (A1's 10 > D₁1's 9). Footnote 11: the real algorithm is not recursive and shifts to A here. **Order to use in assignments and the exam: A1, B1, C1, D1, D2, D₁1, D₂1, A2, D₁2** (9 leaves vs AlphaBeta's 12).

**Search node** p = ⟨J, s, h⟩: J game-tree node; s = SOLVED if its minimax value is known, else LIVE; h = upper bound on the cluster. OPEN sorted on h, best first. Not recursive.

```
SSS*(root)                                          // OPEN: triples <J, s, h>, highest h first
 1 OPEN ← (<root, LIVE, +LARGE>)
 2 loop                                             // the only way out is line 5
 3     <J, s, h> ← Head(OPEN); OPEN ← Tail(OPEN)
 4     if J = root and s = SOLVED
 5         return h                                 // the minimax value
 6     else if s = LIVE and J is a non-terminal MAX node
 7         for j ← b down to 1                      // push child b first: child 1 ends up at the head
 8             OPEN ← Cons(<J·j, LIVE, h>, OPEN)
 9     else if s = LIVE and J is a non-terminal MIN node
10         OPEN ← Cons(<J·1, LIVE, h>, OPEN)        // its first reply only, for now
11     else if s = LIVE                             // J is terminal: inspect one leaf
12         OPEN ← Insert(<J, SOLVED, Min(h, e(J))>, OPEN)  // sorted on h; equal h: leftmost first
13     else if J is a MAX node                      // s = SOLVED; J = J_0·j, reply j of MIN node J_0
14         if j < b                                 // J_0 still has replies to check
15             OPEN ← Cons(<J_0·(j+1), LIVE, h>, OPEN)
16         else                                     // that was J_0's last reply
17             OPEN ← Cons(<J_0, SOLVED, h>, OPEN)
18     else                                         // s = SOLVED, J is a MIN node, J_0 its MAX parent
19         OPEN ← Cons(<J_0, SOLVED, h>, OPEN)
20         delete from OPEN every triple whose node lies below J_0  // J's rivals: like an α cutoff
```
*Our pseudocode for SSS* — follows Khemani Fig 8.33 (§8.2.3, p. 336), which the book adapts from Pearl (1984). Same six cases, written as one flat if–else chain; J·j is the j-th child of J and b the number of children of the node in question. Insert keeps OPEN sorted on h and breaks ties leftmost-first (see the section on ties below).*

(The book's Fig 8.33 numbers its lines with a gap at 19; its caption says Insert puts a new triple "after the last triple that has a higher value" — see the tie rule below.)

**The six cases** (our lines; book lines in brackets).

| Case | Head is… | Action (lines) | Why |
|---|---|---|---|
| 0 | ⟨root, SOLVED, h⟩ | return h (4–5) [4–5] | complete strategy on top; nothing else can beat it |
| 1 | LIVE non-terminal MAX | Cons all children, LIVE, same h (6–8) [8–11] | Or node: each option its own cluster |
| 2 | LIVE non-terminal MIN | Cons first child, LIVE, same h (9–10) [12–13] | one reply starts a partial strategy |
| 3 | LIVE terminal | Insert ⟨J, SOLVED, min(h, e(J))⟩ sorted (11–12) [14–15] | only place a leaf is seen / h drops |
| 4 | SOLVED MAX, not last child of MIN parent J0 | Cons next sibling ⟨J0·(j+1), LIVE, h⟩ (13–15) [17–18, 21] | And node: every reply must be checked |
| 5 | SOLVED MAX, last child | Cons ⟨J0, SOLVED, h⟩ (13, 16–17) [17–18, 20] | all replies checked → MIN parent solved |
| 6 | SOLVED MIN (parent J0 is MAX) | Cons ⟨J0, SOLVED, h⟩, purge all successors of J0 (18–20) [22–25] | at the head ⇒ no sibling can do better ("like an α cutoff") |

Cons is safe in lines 8, 10, 15, 17, 19 because the new triple has the same h as the removed head (the maximum). Only line 12 can lower h → Insert. "SOLVED with h" may mean "capped by the bound", like AlphaBeta's fail-hard return.

**Full OPEN trace (Fig 8.25 tree, our SSS* run literally, leftmost tie rule).** L = LIVE, S = SOLVED, +L = +LARGE. Rows marked printed = the book's OPEN lists (all 9 reproduced).

| # | removed | case | OPEN afterwards |
|---|---|---|---|
| 1 | ⟨root, LIVE, +L⟩ | 1 | (⟨root·1,L,+L⟩ ⟨DD₁,L,+L⟩) |
| 2 | ⟨root·1, LIVE, +L⟩ | 2 | (⟨AB,L,+L⟩ ⟨DD₁,L,+L⟩) |
| 3 | ⟨AB, LIVE, +L⟩ | 1 | (⟨A12,L,+L⟩ ⟨B12,L,+L⟩ ⟨DD₁,L,+L⟩) |
| 4 | ⟨A12, LIVE, +L⟩ | 2 | (⟨A1,L,+L⟩ ⟨B12,L,+L⟩ ⟨DD₁,L,+L⟩) |
| 5 | ⟨A1, LIVE, +L⟩ | 3 (leaf #1) | (⟨B12,L,+L⟩ ⟨DD₁,L,+L⟩ ⟨A1,S,10⟩) |
| 6 | ⟨B12, LIVE, +L⟩ | 2 | (⟨B1,L,+L⟩ ⟨DD₁,L,+L⟩ ⟨A1,S,10⟩) |
| 7 | ⟨B1, LIVE, +L⟩ | 3 (leaf #2) | (⟨DD₁,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 8 | ⟨DD₁, LIVE, +L⟩ | 2 | (⟨D,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 9 | ⟨D, LIVE, +L⟩ | 1 | (⟨C12,L,+L⟩ ⟨D12,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 10 | ⟨C12, LIVE, +L⟩ | 2 | (⟨C1,L,+L⟩ ⟨D12,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 11 | ⟨C1, LIVE, +L⟩ | 3 (leaf #3) | (⟨D12,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) |
| 12 | ⟨D12, LIVE, +L⟩ | 2 | (⟨D1,L,+L⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) |
| 13 | ⟨D1, LIVE, +L⟩ | 3 (leaf #4) | (⟨D1,S,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) **[printed p.336]** |
| 14 | ⟨D1, SOLVED, 11⟩ | 4 | (⟨D2,L,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) |
| 15 | ⟨D2, LIVE, 11⟩ | 3 (leaf #5) | (⟨D2,S,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) **[printed p.337]** |
| 16 | ⟨D2, SOLVED, 11⟩ | 5 | (⟨D12,S,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩ ⟨C1,S,5⟩) **[printed p.337]** |
| 17 | ⟨D12, SOLVED, 11⟩ | 6 | (⟨D,S,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) **[printed p.337]** |
| 18 | ⟨D, SOLVED, 11⟩ | 4 | (⟨D₁,L,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) **[printed p.337]** |
| 19 | ⟨D₁, LIVE, 11⟩ | 1 | (⟨D₁12,L,11⟩ ⟨D₂12,L,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 20 | ⟨D₁12, LIVE, 11⟩ | 2 | (⟨D₁1,L,11⟩ ⟨D₂12,L,11⟩ ⟨A1,S,10⟩ ⟨B1,S,7⟩) |
| 21 | ⟨D₁1, LIVE, 11⟩ | 3 (leaf #6) | (⟨D₂12,L,11⟩ ⟨A1,S,10⟩ ⟨D₁1,S,9⟩ ⟨B1,S,7⟩) |
| 22 | ⟨D₂12, LIVE, 11⟩ | 2 | (⟨D₂1,L,11⟩ ⟨A1,S,10⟩ ⟨D₁1,S,9⟩ ⟨B1,S,7⟩) |
| 23 | ⟨D₂1, LIVE, 11⟩ | 3 (leaf #7) | (⟨A1,S,10⟩ ⟨D₁1,S,9⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩) **[printed p.337]** |
| 24 | ⟨A1, SOLVED, 10⟩ | 4 | (⟨A2,L,10⟩ ⟨D₁1,S,9⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩) |
| 25 | ⟨A2, LIVE, 10⟩ | 3 (leaf #8) | (⟨D₁1,S,9⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩ ⟨A2,S,5⟩) **[printed p.338]** |
| 26 | ⟨D₁1, SOLVED, 9⟩ | 4 | (⟨D₁2,L,9⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩ ⟨A2,S,5⟩) |
| 27 | ⟨D₁2, LIVE, 9⟩ | 3 (leaf #9) | (⟨D₁2,S,8⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩ ⟨A2,S,5⟩) |
| 28 | ⟨D₁2, SOLVED, 8⟩ | 5 | (⟨D₁12,S,8⟩ ⟨B1,S,7⟩ ⟨D₂1,S,7⟩ ⟨A2,S,5⟩) **[printed p.338]** |
| 29 | ⟨D₁12, SOLVED, 8⟩ | 6 | (⟨D₁,S,8⟩ ⟨B1,S,7⟩ ⟨A2,S,5⟩) **[printed p.338]** |
| 30 | ⟨D₁, SOLVED, 8⟩ | 5 | (⟨DD₁,S,8⟩ ⟨B1,S,7⟩ ⟨A2,S,5⟩) |
| 31 | ⟨DD₁, SOLVED, 8⟩ | 6 | (⟨root,S,8⟩) |
| 32 | ⟨root, SOLVED, 8⟩ | 0 | () |

Rows 1–13: forward phase (the book compresses it to (⟨A1,LIVE⟩ ⟨B1,LIVE⟩ ⟨C1,LIVE⟩ ⟨D1,LIVE⟩), a state the literal algorithm never has). Row 17: C1 purged. Row 23: A1 (10) on top. Rows 24–25: A2 = 5. Rows 26–29: D₁2 = 8, D₂1 purged. Rows 30–32: root SOLVED, return **8**.

```
Fig 8.34 (final): root 8; DD₁ 8; D 11 (D12 = 11); D₁ 8 (D₁12 = 8)
leaves: A1 A2 B1 B2 E1 E2 F1 F2 C1 C2 D1 D2 D₁1 D₁2 D₂1 D₂2
values: 10  5  7  11 12  8  9  8  5  12 11 12  9   8   7  10
order:   1  8  2   -  -  -  -  -  3   -  4  5  6   9   7   -
```

**Tie rule (ours, from Pearl/Stockman; Wikipedia SSS* states it too):** among equal h, the node further **left** in the tree first. Reproduces all 9 printed lists (caption rule fails rows 23, 25, 28). Effect:

| Tree | AlphaBeta | SSS* leftmost | caption rule | FIFO |
|---|---|---|---|---|
| Fig 8.25 | 12 | 9 | 9 | 9 |
| Fig 8.26 | 8 | 8 | 12 | 15 |
| best-first | 7 | 7 | 7 | 8 |
| worst-first | 16 | 16 | 16 | 14 |
| Ex 16 | 16 | 12 | 12 | 13 |

No effect on the book's answer. 3000 random trees: leftmost never inspects a leaf AlphaBeta skips (caption rule: 503 trees, FIFO: 1581). Value identical under every rule.

**Properties.** Returns the minimax value; never more leaves than AlphaBeta (p. 334; needs leftmost ties); less order-sensitive (8 vs 8 flipped, 9 vs 12 book order; worst order 16 both); more memory (more bookkeeping, p. 334; ≈ b^(d/2) triples after the forward phase, our estimate); fixed horizon.

**Traps.** h is an upper bound, OPEN highest first. Leaves of the 4-ply tree are MAX nodes (cases 4/5, never the purge). New leaf: min(h, e) (D2 = 12 enters as 11). Purge removes all descendants (C1 is D's grandchild). Stop when ⟨root, SOLVED⟩ is removed. Use OPEN order, not the story.

**Check.** (1) OPEN = (⟨X,S,9⟩, ⟨Y,S,6⟩), X first child (MAX leaf) of a MIN node; next two steps? *Case 4: ⟨X's sibling, LIVE, 9⟩; case 3: e.g. e = 4 → (⟨Y,S,6⟩, ⟨sib,S,4⟩).* (2) Why Cons in case 4? *Same h as the removed maximum.* (3) Why is C1 purged only at row 17? *Only then is a SOLVED MIN child of D at the head.* (4) Leaves AB inspects but SSS* skips (Fig 8.25)? *B2, E1, E2.* (5) Leaf e = 15 with h = 11? *⟨leaf, SOLVED, 11⟩.*

## §8.2.4 B* (pp. 338–342)

- Berliner (Hitech). Selective, no fixed depth; stop when one move is distinctly best. Conditions: (1) stop when a clearly best alternative exists at the root (by comparison); (2) focus where most information towards stopping is gained.
- Probe searches; per node RealVal, OptVal (side on move), PessVal (side not on move), OptPrb.
- **TargetValue = (OptVal(2ndBest) + RealVal(Best)) / 2**. Prob = (OptVal − target)/(OptVal − RealVal); e.g. (250−100)/(250−20) = 0.652. MAX backs up the best child's probability, MIN the product.
- Fig 8.35/Table 8.1: A (100, 20), B (40, 18), C (25, 10); target 30; probabilities 0.875, 0.445 (formula: **0.4545**), 0.000. A expanded: D 20, E 60, F 80 → 0.875, 1, 1; product 0.875 to A. (Text "E, F, G"; figure labels C as "A", F as "D"; caption "Fig 8.34", "1997" → Fig 8.35, 1979.)
- SELECT (MAX forcer, optimistic at MAX levels, real at MIN levels, until a real value beats all siblings with probability > minAct = 0.15) / VERIFY (MIN forcer, target X − 1 with X = second-best real value; refuted → SELECT again).
- SSS*: best-first over a fixed horizon; B*: selective from the start, optimistic then pessimistic, stops when distinctly better (Fig 8.36).

**Check.** Real 40, Opt 120, target 60? *0.75.* MIN with 0.9, 0.8, 1.0? *0.72;* MAX with 0.4, 0.7? *0.7.*
### B* in full — *beyond the weekly syllabus*
- Intuition: a person stops when one move is clearly best, without its exact value. Each node carries a range: RealVal (probe), OptVal (good for side to move), PessVal (good for the other side). Our picture: each root move as an interval [real, optimistic].
- Linear model: real value ↦ probability 1, optimistic ↦ 0; OptPrb = (OptVal − target)/(OptVal − RealVal); 1 if RealVal ≥ target; 0 if OptVal ≤ target.

```
Fig 8.35 (labels as in Table 8.1)
                 [root]
        A(0.875, 20)   B(0.445*, 18)   C(0.000, 10)      * formula 0.4545
   D(20, 0.875)  E(60, 1.000)  F(80, 1.000)              children of A
```

| Step | Computation (re-run by script) |
|---|---|
| 1 | probes: A real 20 opt 100; B 18/40; C 10/25 |
| 2 | Best = A (real 20); 2ndBest = B (opt 40) |
| 3 | target = (40 + 20)/2 = 30 |
| 4 | A 0.875; B 0.4545 (printed 0.445); C 0 (25 < 30) |
| 5 | explore A |
| 6 | A's children inherit A's OptVal 100 as PessVal; probes D 20, E 60, F 80 |
| 7 | D 0.875, E 1, F 1 |
| 8 | A is MIN (AND-like): product 0.875 |

- Why midpoint target: separates the moves yet reachable. Why MAX = best child, MIN = product: MAX needs one child to succeed; the opponent picks any failing reply, so all must succeed.
- Stopping test on these numbers (our illustration): SELECT stops when A's real value beats the OptVal of every sibling with prob > minAct 0.15. B (0.4545) has opt 40 > 20 → continue (C ignored). If A's real rose above 40 → stop SELECT. VERIFY target = X − 1 = 18 − 1 = 17 (X = B's real value): if MIN can likely push A to 17, new SELECT; else play A.
- fn 13: Hitech's optimistic values use chess knowledge (checks, mate threats, captures).
- Properties: no fixed depth; does not compute the minimax value; quality depends on the bounds and the linear model; keeps an explicit tree; raising minAct narrows search.
- Khemani vs R&N: R&N barely cover B*; use the book's formulas.

**Extra check.** (3) Real 30, opt 90, target 50? target 95? (4) P (12, 60), Q (15, 30), R (5, 40): Best, 2ndBest, target? *Answers:* (3) 0.667; 0. (4) Best Q; 2ndBest P (opt 60); target 37.5.


## §8.3 Limitations; §8.3.1 Go (pp. 342–345)

- Evaluation ≈ perception; fails when options are materially similar and consequences lie beyond the horizon (endgames, deadlocks).
- **Zugzwang** (Fig 8.37): value depends on who moves. **Triangulation**: white king returns in 3 moves, Black in 2 → same position, Black to move.
- **Poisoned rook** (Fig 8.38): taking the rook breaks an impermeable pawn wall; Deep Thought II took it; humans reason with abstract representations.
- **Go**: 19×19 goban, 381 points, b > 350 for 30 moves, passing allowed; territory (Japanese: empty territory; Chinese: stones + territory); patterns and proverbs; "man vs self" (Chess man vs man, Backgammon man vs fate). (AlphaGo 2016 is after the book — not in the book.)
### Limitations in full — *beyond the weekly syllabus*
- Evaluation = perception; fails when options look alike but consequences lie beyond ply k, and in deadlocks (each side wants to pass), mostly in endgames.
- Fig 8.37 (our reading): Left: White K d4, P b4 c3 f4; Black K d6, P b5 d5 f5 — Black to move loses a pawn; White to move → draw. Right: White K d5, P b6 c5; Black K d7, P b7 — triangulation d5 → e5 → d4 → d5 (3 moves) vs Black's 2-move shuttle: W1, B1, W2, B2, W3 → same board, Black to move (odd vs even cycle).
- Poisoned rook (Fig 8.38, Seymour & Norwood 1993): pawn wall splits the board; White draws by shuffling; taking the offered rook (+500 now) opens the wall; loss is far beyond the horizon; Deep Thought II took it. fn 14: half a billion positions/move, 10–11 moves deep, singular extensions, a mate in 37. Humans: abstract representation (two regions, keep the wall).
- Go: 19×19 lines → **361** intersections (book prints 381); Black first; pass allowed; b > 350 for 30 moves; territory (Japanese: empty points; Chinese: stones + territory) + captures; evaluation hard (stones don't move, captures rare); patterns, proverbs (Kensaku 1966); Pinckard: Chess man vs man, Backgammon man vs fate, Go man vs self.
- Khemani vs R&N: R&N name the horizon effect, quiescence search, singular extensions; Khemani's remedy is knowledge/abstraction (§8.5).

**Traps.** Zugzwang = bad because you must move. The poisoned rook defeats any fixed-depth algorithm (evaluation + horizon). Go: huge b and hard evaluation.
**Check.** (1) Why can e(J) not separate the two Zugzwang cases? (2) Why 3 vs 2 moves? (3) Two reasons Go is hard. *Answers:* (1) same board; only the side to move differs. (2) odd vs even cycle flips the turn. (3) b > 350; evaluation hard.


## §8.4 Other games (pp. 345–364)

- No usual look-ahead tree: hidden information (Bridge, Scrabble), chance (Backgammon).
- **Bridge**: 52 cards (book: "fifty"); tricks, follow suit, trumps, ruff; BIDS ⟨1C … 7N⟩, PASS, DOUBLE, REDOUBLE; number = tricks − 6; declarer, dummy, defenders; bidding hardest (encoded information, deception); rules Balanced-hand, open-1-N (15–17), open-1-Major (12–21, 5+ cards). Declarer play: Minimax impossible; GIB Monte Carlo over double-dummy deals (~10^21 nodes each); finesse (A2 / QJ, works if K with LHO, 50%); "eight ever, nine never"; Tignum 2 HTN (Fig 8.39); champion Jack.
- **Scrabble**: 15×15, 100 tiles (98 + 2 blanks), rack 7, bingo 50; ~700 moves (8000 with two blanks); trie → DAWG (Fig 8.40), cross-checks (26-bit, Fig 8.41), anchors, left part + right part (Appel & Jacobson); GADDAG 5× size, 2× speed. Maven: normal game one-ply (rack leave learned by self-play, current score, board position negligible except triple-word squares, simulation); pre-endgame from 16 unseen tiles; endgame (bag empty) with B*.
- **Backgammon**: 24 points, 15 checkers, dice, blot, bar, bear off, gammon/backgammon, doubling die; 21 throws × ~20 moves ≈ 400. Neurogammon (supervised, 1989 Olympiad). TD-Gammon: self-play, TD(λ): w(t+1) − w(t) = α (Y(t+1) − Y(t)) Σ_{k=1..t} λ^(t−k) ∇_w Y(k); λ 0.7 then 0; 198 inputs, 40 hidden, 200,000 games; 1.0 features, 300,000; 2.0 selective 2-ply over 21 rolls, probability-weighted (non-doubles ×2) (Fig 8.43); 2.0/2.1 300,000/1.5 M games, top level 1992; 3.0 3-ply (441 nodes), 160 hidden, > 6 M games, 10–12 s/move. Rollouts; 4–1 opening changed to [13–9, 24–23]. Chinook champion 1994; Checkers solved 2007 (draw).
### Bridge in depth (§8.4.1) — *beyond the weekly syllabus*
1. 52 cards, 4 suits × 13 (2 < … < A); N–S vs E–W.
2. Trick: lead, clockwise, follow suit if possible; highest of led suit wins unless trumped; ruff = trump when void; winner leads.
3. Auction from dealer, clockwise: BIDS = <1C, 1D, 1H, 1S, 1N, 2C, …, 7S, 7N>; each bid higher; tricks = number + 6; PASS anytime; DOUBLE after an opponent's bid; REDOUBLE after an opponent's double; three passes end it.
4. Contract = last bid; declarer = first of that side to name the suit; left opponent leads; dummy face up, played by declarer; defenders.
5. Tournaments compare scores on the same deal (fn 32: luck cancelled).

| Our example auction | Legal? | Why |
|---|---|---|
| N 1H | yes | first bid |
| E 1S | yes | higher |
| S 1D | no | lower than 1S |
| S 2H | yes | higher |
| W DOUBLE | yes | opponent's bid |
| P P P | yes | ends: 2H doubled, 8 tricks, declarer North |

- Bidding: only the last bid counts, so earlier bids encode information (bidding systems, disclosed; fn 17 forgotten codes); games/slams premium; opponents eavesdrop, deceive, pre-empt bidding space; success known only after play → hardest part. Tasks: interpret others' bids; bid informatively / ask / settle; interfere without a costly contract.

```
// three of the book's sample bidding rules, in our own layout
FEATURE RULE  Balanced-hand
  when       no suit has fewer than 2 cards
    and      no suit has more than 4 cards
  conclude   the hand shape is "balanced"

BID RULE  open-1-N
  when       the hand shape is "balanced"
    and      the hand count is 15 to 17
    and      nobody has bid yet, and it is our turn to bid
  bid        1 no trump (1N)

BID RULE  open-1-Major
  when       it is our turn to bid, and nobody has bid yet
    and      the hand count is 12 to 21
    and      a major suit (spades or hearts) has 5 or more cards
    and      that major is the longest suit
  bid        1 of that major (1S or 1H)
```
*Adapted from the sample rules in Khemani §8.4.1, p. 348: same conditions and conclusions, our formatting and wording.*

Balanced shapes: 4-3-3-3, 4-4-3-2. Hand count = HCP A4 K3 Q2 J1 (not in book).

| Hand (♠ ♥ ♦ ♣) — our example, checked by script | Pts | Shape | Bid |
|---|---|---|---|
| KQ5 AJ4 K872 Q93 | 15 | balanced | 1N |
| AKJ72 Q4 K85 762 | 13 | 5-2-3-3 | 1S |
| AK KQJ5 K8762 Q9 | 18 | 2-4-5-2 | no rule fires |

- Declarer play: declarer sees own + dummy; defenders see own + dummy (defence harder). Hidden opponents' cards → tree cannot be generated → no Minimax.
- GIB (Ginsberg): Monte Carlo over double-dummy problems (all hands visible; ~10^21 nodes, so only likely moves generated):

```
// GIB's Monte Carlo idea as a procedure
1 for i ← 1 to N
2     deal the 26 unseen cards at random to the opponents,
3         keeping only deals consistent with bidding and play so far
4     for each candidate card c
5         score[c] ← score[c] + tricks won with c, solved double-dummy
6 return the c with the highest score
```
*Our pseudocode for GIB's Monte Carlo card play — follows Khemani §8.4.1, p. 349 (the book describes it in prose).*

Our numbers: finesse 10 9 10 9 10 (9.6), drop 9 9 9 9 10 (9.2), duck 9 8 9 9 9 (8.8) → finesse; making 3N (9 tricks): 5, 5, 4.

- Finesse (North A2, South QJ; South leads Q): West (LHO) has K → covers, A wins, J wins later (or West low: Q wins, A later): 2 tricks. East has K: Q loses to K, A later: 1 trick. Conditional plan, P = 13/26 = 50% (Monte Carlo 0.4999).
- Planner (Khemani 1989): combination plays → plans, pick most probable, hill-climbing refinement, store assumptions, replan when one fails. "Eight ever, nine never" = memory aid (finesse with 8 cards missing Q, drop with 9).
- Tignum 2 (Smith et al. 1996), HTN (Ch 7), inside BridgeBaron. Fig 8.39: Finesse(P,S) = And[LeadLow (North ♠2), Finesse(rest)]; Finesse(rest) = Or[EasyFinesse (East ♠3), BustedFinesse (East ♥3: no spade), StandardFinesse]; StandardFinesse = And[Two (East ♠3), Three (printed "North: Play ♠2", should be South's card), Four (Or: West ♠5 | West ♠Q)]. Opponent moves drawn as ovals. Ian Frank (1998): partial plans + proof planning. Champion then: Jack.

**Traps.** tricks = level + 6; C<D<H<S<N. Minimax fails because cards are hidden. Double dummy = all four hands visible. Finesse wins when K with LHO.
**Check.** (1) After LHO's 3D: 3C? 3H? X? XX? (2) 4S tricks? (3) balanced 16 pts? 14 pts six hearts? (4) GIB in two sentences. *Answers:* (1) no, yes, yes, no. (2) 10. (3) 1N; 1H. (4) sample consistent deals, solve each double-dummy per candidate, play the best average.

### Scrabble in depth (§8.4.2) — *beyond the weekly syllabus*
- Rules: 2 or 4 players, 15×15, 100 tiles (98 lettered 0–10 pts, 2 blanks), rack 7 hidden, crossword connection, dictionary (OSPD), hotspots ×2/×3 letter or word, bingo +50, refill from bag; end: bag empty and one player out / no moves; leftovers subtracted, out-player gains others'. Our example: PLATE with P on DL = 3×2+1+1+1+1 = 10.
- No tree: opponent's rack hidden (ply 2), own draws unknown (ply 3; unlike Bridge), ~700 moves (8000 with 2 blanks). Bag empty → complete information.
- Trie: root 26 children, after Q only U, prefix test. DAWG: merge identical continuations (suffixes). Our example (by script): {PAY, PAYING, PLAY, PLAYING}: trie 13 nodes, DAWG 8; Fig 8.40's 16 words: trie 44, minimal DAWG 24. Fig 8.40 also has CASH/CASHING (not in the list). DAWG = FSM; like Rete (Ch 6).
- Move generation (Appel & Jacobson 1988): cross-checks (26-bit vector per square; Fig 8.41: P above LATE → PLATE, R below → LATER; our example with dictionary {LATE, PLATE, SLATE, ELATE, LATER, LATEX, PLATES}: above {E,P,S}, below {R,X}); anchors (empty squares next to letters); one row at a time; left part (possibly empty / on board / from rack) then right part along DAWG edges with rack letters and cross-checks.

| Our example: board T, rack O E N A | Result |
|---|---|
| T→O | TO |
| T→O→E | TOE |
| T→O→N→E | TONE |
| T→E→A / T→E→N | TEA, TEN |
| T→A | pruned (no edge) |

- GADDAG (Gordon 1994): start at any letter, go left reversed, then right; our example: CARE → C◇ARE, AC◇RE, RAC◇E, ERAC; ≈5× bigger, ≈2× faster.
- Maven (Sheppard 2002): (1) normal game: one-ply, evaluation = rack leave (learned by self-play: single tiles, duplicates, vowel–consonant mixes vs future score difference) + current score + board position (≈ nothing, board is shared; except triple-word openings: table of letter combinations) + simulation (Monte Carlo, like GIB and rollouts); (2) pre-endgame from 16 unseen tiles (7 rack + 9 bag): guesses, fishing (fn 27: 12 E's in 100 ≈ 1 in 8); (3) endgame (bag empty): complete information, B*. Inference Player (Richards & Amir 2007, on Quackle): infers opponent's rack from what was not played (principle of restricted choice).

**Traps.** One-ply in the normal game; board position matters only near triple-word squares; B* in the endgame; GADDAG 5× size, 2× speed.
**Check.** (1) Two reasons no 3-ply tree. (2) Trie vs DAWG. (3) Cross-check storage. (4) Why board position ≈ 0? *Answers:* (1) hidden rack; unknown draws. (2) DAWG also merges suffixes. (3) 26-bit vector per square. (4) shared board.

### Backgammon in depth (§8.4.3) — *beyond the weekly syllabus*
- Context: Berliner 1980; Chinook champion 1994; Checkers solved (draw) 2007; self-play learning in Samuel and Backgammon; Chausar/Pachisi (fn 29), Mahabharata dice game (fn 30).
- Rules (Fig 8.42): 24 points, 15 checkers each (Black: 2 on 24, 5 on 13, 3 on 8, 5 on 6); opposite directions; roll two dice (4-1: one checker 4, one 1); doubles → 4 moves; open point = ≤ 1 opposing checker; blot hit → bar, must re-enter; bear off from home; gammon / backgammon; doubling die 2–64. Dice "randomly prune" the branching.
- No Minimax: opponent's throw unknown; 21 distinct throws (6 doubles + 15 non-doubles), ~20 moves each → b ≈ 400. P(non-double) = 2/36, P(double) = 1/36; 15·2 + 6 = 36.
- Neurogammon (Tesauro & Sejnowski 1989): feed-forward net (Fig 4.20), inputs = board + expert features + position after move, output move value in [−100, 100], backprop on expert games = supervised; won 1989 Computer Olympiad.
- TD-Gammon: self-play (300,000 games), credit assignment, afterstates; Y[t] has 4 components (White/Black × win/gammon). TD(λ):

```
w(t+1) − w(t) = α (Y(t+1) − Y(t)) Σ_{k=1..t} λ^(t−k) ∇_w Y(k)
α learning rate; Y(t+1) − Y(t) temporal difference; ∇_w Y(k) gradient; λ^(t−k) decay
λ = 1: all earlier moves; λ = 0: only the latest. Tesauro: 0.7, later 0.
```

| Our example: linear Y = w·x, α 0.1, λ 0.7, w (0.5, 0.5) (checked by script) | |
|---|---|
| x1 (1,0) Y 0.5; x2 (1,1) Y 1.0; x3 (0,1) Y 0.5; win Y4 = 1 | |
| δ = 1 − 0.5 = 0.5; Σ = 0.49·x1 + 0.7·x2 + x3 = (1.19, 1.70) | |
| Δw = 0.1·0.5·(1.19, 1.70) = (0.0595, 0.085); λ=0 → (0,1); λ=1 → (2,2) | |

| Version | Net | Games | Search | Result |
|---|---|---|---|---|
| first | raw board, 198 inputs, 40 hidden | 200,000 | 1-ply | ≈ Neurogammon |
| 1.0 | + Neurogammon features | 300,000 | 1-ply | much better |
| 2.0 / 2.1 | | 300,000 / 1.5 M | selective 2-ply | best humans (1992) |
| 3.0 | 160 hidden | > 6 M | 3-ply, 441 nodes | 10–12 s/move, 400 MHz P-II (1998) |

- 2-ply (Fig 8.43): prune ply-1 moves; for each kept S, for each of 21 throws the opponent's best 1-ply move; probability-weighted average (non-doubles ×2) → back up; play the best. Our example: S1 (0.6 non-doubles, 0.3 doubles) = (30·0.6 + 6·0.3)/36 = 0.55; S2 (0.5, 0.6) = 0.517 → S1.
- Rollouts: play many continuations with random dice, average → standard evaluation method; same idea as GIB and Maven simulation. TD failed in Scrabble (local optima); dice give coverage in Backgammon.
- Supervised (Neurogammon, copies experts) vs TD-Gammon (book: "unsupervised"; also called reinforcement learning). Opening 4-1: experts [13–9, 6–5] → TD-Gammon [13–9, 24–23], confirmed by rollouts.
- Khemani vs R&N: R&N use chance nodes / expectiminimax; Khemani says probability-weighted average.

**Traps.** 21 throws, but non-doubles weigh 2/36. b ≈ 400. Neurogammon supervised; TD-Gammon self-play TD(λ). 441 = 21².
**Check.** (1) Why 21; P(6-5), P(6-6)? (2) 0.4 non-doubles, 0.8 doubles → backed up? (3) λ = 0? (4) Rollout? *Answers:* (1) 6 + 15; 1/18; 1/36. (2) (12 + 4.8)/36 ≈ 0.467. (3) only the latest prediction is nudged towards the next. (4) average of many random-dice playouts.


## §8.5 Beyond search; §8.6 Discussion (pp. 364–367)

- Pic123 (take 1–3, last coin loses): a state with 1 + 4n coins is unsafe; every other state is safe. Hand the opponent 1 + 4n (take 4 − k after they take k). Constant time vs a depth-400 tree. Checked by brute force to 40.
- Endgame knowledge (K+R mates etc.), triangulation, Yose; knowledge fast but incomplete; integrate search + knowledge (open problem).
- Discussion: Checkers solved; Chess beaten; Go not (2013); Scrabble/Backgammon superhuman with learning; Bridge still hard.
- Backward labelling = minimax with W/L on coin counts: 1 unsafe; 2, 3, 4 safe (leave 1); 5 unsafe (all moves give safe); 6, 7, 8 safe; 9 unsafe … (brute force to 40: 1, 5, …, 37).
- Fig 8.44: circles = unsafe (9, 5, 1), boxes = safe (8, 7, 6; 4, 3, 2); MIN's arrows all drawn, MAX's one arrow (3, 2, 1) back to the next unsafe state; top: 5 + 4n → 4/3/2 + 4n → 1 + 4n. A winning strategy.
- 400 coins: depth up to 400 (~200 average), b = 3; rule = one division. Knowledge narrow; recognising applicability is pattern recognition.
- §8.6 points: ideal lab; Checkers solved 2007 (draw); Chess/Checkers beaten, Go not (2013); Scrabble & Backgammon superhuman via learning; Backgammon and Othello programs changed human play; Bridge: multi-player, two-stage, communication, inference, probability; *Artificial Intelligence* 134(1–2), 2002.

**Traps.** Last coin loses; unsafe 1 + 4n. **Check.** (1) 23 coins? (2) 17 coins? (3) Why "incomplete"? *Answers:* (1) take 2 (leave 21). (2) unsafe: you lose to a perfect opponent. (3) knowledge covers only its own situations.


---

## The chapter in one page

1. Two-person, zero-sum, complete-information, alternate, deterministic; values from MAX's side.
2. Minimax rule; strategy = one at MAX, all at MIN, value = min leaf; And-Or but too big.
3. k-ply search + evaluation (material + position), one search per move (PN/2).
4. Minimax: b^k leaves. AlphaBeta: window, α cutoff at MIN, β cutoff at MAX; 12 vs 8 leaves by order; best ≈ b^(d/2) (ours).
5. SSS*: triples ⟨J, LIVE/SOLVED, h⟩, upper bounds, OPEN highest first, six cases; 9 leaves; ≤ AlphaBeta with leftmost ties; more memory.
6. B*: selective, probes, target/probabilities, SELECT/VERIFY.
7. Limits: horizon, Zugzwang, poisoned rook, Go. Other games: sampling, planning, learning. Pic123: knowledge beats search.

## Properties table

| Algorithm | Order | Returns | Leaves | Memory |
|---|---|---|---|---|
| Minimax | DFS left→right, depth k | exact minimax | b^k | one path |
| AlphaBeta | DFS + cutoffs | same root value (interior may be bounds) | 12 / 8 on the example; best b^⌈d/2⌉+b^⌊d/2⌋−1 (ours), worst b^k | one path |
| SSS* | best-first over clusters, fixed depth | minimax value | ≤ AlphaBeta (9 on the example) | OPEN of partial strategies |
| B* | selective, SELECT/VERIFY | a distinctly best move | data dependent (minAct) | Opt/Real/Pess/Prob per node |
| AO* / full solve | whole tree | game value | all | — |

## Khemani vs Russell & Norvig

| Topic | Khemani | R&N style |
|---|---|---|
| Cutoff names | α at MIN nodes, β at MAX nodes | unnamed |
| Cutoff return | bound (fail-hard) | v |
| Best case | none | O(b^(m/2)) |
| Best-first | SSS*, B* | not covered |
| Horizon | informal | horizon effect, quiescence |
| Chance | TD-Gammon 2-ply average | expectiminimax |

## Misprints and doubtful readings

Each checked on the page and, where it is a number, by script. Our pseudocode already uses the corrected readings.

| Page | Printed | Meant | Status |
|---|---|---|---|
| 316 | 35^50 ≈ 10^120 | 35^50 ≈ 1.6×10^77 (10^120 = Shannon) | derived by script (arithmetic) |
| 321/323/328 | Ex "5", "6", "6 and 9", "8" | Ex 7, 8, 8 and 9, 12/13 | verified on the page |
| 323 | Fig 8.20 "−Large"; "does have any scope" | +Large; "does not" | verified on the page |
| 324/327 | a, b; "AlfBeta" | α, β; AlphaBeta | verified on the page |
| 324 | "seven successors of A" | eight | verified on the page |
| 325 | Fig 8.22 C = X on right edge | symmetric to B; centre not drawn | verified on the page (our reading; less certain) |
| 326 | Fig 8.24: "j-th child" in a comment; "Intially" | i-th; Initially | verified on the page |
| 328 | Fig 8.26 "Beta cutoff" at the right MIN node | α cutoff | verified on the page |
| 328 | cutoffs "up to eight" | 8 leaves pruned | verified on the page |
| 332–334 | story refines D₁2 before A | A2 (8th) before D₁2 (9th) | verified on the page |
| 332 | "above figure" | Fig 8.30 (printed after) | verified on the page |
| 336 | no line 19; J*1, J0*j+1 | child notation | verified on the page |
| 336–337 | caption tie rule vs printed ⟨B1,7⟩ before ⟨D₂1,7⟩ | leftmost-first | verified on the page |
| 336 | four LIVE leaves at once | simplification | verified on the page |
| 337 | D's "siblings" (C1) removed | all successors of D | verified on the page |
| 340 | 0.445; "E, F and G"; figure "A"/"D" | 0.4545; D, E, F; C, F | verified on the page |
| 340 | Table caption "Fig 8.34", "1997" | Fig 8.35, 1979 | verified on the page |
| 345 | "fifty cards"; "into the feature" | 52; future | verified on the page |
| 368 | Ex 4 "Figure 8.6" | Figs 8.5/8.7 tree | verified on the page |
| 344 | "381 intersections" | 361 (19×19) | derived by script (arithmetic) |
| 352 | Fig 8.39 node Three: "North: Play ♠2" | third card is South's (♠J presumably) | verified on the page (our reading; less certain) |
| 354 | Fig 8.40 list of 16 words | graph also has CASH, CASHING; not strictly minimal | verified on the page |
| 361 | "(Werber, 1994)" | Werbos (1994) | verified on the page (our reading; less certain) |


## Exercises guide (answers marked derived are ours; exercise texts are not reproduced)

1. **Undercut** — simultaneous game; write the 5×5 table; no safe pure choice → mixed strategy.
2. **Price war** — payoff matrix; non-zero-sum; Prisoner's-Dilemma shape.
3. **gnew** — hypergame paradox: player 1 may choose gnew itself → infinite play.
4. **One leaf → draw** — *derived:* change the 2nd (or 3rd) child of the middle MIN node (a W leaf) to D (or L): middle MIN = D, root = D.
5. **Size of N&C tree** — *derived:* 255,168 complete games (X 131,184, O 77,904, draws 46,080), 549,946 nodes; crude bound 9! = 362,880.
6. **Does knowing a strategy predict every move?** — in principle yes (deterministic strategy), in practice no (size, randomisation).
7. **Depth in Minimax** — *derived:*

```
Minimax(j, k)                           // k = plies still to search
 1 if Terminal(j, k) then return e(j)
 2 CV ← Minimax(j_1, k − 1)
 3 for i ← 2 to b
 4     v ← Minimax(j_i, k − 1)
 5     if j is a MAX node then CV ← Max(CV, v) else CV ← Min(CV, v)
 6 return CV

Terminal(j, k)
 7 return (k = 0) or (j is a won, lost or drawn position) or (j has no moves)
```
*Our pseudocode (derived; not in the book): our Minimax with a depth counter, as Exercise 7 (p. 368) asks. Call it as Minimax(root, k).*

8. **Store two-ply moves** — record depth-2 values for the next search's ordering.
9. **Order AlphaBeta with them** — MAX descending, MIN ascending.
10. **α1 < α2 < … < V(J) < … < β2 < β1** — useful bounds tighten going down; a crossing empties the window.
11. **Inferior to Minimax?** — no.
12. **No-cutoff tree** — *derived:* 12 8 9 8 | 10 5 11 7 | 12 5 12 11 | 10 7 9 8 (16 leaves); reversed 8 9 7 10 | 11 12 5 12 | 7 11 5 10 | 8 9 8 12 → 7 leaves.
13. **0/1 leaves, no cutoffs** — *derived:* 18 such trees, e.g. 0 0 1 1 | 0 0 1 0 | 1 0 1 1 | 1 0 1 0 (Fig 8.24 cuts on equality).
14. **Fig 8.45** — tree: M1 → X1[(15,16),(14,13)], X2[(12,16,18)]; M2 → X3[(11,16,14),(18)], X4[(15,13,16)]; M3 → X5[(16),(14,13,10)], X6[(14,15)], X7[(16,15),(17,13,15)]. *Derived:* α cut 13 (X1, α = 15); α cut 16, 14 (X3, root α = 12, deep); α cut 13, 10 (X5, α = 16); β cut at X7 (α = 14 ≥ β = 14), (17, 13, 15) skipped. M1 12, M2 13, M3 14; root **14**, third move; **17** leaves.
15. **Minimax same move?** — yes (M1 12, M2 13, M3 14).
16. **Fig 8.46 SSS*** — tree: P1 → Q1[A45 B78 C95], Q2[(D90 E85),(F80 G81)]; P2 → Q3[(H70 I60 J70),(K40 L30)], Q4[(M65 N85)], Q5[(O77 P70),(Q35 R20)]; P3 → Q6[(S65 T30 U75),(V20 W30 X40)]. *Derived (leftmost ties):* first wave A45, H70, K40, S65, V20 → OPEN (H70 S65 A45 K40 V20); I → 60; T → 30; J → 60, MIN(HIJ) solved 60, Q3 solved, K purged; Q4: M 60, N 60, solved; Q5: O 60, P 60, MIN(OP) solved, Q5 solved, Q/R purged; P2 solved 60; root solved, A/T/V purged. **Order A H K S V I T J M N O P (12 leaves), value 60, move P2.** AlphaBeta: 16 leaves. FIFO ties: also Q (13).
17. **SSS* vs AO*** — both best-first over And-Or partial solutions; AO* minimises with lower bounds and summing And nodes, SSS* maximises with upper bounds and min at And nodes; fixed-depth tree with e(J).
18. **Chess tree finite?** — positions finite; repetition makes paths infinite unless repetition / fifty-move rules end the game.
19. **XY combined piece** — look for a symmetry or fortress argument; footnote 34.

## Web resources

- NPTEL 106106226: https://nptel.ac.in/courses/106106226
- https://en.wikipedia.org/wiki/Minimax · https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning · https://en.wikipedia.org/wiki/SSS* · https://en.wikipedia.org/wiki/B* · https://en.wikipedia.org/wiki/TD-Gammon
- Earlier weeks: [Weeks 5–6 notes (A*)](../weeks-05-06-optimal-paths.html) · [Pseudocode Toolkit](../toolkit.html)

## Glossary

Ply · horizon · evaluation function · minimax value · strategy (one at MAX, all at MIN) · cluster · α node/value (MAX, lower bound) · β node/value (MIN, upper bound) · α cutoff (at a MIN node) · β cutoff (at a MAX node) · LIVE/SOLVED · Zugzwang · triangulation · probe search · double dummy · finesse · DAWG/GADDAG · rack leave · TD(λ) · rollout.
Normal/extensive form · information set · Nash equilibrium · Pareto optimal · zero/negative/positive sum · probe search · RealVal/OptVal/PessVal/OptPrb · minAct · SELECT/VERIFY, forcer · singular extensions · trick, follow suit, trump, ruff · contract, declarer, dummy, defenders · double dummy · GIB Monte Carlo · HTN · rack, rack leave, bingo · trie, DAWG, GADDAG · cross-check, anchor · fishing · restricted choice · blot, bar, bear off, gammon · supervised vs TD learning · credit assignment · probability-weighted average · Pic123 safe/unsafe.

---

Unofficial study notes. Algorithms are presented in our own words; figure, section and page references point to the book so you can read along. Found a mistake? Open an issue at https://github.com/LeeJSC/ai-search-methods-notes/issues
