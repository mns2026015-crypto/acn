# Networking Concepts (IT514) — Practice Workbook
## Part 4 of 10: Network Layer — IPv4, Fragmentation, Addressing, Subnetting and Forwarding

**Institute:** IIIT Allahabad | M.Tech, Semester 1

**Primary sources:** Lecture 5 — Network Layer Part 1, slides 1–32; Lecture 6 — Network Layer Part 2, slides 36–38 (CIDR).

**PYQ connection:** Q4(b), TTL and header checksum (2 marks). Fragmentation, subnetting and forwarding are important untested topics, not guaranteed predictions. This part includes 10 numericals, 18 MCQs, 8 True/False statements, descriptive answers, algorithms and end-of-part solutions.

**How to use:** Read A, attempt B–D, then check G–I. Source-page numbers refer to the uploaded PDFs. [Beyond notes] identifies supplementary details or derivations. Corrections to slide errors are explicitly identified; they are not silently substituted for the notes.

---

# A. Concept and formula recap

## A4.1 Network layer services (L5 p.2–6)

- Logical addressing of network nodes/interfaces.
- Packet-switched delivery, connectionless service and best-effort service.
- Best effort does **not** guarantee delivery, order, absence of duplicates or bounded delay.
- Congestion control is listed as a network-layer responsibility in the notes.
- Routers connect heterogeneous networks; scalability is an important design requirement.
- Lower layers impose a Maximum Transfer Unit (MTU).

Packet switching involves **forwarding** (choosing the appropriate output interface), **routing** (building the information required to make that choice) and **contention** (buffering packets competing for the same resource). The lecture uses store-and-forward.

## A4.2 IPv4 header (L5 p.7–12)

Redraw the slide 7 diagram in the exam. Each row occupies 32 bits before the variable options and data.

```text
 0          4          8                 16                         31
 +----------+----------+------------------+--------------------------+
 | Version  | HLen/IHL | TOS              | Total Length             |
 +---------------------+---------+-----------------------------------+
 | Identification                | Flags   | Fragment Offset        |
 +---------------------+------------------+--------------------------+
 | TTL                 | Protocol         | Header Checksum          |
 +-------------------------------------------------------------------+
 | Source Address (32 bits)                                          |
 +-------------------------------------------------------------------+
 | Destination Address (32 bits)                                     |
 +-------------------------------------------------------------------+
 | Options (variable) and Padding                                    |
 +-------------------------------------------------------------------+
 | Data (variable)                                                   |
 +-------------------------------------------------------------------+
```

| Field | Width (bits) | Meaning |
|---|---:|---|
| Version | 4 | IP version; 4 for IPv4 |
| HLen / IHL | 4 | Header length in 32-bit words |
| TOS | 8 | Type of service; the lecture uses examples of processing preferences |
| Total Length | 16 | Entire IP datagram, header plus data, in bytes |
| Identification (Ident) | 16 | Identifies fragments belonging to the same original datagram |
| Flags | 3 | Reserved, Don't Fragment (DF), More Fragments (MF) |
| Fragment Offset | 13 | Position of fragment data within the original payload |
| TTL | 8 | Remaining hop allowance in the lecture's model |
| Protocol | 8 | Upper-layer protocol; TCP=6, UDP=17 |
| Header Checksum | 16 | Error detection for the IPv4 header |
| Source Address | 32 | Source IPv4 address |
| Destination Address | 32 | Destination IPv4 address |
| Options and Pad | Variable | Optional information and alignment |

**Correction to L5 p.8:** IHL is the number of **32-bit words**, not 32-byte words as printed. The diagram's 32-bit rows support this interpretation.

[Beyond notes — standard field interpretation and arithmetic]

- Header bytes = IHL × 4.
- Payload bytes = Total Length − header bytes.
- Minimum IHL = 5 (20 bytes); maximum IHL = 15 (60 bytes).
- Maximum total length = 2^16 − 1 = 65,535 bytes.
- TTL is decremented when a router forwards the datagram. If TTL expires, the router discards it. This prevents indefinite routing loops. Normally the router may send ICMP Time Exceeded, subject to ICMP rules.
- IPv4 header checksum covers the header only; changes to TTL require updating the checksum. It uses 16-bit one's complement arithmetic (see L3-DLL p.31–35 for the arithmetic). It is error detection, not error correction.

## A4.3 Fragmentation and reassembly (L5 p.9–11)

Fragmentation splits a datagram when its size exceeds the outgoing link's MTU, provided fragmentation is permitted. All fragments share the original Identification value. The destination reassembles fragments using their offsets, identifiers and MF indicators; incomplete reassembly eventually times out.

| Flag | Function |
|---|---|
| Reserved | Must be zero |
| DF | 1 means do not fragment |
| MF | 1 indicates more original datagram data follows; 0 indicates the last fragment (or an unfragmented packet) |

