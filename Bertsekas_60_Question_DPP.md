# Probability & Statistics — 60-Question DPP

**For:** IIITA M.Tech Mathematics for IT end-sem preparation  
**Source:** Dimitri P. Bertsekas and John N. Tsitsiklis, *Introduction to Probability*, 2nd ed. (2008), uploaded PDF.

**How to use:** Each item is a distinct, source-based practice problem, reworded for readability. `Ch 2 P1` means Chapter 2, Problem 1. PDF pages are the 1-based viewer page numbers in your uploaded 539-page file, not necessarily the printed page numbers. A few long exercises use only the listed subparts; two Markov-chain worked examples are converted into unsolved practice. No solutions are included. The 2023 golden-ticket, five-keys, and three-prisoners questions are deliberately excluded because you have already practiced them. Solve the priority sections first; foundation questions are at the end.

For Markov chains, the textbook uses rows as starting states. Your class uses columns as starting states: transpose the textbook's row-stochastic matrix and use column state vectors, V(n+1) = PV(n). Both conventions describe the same chain.

## A. PMF, PDF and CDF — 9 questions (Q1–9)

### Q1 — PMF of a points total
*Ch 2 P1 | PDF p.129*

A soccer team plays two independent matches. The probability of not losing is 0.4 for the first match and 0.7 for the second. Conditional on not losing, a win and a draw are equally likely. A win earns 2 points, a draw 1, and a loss 0. Find the PMF of total points over the two matches.

### Q2 — Stopping-time PMF
*Ch 2 P3 | PDF p.129*

Two chess players play until the first non-drawn game; the match is declared a draw after 10 consecutive draws. Each game independently ends in a win for Fischer, a win for Spassky, or a draw with probabilities 0.4, 0.3, and 0.3. Find (a) the probability Fischer wins the match; (b) the PMF of match duration in games.

### Q3 — PMF with a finite network buffer
*Ch 2 P5 | PDF pp.129–130*

A packet buffer can hold at most b packets. In the first of two slots, a Poisson(λ) number of packets arrives; excess packets are discarded. In the second slot, min(c, number stored) packets are transmitted, where 0 < c < b. Initially the buffer is empty. Find the PMF of the number of packets remaining at the end of each slot and the probability of discarding any packets during the first slot.

### Q4 — PMF of a transformed discrete variable
*Ch 2 P14 | PDF p.132*

X is uniform on the integers 0 through 9. Find the PMFs of (a) Y = X mod 3; (b) Y = 5 mod (X + 1).

### Q5 — Transformation with repeated outputs
*Ch 2 P15 | PDF p.132*

K is uniform on the integers from −n to n. Set X = a^|K| for a > 0, and Y = ln X. Find the PMF of Y. Consider the special case a = 1 as well.

### Q6 — Verify and integrate a PDF
*Ch 3 P2 | PDF p.194*

For λ > 0, a random variable X has density f(x) = (λ/2)e^(−λ|x|) on the real line. Verify that the density integrates to 1 and calculate its mean and variance.

### Q7 — CDF to PDF using geometry
*Ch 3 P5 | PDF p.196*

A point is selected uniformly from the interior of a triangle of height h. Let X be its perpendicular distance from the base. Find the CDF and PDF of X.

### Q8 — Continuous and mixed distributions
*Ch 3 P7 | PDF p.196*

A dart hits a circular target of radius r uniformly over its area. Let X be the distance from the center. (a) Find the PDF, mean and variance of X. (b) For an inner radius t, 0 < t < r, the score S is 1/X when X ≤ t, and 0 otherwise. Derive the CDF of S and decide whether S is continuous.

### Q9 — PDF normalization and conditioning
*Ch 3 P19 | PDF pp.200–201*

The PDF of X is f(x) = c/x² for 1 ≤ x ≤ 2, and 0 elsewhere. (a) Find c. (b) For A = {X > 1.5}, compute P(A) and the conditional PDF of X given A. (c) For Y = X², compute E[Y | A] and Var(Y | A).

## B. Bernoulli and Binomial — 5 questions (Q10–14)

### Q10 — Majority of independent games
*Ch 2 P6 | PDF p.130*

A basketball team wins each game independently with probability p. A series has an odd number n of games and the team wins the series by winning a majority. For which values of p is a five-game series preferable to a three-game series? Generalize to series lengths 2k + 1 versus 2k − 1 for positive integer k.

### Q11 — Shifted binomial PMF
*Ch 2 P13 | PDF p.132*

