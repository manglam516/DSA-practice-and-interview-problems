# Mistake Notebook

Log by category and generalizable lesson, never by problem alone.
See `DSA-Pattern/05-execution.md` §5 for the full rationale.

## The eight categories
1. Concept — didn't know/misunderstood the underlying idea
2. Pattern recognition — knew the pattern but didn't see it here
3. Implementation — right idea, buggy code
4. Complexity — wrong estimate, or didn't check constraints first
5. Edge case — empty input, single element, all-equal, negatives, overflow, duplicates
6. Misread problem — solved a different problem than asked
7. Overcomplicated — solution far more complex than needed
8. Failed optimization — had brute force, couldn't find the improvement

Re-read monthly. Every 4 weeks, count entries per category and drill the largest one.

---

## DATE
PROBLEM
CATEGORY
WHAT
WHY
RULE
RECHECK

---

---
### LC 719 – Find K-th Smallest Pair Distance

**Pattern: Binary Search on Answers + Sorting + Sliding Window Counting.** Whenever a problem asks for the kth smallest value and explicitly generating all possible candidates is expensive, think of binary search on the range of possible answers. Instead of generating all pair distances, ask: **How many pairs have a distance <= mid?** As mid increases, the number of valid pairs increases monotonically (or remains unchanged), making this a **First True / Minimum Valid Answer** problem with the condition `count >= k`. Sort the array to enable efficient counting using a sliding window. For every right pointer, keep shrinking the window until `nums[right] - nums[left] <= mid`. Since the array is sorted, every element between left and right can form a valid pair with right, so add `right - left` to the count (not `right - left + 1`, since an element cannot pair with itself). Always count after restoring window validity.

**Connection with LC 378:** Both problems follow the same pattern of finding the kth smallest value by counting candidates <= mid. LC 378 uses staircase traversal, whereas LC 719 uses sliding window counting. The outer binary search remains identical; only the counting mechanism changes.

**Generalized Pattern Recognition:** Whenever you encounter a kth smallest problem, ask whether you can establish an answer range, efficiently count candidates <= mid, and establish monotonicity. If yes, consider binary search on answers. Do not focus on generating the candidates; focus on counting them efficiently.

**Time:** O(n log n + n log(D+1)), where D = max(nums) - min(nums).
### LC 378 – Kth Smallest Element in a Sorted Matrix

**Pattern: Binary Search on Answers + Staircase Traversal.** Whenever asked to find the kth smallest element in a sorted matrix, think of searching over the **range of values rather than indices**. Set `low = matrix[0][0]` and `high = matrix[n-1][n-1]`. For every `mid`, count the elements <= mid. If `count < k`, search for a larger value; otherwise, store `mid` and search for a smaller valid answer (**First True / Minimum Valid Answer**). To count efficiently, use staircase traversal (LC 240) starting from the top-right corner. If the current element <= mid, all elements to its left are also valid, so add `col + 1` to the count and move down; otherwise, move left. **Key intuition:** The count of elements <= mid increases monotonically as mid increases, making binary search possible. Even if mid is not present in the matrix, the smallest value satisfying `count >= k` will be the kth smallest element. **Time:** O(n log(max-min+1)), **Space:** O(1).

### LC 981 – Time Based Key-Value Store

**Pattern: Design + HashMap + Binary Search (Last True).** In design-type questions, first understand the requirements of each operation, identify what information needs to be stored, and then choose a data structure that makes those operations efficient. Here, each key needs to maintain a history of values, so use `unordered_map<string, vector<pair<int, string>>>`, where each pair stores `{timestamp, value}`. The important observation is that timestamps are given in strictly increasing order, meaning `push_back()` automatically maintains sorted order without additional sorting. For `get()`, the requirement of finding the largest timestamp <= target immediately hints at **Binary Search (Floor of Target / Last True)**. Whenever a valid timestamp is found, store its value and continue searching towards the right. If no valid timestamp exists, return an empty string. **Key takeaway for design problems:** Do not jump directly into implementation. Break down the required operations, identify constraints and useful guarantees, choose appropriate data structures, and combine familiar algorithmic patterns to optimize each operation. Whenever a problem involves historical data, versioning, or retrieving the latest record before a given time, think of sorted records combined with binary search. **Time:** set() O(1) amortized, get() O(log n). **Space:** O(N), where N is the total number of stored records.
## Binary Search on Answers — Contiguous Partitioning (LC 1011 & LC 410)

### Pattern Recognition
- Divide an array into contiguous groups while preserving the original order.
- Minimize the maximum sum or capacity of any group.
- A constraint is given on the maximum or exact number of groups.
- Think of **Binary Search on Answers + Greedy Feasibility Check**.

Both problems follow the **Minimum Valid Answer (First True)** pattern.

### Identifying the Search Space
- Lower bound = Maximum element of the array.
  Every individual element must fit into a group.
- Upper bound = Sum of all elements.
  All elements can fit into a single group.

### Greedy Feasibility Check
For a candidate answer, keep adding elements to the current group
until adding another element would exceed the allowed limit.

When the limit is exceeded, start a new group.

This greedy approach gives the minimum number of groups required
for that candidate answer.

### Monotonic Property
As the allowed capacity or maximum sum increases, the number of
groups required either decreases or remains unchanged.

If a candidate answer is feasible, every greater answer is also feasible.

False False False True True True
                  ↑
            Minimum valid answer

Whenever a valid answer is found, store it and continue searching
for a smaller valid answer.

### LC 1011 — Capacity to Ship Packages Within D Days
- Candidate answer: Ship capacity.
- Groups: Packages shipped on each day.
- Feasibility condition: Required days <= Given days.
- Objective: Minimize the ship capacity.

### LC 410 — Split Array Largest Sum
- Candidate answer: Maximum allowed subarray sum.
- Groups: Contiguous subarrays.
- Feasibility condition: Required subarrays <= k.
- Objective: Minimize the largest subarray sum.

### Why <= k Instead of == k?
Even when the question demands exactly k subarrays, the feasibility
check should use <= k.

The greedy check calculates the minimum number of subarrays required.
If fewer than k subarrays are required, we can split them further
without increasing the maximum subarray sum because all elements
are non-negative and k <= n.

Using == k breaks the monotonic property required for binary search.

### Common Mistakes
- Using += inside the feasibility condition, causing double addition.
- Using strict inequality or equality instead of <=.
- Counting the last group based on sum != 0, since a group containing
  only zeros is also valid. Prefer initializing the group count to 1.

### Key Takeaway
**Whenever a problem asks to minimize the maximum workload, capacity,
or sum across contiguous groups, think of binary search on the
maximum allowed limit and greedily calculate the groups required.**

Time: O(n × log(S - M + 1))
Space: O(1)

S = Sum of all elements
M = Maximum element
## Search in Rotated Sorted Array with Duplicates (LC 81)

### Pattern Recognition
- Rotated sorted array with duplicate elements.
- Similar to LC 33, identify the sorted half and check whether
  the target lies within its range.
- However, duplicates can make identifying the sorted half ambiguous.

