# Networking Concepts (IT514) — Practice Workbook
## Part 7 of 10: TCP Sliding Windows and Flow Control

**IIIT Allahabad | M.Tech | End-sem preparation**

**Primary source:** `Lecture_8_TCP_SlidingWindows.pdf` (18 slides). Supporting source: L7 pp.8–9,17,19 (TCP header, byte sequence space, silly window). This part follows L8's frame variables first, then its TCP byte variables. PYQ Q4(a)(ii) asks the purpose of window size; Q4(a) also includes SEQ/ACK and an advertised window. All practice questions are new. Model answers and keys follow the questions. [Beyond notes] labels derived or supplementary material. Part 8 covers how CongestionWindow evolves; here it is given as an input.

---
# A. Concept and formula recap

## A7.1 Why sliding windows? (L8 pp.2–5,10)

Sliding window permits several outstanding frames instead of waiting for an acknowledgement after every frame. In L8, the initial model uses frame sequence numbers (`SeqNum`). TCP in practice switches to byte pointers (p.10). The mechanism provides reliable delivery, ordered delivery and flow control. Sender must not overrun the receiver buffer.

The two models must not be mixed:

| Frame abstraction (pp.2–9) | TCP byte abstraction (pp.10–18) |
|---|---|
| SWS and RWS | AdvertisedWindow, CongestionWindow |
| LFS, LAR | LastByteSent, LastByteAcked |
| LFR, LAF | LastByteRcvd, LastByteRead (receiver buffer accounting) |
| Window measured in frames | Window measured in bytes |
| ACK refers to last contiguous frame in this teaching model | TCP wire ACK normally indicates next expected byte [Beyond notes] |

**Exam convention:** in frame exercises use the lecture's inclusive ACK labels. For TCP pointer numericals, `LastByteAcked` is the index of the last acknowledged byte, not the wire ACK field; a wire ACK of 5001 corresponds to LastByteAcked=5000 [Beyond notes]. This avoids off-by-one errors. Assume monotonically increasing sequence numbers without wrap unless specified.

## A7.2 Sender variables (L8 pp.2–5)

| Variable | Meaning |
|---|---|
| SeqNum | Sequence number of each frame |
| SWS | Sender window size: upper bound on number of outstanding unACKed frames |
| LAR | Sequence number of last ACK received (last cumulatively acknowledged frame in exercises) |
| LFS | Sequence number of last frame sent |

Lecture sender invariant:

$$LFS-LAR\le SWS$$

Derived quantities [Beyond notes — algebra from p.4]:

- Outstanding frames = LFS−LAR.
- Remaining capacity = SWS−(LFS−LAR).
- Highest sendable sequence number = LAR+SWS.
- Next unsent frame = LFS+1.

Example: LAR=3, LFS=6, SWS=5. Outstanding = 3 frames (4,5,6). Sender may send frames 7,8. Maximum LFS=8. On cumulative ACK for frame 5, LAR moves to 5, freeing two frame slots if LFS unchanged. p.5 illustrates an ACK moving LAR by one; a cumulative ACK can move it by more than one [Beyond notes — generalized using p.9].

```
SeqNum:    1  2  3 | 4  5  6 | 7  8 | 9 ...
                 LAR         LFS    window end
ACKed            | outstanding | available | outside
```

Sender attaches a timer to each frame and retransmits on timeout in the lecture frame model. It requires buffer space for up to SWS frames. A retransmission does not advance LFS because that frame already has a sequence number [Beyond notes]. This is the generic frame illustration, not a claim that TCP uses a separate retransmission timer for every byte or segment.

## A7.3 Receiver variables (L8 pp.6–9)

| Variable | Meaning |
|---|---|
| RWS | Receiver window size |
| LAF | Largest acceptable frame |
| LFR | Last frame received (in the invariant, last contiguous frame acknowledged) |
| SeqNumToAck | Largest unACKed sequence number such that all lower-numbered frames have been received |

Lecture receiver invariant:

$$LAF-LFR\le RWS$$

After advancing the full receive window, LAF=LFR+RWS.

Admission rule (p.8):

- If SeqNum ≤ LFR or SeqNum > LAF, discard (outside receive window).
- If LFR < SeqNum ≤ LAF, accept (buffer if out of order).

ACK decision (p.9): acknowledge the largest contiguous sequence number `SeqNumToAck`; set `LFR = SeqNumToAck` and `LAF = LFR + RWS`. In this workbook, ACK is reported only on contiguous advancement; if no advance, write “unchanged” (a repeated ACK may be sent in protocols that use duplicate ACKs, as L4 p.19 discusses). An already-buffered duplicate should not occupy an extra buffer slot [Beyond notes].

**Crucial clarification:** L8 p.6 loosely calls LFR “last frame received.” Its p.9 algorithm updates LFR only on contiguous acknowledgement. If frame 8 arrives while frame 7 is missing, do NOT move LFR to 8. Buffer 8 and wait for the gap. Treat p.9 as operational definition.

Example: LFR=5, RWS=4, LAF=9. Acceptable frames 6,7,8,9. Arrival 8 is accepted but ACK stays at 5. Arrival 6 advances LFR to 6 and LAF to 10. Arrival 7 closes gap and advances LFR to 8, LAF to 12.

## A7.4 TCP byte pointers (L8 pp.10–16)

