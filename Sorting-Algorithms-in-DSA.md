## What is Sorting?

**Sorting** is the process of arranging elements in a specific order (ascending or descending) based on a comparison criterion. It's fundamental to computer science and essential for optimizing search operations and data organization.

### Key Definitions

- **Stable Sort**: Maintains relative order of equal elements
- **In-place Sort**: Uses O(1) extra space (modifies original array)
- **Adaptive Sort**: Performance improves with partially sorted data
- **Comparison Sort**: Sorts by comparing elements
- **Non-comparison Sort**: Sorts without direct element comparison
- **Internal Sort**: All data fits in memory
- **External Sort**: Data too large for memory
- **Time Complexity**: Number of comparisons/operations
- **Space Complexity**: Extra memory required

## Sorting Algorithms Overview

```mermaid
graph TD
    A[Sorting Algorithms] --> B[Comparison Based]
    A --> C["Non-Comparison Based"]
    
    B --> D["Simple - O(n²)"]
    B --> E["Efficient - O(n log n)"]
    B --> F[Hybrid]
    
    D --> G["Bubble Sort<br/>Selection Sort<br/>Insertion Sort"]
    E --> H["Merge Sort<br/>Quick Sort<br/>Heap Sort"]
    F --> I["Tim Sort<br/>Intro Sort"]
    
    C --> J["Counting Sort<br/>Radix Sort<br/>Bucket Sort"]
```

## Complexity Comparison Table

| Algorithm | Best Case | Average Case | Worst Case | Space | Stable | In-place |
|-----------|-----------|--------------|------------|--------|---------|----------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No | Yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | No |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | Yes | No |
| Bucket Sort | O(n+k) | O(n+k) | O(n²) | O(n) | Yes | No |

## Simple Sorting Algorithms - O(n²)

### 1. Bubble Sort
**Definition**: Repeatedly steps through the list, compares adjacent elements and swaps them if they're in wrong order.

```mermaid
graph TD
    subgraph "Bubble Sort Visualization"
        A["[5,3,8,1]"] --> B["[3,5,8,1]<br/>Swap 5,3"]
        B --> C["[3,5,1,8]<br/>Swap 8,1"]
        C --> D["[3,1,5,8]<br/>Swap 5,1"]
        D --> E["[1,3,5,8]<br/>Swap 3,1"]
        E --> F["[1,3,5,8]<br/>Sorted!"]
    end
```

```javascript
function bubbleSort(arr) {
    const n = arr.length;
    
    for (let i = 0; i < n - 1; i++) {
        let swapped = false;
        
        // Last i elements are already in place
        for (let j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Swap elements
                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
                swapped = true;
            }
        }
        
        // Optimization: If no swaps, array is sorted
        if (!swapped) break;
    }
    
    return arr;
}

// Optimized with early termination
// Best Case: O(n) when already sorted
// Worst Case: O(n²) when reverse sorted
```

### 2. Selection Sort
**Definition**: Divides array into sorted and unsorted regions, repeatedly selects minimum from unsorted and moves to sorted region.

```mermaid
graph TD
    subgraph "Selection Sort Process"
        A["[64,25,12,22,11]"] --> B["Find min in [64,25,12,22,11]"]
        B --> C["[11,25,12,22,64]<br/>Swap 11 with 64"]
        C --> D["Find min in [25,12,22,64]"]
        D --> E["[11,12,25,22,64]<br/>Swap 12 with 25"]
        E --> F["Continue..."]
        F --> G["[11,12,22,25,64]<br/>Sorted!"]
    end
```

```javascript
function selectionSort(arr) {
    const n = arr.length;
    
    for (let i = 0; i < n - 1; i++) {
        let minIdx = i;
        
        // Find minimum element in unsorted portion
        for (let j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx]) {
                minIdx = j;
            }
        }
        
        // Swap minimum with first unsorted element
        if (minIdx !== i) {
            [arr[i], arr[minIdx]] = [arr[minIdx], arr[i]];
        }
    }
    
    return arr;
}

// Always O(n²) comparisons
// Minimizes swaps: maximum n swaps
```

### 3. Insertion Sort
**Definition**: Builds sorted array one item at a time by inserting each element into its correct position.

