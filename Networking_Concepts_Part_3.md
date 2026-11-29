# Networking Concepts (IT514) — Practice Workbook
## Part 3 of 10: Data Link Layer — Framing, Error Control, ARQ and Ethernet

**IIIT Allahabad | M.Tech Semester 1 | End-semester preparation**

Sources: Lecture 3 — Data Link Layer Part 1 (55 pages); Lecture 4 — Data Link Layer Part 2 (42 pages). Page numbers below refer to PDF pages. PYQ relevance: Q2(b), Q2(f), Q10 (4 marks in total); delay questions from L3 were handled in Part 1. The ARQ and Ethernet numerical topics are additional preparation priorities, not predictions of guaranteed exam marks.

**How to study:** Read A, attempt B–E without looking at the answers, revise F, then check G–I. [Beyond notes] marks supplemental explanations, derivations, or material not explicitly established in the slides. All numerical examples are new. Unless stated otherwise, binary strings are written left to right and bandwidth uses decimal units.

---

# A. Concept and formula recap

## A3.1 Responsibilities of DLL (L3 p. 2; L4 pp. 20–23)

The Logical Link Control (LLC) sublayer provides framing, error control, flow control and reliable transmission. Medium Access Control (MAC) coordinates access to a shared communication medium. Collision occurs when two signals overlap in time on the same channel. IEEE 802.3 denotes Ethernet; 802.11 denotes WLAN; 802.15 denotes WPAN.

## A3.2 Framing (L3 pp. 11–22)

Framing identifies boundaries of data transmitted on a link.

| Method in lecture | Example | Main idea | Limitation |
|---|---|---|---|
| Byte-oriented sentinel | BISYNC | Special characters delimit the frame | Delimiter can appear in data |
| Byte counting | DDCMP | Count gives the number of bytes in frame body | Corrupted count causes framing error |
| Bit-oriented sentinel | PPP/HDLC examples | Flag `01111110` (0x7E) | Flag-like patterns in data need stuffing |

BISYNC: SYN = synchronize; SOH = start of header; STX = start of text; ETX = end of text; DLE = Data Link Escape. The lecture illustrates data enclosed by `DLE STX` and `DLE ETX`.

**Byte stuffing:** insert an additional DLE before every data DLE; remove the duplicate at receiver. Do not stuff the actual frame delimiters.

Example: payload `A DLE B DLE C` → `DLE STX A DLE DLE B DLE DLE C DLE ETX`.

**Bit stuffing:** insert a zero after every five consecutive data ones; reset the count after insertion. At reception remove a zero immediately following five consecutive ones. Do not stuff the opening/closing flags.

Example: payload `111111` → `1111101`.

**Slide clarification [Beyond notes]:** p. 16 describes PPP with a bit-oriented flag and p. 17 labels HDLC byte-oriented. HDLC is normally described as bit-oriented; PPP uses different transparency mechanisms depending on link framing (octet stuffing on asynchronous links, bit stuffing on synchronous links). For exam calculations follow the explicitly stated stuffing rule.

## A3.3 Error control (L3 pp. 23–30)

- Single-bit error: exactly one bit flips.
- Burst error: span from the first corrupted bit to the last, inclusive; intermediate bits need not all be corrupted.
- Redundant bits are computed from the original message by an algorithm known at both ends. A successful check means no error was detected, not that errors are impossible.
- Error detection: parity, checksum, CRC and Hamming-code checks. Error correction: Hamming code and other forward error correction (FEC) techniques.

### One-dimensional parity

Append one parity bit to each word. Even parity makes the total number of ones even; odd parity makes it odd. An odd number of flipped bits is detected; an even number may pass undetected (for a single parity-protected word, every even number of flips preserves parity).

### Two-dimensional parity

Add a parity bit per row and a parity row across columns. With the full rectangular even-parity array including the corner bit, all 1-, 2-, and 3-bit errors are detected and some 4-bit errors escape (e.g. four corners of a rectangle).

[Derived from notes] For an array of a rows and b columns of data, full row/column parity including the corner requires a+b+1 extra bits.

## A3.4 One's complement checksum (L3 pp. 31–36)

**Sender:** divide message into fixed-width words (8, 16 or 32 bits in lecture); add them using one's complement arithmetic (end-around carry); invert every bit of the final sum; append checksum.

**Receiver:** add all words including checksum with end-around carry; invert the sum. Accept if the result is all zero; otherwise discard.

Example: for 8-bit words, if addition gives `0x12F`, fold the carry: `0x2F+1=0x30`. Checksum is `0xCF`.

**Important:** If more carry remains, fold again. Do not discard the carry as in ordinary modular addition. Word order permutations and some compensating errors may escape detection [Beyond notes].

## A3.5 Cyclic Redundancy Check (CRC) (L3 pp. 37–45)

Lecture notation:

- M(x): original message polynomial.
- C(x): generator polynomial shared by sender and receiver.
- r: degree of C(x), equal to number of CRC bits.
- S(x): M(x) shifted left by r positions, i.e. append r zeros.
- R(x): remainder of S(x) divided by C(x) under modulo-2 arithmetic.
- T(x): transmitted polynomial, S(x) − R(x). In GF(2), subtraction is XOR, so appending the r-bit remainder gives T(x).

Example conversion: `10101` corresponds to x⁴+x²+1. Generator `1101` corresponds to x³+x²+1 and has degree 3.

Sender procedure: append r zeros → XOR division → replace trailing zeros by remainder. Receiver divides **entire received codeword** by C(x). Zero remainder: accept; nonzero remainder: discard.

Modulo-2 XOR: 0⊕0=0, 0⊕1=1, 1⊕0=1, 1⊕1=0. No borrowing/carrying.

### Error detection properties (L3 pp. 43–45)

Let P(x) be transmitted and P(x)+E(x) received. The error is undetected exactly when C(x) divides a nonzero E(x).