TCP uses byte pointers rather than frame pointers. Applications fill/empty finite buffers at their own rates.

Receiver:

| Pointer | Meaning |
|---|---|
| MaxRcvBuffer | Total receiver buffer capacity in bytes |
| LastByteRcvd | Last byte received, interpreted for lecture buffer model |
| LastByteRead | Last byte consumed by receiving application |

Sender:

| Pointer | Meaning |
|---|---|
| MaxSendBuffer | Maximum sender buffer capacity in bytes |
| LastByteWritten | Last byte written by sending application into TCP buffer |
| LastByteSent | Last byte transmitted |
| LastByteAcked | Last byte cumulatively acknowledged |

For the simplified contiguous byte model:

`LastByteAcked ≤ LastByteSent ≤ LastByteWritten` and `LastByteRead ≤ LastByteRcvd`.

[Beyond notes — clarification] In real TCP, out-of-order buffered bytes may require more detailed buffer accounting. Byte-pointer exercises here assume contiguous data and no hidden overhead, unless explicitly stated. Do not automatically apply frame LFR directly to highest out-of-order received byte.

## A7.5 Receiver flow control and AdvertisedWindow (L8 pp.11–14)

Receiver invariant:

$$LastByteRcvd-LastByteRead\le MaxRcvBuffer$$

Receiver-buffer occupied bytes:

$$Occupied=LastByteRcvd-LastByteRead$$

Lecture formula (p.14):

$$AdvertisedWindow=MaxRcvBuffer-(LastByteRcvd-LastByteRead)$$

AdvertisedWindow = free buffer space, and receiver advertises an adjustable window in the TCP header. If application reads n bytes while no new data arrives, advertised free space increases by n. If receiver receives n additional contiguous bytes while application does not read, free space decreases by n. At full buffer, AdvertisedWindow=0.

```
Receiver buffer capacity
|------ already occupied ------|------ free ------|
           Rcvd - Read             AdvertisedWindow
```

Example: MaxRcvBuffer=6000 B; LastByteRead=2000; LastByteRcvd=5000. Occupancy=3000 B, advertised=3000 B.

## A7.6 Sender flow control and EffectiveWindow (L8 p.15)

Sender invariant:

$$LastByteSent-LastByteAcked\le AdvertisedWindow$$

Outstanding bytes = LastByteSent − LastByteAcked.

$$EffectiveWindow=AdvertisedWindow-(LastByteSent-LastByteAcked)$$

- If EffectiveWindow > 0, more data may be sent if available in sender buffer.
- If EffectiveWindow = 0, no additional data allowed.
- If EffectiveWindow < 0, do not send new data; negative is a computed deficit, not permission to send negative bytes [Beyond notes — interpretation when advertised window decreases].

Example: advertised=4000 B, LastByteSent=9000, LastByteAcked=6500. Outstanding=2500 B; EffectiveWindow=1500 B.

## A7.7 Sender buffer capacity (L8 p.16)

$$LastByteWritten-LastByteAcked\le MaxSendBuffer$$

Sender buffer stores bytes written by application that have not been ACKed, including sent unACKed bytes and unsent bytes.

[Beyond notes — algebra from the invariant]

- Buffered bytes = LastByteWritten−LastByteAcked.
- Free send-buffer space = MaxSendBuffer−(LastByteWritten−LastByteAcked).
- Unsent data = LastByteWritten−LastByteSent.
- Maximum immediate new transmission = min(unsent data, max(0,EffectiveWindow)).

When sender buffer becomes full, TCP sender must block the sending application in the lecture's model. The application cannot add new bytes until buffer space frees. This is not the same as TCP itself being unable to send already buffered bytes.

## A7.8 Combine flow control and congestion control (L8 pp.17–18)

`CongestionWindow` is a variable held by source for each connection. Network congestion may limit sending even when receiver has abundant buffer capacity.

Lecture definitions:

$$MaxWindow=\min(CongestionWindow,AdvertisedWindow)$$
$$EffectiveWindow=MaxWindow-(LastByteSent-LastByteAcked)$$

| Condition | Limiting mechanism |
|---|---|
| AdvertisedWindow < CongestionWindow | Receiver flow control |
| CongestionWindow < AdvertisedWindow | Network congestion control |
| Both equal | Both impose same limit |

Flow control protects destination; congestion control protects network. Sender must respect both. L8 p.18 states source reduces CongestionWindow based on implicit/explicit indications of congestion. Part 8 explains AIMD and slow start.

## A7.9 Solving dynamic window questions

For a synchronized ACK/window snapshot, use this order:

1. Update receiver `LastByteRcvd` and `LastByteRead` for data arrivals/application reads.
2. Compute `AdvertisedWindow` and assume it is conveyed with a window update/ACK when the question says so.
3. Update sender `LastByteAcked` using acknowledged contiguous data.
4. Compute outstanding bytes.
5. Use `MaxWindow=min(CongestionWindow,AdvertisedWindow)` if congestion window is given; otherwise MaxWindow is advertised window in this workbook's flow-only problems.
6. Compute EffectiveWindow, sender unsent data and send-buffer capacity.
7. When new bytes are sent, increment LastByteSent; do not increment LastByteAcked until ACK received.

