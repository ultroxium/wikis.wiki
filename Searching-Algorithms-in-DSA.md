## What is Searching?

**Searching** is the process of finding a particular element or determining its presence in a data structure. It's fundamental to computer science and forms the basis for database operations, information retrieval, and problem-solving.

### Key Definitions

- **Search Space**: The collection of all possible solutions
- **Target/Key**: The element being searched for
- **Hit**: Successfully finding the target
- **Miss**: Target not found in the search space
- **Sequential Access**: Accessing elements one by one in order
- **Random Access**: Direct access to any element by index
- **Search Complexity**: Number of comparisons needed
- **Optimal Search**: Minimum possible comparisons
- **Interpolation**: Estimating position based on value
- **Heuristic Search**: Using domain knowledge to guide search

## Searching Algorithms Overview

```mermaid
graph TD
    A[Searching Algorithms] --> B[Linear Search]
    A --> C[Binary Search]
    A --> D[Jump Search]
    A --> E[Interpolation Search]
    A --> F[Exponential Search]
    A --> G[Ternary Search]
    A --> H[Hash-based Search]
    A --> I[Tree-based Search]
    A --> J[Graph Search]
    
    B --> B1[O(n) - Unsorted data]
    C --> C1[O(log n) - Sorted data]
    D --> D1[O(√n) - Sorted data]
    E --> E1[O(log log n) - Uniform distribution]
    H --> H1[O(1) average - Hash table]
    I --> I1[BST, B-Tree, Trie]
    J --> J1[BFS, DFS, A*]
```

## Complexity Comparison Table

| Algorithm | Best Case | Average Case | Worst Case | Space | Requires Sorted | Use Case |
|-----------|-----------|--------------|------------|-------|-----------------|----------|
| Linear Search | O(1) | O(n) | O(n) | O(1) | No | Small/Unsorted data |
| Binary Search | O(1) | O(log n) | O(log n) | O(1)* | Yes | Large sorted arrays |
| Jump Search | O(1) | O(√n) | O(√n) | O(1) | Yes | Large sorted arrays |
| Interpolation | O(1) | O(log log n) | O(n) | O(1) | Yes | Uniformly distributed |
| Exponential | O(1) | O(log n) | O(log n) | O(1) | Yes | Unbounded search |
| Ternary Search | O(1) | O(log₃ n) | O(log₃ n) | O(1)* | Yes | Unimodal functions |
| Hash Table | O(1) | O(1) | O(n) | O(n) | No | Fast lookups |
| BST | O(1) | O(log n) | O(n) | O(n) | No** | Dynamic data |

*O(log n) for recursive implementation  
**BST maintains sorted order internally

## Linear Search

**Definition**: Sequentially checks each element until target is found or list ends.

```mermaid
graph LR
    subgraph "Linear Search Process"
        A[Target: 7] --> B["[3,8,2,7,1,4]"]
        B --> C[Check 3 ≠ 7]
        C --> D[Check 8 ≠ 7]
        D --> E[Check 2 ≠ 7]
        E --> F[Check 7 = 7 ✓]
        F --> G[Found at index 3]
    end
```

```javascript
// Basic Linear Search
function linearSearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;  // Return index if found
        }
    }
    return -1;  // Not found
}

// Linear Search with Multiple Occurrences
function linearSearchAll(arr, target) {
    const indices = [];
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            indices.push(i);
        }
    }
    return indices;
}

// Sentinel Linear Search (Optimization)
function sentinelLinearSearch(arr, target) {
    const n = arr.length;
    const last = arr[n - 1];
    
    // Place target at end as sentinel
    arr[n - 1] = target;
    
    let i = 0;
    while (arr[i] !== target) {
        i++;
    }
    
    // Restore original value
    arr[n - 1] = last;
    
    // Check if found within bounds
    if (i < n - 1 || last === target) {
        return i;
    }
    return -1;
}

// Time: O(n), Space: O(1)
// Use when: Data is unsorted or small dataset
```

## Binary Search

**Definition**: Efficiently searches sorted array by repeatedly dividing search interval in half.

