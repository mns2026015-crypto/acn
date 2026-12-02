# Probability & Statistics — DPP Solutions (Q1–60)

Companion to **Bertsekas_60_Question_DPP.md**. These are independently worked solutions to the practice file, not the publisher's official solution manual. All numbering follows that DPP. Unless otherwise specified, numerical values are rounded; Φ denotes the standard normal CDF. PMFs and PDFs are zero outside the stated support. For discrete normal approximations, continuity correction is used where appropriate. Markov matrices below use columns as starting states unless explicitly marked otherwise.

## A. PMF, PDF and CDF

### Q1 — Soccer points

The first match has probabilities (loss, draw, win) = (0.6, 0.2, 0.2); the second has (0.3, 0.35, 0.35). Independence gives the convolution of these PMFs.

| Total points | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Probability | 0.18 | 0.27 | 0.34 | 0.14 | 0.07 |

For example, P(X=2) = 0.6(0.35)+0.2(0.35)+0.2(0.3)=0.34. The probabilities sum to one.

### Q2 — Chess stopping time

(a) Fischer wins after k−1 draws followed by his win, for 1 ≤ k ≤ 10. Thus

$$P(F)=0.4\sum_{k=0}^{9}0.3^k=\frac{0.4(1-0.3^{10})}{0.7}\approx0.571425.$$

(b) Let D be the match duration. For k=1,…,9, P(D=k)=0.7(0.3)^(k−1). At k=10 the match ends regardless of the tenth result, so P(D=10)=0.3^9.

### Q3 — Packet buffer

Let N ~ Poisson(λ), A=min(N,b), B=max(A−c,0). Define q_k=e^(−λ)λ^k/k!.

- First slot: P(A=k)=q_k for k=0,…,b−1; P(A=b)=1−Σ(k=0 to b−1)q_k.
- Second slot: P(B=0)=Σ(k=0 to c)q_k; P(B=j)=q_(j+c) for 1≤j<b−c; P(B=b−c)=1−Σ(k=0 to b−1)q_k.
- Discarding requires N>b, not N≥b. Hence P(discard)=1−Σ(k=0 to b)q_k.

### Q4 — Modulo transformations

(a) X mod 3 gives 0 for X=0,3,6,9; 1 for X=1,4,7; 2 for X=2,5,8. PMF: P(Y=0)=0.4, P(Y=1)=0.3, P(Y=2)=0.3.

(b) For X=0,…,9, the values of 5 mod (X+1) are 0,1,2,1,0,5,5,5,5,5. PMF: P(Y=0)=0.2, P(Y=1)=0.2, P(Y=2)=0.1, P(Y=5)=0.5.

### Q5 — Repeated outputs

Y=|K| ln(a). If a≠1, the values j ln(a), j=0,…,n are distinct. The PMF is P(Y=0)=1/(2n+1); P(Y=j ln(a))=2/(2n+1) for j=1,…,n. If a=1, P(Y=0)=1.

### Q6 — Laplace PDF

Normalization: 2(λ/2)∫₀∞e^(−λx)dx=1. By symmetry E[X]=0. Using ∫₀∞x²e^(−λx)dx=2/λ³,

$$E[X^2]=\lambda\int_0^\infty x^2e^{-\lambda x}dx=\frac{2}{\lambda^2},\qquad Var(X)=\frac{2}{\lambda^2}.$$

### Q7 — Triangle geometry

The area above distance x from the base is a similar triangle with height h−x, hence P(X>x)=(1−x/h)² for 0≤x≤h.

CDF: F(x)=0 for x<0; F(x)=1−(1−x/h)² for 0≤x≤h; F(x)=1 for x>h.

Differentiate: f(x)=2(h−x)/h² on [0,h].

### Q8 — Circular target

(a) Area ratio F_X(x)=x²/r² for 0≤x≤r; f_X(x)=2x/r² there.

