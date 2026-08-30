# 09 — DSA: The Patterns That Actually Appear

## Read this calibration before you study anything here

Here is **every coding problem** from my 16 dated interview reports:

| Problem | Source | Difficulty |
|---|---|---|
| Second largest element in an array | R2 Cognizant | Easy |
| Remove duplicates from sorted array (in-place, return new length) | R3 Capgemini | Easy |
| Subarray with given sum | R3 Capgemini | Easy-Medium |
| Character frequency using Java 8 | R4 Kiya.ai | Easy |
| Fibonacci — recursive and iterative | R9 Mastercard | Easy |
| Nth element from the end of a linked list | R9 Mastercard | Easy-Medium |
| 3rd largest element + complexity analysis | R9 Mastercard | Easy |
| First repeating character in a string | R12 EPAM | Easy |
| Print all missing numbers in a range | R12 EPAM | Easy |
| Find duplicates in an array | R14 | Easy |
| Balanced parentheses | R14 | Easy |
| Implement a queue using an array | R14 | Easy |
| Longest substring without repeating characters | LinkedIn 2026 checklist | Medium |
| Write a CRUD API in Spring Boot | R8 Luxoft | (not DSA) |

**Not one hard problem. No DP. No graphs. No trees beyond basics.** Eleven of fourteen are Easy.

### What this means for your 30 days
> Master **8 patterns** on Easy–Medium problems until you can code them without thinking, and spend the time you save on Spring Boot, JPA and your project narrative. The marginal return on your 60th DP problem is far lower than on being able to explain your authentication flow.

**Caveat, stated honestly:** if you're targeting top-tier product companies (the PayPal/Mastercard tier and above), their DSA bar *is* higher than this sample — R10's PayPal round included a DS/Algo section and an LLD round. If that's your target, treat this file as the floor, not the ceiling, and add a dedicated LeetCode Medium routine.

---

## Priority map

| Pattern | Priority | Why |
|---|---|---|
| HashMap / HashSet frequency & lookup | 🔴 | Appears in 5 of the 14 real problems |
| Two pointers | 🔴 | R3's remove-duplicates; palindromes; sorted-array problems |
| Arrays: single-pass tracking (max/2nd max) | 🔴 | R2, R9 both asked it |
| Strings: frequency, reverse, palindrome, anagram | 🔴 | R12, R4 |
| Sliding window | 🔴 | R3's subarray-with-sum; longest-substring |
| Stack | 🟠 | R14 balanced parentheses |
| Linked list: two-pointer / reversal | 🟠 | R9 nth-from-end |
| Recursion basics | 🟠 | R9 Fibonacci |
| Binary search | 🟠 | Cheap, classic, easy to get wrong |
| Queue / Deque implementation | 🟡 | R14 |
| Heap / PriorityQueue (top-K) | 🟡 | Good follow-up to "3rd largest" |
| Trees (BFS/DFS, height, LCA) | 🟡 | Only for product companies |
| Graphs (BFS/DFS) | 🟢 → 🟡 | Skip for service companies |
| Dynamic programming | 🟢 | Skip unless targeting top-tier product |
| Tries, segment trees, backtracking | 🟢 | Skip |

---

## The universal answer template

When given any coding problem, narrate in this order. **The narration is graded as much as the code.**

1. **Restate + clarify** — "So I need X. Can the input be empty? Can there be duplicates? Is it sorted? What should I return if there's no answer?"
2. **Brute force out loud** — "The naive approach is nested loops, O(n²). Let me see if I can do better."
3. **State the pattern** — "Since I'm looking for a complement, a HashMap gives me O(1) lookup and turns this into one pass."
4. **Code it** — clean, named variables, no golf.
5. **Dry run** — walk through a small example out loud.
6. **Complexity** — time and space, and say *why*.
7. **Edge cases** — null, empty, size 1, all duplicates, negatives, overflow.
8. **Improvements** — "If the array were sorted I could do this in O(1) space with two pointers."

