# Practical Go: 100 Concepts from Beginner to Advanced

This is a hands-on companion to the theoretical interview guide. It starts with installing Go and running one file, then progresses through syntax, testing, concurrency, production services, project structure, Makefiles, and a complete Gin REST API.

> Examples are intentionally small. Place standalone snippets inside a `main` function unless the example declares packages, functions, or types of its own. Add the imports your editor suggests, then run `go fmt ./...`.

## Recommended learning method

1. Type each example instead of copying it.
2. Run it and observe the output.
3. Change one value or introduce one error.
4. Explain what happened in your own words.
5. Save working exercises in Git after every section.

## Contents

1. Setup and first programs
2. Variables, types, and operators
3. Control flow and functions
4. Collections, structs, and methods
5. Interfaces, errors, and generics
6. Files, JSON, time, and configuration
7. Testing, modules, and Makefiles
8. Concurrency and context
9. HTTP, database, logging, and production basics
10. Build a simple Gin REST API

## Part 1 — Setup and First Programs

### 1. Install and verify Go

Install Go from the official distribution, then verify that the compiler and toolchain are available.

```bash
go version
go env GOPATH GOROOT
```

### 2. Create a workspace folder

Go projects can live anywhere when modules are used. Create one folder per project.

```bash
mkdir hello-go
cd hello-go
```

### 3. Initialize a Go module

A module identifies the project and tracks dependencies in `go.mod`. Use a repository-like module path for shareable code.

```bash
go mod init example.com/hello-go
cat go.mod
```

### 4. Write the first Go file

Every executable starts in package `main` and needs a `main` function.

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
```

### 5. Run a Go file

`go run` compiles to a temporary binary and executes it, making it ideal during learning.

```bash
go run main.go
```

### 6. Compile a Go program

`go build` creates a reusable native executable for the current platform.

```bash
go build -o hello .
./hello
```

### 7. Format source code

`gofmt` applies Go's standard layout. `go fmt` formats all packages in the module.

```bash
gofmt -w main.go
go fmt ./...
```

### 8. Understand packages and imports

A package groups related files. Import paths identify external packages; unused imports are compile errors.

```go
package main

import (
    "fmt"
    "strings"
)

func main() {
    fmt.Println(strings.ToUpper("go"))
}
```

### 9. Read command-line arguments

`os.Args` contains the program name followed by user-supplied arguments.

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    fmt.Println("Program:", os.Args[0])
    fmt.Println("Arguments:", os.Args[1:])
}
```

### 10. Build for another operating system

Go can cross-compile by setting the target OS and architecture.

```bash
GOOS=linux GOARCH=amd64 go build -o hello-linux .
GOOS=windows GOARCH=amd64 go build -o hello.exe .
```

## Part 2 — Variables, Types, and Operators

### 11. Declare variables with `var`

`var` supports explicit types, inferred initializers, and zero values.

```go
var name string = "Siva"
var age = 30
var active bool
fmt.Println(name, age, active)
```

### 12. Use short declarations

Inside functions, `:=` declares and initializes variables using inferred types.

```go
language := "Go"
years := 3
fmt.Printf("%s: %d years\n", language, years)
```

### 13. Declare constants

Constants are compile-time values and cannot be reassigned.

```go
const AppName = "Go Learner"
const MaxRetries = 3
fmt.Println(AppName, MaxRetries)
```

### 14. Use basic data types

Go has booleans, strings, signed and unsigned integers, and floating-point and complex numbers.

```go
var enabled bool = true
var count int = 42
var price float64 = 99.95
var letter byte = 'A'
var symbol rune = '✓'
fmt.Println(enabled, count, price, letter, symbol)
```

### 15. Inspect values and types

`Printf` formatting verbs help inspect values while learning and debugging.

```go
name := "Go"
version := 1.23
fmt.Printf("name=%s type=%T\n", name, name)
fmt.Printf("version=%.2f type=%T\n", version, version)
```

### 16. Convert between numeric types

Go requires explicit conversion between different numeric types.

```go
count := 10
total := float64(count) * 2.5
fmt.Println(total)
```

### 17. Convert strings and numbers

Use `strconv` for safe parsing and formatting.