$$E[X]=\int_0^r\frac{2x^2}{r^2}dx=\frac{2r}{3},\quad E[X^2]=\frac{r^2}{2},\quad Var(X)=\frac{r^2}{18}.$$

(b) S=0 outside the inner disk; its mass at zero is 1−t²/r². For positive s, 1/X≤s means X≥1/s within the inner disk. Thus

- F_S(s)=0 for s<0;
- F_S(s)=1−t²/r² for 0≤s<1/t;
- F_S(s)=1−1/(r²s²) for s≥1/t.

S is a mixed random variable, not purely continuous, because it has a point mass at zero.

### Q9 — Conditional density

(a) ∫₁²c/x² dx=c/2=1, so c=2.

(b) P(A)=2(1/1.5−1/2)=1/3. Divide the density by P(A): f(x|A)=6/x² for 1.5<x≤2.

(c) Y=X². E[Y|A]=∫₁.₅²6 dx=3. E[Y²|A]=∫₁.₅²6x² dx=9.25. Variance=9.25−9=**0.25**.

## B. Bernoulli and Binomial

### Q10 — Majority of games

Write q=1−p. For 3 games the win probability is 3p²q+p³. For 5 games it is 10p³q²+5p⁴q+p⁵. Their difference is 3p²q²(2p−1).

Generally, let W_m be the probability of a majority win in m games. Adding two games to 2k−1 changes the outcome only when the initial win count is k−1 and both extra games are wins, or when it is k and both extra games are losses. Thus

$$W_{2k+1}-W_{2k-1}=\binom{2k-1}{k-1}p^kq^k(2p-1).$$

A longer series is strictly better for 1/2<p<1, worse for 0<p<1/2, and equal for p=0,1/2,1.

### Q11 — Girls in a family

Let B~Binomial(5,1/2). Total X=2+B. Hence P(X=k)=C(5,k−2)/32 for k=2,…,7. The numerator sequence is 1,5,10,10,5,1.

### Q12 — Traffic signals

R~Binomial(4,1/2). P(R=k)=C(4,k)/16 for k=0,…,4. E[R]=2, Var(R)=1. If T=t₀+2R, Var(T)=4Var(R)=**4 min²**.

### Q13 — Trucks

Let q=1−p.

(a) R~Binomial(n,p), PMF C(n,r)p^rq^(n−r); mean np; variance npq.

(b) First package red with every other green, or first green with every other red: pq^(n−1)+qp^(n−1).

(c) For n≥3, the events R=1 and R=n−1 are disjoint: npq^(n−1)+nqp^(n−1). For n=2, they are the same event, probability 2pq; for n=1 the probability is 1.

(d) R−G=2R−n, so mean n(2p−1), variance 4npq.

(e) Given first two red, R=2+B where B~Binomial(n−2,p), for a conditioning event of positive probability. PMF C(n−2,r−2)p^(r−2)q^(n−r), r=2,…,n. Mean 2+(n−2)p, variance (n−2)pq.

### Q14 — Quiz failures

Let p=1/4 and q=3/4.

(a) C(6,2)p²q⁴=0.296631.

(b) The number of passes before each failure has mean q/p=3. Before the third failure, expected passes=9.

(c) Exactly one failure in quizzes 1–7 and failures on quizzes 8,9: 7p³q⁶=0.0194664.

(d) Let A and B be the probabilities of getting FF before PP given that the most recent result is F or P respectively, with no pair yet completed. A=p+qB and B=pA. Hence A=p/(1−pq), B=p²/(1−pq). Starting before any quiz gives pA+qB=p²(1+q)/(1−pq)=**7/52≈0.134615**.

## C. Poisson and Uniform

### Q15 — Birthdays

N~Binomial(500,1/365). Exact P(N=1)=500(1/365)(364/365)^499≈0.348440. Poisson λ=500/365 gives λe^(−λ)≈0.348139.

### Q16 — Modems

Demand N~Binomial(1000,0.01). In-use count M=min(N,50).