---

# Pattern 1 — HashMap / HashSet 🔴

**When to reach for it:** you need frequency counts, duplicate detection, or O(1) lookup of "have I seen this?"

---

## P1.1 — Find duplicates in an array — `[REAL]` R14 (Feb 2026)

1. **Problem.** Return all elements appearing more than once.
2. **Pattern.** HashSet "seen" check.
3. **Brute force.** Nested loops comparing every pair — O(n²) time, O(1) space.
4. **Optimal.** One pass with a HashSet; `add()` returns false if already present.
5. **Logic.** A set gives O(1) membership. If `add` fails, we've seen it — record it in a second set to avoid reporting the same duplicate twice.
6. **Code.**
```java
public static List<Integer> findDuplicates(int[] nums) {
    if (nums == null || nums.length < 2) return List.of();
    Set<Integer> seen = new HashSet<>();
    Set<Integer> dupes = new LinkedHashSet<>();      // LinkedHashSet keeps first-seen order
    for (int n : nums) {
        if (!seen.add(n)) dupes.add(n);
    }
    return new ArrayList<>(dupes);
}
```
7. **Dry run.** `[4,3,2,7,4,3,4]` → add 4,3,2,7 ok → 4 fails → dupes{4} → 3 fails → dupes{4,3} → 4 fails (already in dupes) → **[4, 3]**
8. **Time.** O(n) — one pass, O(1) per set op.
9. **Space.** O(n) — worst case all distinct.
10. **Edge cases.** null/empty → empty list. All identical → one entry. Single element → empty.
11. **Follow-up variation.** *"Do it in O(1) space if values are in the range 1..n."* → Use the **index-marking trick**: for each value `v`, negate `nums[|v|-1]`; if it's already negative, `|v|` is a duplicate. Mutates the input — say that out loud and ask if it's allowed.
```java
for (int i = 0; i < nums.length; i++) {
    int idx = Math.abs(nums[i]) - 1;
    if (nums[idx] < 0) dupes.add(Math.abs(nums[i]));
    else nums[idx] = -nums[idx];
}
```

---

## P1.2 — First repeating / first non-repeating character — `[REAL]` R12 (EPAM)

1. **Problem.** First character that repeats; and the variant, first that doesn't.
2. **Pattern.** HashSet for "first repeating"; **LinkedHashMap** frequency for "first non-repeating".
3. **Brute force.** For each char, scan the rest — O(n²).
4. **Optimal.** O(n) with a set or an ordered frequency map.
5. **Logic.** First *repeating* needs only "have I seen it" — one pass, a set. First *non-repeating* needs full counts, so it needs two passes, and **insertion order must be preserved** — that's why `LinkedHashMap`, not `HashMap`. This is the point being tested.
6. **Code.**
```java
// First REPEATING — one pass
public static Character firstRepeating(String s) {
    Set<Character> seen = new HashSet<>();
    for (char c : s.toCharArray()) {
        if (!seen.add(c)) return c;
    }
    return null;
}

// First NON-REPEATING — two passes, order-preserving map
public static Character firstNonRepeating(String s) {
    Map<Character, Integer> freq = new LinkedHashMap<>();
    for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);
    for (Map.Entry<Character, Integer> e : freq.entrySet()) {
        if (e.getValue() == 1) return e.getKey();
    }
    return null;
}
```
7. **Dry run.** `"swiss"` → firstRepeating: s,w,i ok → s fails → **'s'**. firstNonRepeating: {s=3,w=1,i=1} → s=3 skip → **'w'**.
8. **Time.** O(n) both.
9. **Space.** O(k), k = distinct chars — O(1) for a bounded alphabet.
10. **Edge cases.** Empty string → null. All unique → null for repeating. All same → null for non-repeating. Case sensitivity — **ask**.
11. **Follow-up variation.** *"O(1) space?"* → `int[256]` counts array for ASCII. *"Stream version?"* → see file 03 Q1. *"In a stream of characters arriving one at a time?"* → maintain a queue of candidates plus counts.

