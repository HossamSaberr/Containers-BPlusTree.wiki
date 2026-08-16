*GSoC 2026, Data Structures and Benchmarking for Pharo, B+ Tree*

Have you ever wondered why a database can grab thousands of continuous records efficiently, while the current `CTBTree` baseline struggles with the same workload?

That's basically the question I've been chasing for a few weeks. For my GSoC project I'm building out a set of new data structures for Pharo, and the first one I finished is a B+ tree. This post is about why the current baseline struggles with this workload, how a B+ tree approaches it differently, and what the benchmark numbers looked like once I built it and ran the tests.

## Why the Baseline Struggles With Range Queries

Picture a scavenger hunt. Every stop has a clue and part of the prize sitting right there, so you stop, grab your piece, read the next clue, and move on. That's basically how a normal search tree works. Every node you visit has a bit of the actual data AND directions to where you go next.

That's fine if you're only after one thing. But say the challenge changes to "grab me 1,000 prizes that are all next to each other in order." In the baseline implementation I'm comparing against here, the only way to do that is to run the whole hunt from the start, over and over, one prize at a time. Every one of those trips means going back to square one and working your way back down. (A smarter tree could keep track of where it left off and avoid this, mine currently doesn't, which is part of what this post is about.)

## Enter the B+ Tree

A B+ tree splits the job up differently. Think of a book's index instead of a scavenger hunt. The index pages up front don't hold any actual content, they just tell you which page to flip to. Once you land on the right page, though, all the pages after it are sitting there in order. You don't flip back to the index to find page 44, you just turn the page from 43.

That's the whole idea. The top layers of a B+ tree are pure directions, no data at all, just enough info to route you to the right spot. All the actual data lives at the bottom, and every one of those bottom-level chunks is linked to the next one in order, like pages in a book. Once you land on the first record you need, you just walk forward through the chain instead of climbing back up and searching again.

## Why This Actually Matters for Pharo

Here's the part that made me actually care about this, beyond just Big O notation on paper.

Pharo runs on a VM, and every node in a tree is a real object sitting on the heap, connected to other objects through pointers. In this baseline's "restart the hunt" style traversal, the range query repeatedly performs the same root-to-node search instead of continuing from the previous position. The benchmark also shows substantially more allocation for this path. That allocation can become relevant to garbage collection, although I haven't isolated the GC contribution from the rest of the execution time yet.

So two structures can have similar asymptotic descriptions on paper and still behave differently in a managed VM once allocation and object traversal are part of the workload.

This is why the B+ tree's horizontal walk is useful here. Instead of repeating the root-to-leaf search, it finds the starting position once and then follows the linked leaves. In this benchmark that comes with substantially less allocation. I don't have GC pause times to separate how much of the speedup comes from garbage collection versus the reduced traversal work itself, so I won't attribute the timing difference to GC alone.

## How I Actually Tested This

For benchmarking, I used ReBench to run everything, hooked up to Pharo's own time and memory profiling tools so I could record execution time and allocation numbers instead of relying on the shell's wall clock time, which includes Pharo startup and is not a direct measurement of the benchmark body.

Every test ran 30 times to reduce run-to-run noise, including variation from GC activity. The dataset contained 1,000,000 integer records and the benchmarks ran on Pharo 14+. I set up three scenarios: a range query, a full scan, and a prefix scan.

## The Numbers

**Range query.** Grab 1,000 sequential records out of the million. The existing `CTBTree` baseline took 2.383 ms and allocated 3.99 MB doing it. `CTBPlusTree`, set to Order 100, did the same job in 0.069 ms and allocated 0.01 MB.

| Structure | Mean Time | Allocated |
| :--- | :--- | :--- |
| CTBTree (baseline) | 2.383 ± 0.046 ms | 3.99 MB |
| CTBPlusTree (Order 100) | 0.069 ± 0.003 ms | 0.01 MB |

That's not magic, it's the traversal strategy. It finds the first matching leaf once and then walks the chain instead of restarting the search for every record. The benchmark shows a much lower allocation rate for that workload; I haven't separately measured how much of the timing difference comes from GC.

<img width="800" height="500" alt="execution_time_chart" src="https://github.com/user-attachments/assets/96c0ef65-2051-4855-86b1-66debc675716" />