### How Duplicates Create Ambiguity
Consider:
- [1, 0, 1, 1, 1] → right half is sorted.
- [1, 1, 1, 0, 1] → left half is sorted.

In both cases, nums[low] == nums[mid] == nums[high].

Despite having identical boundary and middle values, the rotation
point lies in different halves. Therefore, we cannot reliably
determine which half to eliminate.

### Intuition
- First, check whether nums[mid] == target.
- If nums[low] == nums[mid] == nums[high], shrink both boundaries
  using low++ and high--.
- This is safe because these boundary values are already confirmed
  not to be the target.
- Once the ambiguity is resolved, apply the standard rotated
  sorted array binary search logic (LC 33).

### Key Takeaway
**When duplicates prevent reliable elimination of half the search
space, discard only the elements that are guaranteed not to be
the target.**

Never eliminate a search region based on an ambiguous condition.

Time: O(log n) typically, O(n) worst case due to duplicates.
Space: O(1).

## Staircase Search (LC 240)

### Pattern Recognition
- Matrix is independently sorted row-wise and column-wise.
- The flattened matrix is not necessarily sorted.
- Think of eliminating an entire row or column rather than forcing binary search.

### Intuition
Start from the **top-right corner**, where elements to the left are
smaller or equal and elements below are greater or equal.

- If current > target → move left, eliminating the current column.
- If current < target → move down, eliminating the current row.
- If current == target → return true.

Starting from the bottom-left corner also works with reversed directions.

### Key Takeaway
**Choose a starting position where the two available directions have
opposite ordering properties, allowing safe elimination of the search space.**

Time: O(m + n) | Space: O(1)
### Binary Search on Answers — Pattern Recognition

Whenever a problem asks to **minimize the maximum, maximize the minimum, or find the minimum/maximum feasible value**, think of Binary Search on Answers. Instead of searching for an element in an array, search over the range of possible answers. The key requirement is a **monotonic feasibility function**.

- **First True (F F F T T T):** Find the minimum feasible answer. If feasible, store the answer and search left.
- **Last True (T T T F F F):** Find the maximum feasible answer. If feasible, store the answer and search right.

#### LC 1482 — Minimum Days to Make Bouquets (First True)
If bouquets can be made in `d` days, they can also be made on any later day. The feasibility function counts consecutive bloomed flowers, resets on encountering an unbloomed flower, and ensures flowers are not reused.

#### LC 1552 — Magnetic Force Between Two Balls (Last True)
If balls can be placed with a minimum distance `d`, they can also be placed with any smaller minimum distance. Use greedy placement at the earliest valid basket. Always calculate distance from the **last occupied basket**, not the previous basket. Since `m` balls create `m-1` gaps, a tighter upper bound is `(max-min)/(m-1)`.

#### Things to Remember
- Identify the answer space and its monotonic property.
- Determine whether the problem requires First True or Last True.
- Choose the tightest valid search boundaries.
- The main challenge is designing the feasibility function, not binary search itself.
- General complexity: O(cost of feasibility check × log(search space size)), plus preprocessing.


# Binary Search & Binary Search on Answers

## 1. Traditional Binary Search — Intuition

Binary search eliminates approximately half of the remaining search space in each iteration. In a sorted array, comparing the middle element with the target tells us which half cannot contain the answer.

```text
Array:   2   5   8   12   16   23   38   45   56
         L                 M                   R
Target = 23
16 < 23 → discard mid and everything to its left.
                         23   38   45   56
                          L    M         R
38 > 23 → discard mid and everything to its right.
                         23
                        L/M/R → Found
```

### Standard template

```cpp
int binarySearch(vector<int>& nums, int target) {
    int low = 0, high = (int)nums.size() - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```

- `low <= high`: even a single remaining candidate must be checked.
- `low + (high - low) / 2`: avoids overflow from adding the bounds for ordinary nonnegative index ranges.
- `mid + 1` and `mid - 1`: exclude the already evaluated candidate.
- Time: **O(log N)**; auxiliary space: **O(1)**.

## 2. Lower Bound and Upper Bound — Boundary Search

- **Lower bound:** first index with value >= target.
- **Upper bound:** first index with value > target.

```text
Target = 4
Index:     0   1   2   3   4   5   6
Array:     1   2   4   4   4   6   8
                   ^           ^
              Lower bound   Upper bound
                   2           5
```

Notice the important difference: even when we find a valid answer, **we store it and continue searching for a better answer.**

Useful applications include finding the first and last occurrence, counting duplicates, finding insertion positions and finding floor and ceil values.

```cpp
int lowerBound(vector<int>& nums, int target) {
    int low = 0, high = (int)nums.size() - 1;
    int ans = nums.size();
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] >= target) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

For upper bound, change `>=` to `>`.

```cpp
int lb = lower_bound(v.begin(), v.end(), target) - v.begin();
int ub = upper_bound(v.begin(), v.end(), target) - v.begin();
```

- Count of target = `ub - lb`.
- First occurrence = `lb`, last occurrence = `ub - 1`, only if `lb < ub`.
- Insertion position before equal elements = `lb`.
- Floor (largest value <= target) = `v[ub - 1]` if `ub > 0`.
- Ceil (smallest value >= target) = `v[lb]` if `lb < v.size()`.
- Both bounds return `n` if no qualifying element exists.

## 3. Monotonicity — The Real Foundation

**Binary search does not necessarily require a sorted array. It requires a search space where a condition behaves monotonically. Monotonic means that once a condition changes from false to true (or true to false), it does not change back.**

```text
First true:   F  F  F  F  T  T  T  T
                         ^
Last true:    T  T  T  T  F  F  F  F
                      ^
Invalid:      F  T  F  T  F  T  F  T
```

A monotonic predicate may also be entirely true or entirely false. Handle those boundary cases.

The array itself need not be sorted if the candidate answers have a monotonic feasibility condition. In modified binary search (e.g. rotated arrays), a reliable directional elimination property can also justify discarding half without a globally monotonic array.

**Recognition:** Ask whether evaluating the middle candidate gives enough information to safely discard an entire half of the search space.

## 4. Binary Search on Answers — Intuition

In binary search on answers, **we search among all possible values of the answer itself.**

Instead of directly calculating the optimal answer, convert the optimization problem into a decision problem: **Is this candidate answer feasible?** If feasibility is monotonic, binary search can find the optimal boundary.

### Pattern recognition checklist

1. What quantity am I optimizing? (Speed, time, capacity, distance, allocation.)
2. What are the smallest and largest possible candidate answers? Establish `low` and `high`.
3. Can I write a `check(mid)` function to determine whether a candidate is feasible?
4. If a candidate is feasible, are all larger candidates feasible, or all smaller candidates feasible? Prove this.
5. Do I need the minimum valid answer (first true) or maximum valid answer (last true)?

### Common signals

- Minimum speed / minimum time / minimum capacity.
- Maximum possible allocation / maximum minimum distance.
- Minimize the maximum workload / maximize the minimum value.
- Brute force tries every possible answer, but checking one candidate is relatively easy.

These phrases are hints, not proof. Always verify monotonicity before applying binary search.

## 5. Two Universal Templates

Almost every standard binary search on answers problem can be reduced to one of these two templates.

### Minimum valid answer

**First true**

```text
Candidates:  1  2  3  4  5  6  7
Feasible:    F  F  F  T  T  T  T
                      ^
               Minimum valid answer
