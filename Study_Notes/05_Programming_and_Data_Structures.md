# B1. Programming and Data Structures

> Part B ka sabse core topic. Concepts + complexities + output-based questions aate hain.

---

## 1. Programming Fundamentals

### Language types
| Type | Example | Note |
|---|---|---|
| Machine language | 0/1 binary | CPU directly samajhta hai |
| Assembly | MOV, ADD | **Assembler** se machine code |
| High-level | C, Java, Python | Compiler/Interpreter chahiye |

- **Compiler:** poora program ek saath translate (C, C++) → fast execution, errors end me
- **Interpreter:** line-by-line (Python, JavaScript) → slow, error turant
- **Java:** compile → **bytecode** → **JVM** interpret/JIT ("Write Once, Run Anywhere")
- **Linker** (object files jodta hai), **Loader** (program ko memory me load karta hai)

### Paradigms
- **Procedural** – C (functions)
- **Object-Oriented** – Java, C++, Python
- **Functional** – Haskell, Lisp
- **Declarative/Logic** – SQL, Prolog

### Data types & variables
- **Primitive:** int, float, double, char, boolean
- C sizes (typical 32/64-bit): char = 1 byte, int = 4, float = 4, double = 8
- Java: byte 1, short 2, int 4, long 8, float 4, double 8, char **2** (Unicode), boolean
- **Variable scope:** local, global, static
- **Constants:** `const` (C/C++), `final` (Java)

### Operators
- Arithmetic (+ − * / %), Relational (== != < >), Logical (&& || !), Bitwise (& | ^ ~ << >>), Assignment, Ternary (`?:`)
- **i++ vs ++i:** post-increment pehle value use phir badhata; pre-increment pehle badhata
- `5 / 2 = 2` (integer division), `5 % 2 = 1`
- Left shift `x << 1` = x × 2; right shift `x >> 1` = x / 2

---

## 2. Control Structures

- **Sequence** → seedha line-by-line
- **Selection:** `if`, `if-else`, `else-if ladder`, `switch` (switch me `break` bhoolne par **fall-through**)
- **Iteration:** `for`, `while` (entry-controlled), `do-while` (**exit-controlled → kam se kam 1 baar chalta hai**)
- **Jump:** `break` (loop se bahar), `continue` (next iteration), `return`, `goto`

```c
for (int i = 0; i < 5; i++) {
    if (i == 3) continue;   // 3 skip
    printf("%d ", i);       // Output: 0 1 2 4
}
```

---

## 3. Functions and Modular Programming

- **Function:** reusable block — declaration (prototype), definition, call
- **Call by Value:** copy jaati hai, original nahi badalta
- **Call by Reference:** address jaata hai (pointers), original badal sakta hai
- **Recursion:** function khud ko call kare — **base case** zaroori, warna **stack overflow**
- **Modular programming benefits:** reusability, readability, easy debugging, team work
- **Inline function** (C++) – call overhead kam
- **Storage classes (C):** auto, register, static, extern

---

## 4. Arrays and Strings

- **Array:** same type ke elements, **contiguous memory**, index 0 se
- Address of A[i] = Base + i × size
- 2D array (row-major): A[i][j] = Base + (i × cols + j) × size
- **String in C:** char array ending with `'\0'` (null character)
  - `strlen`, `strcpy`, `strcat`, `strcmp` (`<string.h>`)
- **Java String:** **immutable**; mutable ke liye `StringBuilder` (fast, not thread-safe) / `StringBuffer` (thread-safe)
- Array access O(1), insert/delete O(n)

---

## 5. Object-Oriented Programming (OOP)

| Concept | Meaning | Example |
|---|---|---|
| **Class** | Blueprint | `class Car` |
| **Object** | Class ka instance | `Car c = new Car();` |
| **Encapsulation** | Data + methods ek saath, data hiding (private + getters/setters) | |
| **Abstraction** | Sirf zaroori cheezein dikhana (abstract class, interface) | ATM |
| **Inheritance** | Child class parent ke properties le | `class Dog extends Animal` |
| **Polymorphism** | Ek naam, kai roop | |