```mermaid
graph TD
    subgraph "Binary Search Tree Visualization"
        A["[1,3,5,7,9,11,13,15]<br/>Target: 7"] --> B[Mid = 7]
        B --> C{7 = 7?}
        C --> |Yes| D[Found!]
        
        E["Target: 5"] --> F[Mid = 7]
        F --> G{5 < 7?}
        G --> |Yes| H[Search Left: [1,3,5]]
        H --> I[Mid = 3]
        I --> J{5 > 3?}
        J --> |Yes| K[Search Right: [5]]
        K --> L[Found!]
    end
```

```javascript
// Iterative Binary Search
function binarySearch(arr, target) {
    let left = 0;
    let right = arr.length - 1;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] === target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return -1;
}

// Recursive Binary Search
function binarySearchRecursive(arr, target, left = 0, right = arr.length - 1) {
    if (left > right) return -1;
    
    const mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) return mid;
    
    if (arr[mid] < target) {
        return binarySearchRecursive(arr, target, mid + 1, right);
    } else {
        return binarySearchRecursive(arr, target, left, mid - 1);
    }
}

// Find First/Last Occurrence
function findFirst(arr, target) {
    let left = 0, right = arr.length - 1;
    let result = -1;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] === target) {
            result = mid;
            right = mid - 1;  // Continue searching left
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}

function findLast(arr, target) {
    let left = 0, right = arr.length - 1;
    let result = -1;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] === target) {
            result = mid;
            left = mid + 1;  // Continue searching right
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}

// Time: O(log n), Space: O(1) iterative, O(log n) recursive
```

## Binary Search Variants

### 1. Lower Bound / Upper Bound

```javascript
// Lower Bound: Smallest index where arr[i] >= target
function lowerBound(arr, target) {
    let left = 0, right = arr.length;
    
    while (left < right) {
        const mid = Math.floor((left + right) / 2);
        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    
    return left;
}

// Upper Bound: Smallest index where arr[i] > target
function upperBound(arr, target) {
    let left = 0, right = arr.length;
    
    while (left < right) {
        const mid = Math.floor((left + right) / 2);
        if (arr[mid] <= target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    
    return left;
}

// Count occurrences using bounds
function countOccurrences(arr, target) {
    const lower = lowerBound(arr, target);
    const upper = upperBound(arr, target);
    return upper - lower;
}
```

### 2. Search in Rotated Sorted Array

```mermaid
graph TD
    subgraph "Rotated Array Search"
        A["[4,5,6,7,0,1,2]<br/>Target: 0"] --> B[Mid = 7]
        B --> C{Which half is sorted?}
        C --> D[Left [4,5,6,7] is sorted]
        D --> E{Target in sorted half?}
        E --> |No| F[Search right half]
        F --> G[Found 0!]
    end
```

```javascript
function searchRotated(arr, target) {
    let left = 0, right = arr.length - 1;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] === target) return mid;
        
        // Check which half is sorted
        if (arr[left] <= arr[mid]) {
            // Left half is sorted
            if (target >= arr[left] && target < arr[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // Right half is sorted
            if (target > arr[mid] && target <= arr[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }
    
    return -1;
}

// Find rotation point
function findRotationPoint(arr) {
    let left = 0, right = arr.length - 1;
    
    // Array not rotated
    if (arr[left] <= arr[right]) return 0;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        // Check if mid is rotation point
        if (mid > 0 && arr[mid] < arr[mid - 1]) {
            return mid;
        }
        
        if (arr[mid] >= arr[left]) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return 0;
}
```

## Jump Search

**Definition**: Jumps ahead by fixed steps, then performs linear search in the block.

```mermaid
graph LR
    subgraph "Jump Search with step = √n"
        A["[0,1,2,3,4,5,6,7,8,9,10,11]<br/>Target: 8, Jump: 3"] 
        B[Jump to 3: val=3]
        C[Jump to 6: val=6]
        D[Jump to 9: val=9]
        E[9 > 8, Linear search 6-9]
        F[Found at index 8]
        
        A --> B --> C --> D --> E --> F
    end
```

```javascript
function jumpSearch(arr, target) {
    const n = arr.length;
    const step = Math.floor(Math.sqrt(n));
    let prev = 0;
    
    // Jump to find block where element may be present
    while (arr[Math.min(step, n) - 1] < target) {
        prev = step;
        step += Math.floor(Math.sqrt(n));
        if (prev >= n) {
            return -1;
        }
    }
    
    // Linear search in the identified block
    while (arr[prev] < target) {
        prev++;
        if (prev === Math.min(step, n)) {
            return -1;
        }
    }
    
    if (arr[prev] === target) {
        return prev;
    }
    
    return -1;
}

// Time: O(√n), Space: O(1)
// Optimal jump size: √n
// Better than linear, simpler than binary
```