**Critical discrepancy in the slides:** L5 p.10–11 divides 1400 payload bytes into 512, 512, 376 bytes for an MTU of 512, with byte offsets 0, 512, 1024. That is a simplified payload-capacity example, not the standard IPv4 wire format. With a real link MTU of 512 and a 20-byte IPv4 header, the largest nonfinal data chunk is 488 bytes, not 512.

[Beyond notes — standard IPv4 calculation]

Define H = header length (bytes), D = original payload (bytes), M = link MTU (bytes).

- D = original Total Length − H (if Total Length is given).
- Maximum aligned nonfinal payload P = 8 × floor((M − H)/8).
- Number of fragments (constant header size, ordinary splitting into maximum aligned chunks) = ceil(D/P) when fragmentation is needed. If D ≤ M−H, no fragmentation is needed. A final fragment can use up to M−H bytes, so if the leftover after earlier aligned fragments fits M−H, it can be the final fragment; the simple ceil(D/P) formula can overcount in special non-multiple-of-eight cases. The iterative algorithm in F4.1 is exact.
- Fragment Total Length = H + fragment payload.
- Fragment Offset field = number of preceding original payload bytes / 8.
- All nonfinal fragments must have payload lengths that are multiples of 8 bytes. Final fragment payload need not be a multiple of 8.
- MF = 1 on all but the last original fragment. When refragmenting a fragment with MF=1, even its last subfragment retains MF=1.
- Identification stays unchanged. If DF=1 and fragmentation is necessary, the router drops the packet rather than fragmenting it (typically reports ICMP fragmentation needed).

**Exam convention:** If the question explicitly requests byte offsets, write byte offsets. If it asks for the IPv4 Fragment Offset field, divide by 8. If it follows the slide's simplified payload-capacity convention, state that assumption and do not label the byte-offset value as the actual wire field.

Quick comparison for the slide 10 example (H=20 assumed for standard calculation):

| Interpretation | Data sizes | Byte offsets | Actual field offsets (if aligned) |
|---|---|---|---|
| Slide's simplified 512-byte data capacity | 512,512,376 | 0,512,1024 | 0,64,128 |
| Standard MTU=512 bytes | 488,488,424 | 0,488,976 | 0,61,122 |

The standard fragment total lengths are 508, 508 and 444 bytes; each fits the MTU. The simplified first two fragments would be 532 bytes including the header, exceeding a real 512-byte MTU.

## A4.4 IPv4 addresses and address classes (L5 p.13–21)

IPv4 uses 32 bits in dotted-decimal notation, four octets of 8 bits. IP addresses identify interfaces (see p.28), so a router may have multiple IP addresses. The hierarchical classful structure consists of Net ID and Host ID.

| Class | Leading bits | First octet range | Default mask | Prefix | Host bits |
|---|---|---|---|---|---:|
| A | 0 | 0–127 | 255.0.0.0 | /8 | 24 |
| B | 10 | 128–191 | 255.255.0.0 | /16 | 16 |
| C | 110 | 192–223 | 255.255.255.0 | /24 | 8 |
| D | 1110 | 224–239 | None | — | Multicast |
| E | 1111 | 240–255 | None | — | Reserved/special |

**Slide corrections:** L5 p.16 gives 69.25.36.21's Net ID as 64.0.0.0; it should be 69.0.0.0 under /8. L5 p.17 shows leading bits 110 for class B; correct is 10. L5 p.18's 255 hosts claim is not the usual usable count: a /24 has 256 total addresses and ordinarily 254 usable host addresses. Class A 0/8 and 127/8 are special, not ordinary class A allocations. The listed ranges identify bit patterns, not universally assignable addresses.

- Unicast: destination is one host/interface.
- Multicast: destination is a group.
- Limited broadcast: 255.255.255.255, local broadcast scope.
- Loopback: 127.x.y.z.
- [Beyond notes] IPv4 private ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.

## A4.5 Subnetting (L5 p.22–26)

Subnetting introduces another level of addressing hierarchy:

```text
Original:  [ Network ID |             Host ID             ]
Subnetted: [ Network ID | Subnet ID |       Host ID       ]
Mask:      [       all ones        |      all zeros      ]
```

To determine whether two addresses A and B are on the same subnet with common mask M:

1. Calculate A & M.
2. Calculate B & M.
3. If both results match, they are on the same subnet.

This is precisely the procedure on L5 p.26. Do not confuse matching classful networks with matching subnet IDs.

[Beyond notes — calculation shortcuts and standard subnet conventions]

For a prefix /p:

- Host bits h = 32 − p.
- Total addresses = 2^h.
- Usable host addresses = 2^h − 2 for ordinary subnets (/30 or larger address blocks). Special /31 and /32 uses are exceptions.
- Network address = IP & mask.
- Broadcast address = network address OR inverse mask.
- First usable = network + 1; last usable = broadcast − 1 for ordinary subnets.
- Block size in the first non-255 mask octet = 256 − that octet. Round the corresponding IP octet down to the closest block boundary, then zero all following octets for the network address.
- If s bits are borrowed from the original host part, number of equal subnets = 2^s (modern convention).

