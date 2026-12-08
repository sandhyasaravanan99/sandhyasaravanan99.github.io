---
title: "Introduction to Oblivious RAM"
summary: "Encrypting your data is not enough. The patterns in which they are accessed can reconstruct data in the clear."
math: true
published: false
---

My reading the ORAM tutorial paper by Elaine Shi and Srini Devadas.

Suppose my data can be represented as a simple memory array, say $Mem$. I want to outsource this data to the Google Cloud server because I can't afford to store this huge data on my local PC. But because I don't trust Google, I don't want them to see this data. Then, I want to retrieve certain portions of this data to retrieve the data that I need. By retrieving portions of data, really this means I want to retrieve $Mem[5], Mem[4], Mem[4], Mem[7], Mem[4]$.  Google may not be able to see the data because it's not encrypted, but they can definitely see that I'm accessing $Mem[5], Mem[4], Mem[4], Mem[7], Mem[4]$. If Google knew by chance the most frequent memory block contains "ADHD", Google can map every $Mem[4]$ access to "ADHD" since that's most frequent memory block access.

Now you need to trust me on this, in most applications, revealing these access patterns to the organization hosting this data is dangerous! Even the LLM services that you use so often, reveals access patterns at several stages of inference, that has led to attacks that essentially reverse your prompt purely from observation of these access patterns!

So what we're looking for is some kind of cryptographic tool that "provably hides access patterns". That tool is what we call Oblivious RAM.

What does it mean to hide access patterns though? What does ORAM guarantee?
1. Which memory block is accessed should not be revealed. That is, if the memory block accesses are $Mem[0], Mem[2]$, the data host which we will now refer to as the adversary, cannot learn $0, 2$.
2. When a memory block was last accessed (timing). That is given a sequence of $q$ accesses, it should not be possible to pinpoint which of those q accesses maps to a particular $Mem[0]$ or a particular $Mem[2].
3. Whether a single block is repeatedly accessed should not be revealed (frequency). This means that if $Mem[4]$ repeats with frequency 3, one should not learn this.
4. whether memory blocks are being accessed together (co-occurrence). This means, if $Mem[0]$ and $Mem[2]$ are being accessed together, the adversary shouldn't learn this.
5. whether each access is a read or a write.

One question you might ask, shouldn't you ensure that the contents of the memory block is also hidden? That's an orthogonal problem that can be handled via encryption.

An ORAM algorithm or client converts logical memory accesses to physical memory accesses. These physical memory accesses are what the server/memory sees.

A very neat way to define the security of an ORAM scheme (all those 5 points get covered as a result)

Let each access be of the form (read, addr) or (write, addr, data). Let the logical request sequence be $X$, let the random variable $Addresses(X)$ denote physical accesses. ORAM security translate to:

For an 2 logical access sequences $X_0$ and $X_1$ of same length $Addresses(X_0) \sim Addresses(X_1)$.

This $sim$ can be computational indistinguishability or statistical indistinguishability.

What are the various metrics to measure cost of an ORAM algorithm?
1) (Number of physical accesses) times (size of a physical memory block)

Let's discuss some naive solutions to go about this.
1) Client just reads all blocks from server for every logical access. Which means if there are $N$ memory blocks, for every access to ONE blocks, the clients read $N$ blocks each time. This is crazy expensive!
2) Client does not outsource at all. By "client", we mean a party that can store only a small amount of blocks, which is either $O(1)$ or $O(N)$ where $N$ is the total size of the memory array.

Think again: We want an ORAM algorithm that translates logical accesses to physical accesses in a way that every time a block is accesses from physical memory, it is "moved around" in memory, so that it can't be traced to the earlier access (which breaks inference of timing and frequency associated with the access?). <To elaborate>

Now personally I'm really interested in the costs of the various ORAM algorithms that exist, and the goal of writing this post is for me to personally get a sense of what are the various "efficient" ORAMs that exist. And because a lot of them are efficient in 1 metric, inefficient in another, I really need to make sense of this mess.