- All single-bit errors are detected by generators with nonzero constant term and at least two terms.
- If x+1 is a factor, all odd-weight errors are detected.
- [Beyond notes — precise condition] All bursts of length at most r are detected for a degree-r generator with nonzero constant term. For longer bursts, detection depends on the error polynomial.
- [Beyond notes — correction] Double-bit error at separation j is detected when C(x) does not divide x^j+1 (assuming nonzero constant term). The slide's simple factor-based statement does not guarantee arbitrary separations.

Standard CRC widths in slides: CRC-8, CRC-10, CRC-12, CRC-16, CRC-CCITT, CRC-32. Ethernet uses 32-bit FCS.

**Slide discrepancy:** L3 p. 41 correctly gives remainder `010` for `1100000` divided by `1011`. Page 42 prints `100` for the same received string and divisor; the correct remainder is `010`, which is still nonzero, so discard. Do not memorize the erroneous remainder.

## A3.6 Hamming code (L3 pp. 46–55)

For m data bits and r redundant bits, select the smallest r satisfying:

$$2^r\ge m+r+1$$

The lecture numbers bit positions **left to right**, starting at 1. Reserve positions 1,2,4,8,16,... for parity bits. Fill remaining positions with data in the original order.

| Parity bit position | Positions covered (first 15) |
|---|---|
| 1 | 1,3,5,7,9,11,13,15 |
| 2 | 2,3,6,7,10,11,14,15 |
| 4 | 4,5,6,7,12,13,14,15 |
| 8 | 8,9,10,11,12,13,14,15 |

General rule: parity position p covers position i if `(p & i) != 0`.

For even parity set each parity bit to make the number of ones in its subset even. For odd parity make the count odd.

### Receiver — syndrome

Compute each parity check including the parity bit itself. A failed check contributes 1; a satisfied check contributes 0. Read syndrome with highest parity position on the left (e.g. s8 s4 s2 s1). Equivalently, add positions of failed checks. Zero syndrome: no error detected. Nonzero syndrome: under the single-error assumption, flip the indicated position (if valid), then extract data from non-power-of-two positions.

**Slide discrepancy:** p. 55 reverses the satisfied/failed rule in prose; use failed=1, satisfied=0. The example on that slide also has inconsistent received bits and syndrome. This workbook uses the mathematically correct parity checks. A standard single-error-correcting Hamming decoder can miscorrect multiple errors; do not assume it corrects arbitrary corruption.

### Hamming distance [Beyond notes]

Distance d(a,b) is the number of differing positions in equal-length strings. Minimum distance d_min is the smallest pairwise distance between distinct valid codewords. Guaranteed detection: up to d_min−1 errors (if used just for detection). Guaranteed correction: floor((d_min−1)/2). Standard Hamming (7,4) has d_min=3; single-error correction and double-error detection are separate guarantees, not simultaneous SECDED without an extra overall parity bit.

## A3.7 ARQ and sliding window (L4 pp. 2–19)

Automatic Repeat Request (ARQ) uses acknowledgements and timeouts to recover discarded/lost frames. ACKs may be control frames or piggybacked in data.

**Stop-and-Wait:** send one frame, wait for ACK, retransmit on timeout. Alternating-bit protocol uses sequence numbers 0 and 1 to distinguish retransmissions from new frames; delayed ACK ambiguity still needs care.

**Sliding Window Protocol (SWP):** send multiple outstanding frames to keep the pipe full.

Lecture notation:

$$SWS=\frac{\text{Link Capacity}\times RTT}{\text{Frame Size}}$$

$$LFS-LAR\le SWS$$

LFS = last frame sent; LAR = last ACK received. Use strict `< SWS` before sending a new frame. Buffer outstanding frames, run timers, update LAR on ACK.

Receiver: RWS = receiver window size; LFA = last frame acceptable; NFE = next frame expected; SeqNumToAck = out-of-order frame number in lecture's cumulative-ACK discussion. Invariant: `LFA − NFE + 1 ≤ RWS`. Accept within window, buffer out-of-order frames, send cumulative ACK when gap is filled. Discard frames outside window; [Beyond notes] a practical receiver may repeat ACK for a duplicate to recover a lost ACK.

Lecture sequence-number rule (for its buffering-window model):

$$MaxSeqNum+1\ge 2SWS$$
$$b=\lceil\log_2(2SWS)\rceil$$

**Slide corrections:** L4 p. 8 mixes Kb and KB (1.5 Mbps ×45 ms =67.5 kbit, not 67.5 kB); round required whole-frame window **up** for full coverage under the stated formula. P. 12's example of 3-bit sequence numbers and SWS=8 is an unsafe example under the stated 2SWS rule. P. 14 says send until ≤; enforce the invariant after sending, so new send is allowed only when outstanding count is strictly smaller than SWS.

ACK variants (p. 19): DAK (duplicate ACK for last in-order frame); NAK (negative ACK requesting retransmission); SAK (selective ACK, identifying received blocks or missing frames through feedback); CAK (cumulative ACK).

### Go-Back-N (GBN) and Selective Repeat (SR) [Beyond notes]

| Property | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | W | W |
| Receiver window | 1 | 1 | W (symmetric example) |
| Out-of-order frames | Discard | Discard | Buffer |
| Retransmission | Outstanding frame | Lost frame and subsequent outstanding frames | Only missing/timed-out frames |
| b-bit sequence space | 2 for 1 bit | W ≤ 2^b−1 | W ≤ 2^(b−1) |

**Efficiency derivation [Beyond notes]:** let T_trans be frame transmission delay, T_prop one-way propagation delay; ACK transmission and processing negligible, no losses, ideal full-duplex link, back-to-back frames. Let a=T_prop/T_trans. Cycle = T_trans+2T_prop. Stop-and-Wait U=1/(1+2a). Window protocol U=min(1,W/(1+2a)). Throughput=U×link capacity. Under losses, GBN/SR differ; this no-loss formula is not a general loss-model formula. If ACK time or processing is specified, include them in cycle time.

## A3.8 Ethernet and CSMA/CD (L4 pp. 24–39)

