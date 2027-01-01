# Skew Programming Language — LLM Reference Guide

A comprehensive, LLM-friendly reference for the Skew programming language extracted from official documentation. This guide covers syntax, semantics, standard library, compiler behavior, and optimization details.

---

## Quick Start

**Overview**: Skew is a statically-typed, web-first language that compiles to readable JavaScript, C#, or C++ code.

**Installation & Usage**:
```bash
npm install -g skew
skewc src/*.sk --output-file=output.js
skewc src/*.sk --output-file=output.js --release  # optimized build
```

**Key Concepts**:
- Order-independent, top-level declarations only
- Dead code elimination (tree shaking) rooted at `@entry` and `@export`
- Strong static typing with type inference
- Compiles to readable, production-quality target code

---

## Basic Syntax

### Variables & Constants

```skew
var name Type = value          # mutable variable with explicit type
var name = value               # mutable variable with type inference
const name = value             # immutable constant, cannot reassign
```

Compile-time constants can be overridden via CLI:
```bash
skewc file.sk --define:DEBUG=true --define:VERSION=2
```

### Functions

```skew
def functionName(arg1 Type, arg2 Type) ReturnType {
  return result
}

# Functions with no arguments omit parentheses
def noArgs int {
  return 42
}

# Call no-arg functions without parentheses
noArgs  # valid; noArgs() is also valid

# Return type omitted = void semantics
def sideEffect {
  print("hello")
}
```

**Special Notes on Returns**:
- `return` on a line followed by an expression on the next line treats that expression as the return value (no semicolon insertion issues)
- Multiple declarations of the same function are allowed (forward declaration style) but only one implementation

### Getters & Setters

```skew
def value double {
  return _value
}

def value=(x double) {
  _value = x
}

@export
def test {
  value = 5.0
  var v = value
}
```

### Lambda Expressions

```skew
# Full form with explicit types
var add = (x int, y int) int => { return x + y }

# Shorthand forms (types inferred from context)
var zero = => 0
var add2 = (x, y) => x + y

# Lambda types (function types)
var callback fn(int, string) = null
var noReturn fn() = null

# Lambdas are lexical closures with mutable access to outer scope
@export
def test int {
  var x = 0
  var increment = (delta int) => { x += delta }
  increment(5)
  increment(3)
  return x  # 8
}
```

---

## Types

### Primitive Types

- **`bool`** — `true` or `false`
- **`int`** — signed 32-bit integer
  - Literals: `0b101` (binary), `0o123` (octal), `123` (decimal), `0xABC` (hex), `'a'` (character → int code point)
- **`double`** — 64-bit IEEE floating-point
  - Literals: `0.5`, `1e-6`, `1e100`
- **`string`** — immutable Unicode code units
  - Literals: `"text"`, multi-line strings allowed, escape sequences: `\0`, `\r`, `\n`, `\t`, `\\`, `\"`, `\'`, `\xFF`

### Collection Types

```skew
# List
var list = [1, 2, 3]              # List<int>
list.append(4)
var item = list[0]

# String Map
var map = {"key": 1, "other": 2}  # StringMap<int>

# Int Map
var intMap = {1: 2, 3: 4}         # IntMap<int>
```

**API Highlights**:
- `List<T>`: `append`, `remove`, `slice`, `map`, `filter`, `sort`, `count`, `isEmpty`, `clone`, `each`
- `StringMap<T>` / `IntMap<T>`: `[]`, `[]=`, `count`, `isEmpty`, `keys`, `values`, `each`, `in`, `remove`

### `Box<T>` — Nullable Wrapper

```skew
# Wrap non-nullable primitives to make them nullable
var maybeInt Box<int> = null
var wrapped = Box.new(42)
```

### Enums

```skew
enum Status {
  PENDING
  ACTIVE
  COMPLETED
}

@export
def test {
  var s = Status.PENDING
  switch s {
    case .PENDING { }      # shorthand for Status.PENDING
    case .ACTIVE { }
    case .COMPLETED { }
  }
}
```

Enums:
- Are compile-time integer constants (0, 1, 2, ...)
- Auto-convert to `int` but not vice versa
- Support shorthand `.VALUE` when type is inferred
- Auto-generate `toString` if not provided
- Can have instance functions (rewritten as top-level functions by compiler)