```go
text := "123"
number, err := strconv.Atoi(text)
if err != nil {
    log.Fatal(err)
}
fmt.Println(number + 1, strconv.Itoa(number))
```

### 18. Use arithmetic and assignment operators

Arithmetic is type-safe; compound assignment updates a variable concisely.

```go
a, b := 10, 3
fmt.Println(a+b, a-b, a*b, a/b, a%b)
a += 5
fmt.Println(a)
```

### 19. Use comparison and logical operators

Comparisons return booleans; logical operators combine conditions.

```go
age := 25
hasID := true
allowed := age >= 18 && hasID
fmt.Println(allowed, age == 25, !hasID)
```

### 20. Understand scope and shadowing

Inner declarations can shadow outer variables. Avoid accidental shadowing, especially with errors.

```go
value := 10
if true {
    value := 20 // new inner variable
    fmt.Println(value)
}
fmt.Println(value) // still 10
```

## Part 3 — Control Flow and Functions

### 21. Write an `if` statement

Go conditions do not use parentheses and must evaluate to boolean.

```go
score := 85
if score >= 80 {
    fmt.Println("Excellent")
} else if score >= 50 {
    fmt.Println("Pass")
} else {
    fmt.Println("Try again")
}
```

### 22. Use initialization in `if`

A short statement can create a value scoped to the condition and its branches.

```go
if length := len("golang"); length > 5 {
    fmt.Println("long word:", length)
}
```

### 23. Write a classic `for` loop

`for` is Go's only loop keyword.

```go
for i := 1; i <= 5; i++ {
    fmt.Println(i)
}
```

### 24. Write while-style and infinite loops

Omit clauses for while-style or endless loops; use `break` to stop.

```go
count := 0
for count < 3 {
    count++
}
for {
    fmt.Println("runs once")
    break
}
```

### 25. Use `range`

`range` iterates over slices, arrays, maps, strings, and channels.

```go
names := []string{"Ana", "Ben", "Chen"}
for index, name := range names {
    fmt.Println(index, name)
}
```

### 26. Use `switch`

Cases break automatically. An expressionless switch is a readable alternative to long `if` chains.

```go
day := "Monday"
switch day {
case "Saturday", "Sunday":
    fmt.Println("weekend")
default:
    fmt.Println("weekday")
}
```

### 27. Declare and call functions

Functions declare typed parameters and return values.

```go
func add(a int, b int) int {
    return a + b
}

result := add(4, 6)
fmt.Println(result)
```

### 28. Return multiple values

Multiple returns are commonly used for a result plus an error.

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

### 29. Use variadic functions

A variadic final parameter accepts zero or more values as a slice.

```go
func sum(numbers ...int) int {
    total := 0
    for _, n := range numbers { total += n }
    return total
}
fmt.Println(sum(1, 2, 3, 4))
```

### 30. Use anonymous functions and closures

Functions are values. Closures capture variables from their surrounding scope.

```go
func counter() func() int {
    n := 0
    return func() int { n++; return n }
}
next := counter()
fmt.Println(next(), next())
```

## Part 4 — Collections, Structs, and Methods

### 31. Create and use arrays

Arrays have fixed length, and the length is part of the type.

```go
numbers := [3]int{10, 20, 30}
numbers[1] = 25
fmt.Println(numbers, len(numbers))
```

### 32. Create and append to slices

Slices are dynamic views over arrays. `append` returns the possibly replaced slice.

```go
skills := []string{"Go", "SQL"}
skills = append(skills, "Docker")
fmt.Println(skills, len(skills), cap(skills))
```

### 33. Slice and copy data

Slicing normally shares storage; `copy` creates independent elements.

```go
source := []int{1, 2, 3, 4}
part := source[1:3]
clone := make([]int, len(part))
copy(clone, part)
fmt.Println(part, clone)
```

### 34. Preallocate slices with `make`

Use `make` when size or expected capacity is known to reduce reallocations.

```go
items := make([]string, 0, 100)
items = append(items, "first")
fmt.Println(len(items), cap(items))
```

### 35. Create and update maps

Maps store key-value pairs and are created with a literal or `make`.

```go
ages := map[string]int{"Ana": 30}
ages["Ben"] = 25
age, exists := ages["Ana"]
delete(ages, "Ben")
fmt.Println(age, exists, ages)
```

