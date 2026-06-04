# Module 3: Functions and Error Handling

In Go, **functions and error handling are inseparable**. This is intentional — Go forces you to confront every possible failure path. No exceptions (in the Java sense), no checked exceptions, no `Result.orElseThrow()`. Just `error` as a return value.

## Multiple Return Values

Every function that can fail returns an `error` as its last return value:

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    fmt.Println("error:", err)
    return
}
fmt.Println("result:", result)
```

This pattern is consistent across all Go code — the standard library, AWS SDK, Kubernetes client, Terraform provider. Once you internalize this pattern, reading idiomatic Go code becomes straightforward.

## Named Return Values

Go allows naming return values. They act like variables inside the function:

```go
func divide(a, b int) (result int, err error) {
    if b == 0 {
        err = errors.New("division by zero")
        return // naked return; returns result=0, err=err
    }
    result = a / b
    return // returns result, err
}
```

Named returns are useful for:
- Documenting what the return values represent
- Simplifying functions with multiple return points (use sparingly — can reduce clarity)

Most production code uses bare returns for simple functions or named returns for functions with multiple parameters and return values of the same type.

## Error Interface

`error` is just an interface:

```go
type error interface {
    Error() string
}
```

Any type that implements `Error() string` satisfies the interface.

### errors.New

The simplest way to create an error:

```go
import "errors"

func fetchConfig(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, errors.New("config file not found: " + path)
    }
    return data, nil
}
```

### fmt.Errorf with Error Wrapping

`fmt.Errorf` with the `%w` verb **wraps** an existing error, preserving the error chain:

```go
import "fmt"

func readConfig(path string) (string, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return "", fmt.Errorf("readConfig: %w", err)
    }
    return string(data), nil
}

func loadAppConfig(path string) error {
    _, err := readConfig(path)
    if err != nil {
        return fmt.Errorf("loadAppConfig: %w", err)
    }
    return nil
}
```

The wrapped error can be **unwrapped** with `errors.Unwrap()` or checked with `errors.Is()`:

```go
err := loadAppConfig("/nonexistent")
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("config file missing")
}
```

### Error Wrapping in Kubernetes and AWS SDKs

Every Kubernetes client call returns `(result, error)`. Wrapping errors with context is standard:

```go
pods, err := clientset.CoreV1().Pods("default").List(ctx, metav1.ListOptions{})
if err != nil {
    return nil, fmt.Errorf("list pods in default namespace: %w", err)
}
```

AWS SDK follows the same pattern:

```go
result, err := svc.DescribeInstancesWithContext(ctx, input)
if err != nil {
    return nil, fmt.Errorf("describe instances: %w", err)
}
```

## defer

`defer` schedules a function call to run **after the surrounding function returns**, but **before it returns to the caller**. This is Go's mechanism for guaranteed cleanup.

### The Classic Pattern: Close and Unlock

```go
func readFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close() // guaranteed to run when readFile returns

    return io.ReadAll(f)
}

