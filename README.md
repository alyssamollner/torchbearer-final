# The Torchbearer

**Student Name:** Alyssa Mollner
**Student ID:** 828164344
**Course:** CS 460 – Algorithms | Spring 2026

---

## Part 1: Problem Analysis

- **Why a single shortest-path run from S is not enough:**
  - We have to visit all the relic rooms before getting to T from S so the shortest path is not enough. We also have to figure out what order to visit those rooms in because each path will use different amounts of fuel."

- **What decision remains after all inter-location costs are known:**
  - After costs are known, the main decision is the order of the relic rooms.

- **Why this requires a search over orders (one sentence):**
  - This needs a search because different relic orders can use different amounts of fuel.

---

## Part 2: Precomputation Design

### Part 2a: Source Selection

| Source Node Type | Why it is a source |
|---|---|
| Spawn node | Route starts here, so we need distances from the start |
| Relic node | The route can move from one relic to the other so each relic needs distances to other places|

### Part 2b: Distance Storage

| Property | Your answer |
|---|---|
| Data structure name | dist_table |
| What the keys represent | First key is source node, second key is destination node |
| What the values represent | shortest fuel cost from source to destination |
| Lookup time complexity | O(1) |
| Why O(1) lookup is possible | We can look up a key directly with python dictionaries |
 
### Part 2c: Precomputation Complexity

- **Number of Dijkstra runs:** 1 + k runs because I run it from S and from each of the k relics
- **Cost per run:** O((V+E) log V)
- **Total complexity:** (1+k) * O((V+E) logV) = O((1+k)(V+E) log V)
- **Justification (one line):** I run Dijkstra once from spawn node and once from each relic nodes

---

## Part 3: Algorithm Correctness

### Part 3a: What the Invariant Means

- **For nodes already finalized (in S):**
  - shortest distance from source is already known and will not change

- **For nodes not yet finalized (not in S):**
  - distance is only the best distance found so far so it might get better later

### Part 3b: Why Each Phase Holds

- **Initialization : why the invariant holds before iteration 1:**
  - source starts with distance 0 because thats where we start and all other nodes start at infinity because we haven't found a path yet

- **Maintenance : why finalizing the min-dist node is always correct:**
  - we choose the node with smallest distance next
  - since edge weights are not negative, we won't find a cheaper path later

- **Termination : what the invariant guarantees when the algorithm ends:**
  - when the algorithm ends, each node has the shortest distance from the source or infinity if it can't be reached

### Part 3c: Why This Matters for the Route Planner

The route planner needs the correct distances so it choose the cheapest relic order.

---

## Part 4: Search Design

### Why Greedy Fails

- **The failure mode:** Greedy only picks what looks cheapest now
- **Counter-example setup:** A route can go from S to B,C and D, but the closest next relic is not always best
- **What greedy picks:** Greedy picks the relic with lowest cost from the current room
- **What optimal picks:** The relic order with lowest fuel cost
- **Why greedy loses:** It loses because it ignores what happens later in the route

### What the Algorithm Must Explore

- Algorithm must explore different relice orders

---

## Part 5: State and Search Space

### Part 5a: State Representation

| Component | Variable name in code | Data type | Description |
|---|---|---|---|
| Current location | current_loc | node | where route is at currently |
| Relics already collected | relics_visited_order | list | relics already visited |
| Fuel cost so far | cost_so_far | float | fuel used so far |

### Part 5b: Data Structure for Visited Relics

| Property | Your answer |
|---|---|
| Data structure chosen | set for relics_remaining and list for relics_visited_order |
| Operation: check if relic already collected | Time complexity: O(1)|
| Operation: mark a relic as collected | Time complexity: O(1)|
| Operation: unmark a relic (backtrack) | Time complexity: O(1)|
| Why this structure fits | It tracks what relics are left and saves the order|

### Part 5c: Worst-Case Search Space

- **Worst-case number of orders considered:** k!
- **Why:** With k relics there can be k! orders

---

## Part 6: Pruning

### Part 6a: Best-So-Far Tracking

- **What is tracked:** The best fuel cost and best relic order found so far
- **When it is used:** It is used during the recursive search
- **What it allows the algorithm to skip:** Skips routes that are too expensive

### Part 6b: Lower Bound Estimation

- **What information is available at the current state:** current room, relics left, fuel used, best answer so far
- **What the lower bound accounts for:** It uses the fel already spent
- **Why it never overestimates:** it never overestimates because travel only adds cost

### Part 6c: Pruning Correctness

- Pruning is safe because costs only go up
- If a route is already expensive, it can't become the best route later

---

## References

- Lecture notes
