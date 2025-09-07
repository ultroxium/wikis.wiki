## What is a Tree?

A **tree** is a non-linear, hierarchical data structure consisting of nodes connected by edges. It's a collection of entities called nodes linked together to simulate a hierarchy with a root value and subtrees of children, represented as a set of linked nodes.

### Key Definitions

- **Node**: Basic unit containing data and references to other nodes
- **Root**: Topmost node of the tree (has no parent)
- **Parent**: Node that has children nodes
- **Child**: Node that descends from another node
- **Leaf**: Node with no children (terminal node)
- **Edge**: Connection between two nodes
- **Path**: Sequence of nodes and edges from one node to another
- **Height**: Length of longest path from node to a leaf
- **Depth**: Length of path from root to node
- **Level**: Depth + 1 (root is at level 1)
- **Degree**: Number of children of a node
- **Subtree**: Tree formed by a node and its descendants
- **Ancestor**: Any node on path from node to root
- **Descendant**: Any node reachable from a node going downward

## Tree Types Overview

```mermaid
graph TD
    A[Tree Types] --> B[Binary Trees]
    A --> C[N-ary Trees]
    A --> D[Balanced Trees]
    A --> E[Special Trees]
    
    B --> B1[Binary Tree<br/>Binary Search Tree<br/>AVL Tree<br/>Red-Black Tree]
    C --> C1[Ternary Tree<br/>K-ary Tree<br/>General Tree]
    D --> D1[B-Tree<br/>B+ Tree<br/>Splay Tree]
    E --> E1[Heap<br/>Trie<br/>Segment Tree<br/>Fenwick Tree]
```

## Tree Properties

```mermaid
graph TD
    subgraph "Tree Terminology Visualization"
        A[Root - Level 1<br/>Height: 3<br/>Depth: 0]
        B[Internal Node<br/>Level 2<br/>Depth: 1]
        C[Internal Node<br/>Level 2<br/>Depth: 1]
        D[Leaf<br/>Level 3<br/>Depth: 2]
        E[Leaf<br/>Level 3<br/>Depth: 2]
        F[Leaf<br/>Level 3<br/>Depth: 2]
        G[Leaf<br/>Level 3<br/>Depth: 2]
        
        A --> B
        A --> C
        B --> D
        B --> E
        C --> F
        C --> G
    end
```

## Binary Tree

### Basic Node Structure

```python
class TreeNode:
    """Basic tree node structure"""
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
    
    def __repr__(self):
        return f"TreeNode({self.val})"

class BinaryTree:
    """Binary Tree implementation with common operations"""
    def __init__(self, root=None):
        self.root = root
    
    def insert_level_order(self, arr):
        """Build tree from array in level order"""
        if not arr:
            return None
        
        self.root = TreeNode(arr[0])
        queue = [self.root]
        i = 1
        
        while queue and i < len(arr):
            node = queue.pop(0)
            
            # Insert left child
            if i < len(arr) and arr[i] is not None:
                node.left = TreeNode(arr[i])
                queue.append(node.left)
            i += 1
            
            # Insert right child
            if i < len(arr) and arr[i] is not None:
                node.right = TreeNode(arr[i])
                queue.append(node.right)
            i += 1
        
        return self.root
```

## Tree Traversals

```mermaid
graph TD
    subgraph "Tree Traversal Orders"
        A[1] --> B[2]
        A --> C[3]
        B --> D[4]
        B --> E[5]
        C --> F[6]
        C --> G[7]
    end
    
    H[Preorder: 1,2,4,5,3,6,7<br/>Root → Left → Right]
    I[Inorder: 4,2,5,1,6,3,7<br/>Left → Root → Right]
    J[Postorder: 4,5,2,6,7,3,1<br/>Left → Right → Root]
    K[Level Order: 1,2,3,4,5,6,7<br/>Level by Level]
```

### Depth-First Traversals (DFS)

