# Networking Concepts (IT514) — Practice Workbook
## Part 9 of 10 — Fully Solved 2025 End-Sem PYQ
Indian Institute of Information Technology Allahabad | M.Tech (MNS, PNS), Semester 1

**Original exam:** 19 December 2025, 10:30 am–1:30 pm, 40 marks, attempt all questions. Instructors on paper: Dr. Kesav Ram Kaza and Dr. Vijay Kumar Chaurasiya.

**Source:** all three uploaded photographs of the original paper (pages 1–3), checked directly. Questions are paraphrased below, preserving all numerical inputs, requested tasks and original question totals. Suggested submark allocations are my proposed marking scheme, not an official key. For answers requiring facts not developed in lecture slides, `[Beyond notes]` is used. The original PYQ is intentionally solved here; the additional practice questions at the end are newly created variants.

## A. Quick recap and paper structure

| Q | Topic | Marks | Primary source |
|---|---|---:|---|
|1|Switching|2|L1 p.7; L5 p.4|
|2|Eight T/F statements|4|L3 DLL, L4, L7, L9 + supplementary DNS/HTTP|
|3|Nyquist, baud|3|L3 Physical|
|4|TCP and IPv4 fields|4|L7 pp.8–9,17; L8 pp.11–15; L5 p.12|
|5|TCP header, SEQ/ACK|3|L7 pp.8–10,17|
|6|Network delays and overhead|4|L3 DLL pp.3–10|
|7|Link state, distance vector, count-to-infinity|8|L6 pp.6–29|
|8|Dijkstra and Bellman-Ford|6|L6 pp.10–11,20–24|
|9|Dijkstra proof|3|L6 p.21 + supplementary proof|
|10|Hamming code|3|L3 DLL pp.47–55|
|**Total**||**40**||

Core formulas:
- Nyquist: maximum baud rate `D=2H`; bit rate `R=D log2(V)`, where H is bandwidth in Hz and V is signal levels. Maximum `R=2H log2(V)` for ideal noiseless channel.
- Latency `L=Tprop+Ttrans+Tqueu+Tproc`; `Tprop=distance/speed`, `Ttrans=bits/bps`.
- DV: `Dx(y)=min_v{c(x,v)+Dv(y)}` over neighbors v.
- Dijkstra: relax `dist[v]=min(dist[v],dist[u]+c(u,v))`; select smallest tentative distance.
- Hamming: minimum r satisfying `m+r+1≤2^r`; positions 1,2,4,8,... are redundant bits.
- TCP: byte-stream numbering (L7 p.17); SYN consumes one sequence number (L7 p.10). ACK points to next expected byte. `[Beyond notes — explicit header-length and FIN rule]` Header bytes=4×HdrLen; normal FIN consumes one sequence number, pure ACK consumes none.

## B. Full solved paper (40 marks)

### Q1 — Packet switching versus circuit switching (2 marks)
**Task:** Compare the two techniques and explain when each is advantageous.

**Exam-ready answer:** Packet switching divides data into packets sharing network links. Routers forward packets using routing information and buffer them when contention occurs. Circuit switching establishes a circuit with reserved communication resources before transfer.

| Packet switching | Circuit switching |
|---|---|
| Shared resources; no dedicated reservation required | Reserved resources for established circuit |
| Variable delay due to queueing | More predictable delay after setup |
| Suitable for bursty data (e.g., web/file traffic) | Suitable for continuous traffic needing predictable capacity (e.g., traditional telephone circuit) |

The comparison expands L1's postal/telephone analogies. `[Beyond notes — conceptual elaboration]` Packet switching can be connection-oriented or connectionless; do not claim it always lacks setup.

**Suggested marking:** two correct distinctions 1; suitable applications and rationale 1.

### Q2 — True/False (8 × 0.5 = 4 marks)

| Part | Paraphrased statement | Recommended answer | One-line justification |
|---|---|---|---|
|a|Slow start aims to avoid router queue overflow.|True (intended)|It probes available capacity gradually instead of initially flooding the network; it does not guarantee zero overflow. L9 pp.17,23,27.|
|b|Ethernet has stronger bit-error detection than UDP.|True (usual comparison)|Ethernet's CRC-32 provides stronger error-detection properties than UDP's 16-bit one's-complement checksum. L3 DLL pp.26,31–45; L7 p.4. Direct comparison is [Beyond notes].|
|c|UDP guarantees ordered delivery.|False|UDP does not provide TCP-style reliable ordered delivery. L7 pp.3,5.|
|d|DNS queries use TCP sockets.|False as a blanket/default claim|Conventional DNS commonly uses UDP, but also supports TCP; some queries do use TCP. [Beyond notes].|
|e|Iterative DNS requires shorter socket connections than recursive DNS.|True under the likely classroom interpretation; not universally true|An iterative server can answer/referral immediately, whereas recursive resolution may require contacting other servers before responding. Actual socket duration is not guaranteed and UDP is connectionless. [Beyond notes].|
|f|Repeating every bit twice detects all errors perfectly.|False|If both copies of a bit are flipped, they still match, so the corruption escapes detection.|
|g|Cookies permit HTTP state across sessions.|True|Cookies let a server associate later requests with stored state/identifiers, subject to cookie lifetime and scope. [Beyond notes].|
|h|A server can open 2^64 TCP sockets.|False as a practical capacity claim|TCP four-tuple identifies connections, but tuple space is not actual simultaneous socket capacity. L7 p.9; [Beyond notes — limits].|