For m=0,…,49, P(M=m)=C(1000,m)(0.01)^m(0.99)^(1000−m). For m=50, P(M=50)=P(N≥50), the remaining mass.

Poisson approximation: replace demand by Poisson(10); for m<50 use e^(−10)10^m/m!, and for m=50 use 1−Σ(m=0 to 49)e^(−10)10^m/m!.

Capacity exceeded: exact Σ(k=51 to 1000)C(1000,k)(0.01)^k(0.99)^(1000−k). Approximate 1−Σ(k=0 to 50)e^(−10)10^k/k!.

### Q17 — Tickets

X~Binomial(250,0.02), E[X]=5. Exact P(X=5)=C(250,5)0.02^5·0.98^245≈0.177248. Poisson λ=5 gives e^(−5)5^5/5!≈0.175467.

### Q18 — Broken stick

Y~Uniform(0,ℓ), and X|Y=y~Uniform(0,y). Joint density f(x,y)=1/(ℓy) for 0<x<y<ℓ.

Marginal f_X(x)=∫ₓ^ℓ 1/(ℓy)dy=ln(ℓ/x)/ℓ for 0<x<ℓ.

E[X]=E[E[X|Y]]=E[Y/2]=ℓ/4. Alternatively, R=X/Y~Uniform(0,1) independently of Y, since its conditional distribution does not depend on Y. E[YR]=E[Y]E[R]=ℓ/4.

### Q19 — Uniform distance

By symmetry of the unit square,

$$E|X-Y|=2\int_0^1\int_0^x(x-y)\,dy\,dx=\int_0^1x^2dx=1/3.$$

### Q20 — Accidents

First interval mean 5, second interval mean 3×2=6. Independent Poisson variables sum to Poisson(11). PMF P(N=k)=e^(−11)11^k/k!, k=0,1,….

## D. Exponential distribution

### Q21 — Mixed waiting time

W=0 with probability 1/2; otherwise W~Exponential(λ). For w<0, F_W(w)=0. For w≥0, F_W(w)=1/2+(1/2)(1−e^(−λw))=1−(1/2)e^(−λw). The jump at zero is 1/2.

### Q22 — Appointments

Let X,Y be independent Exp(1/30) durations. Total elapsed time T=max(X,5)+Y. Since max(X,5)=5+(X−5)^+ and E[(X−5)^+]=30e^(−5/30),

$$E[T]=35+30e^{-1/6}\approx60.3945\text{ minutes}.$$

### Q23 — Sum of exponentials

Convolution for z≥0:

$$f_Z(z)=\int_0^z\lambda e^{-\lambda x}\lambda e^{-\lambda(z-x)}dx=\lambda^2ze^{-\lambda z}.$$

Zero for z<0. This is Gamma/Erlang with shape 2 and rate λ.

### Q24 — Minimum lifetime

For z≥0, independence gives P(Z>z)=P(X>z,Y>z)=e^(−λz)e^(−μz)=e^(−(λ+μ)z). Hence F_Z(z)=1−e^(−(λ+μ)z), and f_Z(z)=(λ+μ)e^(−(λ+μ)z). Thus Z~Exp(λ+μ).

## E. Gaussian / Normal

### Q25 — Standardization

(a) P(X≥1.5)=1−Φ(1.5)=0.066807; P(X≤−1)=Φ(−1)=0.158655.

(b) Z=(Y−1)/2~N(0,1); f_Z(z)=e^(−z²/2)/√(2π).

(c) P(−1≤Y≤1)=P(−1≤Z≤0)=0.5−0.158655=0.341345.

### Q26 — Normal tails

Standardize Z=X/σ; P(X≥kσ)=1−Φ(k), P(|X|≥kσ)=2[1−Φ(k)].

| k | One tail | Two tails |
|---:|---:|---:|
| 1 | 0.158655 | 0.317311 |
| 2 | 0.022750 | 0.045500 |
| 3 | 0.001350 | 0.002700 |