---

## P1.3 — Two Sum — `[COMMON]` (the canonical HashMap problem)

1. **Problem.** Return indices of two numbers summing to `target`.
2. **Pattern.** Complement lookup.
3. **Brute force.** O(n²) nested loops.
4. **Optimal.** O(n) — store each value's index as you go and look for `target - current`.
5. **Logic.** Instead of searching forward for a partner, remember what you've passed. Every element asks "has my complement already gone by?" — an O(1) map question.
6. **Code.**
```java
public static int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();     // value → index
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[]{j, i};
        seen.put(nums[i], i);                          // put AFTER the check (handles x + x)
    }
    return new int[0];
}
```
7. **Dry run.** `[2,7,11,15]`, target 9 → i=0: need 7, absent, store {2:0} → i=1: need 2, found at 0 → **[0,1]**.
8. **Time.** O(n). 9. **Space.** O(n).
10. **Edge cases.** No solution → empty. Duplicates (`[3,3]`, target 6) → works because we store after checking. Negatives → fine.
11. **Follow-up variation.** *Sorted input?* → two pointers, O(1) space. *Three Sum?* → sort, then fix one element and two-pointer the rest, O(n²).

---

# Pattern 2 — Two Pointers 🔴

**When:** a sorted array, in-place modification, or comparing from both ends.

---

## P2.1 — Remove duplicates from sorted array in-place — `[REAL]` R3 (Capgemini, Dec 2024)

1. **Problem.** Remove duplicates in place from a **sorted** array; return the new length. Elements beyond the returned length don't matter.
2. **Pattern.** Slow/fast two pointers (read pointer + write pointer).
3. **Brute force.** Copy to a `LinkedHashSet` and back — O(n) extra space, which violates "in-place".
4. **Optimal.** O(n) time, **O(1) space**.
5. **Logic.** Because it's sorted, duplicates are adjacent. `write` marks the end of the deduplicated prefix; `read` scans ahead. When `read` finds something different from the last written value, write it at `write` and advance.
6. **Code.**
```java
public static int removeDuplicates(int[] nums) {
    if (nums == null || nums.length == 0) return 0;
    int write = 1;                                   // nums[0] is always kept
    for (int read = 1; read < nums.length; read++) {
        if (nums[read] != nums[write - 1]) {
            nums[write++] = nums[read];
        }
    }
    return write;
}
```
7. **Dry run.** `[1,1,2,2,3]` → read=1: 1==1 skip → read=2: 2!=1 → nums[1]=2, write=2 → read=3: 2==2 skip → read=4: 3!=2 → nums[2]=3, write=3 → array `[1,2,3,2,3]`, return **3**.
8. **Time.** O(n) — one pass. 9. **Space.** O(1).
10. **Edge cases.** Empty → 0. Single element → 1. All identical → 1. All distinct → n.
11. **Follow-up variation.** *"Allow each element at most twice?"* → compare against `nums[write-2]` and start `write` at 2. *"Unsorted input?"* → you lose the adjacency property; use a `LinkedHashSet`, O(n) space.

---

## P2.2 — Palindrome check — `[COMMON]`

```java
public static boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left++) != s.charAt(right--)) return false;
    }
    return true;
}

// Common variant: ignore non-alphanumerics and case
public static boolean isPalindromeClean(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;
        while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
        if (Character.toLowerCase(s.charAt(l++)) != Character.toLowerCase(s.charAt(r--))) return false;
    }
    return true;
}
```
**Time** O(n), **Space** O(1). Say explicitly: *"I avoid `new StringBuilder(s).reverse().toString().equals(s)` because it allocates a whole second string — two pointers is O(1) space and short-circuits on the first mismatch."*

---

# Pattern 3 — Single-pass array tracking 🔴

