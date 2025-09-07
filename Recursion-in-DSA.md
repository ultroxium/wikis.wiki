# Recursion in DSA - Complete Guide

## What is Recursion?
**Recursion** is a programming technique where a function calls itself directly or indirectly to solve a problem by breaking it down into smaller, similar subproblems.

### Key Definitions
- **Recursive Function**: A function that calls itself during its execution
- **Base Case**: The condition that stops the recursion (prevents infinite calls)
- **Recursive Case**: The part where the function calls itself with modified parameters
- **Call Stack**: Memory structure that stores information about active function calls
- **Stack Frame**: A single unit in the call stack containing function's local variables and return address
- **Tail Recursion**: When the recursive call is the last operation in the function
- **Head Recursion**: When the recursive call is the first operation in the function
- **Tree Recursion**: When a function makes multiple recursive calls

## Anatomy of Recursion
```mermaid
graph TD
    A[Recursive Function] --> B[Base Case]
    A --> C[Recursive Case]
    B --> D[Return without calling itself]
    C --> E[Process]
    E --> F[Call itself with smaller input]
    F --> G[Combine results]
    
    style B fill:#90EE90
    style C fill:#FFB6C1
````

## How Recursion Works

```mermaid
graph TD
    subgraph "Call Stack Visualization - factorial(4)"
        A["factorial(4)"] --> B["4 * factorial(3)"]
        B --> C["4 * 3 * factorial(2)"]
        C --> D["4 * 3 * 2 * factorial(1)"]
        D --> E["4 * 3 * 2 * 1"]
        E --> F["4 * 3 * 2"]
        F --> G["4 * 6"]
        G --> H[24]
    end
    
    subgraph "Stack Frames"
        S1["f(4): waiting"]
        S2["f(3): waiting"]
        S3["f(2): waiting"]
        S4["f(1): returns 1"]
    end
```

## Basic Recursive Patterns

### 1. Linear Recursion

**Definition**: Makes exactly one recursive call

```javascript
// Factorial - Classic Linear Recursion
function factorial(n) {
    // Base case
    if (n <= 1) return 1;
    
    // Recursive case
    return n * factorial(n - 1);
}

// Execution trace for factorial(5):
// factorial(5) = 5 * factorial(4)
// factorial(4) = 4 * factorial(3)
// factorial(3) = 3 * factorial(2)
// factorial(2) = 2 * factorial(1)
// factorial(1) = 1 (base case)
// Returns: 1 → 2 → 6 → 24 → 120
```

### 2. Binary Recursion

**Definition**: Makes two recursive calls

```javascript
// Fibonacci - Binary Recursion
function fibonacci(n) {
    // Base cases
    if (n <= 1) return n;
    
    // Two recursive calls
    return fibonacci(n - 1) + fibonacci(n - 2);
}

// Tree structure for fibonacci(5):
//           fib(5)
//          /      \
//      fib(4)      fib(3)
//      /    \      /    \
//   fib(3) fib(2) fib(2) fib(1)
//   /   \
// fib(2) fib(1)
```

### 3. Multiple Recursion

**Definition**: Makes more than two recursive calls

```javascript
// Generate all permutations
function permutations(arr, start = 0, result = []) {
    if (start === arr.length - 1) {
        result.push([...arr]);
        return;
    }
    
    for (let i = start; i < arr.length; i++) {
        [arr[start], arr[i]] = [arr[i], arr[start]];
        permutations(arr, start + 1, result);
        [arr[start], arr[i]] = [arr[i], arr[start]]; // backtrack
    }
    
    return result;
}
```

## Types of Recursion

```mermaid
graph TD
    A[Recursion Types] --> B[Direct Recursion]
    A --> C[Indirect Recursion]
    A --> D[Tail Recursion]
    A --> E[Head Recursion]
    A --> F[Tree Recursion]
    A --> G[Nested Recursion]
    
    B --> B1[Function calls itself]
    C --> C1[A calls B, B calls A]
    D --> D1[Recursive call is last]
    E --> E1[Recursive call is first]
    F --> F1[Multiple recursive calls]
    G --> G1[Recursive call in argument]
