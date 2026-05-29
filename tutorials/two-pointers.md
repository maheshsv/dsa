# Two Pointers — In-Depth Tutorial

The **two pointers** technique uses two indices that traverse an array (or string, or linked list) under some rule. Instead of nested loops scanning every pair (O(n²)), you walk both pointers in a single pass, usually giving **O(n) time** and **O(1) extra space**.

There isn't one "two pointers" — there are **five distinct sub-patterns**, each solving a different shape of problem. Knowing which one a problem maps to is most of the work.

---

## Pattern 1 — Opposite Ends (Converging)

Pointers start at the two ends of the array and move toward each other.

```
left →                                 ← right
[ a, b, c, d, e, f, g ]
  ^                 ^
```

**Move rule:** at each step, decide which pointer to advance based on a comparison/condition. They stop when `left >= right`.

**Use it when:**
- Array is **sorted** (or can be sorted), and you're looking for a pair/triplet matching some sum/diff.
- You need to test something **symmetric** (palindromes, reversing).
- You're squeezing toward an answer (container-with-most-water style optimization).

**Classic problems**
- LC 1 *(Two Sum II — sorted)* — move `left` if sum too small, `right` if too big.
- LC 11 *(Container With Most Water)* — move the shorter side.
- LC 15 *(3Sum)* — fix one index, two-pointer the rest.
- LC 125 *(Valid Palindrome)* — compare and converge.
- LC 344 *(Reverse String)* — swap and converge.

**Skeleton**
```python
left, right = 0, len(nums) - 1
while left < right:
    if condition(nums[left], nums[right]):
        left += 1
    else:
        right -= 1
```

---

## Pattern 2 — Same Direction, Fast & Slow (Read/Write Pointers)

Both pointers start at the left. One scans (**fast / read**), the other tracks where the next valid element belongs (**slow / write**).

```
slow (write)
   ↓
[ ?, ?, ?, ?, ?, ?, ? ]
         ↑
       fast (read)
```

**Move rule:** `fast` advances every iteration. `slow` advances only when `fast`'s element passes the keep-condition.

**Use it when:**
- **In-place modification** of an array: remove, dedupe, compact, partition.
- You want to filter without allocating a new array.

**Classic problems**
- LC 26 *(Remove Duplicates from Sorted Array)*
- **LC 27 *(Remove Element)***
- LC 80 *(Remove Duplicates II — allow twice)*
- LC 283 *(Move Zeroes)*
- LC 75 *(Sort Colors — Dutch national flag, 3-pointer variant)*

**Skeleton**
```python
slow = 0
for fast in range(len(nums)):
    if keep(nums[fast]):
        nums[slow] = nums[fast]
        slow += 1
return slow
```

---

## Pattern 3 — Sliding Window (Same Direction, Both Move Forward)

Two pointers `left` and `right` both move forward, never backward. They bracket a contiguous window. `right` expands the window; `left` contracts it when the window violates a constraint.

```
[ a, b, c, d, e, f, g ]
     [        ]
     left   right
```

**Move rule:** advance `right` to grow; when the window is invalid (sum too big, too many distinct chars, etc.), advance `left` until valid again. Record the answer each step.

**Use it when:**
- "Longest / shortest / count of substrings or subarrays with property X."
- "Max sum of subarray of size k."
- "Smallest window containing all of Y."

**Classic problems**
- LC 3 *(Longest Substring Without Repeating)*
- LC 76 *(Minimum Window Substring)*
- LC 209 *(Minimum Size Subarray Sum)*
- LC 424 *(Longest Repeating Character Replacement)*
- LC 567 *(Permutation in String)*

**Skeleton**
```python
left = 0
for right in range(len(nums)):
    add(nums[right])
    while invalid():
        remove(nums[left])
        left += 1
    best = max(best, right - left + 1)
```

> Sliding window is technically a *specialization* of "same direction" — but the bookkeeping is so different in practice that it's worth treating as its own pattern.

---

