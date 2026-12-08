---
title: "The Secretary Problem"
summary: "TODO: one-line hook for the blog list."
math: true
published: false
---

Note. This assumes you know basic probability theory, I hope to eventually rewrite it to make it prerequisite-free.

One time when my partner and I went to shop mangoe, he explained to me the secretary problem. We visited mango sellers in an arbitrary order. At every mango seller, we compare this seller with all the previous sellers we'd seen. We must decide to mangoes there or not immediately; we cannot return to a seller that we rejected. We may buy mangoes from at least one seller.

Let me restate this as the secretary problem. There are n candidates with distinct qualities. Their arrival order is a uniformly random permutation,
and n is known in advance. When a candidate arrives, we can compare that candidate with those already
seen. We must accept or reject immediately; rejected candidates cannot be recalled. We may accept at
most one candidate.

The goal here is to maximize rhw probability of choosing the best candidate among all n.

Intuitively, what would you do? Think of mangoes. You first want to window shop a bunch of mango sellers initially, to get a sense of the price-quality tradeoff, pick your desired "best tradeoff". Now, if you find a mango sellers achieving a tradeoff atleast this much, you will buy mangoes from that seller.

Let's do the same here. We choose a cut off $r$. Reject the first $r$ candidates, remember the best quality $M$ among them. Accept the first candidate that beats $M$, then stop.

Why is it important that the candidates arrive in a "random" order? Suppose they didn't. Consider a fixed order where the best candidates come first. Then, for any $r \geq 1$, of course the best candidate is rejected with probability 1. Random arrival order, sort of implies that the best candidate is spread uniformly among the positions, so the "observation" phase is basically observing a random sample of candidates (think: random sample of mango sellers to get a sense of desired tradeoff).

With random arrival order, what's the success probability?

Let $r = \lambda n$ where $0 < \lambda < 1$. Let $B$ denote best candidate.

If $B$ arrives at position $i > \lambda n$, then it gets selected only when the best among the first $i-1$ candidates occurred among the first $\lambda n$ candidates observed. Due to the random arrival order assumption, each of the $i-1$ candidates is equally likely to be the "previous best candidate". By random arrival order assumption, each of the $n$ positions is also equally likely to correspond to $B$.

$$
\begin{aligned}
\Pr[\text{success}] &= \sum_{i=\lambda n+1}^{n} \Pr[\text{success} \mid B \text{ at } i] \, \Pr[B \text{ at } i] \\[1em]
&= \sum_{i=\lambda n+1}^{n} \frac{\lambda n}{i-1} \cdot \frac{1}{n} \\[1em]
&= \lambda \sum_{i=\lambda n+1}^{n} \frac{1}{i-1} \\[1em]
&\approx \int_{\lambda}^{1} \frac{\lambda}{x} \, dx \\[1em]
&= \lambda \big[\ln x\big]_{\lambda}^{1} \\[1em]
&= -\lambda \ln \lambda.
\end{aligned}
$$

A simple calculation shows that $$-\lambda \ln \lambda$$ is maximized when $$\lambda = 1/e$$.