**Marking:** 0.5 for each correct classification. This is an inferred key, particularly for (d), (e), (h); the instructor's key is not available.

**Clarifications for revision (not necessary to write all in a 0.5-mark exam response):**
- (a) L9 calls the direct objective determining available capacity; avoiding an initial burst helps prevent congestion, but overflow can still occur as cwnd grows.
- (d) DNS can run on UDP or TCP port 53; TCP may be used after truncation or for other DNS operations. If wording means merely that DNS *can* use TCP, True is valid. The lecture's p.2 shows DNS under UDP; it does not discuss TCP exceptions.
- (e) No universal theorem compares socket durations. If the grader uses strict protocol guarantees, False with that qualification is defensible. For the likely intended textbook comparison, write True with an explanation about server work.
- (h) For IPv4, a four-tuple has nominal widths 32+16+32+16=96 bits. Holding the server's IP fixed leaves a nominal 64-bit space if both port numbers and remote IP vary. Holding its IP and listening port fixed leaves a nominal 48-bit remote identifier space. These are upper combinatorial spaces, not achievable socket counts; reserved values, OS resources, and protocol restrictions reduce them. An examiner who specifically intended a theoretical fixed-server-IP tuple count might expect True. State the assumption rather than presenting 2^64 as an unconditional real capacity.
- Ethernet CRC is actually covered in L3/L4, and the TCP four-tuple diagram is L7 p.9; only the extra comparative/limit reasoning is beyond notes.

### Q3(a) — Nyquist feasibility (2 marks)
**Given:** R=12,000 bps; V=16 signal levels; H=5 kHz.

Bits per signal element = log2(16)=4 bits/symbol.

$$D=\frac{R}{\log_2V}=\frac{12000}{4}=3000\ \text{baud}$$

Nyquist maximum signaling rate:
$$D_{max}=2H=2(5000)=10000\ \text{baud}$$

Alternatively maximum data rate:
$$R_{max}=2H\log_2V=2(5000)(4)=40000\ \text{bps}$$

Since 3000≤10000 (equivalently 12000≤40000), **yes, the signal fits the ideal noiseless 5 kHz channel under Nyquist's assumptions.** Actual noise/distortion constraints require further information.

**Final:** 3000 baud; feasible. Minimum Nyquist bandwidth=1500 Hz (optional check).

**Marking:** baud formula and calculation 1; Nyquist feasibility calculation and conclusion 1.

### Q3(b) — Bit rate from baud (1 mark)
Given V=8, D=2000 baud.
$$R=D\log_2V=2000\log_2(8)=2000(3)=6000\ \text{bps}$$
**Final: 6000 bps (6 kbps).** (Formula 0.5, answer 0.5.)

### Q4(a) — TCP sequence and window (2 marks)
Given SEQ=8000, ACK=16000, Window=4096 bytes, payload=512 bytes. Assume ordinary data segment, no SYN/FIN (neither specified).

(i) Data occupies bytes numbered 8000 through 8511. TCP numbers bytes, not segments.
$$NextSEQ=8000+512=8512$$
**Final: 8512.** (1 mark.)

(ii) AdvertisedWindow tells the peer how much receive-window capacity is available. It limits outstanding unacknowledged bytes and prevents overrunning the receiver's buffer. Window=4096 B advertises a receive window of 4096 B relative to its ACK. This is independent of the segment's own 512-byte payload. (1 mark.)

### Q4(b) — Header fields (2 marks)
(i) **Time To Live (TTL):** IPv4 TTL limits how many forwarding hops a packet can survive. Each router decrements TTL; when it expires, the packet is discarded. This prevents indefinite packet circulation in routing loops. (1)

(ii) **IPv4 Header Checksum:** It detects corruption of the IPv4 header, not its payload. Because forwarding changes TTL, the header checksum must be updated accordingly. `[Beyond notes — explicit coverage and updating detail]` (1)

### Q5 — TCP header and SEQ/ACK (3 marks)
**Given:** ISN(A)=1000; ISN(B)=2000; ACK field=1500; HdrLen=5 (no options); Window=2048 B; flags SYN,ACK; payload=500 B.

The question mixes handshake and data fields. State the following assumption explicitly: A's SYN uses ISN=1000, and the 500 data bytes are counted after the SYN (whether following normal setup or accompanying SYN as the given hypothetical).

**(a) Header size and next SEQ (2 marks):**

TCP header length counts 32-bit words. `[Beyond notes — explicit field unit]`
$$HeaderSize=5\times4=20\ \text{bytes}$$

SYN occupies one position in sequence space. First data byte is 1001, and 500 bytes occupy 1001 through 1500 inclusive.
$$NextSEQ=1000+1+500=1501$$
**Final: 20 bytes; next SEQ=1501.** (1 each.)

**(b) ACK generated by B (1 mark):**