### 36. Define structs

Structs group named fields into a domain type.

```go
type User struct {
    ID    int
    Name  string
    Email string
}

user := User{ID: 1, Name: "Siva", Email: "siva@example.com"}
fmt.Println(user.Name)
```

### 37. Add methods

A method is a function with a receiver. Pointer receivers can modify the original value.

```go
type Account struct { Balance float64 }

func (a *Account) Deposit(amount float64) {
    a.Balance += amount
}

account := Account{}
account.Deposit(500)
fmt.Println(account.Balance)
```

### 38. Use struct embedding

Embedding promotes selected behavior while preserving the embedded field.

```go
type Address struct { City string }
type Customer struct {
    Name string
    Address
}

c := Customer{Name: "Siva", Address: Address{City: "Chennai"}}
fmt.Println(c.City)
```

### 39. Use pointers safely

A pointer stores an address. Dereferencing reads or updates the pointed value.

```go
value := 10
pointer := &value
*pointer = 20
fmt.Println(value, pointer)
```

### 40. Model optional values with pointers

A pointer can distinguish missing from a type's zero value, which is useful in update requests.

```go
type UpdateUser struct {
    Name   *string `json:"name"`
    Active *bool   `json:"active"`
}

active := false
request := UpdateUser{Active: &active}
fmt.Println(request.Active != nil, *request.Active)
```

## Part 5 — Interfaces, Errors, and Generics

### 41. Define a small interface

Interfaces describe behavior. Types implement them implicitly by providing the methods.

```go
type Speaker interface { Speak() string }
type Dog struct{}
func (Dog) Speak() string { return "woof" }

var speaker Speaker = Dog{}
fmt.Println(speaker.Speak())
```

### 42. Accept interfaces and return concrete types

Functions should accept the behavior they need while constructors usually return concrete implementations.

```go
type Writer interface { Write([]byte) (int, error) }
func greet(w Writer) error {
    _, err := w.Write([]byte("hello\n"))
    return err
}

greet(os.Stdout)
```

### 43. Use type assertions

The comma-ok form safely extracts an interface's dynamic value.

```go
var value any = "golang"
text, ok := value.(string)
fmt.Println(text, ok)
```

### 44. Use type switches

A type switch handles several runtime types clearly.

```go
func describe(v any) {
    switch x := v.(type) {
    case int: fmt.Println("integer", x)
    case string: fmt.Println("string", x)
    default: fmt.Println("unknown")
    }
}
```

### 45. Create and return errors

Errors are values. Return them for expected failure conditions.

```go
func findUser(id int) (string, error) {
    if id <= 0 { return "", errors.New("invalid user ID") }
    return "Siva", nil
}
```

### 46. Wrap and inspect errors

Wrap with `%w` to preserve the cause; use `errors.Is` or `errors.As` rather than string matching.

```go
var ErrNotFound = errors.New("not found")
err := fmt.Errorf("load user: %w", ErrNotFound)
if errors.Is(err, ErrNotFound) {
    fmt.Println("return HTTP 404")
}
```

### 47. Create custom error types

Structured errors carry fields that callers can inspect.

```go
type ValidationError struct { Field, Message string }
func (e ValidationError) Error() string {
    return e.Field + ": " + e.Message
}

err := ValidationError{Field: "email", Message: "required"}
fmt.Println(err)
```

### 48. Use `panic` and `recover` carefully

Panic is for broken invariants, not ordinary validation. Recover only at a safe boundary.

```go
func safeRun() {
    defer func() {
        if value := recover(); value != nil { fmt.Println("recovered:", value) }
    }()
    panic("unexpected invariant")
}
```

### 49. Write a generic function

Type parameters make reusable algorithms type-safe.

```go
type Number interface { ~int | ~int64 | ~float64 }
func total[T Number](values []T) T {
    var result T
    for _, value := range values { result += value }
    return result
}
fmt.Println(total([]int{1, 2, 3}))
```

### 50. Write a generic collection

Generic types can create reusable containers while preserving element types.

```go
type Stack[T any] struct { items []T }
func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }
func (s *Stack[T]) Pop() T {
    last := len(s.items)-1
    v := s.items[last]
    s.items = s.items[:last]
    return v
}
```

## Part 6 — Files, JSON, Time, and Configuration