A family has five biological children and two adopted girls. Assume the sexes of the five biological children are independent, with equal probabilities of boy and girl. Find the PMF of the total number of girls among all seven children.

### Q12 — Bernoulli sum and variance of delay
*Ch 2 P38 | PDF p.142*

Four traffic signals are independently red or green, each with probability 1/2. Find the PMF, mean, and variance of the number of red signals. If each red signal adds exactly two minutes to an otherwise fixed commute, find the variance of commuting time.

### Q13 — Binomial and conditional binomial
*Ch 6 P1 | PDF p.335*

Each of n packages independently goes onto a red truck with probability p or a green truck with probability 1 − p. Let R and G be their respective counts. Find (a) PMF, mean and variance of R; (b) probability that the first package is alone on its truck; (c) probability that at least one truck contains exactly one package; (d) mean and variance of R − G; (e) conditional PMF, mean and variance of R if the first two packages both go to the red truck (n ≥ 2).

### Q14 — Bernoulli trials and stopping events
*Ch 6 P2 | PDF p.335*

A student independently fails each quiz with probability 1/4. Find (a) the probability of exactly two failures in the next six quizzes; (b) the expected number of passes before the third failure; (c) probability that failures two and three occur on quizzes eight and nine, respectively; (d) probability of two consecutive failures before two consecutive passes.

## C. Poisson and Uniform — 6 questions (Q15–20)

### Q15 — Binomial versus Poisson approximation
*Ch 2 P2 | PDF p.129*

At a party with 500 other guests, assume birthdays are independent and uniformly distributed over 365 days. Find the probability exactly one other guest shares your birthday, first exactly and then by a Poisson approximation.

### Q16 — Poisson approximation with capacity
*Ch 2 P4 | PDF p.129*

An ISP has 50 modems and 1,000 customers. Each customer independently needs a connection at a given time with probability 0.01. (a) Find the PMF of the number of modems actually in use. (b) Repeat using a Poisson approximation to demand. (c) Give exact and approximate expressions for the probability that demand exceeds capacity.

### Q17 — Poisson approximation at the expected count
*Ch 2 P41(a,b) | PDF p.143*

A motorist drives five days a week for 50 weeks. Independently on each day, the probability of receiving a ticket is 0.02. If X is the annual ticket count, find P(X = E[X]) using the exact distribution and a Poisson approximation.

### Q18 — Two successive uniform choices
*Ch 3 P21 | PDF p.201*

A stick of length ℓ is broken uniformly at random, and the piece containing the left endpoint is kept; call its length Y. Repeat the operation on that piece, leaving length X. Find the joint PDF of X and Y, marginal PDF of X, and E[X]. Also evaluate E[X] using X = Y(X/Y).

### Q19 — Expected distance of uniform points
*Ch 4 P7 | PDF p.256*

Two points X and Y are independently uniform on [0,1]. Show that their expected distance E[|X − Y|] is 1/3.

### Q20 — Combining Poisson counts
*Ch 6 P8 | PDF p.338*

Accidents occur at Poisson rate 5 per hour from 8 a.m. to 9 a.m., and independently at rate 3 per hour from 9 a.m. to 11 a.m. Determine the PMF of the total number of accidents over the three-hour period.

## D. Exponential distribution — 4 questions (Q21–24)

### Q21 — Waiting time with a point mass
*Ch 3 P6 | PDF p.196*

A bank customer is equally likely to find zero or one customer ahead. If one is ahead, the remaining service time is exponential with parameter λ. Find the CDF of the waiting time (including the possibility of no wait).

### Q22 — Exponential appointments
*Ch 3 P20 | PDF p.201*

Two appointments are scheduled for the same time. Independent appointment durations are exponential with mean 30 minutes. The first student arrives on time and the second arrives five minutes late. The professor serves one student at a time. Find the expected elapsed time between the first student's arrival and the second student's departure.

### Q23 — Sum of exponential random variables
*Ch 4 P8 | PDF p.256*

X and Y are independent exponential random variables with common rate λ. Derive the PDF of Z = X + Y.

### Q24 — Competing exponential lifetimes
*Ch 4 P14 | PDF p.257*

Two independent light-bulb lifetimes X and Y are exponential with respective rates λ and μ. Show that the first failure time Z = min(X,Y) is exponential with rate λ + μ.

## E. Gaussian / Normal distribution — 4 questions (Q25–28)

### Q25 — Normal standardization
*Ch 3 P11 | PDF p.198*

