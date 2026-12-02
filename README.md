# LeetCode Patterns Cheat Sheet: Signal Tables, Complexity, and Classic Problems for Every Core Pattern — Plus How to Drill Them (and the Paid Option With Verified Prices)

About a dozen patterns cover the majority of coding interview questions. Hash maps, sliding window, two pointers, binary search, DFS/BFS, and dynamic programming account for most of what you will actually face in a 45-minute round, and every serious list agrees on this even when the total pattern counts differ wildly.

This guide gives you a working LeetCode patterns cheat sheet in three pieces: a signal-to-pattern reference table you can screenshot, classic problems for each pattern sorted by difficulty, and a drilling method that free lists almost never spell out. At the end you will also find the full pricing picture for AlgoMonster, the pattern-first course most closely built around this exact workflow, with prices verified against its pricing page as recently as October 2026.

> **Quick take:** The tables below are free and complete on their own. If you want the structured version, AlgoMonster's Pro Yearly runs **$99/year** (shown as roughly $8.25/month) and Pro Lifetime is **$189** one-time against a $378 list price; a free plan exists. 👉 [See AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## The signal-to-pattern quick reference

When a problem statement shows one of these signals, reach for the matching pattern immediately. Recognizing the pattern is half the work; a memorized template handles the rest.

| If you see | Pattern | Complexity |
| --- | --- | --- |
| Max/min subarray of size k | Sliding Window | O(n) |
| Pair sum in a sorted array | Two Pointers | O(n) |
| Searching in a sorted array | Binary Search | O(log n) |
| Two sum (find a complement) | Hash Map / Set | O(1) average lookup, O(n) space |
| Tree height or depth | Trees / DFS | O(n) |
| Shortest path in an unweighted graph | BFS / Queue | O(V + E) graphs, O(n) trees |
| Fibonacci, climbing stairs | Dynamic Programming | Depends on state space |
| Valid parentheses, bracket matching | Stack | O(n) |
| Kth largest or smallest element | Heap / Priority Queue | O(log n) insert/delete, O(1) peek |
| Generate all permutations, combinations, subsets | Backtracking | Exponential |
| Merge overlapping ranges | Intervals | O(n log n) |
| Repeated range sum queries | Prefix Sum | O(n) build, O(1) per query |
| Number of islands | Graphs / DFS | O(V + E) |
| Implement a Trie | Trie | O(m) per operation (m = word length) |
| Count connected components | Union-Find | O(α(n)) per operation |
| Next greater element, largest rectangle in histogram | Monotonic Stack | O(n) |
| Course Schedule, dependency ordering | Topological Sort | O(V + E) |
| Detect a cycle in a linked list | Fast & Slow Pointers | O(n), O(1) space |
| Jump game style reachability | Greedy | O(n log n) |
| Find the single non-duplicate number | Bit Manipulation (XOR) | O(n) |
| Rotate an image 90° | Matrix manipulation | O(m × n) |

## Classic problems for each pattern

Three patterns deserve more than a table row, because that is where interview questions cluster.

### Sliding Window

The community's most upvoted pattern sheet (a LeetCode Discuss post with 3,765 interactions, community-maintained, so treat it as one experienced candidate's curation) splits sliding window into three sub-patterns, which most single-page cheat sheets do not:

