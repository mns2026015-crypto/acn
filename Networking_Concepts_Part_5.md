# Networking Concepts — Practice Workbook
## Part 5/10 — Network Layer Part 2: Routing Algorithms
**IIIT Allahabad | M.Tech | IT514 | End-sem preparation**

**Primary source:** `Lecture_6_Network_Layer_Part_2(4).pdf` (45 slides). Supporting source: `Lecture_5_Network_Layer_Part_1(3).pdf`, slides 29–32. Slide numbers are PDF page numbers (1-based). The 19 December 2025 paper gives Q7–Q9 a combined **17/40 marks (42.5%)**: routing pseudocode, comparison, count-to-infinity, Dijkstra and Bellman-Ford graph calculations, and correctness proof. One paper is not a guarantee of future weightage.

This part contains 10 graph/numerical problems, 18 MCQs, 8 T/F, 10 short-answer questions and 5 algorithm/proof sections. Questions are new variants, not copies of the PYQ. All answers are collected after the practice questions; use the marking points for self-evaluation. **[Beyond notes]** identifies an extension, correction, or derivation not explicitly supplied by the lecture. Generated graph exercises are applications of the notes unless otherwise labelled.

## A. Concept and formula recap

### A5.1 Routing fundamentals (L6 pp.2–5; L5 pp.29–30)
Routing determines which output interface/link should carry an incoming packet toward its destination. The lecture models a network as a graph `G(V,E)` with routers as vertices and links as edges. A routing table contains destination network ID, next hop and cost. Forwarding uses the table to send packets; routing builds and maintains it. An autonomous system (AS) is a set of networks under one administrative control.

The lecture's desired properties are correctness, simplicity, robustness, stability, fairness, optimality and scalability. Shortest or optimal route depends on the chosen metric: hops, delay, throughput-related cost, etc. A route with fewer hops need not have lower total link cost. Throughput itself is not generally an additive edge metric; use the costs supplied in a numerical.

| Classification | Examples in slides |
|---|---|
| Interior gateway / intradomain routing | RIP, OSPF, IS-IS |
| Exterior gateway / interdomain routing | BGP, path-vector routing |
| Distance vector | Bellman-Ford principle; RIP |
| Link state | Dijkstra principle; OSPF |

### A5.2 Distance-vector routing (L6 pp.6–11)
Each router keeps an estimate of its distance to every destination, local link costs, and the latest vector received from each neighbor. A router need not know the entire network graph. The slides first initialize the distance to itself to zero and all other entries to infinity (p.7). After discovering direct links, direct neighbor costs can be installed. In this workbook, **round 0 means the table after installing direct neighbors**; the slide's all-infinity-except-self state can be called the pre-initialization state.

The lecture notation:
- `c(x,v)` = cost of the direct link between x and neighbor v.
- `Dx(y)` = current estimate of the least cost from x to destination y.
- `Dv(y)` = estimate advertised by neighbor v for destination y.

$$D_x(y)\leftarrow\min_{v\in N(x)}\{c(x,v)+D_v(y)\}$$

For `y=x`, keep `Dx(x)=0`. For an unreachable destination the estimate is infinity. The minimizing neighbor is the next hop. Example: if c(X,A)=3, c(X,B)=5, DA(Y)=8 and DB(Y)=2, then DX(Y)=min(3+8,5+2)=7 via B. **Add the direct neighbor cost before taking the minimum**, not just the neighbor's advertised estimate.

Triggers (pp.8–9): changed local link cost, changed neighbor advertisement, or periodic update. If the vector changes, send the updated vector to neighbors. In actual operation updates can be asynchronous; for exam tables, explicitly state synchronous or asynchronous order. In a synchronous round, use only the preceding round's vectors, never values just written in that same round.

### A5.3 Bellman-Ford versus distributed distance vector
Both use the Bellman-Ford optimality principle. For a source-based shortest-path graph problem, relaxation can be written as `dist[v] = min(dist[v], dist[u] + w(u,v))`. The lecture gives the distributed vector equation rather than a separate full source-based Bellman-Ford pseudocode. **[Beyond notes — equivalent centralized formulation and proof]** In synchronous Bellman-Ford, `dist_k(v)` is the best cost using at most k edges; initialize source=0, others=∞; copy the previous row, relax all edges from it, and repeat up to |V|−1 passes (or stop when no entry changes). In an undirected graph relax both orientations. The lecture's distributed algorithm computes estimates at every router; the centralized exercise computes distances from one source. They are related but their step tables are different.

### A5.4 Count-to-infinity (L6 pp.13–18)
Good news (a new shorter route) can propagate quickly; bad news (a link failure or increasing cost) can propagate slowly. A router may accept a neighbor's stale estimate even though that neighbor's path actually uses the first router. This creates a temporary routing loop and gradually increasing estimates until a finite alternate route is selected or a protocol's infinity threshold is reached.

| Mitigation | Rule | Limitation |
|---|---|---|
| Hold-down | Delay propagating/accepting certain changed routes when metric increases, as motivated in slide 17 | Slower convergence |
| Full path information | Advertise path, not only cost; reject paths containing self | More information must be carried |
| Split horizon | Do not advertise a route back to its next hop | Cannot prevent all multi-router loops |
| Poison reverse | Advertise that route to its next hop with cost ∞ | Prevents the two-router mutual-loop mechanism; not all longer loops |

**Important:** In a numerical with a finite alternate direct path, cost estimates need not grow without bound. Show the actual update sequence and its stopping condition. RIP uses hop count; **[Beyond notes — clarification]** 15 is the greatest reachable hop count, 16 represents infinity (slide 19 says max hop count=16). Do not impose RIP's infinity value on arbitrary weighted graphs unless the question specifies RIP.

### A5.5 Link-state routing (L6 pp.20–29)
The protocol has six steps (p.25):
1. Discover neighbors and learn their addresses (HELLO on links, p.26).
2. Measure cost/delay to each neighbor (HELLO and reply RTT is the example on p.27).
3. Construct a link-state packet (LSP) with sender identity, sequence number, age and neighbor identities/costs.
4. Flood LSPs to all routers (within the relevant routing domain).
5. Use the latest LSPs to construct the local network topology graph.
6. Run Dijkstra to calculate shortest routes and construct the forwarding table.

Sequence numbers limit duplicate/stale advertisements; age prevents indefinite use of obsolete information (p.28). Flooding and topology storage have overhead; Dijkstra requires computation (p.29). Do not confuse flooding link states with exchanging entire distance vectors only with neighbors.

### A5.6 Dijkstra's algorithm (L6 pp.21–24)
Maintain tentative distances and a reached/permanent/selected set. Initially all labels are ∞ except source=0. Select the unselected node with smallest tentative distance globally, not necessarily a neighbor of the last selected node. Relax adjacent links. If a candidate is strictly better, relabel and record the predecessor. Stop when the destination becomes permanent if only its route is requested; otherwise continue to get a complete shortest-path tree. Reconstruct by following predecessors from destination to source and reversing the sequence.