```python
class TreeTraversal:
    """All tree traversal methods"""
    
    # Recursive Traversals
    def preorder_recursive(self, root):
        """Root → Left → Right"""
        if not root:
            return []
        
        result = []
        result.append(root.val)
        result.extend(self.preorder_recursive(root.left))
        result.extend(self.preorder_recursive(root.right))
        return result
    
    def inorder_recursive(self, root):
        """Left → Root → Right"""
        if not root:
            return []
        
        result = []
        result.extend(self.inorder_recursive(root.left))
        result.append(root.val)
        result.extend(self.inorder_recursive(root.right))
        return result
    
    def postorder_recursive(self, root):
        """Left → Right → Root"""
        if not root:
            return []
        
        result = []
        result.extend(self.postorder_recursive(root.left))
        result.extend(self.postorder_recursive(root.right))
        result.append(root.val)
        return result
    
    # Iterative Traversals
    def preorder_iterative(self, root):
        """Iterative preorder using stack"""
        if not root:
            return []
        
        result = []
        stack = [root]
        
        while stack:
            node = stack.pop()
            result.append(node.val)
            
            # Push right first so left is processed first
            if node.right:
                stack.append(node.right)
            if node.left:
                stack.append(node.left)
        
        return result
    
    def inorder_iterative(self, root):
        """Iterative inorder using stack"""
        result = []
        stack = []
        current = root
        
        while stack or current:
            # Go to leftmost node
            while current:
                stack.append(current)
                current = current.left
            
            # Current must be None here
            current = stack.pop()
            result.append(current.val)
            
            # Visit right subtree
            current = current.right
        
        return result
    
    def postorder_iterative(self, root):
        """Iterative postorder using two stacks"""
        if not root:
            return []
        
        stack1 = [root]
        stack2 = []
        
        # First stack for traversal
        while stack1:
            node = stack1.pop()
            stack2.append(node)
            
            if node.left:
                stack1.append(node.left)
            if node.right:
                stack1.append(node.right)
        
        # Second stack has nodes in reverse postorder
        return [node.val for node in reversed(stack2)]
```

### Breadth-First Traversal (BFS)

```python
from collections import deque

def level_order_traversal(root):
    """Level order traversal (BFS)"""
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(current_level)
    
    return result

def zigzag_level_order(root):
    """Zigzag level order traversal"""
    if not root:
        return []
    
    result = []
    queue = deque([root])
    left_to_right = True
    
    while queue:
        level_size = len(queue)
        current_level = deque()
        
        for _ in range(level_size):
            node = queue.popleft()
            
            if left_to_right:
                current_level.append(node.val)
            else:
                current_level.appendleft(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(list(current_level))
        left_to_right = not left_to_right
    
    return result

def vertical_order_traversal(root):
    """Vertical order traversal using column indexing"""
    if not root:
        return []
    
    from collections import defaultdict
    
    column_table = defaultdict(list)
    queue = deque([(root, 0)])  # (node, column)
    
    while queue:
        node, col = queue.popleft()
        column_table[col].append(node.val)
        
        if node.left:
            queue.append((node.left, col - 1))
        if node.right:
            queue.append((node.right, col + 1))
    
    # Sort by column and return values
    return [column_table[col] for col in sorted(column_table.keys())]
```

## Binary Search Tree (BST)

```mermaid
graph TD
    subgraph "BST Property"
        A[8] --> B[3]
        A --> C[10]
        B --> D[1]
        B --> E[6]
        C --> F[14]
        E --> G[4]
        E --> H[7]
        
        I["Left subtree < Root < Right subtree"]
    end
```

### BST Implementation

