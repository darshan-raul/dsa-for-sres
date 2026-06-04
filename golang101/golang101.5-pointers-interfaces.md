# Go 101.5 — Pointers and Interfaces

**Module:** Go 101.5  
**Goal:** Understand Go's pointer semantics and interface polymorphism.  
**Prerequisites:** Go 101.1–101.4 (variables, types, control flow, functions, data structures).

---

## Why This Matters for DevOps

Pointers and interfaces are everywhere in Go:

- **AWS SDK**: Operations return pointers (`*string`, `*int64`) to distinguish between "zero value" and "not set"
- **Kubernetes client-go**: API objects are pointers; `Update(pod *Pod)` takes a pointer
- **HTTP handlers**: `http.ResponseWriter` is an interface; `*http.Request` is a pointer
- **Error handling**: Errors are interfaces; functions return `error` (an interface type)

---

## 1. Pointers — Address Types

A pointer holds the memory address of a value.

```go
x := 42
p := &x            // p is *int (pointer to int)
fmt.Println(p)     // prints memory address, e.g., 0xc00001a058
fmt.Println(*p)    // 42 — dereference to get value

*p = 100           // modify x through pointer
fmt.Println(x)     // 100
```

### Pointer Basics

| Notation | Meaning |
|----------|---------|
| `*T` | Pointer to value of type T |
| `&x` | Address of x |
| `*p` | Dereference p to get its value |
| `nil` | Pointer to nothing |

### Pointers to Structs

```go
type Person struct {
    Name string
    Age  int
}

p := Person{Name: "Alice", Age: 30}
pp := &p                  // *Person

// Field access through pointer — Go auto-dereferences
pp.Age = 31               // equivalent to (*pp).Age = 31

// Create directly
pp := &Person{Name: "Bob", Age: 25}
```

### Pointers to Slices — Usually Redundant

```go
s := []int{1, 2, 3}
ps := &s        // *[]int — rarely needed
```

Slices are already reference types (they contain a pointer internally). Pointers to slices are almost never needed.

### The Zero Value

```go
var p *int         // nil
if p != nil {
    fmt.Println(*p)
}
```

Always check for nil before dereferencing.

---

## 2. Pointer Receivers vs Value Receivers

Methods can be defined with either a value receiver `(p Person)` or a pointer receiver `(p *Person)`.

```go
type Counter struct {
    Value int
}

// Value receiver — receives a COPY
func (c Counter) Add(n int) {
    c.Value += n    // modifies the copy only
}

// Pointer receiver — can modify the original
func (c *Counter) Increment() {
    c.Value++       // modifies the actual struct
}

func main() {
    c := Counter{Value: 0}
    c.Add(5)                    // c.Value is still 0
    fmt.Println(c.Value)        // 0

    c.Increment()              // c.Value is now 1
    fmt.Println(c.Value)        // 1
}
```

### When to Use Which?

| Receiver Type | Use When |
|--------------|----------|
| `(p Person)` value | Method doesn't need to modify the receiver; small structs ( copying is cheap) |
| `(p *Person)` pointer | Method needs to modify receiver; large structs (avoid copying); receiver must be nullable |

### Pointer Receiver Rules

Go automatically converts between values and pointers when calling methods:

```go
c := Counter{Value: 0}
c.Increment()       // Go converts &c to *Counter
(&c).Increment()    // explicitly the same thing
```

---

## 3. When to Use Pointers — Practical Guidelines

Use pointers when:

1. **Large structs**: Avoid copying a struct with many fields
2. **Mutation**: You need the function/method to modify the original
3. **Nil validity**: You need to represent "no value" (`nil`)

Don't use pointers for small structs like `Point{x, y int}` where copying is cheaper than indirection.

### Example: AWS SDK Pattern

```go
// AWS SDK uses pointers to distinguish "not set" from "zero value"
input := &s3.GetObjectInput{
    Bucket: aws.String("my-bucket"),    // *string — required
    Key:    aws.String("my-key"),
}

// *int64 can be nil if not present in response
if result.ContentLength != nil {
    fmt.Printf("Size: %d bytes\n", *result.ContentLength)
}
```

---

## 4. Interfaces — Polymorphism in Go

An interface defines a set of method signatures. Any type that implements those methods satisfies the interface.

```go
// Define an interface
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Implement it
type StringReader struct {
    S string
    pos int
}

func (r *StringReader) Read(p []byte) (n int, err error) {
    if r.pos >= len(r.S) {
        return 0, io.EOF
    }
    n = copy(p, r.S[r.pos:])
    r.pos += n
    return n, nil
}
```

Now `*StringReader` can be used wherever `Reader` is expected.

### The Empty Interface

`interface{}` (or `any` in Go 1.18+) means "any type".

```go
var i interface{} = 42       // int
i = "hello"                  // now string
i = []int{1, 2, 3}           // now slice
```

**Critical use case:** Decoding unknown JSON.

---

## 5. Type Assertion and Type Switches

### Type Assertion

Extract the concrete type from an interface:

```go
var i interface{} = "hello"

// Basic form (panics if wrong type)
s := i.(string)

// Safe form (ok is false if type doesn't match)
s, ok := i.(string)         // s = "hello", ok = true

n, ok := i.(int)            // n = 0, ok = false
```

### Type Switch

Switch on the concrete type:

```go
func inspect(i interface{}) {
    switch v := i.(type) {
    case nil:
        fmt.Println("nil")
    case int:
        fmt.Printf("int: %d\n", v)
    case string:
        fmt.Printf("string: %s\n", v)
    case []int:
        fmt.Printf("slice of int: %v\n", v)
    default:
        fmt.Printf("unknown type: %T\n", v)
    }
}
```

### JSON Decoding to interface{}

