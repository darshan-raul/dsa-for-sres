# Go 101 — Language Foundations for DevOps and DSA

This module teaches Go fundamentals with a dual focus: writing production DevOps tooling (Kubernetes operators, Terraform providers, AWS automation) and building the mental model needed for data structures and algorithms.

## How It Fits the DSA Curriculum

Go is the implementation language for later modules covering:

- **Hash tables** — Go's `map` is a hash map. Understanding its memory model matters for time/space analysis.
- **Dynamic arrays** — Go's `slice` is a dynamic array with amortized O(1) append. Its backing array model makes array traversal cost explicit.
- **Graph algorithms** — Pointers + structs give you adjacency lists without a separate heap allocator.
- **Sorting** — Go's `sort` package works on slices, reinforcing slice value-semantic behavior.

Go is not the fastest language, but its cost model is **transparent**: what looks cheap IS cheap (value copies, pointer indirection), and what looks expensive IS expensive (heap allocation, map lookup). This makes it ideal for developing intuition about algorithmic complexity.

## Prerequisites

- Basic programming: variables, loops, functions, Conditionals
- No prior Go experience required
- Familiarity with the command line (bash/shell)

## How to Use These Modules

Work through modules in order — each builds on the previous:

1. `golang101.1-variables-types.md` — Types, values, pointers, slices
2. `golang101.2-control-flow.md` — if/for/switch, iterators
3. `golang101.3-functions-error-handling.md` — Functions, errors, defer, methods

Each module has:
- Concept explanations with Go code examples
- A **DevOps angle** section connecting concepts to real-world tooling
- Exercises at the end (solutions are verified with `go test`)

## Why Go for DevOps?

| Feature | Why It Matters for DevOps |
|---|---|
| Explicit error handling | Every `error` return forces you to handle failure — no silent crashes in production |
| Value semantics by default | Data copying is visible; you know when you触碰 heap |
| Slices backed by arrays | `append` amortized cost is O(1); you can reason about performance |
| `defer` | Lock/unlock, open/close pairs are always matched, even on panic |
| Static binaries | `go build` produces a single binary with no interpreter or VM |
| `go test` | Benchmark tests ship with every module — measure before you optimize |

## Why Go for DSA?

- **Arrays and slices** — Go slices ARE dynamic arrays. You see the backing array, pointer, length, and capacity explicitly. This makes implementing and analyzing array-based data structures natural.
- **Pointers without pointer arithmetic** — You get pointer semantics (pass-by-reference for graphs) without the footguns of C pointer arithmetic.
- **Interfaces** — Polymorphism without inheritance. Clean implementation of trees, graphs, and algorithm strategies.
- **No hidden allocations** — Escape analysis shows what goes to heap. You see exactly where GC pressure comes from.
- **Benchmarking built in** — `testing.B` with `b.N` loops is the standard way to measure algorithm performance.

## Go Tooling Quick Reference

```bash
# Initialize a module (do this once per project)
go mod init github.com/yourname/dsaprep

# Run a single file
go run main.go

# Build a binary
go build -o dsaprep main.go

# Run tests (including benchmark tests)
go test ./...

# Run tests with benchmark output
go test -bench=. ./...
```

## Installing Go

On Arch Linux:
```bash
sudo pacman -S go
```

On macOS:
```bash
brew install go
```

Verify:
```bash
go version
```

## Module Structure

```
golang101/
├── README.md              # This file
├── golang101.1-variables-types.md
├── golang101.2-control-flow.md
└── golang101.3-functions-error-handling.md
```

Start with Module 1. Run every code example. Complete every exercise. The goal is muscle memory, not just reading.
