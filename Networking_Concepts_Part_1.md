# Networking Concepts (IT514) — Practice Workbook

## Part 1 of 10: Switching, Network Delays, RTT and Bandwidth-Delay Product

**Institute:** IIIT Allahabad | **Program:** M.Tech, Semester 1  
**PYQ relevance:** Q1 (2 marks) + Q6 (4 marks) = 6/40 marks (15%)  
**Contents:** 10 numericals, 18 MCQs, 8 True/False statements, 6 descriptive questions, 3 derivations, complete solutions and revision sheet.

### Lecture sources

- L1 — Introduction to CN, p. 7.
- L3 — Data Link Layer Part 1, pp. 3–10 (network performance and worked WAN-to-LAN example).
- L4 — Data Link Layer Part 2, pp. 8–10 (window size and link utilization).
- L5 — Network Layer Part 1, p. 4 (packet switching and store-and-forward).
- L7 — Transport Layer, p. 21 (RTT and adaptive timeout).

Supplementary explanations or formulas not explicitly developed in the slides are marked **[Beyond notes]**. All practice questions use new values and scenarios. Decimal bandwidth units are used; assume no extra headers or unspecified delays unless stated.

---

# A. Concepts and formula recap

## A1.1 Packet switching vs circuit switching

L1 p. 7 introduces packet switching using the postal-service analogy and circuit switching using the telephone-service analogy. Packet-switched networks can offer both connectionless and connection-oriented services.

**[Beyond notes — elaboration of the brief L1 definitions]**

| Parameter | Circuit switching | Packet switching |
|---|---|---|
| Resource allocation | Reserved | Shared dynamically |
| Connection setup | Required | Not necessarily required |
| Bandwidth | Reserved for connection | Shared among users |
| Queueing delay | Generally absent within an established circuit | Possible |
| Delay | More predictable after setup | Variable |
| Resource utilization | Inefficient for idle connections | Efficient for bursty traffic |
| Data transmission | Continuous stream | Individual packets |
| Example | Traditional telephone network | Internet |
| Best suited for | Predictable, continuous traffic | Bursty data traffic |

```text
Circuit switching: dedicated path
S ===== R1 ===== R2 ===== D

Packet switching: shared links; packets may take different routes
      R1 ---- R2
     /          \
    S            D
     \          /
      R3 ---- R4
```

## A1.2 Store-and-forward mechanism

An intermediate router receives the complete packet before transmitting it onto the next link. L5 p. 4 identifies three packet-switching problems:

| Problem | Meaning |
|---|---|
| Forwarding | Directing an incoming packet to the correct output interface |
| Routing | Determining the correct output interface/path |
| Contention | Buffering packets competing for the same resources |

```text
Sender ---- packet ----> Router ---- packet ----> Receiver
                         Receive all bits first
                         before forwarding
```

Transmission delay is incurred on each link for a single packet.

## A1.3 Four components of network delay

Source: L3-DLL pp. 4–6.

### Propagation delay

Time required for a signal to travel from one end of the medium to the other.

$$T_{prop}=\frac{\text{Distance}}{\text{Propagation speed}}$$

Depends on distance and signal speed, not packet size or bandwidth under this model.

### Transmission delay

Time required to place all bits of a packet onto the medium.

$$T_{trans}=\frac{\text{Packet size in bits}}{\text{Bandwidth in bps}}$$

Depends on packet size and bandwidth, not the length of the link.

### Queueing delay

Time spent waiting in a queue before transmission. If $n$ equal-sized packets are ahead and none has started transmission, with no additional service gaps (L3-DLL p. 10 example):

$$T_{queu}=nT_{trans}$$

### Processing delay

Time required by a host or router to process the packet. Examples include header examination, error checking and selecting the output interface.

### Total delay — lecture formula

$$\boxed{L=T_{prop}+T_{trans}+T_{queu}+T_{proc}}$$

| Delay | Depends primarily on |
|---|---|
| Propagation | Distance and signal speed |
| Transmission | Packet size and bandwidth |
| Queueing | Traffic and packets waiting |
| Processing | Hardware and processing requirements |

## A1.4 Bandwidth vs throughput

L3-DLL p. 3 states:

$$\text{Bandwidth}\geq\text{Throughput}$$

Bandwidth represents the link's data-rate capacity in this context. Throughput is the actual measured data-transfer rate. For example, a 100 Mbps link delivering data at 70 Mbps has a throughput of 70 Mbps.

