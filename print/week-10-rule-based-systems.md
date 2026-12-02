# Week 10: Rule-Based Systems — Khemani Ch 6 §6.4–6.7 (pp. 227–256)

Printable companion to the interactive page [week-10-rule-based-systems.html](../week-10-rule-based-systems.html). Items marked **[ours]** are our additions, not from the book. Rule listings are adapted from the book (same patterns, tests and actions; our layout and comments); the engine cycles are our pseudocode. Page numbers are those of the digital edition; if your copy is offset, go by section and figure numbers.

Thesis: a rule is a move you can read. When its pattern is found in working memory it fires and edits that memory. An inference engine repeating Match → Resolve → Execute is a state-space search, and Rete makes Match cheap.

Contents: 0 Story · 0½ OPS5 notation · 6.4 Rule based systems · 6.5 XCON · 6.6 Three parts · 6.6.1 Working memory · 6.6.2 Rules · 6.6.3 Inference engine · 6.6.4 Bridge rules · 6.6.5 Cost of matching · 6.6.6 Rete · 6.6.7 Execution · 6.6.8 Blocks example · 6.7 Discussion · Summary · Properties · Khemani vs R&N · Misprints · Exercises · Web · Glossary

---

## 0. From "break the goal into subgoals" to "when you see this, do that"

- [Week 9](../week-09-goal-trees.html) (§6.1–6.3) used rules backward: `Dinner → Pizza Hut | Saravana Bhavan` turns a goal into subgoals; AO* searches the And/Or tree.
- New idea: `Pattern → Action`. Keep a database (working memory, WM). When a rule's pattern is found in WM, the rule may fire and add/change/delete facts. The data decide which rule applies: forward, data-driven use.
- It is still state-space search (p. 236):

| State-space search | Rule-based system |
|---|---|
| state | the whole working memory |
| a move | a rule instance (rule + the WMEs it matched) |
| MoveGen(state) | **Match**: all instances → the conflict set |
| search strategy | **Resolve** (conflict resolution): pick one |
| apply move | **Execute**: fire the RHS, WM changes |
| goal test | usually none: stop when the conflict set is empty |

The cycle is **hill climbing in a dynamic state space** (p. 236); "first rule in the order written" is like depth-first search.

---

## 0½. Reading OPS5 rules (pp. 228, 232–238)

| OPS5 notation | Meaning | Example | Toolkit |
|---|---|---|---|
| `LHS → RHS` (also `-->`) | a production | `Dinner → Pizza Hut \| Saravana Bhavan` | #notation |
| `a \| b` | alternative RHSs | | #notation |
| `( … )` | a list: rule, pattern, WME, action | `(block ^name A)` | #lists |
| `(p name LHS → RHS)` | define a rule | `(p interchange …)` | #op-other |
| `(literalize class a1 a2 …)` | declare a WME class | `(literalize card-rank suit …)` | #op-other |
| `; text` | comment | | #notation |
| `(class ^attr value …)` | a WME; `^` marks an attribute; any order | `(top ^block A ^surface point)` | #pairs |
| time tag / recency number | creation sequence number of a WME | 13 newer than 12 | #op-other |
| `<x>` | variable; same value everywhere in one rule | `(base ^block <x>)` | #op-other |
| `^attr > 1`, `<`, `<=`, `>=`, `=`, `<>` | predicate test (`<>` = not equal) | `^angle < 90` | #op-other |
| `^rank < <r>` | compare with a bound variable | | #op-other |
| `<< a b >>` | disjunction: one of these constants | `^player << south north >>` | #sets |
| `{ t1 t2 }` | conjunction: all tests on one value | `^rank {<n> > 0 < 5}` | #op-other |
| `-(pattern)` | negation: **no** WME matches; never the first pattern | `-(bid)` | #op-null |
| `{<pc> (pattern)}` | name a pattern | `(remove <pc>)` | #op-other |
| `(make class ^a v)` | create a WME (new, highest time tag) | | #op-cons |
| `(modify n ^a v)` | change the WME matching pattern n; = remove + make, so **new time tag** (fn 11) | `(modify 2 ^played yes)` | #op-other |
| `(remove n)` | delete the WME matching pattern n | `(remove 3)` | #op-other |
| `(bind <v> e)`, `(compute e)` | bind a variable; arithmetic | `(bind <diff> (compute <n> - <ir>))` | #notation |
| `(write …) (crlf) (tabto n) (accept) (openfile) (closefile)` | I/O | | #op-other |
| `(priority class v)`, `(rule-priority rule class)` | user priorities | `(rule-priority 1N-opening high)` | #priority-queue |
| CS element `(rulename t1 … tk)` | instance; t_i = tag of WME matching pattern i | `(cylinder-rule 12 2 9 10)` | #sets |
| Match / Resolve / Execute | the cycle | p. 236 | #op-movegen |
| `<+WME>`, `<–WME>` | Rete tokens: added / removed | | #op-other |
| `M·R·K` | brute-force match cost | 13·4·4 = 208 | #notation |

**Read any rule in four passes [ours]:** (1) name, patterns until the arrow, actions; (2) each pattern = "a WME of this class whose attributes pass these tests"; (3) shared variables glue patterns (the join); (4) negated pattern = "and there is no such WME"; numbers in modify/remove count LHS patterns from 1.

---

## 6.4 Rule based systems (pp. 227–230)

**Problem.** Writing MoveGen per problem is a lot of code. Rules describe moves by what they need to see and what they change; a general engine finds where they apply.

**Book.** Rules `LHS → RHS`. Backward use: goal → subgoals. Forward (data-driven) use: `Pattern → Action`; the rule looks at part of a state and changes only that part (Fig 6.16, p. 228).