**[Beyond notes — explicit assumption]** Dijkstra's correctness requires nonnegative edge weights. Zero weights are allowed. In the exercises, choose alphabetically on ties, and change predecessor only on strict improvement. Equal-cost alternatives can yield different valid trees. A selected tree edge is `(predecessor[u],u)`, not necessarily the globally cheapest unused edge (that would be a different objective). This is a shortest-path tree, not a minimum spanning tree.

### A5.7 Comparison (L6 pp.6–11,13–29)
| Dimension | Distance vector | Link state |
|---|---|---|
| Information | Neighbor distances and local link costs | Full topology within routing scope |
| Exchange | Vector to immediate neighbors | Flood LSP to routers in scope |
| Calculation | Bellman-Ford update | Dijkstra |
| Convergence | May be slow after cost increases/failures | Often faster after topology update; not instantaneous |
| Limitations | Stale information, loops, count-to-infinity | Flooding, storage and computation overhead |
| Example | RIP | OSPF |

### A5.8 RIP, OSPF, BGP (L6 pp.19,30–35,39)
- RIP uses UDP, hop-count metric, periodic updates around 30 s; limited network diameter. 16 is unreachable.
- OSPF uses link state, IP directly, cost based on link bandwidth, no RIP-style hop-count limit. The slides list backbone routers, area border routers (ABRs), AS boundary routers (ASBRs). Backbone area is Area 0 (0.0.0.0). Tables (p.35): neighbor, topology, routing. The lecture gives administrative distance 110; **[Beyond notes — qualification]** this is a common Cisco default, not an intrinsic wire-protocol property. The slide's “Level 1 and Level 2 routers” terminology is not standard OSPF terminology; use the explicit OSPF roles and areas above.
- BGP is path-vector interdomain routing using CIDR; the slides emphasize loop-free reachability rather than shortest additive cost. **[Beyond notes — elaboration]** AS-path/policy can matter more than least link cost.

OSPF LSA types in the lecture:
| Type | Name | Main role |
|---|---|---|
| 1 | Router LSA | Local router links and costs; within area |
| 2 | Network LSA | Designated router describes routers on a shared network; within area |
| 3 | Network Summary | ABR advertises inter-area network reachability |
| 4 | ASBR Summary | ABR advertises reachability to an ASBR |
| 5 | External | ASBR advertises routes external to the AS |

**Slide 32 caution:** Its Type 4 description mixes ABR and ASBR. The Type 4 row above is the standard correction **[Beyond notes]**, not the slide's verbatim wording. Type 5 flooding also has area-type exceptions **[Beyond notes]**; the introductory lecture uses the general description. CIDR and supernetting (pp.36–38) were already covered in Part 4.

### A5.9 ICMP, Ping, Traceroute (L6 pp.40–45)
ICMP is carried inside IP and reports errors and diagnostic information. Its fields include type, code, checksum and data. Important type/code pairs in slide 42: Echo request 8/0, echo reply 0/0, network unreachable 3/0, host unreachable 3/1, port unreachable 3/3, TTL expired 11/0. Source quench (4/0) is not used (as noted in slides).

Ping sends ICMP echo request and uses echo reply to estimate RTT. **[Beyond notes — qualification]** No reply is not proof of unreachability: filtering, loss or rate limiting may be responsible. Traceroute sends probes with progressively increasing TTL; a router where TTL expires can return ICMP Time Exceeded. Classic UDP traceroute may end with ICMP Port Unreachable; probe variants exist **[Beyond notes]**. A missing reply need not imply a broken route.

### A5.10 Table conventions and common mistakes
- In Dijkstra, use `cost/predecessor` labels and show the reached set, chosen edge and relaxations at each step.
- In centralized BF, show round 0 (source-only initialization), then one full row per synchronous relaxation pass. Do not accidentally use same-round updates.
- In DV, row order and column destination order are different: give both clearly. Exchange vectors, not the complete topology.
- Use ∞ as a mathematical symbol (∞ + finite = ∞). Never add an integer sentinel as if it were an ordinary finite number.
- Distances have units of the supplied metric (cost units, hops, or time). All graph weights below are cost units unless otherwise stated.
- When a final next hop is requested, follow the predecessor chain back until reaching the first vertex after the source.

---
## B. Graph and numerical practice (questions only)

### N5.1 — Dijkstra basic (Easy, 2 marks)

Vertices: A, B, C, D. Undirected edge list (u,v,cost): `(A,B,4), (A,C,1), (C,B,2), (B,D,3), (C,D,8)`.

From A, run Dijkstra to completion. Show the reached set, selected edge, distance/predecessor labels for every vertex, and all final costs. Give the path to D and its cost. Use alphabetical tie-breaking and strict improvement.

### N5.2 — Dijkstra with equal-cost routes (Medium, 3 marks)

Vertices: A, B, C, D, E, F. Undirected edge list (u,v,cost): `(A,B,2), (A,C,2), (B,D,3), (C,D,3), (B,E,6), (C,E,2), (D,F,2), (E,F,3), (D,E,1)`.

From A, run Dijkstra to completion. Show the reached set, selected edge, distance/predecessor labels for every vertex, and all final costs. Give the path to F and its cost. Use alphabetical tie-breaking and strict improvement.

### N5.3 — Dijkstra on a nine-node network (PYQ-level, 4 marks)

Vertices: A, B, C, D, E, F, G, H, I. Undirected edge list (u,v,cost): `(A,B,6), (A,C,2), (B,C,1), (B,D,3), (C,D,5), (C,E,4), (D,E,1), (D,G,4), (E,F,2), (E,G,3), (F,H,2), (G,H,1), (H,I,3), (F,I,8)`.

From A, run Dijkstra to completion. Show the reached set, selected edge, distance/predecessor labels for every vertex, and all final costs. Give the path to I and its cost. Use alphabetical tie-breaking and strict improvement.

### N5.4 — Bellman-Ford basic (Medium, 3 marks)

Vertices: A, B, C, D, E. Undirected edge list (u,v,cost): `(A,B,7), (A,C,2), (C,B,1), (B,D,2), (C,D,6), (D,E,3), (A,E,15)`.

Run synchronous source-based Bellman-Ford from A; use the previous round only, show all distance estimates per pass and reconstruct the shortest path to E. Stop after convergence or |V|−1 passes. Give all final costs. **[Beyond notes — centralized formulation]**

### N5.5 — Bellman-Ford with multiple relaxation passes (PYQ-level, 4 marks)

Vertices: A, B, C, D, E, F, G. Undirected edge list (u,v,cost): `(A,B,5), (A,C,1), (B,C,2), (B,D,2), (C,E,7), (D,E,1), (D,F,5), (E,F,2), (F,G,3), (E,G,8)`.

Run synchronous source-based Bellman-Ford from A; use the previous round only, show all distance estimates per pass and reconstruct the shortest path to G. Stop after convergence or |V|−1 passes. Give all final costs. **[Beyond notes — centralized formulation]**

### N5.6 — Distance-vector full table (PYQ-level, 4 marks)

Undirected edge list: `(A,B,3), (A,C,9), (B,C,2), (B,D,8), (C,D,4)`. All four routers start with direct costs in round 0. Show every vector after each simultaneous exchange until stable. Find A’s next hop and cost to D.

