# Networking Concepts (IT514) — Practice Workbook
## Part 8 of 10 — Resource Allocation and Congestion Control
IIIT Allahabad | M.Tech | Lecture 9 (47 slides) | PYQ Q2(a): 0.5/40 marks

**How to use:** Review A, attempt B–D without looking at the keys, then read E–G. All practice questions are new. Low historical marks do not imply low future importance.

## A. Concept and formula recap

### A8.1 Resource allocation and queuing discipline (L9 pp.1–5)
The objective is fairness in allocating shared network resources. FIFO serves packets in arrival order and does not discriminate between traffic sources. Fair Queuing (FQ) separates traffic by flow and prevents a single flow from capturing more than its share of capacity. Weighted Fair Queuing (WFQ) is a variation; the lecture names it but does not develop a weighted numerical formula.

For packet i of a particular flow, the clock ticks each time a bit is transmitted:

- `Pi`: packet length in bits; `Ai`: arrival time in ticks.
- `Si`: virtual start time; `Fi`: virtual finish timestamp.

$$S_i=\max(F_{i-1},A_i),\qquad F_i=S_i+P_i$$

$$F_i=\max(F_{i-1},A_i)+P_i$$

Calculate timestamps separately for each flow; choose the eligible waiting packet with the smallest Fi. A packet already being transmitted cannot be preempted. Do not mistake virtual finish timestamps for actual departure times on the shared output link. **[Beyond notes — tie convention]** If timestamps tie, use alphabetical flow order unless otherwise specified.

### A8.2 Congestion, knee, cliff and collapse (pp.6–9)
Congestion occurs when sources compete for limited shared resources. Increasing offered load indefinitely is counterproductive.

| Region | Throughput | Delay |
|---|---|---|
| Before knee | Increases with load | Relatively low |
| Between knee and cliff | Increases slowly | Increases rapidly |
| Beyond cliff | Falls sharply in the lecture's conceptual collapse model | Very large |

Congestion control aims to remain left of the cliff; congestion avoidance aims to remain left of the knee (p.8). Page 24 also describes TCP congestion avoidance as staying left of the cliff: distinguish the general preventive goal from TCP's reactive probing.

Causes of collapse (p.9): spurious retransmissions, undelivered packets consuming resources, fragmentation mismatch, excessive control traffic, and stale/unwanted packets in long queues.

Slide 7 gives `delay = 1/(1 − utilization)` for an M/M/1 queue. **[Beyond notes — dimensional clarification]** This is normalized mean system delay in units of mean service time, assuming utilization ρ < 1. If a mean service time T is specified, mean system time is T/(1−ρ).

### A8.3 Models, goals and feedback (pp.10–17)
| End-to-end model | Network-based model |
|---|---|
| Hosts estimate congestion and reduce demand | Network nodes isolate/schedule flows |
| Relies on cooperation and timely feedback | Relies on trusted routers |
| TCP interprets loss or marks | Scheduling and buffer management |
| Misbehaving hosts can harm others | Greater router complexity; isolation alone may not prevent overload |

Classifications: router-centric vs host-centric; reservation-based vs feedback-based; window-based vs rate-based.
Goals: stable operation, avoidance of collapse, high throughput/utilization, low loss/delay, fair bandwidth allocation. TCP assumes best-effort network, uses ACKs to pace sending (self-clocking), and estimates capacity at each source.

### A8.4 Congestion window vs advertised window (pp.17–18; L8 pp.17–18)
`CongestionWindow` (cwnd) limits data in flight according to network capacity. `AdvertisedWindow` limits it according to receiver buffer space.

$$MaxWindow=\min(CongestionWindow,AdvertisedWindow)$$
$$EffectiveWindow=MaxWindow-(LastByteSent-LastByteAcked)$$

A positive EffectiveWindow permits more data; zero or negative permits no new data until a suitable ACK/window update. Assume data is available in send buffer. Keep all values in the same units. L9 p.27 equivalent segment-pointer rule: `win = min(cwnd, flow_win)`; transmit while `next < unack + win`.

### A8.5 AIMD — additive increase, multiplicative decrease (pp.18–22)
Objective: adjust to changes in available capacity. Loss indicated by timeout is treated as congestion in this model (not proof of the actual cause).