## Interpolation Search

**Definition**: Improves binary search by estimating position based on value distribution.

```mermaid
graph TD
    subgraph "Interpolation Search"
        A["Uniform Distribution"] --> B[Estimate position]
        B --> C["pos = low + [(target - arr[low]) / (arr[high] - arr[low])] * (high - low)"]
        C --> D[Better than mid for uniform data]
        
        E[Example: Search 18 in 10,12,13,16,18,19,20,21]
        E --> F[Position estimate closer to actual]
        F --> G[Fewer comparisons than binary]
    end
```

```javascript
function interpolationSearch(arr, target) {
    let low = 0;
    let high = arr.length - 1;
    
    while (low <= high && target >= arr[low] && target <= arr[high]) {
        // If array has only one element
        if (low === high) {
            if (arr[low] === target) return low;
            return -1;
        }
        
        // Estimate position using interpolation formula
        const pos = low + Math.floor(
            ((target - arr[low]) / (arr[high] - arr[low])) * (high - low)
        );
        
        if (arr[pos] === target) {
            return pos;
        }
        
        if (arr[pos] < target) {
            low = pos + 1;
        } else {
            high = pos - 1;
        }
    }
    
    return -1;
}

// Time: O(log log n) average for uniform distribution
// O(n) worst case for skewed distribution
// Best for: Uniformly distributed sorted data
```

## Exponential Search

**Definition**: Finds range where element exists, then performs binary search in that range.

```mermaid
graph LR
    subgraph "Exponential Search Process"
        A[Start with bound=1] --> B[Check arr[1]]
        B --> C[Double bound: 2]
        C --> D[Check arr[2]]
        D --> E[Double bound: 4]
        E --> F[Check arr[4]]
        F --> G[Found range]
        G --> H[Binary search in range]
    end
```

```javascript
function exponentialSearch(arr, target) {
    const n = arr.length;
    
    // If target is at first position
    if (arr[0] === target) return 0;
    
    // Find range for binary search
    let bound = 1;
    while (bound < n && arr[bound] <= target) {
        bound *= 2;
    }
    
    // Perform binary search in the range
    return binarySearchRange(
        arr, 
        target, 
        bound / 2, 
        Math.min(bound, n - 1)
    );
}

function binarySearchRange(arr, target, left, right) {
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] === target) return mid;
        
        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}

// Time: O(log n), Space: O(1)
// Useful for unbounded/infinite arrays
// Better than binary search when target is near beginning
```

## Ternary Search

**Definition**: Divides array into three parts instead of two, comparing with two mid points.

```mermaid
graph TD
    subgraph "Ternary Search Division"
        A["[1,2,3,4,5,6,7,8,9]"] --> B[mid1 = 3, mid2 = 6]
        B --> C{Compare with target}
        C --> D[target < arr[mid1]: Search [1,2,3]]
        C --> E[target > arr[mid2]: Search [7,8,9]]
        C --> F[Between: Search [4,5,6]]
    end
```

```javascript
// Ternary Search for Sorted Array
function ternarySearch(arr, target, left = 0, right = arr.length - 1) {
    if (left > right) return -1;
    
    const mid1 = left + Math.floor((right - left) / 3);
    const mid2 = right - Math.floor((right - left) / 3);
    
    if (arr[mid1] === target) return mid1;
    if (arr[mid2] === target) return mid2;
    
    if (target < arr[mid1]) {
        return ternarySearch(arr, target, left, mid1 - 1);
    } else if (target > arr[mid2]) {
        return ternarySearch(arr, target, mid2 + 1, right);
    } else {
        return ternarySearch(arr, target, mid1 + 1, mid2 - 1);
    }
}

// Ternary Search for Unimodal Function (Find Maximum)
function ternarySearchMax(f, left, right, epsilon = 1e-9) {
    while (right - left > epsilon) {
        const mid1 = left + (right - left) / 3;
        const mid2 = right - (right - left) / 3;
        
        if (f(mid1) < f(mid2)) {
            left = mid1;
        } else {
            right = mid2;
        }
    }
    
    return (left + right) / 2;
}

// Time: O(log₃ n) ≈ O(log n)
// More comparisons per iteration than binary search
```

