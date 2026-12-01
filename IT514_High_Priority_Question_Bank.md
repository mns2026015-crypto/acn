# IT514 Networking Concepts — High-Priority Exam Question Bank

**IIIT Allahabad | M.Tech Semester 1 | End-sem revision | Questions + solutions**

## Scope and priority

**Bank size: 153 numbered items** — 15 actual-PYQ groups, 50 MCQs, 36 additional True/False, 31 numericals/dry runs, 21 short-answer/algorithm questions. Multi-part groups are not counted as multiple items.

Only the ten supplied lecture decks and the uploaded 19 December 2025 paper are used. No online question bank or outside reference has been used. New practice items are generated from the slides, not represented as actual PYQs. Page references are PDF page numbers (starting at 1). Similar questions testing the same operation are merged; a multi-part PYQ is counted once per numbered item. Distinct formats are retained only when they test different skills (e.g. routing algorithm, numerical dry run, correctness proof).

- **P1:** actual PYQ or direct high-value extension of a PYQ, formula, algorithm, or major diagram.
- **P2:** other important slide-supported examinable concepts.
- Priority is a study recommendation, not a prediction of the next paper.

| PYQ cluster | Marks in 2025 paper | Slide sources |
|---|---:|---|
| Q7–Q9 routing, algorithms, proof | 17 | L6 pp. 2–29 |
| Q4–Q5 TCP/IP headers | 7 | L5 pp. 7–12; L7 pp. 3–18; L8 pp. 10–18 |
| Q6 delay and overhead | 4 | L3-DLL pp. 3–10 |
| Q3 Nyquist/baud | 3 | L3-Physical pp. 9, 28–32 |
| Q10 Hamming | 3 | L3-DLL pp. 46–55 |
| Q2 mixed True/False | 4 | Partial overlap; see scope note below |
| Q1 switching | 2 | L1 p. 7; L5 p. 4 |

**Source key:** L1 = Lecture 1 CN (42 pp.); L2 = Introduction & Layering (38); L3-DLL = Data Link Layer Part 1 (55); L3-Physical = Physical Layer (69); L4 = Data Link Layer Part 2 (42); L5 = Network Layer Part 1 (32); L6 = Network Layer Part 2 (45); L7 = Transport Layer (26); L8 = TCP Sliding Windows (18); L9 = Resource Allocation and Congestion Control (47). Total 414 pages across the ten decks.

**PYQ scope exclusions:** Q2(e) detailed iterative/recursive DNS socket comparison, Q2(g) HTTP cookies, and Q2(h) the theoretical socket-count assertion are not developed in the supplied slides. Do not treat them as slide-derived questions. Q2(d) is answered using the diagram's usual UDP mapping, not a universal rule about DNS. Some slide wording contains typos or simplified models; relevant ones are flagged at the point of use rather than copied as technical facts.

---

# Part A — Actual PYQs (with solutions)

## A01 [P1 | PYQ Q1 | 2 marks] Packet switching vs circuit switching
**Question:** Compare packet switching and circuit switching and indicate where each is advantageous. (L1 p. 7; L5 p. 4)

**Solution:** Packet switching divides data into packets; links are shared, switches use store-and-forward, and queuing delay may vary. Advantageous for bursty data and efficient sharing. Circuit switching establishes a dedicated logical circuit with reserved resources before communication; predictable allocation suits sustained traffic, but idle capacity can be wasted. The L1 analogies are postal service vs telephone service.

## A02 [P1 | PYQ Q2(a,b,c,d,f) | True/False]
**Question:** Mark the following statements True/False with a reason.

| Statement | Answer and reason |
|---|---|
| The goal of TCP slow start is to avoid queue overflow in routers. | **False under the slide's stated objective**: L9 p. 23 defines slow start as determining available capacity; limiting the initial burst also helps avoid overload. Wording is ambiguous; no official IIITA key supplied. |
| Ethernet has stronger detection of bit corruption than UDP. | **True** in the slide comparison: Ethernet CRC/FCS versus UDP checksum; CRC has stronger burst-error detection. (L3-DLL pp. 31–45; L4 pp. 31–36; L7 p. 4) |
| UDP guarantees in-order packet delivery. | **False**. Ordered reliable byte delivery is TCP's service. (L7 pp. 3–5) |
| DNS queries utilize TCP for their socket connections. | **False as a blanket statement**; L7 p. 2 maps DNS to UDP. Slides do not detail TCP exceptions. |
| Transmitting every bit twice gives perfect bit error detection. | **False**. If both copies of a bit flip identically, comparison fails to detect the error (reasoned counterexample based on L3-DLL error-control concepts). |

## A03 [P1 | PYQ Q3 | 3 marks] Baud rate and Nyquist feasibility
**Question:** (a) 12,000 bps, 16 levels, channel bandwidth 5 kHz: baud rate and feasibility? (b) 8 levels at 2000 baud: bit rate? (L3-Physical pp. 28–29)

**Solution:** R = D log₂V; Dmax = 2H; C = 2H log₂V.

(a) D = 12000/4 = **3000 baud**. Maximum 10000 baud, or 40000 bps with 16 levels; 12000 ≤ 40000, so **yes under noiseless Nyquist assumptions**.
(b) R = 2000 × 3 = **6000 bps**.

## A04 [P1 | PYQ Q4(a) | 2 marks] TCP segment numbers and flow control
**Question:** SEQ=8000, ACK=16000, Window=4096, payload=512 bytes. Next sequence number? Purpose of window? (L7 pp. 8, 17; L8 pp. 11–15)

**Solution:** Next SEQ = 8000+512 = **8512**, assuming ordinary data with no SYN/FIN. ACK=16000 is for the reverse stream. Window=4096 advertises receiver capacity in bytes; limits unacknowledged data and prevents receiver-buffer overflow.

## A05 [P1 | PYQ Q4(b) | 2 marks] TTL and header checksum
**Question:** Explain the purpose of TTL and IPv4 header checksum. (L5 p. 12)

**Solution:** TTL is decremented at each router; a packet reaching zero is discarded, preventing indefinite routing loops. Header checksum detects errors in the IPv4 header; it is recomputed when a mutable field such as TTL changes. It does not protect payload data.

## A06 [P1 | PYQ Q5 | 3 marks] TCP header, SYN and ACK arithmetic
**Question:** ISN A=1000, ISN B=2000, given ACK=1500, HdrLen=5, window=2048, flags SYN+ACK, payload=500. Find header bytes, next A SEQ, and ACK sent by B. (L7 pp. 8–10, 17)

**Solution:** Header = 5 × 4 = **20 bytes**. If the given segment starts at SEQ 1000 and contains SYN plus 500 bytes, SYN consumes one sequence number: next SEQ = **1501**, B ACK = **1501**. If a separate ordinary data segment starts at 1000 with no SYN/FIN, both values would be 1500; if it starts just after handshake at 1001, both are 1501. The given ACK=1500 is for the opposite direction and does not determine A's next SEQ. The paper is ambiguous and the given ACK does not fit a normal handshake with B's ISN=2000; explicitly state your assumption.

## A07 [P1 | PYQ Q6 | 4 marks] Processing, transmission and propagation delay
**Question:** Each endpoint incurs 50 μs processing; propagation speed 10 cm/ns. (a) 100 m, 100 Mbps Ethernet propagation? (b) total for 1000 bytes? (c) fraction spent processing? (d) 16000 km, 100 Gbps, 10000 bytes: processing fraction? (L3-DLL pp. 3–10)

**Solution:** Use payload sizes as given, no additional header/queue delay and one-way delivery. Speed = 10⁸ m/s.

