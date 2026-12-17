# LeetCode 1480 – Running Sum of 1D Array

![Language](https://img.shields.io/badge/Language-Java-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Topic](https://img.shields.io/badge/Topic-Array-blue)

---

## 📌 Problem Description

Given an array of integers `nums`, calculate the running sum of the array.

The running sum at index `i` is calculated by adding all the elements from index `0` to index `i`.

### Example

**Input:**
```text
nums = [1, 2, 3, 4]
```

**Output:**
```text
[1, 3, 6, 10]
```

**Explanation:**

- Index 0: 1
- Index 1: 1 + 2 = 3
- Index 2: 1 + 2 + 3 = 6
- Index 3: 1 + 2 + 3 + 4 = 10

---

## 💡 Approach – In-place Array Update

We can solve this problem using a single loop without creating an additional array.

1. Start the loop from index `1`.
2. Add the previous element to the current element.
3. Update the current element with the calculated sum.
4. Continue until the end of the array.
5. Return the modified array.

**Key Idea:** The previous element already stores the running sum.

---

## 💻 Java Solution

```java
class Solution {
    public int[] runningSum(int[] nums) {
        int n = nums.length;

        for (int i = 1; i < n; i++) {
            nums[i] = nums[i] + nums[i - 1];
        }

        return nums;
    }
}
```

---

## 🔍 Detailed Dry Run

**Input:** `[1, 2, 3, 4]`

| Step | i | Calculation | Updated Array |
|---|---|---|---|
| Initial | - | - | [1, 2, 3, 4] |
| 1 | 1 | 2 + 1 = 3 | [1, 3, 3, 4] |
| 2 | 2 | 3 + 3 = 6 | [1, 3, 6, 4] |
| 3 | 3 | 4 + 6 = 10 | [1, 3, 6, 10] |

**Final Output:** `[1, 3, 6, 10]`

---

## ⏱️ Complexity Analysis

### Time Complexity: O(n)

- We traverse the array only once.
- Each iteration performs a constant-time addition.
- Therefore, time complexity is O(n).

### Auxiliary Space Complexity: O(1)

- We modify the original array.
- We do not create another array.
- Therefore, auxiliary space complexity is O(1).

---

## 📚 What I Learned

- How to calculate a running sum.
- How to use the previous element to calculate the current sum.
- How to update an array in-place.
- How to solve an array problem using a single loop.

---

## 🏷️ Problem Details

| Detail | Information |
|---|---|
| LeetCode Number | 1480 |
| Problem Name | Running Sum of 1D Array |
| Difficulty | Easy |
| Topic | Array |
| Language | Java |
| Approach | In-place Update |

---

**Day 1 – Consistency is the key to improvement!** 🚀
