# Module 2: Control Flow

## if / else

Go's `if` requires a **boolean condition**. No truthy/falsy rules:

```go
if x > 0 {
    fmt.Println("positive")
} else if x < 0 {
    fmt.Println("negative")
} else {
    fmt.Println("zero")
}
```

### Init Statement in if

A powerful Go pattern: initialize and test in one line:

```go
// Common in DevOps: parse-and-check in one expression
if err := doSomething(); err != nil {
    return fmt.Errorf("failed: %w", err)
}
```

The `err` variable is scoped to the `if` block. This pattern appears constantly in Go code — it keeps the error handling close to the call that produces it.

```go
// AWS SDK pattern
resp, err := ec2.DescribeInstances(ctx, &input)
if err != nil {
    return fmt.Errorf("describe instances: %w", err)
}
```

### else and Error Checking

```go
val, err := strconv.Atoi(userInput)
if err != nil {
    log.Fatalf("invalid number: %v", err)
}
// val is safe to use here
```

## for

Go has **no `while` keyword** — `for` is the only loop construct.

### Three Forms

```go
// 1. Traditional C-style (init; condition; post)
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// 2. Condition only (like while)
i := 0
for i < 10 {
    i++
}

// 3. Infinite loop
for {
    if done {
        break
    }
    // ...
}
```

## switch

Go's `switch` is more flexible than C/Java — no fallthrough by default, and the expression can be omitted.

### No Expression (Tagless Switch)

```go
switch {
case x > 0:
    fmt.Println("positive")
case x < 0:
    fmt.Println("negative")
default:
    fmt.Println("zero")
}
```

### Multiple Values

```go
switch status {
case "pending", "queued", "scheduled":
    fmt.Println("not started")
case "running":
    fmt.Println("in progress")
case "done", "succeeded":
    fmt.Println("complete")
default:
    fmt.Println("unknown")
}
```

### Type Switch

Check the dynamic type of an interface:

```go
var v interface{}
v = 42

switch v.(type) {
case int:
    fmt.Println("int:", v)
case string:
    fmt.Println("string:", v)
default:
    fmt.Println("unknown type")
}
```

### fallthrough

Unlike C, Go's `switch` does NOT fall through by default. Use `fallthrough` to explicitly continue:

```go
switch n {
case 1:
    fmt.Println("one")
    fallthrough
case 2:
    fmt.Println("one or two")
default:
    fmt.Println("something else")
}
// If n == 1: prints "one" then "one or two"
```

## for range

Iterate over slices, arrays, maps, strings, and channels:

```go
// Slice: index and value
fruits := []string{"apple", "banana", "cherry"}
for i, fruit := range fruits {
    fmt.Printf("%d: %s\n", i, fruit)
}

// Map: unordered iteration
ages := map[string]int{"Alice": 30, "Bob": 25}
for name, age := range ages {
    fmt.Printf("%s is %d\n", name, age)
}

// String: iterates bytes (not runes!)
for i, b := range "hello" {
    fmt.Printf("%d: %c (byte=%d)\n", i, b, b)
}

// Ignore index with _
for _, fruit := range fruits {
    fmt.Println(fruit)
}

// Only index
for i := range fruits {
    fmt.Println(i)
}
```

**Critical note**: Map iteration order is **random** and non-deterministic. Do not assume any order.

## break, continue, goto

### break

Exits the innermost loop:

```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break
    }
    fmt.Println(i) // prints 0-4
}
```

### continue

Skips to the next iteration:

```go
for i := 0; i < 5; i++ {
    if i == 2 {
        continue
    }
    fmt.Println(i) // prints 0,1,3,4
}
```

### goto with Label

`goto` jumps to a labeled statement. Use sparingly — it can make code hard to follow:

```go
func process(items []string) error {
    if len(items) == 0 {
        return errors.New("no items")
    }

    for i, item := range items {
        if item == "bad" {
            goto cleanup
        }
        fmt.Println("processing", item)
    }
    return nil

cleanup:
    fmt.Println("cleanup triggered at item", i)
    return errors.New("bad item encountered")
}
```