```
1  ; sort an array stored as one WME per cell
2  (p interchange
3      (array ^index <i> ^value <N>)                     ; some cell i holds N ...
4      (array ^index {<j> > <i>} ^value {<M> < <N>})     ; ... and a later cell j holds a smaller M
5    -->
6      (modify 1 ^value <M>)                             ; cell i takes the smaller value
7      (modify 2 ^value <N>))                            ; cell j takes the larger one
```
Our listing — adapted from the rule on p. 228 (same patterns and actions; OPS5 notation, our comments and line numbers). In English (p. 229): if one cell holds N and a later cell a smaller M, put M in the first and N in the second.

- L3 binds i, N. L4: an element later in the array with a smaller value: an out-of-order pair (without `j > i` it would swap in-order pairs back and never stop). L6–7: the swap. Stops when no inversion remains.
- Notation slip in the book: it prints bare letters and `(M < N)`; OPS5 needs `^index {<j> > <i>} ^value {<M> < <N>}`, as in our L4.
- Book's point (p. 229): it sorts, but efficiency depends on the conflict-resolution strategy; one rule applies to many data found at run time, so moves can be composed from rules instead of MoveGen (Ch 7 operators).

**Trace [ours], array [3 4 1 2], tags 1–4; instance = tags of the two WMEs; modify gives new tags.**

First-found (rule order):

| Cycle | Array | CS | Fires |
|---|---|---|---|
| 1 | 3 4 1 2 | (1 3) (1 4) (2 3) (2 4) | (1 3) |
| 2 | 1 4 3 2 | (2 4) (2 6) (6 4) | (2 4) |
| 3 | 1 2 3 4 | empty | stop: 2 firings |

LEX (recency):

| Cycle | Array | CS best first | Fires |
|---|---|---|---|
| 1 | 3 4 1 2 | (2 4) (1 4) (2 3) (1 3) | (2 4) |
| 2 | 3 2 1 4 | (5 3) (1 5) (1 3) | (5 3) |
| 3 | 3 1 2 4 | (1 8) (1 7) | (1 8) |
| 4 | 2 1 3 4 | (9 7) | (9 7) |
| 5 | 1 2 3 4 | empty | stop: 4 firings |

**Chaining vs reasoning (p. 229).** Chaining = mechanism (forward: match LHS, apply RHS; backward: match RHS, LHS is the effect). Reasoning = direction (forward = data-driven = pattern-directed inference; backward = goal-directed). Both book examples are implemented by forward chaining; all four combinations exist (Ch 12). Expert systems, inference engine = expert system shell (pp. 229–230).

**Traps.** Dinner rule = backward *reasoning*, implemented by forward chaining. A rule edits only part of the state. Speed of the sort rule depends on strategy (2 vs 4).

**In the book.** p. 228 Fig 6.16 and the OPS5 rule; p. 229 the chaining/reasoning paragraph; p. 230 top.

**Check yourself.** (1) Why j > i, not j ≠ i? (2) Dinner rule: reasoning direction, chaining used? (3) On [2 1 3], CS size and firings?

Answers: (1) j ≠ i would also match in-order pairs reversed and swap them back: no termination. (2) Backward reasoning; implemented with forward chaining. (3) One instance; one firing under any strategy.

---

## 6.5 XCON (pp. 230–231)

R1 → XCON (eXpert CONfigurer), McDermott 1980, for DEC, configured VAX orders; OPS5; >80,000 orders, >95% accuracy by 1986. Forward chaining from requirements to configuration, **no backtracking**. Two kinds of knowledge (Jackson 1986): components (voltage, amperage, pinning type, ports; separate database) and constraints (rules forming and extending partial configurations). Footnotes 4–5: R1 paper's 1999 AAAI Classic Paper Award; VAX = Virtual Address eXtension.

Component record RK611* (p. 230): class UNIBUS MODULE · type DISK DRIVE · supporter YES · priority level BUFFERED NPR · transfer rate 212 … (the book spells it "TRASFER").

Fig 6.17 (p. 231), rule DISTRIBUTE-MB-DEVICES-3, in our words: IF (1) the active context is "distribute the massbus devices", (2) some single-port disk drive is not yet assigned to a massbus, (3) no dual-port disk drive is still unassigned, (4) it is known how many devices each massbus should support, (5) some massbus already has a disk drive and should take more, (6) the cable type joining the drive to the device before it is known, THEN assign that drive to that massbus.
Fig 6.17, p. 231.

Rules grouped in rule sets per subtask; first condition names the **context**; only that set can match (cheaper Match); contexts as data give a backward-reasoning flavour. Tasks (p. 231): 1 check the order; 2 configure the CPU; 3 configure unibus modules; 4 configure panelling; 5 floor plan; 6 cabling. Contexts are activated in order like a relay baton; McDermott: that is how experts worked.

**Check yourself.** (1) Which condition is a negated pattern? (2) How do contexts help?
Answers: (1) condition 3, no unassigned dual-port drive: do dual-port drives first. (2) Only the active context's rules can match; the context is a subgoal stored as data.

---

## 6.6 Rule based expert systems (pp. 231–232)

Three components: (1) **set of rules** = long-term memory (Newell 1973), pattern–action associations; a rule whose pattern matches is ready to fire. (2) **working memory** = short-term memory, made of WMEs, each with a time stamp (sequence number). (3) **inference engine**: domain independent, runs the cycle of §6.6.3.

```
Rules (LTM) ─┐
             ├─> Match ─(conflict set)─> Resolve ─(one instance)─> Execute ─┐
WM (STM) ────┘                                                              │
   ^────────────────── make / modify / remove ──────────────────────────────┘
```

---

## 6.6.1 Working memory (pp. 232–233)