## A1.5 Round-trip time (RTT)

RTT is the time taken for a message to travel to its destination and for the corresponding response to return. L4 uses RTT in sender-window calculations; L7 p. 21 discusses variable RTT and adaptive timeout estimation.

**[Beyond notes — simplified derivation]**

For symmetric propagation with other delays negligible:

$$RTT=2T_{prop}$$

For an exchange including transmission and processing delays:

$$RTT=L_{forward}+L_{return}$$

Do not simply double the forward delay when data and ACK sizes differ.

## A1.6 Bandwidth-delay product (BDP)

L4 p. 10 provides the sender window formula:

$$\boxed{SWS=\frac{\text{Link Capacity}\times RTT}{\text{Frame Size}}}$$

**[Beyond notes — terminology and interpretation]**

$$BDP=\text{Bandwidth}\times\text{Delay}$$

- Bandwidth × one-way propagation delay: amount of data physically in flight on a link at full rate.
- Bandwidth × RTT: amount of outstanding data associated with an RTT-based transmission window under the simplified model.
- Use consistent units: bandwidth in bps, delay in seconds, frame size in bits. BDP is then in bits.

## A1.7 Messaging overhead fraction

**[Beyond notes — derived from the PYQ processing-overhead model]**

$$T_{overhead}=T_{proc(sender)}+T_{proc(receiver)}$$

With negligible queueing:

$$T_{total}=T_{overhead}+T_{trans}+T_{prop}$$

$$\boxed{\text{Overhead fraction}=\frac{T_{overhead}}{T_{total}}}$$

$$\boxed{\text{Overhead percentage}=\frac{T_{overhead}}{T_{total}}\times100}$$

## A1.8 Unit conversion sheet

| Unit | Equivalent |
|---|---|
| 1 byte | 8 bits |
| 1 kbps | 10³ bps |
| 1 Mbps | 10⁶ bps |
| 1 Gbps | 10⁹ bps |
| 1 km | 1000 m |
| 1 second | 1000 ms |
| 1 second | 10⁶ µs |
| 1 second | 10⁹ ns |
| 1 ms | 1000 µs |
| 1 µs | 1000 ns |
| 10 cm/ns | 10⁸ m/s = 100 m/µs |

Propagation speeds from L3-DLL p. 5:

| Medium | Speed |
|---|---|
| Vacuum | 3 × 10⁸ m/s |
| Cable | 2.3 × 10⁸ m/s |
| Optical fibre | 2 × 10⁸ m/s |

Always use the speed specified in the question if it differs from the lecture values.

**Fast shortcuts:**

$$T_{trans}(\mu s)=\frac{\text{Packet size in bits}}{\text{Bandwidth in Mbps}}$$

$$T_{prop}(\mu s)=\frac{\text{Distance in metres}}{\text{Speed in metres per microsecond}}$$

At 2 × 10⁸ m/s, a signal travels 200 m per microsecond.

---

# B. Numerical practice questions

Attempt these before checking Section G.

## N1.1 — Propagation delay (Easy, 1 mark)

Two hosts are connected by a 600-metre optical fibre. Propagation speed is 2 × 10⁸ m/s. Calculate propagation delay in microseconds.

## N1.2 — Transmission delay (Easy, 1 mark)

A host transmits a 1500-byte packet over a 20 Mbps link. Calculate transmission delay.

## N1.3 — All four delay components (Medium, 2 marks)

A 1200-byte packet travels over an 80 Mbps link of length 2 km. Propagation speed is 2 × 10⁸ m/s, queueing delay is 15 µs and total processing delay is 25 µs. Calculate total delay.

## N1.4 — WAN-to-LAN store-and-forward (PYQ-level, 4 marks)

```text
A ---- 40 Mbps ---- B ---- 40 Mbps ---- C ---- 12 Mbps ---- D
         3 km                 3 km                300 m
                                       Queue: 2 packets
```

Edge list: (A,B,40 Mbps,3 km), (B,C,40 Mbps,3 km), (C,D,12 Mbps,300 m).

Packet size = 1200 bytes; propagation speed = 200 m/µs on all links. Two equal-sized packets are waiting at C to be transmitted on the LAN; neither has started transmission. Ignore processing delay and additional service gaps.

1. Delay from A to C. (1 mark)
2. Queueing delay at C. (1 mark)
3. Transmission and propagation delay from C to D. (1 mark)
4. Total delay from A to D. (1 mark)