```

When mid is valid, store it and search left for a smaller valid answer. When mid is invalid, discard the left half.

```cpp
long long ans = -1;
while (low <= high) {
    long long mid = low + (high - low) / 2;
    if (check(mid)) {
        ans = mid;
        high = mid - 1;
    } else {
        low = mid + 1;
    }
}
return ans;
```

### Maximum valid answer

**Last true**

```text
Candidates:  1  2  3  4  5  6  7
Feasible:    T  T  T  T  F  F  F
                      ^
               Maximum valid answer
```

When mid is valid, store it and search right for a larger valid answer. When mid is invalid, discard the right half.

```cpp
long long ans = -1;
while (low <= high) {
    long long mid = low + (high - low) / 2;
    if (check(mid)) {
        ans = mid;
        low = mid + 1;
    } else {
        high = mid - 1;
    }
}
return ans;
```

These templates assume integer candidates, appropriate monotonicity, and that `-1` is a suitable no-answer sentinel. Use sufficiently wide integer types for bounds and arithmetic.

| Condition | Minimum valid | Maximum valid |
|---|---|---|
| Pattern | F F F T T T | T T T F F F |
| Mid valid | Store, move left | Store, move right |
| Mid invalid | Move right | Move left |

## 6. Representative Patterns

### LC 69 — Sqrt(x): Maximum valid answer

Search among integers from 0 to x. A candidate is valid if its square is <= x. If a number is valid, every smaller nonnegative number is valid. Find the last true.

```text
x = 27
Candidate:  0  1  2  3  4  5  6  7
Valid:      T  T  T  T  T  T  F  F
                           ^
Answer = 5
```

### LC 875 — Koko Eating Bananas: Minimum valid answer

Search for eating speed, not an array element. Bounds are 1 and the largest pile. Increasing speed cannot increase the required time, so feasibility follows FFFTTT. Find the first true.

```cpp
bool check(const vector<int>& piles, int speed, int h) {
    long long hours = 0;
    for (int pile : piles)
        hours += (pile + 1LL * speed - 1) / speed;
    return hours <= h;
}
```

For piles `[3, 6, 7, 11]` and `h = 8`:

```text
Speed:   1   2   3   4   5   6   ...  11
Hours:  27  15  10   8   8   6   ...   4
Valid:   F   F   F   T   T   T   ...   T
                     ^