### Flags — Bitwise Enums

```skew
flags Modifiers {
  COMMAND    # assigned 1
  CONTROL    # assigned 2
  OPTION     # assigned 4
  SHIFT      # assigned 8
}

@export
def test(modifiers Modifiers) {
  modifiers |= .COMMAND
  modifiers &= ~.SHIFT
  
  if .OPTION in modifiers {
    modifiers = 0  # empty set
  }
  
  if .CONTROL in modifiers {
    modifiers = ~0  # all flags set
  }
}
```

Flags support: `~`, `&`, `|`, `^`, `in`, and compound operators `&=`, `|=`, `^=`.

### Wrapped Types

```skew
# Type alias that requires explicit casting
type CSV = string

@export
def escapeForCSV(text string) CSV {
  if "\"" in text || "," in text || "\n" in text {
    return ("\"" + text.replaceAll("\"", "\"\"") + "\"") as CSV
  }
  return text as CSV
}

# Wrapped type with instance functions (rewritten to top-level functions)
type Node<T> : int {
  def value(tree Tree<T>) T {
    return (tree as List<T>)[self as int]
  }
  
  def parent Node<T> {
    return ((self as int - 1) >> 1) as Node<T>
  }
}
```

### Generics

```skew
class Pair<A, B> {
  const first A
  const second B
}

@export
def pack<A, B>(a A, b B) Pair<A, B> {
  return Pair<A, B>.new(a, b)
}
```

Generics use type erasure; no advanced features like covariance/contravariance currently.

### The `dynamic` Type

```skew
@import
const console dynamic

@export
def test {
  console.log("hello")  # emitted verbatim to target language
}
```

**Key Points**:
- `dynamic` disables static type checking and emits expressions verbatim for the target language
- It "poisons" expressions: operations involving `dynamic` result in `dynamic` types
- Useful for importing libraries without full type definitions
- Use sparingly—runtime errors replace compile-time safety
- Can be used inline: `dynamic.PropertyName` or `const X dynamic`

---

## Classes, Inheritance, Interfaces

### Basic Class

```skew
class Node {
  var weight int
  var name string
  var children List<Node>

  def new(name string, children List<Node>) {
    weight = 0
    self.name = name
    self.children = children
  }
}
```

### Auto-Generated Constructors

```skew
class Node {
  var weight = 0           # default value provided
  var name string          # required
  var children List<Node>  # required
}

@export
def test Node {
  # Compiler generates: new(name string, children List<Node>)
  # weight defaults to 0
  return Node.new("root", [])
}
```

### Inheritance & Interfaces

```skew
interface Drawable {
  def draw
}

class Shape {
  var x int
  var y int
  
  def move(dx int, dy int) {
    x += dx
    y += dy
  }
}

class Circle : Shape :: Drawable {
  var radius int
  
  def draw {
    # draw circle at (x, y) with radius
  }
}

# Downcast and upcast
@export
def test {
  var shape Shape = Circle.new(0, 0, 10)
  var drawable Drawable = shape as Drawable  # downcast (unchecked, no cost in JS)
}
```

### Method Overriding

```skew
class Base {
  def getValue int {
    return 10
  }
}

class Derived : Base {
  over getValue int {
    return super(getValue) + 5  # calls Base.getValue, then adds 5
  }
}
```

Use `over` keyword for overrides; compiler ensures the override actually overrides something.

### Protected Members

Names starting with `_` are protected (accessible to class and subclasses only):

```skew
class Test {
  var _protected = 0
  
  def test {
    _protected++  # OK
  }
}

@export
def main(test Test) {
  test._protected++  # error: Cannot access protected symbol "_protected"
}
```

### Namespace Merging ("Static" Members)

```skew
class Demo {
  var instanceVar = 0
  
  def instanceMethod {
    instanceVar++
  }
}

namespace Demo {
  var globalVar = 0
  
  def globalMethod {
    globalVar++
  }
}

@export
def test {
  Demo.new.instanceMethod
  Demo.globalMethod
  Demo.globalVar
}
```

### Open Type Declarations

Types can be declared multiple times; declarations are merged at compile time:

```skew
class ChunkedBuffer : Buffer {
  over append(data string) {
    super("[" + data + "]")
  }
}

# Later, add interface implementation
class ChunkedBuffer :: Encoder {
  def encodeInt(value int) {
    append(value.toString)
  }
}
```

---

## Control Flow

### If/Else

```skew
if condition {
  # ...
} else if otherCondition {
  # ...
} else {
  # ...
}
```

No parentheses around conditions; braces are required.

### Conditional Expression (Ternary)

```skew
var result = condition ? valueIfTrue : valueIfFalse
```

### Loops

```skew
# While loop
var i = 0
while i < 5 {
  i++
}

# Range for (lower inclusive, upper exclusive)
for i in 0..5 {
  # i = 0, 1, 2, 3, 4
}

# C-style for
for i = 0; i < 5; i++ {
  # ...
}

# For-in (List<T>)
for item in [1, 2, 3, 4] {
  # item = 1, 2, 3, 4
}

# Loop control
for i in 0..100 {
  if i == 50 {
    break  # breaks loop
  }
  if i % 2 == 0 {
    continue  # next iteration
  }
}
```

### Switch Statements

```skew
switch value {
  case 1, 2, 3 { return true }
  case 4, 5 { return false }
  default { return value > 0 }
}
```

**Key Differences from C**:
- No fallthrough (removed to prevent bugs)
- `break` breaks loops only, not switch cases
- Cases can have multiple values (comma-separated)

### Exception Handling

```skew
class ParseError {}
class IOError {}

@export
def test {
  try {
    // some code
    throw ParseError.new
  }
  catch temp ParseError {
    // handle ParseError
  }
  catch temp IOError {
    // handle IOError
  }
  finally {
    // cleanup (runs always)
  }
}
```

---

## Operators

### Operator Categories

**Unary (overridable)**:
```
+ - ~ ++ --
```

**Binary (many overridable)**:
```
<=> [] in
+ - * / % %% **
& | ^ << >> >>>
+= -= *= /= %= **= &= |= ^= <<= >>= >>>=
```

**Ternary (overridable)**:
```
[]=
```

**Binary (not overridable)**:
```
= && || == != < > <= >=
?. ?? ?=
```

### Operator Notes

- `%` — remainder (sign follows dividend); `%%` — modulus (always wraps 0 to divisor)
- `**` — exponentiation
- `>>>` — unsigned right shift
- `<=>` — three-way comparison (returns -1, 0, or 1); auto-generates `<`, `>`, `<=`, `>=`
- `?.` — optional chaining: `a?.b == a != null ? a.b : null`
- `??` — null coalesce: `a ?? b == a != null ? a : b`
- `?=` — optional assign: `a ?= b == a != null ? a : (a = b)`

### Operator Overloading

```skew
class Vector {
  var x double
  var y double

  def -(p Vector) Vector {
    return new(x - p.x, y - p.y)
  }

  def [](axis int) double {
    return axis == 0 ? x : y
  }

  def []=(axis int, value double) {
    if axis == 0 { x = value }
    else { y = value }
  }
}

@export
def test {
  var v = Vector.new(5, 3) - Vector.new(1, 1)  # uses overloaded -
  v[0] = 10                                     # uses overloaded []=
}
```

**Special Cases**:
- Binary operators check LHS for overloads (except `in`)
- `in` operator checks RHS (allows generic types to support it)
- `==`, `!=`, `&&`, `||`, `=` cannot be overloaded
- Mutating operators (`+=`, etc.) can be synthesized from non-mutating ones

### String Interpolation

```skew
@export
def test(a int, b int) {
  var x = a.toString + " + " + b.toString + " = " + (a + b).toString
  var y = "\(a) + \(b) = \(a + b)"  # equivalent via interpolation
}
```

---

## Custom Literals

### List & Map Literals

```skew
class DemoList<T> {
  def [new](values List<T>) { }  # receives entire literal
}

@export
def test {
  var list DemoList<int> = [1, 2, 3]
}
```

Flexible incremental API:

```skew
class DemoList {
  def [...](value int) DemoList { return self }
  def [...](value string) DemoList { return self }
}

@export
def test {
  var list DemoList = [1, "2", 3]  # mixed types
}
```