```python
class BinarySearchTree:
    """Binary Search Tree with all operations"""
    
    def __init__(self):
        self.root = None
    
    def insert(self, val):
        """Insert a value into BST"""
        self.root = self._insert_recursive(self.root, val)
    
    def _insert_recursive(self, node, val):
        """Helper method for recursive insertion"""
        if not node:
            return TreeNode(val)
        
        if val < node.val:
            node.left = self._insert_recursive(node.left, val)
        elif val > node.val:
            node.right = self._insert_recursive(node.right, val)
        
        return node
    
    def insert_iterative(self, val):
        """Iterative insertion"""
        if not self.root:
            self.root = TreeNode(val)
            return
        
        current = self.root
        while True:
            if val < current.val:
                if current.left:
                    current = current.left
                else:
                    current.left = TreeNode(val)
                    break
            else:
                if current.right:
                    current = current.right
                else:
                    current.right = TreeNode(val)
                    break
    
    def search(self, val):
        """Search for a value in BST"""
        return self._search_recursive(self.root, val)
    
    def _search_recursive(self, node, val):
        """Helper method for recursive search"""
        if not node or node.val == val:
            return node
        
        if val < node.val:
            return self._search_recursive(node.left, val)
        return self._search_recursive(node.right, val)
    
    def delete(self, val):
        """Delete a value from BST"""
        self.root = self._delete_recursive(self.root, val)
    
    def _delete_recursive(self, node, val):
        """Helper method for recursive deletion"""
        if not node:
            return node
        
        if val < node.val:
            node.left = self._delete_recursive(node.left, val)
        elif val > node.val:
            node.right = self._delete_recursive(node.right, val)
        else:
            # Node with only one child or no child
            if not node.left:
                return node.right
            elif not node.right:
                return node.left
            
            # Node with two children
            # Get inorder successor (smallest in right subtree)
            min_node = self._find_min(node.right)
            node.val = min_node.val
            
            # Delete the inorder successor
            node.right = self._delete_recursive(node.right, min_node.val)
        
        return node
    
    def _find_min(self, node):
        """Find minimum value node in subtree"""
        current = node
        while current.left:
            current = current.left
        return current
    
    def _find_max(self, node):
        """Find maximum value node in subtree"""
        current = node
        while current.right:
            current = current.right
        return current
    
    def is_valid_bst(self, node=None, min_val=float('-inf'), max_val=float('inf')):
        """Validate if tree is a valid BST"""
        if node is None:
            node = self.root
        
        if not node:
            return True
        
        if node.val <= min_val or node.val >= max_val:
            return False
        
        return (self.is_valid_bst(node.left, min_val, node.val) and
                self.is_valid_bst(node.right, node.val, max_val))
    
    def inorder_successor(self, node):
        """Find inorder successor of a node"""
        if node.right:
            return self._find_min(node.right)
        
        successor = None
        current = self.root
        
        while current:
            if node.val < current.val:
                successor = current
                current = current.left
            elif node.val > current.val:
                current = current.right
            else:
                break
        
        return successor
    
    def lowest_common_ancestor(self, p, q):
        """Find LCA of two nodes in BST"""
        current = self.root
        
        while current:
            if p.val < current.val and q.val < current.val:
                current = current.left
            elif p.val > current.val and q.val > current.val:
                current = current.right
            else:
                return current
        
        return None
```

## Balanced Trees

### AVL Tree

```mermaid
graph TD
    subgraph "AVL Tree Rotations"
        A[Unbalanced] --> B[Left Rotation]
        A --> C[Right Rotation]
        A --> D[Left-Right Rotation]
        A --> E[Right-Left Rotation]
    end
```