Minimum speed = 4
```

### Other recurring patterns

| Problem | Search space | Feasibility intuition | Boundary |
|---|---|---|---|
| LC 1283 — Smallest Divisor | Divisor | Larger divisor reduces rounded sum | First true |
| LC 1011 — Ship Packages | Capacity | Larger capacity cannot require more days | First true |
| LC 1482 — Bouquets | Days | Waiting longer cannot reduce available bouquets | First true |
| LC 410 — Split Array Largest Sum | Maximum allowed subarray sum | Larger limit makes partitioning easier (nonnegative array) | First true |
| LC 1552 — Magnetic Force | Minimum distance | Smaller distance makes placement easier | Last true |
| LC 2226 — Maximum Candies | Candies per child | Smaller allocation makes serving all children easier | Last true |

## 7. Complexity and Common Mistakes

If the candidate range contains M integers and `check()` takes O(C), total time is **O(C log(M + 1))**. For an O(N) feasibility function, this becomes O(N log(M + 1)). Auxiliary space depends on the check function; binary search itself uses O(1).

- Do not return immediately when `check(mid)` is true: a better valid answer may exist.
- Do not confuse searching array indices with searching candidate answer values.
- Choose bounds that include every potentially optimal answer; tight bounds improve efficiency.
- Verify monotonicity, rather than assuming every minimization problem supports binary search.
- Watch for integer overflow in sums, products and ceiling division.
- Handle impossible cases and single-candidate search spaces.
- For positive integers, ceiling division is `(a + 1LL * b - 1) / b`.

## 8. Quick Revision — Mental Model

Traditional binary search eliminates elements using comparisons. Binary search on answers eliminates candidate answers using a feasibility condition. Lower and upper bounds are boundary searches, not merely equality searches. Whenever a problem asks for an optimal value, think: can I guess an answer, efficiently verify it, and use that result to rule out an entire half? If yes, identify the bounds, prove monotonicity, and find the first or last true. The difficult part is usually designing the feasibility function, not writing the binary search loop.


## 7 December, 2026
### LeetCode 76 — Minimum Window Substring

**Pattern:** Variable Sliding Window + Frequency Map

**Intuition:** Find the smallest substring that contains all the characters of `t`, including duplicates. Expand the window until it becomes valid, then shrink it as much as possible while maintaining validity. Unlike comparing two frequency maps repeatedly, maintain a single frequency map representing the remaining required characters and a counter representing the total number of matched characters.

**Key Logic:**
- Initially, store the frequency of every character of `t` in the map.
- While expanding, if `mp[s[right]] > 0`, the character is still required, so increment `count`. Decrement its frequency regardless.
- When `count == t.length()`, the window is valid. Update the minimum length and starting index before shrinking.
- While shrinking, increment `mp[s[left]]`. If its frequency becomes positive, a required character is now missing, so decrement `count`.
- Continue expanding and shrinking until the entire string is traversed.

**Meaning of Frequency Map Values:**
- Positive: More occurrences of the character are required.
- Zero: The exact required frequency is satisfied.
- Negative: Extra occurrences of the character are present.

**Things to Remember:**
- While expanding, check the frequency BEFORE decrementing it.
- While shrinking, check the frequency AFTER incrementing it.
- `count` tracks total matched characters, not distinct characters.
- Negative frequencies help remove redundant characters without invalidating the window.
- Store the starting index and minimum length instead of generating substrings repeatedly.
- Recognize this pattern whenever a question asks for the smallest contiguous window satisfying a frequency-based requirement.

**Time Complexity:** O(n + m)
**Space Complexity:** O(1) for a fixed character set.

### LeetCode 713 — Subarray Product Less Than K

**Pattern:** Variable Sliding Window + Counting Subarrays

**Intuition:** Since all elements are positive integers, expanding the window can only increase or maintain the product, while shrinking can only decrease or maintain it. Expand by multiplying `nums[right]` and shrink by dividing by `nums[left]` whenever `product >= k`.

**Key Observation:** Once the window becomes valid, every subarray ending at `right` and starting anywhere between `left` and `right` is also valid. Therefore, add `right - left + 1` to the result at each iteration.

**Things to Remember:**
- Return `0` immediately if `k <= 1`.
- Shrink using `while`, not `if`, to ensure window validity.
- Count subarrays only after restoring window validity.
- `right - left + 1` counts newly formed valid subarrays, avoiding double counting.
- Recognize this pattern when asked to count contiguous subarrays satisfying a monotonic constraint.

**Time Complexity:** O(n)
**Space Complexity:** O(1)

### Sliding Window Technique — Exactly K = AtMost(K) - AtMost(K-1)

**Reference Problem:** LeetCode 930 — Binary Subarrays With Sum

**Core Intuition:** Counting subarrays satisfying an exact constraint
is often difficult using a traditional sliding window because multiple
valid subarrays can end at the same right pointer. Instead of directly
counting subarrays with exactly K, convert the problem into two simpler
sliding window problems.

**Golden Formula:**

    Exactly(K) = AtMost(K) - AtMost(K-1)

AtMost(K) contains all subarrays satisfying values from 0 to K.
Subtracting AtMost(K-1) eliminates everything below K, leaving only
the subarrays satisfying exactly K.

**How AtMost(K) Works:**
- Expand the window using the right pointer.
- Shrink the window whenever the constraint exceeds K.
- Once the window becomes valid, all subarrays ending at right
  and starting between left and right are valid.
- Add `right - left + 1` to the count.
- Return 0 immediately if K < 0.

**Pattern Recognition:**
Whenever a question asks for the number of subarrays satisfying
EXACTLY K of something, consider whether counting AT MOST K
is easier using a sliding window.

**Applicable Problems:**
- LC 930 — Binary Subarrays With Sum
- LC 1248 — Count Number of Nice Subarrays
- LC 992 — Subarrays with K Different Integers

**Things to Remember:**
- Exact constraints are not always directly suitable for sliding windows.
- At-most constraints are easier because of their monotonic nature.
- `right - left + 1` counts all newly formed valid subarrays.
- For sum-based problems, this sliding window technique requires
  non-negative elements. For negative elements, consider prefix sum
  with a hashmap.
- The mathematical transformation is the key, not the implementation.

**Mental Trigger:** Exactly K? Think AtMost(K) - AtMost(K-1).

**Time Complexity:** O(n) — two linear traversals.
**Space Complexity:** O(1) for LC 930 and LC 1248; O(k) auxiliary
frequency-map space for LC 992 with zero-frequency entries removed.

## 2 December
## Sliding Window

### Fixed-Size Sliding Window

**Intuition:** When a problem involves finding the maximum, minimum, average, sum, or frequency within a contiguous subarray or substring of a given size `k`, think of a fixed-size sliding window. Instead of recalculating the result for every window, reuse the previous window's information by adding the incoming element and removing the outgoing element. The window size remains constant throughout the traversal.

**Pattern Recognition:** Look for keywords like "exactly k consecutive elements", "subarray of size k", or "maximum average of k elements". The important observation is that consecutive windows share most of their elements, making repeated computation unnecessary.

### Variable-Size Sliding Window

**Intuition:** When the window size is not predetermined and depends on a condition, think of a variable-size sliding window. Expand the window to include more elements and shrink it whenever the required constraint is violated. Maintain relevant information such as sum, frequency, distinct elements, or zero count to determine the validity of the window. For maximum-length problems, update the answer after restoring validity. For minimum-length problems, update the answer while the required condition is satisfied, before shrinking further.

**Pattern Recognition:** Look for keywords like "longest substring", "smallest subarray", "at most k", "without repeating characters", or "minimum length satisfying a condition". The key observation is that expanding and shrinking the window must affect the condition predictably. For example, sum-based sliding windows may not work when negative numbers are present.

### Things to Remember

- Sliding window generally deals with contiguous subarrays or substrings.
- Fixed window: size is given, and the result is optimized.
- Variable window: condition is given, and the window size is optimized.
- Window length = `right - left + 1`.
- Use a frequency map when tracking occurrences or distinct elements.
- Use a counter when tracking a specific constraint, such as zeros.
- Nested while loops do not necessarily mean O(n²).
- Time complexity is generally O(n), as both pointers move forward
  at most n times.
- Space complexity depends on the auxiliary data structure used.

### Practice Problems

- Fixed Size: LC 643, LC 1456
- Variable Size: LC 3, LC 209, LC 1004

---

---


---

## 1 December, 2026
### Read-Write Pointer Pattern (In-place Array Modification)

- Instead of moving invalid elements to the end, move valid elements towards their correct positions by overwriting.
- The `read` pointer traverses the array, while the `write` pointer tracks the next position for a valid element.
- If the current element satisfies the required condition, copy it to `nums[write]` and increment `write`.
- If the element is invalid, simply skip it without shifting any elements.
- The `write` pointer ultimately represents the length of the valid portion of the array.
- For a sorted array allowing at most `k` duplicates, compare the current element with `nums[write-k]` after retaining the first `k` elements.
- Useful for removing duplicates, removing specific elements, filtering arrays and moving zeroes while preserving relative order.
- Avoids unnecessary shifting and swapping, reducing O(n²) approaches to O(n) in suitable problems.

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Intuition:** Focus on retaining valid elements rather than removing invalid ones.

---

---

---
## 25 November,2026
## Two Pointers – Intuition & Pattern Revision

- **LC 167 – Two Sum II:** The important observation is that a sorted array gives us direction. Moving from the left increases the value, while moving from the right decreases it. Remember: sorting helps eliminate unnecessary search possibilities.

- **LC 15 – 3Sum:** A triplet problem can often be reduced to a pair problem by fixing one element. Remember that sorting helps with both pointer movement and duplicate handling. Duplicate values are adjacent after sorting, so we can skip them without using an extra set.

- **LC 16 – 3Sum Closest:** Similar to 3Sum, but the objective changes from finding an exact match to minimizing the difference from a target. Remember to maintain the best answer seen so far. Exact matches are the ideal stopping condition.

- **LC 611 – Valid Triangle Number:** The triangle inequality is the key mathematical observation: the sum of the two smaller sides must be strictly greater than the largest side. Remember that sorting helps identify the largest side and that one valid comparison can sometimes establish the validity of an entire range of combinations. Also, count index combinations, not unique value combinations.

- **LC 11 – Container With Most Water:** The key intuition is that area depends on both width and the smaller of the two heights. Remember that the shorter boundary is the limiting factor. Increasing the width is not always beneficial if the limiting height remains unchanged or decreases.

### General Two-Pointer Takeaways

1. **Sorting creates direction:** Before using two pointers, check whether sorting can make pointer movement predictable.
2. **Eliminate possibilities:** Every pointer movement should have a logical reason for discarding a range of candidates.
3. **Fix and reduce:** For triplet problems, fixing one element often reduces the remaining problem to a pair-search problem.
4. **Exploit monotonicity:** Understand how changing a pointer affects the sum, difference, width, or other objective.
5. **Count ranges:** Sometimes one valid comparison proves multiple combinations valid. Don't unnecessarily check each combination individually.
6. **Duplicates:** Understand whether the problem wants unique value combinations or counts of index combinations. These are different requirements.
7. **Objective matters:** Finding an exact match, finding the closest match, counting valid combinations, and maximizing an area may use similar pointer patterns but require different update logic.


---

## 24 November, 2026
### Intuition & Approach
The goal is to find the smallest permutation that is strictly greater than the current permutation. To achieve this, traverse from right to left and find the first index `i` where `nums[i] < nums[i+1]` (pivot). Everything to its right is in descending order, meaning it is already the largest possible arrangement of that suffix. Next, traverse again from the right and find the first element greater than the pivot; since the suffix is descending, this is the smallest element greater than the pivot. Swap these two elements to create the smallest possible increase. Finally, reverse the suffix after the pivot to arrange it in ascending order, making the overall permutation as small as possible. If no pivot exists, the entire array is in descending order (the largest permutation), so simply reverse the whole array to obtain the smallest permutation.

---

---

## 24 November, 2026
### Intuition & Approach
The problem requires implementing insertion, deletion, and random retrieval, all in O(1) average time. Use a `vector` to store elements (for O(1) random access) and an `unordered_map` to store each element's index in the vector (for O(1) average lookup). For deletion, instead of deleting an element from the middle of the vector (which takes O(n)), swap it with the last element, update the map with the new index, then use `pop_back()` and erase the element from the map.

### Random Number Generation
Use `mt19937 gen{random_device{}()}` to initialize a pseudo-random number generator with a seed. Use `uniform_int_distribution<int> dist(0, v.size()-1)` to define an inclusive range of valid vector indices, where every index has an equal probability of being selected. Generate a random index using `int idx = dist(gen)` and return `v[idx]`. This ensures every element has an equal probability of being selected, while `getRandom()` takes O(1) time.

---

---

## 11 November, 2026
# Index Marking & Cyclic Sort – DSA Revision

## 1. Index Marking Technique

### Core Idea
Use the array itself to mark whether a number has been visited, instead of creating an additional `set` or `map`.

- Every number `x` corresponds to index `x - 1`.
- Negate the element at that index to mark that `x` has been visited.
- If the element is already negative, `x` has appeared before, so it is a duplicate.

### General Template

```cpp
for(int i = 0; i < n; i++)
{
    int idx = abs(nums[i]) - 1;

    if(nums[idx] < 0)
    {
        // Duplicate found
    }
    else
    {
        nums[idx] = -nums[idx];
    }
}
```

### Example

```cpp
nums = [4, 3, 2, 7, 8, 2, 3, 1]
```

When we encounter `2` for the first time:
- Corresponding index = `2 - 1 = 1`.
- Make `nums[1]` negative.

When we encounter `2` again:
- `nums[1]` is already negative.
- Therefore, `2` is a duplicate.

### Important Points
- Always use `abs(nums[i]) - 1`, NOT `abs(nums[i] - 1)`.
- The absolute value is necessary because the current element itself might have been negated earlier.
- Usually works when numbers are in the range `[1, n]`.
- Modifies the original array.

### Complexity
- Time: `O(n)`
- Auxiliary space: `O(1)` (excluding the answer vector).

**Typical Problems:**
- LeetCode 442 – Find All Duplicates in an Array
- LeetCode 448 – Find All Numbers Disappeared in an Array

---

## 2. Cyclic Sort

### Core Idea
Place every number at its correct index by swapping elements.

For an array containing numbers in the range `[1, n]`:

| Number | Correct Index |
|---|---|
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| x | x - 1 |

Instead of sorting the array using comparison-based sorting, directly place each number at its correct position.

### General Template

```cpp
int i = 0;

