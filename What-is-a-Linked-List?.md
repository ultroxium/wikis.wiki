## What is a Linked List?
A **linked list** is a linear data structure where elements are stored in nodes, and each node contains data and a reference (pointer) to the next node in the sequence. Unlike arrays, elements are not stored in contiguous memory locations.

## Memory Representation

```mermaid
graph LR
    subgraph "Array in Memory (Contiguous)"
        A1["10<br/>0x100"] --> A2["20<br/>0x104"] --> A3["30<br/>0x108"] --> A4["40<br/>0x10C"]
    end
    
    subgraph "Linked List in Memory (Non-Contiguous)"
        B1["10|0x304<br/>0x200"] --> B2["20|0x508<br/>0x304"]
        B2 --> B3["30|0x400<br/>0x508"]
        B3 --> B4["40|NULL<br/>0x400"]
    end
    
    style A1 fill:#ffcccc
    style B1 fill:#ccffcc
```

## Types of Linked Lists

```mermaid
graph TD
    A["Linked List Types"] --> B["Singly Linked List"]
    A --> C["Doubly Linked List"]
    A --> D["Circular Linked List"]
    A --> E["Circular Doubly Linked List"]
    
    B --> B1["One direction<br/>Next pointer only"]
    C --> C1["Bidirectional<br/>Next & Prev pointers"]
    D --> D1["Last connects to first<br/>No NULL end"]
    E --> E1["Circular + Doubly<br/>Complete traversal"]
```

## Visual Representation

### Singly Linked List
```mermaid
graph LR
    H[Head] --> A["10 | next"] --> B["20 | next"] --> C["30 | next"] --> D["40 | NULL"]
    style H fill:#ff9999
```

### Doubly Linked List
```mermaid
graph LR
    H[Head] --> A["NULL | 10 | next"]
    A <--> B["prev | 20 | next"]
    B <--> C["prev | 30 | next"]
    C <--> D["prev | 40 | NULL"]
    D --> T[Tail]
    style H fill:#ff9999
    style T fill:#9999ff
```

### Circular Linked List
```mermaid
graph LR
    H[Head] --> A["10 | next"] --> B["20 | next"] --> C["30 | next"] --> D["40 | next"]
    D --> A
    style H fill:#ff9999
```

## Operations Complexity

```mermaid
graph TD
    subgraph "Time Complexity"
        A[Insert at Head] --> A1["O(1)"]
        B[Insert at Tail] --> B1["O(n) or O(1) with tail pointer"]
        C[Insert at Position] --> C1["O(n)"]
        D[Delete at Head] --> D1["O(1)"]
        E[Delete at Tail] --> E1["O(n)"]
        F[Delete at Position] --> F1["O(n)"]
        G[Search] --> G1["O(n)"]
        H[Access by Index] --> H1["O(n)"]
    end
    
    subgraph "Space Complexity"
        I[n nodes] --> I1["O(n)"]
        J[Auxiliary Space] --> J1["O(1) for most operations"]
    end
```

## Node Structure Implementation

```javascript
// Singly Linked List Node
class Node {
    constructor(data) {
        this.data = data;
        this.next = null;
    }
}

// Doubly Linked List Node
class DNode {
    constructor(data) {
        this.data = data;
        this.next = null;
        this.prev = null;
    }
}

// Node with additional info
class AdvancedNode {
    constructor(data) {
        this.data = data;
        this.next = null;
        this.random = null;  // For special problems
        this.timestamp = Date.now();
    }
}
```

## Basic Operations Visualization

### 1. Insertion Operations

```mermaid
graph TD
    subgraph "Insert at Head"
        A1[Head→10→20→30] --> A2[Create Node: 5]
        A2 --> A3[5.next = Head]
        A3 --> A4[Head = 5]
        A4 --> A5[Head→5→10→20→30]
    end
```
```mermaid
graph TD
    subgraph "Insert at Middle (After 10)"
        B1[Head→10→20→30] --> B2[Create Node: 15]
        B2 --> B3[15.next = 10.next]
        B3 --> B4[10.next = 15]
        B4 --> B5[Head→10→15→20→30]
    end
```
    
```mermaid
graph TD
    subgraph "Insert at Tail"
        C1[Head→10→20→30] --> C2[Traverse to end]
        C2 --> C3[Create Node: 40]
        C3 --> C4[30.next = 40]
        C4 --> C5[Head→10→20→30→40]
    end
```

### 2. Deletion Operations