## N1.5 — Local network messaging overhead (PYQ-level, 4 marks)

An OS needs 40 µs to process an outgoing packet and 60 µs for an incoming packet. Two hosts communicate over a 200 Mbps Ethernet link of length 200 m. Propagation speed is 10 cm/ns. A message of 800 bytes is sent.

Calculate (a) propagation delay, (b) transmission delay, (c) total application-to-application delay, (d) overhead fraction and percentage. Each subpart is worth 1 mark.

## N1.6 — Long-distance optical fibre (PYQ-level, 3 marks)

Two hosts are connected by a 12,000 km fibre operating at 40 Gbps. Message size = 20,000 bytes, propagation speed = 2 × 10⁸ m/s, sender processing = 40 µs, receiver processing = 40 µs. No fragmentation.

Calculate total delivery time and overhead percentage. Identify the dominant delay component.

## N1.7 — RTT with different data and ACK sizes (Medium, 3 marks)

**[Beyond notes — RTT derivation]**

A sender transmits a 1000-byte data packet and receives a 40-byte ACK. Both directions have bandwidth 10 Mbps, distance 100 km, propagation speed 2 × 10⁸ m/s. Total processing delay for the exchange is 40 µs. ACK is sent after complete packet reception. Calculate RTT.

## N1.8 — BDP and window size (Medium, 3 marks)

A link has capacity 50 Mbps and RTT 24 ms. Each frame is 1500 bytes.

1. Calculate bandwidth × RTT in bits and bytes.
2. Calculate sender window size using the lecture formula.
3. Calculate physically in-flight data in one direction assuming symmetric, propagation-only RTT. **[Beyond notes — BDP interpretation]**

## N1.9 — Required bandwidth (Hard, 3 marks)

A 1250-byte packet must reach its destination within 500 µs. Distance = 30 km; propagation speed = 2 × 10⁸ m/s; total processing delay = 70 µs; queueing delay = 30 µs. Find minimum required bandwidth.

## N1.10 — Switching comparison (Hard, 4 marks)

**[Beyond notes — switching timing derivation]**

A 6000-byte message traverses two consecutive links, each 12 Mbps with 0.5 ms propagation delay.

- Circuit switching: establishment takes 3 ms; afterward bits are forwarded continuously without packet-level store-and-forward.
- Packet switching: divide message into three equal packets; use store-and-forward and pipelining.

Ignore header overhead, queueing and processing. Calculate complete delivery time for each approach and identify the faster approach.

---

# C. Multiple-choice questions

Each question has exactly one correct answer. Key and explanations are in Section I2.

**M1.1. Propagation delay primarily depends on:**
- A. Packet size and bandwidth
- B. Number of bits in the packet
- C. Distance and propagation speed
- D. Size of the router buffer

**M1.2. A 500-byte packet is transmitted over a 10 Mbps link. Transmission delay is:**
- A. 40 µs
- B. 400 µs
- C. 4 ms
- D. 500 µs

**M1.3. A link is 5 km long, with propagation speed 2 × 10⁸ m/s. Propagation delay is:**
- A. 2.5 µs
- B. 250 µs
- C. 25 µs
- D. 5 µs

**M1.4. Doubling bandwidth while other parameters remain unchanged makes transmission delay:**
- A. Half
- B. Double
- C. Four times
- D. Unchanged

**M1.5. Sender processing = 20 µs, receiver processing = 30 µs, transmission = 100 µs and propagation = 50 µs. Processing overhead percentage is:** [Beyond notes — PYQ model]
- A. 10%
- B. 15%
- C. 50%
- D. 25%

**M1.6. A packet travels through four consecutive nodes, including source and destination. How many links does it traverse?**
- A. 4
- B. 3
- C. 2
- D. 5

**M1.7. A 1000-byte packet is transmitted over an 8 Mbps link. Transmission delay is:**
- A. 8 ms
- B. 125 µs
- C. 1 ms
- D. 100 µs

**M1.8. Link bandwidth is 10 Mbps and RTT is 20 ms. What is bandwidth × RTT in bytes?**
- A. 2000 bytes
- B. 200,000 bytes
- C. 20,000 bytes
- D. 25,000 bytes

**M1.9. Which switching technique reserves resources before data transfer?** [Beyond notes — elaboration]
- A. Datagram packet switching
- B. Circuit switching
- C. Best-effort forwarding
- D. Connectionless packet switching