- **Polymorphism types:**
  - **Compile-time (static):** Method **overloading** (same name, different parameters), operator overloading (C++)
  - **Run-time (dynamic):** Method **overriding** (child parent ka method redefine kare), virtual functions
- **Inheritance types:** Single, Multilevel, Hierarchical, Multiple, Hybrid
  - **Java multiple inheritance classes se support nahi** (diamond problem) → **interfaces** se hota hai
- **Constructor:** object banne par auto call, class jaisa naam, no return type; **Destructor** (C++ `~ClassName`); Java me **Garbage Collector**
- **Access modifiers (Java):** `private` (class) < default (package) < `protected` (package + subclass) < `public` (sab jagah)
- **Abstract class vs Interface:**
  | Abstract class | Interface |
  |---|---|
  | Abstract + concrete methods | Abstract methods (Java 8+ default/static bhi) |
  | Constructor ho sakta hai | Constructor nahi |
  | `extends` (single) | `implements` (multiple) |
- `this` (current object), `super` (parent), `static` (class-level), `final` (no change/override/inherit)

---

## 6. Exception Handling

- **Error vs Exception:** Error = serious (OutOfMemoryError, StackOverflowError) — handle nahi karte; Exception = handle kar sakte hain
- **Checked** (compile time – IOException, SQLException) vs **Unchecked** (runtime – NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException)
- Keywords: **try, catch, finally, throw, throws**
  - `finally` **hamesha chalta hai** (exception aaye ya na aaye)
  - `throw` – exception manually phenkna; `throws` – method signature me declare
- Python: `try / except / else / finally`, `raise`

```java
try {
    int x = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Divide by zero");
} finally {
    System.out.println("Always runs");
}
```

---

## 7. Programming Best Practices

- Meaningful names, consistent indentation, comments (kyun, kya nahi)
- **DRY** (Don't Repeat Yourself), **KISS** (Keep It Simple), **YAGNI** (You Aren't Gonna Need It)
- **SOLID principles:**
  - **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion
- Code review, unit testing, version control (Git), input validation, error handling
- Avoid hard-coding passwords/secrets

---

## 8. Data Structures

### Classification
```
Data Structures
├── Linear: Array, Linked List, Stack, Queue
└── Non-linear: Tree, Graph
```
- **Static** (array – fixed size) vs **Dynamic** (linked list – runtime me size badle)

### 8.1 Recursion
- Har call **stack** me jaata hai
- Factorial: `fact(n) = n × fact(n−1)`, base `fact(0) = 1`
- Fibonacci recursive = O(2ⁿ), DP se O(n)
- **Tail recursion:** recursive call aakhri statement ho
- **Tower of Hanoi:** n disks → **2ⁿ − 1 moves**

### 8.2 Stack — **LIFO** (Last In First Out)
- Operations: **push, pop, peek/top, isEmpty** — sab **O(1)**
- Overflow (full par push), Underflow (empty par pop)
- **Applications:** function calls, undo, browser back, **expression conversion & evaluation**, balanced parentheses, recursion, DFS
- **Infix → Postfix:** `A + B * C` → `A B C * +`
  - Precedence: `^` > `* /` > `+ −`
- **Prefix (Polish):** `+ A * B C`; Postfix = Reverse Polish

### 8.3 Queue — **FIFO** (First In First Out)
- **enqueue** (rear), **dequeue** (front) — O(1)
- **Types:**
  - Simple queue
  - **Circular queue** — wasted space problem solve; rear = (rear + 1) % size
  - **Priority queue** — priority ke hisaab se (heap se implement)
  - **Deque** (double-ended) — dono ends se insert/delete
- **Applications:** CPU scheduling, printer spooling, BFS, buffering

