# Week 8: Planning — study notes (Khemani Ch 7, pp. 257–305)

*Covers every page, pp. 257–305, incl. footnotes 1–15. Sections marked **[beyond the weekly syllabus]** (§7.5.1–§7.7) are in the book but not named in the week's syllabus.*

Printable companion to the interactive page [week-08-planning.html](../week-08-planning.html). Page numbers (p. N) are those of the digital edition; if your printed copy is offset, go by the section and figure numbers. "[ours]" = our addition, not from the book. "[derived]" = worked out and checked by script, not printed in the book. All pseudocode is our own, written to follow the book's figures in logic; walkthroughs give the book's line numbers where that helps.

**Thesis.** Planning is search where a state is a *set of facts* and every action says exactly which facts it needs, adds and deletes. With explicit actions you can search forward from the start, backward from the goal, or in the space of partial plans.

---

## 0. The story so far

- Ch 2–5 searched through an opaque `moveGen(state)`: the search never looked inside a move, so it could not tell which move had to do with the goal.
- **New idea:** a state is a set of facts (`on(A,B)`, `clear(C)`, …); an action has a **precondition list, add list, delete list**. Consequences: one operator covers many states; you can reason *backward* (only actions that add a goal fact can be last); goals can be *partial* descriptions.
- Route of the chapter: forward over states (§7.2, correct but aimless) → backward over goal sets (§7.3, focused, but sets may not be states) → Goal Stack Planning (§7.4, linear, beaten by Sussman's anomaly) → search over partial plans (§7.5, least commitment, interleaves subgoals) → MEA, NOAH, HTN, unified framework (§7.5.1–§7.6).
- [ours] Planning is still search: plan = path, state = node, action = edge. What changes is that nodes have structure and edges have readable labels.

## 0½. Reading this chapter's pseudocode

| As written | Meaning | Example |
|---|---|---|
| `x ← e` | assignment | `plan ← ()` |
| `( )` | empty list / empty plan | `Plan = ( )` |
| `{ … }` | set of facts (no order, no duplicates) | `{clear(A), armempty}` |
| `A ∪ B`, `A ∩ B` | union, intersection | `{a,b} ∪ {b,c} = {a,b,c}`; `{a,b} ∩ {b,c} = {b}` |
| `A − B` = `A \ B` | set difference | `{a,b,c} − {b} = {a,c}` |
| `∈`, `∉` | member / not member | `clear(C) ∈ S` |
| `G ⊆ S` (book also prints ⊂) | every member of G is in S ("S satisfies G") | |
| `φ` | empty set | `g ∩ effects⁻(a) = φ` |
| `∧` | conjunction = a set of facts | `holding(X) ∧ clear(Y)` |
| `effects(a)`, `effects⁺(a)`, `effects⁻(a)` | all effects; add list; delete list | |
| `Progress(a, S)` | `(S − effects⁻(a)) ∪ effects⁺(a)` | §7.2 |
| `Regress(a, G)` | `(G − effects(a)) ∪ preconditions(a)` | §7.3 |
| `Satisfies(S, G)` | `G ⊆ S` | |
| `Empty(L)` | is L empty? | |
| `Head(L)`, `Tail(L)` | first element; rest | `Head((a1 a2 a3)) = a1` |
| `Cons(x, L)` | put x in front of L | `Cons(a,(b c)) = (a b c)` |
| `List(x, y)` | two-element list (the book builds BSSP nodes with it) | |
| `Goal(n)`, `Plan(n)` | first / second member of a BSSP node | |
| `Consistent(G)` | can G be part of a state? must never reject a consistent G | |
| `ValidPlan(plan,S,G)` | progress S through plan; TRUE iff each action applies and G holds at the end | Fig 7.7 |
| empty stack, `Push`, `Pop` | stack, LIFO; Pop removes and returns the top | |
| `PushSet(Set, Stack)` | push the conjunct, then each member (last pushed = tackled first) | |
| `(plan · x)` | append x at the END | `((a b) · c) = (a b c)` |
| `CHOOSE` | nondeterministic choice = backtracking point (fn 11) | |
| `PlanProgress(plan,S)` | Progress over each action in turn | Fig 7.12 |
| `(Ai ≺ Aj)` | ordering link | `(A0 ≺ A∞)` |
| `(Ai, P, Aj)` | causal link: Ai produces P for Aj | |
| `?X` | unknown block (fn 8) | `stack(B, ?X)` |
| `OpenGoals(π)`, `Threats(π)`, `Resolve(f,π)`, `Refine(r,π)` | PSP's flaw sets, resolvers, refinement | PSP lines 1, 5, 9 |
| `First(n)`, `Second(n)` | members of a pair (our FSSP sketch: state, plan) | `First((S0 ())) = S0` |
| `Append(open, (x))` | add at the END of OPEN: queue, BFS (our FSSP sketch) | `Append((a b),(c)) = (a b c)` |
| `MATCH(S, G)` | MEA: the differences between two descriptions (p. 288) | Hanoi start: {D3, D2, D1} |

Toolkit (on this site): [toolkit.html#sets](../toolkit.html#sets) (sets, Progress, Regress, Satisfies), and the anchors #op-head, #op-tail, #op-cons, #op-append, #op-push, #op-pop, #stack-queue, #recursion, #op-other on the same page.

## Sets in ten minutes

- **Progression:** `s' = (s \ del(a)) ∪ add(a)` — erase the delete list, then write in the add list.
  Example: s = {ontable(A), ontable(B), clear(A), clear(B), armempty}, a = pickup(B): s \ del = {ontable(A), clear(A), clear(B)}; s' = {ontable(A), clear(A), clear(B), holding(B)}. clear(B) survives (pickup never deletes it).
- **Relevance:** `g ∩ add(a) ≠ φ` and `g ∩ del(a) = φ`. **Regression:** `g' = (g \ add(a)) ∪ pre(a)`.
  Example: g = {on(A,B), on(B,C)}, a = stack(A,B) (add {on(A,B), clear(A), armempty}, del {holding(A), clear(B)}): relevant; g' = {on(B,C), holding(A), clear(B)}.
- [ours] Progression maps complete states to complete states; regression maps partial descriptions to partial descriptions. That asymmetry is §7.3.

## Intro (pp. 257–259)

- Agent perceives and acts (Fig 7.1). "Planning is the reasoning side of acting" (Ghallab et al. 2004; p. 257).
- Objectives: hard constraints vs soft constraints / preferences.
- Simplest planning: static domain, complete information, instantaneous actions, deterministic actions. Relaxing any makes planning harder.
- Explicit actions (not a moveGen) allow richer domains (durations) and non-graph-search methods.
- **Projection** (simulate actions in a mental model; classical planning) vs **memory-based planning** (reuse past plans, Ch 15).
- **PDDL** (McDermott 1998): domain (predicates, action schemas) + problem (init, goal; fn 1). More expressive PDDLs: Fox & Long 2003, Edelkamp 2004, Gerevini & Long 2005. Even STRIPS domains are hard (Gupta & Nau 1992).
- **Fig 7.1** (p. 257): Domain ⇄ Agent (Act / Perceive arrows), Objectives cloud; "other events" make a domain dynamic.
- **Mental model:** perception = sensing + assessing; a sophisticated agent builds an internal model of the world and plans on it (needs a representation of the world and of its own actions).
- **Levels of detail:** a problem can be posed at varying detail; more detail = more computation (returns in ABSTRIPS/NOAH/HTN).
- The four assumptions mean: agent knows the world completely, is the only agent of change (while planning and executing), no notion of time (only sequencing), knows the world after each action.
- **Memory-based planning:** reuse solutions to familiar problems; new problems need first-principles projection; an efficient agent keeps learning (Ch 15).
- **PDDL is FOL-based** (Ch 12): domain = vocabulary + action schemas; problem = state + goal in that vocabulary; complexity grows with the PDDL's expressiveness. STRIPS-level hardness is expected because planning is search.

*Check:* (1) Four assumptions and what each lets you ignore? (2) "At the airport by 6 pm" vs "window seat if possible"? (3) Projection vs memory-based; which does Ch 7 use? (4) Why separate domain and problem in PDDL?
*Answers:* (1) static (other agents), complete info (unknown facts), instantaneous (time), deterministic (uncertain results / monitoring). (2) hard constraint; soft constraint / preference. (3) simulate vs reuse; projection. (4) one domain-independent planner takes any domain + problem as input.

## §7.1 The STRIPS domain (pp. 259–263)

- Plan = set of actions, usually a sequence, sometimes a partial order (any linearization works, or parallel actions).
- Operator = pattern-matching state transformer (like a production rule, Ch 6); action = instance of an operator. STRIPS: Fikes 1971 (fn 2: probably Stanford Research Institute Problem Solver).
- Blocks world: labelled blocks on blocks or an unlimited table; one-armed robot; qualitative, at most one block on another.
- **Fig 7.2:** given state A/B, C/D/E, F/G/H/I, J, K/L/M/N/O, P/Q (top/…/bottom); goal on(G,A) ∧ on(B,J). Given state complete, goal incomplete.
- Predicates: `on(X,Y)` X is on Y; `ontable(X)`; `clear(X)` no block on X; `holding(X)`; `armempty` (AE).
- **Fluents** change truth over time. Logic cannot withdraw assertions → time stamps → must re-assert unchanged facts each step: the **Frame Problem** (McCarthy 1969); fix in logic: frame axioms (Ch 10); fn 3 Yale Shooting Problem. (Hanks & McDermott: is a gun loaded earlier still loaded when fired later?). Fn 2: the name STRIPS is now part of planning vocabulary.
- **STRIPS: make all change explicit** (cartoon animator: copy frame, erase some strokes, add some). P: Precondition list; A: Add list; D: Delete list.

| Operator | P: needs | A: adds | D: deletes | In words |
|---|---|---|---|---|
| **PICKUP(X)** | {ontable(X), clear(X), armempty} | {holding(X)} | {ontable(X), armempty} | lift a free block off the table |
| **PUTDOWN(X)** | {holding(X)} | {ontable(X), armempty} | {holding(X)} | put the held block on the table |
| **UNSTACK(X, Y)** | {on(X, Y), clear(X), armempty} | {holding(X), clear(Y)} | {on(X, Y), armempty} | lift a free block off Y, which becomes clear |
| **STACK(X, Y)** | {holding(X), clear(Y)} | {on(X, Y), clear(X), armempty} | {holding(X), clear(Y)} | put the held block on a free block Y |

*The four operators of pp. 261–262 (§7.1) in our layout; each list is a set, exactly the book's.*

- **Quirk (p. 262):** PICKUP and UNSTACK do **not delete clear(X)** (printed "either with STACK or PICKUP": means UNSTACK). Held blocks stay clear in every trace. [ours] consequences: need X ≠ Y in grounding (else stack(F,F) looks applicable); in the POP example unstack(B,C) never threatens (A0, clear(B), stack(A,B)); under the "held block is not clear" convention the Fig 7.19 point has 4 threats instead of 3 (script).
- **Box 7.1 (PDDL 3.0, typed), adapted:** same predicates, preconditions and effects as the book, in our layout (PDDL comments start with `;`):

```
;; Blocks-world domain. Adapted from Khemani Box 7.1 (pp. 262-263):
;; same predicates, preconditions and effects; our layout and comments.
(define (domain Blocks)
  (:requirements :typing)
  (:types block)
  (:predicates
    (on ?x - block ?y - block)    ; ?x sits directly on ?y
    (onTable ?x - block)          ; ?x sits on the table
    (clear ?x - block)            ; nothing sits on ?x
    (holding ?x - block)          ; the arm holds ?x
    (armempty))                   ; the arm holds nothing

  (:action pickup                 ; table -> arm
    :parameters (?x - block)
    :precondition (and (clear ?x) (onTable ?x) (armempty))
    :effect (and (holding ?x)
                 (not (onTable ?x)) (not (armempty))))

  (:action putdown                ; arm -> table
    :parameters (?x - block)
    :precondition (holding ?x)
    :effect (and (onTable ?x) (armempty)
                 (not (holding ?x))))

  (:action stack                  ; arm -> on top of ?y
    :parameters (?x - block ?y - block)
    :precondition (and (holding ?x) (clear ?y))
    :effect (and (on ?x ?y) (armempty)
                 (not (holding ?x)) (not (clear ?y))))

  (:action unstack                ; top of ?y -> arm
    :parameters (?x - block ?y - block)
    :precondition (and (on ?x ?y) (clear ?x) (armempty))
    :effect (and (holding ?x) (clear ?y)
                 (not (on ?x ?y)) (not (armempty)))))
```

- Definition (p. 262): S *satisfies* G iff G ⊆ S (the book prints ⊂; read ⊆).

**Traps:** pickup(B) deletes ontable(B), armempty, adds holding(B); clear(B) stays. UNSTACK adds clear(Y), not clear(X). STACK(X,Y) deletes clear(Y), holding(X); adds on(X,Y), clear(X), armempty.

**Check yourself:** (1) S = {ontable(A), ontable(B), on(C,A), clear(B), clear(C), armempty}; apply unstack(C,A). (2) Why is the frame problem not a problem for STRIPS? (3) Is stack(B,C) applicable after (1)?

*Answers:* (1) {ontable(A), ontable(B), clear(B), clear(C), holding(C), clear(A)}. (2) Unlisted facts are carried over by the set difference. (3) No: holding(B) is false.

## §7.2 Forward state space planning (pp. 263–265)

- FSSP = any Ch 2–5 search from the given state, using applicable actions as moveGen, until a state satisfies the goal.
- **Box 7.2** (Fig 7.3 problem = Sussman's anomaly), adapted:

```
;; Sussman's problem (Fig 7.3). Adapted from Khemani Box 7.2 (pp. 263-264).
(define (problem blocksProblem1)
  (:domain Blocks)
  (:objects A B C - block)
  (:init (onTable A) (onTable B) (on C A)   ; C sits on A, B stands alone
         (clear B) (clear C) (armempty))
  (:goal (and (on A B) (on B C))))          ; the tower A on B on C
```

- **Progression (p. 264):** `S' ← {S − effects⁻(a)} ∪ effects⁺(a)`; function `progress(A, S)`.
- **Fig 7.4** (verified by script): from the Fig 7.2 state the applicable actions are Unstack(A,B), Unstack(C,D), Unstack(F,G), Pickup(J), Unstack(K,L), Unstack(P,Q) (6). After Unstack(F,G): Putdown(F), Stack(F,A), Stack(F,C), Stack(F,G), Stack(F,J), Stack(F,K), Stack(F,P) (7).
- **Properties:** sound (closed over the state space, p. 268); completeness/optimality as the search used [derived]; huge space, high branching, no sense of direction.

**FSSP as an algorithm [ours; the book gives no pseudocode]:**
```
FSSP(givenState, givenGoal, actions)   // our sketch: breadth-first version
 1  open ← ((givenState, ()))                     // a node is a (state, plan) pair
 2  closed ← ()
 3  while not Empty(open)
 4    do node ← Head(open); open ← Tail(open)
 5       state ← First(node); plan ← Second(node)
 6       if Satisfies(state, givenGoal) then return plan
 7       closed ← Cons(state, closed)
 8       for each action a ∈ actions
 9         do if Preconditions(a) ⊆ state         // applicable: this is moveGen
10              then s′ ← Progress(a, state)      // (state − del) ∪ add
11                   if s′ not in closed and not in open
12                     then open ← Append(open, ((s′, (plan · a))))  // queue
13  return "No plan found"
```
*Our pseudocode for FSSP — the book gives none; it follows §7.2 (pp. 263–265).*

Walkthrough: (state, plan) nodes replace parent links; goal test G ⊆ state on pick; lines 8–10 = moveGen made explicit (only real states ever on OPEN → sound); line 11 loop check; Append = queue = BFS (Cons would be DFS); plan grows at its end (first action found first).

**BFS-FSSP on Sussman (Fig 7.3) [our trace, script]** — towers bottom→top, "|" separates towers:

| Depth | States first reached | # |
|---|---|---|
| 0 | AC \| B | 1 |
| 1 | AC + hold B; A \| B + hold C | 2 |
| 2 | ACB; A \| B \| C; A \| BC | 3 |
| 3 | B \| C + hold A; A \| C + hold B; BC + hold A | 3 |
| 4 | BA \| C; B \| CA; AB \| C; A \| CB; BCA | 5 |
| 5 | BA + hold C; CA + hold B; AB + hold C; CB + hold A | 4 |
| 6 | BAC; CAB; ABC; **CBA = goal** | 4 |

The goal is the 22nd (last) state removed: BFS visits all 22 states. Plan: unstack(C,A), putdown(C), pickup(B), stack(B,C), pickup(A), stack(A,B) (optimal, 6). Fig 7.6 problem: pickup(B), stack(B,C), pickup(A), stack(A,B) after 20 states. State counts with one arm: 2 blocks 5, 3 blocks 22, 4 blocks 125 [script].

**Traps:** goal test G ⊆ state; count pickups (clear blocks on table) + unstacks (clear blocks on blocks); "sound but undirected" = FSSP.
**In the book:** p. 264 Box 7.2 `(:domain Blocks)`; p. 265 Fig 7.4 children of root and of Unstack(F,G).

*Check:* applicable actions in the Sussman start? → pickup(B), unstack(C,A).
*More checks:* (2) Why (plan · a) in FSSP but Cons(a, plan) in BSSP? → FSSP finds the first action first, BSSP the last. (3) Applicable after unstack(C,A) from the Sussman start? → putdown(C), stack(C,A), stack(C,B). (4) Why no ValidPlan in FSSP? → only applicable actions on real states.

## §7.3 Backward state space planning (pp. 265–271)

- Search backward from the goal: goal-directed ("teleological"), suits incomplete goals; cf. goal trees (Ch 6), Prolog (Ch 12).
- **Relevance (p. 266), as printed:** `(g ∩ effects(a) ≠ φ) ≫ (g ∩ effects⁻(a) = φ)` — "≫" is a misprint for ∧. Fn 4: negative goals need `g⁻ ∩ effects⁺(a) = φ`.
- **Regression:** `g' ← {g − effects(a)} ∪ preconditions(a)`; function `regress(A, G)`; "minimum set of facts" needed before a.
- **Fig 7.5:** goal on(G,A) ∧ on(B,J); relevant stack(G,A) → holding(G) ∧ clear(A) ∧ on(B,J); stack(B,J) → holding(B) ∧ clear(J) ∧ on(G,A). Below the first: pickup(G), unstack(G,X) ("What should X be instantiated to?"), unstack(X,A) (needed only if clear(A) false; X must be G), stack(B,J) (the figure asks how stacking B on J could leave the arm holding G). [ours] stack(A,?Y) is also relevant (STACK adds clear(X)).
- **Fig 7.6** (given: A,B,C on table; goal A on B on C), as printed:
  1. on(A,B) ∧ on(B,C)
  2. ← stack(A,B): holding(A) ∧ clear(B) ∧ on(B,C)
  3. ← stack(B,C): holding(A) ∧ clear(B) ∧ holding(B) ∧ clear(C)
  4. ← pickup(A): ontable(A) ∧ clear(A) ∧ clear(B) ∧ holding(B) ∧ clear(C)
  5. ← pickup(B): ontable(A) ∧ clear(A) ∧ clear(B) ∧ ontable(B) ∧ clear(C) — true in the given state; plan pickup(B), pickup(A), stack(B,C), stack(A,B) is **not valid**.
- [ours, verified] The figure keeps clear(B) at level 3 (STRIPS add list would drop it; PDDL stack would keep it) and **omits armempty at levels 4–5**. With armempty, pickup(B) is not relevant at level 4. Exhaustive test on 3 blocks (all states, all 1–2 fact goals, depth 5): 7,012 plans found by exact regression, 0 invalid; ~12.9 million non-state goal sets generated. Real cost of regression = wasted search on impossible goal sets. **In the assignments and the exam, give the book's statement.**
- **Book (p. 268):** operators have an arrow of time; progression is *closed over the state space*, regression is not; "relevant" ≠ applicable.
- **Definitions (p. 269), in our words:** a planning problem is a triple P = (S, G, O): S = the facts that completely describe the start state, G = the facts that must hold in a goal state, O = the operators. Π = (a1, …, an) is a *valid plan* when a1 is applicable in S and leads to S1, a2 is applicable in S1, and so on until an leads to Sn, and G ⊆ Sn.

```
ValidPlan(plan, state, goal)
 1  if Empty(plan)                     // every action has been executed
 2     return Satisfies(state, goal)   // TRUE iff goal ⊆ state
 3  a ← Head(plan)
 4  if not (Preconditions(a) ⊆ state)  // a cannot be executed here
 5     return FALSE
 6  return ValidPlan(Tail(plan), Progress(a, state), goal)
```
*Our pseudocode for ValidPlan — follows Khemani Fig 7.7 (§7.3, p. 270).*

Walkthrough: 1–2 no actions left: valid iff the goal holds (book lines 1–4); 3–5 the first action must be applicable, else FALSE; 6 progress over it and check the rest (book lines 5–6). [ours] The book's figure has no applicability test (read its Progress as "fail if not applicable"); without one the Fig 7.6 plan passes (it ends with on(A,B), on(B,C)). With our lines 4–5 it fails at action 2.

```
BSSP(givenState, givenGoal, actions)
 1  open ← ( (givenGoal, ()) )                    // one node: (goal, empty plan)
 2  while open is not empty
 3     n ← Head(open);  open ← Tail(open)
 4     goal ← Goal(n);  plan ← Plan(n)
 5     if Satisfies(givenState, goal)             // regressed goal true at the start?
 6        if ValidPlan(plan, givenState, givenGoal)  // validate it forward
 7           return plan
 8     else
 9        for each action a ∈ actions that is relevant to goal
10           g ← Regress(a, goal)
11           if Consistent(g)                     // skip impossible goal sets
12              open ← Cons( (g, Cons(a, plan)), open )  // in front: depth first
13  return FAILURE                                // OPEN exhausted: no plan
```
*Our pseudocode for BSSP — follows Khemani Fig 7.8 (§7.3, p. 271).*

Walkthrough: 1 nodes are (goal, plan) pairs, OPEN starts with one (book lines 1–2); 3–4 take the first node and split it (book 4–7); 5 goal test = the given state satisfies the regressed goal (book 8); 6–7 ValidPlan before returning, otherwise the node is dropped (book 18–19); 9–10 regress over every relevant action (book 10–13); 11–12 Consistent prunes (it must never reject a consistent goal; trivial version: always TRUE); the new node goes in front, so OPEN is a stack (DFS), and the plan grows at its front, last action found first (book 12, 14–17); 13 no plan (book 20). No CLOSED list (Ex 5). The book's line 16 builds List(p, g), i.e. (plan, goal); our line 12 keeps (goal, plan).

p. 266: a goal fact already true in the current state needs no achieving action (our line 5 is the whole-goal version).

**BSSP traced [our trace, script]:** A, B on table; goal {on(A,B)}; R in fixed order (pickup, putdown, unstack/stack), last of R ends on top; our Consistent rejects two held blocks, held + armempty, held block on/under something.

| Pop | n = (goal, plan) | lines 5–12 | \|OPEN\| |
|---|---|---|---|
| 1 | ({on(A,B)}, ()) | R = {stack(A,B)} → {holding(A), clear(B)} pushed | 1 |
| 2 | ({clear(B), holding(A)}, (stack(A,B))) | R = {pickup(A), unstack(A,B), stack(B,A)}; stack(B,A) → {holding(A), holding(B), clear(A)} pruned; unstack(A,B) on top | 2 |
| 3 | ({armempty, clear(A), on(A,B)}, (unstack(A,B), stack(A,B))) | putdowns pruned; stack(A,B) regresses back to {clear(B), holding(A)} | 2 |
| 4, 5, … | same two goals, plan grows | **infinite loop** (literal Fig 7.8; script stopped at 40 pops) | grows |

With CLOSED (Ex 5): pop 4 skipped (goal in CLOSED); pop 5 = ({armempty, clear(A), clear(B), ontable(A)}, (pickup(A), stack(A,B))): satisfied, ValidPlan TRUE → return (pickup(A), stack(A,B)). On the Fig 7.6 problem the CLOSED version returns a valid **10-action** plan after 25 pops (DFS, not short).

**ValidPlan traced:** (pickup(B), stack(B,C), pickup(A), stack(A,B)) from all-on-table: states {oA,oC,cA,cB,cC,h(B)} → {oA,oC,cA,cB,on(B,C),AE} → {oC,cA,cB,on(B,C),h(A)} → {oC,cA,on(B,C),on(A,B),AE}; Empty(plan): goal ⊆ state → TRUE. The invalid Fig 7.6 plan fails at call 2 (pickup(A) needs armempty).

**Properties:** focused, lower branching (p. 270); book: not sound; completeness/optimality not claimed; DFS without CLOSED can loop.

**Traps:** goal test compares given state with regressed goal; Cons → reverse discovery order; relevance needs both clauses (pickup(A) not relevant to {holding(A), armempty}).

*Check:* (1) Regress {on(B,C), holding(A), clear(B)} over stack(B,C). (2) Is putdown(A) relevant to {ontable(A), holding(B)}? (3) Why ValidPlan in BSSP but not FSSP?
*Answers:* (1) relevant; g' = {holding(A), holding(B), clear(C)}, not a state. (2) yes; regresses to {holding(B), holding(A)}, inconsistent. (3) progression stays in real states, regression does not.
*More:* (4) Which two goals does the literal trace alternate between; fix? → {clear(B), holding(A)} and {armempty, clear(A), on(A,B)}; CLOSED test after our line 4 (book line 7) (Ex 5). (5) ValidPlan((pickup(A), stack(A,B))) from A, B on table, goal {on(A,B)}? → TRUE.

## §7.4 Goal Stack Planning (pp. 270–279)

- STRIPS (Fikes 1971), named GSP by Rich & Knight 1990: **reason backward to choose actions, commit forward only when applicable**. Stack of goals and actions.
- **Linear planning:** subgoals solved one after another (fn 6: other sense too). Interaction (Rubik's cube, Fig 3.15) handled by an **extra check**: the whole conjunct is pushed and re-checked.
- **Completeness (p. 271):** incomplete (may commit to a wrong action); complete for reversible domains (blocks world) with the extra check.

```
GSP(givenState, givenGoal, actions)
 1  state ← givenState;  plan ← ()
 2  stack ← an empty stack
 3  PushSet(givenGoal, stack)            // the whole goal, then its members
 4  while stack is not empty
 5     x ← Pop(stack)
 6     case x is an action:              // its preconditions were just confirmed
 7        plan ← (plan · x)              // commit: append at the end
 8        state ← Progress(x, state)
 9     case x is a conjunction C of goal predicates:
10        if some g ∈ C is not in state  // the extra check: a subgoal was undone
11           PushSet(C, stack)           // work on the whole set again
12     case x is a single predicate:
13        if x ∉ state                   // if x already holds, just drop it
14           CHOOSE an action a whose add list contains x
15           if there is no such action
16              return FAILURE
17           Push(a, stack)              // a waits underneath its preconditions
18           PushSet(Preconditions(a), stack)
19  return plan                          // the stack is empty
```
*Our pseudocode for Goal Stack Planning — follows Khemani Fig 7.9 (§7.4, p. 272). The figure misprints three tests: its line 7 `x ∈ ← actions` (read x ∈ actions: our line 6), line 13 `g ⊆ ← state` (read g ∉ state: our line 10) and line 17 `x ∉ givenState` (read x ∉ state: our line 13).*

Book line 17 read literally (givenState) loops forever on the reverse-order example and on Sussman (script).

Walkthrough: 3 the conjunct is pushed under the predicates; last pushed is tackled first (book line 4). 6–8 an action surfaces only after its preconditions (and their conjunct just above it) were popped true → append at the end, progress (book 7–9). 9–11 the extra check: if any member is false, push the whole set again (without it: reverse order returns a 6-action non-plan; Sussman two 8-action non-plans — script) (book 10–16, with a solvedFlag). 12–18 a predicate that holds is dropped (no line in the book); a false one → CHOOSE an achiever, push it, PushSet its preconditions (book 17–22). 19 return plan (book 23).

**PushSet order heuristic (pp. 272, 275):** push what ties up the arm first (so it is done last): pickup(?X): push armempty first; stack(?X,?Y): push holding(?X) first. The trace pushes pickup(B)'s as armempty, onTable(B), clear(B) but pickup(A)'s as armempty, clear(A), onTable(A).

**The trace of pp. 273–274**, regenerated by our engine (the book's own annotations are left out; on(B, C) is tackled first), S = {onTable(A), onTable(B), onTable(C), clear(A), clear(B), clear(C), armempty}, goal {on(A,B), on(B,C)}:

```
push → on(A, B) ∧ on(B, C)
push → on(A, B)
push → on(B, C)
pop ← on(B, C)
push → stack(B, C)
push → clear(C) ∧ holding(B)
push → holding(B)
push → clear(C)
pop ← clear(C)
pop ← holding(B)
push → pickup(B)
push → onTable(B) ∧ armempty ∧ clear(B)
push → armempty
push → onTable(B)
push → clear(B)
pop ← clear(B)
pop ← onTable(B)
pop ← armempty
pop ← onTable(B) ∧ armempty ∧ clear(B)
pop ← pickup(B)
S = {onTable(A), onTable(C), clear(A), clear(B), clear(C), holding(B)}
Plan = (pickup(B))
pop ← clear(C) ∧ holding(B)
pop ← stack(B, C)
S = {onTable(A), onTable(C), clear(A), clear(B), on(B, C), armempty}
Plan = (pickup(B), stack(B, C))
pop ← on(A, B)
push → stack(A, B)
push → clear(B) ∧ holding(A)
push → holding(A)
push → clear(B)
pop ← clear(B)
pop ← holding(A)
push → pickup(A)
push → onTable(A) ∧ armempty ∧ clear(A)
push → armempty
push → clear(A)
push → onTable(A)
pop ← onTable(A)
pop ← clear(A)
pop ← armempty
pop ← onTable(A) ∧ armempty ∧ clear(A)
pop ← pickup(A)
S = {onTable(C), clear(A), clear(B), on(B, C), holding(A)}
Plan = (pickup(B), stack(B, C), pickup(A))
pop ← clear(B) ∧ holding(A)
pop ← stack(A, B)
S = {onTable(C), clear(A), on(B, C), on(A, B), armempty}
Plan = (pickup(B), stack(B, C), pickup(A), stack(A, B))
pop ← on(A, B) ∧ on(B, C)
Stackempty
Return Plan = (pickup(B), stack(B, C), pickup(A), stack(A, B))
```
(Our engine regenerates these 52 lines exactly.) Same trace as a table of pops:

| # | Popped | Event | Stack after (top first) | Plan |
|---|---|---|---|---|
| 0 | — | init | on(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 1 | on(B, C) | choose → stack(B, C) | clear(C) / holding(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 2 | clear(C) | pred-true | holding(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 3 | holding(B) | choose → pickup(B) | clear(B) / ontable(B) / armempty / ontable(B) ∧ armempty ∧ clear(B) / pickup(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 4 | clear(B) | pred-true | ontable(B) / armempty / ontable(B) ∧ armempty ∧ clear(B) / pickup(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 5 | ontable(B) | pred-true | armempty / ontable(B) ∧ armempty ∧ clear(B) / pickup(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 6 | armempty | pred-true | ontable(B) ∧ armempty ∧ clear(B) / pickup(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 7 | ontable(B) ∧ armempty ∧ clear(B) | conj-ok | pickup(B) / clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) |  |
| 8 | pickup(B) | act | clear(C) ∧ holding(B) / stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) | pickup(B) |
| 9 | clear(C) ∧ holding(B) | conj-ok | stack(B, C) / on(A, B) / on(A, B) ∧ on(B, C) | pickup(B) |
| 10 | stack(B, C) | act | on(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 11 | on(A, B) | choose → stack(A, B) | clear(B) / holding(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 12 | clear(B) | pred-true | holding(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 13 | holding(A) | choose → pickup(A) | ontable(A) / clear(A) / armempty / ontable(A) ∧ armempty ∧ clear(A) / pickup(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 14 | ontable(A) | pred-true | clear(A) / armempty / ontable(A) ∧ armempty ∧ clear(A) / pickup(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 15 | clear(A) | pred-true | armempty / ontable(A) ∧ armempty ∧ clear(A) / pickup(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 16 | armempty | pred-true | ontable(A) ∧ armempty ∧ clear(A) / pickup(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 17 | ontable(A) ∧ armempty ∧ clear(A) | conj-ok | pickup(A) / clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C) |
| 18 | pickup(A) | act | clear(B) ∧ holding(A) / stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C), pickup(A) |
| 19 | clear(B) ∧ holding(A) | conj-ok | stack(A, B) / on(A, B) ∧ on(B, C) | pickup(B), stack(B, C), pickup(A) |
| 20 | stack(A, B) | act | on(A, B) ∧ on(B, C) | pickup(B), stack(B, C), pickup(A), stack(A, B) |
| 21 | on(A, B) ∧ on(B, C) | conj-ok | (empty) | pickup(B), stack(B, C), pickup(A), stack(A, B) |

- **Choice point 1 (p. 274):** which action achieves a predicate (pickup vs unstack from which block; where to put a held block). Backtracking, or secondary reasoning from the state (B on table → pickup(B)) or the goal (holding M, goal on(M,N) → stack(M,N)).
- **Choice point 2 (pp. 274–275): subgoal order.** Reverse order (on(A,B) first) → A on B, then achieving on(B,C) unstacks A, undoing on(A,B); extra check re-achieves it. Book plan: (pickup(A), stack(A,B), unstack(A,B), putdown(A), pickup(B), stack(B,C), pickup(A), stack(A,B)) — 8 actions, suboptimal (4 suffice).

### Sussman's anomaly (pp. 275–279)

- Fig 7.3: C on A, A and B on table; goal on(A,B) ∧ on(B,C). Subgoals **not serializable** (Sussman 1975). Fig 7.10:
  - on(B,C) first: pickup(B), stack(B,C) | unstack(B,C), putdown(B), unstack(C,A), putdown(C), pickup(A), stack(A,B) → on(B,C) undone.
  - on(A,B) first: unstack(C,A), putdown(C), pickup(A), stack(A,B) | unstack(A,B), putdown(A), pickup(B), stack(B,C) → on(A,B) undone.
- With the extra check GSP finds non-optimal solutions in both cases (book). [derived] lengths with the book's heuristics: **10** (on(A,B) first: + pickup(A), stack(A,B)) and **14** (on(B,C) first: + unstack(A,B), putdown(A), pickup(B), stack(B,C), pickup(A), stack(A,B)).
- Optimal (Fig 7.13): unstack(C,A), putdown(C), pickup(B), stack(B,C), pickup(A), stack(A,B) — 6 (BFS confirms). Needs **interleaving**.
- Inconsistent goal on(A,B) ∧ on(B,C) ∧ on(C,A) → GSP never terminates (p. 275).
- Extra check works because blocks world is reversible; irreversible domains (cooking) need backtracking in the backward phase (p. 276).
- **GSP = DFS on an AND/OR tree:** predicate solved if in state; action = AND node; choice of action = OR node; backward chaining that commits forward.

```
RecursiveGSP(state, goal, actions)
 1  plan ← ()
 2  loop
 3     if Satisfies(state, goal)                  // the WHOLE goal: the extra check
 4        return plan
 5     for each subgoal g ∈ goal                  // AND node: every subgoal is needed
 6        if g ∉ state                            // skip a subgoal that already holds
 7           CHOOSE an action a whose add list contains g  // OR node
 8           if there is no such action
 9              return FAIL
10           subPlan ← RecursiveGSP(state, Preconditions(a), actions)  // backward
11           if subPlan = FAIL
12              return FAIL                       // a deterministic version backtracks
13           state ← Progress(a, PlanProgress(subPlan, state))  // forward
14           plan ← (plan · subPlan · a)
```

```
PlanProgress(plan, state)
 1  if Empty(plan)
 2     return state
 3  return PlanProgress(Tail(plan), Progress(Head(plan), state))
```
*Our pseudocode for RecursiveGSP and PlanProgress — follows Khemani Fig 7.11 and Fig 7.12 (§7.4, p. 278). Line 6 and "whose add list contains g" in line 7 are our reading (see below).*

Walkthrough: 2–4 the loop re-tests the whole goal = the extra check (book 4–6, `while TRUE`); 5 AND node (book 8); 6–7 skip a true subgoal, else CHOOSE an action that adds g = OR node (our reading of book lines 7 and 10, which choose "an action a in R"); 10 recurse on the preconditions = backward (book 13); 13–14 progress over subPlan then a, append = forward (book 18–22). Relevance chooses, applicability commits.

**RecursiveGSP traced on the Fig 7.6 problem [our trace, script]** (on(B,C) first; state-based CHOOSE; clear first, holding/armempty last):
```
call RGSP(A|B|C, {on(A,B), on(B,C)})
  on(B,C): CHOOSE stack(B,C); recurse on {clear(C), holding(B)}
    call: clear(C) true, skip; holding(B): CHOOSE pickup(B); recurse on its pre → () (satisfied)
    plan (pickup(B)); loop re-test (line 3) satisfied → return (pickup(B))
  progress; plan (pickup(B), stack(B,C)); state A|CB
  on(A,B): CHOOSE stack(A,B); recurse on {clear(B), holding(A)} → returns (pickup(A))
  plan (pickup(B), stack(B,C), pickup(A), stack(A,B)); state CBA
loop re-test (line 3): goal satisfied → return (4 actions)
```
Same plan as the GSP trace. On Sussman the same rules give GSP's 14-action plan (the loop goes round twice).
- **Why our line 7 says "whose add list contains g" [ours, script]:** the book's line 7 takes R = actions relevant to the *whole* goal. In the call for pickup(A)'s preconditions {ontable(A), clear(A), armempty}, unstack(C,A) deletes armempty → not relevant → literal RecursiveGSP FAILs on Sussman. Hence our line 7 chooses an action that adds g, and the loop repairs armempty afterwards.
- **PlanProgress((pickup(B), stack(B,C)), S0):** call 1 Progress(pickup(B)) → {oA,oC,cA,cB,cC,h(B)}; call 2 Progress(stack(B,C)) → {oA,oC,cA,cB,on(B,C),AE}; call 3 empty → return.
- **Fig 7.13 interleaving:** 1 unstack(C,A), 2 putdown(C) [for on(A,B)] → 3 pickup(B), 4 stack(B,C) [switch to on(B,C)] → 5 pickup(A), 6 stack(A,B) [return to on(A,B)].

*Check (RGSP):* backward lines? → our 10 (book 13); forward → 13–14 (book 18–22). Where is the extra check? → the loop's Satisfies test, line 3. RGSP(A|CB, {clear(B), holding(A)}) returns? → (pickup(A)).

**Traps:** last pushed = first solved; actions enter the plan when popped; extra check fires only when the conjunct is popped; Sussman = non-serializable, linear GSP non-optimal; inconsistent goal → may not terminate.

*Check:* (1) Top of stack after "pop ← holding(B)" and its pushes? (2) Sussman, on(A,B) first: first action in the plan? (3) What is Ex 7's problem? (4) Why does removing our GSP lines 10–11 (book 15–16) break the reverse-order run?
*Answers:* (1) clear(B), onTable(B), armempty, conj, pickup(B), clear(C) ∧ holding(B), stack(B,C), on(A,B), goal conj. (2) unstack(C,A). (3) Sussman with A→T, B→O, C→P. (4) nothing re-checks on(A,B) after it is undone.

## §7.5 Plan space planning (pp. 277–287)

- Search the space of plans; partial-order / nonlinear planning; adding order ≠ execution order; selection and placement separated; can interleave → solves Sussman (Fig 7.13).
- **Π0:** A0 (no preconditions, effects = start state) and A∞ (preconditions = goal, no effects). Fig 7.14.
- **Ordering links** (Ai ≺ Aj); default (A0 ≺ A∞). **Causal links** (Ai, P, Aj): NONLIN (Tate 1977); producer Ai, consumer Aj (Fig 7.15: (pickup(A), holding(A), stack(A,B))). Must not be **clobbered**; else **declobber**.
- **Threat:** another action At with (not P) among effects; may even count an action that produces P (McAllester & Rosenblitt 1991; Kambhampati 1993).
- **Open precondition** (fn 7: open goal/subgoal/condition). **Flaws** = open preconditions + threats. Flawless partial plan ⇒ solution (Penberthy 1992).
- **Least commitment** (Weld 1994): e.g. stack(B, ?X); binding constraints.
- [ours] Causal link = a promise; threat = something that could break it.
- **Definition (p. 281):** Π = (A, O, L, B): A partially instantiated operators; O ordering relations (Ai ≺ Aj); L causal links (Ai, P, Aj); B binding constraints (?X = ?Y), (?X ≠ ?Y), (?X ∈ DX). **Π0 = ({A0, A∞}, {(A0 ≺ A∞)}, { }, { })**.
- Refinements: add an action, an ordering, a causal link, a binding constraint.
- **Open goal P of AP:** (1) existing Ae produces P and (Ae ≺ AP) consistent → link (Ae, P, AP); (2) else insert Anew, link (Anew, P, AP), ordering (printed (Ae ≺ AP); read (Anew ≺ AP)).
- **Threat conditions:** 1. Athreat has effect ¬Q with P unifiable with Q (fn 9); 2. possible after **Ai** (printed A_t); 3. possible before Aj. All three → materialized. Fix one:
  1. **Separation:** binding constraint so P, Q cannot unify.
  2. **Promotion (Khemani):** threat before producer: (Athreat ≺ **Ai**) (printed Aj).
  3. **Demotion (Khemani):** threat after consumer: (**Aj** ≺ Athreat) (printed A).

```
 Khemani PROMOTION  (R&N: demotion):   At → Ai ──P──> Aj
 Khemani DEMOTION   (R&N: promotion):  Ai ──P──> Aj → At
```
**⭐ Naming trap:** Khemani's promotion/demotion are the opposite of Russell & Norvig and Wikipedia. Verified on p. 282: promotion = (stack(B,?Y) ≺ unstack(?X,A)) (before producer), demotion = (pickup(A) ≺ stack(B,?Y)) (after consumer); p. 285 "demoting stack(A,B) to happen after unstack(B,C)" (after consumer).

- **Fig 7.16 example:** plan has pickup(A), stack(B,?Y); insert unstack(?X,A) with link (unstack(?X,A), clear(A), pickup(A)); stack(B,?Y) has ¬clear(?Y) → threat if ?Y = A. Fixes: separation (?Y ≠ A); promotion (stack(B,?Y) ≺ unstack(?X,A)); demotion (pickup(A) ≺ stack(B,?Y)). Figure prints unstack effect "¬onBC" (read ¬on(?X,A)).
- **Consistency (p. 283):** orderings acyclic; bindings consistent (fn 10 expensive); causal links need no separate check (each comes with an ordering).

```
PSP(π)   // first call: PSP(Π0), the empty plan
 1  flaws ← OpenGoals(π) ∪ Threats(π)
 2  if flaws = φ               // no open condition, no threat
 3     return π                // a flawless partial plan is a solution
 4  select any f ∈ flaws       // all must be fixed: not a backtracking point
 5  resolvers ← Resolve(f, π)  // every consistent way to fix f
 6  if resolvers = φ
 7     return FAIL             // dead end
 8  CHOOSE r ∈ resolvers       // a real choice point: backtrack here
 9  return PSP(Refine(r, π))
```
*Our pseudocode for PSP — follows Khemani Fig 7.17 (§7.5, p. 283). The book adapts it from Ghallab et al. (2004); its line 3 prints Π where π is meant.*

Line 1 sets kept incrementally (agenda; threat check per new ordering); 4 any flaw (fewest resolvers = less backtracking); 5 only consistent resolvers; 8 the real backtracking point; 9 refine and recurse (book 9–10); PSP treats both flaw kinds equally.

- **POP (p. 284):** only open goals on an agenda; after each, resolve new threats. Cycle: **Remove, Resolve, Refine, Revise**.

**Worked example (Fig 7.18, pp. 284–286):** init {ontable(A), clear(A), ontable(C), on(B,C), clear(B), AE}; goal {on(A,B), ontable(B)}. Re-run by script:

| # | Step | Open conditions after | Threats after |
|---|---|---|---|
| 0 | Π0: the empty plan | on(A, B) @ A∞; ontable(B) @ A∞ | none |
| 1 | Open on(A, B) at A∞: insert stack(A, B) | ontable(B) @ A∞; holding(A) @ stack(A, B); clear(B) @ stack(A, B) | none |
| 2 | Open clear(B) at stack(A, B): use A0 | ontable(B) @ A∞; holding(A) @ stack(A, B) | none |
| 3 | Open ontable(B) at A∞: insert putdown(B) | holding(A) @ stack(A, B); holding(B) @ putdown(B) | none |
| 4 | Open holding(A) at stack(A, B): insert pickup(A) | holding(B) @ putdown(B); ontable(A) @ pickup(A); clear(A) @ pickup(A); armempty @ pickup(A) | none |
| 5 | pickup(A)'s three preconditions: use A0 | holding(B) @ putdown(B) | none |
| 6 | Open holding(B) at putdown(B): insert unstack(B, C) | on(B, C) @ unstack(B, C); clear(B) @ unstack(B, C); armempty @ unstack(B, C) | t3: unstack(B, C) vs (A0, armempty, pickup(A)) |
| 7 | unstack(B, C)'s preconditions: use A0. Three threats appear | none | t3: unstack(B, C) vs (A0, armempty, pickup(A)); t1: stack(A, B) vs (A0, clear(B), unstack(B, C)); t2: pickup(A) vs (A0, armempty, unstack(B, C)) |
| 8 | t1: demote stack(A, B) after unstack(B, C) | none | t3: unstack(B, C) vs (A0, armempty, pickup(A)); t2: pickup(A) vs (A0, armempty, unstack(B, C)) |
| 9 | t2: demote pickup(A) after unstack(B, C) | none | t3: unstack(B, C) vs (A0, armempty, pickup(A)) definite |
| 10 | t3 cannot be resolved: the link breaks | armempty @ pickup(A) | none |
| 11 | Declobber: putdown(B) supplies armempty to pickup(A) | none | none |

- t1: stack(A,B) ¬clear(B) vs (A0, clear(B), unstack(B,C)) → demote stack(A,B): (unstack(B,C) ≺ stack(A,B)) (promotion impossible: producer A0).
- t2: pickup(A) ¬AE vs (A0, AE, unstack(B,C)) → demote pickup(A): (unstack(B,C) ≺ pickup(A)).
- t3: unstack(B,C) ¬AE vs (A0, AE, pickup(A)) — becomes definite after t2; neither promotion nor demotion consistent; link broken, AE open for pickup(A).
- Declobbering (TWEAK, Chapman 1987): (putdown(B) ≺ pickup(A)) and (putdown(B), AE, pickup(A)).
- Fig 7.20 (top node misprinted A∞ = A0): plan **unstack(B,C), putdown(B), pickup(A), stack(A,B)** (unique linearization). Fig 7.19 caption "t1, t1, t3" = t1, t2, t3.
- Linear because one arm. **Fig 7.21** dressing: 1 comb-hair; 2 left sock → 3 left shoe; 4 right sock → 5 right shoe. Linearizations: 1-2-3-4-5, 1-2-4-3-5, 1-2-4-5-3, 1-4-2-3-5, 1-4-5-2-3, 1-4-2-5-3 (6 = C(4,2)).
- **Properties (p. 287):** nondeterministic → needs heuristics + backtracking; search space infinite even for finite state space (insert pickup/putdown pairs); no states → no repeated-state detection; iterative deepening on plan length; flawless ⇒ solution; backward flavour but no spurious states.
  (p. 287 says two blocks have "four distinct states"; with the one-armed operators there are 5 [script]: A on B, B on A, both on table, holding A, holding B.)

**PSP call by call [our trace, script]** (ground actions → no separation):

| Call | open/threats | f (line 4) | resolvers (line 5) | r (line 8) |
|---|---|---|---|---|
| 1 | 2/0 | on(A,B) @ A∞ | new stack(A,B) (1) | insert stack(A,B) |
| 2 | 3/0 | clear(B) @ stack(A,B) | link A0; new unstack(A,B), stack(B,A), stack(B,C), unstack(C,B) (5) | link A0 |
| 3 | 2/0 | ontable(B) @ A∞ | new putdown(B) (1) | insert |
| 4 | 2/0 | holding(A) @ stack(A,B) | new pickup(A), unstack(A,B), unstack(A,C) (3) | insert pickup(A) |
| 5 | 4/0 | ontable(A) @ pickup(A) | link A0; new putdown(A) (2) | link A0 |
| 6 | 3/0 | clear(A) @ pickup(A) | link A0; new stack(A,C), unstack(B,A), unstack(C,A) (4) | link A0 |
| 7 | 2/0 | armempty @ pickup(A) | link A0; **link putdown(B)**; 7 new (9) | link A0 (book) |
| 8 | 1/0 | holding(B) @ putdown(B) | new pickup(B), unstack(B,A), unstack(B,C) (3) | insert unstack(B,C) |
| 9–11 | 3/1, 2/1, 1/2 | on(B,C), clear(B), armempty @ unstack(B,C) | 2, 5, 9 resolvers | link A0 ×3 |
| 12 | 0/3 | t1 | demote only (1) | unstack(B,C) ≺ stack(A,B) |
| 13 | 0/2 | t2 | demote only (1) | unstack(B,C) ≺ pickup(A) |
| 14 | 0/1 | t3 | **none** → lines 6–7 FAIL | — |

Fig 7.17 has no "break the link" resolver: the literal PSP fails at call 14 and backtracks. The book's declobbering = choosing **link putdown(B)** at call 7: then after call 11 there are no threats, flaws empty, unique linearization unstack(B,C), putdown(B), pickup(A), stack(A,B) (= Fig 7.20) [ours, script].

**Traps:** Khemani names; producer/consumer never threaten own link; producer A0 → no promotion; consumer A∞ → no demotion; Fig 7.19 has 3 threats; flaws/fixes list; linearization counting.

*Check:* (1) Link (A0, clear(B), unstack(B,C)), threat stack(A,B): which fix is possible? (2) R&N name for it? (3) Why did t3 become definite? (4) Linearizations of 3 unordered actions?
*Answers:* (1) demotion (unstack(B,C) ≺ stack(A,B)); promotion impossible. (2) promotion. (3) unstack(B,C) is forced between A0 and pickup(A). (4) 6.
*More:* (5) Which CHOOSE in PSP is a backtracking point? → line 8 (resolver), not line 4 (flaw). (6) At call 7, why is putdown(B) a consistent producer of AE for pickup(A) but stack(A,B) is not? → pickup(A) ≺ stack(A,B) already; stack(A,B) ≺ pickup(A) would be a cycle.

## §7.5.1 Means Ends Analysis (pp. 287–293)

**[beyond the weekly syllabus]** Problem: FSSP/BSSP/GSP build plans from one end at the finest detail; people fix the hardest part first (the long flight) and fill gaps. Intuition: measure differences, rank them, apply a means to the most important end, recurse on its unmet preconditions, measure again.

- GPS (Newell & Simon 1963): differences between given and desired; reduce the most significant recursively; apply; repeat. GSP is an instance (unordered differences = open goals). Needs MATCH (Rete, Ch 6), ordering of differences (Ends), operators (Means). MEA as working on a partial plan with general "flaws".
- Travel IITM → TUM; Table 7.1:

| Distances | Aeroplane | Train | Car | Taxi | Bus | Walk |
|---|---|---|---|---|---|---|
| More than 5000 km | yes | | | | | |
| 100 km to 5000 km | yes | yes | yes | | | |
| 1 km to 100 km | | yes | yes | yes | yes | |
| Less than 2 km | | | yes | | yes | yes |

  Flight Chennai–Frankfurt first → subproblems IITM→Chennai airport, Frankfurt airport→TUM.
  Operator difference table = index from kinds of difference to operators. Not mechanical: choosing the flight uses domain knowledge (no Chennai–Munich flight); fn 12 (fly to Munich and leave the rest to an agent; or a Frankfurt–Munich train). Rows 1–100 km and < 2 km overlap (harmless).

**MEA as an algorithm [ours; from p. 288 + Fig 7.23]:**
```
MEA(state, goal)   // our sketch
 1  D ← MATCH(state, goal)                  // the differences
 2  if Empty(D) then return ()              // nothing left to do
 3  d ← the most important difference in D  // the ordering procedure: Ends
 4  CHOOSE an operator O that reduces d     // the difference table: Means
 5  plan1 ← MEA(state, Preconditions(O))    // make O applicable (recursive)
 6  state ← PlanProgress(plan1, state)
 7  state ← Progress(O, state)              // apply O
 8  plan2 ← MEA(state, goal)                // the rest of the differences
 9  return (plan1 · O · plan2)
```
*Our pseudocode for MEA — the book gives none; it follows p. 288 and Fig 7.23 (§7.5.1).*

Line 3 is what STRIPS lacks (it takes goals in a fixed, unranked order). Lines 5–7 = left AND branch of Fig 7.23 (achieve precond, apply); line 8 = right branch (achieve G from S′).
- **Hanoi (Fig 7.22):** 2^N − 1 moves; D3, D2, D1 largest first; G3 needs d1, d2 off A and C → D32, D31; move d1 A→C, d2 A→B; D′13: d1 C→B; d3 A→C; then revised D2, D1. (Text says "Figure 7.2": Fig 7.22.) GSP is a special case of GPS.
- **Fig 7.23** AND/OR: Achieve G from S = AND(reduce largest difference, achieve G from S′); OR over operators; operator = AND(achieve precond, apply).
  Shaded nodes (checked at 200 dpi): "Achieve goal G from state S′" and "Achieve precond(O1) from state S" = the recursive calls.
- Why largest first: largest disk hardest to move; once on C never moved again. The recursive Hanoi algorithm (N−1 to spare, largest, N−1 on top) is what MEA rediscovers.

**MEA on 3 disks, every call [our trace, script; matches the book's D3, D32, D31, S1, D′13]:**
```
MEA(d1:A d2:A d3:A, all on C)          D3, D2, D1 → reduce D3
  move d3 A→C needs d1, d2 on B
  MEA(…, {d2 on B, d1 on B})            D32, D31 → reduce D32
    move d2 A→B needs d1 on C → MEA: move d1 A→C          (S1)
    apply d2 A→B
    MEA(d1:C d2:B d3:A, …)              D′13 → move d1 C→B
  apply d3 A→C
  MEA(d1:B d2:B d3:C, all on C)         D2, D1 → reduce D2
    move d2 B→C needs d1 on A → move d1 B→A; apply d2 B→C
    MEA → move d1 A→C
Plan: d1 A→C, d2 A→B, d1 C→B, d3 A→C, d1 B→A, d2 B→C, d1 A→C  (7 = 2³−1; 2^N−1 for N = 1..7 by script)
```
- **Korf macro table (Table 7.2)** for goal 1 2 3 / 8 _ 4 / 7 6 5 (all 35 macros verified by script):

| Pos\Tile | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 1 | UL | | | | | | |
| 2 | U | RDLU | | | | | |
| 3 | UR | DLURRDLU | DLUR | | | | |
| 4 | R | LDRURDLU | LDRU | RDLLURDRUL | | | |
| 5 | DR | ULDRURDLDRUL | LURDLDRU | LDRULURDDLUR | LURD | | |
| 6 | D | URDLDRUL | ULDDRU | URDDLULDRRUL | ULDR | RDLLUURDLDRRUL | |
| 7 | DL | RULDDRUL | DRUULDRDLU | RULDRDLULDRRUL | URDLULDR | ULDRURDLLURD | URDL |
| 8 | L | DRUL | RULLDDRU | RDLULDRRUL | RULLDR | ULDRRULDLURD | RULD |

  Entry (I,J) fixes tile J when it sits in tile I's goal position; letters move the tile next to the blank; shaded upper half = invariance; triangular → serial, no search; complete (Banerji 1977), not necessarily optimal; macros not unique (UL/LU).

**Solving with the table [our example, script]:** start 2 3 _ / 1 6 4 / 8 7 5. Tile 0 at pos 3: UR → 2 3 4 / 1 _ 6 / 8 7 5. Tile 1 at pos 8: DRUL → 1 2 4 / 3 _ 6 / 8 7 5. Tile 2 home. Tile 3 at pos 8: RDLULDRRUL → 1 2 3 / 6 _ 4 / 8 7 5. Tiles 4, 5 home. Tile 6 at pos 8: RULD → goal. 20 moves, no search; BFS optimum is 6 → not optimal. Tiles 7, 8 then must be home (parity). One-macro example: 2 8 3 / 1 _ 4 / 7 6 5 → DRUL.

**Traps:** row = position, column = tile; letters = direction the *tile* moves; fix tiles 0..6 in order; MEA ranks differences, GSP does not; Hanoi 2^N − 1, first move for 3 disks d1 A→C (for 2 disks d1 A→B).
**In the book:** p. 289 Table 7.1; p. 290 label D3, D32, D31, D′13; p. 291 Fig 7.23 shaded nodes; p. 292 Table 7.2 + Fig 7.24.

*Check:* Hanoi 4 disks → 15. First MEA move for 3 disks → d1 A→C. Row 2 col 0 "U" → centre tile up, blank to centre. Why no search → triangular invariance.
*More:* MEA's three procedures and what STRIPS lacks? → MATCH, ordering (Ends), operators (Means); STRIPS lacks the ordering. Two disks? → d1 A→B, d2 A→C, d1 B→C. Macro for tile 1 in position 2? → RDLU (blank ends in the centre).

## §7.5.2 NOAH (pp. 293–297)

**[beyond the weekly syllabus]**

- ABSTRIPS (Sacerdoti 1974): criticality values; plan with most critical preconditions first, then refine level by level.
- Grouping actions into high-level tasks (vacation example; fn 14).
- NOAH (Sacerdoti 1977): task networks (complete plans at high abstraction, partial orders); refine until primitive; **critics** after each refinement.
- Sussman via NOAH: 7.25 split/join (least commitment); 7.26 expand, Resolve-Conflicts on clear(B): promote "+" (Put B on C branch) before "−" (Put A on B); 7.27 Eliminate-Redundant-Preconditions; 7.28 clear(A) → clear(C), Put C on something; conflict on clear(C), promote; 7.29 final order: Put C somewhere, Put B on C, Put A on B (optimal). Expand Put into STRIPS actions.

**ABSTRIPS example [ours, script]:** criticality 2 = on, ontable, clear; 1 = holding, armempty. Fig 7.6 problem. Level 2 (ignore holding/armempty): shortest abstract plans [stack(A,B), stack(B,C)] and [stack(B,C), stack(A,B)]. Level 1, first: pickup(A), stack(A,B); then unstack(A,B), putdown(A), pickup(B), stack(B,C) → on(A,B) false → backtrack. Second: pickup(B), stack(B,C), pickup(A), stack(A,B) → goal holds. On Sussman both abstract plans fail to refine: abstraction alone does not fix non-serializable subgoals.

**NOAH step table:**

| Fig | Who | Condition | "+" | "−" | Effect |
|---|---|---|---|---|---|
| 7.25 | refinement | — | — | — | S → {Achieve on(A,B), Achieve on(B,C)} → J, unordered |
| 7.26 | Resolve-Conflicts | clear(B) | Achieve clear(B) / Put B on C | Put A on B | Put B on C before Put A on B |
| 7.27 | Eliminate-Redundant-Preconditions | clear(B) | duplicate | | one copy removed |
| 7.28 | Resolve-Conflicts | clear(C) | Put C on something | Put B on C | Put C on something before Put B on C |
| 7.29 | Eliminate-Redundant-Preconditions | clear(C) | duplicate | | final network |

Final network: S → [Achieve clear(C) → Put C on something] and [Achieve clear(B)] → J → Put B on C → Put A on B. Expanded: unstack(C,A), putdown(C), pickup(B), stack(B,C), pickup(A), stack(A,B) (optimal). NOAH succeeds by least commitment (split/join) + critics (like threat resolution).

**Traps:** NOAH networks = complete plans at a high level, not partial plans; critics Resolve-Conflicts and Eliminate-Redundant-Preconditions (captions print "Elminate"); ABSTRIPS hierarchy = ignoring preconditions; NOAH = refining tasks (fn 14).
**In the book:** pp. 295–297 Figs 7.25–7.29: circle +/− and new arrows.

*Check:* (1) criticality decides? → the level at which a predicate starts to count. (2) Fig 7.26 "−" step and ordering? → Put A on B destroys clear(B); Put B on C ordered before it. (3) Expand the final network → the 6-action plan. (4) Why no backtracking? → no order committed until a critic finds a conflict.

## §7.5.3 Hierarchical planning (pp. 295–298)

**[beyond the weekly syllabus]**

- Wishes: high-level operators, critical predicates first, refine into networks, least commitment, primitive final plans.
- Fig 7.30: high-level operator with own preconditions/desired effects, refined to a partial order (O1, O3, O4, O5, O7) with side effects.
- HTN (Wilkins 1988; Erol 1994; Tate 1994). SHOP2 (Nau 2003): tasks decomposed by methods (name, task, subtasks, constraints).
- Pros/cons: start high, user knowledge; but needs good operators and interleaving of search/decomposition/constraints; knowledge compresses search but may lose generality/completeness.
- Fn 14: level of abstraction = level in the hierarchy tree; parent–child relation differs between hierarchies.

**HTN example [ours, SHOP2-style, script]:** methods: make-clear(X): nothing if clear, else [make-clear(Z), move-to-table(Z)] for Z on X; move-to-table(Z): [unstack(Z,Y), putdown(Z)]; get(X): pickup(X) if on table else unstack(X,Y); put-on(X,Y): [make-clear(X), make-clear(Y), get(X), stack(X,Y)]. Sussman with network [make-clear(A), put-on(B,C), put-on(A,B)] (NOAH's order), decomposed left to right against the state:
```
make-clear(A) → make-clear(C) (nothing), move-to-table(C) → unstack(C,A), putdown(C)
put-on(B,C)   → nothing, nothing, get(B) → pickup(B), stack(B,C)
put-on(A,B)   → nothing, nothing, get(A) → pickup(A), stack(A,B)
Plan: unstack(C,A), putdown(C), pickup(B), stack(B,C), pickup(A), stack(A,B)  (6)
```
Naive network [put-on(A,B), put-on(B,C)] → 8 actions ending with A on the table: the knowledge (order of tasks), not the methods, was wrong.

**Traps:** tasks / methods (name, task, subtasks, constraints); done when only primitives remain and the network is consistent; Fig 7.30 thick dashed = desired effects, thin = side effects.

*Check:* five desiderata and their sources (ABSTRIPS, NOAH, plan space/NOAH, Korf); why re-check after expanding (new preconditions, side effects → threats/redundancy); decompose put-on(B,C) from A|B|C → pickup(B), stack(B,C).

## §7.6 Unified framework (pp. 298–301)

**[beyond the weekly syllabus]**

- Refinement planning (Kambhampati 1997): everything operates on a partial plan. Precedence vs contiguity links. Head step/state (progress start), tail step/state (regress goal). Fig 7.31: A2 head, A9 tail, A3–A8 middle (one box misprinted A0).
- Refinements: expand a node (NOAH/HTN); add actions (PSP; ABSTRIPS MEA-style); add orderings (PSP, NOAH); add contiguous actions at head/tail (state space); contiguity on MEA actions (STRIPS/GSP).
- Refinement selects a subset of candidate plans: **complete** (keeps all solutions), **progressive** (proper subset), **systematic** (no repeats; can report failure).
- More knowledge → less backtracking; macros → none.
- **Fig 7.31 edges (250 dpi):** A2→A3, A2→A4, A2→A5; A3→A6; A4→A6, A4→"A0"[sic], A4→A7; "A0"→A8; A6→A8; A5→A7; A8→A9; A7→A9. The middle steps have 96 consistent orders [script].
- **Head/tail example [ours, script]:** Fig 7.6 problem; A0 → pickup(B) (head) and stack(A,B) → A∞ (tail). Head state = {oA, oC, cA, cB, cC, h(B)}; tail state = regress(goal, stack(A,B)) = {h(A), cB, on(B,C)}. Add stack(B,C) at the head → {oA, oC, cA, cB, on(B,C), AE}; add pickup(A) at the tail → {oA, cA, cB, on(B,C), AE}: head satisfies tail → plan pickup(B), stack(B,C), pickup(A), stack(A,B).
- **Fig 7.32:** left, A cuts the solution set (incomplete); right, A contains all solutions (complete).
- [ours] "plan starts with pickup(B)" from the Sussman start: progressive but incomplete (the optimal plan starts with unstack(C,A)); partitioning by first action is systematic. PSP's "link from A0" is not complete in general → backtracking. Keeping the whole set: complete, not progressive.
- p. 301: complete solution sets are rare; case-based systems retrieve and adapt (Ch 15); heuristic rules reduce backtracking; theme: knowledge + search.

**Traps:** precedence = before, contiguity = immediately before; head state by progression, tail state by regression; complete / progressive / systematic are independent.
**In the book:** p. 299 Fig 7.31 (head, tail, misprinted box); p. 300 five refinement bullets + Fig 7.32.

*Check:* keeps all solutions but not smaller → complete, not progressive. FSSP at head, BSSP at tail. Systematic → can report failure.
*More:* head/tail/middle in Fig 7.31 → A2, A9, A3–A8 (+ misprinted box). Refinements used by GSP (MEA-style actions + contiguity), PSP (actions for open conditions, orderings for threats), NOAH (expand nodes, orderings for conflicts).

## §7.7 Discussion (pp. 301–302)

Assumptions: instantaneous actions (else makespan); static domain; deterministic actions; complete information; objective only on final state (vs trajectory constraints); categorical goals (vs soft goals). Domain-independent heuristics: Ch 10.

**[beyond the weekly syllabus] Details (pp. 301–302):** durations → makespan (microwave recipe faster); parallel actions with durations (rice cooks while you chop vegetables and knead dough). Static: planner is the only agency of change while planning *and* executing. Deterministic: no need to monitor (unlike walking on slippery ice). Complete information: auctions (others' bids), treasure hunts. Trajectory constraints: close the fridge door if you open it (PDDL 3.0, fn 5). Soft goals: long shopping list cut by time/capacity. Later: planners that build intermediate representations first; domain-independent heuristics from relaxed problems (Ch 10).

*Check:* gripper sometimes drops a block → deterministic; never leave the oven on → final-state-only objective; view room if possible → categorical goals. Makespan = total time with durations. No heuristics because the methods are domain independent (Ch 10).

## Footnotes (pp. 304–305)

1 problem description = init + goal as instantiated predicates · 2 STRIPS ≈ Stanford Research Institute Problem Solver, now planning vocabulary · 3 Yale Shooting Problem (Hanks & McDermott) · 4 negative goals: g⁻ ∩ effects⁺(a) = φ · 5 PDDL 3.0 trajectory conditions · 6 "linear planning" also = plan as a linear order extended action by action · 7 open goal / subgoal / condition; "goal" often means precondition · 8 ?X = mathematical unknown, not a program variable · 9 unification: P = Q or R(?X1…?Xn) unifiable (Ch 12) · 10 binding consistency can be expensive · 11 CHOOSE = choice point for backtracking · 12 "fly to Munich" / Frankfurt–Munich train · 13 Towers of Brahma, 64 disks, Benares (2^64 − 1 ≈ 1.8 × 10^19 moves, our arithmetic) · 14 level of abstraction = level in the hierarchy tree · 15 Hunt the Wumpus.

## The chapter in one page

1. States = fact sets; operators = P/A/D (PDDL effects); frame problem avoided; clear(X) quirk.
2. FSSP: progression, sound, aimless.
3. BSSP: relevance + regression, focused, book: unsound → ValidPlan + Consistent.
4. GSP: stack, choose backward, commit forward; linear; extra check; incomplete (complete if reversible); not optimal; may loop on inconsistent goals.
5. Sussman: non-serializable; optimal needs interleaving.
6. PSP/POP: partial plans (A,O,L,B); flaws; separation / promotion (threat before producer) / demotion (threat after consumer); infinite space, iterative deepening.
7. MEA/GPS; Korf macros. 8. ABSTRIPS, NOAH, HTN/SHOP2. 9. Refinement planning.

## Properties table

| Algorithm | Sound | Complete | Optimal | Remarks |
|---|---|---|---|---|
| FSSP | yes (closed over states) | as search used [derived] | BFS shortest [derived] | huge, no direction |
| BSSP | book: no (ValidPlan); [ours] exact regression returns only valid plans | not claimed; DFS can loop | no | lower branching |
| GSP | yes | no; yes for reversible + extra check; may not terminate on inconsistent goal | no (8 vs 4; Sussman 10/14 vs 6 [derived]) | linear |
| PSP/POP | yes (Penberthy) | heuristics + backtracking; iterative deepening | not claimed | infinite plan space |
| BSSP + CLOSED (Ex 5) [ours] | validated plans only | terminates on finite domains | no (10 actions on Fig 7.6 problem) | literal Fig 7.8 loops on a 2-block goal |
| MEA (our sketch) | yes if applied only when applicable | depends on ordering/operators | optimal on Hanoi (2^N − 1) | MATCH, ranking, difference table |
| ABSTRIPS | yes | only with backtracking across levels | not claimed | criticality levels |
| NOAH | yes after expansion | not claimed | optimal Sussman order | task networks, critics |
| HTN/SHOP2 | if network consistent | only as good as the methods | not claimed | tasks, methods |
| MEA + Korf macros | yes | yes if triangular (Banerji) | may not be | no search |
| Hanoi | — | — | 2^N − 1 | 2–3 moves/state |

## Khemani vs Russell & Norvig

| Topic | Khemani | R&N |
|---|---|---|
| Threat before producer | **Promotion** | Demotion |
| Threat after consumer | **Demotion** | Promotion |
| Third fix | Separation | — |
| Blocks world | one arm; pickup/putdown/stack/unstack | Move, MoveToTable |
| Held block | still clear | no held state |
| Plan ends | A0, A∞ | Start, Finish |
| Causal link | (Ai, P, Aj) | A →p B |
| Regression | "not sound" | presented as correct |

## Misprints and doubtful readings

Each entry was checked on the page images of the digital edition. "Verified on the page" = the misprint is visible in the book and the meaning is clear; "derived by script" = established by running the algorithm.

| Page | Printed | Meant | Status |
|---|---|---|---|
| 260 | on(C,D,t0) "C is on block A" | block D | verified on the page |
| 262 | "either with STACK or PICKUP" | UNSTACK | verified on the page |
| 262 | G ⊂ S | G ⊆ S | verified on the page |
| 266 | relevance "≫" | ∧ | verified on the page |
| 267 | Fig 7.5 four relevant actions | stack(A,?Y) also relevant | verified on the page; derived by script |
| 269 | Fig 7.6 level 3 keeps clear(B) | STRIPS add list drops it; PDDL stack keeps it; harmless | verified on the page; intended semantics unclear |
| 269 | Fig 7.6 levels 4–5 omit armempty | include it; then pickup(B) not relevant | verified on the page |
| 270 | Progress without applicability test | must fail on inapplicable action | derived by script |
| 271 | Fig 7.8 l.16 List(p, g) | List(g, p) | verified on the page; reading inferred from context |
| 272 | Fig 7.9 l.7 `x ∈ ← actions` | x ∈ actions | verified on the page |
| 272 | l.13 `g ⊆ ← state` | g ∉ state | verified on the page |
| 272 | l.17 `x ∉ givenState` | x ∉ state | verified on the page; reading inferred from context |
| 273 | `pop ← on(A, B))` | extra ) | verified on the page |
| 275 | plan "unstack(A, B) putdown(A)" | missing comma | verified on the page |
| 275 | "holding(?X) would be true" | holding of the unstacked block | verified on the page; reading inferred from context |
| 275–276 | Sussman plan lengths not printed | 10 / 14 [derived] | derived by script |
| 278 | (A0 ≺ A∞)∞ | stray ∞ | verified on the page |
| 281 | ordering (Ae ≺ AP) for new action | (Anew ≺ AP) | verified on the page |
| 281 | threat cond. 2 "after A_t" | after Ai | verified on the page |
| 281 | Promotion (Athreat ≺ Aj) | (Athreat ≺ Ai) | verified on the page |
| 281 | Demotion (A ≺ Athreat) | (Aj ≺ Athreat) | verified on the page |
| 282 | ¬onBC; (pickup(A)j ≺ …) | ¬on(?X,A); stray j | verified on the page |
| 283 | return Π; "P0" | π; Π0 | verified on the page |
| 285 | "t1, t1, and t3" | t1, t2, t3 | verified on the page |
| 286 | Fig 7.20 top node A∞ | A0 | verified on the page |
| 287 | two blocks: "only four distinct states" | 5 with the one-armed operators (3 ignoring the arm); point unchanged | derived by script |
| 289 | Table 7.1 rows 1–100 km and < 2 km | overlap 1–2 km; harmless | verified on the page |
| 290 | "Figure 7.2"; D′13 | Fig 7.22; as printed | verified on the page |
| 296–297 | Figs 7.27, 7.29 captions "Elminate-…" | Eliminate | verified on the page |
| 299 | Fig 7.31 middle node "A0" | a middle step | verified on the page; intended label unclear |

## Exercises guide (pp. 302–304)

Exercise texts are not reproduced; each line says in brief what the exercise asks, with our hint or answer ("book" = the chapter itself gives it; "derived" = worked out by us and checked by script).

- **Exercise 1 (p. 302):** Pose a real problem as planning — predicates, P/A/D operators, complete start, partial goal.
- **Exercise 2 (p. 302):** Gripper in PDDL — [derived sketch] predicates at-robby, at, free, carry; actions move, pick, drop.
- **Exercise 3 (p. 302):** Driver Log — chain load/unload/board/disembark/drive/walk.
- **Exercise 4 (pp. 302–303):** Rovers — separate static facts from fluents.
- **Exercise 5 (p. 303):** CLOSED for BSSP — [hint] set of expanded goal sets; after our BSSP line 4 (book line 7) skip goals already seen (compare as sets); supersets of closed goals can be pruned.
- **Exercise 6 (p. 303):** GSP with on(A,B) first — **book (p. 275):** still solves it, 8-action suboptimal plan (pickup(A), stack(A,B), unstack(A,B), putdown(A), pickup(B), stack(B,C), pickup(A), stack(A,B)).
- **Exercise 7 (p. 303):** GSP on {on(P,T), onTable(O), onTable(T), AE, clear(P), clear(O)} → {on(T,O), on(O,P)} — Sussman renamed. [derived] on(T,O) first: 10 actions; on(O,P) first: 14; optimal 6: unstack(P,T), putdown(P), pickup(O), stack(O,P), pickup(T), stack(T,O).
- **Exercise 8 (p. 303):** POP → {on(C,B), on(B,A)} — [derived] unstack(A,B), putdown(A) (or stack(A,G)/stack(A,H)), unstack(B,D), stack(B,A), unstack(C,E), stack(C,B); threats: stack(C,B) after unstack(B,D); stack(B,A) after unstack(A,B).
- **Exercise 9 (p. 303):** Two blocks on one block — replace clear(Y) by a capacity count (free0/free1/free2).
- **Exercise 10 (p. 303):** Freecell/Solitaire — static rank/colour facts.
- **Exercise 11 (p. 303):** Flaws and fixes — **book:** open conditions (existing producer or new action); threats (separation, promotion, demotion; else break link and re-establish = declobbering).
- **Exercise 12 (p. 303):** Implement GSP and PSP — backtracking over CHOOSE; iterative deepening.
- **Exercise 13 (p. 303):** PSP → {on(A,D), on(C,B)} — [derived] two optimal plans: unstack(A,B), putdown(A), unstack(C,D), stack(C,B), pickup(A), stack(A,D) or its mirror; total order (one arm).
- **Exercise 14 (pp. 303–304):** Wumpus — incomplete information breaks classical assumptions.
- **Exercise 15 (p. 304):** Omelette — partial order; heating pan / chopping parallel to whisking.
- **Exercise 16 (p. 304):** Chennai→Jaipur main leg first — [derived] MEA, hierarchical/HTN, plan space planners; not FSSP/BSSP/GSP.

## Glossary

A0/A∞ · action vs operator · applicable · causal link · clobber/declobber · critic · flaw · fluent · frame problem · least commitment · linear planning · linearization · makespan · open condition · progression/regression · promotion/demotion (Khemani: threat before producer / after consumer) · relevant action · separation · serializable subgoals · systematic/progressive/complete refinement · threat. · ABSTRIPS/criticality · contiguity vs precedence link · difference table · hard/soft constraint · head/tail step and state · interleaving · Korf macro · MEA/GPS · mental model · method/task (HTN) · projection vs memory-based planning · split/join node · task network. (Definitions as on the [HTML page](../week-08-planning.html#gloss).)
