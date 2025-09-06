An array is a linear data structure that stores elements of the same type in contiguous memory locations. Elements can be accessed directly using their index.

## Memory Representation

```mermaid
graph LR
    subgraph "Array in Memory"
        A[Index 0<br/>Address: 1000<br/>Value: 10] 
        B[Index 1<br/>Address: 1004<br/>Value: 20]
        C[Index 2<br/>Address: 1008<br/>Value: 30]
        D[Index 3<br/>Address: 1012<br/>Value: 40]
        E[Index 4<br/>Address: 1016<br/>Value: 50]
        
        A --> B --> C --> D --> E
    end
    
    F[Base Address: 1000] --> A
    G["Element Address = Base + (Index × Size)"] 
```

## Array Types

```mermaid
graph TD
    A[Array Types] --> B["Static Array"]
    A --> C["Dynamic Array"]
    A --> D["Multi-dimensional"]
    
    B --> B1["Fixed Size<br/>Stack Allocation<br/>int arr\[5\]"]
    C --> C1["Resizable<br/>Heap Allocation<br/>ArrayList, Vector"]
    D --> D1["2D Arrays/Matrix<br/>3D Arrays<br/>N-D Arrays"]
```

## Basic Operations Complexity

```mermaid
graph TD
    subgraph "Time Complexity"
        A["Access by Index"] --> A1["O\(1\)"]
        B["Search Unsorted"] --> B1["O\(n\)"]
        C["Search Sorted"] --> C1["O\(log n\)"]
        D["Insert at End"] --> D1["O\(1\) amortized"]
        E["Insert at Position"] --> E1["O\(n\)"]
        F["Delete at End"] --> F1["O\(1\)"]
        G["Delete at Position"] --> G1["O\(n\)"]
    end
    
    subgraph "Space Complexity"
        H["Array of n elements"] --> H1["O\(n\)"]
    end
```

## Array Operations Visualization

### 1. Insertion Operations

```mermaid
graph TD
    subgraph "Insert at Beginning"
        A1[10,20,30,40] --> A2[Shift Right]
        A2 --> A3[_,10,20,30,40]
        A3 --> A4[5,10,20,30,40]
    end
```

```mermaid
graph TD
     subgraph "Insert at Middle (Index 2)"
        B1[10,20,30,40] --> B2[Shift from index 2]
        B2 --> B3[10,20,_,30,40]
        B3 --> B4[10,20,25,30,40]
    end
```
```mermaid
graph TD
    subgraph "Insert at End"
        C1[10,20,30,40] --> C2[Direct Insert]
        C2 --> C3[10,20,30,40,50]
    end
```

### 2. Deletion Operations

```mermaid
graph TD
    subgraph "Delete from Beginning"
        D1[10,20,30,40,50] --> D2[Remove First]
        D2 --> D3[_,20,30,40,50]
        D3 --> D4[Shift Left]
        D4 --> D5[20,30,40,50]
    end
```

```mermaid
graph TD
    subgraph "Delete from Middle (Index 2)"
        E1[10,20,30,40,50] --> E2[Remove at 2]
        E2 --> E3[10,20,_,40,50]
        E3 --> E4[Shift Left]
        E4 --> E5[10,20,40,50]
    end
```

## Common Array Algorithms

### 1. Two Pointer Technique

```mermaid
graph LR
    subgraph "Two Sum Problem"
        A[Sorted: 1,3,5,7,9,11]
        B[Target: 12]
        C[Left=0, Right=5]
        D[1+11=12 ✓]
    end
    
    subgraph "Reverse Array"
        E[1,2,3,4,5]
        F[Swap ends]
        G[5,2,3,4,1]
        H[5,4,3,2,1]
    end
```

### 2. Sliding Window

```mermaid
graph TD
    subgraph "Maximum Sum Subarray of Size K=3"
        A["[2,1,5,1,3,2]"] --> B[Window 1: 2+1+5=8]
        B --> C[Window 2: 1+5+1=7]
        C --> D[Window 3: 5+1+3=9]
        D --> E[Window 4: 1+3+2=6]
        E --> F[Maximum: 9]
    end
```

## Array Algorithm Patterns

```mermaid
mindmap
  root((Array Patterns))
    Two Pointers
      Pair Sum
      Three Sum
      Container Water
      Remove Duplicates
    Sliding Window
      Max Sum Subarray
      Longest Substring
      Min Window Substring
    Prefix Sum
      Range Sum Query
      Subarray Sum
      Product Array
    Binary Search
      Search Element
      First/Last Position
      Search in Rotated
      Peak Element
    Sorting Based
      Merge Intervals
      Meeting Rooms
      K Closest Points
    Cyclic Sort
      Missing Number
      Find Duplicates
      First Missing Positive
```

