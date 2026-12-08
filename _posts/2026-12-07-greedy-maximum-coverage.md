---
title: "Greedy Maximum Coverage"
summary: "TODO: one-line hook for the blog list."
math: true
published: false
---

Note. Hurried post, because I'm prepping for final exam. This assumes you know basic probability theory; I hope to eventually rewrite it to make it prerequisite-free.

Let $$U$$ be the universe of $$n$$ elements. The universe has at least 1 element.

We are given sets $$S_1, \dots, S_m \subseteq U$$ whose union is $$U$$.

We want to solve the maximum coverage problem, which is basically: choose at most $$k$$ sets to maximize the number of distinct elements covered.

The greedy strategy is:

1. Choose the set containing the largest number of currently uncovered elements.
2. Repeat.

This is a $$(1-1/e)$$-OPT algorithm.

Let $$\text{OPT}$$ be the max no. of elements that $$k$$ sets can cover.

Let $$x_i$$ be the no. of new elements covered in round $$i$$.

Let $$y_i$$ be the no. of new elements covered from round 1 to round $$i$$. Then, $$y_i = x_1 + x_2 + \dots + x_i$$.

Let $$z_i = \text{OPT} - y_i$$. Fix an optimal collection of $$k$$ sets, let $$U^\star$$ be their union.

At round $$i$$, $$y_i$$ elements have been covered in total. At least $$\text{OPT} - y_i = z_i$$ are yet to be covered. These elements lie within the $$k$$ optimal sets.

At least one of these sets contains $$z_i/k$$ uncovered elements. Greedy chooses the set with maximum uncovered elements, so greedy ensures that at least $$z_i/k$$ are added in round $$i+1$$. That is,

$$x_{i+1} \geq z_i/k$$

$$z_{i+1} = z_i - x_{i+1} \leq z_i - z_i/k = (1-1/k)z_i$$

Each round removes at least $$1/k$$ of the remaining gap.

So $$z_k \leq (1-1/k)^k \cdot (\text{OPT} - 0) \geq e^{-1}\text{OPT}$$.

So $$y_k \geq [1 - (1 - 1/k)^k]\text{OPT} \geq (1-1/e)\text{OPT}$$