Additive increase: increase by about one MSS per RTT when a full window is acknowledged. The byte-level increment per new ACK in p.20:

$$increment=MSS\times\frac{MSS}{cwnd};\quad cwnd\leftarrow cwnd+increment$$

Multiplicative decrease in the standalone AIMD model (p.21): `cwnd ← cwnd/2`, not below one MSS. This makes a sawtooth pattern. In the combined TCP algorithm, timeout instead halves the threshold and resets cwnd to one MSS (p.27). Do not confuse the two models.

### A8.6 Slow start and congestion avoidance (pp.23–28)
Slow start estimates initial available capacity faster than linear increase. Start `cwnd=1 MSS` in the lecture model.

**Slide discrepancy:** p.23 literally says double on each ACK, but also says double per RTT. The worked graph p.26 (1,2,4,8,9,10...) and pseudocode p.27 specify **+1 MSS per new ACK during slow start**, which approximately doubles per RTT if each segment is acknowledged. We follow p.27.

| Condition | Per-ACK rule (cwnd in MSS) | Simplified full-RTT rule |
|---|---|---|
| cwnd < ssthresh | cwnd ← cwnd + 1 | double until threshold |
| cwnd ≥ ssthresh | cwnd ← cwnd + 1/cwnd | approximately +1 MSS per RTT |
| Timeout | ssthresh ← cwnd/2; cwnd ← 1 | same event rule |

**[Beyond notes — calculation convention]** For whole-RTT exam tables we use `min(2*cwnd,ssthresh)` while in slow start and +1 in congestion avoidance. If a problem specifically asks per-ACK evolution, apply the slide pseudocode at every ACK, not the approximate RTT rule. For fractional thresholds, keep exact values unless a rounding rule is specified. Examples use even loss windows to avoid rounding ambiguity. Initial cwnd=1 is the lecture's historical model, not a statement about all current TCP implementations.

### A8.7 Fast retransmit and fast recovery (pp.29–39)
- A receiver's duplicate ACK indicates receipt of a segment beyond a gap (reordering can also cause duplicate ACKs).
- After three duplicate ACKs, retransmit the missing segment without waiting for RTO.
- With a small window, there may not be enough following segments to produce three duplicate ACKs; RTO remains necessary.
- Slide 31 uses ACK of the last in-order **packet** (ACK 2 when packet 3 is missing). Real TCP byte ACK indicates the next expected byte; do not mix conventions.
- Tahoe: fast retransmit with slow-start recovery. **[Beyond notes — Tahoe recovery clarification]** For Tahoe numerical comparisons reset cwnd to 1 and halve threshold after loss.
- Reno: slide 33 halves cwnd after fast retransmit and resumes linear growth without slow starting again. Slide 37 says `cwnd=ssthresh/2`, conflicting with p.33 if ssthresh is already half the old cwnd. For simplified Reno use `ssthresh=old_cwnd/2`, `cwnd=ssthresh` after recovery. On timeout reset cwnd to 1. No extra fast-recovery inflation formula is assumed; it is not developed in this lecture.

### A8.8 DECbit (pp.40–42)
Router monitors average queue length over the last busy+idle cycle. Under slide 41's rule set the congestion bit when average queue length > 1. Destination echoes the bit back. Sender checks marks over the last window:

$$f=\frac{\text{marked packets}}{\text{packets in last window}}$$

- f < 0.5: increase CongestionWindow by one packet.
- f ≥ 0.5: multiply CongestionWindow by 0.875.

Slide wording "decrease ... by 0.875 times" is interpreted as multiplication by 0.875, not subtracting 87.5%.

### A8.9 Random Early Detection (RED) (pp.43–46)
Router drops probabilistically before the queue becomes full (or marks as an explicit variant). This provides early congestion feedback.

$$AvgLen\leftarrow(1-Weight)AvgLen+Weight\times SampleLen$$

`SampleLen` is the queue length on arrival, `0 < Weight < 1`, typical slide value 0.002.

| AvgLen condition | Action (p.45) |
|---|---|
| AvgLen ≤ MinThreshold | Enqueue |
| MinThreshold < AvgLen < MaxThreshold | Probabilistic drop |
| AvgLen ≥ MaxThreshold | Drop |