### Q27 — Celsius to Fahrenheit

59°F corresponds to C=(59−32)/1.8=15°C. Z=(15−10)/10=0.5. Hence probability Φ(0.5)=**0.691462**.

### Q28 — Gaussian normalization

Let I=∫₋∞∞ e^(−x²/2)dx. Since the integrand is nonnegative, multiply the integrals and convert the plane to polar coordinates:

$$I^2=\iint_{\mathbb R^2}e^{-(x^2+y^2)/2}dxdy=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,dr\,d\theta=2\pi.$$

I=√(2π), so the standard normal density integrates to 1. For N(μ,σ²), σ>0, substitute z=(x−μ)/σ; the factor dx=σ dz cancels the density's 1/σ factor, proving the general result.

## F. Covariance and Correlation

### Q29 — Sum and difference

Cov(X−Y,X+Y)=Var(X)+Cov(X,Y)−Cov(Y,X)−Var(Y)=Var(X)−Var(Y)=0. This uses symmetry and bilinearity of covariance, not independence.

### Q30 — Overlapping sums

Each sum has variance 2. Cov(R,S)=Var(X)=1 because every cross covariance is zero. Cov(R,T)=0. Thus ρ(R,S)=1/2 and ρ(R,T)=0.

### Q31 — Quadratic transformation

E[Y]=a+c; Cov(X,Y)=bE[X²]+cE[X³]=b. Since Cov(X,X²)=0 and Var(X²)=3−1=2, Var(Y)=b²+2c². Var(X)=1. Therefore ρ(X,Y)=b/√(b²+2c²), provided b²+2c²>0.

### Q32 — Correlation properties

Set U=(X−E[X])/σ_X and V=(Y−E[Y])/σ_Y. Both have second moment 1. Cauchy–Schwarz gives |E[UV]|≤√(E[U²]E[V²])=1, proving (a).

(b) If Y−E[Y]=a(X−E[X]) with nonzero a, then ρ= a/|a|, hence +1 or −1 according to the sign.

(c) If ρ=+1, E[(U−V)²]=2−2ρ=0. Since the square is nonnegative, U=V almost surely. If ρ=−1, E[(U+V)²]=2+2ρ=0, so U=−V almost surely. This establishes the corresponding centered linear relationship.

### Q33 — Random coin bias

(a) E[Xi]=E[E[Xi|Q]]=E[Q]=μ; E[X]=nμ.

(b) For i≠j, E[XiXj]=E[Q²]=μ²+σ². Cov(Xi,Xj)=σ²>0, so the toss indicators are not independent unconditionally.

(c) Total variance:

$$Var(X)=E[nQ(1-Q)]+Var(nQ)=n\mu(1-\mu)+n(n-1)\sigma^2.$$

The covariance sum gives the same answer: n individual variances μ(1−μ) plus n(n−1) ordered covariance terms σ².

## G. LLN, Chebyshev and CLT

### Q34 — Sample-size requirements

(a) SE=1/√n≤0.01 gives **n≥10,000**.

(b) Chebyshev: P(|M−μ|≥0.05)≤1/[n(0.05)²]≤0.01. Hence **n≥40,000**.

(c) For any variable confined to [a,b], Var(X)≤(b−a)²/4; here variance ≤0.09, SD≤0.3. Then (a) n≥0.09/0.01²=900; (b) n≥0.09/(0.05²·0.01)=3,600. These are sufficient worst-case sample sizes under the bounds.

### Q35 — Bernoulli sample size

Var(M_n)=f(1−f)/n. Chebyshev gives n_min=max(1,ceil[f(1−f)/(δε²)]) for ε,δ>0.

(a) Replace f by f/2: n_new=max(1,ceil[(f/2)(1−f/2)/(δε²)]). Ignoring rounding, the ratio for 0<f<1 is (1−f/2)/[2(1−f)]. The required size decreases for f<2/3, increases for f>2/3, and is unchanged at f=2/3; rounding can make nearby cases equal.

