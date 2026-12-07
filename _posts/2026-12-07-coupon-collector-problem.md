---
title: "Coupon Collector Problem"
summary: "Me making the most of my final exam for Algorithms."
math: true
---

Note. This assumes you know basic probability theory, I hope to eventually rewrite it to make it prerequisite-free.

Suppose there are $$n$$ coupon types. Say $$A_1, A_2, \dots, A_n$$. Each draw returns a uniformly random type out of $$A_1, A_2, \dots, A_n$$. What's the expected number of draws required to see all $$n$$ types at least once?

Suppose we already drew $$i$$ different types. For the next draw to be a new type, it will be with probability $$(n-i)/n$$. For the next draw to be a repeat, it will be with probability $$i/n$$. Remember each draw is an independent draw.

Let $$T_i$$ denote the number of additional draws to receive the next new type i.e. the $$(i+1)$$-th type.

What is $$\mathbb{E}[T_i]$$?

$$\mathbb{E}[T_i] = \mathbf{1}(T_i \geq 1) + \mathbf{1}(T_i \geq 2) + \mathbf{1}(T_i \geq 3) + \dots$$

$$T_i \geq 2$$ is true with a probability of $$i/n$$ because the first additional draw is a repeat with probability $$i/n$$. $$T_i \geq 3$$ is true with a probability of $$(i/n)^2$$ because both the first and second additional draw are repeats with combined probability of $$(i/n)^2$$. And so on.

So,

$$\mathbb{E}[T_i] = 1 + \frac{i}{n} + \left(\frac{i}{n}\right)^2 + \dots = \frac{1}{1 - i/n} = \frac{n}{n-i}$$

$$\boxed{\mathbb{E}[T] = \sum_{i=0}^{n-1} \mathbb{E}[T_i] = n \left(1 + \frac{1}{2} + \dots + \frac{1}{n}\right) = nH_n = \Theta(n \log n).}$$

Thus, expected number of draws to get all $$n$$ types at least once is $$\Theta(n \log n)$$.