- (a) 100/10⁸ = **1 μs**.
- (b) transmission = 8000/10⁸ = 80 μs; total = 50+80+1+50 = **181 μs**.
- (c) 100/181 = **55.25%**.
- (d) propagation = 16,000,000/10⁸ = 0.16 s = 160000 μs; transmission = 80000/10¹¹ = 0.8 μs; total = 160100.8 μs; fraction = 100/160100.8 = **0.06246%**.

## A08 [P1 | PYQ Q7(a) | 2 marks] Link-state routing pseudocode
**Question:** Give pseudocode for link-state routing. (L6 pp. 20–29)

**Solution:** Discover neighbors, measure link costs, create and flood LSPs, build the topology and run shortest path computation.

```text
At each router x:
  discover neighbors and measure costs
  create LSP(x, neighbors, costs, sequence_number)
  flood new LSP to all routers
  store latest LSP from each router
  build topology graph G
  dist[x] = 0; dist[all other nodes] = infinity
  reached = empty
  while unreached finite-distance nodes exist:
      u = unreached node with minimum dist[u]
      add u to reached
      for each unreached neighbor v of u:
          if dist[u] + cost(u,v) < dist[v]:
              dist[v] = dist[u] + cost(u,v)
              parent[v] = u
  derive next hops from parent paths
```

## A09 [P1 | PYQ Q7(b) | 2 marks] Distance-vector routing pseudocode
**Question:** Give pseudocode for distance-vector routing. (L6 pp. 6–11)

```text
At router x:
  D[x] = 0
  D[neighbor] = direct link cost
  D[other destinations] = infinity
  send D to all neighbors
  on periodic update, new neighbor vector or link change:
      retain latest vector from each neighbor v
      for each destination y != x:
          Dnew[y] = min over neighbors v of (c(x,v) + Dv[y])
          nextHop[y] = neighbor attaining minimum
      Dnew[x] = 0
      if vector changed:
          D = Dnew
          send D to neighbors
```

**Key equation:** Dₓ(y) = minᵥ[c(x,v)+Dᵥ(y)]. Periodic advertisements also occur as described in the slide.

## A10 [P1 | PYQ Q7(c) | 2 marks] Distance vector vs link state
**Solution:**

| Parameter | DV | LS |
|---|---|---|
| Information | Neighbor distance vectors | Entire topology via flooded LSPs |
| Computation | Bellman–Ford | Dijkstra |
| Updates | Neighbor exchange; triggered/periodic | Flood link-state information |
| Advantage | Simple, local information | Faster topology awareness; avoids DV count-to-infinity mechanism |
| Disadvantage | Slow convergence, routing loops | Flooding, topology storage and computation overhead |
| Protocol | RIP | OSPF |

Source: L6 pp. 4–11, 15–29.

## A11 [P1 | PYQ Q7(d) | 2 marks] Count-to-infinity
**Question:** Explain with graph X–Y=4, Y–Z=1, X–Z=50. What happens if cost X–Y changes? (L6 pp. 15–18; graph from PYQ.)

**Solution:** Choose an illustrative increase from 4 to 60 (new cost unspecified in paper). Initially Y→X=4 and Z→X=5 via Y. After change, Y may use stale Z advertisement 5, selecting cost 1+5=6 via Z. Z then believes 7 via Y, Y believes 8, etc. Packets loop between Y and Z while metrics rise until the alternative X–Z route is selected (Z=50, Y=51), or protocol infinity is reached. This is **bad news travels slowly**. Mitigate using split horizon, poison reverse and hold-downs. Poison reverse prevents two-node loops but not every longer loop.

## A12 [P1 | PYQ Q8(a) | 3 marks] Dijkstra full dry run
**Question:** Find A→I in the undirected graph shown in the PYQ. Edge list: AC1, AB5, BC2, BD1, CD1, CE3, DE8, EG2, GH5, EH2, EF2, FH4, HI2. (L6 pp. 20–24)

**Solution:** Use alphabetical tie-breaking. Distances below are after relaxing the selected node; ∞ means unknown.

| Selected | A | B | C | D | E | F | G | H | I |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 5 | 1 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| C | 0 | 3 | 1 | 2 | 4 | ∞ | ∞ | ∞ | ∞ |
| D | 0 | 3 | 1 | 2 | 4 | ∞ | ∞ | ∞ | ∞ |
| B | 0 | 3 | 1 | 2 | 4 | ∞ | ∞ | ∞ | ∞ |
| E | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | ∞ |
| F | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | ∞ |
| G | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | ∞ |
| H | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | 8 |
| I | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | 8 |

Selected shortest-path tree edges (strict improvement): AC, CD, CB, CE, EF, EG, EH, HI. A→B also has equal-cost route A→C→D→B. **Shortest A→C→E→H→I, cost 8.** Other valid tie orders are acceptable.

## A13 [P1 | PYQ Q8(b) | 3 marks] Bellman–Ford full dry run
**Question:** Solve the same PYQ graph using Bellman–Ford. (L6 pp. 5–11)

**Solution:** Synchronous relaxation: each pass uses previous-pass distances, undirected edges relaxed both ways.

| Pass | A | B | C | D | E | F | G | H | I |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | 0 | 5 | 1 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 2 | 0 | 3 | 1 | 2 | 4 | ∞ | ∞ | ∞ | ∞ |
| 3 | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | ∞ |
| 4 | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | 8 |
| 5 | 0 | 3 | 1 | 2 | 4 | 6 | 6 | 6 | 8 |

No change in pass 5; stop. Maximum V−1=8 passes if needed. **Path A→C→E→H→I, cost 8.** In-place relaxation can produce different intermediate rows.

## A14 [P1 | PYQ Q9 | 3 marks] Dijkstra correctness proof
**Question:** Prove that when vertex u enters the reached set, dist[u] equals shortest path distance d(s,u). (PYQ; derived from algorithm in L6 p. 21.)

**Solution:** Assume nonnegative edge weights. Initially source s has dist[s]=0=d(s,s). Inductively assume all reached vertices have correct distances. Let u be the minimum tentative-distance unreached vertex. Suppose a shorter path to u exists. On that path let y be the first unreached vertex and x its reached predecessor. When x was processed, relaxation ensured dist[y] ≤ d(s,x)+w(x,y)=d(s,y). Since weights are nonnegative, d(s,y)≤d(s,u). Selection of u gives dist[u]≤dist[y]≤d(s,u). Every finite tentative distance is the length of an actual path, so dist[u]≥d(s,u). Therefore dist[u]=d(s,u), proving the invariant by induction.

## A15 [P1 | PYQ Q10 | 3 marks] Hamming code with error correction
**Question:** Data 1001000, even parity. Find redundant bits, final code and correct an error at position 6. (L3-DLL pp. 47–55)

**Solution:** Number from left to right as in the slides. m=7; r=3 fails (11>8), r=4 works (12≤16). Parity positions 1,2,4,8. Data positions 3,5,6,7,9,10,11.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Bit | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |

p1=0 (1,3,5,7,9,11); p2=0 (2,3,6,7,10,11); p4=1 (4,5,6,7); p8=0 (8,9,10,11). **Code 00110010000.** Received with error at position 6: 00110110000. Failed checks p2,p4; syndrome (s8 s4 s2 s1)=0110₂=6. Flip bit 6, extract original 1001000. Slide p.55 appears to reverse the wording for syndrome bits: use 1 for a failed parity check, 0 for a satisfied check.

---

# Part B — Unique MCQs (single correct option)

Each row is one question, with options A–D and a solution. Questions are newly generated from the specified slides. Basic facts that were already the main target of an actual PYQ are not repeated verbatim.