### 8.4 Linked List
- Nodes = **data + pointer (next)**; non-contiguous memory
- **Types:** Singly, **Doubly** (prev + next), **Circular** (last → first)
- Access O(n), insert/delete at head **O(1)** (agar position pata ho)
- Array vs Linked List:
  | Array | Linked List |
  |---|---|
  | Random access O(1) | Sequential O(n) |
  | Fixed size | Dynamic |
  | Insert/delete costly | Easy |
  | Less memory | Extra pointer memory |

### 8.5 Trees
- **Terms:** Root, parent, child, leaf (no child), siblings, **height** (root se deepest leaf), **depth**, degree, subtree
- **Binary Tree:** har node ke max 2 children
  - Max nodes at level l = **2ˡ** (root level 0)
  - Max nodes in tree of height h = **2ʰ⁺¹ − 1**
  - n nodes → **n − 1 edges**
  - **Full/Strict:** har node ke 0 ya 2 children; **Complete:** sab levels full, last left se; **Perfect:** sab full
- **Traversals:**
  - **Inorder:** Left → Root → Right (BST me **sorted order** deta hai)
  - **Preorder:** Root → Left → Right
  - **Postorder:** Left → Right → Root
  - **Level order:** BFS (queue)

```
        A
       / \
      B   C
     / \
    D   E
Inorder:   D B E A C
Preorder:  A B D E C
Postorder: D E B C A
```

### 8.6 Binary Search Tree (BST)
- Left subtree < root < right subtree
- Search/insert/delete: **average O(log n)**, **worst O(n)** (skewed tree)
- **Balanced BSTs:** **AVL tree** (balance factor −1, 0, +1; rotations LL, RR, LR, RL), Red-Black tree → guaranteed O(log n)
- **B-Tree / B+ Tree** → databases & file systems me indexing

### 8.7 Binary Heap
- **Complete binary tree** + heap property
  - **Max-heap:** parent ≥ children (root = max)
  - **Min-heap:** parent ≤ children (root = min)
- Array me store: node i ke children = **2i + 1, 2i + 2**; parent = (i − 1)/2 (0-indexed)
- Insert/delete: **O(log n)**; get max/min: **O(1)**; build heap: **O(n)**
- Use: **Priority queue, Heap sort**, Dijkstra

### 8.8 Graphs
- G = (V, E); **directed / undirected**, **weighted / unweighted**, cyclic / acyclic (**DAG**)
- **Representation:**
  - **Adjacency matrix** — V × V, space O(V²), edge check O(1)
  - **Adjacency list** — space O(V + E), sparse graph ke liye better
- **Traversal:**
  - **BFS** — **Queue**, level-wise, shortest path (unweighted)
  - **DFS** — **Stack/recursion**, cycle detection, topological sort
  - Dono: O(V + E)
- Undirected complete graph edges = **n(n − 1)/2**
- **Algorithms:**
  - Shortest path: **Dijkstra** (no negative weights), **Bellman-Ford** (negative allowed), **Floyd-Warshall** (all pairs)
  - **Minimum Spanning Tree:** **Prim's**, **Kruskal's** (MST me V − 1 edges)
  - **Topological sort** (DAG)

---

## 9. Searching, Sorting & Hashing

### Searching
| Algorithm | Best | Average | Worst | Condition |
|---|---|---|---|---|
| **Linear search** | O(1) | O(n) | O(n) | Koi nahi |
| **Binary search** | O(1) | O(log n) | O(log n) | **Sorted array zaroori** |

### Sorting
| Algorithm | Best | Average | Worst | Space | Stable? | Method |
|---|---|---|---|---|---|---|
| **Bubble** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Adjacent swap |
| **Selection** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Min select karke swap (minimum swaps) |
| **Insertion** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Nearly sorted ke liye best |
| **Merge** | O(n log n) | O(n log n) | O(n log n) | **O(n)** | ✅ | Divide & conquer |
| **Quick** | O(n log n) | O(n log n) | **O(n²)** | O(log n) | ❌ | Pivot; practically fastest |
| **Heap** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | Heap |
| **Counting / Radix** | O(n + k) | | | O(k) | ✅ | Non-comparison |