Traditional shared, half-duplex Ethernet uses **1-persistent CSMA/CD with Binary Exponential Backoff**. Carrier sense checks idle/busy; multiple access allows nodes to share medium; collision detection identifies overlapping signals. If idle, transmit; otherwise wait for idle. On collision send 32-bit jam, stop transmission, wait a randomly selected backoff, retry or give up. Modern switched full-duplex Ethernet does not use collision contention [Beyond notes].

Worst-case collision detection takes approximately 2T_prop, so the transmitting station must still be sending when the collision indication returns.

[Derived from notes] Minimum theoretical frame size in bits ≥ link rate ×2T_prop; round up to whole bits/bytes as appropriate. Classic 10 Mbps Ethernet slot time =51.2 µs=512 bit times, minimum MAC frame 64 bytes (14-byte header +46-byte data/pad +4-byte FCS). Interframe gap=9.6 µs at 10 Mbps. Preamble (7 bytes) and SFD (1 byte) are excluded from 64-byte MAC-frame length.

| Field (standard 48-bit address example) | Bytes |
|---|---:|
| Preamble | 7 |
| Start Frame Delimiter (SD/SFD) | 1 |
| Destination address | 6 |
| Source address | 6 |
| Length (802.3) or Type (Ethernet II) | 2 |
| Data + pad | 46–1500 |
| FCS (CRC-32) | 4 |

Untagged MAC frame: 64–1518 bytes excluding preamble/SFD. Pad brings short payloads to 46 bytes. Slide 35/36 placement of the 1518 label is ambiguous; 1518 is the full MAC frame maximum, not payload.

Binary Exponential Backoff (L4 p. 33): after collision increment local counter K, select random slot from 2^K choices, retry with doubled range. [Beyond notes] Classic Ethernet chooses integer k in 0..2^min(K,10)−1; abandons a frame after 16 failed attempts. The slide says 16 retransmissions; standard convention counts attempts. For exercises with K≤10 use k×slot time.

**Addressing clarification [Beyond notes]:** L4 p. 38 gives the U/L bit backwards: IEEE MAC U/L=0 universally administered, U/L=1 locally administered. I/G=0 individual, I/G=1 group (broadcast all ones). Do not infer current Ethernet traffic behavior from the legacy shared-bus performance slide.

## A3.9 Token ring and FDDI (L4 pp. 40–41)

A token circulates around a logical ring. A station needing to transmit captures the token, sends its frame, and releases the token after the applicable ring procedure. Other stations wait for permission, providing orderly shared access. The destination copies the frame; the sender removes its returning frame in the lecture's model.

---

# B. Numerical questions (attempt first)

**N3.1 — Bit and byte stuffing (Easy, 2 marks).** Apply bit stuffing to `011111101111110`. Show transmitted bits including both flags and recover original data. Also byte-stuff payload `A DLE B DLE C` with DLE STX/ETX delimiters.

**N3.2 — One's complement checksum (Medium, 3 marks).** Three 8-bit words are B6, 7D, E9 (hex). Calculate checksum using end-around carry. Verify at the receiver. If E9 changes to E8, what is the receiver's complemented result?

**N3.3 — CRC generation (PYQ-level, 3 marks).** Message `101101`, generator C(x)=x³+x²+1. Calculate redundant bits, show all XOR steps, give codeword, and verify at receiver.

**N3.4 — CRC detection (PYQ-level, 3 marks).** Data `1101011`, generator `1011`. Find codeword, then flip bit position 5 (left-to-right) and determine whether receiver detects corruption. Show complete XOR traces.

**N3.5 — Hamming odd parity (Medium, 3 marks).** Encode data `1101` using odd parity. Find r, parity positions and codeword. Flip bit position 2 and locate/correct the error.

**N3.6 — Hamming even parity (PYQ-level, 3 marks).** Encode data `1010011` with even parity, numbering left-to-right as in L3. Find minimum redundant bits and codeword. Bit position 6 is corrupted. Calculate all check results, syndrome, correction and recovered message.

**N3.7 — Hamming distance [Beyond notes] (Medium, 2 marks).** Valid codewords: `00000`, `11100`, `00111`, `11011`. Find all six pairwise distances, d_min, guaranteed detection and guaranteed correction capabilities.

**N3.8 — ARQ efficiency [Beyond notes] (Hard, 4 marks).** Link 2 Mbps, frame 1000 bytes, one-way propagation 8 ms. ACK transmission, processing and loss are negligible. Calculate utilization and throughput for Stop-and-Wait, GBN with W=4 and SR with W=5. Find the minimum number of sequence bits for each window protocol.

**N3.9 — Sender window and sequence numbers (PYQ-level, 3 marks).** Link capacity 12 Mbps, RTT (as used by the lecture window formula) 15 ms, frame size 1500 bytes. Calculate SWS and minimum sequence bits using the lecture's 2SWS rule. If LFS=29 and LAR=18 (unwrapped counters), how many additional frames may be sent?

**N3.10 — Ethernet collision and backoff (Hard, 4 marks).** Two nodes on a simplified 10 Mbps shared link are 1500 m apart; propagation speed=2×10⁸ m/s. Find the theoretical collision-detection minimum frame length in bits and whole bytes (ignore jam and equipment delays for this theoretical bound). For actual classic Ethernet calculate pad and MAC-frame length for 20 bytes of payload. After 3 collisions, using standard 51.2 µs slot time, find possible backoff slot numbers and maximum wait. [Beyond notes: idealized minimum-frame bound and slot selection detail.]

---

# C. MCQs (18 questions; one correct option each)

**M3.1.** In byte stuffing using DLE delimiters, a data DLE is transmitted as:
- A. DLE STX
- B. DLE DLE
- C. ETX DLE
- D. Nothing

**M3.2.** Which is the lecture's HDLC-style flag pattern?
- A. 01111110
- B. 11111111
- C. 00000000
- D. 10101010

**M3.3.** Which rule is used for bit stuffing?
- A. Insert 1 after four zeros
- B. Insert 0 after six ones
- C. Insert 0 after five consecutive ones
- D. Insert 1 after every five bits