| ID / source | Question and options | Answer / explanation |
|---|---|---|
| M01 P2 L1 pp. 2–3 | A link used by only two peers is: A multipoint; B point-to-point; C broadcast bus; D protocol stack | **B** — only two peers use the link. |
| M02 P2 L1 pp. 8–9; L2 pp. 1–3 | Primary motivation for protocol layering? A remove all loss; B divide communication problems; C eliminate headers; D require same hardware | **B** — each layer handles a subproblem. |
| M03 P2 L1 pp. 16–31 | Which OSI layer translates data representation and can perform compression? A session; B network; C presentation; D physical | **C** — presentation handles syntax/representation. |
| M04 P2 L2 pp. 18–20 | Dialog synchronization belongs to which layer? A session; B MAC; C physical; D routing | **A** — session manages dialogs. |
| M05 P2 L2 pp. 24–27 | Node-to-node framing belongs to: A application; B DLL; C transport; D presentation | **B** — frames are link-layer units. |
| M06 P2 L3-Physical pp. 5,18 | Which device regenerates digital signals? A amplifier only; B repeater; C router LSP; D socket | **B** — repeaters regenerate digital signals. |
| M07 P2 L3-Physical p. 6 | Fixed distinct frequency bands for users mean: A TDM; B FDM; C CRC; D ARQ | **B** — FDM divides frequency bandwidth. |
| M08 P2 L3-Physical pp. 19–22 | Wavelength equals: A f/v; B v/f; C vf; D 1/v | **B** — propagation velocity divided by frequency. |
| M09 P2 L3-Physical p. 25 | Different frequency components arriving at different times cause: A attenuation only; B delay distortion; C stuffing; D congestion window | **B** — delay distortion. |
| M10 P1 L3-Physical pp. 38–40 | In slide NRZI, bit 1 is represented by: A fixed high; B start-of-bit transition; C always zero; D mid-bit transition only | **B** — NRZI transition on 1. |
| M11 P2 L3-Physical pp. 41–43 | Bipolar AMI long run of zeros causes: A guaranteed clock recovery; B synchronization difficulty; C increased parity bits; D framing count | **B** — no transitions during zeros. |
| M12 P2 L3-Physical pp. 48–51 | Which replaces runs of eight zeros with a violation pattern? A HDB3; B NRZ-L; C B8ZS; D ASK | **C** — B8ZS. |
| M13 P2 L3-Physical pp. 54–64 | QAM combines: A ASK and PSK; B CRC and ARQ; C TDM and FDM; D NRZ and Manchester | **A** — amplitude and phase changes. |
| M14 P1 L3-DLL pp. 11–15 | Corruption of a frame byte count is especially problematic for: A BISYNC sentinel; B DDCMP; C Hamming; D Manchester | **B** — byte count determines boundary. |
| M15 P1 L3-DLL pp. 18–20 | Byte stuffing inserts what before accidental DLE in payload? A CRC; B extra DLE; C five ones; D parity bit | **B** — receiver removes extra DLE. |
| M16 P2 L3-DLL pp. 23–27,46 | Which technique allows correction without retransmission? A FEC; B ARQ only; C TTL; D FDM | **A** — forward error correction. |
| M17 P1 L3-DLL p. 28 | One-dimensional parity always detects: A any even number of flips; B odd number of flips; C all bursts; D every duplicate | **B** — parity toggles for odd flips. |
| M18 P1 L3-DLL pp. 43–45 | To detect every odd number of bit errors, CRC generator should contain factor: A x; B x+1; C x² only; D 1 only | **B** — odd-weight error polynomial is not divisible by x+1. |
| M19 P1 L4 pp. 4–7 | ACK carried in reverse-direction data frame is called: A flooding; B piggybacking; C fragmentation; D modulation | **B** — ACK shares data frame. |
| M20 P1 L4 p. 7 | Alternating-bit protocol primarily helps distinguish: A route costs; B duplicate frames; C header length; D congestion threshold | **B** — 1-bit sequence alternates 0/1. |
| M21 P1 L4 p. 19 | Explicit request to resend missing/corrupt frame: A CAK; B NAK; C TTL; D SYN | **B** — negative acknowledgement. |
| M22 P1 L4 pp. 28–33 | Upon collision in classic shared Ethernet, adaptor first: A sends FIN; B sends jam signal; C sends IP ACK; D increases TTL | **B** — 32-bit jamming sequence in lecture. |
| M23 P2 L4 pp. 35–36 | Ethernet II differs from 802.3 frame format in use of: A source address; B type vs length field; C FCS absence; D TCP port | **B** — EtherType versus length. |
| M24 P2 L4 pp. 40–41 | In the token ring model, who removes a completed circulating frame? A any receiver; B original sender; C every router; D DNS server | **B** — sender removes after round trip and frees token. |
| M25 P1 L5 p. 4 | Directing an input packet to a chosen output interface is: A forwarding; B discovering topology; C encoding; D bit stuffing | **A** — forwarding uses routing information. |
| M26 P1 L5 pp. 8–9 | Which field associates fragments of the same original IPv4 datagram? A TTL; B identifier; C source port; D window | **B** — common identification. |
| M27 P1 L5 p. 12 | IPv4 Protocol field value 17 identifies: A TCP; B UDP; C RIP directly; D Ethernet | **B** — TCP is 6, UDP is 17. |
| M28 P2 L5 pp. 14–21 | 224.1.2.3 belongs to legacy class: A A; B B; C C; D D | **D** — multicast class. |
| M29 P2 L5 p. 21 | Loopback address example: A 127.0.0.1; B 255.255.255.255; C 224.0.0.1; D 192.0.2.1 | **A** — loopback range 127.x.x.x. |
| M30 P1 L6 pp. 3–4 | Autonomous system is defined by: A single administrative control; B identical MAC address; C one TCP port; D one collision | **A** — administrative domain. |
| M31 P1 L6 p. 19 | RIP's metric is: A bandwidth only; B hop count; C CRC length; D TCP window | **B** — hop count; 16 represents unreachable. |
| M32 P1 L6 pp. 30–32 | OSPF Type 1 LSA contains: A external networks only; B local router links and costs; C TCP segments; D receiver buffer size | **B** — router LSA. |
| M33 P1 L6 pp. 30–32 | Type 5 external LSA originates from: A AS boundary router; B end host; C Ethernet repeater; D DNS resolver | **A** — ASBR advertises external routes. |
| M34 P1 L6 p. 35 | Which OSPF table contains the selected best route for each destination? A neighbor; B routing; C TCP send; D MAC buffer | **B** — routing table. |
| M35 P1 L6 p. 39 | BGP is primarily: A intra-area LS; B interdomain path vector; C bit stuffing; D stop-and-wait | **B** — loop-free inter-AS reachability. |
| M36 P1 L6 pp. 42–44 | Ping echo request ICMP type/code: A 0/0; B 8/0; C 11/0; D 3/3 | **B** — reply is 0/0. |
| M37 P1 L6 p. 42 | ICMP destination port unreachable is: A 3/3; B 3/0; C 8/0; D 12/0 | **A** — type 3 code 3. |
| M38 P1 L7 pp. 3–4 | UDP delivery queue at endpoint selected using: A TTL; B destination port; C sequence number; D subnet mask | **B** — port demultiplexing. |
| M39 P1 L7 p. 4 | UDP checksum pseudoheader includes: A IP addresses; B Ethernet preamble; C LAR; D router LSP | **A** — source/destination IP and protocol/length. |
| M40 P1 L7 p. 8 | Which TCP flag terminates a direction of byte transfer orderly? A SYN; B FIN; C URG; D PSH | **B** — FIN. |
| M41 P1 L7 p. 18 | MSS refers to: A largest TCP payload chunk; B IP address length; C TCP header plus payload; D advertised window always | **A** — MSS excludes TCP header. |
| M42 P1 L7 p. 19 | Receiver-side silly window syndrome stems from: A tiny advertised increases; B large CRC; C RIP loops; D TTL | **A** — too many small segments. |
| M43 P1 L7 p. 20 | Nagle's algorithm allows at most how many outstanding small unacknowledged segments? A 0; B 1; C 16; D unlimited | **B** — one outstanding small segment. |
| M44 P1 L7 p. 26 | Karn's estimator avoids RTT sample for: A new non-retransmitted segment; B retransmitted segment; C every SYN; D all ACKs | **B** — retransmission ambiguity. |
| M45 P1 L8 pp. 12–14 | Which action frees receive-buffer space? A application reads received bytes; B sender increases cwnd; C router sends LSP; D sender writes data | **A** — LastByteRead advances. |
| M46 P1 L9 pp. 2–5 | Fair queuing separates traffic by: A TTL; B flows; C SYN flags; D Hamming syndrome | **B** — per-flow queues. |
| M47 P1 L9 p. 7 | At the congestion knee: A delay grows quickly with little throughput gain; B all delay becomes zero; C all traffic stops; D cwnd always 1 | **A** — diminishing throughput gain. |
| M48 P1 L9 pp. 24–27 | In congestion avoidance, per ACK increment in segment units is: A 1/cwnd; B cwnd; C 2×cwnd; D zero | **A** — about 1 segment per RTT. |
| M49 P1 L9 pp. 35–36 | Fast retransmit normally triggers on: A one SYN; B three duplicate ACKs; C every ACK; D 16 hops | **B** — loss inferred before RTO. |
| M50 P1 L9 pp. 43–46 | RED uses what to make early-drop decisions? A average queue length; B Hamming syndrome; C advertised MSS only; D IP class | **A** — thresholds on smoothed queue length. |