while(i < n)
{
    int idx = nums[i] - 1;

    if(nums[i] > 0 && nums[i] <= n && nums[i] != nums[idx])
    {
        swap(nums[i], nums[idx]);
    }
    else
    {
        i++;
    }
}
```

### Example

```cpp
nums = [3, 1, 2]
```

**Step 1:** `3` belongs at index `2`.

Swap index `0` and index `2`.

```cpp
[2, 1, 3]
```

**Step 2:** `2` belongs at index `1`.

Swap index `0` and index `1`.

```cpp
[1, 2, 3]
```

All numbers are now at their correct positions.

### Important Points
- Use `nums[i] - 1` to calculate the correct index.
- Swap until the current element reaches its correct position.
- Increment `i` only when the current element is already correctly placed or cannot be placed.
- The condition `nums[i] != nums[idx]` prevents infinite swapping when duplicates exist.
- Usually useful when numbers lie in `[1, n]`.

### Complexity
- Time: `O(n)` because every successful swap places an element at its correct position.
- Auxiliary space: `O(1)`.

**Typical Problems:**
- LeetCode 41 – First Missing Positive
- LeetCode 268 – Missing Number
- LeetCode 287 – Find the Duplicate Number
- LeetCode 442 – Find All Duplicates in an Array
- LeetCode 448 – Find All Numbers Disappeared in an Array
- LeetCode 645 – Set Mismatch

---

## 3. Quick Comparison

| Property | Index Marking | Cyclic Sort |
|---|---|---|
| Main operation | Negation | Swapping |
| Uses original array | Yes | Yes |
| Time complexity | O(n) | O(n) |
| Auxiliary space | O(1) | O(1) |
| Main purpose | Mark visited numbers | Place numbers at correct indices |
| Handles duplicates | Yes | Yes, with proper checks |

## 4. How to Identify These Patterns?

Look for these clues in a problem:

- Array contains `n` elements.
- Numbers lie within `[1, n]` or a similar bounded range.
- Asked to find duplicates.
- Asked to find missing numbers.
- Asked to find the smallest missing positive integer.
- O(n) time and O(1) auxiliary space are required.

**Remember:**

- Index Marking = Use the sign of an element to remember whether a number has appeared.
- Cyclic Sort = Keep swapping numbers until they reach their correct indices.

Both techniques exploit the relationship between a number and its corresponding array index.

---

---

## 10 November, 2026
## LeetCode 525 – Contiguous Array

**Approach: Prefix Sum + HashMap**

Convert `0` to `-1` and keep `1` as `+1`. Now, the problem becomes finding the longest subarray with sum `0`. Maintain a running prefix sum and store the first occurrence of each prefix sum in a HashMap. If the same prefix sum appears again, the elements between those two indices have a sum of zero, meaning equal numbers of `0`s and `1`s. Calculate the maximum length using the difference between the current index and the first occurrence.

## LeetCode 1371 – Find the Longest Substring Containing Vowels in Even Counts

**Approach: Bitmasking + Prefix XOR + HashMap**

Use a 5-bit mask to represent the parity (odd/even) of the frequencies of the five vowels (`a, e, i, o, u`). Initially, all bits are zero. Whenever a vowel appears, toggle its corresponding bit using XOR. Store the earliest index at which each mask occurs in a HashMap. If the same mask appears again, the substring between those positions contains every vowel an even number of times. Keep track of the maximum length. Consonants do not affect the mask.

## LeetCode 152 – Maximum Product Subarray

**Approach: Dynamic Programming (Kadane's Variation)**

Maintain two variables, `currMax` and `currMin`, representing the maximum and minimum products of subarrays ending at the current index. We need both because multiplying two negative numbers can produce a large positive product. If the current element is negative, swap `currMax` and `currMin`. Then update them using `currMax = max(nums[i], currMax * nums[i])` and `currMin = min(nums[i], currMin * nums[i])`. Starting a new subarray is also considered at every index. Maintain a global answer using `currMax`.

## LeetCode 918 – Maximum Sum Circular Subarray

**Approach: Kadane's Algorithm + Minimum Subarray Sum**

The maximum circular subarray is either a normal maximum subarray or a wrapping subarray. Find the normal maximum subarray sum using Kadane's algorithm. For the wrapping case, observe that the required subarray is everything except the minimum-sum subarray, so its sum is `totalSum - minSum`. Maintain maximum and minimum Kadane calculations simultaneously along with the total array sum. The final answer is `max(maxSum, totalSum - minSum)`. Handle the all-negative case separately by returning `maxSum`, since otherwise the wrapping calculation would incorrectly give zero (an empty subarray).

---

---

## 9 November, 2026
# LeetCode 23 – Merge K Sorted Lists (Min-Heap)

## Algorithm

1. Insert the first node of every non-empty list into the min-heap.
2. Extract the smallest node from the min-heap.
3. Attach this node to the merged linked list.
4. Insert the extracted node's `next` into the min-heap, if it exists.
5. Repeat until the priority queue becomes empty.

## Custom Comparator Using Lambda

```cpp
auto cmp = [](ListNode* a, ListNode* b) {
    return a->val > b->val;
};
```

- `[]` – Lambda capture list.
- `ListNode* a, ListNode* b` – Two nodes being compared.
- **The comparator answers: Should `a` come after `b` in terms of priority?**
- `a->val > b->val` – Gives smaller values higher priority.
- This creates a **min-heap**.

## Priority Queue Declaration

```cpp
priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
```

Breaking it down:

| Part | Meaning |
|---|---|
| `ListNode*` | Type of elements stored in the priority queue |
| `vector<ListNode*>` | Underlying container |
| `decltype(cmp)` | Gets the type of the lambda comparator |
| `pq(cmp)` | Passes the actual comparator object to the priority queue |

### Important: `decltype` vs `cmp`

- `decltype(cmp)` → Tells the compiler the **type** of the comparator.
- `cmp` → The actual comparator object.
- `pq(cmp)` → Initializes the priority queue with that comparator.

We use `decltype` because every lambda has its own unique compiler-generated type.

## Comparator Revision

| Comparator | Heap type | Top element |
|---|---|---|
| `a->val > b->val` | Min-heap | Smallest |
| `a->val < b->val` | Max-heap | Largest |

## Complexity

Let:
- N = Total number of nodes.
- K = Number of linked lists.

- **Time Complexity:** \(O(N\log K)\)
- **Auxiliary Space Complexity:** \(O(K)\)

## Key Insight

Since every individual linked list is already sorted, we only need to maintain its current smallest available node in the priority queue.

Therefore, at most K nodes are stored in the heap at any time, instead of inserting all N nodes upfront.

---

---

## 9 November, 2026
# Custom Comparators in C++

## 1. Introduction

A comparator answers one question:

**Should `a` come before `b`?**

In C++, we generally write custom comparators using either:
- Lambda functions
- Separate comparator functions

## 2. Basic Syntax

```cpp
sort(v.begin(), v.end(), [&](int a, int b) {
    return a < b;
});
```

### Understanding the Comparator

- `a` and `b` are two elements being compared.
- `return true` means `a` should come before `b`.
- `return false` means `a` should not come before `b`.

## 3. Multiple Conditions in a Comparator

This is one of the most important applications of custom comparators.

**Example:** Suppose we have pairs `{first, second}`.

Requirements:
1. Sort by the `first` element in descending order.
2. If the `first` elements are equal, sort by the `second` element in ascending order.

### Code

```cpp
sort(v.begin(), v.end(), [&](auto a, auto b) {

    if(a.first != b.first)
        return a.first > b.first;

    return a.second < b.second;
});
```

### Explanation

- First, compare the `first` elements.
- If they are different, the larger `first` element comes first.
- If they are equal, compare the `second` elements.
- The smaller `second` element comes first.

**Remember:** The first condition handles the primary sorting criterion, while the remaining conditions handle tie-breaking.

## 4. How to Approach Any Custom Comparator Problem

Whenever you encounter a sorting problem, follow these steps:

1. **Identify the elements:** Understand what you are sorting (integers, pairs, strings, objects, etc.).
2. **Identify the primary condition:** Determine the main sorting criterion.
3. **Identify tie-breaking conditions:** Determine what happens when two elements are equal according to the primary condition.
4. **Convert conditions into return statements:** Write each sorting rule inside the comparator.
5. **Remember the return rule:** `true` means the first argument should come before the second.

## 5. Important Note

- Always use strict comparisons (`<` or `>`), not `<=` or `>=`.
- The comparator must follow **Strict Weak Ordering** for `sort()` to work correctly.
---

---

## 6 November, 2026
Copy List with random pointers | Linked List, Hashing |
Idea - this was some question to think upon. To solve by making clones first(mapping old nodes to new nodes) in an iteration, and then making the connections in the second iteration.
GREAT question for learning!!

---

---

## 6 November, 2026
Subarray Sum divisible by K & Continuous Subarray Sum | Hashing + Prefix Sum |
Idea to Learn - Learnt the idea of normalisation on remainder to keep it in a range. If we dont do that, we may not count all the prefix with the same remainder. Here, -5%4=-1 and 3%4=3 give the same remainder when normalised, that is 3 (((x%k)+k)%k). So count of 3 as remainder should be 2, not 1 and another count for -1 remainder as 1;
Also in the other question, if we had to take a subarray of more than size 2, we would have to cretae a prefix array first and put some conditions to satisfy the minimum size criteria while iterating over the prefix array in the second pass.

---

---

## 4 November, 2026
A Summary on Linked List - It is one of the easiest topic you can ever think of. There are only few things to keep in mind, and that is the proper manipulation of pointers, THATS IT. It has only few concepts such as finding cycle in the list, middle of the list, reversing the list, blah blah. Now in reversing the list it can give some variations, which you can easily deal with proper use of pointers and simple logic.

---

---
## 3 November, 2026
Reverse Linked List II | Linked List |
Approach - I thought of finding out the prior and after node of the sublist. Then reverse the given part of the list. and then attach the head of the reverse sublist to the prior. Used a dummy node as prior of the head. Solved it myself without any help. I am getting better.

---

---
<!-- Copy this block per entry -->

## 3 November, 2026
Swap Nodes in Pairs | Linked List |
Approach - reversed a part while maintaining the prior list and putting on check conditions. Also used dummy node as prior of the head.
Idea to Learn - It was just pointer play and proper use of it.. Solved it myself! Also gave enough time to the question.


---

---



## 3 November, 2026
Subarray sum equals k | prefix sum + Hashing |
Approach - I used a prefix sum array but with it i used two pointers for traversal, but this approach failed because of negative numbers in the array.

Better Approach - The workhorse Pattern (Prefix Sum + HashMap)
Remember this pattern
Whenever you see:
- Subarray sum equals K.
- Count the number of subarrays.
- Array contains negative numbers.
- Sliding window is not directly applicable.
Think about Prefix Sum + HashMap

It was kind of similar to what I did in the TWO SUM question.

---

---

## 3 November, 2026
Range Sum Query 2D - Immutable | Prefix Sum |
Idea to Learn - Calculating prefix sum of a Matrix.

---

---

## 2 November,2026
Product of Array Except Self | Prefix Sum |
Approach - used naive approach, was not able to think of a better solution.Also didnt give much time to the question!
Idea to Learn - if we need the product behind and after that of the element, why not store them and use them in one pass.Creating suffix and prefix array.

---

---

## 2 November, 2026
Longest Consecutive Sequence | Hashing | 
Idea to Learn - Here for every element, first we need to see if it is the start of a sequence(by checking the existence of element-1). Then we need to find elements just greater than it by 1 until we cant find one. How can we search for such elements in constant time? (Hashing, using unordered_set).

---

---

## 1 November, 2026
Top k frequent elements | Hashing |
Approach - used unordered map to store the frequency, used a pair to sort it and then took the top k elements.
Idea to Learn - At the place sorting all the elements, why not just keep only the required elements with us(using priority queue).Use a Min Heap and as soon as its size become >k, remove the top element!

---

---

## 1 November, 2026

## Sorting Pairs in C++

Given: `vector<pair<int,int>> v;`

### 1. Default Sorting (First → Second, Ascending)
```cpp
sort(v.begin(), v.end());
```
- First element ascending.
- If first elements are equal, second element ascending.

### 2. First Element

**Ascending:**
```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.first < b.first;
});
```

**Descending:**
```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.first > b.first;
});
```

### 3. Second Element

**Ascending:**
```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second < b.second;
});
```

**Descending:**
```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second > b.second;
});
```

### 4. Sorting by Both Elements

**First descending, then second ascending:**
```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    if(a.first != b.first)
        return a.first > b.first;
    return a.second < b.second;
});
```

### 5. Sorting Unordered Map by Value

```cpp
vector<pair<int,int>> v(mp.begin(), mp.end());

sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second > b.second;
});
```
- Useful for frequency-based sorting (Top K Frequent Elements).
- `unordered_map` itself cannot be sorted.

**Remember:** `a.first` = Key/First element; `a.second` = Value/Second element.


---

---

## 1 November, 2026
Group Anagram | Hashing | .
Approach - I sorted the first element and compared it with all the other elements after it(sorted) and updated the vector for it.To avoid checking the same element I put its sorted value in an unordered set.

Idea to Learn -  use an unordered_map. where key = canonical form of the element and value = vector of strings corresponding to that canonical form.

Canonical Form Grouping means converting different representations of data into a common, standardized form before hashing so that equivalent items produce the same hash value.

---

---

## 23 October, 2026;
Squares of a Sorted Array | Two pointers |
Idea to Learn - Negative numbers can affect the order of elements. SO why not compare the absolute values and act accordingly. One traversal, O(n) auxiliary space!.

I am not giving enough time to the questions!!!!

---

---

## 23 October, 2026
Palindrome Linked List | Fast slow pointers, Linked List |.
My approach - Put elements in and array and then check
Better approach - Use a composition of 3 things - 1. Find the middle of the list using slow and fast pointers. 2. reverse the second half of the list. 3. compare for the end and the start.
Idea to learn - I already knew about reaching the middle, reversing the list, and comparing it, but i could not think about using a mix of all these to solve this question!


---

---

## 23 October , 2026
Contains Duplicates | Hashing |.


Idea to learn - Set membership means checking whether an element already exists in a set.

In C++, with an unordered_set, you can use .count() or .find() to check membership.

This can be used if we have to deal with duplicate elements.Check for duplicates? - put elements in a set!


---

---



## 23 October, 2026
Reverse a linked List | linked list |
Intuition - Think about changing the links. If somehow you have reversed some part of the list and now are in the middle of it, how are you going to change the link so that the current node is reversed? At the same time making sure that no list is lost.
---

---

## 22 October, 2026
Minimum Operations to reduce to zero(1658) | Two Pointers, Prefix Sum, Maximum Subarray, Sliding Window |
IDEA TO LEARN – Instead of removing elements from both ends to reduce `x` to zero, find the longest subarray whose sum equals `total - x`. Use a sliding window with two pointers, expanding the window by moving `right` and shrinking it with `left` while the sum exceeds the target. Track the maximum valid window length and return `n - maxi` (minimum operations). If no valid subarray exists, return `-1`.

Intuition - Why not solve the complement of the actual problem!!
RECHECK - Solve again a few times and revise this concept!



---

---

## 22 October, 2026
Intersection of two linked list | Linked List, Two pointers |.
My approach was to visit every element and store its node in a vector, and for every element check whether it is already present in the vector, if yes than that is the intersection node.if no, and all the elements are traversed, then no intersection. it took O(m+n) time and O(n) space where n is the length of the larger list.
BETTER APPROACH IN CONSTANT SPACE = Use two pointers to find the intersection of two linked lists in \(O(n+m)\) time and \(O(1)\) space. When a pointer reaches nullptr, switch it to the head of the other list. This balances the distance travelled by both pointers, making them meet at the intersection node or at nullptr if no intersection exists. Remember: Switch heads instead of moving to next in the same iteration.Both the pointers travel the same distance in this case(m+n).

INTUITION - When two linked list have different lengths, think about "balancing the distance travelled".


---

---

## 22 October, 2026
Sliding Window Maximum | Sliding Window, Monotonic queue |.
Idea to Learn - You should think of a monotonic stack/queue when you want the greatest/smallest values in constant time complexity. The approach to solve this question uses a deque and maintains the maximum element at the front while pushing the elements from the back. Before inserting an element, remove all smaller elements from the back, as they can never be the maximum while the current element is in the window. Also, remove elements from the front that are no longer part of the current window. The front of the deque always gives the maximum in O(1) time.
---

---


## 22 October, 2026
Min Stack | Stack, Design |.
Was a simple question, I should have given it more time, and also i was not confident on the design part syntax as i have not practices OOPS in C++.
Idea to learn - One thing we can do is store the current minimum along with the value by using a stack which stores a pair(value, minimum so far).

A BETTER APPROACH – Maintain a min variable to track the minimum value so far. When pushing a new minimum, store a modified value (2 * x - min) that is smaller than the new minimum. This helps identify modified values using a simple comparison, allowing us to restore the previous minimum mathematically when the modified value is popped (previous minimum = 2 * current_min - modified_value).

---

---

## 19th October, 2026
Linked List Cycle II | Linked List, Two Pointers |
IDEA TO LEARN-> It uses a mathematical proof to show that after the first meeting of slow and fast, if slow is moved to the start of the list, and then both are moved 1 step in each iteration, they'll meet again at the starting node of the cycle.
WHY - Check GfG lecture or notes (lecture 42).

---

---

## 19th October, 2026
Linked List Cycle | Linked List |.

Solved it by altering the values of the list(using INT_MIN as node value to mark it visited). But a better approach should not alter the list contents, and thats when I came across Floyds Cycle Detection Algorithm.

1-> Use two pointers(slow and fast) both initialised to head.
2-> Move slow one step and fast two steps. If a cycle exists, these pointers are bound to meet, and thats how we know a cycle exists.

Why it works? : Fast enters the loop first, and after each iteration the distance between them increases by 1. There comes a time when the distance between them becomes equal to the length of the cycle, and thats when they meet.For example if slow is at the start of the cycle and fast is at a distance equal to the length of the cycle, then it simply means fast has completed one cycle and is also at the start of the loop, where slow is!.



---

---

## 19th October, 2026
Valid Palindrome | String, Two Pointer |.


Felt the need to know more functions on string, so here they are:-.


# C++ String Functions — DSA Quick Reference

## 1. Basic String Operations

| Function | Purpose | Example |
|---|---|---|
| `s.size()` / `s.length()` | Returns string length | `s.size()` → `11` |
| `s.empty()` | Checks if string is empty | `s.empty()` → `false` |
| `s[i]` | Accesses character at index `i` | `s[0]` → `'H'` |
| `s.front()` | Returns first character | `s.front()` → `'H'` |
| `s.back()` | Returns last character | `s.back()` → `'d'` |
| `s.push_back(ch)` | Adds a character at the end | `s.push_back('!')` |
| `s.pop_back()` | Removes the last character | `s.pop_back()` |
| `s.clear()` | Removes all characters | `s.clear()` |

## 2. Substring and Editing Functions

| Function | Purpose | Example |
|---|---|---|
| `s.substr(pos, len)` | Extracts `len` characters from `pos` | `s.substr(0, 5)` → `"Hello"` |
| `s.find(str)` | Finds first occurrence | `s.find("World")` → `6` |
| `s.erase(pos, len)` | Removes characters | `s.erase(5, 1)` |
| `s.insert(pos, str)` | Inserts text at a position | `s.insert(5, "!")` |
| `s.append(str)` | Adds text at the end | `s.append("!")` |
| `s1 == s2` | Checks if two strings are equal | `s1 == s2` |

**Note:** `find()` returns `string::npos` if the substring is not found.

```cpp
if (s.find("abc") == string::npos) {
    cout << "Not found";
}
```

## 3. Character Functions (`<cctype>`)

These functions operate on one character at a time.

| Function | Purpose | Example |
|---|---|---|
| `isalpha(ch)` | Checks if character is a letter | `isalpha('A')` |
| `isdigit(ch)` | Checks if character is a digit | `isdigit('5')` |
| `isalnum(ch)` | Checks if character is a letter or digit | `isalnum('7')` |
| `islower(ch)` | Checks for lowercase | `islower('a')` |
| `isupper(ch)` | Checks for uppercase | `isupper('A')` |
| `isspace(ch)` | Checks for whitespace | `isspace(' ')` |
| `tolower(ch)` | Converts uppercase to lowercase | `tolower('A')` → `'a'` |
| `toupper(ch)` | Converts lowercase to uppercase | `toupper('a')` → `'A'` |

### Convert an entire string to lowercase

```cpp
for (char &ch : s) {
    ch = tolower(static_cast<unsigned char>(ch));
}
```

## 4. Conversion Functions

| Function | Purpose | Example |
|---|---|---|
| `stoi(s)` | Converts string to `int` | `stoi("123")` → `123` |
| `stoll(s)` | Converts string to `long long` | `stoll("12345678900")` |
| `to_string(x)` | Converts number to string | `to_string(123)` → `"123"` |

## 5. Algorithms Used with Strings (`<algorithm>`)

| Function | Purpose | Example |
|---|---|---|
| `reverse(s.begin(), s.end())` | Reverses string in place | `"abc"` → `"cba"` |
| `sort(s.begin(), s.end())` | Sorts characters in ascending order | `"cab"` → `"abc"` |
| `count(s.begin(), s.end(), ch)` | Counts occurrences of a character | `count(s.begin(), s.end(), 'a')` |

## 6. Quick Examples

### Reverse a string

```cpp
string s = "hello";
reverse(s.begin(), s.end());
// s = "olleh"
```

### Sort a string

```cpp
string s = "dcab";
sort(s.begin(), s.end());
// s = "abcd"
```

### Check if a character is alphanumeric

```cpp
char ch = '7';

