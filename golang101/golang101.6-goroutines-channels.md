# Go 101.6 — Goroutines and Channels

**Module:** Go 101.6  
**Goal:** Master Go's concurrency model with goroutines and channels.  
**Prerequisites:** Go 101.1–101.5 (variables, types, control flow, functions, data structures, pointers, interfaces).

---

## Why This Matters for DevOps

Concurrency is fundamental in DevOps tooling:

- **Parallel API calls**: Fetch data from multiple cloud regions simultaneously
- **Log processing pipelines**: Fan-out to multiple processors, fan-in to aggregator
- **Worker pools**: Process jobs concurrently (build systems, test runners)
- **Graceful shutdown**: Coordinate shutdown of multiple goroutines using `context`

Go's goroutines are lightweight (2KB stack, managed by runtime) compared to OS threads (MB stack). You can have thousands of goroutines running concurrently.

---

## 1. Goroutines — Lightweight Concurrency

A goroutine is a function running concurrently with other goroutines in the same address space.

```go
go f(args)   // Start a new goroutine
```

The `go` keyword starts a new goroutine. It's non-blocking — execution continues immediately.

```go
func main() {
    fmt.Println("Starting...")
    go say("world")          // runs concurrently
    say("hello")             // runs in main goroutine
    time.Sleep(time.Second)  // wait for goroutine (bad practice, just for demo)
}

func say(s string) {
    fmt.Println(s)
}
```

Output is non-deterministic (could be "Starting...\nhello\nworld" or "Starting...\nworld\nhello").

### When Main Returns

**Critical:** When `main` returns, the program terminates — all goroutines are killed. Use synchronization primitives (WaitGroup, channels, context) to wait for completion.

---

## 2. Detecting Race Conditions — `go run -race`

Race conditions occur when multiple goroutines access shared state without coordination.

```go
var counter int

func increment() {
    counter++  // DATA RACE — non-atomic read-modify-write
}

func main() {
    for i := 0; i < 1000; i++ {
        go increment()
    }
    time.Sleep(time.Second)
    fmt.Println(counter)  // Likely not 1000!
}
```

Run with the race detector:

```bash
go run -race main.go
```

The race detector detects races and prints a detailed report showing which goroutines accessed which memory location.

---

## 3. Channels — Typed Communication Pipes

Channels provide synchronization and communication between goroutines.

```go
ch := make(chan int)          // unbuffered channel
ch <- 42                      // send value (blocks until receiver ready)
v := <-ch                     // receive value (blocks until sender ready)
```

### Basic Operations

```go
// Create channel
ch := make(chan string)

// Send (goroutine blocks until received)
go func() {
    ch <- "hello"
}()

// Receive
msg := <-ch
fmt.Println(msg)
```

### Blocking Behavior

| Channel Type | Send | Receive |
|--------------|------|---------|
| Unbuffered `make(chan T)` | Blocks until receiver ready | Blocks until sender ready |
| Buffered `make(chan T, n)` | Blocks only when full | Blocks only when empty |

---

## 4. Buffered Channels

Buffered channels decouple senders and receivers to a limited extent.

```go
ch := make(chan int, 10)      // capacity of 10

// Send up to 10 without blocking
for i := 0; i < 10; i++ {
    select {
    case ch <- i:
        fmt.Printf("Sent %d\n", i)
    default:
        fmt.Println("Channel full!")
    }
}

// Receive without blocking
select {
case v := <-ch:
    fmt.Printf("Received %d\n", v)
default:
    fmt.Println("Channel empty!")
}
```

---

## 5. Closing Channels and Ranging

Close a channel to signal "no more values will be sent".

```go
ch := make(chan int, 5)
for i := 0; i < 5; i++ {
    ch <- i
}
close(ch)

// Range receives until channel is closed
for v := range ch {
    fmt.Println(v)
}
```

### Rules for Closing

- Close only when you're done sending
- Sending on a closed channel panics
- Receive operations on closed channel return zero value
- `v, ok := <-ch` — `ok` is false if channel is closed and empty

---

## 6. select — Multi-Way Communication

`select` lets a goroutine wait on multiple channel operations, like a switch but for channels.

```go
select {
case v := <-ch1:
    fmt.Println("Received from ch1:", v)
case ch2 <- x:
    fmt.Println("Sent to ch2")
case <-time.After(time.Second):
    fmt.Println("Timeout!")
}
```

### Timeout Pattern