[Beyond notes] TCP zero-window probing/persist timers help recover if a window-opening update is lost; not developed in L8, so not a core derivation here. TCP receivers generally should avoid shrinking their advertised right edge; these numerical exercises use lecture formulas and explicit given snapshots, not a full implementation of TCP's window update rules.

---
# B. Numerical questions

Assume no wraparound, no unspecified arrivals/read/write events, and all counts integral. For frame problems ACK labels are inclusive. For byte problems use lecture pointers, not wire ACK values. Unless stated otherwise assume flow control only and synchronized advertisements. All answers in G.

### N7.1 — Easy (2 marks): Sender invariant
SWS=8 frames, LAR=12, LFS=17. Find outstanding frames, free window slots, next unsent frame and highest permissible frame number. List the frames the sender may transmit now.

### N7.2 — PYQ-level (4 marks): Receiver window with missing frames
RWS=4, LFR=7, LAF=11, initial out-of-order buffer empty. Frames arrive in order `10,12,8,9,11,12`. For each arrival show accepted/discarded, buffered frames, cumulative ACK boundary, LFR and LAF. If no advance occurs, leave ACK boundary unchanged. Assume immediate ACK whenever contiguous reception advances.

### N7.3 — Medium (3 marks): Sender sliding over ACKs
Initial SWS=6, LAR=20, LFS=24. Events: ACK 22; send four new frames; duplicate ACK 22; ACK 26; send two new frames. Make a table showing LAR, LFS, outstanding and free slots after each event. Can each send occur under the invariant?

### N7.4 — Easy (2 marks): Receiver advertised window
MaxRcvBuffer=8192 B, LastByteRcvd=15000, LastByteRead=10000. Find occupancy, AdvertisedWindow and whether receiver buffer invariant holds. Then application reads 1200 B and no new data arrives. Calculate new AdvertisedWindow.

### N7.5 — Easy (2 marks): Effective window
AdvertisedWindow=5000 B, LastByteSent=11000, LastByteAcked=8000, LastByteWritten=15000. Find outstanding bytes, EffectiveWindow and maximum immediately sendable bytes. Assume no congestion limitation.

### N7.6 — Medium (3 marks): Sender-buffer constraints
MaxSendBuffer=7000 B, LastByteWritten=14000, LastByteSent=12000, LastByteAcked=8000, AdvertisedWindow=6500 B. Find buffered bytes, unsent bytes, free send-buffer bytes and EffectiveWindow. Can application immediately write 1500 B? How many bytes may TCP send now without further application writes?

### N7.7 — PYQ-level (3 marks): Combine receiver and congestion windows
MaxRcvBuffer=12000 B; LastByteRcvd=18500; LastByteRead=12500. CongestionWindow=4500 B. Sender LastByteSent=21500, LastByteAcked=18500, LastByteWritten=25000. Find AdvertisedWindow, MaxWindow, outstanding, EffectiveWindow, maximum new transmission and limiting mechanism. Is it valid to send 2000 additional bytes immediately?

### N7.8 — Medium (3 marks): Zero window and reopening
Receiver MaxRcvBuffer=4000 B, LastByteRcvd=9000, LastByteRead=5000. Sender LastByteSent=LastByteAcked=9000, LastByteWritten=12500. Receiver initially advertises free capacity; application then reads 1500 B and receiver sends window update. Sender immediately transmits as much as permitted. Find initial and new advertised windows, new LastByteSent and EffectiveWindow after sending (before arrival/ACK).

### N7.9 — Hard (3 marks): Reverse calculation
CongestionWindow=9000 B. LastByteSent=17000, LastByteAcked=13000. Receiver MaxRcvBuffer=10000 B; LastByteRcvd=13000 and LastByteRead=6000. Sender has sufficient unsent data. Treat the initial state as a hypothetical window-contraction snapshot with already outstanding bytes. Assuming no new receiver arrivals and no sender ACK advance, find the minimum additional bytes the receiver application must read to allow sender to transmit 2500 more bytes after the corresponding window update. Also identify the resulting limiting window.

### N7.10 — Hard (4 marks): Integrated timeline
Receiver MaxRcvBuffer=8000 B, LastByteRcvd=10000, LastByteRead=7000. Sender MaxSendBuffer=10000 B, LastByteAcked=10000, LastByteSent=10000, LastByteWritten=17000. CongestionWindow initially 4000 B. Events are sequential:

1. Sender sends 3000 B.
2. Receiver receives all 3000 B and application reads 1000 B; ACK/window update arrives at sender.
3. CongestionWindow becomes 2500 B, then sender sends the maximum additional data permitted.
4. Receiver receives all newly sent data; application reads 2000 B; ACK/window update arrives.
5. Application at sender writes another 2000 B; CongestionWindow rises to 5000 B; sender sends maximum allowed.

Show at initialization and after each event: receiver Rcvd/Read, AdvertisedWindow **last advertised to sender**, LastByteAcked/Sent/Written, CongestionWindow, MaxWindow, EffectiveWindow, unsent bytes and free send-buffer capacity. No other actions occur. Receiver pointer values are unchanged until a stated receive event; sender uses last received advertisement, not instantaneous remote state. All advertised windows here match latest receiver state at the stated ACK/update events.

---
# C. MCQs (one correct option each)

### M7.1. The sender invariant in the lecture frame model is:

- A. LAR−LFS≤SWS
- B. LFS−LAR≤SWS
- C. LAF−LFR≤SWS
- D. LFS+LAR≤SWS

### M7.2. SWS=7, LAR=10, LFS=15. How many new frames may be sent?

- A. 2
- B. 5
- C. 7
- D. 12

### M7.3. RWS=5, LFR=20, LAF=25. Which is outside the receiver window?

- A. 21
- B. 24
- C. 25
- D. 26

### M7.4. LFR=4 and LAF=8. Frame 7 arrives while frame 5 is missing. What happens?

- A. Advance LFR to 7
- B. Discard every out-of-order frame
- C. Buffer 7; contiguous ACK remains at 4
- D. Advance LAF by 3

### M7.5. LFR=6, RWS=4. Frame 8 is buffered, then 7 arrives. What is new LAF?

- A. 8
- B. 10
- C. 11
- D. 12

### M7.6. What is the main difference between the lecture frame abstraction and TCP implementation?

- A. TCP uses byte pointers
- B. TCP does not use acknowledgements
- C. TCP has no buffer
- D. TCP ignores order

### M7.7. MaxRcvBuffer=6000 B, LastByteRcvd=9000, LastByteRead=5000. AdvertisedWindow?

- A. 4000 B
- B. 2000 B
- C. 6000 B
- D. 10000 B

### M7.8. If receiver application reads 400 B and no new data arrives, free receive-buffer space:

- A. Decreases 400 B
- B. Is unchanged
- C. Increases 400 B
- D. Doubles

### M7.9. AdvertisedWindow=3500 B, LastByteSent=6000, LastByteAcked=4000. EffectiveWindow?

- A. 3500 B
- B. 2000 B
- C. 5500 B
- D. 1500 B

### M7.10. MaxSendBuffer=5000 B, LastByteWritten=8500, LastByteAcked=4000. Free send-buffer space?

- A. 500 B
- B. 4500 B
- C. 3500 B
- D. 0 B

### M7.11. LastByteWritten=10000, LastByteSent=8000, LastByteAcked=6000. Unsent bytes?

- A. 4000 B
- B. 2000 B
- C. 6000 B
- D. 8000 B

### M7.12. CongestionWindow=5000 B, AdvertisedWindow=3000 B. MaxWindow?

- A. 8000 B
- B. 5000 B
- C. 3000 B
- D. 2000 B

### M7.13. MaxWindow=4000 B, outstanding=4000 B. Can sender immediately transmit 1 new byte?

- A. Yes always
- B. Yes if receive buffer large
- C. Yes if data is queued
- D. No

### M7.14. EffectiveWindow=1500 B, unsent bytes=600 B. Maximum new bytes sent now? [Beyond notes — derived]

- A. 600 B
- B. 1500 B
- C. 2100 B
- D. 900 B

### M7.15. Which mechanism directly protects the destination receive buffer?

- A. Congestion control
- B. Flow control
- C. Routing
- D. CRC

### M7.16. CongestionWindow=2400 B, AdvertisedWindow=6000 B, outstanding=1200 B. Additional capacity?

- A. 4800 B
- B. 3600 B
- C. 1200 B
- D. 2400 B

### M7.17. MaxSendBuffer=4000 B, LastByteWritten=9000, LastByteAcked=5000. What happens to new application writes?

- A. No restriction
- B. Receiver closes connection
- C. SWS doubles
- D. Sender application must wait for buffer space

### M7.18. If LastByteSent=12000 and LastByteAcked increases from 10000 to 11000 while MaxWindow stays constant, EffectiveWindow:

- A. Increases by 1000 B
- B. Decreases by 1000 B
- C. Unchanged
- D. Becomes zero always

---
# D. True/False (0.5 mark each)

**T7.1.** LFS−LAR represents outstanding frames in the lecture sender model.

**T7.2.** The receiver must discard every out-of-order frame.

**T7.3.** A frame with SeqNum=LAF is acceptable if SeqNum>LFR.

**T7.4.** LFR advances to the largest number ever seen even when earlier frames are missing.

**T7.5.** AdvertisedWindow is a fixed constant for the lifetime of a TCP connection.

**T7.6.** LastByteWritten−LastByteAcked counts only bytes already transmitted.

**T7.7.** A positive EffectiveWindow guarantees there is application data available to send. [Beyond notes — inference]

**T7.8.** MaxWindow equals the larger of CongestionWindow and AdvertisedWindow.

---
# E. Short descriptive questions

Model answers and suggested marking in G. All markings are practice allocations, not official marking schemes.

- S7.1 (3 marks): Define sliding window and explain its three functions in TCP.
- S7.2 (2 marks): Define SWS, LAR, LFS and give the sender invariant.
- S7.3 (3 marks): Define RWS, LFR, LAF and explain receiver admission.
- S7.4 (3 marks): Explain cumulative ACK and out-of-order buffering with an example.
- S7.5 (3 marks): Explain why TCP window is adjustable and derive AdvertisedWindow.
- S7.6 (2 marks): Explain EffectiveWindow and the condition for further transmission.
- S7.7 (3 marks): Explain MaxSendBuffer and when the application is blocked.
- S7.8 (3 marks): Compare flow control and congestion control, giving the combined formula.
- S7.9 (2 marks): Distinguish frame-based variables from TCP byte pointers.
- S7.10 (2 marks): Explain the zero-window situation and how reading data frees space.

