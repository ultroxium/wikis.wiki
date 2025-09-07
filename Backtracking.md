
>Backtracking is a **general algorithmic technique** for solving problems by incrementally building candidates and abandoning (backtracking) as soon as we realize the candidate cannot lead to a valid solution.  

It is essentially **DFS with undoing steps**.

---

## How Backtracking Works

```mermaid
flowchart TD
    A["Start with empty state"] --> B["Choose a candidate"]
    B --> C{Is candidate valid?}
    C -->|Yes| D[Recurse further]
    C -->|No| E["Backtrack (undo choice)"]
    D --> F{Solution found?}
    F -->|Yes| G["Record solution"]
    F -->|No| B
```

**Steps:**

1. Choose → make a decision.
2. Explore → recurse deeper.
3. Unchoose → undo the decision and try the next option.

---

## Example 1: N-Queens Problem

Place `n` queens on a chessboard so no two attack each other.

```python
def solve_n_queens(n):
    board = [["."] * n for _ in range(n)]
    solutions = []
    cols, diag1, diag2 = set(), set(), set()

    def backtrack(row):
        if row == n:
            solutions.append(["".join(r) for r in board])
            return

        for c in range(n):
            if c in cols or (row - c) in diag1 or (row + c) in diag2:
                continue

            # choose
            board[row][c] = "Q"
            cols.add(c); diag1.add(row - c); diag2.add(row + c)

            # explore
            backtrack(row + 1)

            # unchoose
            board[row][c] = "."
            cols.remove(c); diag1.remove(row - c); diag2.remove(row + c)

    backtrack(0)
    return solutions

print(solve_n_queens(4))
```

### Visualization

```mermaid
graph TD
    A[Row 0] --> B[Try col 0 ❌]
    A --> C[Try col 1 ✅]
    C --> D[Row 1...]
    D --> E[Continue until placed all queens]
    E --> F[Solution Found]
```

---

## Example 2: Subsets (Power Set)

Generate all subsets of a list.

```python
def subsets(nums):
    res, path = [], []

    def backtrack(i):
        if i == len(nums):
            res.append(path[:])
            return
        # Exclude nums[i]
        backtrack(i + 1)
        # Include nums[i]
        path.append(nums[i])
        backtrack(i + 1)
        path.pop()

    backtrack(0)
    return res

print(subsets([1, 2, 3]))
```

### Visualization

```mermaid
graph TD
    A[Start] --> B[1 excluded]
    A --> C[1 included]
    B --> D[2 excluded]
    B --> E[2 included]
    C --> F[2 excluded]
    C --> G[2 included]
```

---

## Example 3: Word Search in a Grid

Check if a word exists in a 2D board.

```python
def exist(board, word):
    rows, cols = len(board), len(board[0])

    def backtrack(r, c, i):
        if i == len(word): return True
        if r < 0 or c < 0 or r >= rows or c >= cols: return False
        if board[r][c] != word[i]: return False

        tmp, board[r][c] = board[r][c], "#"
        found = (
            backtrack(r+1, c, i+1) or
            backtrack(r-1, c, i+1) or
            backtrack(r, c+1, i+1) or
            backtrack(r, c-1, i+1)
        )
        board[r][c] = tmp
        return found

    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True
    return False

grid = [
  ["A","B","C","E"],
  ["S","F","C","S"],
  ["A","D","E","E"]
]
print(exist(grid, "ABCCED"))  # True
```

---

## When to Use Backtracking

* Generating all combinations/permutations
* Solving puzzles (Sudoku, N-Queens, Word Search)
* Constraint satisfaction (graph coloring, crosswords)
* Searching paths in mazes or graphs