**M3.4.** If a byte-count field is corrupted, the main risk is:
- A. Increased bandwidth
- B. Incorrect frame boundary
- C. Guaranteed correction
- D. Reduced propagation delay

**M3.5.** Even parity for data `1011011` requires parity bit:
- A. 0
- B. 1
- C. 2
- D. Depends on bandwidth

**M3.6.** A single even-parity check always detects:
- A. Exactly two flipped bits
- B. Every four-bit error
- C. All errors
- D. Any odd number of flipped bits

**M3.7.** In 8-bit one's complement arithmetic, `0xF0 + 0x32` equals after folding:
- A. 0x22
- B. 0x23
- C. 0xDD
- D. 0xFF

**M3.8.** For generator `10011`, the number of CRC bits is:
- A. 3
- B. 5
- C. 4
- D. 2

**M3.9.** A nonzero CRC remainder at the receiver implies:
- A. A detectable error occurred (under correct framing and agreed generator)
- B. The exact erroneous bit is necessarily known
- C. The frame is error-free
- D. The sender used odd parity

**M3.10.** Minimum redundant bits for 12 data bits in single-error-correcting Hamming code:
- A. 3
- B. 4
- C. 5
- D. 6

**M3.11.** In lecture-style Hamming code, parity position 4 covers:
- A. 1,3,5,7
- B. 2,3,6,7
- C. 4,5,6,7
- D. 1,2,3,4

**M3.12.** A syndrome s8 s4 s2 s1=`1010` indicates which bit under the single-error assumption?
- A. 5
- B. 8
- C. 12
- D. 10

**M3.13. [Beyond notes]** A code with minimum Hamming distance 5 guarantees correction of at most:
- A. 1 bit
- B. 2 bits
- C. 4 bits
- D. 5 bits

**M3.14.** If SWS=7, LFS=15, LAR=10, the number of additional frames that can be sent is:
- A. 5
- B. 7
- C. 2
- D. 0

**M3.15.** Under the lecture's symmetric-window sequence-number rule, for SWS=9 minimum sequence bits are:
- A. 5
- B. 4
- C. 3
- D. 9

**M3.16. [Beyond notes]** Stop-and-Wait with T_trans=2 ms and T_prop=4 ms, negligible ACK time and no loss, has efficiency:
- A. 50%
- B. 20%
- C. 25%
- D. 100%

**M3.17.** The minimum standard untagged Ethernet MAC frame size, excluding preamble and SFD, is:
- A. 46 bytes
- B. 72 bytes
- C. 64 bytes
- D. 1518 bytes

**M3.18.** The main purpose of binary exponential backoff is to:
- A. Reduce repeated collisions by randomizing retransmission times
- B. Correct corrupted bits directly
- C. Increase the speed of light
- D. Reserve a permanent circuit

---

# D. True/False (8 × 0.5 = 4 marks)

T3.1. Byte stuffing and bit stuffing prevent data from being confused with frame delimiters.

T3.2. A one-dimensional even-parity bit detects every two-bit error in its protected word.

T3.3. A checksum receiver complements the end-around-carry sum of data and checksum; an all-zero result is accepted.

T3.4. A zero CRC remainder proves that no bit was corrupted during transmission.

T3.5. The number of Hamming redundant bits is always equal to the number of data bits.

T3.6. For the lecture's SWP sender, LFS−LAR may exceed SWS while still satisfying its invariant.

T3.7. Classic shared half-duplex Ethernet must allow enough transmission time to detect a worst-case collision.

T3.8. [Beyond notes] Under the no-loss model, increasing the sender window beyond that needed to fill the link can increase utilization above 100%.

---

# E. Short descriptive questions (model answers in I)

S3.1 (2 marks). Compare byte stuffing and bit stuffing using an example of each.

S3.2 (2 marks). Compare single-dimensional and two-dimensional parity. Explain an undetected error pattern.

S3.3 (3 marks). Describe sender-side and receiver-side one's complement checksum operations.

S3.4 (3 marks). Explain CRC generation and reception using the lecture's polynomial notation.

S3.5 (3 marks). Explain Hamming-code generation and error correction using parity-position subsets.

S3.6 (3 marks). Explain Stop-and-Wait ARQ, alternating-bit sequence numbers and the reason for sliding windows.

S3.7 (3 marks). Describe the SWP sender and receiver variables and the relevant invariants.

S3.8 (3 marks). [Beyond notes] Compare Go-Back-N and Selective Repeat in retransmission, buffering and sequence space.

S3.9 (4 marks). Explain CSMA/CD, collision detection, jam signal and binary exponential backoff.

S3.10 (2 marks). Why does Ethernet require a minimum frame size and padding? State the frame-size breakdown.

S3.11 (2 marks). Differentiate cumulative, duplicate, negative and selective ACKs.

S3.12 (2 marks). Explain token-ring medium access and its difference from traditional shared Ethernet.

---

# F. Pseudocode, proofs and derivations

## F3.1 Bit stuffing and destuffing (L3 pp. 21–22)

```text
stuff(data):
    count = 0; output = empty
    for bit in data:
        append bit to output
        if bit == 1: count = count + 1
        else: count = 0
        if count == 5:
            append 0 to output
            count = 0
    return FLAG + output + FLAG

destuff(payload_between_flags):
    count = 0; output = empty; i = 0
    while i < length(payload):
        bit = payload[i]; append bit to output; i = i + 1
        if bit == 1: count = count + 1
        else: count = 0
        if count == 5:
            if i == length(payload) or payload[i] != 0: report invalid payload
            i = i + 1        // discard stuffed zero
            count = 0
    return output
```

Assumption: outer flags have already been identified; abort/invalid frame handling beyond this simplified code is not required.

## F3.2 CRC modulo-2 division (L3 pp. 37–42)

```text
remainder(bits, C):
    work = copy(bits)
    r = length(C) - 1
    for i = 0 to length(work) - length(C):
        if work[i] == 1:
            for j = 0 to r:
                work[i+j] = work[i+j] XOR C[j]
    return last r bits of work

sender(M,C):
    r = length(C) - 1
    R = remainder(M + r zeros, C)
    return M + R

receiver(T,C):
    if remainder(T,C) is all zeros: accept
    else: discard
```

