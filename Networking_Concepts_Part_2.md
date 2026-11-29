# Networking Concepts (IT514) — Practice Workbook
## Part 2 of 10: Physical Layer

**IIIT Allahabad | M.Tech | End-sem preparation**  
**Primary source:** `Lecture_3_Physical_Layer(1).pdf` (69 slides). Page numbers below refer to PDF pages, which match the slide numbers.  
**PYQ relevance:** Q3(a–b), 3/40 marks (7.5%). Additional topics are practice predictions, not guaranteed marks.

**Contents:** A. Concept recap · B. 10 numericals · C. 18 MCQs · D. 8 True/False · E. Short answers · F. Derivations and encoding procedure · G. Worked numerical solutions · H. Answer keys and final revision.

**Notation and assumptions:** Use the lecture's H = bandwidth (Hz), D = baud (symbols/s), V = number of levels, C = capacity (bps), R = actual data rate (bps), T = period, f = frequency, A = amplitude, θ = phase. For logarithms, log₂ is base 2 and log₁₀ is base 10. Use decimal k = 1000, M = 10⁶, G = 10⁹. For every waveform, initial state is specified. `+`, `−`, `0` denote positive, negative, and zero voltage; `H` and `L` in waveform tables mean high and low voltage (not channel bandwidth).

**Source integrity:** The lecture is the main source. Material not explicitly provided is marked **[Beyond notes]**, including derived formulas. A few slide inconsistencies are identified rather than silently copied. The questions are new practice variants, not copied PYQs. For encoding, use the lecturer's conventions, which may differ from other textbooks.

---

# A. Concept and formula recap

## A2.1 Physical layer and communication basics (pp. 2–18)

Physical layer services:

- Converts bits into signals and signals back into bits.
- Defines the network topology, communication medium and interface type.
- Facilitates parallel and serial communication.
- Guided medium: twisted pair, coaxial cable, optical fibre. Unguided medium: radio waves, microwaves, infrared, visible light.
- Topologies: bus, ring, star, tree, mesh and their combinations.
- Communication channel: logical point-to-point connection between source and destination.

| Data | Signal | Lecture example |
|---|---|---|
| Digital | Analog | Modem/mobile communication |
| Digital | Digital | LAN |
| Analog | Analog | Telephone |
| Analog | Digital | Voice over internet |

Analog signals have continuously varying values; the slides describe digital signals as discrete in time and value. Encoding produces digital signal elements; modulation changes carrier characteristics to represent data. Analog transmission uses amplifiers that boost signal energy (and may amplify noise). Digital transmission uses repeaters to recover the data pattern and regenerate a signal, preventing cumulative noise in the ideal regeneration model.

**Bandwidth vs spectrum (p. 8):** bandwidth is a frequency range, H = f_max − f_min in Hz. Spectrum is a portion of electromagnetic frequencies; the slide discusses spectrum allocated by regulators. Do not confuse bandwidth in Hz here with the bit-rate capacity in Mbps used in Part 1.

## A2.2 Signal parameters (pp. 19–24)

A sinusoidal signal is represented as:

$$s(t)=A\sin(2\pi ft+\theta)$$

| Parameter | Definition / formula | Unit |
|---|---|---|
| A | Peak amplitude | V, for a voltage signal |
| f | Frequency; f = 1/T | Hz |
| T | Period; T = 1/f | s |
| θ | Phase shift | rad or degrees |
| λ | Wavelength; λ = vT = v/f | m |
| v | Propagation speed | m/s |

For free space, use c = 3 × 10⁸ m/s (300 m/µs). For other media, use the specified v.

**Time domain** displays signal amplitude versus time. **Frequency domain** displays its frequency components. A periodic signal may be represented in terms of sinusoidal components (Fourier representation, p. 21).

## A2.3 Transmission impairments (pp. 25–27, 68)

| Impairment | Explanation |
|---|---|
| Attenuation | Reduction in signal strength |
| Delay distortion | Components arrive with different delays |
| Noise | Unwanted signal energy |
| Interference | Other signals affect reception |
| Multipath fading | Multiple propagation paths cause signal variations |

Multipath dispersion can cause inter-symbol interference (ISI). The lecture additionally lists shadowing, reflection, refraction, scattering, diffraction and Doppler spread. Analog reception must reproduce signal details accurately, whereas digital reception needs to distinguish the discrete levels.

## A2.4 Bit rate, baud and signal levels (pp. 9, 28–29, 35, 47)

- Bit rate R: number of information bits per second in the specified uncoded symbol model.
- Baud D: number of signal elements (symbols) transmitted per second.
- V: number of distinct signal levels in the Nyquist model.

The slide calls baud the number of signal changes per second. **[Beyond notes — precision]** Baud counts symbol intervals, even if consecutive symbols have equal values and cause no voltage transition. This distinction matters in NRZ-I and AMI.

For ordinary fixed-length binary mapping with V = 2ᵏ equally usable levels, each symbol represents k = log₂ V bits:

$$R=D\log_2 V$$

$$D=\frac{R}{\log_2 V}$$

| V | Bits per symbol | Example |
|---:|---:|---|
| 2 | 1 | Binary signaling |
| 4 | 2 | Four-level signaling |
| 8 | 3 | Eight-level signaling |
| 16 | 4 | Sixteen-level signaling |
| 32 | 5 | Thirty-two-level signaling |
| 64 | 6 | Sixty-four-level signaling |
| 256 | 8 | 256-level signaling |

**Important:** The above mapping is not the bit-rate rule for every line code. AMI uses three voltage levels but encodes one bit per bit interval; Manchester uses two half-bit signal elements per information bit. Follow the stated encoding scheme.