```mermaid
graph TD
    subgraph "Delete Head"
        D1[Head→10→20→30] --> D2[temp = Head]
        D2 --> D3[Head = Head.next]
        D3 --> D4[delete temp]
        D4 --> D5[Head→20→30]
    end
```
```mermaid
graph TD
    subgraph "Delete Middle (20)"
        E1[Head→10→20→30] --> E2[Find prev of 20]
        E2 --> E3[10.next = 20.next]
        E3 --> E4[delete 20]
        E4 --> E5[Head→10→30]
    end
```
```mermaid
graph TD
    subgraph "Delete Tail"
        F1[Head→10→20→30] --> F2[Find second last]
        F2 --> F3[20.next = null]
        F3 --> F4[delete 30]
        F4 --> F5[Head→10→20]
    end
```

## Singly Linked List Implementation

```javascript
class SinglyLinkedList {
    constructor() {
        this.head = null;
        this.size = 0;
    }
    
    // O(1) - Insert at beginning
    prepend(data) {
        const node = new Node(data);
        node.next = this.head;
        this.head = node;
        this.size++;
    }
    
    // O(n) - Insert at end
    append(data) {
        const node = new Node(data);
        if (!this.head) {
            this.head = node;
        } else {
            let current = this.head;
            while (current.next) {
                current = current.next;
            }
            current.next = node;
        }
        this.size++;
    }
    
    // O(n) - Insert at position
    insertAt(data, position) {
        if (position < 0 || position > this.size) return false;
        if (position === 0) return this.prepend(data);
        
        const node = new Node(data);
        let current = this.head;
        for (let i = 0; i < position - 1; i++) {
            current = current.next;
        }
        node.next = current.next;
        current.next = node;
        this.size++;
    }
    
    // O(n) - Delete by value
    delete(data) {
        if (!this.head) return null;
        
        if (this.head.data === data) {
            this.head = this.head.next;
            this.size--;
            return data;
        }
        
        let current = this.head;
        while (current.next && current.next.data !== data) {
            current = current.next;
        }
        
        if (current.next) {
            current.next = current.next.next;
            this.size--;
            return data;
        }
        return null;
    }
    
    // O(n) - Search
    search(data) {
        let current = this.head;
        let index = 0;
        
        while (current) {
            if (current.data === data) return index;
            current = current.next;
            index++;
        }
        return -1;
    }
    
    // O(n) - Reverse list
    reverse() {
        let prev = null;
        let current = this.head;
        
        while (current) {
            let next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        this.head = prev;
    }
}
```

## Doubly Linked List Implementation

```javascript
class DoublyLinkedList {
    constructor() {
        this.head = null;
        this.tail = null;
        this.size = 0;
    }
    
    // O(1) - Insert at beginning
    prepend(data) {
        const node = new DNode(data);
        if (!this.head) {
            this.head = this.tail = node;
        } else {
            node.next = this.head;
            this.head.prev = node;
            this.head = node;
        }
        this.size++;
    }
    
    // O(1) - Insert at end (with tail pointer)
    append(data) {
        const node = new DNode(data);
        if (!this.tail) {
            this.head = this.tail = node;
        } else {
            node.prev = this.tail;
            this.tail.next = node;
            this.tail = node;
        }
        this.size++;
    }
    
    // O(1) - Delete from beginning
    deleteFirst() {
        if (!this.head) return null;
        
        const data = this.head.data;
        if (this.head === this.tail) {
            this.head = this.tail = null;
        } else {
            this.head = this.head.next;
            this.head.prev = null;
        }
        this.size--;
        return data;
    }
    
    // O(1) - Delete from end
    deleteLast() {
        if (!this.tail) return null;
        
        const data = this.tail.data;
        if (this.head === this.tail) {
            this.head = this.tail = null;
        } else {
            this.tail = this.tail.prev;
            this.tail.next = null;
        }
        this.size--;
        return data;
    }
}
```

## Common Linked List Algorithms

### 1. Floyd's Cycle Detection (Tortoise & Hare)

```mermaid
graph LR
    subgraph "Cycle Detection"
        A[1] --> B[2] --> C[3] --> D[4]
        D --> E[5] --> F[6]
        F --> C
        
        S1[Slow: 1 step] -.-> C
        S2[Fast: 2 steps] -.-> F
        S3[They meet at node in cycle]
    end
```