func safeIncrement(counter *int64, mu *sync.Mutex) {
    mu.Lock()
    defer mu.Unlock() // runs even if the Lock() call panicked
    *counter++
}
```

### defer Execution Order: LIFO

Deferred functions execute in **last-in-first-out order**:

```go
func example() {
    defer fmt.Println("first")
    defer fmt.Println("second")
    defer fmt.Println("third")
    fmt.Println("actual code")
}
// Output:
// actual code
// third
// second
// first
```

This matters: if you open files A then B, defer B then A (reverse order matches cleanup order).

### defer Gotcha: Arguments Are Evaluated Immediately

The function and its arguments are evaluated **at the time of defer**, not at execution time:

```go
func broken() {
    x := 10
    defer fmt.Println("deferred:", x) // prints "deferred: 10", not "deferred: 20"

    x = 20
    return
}
```

To capture the final value, use a closure:

```go
func correct() {
    x := 10
    defer func() {
        fmt.Println("deferred:", x) // prints "deferred: 20"
    }()

    x = 20
    return
}
```

This is one of the most common Go bugs. Remember: **defer evaluates its arguments when encountered**.

### defer Runs Even on Panic

`defer` is the reason Go resource management survives panics. The panic still propagates, but deferred calls run first:

```go
func risky() {
    defer fmt.Println("cleanup runs even on panic")
    panic("something went wrong")
    // panic interrupts execution here
    // defer runs
    // panic resumes up the stack
}
```

This is why `defer f.Close()` is idiomatic even in code that might panic.

## Panic and Recover

`panic` stops ordinary control flow and begins unwinding the stack. It's Go's analogue to exceptions, but it's **not for ordinary errors**.

### When to Use Panic

- **Programmer errors**: accessing a nil pointer, out-of-bounds slice access (these panic anyway)
- **Truly unrecoverable situations**: failing to load a required dependency at startup
- **Library internals**: some library code uses panic to abort deeply nested recursion

In DevOps tooling, you'll see `panic` in:
- init() functions that cannot start
- Template rendering failures
- Regexp compilation failures (invalid regex is a programmer error)

### When NOT to Use Panic

- **Validation errors**: return `(nil, errors.New("invalid input"))`
- **I/O errors**: return `(nil, fmt.Errorf("read failed: %w", err))`
- **Network failures**: return an error, let the caller retry or report

### recover

`recover` stops a panic and returns the panic value:

```go
func safeDivide(a, b int) (result int, err error) {
    defer func() {
        if p := recover(); p != nil {
            err = fmt.Errorf("panic in safeDivide: %v", p)
            result = 0
        }
    }()

    if b == 0 {
        panic("division by zero — programmer error")
    }
    return a / b, nil
}
```

In practice, `recover` is used in:
- HTTP server recovery middleware (catches panics from request handlers)
- Test helpers (catches panics in table-driven tests)
- Frameworks that use panic for control flow internally

## Function as Values

Functions are first-class in Go — they can be assigned to variables, passed as arguments, returned from other functions:

```go
// Assign to variable
add := func(a, b int) int {
    return a + b
}
fmt.Println(add(2, 3)) // 5

// Pass as argument
func operate(a, b int, fn func(int, int) int) int {
    return fn(a, b)
}

result := operate(10, 5, func(a, b int) int {
    return a * b
})
fmt.Println(result) // 50
```

### Filter Pattern with Function Arguments

Common in DevOps — pass a filter function to process items:

```go
type Resource struct {
    Type string
    Name string
    Tags map[string]string
}

func filterResources(resources []Resource, keep func(Resource) bool) []Resource {
    var kept []Resource
    for _, r := range resources {
        if keep(r) {
            kept = append(kept, r)
        }
    }
    return kept
}

// Usage
k8s := []Resource{
    {Type: "Pod", Name: "web", Tags: map[string]string{"env": "prod"}},
    {Type: "Pod", Name: "db", Tags: map[string]string{"env": "dev"}},
    {Type: "Service", Name: "api", Tags: map[string]string{"env": "prod"}},
}

prodPods := filterResources(k8s, func(r Resource) bool {
    return r.Tags["env"] == "prod" && r.Type == "Pod"
})
```

## Closures

A closure is a function that captures variables from its enclosing scope:

```go
func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

counter := makeCounter()
fmt.Println(counter()) // 1
fmt.Println(counter()) // 2
fmt.Println(counter()) // 3

counter2 := makeCounter()
fmt.Println(counter2()) // 1 — separate closure, separate count
```

Closures are used for:
- State machines
- Caching / memoization
- Middleware (HTTP handlers that wrap other handlers)
- Resource pool management

## Variadic Functions

A variadic function accepts any number of arguments:

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

fmt.Println(sum(1, 2, 3))       // 6
fmt.Println(sum(1, 2, 3, 4, 5)) // 15
fmt.Println(sum())              // 0
```

Common variadic patterns:
- `fmt.Println`, `fmt.Printf` (any number of arguments)
- `strings.Join` (join with separator)
- `append` (append any number of elements to a slice)

## Methods

Go has no classes, but **methods** can be defined on any named type:

```go
type Rectangle struct {
    Width  int
    Height int
}

// Value receiver — does not modify the struct
func (r Rectangle) Area() int {
    return r.Width * r.Height
}

// Pointer receiver — can modify the struct
func (r *Rectangle) Scale(factor int) {
    r.Width *= factor
    r.Height *= factor
}

rect := Rectangle{Width: 10, Height: 5}
fmt.Println(rect.Area())   // 50

rect.Scale(2)
fmt.Println(rect.Area())   // 200
```

