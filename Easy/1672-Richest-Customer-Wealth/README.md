# LeetCode 1672 – Richest Customer Wealth

![Language](https://img.shields.io/badge/Language-Java-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Topic](https://img.shields.io/badge/Topic-2D_Array-blue)

---

## 📌 Problem Description

You are given an `m x n` integer grid `accounts`, where `accounts[i][j]` represents the amount of money the i-th customer has in the j-th bank.

A customer's wealth is the total amount of money they have in all their bank accounts.

Return the wealth of the richest customer.

## 📝 Example

**Input:**
```text
accounts = [[1,2,3],[3,2,1]]
```

**Output:**
```text
6
```

**Explanation:**

- Customer 1: 1 + 2 + 3 = 6
- Customer 2: 3 + 2 + 1 = 6

The maximum wealth is 6.

---

## 💡 Approach – Nested Loops

1. Initialize `maxwealth = 0`.
2. Use an outer loop to iterate through each customer.
3. Initialize `sum = 0` for every customer.
4. Use an inner loop to calculate the total wealth of that customer.
5. Use `Math.max()` to update the maximum wealth.
6. Return `maxwealth`.

**Key Idea:** Calculate each customer's total wealth and find the maximum value.

---

## 🔍 Detailed Dry Run

**Input:** `[[1,2,3],[3,2,1]]`

**Initial:** `maxwealth = 0`

**Customer 1:**

| j | Calculation | sum | maxwealth |
|---|---|---:|---:|
| 0 | 0 + 1 | 1 | 1 |
| 1 | 1 + 2 | 3 | 3 |
| 2 | 3 + 3 | 6 | 6 |

**Customer 2:**

| j | Calculation | sum | maxwealth |
|---|---|---:|---:|
| 0 | 0 + 3 | 3 | 6 |
| 1 | 3 + 2 | 5 | 6 |
| 2 | 5 + 1 | 6 | 6 |

**Final Output:** `6`

---

## ⏱️ Complexity Analysis

### Time Complexity: O(m × n)

- Outer loop iterates through `m` customers.
- Inner loop iterates through `n` bank accounts.
- Therefore, time complexity is O(m × n).

### Auxiliary Space Complexity: O(1)

- Only two variables, `sum` and `maxwealth`, are used.
- No additional array is created.

---

## 📚 What I Learned

- How to work with 2D arrays.
- How to use nested loops.
- How to calculate the sum of each row.
- How to use `Math.max()` to find the maximum value.

---

## 🏷️ Problem Details

| Detail | Information |
|---|---|
| LeetCode Number | 1672 |
| Problem Name | Richest Customer Wealth |
| Difficulty | Easy |
| Topic | 2D Array |
| Language | Java |
| Approach | Nested Loops |

**Day 1 – Problem 2/4** 🚀