```go
func fetchWithTimeout(ch chan string, timeout time.Duration) (string, bool) {
    select {
    case v := <-ch:
        return v, true
    case <-time.After(timeout):
        return "", false
    }
}
```

### Fan-In Pattern

Combine multiple channels into one:

```go
func fanIn(ch1, ch2 <-chan string) <-chan string {
    result := make(chan string)
    go func() {
        for {
            select {
            case v := <-ch1:
                result <- v
            case v := <-ch2:
                result <- v
            }
        }
    }()
    return result
}
```

---

## 7. sync.WaitGroup — Coordinate Goroutines

`WaitGroup` waits for a collection of goroutines to finish.

```go
var wg sync.WaitGroup

func worker(id int) {
    defer wg.Done()   // Decrement counter when function returns
    fmt.Printf("Worker %d starting\n", id)
    time.Sleep(time.Second)
    fmt.Printf("Worker %d done\n", id)
}

func main() {
    for i := 1; i <= 3; i++ {
        wg.Add(1)       // Increment counter
        go worker(i)
    }
    wg.Wait()           // Block until counter is 0
    fmt.Println("All workers finished")
}
```

### WaitGroup Rules

1. Call `Add(n)` before starting goroutines (or at start of each goroutine)
2. Call `Done()` when each goroutine completes (use `defer wg.Done()`)
3. Call `Wait()` to block until all are done

---

## 8. sync.Mutex — Protecting Shared State

A mutex (`Mut`ual `ex`clusion) protects access to shared state.

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()         // Acquire lock
    defer c.mu.Unlock()  // Release lock when done
    c.value++
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.value
}
```

### When to Use Mutex vs Channels

| Scenario | Recommendation |
|----------|----------------|
| Protecting simple counters, flags, small state | `sync.Mutex` |
| Passing ownership of data between goroutines | Channel |
| Distributing work (tasks, events) | Channel |
| Stateful services with many fields | `sync.Mutex` or `sync.RWMutex` |

`sync.RWMutex` allows multiple readers but exclusive writers:
```go
mu.RLock()
defer mu.RUnlock()
// Many goroutines can read simultaneously
```

---

## 9. sync.Once — Run Code Exactly Once

`sync.Once` ensures a function runs only once, even across multiple goroutines.

```go
var (
    once     sync.Once
    instance *Resource
)

func GetResource() *Resource {
    once.Do(func() {
        instance = &Resource{ /* expensive init */ }
        fmt.Println("Resource initialized")
    })
    return instance
}
```

### Singleton Pattern with sync.Once

Thread-safe singleton without locks on the hot path:

```go
type Config struct {
    settings map[string]string
}

var (
    config *Config
    once   sync.Once
)

func GetConfig() *Config {
    once.Do(func() {
        config = &Config{settings: loadSettings()}
    })
    return config
}
```

---

## 10. Context Package — Cancellation and Deadlines

`context` carries deadlines, cancellation signals, and request-scoped values across API boundaries.

### Basic Usage

```go
// Create a cancellable context
ctx, cancel := context.WithCancel(context.Background())
defer cancel()  // Always call cancel to release resources

// Start goroutine that respects cancellation
go func() {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("Cancelled:", ctx.Err())
            return
        default:
            fmt.Println("Working...")
            time.Sleep(500 * time.Millisecond)
        }
    }
}()

time.Sleep(2 * time.Second)
cancel()  // Signal cancellation
```

### Timeout Pattern

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

result := make(chan string)
go func() {
    time.Sleep(3 * time.Second)
    result <- "done"
}()

select {
case v := <-result:
    fmt.Println("Result:", v)
case <-ctx.Done():
    fmt.Println("Timeout:", ctx.Err())
}
```

### Context Methods

| Function | Purpose |
|----------|---------|
| `context.Background()` | Root context (never cancelled) |
| `context.WithCancel(parent)` | Returns derived context + cancel function |
| `context.WithTimeout(parent, d)` | Derived context that cancels after duration |
| `context.WithDeadline(parent, t)` | Derived context that cancels at time |
| `ctx.Done()` | Returns channel that's closed when context is cancelled |
| `ctx.Err()` | Returns error explaining why Done channel closed |

### HTTP Request Context