**M1.10. Which delay is most directly affected by traffic arriving at an already busy output interface?**
- A. Propagation
- B. Transmission
- C. Queueing
- D. Signal propagation speed

**M1.11. Three equal-sized packets are waiting ahead of a new packet. Each needs 200 µs to transmit, and none has started. Queueing delay of the new packet is:**
- A. 600 µs
- B. 200 µs
- C. 800 µs
- D. 400 µs

**M1.12. When ACK and data-packet sizes differ significantly, RTT is best calculated as:** [Beyond notes — derivation]
- A. Twice the data transmission delay
- B. Twice the forward total delay in every case
- C. Only propagation delay
- D. Forward delay plus return delay

**M1.13. An application transfers data at 80 Mbps over a 100 Mbps link. Its throughput is:**
- A. 80 Mbps
- B. 100 Mbps
- C. 180 Mbps
- D. 20 Mbps

**M1.14. A link has capacity 200 Mbps and RTT 2 ms. Each frame is 1000 bytes. Sender window size using the lecture formula is:**
- A. 25 frames
- B. 50 frames
- C. 400 frames
- D. 200 frames

**M1.15. A propagation speed of 10 cm/ns is equivalent to:**
- A. 10⁶ m/s
- B. 10⁹ m/s
- C. 10⁸ m/s
- D. 10⁷ m/s

**M1.16. A packet traverses two store-and-forward links. Transmission delay is 50 µs per link and propagation delay 5 µs per link. Other delays are zero. Total delay is:**
- A. 55 µs
- B. 110 µs
- C. 105 µs
- D. 100 µs

**M1.17. When is fixed processing overhead most likely to represent a large fraction of total delivery time?** [Beyond notes — PYQ model]
- A. Very long intercontinental links
- B. Links with enormous propagation delays
- C. Slow links carrying very large messages
- D. Short, high-speed links carrying small messages

**M1.18. According to the lecture, a packet-switched network can provide:**
- A. Both connection-oriented and connectionless services
- B. Only connectionless services
- C. Only connection-oriented services
- D. Neither service

---

# D. True/False practice (8 × 0.5 = 4 marks)

1. **T1.1:** Doubling link bandwidth reduces its propagation delay.
2. **T1.2:** Circuit switching generally reserves resources for the duration of a connection. [Beyond notes — elaboration]
3. **T1.3:** In store-and-forward switching, an intermediate router must receive the complete packet before forwarding it.
4. **T1.4:** Increasing packet size increases its propagation delay.
5. **T1.5:** Queueing delay can be zero when the required output interface is available.
6. **T1.6:** Measured throughput must always equal link bandwidth.
7. **T1.7:** Increasing link length can increase RTT without changing transmission delay.
8. **T1.8:** Fixed processing overhead always represents the same percentage of delivery time irrespective of distance and bandwidth. [Beyond notes — PYQ model]

---

# E. Short descriptive questions and model answers

## S1.1 — Which switching technique is suitable for bursty data traffic and why? (2 marks)

**Answer:** [Beyond notes — elaboration of L1]

Packet switching is suitable for bursty data traffic because network resources are shared dynamically among users.

- Dedicated bandwidth reservation is unnecessary.
- Idle users do not unnecessarily occupy capacity.
- Statistical sharing improves network utilization.
- Packets may, however, experience variable queueing delays.

Circuit switching is more suitable for continuous traffic requiring predictable bandwidth and delay.

## S1.2 — Explain the four components of end-to-end delay. (4 marks)

**Answer:** End-to-end delay is the total time required to deliver data from source to destination.

- **Propagation delay:** Time for a signal to travel through the medium, $T_{prop}=d/v$.
- **Transmission delay:** Time to place all bits on the medium, $T_{trans}=\text{Bits}/\text{Bandwidth}$.
- **Queueing delay:** Time spent waiting for transmission.
- **Processing delay:** Time required to process a packet at a host or router.

$$L=T_{prop}+T_{trans}+T_{queu}+T_{proc}$$

## S1.3 — Differentiate transmission delay and propagation delay. (2 marks)

| Transmission delay | Propagation delay |
|---|---|
| Time to transmit all packet bits | Time for signal to travel through a medium |
| Depends on size and bandwidth | Depends on distance and signal speed |
| Decreases as bandwidth increases | Independent of bandwidth in given model |
| $T_{trans}=\text{Bits}/\text{Bandwidth}$ | $T_{prop}=d/v$ |

