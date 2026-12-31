# Reach LLVM last, through textual IR

LLVM is the final backend, after a tree-walking interpreter and a bytecode VM. LLVM takes care of optimisation, register allocation, and machine code generation, so starting with it would hide much of what this project exists to teach. The lexer, parser, and type checker do not depend on the backend, so building them first wastes nothing.

When the LLVM stage arrives, the compiler will write LLVM IR as text (`.ll` files) and pass it to `clang`, instead of using the LLVM C++ API. The IR stays readable, and the compiler needs no LLVM bindings.

## Consequences

- There will be three ways to run a program. They share one set of example programs, which keeps their behaviour the same and makes their speed comparable.
- The text format of LLVM IR can change between LLVM versions, so an upgrade of `clang` may require changes to the backend.