(b) Replace δ by δ/2: n_new=max(1,ceil[2f(1−f)/(δε²)]). Approximately doubles (before rounding).

### Q36 — Monte Carlo mean

Xi~Bernoulli(a) independently, so E[S_n]=a and Var(S_n)=a(1−a)/n→0. Chebyshev then implies S_n→a in probability. Update rule:

$$S_n=\frac{(n-1)S_{n-1}+X_n}{n}=S_{n-1}+\frac{X_n-S_{n-1}}n.$$

### Q37 — False declaration

N~Binomial(100,0.5). Mean 50, SD 5. With continuity correction, P(N>55)≈P(Z>(55.5−50)/5)=1−Φ(1.1)=**0.135666**. Without correction, the rough answer is 0.158655.

### Q38 — Crash-free days

Let C be the number of days with a crash. C~Binomial(50,0.05). At least 45 crash-free days means C≤5. Mean 2.5, variance 2.375.

(a) Normal approximation with continuity correction: Φ((5.5−2.5)/√2.375)≈0.974212. This approximation is weak because np=2.5 is small.

(b) Poisson(2.5): e^(−2.5)Σ(k=0 to 5)2.5^k/k!≈0.957979.

### Q39 — Factory output

Let T_n=ΣX_i. E[T_n]=5n and SD(T_n)=3√n. Using CLT without continuity correction (no lattice specified):

(a) P(T_100<440)≈Φ((440−500)/30)=Φ(−2)=0.022750.

(b) P(T_n≥200+5n)≈1−Φ(200/(3√n)). Require 200/(3√n)≥Φ⁻¹(0.95)=1.644854. Thus n≤1642.7178; **largest integer n≈1642** under the CLT approximation. This is not an exact guarantee for an unknown output distribution.

(c) Assuming daily output is nonnegative, N≥220 means T_219≤1000. Therefore P(N≥220)≈Φ((1000−1095)/(3√219))≈0.016184.

### Q40 — Difference of sample means

For Uniform(0,1), μ=1/2, variance=1/12. E[W]=0. Var(W)=32/(12·16²)=1/96. SD=1/√96. Thus

$$P(|W|<0.001)\approx2\Phi(0.001\sqrt{96})-1\approx0.0078175.$$

## H. Markov chains and steady state

**Convention:** Matrix entry P_ij is the probability of moving from state j to state i. State vectors are columns and V_(n+1)=PV_n. The row convention in the book is equivalent by transposition.

### Q41 — Two-state chain

$$P=\begin{bmatrix}.8&.6\\.2&.4\end{bmatrix},\quad V_0=\begin{bmatrix}1\\0\end{bmatrix},\quad V_1=\begin{bmatrix}.8\\.2\end{bmatrix},\quad V_2=\begin{bmatrix}.76\\.24\end{bmatrix}.$$

At equilibrium 0.2u=0.6b and u+b=1. Hence V*=(0.75,0.25)^T.

### Q42 — Absorbing boundaries

$$P=\begin{bmatrix}1&.3&0&0\\0&.4&.3&0\\0&.3&.4&0\\0&0&.3&1\end{bmatrix}.$$

Starting at state 2: V₀=(0,1,0,0)^T, V₁=(.3,.4,.3,0)^T, V₂=(.42,.25,.24,.09)^T. All components sum to 1. States 1 and 4 are absorbing.

### Q43 — Interarrival times

Use state r∈{0,1,2,3}, where r is the number of steps until the next arrival, and r=0 indicates an arrival now. Immediately after state 0, the next state is 0,2,3 with probabilities .2,.3,.5, respectively. For any r>0 the next state is r−1 with probability 1.

$$P=\begin{bmatrix}.2&1&0&0\\0&0&1&0\\.3&0&0&1\\.5&0&0&0\end{bmatrix}.$$

### Q44 — Aggregation of states

