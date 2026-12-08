---
title: "Randomized Quick Sort"
summary: "Me making the most of my final exam for Algorithms"
math: true
---

Note. This assumes you know basic probability theory, I hope to eventually rewrite it to make it prerequisite-free.

What is randomized quick sort?

You are given an array $$A$$ of $$n$$ elements. Your job is to sort it. If $$n=1$$, then this array is already sorted. Else, pick an element from the array uniformly at random and call it pivot $$p$$. Let $$L$$ consist of the elements smaller than $$p$$ (in the same current unsorted order), and $$R$$ consist of the elements larger than $$p$$. Then $$\mathrm{sorted}(A)$$ is nothing but $$\mathrm{sorted}(L), p, \mathrm{sorted}(R)$$. You see the recursive nature of the algorithm.

For this fixed input $$A$$, and random choices made by the algorithm $$r$$, the expected running time be $$\mathbb{E}_r[T(A, r)] = O(n \log n)$$. This holds for every input $$A$$ of size $$n$$.

Why? Since the running time is the number of comparisons, we want to count the expected number of comparisons. So let's do that.

Let's label each element of the array by its sorted rank ranging from $$1, 2, \dots, n$$. Consider rank $$i$$ and rank $$j$$. If $$i<j$$, $$X_{ij} = 1$$ if ranks $$i$$ and $$j$$ are compared, and $$X_{ij}=0$$ otherwise.

How many times are rank $$i$$ and rank $$j$$ compared? They are compared ONLY when the pivot is either $$i$$ or $$j$$.

For each possible block $$B$$ containing both rank $$i$$ and rank $$j$$, let $$E_B$$ be the event when rank $$i$$ and rank $$j$$ first separate i.e. are not part of the same block anymore. This happens when the pivot is either $$i$$ or $$j$$.

So basically,

$$\Pr[X_{ij} = 1 \mid E_B] = \frac{\Pr[\text{pivot is } i \text{ or } j \mid B]}{\Pr[\text{pivot is one of } i, i+1, \dots, j \mid B]}$$

Exactly one $$E_B$$ occurs so $$\sum_B \Pr[E_B] = 1$$.

$$
\begin{aligned}
\Pr[X_{ij} = 1] &= \sum_B \Pr[X_{ij} = 1 \mid E_B] \, \Pr[E_B] \\
&= \frac{2}{j - i + 1} \sum_B \Pr[E_B] = \boxed{\frac{2}{j - i + 1}}.
\end{aligned}
$$

Remember we need to count the number of comparisons $$C$$ which is nothing but $$X_{ij}$$ summed over all possible $$(i, j)$$ where $$i < j$$.

$$
C = \sum_{1 \le i < j \le n} X_{ij}, \qquad \mathbb{E}[C] = \sum_{1 \le i < j \le n} \frac{2}{j - i + 1}.
$$

Each $$i$$ in the above summation contributes at most $$2H_n$$, so overall, $$\mathbb{E}[C] \le 2nH_n \le 2n(1 + \ln n)$$.

You see now how we get expected no. of comparisons and thus our expected run time as $$O(n \log n)$$.