**Proof of verification:** S(x)=Q(x)C(x)+R(x). Transmit T(x)=S(x)−R(x)=Q(x)C(x). Thus an uncorrupted codeword has zero remainder. If received T(x)+E(x), the remainder equals the remainder of E(x) because T(x) is divisible by C(x). Hence a nonzero error that is a multiple of C(x) is undetected.

## F3.3 Hamming redundancy bound and algorithm (L3 pp. 47–55)

[Derived from notes] r parity checks produce 2^r possible syndromes. There are m+r possible single-bit error positions plus one no-error state. To distinguish these, 2^r≥m+r+1 is necessary. Hamming construction gives distinct nonzero binary position labels.

```text
encode(data, desired):  // desired 0 even, 1 odd
    m = length(data); r = 0
    while 2^r < m+r+1: r = r+1
    allocate code[1..m+r] filled with 0
    fill non-power-of-two positions with data, left to right
    for p in 1,2,4,... up to m+r:
        s = 0
        for i = 1 to m+r:
            if (i & p) != 0: s = s XOR code[i]
        code[p] = s XOR desired
    return code

decode(code, desired):
    syndrome = 0
    for p in 1,2,4,... up to length(code):
        s = XOR of code[i] for all i satisfying (i & p) != 0
        if s != desired: syndrome = syndrome + p
    if syndrome == 0: no error detected
    else if syndrome <= length(code): flip code[syndrome]  // assume ≤1 error
    else: report invalid syndrome
    extract data at non-power-of-two positions
```

## F3.4 Sliding-window pseudocode (L4 pp. 13–16)

Lecture variables retained; unwrapped counters used for clarity. [Beyond notes] Duplicate ACK recovery and precise buffer advancement are added to make the procedure unambiguous.

```text
sender:
    LAR = 0; LFS = 0
    when data available and LFS-LAR < SWS:
        LFS = LFS+1
        buffer and transmit frame LFS; start timer
    on valid cumulative ACK a where LAR < a <= LFS:
        cancel timers and release buffers up to a
        LAR = a
    on timeout for outstanding frame f:
        retransmit f; restart its timer

receiver:
    NFE = 1; LFA = NFE+RWS-1; buffer = empty
    on frame f:
        if NFE <= f <= LFA:
            buffer f if not already present
            while NFE is buffered:
                deliver frame NFE; remove from buffer; NFE=NFE+1
            LFA=NFE+RWS-1
        send cumulative ACK NFE-1
```

Actual sequence numbers wrap; comparisons must be relative to the active window. The slide uses LFA, NFE, SeqNumToAck; L8 later uses LAF/LFR. Do not mix these notations during an exam.

## F3.5 ARQ efficiency derivation [Beyond notes]

With one frame and an immediate negligible ACK, cycle time=T_trans+2T_prop. Useful sending time is T_trans. Thus U=T_trans/(T_trans+2T_prop)=1/(1+2a). With W frames permitted, up to W×T_trans can be used in a cycle; cap utilization at 1. The required no-loss window is ceil(1+2a), given this specific definition of cycle time. If the question uses the lecture's SWS=(capacity×RTT)/frame size, use its supplied RTT and state what is included.

## F3.6 CSMA/CD minimum frame derivation (L4 pp. 29–32)

[Derived from notes] Consider A beginning transmission at t=0. B begins just before A's signal arrives (t≈T_prop). A detects the collision only when B's signal returns, near t=2T_prop. Therefore A must still transmit at that time: T_trans≥2T_prop. Since T_trans=frame_bits/bandwidth, frame_bits≥2T_prop×bandwidth. The standardized 512-bit slot includes the applicable Ethernet timing budget, not just the cable propagation of a simplified example.

```text
K = 0
while frame pending:
    sense channel; wait while busy
    begin transmission
    if no collision until completion: success; stop
    send jam; stop frame transmission; K = K+1
    if attempt limit reached: discard; stop
    choose random slot count from 0 to 2^K-1  // lecture model
    wait chosen slots, then sense again
```

---
# G. Worked numerical solutions

## N3.1 — Stuffing

Split the data into `0 | 111111 | 0 | 111111 | 0`. After every five consecutive ones insert a zero. Each run of six ones becomes `1111101`.

Stuffed payload: `01111101011111010` (17 bits; original 15 bits, two stuffed zeros).

Transmitted: `01111110 | 01111101011111010 | 01111110` (bars for readability, not transmitted). Total 33 bits. Remove the flags; discard each zero following five ones, giving `011111101111110`.

Byte stuffing: `DLE STX A DLE DLE B DLE DLE C DLE ETX`. Receiver removes duplicate data DLE characters to recover `A DLE B DLE C`.

**Final answer: stuffed payload 01111101011111010; 2 added bits; 33 total bits including flags.**

## N3.2 — Checksum

Use 8-bit arithmetic throughout.

1. B6 + 7D = 133 (hex). End-around carry: 33 + 1 = 34.
2. 34 + E9 = 11D (hex). Fold: 1D + 1 = 1E.
3. Complement: FF XOR 1E = E1.
4. Receiver sum: 1E + E1 = FF; complement = 00. Accept.
5. If E9 becomes E8, folded data sum becomes 1D. Add checksum E1: FE. Complement = 01. Discard.

Independent decimal check: 182+125+233=540; low byte=28, carry=2; sum=30=1E. Checksum=255−30=225=E1.

**Final answer: E1; correct receiver result 00; corrupted result 01.**

## N3.3 — CRC generation

C(x)=x³+x²+1 → `1101`, r=3. Append 3 zeros: S=`101101000`.

Each row is the full current division register after XOR at the listed 1-based starting position; leading zeros are kept to show alignment. A zero leading bit is skipped.

| XOR position | Aligned divisor | Register after XOR |
|---:|---|---|
| Initial | — | 101101000 |
| 1 | 110100000 | 011001000 |
| 2 | 011010000 | 000011000 |
| 5 | 000011010 | 000000010 |