## A2.5 Nyquist theorem (pp. 28–29) — highest PYQ priority

Assuming an ideal noiseless band-limited channel of bandwidth H Hz and V signal levels:

$$\boxed{C=2H\log_2 V\quad\text{bps}}$$

The ideal maximum symbol rate is D_max = 2H baud. The slide also discusses reconstruction with 2H samples/s. Sampling rate and symbol rate are distinct concepts, despite the same factor of 2 appearing in this model.

For an actual data rate R:

$$R\le 2H\log_2 V,\qquad D\le 2H$$

**[Beyond notes — rearrangements of lecture formula]**

$$H_{min}=\frac{R}{2\log_2 V},\qquad V\ge 2^{R/(2H)}$$

If an integer number of bits per symbol is required, choose k = ceil(R/(2H)) and V = 2ᵏ. If a question explicitly permits arbitrary integer levels, its mathematical Nyquist lower bound is ceil(2^(R/(2H))).

**Exam wording:** If asked whether the signal can be transmitted without distortion, state whether it satisfies the ideal Nyquist bound. This is a theoretical feasibility test, not a guarantee for a real noisy channel.

## A2.6 Shannon channel capacity (pp. 30–32)

Assuming the noisy-channel model in the lecture (thermal noise):

$$\boxed{C=H\log_2(1+SNR)}$$

SNR must be a linear power ratio, not a dB value.

$$SNR=\frac{\text{Signal Power}}{\text{Noise Power}}$$

$$\boxed{SNR_{dB}=10\log_{10}(SNR)}$$

**[Beyond notes — rearrangements]**

$$SNR=10^{SNR_{dB}/10}$$

$$SNR_{min}=2^{R/H}-1$$

$$H_{min}=\frac{R}{\log_2(1+SNR)}$$

| SNR in dB | Linear power ratio |
|---:|---:|
| 0 | 1 |
| 10 | 10 |
| 20 | 100 |
| 30 | 1000 |
| 40 | 10000 |

**Slide 32 discrepancy:** For H = 3400 Hz and SNR = 40 dB, the notes print 44.8 kbps. Applying the stated formula exactly gives 3400 log₂(10001) ≈ 45.179 kbps. Use the formula and show your arithmetic.

## A2.7 Nyquist vs Shannon

| Property | Nyquist | Shannon |
|---|---|---|
| Channel model | Noiseless | Noisy |
| Formula | C = 2H log₂ V | C = H log₂(1+SNR) |
| Inputs | H, signal levels V | H, linear SNR |
| Interpretation | Ideal symbol-rate/level limit | Theoretical information capacity |
| Effect of increasing V | Raises the Nyquist bound | Not an explicit parameter |

**[Beyond notes — combined bound]** If both ideal constraints apply, the actual achievable rate cannot exceed min(C_Nyquist, C_Shannon). Meeting these bounds does not guarantee that a particular practical modulation achieves the rate. At Shannon capacity reliable communication is an asymptotic ideal; real systems generally operate below it.

**High-yield solving order:** Convert units → convert SNR dB if required → choose formula(s) → compare requested R with the relevant limit → report units and feasibility.

## A2.8 Line encoding (pp. 35–47)

The lecture compares encoding schemes according to clocking, error detection, noise immunity/BER, complexity, number of signal elements and DC component.

| Scheme | Bit 0 | Bit 1 | Special feature |
|---|---|---|---|
| NRZ-L (p. 38) | High | Low | Absolute voltage level |
| NRZ-I (p. 39) | No transition at start | Transition at start | Differential encoding |
| Bipolar AMI (p. 41) | Zero voltage | Alternate + and − pulses | Three levels; long zeros cause sync problem |
| Pseudoternary (p. 42) | Alternate + and − pulses | Zero voltage | Long ones cause sync problem |
| Manchester (p. 44) | High → Low | Low → High | Mandatory mid-bit transition |
| Differential Manchester (p. 45) | Transition at start | No transition at start | Mandatory mid-bit transition for clocking |

**Exam warning:** Use Manchester 1 = low-to-high and 0 = high-to-low exactly as your slide states; another convention exists in other sources. For differential Manchester, determine the initial signal from the question and always perform the midpoint transition.

| Scheme | Advantages | Disadvantages |
|---|---|---|
| NRZ | Easy implementation, good bandwidth use | DC component and synchronization issues |
| AMI | No net DC over balanced pulses, transitions for ones, easy detection of some polarity violations | Long runs of zeros, three voltage levels |
| Pseudoternary | Similar bipolar properties | Long runs of ones |
| Biphase (Manchester and differential Manchester) | Self-clocking, no DC component, detectable missing midpoint transitions | Higher signal-element rate and bandwidth requirement |

Slide 47 illustrates 1 µs per bit for NRZ-I (one signal element) and 0.5 µs per signal element in Manchester (two per bit). Under this model:

- NRZ-I symbol-element rate = R.
- Manchester symbol-element rate = 2R.
- Both use the same duration per information bit when R is fixed.

**[Beyond notes — clarification]** The actual number of transitions can vary with the data pattern. The symbol-element rate is not necessarily the actual edge count per second.

## A2.9 Scrambling: B8ZS and HDB3 (pp. 48–51)

Both are based on bipolar AMI and replace long strings of zeros by recognizable patterns containing intentional bipolar violations. They preserve the number of bit intervals.

### B8ZS (p. 49)

| Last nonzero pulse | Replace eight consecutive zeros by |
|---|---|
| + | `0 0 0 + − 0 − +` |
| − | `0 0 0 − + 0 + −` |