```python
class AVLNode:
    """AVL Tree node with height"""
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.height = 1

class AVLTree:
    """Self-balancing AVL Tree"""
    
    def __init__(self):
        self.root = None
    
    def height(self, node):
        """Get height of node"""
        if not node:
            return 0
        return node.height
    
    def balance_factor(self, node):
        """Calculate balance factor"""
        if not node:
            return 0
        return self.height(node.left) - self.height(node.right)
    
    def update_height(self, node):
        """Update height of node"""
        if not node:
            return 0
        node.height = 1 + max(self.height(node.left), self.height(node.right))
        return node.height
    
    def rotate_right(self, y):
        """Right rotation"""
        x = y.left
        T2 = x.right
        
        # Perform rotation
        x.right = y
        y.left = T2
        
        # Update heights
        self.update_height(y)
        self.update_height(x)
        
        return x
    
    def rotate_left(self, x):
        """Left rotation"""
        y = x.right
        T2 = y.left
        
        # Perform rotation
        y.left = x
        x.right = T2
        
        # Update heights
        self.update_height(x)
        self.update_height(y)
        
        return y
    
    def insert(self, val):
        """Insert value maintaining AVL property"""
        self.root = self._insert_recursive(self.root, val)
    
    def _insert_recursive(self, node, val):
        """Recursive insertion with balancing"""
        # Standard BST insertion
        if not node:
            return AVLNode(val)
        
        if val < node.val:
            node.left = self._insert_recursive(node.left, val)
        elif val > node.val:
            node.right = self._insert_recursive(node.right, val)
        else:
            return node  # No duplicates
        
        # Update height
        self.update_height(node)
        
        # Get balance factor
        balance = self.balance_factor(node)
        
        # Left-Left case
        if balance > 1 and val < node.left.val:
            return self.rotate_right(node)
        
        # Right-Right case
        if balance < -1 and val > node.right.val:
            return self.rotate_left(node)
        
        # Left-Right case
        if balance > 1 and val > node.left.val:
            node.left = self.rotate_left(node.left)
            return self.rotate_right(node)
        
        # Right-Left case
        if balance < -1 and val < node.right.val:
            node.right = self.rotate_right(node.right)
            return self.rotate_left(node)
        
        return node
    
    def delete(self, val):
        """Delete value maintaining AVL property"""
        self.root = self._delete_recursive(self.root, val)
    
    def _delete_recursive(self, node, val):
        """Recursive deletion with balancing"""
        if not node:
            return node
        
        # Standard BST deletion
        if val < node.val:
            node.left = self._delete_recursive(node.left, val)
        elif val > node.val:
            node.right = self._delete_recursive(node.right, val)
        else:
            if not node.left:
                return node.right
            elif not node.right:
                return node.left
            
            # Node with two children
            temp = self._get_min_value_node(node.right)
            node.val = temp.val
            node.right = self._delete_recursive(node.right, temp.val)
        
        if not node:
            return node
        
        # Update height
        self.update_height(node)
        
        # Rebalance
        balance = self.balance_factor(node)
        
        # Left-Left case
        if balance > 1 and self.balance_factor(node.left) >= 0:
            return self.rotate_right(node)
        
        # Left-Right case
        if balance > 1 and self.balance_factor(node.left) < 0:
            node.left = self.rotate_left(node.left)
            return self.rotate_right(node)
        
        # Right-Right case
        if balance < -1 and self.balance_factor(node.right) <= 0:
            return self.rotate_left(node)
        
        # Right-Left case
        if balance < -1 and self.balance_factor(node.right) > 0:
            node.right = self.rotate_right(node.right)
            return self.rotate_left(node)
        
        return node
    
    def _get_min_value_node(self, node):
        """Get node with minimum value"""
        current = node
        while current.left:
            current = current.left
        return current
```

## Special Trees

### Heap (Binary Heap)

```mermaid
graph TD
    subgraph "Max Heap Property"
        A[50] --> B[30]
        A --> C[40]
        B --> D[10]
        B --> E[20]
        C --> F[15]
        C --> G[35]
        
        H["Parent ≥ Children"]
    end
```

```python
class MinHeap:
    """Min Heap implementation"""
    
    def __init__(self):
        self.heap = []
    
    def parent(self, i):
        return (i - 1) // 2
    
    def left_child(self, i):
        return 2 * i + 1
    
    def right_child(self, i):
        return 2 * i + 2
    
    def insert(self, val):
        """Insert value into heap"""
        self.heap.append(val)
        self._heapify_up(len(self.heap) - 1)
    
    def _heapify_up(self, i):
        """Maintain heap property upward"""
        parent = self.parent(i)
        
        if i > 0 and self.heap[i] < self.heap[parent]:
            self.heap[i], self.heap[parent] = self.heap[parent], self.heap[i]
            self._heapify_up(parent)
    
    def extract_min(self):
        """Remove and return minimum element"""
        if not self.heap:
            return None
        
        if len(self.heap) == 1:
            return self.heap.pop()
        
        min_val = self.heap[0]
        self.heap[0] = self.heap.pop()
        self._heapify_down(0)
        
        return min_val
    
    def _heapify_down(self, i):
        """Maintain heap property downward"""
        smallest = i
        left = self.left_child(i)
        right = self.right_child(i)
        
        if left < len(self.heap) and self.heap[left] < self.heap[smallest]:
            smallest = left
        
        if right < len(self.heap) and self.heap[right] < self.heap[smallest]:
            smallest = right
        
        if smallest != i:
            self.heap[i], self.heap[smallest] = self.heap[smallest], self.heap[i]
            self._heapify_down(smallest)
    
    def peek(self):
        """Get minimum without removing"""
        return self.heap[0] if self.heap else None
    
    def size(self):
        """Get heap size"""
        return len(self.heap)

# Using Python's heapq module
import heapq

def heap_operations_example():
    """Example using Python's heapq"""
    # Min heap by default
    heap = []
    
    # Insert
    heapq.heappush(heap, 5)
    heapq.heappush(heap, 3)
    heapq.heappush(heap, 7)
    
    # Extract min
    min_val = heapq.heappop(heap)
    
    # Convert list to heap
    arr = [3, 1, 4, 1, 5, 9]
    heapq.heapify(arr)  # O(n) time
    
    # Get k smallest elements
    k = 3
    k_smallest = heapq.nsmallest(k, arr)
    
    # For max heap, negate values
    max_heap = []
    heapq.heappush(max_heap, -5)
    heapq.heappush(max_heap, -3)
    max_val = -heapq.heappop(max_heap)
    
    return min_val, k_smallest, max_val
```