## Search in 2D Arrays

### 1. Search in Row-wise and Column-wise Sorted Matrix

```mermaid
graph TD
    subgraph "Matrix Search - Start from Top-Right"
        A["Matrix:<br/>1  4  7  11<br/>2  5  8  12<br/>3  6  9  16<br/>10 13 14 17"] 
        B[Start at 11]
        C[Target: 5]
        D[11 > 5, move left]
        E[7 > 5, move left]
        F[4 < 5, move down]
        G[5 = 5, Found!]
        
        A --> B --> C --> D --> E --> F --> G
    end
```

```javascript
function searchMatrix(matrix, target) {
    if (!matrix.length || !matrix[0].length) return false;
    
    let row = 0;
    let col = matrix[0].length - 1;
    
    while (row < matrix.length && col >= 0) {
        if (matrix[row][col] === target) {
            return true;
        } else if (matrix[row][col] > target) {
            col--;  // Move left
        } else {
            row++;  // Move down
        }
    }
    
    return false;
}

// Time: O(m + n), Space: O(1)
```

### 2. Binary Search in Fully Sorted Matrix

```javascript
function searchSortedMatrix(matrix, target) {
    if (!matrix.length || !matrix[0].length) return false;
    
    const m = matrix.length;
    const n = matrix[0].length;
    let left = 0;
    let right = m * n - 1;
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        const midVal = matrix[Math.floor(mid / n)][mid % n];
        
        if (midVal === target) {
            return true;
        } else if (midVal < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return false;
}

// Time: O(log(m*n)), Space: O(1)
```

## Hash-based Search

```mermaid
graph TD
    subgraph "Hash Table Search"
        A[Key: "apple"] --> B[Hash Function]
        B --> C[Index: 5]
        C --> D[Direct Access O(1)]
        
        E[Collision Handling]
        E --> F[Chaining]
        E --> G[Open Addressing]
    end
```

```javascript
class HashTable {
    constructor(size = 10) {
        this.size = size;
        this.table = new Array(size).fill(null).map(() => []);
    }
    
    hash(key) {
        let hash = 0;
        for (let char of key.toString()) {
            hash = (hash + char.charCodeAt(0)) % this.size;
        }
        return hash;
    }
    
    insert(key, value) {
        const index = this.hash(key);
        const bucket = this.table[index];
        
        const existing = bucket.find(item => item[0] === key);
        if (existing) {
            existing[1] = value;
        } else {
            bucket.push([key, value]);
        }
    }
    
    search(key) {
        const index = this.hash(key);
        const bucket = this.table[index];
        
        const item = bucket.find(item => item[0] === key);
        return item ? item[1] : null;
    }
    
    delete(key) {
        const index = this.hash(key);
        const bucket = this.table[index];
        
        const itemIndex = bucket.findIndex(item => item[0] === key);
        if (itemIndex !== -1) {
            bucket.splice(itemIndex, 1);
            return true;
        }
        return false;
    }
}

// Average Time: O(1), Worst: O(n)
// Space: O(n)
```

## Tree-based Search

### 1. Binary Search Tree

```mermaid
graph TD
    subgraph "BST Search"
        A[8] --> B[3]
        A --> C[10]
        B --> D[1]
        B --> E[6]
        C --> F[14]
        E --> G[4]
        E --> H[7]
        
        I[Search 6: 8→3→6 Found!]
    end
```

```javascript
class TreeNode {
    constructor(val) {
        this.val = val;
        this.left = null;
        this.right = null;
    }
}

function searchBST(root, target) {
    if (!root || root.val === target) {
        return root;
    }
    
    if (target < root.val) {
        return searchBST(root.left, target);
    } else {
        return searchBST(root.right, target);
    }
}

// Iterative BST Search
function searchBSTIterative(root, target) {
    while (root && root.val !== target) {
        root = target < root.val ? root.left : root.right;
    }
    return root;
}

// Time: O(log n) balanced, O(n) worst
// Space: O(1) iterative, O(h) recursive
```

### 2. Trie (Prefix Tree) Search