---

# Part C — Unique True/False (with corrections)

These are additional traps; the actual PYQ true/false items are in A02 and not counted again.

| ID / source | Statement | Answer and correction |
|---|---|---|
| T01 P2 L1 p. 7 | A packet-switched network cannot offer connection-oriented service. | **False** — either service may be offered. |
| T02 P2 L1 pp. 8–9 | Layering alone eliminates all packet loss and delay. | **False** — separates handling of subproblems. |
| T03 P2 L2 pp. 21–22 | Best-effort IP may deliver duplicate/out-of-order packets. | **True** — reliability is not guaranteed. |
| T04 P2 L3-DLL p. 3 | Measured throughput can never be assumed equal to nominal bandwidth in all circumstances. | **True** — throughput may be smaller. |
| T05 P1 L3-DLL pp. 4–6 | Doubling bandwidth halves propagation delay. | **False** — propagation depends on distance and speed. |
| T06 P2 L3-Physical pp. 8–9 | Channel bandwidth in Hz and data rate in bps are the same quantity. | **False** — frequency range versus information rate. |
| T07 P1 L3-Physical pp. 30–32 | Increasing signal levels without bound can exceed Shannon capacity on a fixed noisy channel. | **False** — capacity bounded by H and SNR. |
| T08 P2 L3-Physical pp. 44–46 | Manchester encoding provides a mid-bit transition for clocking. | **True** — clock recovery is built in. |
| T09 P2 L3-Physical p. 52 | 4B/5B encodes four input bits into five transmitted bits. | **True** — 80% coding efficiency. |
| T10 P1 L3-DLL pp. 31–36 | A valid one's-complement checksum guarantees no corruption occurred. | **False** — zero complemented result means no detected error, not proof of integrity. |
| T11 P1 L3-DLL pp. 39–43 | CRC division uses XOR without arithmetic carries. | **True** — modulo-2 division. |
| T12 P1 L3-DLL pp. 47–55 | Basic Hamming code in the slides is designed to correct one bit error. | **True** — do not claim reliable correction of arbitrary multiple errors. |
| T13 P1 L4 pp. 4–8 | An ACK lost in stop-and-wait may lead to data retransmission even though data reached receiver. | **True** — timeout cannot distinguish lost ACK from lost data. |
| T14 P1 L4 pp. 10–12 | With equal sender/receiver windows and 3 sequence bits, SWS=8 satisfies the slide sequence-space condition. | **False** — 8 ≥ 16 is false; SWS≤4. |
| T15 P1 L8 pp. 3–5 | A cumulative ACK can open more than one sender window slot. | **True** — LAR may advance multiple positions. |
| T16 P1 L8 pp. 6–9 | An out-of-order frame inside the receiver window always advances LFR. | **False** — missing predecessors prevent advance. |
| T17 P2 L4 pp. 28–32 | Carrier sensing alone prevents every collision on shared Ethernet. | **False** — propagation delay allows concurrent starts. |
| T18 P1 L5 pp. 8–11 | DF=1 permits a router to fragment a datagram. | **False** — DF means do not fragment. |
| T19 P1 L5 pp. 9–11 | MF=0 can indicate the last fragment. | **True** — also used for an unfragmented datagram. |
| T20 P1 L5 pp. 23–26 | Two addresses in the same classful network must be in the same subnet. | **False** — compare masked addresses. |
| T21 P1 L6 pp. 36–38 | CIDR permits a prefix length other than /8, /16 or /24. | **True** — arbitrary prefix length and aggregation. |
| T22 P1 L6 pp. 17–18 | Poison reverse guarantees elimination of all DV routing loops. | **False** — only two-node loops are guaranteed prevented by that mechanism. |
| T23 P1 L6 pp. 25–29 | Link-state packets are disseminated beyond directly connected neighbors. | **True** — flooding builds shared topology. |
| T24 P1 L6 pp. 30–35 | OSPF's metric is the same 15-hop usable limit as RIP. | **False** — OSPF uses cost and has no hop-count limit in slides. |
| T25 P1 L6 p. 39 | BGP must always choose the numerically shortest inter-AS path. | **False** — reachability and policy/loop-free path matter. |
| T26 P1 L7 pp. 5,17 | TCP sequence numbers count segments rather than bytes. | **False** — byte-stream sequence space. |
| T27 P1 L7 pp. 10,14 | TCP opens both directions and can close each direction independently. | **True** — full duplex, symmetric close. |
| T28 P1 L7 p. 21 | Setting an extremely short retransmission timeout can waste bandwidth. | **True** — spurious retransmissions. |
| T29 P1 L8 pp. 13–16 | When LastByteWritten−LastByteAcked equals MaxSendBuffer, the application must wait for space. | **True** — sender buffer full. |
| T30 P1 L8 pp. 17–18 | CongestionWindow is advertised by the receiving application in the TCP header. | **False** — sender maintains cwnd; advertised window comes from receiver. |
| T31 P1 L9 pp. 4–5 | A newly arriving packet with lower fair-queue finish timestamp preempts a packet already transmitting. | **False** — lecture's scheduler is nonpreemptive. |
| T32 P1 L9 pp. 7–9 | Congestion collapse means adding load reduces useful throughput. | **True** — beyond cliff. |
| T33 P1 L9 pp. 17–20 | TCP congestion control can use implicit feedback without explicit router messages. | **True** — e.g. loss/ACK behavior. |
| T34 P1 L9 pp. 23–27 | In the classical lecture model slow start increases cwnd by one MSS per new ACK, giving roughly doubling per RTT. | **True** — not doubling per ACK; p.23 wording conflicts with p.27 pseudocode. |
| T35 P1 L9 pp. 36–38 | Duplicate ACKs prove loss with absolute certainty. | **False** — reordering can also generate them. |
| T36 P1 L9 pp. 41–46 | RED must wait until the queue is completely full before dropping. | **False** — probabilistic early drops are its defining behavior. |

