---
title: "The k-Center Problem: Farthest Point First"
summary: "TODO: one-line hook for the blog list."
math: true
published: false
---

Note. Hurried post, because I'm prepping for final exam. This assumes you know basic probability theory, I hope to eventually rewrite it to make it prerequisite-free.

We are given a set of $$n$$ points $$V$$. We need to choose $$k$$ of them to serve as centres, forming a set $$S \subseteq V$$ with $$|S| = k$$.

For a point $$v \in V$$, let $$d(v, S) = \min_{s \in S} d(v, s)$$ be the distance from $$v$$ to its nearest centre in $$S$$. Let $$r(S) = \max_{v \in V} d(v, S)$$ be the largest such distance, taken over all points, i.e. how far the worst-off point is from its nearest centre.

<To draw a diagram to illustrate>

The goal is to minimize $r(S)$ i.e. the distance between the farthest point and its nearest k-centre.

A very simple algorithm called the Gonzalez's Farthest-first algorithm achieves this with a 2-approximation guarantee.

1) Pick an arbitrary point as the first center
2) Pick the farthest point from the current set of centres as the second centre.
Repeat up to k centres.

Why is it 2-approximate?

Let $$S^\star = \{s_1^\star, s_2^\star, \dots, s_k^\star\}$$ be the optimal set of centres. Partition $$V$$ into optimal clusters $$V_1^\star, V_2^\star, \dots, V_k^\star$$. Every point in $$V_i^\star$$ is within distance $$r^\star$$ of $$s_i^\star$$; this $$r^\star$$ is our optimal $$r(S)$$.

We are going to show that Gonzalez algorithm achieves $r(S)$ which is at most $$2r^\star$$.

Let $$S = \{s_1, s_2, \dots, s_k\}$$ obtained via Gonzalez algorithm. Suppose $$V$$ is partitioned into the same optimal clusters $$V_1^\star, V_2^\star, \dots, V_k^\star$$.

There are 2 cases:

a) Every optimal cluster contains a chosen centre: Then, any 2 points within this optimal cluster are at distance at most $2r^\star$. Meaning that the distance between any point in this optimal cluster and the chosen centre is also at most $2r^\star$.

b) There is an optimal cluster that contains no chosen centre: Then, there is another optimal cluster that contains at least 2 chosen centres. Let's call them $s_x$ and $s_y$. Suppose by Gonzalez algorithm, $s_x$ was chosen first. The distance between any point in the optimal cluster and $s_x$ is clearly as in previous case at most $2r^\star$. $s_y$ is the farthest point from $s_x$ but still within the same optimal cluster, meaning this farthest distance is also $2r^\star$. Since $s_y$ is also in this optimal cluster, again as in previous case the distance between any point in the optimal cluster and $s_y$ is at most $2r^\star$.

Thus every point is within $2r^\star$ of a centre. Adding more centres can only decrease these distances.