## P3.1 — Second largest element — `[REAL]` R2 (Cognizant); R9 asked for **third** largest

1. **Problem.** Find the second largest **distinct** element.
2. **Pattern.** Single pass, maintain the top-K as variables.
3. **Brute force.** Sort descending and take index 1 — O(n log n), and it breaks on duplicates without a distinct step.
4. **Optimal.** O(n) time, O(1) space.
5. **Logic.** Carry `first` and `second`. When a new value beats `first`, `first` demotes to `second`. The strict `>` comparisons are what make it handle duplicates correctly.
6. **Code.**
```java
public static int secondLargest(int[] nums) {
    if (nums == null || nums.length < 2) throw new IllegalArgumentException("need >= 2 elements");
    long first = Long.MIN_VALUE, second = Long.MIN_VALUE;   // long avoids the Integer.MIN_VALUE edge
    for (int n : nums) {
        if (n > first)      { second = first; first = n; }
        else if (n > second && n < first) { second = n; }    // n < first excludes duplicates of the max
    }
    if (second == Long.MIN_VALUE) throw new IllegalStateException("no distinct second largest");
    return (int) second;
}
```
7. **Dry run.** `[10, 5, 10, 8]` → 10: first=10 → 5: second=5 → 10: not > 10, and not < 10, skipped ✓ → 8: 8>5 and 8<10 → second=8 → **8**.
8. **Time.** O(n) — one pass. 9. **Space.** O(1).
10. **Edge cases.** Fewer than 2 elements. **All identical** — no distinct second, which is why the explicit check matters. `Integer.MIN_VALUE` present — handled by using `long` sentinels.
11. **Follow-up variation.** `[REAL]` R9: *"Third largest, and give me the complexity."* → extend to three variables, still O(n)/O(1). *"Kth largest for arbitrary k?"* → a **min-heap of size k**, O(n log k) — the right answer once k is a parameter, because you can't keep k variables. Quickselect gives O(n) average if they push further.
```java
public static int kthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int n : nums) {
        minHeap.offer(n);
        if (minHeap.size() > k) minHeap.poll();      // evict the smallest, keep the top k
    }
    return minHeap.peek();
}
```

---

## P3.2 — Print all missing numbers in a range — `[REAL]` R12 (EPAM)

1. **Problem.** Given an array and a range `[1..n]`, print every number in the range absent from the array.
2. **Pattern.** Set membership, or index marking for O(1) space.
3. **Brute force.** For each number in the range, scan the array — O(n·m).
4. **Optimal.** O(n) with a HashSet; O(1) extra space with index marking.
5. **Logic.** Put the array in a set, then walk the range and report anything not present. The O(1)-space trick uses the array itself as a presence bitmap by negating the value at each seen index.
6. **Code.**
```java
public static List<Integer> missingNumbers(int[] nums, int n) {
    Set<Integer> present = Arrays.stream(nums).boxed().collect(Collectors.toSet());
    List<Integer> missing = new ArrayList<>();
    for (int i = 1; i <= n; i++) if (!present.contains(i)) missing.add(i);
    return missing;
}

// O(1) extra space, values in 1..n, mutates the input
public static List<Integer> missingNumbersInPlace(int[] nums) {
    for (int num : nums) {
        int idx = Math.abs(num) - 1;
        if (idx < nums.length && nums[idx] > 0) nums[idx] = -nums[idx];   // mark as present
    }
    List<Integer> missing = new ArrayList<>();
    for (int i = 0; i < nums.length; i++) if (nums[i] > 0) missing.add(i + 1);
    return missing;
}
```
7. **Dry run.** `[4,3,2,7,8,2,3,1]` → mark indices 3,2,1,6,7,1,2,0 → positions 4 and 5 stay positive → **[5, 6]**.
8. **Time.** O(n). 9. **Space.** O(n) for the set version, O(1) for the in-place one.
10. **Edge cases.** Empty array → the whole range. No missing → empty list. Duplicates → handled.
11. **Follow-up variation.** *Exactly one number missing from 1..n?* → sum formula: `n(n+1)/2 - actualSum`, O(1) space, one line. Mention overflow for large n and use `long`. *Two missing?* → sum plus sum-of-squares, or XOR partitioning.