We have 2 families of ORAMs
1) Goldreich and Ostrovsky's Hierarchical ORAMs where the driving security property is computational indistinguishability between any 2 physical access sequences. Cost in terms of the only metric we know: $O(\log^3 N)$
2) Binary Tree ORAMs where the driving security property is statistical indistinguishability between 2 physical access sequences. Cost in terms of the only metric we know: $O(\log^3 N)$ in the original Binary Tree ORAM and $O(\log^2 N)$ in Path ORAM and Circuit ORAM. 

An important impossibility result regarding this cost: Every satatistically secure AND computationally secure ORAM must have at least $\omega(\log N)$ overhead.

How do we construct a computationally secure ORAM that achieves $\omega(\log N)$ overhead? The answer lies in OptORAMA.

Let's discuss the constructions of these 2 families of ORAMs. First, binary tree ORAMs.

Memory is organized in the form of a binary tree. Each node of this tree is called a bucket, and it stores $Z$ blocks, where $Z$ is "small" (either $poly \log N$ or $O(1)$). Some of the blocks are real i.e they actually hold client data, while some are dummy i.e. they don't have any useful data, they're just "confusion" blocks, important to achieve security.

The key idea that's important to achieve security aka Path invariant: There are $N$ memory blocks and $N$ paths. Each block is mapped to a random path (note that 2 blocks may map to same path too). At any point of time, irrespective of the accesses that have already occurred or are about to occur, this mapping is random <To elaborate>.

How does the ORAM algorithm know how to translate a logical memory location to a physical memory location? Suppose there exists a "position map" on the client side, that stores the mapped physical memory location for every local memory location. This is $O(N)$ blocks (I wish the theory folks wrote UNITS along with their asymptotic costs, it's like writing my weight is 0.05, while I have to then read between the lines, break my had to realize they meant megagrams -_-) and we'll get rid of this soon.

Consider the first access. Client consults this position map, accesses the corresponding requested first block successfully. If the client again accesses the logical first block via this same position map, the server will know that an access has repeated. So every time, a block is accessed, it needs to be "remapped". How? Pick a path at random. Set the position map entry as the leaf corresponding to this path. Move the block to this path. Where in the path?

One candidate is the new leaf of the new path. But if that happens, the server learns the new path! So if the server sees this new path being retrieved later, the server knows that this same block is retrieved again then.

Similarly, we can't write the block to any internal node that lies on the new path, because the server could learn the new path.

The only place seems like the root. However, the root has only $Z$ blocks and will easily overflow.

We need a mechanism to handle overflow. And we call this eviction. This is basically a maintenance operation performed upon every data access to ensure that none of hte buckets in the ORAM tree will overflow except with negligible in N failure probability. Why is this so important? Because if a bucket does overflow, then the block leading to the overflow could simply get lost since there is no space to hold it on the server. So via eviction, we just want to, whenever we can, move blocks closer to the leaves, to allow space to free up closer to the root.

Our eviction algorithm should achieve the following guarantees
1) The path picked to "evict" a block to is random (Path invariant).
2) The physical location accessed by eviction are independent of the actual location accessed while retrieving data.
3) Eviction is not costly (it should be at most the data access cost asymptotically imo)

For eviction: Upon every data access, choose 2 random buckets in every level of the tree for eviction (1 bucket if root level). These 2 random buckets are read by the client along with their 4 children buckets. For each bucket picked for eviction, write the real block to the child bucket that lies on the assigned path of the real block, and a dummy block to the other child bucket. What we say here is that eviction involves reading of $6 \log N$ buckets per access, (ewww this is soooo expensive! the data access itself costed only a whopping $\log N$ buckets).

With eviction, can we now prove that no bucket will overflow except with negligible in $N$ probability? For this to be true, $Z = \alpha \log N$. So every access costs $\log N$ position map levels times $\log N$ buckets times $Z$ which totally is $\alpha \log^3 N$ physical block accesses.

You would have seen that to evict ONE real block, 3 entire buckets totally costing $3\alpha \log N$ blocks need to be accessed. This is super inefficient! Path ORAM addresses this gap by leveraging a more aggressive eviction algorithm, which in turn requires only $Z = O(1)$ (except root bucket) for security (along with a more complicated proof).