```

### Tail Recursion

**Definition**: The recursive call is the last operation performed

```javascript
// Tail Recursive - Can be optimized by compiler
function factorialTail(n, accumulator = 1) {
    if (n <= 1) return accumulator;
    return factorialTail(n - 1, n * accumulator);  // Last operation
}

// Non-Tail Recursive
function factorialNonTail(n) {
    if (n <= 1) return 1;
    return n * factorialNonTail(n - 1);  // Multiplication after recursive call
}
```

### Head Recursion

**Definition**: The recursive call is the first operation performed

```javascript
// Head Recursion - Print numbers in reverse
function printReverse(n) {
    if (n <= 0) return;
    
    printReverse(n - 1);  // First operation (head recursion)
    console.log(n);       // Processing after recursive call
}
// printReverse(5) outputs: 1, 2, 3, 4, 5
```

### Indirect Recursion

**Definition**: Functions call each other in a circular manner

```javascript
function isEven(n) {
    if (n === 0) return true;
    return isOdd(n - 1);
}

function isOdd(n) {
    if (n === 0) return false;
    return isEven(n - 1);
}
```

## Recursion vs Iteration

```mermaid
graph TD
    subgraph "Recursion"
        R1[Pros]
        R2[✓ Elegant & Clean<br/>✓ Natural for trees<br/>✓ Divide & Conquer<br/>✓ Backtracking]
        R3[Cons]
        R4[✗ Stack overflow risk<br/>✗ More memory<br/>✗ Function call overhead<br/>✗ Harder to debug]
    end
    
    subgraph "Iteration"
        I1[Pros]
        I2[✓ Memory efficient<br/>✓ Faster execution<br/>✓ No stack overflow<br/>✓ Easy to debug]
        I3[Cons]
        I4[✗ Complex for trees<br/>✗ Harder for backtracking<br/>✗ Less intuitive<br/>✗ More code]
    end
    
    R1 --> R2
    R3 --> R4
    I1 --> I2
    I3 --> I4
```

## Common Recursive Algorithms

### 1. Tree Traversal

```mermaid
graph TD
    subgraph "Binary Tree"
        A[1] --> B[2]
        A --> C[3]
        B --> D[4]
        B --> E[5]
        C --> F[6]
        C --> G[7]
    end
    
    subgraph "Traversal Orders"
        Pre[Preorder: 1,2,4,5,3,6,7]
        In[Inorder: 4,2,5,1,6,3,7]
        Post[Postorder: 4,5,2,6,7,3,1]
    end
```

```javascript
class TreeNode {
    constructor(val, left = null, right = null) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}

// Preorder: Root → Left → Right
function preorder(root, result = []) {
    if (!root) return result;
    
    result.push(root.val);        // Process root
    preorder(root.left, result);  // Traverse left
    preorder(root.right, result); // Traverse right
    
    return result;
}

// Inorder: Left → Root → Right
function inorder(root, result = []) {
    if (!root) return result;
    
    inorder(root.left, result);   // Traverse left
    result.push(root.val);        // Process root
    inorder(root.right, result);  // Traverse right
    
    return result;
}

// Postorder: Left → Right → Root
function postorder(root, result = []) {
    if (!root) return result;
    
    postorder(root.left, result);  // Traverse left
    postorder(root.right, result); // Traverse right
    result.push(root.val);         // Process root
    
    return result;
}
```

### 2. Divide and Conquer

```mermaid
graph TD
    subgraph "Merge Sort Recursion Tree"
        A[38,27,43,3,9,82,10]
        B[38,27,43,3]
        C[9,82,10]
        D[38,27]
        E[43,3]
        F[9,82]
        G[10]
        H[38]
        I[27]
        J[43]
        K[3]
        L[9]
        M[82]
        
        A --> B
        A --> C
        B --> D
        B --> E
        C --> F
        C --> G
        D --> H
        D --> I
        E --> J
        E --> K
        F --> L
        F --> M
    end