No, not in general. Within L, a mouse at tile m can move to R with probability 1/2; a mouse at any other L tile cannot move to R in one step. The aggregated transition probability therefore depends on the hidden position. For a concrete history comparison, initialize the tile chain in its stationary distribution (every tile has positive mass). Given current signal L and previous signal R, the mouse must now be at tile m, so the next signal is R with probability 1/2. Given only current L, there is positive probability of being at other L tiles, so the next R probability is strictly less than 1/2. Thus knowing the previous signal provides extra predictive information, violating the Markov property.

### Q45 — Spider and fly

Use state d=absolute separation, with d=0 absorbing. For d≥2: next separation is d−2 with probability .3, d−1 with probability .4, and d with probability .3. At d=1, assuming simultaneous movement and capture only when they land at the same point, a swap leaves distance 1 rather than capturing: P(1→0)=.4 and P(1→1)=.6. At 0: P(0→0)=1. All positive distances are transient: distance never increases and there is a positive chance of decrease at each step, so absorption occurs almost surely. State 0 is recurrent and absorbing. If crossing counts as capture instead, P(1→0)=.7 and P(1→1)=.3; the classification is unchanged. The first convention matches the DPP wording.

### Q46 — Test difficulty

Ordering H,M,E, the column matrix is

$$P=\begin{bmatrix}0&.25&.25\\.5&.5&.25\\.5&.25&.5\end{bmatrix}.$$

Symmetry gives m=e. The first balance equation is h=.25(m+e)=.25(1−h), so h=.2 and m=e=.4. Steady state: **(.2,.4,.4)^T**.

### Q47 — Birth-death transitions

Use the DPP row matrix as given (or transpose for class calculations). Balance: .6π₁=.3π₂ and .2π₂=.2π₃. Thus π=(.2,.4,.4).

(b) First observed transition birth probability = .2(.6)+.4(.2)=.20.

(c) Ignore self-loops until the state changes. Conditional birth probabilities from states 1,2,3 are 1, .2/(.3+.2)=.4, 0. Average over initial π: .2+.4(.4)=.36.

(d) State 2 before observed birth: .4(.2)/.20=.4.

(e) State 2 before first actual birth (conditioning on first change being birth): .4(.4)/.36=4/9.

(f) Probability a transition changes state = .2(.6)+.4(.5)+.4(.2)=.40. Conditional birth probability=.20/.40=.5.

(g) Probability of a changing transition into state 2 = .2(.6)+.4(.2)=.20. Conditional probability=.20/.40=.5.

### Q48 — Symbolic two-state chain

The two states communicate because α,β>0; both have self-loops since α,β<1. The finite irreducible chain is recurrent and aperiodic.

Let s=α+β and r=1−s. In the book's row convention:

$$P^n=\frac1s\begin{bmatrix}\beta+\alpha r^n&\alpha(1-r^n)\\\beta(1-r^n)&\alpha+\beta r^n\end{bmatrix}.$$

Proof by induction: for n=0 this is the identity. Multiplying by P for the next step replaces r^n by r^(n+1); equivalently u_(n+1)=β+(1−α−β)u_n for the probability of state 1, whose solution is u_n=β/s+(u₀−β/s)r^n. The second component is 1−u_n; starting from each state gives both rows. As |r|<1, stationary probabilities are (β/s, α/s). Transpose the displayed matrix for the column convention.

### Q49 — Replacement frequency

One gate's service life L=min(G,m), where G~Geometric(p) counts days to crash. P(L≥k)=(1−p)^(k−1), k=1,…,m. Thus E[L]=Σ(k=1 to m)(1−p)^(k−1)=[1−(1−p)^m]/p for p>0. The renewal long-run replacement rate is **p/[1−(1−p)^m] per day**. For p=0 the rate is 1/m.

### Q50 — Doubly stochastic chain

