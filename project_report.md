# Mini-Courier Planner
## Design and Analysis of Algorithms — Capstone Project

**Student:** Ayush Kumar  
**Roll number:** 2501420003  
**Course:** Design and Analysis of Algorithms (ETCCDA302)  
**Report date:** 2026-12-05  
**Language:** Python 3

## 1. Introduction and Problem Statement

Courier delivery planning involves prioritizing parcels, respecting a vehicle's weight limit, and finding practical travel routes between delivery locations. This project combines sorting, dynamic programming, shortest-path search, and a greedy approximation for the travelling salesperson problem (TSP).

The program processes parcel information and an undirected, weighted road graph. It sorts parcels by delivery deadline, selects a high-value subset that fits in the van, calculates shortest road distances, and creates a closed delivery route starting and ending at the depot.

## 2. Phase 1 — Problem Design and Planning

Each `Parcel` in [data.py](data.py) has a parcel ID, positive integer weight in kilograms, value, deadline in days, and destination location (a graph node). Node `0` is the depot. The sample data contains six parcels, six graph nodes, nine two-way roads, and a van capacity of 15 kg.

The program's algorithm pipeline is:

1. **Merge sort ([sorting.py](sorting.py)):** orders parcels by ascending deadline, then descending value.
2. **0/1 knapsack ([knapsack.py](knapsack.py)):** uses dynamic programming to maximize total parcel value within the van's capacity.
3. **Dijkstra's algorithm ([graph.py](graph.py)):** computes shortest road distances between the depot and delivery locations.
4. **Nearest-neighbor TSP ([route.py](route.py)):** greedily chooses the nearest unvisited location and returns to the depot.

| Algorithm | Purpose | Time complexity |
|---|---|---|
| Merge sort | Prioritize parcels by deadline and value | O(n log n) |
| 0/1 knapsack DP | Maximize value under a weight limit | O(nW) |
| Dijkstra with a binary heap | Find shortest paths with non-negative road lengths | O((V+E) log V) per source |
| Nearest-neighbor TSP | Build an approximate tour from precomputed distances | O(k²) |

Here, `n` is the number of parcels, `W` is the capacity, `V` and `E` are the number of graph vertices and edges, and `k` is the number of distinct delivery locations.

**Evidence (Phase 1):**
- Parcel and road data: [screenshots/data.py.png](screenshots/data.py.png)
- End-to-end workflow and output: [screenshots/main.py.png](screenshots/main.py.png)

## 3. Phase 2 — Parcel Prioritization and Packing

Merge sort compares parcels by deadline first; if deadlines match, the parcel with the higher value comes first. The sample output is:

`P2 -> P4 -> P1 -> P3 -> P5 -> P6`

For each parcel prefix and each capacity from `0` through `W`, the 2D dynamic-programming table stores the highest achievable value. If parcel `i` fits at capacity `w`, the recurrence compares skipping it with taking it:

- If its weight exceeds `w`: `dp[i][w] = dp[i-1][w]`.
- Otherwise: `dp[i][w] = max(dp[i-1][w], value[i] + dp[i-1][w-weight[i]])`.

Backtracking through the table reconstructs the selected parcels:

| Parcel | Weight (kg) | Value |
|---|---:|---:|
| P2 | 3 | 40 |
| P4 | 6 | 70 |
| P3 | 4 | 50 |
| P5 | 2 | 30 |
| **Total** | **15** | **190** |

The selected parcels use the full 15 kg capacity and have a combined value of **190**. The benchmark script also compares the 2D result to a space-optimized 1D implementation and checks small instances against exhaustive search.

**Evidence (Phase 2):**
- Sorted parcels: [screenshots/sorting.py.png](screenshots/sorting.py.png)
- DP table and packing result: [screenshots/knapsack.py.png](screenshots/knapsack.py.png)

## 4. Phase 3 — Shortest Paths and Delivery Route

Dijkstra's algorithm starts the source distance at zero and other distances at infinity. A min-heap selects the next vertex with the smallest tentative distance, and edge relaxation updates shorter paths. The planner calculates distances for the depot and the unique delivery locations of the selected parcels: `[0, 2, 4, 3, 5]`.

Shortest distances from the depot are:

| Destination node | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Distance from depot | 0 | 3 | 2 | 8 | 10 | 13 |

The nearest-neighbor route visits the selected delivery locations and returns to the depot:

- **Delivery route:** `0 -> 2 -> 3 -> 4 -> 5 -> 0`
- **Leg distances:** `2 + 6 + 2 + 3 + 13`
- **Total route length:** **26 units**
- **Expanded road path:** `0 -> 2 -> 1 -> 3 -> 4 -> 5 -> 4 -> 3 -> 1 -> 2 -> 0`