### 51. Read a complete file

`os.ReadFile` is convenient for reasonably sized files.

```go
data, err := os.ReadFile("config.txt")
if err != nil { log.Fatal(err) }
fmt.Println(string(data))
```

### 52. Write a complete file

`os.WriteFile` writes bytes with explicit file permissions.

```go
content := []byte("learning Go\n")
if err := os.WriteFile("notes.txt", content, 0644); err != nil {
    log.Fatal(err)
}
```

### 53. Stream a file line by line

A scanner avoids loading a large text file entirely into memory.

```go
file, err := os.Open("notes.txt")
if err != nil { log.Fatal(err) }
defer file.Close()
scanner := bufio.NewScanner(file)
for scanner.Scan() { fmt.Println(scanner.Text()) }
if err := scanner.Err(); err != nil { log.Fatal(err) }
```

### 54. Work with file paths

`filepath` builds platform-correct paths and walks directory trees.

```go
path := filepath.Join("data", "users.json")
fmt.Println(path, filepath.Ext(path))
filepath.WalkDir("data", func(path string, d fs.DirEntry, err error) error {
    if err == nil { fmt.Println(path) }
    return err
})
```

### 55. Encode JSON

Exported fields with tags control JSON names and omission behavior.

```go
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}
data, err := json.Marshal(User{ID: 1, Name: "Siva"})
if err != nil { log.Fatal(err) }
fmt.Println(string(data))
```

### 56. Decode JSON

Decode into a typed struct and handle malformed input.

```go
input := `{"id":1,"name":"Siva"}`
var user User
if err := json.Unmarshal([]byte(input), &user); err != nil {
    log.Fatal(err)
}
fmt.Printf("%+v\n", user)
```

### 57. Work with dates and durations

Use `time.Time`, duration constants, and explicit layouts.

```go
now := time.Now()
future := now.Add(30 * time.Minute)
formatted := future.Format("2006-01-02 15:04:05")
fmt.Println(formatted)
```

### 58. Use environment variables

Environment variables configure deployments without changing source code.

```go
port := os.Getenv("PORT")
if port == "" { port = "8080" }
fmt.Println("port:", port)
```

### 59. Parse command-line flags

The standard `flag` package creates simple CLI options.

```go
name := flag.String("name", "World", "name to greet")
count := flag.Int("count", 1, "number of greetings")
flag.Parse()
for i := 0; i < *count; i++ { fmt.Println("Hello", *name) }
```

### 60. Create typed application configuration

Collect configuration in a struct, apply defaults, and validate it at startup.

```go
type Config struct { Port, DatabaseURL string }
func loadConfig() (Config, error) {
    c := Config{Port: os.Getenv("PORT"), DatabaseURL: os.Getenv("DATABASE_URL")}
    if c.Port == "" { c.Port = "8080" }
    if c.DatabaseURL == "" { return Config{}, errors.New("DATABASE_URL is required") }
    return c, nil
}
```

## Part 7 — Testing, Modules, and Makefiles

### 61. Write a unit test

Test files end in `_test.go`; test functions begin with `Test`.

```go
func Add(a, b int) int { return a + b }

func TestAdd(t *testing.T) {
    got := Add(2, 3)
    if got != 5 { t.Fatalf("got %d, want 5", got) }
}
```

### 62. Write table-driven tests

A table makes many inputs and edge cases easy to add.

```go
func TestAddTable(t *testing.T) {
    tests := []struct{ name string; a, b, want int }{
        {"positive", 2, 3, 5},
        {"negative", -2, -3, -5},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            if got := Add(tt.a, tt.b); got != tt.want { t.Fatalf("got %d", got) }
        })
    }
}
```

### 63. Run tests and coverage

The Go tool runs package tests and can generate a browser-readable coverage report.

```bash
go test ./...
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### 64. Write a benchmark

Benchmarks use `testing.B` and repeat the measured operation `b.N` times.

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ { _ = Add(i, i) }
}
// Run: go test -bench=. -benchmem
```

### 65. Use the race detector

The race detector finds executed unsynchronized memory accesses.

```bash
go test -race ./...
go run -race .
```

### 66. Manage dependencies

`go get` adds or upgrades a dependency; `go mod tidy` removes unused requirements and adds missing ones.