$$TempP=MaxP\frac{AvgLen-MinThreshold}{MaxThreshold-MinThreshold}$$
$$P=\frac{TempP}{1-count\times TempP}$$

Here `count` is supplied in practice problems. **[Beyond notes]** It tracks arrivals since the previous drop/mark in common RED variants; implementation details (reset rules, bounding probability) are not specified in these slides. We only use valid denominators and probabilities in numericals. The p.44 illustration visually reverses the threshold labels; the p.45 inequalities and p.46 curve are the intended ordering.

## B. Numerical questions (attempt first)

| ID | Difficulty | Marks | Problem |
|---|---|---:|---|
| N8.1 | Medium | 4 | FQ: all packets arrive at tick 0. A has lengths 4,7 bits; B has 3,5 bits; C has 6 bits. Initial Fi=0 for each flow. Compute every timestamp, transmission order and actual departure ticks on a 1-bit/tick output. |
| N8.2 | Easy | 2 | cwnd=1 MSS, ssthresh=8 MSS. Using simplified RTT model, show cwnd after each of six successful RTTs. |
| N8.3 | Medium | 3 | MSS=1000 bytes, cwnd=10000 bytes, in congestion avoidance. Find cwnd after two new ACKs using exact p.20 update, then approximate increase per full RTT. |
| N8.4 | PYQ-level | 4 | cwnd=16 MSS, ssthresh=32 MSS. Timeout occurs now. Show threshold and cwnd immediately after timeout and after five successful RTTs. Use simplified p.27 model. |
| N8.5 | Hard | 4 | Old cwnd=24 MSS. Compare simplified Reno after recovery from three duplicate ACKs against timeout recovery, then three successful RTTs in each. Find ssthresh and cwnd table. |
| N8.6 | PYQ-level | 3 | CongestionWindow=12000 B, AdvertisedWindow=9000 B, LastByteSent=20000, LastByteAcked=13500. Compute MaxWindow and EffectiveWindow. Then ACK advances LastByteAcked by 1500 and AdvertisedWindow becomes 8000 B; no intervening transmission. Recompute. |
| N8.7 | Medium | 3 | DECbit: in two independent cases cwnd=16 packets. Case A has 7 marks out of 16; B has 8 marks out of 16. Compute fraction and next cwnd. |
| N8.8 | Hard | 4 | RED starts AvgLen=10 packets, Weight=0.2. Samples arrive 15,30,5 packets. Compute AvgLen after each. For final AvgLen use thresholds 10 and 20, MaxP=0.1, count=2. Find TempP and P. |
| N8.9 | PYQ-level | 3 | RED MinThreshold=4, MaxThreshold=12, MaxP=0.2, count=3. Classify arrivals with AvgLen=4,8,12; compute P where required. |
| N8.10 | Easy | 2 | Use slide 7 normalized M/M/1 delay at utilization 0.50, 0.80, 0.95. Compare highest with lowest. [Beyond notes: if mean service time is 2 ms, obtain actual mean system times.] |

Total numerical practice: 32 marks.

## C. MCQs (18; one correct answer each)

| ID | Question | A | B | C | D |
|---|---|---|---|---|---|
| M8.1 | FIFO selects packets based on | arrival order | shortest path | flow weight | lowest RTT |
| M8.2 | FQ chooses waiting packet by | largest Pi | smallest Fi | largest Ai | smallest packet ID |
| M8.3 | Fi−1=8, Ai=10, Pi=5; Fi? | 13 | 15 | 18 | 5 |
| M8.4 | FQ can interrupt a packet already transmitting? | always | only if smaller | no | only at congestion |
| M8.5 | General congestion avoidance aims to stay left of | cliff only | destination | knee | sender window |
| M8.6 | Congestion collapse means increasing load causes | increasing useful work | decreasing useful work | no delay | more reserved resources |
| M8.7 | cwnd=14 MSS, AdvertisedWindow=9 MSS; MaxWindow? | 14 | 23 | 5 | 9 |
| M8.8 | Slow-start update per new ACK (p.27, MSS units) | +1 | ×2 each ACK | +1/cwnd | /2 |
| M8.9 | In simplified RTT model cwnd=4, ssthresh=8; next successful RTT | 5 | 16 | 8 | 2 |
| M8.10 | cwnd=10 MSS at threshold=10; next full RTT approximately | 20 | 11 | 5 | 1 |
| M8.11 | Combined TCP timeout at cwnd=18; (ssthresh,cwnd) | (9,9) | (18,1) | (1,9) | (9,1) |
| M8.12 | Fast retransmit triggers on | three duplicate ACKs | any ACK | exactly one duplicate ACK | SYN |
| M8.13 | Why can fast retransmit fail for small windows? | ACKs disabled | not enough subsequent segments | CRC disabled | no sequence numbers |
| M8.14 | Simplified Reno after recovery from cwnd=20, three dupACKs | cwnd=1 | cwnd=20 | cwnd=10 | cwnd=5 |
| M8.15 | DECbit marks 6 of 12; next cwnd from 12? | 13 | 12 | 6 | 10.5 |
| M8.16 | RED AvgLen=5, Weight=.2, SampleLen=10; new AvgLen | 6 | 7 | 10 | 15 |
| M8.17 | RED AvgLen equals MaxThreshold; action per p.45 | always enqueue | drop | use FIFO instead | change MSS |
| M8.18 | In p.20 cwnd=8000 B, MSS=1000 B; increment on one new ACK | 1000 B | 8 B | 125 B | 800 B |

