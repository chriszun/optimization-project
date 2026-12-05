# Branch-and-Bound Interactive Tool

An interactive web app that shows how **Branch-and-Bound** solves an integer program, one step at a time.
Built for HW7 in *Foundations of Optimization*.



## Features

* **Problem formulation:** edit the objective, the constraints (≤, ≥, =), max or min, and which variables must be integer. The default is the HW7 problem: max 8x₁ + 11x₂ s.t. 5x₁ + 7x₂ ≤ 40, 4x₁ + 2x₂ ≤ 24, x ∈ ℤ₊.
* **LP relaxation:** solved with a two-phase simplex method written in this page, with a graph of the feasible region.
* **Branch-and-Bound:** branching, bounding and pruning (by infeasibility, by bound and by integrality) are implemented in plain JavaScript.
* **Dynamic search tree:** the tree is built as the algorithm runs, so it is not hardcoded. Click any node to inspect its subproblem, its LP solution, the reason for its decision, and its region on the graph.
* **Step-by-step controls:** Next, Back, Play and Run to the end. You can also use the keyboard: → to step forward, ← to step back, and Space to play or pause.
* **Rules you can change:** node selection (depth-first, best-bound or breadth-first), branching variable, which branch to explore first, and an option to round bounds for an integer objective.
* **Final results:** the optimal solution, the objective value, the number of explored nodes and a pruning breakdown.

## Files

* `index.html`: the whole app (HTML, CSS and JavaScript). It needs no build step and no libraries.