```bash
go get github.com/gin-gonic/gin
go mod tidy
go list -m all
```

### 67. Understand `go.mod` and `go.sum`

`go.mod` declares the module and required versions; `go.sum` stores cryptographic checksums. Commit both.

```bash
cat go.mod
head -20 go.sum
go mod verify
```

### 68. Why use a Makefile?

A Makefile gives the team short, consistent commands for formatting, testing, building, running, and cleaning. Recipe lines must begin with a real tab.

```makefile
.PHONY: fmt test build run clean

fmt:
	go fmt ./...

test:
	go test -race ./...

build:
	go build -o bin/app ./cmd/api

run:
	go run ./cmd/api

clean:
	rm -rf bin
```

### 69. Use Makefile variables and help

Variables reduce repetition, while a help target documents available tasks.

```makefile
APP := api
BIN := bin/$(APP)

.PHONY: help build
help:
	@echo "make build  Build the API"
	@echo "make test   Run all tests"

build:
	go build -o $(BIN) ./cmd/api
```

### 70. Create a practical folder structure

Keep executables in `cmd`, private packages in `internal`, migrations and scripts in focused folders. Start simple and grow only when needed.

```text
my-api/
├── cmd/api/main.go
├── internal/config/config.go
├── internal/http/handler.go
├── internal/service/user.go
├── internal/store/user.go
├── migrations/
├── .env.example
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

## Part 8 — Concurrency and Context

### 71. Start a goroutine

Prefix a function call with `go` to run it concurrently. The process must wait if the work matters.

```go
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    fmt.Println("background work")
}()
wg.Wait()
```

### 72. Send values through channels

Channels safely communicate values between goroutines.

```go
messages := make(chan string)
go func() { messages <- "done" }()
fmt.Println(<-messages)
```

### 73. Use buffered channels

A buffer allows a limited number of sends without an immediate receiver.

```go
jobs := make(chan int, 2)
jobs <- 1
jobs <- 2
close(jobs)
for job := range jobs { fmt.Println(job) }
```

### 74. Select between channel operations

`select` waits for the first ready channel operation.

```go
select {
case message := <-messages:
    fmt.Println(message)
case <-time.After(time.Second):
    fmt.Println("timed out")
}
```

### 75. Protect shared state with a mutex

A mutex allows only one goroutine at a time inside the critical section.

```go
var mu sync.Mutex
count := 0
var wg sync.WaitGroup
for i := 0; i < 100; i++ {
    wg.Add(1)
    go func() { defer wg.Done(); mu.Lock(); count++; mu.Unlock() }()
}
wg.Wait()
fmt.Println(count)
```

### 76. Build a worker pool

A fixed worker count bounds concurrency and protects downstream resources.

```go
jobs := make(chan int)
var wg sync.WaitGroup
for worker := 1; worker <= 3; worker++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        for job := range jobs { fmt.Println("worker", id, "job", job) }
    }(worker)
}
for job := 1; job <= 10; job++ { jobs <- job }
close(jobs)
wg.Wait()
```

### 77. Use context cancellation

Context communicates that in-flight work should stop.

```go
ctx, cancel := context.WithCancel(context.Background())
go func() {
    <-ctx.Done()
    fmt.Println("stopped:", ctx.Err())
}()
cancel()
time.Sleep(10 * time.Millisecond)
```

### 78. Use context timeouts

A timeout limits how long an operation may run.

```go
ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
defer cancel()
select {
case <-time.After(time.Second): fmt.Println("finished")
case <-ctx.Done(): fmt.Println(ctx.Err())
}
```

### 79. Run parallel tasks with `errgroup`

`errgroup` joins goroutines, returns the first error, and can cancel siblings.

```go
group, ctx := errgroup.WithContext(context.Background())
for _, url := range urls {
    url := url
    group.Go(func() error { return fetch(ctx, url) })
}
if err := group.Wait(); err != nil { log.Fatal(err) }
```

### 80. Avoid goroutine leaks

Every goroutine needs a completion path. Make blocking sends and receives cancellation-aware.

```go
func send(ctx context.Context, output chan<- int, value int) error {
    select {
    case output <- value:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

## Part 9 — HTTP, Database, Logging, and Production Basics

### 81. Create a standard-library HTTP server

`net/http` can build APIs without a framework.

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    fmt.Fprint(w, `{"status":"ok"}`)
})
log.Fatal(http.ListenAndServe(":8080", mux))
```

### 82. Decode an HTTP JSON request

Limit the body, decode into a typed struct, and reject invalid JSON.

```go
type CreateUser struct { Name string `json:"name"` }
func createUser(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
    var input CreateUser
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        http.Error(w, "invalid JSON", http.StatusBadRequest); return
    }
    w.WriteHeader(http.StatusCreated)
}
```

### 83. Write JSON responses

Set headers before status and encode a typed response.

```go
func writeJSON(w http.ResponseWriter, status int, value any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    _ = json.NewEncoder(w).Encode(value)
}
```

### 84. Create HTTP middleware

Middleware wraps handlers for logging, authentication, recovery, metrics, and other shared concerns.

```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("method=%s path=%s duration=%s", r.Method, r.URL.Path, time.Since(start))
    })
}
```

### 85. Configure server timeouts

Production servers should not use unbounded defaults.

```go
server := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
}
```

### 86. Shut down gracefully

Stop accepting new traffic and allow active requests a bounded time to finish.

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
go func() { _ = server.ListenAndServe() }()
<-ctx.Done()
shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
_ = server.Shutdown(shutdownCtx)
```