```mermaid
graph TD
    subgraph "Insertion Sort - Like Sorting Cards"
        A["[5,2,4,6,1,3]"] --> B["[2,5,4,6,1,3]<br/>Insert 2"]
        B --> C["[2,4,5,6,1,3]<br/>Insert 4"]
        C --> D["[2,4,5,6,1,3]<br/>6 already in place"]
        D --> E["[1,2,4,5,6,3]<br/>Insert 1"]
        E --> F["[1,2,3,4,5,6]<br/>Insert 3"]
    end
```

```javascript
function insertionSort(arr) {
    const n = arr.length;
    
    for (let i = 1; i < n; i++) {
        let key = arr[i];
        let j = i - 1;
        
        // Move elements greater than key one position ahead
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        
        arr[j + 1] = key;
    }
    
    return arr;
}

// Best for small datasets or nearly sorted data
// Adaptive: O(n) for nearly sorted
// Online: Can sort as data arrives
```

## Efficient Sorting Algorithms - O(n log n)

### 1. Merge Sort
**Definition**: Divide-and-conquer algorithm that divides array into halves, recursively sorts them, then merges sorted halves.

```mermaid
graph TD
    subgraph "Merge Sort - Divide & Conquer"
        A["[38,27,43,3,9,82,10]"] --> B["[38,27,43,3]"]
        A --> C["[9,82,10]"]
        B --> D["[38,27]"]
        B --> E["[43,3]"]
        D --> F["[38]"]
        D --> G["[27]"]
        F --> H["[27,38]<br/>Merge"]
        E --> I["[3,43]<br/>Merge"]
        H --> J["[3,27,38,43]<br/>Merge"]
        C --> K["[9,10,82]<br/>Process similarly"]
        J --> L["[3,9,10,27,38,43,82]<br/>Final Merge"]
    end
```

```javascript
function mergeSort(arr) {
    if (arr.length <= 1) return arr;
    
    const mid = Math.floor(arr.length / 2);
    const left = arr.slice(0, mid);
    const right = arr.slice(mid);
    
    return merge(mergeSort(left), mergeSort(right));
}

function merge(left, right) {
    const result = [];
    let i = 0, j = 0;
    
    // Merge two sorted arrays
    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i++]);
        } else {
            result.push(right[j++]);
        }
    }
    
    // Add remaining elements
    return result.concat(left.slice(i)).concat(right.slice(j));
}

// Stable sort, guaranteed O(n log n)
// Good for linked lists and external sorting
// Requires O(n) extra space
```

### 2. Quick Sort
**Definition**: Picks a pivot element and partitions array around it, then recursively sorts the partitions.

```mermaid
graph TD
    subgraph "Quick Sort - Partition Strategy"
        A["[3,7,8,5,2,1,9,4]<br/>Pivot: 4"] --> B["Partition"]
        B --> C["[3,2,1] 4 [7,8,5,9]"]
        C --> D["Sort left partition"]
        C --> E["Sort right partition"]
        D --> F["[1,2,3]"]
        E --> G["[5,7,8,9]"]
        F --> H["[1,2,3,4,5,7,8,9]<br/>Combined"]
    end
```

```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
    if (low < high) {
        const pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);  // Sort left
        quickSort(arr, pi + 1, high); // Sort right
    }
    return arr;
}

function partition(arr, low, high) {
    const pivot = arr[high];  // Choose last element as pivot
    let i = low - 1;          // Index of smaller element
    
    for (let j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }
    
    [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];
    return i + 1;
}

// Three-way partition for duplicates
function quickSort3Way(arr, low = 0, high = arr.length - 1) {
    if (low < high) {
        let lt = low, gt = high;
        let pivot = arr[low];
        let i = low;
        
        while (i <= gt) {
            if (arr[i] < pivot) {
                [arr[lt], arr[i]] = [arr[i], arr[lt]];
                lt++;
                i++;
            } else if (arr[i] > pivot) {
                [arr[i], arr[gt]] = [arr[gt], arr[i]];
                gt--;
            } else {
                i++;
            }
        }
        
        quickSort3Way(arr, low, lt - 1);
        quickSort3Way(arr, gt + 1, high);
    }
    return arr;
}
```

### 3. Heap Sort
**Definition**: Builds a max heap from array, then repeatedly extracts maximum element and rebuilds heap.