if (isalnum(static_cast<unsigned char>(ch))) {
    cout << "Alphanumeric";
}
```

### Convert a numeric string to an integer

```cpp
string s = "123";
int x = stoi(s);
```

## 7. Important Notes

- String indices start at `0`.
- `substr(pos, len)` takes a starting position and a length.
- `find()` returns `string::npos` if no match exists.
- `tolower()` and `toupper()` work on one character at a time.
- `isalpha()`, `isdigit()`, and `isalnum()` check one character at a time.
- Use `#include <cctype>` for character functions.
- Use `#include <algorithm>` for `sort()`, `reverse()`, and `count()`.
- `stoi()` can throw an exception if the input is invalid or out of range.



---

---

## 18th October, 2026
Maximum Subarray | Divide and Conquer , Array | Approach - got the right approach of using divide and conquer but forgot to consider the case of crossing subarray(subarrays which have part in both side). Later considered the crossing and got the answer.
IDEA TO LEARN - If you can divide the problem into smaller parts and solve them at a lower level, do it!(DIVIDE AND CONQUER USE).

BETTER APPROACH - Kadane's Algorithm
ANOTHER APPROACH - Prefix sum(Implement this too).
RECHECK - Kadane's Algorithm and Prefix Sum approach

---

---
## 18th October, 2026
Best time to buy and sell stock | Greedy one pass | Solved using the brute force approach but got TLE, couldnt think about a one pass approach and thats when I came across the idea of greedy one pass |

