# Language sketch

The syntax of ryu-lang on one page. The programs in [examples](../examples) use only what is described here.

## Statements

Code runs from the top of the file, without a `main` function. `//` starts a comment. A newline ends a statement when the line could end there, as in Go, so `else` goes on the same line as the `}` before it.

## Bindings and types

`let` declares a constant and `var` a variable. The type is optional: `let x = 1` or `let x: Int = 1`.

The basic types are `Int` (64-bit), `Float` (64-bit), `Bool`, and `String`. `Float(n)` and `Int(x)` convert between numbers. Nothing converts implicitly, so `1 + 2.0` is a type error, with one exception: a `T` is accepted where a `T?` is expected.

## Operators

`+ - * / %`, `== != < <= > >=`, `&& || !`, and `+` to join strings. `Int` division rounds toward zero. A program stops with an error when an `Int` calculation overflows.

## Strings

`"fib(\(i)) = \(fib(i))"` puts the value of any basic-type expression into a string. `\n`, `\"`, and `\\` are escapes.

## Control flow

Blocks, `if`, and `match` are expressions. A block has the value of its last expression, and `return` leaves a function early. An `if` without `else` has no value. `while` repeats while a condition is true, and `for` runs over a range such as `0..<3` or an array.

## Functions and closures

A function without `->` returns nothing. Calls name their arguments. A parameter can have a separate name for the caller, or `_` for none:

| Declaration | Call |
| --- | --- |
| `fn add(a: Int, b: Int) -> Int` | `add(a: 1, b: 2)` |
| `fn area(of shape: Shape) -> Float` | `area(of: shape)` |
| `fn fib(_ n: Int) -> Int` | `fib(10)` |

`fn(x: Int) -> Int { x * 2 }` is a closure of type `fn(Int) -> Int`. Closures share the variables around them, and are called without labels.

## Structs and enums

```
struct Point { x: Float, y: Float }

enum Tree {
    leaf
    indirect node(left: Tree, value: Int, right: Tree)
}
```

Fields and cases are separated by commas or newlines. `Point(x: 1.0, y: 2.0)` and `Tree.leaf` create values. Structs, enums, and arrays are copied when they are assigned, and there are no classes. A case that contains its own enum is marked `indirect`.

Both can have methods, which reach fields through `self.`. A method that changes `self` is marked `mutating`.

`match` picks a branch by case and binds the values inside it: `.node(left, value, _) => value`. Leaving out a case is a compile-time error.

## Arrays

`[1, 2, 3]` has the type `[Int]`. Arrays have `items.count`, `items.append(4)`, and `items[i]`. A program stops with an error when an index is out of range.

## Missing values and errors

`Int?` holds an `Int` or `nil`, and `if let` takes the value out. Expected failures are returned as a `T?` or an enum. `panic("message")` stops the program.

## Printing

`print` writes one basic-type value and a newline. A `Float` always shows a decimal point, such as `6.0`.

## Planned for later

- **User-defined generics**, such as `fn first<T>(...)`. They are left out of the first version and will be implemented after stage 6.