Let π_i=1/m. In row convention, (πP)_j=(1/m)Σ_i P_ij=1/m, so uniform π is stationary. With a single recurrent class in a finite chain the stationary distribution is unique; the strictly positive uniform vector implies there are no transient states here. If also aperiodic, transition probabilities converge to π for every initial state. Periodicity does not invalidate stationarity or uniqueness but may prevent pointwise convergence. For example, a deterministic two-state alternating chain has unique uniform stationary distribution, yet a chain started in state 1 oscillates between the two states.

## I. Basic probability and Bayes

### Q51 — Inclusion-exclusion

P(G∪C)=.6+.7−.4=.9. P(neither)=**.1**.

### Q52 — Biased die

Let each odd face have mass k and each even face mass 2k. Then 3k+6k=1, so k=1/9. Odd faces: 1/9 each; even faces: 2/9 each. P(X<4)=1/9+2/9+1/9=**4/9**.

### Q53 — Two dice

(a) 6/36=1/6.

(b) Of the six outcomes with sum ≤4, two are doubles: (1,1),(2,2). Probability=2/6=1/3.

(c) P(at least one 6)=1−(5/6)²=11/36.

(d) Among 30 ordered outcomes with different faces, 10 contain a 6. Probability=10/30=1/3.

### Q54 — Unusual coins

P(H)=1/3·1+1/3·0+1/3·1/2=1/2. Only the ordinary coin can show H with T opposite. Bayes: P(HT|H)=(1/3·1/2)/(1/2)=**1/3**.

### Q55 — Inspection

Accept only if all four items are among the 95 nondefective. Probability C(95,4)/C(100,4)=(95/100)(94/99)(93/98)(92/97)≈**0.811875**.

### Q56 — Unsuccessful search

Let F be failed search. P(F)=p_i(1−d_i)+(1−p_i)=1−p_i d_i. Bayes gives P(drawer i|F)=p_i(1−d_i)/(1−p_i d_i); P(drawer j|F)=p_j/(1−p_i d_i) for j≠i. Denominator assumed positive.

## J. Expectation, Mean and Variance

### Q57 — PMF and squared deviation

Normalization a=2(1+4+9)=28. Symmetry gives E[X]=0. Z=X² has PMF P(Z=0)=0, P(Z=1)=2/28, P(Z=4)=8/28, P(Z=9)=18/28. Hence E[Z]=(2+32+162)/28=7. Var(X)=7. Direct check: E[X²]=Σx⁴/28=2(1+16+81)/28=7.

### Q58 — Powers of two

Let m=b−a+1. The geometric series gives

$$E[X]=\frac{2^{b+1}-2^a}{m},\qquad E[X^2]=\frac{4^{b+1}-4^a}{3m}.$$

$$Var(X)=\frac{4^{b+1}-4^a}{3m}-\left(\frac{2^{b+1}-2^a}{m}\right)^2.$$

### Q59 — Joint PMF and profit

There are 7×3=21 equally likely pairs. For x=−2,…,4, P(X=x)=3/21=1/7. Y ranges from −3 to 5:

| y | −3 | −2 | −1 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 21P(Y=y) | 1 | 2 | 3 | 3 | 3 | 3 | 3 | 2 | 1 |

E[X]=(−2+4)/2=1. Given X=x, Y takes x−1,x,x+1 uniformly, so E[Y|X=x]=x, and E[Y]=1. Profit=100X+200Y; expected profit=**300 monetary units**.

### Q60 — Eggs

One day: uniform on {2,3,4,5,6}; mean 4, variance=(5²−1)/12=2. Over ten independent days, E[X]=10·4=40 and Var(X)=10·2=20.

---

## Quick exam reminders

- For discrete variables, sum probabilities over the support; for continuous variables, integrate the density.
- First-success geometric mean = 1/p and variance = (1−p)/p².
- Sample mean variance = σ²/n; sum variance = nσ² for independent observations.
- Chebyshev provides a bound; CLT provides an approximation, not a guarantee.
- For column-stochastic Markov chains, solve PV=V with entries of V summing to one.