Class: `(classname attribute-name-1 attribute-name-2 … attribute-name-k)`.
```
; one WME of this class per playing card
(literalize card-rank
    suit         ; spades | hearts | diamonds | clubs   (or s h d c)
    card         ; a  k  q  j  10 ... 2
    rank         ; 1 = highest card ... 13 = lowest
    int-rank     ; internal rank
    will-win     ; which winner it is, counting from the top
    tempo        ; losers above this card
    player       ; north | south | east | west   (or N S E W)
    points       ; high-card points, 0 to 4
    rankclass    ; rank by trick-taking value: a king with the ace above it is class 1
    played       ; yes | no
    updated)     ; yes | no | marked | ranked
```
Our listing — adapted from pp. 232–233 (same attributes; comments ours).
52 instances of card-rank. **Rank 1 = top card (ace).** WME: `(classname ^attribute-name-1 value-1 … ^attribute-name-m value-m)`, m ≤ k (the book's box misprints this). Not all attributes need values; order irrelevant (compiled network); white space ignored.
```
(card-rank ^card 9 ^suit spades ^player north ^played no)
(card-rank ^player south ^card a ^suit spades ^rank 1)
```
Trap: time tags are assigned by the engine; modify gives a new one.

Check: (1) unvalued attributes of WME 2? → int-rank, will-win, tempo, points, rankclass, played, updated. (2) Same content made twice = two WMEs with different tags.

---

## 6.6.2 Rules (pp. 233–236)

```
(p rule-name          ; p = production
    pattern-1         ; left-hand side: one or more patterns;
    pattern-2         ;   any of them except the first may be negated with -
    ...
    pattern-p
  -->                 ; right-hand side:
    action-1          ;   actions, run in order when the rule fires
    ...
    action-r)
```
Pattern = equal to or generalisation of a WME; may be negated "–" except the first; may be named. **Match definition (p. 234):** positive if for every attribute of the pattern there is a matching attribute in the WME whose value satisfies the slot's constraints.

| Pattern | WME 1 | WME 2 |
|---|---|---|
| `(card-rank ^suit spades)` | ✓ | ✓ |
| `(card-rank ^suit <x>)` | ✓ | ✓ |
| `(card-rank ^suit spades ^player << south north >>)` | ✓ | ✓ |
| `(card-rank ^player south ^rank {<n> > 0 < 5})` | ✗ | ✓ |
| `(card-rank ^player south ^rank {<n> = 1})` | ✗ | ✓ |
| `(card-rank ^player south ^rank < 2)` | ✗ | ✓ |

(The book writes the class as `card`/`cards`; we write `card-rank`.) Negation: –p satisfied if no WME matches p.

```
1  ; record south's highest unplayed card in each suit
2  (p top-card
3      (card-rank ^suit <s> ^player south ^rank <r> ^card <c> ^played no)    ; a candidate card ...
4     -(card-rank ^suit <s> ^player south ^rank < <r> ^played no)            ; ... with no higher one left
5    -->
6      (make highest-card ^player south ^suit <s> ^card <c> ^rank <r>))
```
Our listing — adapted from p. 235.
L3 candidate card; L4 no unplayed south card in the same suit with a smaller rank number (= higher); L6 record it. Fires 4 times (once per suit) thanks to refractoriness; with `<p>` it would fire for all four players.

Trace [ours]: WM 1 ♠7 r8, 2 ♠K r2, 3 ♥3 r12, 4 ♥A r1, 5 ♦Q r3, 6 ♣2 r13, 7 ♣9 r6 (south), 8 ♠A (north). Instances: 2, 4, 5, 7 (1 blocked by ♠K, 3 by ♥A, 6 by ♣9; north's ♠A ignored). Four firings make WMEs 9–12. Refractoriness off → same instance fires for ever.

```
1  ; a card has been played: retire its highest-card record
2  (p update-top-card
3      (played ^card <c> ^player <p> ^suit <s>)           ; pattern 1: card <c> was just played
4      (card-rank ^card <c> ^player <p> ^suit <s>)        ; pattern 2: that card's own WME
5      (highest-card ^card <c> ^player <p> ^suit <s>)     ; pattern 3: it was the recorded top card
6    -->
7      (remove 3)                                         ; drop the stale highest-card record
8      (modify 2 ^played yes))                            ; and mark the card as played
```
Our listing — adapted from p. 235.
L7 deletes the highest-card WME (pattern 3); L8 sets played yes on the card-rank (pattern 2). Named version (adapted from p. 236, names used the right way round):
```
(p update-top-card                                     ; the same rule, with named patterns
    (played ^card <c> ^player <p> ^suit <s>)
    {<pc> (card-rank ^card <c> ^player <p> ^suit <s>)}
    {<hc> (highest-card ^card <c> ^player <p> ^suit <s>)}
  -->
    (remove <hc>)                                      ; = (remove 3)
    (modify <pc> ^played yes))                         ; = (modify 2 ^played yes)
```
**Misprint in the book:** it prints `(remove <pc>) (modify <hc> ^played yes)`; the correct `(remove <hc>) (modify <pc> ^played yes)` is used above. Other actions: compute, openfile, closefile, write, accept, crlf.

Check: (1) `(card-rank ^suit <x> ^player <x>)` vs WME 2? → no, <x> can't be spades and south. (2) Why can't the first pattern be negated? → an instance needs a real WME to start from [our explanation]. (3) After ♠K is played, top-card fires again for spades? → yes, a new instance on the next unplayed spade.

---

## 6.6.3 Inference engine (pp. 236–238)

```
 1  ForwardChaining(Rules, WM)                 // the inference engine's cycle
 2  loop
 3      // Match
 4      CS ← every instance (rule-name t1 t2 … tk) of a rule whose LHS is satisfied by WM
 5           // ti = time tag of the WME that matched pattern i
 6      if CS is empty
 7          stop
 8      // Resolve
 9      chosen ← the element of CS ranked first by the conflict-resolution strategy
10      // Execute
11      apply the RHS of chosen to WM (make / modify / remove) and do its input/output
```
Our pseudocode for the engine's cycle — follows Khemani §6.6.3 (p. 236), where it is three numbered steps.
Execute easy; Match costs time; Resolve is the strategy. Match ≈ MoveGen; Resolve ≈ search strategy; hill climbing in a dynamic state space; rule order ≈ DFS.

OPS5 criteria, in order (p. 237): **Refractoriness** (an instance fires once; fn 7: neuron's refractory period); **Recency** (most recent data first); **Specificity** (more attributes in LHS first). Together = **LEX**. **MEA**: recency of the first pattern first, ties → LEX.

Recency compared [OPS5 practice]: tags sorted newest first, compared position by position; first difference wins; longer list wins on equal prefix.

**Block rules' CS after 13 WMEs:**

| Instance | tags (pattern order) | newest first | first pattern | attributes |
|---|---|---|---|---|
| greenPyramid, x=A | 11 1 5 6 | 11 6 5 1 | 11 | 10 |
| cylinder, x=B | 12 2 9 10 | 12 10 9 2 | 12 | 9 |

Rule order → greenPyramid; LEX → cylinder (12 > 11); MEA → cylinder; specificity alone [ours] → greenPyramid. Then the other fires; then CS empty (both refractory). 2 firings.

Default rules (p. 237):
```
; the default: whoever is to bid, passes
(p pass-rule
    (turn-to-bid ^player <x>)
  -->
    (make bid ^player <x> ^bidName pass))

; open 1 no-trump: 15 to 17 points, balanced hand, and nobody has bid yet
(p 1N-opening
    (turn-to-bid ^player <x>)
    (hand ^player <x> ^points << 15 16 17 >> ^shape balanced)
   -(bid)
  -->
    (make bid ^player <x> ^round 1 ^type opening ^bidName notrump ^denomination 1))
```
Our listing — adapted from p. 237 (bracket closed, `make` in OPS5 form).
Trace [our WMEs: 1 turn-to-bid south, 2 hand south 16 balanced]: rule order → pass-rule fires, then 1N blocked by -(bid): south passes (wrong). LEX/MEA/specificity → 1N-opening fires (specificity 4 vs 1, recency (2 1) vs (1)), then pass-rule still in CS and fires: south bids 1NT and also passes [our observation: the default must be removed, e.g. remove turn-to-bid in 1N's RHS or add `-(bid ^player <x>)` to pass-rule].

Priorities (p. 238):
```
; (priority <class-name> <value>)          a bigger value wins
(priority top-level-rule   120)
(priority higher            60)
(priority high              50)
(priority low              -50)
(priority lower            -60)
(priority lowest          -100)

; (rule-priority <rule-name> <class-name>)
(rule-priority 1N-opening          high)
(rule-priority Minor-suit-opening  low)
```
Adapted from p. 238 (layout and comments ours).
1N-opening preferred over Minor-suit-opening regardless of built-in strategies.

Traps: refractoriness = same rule + same WMEs; modify makes new instances. Recency uses time tags. MEA = first pattern's tag first. Specificity counts LHS attributes.

Check: (1) (14 3 2) vs (14 7)? → (14 7) wins (7 > 3). (2) MEA tie on first tag? → LEX. (3) Why does top-card need refractoriness and interchange not? → interchange's RHS destroys its own match; top-card's does not.

**Stepper (HTML only):** programs Blocks (book), Sort [3 4 1 2], Bidding, top-card [our data]; strategies LEX, MEA, rule order, specificity-first [ours]; refractoriness toggle.

---

## 6.6.4 Sample bridge rules (pp. 238–241)

From Khemani (1989), declarer play. Kinds: expert plays, pattern recognition, book-keeping.

| Rule | Kind | English |
|---|---|---|
| could-be-fourth-best (239) | inference from convention | West's lead fits "fourth best" → infer East holds <diff> cards above it, West 3, and the suit break |
| honour-led (239) | recognition | honour led and the next two ranks are with E–W → honour lead; West has them too |
| constructing-entry-map (240) | survey | N/S top card + lower partner card in suit → record an entry (once, by negation) |
| try-bath-coup (240) | expert play | West leads rank 2 with conditions → duck one round (Bath coup) |
| deciding-winner (240–241) | book-keeping | after four cards, highest card of the suit led wins; record and print |

```
; ---- could-be-fourth-best (p. 239): an inference from a leading convention
(p could-be-fourth-best
    {<oc> (outstanding-cards <n>)}                       ; how many cards are still out
    (card-rank ^card <c> ^played lead ^player <west> ^rank <r> ^suit <suit>)   ; the card led
    (partner ^of <west> ^is <east>)
    (card-rank ^player << north south >> ^suit <suit> ^played no
               ^rank {<rc> < <r>}                        ; one of our unplayed cards above <c>
               ^int-rank {<ir> <= <n>})                  ;   whose internal rank is at most <n>
   -(card-rank ^player << north south >> ^suit <suit> ^played no
               ^rank {< <r> > <rc>})                     ; and none of ours ranks between the two
    (opponents ^hold {<kk> >= 3} ^cards-of <suit>)       ; opponents hold 3 or more of the suit
  -->
    (remove <oc>)
    (bind <diff> (compute <n> - <ir>))
    (write record ..could be fourth best..)
    (make inference ^player <east> ^has-cards <diff> ^above <c> ^rank <r> ^suit <suit>)
    (make inference ^player <west> ^has-cards 3 ^above <c> ^rank <r> ^suit <suit>)
    (make inference ^suit <suit> ^breaks (compute 1 + <kk> - <diff>) ^and <diff> ^or better)
    (make type-of ^lead fourth-best))
(rule-priority could-be-fourth-best opponents-card)

; ---- honour-led (p. 239): recognising the shape of the opening lead
(p honour-led
    (card-rank ^card << a k q j >> ^played lead ^player <west> ^suit <suit> ^rank <rank>)
    (one ^plus <rank> ^is <second>)                      ; <second> = <rank> + 1, by lookup
    (card-rank ^player ew ^rank <second> ^suit <suit> ^card <jack>)
    (one ^plus <second> ^is <third>)                     ; <third> = <second> + 1
    (card-rank ^player ew ^rank <third> ^suit <suit> ^card <ten>)
  -->
    (make type-of ^lead honour)
    (write record ..an honour lead.. <west> should have the <jack> and <ten> as well..)
    (make inference ^player <west> ^has <ten> ^suit <suit> ^rank <third>)     ; the weaker inference
    (make inference ^player <west> ^has <jack> ^suit <suit> ^rank <second>))
(rule-priority honour-led opponents-card)

; ---- constructing-entry-map (p. 240): surveying entries between the two hands
(p constructing-entry-map
    (pick ^patterns <suit>)                              ; the suit being surveyed
    (card-rank ^player {<player> << north south >>} ^rankclass 1 ^rank <rank>
               ^card <card> ^suit <suit> ^played no)     ; a top-class card in one hand ...
    (partner ^of <player> ^is <partner>)
    (card-rank ^player <partner> ^card <entry> ^played no
               ^suit <suit> ^rank {<r> > <rank>})        ; ... and a lower card in the other
   -(entry ^from <entry> ^to <card> ^of <suit>)          ; not recorded yet
  -->
    (make entry ^from <entry> ^to <card> ^of <suit> ^hand <player> ^rank <r> ^used no ^played no))
(rule-priority constructing-entry-map pick-patterns)

; ---- try-bath-coup (p. 240): an expert play
(p try-bath-coup
    (card-rank ^played lead ^player <west> ^suit <suit> ^rank 2)    ; the king-rank card is led
   -(lead-trick ^of <suit>)
    (solidity ^suit <suit> ^rankclass 1 ^cards 1)
    (solidity ^suit <suit> ^rankclass 4 ^cards 1)
    (sequence-is ^plays <west> ^after <south>)
    (card-rank ^suit <suit> ^player <south> ^rank 4 ^played no)     ; South holds the jack-rank card
    (holding ^suit <suit> ^hrc 1 ^length > 2)
    (holding ^player <south> ^suit <suit> ^length > 2)
    (tricks ^leeway >= 1)                                           ; a trick to spare
  -->
    (write record ..let me try a bath coup..)
    (make encourage <suit>)
    (make lead-trick ^of <suit>)
    (make duck ^rounds 1 ^of <suit>))
(rule-priority try-bath-coup opponents-card)

; ---- deciding-winner (pp. 240-241): book-keeping at the end of a trick
(p deciding-winner
    (context ^for playing)
    (four cards over)
    {<f> (follow-suit ^to {<suit> << spades hearts diamonds clubs >>})}
    (current-trick ^suit {<suit> << spades hearts diamonds clubs >>}
                   ^card <card> ^rank <rank> ^player <winner>)
   -(current-trick ^suit <suit> ^rank < <rank>)          ; no higher card of the suit in the trick
    (trick ^number <n>)
  -->
    (make winner ^of-trick <n> ^player <winner> ^card <card> ^suit <suit>)
    (write record (crlf) (tabto 20) TRICK <n> WAS WON BY <winner> (crlf)
                         (tabto 20) WITH THE <card> OF <suit> (crlf))
    (remove <f>))
(rule-priority deciding-winner trick-accounting)
```
Our listing of the five rules — adapted from pp. 239–241: same patterns, tests, actions and output text; our layout and comments; names and conjunctions written with braces (the book mixes { } and ( )).

Patterns [ours]: maximum by negation; "don't do it twice" by negation; arithmetic by matching `(one ^plus …)`.

Check: (1) which line of deciding-winner ensures the highest card? → the negated current-trick pattern. (2) why remove `<oc>`? → consume it so stale data cannot trigger again.

---

## 6.6.5 Matching rules with data (p. 241)

```
(p some-rule
    (card-rank ^rank > 1)        ; any card except an ace
  -->
    ...some actions...)
```
52 cards → 48 instances (non-aces), 52 tried. R rules × K patterns × M WMEs = **M·R·K** comparisons **per cycle**. Match = 80–90% of run time → Forgy's Rete. Blocks example [our arithmetic]: 13·4·4 = 208 in cycle 1; 14·4·4 = 224 in cycle 2.

---

## 6.6.6 Rete (pp. 242–245)

Fig 6.18: Rules + WM → Match algorithm → Conflict set (independent representations). Observations (p. 242): (1) patterns share tests (`(card-rank ^suit spades ^player south ^rank 1)` and `… ^rank 3` share two tests) — test once; (2) firing changes few WMEs (modify = remove + add) — carry the CS forward, change only what changed. Net = compiled rules + distributed WME memory; more space, much less time.

Tokens `<+WME>`, `<–WME>` (Fig 6.19: changes in WM → Rete → changes in CS). Positive tokens may complete a LHS → instance added; negative tokens cancel → instance removed; reversed for negated patterns.

**Alpha nodes** (discrimination net): test one attribute; token resides at the node before the test it fails. Fig 6.20:
```
token in
   └─ class = card-rank      <+(card-rank ^player east …)> stays here
        ├─ Player = south
        └─ Player = north    <+(card-rank ^player north …)> reaches here
```
**Beta nodes** (assimilative net, circles): pull tokens from two parents (footnote 12: generalisable to more), keep them, pass a compound token on when shared variables agree; copies to each beta child. Alpha: one parent, many children; beta: two parents, children = beta or rule nodes. Fig 6.21: `<+(card-rank ^player south)>` and `<+(turn ^of south)>` join at B1 (`<var> = <var>?`) → B4 waits for its left branch; a copy at B3 waits for B2; when B3 completes, rule RuleName enters the CS.

**Recipe [ours]:** alpha tree with shared prefixes ending in memories; beta joins on shared variables, shared between rules when identical; last join → rule node; run: test all children, store at memories, at joins store and compare with the other input's memory, pass pairs down.

Traps: alpha = one attribute, constant tests; inter-pattern tests live in beta nodes; joins keep unpaired tokens; nets are not unique.

---

## 6.6.7 Execution (pp. 245–246)

```
 1  ForwardChainingWithRete(Rules, WM)
 2  net ← compile Rules into a Rete network                  // done once, before any cycle
 3  tokens ← a token <+w> for every WME w in WM
 4  loop
 5      // Match, incrementally: only the new tokens are pushed through the net
 6      for each token in tokens
 7          pass it from the root down every alpha node whose test it passes
 8          at a beta node, store it (a copy for each beta node that wants it) to wait for a partner;
 9              when the partner arrives, the two travel on together as one compound token
10          a compound token that reaches a rule node adds an instance to CS (or removes one)
11      // Resolve
12      if CS is empty
13          stop
14      chosen ← the element of CS picked by the conflict-resolution strategy
15      // Execute
16      fire chosen;  tokens ← the <+w> and <–w> tokens made by its RHS
```
Our pseudocode — follows Khemani §6.6.7 (pp. 245–246), three numbered steps in the book.
Negative tokens left as exercise; sketch [ours]: follow the same path, delete the WME from its memory, delete compound tokens containing it, remove CS instances that used it. Fn 13: Forgy's faster versions unpublished (commercial). Parallel OPS5 (Gupta et al. 1986, 1989).

---

## 6.6.8 The blocks example (pp. 246–248)

Wand rule in English (p. 246; fn 14 jokes about Hogwarts): a named block with a round base of area 1, a black curved tapering side and a pointed top is a wand.
```
; Rule 1: square base larger than 1, green sloping plane sides, pointed top
(p greenPyramid-rule
    (block ^name <x>)
    (base ^block <x> ^shape square ^area > 1)
    (side ^block <x> ^angle < 90 ^surface plane ^colour green)
    (top  ^block <x> ^surface point)
  -->
    (make class ^block <x> ^type greenPyramid))

; Rule 2: round base larger than 1, vertical curved side, flat top
(p cylinder-rule
    (block ^name <x>)
    (base ^block <x> ^shape circle ^area > 1)
    (side ^block <x> ^angle 90 ^surface curved)
    (top  ^block <x> ^surface flat)
  -->
    (make class ^block <x> ^type cylinder))

; Rule 3: round base of area 1, black tapering curved side, pointed top
(p wand-rule
    (block ^name <x>)
    (base ^block <x> ^shape circle ^area 1)
    (side ^block <x> ^angle < 90 ^surface curved ^colour black)
    (top  ^block <x> ^surface point)
  -->
    (make class ^block <x> ^type wand))

; Rule 4: round base larger than 1, vertical curved side, spherical top
(p dome-rule
    (block ^name <x>)
    (base ^block <x> ^shape circle ^area > 1)
    (side ^block <x> ^angle 90 ^surface curved)
    (top  ^block <x> ^surface spherical)
  -->
    (make class ^block <x> ^type dome))
```
Our listing of the four rules — adapted from pp. 246–247: exactly the book's patterns, tests and actions (Fig 6.22 and the traces depend on them); comments ours, `make` in OPS5 form.

WMEs (p. 247): 1 (base ^block A ^shape square ^area 20) · 2 (base ^block B ^shape circle ^area 20) · 3 (base ^block C ^shape circle ^area 1) · 4 (side ^block C ^angle 85 ^surface curved ^colour black) · 5 (side ^block A ^angle 45 ^surface plane ^colour green) · 6 (top ^block A ^surface point) · 7 (top ^block C ^surface point) · 8 (top ^block D ^surface point) · 9 (side ^block B ^angle 90 ^surface curved) · 10 (top ^block B ^surface flat) · 11 (block ^name A) · 12 (block ^name B) · 13 (block ^name D).

By hand: A = green pyramid, B = cylinder, C wand-like but no name WME, D only name + top. CS = 2 instances.

Fig 6.22 network (all joins on <x>):
```
token in
├─ class = base
│   ├─ area > 1 ─┬─ shape = square ─ block=<x> [1]  ───────────────┐
│   │            └─ shape = circle ─ block=<x> [2]  ──┐            │
│   └─ area = 1 ── shape = circle ─ block=<x> [3] ─┐  │            │
├─ class = side                                    │  │            │
│   ├─ angle < 90 ─┬─ curved ─ colour=black ─ block [4] ─J4(base1⋈black)──> W
│   │              └─ plane ── colour=green ─ block [5] ─────────────────> GP
│   └─ angle = 90 ── curved ─ block [9] ───────── J5(base>1circle⋈side90) ─> DM, CY
├─ class = block ── name=<x> [11 12 13] ─> J1, J2, J3
└─ class = top
    ├─ surface = point ───── block [6 7 8] ─> J1 (name⋈point) ─> GP, W
    ├─ surface = spherical ─ block []      ─> J2 (name⋈spherical) ─> DM
    └─ surface = flat ────── block [10]    ─> J3 (name⋈flat) ─> CY
GP = J1 ⋈ square ⋈ green (3 parents) -> greenPyramid rule
W  = J4 ⋈ J1 -> wand rule;  DM = J5 ⋈ J2 -> dome rule;  CY = J5 ⋈ J3 -> cylinder rule
```

Token trace (script):

| +t | path | tests | beta events | CS |
|---|---|---|---|---|
| 1 | base › area>1 › square › block | 9 | waits at GP | |
| 2 | base › area>1 › circle › block | 9 | waits at J5 | |
| 3 | base › area=1 › circle › block | 8 | waits at J4 | |
| 4 | side › <90 › curved › black › block | 10 | J4 pairs (4 3) C → waits at W | |
| 5 | side › <90 › plane › green › block | 10 | waits at GP | |
| 6 | top › point › block | 8 | waits at J1 | |
| 7 | same | 8 | waits at J1 | |
| 8 | same | 8 | waits at J1 | |
| 9 | side › =90 › curved › block | 8 | J5 pairs (9 2) B → waits at DM and CY | |
| 10 | top › flat › block | 8 | waits at J3 | |
| 11 | block › name | 5 | J1 (11 6) A → GP completes (11 6 1 5) A; waits at W, J2, J3 | + greenPyramid A |
| 12 | block › name | 5 | J3 (12 10) B → CY completes (9 2 10 12) B; waits J1, J2 | + cylinder B |
| 13 | block › name | 5 | J1 (13 8) D → waits at GP, W; waits J2, J3 | |

Total 101 alpha tests (all children of each node tested).

Final memories: name 11 12 13; top-point 6 7 8; flat 10; J1 out (11 6)A, (13 8)D, unpaired 12; J2 names 11 12 13 waiting; J3 out (12 10)B, 11 13 unpaired; J4 (4 3)C; J5 (9 2)B; GP (11 6 1 5)A complete, (13 8)D waiting [figure prints "4 13" — should be 8 13]; W (4 3)C, (11 6)A, (13 8)D waiting; DM (9 2)B waiting; CY (9 2 10 12)B complete.

CS: (greenPyramid-rule 11 1 5 6) x=A, (cylinder-rule 12 2 9 10) x=B (figure order 11 6 1 5 and 9 2 10 12).

Why Rete wins [ours]: 101 tests once vs 208 per cycle; a fired rule's `(class …)` WME costs 4 tests vs 224; adding `(block ^name C)` (step 14) costs 5 tests and puts wand C (14 3 4 7) in the CS; removing 10 (step 15) costs 8 tests and drops cylinder. Price: copies (WME 11 sits in the name memory and four compound tokens).

Traps: C has no name → no wand instance; D waits for ever; "shared" = one node for several rules.

Check: (1) +(top ^block B ^surface spherical)? → 8 tests; J2 pairs with 12; DM completes with (9 2) → dome B enters CS. (2) WME 4's memory/tests? → side curved black, 10. (3) brute force per cycle? → 208; Rete only processes changes.

---

## 6.7 Discussion (pp. 247–251)

- Decomposition: backward reasoning → And/Or search (Ch 6, 7, 12). Production systems run forward along the arrow, so forward chaining can implement goal-directed reasoning; backward chaining returns in planning and theorem proving.
- Data-driven reasoning: pattern-directed inference systems (Waterman & Hayes-Roth 1978); often more appropriate (XCON). OPS5, OPS83, SOAR (Laird et al. 1987); after Dendral, XCON, MYCIN (Shortliffe 1976), a flurry of expert systems.
- Lure: computing people write the engine, domain people the "business logic"; unlike Fig 2.2 where the user wrote domain functions.
- Direction: much data → few goals: forward; very many goals: backward. Kowalski (1979) and others: humans often reason backward.
- Vision: Ramachandran quote; ~1/3 of the brain on vision, ~30 areas; selective deficits (faces vs voice; speed vs number plate). Old pathway forward; new pathway (visual cortex) hypothesises and confirms (fn 15). Illusion Fig 6.23 (young/old woman, German postcard 1888, fn 16). Patient pointing correctly 99% at what he "cannot see". Frog sees only moving insects. BBC experiment: swapped direction-asker unnoticed (Wiseman; fn 17).
- Close: knowledge is the key, for perception and problem solving.

Check: (1) 3 symptoms, 5,000 diseases → compare branching; few data/many goals suggests forward from symptoms, then backward to confirm [our application]. (2) Old pathway = evidence of forward processing.

---

## Summary

Rules forward (6.4); XCON (6.5); rules + WM + engine (6.6); OPS5 WMEs, patterns, negation, make/modify/remove (6.6.1–2); Match–Resolve–Execute = hill climbing; LEX, MEA, priorities, default rules (6.6.3); M·R·K, 80–90% (6.6.5); Rete alpha/beta, tokens, incremental (6.6.6–7); blocks CS greenPyramid A, cylinder B (6.6.8); forward vs backward, vision (6.7).

## Properties

| Method | Guarantee / cost | Caveats | p. |
|---|---|---|---|
| FC engine | one firing per cycle; stop on empty CS | no backtracking | 236 |
| interchange | sorts | firings depend on strategy | 229 |
| rule order | simple | ≈ DFS; bad for defaults | 236–237 |
| refractoriness | instance fires once | modify creates new instances | 237 |
| recency | continues the thread | tags newest first | 237 |
| specificity | specific before general | count LHS attributes | 237 |
| LEX / MEA | OPS5 orders | MEA: first pattern first | 237 |
| priorities | override | before built-ins | 238 |
| brute force | complete CS | M·R·K per cycle | 241 |
| Rete | same CS incrementally | extra space; not unique | 242–247 |

## Khemani vs Russell & Norvig [our characterisation]

| Topic | Khemani | R&N / common |
|---|---|---|
| chaining | mechanism vs reasoning direction separated; 4 combinations | forward chaining ≈ data-driven; backward ≈ goal-directed (definite clauses) |
| rules | OPS5 with delete/modify | logical implications that only add facts |
| conflict resolution | LEX, MEA, priorities spelled out | brief |
| Rete | alpha/beta nodes, ± tokens | alpha/beta memories, partial matches |
| search view | Match = MoveGen; hill climbing | inference view |

## Misprints and doubtful readings

| p. | Printed | Meant | Conf. | Verified on the page |
|---|---|---|---|---|
| 228 | `^ index {j > i} ^ value (M < N)` | `{<j> > <i>}`, `{<M> < <N>}` | high | 250 dpi |
| 230 | TRASFER RATE | TRANSFER | high | 220 dpi |
| 233 | WME box = class box (…-k) | `^attr-1 value-1 … ^attr-m value-m`, m ≤ k | high | 220 dpi |
| 234 | class `card`/`cards` | `card-rank` | high | 200 dpi |
| 236 | `(remove <pc>) (modify <hc> …)` | `(remove <hc>) (modify <pc> …)` | high | 220 dpi |
| 237 | pass-rule missing `)` | close `(p` | high | 220 dpi |
| 235, 246–247 | `(make (class …))` | OPS5 `(make class …)` | medium | 220 dpi |
| 248 | "4 13 <x>=D" at GP join | "8 13" | med-high | 600 dpi + script |
| 248 | name⋈point labelled 12, 13 | only 12 unpaired | medium | 600 dpi |
| 254 | Ex 12 Rules 1–2 missing; `^` missing | printing loss | high | 200 dpi |

## Exercises (pp. 251–255) — all answers derived by us

- **1–6**: And/Or, AO* (Figs 6.24–6.27) → [Week 9 page](../week-09-goal-trees.html#ex). None spans both halves.
- **Exercises 7–8 (p. 253)**: build a Rete net with node memories, then a forward-chaining engine around it. Outline: alpha {test, children, memory}, beta {parents, per-input tokens, children/rule}, CS list, WM with tag counter; add/remove as in §6.6.6–6.6.7; run N = repeat {halt if CS empty; order CS; fire top; turn RHS into ± tokens}.
- **Exercise 9 (p. 253)**: choosing a right-hand side for the rule `(p what-does-this-rule-do (inst ^number <n>) -(inst ^number {<m> < <n>}) --> (assert ...))` (adapted). It matches the **minimum**. RHS `(make minimum ^number <n>)`; or `(write <n>) (remove 1)` prints all numbers in increasing order (script: 5 2 9 1 7 → 1 2 5 7 9).
- **Exercise 10 (pp. 253–254)**: totalling and ranking marks by rules [our rules; script-verified on 4 students, all strategies]:
```
(p total-marks
   (Total ^name <s> ^totalMarks -1)
   (Marks ^subject physics   ^student <s> ^scored <p>)
   (Marks ^subject chemistry ^student <s> ^scored <c>)
   (Marks ^subject math      ^student <s> ^scored <m>)
→  (modify 1 ^totalMarks (compute <p> + <c> + <m>)))
(p start-ranking
   (Total ^totalMarks > -1) -(Total ^totalMarks -1) -(ranker)
→  (make ranker ^next 1))
(p rank-best-unranked
   (ranker ^next <k>)
   (Total ^name <s> ^rank 0 ^totalMarks <t>)
  -(Total ^rank 0 ^totalMarks > <t>)
→  (modify 2 ^rank <k>) (modify 1 ^next (compute <k> + 1)))
```
- **Exercise 11 (p. 254)**: five fare rules in English and their shared tests. infant: child < 5 travelling with a different person ≥ 5; child: 5–11 anywhere; student: < 25 to home or school; games: sportsman to games; arjuna: sportsman with Arjuna award anywhere. Alpha sharing: inst→type=child (R1, R2), type=sportsman (R4, R5); age→ ≥5 (R1's y, R2), <5, <12, <25; traveling→to games / to home|school / any; awardee→Arjuna. Beta joins on <x>; R1's `<y> <> <x>` is a beta test.
- **Exercise 12 (p. 254)**: token placement and the CS. Only Rule 3 is printed: age memory holds tokens 1 (Ramu 17) and 2 (Ramesh 36); self-join with `ageY > ageX`: only (x=Ramu, y=Ramesh). CS = {(younger-Than 1 2)} → `(younger ^than Ramesh ^is Ramu)` (script-verified). Tokens 3–5 fail at the root of Rule 3's net. [our guess] tau = father's elder brother; missing Rule 2 needs Mahesh's age, not given.
- **Exercise 13 (p. 255)**: transitivity of "younger" (our rule): `(p younger-transitive (younger ^than <y> ^is <x>) (younger ^than <z> ^is <y>) -(younger ^than <z> ^is <x>) → (make younger ^than <z> ^is <x>))` (script: chain a<b<c<d closes in 3 firings to 6 facts).
- **Exercises 14–16 (p. 255)**: design: list WME classes first, then rules, then priorities (loan: reject/approve/refer default; tic-tac-toe: win > block > centre > corner > side by priority; emergency: high-priority "call hospital" rule).

## Web resources (checked)

- https://en.wikipedia.org/wiki/Rete_algorithm
- https://en.wikipedia.org/wiki/OPS5
- https://en.wikipedia.org/wiki/Xcon
- https://en.wikipedia.org/wiki/Production_system_(computer_science)
- https://en.wikipedia.org/wiki/Forward_chaining
- https://nptel.ac.in/courses/106106226 (the course page, with the lectures)

## Glossary

production/rule (227) · forward/backward chaining (229) · forward/backward reasoning (229) · pattern-directed inference system (229, 248) · expert system, inference engine, shell (230–232) · context (231) · WM, WME, class (232) · time tag (232, 247) · literalize (232) · variable, disjunction, conjunction, negation (234) · make/modify/remove (235) · Match/Resolve/Execute (236) · conflict set (236) · refractoriness, recency, specificity, LEX, MEA (237) · default rule (237) · priority (238) · Rete (242) · token (243) · alpha node (243) · beta/join node (244) · rule node (244).


---

Unofficial study notes for the NPTEL course *AI: Search Methods for Problem Solving* (Prof. Deepak Khemani) and the textbook Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013). Not affiliated with NPTEL, IIT Madras or the publisher. Algorithms are presented in our own words; figure, section and page references point to the book.