### XML-Style Literals

```skew
@entry
def test {
  var result =
    <Reduce start=1 reduce=((a, b) => a * b.value)>
      for i in [2, 3, 4] {
        <Number value=i/>
      }
    </Reduce>
  document.write(result.value)
}

class Node {
  var children List<Node> = []
  
  def <>...</>(child Node) {
    children.append(child)
  }
}

class Reduce : Node {
  var start = 0.0
  var reduce fn(double, Node) double = null
  
  over value double {
    var result = start
    for child in children {
      result = reduce(result, child)
    }
    return result
  }
}
```

---

## Conditional Compilation

### Top-Level If Statements

```skew
const DEBUG = true

if DEBUG {
  var debugLog = (text string) => {
    dynamic.console.log(text)
  }
} else {
  def debugLog(text string) { }  # no-op
}

@export
def myFunc(x int) {
  debugLog("\(x)")
}
```

Top-level `if` statements are evaluated at compile time with full type checking of all branches.

### @skip Annotation

```skew
@skip if RELEASE
def assert(condition bool) {
  if !condition {
    throw Error.new
  }
}

@export
def test {
  assert(x > 0)  # call site and arguments removed in release mode
}
```

### Predefined Compile-Time Constants

```skew
enum Target {
  NONE
  CPLUSPLUS
  CSHARP
  JAVASCRIPT
}

const TARGET Target       # current compilation target
const RELEASE bool        # true when --release flag used

if TARGET == .JAVASCRIPT {
  // JS-specific code
}
```

---

## Compile-time functions and macros

The JavaScript compiler host accepts top-level, non-generic build functions with unique names, explicit return types and constant arguments. Enable trusted Skew bodies with `--allow-comptime` or `allowComptime: true`. They run together in a separate program. Pass application constants and `--define` values as arguments.

- `@comptime` substitutes a value of the declared type.
- `@macro` returns source text for one expression. The compiler checks that expression against the declared type in the caller's scope.
- Add `@import` on its own line to supply a synchronous JavaScript callback with the same name through `--macros=plugin.cjs` or the compile API's `macros` object.

File loaders are project-defined. For instance, declare a binary loader in Skew and provide the implementation in your build.

```skew
@comptime
@import
def embedBytes(name string) bytes

@export
def icon bytes { return embedBytes("icon.png") }
```

```js
const macros = {embedBytes: name => require('node:fs').readFileSync(name)}
const result = compiler.compile({target: 'js', inputs, macros})
```

Here the callback resolves paths relative to the working directory. Return a string for text or a `Uint8Array` for `bytes`. Build code runs without a sandbox. Only enable trusted code.

---

## Annotations

### Core Annotations

- **`@entry`** — marks program entry point (one per compilation)
  - Signature: `def name` or `def name(List<string>)` with return `void` or `int`
  
- **`@export`** — prevents dead-stripping, minification, or mangling of the symbol
  
- **`@import`** — declaration-only; no code generated (used for type checking against external libraries)
  
- **`@skip`** — removes all call sites and argument evaluation after type checking

- **`@rename(name string)`** — changes the generated symbol name in output

- **`@alwaysinline`** — warns if inlining isn't possible
  
- **`@neverinline`** — prevents inlining

- **`@spreads`** — propagates other annotations when this function is inlined

- **`@using(name string)`** — emits C# `using` statement when symbol is used

- **`@include(name string)`** — emits C++ `#include` pragma when symbol is used

- **`@deprecated`** / **`@deprecated(message string)`** — warns on use

### Conditional Annotation Syntax

```skew
@skip if RELEASE
def debugOnly(msg string) { }

@rename("internal_name") if RELEASE
def publicName() { }
```

---

## Standard Library

### Primitives

#### `bool`
```skew
class bool {
  def ! bool
  def toString string
}
```

#### `int`
```skew
class int {
  # Unary
  def + int
  def - int
  def ~ int
  def ++ int
  def -- int

  # Binary arithmetic
  def +(x int) int
  def -(x int) int
  def *(x int) int
  def /(x int) int
  def %(x int) int           # remainder
  def %%(x int) int          # modulus
  def **(x int) int          # exponent
  def <=> (x int) int        # three-way

  # Bitwise
  def &(x int) int
  def |(x int) int
  def ^(x int) int
  def <<(x int) int
  def >>(x int) int          # signed shift
  def >>>(x int) int         # unsigned shift

  def toString string
}

namespace int {
  const MIN int
  const MAX int
}
```