## S1.4 — Explain forwarding, routing and contention. (3 marks)

The network layer uses store-and-forward packet switching.

- **Forwarding:** Direct an incoming packet to the appropriate output interface.
- **Routing:** Determine the appropriate output interface or path to a destination.
- **Contention:** Manage packets competing for the same output interface using buffers and queues.

Routing determines forwarding information; forwarding applies it to individual packets.

## S1.5 — Why is fixed processing overhead more significant on a short, high-speed LAN than on a long-distance WAN? (2 marks)

**Answer:** [Beyond notes — PYQ explanation]

$$T_{total}=T_{proc}+T_{trans}+T_{prop}$$

Short, high-speed LANs have small propagation and transmission delays, so fixed processing can represent a large fraction of total delay. Long-distance WANs generally have much larger propagation delay, reducing the relative contribution of fixed processing overhead.

## S1.6 — Explain the significance of bandwidth-delay product. (3 marks)

**Answer:** [Beyond notes — terminology; window formula from L4]

Bandwidth-delay product measures the amount of data associated with link bandwidth over a delay interval.

$$BDP=\text{Bandwidth}\times\text{Delay}$$

For an RTT-based window:

$$SWS=\frac{\text{Link Capacity}\times RTT}{\text{Frame Size}}$$

An appropriate sender window allows multiple unacknowledged frames to remain outstanding, improving link utilization and keeping the pipe full.

---

# F. Important derivations

## F1.1 — Single packet across multiple store-and-forward links

Based on the solved example in L3-DLL pp. 9–10. For $n$ identical links with no processing or queueing:

$$T_{link}=T_{trans}+T_{prop}$$

Every router receives the complete packet before forwarding. Therefore:

$$\boxed{T_{total}=n(T_{trans}+T_{prop})}$$

For $n$ consecutive nodes there are $n-1$ links.

## F1.2 — Multiple packets with pipelining

**[Beyond notes — derived from store-and-forward]**

Assume $n$ identical links, $k$ equal packets, identical transmission time per link, pipelining, and zero processing or queueing delay.

```text
Ignoring propagation for illustration:
Time slot:    1    2    3    4
Link 1:      P1   P2   P3    -
Link 2:       -   P1   P2   P3
```

The first packet takes $nT_{trans}+nT_{prop}$; each subsequent packet adds one transmission interval. Thus:

$$\boxed{T_{total}=(n+k-1)T_{trans}+nT_{prop}}$$

Use only under the stated assumptions.

## F1.3 — Messaging overhead fraction

**[Beyond notes — PYQ model]**

$$T_{overhead}=T_{proc(sender)}+T_{proc(receiver)}$$

$$T_{total}=T_{overhead}+T_{trans}+T_{prop}+T_{queu}$$

$$\boxed{\text{Overhead fraction}=\frac{T_{overhead}}{T_{overhead}+T_{trans}+T_{prop}+T_{queu}}}$$

Multiply by 100 for percentage.

---

# G. Complete numerical solutions

## N1.1 — Solution

$$T_{prop}=\frac{600}{2\times10^8}=3\times10^{-6}\text{ s}$$

**Final answer: 3 µs.**

## N1.2 — Solution

Packet size = 1500 × 8 = 12,000 bits.

$$T_{trans}=\frac{12000}{20\times10^6}=0.0006\text{ s}$$

**Final answer: 600 µs = 0.6 ms.**

## N1.3 — Solution

$$T_{trans}=\frac{1200\times8}{80\times10^6}=120\ \mu s$$

$$T_{prop}=\frac{2000}{2\times10^8}=10\ \mu s$$

| Component | Delay |
|---|---:|
| Transmission | 120 µs |
| Propagation | 10 µs |
| Queueing | 15 µs |
| Processing | 25 µs |
| Total | 170 µs |

**Final answer: 170 µs.**

## N1.4 — Solution

1. WAN transmission per link: $9600/40=240$ µs.
2. WAN propagation per link: $3000/200=15$ µs.
3. A to C (two links): $2(240+15)=510$ µs.
4. LAN transmission: $9600/12=800$ µs.
5. Queueing at C: $2\times800=1600$ µs.
6. LAN propagation: $300/200=1.5$ µs. LAN transmission + propagation = 801.5 µs.
7. Total: $510+1600+800+1.5=2911.5$ µs.