### Trie (Prefix Tree)

```mermaid
graph TD
    subgraph "Trie Structure"
        A[Root] --> B[c]
        A --> D[d]
        B --> E[a]
        E --> F[t*]
        E --> G[r]
        G --> H[s*]
        D --> I[o]
        I --> J[g*]
        
        K["Words: cat, cars, dog"]
    end
```

```python
class TrieNode:
    """Trie node structure"""
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False

class Trie:
    """Trie (Prefix Tree) implementation"""
    
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        """Insert word into trie"""
        node = self.root
        
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        
        node.is_end_of_word = True
    
    def search(self, word):
        """Search for complete word"""
        node = self.root
        
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        
        return node.is_end_of_word
    
    def starts_with(self, prefix):
        """Check if any word starts with prefix"""
        node = self.root
        
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        
        return True
    
    def delete(self, word):
        """Delete word from trie"""
        def _delete_recursive(node, word, index):
            if index == len(word):
                if not node.is_end_of_word:
                    return False
                node.is_end_of_word = False
                return len(node.children) == 0
            
            char = word[index]
            if char not in node.children:
                return False
            
            should_delete = _delete_recursive(node.children[char], word, index + 1)
            
            if should_delete:
                del node.children[char]
                return not node.is_end_of_word and len(node.children) == 0
            
            return False
        
        _delete_recursive(self.root, word, 0)
    
    def auto_complete(self, prefix):
        """Find all words with given prefix"""
        node = self.root
        
        # Navigate to prefix end
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        
        # Find all words from this node
        results = []
        self._dfs_words(node, prefix, results)
        return results
    
    def _dfs_words(self, node, path, results):
        """DFS to find all words from node"""
        if node.is_end_of_word:
            results.append(path)
        
        for char, child_node in node.children.items():
            self._dfs_words(child_node, path + char, results)
```

### Segment Tree

```python
class SegmentTree:
    """Segment Tree for range queries"""
    
    def __init__(self, arr):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)
        self.build(arr, 0, 0, self.n - 1)
    
    def build(self, arr, node, start, end):
        """Build segment tree"""
        if start == end:
            self.tree[node] = arr[start]
        else:
            mid = (start + end) // 2
            left_child = 2 * node + 1
            right_child = 2 * node + 2
            
            self.build(arr, left_child, start, mid)
            self.build(arr, right_child, mid + 1, end)
            
            self.tree[node] = self.tree[left_child] + self.tree[right_child]
    
    def query(self, l, r):
        """Query sum in range [l, r]"""
        return self._query_recursive(0, 0, self.n - 1, l, r)
    
    def _query_recursive(self, node, start, end, l, r):
        """Recursive query helper"""
        if r < start or l > end:
            return 0
        
        if l <= start and end <= r:
            return self.tree[node]
        
        mid = (start + end) // 2
        left_child = 2 * node + 1
        right_child = 2 * node + 2
        
        left_sum = self._query_recursive(left_child, start, mid, l, r)
        right_sum = self._query_recursive(right_child, mid + 1, end, l, r)
        
        return left_sum + right_sum
    
    def update(self, idx, val):
        """Update value at index"""
        self._update_recursive(0, 0, self.n - 1, idx, val)
    
    def _update_recursive(self, node, start, end, idx, val):
        """Recursive update helper"""
        if start == end:
            self.tree[node] = val
        else:
            mid = (start + end) // 2
            left_child = 2 * node + 1
            right_child = 2 * node + 2
            
            if idx <= mid:
                self._update_recursive(left_child, start, mid, idx, val)
            else:
                self._update_recursive(right_child, mid + 1, end, idx, val)
            
            self.tree[node] = self.tree[left_child] + self.tree[right_child]
```