What's this more aggressive eviction? Instead of separately picking 2 random buckets at random per level, just evict the real blocks from buckets that were just read via data access. Every block is associated with a path right? Just push the blocks into the deepest bucket possible while still ensuring that the block is on the same path. Thus total physical block accesses associated with 1 logical block access if $O(\alpha \log^2 N)$

There is one gap still in PathORAM that Circuit ORAM addresses: The client needs to store $O(Z\log N)$ blocks per access.

What if the client has only $O(1)$ space? Remember the more aggressive eviction done in Path ORAM which is basically repacking the blocks read from a path in a way that each block goes to the deepest bucket possible, allowed by the path? This is essentially a sorting of the blocks based on the path prefix (CHECK THIS). With enough memory, client can just sort locally. With $O(1)$ private memory, the client keeps the blocks in the server only, and does an oblivious bitonic sort which requires $O(\alpha log N)$ being sorted via $\log^2 (\alpha \log N)$ compare-and-swap operations.

With Circuit ORAM, a client with \(O(1)\) private blocks can perform eviction using three scans along the chosen eviction path. First, scan from the stash to the leaf. For each bucket, record the location (stash or higher bucket) of the block above it that can reach farthest down the path, provided that block can legally reach the current bucket based on its leaf label. Next, scan from the leaf back to the stash. When a bucket has a vacancy to fill, either an existing empty slot or one created by a scheduled outgoing move (a block might have already been assigned to a deeper bucket, so it will definitely leave current bucket), use its recorded location to schedule the farthest-reaching block from that location to fill the vacancy. Record the destination at the location the block will move from. Finally, scan from the stash to the leaf again, carrying one block at a time and dropping it at its scheduled destination.

What does a block contain? Just data? A block contains BOTH logical address and data. That's the only way the client can differentiate the actual memory block from the set of confusion blocks. This stuff is encrypted, so the server cannot see the data OR the address.


Hierarchical ORAMs: This relies on oblivious sort and oblivious hash table. So let's understand these building blocks first.

To achieve oblivious sort, a very popular way is Bitonic sort which costs $O(n \log^2 n)$ compare-and-swap gates to sort $n$ elements. The AKS sorting network costs $O(n \log n)$ compare-and-swap gates to sort $n$ elements, and is asymptotically optimal. However, AKS is concretely inefficient.

Bringing to you, oblivious bucket sort, which makes use of some randomness to achieve $O(n \log n)$ memory reads and writes for sorting $n$ elements. At a high level, this is basically a) Apply an oblivious random permutation on the list of $n$ elements b) Sort the list of $n$ elements using a non-oblivious comparison based sorting algorithm such as quicksort and mergesort. The oblivious random permutation hides the relative order between elements, which is otherwise revealed by a non-oblivious comparison based sorting algorithm.

Correctness of this oblivious random permutation is guaranteed if none of the buckets ever overflows/overflow with negligible probability. To guarantee this, size of the bucket $Z$ should be super logarithmic in security parameter $\lambda$, and there are $2n/Z$ buckets. Since then, there have been improvements to achieve the same asymptotic complexity of $O(n \log n)$ with $O(1)$ client space instead of $O\omega(\log \lambda)$

Next, Oblivious Hash Table for non-recurrent requests.

Consider a data array, where every element is either a real (key, value) pair or a dummy filler value called $\bot$. It's guaranteed that all real elements have distinct keys.

Oblivious hash table has 2 methods. Build(A) takes in data array $A$ and outputs a data structure. Lookup(k) outputs value v if key $k$ is real and exists in $A$. Else output $\bot$.

Okay, we called this oblivious. What's the definition of oblivious here? Suppose, we build the hash table from $A$ and do a series of lookups (let's call these lookups op). Then, $AccessPattern(A_0, op_0) \sim AccessPattern(A_1, op_1)$. For any two data arrays and
operation sequences of the same length, the access patterns in
oblivious hash tables are indistinguishable as long as the same
key is never looked up twice.

