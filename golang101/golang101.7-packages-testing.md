# Go 101 — Part 7: Packages and Testing

## Packages

A **package** is a way to organize Go code. Every `.go` file starts with a `package` declaration.

```go
package mathutil          // package name
```

- **Package name**: the identifier after `package` — short, lowercase, no underscores
- **Import path**: the full path used when importing, e.g. `github.com/user/project/mathutil`
- **main package**: executables MUST use `package main` and define a `main()` function

```
myproject/
  main.go         // package main
  mathutil/
    add.go         // package mathutil
    add_test.go    // package mathutil (test)
```

## go.mod — Module Definition

Go modules manage dependencies. The `go.mod` file defines your module:

```go
module github.com/yourname/myproject

go 1.21
```

Key commands:

| Command | Purpose |
|---------|---------|
| `go mod init github.com/yourname/myproject` | Create go.mod |
| `go mod tidy` | Add missing, remove unused deps |
| `go get github.com/pkg/errors` | Add a dependency |

## Internal Packages

Packages under `internal/` are only importable by the parent module:

```
myproject/
  internal/
    helper/        // only myproject can import this
      utils.go
  main.go
```

This enforces encapsulation — external users cannot import `internal/` packages.

## Testing in Go

Go has built-in testing via the `testing` package. No external framework needed.

### Test File Naming

Test files end with `_test.go`:

```
add.go
add_test.go     // tests for add.go
```

### Writing a Test

```go
package mathutil

import "testing"

func TestAdd(t *testing.T) {
    got := Add(2, 3)
    want := 5
    if got != want {
        t.Errorf("Add(2, 3) = %d, want %d", got, want)
    }
}
```

- Function name MUST start with `Test`
- Argument is `t *testing.T`

### Subtests with t.Run

```go
func TestAdd(t *testing.T) {
    t.Run("positive", func(t *testing.T) {
        if Add(2, 3) != 5 {
            t.Error("unexpected")
        }
    })
    t.Run("negative", func(t *testing.T) {
        if Add(-1, -1) != -2 {
            t.Error("unexpected")
        }
    })
}
```

### Table-Driven Tests

The idiomatic Go pattern for testing multiple cases:

```go
func TestAddTable(t *testing.T) {
    tests := []struct {
        name  string
        a, b  int
        want  int
    }{
        {"both positive", 2, 3, 5},
        {"both negative", -1, -1, -2},
        {"mixed", -1, 1, 0},
        {"zero", 0, 0, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.want {
                t.Errorf("Add(%d, %d) = %d, want %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```

### TestMain for Setup/Teardown

Use `TestMain` when you need setup or teardown for the entire test suite:

```go
var testData string

func TestMain(m *testing.M) {
    // setup
    testData = "shared data"
    // run tests
    code := m.Run()
    // teardown
    testData = ""
    os.Exit(code)
}
```

## go test Flags

| Flag | Purpose |
|------|---------|
| `go test -v` | Verbose output |
| `go test -run Pattern` | Run only tests matching regex |
| `go test -cover` | Show coverage % |
| `go test -race` | Detect race conditions |

```bash
go test -v -cover -race ./...
```

## Benchmarks

Benchmarks measure performance:

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}
```

- Function name starts with `Benchmark`
- Argument is `b *testing.B`
- `b.N` is the number of iterations — runtime decides based on execution time
- Use `b.ReportAllocs()` to report allocation metrics

```go
func BenchmarkAdd(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}
```

Run benchmarks:

```bash
go test -bench=. -benchmem
```

## DevOps Angle

- **CI/CD test stages**: Run `go test -v -race ./...` in your pipeline before deploying
- **Coverage gates**: Enforce minimum coverage with tools like `go tool cover -func=`
- **Benchmark tracking**: Store benchmark results over time to detect regressions
- **Cross-platform**: `GOOS=linux GOARCH=amd64 go test` for cross-compilation testing
- **Race detector**: Always run with `-race` in CI — catches data races that tests miss

---

## Exercises

1. **Create a go.mod project with a function and a test**
   ```bash
   mkdir myproject && cd myproject
   go mod init github.com/you/myproject
   ```
   Write a `Multiply(a, b int) int` function in one file, write a test in another.

2. **Write table-driven tests for a Sum function**
   Write a `Sum(nums ...int) int` variadic function and test it with at least 5 cases using the table-driven pattern.

3. **Benchmark append vs make+index assignment**
   ```go
   // Benchmark 1: append in a loop
   func BenchmarkAppend(b *testing.B) {
       for i := 0; i < b.N; i++ {
           var s []int
           for j := 0; j < 1000; j++ {
               s = append(s, j)
           }
       }
   }

   // Benchmark 2: make + index assignment
   func BenchmarkMakeIndex(b *testing.B) {
       for i := 0; i < b.N; i++ {
           s := make([]int, 1000)
           for j := 0; j < 1000; j++ {
               s[j] = j
           }
       }
   }
   ```
   Run both and compare allocation counts with `-benchmem`.
