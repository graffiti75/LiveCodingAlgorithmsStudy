# Live Coding Preparation – List Management Focus  
(4.5 days until interview – Semi Senior Android role)

The live coding will test **algorithm reasoning**, mainly **list management** (linked lists + arrays), in **Kotlin**.  
Focus: explain thought process, handle edge cases, write clean code, discuss time/space complexity.

## 4.5-Day Plan

### Day 1–2: Master Core Problems  
Implement each in Kotlin (first on paper, then code). Time yourself: 20–40 min/problem.  
Explain out loud while solving.

#### Linked List Problems
1. **Reverse a Linked List** (iterative + recursive)  
   https://leetcode.com/problems/reverse-linked-list

2. **Detect Cycle in Linked List** (Floyd’s tortoise & hare)  
   https://leetcode.com/problems/linked-list-cycle

3. **Find Middle of Linked List** (fast/slow pointers)  
   https://leetcode.com/problems/middle-of-the-linked-list

4. **Merge Two Sorted Lists**  
   https://leetcode.com/problems/merge-two-sorted-lists

5. **Remove Nth Node From End of List** (one-pass two pointers)  
   https://leetcode.com/problems/remove-nth-node-from-end-of-list

6. **Remove Duplicates from Sorted List**  
   https://leetcode.com/problems/remove-duplicates-from-sorted-list

7. **Intersection of Two Linked Lists**  
   https://leetcode.com/problems/intersection-of-two-linked-lists

8. **Palindrome Linked List** (reverse half + compare)  
   https://leetcode.com/problems/palindrome-linked-list

9. **Add Two Numbers** (linked lists as numbers)  
   https://leetcode.com/problems/add-two-numbers

#### Array / List Problems
1. **Two Sum** (hash map)  
   https://leetcode.com/problems/two-sum

2. **Remove Duplicates from Sorted Array** (in-place)  
   https://leetcode.com/problems/remove-duplicates-from-sorted-array

3. **Move Zeroes** (to end, in-place)  
   https://leetcode.com/problems/move-zeroes

4. **Rotate Array** (by k positions)  
   https://leetcode.com/problems/rotate-array

5. **Merge Sorted Array** (in-place)  
   https://leetcode.com/problems/merge-sorted-array

6. **Best Time to Buy and Sell Stock** (one pass)  
   https://leetcode.com/problems/best-time-to-buy-and-sell-stock

7. **Maximum Subarray** (Kadane’s algorithm)  
   https://leetcode.com/problems/maximum-subarray

### Day 3: Interview Simulation
- Pick 8–10 problems from the list above.
- Solve blind style:
  1. Read problem (2 min)
  2. Ask clarifying questions (aloud)
  3. Think 3–5 min → explain approach
  4. Code in Kotlin
  5. Test mentally (walk through examples + edges)
  6. State time & space complexity
- Record yourself explaining — review for clarity & filler words.

### Day 4: Mixed Practice + Edges
- Do 6–8 medium problems (mix linked list + array).
- Re-solve your weakest ones.
- Focus on edge cases:
  - Empty list / array
  - Single element
  - All duplicates / all same
  - Cycle at head / tail / middle
  - Very long input
  - Negative numbers (for array problems)

### Day 5 (half day): Final Polish
- Quick 4–5 problems (fast solves).
- Review Kotlin patterns:
  - `data class ListNode(var `val`: Int, var next: ListNode? = null)`
  - Null safety: `?.`, `?:`, `let`, `also`
  - While loops with pointers
- Relax in the afternoon/evening — no new topics.

## Live Coding Interview Tips
1. **Clarify first** (2–3 min):
   - Singly / doubly linked?
   - Modify input or return new?
   - Constraints (size, values)?
   - Return value (new head, boolean, index, count)?

2. **Think out loud constantly** — this is the main evaluation point.

3. **Write clean Kotlin code** — use proper naming, null handling.

4. **Test verbally** — walk through small example + edges.

5. **End with complexity** — time O(…), space O(…).

6. **If stuck** — mention brute force first, then optimize:  
   "Brute force is O(n²), but we can do O(n) with two pointers / hash map."

Practice on LeetCode → filter by "Linked List" + "Array" tags, sort by frequency or do Blind 75 subset.

Good luck — you've got this!
