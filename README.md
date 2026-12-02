# AI Search Methods, week by week

Unofficial study notes for the NPTEL course **AI: Search Methods for Problem Solving** (Prof. Deepak Khemani, IIT Madras) and its textbook, Deepak Khemani, *A First Course in Artificial Intelligence* (McGraw Hill Education, 2013).

**Read them as a website: https://leejsc.github.io/ai-search-methods-notes/**

Each week's page tries to make the algorithms feel obvious rather than memorised: the problem a method solves, how you would invent it, pseudocode explained line by line, a fully traced worked example, the properties derived rather than stated, the traps, and interactive step-throughs you can run in the browser.

| Week | Topic | Book | Notes | Printable |
|---|---|---|---|---|
| — | Reading the pseudocode (lists, node pairs, stacks, queues, sets) | all | [Toolkit](https://leejsc.github.io/ai-search-methods-notes/toolkit.html) | [md](print/toolkit.md) |
| 2 | State space search: DFS, BFS, DFID | Ch 2 | [Week 2](https://leejsc.github.io/ai-search-methods-notes/week-02-state-space-search.html) | [md](print/week-02-state-space-search.md) |
| 3 | Heuristic search, Hill Climbing, Tabu, Simulated Annealing | Ch 3, §4.1–4.2 | [Week 3](https://leejsc.github.io/ai-search-methods-notes/week-03-heuristic-search.html) | [md](print/week-03-heuristic-search.md) |
| 4 | Genetic Algorithms, TSP operators, Ant Colony Optimization | Ch 4 | [Week 4](https://leejsc.github.io/ai-search-methods-notes/week-04-population-search.html) | [md](print/week-04-population-search.md) |
| 5–6 | Branch & Bound, Dijkstra, A*, IDA*, RBFS, memory-bounded search | Ch 5 | [Weeks 5–6](https://leejsc.github.io/ai-search-methods-notes/weeks-05-06-optimal-paths.html) | [md](print/weeks-05-06-optimal-paths.md) |
| 7 | Minimax, Alpha-Beta, SSS*, B* | Ch 8 | [Week 7](https://leejsc.github.io/ai-search-methods-notes/week-07-game-playing.html) | [md](print/week-07-game-playing.md) |
| 8 | STRIPS, Goal Stack Planning, Partial Order Planning | Ch 7 | [Week 8](https://leejsc.github.io/ai-search-methods-notes/week-08-planning.html) | [md](print/week-08-planning.md) |
| 9 | AND/OR goal trees, AO* | Ch 6 §6.1–6.3 | [Week 9](https://leejsc.github.io/ai-search-methods-notes/week-09-goal-trees.html) | [md](print/week-09-goal-trees.md) |
| 10 | Rule-based systems, OPS5, Rete | Ch 6 §6.4–6.7 | [Week 10](https://leejsc.github.io/ai-search-methods-notes/week-10-rule-based-systems.html) | [md](print/week-10-rule-based-systems.md) |

There is also a [Study Guide](https://leejsc.github.io/ai-search-methods-notes/study-guide.html) with per-week checklists, the hand-trace traps and a list of misprints in the book.

## About the book references

- Section and figure numbers (§2.3, Fig 2.18) match every copy of the book.
- Page numbers (p.69) count pages of the digital edition the notes were checked against; a printed copy may be offset.
- The pseudocode here is **our own**: it follows the book's algorithms and conventions so that answers match the book, but it is written in our words with our own line numbers. No part of the book is reproduced beyond short cited quotations and the data of its worked examples.

## How these were made

Written by a student of the course with the help of an AI assistant (Claude) and checked against the book page by page. Every worked trace was re-run by a script and the step-throughs are tested against those scripts. Mistakes are still possible: please [open an issue](https://github.com/LeeJSC/ai-search-methods-notes/issues) if you find one.

Not affiliated with NPTEL, IIT Madras or the publisher.

## License

[CC BY-NC-SA 4.0](LICENSE) for the original notes, diagrams and code. The textbook is not included and remains the copyright of its author and publisher.
