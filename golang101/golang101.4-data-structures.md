# Go 101.4 — Data Structures

**Module:** Go 101.4  
**Goal:** Master Go's built-in data structures with explicit cost models.  
**Prerequisites:** Go 101.1–101.3 (variables, types, control flow, functions).

---

## Why This Matters for DSA

Every data structure in this module maps directly to a DSA concept you will implement:

| Go Structure | DSA Concept | Why It Matters |
|--------------|-------------|----------------|
| `[5]int` | Fixed array | Contiguous memory, O(1) access, copied by value |
| `[]int` | Dynamic array / Slice | O(1) append amortized, backed by array |
| `map[K]V` | Hash map | O(1) average lookup/insert/delete |
| `struct` | Record / Object | User-defined composite type |

DevOps already uses all of these — now you understand the cost model.

---

## 1. Arrays — Fixed Size, Copied by Value

An array `[5]int` holds exactly 5 integers. It is a value type — assigning copies the entire array.

```go
var a [5]int          // zeroed: [0 0 0 0 0]
a[0] = 10
b := a                // COPY — b is independent
b[0] = 20
fmt.Println(a[0])     // 10 — unchanged
```

### When to Use Arrays Directly

In practice, arrays are rarely used directly. Use slices instead. But knowing arrays helps you understand slice mechanics.

### Cost Model

| Operation | Complexity | Why |
|-----------|------------|-----|
| `a[i]` (read/write) | **O(1)** | Contiguous memory, direct index calculation |
| `a = b` (assignment) | **O(n)** | Copies all n elements |

---

## 2. Slices — Dynamic, Backed by Array

A slice `[]int` is a dynamic view into an array. It has three components:

```
slice header: [pointer to array, length, capacity]
```

```go
// Three ways to create a slice
s := []int{1, 2, 3}              // slice literal
s := make([]int, 0, 10)          // len=0, cap=10
s := make([]int, 5)              // len=5, cap=5, zeroed: [0 0 0 0 0]

// append grows slice (may reallocate)
s = append(s, 4)

// slicing — creates new slice sharing backing array
t := s[1:3]                      // elements at index 1 and 2

// copy copies elements
dst := make([]int, len(s))
copy(dst, s)
```

### append and Capacity

When `len` reaches `cap`, `append` reallocates the backing array (typically 2x growth). This is O(n) but amortized O(1).

```go
s := make([]int, 0, 2)
fmt.Printf("len=%d cap=%d\n", len(s), cap(s))  // len=0 cap=2
s = append(s, 1)
fmt.Printf("len=%d cap=%d\n", len(s), cap(s))  // len=1 cap=2
s = append(s, 2)
fmt.Printf("len=%d cap=%d\n", len(s), cap(s))  // len=2 cap=2
s = append(s, 3)                                 // reallocates
fmt.Printf("len=%d cap=%d\n", len(s), cap(s))  // len=3 cap=4
```

### Cost Model

| Operation | Complexity | Why |
|-----------|------------|-----|
| `s[i]` (read/write) | **O(1)** | Direct index into backing array |
| `append(s, x)` | **O(1) amortized** | Usually no realloc; when it happens, O(n) copy |
| `s[lo:hi]` (slice) | **O(1)** | Creates new slice header, shares backing array |
| `copy(dst, s)` | **O(n)** | Copies n elements |

---

## 3. Maps — Hash Map

Go's `map[K]V` is a hash map. Iteration order is randomized.

```go
m := make(map[string]int)

// Insert and access
m["alice"] = 30
m["bob"] = 25

// Check key existence — critical pattern!
val, ok := m["alice"]    // ok is true if key exists
if !ok {
    // key not present
}

// Delete (no error if key missing)
delete(m, "alice")

// Iterate — order is randomized
for key, val := range m {
    fmt.Println(key, val)
}
```

### Map Key Requirements

Keys must be comparable (no slices, maps, functions). Strings, ints, floats, structs with comparable fields — all fine.

### Cost Model

| Operation | Complexity | Why |
|-----------|------------|-----|
| `m[k]` (read) | **O(1) average** | Hash lookup |
| `m[k] = v` (write) | **O(1) average** | Hash insertion/update |
| `delete(m, k)` | **O(1) average** | Hash deletion |
| `for k, v := range m` | **O(n)** | Visits all n entries |

---

## 4. Structs — User-Defined Types

Structs group related fields together.

```go
type Person struct {
    Name string
    Age  int
}

// Create and access
p := Person{Name: "Alice", Age: 30}
p.Age = 31

// Pointer to struct
pp := &p
pp.Age = 32          // equivalent to (*pp).Age = 32

// Anonymous struct (no type name)
pt := struct {
    X, Y int
}{10, 20}
```

### Struct Literals

```go
// All fields must be specified (positional)
p := Person{"Alice", 30}

// Named fields — preferred
p := Person{Name: "Alice", Age: 30}

// Pointer to struct literal
pp := &Person{Name: "Bob", Age: 25}
```