The `encoding/json` package decodes into `interface{}` when using `map[string]interface{}` or `[]interface{}`:

```go
data := `{"name": "alice", "age": 30, "active": true}`

var result map[string]interface{}
json.Unmarshal([]byte(data), &result)

fmt.Println(result["name"])   // "alice" (type: string)
fmt.Println(result["age"])     // 30 (type: float64 — JSON numbers are float64)

// Type assert to correct type
name := result["name"].(string)
age := int(result["age"].(float64))  // need conversion
```

---

## 6. Interface Nil — The Subtle Gotcha

An interface is nil only if **both** its type and value are nil:

```go
var p *Person = nil
var i1 interface{} = p      // i1 is NOT nil! It has type *Person
var i2 interface{}          // i2 is nil

fmt.Println(i1 == nil)     // false (!)
fmt.Println(i2 == nil)     // true
```

This is a common source of bugs:

```go
func doSomething(i interface{}) {
    if i == nil {          // This might NOT catch a nil *Person!
        fmt.Println("nil")
        return
    }
    // ...
}
```

**Safe check using reflection:**
```go
import "reflect"

func isNil(i interface{}) bool {
    return i == nil || reflect.ValueOf(i).IsNil()
}
```

---

## 7. Common Standard Library Interfaces

| Interface | Method(s) | Used By |
|-----------|-----------|---------|
| `io.Reader` | `Read(p []byte) (n int, err error)` | HTTP bodies, file I/O, streams |
| `io.Writer` | `Write(p []byte) (n int, err error)` | HTTP responses, log writers |
| `fmt.Stringer` | `String() string` | `fmt.Println`, `fmt.Sprintf` |
| `error` | `Error() string` | Error returns everywhere |
| `io.Closer` | `Close() error` | File handles, connections |

### io.Reader/io.Writer — Everywhere in DevOps

```go
// Read from HTTP response body (io.Reader)
resp, _ := http.Get("https://api.example.com/data")
body, _ := io.ReadAll(resp.Body)
resp.Body.Close()

// Write to S3 (io.Writer — via PutObjectInput.Body)
result, _ := s3client.PutObject(&s3.PutObjectInput{
    Bucket: aws.String("my-bucket"),
    Key:    aws.String("logs/app.log"),
    Body:   bytes.NewReader(logData),   // io.Reader
})

// Pipe data from one reader to writer
io.Copy(os.Stdout, resp.Body)
```

### fmt.Stringer — Custom String Representation

```go
type IPAddress struct {
    Octets [4]byte
}

func (ip IPAddress) String() string {
    return fmt.Sprintf("%d.%d.%d.%d", ip.Octets[0], ip.Octets[1], ip.Octets[2], ip.Octets[3])
}

ip := IPAddress{Octets: [4]byte{192, 168, 1, 1}}
fmt.Println(ip)   // 192.168.1.1
```

---

## 8. DevOps Angle — Real-World Patterns

### HTTP Handlers and Interfaces

```go
// http.Handler is an interface
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}

// Concrete implementation
type healthHandler struct{}

func (h *healthHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    json.NewEncoder(w).Encode(map[string]string{"status": "healthy"})
}

// Register it
http.Handle("/health", &healthHandler{})
```

### AWS SDK Service Clients

```go
// ec2.DescribeInstancesOutput contains pointers to slices
result, err := ec2client.DescribeInstances(&ec2.DescribeInstancesInput{
    InstanceIds: []*string{aws.String("i-1234567890abcdef0")},
})

for _, reservation := range result.Reservations {
    for _, instance := range reservation.Instances {
        // Use aws.StringValue to safely convert *string to string
        fmt.Println(aws.StringValue(instance.InstanceId))
        fmt.Println(aws.StringValue(instance.State.Name))
    }
}
```

---

## 9. Exercises

### Exercise 1: Define and Implement an Interface

Define a `Logger` interface with a single method `Log(msg string)`. Implement it with a `FileLogger` struct that writes to a file.

```go
type Logger interface {
    Log(msg string)
}

type FileLogger struct {
    filename string
}

// Implement Log for FileLogger

func main() {
    var logger Logger = &FileLogger{"app.log"}
    logger.Log("Application started")
}
```

**Solution hint:**
```go
func (f *FileLogger) Log(msg string) {
    content := fmt.Sprintf("%s\n", msg)
    os.WriteFile(f.filename, []byte(content), 0644)
}
```

---

### Exercise 2: Decode JSON into interface{} and Extract Values

Given this JSON response from an API:

```json
{
  "service": "auth",
  "version": "2.1.0",
  "endpoints": ["/login", "/logout", "/refresh"],
  "config": {
    "timeout": 30,
    "retries": 3
  }
}
```

Write code to decode it and safely extract:
- The service name (string)
- The timeout value (int)
- The number of endpoints (int)

```go
func extractValues(jsonData []byte) (string, int, int) {
    var result map[string]interface{}
    json.Unmarshal(jsonData, &result)
    
    // Your code here
}
```

**Solution hint:** Use type assertions. Remember JSON numbers become `float64`.

---

### Exercise 3: Pointer Receiver vs Value Receiver

Create a `Stack` struct with an underlying `[]int`. Implement `Push` with a pointer receiver and `Pop`. Show that the value receiver version cannot modify the underlying slice.

```go
type Stack struct {
    items []int
}

// Push with pointer receiver — modifies the stack
func (s *Stack) Push(item int) {
    s.items = append(s.items, item)
}

// Pop with pointer receiver
func (s *Stack) Pop() int {
    if len(s.items) == 0 {
        return -1
    }
    item := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return item
}
```

Demonstrate that if `Push` used a value receiver `(s Stack)`, the push would be lost.