### Value Receiver vs Pointer Receiver

| Receiver | Can Modify Struct? | Copies Struct? | Use When |
|---|---|---|---|
| `(r Rectangle)` | No | Yes | Method doesn't need to modify receiver |
| `(r *Rectangle)` | Yes | No (pointer) | Method needs to modify receiver, or struct is large |

The Go compiler will automatically take the address of a value when calling a pointer-receiver method, so both are legal:

```go
rect.Scale(2)         // valid: compiler converts to (&rect).Scale(2)
area := rect.Area()   // valid: compiler converts to (&rect).Area()
```

## DevOps Angle: Error Handling Patterns in Kubernetes and AWS SDKs

### Kubernetes Client Pattern

Every Kubernetes API call follows the same pattern:

```go
// 1. Call the API
pod, err := clientset.CoreV1().Pods("default").Get(ctx, "my-pod", metav1.GetOptions{})
if err != nil {
    // 2. Wrap with context — what was I trying to do?
    return fmt.Errorf("fetch pod: %w", err)
}

// 3. Use the result
fmt.Println(pod.Name)
```

### Terraform Provider Pattern

Terraform resources follow the same CRUD pattern:

```go
func dataSourceConfigMapRead(ctx context.Context, d *schema.ResourceData, meta interface{}) error {
    client := meta.(*KubeClient)

    name := d.Get("name").(string)
    namespace := d.Get("namespace").(string)

    // Every failure is wrapped
    configMap, err := client.CoreV1().ConfigMaps(namespace).Get(ctx, name, metav1.GetOptions{})
    if err != nil {
        // Wrap: what was I doing, what failed?
        return fmt.Errorf("reading ConfigMap %s/%s: %w", namespace, name, err)
    }

    // Set the ID (all Terraform resources have an ID)
    d.SetId(string(configMap.UID))

    // Map the Kubernetes object to Terraform schema
    if err := d.Set("data", configMap.Data); err != nil {
        return fmt.Errorf("setting data for ConfigMap %s/%s: %w", namespace, name, err)
    }

    return nil
}
```

### AWS SDK Pattern

```go
func getInstanceState(instanceID string, svc *ec2.EC2) (string, error) {
    input := &ec2.DescribeInstancesInput{
        InstanceIds: []*string{aws.String(instanceID)},
    }

    result, err := svc.DescribeInstances(input)
    if err != nil {
        // %v is enough for AWS errors — they already have context
        return "", fmt.Errorf("describe instance %s: %w", instanceID, err)
    }

    if len(result.Reservations) == 0 || len(result.Reservations[0].Instances) == 0 {
        return "", fmt.Errorf("instance %s not found", instanceID)
    }

    return aws.StringValue(result.Reservations[0].Instances[0].State.Name), nil
}
```

## Exercises

### Exercise 1: Write a Function Returning (int, error)

Write a `parsePort(s string) (int, error)` function that:
1. Uses `strconv.Atoi` to convert the string to an integer
2. Returns an error if the conversion fails
3. Returns an error if the port is not in range 1-65535
4. Returns the port number and `nil` error on success

Then write a `main` function that calls it with valid and invalid inputs, demonstrating `errors.New` and `fmt.Errorf`.

### Exercise 2: Demonstrate defer — File Open/Close with Panic

Write a `readFileWithCleanup(path string) (string, error)` function that:
1. Opens a file with `os.Open`
2. Defers `f.Close()`
3. Defers a cleanup function that prints `"cleanup completed"`
4. Panics with `panic("simulated failure")` after opening the file

Run the program and verify that:
- `f.Close()` is called (defer runs)
- The cleanup message is printed (defer runs even on panic)
- The panic propagates after all defers complete

### Exercise 3: Closure That Tracks Call Count

Write a `makeAdder` function that returns a closure. Each closure call should:
1. Add the given argument to an internal running total
2. Return the new total
3. Track how many times it's been called

```go
// Example usage:
addFive := makeAdder(5)
fmt.Println(addFive(3))   // 3, calls=1
fmt.Println(addFive(7))   // 10, calls=2
fmt.Println(addFive(1))   // 11, calls=3
```

Hint: return a struct or use multiple closures.