---

# Part D — New numericals and dry runs (distinct skill patterns)

## N01 [P1 | L3-Physical pp. 30–32] Shannon capacity with dB conversion
**Question:** H=3000 Hz, SNR=30 dB. Find maximum noisy-channel data rate.
**Solution:** SNR=10^(30/10)=1000. C=3000 log₂(1001)=**29.90 kbps**. Do not substitute 30 directly into Shannon's formula.

## N02 [P2 | L3-Physical pp. 19–23] Frequency, period and wavelength
**Question:** A wave of 2.5 GHz propagates at 3×10⁸ m/s. Find T and wavelength.
**Solution:** T=1/f=0.4 ns; λ=v/f=0.12 m=**12 cm**.

## N03 [P1 | L3-Physical pp. 38–45] Encoding dry run
**Question:** Encode 10110 using NRZ-L, NRZI, Manchester, differential Manchester. Initial level L for differential encodings; use the lecture's convention.
**Solution:** NRZ-L: L H L L H. NRZI: H H L H H (toggle on 1). Manchester: LH | HL | LH | LH | HL (1=L→H, 0=H→L). Differential Manchester: LH | LH | HL | LH | LH (0=start transition, 1=no start transition; always middle transition). Draw each pair as the two half-bit levels.

## N04 [P2 | L3-Physical p. 52] Block encoding overhead
**Question:** 800 data bits use 4B/5B. Calculate encoded size, extra bits, efficiency.
**Solution:** 200 blocks ×5=1000 bits; 200 extra; efficiency=800/1000=80%; overhead relative to original=25%.

## N05 [P1 | L3-DLL pp. 7–10] Multi-hop store-and-forward and queuing
**Question:** A 1000-byte packet crosses three 50 Mbps WAN links, each 2 km, then a 10 Mbps LAN of 250 m. Speed 200 m/μs. At the LAN output two full packets are ahead of it; no processing delay. Find total delay.
**Solution:** WAN each: 160+10=170 μs; three=510 μs. LAN transmission=800 μs, propagation=1.25 μs, queue=1600 μs. Total=**2911.25 μs**. This is a fully specified practice adaptation of the slide example.

## N06 [P1 | L3-DLL p. 21] Bit stuffing
**Question:** Stuff payload 01111110111110, then show receiver reconstruction.
**Solution:** Insert 0 after every five consecutive 1s: `0 11111 0 1 0 11111 0 0` = `0111110101111100`. Add flag 01111110 at both ends; receiver removes inserted zeros after five 1s to recover original. Flags themselves are not stuffed.

## N07 [P1 | L3-DLL pp. 29–30] Two-dimensional even parity
**Question:** Data rows 101, 011, 110. Add even row and column parity, and identify a flip at row 2 column 3.
**Solution:** Row parity all 0; column parity all 0 (each column has two ones); corner 0. Transmit rows 1010, 0110, 1100, 0000. Flipping row2,col3 produces 0100; only row 2 and column 3 fail; their intersection locates error. Multiple flips may be ambiguous.

## N08 [P1 | L3-DLL pp. 31–36] One's-complement checksum with carry
**Question:** Four 8-bit words: 0xD2, 0x75, 0xA8, 0x13. Find checksum and verify.
**Solution:** Raw sum = 0x202; fold carry: 0x02+0x02=0x04. Complement = **0xFB**. At receiver total folded sum 0x04+0xFB=0xFF, complement 0x00, accept (no detected error). If last word changes to 0x12, complemented result becomes 0x01, error detected.

## N09 [P1 | L3-DLL pp. 37–43] CRC generation and receiver detection
**Question:** M=1100, generator=1011. Generate transmitted frame and test corruption 1100011. (Exact slide sender example; receiver corruption is specified for practice.)
**Solution:** r=3; padded 1100000. XOR division yields remainder 010; transmitted **1100010**. Valid code divides with remainder 000. Received 1100011 differs by last bit, remainder 001; reject.

## N10 [P1 | L4 pp. 8–12] Window dimensioning and sequence space
**Question:** Link 2 Mbps, RTT=40 ms, frame size=1000 bytes. Find SWS to fill pipe, sequence bits using equal-window slide model, largest sequence number.
**Solution:** BDP=2×10⁶×0.04=80000 bits. SWS=80000/8000=10 frames. 2^k≥2SWS=20 ⇒ k=5; sequence numbers 0–31; largest=31. For nonintegral BDP/frame ratio, ceiling is appropriate when asking for enough whole frames to fill the pipe. L4 p.8 truncates its example to 8 complete frames and contains a KB/Kb typo.

## N11 [P1 | L4 pp. 29–31] Minimum Ethernet frame length
**Question:** Shared Ethernet rate 10 Mbps, worst-case RTT 51.2 μs; header 14 bytes and CRC 4 bytes. Find minimum frame and payload.
**Solution:** Lmin=R×RTT=512 bits=64 bytes; payload=64−14−4=**46 bytes**. Sender must still be transmitting when a worst-case collision returns. Exclude preamble/SFD in this frame-length calculation.

## N12 [P1 | L4 p. 33] Binary exponential backoff
**Question:** After third collision, find possible random slot numbers and maximum waiting time if slot=51.2 μs.
**Solution:** K=3, L=2³=8, choose integer 0–7; maximum 7×51.2=**358.4 μs**. This uses the early-collision model in slides, without adding rules not covered there.

## N13 [P1 | L5 pp. 7–11] IPv4 fragmentation
**Question:** Total datagram length 4000 bytes, IHL=5, outgoing MTU=1500, DF=0. Find fragment payload, total length, offset and MF. Assume no options.
**Solution:** Header=20 bytes (IHL counts 32-bit words, not 32-byte words as a slide typo suggests). Original data=3980. Nonfinal maximum payload=floor((1500−20)/8)×8=1480.

| Fragment | Data | Total | Offset (8-byte units) | MF |
|---|---:|---:|---:|---:|
| 1 | 1480 | 1500 | 0 | 1 |
| 2 | 1480 | 1500 | 185 | 1 |
| 3 | 1020 | 1040 | 370 | 0 |

Same identifier on all fragments. The 8-byte offset unit is the interpretation of the header/fragmentation format used for the calculation.

## N14 [P1 | L5 pp. 23–26] Same subnet test
**Question:** A=165.230.82.52, B=165.230.24.93, mask=255.255.255.0. Same classful network? Same subnet? (Slide example.)
**Solution:** Both class B network 165.230.0.0. A AND mask=165.230.82.0; B AND mask=165.230.24.0. **Same classful network, different subnets.**

## N15 [P1 | L6 pp. 36–38] CIDR block calculation
**Question:** For 200.8.4.128/26, find mask, address count, range and usable host range.
**Solution:** 6 host bits →64 addresses. Mask 255.255.255.192. Range 200.8.4.128–200.8.4.191. Network .128; broadcast .191; conventional usable range .129–.190, 62 hosts. Slide gives CIDR block; host reservation is applied here as conventional subnet interpretation.

## N16 [P1 | L6 pp. 36–38] Route aggregation
**Question:** Summarize 200.71.0.0/24 through 200.71.255.0/24 in one route.
**Solution:** Common first 16 bits → **200.71.0.0/16**. 256 routing entries become one; 65536 addresses covered.