B8ZS has two deliberate violations. In `000VB0VB`, V denotes a bipolar violation (same polarity as preceding nonzero pulse) and B denotes a normal bipolar pulse (opposite polarity). Update the previous nonzero polarity after each replacement.

### HDB3 (pp. 50–51) — source inconsistency

Every four consecutive zeros are replaced. Page 50 prints the following table (headed “number of bits since last substitution”):

| Previous pulse | Even, as printed | Odd, as printed |
|---|---|---|
| − | `000−` | `+00+` |
| + | `000+` | `−00−` |

However, the p. 51 worked waveform uses the opposite parity convention for the number of **nonzero pulses** since the preceding substitution. For an odd count it uses `000V`, and for an even count it uses `B00V`.

**[Beyond notes — standard HDB3 rule, consistent with the worked waveform on p. 51]**

| Previous nonzero pulse | Odd number of nonzero pulses | Even number of nonzero pulses |
|---|---|---|
| + | `000+` | `−00−` |
| − | `000−` | `+00+` |

- Odd count: `000V`; V repeats the previous nonzero polarity.
- Even count: `B00V`; B is opposite to the preceding nonzero pulse; V repeats B.
- Reset the count after substitution. Ordinary 1s alternate relative to the last nonzero pulse, including substitution pulses.
- This introduces one intentional violation per block of four zeros and alternates violation polarity to control DC imbalance.

**Exam handling:** explicitly write your convention before the solution. If your instructor specifically asks for the printed slide-50 table, reproduce that table and state the discrepancy with p. 51. The worked exercises below use the p. 51/standard convention; one alternative result is given for comparison.

## A2.10 Block encoding (p. 52)

4B/5B converts every four data bits to five coded bits, then uses NRZ-I as described in the slides. This improves transition availability. Payload efficiency = 4/5 = 80%. 8B/10B similarly maps eight data bits to ten coded bits.

**[Beyond notes — derivation]** Coded bit rate = payload bit rate × 5/4 for 4B/5B; the same ratio applies to 8B/10B. Added bits constitute 20% of the coded stream, or 25% relative to original payload length.

**Slide 52 caveat:** It states that codewords have at most one leading and two trailing zeros, but those constraints alone permit three consecutive zeros across a boundary (2 + 1). Do not interpret its wording as a proof that three consecutive zeros are impossible. No specific codebook is needed for the rate questions in this part.

## A2.11 Modulation (pp. 53–69)

| Technique | Carrier parameter changed | Key lecture point |
|---|---|---|
| ASK | Amplitude | Carrier presence/absence for binary ASK |
| FSK | Frequency | Two nearby frequencies in binary FSK |
| PSK | Phase | BPSK uses two phases |
| DPSK | Relative phase | 0 = same phase; 1 = opposite phase (lecture convention) |
| QPSK | Four phases | Multiple bits per symbol |
| QAM | Amplitude and phase | Combination of ASK and PSK; constellation points |
| MSK/GMSK | Frequency/continuous phase | MSK avoids sudden phase shifts; GMSK uses Gaussian filtering |

For QAM, the lecture gives 2 amplitudes × 4 phases = 8-QAM as one example. For M distinct symbols with a fixed binary mapping, M = 2ᴸ, where L is bits per symbol (slide 59). Therefore D log₂ M gives the data rate for an uncoded ideal mapping. Examples: QPSK = 2 bits/symbol, 16-QAM = 4, 64-QAM = 6, 256-QAM = 8.

**Multiplexing (p. 6):** Lecture lists FDM, TDM, CDMA and OFDM as techniques to create/share channels. **[Beyond notes — brief explanations]** FDM separates frequencies, TDM separates time slots, CDMA distinguishes users by codes, OFDM uses orthogonal subcarriers. Do not confuse multiplexing with modulation. The slides do not develop detailed guard-band, TDM framing or NOMA calculations; those are not included as core numericals here.

---

# B. Numerical practice (10 questions, 30 marks)

Attempt before reading Section G. Unless specified, assume ideal models, binary fixed-length symbol mapping and no coding overhead. Draw waveforms using a ruler and label bit boundaries.

### N2.1 — Signal parameters (Easy, 2 marks)
A sinusoidal carrier is s(t) = 3 sin(4π × 10⁶ t + π/4) V. Determine amplitude, frequency, phase, period and wavelength in free space (v = 3 × 10⁸ m/s).

### N2.2 — Baud rate and Nyquist feasibility (PYQ-level, 3 marks)
A signal transmits 18,000 bps using 8 equally usable signal levels over an ideal noiseless 4 kHz channel. Find the actual baud rate, maximum baud rate and maximum data rate. Is it feasible under Nyquist?

### N2.3 — Maximum rate and minimum bandwidth (Medium, 2 marks)
A noiseless channel of bandwidth 3.5 kHz supports 16 levels. Determine its maximum rate. If a system needs 32 kbps with the same levels, calculate minimum bandwidth.

### N2.4 — Shannon capacity (Easy, 2 marks)
A noisy channel has bandwidth 6 kHz and linear SNR = 31. Determine theoretical capacity. Can an uncoded requested data rate of 32 kbps satisfy the Shannon bound?

### N2.5 — Convert dB and calculate capacity (PYQ-level, 3 marks)
Signal power is 2 mW and noise power is 2 µW. Bandwidth is 4 kHz. Calculate linear SNR, SNR in dB and Shannon capacity (nearest 0.01 kbps).