#### `double`
```skew
class double {
  def +(x double) double
  def -(x double) double
  def *(x double) double
  def /(x double) double
  def %%(x double) double    # modulus
  def **(x double) double
  def <=>(x double) int
  
  def isFinite bool
  def isNaN bool
  def toString string
}
```

#### `string`
```skew
class string {
  def +(x string) string
  def +=(x string) string
  def <=>(x string) int

  def count int                           # code units (not points)
  def in(x string) bool
  def indexOf(x string) int
  def lastIndexOf(x string) int
  def startsWith(x string) bool
  def endsWith(x string) bool

  def [](x int) int                       # single code unit as int
  def get(x int) string
  def slice(start int) string
  def slice(start int, end int) string
  def codePoints List<int>
  def codeUnits List<int>

  def split(x string) List<string>
  def join(x List<string>) string
  def repeat(x int) string
  def replaceAll(before string, after string) string

  def toLowerCase string
  def toUpperCase string
}

namespace string {
  def fromCodePoint(x int) string
  def fromCodePoints(x List<int>) string
  def fromCodeUnit(x int) string
  def fromCodeUnits(x List<int>) string
}
```

### Collections

#### `List<T>`
```skew
class List<T> {
  def new
  def [...](x T) List<T>

  # Indexing
  def [](x int) T
  def []=(x int, y T) T

  # Properties
  def count int
  def isEmpty bool

  # Modification
  def append(x T)
  def append(x List<T>)
  def prepend(x T)
  def prepend(x List<T>)
  def insert(x int, value T)
  def removeAll(x T)
  def removeAt(x int)
  def removeDuplicates
  def removeFirst
  def removeLast
  def removeOne(x T)
  def removeRange(start int, end int)
  def removeIf(x fn(T) bool)

  # Access
  def first T
  def last T
  def takeFirst T
  def takeLast T
  def takeRange(start int, end int) List<T>

  # Queries
  def in(x T) bool
  def indexOf(x T) int
  def lastIndexOf(x T) int

  # Functional
  def all(x fn(T) bool) bool
  def any(x fn(T) bool) bool
  def each(x fn(T))
  def filter(x fn(T) bool) List<T>
  def map<R>(x fn(T) R) List<R>
  def sort(x fn(T, T) int)

  # Utility
  def clone List<T>
  def equals(x List<T>) bool
  def reverse
  def shuffle
  def slice(start int) List<T>
  def slice(start int, end int) List<T>
  def swap(x int, y int)
}
```

#### `StringMap<T>` / `IntMap<T>`
```skew
class StringMap<T> {
  def new
  def {...}(key string, value T) StringMap<T>

  def [](key string) T
  def []=(key string, value T) T

  def count int
  def isEmpty bool
  def keys List<string>
  def values List<T>

  def clone StringMap<T>
  def each(x fn(string, T))
  def in(key string) bool
  def get(key string, defaultValue T) T
  def remove(key string)
}

class IntMap<T> {
  def new
  def {...}(key int, value T) IntMap<T>

  def [](key int) T
  def []=(key int, value T) T

  def count int
  def isEmpty bool
  def keys List<int>
  def values List<T>

  def clone IntMap<T>
  def each(x fn(int, T))
  def in(key int) bool
  def get(key int, defaultValue T) T
  def remove(key int)
}
```

#### `StringBuilder`
```skew
class StringBuilder {
  def new
  def append(x string)
  def toString string
}
```

### Math

