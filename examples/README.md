# Example programs

Each `.ryu` program comes with an `.expected` file that holds the exact output it must print. Together they are the shared test suite for the interpreter, the bytecode VM, and the native compiler.

| Program | Shows |
| --- | --- |
| [arithmetic](arithmetic.ryu) | Operator precedence, `Int` and `Float` |
| [fibonacci](fibonacci.ryu) | Recursion, `if` as an expression, string interpolation |
| [closures](closures.ryu) | Shared variables, passing closures to functions |
| [shapes](shapes.ryu) | Structs, enums that carry values, `match` |
| [search](search.ryu) | Missing values and `if let` |
| [tree](tree.ryu) | An enum that contains itself, methods |
| [account](account.ryu) | `mutating` methods, value copies, failures as enums |
| [primes](primes.ryu) | `while`, early `return`, growing an array |