```mermaid
graph TD
    subgraph "Heap Sort Process"
        A["Array: [4,10,3,5,1]"] --> B["Build Max Heap"]
        B --> C["Heap: [10,5,3,4,1]"]
        C --> D["Extract Max: 10"]
        D --> E["Heapify: [5,4,3,1]"]
        E --> F["Extract Max: 5"]
        F --> G["Continue..."]
        G --> H["Sorted: [1,3,4,5,10]"]
    end
```

```javascript
function heapSort(arr) {
    const n = arr.length;
    
    // Build max heap
    for (let i = Math.floor(n / 2) - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    
    // Extract elements from heap one by one
    for (let i = n - 1; i > 0; i--) {
        // Move current root to end
        [arr[0], arr[i]] = [arr[i], arr[0]];
        
        // Heapify reduced heap
        heapify(arr, i, 0);
    }
    
    return arr;
}

function heapify(arr, n, i) {
    let largest = i;
    const left = 2 * i + 1;
    const right = 2 * i + 2;
    
    if (left < n && arr[left] > arr[largest]) {
        largest = left;
    }
    
    if (right < n && arr[right] > arr[largest]) {
        largest = right;
    }
    
    if (largest !== i) {
        [arr[i], arr[largest]] = [arr[largest], arr[i]];
        heapify(arr, n, largest);
    }
}

// Always O(n log n), in-place
// Not stable, but memory efficient
```

## Non-Comparison Sorting Algorithms

### 1. Counting Sort
**Definition**: Counts occurrences of each element, then places them in sorted order based on counts.

```mermaid
graph TD
    subgraph "Counting Sort - For Small Range"
        A["Input: [4,2,2,8,3,3,1]<br/>Range: 1-8"] --> B["Count Array"]
        B --> C["[0,1,2,2,1,0,0,0,1]<br/>Index: 0,1,2,3,4,5,6,7,8"]
        C --> D["Cumulative: [0,1,3,5,6,6,6,6,7]"]
        D --> E["Place elements"]
        E --> F["Output: [1,2,2,3,3,4,8]"]
    end
```

```javascript
function countingSort(arr, max = Math.max(...arr)) {
    const count = new Array(max + 1).fill(0);
    const output = new Array(arr.length);
    
    // Count occurrences
    for (let num of arr) {
        count[num]++;
    }
    
    // Calculate cumulative count
    for (let i = 1; i <= max; i++) {
        count[i] += count[i - 1];
    }
    
    // Build output array (stable sort)
    for (let i = arr.length - 1; i >= 0; i--) {
        output[count[arr[i]] - 1] = arr[i];
        count[arr[i]]--;
    }
    
    return output;
}

// O(n + k) where k is range of input
// Stable, not comparison-based
// Efficient when k = O(n)
```

### 2. Radix Sort
**Definition**: Sorts integers by processing digits from least significant to most significant.

```mermaid
graph TD
    subgraph "Radix Sort - Digit by Digit"
        A["[170,45,75,90,2,802,24,66]"] --> B["Sort by 1s place"]
        B --> C["[170,90,2,802,24,45,75,66]"]
        C --> D["Sort by 10s place"]
        D --> E["[2,802,24,45,66,170,75,90]"]
        E --> F["Sort by 100s place"]
        F --> G["[2,24,45,66,75,90,170,802]"]
    end
```

```javascript
function radixSort(arr) {
    const max = Math.max(...arr);
    
    // Process each digit position
    for (let exp = 1; Math.floor(max / exp) > 0; exp *= 10) {
        countingSortByDigit(arr, exp);
    }
    
    return arr;
}

function countingSortByDigit(arr, exp) {
    const n = arr.length;
    const output = new Array(n);
    const count = new Array(10).fill(0);
    
    // Count occurrences of each digit
    for (let i = 0; i < n; i++) {
        const digit = Math.floor(arr[i] / exp) % 10;
        count[digit]++;
    }
    
    // Calculate cumulative count
    for (let i = 1; i < 10; i++) {
        count[i] += count[i - 1];
    }
    
    // Build output array
    for (let i = n - 1; i >= 0; i--) {
        const digit = Math.floor(arr[i] / exp) % 10;
        output[count[digit] - 1] = arr[i];
        count[digit]--;
    }
    
    // Copy output to original array
    for (let i = 0; i < n; i++) {
        arr[i] = output[i];
    }
}

// O(d * (n + k)) where d is number of digits
// Stable, works well for integers
```

### 3. Bucket Sort
**Definition**: Distributes elements into buckets, sorts buckets individually, then concatenates results.