- **Fixed-size window.** [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) (Easy) is the entry point. [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (Hard) pushes it into deque territory.
- **Variable-size window.** [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) (Medium), [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) (Medium), Max Consecutive Ones III (Medium), Fruit Into Baskets (Medium), and [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (Hard) at the top of the ladder. The variable window is where most people's shrink-and-expand logic breaks; Longest Repeating Character Replacement (Medium) is the problem that fixes it.
- **Windows on strings.** Find All Anagrams in a String (Medium) and Subarrays With K Different Integers (Hard) add character counting on top of window movement.

A widely-starred GitHub guide (created June 2026) puts 20 problems under sliding window alone, from Best Time to Buy and Sell Stock (Easy) down to those Hard variants, ordered Easy to Hard inside each pattern so you never hit a Hard before nailing the basic version.

### Two Pointers

Works on sorted arrays or palindromes, moves two indices toward each other, and costs O(n) time with O(1) space. The sorted-input requirement is the detail people forget: [15. 3Sum](https://leetcode.com/problems/3sum/) (Medium) only becomes a two-pointer problem after sorting. Drill [167. Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (Medium), [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) (Medium), and [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (Hard) in that order.

### Binary Search

Beyond [704. Binary Search](https://leetcode.com/problems/binary-search/) (Easy) on a plain sorted array, the pattern extends to rotated arrays and, more importantly, to searching over the answer space itself: [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) (Medium) and [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) (Hard) both reward recognizing that a monotonic condition exists even when no array is sorted.

### Everything else, in one table

| Pattern | Classic problems (difficulty) |
| --- | --- |
| Intervals | 56 Merge Intervals (M), 57 Insert Interval (M), 252 Meeting Rooms (E), 253 Meeting Rooms II (M) |
| Prefix Sum + HashMap (negatives) | 560 Subarray Sum Equals K (M), 523 Continuous Subarray Sum (M), 325 Maximum Size Subarray Sum Equals k (M) |
| Kadane's Algorithm | 53 Maximum Subarray (M), 152 Maximum Product Subarray (M) |
| Backtracking | 46 Permutations (M), 77 Combinations (M), 78 Subsets (M), 39 Combination Sum (M) |
| Matrix / Grid traversal | 200 Number of Islands (M), 994 Rotting Oranges (M), 54 Spiral Matrix (M) |
| Topological Sort | 207 Course Schedule (M), 210 Course Schedule II (M), 269 Alien Dictionary (H) |
| Heap / Priority Queue | 215 Kth Largest Element (M), 347 Top K Frequent Elements (M), 23 Merge k Sorted Lists (H), 295 Find Median from Data Stream (H, two heaps) |
| Union-Find | 547 Number of Provinces (M), 684 Redundant Connection (M) |
| Monotonic Stack | 739 Daily Temperatures (M), 496 Next Greater Element I (E), 84 Largest Rectangle in Histogram (H) |
| Trie | 208 Implement Trie (M), 212 Word Search II (H) |
| Greedy | 55 Jump Game (M), 45 Jump Game II (M), 134 Gas Station (M) |
| Bit Manipulation | 136 Single Number (E), 191 Number of 1 Bits (E) |
| Fast & Slow Pointers | 141 Linked List Cycle (E), 876 Middle of Linked List (E), 142 Linked List Cycle II (M), 287 Find Duplicate Number (M) |
| In-place Linked List Reversal | 206 Reverse Linked List (E), 92 Reverse Linked List II (M), 25 Reverse Nodes in k-Group (H) |

## How to drill patterns so they actually stick

The GitHub guide with 41 patterns (820 problems total) opens with advice worth quoting in substance, because it contradicts how most people use these lists:

- **Do not grind all 820.** The author's own instruction is to drill the first 10 to 15 patterns until you do not have to think, then treat the rest as bonus coverage. That ranking puts Hash Map, Sliding Window, Two Pointers, Binary Search, and Prefix Sum at the top, and Segment Tree and Fenwick Tree at the bottom because almost nobody asks them.
- **Speed beats breadth.** A 45-minute round is not a lot of time. If you are still figuring out syntax halfway through, you never reach the part where you look good. Most loops are decided on the first problem.
- **Follow-ups exist to catch memorized solutions.** Reciting a template is not enough; you need to be able to modify it.
- **You are graded against other candidates that week, not a fixed bar.** A late correct answer loses to fast, clean code.

About the conflicting pattern counts you will see (14, 15, 21–23, 41): these are granularity differences, not contradictions. The 41-pattern lists split variants like Sliding Window Maximum and Two Heaps into their own entries; the 14–15 lists fold them into parent categories. A sensible rule: memorize the 14–15 core shapes, then learn the variants as extensions.

## What free lists cannot do for you

Free resources do the "which problems" job well, and free alternatives like NeetCode's curated lists and the Blind 75/150 problem sets are legitimate starting points. Three gaps show up consistently:

1. **No teaching layer.** A list gives you the problem, not the derivation of the template or why the shrink-and-expand logic works.
2. **No feedback.** Nothing tells you whether the pattern stuck before an interviewer finds out.
3. **Premium problems are missing.** Some curated lists quietly substitute free equivalents for Premium-locked problems (one repo swaps Implement strStr() for Find the Index of the First Occurrence in a String), which is a workable patch but leaves the ordering to you.

## AlgoMonster plans and pricing (verified)

AlgoMonster (algo.monster) sells exactly the layer described above: a pattern navigator that maps any problem to its pattern, a template library of roughly 48 reusable code templates, Speedrun drills designed to prove a pattern stuck in minutes, a curated problem set of about 300 (its framing: patterns, not 3,000 random ones), plus an AI assistant, a Discord community, and newer modules on AI-assisted coding interviews, Low-Level Design, LLM Fundamentals, and Agentic Workflows. Content is presented as designed by ex-Google engineers, a claim that cannot be checked from outside the company.

Here is the full plan table as shown on its pricing page as of October 2026:

| Plan | Price | Billing | What you get | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | Free | Free lessons, limited AI assistant usage, community support | [Start with the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | $99/year (shown as ~$8.25/month) | Annual | All patterns, lessons, and problems; unlimited AI assistant; unlimited Speedrun; monthly-refreshed company question sets | [View the Pro yearly plan](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | $189 one-time (listed against $378) | One-time | Everything in Pro yearly, plus lifetime updates | [View the Pro lifetime plan](https://algo.monster/subscribe?fpr=li69) |

Details that affect the buying decision:

- **There is no monthly plan.** Full access means paying for at least a year up front.
- **The 50% discount has no stated end date,** and prices move. AlgoMonster's own platform-comparison blog has listed the annual plan at $119 while the pricing page showed $99, and third-party reviews from earlier in 2026 quoted figures as high as $149/year and $459 for lifetime. Treat any number, including these, as that day's price.
- **There is no published refund policy.** That is the single best argument for the free plan first.
- **Not everything is bundled.** Partner courses such as Quant SWE Interview Prep are sold separately, and live bootcamps come at a member discount rather than free.
- The company markets an 83% job-offer rate among program completers. That figure is self-reported and survivorship-biased, since people who finish and get hired are far more likely to report back than people who do not.

## Frequently asked questions

**How many LeetCode patterns do I actually need?**
Fourteen to fifteen core patterns cover the overwhelming majority of interview questions, per multiple independent lists. The larger counts (21–23 or 41) add variants and niche topics. If you can recognize and implement the core fifteen cold, you are prepared for the typical loop.

**Is AlgoMonster worth it?**
Conditionally. If you still need to *learn* the core patterns and you respond well to text-plus-template teaching, it is built for precisely that, and the free plan lets you test whether the style works for you before paying. If you already know the patterns and mainly want recent company-specific questions, its monthly-refreshed company question sets are the main reason to pay; otherwise free problem lists do that job. 👉 [Check AlgoMonster's current plans](https://algo.monster/subscribe?fpr=li69)

**Can I get a refund?**
No published refund policy exists as of the October 2026 check. Work around it: finish enough of the free plan to confirm the teaching style suits you, and if you are unsure about long-term use, prefer the yearly plan over lifetime or set a renewal reminder.

**How does this compare to free cheat sheets and NeetCode?**
Free lists are the right first stop, and the tables above are one. The difference is structural: a list tells you what to solve; a course teaches the template, gives you a flowchart to route new problems, and drills recall under time pressure. LeetCode Premium is a different product entirely, focused on the problem bank and company-tagged questions rather than pattern instruction.

## Which route should you take

- **You want the cheat sheet and nothing else:** use the tables in this guide, plus the free-tier problem lists linked throughout. Cost: $0.
- **You need to learn or re-learn the patterns with structure:** start on AlgoMonster's free plan, then Pro Yearly at $99.
- **You expect to interview again in year two or later:** Pro Lifetime at $189 is cheaper than two years of yearly ($198), assuming the price holds.

Before paying, confirm three things on the live page: the current price (it has moved between $99 and $119 for the same plan), that the features you care about are in the plan you pick, and that no partner course you need is billed separately. 👉 [Open AlgoMonster's pricing page to confirm today's numbers](https://algo.monster/subscribe?fpr=li69)