### 87. Connect to a SQL database

`sql.DB` is a concurrency-safe connection pool, not one connection. The driver is imported separately.

```go
db, err := sql.Open("postgres", os.Getenv("DATABASE_URL"))
if err != nil { log.Fatal(err) }
db.SetMaxOpenConns(20)
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(30 * time.Minute)
if err := db.PingContext(ctx); err != nil { log.Fatal(err) }
```

### 88. Query rows safely

Use placeholders, pass context, scan typed values, check iteration errors, and close rows.

```go
rows, err := db.QueryContext(ctx, `SELECT id, name FROM users WHERE active = $1`, true)
if err != nil { return err }
defer rows.Close()
for rows.Next() {
    var id int; var name string
    if err := rows.Scan(&id, &name); err != nil { return err }
}
return rows.Err()
```

### 89. Use structured logging

`log/slog` emits searchable fields instead of hard-to-parse text.

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("request completed",
    "method", "GET",
    "path", "/users",
    "duration_ms", 12,
)
```

### 90. Add health, readiness, and metrics

Liveness shows the process is running; readiness shows it can serve; metrics reveal rate, errors, duration, and saturation.

```go
mux.HandleFunc("GET /health/live", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
})
mux.HandleFunc("GET /health/ready", func(w http.ResponseWriter, r *http.Request) {
    if err := db.PingContext(r.Context()); err != nil {
        http.Error(w, "not ready", http.StatusServiceUnavailable); return
    }
    w.WriteHeader(http.StatusOK)
})
```

## Part 10 — Build a Simple Gin REST API

### 91. Create the Gin project

Start a new module, install Gin, and create folders for the executable and internal code.

```bash
mkdir gin-user-api && cd gin-user-api
go mod init example.com/gin-user-api
go get github.com/gin-gonic/gin
mkdir -p cmd/api internal/user
```

### 92. Define the API model

Create `internal/user/model.go` with JSON tags and a typed request.

```go
package user

type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

type CreateRequest struct {
    Name string `json:"name" binding:"required,min=2"`
}
```

### 93. Create an in-memory store

Create `internal/user/store.go`. A mutex protects the map because Gin serves requests concurrently.

```go
package user

import "sync"

type Store struct {
    mu     sync.RWMutex
    nextID int
    users  map[int]User
}

func NewStore() *Store { return &Store{nextID: 1, users: make(map[int]User)} }
```

### 94. Implement store operations

Add create, list, and get methods while keeping locking inside the store.

```go
func (s *Store) Create(name string) User {
    s.mu.Lock(); defer s.mu.Unlock()
    u := User{ID: s.nextID, Name: name}
    s.users[u.ID] = u; s.nextID++
    return u
}
func (s *Store) List() []User {
    s.mu.RLock(); defer s.mu.RUnlock()
    out := make([]User, 0, len(s.users))
    for _, u := range s.users { out = append(out, u) }
    return out
}
func (s *Store) Get(id int) (User, bool) {
    s.mu.RLock(); defer s.mu.RUnlock()
    u, ok := s.users[id]; return u, ok
}
```

### 95. Create the Gin handler

Create `internal/user/handler.go`; inject the store rather than using global state.

```go
package user