```javascript
class TrieNode {
    constructor() {
        this.children = {};
        this.isEndOfWord = false;
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode();
    }
    
    insert(word) {
        let node = this.root;
        for (let char of word) {
            if (!node.children[char]) {
                node.children[char] = new TrieNode();
            }
            node = node.children[char];
        }
        node.isEndOfWord = true;
    }
    
    search(word) {
        let node = this.root;
        for (let char of word) {
            if (!node.children[char]) {
                return false;
            }
            node = node.children[char];
        }
        return node.isEndOfWord;
    }
    
    startsWith(prefix) {
        let node = this.root;
        for (let char of prefix) {
            if (!node.children[char]) {
                return false;
            }
            node = node.children[char];
        }
        return true;
    }
}

// Time: O(m) where m is word length
// Space: O(ALPHABET_SIZE * m * n) worst case
```

## Advanced Search Patterns

### 1. Search for Peak Element

```javascript
// Find peak in array where arr[i] > neighbors
function findPeakElement(arr) {
    let left = 0, right = arr.length - 1;
    
    while (left < right) {
        const mid = Math.floor((left + right) / 2);
        
        if (arr[mid] > arr[mid + 1]) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    
    return left;
}

// Time: O(log n), Space: O(1)
```

### 2. Search in Infinite Array

```javascript
// Search in array of unknown size
function searchInfinite(arr, target) {
    // Find bounds first
    let left = 0, right = 1;
    
    while (arr[right] < target) {
        left = right;
        right *= 2;
    }
    
    // Binary search in found range
    return binarySearchRange(arr, target, left, right);
}
```

### 3. K-th Smallest/Largest Element

```javascript
// Quick Select Algorithm
function quickSelect(arr, k, left = 0, right = arr.length - 1) {
    if (left === right) return arr[left];
    
    const pivotIndex = partition(arr, left, right);
    
    if (k === pivotIndex) {
        return arr[k];
    } else if (k < pivotIndex) {
        return quickSelect(arr, k, left, pivotIndex - 1);
    } else {
        return quickSelect(arr, k, pivotIndex + 1, right);
    }
}

function partition(arr, left, right) {
    const pivot = arr[right];
    let i = left;
    
    for (let j = left; j < right; j++) {
        if (arr[j] <= pivot) {
            [arr[i], arr[j]] = [arr[j], arr[i]];
            i++;
        }
    }
    
    [arr[i], arr[right]] = [arr[right], arr[i]];
    return i;
}

// Average Time: O(n), Worst: O(n²)
```

## Search Space Reduction Patterns

```mermaid
flowchart TD
    A[Search Problem] --> B{Type?}
    B --> C[Sorted Array]
    C --> C1[Binary Search]
    B --> D[Answer Space]
    D --> D1[Binary Search on Answer]
    B --> E[Optimization]
    E --> E1[Ternary Search]
    B --> F[State Space]
    F --> F1[BFS/DFS]
    
    G[Example Problems]
    G --> H[Minimum in Rotated Array]
    G --> I[Square Root]
    G --> J[Capacity to Ship]
    G --> K[Koko Eating Bananas]
```

### Binary Search on Answer

```javascript
// Find minimum capacity to ship packages in D days
function shipWithinDays(weights, days) {
    let left = Math.max(...weights);
    let right = weights.reduce((a, b) => a + b, 0);
    
    while (left < right) {
        const mid = Math.floor((left + right) / 2);
        
        if (canShip(weights, days, mid)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    
    return left;
}

function canShip(weights, days, capacity) {
    let currentWeight = 0;
    let daysNeeded = 1;
    
    for (let weight of weights) {
        if (currentWeight + weight > capacity) {
            daysNeeded++;
            currentWeight = weight;
        } else {
            currentWeight += weight;
        }
    }
    
    return daysNeeded <= days;
}

// Square root using binary search
function sqrt(x) {
    if (x < 2) return x;
    
    let left = 2, right = Math.floor(x / 2);
    
    while (left <= right) {
        const mid = Math.floor((left + right) / 2);
        const square = mid * mid;
        
        if (square === x) return mid;
        
        if (square < x) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return right;
}
```

## String Searching Algorithms

### 1. KMP (Knuth-Morris-Pratt)

