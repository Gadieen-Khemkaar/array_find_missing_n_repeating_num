# Find Missing and Repeated Values

## Problem Statement

Given an `n x n` grid containing integers from `1` to `n²`, exactly one number is **repeated twice** and exactly one number is **missing**.
The task is to return the repeated number and the missing number.

---

## Approach

### 1. **Understanding the Problem**

* The grid contains all numbers from `1` to `n²`.
* One number appears twice (**repeated**).
* One number does not appear at all (**missing**).

Example:

```
Input:
grid = [
    [1, 3],
    [2, 2]
]

Output:
[2, 4]
Explanation:
- 2 appears twice.
- 4 is missing.
```

---

### 2. **Algorithm**

1. **Initialization**

   * Calculate the total number of elements: `total = n * n`.
   * Create a `vis` (visited) array of size `total + 1` to track occurrences.
   * Variables `repeated` and `missing` to store results.

2. **Iterate Over Grid**

   * For each element:

     * If it has been seen before, mark it as the `repeated` number.
     * Otherwise, mark it as visited in `vis`.

3. **Find the Missing Number**

   * Traverse `vis` from `1` to `total`.
   * The index with value `0` is the missing number.

4. **Return Result**

   * Return `{repeated, missing}`.

---

### 3. **Complexity Analysis**

* **Time Complexity:** O(n²) — we visit each grid element once.
* **Space Complexity:** O(n²) — extra space for `vis` array.

---

### 4. **Code Implementation**

```cpp
class Solution {
public:
    vector<int> findMissingAndRepeatedValues(vector<vector<int>>& grid) {
        int n = grid.size();
        int total = n * n;
        
        vector<int> vis(total + 1, 0);
        int repeated = -1, missing = -1;

        // Identify repeated number
        for (auto &row : grid) {
            for (int val : row) {
                if (vis[val] == 1) {
                    repeated = val;
                }
                vis[val] = 1;
            }
        }

        // Identify missing number
        for (int i = 1; i <= total; i++) {
            if (vis[i] == 0) {
                missing = i;
                break;
            }
        }

        return {repeated, missing};
    }
};
```

---

### 5. **Example Run**

#### Input:

```cpp
grid = [
    [1, 3],
    [2, 2]
]
```

#### Output:

```cpp
[2, 4]
```

**Explanation:**

* 2 appears twice in the grid.
* 4 is missing from the sequence 1..4.



