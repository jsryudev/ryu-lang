# Plan

ryu-lang is built in stages. Each stage teaches one area of computer science and ends with something that runs. The reasons behind the two biggest choices are recorded as decisions: [Swift as the implementation language](docs/adr/0001-write-the-compiler-in-swift.md) and [LLVM last](docs/adr/0002-reach-llvm-last-through-textual-ir.md).

## How the stages fit together

The first pass is a thin slice, not a finished stage 1: `let x = 1 + 2 * 3` and `print(x)` go all the way through the lexer, the parser, and the interpreter. After that, features are added one at a time. Each part is implemented by AI once I have passed a quiz on the concept behind it.

The example programs from stage 0 are the test suite for every later stage. The interpreter, the bytecode VM, and the native compiler must all produce the same output for them.

## Stages

### Stage 0: Language sketch

- **Build:** a one-page description of the syntax, and 5 to 10 example programs with their expected output.
- **Learn:** how design choices in a language affect the work of implementing it.
- **Done when:** every example can be read and explained using only the one-page description.

### Stage 1: Lexer and parser

- **Build:** a lexer and parser, without a parser generator. String interpolation is included.
- **Learn:** regular languages, finite automata, context-free grammars, recursive descent, Pratt parsing.
- **Done when:** the syntax tree of each example can be printed, and syntax errors report a line and column.

### Stage 2: Tree-walking interpreter

- **Build:** an interpreter that runs the syntax tree directly.
- **Learn:** scopes, environments, closures, the call stack.
- **Done when:** a recursive `fib` and a closure-based counter both run correctly.

### Stage 3: Type checker

- **Build:** static type checking for functions, structs, and sum types.
- **Learn:** type systems, local type inference, exhaustiveness checking for `match`.
- **Done when:** programs with type errors are rejected before they run.

### Stage 4: Bytecode VM

- **Build:** a bytecode compiler, and a virtual machine to run its output.
- **Learn:** instruction sets, stack frames, memory layout, garbage collection.
- **Done when:** the examples pass on the VM, and its speed is compared with stage 2.

### Stage 5: Native compilation with LLVM

- **Build:** a backend that writes LLVM IR, and a small runtime library in Rust.
- **Learn:** basic blocks, control-flow graphs, SSA form, calling conventions, linking.
- **Done when:** ryu-lang programs compile to standalone executables, and all three ways of running a program are compared for speed.

### Stage 6: One distinctive feature

Pick one and go deep:

- **Reference counting**, as in Swift
- **Ownership and borrow checking**, as in Rust
- **Lightweight threads and channels**, as in Go

## Planned for later

### User-defined generics

Functions and types that work with any type, such as `fn first<T>(...)`. They are planned for after stage 6, because they add a lot of work to both type checking and code generation. Until then, arrays (`[T]`) and missing values (`T?`) are the only types that take another type, and both are built into the compiler.

## Reading

[learning/RESOURCES.md](learning/RESOURCES.md) lists the books and courses, and which stage each one is for.