X is normal with mean 0 and variance 1; Y is normal with mean 1 and variance 4. Find (a) P(X ≥ 1.5) and P(X ≤ −1); (b) the PDF of (Y − 1)/2; (c) P(−1 ≤ Y ≤ 1).

### Q26 — Normal tail probabilities
*Ch 3 P12 | PDF p.198*

X is normal with mean zero and standard deviation σ > 0. Using a standard normal table, calculate P(X ≥ kσ) and P(|X| ≥ kσ), for k = 1, 2, 3.

### Q27 — Normal distribution and unit conversion
*Ch 3 P13 | PDF p.199*

A city's temperature in Celsius is normally distributed with mean 10 and standard deviation 10. Find the probability that a randomly observed temperature is at most 59°F. Use F = 1.8C + 32.

### Q28 — Normal density normalization (proof)
*Ch 3 P14 | PDF p.199; theoretical exercise*

Prove that the Gaussian PDF integrates to 1. Hint from the book: square the integral of exp(−x²/2) over the real line, express it as a double integral, and convert to polar coordinates. Then standardize a general normal variable.

## F. Covariance and Correlation — 5 questions (Q29–33)

### Q29 — Covariance of sum and difference
*Ch 4 P17 | PDF p.259*

X and Y have the same finite variance. Prove that X − Y and X + Y are uncorrelated, without assuming that X and Y are independent.

### Q30 — Correlation of overlapping sums
*Ch 4 P18 | PDF p.259*

W, X, Y, Z each have mean zero and variance one, and are pairwise uncorrelated. Let R = W + X, S = X + Y, T = Y + Z. Compute ρ(R,S) and ρ(R,T).

### Q31 — Correlation with a quadratic transformation
*Ch 4 P19 | PDF p.259*

Suppose E[X] = 0, E[X²] = 1, E[X³] = 0 and E[X⁴] = 3. Set Y = a + bX + cX². Find the correlation coefficient ρ(X,Y), when Var(Y) > 0.

### Q32 — Properties of correlation (proof)
*Ch 4 P21 | PDF p.260; theoretical exercise*

For variables with positive finite variances, prove (a) |ρ(X,Y)| ≤ 1; (b) that a positive or negative linear relationship between centered X and centered Y yields correlation +1 or −1, respectively; (c) the converse, with probability one. Use Cauchy–Schwarz for (a).

### Q33 — Conditional independence versus covariance
*Ch 4 P27 | PDF p.263; theoretical exercise*

A biased coin's heads probability Q is itself random, with mean μ and positive variance σ². Conditional on Q, n tosses are independent Bernoulli(Q). Let Xi be the indicator of a head on toss i and X = ΣXi. Find (a) E[Xi] and E[X]; (b) Cov(Xi,Xj), and determine whether the Xi are independent unconditionally; (c) Var(X) using total variance, and verify with covariance.

## G. LLN, standard error, Chebyshev and CLT — 7 questions (Q34–40)

### Q34 — Standard error and Chebyshev sample size
*Ch 5 P1 | PDF p.293*

A statistician estimates a population's mean height using n independent samples and assumes a population SD of 1 metre. (a) Find the minimum n making the SD of the sample mean at most 1 cm. (b) Find n sufficient under Chebyshev's inequality to be within 5 cm of the actual mean with probability at least 0.99. (c) Revise both sample sizes if heights are all between 1.4 and 2.0 metres, using the variance bound for a bounded variable.

### Q35 — LLN sample-size sensitivity
*Ch 5 P4 | PDF p.297*

To estimate a population fraction f, take n independent Bernoulli(f) observations, with estimator M_n = S_n/n. Select the smallest n for which Chebyshev guarantees P(|M_n − f| ≥ ε) ≤ δ. Determine how the recommended n changes when (a) f is halved; (b) δ is halved. Account for rounding when obtaining an integer sample size.

### Q36 — Monte Carlo sample mean
*Ch 2 P42(a,b) | PDF p.143*

Choose independent uniform points in the unit square. For a subset A of area a, define Xi = 1 if the ith point lies in A and 0 otherwise. Let S_n = (X1 + ... + Xn)/n. Show E[S_n] = a and Var(S_n) → 0. Derive a recursion to update S_n using only S_(n−1) and Xn.

### Q37 — CLT for a binomial decision
*Ch 5 P8 | PDF p.299*

