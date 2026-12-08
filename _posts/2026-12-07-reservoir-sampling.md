---
title: "Reservoir Sampling"
summary: "TODO: one-line hook for the blog list."
math: true
published: false
---

Note. Hurried post, because I'm prepping for final exam. This assumes you know basic probability theory, I hope to eventually rewrite it to make it prerequisite-free.

The problem of reservoir sampling is as follows: A stream of items $a_1, a_2, \dots, a_n$ arrives one at a time. We may read a stream only once, we don't know $n$. Our goal is to obtain a uniform random sample while storing very few items.

Suppose, we're allowed to store only 1 item. Our goal is that after $n$ items arrive, the probability of the sample being some $a_j$ is $1/n$ (that's what is the meaning of uniform random sample after all). So, which item to store?

Let the sample be set to the first item that arrives, $a_1$. When item $a_i$ arrives, replace the stored item by $a_i$ with probability $1/i$.

Why does this give a uniform random sample? When $a_j$ arrives, it is selected with probability $1/j$. It survives through every later step $i$ with probability $1-1/i$ since with probability $1/i$, $a_i$ is chosen.

$$\Pr[\text{sample} = a_j \text{ from position } j] = \frac{1}{j} \prod_{i=j+1}^{n} \left(1 - \frac{1}{i}\right) = \frac{1}{j} \cdot \frac{j}{n} = \frac{1}{n}.$$