### N5.7 — Distance-vector link-cost decrease (Hard, 4 marks)

Undirected edge list: `(A,B,7), (A,C,4), (B,C,2), (B,D,3), (C,E,9), (D,E,1)`. The network is initially converged. Link A–B decreases from 7 to 1. Recompute all vectors synchronously: round 0 is the old converged state; round 1 uses new local costs and old advertised vectors. Show every vector until stable and A’s new route to E.

### N5.8 — Count-to-infinity after cost increase (PYQ-level, 3 marks)

Undirected edge list: `(X,Y,2), (Y,Z,1), (X,Z,20)`. Initially converged. Cost X–Y rises to 12. Only destination X is being tracked. Y updates first using Z’s old vector; then Z updates, and they alternate. No split horizon/poison reverse. On ties at Y, prefer the direct X link. Show the complete sequence of estimates and next hops, explain the loop, and state when it ends.

### N5.9 — Poison reverse after a link failure (Medium, 3 marks)

Undirected edge list: `(X,Y,2), (Y,Z,1)`. The network converges before X–Y fails. For destination X, show Y and Z’s costs and next hops before the failure, Y’s update after failure, and Z’s subsequent update when poison reverse is enabled. No alternate links exist. Show what Z advertises to Y, and contrast with the first two updates without poison reverse.

### N5.10 — Bellman-Ford with a negative directed edge (Hard, 4 marks)

Vertices: S, A, B, C, T. Directed edge list (u,v,cost): `(S,A,4), (S,B,5), (A,B,-2), (A,C,4), (B,C,3), (C,T,2), (B,T,8)`.

**[Beyond notes — negative edges and centralized BF]** The graph is directed and has no negative cycle. Explain why Dijkstra is not guaranteed on negative edges.

Run synchronous source-based Bellman-Ford from S; use the previous round only, show all distance estimates per pass and reconstruct the shortest path to T. Stop after convergence or |V|−1 passes. Give all final costs. **[Beyond notes — centralized formulation]**

---
## C. MCQs (18 questions; one correct option each)

**M5.1. Which algorithm is associated with link-state routing in the lecture?**

- A. Bellman-Ford
- B. Dijkstra
- C. Kruskal
- D. Prim

**M5.2. In distance-vector routing, router x has c(x,a)=4, c(x,b)=2, Da(t)=5 and Db(t)=9. What is Dx(t)?**

- A. 11 via b
- B. 5 via a
- C. 9 via a
- D. 2 via b

**M5.3. A Dijkstra iteration has tentative labels B=7, C=3, D=5. Which unselected node becomes permanent next?**

- A. B
- B. D
- C. C
- D. Any node

**M5.4. Which is normally exchanged only with direct neighbors in distance-vector routing?**

- A. Whole topology graph
- B. Distance vector
- C. Every IP packet
- D. OSPF LSAs flooded throughout the area

**M5.5. After a link cost rises, two routers incorrectly believe each other has a better route. The phenomenon is:**

- A. Fragmentation
- B. Count-to-infinity
- C. Checksum failure
- D. Circuit setup

**M5.6. Under poison reverse, if Y routes to X via Z, Y advertises to Z a cost to X of:**

- A. 0
- B. 1
- C. Its finite actual cost
- D. Infinity

**M5.7. For an undirected graph A–B=2, B–C=3, A–C=8, the shortest A-to-C cost is:**

- A. 8
- B. 3
- C. 5
- D. 2

**M5.8. What is the function of the age field in an LSP?**

- A. Determine payload checksum
- B. Discard obsolete information
- C. Set TCP congestion window
- D. Assign MAC addresses

**M5.9. Which protocol uses hop count and runs over UDP?**

- A. RIP
- B. OSPF
- C. ICMP
- D. BGP

**M5.10. In RIP, an advertised metric of 16 represents: [Beyond notes — clarification]**

- A. A usable 16-hop route
- B. Zero cost
- C. Unreachable
- D. An OSPF area

**M5.11. Dijkstra has dist[u]=6, dist[v]=11, and link (u,v)=4. The new tentative dist[v] is:**

- A. 11
- B. 10
- C. 15
- D. 4

**M5.12. In a synchronous source-based BF table, after exactly k passes, the estimates are best costs over paths with at most: [Beyond notes]**

- A. k edges
- B. k+2 edges
- C. One edge
- D. All edges simultaneously without limit

**M5.13. Which routing method requires complete topology information within its scope?**

- A. Distance vector
- B. Link state
- C. Stop-and-wait
- D. ARP

**M5.14. Which of the following best captures BGP’s purpose in the notes?**

- A. Finding only shortest hop-count paths inside a LAN
- B. Error correction
- C. Loop-free interdomain reachability
- D. Calculating Ethernet CRC

**M5.15. In Dijkstra with nonnegative weights, two unselected nodes both have label 8. Which statement is correct? [Beyond notes — tie handling]**

- A. Only one is mathematically allowed
- B. Either can be selected under a consistent tie rule
- C. The algorithm must restart
- D. The two nodes necessarily share the same predecessor

**M5.16. An ICMP Echo Request has which type/code pair?**

- A. 0/0
- B. 3/3
- C. 8/0
- D. 11/0

**M5.17. Classic traceroute identifies intermediate routers chiefly using:**

- A. Increasing TTL and ICMP Time Exceeded
- B. Changing the Ethernet CRC
- C. TCP receive windows
- D. Hamming parity bits

**M5.18. A router has a 32-bit LSP sequence number incremented once per second. Approximate wraparound time assuming 365 days/year is:**

- A. 49.7 days
- B. 4.29 years
- C. 136.2 years
- D. 4295 years

---
## D. True/False (8 × 0.5 = 4 marks)

**T5.1.** Every distance-vector router needs a complete topology graph.

**T5.2.** A Dijkstra implementation should select the smallest tentative label among all unselected nodes, not only the neighbors of the last selected node.

**T5.3.** Poison reverse prevents all routing loops, regardless of how many routers are involved.

**T5.4.** Link-state flooding uses sequence numbers to limit duplicate or stale advertisements.

**T5.5.** RIP uses a link-bandwidth-based cost and OSPF uses hop count.

**T5.6.** Dijkstra is guaranteed to produce correct distances on all graphs with negative edges. [Beyond notes]

**T5.7.** Routing and forwarding are identical operations.

**T5.8.** A failed ping proves that the destination is unreachable. [Beyond notes — qualification]

---
## E. Short descriptive questions (2–4 marks)
Write your own answer first. Model answers and suggested marking allocations appear in Section I. The allocations are not an official marking scheme.