Last three bits R=`010`; T=`101101010`.

Receiver verification:

| XOR position | Register |
|---:|---|
| Initial | 101101010 |
| 1 | 011001010 |
| 2 | 000011010 |
| 5 | 000000000 |

**Final answer: r=3, R=010, T=101101010, receiver remainder 000.**

## N3.4 — CRC detection

Generator `1011` has degree 3. S=`1101011000`.

| XOR position | Register |
|---:|---|
| Initial | 1101011000 |
| 1 | 0110011000 |
| 2 | 0011111000 |
| 3 | 0001001000 |
| 4 | 0000010000 |
| 6 | 0000000110 |

R=`110`; transmitted T=`1101011110`.

Flip position 5: received `1101111110`.

| XOR position | Register |
|---:|---|
| Initial | 1101111110 |
| 1 | 0110111110 |
| 2 | 0011011110 |
| 3 | 0001101110 |
| 4 | 0000110110 |
| 5 | 0000011010 |
| 6 | 0000001100 |
| 7 | 0000000111 |

Remainder `111` is nonzero. Error detected. CRC is used here for detection, not for determining the exact error position.

**Final answer: codeword 1101011110, corrupted codeword 1101111110, remainder 111, discard.**

## N3.5 — Hamming odd parity

m=4. For r=2, 4<4+2+1=7; for r=3, 8≥4+3+1=8. So r=3.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Role | p1 | p2 | d1 | p4 | d2 | d3 | d4 |
| Before parity | ? | ? | 1 | ? | 1 | 0 | 1 |
| Encoded | 0 | 1 | 1 | 1 | 1 | 0 | 1 |

For odd parity:
- p1 covers 1,3,5,7: 3 data ones → p1=0.
- p2 covers 2,3,6,7: 2 data ones → p2=1.
- p4 covers 4,5,6,7: 2 data ones → p4=1.

Codeword=`0111101`. Flip position 2 → `0011101`.

| Check | Received bits in subset | Ones | Failed? |
|---|---|---:|---:|
| p1 | 0,1,1,1 | 3 | 0 |
| p2 | 0,1,0,1 | 2 | 1 |
| p4 | 1,1,0,1 | 3 | 0 |

Syndrome s4 s2 s1=`010`=2. Flip bit 2 back. Extract positions 3,5,6,7 → `1101`.

**Final answer: r=3, parity (p1,p2,p4)=(0,1,1), T=0111101, error at 2.**

## N3.6 — Hamming even parity

m=7. r=3 gives 8<11; r=4 gives 16≥12. Thus r=4 and total length=11.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Role | p1 | p2 | d1 | p4 | d2 | d3 | d4 | p8 | d5 | d6 | d7 |
| Data | ? | ? | 1 | ? | 0 | 1 | 0 | ? | 0 | 1 | 1 |
| Encoded | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |

Parity calculations:

| Parity | Data positions covered | Data ones | Parity bit |
|---|---|---:|---:|
| p1 | 3,5,7,9,11 | 2 | 0 |
| p2 | 3,6,7,10,11 | 4 | 0 |
| p4 | 5,6,7 | 1 | 1 |
| p8 | 9,10,11 | 2 | 0 |

T=`00110100011`. Bit 6 flips from 1 to 0 → received `00110000011`.

| Check | Positions | Received bits | Ones | Syndrome bit |
|---|---|---|---:|---:|
| p1 | 1,3,5,7,9,11 | 0,1,0,0,0,1 | 2 | 0 |
| p2 | 2,3,6,7,10,11 | 0,1,0,0,1,1 | 3 | 1 |
| p4 | 4,5,6,7 | 1,0,0,0 | 1 | 1 |
| p8 | 8,9,10,11 | 0,0,1,1 | 2 | 0 |

Syndrome s8 s4 s2 s1=`0110`=6. Flip position 6; all checks become even. Extract 3,5,6,7,9,10,11 → `1010011`.

**Final answer: r=4, parity (0,0,1,0), T=00110100011, error position 6, recovered data 1010011.**

## N3.7 — Hamming distance [Beyond notes]

Let A=00000, B=11100, C=00111, D=11011.

| Pair | XOR | Number of ones |
|---|---|---:|
| A,B | 11100 | 3 |
| A,C | 00111 | 3 |
| A,D | 11011 | 4 |
| B,C | 11011 | 4 |
| B,D | 00111 | 3 |
| C,D | 11100 | 3 |

Minimum distance=3. Guaranteed detection (when testing membership only)=3−1=2 errors. Guaranteed correction=floor((3−1)/2)=1 error.

**Final answer: d_min=3, detect up to 2 or correct up to 1 bit error under the respective decoder assumptions.**

## N3.8 — ARQ efficiency [Beyond notes]

T_trans=1000×8/(2×10⁶)=0.004 s=4 ms. T_prop=8 ms. Cycle=4+2×8=20 ms. a=8/4=2, so 1+2a=5.

| Protocol | Window | Efficiency | Throughput |
|---|---:|---:|---:|
| Stop-and-Wait | 1 | 1/5=20% | 0.4 Mbps |
| GBN | 4 | 4/5=80% | 1.6 Mbps |
| SR | 5 | min(1,5/5)=100% | 2 Mbps |

GBN: 2^b−1≥4; b=3 (2^2−1=3 insufficient). SR: 2^(b−1)≥5; b=4 (2^2=4 insufficient for b=3). Stop-and-Wait uses one bit.

**Final answer: 20%, 80%, 100%; throughputs 0.4, 1.6, 2 Mbps; sequence bits 1, 3, 4 respectively.**

## N3.9 — Sender window

Link capacity × RTT =12×10⁶×0.015=180,000 bits. Frame size=1500×8=12,000 bits.

SWS=180,000/12,000=15 frames.

2SWS=30. Since 2⁴=16<30 and 2⁵=32≥30, b=5. MaxSeqNum=31.