| Prefix | Mask | Total addresses | Usable hosts |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65536 | 65534 |
| /20 | 255.255.240.0 | 4096 | 4094 |
| /23 | 255.255.254.0 | 512 | 510 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

## A4.6 CIDR and supernetting (L6 p.36–38)

CIDR = Classless Inter-Domain Routing. An address block is written a.b.c.d/p, where p is the number of prefix bits. The prefix length is not restricted to class boundaries. ISPs can allocate smaller blocks and summarize routes, reducing routing-table size.

[Beyond notes — aggregation calculation] To combine equal-sized adjacent networks into a single exact aggregate, find their common binary prefix. The blocks must be contiguous, aligned and form a power-of-two number of equal-sized blocks. For example, four aligned /24 blocks combine into a /22. Do not advertise a broader block as an exact aggregate if it includes unintended addresses.

## A4.7 Routing vs forwarding (L5 p.27–30)

| Routing | Forwarding |
|---|---|
| Builds and maintains routing/forwarding tables | Uses the table to select an output interface or next hop |
| Determines the paths | Moves individual packets |
| Example: Dijkstra, distance vector (L6) | Example: direct delivery, next hop, default router |

Lecture p.30 algorithm: if destination Net ID matches one of the router's own interfaces, deliver directly; otherwise, if the routing table contains the destination Net ID, deliver to the next hop; else use the default router.

[Beyond notes — CIDR forwarding] When multiple prefixes match, choose the **longest matching prefix** (largest prefix length), not the first row or the largest network. The default route 0.0.0.0/0 matches every destination but has the least specificity. If no matching route or default exists, the packet cannot be forwarded.

---

# B. Numericals — attempt before checking the solutions

Use standard IPv4 semantics unless explicitly told otherwise. All headers are fixed at the stated length, with no copied/noncopied option complications. No fragmentation unless needed.

### N4.1 — Header arithmetic (Easy, 2 marks)
An IPv4 datagram has IHL=7 and Total Length=980 bytes. Find header size, options-plus-padding size, and payload size.

### N4.2 — TTL and protocol field (Easy, 2 marks)
A packet leaves its source with TTL=9 and Protocol=17. It is forwarded by four routers. Find the resulting TTL, identify the upper-layer protocol, and state whether the header checksum must be updated.

### N4.3 — Basic fragmentation (PYQ-level, 4 marks)
A datagram of Total Length=4000 bytes, IHL=5, Identification=321, DF=0 must traverse a link with MTU=1500 bytes. Calculate original payload and the payload size, total length, byte offset, actual Fragment Offset field and MF of each fragment. Find the total bytes transmitted at the IP layer.

### N4.4 — MTU not divisible after header subtraction (Hard, 4 marks)
A datagram contains 1400 data bytes and a 20-byte header. The link MTU is 625 bytes. DF=0 and Identification=87. Find all fragments with data length, total length, offset field and MF. Explain why the first payload is not 605 bytes.

### N4.5 — Refragmentation (Hard, 4 marks) [Beyond notes]
An incoming IPv4 fragment contains 1480 payload bytes, 20 header bytes, Identification=75, Fragment Offset=185 and MF=1. The next link has MTU=620 bytes and DF=0. Find the new fragments' payloads, total lengths, offsets and MF flags. Offsets must be relative to the original datagram, not the incoming fragment.

### N4.6 — Classful addressing (Easy, 3 marks)
For 73.18.44.9, 172.20.93.11 and 203.0.113.77, determine the class, default mask, Net ID and Host ID using classful addressing.

### N4.7 — Find subnet boundaries (PYQ-level, 3 marks)
For 192.168.14.77/27, calculate mask, network address, broadcast, first and last usable address, and number of usable hosts. [Beyond notes: broadcast/host arithmetic]

### N4.8 — Same subnet? (Medium, 2 marks)
With mask 255.255.255.192, determine whether A=172.18.9.34, B=172.18.9.63 and C=172.18.9.64 share the same subnet. Show the AND result and state whether each address is a usable host address. [Beyond notes: host address qualification]

### N4.9 — Subnet design (Hard, 4 marks) [Beyond notes]
An organization has 192.168.50.0/24. It needs at least six equal-sized subnets supporting at least 25 usable hosts each. Find borrowed bits, new prefix/mask, total subnets and usable hosts per subnet. List the first six subnets with usable ranges and broadcasts.

### N4.10 — CIDR aggregation and forwarding (Hard, 4 marks)
A router learns four contiguous blocks: 10.20.40.0/24 through 10.20.43.0/24. Find the exact aggregate. Its forwarding table is below. For destinations 10.20.41.7, 10.20.40.8, 10.20.44.9 and 192.0.2.4, identify the selected next hop. [Beyond notes: longest prefix match]

| Prefix | Next hop/interface |
|---|---|
| 10.20.0.0/16 | R1 |
| 10.20.40.0/22 | R2 |
| 10.20.41.0/24 | R3 |
| 0.0.0.0/0 | R4 |

