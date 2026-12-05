# Placement and routing

Optimization models and practical consequences. Mathematical abstractions are useful for reasoning, not a complete description of a production placer/router.

### Placement as Quadratic Assignment

The placement problem is formally a **Quadratic Assignment Problem (QAP)**:

```
Minimize: Σᵢ Σⱼ f(i,j) × d(π(i), π(j))

Where:
  i, j    = cells to be placed
  f(i,j)  = communication weight (net connections between i and j)
  d(a,b)  = distance between physical sites a and b
  π(i)    = assignment of cell i to a physical site
```

QAP is **NP-hard** (no known polynomial-time exact solution). Vivado uses a **simulated annealing** heuristic for the global placement phase:

1. Start with a random (or seed-based) placement.
2. Propose a random swap of two cells.
3. Compute the change in estimated wirelength (ΔHPWL — Half-Perimeter Wirelength).
4. Accept the swap if ΔHPWL < 0 (improvement).
5. Accept the swap with probability `e^(-ΔHPWL/T)` if ΔHPWL ≥ 0 (allows escaping local minima).
6. Gradually lower temperature T (annealing schedule).
7. Continue until temperature reaches near zero (frozen solution).

**Why placement is non-deterministic:** The simulated annealing uses a pseudo-random number generator seeded by the system clock or a user-specified seed. Different runs can produce different placements and therefore different timing results. Setting `-seed` in `place_design` makes results reproducible.

### Routing as Steiner Tree

The routing problem is a variant of the **Steiner Minimum Tree (SMT)** problem on a graph:

- **Nodes:** All source and sink pins of a net, plus legal routing junctions (INT tile wire endpoints).
- **Edges:** Wire segments with associated delay costs.
- **Goal:** Find the minimum-cost tree that connects all pins of each net.

For a multi-pin net (1 source, K sinks), the Steiner tree may include **Steiner points** — intermediate routing nodes that are not source or sink pins but are needed to efficiently branch the route.

SMT is **NP-hard**. Vivado uses a **negotiation-based router** (similar to PathFinder):

1. **Initial routing:** Route each net independently, ignoring resource conflicts. Use a shortest-path algorithm (Dijkstra's) weighted by delay.
2. **Rip-up and reroute:** Identify overused wire segments (where multiple nets share the same physical wire). Penalize those segments.
3. **Iterate:** Reroute nets that used overloaded segments, now avoiding them due to the penalty.
4. **Converge:** Repeat until no wire segment is overloaded (legal routing) and timing is met.

**Timing-driven routing:** Critical paths (paths with small or negative slack) are routed first and given priority access to the best (shortest, least loaded) wire segments. Non-critical paths are routed afterward with remaining resources.

### Place and Route — Complexity Theory

**Placement as QAP:**

The Quadratic Assignment Problem (QAP) was formulated by Koopmans and Beckmann (1957). It is in the complexity class **NP-hard**, meaning:
- No polynomial-time exact algorithm is known.
- Approximation to within a constant factor is also NP-hard for general instances.
- For FPGA placement specifically, the problem is further constrained by BEL compatibility (a DSP cell can only go to a DSP site, etc.).

**Routing as Integer Linear Programming:**

The detailed routing problem can be formulated as an ILP (Integer Linear Programming) problem:

```
Minimize: Σ_e w_e × x_e    (weighted sum of wire usage)

Subject to:
  Σ_{e ∈ path(s,t)} x_e ≥ 1    ∀ nets (s,t)   (connectivity)
  Σ_{nets using e} x_e ≤ capacity_e    ∀ edges e   (capacity)
  x_e ∈ {0, 1}    (integer: either use this wire or not)
```

ILP is NP-complete. The negotiation-based router (PathFinder) is a Lagrangian relaxation heuristic that solves the capacity constraints iteratively.

**Channel routing vs. switchbox routing:**

7-series routing uses a **switchbox** model (INT tiles are switchboxes, not channel routers). In channel routing (older paradigm), wires run in parallel channels between rows of cells. In switchbox routing, each intersection has a programmable connection box that can route signals in any direction. Switchbox routing has higher routing density but requires more complex algorithms.

Implementation reference: [nextpnr Xilinx internals](../EDA/nextpnr.Xilinx_Internals.md).

Source material: [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
