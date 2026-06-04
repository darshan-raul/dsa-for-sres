# Module 1: Variables and Types

## Variable Declaration

Go has three ways to declare variables:

```go
// 1. var keyword with type
var age int = 30

// 2. var keyword with type inference
var name = "Alice" // Go infers string

// 3. Short declaration (inside functions only)
count := 1        // Go infers int
price := 19.99    // Go infers float64
```

`:=` is the most common form in function bodies. `var` is used for package-level variables and when you want explicit control over type.

## Constants

```go
const pi = 3.14159
const (
    StatusPending = "pending"
    StatusDone    = "done"
)
```

Constants must be known at compile time. No runtime mutation.

## Zero Values

Every variable in Go is initialized. There are no uninitialized variables:

| Type Category | Zero Value |
|---|---|
| int, float | `0` |
| bool | `false` |
| string | `""` (empty string) |
| pointers, interfaces, slices, maps, channels, functions | `nil` |

```go
var i int       // 0
var b bool      // false
var s string    // ""
var p *int      // nil
var sl []int    // nil
var m map[string]int  // nil
```

This matters: if you declare a map and never initialize it, reading from it panics. Always use `make()` or a composite literal.

## Basic Types

### Integer Types

```go
int           // platform-dependent: 32 or 64 bits
int8          // -128 to 127
int16         // -32768 to 32767
int32         // -2.1B to 2.1B
int64         // -9.2 quintillion to 9.2 quintillion

uint          // unsigned, platform-dependent
uint8         // 0 to 255
uint16        // 0 to 65535
uint32
uint64
uintptr       // unsigned enough to hold a pointer value
```

Use `int` for most integer logic. Use specific sizes only when interfacing with binary protocols or C code.

### Floating Point

```go
float32       // ±1.18e-38 to ±3.4e38, ~6-7 significant digits
float64       // ±2.22e-308 to ±1.8e308, ~15-16 significant digits
```

Use `float64` for most calculations. `float32` only for memory optimization in large arrays.

### Boolean and String

```go
bool          // true or false
string        // immutable, UTF-8
```

## Type Conversion

Go requires **explicit** type conversion. No implicit widening or narrowing.

```go
i := 42
f := float64(i)      // int to float64
s := string(i)       // gives ASCII character '*', not "42"
s := strconv.Itoa(i)  // "42" — int to string
```

`strconv` (string conversion) is the DevOps workhorse:

```go
import "strconv"

// Parse string to int
n, err := strconv.Atoi("123")       // n = 123, err = nil
n, err := strconv.Atoi("not a num") // n = 0, err = ...

// Parse string to int64
n, err := strconv.ParseInt("123", 10, 64)

// Int to string
s := strconv.Itoa(42)

// Parse to float
f, err := strconv.ParseFloat("3.14", 64)

// Format with base
s := strconv.FormatInt(255, 16) // "ff" (hex)
```

### DevOps Angle: Parsing CLI Args and Env Vars

`os.Getenv` always returns a string. Every numeric or boolean env var must be converted:

```go
portStr := os.Getenv("PORT")
port, err := strconv.Atoi(portStr)
if err != nil {
    log.Fatalf("invalid PORT: %v", err)
}

 replicasStr := os.Getenv("REPLICAS")
 replicas, err := strconv.Atoi(replicasStr)
```

AWS CLI output often needs parsing:

```go
// aws ec2 describe-instances --query 'Reservations[0].Instances[0].InstanceId' --output text
// Returns: i-0abcd1234efgh567

instanceID := strings.TrimSpace(output)
if instanceID == "" {
    return nil, errors.New("no instance found")
}
```

YAML unmarshaling into structs is the most common DevOps pattern:

```go
import "gopkg.in/yaml.v3"

configYAML := `
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp
data:
  log-level: "info"
  workers: "4"
`

var cfg struct {
    Data struct {
        LogLevel string `yaml:"log-level"`
        Workers  string `yaml:"workers"`
    } `yaml:"data"`
}

yaml.Unmarshal([]byte(configYAML), &cfg)
workers, _ := strconv.Atoi(cfg.Data.Workers)
```

## Pointers

A pointer holds the memory address of a value:

```go
x := 42
p := &x          // p is *int, points to x
fmt.Println(*p)  // 42 — dereference
*p = 100         // x is now 100
fmt.Println(x)   // 100
```

Zero value is `nil`:

```go
var p *int       // nil
if p != nil {
    fmt.Println(*p)
}
```

### No Pointer Arithmetic

Go does **not** allow pointer arithmetic. This is a deliberate safety choice:

```go
p := &arr[0]
p++  // COMPILE ERROR: cannot increment *int
```

This prevents entire classes of bugs (buffer overflows, use-after-free). When you need array indexing in DSA, use slices and index variables.

### Why Pointers Matter

- **Efficiency**: Passing a large struct by value copies all fields. Passing a pointer copies 8 bytes (on 64-bit systems). Use pointers to avoid unnecessary copies.
- **Mutability**: A pointer lets a function modify the caller's variable.
- **nil**: Pointers can be missing (nil). Always check before dereferencing.

## Value Types vs Reference Types

Go types split into two categories:

### Value Types (copied on assignment)