## Tree Problems and Patterns

### Tree Properties

```python
def tree_height(root):
    """Calculate height of tree"""
    if not root:
        return 0
    
    left_height = tree_height(root.left)
    right_height = tree_height(root.right)
    
    return 1 + max(left_height, right_height)

def count_nodes(root):
    """Count total nodes in tree"""
    if not root:
        return 0
    
    return 1 + count_nodes(root.left) + count_nodes(root.right)

def is_balanced(root):
    """Check if tree is height-balanced"""
    def check_balance(node):
        if not node:
            return True, 0
        
        left_balanced, left_height = check_balance(node.left)
        if not left_balanced:
            return False, 0
        
        right_balanced, right_height = check_balance(node.right)
        if not right_balanced:
            return False, 0
        
        # Check if current node is balanced
        is_balanced = abs(left_height - right_height) <= 1
        height = 1 + max(left_height, right_height)
        
        return is_balanced, height
    
    balanced, _ = check_balance(root)
    return balanced

def diameter(root):
    """Find diameter (longest path) of tree"""
    def diameter_helper(node):
        if not node:
            return 0, 0
        
        left_height, left_diameter = diameter_helper(node.left)
        right_height, right_diameter = diameter_helper(node.right)
        
        # Height of current node
        height = 1 + max(left_height, right_height)
        
        # Diameter passing through current node
        current_diameter = left_height + right_height
        
        # Maximum diameter
        max_diameter = max(current_diameter, left_diameter, right_diameter)
        
        return height, max_diameter
    
    _, max_diameter = diameter_helper(root)
    return max_diameter

def is_symmetric(root):
    """Check if tree is symmetric"""
    def is_mirror(t1, t2):
        if not t1 and not t2:
            return True
        if not t1 or not t2:
            return False
        
        return (t1.val == t2.val and
                is_mirror(t1.left, t2.right) and
                is_mirror(t1.right, t2.left))
    
    if not root:
        return True
    return is_mirror(root.left, root.right)
```

### Path Problems

```python
def has_path_sum(root, target_sum):
    """Check if root-to-leaf path with sum exists"""
    if not root:
        return False
    
    if not root.left and not root.right:
        return root.val == target_sum
    
    remaining = target_sum - root.val
    return (has_path_sum(root.left, remaining) or 
            has_path_sum(root.right, remaining))

def all_paths(root):
    """Find all root-to-leaf paths"""
    if not root:
        return []
    
    def dfs(node, path, result):
        if not node:
            return
        
        path.append(node.val)
        
        if not node.left and not node.right:
            result.append(path[:])
        else:
            dfs(node.left, path, result)
            dfs(node.right, path, result)
        
        path.pop()
    
    result = []
    dfs(root, [], result)
    return result

def max_path_sum(root):
    """Find maximum path sum (can start/end anywhere)"""
    def max_gain(node):
        nonlocal max_sum
        
        if not node:
            return 0
        
        # Max sum from left and right subtrees
        left_gain = max(max_gain(node.left), 0)
        right_gain = max(max_gain(node.right), 0)
        
        # Max path sum including current node
        current_max = node.val + left_gain + right_gain
        
        # Update global maximum
        max_sum = max(max_sum, current_max)
        
        # Return max gain if we continue path through parent
        return node.val + max(left_gain, right_gain)
    
    max_sum = float('-inf')
    max_gain(root)
    return max_sum
```

