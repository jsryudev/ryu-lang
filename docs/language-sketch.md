# Language sketch

The syntax of ryu-lang on one page. This is a work in progress for stage 0.

```
struct Point { x: Float, y: Float }

enum Shape {
    circle(center: Point, radius: Float)
    rect(width: Float, height: Float)
}

fn area(of shape: Shape) -> Float {
    match shape {
        .circle(_, r) => 3.14 * r * r
        .rect(w, h) => w * h
    }
}

fn fib(_ n: Int) -> Int {
    if n < 2 { n } else { fib(n - 1) + fib(n - 2) }
}

var total = 0
for i in 0..<10 { total = total + fib(i) }
print(total)
print(area(of: Shape.rect(width: 2.0, height: 3.0)))
```

## Bindings

`let` declares a constant and `var` declares a variable.

## Statements

A newline ends a statement, so there are no required semicolons. As in Go, the lexer decides which newlines count.

## Blocks and `if`

Blocks and `if` are expressions. The value of a block is the value of its last expression.

## Loops

`while` repeats while a condition is true. `for` runs over a range, such as `0..<3`, or an array.

## Functions

`fn` declares a function. Calls name their arguments, as in Swift:

| Declaration | Call |
| --- | --- |
| `fn add(a: Int, b: Int) -> Int` | `add(a: 1, b: 2)` |
| `fn area(of shape: Shape) -> Float` | `area(of: shape)` |
| `fn fib(_ n: Int) -> Int` | `fib(10)` |

## Basic types

`Int` (64-bit), `Float` (64-bit), `Bool`, and `String`. There are no implicit conversions, so `1 + 2.0` is a type error. A program stops with an error when an `Int` calculation overflows.

## Arrays

`[Int]` is an array of `Int`. Arrays are built into the compiler.

## Structs

A struct groups named fields. Structs are value types: assigning one copies it. There are no classes.

## Enums and `match`

Each case of an enum can carry values. `match` picks a branch by case, and leaving out a case is a compile-time error.

## Planned for later

- **User-defined generics**, such as `fn first<T>(...)`. They are left out of the first version and will be implemented after stage 6.

## Not decided yet

- Missing values and errors
- Methods
- Closures
- Enums that contain themselves
- Array and string operations