---

# C. MCQs — one correct answer each

### M4.1
Which is NOT guaranteed by best-effort IP delivery?
A. Logical addressing  
B. Reliable in-order delivery  
C. Packet switching  
D. Connectionless service

### M4.2
IHL=6 indicates a header of:
A. 6 bytes  
B. 20 bytes  
C. 24 bytes  
D. 48 bytes

### M4.3
An IPv4 packet has Total Length=1000 bytes and IHL=5. Its payload is:
A. 980 bytes  
B. 1000 bytes  
C. 995 bytes  
D. 960 bytes

### M4.4
Which field is used to prevent packets from circulating indefinitely?
A. TOS  
B. Identification  
C. Protocol  
D. TTL

### M4.5
Which Protocol number identifies TCP in the IPv4 header?
A. 17  
B. 6  
C. 4  
D. 32

### M4.6
Which IPv4 field identifies fragments belonging to the same original datagram?
A. Identification  
B. TTL  
C. Header Length  
D. TOS

### M4.7
A link MTU is 1000 bytes and an IPv4 header is 20 bytes. Maximum aligned nonfinal payload is: [Beyond notes]
A. 980 bytes  
B. 1000 bytes  
C. 976 bytes  
D. 984 bytes

### M4.8
A fragment starts 960 bytes into the original payload. Its IPv4 Fragment Offset field is: [Beyond notes]
A. 960  
B. 60  
C. 480  
D. 120

### M4.9
An oversized IPv4 datagram has DF=1. What should the router do? [Beyond notes]
A. Fragment normally  
B. Discard rather than fragment  
C. Set MF=0 and forward regardless of MTU  
D. Remove the header

### M4.10
What does MF=0 indicate?
A. The fragment is always the first  
B. A checksum error occurred  
C. No original datagram data follows this fragment  
D. Fragmentation is prohibited

### M4.11
The default subnet mask for 180.14.2.7 under classful addressing is:
A. 255.255.0.0  
B. 255.0.0.0  
C. 255.255.255.0  
D. 255.255.255.255

### M4.12
Which is a class D address?
A. 192.20.4.1  
B. 10.0.4.1  
C. 175.5.4.1  
D. 230.1.2.3

### M4.13
A /28 ordinary subnet has how many usable host addresses? [Beyond notes]
A. 16  
B. 14  
C. 30  
D. 28

### M4.14
Network address of 192.168.7.141/26 is:
A. 192.168.7.64  
B. 192.168.7.141  
C. 192.168.7.128  
D. 192.168.7.192

### M4.15
Which operation is used to find the network/subnet portion of an IP address?
A. Bitwise AND with the mask  
B. XOR with the mask  
C. Addition of the mask  
D. Bitwise OR with the mask

### M4.16
The exact aggregate of aligned 198.51.100.0/24 and 198.51.101.0/24 is: [Beyond notes]
A. 198.51.100.0/25  
B. 198.51.100.0/22  
C. 198.51.101.0/24  
D. 198.51.100.0/23

### M4.17
Three matching prefixes are /8, /16 and /24. Which is chosen by longest prefix matching? [Beyond notes]
A. /8  
B. /24  
C. /16  
D. All three simultaneously

### M4.18
Which statement correctly describes forwarding?
A. It is identical to computing all shortest paths.  
B. It always broadcasts a packet.  
C. It uses routing information to choose an appropriate output interface.  
D. It changes all IP addresses to MAC addresses.

---

# D. True/False (0.5 mark each)

- T4.1: The IPv4 Total Length field includes both header and payload.
- T4.2: An IHL of 5 represents a 40-byte header.
- T4.3: All fragments of one original datagram retain its Identification value.
- T4.4: An IPv4 fragment's actual offset field measures individual bytes. [Beyond notes]
- T4.5: The last original fragment must always have MF=1.
- T4.6: Two IP addresses in the same classful network must also be in the same subnet.
- T4.7: Every router interface can have its own IP address.
- T4.8: Under CIDR longest-prefix matching, a matching /24 is preferred over a matching /16. [Beyond notes]

---

# E. Short descriptive questions and exam-ready model answers

### S4.1 — List the services provided by the network layer. (3 marks)
The network layer provides logical addressing, packet-switched connectionless best-effort delivery and routing/forwarding across interconnected networks. It also addresses contention and congestion. Best effort implies packets may be lost, delayed, duplicated or delivered out of order. (Award: 1 for addressing and switching, 1 for best effort, 1 for routing/congestion.)

### S4.2 — Explain TTL and header checksum. (2 marks)
**TTL:** limits a datagram's lifetime in the network. It is decremented during forwarding; expiry causes discarding, preventing indefinite looping. **Header checksum:** detects errors in the IPv4 header. [Beyond notes: standard detail] Since the header changes when TTL decreases, the checksum is updated. It does not protect the payload. (1 mark each.)