Assuming B has received all bytes in order and the SYN is accounted for, the next expected byte is 1501.
$$ACK_B=1501$$
**Final: ACK=1501.**

**Ambiguity note:** If the examiner treats 1000 as the SEQ of an ordinary 500-byte data-only segment (ignoring the stated SYN flag), both next SEQ and B's ACK are 1500. If the handshake already occurred and 1000 is the *ISN*, then data starts at 1001 and the answer is still 1501. The provided ACK=1500 is the A→B acknowledgement of B's stream, not the base for computing the ACK that B sends for A's data. It also does not match B's stated ISN in an ordinary fresh SYN+ACK exchange (expected ACK for B's SYN would be 2001, absent other data). The entire header cannot be interpreted as a normal internally consistent handshake. Do not calculate 1500+500 just because that ACK field was supplied. A TCP ACK's own sequence number belongs to its sender's separate stream.

### Q6 — Delays and messaging overhead (4 marks)
**Given:** 50 µs outgoing processing, 50 µs incoming processing; propagation speed 10 cm/ns; entire message processed before send/receive. No extra headers or queueing specified; treat message size as transmission size and assume a single packet. Overhead refers to fixed OS processing only, not link framing or ACK traffic.

First convert:
$$10\ \text{cm/ns}=0.1/10^{-9}=10^8\ \text{m/s}$$
$$T_{proc}=50+50=100\ \mu s$$

#### (a) 100 m, 100 Mbps Ethernet propagation delay (1 mark)
$$T_{prop}=100/10^8=10^{-6}\ \text{s}=1\ \mu s$$
**Final: 1 µs.**

#### (b) Application-to-application delivery of 1000 bytes (1 mark)
$$T_{trans}=\frac{1000\times8}{100\times10^6}=80\ \mu s$$
$$L=50+80+1+50=181\ \mu s$$
**Final: 181 µs.**

#### (c) Messaging overhead fraction (1 mark)
$$f=\frac{100}{181}=0.5524861878$$
**Final: fraction 0.55249, or 55.2486%.** `[Beyond notes — overhead ratio derived from question]`

#### (d) 16,000 km fibre, 100 Gbps, 10,000 bytes (1 mark)
Use the question's explicit 10 cm/ns for all networks, not the lecture's different typical optical-fibre speed.
$$T_{prop}=\frac{16000\times1000}{10^8}=0.16\ \text{s}=160000\ \mu s$$
$$T_{trans}=\frac{10000\times8}{100\times10^9}=0.8\ \mu s$$
$$L=160000+0.8+100=160100.8\ \mu s$$
$$f=\frac{100}{160100.8}\approx0.0006246065$$
**Final: fraction ≈0.0006246065, or 0.06246065%.** Propagation dominates.

| Component | Ethernet (µs) | Fibre (µs) |
|---|---:|---:|
| Sender processing |50|50|
| Transmission |80|0.8|
| Propagation |1|160000|
| Receiver processing |50|50|
| **Total** |**181**|**160100.8**|
| **Overhead percentage** |**55.2486%**|**0.06246065%**|

**Exam tip:** The phrase send and receive describes one-way delivery with both hosts' processing, not an RTT. The paper does not ask for an acknowledgement round trip.

### Q7(a) — Link-state routing pseudocode (2 marks)
Based on L6 pp.20–29. For each router x:
```text
Discover neighbors and measure cost c(x,v)
Build LSP containing router ID, sequence number, age,
    list of neighbors and link costs
Flood fresh LSPs throughout the network
Store newest valid LSP from each router
Build topology graph G(V,E)
Run Dijkstra(G, x) to obtain shortest paths
Install forwarding table (destination, next hop, cost)
On topology change, advertise new LSP and recompute
```
If asked to show the shortest-path component explicitly:
```text
for v in V: dist[v]=infinity; parent[v]=NIL
S={} ; dist[x]=0
while there is a reachable unselected vertex:
    u = unselected vertex with minimum dist[u]
    add u to S
    for each neighbor v not in S:
        if dist[u]+c(u,v) < dist[v]:
            dist[v]=dist[u]+c(u,v)
            parent[v]=u
```
**Marking:** neighbor discovery/cost 0.5; LSP flooding/topology 0.5; shortest-path computation 0.5; route installation/recomputation 0.5. The second block strengthens the answer if the grader expects Dijkstra.

### Q7(b) — Distance-vector routing pseudocode (2 marks)
L6 pp.6–11. Each router x keeps its vector and most recently advertised vector of each neighbor v.
```text
Dx(x)=0; Dx(y)=infinity for y != x
for each neighbor v: c(x,v)=direct link cost
exchange initial vectors with neighbors
on new neighbor vector or link cost change:
    store changed information
    for each destination y != x:
        Dx_new(y)=min over neighbors v {c(x,v)+Dv(y)}
        nextHop[y]=neighbor achieving minimum (if finite)
    Dx_new(x)=0
    if Dx_new differs from Dx:
        Dx=Dx_new
        send Dx to all neighbors
periodically advertise Dx as specified by protocol
```
At initialization, a direct-neighbor distance can be initialized to its direct cost (equivalently learned from the neighbor's self-distance 0). No topology-wide knowledge is required.

**Marking:** initialization 0.5; neighbor exchange 0.5; Bellman-Ford recurrence and next hop 0.5; update trigger/advertise 0.5.

### Q7(c) — Distance vector vs link state (2 marks)
| Feature | Distance vector | Link state |
|---|---|---|
| Information | Neighbors' distance vectors | Entire topology reconstructed from LSPs |
| Exchange | With immediate neighbors | Floods link state to all routers in domain |
| Algorithm | Bellman-Ford recurrence | Dijkstra |
| Advantage | Simpler local state and computation | Faster convergence generally; topology knowledge |
| Disadvantage | Count-to-infinity, routing loops, slow bad-news propagation | More topology memory, computation and flooding overhead |
| Example | RIP | OSPF |

**Marking:** two differences 1; advantages and disadvantages of both 1. Do not say link state can never have transient loops.

### Q7(d) — Count-to-infinity (2 marks)
Original undirected edge list: `(X,Y,4), (Y,Z,1), (X,Z,50)`.
```text
      Y
     / \
    4   1
   /     \
  X---50--Z
```
Count-to-infinity occurs when routers repeatedly advertise stale routes to a destination through one another after a link-cost increase/failure. Distances increase gradually instead of converging immediately; a routing loop may exist during this period.

Initially Y reaches X directly at cost 4. Z reaches X via Y at cost 1+4=5 (cheaper than direct 50).

**Assumption required:** The question says the X–Y link cost changes, but does not specify the new value. Choose a large increase **4→60**; no split horizon/poison reverse. Use alternating triggered updates (Y updates, then Z updates), and only show distances to X. The new real optimal routes are Z→X (50), Y→Z→X (51).

| Update event | Y's cost to X | Z's cost to X | Explanation |
|---|---:|---:|---|
| Before increase |4|5|Y direct; Z via Y|
| Y learns new link cost |6|5|min(60,1+5)=6; chooses Z|
| Z receives Y=6 |6|7|min(50,1+6)=7; chooses Y|
| Y receives Z=7 |8|7|min(60,1+7)=8|
| Z receives Y=8 |8|9|min(50,1+8)=9|
| Further exchanges |10,12,…,48|11,13,…,49|Both mistakenly use each other; cost grows|
| Y receives Z=49 |50|49|min(60,1+49)=50|
| Z receives Y=50 |50|50|min(50,51)=50; switches direct|
| Y receives Z=50 |51|50|min(60,51)=51; converged|

Complete alternating round pairs (after Y and Z have each updated):

|Round|Y cost|Z cost|Round|Y cost|Z cost|
|---:|---:|---:|---:|---:|---:|
|0|4|5|13|30|31|
|1|6|7|14|32|33|
|2|8|9|15|34|35|
|3|10|11|16|36|37|
|4|12|13|17|38|39|
|5|14|15|18|40|41|
|6|16|17|19|42|43|
|7|18|19|20|44|45|
|8|20|21|21|46|47|
|9|22|23|22|48|49|
|10|24|25|23|50|50|
|11|26|27|24|51|50|
|12|28|29||||

The alternate direct link caps the growth; this example is slow counting toward a finite valid path rather than literal unbounded infinity. A small cost change/decrease need not trigger this problem. Split horizon and poison reverse prevent the specific two-router feedback loop but not all larger loops (L6 pp.17–18).

**Suggested exam length:** definition, original graph with changed link labelled 60, first two or three updates, ellipsis and stable result, mitigation if space permits. **Marking:** definition/loop 1; correct graph example and sequence 1.

### Q8 — Original nine-node graph (6 marks)
Both algorithms use the same undirected graph. Exact edge list read from page 3:
```text
(A,C,1)   (A,B,5)   (B,C,2)   (B,D,1)
(C,D,1)   (C,E,3)   (D,E,8)   (E,G,2)
(E,H,2)   (E,F,2)   (G,H,5)   (F,H,4)
(H,I,2)
```
9 vertices, 13 edges; all costs nonnegative. Layout for redraw: top row A,C,G,H,I; bottom row B,D,E,F. Draw edges from list (layout not an extra source of edges). Use alphabetical tie-breaking among equal tentative distances; retain first predecessor if costs tie.

#### Q8(a) — Dijkstra from A to I (3 marks)
Initialize `dist[A]=0`, all other dist=∞. Let S be the set of permanent/reached vertices. At every step choose the unselected vertex with the smallest tentative distance, relax neighbors, and store predecessor on strict improvement.

Cells below show distance after relaxing the selected vertex (including already permanent vertices).

| Step | Selected u | Reached set S | A | B | C | D | E | F | G | H | I |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|0|—|∅|0|∞|∞|∞|∞|∞|∞|∞|∞|
|1|A|A|0|5|1|∞|∞|∞|∞|∞|∞|
|2|C|AC|0|3|1|2|4|∞|∞|∞|∞|
|3|D|ACD|0|3|1|2|4|∞|∞|∞|∞|
|4|B|ACDB|0|3|1|2|4|∞|∞|∞|∞|
|5|E|ACDBE|0|3|1|2|4|6|6|6|∞|
|6|F|ACDBEF|0|3|1|2|4|6|6|6|∞|
|7|G|ACDBEFG|0|3|1|2|4|6|6|6|∞|
|8|H|ACDBEFGH|0|3|1|2|4|6|6|6|8|
|9|I|ACDBEFGHI|0|3|1|2|4|6|6|6|8|

**Relaxation highlights:**
- A: B=5,C=1.
- C: B=min(5,1+2)=3,D=1+1=2,E=1+3=4.
- D: B candidate 2+1=3 (tie, retain C), E candidate 2+8=10 (no change).
- E: F=G=H=4+2=6.
- F: H candidate 6+4=10; G: H candidate 6+5=11; both worse.
- H: I=6+2=8.

**Order of selected tree edges:** A–C(1), C–D(1), C–B(2), C–E(3), E–F(2), E–G(2), E–H(2), H–I(2). A is initial source and selects no incoming edge. F,G,H can be selected in other orders with the same final distances. B could have predecessor D under a different equal-cost tie rule.

| Destination | Final cost | One shortest path |
|---|---:|---|
|A|0|A|
|B|3|A–C–B (or A–C–D–B)|
|C|1|A–C|
|D|2|A–C–D|
|E|4|A–C–E|
|F|6|A–C–E–F|
|G|6|A–C–E–G|
|H|6|A–C–E–H|
|I|8|A–C–E–H–I|

**Final shortest path: A → C → E → H → I. Cost = 1+3+2+2 = 8.**

**Marking:** initialization/selection rule 0.5; complete updates 1.5; edge order 0.5; final path and cost 0.5.

#### Q8(b) — Bellman-Ford from A to I (3 marks)
For a reproducible table, use synchronous relaxation: every pass reads only the previous row. Each undirected edge is considered in both directions. `d_k(v)` is the minimum cost from A to v using at most k edges.
$$d_k(v)=\min\left(d_{k-1}(v),\min_{u\in N(v)}[d_{k-1}(u)+c(u,v)]\right)$$
Initialization `d_0(A)=0` and all others ∞.

| Pass k | A | B | C | D | E | F | G | H | I | Improved vertices |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
|0|0|∞|∞|∞|∞|∞|∞|∞|∞|—|
|1|0|5|1|∞|∞|∞|∞|∞|∞|B,C|
|2|0|3|1|2|4|∞|∞|∞|∞|B,D,E|
|3|0|3|1|2|4|6|6|6|∞|F,G,H|
|4|0|3|1|2|4|6|6|6|8|I|
|5|0|3|1|2|4|6|6|6|8|None|

- Pass 1: reach A's neighbors B,C.
- Pass 2: B via C costs 3; D via C costs 2; E via C costs 4.
- Pass 3: E reaches F,G,H at 6; no improvement to earlier vertices.
- Pass 4: H reaches I at 8.
- Pass 5: unchanged; all distances have converged. In the absence of negative cycles, no more than |V|−1=8 passes are needed in general. `[Beyond notes — pass bound and synchronous formulation]`

**Final shortest path A → C → E → H → I; cost 8.** In-place edge relaxation may converge in fewer passes depending on edge order; state which method you use.

**Marking:** initialization and recurrence 0.5; correct iteration table 1.5; convergence 0.5; final path/cost 0.5.

### Q9 — Dijkstra correctness proof (3 marks)
**Claim:** When Dijkstra inserts vertex u into the reached set, `dist[u]=d(s,u)` where d(s,u) is the shortest-path cost from source s. Assume all edge weights are nonnegative (as in the lecture algorithm's routing setting). `[Beyond notes — formal proof of lecture algorithm]`

**Proof by induction on the reached set S.**

Base case: s is selected first, `dist[s]=0=d(s,s)`.

Induction hypothesis: every vertex already in S has correct permanent distance. Let u be the next reachable vertex with minimum tentative distance outside S.

Suppose, for contradiction, `dist[u]>d(s,u)`. Consider a shortest s→u path. Let y be the first vertex on this path outside S and x its predecessor in S. By induction, `dist[x]=d(s,x)`. When x was selected, edge (x,y) was relaxed, so
$$dist[y]\le dist[x]+c(x,y)=d(s,y).$$
Every finite tentative distance is the cost of an actual path from s, hence `dist[y]≥d(s,y)`; equality follows.

Since edge weights are nonnegative, the shortest-path prefix to y cannot cost more than the full path to u:
$$d(s,y)\le d(s,u).$$
Because u is chosen as the minimum tentative-distance vertex outside S,
$$dist[u]\le dist[y]=d(s,y)\le d(s,u).$$
But tentative dist[u] cannot be below the true shortest-path cost, so `dist[u]≥d(s,u)`. Thus
$$\boxed{dist[u]=d(s,u)}$$
contradicting the assumption. The invariant holds for each selected reachable vertex. Unreachable vertices retain infinity. **Hence proved.**

**Marking:** base + induction hypothesis 1; first outside vertex/relaxation and nonnegative prefix 1; inequality and conclusion 1.

**Common mistakes:** choosing smallest edge instead of smallest tentative total cost; not stating nonnegative weights; claiming distance cannot decrease merely because a node is marked permanent (circular reasoning).

### Q10 — Hamming code for 1001000 (even parity) (3 marks)
Use L3 DLL p.48 numbering: **left to right, starting at 1**. This matters because some textbooks label right to left.

#### (a) Redundant bits (1 mark)
Message length m=7.
$$m+r+1\le 2^r$$
For r=3: 7+3+1=11>8 (fails).
For r=4: 7+4+1=12≤16 (satisfies).
**Final: r=4; total code length=11 bits.**

#### (b) Parity bits and transmitted word (1 mark)
Reserve powers of two: p1, p2, p4, p8. Insert data bits in positions 3,5,6,7,9,10,11.

| Position |1|2|3|4|5|6|7|8|9|10|11|
|---|---|---|---|---|---|---|---|---|---|---|---|
| Role |p1|p2|d1|p4|d2|d3|d4|p8|d5|d6|d7|
| Initial value |?|?|1|?|0|0|1|?|0|0|0|

| Parity bit | Positions checked (including parity) | Data ones count | Value for even parity |
|---|---|---:|---:|
|p1|1,3,5,7,9,11|2|0|
|p2|2,3,6,7,10,11|2|0|
|p4|4,5,6,7|1|1|
|p8|8,9,10,11|0|0|

| Position |1|2|3|4|5|6|7|8|9|10|11|
|---|---|---|---|---|---|---|---|---|---|---|---|
| Final bit |0|0|1|1|0|0|1|0|0|0|0|

**Final p1=0,p2=0,p4=1,p8=0; codeword `00110010000`.**

#### (c) Detect and correct bit 6 error (1 mark)
Position 6 originally 0; received value 1. Received word `00110110000`.

Use syndrome bit 1 when a parity check FAILS, 0 when it PASSES. L3 DLL p.55 reverses these words; its intended syndrome method must use the failed-check convention for a zero syndrome on an error-free codeword.

| Check | Received bits in check set | Number of ones | Syndrome bit |
|---|---|---:|---:|
|s1|0,1,0,1,0,0|2|0|
|s2|0,1,1,1,0,0|3|1|
|s4|1,0,1,1|3|1|
|s8|0,0,0,0|0|0|

$$S=(s_8s_4s_2s_1)_2=(0110)_2=6$$
Flip bit 6 back from 1 to 0. Corrected codeword `00110010000`; extract data positions to recover `1001000`.

**Final: syndrome 6, corrected bit 6, original data recovered.** Single-error assumption; ordinary Hamming correction does not reliably distinguish all multi-bit errors.

## C. Extra PYQ-style numerical variants (8 questions, not part of original 40 marks)

These are separate additional practice tasks. Attempt before checking Section G.

| ID | Difficulty | Marks | Question |
|---|---|---:|---|
|N9.1|Easy|2|A noiseless channel has H=4 kHz; V=8; desired R=15000 bps. Find baud and check feasibility.|
|N9.2|Easy|2|TCP SEQ=9200, payload=750 B, ordinary ACK data segment. Find last byte and next SEQ.|
|N9.3|Medium|3|A host sends SYN with ISN=3000, then 900 data bytes after successful handshake. HdrLen=7. Find header bytes, first data SEQ and ACK after in-order receipt.|
|N9.4|PYQ-level|4|Sender processing=30 µs, receiver=70 µs, distance=400 m, propagation=200 m/µs, link=100 Mbps, payload=2000 B. No other delays. Find propagation, transmission, total and overhead percentage.|
|N9.5|PYQ-level|3|Fibre length=8000 km, speed=100 m/µs, bandwidth=20 Gbps, 5000-byte message, total fixed processing=100 µs. Find one-way total and overhead percentage.|
|N9.6|Medium|3|Dijkstra from A to E. Undirected edges (A,B,2),(A,C,6),(B,C,1),(B,D,5),(C,D,2),(D,E,3),(C,E,9). Give full table and selected edges.|
|N9.7|PYQ-level|3|Bellman-Ford from A to E on graph of N9.6. Use synchronous passes; show all rows and final path.|
|N9.8|PYQ-level|3|Encode data 1010101 using even Hamming parity, positions numbered left to right. Find r and codeword; detect a single error at position 9 and correct it.|

## D. Extra MCQs (15; one correct option)

| ID | Question | A | B | C | D |
|---|---|---|---|---|---|
|M9.1|V=32; bits/symbol?|4|5|8|32|
|M9.2|H=3 kHz, V=4, maximum noiseless bit rate?|6000 bps|3000 bps|12000 bps|24000 bps|
|M9.3|TCP SEQ=4000, 100 bytes payload, no SYN/FIN; next SEQ?|4099|4100|4001|4200|
|M9.4|TCP HdrLen=8 gives header size? [Beyond notes field unit]|8 B|16 B|20 B|32 B|
|M9.5|Which field limits packet lifetime across IPv4 routers?|TTL|MSS|Window|UDP length|
|M9.6|Which transport guarantees ordered byte stream in normal operation?|UDP|IP|TCP|Ethernet|
|M9.7|1000 B at 40 Mbps; transmission delay?|25 µs|200 µs|400 µs|80 µs|
|M9.8|Propagation speed 100 m/µs, distance 2500 m; delay?|2.5 µs|250 µs|25 µs|2500 µs|
|M9.9|Processing overhead 40 µs, total 200 µs; fraction?|0.2|0.4|0.8|5|
|M9.10|Which protocol is distance-vector-based?|OSPF|RIP|HTTP|ARP|
|M9.11|Dijkstra selects next vertex by|largest degree|smallest raw edge anywhere|smallest tentative total distance|largest tentative distance|
|M9.12|Poison reverse advertises route to its next hop with cost|0|1|equal to link|infinity|
|M9.13|For m=12, minimum Hamming redundant bits?|3|4|5|6|
|M9.14|Even-parity syndrome 1010 (s8,s4,s2,s1) indicates single error at|2|5|8|10|
|M9.15|Which TCP event triggers fast retransmit in L9?|three duplicate ACKs|one SYN|TTL zero|CRC zero|

## E. Extra True/False (8)

| ID | Statement |
|---|---|
|T9.1|A channel's ideal Nyquist maximum baud is twice its bandwidth.|
|T9.2|Circuit switching is always more efficient for bursty traffic.|
|T9.3|An ACK field in A's segment refers to B's sequence stream.|
|T9.4|IPv4 header checksum covers the application payload.|
|T9.5|A higher transmission rate alone reduces propagation delay.|
|T9.6|A distance-vector router needs full topology information before updating its routes.|
|T9.7|Nonnegative edge weights are essential for the usual Dijkstra correctness guarantee.|
|T9.8|For an even-parity Hamming receiver with at most one error, all syndrome bits zero means no error.|

## F. Additional short descriptive and proof practice

**S9.1 (2 marks).** Explain why UDP does not promise TCP-style ordered delivery. UDP delivers independent datagrams between processes using ports; it does not implement the ordered reliable byte-stream abstraction of TCP. TCP uses sequence numbers, acknowledgements and recovery to provide ordered delivery. (1+1.)

**S9.2 (2 marks).** Why does a receiver advertise its buffer capacity? To prevent sender from overrunning finite receive storage. Sender limits unacknowledged data using AdvertisedWindow; as the receiver application reads data, it may advertise more space. (1+1.)

**S9.3 (3 marks).** Explain link-state packet fields and flooding. An LSP identifies the originating router and its neighbors/costs; sequence numbers distinguish updates and age removes stale information. Fresh LSPs are flooded so routers build consistent topology graphs and run Dijkstra locally. (Fields 1; flooding 1; use 1.)

**S9.4 (2 marks).** Why can repeating bits twice miss corruption? Both copies may flip identically; the comparison then agrees although the original bit is wrong. Redundancy alone does not guarantee perfect detection. (Example 1; conclusion 1.)

**F9.1 (3 marks).** Derive the Hamming redundancy inequality. There are m+r possible single erroneous positions and one no-error case. r check bits give 2^r distinct syndrome patterns. Unique identification requires at least m+r+1 patterns, hence `m+r+1≤2^r`. This is the mathematical justification of L3 DLL p.47. `[Beyond notes — counting derivation]` (1 each.)

**F9.2 (3 marks).** Write synchronous Bellman-Ford pseudocode. Set old[s]=0, all others ∞. For k=1 to |V|−1, copy old to new; for each directed edge (u,v) update new[v]=min(new[v],old[u]+c(u,v)); stop when unchanged, otherwise set old=new. Undirected edges are relaxed both ways. `[Beyond notes — explicit centralized formulation of L6 recurrence]` (Initialization 1; passes 1; update/stop 1.)

## G. Extra numerical solutions and all answer keys

### N9.1
log2(8)=3. D=15000/3=5000 baud. Nyquist max D=2×4000=8000 baud, max R=24000 bps. **Feasible, 5000 baud.**

### N9.2
Last byte=9200+750−1=9949. Next SEQ=9200+750=9950. **Final 9949, 9950.**

### N9.3
Header=7×4=28 B. SYN consumes sequence number 3000, first data SEQ=3001. Last data byte=3001+900−1=3900, ACK=3901. **Final 28 B, 3001, 3901.**

### N9.4
Propagation=400/200=2 µs. Transmission=(2000×8)/100=160 µs. Processing=30+70=100 µs. Total=2+160+100=262 µs. Overhead=100/262=0.3816794, **38.16794%**. Final: **2 µs, 160 µs, 262 µs, 38.16794%.**

### N9.5
Distance=8,000,000 m. Propagation=8,000,000/100=80000 µs. Transmission=(5000×8)/(20000 Mbps)=2 µs. Total=80000+2+100=80102 µs=80.102 ms. Fraction=100/80102≈0.0012484083. **Final 80.102 ms, 0.1248408% overhead.**

### N9.6 — Dijkstra
| Step | Selected | A | B | C | D | E |
|---:|---|---:|---:|---:|---:|---:|
|0|—|0|∞|∞|∞|∞|
|1|A|0|2|6|∞|∞|
|2|B|0|2|3|7|∞|
|3|C|0|2|3|5|12|
|4|D|0|2|3|5|8|
|5|E|0|2|3|5|8|
Selected edges: A–B, B–C, C–D, D–E. **Final path A→B→C→D→E; 2+1+2+3=8.**

### N9.7 — Bellman-Ford
| Pass | A | B | C | D | E |
|---:|---:|---:|---:|---:|---:|
|0|0|∞|∞|∞|∞|
|1|0|2|6|∞|∞|
|2|0|2|3|7|15|
|3|0|2|3|5|10|
|4|0|2|3|5|8|
|5 (check)|0|2|3|5|8|
Pass 2 E=6+9=15; pass 3 E=min(3+9,7+3)=10; pass 4 E=5+3=8. The fifth row is an optional stability check after the |V|−1 pass limit. **Final path A→B→C→D→E, cost 8.**

### N9.8 — Hamming
m=7; r=4 since 12≤16 and 11>8. Data positions 3,5,6,7,9,10,11 hold 1,0,1,0,1,0,1.
- p1 checks 3,5,7,9,11: 1+0+0+1+1=3 → p1=1.
- p2 checks 3,6,7,10,11: 1+1+0+0+1=3 → p2=1.
- p4 checks 5,6,7: 0+1+0=1 → p4=1.
- p8 checks 9,10,11: 1+0+1=2 → p8=0.

| Position|1|2|3|4|5|6|7|8|9|10|11|
|---|---|---|---|---|---|---|---|---|---|---|---|
|Codeword|1|1|1|1|0|1|0|0|1|0|1|
|Received|1|1|1|1|0|1|0|0|0|0|1|

Checks s1 and s8 fail, s2 and s4 pass. Syndrome `(1001)₂=9`. Flip bit 9 to 1. **Final r=4, codeword `11110100101`, received `11110100001`, syndrome 9, recover data `1010101`.**

### Original 40-mark answer key (quick scan)
| Question | Final answer / required points | Marks |
|---|---|---:|
|Q1|shared vs reserved; bursty vs predictable continuous traffic|2|
|Q2|T,T,F,F,T*,F,T,F*; see conditional interpretations d/e/h|4|
|Q3|3000 baud; yes; 6000 bps|3|
|Q4|8512; advertised window; TTL; IP header checksum|4|
|Q5|20 B; next SEQ and ACK 1501 (1500 under stated data-only alternative)|3|
|Q6|1 µs; 181 µs; 55.2486%; 0.06246065%|4|
|Q7|LS pseudocode; DV pseudocode; comparison; count-to-infinity example|8|
|Q8|A–C–E–H–I, cost 8 by both methods|6|
|Q9|Inductive proof using first outside vertex and nonnegative weights|3|
|Q10|r=4; 00110010000; syndrome 6; flip bit 6|3|
|**Total**||**40**|

### Extra MCQ key
| ID | Answer | Explanation |
|---|---|---|
|M9.1|B|log2(32)=5.|
|M9.2|C|2×3000×log2(4)=12000 bps.|
|M9.3|B|4000+100=4100.|
|M9.4|D|8×4=32 B.|
|M9.5|A|TTL is decremented by forwarding routers.|
|M9.6|C|TCP provides reliable ordered byte stream.|
|M9.7|B|8000/40=200 µs.|
|M9.8|C|2500/100=25 µs.|
|M9.9|A|40/200=.2.|
|M9.10|B|RIP uses distance vectors and hop count.|
|M9.11|C|Selection is based on tentative total path cost.|
|M9.12|D|Advertise infinite cost to the next-hop neighbor for that destination.|
|M9.13|C|r=4 gives 17>16; r=5 gives 18≤32.|
|M9.14|D|8+2=10.|
|M9.15|A|Three duplicate ACKs trigger retransmission.|

### Extra True/False key
| ID | Answer | Justification |
|---|---|---|
|T9.1|True|Dmax=2H under ideal Nyquist model.|
|T9.2|False|Packet switching generally shares capacity more efficiently for bursty traffic.|
|T9.3|True|ACK points to next expected byte in the opposite-direction stream.|
|T9.4|False|It protects the IPv4 header only.|
|T9.5|False|Propagation is distance/speed; rate affects transmission delay.|
|T9.6|False|DV uses neighbors' vectors and direct link costs.|
|T9.7|True|Negative edges can invalidate the greedy finalization proof.|
|T9.8|True|Under at-most-one-error assumption, zero syndrome means no error.|

## H. Exam strategy (suggested, not official)

| Task | Suggested minutes |
|---|---:|
| Read paper, identify ambiguities | 8 |
| Q1–Q5 | 45 |
| Q6 | 18 |
| Q7 | 30 |
| Q8 | 30 |
| Q9 | 14 |
| Q10 | 15 |
| Recheck calculations, completeness and units | 20 |
| Total | 180 |

Routing Q7–Q9 alone is 17/40. Show algorithm initialization, relaxations and final path; for Hamming show positions and syndrome; for delays use units on every result. Read the actual question before choosing SYN/FIN assumptions. Review Q2(d/e/h) as ambiguous conceptual statements rather than memorizing an unconditional key.

**Source map:** original exam photographs pp.1–3; uploaded L1, L3 DLL, L3 Physical, L4, L5, L6, L7, L8 and L9 as listed in Section A. Formal derivations and facts not explicitly developed in the slides are marked [Beyond notes] or identified as elaborations. Part 10 will be a separate original 40-mark mock exam and formula sheet.