- **Stable sort:** equal elements ka relative order same rehta hai
- **In-place:** extra memory O(1)
- Comparison-based sort ka lower bound = **O(n log n)**

### Hashing
- Key → **hash function** → index; average **O(1)** search
- **Collision** (do keys same index) handle karne ke tareeke:
  - **Chaining** (linked list at each slot)
  - **Open addressing:** **Linear probing**, **Quadratic probing**, **Double hashing**
- **Load factor** α = n / table size
- Hash function: h(k) = k mod m (m prime ho to better)
- Use: dictionaries, database indexing, caches, password storage (cryptographic hash alag cheez hai)

---

## 10. Time & Space Complexity (Big-O)

- **Big-O (O):** upper bound / **worst case**
- **Omega (Ω):** lower bound / best case
- **Theta (Θ):** tight bound / average-exact

**Order (fast → slow):**
**O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)**

| Complexity | Example |
|---|---|
| O(1) | Array access, stack push/pop |
| O(log n) | Binary search, BST (balanced) |
| O(n) | Linear search, single loop |
| O(n log n) | Merge sort, heap sort |
| O(n²) | Nested loops, bubble sort |
| O(2ⁿ) | Recursive Fibonacci, subsets |
| O(n!) | Permutations, brute-force TSP |

```c
for (i = 0; i < n; i++)          // O(n²)
    for (j = 0; j < n; j++) ...
for (i = 1; i < n; i = i * 2)    // O(log n)
```

---

## 11. Basic Dynamic Programming (Concept only)

- Bade problem ko **overlapping subproblems** me todo, results **store** karo (dobara calculate na karna pade)
- Do conditions: **Optimal substructure** + **Overlapping subproblems**
- **Memoization** (top-down, recursion + cache) vs **Tabulation** (bottom-up, table)
- **Examples:** Fibonacci, **0/1 Knapsack**, Longest Common Subsequence (LCS), Matrix chain multiplication, Coin change, Floyd-Warshall
- **Greedy vs DP:** Greedy har step par best local choice (Fractional knapsack, Kruskal, Huffman); DP sab options consider karta hai
- **Divide & Conquer vs DP:** D&C me subproblems independent (merge sort); DP me overlapping

---

## 12. Basic Design Patterns (Awareness)

- **Design pattern** = common problem ka reusable solution; **Gang of Four (GoF)** – 23 patterns
- **3 categories:**
  - **Creational** – object creation: Singleton, Factory, Abstract Factory, Builder, Prototype
  - **Structural** – composition: Adapter, Decorator, Facade, Proxy, Composite
  - **Behavioral** – interaction: Observer, Strategy, Command, Iterator, MVC-related
- **Singleton:** class ka **sirf ek instance**, global access point
  - Private constructor + static `getInstance()` method
  - Use: logger, configuration, DB connection pool
- **Factory:** object creation logic ek method/class me — client ko exact class pata nahi hona chahiye
  - `ShapeFactory.getShape("circle")` → Circle object
- **MVC (Model-View-Controller):** architectural pattern (web apps)

---

## 🎯 Practice MCQs

1. Stack kis principle par? → **LIFO**
2. Binary search ki worst-case complexity? → **O(log n)**
3. Inorder traversal of BST deta hai? → **Sorted order**
4. Kaunsa sort worst case me bhi O(n log n)? → **Merge sort / Heap sort**
5. BFS kis data structure use karta hai? → **Queue**
6. Method overloading kis type ka polymorphism? → **Compile-time**
7. `finally` block kab chalta hai? → **Hamesha**
8. Java me multiple inheritance kaise? → **Interfaces**
9. Postfix of (A + B) * C? → **A B + C ***
10. n disks Tower of Hanoi moves? → **2ⁿ − 1**
11. Singleton pattern kis category me? → **Creational**
12. Complete undirected graph with 6 vertices me edges? → 6×5/2 = **15**

---

**⏭️ Next:** [06_Software_Engineering_and_App_Development.md](06_Software_Engineering_and_App_Development.md)