## N17 [P1 | L6 pp. 6–11] Distributed DV next-hop calculation
**Question:** X has neighbors B (cost 2), C (cost 4). B advertises destination D=8, E=3; C advertises D=1, E=7. Find X's estimates and next hops. Later C's D estimate increases to 12; update D.
**Solution:** D=min(2+8,4+1)=5 via C; E=min(2+3,4+7)=5 via B. After change D=min(10,16)=**10 via B**. This is local neighbor-vector computation, not centralized Bellman–Ford pass table.

## N18 [P1 | L6 p. 45] Traceroute TTL and ICMP
**Question:** A path has routers R1,R2,R3 then destination D. For initial TTL 1,2,3,4, identify replies, assuming UDP-based traceroute to an unused port.
**Solution:** TTL1→R1 ICMP 11/0; TTL2→R2 11/0; TTL3→R3 11/0; TTL4→destination typically ICMP 3/3. Sequence reveals route. Different traceroute variants may use other probe/reply types; this is slide model.

## N19 [P1 | L7 pp. 3–4] UDP header and checksum padding
**Question:** UDP carries 101 application bytes. Find UDP length and amount of checksum-only padding.
**Solution:** Header=4 fields ×2=8 bytes; UDP length=109 bytes. Pad 1 zero byte for 16-bit checksum computation (not transmitted as extra UDP payload). Pseudoheader is included in checksum computation, not transmitted as part of UDP header.

## N20 [P1 | L7 p. 10] Three-way handshake
**Question:** Client ISN=3500, server ISN=8000. Fill SEQ and ACK for each handshake step, no data.
**Solution:** Client→server SYN SEQ=3500 (ACK field not meaningful); server→client SYN+ACK SEQ=8000 ACK=3501; client→server ACK SEQ=3501 ACK=8001. SYN consumes one sequence number; pure ACK consumes none.

## N21 [P1 | L7 pp. 14–16] TCP termination sequence arithmetic
**Question:** A next SEQ=9000, B next SEQ=12000. Both finish with no remaining data; A initiates close. Show four segments.
**Solution:** A FIN SEQ9000, ACK12000; B ACK SEQ12000 ACK9001; B FIN SEQ12000 ACK9001; A ACK SEQ9001 ACK12001. FIN consumes one number. Active closer waits in TIME_WAIT for 2MSL.

## N22 [P1 | L7 p. 26] Karn timeout backoff
**Question:** Initial RTO=250 ms. Two successive timeout retransmissions occur. Find backed-off RTO and whether their ACK is used to estimate RTT.
**Solution:** 250→500→**1000 ms**. Do not sample RTT from retransmitted segments; the ACK may correspond to original or retransmission. Resume valid sampling on a successful non-retransmitted transmission.

## N23 [P1 | L8 pp. 3–5] Sender window transitions
**Question:** SWS=8, LAR=12, LFS=17. Find outstanding, free slots, highest permitted frame. Sender fills window, then cumulative ACK 15 arrives. Recalculate.
**Solution:** Outstanding=5; free=3; highest=20; send 18,19,20. After ACK15, LAR=15,LFS=20; outstanding=5, free=3; highest=23; send 21–23. LFS changes on sending, LAR on advancing ACK.

## N24 [P1 | L8 pp. 6–9] Receiver window with out-of-order arrivals
**Question:** RWS=4, LFR=7, LAF=11. Initially no buffered frames. Arrivals: 10,12,8,9,11,12. Give acceptance, buffer, cumulative boundary, LFR and LAF. ACK on advancing boundary.

| Arrival | Decision | Out-of-order buffer after delivery | ACK boundary | LFR | LAF |
|---:|---|---|---:|---:|---:|
| 10 | Accept | 10 | 7 | 7 | 11 |
| 12 | Discard (>11) | 10 | 7 | 7 | 11 |
| 8 | Accept/deliver | 10 | 8 | 8 | 12 |
| 9 | Accept/deliver 9,10 | empty | 10 | 10 | 14 |
| 11 | Accept/deliver | empty | 11 | 11 | 15 |
| 12 | Accept/deliver | empty | 12 | 12 | 16 |

**Solution logic:** Accept if LFR<SeqNum≤LAF. Never advance LFR over a missing frame. ACK boundary is the slide's last contiguous frame, not TCP's next expected byte.

## N25 [P1 | L8 pp. 13–18] Advertised and effective windows
**Question:** MaxRcvBuffer=12000, LastByteRcvd=21000, LastByteRead=14000, LastByteSent=22000, LastByteAcked=19000, cwnd=4000. Compute receive buffer occupied, advertised window, outstanding, effective window before and after congestion limit.
**Solution:** Occupied=7000; advertised=5000; outstanding=3000. Flow-control-only effective=2000; MaxWindow=min(4000,5000)=4000; effective=1000.

## N26 [P1 | L8 p. 16] Application send-buffer blocking
**Question:** MaxSendBuffer=8000, LastByteWritten=30000, LastByteAcked=24000. Can application write 2500 more bytes without blocking? After ACK advances by 2000 bytes?
**Solution:** Occupied=6000; free=2000. Cannot fit all 2500 initially. After ACK, LastByteAcked=26000, free=4000, so yes. If buffer reaches full equality, block further writes until space frees.

## N27 [P1 | L9 pp. 4–5] Fair-queuing timestamps
**Question:** Using slide Fᵢ=max(Fᵢ₋₁,Aᵢ)+Pᵢ, two flows have (A,P): flow1 (0,5),(1,3); flow2 (0,4),(2,7). Calculate finish tags and service order if all packets are waiting when scheduling begins.
**Solution:** Flow1 tags=5,8; flow2 tags=4,11. Service order **F2-1, F1-1, F1-2, F2-2**. For real arrivals a packet already in service is not preempted.

## N28 [P1 | L9 pp. 7–9] Queue delay near saturation
**Question:** Using the slide's normalized M/M/1 delay 1/(1−utilization), compare u=0.5,0.9,0.99.
**Solution:** 2,10,100 normalized time units. Delay increases rapidly as utilization approaches 1. This is a normalized expression, not absolute seconds without a service-rate scale.

## N29 [P1 | L9 pp. 23–27] Slow start, congestion avoidance, timeout
**Question:** Classical lecture model, cwnd=1 MSS, ssthresh=8 MSS. Show cwnd at start and after five RTTs (rounded RTT-level model). Then timeout at cwnd=10.
**Solution:** 1→2→4→8→9→10. At threshold switch to congestion avoidance; approximate +1 per RTT. Timeout: ssthresh=10/2=5, cwnd=1. New sequence approximately 1→2→4, then reach threshold and enter CA. The per-ACK pseudocode is the precise slide model; RTT-level arithmetic is approximation.

## N30 [P1 | L9 pp. 41–42] DECbit threshold
**Question:** A window of 20 packets produces 8 marked ACKs, then a later window of 20 packets produces 12 marked ACKs. Initial cwnd=20; compute updates independently starting from 20 each time.
**Solution:** 8/20=40%<50%: increase by 1 to 21. 12/20=60%≥50%: multiply by 0.875 →17.5 packets (real implementation rounds as appropriate). Router marks when average queue length exceeds 1.

## N31 [P1 | L9 pp. 44–46] RED average and drop probability
**Question:** Previous AvgLen=9, SampleLen=19, Weight=0.1, MinThreshold=5, MaxThreshold=15, MaxP=0.1, count=3. Find AvgLen, TempP and P.
**Solution:** AvgLen=0.9×9+0.1×19=10. Between thresholds. TempP=0.1×(10−5)/(15−5)=0.05. P=0.05/(1−3×0.05)=**0.05882 = 5.88%**. At/below min enqueue; at/above max drop in slide's simplified rule.

---