IDEA TO LEARN - Why not focus on two things. 1 -> consider the lowest seen price at every iteration. 2-> Consider what profit would be obtained if sold on the present day(iteration).(greedy one pass - best solution at every step and use only one traversal) 

---

---
## 18th October, 2026
Binary Tree Inorder Traversal |
IDENTIFYING THE USE OF HELPER FUNCTION | if your solution needs to maintain some information across recursive calls, you may need a helper function.
| How can you identify when to use a helper function?
Look for these hints:

Hint 1: Recursion needs extra parameters
If the required function has limited parameters, but your recursive logic needs additional information such as a vector, counter, or current path, a helper function is often useful.
Example: Inorder traversal, path-sum problems.




Hint 2: The problem requires a recursive return value
Sometimes each recursive call returns information that must be combined, such as the height of a subtree or whether a subtree is balanced. You may use a helper to return that information while the required function returns a different result.




Hint 3: You need to separate setup from repeated work
If you need to initialize a data structure once and then perform recursive or repeated operations, separating these responsibilities into two functions can make the code simpler.

---

---
## 17th October, 2026

When working with subarray sums, its very convenient to use prefix sum(Prefix Sum usage)! Got this idea from a CF problem.


---

---

<!-- Copy this block per entry -->

## 16th October, 2026
Merge Two Sorted List | Linked List | IDEA TO LEARN - When we are not sure about which list we should start from, why not create a dummy node and use it to simplify the operation and later return its next node as head!(Dummy Node Concept)

---

---

<!-- Copy this block per entry -->

<!-- Copy this block per entry -->


## 16th October, 2026
Two Sum | Math
IDEA TO LEARN - If we need to traverse the array or any data structure and we have a need of calculating some value at each index and later using it to compare to later values of the array, why not store the calculated value in a hash map with its index as a key and use it whenever required(HASHING concept used).


---

---