### Construction Problems

```python
def build_tree_from_preorder_inorder(preorder, inorder):
    """Construct tree from preorder and inorder traversals"""
    if not preorder or not inorder:
        return None
    
    root = TreeNode(preorder[0])
    mid = inorder.index(preorder[0])
    
    root.left = build_tree_from_preorder_inorder(
        preorder[1:mid+1], 
        inorder[:mid]
    )
    root.right = build_tree_from_preorder_inorder(
        preorder[mid+1:], 
        inorder[mid+1:]
    )
    
    return root

def serialize(root):
    """Serialize tree to string"""
    def preorder(node):
        if not node:
            vals.append("None")
        else:
            vals.append(str(node.val))
            preorder(node.left)
            preorder(node.right)
    
    vals = []
    preorder(root)
    return ','.join(vals)

def deserialize(data):
    """Deserialize string to tree"""
    def build():
        val = next(vals)
        if val == "None":
            return None
        
        node = TreeNode(int(val))
        node.left = build()
        node.right = build()
        return node
    
    vals = iter(data.split(','))
    return build()
```

### Lowest Common Ancestor

```python
def lowest_common_ancestor(root, p, q):
    """Find LCA of two nodes"""
    if not root or root == p or root == q:
        return root
    
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    
    if left and right:
        return root
    
    return left if left else right

def distance_between_nodes(root, p, q):
    """Find distance between two nodes"""
    def find_lca(node, p, q):
        if not node or node == p or node == q:
            return node
        
        left = find_lca(node.left, p, q)
        right = find_lca(node.right, p, q)
        
        if left and right:
            return node
        return left if left else right
    
    def distance_from_lca(node, target, dist):
        if not node:
            return -1
        if node == target:
            return dist
        
        left = distance_from_lca(node.left, target, dist + 1)
        if left != -1:
            return left
        
        return distance_from_lca(node.right, target, dist + 1)
    
    lca = find_lca(root, p, q)
    dist_p = distance_from_lca(lca, p, 0)
    dist_q = distance_from_lca(lca, q, 0)
    
    return dist_p + dist_q
```

## Tree Traversal Patterns

```mermaid
flowchart TD
    A[Tree Problem] --> B{Traversal Type?}
    B --> C[DFS]
    B --> D[BFS]
    
    C --> E[Preorder: Root first]
    C --> F[Inorder: Sorted in BST]
    C --> G[Postorder: Children first]
    
    D --> H[Level Order: Level by level]
    D --> I[Zigzag: Alternating direction]
    D --> J[Vertical: Column wise]
    
    K[Choose Based On]
    K --> L[Need sorted order? → Inorder]
    K --> M[Process children first? → Postorder]
    K --> N[Level-wise processing? → BFS]
    K --> O[Path problems? → DFS]
```

## Complexity Analysis

| Operation | Binary Tree | BST (Balanced) | BST (Skewed) | AVL Tree | Heap |
|-----------|------------|----------------|--------------|----------|------|
| Search | O(n) | O(log n) | O(n) | O(log n) | O(n) |
| Insert | O(n) | O(log n) | O(n) | O(log n) | O(log n) |
| Delete | O(n) | O(log n) | O(n) | O(log n) | O(log n) |
| Find Min/Max | O(n) | O(log n) | O(n) | O(log n) | O(1) for min |
| Traversal | O(n) | O(n) | O(n) | O(n) | O(n) |
| Space | O(n) | O(n) | O(n) | O(n) | O(n) |

## Common Interview Problems

```mermaid
mindmap
  root((Tree Problems))
    Traversal
      Level Order
      Zigzag Level
      Vertical Order
      Boundary Traversal
    Properties
      Height/Depth
      Diameter
      Is Balanced
      Is Symmetric
    Path
      Path Sum
      All Paths
      Max Path Sum
      LCA
    Construction
      From Traversals
      Serialize/Deserialize
      Clone Tree
    BST
      Validate BST
      Kth Smallest
      Successor/Predecessor
      Convert to DLL
    Special
      Trie Problems
      Segment Tree
      Fenwick Tree
```