```

```javascript
// Merge Sort - Divide and Conquer
function mergeSort(arr) {
    // Base case
    if (arr.length <= 1) return arr;
    
    // Divide
    const mid = Math.floor(arr.length / 2);
    const left = arr.slice(0, mid);
    const right = arr.slice(mid);
    
    // Conquer (recursive calls)
    const sortedLeft = mergeSort(left);
    const sortedRight = mergeSort(right);
    
    // Combine
    return merge(sortedLeft, sortedRight);
}

function merge(left, right) {
    const result = [];
    let i = 0, j = 0;
    
    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i++]);
        } else {
            result.push(right[j++]);
        }
    }
    
    return result.concat(left.slice(i)).concat(right.slice(j));
}

// Binary Search - Divide and Conquer
function binarySearch(arr, target, left = 0, right = arr.length - 1) {
    // Base case - not found
    if (left > right) return -1;
    
    const mid = Math.floor((left + right) / 2);
    
    // Base case - found
    if (arr[mid] === target) return mid;
    
    // Recursive cases
    if (arr[mid] > target) {
        return binarySearch(arr, target, left, mid - 1);
    } else {
        return binarySearch(arr, target, mid + 1, right);
    }
}
```

### 3. Backtracking

```mermaid
graph TD
    subgraph "N-Queens Backtracking"
        A[Place Queen] --> B{Safe?}
        B -->|Yes| C[Move to next row]
        B -->|No| D[Try next column]
        C --> E{All placed?}
        E -->|Yes| F[Solution found]
        E -->|No| G[Continue placing]
        D --> H{More columns?}
        H -->|Yes| A
        H -->|No| I[Backtrack]
        I --> J[Remove queen]
        J --> K[Try different position]
    end
```

```javascript
// N-Queens Problem
function solveNQueens(n) {
    const board = Array(n).fill().map(() => Array(n).fill('.'));
    const solutions = [];
    
    function isSafe(row, col) {
        // Check column
        for (let i = 0; i < row; i++) {
            if (board[i][col] === 'Q') return false;
        }
        
        // Check diagonal (top-left)
        for (let i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j] === 'Q') return false;
        }
        
        // Check diagonal (top-right)
        for (let i = row - 1, j = col + 1; i >= 0 && j < n; i--, j++) {
            if (board[i][j] === 'Q') return false;
        }
        
        return true;
    }
    
    function backtrack(row) {
        // Base case - all queens placed
        if (row === n) {
            solutions.push(board.map(r => r.join('')));
            return;
        }
        
        // Try placing queen in each column
        for (let col = 0; col < n; col++) {
            if (isSafe(row, col)) {
                board[row][col] = 'Q';      // Place queen
                backtrack(row + 1);         // Recurse
                board[row][col] = '.';      // Backtrack (remove queen)
            }
        }
    }
    
    backtrack(0);
    return solutions;
}

