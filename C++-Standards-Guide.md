# C++ Standards Guide: C++11, C++14, C++17, C++20

A comprehensive reference for modern C++ language features with examples, use cases, and best practices.

## Table of Contents

- [C++11 Features](#c11-features)
- [C++14 Features](#c14-features)
- [C++17 Features](#c17-features)
- [C++20 Features](#c20-features)
- [Learning Resources](#learning-resources)
- [Best Practices](#best-practices)

---

## C++11 Features

### 1. Auto Keyword
**Description**: Automatic type deduction

```cpp
// Before C++11
std::vector<int>::iterator it = vec.begin();

// C++11
auto it = vec.begin(); // Type deduced automatically
auto x = 42;           // x is int
auto d = 3.14;         // d is double
```

**Use Cases**:
- Iterator declarations
- Complex template types
- Lambda expressions
- Range-based loops

**Notes**:
- Use `const auto&` for read-only access to avoid copies
- Be careful with proxy objects (like `std::vector<bool>`)

### 2. Range-based For Loops
**Description**: Simplified iteration over containers

```cpp
std::vector<int> numbers = {1, 2, 3, 4, 5};

// C++11 range-based for loop
for (const auto& num : numbers) {
    std::cout << num << " ";
}

// Modify elements
for (auto& num : numbers) {
    num *= 2;
}
```

**Use Cases**:
- Iterating over STL containers
- Simple array traversal
- When index is not needed

**Notes**:
- Use `const auto&` to avoid unnecessary copies
- Use `auto&` when modifying elements
- Use `auto` for primitive types

### 3. Lambda Expressions
**Description**: Anonymous function objects

```cpp
// Basic lambda
auto add = [](int a, int b) { return a + b; };
std::cout << add(3, 4); // Output: 7

// Capture variables
int multiplier = 5;
auto multiply = [multiplier](int x) { return x * multiplier; };

// Capture by reference
auto counter = 0;
auto increment = [&counter]() { ++counter; };

// STL algorithms
std::vector<int> nums = {1, 2, 3, 4, 5};
std::sort(nums.begin(), nums.end(), [](int a, int b) {
    return a > b; // Sort in descending order
});
```

**Use Cases**:
- STL algorithms (sort, find_if, for_each)
- Callback functions
- Event handlers
- Short, localized functions

**Notes**:
- Capture only what you need
- Be careful with dangling references
- Use `[=]` and `[&]` sparingly (explicit is better)

### 4. Smart Pointers
**Description**: Automatic memory management

```cpp
#include <memory>

// std::unique_ptr - exclusive ownership
std::unique_ptr<int> ptr1 = std::make_unique<int>(42);
auto ptr2 = std::move(ptr1); // Transfer ownership

// std::shared_ptr - shared ownership
std::shared_ptr<int> shared1 = std::make_shared<int>(100);
auto shared2 = shared1; // Both point to same object

// std::weak_ptr - non-owning observer
std::weak_ptr<int> weak = shared1;
if (auto locked = weak.lock()) {
    // Use locked pointer
}
```

**Use Cases**:
- `unique_ptr`: Exclusive ownership, RAII
- `shared_ptr`: Shared ownership scenarios
- `weak_ptr`: Breaking circular references

**Notes**:
- Prefer `make_unique` and `make_shared` over `new`
- Avoid raw pointers when possible
- `weak_ptr` prevents memory leaks from circular references

### 5. Move Semantics
**Description**: Efficient resource transfer

```cpp
class MyString {
    char* data;
    size_t length;

public:
    // Move constructor
    MyString(MyString&& other) noexcept
        : data(other.data), length(other.length) {
        other.data = nullptr;
        other.length = 0;
    }

    // Move assignment
    MyString& operator=(MyString&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            length = other.length;
            other.data = nullptr;
            other.length = 0;
        }
        return *this;
    }
};

// Usage
MyString str1("Hello");
MyString str2 = std::move(str1); // Move, not copy
```

**Use Cases**:
- Returning large objects from functions
- STL container operations
- Resource management classes

**Notes**:
- Mark move operations as `noexcept`
- Implement both move constructor and move assignment
- Use `std::move()` to explicitly move

### 6. nullptr
**Description**: Type-safe null pointer constant

```cpp
// Before C++11
int* ptr = NULL;  // NULL is typically 0

// C++11
int* ptr = nullptr; // Type-safe null pointer

// Function overloading example
void func(int);
void func(int*);

func(NULL);      // Calls func(int) - ambiguous!
func(nullptr);   // Calls func(int*) - clear
```

**Use Cases**:
- Pointer initialization
- Function overloading with pointers
- Template metaprogramming

**Notes**:
- Always use `nullptr` instead of `NULL` or `0`
- More type-safe and explicit

### 7. constexpr
**Description**: Compile-time evaluation

```cpp
constexpr int factorial(int n) {
    return (n <= 1) ? 1 : (n * factorial(n - 1));
}

constexpr int fact_5 = factorial(5); // Computed at compile time

// Compile-time string length
constexpr size_t strlen_constexpr(const char* s) {
    return (*s == '\0') ? 0 : (1 + strlen_constexpr(s + 1));
}

constexpr size_t len = strlen_constexpr("Hello"); // 5 at compile time
```

**Use Cases**:
- Compile-time calculations
- Array sizes
- Template parameters
- Performance-critical code

**Notes**:
- Functions must be evaluable at compile time
- Limited to simple operations in C++11
- More capabilities in later standards

### 8. Initializer Lists
**Description**: Uniform initialization syntax

```cpp
// Uniform initialization with braces
std::vector<int> vec = {1, 2, 3, 4, 5};
std::map<std::string, int> map = {{"apple", 1}, {"banana", 2}};

// Class member initialization
struct Point {
    int x = 0;        // Default member initializer
    int y = 0;
};

Point p1;           // x=0, y=0
Point p2{10, 20};   // x=10, y=20

// Prevent narrowing conversions
double d = 3.14;
// int i{d};        // Error: narrowing conversion
int i(d);           // OK: traditional syntax
```

**Use Cases**:
- Container initialization
- Class member initialization
- Function parameters
- Return values

**Notes**:
- Prevents narrowing conversions
- More consistent syntax
- Can be ambiguous with constructors

---

## C++14 Features

### 1. Generic Lambdas
**Description**: Lambdas with auto parameters

```cpp
// C++14 generic lambda
auto add = [](auto a, auto b) { return a + b; };

int result1 = add(3, 4);        // int + int
double result2 = add(3.5, 2.7); // double + double
std::string result3 = add(std::string("Hello"), " World"); // string + string

// Multiple auto parameters with same type
auto multiply = [](auto x, auto y) { return x * y; };
```

**Use Cases**:
- Template-like behavior without templates
- Generic algorithms
- Function objects for STL

**Notes**:
- Each `auto` parameter can have different types
- More flexible than template functions

### 2. Return Type Deduction
**Description**: Functions can deduce return type

```cpp
template<typename T, typename U>
auto add(T t, U u) {
    return t + u; // Return type deduced
}

// Trailing return type still available
auto multiply(int a, int b) -> decltype(a * b) {
    return a * b;
}

// With decltype(auto) for perfect forwarding
template<typename Container>
decltype(auto) get_first(Container&& c) {
    return std::forward<Container>(c)[0];
}
```

**Use Cases**:
- Template functions
- Complex return types
- Perfect forwarding

**Notes**:
- Use `decltype(auto)` for perfect forwarding
- Multiple return statements must have compatible types

### 3. Variable Templates
**Description**: Templates for variables

```cpp
template<typename T>
constexpr T pi = T(3.1415926535897932385);

template<typename T>
constexpr T e = T(2.7182818284590452353);

double circumference = 2 * pi<double> * radius;
float area = pi<float> * radius * radius;

// Type traits as variables
template<typename T>
constexpr bool is_pointer_v = std::is_pointer<T>::value;

static_assert(is_pointer_v<int*> == true);
static_assert(is_pointer_v<int> == false);
```

**Use Cases**:
- Mathematical constants
- Type traits
- Configuration values

**Notes**:
- Simplifies template metaprogramming
- More readable than type traits

### 4. Binary Literals
**Description**: Direct binary number representation

```cpp
int binary1 = 0b1010;     // 10 in decimal
int binary2 = 0b1111'0000; // 240 in decimal (with digit separator)

// Useful for bit flags
const int READ_PERMISSION = 0b001;
const int WRITE_PERMISSION = 0b010;
const int EXECUTE_PERMISSION = 0b100;

int user_permissions = READ_PERMISSION | WRITE_PERMISSION;
```

**Use Cases**:
- Bit manipulation
- Flag definitions
- Hardware programming

**Notes**:
- More readable than hex for bit patterns
- Use digit separators for readability

### 5. Digit Separators
**Description**: Improve readability of large numbers

```cpp
long long big_number = 1'000'000'000LL;
double pi = 3.141'592'653'589;
int binary = 0b1010'1010'1010'1010;

// In strings (C++14)
std::string long_string = "Hello" " " "World"; // Adjacent string literals
```

**Use Cases**:
- Large numeric constants
- Financial calculations
- Binary/hex representations

**Notes**:
- Single quote (`'`) as separator
- Can be placed anywhere between digits

---

## C++17 Features

### 1. Structured Bindings
**Description**: Unpack tuples and structs

```cpp
// With std::pair/std::tuple
std::map<std::string, int> ages = {{"Alice", 30}, {"Bob", 25}};
for (const auto& [name, age] : ages) {
    std::cout << name << " is " << age << " years old\n";
}

// With struct
struct Point { int x, y; };
Point p = {10, 20};
auto [x, y] = p; // x = 10, y = 20

// With arrays
int arr[3] = {1, 2, 3};
auto [a, b, c] = arr; // Copy elements
auto& [ref_a, ref_b, ref_c] = arr; // Reference to elements
```

**Use Cases**:
- Map iteration
- Multiple return values
- Struct member access

**Notes**:
- Number of variables must match the structure
- Can use `const`, `&`, `auto` as needed

### 2. std::optional
**Description**: Represent optional values

```cpp
#include <optional>
#include <string>

std::optional<std::string> find_user(int id) {
    if (id > 0 && id <= 100) {
        return "User" + std::to_string(id);
    }
    return std::nullopt; // No value
}

// Usage
auto user = find_user(42);
if (user) {
    std::cout << "Found: " << *user << std::endl;
}

// Or with value_or
std::cout << "User: " << user.value_or("Unknown") << std::endl;

// Check before accessing
if (user.has_value()) {
    std::cout << user.value() << std::endl;
}
```

**Use Cases**:
- Functions that might not return a value
- Configuration options
- Error handling without exceptions

**Notes**:
- Safer than using sentinel values
- More explicit than pointers for optional values

### 3. std::variant
**Description**: Type-safe union

```cpp
#include <variant>
#include <string>

std::variant<int, double, std::string> value;

value = 42;           // holds int
value = 3.14;         // holds double
value = "Hello";     // holds string

// Check type
if (std::holds_alternative<int>(value)) {
    std::cout << "It's an int: " << std::get<int>(value) << std::endl;
}

// Visit pattern
std::visit([](auto&& arg) {
    using T = std::decay_t<decltype(arg)>;
    if constexpr (std::is_same_v<T, int>) {
        std::cout << "Integer: " << arg << std::endl;
    } else if constexpr (std::is_same_v<T, double>) {
        std::cout << "Double: " << arg << std::endl;
    } else if constexpr (std::is_same_v<T, std::string>) {
        std::cout << "String: " << arg << std::endl;
    }
}, value);
```

**Use Cases**:
- Parsing different data types
- Message handling
- Configuration values

**Notes**:
- Type-safe alternative to unions
- No undefined behavior
- Can use `std::visit` for pattern matching

### 4. std::any
**Description**: Hold any type

```cpp
#include <any>
#include <vector>

std::vector<std::any> mixed_data;
mixed_data.push_back(42);
mixed_data.push_back(3.14);
mixed_data.push_back(std::string("Hello"));
mixed_data.push_back(std::vector<int>{1, 2, 3});

// Extract values
try {
    int i = std::any_cast<int>(mixed_data[0]);
    double d = std::any_cast<double>(mixed_data[1]);
    std::string s = std::any_cast<std::string>(mixed_data[2]);
} catch (const std::bad_any_cast& e) {
    std::cout << "Wrong type! " << e.what() << std::endl;
}

// Check type before casting
if (mixed_data[0].type() == typeid(int)) {
    std::cout << "It's an int!" << std::endl;
}
```

**Use Cases**:
- Heterogeneous containers
- Dynamic typing
- Plugin systems

**Notes**:
- Expensive type checking
- Use sparingly - prefer static typing
- Exception on wrong type cast

### 5. if constexpr
**Description**: Compile-time if statements

```cpp
template<typename T>
auto process(T value) {
    if constexpr (std::is_integral_v<T>) {
        return value * 2; // Only compiled for integral types
    } else if constexpr (std::is_floating_point_v<T>) {
        return value * 1.5; // Only compiled for floating point
    } else if constexpr (std::is_same_v<T, std::string>) {
        return value + " processed"; // Only compiled for string
    } else {
        static_assert(false, "Unsupported type");
    }
}

// Usage
auto result1 = process(42);        // int version
auto result2 = process(3.14);      // double version
auto result3 = process("Hello");  // string version
```

**Use Cases**:
- Template specialization
- Type-dependent code
- SFINAE replacement

**Notes**:
- Conditions evaluated at compile time
- Unused branches not instantiated
- Much cleaner than SFINAE

### 6. Filesystem Library
**Description**: File and directory operations

```cpp
#include <filesystem>
namespace fs = std::filesystem;

// Create directory
fs::create_directory("my_folder");

// Iterate over directory
for (const auto& entry : fs::directory_iterator("my_folder")) {
    std::cout << entry.path() << std::endl;
}

// File operations
fs::copy("source.txt", "destination.txt");
fs::remove("temp.txt");

// Check file properties
if (fs::exists("file.txt")) {
    auto size = fs::file_size("file.txt");
    auto time = fs::last_write_time("file.txt");
}

// Path manipulation
fs::path p = "/home/user/documents/file.txt";
std::cout << "Filename: " << p.filename() << std::endl;
std::cout << "Extension: " << p.extension() << std::endl;
std::cout << "Parent: " << p.parent_path() << std::endl;
```

**Use Cases**:
- File management
- Configuration file handling
- Build systems
- Cross-platform file operations

**Notes**:
- Cross-platform (Windows/Unix)
- Exception-safe
- Rich path manipulation

---

## C++20 Features

### 1. Concepts
**Description**: Constraints on template parameters

```cpp
template<typename T>
concept Addable = requires(T a, T b) {
    a + b; // Must support addition
};

template<Addable T>
T add(T a, T b) {
    return a + b;
}

// Or using standard concepts
#include <concepts>

template<std::integral T>
T factorial(T n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

// Multiple constraints
template<typename T>
requires std::integral<T> || std::floating_point<T>
T square(T x) {
    return x * x;
}

// Usage
auto result = add(5, 3);     // OK: int satisfies Addable
// auto bad = add("hello", "world"); // Error: const char* doesn't satisfy Addable
```

**Use Cases**:
- Template constraints
- Better error messages
- Interface documentation

**Notes**:
- Much clearer than SFINAE
- Better compiler error messages
- Can compose complex constraints

### 2. Ranges Library
**Description**: Functional-style sequence operations

```cpp
#include <ranges>
#include <vector>
#include <algorithm>

std::vector<int> numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// Traditional approach
std::vector<int> result;
std::copy_if(numbers.begin(), numbers.end(), std::back_inserter(result),
             [](int n) { return n % 2 == 0; });
std::transform(result.begin(), result.end(), result.begin(),
               [](int n) { return n * n; });

// C++20 ranges - lazy evaluation
auto even_squares = numbers
    | std::views::filter([](int n) { return n % 2 == 0; })
    | std::views::transform([](int n) { return n * n; });

// Use the range
for (int value : even_squares) {
    std::cout << value << " "; // Output: 4 16 36 64 100
}

// More complex example
auto result2 = numbers
    | std::views::filter([](int n) { return n > 5; })
    | std::views::transform([](int n) { return n * 2; })
    | std::views::take(3);
```

**Use Cases**:
- Data processing pipelines
- Functional programming style
- Lazy evaluation
- Algorithm composition

**Notes**:
- Lazy evaluation (computed on demand)
- More readable than traditional algorithms
- Can chain operations

### 3. Coroutines
**Description**: Stackless coroutines for async programming

```cpp
#include <coroutine>
#include <iostream>

// Generator coroutine
template<typename T>
struct Generator {
    struct promise_type;
    using handle_type = std::coroutine_handle<promise_type>;

    struct promise_type {
        T value_;
        bool done_ = false;

        Generator get_return_object() {
            return Generator(handle_type::from_promise(*this));
        }

        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}

        std::suspend_always yield_value(T value) {
            value_ = value;
            return {};
        }

        void unhandled_exception() {}
    };

    handle_type coro_;

    explicit Generator(handle_type h) : coro_(h) {}
    Generator(const Generator&) = delete;
    Generator& operator=(const Generator&) = delete;
    Generator(Generator&& other) noexcept : coro_(other.coro_) {
        other.coro_ = nullptr;
    }

    ~Generator() {
        if (coro_) coro_.destroy();
    }

    bool next() {
        if (!coro_ || coro_.done()) return false;
        coro_.resume();
        return !coro_.done();
    }

    T value() const { return coro_.promise().value_; }
};

// Usage
Generator<int> range(int start, int end) {
    for (int i = start; i < end; ++i) {
        co_yield i;
    }
}

// Use the generator
auto gen = range(1, 5);
while (gen.next()) {
    std::cout << gen.value() << " "; // Output: 1 2 3 4
}
```

**Use Cases**:
- Asynchronous programming
- Generators and iterators
- Stream processing
- Game programming (frames)

**Notes**:
- Complex to implement from scratch
- Use libraries like cppcoro for production
- Powerful but requires understanding

### 4. Modules
**Description**: Alternative to header files

```cpp
// math.ixx - Module interface
export module math;

export namespace math {
    int add(int a, int b) {
        return a + b;
    }

    int multiply(int a, int b) {
        return a * b;
    }
}

// main.cpp - Using the module
import math;

int main() {
    std::cout << math::add(3, 4) << std::endl;
    return 0;
}

// Module partitions
export module math:advanced;

export namespace math {
    double power(double base, int exp) {
        // Implementation
        return 1.0;
    }
}

// In math.ixx
export import :advanced;
```

**Use Cases**:
- Large codebases
- Reducing compile times
- Better encapsulation
- Library distribution

**Notes**:
- Compiler support still evolving
- Can significantly reduce compile times
- Better than precompiled headers

### 5. Three-way Comparison (Spaceship Operator)
**Description**: Unified comparison operator

```cpp
struct Point {
    int x, y;

    // Automatically generates ==, !=, <, <=, >, >=
    auto operator<=>(const Point&) const = default;
};

// Custom implementation
struct Version {
    int major, minor, patch;

    auto operator<=>(const Version& other) const {
        if (auto cmp = major <=> other.major; cmp != 0) return cmp;
        if (auto cmp = minor <=> other.minor; cmp != 0) return cmp;
        return patch <=> other.patch;
    }
};

// Usage
Point p1{1, 2}, p2{1, 3};
if (p1 < p2) { /* p1 is less than p2 */ }
if (p1 == p2) { /* they are equal */ }

Version v1{1, 2, 3}, v2{1, 2, 4};
if (v1 < v2) { /* v1 is older */ }
```

**Use Cases**:
- Sorting containers
- Comparing complex objects
- Implementing ordering relations

**Notes**:
- `= default` generates all comparison operators
- Returns `std::strong_ordering`, `std::weak_ordering`, or `std::partial_ordering`
- Much cleaner than implementing each operator separately

### 6. Designated Initializers (C++20 style)
**Description**: Initialize struct members by name

```cpp
struct Point {
    int x;
    int y;
    int z = 0; // Default member initializer
};

// C++20 designated initializers
Point p1{.x = 10, .y = 20};        // z = 0 (default)
Point p2{.x = 5, .y = 15, .z = 25}; // All members specified

// Order must match declaration
// Point p3{.y = 20, .x = 10}; // Error: wrong order

// Can skip members (they get default values)
struct Config {
    std::string host = "localhost";
    int port = 8080;
    bool ssl = false;
};

Config c1{.port = 9000}; // host="localhost", ssl=false
```

**Use Cases**:
- Configuration structures
- Data transfer objects
- API parameter objects

**Notes**:
- Order must match struct declaration
- Cannot mix designated and regular initializers
- More readable than positional initialization

---

## Learning Resources

### Books
1. **"Effective Modern C++"** by Scott Meyers
   - Covers C++11 and C++14 features
   - Best practices and pitfalls
   - Essential reading

2. **"A Tour of C++"** by Bjarne Stroustrup
   - Quick overview of modern C++
   - Written by C++ creator
   - Good for understanding design decisions

3. **"C++20: The Complete Guide"** by Nicolai Josuttis
   - Comprehensive coverage of C++20
   - Practical examples
   - Reference quality

### Online Resources
1. **cppreference.com**
   - Authoritative reference
   - Up-to-date with latest standards
   - Examples and detailed explanations

2. **isocpp.org**
   - Official C++ foundation site
   - FAQ and guidelines
   - Conference videos and papers

3. **Compiler Explorer (godbolt.org)**
   - Test code with different compilers
   - See assembly output
   - Great for learning optimization

### Practice Platforms
1. **LeetCode** - Algorithm practice
2. **Exercism.io** - C++ track with mentor feedback
3. **HackerRank** - C++ specific challenges

---

## Best Practices

### General Guidelines
1. **Prefer modern features**
   ```cpp
   // Instead of raw pointers
   std::unique_ptr<MyClass> ptr = std::make_unique<MyClass>();

   // Instead of NULL/0
   int* ptr = nullptr;

   // Instead of typedef
   using StringList = std::vector<std::string>;
   ```

2. **Use RAII**
   ```cpp
   // Resource acquisition is initialization
   {
       std::lock_guard<std::mutex> lock(mutex_); // Automatically released
       // Critical section
   } // lock automatically released here
   ```

3. **Prefer algorithms over loops**
   ```cpp
   // Instead of manual loops
   std::vector<int> numbers = {1, 2, 3, 4, 5};
   std::vector<int> squares;

   // Prefer
   std::transform(numbers.begin(), numbers.end(),
                  std::back_inserter(squares),
                  [](int n) { return n * n; });
   ```

### Performance Tips
1. **Move semantics for large objects**
   ```cpp
   std::vector<std::string> process_data(std::vector<std::string> data) {
       // Modify data...
       return data; // Move semantics will be used automatically
   }
   ```

2. **Use const references for function parameters**
   ```cpp
   void process(const std::vector<int>& data) { // Avoid copying
       // Read-only access to data
   }
   ```

3. **Reserve container capacity when known**
   ```cpp
   std::vector<int> numbers;
   numbers.reserve(1000); // Avoid multiple reallocations
   ```

### Safety Guidelines
1. **Use smart pointers instead of raw pointers**
   ```cpp
   // Avoid
   MyClass* ptr = new MyClass();
   // ... use ptr ...
   delete ptr; // Easy to forget or exception unsafe

   // Prefer
   auto ptr = std::make_unique<MyClass>();
   // Automatically deleted when out of scope
   ```

2. **Use range-based for loops**
   ```cpp
   // Avoid
   for (size_t i = 0; i < vec.size(); ++i) {
       std::cout << vec[i] << " ";
   }

   // Prefer
   for (const auto& element : vec) {
       std::cout << element << " ";
   }
   ```

3. **Use static_assert for compile-time checks**
   ```cpp
   template<typename T>
   void process(T value) {
       static_assert(std::is_integral_v<T>, "T must be integral");
       // ... implementation ...
   }
   ```

### Migration Strategy
1. **Start with C++11 features**
   - `auto`, range-based for loops, smart pointers
   - These provide immediate benefits with low risk

2. **Adopt C++14 incrementally**
   - Generic lambdas, return type deduction
   - Improve existing code gradually

3. **Plan C++17 adoption**
   - `std::optional`, `std::variant`, structured bindings
   - Requires more significant code changes

4. **Evaluate C++20 carefully**
   - Check compiler support
   - Assess team familiarity
   - Consider project requirements

---

## Conclusion

Modern C++ (C++11 and later) provides powerful features that make code:
- **Safer**: Smart pointers, range-based loops, type safety
- **More expressive**: Lambdas, concepts, ranges
- **More efficient**: Move semantics, constexpr, algorithms
- **Easier to maintain**: Auto, structured bindings, modules

The key is to adopt these features gradually and understand when each feature provides the most benefit. Always consider your team's familiarity and project requirements when choosing which features to use.

Remember: **The goal is not to use every modern feature, but to write clear, safe, and efficient code.**