## Dynamic Array Implementation

```javascript
class DynamicArray {
    constructor() {
        this.size = 0;
        this.capacity = 2;
        this.data = new Array(this.capacity);
    }
    
    // Amortized O(1)
    push(element) {
        if (this.size === this.capacity) {
            this.resize();
        }
        this.data[this.size++] = element;
    }
    
    // O(1)
    pop() {
        if (this.size === 0) return undefined;
        const element = this.data[--this.size];
        
        // Shrink if needed
        if (this.size === this.capacity / 4) {
            this.shrink();
        }
        return element;
    }
    
    // O(n)
    resize() {
        this.capacity *= 2;
        const newData = new Array(this.capacity);
        for (let i = 0; i < this.size; i++) {
            newData[i] = this.data[i];
        }
        this.data = newData;
    }
    
    // O(n)
    shrink() {
        this.capacity = Math.floor(this.capacity / 2);
        const newData = new Array(this.capacity);
        for (let i = 0; i < this.size; i++) {
            newData[i] = this.data[i];
        }
        this.data = newData;
    }
}
```

## 2D Arrays (Matrix)

```mermaid
graph TD
    subgraph "2D Array Memory Layout"
        A[Row-Major Order] --> B["[0,0][0,1][0,2]<br/>[1,0][1,1][1,2]<br/>[2,0][2,1][2,2]"]
        B --> C[Linear: 0,1,2,3,4,5,6,7,8]
        
        D[Column-Major Order] --> E["[0,0][1,0][2,0]<br/>[0,1][1,1][2,1]<br/>[0,2][1,2][2,2]"]
        E --> F[Linear: 0,3,6,1,4,7,2,5,8]
    end
```

### Matrix Traversal Patterns

```mermaid
graph LR
    subgraph "Traversal Patterns"
        A[Row by Row] --> A1["→→→<br/>→→→<br/>→→→"]
        B[Column by Column] --> B1["↓↓↓<br/>↓↓↓<br/>↓↓↓"]
        C[Diagonal] --> C1["↘ ↘<br/>  ↘ ↘<br/>    ↘"]
        D[Spiral] --> D1["→→→↓<br/>↑    ↓<br/>←←←"]
    end
```

## Common Array Problems & Solutions

### 1. Kadane's Algorithm (Maximum Subarray Sum)

```mermaid
graph TD
    A["Array: [-2, 1, -3, 4, -1, 2, 1, -5, 4]"] --> B[Initialize]
    B --> C["maxSoFar = -∞<br/>maxEndingHere = 0"]
    C --> D[Iterate through array]
    D --> E["maxEndingHere = max(arr[i], maxEndingHere + arr[i])"]
    E --> F["maxSoFar = max(maxSoFar, maxEndingHere)"]
    F --> G["Result: 6 (subarray [4,-1,2,1])"]
```

### 2. Dutch National Flag (3-way Partitioning)

```mermaid
graph TD
    A["Array: [2,0,1,2,1,0]"] --> B[Three Pointers]
    B --> C["low=0, mid=0, high=5"]
    C --> D[Process]
    D --> E["Swap based on value:<br/>0 → swap with low<br/>1 → move mid<br/>2 → swap with high"]
    E --> F["Result: [0,0,1,1,2,2]"]
```

### 3. Moore's Voting Algorithm (Majority Element)

```mermaid
flowchart TD
    A[Initialize candidate & count] --> B{Iterate array}
    B --> C{count == 0?}
    C -->|Yes| D[Set new candidate]
    C -->|No| E{element == candidate?}
    E -->|Yes| F[count++]
    E -->|No| G[count--]
    F --> B
    G --> B
    D --> H[count = 1]
    H --> B
    B --> I[Return candidate]
```

## Array vs Other Data Structures

```mermaid
graph TD
    subgraph "Arrays"
        A1["Pros"]
        A2["✓ O\(1\) access<br/>✓ Cache friendly<br/>✓ Memory efficient"]
        A3["Cons"]
        A4["✗ Fixed size*<br/>✗ O\(n\) insertion/deletion<br/>✗ Contiguous memory"]
    end
    
    subgraph "Linked Lists"
        B1["Pros"]
        B2["✓ Dynamic size<br/>✓ O\(1\) insertion at head<br/>✓ No memory waste"]
        B3["Cons"]
        B4["✗ O\(n\) access<br/>✗ Extra memory for pointers<br/>✗ Not cache friendly"]
    end
    
    A1 --> A2
    A3 --> A4
    B1 --> B2
    B3 --> B4
```

