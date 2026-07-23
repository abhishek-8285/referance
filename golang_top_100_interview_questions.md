# Golang Senior Backend Developer — Top 100 Interview Questions & Answers

This handbook compiles the top 100 Go interview questions, organized by topic. Each question is answered with core concepts, runtime/compiler internals, idiomatic code examples, and interview pro-tips to help you demonstrate production-grade expertise.

---

## Table of Contents
1. [Section 1: Go Language Basics & Syntax (1–15)](#section-1-go-language-basics--syntax-115)
2. [Section 2: Data Structures — Arrays, Slices & Maps (16–30)](#section-2-data-structures--arrays-slices--maps-1630)
3. [Section 3: Structs, Pointers & Memory Layout (31–45)](#section-3-structs-pointers--memory-layout-3145)
4. [Section 4: Interfaces & Type System (46–55)](#section-4-interfaces--type-system-4655)
5. [Section 5: Concurrency — Goroutines & Channels (56–70)](#section-5-concurrency--goroutines--channels-5670)
6. [Section 6: Concurrency Primitives & Memory Model (71–80)](#section-6-concurrency-primitives--memory-model-7180)
7. [Section 7: Context & Error Handling (81–90)](#section-7-context--error-handling-8190)
8. [Section 8: Compiler Internals, Memory Management & GC (91–100)](#section-8-compiler-internals-memory-management--gc-91100)
9. [Section 9: 2026 Advanced Topics & Production Engineering (101–130)](#section-9-2026-advanced-topics--production-engineering-101130)
10. [Section 10: System Design & Latest Go Capabilities (131–157)](#section-10-system-design--latest-go-capabilities-131157)

---

## Section 1: Go Language Basics & Syntax (1–15)

### 1. What are the zero values of basic types in Go?
*   **Core Concept**: In Go, variables are never left uninitialized. If declared without an explicit value, they are automatically initialized to their type's "zero value".
*   **Internals**: The Go compiler ensures that memory allocated for variables is cleared (zeroed out) upon allocation.
*   **Values**:
    *   Numeric types (`int`, `float64`, etc.): `0` / `0.0`
    *   Booleans: `false`
    *   Strings: `""` (empty string, represented internally as a slice header with length 0 and nil pointer)
    *   Pointers, Functions, Interfaces, Slices, Channels, Maps: `nil`
    *   Structs: A struct with all its fields set to their respective zero values.

### 2. What is `iota` and how is it used?
*   **Core Concept**: `iota` is a predeclared identifier that represents successive untyped integer constants. It is reset to `0` whenever the reserved word `const` appears in the source and increments after each ConstSpec.
*   **Code Example**:
    ```go
    const (
        Low = iota // 0
        Medium     // 1
        High       // 2
    )
    // Bitmasking example
    const (
        ReadPermission = 1 << iota // 1 (0001)
        WritePermission            // 2 (0010)
        ExecutePermission          // 4 (0100)
    )
    ```
*   **Interview Pro-Tip**: Mention that using `_` can skip values (e.g., `_ = iota`), and `iota` values can be modified using expressions like `iota * 10`.

### 3. How do constants differ from variables in Go?
*   **Core Concept**: Constants are expressions evaluated at compile time and must be assignable to a basic type (boolean, numeric, or string). Variables are storage locations allocated at runtime.
*   **Internals**: Go constants can be typed or untyped. Untyped constants have no manifest type and act like literal values, allowing for flexible arithmetic without explicit casting.
*   **Interview Pro-Tip**: Constants do not reside at a specific memory address; thus, you cannot take the address of a constant (`&myConst` will fail to compile).

### 4. What is the difference between `var` and `:=` declarations?
*   **Core Concept**: `var` is the standard declaration keyword that can be used at both package level and local function block levels. `:=` is the short declaration syntax, usable only inside functions.
*   **Key Differences**:
    *   `:=` performs type inference and requires that at least one of the variables on the left-hand side is new.
    *   `var` is used to declare variables with an explicit type, or when initializing zero values.
*   **Interview Pro-Tip**: Explain variable shadowing. If you use `:=` in an inner block with a variable name that exists in the outer block, it declares a *new* variable, leaving the outer one unchanged, which is a common source of bugs.

### 5. How does Go handle type conversion? Is there implicit conversion?
*   **Core Concept**: Go does not perform *any* implicit type conversion (coercion), even between identical underlying types or different numeric precisions (e.g., `int32` to `int64`).
*   **Code Example**:
    ```go
    var a int32 = 42
    var b int64 = int64(a) // Explicit conversion required
    ```
*   **Interview Pro-Tip**: Point out that named types (e.g., `type MyInt int`) require explicit conversion to their base types, preventing logical mix-ups in domain modeling.

### 6. Explain the difference between `new()` and `make()`.
*   **Core Concept**: `new()` allocates zeroed memory, while `make()` allocates and initializes slices, maps, and channels.
*   **Comparison**:
    | Feature | `new(T)` | `make(T, args)` |
    | :--- | :--- | :--- |
    | **Target Types** | Any type | Slices, Maps, Channels |
    | **Returns** | Pointer to zeroed type `*T` | Initialized value of type `T` |
    | **Internals** | Allocates zero-filled memory | Allocates and sets up runtime headers |

### 7. What is string immutability in Go and how does it affect memory?
*   **Core Concept**: In Go, strings are immutable. Once created, their characters cannot be modified.
*   **Internals**: A string is a 2-word header: a pointer to a read-only backing byte array and a length. Modifying a string creates a new string header pointing to a new or shared memory slice.
*   **Interview Pro-Tip**: Casting `[]byte` to `string` and vice-versa copies the backing array to preserve immutability. To avoid allocations in high-performance paths, use `string(byteSlice)` only when necessary, or leverage `unsafe` conversions if profiles show bottlenecks.

### 8. Explain the difference between `rune` and `byte`.
*   **Core Concept**: `byte` is an alias for `uint8` (representing raw ASCII/binary data), whereas `rune` is an alias for `int32` (representing a Unicode Code Point).
*   **Internals**: A string in Go is a sequence of UTF-8 encoded bytes. Iterating using `range` on a string yields index and `rune` (code points), while indexing using `s[i]` accesses raw bytes.

### 9. How do you efficiently concatenate strings in Go? Why?
*   **Core Concept**: Using the `+` operator in a loop is highly inefficient because it allocates a new string (and copies data) on every step.
*   **Best Practices**:
    1.  **`strings.Builder`**: The idiomatic way. It allocates a backing byte buffer that grows dynamically using a slice-like strategy and allows final string generation without extra memory copy.
    2.  **`strings.Join`**: Best when you already have a slice of strings.
*   **Code Example**:
    ```go
    var sb strings.Builder
    sb.Grow(100) // Pre-allocate buffer for maximum efficiency
    for _, s := range items {
        sb.WriteString(s)
    }
    result := sb.String()
    ```

### 10. What is a method receiver? Explain pointer vs. value receivers.
*   **Core Concept**: A method receiver attaches a function to a struct or type.
*   **Rules for Selection**:
    *   **Pointer Receiver (`*T`)**:
        *   Can modify the receiver's fields.
        *   Avoids copying large structures on every method call.
        *   Satisfies the interface even if the method is called on a value (Go automatically takes the address).
    *   **Value Receiver (`T`)**:
        *   Guarantees safety against modification (mutations affect a copy).
        *   For small, immutable types (like `time.Time` or basic coordinates).

### 11. How does the `defer` keyword work under the hood?
*   **Core Concept**: `defer` schedules a function call to be executed immediately before the surrounding function returns.
*   **Internals**: 
    Historically, Go stored deferred calls on a runtime heap-allocated linked list (`_defer`). Since Go 1.13 and 1.14:
    *   **Stack Allocation**: Small, static defers are allocated on the stack to bypass heap overhead.
    *   **Open-coded Defers**: The compiler inline-injects deferred calls directly before return statements when the number of defers is known at compile-time and contains no loops. This reduces `defer` overhead to near zero.

### 12. What happens if a function has multiple `defer` statements?
*   **Core Concept**: Deferred function calls are pushed onto a LIFO (Last-In, First-Out) stack.
*   **Order**: The last deferred statement defined in a function is the first one executed.
*   **Code Example**:
    ```go
    defer fmt.Print("1")
    defer fmt.Print("2")
    defer fmt.Print("3")
    // Output: 321
    ```

### 13. How does `defer` evaluate its arguments?
*   **Core Concept**: The arguments to a deferred function are evaluated **immediately** when the `defer` statement is reached, not when the actual call executes.
*   **Code Example**:
    ```go
    i := 0
    defer fmt.Println(i) // i evaluates to 0 immediately
    i++
    // Prints: 0 (not 1)
    ```
*   **Interview Pro-Tip**: If you need delayed evaluation, wrap the deferred call in an anonymous closure that accesses the variable by reference: `defer func() { fmt.Println(i) }()`.

### 14. What are the scoping rules of variables in Go?
*   **Core Concept**: Go is lexically scoped using blocks (delimited by `{}`).
*   **Levels**:
    *   **Universe Block**: Predeclared identifiers (e.g., `int`, `true`, `make`).
    *   **Package Block**: Variables declared outside functions. Visible to all files in the package.
    *   **File Block**: Specific to file imports.
    *   **Local Block**: Variables declared inside functions, including parameters, return variables, or nested scopes (`if`, `for`, `switch`).

### 15. What are shadowing variables, and how do you detect them?
*   **Core Concept**: Variable shadowing occurs when a variable declared within an inner scope has the same name as a variable in an outer scope, blocking access to the outer variable.
*   **Detection**: Use the `go vet` tool or the `shadow` linter:
    ```bash
    go install golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow@latest
    shadow ./...
    ```

---

## Section 2: Data Structures — Arrays, Slices & Maps (16–30)

### 16. What is the difference between an array and a slice?
*   **Core Concept**: 
    *   An **array** has a fixed size defined at compile-time (e.g., `[5]int`), and its size is part of its type. Arrays are value types; passing them copies the entire memory block.
    *   A **slice** is a dynamic view into a underlying array (e.g., `[]int`), whose size is not fixed. Slices are reference descriptors.

### 17. Explain the internal structure of a slice header.
*   **Internals**: A slice is represented by a struct (defined in `runtime/slice.go`):
    ```go
    type slice struct {
        array unsafe.Pointer // Pointer to the underlying array
        len   int            // Current length of the slice
        cap   int            // Total capacity of the backing array
    }
    ```
*   **Size**: A slice header occupies 24 bytes on 64-bit architectures (8 bytes each for pointer, length, and capacity).

### 18. How does `append()` work, and what is the slice growth algorithm?
*   **Core Concept**: `append` adds elements to a slice. If `len + additions > cap`, it allocates a new backing array, copies existing elements, and updates the slice header.
*   **Growth Algorithm (Go 1.18+)**:
    *   If the requested capacity is more than double the current capacity, it allocates the requested capacity.
    *   Otherwise, if the old capacity is less than 256, it doubles the capacity (`grow = 2.0`).
    *   If the old capacity is 256 or more, it grows by a formula: `newcap += (newcap + 3*256) / 4`. This smoothly transitions the growth factor from `2.0` down toward `1.25` as the slice gets larger.
    *   Finally, the memory allocator rounds up the size to align with the memory block pools for performance.

### 19. What are the performance implications of reslicing?
*   **Core Concept**: Reslicing (e.g., `subSlice := s[1:4]`) creates a new slice header pointing to the same backing array.
*   **Implication**: Since the sub-slice references the original backing array, the garbage collector **cannot** reclaim the backing array, even if the large parent slice is no longer referenced. This can cause memory leaks.
*   **Fix**: To isolate the data, copy the sub-slice into a newly allocated slice using `copy()`.

### 20. How does passing a slice to a function affect the backing array?
*   **Core Concept**: Slices are passed by value, meaning the slice header (pointer, length, capacity) is copied.
*   **Behavior**:
    *   Since the copied header shares the same backing array pointer, modifying elements inside the function modifies the original array.
    *   However, if the function performs an `append` that triggers a resize, a new array is allocated for the local slice. The original slice header in the caller remains unchanged (it still points to the old array).

### 21. How do you copy a slice safely without sharing the backing array?
*   **Core Concept**: Use the built-in `copy` function, ensuring the destination slice is pre-allocated.
*   **Code Example**:
    ```go
    src := []int{1, 2, 3}
    dst := make([]int, len(src)) // Capacity and len must be set!
    copy(dst, src)
    ```

### 22. What is the internal structure of a map in Go?
*   **Internals**: A map is represented as a pointer to the `hmap` struct (defined in `runtime/map.go`):
    ```go
    type hmap struct {
        count      int            // Number of elements
        flags      uint8
        B          uint8          // log_2 of number of buckets (can hold 2^B buckets)
        noverflow  uint16         // approximate number of overflow buckets
        hash0      uint32         // hash seed
        buckets    unsafe.Pointer // array of 2^B Buckets
        oldbuckets unsafe.Pointer // previous bucket array during resizing
        nevacuate  uintptr        // progress counter for evacuation
        extra      *mapextra      // optional fields
    }
    ```
    Each bucket (`bmap`) holds up to 8 key-value pairs grouped together in memory to optimize CPU cache utilization.

### 23. Why are Go maps not thread-safe, and what happens on concurrent write?
*   **Core Concept**: Go maps are optimized for single-threaded performance. Adding locks internally would penalize all maps.
*   **Runtime Action**: If the runtime detects concurrent read and write operations on the same map, it panics with a non-recoverable error: `fatal error: concurrent map writes`.
*   **Solutions**: Use `sync.Map` or wrap the map with `sync.RWMutex`.

### 24. How does Go resolve hash collisions in maps?
*   **Core Concept**: Go uses chaining with overflow buckets.
*   **Internals**: When a key hashes to a bucket that is full (already has 8 keys), Go allocates an overflow bucket (`bmap`) and chains it to the original bucket via an internal `overflow` pointer in `mapextra`.

### 25. Explain the map growth and evacuation process during a resize.
*   **Core Concept**: Resizing occurs when the map load factor exceeds 6.5 (items/buckets) or if there are too many overflow buckets.
*   **Evacuation Process**:
    *   Go allocates a new bucket array that is double the size of the old one (updating `oldbuckets`).
    *   To avoid blocking, Go uses **incremental evacuation**. Buckets are relocated ("evacuated") to the new memory space only when the map is mutated (writes/deletes).
    *   Reads check both `oldbuckets` and `buckets` depending on if the target bucket has been evacuated yet.

### 26. Can you use a slice or map as a map key? Why or why not?
*   **Core Concept**: Map keys must be comparable (implement the `==` operator).
*   **Rules**:
    *   Slices, maps, and functions are **not** comparable and cannot be used as map keys.
    *   Structs, arrays, and interfaces *can* be keys if their underlying elements are comparable.

### 27. What is the load factor of a map, and when does resizing trigger?
*   **Core Concept**: The load factor is: `count / 2^B`.
*   **Trigger**: Resizing is triggered when the load factor crosses `6.5`. At this point, the density is too high, leading to collision chains and poor search complexity ($O(N)$ instead of $O(1)$).

### 28. How does the `delete` function work on a map, and does it free memory?
*   **Core Concept**: `delete(m, key)` removes the entry from the map.
*   **Internals**: It clears the slots in the bucket but **does not** free the allocated bucket memory. The map retains its peak bucket allocations.
*   **Interview Pro-Tip**: To free map memory, you must garbage collect the map by setting it to `nil` or creating a new map and copying remaining entries.

### 29. How do you iterate over a map in a predictable/sorted order?
*   **Core Concept**: Go map iteration order is intentionally randomized to prevent developers from relying on key ordering.
*   **How-To**: Collect keys in a slice, sort them, and iterate.
    ```go
    keys := make([]string, 0, len(m))
    for k := range m {
        keys = append(keys, k)
    }
    sort.Strings(keys)
    for _, k := range keys {
        fmt.Println(k, m[k])
    }
    ```

### 30. What is the difference between a `nil` map and an empty map?
*   **Comparison**:
    *   **`nil` Map (`var m map[string]int`)**: Read-safe (returns zero value), but writing causes a panic.
    *   **Empty Map (`m := make(map[string]int)`)**: Initialized, read/write safe.

---

## Section 3: Structs, Pointers & Memory Layout (31–45)

### 31. What is the difference between value semantics and pointer semantics?
*   **Core Concept**:
    *   **Value Semantics**: Operations work on a copy of the data. Modifying the copy does not affect the original.
    *   **Pointer Semantics**: Operations work on the address of the data. Modifying via pointer changes the original variable.

### 32. What is struct embedding, and how does it implement composition?
*   **Core Concept**: Go does not support class-based inheritance. Instead, it uses struct embedding (anonymous fields) to compose behaviors.
*   **Code Example**:
    ```go
    type Person struct { Name string }
    type Employee struct {
        Person // Embedded field
        ID     int
    }
    ```
*   **Behavior**: Outer struct gains direct access to inner fields and methods (promotion).

### 33. How does Go handle name collisions in embedded structs?
*   **Core Concept**: If an outer struct and an embedded struct share a field name, the outer field shadows the inner field.
*   **Resolution**: To access the shadowed inner field, use the explicit type name: `employee.Person.Name`.

### 34. Can a struct implement an interface without declaring it?
*   **Core Concept**: Yes. Go interfaces are satisfied implicitly (duck typing). If a struct defines the exact method signatures defined in an interface, it implements that interface.

### 35. How do struct tags work, and how does reflection read them?
*   **Core Concept**: Struct tags are metadata strings attached to struct fields.
*   **Internals**: They are stored in the binary's metadata and read using the `reflect` package at runtime.
    ```go
    type User struct {
        Name string `json:"name"`
    }
    t := reflect.TypeOf(User{})
    field, _ := t.FieldByName("Name")
    tagValue := field.Tag.Get("json") // "name"
    ```

### 36. Are pointers in Go arithmetic-safe? How do you perform pointer arithmetic?
*   **Core Concept**: Standard Go pointers (`*T`) do not support arithmetic to prevent memory corruption.
*   **Workaround**: Pointer arithmetic requires the `unsafe` package and `uintptr`.
    ```go
    ptr := unsafe.Pointer(uintptr(unsafe.Pointer(&structVar)) + offset)
    ```

### 37. What is the purpose of the `unsafe` package?
*   **Core Concept**: `unsafe` allows bypassing type safety and memory boundaries. It is typically used for optimization or low-level system integrations (e.g., system calls or direct memory mapping).

### 38. Explain struct memory alignment and padding.
*   **Core Concept**: CPUs read memory in words (e.g., 8 bytes on 64-bit systems). The compiler pads structs so that fields sit on memory addresses divisible by their size (alignment).
*   **Optimization**: Arrange fields from largest to smallest to minimize padding.
    ```go
    // Poor Alignment (Size: 24 bytes)
    type Bad struct {
        a bool  // 1 byte (+7 padding)
        b int64 // 8 bytes
        c bool  // 1 byte (+7 padding)
    }
    // Good Alignment (Size: 16 bytes)
    type Good struct {
        b int64 // 8 bytes
        a bool  // 1 byte
        c bool  // 1 byte (+6 padding)
    }
    ```

### 39. What is the difference between assigning a struct and a pointer to a struct?
*   **Core Concept**: Assigning a struct (`s1 := s2`) copies the struct values (allocation on stack/heap). Assigning a pointer (`p1 := &s2`) copies only the 8-byte memory address.

### 40. How do you implement a Singleton pattern in Go?
*   **Core Concept**: Use `sync.Once` to ensure thread-safe, lazy initialization.
    ```go
    var (
        instance *Database
        once     sync.Once
    )
    func GetDB() *Database {
        once.Do(func() {
            instance = &Database{}
        })
        return instance
    }
    ```

### 41. How do you implement a Factory pattern in Go?
*   **Core Concept**: Return an interface type rather than a concrete struct.
    ```go
    type PaymentGateway interface { Pay(amount float64) }
    func NewPaymentGateway(provider string) PaymentGateway {
        switch provider {
        case "stripe": return &Stripe{}
        default: return &PayPal{}
        }
    }
    ```

### 42. How does the Builder pattern look in Go?
*   **Core Concept**: Use functional options to build configurations cleanly.
    ```go
    type Server struct { port int }
    type Option func(*Server)
    func WithPort(port int) Option {
        return func(s *Server) { s.port = port }
    }
    func NewServer(opts ...Option) *Server {
        s := &Server{port: 8080} // Default
        for _, opt := range opts { opt(s) }
        return s
    }
    ```

### 43. What is the Decorator pattern in Go, and how is it used in HTTP?
*   **Core Concept**: Wrapping functions to inject behavior (logging, auth, metrics) without changing function interfaces.
    ```go
    func LoggingMiddleware(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            log.Println("Request path:", r.URL.Path)
            next.ServeHTTP(w, r)
        })
    }
    ```

### 44. How does type embedding differ from interface embedding?
*   **Core Concept**: Type embedding puts a concrete type's fields/methods inside a struct. Interface embedding composes multiple interfaces into a larger interface (e.g., `io.ReadWriter` embeds `io.Reader` and `io.Writer`).

### 45. What is the memory cost of a struct with zero-sized fields?
*   **Core Concept**: A struct with zero-sized fields (like `struct{}` or `[0]int`) takes `0` bytes.
*   **Gotcha**: If a zero-sized field is the *last* field in a struct, the compiler adds 1 byte of padding to prevent pointing beyond the allocated memory segment, which would confuse the garbage collector.

---

## Section 4: Interfaces & Type System (46–55)

### 46. What is the internal structure of an interface in Go?
*   **Internals**: Defined in `runtime/runtime2.go`. Go has two interface structures:
    1.  `eface` (Empty interface: `interface{}` or `any`):
        ```go
        type eface struct {
            _type *_type          // Type metadata
            data  unsafe.Pointer // Pointer to actual concrete value
        }
        ```
    2.  `iface` (Non-empty interface):
        ```go
        type iface struct {
            tab  *itab            // Concrete type implementation matching the interface
            data unsafe.Pointer   // Pointer to actual concrete value
        }
        ```

### 47. What is the "nil interface" gotcha?
*   **Core Concept**: An interface value is `nil` **only** if both its dynamic type information and dynamic value are `nil`.
*   **Pitfall**:
    ```go
    var buf *bytes.Buffer = nil
    var out io.Writer = buf
    fmt.Println(out == nil) // False! Because out has dynamic type "*bytes.Buffer"
    ```
*   **Fix**: Never assign a typed nil pointer to an interface. Return interface types directly or ensure checks verify type validity.

### 48. What is a type assertion, and how does it differ from a type switch?
*   **Core Concept**:
    *   **Type Assertion**: Extracts the concrete value from an interface.
        ```go
        str, ok := val.(string)
        ```
    *   **Type Switch**: Evaluates multiple concrete types dynamically.
        ```go
        switch v := val.(type) {
        case string: // v is string
        case int:    // v is int
        }
        ```

### 49. What is the empty interface (`any`), and when should it be avoided?
*   **Core Concept**: `any` represents any value. It bypasses compile-time type safety and incurs runtime overhead (due to dynamic dispatch and heap allocation). Avoid using it unless writing generalized serialization/reflection libraries.

### 50. How does compile-time interface satisfaction check work?
*   **Core Concept**: Use an anonymous global assignment using a typed nil pointer to force the compiler to assert compliance at compile-time:
    ```go
    var _ io.Writer = (*MyWriter)(nil)
    ```

### 51. What is dynamic dispatch in Go, and how does it impact performance?
*   **Core Concept**: The process of determining which method to call at runtime.
*   **Performance**: Since Go doesn't know the method target at compile-time, interface method calls require looking up the function pointer inside the `itab` table, which prevents compiler optimizations like inlining.

### 52. Can interfaces define fields? Why or why not?
*   **Core Concept**: No. Interfaces in Go describe behavior, not state. This design keeps interfaces highly decouplable.

### 53. How do Generics work in Go? What are type constraints?
*   **Core Concept**: Generics (introduced in Go 1.18) allow writing code parameterized by types.
    ```go
    func GetKeys[K comparable, V any](m map[K]V) []K
    ```
*   **Type Constraints**: Interfaces that list allowed types (e.g., `comparable`, `any`, or custom unions `int | float64`).

### 54. What is the performance difference between interfaces and generics?
*   **Internals**:
    *   **Interfaces**: Use dynamic dispatch via runtime `itab` resolution.
    *   **Generics**: Use a hybrid approach: **Monomorphization** (generating concrete code for unique types) and **GC Shape Stenciling** (reusing same underlying pointer representation to reduce binary size). Generics allow static method dispatch, making them generally faster than interfaces inside hot loops.

### 55. What is a type set in the context of Go interfaces?
*   **Core Concept**: With Generics, interfaces define a *type set* (the set of all types that satisfy the interface). An interface can contain type terms like `type Numeric interface { ~int | ~float64 }` to restrict type parameters.

---

## Section 5: Concurrency — Goroutines & Channels (56–70)

### 56. What is a Goroutine, and how does its memory footprint compare to an OS thread?
*   **Comparison**:
    | Dimension | OS Thread | Goroutine |
    | :--- | :--- | :--- |
    | **Memory** | ~1MB (fixed size stack) | ~2KB (dynamically resizing) |
    | **Scheduling** | Managed by OS Kernel (preemptive) | Managed by Go Runtime (GPM) |
    | **Context Switch**| Expensive (kernel trap, CPU registers saved) | Cheap (user-space swap, ~10ns) |

### 57. Explain the GMP Scheduler model.
*   **Core Concept**: Go utilizes a user-space scheduler composed of three elements:
    *   **G (Goroutine)**: Represents the runtime goroutine state (stack, program counter).
    *   **M (Machine)**: An OS thread managed by the OS kernel.
    *   **P (Processor)**: Represents execution resources required to run Go code. The number of Ps defaults to `GOMAXPROCS`.
*   **Queue Architecture**: Each P has a local run queue of Gs. There is also a global run queue of Gs.

```mermaid
graph TD
    subgraph GMP Scheduler
        GR[Global Run Queue]
        M1[OS Thread: M]
        P1[Processor: P]
        G1[Goroutine: G1]
        G2[Goroutine: G2]
        G3[Goroutine: G3]
        
        M1 <--> P1
        P1 --> G1
        P1 --> G2
        P1 --> G3
    end
```

### 58. What is work stealing in the Go scheduler?
*   **Core Concept**: To maximize core utilization, if a P runs out of Gs in its local queue:
    1.  It checks the global run queue.
    2.  It checks the network poller.
    3.  If still empty, it randomly selects another P and "steals" half of its local run queue Gs.

### 59. How does the scheduler handle blocking system calls vs network I/O?
*   **Syscalls**: When a G makes a blocking system call, the scheduler detaches M from P. P gets assigned a new or idle thread M to run other Gs. Once the syscall completes, the G is put back in a queue.
*   **Network I/O**: Go uses a **Netpoller** (using `epoll` on Linux, `kqueue` on macOS). When a G blocks on network I/O, it is parked in the Netpoller. P immediately runs another G. When the network data arrives, the netpoller marks the parked G as runnable, and it joins a P's queue.

### 60. Cooperative vs. Asynchronous Preemption.
*   **Go < 1.14 (Cooperative)**: Preemption only occurred at function prologues (stack checks). A tight loop without function calls could starve a scheduler thread.
*   **Go 1.14+ (Asynchronous)**: The runtime uses OS signals (`SIGURG` on Unix) to preempt goroutines running in infinite loops, allowing true non-cooperative preemption.

### 61. What is the difference between buffered and unbuffered channels?
*   **Unbuffered**: Sends and receives block until both sender and receiver are synchronized (synchronous handoff).
*   **Buffered**: Has an internal ring buffer. Senders only block if the buffer is full; receivers block only if the buffer is empty.

### 62. Explain the internal structure of a channel.
*   **Internals**: A channel is represented by the `hchan` struct (defined in `runtime/chan.go`):
    ```go
    type hchan struct {
        qcount   uint           // total data in the queue
        dataqsiz uint           // size of circular queue
        buf      unsafe.Pointer // points to an array of dataqsiz elements
        elemsize uint16
        closed   uint32
        elemtype *_type         // element type
        sendx    uint           // send index
        recvx    uint           // receive index
        recvq    waitq          // list of waiting receivers (sudog list)
        sendq    waitq          // list of waiting senders (sudog list)
        lock     mutex          // guards all fields in hchan
    }
    ```

### 63. What happens when you send to or receive from a `nil` channel?
*   **Core Concept**: Operations on a `nil` channel block forever.
    *   Sending to `nil` channel: Blocks forever.
    *   Receiving from `nil` channel: Blocks forever.
    *   Closing a `nil` channel: Panics immediately.

### 64. What happens when you send to or receive from a closed channel?
*   *   Sending to a closed channel: **Panics** (`panic: send on closed channel`).
    *   Closing a closed channel: **Panics** (`panic: close of closed channel`).
    *   Receiving from a closed channel: Returns immediately with the zero value of the type and the ok status as `false` (`v, ok := <-ch`).

### 65. What are the rules for safely closing a channel?
*   **Rule**: Never close a channel from the receiver side, and never close a channel if there are multiple concurrent senders.
*   **Pattern**: The sender(s) should coordinate, and the last sender should close the channel. Use a control channel or a `sync.Once` wrapper if needed.

### 66. How does the `select` statement select a case under the hood?
*   **Internals**: The `select` statement performs a pseudo-random permutation of the case statements to ensure fair selection and prevent starvation. It locks all participating channels, checks if any are ready, and blocks if none are (attaching the G to the `sendq` or `recvq` of all channels).

### 67. What is a goroutine leak? How do you prevent it?
*   **Core Concept**: A leak occurs when a goroutine is created but cannot exit because it is blocked waiting for resources (like writing to an unbuffered channel with no receiver).
*   **Prevention**: Always ensure channels have timeouts, or utilize the `context` package to propagate cancellation.

### 68. How do you implement a worker pool pattern in Go?
*   **Code Example**:
    ```go
    func worker(id int, jobs <-chan int, results chan<- int) {
        for j := range jobs {
            results <- j * 2
        }
    }
    ```

### 69. What is the fan-out/fan-in pattern?
*   **Fan-out**: Distributing work among multiple goroutines reading from a single channel.
*   **Fan-in**: Aggregating inputs from multiple goroutines into a single stream.

### 70. How do you implement a rate-limiter using channels?
*   **Code Example**:
    ```go
    // Limit to 5 requests per second
    limiter := time.Tick(200 * time.Millisecond)
    for req := range requests {
        <-limiter // Blocks until tick token arrives
        go process(req)
    }
    ```

---

## Section 6: Concurrency Primitives & Memory Model (71–80)

### 71. What is the Go memory model, and why is it important?
*   **Core Concept**: It defines the "happens-before" relationship. It guarantees that a read of a variable `v` in one goroutine detects a write to `v` in another goroutine only if a synchronization boundary (channels, mutexes, atomic operations) exists between them.

### 72. When should you use a `sync.Mutex` vs a channel?
*   **Guideline**:
    *   Use **Channels**: For orchestrating goroutines, passing ownership of data, and pipeline architectures ("Share memory by communicating").
    *   Use **Mutexes**: For protecting internal state, caches, and low-level shared variables ("Communicate by sharing memory").

### 73. What is the difference between `sync.Mutex` and `sync.RWMutex`?
*   *   `Mutex`: Exclusive lock. Only one goroutine can read or write.
    *   `RWMutex`: Multiple concurrent readers can hold the read lock (`RLock`), but only one writer can hold the write lock (`Lock`), blocking readers.

### 74. How does `sync.WaitGroup` coordinate goroutines?
*   **Internals**: A `WaitGroup` maintains a 64-bit counter containing the waiter count and task count. `Add()` increments the counter, `Done()` decrements it, and `Wait()` blocks until the counter drops to zero.

### 75. What is the purpose of `sync.Once`, and how does it work?
*   **Core Concept**: Ensures a function runs exactly once.
*   **Internals**: Uses an atomic check (`atomic.LoadUint32`) first. If not done, it locks a Mutex to perform double-checked locking, executing the function and marking the state as done.

### 76. What is `sync.Pool`, and how does it optimize memory?
*   **Core Concept**: A cache of temporary objects that can be reused individually to alleviate garbage collector pressure.
*   **Internals**: Objects in `sync.Pool` are automatically drained by the runtime GC when memory limits are reached. Useful for high-frequency buffers (e.g., `[]byte` pools).

### 77. How does `sync.Map` work?
*   **Core Concept**: A thread-safe map implementation optimized for two scenarios:
    1.  When keys are written once but read frequently (cache-like).
    2.  When multiple goroutines read, write, and overwrite keys for disjoint sets of keys.
*   **Internals**: Uses a read-only cache layer (`read`) that supports lock-free lookups and a dirty map (`dirty`) that requires lock overhead.

### 78. What are atomic operations in Go?
*   **Core Concept**: Operations that run at hardware instruction level (using CPU bus locking) without locks.
    ```go
    var counter int64
    atomic.AddInt64(&counter, 1)
    ```

### 79. What is the race detector (`-race`)?
*   **Core Concept**: Compile-time instrumentation tool.
*   **Internals**: Uses ThreadSanitizer to track memory access. If two goroutines access the same memory location concurrently and at least one is a write without synchronization, the race detector flags it.

### 80. What is a data race vs a race condition?
*   **Data Race**: Two threads accessing the same memory concurrently, at least one write, no synchronization.
*   **Race Condition**: Flaw in application logic where the program's correctness depends on the execution sequence or timing of concurrent threads.

---

## Section 7: Context & Error Handling (81–90)

### 81. What is the purpose of the `context` package?
*   **Core Concept**: Propagation of cancellation signals, deadlines, and request-scoped metadata down the call stack across API boundaries.

### 82. What is the difference between `context.Background()` and `context.TODO()`?
*   *   `Background()`: Returns a non-nil, empty Context. Use as top-level parent context.
    *   `TODO()`: Use when it's unclear which Context to use or when the context hasn't been implemented yet.

### 83. What are the pitfalls of using `context.WithValue`?
*   **Pitfalls**: Bypasses compile-time type safety. Key collision risk (fix by using custom unexported struct keys). Can be abused to pass optional arguments instead of explicit parameters.

### 84. How do you implement graceful shutdown in Go?
*   **Code Example**:
    ```go
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()
    
    // Wait for exit signal
    <-ctx.Done()
    
    // Attempt graceful cleanup with timeout
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    server.Shutdown(shutdownCtx)
    ```

### 85. Why does Go not have exceptions?
*   **Philosophy**: Exceptions obscure control flow and encourage skipping error management. Treating errors as values forces explicit consideration of failure cases, leading to more resilient services.

### 86. Explain error wrapping using `%w`.
*   **Core Concept**:
    *   `fmt.Errorf("error: %w", err)`: Wraps an error.
    *   `errors.Is(err, target)`: Traverses the error chain to match specific error values.
    *   `errors.As(err, &target)`: Traverses the error chain to cast to custom error types.

### 87. What are sentinel errors, and what are their drawbacks?
*   **Core Concept**: Predeclared error variables (e.g., `io.EOF`).
*   **Drawback**: Hard dependencies on package imports and inflexible (cannot contain dynamic diagnostic context).

### 88. When is it appropriate to use `panic` and `recover`?
*   **Rule**: Use `panic` only for unrecoverable errors (e.g., failed initialization, configuration mistakes). Use `recover` inside middleware to catch panics and prevent process exit.

### 89. How do you write custom error types?
*   **Core Concept**: Implement the `Error() string` method on your custom type.

### 90. What is the performance impact of creating errors in hot paths?
*   **Tip**: Creating errors with stack traces (e.g., using external libraries) inside loops is expensive. Return sentinel errors or simple string errors inside critical loops to avoid stack allocation overhead.

---

## Section 8: Compiler Internals, Memory Management & GC (91–100)

### 91. What is escape analysis?
*   **Core Concept**: Static compiler analysis that determines whether a variable can be allocated on the function's stack frame or if it must "escape" to the heap.
*   **Escape Conditions**:
    *   Returning a pointer to a local variable.
    *   Sending pointers to channels.
    *   Storing pointers inside slices or maps.
    *   Passing pointers to interface arguments (e.g., `fmt.Println`).

### 92. How does Go allocate memory?
*   **Internals**: Based on Thread-Caching Malloc (TCMalloc):
    *   **mcache**: Per-P thread cache (no locks). Allocates small objects.
    *   **mcentral**: Shared central list of span blocks categorized by size classes.
    *   **mheap**: The global heap. Manages system pages and requests from the OS.
    *   **Tiny Allocator**: Combines multiple micro-allocations (<16 bytes) into a single 16-byte block.

### 93. How does the Go garbage collector work?
*   **Algorithm**: **Concurrent, Tri-color Mark-and-Sweep**:
    *   **White**: Unvisited objects (candidates for collection).
    *   **Grey**: Visited objects whose children haven't been scanned.
    *   **Black**: Visited objects and all their children (alive, will not be GC'd).
*   **Write Barrier**: A compiler-generated check that ensures if a black object points to a white object, the white object turns grey, preserving correctness during concurrent execution.

### 94. What causes Stop-The-World (STW) pauses?
*   **STW Phases**: 
    1.  Sweep termination (transitioning to mark phase).
    2.  Mark termination (flushing remaining work, shutting down write barriers).
*   **Optimization**: Go's STW is optimized to finish in under 1 millisecond.

### 95. How does the garbage collector handle stack growth?
*   **Internals**: Go uses **contiguous stacks**. When a goroutine stack runs out of memory, Go allocates a new stack that is double the size, copies all frame contents over, updates all interior pointers, and releases the old stack.

### 96. What is `GOGC`?
*   **Core Concept**: Controls the target heap size ratio. Defaults to `100`. A setting of `100` means a GC cycle triggers when the heap size reaches 100% of the alive heap size at the end of the previous cycle.

### 97. What is `GOMEMLIMIT`?
*   **Core Concept**: Set a hard memory ceiling for the runtime. If the program approaches the limit, GC works aggressively to reclaim space, preventing OOM (Out of Memory) crash loops.

### 98. What is `pprof`?
*   *   **CPU Profiling**: Identifies hot functions consuming CPU cycles.
    *   **Heap Profiling**: Identifies memory allocations and leaks.
    *   **Goroutine Profiling**: Identifies blocked or leaked routines.

### 99. How do you write and analyze benchmarks in Go?
*   **Code Example**:
    ```go
    func BenchmarkCompute(b *testing.B) {
        for i := 0; i < b.N; i++ {
            Compute(10)
        }
    }
    ```
*   **Analysis Command**: `go test -bench=. -benchmem`

### 100. How do you detect and fix memory leaks?
*   **Step-by-Step**:
    1.  Inject `net/http/pprof` into the service.
    2.  Use `curl http://localhost:6060/debug/pprof/heap > heap1.pprof`.
    3.  Wait or load test the service, then capture a second heap profile: `heap2.pprof`.
    4.  Analyze the diff: `go tool pprof -diff_base heap1.pprof heap2.pprof`. Look for growing allocations that never drop.

---

## Section 9: 2026 Advanced Topics & Production Engineering (101–130)

### 101. What is the exact difference between a Goroutine, an OS Thread, and a Process?
*   **Process**: An independent execution environment with its own memory space (heap/stack). High overhead for context switching (involves OS kernel and CPU caches).
*   **OS Thread**: Exists within a process, sharing its memory. Managed by the OS scheduler. Context switching is faster than a process but still requires kernel traps and saving ~16-30 CPU registers.
*   **Goroutine**: Managed entirely by the Go runtime (user space), not the OS. Ultra-lightweight (starts at 2KB stack). Context switching takes ~10-20ns because it only saves 3 registers (PC, SP, DX).

### 102. Explain the Work Stealing mechanism in detail. How does it balance load?
*   **Core Concept**: A scheduling strategy to ensure no CPU core (Processor 'P') sits idle while others are overloaded.
*   **Mechanism**:
    1. A 'P' finishes all Goroutines (Gs) in its local queue.
    2. It checks the global run queue.
    3. It checks the network poller for ready Gs.
    4. If still empty, it randomly selects another 'P' and "steals" exactly half of its local run queue.
*   **Why it matters**: It minimizes lock contention (since local queues are lock-free for their owner) while maintaining global load balance across CPU cores.

### 103. How does Go handle blocking syscalls without starving the scheduler?
*   **Internals**: When a Goroutine makes a blocking system call (e.g., reading a file), the OS thread ('M') blocks.
*   **Scheduler Action**: The Go runtime detects this (via `sysmon`), detaches the Processor ('P') from the blocked 'M', and assigns the 'P' to a new or idle 'M'. The 'P' continues executing other Goroutines.
*   **Return**: When the syscall finishes, the original 'M' tries to acquire a 'P'. If none is available, the Goroutine is put in the global run queue, and the 'M' goes to sleep.

### 104. What are the specific phases of Go's Garbage Collector?
*   **Phase 1: Mark Setup (STW)**: Stop-the-world. Turns on write barriers, wakes up background mark workers.
*   **Phase 2: Concurrent Mark**: Scans stacks and heap concurrently with the application using the Tri-color algorithm. Follows pointers to mark alive objects.
*   **Phase 3: Mark Termination (STW)**: Stop-the-world. Finishes scanning, disables write barriers, computes GC stats.
*   **Phase 4: Concurrent Sweep**: Reclaims memory of unmarked (white) objects sequentially in the background when allocation is needed.

### 105. Explain the concept of Write Barriers in Go's concurrent GC.
*   **Core Concept**: A mechanism to prevent the GC from missing active objects during the *concurrent* mark phase while the application is mutating pointers.
*   **The Problem**: If the app moves a pointer to an unvisited (white) object into an already-visited (black) object, the GC might miss it, leading to premature deletion.
*   **The Fix**: The compiler inserts a "write barrier" on every pointer modification. If the write barrier is active (during GC), it forces the unvisited (white) object to be colored grey, ensuring the GC will scan it.

### 106. When should you manually tune GOGC and GOMEMLIMIT?
*   **GOGC**: Adjusts the trade-off between CPU and Memory. Lowering `< 100` makes GC run more often (saves memory, burns CPU). Raising `> 100` delays GC (uses more memory, saves CPU).
*   **GOMEMLIMIT (Go 1.19+)**: Sets a soft memory cap.
*   **When to use**: In containerized environments (Docker/K8s). Set `GOMEMLIMIT` to ~80-90% of the container's memory limit. The GC will respect this limit, aggressively collecting memory to prevent Linux OOM-killer from terminating your process, even if `GOGC` hasn't triggered yet.

### 107. How does the `slog` package differ from the standard `log` package?
*   **Core Concept**: `log/slog` (Go 1.21+) provides fast, structured logging natively.
*   **Difference**: Standard `log` outputs unstructured text. `slog` outputs key-value pairs (JSON or Logfmt), which is essential for observability tools (ELK, Datadog).
*   **Example**: `slog.Info("user logged in", slog.String("user_id", "123"))`.

### 108. What are the new generic `slices` and `maps` packages, and how do they improve code?
*   **Core Concept**: Introduced in Go 1.21, they provide type-safe utility functions that eliminate boilerplate `for` loops.
*   **slices**: `slices.Sort()`, `slices.Contains()`, `slices.Delete()`, `slices.Clone()`.
*   **maps**: `maps.Keys()`, `maps.Values()`, `maps.Clone()`.
*   **Improvement**: Previously, developers had to write custom functions using `interface{}`/reflection or write repetitive loops for every distinct slice/map type.

### 109. What is Profile-Guided Optimization (PGO) in Go 1.20+ and how does it work?
*   **Core Concept**: A compiler optimization technique.
*   **How it works**: You capture a CPU profile from your production service (`pprof`). You place this file (named `default.pgo`) in your main package directory. During the next build, the Go compiler analyzes the profile to understand which functions are called most frequently (hot paths).
*   **Result**: The compiler aggressively inlines hot functions and devirtualizes interface calls, yielding a 2-14% CPU performance boost for free.

### 110. How do you implement robust Service Health Checks (Liveness vs. Readiness)?
*   **Liveness Probe**: Determines if the application process is deadlocked or frozen. (Endpoint: `/healthz/live`). Should simply return 200 OK.
*   **Readiness Probe**: Determines if the app can accept traffic. (Endpoint: `/healthz/ready`). Should check external dependencies (DB connection `db.Ping()`, Redis connection). If it returns 503, K8s stops routing traffic to the pod, but doesn't restart it.

### 111. What is the standard way to implement Distributed Tracing in a Go microservice?
*   **Standard**: OpenTelemetry (OTel).
*   **Mechanism**: The service extracts a `Trace-ID` and `Span-ID` from incoming HTTP headers (e.g., `traceparent`). It stores the Span inside the Go `context.Context`.
*   **Propagation**: When making downstream HTTP requests or DB queries, the `context.Context` is passed along, and the OTel HTTP client/DB driver automatically injects the `Trace-ID` into outgoing requests/queries.

### 112. How do you manage configurations securely in a production Go application?
*   **Best Practice**: Avoid hardcoded secrets or arbitrary JSON files. Use environment variables (12-Factor App methodology).
*   **Tools**: Use libraries like `spf13/viper` or `kelseyhightower/envconfig` to bind environment variables strictly to strongly-typed Go structs.
*   **Security**: Never log the configuration struct directly if it contains passwords. Implement the `fmt.Stringer` interface to mask sensitive fields like `db_password=****`.

### 113. Explain the relationship between `go.mod` and `go.sum`. What does `go.sum` actually store?
*   **go.mod**: Declares the module's identity, Go version, and explicit dependencies with minimum required versions.
*   **go.sum**: An append-only file containing cryptographic hashes (SHA-256) of the module source code and its `go.mod` for every dependency.
*   **Purpose**: `go.sum` guarantees reproducible builds and protects against supply-chain attacks. If a package author secretly alters a released version, the hash won't match, and the `go build` command will fail securely.

### 114. When and why would you use a `vendor` directory in modern Go?
*   **Core Concept**: Running `go mod vendor` downloads all dependencies into a local `vendor/` folder.
*   **Why use it**: 
    1. **Air-gapped environments**: Building CI/CD pipelines in enterprise networks with no internet access.
    2. **Guaranteed Availability**: Protection against left-pad incidents (if a GitHub repo is deleted, your build won't break because you committed the vendor folder).
    3. **Consistent CI**: Bypasses the need to authenticate CI runners with private module proxies.

### 115. How do you handle private repositories and module fetching securely using `GOPRIVATE`?
*   **The Problem**: By default, `go get` routes through the public `proxy.golang.org` and verifies hashes against `sum.golang.org`. Sending private company code requests there is a data leak.
*   **The Fix**: Set the environment variable `GOPRIVATE=github.com/mycompany/*`. This instructs the Go toolchain to bypass the public proxy and checksum database for matching repositories, fetching them directly via Git (which will use your local SSH keys/tokens for auth).

### 116. What is Table-Driven Testing and why is it the Go standard?
*   **Core Concept**: Defining a slice of structs, where each struct represents a test case (inputs, expected outputs, and error states), and looping through them.
*   **Why**: It reduces boilerplate, ensures edge cases are exhaustively tested, and makes adding new test scenarios as simple as adding one line to a struct array.
*   **Execution**: Use `t.Run(tc.name, ...)` inside the loop to execute them as distinct sub-tests.

### 117. How do you implement Integration Testing using the Testcontainers pattern in Go?
*   **Core Concept**: Mocking a database (like SQLite instead of Postgres) hides SQL dialect bugs. The modern standard is using `testcontainers-go`.
*   **Mechanism**: Before tests run, Go code spins up a real Docker container (e.g., PostgreSQL). The tests run against the real DB, verifying complex queries, locking, and transactions. After tests complete, the container is destroyed.

### 118. What is native Fuzzing in Go (1.18+) and how do you use it?
*   **Core Concept**: Automated vulnerability discovery. Instead of hardcoding inputs (like in unit tests), the fuzzer throws randomly mutated data at your function to find panics or hangs.
*   **Implementation**: Create a function starting with `FuzzXxx(f *testing.F)`. Call `f.Add()` to provide seed corpus, then `f.Fuzz(func(t *testing.T, data string) { ... })`. Run with `go test -fuzz=Fuzz`.

### 119. What is the difference between `%w` and `%v` when wrapping errors?
*   **%v**: Formats the error as a string. The original error type and values are lost. It just concatenates the text.
*   **%w**: Introduced in Go 1.13. Wraps the error, preserving the original error instance inside a tree. This allows upper layers to "unwrap" the error and check its original type using `errors.Is` or `errors.As`.

### 120. How do `errors.Is` and `errors.As` work internally?
*   **errors.Is(err, target)**: Recursively calls `Unwrap()` on `err`. At each layer, it compares the current error to the `target` using the `==` operator (or by calling the error's custom `Is()` method).
*   **errors.As(err, &target)**: Recursively unwraps `err`. At each layer, it uses reflection (or type assertion) to see if the current error can be assigned to the memory address of `target`. If yes, it populates `target` and returns true.

### 121. What is a Sentinel Error, and how should it be defined in Go 1.20+?
*   **Core Concept**: A package-level exported error variable used to signify a specific state.
*   **Definition**: `var ErrNotFound = errors.New("record not found")`.
*   **Usage**: Callers use `errors.Is(err, pkg.ErrNotFound)` to handle flow control. It is preferred over returning hardcoded error strings, which are brittle and break upon refactoring.

### 122. How do you implement the Pipeline Pattern for data processing?
*   **Core Concept**: A series of stages connected by channels. Each stage is a group of goroutines executing a specific step.
*   **Flow**: Stage 1 generates data and writes to `chan A`. Stage 2 reads from `chan A`, transforms data, and writes to `chan B`. Stage 3 reads from `chan B` and saves to DB.
*   **Advantage**: Isolates state, naturally buffers execution spikes, and allows scaling individual stages (e.g., running 5 goroutines for Stage 2 if it's CPU intensive).

### 123. What is the Singleflight pattern and what problem does it solve?
*   **Problem**: Cache Stampede. If a cache expires and 10,000 requests suddenly hit a service for the same key, they will all bypass the cache and hammer the database simultaneously, crashing it.
*   **Solution**: `golang.org/x/sync/singleflight`. It ensures that if multiple requests for the same key arrive concurrently, the function (e.g., DB query) is executed only *once*. All 10,000 callers wait for the single DB query to finish, and all receive the identical result.

### 124. How do you implement the Circuit Breaker pattern to protect external services?
*   **Problem**: If an external API (e.g., Stripe) goes down, waiting for HTTP timeouts will exhaust your goroutines and crash your own service.
*   **Implementation**: Use a library like `sony/gobreaker`. If an API fails a consecutive number of times (e.g., 5 errors in 10s), the breaker "opens". Subsequent calls instantly return an error without making the network request. It periodically transitions to "half-open" to test if the API has recovered.

### 125. Why is `sqlc` becoming the industry standard over traditional ORMs in Go?
*   **Problem with ORMs**: Reflection-based ORMs (like GORM) are slow, bypass standard SQL features, and often generate poorly optimized queries under the hood.
*   **The sqlc Advantage**: You write pure, raw SQL queries. The `sqlc` CLI compiles your SQL at build-time and generates strongly-typed, reflection-free Go structs and methods. It guarantees type safety, maximum performance, and forces engineers to understand their database schema.

### 126. What is the N+1 Query Problem, and how do you detect and fix it in Go?
*   **Problem**: Fetching 100 Users (1 query), then looping through them and fetching the Address for each user individually (100 queries). Total queries = 101.
*   **Detection**: Use OpenTelemetry DB traces or Postgres statement logging to spot rapid, repetitive, identical queries.
*   **Fix**: Use `JOIN FETCH` (if using an ORM) or write raw SQL with an `IN` clause: `SELECT * FROM addresses WHERE user_id IN (?, ?, ?)`.

### 127. How should you configure a `pgxpool` for high-performance PostgreSQL connections?
*   **Core Concept**: Do not use the standard `database/sql` for Postgres if performance matters; use `jackc/pgx/v5/pgxpool`.
*   **Configuration**:
    *   `MaxConns`: Set based on DB capacity (e.g., 20-50). Too high causes DB thrashing.
    *   `MinConns`: Keeps connections warm to prevent connection handshake latency on new requests.
    *   `MaxConnLifetime`: Prevent stale connections by forcing rotation (e.g., 1 hour).
    *   `MaxConnIdleTime`: Drop unused connections to free up DB memory.

### 128. How do you manage Request Contexts for cancellation and timeouts in HTTP services?
*   **Mechanism**: The `net/http` server automatically attaches a `context.Context` to every incoming `*http.Request`.
*   **Usage**: Pass `r.Context()` to all downstream services (DBs, Redis, external HTTP clients).
*   **Cancellation**: If the client closes the browser or drops the connection early, the HTTP server cancels the context. The downstream DB query will immediately abort, saving CPU and DB resources.

### 129. What are the best practices for handling JSON in Go HTTP responses and requests?
*   **Performance**: The standard `encoding/json` relies heavily on reflection. For ultra-high throughput, use code-generation libraries like `easyjson` or drop-in replacements like `goccy/go-json`.
*   **Decoding**: Use `json.NewDecoder(r.Body).Decode(&obj)` instead of `json.Unmarshal`. It streams directly from the network buffer, saving memory allocations.
*   **Tags**: Use `` `json:"name,omitempty"` `` to avoid sending null/zero values, minimizing payload size.

### 130. When should you choose gRPC over REST, and how does Go support Protocol Buffers?
*   **When to use gRPC**: For internal microservice-to-microservice communication. It uses HTTP/2 multiplexing, binary serialization (Protobufs), and supports bi-directional streaming.
*   **Go Support**: Go has first-class support via the `protoc-gen-go` compiler plugin. You define services in a `.proto` file, and Go generates the strictly-typed client stubs, server interfaces, and extremely fast serialization code that bypasses reflection entirely.

---

## Section 10: System Design & Latest Go Capabilities (131–157)

### 131. How would you design a high-throughput webhook dispatcher in Go?
*   **Architecture**: Accept HTTP request → Write to Kafka/Redis Queue (fast acknowledge 200 OK) → Worker pool consumes queue.
*   **Go Implementation**: Use a bounded channel of buffered jobs. Spawn a fixed pool of goroutines (`sync.WaitGroup`) to process them. Use `context.WithTimeout` for HTTP POSTs to external endpoints. Implement retries with exponential backoff using `time.After`.

### 132. How do you implement graceful degradation in a Go microservice?
*   **Core Concept**: When dependencies fail, provide limited functionality instead of crashing.
*   **Implementation**: Use Circuit Breakers (`sony/gobreaker`) to wrap DB/API calls. If the breaker is open, fall back to a stale Redis cache or return default/static data. In the HTTP handler, gracefully degrade the JSON response and return a 200/206 Partial Content instead of a 500 error.

### 133. Design an in-memory LRU cache in Go. What concurrency primitives would you use?
*   **Data Structures**: A `map[string]*list.Element` (for O(1) lookups) and a `container/list` doubly-linked list (for O(1) evictions).
*   **Concurrency**: Wrap both structures inside a struct protected by a `sync.Mutex`. (A `sync.RWMutex` won't help much because reading an LRU cache updates the "recently used" linked list, which is a write operation).

### 134. How would you design a background job worker system using Go and Redis?
*   **Tooling**: Use standard libraries like `hibiken/asynq` or `gocraft/work`.
*   **Mechanism**: The web server enqueues JSON jobs into a Redis List or Sorted Set (for delayed jobs). The Go worker process uses `BLPOP` to block until a job is ready, executes it, and moves it to a "completed" or "failed" queue.

### 135. What is the standard way to handle large file uploads/downloads in Go without OOM crashes?
*   **Core Concept**: Never load the entire file into memory (`[]byte`). Always use `io.Reader` and `io.Writer`.
*   **Implementation**: Use `io.Copy(dst, src)` to stream data in small 32KB chunks. For HTTP uploads, stream from `r.Body` directly to a local file `os.File` or AWS S3 (`s3manager.Uploader`) without buffering.

### 136. How do you implement Idempotency Keys in a Go payment service?
*   **Mechanism**: The client sends a UUID header `X-Idempotency-Key`. 
*   **Go Logic**: The HTTP handler checks Redis `SETNX {key} "processing"`. If it fails (key exists), return 409 Conflict. Once payment succeeds, update Redis `SET {key} "success"`. If the client retries, intercept the key, see "success", and return 200 OK immediately without charging the card again.

### 137. How would you design a distributed lock mechanism in Go using Redis?
*   **Core Concept**: Ensure only one instance of a microservice runs a specific task (e.g., cron job).
*   **Implementation**: Use the Redlock algorithm (or `go-redis/redislock`). The Go service sends `SET my_lock my_uuid NX PX 30000`. If successful, it owns the lock. To release, it uses a Lua script to ensure it only deletes the lock if the value matches `my_uuid`.

### 138. What is the `go.work` (Workspace) feature, and when should you use it?
*   **Core Concept**: Introduced in Go 1.18, `go.work` allows you to work with multiple Go modules locally simultaneously without editing `go.mod` `replace` directives.
*   **Usage**: Useful in monorepos or when developing a library and a microservice side-by-side. The Go toolchain uses `go.work` to resolve imports from the local file system.

### 139. How do you securely handle major version updates (e.g., v1 to v2) in a Go module?
*   **Semantic Import Versioning**: You must update the module path in `go.mod` to include `/v2` (e.g., `module github.com/user/pkg/v2`).
*   **Code Updates**: All internal imports within the package must also be updated to append `/v2`. This allows consumers to import both `v1` and `v2` of your library concurrently during migration.

### 140. How do you mock an external HTTP API dependency effectively in Go tests?
*   **Standard**: Do not use massive interface mocks for external APIs. Use `net/http/httptest.NewServer`.
*   **Implementation**: Spin up an `httptest.Server` that returns hardcoded JSON responses. Point your Go HTTP client to the `httptest.Server.URL` instead of the production API. This tests the actual network stack, serialization, and timeouts.

### 141. What are Go build tags (`//go:build`) and how do you use them for testing?
*   **Core Concept**: Compiler directives that include or exclude files from the build process.
*   **Usage**: Put `//go:build integration` at the top of integration test files. Run unit tests with `go test ./...` (fast). Run integration tests via CI using `go test -tags=integration ./...` (slower, hits DBs).

### 142. Explain how to detect and fix race conditions in tests.
*   **Detection**: Always run tests in CI with the race detector flag: `go test -race ./...`.
*   **Fixing**: The race detector logs the exact file/line where concurrent reads/writes occurred. Fix by synchronizing memory access using `sync.Mutex`, `sync.RWMutex`, or passing data via channels instead of sharing pointers.

### 143. How do you implement secure, signed JWT tokens for API authentication in Go?
*   **Standard**: Use `golang-jwt/jwt/v5`.
*   **Process**: Create a struct embedding `jwt.RegisteredClaims`. Sign the token using `jwt.NewWithClaims(jwt.SigningMethodHS256, claims)` and your secret key. In middleware, parse and validate the signature and the `exp` (expiration) timestamp before setting the user ID in the request context.

### 144. What are the best practices for structuring API routing (net/http 1.22 enhancements)?
*   **Enhancements**: Go 1.22 upgraded the standard `*http.ServeMux` to support HTTP methods and path wildcards.
*   **Usage**: You no longer need heavy routers like Gorilla Mux. You can write: `mux.HandleFunc("GET /users/{id}", handleUser)`. Use `r.PathValue("id")` inside the handler to extract the wildcard.

### 145. How do you securely handle CORS (Cross-Origin Resource Sharing) in Go APIs?
*   **Concept**: Browsers send a preflight `OPTIONS` request before making cross-domain API calls.
*   **Implementation**: Use a middleware like `rs/cors`. Explicitly allow specific origins (`AllowedOrigins: []string{"https://myapp.com"}`), specific headers (Authorization, Content-Type), and specific methods (GET, POST). Never use `AllowAll` in production.

### 146. Explain pagination strategies (Cursor vs. Offset) and how to implement them in a Go REST API.
*   **Offset Pagination**: `LIMIT 10 OFFSET 20`. Easy, but gets extremely slow on large tables (DB must scan all skipped rows). Fails if data is inserted/deleted between page clicks.
*   **Cursor Pagination (Seek Method)**: Use a unique, sequential column (e.g., ID or Timestamp). `WHERE id > {last_seen_id} LIMIT 10`. O(1) index lookup. Return `next_cursor` in the JSON response. Always prefer this for infinite scrolling.

### 147. How does Go 1.22 fix the `for` loop variable scoping gotcha?
*   **The Old Problem (<1.22)**: Loop variables (`for _, v := range items`) shared the same memory address across iterations. Spawning a goroutine or taking a pointer of `v` inside the loop resulted in all operations referencing the *last* element.
*   **The Fix**: In Go 1.22+, loop variables are explicitly re-instantiated on every iteration. You no longer need to write `v := v` inside the loop before spawning a goroutine.

### 148. What are standard iterators (the `iter` package) introduced in Go 1.23?
*   **Core Concept**: A standard way to loop over custom data structures using the native `for range` loop.
*   **Implementation**: Go 1.23 standardizes `iter.Seq` (a function type that yields values). If a custom Tree struct implements `func (t *Tree) InOrder() iter.Seq[int]`, you can natively loop over it: `for val := range tree.InOrder() { ... }`.

### 149. How do you implement database connection retry mechanisms with exponential backoff?
*   **Tooling**: Use `cenkalti/backoff/v4`.
*   **Implementation**: Wrap the `db.Ping()` or `pgxpool.New()` initialization call inside a backoff retry loop. If it fails (e.g., DB container is still booting), wait 1s, then 2s, then 4s, up to a max timeout, before fatally crashing the service.

### 150. What is the difference between Optimistic and Pessimistic Locking in Go/SQL?
*   **Pessimistic**: Lock the row so nobody else can read/write it. `SELECT * FROM accounts WHERE id=1 FOR UPDATE`. Use inside a DB transaction.
*   **Optimistic**: Don't lock. Add a `version` column. `UPDATE accounts SET balance=50, version=2 WHERE id=1 AND version=1`. If `RowsAffected == 0`, another request updated it first. Retry the logic in Go.

### 151. How do you handle database schema migrations gracefully in Go?
*   **Standard**: Use `golang-migrate/migrate`.
*   **Execution**: Store raw SQL files (e.g., `001_init.up.sql`, `001_init.down.sql`) in your repo. Embed them into the Go binary using the `//go:embed` directive. On server boot (before starting the HTTP listener), run `migrate.Up()`.

### 152. How do you export custom Prometheus metrics in a Go application?
*   **Implementation**: Import `github.com/prometheus/client_golang/prometheus`.
*   **Usage**: Create a `prometheus.NewCounter` (for total requests) or `prometheus.NewHistogram` (for API latencies). Register them with `prometheus.MustRegister()`. Expose an HTTP endpoint `/metrics` using `promhttp.Handler()` for the Prometheus server to scrape.

### 153. What is the standard way to correlate logs with traces across multiple microservices?
*   **Core Concept**: Combining `slog` with OpenTelemetry.
*   **Mechanism**: The incoming request provides a Trace ID. Store it in the `context.Context`. Write a custom `slog.Handler` (or use a library) that intercepts all log calls, extracts the Trace ID from the passed context, and automatically appends `"trace_id": "xyz"` to the JSON log output.

### 154. How do you profile a Go service running in a locked-down production environment?
*   **Standard Practice**: Start the `net/http/pprof` handler on an internal administrative port (e.g., `8081`), not the public port (`8080`).
*   **Access**: Use Kubernetes port-forwarding (`kubectl port-forward svc/my-service 8081:8081`) to securely access the endpoints from your local machine, then run `go tool pprof http://localhost:8081/debug/pprof/profile` to collect 30 seconds of CPU samples.

### 155. Why is graceful shutdown critical for zero-downtime Kubernetes deployments?
*   **Problem**: When K8s scales down a pod, it sends a `SIGTERM` and immediately stops routing new traffic to it. If the Go process instantly exits, in-flight HTTP requests or database writes are abruptly killed.
*   **Solution**: Intercept `SIGTERM`. Call `http.Server.Shutdown(ctx)`, which stops accepting *new* connections but waits for existing connections to finish. Only exit the main function after `Shutdown()` returns or the timeout expires.

### 156. How do you design an API to prevent brute force attacks on the login endpoint?
*   **Implementation**: Use a Redis-backed rate limiter on the `/login` route. Implement a Token Bucket algorithm that allows 5 attempts per minute per IP or User ID. Return `429 Too Many Requests` when exceeded. Also, ensure password hashing uses adaptive algorithms like `bcrypt` or `argon2id` to make guessing computationally expensive.

### 157. What is the Outbox Pattern and how do you implement it in Go?
*   **Problem**: You need to save a User to Postgres and publish an event to Kafka. Doing both sequentially can fail halfway, causing data inconsistency.
*   **Solution**: Open a Postgres transaction. Insert the User into the `users` table. Insert the event payload into an `outbox` table. Commit the transaction (atomic). A separate background Go goroutine polls the `outbox` table, publishes to Kafka, and deletes the row.