A fair roulette wheel, conditional on a result in 1 through 36, produces an odd number with probability 1/2. Observe 100 such independent rounds and declare the wheel biased if more than 55 outcomes are odd. Approximate the probability of an incorrect declaration using the normal approximation.

### Q38 — CLT versus Poisson approximation
*Ch 5 P9 | PDF p.299*

The probability a computer crashes at least once in a day is 0.05, independently across days. Approximate the probability of at least 45 crash-free days in the next 50 days using (a) normal approximation to the binomial and (b) Poisson approximation.

### Q39 — CLT for sums and unknown sample size
*Ch 5 P10 | PDF p.299*

Daily factory output Xn is i.i.d. with mean 5 and variance 9. (a) Approximate the probability total production over 100 days is less than 440. (b) Approximate the largest n such that P(X1 + ... + Xn ≥ 200 + 5n) ≤ 0.05. (c) If N is the first day cumulative production exceeds 1,000, approximate P(N ≥ 220).

### Q40 — CLT for the difference of two sample means
*Ch 5 P11 | PDF p.299*

X1, ..., X16 and Y1, ..., Y16 are mutually independent Uniform(0,1) variables. Let W = [(X1 + ... + X16) − (Y1 + ... + Y16)]/16. Numerically approximate P(|W − E[W]| < 0.001) using CLT.

## H. Markov chains, transition matrices and steady state — 10 questions (Q41–50)

### Q41 — Two-state chain and n-step probabilities
*Ch 7 Examples 7.1 and 7.5 | PDF pp.350–351, 363; worked model converted to practice*

A student is either up-to-date U or behind B. Given U this week, next week's probabilities are U:0.8 and B:0.2. Given B this week, they are U:0.6 and B:0.4. Construct the transition matrix. Starting from U, calculate the state vectors after one and two weeks, and solve the steady-state balance equations. The one/two-step calculations are practice applications of the book's model.

### Q42 — Four-state chain with absorbing boundaries
*Ch 7 Example 7.2 | PDF p.351; worked model converted to practice*

A particle moves along positions 1,2,3,4. At an interior position it moves left with probability 0.3, right with 0.3, or stays with 0.4. Positions 1 and 4 are absorbing. Build its transition matrix. Starting at position 2, compute the one-step and two-step probability vectors (practice applications of the example).

### Q43 — Constructing a chain from interarrival times
*Ch 7 P1 | PDF p.389*

Independent interarrival times take values 1, 3, 4 with probabilities 0.2, 0.3, 0.5 respectively. Construct a four-state Markov model of the arrival process, with one state representing an arrival occurring now. Specify its transition probabilities.

### Q44 — Markov property and state aggregation
*Ch 7 P2 | PDF p.389*

A mouse moves on a corridor of 2m tiles (m > 1). At interior tiles it goes left or right with equal probability; at either endpoint it moves inward with probability 1. A signal L is emitted on tiles 1 through m, and R on the remaining tiles. Determine whether the resulting L/R process is itself a two-state Markov chain. Justify.

### Q45 — Absorbing chain construction
*Ch 7 P4 | PDF p.389*

A spider moves one unit toward a fly per step. The fly moves one unit toward the spider with probability 0.3, one unit away with probability 0.3, or stays with probability 0.4. The initial separation is an integer; capture occurs when they land at the same location. Construct the relative-position Markov chain and classify its transient and recurrent states.

### Q46 — Three-state transition matrix and steady state
*Ch 7 P11 | PDF p.394*

An instructor sets hard, medium, or easy tests. After a hard test, the next is medium or easy with equal probability. After a medium or easy test, the next has the same difficulty with probability 0.5 and each of the other two difficulties with probability 0.25. Construct the chain and find its steady-state distribution.

### Q47 — Three-state balance equations and conditional transitions
*Ch 7 P13 | PDF pp.394–395, Fig. 7.22*

The textbook graph has three states. Using rows as starting states, its matrix is P = [[0.4,0.6,0],[0.3,0.5,0.2],[0,0.2,0.8]]. A transition to a higher-numbered state is a birth and to a lower-numbered state a death. Assume the process begins in steady state. Find (a) each state's probability; (b) probability the first observed transition is a birth; (c) probability the first actual change of state is a birth; (d) probability the state before the first observed transition was 2 given a birth; (e) the same conditional probability for the first actual state change; (f) probability the first observed transition is a birth given it changes the state; (g) probability it leads to state 2 given it changes the state.

### Q48 — Symbolic two-state steady state
*Ch 7 P17 | PDF p.395*