```javascript
function hasCycle(head) {
    if (!head || !head.next) return false;
    
    let slow = head;
    let fast = head.next;
    
    while (fast && fast.next) {
        if (slow === fast) return true;
        slow = slow.next;
        fast = fast.next.next;
    }
    return false;
}

// Find start of cycle
function detectCycleStart(head) {
    let slow = head, fast = head;
    
    // Find meeting point
    while (fast && fast.next) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow === fast) break;
    }
    
    if (!fast || !fast.next) return null;
    
    // Find start of cycle
    slow = head;
    while (slow !== fast) {
        slow = slow.next;
        fast = fast.next;
    }
    return slow;
}
```

### 2. Find Middle Element

```mermaid
graph LR
    subgraph "Find Middle - Slow/Fast Pointers"
        A[1] --> B[2] --> C[3] --> D[4] --> E[5]
        F[Slow×1] -.-> C
        G[Fast×2] -.-> E
        H[Middle = 3]
    end
```

```javascript
function findMiddle(head) {
    if (!head) return null;
    
    let slow = head;
    let fast = head;
    
    while (fast && fast.next) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

### 3. Merge Two Sorted Lists

```mermaid
graph TD
    subgraph "Merge Process"
        A[L1: 1→3→5] 
        B[L2: 2→4→6]
        C[Compare heads]
        D[Take smaller]
        E[Result: 1→2→3→4→5→6]
        
        A --> C
        B --> C
        C --> D
        D --> E
    end
```

```javascript
function mergeSortedLists(l1, l2) {
    const dummy = new Node(0);
    let current = dummy;
    
    while (l1 && l2) {
        if (l1.data <= l2.data) {
            current.next = l1;
            l1 = l1.next;
        } else {
            current.next = l2;
            l2 = l2.next;
        }
        current = current.next;
    }
    
    current.next = l1 || l2;
    return dummy.next;
}
```

## Advanced Patterns

### 1. Reverse in K-Groups

```mermaid
graph TD
    subgraph "Reverse in Groups of K=3"
        A[1→2→3→4→5→6→7→8]
        B[Reverse first 3: 3→2→1]
        C[Reverse next 3: 6→5→4]
        D[Result: 3→2→1→6→5→4→7→8]
        
        A --> B
        B --> C
        C --> D
    end
```

### 2. LRU Cache using Doubly Linked List

```mermaid
graph LR
    subgraph "LRU Cache Structure"
        H[HashMap] --> N1[Key→Node]
        DLL[Doubly Linked List]
        MRU[Most Recent] --> A[4] <--> B[3] <--> C[2] <--> D[1] --> LRU[Least Recent]
    end
```

```javascript
class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.map = new Map();
        this.head = new DNode(0);  // Dummy head
        this.tail = new DNode(0);  // Dummy tail
        this.head.next = this.tail;
        this.tail.prev = this.head;
    }
    
    get(key) {
        if (!this.map.has(key)) return -1;
        
        const node = this.map.get(key);
        this.moveToHead(node);
        return node.value;
    }
    
    put(key, value) {
        if (this.map.has(key)) {
            const node = this.map.get(key);
            node.value = value;
            this.moveToHead(node);
        } else {
            const node = new DNode(key, value);
            this.map.set(key, node);
            this.addToHead(node);
            
            if (this.map.size > this.capacity) {
                const removed = this.removeTail();
                this.map.delete(removed.key);
            }
        }
    }
    
    moveToHead(node) {
        this.removeNode(node);
        this.addToHead(node);
    }
    
    removeNode(node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    addToHead(node) {
        node.prev = this.head;
        node.next = this.head.next;
        this.head.next.prev = node;
        this.head.next = node;
    }
    
    removeTail() {
        const node = this.tail.prev;
        this.removeNode(node);
        return node;
    }
}
```

## Common Interview Problems

```mermaid
mindmap
  root((Linked List Problems))
    Basic
      Reverse List
      Find Middle
      Delete Node
      Remove Duplicates
      Nth from End
    Two Pointers
      Detect Cycle
      Find Intersection
      Palindrome Check
      Remove Nth Node
    Merge/Sort
      Merge Two Lists
      Merge K Lists
      Sort List
      Partition List
    Advanced
      Reverse K Groups
      Copy Random List
      Rotate List
      Flatten Multilevel
    Design
      LRU Cache
      LFU Cache
      Skip List
      Circular Buffer