## D. True/False (8 × 0.5 marks)

| ID | Statement |
|---|---|
| T8.1 | FIFO explicitly allocates an equal share to every flow. |
| T8.2 | FQ chooses among waiting packets using finish timestamps. |
| T8.3 | Congestion control and receiver-side flow control address exactly the same bottleneck. |
| T8.4 | Slow start grows cwnd exponentially per RTT in the ideal full-ACK model. |
| T8.5 | The combined algorithm on p.27 resets cwnd to one MSS on timeout. |
| T8.6 | Three duplicate ACKs prove with certainty that a packet was lost. |
| T8.7 | DECbit increases the window by one when exactly half the packets are marked. |
| T8.8 | RED can drop a packet before a queue becomes full. |

## E. Short descriptive questions (exam-ready)

### S8.1 Differentiate FIFO and Fair Queuing (2 marks)
FIFO serves packets in arrival order and does not distinguish traffic sources. FQ maintains separate flows and chooses waiting packets by virtual finish timestamps; it seeks fair sharing of link capacity. FQ cannot preempt the current transmission. (1 each)

### S8.2 Explain congestion collapse with two causes (3 marks)
Congestion collapse is a condition in which increasing network load decreases useful work or throughput. In the lecture model this occurs beyond the cliff of the load-throughput curve. Spurious retransmissions consume bandwidth unnecessarily; packets dropped downstream may already have consumed upstream capacity. Other causes include stale packets, control traffic and fragmentation. (Definition 1; two causes 2.)

### S8.3 Explain knee and cliff (2 marks)
At the knee, throughput grows slowly while delay rises rapidly. At the cliff, additional load leads to sharply decreasing useful throughput in the collapse model. General congestion avoidance targets the left of the knee, and congestion control targets the left of the cliff. (1 each)

### S8.4 End-to-end vs network-based congestion control (3 marks)
End-to-end control estimates congestion at hosts and adjusts offered load using feedback. Network-based control uses isolation, scheduling and buffer management at routers. End-to-end control depends on cooperative hosts; network-based control adds router complexity and still requires demand to be managed. (Approaches 2; trade-off 1.)

### S8.5 Flow control vs congestion control (2 marks)
Flow control protects the receiver buffer and is governed by AdvertisedWindow. Congestion control protects network resources and is governed by CongestionWindow. Sender's maximum outstanding data is `min(CongestionWindow, AdvertisedWindow)`. (1 each.)

### S8.6 Explain AIMD (3 marks)
TCP probes capacity by additive increase (approximately one MSS per RTT), using `increment = MSS²/cwnd` on each new ACK. Upon congestion standalone AIMD halves cwnd. In the combined timeout algorithm, ssthresh becomes half old cwnd and cwnd resets to one MSS. The resulting repeated increase/decrease causes a sawtooth shape. (Increase 1; decrease 1; explanation 1.)

### S8.7 Explain TCP slow start and its objective (3 marks)
Slow start prevents an initial uncontrolled burst and discovers available capacity faster than linear growth. In the lecture model cwnd begins at one MSS, increases by one MSS per new ACK (roughly doubles each RTT), and changes to congestion avoidance when cwnd reaches ssthresh. Timeout resets cwnd to one MSS and sets threshold to half the previous cwnd. (Objective 1; growth 1; transition/loss 1.)