### N2.6 — Combined Nyquist and Shannon constraints (Hard, 4 marks)
**[Beyond notes — combined bound and inverse formula]** A channel has H = 5 kHz, V = 16 and linear SNR = 63. Find both capacity bounds and the tighter one. For a requested 28 kbps, find the smallest power-of-two number of signal levels satisfying Nyquist. For 35 kbps, determine the minimum linear SNR and explain why 16 levels alone do not ensure feasibility at the original SNR.

### N2.7 — Six encoding schemes (PYQ-level, 4 marks)
Encode `10110010` using NRZ-L, NRZ-I, bipolar AMI, pseudoternary, Manchester and differential Manchester. Use lecture conventions. Initial level before NRZ-I and differential Manchester = L. For each bipolar scheme, the first ordinary nonzero pulse is +. Show the voltage in each bit interval (two half-bit voltages per bit for Manchester schemes).

### N2.8 — B8ZS and HDB3 scrambling (Hard, 4 marks)
(a) Encode `1 00000000 1` in B8ZS, first ordinary 1 positive. Mark intentional violations. (2 marks)
(b) Encode `11 0000 1 0000 1` in HDB3, first ordinary 1 positive and count starts at zero. Use the standard/p. 51 rule (odd nonzero count → 000V; even → B00V). Mark substitutions and violations. (2 marks)

### N2.9 — Block encoding rate (Medium, 3 marks)
An 80 Mbps payload stream uses 4B/5B block encoding followed by NRZ-I. Calculate the coded bit rate, number of four-bit blocks per second, number of extra bits per second and payload efficiency. Assume no additional framing overhead. **[Beyond notes — rate derivation]**

### N2.10 — QAM, baud and capacity (PYQ-level, 3 marks)
A 64-QAM modem sends 2400 symbols/s. Calculate its data rate. How many baud are needed for 18 kbps? Under the ideal Nyquist symbol-rate model, a 1.5 kHz channel is available; is the required baud rate within the theoretical bound? Ignore noise and coding overhead; treat constellation size as the number of ideal symbols. **[Beyond notes — application of ideal Nyquist symbol-rate bound to the stated modulation model]**

---

# C. MCQs (18 questions)

Choose one answer per question. Answer explanations are at the end.

**M2.1.** The unit of channel bandwidth H in the Nyquist equation is:
- A. bps
- B. Hz
- C. bytes
- D. baud

**M2.2.** An ideal 2 kHz noiseless channel with 8 levels has maximum data rate:
- A. 6 kbps
- B. 8 kbps
- C. 12 kbps
- D. 16 kbps

**M2.3.** A 24 kbps stream uses 16 distinct levels with a fixed binary mapping. Its baud rate is:
- A. 6000 baud
- B. 1500 baud
- C. 96000 baud
- D. 12000 baud

**M2.4.** If bandwidth stays constant and V changes from 4 to 16, the Nyquist capacity becomes:
- A. Four times
- B. Unchanged
- C. Half
- D. Twice

**M2.5.** A 20 dB power SNR corresponds to a linear ratio of:
- A. 20
- B. 100
- C. 10
- D. 1000

**M2.6.** H = 3 kHz, linear SNR = 7. Shannon capacity equals:
- A. 21 kbps
- B. 6 kbps
- C. 9 kbps
- D. 24 kbps

**M2.7.** At H = 4 kHz and linear SNR = 15, Shannon capacity is:
- A. 16 kbps
- B. 60 kbps
- C. 32 kbps
- D. 4 kbps

**M2.8.** [Beyond notes — combined bound] Nyquist bound is 48 kbps and Shannon bound is 30 kbps. A necessary upper bound on achievable rate under both models is:
- A. 78 kbps
- B. 48 kbps
- C. 39 kbps
- D. 30 kbps

**M2.9.** A 100 MHz signal propagates in free space at 3 × 10⁸ m/s. Its wavelength is:
- A. 0.3 m
- B. 3 m
- C. 30 m
- D. 300 m

**M2.10.** According to the lecture, a binary 1 in NRZ-L is represented by:
- A. No signal
- B. A transition at the start
- C. Low voltage
- D. High voltage

**M2.11.** NRZ-I encodes a binary 1 through:
- A. A transition at the start of the bit interval
- B. Zero voltage
- C. A compulsory midpoint transition
- D. No transition at the start

**M2.12.** In bipolar AMI, which pattern primarily creates a synchronization problem?
- A. Long string of ones
- B. Alternating zeros and ones
- C. Exactly one zero
- D. Long string of zeros

**M2.13.** Manchester encoding, following the lecture, represents a binary 0 as:
- A. Low → High
- B. High → Low
- C. No transition
- D. Zero voltage throughout

**M2.14.** Differential Manchester, as defined in the lecture, represents 1 by:
- A. No starting transition and no midpoint transition
- B. Starting transition and no midpoint transition
- C. No starting transition and a mandatory midpoint transition
- D. A mandatory starting transition and midpoint transition

**M2.15.** In the slide's signal-element model, a 2 Mbps Manchester data stream requires:
- A. 4 million signal elements/s
- B. 1 million signal elements/s
- C. 2 million signal elements/s
- D. 8 million signal elements/s

**M2.16.** B8ZS replaces a block of eight zeros following a negative pulse with:
- A. `000+−0−+`
- B. `00000000`
- C. `−00−+00+`
- D. `000−+0+−`

**M2.17.** [Beyond notes — p. 51/standard HDB3 convention] If the previous pulse is positive and the nonzero pulse count since substitution is even, four zeros are replaced with:
- A. `000+`
- B. `−00−`
- C. `+00+`
- D. `0000`

**M2.18.** An ideal uncoded 16-QAM scheme operating at 2500 baud transmits:
- A. 2500 bps
- B. 40000 bps
- C. 10000 bps
- D. 625 bps