```

## Linked List vs Array

```mermaid
graph TD
    subgraph "When to Use Linked List"
        L1[✓ Dynamic size needed]
        L2[✓ Frequent insertion/deletion at beginning]
        L3[✓ Unknown size beforehand]
        L4[✓ Memory is fragmented]
        L5[✓ Implementation of stacks/queues]
    end
    
    subgraph "When to Use Array"
        A1[✓ Random access needed]
        A2[✓ Cache locality important]
        A3[✓ Known/fixed size]
        A4[✓ Less memory per element]
        A5[✓ Binary search required]
    end
```

## Skip List

```mermaid
graph TD
    subgraph "Skip List Structure"
        L3[Head] --> A3[1] --> D3[7] --> F3[15]
        L2[Head] --> A2[1] --> C2[4] --> D2[7] --> F2[15]
        L1[Head] --> A1[1] --> B1[3] --> C1[4] --> D1[7] --> E1[9] --> F1[15]
        
        A3 -.-> A2 -.-> A1
        D3 -.-> D2 -.-> D1
        F3 -.-> F2 -.-> F1
        C2 -.-> C1
    end
```

## Circular Linked List Applications

```mermaid
graph LR
    subgraph "Round Robin Scheduling"
        P1[Process 1] --> P2[Process 2]
        P2 --> P3[Process 3]
        P3 --> P4[Process 4]
        P4 --> P1
        CPU[CPU] -.-> P1
    end
    
    subgraph "Music Playlist"
        S1[Song 1] --> S2[Song 2]
        S2 --> S3[Song 3]
        S3 --> S1
        Player[Now Playing] -.-> S2
    end
```

## XOR Linked List (Memory Efficient)

```mermaid
graph TD
    subgraph "XOR Linked List"
        A[Node Structure:<br/>data<br/>npx = prev XOR next]
        B[Memory Saved:<br/>1 pointer vs 2]
        C[Navigation:<br/>Need prev node<br/>to get next]
    end
    
    subgraph "Example"
        N1[A<br/>0⊕B] --> N2[B<br/>A⊕C] --> N3[C<br/>B⊕D] --> N4[D<br/>C⊕0]
    end
```

## Problem-Solving Patterns

```mermaid
flowchart TD
    A[Linked List Problem] --> B{Pattern?}
    B --> C[Multiple Pointers?]
    C --> C1[Slow/Fast<br/>Previous/Current]
    B --> D[Reversal?]
    D --> D1[Iterative<br/>Recursive<br/>Stack]
    B --> E[Merge/Split?]
    E --> E1[Merge Sort<br/>Find Middle]
    B --> F[Cycle?]
    F --> F1[Floyd's Algorithm<br/>Hash Set]
    B --> G[Design?]
    G --> G1[LRU/LFU<br/>Deque]
```

## Common Techniques

### 1. Dummy Node Pattern
```javascript
// Simplifies edge cases
function operation(head) {
    const dummy = new Node(0);
    dummy.next = head;
    // Perform operations
    return dummy.next;
}
```

### 2. Runner Technique
```javascript
// Two pointers at different speeds
function technique(head) {
    let slow = head;
    let fast = head;
    while (fast && fast.next) {
        slow = slow.next;
        fast = fast.next.next;
    }
}
```

### 3. Recursive Approach
```javascript
// Elegant for certain problems
function reverseRecursive(head) {
    if (!head || !head.next) return head;
    
    const newHead = reverseRecursive(head.next);
    head.next.next = head;
    head.next = null;
    return newHead;
}
```

## Performance Considerations

```mermaid
graph TD
    subgraph "Memory"
        M1["Node Overhead: data + pointer(s)"]
        M2["No Contiguous Allocation"]
        M3["Memory Fragmentation"]
    end
    
    subgraph "Cache Performance"
        C1[Poor Spatial Locality]
        C2[Random Memory Access]
        C3[Cache Misses]
    end
    
    subgraph "Optimizations"
        O1[Memory Pools]
        O2[Unrolled Linked Lists]
        O3[Cache-Friendly Lists]
    end
```

## Key Takeaways

✅ **Advantages:**
- Dynamic size
- Efficient insertion/deletion at beginning O(1)
- Memory efficient for sparse data
- No memory reallocation needed

✅ **Disadvantages:**
- No random access O(n)
- Extra memory for pointers
- Poor cache locality
- Not suitable for binary search

✅ **Common Use Cases:**
- Implementation of stacks and queues
- Undo functionality in applications
- Music playlists
- Browser history
- LRU/LFU caches

✅ **Interview Tips:**
- Master two-pointer technique
- Practice recursive solutions
- Understand dummy node pattern
- Draw diagrams for pointer manipulation
- Handle edge cases (empty, single node)