---

# Pattern 4 — Sliding Window 🔴

**When:** a contiguous subarray/substring with a constraint. Turns O(n²) into O(n).

---

## P4.1 — Subarray with a given sum — `[REAL]` R3 (Capgemini, Dec 2024)

1. **Problem.** Find a contiguous subarray summing to `target`. Return its bounds.
2. **Pattern.** Variable-size sliding window (**positive numbers only**) or prefix-sum + HashMap (**works with negatives**).
3. **Brute force.** All O(n²) subarrays, summing each — O(n²) or O(n³) naively.
4. **Optimal.** O(n).
5. **Logic.** With all-positive numbers, growing the window only increases the sum and shrinking only decreases it — that monotonicity is what makes the window valid. **With negatives that breaks**, so you need prefix sums: if `prefix[j] - prefix[i] == target`, the subarray `(i, j]` sums to target — so look up `prefix - target` in a map.
6. **Code.**
```java
// Positive numbers only — sliding window, O(1) space
public static int[] subarraySum(int[] nums, int target) {
    int start = 0, sum = 0;
    for (int end = 0; end < nums.length; end++) {
        sum += nums[end];
        while (sum > target && start <= end) sum -= nums[start++];   // shrink
        if (sum == target) return new int[]{start, end};
    }
    return new int[]{-1, -1};
}

// Handles NEGATIVE numbers — prefix sum + HashMap, O(n) space
public static int[] subarraySumWithNegatives(int[] nums, int target) {
    Map<Integer, Integer> prefixIndex = new HashMap<>();
    prefixIndex.put(0, -1);                       // empty prefix, so a prefix itself can match
    int sum = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += nums[i];
        Integer j = prefixIndex.get(sum - target);
        if (j != null) return new int[]{j + 1, i};
        prefixIndex.putIfAbsent(sum, i);          // keep the EARLIEST index → longest subarray
    }
    return new int[]{-1, -1};
}
```
7. **Dry run.** `[1,4,20,3,10,5]`, target 33 → window grows to [1,4,20]=25 → +3=28 → +10=38 > 33, shrink: -1=37, -4=33 ✓ → indices **[2,4]** = `[20,3,10]`.
8. **Time.** O(n) — each element enters and leaves the window at most once. 9. **Space.** O(1) / O(n).
10. **Edge cases.** No such subarray. Target 0. Negatives — **this is the clarifying question to ask first**. Empty array.
11. **Follow-up variation.** *Count* all such subarrays → prefix map storing counts instead of indices. *Max sum subarray* → Kadane's algorithm.

**Kadane's** — worth knowing cold, it's 6 lines:
```java
public static int maxSubArraySum(int[] nums) {
    int best = nums[0], current = nums[0];
    for (int i = 1; i < nums.length; i++) {
        current = Math.max(nums[i], current + nums[i]);   // extend, or start fresh here
        best = Math.max(best, current);
    }
    return best;
}
```

---

## P4.2 — Longest substring without repeating characters — `[REAL]` (LinkedIn 2026 checklist)