- S5.1 (2 marks): Define routing and distinguish it from forwarding. What does a routing table contain?
- S5.2 (3 marks): Explain the distance-vector update rule and the events that trigger a recomputation.
- S5.3 (3 marks): Outline the six steps of link-state routing, including the purpose of sequence number and age.
- S5.4 (2 marks): Compare distance-vector and link-state routing; give one advantage and disadvantage of each.
- S5.5 (3 marks): Explain count-to-infinity. Contrast split horizon, poison reverse and hold-downs.
- S5.6 (2 marks): Distinguish RIP and OSPF using metrics, route computation and communication.
- S5.7 (3 marks): Explain OSPF areas, router roles and the three tables listed in the lecture.
- S5.8 (3 marks): Summarize the five LSA types listed in the notes.
- S5.9 (2 marks): Distinguish intradomain routing and BGP-based interdomain routing.
- S5.10 (3 marks): Explain how ping and traceroute use ICMP and TTL. Include appropriate message types.

---
## F. Pseudocode, proof and derivation practice
- F5.1 (2 marks): Write pseudocode for link-state routing (including the LSP protocol, not only Dijkstra).
- F5.2 (2–3 marks): Write Dijkstra shortest-path pseudocode and path reconstruction.
- F5.3 (2 marks): Write event-driven distributed distance-vector routing pseudocode.
- F5.4 (3 marks): Write synchronous Bellman-Ford pseudocode and explain termination. [Beyond notes — centralized formulation]
- F5.5 (3 marks): Prove that when vertex u enters the reached set in Dijkstra's algorithm, dist[u]=d(s,u). [Beyond notes — derivation requested by PYQ]

---
## G. Numerical solutions and full tables

The numerical graph answers were generated using the explicit algorithms below and verified independently with Floyd-Warshall and exhaustive simple-path enumeration on these small graphs. The dynamic examples were checked against the update recurrence and final recomputed graph distances. No rounding is required; all costs are exact integer cost units.

### Solution N5.1
Initialize `A=0`; all others `∞`. In each row the chosen node is now permanent and its outgoing links have been relaxed. Labels are cost / predecessor. Selected edges are shortest-path-tree edges.

| Step | Chosen | Reached set | Selected edge | Strict improvements | A | B | C | D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | — | ∅ | — | — | 0 / — | ∞ / — | ∞ / — | ∞ / — |
| 1 | A | A | — | B: ∞→4 via A; C: ∞→1 via A | 0 / — | 4 / A | 1 / A | ∞ / — |
| 2 | C | A,C | A–C | B: 4→3 via C; D: ∞→9 via C | 0 / — | 3 / C | 1 / A | 9 / C |
| 3 | B | A,C,B | C–B | D: 9→6 via B | 0 / — | 3 / C | 1 / A | 6 / B |
| 4 | D | A,C,B,D | B–D | None | 0 / — | 3 / C | 1 / A | 6 / B |

Final routing table from A:

| Destination | Cost | Path | Next hop |
| --- | --- | --- | --- |
| A | 0 | A | — |
| B | 3 | A → C → B | C |
| C | 1 | A → C | C |
| D | 6 | A → C → B → D | C |

Example: after selecting A, tentative labels B=4 and C=1. Selecting C reduces B to min(4,1+2)=3 and gives D=1+8=9. Selecting B reduces D to min(9,3+3)=6.

**Final answer:** selection order `A, C, B, D`; A → C → B → D, cost **6**. Suggested marking: initialization/selection, correct relaxations, final path and cost (split across the stated marks).

### Solution N5.2
Initialize `A=0`; all others `∞`. In each row the chosen node is now permanent and its outgoing links have been relaxed. Labels are cost / predecessor. Selected edges are shortest-path-tree edges.

| Step | Chosen | Reached set | Selected edge | Strict improvements | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | — | ∅ | — | — | 0 / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — |
| 1 | A | A | — | B: ∞→2 via A; C: ∞→2 via A | 0 / — | 2 / A | 2 / A | ∞ / — | ∞ / — | ∞ / — |
| 2 | B | A,B | A–B | D: ∞→5 via B; E: ∞→8 via B | 0 / — | 2 / A | 2 / A | 5 / B | 8 / B | ∞ / — |
| 3 | C | A,B,C | A–C | E: 8→4 via C | 0 / — | 2 / A | 2 / A | 5 / B | 4 / C | ∞ / — |
| 4 | E | A,B,C,E | C–E | F: ∞→7 via E | 0 / — | 2 / A | 2 / A | 5 / B | 4 / C | 7 / E |
| 5 | D | A,B,C,E,D | B–D | None | 0 / — | 2 / A | 2 / A | 5 / B | 4 / C | 7 / E |
| 6 | F | A,B,C,E,D,F | E–F | None | 0 / — | 2 / A | 2 / A | 5 / B | 4 / C | 7 / E |

Final routing table from A:

| Destination | Cost | Path | Next hop |
| --- | --- | --- | --- |
| A | 0 | A | — |
| B | 2 | A → B | B |
| C | 2 | A → C | C |
| D | 5 | A → B → D | B |
| E | 4 | A → C → E | C |
| F | 7 | A → C → E → F | C |

**Final answer:** selection order `A, B, C, E, D, F`; A → C → E → F, cost **7**. Suggested marking: initialization/selection, correct relaxations, final path and cost (split across the stated marks).

### Solution N5.3
Initialize `A=0`; all others `∞`. In each row the chosen node is now permanent and its outgoing links have been relaxed. Labels are cost / predecessor. Selected edges are shortest-path-tree edges.

| Step | Chosen | Reached set | Selected edge | Strict improvements | A | B | C | D | E | F | G | H | I |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | — | ∅ | — | — | 0 / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — |
| 1 | A | A | — | B: ∞→6 via A; C: ∞→2 via A | 0 / — | 6 / A | 2 / A | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — | ∞ / — |
| 2 | C | A,C | A–C | D: ∞→7 via C; E: ∞→6 via C; B: 6→3 via C | 0 / — | 3 / C | 2 / A | 7 / C | 6 / C | ∞ / — | ∞ / — | ∞ / — | ∞ / — |
| 3 | B | A,C,B | C–B | D: 7→6 via B | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | ∞ / — | ∞ / — | ∞ / — | ∞ / — |
| 4 | D | A,C,B,D | B–D | G: ∞→10 via D | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | ∞ / — | 10 / D | ∞ / — | ∞ / — |
| 5 | E | A,C,B,D,E | C–E | F: ∞→8 via E; G: 10→9 via E | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | 8 / E | 9 / E | ∞ / — | ∞ / — |
| 6 | F | A,C,B,D,E,F | E–F | H: ∞→10 via F; I: ∞→16 via F | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | 8 / E | 9 / E | 10 / F | 16 / F |
| 7 | G | A,C,B,D,E,F,G | E–G | None | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | 8 / E | 9 / E | 10 / F | 16 / F |
| 8 | H | A,C,B,D,E,F,G,H | F–H | I: 16→13 via H | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | 8 / E | 9 / E | 10 / F | 13 / H |
| 9 | I | A,C,B,D,E,F,G,H,I | H–I | None | 0 / — | 3 / C | 2 / A | 6 / B | 6 / C | 8 / E | 9 / E | 10 / F | 13 / H |

Final routing table from A:

| Destination | Cost | Path | Next hop |
| --- | --- | --- | --- |
| A | 0 | A | — |
| B | 3 | A → C → B | C |
| C | 2 | A → C | C |
| D | 6 | A → C → B → D | C |
| E | 6 | A → C → E | C |
| F | 8 | A → C → E → F | C |
| G | 9 | A → C → E → G | C |
| H | 10 | A → C → E → F → H | C |
| I | 13 | A → C → E → F → H → I | C |

**Final answer:** selection order `A, C, B, D, E, F, G, H, I`; A → C → E → F → H → I, cost **13**. Suggested marking: initialization/selection, correct relaxations, final path and cost (split across the stated marks).

### Solution N5.4
Use the synchronous recurrence: carry forward each old distance and compare all incoming edges from the previous row. Relax both directions of every undirected edge.

| Pass | Strict improvements | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Initial | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | B: ∞→7 via A; C: ∞→2 via A; E: ∞→15 via A | 0 | 7 | 2 | ∞ | 15 |
| 2 | B: 7→3 via C; D: ∞→8 via C | 0 | 3 | 2 | 8 | 15 |
| 3 | D: 8→5 via B; E: 15→11 via D | 0 | 3 | 2 | 5 | 11 |
| 4 | E: 11→8 via D | 0 | 3 | 2 | 5 | 8 |

Final distances and predecessor paths:

| Destination | Cost | Predecessor | Path |
| --- | --- | --- | --- |
| A | 0 | — | A |
| B | 3 | C | A → C → B |
| C | 2 | A | A → C |
| D | 5 | B | A → C → B → D |
| E | 8 | D | A → C → B → D → E |

Example of a calculation: in pass 2, B becomes min(7, 2+1)=3; D becomes min(∞, 7+2, 2+6)=8. Pass 3 uses B=3 from pass 2 to reduce D to 3+2=5; pass 4 uses D=5 to reduce E to 5+3=8.

**Final answer:** A → C → B → D → E; cost **8**. Suggested marking: initialization, iteration table, path/cost.

### Solution N5.5
Use the synchronous recurrence: carry forward each old distance and compare all incoming edges from the previous row. Relax both directions of every undirected edge.

| Pass | Strict improvements | A | B | C | D | E | F | G |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Initial | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | B: ∞→5 via A; C: ∞→1 via A | 0 | 5 | 1 | ∞ | ∞ | ∞ | ∞ |
| 2 | B: 5→3 via C; D: ∞→7 via B; E: ∞→8 via C | 0 | 3 | 1 | 7 | 8 | ∞ | ∞ |
| 3 | D: 7→5 via B; F: ∞→10 via E; G: ∞→16 via E | 0 | 3 | 1 | 5 | 8 | 10 | 16 |
| 4 | E: 8→6 via D; G: 16→13 via F | 0 | 3 | 1 | 5 | 6 | 10 | 13 |
| 5 | F: 10→8 via E | 0 | 3 | 1 | 5 | 6 | 8 | 13 |
| 6 | G: 13→11 via F | 0 | 3 | 1 | 5 | 6 | 8 | 11 |

Final distances and predecessor paths:

| Destination | Cost | Predecessor | Path |
| --- | --- | --- | --- |
| A | 0 | — | A |
| B | 3 | C | A → C → B |
| C | 1 | A | A → C |
| D | 5 | B | A → C → B → D |
| E | 6 | D | A → C → B → D → E |
| F | 8 | E | A → C → B → D → E → F |
| G | 11 | F | A → C → B → D → E → F → G |

Example of a calculation: in pass 4, E becomes min(8, 5+1, 1+7, 10+2, 16+8)=6. Pass 5 uses E=6 from pass 4 to obtain F=8; pass 6 obtains G=8+3=11.

**Final answer:** A → C → B → D → E → F → G; cost **11**. Suggested marking: initialization, iteration table, path/cost.

### Solution N5.6
Round 0 installs direct links. Every following round uses only the preceding round’s vectors. Destination columns are A, B, C, D.

| Round | Router / source | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| 0 | A | 0 | 3 | 9 | ∞ |
| 0 | B | 3 | 0 | 2 | 8 |
| 0 | C | 9 | 2 | 0 | 4 |
| 0 | D | ∞ | 8 | 4 | 0 |
| 1 | A | 0 | 3 | 5 | 11 |
| 1 | B | 3 | 0 | 2 | 6 |
| 1 | C | 5 | 2 | 0 | 4 |
| 1 | D | 11 | 6 | 4 | 0 |
| 2 | A | 0 | 3 | 5 | 9 |
| 2 | B | 3 | 0 | 2 | 6 |
| 2 | C | 5 | 2 | 0 | 4 |
| 2 | D | 9 | 6 | 4 | 0 |
| 3 | A | 0 | 3 | 5 | 9 |
| 3 | B | 3 | 0 | 2 | 6 |
| 3 | C | 5 | 2 | 0 | 4 |
| 3 | D | 9 | 6 | 4 | 0 |

Example of A’s estimate for D in round 1: min(3+8, 9+4)=11 via B. In round 2, B advertises 6 to D; A computes min(3+6, 9+4)=9. At convergence the next hop is B, and B uses C to reach D. **Final answer: A → B → C → D, cost 9.** Suggested marking: initial vectors (1), updates (2), stable route (1).

### Solution N5.7
Round 0 is the converged vector matrix before the cost change. The link cost changes at both endpoints; all routers in round 1 use the previous advertisements with their current local link costs.

| Round | Router / source | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | A | 0 | 6 | 4 | 9 | 10 |
| 0 | B | 6 | 0 | 2 | 3 | 4 |
| 0 | C | 4 | 2 | 0 | 5 | 6 |
| 0 | D | 9 | 3 | 5 | 0 | 1 |
| 0 | E | 10 | 4 | 6 | 1 | 0 |
| 1 | A | 0 | 1 | 3 | 4 | 5 |
| 1 | B | 1 | 0 | 2 | 3 | 4 |
| 1 | C | 4 | 2 | 0 | 5 | 6 |
| 1 | D | 9 | 3 | 5 | 0 | 1 |
| 1 | E | 10 | 4 | 6 | 1 | 0 |
| 2 | A | 0 | 1 | 3 | 4 | 5 |
| 2 | B | 1 | 0 | 2 | 3 | 4 |
| 2 | C | 3 | 2 | 0 | 5 | 6 |
| 2 | D | 4 | 3 | 5 | 0 | 1 |
| 2 | E | 10 | 4 | 6 | 1 | 0 |
| 3 | A | 0 | 1 | 3 | 4 | 5 |
| 3 | B | 1 | 0 | 2 | 3 | 4 |
| 3 | C | 3 | 2 | 0 | 5 | 6 |
| 3 | D | 4 | 3 | 5 | 0 | 1 |
| 3 | E | 5 | 4 | 6 | 1 | 0 |
| 4 | A | 0 | 1 | 3 | 4 | 5 |
| 4 | B | 1 | 0 | 2 | 3 | 4 |
| 4 | C | 3 | 2 | 0 | 5 | 6 |
| 4 | D | 4 | 3 | 5 | 0 | 1 |
| 4 | E | 5 | 4 | 6 | 1 | 0 |