---

## 5. Reference Types — Slices and Maps

This trips up many Go newcomers: **slices and maps are reference types**. Assigning them copies the header, not the underlying data.

```go
// Slices — both point to same backing array
a := []int{1, 2, 3}
b := a
b[0] = 99
fmt.Println(a[0])    // 99 — a's data changed too!

// Maps — both point to same hash map
m1 := map[string]int{"a": 1}
m2 := m1
m2["a"] = 99
fmt.Println(m1["a"]) // 99 — m1's data changed too!
```

Arrays (fixed-size) are value types — they are always copied.

---

## 6. make vs new — Know the Difference

| Function | Purpose | Returns |
|----------|---------|---------|
| `make(T, args)` | Initialize slice/map/channel | T (not pointer) |
| `new(T)` | Allocate zeroed value | `*T` (pointer to zeroed T) |

```go
// make — for slices, maps, channels
s := make([]int, 0, 10)      // slice
m := make(map[string]int)   // map
ch := make(chan int, 5)     // buffered channel

// new — for pointers to value types
p := new(int)               // *int, points to 0
pp := new(Person)           // *Person, points to zeroed Person{}
```

**Rule:** Use `make` for slices/maps/channels. Use `new` only when you explicitly want a pointer to a zeroed value.

---

## 7. Complete Cost Model Summary

| Structure | Operation | Complexity |
|-----------|-----------|------------|
| Array `[n]T` | Index access `a[i]` | O(1) |
| Array `[n]T` | Assignment `a = b` | O(n) |
| Slice `[]T` | Index access `s[i]` | O(1) |
| Slice `[]T` | `append(s, x)` | O(1) amortized |
| Slice `[]T` | `copy(dst, s)` | O(n) |
| Map `map[K]V` | Read/Write/Delete | O(1) average |

---

## 8. DevOps Angle — Real-World Usage

### Kubernetes Resources as Structs

The Kubernetes client-go library models resources as Go structs:

```go
// Kubernetes Pod struct (simplified)
type Pod struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec   PodSpec   `json:"spec,omitempty"`
    Status PodStatus `json:"status,omitempty"`
}

// Access fields
pod.Spec.Containers[0].Image
```

### AWS SDK Response Types

AWS SDK for Go uses structs extensively:

```go
// S3 GetObject output
result, err := s3client.GetObject(&s3.GetObjectInput{
    Bucket: aws.String("my-bucket"),
    Key:    aws.String("my-key"),
})
fmt.Println(*result.ContentLength)
```

### Adjacency List for Graphs

Graph traversal is fundamental to service mesh analysis:

```go
// adjacency list: map from node to its neighbors
graph := map[string][]string{
    "A": {"B", "C"},
    "B": {"A", "D"},
    "C": {"A", "D"},
    "D": {"B", "C"},
}

// BFS to find path
func bfs(graph map[string][]string, start, end string) []string {
    visited := make(map[string]bool)
    queue := []string{start}
    parent := map[string]string{}

    for len(queue) > 0 {
        node := queue[0]
        queue = queue[1:]
        if node == end {
            // reconstruct path
            path := []string{}
            for n := end; n != ""; n = parent[n] {
                path = append([]string{n}, path...)
            }
            return path
        }
        for _, neighbor := range graph[node] {
            if !visited[neighbor] {
                visited[neighbor] = true
                parent[neighbor] = node
                queue = append(queue, neighbor)
            }
        }
    }
    return nil
}
```

---

## 9. Exercises

### Exercise 1: Build an Adjacency List

Create a graph representation using `map[string][]string`. Implement a function `addEdge(graph map[string][]string, from, to string)` that adds a directed edge.

```go
func addEdge(graph map[string][]string, from, to string) {
    // your code here
}
```

**Solution hint:** Append `to` to `graph[from]`. Use `make` to initialize the slice if the key doesn't exist yet.

---

### Exercise 2: Track Capacity Changes on Append

Write a program that tracks how slice capacity changes as you append elements. Print `len` and `cap` after each append. What happens when you exceed the initial capacity?

```go
func trackCapacity() {
    s := make([]int, 0, 4)
    for i := 0; i < 12; i++ {
        s = append(s, i)
        fmt.Printf("len=%d cap=%d\n", len(s), cap(s))
    }
}
```

**Answer:** Capacity doubles when exceeded (1→2→4→8→16...).

---

### Exercise 3: Map Key Existence Check Pattern

Write a function `countWords(text string) map[string]int` that counts word frequencies. Handle the "key exists" check correctly:

```go
func countWords(text string) map[string]int {
    words := strings.Fields(text)
    freq := make(map[string]int)
    for _, w := range words {
        // Your key existence check here
    }
    return freq
}
```

**Correct pattern:**
```go
if count, ok := freq[w]; ok {
    freq[w] = count + 1
} else {
    freq[w] = 1
}
```

Or the idiomatic shorthand (zero value handles the else):
```go
freq[w]++
```