---

# D. True/False (8 × 0.5 = 4 marks)

State True or False and give a one-line reason, matching the PYQ style.

- **T2.1.** The actual symbol rate must always equal the maximum Nyquist symbol rate 2H.
- **T2.2.** Shannon's capacity formula directly depends on the number of modulation levels V.
- **T2.3.** A linear SNR of 100 corresponds to 20 dB.
- **T2.4.** Increasing signal frequency decreases wavelength when propagation speed remains constant.
- **T2.5.** In the lecture's Manchester scheme, every bit contains a midpoint transition.
- **T2.6.** Bipolar AMI represents all binary ones using the same positive voltage level.
- **T2.7.** B8ZS substitutes eight consecutive zeros with an eight-interval pattern containing intentional violations.
- **T2.8.** In 4B/5B block encoding, the useful payload constitutes 80% of the coded bit stream.

---

# E. Descriptive questions with exam-ready model answers

## S2.1 Explain Nyquist and Shannon channel-capacity limits. (4 marks)

**Answer:** Nyquist specifies the maximum ideal data rate of a noiseless band-limited channel with V discrete signal levels:

$$C=2H\log_2 V$$

Here H is bandwidth in Hz, and maximum symbol rate is 2H baud. Shannon specifies the theoretical information capacity of a noisy channel:

$$C=H\log_2(1+SNR)$$

SNR is the linear signal-to-noise power ratio. Nyquist depends on H and V; Shannon depends on H and SNR. [Beyond notes — combined implication] The actual rate cannot exceed either applicable bound.

## S2.2 Differentiate between baud rate and bit rate. (2 marks)

**Answer:** Bit rate represents the number of bits transmitted per second, whereas baud rate represents the number of signal elements transmitted per second. For fixed binary mapping of V levels, R = D log₂ V. Thus an eight-level signal carries three bits per symbol. At 2000 baud it transmits 6000 bps. [Beyond notes — precision] Identical successive symbols need not cause a voltage transition.

## S2.3 Compare NRZ-L, NRZ-I and bipolar AMI. (3 marks)

| Scheme | Rule | Limitation |
|---|---|---|
| NRZ-L | 0 = high; 1 = low | Long constant runs, DC component |
| NRZ-I | 1 = start transition; 0 = no start transition | Long zeros without transitions |
| AMI | 0 = zero voltage; ones alternate +/− | Long zeros without transitions; three levels |

NRZ-I is differential encoding. AMI improves DC balance and permits detection of some polarity errors.

## S2.4 Explain Manchester and differential Manchester encoding. (3 marks)

**Answer:** Both biphase codes contain a mandatory transition at the midpoint of every bit interval for synchronization. In Manchester, a 1 is low-to-high and a 0 is high-to-low (lecture convention). In differential Manchester, a 0 causes a transition at the beginning of a bit interval, whereas a 1 causes no starting transition. The midpoint transition is for clocking. Both are self-clocking and have no DC component, but need a higher modulation rate than NRZ.

## S2.5 Why are B8ZS and HDB3 used? (3 marks)

**Answer:** Bipolar AMI may lose synchronization during long runs of zeros because it transmits no voltage during a zero. B8ZS replaces each block of eight zeros with a specified pattern containing two deliberate bipolar violations. HDB3 replaces each group of four zeros using a pattern with one deliberate violation. These recognizable patterns introduce transitions and permit recovery of the original data without adding bit intervals. For example, after a positive pulse B8ZS uses `000+−0−+`. [Beyond notes — HDB3 convention] The HDB3 pattern also depends on the number of nonzero pulses since the last substitution.

## S2.6 Compare ASK, FSK, PSK and QAM. (4 marks)

**Answer:** Digital modulation converts digital data into a signal by modifying carrier parameters.

| Technique | Carrier characteristic |
|---|---|
| ASK | Amplitude varies to represent data |
| FSK | Frequency varies |
| PSK | Phase varies |
| QAM | Both amplitude and phase vary |

Higher-order modulation can represent multiple bits per symbol. QPSK uses four phases; QAM uses constellation points combining amplitude/phase choices. The receiver's ability to distinguish signal elements depends on bandwidth, data rate and SNR.

## S2.7 Explain attenuation, noise, delay distortion and multipath. (4 marks)

**Answer:** Attenuation is the loss of signal strength as it propagates. Noise is unwanted energy affecting signal detection. Delay distortion arises when signal components reach the destination at different times. Multipath propagation arises when multiple reflected paths reach the receiver; it can cause fading and inter-symbol interference (ISI). Digital repeaters can regenerate data patterns to prevent cumulative noise under the ideal regeneration model.

## S2.8 Explain 4B/5B block encoding and its efficiency. (2 marks)

**Answer:** 4B/5B maps every four payload bits into five coded bits chosen to improve transition availability. The slide specifies transmission using NRZ-I. Payload efficiency = (4/5) × 100 = 80%. The extra coded bits improve synchronization at the cost of transmission overhead.

---

# F. Derivations and encoding procedure

## F2.1 Derive the Nyquist data-rate relationship (2–3 marks)

**[Beyond notes — algebraic derivation from lecture formulas, not a proof of the sampling theorem]** For V = 2ᵏ distinct levels, each symbol represents k bits. Taking logarithms: k = log₂ V. At the ideal maximum symbol rate D = 2H, the maximum bit rate is the product of symbols per second and bits per symbol:

$$C=Dk=2H\log_2 V$$

For requested R, require R ≤ C. Rearranging gives H_min = R/(2 log₂ V). This explains the factor of 2 without claiming a full mathematical proof of Nyquist sampling.