### S4.3 — Explain Identification, Flags and Fragment Offset. (3 marks)
Identification associates fragments with their original datagram. Flags contain the reserved zero bit, DF (prohibits fragmentation), and MF (indicates more original data follows). Fragment Offset identifies a fragment's position for reassembly; [Beyond notes] the actual IPv4 field is measured in units of eight bytes relative to the original payload. (1 mark each.)

### S4.4 — Why is fragmentation required? Explain reassembly. (3 marks)
Different networks support different MTUs. If an IP datagram exceeds the outgoing link's MTU and fragmentation is allowed, it is split into smaller fragments. Each retains the original Identification and carries its fragment position and MF indication. At the destination, these fields allow reassembly; missing fragments cause reassembly to eventually fail. (1 for motivation, 1 for fields, 1 for reassembly.)

### S4.5 — Distinguish IPv4 unicast, multicast and broadcast. (2 marks)
Unicast addresses identify one destination. Multicast addresses identify a group of receivers (class D address pattern). Broadcast addresses target all hosts in the relevant broadcast scope; 255.255.255.255 is the limited broadcast address. (Award proportional credit for three correct definitions.)

### S4.6 — Explain subnetting and subnet masks. (3 marks)
Subnetting adds an intermediate hierarchical field, the Subnet ID, between the Net ID and Host ID. A subnet mask uses ones for the network/subnet portion and zeros for the host portion. Bitwise AND of an IP address and mask gives the subnet network address. Equal masked results for two addresses using the same mask indicate they belong to the same subnet. (1 mark each for hierarchy, mask, AND test.)

### S4.7 — Why is classful addressing inefficient? How does CIDR help? (3 marks)
Classful addressing permits only a few fixed network sizes, causing wasted addresses and insufficient class B networks. CIDR permits an arbitrary prefix length, enabling allocations tailored to actual network size. Multiple networks can be summarized under a common prefix, reducing routing-table entries. (1 problem, 1 flexible allocation, 1 aggregation.)

### S4.8 — Routing vs forwarding. (2 marks)
Routing builds and maintains tables that determine paths and next hops. Forwarding consults those tables and sends a received packet through the appropriate output interface. Routing determines the path; forwarding applies the decision to each packet. (1 mark each.)

### S4.9 — Distinguish physical and logical addresses. (2 marks)
A physical address (MAC, NIC or Ethernet address in L5 p.27 terminology) identifies an interface at the data-link layer. A logical address (IPv4/IPv6) is used at the network layer for addressing and forwarding across interconnected networks. [Beyond notes] MAC addresses may be locally administered, so not every MAC is globally unique. (1 mark each.)

### S4.10 — Explain longest prefix matching. (3 marks) [Beyond notes]
A destination can match several CIDR prefixes in a forwarding table. For each entry, AND the destination with that entry's mask; if the result equals the entry's network address, it matches. Select the matching prefix with the largest prefix length. If none other matches, use the default route if available. (1 match test, 1 specificity, 1 default.)

---

# F. Pseudocode and derivations

## F4.1 — Fragmentation algorithm [Beyond notes — exact standard arithmetic]

```text
Fragment(D, H, M, Ident, DF, OriginalOffset, OriginalMF):
    if D + H <= M: return original datagram/fragment
    if DF == 1: discard; return
    P = 8 * floor((M - H) / 8)
    if P <= 0: report failure; return
    remaining = D
    sent = 0
    while remaining > 0:
        if remaining <= M - H:
            chunk = remaining
        else:
            chunk = P
        offset = OriginalOffset + sent / 8
        MF = 1 if remaining > chunk or OriginalMF == 1 else 0
        emit fragment(Ident, H + chunk, offset, MF, chunk)
        sent = sent + chunk
        remaining = remaining - chunk
```

Assumes a valid original fragment, fixed header size, byte payload and no IPv4 options requiring special copying. OriginalOffset is already in 8-byte units. A newly created datagram has OriginalOffset=0 and OriginalMF=0. The conditional final chunk avoids incorrectly adding an extra fragment when the final unaligned data fits the MTU.

**Why the multiple of 8?** Since the offset is encoded in 8-byte units, the next fragment's starting position must be divisible by 8. The current nonfinal payload must therefore be a multiple of 8. The last payload does not have to establish another starting position.

## F4.2 — Subnet test (L5 p.26)

```text
SameSubnet(A, B, M):
    if (A & M) == (B & M):
        return true
    else:
        return false
```

## F4.3 — Forwarding algorithm (L5 p.30)

```text
Forward(packet):
    if destination Net ID matches one of my interface Net IDs:
        deliver directly on that interface
    else if destination Net ID occurs in forwarding/routing table:
        deliver to next hop using the listed output interface
    else:
        deliver to default router (if configured)
```

## F4.4 — Longest prefix match [Beyond notes]

```text
best = none
for each entry in forwarding_table:
    if (destination & entry.mask) == entry.network:
        if best is none or entry.prefix_length > best.prefix_length:
            best = entry
if best is none: discard/report no route
else: forward using best.next_hop or direct interface
```