# F. Pseudocode and derivations

## F7.1 Sender frame window (L8 pp.2–5)

[Beyond notes — pseudocode reconstruction from lecture rules; assumes cumulative ACK, monotonically increasing SeqNum and frame availability.]

```text
initialize LAR = LFS = 0, SWS given
when application has a new frame:
    if LFS - LAR < SWS:
        LFS = LFS + 1
        buffer frame with SeqNum = LFS
        send frame; start timer
    else wait for ACK
on cumulative ACK a:
    if LAR < a <= LFS:
        release acknowledged frames through a
        LAR = a
    else ignore duplicate or invalid ACK
on timeout of outstanding frame i:
    retransmit buffered frame i
    restart its timer
```

Proof of sender invariant [Beyond notes — derivation]: initially LFS−LAR=0≤SWS. Before sending, strict inequality ensures that incrementing LFS by one cannot exceed integral SWS. A valid cumulative ACK increases LAR, decreasing outstanding count. Retransmission changes neither pointer. Thus the invariant is preserved.

## F7.2 Receiver frame window (L8 pp.6–9)

[Beyond notes — pseudocode reconstruction, using the operational meaning of LFR from p.9.]

```text
initialize LFR=0, LAF=RWS, buffer empty
on arrival of SeqNum:
    if SeqNum <= LFR or SeqNum > LAF:
        discard
    else:
        if not already buffered:
            buffer frame
        SeqNumToAck = LFR
        while frame SeqNumToAck+1 exists in buffer:
            SeqNumToAck = SeqNumToAck+1
            deliver/remove that frame in sequence
        if SeqNumToAck > LFR:
            send cumulative ACK(SeqNumToAck)
            LFR = SeqNumToAck
            LAF = LFR + RWS
```

The `while` loop walks contiguous frames only. A buffered high-numbered frame cannot advance the boundary unless all gaps below it close. After each update LAF−LFR=RWS. This is the teaching model, not full TCP implementation code.

## F7.3 Derive receiver advertised free capacity (L8 pp.13–14)

Receiver invariant: LastByteRcvd−LastByteRead≤MaxRcvBuffer. The left side counts occupied bytes in the simple contiguous model. Free space = total capacity−occupied. Therefore:

$$AdvertisedWindow=MaxRcvBuffer-(LastByteRcvd-LastByteRead)$$

If no arrivals and application reads d bytes, occupancy decreases by d and advertised capacity increases by d (up to total buffer size). This assumes window update is transmitted and received for sender-side calculations.

## F7.4 Derive effective send capacity (L8 pp.15–18)

Outstanding=LastByteSent−LastByteAcked. If new transmission adds n bytes then outstanding becomes Outstanding+n. To preserve both receiver and congestion limits:

$$Outstanding+n\le \min(AdvertisedWindow,CongestionWindow)$$

Rearrange to obtain EffectiveWindow=MaxWindow−Outstanding. [Beyond notes — derived] New transmission is at most `min(LastByteWritten−LastByteSent, max(0,EffectiveWindow))`. If window deficit exists, no new data can be sent until capacity permits it.

## F7.5 Send-buffer accounting (L8 p.16)

$$LastByteWritten-LastByteAcked=(LastByteWritten-LastByteSent)+(LastByteSent-LastByteAcked)$$

That is, buffered data = unsent + sent but unACKed. Free send buffer=MaxSendBuffer−buffered data. Sending existing data moves bytes from unsent to outstanding; occupancy remains unchanged until ACK. This algebra explains why the sending application may be blocked even though the network can send buffered data. [Beyond notes — derived from p.16.]

---
# G. Complete solutions and answer keys

## G7.1 Worked numerical solutions

### N7.1 (2 marks)

1. Outstanding=LFS−LAR=17−12=5 frames (13–17).
2. Free slots=SWS−outstanding=8−5=3; highest allowed=LAR+SWS=20, next=18. May transmit 18,19,20.

Award 1 mark each step. **Final: 5 outstanding; 3 free; next 18; maximum 20.**

### N7.2 (4 marks)

Admission requires LFR<SeqNum≤LAF. Advance only after contiguous reception.

| Arrival | Action | Buffered after delivery | Cumulative ACK boundary | LFR | LAF |
|---|---|---|---:|---:|---:|
| Initial | — | empty | 7 | 7 | 11 |
| 10 | Accept, gap at 8 | 10 | 7 (unchanged) | 7 | 11 |
| 12 | Discard: 12>11 | 10 | 7 (unchanged) | 7 | 11 |
| 8 | Accept and deliver 8 | 10 | 8 | 8 | 12 |
| 9 | Accept; deliver 9 and buffered 10 | empty | 10 | 10 | 14 |
| 11 | Accept and deliver | empty | 11 | 11 | 15 |
| 12 | Accept now | empty | 12 | 12 | 16 |

Key checks: at first arrival of 12 window ends at 11, so it is discarded. After 8, 9 remains missing, so 10 stays buffered. After 9, contiguous boundary jumps to 10. Final LAF−LFR=16−12=4. Suggested marking: 1 admission decisions, 1 buffering, 1 ACKs, 1 final pointers.

**Final: ACK boundaries 7,7,8,10,11,12; LFR=12, LAF=16.**

### N7.3 (3 marks)