Delivery locations are visited once in the planned tour. The expanded physical path may include intermediate nodes and revisits. Nearest-neighbor is a heuristic and does not guarantee a globally shortest tour.

**Evidence (Phase 3):**
- Dijkstra distances: [screenshots/graph.py.png](screenshots/graph.py.png)
- Route and expanded path: [screenshots/route.py.png](screenshots/route.py.png)

## 5. Phase 4 — Performance Testing and Optimization

[performance.py](performance.py) generates random parcel datasets and connected weighted graphs, uses a fixed random seed for repeatability, and records the fastest of three timed runs per algorithm. It compares custom merge sort with Python's built-in `sorted()`, and 2D knapsack with a value-only 1D implementation. It also checks the pipeline's ordering, capacity, value, and route conditions and runs five small knapsack comparisons against brute force.

The saved measurements in [results.txt](results.txt) are milliseconds:

| Parcels | Nodes | Capacity | Merge sort | Built-in sort | Knapsack 2D | Knapsack 1D | Dijkstra | TSP | Route length | Correct |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 10 | 20 | 30 | 0.011 | 0.002 | 0.07 | 0.03 | 0.12 | 0.003 | 68 | Yes |
| 50 | 60 | 100 | 0.056 | 0.006 | 0.80 | 0.30 | 1.07 | 0.015 | 231 | Yes |
| 100 | 120 | 200 | 0.191 | 0.020 | 3.23 | 1.21 | 5.25 | 0.096 | 521 | Yes |
| 200 | 250 | 400 | 0.281 | 0.030 | 12.62 | 5.40 | 20.55 | 0.191 | 964 | Yes |
| 400 | 500 | 800 | 0.620 | 0.065 | 55.31 | 21.67 | 105.15 | 1.012 | 2049 | Yes |

### Optimization Analysis

- **Sorting:** Built-in `sorted()` is faster in these measurements; it is implemented in optimized native code. Merge sort demonstrates the expected O(n log n) approach.
- **Knapsack:** The 1D version uses O(W) auxiliary space rather than O(nW), but returns only the maximum value and does not reconstruct the selected parcels. At 400 parcels, it took 21.67 ms compared with 55.31 ms for 2D DP.
- **Shortest paths:** Repeating Dijkstra for the depot and delivery locations is the largest measured stage at 400 parcels (105.15 ms).
- **Routing:** Nearest-neighbor is comparatively fast after distances are calculated, but its greedy choices may produce a longer tour than an optimal TSP solution.

Potential improvements include target-limited Dijkstra runs, tour refinement such as 2-opt, hard deadline constraints, and multi-vehicle planning.

**Evidence (Phase 4):**
- Benchmark output: [screenshots/performance.py.png](screenshots/performance.py.png)
- Runtime chart: [runtime_chart.png](runtime_chart.png)
- Algorithm comparison chart: [comparison_chart.png](comparison_chart.png)
- Additional benchmark figures: [screenshots/performance-fig1.png](screenshots/performance-fig1.png), [screenshots/performance-fig2.png](screenshots/performance-fig2.png)

## 6. Phase 5 — Integrated Demonstration

[main.py](main.py) runs the full sample pipeline: it prints sorted parcel details, the dynamic-programming table, the selected packing plan, shortest distances between relevant locations, the nearest-neighbor tour, and the expanded road path. The sample result is **four parcels**, **15 / 15 kg**, total value **190**, and a closed tour of **26 units**.

**Evidence (Phase 5):**
- Full program output: [screenshots/main.py.png](screenshots/main.py.png)

## 7. Limitations and Conclusion

This project models one van and one trip. Deadlines influence sorting order but are not hard constraints in the knapsack objective, which maximizes value. Nearest-neighbor provides an approximation rather than an optimal TSP solution. The performance generator produces connected graphs, but the routing implementation does not explicitly reject unreachable delivery points; it relies on connected input.

The project demonstrates the integration of divide-and-conquer sorting, dynamic programming, Dijkstra shortest paths, and a greedy route heuristic. Performance comparisons and brute-force checks provide additional evidence for the implementation on the tested inputs.

## 8. How to Run

Install Python 3 and the plotting dependency, then run these commands from the project directory:

```bash
py -m pip install matplotlib
py main.py
py performance.py
```

`performance.py` performs its correctness checks, prints timing results, writes `results.txt`, and saves the runtime charts.