**Final answers:** A to C = 510 µs; queueing = 1600 µs; LAN delay excluding queue = 801.5 µs; total = **2.9115 ms**.

Common mistake: counting the queued packets but forgetting to transmit the current packet.

## N1.5 — Solution

1. Convert propagation speed: $10\text{ cm/ns}=0.1/10^{-9}=10^8$ m/s.
2. Propagation: $200/10^8=2$ µs.
3. Transmission: $(800\times8)/(200\times10^6)=32$ µs.
4. Processing overhead: $40+60=100$ µs.
5. Total: $100+32+2=134$ µs.
6. Overhead fraction: $100/134=0.7462687$. Percentage = 74.6269%.

**Final answers:** Propagation = 2 µs; transmission = 32 µs; total = **134 µs**; overhead fraction = **0.7463**, or **74.63%**.

## N1.6 — Solution

1. Distance = 12,000 × 1000 = 12,000,000 m.
2. Propagation: $(12\times10^6)/(2\times10^8)=0.06$ s = 60 ms = 60,000 µs.
3. Transmission: $(20000\times8)/(40\times10^9)=4$ µs.
4. Processing overhead: $40+40=80$ µs.
5. Total: $60000+4+80=60084$ µs.
6. Overhead percentage: $(80/60084)\times100=0.13315\%$ (rounded).

**Final answer: 60.084 ms; overhead 0.13315%; propagation delay dominates.**

Compare N1.5 and N1.6: LAN processing contributes about 74.63%, whereas long-distance fibre processing contributes only 0.13315%, despite comparable fixed processing times.

## N1.7 — Solution

Data transmission: $(1000\times8)/(10\times10^6)=800$ µs.

ACK transmission: $(40\times8)/(10\times10^6)=32$ µs.

One-way propagation: $100000/(2\times10^8)=500$ µs.

$$RTT=800+32+2(500)+40=1872\ \mu s$$

**Final answer: 1.872 ms.**

## N1.8 — Solution

Convert RTT: 24 ms = 0.024 s.

$$50\times10^6\times0.024=1200000\text{ bits}$$

Bytes: $1200000/8=150000$ bytes = 150 kB.

$$SWS=150000/1500=100\text{ frames}$$

One-way propagation delay = 24/2 = 12 ms.

$$BDP_{one-way}=50\times10^6\times0.012=600000\text{ bits}$$

One-way BDP = 600000/8 = 75000 bytes = 75 kB.

**Final answers: 1.2 million bits = 150 kB; SWS = 100 frames; one-way BDP = 75 kB.**

## N1.9 — Solution

Propagation: $30000/(2\times10^8)=150$ µs.

Maximum transmission time: $500-150-70-30=250$ µs.

$$\text{Bandwidth}=\frac{1250\times8}{250\times10^{-6}}=40\times10^6\text{ bps}$$

**Final answer: minimum bandwidth = 40 Mbps.**

## N1.10 — Solution

### Circuit switching

- Transmission: $(6000\times8)/(12\times10^6)=4$ ms.
- Total propagation: $2\times0.5=1$ ms.
- Establishment: 3 ms.

$$T_{circuit}=3+4+1=8\text{ ms}$$

### Packet switching

- Packet size: $6000/3=2000$ bytes.
- Transmission per packet: $(2000\times8)/(12\times10^6)=4/3$ ms.
- Two links and three packets: four transmission intervals.

$$T_{packet}=(2+3-1)\frac{4}{3}+2(0.5)=\frac{19}{3}\text{ ms}$$

**Final answer:** Circuit = 8 ms; packet = 6.333 ms. Packet switching is faster by approximately **1.667 ms** under these assumptions.

---

# H. Manual numerical verification template

The chat version's interactive calculator is replaced by this reusable Markdown worksheet.

| Input | Your value |
|---|---|
| Packet size (bytes) | |
| Bandwidth (Mbps) | |
| Distance (m) | |
| Propagation speed (m/µs) | |
| Sender processing (µs) | |
| Receiver processing (µs) | |
| Queueing delay (µs) | |

1. Transmission (µs) = packet bytes × 8 / bandwidth in Mbps.
2. Propagation (µs) = distance / propagation speed in m/µs.
3. Processing (µs) = sender processing + receiver processing.
4. Total (µs) = transmission + propagation + processing + queueing.
5. Overhead (%) = processing / total × 100.