// Sudoku Solver
function solveSudoku(board) {
    function isValid(row, col, num) {
        // Check row
        for (let x = 0; x < 9; x++) {
            if (board[row][x] === num) return false;
        }
        
        // Check column
        for (let x = 0; x < 9; x++) {
            if (board[x][col] === num) return false;
        }
        
        // Check 3x3 box
        let startRow = row - row % 3;
        let startCol = col - col % 3;
        for (let i = 0; i < 3; i++) {
            for (let j = 0; j < 3; j++) {
                if (board[i + startRow][j + startCol] === num) return false;
            }
        }
        
        return true;
    }
    
    function solve() {
        for (let row = 0; row < 9; row++) {
            for (let col = 0; col < 9; col++) {
                if (board[row][col] === '.') {
                    for (let num = '1'; num <= '9'; num++) {
                        if (isValid(row, col, num)) {
                            board[row][col] = num;
                            
                            if (solve()) return true;
                            
                            board[row][col] = '.';  // Backtrack
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
    
    solve();
    return board;
}
```

### 4. Dynamic Programming with Recursion

```mermaid
graph TD
    subgraph "Fibonacci with Memoization"
        A["fib(5)"] --> B[Check memo]
        B --> C{Exists?}
        C -->|Yes| D[Return memo value]
        C -->|No| E[Calculate]
        E --> F[Store in memo]
        F --> G[Return value]
    end
```

```javascript
// Memoization - Top-down DP
function fibonacciMemo(n, memo = {}) {
    // Check memo
    if (n in memo) return memo[n];
    
    // Base cases
    if (n <= 1) return n;
    
    // Calculate and store
    memo[n] = fibonacciMemo(n - 1, memo) + fibonacciMemo(n - 2, memo);
    return memo[n];
}

// Longest Common Subsequence
function lcs(text1, text2, i = 0, j = 0, memo = {}) {
    const key = `${i},${j}`;
    
    // Check memo
    if (key in memo) return memo[key];
    
    // Base case
    if (i >= text1.length || j >= text2.length) return 0;
    
    // If characters match
    if (text1[i] === text2[j]) {
        memo[key] = 1 + lcs(text1, text2, i + 1, j + 1, memo);
    } else {
        // Try both options
        memo[key] = Math.max(
            lcs(text1, text2, i + 1, j, memo),
            lcs(text1, text2, i, j + 1, memo)
        );
    }
    
    return memo[key];
}
```

## Recursion Optimization Techniques

```mermaid
graph TD
    A[Optimization] --> B[Memoization]
    A --> C[Tail Call Optimization]
    A --> D[Iteration Conversion]
    A --> E[Bottom-up DP]
    
    B --> B1[Cache results<br/>Avoid recalculation]
    C --> C1[Compiler optimization<br/>Constant space]
    D --> D1[Use stack/queue<br/>Explicit control]
    E --> E1[Tabulation<br/>Build from base]
```

### Converting Recursion to Iteration

```javascript
// Recursive Factorial
function factorialRecursive(n) {
    if (n <= 1) return 1;
    return n * factorialRecursive(n - 1);
}

// Iterative Factorial
function factorialIterative(n) {
    let result = 1;
    for (let i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}

// Recursive Tree Traversal
function inorderRecursive(root) {
    if (!root) return [];
    return [
        ...inorderRecursive(root.left),
        root.val,
        ...inorderRecursive(root.right)
    ];
}

// Iterative Tree Traversal using Stack
function inorderIterative(root) {
    const result = [];
    const stack = [];
    let current = root;
    
    while (current || stack.length) {
        while (current) {
            stack.push(current);
            current = current.left;
        }
        current = stack.pop();
        result.push(current.val);
        current = current.right;
    }
    
    return result;
}
```

## Common Recursive Patterns

```mermaid
mindmap
  root((Recursive Patterns))
    Linear
      Factorial
      Power
      Array Sum
      List Traversal
    Binary
      Fibonacci
      Tree Height
      Binary Search
    Multiple
      Permutations
      Combinations
      Subsets
    Backtracking
      N-Queens
      Sudoku
      Maze Solving
      Graph Coloring
    Divide & Conquer
      Merge Sort
      Quick Sort
      Closest Pair
      Strassen's
    DP Problems
      Knapsack
      LCS
      Edit Distance
      Coin Change
```

## Recursion Tree Analysis

```mermaid
graph TD
    subgraph "Time Complexity Analysis"
        A["T(n) = 2T(n/2) + O(n)"]
        B["Level 0: n work"]
        C["Level 1: n/2 + n/2 = n work"]
        D["Level 2: n/4 + n/4 + n/4 + n/4 = n work"]
        E["log n levels total"]
        F["Total: O(n log n)"]
    end
```

### Master Theorem

**Definition**: Method for analyzing divide-and-conquer recurrences

For recurrence: **T(n) = aT(n/b) + f(n)**

* **a**: Number of subproblems
* **b**: Factor by which problem size is reduced
* **f(n)**: Work done outside recursive calls

```javascript
// Example: Binary Search
// T(n) = T(n/2) + O(1)
// a = 1, b = 2, f(n) = O(1)
// Result: O(log n)

// Example: Merge Sort
// T(n) = 2T(n/2) + O(n)
// a = 2, b = 2, f(n) = O(n)
// Result: O(n log n)

// Example: Naive Fibonacci
// T(n) = T(n-1) + T(n-2) + O(1)
// Result: O(2^n) - exponential
```

## Stack Overflow and Prevention

```mermaid
graph TD
    A[Stack Overflow Causes] --> B[Deep Recursion]
    A --> C[No Base Case]
    A --> D[Large Input]
    
    E[Prevention] --> F[Tail Recursion]
    E --> G[Iteration]
    E --> H[Increase Stack Size]
    E --> I[Memoization]
```

```javascript
// Stack Overflow Example
function badRecursion(n) {
    return badRecursion(n + 1);  // No base case!
}

// Maximum Call Stack Size Check
function maxCallStackSize() {
    let count = 0;
    try {
        function recurse() {
            count++;
            recurse();
        }
        recurse();
    } catch(e) {
        console.log(`Maximum call stack size: ${count}`);
    }
}

// Safe Version with Limit
function safeRecursion(n, limit = 10000) {
    if (n <= 0 || limit <= 0) return;
    return safeRecursion(n - 1, limit - 1);
}
```

## Advanced Recursive Problems

### 1. Generate Parentheses

```javascript
function generateParenthesis(n) {
    const result = [];
    
    function backtrack(current, open, close) {
        // Base case
        if (current.length === 2 * n) {
            result.push(current);
            return;
        }
        
        // Add opening parenthesis
        if (open < n) {
            backtrack(current + '(', open + 1, close);
        }
        
        // Add closing parenthesis
        if (close < open) {
            backtrack(current + ')', open, close + 1);
        }
    }
    
    backtrack('', 0, 0);
    return result;
}
```

### 2. Tower of Hanoi

```javascript
function towerOfHanoi(n, source, auxiliary, destination) {
    if (n === 1) {
        console.log(`Move disk 1 from ${source} to ${destination}`);
        return;
    }
    
    // Move n-1 disks from source to auxiliary
    towerOfHanoi(n - 1, source, destination, auxiliary);
    
    // Move largest disk from source to destination
    console.log(`Move disk ${n} from ${source} to ${destination}`);
    
    // Move n-1 disks from auxiliary to destination
    towerOfHanoi(n - 1, auxiliary, source, destination);
}
```

### 3. Word Break

```javascript
function wordBreak(s, wordDict, start = 0, memo = {}) {
    if (start in memo) return memo[start];
    if (start === s.length) return true;
    
    for (let end = start + 1; end <= s.length; end++) {
        const word = s.substring(start, end);
        if (wordDict.includes(word) && wordBreak(s, wordDict, end, memo)) {
            memo[start] = true;
            return true;
        }
    }
    
    memo[start] = false;
    return false;
}
```

## Problem-Solving Strategy

```mermaid
flowchart TD
    A[Recursion Problem] --> B{Identify Pattern}
    B --> C[Base Case]
    C --> C1[What stops recursion?]
    B --> D[Recursive Case]
    D --> D1[How to reduce problem?]
    B --> E[Return Value]
    E --> E1[What to return?]
    
    F[Optimization Needed?] --> G{Time Complexity}
    G -->|Exponential| H[Add Memoization]
    G -->|Stack Overflow| I[Convert to Iteration]
    G -->|Repeated Work| J[Dynamic Programming]
```

## Common Pitfalls and Solutions

| Pitfall                | Example                   | Solution                        |
| ---------------------- | ------------------------- | ------------------------------- |
| Missing Base Case      | f(n) = f(n-1)             | Always define when to stop      |
| Wrong Base Case        | if (n == 1) for n=0       | Consider all edge cases         |
| Infinite Recursion     | Not reducing problem size | Ensure progress toward base     |
| Stack Overflow         | Deep recursion            | Use iteration or tail recursion |
| Exponential Time       | Naive Fibonacci           | Add memoization                 |
| Modifying Shared State | Global variables          | Pass state as parameters        |
