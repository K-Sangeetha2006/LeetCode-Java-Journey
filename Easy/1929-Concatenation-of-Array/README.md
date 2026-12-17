# LeetCode 1929 – Concatenation of Array

![Language](https://img.shields.io/badge/Language-Java-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Topic](https://img.shields.io/badge/Topic-Array-blue)

---

## 📌 Problem Description

Given an integer array `nums` of length `n`, create an array `ans` of length `2n` where:

- `ans[i] == nums[i]`
- `ans[i + n] == nums[i]`

In simple words, concatenate the array with itself and return the resulting array.

## 📝 Example

**Input:**
```text
nums = [1, 2, 1]
```

**Output:**
```text
[1, 2, 1, 1, 2, 1]
```

**Explanation:**

The original array is `[1, 2, 1]`.

Concatenating it with itself gives `[1, 2, 1, 1, 2, 1]`.

---

## 💡 Approach – Array Traversal

1. Create a new array `ans` of size `2 * nums.length`.
2. Iterate through the original array using a loop.
3. Copy each element into `ans[i]`.
4. Copy the same element into `ans[i + nums.length]`.
5. Return the new array.

**Key Idea:** Store each element twice in the result array, once in the first half and once in the second half.

---

## 🔍 Detailed Dry Run

**Input:** `[1, 2, 1]`

`nums.length = 3`

`ans.length = 2 × 3 = 6`

| i | nums[i] | ans[i] | ans[i + 3] | Result Array |
|---|---:|---:|---:|---|
| 0 | 1 | 1 | 1 | [1, 0, 0, 1, 0, 0] |
| 1 | 2 | 2 | 2 | [1, 2, 0, 1, 2, 0] |
| 2 | 1 | 1 | 1 | [1, 2, 1, 1, 2, 1] |

**Final Output:** `[1, 2, 1, 1, 2, 1]`

---

## ⏱️ Complexity Analysis

### Time Complexity: O(n)

- We traverse the original array once.
- Each iteration performs two assignments.
- Therefore, time complexity is O(n).

### Auxiliary Space Complexity: O(n)

- We create a new array of size `2n`.
- Therefore, the additional space required is O(n).

---

## 📚 What I Learned

- How to create a new array dynamically.
- How to access array elements using indices.
- How to concatenate an array with itself.
- How to use array length in index calculations.

---

## 🏷️ Problem Details

| Detail | Information |
|---|---|
| LeetCode Number | 1929 |
| Problem Name | Concatenation of Array |
| Difficulty | Easy |
| Topic | Array |
| Language | Java |
| Approach | Array Traversal |

**Day 1 – Problem 3/4** 🚀