```mermaid
graph TD
    subgraph "Bucket Sort Process"
        A["[0.42,0.32,0.23,0.52,0.25,0.47]"] --> B["Create Buckets"]
        B --> C["B0: [0.23,0.25]<br/>B1: [0.32]<br/>B2: [0.42,0.47]<br/>B3: [0.52]"]
        C --> D["Sort Each Bucket"]
        D --> E["Concatenate"]
        E --> F["[0.23,0.25,0.32,0.42,0.47,0.52]"]
    end
```

```javascript
function bucketSort(arr, bucketSize = 5) {
    if (arr.length === 0) return arr;
    
    // Find min and max
    let min = Math.min(...arr);
    let max = Math.max(...arr);
    
    // Initialize buckets
    const bucketCount = Math.floor((max - min) / bucketSize) + 1;
    const buckets = Array(bucketCount).fill().map(() => []);
    
    // Distribute elements into buckets
    for (let i = 0; i < arr.length; i++) {
        const bucketIndex = Math.floor((arr[i] - min) / bucketSize);
        buckets[bucketIndex].push(arr[i]);
    }
    
    // Sort individual buckets and concatenate
    arr.length = 0;
    for (let i = 0; i < buckets.length; i++) {
        insertionSort(buckets[i]);  // Use insertion sort for small buckets
        arr.push(...buckets[i]);
    }
    
    return arr;
}

// Average O(n + k), Worst O(n²)
// Good for uniformly distributed data
```

## Hybrid Sorting Algorithms

### Tim Sort (Python's Built-in Sort)
**Definition**: Hybrid stable sorting algorithm derived from merge sort and insertion sort.

```javascript
function timSort(arr) {
    const MIN_MERGE = 32;
    const n = arr.length;
    
    // Sort individual runs using insertion sort
    for (let i = 0; i < n; i += MIN_MERGE) {
        insertionSortRange(arr, i, Math.min(i + MIN_MERGE - 1, n - 1));
    }
    
    // Merge sorted runs
    for (let size = MIN_MERGE; size < n; size *= 2) {
        for (let start = 0; start < n; start += size * 2) {
            const mid = start + size - 1;
            const end = Math.min(start + size * 2 - 1, n - 1);
            
            if (mid < end) {
                mergeRange(arr, start, mid, end);
            }
        }
    }
    
    return arr;
}

function insertionSortRange(arr, left, right) {
    for (let i = left + 1; i <= right; i++) {
        const key = arr[i];
        let j = i - 1;
        
        while (j >= left && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        
        arr[j + 1] = key;
    }
}
```

## Sorting Algorithm Selection Guide

```mermaid
flowchart TD
    A["Choose Sorting Algorithm"] --> B{Data Size?}
    B -->|Small n < 50| C["Insertion Sort"]
    B -->|Medium| D{Stability Required?}
    B -->|Large| E{Memory Constraint?}
    
    D -->|Yes| F[Merge Sort/Tim Sort]
    D -->|No| G[Quick Sort]
    
    E -->|Strict| H[Heap Sort/Quick Sort]
    E -->|Flexible| I{Data Type?}
    
    I -->|Integers| J{Range Known?}
    I -->|Objects| F
    
    J -->|Small Range| K[Counting Sort]
    J -->|Any Range| L[Radix Sort]
    
    C --> M["Best for: Nearly sorted, Online"]
    G --> N["Best for: Random data, Average case"]
    F --> O["Best for: Stable, Guaranteed O(n log n)"]
    H --> P["Best for: In-place, Memory critical"]
```

## Special Cases & Optimizations

### 1. Sorting Nearly Sorted Arrays
```javascript
// Insertion Sort is optimal for nearly sorted
function sortNearlySorted(arr, k) {
    // Each element is at most k positions away from target
    const n = arr.length;
    
    for (let i = 1; i < n; i++) {
        let key = arr[i];
        let j = i - 1;
        
        // Only check k positions back
        while (j >= Math.max(0, i - k) && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        
        arr[j + 1] = key;
    }
    
    return arr;
}
```

### 2. Sorting with Custom Comparator
```javascript
// Sort objects by multiple criteria
function multiCriteriaSort(people) {
    return people.sort((a, b) => {
        // First by age (ascending)
        if (a.age !== b.age) return a.age - b.age;
        
        // Then by name (alphabetical)
        return a.name.localeCompare(b.name);
    });
}

// Sort with custom logic
const customSort = (arr) => {
    return arr.sort((a, b) => {
        // Even numbers first, then odd
        if (a % 2 !== b % 2) {
            return a % 2 - b % 2;
        }
        // Within same parity, sort ascending
        return a - b;
    });
};
```