## F2.2 Derive the required SNR (2 marks)

**[Beyond notes — algebraic rearrangement]** Starting with Shannon:

$$R\le H\log_2(1+SNR)$$

Divide by H > 0 and exponentiate base 2:

$$2^{R/H}\le 1+SNR$$

Hence the theoretical minimum is:

$$SNR_{min}=2^{R/H}-1$$

Convert this to dB only at the end if requested: 10 log₁₀(SNR_min).

## F2.3 Encoding pseudocode (3–4 marks)

**[Beyond notes — procedural representation of slide rules]** `opposite(H)=L`, `opposite(L)=H`. For bipolar pulses `opposite(+) = −` and vice versa.

```text
NRZ-I(bits, level):
    for bit in bits:
        if bit == 1: level = opposite(level)
        output level

DIFFERENTIAL-MANCHESTER(bits, level):
    for bit in bits:
        if bit == 0: level = opposite(level)
        output level             // first half
        level = opposite(level) // mandatory midpoint transition
        output level             // second half

AMI(bits, last_nonzero):
    for bit in bits:
        if bit == 0: output 0
        else:
            last_nonzero = opposite(last_nonzero)
            output last_nonzero
```

For AMI, initialize last_nonzero to − if the first transmitted ordinary 1 is to be +. Time complexity O(n), auxiliary state O(1) excluding output. HDB3 additionally tracks runs of four zeros and pulse parity; B8ZS tracks runs of eight zeros. For HDB3 use the explicitly stated convention from A2.9.

---

# G. Full worked numerical solutions

## Solution N2.1

Compare s(t) = 3 sin(4π × 10⁶t + π/4) with A sin(2πft + θ).

1. A = 3 V; θ = π/4 rad = 45°.
2. 2πf = 4π × 10⁶, so f = 2 × 10⁶ Hz = 2 MHz.
3. T = 1/(2 × 10⁶) = 0.5 × 10⁻⁶ s = 0.5 µs.
4. λ = v/f = (3 × 10⁸)/(2 × 10⁶) = 150 m.

**Final: A = 3 V, f = 2 MHz, θ = π/4, T = 0.5 µs, λ = 150 m.**

Check: fT = 1; λf = 3 × 10⁸ m/s.

## Solution N2.2

Given R = 18000 bps, V = 8, H = 4000 Hz.

1. Bits per symbol = log₂ 8 = 3.
2. Actual baud D = 18000/3 = 6000 baud.
3. Maximum baud D_max = 2H = 8000 baud.
4. C = 2H log₂ V = 8000 × 3 = 24000 bps.
5. Since 6000 ≤ 8000 and 18000 ≤ 24000, Nyquist feasibility is satisfied.

**Final: 6000 baud actual; 8000 baud maximum; 24 kbps maximum; yes, theoretically feasible.**

Check: minimum H = D/2 = 3000 Hz ≤ 4000 Hz.

## Solution N2.3

H = 3500 Hz, V = 16, log₂ V = 4.

1. C = 2 × 3500 × 4 = 28000 bps = 28 kbps.
2. For R = 32000 bps, minimum bandwidth H_min = 32000/(2 × 4) = 4000 Hz.

**Final: 28 kbps; minimum bandwidth 4 kHz.**

Check: at 4 kHz, D_max = 8000 baud, which carries 8000 × 4 = 32000 bps.

## Solution N2.4

H = 6000 Hz; SNR = 31 (already linear).

$$C=6000\log_2(1+31)=6000\log_2 32=6000\times5$$

**Final: C = 30 kbps.** 32 kbps exceeds the Shannon bound and cannot meet the ideal reliable-rate requirement at this bandwidth and SNR.

Check: 2^(30000/6000) − 1 = 31.

## Solution N2.5

1. Convert signal and noise powers to the same unit:
   - Signal = 2 × 10⁻³ W.
   - Noise = 2 × 10⁻⁶ W.
2. SNR = (2 × 10⁻³)/(2 × 10⁻⁶) = 1000.
3. SNR_dB = 10 log₁₀ 1000 = 30 dB.
4. C = 4000 log₂(1001) = 39868.905 bps ≈ 39.87 kbps.

**Final: SNR = 1000; SNR_dB = 30 dB; capacity ≈ 39.87 kbps.**

Check: 2^(39868.905/4000) − 1 ≈ 1000. Never substitute 30 into Shannon in place of 1000.

## Solution N2.6

H = 5000 Hz, V = 16, SNR = 63.

1. Nyquist: C_N = 2 × 5000 × 4 = 40000 bps.
2. Shannon: C_S = 5000 log₂ 64 = 30000 bps.
3. Combined necessary upper bound = min(40, 30) = 30 kbps; Shannon is tighter.
4. For R = 28000 bps, required bits per symbol k ≥ 28000/10000 = 2.8. Choose k = 3, hence V_min = 8 levels. At V = 8, Nyquist bound is 30 kbps, and original Shannon bound is 30 kbps. Requested 28 kbps lies below both; practical performance is not guaranteed.
5. For R = 35000 bps, SNR_min = 2^(35000/5000) − 1 = 2⁷ − 1 = 127 (about 21.04 dB). With V = 16, Nyquist bound 40 kbps is sufficient but the original Shannon bound 30 kbps is not.

**Final: Nyquist 40 kbps; Shannon/tighter bound 30 kbps; 8 levels for 28 kbps; minimum theoretical SNR 127 for 35 kbps.**

Check: at SNR 127, C = 5000 log₂ 128 = 35000 bps. Four levels would give only 20 kbps, so eight is the smallest power of two sufficient for 28 kbps.