### S8.8 Compare fast retransmit and fast recovery (3 marks)
Fast retransmit resends the missing segment after three duplicate ACKs, avoiding the coarse RTO. Fast recovery (Reno) resumes congestion avoidance from approximately half the previous cwnd rather than restarting at one MSS. Small windows or multiple losses can still lead to timeout. (1 each.)

### S8.9 Explain DECbit (3 marks)
Routers monitor average queue length; if it exceeds one, a congestion bit is set. The destination echoes it. If fewer than half the last window's packets were marked, increase cwnd by one; otherwise multiply cwnd by 0.875. (Router 1; feedback 1; sender rule 1.)

### S8.10 Explain RED (4 marks)
RED monitors an exponentially weighted average of queue length. When AvgLen is at or below MinThreshold enqueue; between thresholds drop probabilistically; at or above MaxThreshold drop. The intermediate probability follows `TempP=MaxP*(AvgLen−MinThreshold)/(MaxThreshold−MinThreshold)` and `P=TempP/(1−count*TempP)`. Early drop gives sources congestion feedback before full queues. (EWMA 1; cases 1; formulas 1; objective 1.)

## F. Pseudocode and derivations

### F8.1 Combined TCP algorithm (L9 p.27; segments as units)
```text
cwnd = 1; ssthresh = infinity
on new ACK:
    if cwnd < ssthresh: cwnd = cwnd + 1
    else: cwnd = cwnd + 1/cwnd
on timeout:
    ssthresh = cwnd/2
    cwnd = 1
win = min(cwnd, flow_win)
while next < unack + win and data available:
    transmit packet next
    next = next + 1
```
The last increment/data-available guard makes the slide's sending loop explicit.

### F8.2 Why additive increase is about one MSS per RTT (derived from p.20)
If cwnd=C bytes and MSS=M bytes, roughly C/M segments are acknowledged in one RTT. Each ACK adds M²/C bytes, so aggregate increase is approximately `(C/M)*(M²/C)=M` bytes. Approximation holds by treating C as constant during the round; exact per-ACK recalculation gives a slightly different value.

### F8.3 Simplified fast retransmit / recovery (pp.29,33,38)
```text
on third duplicate ACK for same gap:
    retransmit missing segment
    ssthresh = old_cwnd/2
    cwnd = ssthresh   # simplified Reno, after recovery
    resume congestion avoidance
on timeout:
    ssthresh = old_cwnd/2
    cwnd = 1
```
This is a model of the recovery outcome, not a full production TCP Reno state machine. Do not apply slide 37's inconsistent extra halving.

### F8.4 Fair Queuing (pp.4–5)
```text
for arriving packet i of flow f:
    F_i = max(lastFinish[f], A_i) + P_i
    lastFinish[f] = F_i
    enqueue packet with its timestamp
when output becomes idle:
    choose queued packet with smallest F_i
    transmit it to completion
```
Initial lastFinish=0; timestamps within each flow increase for positive packet lengths.

### F8.5 RED (pp.44–46)
```text
on arrival:
    AvgLen = (1-Weight)*AvgLen + Weight*SampleLen
    if AvgLen <= MinThreshold: enqueue
    else if AvgLen >= MaxThreshold: drop
    else:
        TempP = MaxP*(AvgLen-MinThreshold)/(MaxThreshold-MinThreshold)
        P = TempP/(1-count*TempP)
        drop with probability P; otherwise enqueue
```
Assumes valid count and probability as in the practice problems; implementation state updates are beyond this lecture.

## G. Worked numerical solutions

### N8.1 — FQ timestamps and output
For each flow independently: A1=max(0,0)+4=4; A2=max(4,0)+7=11. B1=3; B2=3+5=8. C1=6.

| Packet | Virtual Fi (ticks) | Order | Actual finish tick |
|---|---:|---:|---:|
| B1 | 3 | 1 | 3 |
| A1 | 4 | 2 | 7 |
| C1 | 6 | 3 | 13 |
| B2 | 8 | 4 | 18 |
| A2 | 11 | 5 | 25 |