```javascript
function KMPSearch(text, pattern) {
    const m = pattern.length;
    const n = text.length;
    
    // Build LPS array
    const lps = buildLPS(pattern);
    const result = [];
    
    let i = 0, j = 0;
    while (i < n) {
        if (pattern[j] === text[i]) {
            i++;
            j++;
        }
        
        if (j === m) {
            result.push(i - j);
            j = lps[j - 1];
        } else if (i < n && pattern[j] !== text[i]) {
            if (j !== 0) {
                j = lps[j - 1];
            } else {
                i++;
            }
        }
    }
    
    return result;
}

function buildLPS(pattern) {
    const m = pattern.length;
    const lps = new Array(m).fill(0);
    let len = 0;
    let i = 1;
    
    while (i < m) {
        if (pattern[i] === pattern[len]) {
            len++;
            lps[i] = len;
            i++;
        } else {
            if (len !== 0) {
                len = lps[len - 1];
            } else {
                lps[i] = 0;
                i++;
            }
        }
    }
    
    return lps;
}

// Time: O(n + m), Space: O(m)
```

### 2. Rabin-Karp (Rolling Hash)

```javascript
function rabinKarp(text, pattern) {
    const d = 256;  // Number of characters
    const q = 101;  // Prime number
    const m = pattern.length;
    const n = text.length;
    let patternHash = 0;
    let textHash = 0;
    let h = 1;
    const result = [];
    
    // Calculate h = d^(m-1) % q
    for (let i = 0; i < m - 1; i++) {
        h = (h * d) % q;
    }
    
    // Calculate initial hash values
    for (let i = 0; i < m; i++) {
        patternHash = (d * patternHash + pattern.charCodeAt(i)) % q;
        textHash = (d * textHash + text.charCodeAt(i)) % q;
    }
    
    // Slide pattern over text
    for (let i = 0; i <= n - m; i++) {
        if (patternHash === textHash) {
            // Check characters one by one
            let j;
            for (j = 0; j < m; j++) {
                if (text[i + j] !== pattern[j]) break;
            }
            if (j === m) result.push(i);
        }
        
        // Calculate hash for next window
        if (i < n - m) {
            textHash = (d * (textHash - text.charCodeAt(i) * h) + 
                       text.charCodeAt(i + m)) % q;
            if (textHash < 0) textHash += q;
        }
    }
    
    return result;
}

// Average Time: O(n + m), Worst: O(nm)
```

## Search Algorithm Selection Guide

```mermaid
flowchart TD
    A[Choose Search Algorithm] --> B{Data Structure?}
    
    B --> C[Array]
    C --> D{Sorted?}
    D -->|Yes| E{Size?}
    D -->|No| F[Linear Search]
    
    E -->|Small| G[Binary Search]
    E -->|Large| H{Distribution?}
    H -->|Uniform| I[Interpolation Search]
    H -->|Unknown| J[Binary Search]
    
    B --> K[Tree]
    K --> L{Type?}
    L -->|BST| M[Tree Search]
    L -->|Trie| N[Prefix Search]
    
    B --> O[Hash Table]
    O --> P[Hash Search O(1)]
    
    B --> Q[Graph]
    Q --> R{Weighted?}
    R -->|Yes| S[Dijkstra/A*]
    R -->|No| T[BFS/DFS]
```

## Performance Comparison

```mermaid
graph LR
    subgraph "Search Time Complexity"
        A[n=1000] --> B[Linear: 1000]
        A --> C[Binary: 10]
        A --> D[Hash: 1]
        
        E[n=1,000,000] --> F[Linear: 1,000,000]
        E --> G[Binary: 20]
        E --> H[Hash: 1]
        
        I[n=1,000,000,000] --> J[Linear: 1,000,000,000]
        I --> K[Binary: 30]
        I --> L[Hash: 1]
    end
```

## Common Interview Problems

```mermaid
mindmap
  root((Search Problems))
    Basic
      Linear Search
      Binary Search
      First/Last Position
    Modified Binary
      Rotated Array
      Peak Element
      Search Insert Position
      H-Index
    2D Search
      Matrix Search
      Search 2D Matrix II
      Kth Smallest in Matrix
    Answer Space
      Sqrt(x)
      Koko Bananas
      Capacity to Ship
      Minimum Days
    Multiple Arrays
      Median of Two Arrays
      K-th Element
      4Sum
    String Search
      strStr()
      Repeated DNA
      Longest Substring
```
---