## Solution N2.7 — Line encoding

Data bits: `1 0 1 1 0 0 1 0`. H/L = high/low, +/− = bipolar levels, 0 = zero voltage. Each pair in the last two rows represents first and second half-bit levels, not two data bits.

| Bit position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Input | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| NRZ-L | L | H | L | L | H | H | L | H |
| NRZ-I | H | H | L | H | H | H | L | L |
| AMI | + | 0 | − | + | 0 | 0 | − | 0 |
| Pseudoternary | 0 | + | 0 | 0 | − | + | 0 | − |
| Manchester | LH | HL | LH | LH | HL | HL | LH | HL |
| Differential Manchester | LH | LH | HL | LH | LH | LH | HL | HL |

**Step-by-step method:**

- NRZ-L: map each input directly (0 → H, 1 → L).
- NRZ-I: start at L; first 1 flips to H; bit 2 keeps H; bit 3 flips to L; bit 4 flips to H; bits 5–6 keep H; bit 7 flips to L; bit 8 keeps L.
- AMI: only positions 1, 3, 4 and 7 carry pulses, alternating +, −, +, −.
- Pseudoternary: only zero positions 2, 5, 6 and 8 carry alternating +, −, +, − pulses.
- Manchester: each 1 is LH; each 0 is HL.
- Differential Manchester: initial L. For a 1 keep the previous end-level at the start; for a 0 invert it. Then invert at the midpoint of every bit.

Differential Manchester detailed check:

| Bit | Input | Previous end | Start operation | First half | Second half |
|---:|---:|---|---|---|---|
| 1 | 1 | L | Keep | L | H |
| 2 | 0 | H | Flip | L | H |
| 3 | 1 | H | Keep | H | L |
| 4 | 1 | L | Keep | L | H |
| 5 | 0 | H | Flip | L | H |
| 6 | 0 | H | Flip | L | H |
| 7 | 1 | H | Keep | H | L |
| 8 | 0 | L | Flip | H | L |

**Final: the six voltage sequences are in the first table.** To draw, put vertical boundaries between bits, use a horizontal line at each voltage for one full bit (NRZ/bipolar) or half a bit (biphase), joining adjacent levels vertically at the transition. Check by decoding each row back to `10110010`.

## Solution N2.8 — Scrambling

### (a) B8ZS

First ordinary 1 = +. The next eight bits are zeros, following +, so substitute `000+−0−+`.

```text
Input:     1 | 0 0 0 0 0 0 0 0 | 1
Voltage:   + | 0 0 0 + − 0 − + | −
Marker:      |       V B   V B |
```

The last pulse in the substitution is +, so the final ordinary 1 is −. The two deliberate violations are at the 4th and 7th positions within the eight-zero replacement (same polarity as the previous nonzero pulse).

**Final: `+ 0 0 0 + − 0 − + −`.**

### (b) HDB3 (p. 51/standard convention)

Start with count = 0, first ordinary 1 positive.

| Input group | Previous pulse | Ordinary nonzero count | Action / output | Count afterwards |
|---|---|---:|---|---:|
| `11` | Initial − | 0 | `+ −` | 2 |
| `0000` | − | 2 (even) | B00V → `+ 0 0 +` | 0 |
| `1` | + | 0 | `−` | 1 |
| `0000` | − | 1 (odd) | 000V → `0 0 0 −` | 0 |
| `1` | − | 0 | `+` | 1 |

```text
Input:    1 1 | 0 0 0 0 | 1 | 0 0 0 0 | 1
Voltage:  + − | + 0 0 + | − | 0 0 0 − | +
Marker:       | B     V |   |       V |
```

**Final: `+ − + 0 0 + − 0 0 0 − +`.**

Check: both substitutions contain exactly one violation; violation polarities are + then −. Decoding the replacement patterns restores the two zero blocks.

**If applying the printed p. 50 table literally to ordinary nonzero pulse count:** the even first block becomes `000−`; the next ordinary 1 is +; the odd second block becomes `−00−`; the final ordinary 1 is +. The resulting sequence is `+ − 0 0 0 − + − 0 0 − +`. This is included only to expose the slide discrepancy; it is not the standard HDB3 solution.

## Solution N2.9 — Block encoding

Payload rate = 80 × 10⁶ bits/s.

1. Four-bit blocks per second = 80 × 10⁶ / 4 = 20 × 10⁶ blocks/s.
2. Coded rate = 20 × 10⁶ × 5 = 100 × 10⁶ bps = 100 Mbps.
3. One extra bit per block → 20 × 10⁶ extra bits/s = 20 Mbps.
4. Payload efficiency = 80/100 × 100% = 80%.

**Final: 100 Mbps coded rate; 20 million blocks/s; 20 Mbps extra bits; 80% efficiency.**

Check: overhead is 20% of the coded stream, or 25% of payload rate. Both percentages are valid only with their respective denominators.

## Solution N2.10 — QAM

1. 64 symbols → log₂ 64 = 6 bits/symbol.
2. R = D log₂ 64 = 2400 × 6 = 14400 bps = 14.4 kbps.
3. D_required = 18000/6 = 3000 baud.
4. D_max = 2H = 2 × 1500 = 3000 baud under the question's ideal model. Thus required rate equals the theoretical maximum. No margin is provided for real-world noise or other losses.

**Final: 14.4 kbps; 3000 baud needed; yes, at the ideal limit.**

Check: maximum ideal rate = 2 × 1500 × 6 = 18000 bps.

---

# H. Final answer keys and revision sheet

## H2.1 Numerical answer key