1. **Problem.** Length of the longest substring with all-distinct characters.
2. **Pattern.** Variable sliding window + HashMap of last-seen index.
3. **Brute force.** Check every substring for uniqueness — O(n³), or O(n²) with an incremental set.
4. **Optimal.** O(n), one pass.
5. **Logic.** Expand `right`. When you hit a character seen *inside the current window*, jump `left` to just past its previous occurrence — don't shrink one step at a time. The `Math.max` on `left` is essential: a stale index from *before* the window must not drag `left` backwards.
6. **Code.**
```java
public static int longestUniqueSubstring(String s) {
    if (s == null || s.isEmpty()) return 0;
    Map<Character, Integer> lastSeen = new HashMap<>();
    int longest = 0, left = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (lastSeen.containsKey(c)) {
            left = Math.max(left, lastSeen.get(c) + 1);   // never move left backwards
        }
        lastSeen.put(c, right);
        longest = Math.max(longest, right - left + 1);
    }
    return longest;
}
```
7. **Dry run.** `"abcabcbb"` → a,b,c window [0,2] len 3 → 'a' seen at 0 → left=1, len 3 → 'b' seen at 1 → left=2 → 'c' seen at 2 → left=3 → 'b' seen at 4 → left=5 → 'b' seen at 6 → left=7, len 1 → **3**.
8. **Time.** O(n) — each index visited once. 9. **Space.** O(min(n, alphabet)).
10. **Edge cases.** Empty → 0. All same (`"bbbb"`) → 1. All distinct → n. Single char → 1.
11. **Follow-up variation.** *Return the substring itself* → track the best `left`. *At most K distinct characters* → same window, shrink while `map.size() > k`. *Longest repeating character replacement* → window + max-frequency count.

---

# Pattern 5 — Stack 🟠

## P5.1 — Balanced parentheses — `[REAL]` R14 (Feb 2026)