| Event | LAR | LFS | Outstanding LFS−LAR | Free SWS−outstanding |
|---|---:|---:|---:|---:|
| Initial | 20 | 24 | 4 | 2 |
| ACK 22 | 22 | 24 | 2 | 4 |
| Send 25–28 | 22 | 28 | 6 | 0 |
| Duplicate ACK 22 | 22 | 28 | 6 | 0 |
| ACK 26 | 26 | 28 | 2 | 4 |
| Send 29–30 | 26 | 30 | 4 | 2 |

Both sends are permissible: first uses exactly 4 available slots, second uses 2 out of 4 slots. Duplicate ACK does not free slots. Marking: 1 pointer updates, 1 occupancy/free, 1 validity explanation.

**Final: LAR=26, LFS=30, outstanding=4, free=2 frames.**

### N7.4 (2 marks)

1. Occupancy=15000−10000=5000 B≤8192 B. AdvertisedWindow=8192−5000=3192 B.
2. After read, LastByteRead=11200. New occupancy=15000−11200=3800 B; new window=8192−3800=4392 B. Cross-check: 3192+1200=4392 B.

**Final: 5000 B occupied, 3192 B initial window, 4392 B new window. Invariant holds.**

### N7.5 (2 marks)

Outstanding=11000−8000=3000 B. EffectiveWindow=5000−3000=2000 B. Unsent=15000−11000=4000 B. Maximum immediate send=min(4000,2000)=2000 B. After sending, outstanding would be 5000 B, equal to AdvertisedWindow.

**Final: 3000 B outstanding; 2000 B effective and immediately sendable.**

### N7.6 (3 marks)

1. Buffered=14000−8000=6000 B. Free=7000−6000=1000 B. Unsent=14000−12000=2000 B.
2. Outstanding=12000−8000=4000 B. EffectiveWindow=6500−4000=2500 B.
3. Cannot immediately write 1500 B (only 1000 B free). Can send min(2500,2000)=2000 B of existing unsent data. Sending alone does not free send-buffer space; ACK does.

**Final: 6000 B buffered, 2000 B unsent, 1000 B free, 2500 B EffectiveWindow; application cannot write 1500 B; TCP can send 2000 B.**

### N7.7 (3 marks)

1. Occupancy=18500−12500=6000 B. AdvertisedWindow=12000−6000=6000 B.
2. MaxWindow=min(4500,6000)=4500 B; outstanding=21500−18500=3000 B; EffectiveWindow=4500−3000=1500 B.
3. Unsent=25000−21500=3500 B. Can send min(3500,1500)=1500 B. Congestion control is limiting. Sending 2000 B would raise outstanding to 5000 B>4500 B, violating the combined limit.

**Final: advertised 6000 B, MaxWindow 4500 B, outstanding 3000 B, effective/sendable 1500 B; no to 2000 B.**

### N7.8 (3 marks)

1. Initially occupancy=9000−5000=4000 B; AdvertisedWindow=0 B and outstanding=0 B. Cannot send new data.
2. After reading, LastByteRead=6500. Occupancy=9000−6500=2500 B. New advertised=4000−2500=1500 B.
3. Unsent=12500−9000=3500 B; send min(3500,1500)=1500 B. New LastByteSent=10500; LastByteAcked remains 9000. New outstanding=1500 B; EffectiveWindow=1500−1500=0 B until ACK/window change.

**Final: advertised 0→1500 B; LastByteSent=10500; EffectiveWindow=0 B after transmission.**

### N7.9 (3 marks)

1. Outstanding=17000−13000=4000 B. Initial receiver occupancy=13000−6000=7000 B; advertised=3000 B. Initial MaxWindow=3000 B, so computed effective=-1000 B (no new sends). Treat this as a given window-contraction snapshot, not a normal sender action exceeding an unchanged prior window.
2. To send 2500 new bytes, need MaxWindow≥4000+2500=6500 B. CongestionWindow=9000 B already permits this. Let receiver read d bytes. New advertised=3000+d. Require 3000+d≥6500, hence d≥3500 B.
3. Reading 3500 B is possible from 7000 occupied bytes. LastByteRead becomes 9500. New occupancy=3500 B; free=6500 B, MaxWindow=6500 B, EffectiveWindow=6500−4000=2500 B. Flow control remains limiting.

**Final: read at least 3500 B; limiting AdvertisedWindow=6500 B.**

### N7.10 (4 marks)

Use these formulas for every row: A=8000−(Rcvd−Read); Outstanding=Sent−Acked; M=min(A,C); E=M−Outstanding; U=Written−Sent; Free=10000−(Written−Acked). All values except event label are bytes or byte indices as indicated. The tables use the last advertisement actually received, not instantaneous remote state.

| Event | Rcvd | Read | A (advertised) | Acked | Sent | Written | C (cwnd) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Initial | 10000 | 7000 | 5000 | 10000 | 10000 | 17000 | 4000 |
| 1 | 10000 | 7000 | 5000 | 10000 | 13000 | 17000 | 4000 |
| 2 | 13000 | 8000 | 3000 | 13000 | 13000 | 17000 | 4000 |
| 3 | 13000 | 8000 | 3000 | 13000 | 15500 | 17000 | 2500 |
| 4 | 15500 | 10000 | 2500 | 15500 | 15500 | 17000 | 2500 |
| 5 | 15500 | 10000 | 2500 | 15500 | 18000 | 19000 | 5000 |