| ID | Final answer |
|---|---|
| N2.1 | 3 V; 2 MHz; π/4; 0.5 µs; 150 m |
| N2.2 | 6000 baud; max 8000 baud; max 24 kbps; feasible |
| N2.3 | 28 kbps; 4 kHz |
| N2.4 | 30 kbps; 32 kbps exceeds bound |
| N2.5 | SNR 1000; 30 dB; 39.87 kbps |
| N2.6 | 40/30 kbps; tighter 30 kbps; 8 levels; SNR 127 |
| N2.7 | See six-row voltage table in solution |
| N2.8 | B8ZS `+000+−0−+−`; HDB3 `+−+00+−000−+` (standard convention) |
| N2.9 | 100 Mbps coded; 20 million blocks/s; 20 Mbps extra; 80% |
| N2.10 | 14.4 kbps; 3000 baud; feasible at ideal limit |

## H2.2 MCQ key with explanations

| ID | Answer | Explanation |
|---|---|---|
| M2.1 | B | H is a frequency range in Hz. |
| M2.2 | C | 2 × 2000 × log₂ 8 = 12000 bps. |
| M2.3 | A | 24000/log₂16 = 6000 baud. |
| M2.4 | D | log₂4 = 2, log₂16 = 4, hence double. |
| M2.5 | B | 10^(20/10) = 100. |
| M2.6 | C | 3000 log₂(8) = 9000 bps. |
| M2.7 | A | 4000 log₂(16) = 16000 bps. |
| M2.8 | D | Both limits apply; the smaller one is 30 kbps. |
| M2.9 | B | 3 × 10⁸ / 10⁸ = 3 m. |
| M2.10 | C | Slide 38 maps 1 to low voltage. |
| M2.11 | A | NRZ-I uses a start-of-bit transition for 1. |
| M2.12 | D | Zeros are zero voltage, so long runs lack timing transitions. |
| M2.13 | B | Slide 44 defines 0 as high-to-low at the midpoint. |
| M2.14 | C | A 1 has no start transition; the midpoint always changes. |
| M2.15 | A | Two half-bit signal elements per bit, 2 × 2 Mbps. |
| M2.16 | D | Negative preceding pulse produces the negative-first pattern. |
| M2.17 | B | Even count uses B00V; B is opposite the previous positive pulse. |
| M2.18 | C | 2500 × log₂16 = 10000 bps. |

## H2.3 True/False key

| ID | Answer | Justification |
|---|---|---|
| T2.1 | False | 2H is a maximum under the ideal model; actual rate can be lower. |
| T2.2 | False | Shannon capacity depends on H and linear SNR, not directly on V. |
| T2.3 | True | 10 log₁₀100 = 20 dB. |
| T2.4 | True | λ = v/f. |
| T2.5 | True | A midpoint transition is mandatory for every bit. |
| T2.6 | False | Ordinary ones alternate positive and negative pulses. |
| T2.7 | True | Eight intervals are replaced with eight intervals including two violations. |
| T2.8 | True | 4/5 = 80%. |

## H2.4 One-page formula sheet

| Concept | Formula / rule |
|---|---|
| Sine signal | s(t) = A sin(2πft + θ) |
| Period | T = 1/f |
| Wavelength | λ = v/f |
| Frequency bandwidth | H = f_max − f_min |
| Bits per symbol | log₂ V, under fixed binary mapping |
| Actual bit rate | R = D log₂ V |
| Nyquist capacity | C = 2H log₂ V |
| Nyquist max baud | D_max = 2H |
| Shannon capacity | C = H log₂(1 + SNR) |
| SNR | Signal power / noise power |
| SNR dB | 10 log₁₀ SNR |
| dB to linear [derived] | 10^(SNR_dB/10) |
| Required H, Nyquist [derived] | R/(2 log₂ V) |
| Minimum SNR, Shannon [derived] | 2^(R/H) − 1 |
| Combined bound [Beyond notes] | min(C_N, C_S) |
| 4B/5B payload efficiency | 80% |

**Last-minute encoding memory aid:**

```text
NRZ-L: 0 high, 1 low
NRZ-I: 1 flips at start
AMI: 1 alternates; 0 zero
Pseudoternary: 0 alternates; 1 zero
Manchester: 1 LH, 0 HL
Diff Manchester: 0 flips at start; always flip in middle
B8ZS: + previous -> 000+−0−+
      − previous -> 000−+0+−
HDB3 (p. 51): odd -> 000V; even -> B00V
```

## H2.5 Self-check before Part 3

- [ ] I can distinguish Hz, bps and baud.
- [ ] I can solve Nyquist feasibility and inverse problems.
- [ ] I can convert SNR dB to linear ratio and back.
- [ ] I can calculate Shannon capacity without confusing the logarithm bases.
- [ ] I can solve combined-bound problems and state the assumptions.
- [ ] I can draw all six basic line-encoding waveforms.
- [ ] I can apply B8ZS and HDB3 and identify violations.
- [ ] I can explain the HDB3 slide discrepancy.
- [ ] I can calculate 4B/5B and QAM bit rates.

**If time is short:** Solve N2.2, N2.5, N2.6, N2.7 and N2.8 first. Revisit MCQs 10–17 for encoding conventions. Then practice all other questions.

**Coverage boundary:** this part follows the Physical Layer slides. Full mathematical proofs of the Nyquist sampling theorem and Shannon's coding theorem are not supplied by the notes and are not required by the supplied PYQ. The derivations in F are algebraic applications, not proofs of those theorems.

**Next part (only when requested):** Part 3 — Data Link Layer: framing, byte/bit stuffing, parity, checksum, CRC, Hamming code, ARQ, sliding-window efficiency and Ethernet.