## DevOps Angle: Processing Log Lines

### State Machine with Switch

AWS resource lifecycle is a classic state machine:

```go
// Simplified EC2 instance state transitions
func nextState(current string, action string) (string, error) {
    switch current {
    case "pending":
        switch action {
        case "system-boot":
            return "running", nil
        case "instance-stop":
            return "shutting-down", nil
        }
    case "running":
        switch action {
        case "instance-stop":
            return "stopping", nil
        case "instance-terminate":
            return "shutting-down", nil
        }
    case "stopping":
        switch action {
        case "instance-stop":
            return "stopped", nil
        }
    case "shutting-down":
        switch action {
        case "instance-terminate":
            return "terminated", nil
        }
    }
    return "", fmt.Errorf("invalid transition: %s + %s", current, action)
}
```

### Processing Kubernetes Resource Lists

Iterate over a list of resources with `for range`:

```go
// Simulated Kubernetes pod list
pods := []struct {
    Name      string
    Namespace string
    Phase     string
}{
    {"web-0", "default", "Running"},
    {"web-1", "default", "Pending"},
    {"web-2", "default", "Running"},
    {"db-0", "kube-system", "Running"},
}

// Count non-running pods
var pending int
for _, pod := range pods {
    if pod.Phase != "Running" {
        pending++
    }
}

// Filter by namespace using tagless switch
for _, pod := range pods {
    switch pod.Namespace {
    case "kube-system":
        fmt.Println("system pod:", pod.Name)
    default:
        fmt.Println("user pod:", pod.Name)
    }
}
```

### Parsing Log Lines

```go
// Simulated log lines from a container
logs := []string{
    `level=INFO msg="starting server" addr=":8080"`,
    `level=ERROR msg="connection refused" host="db.example.com"`,
    `level=WARN msg="slow response" duration="2.3s"`,
}

for _, line := range logs {
    // Simple parsing with strings.Split
    parts := strings.Split(line, " ")
    var level, msg string
    for _, part := range parts {
        if strings.HasPrefix(part, "level=") {
            level = strings.TrimPrefix(part, "level=")
        }
        if strings.HasPrefix(part, "msg=") {
            msg = strings.Trim(strings.TrimPrefix(part, "msg="), `"`)
        }
    }

    switch level {
    case "INFO":
        fmt.Printf("[OK] %s\n", msg)
    case "WARN":
        fmt.Printf("[WARN] %s\n", msg)
    case "ERROR":
        fmt.Printf("[ERROR] %s\n", msg)
    }
}
```

## Exercises

### Exercise 1: AWS Resource Lifecycle State Machine

Implement a function `HandleEC2StateChange(currentState, event string) (string, error)` using a `switch` statement. Support these transitions:

| Current State | Event | Next State |
|---|---|---|
| pending | instance booting | running |
| pending | instance terminate | shutting-down |
| running | instance stop | stopping |
| running | instance terminate | shutting-down |
| stopping | instance stop | stopped |
| stopping | instance start | running |
| shutting-down | termination complete | terminated |
| terminated | (no valid events) | error |

Return an error for any invalid transition with a descriptive message.

### Exercise 2: Map Iteration is Unordered

Write a program that creates a map with at least 10 entries and iterates over it 5 times, printing the keys each time. Run it multiple times and observe that the output order changes. Document in a comment that map iteration order is not guaranteed.

```go
m := map[string]int{
    "alpha": 1, "bravo": 2, "charlie": 3, "delta": 4, "echo": 5,
    "foxtrot": 6, "golf": 7, "hotel": 8, "india": 9, "juliet": 10,
}
// Print iteration 1, 2, 3, 4, 5 — observe order changes
```

### Exercise 3: Type Switch with interface{}

Write a function `describe(v interface{}) string` that uses a type switch to return a description of the value's type and contents:

- `42` (int) → `"int: 42"`
- `"hello"` (string) → `"string: hello"`
- `3.14` (float64) → `"float64: 3.14"`
- anything else → `"unknown type"`

Test it with at least 5 different input types.