| Event | Outstanding | MaxWindow | EffectiveWindow | Unsent U | Free send buffer |
|---|---:|---:|---:|---:|---:|
| Initial | 0 | 4000 | 4000 | 7000 | 3000 |
| 1 | 3000 | 4000 | 1000 | 4000 | 3000 |
| 2 | 0 | 3000 | 3000 | 4000 | 6000 |
| 3 | 2500 | 2500 | 0 | 1500 | 6000 |
| 4 | 0 | 2500 | 2500 | 1500 | 8500 |
| 5 | 2500 | 2500 | 0 | 1000 | 6500 |

Step reasoning:
- Initial: receive occupancy=3000, advertised=5000; congestion limits sender to 4000 B.
- Event 1: 3000 B fits; Sent becomes 13000; ACK not yet advanced. Sender occupancy unchanged because bytes were already written.
- Event 2: Rcvd=13000 and Read=8000, occupancy=5000; advertise 3000 and ACK through 13000. Outstanding resets to zero, freeing 3000 send-buffer bytes.
- Event 3: CongestionWindow falls to 2500; min(2500,3000)=2500. Unsent 4000 so send 2500. Sent=15500, EffectiveWindow=0.
- Event 4: receive through 15500, read through 10000, occupancy=5500. Advertise 2500 and ACK through 15500; outstanding=0.
- Event 5: 2000 B write fits in 8500 free bytes. Written=19000, unsent before sending=3500. CongestionWindow=5000 but advertised=2500. Send 2500; Sent=18000, outstanding=2500, EffectiveWindow=0. Free sender buffer=10000−(19000−15500)=6500 B.

Suggested marking: 1 receiver values, 1 sender pointers, 1 window calculations, 1 buffer calculations/valid send amounts.

**Final: LastByteSent=18000; LastByteAcked=15500; LastByteWritten=19000; MaxWindow=2500 B; EffectiveWindow=0; unsent=1000 B; free send buffer=6500 B.**

## G7.2 Model answers for descriptive questions

### S7.1 (3 marks)
Sliding window allows multiple outstanding data units, sliding boundaries when ACKs arrive. In TCP, it uses byte pointers. It guarantees reliable delivery, maintains delivery order and enforces flow control so sender does not overrun receiver. (1 mark each of the three functions; definition supports them.)

### S7.2 (2 marks)
SWS is the maximum outstanding unACKed frames, LAR the last ACK received, LFS the last frame sent. Sender invariant: LFS−LAR≤SWS. ACK advances LAR and frees window capacity. (1 mark definitions, 1 invariant/interpretation.)

### S7.3 (3 marks)
RWS bounds receiver's frame window; LFR is the contiguous acknowledged boundary, LAF is largest acceptable frame. Invariant LAF−LFR≤RWS. Accept LFR<SeqNum≤LAF; discard outside. After contiguous advancement set LAF=LFR+RWS. (1 mark definitions, 1 invariant, 1 acceptance/update.)

### S7.4 (3 marks)
The receiver buffers acceptable out-of-order frames; it acknowledges the largest sequence number for which all earlier frames have been received. Example: LFR=3; frame 5 arrives while 4 is missing, so buffer 5 and keep ACK boundary 3. Arrival of 4 closes gap; deliver 4 and 5, ACK 5, set LFR=5 and LAF=5+RWS. (1 mark buffering, 1 cumulative logic, 1 example.)

### S7.5 (3 marks)
Applications read at variable rates and receive buffer capacity is finite. Occupied bytes=LastByteRcvd−LastByteRead. Therefore AdvertisedWindow=MaxRcvBuffer−(LastByteRcvd−LastByteRead). Receiver places adjustable capacity in TCP header to throttle sender and prevent overflow. (1 mark rationale, 1 formula, 1 role.)

### S7.6 (2 marks)
Outstanding bytes=LastByteSent−LastByteAcked. EffectiveWindow=AdvertisedWindow−outstanding (or MaxWindow−outstanding when congestion limit is applied). Positive effective window permits further data if available; zero or deficit prohibits new sends. (1 formula, 1 interpretation.)

### S7.7 (3 marks)
MaxSendBuffer is finite sender-buffer capacity. LastByteWritten−LastByteAcked≤MaxSendBuffer; difference includes unsent and sent unACKed bytes. At equality sender application must block until ACK frees space. TCP may still transmit already-buffered data if window permits. (1 definition/invariant, 1 accounting, 1 block condition.)

### S7.8 (3 marks)
Flow control protects receiver buffer via AdvertisedWindow; congestion control protects network via CongestionWindow. TCP must respect both, so MaxWindow=min(CongestionWindow,AdvertisedWindow). EffectiveWindow=MaxWindow−(LastByteSent−LastByteAcked). (1 mark each distinction, combined formulas.)

### S7.9 (2 marks)
Generic frame sliding window uses SWS/LAR/LFS and RWS/LFR/LAF, measuring frame sequence numbers. Actual TCP switches to byte pointers, e.g., LastByteSent, LastByteAcked, LastByteRead and LastByteRcvd, and an adjustable advertised window. (1 mark each abstraction.)