Outstanding=LFS−LAR=29−18=11. Remaining window=15−11=4 frames (numbers 30,31,32,33 using unwrapped counters; on the wire the 5-bit values would wrap).

**Final answer: SWS=15, b=5, 4 additional frames.**

## N3.10 — Ethernet

Theoretical propagation: T_prop=1500/(2×10⁸)=7.5 µs. Round trip=15 µs. Required bits≥10×10⁶×15×10⁻⁶=150 bits. Whole-byte frame≥ceil(150/8)=19 bytes (152 bits). This is an ideal collision bound, not an Ethernet-standard frame size.

Actual Ethernet: 20 bytes data needs 46−20=26 pad bytes. MAC frame=14+20+26+4=64 bytes; preamble/SFD excluded.

Backoff: K=3, 2³=8 slot choices: 0,1,2,3,4,5,6,7. Maximum wait=7×51.2=358.4 µs. Minimum=0. This excludes subsequent carrier-sense waiting and any other overhead.

**Final answer: ideal 150 bits (19 whole bytes); Ethernet pad 26 bytes, MAC frame 64 bytes; max backoff 358.4 µs.**

---

# H. Objective answer keys

## H3.1 MCQ key and explanations

| ID | Answer | Explanation |
|---|---|---|
| M3.1 | B | Duplicate a data DLE so it cannot be mistaken for a delimiter. |
| M3.2 | A | The sentinel is 0x7E = 01111110. |
| M3.3 | C | After five data ones, insert a zero and reset the counter. |
| M3.4 | B | A corrupted count changes where the receiver believes the frame ends. |
| M3.5 | B | Data has five ones, so parity 1 gives six. |
| M3.6 | D | An odd number of flips reverses the parity. |
| M3.7 | B | F0+32=122 hex; fold 22+1=23. |
| M3.8 | C | Five generator bits correspond to polynomial degree four. |
| M3.9 | A | Valid transmitted codewords are divisible by the agreed generator. |
| M3.10 | C | 2⁴=16<17, while 2⁵=32≥18. |
| M3.11 | C | Binary position bit 4 is set in positions 4–7 (and further blocks for longer words). |
| M3.12 | D | Binary 1010=8+2=10. |
| M3.13 | B | floor((5−1)/2)=2. |
| M3.14 | C | 7−(15−10)=2 frames. |
| M3.15 | A | 2SWS=18; 2⁴=16 insufficient, 2⁵=32 enough. |
| M3.16 | B | 2/(2+2×4)=0.2. |
| M3.17 | C | 14+46+4=64 bytes. |
| M3.18 | A | Randomized increasing wait ranges reduce repeated contention. |

## H3.2 True/False key

| ID | Answer | Justification |
|---|---|---|
| T3.1 | True | Stuffing provides transparency of data with respect to delimiters. |
| T3.2 | False | Two flips preserve parity. |
| T3.3 | True | A valid one's-complement checksum produces all ones before complementation. |
| T3.4 | False | A nonzero error polynomial divisible by the generator escapes detection. |
| T3.5 | False | Choose minimum r satisfying 2^r≥m+r+1. |
| T3.6 | False | Sender invariant is LFS−LAR≤SWS. |
| T3.7 | True | Sender must still be transmitting when the worst-case collision returns. |
| T3.8 | False | Utilization is capped at 1 (100%). |

---

# I. Exam-ready descriptive model answers

**S3.1 (2 marks).** Byte stuffing is a byte-oriented transparency mechanism: insert a DLE before each data DLE, e.g. `A DLE B → A DLE DLE B`. Bit stuffing inserts a zero after five consecutive data ones, e.g. `111111 → 1111101`. Receiver removes only inserted bytes/bits. Both prevent data from masquerading as framing delimiters. (1 mark each.)

**S3.2 (2 marks).** One-dimensional parity appends a parity bit to a word and detects odd numbers of flipped bits, but misses two flipped bits. Two-dimensional parity adds row and column parity; in a full rectangular code it detects all 1-, 2-, and 3-bit errors. Four errors at the corners of a rectangle may preserve all parities. (1 mark each.)

**S3.3 (3 marks).** Divide the message into fixed-width words. Add using one's complement arithmetic, folding every carry around into the low bits. Complement the sum to generate checksum and transmit with message. Receiver adds all words including checksum and complements. Accept when the result is all zero, otherwise discard. This detects many errors but does not guarantee all possible errors are detected. (Word addition 1; generation 1; reception 1.)

**S3.4 (3 marks).** Let C(x) have degree r. Append r zeros to M(x) to form S(x). Divide S(x) by C(x) using modulo-2 XOR division, obtain remainder R(x), and transmit T(x)=S(x)−R(x). Receiver divides entire received codeword by C(x); accept zero remainder, discard nonzero. The valid T(x) is a multiple of C(x). (Notation/append 1; XOR and generation 1; verification 1.)

**S3.5 (3 marks).** For m data bits choose the smallest r with 2^r≥m+r+1. Number positions left to right starting at 1; reserve powers of two for parity, fill remaining with data. Parity position p covers positions i such that p&i≠0. Set each parity bit for the required parity. Receiver assigns syndrome 1 to failed checks, 0 to satisfied checks, sums failed parity positions and flips that position under the single-error assumption. (Bound/placement 1; generation 1; detection/correction 1.)

**S3.6 (3 marks).** Stop-and-Wait ARQ sends one frame and waits for its ACK. If ACK does not arrive by timeout, retransmit. Sequence numbers 0 and 1 distinguish successive frames and duplicates. It can underutilize a high-bandwidth or long-delay link because only one frame is outstanding. SWP permits multiple unacknowledged frames and improves link utilization. (Operation 1; numbering 1; limitation and solution 1.)

**S3.7 (3 marks).** Sender maintains SWS (maximum outstanding frames), LFS (last frame sent), LAR (last ACK received), with LFS−LAR≤SWS. It buffers unacknowledged frames, updates LAR on ACK and retransmits on timeout. Receiver maintains RWS, LFA (last frame acceptable), NFE (next frame expected) and SeqNumToAck; it maintains LFA−NFE+1≤RWS. It accepts in-window frames, buffers out-of-order frames and advances the window upon filling gaps, delivering ordered data. (Sender 1; receiver 1; invariants/behavior 1.)