## Circular Array

```mermaid
graph TD
    subgraph "Circular Buffer Implementation"
        A[Physical Array: 0,1,2,3,4]
        B[Front = 2, Rear = 0]
        C["Logical View: [2]→[3]→[4]→[0]"]
        D["Next position: (current + 1) % size"]
    end
    
    subgraph "Queue using Circular Array"
        E[Enqueue at Rear]
        F[Dequeue from Front]
        G["Full: (rear+1)%size == front"]
        H["Empty: front == rear"]
    end
```

## Advanced Array Techniques

### 1. Prefix Sum Array

```javascript
// Original: [3, 1, 4, 1, 5]
// Prefix:   [3, 4, 8, 9, 14]
// Range Sum(1,3) = prefix[3] - prefix[0] = 9 - 3 = 6

function buildPrefixSum(arr) {
    const prefix = [arr[0]];
    for (let i = 1; i < arr.length; i++) {
        prefix[i] = prefix[i-1] + arr[i];
    }
    return prefix;
}

function rangeSum(prefix, left, right) {
    if (left === 0) return prefix[right];
    return prefix[right] - prefix[left - 1];
}
```

### 2. Difference Array

```javascript
// For range updates in O(1)
// Add value to range [l, r]
function rangeUpdate(diff, l, r, val) {
    diff[l] += val;
    if (r + 1 < diff.length) {
        diff[r + 1] -= val;
    }
}

// Apply all updates
function applyUpdates(arr, diff) {
    arr[0] += diff[0];
    for (let i = 1; i < arr.length; i++) {
        diff[i] += diff[i-1];
        arr[i] += diff[i];
    }
}
```

## Space-Time Trade-offs

```mermaid
graph TD
    subgraph "Trade-off Examples"
        A[Hash Table for Search] --> A1["Space: O(n)<br/>Time: O(1) search"]
        B[Sorted Array + Binary Search] --> B1["Space: O(1)<br/>Time: O(log n) search"]
        C[Prefix Sum Array] --> C1["Space: O(n)<br/>Time: O(1) range query"]
        D[No Preprocessing] --> D1["Space: O(1)<br/>Time: O(n) range query"]
    end
```

## Common Interview Patterns

```mermaid
flowchart LR
    A[Array Problem] --> B{Pattern?}
    B --> C[Sorted Array?]
    C --> C1[Binary Search<br/>Two Pointers]
    B --> D[Subarray/Substring?]
    D --> D1[Sliding Window<br/>Prefix Sum]
    B --> E[Optimization?]
    E --> E1[Dynamic Programming<br/>Greedy]
    B --> F[In-place Operation?]
    F --> F1[Two Pointers<br/>Swap Elements]
    B --> G[Multiple Arrays?]
    G --> G1[Merge<br/>Hash Map]
```

## Performance Optimization Tips

```mermaid
mindmap
  root((Optimization))
    Cache Locality
      Sequential Access
      Block Processing
      Minimize Jumps
    Memory
      Reuse Arrays
      In-place Algorithms
      Avoid Resizing
    Algorithm
      Early Termination
      Preprocessing
      Space-Time Tradeoff
    Language Specific
      Typed Arrays (JS)
      Array Pooling
      SIMD Operations
```

## Array Problem Categories

### Easy Level
- Find maximum/minimum element
- Reverse an array
- Remove duplicates from sorted array
- Merge two sorted arrays
- Move zeros to end

### Medium Level
- 3Sum problem
- Container with most water
- Rotate array
- Product of array except self
- Find peak element
- Subarray sum equals K

### Hard Level
- Median of two sorted arrays
- Trapping rain water
- First missing positive
- Maximum rectangle in histogram
- Sliding window maximum
- Count of smaller numbers after self

## Key Takeaways

✅ **When to Use Arrays:**
- Need constant-time access by index
- Data size is relatively fixed
- Cache performance is important
- Working with matrices/grids

✅ **Common Techniques:**
- Two pointers for pair problems
- Sliding window for subarray problems
- Binary search on sorted arrays
- Prefix sums for range queries
- In-place operations to save space

✅ **Performance Tips:**
- Minimize array resizing
- Use appropriate initial capacity
- Consider cache locality
- Batch operations when possible

✅ **Interview Preparation:**
- Master two-pointer technique
- Practice sliding window problems
- Understand time-space trade-offs
- Know when to use sorting