## Pattern 4 — Fast & Slow on Linked List (Tortoise & Hare)

Both pointers move forward; one moves 2 steps for every 1 step of the other. Used on **linked lists**, not arrays.

**Use it when:**
- Detect a cycle.
- Find the middle node in one pass.
- Find the kth node from the end (one pointer leads by k).

**Classic problems**
- LC 141 *(Linked List Cycle)*
- LC 142 *(Cycle II — find entry node)*
- LC 876 *(Middle of Linked List)*
- LC 19 *(Remove Nth From End)*
- LC 287 *(Find Duplicate Number — Floyd on indices)*

**Skeleton**
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow is fast:
        return True   # cycle
```

---

## Pattern 5 — Two Arrays / Merge-Style

A pointer in each of two sequences, both moving forward, comparing the heads.

**Use it when:**
- Merging two sorted arrays/lists.
- Intersection / union of sorted arrays.
- Comparing or zipping two sequences.

**Classic problems**
- LC 88 *(Merge Sorted Array — merge into nums1 from the back)*
- LC 21 *(Merge Two Sorted Lists)*
- LC 350 *(Intersection of Two Arrays II)*
- LC 977 *(Squares of a Sorted Array — opposite-ends variant)*

**Skeleton**
```python
i = j = 0
while i < len(a) and j < len(b):
    if a[i] <= b[j]:
        out.append(a[i]); i += 1
    else:
        out.append(b[j]); j += 1
```

---

## How to Pick the Right Pattern

Ask three questions:

1. **What's the input shape?** Single array / two arrays / linked list / string.
2. **Do the pointers move toward each other, or in the same direction?**
3. **Is the work "test a pair," "rewrite in place," "bracket a window," or "race ahead"?**

| Signal in the problem | Pattern |
|---|---|
| "Sorted array, find pair / triplet summing to…" | Opposite Ends |
| "Reverse / palindrome" | Opposite Ends |
| "Remove / dedupe / compact / partition in place" | Fast & Slow (read/write) |
| "Longest / shortest / count of subarray/substring with…" | Sliding Window |
| "Cycle / middle / nth from end of linked list" | Tortoise & Hare |
| "Merge / intersect two sorted sequences" | Two Arrays |

---

## Which Pattern Fits LC 27 — Remove Element

**Pattern 2 — Same Direction, Fast & Slow (read/write pointers).**

Reference solution (`27.remove-element.py`):

```python
class Solution:
    def removeElement(self, nums: List[int], val: int) -> int:
        if not nums:
            return 0
        k = 0
        for i in range(len(nums)):
            if nums[i] != val:
                nums[k] = nums[i]
                k += 1
        return k
```

- `i` (the loop variable) is the **fast / read** pointer — visits every element.
- `k` is the **slow / write** pointer — only advances when the current element passes the keep-condition (`nums[i] != val`).
- The condition partitions the array in place: everything in `nums[0:k]` is "kept," and the tail beyond `k` is scratch space the problem lets you ignore.
- Returns `k`, the new logical length.

Runs in **O(n)** time, **O(1)** extra space, single pass — the canonical complexity for this pattern.

### Minor notes

- The `if not nums: return 0` guard is redundant — the `for` loop handles empty input correctly and returns `k = 0`.
- When `nums[i] != val` and `i == k` (nothing removed yet), the assignment is a self-write. Harmless, but if you cared about minimizing writes (sometimes asked as a follow-up), guard with `if i != k`.

### Alternative: opposite-ends variant for the same problem

There's a Pattern 1 solution to LC 27 too — useful when `val` is rare and you want to minimize writes:

```python
left, right = 0, len(nums) - 1
while left <= right:
    if nums[left] == val:
        nums[left] = nums[right]   # overwrite from the back
        right -= 1                 # order is not preserved
    else:
        left += 1
return left
```

Tradeoff: fewer writes, but **does not preserve relative order** of kept elements. The fast/slow version preserves order, which is usually the right default.