**Full scan.** Read through all 1,000,000 records front to back. For this one I deliberately set the B+ tree's Order to 4, the deepest and narrowest shape among the five configurations I tested, to see whether the linked-leaf scan still held an advantage under an unfavorable configuration.

| Structure | Mean Time | Allocated |
| :--- | :--- | :--- |
| CTBTree (baseline) | 270.338 ± 3.057 ms | 420.38 MB |
| CTBPlusTree (Order 4) | 40.249 ± 0.399 ms | 133.51 MB |

Even in the slowest configuration among the five tested orders, it is about 6.7x faster and allocates roughly a third as many bytes.

<img width="800" height="500" alt="memory_allocation_chart" src="https://github.com/user-attachments/assets/6e0c8ed2-66d7-4f57-84e7-ddea3a2395cd" />


**Prefix scan.** Something like asking for every record whose key starts with "A". I added a `keysStartingWith:do:` function to `CTBPlusTree` that jumps to the first matching leaf, walks forward, and stops when it reaches a key outside the prefix range.

| Structure | Mean Time | Allocated |
| :--- | :--- | :--- |
| CTBTree (baseline) | 466.875 ± 4.420 ms | 581.48 MB |
| CTBPlusTree (Order 100) | 307.151 ± 4.466 ms | 437.67 MB |

```smalltalk
tree keysStartingWith: 'A' do: [ :entry |
    Transcript show: 'Found match: ', entry; cr.
].
```

Still a win here, about 1.5x, but a smaller gap than the other two. A prefix scan still has to visit the leaves containing matching records, so the benefit depends on the selectivity of the prefix. The exact number of matches is not included in this benchmark summary, so this result should be read as specific to the dataset used here.

## Tuning the Order

Order 100 kept showing up in the tests above. Where'd that number come from?

In this implementation, Order controls how many child pointers a node can contain. Low order produces a deeper tree; high order produces a flatter tree. You might expect the flattest tree to be fastest, but the benchmark shows there is a trade-off.

I ran a separate sweep where I built a tree from empty with a million inserts, then ran 100,000 searches and 100,000 deletes, at five order settings: 4, 10, 50, 100, and 300. I used insert/search/delete for the sweep rather than re-running the range query at every order. The range query and prefix scan were not swept across all five orders, so the use of Order 100 for those workloads is informed by this sweep rather than directly measured by it.

Per operation, in microseconds:

| Order | Insert | Search | Delete |
| :--- | :--- | :--- | :--- |
| 4 | 8.56 | 4.39 | 5.33 |
| 10 | 4.12 | 2.23 | 2.78 |
| **50** | **3.35** | **1.52** | **2.01** |
| 100 | 4.57 | 1.81 | 2.39 |
| 300 | 8.56 | 3.63 | 3.87 |

<img width="800" height="500" alt="order_u_curve" src="https://github.com/user-attachments/assets/d98a4a34-1e16-4340-9531-c68764ec4061" />


Order 4 is the slowest across the board. With fewer children per node, the tree becomes deeper, so operations traverse more levels. Performance improves as order increases up to the best observed point, then worsens again. At Order 300, each node is much wider, so searching within the node and shifting entries during updates can cost more than the reduction in tree depth saves.

Order 50 came out on top here, with Order 100 close enough behind it. So for insert/search/delete on this dataset, Order 50 is the measured sweet spot. I used Order 100 for the range query and prefix scan benchmarks because it was already close to that sweet spot, not because I'd directly swept those two workloads across all five orders. I haven't done that yet, it's on the list.

## Wrapping Up

For isolated point lookups, the baseline can still be perfectly reasonable. In the workloads measured here, the B+ tree has a clear advantage when the access pattern involves ranges, scans, or prefixes. The magnitude of that advantage depends on the implementation, workload, and dataset.

`CTBPlusTree` is the first structure done for this project. Six more are planned (Fenwick Tree, Priority Queue, Treap, Persistent Array, Persistent Queue, and K-D Tree), and I'll run the same kind of benchmarks and write them up as I finish each one.

Code's up at the [Containers-BPlusTree repo](https://github.com/pharo-containers/Containers-BPlusTree) if you want to poke at it or run the benchmarks yourself.