## F4.5 — Derive subnet capacity [Beyond notes]

An IPv4 address has 32 bits. With prefix p, exactly h=32−p bits remain variable. Each bit has two values, so there are 2^h addresses. For an ordinary broadcast-capable subnet, the all-zero host part identifies the network and the all-one host part identifies its broadcast. Thus usable hosts = 2^h−2. For a parent prefix /q divided into /p subnets, p−q bits distinguish the subnets, so their count is 2^(p−q). Special /31 and /32 cases are not covered by the ordinary host formula.

---
# G. Full numerical solutions

## N4.1 — Header arithmetic

IHL counts 32-bit words (4 bytes each).

1. Header = 7 × 4 = 28 bytes.
2. Options + padding = 28 − 20 = 8 bytes.
3. Data = 980 − 28 = 952 bytes.

**Final: header 28 B, options + padding 8 B, payload 952 B.** Check: 20+8+952=980 B.

## N4.2 — TTL and Protocol

1. Each successful router forwarding decrements TTL by one.
2. Remaining TTL = 9 − 4 = 5.
3. Protocol 17 denotes UDP (L5 p.12).
4. TTL is part of the IPv4 header; its modification requires updating the IPv4 header checksum. [Beyond notes: checksum update]

**Final: TTL=5, UDP, checksum updated.** Check: TTL sequence 9 → 8 → 7 → 6 → 5.

## N4.3 — Basic fragmentation

1. H = 5 × 4 = 20 B. Original payload D = 4000 − 20 = 3980 B.
2. Maximum nonfinal payload P = 8 × floor((1500−20)/8) = 8 × 185 = 1480 B.
3. Split 3980 = 1480 + 1480 + 1020. Each gets a 20-byte header.
4. Byte offsets are 0, 1480, 2960. Divide each by 8 for the encoded field.

| Fragment | Ident | Payload (B) | Total Length (B) | Byte offset | Offset field | MF | DF |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 321 | 1480 | 1500 | 0 | 0 | 1 | 0 |
| 2 | 321 | 1480 | 1500 | 1480 | 185 | 1 | 0 |
| 3 | 321 | 1020 | 1040 | 2960 | 370 | 0 | 0 |

Total IP bytes = 1500+1500+1040 = 4040 B.

**Final: 3 fragments; offset fields 0,185,370; MF=1,1,0; 4040 B total.** Check: payload sum 3980; original total plus two extra 20-byte headers = 4040.

## N4.4 — Unaligned MTU

1. MTU − H = 625−20 = 605 B.
2. P = 8 × floor(605/8) = 8 × 75 = 600 B. The five remaining bytes cannot be used in a nonfinal fragment because the next offset must align to eight bytes.
3. Split 1400 = 600 + 600 + 200 B.
4. Offsets: 0,600,1200 bytes, or 0,75,150 in the actual field.

| Fragment | Ident | Payload (B) | Total Length (B) | Byte offset | Offset field | MF |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 87 | 600 | 620 | 0 | 0 | 1 |
| 2 | 87 | 600 | 620 | 600 | 75 | 1 |
| 3 | 87 | 200 | 220 | 1200 | 150 | 0 |

**Final: 3 fragments with Total Lengths 620,620,220 B and offsets 0,75,150.** Check: all totals ≤625; data sum=1400 B; 1460 B total IP bytes = original 1420 + 40 additional header bytes.

## N4.5 — Refragmentation [Beyond notes]

1. Incoming fragment begins at byte 185 × 8 = 1480 of the original payload.
2. Next-link payload capacity = 620−20 = 600 B, which is divisible by 8.
3. Split the incoming 1480 B into 600+600+280 B.
4. Add the original offset 185 to local offsets 0,75,150.
5. Since incoming MF=1, more original data follows these subfragments; **all three retain MF=1**.

| Subfragment | Ident | Payload (B) | Total Length (B) | Original byte offset | Offset field | MF |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 75 | 600 | 620 | 1480 | 185 | 1 |
| 2 | 75 | 600 | 620 | 2080 | 260 | 1 |
| 3 | 75 | 280 | 300 | 2680 | 335 | 1 |

**Final: 3 subfragments with offsets 185,260,335 and MF=1,1,1.** Check: 1480+600+600+280=2960, exactly the end of the incoming fragment's original payload interval (exclusive). Every new length fits 620 B.

## N4.6 — Classful addressing

Compare the first octet to the class ranges. Apply the default mask using bitwise AND; the Host ID is the remaining host portion, displayed in dotted decimal with the Net ID bits zeroed.

| IP address | Class | Default mask | Net ID | Host ID |
|---|---|---|---|---|
| 73.18.44.9 | A | 255.0.0.0 | 73.0.0.0 | 0.18.44.9 |
| 172.20.93.11 | B | 255.255.0.0 | 172.20.0.0 | 0.0.93.11 |
| 203.0.113.77 | C | 255.255.255.0 | 203.0.113.0 | 0.0.0.77 |