All arrive at 0, so ascending timestamps determine order. Actual finish is cumulative packet length (3, 3+4, +6, +5, +7). **Final: B1 → A1 → C1 → B2 → A2; all finished at tick 25.**

### N8.2 — Slow start
| Successful RTTs elapsed | cwnd (MSS) | Phase for next RTT |
|---:|---:|---|
|0|1|SS|
|1|2|SS|
|2|4|SS|
|3|8|CA|
|4|9|CA|
|5|10|CA|
|6|11|CA|

**Final: 11 MSS.** The threshold is reached at the end of RTT 3.

### N8.3 — Exact per-ACK increase
ACK 1: increment=1000²/10000=100 B, new cwnd=10100 B.
ACK 2: increment=1000²/10100=99.00990099 B.
**Final: cwnd=10199.0099 B** in the ideal real-valued model; full RTT increase approximately 1000 B (one MSS). Real implementations use integer accounting; no rounding rule is given here.

### N8.4 — Timeout
`ssthresh=16/2=8 MSS`; `cwnd=1 MSS` immediately after loss.

| RTTs after timeout | cwnd (MSS) | ssthresh (MSS) |
|---:|---:|---:|
|0|1|8|
|1|2|8|
|2|4|8|
|3|8|8|
|4|9|8|
|5|10|8|

**Final: cwnd=10 MSS, threshold=8 MSS.**

### N8.5 — Reno recovery vs timeout
Both use ssthresh=24/2=12 MSS. Reno after recovery sets cwnd=12; timeout sets cwnd=1.

| Successful RTTs after event | Simplified Reno (MSS) | Timeout recovery (MSS) |
|---:|---:|---:|
|0|12|1|
|1|13|2|
|2|14|4|
|3|15|8|

**Final: 15 MSS vs 8 MSS; both thresholds 12 MSS.** Under the explicitly chosen slide-33 convention Reno avoids a fresh slow start.

### N8.6 — Joint control
Outstanding=20000−13500=6500 B. MaxWindow=min(12000,9000)=9000 B. EffectiveWindow=9000−6500=2500 B.
After ACK: LastByteAcked=15000, outstanding=5000 B. MaxWindow=min(12000,8000)=8000 B. EffectiveWindow=8000−5000=3000 B.
**Final: initially (9000,2500) B; after update (8000,3000) B.**

### N8.7 — DECbit
A: 7/16=0.4375=43.75%, below 50%; cwnd=16+1=17 packets.
B: 8/16=0.5=50%, multiplicative decrease; cwnd=16×0.875=14 packets.
**Final: 17 packets and 14 packets respectively.**

### N8.8 — RED EWMA and probability
| Arrival | SampleLen (packets) | Calculation | AvgLen (packets) |
|---:|---:|---|---:|
|1|15|0.8×10+0.2×15|11|
|2|30|0.8×11+0.2×30|14.8|
|3|5|0.8×14.8+0.2×5|12.84|

10<12.84<20, probabilistic drop.
`TempP=.1*(12.84−10)/(20−10)=.0284`.
`P=.0284/(1−2*.0284)=.0284/.9432≈.0301103`.
**Final: AvgLen=12.84 packets; TempP=2.84%; P≈3.0110%.**

### N8.9 — RED thresholds
AvgLen=4: equals minimum, enqueue (p.45). AvgLen=12: equals maximum, drop. AvgLen=8: between thresholds.
`TempP=.2*(8−4)/(12−4)=.1`; `P=.1/(1−3*.1)=1/7≈.142857`.
**Final: enqueue, 14.2857% drop probability, drop, respectively.**

### N8.10 — M/M/1 normalized delay
| Utilization ρ | 1/(1−ρ) | With mean service time 2 ms [Beyond notes] |
|---:|---:|---:|
|0.50|2|4 ms|
|0.80|5|10 ms|
|0.95|20|40 ms|

**Final: normalized delays 2,5,20; highest is 10 times lowest.**

## H. Answer keys and final revision

