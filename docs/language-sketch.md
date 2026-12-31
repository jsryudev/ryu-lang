# Language sketch

The syntax of ryu-lang on one page. This is a work in progress for stage 0.

```
fn fib(n: Int) -> Int {
    if n < 2 { n } else { fib(n: n - 1) + fib(n: n - 2) }
}

var total = 0
total = total + fib(n: 10)
print(total)
```

## Bindings

`let` declares a constant and `var` declares a variable.

## Statements

A newline ends a statement, so there are no required semicolons. As in Go, the lexer decides which newlines count.

## Blocks and `if`

Blocks and `if` are expressions. The value of a block is the value of its last expression.

## Functions

`fn` declares a function. Calls name their arguments, as in Swift: `fn add(a: Int, b: Int) -> Int` is called as `add(a: 1, b: 2)`.

## Basic types

`Int` (64-bit), `Float` (64-bit), `Bool`, and `String`. There are no implicit conversions, so `1 + 2.0` is a type error.

## Not decided yet

- Whether a function can leave out an argument label, as `print` does, or use a different one
- Structs, sum types, and `match`
- Generics
- Missing values and errors
- Loops
- Integer overflow