**Final:** A, B, C respectively, with the Net IDs and Host IDs above. Check: bitwise OR of each Net ID and Host ID reproduces the IP address. This is a classful exercise, not a claim that these are currently assigned networks.

## N4.7 — /27 subnet boundary

1. /27 = 24 complete network bits plus 3 bits in the last octet. Mask last octet = 11100000₂ = 224. Mask = 255.255.255.224.
2. Block size = 256−224 = 32. The last octet 77 falls in block 64–95.
3. Binary check: 77 = 01001101₂; AND 11100000₂ = 01000000₂ = 64.
4. Set all five host bits to 1 for the broadcast: 64+31=95.
5. Total addresses = 2^5=32; usable =32−2=30.

| Property | Answer |
|---|---|
| Network | 192.168.14.64/27 |
| Mask | 255.255.255.224 |
| Broadcast | 192.168.14.95 |
| First usable | 192.168.14.65 |
| Last usable | 192.168.14.94 |
| Usable hosts | 30 |

**Final:** network .64, broadcast .95, usable .65–.94, 30 hosts. Check: 94−65+1=30.

## N4.8 — Same subnet using AND

Mask = 255.255.255.192 = /26. Last-octet mask in binary is 11000000₂.

| Address | Last octet | AND 11000000 | Net ID | Host status |
|---|---|---|---|---|
| A: 172.18.9.34 | 00100010 | 00000000 | 172.18.9.0 | Usable |
| B: 172.18.9.63 | 00111111 | 00000000 | 172.18.9.0 | Broadcast, not usable |
| C: 172.18.9.64 | 01000000 | 01000000 | 172.18.9.64 | Network, not usable |

**Final:** A and B share the same subnet; C belongs to the next subnet. Only A is usable as an ordinary host address. Check: block size 64, so .0–.63 and .64–.127 are distinct blocks.

## N4.9 — Subnet design [Beyond notes]

1. Need at least 6 subnets. Borrow s bits such that 2^s ≥ 6. Since 2^2=4 and 2^3=8, borrow 3 bits.
2. New prefix = /24 + 3 = /27. Mask = 255.255.255.224.
3. Host bits remaining = 32−27=5. Usable hosts=2^5−2=30, sufficient for 25.
4. Eight total subnets, each with block size 32. First six are:

| Subnet | Network (/27) | First usable | Last usable | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.50.0 | .1 | .30 | .31 |
| 2 | 192.168.50.32 | .33 | .62 | .63 |
| 3 | 192.168.50.64 | .65 | .94 | .95 |
| 4 | 192.168.50.96 | .97 | .126 | .127 |
| 5 | 192.168.50.128 | .129 | .158 | .159 |
| 6 | 192.168.50.160 | .161 | .190 | .191 |

The two remaining subnets begin at .192 and .224. Dotted suffixes in the table use the common prefix 192.168.50.

**Final: /27, 3 borrowed bits, 8 subnets, 30 usable hosts each.** Check: 8×32=256 addresses; /26 would provide only 4 subnets, while /28 would provide only 14 usable hosts each.

## N4.10 — CIDR and forwarding

### Aggregation

The first two octets are common. Compare the third octet in binary:

```text
40 = 00101000
41 = 00101001
42 = 00101010
43 = 00101011
     001010xx  (six common bits)
```

Total common prefix length = 16+6=22. The first block is aligned (40 divisible by 4). Aggregate = **10.20.40.0/22**, mask 255.255.252.0, range 10.20.40.0–10.20.43.255. It contains 1024 addresses, exactly four /24 blocks.

### Longest prefix matching [Beyond notes]

| Destination | Matching prefix lengths | Longest match | Next hop |
|---|---|---|---|
| 10.20.41.7 | /16, /22, /24, /0 | /24 | R3 |
| 10.20.40.8 | /16, /22, /0 | /22 | R2 |
| 10.20.44.9 | /16, /0 | /16 | R1 |
| 192.0.2.4 | /0 | /0 | R4 |

**Final:** aggregate 10.20.40.0/22; next hops R3, R2, R1, R4 respectively. Check using mask 252 on third octets: 40 & 252 = 40, 41 & 252 = 40, 44 & 252 = 44; the third destination does not match /22.

---

# H. Quick revision and common mistakes

| Task | Formula or rule |
|---|---|
| Header bytes | IHL × 4 |
| Payload | Total Length − Header bytes |
| Max aligned nonfinal fragment data | 8 × floor((MTU − H)/8) |
| Fragment total length | Header + fragment payload |
| Offset field | Preceding original data bytes / 8 |
| MF | 1 if further original data follows; otherwise 0 |
| TTL | Initial TTL − successful router forwards |
| Network address | IP & mask |
| Broadcast | Network OR inverse mask |
| Total addresses (/p) | 2^(32−p) |
| Usable hosts (ordinary subnet) | 2^(32−p)−2 |
| Equal subnets | 2^(borrowed bits) |
| Block size | 256−relevant mask octet |
| Forwarding | Direct, next hop, default (L5); longest prefix (CIDR extension) |