# Part E — Additional short-answer / algorithm questions

## S01 [P2 | L1 pp. 16–31; L2 pp. 10–28 | 3 marks] OSI layers and responsibilities
**Question:** List seven layers in order with one responsibility each.
**Solution:** Application (network services to apps); Presentation (representation/encryption/compression); Session (dialog management); Transport (process-to-process communication); Network (logical addressing/routing); DLL (node-to-node frames/error/flow control); Physical (bits to signals/media). Draw the stack; do not write seven long paragraphs.

## S02 [P2 | L2 pp. 4–9, 28–31 | 2 marks] Encapsulation
**Question:** Explain peer-layer communication versus actual data path.
**Solution:** Peer layers logically communicate using common protocols; actual sender data travels down the stack, acquiring protocol control information (headers/trailers), across medium, then up receiver stack where corresponding information is removed. Intermediate IP routers forward at network layer with link interfaces. Draw sender stack → medium → receiver stack.

## S03 [P1 | L3-DLL pp. 12–22 | 3 marks] Framing techniques
**Question:** Compare byte-oriented sentinel, byte counting and bit-oriented sentinel framing.
**Solution:** BISYNC uses byte delimiters and byte stuffing; DDCMP uses length/count field, so corrupted count can break framing; HDLC-style bit-oriented flags use 01111110 and bit stuffing. State purpose: identify boundaries of data units in continuous stream.

## S04 [P1 | L3-DLL pp. 23–55 | 3 marks] Detection versus correction
**Question:** Compare parity, checksum, CRC, Hamming on purpose and overhead.
**Solution:** Parity appends one bit per word and detects odd flips. Checksum appends fixed word-sized one's complement of sum. CRC uses polynomial modulo-2 remainder; strong burst detection, generator-dependent. Hamming adds parity bits at powers of two; syndrome locates single-bit error for correction. Detection may require retransmission; FEC corrects within code capability. Numerical steps in N07–N09 and A15.

## S05 [P1 | L4 pp. 4–9 | 3 marks] Stop-and-wait ARQ scenarios
**Question:** Explain normal exchange, lost data, lost ACK, and delayed ACK.
**Solution:** Send one frame, start timer; receiver accepts and ACKs. Lost data: timeout and resend. Lost ACK: resend duplicate; sequence bit identifies duplicate, receiver re-ACKs. Delayed ACK: possible premature retransmission/ambiguity; slide discusses sequence numbers and lifetime constraints. Stop-and-wait wastes bandwidth on high-delay links. Draw time downwards and arrows between sender and receiver.

## S06 [P1 | L4 pp. 9–19; L8 pp. 2–9 | 5 marks] Sliding window with cumulative ACK pseudocode
**Question:** Explain sender/receiver algorithm, window calculation and required sequence bits.
**Solution:** State LFS−LAR≤SWS, LAF−LFR≤RWS. SWS≈bandwidth×RTT/frame size (ceil for sufficient whole frames); equal-window sequence space 2^k≥2SWS, k=ceil(log₂(2SWS)). Assume frames start at 1, no wrap during pseudocode, equal-window sizing when calculating sequence bits.

```text
Sender: LAR=LFS=0
  while data available and LFS-LAR<SWS:
      LFS++
      send frame[LFS]; retain it; start timer
  on ACK(a):
      if LAR<a<=LFS:
          remove frames LAR+1 through a; stop their timers
          LAR=a; try sending more
  on timeout(i):
      if LAR<i<=LFS: retransmit i; restart timer
Receiver: LFR=0; LAF=LFR+RWS
  on frame(i):
      if i<=LFR or i>LAF: discard
      else:
          store if not already buffered
          k=LFR
          while frame[k+1] buffered: k++
          if k>LFR:
              deliver and remove buffered LFR+1 through k in order
              send ACK(k); LFR=k; LAF=LFR+RWS
```

For robust lost-ACK handling, repeat current ACK on duplicate reception (L4 p.19). The slide's frame-based ACK(k) differs from TCP ACK of next expected byte. Per-frame timers are the teaching model, not a claim about all TCP implementations.

## S07 [P1 | L4 p. 19 | 2 marks] Cumulative, duplicate and selective ACKs
**Question:** Compare CAK, DAK, NAK, SAK.
**Solution:** CAK acknowledges highest contiguous boundary; DAK repeats last in-order boundary for out-of-order arrival; NAK explicitly requests missing/corrupted data; SAK identifies selectively received data/holes so only necessary data is resent. Slide uses SAK terminology. Do not confuse selective feedback with a cumulative advance.

## S08 [P1 | L4 pp. 28–34 | 3 marks] CSMA/CD algorithm
**Question:** Write steps of classic shared-medium Ethernet MAC.
**Solution:** Sense channel; if busy wait until idle; if idle transmit; monitor while transmitting. Collision → send jam signal, abort, increment collision counter, choose random exponential-backoff delay, retry; give up after attempt limit. Collision detection requires round-trip transmission duration. Slides use classic shared Ethernet, not switched full-duplex Ethernet behavior.

## S09 [P2 | L4 pp. 35–36 | 2 marks] Ethernet frame padding
**Question:** Why define minimum/maximum payload and pad field?
**Solution:** Minimum length allows collision detection on classic shared medium; padding ensures short data reaches 46-byte minimum. Maximum payload bounds frame size and medium occupancy. In basic format: destination/source 6 bytes each, type/length 2, payload 46–1500, FCS 4. Preamble/SFD serve synchronization and delimiter functions.

## S10 [P1 | L5 pp. 29–30 | 2 marks] IPv4 forwarding algorithm
**Question:** Describe direct and indirect forwarding.
**Solution:** Compute destination network ID using appropriate mask. If on a directly attached network, forward to destination via its interface. Else consult routing table to select next hop/interface; use default route if available, otherwise drop/report failure. Routing discovers paths; forwarding applies entries per packet.

## S11 [P1 | L6 pp. 25–35 | 3 marks] OSPF operation and hierarchy
**Question:** Explain OSPF areas and LSA types.
**Solution:** Link-state protocol over IP. Discover neighbors, measure link costs, flood LSAs, build area topology, run Dijkstra, update routes. Backbone, area border and AS boundary routers structure domains. Type 1 router LSA, Type 2 network LSA (designated router), Type 3 network summary (ABR), Type 4 ASBR reachability summary, Type 5 external routes (ASBR). L6 p.32 Type 4 wording is internally confused; use type name/purpose rather than copying mistaken origin/destination statement. Neighbor, topology, routing tables maintained.

## S12 [P1 | L6 pp. 40–45 | 3 marks] ICMP type/code quick revision
**Question:** Explain ICMP and give key messages.
**Solution:** Network-layer error reporting/diagnostics; does not make IP reliable. Echo request 8/0, reply 0/0; network unreachable 3/0, host unreachable 3/1, protocol unreachable 3/2, port unreachable 3/3; TTL expired 11/0; bad IP header 12/0. Source quench 4/0 listed as not used. Ping checks reachability/RTT; traceroute varies TTL. Do not confuse type with code.

## S13 [P1 | L7 pp. 3–8 | 3 marks] TCP vs UDP services
**Question:** Compare transport protocols and give header fields.
**Solution:** TCP is connection-oriented, reliable ordered byte-stream, full duplex, point-to-point, flow/congestion controlled. Header: ports, sequence, ACK, data offset, flags, window, checksum, urgent pointer, options. UDP is connectionless process-to-process datagram service with source port, destination port, length, checksum; no TCP-like delivery guarantees. UDP has small fixed header; TCP header is variable.