```go
// Struct — copied entirely
type Person struct {
    Name string
    Age  int
}

p1 := Person{Name: "Alice", Age: 30}
p2 := p1       // full copy of p1
p2.Age = 31
fmt.Println(p1.Age) // 30 — unchanged
```

Arrays are also value types:

```go
a := [3]int{1, 2, 3}
b := a         // full copy
b[0] = 100
fmt.Println(a[0]) // 1 — unchanged
```

### Reference Types (header copied, underlying data shared)

A slice is a **descriptor** containing:
- A pointer to the backing array
- Length (`len`)
- Capacity (`cap`)

```go
s1 := []int{1, 2, 3}
s2 := s1       // copies the header: pointer + len + cap
s2[0] = 100
fmt.Println(s1[0]) // 100 — backing array is shared
```

A map is also a reference type — a pointer to the map header:

```go
m1 := map[string]int{"a": 1}
m2 := m1       // copies the pointer
m2["a"] = 99
fmt.Println(m1["a"]) // 99
```

### Memory Model Summary

| Type | Assignment | Function Arg | Notes |
|---|---|---|---|
| int, float, bool, string | copy | copy | immutable string, copy is free |
| struct | copy | copy | use pointer to modify |
| array | copy | copy | large arrays are expensive to copy |
| slice | header copy | header copy | backing array shared |
| map | header copy | header copy | underlying hash table shared |

## Arrays

Arrays have **fixed length** and **fixed type**:

```go
var arr [5]int         // [0, 0, 0, 0, 0]
arr2 := [3]int{1, 2, 3} // [1, 2, 3]

// Compiler counts elements
arr3 := [...]int{1, 2, 3} // len = 3
```

Arrays are passed **by value** — the entire array is copied:

```go
func double(arr [3]int) {
    for i := range arr {
        arr[i] *= 2
    }
}

a := [3]int{1, 2, 3}
double(a)
fmt.Println(a) // [1, 2, 3] — unchanged!
```

This is why Go rarely uses arrays directly — **slices** (which are reference types) are almost always preferred.

## Strings

Strings are **immutable** byte sequences:

```go
s := "hello"
s[0] = 'H'  // COMPILE ERROR: cannot assign to s[0]

// But you can reassign the whole string
s = "Hello"
```

### UTF-8 by Default

```go
s := "hello world"
fmt.Println(len(s))        // 11 — byte count, not character count
fmt.Println(len("hello"))  // 5

sJapanese := "日本語"
fmt.Println(len(sJapanese)) // 9 — 3 bytes per character in UTF-8
```

### Indexing Returns Bytes, Not Runes

```go
s := "hello"
fmt.Println(s[0])    // 104 — byte value of 'h'
fmt.Println(s[1])    // 101 — byte value of 'e'

// For multi-byte characters, you need runes
runes := []rune(sJapanese)
fmt.Println(runes[0]) // 26085 — the code point
```

### String to Byte Slice

```go
b := []byte("hello")  // [104, 101, 108, 108, 111]
s := string(b)        // "hello"
```

## Type Inference

Go infers the type from the right-hand side:

```go
var x = 10        // int
var f = 3.14      // float64
var b = true      // bool
var s = "hello"   // string

// Short declaration also infers
y := 42           // int
name := "DevOps"  // string
```

## DevOps Angle: YAML Unmarshal into Structs

This is the standard pattern for Kubernetes manifests, Terraform outputs, and CI/CD configs:

```go
import (
    "gopkg.in/yaml.v3"
    "strconv"
)

var manifest struct {
    Metadata struct {
        Name string `yaml:"name"`
    } `yaml:"metadata"`
    Spec struct {
        Replicas     string `yaml:"replicas"`
        Namespace    string `yaml:"namespace"`
    } `yaml:"spec"`
}

yaml.Unmarshal(manifestYAML, &manifest)

replicas, err := strconv.Atoi(manifest.Spec.Replicas)
if err != nil {
    return fmt.Errorf("invalid replicas in %s: %w", manifest.Metadata.Name, err)
}
```

The flow is always: `os.Getenv` / read file → `string` → `strconv` or `yaml.Unmarshal` → typed struct.

## Exercises

### Exercise 1: Arrays Are Copied By Value

Demonstrate that assigning an array copies it, not references it.

```go
// Implement this function
func doubleArray(arr [4]int) {
    // double each element
}

// In main, prove that the original is unchanged
```

### Exercise 2: Slices Are Reference Types

Demonstrate that a slice header copy shares the backing array.

```go
// Create a slice s1 := []int{1, 2, 3, 4, 5}
// Assign s2 := s1
// Modify s2[0] = 100
// Print s1[0] — should be 100
// Now append to s2 with s2 = append(s2, 6)
// Print len(s1) vs len(s2) — s1 should still be 5
// because append may allocate a new backing array
```

### Exercise 3: Parse IP Address to Octets

Parse `"192.168.1.1"` into four integers using `strconv.Atoi` and `strings.Split`.

```go
// Expected: 192, 168, 1, 1
// Handle the error from Atoi — an IP octet must be 0-255
// If any octet is out of range, return an error
```

For an extra challenge: validate that each octet is in range 0-255.
