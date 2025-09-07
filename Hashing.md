# Hashing — Complete Guide with Python

Hashing is a **technique for mapping data of arbitrary size to fixed-size values** (hash codes).  
It’s widely used in **searching, indexing, cryptography, and data structures** like hash tables.

---

## 🌱 What is Hashing?

- **Hash Function**: A function that converts input (keys) into a fixed-size integer (hash code).  
- **Hash Table**: Data structure that uses hash functions to map keys → values.  
- **Goal**: Achieve **O(1)** average time for search, insert, and delete.

---

## 🔑 Key Concepts

- **Hash Function (h(x))** → Converts key into index.  
- **Collision** → When two keys map to the same index.  
- **Load Factor** = (Number of elements) / (Table size).  
- **Good Hash Function** → Uniform distribution, deterministic, fast.  

---

## ⚡ Hash Function Visualization

```mermaid
flowchart TD
    A[Key] --> B["Hash Function h(x)"]
    B --> C[Index in Hash Table]
    C --> D[Store Value]
````

---

## 📌 Common Collision Resolution Techniques

### 1. Chaining (Linked List or Dynamic Array at each bucket)

```mermaid
graph TD
    A[Hash Table] --> B[Bucket 0 -> Linked List]
    A --> C[Bucket 1 -> Linked List]
    A --> D[Bucket 2 -> Linked List]
    C --> E[Key1 -> Value]
    C --> F[Key2 -> Value]
```

### 2. Open Addressing (find another free slot)

* **Linear Probing** → Next available slot (index+1, index+2…).
* **Quadratic Probing** → Next slot by quadratic jumps (index + i²).
* **Double Hashing** → Use second hash function when collision occurs.

---

## 🧑‍💻 Example: Implementing Hash Table (Chaining)

```python
class HashTable:
    def __init__(self, size=10):
        self.size = size
        self.table = [[] for _ in range(size)]

    def _hash(self, key):
        return hash(key) % self.size

    def insert(self, key, value):
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.table[idx]):
            if k == key:  # update existing
                self.table[idx][i] = (key, value)
                return
        self.table[idx].append((key, value))

    def get(self, key):
        idx = self._hash(key)
        for (k, v) in self.table[idx]:
            if k == key:
                return v
        return None

    def remove(self, key):
        idx = self._hash(key)
        self.table[idx] = [(k, v) for (k, v) in self.table[idx] if k != key]

# Usage
ht = HashTable()
ht.insert("apple", 10)
ht.insert("banana", 20)
print(ht.get("apple"))   # 10
ht.remove("apple")
print(ht.get("apple"))   # None
```

---

## 🧩 Example: Hashing in Python with `dict`

```python
# Python dictionaries are hash tables under the hood
prices = {"apple": 50, "banana": 30, "mango": 80}

print(prices["apple"])   # O(1) average lookup
prices["banana"] = 40    # update value
print("mango" in prices) # O(1) search
```

---

## 🔍 Applications of Hashing

```mermaid
mindmap
  root((Hashing Applications))
    Data Structures
      Hash Maps
      Sets
      Bloom Filters
    Searching
      O(1) Lookup
      Duplicate Detection
    Cryptography
      SHA-256
      Password Storage
      Digital Signatures
    Caching
      LRU Cache
      Web Caching
    Databases
      Indexing
      Partitioning
```

---

## 🧮 Example Problems Using Hashing

### 1. Check for Duplicates

```python
def has_duplicates(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False

print(has_duplicates([1,2,3,1]))  # True
```

---

### 2. Two Sum Problem

Find indices of two numbers that add to a target.

```python
def two_sum(nums, target):
    lookup = {}
    for i, num in enumerate(nums):
        if target - num in lookup:
            return [lookup[target - num], i]
        lookup[num] = i

print(two_sum([2,7,11,15], 9))  # [0, 1]
```

---

### 3. Longest Substring Without Repeating Characters

```python
def longest_unique_substring(s):
    seen, left, max_len = {}, 0, 0
    for right, ch in enumerate(s):
        if ch in seen and seen[ch] >= left:
            left = seen[ch] + 1
        seen[ch] = right
        max_len = max(max_len, right - left + 1)
    return max_len

print(longest_unique_substring("abcabcbb"))  # 3
```

---

## ⚡ Complexity

| Operation | Avg. Case | Worst Case |
| --------- | --------- | ---------- |
| Insert    | O(1)      | O(n)       |
| Search    | O(1)      | O(n)       |
| Delete    | O(1)      | O(n)       |

* Worst case happens when **all keys collide** (bad hash function).
* With **good hashing + resizing**, we maintain **O(1) average**.

---

## 🧠 Key Takeaways

* Hashing provides **constant-time search, insert, and delete** on average.
* A **good hash function** reduces collisions.
* **Collision resolution** strategies: chaining, open addressing.
* Python’s `dict` and `set` are highly optimized hash tables.
* Widely used in **databases, compilers, caching, cryptography, AI systems**.

---