### 3. Partial Sorting (Find K Smallest/Largest)
```javascript
// Using Quick Select - O(n) average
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

// Using Min Heap - O(n log k)
function kSmallest(arr, k) {
    const minHeap = new MinHeap();
    
    for (let num of arr) {
        minHeap.insert(num);
        if (minHeap.size() > k) {
            minHeap.extractMax();
        }
    }
    
    return minHeap.toArray();
}
```

## Stability in Sorting

```mermaid
graph TD
    subgraph "Why Stability Matters"
        A["Original: [{name:'Alice',age:30}, {name:'Bob',age:25}, {name:'Carol',age:30}]"]
        B["Sort by age (Stable)"]
        C["Result: [{name:'Bob',age:25}, {name:'Alice',age:30}, {name:'Carol',age:30}]"]
        D["Alice still before Carol (preserved order)"]
        
        E["Sort by age (Unstable)"]
        F["Result: [{name:'Bob',age:25}, {name:'Carol',age:30}, {name:'Alice',age:30}]"]
        G["Order of equal elements changed"]
    end
```

## External Sorting

```mermaid
graph TD
    subgraph "External Merge Sort for Large Files"
        A[Large File 10GB] --> B[Split into chunks]
        B --> C[Chunk 1: 100MB]
        B --> D[Chunk 2: 100MB]
        B --> E[...]
        B --> F[Chunk 100: 100MB]
        
        C --> G[Sort in Memory]
        D --> H[Sort in Memory]
        F --> I[Sort in Memory]
        
        G --> J[K-way Merge]
        H --> J
        I --> J
        
        J --> K[Sorted Output File]
    end
```

```javascript
// External Merge Sort concept
async function externalSort(inputFile, outputFile, memoryLimit) {
    // Phase 1: Create sorted runs
    const runs = [];
    let chunk = [];
    
    await readFileInChunks(inputFile, memoryLimit, (data) => {
        chunk.push(...data);
        if (chunk.length >= memoryLimit) {
            chunk.sort((a, b) => a - b);
            const runFile = createTempFile();
            writeToFile(runFile, chunk);
            runs.push(runFile);
            chunk = [];
        }
    });
    
    // Phase 2: K-way merge
    await kWayMerge(runs, outputFile);
}
```

## Sorting Interview Patterns

```mermaid
mindmap
  root((Sorting Problems))
    Basic Sorting
      Sort Array
      Sort Colors (Dutch Flag)
      Sort by Frequency
      Custom Comparator
    Partial Sorting
      Kth Largest
      Top K Frequent
      K Closest Points
    Merged Arrays
      Merge Sorted Arrays
      Merge Intervals
      Meeting Rooms
    Special Cases
      Pancake Sort
      Wiggle Sort
      Sort Transformed Array
    Applications
      Largest Number
      Maximum Gap
      H-Index
```

## Performance Analysis

```mermaid
graph LR
    subgraph "Time Complexity Comparison"
        A[Input Size] --> B[10]
        B --> C[Bubble: 100]
        B --> D[Quick: 23]
        
        E[100] --> F[Bubble: 10,000]
        E --> G[Quick: 460]
        
        H[1000] --> I[Bubble: 1,000,000]
        H --> J[Quick: 6,900]
        
        K[10000] --> L[Bubble: 100,000,000]
        K --> M[Quick: 92,000]
    end
```

## Choosing the Right Algorithm

| Scenario | Best Algorithm | Reason |
|----------|---------------|---------|
| Small array (n < 50) | Insertion Sort | Simple, low overhead |
| Nearly sorted | Insertion Sort | O(n) best case |
| Guaranteed O(n log n) | Merge Sort/Heap Sort | No worst case degradation |
| Average performance | Quick Sort | Cache-friendly, in-place |
| Stable sort needed | Merge Sort | Maintains relative order |
| Limited memory | Heap Sort | O(1) space |
| Integer array | Counting/Radix Sort | O(n) for suitable range |
| Linked List | Merge Sort | No random access needed |
| External sorting | External Merge Sort | Handles large files |
| K smallest/largest | Quick Select | O(n) average |