---

# I. Answer keys

## I1. Numerical final answer sheet

| Question | Difficulty | Marks | Final answer |
|---|---|---:|---|
| N1.1 | Easy | 1 | 3 µs |
| N1.2 | Easy | 1 | 600 µs |
| N1.3 | Medium | 2 | 170 µs |
| N1.4 | PYQ-level | 4 | 2911.5 µs |
| N1.5 | PYQ-level | 4 | 134 µs; 74.63% overhead |
| N1.6 | PYQ-level | 3 | 60.084 ms; 0.13315% overhead |
| N1.7 | Medium | 3 | 1.872 ms |
| N1.8 | Medium | 3 | 150 kB; 100 frames; 75 kB |
| N1.9 | Hard | 3 | 40 Mbps |
| N1.10 | Hard | 4 | Circuit 8 ms; packet 6.333 ms |
| **Total** | | **28** | |

## I2. MCQ answers with explanations

| Question | Answer | Explanation |
|---|---|---|
| M1.1 | C | Propagation delay = distance / signal speed. |
| M1.2 | B | 500 × 8 / 10 = 400 µs. |
| M1.3 | C | 5000 / 200 = 25 µs. |
| M1.4 | A | Transmission delay is inversely proportional to bandwidth. |
| M1.5 | D | Processing = 50 µs; total = 200 µs; fraction = 25%. |
| M1.6 | B | Four consecutive nodes have three connecting links. |
| M1.7 | C | 8000 / 8 Mbps = 1 ms. |
| M1.8 | D | 10⁷ × 0.02 / 8 = 25,000 bytes. |
| M1.9 | B | Circuit switching reserves resources before transfer. |
| M1.10 | C | Busy interfaces cause packets to wait in buffers. |
| M1.11 | A | 3 × 200 = 600 µs. |
| M1.12 | D | Data and ACK sizes produce different transmission delays. |
| M1.13 | A | Throughput is the actual measured rate. |
| M1.14 | B | 200 × 10⁶ × 0.002 / 8000 = 50 frames. |
| M1.15 | C | 0.1 / 10⁻⁹ = 10⁸ m/s. |
| M1.16 | B | 2 × (50 + 5) = 110 µs. |
| M1.17 | D | Smaller transmission and propagation delays increase relative processing share. |
| M1.18 | A | L1 explicitly states both services can be provided. |

## I3. True/False answers with justifications

| Question | Answer | Justification |
|---|---|---|
| T1.1 | False | Bandwidth affects transmission, not propagation delay. |
| T1.2 | True | Circuit switching reserves resources during setup. |
| T1.3 | True | Complete reception precedes forwarding. |
| T1.4 | False | Packet size affects transmission delay. |
| T1.5 | True | An available output interface can transmit without waiting. |
| T1.6 | False | Actual throughput can be lower than bandwidth. |
| T1.7 | True | Distance affects propagation, not transmission delay. |
| T1.8 | False | Overhead percentage changes when other delays change. |

---

# J. Final revision sheet

| Concept | Formula |
|---|---|
| Propagation delay | $T_{prop}=d/v$ |
| Transmission delay | $T_{trans}=\text{Bits}/\text{Bandwidth}$ |
| Total delay | $L=T_{prop}+T_{trans}+T_{queu}+T_{proc}$ |
| Queueing delay | $T_{queu}=nT_{trans}$ (equal-frame assumptions) |
| RTT | $L_{forward}+L_{return}$ [Beyond notes — derivation] |
| Sender window | $SWS=(\text{Capacity}\times RTT)/\text{Frame Size}$ |
| Overhead fraction | $T_{overhead}/T_{total}$ [Beyond notes — PYQ model] |

## Completion checklist

- [ ] Differentiate transmission and propagation delay.
- [ ] Convert all time and bandwidth units correctly.
- [ ] Calculate total delay across multiple routers.
- [ ] Calculate queueing delay.
- [ ] Solve LAN and WAN overhead-fraction numericals.
- [ ] Calculate RTT with different data and ACK sizes.
- [ ] Calculate BDP and sender window size.
- [ ] Compare circuit and packet switching in a 2-mark answer.

**Highest-priority numericals:** N1.4, N1.5, N1.6 and N1.8.

**Part 1 complete.** Next: Part 2 — Physical Layer (Nyquist, Shannon, SNR, baud rate, signal levels and encoding).