### Numerical key
| ID | Answer |
|---|---|
| N8.1 | B1,A1,C1,B2,A2; 25 ticks |
| N8.2 | 1,2,4,8,9,10,11 MSS |
| N8.3 | 10199.0099 B; approx 1000 B/RTT |
| N8.4 | threshold 8; cwnd 1,2,4,8,9,10 MSS |
| N8.5 | threshold 12; Reno 15 vs timeout 8 MSS after 3 RTTs |
| N8.6 | EffectiveWindow 2500 B then 3000 B |
| N8.7 | 17 and 14 packets |
| N8.8 | 12.84 packets; 2.84%; 3.0110% |
| N8.9 | enqueue; 14.2857%; drop |
| N8.10 | 2,5,20; 10× |

### MCQ explanations
| ID | Key | Explanation |
|---|---|---|
| M8.1 | A | FIFO serves arrival order. |
| M8.2 | B | Lowest virtual finish timestamp wins among waiting packets. |
| M8.3 | B | max(8,10)+5=15 ticks. |
| M8.4 | C | Current transmission is not preempted. |
| M8.5 | C | General avoidance target on slide 8 is left of knee. |
| M8.6 | B | More load yields less useful work during collapse. |
| M8.7 | D | min(14,9)=9 MSS. |
| M8.8 | A | +1 MSS per new ACK in slow start, not doubling each ACK. |
| M8.9 | C | min(2×4,8)=8 MSS. |
| M8.10 | B | Equality selects congestion avoidance under p.27. |
| M8.11 | D | threshold=18/2=9; cwnd=1. |
| M8.12 | A | Third duplicate ACK triggers fast retransmit. |
| M8.13 | B | Later segments generate duplicate ACKs; small windows may lack them. |
| M8.14 | C | Simplified Reno after recovery halves old cwnd. |
| M8.15 | D | 6/12=.5; 12×.875=10.5 packets in real-valued model. |
| M8.16 | A | .8×5+.2×10=6. |
| M8.17 | B | At or above maximum, drop. |
| M8.18 | C | 1000²/8000=125 B. |

### True/False explanations
| ID | Key | Justification |
|---|---|---|
| T8.1 | False | FIFO does not discriminate by flow. |
| T8.2 | True | Minimum virtual finish timestamp determines next queued packet. |
| T8.3 | False | Receiver buffer vs network bottleneck. |
| T8.4 | True | One MSS per ACK yields approximate doubling per RTT. |
| T8.5 | True | The combined timeout pseudocode resets cwnd to one. |
| T8.6 | False | Packet reordering can generate duplicate ACKs too. |
| T8.7 | False | Exactly 50% is in multiplicative decrease case. |
| T8.8 | True | RED supplies early probabilistic congestion feedback. |

### Last-minute formula sheet
| Topic | Formula / trigger |
|---|---|
| FQ | Fi=max(Fi−1,Ai)+Pi |
| Normalized delay | 1/(1−ρ), ρ<1 |
| Flow + congestion | MaxWindow=min(CongestionWindow,AdvertisedWindow) |
| EffectiveWindow | MaxWindow−(LastByteSent−LastByteAcked) |
| Slow start | +1 MSS per new ACK; approximately ×2/RTT |
| CA | +MSS²/cwnd bytes per ACK; approximately +1 MSS/RTT |
| Timeout | ssthresh=old_cwnd/2; cwnd=1 MSS |
| Fast retransmit | 3 duplicate ACKs |
| Simplified Reno recovery | cwnd=old_cwnd/2 after recovery |
| DECbit | marks<50%: +1; marks≥50%: ×0.875 |
| RED | AvgLen=(1−Weight)AvgLen+Weight*SampleLen |
| RED probability | TempP=MaxP*(AvgLen−MinThreshold)/(MaxThreshold−MinThreshold); P=TempP/(1−count*TempP) |

### Revision checklist
- [ ] I can distinguish flow control, congestion control, congestion avoidance.
- [ ] I can draw knee/cliff and the AIMD sawtooth.
- [ ] I can compute per-ACK and per-RTT cwnd changes without mixing conventions.
- [ ] I can solve timeout and fast recovery numericals.
- [ ] I can compute FQ timestamps, DECbit and RED probabilities.
- [ ] I can write slide 27 pseudocode from memory.

**Sources:** Lecture_9_Resource_Allocation_and_Congestion Control.pdf pp.1–47; Lecture_8_TCP_SlidingWindows.pdf pp.17–18. Supplementary definitions and model conventions are explicitly indicated above. The marks are practice allocations, not instructor-issued marks.