A’s old route to E costs 10 (A–C–B–D–E). After the cost change, using B’s old distance to E of 4, A obtains 1+4=5 in the first round. Other routers propagate changes until the final stable matrix. **Final answer: A → B → D → E, cost 5.** Suggested marking: old matrix (1), update rounds (2), final route (1).

### Solution N5.8
Y and Z initially have costs 2 and 3 to X. After the direct link cost increases to 12, Y still sees Z’s stale estimate of 3. Alternate recomputations using the most recent available advertisement:

| Update | Y→X cost | Y next hop | Z→X cost | Z next hop | Calculation |
| --- | --- | --- | --- | --- | --- |
| 0 (before change) | 2 | X | 3 | Y | Stable old routes |
| 1 | 4 | Z | 3 | Y | Y: min(12,1+3)=4 |
| 2 | 4 | Z | 5 | Y | Z: min(20,1+4)=5 |
| 3 | 6 | Z | 5 | Y | Y: min(12,1+5)=6 |
| 4 | 6 | Z | 7 | Y | Z: min(20,1+6)=7 |
| 5 | 8 | Z | 7 | Y | Y: min(12,1+7)=8 |
| 6 | 8 | Z | 9 | Y | Z: min(20,1+8)=9 |
| 7 | 10 | Z | 9 | Y | Y: min(12,1+9)=10 |
| 8 | 10 | Z | 11 | Y | Z: min(20,1+10)=11 |
| 9 | 12 | X | 11 | Y | Y: min(12,1+11)=12 |
| 10 | 12 | X | 13 | Y | Z: min(20,1+12)=13 |

During the transient, Y forwards X-bound packets to Z and Z forwards them back to Y. At update 9, Y selects its direct link X (tie resolved as specified), breaking the loop; Z updates to 13 next. A further recomputation changes neither entry. **Final answer: Y cost 12 via X; Z cost 13 via Y.** This is a finite count-up example, not unbounded infinity. Suggested marking: initial state (0.5), loop and update sequence (1.5), termination/mitigation (1).

### Solution N5.9
Poison reverse means Z advertises infinity for X to Y because Y is Z’s next hop. X–Y subsequently fails. The table tracks destination X only.

| Event | Y cost / next hop | Z cost / next hop | Z advertises to Y for X | Explanation |
| --- | --- | --- | --- | --- |
| Before failure | 2 / X | 3 / Y | ∞ | Z’s route uses Y |
| Y detects failure | ∞ / — | 3 / Y | ∞ | min(∞,1+∞)=∞ |
| Z receives Y’s new vector | ∞ / — | ∞ / — | ∞ | min(1+∞)=∞ |
| Next recomputation | ∞ / — | ∞ / — | ∞ | No change |

Without poison reverse, first Y would calculate 1+3=4 via Z, then Z would calculate 1+4=5 via Y. A loop would form and costs continue increasing until a defined infinity threshold (if any). **Final answer: both Y and Z report ∞ for X; poison reverse avoids the two-node count-up.** Suggested marking: advertisement (1), failure updates (1), contrast (1).

### Solution N5.10
Use the synchronous recurrence: carry forward each old distance and compare all incoming edges from the previous row. Relax only listed directed edges.

| Pass | Strict improvements | S | A | B | C | T |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Initial | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | A: ∞→4 via S; B: ∞→5 via S | 0 | 4 | 5 | ∞ | ∞ |
| 2 | B: 5→2 via A; C: ∞→8 via A; T: ∞→13 via B | 0 | 4 | 2 | 8 | 13 |
| 3 | C: 8→5 via B; T: 13→10 via C | 0 | 4 | 2 | 5 | 10 |
| 4 | T: 10→7 via C | 0 | 4 | 2 | 5 | 7 |

Final distances and predecessor paths:

| Destination | Cost | Predecessor | Path |
| --- | --- | --- | --- |
| S | 0 | — | S |
| A | 4 | S | S → A |
| B | 2 | A | S → A → B |
| C | 5 | B | S → A → B → C |
| T | 7 | C | S → A → B → C → T |

**Final answer:** S → A → B → C → T; cost **7**. Suggested marking: initialization, iteration table, path/cost.

A negative edge can reduce the tentative label of an already-permanent vertex in another graph, invalidating the Dijkstra proof. This particular graph does not have a negative cycle. Its final estimates satisfy every edge inequality; an extra pass finds no strict improvement. Do not infer that every negative-edge graph fails Dijkstra, only that correctness is not guaranteed.

---
## H. Pseudocode and proof model answers

### F5.1 — Link-state routing (2 marks; L6 pp.20,25–29)
```text
at router x:
    discover neighbors using HELLO
    measure cost to each neighbor v
    construct LSP(x, sequence, age, list of (v, cost))
    store own LSP and flood to other routers

on receiving LSP from router u:
    if LSP is valid and newer than stored LSP[u]:
        store LSP[u]
        flood to relevant other neighbors
        build topology graph G from current LSP database
        run Dijkstra(G, x)
        construct routing table: destination, next hop, cost

on topology change:
    generate fresh LSP with updated cost and sequence
    flood and recompute routes
```
This is abstract protocol pseudocode, not an implementation of OSPF's reliable flooding or timing rules. Mention aging out old entries. Marking: LSP construction/distribution (1), topology + shortest-path computation (1).

### F5.2 — Dijkstra pseudocode (L6 p.21)
```text
DIJKSTRA(G, s, optional t):
    for every vertex v:
        dist[v] = infinity
        pred[v] = NIL
        permanent[v] = false
    dist[s] = 0
    repeat at most |V| times:
        u = non-permanent vertex with minimum dist[u]
        if no such u or dist[u] == infinity: break
        permanent[u] = true
        if t is given and u == t: break
        for each neighbor v of u with link cost c(u,v):
            if not permanent[v] and dist[u]+c(u,v) < dist[v]:
                dist[v] = dist[u]+c(u,v)
                pred[v] = u
    return dist, pred

PATH(s,t,pred,dist):
    if dist[t] == infinity: return unreachable
    path = empty list
    u = t
    while u != s:
        append u to path
        u = pred[u]
    append s to path
    reverse path
    return path
```
**[Beyond notes — complexity]** An array implementation with adjacency matrix takes O(V²) time and O(V²) graph storage, O(V) auxiliary space. An adjacency list and binary min-heap implementation with decrease-key takes O((V+E) log V) time and O(V+E) total storage. State assumptions; the lecture does not give these bounds. Marking: initialization (0.5), global minimum and permanence (0.5), relaxation (1), optional path reconstruction (0.5–1).

