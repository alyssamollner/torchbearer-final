# Development Log – The Torchbearer

**Student Name:** Alyssa Mollner
**Student ID:** 828164344 

---

## Entry 1 – [May 9, 2026]: Initial Plan

I will start by reading the starter code and filling in one function at a time. I plan to do Dijkstra first because the rest of the project needs the shortest distances to work. After that, I will build the distance table, then work on the route search. I think the hardest part will be recursion and pruning because the program has to remember where it is and what relics are left and the best answer so far.

---

## Entry 2 – [May 11, 2026]: [Backtracking fix]

When I was working on _explore(), I realized the search has to undo each choice after trying it. At first, I was thinking only about removing a relic and moving forward, but then the next branch would not have the correct relics left. I fixed this by removing the relic before the recursive call, then adding it back after the call finishes. This lets the program try each relic order without messing up the next one.

---

## Entry 3 – [May 12, 2026]: [Testing ]

After finishing the main code, I ran the provided tests in the terminal. I checked that Dijkstra worked with the distance table and that the route search returned the right total cost. I also made sure the explanation functions did not still return TODO. Once the tests passed, I knew the main parts were working together.

---

## Entry 4 – [May 12,2026]: Post-Implementation Reflection

If I had more time, I would add more of my own test cases. I would test cases with no relics, repeated relics, and paths where one relic cannot be reached. I would also try to understand recursion better because that was the hardest part for me. 

---

## Final Entry – [May 12,2026]: Time Estimate

| Part | Estimated Hours |
|---|---|
| Part 1: Problem Analysis | about 1 hour |
| Part 2: Precomputation Design | about 2 hours|
| Part 3: Algorithm Correctness | about 1 hour |
| Part 4: Search Design | less than 1 hour |
| Part 5: State and Search Space | about 1 hour |
| Part 6: Pruning | one hour |
| Part 7: Implementation | about 1-2 hours |
| README and DEVLOG writing | about 1 hour |
| **Total** | 8-9 hours |