Pass context through HTTP handlers:

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    select {
    case <-time.After(5 * time.Second):
        fmt.Fprintf(w, "Response after delay")
    case <-ctx.Done():
        fmt.Fprintf(w, "Request cancelled: %v", ctx.Err())
    }
}
```

---

## 11. DevOps Angle — Real-World Concurrency Patterns

### Concurrent AWS API Calls

```go
func fetchInstanceDetails(ec2Client *ec2.EC2, ids []*string) ([]*ec2.Instance, error) {
    ctx := context.Background()
    
    input := &ec2.DescribeInstancesInput{InstanceIds: ids}
    result, err := ec2Client.DescribeInstances(ctx, input)
    if err != nil {
        return nil, err
    }
    
    var instances []*ec2.Instance
    for _, reservation := range result.Reservations {
        instances = append(instances, reservation.Instances...)
    }
    return instances, nil
}
```

### Fan-Out for Parallel Log Processing

```go
func processLogs(logs []string, numWorkers int) map[string]int {
    jobs := make(chan string, len(logs))
    results := make(chan int, len(logs))

    // Start workers
    for w := 0; w < numWorkers; w++ {
        go func(id int) {
            for log := range jobs {
                results <- countErrors(log)  // countErrors returns int
            }
        }(w)
    }

    // Send jobs
    for _, log := range logs {
        jobs <- log
    }
    close(jobs)

    // Collect results
    total := 0
    for i := 0; i < len(logs); i++ {
        total += <-results
    }
    return map[string]int{"total_errors": total}
}
```

### Graceful Shutdown

```go
func gracefulShutdown(server *http.Server) {
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := server.Shutdown(ctx); err != nil {
        fmt.Printf("Shutdown error: %v\n", err)
    }
}
```

---

## 12. Complete Example: Worker Pool

A worker pool processes jobs from a channel using a fixed number of goroutines.

```go
func workerPool(numWorkers int, jobs <-chan int, results chan<- int) {
    var wg sync.WaitGroup
    
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            for job := range jobs {
                // Simulate work
                time.Sleep(100 * time.Millisecond)
                results <- job * 2
            }
        }(i)
    }
    
    wg.Wait()
    close(results)
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // Send 20 jobs
    go func() {
        for i := 1; i <= 20; i++ {
            jobs <- i
        }
        close(jobs)
    }()
    
    // Start pool with 3 workers
    workerPool(3, jobs, results)
    
    // Print results
    for result := range results {
        fmt.Println("Result:", result)
    }
}
```

---

## 13. Exercises

### Exercise 1: Run 3 Goroutines with WaitGroup

Write a program that launches 3 goroutines, each printing its ID with a delay. Use `sync.WaitGroup` to wait for all to complete before printing "All done".

```go
func runWorkers() {
    var wg sync.WaitGroup
    
    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            time.Sleep(time.Duration(id) * time.Second)  // 1s, 2s, 3s
            fmt.Printf("Worker %d finished\n", id)
        }(i)
    }
    
    wg.Wait()
    fmt.Println("All done!")
}
```

---

### Exercise 2: select with Timeout on Channel

Write a function `fetchWithTimeout` that attempts to receive from a channel but times out after a specified duration.

```go
func fetchWithTimeout(ch chan string, timeout time.Duration) (string, bool) {
    // Use select with time.After
}
```

**Solution:**
```go
func fetchWithTimeout(ch chan string, timeout time.Duration) (string, bool) {
    select {
    case v := <-ch:
        return v, true
    case <-time.After(timeout):
        return "", false
    }
}
```

---

### Exercise 3: Implement a Worker Pool

Implement a worker pool that:
- Has `N` workers (configurable)
- Accepts jobs via a channel (a struct with `id` and `payload`)
- Returns results via a separate channel
- Uses `context.WithTimeout` to enforce a maximum runtime

```go
type Job struct {
    ID      int
    Payload string
}

type Result struct {
    JobID  int
    Output string
}

func workerPool(ctx context.Context, numWorkers int, jobs <-chan Job) <-chan Result {
    results := make(chan Result)
    
    // Your implementation here
    // 1. Start N goroutines
    // 2. Each worker receives jobs, processes them, sends results
    // 3. Workers stop when ctx is cancelled
    
    return results
}
```

**Solution hint:**
```go
var wg sync.WaitGroup
for i := 0; i < numWorkers; i++ {
    wg.Add(1)
    go func(workerID int) {
        defer wg.Done()
        for {
            select {
            case <-ctx.Done():
                return
            case job, ok := <-jobs:
                if !ok {
                    return
                }
                results <- Result{
                    JobID:  job.ID,
                    Output: fmt.Sprintf("processed by %d: %s", workerID, job.Payload),
                }
            }
        }
    }(i)
}
go func() {
    wg.Wait()
    close(results)
}()
```