### F5.3 — Distributed distance-vector pseudocode (2 marks; L6 pp.7–11)
```text
at router x:
    D_x(x) = 0
    for each destination y != x: D_x(y) = infinity
    for each neighbor v:
        D_x(v) = c(x,v)      // after discovering direct link
        last[v] = unknown vector (infinity except self 0)
    send D_x to all neighbors

on new vector from neighbor v:
    last[v] = received vector
    RECOMPUTE()

on direct link cost/topology change:
    update neighbor set and c(x,v)
    initialize/remove last[v] as appropriate
    RECOMPUTE()

RECOMPUTE():
    new(x) = 0
    for each destination y != x:
        new(y) = min over neighbors v of (c(x,v) + last[v](y))
        nextHop(y) = minimizing neighbor, or NIL if unreachable
    if new differs from D_x:
        D_x = new
        send D_x to neighbors

on periodic timer:
    send current D_x to neighbors
```
Important: compute from scratch at each event, not `min(old,new)`; a cost increase must be able to increase an estimate. If no neighbors, min of empty set is infinity. For poison reverse, send an infinity metric for destinations whose next hop is the recipient. Marking: initialization/exchange (0.5), equation (1), triggers/updates (0.5).

### F5.4 — Centralized Bellman-Ford (3 marks) [Beyond notes]
The lecture covers the distributed BF recurrence; this is the equivalent single-source formulation useful for Q8-style graph numericals.
```text
BELLMAN_FORD(G, s):
    dist[s] = 0; dist[other vertices] = infinity
    pred[all vertices] = NIL
    for k = 1 to |V|-1:
        old = copy(dist)
        new = copy(old)
        for every directed edge (u,v,w):
            if old[u] != infinity and old[u]+w < new[v]:
                new[v] = old[u]+w
                pred[v] = u
        dist = new
        if dist == old: break
    for every directed edge (u,v,w):
        if dist[u] != infinity and dist[u]+w < dist[v]:
            report reachable negative cycle
    return dist,pred
```
Undirected edges must be represented in both directions. A negative undirected edge allows a negative closed walk, so negative-edge exercises here use directed graphs. The negative-cycle check is supplementary and irrelevant to ordinary nonnegative routing costs.

Derivation: after zero passes only a zero-edge path to s exists. Inductively a path of at most k edges is either already allowed at k−1 or consists of a path of at most k−1 edges to u followed by (u,v). Taking the minimum proves the row invariant. In a graph with no reachable negative cycle a shortest path can be chosen simple, hence uses at most |V|−1 edges. Complexity O(VE) time and O(V) auxiliary space, excluding graph storage (including previous/new arrays); an undirected graph has 2E directed relaxations per pass. Marking: initialization (0.5), passes and relaxation (1.5), termination/justification (1).

### F5.5 — Dijkstra correctness proof (3 marks) [Beyond notes — formal derivation]
**Claim:** Whenever vertex u is added to the reached set S, `dist[u]=d(s,u)`, where d(s,u) is the actual shortest-path cost from s to u. Assume all edge weights are nonnegative and u is reachable. Tentative labels represent actual discovered path costs, so `dist[v] >= d(s,v)` for reachable v.

**Base case:** Source s is selected first with `dist[s]=0=d(s,s)`.

**Induction hypothesis:** For every vertex already in S, its permanent label is equal to the true shortest distance.

**Induction step:** Let u be the unselected vertex with minimum tentative label. Take a shortest s-to-u path. Let y be the first vertex on this path not in S and x its immediate predecessor in S. When x was selected, edge (x,y) was relaxed. By the induction hypothesis and optimality of shortest-path prefixes,

$$dist[y]\le dist[x]+c(x,y)=d(s,x)+c(x,y)=d(s,y).$$

Tentative labels are actual path costs, hence `dist[y] >= d(s,y)` and equality holds. Since all remaining edge weights on the path are nonnegative, `d(s,y) <= d(s,u)`. Since u has the minimum tentative label among vertices outside S, `dist[u] <= dist[y]`. Thus,

$$d(s,u)\le dist[u]\le dist[y]=d(s,y)\le d(s,u).$$

All inequalities must be equalities. Therefore `dist[u]=d(s,u)`. By induction the claim holds for every selected reachable vertex. For unreachable nodes the label stays infinity and the algorithm can stop. QED.

Suggested 3-mark split: base case/invariant (0.5), crossing edge and relaxation (1), inequality using nonnegative weights and global selection (1), conclusion (0.5). **Must write the nonnegative-weight condition.**

Illustration (not a separate numerical): Let S contain s and x, and shortest path be `s → x → y → ... → u`, where y is first outside S. The proof uses y to bound the minimum tentative label; y need not equal u.

---
## I. Descriptive model answers

### S5.1 (2 marks)
Routing builds and maintains a table for determining the correct outgoing interface or next hop. Forwarding uses the table to move an individual packet to that interface. A routing table contains destination network ID, next hop and cost (L6 p.3). Marks: distinction 1, fields 1.

### S5.2 (3 marks)
Each router stores its local link costs, its own vector and the most recently advertised vectors of direct neighbors. It computes `Dx(y)=min_v{c(x,v)+Dv(y)}` for each destination y; the minimizing neighbor gives the next hop. The distance to itself is zero. Recalculation is triggered by a new changed vector or link-cost/topology change; periodic exchanges also occur. Changed vectors are advertised to neighbors. Marks: information 1, equation 1, triggers 1.

### S5.3 (3 marks)
Discover neighbors, measure link costs, build an LSP, flood LSPs, reconstruct the topology graph, and run Dijkstra to compute shortest routes. LSP sequence number distinguishes versions and prevents redundant processing; age limits the lifetime of old advertisements. Marks: six steps 2, sequence/age 1.

### S5.4 (2 marks)
| Distance vector | Link state |
|---|---|
| Exchanges cost vectors with neighbors | Floods local link states and builds topology |
| Bellman-Ford; RIP | Dijkstra; OSPF |
| Advantage: needs no full topology database | Advantage: topology-based recomputation, often faster convergence |
| Disadvantage: slow convergence/count-to-infinity | Disadvantage: flooding, computation and storage overhead |
Marks: comparison 1, respective advantages/disadvantages 1.

### S5.5 (3 marks)
When a link fails or its cost rises, neighbors may retain stale routes and advertise them back to each other, producing loops and increasing metrics until convergence. Split horizon suppresses an advertisement to the route's next hop. Poison reverse explicitly advertises infinity to that next hop; it does not prevent all longer loops. Hold-downs delay propagation of increased metrics in the lecture description and can slow convergence. Marks: definition/loop 1, split horizon/poison reverse 1, hold-down and limitation 1.

### S5.6 (2 marks)
RIP is a distance-vector protocol using hop count, UDP and periodic advertisements; the reachable hop limit is 15 (16 = infinity, clarification). OSPF is a link-state protocol using Dijkstra, bandwidth-related cost and IP directly; it has no RIP-style hop limit. Marks: RIP 1, OSPF 1.

### S5.7 (3 marks)
OSPF divides the AS into areas connected by a backbone (Area 0). ABRs connect areas; ASBRs connect the OSPF domain with external routing domains; backbone routers participate in the backbone. The neighbor table stores neighbors; topology table records area topology information; routing table contains best routes. Marks: areas/roles 2, tables 1. The notes mention “Level 1/2”; use explicit OSPF roles instead of treating that phrase as a standard OSPF classification.