```skew
namespace Math {
  const E double
  const INFINITY double
  const NAN double
  const PI double
  const SQRT_2 double

  def abs(x double) double
  def abs(x int) int

  def sin(x double) double
  def cos(x double) double
  def tan(x double) double
  def asin(x double) double
  def acos(x double) double
  def atan(x double) double
  def atan2(x double, y double) double

  def floor(x double) double
  def ceil(x double) double
  def round(x double) double

  def exp(x double) double
  def log(x double) double
  def pow(x double, y double) double
  def sqrt(x double) double

  def random double
  def randomInRange(min double, max double) double
  def randomInRange(minInclusive int, maxExclusive int) int

  def max(x double, y double) double
  def min(x double, y double) double
  def max(x int, y int) int
  def min(x int, y int) int
  def clamp(x double, min double, max double) double
  def clamp(x int, min int, max int) int
}
```

### Unicode

```skew
namespace Unicode {
  enum Encoding {
    UTF8
    UTF16
    UTF32
  }

  const STRING_ENCODING Encoding

  class StringIterator {
    var value string
    var index int
    var stop int

    def reset(text string, start int)
    def countCodePointsUntil(stop int) int
    def nextCodePoint int
  }

  namespace StringIterator {
    const INSTANCE StringIterator
  }
}
```

### Global Functions & Constants

```skew
def assert(truth bool)  # removed in release mode (@skip annotation)

enum Target { NONE CPLUSPLUS CSHARP JAVASCRIPT }
const TARGET Target
const RELEASE bool
```

---

## Compiler Optimizations

The `--release` flag enables comprehensive optimizations:

### JavaScript Syntax Tree Compaction
- Complex lattice of rules to compact generated JS similar to Google Closure advanced compilation
- Often outperforms Closure due to Skew's static type information
- Result: significantly smaller code for faster network transfer

### Symbol Renaming & Mangling
- Global symbol motion pass to shorten symbol names using frequency analysis
- Unrelated properties/variables can reuse names (better gzip compression)
- Flag: `--js-mangle`

### Function Inlining
- Inlines simple functions (single expression/return, each arg used once)
- Enables further optimization chains
- Flag: `--inline-functions`

### Constant Folding
- Partial evaluation of code at compile time
- Opens opportunities for dead code elimination
- Works well with function inlining
- Flag: `--fold-constants`

### Actual Integer Operations
- Ensures 32-bit integer semantics in JavaScript (critical for correctness)
- Wraps operations to prevent floating-point slippage
- Uses `Math.imul` for 32-bit multiplication with polyfill for older JS runtimes
- Results in tight, performant generated code

### Devirtualization
- Detects unnecessarily virtual methods and converts to global functions
- Enables further inlining and optimization
- Flag: `--globalize-functions`

### Interface Removal
- Single-implementation interfaces replaced with concrete type
- Enables devirtualization and inlining of those methods
- Flag: `--globalize-functions`

### Tree Shaking
- Removes unreachable functions starting from `@entry` and `@export` roots
- Enabled in both debug and release for cleaner debugging
- Reduces code size and startup time

---

## Example Programs

### FizzBuzz (Entry Point)

```skew
@entry
def fizzBuzz {
  for i in 1..101 {
    var text = mod(i, 3, "Fizz") + mod(i, 5, "Buzz")
    document.write((text == "" ? i.toString : text) + "\n")
  }
}

def mod(i int, n int, text string) string {
  return i % n == 0 ? text : ""
}

@import
namespace document {
  def write(text string)
}
```

### Lambdas & Closures

```skew
@export
def test int {
  var x = 0
  var add = (y int) => { x += y }
  add(1)
  add(2)
  return x  # 3
}
```

### Wrapped Type (Pointer-like)

```skew
type Node<T> : int {
  def value(tree Tree<T>) T {
    return (tree as List<T>)[self as int]
  }

  def parent Node<T> {
    return ((self as int - 1) >> 1) as Node<T>
  }
}

type Tree<T> : List<T> {
  def root Node<T> {
    return 0 as Node<T>
  }

  def nodeCount int {
    return (self as List<T>).count
  }
}

namespace Tree {
  def new<T>(values List<T>) Tree<T> {
    return values as Tree<T>
  }
}
```

### Conditional Compilation

```skew
const DEBUG = true

if DEBUG {
  var traceEnter = (label string) => {
    Log.info("[enter] " + label)
    Log.indent++
  }

  var traceLeave = (label string) => {
    Log.indent--
    Log.info("[leave] " + label)
  }
} else {
  def traceEnter(label string) { }
  def traceLeave(label string) { }
}

@export
def myFunction {
  traceEnter("myFunction")
  // ...
  traceLeave("myFunction")
}
```

