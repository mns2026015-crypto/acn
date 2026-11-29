# Networking Concepts (IT514) — Practice Workbook
## Part 6 of 10: Transport Layer (UDP and TCP)

**IIIT Allahabad | M.Tech | End-sem preparation**

**Primary source:** `LEcture_7_Transport_Layer.pdf`, 26 slides. Supporting sources: L3-DLL pp.31–35 (one's complement checksum), L5 pp.7–12 (IPv4), L8 pp.10–16 (flow control). Page numbers refer to PDF pages. PYQ Q2(c,h), Q4(a), Q5 are particularly relevant. TCP header and sequence arithmetic are must-do topics. All questions below are new. Answers are collected at the end, after the practice sections. [Beyond notes] marks elaborations not explicitly given by the slides; it does not mean these are unimportant.

---
# A. Concept and formula recap

## A6.1 Transport service and UDP (L7 pp.2–4)

The transport layer provides communication between application processes at end hosts. L7 p.2 depicts HTTP, HTTPS, FTP and SMTP above TCP, DNS above UDP. The diagram is illustrative rather than an exclusive assignment: DNS can also use TCP [Beyond notes].

UDP provides message delivery between processes. The OS fills the source port; the destination port identifies the endpoint's delivery queue. Its header contains Source Port, Destination Port, Length and Checksum. [Beyond notes] Each field is 16 bits, so header size is 8 bytes. UDP Length includes header and data. UDP is connectionless and does not itself guarantee delivery, ordering or duplicate suppression. It preserves datagram boundaries. No connection setup, retransmission, flow-control or congestion-control mechanism is built into basic UDP.

| Property | UDP | TCP |
|---|---|---|
| Abstraction | Message/datagram | Byte-stream |
| Reliability | Not guaranteed [Beyond notes] | Reliable and ordered delivery |
| Setup | Connectionless [Beyond notes] | Connection-oriented |
| Flow/congestion control | Not inherent [Beyond notes] | Both |
| Header | 8 bytes [Beyond notes] | 20–60 bytes [Beyond notes] |

## A6.2 UDP checksum (L7 p.4; L3-DLL pp.31–35)

Goal: detect flipped bits and other corruption. The pseudo-header comes from IP information and is included in the checksum, not transmitted again as a separate UDP header.

IPv4 pseudo-header: Source Address (32 bits), Destination Address (32 bits), zero (8 bits), Protocol (8 bits; UDP = 17 decimal = 0x11), UDP Length (16 bits). UDP header: source port, destination port, length, checksum. Then application data and zero padding if needed to make the checksum input an even number of bytes. The pad is for calculation, not part of UDP Length [Beyond notes].

Sender (L3-DLL notation):
1. Split the checksum input into 16-bit words (network byte order [Beyond notes]). Set checksum field to zero.
2. Sum all words with one's complement arithmetic. Fold carry out of the high bit back into the low 16 bits until no carry remains.
3. Complement the result. Insert in checksum field. [Beyond notes] In UDP a calculated zero is transmitted as all ones; IPv4 UDP checksum field zero indicates no checksum.
4. Receiver sums the same input including checksum; complementing all-ones sum yields all zeros, so accept. A nonzero complement indicates error; zero does not prove absence of every possible error.

Hexadecimal shortcut [Beyond notes — equivalent implementation]: `sum = (sum & 0xffff) + (sum >> 16)` repeatedly, then `checksum = (~sum) & 0xffff`.

## A6.3 TCP communication model (L7 pp.5–7)

TCP is connection-oriented, reliable, ordered, point-to-point, byte-stream, full duplex, flow controlled and congestion controlled. Implemented entirely at end hosts. Sending application writes bytes into send buffer; TCP groups bytes into segments. Receiving TCP places bytes into receive buffer; application reads bytes. One application write does not necessarily equal one TCP segment [Beyond notes].

Flow control prevents sender from overrunning receiver; congestion control prevents sender from overrunning network. Part 7 covers windows and Part 8 covers congestion algorithms.

## A6.4 TCP header (L7 pp.8–9,17)

```
| Source port (16)          | Destination port (16) |
|                 Sequence number (32)              |
|                 Acknowledgement (32)              |
| HdrLen | reserved | flags | Advertised window     |
| Checksum (16)             | Urgent pointer (16)   |
| Options + padding (if any)                         |
| Data                                               |
```

[Beyond notes] Field sizes beyond the diagram, HdrLen in 32-bit words, header size = 4 × HdrLen bytes. Valid HdrLen 5–15, minimum 20 bytes, maximum 60 bytes. Window field is 16 bits before scaling (scaling is outside this lecture). Connection identity is the four-tuple `(SrcPort, SrcIPAddr, DstPort, DstIPAddr)` (p.9); a server can have multiple connections on the same local port when the four-tuples differ. TCP checksum covers pseudo-header + TCP header + data.

| Field | Purpose |
|---|---|
| SequenceNum | Position of first data byte in byte-stream (SYN is special) |
| Acknowledgement | Next expected byte [Beyond notes — detailed convention] |
| AdvertisedWindow | Receiver's available flow-control capacity |
| HdrLen | Length of TCP header in words [Beyond notes] |
| Checksum | Detect transmission corruption |
| Urgent pointer | Indicates urgent-data boundary when URG is set [Beyond notes] |

The slides list flags and explicitly ask students to read their meanings from the book. Therefore the following are **[Beyond notes]**, except SYN/ACK/FIN behavior shown in the handshake/close diagrams:

| Flag | Meaning |
|---|---|
| SYN | Synchronize sequence numbers during connection establishment |
| ACK | Acknowledgement field valid |
| FIN | Sender has no more bytes to send |
| RESET (RST) | Reset/abort connection |
| PUSH (PSH) | Request prompt delivery of data to application |
| URG | Urgent pointer field meaningful |

## A6.5 Sequence space and cumulative ACKs (L7 pp.10,17)

Every byte is numbered, with 32-bit sequence numbers that wrap around. SequenceNum indicates where a segment fits in byte-stream. The handshake diagram shows SYN consumes one sequence number. [Beyond notes] FIN also consumes one; a pure ACK consumes none. For a segment beginning at SEQ = S and containing B data bytes, absent SYN/FIN, next SEQ = S + B (mod 2^32). If SYN/FIN present, add one for each. Last data byte = S+B−1 for data-only segments. When all preceding bytes are received, cumulative ACK = next expected byte. Out-of-order reception does not advance the cumulative ACK past a gap.

Do not add TCP header bytes to SEQ. ACK in an outgoing segment acknowledges the **opposite** byte stream. Two directions have independent ISNs. An ISN identifies the SYN; first ordinary data byte is ISN+1. Explicitly state whether SEQ in a question denotes SYN or first data byte. [Beyond notes] With a constant payload rate R bits/s, wrap time = 2^32 × 8 / R seconds (ignoring headers and control flags).

## A6.6 Connection setup (L7 pp.10–13)

```
Active opener (A)                     Passive listener (B)
CLOSED                                 LISTEN
SYN_SENT  ---- SYN, SEQ=x -----------> SYN_RCVD
          <--- SYN+ACK, SEQ=y, ACK=x+1
ESTABLISHED -- ACK, SEQ=x+1, ACK=y+1 -> ESTABLISHED
```

Handshake opens both directions and synchronizes independent initial sequence numbers. Third ACK may carry data as shown in slides. FSM includes CLOSED, LISTEN, SYN_SENT, SYN_RCVD, ESTABLISHED. Connection establishment is distinct from application-level authentication [Beyond notes].

## A6.7 Connection teardown and TIME_WAIT (L7 pp.12,14–16)

TCP provides symmetric close: both directions shut down independently and pending data is delivered during orderly release.

```
A (active closer)                      B (passive closer)
ESTABLISHED                            ESTABLISHED
FIN_WAIT_1 ----- FIN ----------------> CLOSE_WAIT
FIN_WAIT_2 <---- ACK ----------------- CLOSE_WAIT
           <---- FIN ----------------- LAST_ACK
TIME_WAIT  ----- ACK ----------------> CLOSED
CLOSED after 2MSL
```

If both sides close concurrently the FSM may pass through CLOSING (p.12). TIME_WAIT lasts 2 × MSL, allows retransmission of final ACK if the peer retransmits FIN and avoids old segments interfering with a subsequent connection. Slide p.16 uses MSL = 60 seconds, hence TIME_WAIT = 120 seconds in that example; actual implementation settings can differ [Beyond notes].

## A6.8 MSS (L7 p.18)

Maximum Segment Size is the largest chunk of TCP data sent between TCPs; excludes TCP header. Lecture states default 536 bytes (IPv4 context [Beyond notes]), announced during connection establishment, not negotiated as a single common value; each direction may have a different MSS. Affects efficiency, retransmission and congestion control.

[Beyond notes — derived from IPv4 header lengths] For IPv4 with no IP fragmentation and fixed header sizes, max data per segment = min(peer MSS, path MTU − IP header − TCP header). If all full segments except last, number of segments = ceil(message bytes / max data per segment). MSS excludes both headers; do not equate MSS to MTU.

## A6.9 Silly Window Syndrome and Nagle (L7 pp.19–20)

Silly Window Syndrome occurs when receiver advertises small window increments and sender transmits lots of small segments. Clark receiver-side solution: advertise meaningful increases of `min(MSS, RecvBuffer/2)` under the simple lecture model (assuming enough data has been read and room is available). Avoid interpreting this as sending even when no capacity exists.

Nagle (spelled Nagel on slide) is sender-side small-packet mitigation: allow only one outstanding small segment that has not yet been acknowledged. [Beyond notes] If outstanding data exists, accumulate until a full MSS is available or outstanding data is ACKed; this is the usual operational description. Delayed ACK batches acknowledgements, piggybacks on reverse traffic if possible; lecture example uses 200 ms timer if none. Actual timers differ [Beyond notes]. Nagle and delayed ACK can interact to increase latency [Beyond notes].

## A6.10 RTT and original adaptive timeout (L7 pp.21–23)

RTT varies substantially due to queueing delay. Timeout too long = underutilization; too short = wasteful retransmissions. Slide p.22: RTT consists of propagation, queueing, transmission and processing delays of exchange.

SampleRTT = measured time from segment transmission until ACK receipt. EstimatedRTT uses EWMA. **Use the lecture's x convention:**

$$EstimatedRTT_{new}=(1-x)EstimatedRTT_{old}+x\,SampleRTT$$

$$Timeout=2\,EstimatedRTT$$

Lecture examples x = 0.1 or 0.2. Larger x makes estimate more responsive to latest sample. Use same time units for every term. This is the original algorithm, not a universal modern TCP RTO rule.

## A6.11 Karn/Partridge (L7 pp.24,26)

ACK after retransmission is ambiguous: may acknowledge original transmission or retransmission. Do not sample RTT for retransmitted segment. If timeout: `RTO = 2 × RTO` (exponential backoff). Keep backed-off timeout for next packet; reuse RTT estimate after one successful unambiguous transmission. The p.24 diagrams illustrate two possible ACK origins.

## A6.12 Jacobson/Karels (L7 p.25)

Use slide equations in the given order. Here `Diff` uses the **old** EstRTT; do not recompute it after updating EstRTT.

$$Diff=SampleRTT-EstRTT_{old}$$
$$EstRTT_{new}=EstRTT_{old}+\delta\,Diff$$
$$Dev_{new}=Dev_{old}+\delta(|Diff|-Dev_{old})$$
$$TimeOut=\mu\,EstRTT_{new}+\phi\,Dev_{new}$$

Slide uses same δ for both updates, μ=1, φ=4. Deviation represents variability; it is not variance squared. Modern implementations may use different gains and timer bounds [Beyond notes]; do not substitute those for lecture equations in exam.

---
# B. Numerical questions (attempt first)

**Assumptions:** all lengths in bytes unless noted, decimal bit rates; no sequence wrap except specified; no lost data except specified; ACKs cumulative. Questions involving additional conventions are tagged [Beyond notes].

### N6.1 — Easy (2 marks): Header length and payload
A TCP segment has HdrLen=8 and 720 bytes of data. Find TCP header size, options plus padding size and total TCP segment size. [Beyond notes — header arithmetic]

### N6.2 — Easy (2 marks): Byte numbering
A data-only segment has SEQ=4200, ACK=9000, Window=3500 and 640 data bytes. Find last data byte, next SEQ and the ACK returned if all data up to this segment is received. Does its ACK=9000 affect next SEQ?

### N6.3 — PYQ-level (3 marks): SYN and handshake
Host A ISN=1500 and Host B ISN=7300. Complete the three-way handshake table (flags, SEQ, ACK), then A sends a data segment of 380 bytes. Find its first/last byte and B's cumulative ACK. Assume no payload on SYN or third handshake ACK.

### N6.4 — Medium (3 marks): Missing segment and cumulative ACK
Receiver expects byte 3000. Three data segments have (SEQ, bytes) (3000,400), (3400,400), (3800,400). They arrive in order 1,3,2; out-of-order segment is buffered. Find ACK after each arrival. [Beyond notes — cumulative ACK convention]

### N6.5 — PYQ-level (4 marks): UDP checksum including pseudo-header
IPv4 source 192.0.2.1, destination 198.51.100.2; UDP source port 1234, destination port 53; data hex `AB CD EF`. Use protocol=17. Compute UDP length, padded data words, one's complement checksum and receiver verification. [Beyond notes — full worked construction from L7 p.4 and L3]

### N6.6 — Medium (3 marks): MSS and segmentation
Peer announces MSS=1400. Path MTU=1280, IPv4 header=20, TCP header=32. A sends 3800 bytes in maximal segments except last. Find max data per segment, number of segments, last payload and total bytes at IP layer across segments. [Beyond notes — MTU arithmetic]

### N6.7 — Medium (3 marks): Sequence-number wrap
TCP sends payload at constant 100 Mbps. Ignore headers and SYN/FIN. Find time to exhaust 32-bit sequence space once. Also find next SEQ for segment starting at 4294967200 with 200 bytes. [Beyond notes — modular calculation]

### N6.8 — PYQ-level (3 marks): EWMA
Initial EstimatedRTT=100 ms, x=0.2. Three successive unambiguous SampleRTTs are 140, 80 and 120 ms. Show EstimatedRTT and Timeout after every sample using p.23.

### N6.9 — Medium (3 marks): Karn and backoff
Original RTO=150 ms, EstimatedRTT=75 ms. A segment is retransmitted twice after timeouts. The ACK arrives after second retransmission. Find both new RTOs, whether RTT estimator changes, and timeout used for next fresh transmission. Next fresh transmission is ACKed without retransmission with SampleRTT=95 ms; assume x=0.2 and resume original p.23 calculation after that success. Find new EstimatedRTT and Timeout.

### N6.10 — Hard (4 marks): Jacobson/Karels
Initial EstRTT=100 ms, Dev=20 ms, δ=0.25, μ=1, φ=4. Samples are 140, 80, 120 ms. Show Diff, updated EstRTT, Dev and TimeOut in a table for each sample.

---
# C. MCQs (one answer each)

### M6.1. Which transport abstraction is offered by TCP?

- A. Bit stream only
- B. Byte-stream
- C. Independent messages
- D. IP packets

### M6.2. UDP destination port identifies:

- A. Physical interface
- B. IP route
- C. Endpoint delivery queue
- D. Congestion window

### M6.3. Which field is included in the UDP IPv4 pseudo-header?

- A. TTL
- B. MAC source
- C. IP destination address
- D. IPv4 header checksum

### M6.4. HdrLen=9 gives TCP header size: [Beyond notes]

- A. 9 B
- B. 36 B
- C. 40 B
- D. 72 B

### M6.5. Data-only SEQ=800, payload=250 B. Next SEQ?

- A. 1049
- B. 1050
- C. 1051
- D. 800

### M6.6. A SYN uses SEQ=780. What ACK acknowledges it?

- A. 779
- B. 780
- C. 781
- D. 782

### M6.7. A pure ACK with no SYN, FIN or data consumes how many sequence numbers? [Beyond notes]

- A. 0
- B. 1
- C. 20
- D. 32

### M6.8. A TCP connection is identified by:

- A. Destination port alone
- B. Source IP alone
- C. MAC address pair
- D. Source/destination IP and ports

### M6.9. What is the lecture TIME_WAIT duration when MSL=60 s?

- A. 30 s
- B. 60 s
- C. 120 s
- D. 240 s

### M6.10. Which TCP state is entered after active open sends SYN?

- A. SYN_SENT
- B. LISTEN
- C. TIME_WAIT
- D. CLOSE_WAIT

### M6.11. Peer MSS=1460, path MTU=1200, both IP and TCP headers 20 B. Max TCP payload? [Beyond notes]

- A. 1460 B
- B. 1200 B
- C. 1180 B
- D. 1160 B

### M6.12. RecvBuffer=2000 B, MSS=1460 B. Clark threshold?

- A. 1460 B
- B. 1000 B
- C. 2000 B
- D. 3460 B

### M6.13. Nagle algorithm primarily addresses:

- A. Small outgoing segments
- B. IP fragmentation
- C. Routing loops
- D. CRC errors

### M6.14. EstimatedRTT=80 ms, SampleRTT=120 ms, x=0.1. New estimate?

- A. 84 ms
- B. 116 ms
- C. 100 ms
- D. 88 ms

### M6.15. Under original lecture algorithm, EstimatedRTT=84 ms implies Timeout:

- A. 84 ms
- B. 42 ms
- C. 168 ms
- D. 336 ms

### M6.16. Karn algorithm after ambiguous ACK for retransmitted segment:

- A. Always use first send timestamp
- B. Always use latest timestamp
- C. Average both timestamps
- D. Do not update RTT estimator

### M6.17. Initial RTO=90 ms; two timeouts under Karn yield:

- A. 180 ms
- B. 360 ms
- C. 270 ms
- D. 720 ms

### M6.18. Jacobson/Karels with EstRTT=60 ms and Dev=8 ms after update gives TimeOut:

- A. 68 ms
- B. 60 ms
- C. 92 ms
- D. 240 ms

---
# D. True/False (0.5 mark each)

**T6.1.** UDP guarantees in-order delivery. [Beyond notes]

**T6.2.** The TCP checksum includes a pseudo-header, TCP header and data.

**T6.3.** TCP uses independent sequence numbers in the two directions.

**T6.4.** MSS includes TCP header bytes.

**T6.5.** A pure ACK consumes one sequence number. [Beyond notes]

**T6.6.** A shorter timeout always improves network efficiency.

**T6.7.** Karn doubles the timeout after a timeout.

**T6.8.** In the lecture Jacobson/Karels formula Diff is formed using the old EstRTT.

---
# E. Short descriptive questions (model answers in G)

- S6.1 (3 marks): Compare TCP and UDP by abstraction, reliability, setup and control.
- S6.2 (3 marks): Explain UDP checksum generation and verification including pseudo-header.
- S6.3 (3 marks): Explain TCP header fields SeqNum, ACK, HdrLen, Window, Checksum and ports.
- S6.4 (3 marks): Explain the three-way handshake with a labelled diagram.
- S6.5 (3 marks): Explain TCP symmetric close and TIME_WAIT.
- S6.6 (2 marks): Define MSS and explain its relation to MTU.
- S6.7 (3 marks): Explain Silly Window Syndrome and Clark's solution; distinguish Nagle.
- S6.8 (2 marks): Why is adaptive timeout necessary? Give the lecture EWMA equation.
- S6.9 (3 marks): Explain retransmission ambiguity and Karn/Partridge.
- S6.10 (3 marks): Write Jacobson/Karels equations and explain Dev.

# F. Algorithms and derivations

## F6.1 UDP checksum (L7 p.4; L3 pp.31–32)

```text
checksum(words):
    sum = 0
    for each 16-bit word w:
        sum = sum + w
        while sum > 0xffff:
            sum = (sum AND 0xffff) + (sum >> 16)
    return bitwise_complement(sum) AND 0xffff
```

Sender includes zero checksum, receiver includes received checksum; receiver accepts if result is zero (no detected error). [Beyond notes] For UDP wire encoding, computed zero is represented by 0xffff.

## F6.2 RTT estimation (L7 p.23)

```text
on valid SampleRTT:
    EstimatedRTT = (1-x)*EstimatedRTT + x*SampleRTT
    Timeout = 2*EstimatedRTT
```

[Beyond notes — derivation] Repeated substitution gives after n samples: old initial estimate weighted by (1−x)^n and each sample weighted by x(1−x)^(n−i), where i is sample index 1..n. This explains exponential decay of older observations.

## F6.3 Karn (L7 pp.24,26)

```text
on timeout:
    retransmit segment
    mark retransmitted = true
    RTO = 2*RTO
on ACK for retransmitted segment:
    do not sample RTT
    retain backed-off RTO for next packet
on ACK for fresh unambiguously timed segment:
    update RTT estimate
    resume chosen timeout estimator
```

## F6.4 Jacobson/Karels (L7 p.25)

```text
Diff = SampleRTT - EstRTT
EstRTT = EstRTT + delta*Diff
Dev = Dev + delta*(abs(Diff)-Dev)
TimeOut = EstRTT + 4*Dev
```

Diff is computed once before updating either variable. Larger variation raises safety margin. Use same units.

## F6.5 Byte-space arithmetic [Beyond notes — derivation from pp.10,17]

For a data-only segment S through S+B−1 inclusive, next byte = S+B. SYN and FIN consume one position each. Wrap using modulo 2^32. At constant payload rate R bps, a full cycle is 2^32 bytes, or 8×2^32 bits, so T=8×2^32/R seconds.

---
# G. Solutions and answer keys

## G6.1 Worked numerical solutions

### N6.1 (2 marks)
1. Header = 8×4 = 32 bytes (1 mark).
2. Options + pad = 32−20 = 12 bytes; segment = 32+720 = 752 bytes (1 mark).

**Final: 32 B header; 12 B options/pad; 752 B total.**

### N6.2 (2 marks)
1. Last byte = 4200+640−1=4839 (1 mark).
2. Next SEQ = 4840; B's ACK=4840 if all prior bytes arrived (1 mark). The incoming ACK=9000 relates to B's independent byte stream, not A's SEQ.

**Final: last 4839, next SEQ and returned ACK 4840.**

### N6.3 (3 marks)

| Step | Direction | Flags | SEQ | ACK |
|---|---|---|---:|---:|
| 1 | A→B | SYN | 1500 | not valid |
| 2 | B→A | SYN, ACK | 7300 | 1501 |
| 3 | A→B | ACK | 1501 | 7301 |
| 4 | A→B | ACK + data | 1501 | 7301 |
| 5 | B→A | ACK | 7301 | 1881 |

First ordinary byte=1500+1=1501. Last=1501+380−1=1880. Next expected=1881. Award 2 marks handshake, 1 mark data arithmetic.

**Final: first 1501, last 1880, ACK 1881.**

### N6.4 (3 marks)

| Arrival | Data range | Receiver action | Cumulative ACK |
|---|---|---|---:|
| 1 | 3000–3399 | In order | 3400 |
| 3 | 3800–4199 | Buffer; gap 3400–3799 | 3400 |
| 2 | 3400–3799 | Gap filled, all contiguous through 4199 | 4200 |

1 mark per row. No ACK advances over missing bytes.

**Final: 3400, 3400, 4200.**

### N6.5 (4 marks)
UDP length=8+3=11=0x000B. Pad EF with a zero byte for calculation only. Convert IPs and ports to hex (1 mark):

| Field | 16-bit word(s) |
|---|---|
| Source IP 192.0.2.1 | C000, 0201 |
| Destination IP 198.51.100.2 | C633, 6402 |
| Zero + protocol | 0011 |
| Pseudo-header UDP length | 000B |
| Source port | 04D2 |
| Destination port | 0035 |
| UDP length | 000B |
| Checksum placeholder | 0000 |
| Data and calculation pad | ABCD, EF00 |

Unfolded sum = 0x38C31 (1 mark). Low 16 bits = 0x8C31, high carry = 3. Fold = 0x8C34. Complement = 0x73CB (1 mark).

Receiver verification: unfolded sum with checksum = 0x3FFFC. Fold: 0xFFFC+3=0xFFFF. Complement=0x0000 (1 mark). No detected error.

**Final: UDP Length 11 B; checksum 0x73CB.**

### N6.6 (3 marks)
1. Maximum data = min(1400,1280−20−32)=1228 B (1 mark).
2. 3800=3×1228+116; four segments, last payload 116 B (1 mark).
3. Each IP datagram contains 52 B headers; total=3800+4×52=4008 B (1 mark). First three IP packets are each 1280 B; last is 168 B. 3840+168=4008 B.

**Final: 1228 B, 4 segments, 116 B last, 4008 B IP-layer total.**

### N6.7 (3 marks)
1. Sequence space=2^32=4294967296 bytes (1 mark).
2. Time=4294967296×8/(100×10^6)=343.59738368 s≈5.727 min (1 mark).
3. Next SEQ=(4294967200+200) mod 4294967296=104 (1 mark).

**Final: 343.597 s; next SEQ 104.**

### N6.8 (3 marks)
Use Enew=0.8Eold+0.2Sample, Timeout=2Enew.

| Sample (ms) | Old E (ms) | Substitution | New E (ms) | Timeout (ms) |
|---:|---:|---|---:|---:|
| 140 | 100 | 80+28 | 108 | 216 |
| 80 | 108 | 86.4+16 | 102.4 | 204.8 |
| 120 | 102.4 | 81.92+24 | 105.92 | 211.84 |

1 mark per row.

**Final: EstimatedRTT=105.92 ms; Timeout=211.84 ms.**

### N6.9 (3 marks)
1. First timeout: 150×2=300 ms. Second: 300×2=600 ms (1 mark).
2. Ambiguous ACK: no RTT sample. Keep EstimatedRTT=75 ms and RTO=600 ms for next fresh transmission (1 mark).
3. Fresh success: EstimatedRTT=0.8×75+0.2×95=60+19=79 ms. Original Timeout=2×79=158 ms (1 mark).

**Final: 300 ms, 600 ms; next fresh RTO 600 ms; after success 79 ms estimate and 158 ms timeout.**

### N6.10 (4 marks)
Use δ=0.25. Compute Diff before updating E. Devnew=0.75Devold+0.25|Diff|.

| Sample (ms) | Diff (ms) | EstRTT calculation | EstRTT (ms) | Dev calculation | Dev (ms) | TimeOut (ms) |
|---:|---:|---|---:|---|---:|---:|
| 140 | 40 | 100+10 | 110 | 20+0.25(40−20) | 25 | 210 |
| 80 | −30 | 110−7.5 | 102.5 | 25+0.25(30−25) | 26.25 | 207.5 |
| 120 | 17.5 | 102.5+4.375 | 106.875 | 26.25+0.25(17.5−26.25) | 24.0625 | 203.125 |

TimeOut values: 110+100=210; 102.5+105=207.5; 106.875+96.25=203.125. Award 1 mark correct formulas and 1 mark per complete row.

**Final: EstRTT=106.875 ms, Dev=24.0625 ms, TimeOut=203.125 ms.**

## G6.2 Short descriptive model answers

### S6.1 (3 marks)
TCP offers connection-oriented, reliable, ordered byte-stream delivery; UDP offers process-to-process datagram delivery. [Beyond notes] Basic UDP is connectionless, does not guarantee delivery/order, and lacks built-in flow/congestion control. TCP has flow and congestion control and requires connection establishment. Use UDP when applications prefer low setup overhead and handle reliability as required. (1 mark each abstraction, reliability, control/setup.)

### S6.2 (3 marks)
UDP checksum uses the IPv4 pseudo-header (source/destination IP, zero, protocol, length), UDP header with zero checksum and padded data. Add 16-bit words using one's complement carry-around arithmetic, then complement. Receiver repeats including checksum; zero complement means no error detected, nonzero means discard. (1 mark input, 1 generation, 1 verification.)

### S6.3 (3 marks)
Ports identify communicating processes; sequence number locates bytes; ACK indicates next expected byte [Beyond notes]; advertised window limits unACKed data; header length counts 32-bit words [Beyond notes]; checksum detects errors over pseudo-header, header and data. (0.5 mark per listed concept, ports counted together.)

### S6.4 (3 marks)
Client sends SYN with SEQ=x; server responds SYN+ACK with SEQ=y, ACK=x+1; client sends ACK=y+1 (SEQ=x+1). Both directions are synchronized and connection is established. States: SYN_SENT, SYN_RCVD, ESTABLISHED; passive side begins LISTEN. (1 mark per message with sequence/ACK values.)

### S6.5 (3 marks)
TCP supports symmetric close: each direction can stop independently. Active closer sends FIN, peer ACKs; peer sends FIN when done and active closer ACKs. Active closer enters TIME_WAIT for 2MSL to repeat final ACK if FIN is retransmitted and avoid old segments interfering with a later connection. (1 mark close, 1 state/timing, 1 reasons.)

### S6.6 (2 marks)
MSS is maximum TCP data chunk, excluding TCP header; announced at establishment and may differ by direction. [Beyond notes] To avoid fragmentation, TCP data must fit within path MTU after subtracting IP and TCP headers. (1 mark definition, 1 relationship.)

### S6.7 (3 marks)
Silly Window Syndrome: small receive-window increments cause many inefficient small packets. Clark's receiver-side solution avoids advertising small increases; lecture threshold min(MSS,RecvBuffer/2). Nagle is sender-side: limit outstanding unacknowledged small segments, allowing batching. (1 mark each cause, Clark, Nagle.)

### S6.8 (2 marks)
RTT varies mainly with queueing; too long timeout causes underutilization and too short causes unnecessary retransmission. Use EWMA: EstimatedRTT=(1−x)EstimatedRTT+x SampleRTT, then original Timeout=2 EstimatedRTT. (1 mark rationale, 1 formulas.)

### S6.9 (3 marks)
After a retransmission, an ACK could acknowledge the original or retransmitted segment; hence sample is ambiguous. Karn avoids RTT updates for retransmitted segments and doubles RTO after timeout. Retain backoff for next packet, resume estimates after a successful unambiguous transmission. (1 mark each ambiguity, exclusion, backoff/resume.)

### S6.10 (3 marks)
Diff=SampleRTT−EstRTT; EstRTT←EstRTT+δDiff; Dev←Dev+δ(|Diff|−Dev); TimeOut=EstRTT+4Dev (μ=1, φ=4). Dev captures variation and provides margin when RTT is unstable. (1 mark Diff/estimate, 1 deviation, 1 timeout/reason.)

## MCQ answer key

| ID | Answer | Explanation |
|---|---|---|
| M6.1 | **B** | TCP provides a reliable ordered byte-stream (p.5). |
| M6.2 | **C** | The endpoint uses the destination port for delivery (p.3). |
| M6.3 | **C** | The pseudo-header includes source/destination IP, protocol and UDP length. |
| M6.4 | **B** | 9 × 4 = 36 bytes. |
| M6.5 | **B** | 800+250=1050. |
| M6.6 | **C** | SYN consumes one sequence number (p.10). |
| M6.7 | **A** | Pure ACK consumes no sequence space. |
| M6.8 | **D** | The four-tuple is shown on p.9. |
| M6.9 | **C** | 2MSL = 120 s. |
| M6.10 | **A** | Connection setup FSM p.11. |
| M6.11 | **D** | min(1460,1200−40)=1160 B. |
| M6.12 | **B** | min(1460,2000/2)=1000 B. |
| M6.13 | **A** | It limits outstanding small segments (p.20). |
| M6.14 | **A** | 0.9×80+0.1×120=84 ms. |
| M6.15 | **C** | Timeout=2×EstimatedRTT. |
| M6.16 | **D** | The ACK cannot unambiguously identify the transmission. |
| M6.17 | **B** | 90×2×2=360 ms. |
| M6.18 | **C** | 60+4×8=92 ms. |

## True/False answer key

| ID | Answer | Justification |
|---|---|---|
| T6.1 | **False** | UDP does not inherently provide ordered reliable delivery. |
| T6.2 | **True** | L7 p.9 explicitly specifies the covered fields. |
| T6.3 | **True** | Handshake diagram uses independent x and y. |
| T6.4 | **False** | L7 p.18 explicitly excludes the header. |
| T6.5 | **False** | Without data, SYN or FIN it consumes none. |
| T6.6 | **False** | Too-short timeouts trigger wasteful retransmissions (p.21). |
| T6.7 | **True** | Exponential backoff is specified in p.26. |
| T6.8 | **True** | Diff is calculated before EstRTT is updated (p.25). |

## Numerical quick key

| ID | Final |
|---|---|
| N6.1 | 32 B / 12 B / 752 B |
| N6.2 | 4839 / 4840 / 4840 |
| N6.3 | 1501–1880; ACK 1881 |
| N6.4 | 3400, 3400, 4200 |
| N6.5 | 11 B; 0x73CB |
| N6.6 | 1228 B; 4; 116 B; 4008 B |
| N6.7 | 343.597 s; SEQ 104 |
| N6.8 | 105.92 ms; 211.84 ms |
| N6.9 | 300,600 ms; next 600 ms; 79,158 ms |
| N6.10 | 106.875,24.0625,203.125 ms |

---
## Final revision checklist
- [ ] Header length and SEQ/ACK including SYN, FIN and wrap
- [ ] TCP four-tuple and UDP pseudo-header checksum
- [ ] Draw handshake and teardown with states
- [ ] Explain TIME_WAIT, MSS, Clark and Nagle
- [ ] EWMA and Karn
- [ ] Jacobson/Karels with old Diff and updated Dev

**Exam trap:** L7 p.9 explicitly contains the TCP four-tuple; earlier Stage 1 called this partly supplementary because practical socket limits still require outside detail. The four-tuple itself is in notes. Slide p.16 MSL and p.20 delayed ACK are lecture examples, not universal values. No modern RTT constants have been silently substituted.
