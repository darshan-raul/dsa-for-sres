# Go 101 — Part 8: Slices Internals

Understanding slices is CRITICAL for reasoning about performance in Go — especially for data structures and algorithms where cost models matter.

## The Slice Header

A slice is NOT a pointer to an array. It is a **struct** containing three fields:

```go
type slice struct {
    array unsafe.Pointer  // pointer to backing array
    len   int             // length
    cap   int             // capacity
}
```

On a 64-bit system: **8 + 8 + 8 = 24 bytes**

When you pass a slice to a function, the **header** (24 bytes) is copied — not the underlying array. This is why slices are cheap to pass, but mutations to the backing array affect all slices sharing it.

## append Mechanics

```go
s := make([]int, 0, 10)
s = append(s, 1, 2, 3)
```

- If `len + number_of_new_elements <= cap`, append writes into the **existing** backing array.
- If capacity is exceeded, Go **allocates a new backing array** and copies existing elements.

**Growth strategy:**
- Slices < 1024 elements: **2x growth**
- Slices >= 1024 elements: **1.25x growth** (25% extra capacity)

This is WHY append is **amortized O(1)** — most appends don't trigger reallocation, and the occasional reallocation is O(n) spread across many operations.

```go
s := []int{1, 2, 3}
fmt.Println(cap(s))  // 3

s = append(s, 4)
fmt.Println(cap(s))  // 6 (doubled)

// Demonstrating reallocation
s2 := make([]int, 3, 3)
fmt.Println(cap(s2))  // 3
s2 = append(s2, 4)
fmt.Println(cap(s2))  // 6 (reallocated)
```

## Slice Reference Semantics

Two slices can point to the **same backing array**:

```go
a := []int{1, 2, 3, 4, 5}
b := a        // header is copied, array is shared
b[0] = 100
fmt.Println(a[0])  // 100 — a sees the change
```

## Slices of Slices

```go
s := []int{1, 2, 3, 4, 5}
sub := s[1:4]    // shares backing array with s
sub[0] = 99
fmt.Println(s[1])  // 99 — s sees the change
```

Slicing does NOT copy data. It creates a new slice header pointing to the same backing array.

## copy Function

```go
copy(dst, src []T) int
```

Copies up to `min(len(dst), len(src))` elements. Returns number copied.

```go
a := []int{1, 2, 3}
b := make([]int, 2)
n := copy(b, a)
fmt.Println(n, b)  // 2, [1 2]
```

## nil Slice vs Empty Slice

| Declaration | nil? | len | cap | Behavior |
|-------------|------|-----|-----|----------|
| `var s []int` | yes | 0 | 0 | append allocates |
| `s := []int{}` | no | 0 | 0 | append allocates |
| `s := make([]int, 0)` | no | 0 | 0 | append allocates |

A nil slice and an empty slice both have length 0, but nil slices are truly unallocated. Calling `append` on either will allocate — the difference is only semantic, not behavioral after allocation.

```go
var nilSlice []int
emptySlice := []int{}
fmt.Println(nilSlice == nil)  // true
fmt.Println(emptySlice == nil) // false
```

## Passing Slices to Functions

```go
func modify(s []int) {
    s[0] = 999  // modifies backing array
    s = append(s, 4)  // may or may not reallocate
}

func main() {
    original := []int{1, 2, 3}
    modify(original)
    fmt.Println(original[0])  // 999 — changed
}
```

**Key insight:** The slice header (pointer + len + cap) is copied. If you modify the backing array through the index, it affects all slices sharing that array. If you `append` and exceed capacity, a new array is allocated and only the local copy points to it.

This is WHY maps and slices are called **reference types** — they don't contain the data directly; they describe where data lives.

## Stack vs Heap

Go uses **escape analysis** to decide where variables live:

```go
func foo() []int {
    s := make([]int, 10)  // stack or heap?
    return s
}
```

If the slice escapes the function (is returned or passed to a goroutine), it goes on the **heap**. If it's only used within the function, it stays on the **stack**.

You can observe this with:

```bash
go run -gcflags="-m" file.go
```

## Iteration: Index vs Value

```go
arr := []int{10, 20, 30}

// i only — avoids copy
for i := range arr {
    arr[i] += 1  // modifies original
}

// v is a COPY — changes to v don't affect arr
for i, v := range arr {
    v += 1  // arr[i] unchanged
}
```

When you use `v`, you're modifying a copy of the element. Use `arr[i]` to modify.

```go
// Correct way to double all elements
for i := range arr {
    arr[i] *= 2
}
```

## Exercises

1. **Backing array sharing**
   ```go
   a := []int{1, 2, 3, 4, 5}
   b := a[1:3]  // b points to elements 2 and 3
   b[0] = 99
   fmt.Printf("a: %v, b: %v\n", a, b)
   // a: [1 99 3 4 5], b: [99 3]
   ```
   Confirm that modifying through `b` is visible when accessing `a[1]`.

2. **nil slice vs empty slice with append**
   ```go
   var nilS []int
   emptyS := []int{}

   nilS = append(nilS, 1)
   emptyS = append(emptyS, 1)

   fmt.Println(nilS, emptyS)  // [1] [1]
   ```
   Both work identically after first append.

3. **Track append reallocation by checking cap()**
   ```go
   s := make([]int, 0, 2)
   fmt.Println("cap:", cap(s))  // 2

   for i := 0; i < 10; i++ {
       s = append(s, i)
       fmt.Printf("len=%d, cap=%d\n", len(s), cap(s))
   }
   ```
   Observe: cap doubles from 2→4→8→16, but only 10 elements needed.