### S7.10 (2 marks)
When LastByteRcvd−LastByteRead=MaxRcvBuffer, advertised window is zero and no further new data is permitted. Reading data advances LastByteRead, frees capacity and a new advertisement can reopen sender window. [Beyond notes] Persist probing may avoid deadlock if the update is lost. (1 mark full-buffer formula, 1 reopening.)

## MCQ answer key

| ID | Answer | Explanation |
|---|---|---|
| M7.1 | **B** | LFS−LAR is the number of outstanding frames. |
| M7.2 | **A** | 7−(15−10)=2 frames. |
| M7.3 | **D** | Accept only 20<SeqNum≤25. |
| M7.4 | **C** | Frame 7 is acceptable but cannot advance cumulative ACK over the gap. |
| M7.5 | **D** | LFR advances to 8; LAF=8+4=12. |
| M7.6 | **A** | Slide 10 switches from packet pointers to byte pointers. |
| M7.7 | **B** | 6000−(9000−5000)=2000 B. |
| M7.8 | **C** | LastByteRead increases by 400, so occupancy decreases by 400. |
| M7.9 | **D** | 3500−2000=1500 B. |
| M7.10 | **A** | 5000−(8500−4000)=500 B. |
| M7.11 | **B** | Written−Sent=2000 B. |
| M7.12 | **C** | The smaller of both windows sets the maximum outstanding data. |
| M7.13 | **D** | EffectiveWindow=0. |
| M7.14 | **A** | Both available data and window must permit transmission. |
| M7.15 | **B** | Flow control throttles the sender using receiver capacity. |
| M7.16 | **C** | min(2400,6000)−1200=1200 B. |
| M7.17 | **D** | Equality means send buffer is full (p.16). |
| M7.18 | **A** | Outstanding drops by 1000, freeing the same capacity. |

## True/False answer key

| ID | Answer | Justification |
|---|---|---|
| T7.1 | **True** | This is the quantity bounded by SWS. |
| T7.2 | **False** | It accepts frames inside its receive window, buffering gaps. |
| T7.3 | **True** | The upper boundary is inclusive (p.8). |
| T7.4 | **False** | p.9 advances only to the cumulative contiguous boundary. |
| T7.5 | **False** | The receiver advertises adjustable capacity (p.11). |
| T7.6 | **False** | It also includes written but unsent bytes. |
| T7.7 | **False** | The sender may have no unsent bytes. |
| T7.8 | **False** | p.17 uses the minimum. |

## Numerical quick key

| ID | Final answer |
|---|---|
| N7.1 | 5 outstanding, 3 free; send 18–20 |
| N7.2 | ACK 7,7,8,10,11,12; final LFR 12/LAF 16 |
| N7.3 | LAR 26/LFS 30; 4 outstanding, 2 free |
| N7.4 | occupied 5000 B; window 3192→4392 B |
| N7.5 | outstanding 3000 B; effective/sendable 2000 B |
| N7.6 | buffered 6000 B, unsent 2000 B, free 1000 B, effective 2500 B; send 2000 B |
| N7.7 | advertised 6000 B, max 4500 B, effective 1500 B; no 2000 B send |
| N7.8 | window 0→1500 B; Sent 10500; effective 0 B |
| N7.9 | read 3500 B; new advertised 6500 B |
| N7.10 | Sent 18000, Acked 15500, Written 19000; effective 0, unsent 1000, free 6500 B |

---
## Final formula sheet (lecture notation)

| Concept | Formula |
|---|---|
| Frame sender invariant | LFS−LAR≤SWS |
| Receiver invariant | LAF−LFR≤RWS |
| Frame admission | LFR<SeqNum≤LAF |
| Advance receiver | LFR=SeqNumToAck; LAF=LFR+RWS |
| Receive occupancy | LastByteRcvd−LastByteRead |
| AdvertisedWindow | MaxRcvBuffer−(LastByteRcvd−LastByteRead) |
| Outstanding bytes | LastByteSent−LastByteAcked |
| Flow-only EffectiveWindow | AdvertisedWindow−Outstanding |
| Combined MaxWindow | min(CongestionWindow,AdvertisedWindow) |
| Combined EffectiveWindow | MaxWindow−Outstanding |
| Sender-buffer invariant | LastByteWritten−LastByteAcked≤MaxSendBuffer |
| Free sender buffer [derived] | MaxSendBuffer−(LastByteWritten−LastByteAcked) |
| Unsent bytes [derived] | LastByteWritten−LastByteSent |
| Maximum immediate send [derived] | min(unsent,max(0,EffectiveWindow)) |

## Revision checklist
- [ ] Compute SWS/LAR/LFS and permissible frame range.
- [ ] Advance LFR/LAF only for contiguous frames.
- [ ] Distinguish inclusive frame ACK and TCP next-byte ACK.
- [ ] Compute advertised window using receiver buffer.
- [ ] Compute effective window and max permitted data.
- [ ] Handle zero or negative computed effective window.
- [ ] Compute free sender buffer; distinguish write vs transmit.
- [ ] Combine flow and congestion windows and solve timeline.

**Exam note:** The lecture's formulas are simplified buffer models. We explicitly preserve p.9's contiguous interpretation of LFR, keep frame and byte units separate, and do not claim that a negative effective window is a valid new transmission. Additional derived formulas are tagged. Congestion-window evolution is deferred to Part 8.