import "github.com/gin-gonic/gin"

type Handler struct { store *Store }
func NewHandler(store *Store) *Handler { return &Handler{store: store} }
```

### 96. Implement create and list endpoints

Bind and validate JSON, then return appropriate HTTP status codes.

```go
func (h *Handler) Create(c *gin.Context) {
    var input CreateRequest
    if err := c.ShouldBindJSON(&input); err != nil {
        c.JSON(400, gin.H{"error": err.Error()}); return
    }
    c.JSON(201, h.store.Create(input.Name))
}
func (h *Handler) List(c *gin.Context) {
    c.JSON(200, h.store.List())
}
```

### 97. Implement a path-parameter endpoint

Convert the string ID and distinguish invalid input from a missing resource.

```go
func (h *Handler) Get(c *gin.Context) {
    id, err := strconv.Atoi(c.Param("id"))
    if err != nil { c.JSON(400, gin.H{"error":"invalid ID"}); return }
    found, ok := h.store.Get(id)
    if !ok { c.JSON(404, gin.H{"error":"user not found"}); return }
    c.JSON(200, found)
}
```

### 98. Register routes and run Gin

Create `cmd/api/main.go`, wire dependencies, group routes, and start the server.

```go
package main

import (
    "github.com/gin-gonic/gin"
    "example.com/gin-user-api/internal/user"
)
func main() {
    router := gin.Default()
    store := user.NewStore()
    handler := user.NewHandler(store)
    users := router.Group("/api/v1/users")
    users.POST("", handler.Create)
    users.GET("", handler.List)
    users.GET("/:id", handler.Get)
    router.Run(":8080")
}
```

### 99. Run and test the API manually

Start the application, then use curl from a second terminal.

```bash
go fmt ./...
go mod tidy
go run ./cmd/api

# Another terminal:
curl -X POST http://localhost:8080/api/v1/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Siva"}'
curl http://localhost:8080/api/v1/users
curl http://localhost:8080/api/v1/users/1
```

### 100. Add Makefile commands for the Gin API

Create `Makefile` so every developer uses the same commands. Recipe indentation must be a real tab.

```makefile
APP := gin-user-api

.PHONY: run fmt test race build tidy
run:
	go run ./cmd/api
fmt:
	go fmt ./...
test:
	go test ./...
race:
	go test -race ./...
build:
	go build -o bin/$(APP) ./cmd/api
tidy:
	go mod tidy
```

## Final practice projects

After completing the 100 concepts, build these in order:

1. CLI calculator with flags and error handling.
2. File-based task manager using JSON persistence.
3. Concurrent URL checker with worker pools and context cancellation.
4. Standard-library REST API with tests and graceful shutdown.
5. Gin CRUD API backed by PostgreSQL, migrations, structured logs, metrics, Docker, and CI.

## Everyday Go command reference

```bash
go version                 # Show installed Go version
go mod init <module>       # Start a module
go run .                   # Compile temporarily and run
go build ./...             # Compile every package
go test ./...              # Run all tests
go test -race ./...        # Detect executed data races
go test -cover ./...       # Show test coverage
go fmt ./...               # Format source
go vet ./...               # Run standard static checks
go mod tidy                # Synchronize module files
go get <module>@<version>  # Add or change a dependency
go list ./...              # List project packages
go doc <package>           # Read documentation
```

## Learning completion checklist

- I can create a module, write a Go file, run it, and build a binary.
- I understand variables, types, control flow, functions, slices, maps, and structs.
- I can use methods, interfaces, errors, JSON, files, flags, and configuration.
- I can write unit tests, table tests, benchmarks, and race-enabled tests.
- I understand why a Makefile is useful and can create common targets.
- I can organize a small service without unnecessary folders.
- I can use goroutines, channels, mutexes, contexts, and bounded workers.
- I can build and safely shut down an HTTP server.
- I understand SQL pools, structured logs, health checks, and basic metrics.
- I can build, run, and manually test a Gin REST API.
