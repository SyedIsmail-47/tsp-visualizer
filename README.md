# 🗺️ TSP Visualizer — Interactive Travelling Salesman Problem Solver

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%2FCSS%2FJS-orange.svg)]()
[![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen.svg)]()
[![Algorithms](https://img.shields.io/badge/Algorithms-5-purple.svg)]()
[![Open in Browser](https://img.shields.io/badge/Open%20in-Browser-cyan.svg)]()

> A zero-dependency, single-file interactive visualizer for the **Travelling Salesman Problem (TSP)** — designed to teach algorithm design through animated, step-by-step graph execution across 5 different approaches.

---

## 📌 Table of Contents

- [What Is This?](#-what-is-this)
- [Live Demo](#-live-demo)
- [Scenarios](#-scenarios)
- [Algorithms Covered](#-algorithms-covered)
- [Features](#-features)
- [How to Use](#-how-to-use)
- [Algorithm Deep Dive](#-algorithm-deep-dive)
- [Complexity Summary](#-complexity-summary)
- [Project Structure](#-project-structure)
- [Learning Outcomes](#-learning-outcomes)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧠 What Is This?

The **Travelling Salesman Problem (TSP)** asks: *given a set of cities and distances between them, what is the shortest route that visits every city exactly once and returns to the starting point?*

It is one of the most famous **NP-hard problems** in computer science, studied for decades across combinatorics, operations research, and algorithm design.

This project visualizes **5 different approaches** to solving TSP — from naive brute force to intelligent dynamic programming — so you can watch each algorithm think, step by step, on a live animated graph.

**Built for:**
- 🎓 Students learning algorithms and data structures
- 👨‍🏫 Educators teaching algorithmic complexity
- 🧑‍💻 Developers who learn better by seeing than reading
- 📚 Anyone curious about how optimization problems are solved

---

## 🌐 Live Demo

> **Just open `index.html` in any browser. No server, no install, no dependencies.**

```bash
git clone https://github.com/YOUR-USERNAME/tsp-visualizer.git
cd tsp-visualizer
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or drag and drop `index.html` directly into your browser.

---

## 📦 Scenarios

The visualizer ships with two real-world inspired problems, both fully configurable.

### Scenario 1 — E-Commerce Delivery Route Optimization

An e-commerce warehouse must deliver packages to 4 locations and return. Find the shortest circuit.

| City | W  | A  | B  | C  | D  |
|------|----|----|----|----|-----|
| **W** | 0 | 10 | 15 | 20 | 25 |
| **A** | 10 | 0 | 35 | 25 | 17 |
| **B** | 15 | 35 | 0 | 30 | 28 |
| **C** | 20 | 25 | 30 | 0 | 12 |
| **D** | 25 | 17 | 28 | 12 | 0 |

**Start:** Warehouse (W) → Visit A, B, C, D → Return to W

---

### Scenario 3 — School Bus Route Planning

A school bus must pick up students from 5 stops with minimum total travel.

| Stop | School | S1 | S2 | S3 | S4 | S5 |
|------|--------|----|----|----|----|-----|
| **School** | 0 | 10 | 20 | 30 | 25 | 15 |
| **S1** | 10 | 0 | 12 | 18 | 22 | 28 |
| **S2** | 20 | 12 | 0 | 8 | 14 | 20 |
| **S3** | 30 | 18 | 8 | 0 | 10 | 16 |
| **S4** | 25 | 22 | 14 | 10 | 0 | 6 |
| **S5** | 15 | 28 | 20 | 16 | 6 | 0 |

**Start:** School → Visit S1–S5 → Return to School

> 💡 Both distance matrices are **fully editable** in the UI — click the ✏ Edit button on any matrix to enter your own values.

---

## ⚙️ Algorithms Covered

| # | Algorithm | Type | Time Complexity | Space Complexity | Optimal? |
|---|-----------|------|----------------|-----------------|----------|
| 1 | **Greedy (Nearest Neighbor)** | Heuristic | O(n²) | O(n) | ✗ (approx) |
| 2 | **Backtracking (Branch & Bound)** | Exact | O(n!) | O(n²) | ✓ |
| 3 | **Dynamic Programming (Held-Karp)** | Exact | O(n²·2ⁿ) | O(n·2ⁿ) | ✓ |
| 4 | **Brute Force** | Exact | O(n!) | O(n) | ✓ |
| 5 | **Approximation (MST + 2-opt)** | Heuristic | O(n²log n) | O(n²) | ✗ (≤2× opt) |

---

## ✨ Features

### 🎬 Animation Controls
- **▶ Auto Run** — plays the full algorithm with configurable animation speed
- **⏭ Step** — advance one step at a time manually, at your own pace
- **↺ Reset** — clear the canvas and start fresh
- **⚡ Run All 5** — executes all algorithms back-to-back then shows a side-by-side comparison panel

### 📊 Graph Visualization
- Circular node layout with animated edges
- **Color-coded states:**
  - 🔵 Cyan — currently traversed path
  - 🟢 Green (dashed) — current best route found
  - 🟡 Yellow — edge being evaluated / DP state being computed
  - 🔴 Red — pruned branch (backtracking)
  - 🩷 Pink (dashed) — MST edges (approximation algorithm)
  - 🟣 Purple — start node
- Visit order badges on each node
- Arrow indicators showing direction of traversal
- Hover tooltips on every node showing all its distances

### 🧮 DP Memoization Table
When **Dynamic Programming** is selected, a live bitmask DP table appears and highlights in real time as cells are computed — showing exactly which subproblems are being solved.

### 📋 Execution Log
Color-coded terminal-style log showing every decision the algorithm makes as it runs — new bests, pruned branches, DP updates, backtrack moves, 2-opt swaps.

### ⚖️ Algorithm Comparison Panel
After **Run All 5**, a comparison grid shows every algorithm's final distance and route side by side, with a **✓ BEST** badge on the winner.

### ✏️ Editable Distance Matrix
Modify any distance value live — the algorithm re-runs on your custom graph immediately.

### 📐 Complexity Dashboard
Each algorithm shows its time complexity, space complexity, algorithmic class, and the exact number of operations for the current input size.

---

## 🚀 How to Use

### Running a Single Algorithm

1. Open `index.html` in your browser
2. Pick a scenario tab (top of page)
3. Click one of the 5 algorithm buttons
4. Choose **▶ Auto Run** or **⏭ Step**
5. Adjust the speed slider (80ms = fast, 2000ms = slow)
6. Watch the graph animate and the log fill up in real time
7. The best result is shown in the result panel when complete

### Stepping Through Manually

Click **⏭ Step** repeatedly to advance one decision at a time — great for following along with algorithm execution by hand.

### Comparing All Algorithms

Click **⚡ Run All 5** to see all algorithms run sequentially on the same graph, then compare their results in the panel that appears at the bottom.

### Using Custom Data

Click **✏ Edit** on the distance matrix, enter your own distances, then run any algorithm on your custom graph.

---

## 🔬 Algorithm Deep Dive

### 1. Greedy — Nearest Neighbor

```
Start at node 0
While unvisited nodes remain:
    Move to the closest unvisited neighbor
Return to start
```

**Idea:** At each step, greedily pick the cheapest next move without looking ahead. Simple and fast, but can get trapped into suboptimal routes by early local decisions.

**When it works well:** Dense graphs where costs are roughly uniform. Often produces routes within 15–25% of optimal in practice.

---

### 2. Backtracking — Branch and Bound

```
Recursively explore all partial routes
At each step, prune branches where current cost ≥ best known
Keep track of the best complete route found
```

**Idea:** Systematic search with intelligent pruning. Avoids exploring subtrees that cannot possibly improve on the current best solution — dramatically reduces the search space in practice.

**Key insight:** The pruning condition `cost ≥ bestKnown` means nodes are only expanded when they could lead to an improvement.

---

### 3. Dynamic Programming — Held-Karp Algorithm

```
dp[mask][i] = minimum cost to reach node i
              having visited exactly the nodes in `mask`
              starting from node 0

Base case:    dp[{0}][0] = 0
Transition:   dp[mask | {v}][v] = min over u in mask of:
                  dp[mask][u] + dist[u][v]
Answer:       min over u ≠ 0 of: dp[ALL][u] + dist[u][0]
```

**Idea:** Use bitmask DP to memoize optimal sub-tours. Each state is a (visited-set, last-node) pair. Avoids recomputing the same sub-tour exponentially many times.

**Why it's powerful:** Reduces TSP from O(n!) to O(n²·2ⁿ) — a massive improvement. For n=20 that's the difference between 10¹⁸ and ~4×10⁸ operations.

---

### 4. Brute Force — All Permutations

```
For every permutation of cities [1..n-1]:
    Compute total tour cost: 0 → perm → 0
    If cost < best: update best
Return best
```

**Idea:** Check every possible route. Guaranteed to find the optimal solution but completely impractical for large n. For n=10 there are 9! = 362,880 permutations; for n=20 there are 19! ≈ 1.2 × 10¹⁷.

**Educational value:** The "baseline" — shows exactly why smarter algorithms are needed.

---

### 5. Approximation — MST-based + 2-opt

```
Phase 1 (Prim's MST):
    Build a Minimum Spanning Tree of the graph

Phase 2 (DFS Preorder):
    Walk the MST in DFS preorder to get an initial tour

Phase 3 (2-opt improvement):
    Repeat until no improvement:
        Try all pairs of edges (i,j)
        If reversing the segment between them reduces cost: apply swap
```

**Idea:** The MST gives a lower bound on TSP. The DFS tour over it is guaranteed to be at most **2× the optimal** (metric TSP). The 2-opt local search then iteratively improves the tour by un-crossing edges.

**Why it matters:** For very large graphs where exact algorithms are infeasible, approximation algorithms are the only practical option. This is the foundation of many real-world route planners.

---

## 📊 Complexity Summary

```
n = number of cities (including start)

Algorithm        Time            Space       Optimal   Notes
─────────────────────────────────────────────────────────────
Greedy           O(n²)           O(n)        No        Fast, practical
Backtracking     O(n!) worst     O(n²)       Yes       Pruning helps a lot
Held-Karp DP     O(n²·2ⁿ)       O(n·2ⁿ)    Yes       Best exact for mid n
Brute Force      O(n!)           O(n)        Yes       Impractical for n>12
Approximation    O(n²log n)      O(n²)       No(≤2×)   Scalable to large n
```

---

## 🗂️ Project Structure

```
tsp-visualizer/
│
├── index.html          # Entire application — single self-contained file
└── README.md           # This file
```

The entire project is a **single HTML file** with no external dependencies, no build tools, no npm, no frameworks. Open it and it works.

---

## 🎓 Learning Outcomes

After exploring this visualizer you should be able to:

- Explain why TSP is NP-hard and what that means practically
- Describe the difference between exact algorithms and heuristics
- Trace through Held-Karp DP by hand using the bitmask formulation
- Understand how branch-and-bound pruning reduces the search space
- Explain why approximation algorithms matter for large-scale problems
- Compare algorithmic trade-offs: optimality vs. speed vs. scalability
- Read and reason about O(n²), O(n²·2ⁿ), O(n!), and O(n²log n) complexities

---

## 🤝 Contributing

Contributions are welcome! Ideas for improvement:

- [ ] Add more scenarios (logistics, circuit board drilling, DNA sequencing)
- [ ] Add Simulated Annealing or Genetic Algorithm
- [ ] Add Ant Colony Optimization
- [ ] Export best route as JSON or CSV
- [ ] Add side-by-side dual-algorithm view
- [ ] Mobile-responsive layout improvements
- [ ] Add node drag-and-drop to reposition graph

To contribute:

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
# Make your changes to index.html
git commit -m "Add: your feature description"
git push origin feature/your-feature-name
# Open a Pull Request
```

Since the entire project is one HTML file, contributions are straightforward — no build step, no setup, just edit and test in your browser.

---

## 📄 License

MIT License — free to use, share, and modify for any purpose, including educational and commercial use. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- **Held & Karp (1962)** — for the dynamic programming algorithm that bears their name
- **Christofides (1976)** — for the approximation algorithm framework
- The broader CS education community for making algorithm visualization a priority

---

<div align="center">

**Built to make algorithms approachable — one animated edge at a time.**

⭐ Star this repo if it helped you learn something

</div>