### Exam traps

- MTU is the maximum IP datagram size including the IP header, not just payload. Distinguish the slide's simplified interpretation.
- Original Total Length and original data size are different inputs.
- Do not count an original header in the fragment offset; offsets refer to original payload.
- A nonfinal fragment payload must align to eight bytes. A final fragment need not.
- Refragmentation must preserve the original datagram's coordinate system and MF semantics.
- IPv4 header checksum is not a payload checksum.
- An IP address identifies an interface, not necessarily a whole device.
- Same classful network is not proof of same subnet.
- A /27 has 32 addresses but only 30 ordinary usable host addresses.
- The longest matching prefix is not necessarily the first forwarding-table row.

### Self-check

- [ ] I can redraw the IPv4 header and explain all major fields.
- [ ] I can calculate IHL, payload length, TTL and checksum purpose.
- [ ] I can solve fragmentation with a nonaligned MTU and refragmentation.
- [ ] I can distinguish byte offset from the encoded offset field.
- [ ] I can identify class, default mask, Net ID and Host ID.
- [ ] I can solve subnet boundaries, host capacity and subnet design.
- [ ] I can calculate exact CIDR aggregates and select the correct route.
- [ ] I can write the lecture's forwarding pseudocode and explain routing vs forwarding.

---

# I. Answer keys (end of Part 4)

## I4.1 Numerical key

| Question | Marks | Final answer |
|---|---:|---|
| N4.1 | 2 | 28 B header, 8 B options/padding, 952 B data |
| N4.2 | 2 | TTL 5, UDP, checksum updated |
| N4.3 | 4 | Payloads 1480/1480/1020; offsets 0/185/370; MF 1/1/0; total 4040 B |
| N4.4 | 4 | Payloads 600/600/200; offsets 0/75/150; MF 1/1/0 |
| N4.5 | 4 | Payloads 600/600/280; offsets 185/260/335; MF all 1 |
| N4.6 | 3 | Classes A/B/C; Net IDs 73.0.0.0,172.20.0.0,203.0.113.0 |
| N4.7 | 3 | /27 mask .224; net .64; broadcast .95; usable .65–.94 (30) |
| N4.8 | 2 | A and B same subnet; C different; A only usable host |
| N4.9 | 4 | /27, 3 borrowed bits, 8 subnets, 30 usable hosts each |
| N4.10 | 4 | 10.20.40.0/22; R3/R2/R1/R4 |
| Total | 32 | |

## I4.2 MCQ key and explanations

| Q | Answer | Explanation |
|---|---|---|
| M4.1 | B | Best-effort IP does not guarantee reliable or ordered delivery. |
| M4.2 | C | IHL=6 means six 4-byte words: 24 bytes. |
| M4.3 | A | Header=20 B; payload=1000−20=980 B. |
| M4.4 | D | TTL expires after forwarding decrements, preventing indefinite looping. |
| M4.5 | B | L5 p.12 lists TCP=6 and UDP=17. |
| M4.6 | A | Identification associates fragments from the original datagram. |
| M4.7 | C | 8×floor(980/8)=976 B. |
| M4.8 | D | Offset field =960/8=120. |
| M4.9 | B | DF prohibits fragmentation; the oversized datagram is dropped. |
| M4.10 | C | MF=0 indicates no further data from that original datagram follows. |
| M4.11 | A | First octet 180 is class B, default /16. |
| M4.12 | D | First octet 230 lies in class D (224–239). |
| M4.13 | B | Four host bits produce 16 total addresses; 14 ordinary usable hosts. |
| M4.14 | C | /26 blocks start .0,.64,.128,.192; .141 belongs to .128. |
| M4.15 | A | L5's subnet test uses bitwise AND. |
| M4.16 | D | The two adjacent aligned /24s share a /23 prefix. |
| M4.17 | B | /24 has the most matching prefix bits. |
| M4.18 | C | Forwarding selects the outgoing interface using table information. |

## I4.3 True/False key

| Q | Answer | Justification |
|---|---|---|
| T4.1 | True | Total Length includes header and data. |
| T4.2 | False | 5×4=20 bytes. |
| T4.3 | True | Identification is preserved so fragments can be associated for reassembly. |
| T4.4 | False | Actual IPv4 offset field counts 8-byte units; slides display byte offsets. |
| T4.5 | False | Final original fragment has MF=0. |
| T4.6 | False | Subnetting divides a classful network into multiple subnet IDs. |
| T4.7 | True | L5 p.28 assigns IP addresses to interfaces. |
| T4.8 | True | /24 is more specific than /16 when both match. |

**End of Part 4.** Next: Part 5 — Dijkstra, Bellman-Ford, distance-vector updates, count-to-infinity, link-state pseudocode and correctness proof. The complete workbook can be compiled into a printable document after all parts are finished.