<To discuss construction with balls and bins hashing>

Building an oblivious hash table is basically calling the oblivious random bin assignment algorithm which incurs $O(n \log n)$ cost. For every lookup, the cost is the bin size, which is $Z = \omega(\log N)$.

These people seem to love using balls and bins everywhere, in a part of Path ORAM stash overflow proof, to build an oblivious hash table, in oblivious bucket sort, in Snoopy.

Anyway, now that we have a static oblivious hash table, how do we accommodate inserts, and deletes while still keeping it searchable i.e. convert it into a dynamic one? Remember, insert here simply means writing a new (key, value) pair into an address that holds $\bot$. And delete here means writing an overwriting an existing (key, value) pair with a $\bot$. Here is a very popular idea using Bentley and Saxe's static to dynamic transformation. Notice, how this idea is used in Asharov's Range ORAM paper as well, where instead of a static oblivious hash table, a static oblivious range tree is used. Similarly, in Priyanka's paper, a static searchable encryption index is used and SDa is built on that.

The key idea is hierarchical ORAM is to have $L = \log N$ levels. The i-th level capacity is $2^i$ meaning the size of the oblivious hash table at level $i$ is 2^i. Every level has a label called "empty" or "full". Whether each level is empty or full only depends on how many operations have been performed so far.

To lookup an element, start from smallest level. If it's full, look up its hash table. If element is found, do fake lookups to the remaining levels. Now, this element will have to be remapped. Put the retrieved element in smallest level if it is empty. If not empty, merge it with the elements in this level, copy this merged hash table to next level if that's empty. If not, repeat until you find a level that is empty or reach last level. This is essentially SDa.

The cost of lookup no. of levels $L = \log N$ times lookup cost at each level i.e. bin size $Z = \log N \alpha(N)$ where $\alpha(N)$ is a small super-constant function.

A level of size $2^i$ is rebuilt every $2^i$ steps. To rebuild a level of size $2^i$, the cost is $2^i \log 2^i$. By amortizing cost to each step, over $2^i$ steps, the cost is $<=\log N$. There are $\log N$ levels, so rebuild cost is $O(\log^2 N)$

One $\log N$ comes from the oblivious sort used for deduplication during rebuild and another $\log N$ in the cost comes from the size of the bin. Is there a way to remove this $\log N$ factor?

One way is to use an oblivious cuckoo hashing instead of balls-into-bins hashing and use oblivious compaction instead of oblivious sort. Check out OptORAMA for how to get this.

Now, let's understand Oblivious Data Structures. Suppose we want to construct a static oblivious AVL tree with $N$ nodes. For one search operation, $\log N$ nodes are accessed, and each node access incurs $\log^2 N$ Path ORAM overhead, totally costing $O(\log^3 N)$ per search operation.

Remember what an ORAM block contains? It contains logical address and data. Now, suppose, in addition, it also contains the position map labels of the 2 children nodes in the AVL tree. Let the client store the position map label only of the root node. When the client has fetched some node in the logical AVL tree, it
immediately knows the position identifiers of its two children,
and hence there is no more need to do a recursive position map
lookup to find out the next child node it wants to read.

So now, we went down to $O(\log^2 N)$ overhead per search operation from $O(\log^3 N)$ physical blocks, where 1 AVL node which contains 1 value corresponds to 1 ORAM block. Note that we need to incur exactly about $\log N$ ORAM accesses to ensure the obliviousness of the search operation.

How do we perform insertions and deletions? How can the single rotations and double rotations be made oblivious? In Xiao Wang's ODS paper they show how. Each rotation is nothing but modification of pointers on constant number of nodes in an AVL tree. Think of these pointers as the position map labels. Modifying pointers is actually modifying children position map levels for a constant number of ORAM blocks! Ooo la! You've got your oblivious AVL tree.

This idea can similarly be extended to oblivious stacks, queues, priority queues.

Performance metrics:
a) Computational work/Bandwidth/No. of memory accesses: If 1 ORAM block holds 1 word - Word RAM model
b) Page swap cost, computation cost - External memory model
c) 