A two-state chain has p11 = 1−α, p12 = α, p21 = β, p22 = 1−β, where 0 < α,β < 1. (a) Show that its two states constitute an aperiodic recurrent class. (b) Derive the n-step transition probabilities by induction. (c) Find the steady-state probabilities. For the specific closed-form identities required in the original part (b), refer to the cited page.

### Q49 — Long-run replacement rate
*Ch 7 P18 | PDF p.395*

A parking gate is crashed independently each day with probability p and must then be replaced. Any gate surviving m days is also replaced as preventive maintenance. Find the long-run expected frequency of replacements.

### Q50 — Doubly stochastic steady state (proof)
*Ch 7 P22(b,c) | PDF p.400; theoretical exercise*

For a finite-state Markov chain with m states, one recurrent class, and a doubly stochastic transition matrix (each row and column sums to 1), show that the stationary probabilities are all 1/m. Explain the role of aperiodicity in convergence to these probabilities; discuss the periodic case and uniqueness of the balance-equation solution.

## I. Basic probability, conditioning and Bayes — 6 questions (Q51–56)

### Q51 — Complement and inclusion-exclusion
*Ch 1 P5 | PDF p.64*

In a class, 60% of students are geniuses, 70% like chocolate, and 40% belong to both groups. What is the probability a randomly selected student belongs to neither group?

### Q52 — Nonuniform probability law
*Ch 1 P6 | PDF p.64*

A six-sided die has each even face twice as likely as each odd face; faces of the same parity are equally likely. Construct the probability law and calculate P(roll < 4).

### Q53 — Conditional probability with dice
*Ch 1 P14 | PDF p.66*

Roll two independent fair six-sided dice. Find (a) probability of a double; (b) probability of a double given the sum is at most 4; (c) probability at least one die is 6; (d) probability at least one is 6 given their outcomes are different.

### Q54 — Bayes with unusual coins
*Ch 1 P16 | PDF p.67*

There are three coins: heads on both faces, tails on both faces, and a normal head/tail coin. One coin is selected uniformly and tossed; the visible face is heads. What is the probability the opposite face is tails?

### Q55 — Sampling without replacement
*Ch 1 P17 | PDF p.67*

A batch contains 100 items, five defective. Four different items are selected uniformly for inspection. The batch is rejected if any sampled item is defective. Find the probability of accepting the batch.

### Q56 — Bayes with unsuccessful search
*Ch 1 P19 | PDF p.67*

A paper lies in drawer j with probability p_j. If it is in drawer i, searching that drawer detects it with probability d_i. Alice searches drawer i but fails to find it. Calculate the posterior probability that the paper is in drawer j, separately for j = i and j ≠ i. Assume the unsuccessful-search event has positive probability.

## J. Expectation, mean and variance — 4 questions (Q57–60)

### Q57 — PMF normalization, expectation and variance
*Ch 2 P16 | PDF p.132*

The PMF of X is p_X(x) = x²/a for x = −3,−2,−1,0,1,2,3, and zero otherwise. Find a and E[X]. Then find the PMF of Z = (X−E[X])² and use it to compute Var(X). Verify by direct calculation.

### Q58 — Mean and variance of powers of two
*Ch 2 P18 | PDF p.132*

For positive integers a ≤ b, X is equally likely to be any of 2^a, 2^(a+1), ..., 2^b. Calculate its mean and variance in closed form.

### Q59 — Joint and marginal PMFs; linear expectation
*Ch 2 P24 | PDF p.134*

An investor holds 100 shares of stock A and 200 shares of stock B. Their respective price changes X and Y have a joint PMF uniform on integer pairs satisfying −2 ≤ x ≤ 4 and −1 ≤ y−x ≤ 1. Find the marginal PMFs, means of X and Y, and expected total profit.

### Q60 — Sum of independent uniform discrete variables
*Ch 2 P39 | PDF pp.142–143*

Each morning a person independently eats an equally likely number of eggs from {2,3,4,5,6}. Let X be the total eaten over ten days. Find E[X] and Var(X).

---

## Suggested fast practice order

- First: Q1, Q3, Q6–9, Q12–13, Q15–16, Q21–24, Q25–27, Q29–31, Q34–39, Q41–42, Q46–48.
- Next: the remaining priority questions Q1–50.
- Finally: Q51–60 for foundation revision.

The selection targets the supplied syllabus, not every advanced topic in the book. The textbook has worked solutions immediately after some theoretical exercises; avoid reading those until you have attempted the question.