**S3.8 (3 marks). [Beyond notes]** GBN uses cumulative ACK, receiver window 1, discards out-of-order frames and retransmits a missing frame and subsequent outstanding frames. SR buffers out-of-order frames and retransmits only missing/timed-out frames using selective feedback. With b-bit sequence numbers, GBN W≤2^b−1; symmetric SR W≤2^(b−1). SR reduces unnecessary retransmissions but requires more receiver buffer and bookkeeping. (GBN 1; SR 1; sequence space/trade-off 1.)

**S3.9 (4 marks).** In traditional shared Ethernet, carrier sense determines whether medium is idle; 1-persistent nodes send when idle. Simultaneous transmissions can cause collisions. During transmission the adaptor detects collision, sends a 32-bit jamming signal and stops frame transmission. Worst-case detection requires about 2T_prop, explaining the minimum frame length. After collision increment K and select a random backoff among 2^K slots in the lecture model; retry after waiting and sensing again, until the attempt limit. (Sense/access 1; detect/jam 1; timing 1; backoff 1.)

**S3.10 (2 marks).** To detect worst-case collisions in classic shared Ethernet, the sender must remain transmitting for the applicable round-trip timing budget. Standard 10 Mbps Ethernet uses a 512-bit (64-byte) minimum MAC frame. Header 14 bytes + data/pad at least 46 bytes + FCS 4 bytes. Pad fills short data fields to 46 bytes; preamble/SFD excluded. (Timing 1; breakdown 1.)

**S3.11 (2 marks).** Cumulative ACK acknowledges all in-order frames through a given sequence number. Duplicate ACK repeats acknowledgement for the last in-order frame upon out-of-order arrival. Negative ACK explicitly requests retransmission of missing/corrupted frame(s). Selective ACK identifies specific received blocks or provides feedback allowing missing frames to be retransmitted selectively. (0.5 mark each.)

**S3.12 (2 marks).** In token ring, a token circulates and only a station holding the token may transmit. The destination copies the frame; sender removes its returned frame and releases token in the lecture model. Traditional shared Ethernet instead uses carrier sense, collision detection and random backoff, so simultaneous access attempts can collide. (1 mark each.)

---

# J. Final answer sheet and rapid revision

| Numerical | Marks | Final result |
|---|---:|---|
| N3.1 | 2 | Stuffed payload 01111101011111010; 33 bits with flags |
| N3.2 | 3 | Checksum E1; receiver 00; error result 01 |
| N3.3 | 3 | CRC 010; codeword 101101010 |
| N3.4 | 3 | CRC 110; codeword 1101011110; error remainder 111 |
| N3.5 | 3 | r=3; 0111101; error position 2 |
| N3.6 | 3 | r=4; 00110100011; error position 6 |
| N3.7 | 2 | d_min=3; detect 2, correct 1 |
| N3.8 | 4 | 20%,80%,100%; 0.4,1.6,2 Mbps; bits 1,3,4 |
| N3.9 | 3 | SWS 15; 5 bits; 4 more frames |
| N3.10 | 4 | 150 bits/19 bytes ideal; pad 26 B; frame 64 B; backoff 358.4 µs |
| Total | 30 | |

## One-page formula recap

| Concept | Rule |
|---|---|
| Byte stuffing | Duplicate data DLE |
| Bit stuffing | Insert 0 after five consecutive ones |
| Even parity | XOR all protected bits = 0 |
| Odd parity | XOR all protected bits = 1 |
| Checksum | Fold end-around carry; complement final sum |
| CRC r | degree(C(x)) = length(generator)−1 |
| CRC sender | S(x)=x^r M(x); R=S mod C; T=S−R |
| CRC receiver | received codeword mod C; accept zero |
| Hamming r | smallest r with 2^r≥m+r+1 |
| Hamming parity | positions 1,2,4,8,...; p covers i when p&i≠0 |
| Hamming syndrome | add failed parity positions |
| Hamming distance [Beyond notes] | detect d_min−1, correct floor((d_min−1)/2) |
| SWS | Link Capacity × RTT / Frame Size; consistent units |
| Sender invariant | LFS−LAR≤SWS |
| Receiver invariant | LFA−NFE+1≤RWS |
| Sequence bits (lecture model) | ceil(log₂(2SWS)) |
| GBN/SR [Beyond notes] | GBN W≤2^b−1; symmetric SR W≤2^(b−1) |
| ARQ U [Beyond notes] | min(1,W/(1+2T_prop/T_trans)), under no-loss assumptions |
| Collision bound | frame_bits≥2T_prop×bandwidth |
| Classic Ethernet | 14+46+4=64 bytes; maximum 1518 bytes |
| Backoff | k×slot time, k chosen from 0..2^K−1 in lecture model |

## Final checklist

- [ ] Generate CRC by XOR division and verify a received codeword.
- [ ] Perform one's complement checksum including end-around carry.
- [ ] Generate Hamming code with either parity convention and correct a single error.
- [ ] Remember left-to-right numbering from the lecture.
- [ ] Explain framing, byte stuffing and bit stuffing.
- [ ] Calculate sender window, outstanding frames and sequence-space requirement.
- [ ] Compare Stop-and-Wait, GBN and SR and compute no-loss utilization.
- [ ] Derive Ethernet collision-detection frame bound, pad and backoff.
- [ ] Explain MAC, CSMA/CD and ACK variants in 2–4 mark answers.

**Study priority:** Hamming (N3.5–6), CRC (N3.3–4), checksum (N3.2), window/ARQ (N3.8–9), Ethernet (N3.10), then framing (N3.1). All numeric answers are intended for the explicitly stated assumptions, not alternative numbering or protocol conventions.

End of Part 3. Next: Part 4 — Network Layer Part 1 (IPv4 header, fragmentation, MTU, address classes, subnetting and forwarding).