## S14 [P1 | L7 pp. 10–16 | 3 marks] TCP state transition diagram
**Question:** List active/passive setup and close state transitions.
**Solution:** Active open: CLOSED → SYN_SENT → ESTABLISHED after SYN+ACK/ACK. Passive: CLOSED → LISTEN → SYN_RCVD → ESTABLISHED. Active close: ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED (ordinary non-simultaneous close). Passive: ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED. Simultaneous close may enter CLOSING. TIME_WAIT for 2MSL allows final ACK retransmission and old segments to expire. Draw arrows with SYN, ACK, FIN event labels.

## S15 [P1 | L7 pp. 19–20 | 2 marks] Sender and receiver small-packet solutions
**Question:** How do Clark's solution, Nagle and delayed ACK differ?
**Solution:** Clark: receiver avoids tiny advertised-window increases; advertise useful increase based on min(MSS, receive buffer/2). Nagle: sender limits outstanding small unacknowledged segments, combines small writes. Delayed ACK: batch or piggyback ACK on reverse traffic; slide gives 200 ms timer example. These mechanisms target inefficiency of many small packets/ACKs.

## S16 [P1 | L8 pp. 10–18 | 3 marks] Flow control vs congestion control
**Question:** Distinguish receiver limit and network limit, including equations.
**Solution:** Flow control prevents overflowing destination buffer: rwnd=MaxRcvBuffer−(LastByteRcvd−LastByteRead). Congestion control prevents overloading shared network; sender adjusts cwnd based on feedback. MaxWindow=min(cwnd,rwnd); EffectiveWindow=MaxWindow−(LastByteSent−LastByteAcked). Send new bytes only if effective window positive, subject to data availability. Sender application also obeys its own MaxSendBuffer limit.

## S17 [P1 | L9 pp. 2–5 | 3 marks] FIFO, FQ and WFQ
**Question:** Compare queue scheduling disciplines.
**Solution:** FIFO serves arrival order, does not isolate sources; tail drop when full. FQ segregates flows and selects smallest finish timestamp; helps prevent a flow capturing disproportionate capacity. WFQ extends fairness with different weights. Simple packet round-robin can favor long packets; fair bit-based finish tags account for lengths. FQ is nonpreemptive in the lecture example.

## S18 [P1 | L9 pp. 10–16 | 3 marks] Congestion-control classifications
**Question:** Compare end-to-end and network-based models and classification axes.
**Solution:** End-to-end sources estimate congestion and reduce demand using signals (ACK/loss/marks); lower router complexity but relies on cooperating hosts. Network-based routers isolate/schedule flows and manage buffers; improves local fairness but adds complexity and cannot solve overload alone without source response. Classifications: host-centric/router-centric, reservation/feedback-based, window/rate-based. Goals stable operation, avoid collapse, high throughput, low delay/loss, fair allocation.

## S19 [P1 | L9 pp. 18–27 | 3 marks] AIMD pseudocode
**Question:** Write classical TCP slow start, congestion avoidance and timeout algorithm.

```text
cwnd = 1; ssthresh = infinity  // units: MSS segments
on new ACK:
    if cwnd < ssthresh: cwnd = cwnd + 1
    else: cwnd = cwnd + 1/cwnd
on timeout:
    ssthresh = cwnd/2
    cwnd = 1
win = min(cwnd, receiver_window_in_segments)
while next < unack + win: transmit next segment
```

**Solution:** Exponential growth approximately per RTT in slow start; linear growth per RTT in CA; multiplicative reduction on loss, reset to 1 on timeout. Sawtooth pattern from AIMD. Based on L9 p.27 teaching pseudocode, not modern initial-window defaults.

## S20 [P1 | L9 pp. 35–39 | 3 marks] Fast retransmit vs fast recovery
**Question:** Explain how duplicate ACKs improve performance and distinguish timeout.
**Solution:** Three duplicate ACKs suggest a missing segment while later segments arrive. Fast retransmit resends it before RTO. Fast recovery avoids restarting from one segment for this loss signal; continue with reduced window, then CA. On actual RTO, slide resets cwnd to 1. Caveat: L9 p.37 writes `cwnd=ssthresh/2` in a simplified diagram while p.27 halves the old cwnd to establish ssthresh; avoid applying both halves automatically. If a numerical explicitly specifies the p.37 rule, follow that stated model. Reordering can cause duplicate ACKs; small windows may not generate three.

## S21 [P1 | L9 pp. 40–46 | 3 marks] DECbit vs RED
**Question:** Compare congestion avoidance techniques.
**Solution:** DECbit explicitly marks packets based on average queue length; receiver echoes mark, sender adjusts window based on 50% threshold. RED computes weighted average queue length and probabilistically drops/marks before full queue, using min and max thresholds. Both aim to signal congestion early; DECbit uses explicit binary feedback, RED lecture focuses on implicit early drop (marking possible). Formula practice: N30–N31.

---

# Part F — Final formula and error-trap sheet

| Concept | Formula / rule | Source |
|---|---|---|
| Total delay | Tprop+Ttrans+Tqueue+Tproc | L3-DLL 3–10 |
| Propagation / transmission | distance/speed; bits/bps | L3-DLL 5–6 |
| Baud / Nyquist | R=D log₂V; C=2H log₂V | L3-Physical 28–29 |
| Shannon | C=H log₂(1+SNR); SNR=10^(dB/10) | L3-Physical 30–32 |
| CRC | remainder length = generator degree | L3-DLL 39–40 |
| Hamming | 2^r≥m+r+1; failed parity bits give syndrome | L3-DLL 47–55 |
| Sliding window | SWS≈BDP/frame bits; equal-window k=ceil(log₂(2SWS)) | L4 10–12 |
| Ethernet min frame | rate×worst-case RTT | L4 29–31 |
| IPv4 | header=4×IHL bytes; nonlast fragment payload multiple of 8 | L5 7–11 |
| CIDR | block size=2^(32−prefix); masked network address | L5 23–26; L6 36–38 |
| DVR | Dₓ(y)=minᵥ(c(x,v)+Dᵥ(y)) | L6 10–11 |
| Dijkstra | relax dist[v] with dist[u]+w(u,v) | L6 21 |
| TCP | next SEQ=SEQ+payload bytes+SYN/FIN sequence consumption | L7 8–17 |
| Sender outstanding | LFS−LAR; free=SWS−outstanding | L8 3–5 |
| Receiver window | LFR<SeqNum≤LAF; LAF=LFR+RWS | L8 6–9 |
| Advertised window | MaxRcvBuffer−(LastByteRcvd−LastByteRead) | L8 13–14 |
| Effective TCP window | min(cwnd,rwnd)−(LastByteSent−LastByteAcked) | L8 15–18 |
| Send buffer used | LastByteWritten−LastByteAcked | L8 16 |
| FQ | Fᵢ=max(Fᵢ₋₁,Aᵢ)+Pᵢ | L9 4–5 |
| Slow start / CA | +1 MSS per ACK / +1/cwnd segments per ACK | L9 23–27 |
| RED | Avg=(1−W)Avg+W×Sample; TempP=MaxP×(Avg−Min)/(Max−Min); P=TempP/(1−count×TempP) | L9 44–46 |

**Revision sequence:** A08–A14 → A04–A06 and N19–N26 → A15 and N07–N09 → A03,A07 → S06,S19,S20 → remaining objective items. This is based on PYQ weight and slide emphasis; it does not guarantee any specific exam question.

**Coverage limitation:** All ten decks are represented. This is a curated bank rather than every possible wording or every slide fact. Some slides contain diagrams rather than extractable text; questions focus on the clearly supported central concepts. No external exam-source authenticity claim is made. Answers are worked solutions, not an official marking key.