### Operator Overloading

```skew
class Vector {
  var x double
  var y double

  def -(p Vector) Vector {
    return new(x - p.x, y - p.y)
  }

  def [](axis int) double {
    return axis == 0 ? x : y
  }

  def []=(axis int, value double) {
    if axis == 0 { x = value }
    else { y = value }
  }
}

@export
def test {
  var v1 = Vector.new(5, 3)
  var v2 = Vector.new(1, 1)
  var delta = v1 - v2
  delta[0] = 100
}
```

---

## LLM-Specific Notes & Tips

### For Code Generation

- **`@import` symbols**: Treat as type-only declarations; do not generate implementations
- **`dynamic` values**: Pass through verbatim to target language; no type inference possible on `dynamic`
- **`@skip` functions**: Do not generate call code; calls and argument evaluation removed at compile time
- **Wrapped types**: Instance methods are rewritten as top-level functions taking the instance as first argument
- **Integer operations**: Always transformed for 32-bit correctness (bitwise wrapping, `Math.imul`)
- **Release builds**: Expect heavy symbol mangling/renaming; use `@export` and `@rename` to control output names

### For Type Checking & Analysis

- **Tree shaking roots**: Only `@entry` and `@export` anchors prevent dead code elimination
- **Overload resolution**: Resolved at compile time; multiple declarations allowed but only one implementation
- **Type erasure**: Generics use erasure; runtime type information unavailable
- **Protected members**: Names starting with `_` accessible only to class and subclasses

### For Target Code Understanding

- Compiled JavaScript is often heavily optimized in `--release` mode—expect compacted syntax, short names, `Math.imul` calls
- Compiled C# may use `using` statements based on `@using` annotations
- Compiled C++ may include headers based on `@include` annotations
- String operations distinguish between code units and code points (important for Unicode)

---

## Common Patterns

### Try/Catch Pattern

```skew
class ErrorA {}
class ErrorB {}

@export
def test {
  try {
    doSomething()
  }
  catch temp ErrorA {
    handleA()
  }
  catch temp ErrorB {
    handleB()
  }
  finally {
    cleanup()
  }
}
```

### Enum with Methods

```skew
enum Kind {
  FILE
  DIRECTORY

  def icon string {
    return self == .FILE ? "📄" : "📁"
  }
}
```

### Optional Chaining

```skew
class Config {
  var logging Log
}

@export
def test(config Config) {
  config?.logging?.info("safe call")  # returns null if intermediate is null
}
```

### Lazy Initialization

```skew
class Resource {
  var _instance = null
}

namespace Resource {
  var _cached = null

  def instance Resource {
    return _cached ?= Resource.new
  }
}
```

---

## Limitations & Design Choices

- **No cross-platform multithreading**: Concurrency handled in target language
- **No low-level features**: Memory layout, destructors, move semantics, SIMD belong in target-language libraries
- **No `ref`/`in`/`out` modifiers**: Simplifies the type system; not needed for correctness
- **Type erasure for generics**: Some generic patterns may require explicit casts
- **Language evolution**: Skew is still evolving; breaking changes possible

---

## Tooling

### Installation

```bash
npm install -g skew
```

### CLI Usage

```bash
skewc --help                           # show all flags
skewc src/*.sk                         # compile to debug JS (default)
skewc src/*.sk --release               # compile optimized
skewc src/*.sk --output-file=out.js    # specify output
skewc src/*.sk --define:DEBUG=false    # set compile-time constants
skewc src/*.sk --target=csharp         # target C#
skewc src/*.sk --target=cplusplus      # target C++
```

### IDE Support

- **Visual Studio Code**: Install `skew-vscode` extension for syntax highlighting, inline errors, type tooltips
- **Sublime Text**: Manual syntax highlighting available (see GitHub)

---

## Resources

- **Official Docs**: https://skew-lang.org/
- **GitHub**: https://github.com/evanw/skew
- **HTML5 Type Imports**: https://github.com/evanw/skew-imports/tree/master/html5

---

*Generated from Skew language documentation (index.html). For the most current information, visit https://skew-lang.org/*