1. **Problem.** Is a string of brackets validly balanced and correctly nested?
2. **Pattern.** Stack — LIFO matches the nesting structure exactly.
3. **Brute force.** Repeatedly delete adjacent matching pairs until nothing changes — O(n²).
4. **Optimal.** O(n) one pass.
5. **Logic.** Push openers. On a closer, the top of the stack **must** be its matching opener — that's what enforces correct *nesting*, not just correct counts. A counter alone would wrongly accept `"([)]"`.
6. **Code.**
```java
public static boolean isBalanced(String s) {
    Deque<Character> stack = new ArrayDeque<>();          // ArrayDeque, not the legacy Stack
    Map<Character, Character> pairs = Map.of(')', '(', ']', '[', '}', '{');
    for (char c : s.toCharArray()) {
        if (pairs.containsValue(c)) {
            stack.push(c);
        } else if (pairs.containsKey(c)) {
            if (stack.isEmpty() || stack.pop() != pairs.get(c)) return false;
        }
    }
    return stack.isEmpty();                                // leftover openers → unbalanced
}
```
7. **Dry run.** `"{[()]}"` → push { [ ( → ')' pops '(' ✓ → ']' pops '[' ✓ → '}' pops '{' ✓ → empty → **true**. `"([)]"` → push ( [ → ')' pops '[' ≠ '(' → **false**.
8. **Time.** O(n). 9. **Space.** O(n) — worst case all openers.
10. **Edge cases.** Empty string → true. Only openers → false. Only closers → false (empty-stack check). Other characters — **ask** whether to ignore them.
11. **Follow-up variation.** *Minimum insertions to balance?* → count unmatched openers and closers. *Longest valid parentheses substring?* → stack of indices, or DP — genuinely Medium-Hard, mention the approach rather than coding it under pressure.

**Say this:** *"I use `ArrayDeque` rather than `java.util.Stack`, because `Stack` extends `Vector` and every method is synchronised — it's a legacy class and the docs themselves recommend `Deque`."* That's a free credibility point.

---

# Pattern 6 — Linked List 🟠

## P6.1 — Nth node from the end — `[REAL]` R9 (Mastercard, 2 YOE)

1. **Problem.** Return the Nth node from the end in **one pass**.
2. **Pattern.** Two pointers with a fixed gap.
3. **Brute force.** Count the length, then walk `length - n` — two passes.
4. **Optimal.** One pass, O(1) space.
5. **Logic.** Advance `fast` n steps first. Now move both together — when `fast` hits null, `slow` is exactly n from the end, because the gap between them never changes.
6. **Code.**
```java
public static ListNode nthFromEnd(ListNode head, int n) {
    ListNode fast = head, slow = head;
    for (int i = 0; i < n; i++) {
        if (fast == null) return null;               // list shorter than n
        fast = fast.next;
    }
    while (fast != null) { fast = fast.next; slow = slow.next; }
    return slow;
}
```
7. **Dry run.** `1→2→3→4→5`, n=2 → fast to 3 → advance both: (4,2), (5,3), (null,4) → **4**.
8. **Time.** O(n) one pass. 9. **Space.** O(1).
10. **Edge cases.** n > length → null. n = length → head. Empty list → null. n = 0 — clarify the definition.
11. **Follow-up variation.** *Delete* the nth from end → use a dummy head so deleting the first node is uniform. *Middle of the list* → slow/fast where fast moves 2× — same idea. *Detect a cycle* → Floyd's tortoise and hare; if they ever meet there's a cycle.

**Related must-know: reverse a linked list.** It's asked constantly and it's 6 lines:
```java
public static ListNode reverse(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;   // save
        curr.next = prev;            // reverse the link
        prev = curr;                 // advance prev
        curr = next;                 // advance curr
    }
    return prev;
}
```

---

# Pattern 7 — Recursion 🟠

## P7.1 — Fibonacci, recursive and iterative — `[REAL]` R9 (asked for both)

```java
// Naive recursion — O(2^n) time. Recomputes the same values exponentially often.
public static long fibRecursive(int n) {
    if (n <= 1) return n;
    return fibRecursive(n - 1) + fibRecursive(n - 2);
}

// Memoised — O(n) time, O(n) space. This is top-down DP.
public static long fibMemo(int n, Map<Integer, Long> memo) {
    if (n <= 1) return n;
    return memo.computeIfAbsent(n, k -> fibMemo(k - 1, memo) + fibMemo(k - 2, memo));
}

// Iterative — O(n) time, O(1) space. The best answer.
public static long fibIterative(int n) {
    if (n <= 1) return n;
    long prev = 0, curr = 1;
    for (int i = 2; i <= n; i++) {
        long next = prev + curr;
        prev = curr;
        curr = next;
    }
    return curr;
}
```
**The narration is the whole point of this question:**
> "The naive recursion is O(2^n) because `fib(n-2)` gets recomputed in both branches — the call tree is exponential and it stack-overflows past roughly n=50 in reasonable time. Memoising collapses it to O(n) by caching each result, which is top-down dynamic programming. The iterative version is also O(n) but O(1) space, because I only ever need the previous two values — no call stack at all. For a production API I'd use the iterative one, and I'd use `long` and note that Fibonacci overflows even a long around n=93."

That answer demonstrates complexity analysis, DP, space optimisation, and overflow awareness from one Easy question. It's the single best example of *how* to answer a simple problem well.

---

# Pattern 8 — Binary Search 🟠

```java
public static int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {                        // <= : a single-element range must be checked
        int mid = lo + (hi - lo) / 2;         // avoids (lo+hi) integer OVERFLOW
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// First occurrence in a sorted array with duplicates
public static int firstOccurrence(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1, ans = -1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == target) { ans = mid; hi = mid - 1; }   // record, keep going LEFT
        else if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return ans;
}
```
**Time** O(log n), **Space** O(1). Two things to say aloud: **`lo + (hi - lo) / 2` prevents integer overflow** (the famous bug that sat in the JDK's own binary search for years), and `while (lo <= hi)` versus `<` is the off-by-one that breaks most attempts.

**Follow-ups:** search in a rotated sorted array; find the insertion point (`Arrays.binarySearch` returns `-(insertionPoint) - 1` when absent); binary search on the *answer space* for "minimum capacity to ship in D days"-style problems.

---

# Pattern 9 — Implement a data structure 🟡

## P9.1 — Queue using an array — `[REAL]` R14 (Feb 2026)

```java
public class CircularQueue {
    private final int[] items;
    private int front = 0, size = 0;

    public CircularQueue(int capacity) { this.items = new int[capacity]; }

    public void enqueue(int v) {
        if (size == items.length) throw new IllegalStateException("Queue is full");
        items[(front + size) % items.length] = v;      // modulo makes the array circular
        size++;
    }

    public int dequeue() {
        if (size == 0) throw new NoSuchElementException("Queue is empty");
        int v = items[front];
        front = (front + 1) % items.length;
        size--;
        return v;
    }

    public int peek() {
        if (size == 0) throw new NoSuchElementException("Queue is empty");
        return items[front];
    }
    public boolean isEmpty() { return size == 0; }
    public int size() { return size; }
}
```
**The insight to state:** *"A naive implementation shifts every element left on dequeue, which is O(n). Using a circular buffer with modulo arithmetic makes both operations O(1). I track `size` separately rather than a `rear` pointer, because with front and rear alone you can't distinguish full from empty."*

**Related classics:** implement a stack using two queues (and vice versa); implement a min-stack with O(1) `getMin` (keep a parallel stack of minimums); implement an LRU cache (`LinkedHashMap` with access order — see file 02 §7 — or HashMap + doubly linked list).

---

# Patterns 10–12 — for product-company targets only 🟡

## Trees — know these five
```java
// DFS traversals — recursive
void inorder(Node n)  { if (n == null) return; inorder(n.left); visit(n); inorder(n.right); }
void preorder(Node n) { if (n == null) return; visit(n); preorder(n.left); preorder(n.right); }

// BFS / level-order — a QUEUE, and the size trick to separate levels
List<List<Integer>> levelOrder(Node root) {
    List<List<Integer>> out = new ArrayList<>();
    if (root == null) return out;
    Queue<Node> q = new LinkedList<>();
    q.add(root);
    while (!q.isEmpty()) {
        int levelSize = q.size();                     // freeze the count for THIS level
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < levelSize; i++) {
            Node n = q.poll();
            level.add(n.val);
            if (n.left != null)  q.add(n.left);
            if (n.right != null) q.add(n.right);
        }
        out.add(level);
    }
    return out;
}

int height(Node n) { return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right)); }
```
Also: validate a BST (pass down min/max bounds — **not** just comparing with the parent), and lowest common ancestor.

**Key fact:** an **inorder traversal of a BST yields sorted order** — that's the trick behind "kth smallest in a BST" and "validate a BST".

## Graphs — BFS and DFS on an adjacency list, plus cycle detection. **Skip unless targeting product companies.**

## Dynamic programming — 🟢 **skip for your band.** If you have spare time after everything else, learn exactly three: Fibonacci/climbing stairs (1-D), coin change (unbounded), and 0/1 knapsack. That's the entire DP surface anyone at 1–2 YOE is realistically asked, and Fibonacci already teaches the idea.

---

## Your practice plan

**~60 problems total, not 500.** Spread across the 30 days:

| Week | Focus | Count |
|---|---|---|
| 1 | Arrays + HashMap + Strings (Easy) | 18 |
| 2 | Two pointers + Sliding window (Easy→Medium) | 15 |
| 3 | Stack + Linked list + Binary search + Recursion | 15 |
| 4 | Mixed revision, timed, out loud | 12 |

**Rules that matter more than the count:**
1. **Write real Java in an IDE, then re-solve on paper.** Interviews are often on a shared doc or whiteboard with no autocomplete.
2. **Narrate out loud** every time. Silent solving trains the wrong skill — R9's interviewer explicitly asked for complexity analysis alongside the code.
3. **Always state complexity unprompted.** It costs 5 seconds and is frequently the difference between "solved it" and "solved it well."
4. **Re-solve anything you got wrong 3 days later.** Spaced repetition beats new problems.
5. If you can't see the approach in 20 minutes, read the solution, understand the *pattern*, and re-solve from scratch the next day. Grinding a stuck problem for 2 hours is a bad trade at your timeline.