### S5.8 (3 marks)
Type 1: Router LSA — links/costs of local router. Type 2: Network LSA — DR describes attached routers. Type 3: Network Summary — ABR advertises inter-area network reachability. Type 4: ASBR Summary — ABR advertises how to reach an ASBR (standard correction of slide 32 **[Beyond notes]**). Type 5: External LSA — ASBR advertises external routes. Marks: any correct five descriptions 2.5, scope/origin distinction 0.5.

### S5.9 (2 marks)
Intradomain routing operates within an AS and commonly seeks lowest metric routes; RIP and OSPF are examples. Interdomain routing operates between ASes. BGP is path-vector routing and emphasizes loop-free reachability; routes may be selected by policy rather than shortest additive link cost **[Beyond notes — policy elaboration]**. Marks: each 1.

### S5.10 (3 marks)
Ping sends ICMP Echo Request (8/0); the destination may return Echo Reply (0/0), allowing the sender to measure RTT. Traceroute increases TTL progressively, records router addresses from ICMP Time Exceeded (11/0) messages, and classic UDP traceroute can terminate with Port Unreachable (3/3). A missing response is not proof of unreachability **[Beyond notes]**. Marks: ping 1, TTL and intermediate replies 1, termination/message types 1.

---
## J. Answer keys (quick revision)
### J1. Numerical final answers

| ID | Difficulty | Marks | Final answer |
| --- | --- | --- | --- |
| N5.1 | Easy | 2 | A→C→B→D, cost 6 |
| N5.2 | Medium | 3 | A→C→E→F, cost 7 (equal-cost paths possible) |
| N5.3 | PYQ-level | 4 | A→C→E→F→H→I, cost 13 |
| N5.4 | Medium | 3 | A→C→B→D→E, cost 8 |
| N5.5 | PYQ-level | 4 | A→C→B→D→E→F→G, cost 11 |
| N5.6 | PYQ-level | 4 | A→B→C→D, cost 9 |
| N5.7 | Hard | 4 | A→B→D→E, cost 5 |
| N5.8 | PYQ-level | 3 | Y:12 via X; Z:13 via Y |
| N5.9 | Medium | 3 | Both ∞ |
| N5.10 | Hard | 4 | S→A→B→C→T, cost 7 |

### J2. MCQ answer key and explanations

| Question | Correct | Explanation |
| --- | --- | --- |
| M5.1 | B | Link state computes routes using Dijkstra on the learned topology. |
| M5.2 | C | min(4+5,2+9)=9 via a. |
| M5.3 | C | Select the global minimum tentative label, 3. |
| M5.4 | B | Neighbors exchange destination cost estimates. |
| M5.5 | B | Stale cost estimates create routing loops and increasing metrics. |
| M5.6 | D | Advertise the route to its own next hop as unreachable. |
| M5.7 | C | A→B→C costs 2+3=5. |
| M5.8 | B | Age allows stale link-state information to expire. |
| M5.9 | A | RIP uses hop count and UDP, as in slide 19. |
| M5.10 | C | RIP has a maximum usable metric of 15; 16 is infinity. |
| M5.11 | B | min(11,6+4)=10. |
| M5.12 | A | Each pass extends an earlier path by at most one edge. |
| M5.13 | B | The LSP database is used to reconstruct the graph. |
| M5.14 | C | BGP advertises reachability between autonomous systems. |
| M5.15 | B | Equal-cost ties can produce different valid shortest-path trees. |
| M5.16 | C | Echo request is 8/0; echo reply is 0/0. |
| M5.17 | A | TTL expiry can trigger ICMP Time Exceeded. |
| M5.18 | C | 2^32 seconds / (365×24×3600) ≈ 136.2 years; slide 28 rounds to about 137. |

### J3. True/False answer key and justifications

| Question | Answer | Justification |
| --- | --- | --- |
| T5.1 | False | It needs local link costs and the latest vectors from neighbors. |
| T5.2 | True | This global selection is explicit in slide 21. |
| T5.3 | False | Slide 17 limits it to the two-router loop mechanism. |
| T5.4 | True | Sequence numbers distinguish LSP versions; age also controls expiry. |
| T5.5 | False | The lecture assigns hop count to RIP and bandwidth-related cost to OSPF. |
| T5.6 | False | Its permanent-label argument needs nonnegative weights. |
| T5.7 | False | Routing builds tables; forwarding uses them (L5 p.29). |
| T5.8 | False | Filtering, loss and other causes can prevent a reply. |

---
## K. One-page exam revision sheet

| Concept | Essential notation / reminder |
|---|---|
| DV update | Dx(y) ← min_v(c(x,v)+Dv(y)); self distance = 0 |
| Dijkstra | Select global min tentative, make permanent, relax; nonnegative weights |
| Relaxation | dist[v] ← min(dist[v], dist[u]+c(u,v)) |
| Synchronous Bellman-Ford | Old row only; at most V−1 passes without reachable negative cycle [Beyond notes] |
| DV initial state | Self=0; others=∞ before discovery; direct costs after discovery |
| Count-to-infinity | Stale neighbor information → loop → increasing costs |
| Split horizon | Do not advertise back to next hop |
| Poison reverse | Advertise ∞ back to next hop; two-node limitation |
| Link state | HELLO → cost → LSP → flood → topology → Dijkstra |
| LSP | Sender, neighbor/cost list, sequence, age |
| RIP | Bellman-Ford, UDP, hop count, ~30 s; 16=∞ |
| OSPF | Link state, directly over IP, bandwidth-related cost, areas |
| BGP | Path vector, inter-AS reachability, CIDR |
| ICMP | Echo 8/0 and 0/0; TTL expired 11/0; port unreachable 3/3 |
| Proof | d(s,u) ≤ dist[u] ≤ dist[y] = d(s,y) ≤ d(s,u) |

**Last-minute checklist**
- [ ] I can draw a graph from an edge list and label each edge correctly.
- [ ] I can write Dijkstra rows with predecessor and selected tree edge, including ties.
- [ ] I can distinguish Dijkstra from Prim and Bellman-Ford from a distributed DV table.
- [ ] I can compute synchronous BF with old-row updates only.
- [ ] I can update all routers' vectors simultaneously.
- [ ] I can demonstrate count-to-infinity with a concrete cost increase and show convergence.
- [ ] I can explain split horizon and poison reverse and their limits.
- [ ] I can reproduce both routing-protocol pseudocodes and the Dijkstra proof.
- [ ] I know RIP/OSPF/BGP and ICMP message types.

**Study order for this part:** N5.3, N5.5, N5.6, N5.8; then F5.1, F5.3 and F5.5. These cover the exact *skills* asked for 17 marks in the reference paper. Finish the remaining variations and objective questions.

**Scope decisions:** Lecture terminology and page references are preserved. Centralized BF pseudocode, formal proofs, complexity analysis, negative-edge example, and corrections/qualifications are explicitly supplementary. CIDR/subnetting was covered in Part 4. The official PYQ solution and full mock are reserved for Parts 9 and 10.

**Part 5 complete.** Next: Part 6 — Transport Layer (UDP/TCP headers, checksum, SEQ/ACK, handshakes, teardown, MSS, RTT estimators, Nagle, silly window syndrome).
